---
id: "2fbef415-39ec-5ff2-a1bd-4e2f9b505408"
slug: coupled-inductors-and-transformers
title: Coupled inductors and transformers
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/ac-phasors-and-transformers/coupled-inductors-and-transformers
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Coupled inductors and transformers

## In plain words

Two coils wound on one iron ring can trade voltage for current. Nearly all the magnetic field of one also passes through the other. The pair is called a **transformer**. You feed the **primary** coil, and the **secondary** coil feeds the load. Every turn on the ring surrounds the same changing field, so every turn has the same small voltage, and a coil's voltage is that amount times its turns. Put 9 V on 90 turns and each turn has 0.1 V, so a secondary of 30 turns gives 3 V. No energy is made on the way: at a third of the voltage, the load draws three times the current the source gives. An **ideal transformer** does this with perfect coupling, no loss, and no current needed to magnetize its iron.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Amount
  - Primary
  - Secondary
  rows:
  - - Turns
    - "90"
    - "30"
  - - Voltage
    - "9 V"
    - "3 V"
  - - Current
    - "0.2 A"
    - "0.6 A"
  - - Power
    - "1.8 W"
    - "1.8 W"
  focus:
  - 4
caption: An ideal transformer with a resistor that draws 0.6 A. The voltage goes with the turns, the current goes the other way, and the power is the same.
```

![Values compared in marked rows](./assets/diagrams/coupled-inductors-and-transformers-picture-1.svg)

## Why it works

Let Φ be the flux in the ring. Faraday's law gives v_{1} = N_{1}[[dΦ|dt]] and v_{2} = N_{2}[[dΦ|dt]], and dividing cancels the flux and leaves the turns ratio. The currents drive that flux in proportion to turns times amperes: N_{1}i_{1} from the primary, less N_{2}i_{2} from the secondary, whose current leaves its dot. Good iron needs very little of that drive, and an ideal ring needs none. So N_{1}i_{1} = N_{2}i_{2}. Multiply the two ratios and the turns cancel: the power that goes in comes out.

## The rule

In an ideal transformer with N_{1} primary turns and N_{2} secondary turns, [[V_{2}|V_{1}]] = [[N_{2}|N_{1}]] and [[I_{2}|I_{1}]] = [[N_{1}|N_{2}]]. Both voltages are marked + at the dots, I_{1} enters the primary's dot and I_{2} leaves the secondary's dot. Move one + or one arrow to the other end and its relation gains a minus sign. The complex power is the same on both sides: S_{1} = S_{2}. A looser pair of coils without resistance, with a load Z_{L}, follows two loop equations: V_{1} = jωL_{1}I_{1} − jωMI_{2} and 0 = −jωMI_{1} + (jωL_{2} + Z_{L})I_{2}.

## How to do it

1. See what you are given. An ideal transformer calls for the turns ratio. Values of L_{1}, L_{2} and M call for the two loop equations, with any resistance of a coil added to its own loop.
2. Mark the dots, the + ends and the current arrows before you write a ratio or an equation.
3. For an ideal transformer, find the secondary voltage first: V_{2} = V_{1} times [[N_{2}|N_{1}]].
4. Then let the load set the secondary current, I_{2} = V_{2} ÷ Z_{L}. Then I_{1} = I_{2} times [[N_{2}|N_{1}]].
5. Check that V_{1}I_{1} and V_{2}I_{2} have the same size, as they do in an ideal transformer.

## Worked example

```quarry-example
id: electrical-engineering/ac-phasors-and-transformers/coupled-inductors-and-transformers/example
title: An ideal transformer with a coil as its load
q: On paper, an ideal transformer has 160 primary turns and 40 secondary turns. The primary gets 20 ∠ 0° V RMS, and the load on the secondary is 8 + j6 Ω. With both + marks at the dots, find the secondary voltage, both currents and the power that reaches the load.
steps:
- do: V_{2} = 20 · [[40|160]] = 5 ∠ 0° V.
  because: A quarter of the turns has a quarter of the voltage, and both + marks are at dots, so there is no minus sign.
- do: The load is 8 + j6 = 10 ∠ 36.9° Ω, so I_{2} = 5 ÷ (10 ∠ 36.9°) = 0.5 ∠ −36.9° A.
  because: The load alone decides how much current the secondary gives.
- do: I_{1} = I_{2} · [[40|160]] = 0.125 ∠ −36.9° A.
  because: The coil with more turns carries less current. The ratio is a plain number, so the angle stays.
- do: P = |I_{2}|²R = 0.5² · 8 = 2 W.
  because: Only the 8 Ω part of the load uses real power, and these are RMS values.
