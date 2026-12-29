---
id: "44712bd3-0e65-5a56-bb49-732b86210546"
slug: stop-a-search-at-a-match
title: Stop a search at a match
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: programming-in-python/repeated-work/stop-a-search-at-a-match
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: psf-break-continue
    publisher: Python Software Foundation
    title: Python 3.13 Tutorial, 4.4 break and continue Statements
    url: https://docs.python.org/3.13/tutorial/controlflow.html#break-and-continue-statements
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-break-reference
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 7.9 The break statement
    url: https://docs.python.org/3.13/reference/simple_stmts.html#the-break-statement
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-while-reference
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 8.2 The while statement
    url: https://docs.python.org/3.13/reference/compound_stmts.html#the-while-statement
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-for-reference
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 8.3 The for statement
    url: https://docs.python.org/3.13/reference/compound_stmts.html#the-for-statement
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-if-reference
    publisher: Python Software Foundation
    title: Python 3.13 Language Reference, 8.1 The if statement
    url: https://docs.python.org/3.13/reference/compound_stmts.html#the-if-statement
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-input
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Functions: input'
    url: https://docs.python.org/3.13/library/functions.html#input
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-int
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Functions: int'
    url: https://docs.python.org/3.13/library/functions.html#int
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
  - id: psf-keyboard-interrupt
    publisher: Python Software Foundation
    title: 'Python 3.13 Library Reference, Built-in Exceptions: KeyboardInterrupt'
    url: https://docs.python.org/3.13/library/exceptions.html#KeyboardInterrupt
    accessed: "2026-12-02"
    license: Python Software Foundation License Version 2
---

# Stop a search at a match

## In plain words

Someone looking for keys opens one drawer after another. When the keys turn up, they stop: the drawers further along are not opened.

A loop stops early with **break**. When Python runs a `break` line, it ends the loop at once, and the program carries on with the first line after the loop. [src:psf-break-continue] [src:psf-break-reference]

In this lesson's searches the `break` sits inside an `if` in the body, so it runs only when the test finds a match. [src:psf-if-reference] With no match, a for loop runs to the end of its sequence. [src:psf-for-reference] `while True:` makes a loop whose test is always true, so the test never ends it. A `break` does, and so does an error that stops the program, such as the EOFError of `input()` when the input runs out. [src:psf-while-reference] [src:psf-input]

Remember one sentence: break leaves the loop now. To look it up, see section 4.4 of the Python 3.13 tutorial, on break and continue. [src:psf-break-continue]

## Picture

```quarry-visual
caption: The passes of the search for a space in plan B [src:psf-break-reference]
alt: A table of the passes of a loop that searches the string plan B for a space. On passes 1 to 4 the characters p, l, a and n do not match and are displayed. On pass 5 the space matches and break ends the loop. The character B is never reached. These are the passes of the first worked example. The row for the match is marked. [src:psf-break-reference]
drawing:
  kind: value_rows
  params:
    headings:
    - Pass
    - ch
    - What happens
    rows:
    - - "1 to 4"
      - p l a n
      - displayed
    - - "5"
      - space
      - break
    - - after
      - space
      - B not reached
    focus:
    - 2
  alt: A table of the passes of a loop that searches the string plan B for a space. On passes 1 to 4 the characters p, l, a and n do not match and are displayed. On pass 5 the space matches and break ends the loop. The character B is never reached. These are the passes of the first worked example. The row for the match is marked. [src:psf-break-reference]
```

![A table of the passes of a loop that searches the string plan B for a space. On passes 1 to 4 the characters p, l, a and n do not match and are displayed. On pass 5 the space matches and break ends the loop. The character B is never reached. These are the passes of the first worked example. The row for the match is marked.](./assets/diagrams/stop-a-search-at-a-match-picture-1.svg)

## Why it works

`break` ends the loop that holds it, not only the `if` around it. Python skips the rest of the body and every pass that was still to come. [src:psf-break-reference]

After a `break` in a for loop, the loop name keeps the value it held when the `break` ran: in this lesson's searches, the item that matched. A program can read it after the loop to see where the search stopped. [src:psf-break-reference]

A loop that stops at a match can also end without one. Set a name such as `found = False` before the loop and make it `True` right before the `break`. After the loop, that name says which way the search ended. [src:psf-if-reference] [src:psf-break-continue]

## The rule

A `break` line ends the nearest loop around it at once, skips the rest of that pass and every later pass, and the program carries on with the first line after the loop. After a `break`, a for loop's name keeps its current item. [src:psf-break-continue] [src:psf-break-reference]

