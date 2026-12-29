---
id: "35d687ed-d248-57fc-915e-d2c0ff8d0915"
slug: api-security-and-testing-pyramids
title: API security and contract tests
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: backend-development/security-observability-and-scaling/api-security-and-testing-pyramids
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: owasp-api
    publisher: OWASP Foundation
    title: OWASP API Security Top 10 (2023) (API3 BOPLA & API7 SSRF)
    url: https://api-security.owasp.org/
    accessed: "2026-12-09"
  - id: owasp-ssrf
    publisher: OWASP Foundation
    title: OWASP Server-Side Request Forgery Prevention Cheat Sheet
    url: https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html
    accessed: "2026-12-09"
  - id: helsinki-fso
    publisher: University of Helsinki
    title: 'Full Stack Open: Testing Backend APIs'
    url: https://fullstackopen.com/en/
    accessed: "2026-12-09"
  - id: harvard-cs50w
    publisher: Harvard University
    title: 'Harvard CS50W: Testing and CI/CD'
    url: https://cs50.harvard.edu/web/
    accessed: "2026-12-09"
---

# API security and contract tests

## In plain words

Defending an API beyond BOLA addresses two other OWASP API Security Top 10 (2023) categories: **Broken Object Property Level Authorization (OWASP API3)**, which covers both **mass assignment** on input and **excessive data exposure** on output, and **Server-Side Request Forgery (SSRF, OWASP API7)**. Allowlist DTO validation restricts writable properties at the middleware boundary, while server-side ownership checks enforce object authorization during data access. Never spread `req.body` directly into an ORM update (`User.update(req.body)`) and never serialize raw database rows directly to clients without an explicit output allowlist (excluding `password_hash` and internal flags). [src:owasp-api] [src:owasp-ssrf]

Whenever a backend fetches a user-supplied URL (such as webhook targets, link previews, or avatar imports), **SSRF** lets an attacker point the server at `http://127.0.0.1:6379` or cloud metadata `http://169.254.169.254/latest/meta-data/`. Defend against SSRF by allowing only `https://`, resolving DNS before connecting, blocking loopback (`127.0.0.0/8`, `::1`), RFC 1918 private ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), and link-local (`169.254.0.0/16`) IPs, connecting directly to that validated IP (because letting the HTTP client run a second DNS lookup allows DNS rebinding to switch the answer to a private address before the socket opens), and disabling automatic redirects that jump onto private addresses (or re-validating every redirect target). [src:owasp-ssrf]

Automated backend test suites build on modular ES tests by driving real HTTP routes, middleware, and test databases rather than mocking away SQL queries or authorization guards. Running integration tests against a real database instance exercises SQL parameters, constraint enforcement, and migrations that mocked repositories skip, while **OpenAPI contract tests** verify that exercised response statuses and JSON fields conform to the published specification. [src:helsinki-fso] [src:harvard-cs50w]

## Picture

```quarry-visual
caption: 'Four verification layers: input/output allowlists, SSRF egress IP checks, real-database integration tests, and OpenAPI schema checks. [src:owasp-api] [src:owasp-ssrf]'
alt: 'Four sequential stage tiles: 1. Allowlist (Block mass edit), 2. Egress guard (Block SSRF IPs), 3. Integration (Real HTTP + SQL), and 4. OpenAPI test (Check responses). [src:owasp-api] [src:owasp-ssrf]'
drawing:
  kind: stage_tiles
  params:
    stages:
    - - "1. Allowlist"
      - Block mass edit
    - - "2. Egress guard"
      - Block SSRF IPs
    - - "3. Integration"
      - Real HTTP + SQL
    - - "4. OpenAPI test"
      - Check responses
  alt: 'Four stage tiles: 1. Allowlist (Block mass edit), 2. Egress guard (Block SSRF IPs), 3. Integration (Real HTTP + SQL), and 4. OpenAPI test (Check responses). [src:owasp-api] [src:owasp-ssrf]'
```

![Four stage tiles: 1. Allowlist (Block mass edit), 2. Egress guard (Block SSRF IPs), 3. Integration (Real HTTP + SQL), and 4. OpenAPI test (Check responses).](./assets/diagrams/api-security-and-testing-pyramids-picture-1.svg)

