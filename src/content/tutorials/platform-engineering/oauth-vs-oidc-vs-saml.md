---
title: "OAuth vs OIDC vs SAML"
description: "Sharing a password gives an app everything. OAuth gives it only the access it needs."
datePublished: "2026-12-25"
tags: ["identity", "security", "oauth", "oidc", "saml", "sso"]
series: {"name": "Platform Engineering", "order": 2}
sourceId: "platform-oauth-vs-oidc-vs-saml"
aiAssisted: true
---

## Short intro

Apps often need something from another system. Sometimes an app needs data, such as bank transactions. Sometimes a website needs to know who has just logged in.

OAuth, OIDC and SAML are three sets of rules for doing this without handing passwords around.

## The problem

Jack uses a budgeting app called PaisaTrack. It needs to read his bank transactions, so it asks for his bank password.

That causes two problems:

- **Too much access.** PaisaTrack only needs to read transactions, but with the password it can do everything Jack can do, including sending money.
- **No clean way to stop it.** Jack gave the same password to a tax app and a loan app. To cut off PaisaTrack he must change the password, and that cuts off all three.

## Visual map

**Sharing a password or giving a token**

```mermaid
flowchart TD
    subgraph A["Before: Jack shares his password"]
        direction LR
        A1["Jack"] -->|password| A2["PaisaTrack"] -->|can do everything| A3["Bank"]
    end
    subgraph B["After: OAuth"]
        direction LR
        B1["Jack"] -->|clicks Allow| B2["Bank"] -->|access token| B3["PaisaTrack"]
        B3 -->|can only read| B2
    end
    A ~~~ B
```

*Takeaway: the bank gives the app a limited token, and the app never sees the password.*

## Key ideas

- **OAuth:** rules that let an app get limited access to someone's data without seeing their password. It is about authorization. It was first published in 2007, and version 2 came in 2012.
- **Access token:** a long, hard-to-guess value that the app sends with each request. The bank checks whether it is real, whether it is still active, and what it allows.
- **Refresh token:** a longer-lasting token with one job, which is getting a new access token when the old one expires.
- **Expire and revoke:** a token expires when its time is up. Revoking means cancelling it early.
- **OIDC (OpenID Connect):** OAuth plus an ID token. It is about authentication. "Sign in with Google" uses it.
- **ID token:** a note, made for the app to read, that says who logged in, who issued it, which app it is for and when it expires.
- **Single sign-on (SSO):** using one login for many websites.
- **SAML:** a separate, older set of rules that also tells a website who logged in. The version used today is from 2005. Its note is called a **SAML assertion**.
- **Signature:** a value worked out from the exact words of a note, using a secret key. It shows whether the note was changed.

The app **sends** an access token to get data. It **reads** an ID token to learn who logged in.

## Example flow

**OAuth: PaisaTrack reads Jack's transactions**

1. PaisaTrack sends Jack to the bank's own page, and he logs in there.
2. The bank asks, "Allow PaisaTrack to read your transactions?" Jack clicks Allow.
3. The bank creates a long random access token. It records that the token is for PaisaTrack, customer 1002, reading transactions only, for 1 hour.
4. PaisaTrack sends the token with its request. The bank checks it and returns the transactions.
5. When the token expires, PaisaTrack uses its refresh token to get a new one. Jack does nothing.
6. If PaisaTrack tries to send $200, the bank refuses, because the token allows reading only.

**OAuth: PaisaTrack reads Jack's transactions**

```mermaid
sequenceDiagram
    participant J as Jack
    participant P as PaisaTrack
    participant B as Bank
    P->>J: Go to your bank's page
    J->>B: Logs in and clicks Allow
    B-->>P: Access token, read only, 1 hour
    P->>B: Show transactions + token
    B-->>P: Transactions
    P->>B: Send $200 + token
    B-->>P: Refused, read only
```

*Takeaway: Jack logs in at the bank, and the token allows reading only.*

**The life of an access token**

