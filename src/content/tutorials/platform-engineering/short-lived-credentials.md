---
title: "Short-lived credentials"
description: "A short-lived credential stops working by itself after a short time."
datePublished: "2026-12-25"
tags: ["security", "credentials", "access-token", "mfa", "totp", "passkeys", "aws"]
series: {"name": "Platform Engineering", "order": 4}
sourceId: "platform-short-lived-credentials"
aiAssisted: true
---

## Short intro

A credential is something you show a system to prove who you are, so it lets you in. A short-lived credential stops working by itself after a short time, such as 1 hour. If someone steals it, it is useful to them for much less time.

## The problem

Maya works at a bank. In January she gets a password that lets her read customer balances. It has no end date. In March an attacker secretly copies it. Maya notices nothing, and nobody changes it. In December, 9 months later, the attacker can still read balances.

Now change one thing. Maya's login gives her a pass that works for only 1 hour, from 9:00 am to 10:00 am. An attacker who copies it at 9:40 am can use it for 20 minutes. At 11:00 am the bank's system refuses it.

## Visual map

**How long a thief can use a stolen credential**

```mermaid
flowchart TD
    subgraph A["Password with no end date"]
        direction LR
        A1["January<br/>Maya gets it"] --> A2["March<br/>Thief copies it"] --> A3["December<br/>Still works"]
    end
    subgraph B["1-hour pass"]
        direction LR
        B1["9:00 am<br/>Maya gets it"] --> B2["9:40 am<br/>Thief copies it"] --> B3["10:00 am<br/>Ended"]
    end
    A ~~~ B
```

*Takeaway: an end time does not stop the theft, but it cuts 9 months down to 20 minutes.*

## Key ideas

- **Credential:** something that proves to a system who you are, such as a password, a passkey or an access token. A job title is not one, because anyone can know it.
- **Short-lived credential:** stops working by itself after a short time.
- **Long-lived credential:** works for months or years, or until someone changes it. A credential that ends after 2 years is still long-lived.
- **Access token:** a long piece of text given after login and sent with every request. Many websites use a **session cookie** for the same job.
- **Renewing:** getting a new credential before the old one ends. The login system first checks that the person's account is still on, which means they are still on the list of people allowed in.
- **MFA (multi-factor authentication):** a second proof at login, such as a code on a phone.
- **TOTP (time-based one-time password):** the 6-digit code in an authenticator app. The phone and the website keep the same secret and mix it with the current time, so they get the same code without talking to each other. The code changes every 30 seconds.
- **Passkey:** two matching long numbers. The private key stays with the user, in an app such as Passwords or NordPass. The public key is given to the website, and can only check an answer, not make one.
- **Phishing:** tricking someone with a fake site or message.

## Example flow

**An account is turned off**

| Time | What happens | Can Tom get in? |
|---|---|---|
| 10:00 am | Tom gets a 1-hour access token | Yes |
| 10:20 am | IT turns his account off | Yes, the token still works |
| 10:50 am | His computer asks for a new token and is refused, because his account is off | Yes, until 11:00 am |
| 11:05 am | The old token has ended | No |

*Takeaway: Tom keeps access for 40 minutes after his account is turned off.*

**An app that needs a credential**

1. The statements app has no credential in its code.
2. It runs on a computer the bank rents from AWS. The bank has allowed that computer to read the statements folder.
3. When the app needs to read files, it asks AWS for a credential.
4. AWS checks which computer is asking, and gives a credential that works for a few hours.
5. The app gets a new one before the old one ends.

The same code on a stolen laptop, or on another computer the bank has not allowed, gets nothing.

**A login with a passkey**

1. The website sends the phone a new random number.
2. Face ID checks the user and unlocks the private key on the phone.
3. The phone mixes the number with the private key and sends only the result.
4. The website checks the result with the public key, then gives a short-lived pass for the clicks that follow.

**The life of a 1-hour token**

```mermaid
stateDiagram-v2
    [*] --> Working: login
    Working --> Working: renewed, account is on
    Working --> LastToken: account turned off
    LastToken --> Ended: end time reached
    Ended --> [*]
    LastToken: Last token still works
```

