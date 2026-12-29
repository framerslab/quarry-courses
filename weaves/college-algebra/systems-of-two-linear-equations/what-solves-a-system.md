---
id: "23f779a4-363b-556d-8243-65daf611a339"
slug: what-solves-a-system
title: What solves a system
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/systems-of-two-linear-equations/what-solves-a-system
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# What solves a system

## In plain words

A **system** of two linear equations is a pair of equations in the same two unknowns, such as x + y = 5 and 2x − y = 1. A **solution of the system** is a pair (x, y) that makes both equations true at once. Each equation's solutions form a line, so a solution of the system is a point on both lines, such as the point where they cross. It is like two friends each naming the streets they could meet on: the corner on both lists is where they meet.

## Picture

```quarry-visual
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
caption: y = −x + 5 and y = 2x − 1 meet at (2, 3).
```

![The graph of y = −x + 5 for x from −2 to 6, solid, beside y = 2x − 1, dashed.](./assets/diagrams/what-solves-a-system-picture-1.svg)

## Why it works

The graph of a linear equation in x and y is the set of all pairs that make it true. A pair that makes two equations true lies on both graphs, and a point on both graphs makes both equations true. Two different lines cross at one point at most, so a system of two linear equations whose lines cross has exactly one solution.

## The rule

A solution of a system of two equations in x and y is an ordered pair (x, y) that makes both equations true; on a graph it is a point common to both graphs, which for two linear equations is a point the two lines share.

## How to do it

1. Put the pair's x and y into the first equation and simplify both sides.
2. Do the same in the second equation.
3. The pair solves the system only when both equations come out true.
4. To estimate a solution from a graph, read where the lines cross, then check that pair in both equations.

## Worked example

```quarry-example
title: Does the pair solve the system?
q: 'Is (4, −1) a solution of the system 2x + 3y = 5 and x − y = 5? In plain words: does the pair make both equations true?'
steps:
- do: "2 · 4 + 3 · (−1) = 8 − 3 = 5."
  because: 'Put x = 4 and y = −1 into the first equation: 5 = 5 is true.'
- do: "4 − (−1) = 4 + 1 = 5."
  because: 'Put the same pair into the second equation: 5 = 5 is true.'
- do: Both equations hold.
  because: A solution must make every equation of the system true.
a: Yes, (4, −1) solves the system.
check: Both left sides came out 5, the right side of each equation.
id: college-algebra/systems-of-two-linear-equations/what-solves-a-system/example
```

## The trap

Checking only one equation. (1, 4) makes x + y = 5 true but not 2x − y = 1, so it is not a solution of the system.

## Other ways to see it

```quarry-ways
- label: With small numbers
  text: 'Try (2, 3) in x + y = 5 and 2x − y = 1: 2 + 3 = 5 is true, and 2 · 2 − 3 = 1 is true. Both hold, so (2, 3) solves the system. Try (1, 4): 1 + 4 = 5 is true, but 2 · 1 − 4 = −2, not 1, so (1, 4) does not.'
  visual:
    kind: note
    params:
      lines:
      - '(2, 3): 2 + 3 = 5 and 4 − 3 = 1, both true'
      - '(1, 4): 1 + 4 = 5 true, 2 − 4 = −2 not 1'
    caption: Check a pair in both equations
- label: As a picture
  text: 'Solve each equation for y: y = 5 − x and y = 2x − 1. Draw both lines. They cross at (2, 3), the one point that lies on both.'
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
    caption: y = −x + 5 (solid) and y = 2x − 1 (dashed) cross at (2, 3), the solution of the system.
- label: Why a crossing is the answer
  text: A point lies on the first line exactly when its coordinates make the first equation true, and on the second line exactly when they make the second true. So the points on both lines are exactly the pairs that make both equations true.
```

## Common mistakes

```quarry-counter
- wrong: (1, 4) solves x + y = 5 and 2x − y = 1 because 1 + 4 = 5.
  why: It must make both equations true, and 2 · 1 − 4 = −2, not 1.
  right: (2, 3) solves the system.
- wrong: A pair read from a graph is exact.
  why: A drawing can be off by a fraction; only the equations decide.
  right: Check the pair in both equations.
```

## Tips

- A solution makes both equations true.
- On a graph: a point on both lines.
- Always check in both equations.

## Reminders

```quarry-remind
- skill: Evaluating an expression
  text: 'Put each number in place of its letter, then follow the order of operations: 2 · 4 + 3 · (−1) = 8 − 3 = 5.'
- skill: Slope-intercept form
  text: y = mx + c has slope m and crosses the y-axis at (0, c); solve an equation for y to draw it, when after simplifying its y term has a coefficient other than 0.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: a pair that works'
  q: Is (1, 2) a solution of x + y = 3 and 3x − y = 1?
  steps:
  - do: "1 + 2 = 3, true."
    because: First equation.
  - do: "3 · 1 − 2 = 1, true."
    because: Second equation.
  a: "Yes"
  check: "1 + 2 = 3 and 3 · 1 − 2 = 1: both equations hold."
  id: college-algebra/systems-of-two-linear-equations/what-solves-a-system/ladder/rung-1-a-pair-that-works
- title: 'Rung 2: a pair that fails one equation'
  q: Is (3, 0) a solution of x + 2y = 3 and x − y = 2?
  steps:
  - do: "3 + 2 · 0 = 3, true."
    because: The first equation holds.
  - do: "3 − 0 = 3, not 2."
    because: The second equation fails.
  a: "No"
  check: In the second equation 3 − 0 = 3, not 2, and one false equation is enough to rule the pair out.
  id: college-algebra/systems-of-two-linear-equations/what-solves-a-system/ladder/rung-2-a-pair-that-fails-one-equation
- title: 'Rung 3: read a crossing, then check'
  q: The lines y = x + 1 and y = −x + 5 are drawn and appear to cross at (2, 3). Is that the solution?
  steps:
  - do: "2 + 1 = 3, so (2, 3) is on y = x + 1."
    because: Put x = 2 into the first equation.
  - do: −2 + 5 = 3, so (2, 3) is on y = −x + 5.
    because: Put x = 2 into the second.
  a: Yes, (2, 3)
  check: Both equations give y = 3 at x = 2, so the crossing read from the graph is exact.
  id: college-algebra/systems-of-two-linear-equations/what-solves-a-system/ladder/rung-3-read-a-crossing-then-check
- title: 'Rung 4: fractions'
  q: Is ([[1|2]], 2) a solution of 4x + y = 4 and 2x − y = −1?
  steps:
  - do: "4 · [[1|2]] + 2 = 2 + 2 = 4, true."
    because: First equation.
  - do: "2 · [[1|2]] − 2 = 1 − 2 = −1, true."
    because: Second equation.
  a: "Yes"
  check: "4 · [[1|2]] + 2 = 4 and 2 · [[1|2]] − 2 = −1: both equations hold."
  id: college-algebra/systems-of-two-linear-equations/what-solves-a-system/ladder/rung-4-fractions
```

## Flash cards

```quarry-flash
- q: What is a solution of a system of two equations in x and y?
  a: An ordered pair (x, y) that makes both equations true.
  id: college-algebra/systems-of-two-linear-equations/what-solves-a-system/flash/what-is-a-solution-of-a
- q: Where are the solutions of a system of two linear equations on a graph?
  a: 'At the points the two lines share: their crossing point, every point when the two lines are the same, and none when they are distinct parallel lines.'
  id: college-algebra/systems-of-two-linear-equations/what-solves-a-system/flash/where-are-the-solutions-of-a
```
