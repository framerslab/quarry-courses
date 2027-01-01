---
id: "8150975d-bcc8-539e-9238-31fc81de18a1"
slug: rc-circuits-with-several-resistors
title: RC circuits with several resistors
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/dc-circuits-and-rc-transients/rc-circuits-with-several-resistors
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# RC circuits with several resistors

## In plain words

Think of a parking lot beside a road. While the lot is empty every car can turn in, and once it is full all the traffic drives past. A capacitor in a larger circuit is such a lot. At the first instant an empty one takes charge as freely as a plain wire would. After a long time it is full, no current enters it, and its branch might as well be cut. In between, one capacitor among steady batteries and resistors follows the same curve as in a single loop. Three numbers describe all of it: the voltage it starts at, the voltage it ends at, and the time constant, which comes from the resistance around it. Each one comes from an ordinary resistor circuit, with no calculus.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Moment
  - Capacitor
  - Battery current
  rows:
  - - First instant
    - like a wire
    - "10 mA"
  - - In the end
    - like a cut
    - "4.0 mA"
  focus: []
caption: "20 V, 2.0 kΩ, then 3.0 kΩ with an empty capacitor across it. The battery's current falls from 10 mA to 4.0 mA."
```

![Values compared in marked rows](./assets/diagrams/rc-circuits-with-several-resistors-picture-1.svg)

## Why it works

A capacitor's voltage cannot jump, so right after a switch moves it is what it was before. For an empty capacitor that is 0 V, the same as between the ends of a wire. In the end nothing changes, so [[dq|dt]] = 0 and no current runs in its branch.

In between, seen from the capacitor's two terminals, the batteries and resistors behave like one emf in series with one resistance. The emf is the voltage across the terminals with the capacitor taken out. The resistance is the one between them with a wire in place of each ideal battery. That is the single loop you already know.

## The rule

For one capacitor among steady batteries and resistors, V_{C} = V_{end} + (V_{start} − V_{end}) e^{−t/τ}, with τ = R_{eq} C.
V_{start} is the capacitor's voltage before the switch moved. V_{end} is the voltage across its place when its branch carries no current. R_{eq} is the resistance between the capacitor's terminals when a wire takes the place of every ideal battery on the drawing.

## How to do it

1. Start: write down the capacitor's voltage before the switch moves. To find the first currents, draw the capacitor as a wire if that voltage is 0, and as a battery of that voltage if it is not.
2. End: draw its branch as cut. Find the voltage across the gap. That is V_{end}.
3. Time constant, on the drawing only: take the capacitor out, put a wire in place of each ideal battery, and find the resistance between the two points where the capacitor was. Multiply it by C. Never lay a real wire across a battery: that is a short circuit.
4. Put the three numbers into the formula.
5. When a switch opens or closes later, begin again. The circuit is a new one, so find V_{end} and τ anew, even if one of them comes out as before.

## Worked example

```quarry-example
id: physics-2/dc-circuits-and-rc-transients/rc-circuits-with-several-resistors/example
title: A capacitor across one of two resistors
q: A 20 V battery, a switch, a 2.0 kΩ resistor and a 3.0 kΩ resistor form a loop. An empty 50 µF capacitor is joined across the 3.0 kΩ resistor. The switch closes at t = 0. Find the battery's current at the first instant and after a long time, the final voltage of the capacitor, the time constant, and the capacitor's voltage after 90 ms.
steps:
- do: 'First instant: I = [[20 V|2.0 kΩ]] = 10 mA.'
  because: The empty capacitor acts like a wire across the 3.0 kΩ resistor, so the 2.0 kΩ resistor has the whole 20 V.
- do: 'After a long time: I = [[20 V|5.0 kΩ]] = 4.0 mA, and V_{end} = 4.0 · 3.0 = 12 V.'
  because: No current enters the capacitor, so the two resistors are in series, and the capacitor has the voltage of the 3.0 kΩ resistor.
- do: R_{eq} = [[2.0 · 3.0|2.0 + 3.0]] = 1.2 kΩ, so τ = 1.2 · 50 = 60 ms.
  because: With a wire in place of the battery, both resistors join the capacitor's two terminals, so they are in parallel.
- do: V_{C} = 12 (1 − e^{−90/60}) = 12 (1 − 0.223) = 9.3 V.
  because: V_{start} = 0, V_{end} = 12 V, and 90 ms is 1.5 time constants.
a: |-
  First instant: 10 mA
  After a long time: 4.0 mA and 12 V
  τ = 60 ms
  After 90 ms: 9.3 V
