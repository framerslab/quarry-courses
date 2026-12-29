---
id: cc41ef66-0b94-5fa5-9de8-2a981ea54fde
slug: combine-two-conditions
title: Combine two conditions
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/decisions/combine-two-conditions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-boolean-operations
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Types: Boolean Operations'
    url: https://docs.python.org/3.13/library/stdtypes.html#boolean-operations-and-or-not
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-ref-boolean-operations
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 6.11 Boolean operations
    url: https://docs.python.org/3.13/reference/expressions.html#boolean-operations
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-precedence
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 6.17 Operator precedence
    url: https://docs.python.org/3.13/reference/expressions.html#operator-precedence
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-truth
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Types: Truth Value Testing'
    url: https://docs.python.org/3.13/library/stdtypes.html#truth-value-testing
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
  - id: psf-if-reference
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 8 Compound statements and 8.1 The if statement
    url: https://docs.python.org/3.13/reference/compound_stmts.html#the-if-statement
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-ref-comparisons
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 6.10 Comparisons
    url: https://docs.python.org/3.13/reference/expressions.html#comparisons
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
---

# Combine two conditions

## In plain words

Here are two signs invented for this lesson. A sign at a ride says that you may board if you are tall enough and you hold a ticket. Height alone is not enough, and a ticket alone is not enough. A café sign offers a free refill if you are a member or you arrive early. There, one of the two is enough.

Python has three words for joining and flipping conditions. They are the **Boolean operators** `and`, `or` and `not`. [src:psf-boolean-operations] In this unit each side of `and` or `or` is a whole condition of its own, such as `height >= 120`. A value that an operator works on is called an **operand**.

When each operand is `True` or `False`, the operators behave like the two signs. `A and B` is `True` only when both are `True`. `A or B` is `True` when at least one is `True`, and that includes the case where both are. `not A` flips one value, so `True` becomes `False` and `False` becomes `True`. [src:psf-ref-boolean-operations]

A condition can be given a name. `has_ticket = ticket == "yes"` looks odd at first. Read it with the rule for `=`: work out the right side, which is a comparison that gives `True` or `False`, then tie the name to that value.

Remember one sentence: `and` needs both, `or` needs one, `not` flips. To look them up, find the Boolean Operations section in the Built-in Types chapter of the Python 3.13 library reference. [src:psf-boolean-operations]

## Picture

```quarry-visual
caption: The four cases of A and B, and of A or B
alt: 'A truth table with one row for each pair of values of A and B. When A and B are both True, A and B is True and A or B is True. When A is True and B is False, A and B is False and A or B is True. When A is False and B is True, A and B is False and A or B is True. When both are False, A and B is False and A or B is False. The first and last rows are marked: A and B is True only in the first, and A or B is False only in the last.'
drawing:
  kind: value_rows
  params:
    headings:
    - A, B
    - A and B
    - A or B
    rows:
    - - True, True
      - "True"
      - "True"
    - - True, False
      - "False"
      - "True"
    - - False, True
      - "False"
      - "True"
    - - False, False
      - "False"
      - "False"
    focus:
    - 1
    - 4
  alt: 'A truth table with one row for each pair of values of A and B. When A and B are both True, A and B is True and A or B is True. When A is True and B is False, A and B is False and A or B is True. When A is False and B is True, A and B is False and A or B is True. When both are False, A and B is False and A or B is False. The first and last rows are marked: A and B is True only in the first, and A or B is False only in the last.'
```

![A truth table with one row for each pair of values of A and B. When A and B are both True, A and B is True and A or B is True. When A is True and B is False, A and B is False and A or B is True. When A is False and B is True, A and B is False and A or B is True. When both are False, A and B is False and A or B is False. The first and last rows are marked: A and B is True only in the first, and A or B is False only in the last.](./assets/diagrams/combine-two-conditions-picture-1.svg)

## Why it works

Python groups the parts of a condition in a fixed order. Arithmetic binds most tightly, then comparisons, then `not`, then `and`, and `or` last. So `height >= 120 and has_ticket` is read as `(height >= 120) and has_ticket`. Parentheses change the grouping, as they do in arithmetic. [src:psf-precedence]

Python works out the left side of `and` or `or` first, and it stops as soon as the answer is settled. With `and`, a false left side settles the answer, and Python does not work out the right side. With `or`, a true left side settles it. [src:psf-boolean-operations]

In `count != 0 and total / count > 5`, Python works out the division only when `count` is not zero. When `count` is zero, the left side is `False`, and Python skips the right side. [src:psf-boolean-operations]

## The rule

When A and B are each `True` or `False`: `A and B` is `True` only if both are `True`. `A or B` is `True` if at least one is `True`. `not A` is `True` if A is `False`, and `False` if A is `True`. [src:psf-ref-boolean-operations]

Without parentheses, comparisons group first, then `not`, then `and`, then `or`. [src:psf-precedence] Python works out the left side of `and` or `or` first, and works out the right side only when the left side has not settled the answer. [src:psf-boolean-operations]

## How to do it

