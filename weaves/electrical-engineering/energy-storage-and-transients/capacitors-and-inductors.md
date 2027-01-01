---
id: c40ceb62-62f6-5ee1-be9a-cd2e328d3dc7
slug: capacitors-and-inductors
title: Capacitors and inductors
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/energy-storage-and-transients/capacitors-and-inductors
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Capacitors and inductors

## In plain words

Some circuit parts store energy and hand it back later: a capacitor fills like a bucket, and an inductor keeps going like a heavy wheel. A **capacitor** is two metal plates with an insulator between them. Current carries charge onto the plates, and the voltage across them climbs, as the level climbs in a bucket. The faster the voltage changes, the larger the current. An **inductor** is a coil of wire. A voltage across it pushes, and the current through it picks up speed, as a heavy wheel does. The faster the current changes, the larger the voltage. A resistor turns energy into heat. These two parts keep it, the capacitor in an electric field between its plates and the inductor in a magnetic field around its coil.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Current follows the slope (2 μF)
    data:
      values:
      - t: 0
        "y": 0
      - t: 3
        "y": 6
      - t: 5
        "y": 6
      - t: 7
        "y": 0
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
          - -6
          - 9
    layer:
    - mark: line
    - mark: line
      data:
        values:
        - t: 0
          "y": 4
        - t: 3
          "y": 4
        - t: 3
          "y": 0
        - t: 5
          "y": 0
        - t: 5
          "y": -6
        - t: 7
          "y": -6
    - mark: text
      data:
        values:
        - t: 4
          "y": 6
          label: v (volts)
        - t: 6
          "y": -6
          label: i (milliamps)
      encoding:
        text:
          field: label
caption: A 2 μF capacitor. While v climbs 2 V each millisecond, i is 4 mA. While v holds at 6 V, i is 0. While v falls 3 V each millisecond, i is −6 mA.
```

![Current follows the slope (2 μF). volts, milliamps by time (ms). Solid line: 0 at 0, 6 at 3, 6 at 5 and 0 at 7. Dashed line: 4 at 0, 4 at 3, 0 at 3, 0 at 5, −6 at 5 and −6 at 7. Marked: v (volts) and i (milliamps).](./assets/diagrams/capacitors-and-inductors-picture-1.svg)

## Why it works

A capacitor's charge is proportional to its voltage, q = Cv. Current is the rate at which charge arrives, so taking the rate of change of both sides gives i = C [[dv|dt]]. In a coil the current makes a magnetic field, and a changing field creates a voltage along the wire that opposes the change. Its size is proportional to how fast the current changes: v = L [[di|dt]]. Energy is power added up over time. For a capacitor p = vi = Cv [[dv|dt]], which is the rate of change of [[1|2]]Cv². For an inductor the same step gives [[1|2]]Li².

## The rule

Draw the current arrow into the terminal marked +. Then an ideal capacitor obeys i = C [[dv|dt]] and stores W_{C} = [[1|2]]Cv², and an ideal inductor obeys v = L [[di|dt]] and stores W_{L} = [[1|2]]Li². C is in farads (F), and one farad is one coulomb per volt. L is in henries (H), and one henry is one volt for each ampere per second. As long as currents stay finite, a capacitor's voltage cannot jump. As long as voltages stay finite, an inductor's current cannot jump.

## How to do it

1. Mark one terminal +, and draw the current arrow into it.
2. Find the slope of v (capacitor) or of i (inductor) at the instant you want. On a straight stretch it is the change divided by the time it took. Turn milliseconds into seconds first.
3. Multiply the slope by C for a capacitor's current, or by L for an inductor's voltage. A flat stretch gives 0, and a falling stretch gives a negative result.
4. For the stored energy, use the value at that instant, not the slope: [[1|2]]Cv² or [[1|2]]Li².
5. Check the units: farads × volts per second make amperes, and henries × amperes per second make volts.

## Worked example

```quarry-example
id: electrical-engineering/energy-storage-and-transients/capacitors-and-inductors/example
title: A voltage that climbs, then holds
q: The voltage across a 47 μF capacitor climbs in a straight line from 2 V to 8 V in 3 ms, then holds at 8 V. Find the current during the climb, the current afterward, and the energy that the climb adds.
steps:
- do: 'Slope during the climb: [[8 V − 2 V|0.003 s]] = 2,000 V/s.'
  because: 'A straight line has one slope: the change divided by the time.'
