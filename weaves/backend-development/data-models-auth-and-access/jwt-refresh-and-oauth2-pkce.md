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
---

# JWT refresh and OAuth 2.0 PKCE

## In plain words

A JSON Web Token (JWT) packs three Base64url segments (`header.payload.signature`) carrying claims such as `sub`, `iss`, `aud`, `exp`, and `iat`. Asymmetric JWT signing lets downstream APIs verify signatures against a trusted public key (either fetched from a published **JWKS** endpoint or configured locally) while only the authorization server holds the private signing key. Because a signed JWT payload is only Base64url-encoded (not encrypted), anyone who holds the token can decode its claims, so never place secrets or sensitive personal data inside a JWT. [src:rfc-7519-jwt]

Unlike server-stored sessions that can be revoked on logout, stateless access JWTs remain valid until `exp`, so backends keep access tokens short-lived (for example, 5 to 15 minutes) and pair them with **rotating server-stored refresh tokens**. Each refresh call exchanges one opaque refresh token for a fresh access token plus a new refresh token and marks the old one spent; if a spent refresh token is replayed, the server treats reuse as a potential compromise (though network retries can also cause reuse) and revokes the active refresh tokens in that family (stateless access JWTs already issued remain valid until their short `exp` expires). [src:rfc-9700-oauth]

**OAuth 2.0** delegates scoped API authorization while **OpenID Connect (OIDC)** layers an `id_token` for user identity on top. Modern browsers, SPAs, and mobile apps use the **Authorization Code flow with PKCE**: the client sends `code_challenge = BASE64URL(SHA256(verifier))` during authorization and must submit the matching `code_verifier` at the token endpoint, so a party that intercepts only the authorization code lacks the verifier needed to redeem it. [src:rfc-7636-pkce] [src:rfc-9700-oauth]

## Picture

```quarry-visual
caption: PKCE binds authorization-code redemption to the verifier; the authorization server in this example issues a short-lived JWT and a refresh token. [src:rfc-7636-pkce] [src:rfc-9700-oauth]
alt: Sequence diagram across Client, AuthServer, and ResourceAPI showing PKCE challenge, auth code return, verifier exchange for a short-lived JWT plus refresh token, and API JWT signature and required claims validation. [src:rfc-7636-pkce] [src:rfc-9700-oauth]
drawing:
  kind: mermaid
  params:
    source: |-
      sequenceDiagram
        participant C as Client
        participant A as AuthServer
        participant API as ResourceAPI
        C->>A: /authorize + challenge
        A-->>C: Redirect + auth code
        C->>A: /token + code + verifier
        A-->>C: Short-lived JWT + refresh
        C->>API: Bearer JWT
        API-->>C: 200 OK (JWT signature verified and required claims validated)
    title: OAuth 2.0 PKCE & JWT flow
  alt: Sequence diagram showing Client sending PKCE challenge to AuthServer, receiving auth code, exchanging code and verifier for a short-lived JWT and refresh token, and calling ResourceAPI which verifies the JWT signature and required claims. [src:rfc-7636-pkce] [src:rfc-9700-oauth]
```

![Sequence diagram showing Client sending PKCE challenge to AuthServer, receiving auth code, exchanging code and verifier for a short-lived JWT and refresh token, and calling ResourceAPI which verifies the JWT signature and required claims.](./assets/diagrams/jwt-refresh-and-oauth2-pkce-picture-1.svg)

## Why it works

Pinning allowed signing algorithms, validating `iss`, `aud`, and `exp`, requiring PKCE, and revoking refresh families on reuse directly target algorithm confusion, cross-service token replay, authorization-code interception, and spent refresh-token replay. [src:rfc-9700-oauth] [src:rfc-7519-jwt]

## The rule

Verify every JWT against an explicit pinned algorithm and trusted key (locally configured or fetched via JWKS), validate `iss`, `aud` (matching a string or array entry), and `exp`, keep access JWTs short-lived, rotate server-stored refresh tokens with family revocation on reuse, and require PKCE on OAuth 2.0 Authorization Code flows. [src:rfc-7519-jwt] [src:rfc-9700-oauth]

## How to do it

