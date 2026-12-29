---
id: "790c0fd8-c9a3-55a6-8799-c9fc696b4223"
slug: take-a-logarithm-of-both-sides
title: Take a logarithm of both sides
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/exponential-and-logarithmic-equations/take-a-logarithm-of-both-sides
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Take a logarithm of both sides

## In plain words

When the other side is not a power of the base you can recognize, as in 2^{x} = 40, where 40 is not a whole-number power of 2, take a logarithm of both sides. The rule log(b^{x}) = x · log b brings the exponent down, so x · log 2 = log 40 and x = [[log 40|log 2]] ≈ 5.32. Any allowed base (positive and not 1) works if you use it on both sides; the common logarithm and the natural logarithm are on the calculator. It is like using a measuring tape to read off a height you could not guess: the logarithm reads the exponent off the number.

## Picture

```quarry-visual
kind: fntable
params:
  in: x
  out: "2^x"
  x:
  - 4
  - 5
  - 6
  - 7
  "y":
  - 16
  - 32
  - 64
  - 128
caption: "2^{x} = 40: the answer lies between 5 and 6, and the logarithm gives about 5.3219."
```

![A table of the inputs x and the outputs 2^x: 4 gives 16, 5 gives 32, 6 gives 64 and 7 gives 128.](./assets/diagrams/take-a-logarithm-of-both-sides-picture-1.svg)

## Why it works

Equal positive numbers have equal logarithms, because a logarithm gives each positive input one value. So from b^{x} = c with c > 0, log(b^{x}) = log c, and the rule log(b^{x}) = x · log b, which follows from b = 10^{log b}, gives x · log b = log c. For b > 0 and b ≠ 1, log b ≠ 0, so dividing gives x = [[log c|log b]].

## The rule

For b > 0, b ≠ 1 and c > 0: b^{x} = c exactly when x = [[log c|log b]] = [[ln c|ln b]]. An equation b^{x} = c with c ≤ 0 has no real solution.

## How to do it

1. Isolate the power: get b^{(...)} alone on one side.
2. Check that the other side, a number, is positive; if it is 0 or negative, there is no real solution.
3. Take log or ln of both sides and bring the exponent down: log(b^{u}) = u · log b.
4. Solve for x, then round only at the end and check in the original equation.

## Worked example

```quarry-example
title: Isolate, then take logarithms
q: 'Solve 3 · 2^{x} = 60, exact and to four decimal places. In plain words: get the power alone, then take a logarithm.'
steps:
- do: "2^{x} = 20."
  because: Divide both sides by 3 to isolate the power.
- do: x · ln 2 = ln 20.
  because: Take ln of both sides; ln(2^{x}) = x · ln 2.
- do: x = [[ln 20|ln 2]] ≈ [[2.9957323|0.6931472]] ≈ 4.3219.
  because: Divide by ln 2, which is not 0.
a: x = [[ln 20|ln 2]] ≈ 4.3219
check: "2^{4.3219281} ≈ 20.0000, and 3 · 20 = 60."
id: college-algebra/exponential-and-logarithmic-equations/take-a-logarithm-of-both-sides/example
```

## The trap

Treating 3 · 2^{x} as 6^{x}. In 3 · 2^{x} = 60, ln(3 · 2^{x}) is not x · ln 6; dividing by 3 first leaves a single power, which a logarithm brings down cleanly.

## Other ways to see it

```quarry-ways
- label: With small numbers
  text: "2^{x} = 40 lies between 2⁵ = 32 and 2⁶ = 64, so x is between 5 and 6. The logarithm pins it down: x = [[ln 40|ln 2]] ≈ 5.3219."
  visual:
    kind: fntable
    params:
      in: x
      out: "2^x"
      x:
      - 4
      - 5
      - 6
      - 7
      "y":
      - 16
      - 32
      - 64
      - 128
    caption: "40 lies between 2⁵ = 32 and 2⁶ = 64, so x lies between 5 and 6."
- label: Why the rule holds
  text: For b > 0, write b = 10^{log b}. Then b^{x} = (10^{log b})^{x} = 10^{x · log b}, so log(b^{x}) = x · log b. The same steps with e give ln(b^{x}) = x · ln b.
- label: With base e
  text: 'e^{2x} = 50: take ln of both sides. ln(e^{2x}) = 2x, so 2x = ln 50 and x = [[ln 50|2]] ≈ 1.9560.'
```

