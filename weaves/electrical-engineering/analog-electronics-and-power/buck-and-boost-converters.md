---
id: d3148658-7330-546c-a513-7c7e2990f3ca
slug: buck-and-boost-converters
title: Buck and boost converters
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/analog-electronics-and-power/buck-and-boost-converters
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Buck and boost converters

## In plain words

Switch a 16 V supply on and off very fast, so that it is on for three eighths of the time. The average is three eighths of 16 V, which is 6 V. The share of the time that the switch is on is the **duty cycle**, D. A **buck converter** makes such a chopped voltage and lets a coil and a capacitor keep only its average. A **boost converter** uses the coil another way. First the switch joins the coil straight across the supply, and the current in the coil grows. Then the switch opens. The current in a coil cannot stop at once, so the coil pushes it on into the output, and adds its own voltage to the supply's while it does. The output ends up higher than the input.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Converter
  - Out ÷ in
  - At D = 0.6
  rows:
  - - buck
    - D
    - "0.6"
  - - boost
    - "1 ÷ (1 − D)"
    - "2.5"
  - - buck-boost
    - −D ÷ (1 − D)
    - −1.5
  focus:
  - 1
  - 2
  - 3
caption: The three ideal ratios. At D = 0.6, an 8 V input gives 4.8 V, 20 V or −12 V.
```

![Values compared in marked rows](./assets/diagrams/buck-and-boost-converters-picture-1.svg)

## Why it works

The coil follows v = L[[di|dt]]. When the converter has settled, the current ends each cycle where it began, so the rise equals the fall. Both are volts times seconds, divided by L. This is called **volt-second balance**. In a buck converter, the coil has V_{in} − V_{out} for the share D of each cycle and −V_{out} for the share 1 − D, so (V_{in} − V_{out})D = V_{out}(1 − D), and that gives V_{out} = DV_{in}. In a boost converter, it has V_{in} for the share D and V_{in} − V_{out} for the rest, so V_{in}D = (V_{out} − V_{in})(1 − D), and V_{out} = [[V_{in}|1 − D]].

## The rule

For ideal parts, an output that hardly moves within a cycle, and a coil whose current never rests at zero, called **continuous conduction**: buck V_{out} = DV_{in}; and for D below 1, boost V_{out} = [[V_{in}|1 − D]] and inverting buck-boost V_{out} = −[[D|1 − D]]V_{in}. No power is lost, so V_{in}I_{in} = V_{out}I_{out} for the sizes. The average current in the coil is I_{out} in a buck and [[I_{out}|1 − D]] in the other two. The current swings by ΔI = [[volts across the coil while the switch is on · D|f · L]], where f is the switching frequency.

## How to do it

1. Lower output: buck. Higher output: boost. An output that may be either, or has the other sign: buck-boost.
2. Find D from the ratio of the voltages.
3. Check it by volt-second balance: volts times the share of time, up and down.
4. Find the average coil current, then the swing ΔI. The current runs half of ΔI above and below the average.
5. Check that the lowest coil current does not come out below 0. If it does, a converter with a diode leaves these ratios.
6. For real parts, use the efficiency to find the input current. A feedback loop then trims D until the output is right.

## Worked example

```quarry-example
id: electrical-engineering/analog-electronics-and-power/buck-and-boost-converters/example
title: A buck converter from 16 V to 6 V
q: An ideal buck converter turns 16 V into 6 V at 2 A. It switches at 250 kHz and has a 15 μH coil. Find the duty cycle, the highest and lowest coil current, and the average input current.
steps:
- do: D = [[6|16]] = 0.375.
  because: For a buck converter, V_{out} = DV_{in}.
- do: One cycle takes 1 ÷ 250,000 = 4 μs, so the switch is on for 1.5 μs.
  because: "0.375 · 4 = 1.5."
- do: While it is on, the coil has 16 − 6 = 10 V, so ΔI = [[10 · 1.5|15]] = 1 A.
  because: From v = L[[di|dt]]. Volts times microseconds divided by microhenries give amperes.
- do: The coil's average is 2 A, so the current runs from 1.5 A to 2.5 A.
  because: The capacitor takes the swing, and on average it takes nothing, so the average goes to the load.
- do: I_{in} = 0.375 · 2 = 0.75 A on average.
  because: The input gives the coil's current only while the switch is on.
