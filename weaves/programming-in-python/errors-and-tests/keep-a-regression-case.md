---
id: "3832539c-4d73-5e8c-8342-eddf19f6f650"
slug: keep-a-regression-case
title: Keep a regression case
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/errors-and-tests/keep-a-regression-case
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-quality-control
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 10.11 Quality Control
    url: https://docs.python.org/3.13/tutorial/stdlib.html#quality-control
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-assert-statement
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 7.3 The assert statement
    url: https://docs.python.org/3.13/reference/simple_stmts.html#the-assert-statement
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-zero-division-error
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Exceptions: ZeroDivisionError'
    url: https://docs.python.org/3.13/library/exceptions.html#ZeroDivisionError
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-numbers
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3.1.1 Numbers
    url: https://docs.python.org/3.13/tutorial/introduction.html#numbers
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-handling-exceptions
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 8.3 Handling Exceptions
    url: https://docs.python.org/3.13/tutorial/errors.html#handling-exceptions
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-if-reference
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 8.1 The if statement
    url: https://docs.python.org/3.13/reference/compound_stmts.html#the-if-statement
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-return
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 7.6 The return statement
    url: https://docs.python.org/3.13/reference/simple_stmts.html#the-return-statement
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
---

# Keep a regression case

## In plain words

A bridge inspector who once found a cracked bolt checks that bolt on every later visit, as well as the usual ones.

A **regression case** is a check kept for an input that once failed. After a bug is fixed, the input that showed it stays in the checks beside a usual case and other cases at the edges of the rule. The tutorial advises writing tests for each function and running them often. [src:psf-quality-control] This lesson adds a practice of its own: keep the check for the input that once failed, and run the checks after each change, so that if a later change brings the bug back, that check fails when the run reaches it.

Remember one sentence: once an input has failed, keep it as a check for good. Keeping the input that once failed is this course's own practice; the tutorial's advice on tests is in section 10.11, on quality control. [src:psf-quality-control]

## Picture

```quarry-visual
caption: The three checks kept for share [src:psf-assert-statement]
alt: A table of the three checks kept for share. share(12, 4) is the usual case and should be 3. [src:psf-numbers] share(12, 5) drops a remainder and should be 2. [src:psf-numbers] share(12, 0) is the input that once failed, and its check in this lesson's worked example expects 0, the value the fixed share returns when people is 0, because its if statement runs return 0 for that input. [src:psf-if-reference] [src:psf-return] The row for share(12, 0) is marked.
drawing:
  kind: value_rows
  params:
    headings:
    - Check
    - Case
    - Expected
    rows:
    - - share(12, 4)
      - usual
      - "3"
    - - share(12, 5)
      - remainder
      - "2"
    - - share(12, 0)
      - once failed
      - "0"
    focus:
    - 3
  alt: A table of the three checks kept for share. share(12, 4) is the usual case and should be 3. [src:psf-numbers] share(12, 5) drops a remainder and should be 2. [src:psf-numbers] share(12, 0) is the input that once failed, and its check in this lesson's worked example expects 0, the value the fixed share returns when people is 0, because its if statement runs return 0 for that input. [src:psf-if-reference] [src:psf-return] The row for share(12, 0) is marked.
```