```mermaid
stateDiagram-v2
    [*] --> Active: Jack clicks Allow
    Active --> Expired: 1 hour passes
    Expired --> Active: refresh token gets a new one
    Active --> Revoked: Jack cancels early
    Revoked --> [*]
```

*Takeaway: expiring happens by itself, revoking is someone cancelling early.*

**SAML: Sita opens payroll**

1. Payroll does not know who she is, so it sends her browser to the company's login page.
2. Sita logs in there.
3. The login page writes a signed note: "This is Sita. For payroll. Valid until 9:05."
4. Her browser passes the note to payroll. Payroll checks it and lets her in.

**SAML: Sita opens payroll**

```mermaid
sequenceDiagram
    participant S as Sita's browser
    participant P as Payroll
    participant L as Company login page
    S->>P: Open payroll
    P-->>S: Go and log in first
    S->>L: Sita logs in
    L-->>S: Signed note for payroll
    S->>P: Passes on the note
    Note over P: Checks signature and time
    P-->>S: Welcome, Sita
```

*Takeaway: the browser carries the note, and the signature shows if anyone changed it.*

**OIDC** works in much the same way when Olivia clicks "Sign in with Google" in a shopping app. The app reads the ID token, finds the account linked to that Google user, and shows her orders.

## Diagram

**Which one do I need?**

```mermaid
flowchart TD
    A["What does the app need?"] -->|"Data from another system"| B["OAuth<br/>access token"]
    A -->|"To know who logged in"| C{"Does the system support only SAML?"}
    C -->|No| D["OIDC<br/>ID token"]
    C -->|Yes| E["SAML<br/>SAML assertion"]
```

*Takeaway: need data, use OAuth. Need to know who logged in, use OIDC, or SAML if that is all the system supports.*

## Comparison table

**OAuth, OIDC and SAML side by side**

| | OAuth | OIDC | SAML |
|---|---|---|---|
| Question it answers | What may this app do? | Who logged in? | Who logged in? |
| What is passed | Access token | ID token, as well as an access token | SAML assertion |
| Example | PaisaTrack reads Jack's transactions | "Sign in with Google" | Sita opens payroll at work |
| Typical use | An app needs data from another system | Newer websites and phone apps | Older work websites |

*Takeaway: OAuth is about access, while OIDC and SAML are about who logged in.*

**What each token or note is for**

| Name | Who reads or checks it | Job |
|---|---|---|
| Access token | The bank checks it | Get data |
| Refresh token | The bank checks it | Get a new access token |
| ID token | The app reads it | Learn who logged in |
| SAML assertion | The website reads it | Learn who logged in |

*Takeaway: send an access token, read an ID token.*

## Deep dive

**The official names**

| OAuth name | Meaning | In Jack's story |
|---|---|---|
| Resource owner | Owns the data and can allow access | Jack |
| Client | The app asking for access | PaisaTrack |
| Authorization server | Checks the login, asks for consent, gives out tokens | The bank's login system |
| Resource server | Holds the data and checks the token | The bank's transactions API |

*Takeaway: in Jack's story the bank plays two roles, the login system and the data API.*

OIDC calls the login system the **OpenID Provider** and the app the **Relying Party**. SAML calls them the **Identity Provider (IdP)** and the **Service Provider (SP)**. The jobs are nearly the same.

**The login flow in detail: authorization code with PKCE**

The browser is easy to spy on, so the token is not sent through it. The browser carries a short, one-time **code**. The app then swaps the code for tokens directly.

1. The app makes a random secret, the **code verifier**, and works out its SHA-256 hash, the **code challenge**.
2. The app sends the browser to the login system with the challenge:

```
https://login.example.com/authorize
  ?response_type=code
  &client_id=<CLIENT_ID>
  &redirect_uri=https://shop.example.com/callback
  &scope=openid%20profile
  &state=<RANDOM_STATE>
  &nonce=<RANDOM_NONCE>
  &code_challenge=<CODE_CHALLENGE>
  &code_challenge_method=S256
```

