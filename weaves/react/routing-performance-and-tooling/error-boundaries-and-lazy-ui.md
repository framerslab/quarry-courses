---
id: "71ede90e-2687-5e56-9c25-6fd2b70db1ba"
slug: error-boundaries-and-lazy-ui
title: Error boundaries and lazy UI
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: react/routing-performance-and-tooling/error-boundaries-and-lazy-ui
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: react-error-boundary
    publisher: Meta / React Core Team
    title: 'React Reference: Catching Rendering Errors with an Error Boundary'
    url: https://react.dev/reference/react/Component#catching-rendering-errors-with-an-error-boundary
    accessed: "2026-12-09"
  - id: react-lazy
    publisher: Meta / React Core Team
    title: 'React Reference: lazy'
    url: https://react.dev/reference/react/lazy
    accessed: "2026-12-09"
  - id: react-suspense
    publisher: Meta / React Core Team
    title: 'React Reference: <Suspense>'
    url: https://react.dev/reference/react/Suspense
    accessed: "2026-12-09"
---

# Error boundaries and lazy UI

## In plain words

By default, an uncaught JavaScript error thrown while rendering any component unmounts the entire React tree, leaving the user with a blank white screen. An Error Boundary is a wrapper component that catches render, lifecycle, and constructor errors anywhere in its child subtree, logs the error details for monitoring, and renders a fallback UI while keeping sibling navigation and other panels mounted. [src:react-error-boundary]

Because React does not provide a built-in hook equivalent for catching subtree render exceptions, an Error Boundary is written as a small class component implementing `static getDerivedStateFromError(error)` (to flip fallback state before the next render) and `componentDidCatch(error, info)` (to report the error and component stack). In addition to those subtree render-phase errors, React 19 Error Boundaries also catch errors routed from a `useTransition` action, whereas direct throws inside event handlers (`onClick`), asynchronous `setTimeout` callbacks, and unhandled Promises are not caught and require standard `try`/`catch` and error state. [src:react-error-boundary]

Pair Error Boundaries with `React.lazy(() => import("./HeavyChart"))` and `<Suspense fallback={<Skeleton />}>` to load heavy routes or optional widgets on demand. Declare `React.lazy` calls at module top level rather than inside a component body, because creating a fresh lazy wrapper during rendering gives React a new component reference identity on each render and can cause React to suspend again and reset the child's state. On an initial reveal while a lazy module's JavaScript chunk is pending, React suspends that subtree, displays the nearest `<Suspense>` fallback, and retries rendering once the import resolves (during a transition, React can preserve already-revealed content instead of swapping back to the fallback). If the chunk fails to download due to a network drop, the enclosing Error Boundary catches the rejection and displays its fallback UI (note that resetting boundary state alone re-renders the child, whereas retrying a failed dynamic `import()` requires re-fetching the module or reloading). [src:react-lazy] [src:react-suspense]

## Picture

```quarry-visual
caption: An Error Boundary isolates a crashing widget into a local fallback while keeping sibling UI live. [src:react-error-boundary]
alt: Top-down component tree showing App rendering NavBar (stays live) and ErrorBoundary wrapping ChartWidget; when ChartWidget throws during render, ErrorBoundary catches it and swaps in FallbackPanel without crashing NavBar. [src:react-error-boundary]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        A[App] --> N[NavBar: stays live]
        A --> E[ErrorBoundary]
        E -->|Normal| W[ChartWidget]
        W -.->|Throws in render| E
        E -->|Fallback| F[FallbackPanel + Retry]
    title: Error boundary fallback tree
  alt: Component tree diagram where App renders NavBar (stays live) and ErrorBoundary; if ChartWidget throws during render, ErrorBoundary catches it and renders FallbackPanel + Retry. [src:react-error-boundary]
```

![Component tree diagram where App renders NavBar (stays live) and ErrorBoundary; if ChartWidget throws during render, ErrorBoundary catches it and renders FallbackPanel + Retry.](./assets/diagrams/error-boundaries-and-lazy-ui-picture-1.svg)

## Why it works

Wrapping only the root `<App />` in a single Error Boundary or `<Suspense>` replaces the entire page whenever one chart crashes or one secondary tab loads; placing finer boundaries around independent routes and widgets confines a failure or loading placeholder to that panel while navigation and sibling content stay interactive. [src:react-error-boundary] [src:react-suspense]

## The rule

Wrap routes and fragile subtrees in Error Boundaries (or a tested wrapper like `react-error-boundary`) with a reset path, use `try`/`catch` inside event handlers, and place `<Suspense fallback={...}>` around every `React.lazy` component. [src:react-error-boundary] [src:react-lazy]

## How to do it

