---
id: "96f65ccf-7c1f-53f8-9180-a5ff94575d6b"
slug: capacitors-energy-and-dielectrics
title: Capacitors and dielectrics
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/electric-potential-and-capacitance/capacitors-energy-and-dielectrics
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Capacitors and dielectrics

## In plain words

A **capacitor** is two conductors close together with an insulator between them. It holds charge, and energy with it. In a camera flash, a battery slowly moves charge from one metal plate to the other, and then the charge runs back through the lamp all at once. While the capacitor is charged, its plates hold +Q and −Q, and the voltage V between them grows in step with Q. Its **capacitance** C = [[Q|V]] says how many coulombs it holds for each volt. The unit is the farad (F). Larger plates and a smaller gap make C larger. So does a **dielectric**, an insulator such as paper or plastic that fills the gap. A large capacitor can stay charged after the power is off, and its shock can kill.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Energy in a 200 µF flash capacitor
    data:
      values:
      - V: 300
        U: 9
    layer:
    - mark: line
      data:
        values:
        - V: 0
          U: 0
        - V: 25
          U: 0.0625
        - V: 50
          U: 0.25
        - V: 75
          U: 0.5625
        - V: 100
          U: 1
        - V: 125
          U: 1.5625
        - V: 150
          U: 2.25
        - V: 175
          U: 3.0625
        - V: 200
          U: 4
        - V: 225
          U: 5.0625
        - V: 250
          U: 6.25
        - V: 275
          U: 7.5625
        - V: 300
          U: 9
    - mark: point
      data:
        values:
        - V: 150
          U: 2.25
        - V: 300
          U: 9
    - mark: text
      data:
        values:
        - V: 150
          U: 2.25
          t: "2.25 J"
        - V: 300
          U: 9
          t: "9 J"
      encoding:
        text:
          field: t
          type: nominal
    encoding:
      x:
        field: V
        type: quantitative
        title: Voltage V (V)
        scale:
          domain:
          - 0
          - 300
      "y":
        field: U
        type: quantitative
        title: Stored energy U (J)
        scale:
          domain:
          - 0
          - 10
caption: A capacitor of 200 µF holds 2.25 J at 150 V and 9 J at 300 V. Twice the voltage means four times the energy.
```

![Energy in a 200 µF flash capacitor. Stored energy U (J) by Voltage V (V). From 0 at 0 up to 9 at 300. 2.25 at 150 and 9 at 300. Marked: 2.25 J and 9 J.](./assets/diagrams/capacitors-energy-and-dielectrics-picture-1.svg)

## Why it works

Charge a capacitor in small steps. When the plates already hold q, the next bit of charge dq has to cross the voltage [[q|C]], so moving it takes the work [[q|C]] dq. Add the steps from 0 to Q: ∫_{0}^{Q} [[q|C]] dq = [[Q²|2C]]. That is half of QV, because the first bit crosses almost no voltage and the last one crosses all of V. The molecules of a dielectric turn or stretch in the field, and their charges cancel part of it. The same charge then needs fewer volts, so C is larger.

## The rule

C = [[Q|V]], where Q is the size of the charge on one plate and V the voltage between the plates. 1 F = 1 C/V. Two flat plates of area A, a small gap d apart, have C = [[Kε_{0}A|d]] when a dielectric of constant K fills the gap. K is 1 for a vacuum and very nearly 1 for air. In parallel, C_{eq} = C_{1} + C_{2} + ⋯. In series, for capacitors that were empty at first, [[1|C_{eq}]] = [[1|C_{1}]] + [[1|C_{2}]] + ⋯. The stored energy is U = [[1|2]]CV² = [[1|2]]QV = [[Q²|2C]]. Each cubic meter of the field holds the energy u = [[1|2]]Kε_{0}E². In this unit K is a fixed number, and no charge leaks away.

## How to do it

1. For two plates, put the area in m² and the gap in m into C = [[Kε_{0}A|d]]. Count only the area where the plates face each other.
2. In a network, look for two capacitors in parallel or in series, and replace them by one. Repeat until one is left. Some networks have no such pair and need another method.
3. Work backward. Capacitors in series have the charge of the one that replaced them. Capacitors in parallel have its voltage.
4. Before the gap or the dielectric changes, ask what stays. With the battery off it is Q, so use U = [[Q²|2C]]. With the battery on it is V, so use U = [[1|2]]CV².
5. Check that the energies of the parts add up to the energy of the whole.

## Table

```quarry-table
head:
- A dielectric fills the gap
- 'Battery off: Q stays'
- 'Battery on: V stays'
rows:
- - Capacitance C
  - K times as large
  - K times as large
