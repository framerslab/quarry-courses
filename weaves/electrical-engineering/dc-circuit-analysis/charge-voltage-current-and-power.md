---
id: e1ccc129-73f8-57da-96b3-dd56bde1832b
slug: charge-voltage-current-and-power
title: Charge, voltage, current, and power
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/dc-circuit-analysis/charge-voltage-current-and-power
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Charge, voltage, current, and power

## In plain words

A battery drives charge around a closed loop of wire, and energy goes from the battery to whatever the loop feeds. Four quantities describe this. **Charge**, q, is the property of the particles that electricity moves, counted in coulombs (C). **Current**, I, is the charge that passes a point each second; one ampere (A) is one coulomb a second. **Voltage**, V, is the energy each coulomb gives up between two points, or gains in a battery; one volt is one joule for each coulomb. **Power**, P, is the energy given up each second, in watts (W). Think of a water wheel. The liters a second are the current and the height of the fall is the voltage. Only the two together say how hard the wheel can work.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - t: 0
        q: 0
      - t: 30
        q: 9
      - t: 60
        q: 18
      - t: 90
        q: 27
    encoding:
      x:
        field: t
        type: quantitative
        title: Time (s)
      "y":
        field: q
        type: quantitative
        title: Charge (C)
    layer:
    - mark: line
    - mark: point
caption: 'The charge through the bicycle light: 27 C in 90 s. The line climbs 0.3 C each second, so the current is 0.3 A.'
```

![Charge (C) by Time (s). 0 at 0, 9 at 30, 18 at 60 and 27 at 90.](./assets/diagrams/charge-voltage-current-and-power-picture-1.svg)

## Why it works

Multiply the units and the power formula appears. Voltage is joules for each coulomb, and current is coulombs for each second, so V · I has the units [[J|C]] · [[C|s]] = [[J|s]], and a joule each second is a watt. The direction of a current is a convention: it is the way positive charge would move. You may draw its arrow either way, and a minus sign then says that the current runs against the arrow. In a metal wire the particles that move are electrons. They are negative and drift against the current. Negative charge moving left and positive charge moving right change the two ends of a wire in the same way, so the convention costs nothing.

## The rule

For a steady flow, I = [[q|t]] and V = [[E|q]], where q is the charge that passes in the time t and E is the energy that charge gives up between the two points. Then P = [[E|t]] = V · I. When the flow changes, the current at one instant is the derivative of the charge, i(t) = [[dq|dt]], which is the slope of the graph of q against t.

## How to do it

1. Write down what is given with its unit: charge in C, time in s, energy in J, current in A, voltage in V.
2. Turn prefixes and minutes into base units: 250 mA = 0.25 A and 2 min = 120 s.
3. Choose the relation that holds the unknown: I = [[q|t]], V = [[E|q]], P = V · I or P = [[E|t]].
4. For a current at one instant, when the charge is given as a formula in t, differentiate first, then put in the time.
5. Carry the units through. They must come out as the unit of the quantity you want.

## Worked example

```quarry-example
id: electrical-engineering/dc-circuit-analysis/charge-voltage-current-and-power/example
title: A bicycle light
q: A bicycle light runs from a 4.8 V battery pack. In 90 s a charge of 27 C passes through the light. Find the current, the power, and the energy the light takes in those 90 s.
steps:
- do: 'Current: I = [[27 C|90 s]] = 0.3 A.'
  because: Current is the charge that passes each second.
- do: 'Power: P = V · I = 4.8 V · 0.3 A = 1.44 W.'
  because: Each coulomb gives up 4.8 J, and 0.3 C passes each second.
- do: 'Energy: E = P · t = 1.44 W · 90 s = 129.6 J.'
  because: A watt is a joule each second, so multiply by the seconds.
a: "0.3 A, 1.44 W and 129.6 J"
check: 'Go from the charge straight to the energy: 27 C, each giving up 4.8 J, make 27 · 4.8 = 129.6 J. And 0.3 A for 90 s is 27 C, and 1.44 J a second for 90 s is 129.6 J.'
```

## The trap

Speaking of voltage as something that flows. Current passes through a part, and voltage is measured between its two ends. A 12 V battery on a shelf has 12 V between its terminals and no current, so it delivers no power until a loop is closed.

## Other ways to see it

```quarry-ways
- label: One second at a time
  text: A 12 V supply gives each coulomb 12 J to spend. At 2 A, two coulombs pass each second. So the load receives 2 lots of 12 J each second, which is 24 W.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Voltage
        - "12 J each C"
      - - Current
        - "2 C each s"
      - - Power
        - "12 × 2 = 24 W"
    caption: 'Joules for each coulomb, times coulombs each second, gives joules each second: 24 W.'
- label: The steepness of a graph
  text: Plot the charge that has passed against the time. A steady current draws a straight line, and the current is how steeply it climbs. If the line bends, the current is changing, and its steepness at one moment is the current at that moment.