1. Write the rule in words and underline each joining word: and, or, not.
2. Write each part as a complete condition. A part is a comparison with its own left side, operator and right side, such as `height >= 120`, or a name that already holds `True` or `False`, such as `has_ticket`.
3. Where the rule negates a part, write `not` in front of that part, such as `not has_coat`. [src:psf-ref-boolean-operations]
4. Join the parts with `and` where both must hold and with `or` where one is enough. [src:psf-ref-boolean-operations]
5. If the rule mixes `and` with `or`, put parentheses around the part the rule treats as one group, as in `(member or total > 50) and coupon`. [src:psf-precedence]
6. Fill in a small table with one row for each case of the parts, True or False, and work out the whole condition for every row.

## Worked example

```quarry-example
- id: programming-in-python/decisions/combine-two-conditions/tall-with-ticket
  title: Tall enough, with a ticket
  code: |
    height = int(input())
    ticket = input()
    has_ticket = ticket == "yes"
    if height >= 120 and has_ticket:
        print("Board the ride")
    else:
        print("Wait here")
  stdin: "131\nyes\n"
  output: |
    Board the ride
  text: 'Save the code as `ride.py`, run it, type `131`, press Enter, type `yes` and press Enter. The first line does two steps at once: `input()` hands back the typed text, and `int` makes a number from it. [src:psf-input] [src:psf-int] Both parts of the condition are True, so the whole condition is True. [src:psf-ref-boolean-operations]'
- id: programming-in-python/decisions/combine-two-conditions/tall-without-ticket
  title: Tall enough, without a ticket
  code: |
    height = int(input())
    ticket = input()
    has_ticket = ticket == "yes"
    if height >= 120 and has_ticket:
        print("Board the ride")
    else:
        print("Wait here")
  stdin: "131\nno\n"
  output: |
    Wait here
  text: Run the file again and type `131`, then `no`. The height part is True and the ticket part is False. `and` needs both, so the condition is False. [src:psf-ref-boolean-operations] A False condition sends Python to the else block. [src:psf-if-reference]
- id: programming-in-python/decisions/combine-two-conditions/rain-and-coat
  title: Flip and join two named values
  code: |
    raining = True
    has_coat = False
    print(not raining)
    print(raining and not has_coat)
    print(raining or has_coat)
  stdin: ""
  output: |
    False
    True
    True
  text: Save the five lines as `rain.py`. Predict the three output lines before you run the file. The middle line groups as `raining and (not has_coat)`. [src:psf-precedence]
```

## Trace

```quarry-trace
caption: Trace the ride program for a height of 131 and the reply no
columns:
- Instruction
- Value
- Output
rows:
- cells:
  - '`height = int(input())`'
  - "131"
  - —
  text: The user types 131, and int turns the text into a number.
- cells:
  - '`ticket = input()`'
  - '"no"'
  - —
  text: The user types no. The reply is text.
- cells:
  - '`has_ticket = ticket == "yes"`'
  - "False"
  - —
  text: The right side asks whether "no" equals "yes". It does not, so has_ticket names False.
- cells:
  - '`height >= 120`'
  - "True"
  - —
  text: "131 is at least 120."
- cells:
  - '`height >= 120 and has_ticket`'
  - "False"
  - —
  text: True and False gives False, because and needs both.
- cells:
  - '`print("Wait here")`'
  - —
  - Wait here
  text: The condition is False, so the else block runs.
```

## The trap

Each side of `and` or `or` must be an expression that stands on its own. English lets you say "older than 12 and younger than 18". In Python, `< 18` is not an expression, so `age > 12 and < 18` stops with a SyntaxError. Write `age > 12 and age < 18`. [src:psf-ref-boolean-operations] [src:psf-ref-comparisons]

The slip that raises no error is `reply == "y" or "yes"`. Python reads it as `(reply == "y") or "yes"`. The right side is the text "yes" on its own, and Python counts any text that is not empty as true. The condition therefore passes for every reply. Write `reply == "y" or reply == "yes"`. [src:psf-truth] [src:psf-precedence]

When `and` and `or` share a line, `and` groups more tightly. `member or total > 50 and coupon` means `member or (total > 50 and coupon)`. If you mean the other grouping, write the parentheses. [src:psf-precedence]

## Quick checks

```quarry-quick
- id: programming-in-python/decisions/combine-two-conditions/hot-and-still
  q: |-
    Predict the two lines this program displays. The program reads no input.

    ~~~python
    temp = 31
    windy = False
    print(temp > 30 and not windy)
    print(temp < 0 or windy)
    ~~~
  a: It displays True, then False.
  why: "31 > 30 is True and not False is True, so and gives True. 31 < 0 is False and windy is False, and or needs at least one True."
  cite: psf-ref-boolean-operations
- id: programming-in-python/decisions/combine-two-conditions/member-or-coupon
  q: |-
    What does each print line display?

    ~~~python
    member = True
    total = 10
    coupon = False
    print(member or total > 50 and coupon)
    print((member or total > 50) and coupon)
    ~~~
  a: The first line displays True and the second displays False.
  why: Without parentheses, and groups before or, so the first line means member or (total > 50 and coupon). member is True, so or gives True. In the second line the parentheses group member or total > 50, which is True, and True and False is False.
  cite: psf-precedence
```
