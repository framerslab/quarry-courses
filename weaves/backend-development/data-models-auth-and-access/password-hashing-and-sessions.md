---
id: "35f6ab0b-bd27-5e11-a125-106c8871ad9d"
slug: password-hashing-and-sessions
title: Password hashing and sessions
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: backend-development/data-models-auth-and-access/password-hashing-and-sessions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: owasp-pwd
    publisher: OWASP Foundation
    title: OWASP Password Storage Cheat Sheet (Argon2id & bcrypt)
    url: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
    accessed: "2026-12-09"
  - id: owasp-session
    publisher: OWASP Foundation
    title: OWASP Session Management Cheat Sheet
    url: https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
    accessed: "2026-12-09"
  - id: mdn-cookies
    publisher: Mozilla
    title: 'MDN Web Docs: Set-Cookie header'
    url: https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: owasp-authn
    publisher: OWASP Foundation
    title: OWASP Authentication Cheat Sheet
    url: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: crackstation-hashing
    publisher: CrackStation (Defuse Security)
    title: Salted Password Hashing - Doing it Right
    url: https://crackstation.net/hashing-security.htm
    accessed: "2026-12-24"
    license: CC BY-SA 3.0
  - id: rfc-9106-argon2
    publisher: Internet Research Task Force (IRTF)
    title: 'RFC 9106: Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications'
    url: https://www.rfc-editor.org/rfc/rfc9106.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
  - id: man-shadow-5
    publisher: shadow-utils project (man7.org)
    title: 'shadow(5): shadowed password file'
    url: https://man7.org/linux/man-pages/man5/shadow.5.html
    accessed: "2026-12-23"
    license: All rights reserved
  - id: man-crypt-3
    publisher: Linux man-pages project (man7.org)
    title: 'crypt(3): password hashing'
    url: https://man7.org/linux/man-pages/man3/crypt.3.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: express-session
    publisher: Express.js (OpenJS Foundation)
    title: 'Express: session middleware (express-session)'
    url: https://expressjs.com/en/resources/middleware/session/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: drf-authentication
    publisher: Django REST framework
    title: 'Django REST framework API Guide: Authentication'
    url: https://www.django-rest-framework.org/api-guide/authentication/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: django-auth
    publisher: Django Software Foundation
    title: 'Django documentation: Using the Django authentication system'
    url: https://docs.djangoproject.com/en/6.0/topics/auth/default/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: owasp-session-fixation
    publisher: OWASP Foundation
    title: 'OWASP: Session fixation'
    url: https://community.owasp.org/attacks/Session_fixation
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: owasp-csrf
    publisher: OWASP Foundation
    title: OWASP Cross-Site Request Forgery Prevention Cheat Sheet
    url: https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: owasp-jwt
    publisher: OWASP Foundation
    title: OWASP JSON Web Token Cheat Sheet
    url: https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: wstg-session-timeout
    publisher: OWASP Foundation
    title: 'OWASP Web Security Testing Guide v4.2: Testing Session Timeout'
    url: https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/06-Session_Management_Testing/07-Testing_Session_Timeout/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: owasp-forgot-password
    publisher: OWASP Foundation
    title: OWASP Forgot Password Cheat Sheet
    url: https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
---

# Password hashing and sessions

## In plain words

Every user password must be stored as a per-user salted hash using a slow algorithm such as **Argon2id**, or **bcrypt** in older systems (cap passwords at 72 bytes there, because most implementations accept no more), rather than a fast hash like SHA-256. [src:owasp-pwd] Fast hashes let an attacker with GPUs test billions of guesses per second if a database backup leaks [src:crackstation-hashing] [src:owasp-pwd]; Argon2id consumes configured RAM and CPU cycles per guess, and pairing each password with a unique random public salt means identical passwords produce distinct stored digests (Argon2id can also take an optional separate secret key). [src:rfc-9106-argon2] [src:owasp-pwd] [src:crackstation-hashing] Like Linux, which separates hashed credentials into restricted `/etc/shadow` records with algorithm and salt parameters, web backends store encoded Argon2id strings rather than plaintext secrets. [src:man-shadow-5] [src:man-crypt-3] [src:owasp-pwd]

After a successful password check, stateful web backends generate a high-entropy cryptographically random **session ID** (at least 128 bits), store its record server-side (in SQL or Redis with idle and absolute expiration times), and send the ID in a cookie marked `HttpOnly`, `Secure`, and `SameSite=Lax` (or `Strict`). [src:owasp-authn] [src:owasp-session] [src:express-session] Always rotate the session ID immediately on login and discard any pre-login identifier: in a **session fixation** attack, an attacker plants a known pre-login session ID on the victim's browser and hijacks the authenticated session if the server reuses that same ID once the victim logs in. [src:owasp-session] [src:owasp-session-fixation] `HttpOnly` hides the cookie value from client-side JavaScript (`document.cookie`), `Secure` instructs browsers to send the cookie only over HTTPS (with a localhost exception), and `SameSite` restricts cross-site cookie attachment to mitigate cross-site request forgery (CSRF). [src:mdn-cookies]

