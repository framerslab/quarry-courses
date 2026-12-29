---
id: "6e5a5fc3-2c57-5af1-9f19-ae513b370158"
slug: unpack-a-pair
title: Unpack a pair
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/records-in-a-collection/unpack-a-pair
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-tuples
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 5.3 Tuples and Sequences
    url: https://docs.python.org/3.13/tutorial/datastructures.html#tuples-and-sequences
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-assignment
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 7.2 Assignment statements
    url: https://docs.python.org/3.13/reference/simple_stmts.html#assignment-statements
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: think-python-tuples
    publisher: Allen B. Downey, Green Tea Press
    title: 'Think Python 2e, chapter 12: Tuples'
    url: https://greenteapress.com/thinkpython2/html/thinkpython2013.html
    accessed: "2026-12-25"
    license: CC BY-NC 3.0
  - id: psf-exceptions-tutorial
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 8.3 Handling Exceptions
    url: https://docs.python.org/3.13/tutorial/errors.html#handling-exceptions
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: psf-print
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3.2 First Steps Towards Programming
    url: https://docs.python.org/3.13/tutorial/introduction.html#first-steps-towards-programming
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
---

# Unpack a pair

## In plain words

A seed packet has a name and a count printed on it, and the two travel together.

A **tuple** is a number of values separated by commas, such as `"kale", 3`; Python shows it in parentheses, `('kale', 3)`. [src:psf-tuples] Its items are read by index, like a list's, but a tuple cannot be changed after it is made. [src:psf-tuples] **Unpacking** assigns the items to names in one line: `name, packets = seed` puts `"kale"` in `name` and `3` in `packets`, and there must be as many names on the left as items in the tuple. [src:psf-tuples] [src:psf-assignment]

Remember one sentence: a tuple keeps values together, and unpacking takes them apart into names. To look it up, see section 5.3 of the Python 3.13 tutorial, Tuples and Sequences. [src:psf-tuples]

## Picture

```quarry-visual
caption: Reading the tuple seed = ("kale", 3) by index and by unpacking
alt: A table of three ways to read the tuple kale, 3. seed index 0 gives the string kale. seed index 1 gives 3. Unpacking seed into n and p gives n the string kale and p the number 3. The third row is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Line
    - Gives
    rows:
    - - seed[0]
      - '''kale'''
    - - seed[1]
      - "3"
    - - n, p = seed
      - n='kale', p=3
    focus:
    - 3
  alt: A table of three ways to read the tuple kale, 3. seed index 0 gives the string kale. seed index 1 gives 3. Unpacking seed into n and p gives n the string kale and p the number 3. The third row is marked.
```

![A table of three ways to read the tuple kale, 3. seed index 0 gives the string kale. seed index 1 gives 3. Unpacking seed into n and p gives n the string kale and p the number 3. The third row is marked.](./assets/diagrams/unpack-a-pair-picture-1.svg)

## Why it works

Making a tuple from values is called packing, and unpacking reverses it: the names on the left are filled in order. [src:psf-tuples] [src:psf-assignment] A tuple fits a small record whose parts differ, such as a name and a count, while a list usually holds items of one kind. [src:psf-tuples]

Because a tuple cannot be changed, `seed[1] = 4` raises a TypeError; to record a new count, make a new tuple, such as `seed = ("kale", 4)`. [src:psf-tuples] [src:think-python-tuples] With three items and two names, unpacking raises a ValueError, because the counts must match. [src:think-python-tuples]

## The rule

A tuple is values separated by commas, shown in parentheses; its items cannot be assigned. Unpacking, `a, b = pair`, needs as many names on the left as the tuple has items. [src:psf-tuples]

## How to do it

1. Write the values with commas between them, in parentheses, to make the tuple; a tuple of one item needs a comma after it, as in `("kale",)`. [src:psf-tuples]
2. Write the tuple on the right of `=` and, on the left, as many names as it has items, separated by commas. [src:psf-tuples]
3. Read each name as the item in the same place: the first name gets item 0. [src:psf-assignment]

## Worked example

```quarry-example
- id: programming-in-python/records-in-a-collection/unpack-a-pair/unpack-a-seed
  title: Unpack a seed record
  code: |
    seed = ("kale", 3)
    name, packets = seed
    print(name)
    print(packets)
    print(seed)
  stdin: ""
  output: |
    kale
    3
    ('kale', 3)
  text: Predict the three lines, then run the file. Unpacking fills `name` and `packets` in order, and the tuple prints in parentheses. [src:psf-assignment] [src:psf-tuples]
- id: programming-in-python/records-in-a-collection/unpack-a-pair/a-tuple-stays-fixed
  title: A tuple stays as it was made
  code: |
    seed = ("kale", 3)
    seed[1] = 4
  stdin: ""
  output: ""
  exception: TypeError
  text: Run the file. The second line tries to change an item of the tuple, which stops the program with a TypeError. [src:psf-tuples] [src:psf-exceptions-tutorial]
- id: programming-in-python/records-in-a-collection/unpack-a-pair/too-many-items
  title: Too many items for the names
  code: |
    name, packets = ("kale", 3, "bed 2")
  stdin: ""
  output: ""
  exception: ValueError
  text: Run the file. The tuple has three items and the line names two, so unpacking stops with a ValueError. [src:think-python-tuples] [src:psf-exceptions-tutorial]
```

## Trace

```quarry-trace
caption: Trace the unpack a seed record program
columns:
- Line
- Names
- Output
rows:
- cells:
  - '`seed = ("kale", 3)`'
  - seed = ('kale', 3)
  - —
  text: The two values are packed into one tuple. [src:psf-tuples]
- cells:
  - '`name, packets = seed`'
  - name = 'kale', packets = 3
  - —
  text: Item 0 goes to name and item 1 to packets.
- cells:
  - '`print(name)`'
  - —
  - kale
  text: print writes the string itself, without quotation marks. [src:psf-print]
- cells:
  - '`print(packets)`'
  - —
  - "3"
  text: The count prints as 3.
- cells:
  - '`print(seed)`'
  - —
  - ('kale', 3)
  text: A tuple prints in parentheses. [src:psf-tuples]
```

## The trap

Parentheses alone do not make a one-item tuple: `("kale")` is the string alone, and `("kale",)`, with a comma, is a tuple of one item. [src:psf-tuples] [src:think-python-tuples]

Unpacking needs the counts to match: two names for a tuple of three items raise a ValueError. [src:think-python-tuples]

## Quick checks

```quarry-quick
- id: programming-in-python/records-in-a-collection/unpack-a-pair/which-name-gets-what
  q: After `crop, bed = ("leek", 4)`, what is `bed`?
  a: "4."
  why: 'Unpacking fills the names in order: crop gets item 0, "leek", and bed gets item 1, 4.'
  cite: psf-tuples
- id: programming-in-python/records-in-a-collection/unpack-a-pair/change-an-item
  q: '`pair = ("pea", 12)`. What happens when the line `pair[0] = "bean"` runs?'
  a: It raises a TypeError.
  why: A tuple cannot be changed after it is made, so its items cannot be assigned.
  cite: psf-tuples
```
