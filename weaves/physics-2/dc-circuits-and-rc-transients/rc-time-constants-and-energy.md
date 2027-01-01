---
id: d0ee0e7c-0ab1-5384-ba3c-232e35bcd5dc
slug: rc-time-constants-and-energy
title: RC time constants and energy
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/dc-circuits-and-rc-transients/rc-time-constants-and-energy
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# RC time constants and energy

## In plain words

When a battery fills an empty capacitor through a resistor, half of the energy it gives never reaches the capacitor. It becomes heat on the way. This holds for a large resistor and for a small one. Picture water let down a pipe from a high shelf into an empty tank as tall as the shelf. The first liters fall the whole way, the last ones hardly fall at all, and on average each falls half the height. In the circuit the first coulombs lose the full voltage in the resistor, the last ones almost none, and on average each loses half. The time constant tells you how fast the energy moves. It does not change how much ends up as heat.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Resistor
  - Time constant
  - Heat
  rows:
  - - "300 Ω"
    - "60 ms"
    - "22.5 mJ"
  - - "30 Ω"
    - "6.0 ms"
    - "22.5 mJ"
  focus: []
caption: "200 µF charged from a 15 V battery. With a tenth of the resistance the charging is ten times as fast, and the heat is the same."
```

![Values compared in marked rows](./assets/diagrams/rc-time-constants-and-energy-picture-1.svg)

## Why it works

The battery moves the charge Q = C emf through its full emf, so it gives Q · emf = C emf². The full capacitor holds [[1|2]] C emf², as the last unit showed. The other half has to be heat, and the integral of the power agrees. With I = [[emf|R]] e^{−t/τ} in the resistor:

heat = ∫_{0}^{∞} I² R dt = [[emf²|R]] ∫_{0}^{∞} e^{−2t/τ} dt = [[emf²|R]] · [[τ|2]] = [[1|2]] C emf².

In the last step τ = R C, and the R cancels.

## The rule

Charge a capacitor from empty until it is full, at a constant emf, and the battery gives C emf². The capacitor stores [[1|2]] C emf². The other [[1|2]] C emf² becomes heat, whatever the resistance. If the capacitor starts at V_{1}, the heat is [[1|2]] C (emf − V_{1})².
Discharging through resistors until empty: all of [[1|2]] C V_{0}² becomes heat. Resistors in series share it in proportion to their resistances. The stored energy goes with V², so it falls as e^{−2t/τ}, with half the time constant of the voltage.

## How to do it

1. Find the charge that moves: Q = C times the change in the capacitor's voltage.
2. The battery's energy is Q · emf.
3. The gain in stored energy is [[1|2]] C V² at the end less [[1|2]] C V² at the start.
4. The heat is the battery's energy less that gain.
5. With several resistors in series, share the heat by resistance.
6. For a time during a discharge, turn the part of the energy into a part of the voltage first: take its square root.

## Worked example

```quarry-example
id: physics-2/dc-circuits-and-rc-transients/rc-time-constants-and-energy/example
title: Where 45 mJ goes
q: A 15 V battery charges an empty 200 µF capacitor through 300 Ω until it is full. How much energy does the battery give, how much is stored and how much becomes heat? What changes if the resistor is 30 Ω?
steps:
- do: Q = C emf = (200 × 10^{−6}) · 15 = 3.0 × 10^{−3} C = 3.0 mC.
  because: The capacitor goes from 0 V to 15 V.
- do: The battery gives Q · emf = 3.0 mC · 15 V = 45 mJ.
  because: Every coulomb passes through the full 15 V of the battery.
- do: 'Stored: [[1|2]] C emf² = [[1|2]] · (200 × 10^{−6}) · 225 = 22.5 mJ.'
  because: This is the energy of a capacitor at 15 V.
- do: 'Heat: 45 − 22.5 = 22.5 mJ.'
  because: Energy is conserved, and the resistor is the only other place it can go.
- do: With 30 Ω the energies are the same. τ falls from 300 · 200 × 10^{−6} = 0.060 s to 0.0060 s.
  because: No step above used the resistance. It enters only through τ = R C.
a: |-
  Battery: 45 mJ
  Stored: 22.5 mJ
  Heat: 22.5 mJ
  With 30 Ω: the same energies, ten times as fast
