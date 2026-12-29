---
id: "9766a70e-8cc1-5257-acce-72c6f65817d1"
slug: compose-two-small-functions
title: Compose two small functions
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/functions/compose-two-small-functions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-calls
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 6.3.4 Calls
    url: https://docs.python.org/3.13/reference/expressions.html#calls
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-return
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 7.6 The return statement
    url: https://docs.python.org/3.13/reference/simple_stmts.html#the-return-statement
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-defining-functions
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 4.8 Defining Functions
    url: https://docs.python.org/3.13/tutorial/controlflow.html#defining-functions
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-if-reference
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 8.1 The if statement
    url: https://docs.python.org/3.13/reference/compound_stmts.html#the-if-statement
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-type-error
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Exceptions: TypeError'
    url: https://docs.python.org/3.13/library/exceptions.html#TypeError
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-value-comparisons
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 6.10.1 Value comparisons
    url: https://docs.python.org/3.13/reference/expressions.html#value-comparisons
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
---

# Compose two small functions

## In plain words

A stall at a market works out a bill in three small jobs. One person multiplies the price by the number of items. A second adds a bag fee to a small order. A third writes the line on the receipt. Each person can be checked alone, and the bill passes from one to the next.

A program can be split the same way. Breaking a task into small functions, each with one job, is called **decomposition**. Using one function's return value as another function's argument is called **composition**. Those two words are this lesson's own shorthand, and the rule that makes composition work is Python's: every argument is worked out before the call it belongs to begins. [src:psf-calls]

The stall's rule is invented for this lesson, and the receipt program below follows it. The bill is the price times the count. A bill under `20` coins gets a bag fee of `3` coins, and a bill of `20` or more gets none. The function `with_fee` returns from inside an `if` block for the small bill and from the line after it for the rest. [src:psf-return] [src:psf-if-reference]

Remember one sentence: a call used as an argument finishes first, and its value becomes the argument. To look it up, see section 6.3.4 of the Python 3.13 language reference, on calls. [src:psf-calls]

## Picture

```quarry-visual
caption: The three calls behind receipt(4, 3), in the order they give back their values
alt: 'A table of three calls and what each gives back. subtotal(4, 3) gives back 12. with_fee(12) gives back 15. receipt(4, 3) gives back the text Total: 15 coins. The row for receipt is marked.'
drawing:
  kind: value_rows
  params:
    headings:
    - Call
    - Gives back
    rows:
    - - subtotal(4, 3)
      - "12"
    - - with_fee(12)
      - "15"
    - - receipt(4, 3)
      - 'Total: 15 coins'
    focus:
    - 3
  alt: 'A table of three calls and what each gives back. subtotal(4, 3) gives back 12. with_fee(12) gives back 15. receipt(4, 3) gives back the text Total: 15 coins. The row for receipt is marked.'
```

![A table of three calls and what each gives back. subtotal(4, 3) gives back 12. with_fee(12) gives back 15. receipt(4, 3) gives back the text Total: 15 coins. The row for receipt is marked.](./assets/diagrams/compose-two-small-functions-picture-1.svg)

## Why it works

In `with_fee(subtotal(price, count))`, the argument of `with_fee` is itself a call. Python works out an argument before it makes the call that uses it, so `subtotal` runs first and its return value is passed to `with_fee`. [src:psf-calls]

Composition needs return values. A function that prints its result and has no `return` line gives back `None`, and the next function would receive `None` in place of a number. [src:psf-defining-functions]

Small functions can be tested one at a time. By the stall's rule above, `with_fee` has a boundary at `20`: its `if` takes one branch for `19` and the other for `20`. [src:psf-if-reference] Those two values test it without any price or count. Test each part alone first. If the receipt is still wrong, look next at the way the parts are joined, and at inputs that no test tried.

## The rule

Python works out every argument of a call before the call begins. When an argument is itself a call, that call finishes first and its return value becomes the argument of the call that receives it. For the receiving call to get a value other than `None`, the inner function has to return one. [src:psf-calls] [src:psf-return] [src:psf-defining-functions]

## How to do it

