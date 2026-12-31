---
id: "2b504e72-8c15-5999-9466-954a76879d0e"
slug: jwt-refresh-and-oauth2-pkce
title: JWT refresh and OAuth 2.0 PKCE
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: backend-development/data-models-auth-and-access/jwt-refresh-and-oauth2-pkce
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: rfc-7519-jwt
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 7519: JSON Web Token (JWT)'
    url: https://www.rfc-editor.org/rfc/rfc7519.html
    accessed: "2026-12-09"
  - id: rfc-7636-pkce
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 7636: Proof Key for Code Exchange by OAuth Public Clients (PKCE)'
    url: https://www.rfc-editor.org/rfc/rfc7636.html
    accessed: "2026-12-09"
  - id: rfc-9700-oauth
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 9700: Best Current Practice for OAuth 2.0 Security'
    url: https://www.rfc-editor.org/rfc/rfc9700.html
    accessed: "2026-12-09"
  - id: owasp-jwt
    publisher: OWASP Foundation
    title: OWASP JSON Web Token Cheat Sheet
    url: https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: owasp-oauth2
    publisher: OWASP Foundation
    title: OWASP OAuth2 Cheat Sheet
    url: https://cheatsheetseries.owasp.org/cheatsheets/OAuth2_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: ory-token-lifecycle
    publisher: Ory
    title: OAuth 2.0 Token Lifecycle Management Explained
    url: https://www.ory.com/blog/oauth-token-lifecycle-management
    accessed: "2026-12-24"
    license: All rights reserved
  - id: oauth2-simplified
    publisher: OAuth 2.0 Simplified (oauth.com, Okta)
    title: 'OAuth 2.0 Simplified: 12.6 Access Token Lifetime'
    url: https://www.oauth.com/oauth2-servers/access-tokens/access-token-lifetime/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: rfc-6749-oauth2
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 6749: The OAuth 2.0 Authorization Framework'
    url: https://www.rfc-editor.org/rfc/rfc6749.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
  - id: rfc-6750-bearer
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage'
    url: https://www.rfc-editor.org/rfc/rfc6750.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
  - id: rfc-9068-jwt-access-tokens
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 9068: JSON Web Token (JWT) Profile for OAuth 2.0 Access Tokens'
    url: https://www.rfc-editor.org/rfc/rfc9068.html#section-4
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "4. Validating JWT Access Tokens"
  - id: rfc-6819-threat-model
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 6819: OAuth 2.0 Threat Model and Security Considerations'
    url: https://www.rfc-editor.org/rfc/rfc6819.html#section-5.1.4.1.3
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "5.1.4.1.3. No Cleartext Storage of Credentials"
  - id: openid-connect-core
    publisher: OpenID Foundation
    title: OpenID Connect Core 1.0 incorporating errata set 2
    url: https://openid.net/specs/openid-connect-core-1_0.html
    accessed: "2026-12-24"
    license: OpenID Foundation copyright licence (notice in the document)
  - id: rfc-9110-http
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 9110: HTTP Semantics'
    url: https://www.rfc-editor.org/rfc/rfc9110.html#section-17.9
    accessed: "2026-12-23"
    license: IETF Trust Legal Provisions
    section: "17.9. Disclosure of Sensitive Information in URIs"
---

# JWT refresh and OAuth 2.0 PKCE

## In plain words

A signed JSON Web Token (a JWT in the JWS form) packs three Base64url segments (`header.payload.signature`) carrying claims such as `sub`, `iss`, `aud`, `exp`, and `iat`. [src:owasp-jwt] [src:rfc-7519-jwt] Asymmetric JWT signing lets downstream APIs verify signatures against a trusted public key (either fetched from a published **JWKS** endpoint or configured locally) while only the authorization server holds the private signing key. Because a signed JWT payload is only Base64url-encoded (not encrypted), anyone who holds the token can decode its claims, so never place secrets or sensitive personal data inside a JWT. [src:owasp-jwt]

