---
id: "03dc8eaa-8a47-5f10-9eff-223c6e3f740a"
slug: growth-and-decay-by-a-percent
title: Growth and decay by a percent
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/exponential-functions/growth-and-decay-by-a-percent
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Growth and decay by a percent

## In plain words

A savings account pays 3% a year, so each year the balance becomes the old balance plus 3% of it, which is 103% of it, or 1.03 times it. A car loses 15% of its value each year, so each year it keeps 85% of its value, 0.85 times it. A percent change at every step is a multiply at every step: grow by r and the growth factor is b = 1 + r; shrink by r, where 0 < r < 1, and it is b = 1 − r, with r written as a decimal. The **growth rate** r is the percent; the growth factor b is what you multiply by.

## Picture

```quarry-visual
kind: fntable
params:
  in: year
  out: balance ($)
  x:
  - 0
  - 1
  - 2
  - 3
  "y":
  - 100
  - 110
  - 121
  - "133.10"
caption: '$100 growing 10% a year: each balance is the one before it times 1.10.'
```

![A table of the inputs year and the outputs balance ($): 0 gives 100, 1 gives 110, 2 gives 121 and 3 gives 133.10.](./assets/diagrams/growth-and-decay-by-a-percent-picture-1.svg)

## Why it works

Adding 3% of an amount A to A gives A + 0.03A = A(1 + 0.03) = 1.03A, by the distributive property. So growing by a fixed percent is the same as multiplying by 1 + r, and doing it t times multiplies by (1 + r)^{t}. Losing 15% leaves A − 0.15A = 0.85A, the same reasoning with a minus sign.

## The rule

A positive quantity that starts at a and changes by the rate r (as a decimal) each step is f(t) = a(1 + r)^{t} for growth, with r > 0, and f(t) = a(1 − r)^{t} for decay, with 0 < r < 1.

## How to do it

1. Write the rate as a decimal: divide the percent by 100.
2. Find the growth factor: b = 1 + r for an increase, b = 1 − r for a decrease.
3. Write the model f(t) = a · b^{t} with the starting amount a.
4. To predict, put in t and evaluate the power first.

## Worked example

```quarry-example
title: A town that grows 3% a year
q: 'A town has 12,000 people and grows 3% a year. Write a model and estimate the population after 10 years. In plain words: find the function, then its value at t = 10.'
steps:
- do: r = 3% = 0.03.
  because: 'A percent is a number out of 100: 3 ÷ 100 = 0.03.'
- do: b = 1 + 0.03 = 1.03.
  because: Each year keeps the whole population and adds 3% of it.
- do: P(t) = 12,000 · 1.03^{t}.
  because: The starting amount is a = 12,000, and t counts years.
- do: "1.03^{10} ≈ 1.343916."
  because: Evaluate the power first, with a calculator, rounded to six decimals.
- do: P(10) ≈ 12,000 · 1.343916 ≈ 16,127.
  because: Multiply by the starting amount and round to whole people.
a: |-
  P(t) = 12,000 · 1.03^{t}
  P(10) ≈ 16,127 people
check: Multiplying 12,000 by 1.03 ten times gives 16,126.99655..., which rounds to 16,127. Ten years of adding 3% of 12,000 = 360 would give only 15,600.
id: college-algebra/exponential-functions/growth-and-decay-by-a-percent/example
```

## The trap

Using the percent itself as the factor: 3% growth is not 0.03^{t} or 3^{t}. The factor is 1 + 0.03 = 1.03. And a 15% loss is 0.85, not 0.15: 0.15 is the part lost, not the part kept.

## Other ways to see it

```quarry-ways
- label: With small numbers
  text: '$100 growing 10% a year: 100 → 110 → 121 → 133.10. Each year is the last year times 1.10, not plus 10 dollars: the third year adds 12.10.'
  visual:
    kind: fntable
    params:
      in: year
      out: balance ($)
      x:
      - 0
      - 1
      - 2
      - 3
      "y":
      - 100
      - 110
      - 121
      - "133.10"
    caption: 'Each year multiplies the balance by 1.10, so the yearly gain grows: 10, then 11, then 12.10.'
- label: As a rule of thumb
  text: 'Keep the whole and add or take away the part: up 3% keeps 100% and adds 3%, so 1.03. Down 15% keeps 100% and loses 15%, so 0.85.'
  visual:
    kind: note
    params:
      lines:
      - 'up 3%: b = 1 + 0.03 = 1.03'
      - 'down 15%: b = 1 − 0.15 = 0.85'
      - 'r as a decimal: 3% = 0.03'
    caption: 'Grow by r: b = 1 + r. Shrink by r: b = 1 − r.'
```

