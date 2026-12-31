---
id: "02755929-59f5-54b9-8055-92a4732c6d80"
slug: lifting-state-and-derived-values
title: Lifting state and derived values
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: react/state-events-and-forms/lifting-state-and-derived-values
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: react-sharing-state
    publisher: Meta / React Core Team
    title: 'React Docs: Sharing State Between Components'
    url: https://react.dev/learn/sharing-state-between-components
    accessed: "2026-12-09"
  - id: react-state-structure
    publisher: Meta / React Core Team
    title: 'React Docs: Choosing the State Structure'
    url: https://react.dev/learn/choosing-the-state-structure
    accessed: "2026-12-09"
  - id: react-state-position
    publisher: Meta / React Core Team
    title: 'React Docs: Preserving and Resetting State'
    url: https://react.dev/learn/preserving-and-resetting-state
    accessed: "2026-12-09"
  - id: react-no-effect
    publisher: React (a Series of LF Projects, LLC)
    title: 'React Docs: You Might Not Need an Effect'
    url: https://react.dev/learn/you-might-not-need-an-effect#resetting-all-state-when-a-prop-changes
    accessed: "2026-12-23"
    license: CC BY 4.0
    section: Resetting all state when a prop changes
---

# Lifting state and derived values

## In plain words

When two sibling components need to stay synchronized, such as a search input and a filtered results table or two accordion panels where only one stays open at a time, remove the independent state from both children and lift a single source of truth into their closest common parent. The parent passes the state down as props and passes event callbacks down so children can request changes upward. [src:react-sharing-state]

Before calling `useState`, apply three minimalism checks to keep state structure clean: do not mirror a prop into state unless you want to ignore its later updates (`const [color, setColor] = useState(props.color)` freezes them out), never store values you can calculate directly from existing props or state during render (such as `fullName`, `filteredItems`, or `cartTotal`), and never duplicate an entire item object when storing its `selectedId` lets you look up the live record from the list. [src:react-state-structure]

When you intentionally want a child component to reset all of its internal state when a parent selection changes (for instance switching from editing User A to editing User B), pass `key={user.id}` on the child component. Changing `key` tells React to unmount the old component instance and mount a fresh one with clean initial state, removing the need for manual reset effects. [src:react-state-position] [src:react-no-effect]

## Picture

```quarry-visual
caption: Lifting shared state to the closest common parent keeps sibling panels in sync from one source. [src:react-sharing-state]
alt: 'Top-down flowchart showing CatalogPage owning query state with a down arrow labeled props: query to SearchBar, a return arrow labeled callback up from SearchBar to CatalogPage, and a down arrow labeled derived list from CatalogPage to ProductGrid. [src:react-sharing-state]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        P[CatalogPage: query] -->|props: query| S[SearchBar]
        S -->|callback up| P
        P -->|derived list| G[ProductGrid]
    title: Lifting shared state up
  alt: 'Diagram showing CatalogPage owning query state, with a down arrow labeled props: query to SearchBar, a return arrow labeled callback up to CatalogPage, and a down arrow labeled derived list to ProductGrid. [src:react-sharing-state]'
```

![Diagram showing CatalogPage owning query state, with a down arrow labeled props: query to SearchBar, a return arrow labeled callback up to CatalogPage, and a down arrow labeled derived list to ProductGrid.](./assets/diagrams/lifting-state-and-derived-values-picture-1.svg)

## Why it works

Keeping one canonical source of truth means the component recomputes derived views such as filtered items, counts, totals, and the selected item directly from the current list and `selectedId` on each render, instead of storing duplicated copies that require separate state updates. [src:react-state-structure]

## The rule

Lift shared state to the lowest common ancestor, compute derived values during render instead of duplicating them in `useState`, store IDs instead of copied objects, and reset a subtree with `key` when switching entities. [src:react-sharing-state] [src:react-state-structure] [src:react-state-position]

## How to do it

1. Identify the minimal independent pieces of state that cannot be computed from anything else. [src:react-state-structure]
2. Move state needed by siblings into their closest shared parent and pass `value` + `onChange` props down. [src:react-sharing-state]
3. Derive filtered lists, totals, counts, and formatted strings with plain `const` expressions inside the render body. [src:react-state-structure]
4. Store `selectedId` in state and derive `const selected = items.find((x) => x.id === selectedId)` so edits to `items` appear immediately. [src:react-state-structure]

