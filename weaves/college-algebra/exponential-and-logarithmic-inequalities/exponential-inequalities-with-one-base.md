---
id: "0d414457-bcdd-5371-8627-fe19fa99fdb2"
slug: exponential-inequalities-with-one-base
title: Exponential inequalities with one base
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/exponential-and-logarithmic-inequalities/exponential-inequalities-with-one-base
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Exponential inequalities with one base

## In plain words

An **exponential inequality** has the variable in an exponent, as in 2^{x} > 8. Because 8 = 2³ and 2^{x} grows as x grows, 2^{x} is above 2³ exactly when x is above 3, so the solution is x > 3. With a base between 0 and 1 the powers shrink as x grows, and the direction turns around: ([[1|2]])^{x} < [[1|8]] exactly when x > 3. It is like a colony that grows smoothly and doubles every hour: it is above 8 times its starting size once more than 3 hours have passed, and at no time before that. A sample that decays smoothly and halves every hour runs the other way: it is below one eighth of its start once more than 3 hours have passed.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - 'b > 1: b^{u} < b^{v} exactly when u < v'
  - "0 < b < 1: b^{u} < b^{v} exactly when u > v"
caption: Compare the exponents.
```

## Why it works

Take two exponents with v > u. Then [[b^{v}|b^{u}]] = b^{v − u}, a power of b with a positive exponent. When b is above 1 that power is above 1, so b^{v} is larger than b^{u}: the function b^{x} is increasing, and two powers of b stand in the same order as their exponents. When b is between 0 and 1 that power is below 1, so b^{v} is smaller than b^{u}: the function b^{x} is decreasing, and the powers stand in the opposite order from their exponents.

## The rule

For b > 1: b^{u} < b^{v} exactly when u < v, and b^{u} ≤ b^{v} exactly when u ≤ v. For 0 < b < 1: b^{u} < b^{v} exactly when u > v, and b^{u} ≤ b^{v} exactly when u ≥ v.

## How to do it

1. Write both sides as powers of one base b, with b > 0 and b ≠ 1.
2. Compare the exponents: keep the direction of the inequality when b > 1, and reverse it when 0 < b < 1.
3. Solve the inequality between the exponents.
4. Check: the exponents in this lesson are linear, so when their coefficients of x differ the answer has one boundary value. The two sides should be equal there; then test one allowed value on each side of it in the original inequality. Where no allowed value lies on one side of it, the domain is the check on that side. If the variable cancels when the exponents are compared, the statement that is left is true for every value the exponents allow, or false for all of them.

## Worked example

```quarry-example
title: An exponent with two terms
q: 'Solve 3^{2x − 1} ≤ 27. In plain words: write 27 as a power of 3 and compare the exponents.'
steps:
- do: "3^{2x − 1} ≤ 3³."
  because: "27 = 3 · 3 · 3 = 3³, so both sides are now powers of the same base."
- do: "2x − 1 ≤ 3."
  because: The base 3 is above 1, so the powers stand in the same order as their exponents and the direction is kept.
- do: "2x ≤ 4, so x ≤ 2."
  because: Adding 1 to both sides and dividing both sides by the positive number 2 keeps the direction.
a: x ≤ 2
check: At x = 2 the left side is 3³ = 27, equal to the right side. As x increases, 2x − 1 increases and so does 3^{2x − 1}, so the left side is at most 27 exactly for x ≤ 2. For instance, x = 1 gives 3¹ = 3 and x = 3 gives 3⁵ = 243.
id: college-algebra/exponential-and-logarithmic-inequalities/exponential-inequalities-with-one-base/example
```

## The trap

Keeping the direction of the inequality with a base between 0 and 1. The powers of such a base fall as the exponent rises, so the direction reverses when the exponents are compared: ([[1|2]])^{x} < [[1|8]] gives x > 3. The answer x < 3 fails at x = 2, where ([[1|2]])² = [[1|4]] is larger than [[1|8]].

## Other ways to see it

```quarry-ways
- label: On a graph
  text: Draw y = 2^{x} and the horizontal line y = 8. They meet at x = 3, and the curve is above the line to the right of that point, so 2^{x} > 8 for x > 3.
  visual:
    kind: graph
    params:
      fn: exp
      base: 2
      xr:
      - -1
      - 5
      yr:
      - 0
      - 20
      hlines:
      - 8
      points:
      - - 3
        - 8
        - (3, 8)
    caption: The curve y = 2^{x} crosses the line y = 8 at x = 3 and is above it for x > 3.
- label: A base between 0 and 1
  text: 'The powers of [[1|2]] fall as the exponent rises: 1, [[1|2]], [[1|4]], [[1|8]], [[1|16]] at x = 0, 1, 2, 3, 4. They are below [[1|8]] only after x = 3, so ([[1|2]])^{x} < [[1|8]] means x > 3.'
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
      - 4
      "y":
      - 1
      - "1/2"
      - "1/4"
      - "1/8"
      - "1/16"
    caption: Powers of one half fall as x rises.
- label: Match the bases first
  text: In 4^{x} ≥ 2^{x+3} the bases differ, and 4 = 2², so 4^{x} = 2^{2x}. Now both sides are powers of 2, a base above 1, and 2^{2x} ≥ 2^{x+3} exactly when 2x ≥ x + 3, which is x ≥ 3.
