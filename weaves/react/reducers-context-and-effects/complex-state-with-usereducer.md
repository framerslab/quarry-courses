---
id: f881b589-64e5-554e-ba23-e355c0e02d76
slug: complex-state-with-usereducer
title: Complex state with useReducer
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: react/reducers-context-and-effects/complex-state-with-usereducer
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: react-reducer
    publisher: Meta / React Core Team
    title: 'React Docs: Extracting State Logic into a Reducer'
    url: https://react.dev/learn/extracting-state-logic-into-a-reducer
    accessed: "2026-12-09"
  - id: react-use-reducer
    publisher: Meta / React Core Team
    title: 'React Reference: useReducer'
    url: https://react.dev/reference/react/useReducer
    accessed: "2026-12-09"
---

# Complex state with useReducer

## In plain words

As a component accumulates many event handlers updating related fields together (adding, editing, filtering, undoing, or resetting items), scattering `useState` setters across JSX makes invariants hard to verify. `useReducer(reducer, initialState)` consolidates every state transition into a single pure function `(state, action) => nextState` outside the component. [src:react-reducer] [src:react-use-reducer]

Instead of telling React how to mutate state directly inside each button handler, handlers call `dispatch({ type: "added", text })` to describe what the user did. React preserves the same `dispatch` function identity across re-renders for a mounted component. When you dispatch an action, React queues it and invokes your reducer during the next render to compute the new state snapshot (calling reducers twice in development `<StrictMode>` to expose hidden mutations or side effects). Because a reducer is a plain JavaScript function with no React hooks inside it, you can unit-test every transition path directly with plain objects. [src:react-reducer] [src:react-use-reducer]

Like state updaters, reducers must stay strictly pure: never mutate `state` or `action`, never trigger network calls or timers inside the reducer, and return a fresh copy when object or array state changes (returning the unchanged `state` for a no-op, or throwing on an unknown `action.type`). Each action should describe one logical user event (such as `"submitted"` or `"deleted"`) rather than mirroring low-level setters. [src:react-reducer] [src:react-use-reducer]

## Picture

```quarry-visual
caption: Calling dispatch queues a state update (multiple dispatched actions can batch into one render) and React invokes the pure reducer during the next render; if the returned state is Object.is-equal to the previous state, React can skip the re-render, though it may still call the component and discard the result. [src:react-reducer] [src:react-use-reducer]
alt: 'Horizontal flowchart: UI Event calls dispatch to queue an action for Pure Reducer in Render alongside Prev State, returning Next state; when Object.is reports unequal states React proceeds with rendering and updates the DOM if the committed output differs, and when Object.is is equal React can skip the update (though it may still call the component and discard the result). [src:react-reducer] [src:react-use-reducer]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        U[UI Event] -->|dispatch queues action| R[Pure Reducer in Render]
        S[Prev State] --> R
        R -->|Next state| C{Object.is equal?}
        C -->|No| V[Render; Commit DOM Diff]
        C -->|Yes| K[Skip Update]
    title: useReducer dispatch cycle
  alt: Flowchart from left to right showing UI Event calling dispatch to queue an action into Pure Reducer in Render with Prev State, checking Object.is equality on Next state to either proceed with rendering and commit DOM differences when unequal or skip the update when equal. [src:react-reducer] [src:react-use-reducer]
```

![Flowchart from left to right showing UI Event calling dispatch to queue an action into Pure Reducer in Render with Prev State, checking Object.is equality on Next state to either proceed with rendering and commit DOM differences when unequal or skip the update when equal.](./assets/diagrams/complex-state-with-usereducer-picture-1.svg)

## Why it works

When several UI controls such as a toolbar button, a keyboard shortcut, and a menu item trigger the same transition, calling `dispatch({ type: "deleted", id })` separates describing what happened from computing the next state; every control dispatches the same action shape while the transition logic lives once in the reducer function rather than being duplicated across handlers. [src:react-reducer]

## The rule

Return the next state from `(state, action) => nextState` without side effects or mutations: next state may be a primitive, the unchanged `state` reference when nothing changes, or a fresh reference when updating object or array state; when initial state requires expensive setup, pass the raw argument second and a lazy `init` function as the third argument to `useReducer`. [src:react-reducer] [src:react-use-reducer]

## How to do it

