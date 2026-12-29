---
id: "71c5537a-a30c-5a4d-95a6-84440b772087"
slug: rules-of-hooks-and-custom-hooks
title: Rules of Hooks and custom hooks
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: react/hooks-async-data-and-stores/rules-of-hooks-and-custom-hooks
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: react-rules-of-hooks
    publisher: Meta / React Core Team
    title: 'React Reference: Rules of Hooks'
    url: https://react.dev/reference/rules/rules-of-hooks
    accessed: "2026-12-09"
  - id: react-custom-hooks
    publisher: Meta / React Core Team
    title: 'React Docs: Reusing Logic with Custom Hooks'
    url: https://react.dev/learn/reusing-logic-with-custom-hooks
    accessed: "2026-12-09"
---

# Rules of Hooks and custom hooks

## In plain words

Internally, React stores a component's hooks in an ordered linked list attached to that component's fiber node, without storing hook names. On every re-render, React matches each `useState`, `useRef`, or `useEffect` call strictly by its call index: slot 0, slot 1, slot 2, and so on. That implementation detail drives the Rules of Hooks: call ordinary Hooks only at the top level (never inside `if`, loops, nested functions, or after an early `return`), and call hooks only from React function components or custom hooks (React's `use` API is the exception that may be called conditionally or in loops). When a dynamic list needs hook state per item, extract a child component per item and call the hook at that child's top level so each mounted child instance keeps a fixed hook sequence. [src:react-rules-of-hooks]

When two components need the same stateful behavior (tracking online status, debouncing a search string, syncing a `localStorage` key, or measuring viewport media queries), extract that logic into a custom hook whose name starts with `use` (such as `useOnlineStatus` or `useDebouncedValue`). Starting the name with `use` lets React's linter verify that the function obeys the Rules of Hooks. [src:react-custom-hooks]

A crucial mental model: custom hooks share stateful logic, not local state values. If `<Header />` and `<Footer />` both call a hook backed by local `useState`, each component gets its own independent hook slots and state snapshots (to share state across components, lift state to a common parent and pass it via props, or read shared Context or an external store). Keep custom hooks focused on high-level use cases (`useChatRoom(roomId)`) rather than thin wrappers around raw `useEffect` lifecycles, so each caller invokes a domain-named hook instead of repeating raw effect wiring. [src:react-custom-hooks]

## Picture

```quarry-visual
caption: React tracks ordinary hooks by call index; skipping a hook inside an if block shifts every later slot. [src:react-rules-of-hooks]
alt: 'Four ordered tiles illustrating hook call slots: Slot 0 State holds query = "oak", Slot 1 Ref holds timer = null, Slot 2 Effect syncs listener, and an If-branch skip misaligns all later slots. [src:react-rules-of-hooks]'
drawing:
  kind: stage_tiles
  params:
    stages:
    - - 'Slot 0: State'
      - query = "oak"
    - - 'Slot 1: Ref'
      - timer = null
    - - 'Slot 2: Effect'
      - sync listener
    - - If-branch skip
      - Slots misalign
  alt: Four stage tiles showing React hook slot indices 0, 1, and 2 for State, Ref, and Effect, followed by the failure when an if-branch skips a hook and shifts all subsequent slots. [src:react-rules-of-hooks]
```

![Four stage tiles showing React hook slot indices 0, 1, and 2 for State, Ref, and Effect, followed by the failure when an if-branch skips a hook and shifts all subsequent slots.](./assets/diagrams/rules-of-hooks-and-custom-hooks-picture-1.svg)

## Why it works

Because a conditional hook shifts subsequent state and ref readings onto the wrong variables rather than skipping one isolated call, unconditional top-level order is what keeps each render reading its own hook values; grouping related hooks into a `use*` function lets React's linter enforce that order inside reusable logic while giving every calling component its own isolated hook state. [src:react-rules-of-hooks] [src:react-custom-hooks]

## The rule

Call ordinary Hooks unconditionally at the top level before any early `return` (React's `use` API may be called conditionally or in loops), name custom hooks with a leading `use`, and remember each caller of a custom hook receives its own local hook slots. [src:react-rules-of-hooks] [src:react-custom-hooks]

## How to do it

1. Put conditions inside an effect (`useEffect(() => { if (!enabled) return; ... }, [enabled])`) instead of wrapping the `useEffect` call itself in an `if`, listing the guard condition and any other reactive values read by the callback in the dependency array. [src:react-rules-of-hooks]
2. Extract repeated stateful and effect logic into a `use*` function that takes plain parameters and returns the values or handlers callers need. [src:react-custom-hooks]
3. When two callers of a custom hook must share the same state value, choose the sharing scope by tree distance: lift state to a common parent and pass props for nearby siblings, use Context for low-frequency subtree data like theme or auth, or use an external store for high-frequency state shared across distant branches. [src:react-custom-hooks]

## Worked example

```quarry-example
- id: react/hooks-async-data-and-stores/rules-of-hooks-and-custom-hooks/isolated-hook-slots
  title: Model how two custom hook callers hold separate local state slots
  code: |
    function createHookInstance(initial) {
      let value = initial;
      return {
        get: () => value,
        toggle: () => { value = !value; return value; },
      };
    }

    // Two components each calling useToggle(false) get independent hook memory:
    const modalToggle = createHookInstance(false);
    const menuToggle = createHookInstance(false);

    modalToggle.toggle();
    console.log({ modal: modalToggle.get(), menu: menuToggle.get() });
  stdin: ""
  output: |
    { modal: true, menu: false }
  text: Using plain JavaScript closures to model per-caller local state, calling `toggle()` on `modalToggle` flips only its own slot to `true` and leaves `menuToggle` at `false`. Custom hooks backed by local `useState` reuse stateful behavior while giving each calling component its own independent state. [src:react-custom-hooks]
```

## Trace

```quarry-trace
caption: Trace what breaks when an ordinary hook is placed inside a conditional branch [src:react-rules-of-hooks]
columns:
- Render
- Condition
- Hook called at index 0
- Hook called at index 1
rows:
- cells:
  - Render 1
  - isLoggedIn = true
  - useState("Ada")
  - useState(0)
  text: Slot 0 holds name "Ada" and Slot 1 holds count 0. [src:react-rules-of-hooks]
- cells:
  - Render 2 (buggy)
  - isLoggedIn = false
  - useState(0)
  - Not called (missing)
  text: The conditional useState("Ada") is skipped, so useState(0) reads "Ada" from slot 0; finishing render with an unused slot triggers the "Rendered fewer hooks than expected" runtime error thrown by React. [src:react-rules-of-hooks]
- cells:
  - Render 2 (fixed)
  - isLoggedIn = false
  - useState("Ada")
  - useState(0)
  text: Calling both hooks unconditionally keeps their slots aligned; other logic can branch wherever both hooks still run in the same order. [src:react-rules-of-hooks]
```

## The trap

Placing an early `if (!user) return <Login />;` between or above ordinary hook calls violates the Rules of Hooks and can crash with `Rendered more hooks than during the previous render` when the branch changes. Move every ordinary hook call above all early returns. Also avoid prefixing ordinary pure utility functions with `use` if they call no React hooks. [src:react-rules-of-hooks] [src:react-custom-hooks]

## Quick checks

```quarry-quick
- id: react/hooks-async-data-and-stores/rules-of-hooks-and-custom-hooks/qc-early-return-hook
  q: A component starts with `const [name] = useState("Ada"); if (loading) return <Spinner />; const [tab, setTab] = useState(0);`. What happens once `loading` changes from `true` to `false`?
  a: The early return skipped the second useState on Render 1, so Render 2 calls more hooks than Render 1 and breaks React's positional hook order, causing React to throw.
  why: Ordinary Hooks must run unconditionally at the top level before any early return so the hook sequence matches across renders.
  cite: react-rules-of-hooks
- id: react/hooks-async-data-and-stores/rules-of-hooks-and-custom-hooks/qc-shared-state-myth
  q: A component defines `function handleSave() { const [saved, setSaved] = useState(false); ... }` and attaches it to `<button onClick={handleSave}>`. Why does this violate the Rules of Hooks, and where must `useState` be called instead?
  a: Ordinary Hooks cannot be called inside nested functions or event handlers; call `useState(false)` at the top level of the component (or a custom hook) and call `setSaved(true)` inside `handleSave`.
  why: React matches ordinary Hooks by top-level call order on every render, so Hooks may only be called at the top level of React function components or custom hooks.
  cite: react-rules-of-hooks
- id: react/hooks-async-data-and-stores/rules-of-hooks-and-custom-hooks/qc-conditional-effect-fix
  q: A `<Dashboard items={items} />` component maps over a dynamic list with `items.map((item) => { const stats = useItemStats(item.id); return <li key={item.id}>{stats}</li>; })`. Why does calling `useItemStats` inside `.map()` violate the Rules of Hooks, and how do you restructure it?
  a: Because `items.length` can change between renders, calling `useItemStats` inside `.map()` changes the number of hooks called in `Dashboard`; extract a child component (`<ItemRow item={item} />`) and call `useItemStats(item.id)` at the top level of that child.
  why: React matches ordinary Hooks by top-level call order on each component's fiber node, so hooks cannot run inside loops; moving the hook call to the top level of a mapped child component gives each child instance a stable hook sequence.
  cite: react-rules-of-hooks
```
