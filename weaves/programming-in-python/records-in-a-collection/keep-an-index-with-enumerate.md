---
id: f880be35-351c-5de9-ab47-b5a131c3128f
slug: keep-an-index-with-enumerate
title: Keep an index with enumerate
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/records-in-a-collection/keep-an-index-with-enumerate
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-enumerate
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Functions: enumerate'
    url: https://docs.python.org/3.13/library/functions.html#enumerate
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-looping
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 5.6 Looping Techniques
    url: https://docs.python.org/3.13/tutorial/datastructures.html#looping-techniques
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-tuples
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 5.3 Tuples and Sequences
    url: https://docs.python.org/3.13/tutorial/datastructures.html#tuples-and-sequences
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
---

# Keep an index with enumerate

## In plain words

A numbered ticket roll gives each person in the queue a number as they arrive.

`enumerate(crops)` gives each item of the list together with its position: `(0, "kale")`, then `(1, "pea")`, and so on. [src:psf-enumerate] [src:psf-looping] A loop with two names, `for i, name in enumerate(crops):`, unpacks each pair. [src:psf-looping] With `start=1`, the count starts at 1 instead of 0, which suits a list numbered for people. [src:psf-enumerate]

Remember one sentence: enumerate pairs a count with each item. To look it up, see enumerate in the Built-in Functions page of the Python 3.13 library reference. [src:psf-enumerate]

## Picture

```quarry-visual
caption: The pairs enumerate(crops) gives for crops = ["kale", "pea", "leek"] [src:psf-enumerate]
alt: A table of the three passes of a loop over enumerate of kale, pea and leek. Pass 1 gives i 0 and name kale. Pass 2 gives i 1 and name pea. Pass 3 gives i 2 and name leek. The first row is marked. [src:psf-enumerate]
drawing:
  kind: value_rows
  params:
    headings:
    - Pass
    - i
    - name
    rows:
    - - "1"
      - "0"
      - '''kale'''
    - - "2"
      - "1"
      - '''pea'''
    - - "3"
      - "2"
      - '''leek'''
    focus:
    - 1
  alt: A table of the three passes of a loop over enumerate of kale, pea and leek. Pass 1 gives i 0 and name kale. Pass 2 gives i 1 and name pea. Pass 3 gives i 2 and name leek. The first row is marked. [src:psf-enumerate]
```

![A table of the three passes of a loop over enumerate of kale, pea and leek. Pass 1 gives i 0 and name kale. Pass 2 gives i 1 and name pea. Pass 3 gives i 2 and name leek. The first row is marked.](./assets/diagrams/keep-an-index-with-enumerate-picture-1.svg)

## Why it works

Each item that enumerate gives is a tuple of a count and an item, so the loop unpacks it as it would any pair. [src:psf-enumerate] [src:psf-tuples] The count starts at 0 by default, matching the list's own indexes, so `crops[i]` is the same item as `name`. [src:psf-enumerate]

A separate count name that starts at the start value and gains 1 after each item gives the same numbers as enumerate. [src:psf-enumerate]

## The rule

`enumerate(seq)` gives the tuples (0, first item), (1, second item) and on; `enumerate(seq, start=k)` starts the count at k. [src:psf-enumerate]

## How to do it

1. Write the loop as `for i, item in enumerate(seq):`. [src:psf-looping]
2. Add `start=1` inside the call, a keyword argument that sets the first count, when the numbers are for people to read. [src:psf-enumerate]
3. Use `i` for the count and `item` for the value inside the loop body.

## Worked example

```quarry-example
- id: programming-in-python/records-in-a-collection/keep-an-index-with-enumerate/count-from-zero
  title: Count from zero
  code: |
    crops = ["kale", "pea", "leek"]
    for i, name in enumerate(crops):
        print(i, name)
  stdin: ""
  output: "0 kale\n1 pea\n2 leek\n"
  text: Predict the three lines, then run the file. The count starts at 0, the same as the list's indexes. [src:psf-enumerate] [src:psf-looping]
- id: programming-in-python/records-in-a-collection/keep-an-index-with-enumerate/number-a-list-for-people
  title: Number a list for people
  code: |
    crops = ["kale", "pea", "leek"]
    for n, name in enumerate(crops, start=1):
        print(f"{n}. {name}")
  stdin: ""
  output: "1. kale\n2. pea\n3. leek\n"
  text: Run the file. `start=1` makes the first number 1. [src:psf-enumerate]
```

## Trace

```quarry-trace
caption: Trace the number a list for people program [src:psf-enumerate]
columns:
- Pass
- "n"
- name
- Output
rows:
- cells:
  - "1"
  - "1"
  - kale
  - "1. kale"
  text: The count starts at 1 because of start=1. [src:psf-enumerate]
- cells:
  - "2"
  - "2"
  - pea
  - "2. pea"
  text: The count goes up by 1 with each item. [src:psf-enumerate]
- cells:
  - "3"
  - "3"
  - leek
  - "3. leek"
  text: The last item ends the loop.
```

## The trap

When `start` is left out, the first count is 0: a list numbered for people then begins at 0. [src:psf-enumerate]

The count comes first and the item second: `for name, i in enumerate(crops):` puts the numbers in `name`. [src:psf-enumerate]

## Quick checks

```quarry-quick
- id: programming-in-python/records-in-a-collection/keep-an-index-with-enumerate/first-pair
  q: What is the first pair that `enumerate(["chard", "bean"])` gives?
  a: '`(0, ''chard'')`.'
  why: The count starts at 0 and comes first, then the first item.
  cite: psf-enumerate
- id: programming-in-python/records-in-a-collection/keep-an-index-with-enumerate/start-at-ten
  q: What count goes with "bean" in `enumerate(["chard", "bean"], start=10)`?
  a: "11."
  why: The count starts at 10 for "chard" and goes up by 1 for "bean".
  cite: psf-enumerate
```
