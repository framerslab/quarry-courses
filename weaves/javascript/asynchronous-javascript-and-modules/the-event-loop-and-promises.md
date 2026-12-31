---
id: "5a226a3a-6d42-5191-9f97-ccd658a08f6b"
slug: the-event-loop-and-promises
title: The event loop and Promises
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: javascript/asynchronous-javascript-and-modules/the-event-loop-and-promises
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: mdn-event-loop
    publisher: Mozilla
    title: 'MDN Web Docs: JavaScript execution model'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Execution_model
    accessed: "2026-12-23"
    license: CC BY-SA 2.5
  - id: mdn-promises
    publisher: Mozilla
    title: 'MDN Web Docs: Using promises'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises
    accessed: "2026-12-09"
  - id: mdn-promise
    publisher: Mozilla
    title: 'MDN Web Docs: Promise'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: mdn-promise-constructor
    publisher: Mozilla
    title: 'MDN Web Docs: Promise() constructor'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/Promise
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: mdn-microtasks
    publisher: Mozilla
    title: 'MDN Web Docs: Using microtasks in JavaScript with queueMicrotask()'
    url: https://developer.mozilla.org/en-US/docs/Web/API/HTML_DOM_API/Microtask_guide
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: mdn-microtasks-in-depth
    publisher: Mozilla
    title: 'MDN Web Docs: In depth: Microtasks and the JavaScript runtime environment'
    url: https://developer.mozilla.org/en-US/docs/Web/API/HTML_DOM_API/Microtask_guide/In_depth
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
  - id: ecma-promise-resolving
    publisher: Ecma International TC39
    title: 'ECMAScript 2027 Language Specification: Control Abstraction Objects'
    url: https://tc39.es/ecma262/multipage/control-abstraction-objects.html#sec-createresolvingfunctions
    accessed: "2026-12-24"
    license: Ecma International alternative copyright license
    section: CreateResolvingFunctions; NewPromiseResolveThenableJob
---

# The event loop and Promises

## In plain words

JavaScript executes code on one main call stack, and an event loop decides which waiting callback runs next. [src:mdn-event-loop] [src:mdn-microtasks-in-depth] A `Promise` represents the result of asynchronous work. It leaves `pending` at most once, for either `fulfilled` or `rejected`. The callbacks that match the outcome are then queued as microtasks: `.then` for a value, `.catch` for a rejection, and `.finally` for both. [src:mdn-promise] [src:mdn-promises]

Because JavaScript is single-threaded on the main thread, synchronous code runs to completion before any queued callback starts. [src:mdn-event-loop] [src:mdn-microtasks-in-depth] When the call stack empties, the event loop empties the entire microtask queue (Promise reactions and `queueMicrotask`) before it runs any macrotask, such as a timer or UI event callback. [src:mdn-microtasks-in-depth] [src:mdn-microtasks]

Once a `Promise` settles (becomes `fulfilled` with a value or `rejected` with a reason, usually an `Error`), its state and result are permanent. [src:mdn-promise] [src:mdn-promise-constructor] Calling `.then(onOk)` or `.catch(onErr)` returns a new `Promise`, so handlers can be chained in sequence. [src:mdn-promise]

## Picture

```quarry-visual
caption: A Promise starts pending and settles at most once, into either fulfilled or rejected; calling resolve(val) with a non-thenable value fulfills it immediately, whereas resolving with a Promise or other thenable keeps it pending to adopt its eventual outcome, and the promise also rejects if retrieving or calling the thenable's then method throws before calling either resolution callback (or if resolved with itself). [src:mdn-promise] [src:mdn-promise-constructor] [src:ecma-promise-resolving]
alt: State diagram of a Promise lifecycle showing a start node entering Pending, with one transition labeled resolve(non-thenable val) to Fulfilled and another labeled reject(err) to Rejected, each leading to a terminal state.
drawing:
  kind: mermaid
  params:
    source: |-
      stateDiagram-v2
        [*] --> Pending
        Pending --> Fulfilled : resolve(non-thenable val)
        Pending --> Rejected : reject(err)
        Fulfilled --> [*]
        Rejected --> [*]
    title: Promise lifecycle states
  alt: State machine showing Pending transitioning via resolve(non-thenable val) to Fulfilled or via reject(err) to Rejected, with both settled states leading to termination.
```

![State machine showing Pending transitioning via resolve(non-thenable val) to Fulfilled or via reject(err) to Rejected, with both settled states leading to termination.](./assets/diagrams/the-event-loop-and-promises-picture-1.svg)

## Why it works

The two queues explain why a `setTimeout(..., 0)` callback logs after a Promise handler that was queued later. A microtask that keeps queuing more microtasks can also hold back every timer. [src:mdn-microtasks-in-depth] [src:mdn-microtasks]

