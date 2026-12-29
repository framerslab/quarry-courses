---
id: "9385f691-11e8-5c17-971a-6766551e973d"
slug: write-an-expected-result-check
title: Write an expected-result check
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/errors-and-tests/write-an-expected-result-check
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-assert-statement
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 7.3 The assert statement
    url: https://docs.python.org/3.13/reference/simple_stmts.html#the-assert-statement
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-assertion-error
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Exceptions: AssertionError'
    url: https://docs.python.org/3.13/library/exceptions.html#AssertionError
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-quality-control
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 10.11 Quality Control
    url: https://docs.python.org/3.13/tutorial/stdlib.html#quality-control
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-numbers
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3.1.1 Numbers
    url: https://docs.python.org/3.13/tutorial/introduction.html#numbers
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-exceptions-tutorial
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 8.2 Exceptions
    url: https://docs.python.org/3.13/tutorial/errors.html#exceptions
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-comparisons
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 6.10 Comparisons
    url: https://docs.python.org/3.13/reference/expressions.html#comparisons
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-handling-exceptions
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 8.3 Handling Exceptions
    url: https://docs.python.org/3.13/tutorial/errors.html#handling-exceptions
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
---

# Write an expected-result check

## In plain words

A cook who has a recipe's finished weight written down can weigh the dish and see at once whether the two match.

An **expected-result check** writes down the right answer before the code runs. In Python, `assert` followed by an expression evaluates it, goes on to the next line when it is true and raises an **AssertionError** when it is false, as long as assertions are on, as they are when Python runs normally. [src:psf-assert-statement] [src:psf-assertion-error] `assert tip(200) == 30` checks that a tip of 15 percent on 200 comes to 30, and stays silent when it does. [src:psf-assert-statement]

Remember one sentence: work out the answer by hand, then let `==` compare and `assert` check the result. To look it up, see section 7.3 of the Python 3.13 language reference, on the assert statement. [src:psf-assert-statement]

## Picture

```quarry-visual
caption: Each checked call with the answer worked out by hand [src:psf-assert-statement]
alt: A table of three checks of tip. tip(200) is expected to be 30, since 200 times 15 is 3000 and 3000 floor divided by 100 is 30. tip(99) is expected to be 14, since 99 times 15 is 1485 and 1485 floor divided by 100 is 14. tip(0) is expected to be 0. All three pass. The row for tip(99) is marked. [src:psf-assert-statement]
drawing:
  kind: value_rows
  params:
    headings:
    - Call
    - Expected
    - Result
    rows:
    - - tip(200)
      - "30"
      - passes
    - - tip(99)
      - "14"
      - passes
    - - tip(0)
      - "0"
      - passes
    focus:
    - 2
  alt: A table of three checks of tip. tip(200) is expected to be 30, since 200 times 15 is 3000 and 3000 floor divided by 100 is 30. tip(99) is expected to be 14, since 99 times 15 is 1485 and 1485 floor divided by 100 is 14. tip(0) is expected to be 0. All three pass. The row for tip(99) is marked. [src:psf-assert-statement]
```

![A table of three checks of tip. tip(200) is expected to be 30, since 200 times 15 is 3000 and 3000 floor divided by 100 is 30. tip(99) is expected to be 14, since 99 times 15 is 1485 and 1485 floor divided by 100 is 14. tip(0) is expected to be 0. All three pass. The row for tip(99) is marked.](./assets/diagrams/write-an-expected-result-check-picture-1.svg)

## Why it works

The expected value comes from working by hand, not from running the code, so the check can disagree with the code. A value copied from the code's own output for that input repeats whatever fault the code has there.

A check on a usual input, one on a boundary such as 0, and one where rounding matters each test a different part of the rule. 1485 // 100 is 14, not 15, because for numbers that are not negative, floor division discards the fractional part. [src:psf-numbers]

The tutorial advises writing tests for each function as it is developed and running them often during development. [src:psf-quality-control] When the check is false and the assert has a second expression after a comma, Python evaluates it and passes its value to the AssertionError, which shows that value, a string here, as the error's detail; if evaluating it raises an exception, that exception is raised instead. [src:psf-assert-statement] [src:psf-exceptions-tutorial]

