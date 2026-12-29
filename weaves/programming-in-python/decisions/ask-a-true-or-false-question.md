---
id: "3859a27c-9a75-5c38-906f-9b0a15bdf489"
slug: ask-a-true-or-false-question
title: Ask a true-or-false question
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/decisions/ask-a-true-or-false-question
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-comparisons
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Types: Comparisons'
    url: https://docs.python.org/3.13/library/stdtypes.html#comparisons
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-ref-comparisons
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 6.10 Comparisons
    url: https://docs.python.org/3.13/reference/expressions.html#comparisons
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-bool
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Types: Boolean Type'
    url: https://docs.python.org/3.13/library/stdtypes.html#boolean-type-bool
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-numbers
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3.1.1 Numbers
    url: https://docs.python.org/3.13/tutorial/introduction.html#numbers
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-syntax-errors
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 8.1 Syntax Errors
    url: https://docs.python.org/3.13/tutorial/errors.html#syntax-errors
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-input
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Functions: input'
    url: https://docs.python.org/3.13/library/functions.html#input
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-int
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Functions: int'
    url: https://docs.python.org/3.13/library/functions.html#int
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
---

# Ask a true-or-false question

## In plain words

A fairground ride has a height bar at its gate. A rider either reaches the bar or does not. The attendant never writes down how tall anyone is. The bar gives one of two answers, yes or no.

Python can ask the same kind of question about two values. Read `7 > 5` aloud as "is 7 greater than 5?" Python works the question out and gives back one of two values, `True` or `False`. These are the **Boolean** values, and their type is called `bool`. Write them with a capital first letter and no quotation marks. [src:psf-bool]

An expression that asks such a question is a **comparison**. The symbol between its two sides is a **comparison operator**. This lesson uses six: `<` for less than, `<=` for less than or equal to, `>` for greater than, `>=` for greater than or equal to, `==` for equal to and `!=` for not equal to. [src:psf-comparisons]

A comparison of two numbers or two strings works out an answer and gives no name a new value. After `riders > seats`, both names hold what they held before. Giving a name a value is the job of an assignment, written with one `=`. [src:psf-numbers]

This lesson leans on two tools from the first unit. `input()` reads a line the user types and hands it back as text. [src:psf-input] `int` makes a whole number from text such as `"6"`. A leading zero does not change the number: from `"04"` it makes 4, as the badge example in the first unit showed. [src:psf-int]

Remember one sentence: one `=` gives a name a value, and `==`, written with two equals signs, asks whether two values are equal. To look the operators up, find the Comparisons section in the Built-in Types chapter of the Python 3.13 library reference. [src:psf-comparisons]

## Picture

```quarry-visual
caption: Each comparison works out to True or False
alt: A table of four comparisons and their answers. 7 > 5 gives True. 7 < 5 gives False. 7 == 7 gives True. 7 != 7 gives False. The two rows that give True are marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Question
    - Answer
    rows:
    - - "7 > 5"
      - "True"
    - - "7 < 5"
      - "False"
    - - "7 == 7"
      - "True"
    - - "7 != 7"
      - "False"
    focus:
    - 1
    - 3
  alt: A table of four comparisons and their answers. 7 > 5 gives True. 7 < 5 gives False. 7 == 7 gives True. 7 != 7 gives False. The two rows that give True are marked.
```

![A table of four comparisons and their answers. 7 > 5 gives True. 7 < 5 gives False. 7 == 7 gives True. 7 != 7 gives False. The two rows that give True are marked.](./assets/diagrams/ask-a-true-or-false-question-picture-1.svg)

## Why it works

Python treats a comparison as a calculation. `7 + 5` works out to the number 12. `7 > 5` works out to the value `True`. [src:psf-ref-comparisons] The answer is a value like any other, so a program can print it or give it a name.

Arithmetic comes first. In `riders == seats + 2`, Python adds before it compares, so the question is asked about two finished values. [src:psf-ref-comparisons]

The single `=` already has a job, which is giving a name a value. [src:psf-numbers] The question of whether two values are equal has its own spelling, `==`, and `!=` asks the opposite question. For the whole numbers and strings in this lesson, `!=` gives `True` exactly when `==` gives `False`. [src:psf-ref-comparisons]

## The rule

A comparison has a value on each side of a comparison operator. When both sides are numbers, or both are strings, Python works out the two sides, asks the question and gives back `True` or `False`. `<`, `<=`, `>` and `>=` ask about order. `==` asks whether the two values are equal, and `!=` asks whether they differ. [src:psf-comparisons] [src:psf-ref-comparisons]

Two whole numbers are equal when they are the same number. Two strings are equal when they hold the same characters in the same order, so `"Gate" == "gate"` is `False`. A string and a whole number are never equal, so `"6" == 6` is `False`. Asking about order between a string and a number, as in `"6" < 7`, stops the program with a TypeError. [src:psf-comparisons] [src:psf-ref-comparisons]

