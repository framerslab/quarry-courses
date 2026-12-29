---
id: aef0a3dc-59ae-59f9-a42d-acd0b8acba27
slug: an-exponential-model-in-base-e
title: An exponential model in base e
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/exponential-and-logarithmic-models/an-exponential-model-in-base-e
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# An exponential model in base e

## In plain words

Any exponential model a · b^{t} with b > 0 and b ≠ 1 can be written with base e: a · b^{t} = a · e^{kt} with k = ln b, because b = e^{ln b}. The number k is the **continuous rate**: for a > 0, positive for growth (b > 1) and negative for decay (0 < b < 1). It is like giving one price in two currencies: the amount is the same, only the way it is written changes. Base e is the form calculus and science use, and the one that gives doubling times and half-lives as ln 2 ÷ |k|.

## Picture

```quarry-visual
kind: fntable
params:
  in: b
  out: k = ln b
  x:
  - 0.5
  - 0.85
  - 1.08
  - 2
  - 3
  "y":
  - -0.6931
  - -0.1625
  - 0.077
  - 0.6931
  - 1.0986
caption: 'b^{t} = e^{kt}: each factor b and its continuous rate k = ln b.'
```

![A table of the inputs b and the outputs k = ln b: 0.5 gives −0.6931, 0.85 gives −0.1625, 1.08 gives 0.077, 2 gives 0.6931 and 3 gives 1.0986.](./assets/diagrams/an-exponential-model-in-base-e-picture-1.svg)

## Why it works

For b > 0, e^{ln b} = b, so b^{t} = (e^{ln b})^{t} = e^{(ln b)t} by the rule for a power of a power. ln b is positive when b > 1 and negative when 0 < b < 1, which is why the sign of k tells growth from decay.

## The rule

For a > 0 and b > 0 with b ≠ 1: a · b^{t} = a · e^{kt} with k = ln b; going back, b = e^{k}. k > 0 is growth and k < 0 is decay.

## How to do it

1. Find the factor b in a · b^{t}.
2. Compute k = ln b, keeping the full calculator value.
3. Write a · e^{kt}, rounding k only at the end.
4. To go back, compute b = e^{k}.

## Worked example

```quarry-example
title: Savings in base e
q: 'Write 250 · 1.08^{t} in base e, and give its continuous rate as a percent. In plain words: k = ln 1.08.'
steps:
- do: k = ln 1.08 ≈ 0.0769610.
  because: The continuous rate is the natural logarithm of the factor.
- do: "250 · 1.08^{t} = 250e^{(ln 1.08)t} ≈ 250e^{0.0769610t}."
  because: Same a, with b replaced by e^{ln b}; the decimal is rounded.
- do: The continuous rate is about 7.70%.
  because: Multiply k ≈ 0.0769610 by 100 to get about 7.6961%, which rounds to 7.70%.
a: "250e^{(ln 1.08)t} ≈ 250e^{0.07696t}; about 7.70%"
check: e^{ln 1.08} = 1.08 exactly, so 250e^{(ln 1.08)t} = 250 · 1.08^{t} at every t; the rounded form gives about 367.33 at t = 5, as 250 · 1.08⁵ ≈ 367.33 does; and 100 · ln 1.08 ≈ 7.6961, about 7.70%.
id: college-algebra/exponential-and-logarithmic-models/an-exponential-model-in-base-e/example
```

## The trap

Taking k equal to the percent rate. A growth of 8% per year has b = 1.08 and k = ln 1.08 ≈ 0.0770; writing 250e^{0.08t} grows faster, about 8.33% a year.

## Other ways to see it

```quarry-ways
- label: With small numbers
  text: "2^{t} = e^{(ln 2)t} ≈ e^{0.6931t}. 0.5^{t} = e^{(ln 0.5)t} ≈ e^{−0.6931t}. 250 · 1.08^{t} ≈ 250e^{0.07696t}."
  visual:
    kind: note
    params:
      lines:
      - "2^{t} ≈ e^{0.6931t}"
      - "0.5^{t} ≈ e^{−0.6931t}"
      - "1.08^{t} ≈ e^{0.07696t}"
    caption: b^{t} = e^{kt} with k = ln b
- label: Going back
  text: 'e^{kt} = (e^{k})^{t}, so the growth factor per unit of time is b = e^{k}. e^{0.2t} = (e^{0.2})^{t} ≈ 1.2214^{t}: a continuous rate of 20% gives growth of about 22.14% per unit of time.'
- label: Rate and factor
  text: A growth of 8% per year means a factor b = 1.08. Its continuous rate k = ln 1.08 ≈ 0.0770 is a little smaller than 0.08, because continuous growth earns on its own gains along the way.
```

## Common mistakes

