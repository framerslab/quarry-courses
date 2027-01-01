---
id: "80e8e604-d8b1-53f7-a141-f17a9ef4e0fd"
slug: inverting-and-summing-amplifiers
title: Inverting and summing amplifiers
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/analog-electronics-and-power/inverting-and-summing-amplifiers
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Inverting and summing amplifiers

## In plain words

Push down one end of a seesaw and the other end goes up. An **inverting amplifier** does that with voltages. Its + input is joined to ground, and the signal comes to the − input through a resistor. Feedback holds the − input at 0 V as well, though no wire joins it to ground, so that point is called a **virtual ground**. It is the pivot of the seesaw. A positive signal drives a current through its resistor to the pivot. The current cannot enter the chip, so it goes on through the feedback resistor, and the output has to sit below 0 V to draw it through. With a negative signal all of this is turned around. When several signals meet at the pivot, each through a resistor of its own, their currents add. That is a **summing amplifier**.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Voltage from the signal to the output
    data:
      values:
      - r: 0
        v: 0.6
      - r: 4
        v: 0
      - r: 40
        v: -5.4
    mark:
      type: line
    encoding:
      x:
        field: r
        type: quantitative
        title: Resistance from the signal (kΩ)
      "y":
        field: v
        type: quantitative
        title: Voltage (V)
caption: 'The seesaw of the worked example: 0.6 V at the signal, 0 V at the pivot after 4 kΩ, and −5.4 V at the output after 36 kΩ more. One current gives one slope.'
```

![Voltage from the signal to the output. Voltage (V) by Resistance from the signal (kΩ). 0.6 at 0, 0 at 4 and −5.4 at 40.](./assets/diagrams/inverting-and-summing-amplifiers-picture-1.svg)

## Why it works

KCL at the pivot says that what arrives through R_{in} leaves through R_{f}: [[V_{in} − 0|R_{in}]] = [[0 − V_{out}|R_{f}]]. Solve it, and V_{out} = −[[R_{f}|R_{in}]]V_{in}. The minus sign is there because the current runs downhill all the way: with a positive signal, from the signal to 0 V and from 0 V to the output. A second signal adds a second current. It does not change the first one, because the pivot stays at 0 V whatever arrives there. That is why the signals of a summing amplifier do not disturb one another.

## The rule

Inverting amplifier, with the + input at ground: V_{out} = −[[R_{f}|R_{in}]]V_{in}. The signal has to supply the current [[V_{in}|R_{in}]], as if it fed a resistor R_{in} to ground. Summing amplifier: V_{out} = −([[R_{f}|R_{1}]]V_{1} + [[R_{f}|R_{2}]]V_{2} + ...), with one term for each signal. If the + input is held at a voltage v_{+} other than 0, the − input is held there too, and KCL is written with v_{+} in place of 0. All of this is for an ideal op-amp whose output is inside its limits.

## How to do it

1. Check that the feedback goes to the − input, and find v_{+}. Here it is often 0 V.
2. Give the − input the same voltage.
3. Find the current from each signal: [[signal − v_{−}|its resistor]].
4. Add the currents. The sum passes through R_{f}.
5. V_{out} = v_{−} − (sum of currents) · R_{f}. Check that it lies inside the output's limits.

## Worked example

```quarry-example
id: electrical-engineering/analog-electronics-and-power/inverting-and-summing-amplifiers/example
title: A vibration pickup
q: A vibration pickup gives +0.6 V at one instant. It feeds the − input of an ideal op-amp through 4 kΩ, and 36 kΩ joins the output to the − input. The + input is at ground, and the chip runs from +12 V and −12 V. Find the output, and the current that the pickup has to give.
steps:
- do: v_{−} = 0 V.
  because: 'The + input is at 0 V, and the feedback holds the − input level with it: a virtual ground.'
- do: The current in the 4 kΩ is [[0.6 − 0|4]] = 0.15 mA, toward the − input.
  because: The resistor has 0.6 V at one end and 0 V at the other.
- do: The same 0.15 mA goes on through the 36 kΩ and drops 0.15 · 36 = 5.4 V.
  because: None of it can enter the chip.
