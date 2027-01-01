---
id: "8a36c3c8-e696-5871-84d8-8e09555ba810"
slug: diodes-leds-and-rectifiers
title: Diodes, LEDs, and rectifiers
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/analog-electronics-and-power/diodes-leds-and-rectifiers
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Diodes, LEDs, and rectifiers

## In plain words

A **diode** is a one-way valve for electric current. Current goes in at one end, the **anode**, and comes out at the other, the **cathode**, which many diodes mark with a stripe. Pushed that way, the diode is **forward-biased**. Once it conducts, it keeps nearly the same voltage across itself, about 0.7 V for a silicon diode in everyday use, whether its current is small or large. Pushed the other way it is **reverse-biased**, and it lets almost nothing through, up to a breakdown voltage that lesson 8 puts to use. A **light-emitting diode**, or **LED**, is a diode that gives light while it conducts, at about 2 V for red and 3 V for white. Put diodes between an AC source and a load, and the current in the load flows one way only. A circuit that does this is a **rectifier**.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Current of an ideal silicon junction
    data:
      values:
      - v: -0.2
        i: 0
      - v: 0
        i: 0
      - v: 0.4
        i: 0
      - v: 0.55
        i: 0.03
      - v: 0.6
        i: 0.21
      - v: 0.62
        i: 0.45
      - v: 0.64
        i: 0.98
      - v: 0.66
        i: 2.13
      - v: 0.68
        i: 4.61
      - v: 0.7
        i: 10
      - v: 0.72
        i: 21.68
      - v: 0.73
        i: 31.92
      - v: 0.74
        i: 46.99
    mark: line
    encoding:
      x:
        field: v
        type: quantitative
        title: Forward voltage (V)
      "y":
        field: i
        type: quantitative
        title: Current (mA)
caption: Worked out for a junction that carries 10 mA at 0.70 V. At 0.64 V it carries 1 mA, a tenth as much, and at 0.74 V already 47 mA.
```

![Current of an ideal silicon junction. Current (mA) by Forward voltage (V). From 0 at −0.2 level to 0 at 0.4 and up to 46.99 at 0.74.](./assets/diagrams/diodes-leds-and-rectifiers-picture-1.svg)

## Why it works

Silicon can be made with spare electrons, called n-type, or with missing electrons, called holes, which move like positive charges: p-type. Where the two kinds meet, at a **PN junction**, electrons fill the nearby holes and leave a thin layer with nothing free to move. A forward voltage thins that layer. In an ideal junction at room temperature, once it conducts, every 60 mV more lets ten times as much current through. So the voltage hardly moves while the current changes a hundredfold. A reverse voltage widens the layer, and the current stays shut off.

## The rule

For a silicon diode, use the constant-drop model. Conducting: 0.7 V from anode to cathode, with the current in that direction. Blocking: no current, and less than 0.7 V forward. Read an LED's own **forward voltage** V_{F} on its data sheet; its series resistor is R = [[V_{s} − V_{F}|I]]. The two rectifiers here feed a resistor, from a wave whose peak is well above the drops. A **half-wave rectifier** has one diode and passes one half of each cycle: peak out = peak in − 0.7 V. A **bridge rectifier** has four diodes, two at work in each half, and passes both halves: peak out = peak in − 1.4 V. Behind the model stands I = I_{S}(e^{u} − 1) with u = [[V|nV_{T}]], where V_{T} is about 26 mV at room temperature, n is between 1 and 2, and I_{S} is a tiny current that belongs to the part.

## How to do it

1. For each diode, guess whether it conducts, from the way the sources push.
2. Draw a conducting diode as a drop of V_{F} and a blocking one as a gap. Solve the circuit that is left.
3. Check each guess. The current in a conducting diode must run from anode to cathode. A blocking diode must have less than V_{F} forward across it. If a check fails, change a guess and solve again, until all the checks hold together.
4. For an LED, take the supply, subtract the forward voltages in series, and divide by the current you want. Then find the resistor's power.
5. For a rectifier, subtract one drop for every diode on the path: one for a single diode, two for a bridge.

## Worked example

```quarry-example
id: electrical-engineering/analog-electronics-and-power/diodes-leds-and-rectifiers/example
title: A white lamp on a 24 V panel
q: A control panel runs on 24 V DC. A white LED with V_{F} = 3.2 V is to run at 16 mA as a power lamp. Which series resistor does it need, and how much power does that resistor turn into heat?
steps:
- do: Guess that the LED conducts. The resistor then has 24 − 3.2 = 20.8 V across it.
  because: The supply pushes from anode to cathode, and KVL gives the resistor what the LED leaves.
