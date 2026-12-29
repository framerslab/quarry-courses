---
id: ff126360-f7d6-5d51-80d6-f33d92f0f48a
slug: forms-timers-urls-and-browser-storage
title: Forms, timers, URLs, and storage
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: javascript/dom-and-browser-events/forms-timers-urls-and-browser-storage
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: mdn-url
    publisher: Mozilla
    title: 'MDN Web Docs: URL and URLSearchParams'
    url: https://developer.mozilla.org/en-US/docs/Web/API/URL
    accessed: "2026-12-09"
  - id: mdn-webstorage
    publisher: Mozilla
    title: 'MDN Web Docs: Web Storage API'
    url: https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API
    accessed: "2026-12-09"
  - id: mdn-timers
    publisher: Mozilla
    title: 'MDN Web Docs: Window setTimeout() and setInterval()'
    url: https://developer.mozilla.org/en-US/docs/Web/API/Window/setTimeout
    accessed: "2026-12-09"
---

# Forms, timers, URLs, and storage

## In plain words

Web applications coordinate user input and client state through four built-in browser APIs: HTML form `submit` handling with `FormData` and `event.preventDefault()`, asynchronous timers (`setTimeout` and `setInterval`), structured `URL` and `URLSearchParams` parsing, and key-value `localStorage` or `sessionStorage` strings stored per origin across page reloads. [src:mdn-url] [src:mdn-webstorage] [src:mdn-timers]

Listen for the form's `submit` event (not a button `click`) so both clicking the submit button and pressing Enter in a field trigger the handler. Calling `event.preventDefault()` cancels the default full-page reload, and `new FormData(form)` collects every named input. [src:mdn-url]

Use `new URL(href)` and `url.searchParams` instead of hand-slicing query strings: `URLSearchParams.prototype.toString()` applies `application/x-www-form-urlencoded` encoding, turning spaces into `+` and reserved characters such as `&` into `%26`. Store small non-sensitive preferences in `localStorage` by serializing with `JSON.stringify` and parsing with `JSON.parse`, and pair `setTimeout` or `setInterval` with `clearTimeout` or `clearInterval` when canceling pending work. [src:mdn-url] [src:mdn-webstorage] [src:mdn-timers]

## Picture

```quarry-visual
caption: Form submission calls preventDefault, reads and validates FormData, and updates URLSearchParams or writes JSON to localStorage. [src:mdn-url] [src:mdn-webstorage]
alt: Flowchart from Form submit to preventDefault, then Read FormData and Validate fields, branching to URLSearchParams and through JSON.stringify into localStorage.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        S[Form submit] --> P[preventDefault]
        P --> F[Read FormData]
        F --> V[Validate fields]
        V --> U[URLSearchParams]
        V --> J[JSON.stringify]
        J --> L[(localStorage)]
    title: Form, URL, and storage flow
  alt: Left-to-right flowchart showing Form submit passing through preventDefault, Read FormData, and Validate fields, then branching to URLSearchParams and through JSON.stringify into localStorage.
```

![Left-to-right flowchart showing Form submit passing through preventDefault, Read FormData, and Validate fields, then branching to URLSearchParams and through JSON.stringify into localStorage.](./assets/diagrams/forms-timers-urls-and-browser-storage-picture-1.svg)

## Why it works

Concatenating query strings with `+` leaves spaces and `&` unencoded, uncanceled intervals keep running callbacks after a view closes, and passing a plain object directly to `localStorage.setItem` stores `"[object Object]"`. `URLSearchParams` encodes parameters, `clearInterval` stops scheduled callbacks, and `JSON.stringify` serializes objects to JSON text. [src:mdn-url] [src:mdn-webstorage] [src:mdn-timers]

## The rule

Handle form submissions on the `submit` event and call `preventDefault()` in the submit handler when JavaScript needs to cancel the browser's default form submission, parse and build query parameters with `URL` / `URLSearchParams`, serialize structured `localStorage` data as JSON (never secrets), and clear timers before replacing them or tearing down a view. [src:mdn-url] [src:mdn-webstorage] [src:mdn-timers]

## How to do it

