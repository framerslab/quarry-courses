---
id: e77bd8c0-51d2-57aa-933c-bc87a8cc8872
slug: conditional-ui-lists-and-keys
title: Conditional UI, lists, and keys
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: react/components-jsx-and-rendering/conditional-ui-lists-and-keys
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: react-conditional
    publisher: Meta / React Core Team
    title: 'React Docs: Conditional Rendering'
    url: https://react.dev/learn/conditional-rendering
    accessed: "2026-12-09"
  - id: react-lists
    publisher: Meta / React Core Team
    title: 'React Docs: Rendering Lists'
    url: https://react.dev/learn/rendering-lists
    accessed: "2026-12-09"
  - id: react-state-position
    publisher: Meta / React Core Team
    title: 'React Docs: Preserving and Resetting State'
    url: https://react.dev/learn/preserving-and-resetting-state
    accessed: "2026-12-09"
---

# Conditional UI, lists, and keys

## In plain words

Components vary their output based on props and state using standard JavaScript control flow: early `if` returns for empty or loading states, ternary expressions (`isOpen ? <Menu /> : null`) for two-branch choices, and logical `&&` (`hasError && <Alert />`) for optional elements. React renders nothing for `false`, `null`, `undefined`, and `true`, while numbers like `0` do render as visible text. [src:react-conditional]

To render a collection of records, transform the data array into an array of JSX elements with `.filter()` and `.map()`. Every top-level element returned inside `.map()` must carry a `key` prop that uniquely and stably identifies that data record among its siblings (such as a database ID or stable slug). React uses keys during reconciliation to match elements across renders so moving, inserting, or deleting a row preserves the identity, internal state, and DOM focus of items that remain in the list. [src:react-lists] [src:react-state-position]

Keys belong on the outermost JSX element returned by the `.map()` callback, not on an inner child; when a mapped item returns sibling elements without adding an extra DOM wrapper node, use `<Fragment key={item.id}>` because short `<>...</>` syntax cannot take a `key`. React never forwards `key` inside `props` (pass a separate prop like `id={item.id}` if the child needs the value). Avoid array indexes or `Math.random()` as keys on any list that can reorder, filter, or insert items: index keys bind state to the slot position rather than the item, and random keys change across renders so React unmounts and recreates nodes when keys do not match. [src:react-lists]

## Picture

```quarry-visual
caption: Conditional rendering chooses between early returns, ternaries, and boolean && expressions depending on how many UI branches exist. [src:react-conditional]
alt: 'Comparison table of three conditional rendering expressions showing Expression, React renders, and Use for: early if return (Guard JSX, Loading or empty), ternary a ? <X/> : <Y/> (Chosen branch, Two UI branches), and boolean ok && <Alert/> (Alert or none, Optional UI). [src:react-conditional]'
drawing:
  kind: value_rows
  params:
    headings:
    - Expression
    - React renders
    - Use for
    rows:
    - - if (...) return
      - Guard JSX
      - Loading / empty
    - - 'a ? <X/> : <Y/>'
      - Chosen branch
      - Two UI branches
    - - ok && <Alert/>
      - Alert or none
      - Optional UI
    focus:
    - 1
    - 2
    - 3
  alt: Three-column table comparing early if returns, ternary expressions, and boolean && across what React renders and when to use each pattern. [src:react-conditional]
```

![Three-column table comparing early if returns, ternary expressions, and boolean && across what React renders and when to use each pattern.](./assets/diagrams/conditional-ui-lists-and-keys-picture-1.svg)

## Why it works

Reconciliation matches elements by type and position by default; stable keys tell React which data record moved where so checkboxes, typed drafts, and animations stay attached to the right item instead of shifting down the list. [src:react-lists] [src:react-state-position]

## The rule

Use a boolean condition on the left side of `&&` (`items.length > 0 && ...`), so a true condition renders the right-hand expression and a false condition renders nothing; assign every mapped element in a dynamic or stateful list a stable unique `key` from the data itself, and never generate keys with `Math.random()` during render. [src:react-conditional] [src:react-lists]

## How to do it

1. Use early `if` returns before the main JSX for empty, loading, or guard states. [src:react-conditional]
2. Write `count > 0 && <Badge count={count} />` instead of `count && <Badge />` because JavaScript `&&` returns a falsy `0` and React renders numeric `0` as visible text. [src:react-conditional]
3. Avoid array index keys on lists that reorder, filter, insert, or hold item state; index keys are only viable when a list is static and its items never move or keep local state. [src:react-lists]

## Worked example