Session authentication middleware looks up the opaque cookie ID in the server-side store on each request and attaches the verified principal before validation or handlers run. [src:express-session] [src:django-auth] [src:drf-authentication] Because every request validates against the server-side record, deleting or invalidating a session row on logout or password rotation causes subsequent requests carrying that ID to fail authentication. [src:owasp-session] [src:django-auth]

## Picture

```quarry-visual
caption: Login loads the stored Argon2id password record, uses Argon2id to derive a hash from the submitted password, compares it with the stored hash in constant time, rotates to a new cryptographically random session ID, and sets an HttpOnly, Secure cookie. [src:crackstation-hashing] [src:owasp-authn] [src:owasp-session]
alt: 'Four sequential stage tiles showing credential login: 1. Load record fetches the stored Argon2id hash; 2. Verify hash compares the hashes in constant time; 3. Rotate SID stores a new random session ID; 4. Set-Cookie sends HttpOnly and Secure flags.'
drawing:
  kind: stage_tiles
  params:
    stages:
    - - "1. Load record"
      - Stored Argon2id
    - - "2. Verify hash"
      - Const-time check
    - - "3. Rotate SID"
      - New random ID
    - - "4. Set-Cookie"
      - HttpOnly+Secure
  alt: 'Four connected stage tiles: 1. Load record (Stored Argon2id), 2. Verify hash (Const-time check), 3. Rotate SID (New random ID), and 4. Set-Cookie (HttpOnly+Secure).'
```

![Four connected stage tiles: 1. Load record (Stored Argon2id), 2. Verify hash (Const-time check), 3. Rotate SID (New random ID), and 4. Set-Cookie (HttpOnly+Secure).](./assets/diagrams/password-hashing-and-sessions-picture-1.svg)

## Why it works

A script that runs in the page can read a bearer token kept in `localStorage`, and a self-contained token such as a signed JWT has no built-in server-side revocation record wherever the browser keeps it. [src:owasp-session] [src:owasp-jwt]

## The rule

Hash passwords with Argon2id (or bcrypt) using a unique cryptographic salt [src:owasp-pwd], rotate the session ID on every login to address session fixation [src:owasp-session] [src:express-session], store sessions server-side with idle and absolute expiration times, and set `HttpOnly; Secure; SameSite=Lax` on session cookies. [src:owasp-session]

## How to do it

1. Hash every new password with Argon2id (OWASP baseline: >= 19 MiB memory, 2 iterations, 1 thread) and store the encoded string containing algorithm, parameters, salt, and digest. [src:owasp-pwd] [src:crackstation-hashing]
2. Compare computed password hashes or CSRF tokens with a constant-time equality routine rather than a short-circuiting string comparison. [src:owasp-authn] [src:owasp-csrf] [src:crackstation-hashing]
3. On every login, delete any pre-login session and store the new one with an idle and an absolute expiration time (30 minutes and 24 hours in the example below). [src:owasp-session] [src:express-session]
4. Issue the session cookie with `HttpOnly; Secure; SameSite=Lax; Path=/` and keep sensitive user data in the server-side store rather than inside the cookie. [src:owasp-session]
5. Invalidate all active sessions for a user upon password change or suspected account compromise. [src:django-auth] [src:owasp-forgot-password]

## Worked example

```quarry-example
- id: backend-development/data-models-auth-and-access/password-hashing-and-sessions/session-rotation-and-revocation
  title: Rotate random session IDs on login with expiration and revocation
  code: |
    const crypto = require("crypto");
    const sessions = new Map();

    function issueSession(userId, oldSid, nowSec) {
      if (oldSid) sessions.delete(oldSid);
      const sid = crypto.randomBytes(32).toString("hex");
      sessions.set(sid, { userId, idleUntil: nowSec + 1800, absUntil: nowSec + 86400 });
      const cookie = `sid=${sid}; HttpOnly; Secure; SameSite=Lax; Path=/`;
      return { sid, cookie };
    }

    function authenticate(sid, nowSec) {
      const rec = sessions.get(sid);
      if (!rec || nowSec >= rec.idleUntil || nowSec >= rec.absUntil) return null;
      rec.idleUntil = nowSec + 1800;
      return rec.userId;
    }

    sessions.set("sid_guest_1", { userId: "guest", idleUntil: 1900, absUntil: 86500 });
    const loginA = issueSession("u-42", "sid_guest_1", 100);
    console.log("SID hex length:", loginA.sid.length);
    console.log("Cookie flags:", loginA.cookie.split("; ").slice(1).join("; "));
    console.log("Old guest SID after login:", authenticate("sid_guest_1", 150));
    console.log("Active check:", authenticate(loginA.sid, 500));
    sessions.delete(loginA.sid);
    console.log("After logout:", authenticate(loginA.sid, 600));
    const loginB = issueSession("u-42", null, 700);
    console.log("After idle expiration:", authenticate(loginB.sid, 3000));
  stdin: ""
  output: |
    SID hex length: 64
    Cookie flags: HttpOnly; Secure; SameSite=Lax; Path=/
    Old guest SID after login: null
    Active check: u-42
    After logout: null
    After idle expiration: null
  text: Pre-storing `sid_guest_1` and rotating on login deletes the old guest ID so `authenticate("sid_guest_1", 150)` returns `null`, while issuing a fresh 256-bit random session ID (64 hex characters) with all four cookie attributes (`HttpOnly`, `Secure`, `SameSite=Lax`, and `Path=/`); deleting `loginA` on logout makes checks at `t=600` return `null`, and `loginB` issued at `t=700` returns `null` at `t=3000` once its 1800-second idle window expires.
```

