---
id: "4977ebb9-7967-5fbf-a8e2-5a439e1c42bb"
slug: media-queries-and-container-queries
title: Media and container queries
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: html-and-css/responsive-design-and-polish/media-queries-and-container-queries
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: w3c-mediaqueries
    publisher: W3C
    title: Media Queries Level 5
    url: https://www.w3.org/TR/mediaqueries-5/
    accessed: "2026-12-09"
  - id: w3c-contain
    publisher: W3C
    title: 'CSS Containment Module Level 3: Container Queries'
    url: https://www.w3.org/TR/css-contain-3/
    accessed: "2026-12-09"
  - id: w3c-wcag-22
    publisher: W3C WAI
    title: Web Content Accessibility Guidelines (WCAG) 2.2 Quick Reference
    url: https://www.w3.org/WAI/WCAG22/quickref/
    accessed: "2026-12-09"
  - id: webdev-css
    publisher: Google Chrome Developers
    title: web.dev Learn CSS
    url: https://web.dev/learn/css
    accessed: "2026-12-09"
---

# Media and container queries

## In plain words

Responsive CSS adapts layouts to both the browser viewport and each component's own parent box. Mobile-first @media queries add columns and page-level breakpoints as screen width grows from 320px up, while @container queries switch a reusable card between stacked and side-by-side layouts based on its container's width. [src:w3c-mediaqueries] [src:w3c-contain]

Media queries rely on the viewport meta tag in head so phones report their CSS pixel width instead of scaling down a desktop layout. WCAG 2.2 Reflow (Success Criterion 1.4.10) requires standard page layouts to display at 320 CSS pixels wide without requiring two-dimensional scrolling, except for content that inherently requires two-dimensional layout such as data tables or maps. Start with a single-column default that uses no media queries, then add wider-screen rules with @media (min-width: 48rem) or range syntax @media (width >= 48rem). Breakpoints written in rem evaluate against the browser's default font size, so raising that font size increases the pixel width required for a min-width breakpoint to match. [src:w3c-mediaqueries] [src:w3c-wcag-22]

Combine mobile-first CSS Grid column definitions with @media for page shells and @container for reusable cards. To enable container queries, mark a wrapper with container-type: inline-size (and optionally container-name: card). Child rules inside @container card (min-width: 28rem) then respond directly to that wrapper's inline size, whether the same card sits inside a wide main column or a narrow sidebar. [src:w3c-contain] [src:webdev-css]

## Picture

```quarry-visual
caption: Mobile-first queries add columns at 768px, 1024px, and 1280px breakpoints. [src:w3c-mediaqueries]
alt: Bar chart showing grid column counts stepping up from a single column on narrow mobile viewports to four columns on wide desktop viewports.
text: The default rule renders one full-width column at 320px and 480px; mobile-first @media rules add a second column at 768px, a third at 1024px, and a fourth at 1280px. [src:w3c-mediaqueries] [src:w3c-wcag-22]
drawing:
  kind: vega_lite
  params:
    spec:
      title: Columns across viewport widths
      data:
        values:
        - width: "320px"
          cols: 1
        - width: "480px"
          cols: 1
        - width: "768px"
          cols: 2
        - width: "1024px"
          cols: 3
        - width: "1280px"
          cols: 4
      mark: bar
      encoding:
        x:
          field: width
          type: nominal
          sort: null
          title: Viewport width
        "y":
          field: cols
          type: quantitative
          title: Grid columns
  alt: Bar chart of grid column counts stepping up from one column on narrow viewports to four columns on wide viewports.
```

![Bar chart of grid column counts stepping up from one column on narrow viewports to four columns on wide viewports.](./assets/diagrams/media-queries-and-container-queries-picture-1.svg)

## Why it works

A single page often renders the same card component in two places at once: full width inside main and narrow inside an aside sidebar. Viewport @media queries evaluate only the 1280px viewport width and apply the same rule to both slots. Container queries evaluate each card's own enclosing wrapper width instead, so the same CSS applies one layout inside main and another inside aside. [src:w3c-contain] [src:webdev-css]

## The rule

Write single-column base styles first, add viewport breakpoints with @media (min-width: ...) in rem for page shells, and use container-type: inline-size with @container rules so reusable components adapt to their parent wrapper. [src:w3c-mediaqueries] [src:w3c-contain]

## How to do it

1. Build and test the default single-column layout at 320px wide with zero horizontal scrolling (including max-width: 100%; height: auto on images) before writing any breakpoint. [src:w3c-wcag-22]
2. Add mobile-first @media (min-width: 48rem) and @media (min-width: 64rem) rules to expand page-level Grid tracks where content actually has room. [src:w3c-mediaqueries]
3. Put container-type: inline-size on a component's wrapper (not on the queried child itself) so @container queries measure the wrapper width. [src:w3c-contain]
4. Write @container (min-width: 28rem) rules to shift a card from vertical stack to horizontal two-column layout whenever its slot is wide enough. [src:w3c-contain]

