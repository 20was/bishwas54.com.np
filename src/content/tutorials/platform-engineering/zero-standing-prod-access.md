---
title: "Zero standing prod access"
description: "Standing access is always on, so a thief can use it at any time."
datePublished: "2026-12-28"
tags: ["security", "production-access", "just-in-time", "break-glass", "audit-log", "aws"]
series: {"name": "Platform Engineering", "order": 5}
sourceId: "platform-zero-standing-prod-access"
aiAssisted: true
---

## Short intro

Production, or "prod", is the live system that real customers use. Zero standing prod access means nobody has production access that is always on. When there is a real problem, one engineer gets only the access the job needs, for a short time, and then it goes off.

## The problem

Anjali is an engineer at a bank. Her work account can open the live customer database, with real balances. She needs it for about 2 hours a month, to fix urgent problems.

But her access is on all the time: nights, weekends, even while she is on holiday in Pokhara. A month has about 720 hours, so for about 718 hours the access is on and she is not using it.

Anjali is honest and careful, and that does not help. If someone steals her laptop or takes over her account during those 718 hours, they can open the live database too.

## Visual map

**One month of Anjali's production access**

```mermaid
flowchart TD
    subgraph A["Standing access"]
        direction LR
        A1["Needed<br/>2 hours"] --> A2["On<br/>720 hours"] --> A3["Useful to a thief<br/>any time"]
    end
    subgraph B["Zero standing access"]
        direction LR
        B1["Needed<br/>2 hours"] --> B2["On<br/>about 2 hours"] --> B3["Useful to a thief<br/>only while it is on"]
    end
    A ~~~ B
```

*Takeaway: access that is off cannot be used by a thief.*

## Key ideas

- **Standing access:** access that stays on all the time, whether or not anyone is using it. It is already standing the day after the job is done.
- **Zero standing prod access:** on a normal day, the number of people whose production access is on is 0. It does not mean nobody can ever get in.
- **Just-in-time access:** access given only when it is needed, for a short time. AWS also calls it temporary elevated access.
- **Approver:** a second person who checks that the request is real before saying yes. Nobody approves their own request.
- **Least privilege:** give only what the job needs, such as read only. It limits **what** the access can do. Just-in-time limits **when** it is on.
- **Break-glass access:** an emergency way in that needs no approval. Using it sends an alert, everything is recorded, and someone reviews it afterwards.
- **Audit log:** a record of who did what and when, kept so it can be checked later.
- **Fails closed:** when something breaks, access ends instead of staying on.

## Example flow

**Anjali fixes wrong balances**

| Time | What happens | Is her access on? |
|---|---|---|
| 9:59 am | A normal morning | No |
| 10:00 am | Customers report wrong balances. She asks for the live database, read only, 1 hour, and says why | No |
| 10:05 am | Bikash checks that the problem is real, then approves | Yes |
| 10:20 am | She is done, so she turns it off herself | No |
| 11:05 am | If she had forgotten, it would end by itself now | No |

*Takeaway: turn it off when the job is done. The automatic end is the backup.*

**A thief sends the request**

On a quiet Tuesday, a thief has Anjali's open laptop and asks for access in her name. Bikash knows of no problem, so he **phones** her. He does not use work chat, because the thief could answer it on her laptop. The request is refused.

If Bikash clicks approve without checking, the thief gets in for up to 1 hour. An approval protects the bank only when the approver really checks.

**From request to end**

```mermaid
sequenceDiagram
    participant A as Anjali
    participant S as Access system
    participant B as Bikash
    participant D as Live database
    A->>S: Read only, 1 hour, wrong balances
    S->>B: Please check
    B->>S: Problem is real, approved
    S->>A: Access on until 11:05 am
    A->>D: Read balances
    A->>S: Done, turn it off
    S->>D: Close her connection
```

*Takeaway: one person asks, another checks, and the system turns it off.*

## Diagram

**Which way in?**

```mermaid
flowchart TD
    A["Engineer needs production"] --> B{"Is there a real job to do?"}
    B -->|No| C["No access"]
    B -->|Yes| D["Ask for only what the job needs, for a short time"]
    D --> E{"Can someone approve?"}
    E -->|Yes| F["They check, then approve"]
    E -->|"No, and it is urgent"| G["Break-glass: alert, record, review later"]
    F --> H["Do the job"]
    G --> H
    H --> I["Turn access off and close connections"]
```

