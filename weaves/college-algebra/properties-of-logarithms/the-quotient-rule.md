---
id: "5e236fdd-3673-5e5c-81d3-2fc82d9881d6"
slug: the-quotient-rule
title: The quotient rule
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/properties-of-logarithms/the-quotient-rule
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# The quotient rule

## In plain words

Dividing powers of one base subtracts their exponents: 2⁷ ÷ 2³ = 2⁴. So the logarithm of a quotient is the logarithm of the top minus the logarithm of the bottom: log_{2} ([[128|8]]) = log_{2} 128 − log_{2} 8 = 7 − 3 = 4. It is like counting floors in a building: going from floor 3 to floor 7 is 7 − 3 = 4 floors up. Both the top and the bottom must be positive.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - M = b^{m} and N = b^{n}
  - '[[M|N]] = b^{m − n}'
  - log_{b} ([[M|N]]) = log_{b} M − log_{b} N
caption: The quotient rule comes from subtracting exponents.
```

## Why it works

Dividing powers of one base subtracts exponents, and a logarithm reads off the exponent. The order matters: the logarithm of the top comes first, and the logarithm of the bottom is subtracted from it.

## The rule

For b > 0, b ≠ 1, M > 0 and N > 0: log_{b} ([[M|N]]) = log_{b} M − log_{b} N.

## How to do it

1. Check that the base is positive and not 1, and that the top and the bottom are positive.
2. To expand, write the logarithm of the top minus the logarithm of the bottom.
3. To combine a difference of logarithms with one base, write the logarithm of the quotient, the first input over the second.
4. Evaluate any logarithm whose input is a power of the base.

## Worked example

```quarry-example
title: Expand a quotient
q: 'Expand log_{4} ([[x|64]]) for x > 0. In plain words: split the quotient into a difference of two logarithms.'
steps:
- do: log_{4} ([[x|64]]) = log_{4} x − log_{4} 64.
  because: 'The quotient rule: top minus bottom.'
- do: "64 = 4³, so log_{4} 64 = 3."
  because: Write 64 as a power of 4.
- do: log_{4} ([[x|64]]) = log_{4} x − 3.
  because: Put the parts together.
a: log_{4} x − 3
check: 'At x = 256: log_{4} ([[256|64]]) = log_{4} 4 = 1, and log_{4} 256 − 3 = 4 − 3 = 1, because 4⁴ = 256.'
id: college-algebra/properties-of-logarithms/the-quotient-rule/example
```

## The trap

Dividing the logarithms instead of the inputs. log_{b} M ÷ log_{b} N is not, in general, log_{b} ([[M|N]]): the quotient rule turns a quotient of inputs into a difference of logarithms.

## Other ways to see it

```quarry-ways
- label: With small numbers
  text: log_{5} ([[625|25]]) = log_{5} 25 = 2, and log_{5} 625 − log_{5} 25 = 4 − 2 = 2. log 1,000 − log 10 = 3 − 1 = 2 = log 100.
  visual:
    kind: note
    params:
      lines:
      - log_{5} 625 = 4 and log_{5} 25 = 2
      - '[[625|25]] = 25 = 5²'
      - log_{5} 25 = 4 − 2 = 2
    caption: Dividing the inputs subtracts the logarithms.
- label: Why it must be true
  text: Let m = log_{b} M and n = log_{b} N, so M = b^{m} and N = b^{n}. Then [[M|N]] = [[b^{m}|b^{n}]] = b^{m − n}, so log_{b} ([[M|N]]) = m − n = log_{b} M − log_{b} N.
- label: From the product rule
  text: '[[M|N]] times N is M, so log_{b} ([[M|N]]) + log_{b} N = log_{b} M by the product rule. Subtract log_{b} N from both sides to get the quotient rule.'
```

## Common mistakes

```quarry-counter
- wrong: log_{2} 8 ÷ log_{2} 4 = log_{2} ([[8|4]]).
  why: log_{2} 8 ÷ log_{2} 4 = 3 ÷ 2 = 1.5, but log_{2} 2 = 1.
  right: log_{2} ([[8|4]]) = log_{2} 8 − log_{2} 4 = 3 − 2 = 1.
- wrong: log (1,000 − 100) = log 1,000 − log 100 = 1.
  why: "1,000 − 100 = 900, and log 900 ≈ 2.9542."
  right: log ([[1,000|100]]) = log 1,000 − log 100 = 1.
