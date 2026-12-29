---
id: "94b2f80c-b45f-5c64-bd8e-f135558a3fbf"
slug: trace-a-while-loop
title: Trace a while loop
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/repeated-work/trace-a-while-loop
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-first-steps
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 3.2 First Steps Towards Programming
    url: https://docs.python.org/3.13/tutorial/introduction.html#first-steps-towards-programming
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-while-reference
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 8.2 The while statement
    url: https://docs.python.org/3.13/reference/compound_stmts.html#the-while-statement
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-for-statements
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 4.2 for Statements
    url: https://docs.python.org/3.13/tutorial/controlflow.html#for-statements
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-keyboard-interrupt
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Exceptions: KeyboardInterrupt'
    url: https://docs.python.org/3.13/library/exceptions.html#KeyboardInterrupt
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-input
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Functions: input'
    url: https://docs.python.org/3.13/library/functions.html#input
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
---

# Trace a while loop

## In plain words

Someone filling a bucket from a tap looks at it before each scoop: if it is not full yet, one more scoop goes in, and then they look again. Once it is full, they stop.

A **while loop** repeats in the same way. It tests its **condition**, and when the condition is true it runs the indented body. Then it goes back and tests the condition again. [src:psf-while-reference]

When the test gives false, the loop ends and Python carries on with the first line after the body. That can happen at the first test, and then the body never runs. [src:psf-while-reference] [src:psf-first-steps]

Remember one sentence: a while loop tests before every pass. To look it up, see section 3.2 of the Python 3.13 tutorial, First Steps Towards Programming. [src:psf-first-steps]

## Picture

```quarry-visual
caption: The four tests of the countdown loop [src:psf-while-reference]
alt: A table of the four tests of a countdown loop. When seconds is 3, 2 and 1 the condition seconds > 0 is True, and the body runs. When seconds is 0 the condition is False, and the loop ends. These are the tests of the countdown worked example. The last row is marked. [src:psf-while-reference]
drawing:
  kind: value_rows
  params:
    headings:
    - Test
    - seconds
    - seconds > 0
    rows:
    - - "1"
      - "3"
      - "True"
    - - "2"
      - "2"
      - "True"
    - - "3"
      - "1"
      - "True"
    - - "4"
      - "0"
      - "False"
    focus:
    - 4
  alt: A table of the four tests of a countdown loop. When seconds is 3, 2 and 1 the condition seconds > 0 is True, and the body runs. When seconds is 0 the condition is False, and the loop ends. These are the tests of the countdown worked example. The last row is marked. [src:psf-while-reference]
```

![A table of the four tests of a countdown loop. When seconds is 3, 2 and 1 the condition seconds > 0 is True, and the body runs. When seconds is 0 the condition is False, and the loop ends. These are the tests of the countdown worked example. The last row is marked.](./assets/diagrams/trace-a-while-loop-picture-1.svg)

## Why it works

Each pass has two parts: the test, then the body. Python tests the condition first. If it is true, Python runs the body, and when the body reaches its end it goes back to the test. [src:psf-while-reference]

For the test to end the loop, the condition has to become false at some test; otherwise the loop goes on until something else ends it, such as the `break` of this unit's last lesson. A line in the body can change a name the condition reads: in the guessing example, `guess = input()` gives `guess` a new reply on each pass. In the countdown program the line `seconds = seconds - 1` makes the number smaller on each pass. When it reaches 0, the test `seconds > 0` gives False and the loop ends. [src:psf-first-steps]

A while loop fits when the number of passes is not known in advance: keep asking until a reply is right, or keep adding until a total reaches a goal. A for loop fits when there is a known sequence to work through. [src:psf-first-steps] [src:psf-for-statements]

## The rule

A while loop tests its condition before every pass. While the condition is true, it runs the indented body and, when the body reaches its end, goes back to the test; a `break` ends it sooner. When the condition is false, the program carries on with the first line after the body, and a condition that is false at the first test gives no passes. [src:psf-while-reference] [src:psf-first-steps]

## How to do it