*Takeaway: break-glass is the last option, not a faster option.*

## Comparison table

**Three kinds of production access**

| | Standing | Just-in-time | Break-glass |
|---|---|---|---|
| When is it on? | Always | After approval, for a short time | In an emergency only |
| Who checks first? | Nobody | An approver | Nobody |
| Who checks later? | Often nobody | The audit log can be checked | Always reviewed |
| How often used? | Any time | For normal production jobs | Rarely |
| Stolen laptop on a quiet day | Thief gets in | Thief must get past the approver | Kept apart from the laptop |

*Takeaway: just-in-time checks before, and break-glass checks after.*

## Deep dive

**The five parts**

| Part | Job | In the story |
|---|---|---|
| Requester | Asks, and says why | Anjali |
| Approver | Checks it is real, says yes or no | Bikash |
| Access system | Turns access on, and off at the end time | A tool the bank runs |
| Target | The thing being opened | Live database |
| Audit log | Records who asked, who approved, and when | Kept where engineers cannot edit it |

*Takeaway: the person who asks and the person who approves must be different.*

If Anjali could approve her own request, a thief with her laptop could too. The log would say "Anjali asked, Anjali approved", and the bank would first suspect the wrong person. The access system must enforce this rule. A policy document is not enough.

**Two ways to turn access on**

| | Way A: add and remove | Way B: a pass that ends |
|---|---|---|
| At 10:05 am | Adds Anjali to a list of people who can open the database | Gives her a short-lived credential that ends at 11:05 am |
| At 11:05 am | Must come back and remove her | Nothing to remove |
| Access system crashes at 10:30 am | She stays on the list until someone notices | Her pass still ends at 11:05 am |

*Takeaway: Way B fails closed, so a crash does not leave access on.*

**What the rule looks like in AWS**

This is a shortened permission rule. The real time is written like `2026-01-31T00:05:00Z`.

```json
{
  "Effect": "Allow",
  "Action": "rds-db:connect",
  "Resource": "<LIVE_DB_READ_ONLY_USER>",
  "Condition": {
    "DateLessThan": { "aws:CurrentTime": "<TODAY_11:05_AM>" }
  }
}
```

- **Action:** what she may do. Here, connect to a database.
- **Resource:** which one. Here, the live database, as a user that can only read.
- **Condition:** only while the time is before 11:05 am.

Delete the `Condition` part and a 1-hour access quietly becomes standing access. That is why a second person should review changes to these rules.

## Hands-on lab

There is no lab on this page. A small one is possible on a local database, but the learner chose to practise this on the real project instead.

It comes in **Phase 3: Time-limited data access**, where the practice bank gets a working flow to ask, approve and end access. Things to test there:

1. A read-only request cannot delete.
2. Nobody can approve their own request.
3. Access ends on time, even if the access system is down.
4. A connection opened before the end time is closed at the end time.
5. Break-glass works while the access system is down, and sends an alert.

## Production failure

**Symptom:** Anjali's access ended at 11:05 am. At 3:00 pm, a security alert says her laptop is still reading balances.

**Check, in this order:**

1. Is it still happening? Look at the database's list of open connections. Hers was opened at 10:10 am.
2. Stop it: close that connection.
3. Is it really her? Phone her. It could be a thief with her laptop.
4. What was read after 11:05 am? Look in the audit log.
5. Stop it happening again.

The connection is closed **before** the phone call. That is right whoever is on the laptop, and a phone call does not stop anyone reading.

**Cause:** AWS checked the rule once, when she connected. At 11:05 am the rule stopped new connections, but nobody closed the open one. It is like blocking a phone number during a call: the next call is refused, but the current call goes on until someone hangs up.

**Permission ended, connection still open**

```mermaid
flowchart LR
    A["10:10 am<br/>Connects, rule checked once"] --> B["11:05 am<br/>Rule ends"]
    B --> C["New connection<br/>Refused"]
    B --> D["Open connection<br/>Still works"]
    D --> E["Bank closes it<br/>Now it stops"]
```

*Takeaway: ending the permission and closing the connection are two separate jobs.*

**Fix:** close the connection. In PostgreSQL, `pg_stat_activity` lists the open connections and `pg_terminate_backend` closes one.

**Prevention:** make the access system close open connections at the end time, every time.

## Easy to get wrong