1. Define a small `initialState` object and clear discriminated `action.type` names (`"added"`, `"toggled"`, `"cleared"`). [src:react-reducer]
2. Write a pure `function reducer(state, action)` outside the component that switches on `action.type`, wraps cases declaring local `const` bindings in `{ ... }` blocks for block scope, and returns a fresh state copy (or the existing `state` when nothing changes). [src:react-reducer]
3. Connect the reducer inside the component with `const [state, dispatch] = useReducer(reducer, initialState)` to receive the current state snapshot and stable `dispatch` function. [src:react-use-reducer]
4. Replace inline multi-setter logic in event handlers with single `dispatch({ type: ... })` calls. [src:react-reducer]

## Worked example

```quarry-example
- id: react/reducers-context-and-effects/complex-state-with-usereducer/cart-reducer-trace
  title: Drive a shopping cart state machine with a pure reducer
  code: |
    function cartReducer(state, action) {
      switch (action.type) {
        case "added": {
          const existing = state.items.find((it) => it.id === action.id);
          const items = existing
            ? state.items.map((it) => (it.id === action.id ? { ...it, qty: it.qty + 1 } : it))
            : [...state.items, { id: action.id, qty: 1 }];
          return { ...state, items };
        }
        case "cleared":
          return { ...state, items: [] };
        default:
          throw new Error(`Unknown action: ${action.type}`);
      }
    }

    let s = { items: [] };
    s = cartReducer(s, { type: "added", id: "mug" });
    s = cartReducer(s, { type: "added", id: "mug" });
    s = cartReducer(s, { type: "added", id: "cap" });
    console.log(s.items);
  stdin: ""
  output: |
    [ { id: 'mug', qty: 2 }, { id: 'cap', qty: 1 } ]
  text: Every call to `cartReducer` takes the prior state and an action object and returns a brand-new state object without mutating existing array items. [src:react-reducer]
```

## Trace

```quarry-trace
caption: Trace three action objects passed to cartReducer [src:react-reducer]
columns:
- Action object
- Match in items?
- Next state.items
rows:
- cells:
  - '{ type: "added", id: "mug" }'
  - "No"
  - '[{ id: "mug", qty: 1 }]'
  text: Appends a fresh mug record to a new array. [src:react-reducer]
- cells:
  - '{ type: "added", id: "mug" }'
  - "Yes"
  - '[{ id: "mug", qty: 2 }]'
  text: Replaces the mug entry via map with a copied object carrying qty 2. [src:react-reducer]
- cells:
  - '{ type: "added", id: "cap" }'
  - "No"
  - '[{ id: "mug", qty: 2 }, { id: "cap", qty: 1 }]'
  text: Preserves the mug entry untouched while appending cap. [src:react-reducer]
```

## The trap

Mutating `state.items.push(...)` and returning `state` inside a reducer breaks React's `Object.is` check and causes StrictMode double-invocations to double-add items. Also avoid reading `state` immediately after `dispatch(action)` expecting the new value: like `useState`, `dispatch` schedules the next render and does not mutate the current snapshot. [src:react-use-reducer]

## Quick checks

```quarry-quick
- id: react/reducers-context-and-effects/complex-state-with-usereducer/qc-pure-reducer
  q: Why must a React reducer never call `fetch()` or mutate `state` directly?
  a: React invokes reducers during render and calls them twice in development `<StrictMode>`, so side effects duplicate and in-place mutations break `Object.is` change detection.
  why: React requires reducers to be pure functions so repeated render calls produce the same next state and leave prior snapshots unchanged.
  cite: react-reducer
- id: react/reducers-context-and-effects/complex-state-with-usereducer/qc-dispatch-stability
  q: Does the `dispatch` function returned by `useReducer` keep the same reference identity across re-renders?
  a: Yes, dispatch keeps a stable function identity across renders for a mounted component.
  why: Because React keeps the same dispatch reference across re-renders, memoized children or effect dependency arrays referencing dispatch do not see a changed function reference.
  cite: react-use-reducer
- id: react/reducers-context-and-effects/complex-state-with-usereducer/qc-lazy-init
  q: How do you skip recomputing an expensive `initialState` on every render when calling `useReducer`?
  a: 'Pass the raw argument as the second parameter and an initializer function as the third argument: useReducer(reducer, arg, createInitialState).'
  why: React invokes createInitialState(arg) only during initial setup (called twice in development StrictMode to check purity) and skips it on later re-renders instead of executing a factory expression on every render.
  cite: react-use-reducer
```