```quarry-counter
- wrong: "250 · 1.08^{t} = 250e^{0.08t}."
  why: e^{0.08} ≈ 1.0833, not 1.08.
  right: "250 · 1.08^{t} ≈ 250e^{0.07696t}."
- wrong: "40 · 0.85^{t} = 40e^{0.85t}."
  why: e^{0.85} ≈ 2.34, a growth factor.
  right: "40 · 0.85^{t} ≈ 40e^{−0.1625t}."
```

## Tips

- k = ln b.
- b = e^{k}.
- The sign of k tells growth from decay.

## Reminders

```quarry-remind
- skill: e and ln undo each other
  text: e^{ln b} = b for b > 0, and ln (e^{k}) = k.
- skill: Power of a power
  text: (e^{k})^{t} = e^{kt}.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: a bare power'
  q: Write 3^{t} in base e.
  steps:
  - do: k = ln 3 ≈ 1.0986123.
    because: The natural logarithm of the base.
  - do: "3^{t} ≈ e^{1.0986t}."
    because: Replace 3 by e^{ln 3}.
  a: e^{(ln 3)t} ≈ e^{1.0986t}
  check: e^{ln 3} = 3 exactly; with the rounded rate, e^{1.0986} ≈ 2.99996.
  id: college-algebra/exponential-and-logarithmic-models/an-exponential-model-in-base-e/ladder/rung-1-a-bare-power
- title: 'Rung 2: decay'
  q: Write 40 · 0.85^{t} in base e and say whether it grows or decays.
  steps:
  - do: k = ln 0.85 ≈ −0.1625189.
    because: The base is between 0 and 1, so k is negative.
  - do: "40 · 0.85^{t} ≈ 40e^{−0.1625t}, a decay."
    because: Negative k means decay.
  a: "40e^{(ln 0.85)t} ≈ 40e^{−0.1625t}; decay"
  check: e^{ln 0.85} = 0.85 exactly; with the rounded rate, e^{−0.1625} ≈ 0.850016, so 40e^{−0.1625} ≈ 34.0006 against 40 · 0.85 = 34.
  id: college-algebra/exponential-and-logarithmic-models/an-exponential-model-in-base-e/ladder/rung-2-decay
- title: 'Rung 3: from base e back to a factor'
  q: e^{0.2t} grows by what percent per unit of time?
  steps:
  - do: e^{0.2t} = (e^{0.2})^{t}.
    because: A power of a power.
  - do: e^{0.2} ≈ 1.2214028, a growth of about 22.14% per unit of time.
    because: The factor minus 1, as a percent.
  a: about 22.14%
  check: "1.2214028 − 1 = 0.2214028, which is 22.14028%, about 22.14%; and 1 + [[22.14|100]] = 1.2214 matches e^{0.2} to four decimals."
  id: college-algebra/exponential-and-logarithmic-models/an-exponential-model-in-base-e/ladder/rung-3-from-base-e-back-to-a-factor
- title: 'Rung 4: a half-life in base e'
  q: Write A₀ · ([[1|2]])^{t/6} in the form A₀e^{kt}.
  steps:
  - do: ([[1|2]])^{t/6} = (([[1|2]])^{1/6})^{t}, a factor b = ([[1|2]])^{1/6} per unit of time.
    because: A power of a power.
  - do: k = ln b = [[ln 0.5|6]] = [[−ln 2|6]] ≈ −0.1155245.
    because: The power rule for logarithms.
  - do: A₀ · ([[1|2]])^{t/6} = A₀e^{−(ln 2)t/6} ≈ A₀e^{−0.1155t}.
    because: Write the model in base e; the decimal is rounded.
  a: A₀e^{−(ln 2)t/6} ≈ A₀e^{−0.1155t}
  check: 'At t = 6: e^{−(ln 2) · 6/6} = e^{−ln 2} = [[1|2]], half, as a 6-unit half-life gives.'
  id: college-algebra/exponential-and-logarithmic-models/an-exponential-model-in-base-e/ladder/rung-4-a-half-life-in-base-e
```

## Flash cards

```quarry-flash
- q: Write 5^{t} in base e.
  a: e^{(ln 5)t} ≈ e^{1.6094t}.
  id: college-algebra/exponential-and-logarithmic-models/an-exponential-model-in-base-e/flash/write-5-t-in-base-e
- q: What factor per unit of time does e^{−0.3t} give?
  a: e^{−0.3} ≈ 0.7408, a decay of about 25.92% per unit.
  id: college-algebra/exponential-and-logarithmic-models/an-exponential-model-in-base-e/flash/what-factor-per-unit-of-time
- q: Is k positive or negative for 7 · 0.9^{t}?
  a: 'Negative: ln 0.9 ≈ −0.1054.'
  id: college-algebra/exponential-and-logarithmic-models/an-exponential-model-in-base-e/flash/is-k-positive-or-negative-for
```
