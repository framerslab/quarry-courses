---
id: "770a6edb-bfdf-5922-bc43-db2077ddbb05"
slug: return-a-result
title: Return a result
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/functions/return-a-result
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-return
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 7.6 The return statement
    url: https://docs.python.org/3.13/reference/simple_stmts.html#the-return-statement
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-calls
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 6.3.4 Calls
    url: https://docs.python.org/3.13/reference/expressions.html#calls
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-defining-functions
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 4.8 Defining Functions
    url: https://docs.python.org/3.13/tutorial/controlflow.html#defining-functions
    accessed: "2026-12-01"
    license: Python Software Foundation License Version 2
  - id: psf-expression-statements
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 7.1 Expression statements
    url: https://docs.python.org/3.13/reference/simple_stmts.html#expression-statements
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
---

# Return a result

## In plain words

A shop has a price board on the wall and a clerk with a calculator. The board shows a number to anyone who looks. The clerk works out a number and hands it to you on a slip, and you can add it to your own sums.

`print` is the board: it displays a value for a person to read. A `return` line is the clerk. It ends the call and hands a value back to the line that made the call. That value is the function's **return value**. [src:psf-return]

A call that returns a value can stand wherever a value can. The program can give it a name, print it or use it in a calculation. [src:psf-calls]

A function that reaches the end of its body without a `return` line still gives something back: the value `None`, which stands for nothing. [src:psf-defining-functions]

Remember one sentence: `print` shows a value, and `return` hands it back. To look it up, see section 7.6 of the Python 3.13 language reference, on the return statement. [src:psf-return]

## Picture

```quarry-visual
caption: A function that prints and a function that returns
alt: A table of two calls. The call show_double(5) displays 10 and gives back None. The call give_double(5) displays nothing and gives back 10. The row for give_double is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Call
    - Displays
    - Gives back
    rows:
    - - show_double(5)
      - "10"
      - None
    - - give_double(5)
      - nothing
      - "10"
    focus:
    - 2
  alt: A table of two calls. The call show_double(5) displays 10 and gives back None. The call give_double(5) displays nothing and gives back 10. The row for give_double is marked.
```

![A table of two calls. The call show_double(5) displays 10 and gives back None. The call give_double(5) displays nothing and gives back 10. The row for give_double is marked.](./assets/diagrams/return-a-result-picture-1.svg)

## Why it works

When Python reaches a `return` line it works out the expression after the word `return`, leaves the function at once and puts that value where the call was. A `return` with nothing after it gives back `None`. In `bill = total_price(4, 3)` the call becomes `12`, and the name `bill` is tied to `12`. [src:psf-return]

Because `return` leaves the function, no later line of the body runs in that call. A function can hold more than one `return` line, and the first one Python reaches ends the call. [src:psf-return]

A call that finishes normally gives some value back. When the body has no `return` line, that value is `None`. [src:psf-calls] [src:psf-defining-functions]

## The rule

A `return` line works out its expression, ends the call and gives that value back to the calling line; a `return` with no expression gives back `None`. A call whose body runs to its end without reaching a `return` line gives back `None`, and that includes a body that prints its result. [src:psf-return] [src:psf-defining-functions]

## How to do it

1. Decide what value the rest of the program needs from the function.
2. Write `return` followed by that value, or by the expression that works it out, at each point where the function's work is done. In the first worked example that is the last line of the body. [src:psf-return]
3. At the call, do something with the value: give it a name, print it or use it in an expression.
4. Trace a call by replacing it with the value it returns, then finishing the line the call was in.
5. If a function should only display something, leave `return` out and call it on a line of its own.

## Worked example

```quarry-example
- id: programming-in-python/functions/return-a-result/price-of-three
  title: Use a returned price twice
  code: |
    def total_price(price, count):
        return price * count

    bill = total_price(4, 3)
    print(bill)
    print(total_price(2, 5) + 1)
  stdin: ""
  output: "12\n11\n"
  text: Predict the two output lines first. Then save the code as `price.py` and run the file, or follow the trace below. Each call is replaced by the value it returns. [src:psf-return]
- id: programming-in-python/functions/return-a-result/print-is-not-return
  title: Print in one function and return from another
  code: |
    def show_double(n):
        print(n * 2)

    def give_double(n):
        return n * 2

    result = show_double(5)
    print(result)
    print(give_double(5))
  stdin: ""
  output: "10\nNone\n10\n"
  text: Predict the three output lines first. Then save the code as `double.py` and run the file. The body of `show_double` displays 10. It has no return line, so the call gives back None, and that is what the second output line shows. [src:psf-defining-functions] `give_double` displays nothing itself. It returns 10, and the last line prints that value. [src:psf-return]
- id: programming-in-python/functions/return-a-result/return-ends-the-call
  title: Leave a function at the first return
  code: |
    def late_fee(days):
        if days == 0:
            return 0
        return 2

    print(late_fee(0))
    print(late_fee(4))
  stdin: ""
  output: "0\n2\n"
  text: Predict the two output lines first. Then save the code as `fee.py` and run the file. For 0 days the condition is True and the first return line ends the call, so the second is never reached. For 4 days the condition is False, the indented block is skipped and the call ends at the second return line. [src:psf-return] [src:psf-if-reference]
```

## Trace

```quarry-trace
caption: Trace the price program
columns:
- Instruction
- Call becomes
- Output
rows:
- cells:
  - '`def total_price(price, count):`'
  - —
  - —
  text: The def line stores the body.
- cells:
  - '`bill = total_price(4, 3)`'
  - "12"
  - —
  text: The call ties price to 4 and count to 3. The return line gives back 4 * 3. bill now names 12. [src:psf-calls] [src:psf-return]
- cells:
  - '`print(bill)`'
  - —
  - "12"
  text: The value the function returned is displayed.
- cells:
  - '`print(total_price(2, 5) + 1)`'
  - "10"
  - "11"
  text: The call is worked out first and gives back 10. Then 10 + 1 is worked out and displayed. [src:psf-calls] [src:psf-return]
```

## The trap

Printing inside a function is not returning. A function whose body prints its result and has no `return` line gives back `None`. [src:psf-defining-functions] A line such as `total = show_double(5) + 1` then displays 10 and stops with a TypeError when Python tries to add `None` and 1. A TypeError is the error for an operation applied to a value of the wrong type. [src:psf-type-error] Use `return` when the calling line needs the value.

The opposite slip is to return a value and drop it. A line that holds only `total_price(4, 3)` runs the function, and in a file that is run it displays nothing. Python writes out the value of such a line only when the line is typed in the Shell and the value is not `None`. [src:psf-expression-statements]

## Quick checks

```quarry-quick
- id: programming-in-python/functions/return-a-result/area-plus-border
  q: |-
    Predict the two lines this program displays. The program reads no input.

    ~~~python
    def area(width, height):
        return width * height

    print(area(3, 4))
    print(area(2, 2) + area(1, 5))
    ~~~
  a: It displays 12 and then 9.
  why: The first call returns 3 * 4. In the second line the calls return 4 and 5, and 4 + 5 is 9.
  cite: psf-return
- id: programming-in-python/functions/return-a-result/what-comes-back
  q: |-
    What does this program display, and why is the second line not a number?

    ~~~python
    def show_sum(a, b):
        print(a + b)

    answer = show_sum(2, 3)
    print(answer)
    ~~~
  a: It displays 5 and then None.
  why: The body prints 5. It has no return line, so the call gives back None, and answer names None.
  cite: psf-defining-functions
```