a: D = 0.375, between 1.5 A and 2.5 A in the coil, and 0.75 A from the input
check: 'While the switch is off, the coil has −6 V for 2.5 μs: 6 · 2.5 ÷ 15 = 1 A down, the same as up. Power: 16 · 0.75 = 12 W in, and 6 · 2 = 12 W out.'
```

## The trap

Expecting any output you like from a boost converter by bringing D close to 1. The formula grows without end, but the coil's own resistance takes its share of a current that grows as well. If that resistance is 1% of the load's resistance, and nothing else is lost, the output is [[1 − D|(1 − D)² + 0.01]] times the input. That reaches at most 5, at D = 0.9, and beyond that it falls.

## Other ways to see it

```quarry-ways
- label: The coil as a flywheel
  text: 'A heavy wheel that you push in short bursts turns almost evenly. The coil does the same for current: it speeds up a little while the switch is on and slows down a little while it is off. In the worked example, the current swings between 1.5 A and 2.5 A, and the load draws the average, 2 A.'
  visual:
    kind: vega_lite
    params:
      spec:
        title: Current in the coil
        data:
          values:
          - t: 0
            i: 1.5
          - t: 1.5
            i: 2.5
          - t: 4
            i: 1.5
          - t: 5.5
            i: 2.5
          - t: 8
            i: 1.5
        mark:
          type: line
        encoding:
          x:
            field: t
            type: quantitative
            title: Time (μs)
          "y":
            field: i
            type: quantitative
            title: Current (A)
    caption: Two cycles of 4 μs. The current climbs for 1.5 μs and falls for 2.5 μs, by 1 A each way.
- label: Where the current goes when the switch opens
  text: The current in the coil needs a path at every moment. In a buck converter, a diode from ground to the switched end of the coil takes over when the switch opens. In a boost converter, a diode leads from the switched end of the coil to the output. Many converters use a second MOSFET in place of the diode, because it drops less voltage.
- label: Up and down must match
  text: Think of the coil's current as the height of an elevator that has to be back at the same floor after each cycle. Volts across the coil are its speed. If it climbs fast for a short time, it must come down slowly for a long time. The areas, volts times seconds, are equal.
```

## Common mistakes

```quarry-counter
- wrong: A boost converter makes energy, since more voltage comes out than goes in.
  why: 'The current goes the other way: at 2.5 times the voltage it gives 2.5 times less current, and a little less than that in truth.'
  right: Power out is never more than power in.
- wrong: A boost converter with a fixed D and no load gives [[V_{in}|1 − D]].
  why: Each cycle puts energy into the output capacitor, and with no load nothing takes it out. While the pulses go on, the voltage climbs, past what the parts can stand and what is safe to touch.
  right: A boost converter needs a feedback loop that watches its output and shortens D, or leaves pulses out.
```

## Tips

- An ideal buck ratio is never above 1, and an ideal boost ratio is never below 1. Use that to catch an upside-down fraction.
- Volts times microseconds, divided by microhenries, give amperes.
- A higher switching frequency allows a smaller coil, but each switching costs a little energy.

## Reminders

```quarry-remind
- skill: Capacitors and inductors
  text: 'v = L[[di|dt]]: a steady voltage across a coil makes its current change at a steady rate, and that current cannot jump.'
- skill: The average of a switched voltage
  text: A voltage that is on for the share D of the time has the average D times its height.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/analog-electronics-and-power/buck-and-boost-converters/ladder/rung-1-step-up-from-one-cell
  title: 'Rung 1: step up from one cell'
  q: An ideal boost converter makes 9 V from a 3.6 V cell, for a load of 0.2 A. Find D and the current from the cell.
  steps:
  - do: "9 = [[3.6|1 − D]], so 1 − D = 0.4 and D = 0.6."
    because: Turn the boost ratio around.
  - do: I_{in} = [[9 · 0.2|3.6]] = 0.5 A.
    because: No power is lost, so 1.8 W comes in at 3.6 V.
  a: D = 0.6 and 0.5 A
  check: 'Balance: 3.6 · 0.6 = 2.16 up, and (9 − 3.6) · 0.4 = 2.16 down. The cell gives 2.5 times the load current for 2.5 times less voltage.'
