---
id: aa38f80a-f109-5f5d-9dd3-2788c0664158
slug: search-and-replace-a-fragment
title: Search and replace a fragment
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/text-work-in-small-steps/search-and-replace-a-fragment
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-sequence-operations
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Types: Common Sequence Operations'
    url: https://docs.python.org/3.13/library/stdtypes.html#common-sequence-operations
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-str-find
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Types: str.find'
    url: https://docs.python.org/3.13/library/stdtypes.html#str.find
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-str-replace
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Types: str.replace'
    url: https://docs.python.org/3.13/library/stdtypes.html#str.replace
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-text
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3.1.2 Text
    url: https://docs.python.org/3.13/tutorial/introduction.html#text
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
---

# Search and replace a fragment

## In plain words

Find-and-replace in a word processor turns every "bed" in a note into "row" at once.

`fragment in s` is True when the fragment appears anywhere in `s`, and False when it does not. [src:psf-sequence-operations] `s.find(fragment)` gives the index where it first appears, or -1 when it does not appear. [src:psf-str-find] `s.replace(old, new)` returns a copy with the occurrences of `old` replaced by `new`. [src:psf-str-replace]

Remember one sentence: in asks whether, find asks where, replace makes a changed copy. To look them up, see Common Sequence Operations, str.find and str.replace in the Built-in Types page of the Python 3.13 library reference. [src:psf-sequence-operations] [src:psf-str-find] [src:psf-str-replace]

## Picture

```quarry-visual
caption: Three questions asked of s = 'bed 3, bed 4' [src:psf-str-find]
alt: 'A table of three questions about the string bed 3, bed 4. Whether bed is in it: True. Where bed first appears: index 0. Where pot appears: -1, because it does not. The pot row is marked. [src:psf-sequence-operations] [src:psf-str-find]'
drawing:
  kind: value_rows
  params:
    headings:
    - Question
    - Answer
    rows:
    - - '''bed'' in s'
      - "True"
    - - s.find('bed')
      - "0"
    - - s.find('pot')
      - "-1"
    focus:
    - 3
  alt: 'A table of three questions about the string bed 3, bed 4. Whether bed is in it: True. Where bed first appears: index 0. Where pot appears: -1, because it does not. The pot row is marked. [src:psf-sequence-operations] [src:psf-str-find]'
```

![A table of three questions about the string bed 3, bed 4. Whether bed is in it: True. Where bed first appears: index 0. Where pot appears: -1, because it does not. The pot row is marked.](./assets/diagrams/search-and-replace-a-fragment-picture-1.svg)

## Why it works

find counts from 0, as indexing does, so 0 means the fragment starts the string and is a real match; only -1 means it is not there. [src:psf-str-find] The documentation advises `in` when the only question is whether the fragment is there. [src:psf-str-find]

replace changes every occurrence when no count is given; a count of 1 or more changes at most that many, from the left: `s.replace("bed", "row", 1)` changes only the first. [src:psf-str-replace] Like strip, it returns a copy and leaves `s` as it was. [src:psf-str-replace] [src:psf-text]

## The rule

`fragment in s` gives True or False; `s.find(fragment)` gives the index of the first match or -1; `s.replace(old, new)` returns a copy with every occurrence of `old` replaced, or with a count of 1 or more as a third argument, at most that many from the left. [src:psf-sequence-operations] [src:psf-str-find] [src:psf-str-replace]

## How to do it

1. To ask whether a fragment is there, write `fragment in s`. [src:psf-sequence-operations]
2. To ask where, call `s.find(fragment)` and read -1 as not found. [src:psf-str-find]
3. To change it, assign the copy: `s = s.replace(old, new)`. [src:psf-str-replace]

## Worked example

```quarry-example
- id: programming-in-python/text-work-in-small-steps/search-and-replace-a-fragment/whether-and-where
  title: Ask whether, then where
  code: |
    note = "bed 3, bed 4"
    print("bed" in note)
    print("pot" in note)
    print(note.find("bed"))
    print(note.find("4"))
    print(note.find("pot"))
  stdin: ""
  output: |
    True
    False
    0
    11
    -1
  text: Predict the five lines, then run the file. bed starts the note, at index 0; the 4 is the twelfth character, index 11; pot is not there, so find gives -1. [src:psf-sequence-operations] [src:psf-str-find]
- id: programming-in-python/text-work-in-small-steps/search-and-replace-a-fragment/replace-all-or-one
  title: Replace every match, or one
  code: |
    note = "bed 3, bed 4"
    print(note.replace("bed", "row"))
    print(note.replace("bed", "row", 1))
    print(note)
  stdin: ""
  output: |
    row 3, row 4
    row 3, bed 4
    bed 3, bed 4
  text: Predict the three lines, then run the file. The first call replaces both matches, the second only the first, and the last line shows `note` unchanged. [src:psf-str-replace]
```

## Trace

```quarry-trace
caption: Trace the replace every match, or one program [src:psf-str-replace]
columns:
- Expression
- Value
rows:
- cells:
  - '`note.replace("bed", "row")`'
  - '''row 3, row 4'''
  text: Every bed becomes row. [src:psf-str-replace]
- cells:
  - '`note.replace("bed", "row", 1)`'
  - '''row 3, bed 4'''
  text: With a count of 1, only the first bed changes. [src:psf-str-replace]
- cells:
  - '`note`'
  - '''bed 3, bed 4'''
  text: Neither call changed `note`; each returned a copy. [src:psf-str-replace]
```

## The trap

find gives 0 for a fragment at the very start, and 0 is a real index; only -1 means not found. [src:psf-str-find]

`note.replace("bed", "row")` on a line of its own changes nothing: assign the copy it returns. [src:psf-str-replace] [src:psf-text]

## Quick checks

```quarry-quick
- id: programming-in-python/text-work-in-small-steps/search-and-replace-a-fragment/first-e
  q: What does `'leek'.find('e')` give?
  a: "1."
  why: find gives the lowest index where the fragment appears; the first e is at index 1.
  cite: psf-str-find
- id: programming-in-python/text-work-in-small-steps/search-and-replace-a-fragment/count-of-one
  q: What does `'a-b-c'.replace('-', '/', 1)` give?
  a: '`''a/b-c''`.'
  why: With a count of 1, only the first match is replaced.
  cite: psf-str-replace
```
