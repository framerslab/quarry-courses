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
    url: https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS
    accessed: "2026-12-23"
    license: CC BY-SA 2.5 or later
  - id: rfc-9457
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 9457: Problem Details for HTTP APIs'
    url: https://www.rfc-editor.org/rfc/rfc9457.html
    accessed: "2026-12-09"
  - id: rfc-9110-http
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 9110: HTTP Semantics'
    url: https://www.rfc-editor.org/rfc/rfc9110.html
    accessed: "2026-12-09"
  - id: owasp-cors
    publisher: OWASP Foundation
    title: OWASP CORS Security Cheat Sheet
    url: https://cheatsheetseries.owasp.org/cheatsheets/CORS_Security_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: azure-throttling
    publisher: Microsoft
    title: 'Azure Architecture Center: Throttling pattern'
    url: https://learn.microsoft.com/en-us/azure/architecture/patterns/throttling
    accessed: "2026-12-24"
    license: All rights reserved
  - id: azure-retry-storm
    publisher: Microsoft
    title: 'Azure Architecture Center: Retry Storm antipattern'
    url: https://learn.microsoft.com/en-us/azure/architecture/antipatterns/retry-storm/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: nginx-rate-limiting
    publisher: F5 (NGINX)
    title: 'NGINX Community Blog: Rate Limiting with NGINX'
    url: https://blog.nginx.org/blog/rate-limiting-nginx
    accessed: "2026-12-24"
    license: All rights reserved
  - id: redis-rate-limiter
    publisher: Redis
    title: 'Redis documentation: Redis rate limiter'
    url: https://redis.io/docs/latest/develop/use-cases/rate-limiter/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: redis-rate-limit-algorithms
    publisher: Redis
    title: 'Redis tutorial: Build 5 Rate Limiters with Redis'
    url: https://redis.io/tutorials/howtos/ratelimiting/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: rfc-6585
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 6585: Additional HTTP Status Codes'
    url: https://www.rfc-editor.org/rfc/rfc6585.html#section-4
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "4. 429 Too Many Requests"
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
---

# CORS, rate limits, and error shape

## In plain words

Browser `fetch` calls to another origin fall under **CORS**. A call outside the simple kinds, such as a `PATCH` or one that sends `application/json`, triggers a preflight `OPTIONS` request first, unless the browser has a cached permission for it, and without a matching `Access-Control-Allow-Origin` header the browser keeps the response from the page's script. Simple requests, such as a plain `GET`, skip the preflight. [src:mdn-cors] [src:owasp-cors] CORS is enforced by browsers (not `curl` or server-to-server clients). A public API that needs no credentials can answer `Access-Control-Allow-Origin: *`. A server that accepts credentialed browser calls must instead compare the incoming `Origin` against an exact allowlist, name the matched origin, emit `Vary: Origin` (so shared caches partition stored responses by requesting origin instead of serving one origin's `Access-Control-Allow-Origin` header to another), and never pair `Access-Control-Allow-Origin: *` with `Access-Control-Allow-Credentials: true` because browsers require an explicit matching origin whenever credentials are included. [src:owasp-cors] [src:mdn-cors]

Placing a rate limiter early in the middleware pipeline rejects excess requests once a caller's quota is exhausted, before schema parsing or database work begins. [src:azure-throttling] [src:redis-rate-limiter] A fixed-window limiter counts requests inside each discrete interval (such as one minute) and resets its counter to zero at the window boundary, allowing a client to spend one full quota right before reset and a second full quota immediately after. [src:redis-rate-limit-algorithms] A **token bucket** holds up to `capacity` tokens (admitting short bursts while tokens remain) and refills at `rate` tokens per second; when fewer than one token remains, the server answers `429 Too Many Requests` and can include an optional `Retry-After` header. [src:redis-rate-limit-algorithms] [src:rfc-6585] Key limits by authenticated tenant or user ID for logged-in calls and by client IP for public login or signup routes, backed by shared Redis state across multiple server instances. [src:redis-rate-limiter] [src:nginx-rate-limiting]

As an API error convention, RFC 9457 defines the **Problem Details** media type (`application/problem+json`) with five optional standard members: `type`, `title`, `status`, `detail`, and `instance` (an omitted `type` defaults to `about:blank`). [src:rfc-9457] RFC 9457 does not mandate this format for every HTTP `4xx` or `5xx` response, though adopting it consistently across error routes gives clients one predictable JSON structure to parse. [src:rfc-9457]

## Picture

```quarry-visual
caption: 'An illustrative token bucket that refills one token per second: a burst empties it, each refilled token is spent at once while the burst lasts, and then the bucket fills up again.'
alt: 'Line chart of an illustrative token bucket over eight seconds: the tokens left fall from five to zero during a burst, stay at zero for one second while an admitted request spends the refilled token and the other requests are rejected, then rise by one token per second back to five.'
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
  alt: Vega-Lite line chart plotting remaining tokens dropping to empty during a burst and then refilling linearly back to full capacity.
```

![Vega-Lite line chart plotting remaining tokens dropping to empty during a burst and then refilling linearly back to full capacity.](./assets/diagrams/cors-rate-limiting-and-error-shape-picture-1.svg)

