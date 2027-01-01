---
id: b1bb7b8a-9d66-5ca8-b0ff-17aba822682c
slug: ideal-op-amps-and-feedback
title: Ideal op-amps and negative feedback
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/analog-electronics-and-power/ideal-op-amps-and-feedback
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Ideal op-amps and negative feedback

## In plain words

On a straight road you correct the steering wheel all the time, so that the car stays in its lane. An **operational amplifier**, or **op-amp**, can correct itself in the same way. It is a chip that compares two voltages and pushes its output up or down according to which one is higher. It is so sensitive that a tenth of a millivolt between its inputs can send the output all the way. So bring some of the output back to the input marked −. The output then moves until the two inputs are level. This is **negative feedback**. The stage now has a steady **gain**, which is its output voltage divided by its input voltage. Two resistors set that gain, and the chip hardly matters while its output stays inside its limits.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      S[Sensor 0.25 V] -->|to the + input| O[Op-amp]
      O --> V[Output 4.5 V]
      V --> D[68 kΩ over 4 kΩ]
      D -->|0.25 V to the − input| O
caption: The worked example as a loop. The two resistors return one eighteenth of the output, 0.25 V, and the op-amp holds the output where that matches the sensor.
```

![Sensor 0.25 V leads to Op-amp (to the + input). Op-amp leads to Output 4.5 V. Output 4.5 V leads to 68 kΩ over 4 kΩ. 68 kΩ over 4 kΩ leads to Op-amp (0.25 V to the − input).](./assets/diagrams/ideal-op-amps-and-feedback-picture-1.svg)

## Why it works

The output is V_{out} = A(v_{+} − v_{−}), where v_{+} and v_{−} are the voltages at the two inputs. A is the **open-loop gain**, often about 100,000. For 5 V at the output, the inputs differ by 5 ÷ 100,000 V, or 0.05 mV. Now let the output drift up a little. Part of the rise comes back to the − input, the difference shrinks, and the output comes down again. A drift the other way is undone in the same manner, so the loop rests only where the inputs are almost equal. If the output went to the + input instead, a rise would feed itself.

## The rule

An **ideal op-amp** takes no current into either input. With negative feedback, and while its output is inside its limits, it also keeps the inputs at one voltage: v_{+} = v_{−}. This second rule is called the **virtual short**: equal voltages, with no wire and no current between them. A **buffer**, or voltage follower, has its output wired straight to the − input: V_{out} = V_{in}. A **non-inverting amplifier** takes the signal at the + input. R_{f} runs from the output to the − input, and R_{g} runs from there to ground: V_{out} = (1 + [[R_{f}|R_{g}]])V_{in}.

## How to do it

1. Look for a path from the output to the − input. Without one, the second rule is off.
2. Find v_{+} from the signal, with no current into the + input.
3. Set v_{−} = v_{+}.
4. Write KCL at the − input. Nothing enters the chip there, so the current that comes through R_{f} goes on through R_{g}. Solve for V_{out}.
5. Compare V_{out} with the supply voltages. If it would lie outside them, the output has stopped at a limit, which is the subject of lesson 3.

## Worked example

```quarry-example
id: electrical-engineering/analog-electronics-and-power/ideal-op-amps-and-feedback/example
title: A light sensor in a dim room
q: A light sensor gives 0.25 V in a dim room. It feeds the + input of an ideal op-amp that runs from +12 V and −12 V. A 68 kΩ resistor joins the output to the − input, and 4 kΩ joins the − input to ground. Find the output voltage and the current in the two resistors.
steps:
- do: v_{−} = v_{+} = 0.25 V.
  because: The + input draws no current, so it has the sensor's whole voltage, and the feedback through the 68 kΩ holds the − input level with it.
- do: The 4 kΩ carries 0.25 ÷ 4 = 0.0625 mA.
  because: It has 0.25 V at one end and 0 V at the other. Volts divided by kilohms give milliamperes.
- do: The 68 kΩ carries the same 0.0625 mA, so it has 0.0625 · 68 = 4.25 V across it.
  because: 'KCL at the − input: no current enters the chip, so what leaves through the 4 kΩ has come through the 68 kΩ.'
- do: V_{out} = 0.25 + 4.25 = 4.5 V.
  because: Going from ground up to the output, you climb both resistors.
