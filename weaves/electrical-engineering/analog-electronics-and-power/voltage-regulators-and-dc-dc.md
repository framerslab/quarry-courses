---
id: cf45feb7-a3aa-5434-aa26-2b551f6cb578
slug: voltage-regulators-and-dc-dc
title: Linear, LDO, and buck-boost supplies
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/analog-electronics-and-power/voltage-regulators-and-dc-dc
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Linear, LDO, and buck-boost supplies

## In plain words

A battery's voltage sags as it empties, and a rectifier's output has ripple, but most chips want one steady voltage. A circuit that makes a steady voltage out of an unsteady one is a **voltage regulator**. There are two ways to build it. A **linear regulator** is like a hand on a faucet: a transistor in the line is opened a little more or a little less, all the time, so that the right voltage is left at the output. What it holds back turns into heat. A **switching converter** works in helpings. A switch passes energy to a coil in short bursts, many thousands of times a second, and the coil and a capacitor smooth the bursts into a steady flow. Little is wasted, and the output can even be higher than the input.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Heat when 13.8 V becomes 5 V
    data:
      values:
      - i: 0
        p: 0
        w: linear
      - i: 0.2
        p: 1.76
        w: linear
      - i: 0.4
        p: 3.52
        w: linear
      - i: 0.6
        p: 5.28
        w: linear
      - i: 0
        p: 0
        w: switching, 80%
      - i: 0.2
        p: 0.25
        w: switching, 80%
      - i: 0.4
        p: 0.5
        w: switching, 80%
      - i: 0.6
        p: 0.75
        w: switching, 80%
    mark:
      type: line
    encoding:
      x:
        field: i
        type: quantitative
        title: Load current (A)
      "y":
        field: p
        type: quantitative
        title: Heat (W)
      color:
        field: w
        type: nominal
        title: Regulator
caption: The worked example. At 0.6 A the linear regulator makes 5.28 W of heat, and a switching converter of 80% makes 0.75 W.
```

![Heat when 13.8 V becomes 5 V. Heat (W) by Load current (A). linear: 0 at 0, 1.76 at 0.2, 3.52 at 0.4 and 5.28 at 0.6. switching, 80%: 0 at 0, 0.25 at 0.2, 0.5 at 0.4 and 0.75 at 0.6.](./assets/diagrams/voltage-regulators-and-dc-dc-picture-1.svg)

## Why it works

In a linear regulator, the current that comes out is the current that went in. The two sides differ only in voltage, so for every ampere the power V_{in} − V_{out} stays behind as heat. No clever part can change that. A switching converter avoids most of that loss by keeping voltage and current apart in its transistor: a switch that is fully on has almost no voltage across it, and one that is fully off has no current. Only in the short moments of switching does it have both. The coil stores each burst of energy and gives it back at another voltage. Then only small losses are left, and power in is nearly power out.

## The rule

Linear regulator: it needs V_{in} ≥ V_{out} + V_{DO}, where V_{DO} is its **dropout voltage**. Its heat is (V_{in} − V_{out})I_{out}, and its **efficiency**, power out over power in, is at most [[V_{out}|V_{in}]]. The small current that the chip uses for itself is left out here. A **low-dropout regulator**, or **LDO**, has a V_{DO} of a few tenths of a volt or less, where an older standard type needs about 2 V. Switching converter of efficiency η (eta): I_{in} = [[V_{out}I_{out}|ηV_{in}]], and its heat is power in minus power out. A **buck converter** steps down, a **boost converter** steps up, and a buck-boost converter can do both.

## How to do it

1. List the lowest and highest input, the output voltage and the largest load current.
2. If the output has to be higher than the input, only a switching converter will do.
3. Linear: check that the lowest input is at least V_{out} + V_{DO}. Count the ripple.
4. Linear: find the heat at the highest input. Multiply it by the thermal resistance from the chip to the air, in °C for each watt, for the way the chip is mounted, and add the temperature of the room. The result must stay below the chip's limit.
5. If the heat is too much, take a switching converter. For a battery, compare the efficiencies over the cell's whole range, and count the small current that each chip uses for itself. With a small step, an LDO can win. Find the converter's input current from the power.

## Table

```quarry-table
head:
- ""
- Linear regulator
- Switching converter
rows:
- - Output against input
  - only lower
  - lower, higher or reversed
- - Efficiency
  - at most [[V_{out}|V_{in}]]
  - often 80% to 95%
- - Input current
  - the load's, plus a little for the chip
  - set by the power
- - Parts
  - chip and two capacitors
  - chip, coil, capacitors
- - Noise at the output
  - low
  - ripple at the switching frequency
- - Good for
  - small steps, small currents, sensitive circuits
  - large steps, large currents, batteries
