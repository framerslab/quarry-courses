---
id: "3dfd30d0-2d08-5aee-834f-fe27e8ea376c"
slug: check-a-procedure-against-a-counterexample
title: Check a procedure against a counterexample
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/algorithms-on-paper/check-a-procedure-against-a-counterexample
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: ap-csp-ced
    publisher: College Board
    title: AP Computer Science Principles Course and Exam Description
    url: https://apcentral.collegeboard.org/media/pdf/ap-computer-science-principles-course-and-exam-description.pdf
    accessed: "2026-12-01"
    license: All rights reserved
  - id: fg-algorithms
    publisher: University of Canterbury Computer Science Education Research Group
    title: 'Computer Science Field Guide: Algorithms, 2.1 What''s the big picture?'
    url: https://www.csfieldguide.org.nz/en/chapters/algorithms/whats-the-big-picture/
    accessed: "2026-12-01"
    license: CC BY-SA 4.0
---

# Check a procedure against a counterexample

## In plain words

A procedure can look right and be wrong. One way to find out is to carry it out on inputs chosen to make it fail.

**Testing** uses chosen inputs to check that a procedure produces the expected outputs. [src:ap-csp-ced] An allowed input for which the procedure gives a wrong output is a **counterexample**. The mistake it exposes is a **logic error**, which is a mistake in an algorithm that makes it behave incorrectly. [src:ap-csp-ced]

One counterexample is enough to show that a procedure does not solve its problem, because an algorithm gives the correct result every time. [src:fg-algorithms]

Here is a changed version of the largest-card procedure with a logic error in its first step. Step 1: write `0` on the slip as the noted number. Step 2: if no card is left in the row, go to step 5, and otherwise take the next card, starting with the first. Step 3: if the card's number is larger than the noted number, cross out the noted number and write the card's number in its place. Step 4: go back to step 2. Step 5: announce the noted number and stop. Testing with chosen inputs is how this lesson finds the error. [src:ap-csp-ced]

Remember one sentence: one wrong output outweighs any number of right ones. For testing, find essential knowledge CRD-2.J.1 in the AP Computer Science Principles Course and Exam Description. [src:ap-csp-ced]

## Picture

```quarry-visual
caption: Three rows pass and the fourth is a counterexample
alt: A table of four tests of the changed procedure, with the expected output and the announced output of each. For the row 4 9 2 both are 9. For the row 7 both are 7. For the row 5 5 3 both are 5. For the row -3 -8 the expected output is -3 and the procedure announces 0. That last row is marked as the counterexample.
drawing:
  kind: value_rows
  params:
    headings:
    - Row
    - Expected
    - Announced
    rows:
    - - "4 9 2"
      - "9"
      - "9"
    - - "7"
      - "7"
      - "7"
    - - "5 5 3"
      - "5"
      - "5"
    - - "-3 -8"
      - "-3"
      - "0"
    focus:
    - 4
  alt: A table of four tests of the changed procedure, with the expected output and the announced output of each. For the row 4 9 2 both are 9. For the row 7 both are 7. For the row 5 5 3 both are 5. For the row -3 -8 the expected output is -3 and the procedure announces 0. That last row is marked as the counterexample.
```

![A table of four tests of the changed procedure, with the expected output and the announced output of each. For the row 4 9 2 both are 9. For the row 7 both are 7. For the row 5 5 3 both are 5. For the row -3 -8 the expected output is -3 and the procedure announces 0. That last row is marked as the counterexample.](./assets/diagrams/check-a-procedure-against-a-counterexample-picture-1.svg)

## Why it works

The changed procedure starts with a noted number of `0`, whether or not any card shows `0`. For a row that holds a number above `0`, the first such card replaces the `0` on the slip, and the mistake stays hidden. For the row `-3 -8`, no card is larger than `0`, so the slip is never changed and the procedure announces `0`, a number that is not in the row.