check: 'By the power: it starts at [[emf²|R]] = [[225|300]] = 0.75 W and falls with the time constant [[τ|2]] = 0.030 s, which adds up to 0.75 · 0.030 = 22.5 mJ. With 30 Ω: 7.5 W · 0.0030 s = 22.5 mJ.'
```

## The trap

Choosing a smaller resistor to save the lost half. That only packs the same heat into a shorter, fiercer burst. What does save energy is a smaller gap between the supply and the capacitor: raise the supply's voltage slowly or in steps, so that the capacitor is never far behind.

## Other ways to see it

```quarry-ways
- label: As areas
  text: 'Plot voltage against the charge already on the capacitor. The battery works at a constant 15 V, so its energy is the rectangle 3.0 mC wide and 15 V high: 45 mJ. The capacitor''s voltage climbs along a straight line, and the triangle under it is what is stored. The triangle above the line is the heat. The diagonal cuts the rectangle into equal halves.'
  visual:
    kind: vega_lite
    params:
      spec:
        title: Voltage against charge, 200 µF
        data:
          values:
          - q: 0
            v: 0
          - q: 1.5
            v: 7.5
          - q: 3
            v: 15
        encoding:
          x:
            field: q
            type: quantitative
            title: Charge on the capacitor (mC)
          "y":
            field: v
            type: quantitative
            title: Voltage (V)
        layer:
        - mark: area
        - mark: line
          data:
            values:
            - q: 0
              v: 15
            - q: 3
              v: 15
    caption: 'The battery stays at 15 V while 3.0 mC passes: 45 mJ in all. The shaded triangle, 22.5 mJ, is stored. The rest is heat.'
- label: In many small steps
  text: Raise the supply to its final voltage in 10 equal steps and let the capacitor catch up after each. Each step has a tenth of the gap, so it makes a hundredth of the heat. Ten of them make a tenth of the heat of one big step. The more steps, the less is lost.
- label: Inside a chip
  text: To send a 1, a computer chip has to charge a wire and the transistors at its end, which act together as a small capacitor, through the resistance of the wire and of the transistor that drives it. With 1 kΩ and 10^{−14} F, for example, the time constant is 10^{−11} s. A memory can take in the bit only when the voltage is high enough to be read as a 1 and holds there long enough, so such delays limit how fast a chip's clock can run. Each time the wire is charged, half of the energy from the supply is lost as heat, and the stored half follows when it is emptied.
```

## Common mistakes

```quarry-counter
- wrong: With thick wires in place of the resistor, nothing would be lost.
  why: C emf² less [[1|2]] C emf² has no R in it, so no choice of R changes the difference.
  right: The lost half goes into heat in the wires and inside the battery, and into a spark if the switch makes one.
- wrong: After one time constant of a discharge 37% of the energy is left.
  why: "37% is the part of the voltage. Energy goes with the square of the voltage."
  right: "0.37² = 0.14, so about 14% of the energy is left."
```

## Tips

- Write one line before you compute: what the battery gives = the gain in what is stored + the heat.
- In a discharge the battery's part is zero, so the heat is everything that was stored.

## Reminders

```quarry-remind
- skill: Capacitors and dielectrics
  text: 'A capacitor at voltage V stores U = [[1|2]] C V²: 200 µF at 15 V stores 22.5 mJ.'
- skill: RC charging and discharging
  text: The charging current is I = [[emf|R]] e^{−t/τ}, so its square falls as e^{−2t/τ}.
```

## Practice ladder

```quarry-ladder
- id: physics-2/dc-circuits-and-rc-transients/rc-time-constants-and-energy/ladder/rung-1-from-what-is-stored
  title: 'Rung 1: from what is stored'
  q: A battery fills an empty capacitor through a resistor. The full capacitor stores 36 mJ. How much heat did the resistor give off, and how much energy did the battery give?
  steps:
  - do: Heat = 36 mJ.
    because: From empty, the heat equals what is stored.
  - do: 'Battery: 36 + 36 = 72 mJ.'
    because: The battery supplied both halves.
  a: "36 mJ of heat, and 72 mJ from the battery"
  check: The full capacitor stores [[1|2]] C emf² = 36 mJ, so the battery's C emf² is twice that, 72 mJ. Take the 36 mJ stored away from it, and 36 mJ of heat is left.
