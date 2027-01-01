---
id: "0ac3e338-e98b-5af4-a6ba-17e751b7471d"
slug: transistor-small-signal-gain
title: Small-signal gain of a transistor
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/analog-electronics-and-power/transistor-small-signal-gain
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Small-signal gain of a transistor

## In plain words

Open a faucet half way and nudge the handle by a hair. The flow changes in step with the nudge. A transistor amplifier works like this. A steady voltage holds the transistor half open, at its **operating point**. A small wave on top of that voltage makes the current rise and fall. A resistor in the path of the current turns those swings into swings of voltage, which can be many times larger than the wave that went in. For a nudge that is small enough, the transistor's curve is as good as a straight line. Its slope, the extra current for each extra volt at the input, is called the **transconductance**, g_{m}. The gain for such small waves is the **small-signal gain**.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Drain voltage against gate voltage
    data:
      values:
      - g: 0
        d: 9
      - g: 1.2
        d: 9
      - g: 1.4
        d: 8.75
      - g: 1.6
        d: 8
      - g: 1.8
        d: 6.75
      - g: 1.9
        d: 5.94
      - g: 2
        d: 5
      - g: 2.1
        d: 3.94
      - g: 2.2
        d: 2.75
      - g: 2.3
        d: 1.44
    mark:
      type: line
    encoding:
      x:
        field: g
        type: quantitative
        title: Gate voltage (V)
      "y":
        field: d
        type: quantitative
        title: Drain voltage (V)
caption: The worked example. The operating point is at 2 V on the gate and 5 V on the drain, where the curve falls about 10 V for each volt. Below 1.2 V the MOSFET is off.
```

![Drain voltage against gate voltage. Drain voltage (V) by Gate voltage (V). From 9 at 0 level to 9 at 1.2 and down to 1.44 at 2.3.](./assets/diagrams/transistor-small-signal-gain-picture-1.svg)

## Why it works

The drain sits at V_{D} = V_{DD} − I_{D}R_{D}. If the gate rises by a small v, the current rises by g_{m}v, and the drain falls by g_{m}R_{D}v. The slope g_{m} is a derivative. For a MOSFET, I_{D} = [[k|2]](V_{GS} − V_{th})² has the slope k(V_{GS} − V_{th}). For a BJT, the collector current grows as e^{u} with u = [[V_{BE}|V_{T}]]. The slope of such a curve is its own height divided by V_{T}, so g_{m} = [[I_{C}|V_{T}]].

## The rule

With the source (or emitter) at ground for the wave, the small-signal gain is A_{v} = −g_{m}R, where R is all the resistance that the wave meets at the output: R_{D} in parallel with the load. (The transistor's own output resistance is left out, because it is usually much larger.) MOSFET in its saturation region: g_{m} = k(V_{GS} − V_{th}). BJT in its active region: g_{m} = [[I_{C}|V_{T}]], with V_{T} ≈ 26 mV at room temperature, and the wave meets the resistance [[β|g_{m}]] at the base. With a resistor R_{S} between source and ground that the wave passes too, A_{v} = −[[g_{m}R|1 + g_{m}R_{S}]]. The wave must be small: for a MOSFET, far below V_{GS} − V_{th}. For a BJT, it should be a few millivolts.

## How to do it

1. Set the wave to 0 and find the operating point: the steady current, then the steady output voltage.
2. Check that the transistor conducts, and the region. A MOSFET needs V_{GS} above V_{th}, and V_{DS} ≥ V_{GS} − V_{th}. A BJT needs about 0.7 V from base to emitter, and its collector above its base, so with the emitter at ground V_{CE} has to be above about 0.7 V.
3. Find g_{m} from the steady current or voltage.
4. Put every resistor that joins the output to a steady voltage in parallel. That is R.
5. The gain is −g_{m}R, or −[[g_{m}R|1 + g_{m}R_{S}]] with a resistor R_{S} that the wave passes. Check that the output has room to swing up and down.

## Worked example

```quarry-example
id: electrical-engineering/analog-electronics-and-power/transistor-small-signal-gain/example
title: One MOSFET, one resistor
q: A MOSFET has k = 5 mA/V² and V_{th} = 1.2 V. Its gate is held at 2 V, its source is at ground, and 2.5 kΩ joins its drain to a 9 V supply. Find the operating point and the small-signal gain. What does a wave with a peak of 10 mV on the gate make of the drain voltage?
steps:
- do: V_{GS} − V_{th} = 0.8 V, so I_{D} = [[5|2]] · 0.8² = 1.6 mA.
  because: Guess the saturation region and use its law.
