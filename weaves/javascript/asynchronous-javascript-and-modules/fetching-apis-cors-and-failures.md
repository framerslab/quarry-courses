---
id: "268a7593-aafc-5280-bc1b-8cd514420624"
slug: fetching-apis-cors-and-failures
title: Fetching APIs, CORS, and failures
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: javascript/asynchronous-javascript-and-modules/fetching-apis-cors-and-failures
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: mdn-fetch
    publisher: Mozilla
    title: 'MDN Web Docs: Using the Fetch API'
    url: https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch
    accessed: "2026-12-09"
  - id: mdn-cors
    publisher: Mozilla
    title: 'MDN Web Docs: Cross-Origin Resource Sharing (CORS)'
    url: https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS
    accessed: "2026-12-09"
  - id: mdn-window-fetch
    publisher: Mozilla
    title: 'MDN Web Docs: Window: fetch() method'
    url: https://developer.mozilla.org/en-US/docs/Web/API/Window/fetch
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: mdn-abortsignal
    publisher: Mozilla
    title: 'MDN Web Docs: AbortSignal'
    url: https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: whatwg-fetch
    publisher: WHATWG
    title: Fetch Standard
    url: https://fetch.spec.whatwg.org/#fetch-method
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: Fetch method
---

# Fetching APIs, CORS, and failures

## In plain words

The `fetch(url, options)` API sends HTTP requests and resolves to a `Response` object once headers arrive. [src:mdn-fetch] Because `fetch` rejects when the request itself fails (a network error, a malformed URL, or an abort) and not on HTTP `404` or `500` statuses, callers must check `response.ok` themselves. An `AbortController` can cancel a slow request. [src:mdn-window-fetch] [src:mdn-fetch]

Reading a response body is a second asynchronous step (`await response.json()` or `await response.text()`), and a response stream can be consumed only once. When sending JSON, set `method: "POST"`, include the header `"Content-Type": "application/json"`, and pass `body: JSON.stringify(payload)`. [src:mdn-fetch]

When a browser script requests a different scheme, host, or port (a cross-origin request), the browser enforces Cross-Origin Resource Sharing (CORS): the server must return an `Access-Control-Allow-Origin` header permitting the page's origin (and handle `OPTIONS` preflight requests for custom headers or JSON `POST`s), or the browser blocks the script from reading the response. [src:mdn-cors]

## Picture

```quarry-visual
caption: The browser attaches Origin, checks the server's CORS response header, and resolves a Response to the script. [src:mdn-fetch] [src:mdn-cors]
alt: 'Sequence diagram between Script, Browser, and API Server: Script calls fetch(url, { signal }); Browser sends GET with an Origin header to API Server; API Server replies with an Access-Control-Allow-Origin header; Browser resolves a Response with ok true back to Script.'
drawing:
  kind: mermaid
  params:
    source: |-
      sequenceDiagram
        participant App as Script
        participant Br as Browser
        participant Api as API Server
        App->>Br: fetch(url, { signal })
        Br->>Api: GET + Origin
        Api-->>Br: 200 + ACAO
        Br-->>App: Response ok=true
    title: Fetch request and CORS check
  alt: Sequence diagram showing Script calling fetch(url, { signal }), Browser sending GET with Origin to API Server, API Server returning a success status with ACAO header, and Browser delivering Response ok=true to Script.
```

![Sequence diagram showing Script calling fetch(url, { signal }), Browser sending GET with Origin to API Server, API Server returning a success status with ACAO header, and Browser delivering Response ok=true to Script.](./assets/diagrams/fetching-apis-cors-and-failures-picture-1.svg)

## Why it works

Error pages are often HTML, so calling `response.json()` on a `500` response without checking `response.ok` can throw a parse error that hides the real status. The server, not the page, decides who may read its responses across origins, so no `fetch` option can grant that access. [src:mdn-fetch] [src:mdn-cors]

## The rule

Check `res.ok` before you read the body, and pass a `signal` so that a slow request can be canceled. Fix a CORS block in the server's response headers, not with `mode: "no-cors"`. [src:mdn-fetch] [src:mdn-abortsignal] [src:mdn-cors]

## How to do it

1. Create an `AbortController`, pass `{ signal: controller.signal }` to `fetch`, and call `controller.abort()` to cancel the request while it is pending. Or pass `{ signal: AbortSignal.timeout(5000) }` directly for a timeout without a separate controller. [src:mdn-fetch] [src:mdn-abortsignal]
2. Await `const res = await fetch(url, { signal })` and immediately test `if (!res.ok) throw new Error("HTTP " + res.status)` before reading the response body. [src:mdn-fetch]
3. Parse the body once with `res.json()`. Wrap the caller's `await getJson(url)` in a `try`/`catch` block, so network errors, aborts, thrown HTTP status errors, and malformed JSON all flow into `catch`. To catch them inside the helper instead, write `return await res.json()` within its own `try` block. [src:mdn-fetch]
4. If a cross-origin request fails with a CORS error in DevTools, check the server's `Access-Control-Allow-Origin` header and, if the browser sent an `OPTIONS` preflight, the headers of that response.

