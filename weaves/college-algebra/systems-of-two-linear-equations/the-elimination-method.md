---
id: f2ad5426-3cc0-5861-948b-ec28ead9de53
slug: the-elimination-method
title: The elimination method
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/systems-of-two-linear-equations/the-elimination-method
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# The elimination method

## In plain words

When both equations are in the form ax + by = c, add or subtract them so that one unknown drops out. In 3x + 2y = 12 and 5x − 2y = 4, the 2y and the −2y cancel when you add: 8x = 16. If no unknown has opposite coefficients yet, multiply one or both equations by numbers that make them opposite first. It is like a balance scale with two loads: adding equal amounts to equal amounts keeps the balance, so the sum of two true equations is true.

## Picture

```quarry-visual
kind: graph
params:
  fn: line
  m: -1.5
  c: 6
  compare:
    fn: line
    m: 2.5
    c: -2
  xr:
  - -1
  - 5
  yr:
  - -3
  - 8
  points:
  - - 2
    - 3
    - (2, 3)
caption: y = −1.5x + 6 and y = 2.5x − 2 meet at (2, 3).
```

![The graph of y = −1.5x + 6 for x from −1 to 5, solid, beside y = 2.5x − 2, dashed.](./assets/diagrams/the-elimination-method-picture-1.svg)

## Why it works

If two equations are true for the same pair, then adding their left sides and their right sides gives another true equation for that pair, and so does multiplying an equation by a number other than 0. Choosing the multipliers so one unknown's coefficients are opposite makes that unknown cancel, which leaves one equation in the other unknown, or, when that one cancels too, a statement with no unknown such as 0 = 0 or 0 = 2. Multiplying by 0 is not allowed, because it would turn the equation into 0 = 0 and lose it. No solution is gained either: keeping one original equation beside the sum, subtracting the right multiple of it gives back the other equation's multiple, and dividing by that nonzero multiplier gives back the other equation, so the new pair of equations has the same solutions as the old.

## The rule

To solve by elimination: multiply one or both equations by nonzero numbers so one unknown's coefficients are opposites, add the equations to eliminate it, solve for the other unknown, then put that value back into an original equation in which the unknown still to be found has a coefficient other than 0. If one equation already gives an unknown's value, such as x = 2, put that value into the other equation instead. If both unknowns cancel, the leftover statement is read as in the lesson on those cases.

## How to do it

1. Write both equations as ax + by = c, with like terms lined up; if one has only one unknown, such as 2x = 4, solve it first and put that value into the other equation; if the other equation then has no unknown left, a true statement means the other coordinate can be any number (infinitely many solutions) and a false one means no solution.
2. Choose an unknown to eliminate, with coefficients a and b, both not 0. Multiplying the first equation by b and the second by −a always works, making the coefficients ab and −ab; with whole-number coefficients their least common multiple keeps the numbers small, such as 12 for 4 and 6, below their product 24.
3. Add the equations; that unknown cancels. If the other unknown cancels too, read the leftover statement: false means no solution, true means infinitely many.
4. If one unknown is left, solve for it, put it back into an original equation and check the pair in both original equations; if both cancelled, stop at no solution for a false statement, or describe every solution with either original equation for a true one.

## Worked example

```quarry-example
title: Opposite coefficients ready
q: 'Solve 3x + 2y = 12 and 5x − 2y = 4 by elimination. In plain words: add the equations so the y terms cancel.'
steps:
- do: (3x + 2y) + (5x − 2y) = 12 + 4, so 8x = 16.
  because: "2y and −2y are opposites, so adding removes y."
- do: x = 2.
  because: Divide both sides by 8.
- do: "3 · 2 + 2y = 12, so 2y = 6 and y = 3."
  because: 'Put x = 2 into the first equation: 6 + 2y = 12; subtracting 6 gives 2y = 6, and dividing by 2 gives y = 3.'
a: (2, 3)
check: "3 · 2 + 2 · 3 = 12 and 5 · 2 − 2 · 3 = 10 − 6 = 4."
id: college-algebra/systems-of-two-linear-equations/the-elimination-method/example
```

## The trap

Multiplying only one side of an equation. To use 2(3x − y) = 2 · 7 you must double every term on both sides: 6x − 2y = 14, not 6x − 2y = 7.

## Other ways to see it