## Why it works

Without rate limiting, an abusive client or a buggy retry loop can overload an API and the databases behind it. [src:redis-rate-limiter] [src:azure-retry-storm] Returning `429` Problem Details with an optional `Retry-After` header lets compliant SDKs back off instead of retrying immediately. [src:rfc-6585] [src:rfc-9457] [src:azure-retry-storm]

## The rule

For credentialed browser calls, allowlist exact CORS origins with `Vary: Origin`, [src:owasp-cors] enforce token-bucket or sliding-window rate limits returning `429` (optionally with `Retry-After`), [src:redis-rate-limit-algorithms] [src:rfc-6585] and adopt RFC 9457 `application/problem+json` as a consistent API convention for structured `4xx` and `5xx` error responses. [src:rfc-9457]

## How to do it

1. Place one centralized error-serialization middleware where it catches errors from auth, rate limiting, validation, and route handlers: the outermost layer of an onion-style pipeline, or the last handler registered in Express, so caught validation, quota, and unhandled server faults serialize into consistent `application/problem+json` payloads while omitting internal stack traces or secrets from `detail` in production responses. [src:aspnet-middleware] [src:express-error-handling] [src:rfc-9457]
2. For credentialed calls, validate the request's `Origin` header against an explicit configuration allowlist and echo only that matched origin plus `Vary: Origin`. Send `Access-Control-Allow-Credentials: true` on the actual response as well as on the preflight, even when the visitor has no cookie. [src:owasp-cors] [src:mdn-cors]
3. Answer `OPTIONS` preflight requests before authentication runs, because browsers send a preflight without cookies or an `Authorization` header. Return `204 No Content` with the matched `Access-Control-Allow-Origin`, `Access-Control-Allow-Methods`, `Access-Control-Allow-Headers`, and `Access-Control-Max-Age`, plus `Access-Control-Allow-Credentials: true` when the page calls `fetch` with `credentials: "include"`. [src:mdn-cors]
4. Keep one token bucket per user or API key (and per IP on unauthenticated routes) in shared storage. Run the refill, the check, and the deduction as one atomic step, such as a Redis Lua script, so two servers cannot spend the same token. [src:redis-rate-limiter] [src:nginx-rate-limiting]
5. Return `429 Too Many Requests` when tokens are insufficient, optionally attaching `Retry-After` in integer seconds (or an HTTP-date). [src:rfc-6585] [src:rfc-9110-http] A cross-origin page can read that header only when the response exposes it through `Access-Control-Expose-Headers`. [src:mdn-cors]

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
  text: 'This standalone token-bucket helper builds the RFC 9457 `application/problem+json` response directly to keep the snippet self-contained (in a production HTTP app, the rate-limit middleware typically passes or throws the quota fault to the outermost error-serialization middleware). Observe how `makeBucket(capacity, refillPerSec)` keeps burst `capacity` separate from steady-state `refillPerSec`, switches `Content-Type` from `application/json` on `200` to `application/problem+json` with `Retry-After` on `429`, and updates remaining tokens across calls. The fixed `Retry-After: 1` fits this refill of one token per second; a slower refill needs a longer delay.'
```

## Trace

```quarry-trace
caption: Trace bucket state across the worked example's simulated burst and refill calls.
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
  text: The bucket starts full, so a first burst does not wait for a refill.
- cells:
  - '`t = 0` (#2)'
  - "1"
  - '`200 OK`'
  - "0"
  text: Both calls carry the same time, so nothing is refilled between them.
- cells:
  - '`t = 0` (#3)'
  - "0"
  - '`429` (`Retry-After: 1`)'
  - "0"
  text: A refused call takes no token, so it does not delay the next refill.
- cells:
  - '`t = 1` (#4)'
  - "1"
  - '`200 OK`'
  - "0"
  text: The refill is worked out from the elapsed time when a call arrives, so no timer has to run.
```

## The trap

Reflecting any incoming `Origin` header verbatim (`res.setHeader("Access-Control-Allow-Origin", req.headers.origin)`) alongside `Access-Control-Allow-Credentials: true` lets any website read a signed-in user's responses whenever the browser attaches the login cookie to its request. [src:owasp-cors] [src:mdn-cors] Also remember CORS never replaces server-side authentication because non-browser clients ignore CORS headers completely. [src:owasp-cors]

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
  cite: redis-rate-limit-algorithms
- id: backend-development/http-and-rest-api-design/cors-rate-limiting-and-error-shape/qc-problem-details
  q: 'An endpoint returns `422 Unprocessable Content` with `Content-Type: application/problem+json` containing `title`, `status`, `detail`, and `instance`, while omitting `type`. Is this a valid RFC 9457 Problem Details response, and what does the omitted `type` default to?'
  a: Yes. All five standard members (`type`, `title`, `status`, `detail`, `instance`) are optional under RFC 9457, and an omitted `type` defaults to `about:blank`.
  why: When `type` defaults to `about:blank`, callers interpret the error using the HTTP status code's standard semantics while reading `detail` and `instance` from one consistent envelope.
  cite: rfc-9457
```
