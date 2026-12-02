---
id: "12860ef3-5ef2-5211-b2cc-df84b8a13996"
slug: overview
title: Linear and rational equations
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/linear-and-rational-equations
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - solving-a-linear-equation
  - one-solution-none-or-every-number
  - linear-equations-with-fractions
  - rational-equations
  - solving-a-formula-for-one-variable
---

# Linear and rational equations

## The story

Solving an equation means finding every value that makes it true. This unit starts with linear equations in one variable and the three ways their solving can end: one solution, none, or every number. It then clears fractions with a common denominator, solves rational equations, where some values are ruled out before the solving starts, and rearranges a formula to stand on a different variable.

## In picture-book words

```quarry-eli5
text: |-
  Picture a balance scale that is level, with a mystery bag and some weights in its pans. If you take the same weight off both pans, it stays level. If you halve what is in both pans, it stays level. Keep going until the bag sits alone in one pan, and the other pan tells you what the bag weighs.

  An **equation** is that scale. Add or take away the same amount on both sides, or multiply or divide both sides by the same number that is not zero, and the two sides stay equal. This unit is about doing that carefully, even when the equation has fractions in it or letters where numbers used to be.
visual:
  kind: note
  params:
    lines:
    - "3x + 5 = 20"
    - "3x = 15"
    - x = 5
  caption: Keep the scale level.
```

## The plan

```quarry-plan
know:
- 'Adding or subtracting the same number on both sides, or multiplying or dividing both sides by the same nonzero number, gives an equivalent equation: each of these steps can be undone.'
- Solving a linear equation can end with one solution, with a true statement (every real number is a solution) or with a false statement (no solution).
- 'Number denominators: multiply every term by the LCD.'
- 'Variable denominators: write the excluded values first, clear with the LCD, and drop any excluded candidate.'
- 'Solving a formula: treat the other letters as numbers, and state what must be nonzero.'
rebuild:
- Equivalent equations. A step that can be undone, such as adding a number or multiplying by a nonzero number, keeps the solutions the same.
- Excluded values. The cleared equation has the same solutions as the original wherever no denominator is 0. At an excluded value the original has no meaning, so a candidate found there is dropped.
sheet:
- 'ax + b = 0 with a ≠ 0: x = −[[b|a]].'
- 'A linear equation that ends at 0 = 0: every real number. One that ends at 0 = c with c ≠ 0: no solution.'
- '[[a|b]] = [[c|d]] with b, d ≠ 0: ad = bc.'
- 'Rational equation: excluded values, LCD, solve, compare.'
- 'A = P + Prt with 1 + rt ≠ 0: P = [[A|1 + rt]].'
devices:
- Same thing to both sides.
- Every term gets the LCD.
- Excluded values first.
```

## Refreshers

```quarry-refresh
title: Distributing and combining like terms
plain: 'A number in front of parentheses multiplies every term inside: 3(2x − 1) = 6x − 3. A minus sign in front of parentheses changes the sign of every term inside: −(x − 3) = −x + 3. Terms with the same variable part are **like terms** and combine by adding their coefficients: 6x − 4x = 2x. It is like handing out the same sheet to every person at a table: nobody at the table is skipped.'
why: Multiplying a sum by a number is the same as multiplying each part and adding the results, because 3 groups of (2x − 1) hold 3 of the 2x and 3 of the −1. Like terms count the same thing, so their counts add.
steps:
- 'The problem: simplify 3(2x − 1) − (x − 4).'
- 'Distribute the 3: 6x − 3.'
- 'Distribute the minus sign: −x + 4.'
- 'Put the pieces together: 6x − 3 − x + 4.'
- 'Combine like terms: 6x − x = 5x and −3 + 4 = 1, so the result is 5x + 1.'
- 'Check by going back: 5x + 1 = 6x − x − 3 + 4 = (6x − 3) − (x − 4) = 3(2x − 1) − (x − 4), the expression we started from. At x = 2, for instance, both give 11.'
tryit:
- q: Simplify 4(x + 2) − 3x.
  a: "4x + 8 − 3x = x + 8."
  id: college-algebra/linear-and-rational-equations/refresh/distributing-and-combining-like-terms/try/simplify-4-x-2-3x
- q: Simplify −(2x − 5).
  a: −2x + 5.
  id: college-algebra/linear-and-rational-equations/refresh/distributing-and-combining-like-terms/try/simplify-2x-5
counter:
- wrong: "3(2x − 1) = 6x − 1."
  why: The 3 multiplies both terms inside the parentheses, the −1 as well.
  right: "3(2x − 1) = 6x − 3."
tips:
- Multiply every term inside.
- A minus sign in front flips every sign inside.
visual:
  kind: note
  params:
    lines:
    - "3(2x − 1) = 6x − 3"
    - −(x − 3) = −x + 3
  caption: Distribute to every term.
id: college-algebra/linear-and-rational-equations/refresh/distributing-and-combining-like-terms
```