## How to do it

1. Say the question in words. For the boat program below, one question is whether the number of riders is more than the number of seats.
2. Choose the operator that matches the words. "More than" is `>`. "At least" is `>=`. "Fewer than" is `<`. "At most" is `<=`. "Exactly" is `==`. "Anything but" is `!=`. [src:psf-comparisons]
3. Check the types. A string and a whole number are never equal, so compare a number with a number and text with text. [src:psf-comparisons] A value that came from `input()` is text. When that text is a whole number such as `6`, `int` makes a number from it, as the second worked example shows. [src:psf-input] [src:psf-int]
4. Work out each side to one value. Do any arithmetic first. [src:psf-ref-comparisons]
5. Ask the question about those two values and write `True` or `False`.

## Worked example

```quarry-example
- id: programming-in-python/decisions/ask-a-true-or-false-question/riders-and-seats
  title: Ask three questions about a boat
  code: |
    seats = 4
    riders = 6
    print(riders > seats)
    print(riders == seats + 2)
    print(riders != 6)
  stdin: ""
  output: |
    True
    True
    False
  text: Predict each of the three output lines first. Then save the five lines as `boat.py` and run the file, or follow the trace below. Each comparison works out to `True` or `False`, and the addition in the fourth line is done before its comparison. [src:psf-ref-comparisons]
- id: programming-in-python/decisions/ask-a-true-or-false-question/typed-six
  title: Compare a typed reply
  code: |
    reply = input()
    print(reply == 6)
    print(int(reply) == 6)
  stdin: "6\n"
  output: |
    False
    True
  text: Save the three lines as `reply.py`, run the file, type `6` and press Enter. The first comparison sets the text `"6"` against the number 6, and a string never equals a whole number. [src:psf-comparisons] The second makes a number from the reply first, so two numbers are compared. [src:psf-int]
```

## Trace

```quarry-trace
caption: Trace the three questions about the boat
columns:
- Instruction
- Question in words
- Result
rows:
- cells:
  - '`seats = 4`'
  - —
  - —
  text: One `=` asks nothing. The name seats now holds 4.
- cells:
  - '`riders = 6`'
  - —
  - —
  text: The name riders now holds 6.
- cells:
  - '`print(riders > seats)`'
  - Is 6 greater than 4?
  - "True"
  text: Six is greater than four, so Python displays True.
- cells:
  - '`print(riders == seats + 2)`'
  - Is 6 equal to 4 + 2?
  - "True"
  text: 'Add first: 4 + 2 is 6. Then ask whether 6 equals 6.'
- cells:
  - '`print(riders != 6)`'
  - Is 6 different from 6?
  - "False"
  text: Six is not different from six, so Python displays False.
```

## The trap

The usual slip is typing `=` where you mean `==`. In the Shell, `riders = 6` gives the name a value and shows nothing. `riders == 6` asks the question and shows `True` or `False`. When a comparison shows nothing, count the equals signs. [src:psf-numbers] [src:psf-ref-comparisons]

A quieter slip is comparing text with a number. `"6" == 6` is `False`, and Python raises no error to warn you. [src:psf-comparisons] If the value came from `input()` and holds a whole number, make a number from it with `int` before you compare it with a number. [src:psf-input] [src:psf-int]

The two-character operators have one spelling each. Write `>=`, `<=` and `!=` with the `=` second. `=>` and `=<` are not Python operators. A file that holds one stops with a SyntaxError before its first line runs. [src:psf-ref-comparisons] [src:psf-syntax-errors]

## Quick checks

```quarry-quick
- id: programming-in-python/decisions/ask-a-true-or-false-question/tickets-and-groups
  q: |-
    Predict the three lines this program displays. The program reads no input.

    ~~~python
    tickets = 12
    group = 5
    print(tickets >= group * 2)
    print(tickets - 2 == group * 2)
    print(tickets != 12)
    ~~~
  a: It displays True, then True, then False, each on its own line.
  why: Arithmetic comes first. 5 * 2 is 10, and 12 is at least 10. 12 - 2 is 10, which equals 10. The last line asks whether 12 differs from 12, and it does not.
  cite: psf-ref-comparisons
- id: programming-in-python/decisions/ask-a-true-or-false-question/locker-code
  q: |-
    A program runs `code = input()` and the user types `08`. Which of these three comparisons give True?

    ~~~python
    code == 8
    code == "08"
    int(code) == 8
    ~~~
  a: '`code == "08"` and `int(code) == 8` give True. `code == 8` gives False.'
  why: The reply is the text "08". Text equals text with the same characters, and text never equals a number. `int` turns "08" into the number 8, which equals 8.
  cite: psf-comparisons
```
