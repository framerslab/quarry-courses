---
id: "65f4bd94-a93a-58e4-b524-0f27d90a9300"
slug: http-caching-etags-and-cdns
title: HTTP caching, ETags, and CDNs
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: backend-development/databases-transactions-and-caching/http-caching-etags-and-cdns
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: rfc-9111-cache
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 9111: HTTP Caching (Cache-Control, ETags, Vary, and Shared Caches)'
    url: https://www.rfc-editor.org/rfc/rfc9111.html
    accessed: "2026-12-09"
  - id: mdn-caching
    publisher: Mozilla
    title: 'MDN Web Docs: HTTP caching'
    url: https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching
    accessed: "2026-12-24"
    license: CC BY-SA 2.5 or later
  - id: rfc-9110
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 9110: HTTP Semantics'
    url: https://www.rfc-editor.org/rfc/rfc9110.html#section-13
    accessed: "2026-12-23"
    license: IETF Trust Legal Provisions
    section: Conditional Requests
  - id: mdn-conditional-requests
    publisher: Mozilla
    title: 'MDN Web Docs: HTTP conditional requests'
    url: https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Conditional_requests
    accessed: "2026-12-24"
    license: CC BY-SA 2.5 or later
    section: Validators
  - id: rfc-5861
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 5861: HTTP Cache-Control Extensions for Stale Content'
    url: https://www.rfc-editor.org/rfc/rfc5861.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
  - id: rfc-8246
    publisher: Internet Engineering Task Force (IETF)
    title: 'RFC 8246: HTTP Immutable Responses'
    url: https://www.rfc-editor.org/rfc/rfc8246.html
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
  - id: mdn-acao
    publisher: Mozilla
    title: 'MDN Web Docs: Access-Control-Allow-Origin header'
    url: https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Access-Control-Allow-Origin
    accessed: "2026-12-24"
    license: CC BY-SA 2.5 or later
    section: CORS and caching
  - id: curl-manpage
    publisher: curl project
    title: 'curl manual page: How To Use'
    url: https://curl.se/docs/manpage.html#-D
    accessed: "2026-12-23"
    license: curl
    section: --dump-header
---

# HTTP caching, ETags, and CDNs

## In plain words

HTTP response headers (`Cache-Control`, `ETag`, and `Vary`) tell browsers and **CDN edge nodes** whether a `GET` response may be stored, when a stored response becomes stale, and how to revalidate it with `304 Not Modified`. When a browser or CDN edge serves a fresh cached response, the request is answered from that cache rather than forwarded to the origin server. [src:rfc-9111-cache] [src:mdn-caching]

