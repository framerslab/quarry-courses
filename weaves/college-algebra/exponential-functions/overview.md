---
id: "69ee29fd-b1dc-5e75-bf39-e07943300c8a"
slug: overview
title: Exponential functions
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/exponential-functions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-school-lessons
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - linear-growth-adds-exponential-growth-multiplies
  - the-exponential-function-f-x-a-b-x
  - growth-and-decay-by-a-percent
  - find-the-equation-from-two-points
  - compound-interest
  - the-number-e-and-continuous-growth
---

# Exponential functions

## The story

Some quantities grow by adding the same amount at every step, and some by multiplying by the same number. This unit is about the second kind. It starts with how to tell the two apart from a table, then writes the exponential function f(x) = a · b^{x}, turns a percent change into a growth or decay factor, and rebuilds a function from two of its points. It ends with compound interest and the number e, which describes growth that happens all the time.

## In picture-book words

```quarry-eli5
text: |-
  Fold a sheet of paper in half and it is 2 layers thick. Fold it again: 4 layers. Again: 8, then 16, then 32. Every fold **doubles** the thickness. It does not add 2 layers each time; it multiplies by 2. A quantity that starts at an amount other than zero and is multiplied by the same positive number, other than 1, at every equal step is an **exponential function** of the number of steps: after n folds the paper is 2^{n} layers thick.

  Money in a bank grows the same way. Interest is a percent of what is already there, so each year multiplies the balance by the same number, and next year's interest is paid on this year's interest too. Shrinking works the same way with a factor below 1: a car that loses 15% of its value each year keeps 85% of it, so each year multiplies its value by 0.85.
visual:
  kind: fntable
  params:
    in: folds
    out: layers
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
  caption: 'Each fold doubles the layers: 1, 2, 4, 8, 16, 32. The output is 2 to the power of the folds.'
```

## The plan

```quarry-plan
know:
- Linear functions add the same amount at each equal step; exponential functions multiply by the same number.
- 'An exponential function is f(x) = a · b^{x} with a ≠ 0, b > 0 and b ≠ 1: a is the value at x = 0 and b is the growth factor.'
- For a > 0, b > 1 means growth and 0 < b < 1 means decay.
- A percent change r (as a decimal) each step gives the factor b = 1 + r for growth and b = 1 − r for decay, with 0 < r < 1 for decay.
- 'Compound interest: A = P(1 + [[r|n]])^{nt} after nt payments, a whole number.'
- e ≈ 2.718281828, and continuous compounding gives A = Pe^{rt}.
rebuild:
- 'The table test. Do not memorize it as a rule. Rebuild it from the meaning: equal differences mean the same amount is added each step; equal ratios mean the same number multiplies each step.'
- 'The compound interest formula. Rebuild it from growth by a percent: each payment pays [[r|n]], and t years hold nt payments, so P is multiplied by 1 + [[r|n]], nt times.'
- The equation from two points, with different inputs and outputs that are not zero, share one sign and differ. Divide the later output by the earlier one, so a cancels and b to the difference of the inputs is left; take the root; then put b and one point back in to find a.
sheet:
- 'Equally spaced inputs. Linear: equal differences. Exponential: outputs not zero and equal ratios, positive and not 1.'
- 'f(x) = a · b^{x}: f(0) = a, and each step of 1 in x multiplies by b.'
- 'Growth by r: b = 1 + r. Decay by r, with 0 < r < 1: b = 1 − r.'
- 'Two points, x_{1} < x_{2}, outputs not zero, of one sign and different: b^{x_{2} − x_{1}} = [[y_{2}|y_{1}]], so b = ([[y_{2}|y_{1}]])^{[[1|x_{2} − x_{1}]]}; then a = [[y_{1}|b^{x_{1}}]].'
- 'Compound interest: A = P(1 + [[r|n]])^{nt} after nt payments, with n payments a year (for example 1, 2, 4, 12 or 365).'
- 'Continuous: A = Pe^{rt}; growth or decay at rate k: ae^{kt}.'
devices:
- 'Folded paper: each fold doubles, so 2^{n} layers after n folds.'
- 'Keep the whole, add or take the part: up 3% is 1.03, down 15% is 0.85.'
- 'Rate per payment, number of payments: [[r|n]] and nt.'
```

