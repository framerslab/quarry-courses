---
id: "1568a4c9-6e9f-5194-afc9-8a2a9e1c4aec"
slug: resistor-networks-and-kirchhoff
title: Resistors and Kirchhoff's rules
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/dc-circuits-and-rc-transients/resistor-networks-and-kirchhoff
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Resistors and Kirchhoff's rules

## In plain words

Cars that enter a crossroads drive out again, and a hike that ends where it began climbs as much as it descends. Two rules say the same of every circuit in this unit. The **junction rule**: where wires meet, the current that arrives equals the current that leaves. The **loop rule**: go once around any closed path, and the rises and drops in voltage add to zero. They are called Kirchhoff's rules. Two shortcuts follow. Resistors one after another on a single path are in **series**: they carry the same current. Resistors that join the same two points are in **parallel**: they have the same voltage. One resistor that could stand in for the whole group has the group's **equivalent resistance**.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      B[Battery 18 V] -->|2.0 A| L[Lead 3.0 Ω]
      L -->|1.2 A| X[Lamp 10 Ω]
      L -->|0.80 A| Y[Lamp 15 Ω]
      X --> Z[Back to battery]
      Y --> Z
  title: One path, then two, then one
caption: "2.0 A leaves the battery, splits into 1.2 A and 0.80 A, and joins again: 1.2 + 0.80 = 2.0."
```

![One path, then two, then one. Battery 18 V leads to Lead 3.0 Ω (2.0 A). Lead 3.0 Ω leads to Lamp 10 Ω (1.2 A) and Lamp 15 Ω (0.80 A). Lamp 10 Ω leads to Back to battery. Lamp 15 Ω leads to Back to battery.](./assets/diagrams/resistor-networks-and-kirchhoff-picture-1.svg)

## Why it works

Charge is conserved, and in a steady circuit it does not pile up at a junction, so what comes in goes out. Energy is conserved too: a charge that goes around a loop and is back where it began has gained as much as it lost.

In series the current I is shared, and the loop rule adds the voltages: V = I R_{1} + I R_{2} = I(R_{1} + R_{2}). In parallel the voltage V is shared, and the junction rule adds the currents: I = [[V|R_{1}]] + [[V|R_{2}]]. Each new branch adds a current, so the same battery drives more and the resistance of the group is lower.

## The rule

At a junction: ΣI_{in} = ΣI_{out}. Around a closed loop: ΣΔV = 0. The sign Σ means add them all.
Series: R = R_{1} + R_{2} + ⋯.
Parallel: [[1|R]] = [[1|R_{1}]] + [[1|R_{2}]] + ⋯, which for two resistors is R = [[R_{1} R_{2}|R_{1} + R_{2}]]. A parallel group always has less resistance than its smallest member.

## How to do it

1. Mark every point where wires meet. Points joined by a wire count as one point when its resistance is too small to matter.
2. Find two resistors in series (one path, no junction between them) or in parallel (both ends shared). Replace them with their equivalent resistance.
3. Repeat until one resistor is left. The battery's current is then I = [[V|R]], with V the voltage it holds at its ends. If no two resistors are left in series or in parallel, go on with the two rules, as in the lesson on circuits with two loops.
4. Unfold one step at a time. In a series pair both carry the same current. In a parallel pair both have the same voltage.
5. Check one junction and one loop.

## Table

```quarry-table
head:
- Compare
- Series
- Parallel
rows:
- - What is shared
  - the current
  - the voltage
- - What adds
  - the voltages
  - the currents
- - Resistance of two
  - R_{1} + R_{2}
  - '[[R_{1} R_{2}|R_{1} + R_{2}]]'
- - Who takes more power
  - the larger R
  - the smaller R
```

## Worked example

```quarry-example
id: physics-2/dc-circuits-and-rc-transients/resistor-networks-and-kirchhoff/example
title: Two work lamps on one lead
q: An 18 V tool battery feeds two lamps through a thin lead of 3.0 Ω. The lamps are in parallel, with resistances 10 Ω and 15 Ω. Find the current from the battery, the voltage across the lamps and the current in each lamp.
steps:
- do: 'The lamps together: [[10 · 15|10 + 15]] = [[150|25]] = 6.0 Ω.'
  because: They join the same two points, so they are in parallel.
- do: 'The whole circuit: 3.0 + 6.0 = 9.0 Ω.'
  because: All the current goes through the lead first, so the lead is in series with the group.
- do: I = [[18|9.0]] = 2.0 A.
  because: 'One battery and one equivalent resistor: Ohm''s law.'
- do: 'Voltage across the lamps: 2.0 · 6.0 = 12 V.'
  because: The full 2.0 A passes through the group's 6.0 Ω.
- do: 'Lamp currents: [[12|10]] = 1.2 A and [[12|15]] = 0.80 A.'
  because: Each lamp has the whole 12 V across it.
a: |-
  Battery current: 2.0 A
  Voltage across the lamps: 12 V
  10 Ω lamp: 1.2 A
  15 Ω lamp: 0.80 A
