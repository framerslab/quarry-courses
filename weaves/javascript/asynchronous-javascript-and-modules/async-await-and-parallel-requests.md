---
id: f41d0ce1-4f83-5357-b50e-1881c666919e
slug: async-await-and-parallel-requests
title: Async, await, and parallel work
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: javascript/asynchronous-javascript-and-modules/async-await-and-parallel-requests
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: mdn-async
    publisher: Mozilla
    title: 'MDN Web Docs: async function'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function
    accessed: "2026-12-23"
    license: CC BY-SA 2.5
  - id: mdn-promise-all
    publisher: Mozilla
    title: 'MDN Web Docs: Promise.all()'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all
    accessed: "2026-12-23"
    license: CC BY-SA 2.5
  - id: mdn-await
    publisher: Mozilla
    title: 'MDN Web Docs: await'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/await
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: mdn-promise-allsettled
    publisher: Mozilla
    title: 'MDN Web Docs: Promise.allSettled()'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/allSettled
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: mdn-promise-race
    publisher: Mozilla
    title: 'MDN Web Docs: Promise.race()'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/race
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: mdn-promises
    publisher: Mozilla
    title: 'MDN Web Docs: Using promises'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises
    accessed: "2026-12-23"
    license: CC BY-SA 2.5
  - id: mdn-array-foreach
    publisher: Mozilla
    title: 'MDN Web Docs: Array.prototype.forEach()'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: eslint-await-in-loop
    publisher: OpenJS Foundation
    title: 'ESLint: no-await-in-loop'
    url: https://eslint.org/docs/latest/rules/no-await-in-loop#when-not-to-use-it
    accessed: "2026-12-24"
    license: MIT
    section: When Not To Use It
---

# Async, await, and parallel work

## In plain words

An `async` function always returns a `Promise`, and `await` pauses that function's execution until the awaited promise settles without blocking the main thread. [src:mdn-async] [src:mdn-await] Calling each independent request only after awaiting the one before it sums their latencies. Starting the calls first and passing their promises to `Promise.all` or `Promise.allSettled` overlaps the waits. When they can all run at once and none rejects, the total time is close to that of the slowest task. [src:mdn-async] [src:mdn-promise-all]

Inside an `async` function, `try`/`catch` catches rejected awaited promises like synchronous throws. [src:mdn-async] [src:mdn-await] A plain value returned from an `async` function is wrapped in a fulfilled Promise, and any uncaught throw becomes a rejected Promise. [src:mdn-async]

Choose the combinator matching the required settling rule: `Promise.all` returns a promise that fulfills with an ordered array of results, or rejects as soon as any task rejects; `Promise.allSettled` waits for every task and reports `{ status: "fulfilled", value }` or `{ status: "rejected", reason }`; `Promise.race` settles as soon as the first task finishes. [src:mdn-promise-all] [src:mdn-promise-allsettled] [src:mdn-promise-race]

## Picture

```quarry-visual
caption: Three independent tasks (120, 180, and 100 ms) finish in 400 ms sequentially, finish in 180 ms with Promise.all, and let Promise.race settle at 100 ms (while the remaining tasks continue running). [src:mdn-async] [src:mdn-promise-race]
alt: Bar chart comparing total wait time bars for sequential awaits, Promise.all, and Promise.race on independent tasks, showing the tallest bar for sequential execution, a shorter bar for Promise.all, and the shortest bar for Promise.race.
drawing:
  kind: vega_lite
  params:
    spec:
      title: Wait time by strategy
      data:
        values:
        - mode: Seq
          ms: 400
        - mode: All
          ms: 180
        - mode: Race
          ms: 100
      mark: bar
      encoding:
        x:
          field: mode
          type: nominal
          sort: null
          title: Strategy
        "y":
          field: ms
          type: quantitative
          title: Total ms
  alt: Bar chart contrasting total wait time bars across sequential execution, Promise.all, and Promise.race for independent tasks.
```

![Bar chart contrasting total wait time bars across sequential execution, Promise.all, and Promise.race for independent tasks.](./assets/diagrams/async-await-and-parallel-requests-picture-1.svg)

## Why it works

Ten independent requests of 100 ms each take about a second one after another, and about 100 ms when they all overlap. The results keep the order of the input array, whichever task finishes first, so you can unpack them by position. [src:mdn-promise-all] [src:mdn-promise-allsettled]

## The rule

