---
id: d3cea66b-709a-573a-9e4e-7f41f9bbdc14
slug: fill-an-and-table
title: Fill an AND table
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/reason-with-true-and-false/fill-an-and-table
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-python-313-boolean
    publisher: Python Software Foundation
    title: Python 3.13 documentation, Built-in Types
    url: https://docs.python.org/3.13/builtins/stdtypes.html#boolean-operations-and-or-not
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: psf-python-313-bool-type
    publisher: Python Software Foundation
    title: Python 3.13 documentation, Built-in Types — Boolean Type
    url: https://docs.python.org/3.13/builtins/stdtypes.html#boolean-type-bool
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: openstax-truth-tables
    publisher: OpenStax
    title: Contemporary Mathematics, 2.3 Constructing Truth Tables
    url: https://openstax.org/books/contemporary-mathematics/pages/2-3-constructing-truth-tables
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
---

# Fill an AND table

## In plain words

Imagine a pottery studio pickup desk. The clerk hands over a piece only when the visitor has the receipt and their name matches the name on the tag. Each thing the clerk checks is a condition. Call the conditions A (receipt present) and B (name matches).

The answer to each check is an input. As on the returns cart, write the two Boolean values on paper: `true` for yes and `false` for no. [src:psf-python-313-bool-type] Read A AND B as “Are both checks true?” [src:openstax-truth-tables]

## Picture

```quarry-visual
caption: Only the row with both checks true gives true for AND.
alt: Receipt and Name list the pairs false/false, false/true, true/false and true/true. AND gives false, false, false and true, in that order. The last row is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Receipt
    - Name
    - A AND B
    rows:
    - - "false"
      - "false"
      - "false"
    - - "false"
      - "true"
      - "false"
    - - "true"
      - "false"
      - "false"
    - - "true"
      - "true"
      - "true"
    focus:
    - 4
  alt: Receipt and Name list the pairs false/false, false/true, true/false and true/true. AND gives false, false, false and true, in that order. The last row is marked.
```

![Receipt and Name list the pairs false/false, false/true, true/false and true/true. AND gives false, false, false and true, in that order. The last row is marked.](./assets/diagrams/fill-an-and-table-picture-1.svg)

## Why it works

With A `false`, B can be `false` or `true`. With A `true`, B has the same two choices. Listing both choices for each value of A gives four rows and covers every pair. [src:openstax-truth-tables]

The visitor can give their name even without a receipt, so the clerk can check B either way. The table assumes both answers are known and stay fixed for that row. If the tag is unreadable, the name check is undecided and the table has no row for it.

## The rule

A AND B gives `true` only when A and B are both `true`. If either input is `false`, the result is `false`. [src:psf-python-313-boolean] [src:openstax-truth-tables]

## How to do it

1. Draw three columns. Label them A (receipt present), B (name matches) and A AND B (result). Make four rows beneath the labels.
2. From top to bottom, write `false/false`, `false/true`, `true/false`, `true/true`. In each pair, put the first value under A and the second under B. Use only `true` and `false` for the inputs. Leave the four result spaces blank.
3. Start at the top and work down. Tick each input that is `true`. Write `true` in the result column if the row has two ticks. Write `false` if it has fewer.
4. Stop when every row has a result.

## Trace

```quarry-trace
caption: Work the receipt and name checks
columns:
- A
- B
- A AND B
rows:
- cells:
  - "false"
  - "false"
  - "false"
  text: Neither check passes.
- cells:
  - "false"
  - "true"
  - "false"
  text: Only the name check passes.
- cells:
  - "true"
  - "false"
  - "false"
  text: Only the receipt check passes.
- cells:
  - "true"
  - "true"
  - "true"
  text: Both checks pass. This row appears in both the receipt-present list and the name-match list.
```

## The trap

Suppose a visitor has a receipt and gives a name that differs from the tag. Only A gets a tick. That row gives `false`, so the piece stays at the desk.

## Quick checks

```quarry-quick
- id: computer-science-foundations/reason-with-true-and-false/fill-an-and-table/pottery-matching-name-no-receipt
  q: The name matches the tag, and the visitor has no receipt. Which input is false, and what is A AND B?
  a: A is false. A AND B is false.
  why: The name check passes. The receipt check also has to pass for AND to give true.
  cite: psf-python-313-boolean
- id: computer-science-foundations/reason-with-true-and-false/fill-an-and-table/school-drum-no-sticks
  q: Suppose a school drummer needs both a drum and sticks. Drum present is true and sticks present is false. What does AND give?
  a: "false"
  why: The missing sticks leave only one check true. AND needs both.
  cite: psf-python-313-boolean
```
