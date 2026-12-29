---
id: f6363286-2e2d-5665-b370-d41d133e34a1
slug: box-model-sizing-and-units
title: Box model sizing and CSS units
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: html-and-css/cascade-box-model-and-typography/box-model-sizing-and-units
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: w3c-box
    publisher: W3C
    title: CSS Box Model Module Level 3
    url: https://www.w3.org/TR/css-box-3/
    accessed: "2026-12-09"
  - id: w3c-sizing
    publisher: W3C
    title: CSS Box Sizing Module Level 3
    url: https://www.w3.org/TR/css-sizing-3/
    accessed: "2026-12-09"
  - id: w3c-values
    publisher: W3C
    title: CSS Values and Units Module Level 4
    url: https://www.w3.org/TR/css-values-4/
    accessed: "2026-12-09"
---

# Box model sizing and CSS units

## In plain words

Every rendered HTML element generates a rectangular box made of content, padding, border, and margin. Switching box-sizing to border-box applies declared width and height to the border box (content plus padding and border, with the content size flooring at zero if padding and border exceed the declared size), and relative units such as rem, percentages, and viewport units compute lengths from the root font size, parent box, or viewport dimensions. [src:w3c-box] [src:w3c-sizing]

Under the browser default box-sizing: content-box, width sets only the inner content area, so adding padding and border pushes the visible box wider than the number you typed. Setting box-sizing to border-box in a universal reset selector applies declared width and height to the border box, so padding and border fit inside the declared size as long as they do not exceed it (otherwise the content size floors at zero and the border box grows). In normal block flow, eligible adjoining vertical margins collapse rather than adding together: collapsed margins equal the sum of the largest positive margin and the most negative margin, using zero for either when absent (so all-nonnegative margins collapse to the largest margin and all-negative margins collapse to the most negative margin), whereas margins inside Flexbox or Grid containers never collapse. [src:w3c-box] [src:w3c-sizing]

Spacing scales stored in custom properties measured in rem compute relative to the root html font size. Use rem (relative to root html font size, 16px by default) for font sizes and spacing, em when padding should scale with a component's own font size, % for parent-relative widths, vw and dvh for viewport-tied dimensions, and px for fixed hairlines such as 1px or 2px borders. [src:w3c-values]

## Picture

```quarry-visual
caption: border-box keeps total width at 200px; content-box expands it to 248px. [src:w3c-sizing]
alt: Grouped bar chart comparing content-box (Total 248px, Content 200px) with border-box (Total 200px, Content 152px) for a box with width 200px, padding 20px, and border 4px.
text: With width 200px, 20px left and right padding (40px), and 4px left and right borders (8px), content-box renders 248px wide while border-box stays exactly 200px wide with a 152px content area. [src:w3c-sizing]
drawing:
  kind: vega_lite
  params:
    spec:
      title: "200px box: content-box vs border-box"
      data:
        values:
        - mode: content
          part: Total
          px: 248
        - mode: content
          part: Content
          px: 200
        - mode: border
          part: Total
          px: 200
        - mode: border
          part: Content
          px: 152
      mark: bar
      encoding:
        x:
          field: mode
          type: nominal
          sort: null
          title: box-sizing mode
        xOffset:
          field: part
        "y":
          field: px
          type: quantitative
          title: Width (px)
        color:
          field: part
          type: nominal
  alt: 'Grouped bar chart: content mode has Total 248px and Content 200px; border mode has Total 200px and Content 152px.'
```

![Grouped bar chart: content mode has Total 248px and Content 200px; border mode has Total 200px and Content 152px.](./assets/diagrams/box-model-sizing-and-units-picture-1.svg)

## Why it works

Two 50% columns under content-box with 16px of padding each compute to 100% plus 64px, exceeding their parent width. With border-box, padding and border fit within each declared width as long as they do not exceed it (if they do, the content area floors at zero and the border box grows), and rem lengths compute from the root html font size set by the browser or user. [src:w3c-sizing] [src:w3c-values]

## The rule

Apply box-sizing: border-box across elements and pseudo-elements so specified width and height target the border box (when padding plus border exceeds the specified size, the content size floors at zero and the border box grows rather than bounding padding and border); use rem for scalable text and spacing, % or fr for container splits, and remember that eligible adjoining vertical margins collapse by adding the largest positive margin and the most negative margin, using zero for either when absent (so all-nonnegative margins collapse to the largest margin and all-negative margins collapse to the most negative margin). [src:w3c-box] [src:w3c-sizing] [src:w3c-values]

