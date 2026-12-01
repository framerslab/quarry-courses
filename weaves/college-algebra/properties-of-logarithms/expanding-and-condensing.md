---
id: f09272e3-c8d3-53b4-a3b8-456e0ce0fc22
slug: expanding-and-condensing
title: Expanding and condensing
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/properties-of-logarithms/expanding-and-condensing
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Expanding and condensing

## In plain words

The three rules work together. **Expanding** turns one logarithm of a product, quotient or power into a sum and difference of simpler logarithms. **Condensing** runs the other way and gathers several logarithms with one base into a single logarithm. It is like taking a sandwich apart into its layers and stacking the layers back up: every layer has to go back on the right side. Two cautions keep the work honest: every logarithm you write must have a positive input, and expanding or condensing can change where an expression is defined, so state the values of the variables you work with.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - 'expand: one logarithm → sums and differences'
  - 'condense: sums and differences → one logarithm'
  - state where every input is positive
caption: Expand and condense are the same rules read in two directions.
```

## Why it works

Each rule is an equality only when every logarithm on both sides has a positive input. A positive input on one side is not enough: log ((−2)(−3)) = log 6, while log (−2) and log (−3) have no real value. So a chain of rules gives an equal expression for the values of the variables at which every input in every step is positive, which is why those values are stated.

## The rule

Expand from the outermost operation inward: a quotient with the quotient rule, a product with the product rule, a power of the whole input with the power rule, then the same on each new logarithm. Condense: power rule first (numbers in front become exponents), then product and quotient rules. Every logarithm must have a positive input, and the answer holds for the values of the variables where every logarithm in both forms has a positive input.

## How to do it

1. State the values of the variables for which every input is positive.
2. To expand: use the rule for the input's outermost operation (quotient, product or power), then repeat on each new logarithm until each input is a single factor.
3. To condense: move each coefficient up as an exponent, then add as products and subtract as quotients, so one logarithm is left with coefficient 1.
4. Check by putting in numbers for the variables at which every logarithm is defined.

## Worked example

```quarry-example
title: Expand a fraction of products
q: 'Expand log_{2} ([[8x³|y√{z}]]) for x > 0, y > 0, z > 0. In plain words: split the top from the bottom, then each factor, then bring the exponents down.'
steps:
- do: log_{2} ([[8x³|y√{z}]]) = log_{2} (8x³) − log_{2} (y√{z}).
  because: 'The quotient rule: top minus bottom.'
- do: = log_{2} 8 + log_{2} (x³) − (log_{2} y + log_{2} √{z}).
  because: The product rule on the top and on the bottom; the bottom's sum is subtracted whole.
- do: = 3 + 3 log_{2} x − log_{2} y − [[1|2]] log_{2} z.
  because: log_{2} 8 = 3, and the power rule on x³ and on √{z} = z^{[[1|2]]}.
a: "3 + 3 log_{2} x − log_{2} y − [[1|2]] log_{2} z"
check: 'At x = 2, y = 4, z = 16: the input is [[8 · 8|4 · 4]] = [[64|16]] = 4, and log_{2} 4 = 2; the expansion gives 3 + 3 · 1 − 2 − [[1|2]] · 4 = 2.'
id: college-algebra/properties-of-logarithms/expanding-and-condensing/example
```

## The trap

Leaving a coefficient outside while condensing. 2 log x + log y is log (x²y); writing it as 2 log (xy) is wrong in general (the two agree only when y = 1). A number in front belongs only to its own logarithm, so it moves up onto that logarithm's input before anything is combined.

## Other ways to see it

```quarry-ways
- label: In order
  text: 'Expand from the outside in: undo the input''s outermost operation first. For x > 0 and y > 0, log ([[x|y]]) starts with the quotient rule, log x − log y; log ((xy)²) for x, y > 0 starts with the power rule, 2 log (xy), and then the product rule, 2 log x + 2 log y. Condense the other way: first move each number in front up as an exponent, then combine sums into products and differences into quotients.'
- label: With a check by numbers
  text: 'After expanding or condensing, put in values of the variables where every logarithm is defined. Both forms must give the same number. A mismatch means an error somewhere: a misused rule, a slip in substituting or in arithmetic, or too much rounding; find it before going on.'
  visual:
    kind: note
    params:
      lines:
      - = log_{2} 8 + 3 log_{2} x − log_{2} y − [[1|2]] log_{2} z
      - = 3 + 3 log_{2} x − log_{2} y − [[1|2]] log_{2} z
      - at x = 2, y = 4, z = 16 both sides are 2
    caption: Expand log_{2} ([[8x³|y√{z}]]) for x, y, z > 0.
- label: Where the domain changes
  text: ln x + ln (x − 4) is defined only for x > 4, where both inputs are positive. ln (x² − 4x) is defined wherever x² − 4x > 0, which is x > 4 or x < 0. The two are equal only for x > 4. Condensing widened the domain, so the answer is stated with x > 4.
