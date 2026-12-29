---
id: "93e1a857-3475-537a-9467-81135246c89d"
slug: space-a-line-for-a-reader
title: Space a line for a reader
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/readable-code/space-a-line-for-a-reader
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-coding-style
    publisher: Python Software Foundation
    title: 'Python 3.13 Tutorial, 4.10 Intermezzo: Coding Style'
    url: https://docs.python.org/3.13/tutorial/controlflow.html#intermezzo-coding-style
    accessed: "2026-12-06"
    license: Python Software Foundation License Version 2
  - id: pep8
    publisher: Guido van Rossum, Barry Warsaw and Alyssa Coghlan
    title: 'PEP 8: Style Guide for Python Code'
    url: https://peps.python.org/pep-0008/
    accessed: "2026-12-06"
    license: Public domain
  - id: psf-defining-functions
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 4.8 Defining Functions
    url: https://docs.python.org/3.13/tutorial/controlflow.html#defining-functions
    accessed: "2026-12-06"
    license: Python Software Foundation License Version 2
  - id: psf-indentation
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 2.1.8 Indentation
    url: https://docs.python.org/3.13/reference/lexical_analysis.html#indentation
    accessed: "2026-12-06"
    license: Python Software Foundation License Version 2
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
  - id: psf-whitespace
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 2.1.9 Whitespace between tokens
    url: https://docs.python.org/3.13/reference/lexical_analysis.html#whitespace-between-tokens
    accessed: "2026-12-06"
    license: Python Software Foundation License Version 2
  - id: automate-python-basics
    publisher: Al Sweigart
    title: 'Automate the Boring Stuff with Python, 3rd Edition, Chapter 1: Python Basics'
    url: https://automatetheboringstuff.com/3e/chapter1.html
    accessed: "2026-12-25"
    license: CC BY-NC-SA 3.0
    section: Entering Expressions into the Interactive Shell
  - id: think-python-strings
    publisher: Allen B. Downey
    title: Think Python, 3rd Edition, 8.1 A string is a sequence
    url: https://allendowney.github.io/ThinkPython/chap08.html#a-string-is-a-sequence
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
---

# Space a line for a reader

## In plain words

A list written with gaps between the items is quicker to read than one run together.

The tutorial's points from PEP 8 include: use 4 spaces for each level of indentation and no tabs, keep lines to 79 characters, and put spaces around operators and after commas. [src:psf-coding-style] PEP 8 always puts a single space on each side of assignment and of comparisons, and when operators of different priority are mixed it suggests the spaces around the lowest-priority ones, as in `b = 3 + 4*2`. [src:pep8] Spaces between the numbers and operators of a sum change how it reads, not what it computes: `a=3+4*2` and `b = 3 + 4*2` both give 11. [src:automate-python-basics]

Remember one sentence: one space around `=` and comparisons, 4 spaces to indent, 79 characters a line. [src:pep8] [src:psf-coding-style] To look it up, see section 4.10 of the Python 3.13 tutorial, Intermezzo: Coding Style. [src:psf-coding-style]

## Picture

```quarry-visual
caption: The same sum written without spaces and in PEP 8 style
alt: A table of the same sum written two ways. Written as a=3+4*2 with no spaces, it gives 11. Written as b = 3 + 4*2, with spaces around the equals sign and the plus sign, it also gives 11. The second row is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Written
    - Value
    rows:
    - - a=3+4*2
      - "11"
    - - b = 3 + 4*2
      - "11"
    focus:
    - 2
  alt: A table of the same sum written two ways. Written as a=3+4*2 with no spaces, it gives 11. Written as b = 3 + 4*2, with spaces around the equals sign and the plus sign, it also gives 11. The second row is marked.
```

![A table of the same sum written two ways. Written as a=3+4*2 with no spaces, it gives 11. Written as b = 3 + 4*2, with spaces around the equals sign and the plus sign, it also gives 11. The second row is marked.](./assets/diagrams/space-a-line-for-a-reader-picture-1.svg)

## Why it works

