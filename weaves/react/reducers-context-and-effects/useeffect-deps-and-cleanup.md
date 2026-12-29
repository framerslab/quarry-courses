---
id: c892f5d8-fa95-5c55-8c03-810710c54d9f
slug: useeffect-deps-and-cleanup
title: useEffect deps and cleanup
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: react/reducers-context-and-effects/useeffect-deps-and-cleanup
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: react-effects
    publisher: Meta / React Core Team
    title: 'React Docs: Synchronizing with Effects'
    url: https://react.dev/learn/synchronizing-with-effects
    accessed: "2026-12-09"
  - id: react-no-effect
    publisher: Meta / React Core Team
    title: 'React Docs: You Might Not Need an Effect'
    url: https://react.dev/learn/you-might-not-need-an-effect
    accessed: "2026-12-09"
  - id: react-effect-lifecycle
    publisher: Meta / React Core Team
    title: 'React Docs: Lifecycle of Reactive Effects'
    url: https://react.dev/learn/lifecycle-of-reactive-effects
    accessed: "2026-12-09"
  - id: react-use-effect
    publisher: Meta / React Core Team
    title: 'React Reference: useEffect'
    url: https://react.dev/reference/react/useEffect
    accessed: "2026-12-09"
---

# useEffect deps and cleanup

## In plain words

Effects exist for one specific job: synchronizing a React component with an external system outside React's control, such as a WebSocket connection, a `window` resize listener, a timer, a third-party map widget, or an API subscription. `useEffect(setup, dependencies)` runs its `setup` callback after React commits the DOM to the browser rather than during the render calculation itself. [src:react-effects] [src:react-effect-lifecycle]

Every reactive value read inside the effect (props, state, and variables or functions derived from them inside the component) must appear in the dependency array `[roomId, serverUrl]`. React compares each dependency against its previous value with `Object.is`: omit the array and setup runs after every committed render; pass `[]` and setup runs after mount while any returned cleanup runs on unmount (in development `<StrictMode>`, React also runs an extra setup, cleanup, and setup cycle on initial mount to expose missing or incomplete cleanup); pass `[roomId]` and React re-runs any returned cleanup and setup whenever `roomId` changes. State setters returned by `useState` (such as `setSeconds`) keep a stable identity across renders, so using a functional updater (`setSeconds((s) => s + 1)`) reads the latest queued state from React instead of reading the outer state snapshot as a reactive dependency. Never lie to the dependency linter by omitting a referenced reactive value; instead, fix why the value changes (move constants outside the component, use a functional state updater, or define helper functions inside the effect). [src:react-effect-lifecycle] [src:react-use-effect]

Whenever an effect acquires a resource or starts ongoing work (a listener, interval, socket, or animation), return a cleanup function that undoes or stops it. Before re-running an effect for new dependencies, and again when the component unmounts, React invokes the previous effect's cleanup first. Equally important: do not use `useEffect` for derived calculations (`const fullName = first + " " + last`) or for actions caused by a specific user click (put those directly in event handlers). [src:react-no-effect] [src:react-effects]

## Picture

```quarry-visual
caption: React invokes any returned cleanup before re-running on dependency change and on component unmount (whether dependencies changed or not). [src:react-effect-lifecycle]
alt: 'Horizontal lifecycle diagram: Mount Commit runs Setup Effect; from Setup Effect, Unmount leads directly to Final Cleanup, while Deps change leads to Prev Cleanup and Re-run Setup, which loops back through Prev Cleanup on further Deps changes and leads to Final Cleanup on Unmount. [src:react-effect-lifecycle]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        M[Mount Commit] --> S1[Setup Effect]
        S1 -->|Deps change| C1[Prev Cleanup]
        C1 --> S2[Re-run Setup]
        S2 -->|Deps change| C1
        S1 -->|Unmount| C2((Final Cleanup))
        S2 -->|Unmount| C2
    title: useEffect setup and cleanup
  alt: Flowchart from Mount Commit to Setup Effect, branching either directly on Unmount to Final Cleanup, or on Deps change to Prev Cleanup and Re-run Setup, which loops back to Prev Cleanup on subsequent Deps changes and moves to Final Cleanup on Unmount. [src:react-effect-lifecycle]
```

![Flowchart from Mount Commit to Setup Effect, branching either directly on Unmount to Final Cleanup, or on Deps change to Prev Cleanup and Re-run Setup, which loops back to Prev Cleanup on subsequent Deps changes and moves to Final Cleanup on Unmount.](./assets/diagrams/useeffect-deps-and-cleanup-picture-1.svg)

## Why it works

Modeling `useEffect` as synchronization with matching cleanup ties external resources to each render's dependency snapshot, while computing derived values in render and running user actions in event handlers removes extra post-commit state updates. [src:react-effect-lifecycle] [src:react-no-effect]

## The rule

Before writing `useEffect`, apply a two-step check: if no external system outside React is involved, compute derived values in render or run the action in an event handler instead; when synchronizing with an external system, list every reactive value read by either setup or cleanup in the dependency array (stable React-returned `setState` setters and `dispatch` functions may be omitted) and return cleanup whenever setup opens a resource or ongoing work that must stop on dependency change or unmount. [src:react-no-effect] [src:react-effect-lifecycle]

## How to do it

