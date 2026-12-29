---
id: "5f0bc4a2-4db7-5d5d-8c21-e3634cdaddbe"
slug: overview
title: Asynchronous JavaScript and modules
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: javascript/asynchronous-javascript-and-modules
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - the-event-loop-and-promises
  - async-await-and-parallel-requests
  - fetching-apis-cors-and-failures
  - es-modules-and-testing-basics
  - static-types-with-typescript-intro
---

# Asynchronous JavaScript and modules

## The story

Trace the event loop, microtask queue, and Promise states, coordinate concurrent work with async/await and Promise.all, fetch APIs with CORS and AbortController, organize ES modules with unit tests, and add static types with TypeScript.

## Vocabulary

```quarry-vocab
- id: javascript/asynchronous-javascript-and-modules/vocab/event-loop
  term: Event loop
  plain: The runtime coordinator that runs synchronous call-stack code to completion, drains the microtask queue, and then picks the next macrotask.
- id: javascript/asynchronous-javascript-and-modules/vocab/microtask
  term: Microtask
  plain: A high-priority asynchronous callback (such as a Promise .then handler or queueMicrotask) that runs immediately after the current call stack clears and before any timer macrotask.
- id: javascript/asynchronous-javascript-and-modules/vocab/promise
  term: Promise
  plain: An object representing the eventual fulfillment value or rejection reason of an asynchronous operation.
- id: javascript/asynchronous-javascript-and-modules/vocab/cors
  term: CORS
  plain: Cross-Origin Resource Sharing, a browser security mechanism that lets a server declare which external origins may read its HTTP responses.
- id: javascript/asynchronous-javascript-and-modules/vocab/type-erasure
  term: Type erasure
  plain: Removing TypeScript type annotations after compile-time checking so only standard JavaScript remains at runtime.
```
