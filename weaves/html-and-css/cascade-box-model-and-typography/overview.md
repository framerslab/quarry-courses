---
id: f9800098-b5d9-59a3-b26a-3196ea04b32d
slug: overview
title: Cascade, box model and typography
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: html-and-css/cascade-box-model-and-typography
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - selectors-specificity-and-devtools
  - custom-properties-and-color-contrast
  - box-model-sizing-and-units
  - typography-surfaces-borders-and-overflow
---

# Cascade, box model and typography

## The story

Learn how CSS matches HTML elements, resolves conflicting declarations through layers and specificity, stores reusable design tokens in custom properties, measures every box predictably, and shapes readable typography and visual surfaces.

## Vocabulary

```quarry-vocab
- id: html-and-css/cascade-box-model-and-typography/term/cascade
  term: Cascade
  plain: The algorithm a browser follows to pick one winning CSS value when multiple rules target the same element and property.
- id: html-and-css/cascade-box-model-and-typography/term/specificity
  term: Specificity
  plain: A three-part weight (a, b, c) counting ID selectors, class/attribute/pseudo-class selectors, and type/pseudo-element selectors to break ties within the same cascade layer.
- id: html-and-css/cascade-box-model-and-typography/term/custom-property
  term: Custom property
  plain: An author-defined CSS variable whose name begins with -- and whose inherited value is read anywhere inside a declaration with var().
- id: html-and-css/cascade-box-model-and-typography/term/contrast-ratio
  term: Contrast ratio
  plain: The relative luminance ratio between foreground ink and its background surface, ranging from 1:1 (identical colors) to 21:1 (black on white).
- id: html-and-css/cascade-box-model-and-typography/term/box-model
  term: Box model
  plain: 'The four nested rectangular areas rendered for every HTML element: content inside, surrounded by padding, border, and outer margin.'
- id: html-and-css/cascade-box-model-and-typography/term/margin-collapse
  term: Margin collapse
  plain: The normal block-flow behavior where eligible adjoining vertical margins merge into a single space equal to the sum of the largest positive margin and the most negative margin, using zero for either when absent.
```
