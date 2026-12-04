---
id: eb5a9c50-14f9-5431-a3ff-6d71cc0f7992
slug: overview
title: Exponential and logarithmic inequalities
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/exponential-and-logarithmic-inequalities
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - exponential-inequalities-with-one-base
  - exponential-inequalities-with-logarithms
  - logarithmic-inequalities
  - inequalities-from-models
---

# Exponential and logarithmic inequalities

## The story

An equation asks where two quantities are equal. An inequality asks where one is larger, or with ≤ and ≥ where it is larger or equal, and its answer is a set of numbers: often a whole stretch of the number line, sometimes every number, and sometimes none. This unit solves inequalities with the variable in an exponent or inside a logarithm. Two facts carry all of it: an exponential or logarithmic function with a base above 1 keeps the order of its inputs, one with a base between 0 and 1 reverses it, and a logarithm needs a positive input.

## In picture-book words

```quarry-eli5
text: |-
  Two friends climb the same staircase. Whoever has climbed more steps is standing higher. So if you know who is higher, you know who has climbed more steps, and the other way round. A function that **keeps the order** like that lets you swap a question about heights for a question about steps.

  Now they walk down a staircase instead. Whoever has taken more steps is standing lower: the order is **reversed**. Powers of 2 behave like the climb, powers of one half behave like the walk down, and this unit is about using that to answer “for which x is this power above that number?”
visual:
  kind: fntable
  params:
    in: x
    out: "2^{x}"
    x:
    - 0
    - 1
    - 2
    - 3
    - 4
    "y":
    - 1
    - 2
    - 4
    - 8
    - 16
  caption: Powers of 2 climb as x rises.
```

## The plan

```quarry-plan
know:
- 'For b > 1: b^{u} < b^{v} exactly when u < v. For 0 < b < 1 the direction reverses.'
- 'For positive p and q: p < q exactly when ln p < ln q.'
- ln c is negative exactly when 0 < c < 1, and dividing an inequality by a negative number reverses it.
- 'For b > 1: log_{b} u < c exactly when 0 < u < b^{c}; log_{b} u > c exactly when u > b^{c}.'
- Every input of a logarithm must be positive.
rebuild:
- Order. An increasing function keeps the order of its inputs, so comparing outputs is comparing inputs; a decreasing function reverses the order.
- Domain. b^{x} takes only positive values, so only positive numbers have logarithms.
sheet:
- 'b > 1: b^{u} < b^{v} exactly when u < v. 0 < b < 1: exactly when u > v.'
- 'p, q > 0: p < q exactly when ln p < ln q.'
- 'b > 1: log_{b} u < c exactly when 0 < u < b^{c}.'
- A power of a positive base is positive.
- Then keep only what the setting allows.
devices:
- Base above 1 keeps the order, base between 0 and 1 reverses it.
- Positive inputs first.
- Boundary, then direction.
```

## Refreshers

```quarry-refresh
title: Solving a linear inequality
plain: 'A linear inequality is solved like a linear equation, with one extra rule: multiplying or dividing both sides by a negative number reverses the direction. From −2x < 6, dividing both sides by −2 gives x > −3. Adding or subtracting a number on both sides, and multiplying or dividing by a positive number, keep the direction. It is like two people on a number line who both step the same way: adding moves them together and keeps who is ahead, while flipping the signs of their positions swaps who is ahead.'
why: If a is less than b, then a sits to the left of b on the number line. Multiplying both by −1 reflects them through 0, which puts −a to the right of −b. So a < b turns into −a > −b, and multiplying by any negative number does the same.
steps:
- 'The problem: solve 5 − 2x ≤ 11.'
- 'Subtract 5 from both sides: −2x ≤ 6. Subtracting keeps the direction.'
- 'Divide both sides by −2 and reverse the direction: x ≥ −3.'
- 'Check the boundary: at x = −3, 5 − 2 · (−3) = 11, equal to the right side.'
- 'Check the direction: 5 − 2x decreases as x increases, so it is at most 11 exactly for x ≥ −3; x = 0 gives 5, and x = −4 gives 13.'
tryit:
- q: Solve 3x + 1 > 10.
  a: "3x > 9, so x > 3."
  id: college-algebra/exponential-and-logarithmic-inequalities/refresh/solving-a-linear-inequality/try/solve-3x-1-10
- q: Solve −4x ≥ 12.
  a: x ≤ −3.
  id: college-algebra/exponential-and-logarithmic-inequalities/refresh/solving-a-linear-inequality/try/solve-4x-12
counter:
- wrong: From −2x < 6, x < −3.
  why: Dividing both sides by the negative number −2 reverses the direction.
  right: x > −3.
tips:
- 'Positive multiplier: keep the direction.'
- 'Negative multiplier: reverse it.'
visual:
  kind: number_line
  params:
    lo: -3
    hi: null
    lo_closed: true
    hi_closed: false
    notation: true
  caption: 'x ≥ −3: from −3 to the right, with −3 included.'
id: college-algebra/exponential-and-logarithmic-inequalities/refresh/solving-a-linear-inequality
```