*Takeaway: turning off the account stops new tokens, not the one already given out.*

**Login with a passkey**

```mermaid
sequenceDiagram
    participant U as Maya
    participant P as Her phone
    participant W as Website
    W->>P: New random number
    P->>U: Face ID?
    U-->>P: Yes
    Note over P: Private key signs the number
    P->>W: Result only
    Note over W: Public key checks it
    W-->>P: Short-lived pass
```

*Takeaway: the private key never leaves her side, so the website has no secret to lose.*

## Diagram

**From login to the last token**

```mermaid
flowchart TD
    A["Log in with a passkey, or a password and MFA"] --> B["Get a 1-hour access token"]
    B --> C["Token is sent with every request"]
    C --> D{"Has the token ended?"}
    D -->|No| E["Allowed"]
    D -->|Yes| F["Refused"]
    C --> G["Before it ends, ask for a new token"]
    G --> H{"Is the account still on?"}
    H -->|Yes| B
    H -->|No| I["No new token. The old one works until its end time"]
```

*Takeaway: renewal asks "is the account still on?", but a normal request asks only "has the token ended?"*

## Comparison table

**Long-lived or short-lived**

| | Long-lived | Short-lived |
|---|---|---|
| Works for | Months or years | Minutes or hours |
| Ends when | Someone changes it, or after a long time | By itself |
| If stolen | Useful for a long time | Useful until the end time |
| Daily work | Changed by hand | Renewed automatically |
| Depends on | People remembering | The login system working |

*Takeaway: short-lived credentials swap a long risk for a need to renew.*

**What each credential is for**

| Credential | Used for | Can a fake site pass it on? |
|---|---|---|
| Password | Login | Yes |
| 6-digit code (TOTP) | Second proof at login | Yes, while it is fresh |
| Passkey | Login | No, it is saved for the exact website address |
| Access token | Every request after login | It is not typed in, but if stolen it works until it ends |

*Takeaway: a passkey protects the login, and a short life limits a stolen token.*

## Deep dive

**The parts**

| Part | Job | AWS example |
|---|---|---|
| Workload | Needs access | The statements app |
| Proof of identity | Shows which workload is asking | The computer it runs on, or a signed token |
| Issuer | Checks the proof and gives a credential | AWS STS (Security Token Service) |
| Rules on who may ask | Decide which proof is accepted | The role's **trust policy** |
| Rules on what it may do | Limit the credential | The role's permission policy |
| Target | Checks the credential on each request | S3, where the files are |

*Takeaway: one part proves, one part issues and one part checks.*

There are two separate questions. The trust policy says **who may use this role**. The permission policy says **what the role may do**.

**The flow with times**

1. 9:00 am: the app starts. The AWS library in the app asks for a credential for the role.
2. AWS checks the trust policy, then returns four things:

```json
{
  "AccessKeyId": "<TEMP_KEY_ID>",
  "SecretAccessKey": "<TEMP_SECRET>",
  "SessionToken": "<SESSION_TOKEN>",
  "Expiration": "<TIME_1_HOUR_LATER>"
}
```

3. The app signs each request with them. The secret itself is not sent.
4. Before 10:00 am, the library gets a new set. The app does not restart.
5. After 10:00 am, AWS refuses the old set.

**How long can it be?** When a role is used through `AssumeRole`, it can be 15 minutes up to the role's own maximum, which can be set from 1 to 12 hours. If one role is used to get another role (**role chaining**), the limit is 1 hour.

**The same pattern elsewhere**

| Place | Proof | Credential |
|---|---|---|
| Kubernetes pod | Its service account | A token that Kubernetes renews automatically |
| GitHub Actions job | A signed OIDC token for that job | A temporary AWS credential, so no key is stored in GitHub |
| SSH | A login to the company system | An SSH certificate with an end time |

*Takeaway: the pattern is the same everywhere: show proof, get something that ends.*

**Turning a credential off early**

- **Token checked by its signature:** there is no central list to remove it from. Wait for its end time, or add a blocked list.
- **AWS role:** add a Deny for every credential issued before now, using `aws:TokenIssueTime`. The AWS console does this with "Revoke active sessions". New sessions still work, so fix the cause first.

