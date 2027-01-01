---
id: da619a63-2711-5f8c-9b24-b1c45f968ff8
slug: kirchhoffs-current-and-voltage-laws
title: Kirchhoff's current and voltage laws
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/dc-circuit-analysis/kirchhoffs-current-and-voltage-laws
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Kirchhoff's current and voltage laws

## In plain words

Walk around a hilly park and come back to your bench. However far you climbed, you came down by the same amount, because you are at the same height again. Voltage behaves like height. Go once around any closed loop of a circuit, count each rise as plus and each drop as minus, and the total is zero. That is **Kirchhoff's voltage law**, or KVL, and physics courses call it the loop rule. The second law is about places where wires join. A **node** is all the points joined to one another by wire alone, with no part between them. The wires of a drawing have no resistance, so a node has one voltage throughout. Charge does not pile up there, so the current flowing in equals the current flowing out. That is **Kirchhoff's current law**, or KCL, the junction rule of physics courses. Both laws hold whatever the parts of the circuit are.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      A[Part A: 4.5 V] -->|0.9 A| N[Node N]
      N -->|0.35 A| B[Part B: 12.5 V]
      N -->|0.55 A| C[Part C: 12.5 V]
caption: 'Node N in the worked example: 0.9 A comes in from part A, and 0.35 A and 0.55 A go out through parts B and C.'
```

![Part A: 4.5 V leads to Node N (0.9 A). Node N leads to Part B: 12.5 V (0.35 A) and Part C: 12.5 V (0.55 A).](./assets/diagrams/kirchhoffs-current-and-voltage-laws-picture-1.svg)

## Why it works

KCL is the conservation of charge. If 5 C came to a node each second and only 4 C left, 1 C more would collect there every second, and in a steady circuit nothing collects. KVL is the conservation of energy. Voltage is energy for each coulomb, so a coulomb carried around a loop and back to its start has the energy it began with. The joules it gained in the supply equal the joules it gave up in the other parts. Both arguments are about steady currents, the subject of this unit. A changing magnetic field through a loop needs extra care, and later units supply it.

## The rule

**KCL**: at every node, the sum of the currents flowing in equals the sum of the currents flowing out. **KVL**: around every closed loop, the signed voltages add to zero, with a rise (crossing from − to +) counted as plus and a drop (crossing from + to −) counted as minus.

## How to do it

1. Find the nodes. Every point you can reach along wire, without passing through a part, is one node. A long cable whose resistance counts is drawn as a resistor.
2. Give each current a letter and an arrow. Guess the direction if you do not know it.
3. For KCL, write one line for a node: currents in = currents out.
4. For KVL, pick a loop, a starting point and a direction. Cross each part in turn, writing + for a rise and − for a drop, and set the total to 0.
5. Solve. A negative answer means that the current runs against its arrow, or that the voltage has its + at the other end.

## Worked example

```quarry-example
id: electrical-engineering/dc-circuit-analysis/kirchhoffs-current-and-voltage-laws/example
title: One supply, three parts
q: 'A 17 V supply feeds part A. After A the wire comes to node N and splits: one way leads through part B and the other through part C, and both return to the supply. Part A drops 4.5 V and carries 0.9 A. Part B carries 0.35 A. Find the current through C and the voltages across B and C.'
steps:
- do: 'KCL at N: 0.9 = 0.35 + I_{C}, so I_{C} = 0.55 A.'
  because: What comes in through A goes out through B and C.
- do: 'KVL through the supply, A and B: 17 − 4.5 − V_{B} = 0, so V_{B} = 12.5 V.'
  because: The supply is a rise, and A and B are drops.
- do: 'KVL through the supply, A and C: 17 − 4.5 − V_{C} = 0, so V_{C} = 12.5 V.'
  because: B and C are joined to the same two nodes, so they have the same voltage.
a: I_{C} = 0.55 A, and V_{B} = V_{C} = 12.5 V
check: The powers balance. The supply delivers 17 · 0.9 = 15.3 W. The parts absorb 4.5 · 0.9 = 4.05 W, 12.5 · 0.35 = 4.375 W and 12.5 · 0.55 = 6.875 W, which add to 15.3 W.
```

## The trap

Giving a part its sign from what it is instead of from how you cross it. A battery is a drop when your path goes in at its + end. Look at the end you go in at. In at − is a rise and counts as plus. In at + is a drop and counts as minus.

## Other ways to see it

```quarry-ways
- label: KCL as pipes that meet
  text: Where water pipes meet, the liters coming in each minute are the liters going out each minute, because the joint itself holds no water back. A node treats coulombs the same way. If 0.9 A comes in and 0.35 A goes out on one wire, 0.55 A must go out on the other.
- label: KVL as a running total
  text: Start at the − end of the supply and keep a running total as you go around. Add the supply's voltage as you cross it from − to +, and take off each drop as you cross a part from + to −. The total is back at 0 when you reach your starting point.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Supply
        - "+17 → 17 V"
      - - Part A
        - −4.5 → 12.5 V
      - - Part B
        - −12.5 → 0 V
    caption: 'One trip around the loop: 17 V up, 4.5 V down, 12.5 V down, and the total is 0.'
