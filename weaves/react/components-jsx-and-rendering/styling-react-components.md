---
id: "51dfd01b-6448-539f-9755-a02a9fe234ba"
slug: styling-react-components
title: Styling React components
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: react/components-jsx-and-rendering/styling-react-components
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: react-common-props
    publisher: Meta / React Core Team
    title: 'React Reference: Common Components (className and style)'
    url: https://react.dev/reference/react-dom/components/common
    accessed: "2026-12-09"
  - id: vite-css-modules
    publisher: Vite Team
    title: 'Vite Features Guide: CSS Modules'
    url: https://vite.dev/guide/features.html#css-modules
    accessed: "2026-12-09"
  - id: mdn-css-vars
    publisher: Mozilla
    title: 'MDN Web Docs: Using CSS custom properties (variables)'
    url: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascading_variables/Using_CSS_custom_properties
    accessed: "2026-12-09"
---

# Styling React components

## In plain words

React does not enforce one styling engine; instead, built-in DOM elements accept `className` for CSS classes and `style` for camelCase inline style objects (`style={{ backgroundColor: color, padding: 12 }}`), while custom components decide whether to accept or forward those props to underlying elements (and Fragments accept neither). Choosing a styling strategy comes down to balancing selector scoping, dynamic state changes, and how styles are delivered to the browser. [src:react-common-props] [src:vite-css-modules]

CSS Modules (`Button.module.css`) generate locally scoped class names at build time (commonly by appending a hash such as `Button_primary_x7k2a`, depending on build configuration), so class names from different modules do not collide globally while shipping static CSS without runtime style injection. Utility-first CSS supplies reusable atomic classes composed directly in `className`, and can also ship as static CSS without runtime style injection. Both approaches support `:hover`, `:focus-visible`, `@media` queries, and CSS custom properties natively. [src:vite-css-modules] [src:mdn-css-vars]

Inline `style` objects fit continuous runtime values such as a slider percentage or drag coordinates, yet they cannot express pseudo-classes (`:hover`) or media queries and allocate a new object each render. Runtime CSS-in-JS libraries colocate dynamic styles with components by injecting `<style>` tags in JavaScript while the page runs, adding runtime serialization work compared to static CSS Modules or CSS custom properties driven by `data-*` attributes. [src:react-common-props] [src:mdn-css-vars]

## Picture

```quarry-visual
caption: CSS Modules (locally scoped class names, commonly hashed depending on build configuration) and utility CSS can ship static CSS without runtime injection; inline styles apply as inline DOM styles, while runtime CSS-in-JS injects style tags at runtime (some implementations extract static CSS). [src:vite-css-modules] [src:react-common-props]
alt: Comparison table of four React styling methods showing Method, Scoping, and Style delivery. Highlighted rows are CSS Modules (Locally scoped class names, Static CSS) and Utility CSS (Typically global, Static CSS); Inline style has Element only scoping and Inline DOM styles delivery; CSS-in-JS has Scoped class scoping and Runtime or build-extracted CSS delivery (runtime libraries inject style tags while some implementations extract static CSS). [src:vite-css-modules] [src:react-common-props]
drawing:
  kind: value_rows
  params:
    headings:
    - Method
    - Scoping
    - Style delivery
    rows:
    - - CSS Modules
      - Locally scoped
      - Static CSS
    - - Utility CSS
      - Usually global
      - Static CSS
    - - Inline style
      - Element only
      - Inline DOM CSS
    - - CSS-in-JS
      - Scoped class
      - Runtime / build
    focus:
    - 1
    - 2
  alt: Three-column table comparing CSS Modules (Locally scoped class names), Utility CSS (Typically global), Inline style (Inline DOM styles), and CSS-in-JS (typically scoped classes with runtime style injection, or extracted static CSS in some implementations) across Scoping and Style delivery, highlighting CSS Modules and Utility CSS as static CSS. [src:vite-css-modules] [src:react-common-props]
```

![Three-column table comparing CSS Modules (Locally scoped class names), Utility CSS (Typically global), Inline style (Inline DOM styles), and CSS-in-JS (typically scoped classes with runtime style injection, or extracted static CSS in some implementations) across Scoping and Style delivery, highlighting CSS Modules and Utility CSS as static CSS.](./assets/diagrams/styling-react-components-picture-1.svg)

## Why it works

Browser stylesheets parse static rules (layout, `:hover`, `@media`) once, whereas per-frame runtime values such as drag coordinates or progress percentages change directly on individual DOM elements; separating static selector rules in CSS files from dynamic element measurements on `style` matches each styling change to the browser layer that handles it. [src:react-common-props] [src:mdn-css-vars]

## The rule

Use CSS Modules or utility classes for component styles and state variants, filter falsy entries when joining conditional `className` lists, and reserve inline `style` for dynamic measurements or CSS custom properties. [src:react-common-props] [src:vite-css-modules]

## How to do it

