---
id: fbfcaa7f-35b4-5dd2-be09-d236381857b5
slug: one-solution-none-or-every-number
title: One solution, none, or every number
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/linear-and-rational-equations/one-solution-none-or-every-number
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# One solution, none, or every number

## In plain words

Most linear equations have exactly one solution. Sometimes, though, the variable disappears while you solve. If what is left is a true statement, such as 4 = 4, the equation is true for every real number, and it is called an **identity**. If what is left is a false statement, such as 9 = 6, no number makes the equation true, and it is called **inconsistent**. An equation with some solutions that is not an identity is **conditional**. It is like comparing taxi fares. A company that charges $3 plus $2 a mile and one that charges $5 plus $1 a mile cost the same at exactly one distance, 2 miles. A company compared with itself costs the same at every distance. And two companies with the same rate per mile and different starting fees never cost the same.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - 'x = 6: one solution'
  - "4 = 4: every real number"
  - "9 = 6: no solution"
caption: Where solving can end
```

## Why it works

Each solving step gives an equivalent equation, so the last line has the same solutions as the first. If the last line is x = 6, only 6 works. If it is 4 = 4, the statement is true and does not mention x, so nothing about x can make it false: every real number works. If it is 9 = 6, the statement is false and nothing about x can make it true: no number works.

## The rule

A linear equation in x simplifies to one of three forms. ax = b with a ≠ 0: conditional, with the one solution x = [[b|a]]. 0 = 0: an identity, true for every real number. 0 = c with c ≠ 0: inconsistent, with no solution.

## How to do it

1. Simplify each side: distribute and combine like terms.
2. Collect the variable terms on one side.
3. If a variable term is left with a nonzero coefficient, finish solving: one solution.
4. If the variable is gone, read the statement that is left: true means every real number is a solution, false means there is none.

## Worked example

```quarry-example
title: Three equations, three answers
q: 'Solve each equation: (a) 3(x − 2) = 3x − 6; (b) 5x − 15 = 5(x − 4); (c) 4x + 3 = x + 15. In plain words: simplify each, and see whether the variable stays.'
steps:
- do: (a) 3x − 6 = 3x − 6, so −6 = −6.
  because: Distributing makes the two sides identical, and subtracting 3x from both leaves a true statement with no x in it.
- do: (b) 5x − 15 = 5x − 20, so −15 = −20.
  because: Distributing and then subtracting 5x from both sides leaves a false statement with no x in it.
- do: (c) 3x + 3 = 15, so 3x = 12 and x = 4.
  because: Subtracting x from both sides gives 3x + 3 = 15, subtracting 3 from both sides gives 3x = 12, and dividing both sides by 3 gives x = 4. An x-term with a nonzero coefficient stayed, so the equation has one solution.
a: (a) every real number; (b) no solution; (c) x = 4
check: (a) Distributing the left side gives 3x − 6, which is the right side, so the two sides are equal for every real x; for instance, both are −6 at x = 0. (b) At x = 0 the sides are −15 and −20, and the left side stays 5 more than the right for every x. (c) 4 · 4 + 3 = 19 and 4 + 15 = 19.
id: college-algebra/linear-and-rational-equations/one-solution-none-or-every-number/example
```

## The trap

Reading x = 0 as “no solution”. Zero is a number, so an equation whose solving ends at x = 0 has one solution, the number 0. For a linear equation, “no solution” is the answer when the variable disappears and a false statement such as 9 = 6 is left.

## Other ways to see it

```quarry-ways
- label: Conditional
  text: "6x − 2 = 4x + 10: subtract 4x from both sides and add 2 to both sides to get 2x = 12, so x = 6. One solution."
- label: An identity
  text: "4(x + 1) = 4x + 4: distributing gives 4x + 4 = 4x + 4. Subtracting 4x from both sides leaves 4 = 4, true whatever x is. Every real number is a solution."
- label: Inconsistent
  text: "2x + 9 = 2(x + 3): distributing gives 2x + 9 = 2x + 6. Subtracting 2x from both sides leaves 9 = 6, false whatever x is. There is no solution."
- label: As two lines
  text: 'Graph each side as a line. Lines with different slopes cross once: one solution. The same line drawn twice agrees everywhere: an identity. Parallel lines never meet: no solution.'
  visual:
    kind: graph
    params:
      fn: line
      m: 2
      c: 9
      xr:
      - -6
      - 4
      yr:
      - -6
      - 16
      compare:
        fn: line
        m: 2
        c: 6
    caption: The lines y = 2x + 9 (solid) and y = 2x + 6 (dashed) are parallel, so 2x + 9 = 2x + 6 has no solution.
