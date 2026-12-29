---
id: "0a654680-fbf2-5f85-ae70-2a930eeaf9e7"
slug: sort-numbers-and-strings
title: Sort numbers and strings
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/records-in-a-collection/sort-numbers-and-strings
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-sorted
    publisher: Python Software Foundation
    title: 'Python 3.13 Built-ins Reference, Built-in Functions: sorted'
    url: https://docs.python.org/3.13/builtins/functions.html#sorted
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: psf-list-sort
    publisher: Python Software Foundation
    title: 'Python 3.13 Built-ins Reference, Built-in Types: list.sort'
    url: https://docs.python.org/3.13/builtins/stdtypes.html#list.sort
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: psf-comparisons
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 6.10 Comparisons
    url: https://docs.python.org/3.13/reference/expressions.html#comparisons
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-more-on-lists
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 5.1 More on Lists
    url: https://docs.python.org/3.13/tutorial/datastructures.html#more-on-lists
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-sorting-howto
    publisher: Python Software Foundation
    title: Python 3.13 HOWTO, Sorting Techniques
    url: https://docs.python.org/3.13/howto/sorting.html
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: atbs-lists
    publisher: Al Sweigart
    title: 'Automate the Boring Stuff with Python, 3rd edition, chapter 6: Lists'
    url: https://automatetheboringstuff.com/3e/chapter6.html
    accessed: "2026-12-25"
    license: CC BY-NC-SA 3.0
  - id: uvm-comparison-operators
    publisher: Clayton Cafiero, University of Vermont
    title: 'An Introduction to Programming and Computer Science with Python: Comparison operators'
    url: https://www.uvm.edu/~cbcafier/cs1210/book/08_branching/comparison_operators.html
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
  - id: psf-shared-list-faq
    publisher: Python Software Foundation
    title: 'Python 3.13 Programming FAQ: Why did changing list ''y'' also change list ''x''?'
    url: https://docs.python.org/3.13/faq/programming.html#why-did-changing-list-y-also-change-list-x
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
---

# Sort numbers and strings

## In plain words

A clerk can hand you a sorted copy of a list, or reorder the list on the desk itself.

`sorted(counts)` returns a new list in ascending order and leaves `counts` as it was. [src:psf-sorted] [src:psf-sorting-howto] `counts.sort()` reorders the list itself and returns `None`. [src:psf-list-sort] [src:psf-more-on-lists] Both take `reverse=True` for descending order. [src:psf-sorting-howto] Strings are compared by the code points of their characters, so the capital letters A to Z come before the lower-case letters a to z: `"Kale"` sorts before `"leek"`. [src:psf-comparisons] [src:atbs-lists]

Remember one sentence: sorted gives a new list, sort changes the list. To look it up, see sorted in the Built-in Functions page and list.sort in the Built-in Types page of the Python 3.13 built-ins reference. [src:psf-sorted] [src:psf-list-sort]

## Picture

```quarry-visual
caption: sorted and sort on counts = [12, 3, 5]
alt: A table of two calls on the list 12, 3, 5. sorted of counts returns the new list 3, 5, 12 and leaves counts as 12, 3, 5. counts.sort returns None and leaves counts as 3, 5, 12. The first row is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Call
    - Returns
    - counts after
    rows:
    - - sorted(counts)
      - '[3, 5, 12]'
      - '[12, 3, 5]'
    - - counts.sort()
      - None
      - '[3, 5, 12]'
    focus:
    - 1
  alt: A table of two calls on the list 12, 3, 5. sorted of counts returns the new list 3, 5, 12 and leaves counts as 12, 3, 5. counts.sort returns None and leaves counts as 3, 5, 12. The first row is marked.
```

![A table of two calls on the list 12, 3, 5. sorted of counts returns the new list 3, 5, 12 and leaves counts as 12, 3, 5. counts.sort returns None and leaves counts as 3, 5, 12. The first row is marked.](./assets/diagrams/sort-numbers-and-strings-picture-1.svg)

## Why it works

`sort` works on the list in place and does not return the sorted list; it returns `None`. [src:psf-list-sort] [src:psf-more-on-lists] `sorted` builds a new list from the items it is given and returns it; [src:psf-sorted] the items must be ones Python can compare with each other, such as numbers with numbers or strings with strings. [src:psf-more-on-lists] [src:atbs-lists]