```quarry-refresh
title: Logarithms and the numbers 0 and 1
plain: 'For a base above 1, such as e or 10, the logarithm of 1 is 0, numbers above 1 have positive logarithms, and numbers between 0 and 1 have negative logarithms: ln 1 = 0, ln 2 ≈ 0.693 and ln 0.5 ≈ −0.693. Zero and the negative numbers have no logarithm. It is like a thermometer whose zero mark sits at the number 1: readings above the mark are positive and readings below it are negative.'
why: ln x is the exponent that e must be raised to in order to give x. e⁰ = 1, so ln 1 = 0. A positive exponent gives a number above 1 and a negative exponent gives a number between 0 and 1. No exponent makes e^{x} zero or negative, so those numbers have no logarithm.
steps:
- 'The problem: decide the sign of ln 0.8 and of ln 1.05.'
- "0.8 is between 0 and 1, so ln 0.8 is negative: ln 0.8 ≈ −0.2231."
- "1.05 is above 1, so ln 1.05 is positive: ln 1.05 ≈ 0.0488."
- 'Check with powers of e: e^{−0.2231} ≈ 0.8 and e^{0.0488} ≈ 1.05.'
tryit:
- q: Is ln 3 positive or negative?
  a: Positive, because 3 is above 1.
  id: college-algebra/exponential-and-logarithmic-inequalities/refresh/logarithms-and-the-numbers-0-and-1/try/is-ln-3-positive-or-negative
- q: Is log 0.01 positive or negative, with base 10?
  a: 'Negative: log 0.01 = −2.'
  id: college-algebra/exponential-and-logarithmic-inequalities/refresh/logarithms-and-the-numbers-0-and-1/try/is-log-0-01-positive-or-negative
counter:
- wrong: ln 0.5 is positive, because 0.5 is positive.
  why: For a base above 1, such as e, the sign of a logarithm depends on whether the number is above or below 1, not on whether it is positive. (For a base between 0 and 1 the signs are the other way round.)
  right: ln 0.5 ≈ −0.693, negative.
tips:
- With a base above 1, a number above 1 has a positive logarithm.
- With a base above 1, a number between 0 and 1 has a negative logarithm.
visual:
  kind: fntable
  params:
    in: x
    out: ln x (rounded)
    x:
    - 0.25
    - 0.5
    - 1
    - 2
    - 4
    "y":
    - -1.386
    - -0.693
    - 0
    - 0.693
    - 1.386
  caption: ln x is negative for 0 < x < 1, zero at x = 1 and positive for x > 1.
id: college-algebra/exponential-and-logarithmic-inequalities/refresh/logarithms-and-the-numbers-0-and-1
```

## Vocabulary

```quarry-vocab
- term: exponential inequality
  plain: An inequality with the variable in an exponent.
  like: Asking after how many hours a doubling colony is above a given size.
  example: "2^{x} > 8, with the solution x > 3."
  visual:
    kind: number_line
    params:
      lo: 3
      hi: null
      lo_closed: false
      hi_closed: false
      notation: true
    caption: x > 3
  id: college-algebra/exponential-and-logarithmic-inequalities/term/exponential-inequality
- term: logarithmic inequality
  plain: An inequality with the variable inside a logarithm.
  like: 'A ride with a height limit and a minimum age: two conditions at once.'
  example: log_{2} x < 3, with the solution 0 < x < 8.
  visual:
    kind: number_line
    params:
      lo: 0
      hi: 8
      lo_closed: false
      hi_closed: false
      notation: true
    caption: "0 < x < 8"
  id: college-algebra/exponential-and-logarithmic-inequalities/term/logarithmic-inequality
- term: increasing function
  plain: A function whose output gets larger whenever its input gets larger, so it keeps the order of its inputs.
  like: 'Climbing a staircase: more steps, more height.'
  example: "2^{x} and log_{2} x are increasing."
  visual:
    kind: fntable
    params:
      in: x
      out: "2^{x}"
      x:
      - 0
      - 1
      - 2
      - 3
      "y":
      - 1
      - 2
      - 4
      - 8
    caption: "2^{x} rises as x rises."
  id: college-algebra/exponential-and-logarithmic-inequalities/term/increasing-function
- term: decreasing function
  plain: A function whose output gets smaller whenever its input gets larger, so it reverses the order of its inputs.
  like: 'Walking down a staircase: more steps, less height.'
  example: ([[1|2]])^{x} and log_{1/2} x are decreasing.
  visual:
    kind: fntable
    params:
      in: x
      out: ([[1|2]])^{x}
      x:
      - 0
      - 1
      - 2
      - 3
      "y":
      - 1
      - "1/2"
      - "1/4"
      - "1/8"
    caption: Powers of one half fall as x rises.
  id: college-algebra/exponential-and-logarithmic-inequalities/term/decreasing-function
- term: boundary value
  plain: A value of the variable at which the two sides of an inequality are equal. For the continuous functions of this unit, an end of a solution interval is such a value or an edge of the domain.
  like: 'The moment an alarm goes off: before it one thing is true, after it another.'
  example: For 2^{x} > 8 the boundary value is x = 3, where both sides are 8.
  visual:
    kind: note
    params:
      lines:
      - "2^{x} = 8 at x = 3"
      - "2^{x} > 8 for x > 3"
    caption: Boundary
  id: college-algebra/exponential-and-logarithmic-inequalities/term/boundary-value
- term: domain condition
  plain: A requirement the variable has to meet for an expression to have a value; for a logarithm, a positive input.
  like: The minimum age for a ride, checked before anything else.
  example: In log (2x + 1) ≤ 1 the domain condition is 2x + 1 > 0.
  visual:
    kind: note
    params:
      lines:
      - log (2x + 1)
      - "2x + 1 > 0, so x > −[[1|2]]"
    caption: Domain condition
  id: college-algebra/exponential-and-logarithmic-inequalities/term/domain-condition
```