3. Olivia logs in there. The shop never sees her password.
4. The browser returns to `https://shop.example.com/callback?code=<CODE>&state=<RANDOM_STATE>`. The app checks that `state` is the value it sent.
5. The app sends the code and the original verifier straight to the login system. The login system hashes the verifier and compares it with the challenge.
6. The app receives an ID token, an access token and sometimes a refresh token. It checks the ID token, then starts its own session for Olivia.

**Olivia signs in to the shop with a code and PKCE**

```mermaid
sequenceDiagram
    participant O as Olivia's browser
    participant S as Shop app
    participant L as Login system
    Note over S: Makes a secret verifier and its hash
    S->>O: Go to login, with the hash and state
    O->>L: Olivia logs in
    L-->>O: One-time code and state
    O->>S: Code and state
    Note over S: Is state the one I sent?
    S->>L: Code and secret verifier
    Note over L: Does the hash match?
    L-->>S: ID token and access token
```

*Takeaway: the browser carries only a one-time code, and the tokens go straight to the app.*

**Four protections in one login**

| Value | Protects against |
|---|---|
| `state` | An attacker making Olivia's browser finish a login she did not start |
| `nonce` | An old ID token being used again |
| PKCE | A stolen code. Without the verifier, it is useless |
| Exact `redirect_uri` | The code being sent to an attacker's address |

*Takeaway: each value stops a different attack, so keep all four.*

`scope=openid` is what turns an OAuth request into an OIDC one.

**An ID token, read line by line**

It has three parts joined by dots: header, body and signature. The first two are only encoded, not encrypted, so anyone who has the token can read them.

```json
{"alg": "RS256", "kid": "key-1", "typ": "JWT"}
{"iss": "https://login.example.com",
 "sub": "user-7001",
 "aud": "<CLIENT_ID>",
 "iat": 1767000000,
 "exp": 1767000300,
 "nonce": "<RANDOM_NONCE>"}
```

**What the app must check in an ID token**

| Field | Meaning | The app must check |
|---|---|---|
| `alg`, `kid` | Signing method, and which key | The method is one the app expects. The key is one the login system publishes |
| `iss` | Who issued it | It is exactly the expected login system |
| `sub` | The user's fixed identifier | Use this to find the account, not the email |
| `aud` | Which app it is for | It contains this app's client ID |
| `exp` | When it ends | It has not passed |
| `nonce` | The value the app sent | It matches |

*Takeaway: who wrote it, who it is for and when it ends all matter.*

**The same ideas in SAML**

```xml
<saml:Issuer>https://idp.example.com</saml:Issuer>
<saml:Subject> ... InResponseTo="<REQUEST_ID>" ... </saml:Subject>
<saml:Conditions NotBefore="09:00:00Z" NotOnOrAfter="09:05:00Z">
  <saml:Audience>https://payroll.example.com</saml:Audience>
</saml:Conditions>
```

This is shortened. Real times include the date. `Issuer` matches `iss`, `Audience` matches `aud`, `NotOnOrAfter` matches `exp`, and `InResponseTo` links the answer to the request.

**When there is no user:** a nightly job uses the **client credentials** flow. It proves its own identity and gets an access token. There is no user, so there is no ID token.

## Hands-on lab

**Task:** act as the shop app. Decide which ID tokens to accept.

Script: `idtoken.py`. It makes its own throwaway keys and never contacts a real login system.

```bash
mkdir /tmp/oidc-lab && cd /tmp/oidc-lab
python3 -m venv .venv && .venv/bin/pip install 'pyjwt[crypto]'
openssl genrsa -out idp.key 2048
openssl rsa -in idp.key -pubout -out idp.pub
openssl genrsa -out other.key 2048
.venv/bin/python <PATH_TO_SCRIPT>/idtoken.py
```

**Predict first:** which of these seven will be accepted?

```
good token             ACCEPTED user-7001
edited sub             REFUSED  InvalidSignatureError: Signature verification failed
other signing key      REFUSED  InvalidSignatureError: Signature verification failed
token for another app  REFUSED  InvalidAudienceError: Audience doesn't match
wrong issuer           REFUSED  InvalidIssuerError: Invalid issuer
expired 30s ago        REFUSED  ExpiredSignatureError: Signature has expired
same, 60s leeway       ACCEPTED user-7001
```