- do: V_{D} = 9 − 1.6 · 2.5 = 5 V.
  because: The resistor drops 4 V. And 5 V is more than 0.8 V, so the guess holds.
- do: g_{m} = 5 · 0.8 = 4 mA for each volt, written 4 mS.
  because: It is k times (V_{GS} − V_{th}), the slope of the law at this point.
- do: A_{v} = −4 · 2.5 = −10.
  because: Milliamperes for each volt times kilohms give a plain number.
- do: The drain moves between about 4.9 V and 5.1 V, highest when the gate is lowest.
  because: "10 times 10 mV is 0.1 V, and the minus sign turns the wave over."
a: "1.6 mA and 5 V, a gain of −10, and a wave with a peak of about 0.1 V around 5 V"
check: 'Use the full law with the gate at 2.01 V: I_{D} = 2.5 · 0.81² = 1.64025 mA, and V_{D} = 9 − 4.1006 = 4.8994 V. That is 0.1006 V lower, against 0.1 V by the slope.'
```

## The trap

Dividing the steady voltages to get the gain. In the worked example the drain is at 5 V and the gate at 2 V, but the gain is −10, not 2.5. Small-signal gain compares changes: how far the output moves for a small move of the input.

## Other ways to see it

```quarry-ways
- label: Three steps for a small wave
  text: Follow the wave of the worked example. The slope of the transistor turns volts into milliamperes, and the resistor turns milliamperes back into volts. The output falls when the current rises, which gives the minus sign.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Gate rises
        - "0.01 V"
      - - Current rises
        - "0.04 mA"
      - - Drain falls
        - "0.1 V"
    caption: "0.01 V times 4 mS is 0.04 mA, and 0.04 mA times 2.5 kΩ is 0.1 V: a gain of −10."
- label: On a hillside
  text: The curve in the picture is a hillside. At the operating point it falls 10 V for each volt to the right. Take a tiny step to the right, and you come down by about 10 times that step. Take a large step, and the hill has bent under you, so the wave that comes out has a changed shape.
```

## Common mistakes

```quarry-counter
- wrong: A larger R_{D} always gives a larger gain.
  why: The steady current uses up the supply. With 5.5 kΩ, the 1.6 mA of the worked example would drop 8.8 V and leave 0.2 V at the drain, below the 0.8 V that the saturation region needs.
  right: R_{D} can grow only while the operating point keeps room to swing.
- wrong: A gain of −10 makes the signal smaller.
  why: The minus sign says that the wave is upside down. The size of the gain is 10.
  right: "10 mV in gives 100 mV out, lowest when the input is highest."
```

## Tips

- At one steady current of 1 mA, a BJT has g_{m} ≈ 38 mS, far more than most small MOSFETs.
- To give the wave the most room, put the operating point near the middle of the range that the output can cover.
- For the wave, a steady supply counts as ground. A capacitor counts as a wire when its reactance is small beside the resistances around it.

## Reminders

```quarry-remind
- skill: MOSFET and BJT switches and gain
  text: Part way open, a MOSFET follows I_{D} = [[k|2]](V_{GS} − V_{th})², and a BJT follows I_{C} = β · I_{B}.
- skill: Small changes along a curve
  text: For a small step, change in output ≈ slope · step.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/analog-electronics-and-power/transistor-small-signal-gain/ladder/rung-1-the-slope-of-a-bjt
  title: 'Rung 1: the slope of a BJT'
  q: A BJT with β = 150 has a steady collector current of 1.3 mA, and 2.4 kΩ joins its collector to a 9 V supply. Its emitter is at ground. Take V_{T} = 26 mV. Find the gain, and the resistance that the wave meets at the base.
  steps:
  - do: g_{m} = [[1.3 mA|26 mV]] = 0.05 A for each volt, or 50 mS.
    because: For a BJT, the slope is the steady current divided by V_{T}.
  - do: A_{v} = −50 · 2.4 = −120.
    because: Millisiemens times kilohms give a plain number.
  - do: 'At the base: [[150|50]] = 3 kΩ.'
    because: It is β divided by g_{m}.
  a: A gain of −120, and 3 kΩ at the base
  check: "1 mV at the base makes 1 mV ÷ 3 kΩ = [[1|3]] μA of base current. Times 150, that is 50 μA, and 50 μA in 2.4 kΩ makes 0.12 V. The collector rests at 9 − 1.3 · 2.4 = 5.88 V, well above the base, so the rule may be used."