- do: R = [[20.8|0.016]] = 1,300 Ω.
  because: The same 16 mA passes through both parts, and Ohm's law holds for the resistor.
- do: P = 20.8 · 0.016 ≈ 0.33 W.
  because: Power is voltage times current. A quarter-watt resistor would be overloaded, so take a half-watt one.
a: "1.3 kΩ, which turns about 0.33 W into heat"
check: "20.8 V ÷ 1,300 Ω = 16 mA, as planned. The LED takes 3.2 · 0.016 ≈ 0.051 W, and 0.333 + 0.051 = 0.384 W, which is 24 · 0.016. The current runs from anode to cathode, so the guess was right."
```

## The trap

Joining an LED straight to a supply because the voltages look close. The curve is so steep that a few tenths of a volt too much make the current many times too large, and the LED can burn out. A resistor in series, or a circuit that sets the current, has to do the limiting.

## Other ways to see it

```quarry-ways
- label: As a flap with a spring
  text: Picture a flap in a water pipe, held shut by a spring. It takes a certain push to open it. After that the spring always pushes back about equally hard, whether a trickle passes or a stream. From the other side, the water only presses the flap shut.
- label: A guess that fails
  text: A 0.5 V source, 1 kΩ and a silicon diode are in series, and the source pushes the way the diode passes. Guess that it conducts. Then the diode has 0.7 V, the resistor has 0.5 − 0.7 = −0.2 V, and the current is −0.2 mA, the wrong way. So that guess is out. Guess that it blocks. No current flows, the resistor has 0 V, and the diode has all of the 0.5 V, which is less than 0.7 V. This guess fits.
  visual:
    kind: value_rows
    params:
      headings:
      - Guess
      - Result
      - Fits?
      rows:
      - - conducts
        - −0.2 mA
        - "no"
      - - blocks
        - "0.5 V on it"
        - "yes"
      focus:
      - 2
    caption: Two guesses for one diode on 0.5 V. With several diodes, one wrong guess can spoil the check of another, so check them all together.
- label: What a rectifier does to a wave
  text: The source is a sine wave with a peak of 15.6 V. One diode lets the upper half through and leaves the rest of the time empty. Four diodes in a ring, called a bridge, turn the lower half over as well.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Voltage at the load, one cycle
        data:
          values:
          - d: 0
            v: 0
            w: one diode
          - d: 15
            v: 3.34
            w: one diode
          - d: 30
            v: 7.1
            w: one diode
          - d: 45
            v: 10.33
            w: one diode
          - d: 60
            v: 12.81
            w: one diode
          - d: 75
            v: 14.37
            w: one diode
          - d: 90
            v: 14.9
            w: one diode
          - d: 105
            v: 14.37
            w: one diode
          - d: 120
            v: 12.81
            w: one diode
          - d: 135
            v: 10.33
            w: one diode
          - d: 150
            v: 7.1
            w: one diode
          - d: 165
            v: 3.34
            w: one diode
          - d: 180
            v: 0
            w: one diode
          - d: 270
            v: 0
            w: one diode
          - d: 360
            v: 0
            w: one diode
          - d: 0
            v: 0
            w: bridge
          - d: 15
            v: 2.64
            w: bridge
          - d: 30
            v: 6.4
            w: bridge
          - d: 45
            v: 9.63
            w: bridge
          - d: 60
            v: 12.11
            w: bridge
          - d: 75
            v: 13.67
            w: bridge
          - d: 90
            v: 14.2
            w: bridge
          - d: 105
            v: 13.67
            w: bridge
          - d: 120
            v: 12.11
            w: bridge
          - d: 135
            v: 9.63
            w: bridge
          - d: 150
            v: 6.4
            w: bridge
          - d: 165
            v: 2.64
            w: bridge
          - d: 180
            v: 0
            w: bridge
          - d: 195
            v: 2.64
            w: bridge
          - d: 210
            v: 6.4
            w: bridge
          - d: 225
            v: 9.63
            w: bridge
          - d: 240
            v: 12.11
            w: bridge
          - d: 255
            v: 13.67
            w: bridge
          - d: 270
            v: 14.2
            w: bridge
          - d: 285
            v: 13.67
            w: bridge
          - d: 300
            v: 12.11
            w: bridge
          - d: 315
            v: 9.63
            w: bridge
          - d: 330
            v: 6.4
            w: bridge
          - d: 345
            v: 2.64
            w: bridge
          - d: 360
            v: 0
            w: bridge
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
            title: Rectifier
    caption: One diode gives one hump of 14.9 V in each cycle. The bridge gives two, and each is a little lower because its current passes two diodes.
