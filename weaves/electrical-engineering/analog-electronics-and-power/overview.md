---
id: "18b729f9-9522-51d5-ac8b-b6237beb5733"
slug: overview
title: Analog electronics and power
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/analog-electronics-and-power
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - ideal-op-amps-and-feedback
  - inverting-and-summing-amplifiers
  - comparators-and-saturation
  - diodes-leds-and-rectifiers
  - smoothing-capacitors-and-ripple
  - mosfet-and-bjt-switches
  - transistor-small-signal-gain
  - zener-voltage-references
  - voltage-regulators-and-dc-dc
  - buck-and-boost-converters
---

# Analog electronics and power

## The story

This unit adds parts that do more than resistors, capacitors and coils can: op-amps, diodes and transistors. It starts with the op-amp and the feedback that turns it into a precise amplifier, an adder or a decider. Diodes come next. They let current pass one way, light a lamp, and turn AC into DC with the help of a capacitor. Transistors then switch large currents and amplify small waves. The last lessons put all of these together to make steady supply voltages, first with a Zener diode, then with linear regulators, and at the end with switching converters, which usually waste the least. All the circuits run at 24 V or less.

## In picture-book words

```quarry-eli5
text: |-
  Picture the water system of a house. Some valves let water through one way only. A faucet lets one finger steer a strong flow. A tank on the roof evens out a supply that comes in bursts. And someone who watches a level and turns the faucet can keep that level where it should be.

  This unit has an electric part for each of these. A **diode** is the one-way valve. A **transistor** is the faucet. A capacitor is the tank. An **op-amp** is the watcher: it compares two levels, and wired the right way it acts until they match.

  Together they do two jobs. They make a weak signal larger without changing its shape. And they turn a rough, wandering supply into the one steady voltage that a chip needs.
visual:
  kind: value_rows
  params:
    headings:
    - In the house
    - In the circuit
    rows:
    - - one-way valve
      - diode
    - - faucet
      - transistor
    - - roof tank
      - capacitor
    - - watcher
      - op-amp
    focus: []
  caption: Four parts of the water system and the electric parts that do the same work.
```

## The plan

```quarry-plan
know:
- An ideal op-amp with negative feedback takes no input current and keeps v_{+} = v_{−}, while its output is inside its limits.
- 'Without feedback, the higher input decides: + higher gives a high output, − higher gives a low one.'
- A conducting silicon diode has about 0.7 V across it. An LED needs something in series that limits its current, such as a resistor.
- A closed MOSFET acts like a small resistor, and a closed BJT like a drop of about 0.2 V. Part way open, a transistor makes far more heat at the same load current, because it has voltage and current at once.
- A linear regulator turns (V_{in} − V_{out})I into heat. A switching converter trades voltage for current.
rebuild:
- The gain of an op-amp stage. Rebuild it from one KCL equation at the − input.
- 'The LED resistor. Rebuild it from KVL: the resistor gets what the LED leaves.'
- 'The ripple formula. Rebuild it from charge: current times waiting time, divided by C.'
- 'Small-signal gain. Rebuild it from two steps: volts to current by g_{m}, current to volts by R.'
- The buck and boost ratios. Rebuild them from volt-second balance across the coil.
sheet:
- 'Non-inverting: 1 + [[R_{f}|R_{g}]]. Inverting: −[[R_{f}|R_{in}]]. Buffer: 1.'
- 'LED: R = [[V_{s} − V_{F}|I]]. Ripple: ΔV ≈ [[I|f_{r}C]], with f_{r} = 2f for a bridge.'
- 'MOSFET, square-law model, V_{ov} = V_{GS} − V_{th} above 0. Triode, V_{DS} < V_{ov}: I_{D} = k(V_{ov}V_{DS} − [[V_{DS}²|2]]). Saturation, V_{DS} ≥ V_{ov}: I_{D} = [[k|2]]V_{ov}². BJT in its active region: I_{C} = β · I_{B}.'
- 'Source or emitter at ground for the wave: A_{v} = −g_{m}R, with g_{m} = k(V_{GS} − V_{th}) or [[I_{C}|V_{T}]].'
- 'Zener: R ≤ [[V_{in,min} − V_{Z}|I_{L,max} + I_{Z,min}]].'
- 'Ideal parts, and a coil current that never rests at zero. Buck: V_{out} = DV_{in}. For D below 1, boost: V_{out} = [[V_{in}|1 − D]]. Inverting buck-boost: −[[D|1 − D]]V_{in}.'
devices:
- 'No current in, no voltage between: the two rules of an ideal op-amp with negative feedback, inside its output''s limits.'
- 'Guess, solve, check: for diodes, transistors and Zeners alike.'
- For one load current, fully on makes little heat, and part way makes much more.
- Lowest input for dropout, highest input for heat.
```

## Refreshers