1. Implement the boundary as a class component with `static getDerivedStateFromError()` returning `{ hasError: true }`, `componentDidCatch(error, info)` forwarding diagnostics, and a reset callback (`this.setState({ hasError: false })` or changing the boundary's `key` prop from the parent) wired to a Retry button when re-rendering with updated inputs. [src:react-error-boundary]
2. Place a top-level Error Boundary around the whole app plus finer-grained boundaries around independent panels such as charts or sidebars. [src:react-error-boundary]
3. Wrap risky event-handler code inside `try { ... } catch (err) { setActionError(err.message); }` and render `actionError` inline in JSX, since direct throws inside `onClick` or `onSubmit` bypass surrounding Error Boundaries. [src:react-error-boundary]
4. Declare `const SettingsPage = lazy(() => import("./SettingsPage"))` at module top level (never inside another component) and render it inside `<Suspense fallback={<Loading />}>`. [src:react-lazy] [src:react-suspense]

## Worked example

```quarry-example
- id: react/routing-performance-and-tooling/error-boundaries-and-lazy-ui/boundary-state-machine
  title: Trace Error Boundary fallback and reset transitions
  code: |
    function createBoundaryState() {
      let state = { hasError: false, message: "" };
      return {
        renderChild(renderFn) {
          if (state.hasError) return `Fallback: ${state.message}`;
          try {
            return renderFn();
          } catch (err) {
            state = { hasError: true, message: err.message };
            return `Fallback: ${state.message}`;
          }
        },
        reset() {
          state = { hasError: false, message: "" };
        },
      };
    }

    const boundary = createBoundaryState();
    console.log(boundary.renderChild(() => { throw new Error("Bad chart data"); }));
    boundary.reset();
    console.log(boundary.renderChild(() => "<Chart points={12} />"));
  stdin: ""
  output: |
    Fallback: Bad chart data
    <Chart points={12} />
  text: When the child throws during synchronous render, the boundary transitions to fallback state and displays the fallback message; resetting the boundary clears `hasError` so the next render attempt runs the updated child. [src:react-error-boundary]
```

## Trace

```quarry-trace
caption: Identify which errors an Error Boundary catches vs ignores [src:react-error-boundary] [src:react-lazy]
columns:
- Where error is thrown
- Caught by Error Boundary?
- How to handle
rows:
- cells:
  - Inside child render body
  - "Yes"
  - Show Error Boundary fallback + log
  text: Synchronous render, lifecycle, and constructor exceptions propagate up to the nearest Error Boundary. [src:react-error-boundary]
- cells:
  - Inside onClick event handler
  - "No"
  - Use try/catch and setError state
  text: Direct throws in event handlers run outside React's render pass, so boundaries do not catch them. [src:react-error-boundary]
- cells:
  - Inside async setTimeout / fetch
  - "No"
  - Catch in timer callback / async flow
  text: Catch synchronous exceptions inside the timer callback and handle rejected fetch promises inside the async flow. [src:react-error-boundary]
- cells:
  - Inside React.lazy import() failure
  - "Yes"
  - Error Boundary around Suspense
  text: A rejected lazy chunk rethrows during render and is caught by the outer Error Boundary. [src:react-lazy] [src:react-error-boundary]
```

## The trap

An Error Boundary catches render, lifecycle, and constructor errors only in components below it in its child subtree, not errors thrown inside the Error Boundary's own render method or fallback UI; keep fallback markup minimal and place a top-level boundary above local boundaries so a failing local fallback does not unmount the whole tree. [src:react-error-boundary]

## Quick checks

```quarry-quick
- id: react/routing-performance-and-tooling/error-boundaries-and-lazy-ui/qc-event-handler-not-caught
  q: 'A form wrapped by an Error Boundary has two actions: Action A throws directly inside a plain `onClick` handler, while Action B throws inside a React 19 `useTransition` action. Which error reaches the enclosing Error Boundary, and how should the other error be handled?'
  a: The error routed from the React 19 `useTransition` action is caught by the enclosing Error Boundary, whereas the direct `onClick` throw is not caught and must be handled with `try`/`catch` and local error state.
  why: React 19 Error Boundaries catch subtree render, lifecycle, constructor, and `useTransition` action errors, while direct synchronous throws in plain event handlers run outside that path and require `try`/`catch`.
  cite: react-error-boundary
- id: react/routing-performance-and-tooling/error-boundaries-and-lazy-ui/qc-lazy-inside-component
  q: 'Compare two `<Suspense fallback={<Spinner />}>` scenarios: (1) a newly mounted `<Suspense>` boundary wraps a lazy `<AnalyticsPanel />` on its initial reveal, and (2) an already-revealed `<Suspense>` boundary showing `<OverviewTab />` switches to a suspending tab inside a React transition. What can React display in each boundary while pending?'
  a: In the newly mounted boundary's initial reveal, React displays `<Spinner />` until the import resolves; in the already-revealed boundary during a transition, React can keep `<OverviewTab />` visible instead of swapping back to `<Spinner />`.
  why: A newly mounted `<Suspense>` boundary has no revealed content to preserve and shows its fallback on initial reveal, whereas a transition allows an already-revealed boundary to retain existing UI while the next view suspends.
  cite: react-suspense
- id: react/routing-performance-and-tooling/error-boundaries-and-lazy-ui/qc-suspense-fallback
  q: A dashboard wraps `<App />` in a root `<Suspense fallback={<PageSpinner />}>` and also wraps an optional `<HeavyChart />` lazy panel in its own `<Suspense fallback={<ChartSkeleton />}>`. When the user first opens the chart panel while its chunk downloads, which fallback renders and what happens to the surrounding navigation?
  a: The nearest ancestor boundary renders `<ChartSkeleton />` inside the chart panel while the surrounding navigation stays visible, and React retries rendering `<HeavyChart />` once its import resolves.
  why: React walks up to the closest enclosing `<Suspense>` boundary for a suspended subtree, so a local boundary keeps the fallback confined to that panel instead of replacing the entire page with `<PageSpinner />`.
  cite: react-suspense
```
