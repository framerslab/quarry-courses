---
id: "225e3fa9-c430-5be3-a47d-84154dd49420"
slug: dependent-sources
title: Dependent sources
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/dc-circuit-analysis/dependent-sources
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Dependent sources

## In plain words

Power steering pushes harder when you turn the wheel harder: its push is set by yours. A **dependent source** is the circuit version, a source whose voltage or current is set by some other voltage or current in the same circuit. Transistors and amplifiers are drawn this way on paper. The symbol is a diamond with a rule beside it, such as 2I_{x}, which means twice the current marked I_{x} elsewhere on the drawing. A source that keeps its own value whatever the rest of the circuit does is an **independent source**, and every source you have met so far is one. KCL and KVL do not care which kind it is. The one new step is to write the controlling quantity, here I_{x}, in terms of your unknowns.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      S[16.5 V via 3 kΩ] -->|1 mA| A[Node A: 13.5 V]
      D{2 × Ix} -->|2 mA| A
      A -->|3 mA| G[4.5 kΩ to 0 V]
caption: The diamond copies the 1 mA in the 3 kΩ resistor twice over, so 1 + 2 = 3 mA runs through the 4.5 kΩ to ground.
```

![16.5 V via 3 kΩ leads to Node A: 13.5 V (1 mA). Node A: 13.5 V leads to 4.5 kΩ to 0 V (3 mA). 2 × Ix leads to Node A: 13.5 V (2 mA). 2 × Ix stands in a diamond.](./assets/diagrams/dependent-sources-picture-1.svg)

## Why it works

The controlling voltage or current is not a stranger. It belongs to the same circuit, so you can write it with the unknowns you have. A voltage is a difference of two node voltages. A current comes from Ohm's law when it runs through a resistor, and from KCL when it runs through a source. So each new letter brings an equation of its own, and there are as many equations as unknowns. What does change is where the energy comes from. A dependent source can deliver power, drawn from a supply that the drawing leaves out, and this is how a small signal can control a much larger one.

## The rule

The dependent sources of this unit are linear: each has the value (multiplier) · (controlling voltage or current), with a fixed multiplier. There are four kinds, listed in the table. For each one, write one more equation that gives its V_{x} or I_{x} in terms of the node voltages or window currents. Put that into KCL or KVL and solve as usual.

## How to do it

1. Mark the controlling quantity, V_{x} or I_{x}, on the drawing with its direction.
2. Write KCL or KVL as if the diamond were an ordinary source, with its value left as 2I_{x} or whatever its rule says.
3. Write V_{x} or I_{x} in terms of your unknowns.
4. Substitute, collect the terms and solve.
5. Put the answer back. Work out V_{x} or I_{x} and the source's value, and test KCL or KVL with the numbers.

## Table

```quarry-table
head:
- Kind
- Value
- Unit of the multiplier
rows:
- - Voltage set by a voltage
  - μV_{x}
  - 'None: volts for each volt'
- - Voltage set by a current
  - rI_{x}
  - 'Ohms: volts for each ampere'
- - Current set by a voltage
  - gV_{x}
  - 'Siemens: amperes for each volt'
- - Current set by a current
  - βI_{x}
  - 'None: amperes for each ampere'
```

## Worked example

```quarry-example
id: electrical-engineering/dc-circuit-analysis/dependent-sources/example
title: A current that copies itself twice over
q: A 16.5 V supply feeds node A through 3 kΩ, and I_{x} is the current through that resistor toward A. A dependent current source pushes 2I_{x} from ground into A as well. From A, 4.5 kΩ runs to ground. Find the voltage at A and I_{x}.
steps:
- do: 'KCL at A: [[V|4.5]] = I_{x} + 2I_{x} = 3I_{x}.'
  because: I_{x} and the copy 2I_{x} come in, and the 4.5 kΩ takes the sum to ground.
- do: 'The controlling current: I_{x} = [[16.5 − V|3]].'
  because: Ohm's law for the 3 kΩ resistor, with the current running from 16.5 V toward A.