```quarry-refresh
id: electrical-engineering/analog-electronics-and-power/refresh/power-dissipation-and-thermal-limits
title: Component power ratings and thermal margin
plain: 'A part with a voltage across it and a current through it takes in the power P = V · I. In a resistor, a diode or a transistor with a steady current, that power becomes heat. (An LED sends some of it out as light, and a capacitor or a coil stores it.) A data sheet says how much heat the part can stand. Designers leave room: a common habit is to choose a part rated for about twice the power that it will meet. Common small resistors are rated at a quarter of a watt or half a watt.'
why: A part gets warmer until it gives off heat as fast as it makes it. More power means a higher temperature, and too high a temperature changes the part's value or ruins it. The rating holds only under the conditions that the data sheet names, such as the temperature of the air. In a hot box the part can stand less, which is what the extra room is for.
steps:
- 'The problem: a 330 Ω resistor carries 25 mA. Is a quarter-watt part enough?'
- The power is I² · R = 0.025² · 330 = 0.20625 W, about 0.206 W.
- 'Compare it with the rating: 0.20625 ÷ 0.25 = 0.825, so a quarter-watt part would work at 82.5% of its limit.'
- Twice 0.20625 W is 0.4125 W, so choose a half-watt part.
- 'Check by voltage: 0.025 · 330 = 8.25 V, and 8.25 · 0.025 = 0.20625 W.'
tryit:
- id: electrical-engineering/analog-electronics-and-power/refresh/power-dissipation-and-thermal-limits/try/a-part-has-5-6-v-across
  q: A resistor has 5.6 V across it and carries 30 mA. How much heat does it make, and is a half-watt part a good choice?
  a: "0.168 W, because 5.6 · 0.03 = 0.168. Yes: twice that is 0.336 W, below half a watt."
- id: electrical-engineering/analog-electronics-and-power/refresh/power-dissipation-and-thermal-limits/try/a-part-has-13-v-across
  q: A transistor has 13 V across it and carries a steady 0.2 A. How much heat does it make?
  a: "2.6 W, far too much for a small part without a heat sink."
counter:
- wrong: A 12 V supply gives 0.1 A to a resistor and an LED in series, so the resistor makes 1.2 W.
  why: "1.2 W is the power of the whole circuit. The resistor has only part of the 12 V."
  right: Use the voltage across the part itself. If the LED has 2 V, the resistor has 10 V and makes 1 W.
tips:
- Volts times milliamperes give milliwatts.
visual:
  kind: stage_tiles
  params:
    stages:
    - - Power made
      - "0.20625 W"
    - - Times two
      - "0.4125 W"
    - - Rating to buy
      - "0.5 W"
  caption: From the power that a part meets to the rating to choose.
```

```quarry-refresh
id: electrical-engineering/analog-electronics-and-power/refresh/the-average-of-a-switched-voltage
title: The average of a switched voltage
plain: A voltage that jumps between two fixed levels has an average that depends on how long it spends at each. Multiply each level by its share of the time and add. If one level is 0 V, the average is the other level times the share of the time that it is on.
why: 'Averaging spreads the total evenly over the whole time. On a graph, the total is the area under the line, and here the area is made of rectangles: height times width. Divide by the full width, and each width becomes a share of the time.'
steps:
- 'The problem: a voltage is 10 V for 1 ms, then 0 V for 3 ms, over and over. What is its average?'
- One cycle lasts 1 + 3 = 4 ms.
- The voltage is at 10 V for [[1|4]] = 0.25 of the time.
- 'Average: 0.25 · 10 + 0.75 · 0 = 2.5 V.'
- 'Check with areas: 10 · 1 = 10 volt-milliseconds, and 10 ÷ 4 = 2.5 V.'
tryit:
- id: electrical-engineering/analog-electronics-and-power/refresh/the-average-of-a-switched-voltage/try/a-voltage-is-18-v-for
  q: A voltage is 18 V for 2 μs and 0 V for 7 μs. What is its average?
  a: "4 V, because the cycle lasts 9 μs and 18 · [[2|9]] = 4."
- id: electrical-engineering/analog-electronics-and-power/refresh/the-average-of-a-switched-voltage/try/a-voltage-is-5-v-for
  q: A voltage is 5 V for 40% of the time and −2 V for the rest. What is its average?
  a: "0.8 V, because 0.4 · 5 + 0.6 · (−2) = 2 − 1.2."
counter:
- wrong: A voltage that is 10 V part of the time and 0 V the rest averages 5 V.
  why: "5 V is right only if the two parts last equally long."
  right: 'Weigh each level by its time: 10 V for a quarter of the time averages 2.5 V.'
tips:
- The average always lies between the lowest and the highest level.
visual:
  kind: vega_lite
  params:
    spec:
      title: "10 V for 1 ms, 0 V for 3 ms"
      data:
        values:
        - t: 0
          v: 10
          w: voltage
        - t: 1
          v: 10
          w: voltage
        - t: 1
          v: 0
          w: voltage
        - t: 4
          v: 0
          w: voltage
        - t: 4
          v: 10
          w: voltage
        - t: 5
          v: 10
          w: voltage
        - t: 5
          v: 0
          w: voltage
        - t: 8
          v: 0
          w: voltage
        - t: 0
          v: 2.5
          w: average
        - t: 8
          v: 2.5
          w: average
      mark: line
      encoding:
        x:
          field: t
          type: quantitative
          title: Time (ms)
        "y":
          field: v
          type: quantitative
          title: Voltage (V)
        color:
          field: w
          type: nominal
          title: Line
  caption: The average, 2.5 V, encloses the same area in each cycle as the pulses do.
```