- do: 'Current during the climb: i = C [[dv|dt]] = (47 × 10⁻⁶ F)(2,000 V/s) = 0.094 A = 94 mA.'
  because: The capacitor's law, with C in farads.
- do: 'Current afterward: 0 A.'
  because: The voltage holds at 8 V, so its slope is 0.
- do: 'Energy added: [[1|2]](47 × 10⁻⁶)(8² − 2²) = [[1|2]](47 × 10⁻⁶)(60) = 0.00141 J = 1.41 mJ.'
  because: Take the energy at 8 V and subtract the energy already there at 2 V.
a: "94 mA during the climb\n0 A afterward\n1.41 mJ added"
check: The voltage averages 5 V during the climb, so the power averages 5 V × 0.094 A = 0.47 W, and 0.47 W for 0.003 s is 0.00141 J. Afterward a held voltage takes no more charge, so no current flows.
```

## The trap

Using the size of the voltage where the law needs its slope. A capacitor resting at 12 V draws no current, however large C is, because its voltage is not changing. In the same way an inductor with a large steady current has no voltage across it.

## Other ways to see it

```quarry-ways
- label: As a bucket
  text: Let the water in a straight-sided bucket be the charge q, and let its level be the voltage v. A wide bucket needs more water for each step of level. The area of its floor stands for the **capacitance** C, so q = C · v. The flow from the tap is the current. Twice the flow makes the level climb twice as fast. With the tap closed, the level stays where it is.
- label: As a heavy wheel
  text: Let the speed of the wheel be the current i, and let the push on its rim be the voltage v. A steady push makes the speed climb steadily. A heavier wheel of the same size and shape gathers speed more slowly under the same push. That heaviness is the **inductance** L. With no push and no friction the wheel keeps its speed, and an inductor with no voltage across it keeps its current.
- label: Side by side
  text: Swap v with i and swap C with L, and a fact about one part becomes a fact about the other. Learn the left column and you can write the right one.
  visual:
    kind: value_rows
    params:
      headings:
      - Capacitor
      - Inductor
      rows:
      - - i = C dv/dt
        - v = L di/dt
      - - ½ C v²
        - ½ L i²
      - - v cannot jump
        - i cannot jump
      - - 'steady: i = 0'
        - 'steady: v = 0'
      focus:
      - 1
    caption: Law, stored energy, what cannot jump while voltages and currents stay finite, and what is zero when nothing changes.
```

## Common mistakes

```quarry-counter
- wrong: A 100 μF capacitor held at 10 V carries i = C · v = 1 mA.
  why: C · v is the charge on the plates, 1 mC. The current needs the slope of the voltage, and a held voltage has slope 0.
  right: q = 1 mC and i = 0.
- wrong: An inductor with no voltage across it has no current in it.
  why: Zero voltage says that the current is not changing. It does not say that the current is zero.
  right: With v = 0 the current keeps the value it has, which may be 0 A or 3 A.
```

## Tips

- Memory cue: a capacitor resists a jump in voltage, and an inductor resists a jump in current.
- The energy is never negative, because v and i are squared.
- Ideal means that the part follows its law and does nothing else. The wire of a real coil also has some resistance, and you draw that as a resistor in series with the coil.
- A capacitor keeps its charge after the supply is switched off. On the bench, let it drain through a resistor and confirm with a meter that it reads near 0 V before you touch or rewire it.

## Reminders

```quarry-remind
- skill: Charge, voltage, current, and power
  text: Current is the rate at which charge moves, i = [[dq|dt]], and power is p = vi. Differentiating q = Cv yields i = C [[dv|dt]], and integrating p = vi yields stored energy.
