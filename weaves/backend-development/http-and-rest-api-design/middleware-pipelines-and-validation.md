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
  - id: django-middleware
    publisher: Django Software Foundation
    title: 'Django documentation: Middleware'
    url: https://docs.djangoproject.com/en/6.0/topics/http/middleware/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: go-chi-middleware
    publisher: go-chi
    title: 'chi (README): Middlewares'
    url: https://github.com/go-chi/chi
    accessed: "2026-12-24"
    license: MIT
    section: Core middlewares
  - id: body-parser
    publisher: OpenJS Foundation
    title: 'Express documentation: body-parser middleware'
    url: https://expressjs.com/en/resources/middleware/body-parser/
    accessed: "2026-12-24"
    license: MIT
  - id: express-openapi-validator
    publisher: express-openapi-validator
    title: express-openapi-validator (README)
    url: https://github.com/cdimascio/express-openapi-validator
    accessed: "2026-12-24"
    license: MIT
  - id: owasp-input-validation
    publisher: OWASP Foundation
    title: OWASP Input Validation Cheat Sheet
    url: https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: fastify-validation
    publisher: Fastify
    title: 'Fastify documentation: Validation and Serialization'
    url: https://fastify.dev/docs/latest/Reference/Validation-and-Serialization/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: owasp-mass-assignment
    publisher: OWASP Foundation
    title: OWASP Mass Assignment Cheat Sheet
    url: https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: owasp-error-handling
    publisher: OWASP Foundation
    title: OWASP Error Handling Cheat Sheet
    url: https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aspnet-middleware
    publisher: Microsoft
    title: 'ASP.NET Core documentation: ASP.NET Core middleware'
    url: https://learn.microsoft.com/en-us/aspnet/core/fundamentals/middleware/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: express-error-handling
    publisher: OpenJS Foundation
    title: 'Express documentation: Error handling'
    url: https://expressjs.com/en/guide/error-handling/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: owasp-nodejs
    publisher: OWASP Foundation
    title: OWASP Node.js Security Cheat Sheet
    url: https://cheatsheetseries.owasp.org/cheatsheets/Nodejs_Security_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: fastify-hooks
    publisher: Fastify
    title: 'Fastify documentation: Hooks'
    url: https://fastify.dev/docs/latest/Reference/Hooks/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: owasp-rest-security
    publisher: OWASP Foundation
    title: OWASP REST Security Cheat Sheet
    url: https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: rails-request-id
    publisher: Ruby on Rails
    title: 'Ruby on Rails API: ActionDispatch::RequestId'
    url: https://api.rubyonrails.org/classes/ActionDispatch/RequestId.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: rails-configuring
    publisher: Ruby on Rails
    title: 'Ruby on Rails Guides: Configuring Rails Applications'
    url: https://guides.rubyonrails.org/configuring.html#config-action-dispatch-rescue-responses
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
    section: config.action_dispatch.rescue_responses
  - id: node-errors
    publisher: OpenJS Foundation
    title: 'Node.js documentation: Errors'
    url: https://nodejs.org/api/errors.html#err_http_headers_sent
    accessed: "2026-12-24"
    license: MIT
    section: ERR_HTTP_HEADERS_SENT
---

# Middleware pipelines and validation

## In plain words

When an HTTP request arrives at a backend server, it passes through an ordered **middleware pipeline** before reaching the route handler. In an onion-style pipeline, such as the one in ASP.NET Core, the response then unwinds back through the same layers, and so does an exception that no inner layer catches. [src:aspnet-middleware] Each middleware works around a call to `next()`, so cross-cutting work (assigning a `request_id`, enforcing body size limits, checking authentication, timing latency, and logging) lives in one place instead of in every handler. [src:django-middleware] [src:go-chi-middleware] [src:body-parser]

Strict schema validation rejects unexpected keys and malformed types before a request reaches business logic, enforcing the OpenAPI contract at runtime. [src:express-openapi-validator] [src:owasp-input-validation] Parse and validate `params`, `query`, `headers`, and `body` at the boundary into a typed object (`amount` as positive integer, `email` bounded in length), rather than scattering ad-hoc `if` checks deep inside services or passing raw `req.body` directly to database calls. [src:fastify-validation] [src:owasp-input-validation] [src:owasp-mass-assignment]

