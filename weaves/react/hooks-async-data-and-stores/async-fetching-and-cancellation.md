---
id: e0be315e-178a-5a4f-921e-cafc7fc410fe
slug: async-fetching-and-cancellation
title: Async fetching and cancellation
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: react/hooks-async-data-and-stores/async-fetching-and-cancellation
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: react-fetching-effect
    publisher: Meta / React Core Team
    title: 'React Docs: Fetching Data in Effects and Race Conditions'
    url: https://react.dev/learn/you-might-not-need-an-effect#fetching-data
    accessed: "2026-12-09"
  - id: mdn-abort-controller
    publisher: Mozilla
    title: 'MDN Web Docs: AbortController'
    url: https://developer.mozilla.org/en-US/docs/Web/API/AbortController
    accessed: "2026-12-09"
  - id: mdn-fetch
    publisher: Mozilla
    title: 'MDN Web Docs: Using the Fetch API'
    url: https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch
    accessed: "2026-12-09"
---

# Async fetching and cancellation

## In plain words

Fetching remote data inside `useEffect` requires two habits that naive snippets miss: passing a synchronous effect function (never `useEffect(async () => ...)`, because an `async` function returns a `Promise` instead of a cleanup function) and handling out-of-order responses. When a user types `"re"` and quickly types `"react"`, two HTTP requests fly in parallel; if the earlier `"re"` request returns slower than `"react"`, an unguarded `setResults(data)` overwrites the fresher results with stale data. [src:react-fetching-effect]

Handle superseded responses with two complementary tools set up at the start of the effect body: create `const controller = new AbortController()` and `let ignore = false`, and pass the controller's signal to `fetch(url, { signal: controller.signal })`. In the returned cleanup callback `return () => { ignore = true; controller.abort(); }`, React flips the closure's `ignore` flag and aborts the superseded request before the next effect runs. Ignore `AbortError` inside `catch` so intentional cancellations do not trigger an error banner. [src:react-fetching-effect] [src:mdn-abort-controller]

Model every fetch with explicit status states (`loading`, `error`, and `data`, or a single discriminated status object `{ status: "loading" | "error" | "ready", data, error }`) and verify `response.ok` before calling `response.json()`, because `fetch()` only rejects on network failures or aborts, not on HTTP 404 or 500 status codes. Wrapping this fetch, abort, and status pattern into a reusable `useQueryResource(url)` custom hook groups the async logic into one hook and sets up the motivation for dedicated server-cache libraries. [src:mdn-fetch] [src:react-fetching-effect]

## Picture

```quarry-visual
caption: AbortController and ignore flags stop slow earlier responses from overwriting fresher results. [src:react-fetching-effect] [src:mdn-abort-controller]
alt: Top-down flowchart showing Query A starting Fetch A, then user switching to Query B which runs Cleanup to abort Fetch A and set ignore true; when late A resolves it is discarded, while Fetch B commits cleanly. [src:react-fetching-effect] [src:mdn-abort-controller]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        A[Query A: Fetch A] -->|User types B| CL[Cleanup: abort A]
        CL --> B[Query B: Fetch B]
        CL -->|ignore = true| D((Discard late A))
        B -->|Resolves| C[Commit B to UI]
    title: Canceling stale async fetches
  alt: Flowchart showing Query A starting Fetch A, user typing B triggering Cleanup to abort A and set ignore true, discarding late A while Fetch B resolves and commits to UI. [src:react-fetching-effect] [src:mdn-abort-controller]
```

![Flowchart showing Query A starting Fetch A, user typing B triggering Cleanup to abort A and set ignore true, discarding late A while Fetch B resolves and commits to UI.](./assets/diagrams/async-fetching-and-cancellation-picture-1.svg)

## Why it works

Each guard handles a different timing window during an effect's lifecycle: calling `controller.abort()` in cleanup cancels an in-flight `fetch()` request and rejects its promise with `AbortError`, whereas setting `ignore = true` stops a response that already resolved before cleanup from committing stale state through `setState`, and checking `err.name !== "AbortError"` keeps intentional cancellations separate from network failures or thrown non-OK HTTP errors. [src:react-fetching-effect] [src:mdn-abort-controller] [src:mdn-fetch]

## The rule

Never mark the `useEffect` callback itself `async`; define an inner `async` function, pass an `AbortController` signal to `fetch`, check `res.ok`, and set `ignore = true` plus `controller.abort()` in cleanup. [src:react-fetching-effect] [src:mdn-fetch]

## How to do it

1. Declare `const controller = new AbortController(); let ignore = false;` at the top of the `useEffect` body. [src:react-fetching-effect] [src:mdn-abort-controller]
2. Define an inner `async function load()` inside the effect that passes `{ signal: controller.signal }` to `fetch(url, { signal: controller.signal })`, checks `if (!res.ok) throw new Error(...)` before parsing JSON, guards every `setData` and `setError` call with `if (!ignore)`, and skips setting error state when `err.name === "AbortError"`. [src:react-fetching-effect] [src:mdn-fetch] [src:mdn-abort-controller]
3. Call `load()` once from the outer `useEffect` body right after defining it, and return `() => { ignore = true; controller.abort(); }` so dependency changes and unmounts cancel the in-flight request. [src:react-fetching-effect] [src:mdn-abort-controller]