Await tasks one after another when a step needs an earlier result, a fixed order, or a limit on how many run at once. Otherwise start them together and await `Promise.all` (rejects at the first failure) or `Promise.allSettled` (collects every outcome). [src:eslint-await-in-loop] [src:mdn-promises] [src:mdn-promise-all]

## How to do it

1. Mark functions that use `await` as `async` and handle expected rejections with `try`/`catch`.
2. Check whether two asynchronous operations have a data dependency, required side-effect order, or a limit on how many may run at once before placing `await` on consecutive lines.
3. Use `const [a, b] = await Promise.all([taskA(), taskB()])` when both results are required and either failure should reject the group.
4. Use `await Promise.allSettled([...])` when every task's individual `status` (`fulfilled` or `rejected`) must be inspected.

## Worked example

```quarry-example
- id: javascript/asynchronous-javascript-and-modules/async-await-and-parallel-requests/all-and-allsettled
  title: Run tasks concurrently with Promise.all and Promise.allSettled
  code: |
    function loadValue(name, ms) {
      return new Promise((resolve) => {
        setTimeout(() => resolve(`${name}:${ms}`), ms);
      });
    }
    async function run() {
      const [a, b] = await Promise.all([
        loadValue("user", 15),
        loadValue("posts", 10)
      ]);
      const settled = await Promise.allSettled([
        Promise.resolve("ok"),
        Promise.reject(new Error("miss"))
      ]);
      console.log(a, b);
      console.log(settled.map((r) => r.status).join(","));
    }
    await run();
  stdin: ""
  output: |
    user:15 posts:10
    fulfilled,rejected
  text: '`posts` has the shorter timer, yet `Promise.all` fulfills with the results strictly in input order (`user:15` then `posts:10`). [src:mdn-promise-all] `Promise.allSettled` fulfills without rejecting on the rejected second promise and reports `fulfilled,rejected`. [src:mdn-promise-allsettled] The last line uses `await` outside a function, so run the code as a module: a `.mjs` file in Node.js, or a `<script type="module">` in a page. [src:mdn-await]'
```

## Trace

```quarry-trace
caption: Trace concurrent execution order versus output array order, with timers that fire exactly on time
columns:
- Time
- Event
- Result order
rows:
- cells:
  - t = 0 ms
  - Start user (15 ms) and posts (10 ms), then pass their promises to Promise.all
  - both pending
  text: Calling both loadValue functions starts both timers concurrently, and Promise.all waits on their promises. [src:mdn-promise-all]
- cells:
  - t = 10 ms
  - posts resolves to "posts:10"
  - '[pending, "posts:10"]'
  text: Stored at index 1 while Promise.all waits for index 0. [src:mdn-promise-all]
- cells:
  - t = 15 ms
  - user resolves to "user:15"
  - '["user:15", "posts:10"]'
  text: Promise.all fulfills with results in original input order. [src:mdn-promise-all]
- cells:
  - Next
  - Promise.allSettled([Promise.resolve("ok"), Promise.reject(new Error("miss"))])
  - fulfilled, rejected
  text: The first promise fulfills and the second rejects; Promise.allSettled reports both statuses without rejecting. [src:mdn-promise-allsettled]
```

## The trap

Writing `items.forEach(async (item) => { await save(item); })` does NOT wait for the async callbacks to finish, and leaves their rejections unhandled, because `forEach` ignores returned Promises. [src:mdn-array-foreach] [src:mdn-promises] Use `for (const item of items) { await save(item); }` for sequential work or `await Promise.all(items.map((item) => save(item)))` for concurrent work. [src:mdn-promises]

## Quick checks

```quarry-quick
- id: javascript/asynchronous-javascript-and-modules/async-await-and-parallel-requests/qc-async-return
  q: What does `async function f() { return 42; }` return when called as `f()`?
  a: A Promise fulfilled with 42.
  why: Every async function wraps its return value in a Promise, so callers read 42 using await f() or f().then(...).
  cite: mdn-async
- id: javascript/asynchronous-javascript-and-modules/async-await-and-parallel-requests/qc-all-vs-allsettled
  q: When one of three promises rejects, how do `Promise.all` and `Promise.allSettled` differ?
  a: Promise.all rejects immediately with that first error; Promise.allSettled fulfills once all three finish and lists each item's status.
  why: One failure already decides the result of Promise.all, so it has no reason to wait. Promise.allSettled must wait, because its result lists every outcome.
  cite: mdn-promise-all
```
