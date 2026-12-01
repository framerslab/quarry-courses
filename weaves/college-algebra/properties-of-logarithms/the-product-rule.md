---
id: "3132f080-a949-56d6-8967-f02ec58e98b0"
slug: the-product-rule
title: The product rule
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/properties-of-logarithms/the-product-rule
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# The product rule

## In plain words

Multiplying powers of one base adds their exponents: 2³ · 2⁴ = 2⁷. A logarithm is an exponent, so the logarithm of a product is the sum of the logarithms: log_{2} (8 · 16) = log_{2} 8 + log_{2} 16 = 3 + 4 = 7. Think of a pile of rice that doubles on each square of a board: a pile 8 times bigger is 3 doublings up, a pile 16 times bigger is 4 more, and a pile 128 times bigger is the 7 doublings together. The rule needs both factors positive, because a logarithm takes only positive inputs.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - M = b^{m} and N = b^{n}
  - MN = b^{m + n}
  - log_{b} (MN) = log_{b} M + log_{b} N
caption: The product rule comes from adding exponents.
```

## Why it works

Multiplying powers of one base adds exponents, and a logarithm reads off the exponent. So the logarithm of a product is the sum of the logarithms of its factors. Both factors must be positive: log_{b} M and log_{b} N have no real value unless M > 0 and N > 0.

## The rule

For b > 0, b ≠ 1, M > 0 and N > 0: log_{b} (MN) = log_{b} M + log_{b} N.

## How to do it

1. Check that the base is positive and not 1, and that each factor is positive.
2. To expand, write the logarithm of each factor and add them.
3. To combine a sum of logarithms with one base, write the logarithm of the product.
4. Evaluate any logarithm whose input is a power of the base.

## Worked example

```quarry-example
title: Expand a product
q: 'Expand log_{5} (125y) for y > 0. In plain words: split the product into a sum of two logarithms.'
steps:
- do: log_{5} (125y) = log_{5} 125 + log_{5} y.
  because: The product rule, with both factors positive.
- do: "125 = 5³, so log_{5} 125 = 3."
  because: Write 125 as a power of 5.
- do: log_{5} (125y) = 3 + log_{5} y.
  because: Put the two parts together.
a: "3 + log_{5} y"
check: 'At y = 5: log_{5} (125 · 5) = log_{5} 625 = 4, because 5⁴ = 625, and 3 + log_{5} 5 = 3 + 1 = 4.'
id: college-algebra/properties-of-logarithms/the-product-rule/example
```

## The trap

Splitting a sum. The product rule turns the logarithm of a product into a sum; it says nothing about the logarithm of a sum. There is no general rule that rewrites log_{b} (M + N) as log_{b} M + log_{b} N: the two agree only for special values, such as M = N = 2.

## Other ways to see it

```quarry-ways
- label: With small numbers
  text: log_{3} (9 · 27) = log_{3} 243 = 5, and log_{3} 9 + log_{3} 27 = 2 + 3 = 5. log 1,000 + log 100 = 3 + 2 = 5 = log 100,000. In each case multiplying the inputs adds the logarithms.
  visual:
    kind: note
    params:
      lines:
      - log_{3} 9 = 2 and log_{3} 27 = 3
      - "9 · 27 = 243 = 3⁵"
      - log_{3} 243 = 2 + 3 = 5
    caption: Multiplying the inputs adds the logarithms.
- label: Why it must be true
  text: Let m = log_{b} M and n = log_{b} N. Then M = b^{m} and N = b^{n}, so MN = b^{m} · b^{n} = b^{m + n}. The exponent that turns b into MN is m + n, so log_{b} (MN) = m + n = log_{b} M + log_{b} N.
- label: As a table
  text: 'Read a table of powers of 2 across: the products 2 · 4 = 8, 4 · 8 = 32 and 8 · 16 = 128 sit at exponents 1 + 2 = 3, 2 + 3 = 5 and 3 + 4 = 7.'
  visual:
    kind: fntable
    params:
      in: "n"
      out: "2^n"
      x:
      - 1
      - 2
      - 3
      - 4
      - 5
      - 6
      - 7
      "y":
      - 2
      - 4
      - 8
      - 16
      - 32
      - 64
      - 128
    caption: log_{2} of each output is the exponent above it; a product of two outputs sits at the sum of their exponents, when that sum is in the table.
