---
id: "22c90678-ba9a-515b-bac8-50f8bf62e3cc"
slug: comparators-and-saturation
title: Comparators and saturation
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/analog-electronics-and-power/comparators-and-saturation
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Comparators and saturation

## In plain words

An elevator stops at the top floor, however often you press the button. An op-amp's output stops in the same way. It has to stay between the two supply voltages, called the **rails**, and in many chips it stops a volt or two short of them. An output stuck at its limit is in **saturation**. A wave that asks for more comes out with its peaks cut flat, which is called **clipping**. Saturation has a use, too. Leave out the feedback, and a small fraction of a millivolt between the inputs sends the output to one end or the other. The chip then answers a yes-or-no question: is this voltage higher than that one? A circuit that does this is a **comparator**. It can switch on a lamp at dusk.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Output against input, gain 8
    data:
      values:
      - x: -2
        "y": -10
      - x: -1.25
        "y": -10
      - x: 1.25
        "y": 10
      - x: 2
        "y": 10
    mark:
      type: line
    encoding:
      x:
        field: x
        type: quantitative
        title: Input (V)
      "y":
        field: "y"
        type: quantitative
        title: Output (V)
caption: The amplifier of the worked example. Between −1.25 V and 1.25 V the output is 8 times the input. Outside that range it stays at 10 V or −10 V.
```

![Output against input, gain 8. Output (V) by Input (V). −10 at −2, −10 at −1.25, 10 at 1.25 and 10 at 2.](./assets/diagrams/comparators-and-saturation-picture-1.svg)

## Why it works

With an open-loop gain of 100,000 and limits of 10 V and −10 V, the output is between its limits only while the inputs are within 10 ÷ 100,000 V, or 0.1 mV, of each other. An amplifier's feedback keeps it inside that narrow window, until the answer asks for more volts than the supply has. A comparator leaves the window at once. Near the switching point, noise can then drag the output back and forth many times. Part of the output returned to the + input cures this: each time the output switches, the threshold moves out of the signal's way. The gap between the two thresholds is called **hysteresis**.

## The rule

Let V_{H} and V_{L} be the highest and lowest voltages that the output can reach. An amplifier of gain G has V_{out} = G · V_{in}, plus a fixed offset if its circuit adds one, while the sum lies between V_{L} and V_{H}. Beyond them V_{out} stays at the limit, and v_{+} = v_{−} is false. An ideal comparator without feedback has V_{out} = V_{H} when v_{+} > v_{−}, and V_{L} when v_{+} < v_{−}. For hysteresis, send the signal to the − input, and join the + input to ground through R_{1} and to the output through R_{2}. The two thresholds are [[R_{1}|R_{1} + R_{2}]]V_{H} and [[R_{1}|R_{1} + R_{2}]]V_{L}.

## How to do it

1. Find V_{H} and V_{L} on the chip's data sheet for your supply. The supply voltages themselves are the outer bounds.
2. Amplifier: work out G · V_{in}, and any offset, as if there were no limit. If the result is outside V_{L} to V_{H}, the output is at the nearer limit.
3. In saturation, find v_{−} from the feedback divider. Do not set it equal to v_{+}.
4. Comparator: ask which input is higher. No gain formula applies.
5. With hysteresis, work out both thresholds. The one in force depends on where the output is now.

## Worked example

```quarry-example
id: electrical-engineering/analog-electronics-and-power/comparators-and-saturation/example
title: A wave that asks for too much
q: A non-inverting amplifier has R_{f} = 35 kΩ and R_{g} = 5 kΩ. It runs from +12 V and −12 V, and its output can reach +10 V and −10 V. The input is a sine wave with a peak of 1.6 V. What is the highest output, at what input does the clipping begin, and where are the two inputs at the peak of the wave?
steps:
- do: G = 1 + [[35|5]] = 8, so the peak would be 8 · 1.6 = 12.8 V.
  because: First work it out as if there were no limit.
- do: The output stops at 10 V.
  because: "12.8 V is above the highest voltage that the output can reach."
- do: Clipping begins at V_{in} = 10 ÷ 8 = 1.25 V.
  because: That is the input for which the gain formula gives exactly the limit.
- do: At the peak, v_{+} = 1.6 V and v_{−} = 10 · [[5|40]] = 1.25 V.
  because: The divider returns one eighth of the output, and the output is stuck at 10 V.
