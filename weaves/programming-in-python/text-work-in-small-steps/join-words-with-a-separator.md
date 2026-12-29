---
id: "912c5f18-7a90-57ac-86d9-f6efc624342b"
slug: join-words-with-a-separator
title: Join words with a separator
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/text-work-in-small-steps/join-words-with-a-separator
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-str-join
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Types: str.join'
    url: https://docs.python.org/3.13/library/stdtypes.html#str.join
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-str-type
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Types: Text Sequence Type, str'
    url: https://docs.python.org/3.13/library/stdtypes.html#text-sequence-type-str
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-type-error
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Exceptions: TypeError'
    url: https://docs.python.org/3.13/library/exceptions.html#TypeError
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-str-split
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Types: str.split'
    url: https://docs.python.org/3.13/library/stdtypes.html#str.split
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
---

# Join words with a separator

## In plain words

Beads on a cord have one knot between each pair, and none past the first or last bead.

`sep.join(items)` joins a list of strings into one string, with `sep` between each pair of items. [src:psf-str-join] The separator is the string the method is called on, so `", ".join(crops)` puts a comma and a space between the crops. [src:psf-str-join] Every item must be a string; a number among them raises a TypeError, so turn it into text first with `str()`. [src:psf-str-join] [src:psf-str-type]

Remember one sentence: the separator comes first, the list goes in the parentheses. To look it up, see str.join among the string methods in the Built-in Types page of the Python 3.13 library reference. [src:psf-str-join]

## Picture

```quarry-visual
caption: Three separators joining the list ['kale', 'pea'] [src:psf-str-join]
alt: A table of three separators used to join the list of kale and pea. A comma and a space gives kale, comma, space, pea. A dash gives kale-pea. The empty string gives kalepea, with nothing between. The first row is marked. [src:psf-str-join]
drawing:
  kind: value_rows
  params:
    headings:
    - Separator
    - Result
    rows:
    - - ''', '''
      - '''kale, pea'''
    - - '''-'''
      - '''kale-pea'''
    - - ''''''
      - '''kalepea'''
    focus:
    - 1
  alt: A table of three separators used to join the list of kale and pea. A comma and a space gives kale, comma, space, pea. A dash gives kale-pea. The empty string gives kalepea, with nothing between. The first row is marked. [src:psf-str-join]
```

![A table of three separators used to join the list of kale and pea. A comma and a space gives kale, comma, space, pea. A dash gives kale-pea. The empty string gives kalepea, with nothing between. The first row is marked.](./assets/diagrams/join-words-with-a-separator-picture-1.svg)

## Why it works

The separator goes only between items, so a list of three gives two separators and none at the ends. [src:psf-str-join] An empty separator, `""`, joins the items with nothing between them. [src:psf-str-join]

`str(3)` is `'3'`, the number written as text, [src:psf-str-type] which join accepts. [src:psf-str-join] Joining the pieces of a split with a separator of your choice rewrites a line in a new form, such as commas into bars.

## The rule

`sep.join(items)` returns one string of the items with `sep` between each pair and none at the ends; every item must be a string, or join raises a TypeError. [src:psf-str-join]

## How to do it

1. Put the pieces in a list of strings, turning any number into text with `str()`. [src:psf-str-type]
2. Choose the separator and call `.join` on it, with the list in the parentheses. [src:psf-str-join]
3. Print the result to check where the separators fell.

## Worked example

```quarry-example
- id: programming-in-python/text-work-in-small-steps/join-words-with-a-separator/three-separators
  title: Join one list three ways
  code: |
    crops = ["kale", "pea", "leek"]
    print(", ".join(crops))
    print(" / ".join(crops))
    print("".join(crops))
  stdin: ""
  output: |
    kale, pea, leek
    kale / pea / leek
    kalepealeek
  text: Predict the three lines, then run the file. Each separator goes between the three crops, twice in a line, and never at the ends; the empty separator adds no characters, so the names run together. [src:psf-str-join]
- id: programming-in-python/text-work-in-small-steps/join-words-with-a-separator/a-number-in-the-list
  title: A number in the list
  code: |
    row = ["kale", 3]
    print("-".join(row))
  stdin: ""
  output: ""
  exception: TypeError
  text: Run the file. The second item is the number 3, so join stops the program with a TypeError before anything prints. [src:psf-str-join] [src:psf-type-error]
- id: programming-in-python/text-work-in-small-steps/join-words-with-a-separator/text-first
  title: Turn the number into text first
  code: |
    row = ["kale", str(3)]
    print("-".join(row))
    parts = "kale,3,bed 2".split(",")
    print(" | ".join(parts))
  stdin: ""
  output: |
    kale-3
    kale | 3 | bed 2
  text: Run the file. `str(3)` gives the text `'3'`, so the join works; the second join puts bars where the split found commas. [src:psf-str-type] [src:psf-str-join] [src:psf-str-split]
```

## Trace

```quarry-trace
caption: Trace the join one list three ways program [src:psf-str-join]
columns:
- Separator
- Output
rows:
- cells:
  - '`", "`'
  - kale, pea, leek
  text: A comma and a space go between each pair. [src:psf-str-join]
- cells:
  - '`" / "`'
  - kale / pea / leek
  text: The separator can be any string, here a space, a slash and a space. [src:psf-str-join]
- cells:
  - '`""`'
  - kalepealeek
  text: The empty separator puts nothing between the items. [src:psf-str-join]
```

## The trap

A number in the list stops join with a TypeError; `str()` turns it into text first. [src:psf-str-join] [src:psf-str-type]

Writing the separator as the argument, as in `crops.join(", ")`, does not work: join belongs to the separator string, and the list goes inside its parentheses. [src:psf-str-join]

## Quick checks

```quarry-quick
- id: programming-in-python/text-work-in-small-steps/join-words-with-a-separator/a-date
  q: What does `'-'.join(['2026', '12', '02'])` give?
  a: '`''2026-12-02''`.'
  why: The separator goes between each pair of items and not at the ends.
  cite: psf-str-join
- id: programming-in-python/text-work-in-small-steps/join-words-with-a-separator/why-it-stops
  q: Why does `', '.join(['kale', 7])` stop with a TypeError?
  a: "7 is a number, and join takes strings only; `str(7)` fixes it."
  why: join raises a TypeError when an item of the list is not a string.
  cite: psf-str-join
```