a: V_{2} = 5 V, I_{2} ≈ 0.5 ∠ −36.9° A, I_{1} ≈ 0.125 ∠ −36.9° A, all RMS, and P = 2 W
check: At the primary, 20 · 0.125 = 2.5 VA at a power factor of cos 36.9° ≈ 0.8, which gives 2 W. At the secondary, 5 · 0.5 = 2.5 VA at the same power factor.
```

## The trap

Feeding a transformer DC. A steady current makes a steady field, and a steady field induces nothing, so the secondary gives 0 V. The primary is then only a length of wire with little resistance, so a large current can flow and overheat it. Keep transformers on paper in this course. The coil with more turns gives out more voltage than went in, so a low voltage on one side does not make the other side safe.

## Other ways to see it

```quarry-ways
- label: As a pair of gears
  text: A small gear that drives a large one turns fast with a small torque, or turning force, and the large one turns slowly with a large torque. Speed times torque is the same at both. A transformer trades voltage for current in the same way, and volts times amperes is the same at both sides. Neither one makes energy.
- label: As volts per turn
  text: The voltage of one turn belongs to the iron ring, and every coil wound on the ring gets it. So one primary can feed several secondaries at once. Take 12 V on 240 turns, which is 0.05 V for each turn. Then a secondary of 100 turns gives 5 V, and another of 66 turns beside it gives 3.3 V.
  visual:
    kind: value_rows
    params:
      headings:
      - Coil
      - Turns
      - Voltage
      rows:
      - - Primary
        - "240"
        - "12 V"
      - - Secondary A
        - "100"
        - "5 V"
      - - Secondary B
        - "66"
        - "3.3 V"
      focus: []
    caption: "12 V over 240 turns is 0.05 V for each turn. 100 turns of it make 5 V, and 66 turns make 3.3 V."
- label: As coupled coils taken to the limit
  text: Leave the secondary unconnected. Then V_{1} = jωL_{1}I_{1} and V_{2} = jωMI_{1}, so [[V_{2}|V_{1}]] = [[M|L_{1}]]. With k = 1 that is √{[[L_{2}|L_{1}]]}. On one ring an inductance grows with the square of the turns, so the root is [[N_{2}|N_{1}]]. The turns ratio is what [[M|L_{1}]] becomes when the coupling is perfect.
```

## Common mistakes

```quarry-counter
- wrong: Going from 90 turns to 30 cuts the voltage to a third, so it cuts the current to a third too.
  why: Then only a ninth of the power would come out, and nothing in an ideal transformer uses up the rest.
  right: The secondary carries three times the primary's current.
- wrong: A transformer with four times as many secondary turns gives four times the power.
  why: It gives four times the voltage, and to do so it takes four times the load's current from the source.
  right: Power out equals power in. A real transformer gives a little less, because its wire and its iron warm up.
- wrong: The primary current is set by the primary voltage alone.
  why: In an ideal transformer N_{1}I_{1} = N_{2}I_{2}. With nothing connected to the secondary, I_{2} = 0 and so I_{1} = 0.
  right: The load sets I_{2}, and I_{2} sets I_{1}.
```

## Tips

- More turns, more volts, fewer amperes.
- In an ideal transformer, multiply volts by amperes on each side. If the two products differ, a ratio is upside down.
- Work from the source to the load for voltage, and from the load back to the source for current.

## Reminders

```quarry-remind
- skill: Capacitors and inductors
  text: A changing current puts L[[di|dt]] across its own coil. Through the shared field it also puts M[[di|dt]] across the neighbor.
- skill: Complex power and power factor correction
  text: S = VI^{*} with RMS phasors. The turns ratio is a real number, so it leaves angles alone, and P and Q both pass through an ideal transformer unchanged.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/ac-phasors-and-transformers/coupled-inductors-and-transformers/ladder/rung-1-voltage-from-turns
  title: 'Rung 1: voltage from turns'
  q: An ideal transformer has 75 primary turns and 300 secondary turns. The primary gets 4 V RMS. What is the secondary voltage?
  steps:
  - do: Each turn has 4 ÷ 75 V.
    because: The primary voltage is shared equally by its turns.
  - do: "300 turns have 300 · 4 ÷ 75 = 16 V."
    because: Every turn on the ring has the same voltage.
  a: "16 V RMS"
  check: The turns ratio is 300 ÷ 75 = 4, and 4 · 4 V = 16 V.