## How to do it

1. Add *, *::before, *::after { box-sizing: border-box; } inside your base CSS layer. [src:w3c-sizing]
2. Set font sizes and spacing tokens in rem so lengths compute from the root html font size. [src:w3c-values]
3. Use logical properties such as margin-block and padding-inline to map margins and padding to the active writing direction. [src:w3c-box]
4. Inspect the Box Model diagram in DevTools to verify the computed content, padding, border, and margin dimensions in pixels. [src:w3c-box]

## Worked example

```quarry-example
- id: html-and-css/cascade-box-model-and-typography/box-model-sizing-and-units/border-box-comparison
  title: Comparing content-box and border-box on identical dimensions
  code: |-
    <style>
      .box {
        width: 200px;
        padding: 20px;
        border: 4px solid #164b35;
        margin-block: 1.5rem;
      }
      .legacy { box-sizing: content-box; }
      .modern { box-sizing: border-box; }
    </style>

    <div class="box legacy">Content stays 200px; outer box grows to 248px.</div>
    <div class="box modern">Outer box stays 200px; content shrinks to 152px.</div>
  stdin: ""
  output: ".legacy outer border box: 248px wide (200 + 20*2 + 4*2)\n.modern outer border box: 200px wide (content 152 + 20*2 + 4*2)\nVertical gap between the two stacked blocks: 24px (1.5rem collapsed, not 48px)"
  text: Both boxes declare width 200px, padding 20px, and border 4px; border-box holds the visible box to 200px, and the touching 1.5rem top and bottom margins collapse to a single 24px gap at 16px root font size. [src:w3c-box] [src:w3c-sizing]
```

## Trace

```quarry-trace
caption: Trace box width and CSS length unit values at a 16px root font size and 1000px viewport. [src:w3c-sizing] [src:w3c-values]
columns:
- CSS declaration
- Reference basis
- Computed pixels
rows:
- cells:
  - 'width: 200px (content-box) + 20px pad + 4px border'
  - Content area only
  - "248px outer width"
  text: Adds left and right padding (40px) plus borders (8px) outside width. [src:w3c-sizing]
- cells:
  - 'width: 200px (border-box) + 20px pad + 4px border'
  - Border box edge
  - "200px outer width (152px content)"
  text: Subtracts padding and border from 200px to size the inner content. [src:w3c-sizing]
- cells:
  - 'padding: 1.25rem'
  - Root html 16px
  - "20px"
  text: "1.25 times 16px equals 20px regardless of parent font size. [src:w3c-values]"
- cells:
  - 'width: 50vw'
  - "1000px viewport width (for vw)"
  - "500px"
  text: "1vw equals 1% of the large viewport width, subject to applicable scrollbar adjustments, so 50vw computes to 500px when the width used for viewport units is 1000px. [src:w3c-values]"
```

## The trap

Nesting font-size in em compounds exponentially: a list item set to 1.2em inside a list set to 1.2em computes to 1.44 times the parent size, and three nested lists balloon to 1.728 times. Use rem for font sizes so every level reads from the single root html size, and reserve em for component padding that should track that element's own font size. [src:w3c-values]

## Quick checks

```quarry-quick
- id: html-and-css/cascade-box-model-and-typography/box-model-sizing-and-units/qc-border-box-math
  q: 'An element has box-sizing: border-box, width: 300px, padding: 16px, and border: 2px solid. What is its rendered border-box width, and what is its inner content width?'
  a: Rendered border-box width is 300px; inner content width is 264px.
  why: Under border-box, width targets the border box (300px); subtracting both sides of padding (32px) and border (4px) leaves 300 - 36 = 264px for content because padding plus border does not exceed 300px.
  cite: w3c-sizing
- id: html-and-css/cascade-box-model-and-typography/box-model-sizing-and-units/qc-margin-collapse
  q: 'In normal block flow, paragraph A has margin-bottom: 24px and the immediately following paragraph B has margin-top: 16px. How many pixels separate their border edges?'
  a: "24px."
  why: Eligible adjoining nonnegative vertical margins in normal block flow collapse to the larger of the two values (max(24, 16) = 24px) instead of adding to 40px.
  cite: w3c-box
```
