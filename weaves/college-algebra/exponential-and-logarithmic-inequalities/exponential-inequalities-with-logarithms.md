---
id: ec492312-2bc7-5181-bde7-82078872c599
slug: exponential-inequalities-with-logarithms
title: Exponential inequalities with logarithms
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/exponential-and-logarithmic-inequalities/exponential-inequalities-with-logarithms
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Exponential inequalities with logarithms

## In plain words

When the two sides are positive and have no convenient common base, take a logarithm of both sides. The natural logarithm is an increasing function, so for positive numbers it keeps the order: the larger number has the larger logarithm. From 5^{x} > 20 it follows that x · ln 5 > ln 20, and dividing both sides by ln 5, which is positive, gives x > [[ln 20|ln 5]] ≈ 1.861. Watch the sign of what you divide by: the logarithm of a number between 0 and 1 is negative, and dividing an inequality by a negative number reverses it. It is like measuring two plants with a ruler marked in different units: the numbers change, and the taller plant still reads taller.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - "5^{x} > 20"
  - x · ln 5 > ln 20
  - ln 5 > 0, so x > [[ln 20|ln 5]] ≈ 1.861
caption: Take ln, then mind the sign.
```

## Why it works

The function ln x is increasing on the positive numbers, so for positive p and q, p < q exactly when ln p < ln q. Taking ln of both sides of an inequality between positive quantities therefore gives an inequality with the same solutions, and the power rule then brings the exponent down as a factor. When each side is a positive number, or a positive number times a power with a linear exponent, the logarithm of each side is a sum of logarithms, so what is left is a linear inequality, where dividing by a negative number reverses the direction. When an isolated power stands against 0 or a negative number, as in e^{x} ≤ 0, the sign decides instead.

## The rule

For positive p and q: p < q exactly when ln p < ln q, and likewise with ≤. The same is true of a logarithm with any base above 1. Multiplying or dividing both sides of an inequality by a negative number reverses its direction, and ln c is negative exactly when 0 < c < 1.

## How to do it

1. Isolate the power on one side; dividing by a positive number keeps the direction and dividing by a negative number reverses it.
2. If the other side is 0 or negative, decide by the sign: a power of a positive base is positive.
3. Otherwise take ln of both sides and bring the exponent down with the power rule. When both sides hold powers and are positive, take ln of each side, write the logarithm of each product as a sum, and collect the terms with the variable.
4. In this lesson the exponent is linear, so what is left is a linear inequality. Collect the terms with the variable on one side and the numbers on the other, then divide both sides by the coefficient of the variable, reversing the direction if that coefficient is negative. If the variable cancels, the statement that is left is true for every allowed value or for none.
5. Check: if the answer has a boundary value, the two sides should be equal there; then test one allowed value on each side of it in the original inequality. Where no allowed value lies on one side of it, the domain is the check on that side. An answer decided by the sign alone is checked by the sign argument.

## Worked example

```quarry-example
title: Savings above a target
q: 'An account holds $1,000 and earns 5% interest once at the end of each year, so after t whole years it holds 1,000 · 1.05^{t} dollars. After how many whole years is the balance first above $1,500? In plain words: solve 1,000 · 1.05^{t} > 1,500, then take the first whole number that works.'
steps:
- do: "1.05^{t} > 1.5."
  because: Dividing both sides by the positive number 1,000 keeps the direction and leaves the power alone.
- do: t · ln 1.05 > ln 1.5.
  because: Both sides are positive, so taking ln keeps the order, and the power rule brings t down.
- do: t > [[ln 1.5|ln 1.05]] ≈ [[0.4054651|0.0487902]] ≈ 8.31.
  because: ln 1.05 is positive because 1.05 is above 1, so dividing by it keeps the direction.
- do: The first whole number of years is 9.
  because: Interest is added only at the end of each year, so t is a whole number, and the smallest whole number above 8.31 is 9.