1. Store component-specific rules in `*.module.css` and import them (`import styles from "./Alert.module.css"`). [src:vite-css-modules]
2. Compose conditional classes with `[styles.btn, isPrimary && styles.primary, isDisabled && styles.disabled].filter(Boolean).join(" ")` (or a small helper like `classNames`). [src:react-common-props]
3. Pass dynamic measurements into CSS via custom properties (`` style={{ "--progress": `${pct}%` }} ``) and read them with `var(--progress)` inside your CSS Module or stylesheet so pseudo-classes and transitions stay in CSS. [src:mdn-css-vars]
4. Treat numeric values in React's `style` object as `px` for length properties (`padding: 16` becomes `16px`), while unitless properties like `opacity` and `zIndex` remain bare numbers. [src:react-common-props]

## Worked example

```quarry-example
- id: react/components-jsx-and-rendering/styling-react-components/conditional-class-builder
  title: Build conditional scoped className strings without falsy tokens
  code: |
    const styles = {
      btn: "Button_btn_9a2f",
      primary: "Button_primary_3c8e",
      disabled: "Button_disabled_7d1b",
    };

    function classNames(...parts) {
      return parts.filter(Boolean).join(" ");
    }

    const activeClass = classNames(styles.btn, true && styles.primary, false && styles.disabled);
    const disabledClass = classNames(styles.btn, false && styles.primary, true && styles.disabled);
    console.log(activeClass);
    console.log(disabledClass);
  stdin: ""
  output: |
    Button_btn_9a2f Button_primary_3c8e
    Button_btn_9a2f Button_disabled_7d1b
  text: Filtering out falsy entries omits `false` and `undefined` values before joining; passing the returned string to a DOM element's `className` prop in JSX applies only the active hashed CSS Module class names. [src:vite-css-modules]
```

## Trace

```quarry-trace
caption: Trace conditional className expressions and style objects [src:react-common-props]
columns:
- Expression
- Evaluated result
- DOM effect
rows:
- cells:
  - '`btn ${isActive && "on"}` (false)'
  - '"btn false"'
  - Adds bogus .false class
  text: Template interpolation stringifies false instead of omitting it. [src:react-common-props]
- cells:
  - '["btn", isActive && "on"].filter(Boolean).join(" ")'
  - '"btn" (false) / "btn on" (true)'
  - Omits falsy tokens
  text: Evaluates to "btn" when isActive is false and "btn on" when isActive is true, dropping false, null, undefined, and empty strings. [src:react-common-props]
- cells:
  - 'style={{ fontSize: 18, lineHeight: 1.5 }}'
  - 'font-size: 18px; line-height: 1.5'
  - Auto-px on lengths only
  text: React appends px to pixel length properties and leaves unitless ratios such as lineHeight untouched. [src:react-common-props]
```

## The trap

Writing hyphenated CSS property names such as `style={{ "background-color": color }}` or passing a raw CSS string like `style="color: red"` fails React's inline style object contract; pass an object with camelCase property names (`style={{ backgroundColor: color }}`) and keep hyphens only on CSS custom properties like `"--progress"`. [src:react-common-props] [src:mdn-css-vars]

## Quick checks

```quarry-quick
- id: react/components-jsx-and-rendering/styling-react-components/qc-template-false-class
  q: 'A custom component `<Banner>` is rendered as `<Banner className="promo" style={{ padding: 12 }}>Sale</Banner>`, but `<Banner>`''s JSX only returns `<div className="banner">{children}</div>`. Why are `promo` and `padding: 12` missing from the DOM, and what must `<Banner>` do for them to apply?'
  a: Only built-in DOM elements handle `className` and `style` automatically; `<Banner>` must accept `className` and `style` from its props and forward them onto its underlying `<div>` (merging `className` with `"banner"`).
  why: Custom components receive `className` and `style` as ordinary props and decide whether and where to forward them to host DOM elements.
  cite: react-common-props
- id: react/components-jsx-and-rendering/styling-react-components/qc-css-modules-scope
  q: A draggable widget updates its `left` and `top` pixel coordinates on every pointer move and also needs a `:hover` border. Why use an inline `style` object for `left` and `top` while keeping the `:hover` rule in a CSS Module?
  a: Inline `style` updates continuous runtime coordinates like `left` and `top` directly on the element, while the CSS Module declares `:hover` because inline style objects cannot express pseudo-classes.
  why: React appends `px` to numeric length properties like `left` and `top` in inline style objects for continuous runtime values, whereas selector pseudo-classes such as `:hover` belong in CSS rules.
  cite: react-common-props
- id: react/components-jsx-and-rendering/styling-react-components/qc-inline-style-limits
  q: 'A developer ports HTML into JSX as `<section style="margin-top: 12px; opacity: 0.5">` and then tries `<section style={{ "margin-top": 12, opacity: 0.5 }}>`. Why do both fail React''s `style` contract, and what corrected JSX `style` prop renders `margin-top: 12px` and `opacity: 0.5`?'
  a: 'React''s `style` prop requires a JavaScript object with camelCase property names rather than a CSS string or hyphenated keys; write `<section style={{ marginTop: 12, opacity: 0.5 }}>` (React appends `px` to `marginTop: 12` and leaves `opacity: 0.5` unitless).'
  why: JSX `style` accepts a plain object mapped to camelCase DOM style properties, automatically adding `px` to numeric lengths while keeping unitless properties bare.
  cite: react-common-props
```