check: 'In the end 4.0 mA · 2.0 kΩ = 8.0 V and 4.0 mA · 3.0 kΩ = 12 V make up the 20 V. At 90 ms, with 9.32 V: [[20 − 9.32|2.0]] = 5.34 mA arrives through the 2.0 kΩ resistor and [[9.32|3.0]] = 3.11 mA leaves through the 3.0 kΩ resistor, so 2.23 mA enters the capacitor. That current began at 10 mA, and 10 e^{−1.5} = 2.23 mA.'
```

## The trap

Finding the time constant from the battery's side, as if the resistors were in series: 5.0 kΩ in the worked example. Stand at the capacitor's terminals instead and ask how charge could run from one to the other without it. There are two ways, through the 3.0 kΩ resistor or through the 2.0 kΩ resistor and the battery. Two ways side by side are in parallel: 1.2 kΩ.

## Other ways to see it

```quarry-ways
- label: From the junction rule
  text: In the worked example let the capacitor be at V volts. In milliamperes, [[20 − V|2]] arrives through one resistor and [[V|3]] leaves through the other, so the capacitor gets 10 − [[V|2]] − [[V|3]] = 10 − [[5|6]] V. That equals [[12 − V|1.2]], the current of a single loop with 12 V and 1.2 kΩ. Any network of ideal batteries and resistors, seen from two of its points, can be replaced in this way. That is called Thévenin's theorem.
- label: As a bucket with a hole
  text: A tap fills a bucket that has a hole near the bottom. If the hole is large enough, the water stops rising below the rim, at the level where as much runs out as comes in, and it gets close to that lower level sooner. A resistor across the capacitor is the hole. In the example it lowers the final voltage from 20 V to 12 V and the time constant from 100 ms to 60 ms.
```

## Common mistakes

```quarry-counter
- wrong: In the end the capacitor in the worked example is at the battery's 20 V.
  why: Current runs on through the two resistors for as long as the switch is closed, and the 2.0 kΩ resistor drops 8.0 V.
  right: It ends at 20 − 8.0 = 12 V, the voltage of the resistor beside it.
- wrong: Every capacitor acts like a wire at the first instant.
  why: A wire has 0 V between its ends. A charged capacitor keeps the voltage it had.
  right: A capacitor charged to 12 V acts at that instant like a 12 V battery.
```

## Tips

- Work in this order: start, end, time constant. The formula then needs no more thought.
- A resistor in the capacitor's own branch does not change the final voltage. It does make the time constant longer.

## Reminders

```quarry-remind
- skill: Resistors and Kirchhoff's rules
  text: 'Two resistors in series share a voltage by size: 3.0 kΩ of 5.0 kΩ takes [[3|5]] of 20 V, which is 12 V.'
- skill: RC charging and discharging
  text: One time constant leaves 37% of the gap to the final voltage, and 1.5 of them leave 22%.
```

## Practice ladder

```quarry-ladder
- id: physics-2/dc-circuits-and-rc-transients/rc-circuits-with-several-resistors/ladder/rung-1-first-and-last
  title: 'Rung 1: first and last'
  q: Two branches are joined straight across a 6.0 V battery. One is a 300 Ω resistor. The other is a 200 Ω resistor in series with an empty capacitor. Find the battery's current at the first instant and after a long time.
  steps:
  - do: 'First instant: [[6.0|300]] + [[6.0|200]] = 0.020 + 0.030 = 0.050 A, which is 50 mA.'
    because: With the capacitor as a wire, each resistor has 6.0 V across it.
  - do: 'After a long time: [[6.0|300]] = 0.020 A, which is 20 mA.'
    because: The capacitor's branch carries nothing, and the 300 Ω branch does not notice.
  a: "50 mA, then 20 mA"
  check: 'At first 300 Ω and 200 Ω are in parallel: [[300 · 200|500]] = 120 Ω, and [[6.0|120]] = 0.050 A. In the end only the 300 Ω resistor draws current, and 0.020 A · 300 Ω = 6.0 V.'
- id: physics-2/dc-circuits-and-rc-transients/rc-circuits-with-several-resistors/ladder/rung-2-the-switch-opens-again
  title: 'Rung 2: the switch opens again'
  q: In the worked example the 50 µF capacitor, joined across the 3.0 kΩ resistor, has reached 12 V. The switch, which is in line with the 20 V battery and the 2.0 kΩ resistor, now opens. Find the new time constant and the capacitor's voltage 0.15 s later.
  steps:
  - do: The capacitor discharges through the 3.0 kΩ resistor alone.
    because: The branch of the battery and the 2.0 kΩ resistor is cut, so no current can run there.
  - do: τ = 3.0 · 50 = 150 ms = 0.15 s.
    because: Between the capacitor's terminals there is now only the 3.0 kΩ resistor.
  - do: V_{C} = 12 e^{−1} = 4.4 V.
    because: It starts at 12 V and ends at 0, and 0.15 s is one time constant.
  a: τ = 0.15 s, and 4.4 V
  check: The capacitor holds 50 µF · 12 V = 0.60 mC, and its first current is 12 V ÷ 3.0 kΩ = 4.0 mA. At that rate it would be empty after 0.60 ÷ 4.0 = 0.15 s, and that time is τ. After one τ [[4.4|12]] = 37% of the voltage is left.