1. Write each name the condition uses, with its value before the loop.
2. Test the condition with those values. If it is false, skip to the first line after the body. [src:psf-while-reference]
3. If it is true, run the body's lines in order and write each name's new value.
4. Find what can make the condition false at a later test: a line in the body that changes a name it reads, or a new value it reads each time, such as a reply from `input()`. If nothing can, and nothing else ends the loop, such as the `break` of this unit's last lesson, the loop will not end on its own. [src:psf-while-reference]
5. Go back to the test with the new values, and repeat until a test is false or something ends the loop sooner. [src:psf-while-reference]

## Worked example

```quarry-example
- id: programming-in-python/repeated-work/trace-a-while-loop/countdown
  title: Count down to Go
  code: |
    seconds = 3
    while seconds > 0:
        print(seconds)
        seconds = seconds - 1
    print("Go")
  stdin: ""
  output: "3\n2\n1\nGo\n"
  text: Predict the four lines first. Then save the code as `countdown.py` and run the file, or follow the trace below. [src:psf-first-steps]
- id: programming-in-python/repeated-work/trace-a-while-loop/save-to-a-goal
  title: Save until the goal is reached
  code: |
    balance = 50
    weeks = 0
    while balance < 100:
        balance = balance + 20
        weeks = weeks + 1
    print(weeks)
    print(balance)
  stdin: ""
  output: "3\n110\n"
  text: The program does not know in advance how many weeks it takes. After 3 weeks the balance is 110. That is not below 100, so the loop ends, one week past 90. [src:psf-while-reference]
- id: programming-in-python/repeated-work/trace-a-while-loop/guess-the-colour
  title: Ask again until the reply is right
  code: |
    guess = input()
    while guess != "blue":
        print("Try again")
        guess = input()
    print("Yes")
  stdin: |
    red
    green
    blue
  output: |
    Try again
    Try again
    Yes
  text: Type red, green and blue, one a line. The first two replies keep the condition true. `blue` makes it false, so the loop ends and Yes is displayed. [src:psf-input] [src:psf-while-reference]
```

## Trace

```quarry-trace
caption: Trace the countdown program [src:psf-while-reference]
columns:
- Line
- seconds
- Output
rows:
- cells:
  - '`seconds = 3`'
  - "3"
  - —
  text: The name the condition uses gets its first value. [src:psf-first-steps]
- cells:
  - Test, then pass 1
  - "3 then 2"
  - "3"
  text: "3 > 0 is True. The body displays 3, then makes seconds 2. [src:psf-while-reference]"
- cells:
  - Test, then pass 2
  - "2 then 1"
  - "2"
  text: "2 > 0 is True. The body displays 2, then makes seconds 1. [src:psf-while-reference]"
- cells:
  - Test, then pass 3
  - "1 then 0"
  - "1"
  text: "1 > 0 is True. The body displays 1, then makes seconds 0. [src:psf-while-reference]"
- cells:
  - Test
  - "0"
  - —
  text: "0 > 0 is False, so the loop ends. [src:psf-while-reference]"
- cells:
  - '`print("Go")`'
  - "0"
  - Go
  text: The first line after the body runs once. [src:psf-while-reference]
```

## The trap

Leave out the line that changes the name, and the condition never becomes false. A countdown without `seconds = seconds - 1` displays 3 again and again and never ends. Press Control-C, the interrupt key, to stop it; Python stops the program with a KeyboardInterrupt. [src:psf-keyboard-interrupt]

The other slip is the edge of the condition. `seconds > 0` stops before 0 is displayed, and `seconds >= 0` displays 0 as well. Trace the last two tests to see which values get a pass. [src:psf-first-steps]

## Quick checks

```quarry-quick
- id: programming-in-python/repeated-work/trace-a-while-loop/down-by-three
  q: |-
    Predict what this program displays. The program reads no input.

    ~~~python
    count = 10
    while count > 4:
        count = count - 3
    print(count)
    ~~~
  a: It displays 4.
  why: "10 > 4 is true, so count becomes 7. 7 > 4 is true, so count becomes 4. 4 > 4 is false, so the loop ends and 4 is displayed."
  cite: psf-while-reference
- id: programming-in-python/repeated-work/trace-a-while-loop/false-at-first
  q: |-
    Predict what this program displays. The program reads no input.

    ~~~python
    x = 5
    while x < 3:
        print("x")
        x = x + 1
    print("done")
    ~~~
  a: It displays only done.
  why: "5 < 3 is false at the first test, so the body never runs. The line after the body runs once."
  cite: psf-while-reference
```
