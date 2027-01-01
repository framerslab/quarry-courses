---
id: "43bf8575-60a9-55d0-b917-f70d0477896d"
slug: switching-and-dc-steady-state
title: Switching and DC steady state
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/energy-storage-and-transients/switching-and-dc-steady-state
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Switching and DC steady state

## In plain words

When a switch moves, a capacitor or an inductor starts from where it was, as the water in a bucket does when you open a tap. So you look at three moments. The first is the instant before the switch moves, written t = 0⁻. The second is the instant after, written t = 0⁺. A capacitor's voltage and an inductor's current are the same at both. Other voltages and currents may jump. The third moment is long after, when nothing changes any more, called **DC steady state**. A capacitor then carries no current, so it acts as a gap in the wire, an open circuit. An inductor then has no voltage across it, so it acts as plain wire, a short circuit.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: The switch opens at t = 0
    data:
      values:
      - t: -60
        "y": 6
      - t: 0
        "y": 6
      - t: 20
        "y": 4.67
      - t: 40
        "y": 3.64
      - t: 60
        "y": 2.83
      - t: 80
        "y": 2.21
      - t: 110
        "y": 1.52
      - t: 140
        "y": 1.04
      - t: 180
        "y": 0.63
      - t: 220
        "y": 0.38
      - t: 270
        "y": 0.21
      - t: 320
        "y": 0.11
    encoding:
      x:
        field: t
        type: quantitative
        title: time (ms)
      "y":
        field: "y"
        type: quantitative
        title: volts, milliamps
        scale:
          domain:
          - -2
          - 8
    layer:
    - mark: line
    - mark: line
      data:
        values:
        - t: -60
          "y": 0
        - t: 0
          "y": 0
        - t: 0
          "y": -1.5
        - t: 20
          "y": -1.17
        - t: 40
          "y": -0.91
        - t: 60
          "y": -0.71
        - t: 80
          "y": -0.55
        - t: 110
          "y": -0.38
        - t: 140
          "y": -0.26
        - t: 180
          "y": -0.16
        - t: 220
          "y": -0.1
        - t: 270
          "y": -0.05
        - t: 320
          "y": -0.03
    - mark: text
      data:
        values:
        - t: 60
          "y": 2.83
          label: v (volts)
        - t: 60
          "y": -0.71
          label: i (milliamps)
      encoding:
        text:
          field: label
caption: The capacitor of the worked example. Its voltage carries on from 6 V with no jump. Its current jumps from 0 to −1.5 mA. Both then fade to 0.
```

![The switch opens at t = 0. volts, milliamps by time (ms). Solid line: from 6 at −60 level to 6 at 0 and down to 0.11 at 320. Dashed line: from 0 at −60 level to 0 at 0, down to −1.5 at 0 and up to −0.03 at 320. Marked: v (volts) and i (milliamps).](./assets/diagrams/switching-and-dc-steady-state-picture-1.svg)

## Why it works

A jump is a change in no time at all, which is a slope without limit. For a capacitor that would take an unlimited current, since i = C [[dv|dt]], and the resistance in a real circuit does not allow one. For an inductor it would take an unlimited voltage. With constant sources, and resistance to use up any swinging, every slope dies away in the end. Then i = C · 0 = 0 for each capacitor and v = L · 0 = 0 for each inductor, which is what a gap and a wire do.

## The rule

In a circuit whose voltages and currents stay finite, v_{C}(0⁺) = v_{C}(0⁻) and i_{L}(0⁺) = i_{L}(0⁻). In DC steady state, with constant sources and nothing changing, each capacitor acts as an open circuit (i_{C} = 0) and each inductor acts as a short circuit (v_{L} = 0).

## How to do it

1. Before: if the circuit has had a long time to settle, draw each capacitor as a gap and each inductor as a wire, with the switch in its old position. Find v_{C}(0⁻) and i_{L}(0⁻).
2. Carry those two kinds of value across to 0⁺, and nothing else.
3. The instant after: put the switch in its new position. Treat each capacitor as a source of its voltage v_{C}(0⁺) and each inductor as a source of its current i_{L}(0⁺). Then find any other value with Ohm's law and Kirchhoff's laws.
4. Long after: keep the new switch position, draw gaps and wires again, and solve once more.

## Worked example

```quarry-example
id: electrical-engineering/energy-storage-and-transients/switching-and-dc-steady-state/example
title: A supply is cut off
q: A 9 V supply feeds a node through a switch and a 2 kΩ resistor. From the node to ground run a 4 kΩ resistor and, beside it, a 20 μF capacitor. The switch has been closed for a long time, and at t = 0 it opens. Find the capacitor's voltage, and its current counted into its + terminal, before, the instant after, and long after.
steps:
- do: 'Before: the capacitor is a gap, so v_{C}(0⁻) = 9 · [[4|2 + 4]] = 6 V and i_{C}(0⁻) = 0.'
  because: The circuit had settled, and with the gap the two resistors form a voltage divider.
