---
id: "66c7a346-2f41-5311-9ff6-53fd713cb304"
slug: middleware-pipelines-and-validation
title: Middleware pipelines and validation
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: backend-development/http-and-rest-api-design/middleware-pipelines-and-validation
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
    title: OWASP API Security Top 10 (Unrestricted Resource Consumption & Validation)
    url: https://api-security.owasp.org/
    accessed: "2026-12-09"
  - id: mdn-server
    publisher: Mozilla
    title: 'MDN Web Docs: Server-Side Website Programming'
    url: https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Server-side
    accessed: "2026-12-09"
  - id: fowler-poeaa
    publisher: Addison-Wesley / Pearson
    title: 'Martin Fowler: Patterns of Enterprise Application Architecture'
    url: https://www.pearson.com/en-us/subject-catalog/p/patterns-of-enterprise-application-architecture/P200000009080/9780321127426
    accessed: "2026-12-09"
---

# Middleware pipelines and validation

## In plain words

When an HTTP request arrives at a backend server, it passes through an ordered **middleware pipeline** before reaching the route handler and unwinds back through the same layers on the way out. Each middleware is a higher-order function that wraps `next()` so cross-cutting work (assigning a `request_id`, enforcing body size limits, checking authentication, timing latency, and logging) runs uniformly across routes without duplicating logic inside individual handlers. [src:mdn-server] [src:fowler-poeaa]

Strict schema validation rejects unexpected keys and malformed types before a request reaches business logic, enforcing the OpenAPI contract at runtime. Parse and validate `params`, `query`, `headers`, and `body` at the boundary into a typed object (`amount` as positive integer, `email` bounded in length), rather than scattering ad-hoc `if` checks deep inside services or passing raw `req.body` directly to database calls. [src:owasp-api] [src:mdn-server]

Centralized error middleware catches validation or domain exceptions that propagate up the call chain and maps them to consistent status codes without including stack traces in the response body. Placing the error mapper at the outermost layer routes synchronous throws, rejected Promises that propagate to it, and JSON parse errors through one consistent formatter with the request's correlation ID attached, provided the response headers have not already been sent. [src:fowler-poeaa] [src:owasp-api]

## Picture

```quarry-visual
caption: In this success path, POST /orders passes through Error+ReqID and Validator to the Handler, then the 201 response returns through those layers to the client with X-Request-Id. [src:fowler-poeaa]
alt: Sequence diagram showing Client sending POST /orders through Error+ReqID middleware, Validator, and Handler, which returns 201 Created back through Validator and Error+ReqID to the Client with X-Request-Id. [src:fowler-poeaa]
drawing:
  kind: mermaid
  params:
    source: |-
      sequenceDiagram
        participant C as Client
        participant M as Error+ReqID
        participant V as Validator
        participant H as Handler
        C->>M: POST /orders
        M->>V: req + req_id
        V->>H: parsed DTO
        H-->>V: 201 Created
        V-->>M: response
        M-->>C: 201 + X-Request-Id
    title: HTTP middleware pipeline
  alt: Sequence diagram tracing POST /orders from Client through Error+ReqID middleware, Validator, and Handler, then returning 201 with X-Request-Id back to the Client. [src:fowler-poeaa]
```

![Sequence diagram tracing POST /orders from Client through Error+ReqID middleware, Validator, and Handler, then returning 201 with X-Request-Id back to the Client.](./assets/diagrams/middleware-pipelines-and-validation-picture-1.svg)

## Why it works

Order matters in middleware pipelines: authenticating after parsing an oversized payload (for example, 500 MB) exposes the parser to denial-of-service, and catching errors inside every handler individually risks unhandled branches that emit raw SQL errors or crash the process. [src:owasp-api]

## The rule

Order middleware from cheapest global guard to route-specific logic (error boundary -> request ID -> body size limit -> auth -> JSON parsing -> strict schema validator -> handler), and pass only validated allowlisted fields into business logic. [src:owasp-api] [src:mdn-server]

## How to do it

1. Mount the centralized error-catching wrapper and request-ID generator first so rejected requests carry a traceable `X-Request-Id`. [src:fowler-poeaa]
2. Enforce an explicit byte cap on incoming request bodies (for example, an application-chosen 100 KB cap) before authentication and JSON parsing so oversized payloads are rejected early. [src:owasp-api] [src:mdn-server]
3. Verify the caller's credentials (session cookie or bearer token) and attach the authenticated principal to the request context, returning `401 Unauthorized` on missing or invalid credentials so unauthenticated requests never reach JSON parsing or handlers. [src:owasp-api] [src:mdn-server]
4. Parse the JSON request body after authentication and return `400 Bad Request` on malformed JSON before running route-specific schema validation. [src:owasp-api] [src:mdn-server]
5. Validate every input field's type, range, string length, and allowed key set into a fresh DTO before invoking the route handler. [src:owasp-api] [src:mdn-server]
6. When a middleware branch sends a short-circuit response directly (such as `res.status(401).json(...)`), `return` immediately so execution cannot fall through to a later `next()` call; throwing an exception short-circuits into the outer error handler instead. [src:mdn-server]
7. Map known domain errors (`ValidationError` to `422`, `NotFoundError` to `404`) and convert unhandled errors to generic `500` responses while recording full error context in server logs. [src:fowler-poeaa] [src:owasp-api]

## Worked example