## Refreshers

```quarry-refresh
title: Exponents as repeated multiplying
plain: 'An exponent that is a positive whole number counts how many times a number is used as a factor, like boxes that each hold 2 smaller boxes, five levels deep: 2⁵ means 2 · 2 · 2 · 2 · 2 = 32, so the smallest level holds 32 boxes. Any nonzero base to the power 0 is 1. On a nonzero base, a negative whole-number exponent means one over the positive power: 2^{−3} = [[1|2³]] = [[1|8]]. On a positive base, an exponent of [[1|2]] or [[1|3]] means a root: b^{[[1|2]]} = √{b} and b^{[[1|3]]} = ∛{b}. Other fractions and real exponents have values on a positive base too, and this unit works them out with a calculator''s power key. Multiplying powers of the same base adds the exponents, and dividing them, with a base other than 0, subtracts the exponents.'
why: Each step of 1 in the exponent multiplies by the base once more, and each step down divides by it once. Going down from 2¹ = 2 by dividing by 2 gives 2⁰ = 1, then 2^{−1} = [[1|2]], 2^{−2} = [[1|4]]. That is why, for any base b other than 0, b⁰ = 1 and b^{−n} = [[1|b^{n}]].
steps:
- 'The problem: find 3⁴, 5⁰ and 4^{−2}.'
- "3⁴ = 3 · 3 · 3 · 3 = 81, because the base 3 is used four times."
- "5⁰ = 1, because any nonzero base to the power 0 is 1."
- "4^{−2} = [[1|4²]] = [[1|16]], because a negative exponent means one over the positive power."
- 'Check: 81 ÷ 3 ÷ 3 ÷ 3 ÷ 3 = 1, 5¹ ÷ 5 = 1, and [[1|16]] · 4² = 1.'
tryit:
- q: Find 2⁶.
  a: "64, because 2 · 2 · 2 · 2 · 2 · 2 = 64."
  id: college-algebra/exponential-functions/refresh/exponents-as-repeated-multiplying/try/find-26
- q: Find 10^{−2} as a fraction and as a decimal.
  a: '[[1|100]] = 0.01, because 10^{−2} = [[1|10²]].'
  id: college-algebra/exponential-functions/refresh/exponents-as-repeated-multiplying/try/find-10-2-as-a-fraction-and
- q: For b ≠ 0, write [[b⁷|b³]] as one power of b.
  a: 'b⁴, because dividing powers of the same base subtracts the exponents: 7 − 3 = 4.'
  id: college-algebra/exponential-functions/refresh/exponents-as-repeated-multiplying/try/for-b-0-write-b7-b3
counter:
- wrong: "2⁵ = 10."
  why: That multiplies 2 by 5. The exponent counts factors of 2.
  right: "2⁵ = 2 · 2 · 2 · 2 · 2 = 32."
- wrong: "2^{−3} = −8."
  why: The minus sign in the exponent does not make the result negative; it means one over the power.
  right: "2^{−3} = [[1|8]]."
tips:
- b⁰ = 1 for b ≠ 0.
- b^{−n} = [[1|b^{n}]] for b ≠ 0.
- 'Multiply powers: add exponents. Divide powers, base not 0: subtract them.'
visual:
  kind: fntable
  params:
    in: "n"
    out: "2^n"
    x:
    - -2
    - -1
    - 0
    - 1
    - 2
    - 3
    "y":
    - "1/4"
    - "1/2"
    - 1
    - 2
    - 4
    - 8
  caption: Each step of 1 in the exponent multiplies by 2; each step down divides by 2.
id: college-algebra/exponential-functions/refresh/exponents-as-repeated-multiplying
```