Centralized error middleware catches validation or domain exceptions that propagate up the call chain and maps them to consistent status codes without including stack traces in the response body. [src:django-middleware] [src:owasp-error-handling] In an onion-style pipeline, placing the error mapper at the outermost layer routes synchronous throws, rejected Promises that propagate to it, and JSON parse errors through one consistent formatter [src:aspnet-middleware] [src:express-error-handling] [src:body-parser] with the request's correlation ID attached, provided the response headers have not already been sent. [src:rails-request-id] [src:express-error-handling] Other frameworks differ, so read their error-handling page. In Express, for example, you register the error handler last, after the other middleware and the routes. [src:express-error-handling]

## Picture

```quarry-visual
caption: In this success path, POST /orders passes through Error+ReqID and Validator to the Handler, then the 201 response returns through those layers to the client with X-Request-Id.
alt: Sequence diagram showing Client sending POST /orders through Error+ReqID middleware, Validator, and Handler, which returns 201 Created back through Validator and Error+ReqID to the Client with X-Request-Id.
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
  alt: Sequence diagram tracing POST /orders from Client through Error+ReqID middleware, Validator, and Handler, then returning 201 with X-Request-Id back to the Client.
```

![Sequence diagram tracing POST /orders from Client through Error+ReqID middleware, Validator, and Handler, then returning 201 with X-Request-Id back to the Client.](./assets/diagrams/middleware-pipelines-and-validation-picture-1.svg)

## Why it works

Order matters in middleware pipelines: authenticating after parsing an oversized payload (for example, 500 MB) exposes the parser to denial-of-service, [src:aspnet-middleware] [src:owasp-nodejs] [src:owasp-input-validation] and catching errors inside every handler individually risks unhandled branches that emit raw SQL errors or crash the process. [src:owasp-error-handling] [src:express-error-handling]

## The rule

In an onion-style pipeline, order the layers: error boundary, request ID, body size limit, authentication, JSON parsing, strict schema validation, handler. [src:aspnet-middleware] [src:owasp-input-validation] [src:fastify-hooks] Pass only validated, allowlisted fields into business logic. [src:owasp-mass-assignment]

## How to do it

