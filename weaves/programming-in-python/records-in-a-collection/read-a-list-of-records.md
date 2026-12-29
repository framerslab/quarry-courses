---
id: "6fa6f8a5-16ee-5c34-9816-f78164a0eae1"
slug: read-a-list-of-records
title: Read a list of records
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/records-in-a-collection/read-a-list-of-records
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
  - id: psf-looping
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 5.6 Looping Techniques
    url: https://docs.python.org/3.13/tutorial/datastructures.html#looping-techniques
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-more-on-lists
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 5.1 More on Lists
    url: https://docs.python.org/3.13/tutorial/datastructures.html#more-on-lists
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-print
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Functions: print'
    url: https://docs.python.org/3.13/library/functions.html#print
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-len
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Functions: len'
    url: https://docs.python.org/3.13/library/functions.html#len
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-augmented-assignment
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 7.2.1 Augmented assignment statements
    url: https://docs.python.org/3.13/reference/simple_stmts.html#augmented-assignment-statements
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
  - id: psf-naming-and-binding
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 4.2 Naming and binding
    url: https://docs.python.org/3.13/reference/executionmodel.html#naming-and-binding
    accessed: "2026-12-05"
    license: Python Software Foundation License Version 2
---

# Read a list of records

## In plain words

A seed tray holds a row of packets, each with its own name and count.

A list can hold tuples, one **record** per item: `seeds = [("kale", 3), ("pea", 12)]`. [src:psf-tuples] [src:psf-more-on-lists] A for loop with two names, `for name, packets in seeds:`, unpacks each record as it comes, so the body can use both fields. [src:psf-tuples] [src:psf-looping] One field of one record is reached with two indexes: `seeds[1][0]` is the first field of the second record, `"pea"`. [src:psf-tuples]

Remember one sentence: one tuple per record, one loop that unpacks them. To look it up, see sections 5.3 and 5.6 of the Python 3.13 tutorial. [src:psf-tuples] [src:psf-looping]

## Picture

```quarry-visual
caption: Reaching into the second record of seeds [src:psf-tuples]
alt: A table of three expressions on the list seeds of kale 3, pea 12 and leek 5. seeds index 1 is the tuple pea, 12. seeds index 1, index 0 is the string pea. seeds index 1, index 1 is 12. The second row is marked. [src:psf-tuples]
drawing:
  kind: value_rows
  params:
    headings:
    - Expression
    - Value
    rows:
    - - seeds[1]
      - ('pea', 12)
    - - seeds[1][0]
      - '''pea'''
    - - seeds[1][1]
      - "12"
    focus:
    - 2
  alt: A table of three expressions on the list seeds of kale 3, pea 12 and leek 5. seeds index 1 is the tuple pea, 12. seeds index 1, index 0 is the string pea. seeds index 1, index 1 is 12. The second row is marked. [src:psf-tuples]
```

![A table of three expressions on the list seeds of kale 3, pea 12 and leek 5. seeds index 1 is the tuple pea, 12. seeds index 1, index 0 is the string pea. seeds index 1, index 1 is 12. The second row is marked.](./assets/diagrams/read-a-list-of-records-picture-1.svg)

## Why it works

The loop takes the records one at a time, in order, and the two names on the `for` line unpack each one, as an assignment would. [src:psf-looping] [src:psf-tuples] The first index picks the record from the list and the second picks the field from the tuple, read from left to right. [src:psf-tuples]

Keeping each record as one tuple keeps its name and its count together: sorting or moving the record moves both fields at once.

## The rule

In `for a, b in records:`, each record is unpacked into a and b in turn; `records[i][j]` is field j of record i, both counted from 0. [src:psf-looping] [src:psf-tuples]

## How to do it

1. Write each record as a tuple with its fields in the same order, and put the records in a list. [src:psf-tuples]
2. Loop with one name for each field: `for name, packets in seeds:`. [src:psf-looping]
3. To reach one field outside the loop, index the record first and the field second: `seeds[1][0]`. [src:psf-tuples]

## Worked example

```quarry-example
- id: programming-in-python/records-in-a-collection/read-a-list-of-records/print-each-record
  title: Print each record
  code: |
    seeds = [("kale", 3), ("pea", 12), ("leek", 5)]
    for name, packets in seeds:
        print(name, packets)
    print(seeds[1][0])
    print(len(seeds))
  stdin: ""
  output: |
    kale 3
    pea 12
    leek 5
    pea
    3
  text: Predict the five lines, then run the file. The loop unpacks each record into two names; `print` puts one space between the name and the count; `seeds[1][0]` is the second record's name, and `len` counts the records. [src:psf-looping] [src:psf-tuples] [src:psf-print] [src:psf-len]
- id: programming-in-python/records-in-a-collection/read-a-list-of-records/total-the-counts
  title: Total the counts
  code: |
    seeds = [("kale", 3), ("pea", 12), ("leek", 5)]
    total = 0
    for name, packets in seeds:
        total += packets
    print(total)
  stdin: ""
  output: "20\n"
  text: Run the file. Each pass takes one record [src:psf-looping], and `+=` adds its count to the total, giving 3, then 15, then 20. [src:psf-augmented-assignment]
```

## Trace

```quarry-trace
caption: Trace the total the counts program [src:psf-looping]
columns:
- Pass
- name
- packets
- total
rows:
- cells:
  - start
  - —
  - —
  - "0"
  text: Before the loop, `total = 0` binds total to 0. [src:psf-naming-and-binding]
- cells:
  - "1"
  - kale
  - "3"
  - "3"
  text: The first record is unpacked [src:psf-looping], and `+=` adds its count. [src:psf-augmented-assignment]
- cells:
  - "2"
  - pea
  - "12"
  - "15"
  text: The second pass unpacks pea [src:psf-looping], and `+=` adds 12. [src:psf-augmented-assignment]
- cells:
  - "3"
  - leek
  - "5"
  - "20"
  text: The last pass unpacks leek and `+=` adds 5 [src:psf-augmented-assignment]; the loop ends after the last record. [src:psf-looping]
```

## The trap

The two indexes go list first, then tuple: `seeds[0][1]` is the first record's count, 3, while `seeds[1][0]` is the second record's name. [src:psf-tuples]

A loop with one name, `for seed in seeds:`, gives the whole tuple each pass; unpack it, or index it, to reach a field. [src:psf-looping] [src:psf-tuples]

## Quick checks

```quarry-quick
- id: programming-in-python/records-in-a-collection/read-a-list-of-records/second-count
  q: '`seeds = [("kale", 3), ("pea", 12), ("leek", 5)]`. What is `seeds[2][1]`?'
  a: "5."
  why: Index 2 picks the third record, ("leek", 5), and index 1 picks its count.
  cite: psf-tuples
- id: programming-in-python/records-in-a-collection/read-a-list-of-records/loop-names
  q: Records are tuples of a name, a bed and a count, such as `("kale", "bed 2", 3)`. How many names does the `for` line need to unpack each one?
  a: Three, such as `for name, bed, packets in records:`.
  why: Unpacking needs one name for each item of the tuple.
  cite: psf-tuples
```
