---
id: "3feae717-f7ed-598b-b100-0497d7cfe32b"
slug: format-a-line-of-output
title: Format a line of output
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/quantities-and-text/format-a-line-of-output
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: python-313-fstrings
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, Formatted String Literals
    url: https://docs.python.org/3.13/tutorial/inputoutput.html#formatted-string-literals
    accessed: "2026-11-26"
    license: Python Software Foundation License Version 2
---

# Format a line of output

## In plain words

A volunteer writes shelf lengths on small bin cards. Every card follows the same pattern. Write the shelf name, a colon and a space, the length with two digits after the decimal point, then a space and `m`. On these cards, `m` stands for meters. Read `Oak: 3.50 m` as “Oak, three point five zero meters.”

The text a program displays is one kind of output. To format output is to choose how it looks. In Python 3.13, put `f` or `F` immediately before the opening quote to start an f-string. That first letter is the prefix. This lesson uses `f`. Think of the f-string as a template, a pattern with places to fill in. Remember the prefix and the braces `{}`. For these lengths, look up `.2f` when you need two digits after the decimal point. [src:python-313-fstrings]

## Picture

```quarry-visual
caption: Follow the template fields to the printed shelf card.
alt: 'In the f-string, the name field connects to Oak, the text colon and space stays where it is, and the length field with .2f connects to 3.50. A space and m finish the printed line Oak: 3.50 m.'
drawing:
  kind: format_strip
  params:
    name: Oak
    length: "3.50"
  alt: 'In the f-string, the name field connects to Oak, the text colon and space stays where it is, and the length field with .2f connects to 3.50. A space and m finish the printed line Oak: 3.50 m.'
```

![In the f-string, the name field connects to Oak, the text colon and space stays where it is, and the length field with .2f connects to 3.50. A space and m finish the printed line Oak: 3.50 m.](./assets/diagrams/format-a-line-of-output-picture-1.svg)

## Why it works

`name` and `length` are names for stored values. Python uses the text held by `name` to fill `{name}`. In `{length:.2f}`, Python takes the number held by `length` and uses `.2f` to write it. The colon inside those braces starts the format instruction. The colon after `{name}` is part of the card text, along with the space after it. [src:python-313-fstrings]

## The rule

Put `f` right before the opening quote. Inside the quotes, put the names whose values you want to use inside braces. Type the literal pieces where they should appear. Write `:.2f` after the number’s name inside its braces. For the lengths on these cards, `.2f` writes out two places after the decimal point, adding a zero or rounding the displayed number as needed. [src:python-313-fstrings]

In these examples, `print(...)` displays the finished text and then adds a newline, which ends the line. [src:python-313-fstrings]

## How to do it

1. Give each value a name. Put the shelf name in quotes and write the length as a number. On each line, `=` gives the name on the left the value on the right.
2. Inside `print(...)`, start the template with `f"`. Write `{name}` where the shelf name goes. Type a colon and one space after it.
3. Add `{length:.2f}`, then one space and `m`. Type the closing quote and the closing parenthesis `)`.
4. Predict the printed line. Read the name, the colon and space, the number with two digits after the decimal point, then the space and unit. [src:python-313-fstrings]

## Worked example

```quarry-example
- id: programming-in-python/quantities-and-text/format-a-line-of-output/format-a-line-of-output-oak
  title: Fill the Oak shelf card
  code: |
    name = "Oak"
    length = 3.5

    print(f"{name}: {length:.2f} m")
  stdin: ""
  output: |
    Oak: 3.50 m
  text: Type the program into an editor and run the file. In the output, count two digits after the decimal point. Check the space after the colon and the space before m. The number assigned to length remains 3.5.
```

## Trace

```quarry-trace
caption: Follow the template onto the shelf card
columns:
- Part of template
- Output
rows:
- cells:
  - '`{name}`'
  - Oak
  text: Use the text stored in name.
- cells:
  - Colon and space
  - '`: `'
  text: Copy both literal characters.
- cells:
  - '`{length:.2f}`'
  - "3.50"
  text: Write the number with two decimal places.
- cells:
  - Space and m
  - '` m`'
  text: Copy these two literal characters. Then print ends the line.
```

## The trap

If you see braces in the printed line, check for the `f` before the opening quote. In this example, leaving it out makes Python print the text inside the quotes as written, braces and all. With the prefix in place, the format instruction controls the number’s appearance on the card. `length` still holds `3.5` after the program prints `3.50`. [src:python-313-fstrings]

## Quick checks

```quarry-quick
- id: programming-in-python/quantities-and-text/format-a-line-of-output/format-a-line-of-output-missing-f
  q: 'Keep the Oak values. In the editor, replace the last line with `print("{name}: {length:.2f} m")`. What line appears in the shell when you run the file?'
  a: '{name}: {length:.2f} m'
  why: The opening quote has no f before it, so the text inside the quotes appears as typed. The line ends with a newline.
  cite: python-313-fstrings
- id: programming-in-python/quantities-and-text/format-a-line-of-output/format-a-line-of-output-elm
  q: Use the supplied values `name = "Elm"` and `length = 2.3125` in the editor. Use the original `print` line with its f prefix. What line appears in the shell when you run the file?
  a: 'Elm: 2.31 m'
  why: The third digit after the decimal point is 2, so rounding to two places keeps 1 as the second digit, in the hundredths place. The line ends with a newline.
  cite: python-313-fstrings
```