```

## Common mistakes

```quarry-counter
- wrong: The battery with the higher voltage always delivers the greater power.
  why: Power is V · I, so the current counts as much as the voltage.
  right: A 9 V battery giving 20 mA delivers 0.18 W, and a 3 V battery giving 200 mA delivers 0.6 W.
- wrong: A lamp uses up some of the charge, so less current comes back to the battery.
  why: The charge passes through the lamp and gives up energy there. None of it is lost.
  right: In a single loop the current is the same at every point. What the lamp takes is energy.
```

## Tips

- Volts are joules for each coulomb, amperes are coulombs for each second, and watts are joules for each second.
- Volts times milliamperes gives milliwatts: 5 V · 20 mA = 100 mW.
- Say voltage across and current through. The two small words keep the ideas apart.

## Reminders

```quarry-remind
- skill: Prefixes
  text: 'Milli (m) means one thousandth and kilo (k) means one thousand: 35 mA = 0.035 A.'
- skill: Derivative of a power
  text: 'The derivative of at is a, and the derivative of bt² is 2bt: for 0.6t + 0.15t² it is 0.6 + 0.3t.'
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/dc-circuit-analysis/charge-voltage-current-and-power/ladder/rung-1-charge-from-a-current
  title: 'Rung 1: charge from a current'
  q: A weather sensor draws a steady 35 mA for 4 minutes. How much charge passes through it?
  steps:
  - do: "35 mA = 0.035 A and 4 min = 240 s."
    because: An ampere is a coulomb each second, so the time must be in seconds.
  - do: q = I · t = 0.035 · 240 = 8.4 C.
    because: I = [[q|t]], so multiply both sides by t.
  a: "8.4 C"
  check: '[[8.4 C|240 s]] = 0.035 A, which is 35 mA.'
- id: electrical-engineering/dc-circuit-analysis/charge-voltage-current-and-power/ladder/rung-2-voltage-from-energy
  title: 'Rung 2: voltage from energy'
  q: While 2.5 C passes through a small heating pad, 45 J of electrical energy turns into heat. What is the voltage across the pad?
  steps:
  - do: V = [[E|q]] = [[45 J|2.5 C]].
    because: Voltage is the energy given up by each coulomb.
  - do: V = 18 V.
    because: "45 ÷ 2.5 = 18, and a joule for each coulomb is a volt."
  a: "18 V"
  check: "2.5 coulombs giving up 18 J each make 45 J."
- id: electrical-engineering/dc-circuit-analysis/charge-voltage-current-and-power/ladder/rung-3-the-label-on-a-cell
  title: 'Rung 3: the label on a cell'
  q: A rechargeable cell is labeled 1.2 V and 1,900 mAh. A milliampere-hour (mAh) is the charge that 1 mA carries in one hour. How much charge does the label promise, and how much energy is that if the voltage stays at 1.2 V?
  steps:
  - do: q = 1.9 A · 3,600 s = 6,840 C.
    because: "1,900 mA is 1.9 A, and an hour is 3,600 s."
  - do: E = V · q = 1.2 V · 6,840 C = 8,208 J.
    because: Each coulomb gives up 1.2 J.
  a: "6,840 C and 8,208 J"
  check: At 1.9 A the power is 1.2 · 1.9 = 2.28 W, and 2.28 J each second for 3,600 s is 8,208 J.
- id: electrical-engineering/dc-circuit-analysis/charge-voltage-current-and-power/ladder/rung-4-a-current-that-grows
  title: 'Rung 4: a current that grows'
  q: A dimmer turns a lamp up slowly. The charge that has passed through the lamp is q(t) = 0.6t + 0.15t² coulombs, with t in seconds from the start. Find the current at t = 4 s, and the average current over the first 4 s.
  steps:
  - do: i(t) = [[dq|dt]] = 0.6 + 0.3t.
    because: The current at an instant is the derivative of the charge.
  - do: i(4) = 0.6 + 1.2 = 1.8 A.
    because: Put t = 4 into the derivative, not into q.
  - do: 'Average: [[q(4)|4]] = [[2.4 + 2.4|4]] = 1.2 A.'
    because: The average is all the charge divided by all the time.
  a: "1.8 A at t = 4 s; 1.2 A on average"
  check: 'The current climbs in a straight line from 0.6 A to 1.8 A, so its average is halfway between them: 1.2 A.'
```

## Flash cards

```quarry-flash
- id: electrical-engineering/dc-circuit-analysis/charge-voltage-current-and-power/flash/what-does-one-ampere-mean
  q: What does one ampere mean?
  a: One coulomb of charge passing a point each second.
- id: electrical-engineering/dc-circuit-analysis/charge-voltage-current-and-power/flash/what-does-one-volt-mean
  q: What does one volt mean?
  a: One joule of energy for each coulomb that goes from one point to the other.
- id: electrical-engineering/dc-circuit-analysis/charge-voltage-current-and-power/flash/a-load-takes-0-4-a
  q: A load takes 0.4 A at 15 V. What power is that?
  a: "6 W, because 15 · 0.4 = 6."
```
