---
id: "4bc86f97-0b98-52fc-a414-0cea7080d7ad"
slug: the-substitution-method
title: The substitution method
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/systems-of-two-linear-equations/the-substitution-method
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# The substitution method

## In plain words

When one equation already gives one unknown in terms of the other, such as y = 2x + 1, put that expression in place of y in the other equation. That leaves one equation in one unknown, which you know how to solve. Then put the value you found back in to get the other unknown. It is like swapping a coin for its value in change: y and 2x + 1 are worth the same, so either can stand in the equation.

## Picture

```quarry-visual
kind: graph
params:
  fn: line
  m: 2
  c: 1
  compare:
    fn: line
    m: -1.5
    c: 8
  xr:
  - -1
  - 5
  yr:
  - -2
  - 10
  points:
  - - 2
    - 5
    - (2, 5)
caption: y = 2x + 1 and y = −1.5x + 8 meet at (2, 5).
```

![The graph of y = 2x + 1 for x from −1 to 5, solid, beside y = −1.5x + 8, dashed.](./assets/diagrams/the-substitution-method-picture-1.svg)

## Why it works

Every solution of the system makes y equal to 2x + 1, so in a solution the two are the same number and either can be written in the other equation. That gives one equation in x alone, whose solutions are the x values of the system's solutions, and the first equation then gives each y. When that equation has one solution, so does the system; when x cancels, a false statement means no solution and a true one means every x works with y = 2x + 1.

## The rule

To solve by substitution: solve one equation for one unknown, replace that unknown in the other equation, solve for the remaining unknown, then put its value back to find the first. If the remaining unknown cancels too, a false statement means no solution and a true one means infinitely many, as the lesson on those cases shows.

## How to do it

1. Pick an equation and an unknown that are easy to isolate, ideally one with coefficient 1 or −1.
2. Solve that equation for the unknown.
3. Substitute the expression into the other equation, in brackets.
4. Solve the one-unknown equation; if the unknown cancels, read the leftover statement: false means no solution, true means infinitely many.
5. If a value was found, put it back into the isolated expression for the other unknown and check the pair in both original equations; if the unknown cancelled, stop at no solution for a false statement, or describe every solution with the isolated equation for a true one.

## Worked example

```quarry-example
title: Substitution with a ready expression
q: 'Solve the system y = 2x + 1 and 3x + 2y = 16. In plain words: put 2x + 1 in place of y.'
steps:
- do: "3x + 2(2x + 1) = 16."
  because: In a solution y equals 2x + 1, so the expression can replace y.
- do: "3x + 4x + 2 = 16, so 7x = 14 and x = 2."
  because: Distribute, combine like terms, subtract 2 and divide by 7.
- do: y = 2 · 2 + 1 = 5.
  because: Put x = 2 into y = 2x + 1.
a: (2, 5)
check: "5 = 2 · 2 + 1 is true, and 3 · 2 + 2 · 5 = 6 + 10 = 16 is true."
id: college-algebra/systems-of-two-linear-equations/the-substitution-method/example
```

## The trap

Leaving out the brackets. 3x + 2(2x + 1) is 7x + 2; written 3x + 2 · 2x + 1 it becomes 7x + 1, and the answer comes out wrong.

## Other ways to see it

```quarry-ways
- label: With small numbers
  text: 'y = 2x + 1 and 3x + 2y = 16. Replace y: 3x + 2(2x + 1) = 16, so 7x + 2 = 16, 7x = 14 and x = 2. Then y = 2 · 2 + 1 = 5.'
  visual:
    kind: note
    params:
      lines:
      - "3x + 2(2x + 1) = 16"
      - "7x + 2 = 16, so x = 2"
      - y = 2 · 2 + 1 = 5
    caption: Substitute, solve, back-substitute
- label: As a picture
  text: y = 2x + 1 and y = −1.5x + 8 (the second equation solved for y) cross at (2, 5), the pair substitution finds.
  visual:
    kind: graph
    params:
      fn: line
      m: 2
      c: 1
      compare:
        fn: line
        m: -1.5
        c: 8
      xr:
      - -1
      - 5
      yr:
      - -2
      - 10
      points:
      - - 2
        - 5
        - (2, 5)
    caption: y = 2x + 1 (solid) and y = −1.5x + 8 (dashed) cross at (2, 5).
```

