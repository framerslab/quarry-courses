---
id: "265d36df-f658-55dc-b620-887487a35868"
slug: impedance-and-power-factor
title: Impedance and the power factor
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/induction-and-ac-circuits/impedance-and-power-factor
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Impedance and the power factor

## In plain words

Go 24 steps east and then 32 steps north. You are 40 steps from where you began, not 56. The ohms in a circuit with alternating current add in the same way. Let a resistor, a coil and a capacitor stand one after another. The coil and the capacitor work against each other, and what is left of the two stands at a right angle to the resistor. For the whole row, the 40 is the **impedance**: the volts it takes for each ampere. The direction of the walk matters too. It tells how far the voltage and the current are out of step, and so what share of volts times amperes becomes power. That share is the **power factor**.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 0
    - 6
    - 0
    - "24"
  - - 6
    - 0
    - 6
    - 8
    - "32"
  - - 0
    - 0
    - 6
    - 8
    - "40"
  guides: []
  angle:
  - - 0
    - 2
    - φ
caption: The circuit of the worked example, in ohms, drawn with 1 unit for 4 Ω. The resistance, 24 Ω, lies to the right. What is left of the two reactances, 32 Ω, points up. The impedance is the slant, 40 Ω. The angle φ is about 53°.
```

![24 from (0, 0) to (6, 0). 32 from (6, 0) to (6, 8). 40 from (0, 0) to (6, 8). Angle φ between 24 and 40.](./assets/diagrams/impedance-and-power-factor-picture-1.svg)

## Why it works

One current runs through all the parts, so draw it to the right. The resistor's voltage IR also points right, the coil's IX_{L} up and the capacitor's IX_{C} down. The two upright arrows leave I(X_{L} − X_{C}). Pythagoras gives the total, V = I√{R² + (X_{L} − X_{C})²}.

The coil and the capacitor give back all the energy they take, so the average power is I_{rms}²R. In the drawing the resistor's voltage is V cos φ, the part that is in step with the current. So the same power is also V_{rms}I_{rms} cos φ.

## The rule

For sine waves of one frequency, a resistor, a coil and a capacitor in series have the impedance Z = √{R² + (X_{L} − X_{C})²}, in ohms. V = IZ, with rms values or with peaks. With R above 0, the angle φ by which the voltage is ahead of the current has tan φ = [[X_{L} − X_{C}|R]]. If φ comes out negative, the voltage is behind. The average power is P_{avg} = V_{rms}I_{rms} cos φ = I_{rms}²R. The power factor is cos φ = [[R|Z]], a number from 0 to 1.

## How to do it

1. Find X_{L} and X_{C} at the frequency of the source. For a part that is not there, put 0.
2. Subtract: X_{L} − X_{C}. Then Z = √{R² + (X_{L} − X_{C})²}.
3. I = [[V|Z]]. It is the same current in every part.
4. The voltage across each part is the current times that part's own ohms.
5. Find φ from its tangent. Without any resistance it is 90° or −90°, if X_{L} and X_{C} differ. Positive means that the coil wins and the voltage is ahead. Negative means that the capacitor wins and the current is ahead.
6. Find the power from I_{rms}²R, and check it with V_{rms}I_{rms} cos φ.

## Table

```quarry-table
head:
- The circuit
- Angle φ
- Power factor
rows:
- - a resistance, with X_{L} = X_{C} or with neither
  - "0°"
  - "1"
- - a resistance, with X_{L} larger than X_{C}
  - between 0° and 90°
  - between 0 and 1
- - a resistance, with X_{C} larger than X_{L}
  - between −90° and 0°
  - between 0 and 1
- - no resistance, and X_{L} not equal to X_{C}
  - "90° or −90°"
  - "0"
```

## Worked example

```quarry-example
id: physics-2/induction-and-ac-circuits/impedance-and-power-factor/example
title: Three parts in a row
q: A resistor of 24 Ω, a coil with a reactance of 50 Ω and a capacitor with a reactance of 18 Ω are in series on a source of 120 V rms. Find the impedance, the current, the voltage across each part, the angle between voltage and current, and the average power.
steps:
- do: X_{L} − X_{C} = 50 − 18 = 32 Ω, and Z = √{24² + 32²} = √{1,600} = 40 Ω.
  because: The coil and the capacitor work against each other. What is left stands at a right angle to R.
- do: I_{rms} = [[120|40]] = 3.0 A.
  because: V = IZ, with rms values.
- do: The resistor has 3.0 × 24 = 72 V, the coil 3.0 × 50 = 150 V, the capacitor 3.0 × 18 = 54 V.
  because: The same current runs through all three.
- do: tan φ = [[32|24]], so φ ≈ 53°. The voltage is ahead.
  because: The coil has the larger reactance.
