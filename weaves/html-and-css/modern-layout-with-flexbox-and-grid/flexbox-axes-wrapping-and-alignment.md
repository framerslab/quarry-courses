---
id: "0698d3a4-47c4-5fe3-badf-e2b648e314a3"
slug: flexbox-axes-wrapping-and-alignment
title: Flexbox axes, wrap and alignment
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: html-and-css/modern-layout-with-flexbox-and-grid/flexbox-axes-wrapping-and-alignment
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: w3c-flexbox
    publisher: W3C
    title: CSS Flexible Box Layout Module Level 1
    url: https://www.w3.org/TR/css-flexbox-1/
    accessed: "2026-12-09"
  - id: webdev-css
    publisher: Google Chrome Developers
    title: web.dev Learn CSS
    url: https://web.dev/learn/css
    accessed: "2026-12-09"
  - id: w3c-wcag-22
    publisher: W3C WAI
    title: Web Content Accessibility Guidelines (WCAG) 2.2 Quick Reference
    url: https://www.w3.org/WAI/WCAG22/quickref/
    accessed: "2026-12-09"
---

# Flexbox axes, wrap and alignment

## In plain words

CSS Flexbox is a one-dimensional layout model that distributes space and aligns items along a main axis and a perpendicular cross axis. Setting display: flex on a parent activates flex-direction, flex-wrap, gap, justify-content, align-items, and per-item flex sizing to lay out navigation bars, toolbars, and cards from their content and container dimensions. [src:w3c-flexbox]

Every flex property follows the container's axis orientation. With the default flex-direction: row, the main axis runs horizontally and the cross axis runs vertically; switching to flex-direction: column rotates both axes 90 degrees. justify-content always distributes space along the main axis, while align-items always aligns items along the cross axis. Use gap to set fixed spacing between adjacent flex items without adding outer margins. [src:w3c-flexbox] [src:webdev-css]

By default, flex items stay on a single line (flex-wrap: nowrap) and shrink (flex-shrink: 1) when the container is narrower than their combined basis. Set flex-wrap: wrap when items should move onto additional lines, and use the flex shorthand (flex: grow shrink basis, such as flex: 1 1 14rem) to specify how each child claims free space. With box-sizing: border-box, padding and borders are included inside each item's flex-basis rather than added outside it. [src:w3c-flexbox]

## Picture

```quarry-visual
caption: justify-content controls the main axis; align-items controls the cross axis. [src:w3c-flexbox]
alt: Left-to-right flowchart from display flex branching to Main axis (leading to justify-content) and Cross axis (leading to align-items).
text: When flex-direction changes from row to column, main and cross axes swap directions, and justify-content and align-items rotate with them. [src:w3c-flexbox]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        F[display flex] --> M[Main axis]
        F --> X[Cross axis]
        M --> J[justify-content]
        X --> A[align-items]
    title: Flexbox axes and alignment
  alt: Flowchart from display flex to Main axis and Cross axis; Main axis points to justify-content and Cross axis points to align-items.
```

![Flowchart from display flex to Main axis and Cross axis; Main axis points to justify-content and Cross axis points to align-items.](./assets/diagrams/flexbox-axes-wrapping-and-alignment-picture-1.svg)

## Why it works

Before Flexbox, vertically centering an icon beside text or pushing a link to the far right of a header depended on line-height offsets or cleared floats. Flexbox computes item positions and sizes directly from the container's available space and each child's flex properties along one axis. [src:w3c-flexbox] [src:webdev-css]

## The rule

