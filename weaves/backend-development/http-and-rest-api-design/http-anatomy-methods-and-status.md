---
id: f469d0dd-322b-5493-b77c-b9e674be1690
slug: http-anatomy-methods-and-status
title: HTTP anatomy, methods, and status
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: backend-development/http-and-rest-api-design/http-anatomy-methods-and-status
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: rfc-9110-http
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 9110: HTTP Semantics (Methods, Safety, Idempotency, and Status Codes)'
    url: https://www.rfc-editor.org/rfc/rfc9110.html
    accessed: "2026-12-09"
  - id: mdn-http
    publisher: Mozilla
    title: 'MDN Web Docs: HTTP response status codes'
    url: https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status
    accessed: "2026-12-24"
    license: CC BY-SA 2.5 or later
  - id: mdn-http-evolution
    publisher: Mozilla
    title: 'MDN Web Docs: Evolution of HTTP'
    url: https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Evolution_of_HTTP
    accessed: "2026-12-24"
    license: CC BY-SA 2.5 or later
  - id: rfc-9293
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 9293: Transmission Control Protocol (TCP)'
    url: https://www.rfc-editor.org/rfc/rfc9293.html
    accessed: "2026-12-23"
    license: IETF Trust Legal Provisions
  - id: mdn-idempotent
    publisher: Mozilla
    title: 'MDN Web Docs Glossary: Idempotent'
    url: https://developer.mozilla.org/en-US/docs/Glossary/Idempotent
    accessed: "2026-12-24"
    license: CC BY-SA 2.5 or later
  - id: stripe-idempotent-requests
    publisher: Stripe
    title: 'Stripe API Reference: Idempotent requests'
    url: https://docs.stripe.com/api/idempotent_requests
    accessed: "2026-12-24"
    license: All rights reserved
  - id: vercel-idempotency
    publisher: Vercel
    title: What Is API Idempotency? A Practical Guide
    url: https://vercel.com/i/what-is-idempotency
    accessed: "2026-12-24"
    license: All rights reserved
  - id: github-rest-errors
    publisher: GitHub
    title: 'GitHub Docs: Troubleshooting the REST API'
    url: https://docs.github.com/en/rest/using-the-rest-api/troubleshooting-the-rest-api
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: everything-curl-verbose
    publisher: Daniel Stenberg
    title: 'Everything curl: Verbose'
    url: https://everything.curl.dev/usingcurl/verbose/index.html
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: curl-manual
    publisher: curl project
    title: curl man page
    url: https://curl.se/docs/manpage.html
    accessed: "2026-12-23"
    license: curl license
  - id: ss-manual
    publisher: iproute2 (man7.org)
    title: 'ss(8): Linux manual page'
    url: https://man7.org/linux/man-pages/man8/ss.8.html
    accessed: "2026-12-23"
    license: All rights reserved
  - id: nginx-proxy
    publisher: F5 (nginx.org)
    title: 'nginx documentation: Module ngx_http_proxy_module'
    url: https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_next_upstream
    accessed: "2026-12-24"
    license: All rights reserved
    section: proxy_next_upstream
  - id: azure-api-design
    publisher: Microsoft
    title: 'Azure Architecture Center: Web API design best practices'
    url: https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design
    accessed: "2026-12-24"
    license: All rights reserved
  - id: google-sre-monitoring
    publisher: Google
    title: 'Site Reliability Engineering, chapter 6: Monitoring Distributed Systems'
    url: https://sre.google/sre-book/monitoring-distributed-systems/
    accessed: "2026-12-23"
    license: CC BY-NC-ND 4.0
    section: The Four Golden Signals
  - id: rfc-9205
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 9205: Building Protocols with HTTP'
    url: https://www.rfc-editor.org/rfc/rfc9205.html#section-4.6
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "4.6. Using HTTP Status Codes"
---

# HTTP anatomy, methods, and status

## In plain words