Three tests passed before the fourth showed the mistake. Passing tests show that a procedure works for the inputs tried. They do not show that it works for every allowed input. That is one reason to include inputs at the extremes of what is allowed among the tests. [src:ap-csp-ced]

## The rule

A test case is an allowed input together with the output expected for it. In this unit the expected output is worked out by hand before the procedure is carried out. A procedure passes a test when it announces that output. An allowed input for which it announces anything else is a counterexample, and one counterexample shows that the procedure does not solve the problem. Passing tests cover only the inputs tried. [src:ap-csp-ced] [src:fg-algorithms]

## How to do it

1. Take the table of inputs and correct outputs made with the problem statement, as in lesson 1.
2. Add inputs at the extremes of what is allowed, such as the smallest allowed row. [src:ap-csp-ced] Add unusual rows too: a row with a repeated value, and a row whose numbers are all below zero.
3. Trace the procedure on each input, and write what it announces beside the expected output.
4. Mark each row pass or fail. A failed row is a counterexample.
5. For a counterexample, identify the error and correct it. [src:ap-csp-ced] One way to find it is to look for the first step where the trace differs from a correct run. Correct that step and any later step that depends on it.
6. Carry out every test again after the correction, including the tests that passed before.

## Trace

```quarry-trace
caption: Trace the changed procedure on the row -3 -8
columns:
- Step
- Card taken
- Noted number
rows:
- cells:
  - "1"
  - —
  - "0"
  text: The slip starts at 0, a number that is on no card of this row.
- cells:
  - "2"
  - "-3"
  - "0"
  text: Take the first card.
- cells:
  - "3"
  - —
  - "0"
  text: The card shows -3, and -3 is not larger than 0. The slip stays as it is.
- cells:
  - "4"
  - —
  - "0"
  text: Go back to step 2.
- cells:
  - "2"
  - "-8"
  - "0"
  text: Take the next card.
- cells:
  - "3"
  - —
  - "0"
  text: The card shows -8, and -8 is not larger than 0. The slip stays as it is.
- cells:
  - "4"
  - —
  - "0"
  text: Go back to step 2.
- cells:
  - "2"
  - none
  - "0"
  text: No card is left. Go to step 5.
- cells:
  - "5"
  - —
  - "0"
  text: Announce 0. The expected output is -3, so this row is a counterexample.
```

## The trap

After several passing tests it is tempting to call the procedure correct. The three rows that pass all hold a number above `0`, which hides the mistake. The changed procedure fails only on rows whose numbers are all below `0`. Choose tests that differ from each other in kind, including inputs at the extremes of what is allowed. [src:ap-csp-ced]

A second slip is patching the counterexample alone, for instance with a new step that announces `-3` for that one row. The row `-9 -4` would then fail in the same way. Correct the steps that cause the error by restoring the first two steps of the largest-card procedure of lesson 2. Step 1 takes the first card and writes its number on the slip, and step 2 goes on with the cards that are left.

## Quick checks

```quarry-quick
- id: computer-science-foundations/algorithms-on-paper/check-a-procedure-against-a-counterexample/all-below-zero
  q: Trace the changed procedure, the one that starts with `0` on the slip, on the row `-5 -1 -7`. What does it announce, what is the correct output, and is the row a counterexample?
  a: It announces 0. The correct output is -1. The row is a counterexample.
  why: No card is larger than 0, so the slip never changes. The largest number in the row is -1, and the procedure announces something else.
  cite: ap-csp-ced
- id: computer-science-foundations/algorithms-on-paper/check-a-procedure-against-a-counterexample/three-passes
  q: The changed procedure passes the tests `4 9 2`, `7` and `5 5 3`. A classmate says that three passes show it is correct. What is wrong with that claim, and what kind of row tests it?
  a: Passing tests cover only the rows tried. A row in which every number is below 0, such as `-3 -8`, makes the procedure announce 0.
  why: A procedure solves the problem only if it is right for every allowed row. The three rows all hold a number above 0, so none of them reaches the case that the first step gets wrong.
  cite: ap-csp-ced
```