## Hands-on lab

**Task:** give Maya SSH access that ends by itself.

Script: `ssh-cert.sh`. It starts a small SSH server that only your own computer can reach, then removes everything. It takes about 20 seconds.

The key line makes a certificate for Maya's key that lasts about 15 seconds:

```bash
ssh-keygen -s ca -I maya-7001 -n <USER> -V -1m:+15s maya.pub
```

`-s ca` signs it, `-I` is the name written in the log, `-n` is the user it may log in as, and `-V` is the start and end time.

**Predict first:** which of the four logins will work?

```bash
bash labs/short-lived-credentials/ssh-cert.sh
```

```
== no certificate
<USER>@127.0.0.1: Permission denied (publickey).
== fresh certificate
logged in
== same certificate, after it ended
<USER>@127.0.0.1: Permission denied (publickey).
== new certificate, wrong user name
<USER>@127.0.0.1: Permission denied (publickey).
== server log
ID maya-7001
Certificate invalid: expired
Certificate invalid: name is not a listed principal
```

**Investigate:** the user sees the same message three times. Only the server log gives the real reason. It also shows `maya-7001`, so the login has a name.

**Break it:** change `+15s` to `+52w`. Everything works, and a stolen certificate would now work for a year.

**Why it matters:** nobody had to remove Maya's access. It ended by itself.

<details>
<summary>Show the full script: ssh-cert.sh</summary>

```bash
#!/bin/bash
# Local lab: an SSH certificate that ends by itself after about 15 seconds.
# Uses only 127.0.0.1 and a temporary folder, which is deleted at the end.
set -eu
dir=$(mktemp -d); user=$(whoami); port=2299
cd "$dir"
for key in ca maya host; do ssh-keygen -q -t ed25519 -N '' -f "$key"; done
cat > sshd_config <<CONFIG
Port $port
ListenAddress 127.0.0.1
HostKey $dir/host
TrustedUserCAKeys $dir/ca.pub
AuthorizedKeysFile none
PasswordAuthentication no
KbdInteractiveAuthentication no
UsePAM no
StrictModes no
PidFile none
CONFIG
/usr/sbin/sshd -D -f "$dir/sshd_config" -E "$dir/sshd.log" & server=$!
trap 'kill $server; rm -rf "$dir"' EXIT
sleep 1

try() {
  echo "== $1"
  ssh -F none -i maya -o CertificateFile=maya-cert.pub -o IdentitiesOnly=yes -o IdentityAgent=none \
    -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null -o LogLevel=ERROR -o BatchMode=yes \
    -p $port "$user@127.0.0.1" 'echo logged in' || true
}
try "no certificate"
ssh-keygen -q -s ca -I maya-7001 -n "$user" -V -1m:+15s maya.pub
try "fresh certificate"
sleep 17
try "same certificate, after it ended"
ssh-keygen -q -s ca -I maya-7001 -n someone-else -V +5m maya.pub
try "new certificate, wrong user name"
echo "== server log"; grep -oE 'ID maya-7001|Certificate invalid: .*' sshd.log
```

</details>

## Production failure

**Symptom:** the statements app works after each restart, then fails about 1 hour later with `ExpiredToken`. Someone has set it to restart every 50 minutes.

**Check, in this order:**

1. Compare the start time and the first failure. A steady 60 minutes points to a credential that is not being renewed.
2. Which credential is the app using? `aws sts get-caller-identity` shows the role, not the secret.
3. Where did it come from? A temporary credential copied into an environment variable never renews.
4. Is the server's clock right? A wrong clock makes good credentials fail.
5. Did all apps fail together? Then look at the issuer, not at the app.

**Cause:** the start script asked for a credential once and saved it in environment variables. The library used those first and never asked for a new one.

**Fix:** remove the variables, so that the library gets credentials from the role and renews them. Then remove the 50-minute restart.

**Prevention:** run a test for longer than one credential lifetime before release. Raise an alert when renewal fails, not when the credential ends.

## Easy to get wrong

