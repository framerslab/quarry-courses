---
id: "7b58272a-a821-565d-b533-d5a5f6dc4029"
slug: emf-and-internal-resistance
title: Batteries, emf and internal resistance
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/dc-circuits-and-rc-transients/emf-and-internal-resistance
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Batteries, emf and internal resistance

## In plain words

A battery is a pump for charge. Chemistry inside it lifts each coulomb from the low terminal to the high one and gives it a fixed amount of energy on the way. That energy per coulomb is the battery's **emf**, said letter by letter and measured in volts. The materials inside the battery also resist the current, and this is its **internal resistance** r. So a real battery acts like a perfect pump with a small resistor built in. When a large current runs, more of each coulomb's energy is lost inside, and less is left at the terminals. That is why a car's headlights dim while the starter motor turns.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: 'Terminal voltage: emf 6.0 V, r = 0.80 Ω'
    data:
      values:
      - i: 0
        v: 6
      - i: 1.2
        v: 5.04
      - i: 2.5
        v: 4
      - i: 5
        v: 2
      - i: 7.5
        v: 0
    encoding:
      x:
        field: i
        type: quantitative
        title: Current (A)
      "y":
        field: v
        type: quantitative
        title: Terminal voltage (V)
    layer:
    - mark: line
    - mark: point
    - mark: text
      data:
        values:
        - i: 2.5
          v: 4
          label: "2.5 A, 4.0 V"
      encoding:
        text:
          field: label
caption: A battery with an emf of 6.0 V and 0.80 Ω inside. It holds 6.0 V with no current and 4.0 V at 2.5 A. It loses 0.80 V for each extra ampere, and at 7.5 A nothing is left.
```

![Terminal voltage: emf 6.0 V, r = 0.80 Ω. Terminal voltage (V) by Current (A). 6 at 0, 5.04 at 1.2, 4 at 2.5, 2 at 5 and 0 at 7.5. Marked: 2.5 A, 4.0 V.](./assets/diagrams/emf-and-internal-resistance-picture-1.svg)

## Why it works

Use the loop rule. Start at the low terminal and walk through the battery. The emf lifts you, and the internal resistance takes I r back, so at the high terminal you stand emf − I r above the start. A voltmeter reads that difference. Walk on through the load and you drop the rest: emf − I r − I R = 0, which gives the current. With nothing connected I = 0, and the meter reads the whole emf. A charger pushes the current through the battery the other way. You then walk against the current inside it, so I r is added instead of taken off.

## The rule

A battery feeding a load R gives the current I = [[emf|R + r]]. Here emf and r count as fixed numbers, although in a real battery both change as it runs down. The **terminal voltage** is V = emf − I r while the battery supplies current. While it is being charged, V = emf + I r. The power I · emf that the chemistry supplies goes into the load as I² R and into heat inside the battery as I² r.

## How to do it

1. Draw the battery as two parts in series: an ideal emf and a resistor r.
2. Find the current: I = [[emf|R + r]], where R is the resistance of the whole load.
3. Find the terminal voltage: V = emf − I r. It has to equal I R.
4. To measure r, read V at two currents. r is the fall in volts divided by the rise in amperes, and emf = V + I r at either reading.
5. For a battery on a charger, add I r instead of taking it off.
6. Check the power. For a battery that supplies current, I · emf = I² R + I² r. For a battery on a charger, I V = I · emf + I² r.

## Worked example

```quarry-example
id: physics-2/dc-circuits-and-rc-transients/emf-and-internal-resistance/example
title: A lantern and its battery
q: A lantern battery has an emf of 6.0 V and an internal resistance of 0.80 Ω. The bulb has 4.2 Ω. Find the current, the terminal voltage, the power of the bulb and the power lost inside the battery.
steps:
- do: I = [[emf|R + r]] = [[6.0|4.2 + 0.80]] = [[6.0|5.0]] = 1.2 A.
  because: One path, so the bulb and the internal resistance are in series.
- do: V = emf − I r = 6.0 − 1.2 · 0.80 = 6.0 − 0.96 = 5.04 V, about 5.0 V.
  because: "0.96 V is lost before the charge leaves the battery."