```

## Common mistakes

```quarry-counter
- wrong: A silicon diode has 0.7 V at 7 mA, so it is a 100 Ω resistor and has 1.4 V at 14 mA.
  why: A diode's voltage does not grow in step with its current. Twice the current takes about 18 mV more in an ideal junction.
  right: At 14 mA it has about 0.72 V.
- wrong: In a bridge, all four diodes conduct together.
  why: In each half of the cycle, two diodes face the right way and the other two are pushed in reverse.
  right: Two conduct in one half and the other two in the next half. The current in the load runs the same way both times.
```

## Tips

- The triangle in a diode's symbol points the way current can go, and the bar is the cathode. On an LED's symbol, two small arrows stand for the light.
- Schottky diodes, made with metal on silicon, drop roughly 0.2 to 0.5 V. They are used where 0.7 V is too much to lose.
- The side of a transformer that is joined to the mains can kill, and it is no part of this course. On the bench, use a battery or a DC supply of 24 V or less with its current limit set.

## Reminders

```quarry-remind
- skill: Coupled inductors and transformers
  text: A transformer brings an AC voltage down to size before the diodes of a rectifier meet it. Its two windings are joined only by their magnetic field.
- skill: RMS values and AC power factor
  text: 'The peak of a sine wave is √{2} times its RMS value: 10 V RMS has a peak of about 14.1 V.'
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/analog-electronics-and-power/diodes-leds-and-rectifiers/ladder/rung-1-one-diode-both-ways
  title: 'Rung 1: one diode, both ways'
  q: A 6.2 V supply feeds 2.2 kΩ and a silicon diode in series, with the diode's anode toward the + end. What is the current? What does the diode have across it when it is turned around?
  steps:
  - do: 'Guess that it conducts: I = [[6.2 − 0.7|2.2]] = 2.5 mA.'
    because: The current runs from anode to cathode, so the guess holds.
  - do: Turned around, it blocks, and I = 0.
    because: The supply now pushes from cathode to anode.
  - do: The diode then has the whole 6.2 V across it, in reverse.
    because: With no current, the resistor has 0 V.
  a: "2.5 mA; turned around, no current and 6.2 V in reverse"
  check: "2.5 · 2.2 + 0.7 = 5.5 + 0.7 = 6.2 V. Turned around: 0 · 2.2 + 6.2 = 6.2 V."
- id: electrical-engineering/analog-electronics-and-power/diodes-leds-and-rectifiers/ladder/rung-2-three-lamps-in-a-row
  title: 'Rung 2: three lamps in a row'
  q: On the same 24 V panel, three of the white LEDs, 3.2 V each, are joined in series and run at 16 mA. Find the resistor and its heat. Compare the heat with that of one such LED alone on the panel, whose 1.3 kΩ resistor makes 0.33 W.
  steps:
  - do: The LEDs have 3 · 3.2 = 9.6 V, which leaves 14.4 V.
    because: Forward voltages in series add.
  - do: R = [[14.4|0.016]] = 900 Ω.
    because: One current of 16 mA passes through all of them.
  - do: P = 14.4 · 0.016 ≈ 0.23 W.
    because: Less voltage is left for the resistor, so it makes less heat.
  a: "900 Ω and about 0.23 W, about 0.1 W less than with one LED"
  check: "14.4 V ÷ 900 Ω = 16 mA. The supply gives 24 · 0.016 = 0.384 W, as before. Now the LEDs take 0.154 W of it instead of 0.051 W."