## Worked example

```quarry-example
- id: react/state-events-and-forms/lifting-state-and-derived-values/single-source-derived
  title: Derive filtered rows and selected record from minimal state
  code: |
    const items = [
      { id: "p1", name: "Oak Desk", price: 420 },
      { id: "p2", name: "Task Lamp", price: 65 },
      { id: "p3", name: "Oak Shelf", price: 180 },
    ];

    // Minimal lifted state: only query and selectedId.
    const query = "oak";
    const selectedId = "p3";

    // Derived during render: never duplicated in useState.
    const visible = items.filter((it) =>
      it.name.toLowerCase().includes(query.trim().toLowerCase())
    );
    const selected = items.find((it) => it.id === selectedId) ?? null;
    const total = visible.reduce((sum, it) => sum + it.price, 0);

    console.log({ visibleCount: visible.length, selectedName: selected?.name, total });
  stdin: ""
  output: |
    { visibleCount: 2, selectedName: 'Oak Shelf', total: 600 }
  text: This script evaluates the derived values once for the shown constants; inside a React component, computing `visible`, `selected`, and `total` during render refreshes them on each render whenever `items`, `query`, or `selectedId` changes. [src:react-state-structure]
```

## Trace

```quarry-trace
caption: Contrast duplicated state against derived state when an item price changes with query held at "oak" [src:react-state-structure]
columns:
- State model
- Update p3 price 180 -> 200
- Displayed total
- Selected detail price
rows:
- cells:
  - 'Duplicated: items + query ("oak") + total + selectedObj'
  - Updates items only
  - Stale 600
  - Stale 180
  text: Forgetting to synchronize all three state variables causes conflicting numbers on screen. [src:react-state-structure]
- cells:
  - 'Minimal: items + query ("oak") + selectedId'
  - Updates items once
  - Derived 620
  - Derived 200
  text: On each render, the filtered total is derived from items and query "oak" (rising by 20 from 600 to 620), and the selected item is looked up in items by selectedId (giving the updated price 200). [src:react-state-structure]
```

## The trap

Copying a prop into state (`const [draft, setDraft] = useState(props.initialTitle)`) ignores all future changes to `props.initialTitle` because `useState` uses its argument only on the initial mount. Either derive from the prop directly, lift the draft up, or pass a changing `key={doc.id}` to remount the editor cleanly for a new document. [src:react-state-structure] [src:react-state-position]

## Quick checks

```quarry-quick
- id: react/state-events-and-forms/lifting-state-and-derived-values/qc-prop-mirror
  q: A `<StatusBanner level={level} />` initializes `const [badgeLevel, setBadgeLevel] = useState(level)` and renders `badgeLevel`. When the parent changes `level` from `"info"` to `"error"`, `<StatusBanner>` keeps displaying `"info"`. Why, and how do you fix it?
  a: The `useState(level)` initializer is used only on initial mount, so later `level` prop changes do not update `badgeLevel`; remove the redundant `useState` hook and render the `level` prop directly.
  why: Reading the prop during render leaves one source of truth, so no second copy has to be kept in step with the parent.
  cite: react-state-structure
- id: react/state-events-and-forms/lifting-state-and-derived-values/qc-derived-vs-state
  q: A task tracker stores `tasks` in `useState` and also tracks `remainingCount` in a second `useState`. After a teammate adds a `completeTask` handler that marks a task done in `tasks` without updating `remainingCount`, the badge displays the wrong count. How do you compute `remainingCount` so it stays in sync with `tasks`?
  a: Remove the `remainingCount` `useState` hook and derive it during render directly from `tasks` (for example, `const remainingCount = tasks.filter((t) => !t.done).length`).
  why: Any value computable from existing state during render recalculates automatically on every `tasks` update without requiring every event handler to keep a second state variable synchronized.
  cite: react-state-structure
- id: react/state-events-and-forms/lifting-state-and-derived-values/qc-key-reset
  q: How can a parent reset all internal draft state of `<MessageComposer recipient={user} />` whenever `user.id` changes, without writing an Effect?
  a: Pass key={user.id} to <MessageComposer key={user.id} recipient={user} />.
  why: Changing key causes React to treat the composer as a new component instance, cleanly resetting its internal state.
  cite: react-state-position
```
