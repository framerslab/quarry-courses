---
id: "0e3639f1-7d57-5152-a48e-461dd3d68879"
slug: the-number-e-and-continuous-growth
title: The number e and continuous growth
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/exponential-functions/the-number-e-and-continuous-growth
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# The number e and continuous growth

## In plain words

Take $1 at 100% interest for one year. Paid once, you end with $2. Paid twice, each half year pays 50%: 1.5² = $2.25. Paid monthly: (1 + [[1|12]])^{12} ≈ $2.61. Paid every day: about $2.71. Paying more and more often adds less and less, and the total closes in on one number, about 2.718281828. That number is called **e**. It is like walking halfway to a wall, then half the rest, then half again: you keep getting closer to the wall and never pass it. When interest is paid all the time, without gaps, it is **compounded continuously**, and a deposit P at rate r grows to A = Pe^{rt}. A quantity that changes continuously at a rate proportional to its current amount, with a fixed factor k, follows f(t) = ae^{kt}: for a positive a, k above 0 is growth and k below 0 is decay.

## Picture

```quarry-visual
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
caption: y = e^{x} crosses the y-axis at (0, 1) and passes (1, e) ≈ (1, 2.718).
```

![The graph of y = e^x for x from −3 to 3.](./assets/diagrams/the-number-e-and-continuous-growth-picture-1.svg)

## Why it works

Paying interest more often means each payment is a smaller share, [[r|n]], taken more times, nt. For a positive rate, the total at the end of a whole year rises as n grows, but it closes in on a limit instead of growing without end: for $1 at 100% for one year the totals 2, 2.25, 2.44, 2.61 and 2.71 close in on e. That limit, Pe^{rt} for a deposit P at rate r for t years, is what continuous compounding pays. A quantity whose rate of change is a fixed multiple k of its current amount, growing or shrinking, follows the same kind of curve, ae^{kt}: over a short time Δt it changes by about the factor 1 + kΔt, and splitting t into n short steps gives about (1 + [[kt|n]])^{n}, the same expression as compounding n times, which closes in on e^{kt} as the steps shrink. Calculus makes that last step exact.

## The rule

e ≈ 2.718281828 is the number (1 + [[1|n]])^{n} closes in on as n grows. Continuous compounding: A = Pe^{rt}. A quantity whose rate of change is k times its current amount: f(t) = ae^{kt}; for a > 0, growth when k > 0 and decay when k < 0.

## How to do it

1. Check that the words say continuous: compounded continuously, or growing or shrinking continuously at a rate proportional to the amount.
2. Write the rate as a decimal; make it negative for decay.
3. Multiply the rate by the time to get the exponent rt (or kt).
4. Evaluate e to that power with the calculator's e^{x} key, then multiply by the starting amount.

## Worked example

```quarry-example
title: Interest compounded continuously
q: '$2,500 is put in an account that pays 5% a year compounded continuously. How much is in it after 8 years, to the nearest cent? In plain words: use A = Pe^{rt}.'
steps:
- do: P = 2,500, r = 0.05, t = 8.
  because: The deposit, the rate as a decimal and the years.
- do: rt = 0.05 · 8 = 0.4.
  because: The exponent is rate times time.
- do: e^{0.4} ≈ 1.49182470.
  because: Use the calculator's e^{x} key; 1.49182470 is the factor the deposit grows by in 8 years.
- do: A ≈ 2,500 · 1.49182470 ≈ 3,729.56.
  because: Multiply by the deposit and round to cents.
a: $3,729.56
check: "3,729.56 · e^{−0.4} ≈ 2,500.00, the deposit. Paid once a year the same deposit would give only $3,693.64."
id: college-algebra/exponential-functions/the-number-e-and-continuous-growth/example
```

## The trap

Typing e as 2.7 or 2.72. A rounded e changes the answer: 2,500 · 2.72^{0.4} ≈ 3,730.50, 94 cents too much. Use the calculator's e^{x} key. And continuous decay of a positive amount needs a negative rate k: 200e^{0.1t} grows.

## Other ways to see it

```quarry-ways
- label: With small numbers
  text: '$1 at 100% for a year, paid n times: n = 1 gives 2, n = 2 gives 2.25, n = 4 gives 2.4414, n = 12 gives 2.6130, n = 365 gives 2.7146, n = 1,000,000 gives 2.71828. The totals keep rising, but never past e.'
  visual:
    kind: fntable
    params:
      in: "n"
      out: (1 + 1/n)^n
      x:
      - 1
      - 2
      - 4
      - 12
      - 365
      - 10000
      "y":
      - 2
      - 2.25
      - "2.4414"
      - "2.6130"
      - "2.7146"
      - "2.7181"
    caption: '(1 + [[1|n]])^{n} for growing n: the values rise toward e ≈ 2.71828.'
- label: As a picture
  text: Draw y = e^{x} beside y = 2^{x}. Both cross the y-axis at 1, because any positive base to the power 0 is 1. To the right of the y-axis the curve of e runs above the curve of 2, since e is greater than 2; to the left it runs below it.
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
      compare:
        fn: exp
        base: 2
      points:
      - - 0
        - 1
        - (0, 1)
    caption: y = e^{x} (solid) and y = 2^{x} (dashed) both cross the y-axis at (0, 1); for x > 0 the curve of e is the higher one.
- label: As a formula built from compound interest
  text: 'Continuous compounding is compound interest with n made larger and larger. P(1 + [[r|n]])^{nt} closes in on Pe^{rt} as n grows. $1,000 at 6% for 5 years: daily gives $1,349.83, and continuous gives $1,349.86, only 3 cents more.'
- label: Where the formula comes from
  text: 'For a positive rate r, write m = [[n|r]], so [[r|n]] = [[1|m]] and nt = m · rt. Then (1 + [[r|n]])^{nt} = ((1 + [[1|m]])^{m})^{rt}: the compound interest formula holds the expression that defines e, raised to the power rt. As n grows, m grows too, and the inside closes in on e, as the table above shows for whole numbers; calculus proves it for every way m can grow. So the whole expression closes in on e^{rt}.'
```