1. Write the task as a list of small jobs, each one taking some values and giving one value back.
2. Write one function for each job, with a parameter for each value it takes. Return its result. [src:psf-return]
3. Test each function that calls no other function alone, with a few arguments, including any boundary value. Compare with results worked out by hand.
4. Join the functions by passing one call as the argument of another, or by giving a result a name and passing the name. [src:psf-calls] Then test the joined function in the same way.
5. Trace a joined line by working out each argument before the call that receives it, and replace each finished call with the value it returns.

## Worked example

```quarry-example
- id: programming-in-python/functions/compose-two-small-functions/two-receipts
  title: Join three functions into a receipt
  code: |
    def subtotal(price, count):
        return price * count

    def with_fee(amount):
        if amount < 20:
            return amount + 3
        return amount

    def receipt(price, count):
        total = with_fee(subtotal(price, count))
        return f"Total: {total} coins"

    print(receipt(4, 3))
    print(receipt(6, 5))
  stdin: ""
  output: |
    Total: 15 coins
    Total: 30 coins
  text: Predict the two output lines first. Then save the code as `receipt.py` and run the file, or follow the trace below. In each call of `receipt`, `subtotal` runs before `with_fee`. [src:psf-calls]
- id: programming-in-python/functions/compose-two-small-functions/fee-at-the-boundary
  title: Test one function alone at its boundary
  code: |
    def with_fee(amount):
        if amount < 20:
            return amount + 3
        return amount

    print(with_fee(19))
    print(with_fee(20))
  stdin: ""
  output: "22\n20\n"
  text: Predict the two output lines first. Then save the code as `fee_test.py` and run the file. 19 is under 20, so the fee is added. 20 is not under 20, so the indented return line is skipped and the amount comes back unchanged. [src:psf-return] [src:psf-if-reference]
```

## Trace

```quarry-trace
caption: Trace the line print(receipt(4, 3)) of the receipt program
columns:
- Call
- Arguments
- Gives back
rows:
- cells:
  - '`receipt(4, 3)` starts'
  - price 4, count 3
  - —
  text: The body of receipt begins. Its first line holds two more calls.
- cells:
  - '`subtotal(price, count)`'
  - "4 and 3"
  - "12"
  text: 'This call is an argument of with_fee, so it finishes first: 4 * 3 is 12. [src:psf-calls]'
- cells:
  - '`with_fee(12)`'
  - "12"
  - "15"
  text: By the stall's rule, 12 is under 20, so the fee of 3 is added and 15 comes back. total now names 15. [src:psf-if-reference]
- cells:
  - '`receipt(4, 3)` ends'
  - —
  - 'Total: 15 coins'
  text: The return line builds the text and gives it back to the print call, which displays it.
```

## The trap

A function that prints where it should return breaks the chain. If `subtotal` displayed the product and had no `return` line, `with_fee` would receive `None`. [src:psf-defining-functions] The comparison `None < 20` would then stop the program with a TypeError, because Python provides no order comparison between `None` and a number. [src:psf-value-comparisons] [src:psf-type-error] Return from every function whose value another function needs.

The other slip is one long function that does every job. Split it where one value is finished and the next job begins, so that each job can be called and tested by its own name.

## Quick checks

```quarry-quick
- id: programming-in-python/functions/compose-two-small-functions/receipt-at-twenty
  q: Using the receipt program from the worked example, what does `print(receipt(5, 4))` display? Name the value each of the two inner calls gives back.
  a: 'It displays Total: 20 coins. subtotal(5, 4) gives back 20, and with_fee(20) gives back 20.'
  why: "5 * 4 is 20. 20 is not under 20, so no fee is added, and the receipt line is built from 20."
  cite: psf-calls
- id: programming-in-python/functions/compose-two-small-functions/triple-then-add
  q: |-
    Predict the two lines this program displays. The program reads no input.

    ~~~python
    def triple(n):
        return n * 3

    def add_ten(n):
        return n + 10

    print(add_ten(triple(4)))
    print(triple(add_ten(4)))
    ~~~
  a: It displays 22 and then 42.
  why: In the first line the call triple(4) is an argument, so it finishes first and gives back 12, and add_ten(12) gives back 22. In the second line add_ten(4) gives back 14, and triple(14) gives back 42.
  cite: psf-calls
```