1. In an onion-style pipeline, mount the centralized error-catching wrapper and request-ID generator first so rejected requests carry a traceable `X-Request-Id`. [src:aspnet-middleware] [src:rails-request-id]
2. Enforce an explicit byte cap on incoming request bodies (for example, an application-chosen 100 KB cap) before authentication and JSON parsing so oversized payloads are rejected early. [src:owasp-input-validation] [src:body-parser]
3. On protected routes, verify the caller's credentials (session cookie or bearer token) and attach the authenticated principal to the request context, returning `401 Unauthorized` on missing or invalid credentials so unauthenticated requests never reach JSON parsing or handlers. [src:owasp-rest-security] [src:django-middleware] [src:fastify-hooks]
4. Parse the JSON request body after authentication and return `400 Bad Request` on malformed JSON before running route-specific schema validation. [src:body-parser] [src:fastify-hooks]
5. Validate every input field's type, range, string length, and allowed key set into a fresh DTO before invoking the route handler. [src:owasp-input-validation] [src:owasp-mass-assignment]
6. When a middleware branch sends a short-circuit response directly (such as `res.status(401).json(...)`), `return` immediately so execution cannot fall through to a later `next()` call; throwing an exception short-circuits into the outer error handler instead. [src:aspnet-middleware] [src:fastify-hooks] [src:express-error-handling]
7. Map known errors (malformed JSON to `400`, `ValidationError` to `422`, `NotFoundError` to `404`) to messages that you wrote for the caller, and convert every other error to a generic `500` response while recording full error context in server logs. [src:rails-configuring] [src:owasp-error-handling]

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

    class PublicError extends Error { // its message is written for the caller
      constructor(status, message) { super(message); this.status = status; }
    }

    let nextId = 101; // a real server uses random IDs
    const withErrorAndId = (req, next) => {
      try {
        req.id = `req-${nextId++}`;
        const res = next();
        return { ...res, headers: { ...(res.headers || {}), "X-Request-Id": req.id } };
      } catch (err) {
        const known = err instanceof PublicError; // show no other error's message
        return {
          status: known ? err.status : 500,
          headers: { "X-Request-Id": req.id },
          error: known ? err.message : "Internal error"
        };
      }
    };

    const validateOrder = (req, next) => {
      if (req.body === null || typeof req.body !== "object" || Array.isArray(req.body)) {
        throw new PublicError(422, "body must be a JSON object");
      }
      const allowed = new Set(["sku", "qty"]);
      for (const key of Object.keys(req.body)) {
        if (!allowed.has(key)) throw new PublicError(422, `Unknown field: ${key}`);
      }
      if (typeof req.body.sku !== "string" || req.body.sku.length < 1 || req.body.sku.length > 64) {
        throw new PublicError(422, "sku must be a non-empty string up to 64 chars");
      }
      if (!Number.isInteger(req.body.qty) || req.body.qty < 1) {
        throw new PublicError(422, "qty must be a positive integer");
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
    {"status":422,"headers":{"X-Request-Id":"req-102"},"error":"Unknown field: isAdmin"}
  text: This focused snippet isolates the outer error/request-ID wrapper and strict schema validator (omitting body-size limit, authentication, and JSON parsing from the full production pipeline). The outer middleware gives each request its own ID (`req-101`, then `req-102`), attaches `X-Request-Id` to the response headers, and catches thrown validation errors, while `validateOrder` requires a JSON object, checks allowed keys, validates both `sku` and `qty`, builds `req.validated`, and rejects the unexpected `isAdmin` field with `422` before the handler runs. Only a `PublicError` keeps its status and message; any other error becomes a generic `500`. Every layer here is synchronous; with async handlers, the outer layer must `await next()` inside its `try`.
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
  - Enters `try`, sets `req.id = "req-102"`
  - "Yes"
  - Delegates to validator
  text: Outer wrapper converts downstream exceptions that propagate to its `catch` into structured error responses when it can still write the response. [src:aspnet-middleware] [src:express-error-handling]
- cells:
  - "2. `validateOrder`"
  - Finds unexpected key `isAdmin`
  - No (throws)
  - Throws `422` error
  text: '`sku` and `qty` are valid here, but one unexpected key is enough to refuse the whole request.'
- cells:
  - "3. Route handler"
  - Never entered
  - "No"
  - Skipped
  text: Business logic stays free of defensive unknown-key checks.
- cells:
  - "4. `withErrorAndId` catch"
  - Maps status `422` and attaches `req-102`
  - "No"
  - Returns JSON `422`
  text: Write the same ID on the server's log lines, and a caller who reports it leads you to the request.
```

## The trap

When a middleware function sends the reply itself, forgetting `return` on `res.status(401).json(...)` lets execution fall through to `next()`: the later layers can do unauthorized work, and their own reply fails with `ERR_HTTP_HEADERS_SENT`. [src:fastify-hooks] [src:aspnet-middleware] [src:node-errors] Likewise, passing the raw `req.body` to a database update lets a caller set privileged fields such as `isAdmin` (mass assignment). [src:owasp-mass-assignment]

## Quick checks

```quarry-quick
- id: backend-development/http-and-rest-api-design/middleware-pipelines-and-validation/qc-error-order
  q: A team mounts its middleware in the order `requestId -> jsonParse -> auth -> errorBoundary -> handler`. When a client sends malformed JSON to `POST /v1/orders`, why does `jsonParse` fail to produce the formatted JSON error response, and how do you fix the pipeline order?
  a: Because `jsonParse` runs outside `errorBoundary`, the parse exception never enters `errorBoundary`'s catch block. Move `errorBoundary` to the outermost layer (wrapping `requestId`, body limit, `auth`, `jsonParse`, validation, and `handler`) so throws from inner layers reach one consistent error formatter (provided response headers have not already been sent), with `X-Request-Id` attached whenever `requestId` has already run.
  why: In an onion pipeline, a `try/catch` boundary only intercepts exceptions thrown by layers wrapped inside its downstream `next()` call.
  cite: aspnet-middleware
- id: backend-development/http-and-rest-api-design/middleware-pipelines-and-validation/qc-unknown-keys
  q: What vulnerability does rejecting or stripping unknown fields at the validation boundary address compared with checking only required fields?
  a: 'It stops mass assignment: an unexpected attribute such as `role` or `isAdmin` cannot reach a later update that uses the validated body.'
  why: Strict allowlist validation constructs a clean object containing only permitted fields before business logic runs.
  cite: owasp-mass-assignment
- id: backend-development/http-and-rest-api-design/middleware-pipelines-and-validation/qc-body-limit
  q: What failure mode occurs if an API parses JSON request bodies without a byte-size limit?
  a: A single huge payload can use up the server's memory and CPU, causing denial of service.
  why: The cap applies before the parser runs, so the server does not build a huge object in memory.
  cite: owasp-nodejs
```