- do: 'Bulb: I² R = 1.44 · 4.2 = 6.05 W, about 6.0 W.'
  because: The current and the bulb's resistance are known.
- do: 'Inside the battery: I² r = 1.44 · 0.80 = 1.15 W, about 1.2 W.'
  because: The same current heats the internal resistance.
a: |-
  I = 1.2 A
  Terminal voltage ≈ 5.0 V
  Bulb ≈ 6.0 W
  Lost inside ≈ 1.2 W
check: The chemistry supplies I · emf = 1.2 · 6.0 = 7.2 W, and 6.05 + 1.15 = 7.2 W. The bulb's own voltage is I R = 1.2 · 4.2 = 5.04 V, the same as the terminal voltage.
```

## The trap

Putting the battery's whole emf across the load. The load gets emf − I r, and the loss grows with the current. A worn battery can read almost its full voltage on a meter, which takes hardly any current, and then sag as soon as a motor starts. Read the voltage while the battery is working.

## Other ways to see it

```quarry-ways
- label: As a voltage divider
  text: The load R and the internal resistance r are two resistors in series that share the emf, so the load gets the share [[R|R + r]]. The bulb of 4.2 Ω gets [[4.2|5.0]] = 84% of 6.0 V, which is 5.04 V. The larger the load's resistance beside r, the closer its share is to all of it.
- label: As a line that slopes down
  text: Plot the terminal voltage against the current. The line starts at the emf, where no current runs, and falls by r volts for each ampere. For the lantern battery it reaches 0 V at [[6.0|0.80]] = 7.5 A. That is the current when a bare wire joins the terminals. All of the power then heats the battery itself, so a short circuit is dangerous.
```

## Common mistakes

```quarry-counter
- wrong: The emf is a force, because the letters stand for electromotive force.
  why: The name is old. A force is measured in newtons, and an emf is measured in joules for each coulomb.
  right: 'An emf is an energy per charge: 1 V is 1 J/C.'
- wrong: Two batteries both read 9.0 V on a meter, so they will run a motor equally well.
  why: The meter takes almost no current, so it shows the emf and hides r.
  right: With r = 1 Ω and r = 10 Ω, a load that draws 0.50 A gets 8.5 V from the first and 4.0 V from the second.
```

## Tips

- Below or above? Giving current, the terminals sit below the emf. Taking current, they sit above it.
- When R is 100 times r, about 1% of the emf is lost inside, and you can leave r out.

## Reminders

```quarry-remind
- skill: Resistors and Kirchhoff's rules
  text: 'Resistors on one path carry the same current and add: 4.2 Ω + 0.80 Ω = 5.0 Ω.'
```

## Practice ladder

```quarry-ladder
- id: physics-2/dc-circuits-and-rc-transients/emf-and-internal-resistance/ladder/rung-1-the-meter-before-and-after
  title: 'Rung 1: the meter before and after'
  q: A battery has an emf of 9.0 V and an internal resistance of 1.5 Ω. What does a voltmeter across it read with nothing else connected, and what does it read while the battery gives 0.40 A?
  steps:
  - do: 'Nothing connected: I = 0, so V = 9.0 V.'
    because: A voltmeter takes almost no current, so nothing is lost inside.
  - do: 'At 0.40 A: V = 9.0 − 0.40 · 1.5 = 9.0 − 0.60 = 8.4 V.'
    because: The battery supplies current, so take I r off.
  a: "9.0 V, then 8.4 V"
  check: With nothing connected the loss inside is 0 · 1.5 = 0 V, which leaves 9.0 V. At 0.40 A the load is [[8.4|0.40]] = 21 Ω, and [[9.0|21 + 1.5]] = [[9.0|22.5]] = 0.40 A.
- id: physics-2/dc-circuits-and-rc-transients/emf-and-internal-resistance/ladder/rung-2-two-readings
  title: 'Rung 2: two readings'
  q: A drill's battery pack reads 19.4 V while it gives 2.0 A and 18.2 V while it gives 8.0 A. Find its internal resistance and its emf.
  steps:
  - do: r = [[19.4 − 18.2|8.0 − 2.0]] = [[1.2|6.0]] = 0.20 Ω.
    because: The emf is the same in both readings, so the extra 6.0 A caused the whole fall of 1.2 V.
  - do: emf = V + I r = 19.4 + 2.0 · 0.20 = 19.8 V.
    because: Add back what was lost inside.
  a: |-
    r = 0.20 Ω
    emf = 19.8 V
  check: 'The second reading: 19.8 − 8.0 · 0.20 = 18.2 V.'
