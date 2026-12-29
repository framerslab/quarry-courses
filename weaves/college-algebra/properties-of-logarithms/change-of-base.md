---
id: "8ada577f-f77e-5cab-881b-5b532bb495ed"
slug: change-of-base
title: Change of base
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/properties-of-logarithms/change-of-base
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Change of base

## In plain words

Many calculators have keys for only two bases: LOG for base 10 and LN for base e. To find a logarithm in a base that has no key of its own, divide: log_{b} x = [[log x|log b]] = [[ln x|ln b]]. It is like converting a distance in miles to kilometers with one fixed factor: every logarithm in base b is a logarithm in base 10 times the same number, [[1|log b]]. The base b is positive and not 1, so log b is not 0, and the input x is positive.

## Picture

```quarry-visual
kind: fntable
params:
  in: b
  out: log_b 50
  x:
  - 2
  - 3
  - 5
  - 6
  - 10
  "y":
  - 5.6439
  - 3.5609
  - 2.4307
  - 2.1833
  - 1.699
caption: log_{b} 50 for several bases b, each found as [[ln 50|ln b]].
```

![A table of the inputs b and the outputs log_b 50: 2 gives 5.6439, 3 gives 3.5609, 5 gives 2.4307, 6 gives 2.1833 and 10 gives 1.699.](./assets/diagrams/change-of-base-picture-1.svg)

## Why it works

Taking a logarithm of both sides of b^{y} = x and bringing y down with the power rule leaves y times a fixed number, log b, equal to log x. Dividing by that fixed number gives log_{b} x. The division is allowed because b ≠ 1 makes log b nonzero.

## The rule

For a > 0, a ≠ 1, b > 0, b ≠ 1 and x > 0: log_{b} x = [[log_{a} x|log_{a} b]]; in particular log_{b} x = [[log x|log b]] = [[ln x|ln b]].

## How to do it

1. Write the logarithm of the input over the logarithm of the base, both in base 10 or both in base e.
2. Compute both with the LOG key or both with the LN key, and divide.
3. Round only at the end.
4. Check by raising the base to the answer: b^{answer} should give back the input, approximately.

## Worked example

```quarry-example
title: A base with no key of its own
q: 'Find log_{6} 50 to four decimal places. In plain words: 6 to what power is 50? Divide two natural logarithms.'
steps:
- do: log_{6} 50 = [[ln 50|ln 6]].
  because: Change of base to base e.
- do: ln 50 ≈ 3.912023 and ln 6 ≈ 1.791759, shown rounded.
  because: The LN key; the calculator keeps the full values for the division.
- do: '[[ln 50|ln 6]] ≈ 2.1833416, so log_{6} 50 ≈ 2.1833.'
  because: Divide the full values, then round at the end.
a: about 2.1833
check: "6^{2.183342} ≈ 50.0000, and the answer lies between 2 and 3 because 6² = 36 < 50 < 216 = 6³."
id: college-algebra/properties-of-logarithms/change-of-base/example
```

## The trap

Turning the quotient of logarithms into the logarithm of a quotient. [[log x|log b]] is log_{b} x, which in general is not log ([[x|b]]).

## Other ways to see it

```quarry-ways
- label: With small numbers
  text: log_{2} 8 = 3. By change of base, [[log 8|log 2]] = 3 and [[ln 8|ln 2]] = 3 exactly, because 8 = 2³ makes the top three times the bottom. With rounded values, [[0.90309|0.30103]] ≈ 3 and [[2.07944|0.69315]] ≈ 3. Either base gives the same answer.
  visual:
    kind: note
    params:
      lines:
      - log_{2} 8 = 3
      - '[[log 8|log 2]] = 3, and [[0.90309|0.30103]] ≈ 3'
      - '[[ln 8|ln 2]] = 3, and [[2.07944|0.69315]] ≈ 3'
    caption: Either calculator key gives the same quotient.
- label: Why it must be true
  text: 'Let y = log_{b} x, so b^{y} = x. Take the common logarithm of both sides: log (b^{y}) = log x. The power rule gives y log b = log x. Since b ≠ 1, log b ≠ 0, so y = [[log x|log b]]. The same steps with ln, or with any allowed base a, give [[ln x|ln b]] and [[log_{a} x|log_{a} b]].'
- label: As a graph
  text: y = log_{2} x is the graph of y = log x stretched up by the factor [[1|log 2]] ≈ 3.32. In general y = log_{b} x is y = log_{a} x times the constant [[1|log_{a} b]], so every logarithmic function is a vertical stretch or shrink of every other one; the constant is negative, which adds a reflection, exactly when one base is between 0 and 1 and the other is greater than 1.
  visual:
    kind: graph
    params:
      fn: log
      base: 2
      xr:
      - -1
      - 10
      yr:
      - -3
      - 4
      compare:
        fn: log
        base: 10
    caption: y = log_{2} x (solid) is y = log x (dashed) stretched by about 3.32; both pass (1, 0).
```

## Common mistakes

