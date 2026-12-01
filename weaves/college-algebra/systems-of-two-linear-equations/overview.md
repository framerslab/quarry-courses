---
id: ddd5d42b-9da2-5370-9a5c-f90b0d5eaff9
slug: overview
title: Systems of two linear equations
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/systems-of-two-linear-equations
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - what-solves-a-system
  - the-substitution-method
  - the-elimination-method
  - no-solution-or-infinitely-many
  - writing-a-system-from-a-story
---

# Systems of two linear equations

## The story

Two equations in two unknowns can pin down one answer that neither pins down alone. This unit starts with what a solution of a system is and how a graph shows it, then solves systems by substitution and by elimination, tells when a system has no solution or infinitely many, and ends with systems written from stories: tickets, mixtures, break-even points and coins.

## In picture-book words

```quarry-eli5
text: |-
  Two phone plans: one costs $20 a month plus 10 cents a minute, the other $5 a month plus 25 cents a minute. Which is cheaper? For a few minutes the second; for many minutes the first. At some number of minutes they cost the same, and finding it means finding one pair, minutes and cost, that fits both plans at once. That pair is the **solution of a system** of two equations.

  Here the plans cost the same at 100 minutes: $20 + $10 = $30 and $5 + $25 = $30. On a graph the two cost lines cross at (100, 30).
visual:
  kind: graph
  params:
    fn: line
    m: 0.1
    c: 20
    compare:
      fn: line
      m: 0.25
      c: 5
    xr:
    - 0
    - 200
    yr:
    - 0
    - 60
    points:
    - - 100
      - 30
      - (100, 30)
  caption: Plan A, C = 0.10m + 20 (solid), and plan B, C = 0.25m + 5 (dashed), cross at (100, 30).
```

## The plan

```quarry-plan
know:
- A solution of a system of two equations in two unknowns x and y is an ordered pair (x, y) that makes both true; on a graph it is a point the two lines share.
- 'Substitution: solve one equation for one unknown and put the expression into the other.'
- 'Elimination: multiply by nonzero numbers so one unknown''s coefficients are opposite, then add; an equation with one unknown alone, such as 2x = 4, is solved directly first.'
- When combining the two equations with nonzero multipliers cancels both unknowns, a false statement such as 0 = 2 means no solution and 0 = 0 means infinitely many, the points of one line.
rebuild:
- 'Why elimination works. Rebuild it from a balance: equal amounts added to equal amounts stay equal, so the sum of two true equations is true.'
- 'The three cases. Rebuild them from two lines in a plane: they cross once, never meet, or are the same line.'
sheet:
- Check a pair in both equations.
- 'Substitution: isolate, substitute in brackets, solve, back-substitute.'
- 'Elimination: line up, make coefficients opposite, add, solve, back-substitute; solve an equation in one unknown directly.'
- 'Both unknowns cancelled by combining the equations: 0 = a number other than 0 means no solution; 0 = 0 means every point of the shared line, such as (x, x − 2), or (a, y) for a vertical line x = a.'
devices:
- Two clues, one answer.
- Opposites cancel.
- Cross once, never, or everywhere.
```

## Refreshers

```quarry-refresh
title: Solving a linear equation in one unknown
plain: 'A linear equation in one unknown, such as 7x + 2 = 16, is solved by doing the same thing to both sides until the unknown stands alone, like keeping a balance level by taking the same weight off each pan: subtract 2 to get 7x = 14, then divide by 7 to get x = 2.'
why: Adding or subtracting the same number on both sides, or multiplying or dividing both sides by the same number other than 0, keeps a true equation true and can be undone, so the value that makes the last equation true makes the first one true.
steps:
- 'The problem: solve 5y + 2 = 17.'
- "5y = 15, by subtracting 2 from both sides."
- y = 3, by dividing both sides by 5.
- 'Check: 5 · 3 + 2 = 17.'
tryit:
- q: Solve 4x − 9 = 19.
  a: x = 7, because 4x = 28.
  id: college-algebra/systems-of-two-linear-equations/refresh/solving-a-linear-equation-in-one-unknown/try/solve-4x-9-19
- q: Solve 0.2y = 3.
  a: y = 15, because 3 ÷ 0.2 = 15.
  id: college-algebra/systems-of-two-linear-equations/refresh/solving-a-linear-equation-in-one-unknown/try/solve-0-2y-3
counter:
- wrong: From 7x + 2 = 16, subtracting 2 gives 7x = 16.
  why: Both sides lose 2.
  right: "7x = 14."
tips:
- Same step on both sides.
- Check by putting the value back.
visual:
  kind: note
  params:
    lines:
    - "7x + 2 = 16"
    - "7x = 14"
    - x = 2
  caption: Undo in reverse order
id: college-algebra/systems-of-two-linear-equations/refresh/solving-a-linear-equation-in-one-unknown
```