- id: physics-2/dc-circuits-and-rc-transients/rc-time-constants-and-energy/ladder/rung-2-two-resistors-share-the-heat
  title: 'Rung 2: two resistors share the heat'
  q: A 60 µF capacitor charged to 100 V discharges through 200 Ω and 400 Ω in series. How much heat does each resistor give off in all?
  steps:
  - do: 'Stored at the start: [[1|2]] · (60 × 10^{−6}) · 100² = 0.30 J.'
    because: There is no battery, so this is all the energy there is.
  - do: "200 Ω takes [[200|600]] of it: 0.10 J. 400 Ω takes [[400|600]]: 0.20 J."
    because: Both carry the same current at every instant, so I² R splits as the resistances do.
  a: "0.10 J in the 200 Ω resistor and 0.20 J in the 400 Ω resistor"
  check: 'The 400 Ω resistor by its power: the current starts at [[100|600]] = [[1|6]] A, which gives [[400|36]] = 11.1 W. With τ = 600 · 60 × 10^{−6} = 0.036 s the power falls with the time constant 0.018 s, and 11.1 · 0.018 = 0.20 J. The 200 Ω resistor has half that power at every instant, so it gets 0.10 J.'
- id: physics-2/dc-circuits-and-rc-transients/rc-time-constants-and-energy/ladder/rung-3-when-half-the-energy-is
  title: 'Rung 3: when half the energy is gone'
  q: A capacitor discharges with a time constant of 4.0 s. After how long has it lost half of its energy, and what part of its voltage does it have at that moment?
  steps:
  - do: Energy goes with V², so half the energy means V = √{0.5} V_{0} = 0.71 V_{0}.
    because: Take the square root to go from energy to voltage.
  - do: e^{−2t/4.0} = [[1|2]], so 2t = 4.0 · ln 2 and t = 2.0 · 0.693 = 1.39 s, about 1.4 s.
    because: The stored energy falls as e^{−2t/τ}.
  a: "1.4 s, with 71% of the voltage left"
  check: e^{−1.39/4.0} = 0.706, so 71% of the voltage is left, and 0.706² = 0.50, half of the energy.
- id: physics-2/dc-circuits-and-rc-transients/rc-time-constants-and-energy/ladder/rung-4-in-two-steps
  title: 'Rung 4: in two steps'
  q: You charge an empty 100 µF capacitor to 10 V. Compare the heat when you connect a 10 V supply at once with the heat when you use a 5.0 V supply first, wait until the capacitor is full, and then switch to 10 V.
  steps:
  - do: 'At once: [[1|2]] · (100 × 10^{−6}) · 10² = 5.0 mJ of heat.'
    because: The capacitor starts empty, so the heat is [[1|2]] C emf².
  - do: 'First step, 0 to 5.0 V: [[1|2]] · (100 × 10^{−6}) · 5.0² = 1.25 mJ.'
    because: The same rule with an emf of 5.0 V.
  - do: 'Second step, 5.0 to 10 V: [[1|2]] · (100 × 10^{−6}) · (10 − 5.0)² = 1.25 mJ.'
    because: The capacitor starts at 5.0 V, so only the gap of 5.0 V counts.
  - do: 'Two steps together: 2.5 mJ.'
    because: Add the heat of both.
  a: "5.0 mJ at once, 2.5 mJ in two steps"
  check: At once the supply moves 1.0 mC through 10 V and gives 10 mJ. The capacitor stores 5.0 mJ, which leaves 5.0 mJ. In two steps of 0.50 mC the supplies give 0.50 · 5.0 + 0.50 · 10 = 7.5 mJ, and 7.5 − 5.0 = 2.5 mJ.
```

## Flash cards

```quarry-flash
- id: physics-2/dc-circuits-and-rc-transients/rc-time-constants-and-energy/flash/a-battery-fills-an-empty-capacitor
  q: An empty capacitor is filled by a battery through a resistor. What part of the battery's energy becomes heat?
  a: Half, whatever the resistance is.
- id: physics-2/dc-circuits-and-rc-transients/rc-time-constants-and-energy/flash/a-discharging-capacitor-is-down-to
  q: A discharging capacitor is down to half its voltage. What part of its energy is left?
  a: A quarter, because energy goes with V².
- id: physics-2/dc-circuits-and-rc-transients/rc-time-constants-and-energy/flash/how-can-you-charge-a-capacitor
  q: How can you charge a capacitor with less heat?
  a: Raise the supply's voltage slowly or in steps, so that the gap stays small.
```
