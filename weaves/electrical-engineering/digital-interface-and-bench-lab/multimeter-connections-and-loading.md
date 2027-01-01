---
id: "86e883ba-7472-5b3f-944d-93cd432a09bc"
slug: multimeter-connections-and-loading
title: Multimeter connections and loading
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/digital-interface-and-bench-lab/multimeter-connections-and-loading
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Multimeter connections and loading

## In plain words

Press a gauge onto a tire and a little air escapes, so the gauge changes the pressure it is there to read. A multimeter does the same to a circuit. Once its probes touch, it is one more part of the circuit. To read a voltage it goes across two points, beside the circuit, and it should take almost no current. So its resistance is very high, often 10 MΩ. To read a current it goes into the path, so that the current runs through it, and it should be almost a plain wire. To read a resistance it sends out a small current of its own, so the circuit must be off. The change that a meter makes is called **loading**.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - To measure
  - The meter goes
  - Power
  rows:
  - - voltage
    - across
    - "on"
  - - current
    - in the path
    - "on"
  - - resistance
    - across the part
    - "off"
  focus:
  - 3
caption: Three quantities, three ways to connect. Only resistance is measured with the power off.
```

![Values compared in marked rows](./assets/diagrams/multimeter-connections-and-loading-picture-1.svg)

## Why it works

Seen from the two probes, a linear circuit is a voltage V_{Th} behind a resistance R_{Th}. A voltmeter of resistance R_{m} makes a divider with R_{Th}, so it shows a little less than V_{Th}. An ammeter has the opposite trouble. It adds its own small resistance R_{A} to the path, so the current drops a little. The same small resistance is why an ammeter must never go across a supply. There, it would be the only thing in the path, and nothing but the supply's own limit would hold the current back.

## The rule

Voltage: across, power on, and the meter shows V_{m} = V_{Th} · [[R_{m}|R_{Th} + R_{m}]]. Current: in the path, power on, and the meter shows I_{m} = I · [[R|R + R_{A}]], where R is the resistance of the path without the meter, fed by a steady voltage. Resistance: across the part, power off, with at least one end of the part free. The loading error of a voltmeter is 0.1% or less when R_{m} is at least 1,000 times R_{Th}.

## How to do it

1. Work only on circuits at 24 V DC or less. This lesson is not for wall outlets or anything wired to them.
2. Before you touch the circuit, set the dial and look at the jacks. The black lead goes into COM. The red lead goes into the volts jack for voltage and resistance, and into a current jack only for current.
3. Voltage: touch the two points. Read across each part, or from 0 V to each node.
4. Current: switch off, open the path at one point, and let the meter bridge the gap. Start on the largest range. Switch on and read, switch off, and put the red lead back into the volts jack at once.
5. Resistance: switch off, let capacitors empty through a resistor, lift one end of the part, and measure across it.
6. Compare R_{m} with R_{Th}. If R_{m} is less than about 100 times larger, work out the true voltage: V_{Th} = V_{m} · [[R_{Th} + R_{m}|R_{m}]].

## Worked example

```quarry-example
id: electrical-engineering/digital-interface-and-bench-lab/multimeter-connections-and-loading/example
title: A reading that is too low
q: A battery-saving divider runs from 12 V, with 1.5 MΩ on top and 3 MΩ below. What voltage should the middle have? What does a 10 MΩ meter show between the middle and 0 V? How do you get the true value back from the reading?
steps:
- do: V_{Th} = 12 · [[3|1.5 + 3]] = 8 V.
  because: Without the meter, this is a plain voltage divider.
- do: R_{Th} = [[1.5 · 3|1.5 + 3]] = 1 MΩ.
  because: With the supply replaced by a wire, the two resistors are in parallel as seen from the middle.
- do: V_{m} = 8 · [[10|1 + 10]] ≈ 7.27 V.
  because: The meter's 10 MΩ and the 1 MΩ share the 8 V.
- do: 'Back: 7.27 · [[1 + 10|10]] ≈ 8.0 V.'
  because: Turn the divider's factor over.