```quarry-refresh
title: Lines from equations
plain: 'A linear equation in x and y draws a line. When y appears in it (its coefficient is not 0), solving it for y gives y = mx + c; an equation with no y, such as x = 2, is a vertical line. In y = mx + c, m is the slope and c the y-intercept, with slope m and y-intercept c, like reading a recipe as ''start with c, add m for each step'': 2x + y = 7 becomes y = −2x + 7, slope −2 and y-intercept 7.'
why: Every pair (x, y) that makes the equation true lies on the line, and solving for y writes the same set of pairs in the form whose slope and intercept you can read.
steps:
- 'The problem: write 3x + 2y = 12 in slope-intercept form.'
- "2y = −3x + 12, by subtracting 3x from both sides."
- y = −1.5x + 6, by dividing every term by 2.
- 'Check: multiplying y = −1.5x + 6 by 2 and adding 3x to both sides gives back 3x + 2y = 12.'
tryit:
- q: Write x − y = 2 as y = mx + c.
  a: y = x − 2.
  id: college-algebra/systems-of-two-linear-equations/refresh/lines-from-equations/try/write-x-y-2
- q: What is the slope of 4x − 2y = 6?
  a: "2, because the equation is y = 2x − 3."
  id: college-algebra/systems-of-two-linear-equations/refresh/lines-from-equations/try/what-is-the-slope-of-4x
counter:
- wrong: From 2y = −3x + 12, y = −3x + 6.
  why: Every term is divided by 2, the −3x too.
  right: y = −1.5x + 6.
tips:
- Solve for y to read slope and intercept.
- Divide every term.
visual:
  kind: graph
  params:
    fn: line
    m: -1.5
    c: 6
    xr:
    - -1
    - 5
    yr:
    - -2
    - 8
  caption: y = −1.5x + 6, the line 3x + 2y = 12.
id: college-algebra/systems-of-two-linear-equations/refresh/lines-from-equations
```

## Vocabulary

```quarry-vocab
- term: system of equations
  plain: Two or more equations in the same unknowns, to be solved together.
  like: Two clues to one puzzle.
  example: x + y = 5 and 2x − y = 1.
  visual:
    kind: note
    params:
      lines:
      - x + y = 5
      - "2x − y = 1"
    caption: A system of two equations
  id: college-algebra/systems-of-two-linear-equations/term/system-of-equations
- term: solution of a system
  plain: An assignment of values to the unknowns that makes every equation of the system true.
  like: The one corner on both friends' lists of meeting places.
  example: (2, 3) solves x + y = 5 and 2x − y = 1.
  visual:
    kind: graph
    params:
      fn: line
      m: -1
      c: 5
      compare:
        fn: line
        m: 2
        c: -1
      xr:
      - -2
      - 6
      yr:
      - -3
      - 7
      points:
      - - 2
        - 3
        - (2, 3)
    caption: The lines meet at (2, 3).
  id: college-algebra/systems-of-two-linear-equations/term/solution-of-a-system
- term: substitution method
  plain: Solving a system by writing one unknown in terms of the other and putting that expression into the other equation.
  like: Paying with change worth the same as the coin.
  example: y = 2x + 1 into 3x + 2y = 16 gives 7x + 2 = 16.
  visual:
    kind: note
    params:
      lines:
      - "3x + 2(2x + 1) = 16"
    caption: Substitute in brackets
  id: college-algebra/systems-of-two-linear-equations/term/substitution-method
- term: elimination method
  plain: Solving a system by adding multiples of the equations so that one unknown cancels.
  like: Adding equal weights to both pans of a balance.
  example: "3x + 2y = 12 plus 5x − 2y = 4 gives 8x = 16."
  visual:
    kind: note
    params:
      lines:
      - "3x + 2y = 12"
      - "5x − 2y = 4"
      - "8x = 16"
    caption: Opposites cancel
  id: college-algebra/systems-of-two-linear-equations/term/elimination-method
- term: inconsistent system
  plain: A system with no solution; for two linear equations, two parallel lines.
  like: Two train tracks side by side.
  example: y = 3x + 1 and y = 3x − 4.
  visual:
    kind: graph
    params:
      fn: line
      m: 3
      c: 1
      compare:
        fn: line
        m: 3
        c: -4
      xr:
      - -2
      - 3
      yr:
      - -8
      - 8
    caption: 'Parallel lines: no point on both.'
  id: college-algebra/systems-of-two-linear-equations/term/inconsistent-system
- term: dependent system
  plain: A system whose equations describe the same line, so every point of that line is a solution.
  like: Two copies of the same map.
  example: x − y = 2 and 3x − 3y = 6.
  visual:
    kind: note
    params:
      lines:
      - x − y = 2
      - "3x − 3y = 6 is 3 times it"
      - 'solutions: (x, x − 2)'
    caption: The same line twice
  id: college-algebra/systems-of-two-linear-equations/term/dependent-system
```
