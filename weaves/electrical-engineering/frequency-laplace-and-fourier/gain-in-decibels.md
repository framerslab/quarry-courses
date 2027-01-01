---
id: de36325e-2a08-59b8-ac22-a46cf146d85d
slug: gain-in-decibels
title: Gain in decibels
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/frequency-laplace-and-fourier/gain-in-decibels
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Gain in decibels

## In plain words

A decibel scale turns "how many times larger" into steps that you can add. A piano does this with pitch. Each octave to the right doubles the frequency, so equal distances on the keyboard stand for equal ratios. In a circuit the ratio you care about is the **gain**: the size of the output voltage divided by the size of the input voltage. Gain is often counted in **decibels**, written dB. A gain of 1 is 0 dB, a gain of 10 is 20 dB, and a gain of 100 is 40 dB. A gain below 1 is a negative number of decibels. When one stage feeds another, their gains multiply and their decibels add.

## Picture

```quarry-visual
kind: fntable
params:
  in: gain
  out: dB
  x:
  - "0.01"
  - "0.1"
  - "0.5"
  - "0.707"
  - "1"
  - "2"
  - "10"
  - "100"
  "y":
  - −40
  - −20
  - −6
  - −3
  - "0"
  - "6"
  - "20"
  - "40"
caption: Voltage gains and their decibels, rounded. Each factor of 10 is 20 dB, and each factor of 2 is about 6 dB.
```

![A table of the inputs gain and the outputs dB: 0.01 gives −40, 0.1 gives −20, 0.5 gives −6, 0.707 gives −3, 1 gives 0, 2 gives 6, 10 gives 20 and 100 gives 40.](./assets/diagrams/gain-in-decibels-picture-1.svg)

## Why it works

The 20 comes from power. A bel is the base-ten logarithm of a ratio of two powers, and a decibel is a tenth of a bel, so a power ratio r is 10 log_{10} r decibels. In a given resistance, power goes as the square of the voltage. A voltage ratio g is then a power ratio g², and 10 log_{10} g² = 20 log_{10} g, because the logarithm of a square is twice the logarithm. The adding has one cause too: log_{10}(ab) = log_{10} a + log_{10} b, so a product of gains becomes a sum.

## The rule

A voltage gain g > 0 is 20 log_{10} g decibels. A power ratio r > 0 is 10 log_{10} r decibels. To go back from G decibels, the voltage gain is 10^{G/20} and the power ratio is 10^{G/10}. The two rules give one and the same number when both voltages are across equal resistances. In a chain, gains multiply and decibels add, as long as each gain is measured with the next stage connected.

## How to do it

1. Divide the output by the input, both as peaks or both as RMS values. That is the gain.
2. Take its base-ten logarithm and multiply by 20. For a ratio of two powers, multiply by 10.
3. Check the sign: above 1 gives plus, below 1 gives minus.
4. For stages in a row, add their decibels.
5. To return to a plain number, divide the decibels by 20 for a voltage gain, or by 10 for a power ratio, and raise 10 to the result.

## Worked example

```quarry-example
id: electrical-engineering/frequency-laplace-and-fourier/gain-in-decibels/example
title: From a record player's pickup
q: The pickup of a record player gives 4 mV. A first amplifier makes that 50 times larger, the volume knob lets a fifth of it through, and a second amplifier adds 26 dB. Each figure was measured with the next stage connected. Find the total gain in decibels and the final voltage.
steps:
- do: 'First amplifier: 20 log_{10} 50 ≈ 34.0 dB.'
  because: A gain of 50 is above 1, so its decibels are positive.
- do: 'Volume knob: 20 log_{10} 0.2 ≈ −14.0 dB.'
  because: A fifth is a gain of 0.2, which is below 1.
- do: 'Total: 34.0 − 14.0 + 26 = 46.0 dB.'
  because: The stages form a chain, so their decibels add.
- do: The gain is 10^{46/20} = 10^{2.3} ≈ 200, so the final voltage is 200 · 4 mV = 0.8 V.
  because: Dividing by 20 and raising 10 to the result undoes the logarithm.
a: "46 dB, and about 0.8 V"
check: 'With plain numbers: 50 · 0.2 = 10, and 26 dB is a gain of about 20, so the total gain is about 200, and 200 · 4 mV = 0.8 V.'
```

## The trap

Using 10 for a voltage ratio. A voltage gain of 10 is 20 dB, not 10 dB. The 10 belongs to ratios of power. Ask first what was divided by what, volts by volts or watts by watts.

## Other ways to see it

```quarry-ways
- label: As a ruler for ratios
  text: On a ruler, each centimeter adds the same length. On a decibel scale, each 20 dB multiplies by the same factor, 10, and each 6 dB multiplies by about 2. So 26 dB is 20 + 6, which is ten times and then twice, a gain of about 20. And 14 dB is 20 − 6, ten times and then half, a gain of about 5.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Start
        - gain 1, 0 dB
      - - Times 10
        - gain 10, 20 dB
      - - Then times 2
        - gain 20, 26 dB
    caption: 'Multiply the gains and add the decibels: 10 · 2 = 20, and 20 + 6 = 26.'
- label: As power in one load
  text: 'Ask how much more power a fixed load gets. Ten times the power is 10 dB, and twice the power is about 3 dB. Now double the voltage. It drives twice the current as well, so the power is four times as large: 3 + 3 = 6 dB. Ten times the voltage drives ten times the current. That is a hundred times the power, 10 + 10 = 20 dB. So a ratio of volts counts double.'
```

