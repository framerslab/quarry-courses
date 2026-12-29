---
id: "2b22566a-867f-51d0-be57-3a5fb7f143e9"
slug: overview
title: HTTP semantics and REST API design
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: backend-development/http-and-rest-api-design
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - http-anatomy-methods-and-status
  - rest-resources-pagination-openapi
  - middleware-pipelines-and-validation
  - cors-rate-limiting-and-error-shape
---

# HTTP semantics and REST API design

## The story

Cover the HTTP wire protocol, safe and idempotent methods, status families, noun-based REST contracts, cursor pagination, composable middleware validation pipelines, CORS, and token-bucket rate limiting.

## Vocabulary

```quarry-vocab
- id: safe-method
  term: Safe method
  plain: An HTTP method such as GET, HEAD, or OPTIONS defined for retrieval without requesting a state change on the origin server (incidental server writes such as access logs are allowed).
- id: idempotency
  term: Idempotency
  plain: The property that repeating the same request multiple times produces the same intended effect on server state as sending it once (incidental effects such as access logging are allowed).
- id: keyset-pagination
  term: Keyset pagination
  plain: Paginating ordered records by filtering after the last seen sort key tuple instead of skipping rows with OFFSET.
- id: middleware
  term: Middleware
  plain: A composable function in a server's request pipeline that inspects, transforms, or short-circuits requests and responses around route handlers.
- id: token-bucket
  term: Token bucket
  plain: A rate-limiting algorithm that refills capacity at a steady rate up to a burst ceiling and rejects requests with 429 when fewer than one token remains.
```