- - Charge Q
  - The same
  - K times as large
- - Voltage V
  - '[[1|K]] of it'
  - The same
- - Field E in the gap
  - '[[1|K]] of it'
  - The same
- - Stored energy U
  - '[[1|K]] of it'
  - K times as large
```

## Worked example

```quarry-example
id: physics-2/electric-potential-and-capacitance/capacitors-energy-and-dielectrics/example
title: Three capacitors on one battery
q: Capacitors of 6.0 µF and 3.0 µF, both empty at first, are joined in series. The pair is joined in parallel with a capacitor of 4.0 µF, across a battery of 12 V. Find the capacitance of the whole, the charge on the 6.0 µF capacitor and the stored energy.
steps:
- do: 'The series pair: [[1|C_{12}]] = [[1|6.0]] + [[1|3.0]] = [[3|6.0]], so C_{12} = 2.0 µF.'
  because: In series the reciprocals add. The result is smaller than either of the two.
- do: 'The whole: C_{eq} = 2.0 + 4.0 = 6.0 µF.'
  because: The pair and the third capacitor both have the full 12 V. They are in parallel, so the capacitances add.
- do: The pair holds Q = C_{12}V = (2.0 µF)(12 V) = 24 µC, and so does the 6.0 µF capacitor.
  because: Two capacitors in series that start empty hold equal charges.
- do: U = [[1|2]]C_{eq}V² = [[1|2]](6.0 × 10^{−6} F)(12 V)² = 4.32 × 10^{−4} J.
  because: The three together store as much as one capacitor of 6.0 µF at 12 V.
a: |-
  Capacitance: 6.0 µF.
  Charge on the 6.0 µF capacitor: 24 µC.
  Energy: 4.3 × 10^{−4} J, which is 0.43 mJ.
check: The pair has 24 ÷ 6.0 = 4.0 V and 24 ÷ 3.0 = 8.0 V, and these add to 12 V. The three energies are [[1|2]](6.0)(4.0)² = 48, [[1|2]](3.0)(8.0)² = 96 and [[1|2]](4.0)(12)² = 288 µJ. They add to 432 µJ.
visual:
  kind: stage_tiles
  params:
    stages:
    - - "6 and 3 series"
      - "2 µF"
    - - "4 in parallel"
      - "6 µF"
    - - At 12 V
      - "432 µJ"
  caption: Two steps turn the three capacitors into one of 6 µF, which holds 432 µJ at 12 V.
```

## The trap

Reading U = [[1|2]]CV² as "more C, more energy" when the battery is off. Then V falls as C grows. Use U = [[Q²|2C]], which holds the charge that stays. It says that more C means less energy.

## Other ways to see it

```quarry-ways
- label: As water tanks
  text: Picture a tank with upright walls. The water is the charge, its height is the voltage, and the floor area is the capacitance. A wide tank takes more water for each meter of height. Two tanks joined at the bottom fill to one height and act as one wider tank. That is two capacitors in parallel.
- label: Where the energy is
  text: Take the energy in each cubic meter of field, [[1|2]]ε_{0}E², and multiply it by the volume of an empty gap, Ad. With E = [[V|d]] you get [[1|2]] · [[ε_{0}A|d]] · V², which is [[1|2]]CV². So you can think of the energy as spread through the field.
