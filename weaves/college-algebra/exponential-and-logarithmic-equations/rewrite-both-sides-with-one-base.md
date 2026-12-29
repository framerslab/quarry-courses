---
id: "18f02569-eb92-5994-9c5d-2fae24a8f9bf"
slug: rewrite-both-sides-with-one-base
title: Rewrite both sides with one base
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/exponential-and-logarithmic-equations/rewrite-both-sides-with-one-base
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Rewrite both sides with one base

## In plain words

Some exponential equations can be solved by writing both sides as powers of the same base. In 2^{x + 1} = 32, the right side is 2⁵, so 2^{x + 1} = 2⁵, and the exponents must be equal: x + 1 = 5, so x = 4. It works because an exponential function b^{x} with a positive base other than 1 never takes the same value twice, like a staircase that only climbs: two steps at the same height must be the same step.

## Picture

```quarry-visual
kind: graph
params:
  fn: exp
  base: 2
  xr:
  - -1
  - 6
  yr:
  - -2
  - 40
  points:
  - - 5
    - 32
    - (5, 32)
  hlines:
  - 32
caption: y = 2^{x} meets y = 32 only at x = 5, so 2^{u} = 32 has the one solution u = 5; in 2^{x + 1} = 32 that means x + 1 = 5.
```

![The graph of y = 2^x for x from −1 to 6.](./assets/diagrams/rewrite-both-sides-with-one-base-picture-1.svg)

## Why it works

For a base b > 0 with b ≠ 1, the function b^{x} is one-to-one: it rises everywhere when b > 1 and falls everywhere when 0 < b < 1, so two equal powers of b must have equal exponents. That turns b^{u} = b^{v} into u = v, an equation without exponents.

## The rule

For b > 0 and b ≠ 1: b^{u} = b^{v} exactly when u = v.

## How to do it

1. Write each side as a power of one base, using (b^{m})^{n} = b^{mn}.
2. Set the exponents equal.
3. Solve the resulting equation.
4. Check by putting the answer back into the original equation.

## Worked example

```quarry-example
title: Powers of 2
q: 'Solve 4^{x} = 8^{x − 1}. In plain words: write 4 and 8 as powers of 2, then compare exponents.'
steps:
- do: "4^{x} = (2²)^{x} = 2^{2x} and 8^{x − 1} = (2³)^{x − 1} = 2^{3x − 3}."
  because: A power of a power multiplies the exponents.
- do: "2x = 3x − 3."
  because: Equal powers of 2 have equal exponents.
- do: x = 3.
  because: Subtract 2x from both sides and add 3.
a: x = 3
check: "4³ = 64 and 8^{3 − 1} = 8² = 64: both sides are 64."
id: college-algebra/exponential-and-logarithmic-equations/rewrite-both-sides-with-one-base/example
```

## The trap

Setting the bases equal, or comparing exponents of different bases. 4^{x} = 8^{x − 1} does not give x = x − 1; rewrite both sides with base 2 first.

## Other ways to see it

```quarry-ways
- label: With small numbers
  text: "9^{x} = 27: both are powers of 3, 9 = 3² and 27 = 3³. So 3^{2x} = 3³, 2x = 3 and x = [[3|2]]."
  visual:
    kind: note
    params:
      lines:
      - "9^{x} = (3²)^{x} = 3^{2x}"
      - "27 = 3³"
      - "2x = 3, so x = [[3|2]]"
    caption: One base on both sides
- label: As a picture
  text: 'The curve y = 2^{x} meets the level line y = 32 once, at x = 5: an exponential function with a base other than 1 takes each positive value exactly once.'
  visual:
    kind: graph
    params:
      fn: exp
      base: 2
      xr:
      - -1
      - 6
      yr:
      - -2
      - 40
      points:
      - - 5
        - 32
        - (5, 32)
      hlines:
      - 32
    caption: y = 2^{x} reaches 32 at exactly one input, x = 5.
```

## Common mistakes

```quarry-counter
- wrong: From 4^{x} = 8^{x − 1}, x = x − 1.
  why: The bases 4 and 8 differ, so the exponents need not match.
  right: "2^{2x} = 2^{3x − 3}, so x = 3."
- wrong: (2³)^{x − 1} = 2^{3x − 1}.
  why: The 3 multiplies the whole exponent x − 1.
  right: "2^{3(x − 1)} = 2^{3x − 3}."
```

## Tips

- Same base, then compare exponents.
- (b^{m})^{n} = b^{mn}.
- Check in the original equation.

## Reminders

```quarry-remind
- skill: Power of a power
  text: 'For a positive base b, (b^{m})^{n} = b^{mn}: (2³)^{2} = 2⁶ = 64.'
- skill: Negative exponents
  text: 'For b > 0, b^{−n} = [[1|b^{n}]]: 5^{−2} = [[1|25]].'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: a whole-number power'
  q: Solve 3^{x} = 81.
  steps:
  - do: "81 = 3⁴."
    because: "3 · 3 · 3 · 3 = 81."
  - do: x = 4.
    because: Equal powers of 3 have equal exponents.
  a: x = 4
  check: "3⁴ = 81."
  id: college-algebra/exponential-and-logarithmic-equations/rewrite-both-sides-with-one-base/ladder/rung-1-a-whole-number-power
- title: 'Rung 2: a shifted exponent'
  q: Solve 2^{x + 1} = 32.
  steps:
  - do: "32 = 2⁵, so 2^{x + 1} = 2⁵."
    because: Write 32 as a power of 2.
  - do: x + 1 = 5, so x = 4.
    because: Set the exponents equal.
  a: x = 4
  check: "2^{4 + 1} = 2⁵ = 32."
  id: college-algebra/exponential-and-logarithmic-equations/rewrite-both-sides-with-one-base/ladder/rung-2-a-shifted-exponent
- title: 'Rung 3: a fraction'
  q: Solve 5^{x} = [[1|25]].
  steps:
  - do: '[[1|25]] = 5^{−2}.'
    because: A negative exponent means one over the power.
  - do: x = −2.
    because: Set the exponents equal.
  a: x = −2
  check: "5^{−2} = [[1|5²]] = [[1|25]]."
  id: college-algebra/exponential-and-logarithmic-equations/rewrite-both-sides-with-one-base/ladder/rung-3-a-fraction
- title: 'Rung 4: two different bases'
  q: Solve 9^{x} = 27.
  steps:
  - do: "9^{x} = 3^{2x} and 27 = 3³."
    because: Both are powers of 3.
  - do: "2x = 3, so x = [[3|2]]."
    because: Set the exponents equal and divide by 2.
  a: x = [[3|2]]
  check: "9^{[[3|2]]} = (√{9})³ = 3³ = 27."
  id: college-algebra/exponential-and-logarithmic-equations/rewrite-both-sides-with-one-base/ladder/rung-4-two-different-bases
```

## Flash cards

```quarry-flash
- q: Solve 2^{x} = 16.
  a: x = 4, because 16 = 2⁴.
  id: college-algebra/exponential-and-logarithmic-equations/rewrite-both-sides-with-one-base/flash/solve-2-x-16
- q: Why may we set the exponents equal in 3^{u} = 3^{v}?
  a: "3^{x} takes each value only once, so equal powers of 3 have equal exponents."
  id: college-algebra/exponential-and-logarithmic-equations/rewrite-both-sides-with-one-base/flash/why-may-we-set-the-exponents
```
