---
id: "1f807f8c-8e93-5ec6-b929-3f312faa69a3"
slug: batching-and-immutable-updates
title: Batching and immutable updates
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: react/state-events-and-forms/batching-and-immutable-updates
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: react-queueing
    publisher: Meta / React Core Team
    title: 'React Docs: Queueing a Series of State Updates'
    url: https://react.dev/learn/queueing-a-series-of-state-updates
    accessed: "2026-12-09"
  - id: react-updating-objects
    publisher: Meta / React Core Team
    title: 'React Docs: Updating Objects in State'
    url: https://react.dev/learn/updating-objects-in-state
    accessed: "2026-12-09"
  - id: react-updating-arrays
    publisher: Meta / React Core Team
    title: 'React Docs: Updating Arrays in State'
    url: https://react.dev/learn/updating-arrays-in-state
    accessed: "2026-12-09"
  - id: react-18-upgrade
    publisher: React (a Series of LF Projects, LLC)
    title: 'React: How to Upgrade to React 18'
    url: https://react.dev/blog/2022/03/08/react-18-upgrade-guide#automatic-batching
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: Automatic Batching
  - id: react-usestate
    publisher: React (a Series of LF Projects, LLC)
    title: 'React Reference: useState'
    url: https://react.dev/reference/react/useState
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: mdn-tosorted
    publisher: Mozilla
    title: 'MDN Web Docs: Array.prototype.toSorted()'
    url: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/toSorted
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
---

# Batching and immutable updates

## In plain words

Since React 18 (with `createRoot`), React automatically batches multiple `setState` calls made inside the same event handler, timeout, or Promise callback, processing all queued updates together in a single re-render instead of running a separate render after each call. [src:react-18-upgrade] Because state is a snapshot within a handler, when `count` starts at `0`, calling `setCount(count + 1)` three times in a row queues `0 + 1` three times and lands on `1`, not `3`. When a next state depends on the previous queued state, pass a pure updater function (`setCount((n) => n + 1)`). React processes queued items in order during the next render: an updater function receives the latest queued value, whereas a direct replacement value overrides whatever preceded it in the queue. [src:react-queueing]

React compares the next state value against the previous one with `Object.is`. If you mutate an object or array in place (`user.name = "Ada"; setUser(user)` or `items.push(x); setItems(items)`), both references point to the exact same object, so `Object.is(prev, next)` returns `true` and React skips the re-render. [src:react-usestate]

Always replace state with a newly created copy: use object spread (`{ ...user, name: "Ada" }`) for shallow edits, copy every ancestor level along the path for nested objects, and choose non-mutating array operations (`[...items, added]` to append, `.filter()` to remove, `.map()` to replace one element, and `[...items].sort()` or `.toSorted()` instead of in-place `.sort()`). [src:react-updating-objects] [src:react-updating-arrays] [src:mdn-tosorted]

## Picture

```quarry-visual
caption: Spreading into a new object gives Object.is a fresh reference so React schedules a re-render. [src:react-usestate]
alt: 'Horizontal flowchart with two paths from Prev Object into setState and an Object.is identity check: the Spread copy path creates a New Ref so Object.is returns No and triggers Schedule Render, while the Mutate in place path passes the Same Ref so Object.is returns Yes and triggers Skip Render. [src:react-usestate]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        P[Prev Object] -->|Spread copy| N[New Ref]
        P -->|Mutate in place| M[Same Ref]
        N -->|setState| C{Object.is same?}
        M -->|setState| C
        C -->|No| R[Schedule Render]
        C -->|Yes| S((Skip Render))
    title: Immutable state update check
  alt: 'Flowchart from Prev Object along two branches into setState and Object.is same?: Spread copy produces New Ref (Object.is No -> Schedule Render), while Mutate in place keeps Same Ref (Object.is Yes -> Skip Render). [src:react-usestate]'
```

![Flowchart from Prev Object along two branches into setState and Object.is same?: Spread copy produces New Ref (Object.is No -> Schedule Render), while Mutate in place keeps Same Ref (Object.is Yes -> Skip Render).](./assets/diagrams/batching-and-immutable-updates-picture-1.svg)

## Why it works

Replacing state with a fresh copy produces a new reference for a very fast `Object.is` comparison and leaves earlier object references untouched, whereas editing an object in place keeps the same reference and mutates every shared reference and previous snapshot pointing to it. [src:react-updating-objects] [src:react-usestate]

## The rule

Use functional updaters (`setState((prev) => ...)`) when an update must build on changes already queued. Never mutate objects or arrays in React state; pass a new object or array when the contents change. [src:react-usestate]

## How to do it

