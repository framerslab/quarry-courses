---
id: cbb6f091-c6c1-530f-be58-2db3d068023a
slug: oscilloscope-traces-and-probes
title: Oscilloscope traces and probes
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/digital-interface-and-bench-lab/oscilloscope-traces-and-probes
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Oscilloscope traces and probes

## In plain words

A multimeter gives you a number. An **oscilloscope** gives you a picture, with voltage upward and time to the right. Its screen is ruled into squares called divisions, and two settings say how many volts and how much time one division stands for. Count the divisions, multiply, and you have a voltage or a time. The signal comes in through a probe, and the probe loads the circuit as a meter does. Besides its resistance it has some capacitance, which the circuit must fill and empty at every swing. A **10x probe** passes on a tenth of the voltage. In return it loads the circuit far less, and that makes it the usual choice.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - t: 0
        v: 0
      - t: 0.1
        v: 1.159
      - t: 0.2
        v: 1.922
      - t: 0.3
        v: 2.426
      - t: 0.4
        v: 2.758
      - t: 0.6
        v: 3.121
      - t: 0.8
        v: 3.279
      - t: 1
        v: 3.347
      - t: 1.5
        v: 3.393
      - t: 2
        v: 3.399
      - t: 3
        v: 3.4
      - t: 4
        v: 3.4
      - t: 5
        v: 3.4
      - t: 6
        v: 3.4
      - t: 8
        v: 3.4
    encoding:
      x:
        field: t
        type: quantitative
        title: time (μs)
      "y":
        field: v
        type: quantitative
        title: volts
        scale:
          domain:
          - 0
          - 4
    layer:
    - mark: line
    - mark:
        type: line
        strokeDash:
        - 4
        - 3
      data:
        values:
        - t: 0
          v: 0
        - t: 0.1
          v: 0.166
        - t: 0.2
          v: 0.324
        - t: 0.3
          v: 0.474
        - t: 0.4
          v: 0.616
        - t: 0.6
          v: 0.881
        - t: 0.8
          v: 1.121
        - t: 1
          v: 1.338
        - t: 1.5
          v: 1.794
        - t: 2
          v: 2.149
        - t: 3
          v: 2.641
        - t: 4
          v: 2.94
        - t: 5
          v: 3.121
        - t: 6
          v: 3.231
        - t: 8
          v: 3.338
    - mark: text
      data:
        values:
        - t: 0.6
          v: 3.121
          label: "10x probe"
        - t: 3
          v: 2.641
          label: "1x probe"
      encoding:
        text:
          field: label
caption: One sharp step to 3.4 V at the node of the worked example, as the 10x probe (solid) and the 1x probe (dashed) show it. The few hundredths of a volt that the probes' resistance takes are left out.
```

![volts by time (μs). Solid line: from 0 at 0 up to 3.4 at 3 and level to 3.4 at 8. Dashed line: from 0 at 0 up to 3.338 at 8. Marked: 10x probe and 1x probe.](./assets/diagrams/oscilloscope-traces-and-probes-picture-1.svg)

## Why it works

To the probe, a node is V_{Th} behind R_{Th}. The probe's capacitance C_{p} and that resistance form an RC low-pass filter, which weakens fast signals and rounds sharp corners. A 10x probe has a 9 MΩ resistor in series with the scope's 1 MΩ, so a tenth of the voltage arrives. A small capacitor beside the 9 MΩ is in series with the cable's capacitance. Two capacitances in series make less than the smaller one, so the node sees little of the cable. The resistors and capacitances must divide in the same ratio, or fast and slow signals would be divided differently. A trimmer screw on the probe sets that.

## The rule

Voltage = divisions times volts per division, and time = divisions times time per division. With a 10x probe, multiply the voltage by 10 unless the scope is already set to 10x. While R_{Th} is far below the probe's own resistance, the probe cuts the node's signal off at f_{c} ≈ [[1|2πR_{Th}C_{p}]], and it stretches a sharp step to a rise from 10% to 90% of about 2.2R_{Th}C_{p}. Up to the highest frequency it is made for, a 10x probe divides evenly when R_{1}C_{1} = R_{2}C_{2}, with 1 for the probe's own pair and 2 for the scope and its cable.

## How to do it

1. Work only on circuits at 24 V DC or less. First make sure that no node but 0 V is joined to earth. Then clip the probe's ground lead to the circuit's 0 V and nowhere else. The next lesson shows why.
2. Set the probe to 10x, and tell the scope that it is 10x.
3. Touch the tip to the scope's own square-wave test output. Turn the trimmer until the corners are square, with no overshoot and no rounding.
4. Touch the tip to the node. Choose the time and the volts per division so that a few cycles fill most of the screen.
5. Set the trigger: a voltage, and the direction in which the signal passes it. Choose a point that the signal passes once in each cycle. The picture then stands still.
6. Count the divisions and multiply.
7. If an edge looks slow, compare its rise time with 2.2R_{Th}C_{p} before you blame the circuit.

## Worked example

```quarry-example
id: electrical-engineering/digital-interface-and-bench-lab/oscilloscope-traces-and-probes/example
title: Read the trace, then doubt the probe
q: A scope, set for its 10x probe, shows a square wave 3.4 divisions high at 1 V per division. One cycle takes 5 divisions at 20 μs per division. The node has R_{Th} = 20 kΩ. Find the height and the frequency. Then find the cutoff and the rise time that the probe causes, for 10x with 12 pF and for 1x with 100 pF.
steps:
- do: 'Height: 3.4 · 1 V = 3.4 V.'
  because: The scope knows about the 10x probe, so no further factor is needed.
