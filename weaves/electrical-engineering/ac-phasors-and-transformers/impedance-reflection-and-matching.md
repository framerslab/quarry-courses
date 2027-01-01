---
id: a5cb1f3d-ae0d-59ac-82f4-0b4b388eca8f
slug: impedance-reflection-and-matching
title: Reflected impedance and matching
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/ac-phasors-and-transformers/impedance-reflection-and-matching
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Reflected impedance and matching

## In plain words

A transformer changes how large a load looks to the source that feeds it. All the source can feel is how much current it must give for its voltage. In the last lesson's picture a load took 0.6 A at 3 V, so it was 5 Ω, while the source gave 0.2 A at 9 V. To the source that is 9 ÷ 0.2 = 45 Ω. The load looks nine times larger, because the voltage is three times as high and the current three times as low. This is **reflected impedance**. It is useful because a source with resistance of its own gives the most power to a load of one particular size. Choosing the turns so that a load looks that size is **impedance matching**.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Seen by
  - V and I
  - V ÷ I
  rows:
  - - load
    - "3 V, 0.6 A"
    - "5 Ω"
  - - source
    - "9 V, 0.2 A"
    - "45 Ω"
  focus:
  - 2
caption: One 5 Ω load, 90 turns to 30. From the primary it looks like 3² · 5 = 45 Ω.
```

![Values compared in marked rows](./assets/diagrams/impedance-reflection-and-matching-picture-1.svg)

## Why it works

Divide V_{1} = [[N_{1}|N_{2}]]V_{2} by I_{1} = [[N_{2}|N_{1}]]I_{2}. The turns ratio enters once through the voltage and once through the current, so it is squared. In a loose pair of coils, the second loop gives I_{2} = [[jωMI_{1}|Z_{22}]], where Z_{22} is the whole impedance of that loop. The first loop then holds the voltage −jωMI_{2} = [[ω²M²|Z_{22}]]I_{1}, because −j · j = 1. That is what an impedance of [[ω²M²|Z_{22}]] in series would do, so the second loop appears in the first as one more series part.

## The rule

Through an ideal transformer, a load Z_{L} looks like Z_{in} = ([[N_{1}|N_{2}]])²Z_{L} from the primary. Through a loose pair of coils, Z_{in} = Z_{11} + [[ω²M²|Z_{22}]], where Z_{11} is the first loop's own impedance with jωL_{1} in it, and Z_{22} is the second loop's with jωL_{2} and the load in it. A source with the Thevenin voltage V_{th}, as an RMS value, and the impedance Z_{th} = R_{th} + jX_{th}, with R_{th} > 0, gives the most average power to the load Z_{th}^{*} = R_{th} − jX_{th}. That power is [[V_{th}²|4R_{th}]].

## How to do it

1. Ideal transformer: multiply the load by the square of (turns on the side you look from ÷ turns on the load's side).
2. Loose coils: find Z_{22}, divide ω²M² by it, and add the result to Z_{11}.
3. Solve the source's loop with the reflected impedance in place of the transformer.
4. To match a source, find the load it wants, the conjugate of its own impedance. The turns ratio is the root of (resistance wanted ÷ resistance of the load). The transformer multiplies the load's reactance by the same factor, so a reactance that does not fit needs a coil or a capacitor of its own.
5. Check by power: what goes into the reflected resistance is what the second loop uses, in the load and in any resistance of its own coil.

## Worked example

```quarry-example
id: electrical-engineering/ac-phasors-and-transformers/impedance-reflection-and-matching/example
title: A weak sensor and a small coil
q: A sensor gives 3 V RMS with nothing connected and has 450 Ω of resistance inside. It has to drive a coil that acts like a 2 Ω resistor. What turns ratio of an ideal transformer gives the coil the most power, and how much is it?
steps:
- do: The sensor wants to see 450 Ω.
  because: The best load is the conjugate of the source's impedance, and for a plain resistance that is the same resistance.
- do: '([[N_{1}|N_{2}]])² · 2 = 450, so ([[N_{1}|N_{2}]])² = 225 and N_{1} : N_{2} = 15 : 1.'
  because: The coil is multiplied by the square of the turns ratio.
- do: P = [[3²|4 · 450]] = [[9|1,800]] = 0.005 W.
  because: At a match the load gets [[V_{th}²|4R_{th}]].
