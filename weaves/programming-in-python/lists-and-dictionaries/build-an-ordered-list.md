---
id: adc23fd5-e840-5b69-a19b-97432f7a3c37
slug: build-an-ordered-list
title: Build an ordered list
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/lists-and-dictionaries/build-an-ordered-list
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-lists
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3.1.3 Lists
    url: https://docs.python.org/3.13/tutorial/introduction.html#lists
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-index-error
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Exceptions: IndexError'
    url: https://docs.python.org/3.13/library/exceptions.html#IndexError
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-for-statements
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 4.2 for Statements
    url: https://docs.python.org/3.13/tutorial/controlflow.html#for-statements
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
---

# Build an ordered list

## In plain words

A queue at a counter has a first person, a second and so on, and each person keeps a place in line.

A **list** keeps values in order in the same way. Write it as values separated by commas between square brackets, such as `["Ada", "Ben", "Cy"]`. Each value is an **item** of the list. [src:psf-lists]

Items are found by their **index**, a position counted from 0. In `queue = ["Ada", "Ben", "Cy"]`, `queue[0]` is `"Ada"` and `queue[2]` is `"Cy"`. An index of -1 counts from the end and gives the last item. `len(queue)` gives the number of items, 3. [src:psf-lists]

Remember one sentence: a list keeps its items in order, numbered from 0. To look it up, see section 3.1.3 of the Python 3.13 tutorial, on lists. [src:psf-lists]

## Picture

```quarry-visual
caption: The three items of the queue list and their indexes [src:psf-lists]
alt: A table of the list queue. Index 0 holds Ada, the first item. Index 1 holds Ben. Index 2 holds Cy, which index -1 also gives. The row for index 0 is marked. [src:psf-lists]
drawing:
  kind: value_rows
  params:
    headings:
    - Index
    - Item
    - Also
    rows:
    - - "0"
      - Ada
      - first
    - - "1"
      - Ben
      - ""
    - - "2"
      - Cy
      - index -1
    focus:
    - 1
  alt: A table of the list queue. Index 0 holds Ada, the first item. Index 1 holds Ben. Index 2 holds Cy, which index -1 also gives. The row for index 0 is marked. [src:psf-lists]
```

![A table of the list queue. Index 0 holds Ada, the first item. Index 1 holds Ben. Index 2 holds Cy, which index -1 also gives. The row for index 0 is marked.](./assets/diagrams/build-an-ordered-list-picture-1.svg)

## Why it works

Counting from 0 means the first item is 0 steps from the start. The last item of a list of 3 is then at index 2, one less than the length. [src:psf-lists]

An index of 3 in a list of 3 items points past the end. Python stops the program with an IndexError, the error for a sequence index out of range. [src:psf-index-error]

A list is a sequence, like a string, so a for loop works through its items in order. [src:psf-for-statements] Printing a whole list shows its items in square brackets, with quotation marks around text items. [src:psf-lists]

## The rule

A list is written as values between square brackets, separated by commas, and keeps them in order. `a[i]` gives the item at index `i`, counted from 0; `a[-1]` gives the last item; `len(a)` gives the number of items. An index from `len(a)` up raises an IndexError. [src:psf-lists] [src:psf-index-error]

## How to do it

1. Write the items in order between square brackets, separated by commas. [src:psf-lists]
2. Number the items from 0 under the list as you trace it. [src:psf-lists]
3. Before reading an item, check its index against the length: in a list that is not empty, the largest index is one less than `len()`, and an empty list has no item to read. [src:psf-lists] [src:psf-index-error]
4. To read an item, use its number in square brackets after the list's name. Use -1 for the last item. [src:psf-lists]
5. To work through every item, write a for loop over the list. [src:psf-for-statements]

## Worked example

```quarry-example
- id: programming-in-python/lists-and-dictionaries/build-an-ordered-list/read-the-queue
  title: Read a list by index and by loop
  code: |
    queue = ["Ada", "Ben", "Cy"]
    print(queue[0])
    print(queue[-1])
    print(len(queue))
    for name in queue:
        print(f"Next: {name}")
  stdin: ""
  output: |
    Ada
    Cy
    3
    Next: Ada
    Next: Ben
    Next: Cy
  text: Predict the six output lines first. Then save the code as `queue.py` and run the file. `queue[0]` is the first item, `queue[-1]` the last, and the loop visits the items in order. [src:psf-lists] [src:psf-for-statements]
- id: programming-in-python/lists-and-dictionaries/build-an-ordered-list/past-the-end
  title: Ask for an index past the end
  code: |
    queue = ["Ada", "Ben", "Cy"]
    print(queue[3])
  stdin: ""
  output: ""
  exception: IndexError
  text: Save the two lines as `end.py` and run the file. The list has items at 0, 1 and 2, so index 3 is out of range and the program stops with an IndexError. [src:psf-index-error]
```

## Trace

```quarry-trace
caption: Trace the queue program [src:psf-lists]
columns:
- Line
- Value
- Output
rows:
- cells:
  - '`print(queue[0])`'
  - '"Ada"'
  - Ada
  text: Index 0 is the first item. [src:psf-lists]
- cells:
  - '`print(queue[-1])`'
  - '"Cy"'
  - Cy
  text: Index -1 is the last item. [src:psf-lists]
- cells:
  - '`print(len(queue))`'
  - "3"
  - "3"
  text: The list has three items. [src:psf-lists]
- cells:
  - the for loop
  - each name in turn
  - 'Next: Ada, Next: Ben, Next: Cy'
  text: The loop name takes each item in order. [src:psf-for-statements]
```

## The trap

The usual slip is counting from 1. In a list of 3 items, `queue[3]` is not the last item: it is past the end, and the program stops with an IndexError. Use `queue[2]`, or `queue[-1]`. [src:psf-index-error] [src:psf-lists]

Square brackets do two jobs here. In `["Ada", "Ben"]` they make a list; after a name, as in `queue[0]`, they read an item. [src:psf-lists]

## Quick checks

```quarry-quick
- id: programming-in-python/lists-and-dictionaries/build-an-ordered-list/middle-item
  q: |-
    Predict what this program displays. The program reads no input.

    ~~~python
    colors = ["red", "green", "blue", "gold"]
    print(colors[1])
    print(colors[-1])
    print(len(colors))
    ~~~
  a: It displays green, gold and 4, each on its own line.
  why: Index 1 is the second item, green. Index -1 is the last item, gold. The list has four items.
  cite: psf-lists
- id: programming-in-python/lists-and-dictionaries/build-an-ordered-list/last-index
  q: A list `days` holds 7 items. What is the largest index you can use with it, counting from the start?
  a: The largest index is 6.
  why: Counting from 0, the indexes from the start run from 0 to one less than the length, so 0 to 6.
  cite: psf-lists
```