- label: One change, two answers
  text: Charge a capacitor of 10 µF to 10 V. It holds 100 µC and 500 µJ. Now make C twice as large. With the battery off, the charge stays at 100 µC and the energy falls to half. With the battery on, the voltage stays at 10 V and the energy doubles.
  visual:
    kind: value_rows
    params:
      headings:
      - C doubled
      - Battery off
      - Battery on
      rows:
      - - Charge
        - "100 µC"
        - "200 µC"
      - - Voltage
        - "5 V"
        - "10 V"
      - - Energy
        - "250 µJ"
        - "1,000 µJ"
      focus:
      - 3
    caption: The same change of C halves the stored energy in one case and doubles it in the other.
```

## Going further

```quarry-parts
- title: Two flat plates
  plain: 'Take two plates of area A with +Q and −Q, a small gap d apart, with a vacuum or air between them. Away from the edges the field is that of two facing sheets of charge, E = [[Q|ε_{0}A]]. Across the gap the potential changes by V = Ed = [[Qd|ε_{0}A]]. Divide Q by that, and Q cancels: C = [[ε_{0}A|d]]. So the capacitance depends on the plates and the gap, and not on how much charge you put in.'
  facts:
  - Twice the area, twice the capacitance.
  - Half the gap, twice the capacitance.
  - Fill the gap with a dielectric, and the capacitance is K times as large.
- title: In parallel and in series
  plain: Two capacitors are in parallel when both are joined to the same two wires. Each has the full voltage, and their charges add. It is as if one capacitor had more plate area. They are in series when they sit one after the other on a single path. Then they share the voltage. If they start empty, they hold equal charges, because the two plates joined in the middle had no charge at first and can only trade it. It is as if one capacitor had a wider gap.
  facts:
  - In parallel the whole is larger than the largest part.
  - In series the whole is smaller than the smallest part.
  - In series, when both start empty, the smaller capacitor has the larger share of the voltage, because V = [[Q|C]] with the same Q.
  visual:
    kind: value_rows
    params:
      headings:
      - Two capacitors
      - Parallel
      - Series
      rows:
      - - Voltage
        - the same
        - shared
      - - Charge
        - adds up
        - the same
      - - Whole C
        - larger
        - smaller
      focus: []
    caption: In parallel the voltage is the same and the charges add. In series, when both start empty, the charge is the same and the voltages add.
- title: Battery off, battery on
  plain: Slide a dielectric into the empty gap of a charged capacitor until it fills the gap, and C becomes K times as large. The rest depends on the battery. With the battery off, the charge has nowhere to go. The voltage falls to [[1|K]] of its value, and so does the energy. The plates pull the slab in, and that is where the energy goes. With the battery on, the voltage stays, so Q grows to K times its value. The battery moves the extra charge ΔQ through the voltage V, which takes the work V ΔQ. Half of that is stored. If none is lost as heat, the other half pulls the slab in.
  facts:
  - 'Battery off: as the slab goes in, Q stays and the stored energy falls.'
  - 'Battery on: as the slab goes in, V stays and the stored energy grows by half of the battery''s work.'
```

## Common mistakes

```quarry-counter
- wrong: A capacitor with +Q and −Q on its plates holds the charge 2Q.
  why: The charge Q was moved from one plate to the other. Nothing was added, so the two plates together have no net charge.
  right: In C = [[Q|V]], Q is the size of the charge on one plate.
- wrong: In series, C_{eq} = C_{1} + C_{2}.
  why: In series both hold the same Q, and their voltages add. So the same charge takes more volts than it would on one of them.
  right: '[[1|C_{eq}]] = [[1|C_{1}]] + [[1|C_{2}]]. The result is smaller than either of the two.'
