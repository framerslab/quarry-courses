---
id: "927103a8-b3d8-5506-b7d0-33065244c3ee"
slug: impedance-and-ac-steady-state
title: Impedance and AC steady state
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/ac-phasors-and-transformers/impedance-and-ac-steady-state
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Impedance and AC steady state

## In plain words

Under an alternating voltage, every part limits the current and may also shift it in time. A resistor's current keeps step with the voltage. An inductor is a coil that resists change, so its current falls behind. A capacitor's voltage builds up only as current brings charge, so its current runs ahead. **Impedance** packs both effects into one complex number: its size is the volts needed for each ampere, and its angle says how far the current runs behind the voltage. Feed a circuit one sinusoid until the switching-on effects die out. What remains is the **sinusoidal steady state**, in which every voltage and current keeps the source's frequency. There each part obeys V = ZI, Ohm's law with complex numbers, so the methods for resistor circuits work again.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Part
  - Z
  - Current
  rows:
  - - Resistor
    - R
    - in step
  - - Coil
    - jωL
    - lags 90°
  - - Capacitor
    - "1/(jωC)"
    - leads 90°
  focus: []
caption: The three impedances, and when each part's current peaks compared with its voltage.
```

![Values compared in marked rows](./assets/diagrams/impedance-and-ac-steady-state-picture-1.svg)

## Why it works

In steady state every voltage and current is a sinusoid at the source's ω, so each has a phasor, and a time derivative multiplies a phasor by jω. Replacing [[d|dt]] with jω turns v = L[[di|dt]] into V = jωLI, and i = C[[dv|dt]] into I = jωCV. In both parts the ratio of V to I is now a fixed number, as it is for a resistor. Kirchhoff's laws are sums, and sums of sinusoids go to sums of phasors. Those laws and one fixed ratio for each part are all that the DC methods ever needed.

## The rule

The impedance of a part is Z = [[V|I]] = R + jX, in ohms, where R is its resistance and X its **reactance**. A resistor has Z = R, an inductor Z = jωL, and a capacitor Z = [[1|jωC]] = −[[j|ωC]]. Impedances in series add. In parallel their reciprocals add. The reciprocal of an impedance, Y = [[1|Z]], in siemens, is its **admittance**. Kirchhoff's laws, dividers, nodal and mesh analysis and Thevenin equivalents all hold with Z in place of R. The current is taken into the end where the voltage is marked +, and no coil's field reaches another coil. The lesson on mutual inductance adds that case.

## How to do it

1. Read ω from the source. If you are given a frequency f in hertz, ω = 2πf. Write the source as a phasor.
2. Replace each inductor with jωL and each capacitor with −[[j|ωC]]. Leave each resistor as R.
3. Solve the circuit as you would solve resistors: combine, divide, or write node or mesh equations, now with complex numbers.
4. Write the answer as peak ∠ angle, and then as a cosine at the same ω.
5. Check the sign of the angle: the current from the source lags the voltage when X > 0 and leads it when X < 0.

## Worked example

```quarry-example
id: electrical-engineering/ac-phasors-and-transformers/impedance-and-ac-steady-state/example
title: A resistor and a capacitor in series
q: A source v(t) = 6.5 cos(2,000t) V drives a 120 Ω resistor in series with a 10 μF capacitor. In steady state, what are the current and the capacitor's voltage?
steps:
- do: The capacitor's impedance is −[[j|(2,000)(10 × 10^{−6})]] = −[[j|0.02]] = −j50 Ω.
  because: ω = 2,000 rad/s is read from the source.
- do: In series, Z = 120 − j50 Ω. Its size is √{120² + 50²} = 130 Ω and its angle is −arctan([[50|120]]) ≈ −22.6°.
  because: Impedances in series add. The negative angle comes from the capacitor.
- do: I = [[6.5 ∠ 0°|130 ∠ −22.6°]] = 0.05 ∠ 22.6° A, which is 50 mA.
  because: 'V = ZI, so divide the sizes and subtract the angles: 0° − (−22.6°) = 22.6°.'
- do: V_{C} = (50 ∠ −90°)(0.05 ∠ 22.6°) = 2.5 ∠ −67.4° V.
  because: The same current runs through both parts, and −j50 is 50 ∠ −90°.
a: |-
  i(t) ≈ 50 cos(2,000t + 22.6°) mA
  v_{C}(t) ≈ 2.5 cos(2,000t − 67.4°) V
check: The resistor has 120 · 0.05 = 6 V across it, in step with the current, and so at right angles to the capacitor's 2.5 V. By Pythagoras √{6² + 2.5²} = √{42.25} = 6.5 V, the source. The current leads the source, as it does with a capacitor.
visual:
  kind: vector_plane
  params:
    arrows:
    - - 0
      - 0
      - 12
      - 0
      - "120"
    - - 12
      - 0
      - 12
      - -5
      - "50"
    - - 0
      - 0
      - 12
      - -5
      - Z
    guides: []
    angle:
    - - 0
      - 2
      - θ
  caption: One square is 10 Ω. 120 Ω east and 50 Ω south end 130 Ω from the start, at θ ≈ −22.6°.