a: "4.5 V, with 0.0625 mA in both resistors"
check: The formula gives 1 + [[68|4]] = 18, and 18 · 0.25 = 4.5 V, well inside the 12 V supplies. The whole divider carries 4.5 ÷ 72 = 0.0625 mA.
```

## The trap

Writing v_{+} = v_{−} where nothing makes it true. The two inputs are equal because the feedback moves the output until they are. With no path back to the − input, with the path going to the + input, or with the output at its limit, the two voltages go their own ways.

## Other ways to see it

```quarry-ways
- label: With numbers
  text: Take a chip that multiplies the difference of its inputs by 100,000. Divide the output by that number to see how far apart the inputs have to be. Even 10 V at the output needs only a tenth of a millivolt. Beside a signal of a few tenths of a volt that is next to nothing, so you may call the inputs equal.
  visual:
    kind: value_rows
    params:
      headings:
      - Output
      - Inputs differ
      rows:
      - - "1 V"
        - "0.01 mV"
      - - "5 V"
        - "0.05 mV"
      - - "10 V"
        - "0.1 mV"
      focus:
      - 3
    caption: 'Output divided by 100,000: the distance between the two inputs is tiny in every row.'
- label: As a lever
  text: Think of the two feedback resistors as a pole with one end on the ground. The pole is R_{g} + R_{f} long. The − input takes hold of it at the distance R_{g} from the ground end, and the output is the far end. Lift the near point, and the far end rises by the ratio of the two lengths. With 4 kΩ and 68 kΩ the lengths are 4 and 72, so the far end rises 18 times as much.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Voltage along the two resistors
        data:
          values:
          - r: 0
            v: 0
          - r: 4
            v: 0.25
          - r: 72
            v: 4.5
        mark:
          type: line
        encoding:
          x:
            field: r
            type: quantitative
            title: Resistance from ground (kΩ)
          "y":
            field: v
            type: quantitative
            title: Voltage (V)
    caption: Ground is at the left end, the − input is held at 0.25 V after 4 kΩ, and the output is at 4.5 V after 72 kΩ.
- label: What a buffer is for
  text: Many sensors and filters lose part of their voltage as soon as something draws current from them. With its whole output returned to the − input, an op-amp copies the voltage at its + input while it takes almost no current there. The chip's supply feeds whatever comes next. A buffer between two filter stages passes on the first one's voltage without drawing current from it, so the first stage keeps its own cutoff frequency.
```

## Common mistakes

```quarry-counter
- wrong: The virtual short lets current pass from the + input to the − input.
  why: The two voltages are equal because of the feedback. The inputs of an ideal op-amp take no current at all, and those of a real one take very little.
  right: v_{+} = v_{−}, and the current into each input is 0.
- wrong: With R_{f} = 40 kΩ and R_{g} = 8 kΩ, the output is 5 times the input.
  why: The output stands on top of both resistors, so the piece across R_{g} counts too.
  right: "1 + [[40|8]] = 6 times the input."
```

## Tips

- A non-inverting stage never has a gain below 1. With R_{f} as a wire and R_{g} as a gap, the formula gives exactly 1, which is the buffer.
- Resistors between about 1 kΩ and 100 kΩ are the usual choice. Much smaller ones load the output, and in much larger ones the tiny input currents make an error that counts.
- The open-loop gain falls as the frequency rises. Divide the gain-bandwidth product on the data sheet by 1 + [[R_{f}|R_{g}]] to see roughly how fast a signal can be. 1.2 MHz and a gain of 18 give about 67 kHz.

## Reminders

```quarry-remind
- skill: Kirchhoff, nodal, and mesh analysis
  text: KCL says that the currents into a node equal the currents out of it. Every gain in this lesson comes from one KCL equation, written at the − input.
- skill: Ohm's law and resistor dividers
  text: 'Two resistors in series share a voltage in the ratio of their resistances: 4 kΩ of 72 kΩ has [[4|72]] = [[1|18]] of it.'
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/analog-electronics-and-power/ideal-op-amps-and-feedback/ladder/rung-1-a-weak-source-and-a-small-load
  title: 'Rung 1: a weak source and a small load'
  q: A sensor gives 2.4 V with nothing joined to it, and it has 5 kΩ inside. What voltage does a 1 kΩ load get when it is joined straight to the sensor? What does it get through a buffer that runs from +9 V and −9 V?
  steps:
  - do: 'Straight: 2.4 · [[1|5 + 1]] = 0.4 V.'
    because: The 5 kΩ inside and the 1 kΩ load are a voltage divider.
  - do: With the buffer, the + input is at the full 2.4 V.
    because: It draws no current, so the 5 kΩ has no voltage across it.
  - do: 'The output copies it: the load gets 2.4 V.'
    because: The output is wired to the − input, so v_{−} = v_{+} makes V_{out} = V_{in}.
  a: "0.4 V when joined straight, 2.4 V through the buffer"
  check: 'Joined straight, 2.4 V drives 0.4 mA through 6 kΩ: 2 V is lost in the sensor, and 0.4 V is left for the load. Through the buffer the sensor gives no current and loses nothing, and the chip''s supply gives the load its 2.4 mA.'
