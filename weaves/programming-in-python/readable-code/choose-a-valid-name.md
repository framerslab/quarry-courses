---
id: "9df3cf89-6f3d-5969-9519-23a13e377a68"
slug: choose-a-valid-name
title: Choose a valid name
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/readable-code/choose-a-valid-name
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-identifiers
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 2.3 Identifiers and keywords
    url: https://docs.python.org/3.13/reference/lexical_analysis.html#identifiers
    accessed: "2026-12-06"
    license: Python Software Foundation License Version 2
  - id: think-python-debugging
    publisher: Allen B. Downey
    title: Think Python, 3rd Edition, 2.9 Debugging
    url: https://allendowney.github.io/ThinkPython/chap02.html#debugging
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
  - id: psf-operator-precedence
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 6.17 Operator precedence
    url: https://docs.python.org/3.13/reference/expressions.html#operator-precedence
    accessed: "2026-12-06"
    license: Python Software Foundation License Version 2
  - id: psf-print
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3.2 First Steps Towards Programming
    url: https://docs.python.org/3.13/tutorial/introduction.html#first-steps-towards-programming
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: w3docs-variable-names
    publisher: W3docs
    title: 'Python Variable Names: Rules and Best Practices, Allowed characters'
    url: https://www.w3docs.com/learn-python/variable-names#allowed-characters
    accessed: "2026-12-25"
    license: All rights reserved
---

# Choose a valid name

## In plain words

A label on a seed drawer has to follow the drawer's rules, or the drawer cannot be found again.

A name, which the language reference calls an **identifier**, may use the letters A to Z and a to z, the underscore `_` and the digits 0 to 9, but it may not start with a digit. [src:psf-identifiers] A name can be as long as you like, and case is significant: `bed_2` and `Bed_2` are two different names. [src:psf-identifiers] A line that uses a name breaking these rules, such as `2nd_bed`, is not valid Python, and the program stops with a SyntaxError before any line runs. [src:psf-identifiers] [src:think-python-debugging]

Remember one sentence: letters, digits and underscores, never a digit first, and capitals count. [src:psf-identifiers] To look it up, see section 2.3 of the Python 3.13 language reference, Identifiers and keywords. [src:psf-identifiers]

## Picture

```quarry-visual
caption: Which of four names Python accepts
alt: A table of four names. bed_2 is valid. _count, which starts with an underscore, is valid. 2nd_bed is not valid, because it starts with a digit. bed-2 is not a name, because a hyphen is not allowed in one. The third row is marked. [src:psf-identifiers]
drawing:
  kind: value_rows
  params:
    headings:
    - Name
    - Valid?
    rows:
    - - bed_2
      - "yes"
    - - _count
      - "yes"
    - - "2nd_bed"
      - 'no: digit first'
    - - bed-2
      - 'no: hyphen'
    focus:
    - 3
  alt: A table of four names. bed_2 is valid. _count, which starts with an underscore, is valid. 2nd_bed is not valid, because it starts with a digit. bed-2 is not a name, because a hyphen is not allowed in one. The third row is marked. [src:psf-identifiers]
```

![A table of four names. bed_2 is valid. _count, which starts with an underscore, is valid. 2nd_bed is not valid, because it starts with a digit. bed-2 is not a name, because a hyphen is not allowed in one. The third row is marked.](./assets/diagrams/choose-a-valid-name-picture-1.svg)

## Why it works

Within the ASCII characters, a name may contain the letters, the underscore and the digits, and only the first character may not be a digit. [src:psf-identifiers] `bed-2` is not one name: the hyphen is the minus sign, so Python reads it as `bed` minus `2`. [src:psf-identifiers] [src:psf-operator-precedence] [src:w3docs-variable-names]

Because case is significant, a name typed with a different capital is a different name, not a second spelling of the same one. [src:psf-identifiers]

## The rule

A name uses letters, digits and underscores, does not start with a digit, and is case-sensitive; a name that breaks the rules is a SyntaxError. [src:psf-identifiers] [src:think-python-debugging]

## How to do it

1. Start the name with a letter or an underscore. [src:psf-identifiers]
2. Use only letters, digits and underscores after that; join words with `_`, never with a hyphen or a space. [src:psf-identifiers]
3. Spell the name with the same capitals every time you use it. [src:psf-identifiers]

## Worked example

```quarry-example
- id: programming-in-python/readable-code/choose-a-valid-name/two-cases
  title: Two names that differ by a capital
  code: |
    bed_2 = 5
    Bed_2 = 7
    print(bed_2, Bed_2)
  stdin: ""
  output: "5 7\n"
  text: Run the file. `bed_2` and `Bed_2` are different names, so each keeps its own value [src:psf-identifiers], and print writes both, 5 and 7. [src:psf-print]
- id: programming-in-python/readable-code/choose-a-valid-name/digit-first
  title: A name that starts with a digit
  code: "2nd_bed = 5\nprint(2nd_bed)\n"
  stdin: ""
  output: ""
  exception: SyntaxError
  text: 'Run the file. `2nd_bed` starts with a digit, so the file is not valid Python: nothing prints, and the SyntaxError is reported before any line runs. [src:psf-identifiers] [src:think-python-debugging]'
```

## Trace

```quarry-trace
caption: Trace the two cases program
columns:
- Line
- Names
- Output
rows:
- cells:
  - '`bed_2 = 5`'
  - bed_2 = 5
  - —
  text: bed_2 is a valid name and gets 5. [src:psf-identifiers]
- cells:
  - '`Bed_2 = 7`'
  - bed_2 = 5, Bed_2 = 7
  - —
  text: Bed_2 differs by its capital B, so it is a second name. [src:psf-identifiers]
- cells:
  - '`print(bed_2, Bed_2)`'
  - —
  - "5 7"
  text: print writes both values with a space between them. [src:psf-print]
```

## The trap

An underscore can start a name, so `_count` is valid, but a digit cannot. [src:psf-identifiers]

The error from a bad name comes before anything runs: lines above `2nd_bed = 5` in the same file do not print either. [src:think-python-debugging]

## Quick checks

```quarry-quick
- id: programming-in-python/readable-code/choose-a-valid-name/which-valid
  q: 'Which of these are valid Python names: `seeds2`, `2seeds`, `seed_count`, `seed count`?'
  a: seeds2 and seed_count.
  why: "2seeds starts with a digit, and seed count has a space, which a name cannot contain."
  cite: psf-identifiers
- id: programming-in-python/readable-code/choose-a-valid-name/case-counts
  q: After `Beds = 3`, is `beds` assigned?
  a: No.
  why: Case is significant, so Beds and beds are different names, and only Beds was assigned.
  cite: psf-identifiers
```
