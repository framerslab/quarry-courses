---
id: "0b67b700-1323-5bed-9867-b349701994df"
slug: overview
title: Properties of logarithms
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/properties-of-logarithms
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - the-product-rule
  - the-quotient-rule
  - the-power-rule
  - expanding-and-condensing
  - change-of-base
---

# Properties of logarithms

## The story

Three rules turn hard logarithms into easy ones. A logarithm is an exponent, and exponents add when powers multiply, subtract when powers divide and multiply when a power is raised to a power. This unit turns each of those facts into a rule for logarithms: the product rule, the quotient rule and the power rule. It then uses them together to expand and condense, with a check on where each expression is defined, and ends with change of base, the formula that finds a logarithm in any base with a calculator's LOG or LN key.

## In picture-book words

```quarry-eli5
text: |-
  A pile of grains that doubles on every square of a board. To make a pile 8 times bigger takes 3 doublings; to make it 4 times bigger takes 2. Make it 8 times bigger and then 4 times bigger again, and it is 32 times bigger after 3 + 2 = 5 doublings. Multiplying the sizes added the doublings. That is the **product rule**: the logarithm of a product is the sum of the logarithms.

  Dividing works the other way. A pile that is 32 times bigger, shrunk to a quarter, is 8 times bigger: 5 − 2 = 3 doublings. And making a pile 8 times bigger twice over is 3 + 3 = 2 · 3 doublings, which is the **power rule**.
visual:
  kind: fntable
  params:
    in: doublings
    out: size
    x:
    - 0
    - 1
    - 2
    - 3
    - 4
    - 5
    "y":
    - 1
    - 2
    - 4
    - 8
    - 16
    - 32
  caption: 'Doublings and sizes: multiplying sizes adds doublings (4 · 8 = 32 and 2 + 3 = 5).'
```

## The plan

```quarry-plan
know:
- 'Product rule: log_{b} (MN) = log_{b} M + log_{b} N.'
- 'Quotient rule: log_{b} ([[M|N]]) = log_{b} M − log_{b} N.'
- 'Power rule: log_{b} (M^{p}) = p · log_{b} M.'
- 'Change of base: log_{b} x = [[log x|log b]] = [[ln x|ln b]].'
- Every rule needs b > 0, b ≠ 1 and positive inputs.
rebuild:
- Each rule. Write M = b^{m} and N = b^{n}, then multiply, divide or raise to a power and read the exponent.
- Change of base. Take a logarithm of both sides of b^{y} = x and bring y down with the power rule.
sheet:
- log_{b} (MN) = log_{b} M + log_{b} N; log_{b} ([[M|N]]) = log_{b} M − log_{b} N; log_{b} (M^{p}) = p log_{b} M (b > 0, b ≠ 1, M > 0, N > 0).
- log_{b} x = [[log_{a} x|log_{a} b]] (a, b > 0; a, b ≠ 1; x > 0).
- log_{b} (M + N) has no general rule, and log_{b} M ÷ log_{b} N is not log_{b} ([[M|N]]) in general (by change of base it is log_{N} M, for N ≠ 1).
- After expanding or condensing, state the values where every input is positive.
devices:
- Product inside, sum outside; quotient inside, difference outside; power inside, product in front.
- 'Change of base: input on top, base on the bottom.'
```

## Refreshers

```quarry-refresh
title: Rules of exponents
plain: 'Three rules of exponents drive this unit. With one positive base b and any real exponents (or any nonzero base with whole-number exponents): multiplying powers adds exponents, b^{m} · b^{n} = b^{m + n}; dividing powers subtracts them, [[b^{m}|b^{n}]] = b^{m − n}; and a power of a power multiplies them, (b^{m})^{p} = b^{mp}. Think of the exponent as a count of factors: 2³ · 2⁴ puts 3 factors of 2 next to 4 more, 7 in all.'
why: 'For whole-number exponents each rule is counting factors: put two groups together and the counts add; cancel one group from another and the counts subtract; repeat a group p times and the count multiplies. On a positive base the rules hold for every real exponent; a negative base can break them with fractional exponents, so this unit''s bases are positive.'
steps:
- 'The problem: simplify 3² · 3⁵, [[3⁵|3²]] and (3²)⁵ as powers of 3.'
- "3² · 3⁵ = 3^{2 + 5} = 3⁷."
- '[[3⁵|3²]] = 3^{5 − 2} = 3³.'
- (3²)⁵ = 3^{2 · 5} = 3^{10}.
- 'Check: 9 · 243 = 2,187 = 3⁷; [[243|9]] = 27 = 3³; 9⁵ = 59,049 = 3^{10}.'
tryit:
- q: Simplify 5³ · 5⁴.
  a: "5⁷, because the exponents add."
  id: college-algebra/properties-of-logarithms/refresh/rules-of-exponents/try/simplify-53-54
- q: Simplify [[7⁹|7⁴]].
  a: "7⁵, because the exponents subtract."
  id: college-algebra/properties-of-logarithms/refresh/rules-of-exponents/try/simplify-79-74
- q: Simplify (2⁵)³.
  a: "2^{15}, because the exponents multiply."
  id: college-algebra/properties-of-logarithms/refresh/rules-of-exponents/try/simplify-25-3
counter:
- wrong: "2³ · 2⁴ = 2^{12}."
  why: Multiplying powers adds the exponents; it is a power of a power that multiplies them.
  right: "2³ · 2⁴ = 2⁷ = 128."
tips:
- 'Multiply powers: add exponents.'
- 'Divide powers: subtract exponents.'
- 'Power of a power: multiply exponents.'
visual:
  kind: note
  params:
    lines:
    - "2³ · 2⁴ = 2⁷"
    - '[[2⁷|2³]] = 2⁴'
    - (2³)⁴ = 2^{12}
  caption: The three rules of exponents, base 2.
id: college-algebra/properties-of-logarithms/refresh/rules-of-exponents
```