- id: electrical-engineering/analog-electronics-and-power/transistor-small-signal-gain/ladder/rung-2-join-a-load
  title: 'Rung 2: join a load'
  q: The amplifier of the worked example, with g_{m} = 4 mS and 2.5 kΩ at its drain, feeds a 10 kΩ load through a large capacitor that passes the wave and blocks the steady voltage. What is the gain now?
  steps:
  - do: R = [[2.5 · 10|2.5 + 10]] = 2 kΩ.
    because: For the wave, the supply is a fixed voltage like ground, so R_{D} and the load are in parallel.
  - do: A_{v} = −4 · 2 = −8.
    because: The steady current has not changed, so g_{m} is the same.
  a: −8
  check: 'By a divider: the bare amplifier acts like a gain of −10 with 2.5 kΩ in series, and −10 · [[10|12.5]] = −8.'
- id: electrical-engineering/analog-electronics-and-power/transistor-small-signal-gain/ladder/rung-3-an-operating-point-that-wanders
  title: 'Rung 3: an operating point that wanders'
  q: A BJT has its emitter at ground, and its base sits 0.7 V higher. 830 kΩ joins its base to a 9 V supply, and 3 kΩ joins its collector to the same supply. Find V_{CE} for β = 120, and again for β = 240.
  steps:
  - do: I_{B} = [[9 − 0.7|830]] = 0.01 mA.
    because: The base sits 0.7 V above ground, and the resistor has the rest.
  - do: 'β = 120: I_{C} = 1.2 mA, and V_{CE} = 9 − 1.2 · 3 = 5.4 V.'
    because: I_{C} = β · I_{B}, and the collector resistor drops 3.6 V.
  - do: 'β = 240: I_{C} = 2.4 mA, and V_{CE} = 9 − 2.4 · 3 = 1.8 V.'
    because: Twice the β makes twice the drop.
  a: "5.4 V for β = 120, and 1.8 V for β = 240"
  check: At 5.4 V the 3 kΩ carries 3.6 ÷ 3 = 1.2 mA, which is 120 · 0.01. At 1.8 V it carries 7.2 ÷ 3 = 2.4 mA, which is 240 · 0.01. Two parts with one type number can differ that much, so good circuits do not let β set the operating point.
- id: electrical-engineering/analog-electronics-and-power/transistor-small-signal-gain/ladder/rung-4-a-steadier-gain
  title: 'Rung 4: a steadier gain'
  q: A stage has g_{m} = 4 mS, R = 2.5 kΩ, and R_{S} = 0.75 kΩ between source and ground. Find its gain. By how much does the gain change if g_{m} grows to 5 mS? Compare with R_{S} = 0.
  steps:
  - do: A_{v} = −[[4 · 2.5|1 + 4 · 0.75]] = −[[10|4]] = −2.5.
    because: Part of the wave is used up across R_{S}.
  - do: 'With 5 mS: −[[12.5|1 + 3.75]] ≈ −2.63.'
    because: Both the top and the bottom grow with g_{m}.
  - do: 'Without R_{S}: −10 becomes −12.5.'
    because: Then the gain is −g_{m}R, in step with g_{m}.
  a: −2.5, which grows by about 5% in size, against 25% without R_{S}
  check: 'Move the gate by 1 mV. With 4 mS, [[4|4]] = 1 μA flows more: 0.75 mV of the move is used up across R_{S}, and 0.25 mV is left, which times 4 mS is 1 μA again. In 2.5 kΩ it makes 2.5 mV. With 5 mS it is [[5|4.75]] ≈ 1.053 μA and 2.63 mV. And 2.63 ÷ 2.5 ≈ 1.05.'
```

## Flash cards

```quarry-flash
- id: electrical-engineering/analog-electronics-and-power/transistor-small-signal-gain/flash/a-stage-has-g-m
  q: A stage has its source at ground for the wave, g_{m} = 6 mS, and 1.5 kΩ at its output. What is its small-signal gain?
  a: −9, because 6 · 1.5 = 9 and the output falls when the input rises.
- id: electrical-engineering/analog-electronics-and-power/transistor-small-signal-gain/flash/what-is-g-m-of-a
  q: What is g_{m} of a BJT with a steady collector current of 0.52 mA, at V_{T} = 26 mV?
  a: "20 mS, because 0.52 mA ÷ 26 mV = 0.02 A for each volt."
- id: electrical-engineering/analog-electronics-and-power/transistor-small-signal-gain/flash/why-must-the-wave-be-small
  q: Why must the wave be small in a small-signal calculation?
  a: The transistor's curve is bent, and only a short piece of it is as good as a straight line.
```
