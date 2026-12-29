---
id: "33c2631f-5e0a-53d7-9d5b-a13a88699787"
slug: components-props-and-purity
title: Components, props, and purity
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: react/components-jsx-and-rendering/components-props-and-purity
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: react-first-component
    publisher: Meta / React Core Team
    title: 'React Docs: Your First Component'
    url: https://react.dev/learn/your-first-component
    accessed: "2026-12-09"
  - id: react-props
    publisher: Meta / React Core Team
    title: 'React Docs: Passing Props to a Component'
    url: https://react.dev/learn/passing-props-to-a-component
    accessed: "2026-12-09"
  - id: react-purity
    publisher: Meta / React Core Team
    title: 'React Docs: Keeping Components Pure'
    url: https://react.dev/learn/keeping-components-pure
    accessed: "2026-12-09"
  - id: react-rules
    publisher: Meta / React Core Team
    title: 'React Reference: Rules of React'
    url: https://react.dev/reference/rules
    accessed: "2026-12-09"
---

# Components, props, and purity

## In plain words

A React component is an ordinary JavaScript function whose name starts with a capital letter so JSX distinguishes `<UserCard />` from a built-in lowercase HTML tag like `<div>`. A parent configures a child by passing a single `props` object, usually destructured right in the parameter list (`function Badge({ label, tone = "info" })`) with JavaScript default values for omitted or `undefined` props. [src:react-first-component] [src:react-props]

Data in React flows strictly downward from parent to child, and props are read-only snapshots for that render. When a parent nests JSX inside a component's opening and closing tags (`<Panel title="Notes"><p>Draft</p></Panel>`), React places that nested content into `props.children`. Using `children` or named element props lets container components wrap arbitrary layouts without knowing their inner structure ahead of time. [src:react-props]

React assumes every component render is pure: given the same inputs (`props`, `state`, and `context`), calling the function must return the same JSX and must never mutate pre-existing objects, arrays, or module-level variables. In development, `<StrictMode>` invokes component functions twice on each render so a developer can observe duplicate items or unexpected value changes when a component mutates outer variables or input props during render. [src:react-purity] [src:react-rules]

## Picture

```quarry-visual
caption: Props flow down from parent to child, and children slots compose nested panels. [src:react-props]
alt: Top-down component tree showing App passing title and user props into Panel and ProfileCard, with Panel rendering its nested children slot containing StatusBadge. [src:react-props]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        A[App] -->|props: title| P[Panel]
        A -->|props: user| C[ProfileCard]
        P -->|children slot| B[StatusBadge]
        C -->|props: role| R[RoleTag]
    title: Component tree and props flow
  alt: 'Top-down component hierarchy: App passes title to Panel and user to ProfileCard; Panel renders StatusBadge through its children slot, and ProfileCard passes role to RoleTag. [src:react-props]'
```

![Top-down component hierarchy: App passes title to Panel and user to ProfileCard; Panel renders StatusBadge through its children slot, and ProfileCard passes role to RoleTag.](./assets/diagrams/components-props-and-purity-picture-1.svg)

## Why it works

Pure components with read-only props return the same JSX for the same inputs: you can call a component in isolation, compose generic layout wrappers via `children`, and let React re-run or discard an interrupted render without mutating shared state or producing duplicate side effects. [src:react-purity]

## The rule

Check three boundaries when writing a component: use a capitalized JSX tag for a custom component so JSX compiles it as a component reference rather than a host tag string, pass caller-supplied layout through `children` or named JSX props, and keep render pure (render may read props and other inputs directly and mutate objects or arrays created during that render, but must never mutate existing props or outer variables). [src:react-first-component] [src:react-props] [src:react-purity]

## How to do it

1. Name components in PascalCase (`ProfileCard`) and define each component at module top level, never nested inside another component's body. [src:react-first-component] [src:react-rules]
2. Destructure props with defaults in the function signature (`function Avatar({ name, size = 40 })`). [src:react-props]
3. Accept `children` in wrapper components (`Card`, `Dialog`, `Layout`) and place `{children}` in their returned JSX so callers pass arbitrary nested markup between the opening and closing tags. [src:react-props]
4. Keep render calculations local: create fresh local arrays or objects inside the render function instead of mutating module-scope state or incoming props. [src:react-purity]

## Worked example

