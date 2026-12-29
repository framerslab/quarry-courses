---
id: "7ca3a0c8-be63-5f9e-a24e-0b09175a23c2"
slug: context-api-and-prop-drilling
title: Context API and prop drilling
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: react/reducers-context-and-effects/context-api-and-prop-drilling
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: react-context
    publisher: Meta / React Core Team
    title: 'React Docs: Passing Data Deeply with Context'
    url: https://react.dev/learn/passing-data-deeply-with-context
    accessed: "2026-12-09"
  - id: react-reducer-context
    publisher: Meta / React Core Team
    title: 'React Docs: Scaling Up with Reducer and Context'
    url: https://react.dev/learn/scaling-up-with-reducer-and-context
    accessed: "2026-12-09"
  - id: react-use-context
    publisher: Meta / React Core Team
    title: 'React Reference: useContext'
    url: https://react.dev/reference/react/useContext
    accessed: "2026-12-09"
---

# Context API and prop drilling

## In plain words

Passing props explicitly is clear for one or two levels, yet threading `theme`, `currentUser`, or a `dispatch` callback through five intermediate layout components that never read them creates noisy prop drilling. React Context lets an ancestor component provide a value to the entire subtree below it so any distant descendant can read the value from the nearest matching Provider above it via `useContext(MyContext)`. If there is no matching Provider above the consumer in the tree, `useContext` falls back to the default argument passed to `createContext(defaultValue)`; if a Provider exists above it and passes `value={undefined}`, `useContext` receives `undefined` rather than the default. [src:react-context] [src:react-use-context]

Before reaching for Context, check two simpler alternatives first: passing props directly when only a couple of layers sit in between, or composing JSX with `children` so the parent renders `<Layout><UserBadge user={user} /></Layout>` without `Layout` ever knowing about `user`. Context fits cross-cutting subtree data: visual themes, authenticated session info, locale, routing state, or a shared reducer's `state` and `dispatch`. [src:react-context] [src:react-reducer-context]

Scaling a complex screen often combines `useReducer` with two separate Contexts (one for `StateContext` and one for `DispatchContext`) wrapped in a custom provider component and small reader hooks (`useTasks()` and `useTasksDispatch()`). Because `dispatch` keeps a stable reference, separating state and dispatch keeps `DispatchContext`'s value unchanged when state updates, so state changes do not trigger a context-driven re-render in consumers that subscribe only to `DispatchContext` (though a consumer can still re-render if its parent re-renders). [src:react-reducer-context] [src:react-use-context]

## Picture

```quarry-visual
caption: Context delivers state and dispatch straight to deep consumers without threading unused props. [src:react-reducer-context]
alt: Top-down tree diagram showing TasksProvider wrapping Layout and Section, while providing StateContext directly to TaskList and DispatchContext directly to AddButton, bypassing Layout and Section. [src:react-reducer-context]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        P[TasksProvider] --> L[Layout]
        L --> S[Section]
        S --> T[TaskList]
        S --> B[AddButton]
        P -.->|StateContext| T
        P -.->|DispatchContext| B
    title: Reducer with split Context
  alt: Tree diagram where TasksProvider wraps Layout and Section down to TaskList and AddButton, with dashed context arrows delivering StateContext directly to TaskList and DispatchContext directly to AddButton. [src:react-reducer-context]
```

![Tree diagram where TasksProvider wraps Layout and Section down to TaskList and AddButton, with dashed context arrows delivering StateContext directly to TaskList and DispatchContext directly to AddButton.](./assets/diagrams/context-api-and-prop-drilling-picture-1.svg)

## Why it works

React compares each Provider's `value` prop with `Object.is` and triggers a re-render in every subscribed `useContext` consumer whenever that value reference changes; keeping Provider values narrow or memoized limits context-triggered re-renders to consumers whose subscribed reference actually changed rather than every component under one shared root value. [src:react-use-context]

## The rule

Try `children` composition before adding Context; when scaling with `useReducer`, split read `StateContext` and write `DispatchContext`, and guard custom consumer hooks with a clear error when used outside their Provider. [src:react-context] [src:react-reducer-context]

## How to do it

