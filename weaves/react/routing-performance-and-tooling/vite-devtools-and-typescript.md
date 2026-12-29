---
id: "044f2f7e-e676-5db7-9307-0b91c3767973"
slug: vite-devtools-and-typescript
title: Vite, DevTools, and TypeScript
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: react/routing-performance-and-tooling/vite-devtools-and-typescript
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: vite-guide
    publisher: Vite Team
    title: 'Vite Guide: Getting Started, HMR, Env Variables, and Building for Production'
    url: https://vite.dev/guide/env-and-mode.html
    accessed: "2026-12-09"
  - id: react-devtools
    publisher: Meta / React Core Team
    title: 'React Docs: React Developer Tools'
    url: https://react.dev/learn/react-developer-tools
    accessed: "2026-12-09"
  - id: react-typescript
    publisher: Meta / React Core Team
    title: 'React Docs: Using TypeScript'
    url: https://react.dev/learn/typescript
    accessed: "2026-12-09"
  - id: ts-jsx
    publisher: Microsoft TypeScript Team
    title: 'TypeScript Handbook: JSX'
    url: https://www.typescriptlang.org/docs/handbook/jsx.html
    accessed: "2026-12-09"
---

# Vite, DevTools, and TypeScript

## In plain words

Modern client-side React projects use Vite for development and production builds: in development, Vite serves native ES modules directly with Hot Module Replacement (HMR) via Fast Refresh (preserving component state while you edit JSX), and for production `vite build` bundles, tree-shakes, minifies, and splits dynamic `import()` chunks into separate hashed files. By default, Vite exposes built-in client env fields (such as `MODE` and `DEV`) plus environment variables matching its configurable `VITE_` prefix via `import.meta.env`, which inlines those values into client JavaScript. [src:vite-guide]

React DevTools adds two browser inspector tabs: the Components tab displays live props, hook values, Context providers, and component owners for any selected component in the tree, while the Profiler tab records commit flamegraphs and highlights why each component re-rendered (props changed, state changed, hook changed, or parent rendered). To inspect bundle composition instead of runtime renders, read Vite's production build output to see which modules land in each generated chunk. [src:react-devtools] [src:vite-guide]

Pairing React with TypeScript (`.tsx` files) checks prop shapes, required callbacks, and DOM event accesses during compilation (note that Vite transpiles TypeScript without running type-checking by default, so teams run `tsc --noEmit` alongside `vite build`). Define explicit prop interfaces (`interface ButtonProps { label: string; onSelect: (id: string) => void; children?: React.ReactNode }`), type DOM events with React's generic event types (`React.ChangeEvent<HTMLInputElement>`, `React.FormEvent<HTMLFormElement>`), and supply type parameters on hooks whenever TypeScript cannot infer a union from the initial value (`useState<User | null>(null)` and `useRef<HTMLInputElement>(null)`). [src:react-typescript] [src:ts-jsx] [src:vite-guide]

## Picture

```quarry-visual
caption: 'Illustrative initial bundle sizes across three setups: 240 KB before splitting, 85 KB after lazy-loading routes, and 60 KB after also lazy-loading the chart widget. [src:vite-guide]'
alt: 'Illustrative bar chart showing initial JS bundle sizes in KB across three setups: Single bundle is 240 KB, Lazy routes is 85 KB, and Lazy + charts is 60 KB. [src:vite-guide]'
drawing:
  kind: vega_lite
  params:
    spec:
      title: Illustrative initial JS bundle (KB)
      data:
        values:
        - setup: Single bundle
          kb: 240
        - setup: Lazy routes
          kb: 85
        - setup: Lazy + charts
          kb: 60
      mark: bar
      encoding:
        x:
          field: setup
          type: nominal
          sort: null
          title: Bundle setup
        "y":
          field: kb
          type: quantitative
          title: Initial KB
  alt: 'Illustrative bar chart comparing initial JavaScript bundle sizes in kilobytes across three setups: Single bundle 240 KB, Lazy routes 85 KB, and Lazy plus charts 60 KB. [src:vite-guide]'
```

![Illustrative bar chart comparing initial JavaScript bundle sizes in kilobytes across three setups: Single bundle 240 KB, Lazy routes 85 KB, and Lazy plus charts 60 KB.](./assets/diagrams/vite-devtools-and-typescript-picture-1.svg)

## Why it works

