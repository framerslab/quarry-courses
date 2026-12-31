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
    title: 'OWASP API Security Top 10 (2023): API3 Broken Object Property Level Authorization'
    url: https://api-security.owasp.org/editions/2023/en/0xa3-broken-object-property-level-authorization/
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: owasp-ssrf
    publisher: OWASP Foundation
    title: OWASP Server-Side Request Forgery Prevention Cheat Sheet
    url: https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html
    accessed: "2026-12-09"
  - id: helsinki-fso
    publisher: University of Helsinki
    title: 'Full Stack Open, part 4b: Testing the backend'
    url: https://fullstackopen.com/en/part4/testing_the_backend/
    accessed: "2026-12-24"
    license: CC BY-NC-SA 3.0
  - id: owasp-api-ssrf
    publisher: OWASP Foundation
    title: 'OWASP API Security Top 10 (2023): API7 Server Side Request Forgery'
    url: https://api-security.owasp.org/editions/2023/en/0xa7-server-side-request-forgery/
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: owasp-api-bola
    publisher: OWASP Foundation
    title: 'OWASP API Security Top 10 (2023): API1 Broken Object Level Authorization'
    url: https://api-security.owasp.org/editions/2023/en/0xa1-broken-object-level-authorization/
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: owasp-mass-assignment
    publisher: OWASP Foundation
    title: OWASP Mass Assignment Cheat Sheet
    url: https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: express-validator-exact
    publisher: express-validator
    title: 'express-validator documentation: checkExact()'
    url: https://express-validator.github.io/docs/api/check-exact/
    accessed: "2026-12-24"
    license: MIT
  - id: owasp-error-handling
    publisher: OWASP Foundation
    title: OWASP Error Handling Cheat Sheet
    url: https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: owasp-multi-tenant
    publisher: OWASP Foundation
    title: OWASP Multi Tenant Security Cheat Sheet
    url: https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: mdn-ssrf
    publisher: Mozilla
    title: 'MDN Web Docs: Server Side Request Forgery (SSRF)'
    url: https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/SSRF
    accessed: "2026-12-24"
    license: CC BY-SA 2.5 or later
  - id: aws-client-timeouts
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: REL05-BP05 Set client timeouts'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel05-bp05.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: ms-service-tests
    publisher: Microsoft
    title: ".NET Microservices: Testing ASP.NET Core services and web apps"
    url: https://learn.microsoft.com/en-us/dotnet/architecture/microservices/multi-container-microservice-net-applications/test-aspnet-core-services-web-apps
    accessed: "2026-12-24"
    license: All rights reserved
  - id: ef-testing-strategy
    publisher: Microsoft
    title: 'Entity Framework Core documentation: Choosing a testing strategy'
    url: https://learn.microsoft.com/en-us/ef/core/testing/choosing-a-testing-strategy
    accessed: "2026-12-24"
    license: All rights reserved
  - id: testcontainers-node
    publisher: Testcontainers
    title: 'Testcontainers guides: Getting started with Testcontainers for Node.js'
    url: https://testcontainers.com/guides/getting-started-with-testcontainers-for-nodejs/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: django-testing-tools
    publisher: Django Software Foundation
    title: 'Django documentation: Testing tools'
    url: https://docs.djangoproject.com/en/6.0/topics/testing/tools/#testcase
    accessed: "2026-12-24"
    license: All rights reserved
    section: TestCase
  - id: prisma-integration-tests
    publisher: Prisma
    title: 'Prisma Documentation: Integration testing with Prisma (Prisma ORM v7)'
    url: https://www.prisma.io/docs/orm/v7/prisma-client/testing/integration-testing
    accessed: "2026-12-24"
    license: All rights reserved
  - id: schemathesis-checks
    publisher: Schemathesis
    title: 'Schemathesis documentation: Checks'
    url: https://schemathesis.readthedocs.io/en/stable/reference/checks/
    accessed: "2026-12-24"
    license: All rights reserved
---

# API security and contract tests

## In plain words

Defending an API beyond BOLA addresses two other OWASP API Security Top 10 (2023) categories: **Broken Object Property Level Authorization (OWASP API3)**, which covers both **mass assignment** on input and **excessive data exposure** on output, and **Server-Side Request Forgery (SSRF, OWASP API7)**. [src:owasp-api] [src:owasp-api-ssrf] [src:owasp-api-bola] Allowlist DTO validation restricts writable properties at the middleware boundary, while server-side ownership checks enforce object authorization during data access. [src:owasp-mass-assignment] [src:express-validator-exact] [src:owasp-api-bola] Never spread `req.body` directly into an ORM update (`User.update(req.body)`) and never serialize raw database rows directly to clients without an explicit output allowlist (excluding `password_hash` and internal flags). [src:owasp-api]

