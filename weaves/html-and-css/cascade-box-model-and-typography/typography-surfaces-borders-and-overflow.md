---
id: d90a667b-5720-5023-ab21-3e70a89c19ef
slug: typography-surfaces-borders-and-overflow
title: Typography, surfaces and overflow
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: html-and-css/cascade-box-model-and-typography/typography-surfaces-borders-and-overflow
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: w3c-backgrounds
    publisher: W3C
    title: CSS Backgrounds and Borders Module Level 3
    url: https://www.w3.org/TR/css-backgrounds-3/
    accessed: "2026-12-09"
  - id: w3c-overflow
    publisher: W3C
    title: CSS Overflow Module Level 3
    url: https://www.w3.org/TR/css-overflow-3/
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

# Typography, surfaces and overflow

## In plain words

CSS typography declarations configure a fallback font stack, unitless line-height, a line measure bounded in ch units (such as 60ch to 70ch), and rem font sizing. Surface properties combine background, border, border-radius, box-shadow, explicit overflow behavior, and object-fit image framing. [src:w3c-backgrounds] [src:w3c-overflow]

A rem-based type scale paired with max-width in ch units bounds line lengths by character width. Setting line-height as a unitless multiplier such as 1.5 or 1.6 causes headings and body paragraphs to inherit the ratio rather than a fixed pixel gap, and clamp(1.75rem, 3vw + 1rem, 2.5rem) interpolates heading sizes across viewports while preserving zoom scaling via the rem term. End font-family with a generic fallback such as sans-serif, serif, or monospace. [src:w3c-wcag-22] [src:webdev-css]

Choose text and background surface tokens that meet at least 4.5:1 contrast on every card. [src:w3c-wcag-22] Shape panels with border, border-radius, and subtle box-shadow, control overflowing content with overflow: auto or overflow-wrap: break-word instead of hiding text with overflow: hidden, and pair aspect-ratio with object-fit: cover on responsive photos so the browser crops rather than stretches the image. [src:w3c-backgrounds] [src:w3c-overflow]

## Picture

```quarry-visual
caption: A clear rem type scale keeps body text at 18px and steps cleanly up to H1. [src:w3c-wcag-22]
alt: 'Bar chart of computed font sizes in pixels at a 16px root: Small 14px, Body 18px, Lead 22px, H2 28px, and H1 40px, with a solid rule at 18px.'
text: The scale runs from 0.875rem (14px) to 2.5rem (40px) at a 16px root and multiplies proportionally whenever the root font size changes. [src:w3c-wcag-22]
drawing:
  kind: vega_lite
  params:
    spec:
      title: Type scale in px at 16px root
      data:
        values:
        - role: Small
          px: 14
        - role: Body
          px: 18
        - role: Lead
          px: 22
        - role: H2
          px: 28
        - role: H1
          px: 40
      layer:
      - mark: bar
        encoding:
          x:
            field: role
            type: nominal
            title: Text role
          "y":
            field: px
            type: quantitative
            title: Size (px)
      - mark: rule
        data:
          values:
          - px: 18
        encoding:
          "y":
            field: px
            type: quantitative
  alt: Bar chart showing Small 14px, Body 18px, Lead 22px, H2 28px, and H1 40px with a solid horizontal line at 18px.
```

![Bar chart showing Small 14px, Body 18px, Lead 22px, H2 28px, and H1 40px with a solid horizontal line at 18px.](./assets/diagrams/typography-surfaces-borders-and-overflow-picture-1.svg)

## Why it works

Unbounded paragraphs span the full width of wide viewports, and fixed-height boxes with overflow: hidden clip enlarged text when a visitor zooms to 200%. Unitless line-height multiplies each heading's own font size, max-width in ch caps line width, and object-fit: cover preserves an image's intrinsic aspect ratio inside a fixed frame. [src:w3c-overflow] [src:w3c-wcag-22]

## The rule

Use a fallback font stack, unitless line-height (around 1.5 for body), a 60ch to 70ch prose max-width, overflow: auto or wrap instead of silent clipping, and aspect-ratio with object-fit: cover to frame responsive images without stretching. [src:w3c-backgrounds] [src:w3c-overflow] [src:w3c-wcag-22]

## How to do it

1. Set body font-family with a generic fallback, body font-size in rem (such as 1.125rem), and unitless line-height: 1.6. [src:webdev-css]
2. Limit prose column width with max-width: 65ch and allow long unbroken strings to wrap with overflow-wrap: break-word. [src:w3c-overflow]
3. Style cards with background, 1px border, border-radius, and subtle box-shadow using your custom property tokens. [src:w3c-backgrounds]
4. Frame cropped images with width: 100%, height: auto, aspect-ratio: 16 / 9, and object-fit: cover so aspect-ratio computes the height cleanly even when HTML width and height attributes are set. [src:webdev-css]

## Worked example