Unlike server-stored sessions that can be revoked on logout, stateless access JWTs remain valid until `exp`, so backends keep access tokens short-lived (for example, 5 to 15 minutes) and pair them with **rotating server-stored refresh tokens**. [src:ory-token-lifecycle] [src:oauth2-simplified] [src:owasp-jwt] Each refresh call exchanges one opaque refresh token for a fresh access token plus a new refresh token and marks the old one spent; if a spent refresh token is replayed, the server treats reuse as a potential compromise (though network retries can also cause reuse) and revokes the active refresh tokens in that family. [src:ory-token-lifecycle] [src:rfc-9700-oauth]

**OAuth 2.0** delegates scoped API authorization while **OpenID Connect (OIDC)** layers an `id_token` for user identity on top. [src:rfc-6749-oauth2] [src:openid-connect-core] Web, single-page, and mobile apps should use the **Authorization Code flow with PKCE**: for each authorization request the client makes a new `code_verifier`, such as 32 random bytes in Base64url without padding (43 characters), and keeps it, sends `code_challenge = BASE64URL(SHA256(code_verifier))` (Base64url without `=` padding) with `code_challenge_method=S256` during authorization, and must submit the verifier itself at the token endpoint, so a party that intercepts only the authorization code lacks the verifier needed to redeem it. [src:owasp-oauth2] [src:rfc-7636-pkce]

## Picture

```quarry-visual
caption: PKCE binds authorization-code redemption to the verifier [src:owasp-oauth2]; the authorization server in this example issues a short-lived JWT and a refresh token.
alt: Sequence diagram across Client, AuthServer, and ResourceAPI showing PKCE challenge, auth code return, verifier exchange for a short-lived JWT plus refresh token, and API JWT signature and required claims validation.
drawing:
  kind: mermaid
  params:
    source: |-
      sequenceDiagram
        participant C as Client
        participant A as AuthServer
        participant API as ResourceAPI
        C->>A: /authorize + S256 challenge
        A-->>C: Redirect + auth code
        C->>A: /token + code + verifier
        A-->>C: Short-lived JWT + refresh
        C->>API: Bearer JWT
        API-->>C: 200 OK (JWT signature verified and required claims validated)
    title: OAuth 2.0 PKCE & JWT flow
  alt: Sequence diagram showing Client sending PKCE challenge to AuthServer, receiving auth code, exchanging code and verifier for a short-lived JWT and refresh token, and calling ResourceAPI which verifies the JWT signature and required claims.
```

![Sequence diagram showing Client sending PKCE challenge to AuthServer, receiving auth code, exchanging code and verifier for a short-lived JWT and refresh token, and calling ResourceAPI which verifies the JWT signature and required claims.](./assets/diagrams/jwt-refresh-and-oauth2-pkce-picture-1.svg)

## Why it works

Pinning allowed signing algorithms, validating `iss`, `aud`, and `exp`, requiring PKCE, and revoking refresh families on reuse directly target algorithm confusion, cross-service token replay, authorization-code interception, and spent refresh-token replay. [src:owasp-jwt] [src:owasp-oauth2] [src:ory-token-lifecycle]

## The rule

Verify every JWT against an explicit pinned algorithm and trusted key (locally configured or fetched via JWKS), validate `iss`, `aud` (matching a string or array entry), and `exp` (and `nbf` when present) [src:owasp-jwt] [src:rfc-9068-jwt-access-tokens], keep access JWTs short-lived, rotate server-stored refresh tokens with family revocation on reuse [src:ory-token-lifecycle], and require PKCE on OAuth 2.0 Authorization Code flows. [src:rfc-9700-oauth]

## How to do it