- do: 'Substitute: [[V|4.5]] = 16.5 − V. Multiply by 4.5: V = 74.25 − 4.5V, so 5.5V = 74.25 and V = 13.5 V.'
  because: "3 · [[16.5 − V|3]] is 16.5 − V, which leaves one equation in V."
- do: I_{x} = [[16.5 − 13.5|3]] = 1 mA, and the dependent source pushes 2 mA.
  because: Put V back into the equation for the controlling current.
a: A is at 13.5 V, and I_{x} = 1 mA
check: "3 mA through 4.5 kΩ is 13.5 V. The powers balance too: the supply gives 16.5 mW and the dependent source 13.5 · 2 = 27 mW, and the resistors take 3 mW and 40.5 mW. Both sides are 43.5 mW."
```

## The trap

Solving for the unknowns with I_{x} left in the answer, or treating 2I_{x} as a source of 2 mA. The number beside the diamond is a multiplier, not a current. You are not finished until I_{x} has been written in terms of the unknowns and replaced.

## Other ways to see it

```quarry-ways
- label: As an instruction
  text: 'Read the diamond as an instruction to a helper: look at the meter that shows I_{x}, and push twice that. Until you know I_{x} you do not know the push, so you carry 2I_{x} through the equations as it stands.'
- label: As a guess to scale
  text: 'Work backward from a guess. Take the circuit of the worked example with a supply of 5.5 V, and suppose that I_{x} = 1 mA. Then the diamond pushes 2 mA, 3 mA runs through the 4.5 kΩ, and A is at 13.5 V. The 3 kΩ adds 3 V, so the supply would have to be 16.5 V. The real one is a third of that. Every equation here is linear, so every voltage and current is a third as well: A is at 4.5 V.'
  visual:
    kind: note
    params:
      lines:
      - 'Guess: I_{x} = 1 mA'
      - 'A: 3 mA · 4.5 kΩ = 13.5 V'
      - 'Supply: 13.5 + 3 = 16.5 V'
      - "5.5 V is a third: A at 4.5 V"
    caption: From a guess for I_{x} back to the supply it needs, then scaled to the real supply.
```

## Common mistakes

```quarry-counter
- wrong: The diamond in the example always pushes 2 mA.
  why: It pushes twice I_{x}, and I_{x} changes with the rest of the circuit.
  right: 'With a supply of 8.25 V, half as much, every voltage and current halves: I_{x} = 0.5 mA, and the diamond pushes 1 mA.'
- wrong: The two resistors make a divider, so A is at 16.5 · [[4.5|7.5]] = 9.9 V.
  why: The divider formula needs one common current, and here the diamond adds current at A.
  right: 'Write KCL at A with the 2I_{x} in it: A is at 13.5 V.'
```

## Tips

- Diamond: dependent. Circle: independent.
- The controlling quantity can be anywhere in the circuit, far from the diamond.
- Check the units: multiplier times controlling quantity must give volts for a voltage source and amperes for a current source.

## Reminders

```quarry-remind
- skill: Node equation
  text: The currents leaving a node through resistors add up to the current that sources push in, whether those sources are independent or dependent.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/dc-circuit-analysis/dependent-sources/ladder/rung-1-read-the-label
  title: 'Rung 1: read the label'
  q: A dependent current source is marked 0.008V_{x}, in amperes when V_{x} is in volts. What does it push when V_{x} = 0.35 V, and what is the unit of 0.008?
  steps:
  - do: "0.008 · 0.35 = 0.0028 A = 2.8 mA."
    because: Multiply the controlling voltage by the number on the label.
  - do: The unit is amperes for each volt, which is siemens.
    because: Volts times the multiplier must come out in amperes.
  a: "2.8 mA; siemens"
  check: In milliamperes the label reads 8 mA for each volt, and 8 · 0.35 = 2.8.