```

## The trap

Adding the sizes of impedances that point in different directions. A 120 Ω resistor in series with 50 Ω of reactance makes 130 Ω, not 170 Ω. Add the complex numbers first, and take the size last.

## Other ways to see it

```quarry-ways
- label: As a map
  text: Resistance points east. The impedance of a coil points north and that of a capacitor points south. Walk the parts of a series circuit one after another, and the straight line from start to finish is the total impedance. East and north are at right angles, so sizes combine by the Pythagorean theorem and not by adding.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 4
        - 0
        - "4"
      - - 4
        - 0
        - 4
        - 2
        - "2"
      - - 4
        - 2
        - 4
        - -3
        - "5"
      - - 0
        - 0
        - 4
        - -3
        - Z
      guides: []
      angle:
      - - 0
        - 3
        - θ
    caption: 'In ohms: 4 east, 2 north for a coil, then 5 south for a capacitor. The trip ends at Z = 4 − j3, which is 5 Ω from the start.'
- label: At very low and very high frequency
  text: 'Let ω fall toward 0, where the voltage is steady. A coil''s jωL falls to 0, like a plain wire, and a capacitor''s [[1|ωC]] grows without limit, like a gap in the wire. Raise ω far enough and the two trade places. This gives a quick test of any AC answer: put in the extremes and ask whether the circuit makes sense.'
  visual:
    kind: value_rows
    params:
      headings:
      - Part
      - Low ω
      - High ω
      rows:
      - - Resistor
        - R
        - R
      - - Coil
        - wire
        - gap
      - - Capacitor
        - gap
        - wire
      focus:
      - 2
      - 3
    caption: A coil acts like a wire at very low ω and like a gap at very high ω. A capacitor does the opposite.
- label: As a race of peaks
  text: A capacitor's current is C times the slope of its voltage. A sinusoid is steepest where it crosses zero and flat at its peak. So the current peaks a quarter cycle before the voltage does, and is zero when the voltage peaks. A coil's voltage is L times the slope of its current, so there the voltage leads by the same quarter cycle.
```

## Common mistakes

```quarry-counter
- wrong: '[[1|jωC]] = [[j|ωC]].'
  why: 'Moving j from the bottom to the top changes its sign, because [[1|j]] = −j: multiply j by −j and you get 1.'
  right: '[[1|jωC]] = −[[j|ωC]], so a capacitor''s reactance is negative.'
- wrong: In a series circuit with peaks of 4 V across the resistor, 9 V across the coil and 6 V across the capacitor, the source must have a peak of 19 V.
  why: One current runs through all three. The coil's voltage leads it by 90° and the capacitor's lags it by 90°, so those two point opposite ways.
  right: The source has √{4² + (9 − 6)²} = 5 V. A part can have more voltage across it than the source gives.
- wrong: The impedance 3 + j4 Ω stands for a resistance that swings like 5 cos(ωt + 53.1°) Ω.
  why: An impedance is a ratio of two phasors. It is a fixed number, and nothing about it turns.
  right: Multiply it by the current's phasor and you get the voltage's phasor. Only voltages and currents turn back into waves.
```

## Tips

- ELI the ICE man: in L, the voltage E comes before I; in C, I comes before E.
- Test an answer at ω near 0 and at very large ω, where coils and capacitors act like wires and gaps.
- ωL and [[1|ωC]] both come out in ohms. A result a thousand or a million times too large or too small points to a missing milli or micro.

## Reminders

```quarry-remind
- skill: Sinusoids and complex phasors
  text: A phasor holds the peak and the phase of a cosine, and a time derivative multiplies it by jω.
- skill: Kirchhoff, nodal, and mesh analysis
  text: The currents into a node add to zero, and so do the voltages around a loop. Neither law asks what the parts are.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/ac-phasors-and-transformers/impedance-and-ac-steady-state/ladder/rung-1-one-coil-two-frequencies
  title: 'Rung 1: one coil, two frequencies'
  q: Find the impedance of a 15 mH coil at ω = 4,000 rad/s, and again at 8,000 rad/s.
  steps:
  - do: 'At 4,000 rad/s: jωL = j(4,000)(0.015) = j60 Ω.'
    because: An inductor has Z = jωL, with L in henries.
  - do: 'At 8,000 rad/s: j(8,000)(0.015) = j120 Ω.'
    because: Doubling ω doubles ωL. The coil itself has not changed.
  a: j60 Ω, then j120 Ω
  check: 'At 4,000 rad/s a current with a peak of 1 A climbs at 4,000 A/s where it is steepest, so the coil has a peak of 0.015 · 4,000 = 60 V, a quarter cycle early: j60 Ω. At twice the frequency the wave is twice as steep.'