- id: electrical-engineering/analog-electronics-and-power/buck-and-boost-converters/ladder/rung-2-an-input-that-moves
  title: 'Rung 2: an input that moves'
  q: An ideal buck converter has to hold 6 V while its input moves between 10 V and 15 V. Over what range does its loop have to move D?
  steps:
  - do: 'At 10 V: D = [[6|10]] = 0.6.'
    because: V_{out} = DV_{in}.
  - do: 'At 15 V: D = [[6|15]] = 0.4.'
    because: A higher input needs a shorter time.
  a: Between 0.4 and 0.6
  check: "0.6 · 10 = 6 and 0.4 · 15 = 6."
- id: electrical-engineering/analog-electronics-and-power/buck-and-boost-converters/ladder/rung-3-the-other-sign
  title: 'Rung 3: the other sign'
  q: An ideal inverting buck-boost converter makes −8 V from 12 V. What is D? The load draws 0.6 A. What does the input give on average?
  steps:
  - do: '[[D|1 − D]] = [[8|12]], so 12D = 8 − 8D, 20D = 8 and D = 0.4.'
    because: Use the sizes. The minus sign only says which way the output points.
  - do: I_{in} = [[8 · 0.6|12]] = 0.4 A.
    because: "4.8 W comes out, so 4.8 W goes in."
  a: D = 0.4 and 0.4 A
  check: 'The coil carries 0.6 ÷ 0.6 = 1 A on average, and the input gives it for 0.4 of the time: 0.4 A. Balance: the coil has 12 V for 0.4 of the time and 8 V the other way for 0.6 of it, and 12 · 0.4 = 8 · 0.6 = 4.8.'
- id: electrical-engineering/analog-electronics-and-power/buck-and-boost-converters/ladder/rung-4-choose-a-coil
  title: 'Rung 4: choose a coil'
  q: An ideal boost converter makes 8 V at 0.9 A from 4.8 V, and it switches at 500 kHz. The coil's current may swing by at most 0.6 A. Which inductance does it need, and what is the highest current in the coil?
  steps:
  - do: "1 − D = [[4.8|8]] = 0.6, so D = 0.4."
    because: It is the boost ratio.
  - do: L = [[4.8 · 0.4|500,000 · 0.6]] = 6.4 μH, so take 6.8 μH, a common size.
    because: Solve ΔI = [[V_{in}D|fL]] for L. While the switch is on, the coil has V_{in}. A larger coil swings less.
  - do: The average is [[0.9|0.6]] = 1.5 A, so the highest is about 1.5 + 0.3 = 1.8 A.
    because: The coil feeds the output only for the time 1 − D, so it has to carry more than the load. Half of the swing lies above the average.
  a: At least 6.4 μH, and about 1.8 A at the highest
  check: 'A 6.8 μH coil has 4.8 V for 0.8 μs, so the current swings by 3.84 ÷ 6.8 ≈ 0.56 A, below 0.6 A, and peaks at about 1.5 + 0.28 = 1.78 A. The average fits too: 4.8 · 1.5 = 7.2 W in, and 8 · 0.9 = 7.2 W out.'
- id: electrical-engineering/analog-electronics-and-power/buck-and-boost-converters/ladder/rung-5-a-load-that-is-too-light
  title: 'Rung 5: a load that is too light'
  q: In the buck converter of the worked example, the coil's current swings by 1 A, at D = 0.375. The load current now falls while D stays as it is. At which load current does the coil's current first touch zero?
  steps:
  - do: The swing stays at 1 A.
    because: It depends on the voltages, D, f and L, and not on the load.
  - do: The lowest point is the load current minus 0.5 A. It reaches 0 at 0.5 A.
    because: The current runs half of the swing below its average.
  a: At 0.5 A
  check: At 0.5 A the coil runs between 0 and 1 A. With less load, a diode keeps the current from turning around, the coil rests for part of each cycle, and the output rises above DV_{in} unless the loop shortens D.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/analog-electronics-and-power/buck-and-boost-converters/flash/an-ideal-buck-converter-turns-20
  q: An ideal buck converter turns 20 V into 5 V. What is its duty cycle?
  a: "0.25, because [[5|20]] = 0.25."
- id: electrical-engineering/analog-electronics-and-power/buck-and-boost-converters/flash/an-ideal-boost-converter-runs-from
  q: An ideal boost converter runs from 6 V with D = 0.25. What comes out?
  a: "8 V, because [[6|0.75]] = 8."
- id: electrical-engineering/analog-electronics-and-power/buck-and-boost-converters/flash/what-is-volt-second-balance
  q: What is volt-second balance?
  a: In a settled converter, the volts times seconds that raise the coil's current equal those that lower it, so the current ends each cycle where it began.
```