```quarry-example
- id: backend-development/http-and-rest-api-design/middleware-pipelines-and-validation/onion-pipeline
  title: Compose error, request-ID, and strict validation middleware
  code: |
    function compose(middlewares, handler) {
      return (req) => {
        const run = (i) => (i < middlewares.length ? middlewares[i](req, () => run(i + 1)) : handler(req));
        return run(0);
      };
    }

    const withErrorAndId = (req, next) => {
      req.id = "req-101";
      try {
        const res = next();
        return { ...res, headers: { ...(res.headers || {}), "X-Request-Id": req.id } };
      } catch (err) {
        return {
          status: err.status || 500,
          headers: { "X-Request-Id": req.id },
          error: err.status ? err.message : "Internal error"
        };
      }
    };

    const validateOrder = (req, next) => {
      const allowed = new Set(["sku", "qty"]);
      for (const key of Object.keys(req.body)) {
        if (!allowed.has(key)) throw Object.assign(new Error(`Unknown field: ${key}`), { status: 422 });
      }
      if (typeof req.body.sku !== "string" || req.body.sku.length < 1 || req.body.sku.length > 64) {
        throw Object.assign(new Error("sku must be a non-empty string up to 64 chars"), { status: 422 });
      }
      if (!Number.isInteger(req.body.qty) || req.body.qty < 1) {
        throw Object.assign(new Error("qty must be a positive integer"), { status: 422 });
      }
      req.validated = { sku: req.body.sku, qty: req.body.qty };
      return next();
    };

    const createOrder = compose([withErrorAndId, validateOrder], (req) => ({ status: 201, sku: req.validated.sku, qty: req.validated.qty }));
    console.log(JSON.stringify(createOrder({ body: { sku: "book", qty: 2 } })));
    console.log(JSON.stringify(createOrder({ body: { sku: "book", qty: 2, isAdmin: true } })));
  stdin: ""
  output: |
    {"status":201,"sku":"book","qty":2,"headers":{"X-Request-Id":"req-101"}}
    {"status":422,"headers":{"X-Request-Id":"req-101"},"error":"Unknown field: isAdmin"}
  text: This focused snippet isolates the outer error/request-ID wrapper and strict schema validator (omitting body-size limit, authentication, and JSON parsing from the full production pipeline). The outer middleware assigns `req-101`, attaches `X-Request-Id` to the response headers, and catches thrown validation errors, while `validateOrder` checks allowed keys, validates both `sku` and `qty`, builds `req.validated`, and rejects the unexpected `isAdmin` field with `422` before the handler runs. [src:owasp-api]
```

## Trace

```quarry-trace
caption: Follow middleware execution order for an invalid request carrying an unexpected field
columns:
- Layer
- Action
- Calls next()?
- Result
rows:
- cells:
  - "1. `withErrorAndId`"
  - Sets `req.id = "req-101"`, enters `try`
  - "Yes"
  - Delegates to validator
  text: Outer wrapper converts downstream exceptions that propagate to its `catch` into structured error responses when it can still write the response. [src:fowler-poeaa]
- cells:
  - "2. `validateOrder`"
  - Finds unexpected key `isAdmin`
  - No (throws)
  - Throws `422` error
  text: Throws a `422` validation error before the route handler runs; the outer error wrapper builds the JSON response. [src:owasp-api]
- cells:
  - "3. Route handler"
  - Never entered
  - "No"
  - Skipped
  text: Business logic stays free of defensive unknown-key checks.
- cells:
  - "4. `withErrorAndId` catch"
  - Maps status `422` and attaches `req-101`
  - "No"
  - Returns JSON `422`
  text: Client receives the status, message, and `req-101` without raw stack traces in the response object. [src:owasp-api]
```

## The trap

In callback-based frameworks (such as Express 4), forgetting `return` on `res.status(401).json(...)` lets execution fall through to `next()`, triggering both unauthorized work and an `ERR_HTTP_HEADERS_SENT` crash. Likewise, skipping `strict()`/unknown-key stripping lets attackers inject privileged fields into `req.body` (mass assignment). [src:owasp-api]

## Quick checks

```quarry-quick
- id: backend-development/http-and-rest-api-design/middleware-pipelines-and-validation/qc-error-order
  q: A team mounts its middleware in the order `requestId -> jsonParse -> auth -> errorBoundary -> handler`. When a client sends malformed JSON to `POST /v1/orders`, why does `jsonParse` fail to produce the formatted JSON error response, and how do you fix the pipeline order?
  a: Because `jsonParse` runs outside `errorBoundary`, the parse exception never enters `errorBoundary`'s catch block. Move `errorBoundary` to the outermost layer (wrapping `requestId`, body limit, `auth`, `jsonParse`, validation, and `handler`) so throws from inner layers reach one consistent error formatter (provided response headers have not already been sent), with `X-Request-Id` attached whenever `requestId` has already run.
  why: In an onion pipeline, a `try/catch` boundary only intercepts exceptions thrown by layers wrapped inside its downstream `next()` call.
  cite: fowler-poeaa
- id: backend-development/http-and-rest-api-design/middleware-pipelines-and-validation/qc-unknown-keys
  q: What vulnerability does rejecting or stripping unknown fields at the validation boundary address compared with checking only required fields?
  a: It stops unexpected attributes such as `role` or `isAdmin` from passing into downstream updates (mass assignment).
  why: Strict allowlist validation constructs a clean object containing only permitted fields before business logic runs.
  cite: owasp-api
- id: backend-development/http-and-rest-api-design/middleware-pipelines-and-validation/qc-body-limit
  q: What failure mode occurs if an API parses JSON request bodies without a byte-size limit?
  a: A single huge payload can exhaust server RAM or stall the event loop, causing denial of service.
  why: Bounding request payload size early limits memory and CPU consumption before JSON parsing runs.
  cite: owasp-api
```