Multiplication is done before addition whatever the spacing, so `4*2` is worked out first in both lines. [src:psf-operator-precedence] [src:automate-python-basics] The style guide suggests spaces around the operators with the lowest priority, which leaves the higher-priority part `4*2` close together. [src:pep8]

Indentation is different: Python uses the leading whitespace of a line to work out which statements are grouped together, so it must be consistent [src:psf-indentation]; the style guide's choice is 4 spaces for each level. [src:psf-coding-style]

## The rule

PEP 8 uses a single space on each side of assignment and comparisons, 4 spaces for each level of indentation, and lines of at most 79 characters. [src:pep8] [src:psf-coding-style] Outside a string, a space between two parts of a statement, such as around `=` or after a comma, does not change its result; [src:automate-python-basics] [src:psf-whitespace] a space inside a string changes the string, [src:think-python-strings] and a space inside a name, a number or an operator such as `==` splits it in two. [src:psf-whitespace]

## How to do it

1. Put one space on each side of `=`, `==`, `<` and the other comparisons. [src:pep8]
2. Put a space after each comma that separates two items, as in `share(12, 4)`. [src:psf-coding-style]
3. Indent each level of a block with 4 spaces, and break a line that runs past 79 characters. [src:psf-coding-style]

## Worked example

```quarry-example
- id: programming-in-python/readable-code/space-a-line-for-a-reader/same-result
  title: The same sum, spaced two ways
  code: |
    a=3+4*2
    b = 3 + 4*2
    print(a == b, b)
  stdin: ""
  output: |
    True 11
  text: Predict the line, then run the file. The spaces change nothing Python computes, so `a` and `b` are equal [src:automate-python-basics], and print writes True and 11. [src:psf-print]
- id: programming-in-python/readable-code/space-a-line-for-a-reader/four-spaces
  title: A function indented with 4 spaces
  code: |
    def share(seeds, beds):
        return seeds // beds


    print(share(12, 4))
  stdin: ""
  output: "3\n"
  text: Run the file. As in the Functions unit, the call `share(12, 4)` gives `seeds` the value 12 and `beds` the value 4, and the function returns 12 // 4 [src:psf-defining-functions], which print writes as 3. [src:psf-print] The body of `share` is indented 4 spaces [src:psf-coding-style], and two blank lines separate the top-level function from the code after it. [src:pep8]
```

## Trace

```quarry-trace
caption: Trace the same sum program
columns:
- Line
- Names
- Output
rows:
- cells:
  - '`a=3+4*2`'
  - a = 11
  - —
  text: "4*2 is 8 and 3 + 8 is 11, with no spaces."
- cells:
  - '`b = 3 + 4*2`'
  - a = 11, b = 11
  - —
  text: The spaced line gives the same 11.
- cells:
  - '`print(a == b, b)`'
  - —
  - True 11
  text: a == b is True, and print writes it and 11 with a space between. [src:psf-print]
```

## The trap

The spaces between the numbers and operators of a sum change nothing [src:automate-python-basics], but a space at the start of a statement does: it changes the statement's indent, which decides the block the line belongs to, and an indent that matches no outer level, when a line moves back out of a block, stops the file with an error. [src:psf-indentation]

Spacing does not change the order of operations: [src:automate-python-basics] `3+4 * 2` is still 11, and spacing that suggests otherwise only misleads the reader.

## Quick checks

```quarry-quick
- id: programming-in-python/readable-code/space-a-line-for-a-reader/space-this
  q: Rewrite `total=price*2` with PEP 8 spacing.
  a: total = price * 2.
  why: Assignment gets one space on each side, and the tutorial's style puts spaces around operators.
  cite: psf-coding-style
- id: programming-in-python/readable-code/space-a-line-for-a-reader/how-far-to-indent
  q: How many spaces does the style guide use for each level of indentation, and what is its longest line?
  a: "4 spaces, and 79 characters."
  why: The tutorial's coding style points ask for 4-space indentation and lines of at most 79 characters.
  cite: psf-coding-style
```
