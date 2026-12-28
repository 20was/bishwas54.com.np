---
title: "Least privilege"
description: "Give a login only what its job needs, for people and for apps."
datePublished: "2026-12-25"
tags: ["security", "least-privilege", "access-control", "access-review", "aws"]
series: {"name": "Platform Engineering", "order": 3}
sourceId: "platform-least-privilege"
aiAssisted: true
---

## Short intro

Every person and every app that uses a system has a login, and every login is allowed to do certain things. Least privilege means giving a login only what its job needs, and nothing extra.

## The problem

Chloe starts work at a bank. Her job is to answer customer questions, so she needs to look at account balances. To save time, someone gives her access to everything: look at balances, send money and delete accounts.

Then an attacker steals her login. The attacker can now do all three.

If Chloe had been given only "look at balances", she could still do her whole job, and the attacker could not send money or delete accounts. The balances would still leak, which is serious, but the damage would be much smaller.

## Visual map

**The life of an access right**

```mermaid
flowchart TD
    A["Start with<br/>nothing"] --> B["Job needs it?<br/>Add it"]
    B --> C["Access review<br/>every 3 months"]
    C --> D{"Does the job<br/>need it today?"}
    D -->|Yes| K["Keep it"]
    D -->|No| X["Remove it"]
    K --> C
```

*Takeaway: access is added for a job and removed when the job no longer needs it.*

## Key ideas

- **Privilege:** one thing a login is allowed to do, such as "look at balances" or "send money".
- **Least privilege:** giving a login only the privileges its job needs, and nothing extra.
- **Two questions:** which **action**, and which **data**? A login that can only read may still be able to read far too much.
- **People and apps:** an app also has a login, for example to reach a database, the place where the bank's data is stored. The same rule applies to it.
- **Permission, not intention:** a database checks whether a login is allowed to do something. It cannot tell that a request is a mistake.
- **Start with nothing:** add each privilege when the job needs it. Missing access gets noticed, because the person is refused and asks. Extra access causes no error, so nobody notices it.
- **Access review:** a regular check, for example every 3 months, of what each login can do. For each privilege, ask: does the job need this today? If not, remove it.
- **Policy:** in AWS, a list of what is allowed. The star sign `*` in a policy means "all".

## Example flow

**An app with a bug**

1. The bank has a small app that emails monthly statements. It only needs to read transactions.
2. A bug in its code tells the database to delete March's transactions.
3. If the app's login can delete, the database deletes them.
4. If the app's login can only read, the database refuses, and the transactions stay safe. The bug still needs fixing, but it did no damage.

**Access that piles up**

| Month | Added | Sita's login can now |
|---|---|---|
| Start | look at balances | look at balances |
| June | send money | look at balances, send money |
| October | read reports | look at balances, send money, read reports |

*Takeaway: access was added twice and never removed.*

In October Sita's job is only to read reports, but nobody removed the old access. An access review finds "look at balances" and "send money", and removes them. "She might need it again one day" is not a reason to keep access. She can ask for it then.

**A policy for the statements app**

The policy allows one action, read files, on one set of data, the statements folder.

**The statements app's policy at work**

| Request | Result | Why |
|---|---|---|
| Read `statements/march.pdf` | Allowed | Action and data both match |
| Delete `statements/march.pdf` | Refused | The action is not allowed |
| Read `salaries/staff.pdf` | Refused | The data is not allowed |

*Takeaway: one wrong part, action or data, is enough to refuse.*

**The same bug with two different logins**

```mermaid
sequenceDiagram
    participant A as Statements app
    participant D as Database
    Note over A: A bug asks to delete March
    alt Login can read and delete
        A->>D: Delete March's transactions
        D-->>A: Done, March is gone
    else Login can only read
        A->>D: Delete March's transactions
        D-->>A: Refused, March is safe
    end
```

*Takeaway: the database checks permission, not intention.*

## Diagram

**Two questions for every request**

```mermaid
flowchart TD
    A["A login sends a request"] --> B{"Is this action allowed?"}
    B -->|No| R["Refused"]
    B -->|Yes| C{"Is it allowed on this data?"}
    C -->|No| R
    C -->|Yes| D["Allowed"]
```

*Takeaway: both the action and the data must be allowed.*

## Comparison table

**Full access or only what the job needs**