## Trace

```quarry-trace
caption: Inspect how each cookie attribute behaves in a browser
columns:
- Cookie flag
- Threat mitigated
- Behavior
rows:
- cells:
  - '`HttpOnly`'
  - XSS cookie read
  - Blocks JavaScript access via `document.cookie`. [src:mdn-cookies]
  text: Page scripts cannot read or copy the cookie value for off-site replay, though an injected script running on the same origin can still trigger authenticated `fetch` calls because the browser attaches the cookie automatically to matching requests. [src:mdn-cookies] [src:owasp-session]
- cells:
  - '`Secure`'
  - Cleartext transmission
  - Requires HTTPS transport (localhost exception). [src:mdn-cookies]
  text: Anyone on the network path can read a cookie sent over plain `http://`, and with it take over the session. [src:mdn-cookies] [src:owasp-session]
- cells:
  - '`SameSite=Lax`'
  - Cross-site CSRF
  - Withholds cookie on cross-site `POST` forms while keeping top-level links working. [src:mdn-cookies]
  text: Pair with an anti-CSRF token or `Origin` check on mutating routes. [src:owasp-csrf] [src:owasp-session]
- cells:
  - '`Max-Age` + server TTL'
  - Stale sessions
  - '`Max-Age` limits how long the browser keeps the cookie; the server TTL ends the session. [src:mdn-cookies] [src:wstg-session-timeout]'
  text: Always enforce expiration on the server because HTTP clients control their cookie jar and can ignore client-side cookie expiration. [src:wstg-session-timeout]
```

## The trap

Using `SHA-256(password)` or unsalted hashes allows offline attackers to test millions of weak passwords quickly via precomputed tables and GPUs. [src:crackstation-hashing] [src:owasp-pwd] Also beware returning different error messages (`"User not found"` vs `"Wrong password"`) or skipping hash work for unknown emails, which can reveal which accounts exist. [src:owasp-authn]

## Quick checks

```quarry-quick
- id: backend-development/data-models-auth-and-access/password-hashing-and-sessions/qc-why-argon2
  q: Why is SHA-256 unsuitable for storing user passwords even when combined with a random salt?
  a: SHA-256 is designed to be fast, allowing modern GPUs to try billions of password guesses per second against a leaked database.
  why: Memory-hard algorithms like Argon2id deliberately slow down every guess and require RAM per attempt, raising cracking cost.
  cite: crackstation-hashing
- id: backend-development/data-models-auth-and-access/password-hashing-and-sessions/qc-session-fixation
  q: What attack is addressed by generating a brand-new session ID immediately after a user authenticates?
  a: Session fixation, where an attacker plants a known session ID before login and hijacks it once authenticated.
  why: The server deletes the planted ID at login and issues one the attacker never saw, so a request with the old ID finds no session.
  cite: owasp-session
- id: backend-development/data-models-auth-and-access/password-hashing-and-sessions/qc-httponly
  q: A third-party analytics script on your checkout page is compromised and runs arbitrary JavaScript in the user's browser, while a separate user clicks "Log out of all devices" after suspecting account compromise. How does an `HttpOnly; Secure` cookie backed by a server-side session store protect the checkout user and honor the logout request differently from a self-contained bearer token (such as a signed JWT) in `localStorage`?
  a: The compromised script cannot read the `HttpOnly` session cookie via `document.cookie` (unlike a token in `localStorage`, which page JavaScript can read and exfiltrate), and deleting the user's rows from the server-side session store causes subsequent requests carrying those session IDs to fail authentication immediately.
  why: While an injected script can still issue same-origin requests while the page remains open, `HttpOnly` prevents it from exfiltrating the raw credential for off-site replay; meanwhile, a self-contained bearer token has no server-side session row to delete when a user logs out of all devices, whereas an opaque token that the server looks up can be revoked there, wherever the browser keeps it.
  cite: owasp-session
```
