---
id: e8591fbf-94d5-500a-9078-81dab86fc5e7
slug: strip-surrounding-spaces
title: Strip surrounding spaces
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/text-work-in-small-steps/strip-surrounding-spaces
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-str-strip
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Types: str.strip'
    url: https://docs.python.org/3.13/library/stdtypes.html#str.strip
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-text
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3.1.2 Text
    url: https://docs.python.org/3.13/tutorial/introduction.html#text
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-input
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Functions: input'
    url: https://docs.python.org/3.13/library/functions.html#input
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-len
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Functions: len'
    url: https://docs.python.org/3.13/library/functions.html#len
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-expression-statements
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 7.1 Expression statements
    url: https://docs.python.org/3.13/reference/simple_stmts.html#expression-statements
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
---

# Strip surrounding spaces

## In plain words

A tailor trims the loose thread at each end of a seam and leaves the stitches between alone.

Text a person types often carries extra spaces at its ends. `s.strip()` gives a **copy** of the string with the whitespace at both ends removed; the spaces between words stay. [src:psf-str-strip] A string cannot be changed once it is made, so the method never alters `s` itself: keep the copy by assigning it, as in `name = name.strip()`. [src:psf-text]

Remember one sentence: strip() returns a trimmed copy, so assign it. To look it up, see str.strip among the string methods in the Built-in Types page of the Python 3.13 library reference. [src:psf-str-strip]

## Picture

```quarry-visual
caption: Three typed values and the copy strip() returns for each [src:psf-str-strip]
alt: A table of three typed values. Two spaces, kale, two spaces becomes kale. A space, red kale, a space becomes red kale, with the space between the words kept. kale with no spaces stays kale. The first row is marked. [src:psf-str-strip]
drawing:
  kind: value_rows
  params:
    headings:
    - Typed
    - After strip()
    rows:
    - - '''  kale  '''
      - '''kale'''
    - - ''' red kale '''
      - '''red kale'''
    - - '''kale'''
      - '''kale'''
    focus:
    - 1
  alt: A table of three typed values. Two spaces, kale, two spaces becomes kale. A space, red kale, a space becomes red kale, with the space between the words kept. kale with no spaces stays kale. The first row is marked. [src:psf-str-strip]
```

![A table of three typed values. Two spaces, kale, two spaces becomes kale. A space, red kale, a space becomes red kale, with the space between the words kept. kale with no spaces stays kale. The first row is marked.](./assets/diagrams/strip-surrounding-spaces-picture-1.svg)

## Why it works

`input()` drops the line break at the end of what is typed but keeps its spaces. [src:psf-input] So `'  kale'` and `'kale'` are different strings, and `len()` counts the spaces as characters. [src:psf-len] `strip()` with no argument removes whitespace from the two ends and nowhere else. [src:psf-str-strip]

Printing a value between two markers, such as square brackets joined on with `+`, makes the spaces at its ends visible: a plain `print` writes them too, but nothing shows where they start and stop. [src:psf-text]

## The rule

`s.strip()` returns a copy of `s` without the whitespace at its two ends; `s` itself is unchanged, so assign the result to keep it. [src:psf-str-strip] [src:psf-text]

## How to do it

1. Read the text, for example with `input()`. [src:psf-input]
2. Call `.strip()` on it and assign the result, such as `name = name.strip()`. [src:psf-str-strip]
3. Print the result between markers, such as `"[" + name + "]"`, to see whether any space is left. [src:psf-text]

## Worked example

```quarry-example
- id: programming-in-python/text-work-in-small-steps/strip-surrounding-spaces/see-the-spaces
  title: See the spaces, then trim them
  code: |
    name = input()
    print("[" + name + "]")
    print(len(name))
    name = name.strip()
    print("[" + name + "]")
    print(len(name))
  stdin: "  kale  \n"
  output: |
    [  kale  ]
    8
    [kale]
    4
  text: Save the code as `trim.py`, run the file and type two spaces, kale and two spaces. The brackets show the spaces, and `len` counts 8 characters before the trim and 4 after. [src:psf-input] [src:psf-len] [src:psf-str-strip]
- id: programming-in-python/text-work-in-small-steps/strip-surrounding-spaces/a-copy-not-a-change
  title: A copy, not a change
  code: |
    label = "  basil "
    label.strip()
    print("[" + label + "]")
    trimmed = label.strip()
    print("[" + trimmed + "]")
  stdin: ""
  output: |
    [  basil ]
    [basil]
  text: Predict both lines, then run the file. The call on the second line makes a trimmed copy and drops it, so `label` still has its spaces; the copy assigned to `trimmed` has none. [src:psf-str-strip] [src:psf-text] [src:psf-expression-statements]
```

## Trace

```quarry-trace
caption: Trace the see the spaces program with two spaces, kale and two spaces typed [src:psf-str-strip]
columns:
- Line
- name
- Output
rows:
- cells:
  - '`name = input()`'
  - '''  kale  '''
  - —
  text: The typed text is stored with its spaces; the line break is dropped. [src:psf-input]
- cells:
  - '`print(len(name))`'
  - '''  kale  '''
  - "8"
  text: Four spaces and four letters make 8 characters. [src:psf-len]
- cells:
  - '`name = name.strip()`'
  - '''kale'''
  - —
  text: The trimmed copy is assigned back to `name`. [src:psf-str-strip]
- cells:
  - '`print(len(name))`'
  - '''kale'''
  - "4"
  text: Only the four letters are left. [src:psf-len]
```

## The trap

In a program file, calling `name.strip()` on a line of its own changes nothing: it makes the trimmed copy and drops it, and `name` keeps its spaces. [src:psf-str-strip] [src:psf-text] [src:psf-expression-statements]

`strip()` leaves the spaces between words: `' red  kale '.strip()` is `'red  kale'`, with both inner spaces. [src:psf-str-strip]

## Quick checks

```quarry-quick
- id: programming-in-python/text-work-in-small-steps/strip-surrounding-spaces/trim-a-label
  q: What does `'  pea pod  '.strip()` give?
  a: '`''pea pod''`.'
  why: Whitespace goes from both ends; the space between the words stays.
  cite: psf-str-strip
- id: programming-in-python/text-work-in-small-steps/strip-surrounding-spaces/after-a-bare-call
  q: After `code = ' A7 '` and then `code.strip()` on a line of its own, what is `len(code)`?
  a: "4."
  why: strip() returns a copy and the copy was not assigned, so `code` still holds ' A7 ', four characters.
  cite: psf-str-strip
```
