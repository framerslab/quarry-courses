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
    title: 'MDN Web Docs: HTTP Caching'
    url: https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching
    accessed: "2026-12-09"
---

# HTTP caching, ETags, and CDNs

## In plain words

HTTP response headers (`Cache-Control`, `ETag`, and `Vary`) tell browsers and **CDN edge nodes** whether a `GET` response may be stored, when a stored response becomes stale, and how to revalidate it with `304 Not Modified`. When a browser or CDN edge serves a fresh cached response, the request is answered from that cache rather than forwarded to the origin server. [src:rfc-9111-cache] [src:mdn-caching]

`Cache-Control` directives control where and how long a response stays fresh: `public, max-age=60, s-maxage=300` marks the response fresh for 60 seconds in a browser cache and for 300 seconds in a shared CDN cache (under RFC 9111, `s-maxage` also requires a shared cache to validate the response with the origin before reusing it once stale); `stale-while-revalidate=60` lets the CDN serve a slightly stale copy immediately while refreshing in the background; `private, no-cache` allows only a private cache dedicated to one user (such as the user's browser) to store a copy and requires successful revalidation before reuse; and `no-store` forbids caching sensitive financial or personal responses anywhere. [src:rfc-9111-cache]

An **`ETag`** identifies a resource representation using either a strong validator (like `"v42"`, which guarantees byte-for-byte identity so byte-distinct variants such as gzip versus uncompressed identity encodings require distinct strong `ETag` values) or a weak validator (like `W/"v42"`, which indicates semantic equivalence without byte-for-byte identity). When a cached copy becomes stale, the client sends `If-None-Match`; the origin selects the negotiated representation first and compares `If-None-Match` against that representation's `ETag` using weak comparison (treating `"v42"` and `W/"v42"` as matching), replying `304 Not Modified` with an empty body on a match so the cache reuses its stored payload instead of transferring the body again. Whenever a response varies by a request header (such as `Accept-Encoding` or `Accept-Language`), list it in `Vary` so compliant shared caches partition stored entries by those header values instead of serving one variant for another. [src:rfc-9111-cache] [src:mdn-caching]

## Picture

```quarry-visual
caption: Conditional If-None-Match revalidation lets the origin reply 304 without resending the body (shown with an example s-maxage of 60 seconds). [src:rfc-9111-cache]
alt: 'Sequence diagram across Client, CDN Edge, and OriginAPI showing the initial 200 response delivering ETag: "v42" through CDN Edge to Client, and a later request sending If-None-Match: "v42" to receive 304 Not Modified. [src:rfc-9111-cache]'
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
  alt: Sequence diagram showing Client fetching /catalog via CDN Edge, which misses and queries OriginAPI; OriginAPI returns 200 with ETag "v42" to CDN Edge, which forwards it to Client (example s-maxage=60); Client later revalidates with If-None-Match "v42" through CDN Edge to OriginAPI and receives 304 Not Modified. [src:rfc-9111-cache]
```

![Sequence diagram showing Client fetching /catalog via CDN Edge, which misses and queries OriginAPI; OriginAPI returns 200 with ETag "v42" to CDN Edge, which forwards it to Client (example s-maxage=60); Client later revalidates with If-None-Match "v42" through CDN Edge to OriginAPI and receives 304 Not Modified.](./assets/diagrams/http-caching-etags-and-cdns-picture-1.svg)

## Why it works

Accurate `Cache-Control` and `ETag` policies shift repeat public reads off origin servers and avoid resending unchanged bodies, while misconfiguring `public` on an authenticated endpoint allows a shared CDN to store User A's private JSON and serve it to User B. [src:rfc-9111-cache]

## The rule

Set `Cache-Control: no-store` or `private, no-cache` on user-specific authenticated endpoints; use `public, max-age=..., s-maxage=...` with `ETag` (and `Vary` whenever request headers affect representation selection) only on genuinely shared representations (even when requests carry an `Authorization` header), and use fingerprinted filenames with `immutable` for static assets. [src:rfc-9111-cache] [src:mdn-caching]

## How to do it

1. Classify each route with an appropriate caching policy, such as immutable static (`public, max-age=31536000, immutable`), shared dynamic (for example `public, s-maxage=60, stale-while-revalidate=30`), or private (`private, no-cache` or `no-store`). [src:rfc-9111-cache] [src:mdn-caching]
2. Select the negotiated representation first and emit `Vary: Accept-Encoding` (and `Vary: Origin` when reflecting allowlisted CORS origins) so compliant shared caches partition entries by those request headers. [src:rfc-9111-cache]
3. Compute a deterministic `ETag` for that specific representation (distinct strong ETags for byte-distinct encodings) and compare `req.headers["if-none-match"]` using weak comparison before serializing large payloads. [src:rfc-9111-cache]
4. Return `304 Not Modified` with an empty body and the applicable `ETag`, `Cache-Control`, and `Vary` headers on a match (or `200 OK` with the selected representation on a mismatch). [src:rfc-9111-cache]
5. Verify live `GET` cache headers with `curl -sD - -o /dev/null` (avoiding `-I`, which sends `HEAD` instead of `GET`) before enabling CDN caching on any API path. [src:mdn-caching]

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
  text: 'The initial request returns `200 OK` with `ETag: "v7"`, `Cache-Control`, and a 38-byte ASCII JSON body (`Vary` is omitted because this single-representation handler does not vary by request headers). `matchesIfNoneMatch` handles `*` wildcards and comma-separated tag lists using RFC 9110 weak comparison (`weakOpaque`), returning `304 Not Modified` with a 0-byte body for strong `"v7"`, weak `W/"v7"` inside a list, and `*`. [src:rfc-9111-cache]'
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
  text: Forbids writing the response to any cache storage. [src:rfc-9111-cache]
- cells:
  - '`private, no-cache`'
  - Yes (must revalidate)
  - "No"
  - Authenticated user profile with `ETag`.
  text: '`private` permits storage only by a private cache dedicated to one user (a browser cache is one example) rather than shared CDNs, and `no-cache` requires successful validation with the origin before reuse (such as an `ETag` check returning `304 Not Modified`). [src:rfc-9111-cache]'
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
  text: The origin should keep the bytes at a URL stable while the response is fresh (a content-hashed URL achieves this); browsers normally skip revalidation during the 365-day freshness window, though a forced reload can trigger revalidation. [src:mdn-caching] [src:rfc-9111-cache]
```

## The trap

Two high-severity caching mistakes happen frequently: assuming `Cache-Control: no-cache` prevents storage (it permits storage as long as the cache revalidates; use `no-store` for sensitive data), and omitting `Vary` when responses differ by request headers such as `Accept-Encoding` or `Accept-Language`, which lets a shared cache serve one variant to clients expecting another. When checking `GET` headers with `curl -sD - -o /dev/null`, confirm user-specific authenticated routes send `private, no-cache` or `no-store` (never `public`) and that any header-dependent representation lists every varying request header in `Vary`. [src:rfc-9111-cache] [src:mdn-caching]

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
  why: Under RFC 9111, `s-maxage` governs shared-cache freshness and requires origin validation once stale, whereas `immutable` relies on the bytes at a given URL staying constant throughout its freshness window.
  cite: rfc-9111-cache
- id: backend-development/databases-transactions-and-caching/http-caching-etags-and-cdns/qc-cdn-private-leak
  q: 'A public `GET /v1/docs` endpoint serves gzip and uncompressed (identity) representations based on `Accept-Encoding` and currently assigns the same strong `ETag: "v42"` to both without a `Vary` header. What bug can hit a client that cannot decode gzip, and how should the origin fix `Vary`, its `ETag` values, and conditional `If-None-Match` handling?'
  a: 'Without `Vary: Accept-Encoding`, a shared CDN can send cached gzip bytes to a client that cannot decode them. Emit `Vary: Accept-Encoding` and assign distinct strong `ETag` values to the gzip and identity representations (such as `"v42-gzip"` and `"v42-id"`). On a conditional request, select the representation first, then compare `If-None-Match` with that representation''s `ETag` using weak comparison: send a bodyless `304 Not Modified` with the applicable `ETag`, `Cache-Control`, and `Vary` headers on a match, or `200 OK` with the selected representation on a mismatch.'
  why: 'Two byte-distinct encodings are separate representations that cannot share one strong `ETag`; `Vary: Accept-Encoding` partitions shared cache entries by encoding, and selecting the representation before checking `If-None-Match` ensures the `304` or `200` matches the client''s negotiated variant.'
  cite: mdn-caching
```