```quarry-refresh
title: What a logarithm is
plain: 'For a base b > 0 with b ≠ 1 and an input x > 0, log_{b} x is the exponent that turns b into x: log_{b} x = y means b^{y} = x. So log_{2} 32 = 5 because 2⁵ = 32, and log_{10} 0.01 = −2 because 10^{−2} = 0.01. log x with no base shown is base 10, and ln x is base e. Like a counter on a doubling machine, the logarithm tells how many times the base was used.'
why: A positive base other than 1 raised to different exponents gives different positive results, and its powers reach every positive number. So each positive input has exactly one exponent that produces it, and that exponent is the logarithm.
steps:
- 'The problem: find log_{3} 81, log 1,000 and ln e^{−1}.'
- "3⁴ = 81, so log_{3} 81 = 4."
- "10³ = 1,000, so log 1,000 = 3."
- The natural logarithm undoes a power of e, so ln e^{−1} = −1.
- 'Check: 3⁴ = 81, 10³ = 1,000 and e^{−1} is e to the power −1.'
tryit:
- q: Find log_{2} 64.
  a: "6, because 2⁶ = 64."
  id: college-algebra/properties-of-logarithms/refresh/what-a-logarithm-is/try/find-log-2-64
- q: Find log 0.001.
  a: −3, because 10^{−3} = 0.001.
  id: college-algebra/properties-of-logarithms/refresh/what-a-logarithm-is/try/find-log-0-001
counter:
- wrong: log_{3} 81 = 27.
  why: 'A logarithm is an exponent, not a quotient: 3^{27} is far larger than 81.'
  right: log_{3} 81 = 4, because 3⁴ = 81.
tips:
- A logarithm is an exponent.
- Inputs are positive.
visual:
  kind: fntable
  params:
    in: "n"
    out: "3^n"
    x:
    - 0
    - 1
    - 2
    - 3
    - 4
    "y":
    - 1
    - 3
    - 9
    - 27
    - 81
  caption: 'Powers of 3: log_{3} of each output is the exponent above it.'
id: college-algebra/properties-of-logarithms/refresh/what-a-logarithm-is
```

## Vocabulary

```quarry-vocab
- term: product rule
  plain: log_{b} (MN) = log_{b} M + log_{b} N for b > 0, b ≠ 1, M > 0 and N > 0.
  like: 'Two legs of a trip measured in doublings: the total is the two counts added.'
  example: log_{2} (4 · 8) = 2 + 3 = 5.
  visual:
    kind: note
    params:
      lines:
      - "5 = 2 + 3"
    caption: log_{2} 32 = log_{2} 4 + log_{2} 8
  id: college-algebra/properties-of-logarithms/term/product-rule
- term: quotient rule
  plain: log_{b} ([[M|N]]) = log_{b} M − log_{b} N for b > 0, b ≠ 1, M > 0 and N > 0.
  like: 'Floors climbed in a building: the floor you end on minus the floor you start on, negative when you go down.'
  example: log_{3} ([[81|3]]) = 4 − 1 = 3.
  visual:
    kind: note
    params:
      lines:
      - "3 = 4 − 1"
    caption: log_{3} 27 = log_{3} 81 − log_{3} 3
  id: college-algebra/properties-of-logarithms/term/quotient-rule
- term: power rule
  plain: log_{b} (M^{p}) = p · log_{b} M for b > 0, b ≠ 1, M > 0 and any real p.
  like: A recipe made p times over takes p times each ingredient.
  example: log_{5} (25³) = 3 · 2 = 6.
  visual:
    kind: note
    params:
      lines:
      - "6 = 3 · 2"
    caption: log_{5} 15,625 = 3 · log_{5} 25
  id: college-algebra/properties-of-logarithms/term/power-rule
- term: expand
  plain: Rewrite one logarithm of a product, quotient or power as sums, differences and multiples of simpler logarithms.
  like: Taking a sandwich apart into its layers.
  example: log ([[x³|y]]) = 3 log x − log y for x > 0, y > 0.
  visual:
    kind: note
    params:
      lines:
      - log ([[x³|y]])
      - = 3 log x − log y
    caption: Expand
  id: college-algebra/properties-of-logarithms/term/expand
- term: condense
  plain: Rewrite sums, differences and multiples of logarithms with one base as a single logarithm.
  like: Stacking the layers back into one sandwich.
  example: "2 ln a + ln c = ln (a²c) for a > 0, c > 0."
  visual:
    kind: note
    params:
      lines:
      - "2 ln a + ln c"
      - = ln (a²c)
    caption: Condense
  id: college-algebra/properties-of-logarithms/term/condense
- term: change-of-base formula
  plain: log_{b} x = [[log_{a} x|log_{a} b]] for allowed bases a and b and x > 0; with a calculator, [[log x|log b]] or [[ln x|ln b]].
  like: Converting miles to kilometers with one fixed factor.
  example: log_{3} 50 = [[ln 50|ln 3]] ≈ 3.5609.
  visual:
    kind: graph
    params:
      fn: log
      base: 3
      xr:
      - -1
      - 10
      yr:
      - -3
      - 3
      compare:
        fn: log
    caption: y = log_{3} x (solid) is y = ln x (dashed) divided by ln 3 ≈ 1.0986.
  id: college-algebra/properties-of-logarithms/term/change-of-base-formula
```