```

## Common mistakes

```quarry-counter
- wrong: "5x − 15 = 5x − 20 simplifies to −15 = −20, so the solutions are x = −15 and x = −20."
  why: The statement −15 = −20 has no x in it and is false, so it says that no value of x works; the numbers in it are not values of x.
  right: No solution.
- wrong: "4(x + 1) = 4x + 4 simplifies to 0 = 0, so x = 0."
  why: "0 = 0 is a true statement that does not mention x. It does not say that x is 0."
  right: Every real number is a solution.
```

## Tips

- Variable left with a nonzero coefficient: one solution.
- Variable gone, true statement: every real number.
- Variable gone, false statement: no solution.

## Reminders

```quarry-remind
- skill: Parallel lines
  text: 'Lines with the same slope and different y-intercepts never meet: y = 2x + 9 and y = 2x + 6.'
- skill: Distributing
  text: "2(x + 3) = 2x + 6: the 2 multiplies both terms."
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: an identity'
  q: The two sides of an equation are 6(x − 4) + 3 and 6x − 21. For which values of x are they equal?
  steps:
  - do: "6x − 21 = 6x − 21."
    because: The 6 multiplies both terms in the parentheses, and −24 + 3 = −21, which makes the left side the same expression as the right.
  - do: −21 = −21.
    because: Subtracting 6x from both sides removes the variable and leaves a true statement.
  a: every real number
  check: 'At x = 1: 6(1 − 4) + 3 = −15 and 6 · 1 − 21 = −15. At x = 10: 6 · 6 + 3 = 39 and 60 − 21 = 39. The two sides are the same expression, so they agree for every x.'
  id: college-algebra/linear-and-rational-equations/one-solution-none-or-every-number/ladder/rung-1-an-identity
- title: 'Rung 2: no solution'
  q: Solve 7x − 3 = 7x + 1.
  steps:
  - do: −3 = 1.
    because: Subtracting 7x from both sides removes the variable from both sides at once.
  - do: There is no solution.
    because: −3 = 1 is false and has no x in it, so no value of x can make the equation true.
  a: no solution
  check: 'The left side minus the right side is (7x − 3) − (7x + 1) = −4 for every x, so the sides are never equal: at x = 0 they are −3 and 1, and at x = 2 they are 11 and 15.'
  id: college-algebra/linear-and-rational-equations/one-solution-none-or-every-number/ladder/rung-2-no-solution
- title: 'Rung 3: zero is a solution'
  q: The two sides of an equation are 3(5x − 2) and 8x − 6. For which values of x are they equal?
  steps:
  - do: "15x − 6 = 8x − 6."
    because: The 3 multiplies both terms in the parentheses.
  - do: "7x = 0."
    because: Subtracting 8x from both sides and adding 6 to both sides leaves an x-term with the nonzero coefficient 7.
  - do: x = 0.
    because: Dividing both sides by 7 gives 0 ÷ 7 = 0, a number, so the equation has one solution.
  a: x = 0
  check: "3(5 · 0 − 2) = −6 and 8 · 0 − 6 = −6."
  id: college-algebra/linear-and-rational-equations/one-solution-none-or-every-number/ladder/rung-3-zero-is-a-solution
- title: 'Rung 4: choose the constant'
  q: For which value of c is 6x + c = 3(2x − 7) an identity, and what happens for every other c?
  steps:
  - do: "6x + c = 6x − 21."
    because: Distributing the 3 on the right gives 6x − 21.
  - do: c = −21 after subtracting 6x from both sides.
    because: With the x-terms gone, the statement left is c = −21, which is true only when c is −21.
  - do: For c = −21 the equation is an identity; for any other c it has no solution.
    because: A true statement with no x holds for every x, and a false one holds for none.
  a: c = −21 gives an identity; any other c gives no solution
  check: 'The left side minus the right side is (6x + c) − (6x − 21) = c + 21 for every x: it is 0 when c = −21 and is not 0 for any other c. With c = 0, for example, the sides are 6x and 6x − 21, which differ by 21 for every x.'
  id: college-algebra/linear-and-rational-equations/one-solution-none-or-every-number/ladder/rung-4-choose-the-constant
```

## Flash cards

```quarry-flash
- q: What is an identity?
  a: An equation that is true for every value of the variable for which both sides are defined; for a linear equation, every real number.
  id: college-algebra/linear-and-rational-equations/one-solution-none-or-every-number/flash/what-is-an-identity
- q: Solving a linear equation ends at 3 = 8. How many solutions?
  a: 'None: the statement is false whatever x is.'
  id: college-algebra/linear-and-rational-equations/one-solution-none-or-every-number/flash/solving-a-linear-equation-ends-at
- q: Solving a linear equation ends at x = 0. How many solutions?
  a: 'One: the number 0.'
  id: college-algebra/linear-and-rational-equations/one-solution-none-or-every-number/flash/solving-a-linear-equation-ends-at-2
```
