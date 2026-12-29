---
id: "923735bd-dc0f-5ca2-ba5b-d93026d36cae"
slug: check-two-rules
title: Check two rules against every input pair
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/reason-with-true-and-false/check-two-rules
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
    title: Built-in Types, Boolean Operations (Python 3.13)
    url: https://docs.python.org/3.13/builtins/stdtypes.html#boolean-operations-and-or-not
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: uw-boolean-logic
    publisher: University of Washington
    title: 'CSE 390B, Winter 2022: Boolean Logic and Functions'
    url: https://courses.cs.washington.edu/courses/cse390b/22wi/readings/boolean_logic.html
    accessed: "2026-12-25"
    license: All rights reserved
  - id: openstax-compound
    publisher: OpenStax
    title: Contemporary Mathematics, 2.2 Compound Statements
    url: https://openstax.org/books/contemporary-mathematics/pages/2-2-compound-statements
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
  - id: openstax-truth-tables
    publisher: OpenStax
    title: Contemporary Mathematics, 2.3 Constructing Truth Tables
    url: https://openstax.org/books/contemporary-mathematics/pages/2-3-constructing-truth-tables
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
---

# Check two rules against every input pair

## In plain words

A resident reads two proposed rules for deciding whether there is no parcel at either door. The first says, “Both doors are empty.” The second says, “At least one door is empty.” Picture a parcel at the front door and an empty side door. The first rule says no and the second says yes.

Let `A` stand for “a parcel is present at the front door” and `B` for “a parcel is present at the side door.” These are Boolean inputs, as in the tables of the lessons before this one. [src:uw-boolean-logic] Write `true` for a door with a parcel and `false` for an empty door. Write `A` first in each pair, then `B`.

Keep two moves from the lessons before this one beside your table. Inclusive `OR` gives `true` when one or both of the values it joins are `true`. It gives `false` when both are `false`. `NOT` flips one value. It turns `true` into `false` and `false` into `true`. [src:psf-python-313-boolean] [src:openstax-truth-tables]

Parentheses group parts of a rule. On paper, work out each group before using its result. [src:openstax-compound] Read `NOT (A OR B)` as “flip the answer to `A OR B`.” Read `(NOT A) OR (NOT B)` as “flip each input, then join the flipped values with `OR`.”

Treat each row as a snapshot. Assume you know both door states and they stay fixed while you work. The table records presence only, so it leaves out parcel counts, uncertain observations and changes over time.

## Picture

```quarry-visual
caption: Rule 1 is NOT (A OR B). Rule 2 is (NOT A) OR (NOT B).
alt: For false/false, both rules give true. For false/true and true/false, Rule 1 gives false and Rule 2 gives true. Those two rows are marked. For true/true, both rules give false.
drawing:
  kind: value_rows
  params:
    headings:
    - A / B
    - Rule 1
    - Rule 2
    rows:
    - - false / false
      - "true"
      - "true"
    - - false / true
      - "false"
      - "true"
    - - true / false
      - "false"
      - "true"
    - - true / true
      - "false"
      - "false"
    focus:
    - 2
    - 3
  alt: For false/false, both rules give true. For false/true and true/false, Rule 1 gives false and Rule 2 gives true. Those two rows are marked. For true/true, both rules give false.
```

![For false/false, both rules give true. For false/true and true/false, Rule 1 gives false and Rule 2 gives true. Those two rows are marked. For true/true, both rules give false.](./assets/diagrams/check-two-rules-picture-1.svg)

## Why it works

The four rows cover every allowed pair, as they did in the AND table, so comparing the rules row by row leaves nothing out. [src:openstax-truth-tables]

Two rules are equivalent when they give the same answer on every allowed pair. A pair that makes their answers differ is a counterexample. One such pair settles the question because equivalence requires a match on every row.

## The rule

Compare the two final rule answers on the same row. If every row matches, the rules are equivalent. If any row differs, record that input pair as a counterexample.

## How to do it

1. Write the four input pairs in order: `false/false`, `false/true`, `true/false`, `true/true`. The slash separates the two values. Leave the result and comparison cells blank.
2. In the first row, find `A OR B`. Flip that result and record it under `NOT (A OR B)`.
3. In the same row, flip `A` to get `NOT A` and flip `B` to get `NOT B`. Use `OR` on those two values to fill `(NOT A) OR (NOT B)`.
4. Compare the answers under `NOT (A OR B)` and `(NOT A) OR (NOT B)`. Mark the row `match` or `mismatch`.
5. Repeat the calculation and comparison for the remaining rows. Finish the fourth row even if you have already found a counterexample.

## Trace

```quarry-trace
caption: Check the two parcel rules on the same four pairs
columns:
- A
- B
- NOT (A OR B)
- (NOT A) OR (NOT B)
rows:
- cells:
  - "false"
  - "false"
  - "true"
  - "true"
  text: Both doors are empty. Both rules give true.
- cells:
  - "false"
  - "true"
  - "false"
  - "true"
  text: One parcel makes A OR B true. One empty door makes the OR of the flipped inputs true.
- cells:
  - "true"
  - "false"
  - "false"
  - "true"
  text: The same disagreement occurs with the parcel at the other door.
- cells:
  - "true"
  - "true"
  - "false"
  - "false"
  text: Neither door is empty. The number of empty doors across the rows is 2, 1, 1, 0.
```

## The trap

Two matches can look like proof that the rules are equivalent. If you check only `false/false` and `true/true`, you miss the mixed rows, where one input is `true` and the other is `false`. Each mixed row makes the rules disagree.

## Quick checks

```quarry-quick
- id: computer-science-foundations/reason-with-true-and-false/check-two-rules/parcel-matching-rows
  q: A resident checks false/false and true/true. The rule answers match both times. Which pairs still need checking, and what does each rule give on those pairs?
  a: The unchecked pairs are false/true and true/false. Each gives false for NOT (A OR B) and true for (NOT A) OR (NOT B).
  why: Each remaining pair has one door with a parcel and one empty door. The first rule needs two empty doors. One empty door satisfies the second rule.
  cite: psf-python-313-boolean
- id: computer-science-foundations/reason-with-true-and-false/check-two-rules/marker-cups-transfer
  q: A classroom checks for a marker in each of two cups. A means a marker is present in the red cup and B means a marker is present in the blue cup. With A true and B false, what do NOT (A OR B) and (NOT A) OR (NOT B) give?
  a: NOT (A OR B) gives false. (NOT A) OR (NOT B) gives true.
  why: A OR B is true, so flipping it gives false. NOT A is false and NOT B is true, so joining them with OR gives true.
  cite: psf-python-313-boolean
```