HTTP is a stateless request-response protocol where clients send a **method**, target URI, headers, and optional body, and servers answer with a **status code**, headers, and optional representation. [src:rfc-9110-http] HTTP/1.1 and HTTP/2 messages ride over a reliable TCP byte stream where sequence numbers, acknowledgment numbers, and control flags deliver ordered bytes between ports, whereas HTTP/3 runs over QUIC on UDP. [src:rfc-9293] [src:mdn-http-evolution]

RFC 9110 classifies HTTP methods by two properties: **safety** (the client requests retrieval only, without requesting a state change, for example `GET`, `HEAD`, and `OPTIONS`; incidental server effects such as access logging or metrics are allowed) and **idempotency** (repeating the identical request leaves the same intended server state as sending it once: `GET`, `HEAD`, `OPTIONS`, `PUT`, `DELETE`). When a request times out because its response was lost or late, clients and intermediaries use these method classifications to decide whether to retry a request automatically. [src:rfc-9110-http] By contrast, HTTP does not define `POST` as safe or idempotent by default (a server may still make a specific `POST` endpoint idempotent, whether through natural deduplication or an explicit idempotency key), [src:mdn-idempotent] [src:vercel-idempotency] [src:stripe-idempotent-requests] and it does not guarantee that `PATCH` is idempotent either: repeating a patch that sets an absolute value leaves the same state, whereas repeating a relative change, such as an increment, does not. [src:vercel-idempotency]

