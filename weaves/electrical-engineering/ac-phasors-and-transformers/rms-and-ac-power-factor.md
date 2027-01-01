---
id: "12310235-4cbc-58ab-b91e-dcd0fcc175e1"
slug: rms-and-ac-power-factor
title: RMS values and AC power factor
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/ac-phasors-and-transformers/rms-and-ac-power-factor
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# RMS values and AC power factor

## In plain words

How strong is a voltage that swings evenly about zero? Its average is zero, yet it warms a resistor whichever way it pushes, so heat is the fair measure. The **RMS value** of a voltage or current is the steady DC value that would make the same heat, on average, in the same resistor. A sinusoid with a peak of 17 V heats a resistor about as much as 12 V of DC. In a resistor, voltage and current peak together and every volt times ampere is delivered. In a load with a coil or a capacitor they usually peak at different moments, and then for part of each cycle the load hands energy back. The **power factor** is the share of RMS volts times RMS amperes that is delivered.

## Picture

```quarry-visual
kind: graph
params:
  fn: cos
  A: 0.5
  w: 2
  phi: 0
  B: 0.5
  xr:
  - 0
  - 6.6
  yr:
  - -0.25
  - 1.25
  marks:
  - midline
caption: The square of cos(ωt), with ωt across. It is a wave between 0 and 1 centered on ½, so its average is ½ and the RMS value is 1 ÷ √2 ≈ 0.707 of the peak.
```

![The graph of y = 0.5 cos 2x + 0.5 for x from 0 to 6.6, with the midline marked.](./assets/diagrams/rms-and-ac-power-factor-picture-1.svg)

![The graph of y = 0.5 cos 2x + 0.5 for x from 0 to 6.6, with the midline marked.](./assets/diagrams/rms-and-ac-power-factor-picture-2.svg)

## Why it works

The power in a resistor is [[v²|R]], so equal average heating means equal averages of v². Since cos²x = [[1 + cos 2x|2]], and the cos 2x part averages to zero over a cycle, the average of cos²x is [[1|2]]. The average of V_{m}² cos²(ωt) is then [[V_{m}²|2]], and its root is [[V_{m}|√{2}]]. For any load, the product of a voltage cosine and a current cosine θ apart is a constant, [[V_{m}I_{m}|2]] cos θ, plus a wave at 2ω that averages to zero. The constant is the average power.

## The rule

For a sinusoid with peak V_{m}, the RMS value is V_{rms} = [[V_{m}|√{2}]]. For any periodic voltage with period T, V_{rms} = √{[[1|T]] ∫ v(t)² dt}, with the integral taken over one period. When v and i are sinusoids of one frequency, the average power is P = V_{rms}I_{rms} cos θ, in watts, where θ is the voltage's angle minus the current's angle, brought between −180° and 180° by a full turn if it lies outside. The power factor is cos θ, called lagging when the current lags (θ > 0) and leading when it leads (θ < 0). For a load with no source inside, θ is the angle of its impedance Z.

## How to do it

1. Change peaks to RMS values: divide by √{2} for a sinusoid. For any other shape, square it, average over one period, and take the root.
2. Find θ: the voltage's angle minus the current's, or the angle of the load's Z. Add or take off 360° if it lies outside −180° to 180°.
3. Compute P = V_{rms}I_{rms} cos θ.
4. State the power factor with its word. A load whose reactance is positive, like a coil, lags. One whose reactance is negative, like a capacitor, leads.
5. Check with P = I_{rms}²R, where R is the real part of Z. The two must agree.

## Worked example

```quarry-example
id: electrical-engineering/ac-phasors-and-transformers/rms-and-ac-power-factor/example
title: The coil of a small valve
q: The coil of a small valve has the impedance 15 + j8 Ω at the frequency of its supply, which gives v(t) = 8.5√{2} cos(ωt) V. Find the RMS current, the average power and the power factor.
steps:
- do: The peak is 8.5√{2} V, so V_{rms} = 8.5 V.
  because: A sinusoid's RMS value is its peak divided by √{2}.
- do: The size of Z is √{15² + 8²} = 17 Ω, so I_{rms} = 8.5 ÷ 17 = 0.5 A.
  because: V = ZI holds for sizes, and dividing both sides by √{2} turns peaks into RMS values.
- do: cos θ = [[15|17]] ≈ 0.882, lagging.
  because: θ is the angle of Z, whose cosine is the real part over the size. The +j8 is a coil's sign, so the current lags.
- do: P = 8.5 · 0.5 · [[15|17]] = 3.75 W.
  because: "8.5 · 0.5 = 4.25, and 4.25 · 15 ÷ 17 = 3.75."
a: I_{rms} = 0.5 A, P = 3.75 W, power factor ≈ 0.882 lagging
check: 'Only the 15 Ω part turns electrical energy into heat: I_{rms}²R = 0.5² · 15 = 3.75 W. The reactance is +8 Ω, a coil''s, so the current lags.'
```