```

## Tips

- Two equal capacitors make twice the capacitance of one in parallel, and half of it in series.
- An insulator gives way when the field in it is too strong. In dry air that happens near 3 × 10^{6} V/m, so about 3,000 V can spark across 1 mm. Never go above the voltage printed on a capacitor.
- Do not open a microwave oven, a camera flash or a power supply to look at its capacitor, even with the plug pulled. The capacitor can hold a deadly charge for some time after.

## Reminders

```quarry-remind
- skill: Prefixes for farads
  text: "1 µF = 10^{−6} F and 1 pF = 10^{−12} F. Microfarads times volts give microcoulombs."
- skill: Gauss's law for balls, lines and sheets
  text: Between two wide sheets with +σ and −σ the field is [[σ|ε_{0}]], and here σ = [[Q|A]].
```

## Practice ladder

```quarry-ladder
- id: physics-2/electric-potential-and-capacitance/capacitors-energy-and-dielectrics/ladder/1
  title: 'Rung 1: a tuning capacitor'
  q: A homemade radio is tuned by sliding one metal plate over another. Each plate is 8.0 cm by 7.0 cm, and 1.4 mm of air separates them. With the plates fully overlapped and 168 V between them, find the capacitance, the field, the energy in each cubic meter of the field and the stored energy. The top plate then slides until only half of it covers the lower one, and the voltage is kept at 168 V. Which of the four values change? Leave out the effects at the edges.
  steps:
  - do: A = (0.080 m)(0.070 m) = 5.6 × 10^{−3} m², so C = [[ε_{0}A|d]] = [[(8.85 × 10^{−12})(5.6 × 10^{−3})|1.4 × 10^{−3}]] = 3.54 × 10^{−11} F = 35.4 pF.
    because: In air K is very nearly 1. Only the area where the plates face each other counts.
  - do: E = [[V|d]] = [[168|1.4 × 10^{−3}]] = 1.20 × 10^{5} V/m, and u = [[1|2]]ε_{0}E² = 0.0637 J/m³.
    because: The field is uniform in the gap, so its size is the voltage divided by the gap.
  - do: U = u · Ad = (0.0637)(5.6 × 10^{−3})(1.4 × 10^{−3}) = 5.0 × 10^{−7} J.
    because: The gap has the volume Ad, and the field fills it evenly.
  - do: At half overlap E and u stay the same. C falls to 17.7 pF and U to 2.5 × 10^{−7} J.
    because: E and u depend on V and d, which have not changed. C and U also depend on the area, which is half as large.
  a: |-
    C = 35.4 pF, E = 1.20 × 10^{5} V/m, u = 0.0637 J/m³ and U = 5.0 × 10^{−7} J.
    At half overlap C and U are half as large, and E and u stay the same.
  check: The charge is CV = 5.95 × 10^{−9} C, and [[Q|ε_{0}A]] gives 1.20 × 10^{5} V/m again. The formula with C gives [[1|2]](3.54 × 10^{−11})(168)² = 4.996 × 10^{−7} J, which over the volume of 7.84 × 10^{−6} m³ is 0.0637 J/m³. With 1.77 × 10^{−11} F it gives 2.5 × 10^{−7} J.