```quarry-refresh
id: electrical-engineering/analog-electronics-and-power/refresh/small-changes-along-a-curve
title: Small changes along a curve
plain: Zoom in on a smooth curve far enough, and it looks like a straight line. The slope of that line is the derivative at the point. So for a small step, the change in the output is close to the slope times the step. The smaller the step, the better this works.
why: The derivative is the limit of (change in output) ÷ (change in input) as the step shrinks. For a small step, the ratio is already near that limit, and multiplying by the step gives the change. On curves as smooth as those of this unit, what is left out shrinks at least as fast as the square of the step.
steps:
- 'The problem: y = 3x². How far does y move when x goes from 2 to 2.01?'
- The derivative is 6x, so the slope at x = 2 is 12.
- 'Slope times step: 12 · 0.01 = 0.12.'
- 'Check with the full formula: 3 · 2.01² = 12.1203 and 3 · 2² = 12, so y moves by 0.1203.'
tryit:
- id: electrical-engineering/analog-electronics-and-power/refresh/small-changes-along-a-curve/try/y-5x-at-x
  q: A current in milliamperes is 5 times the square of a voltage in volts. The voltage is at 1 V. About how far does the current move for a step of 0.02 V?
  a: About 0.2 mA. The slope is 10 times the voltage, so 10 mA for each volt here, and 10 · 0.02 = 0.2. The full formula gives 0.202 mA.
- id: electrical-engineering/analog-electronics-and-power/refresh/small-changes-along-a-curve/try/y-8-2x-at
  q: A voltage in volts is 8 less twice the square of the time in seconds. At 1.5 s, about how far does it move in the next 0.01 s?
  a: 'About −0.06 V. The slope is −4 times the time, so −6 V for each second here: the voltage falls.'
counter:
- wrong: For y = 3x², going from x = 2 to x = 3 moves y by 12.
  why: A step of 1 is not small here. The slope has changed on the way.
  right: "3 · 3² − 3 · 2² = 27 − 12 = 15."
tips:
- Halve the step. If the estimate is any good, the change halves too, very nearly.
visual:
  kind: fntable
  params:
    in: x
    out: "3x²"
    x:
    - 1.99
    - 2
    - 2.01
    - 2.02
    "y":
    - 11.8803
    - 12
    - 12.1203
    - 12.2412
    eval:
    - 2.01
  caption: Near x = 2, each step of 0.01 moves 3x² by very nearly 0.12.
```

## Vocabulary