| What happens | Everything allowed | Only what the job needs |
|---|---|---|
| Chloe's login is stolen | Look at balances, send money, delete accounts | Look at balances only |
| A bug says "delete March" | March's transactions are deleted | Refused, nothing is lost |
| The statements app's login is stolen | Staff salaries can be read too | Transactions only |
| A thief tries to rent 100 computers for 48 hours | $24,000 bill | Refused |

*Takeaway: the same bad day costs far less when access is small, but what the login can read still leaks.*

**Two ways to start**

| | Give everything, remove later | Give nothing, add when needed |
|---|---|---|
| Extra access | Nobody notices it | There is none |
| Missing access | None | The person is refused and asks |
| Main problem | A stolen login can do too much | The wait, if asking is slow |

*Takeaway: a missing privilege gets noticed, an extra one does not.*

## Deep dive

**The parts in AWS**

| Part | Meaning | Statements app example |
|---|---|---|
| Principal | Who is asking | The app's role, `statements-reader` |
| Action | What they want to do | `s3:GetObject`, which means read a file |
| Resource | On what | Files in the statements folder |
| Condition | Only when | Only over https |
| Policy | The list that joins these | Attached to the role |

*Takeaway: a policy says who may do which action, on what, and when.*

**A real policy**

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "ReadStatementsOnly",
    "Effect": "Allow",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::<BUCKET_NAME>/statements/*"
  }]
}
```

One action, one folder. The `*` at the end means every file **inside that folder**, which is much narrower than `"Resource": "*"`.

**How AWS decides, for one account**

1. Start with "refused".
2. Is there a matching **Deny** in any policy? If yes, refuse. A Deny always wins.
3. Do the wider limits allow it? A company-wide limit is a service control policy (SCP). A limit on one role is a **permissions boundary**. They never give access. They only set the most a role can have.
4. Is there a matching **Allow**? If yes, allow. If not, refuse.

**Role policy and boundary together**

| Role policy | Boundary | Result |
|---|---|---|
| Allows read and delete | Allows read | Read only |
| Allows read | Allows read and delete | Read only |

*Takeaway: the result is only what both of them allow.*

**The refusal message is your best clue**

```
AccessDenied: User: arn:aws:sts::<ACCOUNT_ID>:assumed-role/statements-reader/<SESSION>
is not authorized to perform: s3:DeleteObject on resource: arn:aws:s3:::<BUCKET_NAME>/statements/march.pdf
```

It names the principal, the action and the resource. The exact words differ between services.

**The same idea in Kubernetes:** a Role lists verbs (`get`, `list`) and resources (`pods`), and a RoleBinding gives it to one service account in one namespace.

## Hands-on lab

**Task:** give the statements app only the access it needs, then see what `*` does.

Script: `policy.py`. It uses a database in memory, so nothing is saved.

**Predict first:** the rule allows only `("read", "statements")`. Which of the three requests will work?

```bash
python3 labs/least-privilege/policy.py
```

```
ALLOWED  SELECT month FROM statements -> [('March',), ('April',)]
REFUSED  DELETE FROM statements WHERE month='March' -> not authorized
REFUSED  SELECT amount FROM salaries -> access to salaries.amount is prohibited
```

The second fails on the action. The third fails on the data.

**Break it:**

```bash
python3 labs/least-privilege/policy.py --star
```

```
ALLOWED  SELECT month FROM statements -> [('March',), ('April',)]
ALLOWED  DELETE FROM statements WHERE month='March' -> []
ALLOWED  SELECT amount FROM salaries -> [(120000,)]
```

Nothing shows an error, March is gone and a salary has leaked.

**Fix it:** the app now also needs to read a table called `branches`. Add that table to the script, then add only the one rule it needs. Do not use `*`.

**Why it matters:** wide access looks like success. The only sign is that nothing is ever refused.

<details>
<summary>Show the full script: policy.py</summary>

```python
import sqlite3, sys
db = sqlite3.connect(":memory:")
db.executescript("""CREATE TABLE statements(id INTEGER, month TEXT);
INSERT INTO statements VALUES (1,'March'),(2,'April');
CREATE TABLE salaries(name TEXT, amount INTEGER);
INSERT INTO salaries VALUES ('Grace', 120000);""")
db.commit()
ALLOW = {("read", "statements")}
if "--star" in sys.argv: ALLOW = {("*", "*")}
NAMES = {sqlite3.SQLITE_READ: "read", sqlite3.SQLITE_DELETE: "delete",
         sqlite3.SQLITE_INSERT: "insert", sqlite3.SQLITE_UPDATE: "update"}

def authorize(action, table, *_):
    if action in (sqlite3.SQLITE_SELECT, sqlite3.SQLITE_TRANSACTION): return sqlite3.SQLITE_OK
    wanted = (NAMES.get(action, "other"), table)
    return sqlite3.SQLITE_OK if wanted in ALLOW or ("*", "*") in ALLOW else sqlite3.SQLITE_DENY

db.set_authorizer(authorize)
for sql in ("SELECT month FROM statements", "DELETE FROM statements WHERE month='March'",
            "SELECT amount FROM salaries"):
    try: print("ALLOWED ", sql, "->", db.execute(sql).fetchall())
    except sqlite3.DatabaseError as error: print("REFUSED ", sql, "->", error)
```

</details>

## Production failure

**Symptom:** Tuesday 2:00 am, the statements job fails with `AccessDenied`. It worked on Monday.

**Check, in this order:**

1. Read the message. Which principal, action and resource?
2. Is it the principal you expect? A job running with the wrong role is a common cause.
3. What changed? Look in the policy's code history, and in CloudTrail, the AWS record of who changed what.
4. Is it a missing Allow, or a Deny somewhere else, such as an SCP or the bucket's own policy?
5. Is the file encrypted? Then the role may also need permission to use the key.

**Cause here:** a review removed `s3:ListBucket` because it looked unused. The job uses it once a month, when it lists the folder.

**Fix:** add back that one action on that one bucket through the normal code review. **Do not** attach an administrator policy "just for tonight". Those tend to stay.

**Prevention:** before removing access, look at a period long enough to include monthly and yearly jobs. Remove access where it is easy to put back, and tell the owner first.

## Easy to get wrong

- **Read-only can still be too much.** Reading all salaries needs only read access.
- **Permission to give permissions is close to full access.** A role that can edit its own policy, or attach any role to a new computer, can give itself more.
- **An Allow does not always win.** A Deny or a boundary can still stop it.
- **A boundary gives nothing.** It only sets the most a role can have.
- **Listing and reading are different.** In S3, `ListBucket` applies to the bucket and `GetObject` to the files, so they need different resource lines.
- **In Kubernetes, creating pods is powerful.** A person who can create pods in a namespace can often reach the secrets and service accounts there.
- **`*` covers the future too.** It includes actions and resources that do not exist yet.

## Security impact

- **Stolen logins do less damage.** An attacker can do only what the stolen login can do.
- **Honest mistakes do less damage.** A bug or a wrong click is refused if the login does not have that privilege.
- **It does not remove all harm.** Whatever the login can read can still leak.
- **Read-only is not automatically safe.** If the statements app can read the whole database, a stolen login also shows staff salaries.

## Cost impact

AWS charges for every computer you rent. Suppose the statements app has a policy that allows everything, and an attacker steals its login on a Friday night. They rent 100 large computers at $5 an hour each, as an example price, and nobody notices for 48 hours:

100 x $5 x 48 = $24,000

With a policy that allows only reading the statements folder, AWS refuses to rent the computers.

## Performance impact

- **The check itself is small.** AWS does it inside each request. Choose policies for safety and clarity, not speed.
- **Changes are not instant.** IAM changes take time to reach every AWS location. A script that creates a role and uses it at once can fail, so wait and retry.
- **Your own checks can be slow.** If a service looks up permissions in a database on every request, a short cache helps. Removed access then lasts until the cache ends.
- **People's time is the larger cost.** Noah waiting from Monday to Thursday is a performance problem too. Measure how long an access request takes.

## Reliability impact

- **Asking for access is slow.** Noah asks for "read reports" on Monday and gets an answer on Thursday. He can't wait, so he uses Grace's login, which can also send money. Now Noah has access he was never given, and the record shows Grace's name for what Noah did. Least privilege needs a fast way to ask for access.
- **Old access is never removed.** People change jobs, new access is added, and the old access stays until someone removes it.
- **`*` in a policy.** Nothing is ever refused, so the app works the first time and nobody goes back to fix it.

**It also protects uptime.** A bug or a wrong command can break only what its login can reach. If each service has its own role, one stolen or broken role affects one service. That is a smaller **blast radius**.

**It can cause an outage** when needed access is removed, or was never added for a rare path such as disaster recovery. Test the recovery role before the disaster. Keep a **break-glass** role for emergencies: normally unused, short-lived, needing MFA, and raising an alert each time.

## System design trade-offs

**Five design choices**

| Decision | Option A | Option B | How to choose |
|---|---|---|---|
| Roles | One per service: small damage, more to manage | One shared: easy, large damage | One per service, made from a shared template |
| Exactness | Exact files and actions: safest, breaks when things change | A folder or prefix: a little wider, steadier | Prefix for normal data, exact for sensitive data |
| Separation | Separate AWS accounts for dev and prod: strong wall, more setup | One account with careful policies: simpler, one mistake crosses over | Separate accounts for a bank |
| Who approves | A security team for everything: careful, slow | Automatic for low risk, a person for high risk | The second, so people don't share logins |
| Access length | Always on: convenient | Only when asked for: safer, needs a tool | Only when asked for in production |

*Takeaway: choose the smaller access, then make asking for more quick.*

**For a bank platform:** one role per service, policies in code and reviewed, a company-wide limit on dangerous actions, and human production access only on request.

## Interview answer

"Least privilege means giving each person and each app only the access its job needs. I ask two questions: which actions, and on which data? It limits the damage from stolen logins and from honest mistakes such as bugs, although it does not remove all harm.

In practice I start with no access and add what is needed. I avoid `*` for actions and data in AWS policies, and I use regular access reviews to remove access that is no longer needed, for example after someone changes teams. I also make it quick to ask for access, because if it is slow, people share logins, and then the record no longer shows who did what."

## Senior cross-questions

**An app works only with `*`. How do you narrow it?**
Run it in a test account, record the calls it makes, and write a policy from those. Add rare jobs by asking the owner and reading the code. Release it in a test environment first, watch for `AccessDenied`, then go to production. AWS last accessed information helps to find what is unused.

**How do you let teams create roles without letting them become administrators?**
Require a permissions boundary on every role they create, and deny removing it. Their roles can never go past the boundary.

**What is the difference between an SCP, a boundary and a role policy?**
An SCP limits a whole account. A boundary limits one role or user. A role policy gives the access. A request must pass all of them, and any Deny ends it.

**An attacker has a read-only role. What is the damage?**
Everything that role can read, including secrets, settings and backups. I check what it can read, look at its activity in CloudTrail, end its sessions, and change any secret it could have seen.

**How do you prove least privilege to an auditor?**
Policies in code with reviews, dated access reviews showing what was removed, logs of access requests and approvals, and alerts for break-glass use.

**How do you stop this slowing developers down?**
Ready-made templates for common needs, automatic approval for low risk, clear refusal messages, and a target such as 15 minutes for a normal request.

## Deliberately not covered yet

- AWS rules for access between two accounts, and cases where a resource's own policy goes past a boundary
- Attribute-based access using tags
- Kubernetes RBAC in practice: Phase 1
- Policy checks in CI, such as OPA or Kyverno
- Zero standing production access: the next concept
- Row-level rules inside PostgreSQL

## Sources

| Topic | Source |
|---|---|
| Definition | [NIST glossary: least privilege](https://csrc.nist.gov/glossary/term/least_privilege) |
| How AWS decides | [IAM policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html) and [Allow, Deny and the default](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic_policy-eval-denyallow.html) |
| Last accessed information | [IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) |
| Changes take time | [Troubleshooting IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/troubleshoot.html) |
| Kubernetes risks | [RBAC good practices](https://kubernetes.io/docs/concepts/security/rbac-good-practices/) |
| Lab method | [Python sqlite3 `set_authorizer`](https://docs.python.org/3/library/sqlite3.html) |

Source note: opened on 2026-12-26. The lab imitates a policy with a local database. It is not AWS IAM, but the action and data questions are the same.

## Summary

- Give a login only what its job needs, for people and for apps.
- Ask two questions: which action, and which data?
- It limits the damage from stolen logins and honest mistakes.
- Start with nothing, add what is needed, and use access reviews to remove old access.
- Make asking for access fast, or people will share logins.
- In AWS, everything starts refused, an Allow opens it, and a Deny always wins.
- Before removing access, check monthly and yearly jobs too.

## Memory hook

**Picture:** Chloe's key ring holds one key, for the balances drawer. A thief who steals it can open that drawer and nothing else.

**Keywords:** action, data, review

**Sentence:** Give each login only the actions and data its job needs today, and review it regularly.
