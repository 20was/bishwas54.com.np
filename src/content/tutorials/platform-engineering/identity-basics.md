---
title: "Identity basics"
description: "A name is not enough. Use a unique identifier that stays the same."
datePublished: "2026-12-25"
tags: ["identity", "security"]
series: {"name": "Platform Engineering", "order": 1}
sourceId: "platform-identity-basics"
aiAssisted: true
---

## Short intro

Every request to a bank raises four questions. Which customer is this about? Is it really them? Are they allowed to do this? Can we show later who did it?

Identity basics is how a system answers those four questions, for people and for programs.

## The problem

A bank in Sydney has two customers, both named Jack Wilson. One has $500. The other has $90,000.

A message reaches the bank: "I am Jack Wilson. Send $10,000 to Olivia."

The name fits both customers, so it cannot tell the bank whose money to move. It also does not prove that the sender is either Jack.

## Visual map

**Everyone goes through the same checks**

```mermaid
flowchart LR
    J["Jack<br/>customer 1002"] --> P
    S["Sita<br/>staff 7001"] --> P
    E["Statement service<br/>S-300"] --> P
    P["Prove it<br/>authentication"] --> R["Allowed?<br/>authorization"]
    R --> L["Write it down<br/>audit log"]
```

*Takeaway: people and programs follow the same steps: say who you are, prove it, then the rules decide.*

## Key ideas

- **Identity:** the record a system keeps about a person or program. The bank's record for one Jack holds his name, his phone number and the year he joined.
- **Identifier:** a unique value that points to exactly one record. One Jack is customer 1001 and the other is customer 1002. Jack can change his phone number, but his identifier stays the same.
- **Authentication:** checking that someone really is who they claim to be. A one-time code sent to Jack's phone is stronger proof than his date of birth, which other people may know.
- **Authorization:** deciding what someone is allowed to do. Even after Jack 1002 proves who he is, he cannot see account 1001, because no rule allows it.
- **Service:** a program that does a job for others. It needs its own identity too. The bank's statement service is S-300.
- **Audit log:** the list of who did what, and when.

## Example flow

Sita works at the bank. Her staff number is 7001, and a rule says "7001 may view customer balances."

1. Sita gives her identifier, 7001. The bank finds her record.
2. She proves she is Sita. Authentication passes.
3. She opens the balance of customer 1001. A rule allows it, so authorization passes.
4. The audit log records what 7001 did, and when.
5. She then tries to send $200 from that account. No rule allows it, so authorization refuses.

The statement service follows the same steps every night. It says it is S-300, proves it with a secret only it holds, and may then read names, emails and balances. It cannot change them.

**Sita views a balance, then tries to send money**

```mermaid
sequenceDiagram
    participant S as Sita (7001)
    participant B as Bank system
    participant L as Audit log
    S->>B: I am 7001, and here is my proof
    B-->>S: Logged in
    S->>B: Show balance of 1001
    B->>L: 7001 viewed 1001
    B-->>S: Balance shown
    S->>B: Send $200 from 1001
    B-->>S: Refused, no rule allows it
```

*Takeaway: she logged in once, but each request is still checked against the rules.*

## Diagram

**Three checks before the log**

```mermaid
flowchart LR
    A["Identifier<br/>Which record?"] --> B["Authentication<br/>Is it really them?"]
    B -->|Proved| C["Authorization<br/>Are they allowed?"]
    B -->|Not proved| X["Refused"]
    C -->|Rule allows it| D["Audit log<br/>Who did what, and when"]
    C -->|No rule| X
```

*Takeaway: a request must pass every check, and one "no" is enough to refuse it.*

## Comparison table

**Four words that are easy to mix up**

| Word | Question it answers | Bank example | What it does not tell you |
|---|---|---|---|
| Identifier | Which record? | 1002 | Who is calling |
| Authentication | Is it really them? | A code sent to Jack's phone | What they may do |
| Authorization | Are they allowed? | 7001 may view customer balances | Who they are |
| Audit log | Who did what, and when? | Monday 2:14 pm, 7001 sent $5,000 | Which person, if the account is shared |