a: The output stops at 10 V, clipping begins at an input of 1.25 V, and at the peak the inputs are at 1.6 V and 1.25 V
check: At an input of 1.25 V the formula gives 8 · 1.25 = 10 V, the limit itself. At the peak the inputs are 0.35 V apart. The chip multiplies that by its huge open-loop gain, which asks for far more than 10 V, so the output does stay at its limit.
```

## The trap

Trusting a gain formula without comparing the answer with the limits. An amplifier that runs from +12 V and −12 V never gives 12.8 V, whatever its resistors say. Do that comparison last, every time.

## Other ways to see it

```quarry-ways
- label: What clipping looks like
  text: The amplifier of the worked example multiplies a wave with a peak of 1.6 V by 8. The output follows the wave up to 10 V, waits there while the wave asks for more, and follows it down again.
  visual:
    kind: vega_lite
    params:
      spec:
        title: One cycle of the output
        data:
          values:
          - d: 0
            v: 0
            w: output
          - d: 15
            v: 3.31
            w: output
          - d: 30
            v: 6.4
            w: output
          - d: 45
            v: 9.05
            w: output
          - d: 51.4
            v: 10
            w: output
          - d: 128.6
            v: 10
            w: output
          - d: 135
            v: 9.05
            w: output
          - d: 150
            v: 6.4
            w: output
          - d: 165
            v: 3.31
            w: output
          - d: 180
            v: 0
            w: output
          - d: 195
            v: -3.31
            w: output
          - d: 210
            v: -6.4
            w: output
          - d: 225
            v: -9.05
            w: output
          - d: 231.4
            v: -10
            w: output
          - d: 308.6
            v: -10
            w: output
          - d: 315
            v: -9.05
            w: output
          - d: 330
            v: -6.4
            w: output
          - d: 345
            v: -3.31
            w: output
          - d: 360
            v: 0
            w: output
          - d: 0
            v: 0
            w: "8 times the input"
          - d: 15
            v: 3.31
            w: "8 times the input"
          - d: 30
            v: 6.4
            w: "8 times the input"
          - d: 45
            v: 9.05
            w: "8 times the input"
          - d: 60
            v: 11.09
            w: "8 times the input"
          - d: 75
            v: 12.36
            w: "8 times the input"
          - d: 90
            v: 12.8
            w: "8 times the input"
          - d: 105
            v: 12.36
            w: "8 times the input"
          - d: 120
            v: 11.09
            w: "8 times the input"
          - d: 135
            v: 9.05
            w: "8 times the input"
          - d: 150
            v: 6.4
            w: "8 times the input"
          - d: 165
            v: 3.31
            w: "8 times the input"
          - d: 180
            v: 0
            w: "8 times the input"
          - d: 195
            v: -3.31
            w: "8 times the input"
          - d: 210
            v: -6.4
            w: "8 times the input"
          - d: 225
            v: -9.05
            w: "8 times the input"
          - d: 240
            v: -11.09
            w: "8 times the input"
          - d: 255
            v: -12.36
            w: "8 times the input"
          - d: 270
            v: -12.8
            w: "8 times the input"
          - d: 285
            v: -12.36
            w: "8 times the input"
          - d: 300
            v: -11.09
            w: "8 times the input"
          - d: 315
            v: -9.05
            w: "8 times the input"
          - d: 330
            v: -6.4
            w: "8 times the input"
          - d: 345
            v: -3.31
            w: "8 times the input"
          - d: 360
            v: 0
            w: "8 times the input"
        mark: line
        encoding:
          x:
            field: d
            type: quantitative
            title: Angle of the wave (degrees)
          "y":
            field: v
            type: quantitative
            title: Voltage (V)
          color:
            field: w
            type: nominal
            title: Line
    caption: The output is flat at 10 V from about 51 to 129 degrees, and flat at −10 V half a cycle later.
- label: Hysteresis as a thermostat
  text: 'A heater that switched on below 20 °C and off above 20 °C could chatter near 20 °C, since any draft may cross the line. So a thermostat uses two lines: on below 19 °C, off above 21 °C. In between, it keeps doing what it was doing. A comparator is given two lines in the same way, by returning a little of its output to the + input.'
```

## Common mistakes

```quarry-counter
- wrong: The two inputs of a comparator are at the same voltage, by the virtual short.
  why: The virtual short is made by feedback to the − input, and a comparator has none.
  right: The two inputs can be volts apart. The output only tells which one is higher.
- wrong: Feedback to the + input makes a steadier amplifier.
  why: A small rise of the output raises the + input, which raises the output further, until it hits a limit.
  right: Feedback to the + input is used in comparators, to give two thresholds.
```

## Tips

- A flat top on a wave at the output is the sign of clipping: lower the gain or the input.
- Outputs called rail-to-rail get within a small fraction of a volt of the supplies when the load is light. Rail-to-rail inputs are another matter, so look for the word output.
- Chips sold as comparators usually switch faster than op-amps used in their place. Many op-amps are slowed on purpose inside, so that their feedback loop settles.

## Reminders

```quarry-remind
- skill: Ideal op-amps and negative feedback
  text: V_{out} = A(v_{+} − v_{−}), and A is about 100,000. The rule v_{+} = v_{−} needs feedback to the − input and an output inside its limits.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/analog-electronics-and-power/comparators-and-saturation/ladder/rung-1-ten-millivolts-apart
  title: 'Rung 1: ten millivolts apart'
  q: An op-amp without feedback has 2.51 V at the + input and 2.50 V at the − input. Its open-loop gain is 200,000, and its output can reach 0.1 V and 8.5 V. Where is the output?
  steps:
  - do: The difference is 2.51 − 2.50 = 0.01 V, and 200,000 · 0.01 = 2,000 V.
    because: This is what the op-amp's law asks for.
  - do: The output sits at 8.5 V.
    because: "2,000 V is far above the upper limit, so the output goes as high as it can."
  a: "8.5 V"
  check: The + input is the higher one, so a comparator's output is at V_{H}.
