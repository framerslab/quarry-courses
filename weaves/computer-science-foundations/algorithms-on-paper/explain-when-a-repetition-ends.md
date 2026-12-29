---
id: "8bd3a7ef-8f66-569d-9d27-201ebdef2f0c"
slug: explain-when-a-repetition-ends
title: Explain when a repetition ends
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/algorithms-on-paper/explain-when-a-repetition-ends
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

# Explain when a repetition ends

## In plain words

A cashier counting a drawer of coins repeats one small action: take a coin and add it to the count. Nobody tells the cashier how many times to do it. The drawer does. When it is empty, the counting ends.

In an algorithm, **iteration** is a part that repeats. It repeats a set number of times or until a condition is met. [src:ap-csp-ced] The repeating part is often called a **loop**, and one trip through it is a **pass**.

In the largest-card procedure from lesson 2, steps 2 to 4 form a loop. Step 2 holds the **stopping condition**: when no card is left, go to step 5. Step 1 uses the first card, and each later card is compared once in step 3. The Field Guide counts its own example the same way: given `10` items, its loop runs `9` times. [src:fg-algorithms]

Remember one sentence: to explain why a loop ends, name its stopping condition and say why it is reached. For iteration, find essential knowledge AAP-2.J.1 in the AP Computer Science Principles Course and Exam Description. [src:ap-csp-ced]

## Picture

```quarry-visual
caption: How many times the largest-card procedure compares, by the size of the row
alt: A table of row sizes and the number of comparisons the largest-card procedure makes in step 3. A row of 1 card needs 0 comparisons. A row of 2 cards needs 1. A row of 3 cards needs 2. A row of 10 cards needs 9. The last row is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Cards in row
    - Comparisons
    rows:
    - - "1"
      - "0"
    - - "2"
      - "1"
    - - "3"
      - "2"
    - - "10"
      - "9"
    focus:
    - 4
  alt: A table of row sizes and the number of comparisons the largest-card procedure makes in step 3. A row of 1 card needs 0 comparisons. A row of 2 cards needs 1. A row of 3 cards needs 2. A row of 10 cards needs 9. The last row is marked.
```

![A table of row sizes and the number of comparisons the largest-card procedure makes in step 3. A row of 1 card needs 0 comparisons. A row of 2 cards needs 1. A row of 3 cards needs 2. A row of 10 cards needs 9. The last row is marked.](./assets/diagrams/explain-when-a-repetition-ends-picture-1.svg)

## Why it works

A loop ends for a reason you can point to. In the largest-card procedure the reason has two parts. The row holds a fixed number of cards, and every pass takes one card that is never put back. After the last card has been taken, step 2 finds no card and sends the reader to step 5.

A loop whose stopping condition can never become true does not end. That is an **infinite loop**. [src:ap-csp-ced] Suppose step 2 told the reader to look at the next card and leave it where it is, without moving along the row. On a row of two or more cards, the reader would compare the same card with the noted number on every pass, and the row would never run out.

## The rule

A loop repeats its steps until its stopping condition is met. If the stopping condition can never be met, the loop never ends. To explain why a loop ends, name its stopping condition and the step in each pass that moves toward it. [src:ap-csp-ced]

## How to do it

1. Find the steps that repeat, and mark the step that sends the reader back.
2. Find the stopping condition, which is the test that lets the reader leave the loop.
3. Find the step inside the loop that changes what the stopping condition tests. In the largest-card procedure, taking a card changes how many cards are left.
4. Check the direction of that change. In the largest-card procedure every pass leaves one card fewer in the row, so the row runs out.
5. Trace a small input and count the passes. For a row of three cards, step 3 is carried out twice.
6. Write one sentence that names the stopping condition and the step that moves toward it.

## Trace

```quarry-trace
caption: Count the cards left in the row 4 9 2 as the loop runs
columns:
- Step 2 reached
- Card taken
- Cards left
- Leave the loop?
rows:
- cells:
  - before the loop
  - "4"
  - "2"
  - —
  text: Step 1 uses the first card. Two cards are left.
- cells:
  - first time
  - "9"
  - "1"
  - "no"
  text: Step 2 takes a card, so one is left. Step 3 compares 9 with the noted number.
- cells:
  - second time
  - "2"
  - "0"
  - "no"
  text: Step 2 takes the last card. Step 3 compares 2 with the noted number.
- cells:
  - third time
  - none
  - "0"
  - "yes"
  text: Step 2 finds no card left. The stopping condition is met, so go to step 5.
```

## The trap

A loop can look finished on paper because the tracer stops when the answer seems clear. Trace until the stopping condition is met, and note the step at which the reader leaves the loop.

The serious slip is a stopping condition that the passes cannot reach. Take a procedure invented for this paragraph. It writes `1`, then repeats two steps: add `2` to the number, and stop if the number is `10`. The number goes `3`, `5`, `7`, `9`, `11` and on, and never equals `10`. The ending condition never becomes true, so the loop does not end. [src:ap-csp-ced] Compare the wording of the stopping condition with what each pass changes.

## Quick checks

```quarry-quick
- id: computer-science-foundations/algorithms-on-paper/explain-when-a-repetition-ends/a-row-of-five
  q: The largest-card procedure is carried out on a row of `5` cards. How many times is the comparison in step 3 carried out, and which step ends the loop?
  a: Step 3 is carried out 4 times. Step 2 ends the loop when no card is left.
  why: Step 1 uses the first card without a comparison. Each of the other 4 cards is compared once in step 3. After the last card, step 2 finds none and goes to step 5.
  cite: fg-algorithms
- id: computer-science-foundations/algorithms-on-paper/explain-when-a-repetition-ends/counting-the-wrong-way
  q: 'A procedure invented for this question has four steps. Step 1: write `10`. Step 2: if the number is `0`, stop. Step 3: add `1` to the number. Step 4: go back to step 2. Does the loop end? Rewrite step 3 so that it does.'
  a: 'It does not end. Rewrite step 3 as: subtract `1` from the number.'
  why: 'The stopping condition tests for 0. Adding 1 moves the number away from 0 on every pass: 11, 12, 13 and so on. Subtracting 1 moves it toward 0, which it reaches after 10 passes.'
  cite: ap-csp-ced
```