a: "8 V without the meter, 7.27 V on the meter\nMultiply the reading by 1.1"
check: Put the meter into the circuit itself. 3 MΩ beside 10 MΩ makes [[30|13]] ≈ 2.308 MΩ, and 12 · [[2.308|1.5 + 2.308]] ≈ 7.27 V.
```

## The trap

Reading a voltage with the red lead still in the current jack. The meter is then nearly a plain wire across the supply. With luck its fuse opens. Without a limit, leads and batteries can get dangerously hot. Move the lead back to the volts jack each time you finish with a current.

## Other ways to see it

```quarry-ways
- label: A side road and a toll gate
  text: A voltmeter is a very narrow side road between two towns. Hardly any traffic takes it, so the main road hardly changes. An ammeter is a toll gate on the main road. Every car has to pass it, so it has to be wide open, or it causes a jam.
- label: By the size of the circuit's resistors
  text: A 10 MΩ meter hardly disturbs a circuit built from a few kilohms. In a circuit built from megohms it takes a visible share. The reading depends on R_{Th}, the resistance the meter sees when it looks back into the circuit.
  visual:
    kind: vega_lite
    params:
      spec:
        data:
          values:
          - R: "10 kΩ"
            p: 99.9
          - R: "100 kΩ"
            p: 99
          - R: "1 MΩ"
            p: 90.9
          - R: "10 MΩ"
            p: 50
        mark: bar
        encoding:
          x:
            field: R
            type: nominal
            title: Resistance of the node
            sort:
            - "10 kΩ"
            - "100 kΩ"
            - "1 MΩ"
            - "10 MΩ"
          "y":
            field: p
            type: quantitative
            title: Reading (%)
            scale:
              domain:
              - 0
              - 100
    caption: 'What a 10 MΩ meter shows, in percent of the true voltage: 99.9, 99.0, 90.9 and 50.'
```

## Common mistakes

```quarry-counter
- wrong: The meter shows 7.27 V, so the node is at 7.27 V.
  why: It is, but only while the meter is connected. The meter has changed the circuit.
  right: Without the meter the node of the worked example is at 8 V. Work out the loading before you trust a reading from a node with megohms.
- wrong: To read the voltage of a lamp, put the voltmeter in series with it.
  why: The meter's 10 MΩ then stops nearly all the current. The lamp goes dark, and the meter shows about the supply's voltage.
  right: Put the voltmeter across the lamp, and leave the loop closed.
```

## Tips

- To test for loading, connect a second meter to the same node. If the first reading drops, the first meter was loading the node too.
- Check your meter on a battery you know before you rely on a reading of 0 V. A dead meter or a broken lead can show 0 V as well.
- The volts setting needs high resistance, and the current setting needs low. Mixing up the jacks is what blows fuses.

## Reminders

```quarry-remind
- skill: Thevenin equivalent
  text: V_{Th} is the voltage with nothing connected. R_{Th} is the resistance seen from the two points with every independent source turned off.
- skill: Resistors in parallel
  text: '[[R_{1} · R_{2}|R_{1} + R_{2}]] for two of them: 3 MΩ beside 1.5 MΩ makes 1 MΩ.'
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/digital-interface-and-bench-lab/multimeter-connections-and-loading/ladder/rung-1-where-does-the-meter-go
  title: 'Rung 1: where does the meter go?'
  q: An LED and a 1 kΩ resistor are in series on a 5 V supply. Where does the meter go to read the LED's voltage, and where to read its current?
  steps:
  - do: 'Voltage: one probe at each end of the LED, with nothing disconnected.'
    because: A voltage is a difference between two points.
  - do: 'Current: open the loop anywhere, and let the meter bridge the gap.'
    because: In a series loop the current is the same at every point.
  a: Across the LED for its voltage, and in a gap in the loop for its current
  check: Take the meter away in your mind. From across the LED, it leaves the loop whole, so it was beside the circuit. From the gap, it leaves the loop open, so all of the current went through it.
