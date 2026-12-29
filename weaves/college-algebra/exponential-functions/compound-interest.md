---
id: "7b14ba77-a2cd-5188-9884-9630b43b594a"
slug: compound-interest
title: Compound interest
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/exponential-functions/compound-interest
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Compound interest

## In plain words

A bank that pays 6% a year does not always wait a whole year to pay it. It may pay a share of the 6% every month: 0.5% each month, twelve times a year. Each month's interest is then paid on the balance that already holds the earlier months' interest, so interest earns interest, like a snowball rolling downhill that picks up snow on the snow it already picked up. This is **compound interest**. The formula A = P(1 + [[r|n]])^{nt} counts it: P is the money put in, r the yearly rate as a decimal, n the number of times a year the interest is paid, and t the number of years. Each payment multiplies the balance by 1 + [[r|n]], and t years that end on a payment date hold n · t payments; before that date only the payments already made count. The 6% is the stated, or nominal, yearly rate: paid as 0.5% a month it multiplies a year's balance by 1.005^{12} ≈ 1.0617, an increase of about 6.17%.

## Picture

```quarry-visual
kind: graph
params:
  fn: exp
  base: 1.0616778119
  a: 1000
  xr:
  - 0
  - 10
  yr:
  - 0
  - 2000
  points:
  - - 5
    - 1348.85
    - (5, 1,348.85)
caption: '$1,000 at 6% paid monthly: the smooth curve A(t) = 1,000 · 1.005^{12t} joins the month-end balances, about $1,348.85 after 5 years; the balance itself changes only when a payment is made.'
```

![The graph of y = 1000·1.0617^x for x from 0 to 10.](./assets/diagrams/compound-interest-picture-1.svg)

## Why it works

One payment adds [[r|n]] of the balance B to B, which leaves B(1 + [[r|n]]). Every payment does the same to whatever balance is there, so t years of n payments multiply P by 1 + [[r|n]], nt times over: P(1 + [[r|n]])^{nt}. The balance never jumps by a fixed amount; it multiplies by a fixed factor, so the account grows exponentially.

## The rule

A deposit P at a yearly rate r (the stated rate, as a decimal), paid n times a year in equal shares [[r|n]], grows in t years, when nt is a whole number of payments, to A = P(1 + [[r|n]])^{nt}.

## How to do it

1. Write the rate as a decimal: r = percent ÷ 100.
2. Read n from the words, for example yearly 1, twice a year 2, quarterly 4, monthly 12, daily 365.
3. Find the rate per payment, [[r|n]], and the number of payments, nt.
4. Evaluate (1 + [[r|n]])^{nt} first, then multiply by P.
5. Round money to cents only at the end.

## Worked example

```quarry-example
title: Monthly interest for five years
q: 'You put $1,000 in an account that pays 6% a year, paid monthly. How much is in it after 5 years, to the nearest cent? In plain words: use A = P(1 + [[r|n]])^{nt} with the numbers from the story.'
steps:
- do: P = 1,000, r = 0.06, n = 12, t = 5.
  because: The deposit is P, 6 ÷ 100 = 0.06, monthly means 12 payments a year, and t counts years.
- do: '[[r|n]] = [[0.06|12]] = 0.005 and nt = 12 · 5 = 60.'
  because: Each month pays 0.5%, and five years hold 60 months.
- do: "1.005^{60} ≈ 1.34885015."
  because: Evaluate the power first, with a calculator.
- do: A ≈ 1,000 · 1.34885015 ≈ 1,348.85.
  because: Multiply by the deposit and round to cents at the end.
a: $1,348.85
check: Multiplying 1,000 by 1.005 sixty times gives 1,348.850..., which rounds to $1,348.85. Paid once a year the same money would grow to only $1,338.23.
id: college-algebra/exponential-functions/compound-interest/example
```

## The trap

Using r instead of [[r|n]], or t instead of nt. Monthly interest at 6% is 0.5% a month for 12 times as many steps: 1,000 · 1.06^{60} would pay 6% every month and gives about $32,988, not $1,348.85.

## Other ways to see it

```quarry-ways
- label: With small numbers
  text: '$1,000 at 6% a year, paid twice a year: each half year pays 3%. After six months: 1,000 · 1.03 = 1,030. After a year: 1,030 · 1.03 = 1,060.90. Paid once a year it would be 1,060. The extra 90 cents is interest on the first half year''s $30.'
  visual:
    kind: fntable
    params:
      in: half years
      out: balance ($)
      x:
      - 0
      - 1
      - 2
      "y":
      - 1000
      - 1030
      - "1,060.90"
    caption: Paid twice a year, each half year multiplies the balance by 1.03, so a year ends at $1,060.90.
- label: As a formula built from growth by a percent
  text: Growth by a rate r each step is a(1 + r)^{t}. Here a step is one payment, the rate per payment is [[r|n]], and the number of payments in t years that end on a payment date is nt. Put those into a(1 + r)^{t} and you get P(1 + [[r|n]])^{nt}.
  visual:
    kind: note
    params:
      lines:
      - 'P: the money put in'
      - 'r: the yearly rate as a decimal'
      - 'n: payments a year (1, 2, 4, 12, 365)'
      - 't: years'
    caption: A = P(1 + [[r|n]])^{nt}
- label: As a comparison
  text: '$1,000 for 5 years at 6%: paid yearly it grows to $1,338.23, quarterly to $1,346.86, monthly to $1,348.85, daily to $1,349.83. More payments a year give more money, and here each step up gives less extra than the one before.'
```