Whenever a backend fetches a user-supplied URL (such as webhook targets, link previews, or avatar imports), **SSRF** lets an attacker point the server at `http://127.0.0.1:6379` or cloud metadata `http://169.254.169.254/latest/meta-data/`. [src:owasp-api-ssrf] Defend against SSRF by allowing only `https://`, resolving DNS before connecting, blocking every address that is not public, connecting directly to that validated IP (because letting the HTTP client run a second DNS lookup allows DNS rebinding to switch the answer to a private address before the socket opens), and disabling automatic redirects that jump onto private addresses (or re-validating every redirect target). [src:owasp-ssrf] [src:mdn-ssrf] Addresses that are not public include loopback (`127.0.0.0/8`, `::1`), the "this network" block and the unspecified address (`0.0.0.0/8`, `::`), private (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `fc00::/7`), carrier-grade NAT (`100.64.0.0/10`), link-local (`169.254.0.0/16`, `fe80::/10`), and multicast. Turn an IPv4-mapped IPv6 address (`::ffff:0:0/96`) into its IPv4 form before the check. [src:owasp-ssrf]

**Integration tests** send HTTP requests through the real routes and middleware to a test database. [src:helsinki-fso] [src:ms-service-tests] The real database exercises SQL parameters and constraint enforcement that mocked repositories skip, and migrations too when the suite applies them [src:testcontainers-node] [src:django-testing-tools] [src:prisma-integration-tests], while **OpenAPI contract tests** verify that exercised response statuses and JSON fields conform to the published specification. [src:schemathesis-checks]

## Picture

```quarry-visual
caption: 'Four verification layers: input/output allowlists, SSRF egress IP checks, real-database integration tests, and OpenAPI schema checks.'
alt: 'Four sequential stage tiles: 1. Allowlist (Block mass edit), 2. Egress guard (Block SSRF IPs), 3. Integration (Real HTTP + SQL), and 4. OpenAPI test (Check responses).'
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
  alt: 'Four stage tiles: 1. Allowlist (Block mass edit), 2. Egress guard (Block SSRF IPs), 3. Integration (Real HTTP + SQL), and 4. OpenAPI test (Check responses).'
```

![Four stage tiles: 1. Allowlist (Block mass edit), 2. Egress guard (Block SSRF IPs), 3. Integration (Real HTTP + SQL), and 4. OpenAPI test (Check responses).](./assets/diagrams/api-security-and-testing-pyramids-picture-1.svg)

## Why it works

Unit tests that mock out the router, validator, and database can pass even when SQL syntax is broken or auth middleware is missing. Running integration tests across the real HTTP-to-database path exercises those layers directly for the scenarios and assertions covered in CI. [src:ms-service-tests] [src:ef-testing-strategy] [src:testcontainers-node]

## The rule

Use explicit input and output DTO allowlists [src:owasp-mass-assignment] [src:owasp-api], validate resolved IP addresses against private/loopback/metadata CIDR blocks on every outbound user URL fetch (repeating checks on redirects) [src:owasp-ssrf] [src:mdn-ssrf], and pair real HTTP + database integration tests with OpenAPI contract assertions. [src:helsinki-fso] [src:schemathesis-checks]

## How to do it

1. Pick allowed writable fields explicitly (`const { displayName, bio } = validated`) before passing data to `UPDATE`, and project explicit public response fields on every `SELECT`. [src:owasp-mass-assignment] [src:owasp-api]
2. Centralize every user-supplied URL fetch inside one shared egress-guard helper that rejects non-`https` schemes, pins the validated IP on the outbound socket while preserving TLS SNI and `Host` verification, sets a short time limit on the whole fetch, and either disables automatic redirects or validates each redirect destination before opening the socket for that hop. [src:owasp-ssrf] [src:mdn-ssrf] [src:aws-client-timeouts]
3. Return generic error messages (`Internal server error`) on unexpected `500` responses rather than including stack traces, SQL table names, or framework versions in the HTTP body. [src:owasp-error-handling]
4. Write integration tests covering both happy paths (`200`/`201`) and security negatives: `401` without credentials, `403`/`404` for another tenant's record, and for an extra key such as `role`, an unchanged role in the database, whether the API answers `422` or drops the key. [src:schemathesis-checks] [src:owasp-multi-tenant]
5. Validate integration-test HTTP responses against your OpenAPI JSON schemas in CI to detect contract drift on the exercised routes and cases. [src:schemathesis-checks]

## Worked example