## The rule

After synchronous code finishes, the event loop drains every microtask before it runs the next macrotask, such as a `setTimeout` callback. [src:mdn-microtasks-in-depth] [src:mdn-promises] Return nested promises inside `.then` chains, and attach a `.catch` handler to handle rejections. [src:mdn-promises] [src:mdn-promise]

## How to do it

1. Trace all top-level synchronous lines first before predicting any callback output.
2. Record each triggered `.then` or `.catch` reaction in the microtask queue once its parent promise is settled and the handler is attached (immediately on attachment if the promise is already settled, as with `Promise.resolve("ok").then(...)`), and record a `setTimeout` callback in the macrotask queue once its timer expires. [src:mdn-promise] [src:mdn-promises] [src:mdn-microtasks]
3. Drain every microtask in order as soon as the synchronous call stack empties. [src:mdn-microtasks-in-depth]
4. Only after the microtask queue is empty, dequeue and run the next macrotask. [src:mdn-event-loop]

## Worked example

```quarry-example
- id: javascript/asynchronous-javascript-and-modules/the-event-loop-and-promises/microtask-vs-macrotask
  title: Compare synchronous code, Promise microtasks, and setTimeout macrotasks
  code: |
    const order = [];
    order.push("1:sync-start");
    setTimeout(() => {
      order.push("4:macrotask");
      console.log(order.join(" -> "));
    }, 0);
    Promise.resolve("ok")
      .then(() => {
        order.push("3:microtask");
      })
      .catch((err) => {
        console.error(err);
      });
    order.push("2:sync-end");
  stdin: ""
  output: "1:sync-start -> 2:sync-end -> 3:microtask -> 4:macrotask\n"
  text: Even though `setTimeout(..., 0)` appears before `Promise.resolve().then(...)`, both synchronous lines finish first (`1` and `2`), then the Promise microtask runs (`3`) with `.catch` attached for rejection handling, and the timer macrotask runs last (`4`) and logs the full sequence. [src:mdn-event-loop] [src:mdn-promises]
```

## Trace

```quarry-trace
caption: Trace the call stack, microtask queue, and macrotask queue
columns:
- Turn
- Runs now
- Microtask queue
- Macrotask queue
rows:
- cells:
  - Sync 1
  - push 1:sync-start; setTimeout(..., 0)
  - empty
  - timer scheduled (queued when expired)
  text: Schedules a 0 ms timer; its callback enters the macrotask queue once the timer expires. [src:mdn-microtasks]
- cells:
  - Sync 2
  - Promise.resolve().then(...).catch(...); push 2:sync-end
  - '[then cb]'
  - timer scheduled / [timer cb] once expired
  text: Queues the resolved Promise reaction as a microtask and finishes sync code. [src:mdn-promises]
- cells:
  - Microtask
  - then cb pushes 3:microtask (then .catch passes fulfillment through)
  - empty
  - timer scheduled / [timer cb] once expired
  text: Microtasks drain completely (including the Promise reaction job that propagates fulfillment through .catch without calling its rejection handler) before any macrotask begins. [src:mdn-microtasks-in-depth] [src:mdn-promise]
- cells:
  - Macrotask
  - timer cb pushes 4:macrotask and logs
  - empty
  - empty
  text: Timer callback runs last and prints the four-step order.
```

## The trap

Forgetting to `return` a nested Promise inside `.then(() => { fetchNext(); })` breaks the chain: the next `.then` receives `undefined` and does not wait for `fetchNext()`. [src:mdn-promises] Also remember that calling `resolve(1)` followed by `reject(new Error())` ignores the second call because a Promise settles only once. [src:mdn-promise-constructor]

## Quick checks

```quarry-quick
- id: javascript/asynchronous-javascript-and-modules/the-event-loop-and-promises/qc-order-prediction
  q: |-
    In what order do `A`, `B`, and `C` log?

    ~~~javascript
    setTimeout(() => console.log("A"), 0);
    Promise.resolve().then(() => console.log("B"));
    console.log("C");
    ~~~
  a: C, then B, then A
  why: Synchronous console.log("C") runs first, the Promise microtask "B" drains next, and the setTimeout macrotask "A" runs last.
  cite: mdn-event-loop
- id: javascript/asynchronous-javascript-and-modules/the-event-loop-and-promises/qc-settle-once
  q: If a Promise executor runs `resolve("first"); resolve("second");`, what value does `.then` receive?
  a: '"first"'
  why: A Promise transitions out of pending at most once; subsequent resolve or reject calls have no effect.
  cite: mdn-promise-constructor
```
