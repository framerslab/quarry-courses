---
id: "9a29a3da-d533-52ae-aeb8-98c7176b6bdf"
slug: write-a-comment
title: Write a comment
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/readable-code/write-a-comment
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-intro-comments
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3. An Informal Introduction to Python
    url: https://docs.python.org/3.13/tutorial/introduction.html#an-informal-introduction-to-python
    accessed: "2026-12-06"
    license: Python Software Foundation License Version 2
  - id: psf-comments
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 2.1.3 Comments
    url: https://docs.python.org/3.13/reference/lexical_analysis.html#comments
    accessed: "2026-12-06"
    license: Python Software Foundation License Version 2
  - id: pep8
    publisher: Guido van Rossum, Barry Warsaw and Alyssa Coghlan
    title: 'PEP 8: Style Guide for Python Code'
    url: https://peps.python.org/pep-0008/
    accessed: "2026-12-06"
    license: Public domain
  - id: think-python-comments
    publisher: Allen B. Downey
    title: Think Python, 3rd Edition, 2.8 Comments
    url: https://allendowney.github.io/ThinkPython/chap02.html#comments
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
  - id: psf-encoding-declarations
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 2.1.4 Encoding declarations
    url: https://docs.python.org/3.13/reference/lexical_analysis.html#encoding-declarations
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
---

# Write a comment

## In plain words

A note penciled in a recipe's margin is not one of the recipe's steps.

A **comment** starts with a hash character, `#`, and runs to the end of the line; Python ignores it. [src:psf-intro-comments] [src:psf-comments] A comment can sit on a line of its own or after code on the same line. [src:psf-intro-comments] A `#` inside a string literal is part of the string, not the start of a comment. [src:psf-intro-comments] [src:psf-comments]

Remember one sentence: Python skips everything from a `#` to the end of the line, unless the `#` is inside quotes. [src:psf-comments] To look it up, see section 2.1.3 of the Python 3.13 language reference, Comments. [src:psf-comments]

## Picture

```quarry-visual
caption: What Python does with each part of a commented program
alt: 'A table of three parts of a program. The assignment seeds = 12 is run. A comment that starts with a hash and the words packets is skipped. The string Bed #2 in quotation marks is kept as text, hash and all. The second row is marked. [src:psf-comments]'
drawing:
  kind: value_rows
  params:
    headings:
    - Part of a line
    - Python
    rows:
    - - seeds = 12
      - runs it
    - - '# packets'
      - skips it
    - - '"Bed #2"'
      - keeps the text
    focus:
    - 2
  alt: 'A table of three parts of a program. The assignment seeds = 12 is run. A comment that starts with a hash and the words packets is skipped. The string Bed #2 in quotation marks is kept as text, hash and all. The second row is marked. [src:psf-comments]'
```

![A table of three parts of a program. The assignment seeds = 12 is run. A comment that starts with a hash and the words packets is skipped. The string Bed #2 in quotation marks is kept as text, hash and all. The second row is marked.](./assets/diagrams/write-a-comment-picture-1.svg)

## Why it works

The tutorial describes comments as there to clarify code, and Python does not interpret them. [src:psf-intro-comments] So adding, changing or removing a comment does not change what a program prints, except for a comment in the first or second line that names the file's encoding, which Python does read. [src:think-python-comments] [src:psf-encoding-declarations] The style guide asks for a comment that is a complete sentence and that is kept up to date when the code changes, because a comment that contradicts the code is worse than none. [src:pep8]

A comment that only repeats the code, such as `x = x + 1  # Increment x`, distracts the reader; a useful comment says why. [src:pep8] [src:think-python-comments]

## The rule

A comment starts with a `#` that is not part of a string literal and ends at the end of the line; Python ignores it. [src:psf-comments]

## How to do it

1. Write `#` and a space, then the sentence, on a line of its own above the code it explains. [src:pep8]
2. For a short note after code on the same line, leave at least two spaces before the `#`. [src:pep8]
3. Say why the code does something, not what any reader can already see. [src:think-python-comments]

## Worked example

```quarry-example
- id: programming-in-python/readable-code/write-a-comment/share-the-packets
  title: A commented program
  code: |
    # Share the seed packets between the beds.
    seeds = 12  # packets in the box
    beds = 4
    print(seeds // beds)  # each bed's share
  stdin: ""
  output: "3\n"
  text: Predict the line, then run the file. Python skips the three comments, so only the assignments and the print run; 12 // 4 is 3. [src:psf-comments]
- id: programming-in-python/readable-code/write-a-comment/hash-in-text
  title: A hash inside quotes
  code: |
    print("Bed #2")  # the hash inside the quotes is printed
  stdin: ""
  output: |
    Bed #2
  text: Run the file. The first `#` is inside the string, so it is printed; the second starts the comment. [src:psf-comments]
```

## Trace

```quarry-trace
caption: Trace the commented program
columns:
- Line
- Python
- Output
rows:
- cells:
  - '`# Share the seed packets …`'
  - skips the line
  - —
  text: The whole line is a comment.
- cells:
  - '`seeds = 12  # packets in the box`'
  - seeds = 12
  - —
  text: The code runs, and the comment after it is skipped. [src:psf-comments]
- cells:
  - '`beds = 4`'
  - beds = 4
  - —
  text: A line with no comment runs as usual.
- cells:
  - '`print(seeds // beds)  # …`'
  - prints 12 // 4
  - "3"
  text: print writes 3, and the comment adds nothing to the output. [src:think-python-comments]
```

## The trap

A `#` inside quotation marks does not start a comment: `print("Bed #2")` prints the hash. [src:psf-intro-comments] [src:psf-comments]

A comment cannot fix a wrong line: Python runs the program exactly as if the comment were not there. [src:think-python-comments]

## Quick checks

```quarry-quick
- id: programming-in-python/readable-code/write-a-comment/what-prints
  q: |-
    What does this line print?

    ~~~python
    print(2 + 3)  # print(10)
    ~~~
  a: "5."
  why: 'Everything from the # to the end of the line is a comment, so only print(2 + 3) runs.'
  cite: psf-comments
- id: programming-in-python/readable-code/write-a-comment/hash-in-quotes
  q: Does `print("#1 seed")` print anything, and if so what?
  a: 'Yes: #1 seed.'
  why: 'The # is inside the string literal, so it is part of the text, not a comment.'
  cite: psf-comments
```