## The rule

When Python runs normally, `assert expression` raises an AssertionError when the expression is false and goes on to the next line when it is true (run with the -O option, Python leaves assert statements out); `assert expression, message`, with a string as the message, gives a failed check's error that message. An expected-result check compares the code's value with an answer worked out by hand. [src:psf-assert-statement] [src:psf-assertion-error]

## How to do it

1. Choose the inputs to check: a usual one, then others the rule must also get right.
2. Work out the right answer by hand, step by step.
3. Write `assert function(input) == answer`, with a message after a comma if it helps. [src:psf-assert-statement]
4. Run the file the normal way, without the -O option, so the asserts run. In a file like this one, where the checks run one after another with no `if` or try statement around them, reaching the line after the checks means every check passed; an AssertionError whose traceback ends at one of the checks means that check's expression was false. [src:psf-assert-statement] [src:psf-exceptions-tutorial]
5. When a check fails, decide whether the code or the hand answer is wrong before changing either.

## Worked example

```quarry-example
- id: programming-in-python/errors-and-tests/write-an-expected-result-check/checks-pass
  title: Three checks that pass
  code: |
    def tip(bill):
        return bill * 15 // 100

    assert tip(200) == 30
    assert tip(99) == 14
    assert tip(0) == 0
    print("checks passed")
  stdin: ""
  output: |
    checks passed
  text: Work out tip(200), tip(99) and tip(0) by hand first, then run the file. All three expressions are true, so the asserts are silent and the last line prints. [src:psf-assert-statement]
- id: programming-in-python/errors-and-tests/write-an-expected-result-check/a-check-fails
  title: A check that finds a fault
  code: |
    def tip(bill):
        return bill * 15 // 10

    assert tip(200) == 30, "tip(200) should be 30"
    print("checks passed")
  stdin: ""
  output: ""
  exception: AssertionError
  text: 'This version divides by 10 instead of 100. Run the file: tip(200) is 300, the expression is false, and the program stops with an AssertionError carrying the message. [src:psf-assert-statement] [src:psf-assertion-error]'
```

## Trace

```quarry-trace
caption: Trace the checks of the faulty tip [src:psf-assert-statement]
columns:
- Step
- Value
- Result
rows:
- cells:
  - '`tip(200)`'
  - "200 * 15 // 10 = 300"
  - —
  text: This version's code has `// 10` where the first has `// 100`, and 3000 // 10 is 300. [src:psf-numbers]
- cells:
  - '`tip(200) == 30`'
  - "False"
  - —
  text: "300 is not equal to 30, so `==` gives False. [src:psf-comparisons]"
- cells:
  - '`assert …`'
  - the expression is false
  - 'AssertionError: tip(200) should be 30'
  text: assert raises AssertionError with the message. [src:psf-assert-statement]
- cells:
  - '`print("checks passed")`'
  - never runs
  - —
  text: 'The program stopped at the check: nothing handles the AssertionError. [src:psf-assertion-error] [src:psf-handling-exceptions]'
```

## The trap

Copying the expected value from the code's output for an input makes the check repeat the code's answer, right or wrong. Work the answer out by hand.

Python leaves out assert statements when it runs with optimization (the -O option). [src:psf-assert-statement] So do not use `assert` to check what a person types; in this course, input is checked with `if` or a try statement.

## Quick checks

```quarry-quick
- id: programming-in-python/errors-and-tests/write-an-expected-result-check/hand-answer
  q: '`tip(bill)` returns `bill * 15 // 100`. What value belongs in the check `assert tip(40) == ...`?'
  a: "6."
  why: "40 × 15 is 600, and 600 // 100 is 6."
  cite: psf-numbers
- id: programming-in-python/errors-and-tests/write-an-expected-result-check/false-assert
  q: What happens when the line `assert 2 + 2 == 5` runs, with nothing in the program to handle an exception?
  a: The program stops with an AssertionError.
  why: "2 + 2 == 5 is false, and assert raises AssertionError when its expression is false."
  cite: psf-assertion-error
```