- id: electrical-engineering/analog-electronics-and-power/ideal-op-amps-and-feedback/ladder/rung-2-choose-a-resistor
  title: 'Rung 2: choose a resistor'
  q: A signal of 0.6 V has to come out as 4.5 V. R_{g} is 6 kΩ. What should R_{f} be?
  steps:
  - do: The gain is 4.5 ÷ 0.6 = 7.5.
    because: Gain is the output voltage divided by the input voltage.
  - do: "1 + [[R_{f}|6]] = 7.5, so R_{f} = 6.5 · 6 = 39 kΩ."
    because: Take the 1 away first, then multiply by R_{g}.
  a: "39 kΩ"
  check: The current is 0.6 ÷ 6 = 0.1 mA, and 0.1 mA in 6 + 39 = 45 kΩ makes 4.5 V.
- id: electrical-engineering/analog-electronics-and-power/ideal-op-amps-and-feedback/ladder/rung-3-a-divider-before-the-chip
  title: 'Rung 3: a divider before the chip'
  q: A 1.6 V signal reaches the + input through 3 kΩ, and 9 kΩ runs from the + input to ground. R_{g} is 5 kΩ and R_{f} is 15 kΩ. Find the output.
  steps:
  - do: v_{+} = 1.6 · [[9|3 + 9]] = 1.2 V.
    because: The + input draws no current, so the 3 kΩ and the 9 kΩ are a plain voltage divider.
  - do: V_{out} = (1 + [[15|5]]) · 1.2 = 4.8 V.
    because: The gain works on the voltage at the + input, not on the signal before the divider.
  a: "4.8 V"
  check: 'KCL at the − input, which is at 1.2 V: [[4.8 − 1.2|15]] = 0.24 mA arrives, and [[1.2|5]] = 0.24 mA leaves.'
- id: electrical-engineering/analog-electronics-and-power/ideal-op-amps-and-feedback/ladder/rung-4-a-chip-that-is-not-ideal
  title: 'Rung 4: a chip that is not ideal'
  q: A stage is built for a gain of 20, so [[1|20]] of the output returns to the − input. The chip's open-loop gain is 10,000. What is the real gain? What would it be with a chip of 40,000?
  steps:
  - do: V_{out} = 10,000(V_{in} − [[V_{out}|20]]).
    because: This is the op-amp's own law, with the returned part of the output as v_{−}.
  - do: V_{out}(1 + 500) = 10,000V_{in}, so the gain is 10,000 ÷ 501 ≈ 19.96.
    because: "10,000 ÷ 20 = 500. Bring both terms with V_{out} to one side."
  - do: With 40,000 the gain is 40,000 ÷ 2,001 ≈ 19.99.
    because: Now 40,000 ÷ 20 = 2,000 takes the place of the 500.
  a: About 19.96, and about 19.99 with the other chip
  check: For 1 V out, the first stage needs 0.0501 V in, and 0.05 V returns. The difference is 0.0001 V, and 10,000 times that is 1 V. With the other chip it is 0.050025 V in, a difference of 0.000025 V, and 40,000 times that is 1 V.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/analog-electronics-and-power/ideal-op-amps-and-feedback/flash/what-two-things-does-an-ideal
  q: What two things does an ideal op-amp with negative feedback do, while its output is inside its limits?
  a: It takes no current into either input, and it keeps v_{+} = v_{−}.
- id: electrical-engineering/analog-electronics-and-power/ideal-op-amps-and-feedback/flash/a-non-inverting-amplifier-has-r-f
  q: A non-inverting amplifier turns 0.35 V into 1.61 V. How many times as large as R_{g} is its R_{f}?
  a: "3.6 times, because the gain is [[1.61|0.35]] = 4.6, and that is 1 + [[R_{f}|R_{g}]]."
- id: electrical-engineering/analog-electronics-and-power/ideal-op-amps-and-feedback/flash/a-buffer-has-a-gain-of
  q: A buffer has a gain of 1. What is it good for?
  a: It copies a voltage without drawing current from the source, and the chip's supply feeds the load.
```
