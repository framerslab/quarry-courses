---
id: "839f6fef-1fae-550c-bf03-92b9e08259e0"
slug: css-grid-tracks-areas-and-auto-fit
title: CSS Grid tracks and auto-fit
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: html-and-css/modern-layout-with-flexbox-and-grid/css-grid-tracks-areas-and-auto-fit
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: w3c-grid
    publisher: W3C
    title: CSS Grid Layout Module Level 2
    url: https://www.w3.org/TR/css-grid-2/
    accessed: "2026-12-09"
  - id: webdev-css
    publisher: Google Chrome Developers
    title: web.dev Learn CSS
    url: https://web.dev/learn/css
    accessed: "2026-12-09"
---

# CSS Grid tracks and auto-fit

## In plain words

CSS Grid is a two-dimensional layout system that defines explicit rows and columns on a container so child items align across both axes at once. Track sizing with fr units, gap, named grid-template-areas, and repeat(auto-fit, minmax()) defines page shells and multi-column card grids directly on the container. [src:w3c-grid]

Use Flexbox when items flow along one axis, and use CSS Grid when columns and rows must align across two dimensions at once. Set display: grid and define tracks with grid-template-columns and grid-template-rows. After fixed tracks (like 180px) and gaps are deducted from the container width, fr units split the leftover free space proportionally: 1fr and 2fr receive one third and two thirds of the remainder. [src:w3c-grid] [src:webdev-css]

For page layouts, grid-template-areas maps named regions such as header, sidebar, main, and footer in a text grid on the container, and child rules place each element by its grid-area name. For card collections, grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr)) repeats as many tracks as fit in the container while clamping each track's minimum to 100% when the container is narrower than 16rem. [src:w3c-grid]

## Picture

```quarry-visual
caption: In a 948px grid with 24px gaps, 180px 1fr 2fr allocates 180px, 240px, and 480px. [src:w3c-grid]
alt: 'Bar chart comparing three CSS Grid column tracks: a fixed-width track, a single-fraction track, and a double-fraction track twice as wide as the single-fraction track.'
text: The container subtracts two 24px gaps (48px) and the fixed 180px track, leaving 720px divided into 3 fractions of 240px each. [src:w3c-grid]
drawing:
  kind: vega_lite
  params:
    spec:
      title: Grid tracks in 948px container [src:w3c-grid]
      data:
        values:
        - track: Fixed
          px: 180
        - track: "1fr"
          px: 240
        - track: "2fr"
          px: 480
      mark: bar
      encoding:
        x:
          field: track
          type: nominal
          sort: null
          title: Column track
        "y":
          field: px
          type: quantitative
          title: Width (px)
  alt: 'Bar chart showing column widths: Fixed 180px, 1fr 240px, and 2fr 480px. [src:w3c-grid]'
```

![Bar chart showing column widths: Fixed 180px, 1fr 240px, and 2fr 480px.](./assets/diagrams/css-grid-tracks-areas-and-auto-fit-picture-1.svg)

## Why it works

In a wrapped Flexbox row, each line calculates item widths independently, so cards on the final row do not share column edges with rows above them. CSS Grid defines column and row tracks on the container itself, so items placed in those tracks align to the same grid lines across every row and column. [src:w3c-grid] [src:webdev-css]

## The rule

Use display: grid for two-dimensional layouts; allocate leftover space with fr after fixed tracks and gap, map page shells with grid-template-areas, and write repeat(auto-fit, minmax(min(100%, 16rem), 1fr)) so each track's minimum clamps to 100% on containers narrower than 16rem. [src:w3c-grid]

## How to do it

1. Set display: grid and gap on the container, then define columns with grid-template-columns. [src:w3c-grid]
2. Mix fixed sidebar tracks and flexible fr tracks (such as 180px 1fr 2fr) and verify track math in DevTools' Grid overlay inspector. [src:w3c-grid] [src:webdev-css]
3. For named page shells, declare grid-template-areas on the container and assign each child with grid-area. [src:w3c-grid]
4. For fluid card galleries, write repeat(auto-fit, minmax(min(100%, 16rem), 1fr)) so the minimum track size clamps to 100% when the container is narrower than 16rem. [src:w3c-grid]

## Worked example