a: "15 : 1, with the sensor on the side with more turns, and 5 mW"
check: The sensor's loop is 450 + 450 = 900 Ω, so I_{1} = 3 ÷ 900 A and I_{2} = 15 · 3 ÷ 900 = 0.05 A. The coil gets 0.05² · 2 = 0.005 W. Joined directly, it would get only (3 ÷ 452)² · 2 ≈ 0.000088 W.
```

## The trap

Multiplying by the turns ratio once. Through a 3 : 1 transformer a 5 Ω load looks like 45 Ω, not 15 Ω. The voltage brings one factor of 3 and the current brings the other.

## Other ways to see it

```quarry-ways
- label: As a closed box
  text: Put an ideal transformer and its resistor load in a box with two wires coming out. On paper, apply 9 V to the wires and find 0.2 A in step with it. A box with a plain 45 Ω resistor inside would do the same. In steady state at one frequency the source cannot tell the two boxes apart, so there you may put one in place of the other when you work out what the source does.
- label: Matching with numbers
  text: A source of 12 V RMS has 9 Ω inside it. A small load draws a large current but gets little of the voltage. A large load gets the voltage but draws little current. In between, at 9 Ω, the power is highest.
  visual:
    kind: value_rows
    params:
      headings:
      - Load
      - Current
      - Power
      rows:
      - - "3 Ω"
        - "1 A"
        - "3 W"
      - - "9 Ω"
        - "0.667 A"
        - "4 W"
      - - "27 Ω"
        - "0.333 A"
        - "3 W"
      focus:
      - 2
    caption: "12 V RMS behind 9 Ω: the load of 9 Ω gets the most power, 4 W."
- label: When the source has reactance too
  text: The size of the current is the source voltage divided by the size of the whole loop's impedance. Any reactance left over in the loop makes that larger than the resistances alone. Give the load the opposite of the source's reactance and the two cancel, as a coil and a capacitor do at resonance. What is left is two resistances, and those should be equal. So the best load is the conjugate of the source's impedance.
```

## Common mistakes

```quarry-counter
- wrong: Seen from the side with fewer turns, an impedance on the side with more turns looks larger.
  why: From the side with fewer turns the voltage is lower and the current is higher, so V ÷ I is smaller.
  right: It looks smaller, by the square of the turns ratio. The larger value is always seen from the side with more turns.
- wrong: Matching gives the most power, so every power supply should be matched to its load.
  why: At a match the source's own resistance turns as much power into heat as the load receives, so half is lost.
  right: Match a weak signal, where getting the most power out is what counts. A power supply is built with far less resistance than its load, so that little is lost inside it.
```

## Tips

- The side with more turns sees the larger impedance.
- For a match, the turns ratio is the square root of the ratio of the two resistances.
- Loose coils change the sign of the reactance they reflect: a second loop that acts like a coil adds a capacitor's reactance to the first.

## Reminders

```quarry-remind
- skill: Coupled inductors and transformers
  text: V_{2} = [[N_{2}|N_{1}]]V_{1} and I_{1} = [[N_{2}|N_{1}]]I_{2}.
- skill: Superposition, Thevenin, and Norton
  text: Seen from two terminals, a linear circuit with a definite open-circuit voltage acts like one voltage source in series with one impedance.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/ac-phasors-and-transformers/impedance-reflection-and-matching/ladder/rung-1-reflect-a-complex-load
  title: 'Rung 1: reflect a complex load'
  q: 'An ideal transformer with N_{1} : N_{2} = 5 : 2 has a load of 8 + j4 Ω on its secondary. What does the primary side look like?'
  steps:
  - do: The factor is ([[5|2]])² = 6.25.
    because: You look from the 5 side at a load on the 2 side, and the ratio is squared.
  - do: "6.25(8 + j4) = 50 + j25 Ω."
    because: The factor is a real number, so it stretches both parts and keeps the angle.
  a: "50 + j25 Ω"
  check: With 1 A in the load, V_{2} has the parts 8 and 4 V, so V_{1} has 2.5 times those, 20 and 10 V. And I_{1} = 1 ÷ 2.5 = 0.4 A. Dividing gives 50 and 25 Ω.