## Common mistakes

```quarry-counter
- wrong: "15% decay gives V(t) = 25,000 · 0.15^{t}."
  why: "0.15 is the part that is lost. After one year that model leaves $3,750, an 85% loss."
  right: V(t) = 25,000 · 0.85^{t}.
- wrong: Growing 10% a year for 3 years is 30% in all.
  why: 'Each year''s 10% is taken of a bigger amount: 1.1³ = 1.331, a 33.1% rise.'
  right: Multiply by 1.1 three times.
```

## Tips

- Up r: 1 + r. Down r: 1 − r.
- Percent to decimal: move the point two places left.
- A factor of 0.85 means 85% is kept.

## Reminders

```quarry-remind
- skill: Percent to decimal
  text: 'Divide by 100: 15% = 0.15, 2.5% = 0.025.'
- skill: Distributive property
  text: 'A + 0.03A = A(1 + 0.03): the A is factored out of both terms.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: the growth factor'
  q: A price rises 8% a year. What is the growth factor?
  steps:
  - do: r = 8 ÷ 100 = 0.08.
    because: Write the percent as a decimal.
  - do: b = 1 + 0.08 = 1.08.
    because: An increase keeps 100% and adds 8%.
  a: b = 1.08
  check: "100 · 1.08 = 108, which is 8 more than 100."
  id: college-algebra/exponential-functions/growth-and-decay-by-a-percent/ladder/rung-1-the-growth-factor
- title: 'Rung 2: the decay factor'
  q: Each hour, 20% of the medicine present at the start of that hour leaves the body. What does each hour multiply the amount by?
  steps:
  - do: r = 20 ÷ 100 = 0.20.
    because: Percent to decimal.
  - do: b = 1 − 0.20 = 0.80.
    because: Losing 20% leaves 80%.
  a: b = 0.8
  check: "100 · 0.8 = 80, which is 20 less than 100."
  id: college-algebra/exponential-functions/growth-and-decay-by-a-percent/ladder/rung-2-the-decay-factor
- title: 'Rung 3: a car that loses value'
  q: A car worth $25,000 loses 15% of its value each year. Find its value after 4 years, to the nearest cent.
  steps:
  - do: b = 1 − 0.15 = 0.85.
    because: Each year it keeps 85% of its value.
  - do: V(t) = 25,000 · 0.85^{t}.
    because: Starting amount times the factor once per year.
  - do: "0.85⁴ = 0.52200625."
    because: "0.85 · 0.85 = 0.7225, and 0.7225 · 0.7225 = 0.52200625."
  - do: V(4) = 25,000 · 0.52200625 = 13,050.15625 ≈ 13,050.16.
    because: Multiply and round to cents.
  a: V(4) ≈ $13,050.16
  check: 'Year by year: 21,250, 18,062.50, 15,353.125, 13,050.15625.'
  id: college-algebra/exponential-functions/growth-and-decay-by-a-percent/ladder/rung-3-a-car-that-loses-value
- title: 'Rung 4: read the rate from the model'
  q: A model reads S(t) = 40,000 · 1.025^{t}, a salary after t years. What is the yearly raise in percent, and the salary after 3 years?
  steps:
  - do: b = 1.025 = 1 + 0.025.
    because: A factor above 1 is 1 + r.
  - do: r = 0.025 = 2.5%.
    because: 'Decimal to percent: multiply by 100.'
  - do: "1.025³ = 1.076890625."
    because: "1.025 · 1.025 = 1.050625, then 1.050625 · 1.025 = 1.076890625."
  - do: S(3) = 40,000 · 1.076890625 = 43,075.625 ≈ 43,075.63.
    because: Multiply and round to cents.
  a: |-
    Raise: 2.5% a year
    S(3) ≈ $43,075.63
  check: "40,000 · 1.025 = 41,000, a raise of (41,000 − 40,000) ÷ 40,000 = 0.025 = 2.5%; then 41,000 · 1.025 = 42,025 and 42,025 · 1.025 = 43,075.625."
  id: college-algebra/exponential-functions/growth-and-decay-by-a-percent/ladder/rung-4-read-the-rate-from-the-model
```

## Flash cards

```quarry-flash
- q: A quantity grows 6% each step. What is its growth factor?
  a: "1.06, which is 1 + 0.06."
  id: college-algebra/exponential-functions/growth-and-decay-by-a-percent/flash/a-quantity-grows-6-each-step
- q: A quantity shrinks 30% each step. What does each step multiply it by?
  a: "0.7, because 30% is lost and 70% is kept."
  id: college-algebra/exponential-functions/growth-and-decay-by-a-percent/flash/a-quantity-shrinks-30-each-step
```