## Why it works

Unit tests that mock out the router, validator, and database pass even when SQL syntax is broken, auth middleware is missing, or a serializer exposes `password_hash`. Running integration tests across the real HTTP-to-database path exercises those layers directly for the scenarios and assertions covered in CI. [src:helsinki-fso]

## The rule

Use explicit input and output DTO allowlists, validate resolved IP addresses against private/loopback/metadata CIDR blocks on every outbound user URL fetch (repeating checks on redirects), and pair real HTTP + database integration tests with OpenAPI contract assertions. [src:owasp-api] [src:owasp-ssrf]

## How to do it

1. Pick allowed writable fields explicitly (`const { displayName, bio } = validated`) before passing data to `UPDATE`, and project explicit public response fields on every `SELECT`. [src:owasp-api]
2. Centralize every user-supplied URL fetch inside one shared egress-guard helper that rejects non-`https` schemes, pins the validated IP on the outbound socket while preserving TLS SNI and `Host` verification, enforces short connect and read timeouts, and either disables automatic redirects or validates each redirect destination before opening the socket for that hop. [src:owasp-ssrf]
3. Return generic error messages (`Internal server error`) on unexpected `500` responses rather than including stack traces, SQL table names, or framework versions in the HTTP body. [src:owasp-api]
4. Write integration tests covering both happy paths (`200`/`201`) and security negatives (`401` unauth, `403`/`404` cross-tenant BOLA, `422` mass assignment). [src:helsinki-fso] [src:owasp-api]
5. Validate integration-test HTTP responses against your OpenAPI JSON schemas in CI to detect contract drift on the exercised routes and cases. [src:helsinki-fso]

## Worked example

```quarry-example
- id: backend-development/security-observability-and-scaling/api-security-and-testing-pyramids/ssrf-and-dto-guard
  title: Validate resolved SSRF destinations and enforce input/output DTO allowlists
  code: |
    function isPrivateIPv4(ip) {
      const parts = ip.split(".").map(Number);
      if (parts.length !== 4 || parts.some((n) => !Number.isInteger(n) || n < 0 || n > 255)) return true;
      const [a, b] = parts;
      return a === 10 || a === 127 || (a === 169 && b === 254) || (a === 172 && b >= 16 && b <= 31) || (a === 192 && b === 168);
    }

    const dns = new Map([["meta.evil", "169.254.169.254"], ["api.example.com", "93.184.216.34"]]);
    function checkOutboundUrl(rawUrl) {
      const u = new URL(rawUrl);
      if (u.protocol !== "https:") return { allowed: false, reason: "non-https" };
      const ip = dns.get(u.hostname) || u.hostname;
      return { allowed: !isPrivateIPv4(ip), resolvedIp: ip };
    }

    function pickProfileUpdate(body) {
      const out = {};
      if (typeof body.displayName === "string") out.displayName = body.displayName.slice(0, 80);
      return out;
    }

    function toPublicProfile(row) {
      return { id: row.id, displayName: row.displayName };
    }

    console.log("meta.evil:", JSON.stringify(checkOutboundUrl("https://meta.evil/latest")));
    console.log("api.example.com:", JSON.stringify(checkOutboundUrl("https://api.example.com/hook")));
    console.log("Input DTO:", JSON.stringify(pickProfileUpdate({ displayName: "Ada", role: "admin" })));
    console.log("Output DTO:", JSON.stringify(toPublicProfile({ id: 1, displayName: "Ada", passwordHash: "argon2..." })));
  stdin: ""
  output: |
    meta.evil: {"allowed":false,"resolvedIp":"169.254.169.254"}
    api.example.com: {"allowed":true,"resolvedIp":"93.184.216.34"}
    Input DTO: {"displayName":"Ada"}
    Output DTO: {"id":1,"displayName":"Ada"}
  text: 'This unit-level helper simulation resolves `meta.evil` to link-local IP `169.254.169.254` and rejects it while allowing `93.184.216.34`; `pickProfileUpdate` drops `role: "admin"` on input and `toPublicProfile` excludes `passwordHash` on output (production services pair these helpers with live DNS/redirect checks plus real-DB integration and OpenAPI contract tests). [src:owasp-ssrf] [src:owasp-api]'
```