```quarry-refresh
title: The least common multiple
plain: 'The **least common multiple** of two positive whole numbers is the smallest positive number that both divide into exactly. For 4 and 6, list the multiples of the larger, 6, 12, 18, and stop at the first one that 4 divides: 12. When the numbers are denominators, this is their least common denominator. It is like two buses that leave together and run every 4 and every 6 minutes: they next leave together after 12 minutes.'
why: A common multiple has to be reachable by counting in steps of either number. The multiples of the larger number are the only candidates, and the first of them that the smaller number divides is the smallest number both reach.
steps:
- 'The problem: find the least common multiple of 6 and 8.'
- 'List multiples of the larger number: 8, 16, 24, 32.'
- 'Test each in turn for division by 6: 8 ÷ 6 and 16 ÷ 6 leave remainders, and 24 ÷ 6 = 4 exactly.'
- The least common multiple is 24.
- 'Check: 24 = 6 · 4 = 8 · 3, and the smaller multiples of 8, which are 8 and 16, are not multiples of 6.'
tryit:
- q: Find the least common multiple of 3 and 5.
  a: "15."
  id: college-algebra/linear-and-rational-equations/refresh/the-least-common-multiple/try/find-the-least-common-multiple-of
- q: Find the least common multiple of 4 and 10.
  a: "20."
  id: college-algebra/linear-and-rational-equations/refresh/the-least-common-multiple/try/find-the-least-common-multiple-of-2
counter:
- wrong: The least common multiple of 4 and 6 is 4 · 6 = 24.
  why: "24 is a common multiple, but 12 is smaller and both 4 and 6 divide it."
  right: "12."
tips:
- List multiples of the larger number.
- Stop at the first one the smaller number divides.
visual:
  kind: fntable
  params:
    in: multiple of 6
    out: divisible by 4?
    x:
    - 6
    - 12
    - 18
    - 24
    "y":
    - "no"
    - "yes"
    - "no"
    - "yes"
  caption: 'Multiples of 6 and whether 4 divides them: 12 is the first that works.'
id: college-algebra/linear-and-rational-equations/refresh/the-least-common-multiple
```

## Vocabulary

```quarry-vocab
- term: solution
  plain: A value of the variable that makes an equation a true statement.
  like: The weight of the mystery bag that keeps a balance scale level.
  example: x = 5 is the solution of 3x + 5 = 20, since 3 · 5 + 5 = 20.
  visual:
    kind: note
    params:
      lines:
      - "3x + 5 = 20"
      - "3 · 5 + 5 = 20: true"
    caption: Check a solution by substituting.
  id: college-algebra/linear-and-rational-equations/term/solution
- term: equivalent equations
  plain: Equations with exactly the same solutions.
  like: The same balance scale after the same weight has been taken off both pans.
  example: "3x + 5 = 20 and 3x = 15 are equivalent: each has the one solution 5."
  visual:
    kind: note
    params:
      lines:
      - "3x + 5 = 20"
      - "3x = 15"
      - x = 5
    caption: Equivalent
  id: college-algebra/linear-and-rational-equations/term/equivalent-equations
- term: identity
  plain: An equation that is true for every value of the variable for which both sides are defined.
  like: 'One taxi company''s fare compared with itself: equal at every distance.'
  example: "4(x + 1) = 4x + 4 is true for every real number."
  visual:
    kind: note
    params:
      lines:
      - "4(x + 1) = 4x + 4"
      - "4 = 4: every real number"
    caption: Identity
  id: college-algebra/linear-and-rational-equations/term/identity
- term: inconsistent equation
  plain: An equation with no solution.
  like: 'Two taxi companies with the same rate per mile and different starting fees: their fares are never equal.'
  example: "2x + 9 = 2x + 6 has no solution."
  visual:
    kind: note
    params:
      lines:
      - "2x + 9 = 2x + 6"
      - "9 = 6: no solution"
    caption: Inconsistent
  id: college-algebra/linear-and-rational-equations/term/inconsistent-equation
- term: least common denominator
  plain: For whole-number denominators, their least common multiple. For the denominators in this unit that hold a variable, the least common multiple of the number parts times each different variable factor, such as 6x for the denominators x, 3 and 2x.
  like: Pricing in cents when prices come in halves and quarters of a dollar.
  example: For [[x|2]] + [[x|3]] = 10 the LCD is 6.
  visual:
    kind: note
    params:
      lines:
      - 'denominators 2 and 3: LCD 6'
      - 'denominators x, 3 and 2x: LCD 6x'
    caption: LCD
  id: college-algebra/linear-and-rational-equations/term/least-common-denominator
- term: rational equation
  plain: An equation built from fractions whose numerators and denominators are polynomials, with the variable in at least one denominator.
  like: 'A bill split among x people: [[120|x]] dollars each.'
  example: '[[5|x + 2]] = [[3|x]].'
  visual:
    kind: note
    params:
      lines:
      - '[[5|x + 2]] = [[3|x]]'
      - 'excluded: x = −2 and x = 0'
    caption: Rational equation
  id: college-algebra/linear-and-rational-equations/term/rational-equation
- term: excluded value
  plain: A value of the variable that makes a denominator of the equation 0, so that it cannot be a solution.
  like: Splitting a bill among 0 people.
  example: x = 3 is excluded in [[x|x − 3]] = [[3|x − 3]] + 2.
  visual:
    kind: note
    params:
      lines:
      - '[[x|x − 3]]'
      - x − 3 = 0 at x = 3
    caption: Excluded value
  id: college-algebra/linear-and-rational-equations/term/excluded-value
- term: extraneous solution
  plain: 'When denominators are cleared: a solution of the cleared equation that is an excluded value of the original equation, so it is not a solution of the original. More widely, any candidate that a solving step produces and that fails the original equation.'
  like: A key that fits a copy of the lock and not the lock itself.
  example: Clearing [[x|x − 3]] = [[3|x − 3]] + 2 gives x = 3, which is excluded.
  visual:
    kind: note
    params:
      lines:
      - 'candidate: x = 3'
      - 'excluded: x = 3'
      - no solution
    caption: Extraneous
  id: college-algebra/linear-and-rational-equations/term/extraneous-solution
```
