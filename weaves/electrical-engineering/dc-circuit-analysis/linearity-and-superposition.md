---
id: d2f18fd2-a445-508c-bf61-16d8a1f8e3ea
slug: linearity-and-superposition
title: Linearity and superposition
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/dc-circuit-analysis/linearity-and-superposition
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Linearity and superposition

## In plain words

Two lamps light a page. Measure the light from the left lamp alone, then from the right lamp alone. With both lit, the page gets the sum. Circuits made of sources and fixed resistors add up in the same way. Such a circuit is **linear**: double every independent source, and every voltage and current doubles. Any other factor works the same way. The method that rests on this is **superposition**. Keep one independent source, turn the others off, and find the voltage or current you want. Do that for each source in turn, then add the results with their signs. A voltage source that is off gives 0 V, and a plain wire does the same. A current source that is off gives 0 A, and a gap does the same.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Source on
  - Voltage at A
  rows:
  - - "13 V only"
    - "7.8 V"
  - - "2.5 mA only"
    - "6 V"
  - - Both
    - "13.8 V"
  focus:
  - 3
caption: 'Each source alone, then both: 7.8 + 6 = 13.8 V.'
```

![Values compared in marked rows](./assets/diagrams/linearity-and-superposition-picture-1.svg)

## Why it works

Look at a node equation. Its left side holds voltages multiplied by fixed numbers, and its right side holds the independent sources. No unknown is squared, and no unknown multiplies another. Take the set of voltages that solves the equations for source 1 alone and the set for source 2 alone. Add the two sets of equations line by line. The left sides add, the right sides add, and the summed voltages solve the circuit with both sources on. A dependent source belongs to the left side, since its value is a number times an unknown. It is part of the circuit, so it stays on every time.

## The rule

In a linear circuit, each voltage and each current equals the sum of the values it has with each independent source acting alone. To turn off a voltage source, replace it with a wire (a **short circuit**, 0 V). To turn off a current source, take it out and leave a gap (an **open circuit**, 0 A). Leave every dependent source in place. Add voltages and currents, never powers: find the total current first, then the power.

## How to do it

1. Count the independent sources. You will solve one circuit for each.
2. Mark the voltage or current you want, with a direction that stays the same throughout.
3. Keep one source. Put a wire in place of each other voltage source and a gap in place of each other current source.
4. Solve that smaller circuit for the marked quantity, with its sign.
5. Repeat for each independent source, then add the results.
6. If you want a power, use the total voltage or current.

## Worked example

```quarry-example
id: electrical-engineering/dc-circuit-analysis/linearity-and-superposition/example
title: A voltage source and a current source
q: A 13 V supply feeds node A through 4 kΩ, and 6 kΩ runs from A to ground. A current source pushes 2.5 mA into A. Find the voltage at A by superposition.
steps:
- do: 'Only the 13 V supply: V_{1} = 13 · [[6|4 + 6]] = 7.8 V.'
  because: The current source is off, so it is a gap, and a plain voltage divider is left.
- do: 'Only the current source: V_{2} = 2.5 · [[4 · 6|4 + 6]] = 2.5 · 2.4 = 6 V.'
  because: The supply is off, so it is a wire, and both resistors run from A to ground in parallel.
- do: 'Both: V = 7.8 + 6 = 13.8 V.'
  because: The circuit is linear, so the two voltages at A add.
a: "13.8 V"
check: 'KCL at A with both sources on: [[13.8 − 13|4]] = 0.2 mA leaves toward the supply and [[13.8|6]] = 2.3 mA leaves to ground, and 0.2 + 2.3 = 2.5 mA.'
```

## The trap

Mixing up the two ways to turn a source off. Pulling out a voltage source leaves a gap, but 0 V is a wire. Putting a wire in place of a current source shorts its two nodes together, but 0 A is a gap. Say the zero out loud: zero volts, wire; zero amperes, gap.

## Other ways to see it

```quarry-ways
- label: Several small circuits for one big one
  text: Each source, taken alone, leaves a small circuit that series and parallel rules can often finish. You solve two or three small circuits instead of one set of equations, and you see how much each source adds.
- label: Scaling a known answer
  text: A linear circuit with one independent source needs solving once. Say that 1 mA pushed into node A raises it by 2.4 V. Then 2.5 mA raises it by 2.5 times as much, 6 V, and 5 mA by 12 V.
  visual:
    kind: fntable
    params:
      in: mA pushed in
      out: V at node A
      x:
      - 0
      - 1
      - 2.5
      - 5
      "y":
      - 0
      - 2.4
      - 6
      - 12
      eval:
      - 2.5
    caption: Each milliampere adds 2.4 V, so the answer for 1 mA gives all the others.
```

## Common mistakes

```quarry-counter
- wrong: Source 1 alone gives a resistor 18 mW and source 2 alone gives it 2 mW, so together they give 20 mW.
  why: Power goes with the square of the current, and (I_{1} + I_{2})² has the extra term 2 · I_{1} · I_{2}.
  right: Add the currents with their signs, then use P = I² · R once.
- wrong: A dependent source is a source, so it takes its turn and is turned off with the rest.
  why: Its value comes from a voltage or current in the circuit. It is zero only when that quantity is zero.
  right: Only independent sources take turns. Dependent sources stay on in every pass.