## Common mistakes

```quarry-counter
- wrong: Continuous compounding pays without limit, so the balance can grow as large as you like in a year.
  why: Paying more often adds less each time. $1 at 100% for a year never passes e ≈ $2.72.
  right: A = Pe^{rt}, a fixed amount for each r and t.
- wrong: "10% continuous decay: A(t) = 200e^{0.1t}."
  why: 'With the positive starting amount 200, a positive rate 0.1 makes the amount grow: after 5 hours that gives about 330 mg.'
  right: A(t) = 200e^{−0.1t}.
```

## Tips

- A fixed continuous rate, proportional to the amount, means Pe^{rt} or ae^{kt}.
- Decay: the rate goes in negative.
- Use the e^{x} key, never 2.7.

## Reminders

```quarry-remind
- skill: Zero exponent
  text: b⁰ = 1 for any positive base, so e^{0} = 1 and every ae^{kt} curve starts at a when t = 0.
- skill: Power of a power
  text: 'For a positive base b, (b^{m})^{n} = b^{mn}: ((1 + [[1|m]])^{m})^{rt} is (1 + [[1|m]])^{m · rt}.'
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: which is larger'
  q: 'Which is larger: e or 2.7?'
  steps:
  - do: e ≈ 2.71828.
    because: e ≈ 2.718281828, from the totals (1 + [[1|n]])^{n}, rounds to 2.71828.
  - do: "2.71828 > 2.7."
    because: 'Compare digit by digit: the hundredths are 1 and 0.'
  a: e
  check: (1 + [[1|100]])^{100} ≈ 2.70481 is already above 2.7, and the values (1 + [[1|n]])^{n} rise toward e, so e is above 2.7.
  id: college-algebra/exponential-functions/the-number-e-and-continuous-growth/ladder/rung-1-which-is-larger
- title: 'Rung 2: one year, continuously'
  q: $1,000 earns 5% a year compounded continuously. What is the balance after one year, to the nearest cent?
  steps:
  - do: A = 1,000 · e^{0.05 · 1}.
    because: A = Pe^{rt} with t = 1.
  - do: e^{0.05} ≈ 1.05127110.
    because: Use the e^{x} key.
  - do: A ≈ 1,051.27.
    because: Multiply and round to cents.
  a: $1,051.27
  check: "1,051.27 · e^{−0.05} ≈ 1,000.00, the deposit."
  id: college-algebra/exponential-functions/the-number-e-and-continuous-growth/ladder/rung-2-one-year-continuously
- title: 'Rung 3: continuous decay'
  q: 'A patient has 200 mg of a medicine in the body, and it leaves at a continuous rate of 10% an hour, a rate proportional to the amount left, so over a full hour about 9.5% leaves: A(t) = 200e^{−0.1t}. How much is left after 5 hours, to the nearest tenth of a milligram?'
  steps:
  - do: kt = −0.1 · 5 = −0.5.
    because: The rate is negative because the amount shrinks.
  - do: e^{−0.5} ≈ 0.60653066.
    because: Use the e^{x} key with −0.5.
  - do: A(5) ≈ 200 · 0.60653066 ≈ 121.3.
    because: Multiply and round to tenths.
  a: About 121.3 mg
  check: "121.3 · e^{0.5} ≈ 200.0, the starting dose."
  id: college-algebra/exponential-functions/the-number-e-and-continuous-growth/ladder/rung-3-continuous-decay
- title: 'Rung 4: continuous growth of a town'
  q: 'A town of 5,000 grows at a continuous rate of 2% a year, which over a full year is a gain of about 2.02%: P(t) = 5,000e^{0.02t}. What is its population after 10 years?'
  steps:
  - do: kt = 0.02 · 10 = 0.2.
    because: Rate times time.
  - do: e^{0.2} ≈ 1.22140276.
    because: Use the e^{x} key.
  - do: P(10) ≈ 5,000 · 1.22140276 ≈ 6,107.
    because: Multiply and round to whole people.
  a: About 6,107 people
  check: "6,107 · e^{−0.2} ≈ 5,000, the starting population."
  id: college-algebra/exponential-functions/the-number-e-and-continuous-growth/ladder/rung-4-continuous-growth-of-a-town
```

## Flash cards

```quarry-flash
- q: To two decimals, what is e?
  a: "2.72, from e ≈ 2.71828."
  id: college-algebra/exponential-functions/the-number-e-and-continuous-growth/flash/to-two-decimals-what-is-e
- q: What does A = Pe^{rt} give?
  a: The balance after t years when P is compounded continuously at the yearly rate r.
  id: college-algebra/exponential-functions/the-number-e-and-continuous-growth/flash/what-does-a-pe-rt-give
- q: In f(t) = 80e^{−0.3t}, is the amount growing or shrinking?
  a: Shrinking, because the rate −0.3 is negative.
  id: college-algebra/exponential-functions/the-number-e-and-continuous-growth/flash/in-f-t-80e-0-3t-is-the
```