- do: 'Period: 5 · 20 μs = 100 μs, so f = [[1|100 μs]] = 10 kHz.'
  because: One cycle takes one period, and the frequency is 1 over the period.
- do: "10x: f_{c} = [[1|2π(20 × 10³)(12 × 10⁻¹²)]] ≈ 663 kHz, and 2.2R_{Th}C_{p} ≈ 0.53 μs."
  because: R_{Th}C_{p} = 0.24 μs.
- do: "1x: f_{c} = [[1|2π(20 × 10³)(100 × 10⁻¹²)]] ≈ 79.6 kHz, and 2.2R_{Th}C_{p} = 4.4 μs."
  because: R_{Th}C_{p} = 2 μs.
a: "3.4 V and 10 kHz\n10x: about 663 kHz and 0.53 μs\n1x: about 80 kHz and 4.4 μs"
check: 'One over 2π is 0.1592: divided by 0.24 μs it is 663 kHz, and divided by 2 μs it is 79.6 kHz. The capacitances have the ratio [[100|12]] ≈ 8.3, and so have the cutoffs: [[663|79.6]] ≈ 8.3. The rise times have the ratio as well: [[4.4|0.53]] ≈ 8.3. With the 1x probe the edges take 4.4 μs of a 50 μs half cycle, and that you can see.'
```

## The trap

Blaming the circuit for what the probe draws. A 10x probe with a badly set trimmer turns a clean square wave into one with spikes or rounded corners. A long ground lead makes fast edges ring. Look at the test output first. If the square is not square there, turn the trimmer.

## Other ways to see it

```quarry-ways
- label: A graph that draws itself
  text: Read the screen like any graph on squared paper. A wave that is 3 squares high at 2 V for each square is 6 V from bottom to top. If one cycle takes 5 squares at 1 ms for each square, the period is 5 ms, and the frequency is 200 Hz.
- label: Two probes side by side
  text: The switch on the probe chooses between 1x and 10x. These are typical figures. Your probe's data sheet has its own.
  visual:
    kind: value_rows
    params:
      headings:
      - Probe
      - Resistance
      - Capacitance
      rows:
      - - "1x"
        - "1 MΩ"
        - "100 pF"
      - - "10x"
        - "10 MΩ"
        - "12 pF"
      focus:
      - 2
    caption: What each probe puts across the node. The 10x probe has more resistance and less capacitance, so it draws less current in both ways.
```

## Common mistakes

```quarry-counter
- wrong: A 1x probe is better, because it does not throw away nine tenths of the signal.
  why: The scope can enlarge the picture again. It cannot repair a circuit that the probe has slowed down.
  right: Use 10x as a rule. Keep 1x for slow signals of a few millivolts on nodes with a low R_{Th}.
- wrong: The rounded edge on the screen proves that the chip switches slowly.
  why: The probe's capacitance rounds edges too. At 20 kΩ, a 1x probe alone makes a rise time of 4.4 μs.
  right: 'Work out 2.2R_{Th}C_{p}. If the rise time is close to that, the probe explains it. If it is well above, look further: at the circuit, and at how fast the scope itself is.'
```

## Tips

- 10x: ten times the resistance, about a tenth of the capacitance, a tenth of the voltage.
- Check the trimmer whenever you move a probe to another scope or another input.
- Fill the screen. A trace that is 1 division high is hard to read to better than a tenth of its height.

## Reminders

```quarry-remind
- skill: RC low-pass filter
  text: The cutoff is f_{c} = [[1|2πRC]]. A step rises as 1 − e^{−t/RC}, and the climb from 10% to 90% takes about 2.2RC.
