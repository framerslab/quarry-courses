---
id: ac5a4ca9-88e8-5558-abea-80415e582c4f
slug: custom-properties-and-color-contrast
title: Custom properties and contrast
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: html-and-css/cascade-box-model-and-typography/custom-properties-and-color-contrast
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: w3c-variables
    publisher: W3C
    title: CSS Custom Properties for Cascading Variables Module Level 1
    url: https://www.w3.org/TR/css-variables-1/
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

# Custom properties and contrast

## In plain words

CSS custom properties store reusable values such as colors and spacing as inherited variables prefixed with two hyphens and read through var(). Semantic color tokens hold the foreground and surface pairs checked against WCAG 2.2 contrast ratios (at least 4.5:1 for normal text and 3:1 for large text and UI boundaries). [src:w3c-variables] [src:w3c-wcag-22]

Custom property names begin with two hyphens and are case-sensitive identifiers, so --brand-ink and --Brand-Ink are two separate variables. Define global tokens on :root so every element inherits them, and pass a fallback as the second argument of var(--accent, #164b35) in case a token is unset. Custom properties inherit down the DOM tree and follow normal cascade rules, so redefining a variable on a section overrides it for every descendant. [src:w3c-variables]

In a six-digit hex color such as #164b35, each pair of hex digits encodes one 8-bit red, green, or blue channel from 00 to ff. Modern CSS also supports functional rgb(), hsl(), and perceptually uniform oklch() notations. Always check the luminance contrast between foreground and surface tokens: WCAG 2.2 AA requires 4.5:1 for body text, 3:1 for large text (at least 24px regular or 18.66px bold) and interactive component borders, and AAA raises body text to 7:1. [src:w3c-wcag-22] [src:webdev-css]

## Picture

```quarry-visual
caption: Normal body text needs at least 4.5:1 contrast; AAA requires 7:1. [src:w3c-wcag-22]
alt: 'Bar chart of contrast ratios: Large AA at 3, Text AA at 4.5, Text AAA at 7, and Dark ink at 17.0, with a solid horizontal threshold line at 4.5.'
text: 'The solid rule marks the 4.5:1 WCAG 2.2 AA minimum for regular body text; #14171c ink on #faf8f6 paper computes to approximately 16.96:1 (17.0:1 rounded to one decimal), above the 7:1 AAA threshold. [src:w3c-wcag-22]'
drawing:
  kind: vega_lite
  params:
    spec:
      title: WCAG contrast ratio thresholds
      data:
        values:
        - level: Large AA
          ratio: 3
        - level: Text AA
          ratio: 4.5
        - level: Text AAA
          ratio: 7
        - level: Dark ink
          ratio: 16.96
      layer:
      - mark: bar
        encoding:
          x:
            field: level
            type: nominal
            title: Contrast benchmark
          "y":
            field: ratio
            type: quantitative
            title: Ratio (:1)
      - mark: rule
        data:
          values:
          - ratio: 4.5
        encoding:
          "y":
            field: ratio
            type: quantitative
  alt: Bar chart showing Large AA 3, Text AA 4.5, Text AAA 7, and Dark ink 17.0 with a solid horizontal rule at 4.5.
```

![Bar chart showing Large AA 3, Text AA 4.5, Text AAA 7, and Dark ink 17.0 with a solid horizontal rule at 4.5.](./assets/diagrams/custom-properties-and-color-contrast-picture-1.svg)

## Why it works

Hard-coding hex colors across dozens of rules duplicates each color value wherever it appears. Defining semantic tokens such as --surface and --ink on :root stores each theme color in one declaration block that every component inherits via var(). [src:w3c-variables] [src:w3c-wcag-22]

## The rule

Define semantic tokens with --name on :root, consume them via var(--name, fallback), remember that custom properties are case-sensitive and inherited, and verify at least 4.5:1 contrast for normal text and 3:1 for large text and UI controls. [src:w3c-variables] [src:w3c-wcag-22]

## How to do it

1. Declare palette and semantic surface/ink custom properties inside :root at the top of your stylesheet. [src:w3c-variables]
2. Read tokens with var(--ink) and supply a fallback like var(--accent, #164b35) where a token may be optional. [src:w3c-variables]
3. Override tokens on a scoped class (such as .callout) rather than duplicating every component rule. [src:w3c-variables]
4. Inspect computed foreground and background pairs in browser DevTools contrast checker to confirm 4.5:1 or higher for body text. [src:w3c-wcag-22] [src:webdev-css]

## Worked example

```quarry-example
- id: html-and-css/cascade-box-model-and-typography/custom-properties-and-color-contrast/tokens-and-scope
  title: Root tokens, scoped token override, and high-contrast surfaces
  code: |-
    <style>
      :root {
        --surface: #faf8f6;
        --ink: #14171c;
        --accent: #164b35;
      }

      .card {
        background: var(--surface);
        color: var(--ink);
        border: 2px solid var(--accent);
      }

      .card-invert {
        --surface: #14171c;
        --ink: #faf8f6;
        --accent: #a8d3b8;
      }
    </style>

    <section class="card">
      <h2>Daylight reading</h2>
      <p>Contrast between #14171c and #faf8f6 exceeds 15:1.</p>
    </section>
    <section class="card card-invert">
      <h2>Night panel</h2>
      <p>Scoped custom properties invert the card without rewriting .card.</p>
    </section>
  stdin: ""
  output: ".card computed: background #faf8f6, color #14171c (text contrast ~16.96:1, rounding to 17.0:1, AAA pass)\n.card.card-invert computed: background #14171c, color #faf8f6 (text contrast ~16.96:1, rounding to 17.0:1, AAA pass), border #a8d3b8 (border contrast ~10.84:1, rounding to 10.8:1)"
  text: The .card rule reads --surface, --ink, and --accent once; adding .card-invert redefines those three custom properties on the element so the same .card declarations resolve to high-contrast dark tokens. [src:w3c-variables] [src:w3c-wcag-22]
```

## Trace

```quarry-trace
caption: Trace custom property resolution and contrast checks across four pairs. [src:w3c-variables] [src:w3c-wcag-22]
columns:
- Declaration
- Resolved value
- WCAG AA check
rows:
- cells:
  - 'color: var(--ink) on #faf8f6'
  - '#14171c'
  - Pass (~16.96:1, 17.0:1 rounded >= 4.5:1)
  text: Inherits --ink from :root with strong dark-on-light contrast (~16.96:1, rounding to 17.0:1). [src:w3c-variables] [src:w3c-wcag-22]
- cells:
  - 'color: var(--muted, #555555)'
  - '#555555'
  - 'Pass (~7.04:1, 7.0:1 rounded on #faf8f6)'
  text: Undefined --muted falls back to the second argument of var(), reaching ~7.04:1 (7.0:1 rounded). [src:w3c-variables] [src:w3c-wcag-22]
- cells:
  - 'color: #999999 on #ffffff'
  - '#999999'
  - Fail (2.8:1 < 4.5:1)
  text: Light gray placeholder-style text fails even the 3:1 large text threshold. [src:w3c-wcag-22]
- cells:
  - 'color: var(--Ink) when --ink set'
  - Invalid at computed-value time
  - Falls back to inherited color
  text: Custom property names are case-sensitive, so --Ink does not match --ink. [src:w3c-variables]
```

## The trap

Do not confuse CSS custom properties with build-time preprocessor variables: because var() resolves at computed-value time in the browser, an invalid value like color: var(--spacing-md) (where --spacing-md is 16px) does not fall back to an earlier color declaration in the same rule; instead the property becomes unset (inherited or initial). [src:w3c-variables]

## Quick checks

```quarry-quick
- id: html-and-css/cascade-box-model-and-typography/custom-properties-and-color-contrast/qc-case-sensitivity
  q: ':root defines --accent: #164b35; and a rule writes color: var(--Accent, #222222);. What color does the rule resolve to?'
  a: '#222222 (the fallback value).'
  why: 'Custom property names are case-sensitive, so --Accent is undefined and var() uses its fallback argument #222222.'
  cite: w3c-variables
- id: html-and-css/cascade-box-model-and-typography/custom-properties-and-color-contrast/qc-wcag-normal
  q: What minimum contrast ratio does WCAG 2.2 Level AA require for normal body text, and what ratio does it require for large text?
  a: At least 4.5:1 for normal text and at least 3:1 for large text.
  why: WCAG 2.2 Success Criterion 1.4.3 sets 4.5:1 for standard body text and relaxes the minimum to 3:1 for large-scale text.
  cite: w3c-wcag-22
```