## Common mistakes

```quarry-counter
- wrong: x − 4([[1|2]]x + 3) = x − 2x + 3.
  why: 'The −4 multiplies both terms in the brackets: −4 · 3 = −12.'
  right: x − 2x − 12.
- wrong: Stopping at x = 2 and giving 2 as the answer.
  why: A solution of a system is a pair; the y is still owed.
  right: (2, 5).
```

## Tips

- Isolate an unknown with a nonzero coefficient, 1 or −1 when there is one.
- Substitute in brackets.
- A solution is a pair: find both unknowns.

## Reminders

```quarry-remind
- skill: The distributive property
  text: a(b + c) = ab + ac, and −4(x + 3) = −4x − 12.
- skill: Solving a linear equation
  text: "7x + 2 = 16: subtract 2 from both sides to get 7x = 14, then divide by 7 to get x = 2."
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: one unknown in terms of the other'
  q: Solve x = 3y and x + y = 8.
  steps:
  - do: "3y + y = 8, so 4y = 8 and y = 2."
    because: Replace x with 3y.
  - do: x = 3 · 2 = 6.
    because: Back into x = 3y.
  a: (6, 2)
  check: "6 = 3 · 2 and 6 + 2 = 8."
  id: college-algebra/systems-of-two-linear-equations/the-substitution-method/ladder/rung-1-one-unknown-in-terms-of-the-other
- title: 'Rung 2: isolate first'
  q: Solve x − y = 1 and 2x + 3y = 17.
  steps:
  - do: x = y + 1.
    because: Solve the first equation for x.
  - do: "2(y + 1) + 3y = 17, so 5y + 2 = 17 and y = 3."
    because: Substitute and solve.
  - do: x = 3 + 1 = 4.
    because: Back into x = y + 1.
  a: (4, 3)
  check: "4 − 3 = 1 and 2 · 4 + 3 · 3 = 8 + 9 = 17."
  id: college-algebra/systems-of-two-linear-equations/the-substitution-method/ladder/rung-2-isolate-first
- title: 'Rung 3: a fraction in the expression'
  q: Solve y = [[1|2]]x + 3 and x − 4y = −10.
  steps:
  - do: x − 4([[1|2]]x + 3) = −10.
    because: Replace y.
  - do: x − 2x − 12 = −10, so −x = 2 and x = −2.
    because: Distribute the −4, combine like terms and add 12.
  - do: y = [[1|2]] · (−2) + 3 = 2.
    because: Back into the expression for y.
  a: (−2, 2)
  check: "2 = [[1|2]] · (−2) + 3 and −2 − 4 · 2 = −10."
  id: college-algebra/systems-of-two-linear-equations/the-substitution-method/ladder/rung-3-a-fraction-in-the-expression
- title: 'Rung 4: isolate y from a standard form'
  q: Solve 2x + y = 7 and 5x − 3y = 1.
  steps:
  - do: y = 7 − 2x.
    because: Solve the first equation for y.
  - do: "5x − 3(7 − 2x) = 1, so 11x − 21 = 1 and x = 2."
    because: Substitute, distribute and solve.
  - do: y = 7 − 2 · 2 = 3.
    because: Back into y = 7 − 2x.
  a: (2, 3)
  check: "2 · 2 + 3 = 7 and 5 · 2 − 3 · 3 = 10 − 9 = 1."
  id: college-algebra/systems-of-two-linear-equations/the-substitution-method/ladder/rung-4-isolate-y-from-a-standard-form
```

## Flash cards

```quarry-flash
- q: In y = 3x and 2x + y = 10, what does substitution give?
  a: "2x + 3x = 10, so x = 2 and y = 6."
  id: college-algebra/systems-of-two-linear-equations/the-substitution-method/flash/in-y-3x-and-2x
- q: Why write the substituted expression in brackets?
  a: So a number in front multiplies every term of it.
  id: college-algebra/systems-of-two-linear-equations/the-substitution-method/flash/why-write-the-substituted-expression-in
```