**Break it:** remove `audience="shop-app"` from the script and add `options={"verify_aud": False}`. The payroll token is now accepted by the shop, although its signature is perfect. Put the check back.

**Why it matters:** a valid signature proves who wrote the token. It does not prove the token was meant for you.

**Clean up:** delete `/tmp/oidc-lab`.

<details>
<summary>Show the full script: idtoken.py</summary>

```python
import base64, json, time, jwt
KEY, PUB, OTHER = (open(f).read() for f in ("idp.key", "idp.pub", "other.key"))
now = int(time.time())
GOOD = {"iss": "https://login.example.com", "sub": "user-7001", "aud": "shop-app",
        "iat": now, "exp": now + 300, "nonce": "n-123"}

def check(name, token, **options):
    try:
        claims = jwt.decode(token, PUB, algorithms=["RS256"], audience="shop-app",
                            issuer="https://login.example.com", **options)
        print(f"{name:22} ACCEPTED {claims['sub']}")
    except jwt.PyJWTError as error:
        print(f"{name:22} REFUSED  {type(error).__name__}: {error}")

def make(key=KEY, **changes):
    return jwt.encode({**GOOD, **changes}, key, algorithm="RS256", headers={"kid": "key-1"})

token = make()
head, body, sig = token.split(".")
print(json.dumps(jwt.get_unverified_header(token)))
check("good token", token)
fake = base64.urlsafe_b64encode(json.dumps({**GOOD, "sub": "user-9999"}).encode()).rstrip(b"=").decode()
check("edited sub", f"{head}.{fake}.{sig}")
check("other signing key", make(OTHER))
check("token for another app", make(aud="payroll-app"))
check("wrong issuer", make(iss="https://evil.example.com"))
check("expired 30s ago", make(exp=now - 30))
check("same, 60s leeway", make(exp=now - 30), leeway=60)
```

</details>

## Production failure

**Symptom:** at 9:00 am after a release, nobody can log in to payroll. The login page itself works.

**Find where the flow stops:**

| What you see | Likely cause | Check |
|---|---|---|
| Error on the login system's page, no return to the app | Redirect address does not match | Compare `redirect_uri` with the registered one, letter by letter, including `/` at the end |
| Returns to the app, then `invalid_grant` | Code used twice, too old, or the verifier is wrong | Does the page load twice? Do all copies of the app share the login state? |
| "Signature verification failed" | The login system changed its key and the app kept the old one | Compare the token's `kid` with the published keys |
| "Expired" or "not yet valid" on fresh tokens | The server's clock is wrong | Compare the clock with a time server |
| SAML logins all fail on one day | The signing certificate was replaced or ended | Compare certificates on both sides |
| Login repeats forever | The app's session cookie is not being saved | Look at the cookie in the browser's developer tools |

*Takeaway: the place where the flow stops tells you where to look.*

**In this case:** the release changed the address from `/callback` to `/auth/callback`, but nobody registered the new one. The login system must compare the full address exactly, so it refused.

**Fix:** roll back, or register the new address. **Never** fix it by allowing `*` in redirect addresses, because that lets codes go to an attacker.

**Prevention:** keep redirect addresses in code next to the app, and run a test login after each release. Never paste real tokens into a website or a ticket while debugging.

## Easy to get wrong

- **OAuth alone is not login.** An access token says what an app may do. The ID token says who logged in.
- **A valid signature is not enough.** Issuer, audience and expiry must be checked too, as the lab shows.
- **Encoded is not encrypted.** Anyone holding an ID token can read it, so keep private details out of it.
- **Do not send an ID token to an API.** It is written for the app. APIs take access tokens.
- **Do not use email as the user's identifier.** Emails change and can be given to someone else. Use `iss` and `sub` together.
- **PKCE is not only for phone apps.** Current guidance requires it for apps that cannot keep a secret and recommends it for the rest.
- **SAML is not old OIDC.** It is a separate set of rules.
- **Logging out of one app may not log out of the others.** Each app has its own session.