Use display: flex for one-dimensional rows or columns; align along the main axis with justify-content, align along the cross axis with align-items, separate items with gap, and set flex-wrap: wrap when items should break onto new lines when a single line is too narrow (items can still shrink or overflow if a line cannot fit an item's minimum size). [src:w3c-flexbox]

## How to do it

1. Set display: flex on the parent container and confirm its flex-direction (row by default, or column for vertical stacks). [src:w3c-flexbox]
2. Add gap in rem to separate adjacent items without first-child or last-child margin rules. [src:w3c-flexbox]
3. Align items along the main axis with justify-content (such as space-between or flex-start) and along the cross axis with align-items (such as center). [src:w3c-flexbox]
4. For multi-line lists, add flex-wrap: wrap, flex: 1 1 14rem (or flex: 0 0 auto on fixed controls), and min-width: 0 on text children so items wrap onto new lines and shrink below their intrinsic content width; for a single-row navigation list inside a flex header, set min-width: 0 on the nav flex item and keep flex-wrap: nowrap with overflow-x: auto and white-space: nowrap on links. [src:w3c-flexbox]

## Worked example

```quarry-example
- id: html-and-css/modern-layout-with-flexbox-and-grid/flexbox-axes-wrapping-and-alignment/header-and-toolbar
  title: Single-row site header and wrapping tag list with Flexbox
  code: |-
    <style>
      .site-bar {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 1rem;
      }
      .site-bar > nav {
        min-width: 0;
      }
      .nav-list {
        display: flex;
        flex-wrap: nowrap;
        gap: 0.75rem;
        list-style: none;
        margin: 0;
        padding: 0;
        overflow-x: auto;
      }
      .nav-list a {
        white-space: nowrap;
      }
      .tag-list {
        display: flex;
        flex-wrap: wrap;
        gap: 0.75rem;
        list-style: none;
        margin: 1rem 0 0;
        padding: 0;
      }
      .tag-list li {
        flex: 1 1 14rem;
        min-width: 0;
        overflow-wrap: anywhere;
      }
    </style>

    <header class="site-bar">
      <a href="/">Harbor Weather</a>
      <nav aria-label="Primary">
        <ul class="nav-list">
          <li><a href="/tides/">Tides</a></li>
          <li><a href="/wind/">Wind</a></li>
          <li><a href="/buoys/">Buoys</a></li>
        </ul>
      </nav>
    </header>
    <ul class="tag-list">
      <li>North Buoy</li>
      <li>South Jetty</li>
      <li>Outer Channel Forecast</li>
    </ul>
  stdin: ""
  output: ".site-bar: brand link at the left edge, nav at the right edge, centered vertically along the cross axis [src:w3c-flexbox]\n.nav-list: single horizontal row spaced by 0.75rem (12px at 16px root font size); min-width: 0 on .site-bar > nav allows nav to shrink so .nav-list scrolls horizontally on narrow screens [src:w3c-flexbox] [src:webdev-css]\n.tag-list: items share free space from a 14rem basis, wrap onto additional rows when space runs out, and break long strings inside min-width: 0 [src:w3c-flexbox]"
  text: 'The outer header applies justify-content: space-between and align-items: center across one row, and .site-bar > nav sets min-width: 0 so the nav flex item can shrink below its intrinsic content width. The inner .nav-list uses flex-wrap: nowrap and overflow-x: auto so links stay on one horizontally scrolling row, while .tag-list uses flex-wrap: wrap, flex: 1 1 14rem, and min-width: 0 so items move onto additional rows and shrink below intrinsic text width. [src:w3c-flexbox]'
```

## Trace

```quarry-trace
caption: 'Trace how three flex item settings divide a 640px flex row with gap: 20px. [src:w3c-flexbox]'
columns:
- Item flex rules (item count varies)
- Free space after gap
- Computed item widths
rows:
- cells:
  - 'flex: 1 1 0 on all 3'
  - "640 - 40 = 600px"
  - "200px, 200px, 200px"
  text: Zero basis plus equal grow shares all 600px evenly. [src:w3c-flexbox]
- cells:
  - 'Item 1: flex: 0 0 120px; others flex: 1 1 0'
  - "600 - 120 = 480px"
  - "120px, 240px, 240px"
  text: Fixed item takes 120px; the remaining 480px splits equally. [src:w3c-flexbox]
- cells:
  - 'Item 1: flex: 2 1 0; Item 2: flex: 1 1 0 (2 items)'
  - "640 - 20 = 620px"
  - "413.33px, 206.67px"
  text: Grow weights 2 and 1 allocate two thirds and one third. [src:w3c-flexbox]
- cells:
  - 'flex-direction: column; align-items: center'
  - Axes rotated 90 deg
  - Items stack vertically and center horizontally
  text: align-items now controls horizontal alignment because the cross axis is horizontal. [src:w3c-flexbox]
```

## The trap

Flex items default to min-width: auto (their intrinsic minimum content size), so a flex child containing a long URL or code block can push past the container width and cause horizontal overflow even when flex-shrink is 1. Setting min-width: 0 overrides that automatic minimum so flex-shrink narrows the item to fit the row. Also do not use CSS order to rearrange focusable controls away from their DOM order, because Tab focus follows the HTML order rather than the visual order set by order. [src:w3c-flexbox] [src:w3c-wcag-22]

## Quick checks

```quarry-quick
- id: html-and-css/modern-layout-with-flexbox-and-grid/flexbox-axes-wrapping-and-alignment/qc-column-axes
  q: 'A flex container sets flex-direction: column. Which property centers its children horizontally, justify-content or align-items?'
  a: 'align-items: center.'
  why: 'With flex-direction: column, the main axis is vertical and the cross axis is horizontal, so align-items controls horizontal alignment.'
  cite: w3c-flexbox
- id: html-and-css/modern-layout-with-flexbox-and-grid/flexbox-axes-wrapping-and-alignment/qc-flex-grow-math
  q: 'Inside a 520px flex row with gap: 20px, two items have flex: 1 1 0, flex: 3 1 0, and min-width: 0 (so neither item''s automatic minimum size constrains it). How wide is each item?'
  a: "125px and 375px."
  why: 'Because min-width: 0 prevents automatic minimum sizes from constraining either item, subtracting the 20px gap leaves 500px of free space across 1 + 3 = 4 parts: 125px and 375px.'
  cite: w3c-flexbox
```