```

## Common mistakes

```quarry-counter
- wrong: "2 log x + log y = 2 log (xy)."
  why: 'At x = 10, y = 10: 2 · 1 + 1 = 3, but 2 log 100 = 4.'
  right: "2 log x + log y = log (x²y): at x = y = 10, log 1,000 = 3."
- wrong: ln x + ln (x − 4) = ln (x² − 4x) for every x.
  why: At x = −1 the right side is ln 5, but ln (−1) has no real value.
  right: ln x + ln (x − 4) = ln (x² − 4x) for x > 4.
```

## Tips

- Expand: outermost operation first.
- Condense: power first, then sums and differences.
- Check with numbers; state the domain.

## Reminders

```quarry-remind
- skill: Positive inputs
  text: 'log_{b} M exists only for M > 0: log (x − 2) needs x > 2.'
- skill: Subtracting a sum
  text: 'A minus sign before parentheses changes every sign inside: −(a + c) = −a − c.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: expand a product with a power'
  q: Expand log_{5} (25a²) for a > 0.
  steps:
  - do: log_{5} (25a²) = log_{5} 25 + log_{5} (a²).
    because: The product rule.
  - do: = 2 + 2 log_{5} a.
    because: log_{5} 25 = 2, and the power rule on a².
  a: "2 + 2 log_{5} a"
  check: 'At a = 5: log_{5} (25 · 25) = log_{5} 625 = 4, and 2 + 2 · 1 = 4.'
  id: college-algebra/properties-of-logarithms/expanding-and-condensing/ladder/rung-1-expand-a-product-with-a-power
- title: 'Rung 2: condense three logarithms'
  q: Condense 2 ln x + ln y − ln z for x > 0, y > 0, z > 0.
  steps:
  - do: "2 ln x = ln (x²)."
    because: Move the coefficient up as an exponent.
  - do: ln (x²) + ln y = ln (x²y).
    because: A sum is the logarithm of a product.
  - do: ln (x²y) − ln z = ln ([[x²y|z]]).
    because: A difference is the logarithm of a quotient.
  a: ln ([[x²y|z]]), for x > 0, y > 0, z > 0
  check: 'At x = e, y = e, z = e: 2 + 1 − 1 = 2, and ln ([[e² · e|e]]) = ln e² = 2.'
  id: college-algebra/properties-of-logarithms/expanding-and-condensing/ladder/rung-2-condense-three-logarithms
- title: 'Rung 3: condense numbers to a value'
  q: Find 3 log 2 + log 5 − log 4 without a calculator.
  steps:
  - do: "3 log 2 = log (2³) = log 8."
    because: The power rule.
  - do: log 8 + log 5 − log 4 = log ([[8 · 5|4]]) = log 10.
    because: The product and quotient rules.
  - do: log 10 = 1.
    because: Base 10 to the power 1 is 10.
  a: "1"
  check: 'With log 2 ≈ 0.30103, log 5 ≈ 0.69897 and log 4 ≈ 0.60206: 0.90309 + 0.69897 − 0.60206 = 1.00000.'
  id: college-algebra/properties-of-logarithms/expanding-and-condensing/ladder/rung-3-condense-numbers-to-a-value
- title: 'Rung 4: condense with a stated domain'
  q: Condense log_{3} (x + 1) + log_{3} (x − 1) − 2 log_{3} x for x > 1.
  steps:
  - do: For x > 1, x + 1, x − 1 and x are all positive.
    because: Every logarithm needs a positive input.
  - do: "2 log_{3} x = log_{3} (x²)."
    because: Move the coefficient up as an exponent.
  - do: log_{3} (x + 1) + log_{3} (x − 1) − log_{3} (x²) = log_{3} ([[(x + 1)(x − 1)|x²]]) = log_{3} ([[x² − 1|x²]]).
    because: The product and quotient rules, then multiply out the top.
  a: log_{3} ([[x² − 1|x²]]), for x > 1
  check: 'At x = 2: log_{3} 3 + log_{3} 1 − 2 log_{3} 2 ≈ 1 + 0 − 1.26186 = −0.26186, and log_{3} ([[3|4]]) ≈ −0.26186.'
  id: college-algebra/properties-of-logarithms/expanding-and-condensing/ladder/rung-4-condense-with-a-stated-domain
```

## Flash cards

```quarry-flash
- q: Expand log ([[x²|y]]) for x > 0, y > 0.
  a: "2 log x − log y."
  id: college-algebra/properties-of-logarithms/expanding-and-condensing/flash/expand-log-x2-y-for-x
- q: Condense 4 log_{2} a − log_{2} c for a > 0, c > 0.
  a: 'log_{2} ([[a⁴|c]]), for a > 0 and c > 0: the fourth power would also let a negative a in.'
  id: college-algebra/properties-of-logarithms/expanding-and-condensing/flash/condense-4-log-2-a-log-2
- q: Why state x > 4 after condensing ln x + ln (x − 4)?
  a: The original sum is defined only for x > 4. The condensed form ln (x² − 4x) is also defined for x < 0, where the original sum has no real value, so the two are equal only for x > 4.
  id: college-algebra/properties-of-logarithms/expanding-and-condensing/flash/why-state-x-4-after
```