Status codes divide into five families: `1xx` informational (`100 Continue`, `101 Switching Protocols`), `2xx` success (`200 OK`, `201 Created`, `204 No Content`), `3xx` redirection or cache revalidation (`304 Not Modified`), `4xx` client errors (`400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `409 Conflict`, `422 Unprocessable Content`, `429 Too Many Requests`), and `5xx` server errors (`500`, `502`, `503`, `504`). [src:mdn-http] For `PUT`, return `201 Created` when creating a new resource and `200 OK` or `204 No Content` when replacing an existing resource. [src:rfc-9110-http] Within `4xx`, return `400 Bad Request` for malformed syntax, `422 Unprocessable Content` when a syntactically well-formed request fails domain or schema validation, and `429 Too Many Requests` when a caller exceeds its rate-limit quota. [src:mdn-http] [src:github-rest-errors] Content negotiation uses `Content-Type` on messages that carry a body to declare the media type, `Accept` to request a media type, and `Vary` so caches separate representations by request headers. [src:rfc-9110-http] Inspect live connection diagnostics (including resolved address), TLS handshakes, request headers, and response status codes with `curl -v` (adding `-H` and `--data-binary` for `POST` payloads, or `-I` only when you want a `HEAD` check), or verify listening sockets with `ss -tulnp`. [src:everything-curl-verbose] [src:curl-manual] [src:ss-manual]

## Picture

```quarry-visual
caption: TCP carries HTTP/1.1 or HTTP/2 as a byte stream (this schematic illustrates one TCP segment); HTTP/3 uses QUIC over UDP. [src:rfc-9293] [src:mdn-http-evolution]
alt: Labeled TCP segment schematic pointing to Client Port, API Port, Ordered Bytes (sequence number), SYN / ACK flags, Flow Window, and the TCP payload (which may carry part of an HTTP message).
drawing:
  kind: labeled_schematic
  params:
    template: tcp_packet
    callouts:
    - x: 117
      "y": 40
      label: Client Port
    - x: 183
      "y": 40
      label: API Port
    - x: 155
      "y": 64
      label: Ordered Bytes
    - x: 117
      "y": 112
      label: SYN / ACK
    - x: 183
      "y": 112
      label: Flow Window
    - x: 140
      "y": 161
      label: TCP Payload (HTTP)
  alt: 'TCP header schematic with six callouts: client port, API port, ordered sequence bytes, SYN/ACK flags, flow window, and TCP payload carrying HTTP stream bytes.'
```

![TCP header schematic with six callouts: client port, API port, ordered sequence bytes, SYN/ACK flags, flow window, and TCP payload carrying HTTP stream bytes.](./assets/diagrams/http-anatomy-methods-and-status-picture-1.svg)

## Why it works

Caches, load balancers, and HTTP clients use request methods and status codes to decide whether to store a response, prefetch a page, or automatically retry a failed call. [src:rfc-9110-http] [src:nginx-proxy] When your endpoints follow RFC 9110, a client can safely repeat a `GET` or a `PUT` by itself and leave a `POST` alone. [src:rfc-9110-http]

## The rule

Use `GET` for retrieval without a requested state change, `PUT` for full idempotent replacement at a known URI, `POST` to ask the target resource to process the request (a retry can repeat the effect unless the server recognizes the repeat), [src:rfc-9110-http] [src:stripe-idempotent-requests] `DELETE` for idempotent removal, and accurate `1xx` through `5xx` status codes paired with `Content-Type` headers on responses that carry a body. [src:rfc-9110-http]

## How to do it

1. Pick the HTTP method by safety and idempotency first: retrieval without a requested state change uses `GET`, full replacement at `/items/{id}` uses `PUT`, and server-assigned creation on `/items` uses `POST`. [src:rfc-9110-http]
2. Return `201 Created` with a `Location` header when creating a new resource, or `204 No Content` with no body on delete. [src:rfc-9110-http]
3. Distinguish `401 Unauthorized` (the request lacks valid credentials; the response names the expected scheme in a `WWW-Authenticate` header) from `403 Forbidden` (the server understood the request and refuses it, for example because a signed-in caller lacks permission). [src:rfc-9110-http]
4. Declare `Content-Type: application/json` on JSON requests and on responses that carry a JSON body (omit it on a `204 No Content` response), and check `Accept` when serving multiple formats. [src:rfc-9110-http] [src:azure-api-design]
5. Read the status line and response headers of a real exchange with `curl -i`. From HTTP/2 on, the wire format is binary, and curl shows you a text version of it. [src:curl-manual] [src:mdn-http-evolution]

## Worked example

```quarry-example
- id: backend-development/http-and-rest-api-design/http-anatomy-methods-and-status/put-vs-post-retries
  title: Contrast repeated PUT replacement with repeated POST creation
  code: |
    const items = new Map();
    let nextId = 1;

    function handlePost(name) {
      const id = String(nextId++);
      items.set(id, { id, name });
      return { status: 201, location: `/items/${id}` };
    }

    function handlePut(id, name) {
      const existed = items.has(id);
      items.set(id, { id, name });
      return existed ? { status: 200, id } : { status: 201, id, location: `/items/${id}` };
    }

    console.log("POST 1:", JSON.stringify(handlePost("mug")));
    console.log("POST 2:", JSON.stringify(handlePost("mug")));
    console.log("PUT 1:", JSON.stringify(handlePut("sku-9", "kettle")));
    console.log("PUT 2:", JSON.stringify(handlePut("sku-9", "kettle")));
    console.log("Total stored:", items.size);
  stdin: ""
  output: |
    POST 1: {"status":201,"location":"/items/1"}
    POST 2: {"status":201,"location":"/items/2"}
    PUT 1: {"status":201,"id":"sku-9","location":"/items/sku-9"}
    PUT 2: {"status":200,"id":"sku-9"}
    Total stored: 3
  text: Sending the exact same `POST` twice creates two distinct records (`/items/1` and `/items/2`), whereas repeating `PUT /items/sku-9` creates `/items/sku-9` with `201` and a `Location` header on the first call and then overwrites the same target key with `200` on the second call, leaving 3 total records in the map.
```

## Trace

```quarry-trace
caption: Trace HTTP method safety, idempotency, and retry behavior across standard verbs
columns:
- Method
- Safe
- Idempotent
- Typical status
rows:
- cells:
  - '`GET /orders/42`'
  - "Yes"
  - "Yes"
  - '`200` or `404`'
  text: A client may send it again by itself when the connection fails before the answer arrives. [src:rfc-9110-http]
- cells:
  - '`POST /orders`'
  - "No"
  - "No"
  - '`201` with `Location`'
  text: Creates a fresh server-assigned resource on each call; blind retries create duplicate resources unless the server recognizes the repeat, by natural deduplication or an application-level idempotency key. [src:mdn-idempotent] [src:stripe-idempotent-requests]
- cells:
  - '`PUT /orders/42`'
  - "No"
  - "Yes"
  - '`200` or `201`'
  text: Replaces the entire representation at `/orders/42`; repeating the exact request yields the same final state. [src:rfc-9110-http]
- cells:
  - '`PATCH /orders/42`'
  - "No"
  - Depends
  - '`200` or `409`'
  text: 'Setting `status: "paid"` is idempotent, whereas incrementing `count += 1` is not; [src:vercel-idempotency] typical outcomes are `200` on update or `409` on conflict. [src:azure-api-design]'
- cells:
  - '`DELETE /orders/42`'
  - "No"
  - "Yes"
  - '`204` or `404`'
  text: Second delete may return `404`, yet the resulting server state (resource absent) is unchanged. [src:mdn-idempotent]
```

## The trap

Two common API mistakes mislead HTTP clients and intermediaries: performing state-changing work on `GET` (such as `GET /orders/42/cancel`, which link prefetchers or crawlers can trigger unintentionally), [src:rfc-9110-http] and returning `200 OK` with `{"ok": false, "error": "..."}` in the body, which hides the failure from monitoring tools, retries, and caches that go by the status code. [src:google-sre-monitoring] [src:rfc-9205] [src:nginx-proxy]

## Quick checks

```quarry-quick
- id: backend-development/http-and-rest-api-design/http-anatomy-methods-and-status/qc-delete-idempotent
  q: A client generates a draft ID upfront and must retry a timed-out save without an idempotency key. Should it send `POST /v1/drafts` or `PUT /v1/drafts/d-7`, and what status codes distinguish the first save from a repeated save?
  a: Send `PUT /v1/drafts/d-7` because `PUT` is idempotent for full replacement at a known URI, whereas repeating `POST /v1/drafts` without an idempotency key can create duplicate records depending on endpoint behavior. Return `201 Created` (with a `Location` header) when creating the draft and `200 OK` or `204 No Content` when replacing an existing draft.
  why: RFC 9110 defines idempotency by the request's intended effect on server state (incidental effects like access logs are allowed), not by whether every response status code is identical.
  cite: rfc-9110-http
- id: backend-development/http-and-rest-api-design/http-anatomy-methods-and-status/qc-401-vs-403
  q: An authenticated user who lacks administrator permissions requests `DELETE /admin/tenants/7`. Should the API return `401 Unauthorized` or `403 Forbidden`?
  a: Return `403 Forbidden`.
  why: '`401` means the request lacks valid credentials. `403` means the server understood the request and refuses it, here because the known user lacks permission for the action.'
  cite: rfc-9110-http
- id: backend-development/http-and-rest-api-design/http-anatomy-methods-and-status/qc-get-mutation
  q: A client sends valid JSON to `POST /v1/coupons` that fails a domain validation check, and later sends a burst that exceeds its quota. Which `4xx` status codes distinguish those two rejections, and how do you inspect the live `POST` connection, TLS, and HTTP status exchange from the terminal?
  a: 'Return `422 Unprocessable Content` for the domain validation failure and `429 Too Many Requests` for the quota rejection. Inspect the live `POST` exchange with `curl -v -H ''Content-Type: application/json'' --data-binary @payload.json https://api.example.com/v1/coupons` (using the actual host and payload; avoid `-I`, which sends `HEAD` instead of `POST`).'
  why: Distinct `4xx` codes let clients separate domain validation failures from rate limits, and `curl -v` with `--data-binary` sends the actual `POST` request so the output shows connection diagnostics (including the resolved address), TLS handshake details, headers, and the `POST` response status.
  cite: mdn-http
```