- id: electrical-engineering/analog-electronics-and-power/comparators-and-saturation/ladder/rung-2-a-lamp-that-comes-on-at-dusk
  title: 'Rung 2: a lamp that comes on at dusk'
  q: A light sensor acts like a resistor that grows as it gets dark. It joins the + input of a comparator to ground, and 10 kΩ joins the + input to a 5 V supply. The − input is held at 3 V, and a high output switches a lamp on. At what sensor resistance does the lamp come on?
  steps:
  - do: v_{+} = 5 · [[R|R + 10]], with R the sensor's resistance in kΩ.
    because: The 10 kΩ and the sensor are a divider, and the comparator's input draws almost nothing.
  - do: The output switches where 5 · [[R|R + 10]] = 3.
    because: That is where the + input passes the 3 V at the − input.
  - do: "5R = 3R + 30, so R = 15 kΩ."
    because: Multiply both sides by R + 10.
  a: The lamp comes on when the sensor rises above 15 kΩ
  check: At 15 kΩ, 5 · [[15|25]] = 3 V. In the dark, at 40 kΩ, it is 5 · [[40|50]] = 4 V, above 3 V, so the output is high.
- id: electrical-engineering/analog-electronics-and-power/comparators-and-saturation/ladder/rung-3-the-largest-gain-without-clipping
  title: 'Rung 3: the largest gain without clipping'
  q: A signal swings between +0.32 V and −0.32 V. The op-amp's output can reach +8 V and −8 V. What is the largest gain that does not clip, and which R_{f} gives it with R_{g} = 2.5 kΩ in a non-inverting stage?
  steps:
  - do: The largest gain is 8 ÷ 0.32 = 25.
    because: At that gain the peak of the signal reaches the limit exactly.
  - do: "1 + [[R_{f}|2.5]] = 25, so R_{f} = 24 · 2.5 = 60 kΩ."
    because: Take away the 1, then multiply by R_{g}.
  a: A gain of 25, with R_{f} = 60 kΩ
  check: The peak current in both resistors is 0.32 ÷ 2.5 = 0.128 mA, and 0.128 · 62.5 = 8 V.
- id: electrical-engineering/analog-electronics-and-power/comparators-and-saturation/ladder/rung-4-two-thresholds
  title: 'Rung 4: two thresholds'
  q: A comparator's output can reach +9 V and −9 V. R_{1} = 3 kΩ joins the + input to ground, and R_{2} = 42 kΩ joins it to the output. A signal at the − input climbs slowly from −2 V to +2 V and comes back. Where does the output switch?
  steps:
  - do: The returned part is [[3|45]] = [[1|15]] of the output, so the thresholds are +0.6 V and −0.6 V.
    because: "9 ÷ 15 = 0.6. The threshold is the voltage at the + input."
  - do: With the signal at −2 V, the output is at +9 V and the threshold is +0.6 V.
    because: The + input is the higher one, so the output is at its upper limit.
  - do: Going up, the output drops to −9 V when the signal passes +0.6 V. The threshold then jumps to −0.6 V.
    because: Now the − input is higher, and the returned part changes sign with the output.
  - do: Coming back, the output rises to +9 V when the signal falls below −0.6 V.
    because: Only there does the − input get below the + input again.
  a: It drops at +0.6 V on the way up, and rises at −0.6 V on the way down
  check: With +9 V at the output the + input is at 9 · [[3|45]] = 0.6 V, and with −9 V it is at −0.6 V. At 0.61 V on the way up the − input is the higher one, so the output goes low. At −0.61 V on the way down it is the lower one, so the output goes high.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/analog-electronics-and-power/comparators-and-saturation/flash/an-amplifier-with-a-gain-of
  q: An amplifier with a gain of 20 has output limits of 8 V and −8 V. What does it make of +0.5 V?
  a: "8 V. The formula asks for 10 V, which is past the limit."
- id: electrical-engineering/analog-electronics-and-power/comparators-and-saturation/flash/a-comparator-has-1-8-v-at
  q: A comparator has 1.8 V at the + input and 2.2 V at the − input. Is the output high or low?
  a: Low, because the − input is the higher one.
- id: electrical-engineering/analog-electronics-and-power/comparators-and-saturation/flash/what-does-hysteresis-do-for-a
  q: What does hysteresis do for a comparator?
  a: It gives two thresholds with a gap between them, so that noise that swings by less than the gap cannot by itself switch the output back and forth.
```