```quarry-counter
- wrong: log_{2} 8 = log ([[8|2]]) = log 4.
  why: log 4 ≈ 0.6021, but log_{2} 8 = 3.
  right: log_{2} 8 = [[log 8|log 2]] = 3.
- wrong: log_{2} 8 = [[log 2|log 8]].
  why: '[[log 2|log 8]] = [[1|3]], which is log_{8} 2: the base went on top.'
  right: 'The input''s logarithm goes on top: log_{2} 8 = [[log 8|log 2]] = 3.'
```

## Tips

- Input on top, base on the bottom.
- Same key for top and bottom.
- Round only at the end.

## Reminders

```quarry-remind
- skill: The calculator keys
  text: 'LOG gives the base-10 logarithm and LN the base-e logarithm: log 100 = 2 and ln e = 1.'
- skill: The power rule
  text: log (b^{y}) = y log b for b > 0.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: write the quotient'
  q: Write log_{7} 12 as a quotient of common logarithms.
  steps:
  - do: The input is 12 and the base is 7.
    because: Naming them first puts the right number on top.
  - do: log_{7} 12 = [[log 12|log 7]].
    because: The logarithm of the input over the logarithm of the base.
  a: '[[log 12|log 7]]'
  check: '[[log 12|log 7]] ≈ [[1.07918|0.84510]] ≈ 1.2770, and 7^{1.2770} ≈ 12.000.'
  id: college-algebra/properties-of-logarithms/change-of-base/ladder/rung-1-write-the-quotient
- title: 'Rung 2: a value with the LOG key'
  q: Find log_{4} 100 to four decimal places.
  steps:
  - do: log_{4} 100 = [[log 100|log 4]] = [[2|log 4]].
    because: Change of base; log 100 = 2.
  - do: log 4 ≈ 0.6020600 (shown rounded), so [[2|log 4]] ≈ 3.3219281.
    because: Divide using the calculator's full value of log 4.
  - do: log_{4} 100 ≈ 3.3219.
    because: Round at the end.
  a: about 3.3219
  check: "4³ = 64 < 100 < 256 = 4⁴, so the answer lies between 3 and 4, and 4^{3.321928} ≈ 100.000."
  id: college-algebra/properties-of-logarithms/change-of-base/ladder/rung-2-a-value-with-the-log-key
- title: 'Rung 3: a base between 0 and 1'
  q: Find log_{0.5} 10 to four decimal places.
  steps:
  - do: log_{0.5} 10 = [[ln 10|ln 0.5]].
    because: Change of base to base e.
  - do: ln 10 ≈ 2.3025851 and ln 0.5 ≈ −0.6931472, shown rounded.
    because: ln 0.5 is negative because 0.5 < 1; the calculator keeps the full values.
  - do: '[[ln 10|ln 0.5]] ≈ −3.3219281, so log_{0.5} 10 ≈ −3.3219.'
    because: Divide the full values, then round at the end.
  a: about −3.3219
  check: "0.5^{−3.321928} = 2^{3.321928} ≈ 10.000: a negative power of 0.5 is a positive power of 2."
  id: college-algebra/properties-of-logarithms/change-of-base/ladder/rung-3-a-base-between-0-and-1
- title: 'Rung 4: a product of logarithms in two bases'
  q: Find log_{2} 5 · log_{5} 32 without a calculator.
  steps:
  - do: log_{2} 5 = [[ln 5|ln 2]] and log_{5} 32 = [[ln 32|ln 5]].
    because: Change of base on each factor.
  - do: '[[ln 5|ln 2]] · [[ln 32|ln 5]] = [[ln 32|ln 2]].'
    because: ln 5 cancels; it is not 0.
  - do: '[[ln 32|ln 2]] = log_{2} 32 = 5.'
    because: Change of base read backward; 2⁵ = 32.
  a: "5"
  check: log_{2} 5 ≈ 2.321928 and log_{5} 32 ≈ 2.153383, and 2.321928 · 2.153383 ≈ 5.000000.
  id: college-algebra/properties-of-logarithms/change-of-base/ladder/rung-4-a-product-of-logarithms-in-two-bases
```

## Flash cards

```quarry-flash
- q: State the change-of-base formula with natural logarithms.
  a: log_{b} x = [[ln x|ln b]], for b > 0, b ≠ 1 and x > 0.
  id: college-algebra/properties-of-logarithms/change-of-base/flash/state-the-change-of-base-formula-with-natural
- q: Write log_{9} 40 as a quotient of common logarithms.
  a: '[[log 40|log 9]].'
  id: college-algebra/properties-of-logarithms/change-of-base/flash/write-log-9-40-as-a-quotient
- q: Between which two whole numbers does log_{3} 50 lie, and what is it to four decimals?
  a: Between 3 and 4, since 27 < 50 < 81; [[ln 50|ln 3]] ≈ 3.5609.
  id: college-algebra/properties-of-logarithms/change-of-base/flash/between-which-two-whole-numbers-does
```