- label: As a test of readings
  text: The laws also catch bad measurements. Say that three meters at one node read 0.9 A in, 0.35 A out and 0.6 A out. The sums are 0.9 and 0.95, so at least one reading is off, before you know anything about the parts.
```

## Common mistakes

```quarry-counter
- wrong: All three arrows at this node point in, so the drawing breaks KCL.
  why: Arrows are only names for directions, chosen before the currents are known.
  right: Write I_{1} + I_{2} + I_{3} = 0 and solve. A current that comes out negative flows out of the node.
- wrong: Two dots joined by a plain wire are two nodes with a voltage between them.
  why: There is no part between the dots, so no energy is given up from one to the other.
  right: They are one node, and its two dots count as a single junction.
```

## Tips

- Node: in = out. Loop: ups and downs cancel.
- KVL holds for any closed path, even one that jumps across a gap, as long as you count the voltage across the gap.
- Two parts joined at both ends share one voltage. Look for them first, since they save a line of work.

## Reminders

```quarry-remind
- skill: Voltage and current
  text: Voltage is energy for each coulomb between two points. Current is coulombs each second through a part.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/dc-circuit-analysis/kirchhoffs-current-and-voltage-laws/ladder/rung-1-one-node
  title: 'Rung 1: one node'
  q: Four wires meet at a node. Two of them bring in 2.6 A and 0.75 A, and a third takes 1.9 A away. What does the fourth wire carry, and which way?
  steps:
  - do: 'In: 2.6 + 0.75 = 3.35 A. Out so far: 1.9 A.'
    because: Sort the known currents into in and out.
  - do: "3.35 = 1.9 + I, so I = 1.45 A, flowing out."
    because: By KCL the two sums are equal, and the out side is short.
  a: "1.45 A, out of the node"
  check: "1.9 + 1.45 = 3.35 A, the same as what comes in."
- id: electrical-engineering/dc-circuit-analysis/kirchhoffs-current-and-voltage-laws/ladder/rung-2-one-loop
  title: 'Rung 2: one loop'
  q: A 21 V supply and three parts form a single loop. Two of the parts drop 8.2 V and 3.7 V. What does the third part drop?
  steps:
  - do: "21 − 8.2 − 3.7 − V = 0."
    because: Going around once, the supply is a rise and the three parts are drops.
  - do: V = 9.1 V.
    because: "21 − 11.9 = 9.1."
  a: "9.1 V"
  check: "8.2 + 3.7 + 9.1 = 21 V, the whole of the rise."
- id: electrical-engineering/dc-circuit-analysis/kirchhoffs-current-and-voltage-laws/ladder/rung-3-two-sources-face-to-face
  title: 'Rung 3: two sources face to face'
  q: A 15 V charger is joined by a cable to a battery that is at 12.6 V. The + end of the charger goes through the cable to the + end of the battery, and the two − ends are joined by a short, heavy wire with no voltage across it. What is the voltage across the cable?
  steps:
  - do: 'Start at the − end of the charger: +15 across the charger, −V across the cable.'
    because: The charger is crossed from − to +, and we take the cable as a drop.
  - do: The battery is crossed from + to −, so it counts −12.6. Then 15 − V − 12.6 = 0 and V = 2.4 V.
    because: What decides the sign is the end you go in at, not whether the part is a source.
  a: "2.4 V, with the + end of the cable at the charger"
  check: From the common − wire, one end of the cable is at 15 V and the other at 12.6 V, and 15 − 12.6 = 2.4.
- id: electrical-engineering/dc-circuit-analysis/kirchhoffs-current-and-voltage-laws/ladder/rung-4-two-nodes
  title: 'Rung 4: two nodes'
  q: Node P receives 1.6 A from a supply. It sends 0.7 A to a lamp, and the rest goes through a resistor to node Q. Node Q also receives 0.25 A from a solar cell, and all of its current goes on to a motor. What current does the motor take?
  steps:
  - do: 'At P: 1.6 = 0.7 + I_{PQ}, so I_{PQ} = 0.9 A.'
    because: KCL at P gives the current in the resistor between the nodes.
  - do: 'At Q: 0.9 + 0.25 = 1.15 A goes to the motor.'
    because: KCL at Q, now that the current from P is known.
  a: "1.15 A"
  check: Draw one ring around both nodes and the resistor between them. Into it go 1.6 + 0.25 = 1.85 A, and out of it go 0.7 + 1.15 = 1.85 A.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/dc-circuit-analysis/kirchhoffs-current-and-voltage-laws/flash/which-law-comes-from-the-conservation
  q: Which law comes from the conservation of charge, and which from the conservation of energy?
  a: KCL from charge, KVL from energy.
- id: electrical-engineering/dc-circuit-analysis/kirchhoffs-current-and-voltage-laws/flash/you-cross-a-battery-from-its
  q: You cross a battery from its + end to its − end. Is that a rise or a drop in KVL?
  a: A drop, so it counts as minus.
- id: electrical-engineering/dc-circuit-analysis/kirchhoffs-current-and-voltage-laws/flash/a-loop-has-a-10-v
  q: A loop has a 10 V supply and two parts. One part drops 6.5 V. What does the other drop?
  a: "3.5 V, because 10 − 6.5 = 3.5."
```