## Worked example

```quarry-example
- id: html-and-css/responsive-design-and-polish/media-queries-and-container-queries/page-and-card-queries
  title: Mobile-first page grid with a container-queried weather card
  code: |-
    <style>
      .layout {
        display: grid;
        grid-template-columns: 1fr;
        gap: 1.5rem;
      }
      @media (min-width: 48rem) {
        .layout { grid-template-columns: 2fr 1fr; }
      }

      .card-slot {
        container-type: inline-size;
        container-name: card;
      }
      .weather-card {
        display: grid;
        grid-template-columns: 1fr;
        gap: 0.75rem;
      }
      .weather-card img {
        display: block;
        max-width: 100%;
        height: auto;
      }
      @container card (min-width: 28rem) {
        .weather-card { grid-template-columns: 10rem 1fr; align-items: center; }
      }
    </style>

    <div class="layout">
      <main class="card-slot">
        <article class="weather-card">
          <img src="/images/buoy.jpg" width="320" height="200" alt="North Harbor buoy">
          <div><h2>North Harbor</h2><p>High tide 2.4 m at 07:15 UTC.</p></div>
        </article>
      </main>
      <aside class="card-slot">
        <article class="weather-card">
          <img src="/images/jetty.jpg" width="320" height="200" alt="South Jetty">
          <div><h2>South Jetty</h2><p>Low tide 0.6 m at 13:40 UTC.</p></div>
        </article>
      </aside>
    </div>
  stdin: ""
  output: |-
    At 320px and 390px viewports: .layout is 1 column; both .weather-card elements stack vertically and images scale via max-width: 100% with no horizontal scrolling
    At 1024px viewport: .layout splits 2fr / 1fr; main's slot (over 448px / 28rem) switches to side-by-side 10rem + 1fr with the image constrained to the 10rem track, while aside's slot (under 448px) stays stacked [src:w3c-mediaqueries] [src:w3c-contain]
  text: 'The same .weather-card HTML and CSS renders horizontally in the wide main slot and stacked in the narrow sidebar slot simultaneously on a 1024px desktop screen, while max-width: 100% and height: auto constrain the 320px-wide images to both the 320px viewport and the 10rem column. [src:w3c-mediaqueries] [src:w3c-contain]'
```

## Trace

```quarry-trace
caption: Trace both @media and @container query matches at two viewport widths. [src:w3c-mediaqueries] [src:w3c-contain]
columns:
- Viewport
- '@media (min-width: 48rem)'
- Main card vs Aside card
rows:
- cells:
  - "390px phone"
  - False (390px < 768px)
  - Both slots < 448px -> both stacked
  text: 'The single-column page shell gives each card the full container width and scales images via max-width: 100%. [src:w3c-mediaqueries]'
- cells:
  - "1024px desktop (main slot ~640px)"
  - True (1024px >= 768px)
  - Main slot >= 448px -> horizontal card
  text: '@container card matches because main''s inline size exceeds 28rem. [src:w3c-contain]'
- cells:
  - "1024px desktop (aside slot ~320px)"
  - True (1024px >= 768px)
  - Aside slot < 448px -> stacked card
  text: Same .weather-card rule stays vertical inside the narrower sidebar. [src:w3c-contain]
```

## The trap

An element cannot query its own container size: putting container-type: inline-size directly on .weather-card and then styling .weather-card inside @container will never match. Always place container-type on the outer wrapper element and style its descendants inside @container. Also avoid container-type: size unless the wrapper has an explicit height, because size containment collapses auto height to 0. [src:w3c-contain]

## Quick checks

```quarry-quick
- id: html-and-css/responsive-design-and-polish/media-queries-and-container-queries/qc-container-target
  q: 'You set container-type: inline-size directly on .card and write @container (min-width: 30rem) { .card { display: flex; } }. Why does the rule never take effect?'
  a: A container query only matches descendants of a query container, never the query container element itself.
  why: 'Querying an element''s own size would create a layout feedback loop; place container-type: inline-size on a parent wrapper around .card instead.'
  cite: w3c-contain
- id: html-and-css/responsive-design-and-polish/media-queries-and-container-queries/qc-mobile-first
  q: Under WCAG 2.2 Reflow (Success Criterion 1.4.10), what minimum CSS viewport width must a standard web page display at without requiring two-dimensional scrolling?
  a: "320 CSS pixels wide."
  why: WCAG 2.2 Reflow (Success Criterion 1.4.10) requires content to display at 320 CSS pixels wide without requiring scrolling in two dimensions, except for parts requiring two-dimensional layout such as data tables or maps.
  cite: w3c-wcag-22
```
