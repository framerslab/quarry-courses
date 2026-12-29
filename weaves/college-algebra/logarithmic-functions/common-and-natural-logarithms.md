---
id: d500b8eb-a32c-5390-b5c6-f80cac64dfe4
slug: common-and-natural-logarithms
title: Common and natural logarithms
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: college-algebra/logarithmic-functions/common-and-natural-logarithms
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Common and natural logarithms

## In plain words

Two bases are used so often that they have their own names and their own calculator keys. The **common logarithm** has base 10 and is written log x with no base shown: log 1,000 = 3. The **natural logarithm** has base e ≈ 2.718 and is written ln x: ln e = 1. They are like the two most-used tools on a workbench, kept within reach while the others stay in the drawer: a calculator's LOG key gives log x and its LN key gives ln x.

## Picture

```quarry-visual
kind: fntable
params:
  in: x
  out: log x
  x:
  - "0.01"
  - "0.1"
  - 1
  - 10
  - 100
  "y":
  - -2
  - -1
  - 0
  - 1
  - 2
caption: 'Common logarithms of powers of 10: each value is the exponent.'
```

![A table of the inputs x and the outputs log x: 0.01 gives −2, 0.1 gives −1, 1 gives 0, 10 gives 1 and 100 gives 2.](./assets/diagrams/common-and-natural-logarithms-picture-1.svg)

## Why it works

Common and natural logarithms are the logarithms of the last two lessons with the base 10 or e filled in, so every fact holds for them: log 1 = ln 1 = 0, log 10 = 1, ln e = 1, log 10^{x} = x and ln e^{x} = x. The calculator keys exist because these two bases are the ones science, finance and engineering use most.

## The rule

log x = log_{10} x and ln x = log_{e} x, each for x > 0. For every real x, log 10^{x} = x and ln e^{x} = x; for x > 0, 10^{log x} = x and e^{ln x} = x.

## How to do it

1. Read log with no base as base 10, and ln as base e.
2. For an input that is a power of the base, read the exponent: log 10⁴ = 4, ln e^{−2} = −2.
3. Otherwise use the LOG or LN key.
4. Check by raising the base to the answer: 10^{answer} or e^{answer} should give back the input.

## Worked example

```quarry-example
title: Look up and check
q: 'Find log 45 and ln 45 to four decimal places, and check each. In plain words: use the LOG and LN keys, then raise each base to its answer.'
steps:
- do: log 45 ≈ 1.6532.
  because: The LOG key gives the common logarithm, rounded to four decimals.
- do: ln 45 ≈ 3.8067.
  because: The LN key gives the natural logarithm.
- do: "10^{1.6532125} ≈ 45 and e^{3.8066625} ≈ 45."
  because: Raising each base to its answer kept to seven decimals gives about 44.99999857 and 45.00000046, both 45.0000 to four decimals.
a: |-
  log 45 ≈ 1.6532
  ln 45 ≈ 3.8067
check: Rounded to four decimals, 1.6532125 is 1.6532 and 3.8066625 is 3.8067; and 10^{1.6532125} ≈ 45.0000 and e^{3.8066625} ≈ 45.0000.
id: college-algebra/logarithmic-functions/common-and-natural-logarithms/example
```

## The trap

Reading log x as base e, or ln x as base 10. In this unit log with no base is base 10 and ln is base e: log 100 = 2, but ln 100 ≈ 4.605.

## Other ways to see it

```quarry-ways
- label: With small numbers
  text: log 100 = 2 because 10² = 100. log 0.1 = −1 because 10^{−1} = 0.1. ln 1 = 0 because e⁰ = 1. ln e² = 2 because the natural logarithm undoes a power of e.
  visual:
    kind: note
    params:
      lines:
      - log 100 = 2
      - log 0.1 = −1
      - ln 1 = 0
      - ln e² = 2
    caption: log x means log_{10} x; ln x means log_{e} x
- label: With a calculator
  text: log 500 ≈ 2.69897, so 10^{2.69897} ≈ 500. ln 7 ≈ 1.94591, so e^{1.94591} ≈ 7. Raising the base to the calculator's rounded answer brings back the input approximately, which is a quick check on any logarithm you look up.
- label: Where you meet them
  text: 'Base 10 matches how numbers are written, so the common logarithm tells how many digits a number has: for x ≥ 1, the digits before the decimal point number one more than the whole part of log x, so a number with 4 digits before the point has a common logarithm from 3 up to but not including 4. Base e matches continuous growth, so the natural logarithm undoes the e^{rt} of the last unit''s continuous compounding.'
```