![A table of the three checks kept for share. share(12, 4) is the usual case and should be 3. share(12, 5) drops a remainder and should be 2. share(12, 0) is the input that once failed, and its check in this lesson's worked example expects 0, the value the fixed share returns when people is 0, because its if statement runs return 0 for that input. The row for share(12, 0) is marked.](./assets/diagrams/keep-a-regression-case-picture-1.svg)

## Why it works

In the worked example, the kept check is the call the earlier lesson reduced the failure to, `share(12, 0)`. Before the fix, the example decides what share should return when there are no people: nothing is shared out, so the answer is 0. Its check expects 0, the value that the fixed code below returns through its `if people == 0:` line: the condition is true, so the if statement runs `return 0` and the function gives back 0. [src:psf-if-reference] [src:psf-return]

A fix can be undone by a later change that looks harmless, such as removing lines that seem extra. Without the kept check, nothing may show that the fault is back; with it, running the checks stops at that check whenever the checks before it still pass, as they do in the worked example. [src:psf-handling-exceptions]

If the fault comes back, `share(12, 0)` divides by zero before the comparison is made, so the stop is a ZeroDivisionError rather than an AssertionError. Either way an exception that nothing handles stops the program, so the final `print` line never runs. [src:psf-zero-division-error] [src:psf-handling-exceptions]

## The rule

In this course, when a bug is fixed, a check is added for the input that showed it, with the fixed result as the expected value, beside checks of a usual input and of other edges of the rule. The tutorial advises running tests often. [src:psf-quality-control]

## How to do it

1. Take the failing input that the reduced program kept.
2. Decide the right result for that input and write it down.
3. Fix the code, then add `assert` with that input and that result. [src:psf-assert-statement]
4. Keep a check for a usual input beside it, and one for another edge of the rule, such as a remainder that is dropped.
5. Run all the checks often, as the tutorial advises for tests. [src:psf-quality-control] Run them after each change too, and leave the kept check in place.

## Worked example

```quarry-example
- id: programming-in-python/errors-and-tests/keep-a-regression-case/fixed-and-kept
  title: The fix with its kept check
  code: |
    def share(total, people):
        if people == 0:
            return 0
        return total // people

    assert share(12, 4) == 3
    assert share(12, 5) == 2
    assert share(12, 0) == 0
    print("3 checks passed")
  stdin: ""
  output: "3 checks passed\n"
  text: Predict the output first, then run the file. The fixed function returns 0 when people is 0, so all three checks pass. [src:psf-assert-statement]
- id: programming-in-python/errors-and-tests/keep-a-regression-case/the-bug-comes-back
  title: A later change undoes the fix
  code: |
    def share(total, people):
        return total // people

    assert share(12, 4) == 3
    assert share(12, 5) == 2
    assert share(12, 0) == 0
    print("3 checks passed")
  stdin: ""
  output: ""
  exception: ZeroDivisionError
  text: 'Someone removed the fix''s lines `if people == 0:` and `return 0`. Run the file: the first two checks pass, since their calls return 3 and 2. [src:psf-assert-statement] The kept check divides by zero and stops the program. [src:psf-zero-division-error]'
```

## Trace

```quarry-trace
caption: Trace the checks after the fix is removed [src:psf-zero-division-error]
columns:
- Check
- Value
- Result
rows:
- cells:
  - '`share(12, 4) == 3`'
  - "True"
  - passes
  text: The usual case still passes.
- cells:
  - '`share(12, 5) == 2`'
  - "True"
  - passes
  text: The remainder case still passes.
- cells:
  - '`share(12, 0) == 0`'
  - —
  - ZeroDivisionError
  text: '`12 // 0` raises a ZeroDivisionError before the comparison is made, so the kept check stops the program. [src:psf-zero-division-error]'
```

## The trap

Deleting the check that once failed because the code now passes it throws away the one check that knows about the bug. Keep it.

A check written only for the input that failed misses a fix that breaks the usual case. Keep a usual input beside it.

## Quick checks

```quarry-quick
- id: programming-in-python/errors-and-tests/keep-a-regression-case/which-check-stops
  q: After the fix, someone deletes the two lines `if people == 0:` and `return 0` from `share`. Which of the three checks stops the program, and with which error?
  a: The third, `assert share(12, 0) == 0`, with a ZeroDivisionError.
  why: The first two calls return 3 and 2, the expected values, so those checks pass. share(12, 0) divides by zero before the comparison is made, so the error is ZeroDivisionError.
  cite: psf-zero-division-error
- id: programming-in-python/errors-and-tests/keep-a-regression-case/keep-which
  q: A function `first_word(line)` stopped with an IndexError on an empty line, and you fixed it to return an empty string. Which check do you add as the regression case?
  a: '`assert first_word("") == ""`.'
  why: The empty line is the input that failed, and the empty string is the fixed result for it; `assert` with `==` states that pair.
  cite: psf-assert-statement
```