```quarry-ways
- label: With small numbers
  text: 'x + y = 10 and x − y = 4. Add them: 2x = 14, so x = 7. Then 7 + y = 10, so y = 3.'
  visual:
    kind: note
    params:
      lines:
      - (x + y) + (x − y) = 10 + 4
      - "2x = 14, so x = 7"
      - "7 + y = 10, so y = 3"
    caption: Add the equations
- label: Multiplying first
  text: 'x + 2y = 7 and 3x − y = 7. Multiply the second by 2: 6x − 2y = 14. Now add: 7x = 21, so x = 3, and 3 + 2y = 7 gives y = 2.'
- label: As a picture
  text: "3x + 2y = 12 is the line y = −1.5x + 6 and 5x − 2y = 4 is y = 2.5x − 2. They cross at (2, 3), the pair elimination finds."
  visual:
    kind: graph
    params:
      fn: line
      m: -1.5
      c: 6
      compare:
        fn: line
        m: 2.5
        c: -2
      xr:
      - -1
      - 5
      yr:
      - -3
      - 8
      points:
      - - 2
        - 3
        - (2, 3)
    caption: y = −1.5x + 6 (solid) and y = 2.5x − 2 (dashed) cross at (2, 3).
```

## Common mistakes

```quarry-counter
- wrong: Subtracting 2x − y = 1 from 2x + 3y = 13 gives 2y = 12.
  why: "3y − (−y) is 3y + y = 4y."
  right: "4y = 12, so y = 3."
- wrong: From 3x − y = 7, doubling gives 6x − 2y = 7.
  why: The right side must be doubled too.
  right: "6x − 2y = 14."
```

## Tips

- Line up x, y and the numbers.
- Make one unknown's coefficients opposite, then add.
- Multiply every term, both sides.

## Reminders

```quarry-remind
- skill: Least common multiple
  text: The least common multiple of 4 and 3 is 12, the smallest positive number that both 4 and 3 divide.
- skill: Subtracting a negative
  text: "3y − (−y) = 3y + y = 4y."
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: add'
  q: Solve x + y = 10 and x − y = 4.
  steps:
  - do: Adding gives 2x = 14, so x = 7.
    because: y and −y cancel.
  - do: "7 + y = 10, so y = 3."
    because: Back into the first equation.
  a: (7, 3)
  check: "7 + 3 = 10 and 7 − 3 = 4."
  id: college-algebra/systems-of-two-linear-equations/the-elimination-method/ladder/rung-1-add
- title: 'Rung 2: subtract'
  q: Solve 2x + 3y = 13 and 2x − y = 1.
  steps:
  - do: 'Subtract the second from the first: 4y = 12, so y = 3.'
    because: The 2x terms are equal, so subtracting removes x; 3y − (−y) = 4y.
  - do: "2x − 3 = 1, so x = 2."
    because: Back into the second equation.
  a: (2, 3)
  check: "2 · 2 + 3 · 3 = 13 and 2 · 2 − 3 = 1."
  id: college-algebra/systems-of-two-linear-equations/the-elimination-method/ladder/rung-2-subtract
- title: 'Rung 3: multiply one equation'
  q: Solve x + 2y = 7 and 3x − y = 7.
  steps:
  - do: 'Multiply the second equation by 2: 6x − 2y = 14.'
    because: Now the y coefficients are 2 and −2.
  - do: 'Add: 7x = 21, so x = 3.'
    because: The y terms cancel.
  - do: "3 + 2y = 7, so y = 2."
    because: Back into the first equation.
  a: (3, 2)
  check: "3 + 2 · 2 = 7 and 3 · 3 − 2 = 7."
  id: college-algebra/systems-of-two-linear-equations/the-elimination-method/ladder/rung-3-multiply-one-equation
- title: 'Rung 4: multiply both equations'
  q: Solve 3x + 4y = 10 and 2x − 3y = 1.
  steps:
  - do: 'Multiply the first by 3 and the second by 4: 9x + 12y = 30 and 8x − 12y = 4.'
    because: "12 is a common multiple of 4 and 3, so the y coefficients become 12 and −12."
  - do: 'Add: 17x = 34, so x = 2.'
    because: The y terms cancel.
  - do: "3 · 2 + 4y = 10, so 4y = 4 and y = 1."
    because: Back into the first original equation.
  a: (2, 1)
  check: "3 · 2 + 4 · 1 = 10 and 2 · 2 − 3 · 1 = 1."
  id: college-algebra/systems-of-two-linear-equations/the-elimination-method/ladder/rung-4-multiply-both-equations
```

## Flash cards

```quarry-flash
- q: In x + y = 13 and x − y = 5, what does adding the equations give?
  a: "2x = 18, so x = 9 and y = 4."
  id: college-algebra/systems-of-two-linear-equations/the-elimination-method/flash/in-x-y-13
- q: What must you never multiply an equation by in elimination?
  a: "0, because it turns the equation into 0 = 0 and loses it."
  id: college-algebra/systems-of-two-linear-equations/the-elimination-method/flash/what-must-you-never-multiply-an
```
