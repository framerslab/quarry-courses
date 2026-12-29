---
id: f0a9fcd0-0ecd-5438-8997-cbbf573e0f44
slug: overview
title: Routing, performance, and tooling
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: react/routing-performance-and-tooling
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - client-routing-and-url-state
  - accessible-ui-and-aria-roles
  - error-boundaries-and-lazy-ui
  - profiling-memoization-and-tests
  - vite-devtools-and-typescript
---

# Routing, performance, and tooling

## The story

Build multi-view SPAs with client-side routing and URL state, enforce keyboard and ARIA accessibility, isolate crashes with Error Boundaries and Suspense, profile memoization with Testing Library checks, and ship typed React apps with Vite and DevTools.

## Vocabulary

```quarry-vocab
- id: react/routing-performance-and-tooling/vocab/client-side-routing
  term: Client-side routing
  plain: Synchronizing UI views with the browser URL via the History API so navigating swaps React subtrees without full document reloads.
- id: react/routing-performance-and-tooling/vocab/aria
  term: ARIA
  plain: Accessible Rich Internet Applications attributes that expose widget roles, states, and live announcements to assistive technologies when native HTML is insufficient.
- id: react/routing-performance-and-tooling/vocab/error-boundary
  term: Error Boundary
  plain: A React class component defining getDerivedStateFromError and componentDidCatch that catches render errors in its subtree and displays a fallback UI.
- id: react/routing-performance-and-tooling/vocab/memoization
  term: Memoization
  plain: Caching a computed value (useMemo), function reference (useCallback), or rendered component (React.memo) across renders while dependencies stay equal.
- id: react/routing-performance-and-tooling/vocab/code-splitting
  term: Code splitting
  plain: Splitting a bundle into smaller on-demand chunks with dynamic import() and React.lazy so users download code only for the routes they visit.
```