- skill: Metric prefixes
  text: 'm means 10⁻³ and μ means 10⁻⁶: 30 mH = 0.030 H and 47 μF = 47 × 10⁻⁶ F.'
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/energy-storage-and-transients/capacitors-and-inductors/ladder/rung-1-a-coil-with-a-rising-current
  title: 'Rung 1: a coil with a rising current'
  q: The current in a 30 mH inductor climbs steadily by 0.4 A every 10 ms. What voltage is across the inductor?
  steps:
  - do: 'Slope: [[0.4 A|0.010 s]] = 40 A/s.'
    because: Turn 10 ms into 0.010 s, then divide.
  - do: v = L [[di|dt]] = (0.030 H)(40 A/s) = 1.2 V.
    because: The inductor's law, with L in henries.
  a: "1.2 V"
  check: Working back, 1.2 V ÷ 0.030 H = 40 A/s, and 40 A/s for 0.010 s adds 0.4 A.
- id: electrical-engineering/energy-storage-and-transients/capacitors-and-inductors/ladder/rung-2-a-falling-voltage
  title: 'Rung 2: a falling voltage'
  q: The voltage across a 22 μF capacitor falls in a straight line from 9 V to 4 V in 5 ms. Find the current, and say which way it flows.
  steps:
  - do: 'Slope: [[4 V − 9 V|0.005 s]] = −1,000 V/s.'
    because: Always the later value minus the earlier one, so a fall is negative.
  - do: i = (22 × 10⁻⁶ F)(−1,000 V/s) = −0.022 A = −22 mA.
    because: The capacitor's law keeps the sign of the slope.
  - do: The minus sign means that 22 mA flows out of the + terminal.
    because: The arrow was drawn into the + terminal, and the real flow is against it.
  a: '−22 mA: the capacitor gives current back to the circuit'
  check: The charge that leaves is 22 mA × 5 ms = 110 μC, and C times the drop is 22 μF × 5 V = 110 μC.
- id: electrical-engineering/energy-storage-and-transients/capacitors-and-inductors/ladder/rung-3-twice-the-current
  title: 'Rung 3: twice the current'
  q: A 15 mH inductor carries 2 A. How much energy does it hold, and how much when the current is doubled?
  steps:
  - do: 'At 2 A: W_{L} = [[1|2]](0.015)(2²) = 0.03 J = 30 mJ.'
    because: The energy depends on the current at that instant, squared.
  - do: 'At 4 A: W_{L} = [[1|2]](0.015)(4²) = 0.12 J = 120 mJ.'
    because: Doubling the current multiplies its square by 4.
  a: "30 mJ at 2 A and 120 mJ at 4 A"
  check: Working back, 2 × 0.030 ÷ 0.015 = 4 = 2², and 2 × 0.120 ÷ 0.015 = 16 = 4².
- id: electrical-engineering/energy-storage-and-transients/capacitors-and-inductors/ladder/rung-4-from-current-back-to-voltage
  title: 'Rung 4: from current back to voltage'
  q: A steady 5 mA flows into the + terminal of a 100 μF capacitor that sits at 1 V. How long does it take to reach 6 V, and how much charge arrives?
  steps:
  - do: 'Solve the law for the slope: [[dv|dt]] = [[i|C]] = [[0.005 A|100 × 10⁻⁶ F]] = 50 V/s.'
    because: A steady current gives a steady slope, so the voltage climbs in a straight line.
  - do: 'Time: [[6 V − 1 V|50 V/s]] = 0.1 s.'
    because: The climb is 5 V.
  - do: 'Charge: 0.005 A × 0.1 s = 0.0005 coulomb = 0.5 mC.'
    because: A steady current times the time is the charge moved.
  a: "0.1 s\n0.5 mC"
  check: C times the climb is 100 μF × 5 V = 500 μC = 0.5 mC, the same charge.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/energy-storage-and-transients/capacitors-and-inductors/flash/the-law-that-gives-a-capacitor-s
  q: The law that gives a capacitor's current?
  a: i = C [[dv|dt]], with the current arrow into the + terminal.
- id: electrical-engineering/energy-storage-and-transients/capacitors-and-inductors/flash/the-law-that-gives-an-inductor-s
  q: The law that gives an inductor's voltage?
  a: v = L [[di|dt]], with the current arrow into the + terminal.
- id: electrical-engineering/energy-storage-and-transients/capacitors-and-inductors/flash/a-capacitor-s-voltage-is-tripled-what
  q: A capacitor's voltage is tripled. What happens to its stored energy?
  a: It becomes 9 times as large, because W_{C} = [[1|2]]Cv² and 3² = 9.
```