1. Hardcode the allowed verification algorithm (for example `EdDSA` or `RS256`) on the server instead of trusting the unverified `alg` field inside the incoming JWT header. [src:rfc-7519-jwt]
2. Verify signature against a trusted key (local or JWKS), `exp` (expiration with tight clock skew), `iss` (expected issuer), and `aud` (this API's identifier matching the `aud` string or appearing in the `aud` array) on every request. [src:rfc-7519-jwt] [src:rfc-9700-oauth]
3. Store opaque refresh tokens hashed in the database (never plaintext) alongside a `family_id`, `used` flag, and expiration timestamp so each refresh call enforces single-use rotation and revokes the family on reuse. [src:rfc-9700-oauth]
4. When an already-used refresh token arrives, reject the call with HTTP `400` (`invalid_grant`) and revoke the active refresh tokens in that `family_id` so the user must re-authenticate. [src:rfc-9700-oauth]
5. Require `S256` PKCE challenges and exact redirect-URI matching on OAuth 2.0 authorization endpoints so authorization codes are sent only to pre-registered destinations. [src:rfc-7636-pkce] [src:rfc-9700-oauth]

## Worked example

```quarry-example
- id: backend-development/data-models-auth-and-access/jwt-refresh-and-oauth2-pkce/refresh-reuse-detection
  title: Detect spent refresh token replay and revoke the token family
  code: |
    // Simplified state machine: rt-1/rt-2 are stand-ins for opaque random tokens (omits hashing & DB storage).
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
  text: This simplified walkthrough uses incrementing strings (`rt-1`, `rt-2`) as stand-ins for opaque random refresh tokens and omits cryptographic hashing, database storage, and access-token minting to isolate family-revocation state transitions. The first refresh rotates `rt-1` into `rt-2`. When the already-spent `rt-1` is presented again, the endpoint returns HTTP `400` with `invalid_grant` and revokes `fam-1` (treating reuse as a possible compromise), so the subsequent call on `rt-2` is rejected too. [src:rfc-9700-oauth]
```

## Trace

```quarry-trace
caption: 'JWT verification and OAuth 2.0 PKCE: check the presented JWT algorithm, expiration, and audience on API calls, and verify the S256 PKCE challenge during authorization-code redemption (token refresh is a separate flow). [src:rfc-7519-jwt] [src:rfc-7636-pkce] [src:rfc-9700-oauth]'
columns:
- Check
- Attack targeted
- Failure status
rows:
- cells:
  - Pinned `alg` (e.g., `RS256`)
  - '`alg: none` or HS256/RS256 key confusion'
  - '`401 Unauthorized`'
  text: Never let the token header select the verification algorithm; reject tokens that fail verification under the pinned algorithm with `401 Unauthorized`. [src:rfc-7519-jwt]
- cells:
  - '`exp` > now'
  - Expired token replay
  - '`401 Unauthorized`'
  text: Rejects expired tokens with `401 Unauthorized` using a local clock check against `exp` without requiring a database read. [src:rfc-7519-jwt]
- cells:
  - '`aud` matches this API (string or array)'
  - Confused-deputy token minted for another service
  - '`401 Unauthorized`'
  text: When one authorization server signs JWTs for both a low-privilege notifications service and a billing API using the same JWKS key, signature validation alone passes for both; checking `aud` stops a token obtained for notifications from being replayed against billing. [src:rfc-7519-jwt] [src:rfc-9700-oauth]
- cells:
  - '`BASE64URL(SHA-256(verifier))` == `challenge`'
  - Authorization-code interception
  - '`400 invalid_grant`'
  text: Verifies that the caller redeeming the authorization code possesses the secret `code_verifier` matching the bound `code_challenge`, returning HTTP `400` (`invalid_grant`) on mismatch. [src:rfc-7636-pkce] [src:rfc-9700-oauth]
```

## The trap

Two recurring JWT bugs expose APIs in production: accepting `alg: "none"` or letting an asymmetric public key be fed into an HMAC (`HS256`) verifier, and placing secrets or sensitive personal data inside a signed JWT payload assuming signatures encrypt it (JWS is only Base64url-encoded). Also never put `access_token` in URL query strings, where proxies and logs record it in plaintext. [src:rfc-7519-jwt] [src:rfc-9700-oauth]

## Quick checks

```quarry-quick
- id: backend-development/data-models-auth-and-access/jwt-refresh-and-oauth2-pkce/qc-jwt-readable
  q: Can a client or intermediary read the JSON claims inside a standard signed JWT without knowing the signing key?
  a: Yes. Standard JWS tokens are Base64url-encoded and signed for integrity, not encrypted for confidentiality.
  why: Signatures verify integrity against tampering, not confidentiality, so secrets and private PII must never be placed in JWT payloads.
  cite: rfc-7519-jwt
- id: backend-development/data-models-auth-and-access/jwt-refresh-and-oauth2-pkce/qc-pkce-purpose
  q: Under OAuth 2.0 PKCE (`S256`), what must the caller submit to the token endpoint in addition to the authorization code, and how does the server check it?
  a: The caller submits the secret `code_verifier`. The token endpoint hashes that verifier with SHA-256, Base64url-encodes the digest, and compares it against the `code_challenge` bound to the code; a party that intercepted only the authorization code lacks the secret `code_verifier` needed to redeem it.
  why: Although the `code_challenge` may be visible on the authorization request, the `code_verifier` remains secret until redemption at `/token`.
  cite: rfc-7636-pkce
- id: backend-development/data-models-auth-and-access/jwt-refresh-and-oauth2-pkce/qc-refresh-reuse
  q: A mobile app on flaky cellular retries a timed-out refresh call with the same already-spent refresh token, triggering family revocation with HTTP `400` (`invalid_grant`). Why did a network retry trigger the same revocation path as theft, and what happens to a stateless access JWT issued 2 minutes earlier with a 10-minute `exp`?
  a: Because the authorization server cannot reliably distinguish a duplicate network retry from a stolen replay once a single-use refresh token is marked spent, it treats reuse as a potential compromise and revokes the active refresh tokens in that family (requiring re-authentication). The already-issued stateless access JWT remains accepted by downstream APIs for its remaining 8 minutes until its 10-minute `exp` expires unless an additional server-side check rejects it.
  why: Single-use refresh rotation trades occasional re-login after retry races for rapid containment of stolen refresh tokens, while keeping access JWT lifetimes short bounds the remaining window before `exp`.
  cite: rfc-9700-oauth
```
