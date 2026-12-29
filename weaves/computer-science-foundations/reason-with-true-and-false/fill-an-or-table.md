---
id: "6da1c0ad-d02c-57d4-a70e-d30fdc5c2b5a"
slug: fill-an-or-table
title: Fill an OR table
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/reason-with-true-and-false/fill-an-or-table
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-python-313-or
    publisher: Python Software Foundation
    title: 'Built-in Types: Boolean Operations (Python 3.13)'
    url: https://docs.python.org/3.13/builtins/stdtypes.html#boolean-operations-and-or-not
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: openstax-truth-tables
    publisher: OpenStax
    title: Contemporary Mathematics, 2.3 Constructing Truth Tables
    url: https://openstax.org/books/contemporary-mathematics/pages/2-3-constructing-truth-tables
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
  - id: uw-boolean-logic
    publisher: University of Washington
    title: 'CSE 390B, Winter 2022: Boolean Logic and Functions'
    url: https://courses.cs.washington.edu/courses/cse390b/22wi/readings/boolean_logic.html
    accessed: "2026-12-25"
    license: All rights reserved
---

# Fill an OR table

## In plain words

Imagine an apartment resident who can report a broken light by phone, by email, or by both. In this example, any of those choices counts as a report.

Let **A** mean “phoned” and **B** mean “emailed.” As in the AND table, these are the **inputs**, the facts you start with. Write **true** if the resident used that method and **false** if they didn't. They are the same two **Boolean** values as in that table. [src:uw-boolean-logic]

Read **A OR B** as “Did the resident phone, email, or do both?” Write the answer under **Reported**. Here one report is enough and both reports count. That's what **inclusive** means in **inclusive OR**. [src:openstax-truth-tables]

## Picture

```quarry-visual
caption: Fill the Reported column using inclusive OR.
alt: The Phoned and Emailed columns show false/false, false/true, true/false and true/true. The Reported column is blank. The last row, with both inputs true, is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Phoned
    - Emailed
    - Reported
    rows:
    - - "false"
      - "false"
      - ""
    - - "false"
      - "true"
      - ""
    - - "true"
      - "false"
      - ""
    - - "true"
      - "true"
      - ""
    focus:
    - 4
  alt: The Phoned and Emailed columns show false/false, false/true, true/false and true/true. The Reported column is blank. The last row, with both inputs true, is marked.
```

![The Phoned and Emailed columns show false/false, false/true, true/false and true/true. The Reported column is blank. The last row, with both inputs true, is marked.](./assets/diagrams/fill-an-or-table-picture-1.svg)

## Why it works

If the resident phoned, you already have a report, whatever B says. If the resident didn't phone, the answer depends on whether they emailed. In that case, B already gives you the value to write in Reported. [src:psf-python-313-or]

## The rule

For two Boolean inputs, **A OR B** gives true if at least one input is true. It gives false if both are false. [src:psf-python-313-or] [src:openstax-truth-tables]

Assume both input values are known and refer to the same light. The paper model answers whether the resident made a report. Delivery, reading the report, and repairing the light are outside the model.

## How to do it

1. Draw the table on paper with A on the left, B in the middle, and Reported on the right.
2. Write the input pairs from top to bottom. Write false and false, false and true, true and false, then true and true. Start with all four Reported spaces blank.
3. Start at the top. Read A first. If A is true, write true in Reported. If A is false, read B and copy it into Reported.
4. Move down one row at a time. Stop when every Reported space has a value.

## Trace

```quarry-trace
caption: Work the light report table
columns:
- A
- B
- Reported
rows:
- cells:
  - "false"
  - "false"
  - "false"
  text: No call and no email. The true-input count is zero.
- cells:
  - "false"
  - "true"
  - "true"
  text: The email counts as a report.
- cells:
  - "true"
  - "false"
  - "true"
  text: The phone call counts as a report.
- cells:
  - "true"
  - "true"
  - "true"
  text: Both count. Counting true inputs gives 0, 1, 1, 2, so all but the first row qualify.
```

## The trap

Suppose the resident phones and then emails. Does the email cancel the phone report? The phone report still counts after the email, so keep Reported true in the marked last row, where both inputs are true.

## Quick checks

```quarry-quick
- id: computer-science-foundations/reason-with-true-and-false/fill-an-or-table/light-report-both-true
  q: In one row, Reported is false. What do you know about the phone and the email?
  a: The resident did neither. Both inputs are false.
  why: One true input would make Reported true. Only two false inputs give false.
  cite: psf-python-313-or
- id: computer-science-foundations/reason-with-true-and-false/fill-an-or-table/stencil-right-drawer
  q: A class looks in two supply drawers for a stencil. Their stencil is a sheet with a star-shaped hole for tracing a star. A means the left drawer has it. B means the right drawer has it. If A is false and B is true, what is A OR B?
  a: "true"
  why: The right drawer has the stencil, so at least one drawer has it.
  cite: psf-python-313-or
```