- id: electrical-engineering/ac-phasors-and-transformers/coupled-inductors-and-transformers/ladder/rung-2-both-currents
  title: 'Rung 2: both currents'
  q: An ideal transformer has 200 primary turns and 80 secondary turns. The primary gets 15 V RMS and the load is a 12 Ω resistor. Find both currents.
  steps:
  - do: V_{2} = 15 · [[80|200]] = 6 V.
    because: Voltage goes with the turns.
  - do: I_{2} = 6 ÷ 12 = 0.5 A.
    because: Ohm's law at the load.
  - do: I_{1} = 0.5 · [[80|200]] = 0.2 A.
    because: 'N_{1}I_{1} = N_{2}I_{2}: 200 · 0.2 = 80 · 0.5 = 40.'
  a: I_{2} = 0.5 A and I_{1} = 0.2 A, both RMS
  check: "15 · 0.2 = 3 W goes in and 6 · 0.5 = 3 W comes out."
- id: electrical-engineering/ac-phasors-and-transformers/coupled-inductors-and-transformers/ladder/rung-3-a-mark-at-the-other-end
  title: 'Rung 3: a mark at the other end'
  q: An ideal transformer has 60 primary turns and 20 secondary turns. The primary voltage is 9 ∠ 0° V RMS, marked + at the dot. The secondary voltage is marked + at the end without a dot. Find it.
  steps:
  - do: At the dotted end the secondary would read 9 · [[20|60]] = 3 ∠ 0° V.
    because: The ratio holds with both + marks at the dots.
  - do: With the + at the other end it reads −3 V = 3 ∠ 180° V.
    because: Swapping the ends of a voltage changes its sign, and a minus sign is a half turn.
  a: "3 ∠ 180° V RMS"
  check: When the primary's dotted end is at its peak, 9√{2} V above the plain end, the secondary's dotted end is at its own peak, 3√{2} V above its plain end. The plain end, where the + is, is then 3√{2} V below, which is a negative peak. So the phasor is −3 V, or 3 ∠ 180° V, RMS.
- id: electrical-engineering/ac-phasors-and-transformers/coupled-inductors-and-transformers/ladder/rung-4-a-loose-pair-of-coils
  title: 'Rung 4: a loose pair of coils'
  q: On paper, the charging pad of an electric toothbrush has a coil of 37.5 μH, and the brush has one of 30 μH. Their mutual inductance is 20 μH, and their resistance is negligible. The pad runs at 400,000 rad/s. In the brush, a load of 3.5 Ω takes a current I_{2} of 0.4 ∠ 0° A RMS out of the dot of its coil. Find the current I_{1} that enters the dot of the pad's coil, and the voltage V_{1} across that coil, marked + at its dot.
  steps:
  - do: ωL_{1} = 15 Ω, ωL_{2} = 12 Ω and ωM = 8 Ω.
    because: Multiply each inductance, in henries, by 400,000 rad/s.
  - do: 'Second loop: 0 = −j8I_{1} + (3.5 + j12) · 0.4, so I_{1} = [[1.4 + j4.8|j8]] = 0.6 − j0.175 A, which is about 0.625 ∠ −16.3° A.'
    because: The load and the brush's coil need 1.4 + j4.8 V, and only the M term can give it. To divide by j is to multiply by −j.
  - do: 'First loop: V_{1} = j15(0.6 − j0.175) − j8 · 0.4 = j9 + 2.625 − j3.2 = 2.625 + j5.8 V.'
    because: I_{1} enters a dot and I_{2} leaves one, so the M term is subtracted. And j15 · (−j0.175) = +2.625.
  a: I_{1} ≈ 0.625 ∠ −16.3° A and V_{1} = 2.625 + j5.8 ≈ 6.37 ∠ 65.6° V, both RMS
  check: 'The coils have no resistance, so the power in must reach the load. Load: 0.4² · 3.5 = 0.56 W. In: the real part of V_{1}I_{1}^{*} is 2.625 · 0.6 − 5.8 · 0.175 = 1.575 − 1.015 = 0.56 W. And j8(0.6 − j0.175) = 1.4 + j4.8, as the second loop asks. In the first, 2.625 + j5.8 + j3.2 = 2.625 + j9, which is j15(0.6 − j0.175).'
```

## Flash cards

```quarry-flash
- id: electrical-engineering/ac-phasors-and-transformers/coupled-inductors-and-transformers/flash/50-turns-at-10-v-the
  q: "50 turns at 10 V. The voltage on 15 turns of the same ideal transformer?"
  a: "3 V: each turn has 0.2 V."
- id: electrical-engineering/ac-phasors-and-transformers/coupled-inductors-and-transformers/flash/which-coil-of-an-ideal-transformer
  q: Which coil of an ideal transformer carries more current?
  a: The one with fewer turns, because N_{1}I_{1} = N_{2}I_{2}.
- id: electrical-engineering/ac-phasors-and-transformers/coupled-inductors-and-transformers/flash/why-does-a-transformer-give-0
  q: Why does a transformer give 0 V when it is fed steady DC?
  a: Only a changing field induces a voltage, and a steady current makes a steady field.
```