```quarry-example
- id: html-and-css/modern-layout-with-flexbox-and-grid/css-grid-tracks-areas-and-auto-fit/shell-and-card-grid
  title: Named grid areas for a page shell and auto-fit card gallery
  code: |-
    <style>
      .page-grid {
        display: grid;
        grid-template-columns: 14rem 1fr;
        grid-template-areas:
          "head head"
          "side main"
          "foot foot";
        gap: 1.5rem;
      }
      .page-head { grid-area: head; }
      .page-side { grid-area: side; }
      .page-main { grid-area: main; }
      .page-foot { grid-area: foot; }

      .card-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr));
        gap: 1rem;
      }
    </style>

    <div class="page-grid">
      <header class="page-head">Harbor Weather</header>
      <aside class="page-side">Buoy list</aside>
      <main class="page-main">
        <section class="card-grid">
          <article>North Buoy</article>
          <article>South Jetty</article>
          <article>Outer Reef</article>
        </section>
      </main>
      <footer class="page-foot">Station notes</footer>
    </div>
  stdin: ""
  output: ".page-grid: header spans both columns (row 1), aside takes 14rem beside 1fr main (row 2), footer spans both columns (row 3) [src:w3c-grid]\n.card-grid: 3 columns at 50rem (800px) and wider, 2 columns from 33rem (528px), and 1 column below 33rem with the track minimum clamped to 100% below 16rem (256px) [src:w3c-grid]"
  text: The outer shell aligns header, sidebar, main, and footer by named grid areas, while the inner card grid computes its column count from repeat(auto-fit, minmax(min(100%, 16rem), 1fr)) with 1rem gaps (3 tracks at 3*16rem + 2*1rem = 50rem, 2 tracks at 2*16rem + 1rem = 33rem, and 1 track below 33rem). [src:w3c-grid]
```

## Trace

```quarry-trace
caption: 'Trace column widths for grid-template-columns: 180px 1fr 2fr with gap: 24px. [src:w3c-grid]'
columns:
- Calculation step
- Formula
- Result
rows:
- cells:
  - Total gap width (2 gutters)
  - "2 * 24px"
  - "48px"
  text: Three columns have two interior column gaps between them. [src:w3c-grid]
- cells:
  - Free space after fixed track
  - "948px - 48px - 180px"
  - "720px"
  text: Fixed pixel tracks and gaps are allocated before fr units. [src:w3c-grid]
- cells:
  - One fr unit (1 + 2 = 3 fr total)
  - "720px / 3"
  - "240px"
  text: Track 2 (1fr) gets 240px and Track 3 (2fr) gets 480px. [src:w3c-grid]
- cells:
  - repeat(auto-fit, minmax(200px, 1fr)) vs auto-fill on 2 cards in 1000px
  - Collapse empty tracks vs retain them
  - auto-fit collapses empty tracks; 1fr maxima let the 2 tracks fill the row
  text: auto-fit collapses empty trailing tracks and their adjoining gutters to 0, letting remaining flexible 1fr tracks expand to fill the row; auto-fill keeps empty tracks open. [src:w3c-grid]
```

## The trap

Writing repeat(auto-fit, minmax(340px, 1fr)) causes immediate horizontal overflow on a 320px phone because 340px is wider than the viewport. Wrap the minimum inside min(100%, 340px) so the track shrinks to 100% on narrower screens. Also note that 1fr means minmax(auto, 1fr), so a wide unbreakable element can stretch a 1fr column unless you write minmax(0, 1fr). [src:w3c-grid]

## Quick checks

```quarry-quick
- id: html-and-css/modern-layout-with-flexbox-and-grid/css-grid-tracks-areas-and-auto-fit/qc-fr-math
  q: 'A 660px grid container has gap: 20px and grid-template-columns: 120px 1fr 3fr, and the items'' minimum content sizes do not constrain the flexible tracks. What are the computed widths of the three columns?'
  a: "120px, 125px, and 375px."
  why: With unconstrained track minimums, two 20px gaps take 40px and the fixed track takes 120px, leaving 660 - 40 - 120 = 500px across 4fr (125px per fr), so 1fr is 125px and 3fr is 375px.
  cite: w3c-grid
- id: html-and-css/modern-layout-with-flexbox-and-grid/css-grid-tracks-areas-and-auto-fit/qc-autofit-vs-autofill
  q: A 900px grid holds only two cards using repeat(auto-fit, minmax(200px, 1fr)) versus repeat(auto-fill, minmax(200px, 1fr)). How does auto-fit behave differently from auto-fill?
  a: auto-fit collapses the unused repeated tracks and their adjoining gutters to 0 so the remaining 1fr tracks expand to fill the 900px row, while auto-fill retains the empty repeated tracks on the right.
  why: The Grid specification collapses empty repeated tracks and adjoining gutters under auto-fit (allowing flexible 1fr maxima on the remaining tracks to expand into the freed space) and retains empty repeated tracks under auto-fill.
  cite: w3c-grid
```