- id: physics-2/dc-circuits-and-rc-transients/emf-and-internal-resistance/ladder/rung-3-on-the-charger
  title: 'Rung 3: on the charger'
  q: A car battery has an emf of 12.6 V and an internal resistance of 0.040 Ω. A charger pushes 15 A into it. What voltage must the charger hold across the terminals, and how is its power divided?
  steps:
  - do: V = emf + I r = 12.6 + 15 · 0.040 = 12.6 + 0.60 = 13.2 V.
    because: The current runs in backward, so the internal resistance adds to the voltage.
  - do: The charger delivers I V = 15 · 13.2 = 198 W.
    because: Power is current times the voltage across the part.
  - do: 'Stored by the chemistry: 15 · 12.6 = 189 W. Heat inside: 15² · 0.040 = 9.0 W.'
    because: Each coulomb is pushed up through the emf, and the rest of its energy heats r.
  a: "13.2 V\n189 W is stored and 9.0 W becomes heat"
  check: "189 + 9.0 = 198 W, and 198 W ÷ 15 A = 13.2 V."
- id: physics-2/dc-circuits-and-rc-transients/emf-and-internal-resistance/ladder/rung-4-the-load-that-gets-the-most
  title: 'Rung 4: the load that gets the most'
  q: A source has an emf of 3.0 V and an internal resistance of 0.50 Ω. Find the power it gives to loads of 0.25 Ω, 0.50 Ω and 1.0 Ω. Then show which load takes the most power of all.
  steps:
  - do: "0.25 Ω: I = [[3.0|0.75]] = 4.0 A and P = 4.0² · 0.25 = 4.0 W."
    because: The current comes from the emf and both resistances, and the load's power is I² R.
  - do: "0.50 Ω: I = 3.0 A and P = 4.5 W. 1.0 Ω: I = 2.0 A and P = 4.0 W."
    because: The same two steps for the other loads.
  - do: In general P = [[emf² R|(R + r)²]], and [[dP|dR]] = [[emf² (r − R)|(R + r)³]].
    because: The slope of P against R tells you where P peaks. The quotient rule gives [[emf² ((R + r)² − 2 R (R + r))|(R + r)^{4}]], and one factor R + r cancels.
  - do: The slope is 0 at R = r, positive for a smaller R and negative for a larger one. So the peak is at R = 0.50 Ω.
    because: P climbs up to R = r and falls after it.
  a: "4.0 W, 4.5 W and 4.0 W\nThe most power goes to the load with R = r = 0.50 Ω"
  check: 'By the general formula: 9.0 · 0.25 ÷ 0.75² = 4.0 W, [[emf²|4 r]] = [[9.0|2.0]] = 4.5 W at R = r, and 9.0 · 1.0 ÷ 1.5² = 4.0 W. The load with the most power is not the thrifty one: at 0.50 Ω half of the source''s power is lost inside, and at 1.0 Ω a third.'
```

## Flash cards

```quarry-flash
- id: physics-2/dc-circuits-and-rc-transients/emf-and-internal-resistance/flash/what-does-the-emf-of-a
  q: What does the emf of a battery measure?
  a: The energy its chemistry gives to each coulomb, in volts.
- id: physics-2/dc-circuits-and-rc-transients/emf-and-internal-resistance/flash/when-is-a-batterys-terminal-voltage
  q: When is a battery's terminal voltage higher than its emf?
  a: 'While it is being charged: V = emf + I r.'
- id: physics-2/dc-circuits-and-rc-transients/emf-and-internal-resistance/flash/a-battery-of-12-v-and
  q: A battery of 12 V and 0.50 Ω gives 4.0 A. What is its terminal voltage?
  a: "10 V, because 12 − 4.0 · 0.50 = 10."
```
