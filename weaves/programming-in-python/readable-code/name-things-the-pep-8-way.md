---
id: "037cd415-040f-589f-b1b0-84becccd08ab"
slug: name-things-the-pep-8-way
title: Name things the PEP 8 way
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/readable-code/name-things-the-pep-8-way
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pep8
    publisher: Guido van Rossum, Barry Warsaw and Alyssa Coghlan
    title: 'PEP 8: Style Guide for Python Code'
    url: https://peps.python.org/pep-0008/
    accessed: "2026-12-06"
    license: Public domain
  - id: psf-coding-style
    publisher: Python Software Foundation
    title: 'Python 3.13 Tutorial, 4.10 Intermezzo: Coding Style'
    url: https://docs.python.org/3.13/tutorial/controlflow.html#intermezzo-coding-style
    accessed: "2026-12-06"
    license: Python Software Foundation License Version 2
  - id: psf-identifiers
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 2.3 Identifiers and keywords
    url: https://docs.python.org/3.13/reference/lexical_analysis.html#identifiers
    accessed: "2026-12-06"
    license: Python Software Foundation License Version 2
  - id: psf-defining-functions
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 4.8 Defining Functions
    url: https://docs.python.org/3.13/tutorial/controlflow.html#defining-functions
    accessed: "2026-12-06"
    license: Python Software Foundation License Version 2
  - id: psf-print
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3.2 First Steps Towards Programming
    url: https://docs.python.org/3.13/tutorial/introduction.html#first-steps-towards-programming
    accessed: "2026-12-25"
    license: Python Software Foundation License Version 2
  - id: uvm-constants
    publisher: Clayton Cafiero, University of Vermont
    title: 'CS 1210 Textbook: Constants'
    url: https://www.uvm.edu/~cbcafier/cs1210/book/06_style/constants.html
    accessed: "2026-12-25"
    license: CC BY-NC-SA 4.0
  - id: automate-python-basics
    publisher: Al Sweigart
    title: 'Automate the Boring Stuff with Python, 3rd Edition, Chapter 1: Python Basics'
    url: https://automatetheboringstuff.com/3e/chapter1.html
    accessed: "2026-12-25"
    license: CC BY-NC-SA 3.0
    section: Code Style Opinions and PEP 8
---

# Name things the PEP 8 way

## In plain words

A seed store may write every drawer's label in one pattern: the crop, then the variety.

**PEP 8** is the style guide for Python code that most projects follow. [src:psf-coding-style] It writes function names in lowercase, with words separated by underscores, and variable names the same way, as in `packets_left`. [src:pep8] Class names use **CapWords**, each word starting with a capital, as in `SeedPacket`. [src:pep8] A **constant**, a name the program means to keep at one value, is written in capitals with underscores, as in `MAX_PACKETS`, and PEP 8 says constants are usually defined at module level, outside any function. [src:pep8] [src:uvm-constants]

Remember one sentence: lowercase_with_underscores for functions and variables, CapWords for classes, CAPITALS for constants. [src:pep8] To look it up, see the section Naming Conventions of PEP 8. [src:pep8]

## Picture

```quarry-visual
caption: How PEP 8 writes four kinds of names
alt: A table of four kinds of names and the style PEP 8 gives each. A function is written packets_left. A variable is written seeds_used. A class is written SeedPacket. A constant is written MAX_PACKETS. The fourth row is marked. [src:pep8]
drawing:
  kind: value_rows
  params:
    headings:
    - Kind of name
    - PEP 8 style
    rows:
    - - function
      - packets_left
    - - variable
      - seeds_used
    - - class
      - SeedPacket
    - - constant
      - MAX_PACKETS
    focus:
    - 4
  alt: A table of four kinds of names and the style PEP 8 gives each. A function is written packets_left. A variable is written seeds_used. A class is written SeedPacket. A constant is written MAX_PACKETS. The fourth row is marked. [src:pep8]
```

![A table of four kinds of names and the style PEP 8 gives each. A function is written packets_left. A variable is written seeds_used. A class is written SeedPacket. A constant is written MAX_PACKETS. The fourth row is marked.](./assets/diagrams/name-things-the-pep-8-way-picture-1.svg)