- skill: Capacitors in series
  text: '[[C_{1}C_{2}|C_{1} + C_{2}]], which is always less than the smaller of the two.'
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/digital-interface-and-bench-lab/oscilloscope-traces-and-probes/ladder/rung-1-count-the-squares
  title: 'Rung 1: count the squares'
  q: A sine is 2.6 divisions from bottom to top at 0.2 V per division. One cycle takes 4 divisions at 50 μs per division. Find its height and its frequency.
  steps:
  - do: "2.6 · 0.2 V = 0.52 V from bottom to top."
    because: Divisions times volts per division.
  - do: "4 · 50 μs = 200 μs, and [[1|200 μs]] = 5 kHz."
    because: The period first, then 1 divided by it.
  a: "0.52 V from bottom to top, and 5 kHz"
  check: The amplitude is half the height, 0.26 V. 5,000 cycles of 200 μs fill one second.
- id: electrical-engineering/digital-interface-and-bench-lab/oscilloscope-traces-and-probes/ladder/rung-2-off-by-ten
  title: 'Rung 2: off by ten'
  q: A chip runs from 3.3 V. Its output, seen through a 10x probe, switches between 0 V and 0.33 V on the screen. What has most likely happened, and how do you find out?
  steps:
  - do: '[[3.3|0.33]] = 10.'
    because: A factor of exactly 10 points to the probe.
  - do: Most likely the scope is set for a 1x probe, so it shows the voltage at its input, not at the tip.
    because: The probe passes on a tenth, and the scope was not told to undo it.
  a: Most likely the scope's channel is set to 1x. Set it to 10x. If the screen then shows 0 V and 3.3 V, the output's two levels are right.
  check: "0.33 V · 10 = 3.3 V."
- id: electrical-engineering/digital-interface-and-bench-lab/oscilloscope-traces-and-probes/ladder/rung-3-a-node-with-a-high
  title: 'Rung 3: a node with a high resistance'
  q: A node has V_{Th} = 2 V, steady, and R_{Th} = 250 kΩ. What does a 1x probe of 1 MΩ show, and what does a 10x probe of 10 MΩ show?
  steps:
  - do: "1x: 2 · [[1|0.25 + 1]] = 1.6 V."
    because: The probe's resistance and R_{Th} form a divider, as with a multimeter.
  - do: "10x: 2 · [[10|0.25 + 10]] ≈ 1.95 V."
    because: The same divider with 10 MΩ.
  a: "1.6 V through the 1x probe, and about 1.95 V through the 10x probe"
  check: The missing shares are [[0.25|1.25]] = 20% and [[0.25|10.25]] ≈ 2.4%.
- id: electrical-engineering/digital-interface-and-bench-lab/oscilloscope-traces-and-probes/ladder/rung-4-set-the-trimmer
  title: 'Rung 4: set the trimmer'
  q: A 10x probe has R_{1} = 9 MΩ. The scope has R_{2} = 1 MΩ, and with the cable C_{2} = 108 pF. What must C_{1} be, and what capacitance does the tip then show to the circuit?
  steps:
  - do: C_{1} = [[R_{2}C_{2}|R_{1}]] = [[108 pF|9]] = 12 pF.
    because: R_{1}C_{1} must equal R_{2}C_{2}.
  - do: The tip sees [[12 · 108|12 + 108]] = 10.8 pF.
    because: C_{1} and C_{2} are in series, and series capacitances combine as product over sum.
  a: "12 pF, and the tip shows 10.8 pF"
  check: At high frequencies the capacitances do the dividing, and [[12|12 + 108]] = [[1|10]] of the voltage arrives, the same as through the resistors. In series, [[1|12]] + [[1|108]] = [[10|108]], so the two make 10.8 pF.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/digital-interface-and-bench-lab/oscilloscope-traces-and-probes/flash/a-trace-is-4-divisions-high
  q: A trace is 4 divisions high at 0.5 V per division. Its height in volts?
  a: "2 V."
- id: electrical-engineering/digital-interface-and-bench-lab/oscilloscope-traces-and-probes/flash/what-does-a-10x-probe-give
  q: What does a 10x probe give up, and what does it gain?
  a: It passes on a tenth of the voltage, and it loads the circuit far less.
- id: electrical-engineering/digital-interface-and-bench-lab/oscilloscope-traces-and-probes/flash/how-do-you-check-the-trimmer
  q: How do you check the trimmer of a 10x probe?
  a: Look at the scope's square-wave test output. The corners should be square.
```