`Cache-Control` directives control where and how long a response stays fresh: `public, max-age=60, s-maxage=300` marks the response fresh for 60 seconds in a browser cache and for 300 seconds in a shared CDN cache (under RFC 9111, `s-maxage` also requires a shared cache to validate the response with the origin before reusing it once stale) [src:rfc-9111-cache]; in a policy without `s-maxage`, `stale-while-revalidate=60` lets a cache that supports it serve a slightly stale copy immediately while refreshing in the background [src:rfc-5861]; `private, no-cache` allows only a private cache dedicated to one user (such as the user's browser) to store a copy and requires successful revalidation before reuse; and `no-store` forbids caching sensitive financial or personal responses anywhere. [src:rfc-9111-cache]

An **`ETag`** identifies a resource representation using either a strong validator (like `"v42"`, which guarantees byte-for-byte identity so byte-distinct variants such as gzip versus uncompressed identity encodings require distinct strong `ETag` values) or a weak validator (like `W/"v42"`, which indicates semantic equivalence without byte-for-byte identity). [src:mdn-conditional-requests] [src:rfc-9110] When a cached copy becomes stale, the client sends `If-None-Match`; the origin selects the negotiated representation first and compares `If-None-Match` against that representation's `ETag` using weak comparison (treating `"v42"` and `W/"v42"` as matching), replying `304 Not Modified` with an empty body on a match so the cache reuses its stored payload instead of transferring the body again. [src:rfc-9110] [src:mdn-caching] Whenever a response varies by a request header (such as `Accept-Encoding` or `Accept-Language`), list it in `Vary` so compliant shared caches partition stored entries by those header values instead of serving one variant for another. [src:rfc-9111-cache] [src:mdn-caching]

## Picture

```quarry-visual
caption: Conditional If-None-Match revalidation lets the origin reply 304 without resending the body (shown with an example s-maxage of 60 seconds). [src:rfc-9110]
alt: 'Sequence diagram across Client, CDN Edge, and OriginAPI showing the initial 200 response delivering ETag: "v42" through CDN Edge to Client, and a later request sending If-None-Match: "v42" to receive 304 Not Modified.'
drawing:
  kind: mermaid
  params:
    source: |-
      sequenceDiagram
        participant C as Client
        participant E as CDN Edge
        participant O as OriginAPI
        C->>E: GET /catalog
        E->>O: cache miss
        O-->>E: 200 ETag "v42"
        E-->>C: 200 ETag "v42" (s-maxage=60)
        C->>E: GET If-None-Match "v42"
        E->>O: revalidate "v42"
        O-->>E: 304 Not Modified
        E-->>C: 304 (reuse body)
    title: HTTP ETag & CDN revalidation
  alt: Sequence diagram showing Client fetching /catalog via CDN Edge, which misses and queries OriginAPI; OriginAPI returns 200 with ETag "v42" to CDN Edge, which forwards it to Client (example s-maxage=60); Client later revalidates with If-None-Match "v42" through CDN Edge to OriginAPI and receives 304 Not Modified.
```

![Sequence diagram showing Client fetching /catalog via CDN Edge, which misses and queries OriginAPI; OriginAPI returns 200 with ETag "v42" to CDN Edge, which forwards it to Client (example s-maxage=60); Client later revalidates with If-None-Match "v42" through CDN Edge to OriginAPI and receives 304 Not Modified.](./assets/diagrams/http-caching-etags-and-cdns-picture-1.svg)

## Why it works

Accurate `Cache-Control` and `ETag` policies shift repeat public reads off origin servers and avoid resending unchanged bodies [src:mdn-caching], while misconfiguring `public` on an authenticated endpoint allows a shared CDN to store User A's private JSON and serve it to User B. [src:rfc-9111-cache] [src:mdn-caching]

## The rule

Set `Cache-Control: no-store` or `private, no-cache` on user-specific authenticated endpoints [src:mdn-caching]; use `public, max-age=..., s-maxage=...` with `ETag` (and `Vary` whenever request headers affect representation selection) only on representations that anyone may read [src:mdn-caching] [src:rfc-9111-cache], and use fingerprinted filenames with `immutable` for static assets. [src:mdn-caching]

## How to do it

1. Classify each route with an appropriate caching policy, such as immutable static (`public, max-age=31536000, immutable`) [src:mdn-caching], shared dynamic (for example `public, max-age=60, stale-while-revalidate=30`) [src:rfc-9111-cache] [src:rfc-5861], or private (`private, no-cache` or `no-store`). [src:mdn-caching]
2. Select the negotiated representation first and emit `Vary: Accept-Encoding` (and `Vary: Origin` when reflecting allowlisted CORS origins) so compliant shared caches partition entries by those request headers. [src:rfc-9111-cache] [src:rfc-9110] [src:mdn-acao]
3. Compute a deterministic `ETag` for that specific representation (distinct strong ETags for byte-distinct encodings) and compare `req.headers["if-none-match"]` using weak comparison before serializing large payloads. [src:rfc-9110]
4. Return `304 Not Modified` with an empty body and the applicable `ETag`, `Cache-Control`, and `Vary` headers on a match (or `200 OK` with the selected representation on a mismatch). [src:rfc-9110] [src:mdn-caching]
5. Before you enable CDN caching on an API path, read the live `GET` headers with `curl -sD - -o /dev/null <url>` (`-I` sends `HEAD` instead of `GET`). For a route that needs a login, send a test user's credentials so that you see the real `200` response. [src:curl-manpage]

## Worked example

```quarry-example
- id: backend-development/databases-transactions-and-caching/http-caching-etags-and-cdns/etag-304-handler
  title: Revalidate an API resource with ETag and If-None-Match
  code: |
    const resource = { version: 7, items: ["alpha", "beta"] };

    function weakOpaque(tag) {
      return typeof tag === "string" ? tag.trim().replace(/^W\//, "") : "";
    }

    function matchesIfNoneMatch(header, currentEtag) {
      if (!header) return false;
      if (header.trim() === "*") return true;
      const target = weakOpaque(currentEtag);
      return header.split(",").some((part) => weakOpaque(part) === target);
    }

    function getCatalog(reqHeaders) {
      const etag = `"v${resource.version}"`;
      const cacheControl = "public, max-age=30, s-maxage=120";
      if (matchesIfNoneMatch(reqHeaders["if-none-match"], etag)) {
        return { status: 304, headers: { etag, "cache-control": cacheControl }, body: "" };
      }
      return { status: 200, headers: { etag, "cache-control": cacheControl }, body: JSON.stringify(resource) };
    }

    const first = getCatalog({});
    const strongMatch = getCatalog({ "if-none-match": first.headers.etag });
    const listWeakMatch = getCatalog({ "if-none-match": `"v5", W/${first.headers.etag}` });
    const wildcardMatch = getCatalog({ "if-none-match": "*" });
    console.log("First:", first.status, first.headers.etag, "bytes=", first.body.length);
    console.log("Strong match:", strongMatch.status, strongMatch.headers.etag, "bytes=", strongMatch.body.length);
    console.log("List/weak match:", listWeakMatch.status, listWeakMatch.headers.etag, "bytes=", listWeakMatch.body.length);
    console.log("Wildcard match:", wildcardMatch.status, wildcardMatch.headers.etag, "bytes=", wildcardMatch.body.length);
  stdin: ""
  output: |
    First: 200 "v7" bytes= 38
    Strong match: 304 "v7" bytes= 0
    List/weak match: 304 "v7" bytes= 0
    Wildcard match: 304 "v7" bytes= 0
  text: 'The initial request returns `200 OK` with `ETag: "v7"`, `Cache-Control`, and a 38-byte ASCII JSON body (`Vary` is omitted because this single-representation handler does not vary by request headers). `matchesIfNoneMatch` handles `*` wildcards and comma-separated tag lists using RFC 9110 weak comparison (`weakOpaque`) [src:rfc-9110], returning `304 Not Modified` with a 0-byte body for strong `"v7"`, weak `W/"v7"` inside a list, and `*`. Splitting the list at commas works here because these tags contain none.'
```

## Trace

```quarry-trace
caption: Distinguish Cache-Control directives across browsers and shared CDN caches
columns:
- Cache-Control header
- Browser stores?
- Shared CDN stores?
- Use case
rows:
- cells:
  - '`no-store`'
  - "No"
  - "No"
  - Secrets, banking, private PII.
  text: The directive binds caches that follow the standard. It gives no privacy against a compromised cache or an eavesdropper on the network. [src:rfc-9111-cache]
- cells:
  - '`private, no-cache`'
  - Yes (must revalidate)
  - "No"
  - Authenticated user profile with `ETag`.
  text: The browser asks the origin each time before it reuses its copy. When the `ETag` matches, that costs one round trip and a `304 Not Modified` without a body. [src:rfc-9111-cache] [src:rfc-9110]
- cells:
  - '`public, max-age=60, s-maxage=300`'
  - 'Yes (example: 60 s)'
  - 'Yes (example: 300 s)'
  - Public product catalog or docs API.
  text: '`s-maxage` overrides `max-age` specifically for shared caches and CDNs (60 s and 300 s are illustrative lifetimes). [src:rfc-9111-cache]'
- cells:
  - '`public, max-age=31536000, immutable`'
  - Yes (365 d)
  - Yes (365 d)
  - Content-hashed assets (`app.8f2a.js`).
  text: The origin should keep the bytes at a URL stable while the response is fresh (a content-hashed URL achieves this); browsers normally skip revalidation during the 365-day freshness window, though a forced reload can trigger revalidation. [src:rfc-8246] [src:mdn-caching]
```

## The trap

Two caching mistakes to avoid: assuming `Cache-Control: no-cache` prevents storage (it permits storage as long as the cache revalidates; use `no-store` for sensitive data), and omitting `Vary` when responses differ by request headers such as `Accept-Encoding` or `Accept-Language`, so a shared cache can serve one variant to clients expecting another. [src:mdn-caching] When you check the live headers, confirm that user-specific routes, called as a signed-in test user, send `private, no-cache` or `no-store` (never `public`) and that any header-dependent representation lists every varying request header in `Vary`. [src:curl-manpage] [src:mdn-caching]

## Quick checks

```quarry-quick
- id: backend-development/databases-transactions-and-caching/http-caching-etags-and-cdns/qc-no-cache-vs-no-store
  q: 'You expose two authenticated endpoints: `GET /v1/profile` (which a user''s browser may store if it revalidates with an `ETag` before reuse) and `GET /v1/bank-statements/9` (which must never be written to any cache). Which `Cache-Control` header fits each endpoint?'
  a: 'Send `Cache-Control: private, no-cache` paired with an `ETag` on `GET /v1/profile`, and `Cache-Control: no-store` on `GET /v1/bank-statements/9`.'
  why: '`private` limits storage to a single-user private cache (excluding shared CDNs) while `no-cache` requires origin validation before reuse, whereas `no-store` forbids storing the response in any cache.'
  cite: rfc-9111-cache
- id: backend-development/databases-transactions-and-caching/http-caching-etags-and-cdns/qc-s-maxage
  q: 'A public catalog API sends `Cache-Control: public, max-age=60, s-maxage=300`, while a frontend bundle is served at an unversioned URL `/assets/app.js` instead of `/assets/app.8f2a.js`. At age `t = 315 s`, may an RFC 9111 shared CDN reuse the catalog response without validating it, and why should you leave `immutable` off `/assets/app.js`?'
  a: No. At age `t = 315 s`, the catalog response is 15 seconds stale past `s-maxage=300`; under RFC 9111, `s-maxage` requires a shared cache to validate the stale response with the origin before reusing it. Leave `immutable` off `/assets/app.js` because browsers can otherwise skip revalidation while a cached copy is fresh even after the bytes change at that URL; reserve `immutable` for content-hashed URLs.
  why: Without that validation, shoppers could keep seeing old catalog data after the 300 seconds. With `immutable` on a URL whose bytes change, a browser can keep running the old bundle until its copy goes stale.
  cite: rfc-9111-cache
- id: backend-development/databases-transactions-and-caching/http-caching-etags-and-cdns/qc-cdn-private-leak
  q: 'A public `GET /v1/docs` endpoint serves gzip and uncompressed (identity) representations based on `Accept-Encoding` and currently assigns the same strong `ETag: "v42"` to both without a `Vary` header. What bug can hit a client that cannot decode gzip, and how should the origin fix `Vary`, its `ETag` values, and conditional `If-None-Match` handling?'
  a: 'Without `Vary: Accept-Encoding`, a shared CDN can send cached gzip bytes to a client that cannot decode them. Emit `Vary: Accept-Encoding` and assign distinct strong `ETag` values to the gzip and identity representations (such as `"v42-gzip"` and `"v42-id"`). On a conditional request, select the representation first, then compare `If-None-Match` with that representation''s `ETag` using weak comparison: send a bodyless `304 Not Modified` with the applicable `ETag`, `Cache-Control`, and `Vary` headers on a match, or `200 OK` with the selected representation on a mismatch.'
  why: 'Two byte-distinct encodings are separate representations that cannot share one strong `ETag`; `Vary: Accept-Encoding` partitions shared cache entries by encoding, and selecting the representation before checking `If-None-Match` ensures the `304` or `200` matches the client''s negotiated variant.'
  cite: rfc-9110
```