- **"Zero" does not mean never.** Engineers can still get in when there is a real job.
- **An old shared password can break the whole idea.** It is always on, it skips the request, and the log cannot say who used it. Remove it, or lock it away for break-glass only.
- **Approving without reading.** With 60 requests a day, a busy approver just clicks yes. More approvers alone means more people clicking. Reduce the requests first.
- **Asking for 8 hours "just in case".** Set a maximum, such as 1 hour, because people forget to turn access off.
- **Extending again and again.** More time should mean a new request and a new approval. Otherwise it slowly becomes standing access.
- **Ending the permission but not the connection.** Do both.
- **Expecting the audit log to stop an attack.** It shows what happened. It does not block anything.

## Security impact

- **A stolen laptop or login is much less useful.** On a quiet day there is no access to use.
- **The risk is smaller, not gone.** If a thief takes the laptop while access is on, they can use it until it ends.
- **Least privilege limits the damage.** With read only, a thief or a mistake cannot delete the data.
- **The access system becomes the biggest target.** It can turn on access for anyone, so protect it as strongly as production.

**Protecting the access system**

| Protection | Why |
|---|---|
| Very few admins, and they have no standing access either | Fewer accounts worth stealing |
| Passkey login for requesters and approvers | A fake site cannot steal the login |
| A second person reviews every rule change | One stolen account cannot change the rules alone |
| Audit log kept where its admins cannot edit it | An attacker cannot erase the evidence |

*Takeaway: zero standing access moves the risk into the access system.*

## Cost impact

Asking a person to approve costs staff time. With example numbers of 400 requests a month, 10 minutes each, at $90 an hour:

400 x 10 minutes = 4,000 minutes, about 66.7 hours

66.7 hours x $90 = about $6,000 a month

If 250 of those are low risk and approved automatically, 150 are left, and the cost is about $2,250 a month. Approvers also have fewer to read, so they can read them properly.

Slow access has a cost too. If failed payments cost $500 a minute, a 20-minute wait for approval costs $10,000.

## Performance impact

This control does not slow customer requests in the examples here. What it slows is **people**: the time from asking to getting in.

- Measure how long approval takes, above all at night. Under 5 minutes is a sensible target to start with.
- Have a second person on duty at night who can approve.
- Or give the engineer on duty limited access automatically while a real incident is open. It must still be short and recorded.

If the normal path is slow, people look for ways around it.

## Reliability impact

- **No approver awake.** Card payments fail at 3:00 am and approvers do not answer. Break-glass avoids waiting until 8:00 am.
- **The access system is down.** Nobody can ask or approve. If break-glass is a page inside the same system, it is down too.

**Keep the emergency path separate**

```mermaid
flowchart TD
    subgraph A["Bad: one failure stops both"]
        direction LR
        A1["Access system down"] --> A2["Requests stop"]
        A1 --> A3["Break-glass stops"]
    end
    subgraph B["Good: separate"]
        direction LR
        B1["Access system down"] --> B2["Requests stop"]
        B3["Separate login, kept safe"] --> B4["Break-glass works"]
    end
    A ~~~ B
```

*Takeaway: the emergency path must not depend on the thing that can fail.*

Keep the separate path safe:

- Store it in a sealed place, or need two people to open it.
- Do not use the same login system.
- Send the alert through a channel that also works when the access system is down.
- Change the login after each use.
- Practise it, for example every 3 months.

## System design trade-offs

**Who approves what?**

| Request | Approval | Why |
|---|---|---|
| Read error messages with no customer data | Automatic | Low risk, and it saves time |
| Read customer balances | One person | Private data |
| Delete rows from the payments table | A second person reviews the exact command, and there is a backup. Better: a reviewed script | Damage is hard to undo |

*Takeaway: the riskier the action, the more checking it gets.*

**Other choices**

| Decision | Option A | Option B | How to choose |
|---|---|---|---|
| Turning access on | Add to a list, remove later | A pass that ends by itself | The pass, because it fails closed |
| Length | Short: less risk, more asking again | Long: less asking, more unused time | A maximum such as 1 hour, off when done |
| Night approval | A second person on duty | Automatic, limited access during a real incident | Depends on team size and how fast you must act |

*Takeaway: make the safe path fast, so nobody wants to go around it.*

**Moving 40 engineers off standing access**