## Trace

```quarry-trace
caption: Match each test layer in a backend test pyramid to the bugs it targets
columns:
- Test layer
- What runs
- Bugs caught
rows:
- cells:
  - Unit test
  - Pure helpers (backoff, parsers, validators)
  - Calculation errors and boundary-condition bugs.
  text: Exercises pure domain logic in isolation without database or network setup. [src:helsinki-fso]
- cells:
  - Integration test
  - Real HTTP router + middleware + real test DB
  - Missing auth guards, BOLA, SQL errors, constraint bugs.
  text: Checks how HTTP routing, middleware, and SQL queries work together in the test environment (and exercises migrations when the test suite runs them), without claiming the deployed setup behaves identically. [src:helsinki-fso]
- cells:
  - Contract test
  - Live responses checked against OpenAPI schema
  - Missing fields, type drift, undocumented status codes.
  text: Checking live responses against OpenAPI verifies conformance for the cases exercised; frontend and SDK compatibility requires separate verification. [src:helsinki-fso]
- cells:
  - Security negative test
  - Cross-tenant IDs, private SSRF IPs, extra keys
  - BOLA, SSRF, and mass-assignment regressions.
  text: Verifies that the tested negative security cases continue returning expected rejections across refactors. [src:owasp-api]
```

## The trap

Checking only the hostname string against `"localhost"` or `"127.0.0.1"` fails to stop SSRF because an attacker can register an external domain whose DNS A or AAAA record resolves to `127.0.0.1`, `::1`, or `169.254.169.254`. Always validate the resolved destination IP against private, loopback, and link-local CIDR blocks rather than filtering raw hostname strings. [src:owasp-ssrf]

## Quick checks

```quarry-quick
- id: backend-development/security-observability-and-scaling/api-security-and-testing-pyramids/qc-ssrf-dns
  q: An avatar-import route resolves `https://partner.example/pic.png` to public IP `93.184.216.34`, passes its CIDR check, and then passes the original URL string to an HTTP client that re-resolves DNS and follows HTTP redirects by default. What two SSRF gaps remain?
  a: First, a second DNS lookup allows DNS rebinding to switch the answer to a private IP before the socket connects; connect directly to the checked IP instead. Second, automatic redirect following can jump from a public host to an internal address; disable redirects or re-validate each redirect hop's scheme and resolved IP.
  why: Egress validation checks the IP before opening a connection, so the HTTP client opens the socket directly to that checked IP (without a second DNS lookup) and validates each redirect target's scheme and resolved IP before opening the socket for the next hop.
  cite: owasp-ssrf
- id: backend-development/security-observability-and-scaling/api-security-and-testing-pyramids/qc-bopla
  q: What are the two halves of OWASP API Security Top 10 (2023) API3 (Broken Object Property Level Authorization)?
  a: Mass assignment on input (letting callers write restricted fields) and excessive data exposure on output (returning private fields like `password_hash`).
  why: Explicit input allowlists restrict which properties callers can write, and explicit output allowlists restrict which columns responses serialize.
  cite: owasp-api
- id: backend-development/security-observability-and-scaling/api-security-and-testing-pyramids/qc-real-db-tests
  q: 'Your team ships three changes: (1) a backoff-delay calculator function, (2) a new `POST /v1/orders` route enforcing a database foreign key and tenant authorization, and (3) a renamed JSON response field on `/v1/orders`. Which test layer targets each change, and why would mocking the database on change (2) create a blind spot?'
  a: Test (1) with a pure unit test, (2) with a real-HTTP and real-database integration test (plus negative auth checks), and (3) with an OpenAPI contract test on live responses. Mocking the database on (2) bypasses real SQL execution, foreign-key enforcement, and router-to-DB wiring, letting broken queries or constraints pass.
  why: 'Each test layer guards a different boundary: pure math in unit tests, real HTTP-to-SQL behavior in integration tests, and response-shape conformance in OpenAPI contract tests.'
  cite: helsinki-fso
```