- id: electrical-engineering/ac-phasors-and-transformers/impedance-reflection-and-matching/ladder/rung-2-from-the-load-s-side
  title: 'Rung 2: from the load''s side'
  q: 'On paper, a source of 24 V RMS with 90 Ω inside feeds a 3 : 1 ideal transformer, with the source on the side with more turns. What does a load on the other side see, and what current does a 6 Ω load take?'
  steps:
  - do: The load sees 24 ÷ 3 = 8 V with 90 ÷ 3² = 10 Ω behind it.
    because: You look from the side with fewer turns, so the voltage shrinks by 3 and the resistance by 3².
  - do: I_{2} = 8 ÷ (10 + 6) = 0.5 A.
    because: What the load sees is a Thevenin equivalent, one voltage and one resistance in series with the load.
  a: "8 V RMS behind 10 Ω, and 0.5 A RMS"
  check: From the source's side the load is 9 · 6 = 54 Ω, so I_{1} = 24 ÷ 144 = [[1|6]] A, and I_{2} = 3 · [[1|6]] = 0.5 A.
- id: electrical-engineering/ac-phasors-and-transformers/impedance-reflection-and-matching/ladder/rung-3-through-loose-coils
  title: 'Rung 3: through loose coils'
  q: The first loop is a source of 10 ∠ 0° V RMS, a 2 Ω resistor and a coil with ωL_{1} = 14 Ω. The second loop is a coil with ωL_{2} = 8 Ω and a 6 Ω load. The coils have ωM = 10 Ω. Find the impedance the source sees, and I_{1}.
  steps:
  - do: Z_{11} = 2 + j14 Ω and Z_{22} = 6 + j8 Ω.
    because: Each loop's own parts are in series.
  - do: The reflected part is [[10²|6 + j8]] = [[100(6 − j8)|100]] = 6 − j8 Ω.
    because: It is ω²M² ÷ Z_{22}, and (6 + j8)(6 − j8) = 100.
  - do: Z_{in} = 2 + j14 + 6 − j8 = 8 + j6 = 10 ∠ 36.9° Ω, so I_{1} = 1 ∠ −36.9° A.
    because: The reflected part is in series with the first loop.
  a: Z_{in} = 8 + j6 Ω and I_{1} ≈ 1 ∠ −36.9° A RMS
  check: The size of I_{2} is ωM|I_{1}| ÷ |Z_{22}| = 10 · 1 ÷ 10 = 1 A. The two resistors use 1² · 2 + 1² · 6 = 8 W, and the source gives 10 · 1 · 0.8 = 8 W. And (8 + j6)(0.8 − j0.6) = 10, the source's voltage.
- id: electrical-engineering/ac-phasors-and-transformers/impedance-reflection-and-matching/ladder/rung-4-match-a-source-with-reactance
  title: 'Rung 4: match a source with reactance'
  q: 'A source of 12 V RMS at ω = 1,500 rad/s has the impedance 18 + j24 Ω. It feeds a load through a 3 : 1 ideal transformer, with the source on the side with more turns. What resistor and capacitor in series make the load that gets the most power, and how much power is it?'
  steps:
  - do: At the primary the source wants 18 − j24 Ω.
    because: The best load is the conjugate of the source's impedance.
  - do: The load itself is [[18 − j24|3²]] = 2 − j[[8|3]] Ω, so R = 2 Ω.
    because: Seen from the primary it is multiplied by 9, so divide by 9 to find it.
  - do: '[[1|ωC]] = [[8|3]] Ω gives C = [[3|8 · 1,500]] = 0.00025 F.'
    because: A capacitor's impedance is −[[j|ωC]].
  - do: P = [[12²|4 · 18]] = 2 W.
    because: An ideal transformer passes on all the power that the source gives a matched load.
  a: R = 2 Ω and C = 250 μF, and 2 W
  check: The reactances cancel, so I_{1} = 12 ÷ 36 = [[1|3]] A and I_{2} = 3 · [[1|3]] = 1 A. The 2 Ω resistor gets 1² · 2 = 2 W.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/ac-phasors-and-transformers/impedance-reflection-and-matching/flash/a-7-load-behind-a
  q: 'A 7 Ω load behind a 2 : 1 ideal transformer. What does the 2 side see?'
  a: "28 Ω, because 2² · 7 = 28."
- id: electrical-engineering/ac-phasors-and-transformers/impedance-reflection-and-matching/flash/which-load-gets-the-most-power
  q: Which load gets the most power from a source of impedance 5 + j2 Ω?
  a: "5 − j2 Ω, the conjugate: the reactances cancel and the resistances are equal."
- id: electrical-engineering/ac-phasors-and-transformers/impedance-reflection-and-matching/flash/the-impedance-that-loose-coils-reflect
  q: The impedance that loose coils reflect into the first loop?
  a: '[[ω²M²|Z_{22}]], with Z_{22} the whole impedance of the second loop.'
```