## Worked example

```quarry-example
- id: javascript/asynchronous-javascript-and-modules/fetching-apis-cors-and-failures/check-ok-and-abort
  title: Check response.ok, parse JSON, and handle an aborted signal
  code: |
    function mockFetch(url, { signal } = {}) {
      return new Promise((resolve, reject) => {
        if (signal?.aborted) {
          reject(new Error("AbortError: request aborted"));
          return;
        }
        if (url.endsWith("/missing")) {
          resolve({ ok: false, status: 404, json: async () => ({ error: "not found" }) });
          return;
        }
        resolve({ ok: true, status: 200, json: async () => ({ item: "tea", price: 4 }) });
      });
    }
    async function getJson(url, signal) {
      const res = await mockFetch(url, { signal });
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      return res.json();
    }
    const data = await getJson("/api/item");
    console.log(data.item, data.price);
    for (const run of [
      () => getJson("/api/missing"),
      () => { const ac = new AbortController(); ac.abort(); return getJson("/api/item", ac.signal); }
    ]) {
      try { await run(); } catch (err) { console.log(err.message); }
    }
  stdin: ""
  output: |
    tea 4
    HTTP 404
    AbortError: request aborted
  text: 'Run this as a module too, because it uses `await` outside a function. The first call succeeds with `ok: true` and prints `tea 4`. The second receives a resolved `404` response where `if (!res.ok)` converts the HTTP failure into a thrown `HTTP 404` error. The third passes an aborted `AbortController` signal, rejecting immediately before any body is read. [src:mdn-fetch]'
```

## Trace

```quarry-trace
caption: Trace the success, error-status, and aborted outcomes of getJson
columns:
- Call
- fetch settles as
- getJson outcome
rows:
- cells:
  - getJson("/api/item")
  - 'fulfilled { ok: true, status: 200 }'
  - 'returned Promise fulfills with { item: "tea", price: 4 }'
  text: 'res.ok is true, so res.json() is called and the returned Promise fulfills with { item: "tea", price: 4 } (awaiting it yields that payload). [src:mdn-fetch]'
- cells:
  - getJson("/api/missing")
  - 'fulfilled { ok: false, status: 404 }'
  - returned Promise rejects with Error("HTTP 404")
  text: fetch does not reject on HTTP 404; the explicit !res.ok guard throws inside getJson, so its returned Promise rejects with Error("HTTP 404") (awaiting it surfaces that error). [src:mdn-fetch]
- cells:
  - getJson("/api/item", abortedSignal)
  - 'rejected with abort error (real fetch: signal reason, default AbortError; mock: Error("AbortError: ..."))'
  - returned Promise rejects with that abort error
  text: 'AbortController aborts the signal: real fetch rejects with the signal''s reason (default AbortError), which the mock simulates by rejecting with an Error whose message starts with "AbortError"; getJson rejects with that error before any response body is read. [src:whatwg-fetch] [src:mdn-abortsignal]'
```

## The trap

Assuming `try { const res = await fetch(url); } catch (e) { ... }` catches `404` or `500` responses is a `fetch` mistake: HTTP error responses resolve the promise with `res.ok === false`. [src:mdn-fetch] Setting `mode: "no-cors"` does not resolve a CORS block either: it returns an opaque response whose status and body script code cannot read. [src:mdn-fetch]

## Quick checks

```quarry-quick
- id: javascript/asynchronous-javascript-and-modules/fetching-apis-cors-and-failures/qc-404-resolves
  q: When a server responds with HTTP status `404 Not Found`, does `fetch(url)` fulfill or reject its returned Promise?
  a: It fulfills with a Response whose ok property is false and status is 404.
  why: fetch rejects on network failures, DNS/TLS errors, or aborted signals; HTTP error statuses fulfill normally.
  cite: mdn-fetch
- id: javascript/asynchronous-javascript-and-modules/fetching-apis-cors-and-failures/qc-cors-where
  q: Where must `Access-Control-Allow-Origin` headers be configured to permit a browser script on `https://app.example` to read JSON from `https://api.example`?
  a: On the API server (https://api.example) in its HTTP response headers.
  why: CORS is enforced by the browser based on headers returned by the target server; client-side scripts cannot grant themselves cross-origin permission.
  cite: mdn-cors
```