## Worked example

```quarry-example
- id: react/hooks-async-data-and-stores/async-fetching-and-cancellation/stale-race-guard
  title: Simulate two out-of-order responses with an ignore guard
  code: |
    let uiResult = "";

    function startSearch(query, delayOrder) {
      let ignore = false;
      const deliver = (payload) => {
        if (!ignore) uiResult = payload;
      };
      return {
        resolve: () => deliver(`results:${query}`),
        cleanup: () => { ignore = true; },
        delayOrder,
      };
    }

    const reqA = startSearch("re", 2);
    reqA.cleanup(); // query changed to "react" before reqA finished
    const reqB = startSearch("react", 1);
    reqB.resolve(); // newer fast request finishes first
    reqA.resolve(); // older slow request finishes last -> ignored
    console.log(uiResult);
  stdin: ""
  output: |
    results:react
  text: Even though `reqA` resolves after `reqB`, its cleanup flipped its closed-over `ignore` flag to `true`, so `uiResult` keeps `results:react` instead of reverting to `results:re`. [src:react-fetching-effect]
```

## Trace

```quarry-trace
caption: Trace fetch cleanup and late continuations after a query change [src:react-fetching-effect] [src:mdn-abort-controller]
columns:
- Time step
- Event
- reqA.ignore
- Displayed UI
rows:
- cells:
  - t = 0
  - Effect mounts for "re", sends Fetch A
  - "false"
  - Loading...
  text: Request A is in flight with controllerA and ignoreA = false. [src:react-fetching-effect]
- cells:
  - t = 1
  - Query changes to "react"; cleanup A runs
  - "true"
  - Loading...
  text: Cleanup sets ignoreA = true and calls controllerA.abort(), then setup for the new query starts Fetch B; if Fetch A is still pending, it rejects with AbortError and its asynchronous catch handler runs later and skips setError. [src:react-fetching-effect] [src:mdn-abort-controller]
- cells:
  - t = 2
  - Fetch B resolves with 5 React items
  - "true"
  - "5 React items"
  text: ignoreB is false, so React commits Fetch B's fresh items. [src:react-fetching-effect]
- cells:
  - t = 3
  - Any late continuation from A is discarded
  - "true"
  - "5 React items"
  text: Because ignoreA is true, any late continuation from Fetch A skips calling setResults or setError, keeping Fetch B's 5 React items on screen. [src:react-fetching-effect] [src:mdn-abort-controller]
```

## The trap

Writing `useEffect(async () => { ... }, [id])` returns a Promise instead of a cleanup function, which React flags as an error and leaves cleanup uninvoked. Also remember that a `fetch()` response with HTTP 404 or 500 still resolves without throwing, so skipping `if (!res.ok) throw new Error(...)` tries to render an error body as valid data. [src:react-fetching-effect] [src:mdn-fetch]

## Quick checks

```quarry-quick
- id: react/hooks-async-data-and-stores/async-fetching-and-cancellation/qc-async-effect-fn
  q: A `<ProfileModal />` fetches user details inside `useEffect` using `const controller = new AbortController()`, `let ignore = false`, guarded `if (!ignore)` state setters, and `return () => { ignore = true; controller.abort(); }`. If the user closes (unmounts) the modal before the request completes, what happens?
  a: React runs the effect's cleanup callback on unmount, setting `ignore = true` and calling `controller.abort()` to cancel the in-flight fetch; any late continuation sees `ignore === true` and skips `setData` and `setError`.
  why: React invokes an effect's cleanup callback on unmount as well as on dependency changes, so the abort signal cancels pending network work and the `ignore` flag guards state setters.
  cite: react-fetching-effect
- id: react/hooks-async-data-and-stores/async-fetching-and-cancellation/qc-abort-error-banner
  q: After adding `controller.abort()` in cleanup, users briefly see a red error message every time they type quickly in a search box. What check is missing in `catch (err)`?
  a: Skip calling setError when err.name === "AbortError" (or when ignore is true).
  why: Aborting a fetch rejects the promise with a DOMException named AbortError; that is an expected cancellation, not a real failure to show the user.
  cite: mdn-abort-controller
- id: react/hooks-async-data-and-stores/async-fetching-and-cancellation/qc-fetch-404
  q: A dashboard fetches `/api/reports?tab=${tab}` inside `useEffect(..., [tab])` without an `AbortController` or `ignore` flag and calls `setReport(data)` directly when each promise resolves. At `t = 0 ms` the user clicks `"orders"` (request resolves at `t = 900 ms`) and at `t = 50 ms` clicks `"invoices"` (request resolves at `t = 200 ms`). What report is displayed at `t = 200 ms` and at `t = 900 ms`?
  a: At `t = 200 ms` the screen shows the `"invoices"` report; at `t = 900 ms` the slower `"orders"` promise resolves and calls `setReport`, overwriting the screen with `"orders"` data while `"invoices"` stays selected.
  why: Without cleanup setting `ignore = true` and aborting the superseded request, the slower earlier promise resolves last and calls `setReport` with stale data (an async race condition).
  cite: react-fetching-effect
```