```quarry-example
- id: backend-development/security-observability-and-scaling/api-security-and-testing-pyramids/ssrf-and-dto-guard
  title: Validate resolved SSRF destinations and enforce input/output DTO allowlists
  code: |
    const { BlockList, isIPv4 } = require("node:net");

    // A cautious IPv4 blocklist: special-purpose, multicast, and reserved ranges.
    const notPublic = new BlockList();
    for (const cidr of [
      "0.0.0.0/8", "10.0.0.0/8", "100.64.0.0/10", "127.0.0.0/8", "169.254.0.0/16", "172.16.0.0/12",
      "192.0.0.0/24", "192.0.2.0/24", "192.88.99.0/24", "192.168.0.0/16", "198.18.0.0/15",
      "198.51.100.0/24", "203.0.113.0/24", "224.0.0.0/3"
    ]) {
      const [network, prefix] = cidr.split("/");
      notPublic.addSubnet(network, Number(prefix));
    }
    const isBlockedIPv4 = (ip) => !isIPv4(ip) || notPublic.check(ip);

    const dns = new Map([["meta.evil", "169.254.169.254"], ["api.example.com", "93.184.216.34"]]);
    function checkOutboundUrl(rawUrl) {
      const u = new URL(rawUrl);
      if (u.protocol !== "https:") return { allowed: false, reason: "non-https" };
      const ip = dns.get(u.hostname) || u.hostname;
      return { allowed: !isBlockedIPv4(ip), resolvedIp: ip };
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
  text: 'This unit-level helper simulation resolves `meta.evil` to link-local IP `169.254.169.254` and rejects it while allowing `93.184.216.34`; the short check knows only IPv4 and rejects every IPv6 address; `pickProfileUpdate` drops `role: "admin"` on input and `toPublicProfile` excludes `passwordHash` on output (production services pair these helpers with live DNS/redirect checks plus real-DB integration and OpenAPI contract tests).'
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
  text: It needs no database or network, so many cases can run on every change. [src:ms-service-tests]
- cells:
  - Integration test
  - Real HTTP router + middleware + real test DB
  - Missing auth guards, BOLA, SQL errors, constraint bugs.
  text: Checks how HTTP routing, middleware, and SQL queries work together in the test environment (and exercises migrations when the test suite runs them) [src:ms-service-tests] [src:prisma-integration-tests], without claiming the deployed setup behaves identically.
- cells:
  - Contract test
  - Live responses checked against OpenAPI schema
  - Missing fields, type drift, undocumented status codes.
  text: Checking live responses against OpenAPI verifies conformance for the cases exercised [src:schemathesis-checks]; frontend and SDK compatibility requires separate verification.
- cells:
  - Security negative test
  - Cross-tenant IDs, private SSRF IPs, extra keys
  - BOLA, SSRF, and mass-assignment regressions.
  text: Verifies that the tested negative security cases keep their safe outcome across refactors. [src:owasp-api-bola]
```

## The trap

Checking only the hostname string against `"localhost"` or `"127.0.0.1"` fails to stop SSRF because an attacker can register an external domain whose DNS A or AAAA record resolves to `127.0.0.1`, `::1`, or `169.254.169.254`. Always validate the resolved destination IP against private, loopback, and link-local CIDR blocks rather than filtering raw hostname strings. [src:owasp-ssrf]

## Quick checks

```quarry-quick
- id: backend-development/security-observability-and-scaling/api-security-and-testing-pyramids/qc-ssrf-dns
  q: An avatar-import route resolves `https://partner.example/pic.png` to public IP `93.184.216.34`, passes its CIDR check, and then passes the original URL string to an HTTP client that re-resolves DNS and follows HTTP redirects by default. What two SSRF gaps remain?
  a: First, a second DNS lookup allows DNS rebinding to switch the answer to a private IP before the socket connects; connect directly to the checked IP instead. Second, automatic redirect following can jump from a public host to an internal address; disable redirects or re-validate each redirect hop's scheme and resolved IP.
  why: A check covers only the address it looked at. A new lookup or a redirect can lead to another address that nothing has checked.
  cite: owasp-ssrf
- id: backend-development/security-observability-and-scaling/api-security-and-testing-pyramids/qc-bopla
  q: What are the two halves of OWASP API Security Top 10 (2023) API3 (Broken Object Property Level Authorization)?
  a: Mass assignment on input (letting callers write restricted fields) and excessive data exposure on output (returning private fields like `password_hash`).
  why: 'Both come from one gap: nothing checked which properties of an allowed object this caller may write or read.'
  cite: owasp-api
- id: backend-development/security-observability-and-scaling/api-security-and-testing-pyramids/qc-real-db-tests
  q: 'Your team ships three changes: (1) a backoff-delay calculator function, (2) a new `POST /v1/orders` route enforcing a database foreign key and tenant authorization, and (3) a renamed JSON response field on `/v1/orders`. Which test layer targets each change, and why would mocking the database on change (2) create a blind spot?'
  a: Test (1) with a pure unit test, (2) with a real-HTTP and real-database integration test (plus negative auth checks), and (3) with an OpenAPI contract test on live responses. Mocking the database on (2) bypasses real SQL execution, foreign-key enforcement, and router-to-DB wiring, so broken queries or constraints can pass.
  why: A mock answers as the test told it to. A real database parses the SQL and checks the foreign key.
  cite: helsinki-fso
```
