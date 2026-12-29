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
    title: 'MDN Web Docs: async function and await'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function
    accessed: "2026-12-09"
  - id: mdn-promise-all
    publisher: Mozilla
    title: 'MDN Web Docs: Promise.all() and Promise.allSettled()'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all
    accessed: "2026-12-09"
---

# Async, await, and parallel work

## In plain words

An `async` function always returns a `Promise`, and `await` pauses that function's execution until the awaited promise settles without blocking the main thread. Running independent requests sequentially with separate `await` lines sums their latencies, whereas starting independent calls first and passing their promises to `Promise.all` or `Promise.allSettled` overlaps their wait times so total elapsed time matches the slowest task when all tasks settle without an early `Promise.all` rejection. [src:mdn-async] [src:mdn-promise-all]

Inside an `async` function, `try`/`catch` catches rejected awaited promises like synchronous throws. Anything returned from an `async` function is wrapped in a fulfilled Promise, and any uncaught throw becomes a rejected Promise. [src:mdn-async]

Choose the combinator matching the required settling rule: `Promise.all` returns an ordered array of results and rejects immediately if any task rejects; `Promise.allSettled` waits for every task and reports `{ status: "fulfilled", value }` or `{ status: "rejected", reason }`; `Promise.race` settles as soon as the first task finishes. [src:mdn-promise-all]

## Picture

```quarry-visual
caption: Three independent tasks (120, 180, and 100 ms) finish in 400 ms sequentially, finish in 180 ms with Promise.all, and let Promise.race settle at 100 ms (while the remaining tasks continue running). [src:mdn-promise-all]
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

Sequential `await` calls wait for each task to finish before starting the next, summing their durations. Starting independent tasks before passing their promises to `Promise.all` or `Promise.allSettled` runs them concurrently while returning results in input array order. [src:mdn-promise-all]

## The rule

Await sequentially when a data dependency, required side-effect ordering, or another constraint (such as a rate limit) requires sequential execution; otherwise, start independent tasks together and pass their promises to `Promise.all` (fail-fast) or `Promise.allSettled` (collect every outcome). [src:mdn-async] [src:mdn-promise-all]

## How to do it

1. Mark functions that use `await` as `async` and handle expected rejections with `try`/`catch`.
2. Check whether two asynchronous operations have a data dependency, required side-effect order, or constraint such as a rate limit before placing `await` on consecutive lines.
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
  text: '`loadValue("posts", 10)` finishes before `loadValue("user", 15)`, yet `Promise.all` returns `[a, b]` strictly in input order (`user:15` then `posts:10`). `Promise.allSettled` fulfills without rejecting on the rejected second promise and reports `fulfilled,rejected`. [src:mdn-async] [src:mdn-promise-all]'
```

## Trace

```quarry-trace
caption: Trace concurrent execution order versus output array order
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
  text: The first promise fulfills and the second rejects; Promise.allSettled reports both statuses without rejecting. [src:mdn-promise-all]
```

## The trap

Writing `items.forEach(async (item) => { await save(item); })` does NOT wait for the async callbacks to finish and swallows rejections because `forEach` ignores returned Promises. Use `for (const item of items) { await save(item); }` for sequential work or `await Promise.all(items.map(save))` for concurrent work. [src:mdn-async]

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
  why: Promise.all is fail-fast, whereas Promise.allSettled reports every individual fulfilled or rejected outcome.
  cite: mdn-promise-all
```
