---
id: "5c8cbc40-7b12-58ea-87d1-4272f4534267"
slug: split-a-short-line
title: Split a short line
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/text-work-in-small-steps/split-a-short-line
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-str-split
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Types: str.split'
    url: https://docs.python.org/3.13/library/stdtypes.html#str.split
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-lists
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3.1.3 Lists
    url: https://docs.python.org/3.13/tutorial/introduction.html#lists
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-len
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Functions: len'
    url: https://docs.python.org/3.13/library/functions.html#len
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-str-strip
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Types: str.strip'
    url: https://docs.python.org/3.13/library/stdtypes.html#str.strip
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-index-error
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Exceptions: IndexError'
    url: https://docs.python.org/3.13/library/exceptions.html#IndexError
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
---

# Split a short line

## In plain words

A pencil mark at each comma of a note cuts it into the items it lists.

`s.split(",")` cuts a string at every comma and gives the pieces as a **list**: the pieces in order, written in square brackets. [src:psf-str-split] [src:psf-lists] With no argument, `s.split()` cuts at runs of whitespace and leaves no empty pieces at the ends. [src:psf-str-split] A list is indexed like a string, from 0, and `len()` counts its items. [src:psf-lists] [src:psf-len]

Remember one sentence: split() turns one string into a list of pieces. To look it up, see str.split among the string methods in the Built-in Types page of the Python 3.13 library reference. [src:psf-str-split]

## Picture

```quarry-visual
caption: Three lines and the list split(',') gives for each [src:psf-str-split]
alt: A table of three lines split at commas. kale,3 gives the list of kale and 3. pea, with no comma, gives a list of one item, pea. A line that starts with a comma, then 3, gives an empty string and 3. That row is marked. [src:psf-str-split]
drawing:
  kind: value_rows
  params:
    headings:
    - Line
    - split(',')
    rows:
    - - kale,3
      - '[''kale'', ''3'']'
    - - pea
      - '[''pea'']'
    - - ',3'
      - '['''', ''3'']'
    focus:
    - 3
  alt: A table of three lines split at commas. kale,3 gives the list of kale and 3. pea, with no comma, gives a list of one item, pea. A line that starts with a comma, then 3, gives an empty string and 3. That row is marked. [src:psf-str-split]
```

![A table of three lines split at commas. kale,3 gives the list of kale and 3. pea, with no comma, gives a list of one item, pea. A line that starts with a comma, then 3, gives an empty string and 3. That row is marked.](./assets/diagrams/split-a-short-line-picture-1.svg)

## Why it works

With a separator such as `","`, every comma cuts: two commas side by side leave an empty string between them, and a line with no comma gives a list of one item. [src:psf-str-split] Without an argument, a run of spaces counts as one cut and the ends give no empty pieces, which suits words typed with uneven spacing. [src:psf-str-split]

The pieces are strings: the `'3'` from `'kale,3'` is text, not the number 3. [src:psf-str-split]

## The rule

`s.split(sep)`, with a separator that is not empty, returns the list of the pieces of `s` between each `sep`; `s.split()` splits at runs of whitespace and returns no empty pieces. [src:psf-str-split] Index the list from 0 and count it with `len()`. [src:psf-lists] [src:psf-len]

## How to do it

1. Decide what separates the pieces: a mark such as a comma, or spaces.
2. Pass the mark as the argument, such as `.split(",")` for commas or `.split("/")` for slashes, or call `.split()` for spaces, and assign the list. [src:psf-str-split]
3. Print the list to check the pieces, then take each one by its index, `parts[0]` first. [src:psf-lists]

## Worked example

```quarry-example
- id: programming-in-python/text-work-in-small-steps/split-a-short-line/split-at-commas
  title: Split at commas
  code: |
    line = "kale,3,bed 2"
    parts = line.split(",")
    print(parts)
    print(len(parts))
    print(parts[0])
    print(parts[2])
  stdin: ""
  output: |
    ['kale', '3', 'bed 2']
    3
    kale
    bed 2
  text: Predict the four lines, then run the file. Two commas cut the line into three pieces, and the space inside `bed 2` stays in its piece. [src:psf-str-split] `len` counts the three items, and indexes 0 and 2 pick the first and the third. [src:psf-lists] [src:psf-len]
- id: programming-in-python/text-work-in-small-steps/split-a-short-line/split-at-spaces
  title: Split at spaces, two ways
  code: |
    typed = "  red   kale  "
    print(typed.split())
    print(typed.split(" "))
  stdin: ""
  output: |
    ['red', 'kale']
    ['', '', 'red', '', '', 'kale', '', '']
  text: Run the file. With no argument, the runs of spaces count as single cuts; with `" "`, every single space cuts, and the spaces side by side leave empty strings. [src:psf-str-split]
- id: programming-in-python/text-work-in-small-steps/split-a-short-line/past-the-last-piece
  title: Ask for a piece that is not there
  code: |
    parts = "kale,3".split(",")
    print(parts[0])
    print(parts[2])
  stdin: ""
  output: |
    kale
  exception: IndexError
  text: Predict the output first, then run the file. The line splits into two pieces, indexes 0 and 1, so `parts[2]` stops the program with an IndexError. [src:psf-str-split] [src:psf-index-error]
```

## Trace

```quarry-trace
caption: Trace the split at commas program [src:psf-str-split]
columns:
- Expression
- Value
rows:
- cells:
  - '`line.split(",")`'
  - '[''kale'', ''3'', ''bed 2'']'
  text: Two commas cut the line into three pieces. [src:psf-str-split]
- cells:
  - '`len(parts)`'
  - "3"
  text: The list has three items. [src:psf-len]
- cells:
  - '`parts[0]`'
  - '''kale'''
  text: Index 0 is the first piece. [src:psf-lists]
- cells:
  - '`parts[2]`'
  - '''bed 2'''
  text: Index 2 is the third piece, with its inner space. [src:psf-lists]
```

## The trap

`'kale, 3'.split(",")` keeps the space after the comma: the second piece is `' 3'`. Strip a piece before using it, as in `parts[1].strip()`. [src:psf-str-split] [src:psf-str-strip]

Asking for an index past the last piece, such as `parts[3]` of three pieces, stops the program with an IndexError. [src:psf-index-error]

## Quick checks

```quarry-quick
- id: programming-in-python/text-work-in-small-steps/split-a-short-line/two-commas
  q: What does `'pea,,beet'.split(',')` give?
  a: '`[''pea'', '''', ''beet'']`.'
  why: Each comma cuts, so two commas in a row leave an empty string between them.
  cite: psf-str-split
- id: programming-in-python/text-work-in-small-steps/split-a-short-line/uneven-spaces
  q: What does `' leek  chard '.split()` give?
  a: '`[''leek'', ''chard'']`.'
  why: Without a separator, a run of spaces counts as one cut and the ends give no empty pieces.
  cite: psf-str-split
```