## How to do it

1. Above the loop, set any name that the program reads after the loop and that only a match changes, such as `found = False`.
2. Write the test that marks a match, and put it in an `if` inside the body. [src:psf-if-reference]
3. Inside that `if`, do what the match needs, such as setting `found = True`, and then write `break`.
4. Trace the passes until the test is true. At the `break`, jump to the first line after the loop. [src:psf-break-reference]
5. Check the case with no match. A for loop runs to its end, and a name that only a match changes, such as `found`, still holds the value it was given above the loop. [src:psf-for-reference] A `while True:` loop that reads input and meets no match keeps reading; when the input runs out, `input()` stops the program with an EOFError. [src:psf-input]

## Worked example

```quarry-example
- id: programming-in-python/repeated-work/stop-a-search-at-a-match/find-the-space
  title: Stop at the first space
  code: |
    for ch in "plan B":
        if ch == " ":
            print("space found")
            break
        print(ch)
    print("after")
  stdin: ""
  output: |
    p
    l
    a
    n
    space found
    after
  text: Predict the output first. Then save the code as `space.py` and run the file. The B after the space is never displayed, because the loop ends at the space. [src:psf-break-continue]
- id: programming-in-python/repeated-work/stop-a-search-at-a-match/count-until-done
  title: Read words until done
  code: |
    count = 0
    while True:
        word = input()
        if word == "done":
            break
        count = count + 1
    print(count)
  stdin: |
    fern
    moss
    done
    ivy
  output: "2\n"
  text: 'The input holds four lines: fern, moss, done and ivy. The loop counts two words and ends at done, so ivy is never read. [src:psf-while-reference] [src:psf-input]'
- id: programming-in-python/repeated-work/stop-a-search-at-a-match/first-big-square
  title: Find the first square over 200
  code: |
    found = False
    for n in range(1, 50):
        if n * n > 200:
            found = True
            break
    print(found)
    print(n)
  stdin: ""
  output: |
    True
    15
  text: "14 times 14 is 196 and 15 times 15 is 225, so the search stops at 15. After the `break`, n still holds 15. [src:psf-break-reference]"
```

## Trace

```quarry-trace
caption: Trace the loop that reads words until done [src:psf-break-reference]
columns:
- Pass
- word
- count after the pass
rows:
- cells:
  - "1"
  - fern
  - "1"
  text: fern is not done, so the if block is skipped and the count goes up to 1. [src:psf-if-reference]
- cells:
  - "2"
  - moss
  - "2"
  text: moss is not done, so the if block is skipped and the count goes up to 2. [src:psf-if-reference]
- cells:
  - "3"
  - done
  - "2"
  text: The test matches and break ends the loop before the count line. [src:psf-break-reference]
- cells:
  - '`print(count)`'
  - done
  - "2"
  text: The line after the loop displays 2. The fourth line of input is never read. [src:psf-break-reference]
```

## The trap

A message about a miss written in the body after the match test runs on every pass that misses: in a search for a space, once for each character before the space, or once for every character of a string with no space. Decide after the loop, with a name such as `found`, whether the search found nothing. [src:psf-break-continue]

In a `while True:` loop, the test never ends the loop. If the test before the `break` is never true for the replies typed, as when each reply is compared with `"Done"` and the person types done each time, the loop keeps asking. It stops only with an error: an EOFError when the input runs out [src:psf-input], or a KeyboardInterrupt when you press Control-C, the interrupt key. [src:psf-keyboard-interrupt]

## Quick checks

```quarry-quick
- id: programming-in-python/repeated-work/stop-a-search-at-a-match/stop-at-a
  q: |-
    Predict what this program displays. The program reads no input.

    ~~~python
    for ch in "cab":
        if ch == "a":
            break
        print("no match")
    ~~~
  a: It displays no match once.
  why: On the first pass ch holds c, which is not a, so the line `no match` is displayed. On the second pass ch holds a and break ends the loop, so b is never reached.
  cite: psf-break-reference
- id: programming-in-python/repeated-work/stop-a-search-at-a-match/sum-until-zero
  q: |-
    Predict what this program displays when the input lines are 3, 8, 0 and 5.

    ~~~python
    total = 0
    while True:
        n = int(input())
        if n == 0:
            break
        total = total + n
    print(total)
    ~~~
  a: It displays 11.
  why: "3 and 8 are added to the total. The 0 matches the test, so break ends the loop before 0 would be added, and the 5 is never read."
  cite: psf-break-continue
```