```mermaid
flowchart TD
    A["1. Look: who used access in the last 90 days?"] --> B["2. Tell the 28 who did not, then remove theirs"]
    B --> C["3. Build and test the request path and break-glass"]
    C --> D["4. Move the other 12, a few at a time"]
    D --> E["5. Remove shared passwords and block new standing access"]
```

*Takeaway: build the new way in before closing the old one.*

## Interview answer

"Nobody has production access that is always on. When there is a real problem, an engineer asks for only what the job needs, a teammate checks and approves it, and it ends by itself after a short time. So a stolen laptop or login is much less useful to a thief.

For emergencies with no approver, there is a break-glass path. It is separate from the access system, and it is alerted, recorded and reviewed.

Two things are easy to miss. Ending the permission does not close a connection that is already open, so I do both. And the access system becomes the biggest target, so I protect it as strongly as production itself."

## Senior cross-questions

**All 40 engineers have standing access. Your manager wants it gone today. What do you do?**
Not all at once, because the next urgent problem could not be fixed. First find who used it in the last 90 days. Remove the unused access, build and test the request path and break-glass, then move people in small groups. Last, remove shared passwords and block new standing access. An end date on existing access is a good early step.

**An engineer waited 20 minutes for approval at 2:00 am while payments failed. Are they right to complain?**
Yes, 20 minutes is too slow. I would fix the approval path, not remove the control: a second person on duty, or limited automatic access during a real incident. Break-glass covers that night, but it should stay rare. Then I would measure approval time.

**The access system is down and break-glass is a page inside it. What is wrong?**
One failure takes out both. Break-glass must be outside, with its own login, its own alert and regular practice.

**Engineers have no standing access now. What does an attacker go for?**
The access system, because it can turn on access for anyone. Break-glass is the next target, because it skips approval. I would limit admins, use passkeys, need a second person for rule changes, and keep the audit log where admins cannot edit it.

**Approvals cost $6,000 a month. How do you cut that safely?**
Approve low-risk requests automatically, such as reading error messages with no customer data. Keep a person for customer data, and stronger review for deletes.

## Deliberately not covered yet

- Building the ask, approve and end flow: Phase 3, Time-limited data access
- Setting up AWS roles and permission rules: Phase 5, AWS IAM basics
- What to record in an audit log and how to protect it: the Audit concept in this phase
- Which data counts as sensitive: the next concept, Data classification
- Access for apps and CI/CD, which are not people
- Comparing ready-made access tools

## Sources

| Topic | Source |
|---|---|
| Just-in-time access | [AWS IAM Identity Center: temporary elevated access](https://docs.aws.amazon.com/singlesignon/latest/userguide/temporary-elevated-access.html) |
| Approval, start and end dates | [Microsoft Entra: Privileged Identity Management](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure) |
| Emergency access process | [AWS Well-Architected: SEC03-BP03](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_permissions_emergency_process.html) |
| Separate emergency accounts, test every 90 days | [Microsoft Entra: emergency access accounts](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access) |
| Break-glass, approval by several people, auditing | [Google: Building Secure and Reliable Systems, chapter 5](https://google.github.io/building-secure-and-reliable-systems/raw/ch05.html) |
| Database connect rule | [Amazon RDS: IAM policy for database access](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.IAMPolicy.html) |
| Login is checked only when connecting | [Amazon RDS: IAM database authentication](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.html) |
| Rule with an end time | [AWS IAM: access based on date and time](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_examples_aws-dates.html) |
| Closing a connection | [PostgreSQL: system administration functions](https://www.postgresql.org/docs/current/functions-admin.html) |
| Least privilege | [NIST glossary](https://csrc.nist.gov/glossary/term/least_privilege) |

Source note: opened on 2026-12-28. Costs and times in the examples are made up to show the idea.

## Summary

- Standing access is always on, so a thief can use it at any time.
- Zero standing prod access means nobody's production access is on until there is a real job.
- Ask for only what the job needs, have a second person check, and end it when done.
- Use access that ends by itself, and also close open connections.
- Keep break-glass separate, alerted, recorded, reviewed and practised.
- Protect the access system as strongly as production.

## Memory hook

**Picture:** Anjali's laptop is stolen on a quiet Tuesday. The thief opens it, and the live database says no, because nobody's access is on today.

**Keywords:** ask, check, ends

**Sentence:** Nobody has production access that is always on; you ask, someone checks, and it ends by itself.
