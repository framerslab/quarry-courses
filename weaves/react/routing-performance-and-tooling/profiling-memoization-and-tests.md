---
id: "7e32577f-3b7c-5e44-b5d2-8bea974ada2d"
slug: profiling-memoization-and-tests
title: Profiling, memoizing, and tests
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: react/routing-performance-and-tooling/profiling-memoization-and-tests
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: react-memo
    publisher: Meta / React Core Team
    title: 'React Reference: memo'
    url: https://react.dev/reference/react/memo
    accessed: "2026-12-09"
  - id: react-use-memo
    publisher: Meta / React Core Team
    title: 'React Reference: useMemo'
    url: https://react.dev/reference/react/useMemo
    accessed: "2026-12-09"
  - id: react-use-callback
    publisher: Meta / React Core Team
    title: 'React Reference: useCallback'
    url: https://react.dev/reference/react/useCallback
    accessed: "2026-12-09"
  - id: rtl-principles
    publisher: Testing Library
    title: 'Testing Library Docs: Guiding Principles'
    url: https://testing-library.com/docs/guiding-principles/
    accessed: "2026-12-09"
  - id: rtl-queries
    publisher: Testing Library
    title: 'Testing Library Docs: About Queries and Priority'
    url: https://testing-library.com/docs/queries/about/
    accessed: "2026-12-09"
---

# Profiling, memoizing, and tests

## In plain words

Before optimizing any React render, measure first with the Profiler so you only memoize real bottlenecks. First check structural patterns that need no memoization hooks: moving state down closer to the component that reads it, and passing static subtrees as `children` so changing wrapper state skips re-rendering `children`. When the React DevTools Profiler confirms a slow render (such as filtering 10,000 rows or rendering a heavy chart on every keystroke), reach for targeted memoization. [src:react-use-memo] [src:react-memo]