```quarry-example
- id: react/components-jsx-and-rendering/components-props-and-purity/pure-composition
  title: Compose pure components through nested elements and props.children
  code: |
    function createElement(type, props, ...children) {
      return { type, props: { ...props, children } };
    }

    function renderTree(node) {
      if (typeof node === "string") return node;
      if (typeof node.type === "function") return renderTree(node.type(node.props));
      const cls = node.props.className ? ` class="${node.props.className}"` : "";
      const inner = node.props.children.map(renderTree).join("");
      return `<${node.type}${cls}>${inner}</${node.type}>`;
    }

    function Badge({ label, tone = "neutral" }) {
      return createElement("span", { className: `badge-${tone}` }, label);
    }

    function Panel({ title, children }) {
      return createElement("section", null, createElement("h2", null, title), ...children);
    }

    // JSX: <Panel title="Build"><Badge label="Passing" tone="ok" /></Panel>
    const tree = createElement(
      Panel,
      { title: "Build" },
      createElement(Badge, { label: "Passing", tone: "ok" })
    );
    const first = renderTree(tree);
    const second = renderTree(tree);
    console.log(first === second);
    console.log(first);
  stdin: ""
  output: |
    true
    <section><h2>Build</h2><span class="badge-ok">Passing</span></section>
  text: Nesting `<Badge />` inside `<Panel>` passes the child element through `props.children` (modeled here with a minimal `createElement` and `renderTree`). Both `Panel` and `Badge` return element objects solely from their props without touching outer variables, so rendering the composed tree twice yields identical output. [src:react-props] [src:react-purity]
```

## Trace

```quarry-trace
caption: Trace pure vs impure render under React StrictMode double invocation [src:react-purity]
columns:
- Component design
- "1st render call"
- "2nd StrictMode call"
- Result
rows:
- cells:
  - 'Pure: props.count + 1 (count = 1)'
  - Returns 2
  - Returns 2
  - Same output
  text: When props.count is 1, both calls return 2; the result stays the same when the input stays the same. [src:react-purity]
- cells:
  - 'Impure: globalHits += 1 (starts at 0)'
  - Computes 1
  - Computes 2
  - Off-by-one drift
  text: Mutating an outer module variable starting at 0 makes the initial call compute 1 and the development replay compute 2; React discards the initial call's output in this trace, so the rendered value becomes 2. [src:react-purity]
- cells:
  - 'Impure: props.items.push(x) (starts with 3 items)'
  - Length 4
  - Length 5
  - Duplicate item bug
  text: Mutating a 3-item prop array directly grows it to 4 and then 5 across repeated calls and modifies the parent's array. [src:react-purity]
```

## The trap

Defining one component function inside another (`function Parent() { function Child() { ... } return <Child />; }`) creates a brand-new `Child` function identity on every render of `Parent`, forcing React to unmount and remount `Child` and wipe all of its internal state and DOM focus on every update. Always declare components at module scope. [src:react-first-component] [src:react-rules]

## Quick checks

```quarry-quick
- id: react/components-jsx-and-rendering/components-props-and-purity/qc-lowercase-component
  q: What happens if you name a component `function card() { ... }` and render `<card />` in JSX?
  a: React treats `<card />` as an unknown lowercase HTML tag instead of calling your JavaScript function.
  why: JSX compiles lowercase tag names to string types like "card" for host DOM elements, and only passes capitalized identifiers as function references.
  cite: react-first-component
- id: react/components-jsx-and-rendering/components-props-and-purity/qc-strictmode-mutation
  q: A component declares `function Badge({ label, tone = "info" })`. What value does `tone` receive when rendered as `<Badge label="Beta" tone={undefined} />` versus `<Badge label="Beta" tone={null} />`?
  a: Passing `tone={undefined}` (or omitting `tone`) applies the default value `"info"`, whereas passing `tone={null}` sets `tone` to `null`.
  why: Destructured parameter defaults in JavaScript trigger only when a property is omitted or `undefined`, not when the caller explicitly passes `null`.
  cite: react-props
- id: react/components-jsx-and-rendering/components-props-and-purity/qc-nested-definition
  q: A `<ScoreList scores={scores} />` component needs to display scores sorted from highest to lowest, and calling `scores.sort((a, b) => b - a)` mutates the prop array. How should the component produce the sorted list during render instead?
  a: Create a fresh local copy before sorting, such as `[...scores].sort((a, b) => b - a)`, and render that new array.
  why: Props are read-only snapshots for that render; copying into a local array inside the render function keeps the parent's array unchanged across repeated renders.
  cite: react-purity
```