- do: V_{out} = 0 − 5.4 = −5.4 V.
  because: The current leaves the 0 V point, and the voltage falls in the direction of the current.
a: −5.4 V, and the pickup gives 0.15 mA
check: The formula gives −[[36|4]] = −9, and −9 · 0.6 = −5.4 V, inside the 12 V supplies. In the feedback resistor, 5.4 ÷ 36 = 0.15 mA.
```

## The trap

Losing the minus sign, or putting the ratio upside down. R_{f} goes on top. With 36 kΩ at the input and 4 kΩ as feedback, the gain of the worked example would be −[[1|9]] instead of −9, and the signal would come out smaller than it went in.

## Other ways to see it

```quarry-ways
- label: Follow the current
  text: Work from left to right. The signal and its resistor set the current. The feedback resistor then turns that same current back into a voltage, measured downward from 0 V.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Signal
        - "0.6 V"
      - - Through 4 kΩ
        - "0.15 mA"
      - - Through 36 kΩ
        - drops 5.4 V
      - - Output
        - −5.4 V
    caption: "0.6 V across 4 kΩ makes 0.15 mA, and 0.15 mA through 36 kΩ drops 5.4 V below the virtual ground."
- label: One input at a time
  text: If the + input is at some voltage of its own, use superposition. With the signal set to 0 V, the circuit is a non-inverting amplifier with the gain 1 + [[R_{f}|R_{in}]]. With the + input set to 0 V, it is an inverting amplifier with the gain −[[R_{f}|R_{in}]]. Add the two outputs.
```

## Common mistakes

```quarry-counter
- wrong: The − input is at 0 V, so the signal's current goes to ground there.
  why: No wire joins that point to ground. It is at 0 V because the output holds it there, and the chip's input takes no current.
  right: All of the current goes on through R_{f} to the output.
- wrong: An inverting amplifier draws no current from its source, because an op-amp's inputs take none.
  why: The source is joined to R_{in}, and the other end of R_{in} is held at 0 V.
  right: The source gives [[V_{in}|R_{in}]]. If that is too much for it, put a buffer in between or use a non-inverting amplifier.
```

## Tips

- A larger input resistor gives its signal less weight.
- A gain of −1 takes two equal resistors. Two inverting stages in a row bring the sign back.
- The gains of this lesson can be smaller than 1 in size. Those of a non-inverting stage cannot.

## Reminders

```quarry-remind
- skill: Ideal op-amps and negative feedback
  text: No current enters the inputs, and with feedback to the − input v_{−} = v_{+}.
- skill: Linearity and superposition
  text: In a linear circuit you may let each source act alone and add the results. That holds here while the output is inside its limits.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/analog-electronics-and-power/inverting-and-summing-amplifiers/ladder/rung-1-a-wave-goes-in
  title: 'Rung 1: a wave goes in'
  q: A sine wave with a peak of 0.4 V enters an inverting amplifier with R_{in} = 12 kΩ and R_{f} = 30 kΩ. What comes out?
  steps:
  - do: The gain is −[[30|12]] = −2.5.
    because: It is the feedback resistor over the input resistor, with a minus sign.
  - do: The output is a sine wave with a peak of 2.5 · 0.4 = 1 V, turned upside down.
    because: Every value of the wave is multiplied by −2.5, so its high points become low points.
  a: A sine wave with a peak of 1 V, upside down
  check: At the input's peak the current is [[0.4|12]] mA, and [[0.4|12]] · 30 = 1 V, below ground.
- id: electrical-engineering/analog-electronics-and-power/inverting-and-summing-amplifiers/ladder/rung-2-design-a-stage
  title: 'Rung 2: design a stage'
  q: The source may be loaded with 15 kΩ, and the gain has to be −6. Choose both resistors.
  steps:
  - do: R_{in} = 15 kΩ.
    because: The source feeds R_{in}, whose other end is held at 0 V, so R_{in} is the load it feels.
  - do: R_{f} = 6 · 15 = 90 kΩ.
    because: The size of the gain is [[R_{f}|R_{in}]].
  a: R_{in} = 15 kΩ and R_{f} = 90 kΩ
  check: "1 V in gives [[1|15]] mA, and [[1|15]] · 90 = 6 V below ground."