```quarry-refresh
title: Percents as decimals
plain: 'A percent is a number out of 100, the way a cent is one hundredth of a dollar: 6% is 6 cents of every dollar. To use one in a calculation, divide it by 100, which moves the decimal point two places to the left: 6% = 0.06, 2.5% = 0.025, 0.5% = 0.005, 120% = 1.2. To find a percent of an amount, multiply the amount by that decimal: 3% of 12,000 is 0.03 · 12,000 = 360.'
why: Per cent means per hundred, so 6% is [[6|100]], which is 0.06. Dividing by 100 shifts every digit two places to the right of where it was, which is the same as moving the point two places left.
steps:
- 'The problem: write 4.5% as a decimal and find 4.5% of $800.'
- "4.5 ÷ 100 = 0.045, because a percent is a number out of 100."
- "0.045 · 800 = 36, because a percent of an amount is the decimal times the amount."
- So 4.5% of $800 is $36.
- 'Check: $36 out of $800 is $4.50 for every $100, which is 4.5%.'
tryit:
- q: Write 8% as a decimal.
  a: "0.08, because 8 ÷ 100 = 0.08."
  id: college-algebra/exponential-functions/refresh/percents-as-decimals/try/write-8-as-a-decimal
- q: Write 0.3% as a decimal.
  a: "0.003, because 0.3 ÷ 100 = 0.003."
  id: college-algebra/exponential-functions/refresh/percents-as-decimals/try/write-0-3-as-a-decimal
- q: Find 15% of 25,000.
  a: "3,750, because 0.15 · 25,000 = 3,750."
  id: college-algebra/exponential-functions/refresh/percents-as-decimals/try/find-15-of-25-000
counter:
- wrong: "8% = 0.8."
  why: That moves the point one place. 0.8 is 80%.
  right: "8% = 0.08."
tips:
- 'Percent to decimal: divide by 100.'
- 'Decimal to percent: multiply by 100.'
visual:
  kind: note
  params:
    lines:
    - "6% = 0.06"
    - "2.5% = 0.025"
    - "0.5% = 0.005"
    - "120% = 1.2"
  caption: 'Divide by 100: the point moves two places left.'
id: college-algebra/exponential-functions/refresh/percents-as-decimals
```

```quarry-refresh
title: Roots undo powers
plain: A root asks which number, used as a factor a given number of times, makes this value. The square root √{9} = 3 because 3² = 9. The cube root ∛{8} = 2 because 2³ = 8. The fourth root of 81 is 3 because 3⁴ = 81. When b^{3} = 8, taking the cube root of both sides gives b = 2.
why: For positive numbers, raising to a power and taking the same root undo each other, the way unlocking a door undoes locking it. An equation such as b² = 9, an even power equal to a positive number, has two real solutions, 3 and −3, since (−3)² = 9 as well; a growth factor must be positive, so the positive one is the one used in this unit.
steps:
- 'The problem: solve b³ = 27 for b.'
- Ask which number used as a factor three times makes 27.
- "3 · 3 · 3 = 27, so b = ∛{27} = 3."
- 'Check: 3³ = 27.'
tryit:
- q: Find ∛{64}.
  a: "4, because 4 · 4 · 4 = 64."
  id: college-algebra/exponential-functions/refresh/roots-undo-powers/try/find-64
- q: Solve b² = 49 for a positive b.
  a: b = 7, because 7² = 49.
  id: college-algebra/exponential-functions/refresh/roots-undo-powers/try/solve-b2-49-for-a
- q: Solve b⁴ = 16 for a positive b.
  a: b = 2, because 2⁴ = 16.
  id: college-algebra/exponential-functions/refresh/roots-undo-powers/try/solve-b4-16-for-a
counter:
- wrong: b³ = 27, so b = 9.
  why: That divides 27 by 3. 9³ = 729.
  right: b = ∛{27} = 3.
tips:
- For positive numbers, a root undoes the power of the same order.
- A growth factor takes the positive root.
visual:
  kind: note
  params:
    lines:
    - "3² = 9, so √{9} = 3"
    - "2³ = 8, so ∛{8} = 2"
    - "3⁴ = 81, so the fourth root of 81 is 3"
  caption: For positive numbers, a root undoes the power of the same order.
id: college-algebra/exponential-functions/refresh/roots-undo-powers
```

## Vocabulary