```quarry-example
- id: html-and-css/cascade-box-model-and-typography/typography-surfaces-borders-and-overflow/article-card-surface
  title: Readable article card with fluid heading, surface border, and object-fit image
  code: |-
    <style>
      :root {
        --surface: #faf8f6;
        --ink: #14171c;
        --border: #d2cbc0;
      }
      .story-card {
        max-width: 65ch;
        background: var(--surface);
        color: var(--ink);
        border: 1px solid var(--border);
        border-radius: 12px;
        box-shadow: 0 2px 8px rgb(20 23 28 / 0.08);
        overflow: clip;
      }
      .story-card img {
        display: block;
        width: 100%;
        height: auto;
        aspect-ratio: 16 / 9;
        object-fit: cover;
      }
      .story-body {
        padding: 1.25rem;
        font-family: system-ui, -apple-system, sans-serif;
        font-size: 1.125rem;
        line-height: 1.6;
        overflow-wrap: break-word;
      }
      .story-body h2 {
        font-size: clamp(1.375rem, 2vw + 1rem, 1.75rem);
        line-height: 1.25;
      }
    </style>

    <article class="story-card">
      <img src="/images/dock.jpg" width="800" height="600" alt="Fishing boats moored at dawn">
      <div class="story-body">
        <h2>Harbor morning log</h2>
        <p>Visibility stayed clear across the bay with gentle easterly gusts.</p>
      </div>
    </article>
  stdin: ""
  output: |-
    Card: 65ch max-width, rounded 12px border clipping the 16:9 cropped cover image cleanly
    Text: 18px body (line-height 28.8px), fluid h2 between 22px and 28px (line-height 1.25)
  text: 'overflow: clip trims the photo''s top corners to match border-radius: 12px without creating a scroll container, object-fit: cover crops the 4:3 source cleanly into 16:9, and unitless line-height scales proportionally for both body text and h2. [src:w3c-backgrounds] [src:w3c-overflow]'
```

## Trace

```quarry-trace
caption: Compare how CSS typography and image framing declarations behave under zoom and resize. [src:w3c-overflow] [src:w3c-wcag-22]
columns:
- Property setting
- Behavior on change
- Outcome
rows:
- cells:
  - 'line-height: 1.5 (unitless)'
  - Child h2 rises to 32px
  - h2 used line-height is 48px (computed value stays 1.5)
  text: The h2 has a used line height of 48px while its computed line-height value remains the unitless number 1.5. [src:w3c-wcag-22]
- cells:
  - 'line-height: 150% on body (16px)'
  - Child h2 rises to 32px
  - h2 inherits 24px (may overlap depending on font metrics and layout)
  text: Percentage line-height inherits the parent's computed 24px length; whether lines overlap depends on the font metrics and layout. [src:webdev-css]
- cells:
  - 'object-fit: cover on 16/9 img'
  - "4:3 photo placed in 16:9 box"
  - Crops top/bottom evenly; zero stretch
  text: Preserves natural aspect ratio while filling the entire box. [src:webdev-css]
- cells:
  - 'overflow: hidden + height: 80px'
  - Visitor zooms text to 200%
  - Any text extending below the 80px clipping boundary is hidden
  text: At 200% text zoom, any text extending below the 80px clipping boundary is hidden (whether clipping occurs depends on the resulting text layout); use min-height instead of a fixed pixel height on text blocks. [src:w3c-overflow] [src:w3c-wcag-22]
```

## The trap

Using a viewport-only clamp middle value without a rem component (such as font-size: 4vw alone) can prevent visitors from zooming text with browser controls, violating WCAG 2.2 Resize Text. Include a rem term like clamp(1.5rem, 2vw + 1rem, 2.5rem) and test at 200% browser zoom to verify text grows cleanly without clipping. [src:w3c-wcag-22]

## Quick checks

```quarry-quick
- id: html-and-css/cascade-box-model-and-typography/typography-surfaces-borders-and-overflow/qc-unitless-line-height
  q: 'Why is line-height: 1.5 preferred over line-height: 150% on the body element?'
  a: Unitless 1.5 inherits as a multiplier so larger headings scale their own line height, whereas 150% inherits the parent's computed pixel length and can make large headings overlap.
  why: In CSS inheritance, percentage line-height resolves to a fixed pixel length on the parent and passes that pixel length down, while a unitless number passes the scale factor itself.
  cite: webdev-css
- id: html-and-css/cascade-box-model-and-typography/typography-surfaces-borders-and-overflow/qc-object-fit
  q: A 4:3 photograph is placed inside a square 200px by 200px card thumbnail and appears squashed horizontally. Which CSS property fixes the distortion while filling the square?
  a: 'object-fit: cover;'
  why: 'object-fit: cover preserves the image''s intrinsic aspect ratio and crops the overflowing edges evenly so the image fills the entire box without stretching.'
  cite: webdev-css
```