## Why it works

Python accepts `PacketsLeft` as a function name; the conventions do not change what a program does. [src:psf-identifiers] [src:automate-python-basics] PEP 8 gives classes and constants styles of their own, while functions and variables share one. [src:pep8] "Making it easy for others to read your code is always a good idea", says the Python Software Foundation's Python 3.13 tutorial, [src:psf-coding-style] and it names PEP 8 as the style guide most projects adhere to. [src:psf-coding-style]

PEP 8 also says never to use the letters `l`, `O` or `I` as single-character variable names, because in some fonts they look like the digits one and zero. [src:pep8]

## The rule

PEP 8 writes function and variable names in lowercase with underscores, class names in CapWords and constants in capitals with underscores. [src:pep8]

## How to do it

1. Name a function or a variable with lowercase words joined by `_`, such as `packets_left`. [src:pep8]
2. Expect a CapWords name, such as `SeedPacket`, to be a class name in code that follows PEP 8; [src:pep8] Python itself does not check the style. [src:automate-python-basics]
3. Write the name of a value the program keeps fixed in capitals, such as `MAX_PACKETS = 20`, usually at module level, outside any function. [src:pep8]

## Worked example

```quarry-example
- id: programming-in-python/readable-code/name-things-the-pep-8-way/names-in-style
  title: A constant and a function named in PEP 8 style
  code: |
    MAX_PACKETS = 20


    def packets_left(used):
        return MAX_PACKETS - used


    print(packets_left(8))
  stdin: ""
  output: "12\n"
  text: Predict the line, then run the file. As in the Functions unit, the call `packets_left(8)` gives the parameter `used` the value 8, the function reads `MAX_PACKETS` from the top level of the file, and it returns `MAX_PACKETS - used`, 20 - 8 [src:psf-defining-functions], which print writes as 12. [src:psf-print] `MAX_PACKETS` is named in the style of a constant and `packets_left` in the style of a function. [src:pep8]
```

## Trace

```quarry-trace
caption: Trace the names in PEP 8 style program
columns:
- Line
- Names
- Output
rows:
- cells:
  - '`MAX_PACKETS = 20`'
  - MAX_PACKETS = 20
  - —
  text: The capitals mark a constant to the reader; Python treats it as any name. [src:uvm-constants]
- cells:
  - '`def packets_left(used):`'
  - packets_left = the function
  - —
  text: The def binds the function to packets_left, a lowercase name with an underscore. [src:psf-defining-functions]
- cells:
  - '`    return MAX_PACKETS - used`'
  - waits for a call
  - —
  text: The body of the function runs only when the function is called. [src:psf-defining-functions]
- cells:
  - '`print(packets_left(8))`'
  - used = 8 in the call
  - "12"
  text: The call returns 20 - 8, and print writes 12. [src:psf-print]
```

## The trap

Capitals do not make a value constant: Python lets a later line assign `MAX_PACKETS = 30`. [src:uvm-constants] The capitals are a promise to the reader, not a rule Python checks. [src:uvm-constants]

CapWords is for classes; [src:pep8] a function written `PacketsLeft` still runs, because it is a valid name [src:psf-identifiers] [src:automate-python-basics], but it looks like a class name in the style PEP 8 sets. [src:pep8]

## Quick checks

```quarry-quick
- id: programming-in-python/readable-code/name-things-the-pep-8-way/style-a-function
  q: 'In PEP 8 style, which of these names suits a function: `CountSeeds`, `count_seeds`, `COUNT_SEEDS`?'
  a: count_seeds.
  why: PEP 8 writes function names in lowercase with underscores; CapWords is for classes and capitals for constants.
  cite: pep8
- id: programming-in-python/readable-code/name-things-the-pep-8-way/does-style-change-output
  q: A program defines a function `PacketsLeft`, calls it once and prints the number it returns. No other name in it is `packets_left`. The function is renamed `packets_left` in its def line and in the call. Does the output change?
  a: No.
  why: Both are valid names, and the conventions change how the code reads, not what it does.
  cite: automate-python-basics
```