## The trap

Multiplying peaks as if they were RMS values. V_{m}I_{m} cos θ is twice the average power, because each peak is √{2} times its RMS value. Decide first which kind of value you hold, and write RMS beside it.

## Other ways to see it

```quarry-ways
- label: As square, average, root
  text: 'Take a voltage that sits at 4 V half the time and at −2 V the other half. Its average is 1 V, which says little about heat. Square it: 16 and 4, both positive. Average the squares: 10. Take the root: √{10} ≈ 3.16 V. The name RMS lists these steps backward: the root of the mean of the squares.'
- label: As a wave of power
  text: 'Multiply v(t) by i(t) at every moment and plot the result. It is a wave at twice the frequency, and its midline is the average power. When the current lags by 60°, part of the wave dips below zero: there the load gives energy back. The midline sits at cos 60° = 0.5 of the RMS volts times amperes.'
  visual:
    kind: graph
    params:
      fn: cos
      A: 1
      w: 2
      phi: 1.0472
      B: 0.5
      xr:
      - 0
      - 6.2832
      yr:
      - -1
      - 2
      marks:
      - midline
    caption: Power over one cycle of the voltage, 2π across, when the current lags by 60°, with 1 standing for RMS volts times RMS amperes. The midline is 0.5, and the dips below zero are energy handed back.
- label: As an angle
  text: 'Draw the voltage''s arrow and the current''s arrow. Only the part of the current that points along the voltage does lasting work, and that part is I cos θ. With no angle between them the power factor is 1. At a right angle it is 0: current flows, and on average nothing is delivered.'
```

## Common mistakes

```quarry-counter
- wrong: A square wave that jumps between +5 V and −5 V has an RMS value of 5 ÷ √{2} ≈ 3.54 V.
  why: Its square is 25 V² at every moment, so the average of the square is 25 V². The √{2} comes from the shape of a sinusoid, and this wave has another shape.
  right: V_{rms} = √{25} = 5 V.
- wrong: A coil with 8.5 V RMS across it that takes 0.5 A RMS must use 4.25 W.
  why: The product counts every volt times ampere as delivered. The voltage and the current peak at different moments, and some energy goes back.
  right: Multiply by the power factor. With 15 + j8 Ω it is [[15|17]], which gives 3.75 W.
```

## Tips

- Read RMS from right to left: square, mean, root.
- Unless the power factor is 1, say lagging or leading. The cosine of 30° and of −30° is the same, so the number alone hides which one you have.
- An RMS value is never smaller than the size of the average. If yours is, look for a slip.
- The 120 V or 230 V of a wall outlet is an RMS value, so its peak is about 170 V or 325 V. Keep outlets to paper: that voltage can kill.

## Reminders

