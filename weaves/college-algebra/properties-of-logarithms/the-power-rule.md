---
id: "2113a8b8-8b8d-55da-afcb-a024ad238a8e"
slug: the-power-rule
title: The power rule
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/properties-of-logarithms/the-power-rule
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# The power rule

## In plain words

Raising a power to a power multiplies the exponents: (2³)⁴ = 2^{12}. So the logarithm of a power is the exponent times the logarithm: log_{b} (M^{p}) = p · log_{b} M. The exponent comes down in front. It is like a recipe made 4 times over: if one batch takes 3 cups, 4 batches take 4 · 3 cups. M must be positive; p can be any real number, so roots work too: log_{b} √{M} = [[1|2]] log_{b} M.

## Picture

```quarry-visual
kind: note
params:
  lines:
  - M = b^{m}
  - M^{p} = b^{mp}
  - log_{b} (M^{p}) = p · log_{b} M
caption: The power rule comes from multiplying exponents.
```

## Why it works

A power of a power multiplies exponents, and a logarithm reads off the exponent, so the outer exponent p multiplies the logarithm. M must be positive for log_{b} M to exist. A root is a fractional power, and a reciprocal is the power −1, so the rule covers both.

## The rule

For b > 0, b ≠ 1, M > 0 and any real number p: log_{b} (M^{p}) = p · log_{b} M.

## How to do it

1. Check that the base is positive and not 1, and that the number being raised to the power is positive.
2. Write a root as a fractional power: √{M} = M^{[[1|2]]}, ∛{M} = M^{[[1|3]]}; write [[1|M]] as M^{−1}.
3. Bring the exponent down in front of the logarithm.
4. To combine p · log_{b} M into one logarithm, move the number in front up as an exponent: log_{b} (M^{p}).

## Worked example

```quarry-example
title: Powers and roots
q: 'Expand log_{3} (x⁴) and log_{3} ∛{x} for x > 0. In plain words: bring each exponent down in front.'
steps:
- do: log_{3} (x⁴) = 4 log_{3} x.
  because: The power rule, with x > 0.
- do: ∛{x} = x^{[[1|3]]}.
  because: A cube root is the power [[1|3]].
- do: log_{3} ∛{x} = [[1|3]] log_{3} x.
  because: Bring the exponent [[1|3]] down in front.
a: "4 log_{3} x and [[1|3]] log_{3} x"
check: 'At x = 3: log_{3} (3⁴) = 4 = 4 · log_{3} 3, and log_{3} ∛{3} = [[1|3]] = [[1|3]] · log_{3} 3.'
id: college-algebra/properties-of-logarithms/the-power-rule/example
```

## The trap

Raising the logarithm to the power instead of its input. (log_{b} M)^{p} is not, in general, log_{b} (M^{p}): the power rule moves the exponent of the input, not an exponent on the whole logarithm.

## Other ways to see it

```quarry-ways
- label: With small numbers
  text: log_{2} (8⁴) = 4 · log_{2} 8 = 4 · 3 = 12, and 8⁴ = 4,096 = 2^{12}. log_{9} √{9} = [[1|2]] · log_{9} 9 = [[1|2]], and indeed 9^{[[1|2]]} = 3 = √{9}.
  visual:
    kind: note
    params:
      lines:
      - "8⁴ = (2³)⁴ = 2^{12}"
      - log_{2} (8⁴) = 4 · 3 = 12
      - log_{2} 4,096 = 12
    caption: The exponent comes down in front.
- label: Why it must be true
  text: Let m = log_{b} M, so M = b^{m}. Then M^{p} = (b^{m})^{p} = b^{mp}, and the exponent that turns b into M^{p} is mp. So log_{b} (M^{p}) = p · m = p · log_{b} M.
- label: From the product rule
  text: 'For a whole number p, M^{p} is p factors of M, so the product rule gives p equal terms: log_{b} (M · M · M) = log_{b} M + log_{b} M + log_{b} M = 3 log_{b} M. The power rule says the same for every real p.'
```

## Common mistakes