- id: electrical-engineering/analog-electronics-and-power/inverting-and-summing-amplifiers/ladder/rung-3-the-average-of-three-probes
  title: 'Rung 3: the average of three probes'
  q: Three temperature probes in a greenhouse give 1.2 V, 1.5 V and 2.1 V. Each is joined to the − input of one op-amp through 30 kΩ, R_{f} is 10 kΩ, and the + input is at ground. What is the output?
  steps:
  - do: Each probe has the weight [[10|30]] = [[1|3]].
    because: Every signal is multiplied by R_{f} over its own resistor.
  - do: V_{out} = −[[1.2 + 1.5 + 2.1|3]] = −1.6 V.
    because: The three currents add at the virtual ground.
  a: −1.6 V, the average of the three readings with a minus sign
  check: The currents are 0.04, 0.05 and 0.07 mA. They add to 0.16 mA, and 0.16 · 10 = 1.6 V below ground.
- id: electrical-engineering/analog-electronics-and-power/inverting-and-summing-amplifiers/ladder/rung-4-a-chip-with-one-supply
  title: 'Rung 4: a chip with one supply'
  q: An op-amp runs from a single 5 V supply, and its output can come close to 0 V and to 5 V. A steady source holds its + input at 2.5 V. R_{in} is 10 kΩ and R_{f} is 20 kΩ. What is the output when the input is at 2.1 V?
  steps:
  - do: v_{−} = 2.5 V.
    because: Feedback holds it level with the + input, which is not at ground here.
  - do: The current toward the − input is [[2.1 − 2.5|10]] = −0.04 mA.
    because: The input is the lower end, so 0.04 mA runs from the − input to the signal.
  - do: V_{out} = 2.5 − (−0.04) · 20 = 3.3 V.
    because: The 0.04 mA has to come from the output through the 20 kΩ, so the output is higher than 2.5 V.
  a: "3.3 V"
  check: 'KCL at the − input: [[3.3 − 2.5|20]] = 0.04 mA arrives from the output, and [[2.5 − 2.1|10]] = 0.04 mA leaves toward the signal.'
- id: electrical-engineering/analog-electronics-and-power/inverting-and-summing-amplifiers/ladder/rung-5-the-difference-of-two-signals
  title: 'Rung 5: the difference of two signals'
  q: A signal of 3.1 V reaches the − input through 5 kΩ, and R_{f} is 20 kΩ. A signal of 3.4 V reaches the + input through 5 kΩ, and 20 kΩ runs from the + input to ground. Find the output.
  steps:
  - do: v_{+} = 3.4 · [[20|25]] = 2.72 V, so v_{−} = 2.72 V.
    because: The + input draws no current, so its two resistors are a divider.
  - do: The current toward the − input is [[3.1 − 2.72|5]] = 0.076 mA.
    because: Its resistor has 3.1 V at one end and 2.72 V at the other.
  - do: V_{out} = 2.72 − 0.076 · 20 = 1.2 V.
    because: The same current drops 1.52 V in the 20 kΩ.
  a: "1.2 V"
  check: 'The two halves have the same ratio, [[20|5]] = 4, so the output is 4 times the difference: 4 · (3.4 − 3.1) = 1.2 V.'
```

## Flash cards

```quarry-flash
- id: electrical-engineering/analog-electronics-and-power/inverting-and-summing-amplifiers/flash/an-inverting-amplifier-has-r-in
  q: An inverting amplifier with an R_{in} of 6.8 kΩ turns −1.7 V into 4.25 V. How large is its R_{f}?
  a: "17 kΩ, because the gain is −2.5, and 2.5 · 6.8 = 17."
- id: electrical-engineering/analog-electronics-and-power/inverting-and-summing-amplifiers/flash/what-is-a-virtual-ground
  q: What is a virtual ground?
  a: The − input of an op-amp whose + input is at ground. Feedback holds it at 0 V, with no wire to ground.
- id: electrical-engineering/analog-electronics-and-power/inverting-and-summing-amplifiers/flash/why-do-the-signals-of-a
  q: Why do the signals of a summing amplifier not disturb one another?
  a: They meet at a point that stays at 0 V, so the current from each depends on its own voltage and resistor alone.
```