1. Hardcode the allowed verification algorithm (for example `ES384` or `RS256`) on the server instead of trusting the unverified `alg` field inside the incoming JWT header. [src:owasp-jwt] [src:rfc-9068-jwt-access-tokens]
2. Verify signature against a trusted key (local or JWKS), `exp` (expiration with tight clock skew), `nbf` (not valid before this time, when present), `iss` (expected issuer), and `aud` (this API's identifier matching the `aud` string or appearing in the `aud` array) on every request. For an access token that follows RFC 9068, also check that its `typ` header is `at+jwt` or `application/at+jwt`. [src:rfc-9068-jwt-access-tokens] [src:owasp-jwt]
3. Store opaque refresh tokens hashed in the database (never plaintext) alongside a `family_id`, `used` flag, and expiration timestamp so each refresh call can tell a fresh token from a spent one. Rotate in one transaction: lock the family's row, check that the family is active, mark the old token used (`WHERE token_hash = $1 AND used = false AND expires_at > now()`), and insert the successor only when that update changes a row. [src:rfc-6819-threat-model] [src:ory-token-lifecycle]
4. When an already-used refresh token arrives, reject the call with HTTP `400` (`invalid_grant`) and mark that `family_id` revoked, so no refresh token in it works again. The client must start a new authorization request, which may ask the user to sign in. [src:rfc-6749-oauth2] [src:ory-token-lifecycle]
5. Require `S256` PKCE challenges and exact redirect-URI matching (only the port of a native app's localhost address may vary) on OAuth 2.0 authorization endpoints so authorization codes are sent only to pre-registered destinations. [src:rfc-9700-oauth]

## Worked example

```quarry-example
- id: backend-development/data-models-auth-and-access/jwt-refresh-and-oauth2-pkce/refresh-reuse-detection
  title: Detect spent refresh token replay and revoke the token family
  code: |
    // Simplified state machine: rt-1/rt-2 are stand-ins for opaque random tokens (omits hashing, expiry & DB storage).
    const families = new Map([["fam-1", { active: true }]]);
    const tokens = new Map([["rt-1", { family: "fam-1", used: false }]]);

    function rotateRefresh(tokenId) {
      const rec = tokens.get(tokenId);
      if (!rec) return { status: 400, error: "invalid_grant", reason: "unknown" };
      const fam = families.get(rec.family);
      if (!fam.active) return { status: 400, error: "invalid_grant", reason: "family-revoked" };
      if (rec.used) {
        fam.active = false; // Possible compromise: revoke active tokens in family
        return { status: 400, error: "invalid_grant", reason: "reuse-detected-revoked-family" };
      }
      rec.used = true;
      const nextId = `rt-${tokens.size + 1}`;
      tokens.set(nextId, { family: rec.family, used: false });
      return { status: 200, nextRefresh: nextId };
    }

    console.log("First refresh:", JSON.stringify(rotateRefresh("rt-1")));
    console.log("Spent replay:", JSON.stringify(rotateRefresh("rt-1")));
    console.log("Next call on rt-2:", JSON.stringify(rotateRefresh("rt-2")));
  stdin: ""
  output: |
    First refresh: {"status":200,"nextRefresh":"rt-2"}
    Spent replay: {"status":400,"error":"invalid_grant","reason":"reuse-detected-revoked-family"}
    Next call on rt-2: {"status":400,"error":"invalid_grant","reason":"family-revoked"}
  text: This simplified walkthrough uses incrementing strings (`rt-1`, `rt-2`) as stand-ins for opaque random refresh tokens and omits cryptographic hashing, expiry checks, database storage, and access-token minting to isolate family-revocation state transitions. The first refresh rotates `rt-1` into `rt-2`. When the already-spent `rt-1` is presented again, the endpoint returns HTTP `400` with `invalid_grant` and revokes `fam-1` (treating reuse as a possible compromise), so the subsequent call on `rt-2` is rejected too.
```

## Trace

```quarry-trace
caption: 'Three checks that an API makes on a JWT, and the PKCE check at the token endpoint. Token refresh is left out here: the example above shows it. [src:owasp-jwt] [src:rfc-7636-pkce] [src:ory-token-lifecycle]'
columns:
- Check
- Attack targeted
- Failure status
rows:
- cells:
  - Pinned `alg` (e.g., `RS256`)
  - '`alg: none` or HS256/RS256 key confusion'
  - '`401 Unauthorized`'
  text: Never let the token header select the verification algorithm; reject tokens that fail verification under the pinned algorithm with `401 Unauthorized`. [src:owasp-jwt] [src:rfc-6750-bearer]
- cells:
  - '`exp` > now'
  - Expired token replay
  - '`401 Unauthorized`'
  text: The API needs only its own clock for this check, with no database read. [src:rfc-7519-jwt] [src:oauth2-simplified]
- cells:
  - '`aud` matches this API (string or array)'
  - Confused-deputy token minted for another service
  - '`401 Unauthorized`'
  text: When one authorization server signs JWTs for both a low-privilege notifications service and a billing API using the same JWKS key, signature validation alone passes for both; checking `aud` stops a token obtained for notifications from being replayed against billing. [src:owasp-jwt]
- cells:
  - 'PKCE `S256`: `BASE64URL(SHA-256(verifier))` == `challenge`'
  - Authorization-code interception
  - '`400 invalid_grant`'
  text: The challenge can be seen in the authorization request, but working a random verifier back out of its SHA-256 hash is not feasible. On a mismatch, no token is issued. [src:rfc-7636-pkce] [src:rfc-6749-oauth2]
```

## The trap

Two recurring JWT bugs expose APIs in production: accepting `alg: "none"`, and letting an asymmetric public key be fed into an HMAC (`HS256`) verifier. [src:owasp-jwt] Also never put `access_token` in URL query strings, where proxies and logs can record it in plaintext. [src:rfc-9700-oauth] [src:rfc-9110-http]

## Quick checks

```quarry-quick
- id: backend-development/data-models-auth-and-access/jwt-refresh-and-oauth2-pkce/qc-jwt-readable
  q: Can a client or intermediary read the JSON claims inside a standard signed JWT without knowing the signing key?
  a: Yes. Standard JWS tokens are Base64url-encoded and signed for integrity, not encrypted for confidentiality.
  why: Base64url is an encoding that uses no key, so whoever holds the token can decode its payload, while changing a claim breaks the signature.
  cite: owasp-jwt
- id: backend-development/data-models-auth-and-access/jwt-refresh-and-oauth2-pkce/qc-pkce-purpose
  q: Under OAuth 2.0 PKCE (`S256`), what must the caller submit to the token endpoint in addition to the authorization code, and how does the server check it?
  a: The caller submits the secret `code_verifier` that the client generated at random for this one request. The token endpoint hashes that verifier with SHA-256, Base64url-encodes the digest without padding, and compares it against the `code_challenge` bound to the code; a party that intercepted only the authorization code lacks the secret `code_verifier` needed to redeem it.
  why: Although the `code_challenge` may be visible on the authorization request, the `code_verifier` remains secret until redemption at `/token`.
  cite: rfc-7636-pkce
- id: backend-development/data-models-auth-and-access/jwt-refresh-and-oauth2-pkce/qc-refresh-reuse
  q: A mobile app on flaky cellular retries a timed-out refresh call with the same already-spent refresh token, triggering family revocation with HTTP `400` (`invalid_grant`). Why did a network retry trigger the same revocation path as theft, and what happens to a stateless access JWT issued 2 minutes earlier with a 10-minute lifetime?
  a: Because the authorization server cannot reliably distinguish a duplicate network retry from a stolen replay once a single-use refresh token is marked spent, it treats reuse as a potential compromise and revokes the active refresh tokens in that family (so the app must start a new authorization request). The already-issued stateless access JWT remains accepted by downstream APIs for the 8 minutes left until its `exp` time, unless an additional server-side check rejects it.
  why: Single-use refresh rotation trades an occasional extra authorization request after retry races for rapid containment of stolen refresh tokens, while keeping access JWT lifetimes short bounds the remaining window before `exp`.
  cite: rfc-9700-oauth
```