- do: P_{avg} = 3.0² × 24 = 216 W.
  because: Only the resistor keeps what it takes.
a: "40 Ω and 3.0 A\n72 V, 150 V and 54 V\nThe voltage is about 53° ahead\n216 W"
check: 'The arrows: √{72² + (150 − 54)²} = √{14,400} = 120 V. The power: cos φ = [[24|40]] = 0.60, and 120 × 3.0 × 0.60 = 216 W.'
```

## The trap

Adding X_{L} and X_{C} before you square. Their voltages point opposite ways at every moment, so the reactances subtract. In the worked example 50 + 18 = 68 Ω would give an impedance of 72 Ω, not 40 Ω, and a current that is far too small.

## Other ways to see it

```quarry-ways
- label: As a wagon on a rope
  text: Pull a wagon with a rope that slants upward. Only the part of your pull that points along the road moves it. The rest lifts a little and does no work. Voltage and current are like that. Only the part of the voltage that is in step with the current delivers energy for good. The more the two are out of step, the steeper the rope.
- label: By two meters
  text: One meter reads 120 V, another 3.0 A. Multiply them and you get 360, but a wattmeter shows only 216 W. The power factor is the second number divided by the first, 0.60. The wires have to carry the full 3.0 A all the same.
```

## Common mistakes

```quarry-counter
- wrong: No part of a circuit on 120 V can have 150 V across it.
  why: The coil's 150 V and the capacitor's 54 V pull opposite ways at every moment. The source has to supply only what is left, together with the resistor's share.
  right: Add the voltages as arrows. The total has to be 120 V. A single part may have more.
- wrong: Volts times amperes gives the watts of any appliance.
  why: That holds when the two are in step. A motor also takes energy that it hands back a moment later.
  right: Multiply by the power factor as well.
```

## Tips

- In series Z is never smaller than R. If yours is, you have slipped.
- cos φ hides the sign of the angle. So say in words whether the voltage or the current is ahead.

## Reminders

```quarry-remind
- skill: AC reactance and phasors
  text: With the current pointing right, the coil's voltage points up and the capacitor's points down. Arrows placed tip to tail add up to the total.
- skill: Alternating current and rms values
  text: In a resistor the average power is I_{rms}²R.
```

## Practice ladder

```quarry-ladder
- id: physics-2/induction-and-ac-circuits/impedance-and-power-factor/ladder/rung-1-without-a-coil
  title: 'Rung 1: without a coil'
  q: A resistor of 50 Ω and a capacitor with a reactance of 120 Ω are in series on 26 V rms. Find the impedance, the current and the average power. Which is ahead, the voltage or the current?
  steps:
  - do: Z = √{50² + (0 − 120)²} = √{16,900} = 130 Ω.
    because: There is no coil, so X_{L} = 0. The square removes the minus sign.
  - do: I_{rms} = [[26|130]] = 0.20 A.
    because: V = IZ.
  - do: P_{avg} = 0.20² × 50 = 2.0 W.
    because: Only the resistor counts.
  - do: tan φ = −[[120|50]] is negative, so the current is ahead.
    because: The capacitor wins.
  a: "130 Ω, 0.20 A and 2.0 W\nThe current is ahead"
  check: The voltages are 0.20 × 50 = 10 V and 0.20 × 120 = 24 V, and √{10² + 24²} = 26 V. The power is also 26 × 0.20 × [[50|130]] = 2.0 W.
- id: physics-2/induction-and-ac-circuits/impedance-and-power-factor/ladder/rung-2-measure-a-coil-with-two
  title: 'Rung 2: measure a coil with two supplies'
  q: On a steady 9.0 V a coil draws 1.5 A. On 9.0 V rms at 50 Hz it draws 0.90 A rms. Find its resistance and its inductance.
  steps:
  - do: On the steady supply R = [[9.0|1.5]] = 6.0 Ω.
    because: A steady current meets no reactance, only the resistance of the wire.
  - do: On the alternating supply Z = [[9.0|0.90]] = 10 Ω.
    because: Volts per ampere is now the impedance.
  - do: X_{L} = √{10² − 6.0²} = 8.0 Ω.
    because: Solve Z² = R² + X_{L}² for X_{L}.
  - do: L = [[8.0|2π × 50]] ≈ 0.025 H.
    because: X_{L} = 2πfL.
  a: "6.0 Ω and about 25 mH"
  check: "2π × 50 × 0.0255 ≈ 8.0 Ω, and √{6.0² + 8.0²} = 10 Ω."