- id: physics-2/electric-potential-and-capacitance/capacitors-energy-and-dielectrics/ladder/2
  title: 'Rung 2: a dielectric with the battery off'
  q: A capacitor of 5.0 nF with air in its gap is charged to 40 V and then cut off from the battery. A dielectric with K = 4.0 is slid in until it fills the gap. Find the new capacitance, the new voltage and the change in the stored energy.
  steps:
  - do: 'Before: Q = C_{0}V_{0} = (5.0 nF)(40 V) = 200 nC, and U_{0} = [[1|2]](5.0 × 10^{−9} F)(40 V)² = 4.0 × 10^{−6} J.'
    because: With the battery off the charge has nowhere to go, so 200 nC stays on the plates.
  - do: 'After: C = KC_{0} = 4.0 × 5.0 = 20 nF, and V = [[Q|C]] = [[200 nC|20 nF]] = 10 V.'
    because: The dielectric makes C four times as large, so the same charge needs one quarter of the voltage.
  - do: U = [[Q²|2C]] = [[(200 × 10^{−9})²|2(20 × 10^{−9})]] = 1.0 × 10^{−6} J, so ΔU = 1.0 × 10^{−6} − 4.0 × 10^{−6} = −3.0 × 10^{−6} J.
    because: Q is the number that stays, so the formula with Q is the one to use.
  a: |-
    Capacitance: 20 nF.
    Voltage: 10 V.
    Stored energy: down by 3.0 × 10^{−6} J, to 1.0 × 10^{−6} J.
  check: 'With the new voltage: [[1|2]](20 × 10^{−9})(10)² = 1.0 × 10^{−6} J, one quarter of the 4.0 × 10^{−6} J at the start, as [[1|K]] says.'
- id: physics-2/electric-potential-and-capacitance/capacitors-energy-and-dielectrics/ladder/3
  title: 'Rung 3: a dielectric with the battery on'
  q: A capacitor of 5.0 nF with air in its gap stays joined to a battery of 40 V while a dielectric with K = 4.0 is slid in until it fills the gap. Find the new charge, the new stored energy and the work that the battery does meanwhile.
  steps:
  - do: C = 4.0 × 5.0 = 20 nF, so Q = CV = (20 nF)(40 V) = 800 nC.
    because: The battery holds the voltage at 40 V.
  - do: U = [[1|2]]CV² = [[1|2]](20 × 10^{−9} F)(40 V)² = 1.6 × 10^{−5} J.
    because: V is the number that stays, so the formula with V is the one to use.
  - do: The battery moves ΔQ = 800 − 200 = 600 nC and does the work V ΔQ = (40 V)(600 × 10^{−9} C) = 2.4 × 10^{−5} J.
    because: The capacitor held (5.0 nF)(40 V) = 200 nC before. The voltage is the same for every bit of the extra charge, so there is no half here.
  a: |-
    Charge: 800 nC.
    Stored energy: 1.6 × 10^{−5} J.
    Work of the battery: 2.4 × 10^{−5} J.
  check: 'Charge and energy are both K = 4 times what they were: 800 ÷ 200 = 4, and 1.6 × 10^{−5} ÷ (4.0 × 10^{−6}) = 4. The energy grew by 1.2 × 10^{−5} J, half of the battery''s work, as it must. The other half pulled the slab in.'
```

## Flash cards

```quarry-flash
- id: physics-2/electric-potential-and-capacitance/capacitors-energy-and-dielectrics/flash/1
  q: What do two capacitors of 6 µF make in series, and what in parallel?
  a: "3 µF in series and 12 µF in parallel."
- id: physics-2/electric-potential-and-capacitance/capacitors-energy-and-dielectrics/flash/2
  q: How much energy does each cubic meter of a field E hold in a vacuum?
  a: u = [[1|2]]ε_{0}E², in J/m³.
- id: physics-2/electric-potential-and-capacitance/capacitors-energy-and-dielectrics/flash/3
  q: A charged capacitor is cut off from its battery, and a dielectric is slid in until it fills the gap. Does the stored energy rise or fall?
  a: It falls to [[1|K]] of its value. Q stays and C becomes K times as large, so U = [[Q²|2C]] gets smaller.
```

## More pictures

```quarry-visuals
- kind: explorer
  name: transformations
  params:
    fn: sq
    a: 0.5
    b: 1
    h: 0
    k: 0
  caption: The curve y = ax² has the shape of U = ½CV², with a in the place of ½C. Slide a for a larger or smaller capacitance. Twice the distance from 0 along x gives four times the height.
```

![graph](./assets/diagrams/capacitors-energy-and-dielectrics-picture-2.svg)