```

## Common mistakes

```quarry-counter
- wrong: log_{2} (4 + 4) = log_{2} 4 + log_{2} 4 = 4.
  why: "4 + 4 = 8 and log_{2} 8 = 3, not 4."
  right: log_{2} (4 · 4) = log_{2} 4 + log_{2} 4 = 4, because 4 · 4 = 16 = 2⁴.
- wrong: log (2 · 5) = log 2 · log 5.
  why: log 10 = 1, but log 2 · log 5 ≈ 0.3010 · 0.6990 ≈ 0.2104.
  right: log (2 · 5) = log 2 + log 5 = 1.
```

## Tips

- Product inside, sum outside.
- One base for every logarithm in the rule.
- Each factor must be positive.

## Reminders

```quarry-remind
- skill: Multiplying powers
  text: 'With one positive base b and real exponents, exponents add: b^{m} · b^{n} = b^{m + n}, so 5² · 5³ = 5⁵.'
- skill: What a logarithm is
  text: log_{b} x = y means b^{y} = x, for b > 0, b ≠ 1 and x > 0.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: combine and evaluate'
  q: Find log_{6} 4 + log_{6} 9.
  steps:
  - do: log_{6} 4 + log_{6} 9 = log_{6} (4 · 9) = log_{6} 36.
    because: A sum of logarithms with one base is the logarithm of the product.
  - do: "36 = 6², so log_{6} 36 = 2."
    because: Write 36 as a power of 6.
  a: "2"
  check: "6² = 36 = 4 · 9."
  id: college-algebra/properties-of-logarithms/the-product-rule/ladder/rung-1-combine-and-evaluate
- title: 'Rung 2: expand'
  q: Expand log_{2} (16t) for t > 0.
  steps:
  - do: log_{2} (16t) = log_{2} 16 + log_{2} t.
    because: The product rule.
  - do: log_{2} 16 = 4, because 2⁴ = 16.
    because: Evaluate the logarithm of the power of the base.
  a: "4 + log_{2} t"
  check: 'At t = 2: log_{2} 32 = 5 and 4 + log_{2} 2 = 4 + 1 = 5.'
  id: college-algebra/properties-of-logarithms/the-product-rule/ladder/rung-2-expand
- title: 'Rung 3: build a value from known values'
  q: Use log_{7} 2 ≈ 0.3562 and log_{7} 3 ≈ 0.5646 to estimate log_{7} 6.
  steps:
  - do: "6 = 2 · 3."
    because: Write 6 as a product of the inputs you know.
  - do: log_{7} 6 = log_{7} 2 + log_{7} 3 ≈ 0.3562 + 0.5646.
    because: The product rule.
  - do: log_{7} 6 ≈ 0.9208.
    because: Add.
  a: about 0.9208
  check: "7^{0.9208} ≈ 6.000: the rounded answer raised as a power of 7 gives back 6 to three decimals."
  id: college-algebra/properties-of-logarithms/the-product-rule/ladder/rung-3-build-a-value-from-known-values
- title: 'Rung 4: combine expressions with a variable'
  q: Write log x + log (x + 3) as one logarithm, for x > 0.
  steps:
  - do: Both inputs are positive when x > 0.
    because: The product rule needs positive inputs.
  - do: log x + log (x + 3) = log (x(x + 3)).
    because: A sum of logarithms with one base is the logarithm of the product.
  - do: = log (x² + 3x).
    because: Multiply out the input.
  a: log (x² + 3x), for x > 0
  check: 'At x = 2: log 2 + log 5 = log 10 = 1, and log (4 + 6) = log 10 = 1.'
  id: college-algebra/properties-of-logarithms/the-product-rule/ladder/rung-4-combine-expressions-with-a-variable
```

## Flash cards

```quarry-flash
- q: State the product rule for logarithms.
  a: log_{b} (MN) = log_{b} M + log_{b} N, for b > 0, b ≠ 1, M > 0 and N > 0.
  id: college-algebra/properties-of-logarithms/the-product-rule/flash/state-the-product-rule-for-logarithms
- q: Combine log_{4} 2 + log_{4} 32.
  a: log_{4} 64 = 3, because 4³ = 64.
  id: college-algebra/properties-of-logarithms/the-product-rule/flash/combine-log-4-2-log-4-32
- q: Is log (3 + 7) equal to log 3 + log 7?
  a: 'No: log 10 = 1, while log 3 + log 7 = log 21 ≈ 1.3222.'
  id: college-algebra/properties-of-logarithms/the-product-rule/flash/is-log-3-7-equal
```