- id: electrical-engineering/digital-interface-and-bench-lab/multimeter-connections-and-loading/ladder/rung-2-small-enough-to-forget
  title: 'Rung 2: small enough to forget'
  q: A light sensor acts at its two wires like 3.28 V behind 6.8 kΩ. You want that open voltage, and loading may spoil the reading by 5 mV at most. Will a 10 MΩ meter do?
  steps:
  - do: The meter loses the share [[6.8|6.8 + 10,000]] ≈ 0.00068 of V_{Th}.
    because: The part of V_{Th} across R_{Th} is what goes missing. Both resistances are in kilohms.
  - do: "0.00068 · 3.28 V ≈ 2.2 mV, so it shows about 3.278 V."
    because: Subtract the missing part.
  a: 'Yes: loading takes only about 2.2 mV off the reading'
  check: 'With the divider: 3.28 · [[10,000|10,006.8]] ≈ 3.278 V. And 10 MΩ is about 1,470 times 6.8 kΩ, past the 1,000 of the rule, so the error is below 0.1%, which is 3.28 mV here.'
- id: electrical-engineering/digital-interface-and-bench-lab/multimeter-connections-and-loading/ladder/rung-3-the-ammeter-loads-too
  title: 'Rung 3: the ammeter loads too'
  q: A 3 V battery feeds 47 Ω. On its milliampere range a meter has 3 Ω between its jacks, fuse included. What is the current without the meter, and what does the meter show?
  steps:
  - do: 'Without the meter: [[3 V|47 Ω]] ≈ 63.8 mA.'
    because: Ohm's law for the resistor alone.
  - do: 'With it: [[3 V|47 + 3 Ω]] = 60 mA.'
    because: The meter's 3 Ω is in series with the path.
  a: "63.8 mA without the meter, and 60 mA on its display"
  check: '[[47|47 + 3]] = 0.94, and 63.8 · 0.94 ≈ 60.'
- id: electrical-engineering/digital-interface-and-bench-lab/multimeter-connections-and-loading/ladder/rung-4-a-resistor-that-reads-low
  title: 'Rung 4: a resistor that reads low'
  q: With the power off, you measure a 10 kΩ resistor while it is in its circuit. The rest of the circuit joins its ends through 15 kΩ. What does the meter show, and how do you find the 10 kΩ?
  steps:
  - do: The meter shows [[10 · 15|10 + 15]] = 6 kΩ.
    because: Its test current splits between the resistor and the rest of the circuit, which are in parallel.
  - do: 'Lift one end of the resistor and measure again: 10 kΩ.'
    because: Now the test current has only one path.
  a: "6 kΩ in the circuit, and 10 kΩ with one end lifted"
  check: '[[1|10]] + [[1|15]] = [[3|30]] + [[2|30]] = [[1|6]], so the two make 6 kΩ. With one end lifted, no current can go by way of the 15 kΩ, and the 10 kΩ is left alone. A resistor that reads too low in a circuit may be fine.'
```

## Flash cards

```quarry-flash
- id: electrical-engineering/digital-interface-and-bench-lab/multimeter-connections-and-loading/flash/how-does-a-meter-go-into
  q: How does a meter go into a circuit to read a current?
  a: Into a gap in the path, so that the current runs through it.
- id: electrical-engineering/digital-interface-and-bench-lab/multimeter-connections-and-loading/flash/why-must-the-power-be-off
  q: Why must the power be off when you measure a resistance?
  a: The meter sends its own small current, and any other current spoils the reading.
- id: electrical-engineering/digital-interface-and-bench-lab/multimeter-connections-and-loading/flash/a-node-has-r-th-500
  q: A node is at 1.5 V. With a 10 MΩ meter on it, the meter shows 1.2 V. How large is R_{Th} there?
  a: "2.5 MΩ: R_{Th} takes 0.3 V and the meter 1.2 V, so R_{Th} is a quarter of 10 MΩ."
```