## Security impact

- **A stolen token still works.** A thief can do whatever the token allows until it expires or is revoked. A token that lasts 1 hour limits the damage far more than one that lasts 1 year.
- **https protects the journey only.** Without it, an attacker who controls a cafe router can copy a token as it passes through. With it, they get only scrambled data. Once the token arrives, the app must protect it, for example by limiting who can open the file it is saved in.
- **Signatures show changes.** Sita can change "This is Sita" to "This is Liam" in her browser, but the signature will no longer match, so payroll refuses.
- **The signing key must never leak.** Anyone who has it can write a valid note for any user, on every website that trusts that login system.
- **Closing one account matters.** With SSO, closing a leaver's main account stops new logins everywhere. Sessions that are already open need to be closed too.

## Cost impact

- **Fewer passwords:** 200 staff with 10 separate logins each means 2,000 passwords to look after. With SSO, each person has one main login.
- **Fewer resets:** as an example, 100 resets a month at about $20 of staff time each is $2,000 a month.
- **SSO is not free:** login systems often charge per user, and some websites charge extra to support SSO.

## Performance impact

There are two ways to check an access token:

**Two ways to check an access token**

| Way | Speed | Weak point |
|---|---|---|
| Check the signature inside the service | No network trip, only a little computing | A revoked token works until it ends |
| Ask the login system each time (introspection) | One network trip per request | Slower, and the login system must handle all that traffic |

*Takeaway: choose between speed and quick revoking.*

As an example, 2,000 requests a second with introspection means 2,000 extra calls a second to the login system. Keeping each answer for 30 seconds removes most of them, but a revoked token may then work for up to 30 more seconds.

Published signing keys should be cached too. If a token has an unknown `kid`, fetch the keys again once, with a limit, so false tokens cannot cause endless fetching.

## Reliability impact

- **A forgotten account:** Sita leaves the company. Someone closes 9 of her 10 separate accounts and forgets payroll, so she can still log in.
- **The login system stops:** with SSO, nobody can log in to any of the websites that depend on it. People already logged in can often keep working for a while. The login system needs extra protection and a backup plan.
- **Using the wrong token:** an access token does not give an app a standard way to learn who logged in. That is the job of the ID token.

**How far an outage spreads:** the login system is one dependency shared by every app. If it stops, new logins stop everywhere. Apps that check tokens themselves keep serving people who are already in, until their tokens end.

**Ways to reduce it:**

- Run several copies of the login system in different data centres, with a tested database backup.
- Publish a new signing key before using it, and keep the old public key until every token it signed has ended.
- Watch SAML certificate end dates, and raise an alert 30 days before.
- Keep a sealed emergency account that does not depend on SSO, and raise an alert when it is used.

## System design trade-offs

**Five design choices**

| Decision | Option A | Option B | How to choose |
|---|---|---|---|
| OIDC or SAML | OIDC: JSON, suits web, phone apps and APIs | SAML: XML, common in older work systems | OIDC for new apps, SAML when the other side supports only that |
| Token check | Inside the service: fast, slow to revoke | Ask the login system: quick to revoke, slower | Inside the service with short tokens. Ask for high-risk actions |
| Token length | 5 minutes: less time for a thief, more renewals | 1 hour: fewer renewals, longer risk | Shorter for money, longer for low-risk reading |
| Browser apps | Tokens in the browser: simpler, but bad script can steal them | Tokens on a server, browser has only a cookie: safer, one more part to run | Server side for banking |
| Run it or buy it | Run Authentik: control, no fee per user, your team is on call | Buy a service: less work, a fee per user, depends on a supplier | Depends on team size and rules about where data is kept |

*Takeaway: use the stricter option where money moves.*

**For a bank platform:** Authentik as the one login system, OIDC for our own apps, SAML only for bought systems that need it, short access tokens, and the passkey asked again before money moves.