- id: electrical-engineering/ac-phasors-and-transformers/impedance-and-ac-steady-state/ladder/rung-2-a-voltage-divider
  title: 'Rung 2: a voltage divider'
  q: A source of 9 cos(1,500t) V drives a 45 Ω resistor in series with a 40 mH coil. Find the voltage across the coil.
  steps:
  - do: The coil has Z = j(1,500)(0.04) = j60 Ω, and the total is 45 + j60 = 75 ∠ 53.1° Ω.
    because: √{45² + 60²} = 75 and arctan([[60|45]]) ≈ 53.1°.
  - do: V_{L} = 9 ∠ 0° · [[60 ∠ 90°|75 ∠ 53.1°]] = 7.2 ∠ 36.9° V.
    because: 'The divider gives the coil its share of the total impedance: 9 · 60 ÷ 75 = 7.2 and 90° − 53.1° = 36.9°.'
  a: v_{L}(t) ≈ 7.2 cos(1,500t + 36.9°) V
  check: The resistor takes 9 · 45 ÷ 75 = 5.4 V at −53.1°, a right angle from the coil's voltage, and √{5.4² + 7.2²} = 9 V. The coil's voltage is the one ahead, as 36.9° − (−53.1°) = 90° says.
- id: electrical-engineering/ac-phasors-and-transformers/impedance-and-ac-steady-state/ladder/rung-3-parts-in-parallel
  title: 'Rung 3: parts in parallel'
  q: A 30 Ω resistor and a 5 μF capacitor are in parallel at ω = 5,000 rad/s. What single impedance do they make?
  steps:
  - do: Their admittances are [[1|30]] S and jωC = j(5,000)(5 × 10^{−6}) = j0.025 S.
    because: In parallel, reciprocals add, and the reciprocal of [[1|jωC]] is jωC.
  - do: Y = [[1|30]] + j[[1|40]] = [[4 + j3|120]] S.
    because: "0.025 = [[1|40]], and 120 is a common bottom for 30 and 40."
  - do: Z = [[120|4 + j3]] = [[120(4 − j3)|25]] = 19.2 − j14.4 Ω, which is 24 ∠ −36.9° Ω.
    because: 'Multiply top and bottom by 4 − j3: the bottom becomes 4² + 3² = 25.'
  a: Z = 19.2 − j14.4 Ω ≈ 24 ∠ −36.9° Ω
  check: 'Product over sum gives the same: [[30(−j40)|30 − j40]] has size [[1,200|50]] = 24 and angle −90° + 53.1° = −36.9°.'
- id: electrical-engineering/ac-phasors-and-transformers/impedance-and-ac-steady-state/ladder/rung-4-a-node-equation
  title: 'Rung 4: a node equation'
  q: 'A source of 15 cos(2,500t) V feeds node A through a 10 Ω resistor. From node A to ground there are three parts side by side: a 2 mH coil, a 40 μF capacitor and a second 10 Ω resistor. Find the voltage at node A.'
  steps:
  - do: The coil is j(2,500)(0.002) = j5 Ω, and the capacitor is −[[j|(2,500)(40 × 10^{−6})]] = −j10 Ω.
    because: Both use the source's ω = 2,500 rad/s.
  - do: 'At node A: [[15 − V|10]] = [[V|j5]] + [[V|−j10]] + [[V|10]].'
    because: 'Kirchhoff''s current law: the current in from the source equals the sum of the three currents to ground.'
  - do: 'Multiply by 10: 15 − V = −j2V + jV + V, so V(2 − j) = 15.'
    because: '[[10|j5]] = −j2 and [[10|−j10]] = j.'
  - do: V = [[15|2 − j]] = [[15(2 + j)|5]] = 6 + j3 V, which is about 6.71 ∠ 26.6° V.
    because: Multiplying top and bottom by 2 + j makes the bottom 2² + 1² = 5.
  a: v_{A}(t) ≈ 6.71 cos(2,500t + 26.6°) V
  check: The current in is [[9 − j3|10]] = 0.9 − j0.3 A. The three currents out are 0.6 − j1.2, −0.3 + j0.6 and 0.6 + j0.3 A, which add to 0.9 − j0.3 A.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/ac-phasors-and-transformers/impedance-and-ac-steady-state/flash/the-impedance-of-a-capacitor-c
  q: The impedance of a capacitor C at ω?
  a: '[[1|jωC]] = −[[j|ωC]], in ohms.'
- id: electrical-engineering/ac-phasors-and-transformers/impedance-and-ac-steady-state/flash/a-load-has-z-8
  q: A load has Z = 8 − j6 Ω. Does its current lead or lag its voltage?
  a: 'It leads, by about 36.9°: the angle of Z is negative, as it is for a capacitor.'
- id: electrical-engineering/ac-phasors-and-transformers/impedance-and-ac-steady-state/flash/which-part-acts-like-a-gap
  q: Which part acts more and more like a gap in the wire as ω falls to 0, a coil or a capacitor?
  a: The capacitor, because [[1|ωC]] grows without limit as ω falls to 0.
- id: electrical-engineering/ac-phasors-and-transformers/impedance-and-ac-steady-state/flash/what-is-admittance
  q: Admittance is what?
  a: The reciprocal of an impedance, Y = [[1|Z]], in siemens
```