```

## Tips

- One independent source, one pass.
- Keep the arrow of the quantity you want the same in every pass, and let the signs do the rest.
- Superposition fails for a circuit with a diode in it, because a diode's current is not in proportion to its voltage.

## Reminders

```quarry-remind
- skill: Voltage divider and parallel pair
  text: V_{2} = V_{s} · [[R_{2}|R_{1} + R_{2}]] in series, and R_{eq} = [[R_{1} · R_{2}|R_{1} + R_{2}]] in parallel.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/dc-circuit-analysis/linearity-and-superposition/ladder/rung-1-scale-one-source
  title: 'Rung 1: scale one source'
  q: A circuit of resistors has a single source, 8 V, and one of its resistors carries 3.2 mA. What does that resistor carry when the source is raised to 11 V?
  steps:
  - do: The source grows by the factor [[11|8]] = 1.375.
    because: In a linear circuit with one independent source, every voltage and every current scales with that source.
  - do: "3.2 · 1.375 = 4.4 mA."
    because: The current grows by the same factor.
  a: "4.4 mA"
  check: 'The circuit gives 0.4 mA for each volt: 0.4 · 8 = 3.2 and 0.4 · 11 = 4.4.'
- id: electrical-engineering/dc-circuit-analysis/linearity-and-superposition/ladder/rung-2-two-supplies
  title: 'Rung 2: two supplies'
  q: Node A is joined to a 14 V supply through 2 kΩ and to a 6 V supply through 8 kΩ. The − ends of both supplies are at ground. Find the voltage at A by superposition.
  steps:
  - do: "14 V alone: 14 · [[8|2 + 8]] = 11.2 V."
    because: The 6 V supply is a wire to ground, so the 8 kΩ is the lower resistor of a divider.
  - do: "6 V alone: 6 · [[2|2 + 8]] = 1.2 V."
    because: Now the 2 kΩ runs to ground and is the lower resistor.
  - do: "11.2 + 1.2 = 12.4 V."
    because: Both raise A above ground, so both count as plus.
  a: "12.4 V"
  check: '[[14 − 12.4|2]] = 0.8 mA arrives and [[12.4 − 6|8]] = 0.8 mA leaves.'
- id: electrical-engineering/dc-circuit-analysis/linearity-and-superposition/ladder/rung-3-a-power-at-the-end
  title: 'Rung 3: a power at the end'
  q: One source alone drives 3 mA through a 2 kΩ resistor. A second source alone drives 1 mA through it the other way. What power does the resistor turn into heat with both on?
  steps:
  - do: I = 3 − 1 = 2 mA.
    because: Currents add with their signs, and the second one runs the other way.
  - do: P = I² · R = 2² · 2 = 8 mW.
    because: Power comes last, from the total current. Milliamperes squared times kilohms give milliwatts.
  a: "8 mW"
  check: The voltage is 2 · 2 = 4 V, and 4 V · 2 mA = 8 mW. Adding the separate powers, 18 mW and 2 mW, would give 20 mW, which is wrong.
- id: electrical-engineering/dc-circuit-analysis/linearity-and-superposition/ladder/rung-4-with-a-dependent-source
  title: 'Rung 4: with a dependent source'
  q: 'Take the circuit of the last lesson: 16.5 V feeds node A through 3 kΩ, which carries I_{x} toward A, a dependent source pushes 2I_{x} into A, and 4.5 kΩ runs from A to ground. That gave 13.5 V at A. Now an independent current source pushes a further 2.2 mA into A. Find the new voltage.'
  steps:
  - do: Turn off the 16.5 V supply but keep the dependent source. Now I_{x} = [[0 − V|3]].
    because: The supply becomes a wire, so the far end of the 3 kΩ is at 0 V. The dependent source is not turned off.
  - do: 'KCL: 3I_{x} + 2.2 = [[V|4.5]], so −V + 2.2 = [[V|4.5]].'
    because: I_{x} and 2I_{x} make 3I_{x}, which is 3 · [[−V|3]] = −V.
  - do: 'Multiply by 4.5: 9.9 = 5.5V, so V = 1.8 V from this source alone.'
    because: 'Collect the terms in V: 4.5V + V = 5.5V.'
  - do: 'Both sources: 13.5 + 1.8 = 15.3 V.'
    because: The 13.5 V is the part due to the supply alone.
  a: "15.3 V"
  check: 'With both on, I_{x} = [[16.5 − 15.3|3]] = 0.4 mA. In: 0.4 + 0.8 + 2.2 = 3.4 mA. Out: [[15.3|4.5]] = 3.4 mA.'
```

## Flash cards

```quarry-flash
- id: electrical-engineering/dc-circuit-analysis/linearity-and-superposition/flash/in-superposition-what-replaces-a-voltage
  q: In superposition, what replaces a voltage source that is turned off?
  a: A plain wire, which has 0 V across it.
- id: electrical-engineering/dc-circuit-analysis/linearity-and-superposition/flash/in-superposition-what-replaces-a-current
  q: In superposition, what replaces a current source that is turned off?
  a: A gap, which carries 0 A.
- id: electrical-engineering/dc-circuit-analysis/linearity-and-superposition/flash/which-sources-stay-on-in-every
  q: Which sources stay on in every pass of superposition?
  a: The dependent ones.
```