## Common mistakes

```quarry-counter
- wrong: A stage with 0 dB has no output.
  why: "0 dB is a gain of 1, because 10⁰ = 1. No output at all would be a gain of 0, and 0 has no logarithm."
  right: The output is as large as the input.
- wrong: Two stages of 20 dB each make 400 dB.
  why: The gains multiply, 10 · 10 = 100. The decibels are logarithms, and logarithms add.
  right: "20 + 20 = 40 dB."
```

## Tips

- Ten times is 20 dB, and twice is about 6 dB.
- A minus sign in front of decibels means smaller. It does not mean that the wave is upside down.
- −3 dB is a voltage gain of about 0.707 and a power ratio of about a half.

## Reminders

```quarry-remind
- skill: Base-ten logarithms
  text: 'log_{10} x is the power of ten that makes x: log_{10} 1,000 = 3, and log_{10} 0.1 = −1.'
- skill: RMS values and AC power factor
  text: For sinusoids, peak ÷ peak and RMS ÷ RMS give the same ratio, because both peaks are divided by √{2}.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/frequency-laplace-and-fourier/gain-in-decibels/ladder/rung-1-a-loss-in-decibels
  title: 'Rung 1: a loss in decibels'
  q: At the far end of a long cable, 30 mV is left of a 600 mV signal. Write its gain in decibels.
  steps:
  - do: The gain is 30 ÷ 600 = 0.05.
    because: Output divided by input.
  - do: "20 log_{10} 0.05 ≈ 20 · (−1.301) ≈ −26.0 dB."
    because: It is a voltage ratio, so multiply by 20.
  a: About −26.0 dB
  check: "0.05 is a tenth and then a half: −20 − 6 = −26 dB."
- id: electrical-engineering/frequency-laplace-and-fourier/gain-in-decibels/ladder/rung-2-back-from-decibels
  title: 'Rung 2: back from decibels'
  q: The label on a small amplifier says 34 dB. Its input is 6 mV. What is its output?
  steps:
  - do: The gain is 10^{34/20} = 10^{1.7} ≈ 50.1.
    because: Divide by 20, then raise 10 to that power.
  - do: The output is 50.1 · 6 mV ≈ 0.30 V.
    because: The gain multiplies the input.
  a: About 0.30 V
  check: "34 = 40 − 6, so the gain is about 100 ÷ 2 = 50, and 50 · 6 mV = 0.3 V."
- id: electrical-engineering/frequency-laplace-and-fourier/gain-in-decibels/ladder/rung-3-power-and-voltage-agree
  title: 'Rung 3: power and voltage agree'
  q: The power into one small loudspeaker rises from 0.6 W to 1.5 W. How many decibels is that, and by what factor did the voltage across the loudspeaker rise? Treat the loudspeaker as a fixed resistance.
  steps:
  - do: The power ratio is 1.5 ÷ 0.6 = 2.5, and 10 log_{10} 2.5 ≈ 3.98 dB.
    because: A ratio of powers takes the 10.
  - do: The voltage ratio is √{2.5} ≈ 1.58.
    because: In a fixed resistance, power goes as the square of the voltage.
  a: About 3.98 dB, with about 1.58 times the voltage
  check: 'From the voltage: 20 log_{10} √{2.5} ≈ 3.98 dB, the same number.'
- id: electrical-engineering/frequency-laplace-and-fourier/gain-in-decibels/ladder/rung-4-the-missing-stage
  title: 'Rung 4: the missing stage'
  q: A chain of three stages must have 40 dB in all. The first has a gain of 25, and the last loses 5 dB. What must the middle stage have, in decibels and as a plain gain?
  steps:
  - do: 'First stage: 20 log_{10} 25 ≈ 27.96 dB.'
    because: Turn every stage into decibels before you add.
  - do: 'Middle stage: 40 − 27.96 + 5 = 17.04 dB.'
    because: The three must add to 40, and the last one is −5.
  - do: Its gain is 10^{17.04/20} ≈ 7.11.
    because: Divide by 20 and raise 10 to that power.
  a: About 17.0 dB, a gain of about 7.11
  check: "5 dB down is a gain of 10^{−0.25} ≈ 0.562, and 25 · 7.11 · 0.562 ≈ 100, which is 40 dB."
```

## Flash cards

```quarry-flash
- id: electrical-engineering/frequency-laplace-and-fourier/gain-in-decibels/flash/a-voltage-gain-of-1-2
  q: A voltage gain of [[1|√{2}]], in decibels?
  a: About −3 dB.
- id: electrical-engineering/frequency-laplace-and-fourier/gain-in-decibels/flash/a-stage-of-12-db-feeds
  q: A stage of 12 dB feeds a stage of −18 dB. The total gain, as a plain number?
  a: 'About a half: 12 − 18 = −6 dB.'
- id: electrical-engineering/frequency-laplace-and-fourier/gain-in-decibels/flash/why-20-for-volts-and-10
  q: Why 20 for volts and 10 for watts?
  a: Power goes as the square of the voltage, and the logarithm of a square is twice the logarithm.
```