*Takeaway: each word answers one question only, so a system needs all four.*

**One shared account or one each**

| | Shared "admin" | One account each |
|---|---|---|
| Who can use it | Sita, Liam and Chloe | One person |
| The log says | "admin sent $5,000" | "7001 sent $5,000" |
| Permissions | The same for all three | Only what each person needs |

*Takeaway: a shared account hides who acted.*

## Deep dive

**The parts in a real system**

| Part | Job | Example |
|---|---|---|
| Identity store | Keeps the records | A staff directory or a customer database |
| Login system | Checks proof, then gives out a session or token | Authentik |
| Caller | The person or program asking | Sita (7001), statement service (S-300) |
| Enforcement point | Stops or passes each request | A gateway, or code inside the service |
| Decision rules | Say who may do what, on which record | "7001 may view customer balances" |
| Audit log | Keeps the result | "7001 viewed 1001, allowed" |

*Takeaway: proving, deciding and recording are separate jobs.*

**One request, step by step**

1. Customer 1002 logs in. The login system checks the proof and gives the app a token.
2. The app asks for `GET /accounts/1002` and sends the token.
3. The service checks the token. This is authentication. If it fails, the answer is `401`.
4. The service compares the caller in the token (1002) with the account in the address (1002). This is authorization. If it fails, the answer is `403`.
5. The service returns the balance and writes one audit line with the caller, the account and the result.

The caller must come from the checked token. It must never come from something the caller can type, such as `?customer=1002`.

**What 401 and 403 tell you**

| Code | Meaning | Question that failed |
|---|---|---|
| 401 | I don't know who you are | Authentication |
| 403 | I know who you are, and you may not do this | Authorization |

*Takeaway: 401 means prove who you are, 403 means you are known but not allowed.*

**A useful audit line**

```
time=<TIME> caller=1002 action=read account=1001 result=403 request_id=<REQUEST_ID>
```

It names one caller, one action, one record and the result. It holds no password, token or balance. The request ID links the same request across several services.

## Hands-on lab

**Task:** a small bank API checks who is calling, but customer 1002 can read account 1001. Find it, prove it and fix it. It runs only on your own computer.

Script: `bank.py`

**Predict first:** which status code will each of the three requests return?

```bash
python3 labs/identity-basics/bank.py          # leave running, use a second terminal
curl -w '%{http_code}\n' localhost:8099/accounts/1002
curl -w '%{http_code}\n' -H 'Authorization: Bearer demo-1002' localhost:8099/accounts/1002
curl -w '%{http_code}\n' -H 'Authorization: Bearer demo-1002' localhost:8099/accounts/1001
```

**Result:**

| Request | Broken | Fixed |
|---|---|---|
| No token | 401 | 401 |
| 1002 reads 1002 | 200, balance 90000 | 200, balance 90000 |
| 1002 reads 1001 | **200, balance 500** | **403, not your account** |

*Takeaway: only the third request changes, because only the ownership check was missing.*

**Fix:** stop the server, then start it with `--fixed`. The change is one check: is the caller the owner of this account?

**Investigate:** find every past case in the audit log.

```bash
awk '{split($2,c,"="); split($3,a,"="); if (c[2]!=a[2] && $4=="result=200") print}' audit.log
```

```
09:30:51 caller=1002 account=1001 result=200
```

**Why it matters:** authentication worked perfectly in the broken version. The missing part was authorization on the record. Delete `audit.log` when you finish.

<details>
<summary>Show the full script: bank.py</summary>

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
import datetime, sys
CHECK_OWNER = "--fixed" in sys.argv
TOKENS = {"demo-1001": "1001", "demo-1002": "1002"}   # demo values, not real tokens
BALANCE = {"1001": 500, "1002": 90000}