```quarry-counter
- wrong: (log_{2} 8)² = log_{2} (8²).
  why: (log_{2} 8)² = 3² = 9, but log_{2} 64 = 6.
  right: log_{2} (8²) = 2 log_{2} 8 = 6.
- wrong: log (x²) = 2 log x for every x ≠ 0.
  why: At x = −10, log ((−10)²) = log 100 = 2, but log (−10) has no real value.
  right: log (x²) = 2 log x for x > 0; for every x ≠ 0, log (x²) = 2 log |x|.
```

## Tips

- The exponent comes down in front.
- Roots are fractional powers.
- The number raised to the power must be positive.

## Reminders

```quarry-remind
- skill: Power of a power
  text: For a positive base b and real m and p, (b^{m})^{p} = b^{mp}, so (2³)⁴ = 2^{12}.
- skill: Roots as powers
  text: On a positive base, √{M} = M^{[[1|2]]} and ∛{M} = M^{[[1|3]]}.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: a power of a power of the base'
  q: Find log_{5} (125²).
  steps:
  - do: log_{5} (125²) = 2 · log_{5} 125.
    because: Bring the exponent 2 down.
  - do: log_{5} 125 = 3, so the answer is 2 · 3 = 6.
    because: "125 = 5³."
  a: "6"
  check: "125² = 15,625 = 5⁶."
  id: college-algebra/properties-of-logarithms/the-power-rule/ladder/rung-1-a-power-of-a-power-of-the-base
- title: 'Rung 2: a negative exponent'
  q: Expand ln (x^{−2}) for x > 0.
  steps:
  - do: x^{−2} is x raised to the exponent −2, and x > 0.
    because: The power rule needs a positive number under the power.
  - do: ln (x^{−2}) = −2 ln x.
    because: Bring the exponent down in front; the power rule works for any real exponent, negative ones included.
  a: −2 ln x
  check: 'At x = e: ln (e^{−2}) = −2, and −2 ln e = −2 · 1 = −2.'
  id: college-algebra/properties-of-logarithms/the-power-rule/ladder/rung-2-a-negative-exponent
- title: 'Rung 3: a value from one known logarithm'
  q: Use log 2 ≈ 0.30103 to estimate log 32.
  steps:
  - do: "32 = 2⁵."
    because: Write 32 as a power of 2.
  - do: log 32 = 5 log 2 ≈ 5 · 0.30103.
    because: The power rule.
  - do: log 32 ≈ 1.50515.
    because: Multiply.
  a: about 1.50515
  check: "10^{1.50515} ≈ 32.000: the rounded answer raised as a power of 10 gives back 32 to three decimals."
  id: college-algebra/properties-of-logarithms/the-power-rule/ladder/rung-3-a-value-from-one-known-logarithm
- title: 'Rung 4: from a coefficient to one logarithm'
  q: Write [[1|2]] log_{9} x as one logarithm, for x > 0, and evaluate it at x = 81.
  steps:
  - do: '[[1|2]] log_{9} x = log_{9} (x^{[[1|2]]}) = log_{9} √{x}.'
    because: Move the coefficient up as an exponent; the power [[1|2]] is a square root.
  - do: 'At x = 81: log_{9} √{81} = log_{9} 9 = 1.'
    because: √{81} = 9.
  a: log_{9} √{x}; at x = 81 it is 1
  check: '[[1|2]] · log_{9} 81 = [[1|2]] · 2 = 1, because 9² = 81.'
  id: college-algebra/properties-of-logarithms/the-power-rule/ladder/rung-4-from-a-coefficient-to-one-logarithm
```

## Flash cards

```quarry-flash
- q: State the power rule for logarithms.
  a: log_{b} (M^{p}) = p · log_{b} M, for b > 0, b ≠ 1, M > 0 and any real p.
  id: college-algebra/properties-of-logarithms/the-power-rule/flash/state-the-power-rule-for-logarithms
- q: Expand log_{7} √{y} for y > 0.
  a: '[[1|2]] log_{7} y.'
  id: college-algebra/properties-of-logarithms/the-power-rule/flash/expand-log-7-y-for-y
- q: Write 3 ln x as one logarithm, for x > 0.
  a: ln (x³), for x > 0.
  id: college-algebra/properties-of-logarithms/the-power-rule/flash/write-3-ln-x-as-one
```