check: 'Junction: 1.2 + 0.80 = 2.0 A. Loop: 18 − 2.0 · 3.0 − 12 = 0 V. Power: the battery gives 2.0 · 18 = 36 W, and the parts take 12 + 14.4 + 9.6 = 36 W.'
```

## The trap

Going by the look of the drawing. Two resistors drawn side by side are in parallel only if both ends of one are joined to both ends of the other. Two drawn in a line are in series only if no wire branches off between them. Trace the wires, not the picture.

## Other ways to see it

```quarry-ways
- label: As doors
  text: 'A hall with one narrow door empties slowly. Open a second door, even a narrower one, and people leave faster, because some of them now use it. A resistor added in parallel is another door: the total resistance goes down, however large the new resistor is.'
- label: By shares
  text: 'In series the larger resistor takes the larger share of the voltage: V_{1} = V · [[R_{1}|R_{1} + R_{2}]]. This is called a voltage divider. In parallel the smaller resistor takes the larger share of the current: I_{1} = I · [[R_{2}|R_{1} + R_{2}]]. In the example the 10 Ω lamp gets [[15|25]] of 2.0 A, which is 1.2 A.'
- label: With meters
  text: 'To measure a current, the charge has to go through the meter, so an ammeter is put into the path, in series, and has almost no resistance. Never join it straight across a battery: with so little in the way, a dangerously large current would run. A voltmeter compares two points, so it is joined across them, in parallel, and has a very large resistance so that almost no current takes that way.'
- label: Inside a chip
  text: 'In CMOS, the usual kind of logic chip, a transistor works as a switch: a signal gives it a small resistance or a very large one. As a rough model, a logic gate is then a divider of two such resistors between the supply and zero volts. With the small resistance above the output and the very large one below, the output sits close to the supply, and that is read as a 1. The other way around it is read as a 0.'
```

## Common mistakes

```quarry-counter
- wrong: "10 Ω and 15 Ω in parallel give [[1|10]] + [[1|15]] = [[1|6]] Ω."
  why: The sum of the reciprocals is [[1|R]], not R.
  right: 'Turn it over: R = 6.0 Ω, a little less than the 10 Ω.'
- wrong: A third lamp in parallel makes the first two dimmer, because the battery's current is now shared three ways.
  why: A battery does not give a fixed current. Each lamp has the full voltage and draws its own.
  right: Straight across an ideal battery the first two do not change, and the battery's current goes up.
```

## Tips

- Check each parallel result against its smallest member. If your answer is not smaller than that, a step went wrong.
- Two equal resistors in parallel give half of one. Three equal ones give a third.

## Reminders

```quarry-remind
- skill: Current, Ohm's law, and power
  text: From one end of a resistor to the other, along the current, the potential changes by ΔV = −I R.
```

## Practice ladder

```quarry-ladder
- id: physics-2/dc-circuits-and-rc-transients/resistor-networks-and-kirchhoff/ladder/rung-1-three-in-a-row
  title: 'Rung 1: three in a row'
  q: Resistors of 40 Ω, 60 Ω and 20 Ω sit one after another across 6.0 V. Find the current and the voltage across each.
  steps:
  - do: R = 40 + 60 + 20 = 120 Ω.
    because: One path, so they are in series.
  - do: I = [[6.0|120]] = 0.050 A.
    because: The same current runs through all three.
  - do: 'Voltages: 0.050 · 40 = 2.0 V, 0.050 · 60 = 3.0 V, 0.050 · 20 = 1.0 V.'
    because: Ohm's law for each one.
  a: "0.050 A\n2.0 V, 3.0 V and 1.0 V"
  check: "2.0 + 3.0 + 1.0 = 6.0 V. Each voltage divided by its resistance gives the one current: [[2.0|40]], [[3.0|60]] and [[1.0|20]] are all 0.050 A."
- id: physics-2/dc-circuits-and-rc-transients/resistor-networks-and-kirchhoff/ladder/rung-2-three-side-by-side
  title: 'Rung 2: three side by side'
  q: Resistors of 8.0 Ω, 12 Ω and 24 Ω are in parallel across 24 V. Find the equivalent resistance and the total current.
  steps:
  - do: '[[1|R]] = [[1|8]] + [[1|12]] + [[1|24]] = [[3|24]] + [[2|24]] + [[1|24]] = [[6|24]].'
    because: In parallel the reciprocals add, over the common denominator 24.
  - do: R = [[24|6]] = 4.0 Ω.
    because: The sum is [[1|R]], so turn it over at the end.
  - do: I = [[24|4.0]] = 6.0 A.
    because: The whole 24 V is across the group.
  a: "4.0 Ω and 6.0 A"
  check: One by one the currents are [[24|8]] = 3.0 A, [[24|12]] = 2.0 A and [[24|24]] = 1.0 A, which add to 6.0 A, and [[24|6.0]] = 4.0 Ω.