1. Queue consecutive increments or toggles with updater callbacks (`setCount((n) => n + 1)`), keeping every updater pure with no side effects. [src:react-queueing]
2. Update object fields with spread (`setDraft((d) => ({ ...d, title }))`), spreading nested sub-objects along the edited path too. [src:react-updating-objects]
3. Add to an array with `[...list, nextItem]`, remove with `list.filter((x) => x.id !== id)`, and edit one item with `list.map((x) => (x.id === id ? { ...x, done: !x.done } : x))`. [src:react-updating-arrays]
4. Clone before sorting or reversing (`[...list].sort(compare)`) because `.sort()` and `.reverse()` mutate the receiver array in place. [src:react-updating-arrays]

## Worked example

```quarry-example
- id: react/state-events-and-forms/batching-and-immutable-updates/queue-and-immutable-list
  title: Process a batched updater queue and mark one item done immutably
  code: |
    function applyQueue(initial, queue) {
      return queue.reduce(
        (state, action) => (typeof action === "function" ? action(state) : action),
        initial
      );
    }

    const count = applyQueue(0, [(n) => n + 1, (n) => n + 1, (n) => n + 1]);

    const todos = [
      { id: 1, text: "Write JSX", done: false },
      { id: 2, text: "Trace state", done: false },
    ];
    const updated = todos.map((t) => (t.id === 2 ? { ...t, done: true } : t));

    console.log(count, Object.is(todos, updated), todos[1].done, updated[1].done);
  stdin: ""
  output: "3 false false true\n"
  text: Each updater function receives the previous queued result so three increments produce `3`. Mapping `todos` creates a new array and a fresh object only for item `2`, so `Object.is(todos, updated)` is `false` while the original `todos[1].done` remains `false`. [src:react-queueing] [src:react-updating-arrays]
```

## Trace

```quarry-trace
caption: Compare direct value calls vs functional updaters in one batched event [src:react-queueing]
columns:
- Queued calls (initial n = 0)
- Queue step 1
- Queue step 2
- Final render state
rows:
- cells:
  - setN(n+1); setN(n+1);
  - Replace with 1
  - Replace with 1
  - "1"
  text: Both calls read snapshot n = 0, so both queue the literal value 1. [src:react-queueing]
- cells:
  - setN(x => x+1); setN(x => x+1);
  - "0 -> 1"
  - "1 -> 2"
  - "2"
  text: Each updater callback receives the latest queued value from the prior step. [src:react-queueing]
- cells:
  - setN(n+5); setN(x => x+1);
  - Replace with 5
  - "5 -> 6"
  - "6"
  text: A queued replacement value feeds 5 into the updater function that follows it; a subsequent direct replacement would override that accumulated result. [src:react-queueing]
```

## The trap

Shallow spread `{ ...state }` shares references to nested objects. Writing `const copy = { ...user }; copy.address.city = "Austin"; setUser(copy);` still mutates `user.address` in place. Spread every nested layer you modify: `{ ...user, address: { ...user.address, city: "Austin" } }`. Similarly, avoid `.push()`, `.splice()`, `.sort()`, and `.reverse()` directly on state arrays. [src:react-updating-objects] [src:react-updating-arrays]

## Quick checks

```quarry-quick
- id: react/state-events-and-forms/batching-and-immutable-updates/qc-mixed-queue
  q: Starting from `n = 0`, a click handler runs `setN(n + 5); setN((x) => x + 1); setN(42);`. What is `n` on the next render?
  a: "42"
  why: 'React processes the queue in order: 0 -> 5 -> 6 -> 42; the final direct replacement setN(42) overrides earlier queued values.'
  cite: react-queueing
- id: react/state-events-and-forms/batching-and-immutable-updates/qc-inplace-push
  q: 'A task list stores `tasks` in `useState` and needs to set `done: true` on only the task with `id === targetId` without mutating `tasks` or any existing task object. Which array update expression produces the next state?'
  a: '`setTasks((prev) => prev.map((t) => (t.id === targetId ? { ...t, done: true } : t)))`'
  why: '`.map()` returns a new array reference, copies only the matching task with `{ ...t, done: true }` so the prior object stays unmutated, and preserves references to unchanged tasks.'
  cite: react-updating-arrays
- id: react/state-events-and-forms/batching-and-immutable-updates/qc-nested-spread
  q: Write an immutable update to change `profile.prefs.theme` to `"dark"` without mutating `profile` or `profile.prefs`.
  a: 'setProfile((p) => ({ ...p, prefs: { ...p.prefs, theme: "dark" } }))'
  why: Because object spread is shallow, both the outer profile object and the nested prefs object must be copied along the modified path.
  cite: react-updating-objects
```