Each tool catches a different class of defect: `tsc --noEmit` catches prop, ref, and event type mismatches before bundling (which Vite's transpiler skips by default), Vite's production build report exposes oversized initial chunks, and React DevTools surfaces runtime prop snapshots and commit re-render triggers that static checks cannot see. [src:vite-guide] [src:react-devtools] [src:react-typescript]

## The rule

Never place secrets in `VITE_*` client env vars, inspect live props and commit flamegraphs in React DevTools, type component props with `React.ReactNode` for `children`, and annotate nullable `useState<T | null>(null)` and DOM `useRef<HTMLElement>(null)` explicitly. [src:vite-guide] [src:react-typescript]

## How to do it

1. Scaffold and build React apps with Vite (`npm create vite@latest`), putting public build-time config under `VITE_` env keys and keeping private keys on the server. [src:vite-guide]
2. Enable "Record why each component rendered" in React DevTools Profiler to trace commits back to their changing prop, state, or hook. [src:react-devtools]
3. Type component props as plain `interface` or `type` definitions, using `React.ReactNode` for `children` and specific React event types (`React.ChangeEvent<HTMLInputElement>`) for handlers, and run `tsc --noEmit` to type-check `.tsx` files. [src:react-typescript] [src:ts-jsx]
4. Model `useReducer` actions as a TypeScript discriminated union (for example, `type Action = { type: "added"; id: string } | { type: "cleared" }`) so each `switch (action.type)` branch narrows its payload automatically, and supply explicit hook generics whenever an initial value cannot express the full union type. [src:react-typescript]

## Worked example

```quarry-example
- id: react/routing-performance-and-tooling/vite-devtools-and-typescript/typed-props-contract
  title: Model Vite's default VITE_ prefix filter on environment variables
  code: |
    function filterPublicEnv(allEnv) {
      return Object.fromEntries(
        Object.entries(allEnv).filter(([key]) => key.startsWith("VITE_"))
      );
    }

    const exposed = filterPublicEnv({
      VITE_API_URL: "https://api.example.com",
      DATABASE_SECRET: "hidden-on-server",
    });
    console.log(exposed);
  stdin: ""
  output: |
    { VITE_API_URL: 'https://api.example.com' }
  text: This JavaScript snippet runs in Node.js to illustrate Vite's default `VITE_` prefix filter (Vite also exposes built-in fields such as `MODE` and `DEV` and supports a configurable prefix). Because any key exposed via `import.meta.env` is inlined into the browser bundle, private credentials belong on the server. [src:vite-guide]
```

## Trace

```quarry-trace
caption: Map common React TypeScript patterns to their exact type annotations [src:react-typescript] [src:ts-jsx]
columns:
- React construct
- TypeScript annotation
- What it catches
rows:
- cells:
  - children prop
  - 'children?: React.ReactNode'
  - Accepts JSX, strings, numbers, fragments, or null
  text: Accepts any renderable React child instead of overly narrow JSX.Element types that reject strings or arrays. [src:react-typescript] [src:ts-jsx]
- cells:
  - Input onChange handler
  - '(e: React.ChangeEvent<HTMLInputElement>) => void'
  - Types e.target.value as string
  text: Matches an HTMLInputElement change event rather than a generic div event. [src:react-typescript]
- cells:
  - Nullable state
  - useState<User | null>(null)
  - Allows setting a User later while requiring null checks
  text: Without the union generic, TypeScript infers type null only from the initial value null. [src:react-typescript]
- cells:
  - DOM input ref
  - useRef<HTMLInputElement>(null)
  - Exposes HTMLInputElement methods with null checks
  text: Types inputRef.current as HTMLInputElement | null so callers check for null and attach the ref to an input element. [src:react-typescript]
```

## The trap

Defining a public client setting in `.env` without the `VITE_` prefix (such as `API_URL` instead of `VITE_API_URL`) leaves `import.meta.env.API_URL` as `undefined` in browser code because Vite exposes only built-in fields (`MODE`, `DEV`) and keys matching its configured prefix. [src:vite-guide]

## Quick checks

```quarry-quick
- id: react/routing-performance-and-tooling/vite-devtools-and-typescript/qc-usestate-null-ts
  q: 'In TypeScript, a `<Card>` component types its prop as `children: JSX.Element`, and a caller writes `<Card>Saved</Card>`. Why does TypeScript reject this, and what prop type fixes it?'
  a: 'JSX.Element accepts only a single React element, not plain strings, numbers, arrays, or null; type the prop as children?: React.ReactNode instead.'
  why: React.ReactNode includes every value React can render as children (elements, strings, numbers, fragments, arrays, booleans, and null).
  cite: react-typescript
- id: react/routing-performance-and-tooling/vite-devtools-and-typescript/qc-vite-secret-env
  q: A Vite project's `.env` defines `VITE_PUBLIC_API=https://api.example.com` and `API_TOKEN=secret123`. Under Vite's default environment configuration, what does client code receive for `import.meta.env.VITE_PUBLIC_API`, `import.meta.env.API_TOKEN`, and `import.meta.env.DEV`?
  a: '`import.meta.env.VITE_PUBLIC_API` resolves to `"https://api.example.com"` (inlined into the client bundle), `import.meta.env.DEV` is exposed as one of Vite''s built-in client env fields, and `import.meta.env.API_TOKEN` is `undefined` because it lacks the `VITE_` prefix.'
  why: By default, Vite exposes only built-in client env fields (such as `MODE` and `DEV`) and keys starting with `VITE_` via `import.meta.env`, omitting unprefixed server variables from client code.
  cite: vite-guide
- id: react/routing-performance-and-tooling/vite-devtools-and-typescript/qc-devtools-profiler
  q: While typing into a search input, a React DevTools Profiler flamegraph shows `<Sidebar />` re-rendering on every keystroke and reports the render reason as "Parent component rendered" (with no prop, state, or hook changes inside `<Sidebar />`). What does that Profiler diagnosis indicate?
  a: The Profiler attributes `<Sidebar />`'s re-render to its parent rendering (rather than `<Sidebar />`'s own state, props, or hooks), which points you to inspect the parent tree to locate which ancestor is re-rendering on each keystroke.
  why: Because the render reason "Parent component rendered" shows only that `<Sidebar />`'s parent rendered (not which ancestor owns the changing search state), you trace up the Components or Profiler tree to find the state owner before restructuring state or memoizing.
  cite: react-devtools
```