- **Short-lived does not mean harmless.** A program can copy a great deal in 5 minutes. Least privilege is still needed.
- **Temporary credentials are still secrets.** Never put them in logs, chat or code.
- **Turning off an account does not end a token already given out.**
- **A long-lived secret that fetches short-lived ones is still long-lived.** Protect or remove that first secret too.
- **An environment variable does not renew itself.**
- **Renewing at the last second is risky.** Start early, so there is time to retry.
- **Codes typed by hand can be phished.** NIST says such codes do not count as phishing-resistant. A passkey is tied to the real website.

## Security impact

- **A stolen credential is useful for less time.** It is 20 minutes instead of 9 months in Maya's example.
- **It does not stop the theft.** A stolen access token works until it ends, even if the user logged in with a passkey. The passkey protects the login, not the token.
- **It does not limit what a thief can reach.** That is the job of least privilege. A program can copy thousands of balances in a few minutes.
- **The login needs protection too.** With a stolen password alone, an attacker could keep getting new passes. MFA or a passkey stops that.
- **Passkeys resist phishing.** The phone looks for a passkey saved for the exact website address, so a fake address finds none. A TOTP code can be typed into a fake site and passed on to the real one while it is still fresh.
- **Risky actions can ask again.** A bank can ask for the passkey again before sending money, so a stolen token alone is not enough.

## Cost impact

Suppose a bank has 200 apps with long-lived credentials, and staff change each one by hand 4 times a year. With example numbers of 30 minutes per change and $80 an hour:

200 x 4 x 0.5 hours = 400 hours

400 hours x $80 = $32,000 a year

Short-lived credentials are given automatically, so this work mostly goes away. So do the mistakes and forgotten changes that come with doing it by hand.

## Performance impact

- **Getting a credential takes a network trip,** so do it once and reuse it until renewal is close. Asking on every request is slow and can reach the issuer's rate limit.
- **Shorter life means more traffic.** As an example, 1,000 app copies renewing every hour is about 17 requests a minute. Every 5 minutes, it is 200 a minute.
- **Avoid renewing together.** If 1,000 copies start at 9:00 am, they all renew together. A small random delay, called **jitter**, spreads them out.
- **Renew in the background,** so no customer request waits for it.

## Reliability impact

- **Too short.** With 1-minute passes, a login system that breaks for 10 minutes locks people out almost at once. With 1-hour passes, many can keep working.
- **Too long.** A thief, or someone who has left, keeps access for longer. Many teams choose between 15 minutes and a few hours, depending on how risky the access is.
- **A gap after an account is turned off.** The old pass works until its end time.
- **A long-lived credential in code.** Everyone with a copy of the code has the credential, and it may still work years later on a stolen laptop.

**The issuer becomes a shared dependency.** If it stops, apps keep working only until their current credential ends. Credential life is therefore also your repair time:

**How long apps survive if the issuer stops**

| Life | Renews with this much left | Time to survive an outage |
|---|---|---|
| 5 minutes | 1 minute | 1 to 5 minutes |
| 1 hour | 15 minutes | 15 to 60 minutes |
| 12 hours | 2 hours | 2 to 12 hours |

*Takeaway: longer life gives more repair time, but also more time for a thief.*

These are example settings. An app that renewed just before the outage gets the longest time.

**Ways to reduce the risk:** renew early, retry with growing waits and jitter, keep using the current credential while it is valid, use the issuer in your own region, and practise an issuer outage.

## System design trade-offs

**Four design choices**

| Decision | Option A | Option B | How to choose |
|---|---|---|---|
| Life | Minutes: small risk if stolen, depends heavily on the issuer | Hours: steadier, longer risk | Shorter for people in production, about 1 hour for normal apps |
| Turning off early | Wait for the end: simple | Check a central list: fast, adds a trip to each request | Wait for low risk, check for money |
| Issuer | The cloud's own: little to run, one cloud only | OpenBao: works everywhere, your team must run it | Cloud for AWS access, OpenBao for databases and other systems |
| Old systems | Change them to support roles: best, slow | Keep the password, but change it automatically: quicker, still a stored secret | Change it automatically now, plan to replace it |

*Takeaway: shorter is safer only if renewal is reliable.*

