---
id: f9c90886-a161-5ad5-b487-86849b5214e6
slug: translate-one-line-into-instructions
title: Translate one line into instructions
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/from-source-code-to-machine-code/translate-one-line-into-instructions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: fg-big-picture
    publisher: University of Canterbury Computer Science Education Research Group
    title: 'Computer Science Field Guide: Programming Languages, 3.1 What''s the big picture?'
    url: https://github.com/uccser/cs-field-guide/blob/develop/csfieldguide/chapters/content/en/programming-languages/sections/whats-the-big-picture.md
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
  - id: fg-machine-code
    publisher: University of Canterbury Computer Science Education Research Group
    title: 'Computer Science Field Guide: Programming Languages, 3.2 Machine code (low level languages)'
    url: https://github.com/uccser/cs-field-guide/blob/develop/csfieldguide/chapters/content/en/programming-languages/sections/machine-code.md
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
  - id: wp-high-level-language
    publisher: Wikipedia contributors
    title: 'Wikipedia: High-level programming language'
    url: https://en.wikipedia.org/wiki/High-level_programming_language
    accessed: "2026-12-05"
    license: CC BY-SA 4.0
---

# Translate one line into instructions

## In plain words

A recipe that asks for a sauce leaves a new cook needing each step: melt, stir, pour.

A processor follows only a short list of simple instructions, its machine code. [src:fg-big-picture] A **high-level language** lets a programmer write with names and arithmetic instead of registers and memory addresses. [src:wp-high-level-language] This unit writes programs in an invented **line language**, whose rules are the unit's own. Its forms, its name table and its translation rules are made up for practice, so no source states them. Each line has one of three forms: `x = y`, `x = y + z` or `x = y - z`, where x, y and z are names. A **name table**, also the unit's own, gives each name a cell of the previous unit's Pocket computer: here a is cell 14, b is cell 15, c is cell 13 and d is cell 12. The line `c = a + b` becomes three Pocket computer instructions: LOAD 14 puts a into A, ADD 15 adds b, and STORE 13 puts the sum in c.

Remember one sentence: one line with names becomes several instructions with cell numbers. To look it up, see sections 3.1 and 3.2 of the Computer Science Field Guide's chapter on programming languages.

## Picture

```quarry-visual
caption: The line c = a + b as three Pocket computer instructions
alt: A table of the three parts of the line c = a + b and the instruction each becomes. Take a becomes LOAD 14. Add b becomes ADD 15. Put the result in c becomes STORE 13. The second row is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Part of line
    - Instruction
    rows:
    - - take a
      - LOAD 14
    - - add b
      - ADD 15
    - - put in c
      - STORE 13
    focus:
    - 2
  alt: A table of the three parts of the line c = a + b and the instruction each becomes. Take a becomes LOAD 14. Add b becomes ADD 15. Put the result in c becomes STORE 13. The second row is marked.
```

![A table of the three parts of the line c = a + b and the instruction each becomes. Take a becomes LOAD 14. Add b becomes ADD 15. Put the result in c becomes STORE 13. The second row is marked.](./assets/diagrams/translate-one-line-into-instructions-picture-1.svg)

## Why it works

Machine code works through registers: it puts values into registers and does arithmetic with them. [src:fg-machine-code] By the previous unit's rules, the Pocket computer adds only into its register A, and it has no instruction that adds two cells and puts the sum in a third. So the line is split into the steps the machine has, using the name table to turn each name into a cell number.

The Field Guide describes two ways to carry out a high-level program on such a machine: compiling, which replaces its instructions with machine code that can then be run, and interpreting, where each instruction is converted and followed in turn. [src:fg-big-picture]

The line language hides A and the cell numbers; a reader of `c = a + b` sees only names and a sum.

Dealing with names and expressions instead of registers and memory addresses is what makes a language high-level. [src:wp-high-level-language]

## The rule

In this unit's line language, `x = y + z` becomes LOAD y, ADD z, STORE x, `x = y - z` becomes LOAD y, SUB z, STORE x, and `x = y` becomes LOAD y, STORE x, each name replaced by its cell from the name table. A program ends with HALT.

## How to do it

1. Look up each name of the line in the name table and write its cell number.
2. Write LOAD with the cell of the first name on the right of `=`.
3. For `+` write ADD, for `-` write SUB, with the cell of the second name.
4. Write STORE with the cell of the name on the left of `=`.

## Trace

```quarry-trace
caption: Trace the translation of c = a + b
columns:
- Step
- Looked up
- Written
rows:
- cells:
  - names
  - a 14, b 15, c 13
  - —
  text: The name table gives the three cells.
- cells:
  - right side, first name
  - a is 14
  - LOAD 14
  text: LOAD 14 is written; when it runs, it puts a into A.
- cells:
  - '`+` and second name'
  - b is 15
  - ADD 15
  text: ADD 15 is written; when it runs, it adds b to A.
- cells:
  - left side
  - c is 13
  - STORE 13
  text: STORE 13 is written; when it runs, it puts the sum in c's cell.
```

## The trap

The cell numbers come from the name table, not from the order of the names: in `c = a + b` the instructions name cells 14, 15 and 13, not 1, 2 and 3.

STORE goes to the name on the left of `=`, which is written first but stored last: the line is carried out right side first.

## Quick checks

```quarry-quick
- id: computer-science-foundations/from-source-code-to-machine-code/translate-one-line-into-instructions/subtract-line
  q: With a in cell 14, b in cell 15 and c in cell 13, which three Pocket computer instructions does the line `c = a - b` become?
  a: LOAD 14, SUB 15, STORE 13.
  why: a is loaded into A, b is subtracted, and the result is stored in c's cell.
  cite: fg-machine-code
- id: computer-science-foundations/from-source-code-to-machine-code/translate-one-line-into-instructions/copy-line
  q: With a in cell 14 and d in cell 12, how many instructions does the line `d = a` become, and which?
  a: 'Two: LOAD 14, STORE 12.'
  why: 'A copy needs no arithmetic: load a into A, then store A in d''s cell.'
  cite: fg-machine-code
```