class Bank(BaseHTTPRequestHandler):
    def do_GET(self):
        who = TOKENS.get(self.headers.get("Authorization", "").removeprefix("Bearer "))
        account = self.path.rsplit("/", 1)[-1]
        if who is None: code, body = 401, "who are you?"
        elif CHECK_OWNER and who != account: code, body = 403, "not your account"
        else: code, body = 200, f"balance {BALANCE.get(account)}"
        self.send_response(code); self.end_headers(); self.wfile.write((body + "\n").encode())
        with open("audit.log", "a") as log:
            log.write(f"{datetime.datetime.now():%H:%M:%S} caller={who} account={account} result={code}\n")
    def log_message(self, *args): pass

HTTPServer(("127.0.0.1", 8099), Bank).serve_forever()
```

</details>

## Production failure

**Symptom:** Olivia tells support she changed the number in the web address and saw another customer's balance.

**Check, in this order:**

1. Repeat it with two test customers. Never use real ones.
2. Look at the status code. `200` means the service allowed it, so this is not a login problem.
3. Search the audit log for lines where the caller and the account owner differ. This shows how many customers are affected, and since when.
4. Compare with the last release. Was a new address added without the ownership check?

**Cause:** the code checked that the caller had logged in, but not that the account was theirs. OWASP calls this Broken Object Level Authorization and lists it first in its 2023 API security list.

**Fix:** block or roll back the address first, then add the check. Keep the logs, and tell the security and privacy teams, because customer data was seen.

**Prevention:** put the ownership check in one shared place, and add a test for every address: "customer A asks for customer B's record and gets 403".

## Easy to get wrong

- **Logged in does not mean allowed.** The lab's broken version proved who the caller was and still leaked a balance.
- **Hard-to-guess identifiers are not protection.** A long random account number is harder to guess, but it still leaks through links, logs and screenshots. The check is still needed.
- **401 and 403 are different.** Mixing them up sends you to debug the wrong system.
- **Hiding a button is not authorization.** Anyone can send the request without the button. The service must check.
- **Login errors can give away accounts.** "Wrong password" tells an attacker that the account exists. Use one general message for both cases.
- **An audit log can become the leak.** Never write passwords or tokens into it.

## Security impact

- **An identifier is not proof.** Olivia can find customer number 1002 on an old letter. That tells the bank which record she means, not who she is.
- **One kind of proof can fail.** If someone else has Jack's phone, the code proves nothing. Banks often ask for a second kind of proof, such as a password.
- **Every request must be checked.** Good design alone does not keep bad programs out, because any program can try to send a request.
- **Few permissions limit the damage.** If a hacker takes over S-300, they can read names, emails and balances, which is still serious. They cannot move money.

## Cost impact

- **Direct loss:** paying the wrong person can cost the bank the full amount, such as the $10,000 in the message to Olivia.
- **Investigation time:** if $5,000 goes missing under a shared "admin" account, the bank must look into everyone who uses it. With separate accounts, it knows whose account to start with.

## Performance impact

- **The check runs on every request,** so a slow check slows everything. If each request asks a central system and that takes 20 ms, a page that makes 10 requests one after another waits 200 ms for checks alone. These are example numbers.
- **Checking a signed token inside the service avoids that trip,** but it may not notice a change until the token ends.
- **Ownership checks need the right index.** Fetching the account by its number and owner in one query is cheaper than two queries.
- **Audit writes can block.** Sending them to a queue is faster, but the system must decide what happens if the queue is full.

## Reliability impact

Sita, Liam and Chloe all log in with one shared account called "admin". On Monday, $5,000 goes missing from customer 1002's account. The audit log says "Monday 2:14 pm, admin sent $5,000."

The log cannot show which of the three did it. The bank also cannot give each person different permissions, because all three are the same identity.

The fix is one account each. The log then names one account, such as 7001, and each account gets only the permissions its owner needs.

**Other ways it fails:**

- **The login system is down.** Nobody new can get in. People with a valid token may keep working if services check tokens themselves.
- **The rules system is down.** For money and customer data, refuse the request. This is called failing closed. It protects data but causes an outage, so the rules system needs more than one copy.
- **The audit log is down.** Decide this before it happens. A bank may refuse money transfers it cannot record, while still allowing balance views and saving those records to send later.

## System design trade-offs

**Four design choices**

| Decision | Option A | Option B | How to choose |
|---|---|---|---|
| Where to check | At the gateway: one place, simple | In each service: knows who owns the record | Use both. The gateway checks the token, the service checks ownership |
| Where rules live | In each service's code: fast, but they drift apart | In a central rules service: consistent, but one more thing that can fail | Start in code with a shared library. Move out when many teams need the same rules |
| How to give access | By role, such as "support staff": easy to review | By details, such as branch or time: more exact, harder to understand | Start with roles, add details only where roles are too wide |
| Audit writes | Wait for the write: nothing is lost, slower | Send to a queue: faster, some loss possible | Wait for money movements, queue for views |

*Takeaway: be stricter with money than with views.*

**For a bank platform:** each person and service gets its own identity, the gateway checks tokens, each service checks ownership, and audit lines go to storage that the services can add to but not change.

## Interview answer

"An identifier says which record we mean, such as customer 1002. Authentication checks that the caller really is that customer. Authorization decides what they may do, so a customer who has logged in still cannot open someone else's account. An audit log records who did what, and when.

Every person and every service needs its own identity. Shared accounts make the log useless for finding who acted, and they stop us giving each one only the permissions it needs."

## Senior cross-questions

**A user is logged in but sees someone else's data. Where do you look?**
Authorization on the record. A `200` shows the service allowed it. I compare the caller in the token with the record's owner, then search the audit log for other cases.

**Why not do all checks at the gateway?**
The gateway can check the token and the address. It usually does not know who owns account 1001. Only the service with that data can check ownership.

**How do services prove who they are to each other?**
Each has its own identity and a short-lived credential. Being on the same network is not proof. NIST's zero trust guidance says location alone gives no implicit trust.

**The rules service is down. Do you allow or refuse?**
Refuse for money and customer data. Then reduce how often it happens, with several copies and a short cache of recent decisions. The cost is that a removed permission may last until the cache ends.

**How do you remove a shared admin account without an outage?**
Find who and what uses it from the logs, give each one its own identity, move them one at a time, watch for remaining use, then turn it off. Keep one sealed emergency account that raises an alert when used.

## Deliberately not covered yet

- How a password is stored safely (hashing)
- Role-based and attribute-based access in detail
- Mutual TLS and SPIFFE, for service identity
- Joiner, mover and leaver changes: Phase 3, Identity lifecycle
- How to protect an audit log from being changed: Phase 0, Audit

## Sources

| Topic | Source |
|---|---|
| Missing ownership check | [OWASP API1:2023 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) |
| General login errors | [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) |
| Network location is not proof | [NIST SP 800-207, Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) |
| Login strength and sessions | [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html) |

Source note: opened on 2026-12-26. Lab output is from a real local run. Times and costs marked as examples are not measurements.

## Summary

- A name is not enough. Use a unique identifier that stays the same.
- Knowing an identifier does not prove who someone is. That is the job of authentication.
- Proving who you are does not let you do everything. Authorization decides that.
- Give every person and every service its own identity, with only the permissions it needs.
- An audit log is only useful when each account belongs to one person or service.
- Checking the login is not enough. Check who owns the record on every request, and return 403 if it is someone else's.

## Memory hook

**Picture:** Two men named Jack Wilson stand at a bank counter. The bank asks for a number, then a code from the phone, then checks the rule book, and writes it all down.

**Keywords:** which, prove, allowed

**Sentence:** An identifier says which record, authentication proves who is calling, and authorization decides what they may do.