Two strings are compared character by character, and each character by its code point; the code point of `K` is smaller than that of `l`. [src:psf-comparisons] [src:uvm-comparison-operators] Tuples are compared item by item in the same way, so a list of records sorts by its first field, then by the second where the first fields are equal. [src:psf-sorting-howto]

## The rule

`sorted(seq)` returns a new sorted list and leaves `seq` unchanged; `lst.sort()` sorts `lst` in place and returns `None`; `reverse=True` gives descending order. [src:psf-sorted] [src:psf-sorting-howto] Strings and tuples are compared item by item, characters by their code points. [src:psf-comparisons]

## How to do it

1. To keep the original order too, write `new = sorted(old)`. [src:psf-sorted]
2. To reorder the list itself, write `old.sort()` on a line of its own, with no `=` before it. [src:psf-list-sort]
3. Add `reverse=True` inside the parentheses, a keyword argument, for largest first. [src:psf-sorted] [src:psf-list-sort]

## Worked example

```quarry-example
- id: programming-in-python/records-in-a-collection/sort-numbers-and-strings/copy-or-change
  title: A sorted copy, then a sorted list
  code: |
    counts = [12, 3, 5]
    print(sorted(counts))
    print(counts)
    counts.sort()
    print(counts)
  stdin: ""
  output: |
    [3, 5, 12]
    [12, 3, 5]
    [3, 5, 12]
  text: Predict the three lines, then run the file. `sorted` leaves `counts` as it was; `sort` changes it. [src:psf-sorted] [src:psf-list-sort]
- id: programming-in-python/records-in-a-collection/sort-numbers-and-strings/capitals-first
  title: A to Z before a to z
  code: |
    names = ["pea", "Kale", "leek"]
    print(sorted(names))
    print(sorted(names, reverse=True))
  stdin: ""
  output: |
    ['Kale', 'leek', 'pea']
    ['pea', 'leek', 'Kale']
  text: Run the file. The capital K comes before the lower-case letters a to z, and `reverse=True` reverses the order. [src:atbs-lists] [src:psf-sorted]
- id: programming-in-python/records-in-a-collection/sort-numbers-and-strings/sort-returns-none
  title: sort returns None
  code: |
    counts = [12, 3, 5]
    result = counts.sort()
    print(result)
    print(counts)
  stdin: ""
  output: |
    None
    [3, 5, 12]
  text: Predict both lines, then run the file. The sorted list is in `counts`; the name `result` holds only `None`. [src:psf-list-sort] [src:psf-more-on-lists]
```

## Trace

```quarry-trace
caption: Trace the a sorted copy, then a sorted list program
columns:
- Line
- counts
- Output
rows:
- cells:
  - '`counts = [12, 3, 5]`'
  - '[12, 3, 5]'
  - —
  text: The list is made in this order.
- cells:
  - '`print(sorted(counts))`'
  - '[12, 3, 5]'
  - '[3, 5, 12]'
  text: A new sorted list is printed; counts is unchanged. [src:psf-sorted]
- cells:
  - '`print(counts)`'
  - '[12, 3, 5]'
  - '[12, 3, 5]'
  text: counts still has its first order. [src:psf-sorted]
- cells:
  - '`counts.sort()`'
  - '[3, 5, 12]'
  - —
  text: The list itself is reordered. [src:psf-list-sort]
- cells:
  - '`print(counts)`'
  - '[3, 5, 12]'
  - '[3, 5, 12]'
  text: Printing the list shows the new order.
```

## The trap

`counts = counts.sort()` sorts the list and then binds `counts` to the `None` that sort returns, so the name no longer reaches the sorted list. [src:psf-list-sort] [src:psf-shared-list-faq]

Typed names in mixed case do not sort alphabetically by letter alone: `"Pea"` sorts before `"kale"`. [src:atbs-lists]

## Quick checks

```quarry-quick
- id: programming-in-python/records-in-a-collection/sort-numbers-and-strings/descending
  q: What does `sorted([4, 9, 1], reverse=True)` give?
  a: '`[9, 4, 1]`.'
  why: reverse=True sorts from largest to smallest.
  cite: psf-sorted
- id: programming-in-python/records-in-a-collection/sort-numbers-and-strings/after-sort
  q: '`plan = ["pea", "bean"]`. After the line `plan.sort()`, what does `print(plan)` display?'
  a: '[''bean'', ''pea''].'
  why: sort reorders the list itself into ascending order, so "bean" comes before "pea".
  cite: psf-list-sort
```