```quarry-vocab
- term: exponential function
  plain: A function f(x) = a · b^{x}, with a ≠ 0, b > 0 and b ≠ 1, whose output is multiplied by b at every step of 1 in the input.
  like: A sheet of paper that doubles in thickness with every fold.
  example: 'f(x) = 5 · 2^{x}: f(0) = 5, f(1) = 10, f(2) = 20.'
  visual:
    kind: graph
    params:
      fn: exp
      base: 2
      a: 5
      xr:
      - -2
      - 3
      yr:
      - -2
      - 45
      points:
      - - 0
        - 5
        - (0, 5)
      - - 1
        - 10
        - (1, 10)
      - - 2
        - 20
        - (2, 20)
    caption: 'y = 5 · 2^{x} doubles at every step: (0, 5), (1, 10), (2, 20).'
  id: college-algebra/exponential-functions/term/exponential-function
- term: growth factor
  plain: The number b an exponential function multiplies by at every step of 1 in the input.
  like: The number on a photocopier's enlarge button, applied again to each new copy.
  example: In f(x) = 7 · 3^{x} the growth factor is 3.
  visual:
    kind: fntable
    params:
      in: x
      out: "7·3^x"
      x:
      - 0
      - 1
      - 2
      - 3
      "y":
      - 7
      - 21
      - 63
      - 189
    caption: 'Each output is 3 times the one before it: the growth factor is 3.'
  id: college-algebra/exponential-functions/term/growth-factor
- term: growth rate
  plain: The percent a quantity grows by at each step, written r as a decimal; the growth factor is 1 + r.
  like: The percent on a price tag that says the price goes up 5% a year.
  example: A growth rate of 4% gives the growth factor 1.04.
  visual:
    kind: note
    params:
      lines:
      - "4% → 1.04"
      - "10% → 1.10"
      - "0.5% → 1.005"
    caption: rate r, factor 1 + r
  id: college-algebra/exponential-functions/term/growth-rate
- term: exponential decay
  plain: An exponential function with a positive starting amount and a growth factor b between 0 and 1, so the output shrinks by the same fraction at each step.
  like: A car that loses the same share of its value every year.
  example: V(t) = 25,000 · 0.85^{t} loses 15% of its value each year.
  visual:
    kind: graph
    params:
      fn: exp
      base: 0.5
      a: 16
      xr:
      - -1
      - 6
      yr:
      - -2
      - 20
      points:
      - - 0
        - 16
        - (0, 16)
      - - 1
        - 8
        - (1, 8)
      - - 2
        - 4
        - (2, 4)
    caption: 'y = 16 · ([[1|2]])^{x} halves at every step: (0, 16), (1, 8), (2, 4).'
  id: college-algebra/exponential-functions/term/exponential-decay
- term: compound interest
  plain: 'Interest paid on the balance, including the interest already paid, so the balance grows exponentially: A = P(1 + [[r|n]])^{nt} after nt payments.'
  like: A snowball rolling downhill that picks up snow on the snow it already picked up.
  example: $1,000 at 6% paid monthly for 5 years grows to $1,348.85.
  visual:
    kind: fntable
    params:
      in: payments a year
      out: balance ($)
      x:
      - 1
      - 4
      - 12
      - 365
      "y":
      - "1,338.23"
      - "1,346.86"
      - "1,348.85"
      - "1,349.83"
    caption: '$1,000 at 6% for 5 years: more payments a year give a little more.'
  id: college-algebra/exponential-functions/term/compound-interest
- term: e
  pronunciation: ee
  plain: The number that (1 + [[1|n]])^{n} closes in on as n grows, about 2.718281828. It is the base of continuous growth.
  like: 'The most a dollar can grow to in a year at 100% interest, however often the interest is paid: about $2.72.'
  example: (1 + [[1|365]])^{365} ≈ 2.7146, already close to e.
  visual:
    kind: graph
    params:
      fn: exp
      xr:
      - -3
      - 3
      yr:
      - -1
      - 12
      points:
      - - 0
        - 1
        - (0, 1)
      - - 1
        - 2.718281828
        - (1, e)
    caption: y = e^{x} passes (0, 1) and (1, e).
  id: college-algebra/exponential-functions/term/e
- term: continuous compounding
  plain: Interest paid all the time, without gaps, so a deposit P at rate r grows to Pe^{rt} in t years.
  like: A savings jar that earns a share of whatever it holds at every instant, so the more it holds, the faster it fills.
  example: $2,500 at 5% compounded continuously for 8 years grows to $3,729.56.
  visual:
    kind: note
    params:
      lines:
      - P = 2,500, r = 0.05, t = 8
      - rt = 0.4
      - A ≈ 2,500 · 1.49182470 ≈ 3,729.56
    caption: A = Pe^{rt}
  id: college-algebra/exponential-functions/term/continuous-compounding
```