1. Use a functional updater (`setSeconds((s) => s + 1)`) inside an interval or listener effect whenever the callback needs the previous state value, so the effect reads React's pending queue without re-subscribing on every tick. [src:react-use-effect]
2. Pair every `addEventListener`, `setInterval`, or `.connect()` call with its inverse (`removeEventListener`, `clearInterval`, `.disconnect()`) inside `return () => { ... }`. [src:react-effects]
3. Move static objects outside the component or construct helper functions inside the effect body so their references do not change on every render and re-trigger the effect. [src:react-effect-lifecycle]
4. Verify cleanup symmetry under development `<StrictMode>`, confirming that the extra initial setup, cleanup, and setup cycle leaves only one active subscription or listener. [src:react-effects] [src:react-effect-lifecycle]

## Worked example

```quarry-example
- id: react/reducers-context-and-effects/useeffect-deps-and-cleanup/room-subscription-lifecycle
  title: Trace symmetric setup and cleanup across room changes
  code: |
    const log = [];
    function createConnection(roomId) {
      return {
        connect: () => log.push(`connect:${roomId}`),
        disconnect: () => log.push(`disconnect:${roomId}`),
      };
    }

    function runEffect(roomId) {
      const conn = createConnection(roomId);
      conn.connect();
      return () => conn.disconnect();
    }

    let cleanup = runEffect("general");
    cleanup();                 // roomId changed -> cleanup old room first
    cleanup = runEffect("help");
    cleanup();                 // unmount -> cleanup active room
    console.log(log.join(" -> "));
  stdin: ""
  output: |
    connect:general -> disconnect:general -> connect:help -> disconnect:help
  text: 'Each effect connects to its snapshot `roomId` and returns a cleanup bound to that room: when `roomId` changes from `"general"` to `"help"`, cleanup disconnects `"general"` before `"help"` connects, and on unmount cleanup disconnects the active `"help"` room. [src:react-effect-lifecycle]'
```

## Trace

```quarry-trace
caption: Trace dependency array variants and when React re-runs the effect [src:react-effect-lifecycle] [src:react-effects]
columns:
- Dependency argument
- On mount
- On unrelated re-render
- When dep changes
rows:
- cells:
  - Omitted (no 2nd arg)
  - Runs
  - Runs after every committed render
  - Runs
  text: No dependency array means setup runs after every committed render (and any previous cleanup runs before the next setup). [src:react-effect-lifecycle]
- cells:
  - Empty array []
  - Runs
  - Skipped
  - n/a (no deps)
  text: Fits a one-time external subscription (such as a window online listener) that ignores subsequent state re-renders and detaches when the component unmounts. [src:react-effect-lifecycle] [src:react-effects]
- cells:
  - '[roomId]'
  - Runs
  - Skipped
  - Prev cleanup (if any), then setup
  text: Setup runs on mount and whenever Object.is(prevRoomId, nextRoomId) is false, running the previous cleanup first if the previous setup returned one. [src:react-effect-lifecycle]
```

## The trap

Two classic `useEffect` bugs: calling `setCount(count + 1)` inside an effect with no dependency array (or with `[count]`) triggers an infinite render loop; and using `useEffect` to sync derived data (`useEffect(() => setFullName(first + " " + last), [first, last])`) triggers an extra post-commit render on every keystroke instead of writing `` const fullName = `${first} ${last}` `` during render. [src:react-no-effect] [src:react-use-effect]

## Quick checks

```quarry-quick
- id: react/reducers-context-and-effects/useeffect-deps-and-cleanup/qc-unnecessary-effect
  q: A catalog component stores `products` and `category` in state, and uses `useEffect(() => setVisible(products.filter((p) => p.category === category)), [products, category])` to keep `visible` updated. How should this be rewritten?
  a: Remove the visible state and useEffect, and compute const visible = products.filter((p) => p.category === category) directly during render.
  why: Derived values need no extra state or Effect; computing visible inline removes the extra state update and its post-commit re-render.
  cite: react-no-effect
- id: react/reducers-context-and-effects/useeffect-deps-and-cleanup/qc-strictmode-double-effect
  q: A modal effect defines `const onKey = (e) => { if (e.key === "Escape") log("esc"); }; window.addEventListener("keydown", onKey);` inside `useEffect(..., [])` without returning a cleanup function. In development under `<StrictMode>`, pressing Escape once logs `"esc"` twice. Why does it fire twice in development, and what cleanup fixes it?
  a: Development `<StrictMode>` runs an extra setup, cleanup, and setup cycle on mount; because each setup defines a new `onKey` function reference and returns no cleanup, the browser registers both distinct listeners and both fire on Escape. Return `() => window.removeEventListener("keydown", onKey)` from the effect.
  why: Returning a cleanup function `() => window.removeEventListener("keydown", onKey)` that calls `removeEventListener` with the exact `onKey` callback created by that setup detaches the first listener before the second setup runs, leaving one active listener and removing it on unmount.
  cite: react-effects
- id: react/reducers-context-and-effects/useeffect-deps-and-cleanup/qc-stale-dep-interval
  q: Inside `useEffect(() => { const id = setInterval(() => setSeconds((s) => s + 1), 1000); return () => clearInterval(id); }, []);`, why is `[]` an honest dependency array here?
  a: Because the functional updater (s) => s + 1 does not read the outer seconds state snapshot, and setSeconds is stable.
  why: Using an updater callback removes seconds from the effect's reactive dependencies without restarting the interval every second.
  cite: react-use-effect
```