## Common mistakes

```quarry-counter
- wrong: "6% a year paid monthly for 5 years: 1,000 · (1 + 0.06)^{5 · 12}."
  why: That pays the full 6% at each of the 60 monthly payments.
  right: "1,000 · (1 + [[0.06|12]])^{60} ≈ 1,348.85."
- wrong: Rounding 1.005^{60} to 1.35 before multiplying by 1,000.
  why: 'The rounding is multiplied too: 1,350 is $1.15 off.'
  right: Keep the power to eight digits and round the money once, at the end.
```

## Tips

- Payments a year, for example: yearly 1, quarterly 4, monthly 12, daily 365.
- Rate per payment [[r|n]]; number of payments nt.
- Round money once, at the end.

## Reminders

```quarry-remind
- skill: Growth by a percent
  text: 'Growing by r each step multiplies by 1 + r: a(1 + r)^{t}.'
- skill: Order of operations
  text: In P(1 + [[r|n]])^{nt}, add inside the brackets, raise to the power, then multiply by P.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: read the numbers'
  q: $2,000 is put in at 4% a year, paid quarterly, for 3 years. What are [[r|n]] and nt?
  steps:
  - do: r = 0.04 and n = 4.
    because: "4 ÷ 100 = 0.04; quarterly means 4 payments a year."
  - do: '[[r|n]] = [[0.04|4]] = 0.01 and nt = 4 · 3 = 12.'
    because: Each quarter pays 1%, and 3 years hold 12 quarters.
  a: '[[r|n]] = 0.01, nt = 12'
  check: "1% at each of 4 payments a year matches the stated 4% a year, and 3 years of 4 payments is 12 payments."
  id: college-algebra/exponential-functions/compound-interest/ladder/rung-1-read-the-numbers
- title: 'Rung 2: quarterly interest'
  q: $2,000 is put in at 4% a year, paid quarterly. Find the balance after 3 years, to the nearest cent.
  steps:
  - do: A = 2,000 · 1.01^{12}.
    because: Put P, [[r|n]] and nt into the formula.
  - do: "1.01^{12} ≈ 1.12682503."
    because: Evaluate the power first.
  - do: A ≈ 2,000 · 1.12682503 ≈ 2,253.65.
    because: Multiply and round to cents.
  a: $2,253.65
  check: Multiplying 2,000 by 1.01 twelve times gives 2,253.650..., which rounds to $2,253.65.
  id: college-algebra/exponential-functions/compound-interest/ladder/rung-2-quarterly-interest
- title: 'Rung 3: twice a year for ten years'
  q: $500 earns 4.5% a year, paid twice a year. Find the balance after 10 years, to the nearest cent.
  steps:
  - do: '[[r|n]] = [[0.045|2]] = 0.0225 and nt = 2 · 10 = 20.'
    because: Twice a year means n = 2.
  - do: "1.0225^{20} ≈ 1.56050920."
    because: Evaluate the power first.
  - do: A ≈ 500 · 1.56050920 ≈ 780.25.
    because: Multiply by the deposit and round to cents.
  a: $780.25
  check: Multiplying 500 by 1.0225 twenty times gives 780.2546..., which rounds to $780.25.
  id: college-algebra/exponential-functions/compound-interest/ladder/rung-3-twice-a-year-for-ten-years
- title: 'Rung 4: which account pays more'
  q: Account A pays 3.6% a year, paid monthly. Account B pays 3.65% a year, paid once a year. Which holds more after 2 years if each starts with $10,000?
  steps:
  - do: 'A: 10,000 · (1 + [[0.036|12]])^{24} = 10,000 · 1.003^{24} ≈ 10,745.40.'
    because: 'Monthly: 0.3% a month for 24 months.'
  - do: 'B: 10,000 · 1.0365² ≈ 10,743.32.'
    because: 'Once a year: 1.0365 · 1.0365 = 1.07433225.'
  - do: 'Compare: 10,745.39519 − 10,743.32250 ≈ 2.07.'
    because: 'Subtract the unrounded balances, then round to cents: the monthly account ends about $2.07 ahead.'
  a: Account A, by about $2.07
  check: To five decimals, 10,745.39519 − 10,743.32250 = 2.07269, which rounds to $2.07; and 1.003^{12} ≈ 1.0366 is more than B's 1.0365 a year, so A must end ahead.
  id: college-algebra/exponential-functions/compound-interest/ladder/rung-4-which-account-pays-more
```

## Flash cards

```quarry-flash
- q: Interest at 8% a year is paid quarterly. What is the rate per payment?
  a: "2%, because [[0.08|4]] = 0.02."
  id: college-algebra/exponential-functions/compound-interest/flash/interest-at-8-a-year-is
- q: Interest is paid monthly for 3 years. How many payments is that?
  a: "36, because nt = 12 · 3."
  id: college-algebra/exponential-functions/compound-interest/flash/interest-is-paid-monthly-for-3
- q: In A = P(1 + [[r|n]])^{nt}, what does n count?
  a: How many times a year the interest is paid.
  id: college-algebra/exponential-functions/compound-interest/flash/in-a-p-1-r-n-nt
```