1. Create focused contexts with `createContext(null)` (splitting frequently changing state and stable `dispatch` into `StateContext` and `DispatchContext` when action-only consumers do not read state) and expose thin custom hooks (`useAuth()`, `useTasks()`, `useTasksDispatch()`) that throw a clear error if called outside the Provider. [src:react-reducer-context] [src:react-use-context]
2. Wrap the provider state and `useReducer` inside a dedicated `<TasksProvider>{children}</TasksProvider>` component so updating state inside the provider reuses the caller's existing `children` element reference. [src:react-reducer-context]
3. Separately, when a single Context must provide a combined object rather than split contexts, memoize it with `const authValue = useMemo(() => ({ user, login }), [user, login])` and pass `value={authValue}` instead of an inline object literal so unrelated parent re-renders do not allocate a new value reference. [src:react-use-context]

## Worked example

```quarry-example
- id: react/reducers-context-and-effects/context-api-and-prop-drilling/split-context-check
  title: Compare context value identity for combined vs split context values
  code: |
    const stableDispatch = () => {};

    // Combined value creates a new wrapper object every time state changes:
    const combined1 = { count: 1, dispatch: stableDispatch };
    const combined2 = { count: 2, dispatch: stableDispatch };

    // Split contexts pass count and dispatch separately:
    const dispatch1 = stableDispatch;
    const dispatch2 = stableDispatch;

    console.log("combined same?", Object.is(combined1, combined2));
    console.log("split dispatch same?", Object.is(dispatch1, dispatch2));
  stdin: ""
  output: |
    combined same? false
    split dispatch same? true
  text: 'The code compares value identities with `Object.is`: when `count` changes from `1` to `2`, a combined context object produces a new reference (`false`), whereas `DispatchContext` keeps the same `dispatch` reference (`true`). [src:react-reducer-context] [src:react-use-context]'
```

## Trace

```quarry-trace
caption: Trace which consumers receive a context-triggered re-render when TasksProvider updates tasks state [src:react-reducer-context] [src:react-use-context]
columns:
- Component
- Subscribes to
- Value changed (Object.is)?
- Context-triggered re-render?
rows:
- cells:
  - Layout
  - None (children prop)
  - n/a
  - No (for this update)
  text: Because Layout is passed via the unchanged children prop into TasksProvider and subscribes to no context, this state update does not re-render it. [src:react-reducer-context]
- cells:
  - TaskList
  - StateContext
  - Yes (new tasks array)
  - "Yes"
  text: Reads StateContext, whose value reference changed, so this context update re-renders it. [src:react-use-context]
- cells:
  - AddButton
  - DispatchContext
  - No (stable dispatch)
  - No (from this context update)
  text: Reads only DispatchContext, whose value reference did not change, so this context update does not trigger a re-render (a parent render could still re-render it). [src:react-reducer-context] [src:react-use-context]
```

## The trap

Packing unrelated fast-changing values (such as live mouse coordinates or active search keystrokes) alongside slow-changing session data into one giant `AppContext` causes every consumer subscribed to that context to re-render on every pointer move or keystroke; split unrelated concerns into narrower contexts or keep high-frequency values local. [src:react-use-context]

## Quick checks

```quarry-quick
- id: react/reducers-context-and-effects/context-api-and-prop-drilling/qc-default-value
  q: When does `useContext(ThemeContext)` return the default argument passed to `createContext("light")`?
  a: Only when there is no matching ThemeContext.Provider above the component in the tree.
  why: If a Provider exists above the consumer with value={undefined}, useContext receives undefined, not the createContext default.
  cite: react-use-context
- id: react/reducers-context-and-effects/context-api-and-prop-drilling/qc-children-before-context
  q: Before introducing Context to avoid passing `user` through `<Page>` and `<Sidebar>` down to `<Avatar>`, what React pattern removes the intermediate prop forwarding?
  a: 'Compose them by nesting JSX through children: `<Page><Sidebar><Avatar user={user} /></Sidebar></Page>`.'
  why: JSX composition via children lets the top component render <Avatar user={user} /> directly without intermediate layout components knowing about user.
  cite: react-context
- id: react/reducers-context-and-effects/context-api-and-prop-drilling/qc-inline-object-value
  q: A component tree wraps `<CodeBlock />` inside an outer `<ThemeContext.Provider value="light">` and a closer `<ThemeContext.Provider value="dark">`. Which value does `useContext(ThemeContext)` return inside `<CodeBlock />`, and does updating the outer provider to `"high-contrast"` change the context value `<CodeBlock />` reads?
  a: '`<CodeBlock />` reads `"dark"` from the nearest matching Provider above it; updating the outer provider does not change the value supplied by the closer Provider.'
  why: When React resolves `useContext(ThemeContext)`, it walks upward through ancestors and stops at the first matching Provider it encounters, shadowing outer Providers of the same context so nested subtrees can override a theme independently.
  cite: react-use-context
```
