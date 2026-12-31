---
id: f3b5814c-2028-563c-a92a-281e3a303457
slug: overview
title: Responsive design and polish
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: html-and-css/responsive-design-and-polish
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - media-queries-and-container-queries
  - dark-mode-transforms-transitions-and-keyframes
---

# Responsive design and polish

## The story

Adjust layouts and styles for viewport size, component container width, color scheme, and motion settings. Combine mobile-first media queries and container queries with dark-mode custom properties, visible focus outlines, and CSS motion gated by prefers-reduced-motion.

## Vocabulary

```quarry-vocab
- id: html-and-css/responsive-design-and-polish/term/media-query
  term: Media query
  plain: A CSS @media rule that applies declarations conditionally based on viewport dimensions, pointer capabilities, or user preferences.
- id: html-and-css/responsive-design-and-polish/term/container-query
  term: Container query
  plain: A CSS @container rule that adapts a component's layout to the size of its enclosing container element rather than the full browser viewport.
- id: html-and-css/responsive-design-and-polish/term/focus-visible
  term: Focus ring (:focus-visible)
  plain: The outline a stylesheet draws around a focused control through :focus-visible, a pseudo-class that matches when the browser decides that focus should be shown.
- id: html-and-css/responsive-design-and-polish/term/css-transform
  term: CSS transform
  plain: A visual coordinate operation such as translate, scale, or rotate that moves or reshapes a rendered element visually and can run on the compositor without triggering layout reflow.
- id: html-and-css/responsive-design-and-polish/term/css-transition
  term: CSS transition
  plain: Gradual interpolation of specified CSS properties between two states over a set duration and timing function.
- id: html-and-css/responsive-design-and-polish/term/reduced-motion
  term: Reduced motion
  plain: 'The OS-level accessibility setting exposed via prefers-reduced-motion: reduce telling sites to replace sliding or looping animation with instant or minimal state changes.'
```
