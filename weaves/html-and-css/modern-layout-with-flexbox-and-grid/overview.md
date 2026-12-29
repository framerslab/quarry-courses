---
id: "441de95c-ba6f-5b0b-b1df-c843a5bbf2bc"
slug: overview
title: Modern layout with Flexbox and Grid
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: html-and-css/modern-layout-with-flexbox-and-grid
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - flexbox-axes-wrapping-and-alignment
  - css-grid-tracks-areas-and-auto-fit
  - positioning-sticky-and-stacking-contexts
---

# Modern layout with Flexbox and Grid

## The story

Arrange components and pages with CSS Flexbox and Grid. Lay out one-dimensional rows and columns with Flexbox, define two-dimensional track and area layouts with CSS Grid, and place overlays with positioning and stacking contexts.

## Vocabulary

```quarry-vocab
- id: html-and-css/modern-layout-with-flexbox-and-grid/term/main-axis
  term: Main axis
  plain: The primary direction along which flex items are laid out, set by flex-direction (horizontal for row, vertical for column).
- id: html-and-css/modern-layout-with-flexbox-and-grid/term/cross-axis
  term: Cross axis
  plain: The axis perpendicular to the main axis in a flex container, controlled by align-items and align-self.
- id: html-and-css/modern-layout-with-flexbox-and-grid/term/grid-track
  term: Grid track
  plain: The space between two adjacent grid lines, forming either one column or one row in a CSS Grid layout.
- id: html-and-css/modern-layout-with-flexbox-and-grid/term/fr-unit
  term: fr unit
  plain: A flexible length representing one fraction of the remaining free space in a CSS Grid container after fixed tracks and gaps are allocated.
- id: html-and-css/modern-layout-with-flexbox-and-grid/term/containing-block
  term: Containing block
  plain: The reference rectangle against which an element's percentage sizes and positioned offsets (top, right, bottom, left) are calculated.
- id: html-and-css/modern-layout-with-flexbox-and-grid/term/stacking-context
  term: Stacking context
  plain: An isolated 3D paint layer whose descendants are z-ordered only within that context and painted as one atomic group within the enclosing stacking context.
```
