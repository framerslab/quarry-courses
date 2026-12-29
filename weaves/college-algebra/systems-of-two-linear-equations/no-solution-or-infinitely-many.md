---
id: "4c06a027-b3ed-568c-bfef-85f27484daec"
slug: no-solution-or-infinitely-many
title: No solution, or infinitely many
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/systems-of-two-linear-equations/no-solution-or-infinitely-many
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# No solution, or infinitely many

## In plain words

Two lines in a plane can cross once, never meet, or be the same line. Parallel lines never meet, so their system has **no solution**: it is **inconsistent**. Two equations for the same line share every point, so the system has **infinitely many solutions**: it is **dependent**. Algebra shows which: if both unknowns cancel and a false statement such as 0 = 2 is left, there is no solution; if 0 = 0 is left, there are infinitely many. It is like two train tracks: side by side they never meet, and laid one on the other they meet everywhere.

## Picture

```quarry-visual
kind: graph
params:
  fn: line
  m: -0.5
  c: 2
  compare:
    fn: line
    m: -0.5
    c: 1.5
  xr:
  - -2
  - 6
  yr:
  - -2
  - 4
caption: 'Parallel lines y = −0.5x + 2 and y = −0.5x + 1.5: no solution.'
```

![The graph of y = −0.5x + 2 for x from −2 to 6, solid, beside y = −0.5x + 1.5, dashed.](./assets/diagrams/no-solution-or-infinitely-many-picture-1.svg)

## Why it works

Adding multiples of true equations gives true equations, so if a solution existed, 0 = 2 would be true, which it is not; there is no solution. When the sum is 0 = 0, one equation is a nonzero multiple of the other, so the two describe the same line, and every point of that line, infinitely many pairs, solves the system.

## The rule

A system of two linear equations has exactly one solution (the lines cross), no solution (parallel lines: elimination leaves a false statement such as 0 = 2), or infinitely many solutions (the same line: elimination leaves 0 = 0, and the solutions are the pairs (x, y) on that line).

## How to do it

1. Solve by substitution or elimination as usual.
2. If both unknowns drop out and a false statement is left, write: no solution.
3. If both drop out and a true statement such as 0 = 0 is left, write the solutions as the points of the line: solve one equation for y and write (x, that expression), or for a vertical line x = a, write (a, y) for every real y.
4. To predict without solving, write each equation that has a y term as y = mx + c: different slopes give one solution; equal slopes and different intercepts give none; equal slopes and equal intercepts give infinitely many. Two vertical lines x = a and x = b are the same line when a = b (infinitely many solutions) and parallel when a ≠ b (no solution), and a vertical line meets any line with a slope once.

## Worked example

```quarry-example
title: A dependent system
q: 'Solve x − y = 2 and 3x − 3y = 6. In plain words: decide whether the lines cross, are parallel or are the same.'
steps:
- do: 'Multiply the first equation by −3: −3x + 3y = −6.'
  because: This makes the x coefficients opposite.
- do: 'Add to the second: 0 = 0.'
  because: Both unknowns cancel and a true statement is left.
- do: The equations describe the same line, y = x − 2.
  because: The second equation is 3 times the first, and solving x − y = 2 for y (subtract x, then multiply by −1) gives y = x − 2.
- do: The solutions are all pairs (x, x − 2).
  because: Every point on the line solves both equations.
a: 'Infinitely many solutions: (x, x − 2) for every real x.'
check: For any x, x − (x − 2) = 2 and 3x − 3(x − 2) = 6, so every pair (x, x − 2) solves both equations; (0, −2) and (5, 3) are two of them.
id: college-algebra/systems-of-two-linear-equations/no-solution-or-infinitely-many/example
```

## The trap

Calling 0 = 0 'no solution' because x vanished. A true statement means every point of the line works; only a false statement such as 0 = 2 means no solution.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: "2x + 4y = 8 is y = −0.5x + 2 and x + 2y = 3 is y = −0.5x + 1.5. Same slope, different y-intercepts: parallel lines, no solution."
  visual:
    kind: graph
    params:
      fn: line
      m: -0.5
      c: 2
      compare:
        fn: line
        m: -0.5
        c: 1.5
      xr:
      - -2
      - 6
      yr:
      - -2
      - 4
    caption: 'y = −0.5x + 2 and y = −0.5x + 1.5 are parallel: the system has no solution.'
