---
id: b4b703c8-3828-53aa-9da6-1592610294fd
slug: overview
title: Components, JSX, and rendering
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: react/components-jsx-and-rendering
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - declarative-ui-and-jsx-rules
  - components-props-and-purity
  - conditional-ui-lists-and-keys
  - styling-react-components
---

# Components, JSX, and rendering

## The story

Describe interfaces declaratively with JSX, compose pure function components with props and children, render lists with stable reconciliation keys, and scope component styles cleanly.

## Vocabulary

```quarry-vocab
- id: react/components-jsx-and-rendering/vocab/jsx
  term: JSX
  plain: A JavaScript syntax extension that looks like HTML markup and compiles into function calls returning plain React element objects.
- id: react/components-jsx-and-rendering/vocab/react-element
  term: React element
  plain: A lightweight, immutable plain JavaScript object describing what React should render for a DOM node or component.
- id: react/components-jsx-and-rendering/vocab/prop
  term: Prop
  plain: A read-only input passed from a parent component into a child component as a property on its single parameter object.
- id: react/components-jsx-and-rendering/vocab/pure-component
  term: Pure component
  plain: A component function that returns the same JSX for the same props and state without mutating external variables during render.
- id: react/components-jsx-and-rendering/vocab/reconciliation-key
  term: Reconciliation key
  plain: A stable string or number assigned to each sibling item in a list so React tracks element identity across reorders, inserts, and deletes.
```