- id: physics-2/dc-circuits-and-rc-transients/resistor-networks-and-kirchhoff/ladder/rung-3-the-missing-resistor
  title: 'Rung 3: the missing resistor'
  q: You have a 30 Ω resistor and need 12 Ω. What resistor do you put in parallel with it?
  steps:
  - do: '[[1|R]] = [[1|12]] − [[1|30]].'
    because: The two reciprocals must add to [[1|12]], so subtract the one you have.
  - do: '[[1|12]] − [[1|30]] = [[5|60]] − [[2|60]] = [[3|60]], so R = 20 Ω.'
    because: Common denominator 60, then turn the fraction over.
  a: "20 Ω"
  check: '[[30 · 20|30 + 20]] = [[600|50]] = 12 Ω.'
- id: physics-2/dc-circuits-and-rc-transients/resistor-networks-and-kirchhoff/ladder/rung-4-a-divider-that-sags
  title: 'Rung 4: a divider that sags'
  q: A 1.0 kΩ resistor (1 kΩ is 1,000 Ω) and a 3.0 kΩ resistor are in series across 12 V, and a wire is taken from the point between them to give an output, measured across the 3.0 kΩ. Find the output voltage. Then a 1.5 kΩ sensor is joined across the 3.0 kΩ. What is the output now?
  steps:
  - do: 'With no sensor: I = [[12 V|4.0 kΩ]] = 3.0 mA, and the output is 3.0 mA · 3.0 kΩ = 9.0 V.'
    because: Volts divided by kilohms give milliamperes. The two resistors are in series.
  - do: With the sensor, the lower part is [[3.0 · 1.5|3.0 + 1.5]] = 1.0 kΩ.
    because: The sensor joins the same two points as the 3.0 kΩ resistor, so the two are in parallel.
  - do: I = [[12 V|2.0 kΩ]] = 6.0 mA, and the output is 6.0 mA · 1.0 kΩ = 6.0 V.
    because: Now 1.0 kΩ is in series with 1.0 kΩ, so each takes half of the 12 V.
  a: "9.0 V without the sensor, 6.0 V with it"
  check: Without the sensor the 1.0 kΩ resistor takes 3.0 mA · 1.0 kΩ = 3.0 V, and 3.0 + 9.0 = 12 V. With it, 6.0 mA arrives at the middle point, and [[6.0 V|3.0 kΩ]] + [[6.0 V|1.5 kΩ]] = 2.0 + 4.0 = 6.0 mA leaves it.
- id: physics-2/dc-circuits-and-rc-transients/resistor-networks-and-kirchhoff/ladder/rung-5-fold-from-the-far-end
  title: 'Rung 5: fold from the far end'
  q: 'A 24 V battery feeds a 2.0 Ω resistor that ends at point P. From P two paths lead back to the battery: one is a 15 Ω resistor, the other is 4.0 Ω followed by 6.0 Ω. Find the voltage across the 6.0 Ω resistor.'
  steps:
  - do: "4.0 + 6.0 = 10 Ω, and [[15 · 10|15 + 10]] = 6.0 Ω."
    because: 'Start as far from the battery as you can: series inside the second path, then the two paths in parallel.'
  - do: The whole circuit is 2.0 + 6.0 = 8.0 Ω, so I = [[24|8.0]] = 3.0 A.
    because: The 2.0 Ω resistor carries all the current.
  - do: The paths from P have 24 − 3.0 · 2.0 = 18 V.
    because: The 2.0 Ω resistor drops 6.0 V first.
  - do: The second path carries [[18|10]] = 1.8 A, so the 6.0 Ω resistor has 1.8 · 6.0 = 10.8 V.
    because: Both of its resistors carry the same current.
  a: "10.8 V"
  check: The 15 Ω path carries [[18|15]] = 1.2 A, and 1.2 + 1.8 = 3.0 A at P. In the second path 1.8 · 4.0 + 10.8 = 7.2 + 10.8 = 18 V.
```

## Flash cards

```quarry-flash
- id: physics-2/dc-circuits-and-rc-transients/resistor-networks-and-kirchhoff/flash/which-two-conservation-laws-stand-behind
  q: Which two conservation laws stand behind Kirchhoff's rules?
  a: Charge, for the junction rule, and energy, for the loop rule.
- id: physics-2/dc-circuits-and-rc-transients/resistor-networks-and-kirchhoff/flash/what-do-resistors-in-series-share
  q: What do resistors in series share, and what do resistors in parallel share?
  a: In series, the current. In parallel, the voltage.
- id: physics-2/dc-circuits-and-rc-transients/resistor-networks-and-kirchhoff/flash/three-15-resistors-are-in-parallel
  q: Three 15 Ω resistors are in parallel. What is their equivalent resistance?
  a: "5.0 Ω, a third of one of them."
- id: physics-2/dc-circuits-and-rc-transients/resistor-networks-and-kirchhoff/flash/a-sensor-is-joined-across-the
  q: A sensor is joined across the lower resistor of a voltage divider. What happens to the output voltage?
  a: It falls, because the lower part now has less resistance.
```