## Common mistakes

```quarry-counter
- wrong: "3 · 2^{x} = 60, so x · ln 6 = ln 60."
  why: "3 · 2^{x} is not 6^{x}: at x = 2 it is 12, while 6² = 36."
  right: "2^{x} = 20, so x = [[ln 20|ln 2]] ≈ 4.3219."
- wrong: '[[ln 20|ln 2]] = ln 10.'
  why: 'A quotient of logarithms is not the logarithm of a quotient: [[ln 20|ln 2]] ≈ 4.32 while ln 10 ≈ 2.30.'
  right: Keep [[ln 20|ln 2]] and divide the two numbers.
```

## Tips

- Isolate the power first.
- log(b^{x}) = x · log b.
- Round only at the end.

## Reminders

```quarry-remind
- skill: Natural logarithm
  text: ln x = log_{e} x for x > 0, and ln(e^{u}) = u.
- skill: Exponents and positivity
  text: For b > 0, b^{x} > 0 for every real x.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: one step'
  q: Solve 5^{x} = 12 to four decimal places.
  steps:
  - do: x · ln 5 = ln 12.
    because: Take ln of both sides.
  - do: x = [[ln 12|ln 5]] ≈ 1.5440.
    because: Divide by ln 5.
  a: x ≈ 1.5440
  check: "5^{1.5439593} ≈ 12.0000."
  id: college-algebra/exponential-and-logarithmic-equations/take-a-logarithm-of-both-sides/ladder/rung-1-one-step
- title: 'Rung 2: base e'
  q: Solve e^{2x} = 50 to four decimal places.
  steps:
  - do: "2x = ln 50."
    because: ln(e^{2x}) = 2x.
  - do: x = [[ln 50|2]] ≈ 1.9560.
    because: Divide by 2.
  a: x ≈ 1.9560
  check: e^{2 · 1.9560115} ≈ 50.000.
  id: college-algebra/exponential-and-logarithmic-equations/take-a-logarithm-of-both-sides/ladder/rung-2-base-e
- title: 'Rung 3: a shifted exponent'
  q: Solve 7^{x − 1} = 20 to four decimal places.
  steps:
  - do: (x − 1) · ln 7 = ln 20.
    because: Take ln of both sides; the whole exponent comes down.
  - do: x − 1 = [[ln 20|ln 7]] ≈ 1.5395, so x ≈ 2.5395.
    because: Divide by ln 7, then add 1.
  a: x ≈ 2.5395
  check: "7^{2.5395018 − 1} = 7^{1.5395018} ≈ 20.000."
  id: college-algebra/exponential-and-logarithmic-equations/take-a-logarithm-of-both-sides/ladder/rung-3-a-shifted-exponent
- title: 'Rung 4: no solution'
  q: Solve 2^{x} = −8.
  steps:
  - do: "2^{x} is positive for every real x."
    because: A positive base to any real power is positive.
  - do: No real x gives −8.
    because: A positive number never equals −8.
  a: No real solution
  check: "2^{x} > 0 for every real x, so 2^{x} = −8 never holds; ln(−8) has no real value either."
  id: college-algebra/exponential-and-logarithmic-equations/take-a-logarithm-of-both-sides/ladder/rung-4-no-solution
```

## Flash cards

```quarry-flash
- q: Solve 10^{x} = 0.03 to four decimal places.
  a: x = log 0.03 ≈ −1.5229.
  id: college-algebra/exponential-and-logarithmic-equations/take-a-logarithm-of-both-sides/flash/solve-10-x-0-03-to-four
- q: What does log(b^{x}) equal for b > 0?
  a: x · log b.
  id: college-algebra/exponential-and-logarithmic-equations/take-a-logarithm-of-both-sides/flash/what-does-log-b-x-equal-for-b
- q: How many real solutions has 3^{x} = 0?
  a: 'None: 3^{x} is positive for every real x.'
  id: college-algebra/exponential-and-logarithmic-equations/take-a-logarithm-of-both-sides/flash/how-many-real-solutions-has-3-x
```