1. Attach a `submit` listener on the form, call `event.preventDefault()` when handling submission in JavaScript to cancel the browser's default form submission, and read fields via `new FormData(event.currentTarget)`.
2. Construct and update URLs with `new URL(...)` and `url.searchParams.set(key, value)` so `URLSearchParams` encodes spaces as `+` and reserved characters such as `&` as `%26`. [src:mdn-url]
3. Persist plain preferences via `localStorage.setItem(key, JSON.stringify(obj))` and wrap `JSON.parse(localStorage.getItem(key) ?? "null")` in `try`/`catch`.
4. Save the handle returned by `setTimeout` or `setInterval` and call `clearTimeout(id)` / `clearInterval(id)` before scheduling a replacement or tearing down a view.

## Worked example

```quarry-example
- id: javascript/dom-and-browser-events/forms-timers-urls-and-browser-storage/url-storage-timer
  title: Update URL query parameters, serialize storage JSON, and cancel a timer
  code: |
    const url = new URL("https://example.org/search?q=js&page=2");
    url.searchParams.set("page", "3");
    url.searchParams.append("sort", "new");
    console.log(url.pathname, url.searchParams.get("q"), url.search);

    const store = new Map();
    store.set("prefs", JSON.stringify({ theme: "dark", fontSize: 18 }));
    const prefs = JSON.parse(store.get("prefs"));
    console.log(prefs.theme, prefs.fontSize);

    const id = setTimeout(() => console.log("canceled"), 50);
    clearTimeout(id);
    console.log("timer cleared");
  stdin: ""
  output: |
    /search js ?q=js&page=3&sort=new
    dark 18
    timer cleared
  text: '`URL` parses `/search` and updates the query string to `?q=js&page=3&sort=new`. Serializing the preferences object to JSON preserves both the string `"dark"` and number `18` across string-only storage, and `clearTimeout(id)` cancels the scheduled callback before it fires. [src:mdn-url] [src:mdn-webstorage] [src:mdn-timers]'
```

## Trace

```quarry-trace
caption: Trace URL mutation, JSON round-trip storage, and timer cancellation
columns:
- Step
- State / Value
- Effect
rows:
- cells:
  - url.searchParams.set("page", "3")
  - ?q=js&page=3
  - Replaces existing page parameter in place.
  text: Updates page from 2 to 3 through the URLSearchParams API. [src:mdn-url]
- cells:
  - url.searchParams.append("sort", "new")
  - ?q=js&page=3&sort=new
  - Appends a new encoded query parameter.
  text: Leaves existing parameters intact. [src:mdn-url]
- cells:
  - JSON.stringify / JSON.parse
  - '{ theme: "dark", fontSize: 18 }'
  - Restores number 18 instead of a plain string.
  text: Mirrors how localStorage stores string values per key and restores the number 18. [src:mdn-webstorage]
- cells:
  - clearTimeout(id)
  - timer canceled
  - Callback does not run.
  text: Clears the scheduled timer handle before its 50 ms delay elapses. [src:mdn-timers]
```

## The trap

Web Storage (`localStorage` and `sessionStorage`) stores strings only: `localStorage.setItem("ok", false)` reads back as the truthy string `"false"`, and `localStorage` is readable by any script on the origin, so never store session tokens or passwords there. Also remember `setTimeout(fn, 100)` specifies a minimum delay of 100 ms, not an exact execution time. [src:mdn-webstorage] [src:mdn-timers]

## Quick checks

```quarry-quick
- id: javascript/dom-and-browser-events/forms-timers-urls-and-browser-storage/qc-storage-strings
  q: After `localStorage.setItem("muted", false)`, what is `Boolean(localStorage.getItem("muted"))`?
  a: true, because localStorage stores the non-empty string "false".
  why: Web Storage converts every value to a string; use JSON.stringify / JSON.parse to preserve booleans, numbers, and objects.
  cite: mdn-webstorage
- id: javascript/dom-and-browser-events/forms-timers-urls-and-browser-storage/qc-url-encoding
  q: What does `const p = new URLSearchParams(); p.set("q", "a & b"); p.toString()` return?
  a: q=a+%26+b
  why: URLSearchParams uses application/x-www-form-urlencoded serialization, encoding spaces as + and reserved characters such as & as %26.
  cite: mdn-url
```