**For a bank platform:** no AWS keys in code or CI, one role per service, OIDC from GitHub Actions, OpenBao for database logins, and SSH certificates or no SSH at all.

## Interview answer

"Short-lived credentials stop working by themselves after a short time, such as a 1-hour access token. If one is stolen, the attacker has less time to use it. A new one is given automatically before the old one ends, but only if the account is still on.

For apps, I keep credentials out of the code. The app gets a short-lived one from AWS when it runs, based on what that computer is allowed to do.

They don't fix everything. A stolen token still works until it ends, so I add least privilege to limit what it can reach, and MFA or a passkey to protect the login. I also choose the length carefully: too long helps a thief, and too short locks people out if the login system breaks."

## Senior cross-questions

**How does an app get its first credential without a stored secret?**
The platform vouches for it. AWS knows which computer is running, Kubernetes knows which service account a pod has, and GitHub signs a token for each job. The issuer trusts the platform's proof. The difficulty of the first secret is often called the "secret zero" problem.

**A temporary credential has leaked. What do you do?**
Find which role it belongs to. Add a Deny for sessions issued before now. Look in CloudTrail at what it did. Fix the leak, because the app will soon get a new credential that could leak in the same way. Then check whether anything was created that would let the attacker return.

**The issuer is down for 30 minutes. What happens to your platform?**
Apps with more than 30 minutes left are fine. Others fail as their credentials end, and new copies cannot start, so scaling out makes it worse. I would stop releases and scaling in, then rely on early renewal.

**Why not make everything 5 minutes?**
Every app would then depend on the issuer being up nearly all the time. The gain is small if the thief only needs a minute, so I put more effort into least privilege and detection.

**How do you move 200 apps off long-lived keys?**
List the keys and when each was last used. Turn off the unused ones first. Move the riskiest apps next, a few at a time. For each, add the role, release, check that the old key is no longer used, turn it off, wait, then delete it. Block new keys with a company-wide rule so that the number only goes down.

**Changing keys every 90 days or short-lived credentials?**
Short-lived. A 90-day key can be used by a thief for up to 90 days, and each change is a chance for an outage. I use changing keys only where a system cannot do better.

## Deliberately not covered yet

- Setting up AWS roles for Kubernetes pods: Phase 5
- OpenBao and database logins: Phase 3
- Tokens tied to one client's key (DPoP and mutual TLS)
- Short-lived TLS certificates and automatic renewal
- SPIFFE, for giving identities to services
- Approval for human production access: the next concept

## Sources

| Topic | Source |
|---|---|
| Temporary credentials | [AWS IAM: temporary security credentials](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.html) |
| Length limits, role chaining | [AWS STS: AssumeRole](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRole.html) |
| Turning off sessions | [AWS IAM: revoke role sessions](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_revoke-sessions.html) |
| Roles for computers | [IAM roles for Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html) |
| Kubernetes tokens | [Service Accounts](https://kubernetes.io/docs/concepts/security/service-accounts/) |
| CI/CD | [GitHub Actions: OpenID Connect](https://docs.github.com/en/actions/concepts/security/openid-connect) |
| TOTP, 30 seconds | [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238) |
| Phishing resistance | [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html) |
| Passkeys and website address | [W3C WebAuthn Level 2](https://www.w3.org/TR/webauthn-2/) |
| SSH certificates | [ssh-keygen manual](https://man.openbsd.org/ssh-keygen.1) |

Source note: opened on 2026-12-26. Limits can change, so check the AWS pages before relying on a number. Lab output is from a real local run.

## Summary

- A short-lived credential stops working by itself after a short time.
- It limits how long a stolen credential is useful. It does not stop the theft.
- Renewal is refused when the account is off, but the old credential works until its end time.
- Keep credentials out of app code.
- Use it together with least privilege, and with MFA or a passkey.
- Renew early, retry with a random delay, and remember that credential life is also your time to repair the issuer.

## Memory hook

**Picture:** Maya holds a pass with a clock on it. At 10:00 am the clock stops and the door stays shut, even for a thief.

**Keywords:** ends, renew, account on

**Sentence:** A short-lived credential ends by itself, and a new one is given only while the account is still on.