- do: 'The instant after: v_{C}(0⁺) = 6 V.'
  because: A capacitor's voltage does not jump.
- do: 'The 4 kΩ resistor has 6 V across it, so it carries [[6 V|4 kΩ]] = 1.5 mA. That current now comes from the capacitor: i_{C}(0⁺) = −1.5 mA.'
  because: The open switch leaves the capacitor as the only source, and the current leaves its + terminal.
- do: 'Long after: v_{C} = 0 V and i_{C} = 0.'
  because: The stored energy has turned into heat in the 4 kΩ resistor.
a: |-
  Before: 6 V and 0 mA
  The instant after: 6 V and −1.5 mA
  Long after: 0 V and 0 mA
check: 'The voltage has the same value at 0⁻ and at 0⁺, and only the current jumped. The currents at the node also balance at 0⁺: 1.5 mA out of the capacitor equals 1.5 mA into the resistor. Long after, 0 V across 4 kΩ drives 0 mA, so nothing changes any more.'
visual:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        S[9 V] --> W[Switch]
        W --> R1[2 kΩ]
        R1 --> R2[4 kΩ]
        R1 --> C[20 μF]
        R2 --> G[0 V]
        C --> G
    title: The switch opens at t = 0
  caption: The switch sits between the 9 V supply and the 2 kΩ resistor. The 4 kΩ resistor and the 20 μF capacitor both run on to ground, 0 V.
```

## The trap

Carrying the wrong quantity across the switch. A capacitor's current and an inductor's voltage can jump, and so can the voltage of a resistor. Carry only v_{C} and i_{L}, then work out the rest at 0⁺.

## Other ways to see it

```quarry-ways
- label: As two opposite pictures
  text: Think of parts that start at rest, an empty capacitor and an inductor with no current, in a circuit where no current or voltage grows without limit. At the first instant the capacitor has 0 V, as a wire has, and the inductor has 0 A, as a gap has. Once the circuit has settled, the two have changed places.
  visual:
    kind: value_rows
    params:
      headings:
      - At rest
      - t = 0⁺
      - t → ∞
      rows:
      - - C
        - wire
        - gap
      - - L
        - gap
        - wire
      focus: []
    caption: 'Parts that start at rest: what each one acts as at the first instant and long after.'
- label: As energy
  text: A capacitor at 6 V holds energy, and so does an inductor with a current. Energy takes time to arrive or to leave, because moving it in no time at all would take unlimited power. So the size of v_{C} and the size of i_{L} cannot jump. A flip to the opposite sign would keep the energy, but it would take an unlimited current in the capacitor, or an unlimited voltage across the inductor.
```

## Common mistakes

```quarry-counter
- wrong: The capacitor's current was 0 before the switch opened, so it is 0 the instant after.
  why: Only its voltage is held. The current is whatever the new circuit asks for at that voltage.
  right: In the worked example i_{C} jumps from 0 to −1.5 mA.
- wrong: An empty capacitor acts as a gap at the instant it is connected.
  why: Its voltage is 0 V at that instant, and a part with 0 V across it acts as a wire. It is a gap only once its voltage has stopped changing.
  right: At 0⁺ an empty capacitor acts as a wire. In DC steady state it acts as a gap.
```

## Tips

- Write v_{C}(0⁻) or i_{L}(0⁻) first, before you look at the new circuit.
- Draw the circuit three times, once for each moment. Most mistakes come from solving one drawing with the values of another.

## Reminders

```quarry-remind
- skill: Capacitors and inductors
  text: 'i = C [[dv|dt]] and v = L [[di|dt]]: with no slope, a capacitor has no current and an inductor has no voltage.'