- label: With elimination
  text: 'Multiply x + 2y = 3 by −2: −2x − 4y = −6. Add it to 2x + 4y = 8: 0 = 2, which is false, so no pair works. For x − y = 2 and 3x − 3y = 6, multiplying the first by −3 and adding gives 0 = 0: every solution of one equation solves the other.'
```

## Common mistakes

```quarry-counter
- wrong: x − y = 2 and 3x − 3y = 6 give 0 = 0, so x = 0.
  why: "0 = 0 says nothing about x; it is true for every pair on the line."
  right: Infinitely many solutions, (x, x − 2).
- wrong: Writing the answer to a dependent system as 'all real numbers'.
  why: 'Only the pairs on the line work: (0, 0) does not solve x − y = 2.'
  right: (x, x − 2) for every real x.
```

## Tips

- False statement: no solution.
- 0 = 0: infinitely many, the points of the line.
- Equal slopes: no crossing point, unless the lines are the same.

## Reminders

```quarry-remind
- skill: Slope-intercept form
  text: 'Solve for y: 4x − 2y = 6 gives −2y = −4x + 6, then y = 2x − 3.'
- skill: Parallel lines
  text: Two different lines with the same slope never meet.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: parallel by slopes'
  q: How many solutions has y = 3x + 1 and y = 3x − 4?
  steps:
  - do: Both slopes are 3.
    because: Read m from y = mx + c.
  - do: 'The intercepts differ: 1 and −4.'
    because: 'Equal slopes, different intercepts: parallel lines.'
  a: No solution
  check: Setting 3x + 1 = 3x − 4 gives 1 = −4, which is false.
  id: college-algebra/systems-of-two-linear-equations/no-solution-or-infinitely-many/ladder/rung-1-parallel-by-slopes
- title: 'Rung 2: substitution leaves a true statement'
  q: Solve 6x − 2y = 4 and y = 3x − 2.
  steps:
  - do: "6x − 2(3x − 2) = 4, so 6x − 6x + 4 = 4."
    because: Substitute and distribute.
  - do: "4 = 4, a true statement with no x."
    because: Both unknowns are gone and the statement is true.
  a: 'Infinitely many: (x, 3x − 2)'
  check: For any x, putting y = 3x − 2 into the first equation gives 6x − 2(3x − 2) = 4, so every point of the second line satisfies the first; (1, 1) is one.
  id: college-algebra/systems-of-two-linear-equations/no-solution-or-infinitely-many/ladder/rung-2-substitution-leaves-a-true-statement
- title: 'Rung 3: elimination gives a false statement'
  q: Solve x + y = 5 and 2x + 2y = 12.
  steps:
  - do: 'Multiply the first by −2: −2x − 2y = −10.'
    because: Make the coefficients opposite.
  - do: 'Add: 0 = 2.'
    because: The x and y terms cancel and the right sides add to −10 + 12 = 2, so 0 = 2, which is false.
  a: No solution
  check: x + y would have to be 5 and also 12 ÷ 2 = 6 at once, which cannot happen.
  id: college-algebra/systems-of-two-linear-equations/no-solution-or-infinitely-many/ladder/rung-3-elimination-gives-a-false-statement
- title: 'Rung 4: the same line in two forms'
  q: How many solutions has 4x − 2y = 6 and y = 2x − 3?
  steps:
  - do: 'Solve the first for y: −2y = −4x + 6, so y = 2x − 3.'
    because: Subtract 4x, then divide every term by −2.
  - do: Both equations are y = 2x − 3.
    because: Same slope and same intercept.
  a: 'Infinitely many: (x, 2x − 3)'
  check: For any x, putting y = 2x − 3 into 4x − 2y = 6 gives 4x − 2(2x − 3) = 6, so every point of the line satisfies both equations.
  id: college-algebra/systems-of-two-linear-equations/no-solution-or-infinitely-many/ladder/rung-4-the-same-line-in-two-forms
```

## Flash cards

```quarry-flash
- q: Elimination leaves 0 = 5. How many solutions has the system?
  a: 'None: the lines are parallel.'
  id: college-algebra/systems-of-two-linear-equations/no-solution-or-infinitely-many/flash/elimination-leaves-0-5-how
- q: Elimination leaves 0 = 0. How many solutions has the system?
  a: 'Infinitely many: the two equations describe the same line.'
  id: college-algebra/systems-of-two-linear-equations/no-solution-or-infinitely-many/flash/elimination-leaves-0-0-how
```