```

## Worked example

```quarry-example
id: electrical-engineering/analog-electronics-and-power/voltage-regulators-and-dc-dc/example
title: A camera in a car
q: A dash camera needs 5 V and 0.6 A. The car's 12 V system stands at 13.8 V while the engine runs. Find the input current, the heat and the efficiency of a linear regulator, and the input current and the heat of a switching converter with an efficiency of 80%.
steps:
- do: 'Linear: the input current is 0.6 A, and the heat is (13.8 − 5) · 0.6 = 5.28 W.'
  because: The same current passes through, and 8.8 V stays behind.
- do: 'Linear: the efficiency is [[5|13.8]] ≈ 36%.'
  because: With one current on both sides, the powers are in the ratio of the voltages.
- do: 'Switching: power out is 5 · 0.6 = 3 W, so power in is [[3|0.8]] = 3.75 W.'
  because: Efficiency is power out divided by power in.
- do: 'Switching: the input current is [[3.75|13.8]] ≈ 0.27 A, and the heat is 3.75 − 3 = 0.75 W.'
  because: Power is voltage times current, and what does not come out is heat.
a: 'Linear: 0.6 A, 5.28 W of heat, 36%. Switching: about 0.27 A and 0.75 W of heat'
check: 'Linear: 13.8 · 0.6 = 8.28 W in, and 3 + 5.28 = 8.28 W. Switching: 13.8 · 0.2717 ≈ 3.75 W in, and 3 + 0.75 = 3.75 W. The switching converter makes 5.28 ÷ 0.75 ≈ 7 times less heat.'
```

## The trap

Choosing a linear regulator by voltage and current alone. The heat comes from the difference of the voltages times the current. 5 V at 0.6 A sounds small, but from 13.8 V it costs 5.28 W, which a small chip without a heat sink cannot get rid of.

## Other ways to see it

```quarry-ways
- label: The loop inside a linear regulator
  text: An op-amp inside compares a fraction of the output with a fixed reference, and it opens the transistor further whenever the output is too low. This is the non-inverting amplifier of lesson 1, with a transistor added to carry the load's current. So V_{out} = V_{ref}(1 + [[R_{1}|R_{2}]]).
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          I[Unsteady input] --> T[Transistor in the line]
          T --> V[Steady output]
          V --> D[Divider R1 over R2]
          D -->|fraction of the output| O[Op-amp]
          F[Reference] --> O
          O -->|opens or closes| T
    caption: The op-amp moves the transistor until the fraction from the divider equals the reference.
- label: Gears against brakes
  text: 'You can drive a car slowly in two ways. Keep the engine racing and hold the brake, and the brake gets hot: that is a linear regulator. Or choose a low gear, which trades speed for pull and wastes little: that is a switching converter. It trades voltage for current. In the worked example it takes 0.27 A at 13.8 V and gives 0.6 A at 5 V.'
- label: Heat with numbers
  text: Step 13.8 V down to 5 V. For every ampere, a linear regulator holds back 8.8 V and makes 8.8 W of heat, more than the 5 W that it delivers. Step 5.3 V down to 5 V, and it makes only 0.3 W for each ampere. A small step suits a linear regulator, and a large one does not.
```

## Common mistakes

```quarry-counter
- wrong: An LDO is more efficient than a standard linear regulator at the same voltages.
  why: Both pass the same current and hold back the same voltage, so both make the same heat.
  right: An LDO can work with a smaller difference between input and output. Only when you use that smaller difference is less wasted.
- wrong: A linear regulator can make 5 V from 3.7 V with other resistors in its divider.
  why: The transistor in the line can only hold voltage back. It cannot add any.
  right: To step up, use a boost converter.
```

## Tips

- An input that sags below the dropout limit usually does not switch a linear regulator off. Its output sags along with the input, so a wrong output can mean that the input is too low.
- Most regulator chips need a capacitor close to their input and output pins. The data sheet gives the size. Without them the loop may swing back and forth.
- In a switching converter the transistor is either fully on or fully off nearly all the time, so little power is lost in it.
- A lithium cell can catch fire when it is shorted, pierced, charged too far or emptied too far. Use one with a protection circuit, and a charger made for it.

## Reminders

```quarry-remind
- skill: Ideal op-amps and negative feedback
  text: Feedback to the − input holds the two inputs equal. A regulator uses this to hold a fraction of its output equal to a reference.
