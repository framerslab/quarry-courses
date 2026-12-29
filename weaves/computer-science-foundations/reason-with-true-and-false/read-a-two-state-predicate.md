---
id: "60135ac5-0610-5358-9aa5-1fd8af7cebbc"
slug: read-a-two-state-predicate
title: Read a two-state predicate
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: computer-science-foundations/reason-with-true-and-false/read-a-two-state-predicate
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-boolean-values
    publisher: Python Software Foundation
    title: Built-in Types (Python 3.13 documentation)
    url: https://docs.python.org/3.13/library/stdtypes.html#boolean-operations-and-or-not
    accessed: "2026-11-26"
    license: Python Software Foundation License Version 2
  - id: field-guide-programming-languages
    publisher: University of Canterbury Computer Science Education Research Group
    title: Programming Languages (Computer Science Field Guide)
    url: https://www.csfieldguide.org.nz/en/chapters/programming-languages/
    accessed: "2026-11-26"
    license: CC BY-SA 4.0 International
---

# Read a two-state predicate

## In plain words

A librarian looks at the four slots on a returns cart. Each slot is a place for a book. Three slots hold books, so they are occupied. The fourth is empty, so it is free.

The slot information is the input. In this lesson, a predicate is a question that gives true or false for the stated input. For this cart, ask “Is at least one slot free?” At least one means one or more. There is one free slot, so the answer is true.

Python’s two Boolean values are `True` and `False`. On paper, write them as true and false. Remember to read the question before choosing the answer. [src:psf-boolean-values]

## Picture

```quarry-visual
caption: Check the whole cart for a free return slot.
alt: The four cart slots are labeled A through D. A, B and C hold books. D is empty and labeled Free. An arrow points to the question Is any slot free? and the result true.
drawing:
  kind: predicate_slots
  params:
    slots:
    - true
    - true
    - true
    - false
  alt: The four cart slots are labeled A through D. A, B and C hold books. D is empty and labeled Free. An arrow points to the question Is any slot free? and the result true.
```

![The four cart slots are labeled A through D. A, B and C hold books. D is empty and labeled Free. An arrow points to the question Is any slot free? and the result true.](./assets/diagrams/read-a-two-state-predicate-picture-1.svg)

## Why it works

Every slot in the drawing is either occupied or free. Subtracting the number of occupied slots from the total gives the number of free slots. A single free slot is enough to answer true.

A program gives a computer instructions to follow. The steps below give you instructions to follow on paper. [src:field-guide-programming-languages]

## The rule

This paper model uses one or more labeled slots, each with a known state. For each slot, record the Boolean answer to “Is this slot free?” Use true for free and false for occupied.

Use the states from one moment and keep them fixed while you work. The rule here covers a fixed set of slots with no missing states. For the whole set, give true if one or more slots are free. Give false if zero slots are free.

## How to do it

1. Write the total number of slots and the number occupied.
2. Subtract the occupied count from the total. Give true if the free count is one or more. Give false if it is zero.
3. To check, draw one box per slot and start with every box unmarked. Visit the slots once in label order. Mark each occupied box and leave each free box unmarked. Stop after the last label. Count the unmarked boxes and use that count to answer the question again.

## Trace

```quarry-trace
caption: Follow the states of the returns cart
columns:
- Slot or question
- Free?
rows:
- cells:
  - A
  - "false"
  text: A holds books.
- cells:
  - B
  - "false"
  text: B holds books.
- cells:
  - C
  - "false"
  text: C holds books.
- cells:
  - D
  - "true"
  text: D is empty.
- cells:
  - At least one free?
  - "true"
  text: Subtract 3 from 4 to get one free slot. Marking the occupied boxes independently leaves only D unmarked.
```

## The trap

On the returns cart, the count 1 answers “How many slots are free?” That one free slot makes the answer to “Is at least one slot free?” true. Keep the free count and the predicate result on separate lines.

## Quick checks

```quarry-quick
- id: computer-science-foundations/reason-with-true-and-false/read-a-two-state-predicate/returns-cart-two-free
  q: On another returns cart, A and C are occupied and B and D are free. Write the free count. Then answer ‘Is at least one slot free?’
  a: "2 free slots. The predicate result is true."
  why: Four slots minus two occupied slots leaves two free slots. You can point to B and D. Two is at least one, so the result is true.
  cite: psf-boolean-values
- id: computer-science-foundations/reason-with-true-and-false/read-a-two-state-predicate/parcel-rack-full
  q: A parcel rack holds packages. It has six known slots, and all six are occupied. Is at least one slot free?
  a: "false"
  why: Six slots minus six occupied slots leaves zero free slots. Every box gets a mark, so there is no free slot to point to.
  cite: psf-boolean-values
```