- id: electrical-engineering/dc-circuit-analysis/dependent-sources/ladder/rung-2-a-single-loop
  title: 'Rung 2: a single loop'
  q: One loop holds a 12.6 V supply, a 1.5 kΩ resistor with the voltage V_{x} across it, + at the end where the loop current goes in, a dependent voltage source of 2V_{x}, and a 2.7 kΩ resistor. The loop current goes into the dependent source at its + end. Find the current.
  steps:
  - do: V_{x} = 1.5I, with I in mA, so the dependent source is 2V_{x} = 3I.
    because: Ohm's law gives the controlling voltage in terms of the one unknown, I.
  - do: "12.6 − 1.5I − 3I − 2.7I = 0."
    because: 'KVL: the supply is a rise, and the current meets the other three as drops.'
  - do: "7.2I = 12.6, so I = 1.75 mA."
    because: "1.5 + 3 + 2.7 = 7.2."
  a: "1.75 mA"
  check: The drops are 2.625 V, 5.25 V and 4.725 V, which add to 12.6 V, and 5.25 is twice 2.625.
- id: electrical-engineering/dc-circuit-analysis/dependent-sources/ladder/rung-3-an-amplifier-on-paper
  title: 'Rung 3: an amplifier on paper'
  q: In a simple transistor model, a small input voltage V_{x} controls a current source that draws 30V_{x} mA out of node B to ground, with V_{x} in volts. Node B is joined to a 15 V supply through 1.5 kΩ. Find the voltage at B for V_{x} = 0.2 V and for V_{x} = 0.25 V.
  steps:
  - do: At 0.2 V the source draws 30 · 0.2 = 6 mA, all of it through the 1.5 kΩ. So V_{B} = 15 − 6 · 1.5 = 6 V.
    because: 'KCL at B: the only way in is through the resistor.'
  - do: At 0.25 V it draws 7.5 mA, and V_{B} = 15 − 7.5 · 1.5 = 3.75 V.
    because: The same steps with the new controlling voltage.
  a: "6 V, then 3.75 V"
  check: The input rose by 0.05 V and the output fell by 2.25 V, which is 45 times as much, and 30 · 1.5 = 45. At 0.2 V the resistor has 15 − 6 = 9 V across it, and [[9|1.5]] = 6 mA.
- id: electrical-engineering/dc-circuit-analysis/dependent-sources/ladder/rung-4-a-source-set-by-its-own-node
  title: 'Rung 4: a source set by its own node'
  q: An 18 V supply feeds node A through 2 kΩ, and 8 kΩ runs from A to ground. A dependent current source draws 0.5V mA out of A to ground, where V is the voltage at A in volts. Find V, and say what the dependent source acts like.
  steps:
  - do: 'KCL, all leaving: [[V − 18|2]] + [[V|8]] + 0.5V = 0.'
    because: The dependent source takes current out of A, so it stands with the leaving currents.
  - do: 'Multiply by 8: 4V − 72 + V + 4V = 0, so 9V = 72 and V = 8 V.'
    because: Every term is multiplied, the dependent one included.
  - do: The source draws 0.5 mA for each volt across it, so it acts like a resistor of [[1 V|0.5 mA]] = 2 kΩ.
    because: A current in proportion to the voltage across the same part is what Ohm's law describes.
  a: "8 V; it acts like a 2 kΩ resistor"
  check: 'Put a 2 kΩ resistor in its place: 2 kΩ and 8 kΩ in parallel make 1.6 kΩ, and 18 · [[1.6|2 + 1.6]] = 8 V.'
```

## Flash cards

```quarry-flash
- id: electrical-engineering/dc-circuit-analysis/dependent-sources/flash/a-diamond-is-marked-4i-x-and
  q: A diamond marks a current source of 4I_{x}, and I_{x} = 0.5 mA. What current does it push?
  a: "2 mA, because 4 · 0.5 = 2."
- id: electrical-engineering/dc-circuit-analysis/dependent-sources/flash/a-current-source-is-set-by
  q: A current source is set by a voltage. What is the unit of its multiplier?
  a: Siemens, which is amperes for each volt.
- id: electrical-engineering/dc-circuit-analysis/dependent-sources/flash/what-extra-equation-does-a-dependent
  q: What extra equation does a dependent source need?
  a: One that gives its controlling voltage or current in terms of the unknowns.
```