```

## Tips

- Quotient inside, difference outside.
- Top first, minus the bottom.
- Top and bottom must be positive.

## Reminders

```quarry-remind
- skill: Dividing powers
  text: 'With one positive base b and real exponents, exponents subtract: [[b^{m}|b^{n}]] = b^{m − n}, so [[3⁶|3²]] = 3⁴.'
- skill: Factoring a difference of squares
  text: a² − c² = (a − c)(a + c), so x² − 25 = (x − 5)(x + 5).
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: combine and evaluate'
  q: Find log_{3} 162 − log_{3} 2.
  steps:
  - do: log_{3} 162 − log_{3} 2 = log_{3} ([[162|2]]) = log_{3} 81.
    because: A difference of logarithms with one base is the logarithm of the quotient.
  - do: "81 = 3⁴, so log_{3} 81 = 4."
    because: Write 81 as a power of 3.
  a: "4"
  check: "3⁴ = 81 and 81 · 2 = 162."
  id: college-algebra/properties-of-logarithms/the-quotient-rule/ladder/rung-1-combine-and-evaluate
- title: 'Rung 2: expand with the natural logarithm'
  q: Expand ln ([[e⁵|y]]) for y > 0.
  steps:
  - do: ln ([[e⁵|y]]) = ln e⁵ − ln y.
    because: The quotient rule.
  - do: ln e⁵ = 5.
    because: The natural logarithm undoes a power of e.
  a: "5 − ln y"
  check: 'At y = e²: ln ([[e⁵|e²]]) = ln e³ = 3, and 5 − ln e² = 5 − 2 = 3.'
  id: college-algebra/properties-of-logarithms/the-quotient-rule/ladder/rung-2-expand-with-the-natural-logarithm
- title: 'Rung 3: build a value from known values'
  q: Use log_{7} 2 ≈ 0.3562 and log_{7} 3 ≈ 0.5646 to estimate log_{7} 1.5.
  steps:
  - do: "1.5 = [[3|2]]."
    because: Write 1.5 as a quotient of the inputs you know.
  - do: log_{7} 1.5 = log_{7} 3 − log_{7} 2 ≈ 0.5646 − 0.3562.
    because: The quotient rule, top minus bottom.
  - do: log_{7} 1.5 ≈ 0.2084.
    because: Subtract.
  a: about 0.2084
  check: "7^{0.2084} ≈ 1.500: the rounded answer raised as a power of 7 gives back 1.5 to three decimals."
  id: college-algebra/properties-of-logarithms/the-quotient-rule/ladder/rung-3-build-a-value-from-known-values
- title: 'Rung 4: combine and simplify'
  q: Write log_{2} (x² − 9) − log_{2} (x + 3) as one logarithm in simplest form, for x > 3.
  steps:
  - do: For x > 3, both x² − 9 and x + 3 are positive.
    because: The quotient rule needs positive inputs.
  - do: log_{2} (x² − 9) − log_{2} (x + 3) = log_{2} ([[x² − 9|x + 3]]).
    because: A difference of logarithms is the logarithm of the quotient.
  - do: x² − 9 = (x − 3)(x + 3), so [[x² − 9|x + 3]] = x − 3.
    because: Factor the top and cancel x + 3, which is not 0 for x > 3.
  a: log_{2} (x − 3)
  check: 'At x = 5: log_{2} 16 − log_{2} 8 = 4 − 3 = 1, and log_{2} (5 − 3) = log_{2} 2 = 1.'
  id: college-algebra/properties-of-logarithms/the-quotient-rule/ladder/rung-4-combine-and-simplify
```

## Flash cards

```quarry-flash
- q: State the quotient rule for logarithms.
  a: log_{b} ([[M|N]]) = log_{b} M − log_{b} N, for b > 0, b ≠ 1, M > 0 and N > 0.
  id: college-algebra/properties-of-logarithms/the-quotient-rule/flash/state-the-quotient-rule-for-logarithms
- q: Combine log_{6} 72 − log_{6} 2.
  a: log_{6} 36 = 2.
  id: college-algebra/properties-of-logarithms/the-quotient-rule/flash/combine-log-6-72-log-6-2
- q: Is log_{3} 9 ÷ log_{3} 3 the same as log_{3} ([[9|3]])?
  a: 'No: 2 ÷ 1 = 2, while log_{3} 3 = 1.'
  id: college-algebra/properties-of-logarithms/the-quotient-rule/flash/is-log-3-9-log-3-3
```