a: after 9 years
check: After 8 years the balance is 1,000 · 1.05⁸ ≈ 1,477.46 dollars, still below 1,500. After 9 years it is 1,000 · 1.05⁹ ≈ 1,551.33 dollars, above 1,500. The balance grows every year, so every later year is above 1,500 as well.
id: college-algebra/exponential-and-logarithmic-inequalities/exponential-inequalities-with-logarithms/example
```

## The trap

Dividing by the logarithm of a number between 0 and 1 without reversing the inequality. ln 0.8 is negative, so from t · ln 0.8 < ln 0.5 the next line is t > [[ln 0.5|ln 0.8]], with the direction reversed. Keeping the direction would give t < [[ln 0.5|ln 0.8]] ≈ 3.106, and that fails at t = 1, where 0.8¹ = 0.8 is not below 0.5.

## Other ways to see it

```quarry-ways
- label: Isolate the power first
  text: 'In 3e^{0.2t} ≥ 12, divide both sides by the positive number 3: e^{0.2t} ≥ 4. Take ln of both sides: 0.2t ≥ ln 4. Divide both sides by the positive number 0.2: t ≥ [[ln 4|0.2]] ≈ 6.93.'
- label: A negative logarithm reverses
  text: 'In 0.8^{t} < 0.5, taking ln gives t · ln 0.8 < ln 0.5. Here ln 0.8 ≈ −0.2231 is negative because 0.8 is less than 1, so dividing both sides by it reverses the direction: t > [[ln 0.5|ln 0.8]] ≈ 3.106.'
  visual:
    kind: graph
    params:
      fn: exp
      base: 0.8
      xr:
      - 0
      - 8
      yr:
      - 0
      - 1.2
      hlines:
      - 0.5
      points:
      - - 3.106
        - 0.5
        - t ≈ 3.11
    caption: The curve y = 0.8^{t} falls below the line y = 0.5 soon after t = 3.1 and stays below it.
- label: Decided by the sign alone
  text: 'A power of a positive base is always positive. So 2^{x} > −3 is true for every real x, and e^{x} ≤ 0 is true for no x. No logarithm is needed, and none could be taken: ln is defined only for positive numbers.'
```

## Common mistakes

```quarry-counter
- wrong: "0.8^{t} < 0.5 gives t < [[ln 0.5|ln 0.8]] ≈ 3.106."
  why: ln 0.8 is negative, and dividing both sides of an inequality by a negative number reverses its direction.
  right: t > [[ln 0.5|ln 0.8]] ≈ 3.106.
- wrong: e^{x} > −2 has no solution, because ln (−2) is not defined.
  why: No logarithm is needed. e^{x} is positive for every real x, so it is greater than −2 every time.
  right: Every real number is a solution.
```

## Tips

- Isolate the power. Take ln only when the other side is positive; when it is 0 or negative, decide by sign.
- ln of a number between 0 and 1 is negative: dividing by it reverses the direction.
- A power of a positive base is always positive.

## Reminders

```quarry-remind
- skill: The power rule for logarithms
  text: 'For b > 0, ln (b^{x}) = x · ln b: ln (5^{x}) = x · ln 5.'
- skill: Dividing an inequality by a negative number
  text: '−2x < 6 gives x > −3: the direction reverses.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: take ln'
  q: Solve 5^{x} > 20. Give the boundary to three decimal places.
  steps:
  - do: x · ln 5 > ln 20.
    because: Both sides are positive, so taking ln keeps the order, and the power rule brings x down.
  - do: x > [[ln 20|ln 5]] ≈ [[2.9957323|1.6094379]] ≈ 1.861.
    because: ln 5 is positive because 5 is above 1, so dividing by it keeps the direction.
  a: x > [[ln 20|ln 5]] ≈ 1.861
  check: 'At x = [[ln 20|ln 5]], 5^{x} = e^{x · ln 5} = e^{ln 20} = 20, so the sides are equal there. 5^{x} increases as x increases, so it is above 20 exactly for larger x: 5^{1.9} ≈ 21.28 is above 20 and 5^{1.8} ≈ 18.12 is not.'
  id: college-algebra/exponential-and-logarithmic-inequalities/exponential-inequalities-with-logarithms/ladder/rung-1-take-ln