- label: The answer as an interval
  text: 'The solution x > 3 is every number to the right of 3 on the number line, with 3 itself left out: the interval (3, ∞).'
  visual:
    kind: number_line
    params:
      lo: 3
      hi: null
      lo_closed: false
      hi_closed: false
      notation: true
    caption: 'x > 3: every number to the right of 3, and 3 itself is not included.'
```

## Common mistakes

```quarry-counter
- wrong: ([[1|2]])^{x} < [[1|8]] gives x < 3.
  why: At x = 2, which is less than 3, the left side is [[1|4]], and [[1|4]] is larger than [[1|8]]. A base between 0 and 1 reverses the direction.
  right: x > 3.
- wrong: "2^{x} > 8 gives x > 4, because 8 ÷ 2 = 4."
  why: The exponent comes from writing 8 as a power of 2, and 8 = 2³. Dividing 8 by the base does not give an exponent.
  right: x > 3.
```

## Tips

- One base on both sides, then compare exponents.
- Base above 1: keep the direction.
- Base between 0 and 1: reverse the direction.

## Reminders

```quarry-remind
- skill: Powers of 2 and 3
  text: "2³ = 8, 2⁴ = 16, 2⁶ = 64; 3³ = 27, 3⁵ = 243."
- skill: A power of a power
  text: '(2²)^{x} = 2^{2x}: the exponents multiply.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: a base above 1'
  q: Solve 2^{x} > 8.
  steps:
  - do: "2^{x} > 2³."
    because: "8 = 2 · 2 · 2 = 2³, so both sides are powers of 2."
  - do: x > 3.
    because: The base 2 is above 1, so the powers stand in the same order as their exponents.
  a: x > 3
  check: 'At x = 3 both sides are 8. 2^{x} increases as x increases, so it is above 8 exactly for x > 3: 2⁴ = 16 is above 8 and 2² = 4 is not.'
  id: college-algebra/exponential-and-logarithmic-inequalities/exponential-inequalities-with-one-base/ladder/rung-1-a-base-above-1
- title: 'Rung 2: a sum in the exponent'
  q: Solve 5^{x + 1} ≤ 25.
  steps:
  - do: "5^{x + 1} ≤ 5²."
    because: "25 = 5 · 5 = 5², so both sides are powers of 5."
  - do: x + 1 ≤ 2, so x ≤ 1.
    because: The base 5 is above 1, so the direction is kept; subtracting 1 from both sides leaves x alone.
  a: x ≤ 1
  check: 'At x = 1 both sides are 5² = 25. 5^{x + 1} increases as x increases, so it is at most 25 exactly for x ≤ 1: x = 0 gives 5 and x = 2 gives 125.'
  id: college-algebra/exponential-and-logarithmic-inequalities/exponential-inequalities-with-one-base/ladder/rung-2-a-sum-in-the-exponent
- title: 'Rung 3: a base between 0 and 1'
  q: Solve ([[1|2]])^{x} < [[1|8]].
  steps:
  - do: ([[1|2]])^{x} < ([[1|2]])³.
    because: '[[1|8]] = [[1|2]] · [[1|2]] · [[1|2]] = ([[1|2]])³, so both sides are powers of [[1|2]].'
  - do: x > 3.
    because: The base [[1|2]] is between 0 and 1, so the powers stand in the opposite order from their exponents and the direction reverses.
  a: x > 3
  check: Written with base 2, the inequality is 2^{−x} < 2^{−3}, which gives −x < −3 and so x > 3, the same answer. At x = 3 both sides are [[1|8]]; x = 4 gives [[1|16]], which is less than [[1|8]], and x = 2 gives [[1|4]], which is not.
  id: college-algebra/exponential-and-logarithmic-inequalities/exponential-inequalities-with-one-base/ladder/rung-3-a-base-between-0-and-1
- title: 'Rung 4: two bases'
  q: Solve 4^{x} ≥ 2^{x + 3}.
  steps:
  - do: "2^{2x} ≥ 2^{x + 3}."
    because: "4 = 2², so 4^{x} = (2²)^{x} = 2^{2x}: both sides are now powers of 2."
  - do: "2x ≥ x + 3."
    because: The base 2 is above 1, so the direction is kept.
  - do: x ≥ 3.
    because: Subtracting x from both sides leaves x alone on the left.
  a: x ≥ 3
  check: At x = 3 both sides are 64, since 4³ = 64 and 2⁶ = 64. Dividing both sides by the positive number 2^{x + 3} turns the inequality into 2^{x − 3} ≥ 1, which holds exactly when x − 3 ≥ 0.
  id: college-algebra/exponential-and-logarithmic-inequalities/exponential-inequalities-with-one-base/ladder/rung-4-two-bases
```

## Flash cards

```quarry-flash
- q: Solve 3^{x} < 9.
  a: "3^{x} < 3², so x < 2."
  id: college-algebra/exponential-and-logarithmic-inequalities/exponential-inequalities-with-one-base/flash/solve-3-x-9
- q: For 0 < b < 1, what does b^{u} < b^{v} say about u and v?
  a: 'u > v: the direction reverses.'
  id: college-algebra/exponential-and-logarithmic-inequalities/exponential-inequalities-with-one-base/flash/for-0-b-1
- q: Solve 10^{x} ≥ 1,000.
  a: "10^{x} ≥ 10³, so x ≥ 3."
  id: college-algebra/exponential-and-logarithmic-inequalities/exponential-inequalities-with-one-base/flash/solve-10-x-1-000
```
