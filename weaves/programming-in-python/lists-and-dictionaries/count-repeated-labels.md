---
id: "67b3c84a-82a6-5521-bdff-a9e89c6ad872"
slug: count-repeated-labels
title: Count repeated labels
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/lists-and-dictionaries/count-repeated-labels
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-dictionaries
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 5.5 Dictionaries
    url: https://docs.python.org/3.13/tutorial/datastructures.html#dictionaries
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-if-reference
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 8.1 The if statement
    url: https://docs.python.org/3.13/reference/compound_stmts.html#the-if-statement
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-key-error
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Exceptions: KeyError'
    url: https://docs.python.org/3.13/library/exceptions.html#KeyError
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-augmented-assignment
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 7.2.1 Augmented assignment statements
    url: https://docs.python.org/3.13/reference/simple_stmts.html#augmented-assignment-statements
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-more-on-lists
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 5.1 More on Lists
    url: https://docs.python.org/3.13/tutorial/datastructures.html#more-on-lists
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-for-statements
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 4.2 for Statements
    url: https://docs.python.org/3.13/tutorial/controlflow.html#for-statements
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
---

# Count repeated labels

## In plain words

A tally sheet for a vote has one line for each answer. Each new ballot either adds a mark to a line already there or starts a new line.

A dictionary makes the same tally: each **label** is a key, and its value is how many times it has appeared. Go through the labels with a for loop. If a label is already a key, add 1 to its count; otherwise store it with the count 1. [src:psf-dictionaries] [src:psf-if-reference]

Remember one sentence: add 1 for a label you have seen, store 1 for a new one. To look up the dictionary operations, see section 5.5 of the Python 3.13 tutorial. [src:psf-dictionaries]

## Picture

```quarry-visual
caption: The first three passes of the vote count [src:psf-dictionaries]
alt: A table of the first three passes of the vote count. The first vote, tea, is not a key, so tea is stored with 1. Milk is not a key either, so milk is stored with 1. The next tea is already a key, so its count becomes 2. The third row is marked. [src:psf-dictionaries]
drawing:
  kind: value_rows
  params:
    headings:
    - Vote
    - Already a key?
    - counts after
    rows:
    - - tea
      - "no"
      - tea 1
    - - milk
      - "no"
      - tea 1, milk 1
    - - tea
      - "yes"
      - tea 2, milk 1
    focus:
    - 3
  alt: A table of the first three passes of the vote count. The first vote, tea, is not a key, so tea is stored with 1. Milk is not a key either, so milk is stored with 1. The next tea is already a key, so its count becomes 2. The third row is marked. [src:psf-dictionaries]
```

![A table of the first three passes of the vote count. The first vote, tea, is not a key, so tea is stored with 1. Milk is not a key either, so milk is stored with 1. The next tea is already a key, so its count becomes 2. The third row is marked.](./assets/diagrams/count-repeated-labels-picture-1.svg)

## Why it works

The `if` decides between two different steps. `counts[vote] += 1` reads the old count, so it works only for a label already stored; for a new label that read would raise a KeyError. So a new label is stored with 1 instead. [src:psf-if-reference] [src:psf-key-error] [src:psf-augmented-assignment]

The counts start as an empty dictionary, `{}`, before the loop, like any running total. [src:psf-dictionaries]

When the labels are in a list and only one label's count is needed, `votes.count("tea")` gives it directly. [src:psf-more-on-lists] The dictionary tally gives every label's count in one pass of the loop. [src:psf-for-statements]

## The rule

To count labels, start with an empty dictionary. For each label, add 1 to its value when it is already a key, and store it with 1 when it is not. After the loop, each key's value is the number of times that label appeared. [src:psf-dictionaries] [src:psf-if-reference]

## How to do it

1. Set `counts = {}` above the loop. [src:psf-dictionaries]
2. Loop over the labels with a for loop. [src:psf-for-statements]
3. Inside the loop, test `if label in counts:`. [src:psf-if-reference] [src:psf-dictionaries]
4. When it is true, write `counts[label] += 1`; otherwise write `counts[label] = 1`, which stores the new key. [src:psf-augmented-assignment] [src:psf-dictionaries]
5. After the loop, read a count with `counts[label]` or print the whole dictionary.

## Worked example

```quarry-example
- id: programming-in-python/lists-and-dictionaries/count-repeated-labels/count-the-votes
  title: Count five votes
  code: |
    votes = ["tea", "milk", "tea", "water", "tea"]
    counts = {}
    for vote in votes:
        if vote in counts:
            counts[vote] += 1
        else:
            counts[vote] = 1
    print(counts)
    print(counts["tea"])
  stdin: ""
  output: |
    {'tea': 3, 'milk': 1, 'water': 1}
    3
  text: Predict the two output lines first, then run the file. tea is counted three times; milk and water once each, and the keys appear in the order they were first stored. [src:psf-dictionaries]
```

## Trace

```quarry-trace
caption: Trace the vote count [src:psf-dictionaries]
columns:
- vote
- In counts?
- counts after the pass
rows:
- cells:
  - tea
  - "no"
  - tea 1
  text: A new label is stored with 1. [src:psf-dictionaries]
- cells:
  - milk
  - "no"
  - tea 1, milk 1
  text: Another new label. [src:psf-dictionaries]
- cells:
  - tea
  - "yes"
  - tea 2, milk 1
  text: tea is a key, so 1 is added. [src:psf-augmented-assignment]
- cells:
  - water
  - "no"
  - tea 2, milk 1, water 1
  text: A third label is stored with 1. [src:psf-dictionaries]
- cells:
  - tea
  - "yes"
  - tea 3, milk 1, water 1
  text: tea reaches 3. [src:psf-augmented-assignment]
```

## The trap

Writing only `counts[vote] += 1` stops at the first vote with a KeyError, because the count is read before anything was stored for that key. [src:psf-key-error] [src:psf-augmented-assignment] The `else` branch stores the first 1. [src:psf-if-reference] [src:psf-dictionaries]

Setting `counts = {}` inside the loop empties the tally on every pass, and only the last vote would be left. Put it above the loop. [src:psf-for-statements]

## Quick checks

```quarry-quick
- id: programming-in-python/lists-and-dictionaries/count-repeated-labels/count-letters
  q: |-
    Predict what this program displays. The program reads no input.

    ~~~python
    counts = {}
    for ch in "abba":
        if ch in counts:
            counts[ch] += 1
        else:
            counts[ch] = 1
    print(counts)
    ~~~
  a: 'It displays {''a'': 2, ''b'': 2}.'
  why: a is stored with 1, b is stored with 1, then b and a each get 1 more. The keys keep the order a, b.
  cite: psf-dictionaries
- id: programming-in-python/lists-and-dictionaries/count-repeated-labels/list-count
  q: '`tags = ["red", "blue", "red", "red"]`. What does `print(tags.count("red"))` display?'
  a: It displays 3.
  why: The list method count gives the number of times the value appears in the list.
  cite: psf-more-on-lists
```
