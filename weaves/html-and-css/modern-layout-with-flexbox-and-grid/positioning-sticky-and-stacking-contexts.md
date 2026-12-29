---
id: "3bf971a9-259b-5b3e-bf79-8ae156f5de1f"
slug: positioning-sticky-and-stacking-contexts
title: Positioning and stacking contexts
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: html-and-css/modern-layout-with-flexbox-and-grid/positioning-sticky-and-stacking-contexts
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: w3c-position
    publisher: W3C
    title: CSS Positioned Layout Module Level 3
    url: https://www.w3.org/TR/css-position-3/
    accessed: "2026-12-09"
  - id: webdev-css
    publisher: Google Chrome Developers
    title: web.dev Learn CSS
    url: https://web.dev/learn/css
    accessed: "2026-12-09"
---

# Positioning and stacking contexts

## In plain words

CSS positioning offsets individual elements from normal document flow, pins them to a scroll container, or anchors them to the viewport using relative, absolute, fixed, and sticky modes. When positioned boxes overlap, paint order is governed by stacking contexts and z-index rather than raw z-index integers alone. [src:w3c-position]

Use Flexbox or Grid for overall page structure, and reserve positioning for targeted overlays such as sticky headers or corner badges. Every element starts as position: static. position: relative keeps its original space in flow while inset offsets shift its visual box and establish a containing block for positioned descendants. position: absolute removes an element from flow and anchors it to its nearest containing block (typically the nearest non-static ancestor, or an ancestor with transform, filter, or perspective); position: fixed pins it to the viewport unless an ancestor such as one with a transform establishes a containing block for fixed descendants; and position: sticky behaves like relative until scrolling hits its threshold such as top: 0. [src:w3c-position] [src:webdev-css]

A sticky header sticks relative to its nearest scroll container (scrollport), so an intermediate ancestor with overflow: hidden creates a scroll container that intercepts page scrolling and prevents sticking to the page viewport, whereas overflow: clip does not create a scroll container. For overlapping layers, z-index compares stacking levels within a shared stacking context (the elements being compared need not be DOM siblings). A new stacking context is formed by a positioned element with a non-auto z-index, by isolation: isolate, or by visual properties such as opacity below 1 or transform other than none, trapping every child's z-index inside that parent layer. [src:w3c-position]

## Picture

```quarry-visual
caption: Tooltip z-index 999 stays trapped inside Card (z 1), behind Sticky nav (z 10). [src:w3c-position]
alt: Diagram showing a root node branching to a card box and a sticky navigation box, with a tooltip node nested inside the card box.
text: Because Card creates a stacking context at z-index 1 in the root context, its entire subtree paints behind sibling Sticky nav at z-index 10 regardless of Tooltip's z-index 999. [src:w3c-position]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        R[Root context] --> C[Card z 1]
        R --> N[Sticky nav z 10]
        C --> T[Tooltip z 999]
    title: Stacking contexts trap z-index
  alt: Tree from Root context to Card z 1 and Sticky nav z 10; Card z 1 points to child Tooltip z 999. [src:w3c-position]
```

![Tree from Root context to Card z 1 and Sticky nav z 10; Card z 1 points to child Tooltip z 999.](./assets/diagrams/positioning-sticky-and-stacking-contexts-picture-1.svg)

## Why it works

Setting z-index to 99999 does not raise an element above another element in a higher-ranked stacking context created by an ancestor's transform, opacity, or z-index. Containing blocks determine where positioned elements anchor, and stacking contexts determine which z-index values compare against one another; a small root-level z-index scale (such as 10 for sticky bars, 20 for popovers, and 30 for dialogs) assigns each root-level overlay layer a distinct integer within the same stacking context. [src:w3c-position] [src:webdev-css]

## The rule

Anchor absolute elements to a position: relative parent, give sticky elements an inset on the sticky axis (such as top: 0) and check which ancestor supplies the scrollport because an overflow: hidden ancestor creates a scroll container that traps sticky positioning during page scrolling, isolate component layers with isolation: isolate, and remember that stacking levels compare within a shared stacking context (elements need not be DOM siblings). [src:w3c-position]

## How to do it

1. Keep static flow by default; add position: relative on a card when placing an absolute badge inside its corner. [src:w3c-position]
2. For sticky headers, set position: sticky; top: 0; z-index: 10; and verify no ancestor sets overflow: hidden or auto between the header and the scroll container. [src:w3c-position]
3. When adding sticky headers, set scroll-margin-top on each fragment target element that carries an id (such as section[id] or an anchored heading) so scrolling to a #section fragment stops below the sticky bar. [src:w3c-position]
4. Use isolation: isolate on self-contained widgets and keep a small shared set of z-index tokens rather than arbitrary huge numbers. [src:webdev-css]

## Worked example