- skill: Smoothing capacitors and ripple
  text: The lowest point of the ripple is what a regulator meets in every wait between two peaks.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/analog-electronics-and-power/voltage-regulators-and-dc-dc/ladder/rung-1-a-small-step-from-a-battery
  title: 'Rung 1: a small step from a battery'
  q: A lithium cell falls from 4.2 V to 3.4 V as it empties. An LDO with a dropout of 0.25 V is to give 3 V at 0.2 A. Does it work to the end? What is the most heat, and between which values does the efficiency lie?
  steps:
  - do: It needs 3 + 0.25 = 3.25 V, and the cell never goes below 3.4 V. It works to the end.
    because: The lowest input decides.
  - do: The most heat is (4.2 − 3) · 0.2 = 0.24 W.
    because: The highest input leaves the most behind.
  - do: The efficiency goes from [[3|4.2]] ≈ 71% to [[3|3.4]] ≈ 88%.
    because: It is output voltage over input voltage at each moment.
  a: Yes; at most 0.24 W; from about 71% with a full cell to 88% near the end
  check: 'Full cell: 4.2 · 0.2 = 0.84 W in, 0.6 W out and 0.24 W of heat. At 3.4 V: 0.68 W in, 0.6 W out, and 0.15 V more than the 3.25 V it needs.'
- id: electrical-engineering/analog-electronics-and-power/voltage-regulators-and-dc-dc/ladder/rung-2-set-the-output
  title: 'Rung 2: set the output'
  q: A linear regulator has a 1.2 V reference inside. R_{2} = 15 kΩ runs from its sensing pin to ground, and R_{1} runs from the output to that pin. Choose R_{1} for an output of 4.2 V.
  steps:
  - do: "4.2 = 1.2(1 + [[R_{1}|15]]), so 1 + [[R_{1}|15]] = 3.5."
    because: The loop holds the sensing pin at the reference, as in a non-inverting amplifier.
  - do: R_{1} = 2.5 · 15 = 37.5 kΩ.
    because: Take the 1 away and multiply by 15.
  a: "37.5 kΩ"
  check: "4.2 · [[15|52.5]] = 1.2 V at the sensing pin."
- id: electrical-engineering/analog-electronics-and-power/voltage-regulators-and-dc-dc/ladder/rung-3-how-hot-does-it-get
  title: 'Rung 3: how hot does it get'
  q: A linear regulator makes 1.4 W of heat. Its chip warms by 45 °C for each watt, the air around it is at 30 °C, and the chip may reach 125 °C. How hot does it get? How much heat could it stand?
  steps:
  - do: The rise is 45 · 1.4 = 63 °C, so the chip reaches 30 + 63 = 93 °C.
    because: The thermal resistance tells the rise for each watt, counted from the air.
  - do: The most heat is [[125 − 30|45]] ≈ 2.1 W.
    because: "95 °C of rise is all that there is to use."
  a: "93 °C; it could stand about 2.1 W"
  check: (93 − 30) ÷ 45 = 1.4 W, the heat of the question. And 2.1 · 45 = 94.5 °C of rise brings the chip to about 125 °C.
- id: electrical-engineering/analog-electronics-and-power/voltage-regulators-and-dc-dc/ladder/rung-4-a-converter-and-then-an-ldo
  title: 'Rung 4: a converter and then an LDO'
  q: A sensor needs a quiet 5 V at 0.3 A, and the supply is 18 V. A switching converter with an efficiency of 90% brings 18 V down to 5.6 V, and an LDO takes 5.6 V down to 5 V. Find the efficiency of the pair, and compare it with a linear regulator alone.
  steps:
  - do: The LDO gives 5 · 0.3 = 1.5 W and takes 5.6 · 0.3 = 1.68 W.
    because: The current is the same on both sides of a linear regulator.
  - do: The converter takes [[1.68|0.9]] ≈ 1.867 W.
    because: Its output is the LDO's input.
  - do: 'The pair: [[1.5|1.867]] ≈ 80%. A linear regulator alone: [[5|18]] ≈ 28%.'
    because: Efficiency is power out over power in.
  a: About 80%, against 28%
  check: 'The efficiencies multiply: 0.9 · [[5|5.6]] ≈ 0.80. The linear regulator alone takes 18 · 0.3 = 5.4 W for the same 1.5 W, and [[1.5|5.4]] ≈ 0.28. What the LDO adds is quiet: it can take off much of the converter''s ripple.'
```

## Flash cards

```quarry-flash
- id: electrical-engineering/analog-electronics-and-power/voltage-regulators-and-dc-dc/flash/a-linear-regulator-turns-9-v
  q: A linear regulator turns 9 V into 6 V at 0.4 A. How much heat does it make, and what is its efficiency?
  a: "1.2 W, because (9 − 6) · 0.4 = 1.2, and at most about 67%."
- id: electrical-engineering/analog-electronics-and-power/voltage-regulators-and-dc-dc/flash/what-does-the-dropout-voltage-of
  q: What does the dropout voltage of a regulator tell you?
  a: How far its input must stay above its output for the output to hold.
- id: electrical-engineering/analog-electronics-and-power/voltage-regulators-and-dc-dc/flash/a-switching-converter-of-90-gives
  q: A switching converter of 90% gives 9 W. How much heat does it make?
  a: "1 W, because 9 ÷ 0.9 = 10 W goes in."
```
