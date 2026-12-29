---
id: "809f9a9a-0f13-5367-8fe7-bed10aff6331"
slug: cors-rate-limiting-and-error-shape
title: CORS, rate limits, and error shape
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: backend-development/http-and-rest-api-design/cors-rate-limiting-and-error-shape
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: mdn-cors
    publisher: Mozilla
    title: 'MDN Web Docs: Cross-Origin Resource Sharing (CORS)'
    url: https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS
    accessed: "2026-12-09"
  - id: rfc-9457
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 9457: Problem Details for HTTP APIs'
    url: https://www.rfc-editor.org/rfc/rfc9457.html
    accessed: "2026-12-09"
  - id: owasp-api
    publisher: OWASP Foundation
    title: 'OWASP API Security Top 10 (API4: Unrestricted Resource Consumption)'
    url: https://api-security.owasp.org/
    accessed: "2026-12-09"
  - id: rfc-9110-http
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 9110: HTTP Semantics'
    url: https://www.rfc-editor.org/rfc/rfc9110.html
    accessed: "2026-12-09"
---

# CORS, rate limits, and error shape

## In plain words

Browser `fetch` calls to another origin trigger a **CORS** preflight `OPTIONS` request, and missing `Access-Control-Allow-Origin` headers block the browser from reading the response. CORS is enforced by browsers (not `curl` or server-to-server clients): servers must compare the incoming `Origin` against an exact allowlist, emit `Vary: Origin` (so shared caches partition stored responses by requesting origin instead of serving one origin's `Access-Control-Allow-Origin` header to another), and never pair `Access-Control-Allow-Origin: *` with `Access-Control-Allow-Credentials: true` because browsers require an explicit matching origin whenever credentials are included. [src:mdn-cors]

Placing a rate limiter early in the middleware pipeline rejects excess requests once a caller's quota is exhausted, before schema parsing or database work begins. A fixed-window limiter counts requests inside each discrete interval (such as one minute) and resets its counter to zero at the window boundary, allowing a client to spend one full quota right before reset and a second full quota immediately after. A **token bucket** holds up to `capacity` tokens (admitting short bursts while tokens remain) and refills at `rate` tokens per second; when fewer than one token remains, the server answers `429 Too Many Requests` and can include an optional `Retry-After` header. Key limits by authenticated tenant or user ID for logged-in calls and by client IP for public login or signup routes, backed by shared Redis state across multiple server instances. [src:owasp-api] [src:rfc-9110-http]

As an API error convention, RFC 9457 defines the **Problem Details** media type (`application/problem+json`) with five optional standard members: `type`, `title`, `status`, `detail`, and `instance` (an omitted `type` defaults to `about:blank`). RFC 9457 does not mandate this format for every HTTP `4xx` or `5xx` response, though adopting it consistently across error routes gives clients one predictable JSON structure to parse. [src:rfc-9457]

## Picture

```quarry-visual
caption: An illustrative token bucket depletes during a burst until excess requests receive 429, then refills linearly over time. [src:owasp-api] [src:rfc-9110-http]
alt: 'Line chart of an illustrative token-bucket level over time: capacity drops to empty during a burst, stays flat while excess requests are rejected, then rises linearly back to full capacity. [src:owasp-api] [src:rfc-9110-http]'
drawing:
  kind: vega_lite
  params:
    spec:
      title: Token bucket burst and refill
      data:
        values:
        - sec: 0
          tokens: 5
        - sec: 1
          tokens: 2
        - sec: 2
          tokens: 0
        - sec: 3
          tokens: 0
        - sec: 4
          tokens: 1
        - sec: 5
          tokens: 2
        - sec: 6
          tokens: 3
        - sec: 7
          tokens: 4
        - sec: 8
          tokens: 5
      mark: line
      encoding:
        x:
          field: sec
          type: quantitative
          title: Time (seconds)
        "y":
          field: tokens
          type: quantitative
          title: Tokens left
  alt: Vega-Lite line chart plotting remaining tokens dropping to empty during a burst and then refilling linearly back to full capacity. [src:owasp-api] [src:rfc-9110-http]
```

![Vega-Lite line chart plotting remaining tokens dropping to empty during a burst and then refilling linearly back to full capacity.](./assets/diagrams/cors-rate-limiting-and-error-shape-picture-1.svg)

## Why it works

Without rate limiting, credential-stuffing bots or a buggy retry loop can saturate database connections in seconds. Returning `429` Problem Details with an optional `Retry-After` header lets compliant SDKs back off instead of retrying immediately. [src:owasp-api] [src:rfc-9457]

## The rule

Allowlist exact CORS origins with `Vary: Origin`, enforce token-bucket or sliding-window rate limits returning `429` (optionally with `Retry-After`), and adopt RFC 9457 `application/problem+json` as a consistent API convention for structured `4xx` and `5xx` error responses. [src:mdn-cors] [src:rfc-9110-http] [src:rfc-9457]

## How to do it

1. Place one centralized error-serialization middleware at the outermost layer of the request pipeline (wrapping downstream auth, rate-limit, validation, and route handlers) so caught validation, quota, and unhandled server faults serialize into consistent `application/problem+json` payloads while omitting internal stack traces or secrets from `detail` in production responses. [src:rfc-9457] [src:owasp-api]
2. Validate the request's `Origin` header against an explicit configuration allowlist and echo only that matched origin plus `Vary: Origin`. [src:mdn-cors]
3. Handle `OPTIONS` preflight requests by returning `204 No Content` with `Access-Control-Allow-Methods`, `Access-Control-Allow-Headers`, `Access-Control-Max-Age`, and `Access-Control-Allow-Credentials: true` when the cross-origin request includes credentials. [src:mdn-cors]
4. Track token-bucket state per user or API key (and per IP on unauthenticated routes) using atomic increments or Lua scripts in shared storage. [src:owasp-api]
5. Return `429 Too Many Requests` when tokens are insufficient, optionally attaching `Retry-After` in integer seconds (or an HTTP-date). [src:rfc-9110-http]

## Worked example

```quarry-example
- id: backend-development/http-and-rest-api-design/cors-rate-limiting-and-error-shape/token-bucket-and-problem-json
  title: Simulate a token bucket returning 200 or RFC 9457 429
  code: |
    function makeBucket(capacity, refillPerSec) {
      let tokens = capacity;
      let lastSec = 0;
      return (nowSec) => {
        tokens = Math.min(capacity, tokens + (nowSec - lastSec) * refillPerSec);
        lastSec = nowSec;
        if (tokens >= 1) {
          tokens -= 1;
          return { status: 200, headers: { "Content-Type": "application/json" }, remaining: tokens };
        }
        return {
          status: 429,
          headers: { "Content-Type": "application/problem+json", "Retry-After": "1" },
          body: {
            type: "https://api.example.com/probs/rate-limit",
            title: "Too Many Requests",
            status: 429,
            detail: "Rate limit exceeded; retry after 1 second."
          }
        };
      };
    }

    const allow = makeBucket(2, 1);
    for (const t of [0, 0, 0, 1]) {
      const res = allow(t);
      console.log(`t=${t} status=${res.status} ct=${res.headers["Content-Type"]}` + (res.remaining !== undefined ? ` left=${res.remaining}` : ` retry=${res.headers["Retry-After"]}`));
    }
  stdin: ""
  output: |
    t=0 status=200 ct=application/json left=1
    t=0 status=200 ct=application/json left=0
    t=0 status=429 ct=application/problem+json retry=1
    t=1 status=200 ct=application/json left=0
  text: This standalone token-bucket helper builds the RFC 9457 `application/problem+json` response directly to keep the snippet self-contained (in a production HTTP app, the rate-limit middleware typically passes or throws the quota fault to the outermost error-serialization middleware). Observe how `makeBucket(capacity, refillPerSec)` keeps burst `capacity` separate from steady-state `refillPerSec`, switches `Content-Type` from `application/json` on `200` to `application/problem+json` with `Retry-After` on `429`, and updates remaining tokens across calls. [src:owasp-api] [src:rfc-9457]
```

## Trace

```quarry-trace
caption: Trace bucket state across the worked example's simulated burst and refill calls. [src:owasp-api]
columns:
- Call time
- Tokens after refill
- Decision
- Tokens left
rows:
- cells:
  - '`t = 0` (#1)'
  - "2"
  - '`200 OK`'
  - "1"
  text: Consumes one token from the example's initial capacity. [src:owasp-api]
- cells:
  - '`t = 0` (#2)'
  - "1"
  - '`200 OK`'
  - "0"
  text: Consumes the final burst token, leaving the bucket empty. [src:owasp-api]
- cells:
  - '`t = 0` (#3)'
  - "0"
  - '`429` (`Retry-After: 1`)'
  - "0"
  text: No tokens remain, so the call returns `429` with `application/problem+json` and an optional `Retry-After` header. [src:rfc-9110-http] [src:rfc-9457]
- cells:
  - '`t = 1` (#4)'
  - "1"
  - '`200 OK`'
  - "0"
  text: One simulated second elapses, refilling one token and admitting the next request. [src:owasp-api]
```

## The trap

Reflecting any incoming `Origin` header verbatim (`res.setHeader("Access-Control-Allow-Origin", req.headers.origin)`) alongside `Access-Control-Allow-Credentials: true` lets any malicious website read authenticated user responses from the browser. Also remember CORS never replaces server-side authentication because non-browser clients ignore CORS headers completely. [src:mdn-cors] [src:owasp-api]

## Quick checks

```quarry-quick
- id: backend-development/http-and-rest-api-design/cors-rate-limiting-and-error-shape/qc-cors-wildcard
  q: 'A credentialed browser `fetch` from `https://app.example.com` receives `Access-Control-Allow-Origin: *` and `Access-Control-Allow-Credentials: true`, and the browser blocks JavaScript from reading the response. What caused the block, and what exact CORS headers should replace it?'
  a: 'Browsers reject `Access-Control-Allow-Origin: *` whenever credentials are included because the response must name one explicit origin matching the caller. After confirming `https://app.example.com` is on the server''s allowlist, return `Access-Control-Allow-Origin: https://app.example.com`, `Access-Control-Allow-Credentials: true`, and `Vary: Origin`.'
  why: 'Echoing only an exact allowlisted origin satisfies the browser''s credentialed CORS rule while `Vary: Origin` prevents shared caches from serving that header to a different origin.'
  cite: mdn-cors
- id: backend-development/http-and-rest-api-design/cors-rate-limiting-and-error-shape/qc-fixed-window-burst
  q: Why can a naive fixed-window rate limiter (for example, 100 req/min) admit 200 requests inside two seconds?
  a: Because the counter resets at each fixed minute boundary, a client can spend 100 requests at 12:00:59 and another 100 at 12:01:00 immediately after the reset.
  why: Token buckets and sliding windows smooth rate enforcement across boundaries instead of resetting a counter abruptly every minute.
  cite: owasp-api
- id: backend-development/http-and-rest-api-design/cors-rate-limiting-and-error-shape/qc-problem-details
  q: 'An endpoint returns `422 Unprocessable Content` with `Content-Type: application/problem+json` containing `title`, `status`, `detail`, and `instance`, while omitting `type`. Is this a valid RFC 9457 Problem Details response, and what does the omitted `type` default to?'
  a: Yes. All five standard members (`type`, `title`, `status`, `detail`, `instance`) are optional under RFC 9457, and an omitted `type` defaults to `about:blank`.
  why: When `type` defaults to `about:blank`, callers interpret the error using the HTTP status code's standard semantics while reading `detail` and `instance` from one consistent envelope.
  cite: rfc-9457
```