- id: electrical-engineering/analog-electronics-and-power/diodes-leds-and-rectifiers/ladder/rung-3-which-supply-feeds-the-load
  title: 'Rung 3: which supply feeds the load'
  q: A 12 V adapter and a 9 V battery each feed one 1 kΩ load through a silicon diode of its own, so that the battery takes over when the adapter fails. Find the load's voltage and current with the adapter on, and with it unplugged.
  steps:
  - do: Guess that the adapter's diode conducts and the battery's blocks. The load is at 12 − 0.7 = 11.3 V and takes 11.3 mA.
    because: The higher source pulls the shared point up.
  - do: 'Check the battery''s diode: 9 − 11.3 = −2.3 V.'
    because: Its anode is lower than its cathode, so it does block, and the guess holds.
  - do: With the adapter unplugged, the load is at 9 − 0.7 = 8.3 V and takes 8.3 mA.
    because: Now the battery's diode is the one that conducts.
  a: "11.3 V and 11.3 mA with the adapter, 8.3 V and 8.3 mA without it"
  check: With the adapter on, 11.3 V ÷ 1 kΩ = 11.3 mA comes through its diode the right way, and the battery's diode has 2.3 V in reverse. Without it, 8.3 V ÷ 1 kΩ = 8.3 mA comes through the battery's diode the right way.
- id: electrical-engineering/analog-electronics-and-power/diodes-leds-and-rectifiers/ladder/rung-4-one-diode-or-four
  title: 'Rung 4: one diode or four'
  q: On paper, the low-voltage side of a transformer gives a sine wave of 11 V RMS. What is the highest voltage at a resistor fed through one silicon diode, and through a bridge of four? What reverse voltage does a blocking diode in the bridge have to stand?
  steps:
  - do: The peak is 11 · √{2} ≈ 15.56 V.
    because: RMS is the peak divided by √{2} for a sine wave.
  - do: 'One diode: 15.56 − 0.7 ≈ 14.9 V. The bridge: 15.56 − 1.4 ≈ 14.2 V.'
    because: In a bridge the current goes out through one diode and comes back through another.
  - do: A blocking diode has 15.56 − 0.7 ≈ 14.9 V in reverse.
    because: It sits across the source, with one conducting diode in between.
  a: About 14.9 V and 14.2 V; each blocking diode has to stand about 14.9 V
  check: 'Go around one loop of the bridge: source 15.56 V, conducting diode 0.7 V, load 14.16 V, conducting diode 0.7 V. The drops add to 15.56 V. The blocking diode is beside the load and one conducting diode: 14.16 + 0.7 = 14.86 V. One diode alone leaves 15.56 − 0.7 = 14.86 V too.'
```

## Flash cards

```quarry-flash
- id: electrical-engineering/analog-electronics-and-power/diodes-leds-and-rectifiers/flash/a-red-led-with-v-f
  q: A red LED with V_{F} = 1.8 V is to run at 5 mA from 3.3 V. Which resistor?
  a: "300 Ω, because 3.3 − 1.8 = 1.5 V and 1.5 ÷ 0.005 = 300."
- id: electrical-engineering/analog-electronics-and-power/diodes-leds-and-rectifiers/flash/you-guessed-that-a-silicon-diode
  q: You guessed that a silicon diode conducts, and its current came out negative. What next?
  a: The guess was wrong. Draw the diode as a gap, solve again, and check that it has less than 0.7 V forward.
- id: electrical-engineering/analog-electronics-and-power/diodes-leds-and-rectifiers/flash/how-many-diodes-does-the-current
  q: How many diodes does the current pass in a bridge rectifier, and what does that cost?
  a: Two in each half of the cycle, so about 1.4 V with silicon.
```