- id: physics-2/dc-circuits-and-rc-transients/rc-circuits-with-several-resistors/ladder/rung-3-a-resistor-in-the-branch
  title: 'Rung 3: a resistor in the capacitor''s branch'
  q: A 12 V battery sends current through 6.0 kΩ to point P. From P a 12 kΩ resistor leads back to the battery. Also from P, a 1.0 kΩ resistor and then an empty 8.0 µF capacitor lead back to the battery. Find the capacitor's final voltage, the time constant and the current into the capacitor at the first instant.
  steps:
  - do: V_{end} = 12 · [[12|6.0 + 12]] = 8.0 V.
    because: In the end the capacitor's branch carries nothing, so the 1.0 kΩ resistor drops nothing and the capacitor has the voltage of P.
  - do: R_{eq} = 1.0 + [[6.0 · 12|6.0 + 12]] = 1.0 + 4.0 = 5.0 kΩ, and τ = 5.0 · 8.0 = 40 ms.
    because: From the capacitor's terminals the path goes through 1.0 kΩ first. From P the 6.0 kΩ and 12 kΩ resistors are two ways across.
  - do: 'First current into the capacitor: [[8.0 V|5.0 kΩ]] = 1.6 mA.'
    because: The capacitor sees one emf of 8.0 V behind 5.0 kΩ.
  a: "8.0 V\nτ = 40 ms\n1.6 mA"
  check: In the end [[12 V|18 kΩ]] = 0.667 mA runs through the two large resistors, and 0.667 · 12 = 8.0 V. At the first instant 12 kΩ and 1.0 kΩ are in parallel, [[12|13]] = 0.923 kΩ. The battery gives [[12 V|6.923 kΩ]] = 1.733 mA, and [[12|13]] of that, 1.6 mA, goes to the capacitor. At that rate its final charge, 8.0 µF · 8.0 V = 64 µC, would take 64 ÷ 1.6 = 40 ms, which is τ.
- id: physics-2/dc-circuits-and-rc-transients/rc-circuits-with-several-resistors/ladder/rung-4-choose-the-capacitor
  title: 'Rung 4: choose the capacitor'
  q: A 6.0 V battery charges an empty capacitor through 10 kΩ, and a 20 kΩ resistor is joined across the capacitor. The voltage must reach 2.0 V exactly 1.5 s after the switch closes. What capacitance do you need?
  steps:
  - do: V_{end} = 6.0 · [[20|30]] = 4.0 V.
    because: In the end the two resistors form a voltage divider.
  - do: "2.0 = 4.0 (1 − e^{−1.5/τ}) gives e^{−1.5/τ} = [[1|2]], so τ = [[1.5|ln 2]] = 2.164 s."
    because: "2.0 V is halfway to the final 4.0 V."
  - do: R_{eq} = [[10 · 20|10 + 20]] = 6.67 kΩ.
    because: Seen from the capacitor, with a wire in place of the battery, the two are in parallel.
  - do: C = [[τ|R_{eq}]] = [[2.164|6,667]] = 3.25 × 10^{−4} F, about 325 µF.
    because: τ = R_{eq} C, solved for C.
  a: about 325 µF
  check: "6.67 kΩ · 325 µF = 2.17 s, and 4.0 (1 − e^{−1.5/2.17}) = 4.0 · 0.50 = 2.0 V."
```

## Flash cards

```quarry-flash
- id: physics-2/dc-circuits-and-rc-transients/rc-circuits-with-several-resistors/flash/an-empty-capacitor-at-the-first
  q: 'An empty capacitor, at the first instant: like a wire or like a cut?'
  a: Like a wire, because its voltage is 0.
- id: physics-2/dc-circuits-and-rc-transients/rc-circuits-with-several-resistors/flash/a-capacitor-after-a-long-time
  q: 'A capacitor after a long time on a steady supply: like a wire or like a cut?'
  a: Like a cut, because no current runs in its branch.
- id: physics-2/dc-circuits-and-rc-transients/rc-circuits-with-several-resistors/flash/which-resistance-goes-into-the-time
  q: Which resistance goes into the time constant of a larger circuit?
  a: The one between the capacitor's terminals, with a wire drawn in place of each ideal battery.
```