- id: physics-2/induction-and-ac-circuits/impedance-and-power-factor/ladder/rung-3-from-henries-and-farads
  title: 'Rung 3: from henries and farads'
  q: A resistor of 150 Ω, a coil of 80 mH and a capacitor of 0.50 µF are in series on 5.0 V rms at 1,000 Hz. Find the current, the angle and the average power.
  steps:
  - do: X_{L} = 2π × 1,000 × 0.080 ≈ 503 Ω and X_{C} = [[1|2π × 1,000 × 0.50 × 10^{−6}]] ≈ 318 Ω.
    because: Reactances first, both at the frequency of the source.
  - do: X_{L} − X_{C} ≈ 184.3 Ω, and Z = √{150² + 184.3²} ≈ 238 Ω.
    because: Subtract before you round the two reactances.
  - do: I_{rms} = [[5.0|238]] ≈ 0.021 A.
    because: V = IZ.
  - do: tan φ = [[184|150]], so φ ≈ 51°. P_{avg} = 0.0210² × 150 ≈ 0.066 W.
    because: The coil wins, so the voltage is ahead. The power goes to the resistor.
  a: |-
    About 21 mA
    The voltage is about 51° ahead
    About 66 mW
  check: cos φ = [[150|238]] ≈ 0.63, and 5.0 × 0.0210 × 0.63 ≈ 0.066 W.
- id: physics-2/induction-and-ac-circuits/impedance-and-power-factor/ladder/rung-4-the-label-of-a-motor
  title: 'Rung 4: the label of a motor'
  q: A motor on 230 V rms draws 4.0 A rms and takes 690 W. What is its power factor? What current would deliver the same power at a power factor of 1?
  steps:
  - do: V_{rms}I_{rms} = 230 × 4.0 = 920 V·A.
    because: Volts times amperes would be the power in watts if voltage and current were in step.
  - do: cos φ = [[690|920]] = 0.75.
    because: P_{avg} = V_{rms}I_{rms} cos φ, solved for cos φ.
  - do: At a power factor of 1, I_{rms} = [[690|230]] = 3.0 A.
    because: Then P_{avg} = V_{rms}I_{rms}.
  a: "0.75\n3.0 A"
  check: "4.0 × 0.75 = 3.0 A: the part of the motor's current that is in step with the voltage."
- id: physics-2/induction-and-ac-circuits/impedance-and-power-factor/ladder/rung-5-a-capacitor-beside-the-motors
  title: 'Rung 5: a capacitor beside the motors'
  q: A workshop on 240 V rms at 60 Hz takes 1,200 W at a power factor of 0.60. Its motors act like coils with resistance, and all currents are sine waves, so the current is behind the voltage. What current do the supply wires carry? A capacitor is joined across the same two wires, beside the motors. How large must it be to bring the power factor of the whole to 1, and what do the wires carry then?
  steps:
  - do: I_{rms} = [[1,200|240 × 0.60]] ≈ 8.333 A.
    because: P_{avg} = V_{rms}I_{rms} cos φ, solved for the current.
  - do: In step with the voltage are 8.333 × 0.60 ≈ 5.0 A. A quarter cycle behind it are 8.333 × 0.80 ≈ 6.67 A.
    because: Now all parts share one voltage, so draw the voltage to the right and split the current into two arrows at a right angle. With a cosine of 0.60 the sine is √{1 − 0.60²} = 0.80.
  - do: The capacitor has to draw 6.67 A, so X_{C} = [[240|6.67]] = 36 Ω.
    because: A capacitor's current is a quarter cycle ahead of the voltage. It points against the 6.67 A and cancels it.
  - do: C = [[1|2π × 60 × 36]] ≈ 7.4 × 10^{−5} F.
    because: X_{C} = [[1|2πfC]], solved for C. Fitting one is work for an electrician. The 240 V can kill, and a capacitor can stay charged after the switch is off.
  a: |-
    About 8.3 A before
    About 74 µF
    5.0 A after
  check: "240 × 5.0 × 1 = 1,200 W: the motors get the same power as before. At 60 Hz 74 µF have about 36 Ω, and 240 V drive 6.7 A through them. The heat in the supply wires goes with I², so it drops to (0.60)² = 0.36 of what it was."
```

## Flash cards

```quarry-flash
- id: physics-2/induction-and-ac-circuits/impedance-and-power-factor/flash/r-is-3-the-coil-s
  q: R is 3 Ω, the coil's reactance is 6 Ω and the capacitor's is 2 Ω, all in series. What is the impedance?
  a: "5 Ω, because 6 − 2 = 4 and √{3² + 4²} = 5."
- id: physics-2/induction-and-ac-circuits/impedance-and-power-factor/flash/what-does-a-power-factor-of
  q: What does a power factor of 0.8 tell you?
  a: The average power is 0.8 times the rms voltage times the rms current.
- id: physics-2/induction-and-ac-circuits/impedance-and-power-factor/flash/a-capacitor-has-more-reactance-than
  q: A capacitor has more reactance than the coil in series with it. Which is ahead, the voltage of the source or the current?
  a: The current.
```