## Interview answer

"OAuth is about authorization. It lets an app get limited access to a user's data through an access token, without seeing the user's password. OIDC is built on top of OAuth and adds authentication. Its ID token tells the app who logged in. SAML is a separate, older set of rules that also tells a website who logged in, using a signed assertion, and it is common for staff logging in to work systems.

For something new I would usually choose OIDC. I would use SAML when connecting to a system that supports only SAML. In both cases I would keep tokens short-lived, use https, and protect the signing key."

## Senior cross-questions

**Why use a code? Why not return the token straight away?**
The browser's address can leak through history, logs and other sites. A code is short-lived, works once, and with PKCE is useless without the verifier.

**PKCE and `state` seem alike. Why both?**
PKCE ties the code to the app that started the login. `state` ties the returning browser to the session that started it. Current guidance allows PKCE to cover that second job too when the login system supports it, but `state` is still commonly used.

**A staff member is fired. How fast do they lose access?**
New logins stop at once. Access tokens checked inside services last until they end, so a 1-hour token could mean 1 hour. To be faster, use shorter tokens, remove refresh tokens, end app sessions, and ask the login system for high-risk actions.

**How do you change a signing key with no outage?**
Publish the new public key, wait for apps to pick it up, start signing with it, then remove the old key after its last token has ended.

**A supplier supports only SAML, and your apps use OIDC. What do you do?**
Let the central login system speak both. Staff log in once, our apps get OIDC and the supplier gets SAML. No app needs to know both.

**How does this apply to CI/CD?**
GitHub Actions can give each job an OIDC token. AWS checks its issuer, audience and `sub`, such as one repository and environment, then gives a short-lived credential. No AWS key is stored in GitHub. If the `sub` rule is too wide, other repositories could get in.

## Deliberately not covered yet

- Tokens tied to the client's own key (DPoP and mutual TLS)
- Device login, for TVs and command-line tools
- Single logout across apps
- Automatic account creation and removal (SCIM)
- Attacks on SAML's XML signatures
- Setting up Authentik: Phase 3

## Sources

| Topic | Source |
|---|---|
| Roles, code flow, client credentials | [RFC 6749, OAuth 2.0](https://www.rfc-editor.org/rfc/rfc6749) |
| PKCE | [RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) |
| Current security advice, exact redirect match | [RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) |
| Token fields and clock leeway | [RFC 7519, JWT](https://www.rfc-editor.org/rfc/rfc7519) |
| Asking the login system, caching | [RFC 7662, Token Introspection](https://www.rfc-editor.org/rfc/rfc7662) |
| ID token checks, `nonce`, key rotation | [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) |
| SAML assertion | [SAML 2.0 Technical Overview](https://docs.oasis-open.org/security/saml/Post2.0/sstc-saml-tech-overview-2.0.html) |
| CI/CD example | [GitHub Actions: OpenID Connect](https://docs.github.com/en/actions/concepts/security/openid-connect) |

Source note: opened on 2026-12-26. RFC 9700 is newer than RFC 6749, so follow it where they differ. Lab output is from a real local run.

## Summary

- Sharing a password gives an app everything. OAuth gives it only the access it needs.
- An access token is sent to get data. An ID token is read to learn who logged in.
- OIDC is OAuth plus an ID token.
- SAML does a similar job to OIDC, but it is older and separate.
- To find out which one a system uses, check its SSO settings or documentation. "Entity ID" and "ACS URL" point to SAML. "Client ID" and "Redirect URI" point to OIDC.
- A valid signature is not enough. Also check who issued the token, which app it is for and when it ends.
- The login system is shared by every app, so plan for its outage.

## Memory hook

**Picture:** Jack stands at the bank's door. He gives PaisaTrack a visitor pass, not his keys. At the next door, Olivia and Sita each show a note that says who they are.

**Keywords:** access, identity, signed note

**Sentence:** OAuth gives an app limited access, OIDC adds an ID token that says who logged in, and SAML does a similar login job with a signed assertion.