Each memoization API caches one specific thing: `React.memo(Child)` permits React to skip re-rendering `Child` when its parent renders and every prop is equal by `Object.is` (changes to `Child`'s own state or a consumed Context can still trigger a re-render); `useMemo(() => expensiveCompute(rows), [rows])` caches a derived calculation between renders until a dependency changes; and `useCallback(fn, [id])` preserves a function reference across renders so a `React.memo` child (or an effect dependency) does not receive a fresh callback reference on every render. Wrapping a callback in `useCallback` without a memoized consumer or dependency list skips no renders on its own. [src:react-memo] [src:react-use-callback] [src:react-use-memo]

Verify component behavior, and check refactors like memoization, with user-centric integration tests in React Testing Library. Query the rendered DOM the same way users and screen readers find elements: prefer `getByRole("button", { name: /save/i })` and `getByLabelText(/email/i)` (and their async counterparts `findByRole` and `findByLabelText`) over CSS selectors or internal component state, and drive real interactions with `userEvent.click` and `userEvent.type`. [src:rtl-principles] [src:rtl-queries]

## Picture

```quarry-visual
caption: Profile before memoizing; React.memo, useMemo, and useCallback each cache a distinct piece. [src:react-memo] [src:react-use-memo] [src:react-use-callback]
alt: Three-column table comparing React.memo, useMemo, and useCallback across what each Caches (Child render, Computed value, Fn reference) and Use when (Slow pure child, Heavy calc, Memoized child), highlighting React.memo and useMemo. [src:react-memo] [src:react-use-memo] [src:react-use-callback]
drawing:
  kind: value_rows
  params:
    headings:
    - API
    - Caches
    - Use when
    rows:
    - - React.memo
      - Child render
      - Slow pure child
    - - useMemo
      - Computed value
      - Heavy calc
    - - useCallback
      - Fn reference
      - Memoized child
    focus:
    - 1
    - 2
  alt: Table summarizing React.memo, useMemo, and useCallback by what each caches and when each is used. [src:react-memo] [src:react-use-memo] [src:react-use-callback]
```

![Table summarizing React.memo, useMemo, and useCallback by what each caches and when each is used.](./assets/diagrams/profiling-memoization-and-tests-picture-1.svg)

## Why it works

Memoizing cheap components adds prop-comparison and dependency-tracking work without shortening slow commits, and tests coupled to internal hook state break when you refactor component structure or add memoization even though the rendered UI behaves identically; measuring real commits first and asserting on the rendered DOM aligns optimization effort with actual bottlenecks and keeps tests resilient across refactors. [src:react-use-memo] [src:rtl-principles]

## The rule

Gate memoization on a measured Profiler bottleneck after checking structural isolation: `React.memo` compares each prop with `Object.is` by default and uses a custom comparator whenever one is supplied, `useCallback` and `useMemo` stabilize function or value references for memoized children or Hook dependency arrays (or cache a slow calculation directly), and component tests should assert user-visible DOM behavior (preferring accessible role and label queries such as `getByRole`, `getByLabelText`, `findByRole`, and `findByLabelText`, or `queryBy*` queries such as `queryByText` when asserting absence) rather than internal hook state. [src:react-use-memo] [src:rtl-queries]

## How to do it

1. Record an interaction in React DevTools Profiler (with CPU throttling) to locate slow commits and inspect why each component re-rendered. [src:react-memo]
2. After isolating changing state in a smaller child or passing static subtrees via `children`, record a second Profiler commit for the same interaction and confirm the unaffected sibling no longer appears as a slow render before adding any memoization hook. [src:react-use-memo]
3. When wrapping a slow child in `React.memo`, keep every object or function prop reference stable via `useMemo`, `useCallback`, or module-scope definitions. [src:react-memo] [src:react-use-callback]
4. Write integration tests with `render(<Component />)`, `userEvent.setup()`, `getByRole`, `getByLabelText`, and `await screen.findByRole(...)` instead of inspecting internal hook state. [src:rtl-principles] [src:rtl-queries]

## Worked example

```quarry-example
- id: react/routing-performance-and-tooling/profiling-memoization-and-tests/memo-equality-check
  title: Check shallow prop equality behind React.memo bailouts
  code: |
    function propsShallowEqual(prev, next) {
      const keys = Object.keys(prev);
      if (keys.length !== Object.keys(next).length) return false;
      return keys.every((k) => Object.hasOwn(next, k) && Object.is(prev[k], next[k]));
    }

    const stableSave = () => {};
    const p1 = { label: "Save", onSave: stableSave };
    const p2 = { label: "Save", onSave: stableSave };       // reused function reference
    const p3 = { label: "Save", onSave: () => {} };          // fresh inline arrow

    console.log("reused function ref:", propsShallowEqual(p1, p2));
    console.log("fresh inline arrow:", propsShallowEqual(p1, p3));
  stdin: ""
  output: |
    reused function ref: true
    fresh inline arrow: false
  text: The first pair (`p1`, `p2`) reuses the same `stableSave` function reference (`true`, matching the reference stability that `useCallback` or a module-scope function provides), whereas the second pair (`p1`, `p3`) passes a fresh inline arrow function (`false`). Matching props by `Object.is` permit `React.memo` to skip a parent-triggered re-render, though changes to the component's own state or a consumed Context can still trigger rendering. [src:react-memo] [src:react-use-callback]
```

## Trace

```quarry-trace
caption: Choose the right Testing Library query variant for each assertion [src:rtl-queries]
columns:
- Query prefix
- Returns if missing
- Waits async?
- When to use
rows:
- cells:
  - getByRole / getByLabelText
  - Throws error
  - "No"
  - Element must already be on screen
  text: Default choice for synchronous assertions on visible accessible controls; throws immediately if no matching element exists. [src:rtl-queries]
- cells:
  - queryByText / queryByRole
  - "null"
  - "No"
  - Asserting element is NOT present
  text: Returns null instead of throwing when absent, used with expect(screen.queryByRole("alert")).toBeNull(). [src:rtl-queries]
- cells:
  - findByRole / findByLabelText
  - Rejects after timeout
  - Yes (Promise)
  - Element appears after async fetch
  text: Waits asynchronously until a matching element appears or rejects after the timeout expires. [src:rtl-queries]
```

## The trap

Wrapping a child in `React.memo(Chart)` while passing an inline object `<Chart options={{ dark: true }} />` defeats memoization because `{ dark: true } !== { dark: true }` on every parent render. In tests, querying by `data-testid` everywhere bypasses checking labels and button roles; querying by `getByRole` and `getByLabelText` requires elements to expose their roles and accessible names in the DOM. [src:react-memo] [src:rtl-queries]

## Quick checks

```quarry-quick
- id: react/routing-performance-and-tooling/profiling-memoization-and-tests/qc-memo-broken-prop
  q: A `<Dashboard>` stores `hoverX` state that updates on mouse move and renders `<Toolbar hoverX={hoverX} />` next to a heavy `<ReportTable rows={rows} />` that never reads `hoverX`. What structural change keeps `<ReportTable>` from re-rendering on mouse move without adding `React.memo`?
  a: Move `hoverX` state down into `<Toolbar>` (or into a wrapper that receives `<ReportTable />` via `children`) so mouse moves keep the unaffected `<ReportTable />` from re-rendering.
  why: Pushing state down or passing static JSX via children lets React skip re-rendering unaffected subtrees without memoization hooks.
  cite: react-use-memo
- id: react/routing-performance-and-tooling/profiling-memoization-and-tests/qc-usecallback-vs-usememo
  q: How does `useMemo(() => sortRows(rows), [rows])` differ from `useCallback(() => submitRow(id), [id])` in what React caches and returns?
  a: useMemo calls sortRows(rows) during render and caches its returned value, whereas useCallback caches and returns the () => submitRow(id) function reference itself without calling it.
  why: useMemo caches a computed result across renders, while useCallback preserves a function's reference identity (equivalent to useMemo(() => fn, deps)).
  cite: react-use-callback
- id: react/routing-performance-and-tooling/profiling-memoization-and-tests/qc-rtl-query-absent
  q: A test checks that a validation banner is hidden on initial render by running `expect(screen.getByText("Invalid email")).not.toBeInTheDocument()`, but the test fails with a thrown query error before `.not.toBeInTheDocument()` executes. Why did `getByText` throw, and what query fixes the assertion?
  a: '`getByText` throws immediately when no matching node exists in the DOM; replace it with `queryByText("Invalid email")`, which returns `null` when absent so `.not.toBeInTheDocument()` can pass.'
  why: In React Testing Library, `getBy*` asserts presence by throwing on zero matches, whereas `queryBy*` returns `null` specifically so absence assertions can inspect the result.
  cite: rtl-queries
```
