---
id: c19a087b-b9f4-5e90-9965-96bf98619bd0
slug: update-an-item-by-index
title: Update an item by index
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/lists-and-dictionaries/update-an-item-by-index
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
  - id: psf-more-on-lists
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 5.1 More on Lists
    url: https://docs.python.org/3.13/tutorial/datastructures.html#more-on-lists
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-text
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3.1.2 Text
    url: https://docs.python.org/3.13/tutorial/introduction.html#text
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-index-error
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Exceptions: IndexError'
    url: https://docs.python.org/3.13/library/exceptions.html#IndexError
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
---

# Update an item by index

## In plain words

A whiteboard of scores can be wiped and rewritten, one cell at a time, and a new row can be added at the bottom.

A list can be changed in the same way: it is **mutable**. Assigning to an index, as in `scores[1] = 6`, replaces the item at that index. The method `append`, as in `scores.append(10)`, adds an item at the end, and the list grows by one. [src:psf-lists] [src:psf-more-on-lists]

A string is not mutable. Assigning to one character of a string stops the program with a TypeError. [src:psf-text]

Remember one sentence: an index assignment replaces one item, and `append` adds one at the end. To look it up, see sections 3.1.3 and 5.1 of the Python 3.13 tutorial, on lists. [src:psf-lists] [src:psf-more-on-lists]

## Picture

```quarry-visual
caption: The scores list after each line [src:psf-lists]
alt: A table of the list scores after each line. At the start it holds 7, 4 and 9, three items. After scores[1] = 6 it holds 7, 6 and 9, still three. After scores.append(10) it holds 7, 6, 9 and 10, four items. The row for scores[1] = 6 is marked. [src:psf-lists]
drawing:
  kind: value_rows
  params:
    headings:
    - Line
    - scores after it
    - len(scores)
    rows:
    - - start
      - '[7, 4, 9]'
      - "3"
    - - scores[1] = 6
      - '[7, 6, 9]'
      - "3"
    - - append(10)
      - '[7, 6, 9, 10]'
      - "4"
    focus:
    - 2
  alt: A table of the list scores after each line. At the start it holds 7, 4 and 9, three items. After scores[1] = 6 it holds 7, 6 and 9, still three. After scores.append(10) it holds 7, 6, 9 and 10, four items. The row for scores[1] = 6 is marked. [src:psf-lists]
```

![A table of the list scores after each line. At the start it holds 7, 4 and 9, three items. After scores\[1\] = 6 it holds 7, 6 and 9, still three. After scores.append(10) it holds 7, 6, 9 and 10, four items. The row for scores\[1\] = 6 is marked.](./assets/diagrams/update-an-item-by-index-picture-1.svg)

## Why it works

In `scores[1] = 6` the left side names one place in the list. Python puts the new value there and the old value, 4, is gone. The other items and the length do not change. [src:psf-lists]

`append` changes the list itself and adds the item after the last one. It gives back `None`, so a line such as `scores = scores.append(10)` would leave `scores` naming `None`. Call it on a line of its own. [src:psf-more-on-lists]

Index assignment replaces an item that exists; it does not add one. `scores[4] = 10` on a list of 4 items stops with an IndexError. [src:psf-index-error]

## The rule

A list is mutable. `a[i] = v` replaces the item at index `i` with `v` and keeps the length; `a.append(v)` adds `v` at the end and makes the list one item longer. A string is immutable: assigning to one of its characters raises a TypeError. [src:psf-lists] [src:psf-more-on-lists] [src:psf-text]

## How to do it

1. Write the list with each index under its item.
2. Before `name[i] = value`, check that index `i` names an item: for a list of n items, from 0 up to n - 1, or from -1 back to -n counting from the end. [src:psf-lists] [src:psf-index-error]
3. For `name[i] = value`, cross out the item at index `i` and write the new value there. [src:psf-lists]
4. For `name.append(value)`, write the value after the last item and add 1 to the length. [src:psf-more-on-lists]
5. Print the list to see its items after the changes, and print `len()` of it to see how many items it holds.

## Worked example

```quarry-example
- id: programming-in-python/lists-and-dictionaries/update-an-item-by-index/change-and-add
  title: Replace an item and add one
  code: |
    scores = [7, 4, 9]
    scores[1] = 6
    scores.append(10)
    print(scores)
    print(len(scores))
  stdin: ""
  output: |
    [7, 6, 9, 10]
    4
  text: Predict the two output lines first, then run the file. The second score changes from 4 to 6, and 10 joins the end. [src:psf-lists] [src:psf-more-on-lists]
- id: programming-in-python/lists-and-dictionaries/update-an-item-by-index/string-is-fixed
  title: Try to change one character of a string
  code: |
    code = "cat"
    code[0] = "b"
  stdin: ""
  output: ""
  exception: TypeError
  text: Save the two lines as `code.py` and run the file. A string cannot be changed, so the second line stops the program with a TypeError. Build a new string instead. [src:psf-text]
```

## Trace

```quarry-trace
caption: Trace the scores program [src:psf-lists]
columns:
- Line
- scores
- Output
rows:
- cells:
  - '`scores = [7, 4, 9]`'
  - '[7, 4, 9]'
  - —
  text: A list of three items. [src:psf-lists]
- cells:
  - '`scores[1] = 6`'
  - '[7, 6, 9]'
  - —
  text: Index 1, the second item, is replaced. [src:psf-lists]
- cells:
  - '`scores.append(10)`'
  - '[7, 6, 9, 10]'
  - —
  text: "10 is added at the end. [src:psf-more-on-lists]"
- cells:
  - '`print(scores)`'
  - '[7, 6, 9, 10]'
  - '[7, 6, 9, 10]'
  text: The list is printed in square brackets. [src:psf-lists]
- cells:
  - '`print(len(scores))`'
  - '[7, 6, 9, 10]'
  - "4"
  text: The list now has four items. [src:psf-lists]
```

## The trap

Assigning the result of `append` to the list's name loses that name for the list. `append` changes the list and gives back `None`, so after `scores = scores.append(10)` the list has grown, but `scores` names `None`. [src:psf-more-on-lists]

To add an item, use `append`, not an index one past the end: `scores[3] = 10` on a list of three items stops with an IndexError. [src:psf-index-error]

## Quick checks

```quarry-quick
- id: programming-in-python/lists-and-dictionaries/update-an-item-by-index/two-changes
  q: |-
    Predict what this program displays. The program reads no input.

    ~~~python
    marks = [3, 5, 8]
    marks[0] = 4
    marks.append(2)
    print(marks)
    ~~~
  a: It displays [4, 5, 8, 2].
  why: Index 0 changes from 3 to 4, and append adds 2 at the end.
  cite: psf-lists
- id: programming-in-python/lists-and-dictionaries/update-an-item-by-index/replace-keeps-length
  q: A list `row` holds 5 items. After `row[2] = 0`, how many items does it hold? After `row.append(0)` as well?
  a: It holds 5 items after the assignment, and 6 after the append.
  why: Index assignment replaces an item and keeps the length. append adds one item at the end.
  cite: psf-lists
```