```quarry-vocab
- id: electrical-engineering/analog-electronics-and-power/term/operational-amplifier
  term: operational amplifier
  aliases:
  - op-amp
  plain: A chip with two inputs, marked + and −, and one output. It drives the output to the difference of the inputs times an enormous number, as far as its supply allows.
  like: 'A very touchy balance: the least extra weight tips it all the way.'
  example: With 0.05 mV between its inputs and an open-loop gain of 100,000, the output is at 5 V.
  visual:
    kind: note
    params:
      lines:
      - V_{out} = A(v_{+} − v_{−})
      - "100,000 · 0.05 mV = 5 V"
    caption: The op-amp's own law.
- id: electrical-engineering/analog-electronics-and-power/term/gain
  term: gain
  plain: The output voltage of a stage divided by its input voltage. A negative gain turns the signal upside down.
  like: The zoom of a camera lens.
  example: "0.25 V in and 4.5 V out is a gain of 18."
  visual:
    kind: machine
    params:
      input: "0.25 V"
      rule: × 18
      output: "4.5 V"
    caption: A gain of 18 multiplies the voltage by 18.
- id: electrical-engineering/analog-electronics-and-power/term/open-loop-gain
  term: open-loop gain
  plain: The factor by which an op-amp itself multiplies the difference of its inputs, apart from any feedback around it.
  like: An engine at full throttle, before anyone steers.
  example: A chip with an open-loop gain of 140,000 needs 0.05 mV between its inputs for 7 V out.
  visual:
    kind: note
    params:
      lines:
      - A = [[V_{out}|v_{+} − v_{−}]]
      - "7 V ÷ 0.05 mV = 140,000"
    caption: Output over the difference of the inputs.
- id: electrical-engineering/analog-electronics-and-power/term/negative-feedback
  term: negative feedback
  plain: Returning part of an output to the input that works against it, so that any drift of the output corrects itself.
  like: Steering back toward the middle of the lane.
  example: Two resistors return [[1|18]] of the output to the − input and set the gain to 18.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          A[Output drifts up] --> B[− input rises]
          B --> C[Difference shrinks]
          C --> D[Output comes back down]
    caption: Each drift sets off its own correction.
- id: electrical-engineering/analog-electronics-and-power/term/virtual-short
  term: virtual short
  plain: The state in which negative feedback holds the two inputs of an op-amp at the same voltage, with no wire and no current between them.
  like: Two elevators kept side by side by a computer, with no rope between them.
  example: With 0.25 V at the + input, the feedback holds the − input at 0.25 V.
  visual:
    kind: value_rows
    params:
      headings:
      - What
      - Virtual short
      - A wire
      rows:
      - - voltage
        - equal
        - equal
      - - current
        - none
        - any
      focus:
      - 2
    caption: Like a wire in its voltage, unlike a wire in its current.
- id: electrical-engineering/analog-electronics-and-power/term/ideal-op-amp
  term: ideal op-amp
  plain: The model of an op-amp that takes no input current and has an open-loop gain without limit. Negative feedback then makes its two inputs exactly equal, while the output is inside its limits.
  like: 'A frictionless wheel: not quite real, but close enough to plan with.'
  example: A real chip with a gain of 10,000 makes a stage built for 20 give 19.96.
  visual:
    kind: note
    params:
      lines:
      - input current = 0
      - v_{+} = v_{−}, with negative feedback
    caption: The two rules of the ideal model.
- id: electrical-engineering/analog-electronics-and-power/term/buffer
  term: buffer
  aliases:
  - voltage follower
  plain: An op-amp with its output wired to its − input. It copies the voltage at the + input and draws almost no current from it.
  like: A scribe who copies a page without taking it away.
  example: A 2.4 V sensor with 5 kΩ inside keeps its full 2.4 V when a buffer drives the load.
  visual:
    kind: machine
    params:
      input: "2.4 V"
      rule: × 1
      output: "2.4 V"
    caption: Same voltage out, with the current supplied by the chip.
- id: electrical-engineering/analog-electronics-and-power/term/non-inverting-amplifier
  term: non-inverting amplifier
  plain: An op-amp stage with the signal at the + input and a divider from the output to the − input. Its gain is 1 + [[R_{f}|R_{g}]].
  like: 'A pole on the ground, lifted near its end: the far end rises more.'
  example: R_{f} = 39 kΩ and R_{g} = 6 kΩ give a gain of 7.5.
  visual:
    kind: note
    params:
      lines:
      - "1 + [[R_{f}|R_{g}]]"
      - "1 + [[39|6]] = 7.5"
    caption: The gain is never below 1.
- id: electrical-engineering/analog-electronics-and-power/term/inverting-amplifier
  term: inverting amplifier
  plain: An op-amp stage with the signal at the − input, through a resistor, and the + input at ground. Its gain is −[[R_{f}|R_{in}]].
  like: 'A seesaw: one end down, the other end up.'
  example: R_{in} = 4 kΩ and R_{f} = 36 kΩ turn 0.6 V into −5.4 V.
  visual:
    kind: machine
    params:
      input: "0.6 V"
      rule: × (−9)
      output: −5.4 V
    caption: "36 ÷ 4 = 9, with the sign turned."
- id: electrical-engineering/analog-electronics-and-power/term/virtual-ground
  term: virtual ground
  plain: A point that feedback holds at 0 V although no wire joins it to ground, such as the − input of an inverting amplifier.
  like: 'The pivot of a seesaw: it stays level while the ends move.'
  example: "0.15 mA arrives at a virtual ground through R_{in}, and all of it leaves through R_{f}."
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          A[Signal 0.6 V] -->|0.15 mA in 4 kΩ| B[Virtual ground 0 V]
          B -->|0.15 mA in 36 kΩ| C[Output −5.4 V]
    caption: The current passes through the point and does not stop there.
- id: electrical-engineering/analog-electronics-and-power/term/summing-amplifier
  term: summing amplifier
  plain: An inverting amplifier with several signals, each through its own resistor. Its output is minus the sum of the signals, each with its own weight.
  like: A mixing desk with one slider for each voice.
  example: "1.2 V, 1.5 V and 2.1 V, each through 30 kΩ, with R_{f} = 10 kΩ, give −1.6 V."
  visual:
    kind: note
    params:
      lines:
      - −([[R_{f}|R_{1}]]V_{1} + [[R_{f}|R_{2}]]V_{2})
    caption: One term for each signal. A smaller resistor gives a larger weight.
- id: electrical-engineering/analog-electronics-and-power/term/rail
  term: rail
  plain: One of the supply voltages of a chip. The output cannot go past it.
  like: The floor and the ceiling of a room.
  example: An op-amp that runs from +12 V and −12 V has rails at +12 V and −12 V.
  visual:
    kind: value_rows
    params:
      headings:
      - Level
      - Voltage
      rows:
      - - upper rail
        - "+12 V"
      - - highest output
        - "+10 V"
      - - lowest output
        - −10 V
      - - lower rail
        - −12 V
      focus:
      - 2
      - 3
    caption: In this chip, the output stops 2 V short of each rail.
- id: electrical-engineering/analog-electronics-and-power/term/saturation
  term: saturation
  plain: For an op-amp, the state in which its output is stuck at its highest or lowest voltage. The word means other things for transistors.
  like: A scale with its needle against the stop.
  example: A stage with a gain of 8 and limits of 10 V saturates when its input passes 1.25 V.
  visual:
    kind: machine
    params:
      input: "1.6 V"
      rule: × 8, at most 10 V
      output: "10 V"
    caption: The formula asks for 12.8 V, and the output stops at 10 V.
- id: electrical-engineering/analog-electronics-and-power/term/clipping
  term: clipping
  plain: The flattening of a wave's peaks when an amplifier's output reaches its limits.
  like: A hedge cut level along its top.
  example: A wave that should peak at 12.8 V comes out flat at 10 V.
  visual:
    kind: note
    params:
      lines:
      - 'asked for: 12.8 V'
      - 'limit: 10 V'
      - 'output: flat at 10 V'
    caption: What lies beyond the limit is lost.
- id: electrical-engineering/analog-electronics-and-power/term/comparator
  term: comparator
  plain: A circuit whose output goes to its highest voltage when the + input is higher, and to its lowest when the − input is higher.
  like: A judge who only says which of two runners is ahead.
  example: "1.8 V at + and 2.2 V at − make the output low."
  visual:
    kind: value_rows
    params:
      headings:
      - Higher input
      - Output
      rows:
      - - + input
        - high
      - - − input
        - low
      focus: []
    caption: For an ideal comparator, the size of the difference does not matter, only its sign.
- id: electrical-engineering/analog-electronics-and-power/term/hysteresis
  term: hysteresis
  plain: 'The gap between two thresholds of a comparator: one for a rising signal, and a lower one for a falling signal.'
  like: A thermostat that starts at 19 °C and stops at 21 °C.
  example: Thresholds of +0.6 V and −0.6 V make a gap of 1.2 V.
  visual:
    kind: value_rows
    params:
      headings:
      - Signal
      - Switches at
      rows:
      - - rising
        - "+0.6 V"
      - - falling
        - −0.6 V
      focus: []
    caption: Noise that swings by less than 1.2 V from its lowest to its highest value cannot by itself switch the output back and forth.
- id: electrical-engineering/analog-electronics-and-power/term/diode
  term: diode
  plain: A part that lets current pass one way, from its anode to its cathode, and blocks it the other way, up to a breakdown voltage.
  like: A turnstile that turns one way only.
  example: A silicon diode in series with 2.2 kΩ on 6.2 V passes 2.5 mA, or nothing when turned around.
  visual:
    kind: value_rows
    params:
      headings:
      - Direction
      - What you find
      rows:
      - - forward
        - 'drop: 0.7 V'
      - - reverse
        - 'current: ≈ 0'
      focus:
      - 1
    caption: 'A silicon diode each way: about 0.7 V across it while it conducts, and almost no current in reverse.'
- id: electrical-engineering/analog-electronics-and-power/term/anode
  term: anode
  plain: The end of a diode where current goes in when the diode conducts forward.
  like: The entrance of a one-way street.
  example: An LED lights when its anode is toward the + end of the supply.
  visual:
    kind: note
    params:
      lines:
      - anode → cathode
      - in → out
    caption: The way that current can pass.
- id: electrical-engineering/analog-electronics-and-power/term/cathode
  term: cathode
  plain: The end of a diode where current comes out when the diode conducts forward. Many diodes have a stripe there.
  like: The exit of a one-way street.
  example: In a Zener circuit the cathode goes toward +, so that the diode works in reverse.
  visual:
    kind: note
    params:
      lines:
      - anode → cathode
      - on many diodes a stripe marks the cathode
    caption: Look for the stripe, and check the data sheet.
- id: electrical-engineering/analog-electronics-and-power/term/forward-biased
  term: forward-biased
  plain: Said of a diode whose anode is pushed above its cathode. With enough voltage it conducts.
  like: Pushing a door the way it opens.
  example: A silicon diode with 0.7 V from anode to cathode is forward-biased.
  visual:
    kind: note
    params:
      lines:
      - anode higher than cathode
      - about 0.7 V when it conducts
    caption: The conducting direction.
- id: electrical-engineering/analog-electronics-and-power/term/reverse-biased
  term: reverse-biased
  plain: Said of a diode whose cathode is higher than its anode. Almost no current passes until the breakdown voltage is reached.
  like: Pushing a door against its frame.
  example: With 9 V at the anode and 11.3 V at the cathode, a diode has 2.3 V in reverse.
  visual:
    kind: note
    params:
      lines:
      - cathode higher than anode
      - "9 V − 11.3 V = −2.3 V"
    caption: The blocking direction.
- id: electrical-engineering/analog-electronics-and-power/term/pn-junction
  term: PN junction
  plain: The border between silicon with spare electrons (n-type) and silicon with missing electrons (p-type). It lets current through one way.
  like: A border crossing with a barrier that lifts from one side only.
  example: In a diode, the p-type side is the anode and the n-type side is the cathode.
  visual:
    kind: value_rows
    params:
      headings:
      - Side
      - Spare
      - Terminal
      rows:
      - - p-type
        - holes
        - anode
      - - n-type
        - electrons
        - cathode
      focus: []
    caption: The two sides of the junction.
- id: electrical-engineering/analog-electronics-and-power/term/led
  term: LED
  aliases:
  - light-emitting diode
  plain: A diode that gives light while current passes through it. It needs something in series that limits the current.
  like: A one-way valve that glows when it is open.
  example: A white LED with 3.2 V at 16 mA needs 1.3 kΩ on 24 V.
  visual:
    kind: note
    params:
      lines:
      - R = [[V_{s} − V_{F}|I]]
      - '[[24 − 3.2|0.016]] = 1,300 Ω'
    caption: The resistor takes the voltage that the LED leaves.
- id: electrical-engineering/analog-electronics-and-power/term/forward-voltage
  term: forward voltage
  plain: 'The voltage across a diode while it conducts its normal current: about 0.7 V for silicon, and more for LEDs.'
  like: The toll at a gate, the same for every car.
  example: Three white LEDs in series have 3 · 3.2 = 9.6 V.
  visual:
    kind: value_rows
    params:
      headings:
      - Diode
      - Roughly
      rows:
      - - silicon
        - "0.7 V"
      - - red LED
        - "2 V"
      - - white LED
        - "3 V"
      focus: []
    caption: Rough values. The data sheet gives the usual value and its limits at a stated current.
- id: electrical-engineering/analog-electronics-and-power/term/rectifier
  term: rectifier
  plain: A circuit of diodes that turns AC into a current that flows one way only.
  like: 'A ratchet: whichever way you push the handle, the wheel turns one way.'
  example: A bridge of four diodes turns the lower half of a sine wave over.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          A[Low-voltage AC] --> B[Diodes]
          B --> C[Humps, one direction]
          C --> D[Capacitor]
          D --> E[DC with ripple]
    caption: The way from AC to rough DC.
- id: electrical-engineering/analog-electronics-and-power/term/half-wave-rectifier
  term: half-wave rectifier
  plain: A rectifier with a single diode. It passes one half of each cycle and blocks the other half.
  like: A gate that is open only on the way up.
  example: From 50 Hz it gives 50 humps each second.
  visual:
    kind: note
    params:
      lines:
      - peak out = peak in − 0.7 V
      - "15.6 V in, 14.9 V out"
    caption: One silicon diode, one drop, for a peak above 0.7 V.
- id: electrical-engineering/analog-electronics-and-power/term/bridge-rectifier
  term: bridge rectifier
  plain: A rectifier with four diodes in a ring. Two conduct in each half of the cycle, so that both halves reach the load the same way round.
  like: A road junction that sends traffic from both sides out by one exit.
  example: From 50 Hz it gives 100 humps each second.
  visual:
    kind: note
    params:
      lines:
      - peak out = peak in − 1.4 V
      - "15.6 V in, 14.2 V out"
    caption: Two silicon diodes on the path, two drops, for a peak above 1.4 V.
- id: electrical-engineering/analog-electronics-and-power/term/smoothing-capacitor
  term: smoothing capacitor
  plain: A large capacitor across the output of a rectifier. It charges near each peak and feeds the load in between.
  like: A water tank filled by the bucket and drained by a pipe.
  example: "2,200 μF holds a 0.33 A load to a ripple of 1.25 V after a bridge at 60 Hz."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Charge drawn
        - "2.75 mC"
      - - Capacitor
        - "2,200 μF"
      - - Fall
        - "1.25 V"
    caption: Charge divided by capacitance is the fall in voltage.
- id: electrical-engineering/analog-electronics-and-power/term/ripple
  term: ripple
  plain: The small rise and fall that is left on a DC voltage, measured from its highest to its lowest point.
  like: The level in a tank that is topped up by the bucket.
  example: A supply that moves between 17.0 V and 15.7 V has about 1.3 V of ripple.
  visual:
    kind: note
    params:
      lines:
      - ΔV ≈ [[I|f_{r}C]]
      - '[[0.33|120 · 0.0022]] = 1.25 V'
    caption: Load current over refills each second times capacitance.
- id: electrical-engineering/analog-electronics-and-power/term/transistor
  term: transistor
  plain: A part with three terminals in which a small signal at one of them controls a larger current between the other two.
  like: 'A faucet: one finger steers a strong flow.'
  example: "2 mA from a controller pin switches 36 mA of lamps."
  visual:
    kind: value_rows
    params:
      headings:
      - Kind
      - Control
      - Main path
      rows:
      - - MOSFET
        - gate voltage
        - drain, source
      - - BJT
        - base current
        - coll., emitter
      focus: []
    caption: The two main kinds and what controls them.
- id: electrical-engineering/analog-electronics-and-power/term/mosfet
  term: MOSFET
  pronunciation: MOSS-fet
  plain: A transistor whose insulated gate opens a path from drain to source when its voltage is high enough. No steady current flows into the gate.
  like: A valve worked by pressure, with no flow into the control side.
  example: With 5 V from gate to source, one MOSFET acts like 0.04 Ω and carries 3.5 A.
  visual:
    kind: value_rows
    params:
      headings:
      - Gate voltage
      - It acts like
      rows:
      - - below Vth
        - a gap
      - - far above Vth
        - a small R
      focus: []
    caption: The two states of a MOSFET that is used as a switch.
- id: electrical-engineering/analog-electronics-and-power/term/bjt
  term: BJT
  aliases:
  - bipolar junction transistor
  plain: A transistor in which a small current into the base controls a larger current from collector to emitter.
  like: A small stream that works the gate of a large canal.
  example: With β = 80, a base current of 2 mA allows about 160 mA at the collector.
  visual:
    kind: note
    params:
      lines:
      - I_{C} = β · I_{B}
      - "80 · 2 mA = 160 mA"
    caption: What the transistor lets through while it is part way open. As a closed switch it carries less, because the load sets the current.
- id: electrical-engineering/analog-electronics-and-power/term/threshold-voltage
  term: threshold voltage
  plain: The gate-to-source voltage at which a MOSFET begins to conduct a very small current.
  like: The point at which a door comes off its latch.
  example: A MOSFET with V_{th} = 1.5 V and 3.5 V from gate to source is 2 V above its threshold.
  visual:
    kind: note
    params:
      lines:
      - V_{ov} = V_{GS} − V_{th}
      - "3.5 − 1.5 = 2 V"
    caption: What counts is how far the gate is above the threshold.
- id: electrical-engineering/analog-electronics-and-power/term/on-resistance
  term: on-resistance
  plain: The small resistance between drain and source of a MOSFET that is fully on, given for a stated gate voltage. It is written R_{DS(on)}.
  like: The drag that is left in a pipe with its valve wide open.
  example: "0.04 Ω at 3.5 A drops 0.14 V and makes 0.49 W."
  visual:
    kind: note
    params:
      lines:
      - P = I² · R_{DS(on)}
      - "3.5² · 0.04 = 0.49 W"
    caption: The heat of a closed MOSFET switch.
- id: electrical-engineering/analog-electronics-and-power/term/current-gain
  term: current gain
  plain: For a BJT that is part way open, the collector current divided by the base current. It is written β, and it differs from part to part.
  like: The number of cars let through for each push of a button.
  example: "10 μA into the base and 1.2 mA at the collector is β = 120."
  visual:
    kind: note
    params:
      lines:
      - β = [[I_{C}|I_{B}]]
      - "1.2 mA ÷ 10 μA = 120"
    caption: Collector current for each unit of base current.
- id: electrical-engineering/analog-electronics-and-power/term/flyback-diode
  term: flyback diode
  plain: A diode across a coil, pointing so that it blocks while the switch is closed. It gives the coil's current a path when the switch opens.
  like: A side track that lets a rolling train run on and stop by itself.
  example: It holds the collector of a 12 V relay driver at 12.7 V when the transistor opens.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          A[Switch opens] --> B[Coil keeps its current]
          B --> C[Current goes round through the diode]
          C --> D[Current dies away]
    caption: What happens in the moment after the switch opens.
- id: electrical-engineering/analog-electronics-and-power/term/operating-point
  term: operating point
  plain: The steady current and voltage of a transistor when no signal is there.
  like: The seat height of a swing at rest.
  example: "1.6 mA and 5 V at the drain, with 2 V on the gate."
  visual:
    kind: value_rows
    params:
      headings:
      - Quantity
      - At rest
      rows:
      - - gate
        - "2 V"
      - - drain
        - "5 V"
      - - current
        - "1.6 mA"
      focus: []
    caption: The operating point of the amplifier in lesson 7.
- id: electrical-engineering/analog-electronics-and-power/term/transconductance
  term: transconductance
  plain: The change of a transistor's output current for each volt of change at its input. It is written g_{m} and measured in siemens.
  like: How much more water comes for each degree that you turn the faucet.
  example: "0.01 V more on the gate and 0.04 mA more in the drain is 4 mS."
  visual:
    kind: note
    params:
      lines:
      - g_{m} = [[change of current|change of voltage]]
      - "0.04 mA ÷ 0.01 V = 4 mS"
    caption: The slope of the transistor's curve.
- id: electrical-engineering/analog-electronics-and-power/term/small-signal-gain
  term: small-signal gain
  plain: The change of an amplifier's output voltage divided by the change of its input voltage, for changes small enough that the curve looks straight.
  like: The slope of a hill under your feet, for one short step.
  example: "4 mS and 2.5 kΩ give −10, with the source at ground."
  visual:
    kind: note
    params:
      lines:
      - A_{v} = −g_{m}R
      - −4 mS · 2.5 kΩ = −10
    caption: Volts to current, then current to volts.
- id: electrical-engineering/analog-electronics-and-power/term/breakdown-voltage
  term: breakdown voltage
  plain: The reverse voltage at which a diode stops blocking and conducts backward.
  like: The height at which a tank runs over.
  example: A 5.6 V Zener conducts in reverse at about 5.6 V.
  visual:
    kind: value_rows
    params:
      headings:
      - In reverse
      - "5.6 V Zener"
      rows:
      - - "4 V"
        - blocks
      - - "5.6 V"
        - conducts
      focus:
      - 2
    caption: Below its breakdown voltage the Zener is off.
- id: electrical-engineering/analog-electronics-and-power/term/zener-diode
  term: Zener diode
  pronunciation: ZEE-ner
  plain: A diode made to conduct in reverse at a chosen voltage and to hold about that voltage while its current is limited.
  like: An overflow pipe that keeps a tank at one level.
  example: A 5.6 V Zener behind 200 Ω holds 5.6 V for a load of 12 mA while the supply moves from 9 V to 12 V.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - From resistor
        - "20 mA"
      - - Load takes
        - "8 mA"
      - - Zener takes
        - "12 mA"
    caption: The Zener takes what the load leaves.
- id: electrical-engineering/analog-electronics-and-power/term/shunt-regulator
  term: shunt regulator
  plain: A regulator that sits beside the load and lets extra current run past it, such as a Zener diode behind a series resistor.
  like: A spillway next to a mill.
  example: On 10.7 V, 300 Ω brings in 20 mA beside a 4.7 V Zener. The load may take what the Zener does not need for itself.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          A[Supply 10.7 V] -->|20 mA in 300 Ω| B[Output 4.7 V]
          B -->|8 mA| C[Load]
          B -->|12 mA| D[Zener]
    caption: The current splits at the output.
- id: electrical-engineering/analog-electronics-and-power/term/voltage-regulator
  term: voltage regulator
  plain: A circuit that makes one steady voltage from a supply that wanders or has ripple.
  like: 'Cruise control: the hills change, the speed does not.'
  example: A 9 V regulator gives 9 V while its input moves between 11.7 V and 12.7 V.
  visual:
    kind: value_rows
    params:
      headings:
      - Input
      - Output
      rows:
      - - "11.7 V"
        - "9 V"
      - - "12.7 V"
        - "9 V"
      focus: []
    caption: The input moves and the output stays.
- id: electrical-engineering/analog-electronics-and-power/term/linear-regulator
  term: linear regulator
  plain: A regulator with a transistor in the line that works part way open. It holds back the extra voltage and turns it into heat.
  like: A hand on a faucet that keeps the flow steady.
  example: "13.8 V to 5 V at 0.6 A makes 5.28 W of heat."
  visual:
    kind: note
    params:
      lines:
      - heat = (V_{in} − V_{out}) · I
      - "8.8 · 0.6 = 5.28 W"
    caption: What stays behind becomes heat.
- id: electrical-engineering/analog-electronics-and-power/term/dropout-voltage
  term: dropout voltage
  plain: The smallest difference between input and output at which a linear regulator can hold its output.
  like: The slope that a stream needs to keep flowing.
  example: A 3 V regulator with a dropout of 0.25 V needs at least 3.25 V.
  visual:
    kind: note
    params:
      lines:
      - V_{in} ≥ V_{out} + V_{DO}
      - "3 + 0.25 = 3.25 V"
    caption: The lowest input that will do.
- id: electrical-engineering/analog-electronics-and-power/term/ldo-regulator
  term: LDO regulator
  aliases:
  - low-dropout regulator
  - LDO
  plain: A linear regulator whose dropout voltage is small, a few tenths of a volt or less.
  like: A pump that works even when the tank is nearly empty.
  example: With a dropout of 0.25 V, an LDO makes 3 V from a cell that has fallen to 3.4 V.
  visual:
    kind: value_rows
    params:
      headings:
      - For 3 V out
      - Dropout
      - Lowest input
      rows:
      - - older type
        - "2 V"
        - "5 V"
      - - LDO
        - "0.25 V"
        - "3.25 V"
      focus:
      - 2
    caption: How low the input may fall.
- id: electrical-engineering/analog-electronics-and-power/term/efficiency
  term: efficiency
  plain: Power out divided by power in. What is missing has turned into heat.
  like: The share of a paycheck that is left after the costs.
  example: "3 W out for 3.75 W in is 80%."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Power in
        - "3.75 W"
      - - Heat
        - "0.75 W"
      - - Power out
        - "3 W"
    caption: "3 ÷ 3.75 = 80%."
- id: electrical-engineering/analog-electronics-and-power/term/switching-converter
  term: switching converter
  plain: A regulator that passes energy to a coil in fast bursts and smooths the result. Its transistor is fully on or fully off nearly all the time.
  like: Filling a bath with full buckets instead of a half-closed faucet.
  example: At 80% it takes 0.27 A from 13.8 V to give 0.6 A at 5 V.
  visual:
    kind: value_rows
    params:
      headings:
      - Side
      - Voltage
      - Current
      rows:
      - - input
        - "13.8 V"
        - "0.27 A"
      - - output
        - "5 V"
        - "0.6 A"
      focus: []
    caption: Less current in than out, at a higher voltage.
- id: electrical-engineering/analog-electronics-and-power/term/duty-cycle
  term: duty cycle
  plain: The share of each cycle for which a switch is on. It is written D and runs from 0 to 1.
  like: The part of an hour that a shop is open.
  example: On for 1.5 μs of every 4 μs is D = 0.375.
  visual:
    kind: note
    params:
      lines:
      - D = [[time on|time of one cycle]]
      - "1.5 ÷ 4 = 0.375"
    caption: A share of the time, with no unit.
- id: electrical-engineering/analog-electronics-and-power/term/buck-converter
  term: buck converter
  plain: A switching converter whose output is lower than its input. With ideal parts and continuous conduction, V_{out} = DV_{in}.
  like: Short pushes on a heavy wheel that turns at a steady, lower speed.
  example: D = 0.375 turns 16 V into 6 V.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          A[16 V input] --> B[Switch, on for 0.375]
          B --> C[Coil]
          C --> D[Capacitor and load, 6 V]
    caption: The switch chops, and the coil and the capacitor average.
- id: electrical-engineering/analog-electronics-and-power/term/boost-converter
  term: boost converter
  plain: A switching converter whose output is higher than its input. With ideal parts and continuous conduction, V_{out} = [[V_{in}|1 − D]] for D below 1.
  like: A running start before a jump.
  example: D = 0.6 turns 3.6 V into 9 V.
  visual:
    kind: note
    params:
      lines:
      - V_{out} = [[V_{in}|1 − D]]
      - "3.6 ÷ 0.4 = 9 V"
    caption: The smaller 1 − D is, the higher the ideal output.
- id: electrical-engineering/analog-electronics-and-power/term/volt-second-balance
  term: volt-second balance
  plain: In a settled converter, the volts times seconds that raise a coil's current equal those that lower it.
  like: A hike that ends at the height where it began.
  example: "10 V for 1.5 μs up, 6 V for 2.5 μs down: 15 each way."
  visual:
    kind: value_rows
    params:
      headings:
      - Switch
      - Volts × μs
      - Product
      rows:
      - - "on"
        - "10 × 1.5"
        - "15 up"
      - - "off"
        - "6 × 2.5"
        - "15 down"
      focus: []
    caption: The two products are equal, so the current is back where it began.
- id: electrical-engineering/analog-electronics-and-power/term/continuous-conduction
  term: continuous conduction
  plain: The state of a converter whose coil current never rests at zero during a cycle. The simple ratios with D belong to this state.
  like: A wheel that is pushed again before it stops.
  example: A coil that runs between 1.5 A and 2.5 A is in continuous conduction.
  visual:
    kind: note
    params:
      lines:
      - lowest current = average − [[ΔI|2]]
      - "2 − 0.5 = 1.5 A, above 0"
    caption: Check the lowest point of the coil's current.
```