```quarry-example
- id: html-and-css/modern-layout-with-flexbox-and-grid/positioning-sticky-and-stacking-contexts/sticky-and-badge
  title: Sticky header with scroll-margin-top and an absolute corner badge
  code: |-
    <style>
      .sticky-bar {
        position: sticky;
        top: 0;
        z-index: 10;
        background: #faf8f6;
        border-bottom: 1px solid #d2cbc0;
      }
      .badge-card {
        position: relative;
        isolation: isolate;
        padding: 1.5rem;
        border: 1px solid #d2cbc0;
      }
      .badge {
        position: absolute;
        top: 0.75rem;
        right: 0.75rem;
      }
      section[id] {
        scroll-margin-top: 4rem;
      }
    </style>

    <header class="sticky-bar">Harbor Weather</header>
    <section id="alerts" class="badge-card">
      <span class="badge">Live</span>
      <h2>Storm watch</h2>
      <p>Strong wind gusts across the outer channel.</p>
    </section>
  stdin: ""
  output: ".sticky-bar: stays in flow at load and, when the page has sufficient scrolling room, pins at top: 0 with root z-index 10 [src:w3c-position]\n.badge: anchored 0.75rem (12px at 16px root font size) from the top-right edges of .badge-card's padding box [src:w3c-position]\n#alerts: when scrolled to via #alerts with sufficient scrolling room, stops 4rem below the top edge of the scrollport [src:w3c-position]"
  text: 'Setting position: relative on .badge-card establishes its padding box as the containing block for .badge, isolation: isolate confines internal z-index layers to the card''s stacking context, and scroll-margin-top offsets the scroll stop position of section[id] by 4rem below the top of the scrollport when sufficient scrolling room exists. [src:w3c-position]'
```

## Trace

```quarry-trace
caption: Compare how the five position values treat document flow and containing blocks. [src:w3c-position]
columns:
- position value
- Stays in flow?
- Offset reference
rows:
- cells:
  - static (default)
  - "Yes"
  - top/left do not position static elements; z-index generally ignored (applies to flex/grid items)
  text: Normal flow layout ignores inset offsets (top/right/bottom/left); z-index generally does not apply to static elements, except flex and grid items. [src:w3c-position]
- cells:
  - relative
  - Yes (keeps slot)
  - Element's own normal-flow position
  text: Also acts as containing block for absolute descendants. [src:w3c-position]
- cells:
  - absolute
  - No (removed)
  - Nearest ancestor establishing an absolute-positioning containing block (or initial containing block)
  text: Siblings close the gap left behind by the removed box; a non-static ancestor or even a static ancestor with a transform can establish its containing block. [src:w3c-position]
- cells:
  - fixed
  - No (removed)
  - Viewport (or an ancestor with transform, filter, or perspective)
  text: Stays anchored to the viewport during page scrolling unless an ancestor establishes a fixed-positioning containing block, for example through a non-none transform, filter, or perspective. [src:w3c-position]
- cells:
  - 'sticky (with top: 0)'
  - "Yes"
  - The nearest scrollport, with movement constrained by the sticky box's containing block
  text: Offsets relative to the nearest scrollport while movement remains constrained by the sticky box's containing block. [src:w3c-position]
```

## The trap

Adding transform: translateY(0) or opacity: 0.99 to a parent card creates a new stacking context, and transform also turns that parent into the containing block for position: fixed descendants, causing high z-index tooltips to paint behind sibling headers or fixed modals inside a transformed card to misalign. Keep global overlays outside transformed or isolated cards. [src:w3c-position]

## Quick checks

```quarry-quick
- id: html-and-css/modern-layout-with-flexbox-and-grid/positioning-sticky-and-stacking-contexts/qc-trapped-zindex
  q: 'Header has position: sticky and z-index: 10 in the root context. Main has position: relative and z-index: 1, and a tooltip inside Main has position: absolute and z-index: 999. Which paints on top where they overlap?'
  a: Header paints on top of the tooltip.
  why: Main creates a stacking context at z-index 1 in the root context, so every descendant of Main (even z-index 999) paints behind sibling Header at z-index 10.
  cite: w3c-position
- id: html-and-css/modern-layout-with-flexbox-and-grid/positioning-sticky-and-stacking-contexts/qc-sticky-overflow
  q: 'A sidebar heading sets position: sticky; top: 0; inside a tall section with plenty of scrolling room, but never sticks when scrolling the page because its wrapper sets overflow: hidden. What CSS change fixes it while keeping clipping?'
  a: 'Replace overflow: hidden on the wrapper with overflow: clip (assuming the sticky element''s containing block has sufficient scrolling room).'
  why: 'overflow: hidden creates a scroll container that traps sticky positioning inside the wrapper, whereas overflow: clip clips visuals without creating a scroll container, allowing the heading to stick when its containing block has sufficient scrolling room.'
  cite: w3c-position
```