## Common mistakes

```quarry-counter
- wrong: ln 100 = 2.
  why: ln has base e, and e² ≈ 7.39, not 100.
  right: log 100 = 2; ln 100 ≈ 4.605.
- wrong: log (−5) ≈ 0.699.
  why: "0.699 is about log 5. No power of 10 is negative."
  right: log (−5) has no real value.
```

## Tips

- log is base 10; ln is base e.
- Check a logarithm by raising its base to the answer.
- Digits before the point minus 1 is the whole part of log x for x ≥ 1.

## Reminders

```quarry-remind
- skill: The number e
  text: e ≈ 2.718281828, the base of continuous growth.
- skill: Same base undoes
  text: log_{b} (b^{x}) = x and b^{log_{b} x} = x for x > 0.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: a power of 10'
  q: Find log 10,000.
  steps:
  - do: "10,000 = 10⁴."
    because: Four zeros, four factors of 10.
  - do: log 10,000 = 4.
    because: The common logarithm of 10⁴ is 4.
  a: "4"
  check: "10⁴ = 10,000."
  id: college-algebra/logarithmic-functions/common-and-natural-logarithms/ladder/rung-1-a-power-of-10
- title: 'Rung 2: a power of e'
  q: Find ln e^{−3}.
  steps:
  - do: ln e^{−3} = −3.
    because: The natural logarithm undoes a power of e.
  - do: The value is negative, which is allowed.
    because: A logarithm's input must be positive, and e^{−3} ≈ 0.0498 is positive; its value may be negative.
  a: −3
  check: e^{−3} ≈ 0.0498, and e raised to −3 gives it back.
  id: college-algebra/logarithmic-functions/common-and-natural-logarithms/ladder/rung-2-a-power-of-e
- title: 'Rung 3: a decimal input'
  q: Find log 0.004 to four decimal places.
  steps:
  - do: log 0.004 ≈ −2.3979.
    because: Use the LOG key.
  - do: The answer lies between −3 and −2.
    because: "0.004 lies between 10^{−3} = 0.001 and 10^{−2} = 0.01."
  a: −2.3979
  check: "10^{−2.3979400} ≈ 0.004."
  id: college-algebra/logarithmic-functions/common-and-natural-logarithms/ladder/rung-3-a-decimal-input
- title: 'Rung 4: undo e'
  q: Simplify e^{ln 12} and ln e^{0.05}.
  steps:
  - do: e^{ln 12} = 12.
    because: e raised to the power that makes 12 gives 12.
  - do: ln e^{0.05} = 0.05.
    because: ln undoes a power of e.
  a: "12 and 0.05"
  check: ln 12 ≈ 2.48491 and e^{2.48491} ≈ 12.000; e^{0.05} ≈ 1.05127 and ln 1.05127 ≈ 0.05000.
  id: college-algebra/logarithmic-functions/common-and-natural-logarithms/ladder/rung-4-undo-e
```

## Flash cards

```quarry-flash
- q: What base does log x have when no base is written?
  a: "10."
  id: college-algebra/logarithmic-functions/common-and-natural-logarithms/flash/what-base-does-log-x-have
- q: What is ln e?
  a: "1, because e¹ = e."
  id: college-algebra/logarithmic-functions/common-and-natural-logarithms/flash/what-is-ln-e
- q: Simplify e^{ln 9}.
  a: "9."
  id: college-algebra/logarithmic-functions/common-and-natural-logarithms/flash/simplify-e-ln-9
```