- skill: Voltage divider
  text: 'Two resistors in series share the supply: v_{2} = V · [[R_{2}|R_{1} + R_{2}]].'
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/energy-storage-and-transients/switching-and-dc-steady-state/ladder/rung-1-a-capacitor-long-after
  title: 'Rung 1: a capacitor long after'
  q: A 7 V supply, a 3 kΩ resistor and a capacitor have been joined in one loop for a long time. Find the current and the capacitor's voltage.
  steps:
  - do: The capacitor is a gap, so the current is 0.
    because: This is DC steady state.
  - do: The resistor drops 3 kΩ × 0 = 0 V, so the capacitor has all 7 V.
    because: The voltages around the loop add up to the supply's.
  a: "0 A and 7 V"
  check: "7 V = 0 V across the resistor + 7 V across the capacitor."
- id: electrical-engineering/energy-storage-and-transients/switching-and-dc-steady-state/ladder/rung-2-an-inductor-long-after
  title: 'Rung 2: an inductor long after'
  q: A 12 V supply, a 60 Ω resistor and an inductor have been joined in one loop for a long time. Find the current and the inductor's voltage.
  steps:
  - do: The inductor is a wire, so its voltage is 0 V.
    because: This is DC steady state.
  - do: The resistor has all 12 V, so i = [[12 V|60 Ω]] = 0.2 A.
    because: Ohm's law sets the current once the inductor is out of the way.
  a: "0.2 A and 0 V"
  check: "60 Ω × 0.2 A = 12 V, which leaves nothing for the inductor."
- id: electrical-engineering/energy-storage-and-transients/switching-and-dc-steady-state/ladder/rung-3-the-first-instant
  title: 'Rung 3: the first instant'
  q: A switch joins a 10 V supply to a 50 Ω resistor and a 40 mH inductor in one loop at t = 0. The inductor had no current. Find its current, its voltage and the slope of its current at 0⁺.
  steps:
  - do: i_{L}(0⁺) = i_{L}(0⁻) = 0 A.
    because: An inductor's current does not jump.
  - do: The resistor drops 50 Ω × 0 A = 0 V, so v_{L}(0⁺) = 10 V.
    because: The voltages around the loop add up to the supply's.
  - do: '[[di|dt]] = [[v_{L}|L]] = [[10 V|0.040 H]] = 250 A/s.'
    because: The inductor's law, solved for the slope.
  a: "0 A\n10 V\n250 A/s"
  check: (0.040 H)(250 A/s) = 10 V. The current is 0 at this instant, and its slope is not.
- id: electrical-engineering/energy-storage-and-transients/switching-and-dc-steady-state/ladder/rung-4-both-kinds-of-part
  title: 'Rung 4: both kinds of part'
  q: 'A 12 V supply feeds a node through 100 Ω. From the node to ground run two branches: a 50 μF capacitor, and a 100 mH inductor in series with 200 Ω. All has settled. Find v_{C} and i_{L}. Then a switch cuts the supply off. Find the capacitor''s current, counted into its + terminal, at the instant after.'
  steps:
  - do: 'Settled: i_{L} = [[12 V|100 Ω + 200 Ω]] = 0.04 A = 40 mA.'
    because: The capacitor is a gap and the inductor is a wire, so one current runs through both resistors.
  - do: v_{C} = 40 mA × 200 Ω = 8 V.
    because: The capacitor sits across the inductor and the 200 Ω, and the inductor has 0 V.
  - do: 'At 0⁺ the inductor still carries 40 mA, and it now comes from the capacitor: i_{C}(0⁺) = −40 mA.'
    because: i_{L} does not jump, and with the supply cut off the capacitor is the only other branch at the node.
  a: |-
    v_{C} = 8 V and i_{L} = 40 mA
    i_{C}(0⁺) = −40 mA
  check: Before the switch, the 100 Ω carries [[12 V − 8 V|100 Ω]] = 40 mA, all of it into the inductor and none into the capacitor. So i_{C} jumps from 0 to −40 mA, which a capacitor's current may do.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/energy-storage-and-transients/switching-and-dc-steady-state/flash/which-two-quantities-keep-their-value
  q: Which two quantities keep their value across a switch?
  a: A capacitor's voltage v_{C} and an inductor's current i_{L}.
- id: electrical-engineering/energy-storage-and-transients/switching-and-dc-steady-state/flash/in-dc-steady-state-what-does
  q: In DC steady state, what does a capacitor act as?
  a: 'An open circuit: a gap that carries no current.'
- id: electrical-engineering/energy-storage-and-transients/switching-and-dc-steady-state/flash/an-inductor-with-no-current-is
  q: An inductor with no current is switched onto a supply. What does it act as at the first instant?
  a: A gap, because its current is 0 A and cannot jump.
```
