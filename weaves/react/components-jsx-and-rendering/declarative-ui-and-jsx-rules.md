---
id: "8a376b28-2b54-5316-9287-f7c74743500b"
slug: declarative-ui-and-jsx-rules
title: Declarative UI and JSX rules
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: react/components-jsx-and-rendering/declarative-ui-and-jsx-rules
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: react-describe-ui
    publisher: Meta / React Core Team
    title: 'React Docs: Describing the UI'
    url: https://react.dev/learn/describing-the-ui
    accessed: "2026-12-09"
  - id: react-jsx
    publisher: Meta / React Core Team
    title: 'React Docs: Writing Markup with JSX'
    url: https://react.dev/learn/writing-markup-with-jsx
    accessed: "2026-12-09"
  - id: react-curly-braces
    publisher: Meta / React Core Team
    title: 'React Docs: JavaScript in JSX with Curly Braces'
    url: https://react.dev/learn/javascript-in-jsx-with-curly-braces
    accessed: "2026-12-09"
  - id: react-create-element
    publisher: Meta / React Core Team
    title: 'React API Reference: createElement'
    url: https://react.dev/reference/react/createElement
    accessed: "2026-12-09"
---

# Declarative UI and JSX rules

## In plain words

React models a user interface as a pure function of its current data: instead of imperatively mutating DOM nodes step by step with `document.createElement` and `.appendChild`, you declare what the tree should look like for the current state, and React computes and commits the needed browser DOM updates. [src:react-describe-ui] [src:react-jsx]

JSX is syntax sugar inside JavaScript, not a string template or raw HTML. A build compiler transforms each JSX tag such as `<button className="primary">Save</button>` into a JavaScript expression that returns a plain element object with `type` and `props`. Because a single JSX expression compiles to one JavaScript expression, adjacent JSX tags must share one wrapper element or a Fragment `<>...</>`, which groups sibling elements into one root expression without adding an extra DOM wrapper node (a component can also return `null` or an array of keyed elements). Every tag including void elements like `<img />` and `<input />` must close explicitly, and most React DOM props use camelCase names such as `className`, `htmlFor`, and `tabIndex`, while `aria-*` and `data-*` attributes retain their hyphens (`aria-label`, `data-id`). [src:react-jsx] [src:react-create-element]

Curly braces `{ ... }` switch from markup back into JavaScript expressions inside tag children or attribute values. You can place variables, property lookups, arithmetic, or function calls inside `{ ... }`, while statements such as `if` or `for` stay outside JSX. Text interpolated through `{userInput}` is inserted into the DOM as plain text without HTML parsing. [src:react-curly-braces]

## Picture

```quarry-visual
caption: JSX compiles to JavaScript that creates React elements when evaluated; React reconciles those elements and commits DOM changes. [src:react-jsx] [src:react-create-element]
alt: Horizontal flowchart showing JSX Markup compiled into JS Element Calls, evaluated into React Elements, and reconciled and committed into DOM Changes. [src:react-jsx] [src:react-create-element]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        A[JSX Markup] -->|Compile| B[JS Element Calls]
        B -->|Evaluate| C[React Elements]
        C -->|Reconcile and commit| D[DOM Changes]
    title: JSX to browser DOM pipeline
  alt: 'Flowchart from left to right: JSX Markup compiles to JS Element Calls, which evaluate to React Elements that React reconciles and commits into DOM Changes. [src:react-jsx] [src:react-create-element]'
```

![Flowchart from left to right: JSX Markup compiles to JS Element Calls, which evaluate to React Elements that React reconciles and commits into DOM Changes.](./assets/diagrams/declarative-ui-and-jsx-rules-picture-1.svg)

## Why it works

When a view has multiple visual states such as loading, empty, error, and populated, imperative DOM code must manage transitions between every pair of prior and next DOM shapes; describing the tree declaratively as a function of current data lets you write each state's markup once while React reconciles transitions between any two states. [src:react-describe-ui]

## The rule

Treat JSX as a compiled JavaScript expression rather than raw HTML: ensure each returned expression resolves to one root value, keep statements outside JSX, follow React DOM property naming rather than raw HTML attribute syntax, and pass a JavaScript expression inside ordinary JSX value interpolation braces (JSX also permits comment-only braces in children and spread attributes such as `{...props}`). [src:react-jsx] [src:react-curly-braces]

## How to do it

1. Choose a semantic wrapper element (`<section>`, `<ul>`) when sibling tags belong inside a container DOM node, or a Fragment (`<>...</>`) when returning sibling elements without adding an extra DOM wrapper. [src:react-jsx]
2. Compute multi-line control flow (`if`, `for`, or helper variables) above `return (...)`, then place only the resulting value expression inside `{ ... }` in JSX. [src:react-curly-braces]