```quarry-remind
- skill: Impedance and AC steady state
  text: Z = [[V|I]], so the angle of Z is the voltage's angle minus the current's angle.
- skill: The average of a function
  text: The average of a function over one period is its integral over the period, divided by the period.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/ac-phasors-and-transformers/rms-and-ac-power-factor/ladder/rung-1-from-peak-to-power
  title: 'Rung 1: from peak to power'
  q: A headphone that acts like a 32 Ω resistor gets a sinusoid with a peak of 1.2 V. Find the RMS voltage and the average power.
  steps:
  - do: V_{rms} = [[1.2|√{2}]] ≈ 0.849 V.
    because: Divide a sinusoid's peak by √{2}.
  - do: P = [[V_{rms}²|R]] = [[0.72|32]] = 0.0225 W.
    because: V_{rms}² = [[1.2²|2]] = 0.72, and a resistor's power factor is 1.
  a: V_{rms} ≈ 0.849 V and P = 22.5 mW
  check: 'At the voltage''s peak the power is 1.2² ÷ 32 = 0.045 W, and a squared sinusoid averages half of its largest value: 0.0225 W.'
- id: electrical-engineering/ac-phasors-and-transformers/rms-and-ac-power-factor/ladder/rung-2-a-wave-that-is-no-sinusoid
  title: 'Rung 2: a wave that is no sinusoid'
  q: A voltage is 6 V for the first 1 ms of every 4 ms and 0 V for the rest. Find its average and its RMS value.
  steps:
  - do: 'Average: 6 · [[1|4]] = 1.5 V.'
    because: The voltage is on for a quarter of each period.
  - do: 'Average of the square: 36 · [[1|4]] = 9 V².'
    because: The square is 36 V² for a quarter of the period and 0 for the rest.
  - do: V_{rms} = √{9} = 3 V.
    because: The root undoes the squaring. The √{2} rule does not apply, because the wave is not a sinusoid.
  a: The average is 1.5 V and the RMS value is 3 V
  check: In a 1 Ω resistor the pulses give 36 W for a quarter of the time, 9 W on average, and 3 V of DC gives 3² ÷ 1 = 9 W.
- id: electrical-engineering/ac-phasors-and-transformers/rms-and-ac-power-factor/ladder/rung-3-from-the-two-waves
  title: 'Rung 3: from the two waves'
  q: A load has v(t) = 20 cos(ωt + 10°) V across it and takes i(t) = 0.6 cos(ωt + 55°) A. Find its average power and power factor.
  steps:
  - do: θ = 10° − 55° = −45°.
    because: Voltage angle minus current angle. It is negative, so the current leads.
  - do: V_{rms}I_{rms} = [[20|√{2}]] · [[0.6|√{2}]] = 6.
    because: The two factors of √{2} together divide by 2.
  - do: P = 6 cos(−45°) = 3√{2} ≈ 4.24 W.
    because: cos(−45°) = cos 45° = [[√{2}|2]].
  a: P ≈ 4.24 W, power factor ≈ 0.707 leading
  check: The size of Z is 20 ÷ 0.6 = [[100|3]] Ω, so its real part is [[100|3]] cos 45° ≈ 23.57 Ω. With I_{rms}² = 0.18 A² that gives 0.18 · 23.57 ≈ 4.24 W. The current's 55° is ahead of the voltage's 10°, so it leads.
- id: electrical-engineering/ac-phasors-and-transformers/rms-and-ac-power-factor/ladder/rung-4-back-to-the-impedance
  title: 'Rung 4: back to the impedance'
  q: A load takes 18 W from a 24 V RMS supply at a power factor of 0.6 lagging. Find its RMS current and its impedance.
  steps:
  - do: I_{rms} = [[18|24 · 0.6]] = 1.25 A.
    because: Solve P = V_{rms}I_{rms} cos θ for the current.
  - do: The size of Z is 24 ÷ 1.25 = 19.2 Ω.
    because: Sizes obey Ohm's law, and RMS values may be used on both sides.
  - do: cos θ = 0.6 and the current lags, so sin θ = +0.8, and Z = 19.2(0.6 + j0.8) = 11.52 + j15.36 Ω.
    because: sin²θ = 1 − 0.36 = 0.64. Lagging means a positive angle, so take the positive root.
  a: I_{rms} = 1.25 A and Z = 11.52 + j15.36 Ω
  check: I_{rms}²R = 1.25² · 11.52 = 18 W. The angle of Z is arctan([[15.36|11.52]]) ≈ 53.1°, positive as for a coil, and cos 53.1° ≈ 0.6.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/ac-phasors-and-transformers/rms-and-ac-power-factor/flash/what-does-an-rms-voltage-of
  q: What does an RMS voltage of 5 V tell you?
  a: It heats a resistor, on average, as much as 5 V of steady DC.
- id: electrical-engineering/ac-phasors-and-transformers/rms-and-ac-power-factor/flash/average-power-from-rms-values-and
  q: Average power from RMS values and the angle θ?
  a: P = V_{rms}I_{rms} cos θ, with θ the voltage's angle minus the current's.
- id: electrical-engineering/ac-phasors-and-transformers/rms-and-ac-power-factor/flash/a-load-has-a-power-factor
  q: A load has a power factor of 0. What does that say?
  a: Voltage and current are a quarter cycle apart. Current flows, but on average no energy is delivered.
```