```quarry-example
- id: react/components-jsx-and-rendering/conditional-ui-lists-and-keys/filter-map-keys
  title: Conditionally render a list with key on each outermost mapped element
  code: |
    function createElement(type, props, ...children) {
      const { key = null, ...rest } = props ?? {};
      return { type, key, props: { ...rest, children } };
    }

    function buildPendingList(items) {
      const pending = items.filter((t) => !t.done);
      if (pending.length === 0) return null;
      // JSX: <ul>{pending.map((t) => <li key={t.id}>{t.title}</li>)}</ul>
      return createElement("ul", null, ...pending.map((t) => createElement("li", { key: t.id }, t.title)));
    }

    function formatList(el) {
      if (!el) return "null";
      return `${el.type} ${JSON.stringify(el.props.children.map((c) => `${c.type}[key=${c.key}]:${c.props.children[0]}`))}`;
    }

    const tasks = [
      { id: "t-10", title: "Audit keys", done: false },
      { id: "t-11", title: "Ship build", done: true },
      { id: "t-12", title: "Write tests", done: false },
    ];

    console.log(formatList(buildPendingList(tasks)));
    console.log(formatList(buildPendingList(tasks.filter((t) => t.done))));
  stdin: ""
  output: |
    ul ["li[key=t-10]:Audit keys","li[key=t-12]:Write tests"]
    null
  text: 'Filtering keeps unfinished tasks, the early `if (pending.length === 0) return null;` guard handles the empty state before rendering the list, and `.map()` attaches `key: t.id` to each outermost `<li>` element object (keeping `key` separate from `props`, as React does). [src:react-conditional] [src:react-lists]'
```

## Trace

```quarry-trace
caption: Compare stable keys vs index keys when prepending an item to a stateful list [src:react-lists] [src:react-state-position]
columns:
- Key strategy
- Before prepend
- After prepend Z
- Where A's input state goes
rows:
- cells:
  - key={item.id}
  - '[key=a: A, key=b: B]'
  - '[key=z: Z, key=a: A, key=b: B]'
  - Stays on item A
  text: React matches key="a" across renders, reuses A's instance, and mounts a fresh node for Z. [src:react-lists] [src:react-state-position]
- cells:
  - key={index}
  - '[key=0: A, key=1: B]'
  - '[key=0: Z, key=1: A, key=2: B]'
  - Stuck on item Z (slot 0)
  text: React sees key=0 stayed in place, so Z inherits A's old state while A inherits B's state. [src:react-lists] [src:react-state-position]
- cells:
  - key={Math.random()}
  - '[key=0.1: A, key=0.2: B]'
  - '[key=0.8: Z, key=0.4: A, key=0.9: B]'
  - Lost when key changes
  text: In this update, A's key changes from 0.1 to 0.4, so React unmounts the old node and mounts a new one, losing A's state and focus. [src:react-lists]
```

## The trap

Using a non-unique data field (such as `item.status` or `item.category`) as `key` produces duplicate keys among sibling elements, causing React to collide and mismatch rows during reconciliation. Keys must be unique among siblings in the same list (though separate lists may reuse the same IDs). [src:react-lists]

## Quick checks

```quarry-quick
- id: react/components-jsx-and-rendering/conditional-ui-lists-and-keys/qc-zero-and
  q: A component renders a fixed 3-step footer link list that never reorders, filters, inserts, or holds item state, and a separate filterable comment list where each row holds a typed draft reply. Which list can use array indexes as keys, and why cannot the other?
  a: Only the static footer link list can use array index keys; the filterable comment list must use a stable comment ID so filtering does not shift a typed draft reply onto a different comment.
  why: Index keys bind element identity to slot position. A static, stateless list never shifts slots, whereas filtering a stateful list changes which item occupies each index.
  cite: react-lists
- id: react/components-jsx-and-rendering/conditional-ui-lists-and-keys/qc-index-key-prepend
  q: A product card must render `<InStockBadge />` when `count > 0` and `<SoldOutBadge />` when `count` is `0`. Why does `count > 0 && <InStockBadge />` not cover both cases, and what JSX expression handles both branches inline?
  a: 'Logical `&&` renders either its right-hand element or nothing; use a ternary expression: `count > 0 ? <InStockBadge /> : <SoldOutBadge />`.'
  why: A ternary expression selects between two rendered branches inline, whereas logical `&&` only toggles a single optional branch.
  cite: react-conditional
- id: react/components-jsx-and-rendering/conditional-ui-lists-and-keys/qc-key-in-props
  q: In `items.map((item) => (<Fragment><dt>{item.term}</dt><dd key={item.id}>{item.def}</dd></Fragment>))`, why does React warn about a missing key, and how do you fix it?
  a: 'Move `key={item.id}` onto the outermost element returned by `.map()`: `<Fragment key={item.id}>`.'
  why: React checks keys on the top-level element returned directly by the `.map()` callback, not on nested children; explicit `<Fragment key={...}>` is required because `<>...</>` cannot take a key.
  cite: react-lists
```