- title: 'Rung 2: isolate, then take ln'
  q: Solve 3e^{0.2t} ≥ 12. Give the boundary to two decimal places.
  steps:
  - do: e^{0.2t} ≥ 4.
    because: Dividing both sides by the positive number 3 keeps the direction.
  - do: "0.2t ≥ ln 4."
    because: Both sides are positive, so taking ln keeps the order, and ln (e^{0.2t}) = 0.2t.
  - do: t ≥ [[ln 4|0.2]] ≈ [[1.3862944|0.2]] ≈ 6.93.
    because: Dividing both sides by the positive number 0.2 keeps the direction.
  a: t ≥ [[ln 4|0.2]] ≈ 6.93
  check: 'At t = [[ln 4|0.2]], 3e^{0.2t} = 3e^{ln 4} = 3 · 4 = 12, so the sides are equal there. 3e^{0.2t} increases as t increases, so it is at least 12 exactly from that value on: t = 7 gives about 12.17 and t = 6 gives about 9.96.'
  id: college-algebra/exponential-and-logarithmic-inequalities/exponential-inequalities-with-logarithms/ladder/rung-2-isolate-then-take-ln
- title: 'Rung 3: a base below 1'
  q: Solve 0.8^{t} < 0.5. Give the boundary to three decimal places.
  steps:
  - do: t · ln 0.8 < ln 0.5.
    because: Both sides are positive, so taking ln keeps the order, and the power rule brings t down.
  - do: t > [[ln 0.5|ln 0.8]] ≈ [[−0.6931472|−0.2231436]] ≈ 3.106.
    because: ln 0.8 is negative because 0.8 is below 1, so dividing both sides by it reverses the direction.
  a: t > [[ln 0.5|ln 0.8]] ≈ 3.106
  check: 'At t = [[ln 0.5|ln 0.8]], 0.8^{t} = e^{t · ln 0.8} = e^{ln 0.5} = 0.5, so the sides are equal there. 0.8^{t} decreases as t increases, so it is below 0.5 exactly for larger t: 0.8⁴ = 0.4096 is below 0.5 and 0.8³ = 0.512 is not.'
  id: college-algebra/exponential-and-logarithmic-inequalities/exponential-inequalities-with-logarithms/ladder/rung-3-a-base-below-1
- title: 'Rung 4: decided by the sign'
  q: Solve 2^{x} + 5 > 1.
  steps:
  - do: "2^{x} > −4."
    because: Subtracting 5 from both sides keeps the direction and leaves the power alone.
  - do: Every real number is a solution.
    because: "2^{x} is positive for every real x, and every positive number is greater than −4."
  a: every real number
  check: "2^{x} + 5 is more than 5 for every real x, because 2^{x} is positive, and a number above 5 is above 1. For instance, x = −10 gives [[1|1,024]] + 5, which is above 1."
  id: college-algebra/exponential-and-logarithmic-inequalities/exponential-inequalities-with-logarithms/ladder/rung-4-decided-by-the-sign
```

## Flash cards

```quarry-flash
- q: Is ln 0.6 positive or negative?
  a: Negative, because 0.6 is between 0 and 1.
  id: college-algebra/exponential-and-logarithmic-inequalities/exponential-inequalities-with-logarithms/flash/is-ln-0-6-positive-or-negative
- q: Solve e^{x} < 5.
  a: x < ln 5 ≈ 1.609.
  id: college-algebra/exponential-and-logarithmic-inequalities/exponential-inequalities-with-logarithms/flash/solve-e-x-5
- q: Solve 3^{x} > −1.
  a: 'Every real number: 3^{x} is always positive.'
  id: college-algebra/exponential-and-logarithmic-inequalities/exponential-inequalities-with-logarithms/flash/solve-3-x-1
```