## Worked example

```quarry-example
- id: react/components-jsx-and-rendering/declarative-ui-and-jsx-rules/jsx-element-shape
  title: Compare JSX syntax with the plain element object it creates
  code: |
    function createElement(type, props, ...children) {
      return { type, props: { ...props, children } };
    }

    // JSX: <label htmlFor="email" className="field">Email: {placeholder}</label>
    const placeholder = "ada@example.com";
    const element = createElement(
      "label",
      { htmlFor: "email", className: "field" },
      "Email: ",
      placeholder
    );
    console.log(element.type, element.props.htmlFor, element.props.children.join(""));
  stdin: ""
  output: |
    label email Email: ada@example.com
  text: Compiled JSX emits runtime calls that return React element objects carrying `type`, camelCase `props`, and evaluated `children`; this hand-written helper returns a simplified version of that shape. Passing `{placeholder}` evaluates the variable before the object is constructed. [src:react-jsx] [src:react-create-element]
```

## Trace

```quarry-trace
caption: Trace how a JSX tag maps into an element object and DOM attributes
columns:
- JSX piece
- Compiled prop / value
- Browser DOM result
rows:
- cells:
  - <label ...>
  - 'type: "label"'
  - Creates a <label> DOM node
  text: Lowercase JSX tags compile to string element types; label denotes a built-in HTML element, while lowercase tags can also denote SVG or custom elements. [src:react-jsx] [src:react-create-element]
- cells:
  - htmlFor="email"
  - props.htmlFor = "email"
  - Sets for="email" attribute
  text: React uses htmlFor to match the DOM property for the label's for attribute (JavaScript permits for as an object property name). [src:react-jsx]
- cells:
  - className="field"
  - props.className = "field"
  - Sets class="field" attribute
  text: Uses className to match the DOM element property and avoid the JS class keyword. [src:react-jsx]
- cells:
  - 'Email: {placeholder}'
  - 'children: ["Email: ", placeholder]'
  - Renders as plain text
  text: Compiles the expression into the children array and evaluates placeholder at runtime (producing "ada@example.com" when placeholder holds that string), inserting the string into the DOM as plain text without HTML parsing. [src:react-curly-braces]
```

## The trap

Writing `class="card"` instead of `className="card"` triggers a React warning in development and fails to apply the expected DOM property in strict tooling. Wrapping curly braces in quotes (`title="{name}"`) turns the expression into the literal string `{name}` instead of reading the `name` variable. [src:react-jsx] [src:react-curly-braces]

## Quick checks

```quarry-quick
- id: react/components-jsx-and-rendering/declarative-ui-and-jsx-rules/qc-single-root
  q: A `<MetricCells value={v} />` component rendered inside a `<tr>` needs to return two `<td>` elements (`<td>Label</td>` and `<td>{v}</td>`) without inserting an invalid `<div>` inside the table row, or render nothing when `v` is empty. Which JSX root forms satisfy both cases?
  a: Either wrap the two `<td>` elements in a Fragment (`<><td>Label</td><td>{v}</td></>`) or return a keyed array (`[<td key="label">Label</td>, <td key="val">{v}</td>]`) so no extra DOM node is inserted inside `<tr>`, and return `null` when `v` is empty.
  why: A single JSX expression must compile to one root value; both a Fragment and a keyed array of elements return sibling `<td>` cells without adding a DOM wrapper inside `<tr>`, and a component may return `null` to render nothing.
  cite: react-jsx
- id: react/components-jsx-and-rendering/declarative-ui-and-jsx-rules/qc-curly-quotes
  q: With `const label = "Save";`, what text appears on `<button title="{label}">{label}</button>` and what is its `title` attribute?
  a: Button text is Save, and the title attribute is the literal string "{label}".
  why: Curly braces evaluate JavaScript expressions only when not wrapped in quotes; putting quotes around "{label}" makes it a plain string literal.
  cite: react-curly-braces
- id: react/components-jsx-and-rendering/declarative-ui-and-jsx-rules/qc-jsx-html-escape
  q: What happens if `const msg = "<b>hi</b>";` is rendered as `<p>{msg}</p>` in React?
  a: React inserts the literal characters <b>hi</b> as plain text without parsing them as bold HTML.
  why: Text interpolated inside JSX curly braces is placed into the DOM as text content rather than parsed as HTML markup, so the angle brackets appear as literal characters.
  cite: react-curly-braces
```
