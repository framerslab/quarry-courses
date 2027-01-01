---
id: "276b8d52-5998-5fed-b0b4-1e82ec23ffb4"
slug: kirchhoff-nodal-and-mesh-analysis
title: Kirchhoff, nodal, and mesh analysis
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/dc-circuit-analysis/kirchhoff-nodal-and-mesh-analysis
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Kirchhoff, nodal, and mesh analysis

## In plain words

When a shared bill is in a muddle, you give each unknown amount a letter, write down one true sentence for each letter, and solve them together. Circuits yield to the same plan. Some of them will not fold up into series and parallel groups, for example when two supplies feed one point from two sides. Two methods work on such circuits. In **nodal analysis** you call one node **ground**, which means that its voltage counts as 0, give every other node a voltage, and write KCL at each one you do not know. In **mesh analysis** you give each window of the drawing a current that runs around it, and write KVL for each window. Ohm's law fills in the details, and you are left with a few linear equations.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      S[17 V via 2 kΩ] -->|3.5 mA| A[Node A: 10 V]
      A -->|1 mA| B[5 V via 5 kΩ]
      A -->|2.5 mA| G[Load 4 kΩ]
caption: 'The worked example at node A: 3.5 mA comes in, 1 mA goes on to the 5 V battery, and 2.5 mA goes through the load to ground.'
```

![17 V via 2 kΩ leads to Node A: 10 V (3.5 mA). Node A: 10 V leads to 5 V via 5 kΩ (1 mA) and Load 4 kΩ (2.5 mA).](./assets/diagrams/kirchhoff-nodal-and-mesh-analysis-picture-1.svg)

## Why it works

The current of a resistor depends only on the voltages at its two ends, so the node voltages give the current in every resistor. There is one KCL equation for each node of unknown voltage, as many equations as unknowns. Where a voltage source joins two such nodes, its own equation takes the place of one of them. KCL at the ground node adds nothing new, since it follows from KCL at all the others. Window currents work for a different reason. A current that runs around a window enters each node on its way and leaves it again, so KCL already holds everywhere. All that remains is to write KVL, once for each window.

## The rule

Nodal: take a node of unknown voltage V that only resistors and current sources touch. The currents leaving through its resistors, [[V − V_{neighbor}|R]] each, add up to the current that current sources push in. (A **current source** drives a set current, whatever voltage that takes.) A node with nothing but a voltage source between it and ground needs no equation, because its voltage is known. Two unknown nodes with a voltage source between them share one KCL equation, and the source's voltage is the second. Mesh: around each window of a circuit drawn flat with no crossing wires, the signed voltages add to zero, and a resistor shared by two windows carries the difference of their clockwise currents.

## How to do it

1. Choose ground, usually the node with the most wires or the − end of the main supply, and mark the voltages you already know.
2. Give each other node a letter, or each window a clockwise current. Count both and take the method with fewer unknowns.
3. Nodal: at each unknown node write every resistor current as leaving, [[this node − other node|R]], add them, and set the sum equal to what current sources push in.
4. If a voltage source joins two unknown nodes, draw one ring around both and write KCL for the ring. This is a **supernode**. The source gives the second equation, the difference of the two voltages.
5. Mesh: go clockwise around each window and write KVL, with the difference of two window currents in each shared resistor. If a current source lies between two windows, go around the two together instead and leave it out. The source gives the second equation, the difference of the two currents.
6. Solve, find the currents you want, and test KCL at one node with real numbers.

## Table

```quarry-table
head:
- ""
- Nodal analysis
- Mesh analysis
rows:
- - Unknowns
  - Node voltages, measured from ground
  - Window currents, all clockwise
- - Law written
  - KCL at each unknown node
  - KVL around each window
- - Works on
  - Any circuit, drawn flat or not
  - Circuits that can be drawn flat, with no crossing wires
- - Good when
  - There are few nodes, or current sources
  - There are few windows, or voltage sources
```

## Worked example

```quarry-example
id: electrical-engineering/dc-circuit-analysis/kirchhoff-nodal-and-mesh-analysis/example
title: Two supplies on one load
q: A 17 V supply feeds node A through 2 kΩ, and a 5 V rechargeable battery with room for more charge is joined to node A through 5 kΩ. A 4 kΩ load runs from A to ground, and the − ends of both sources are at ground. Find the voltage at A and the current in each resistor.
steps:
- do: 'KCL at A, every current leaving: [[V − 17|2]] + [[V − 5|5]] + [[V|4]] = 0.'
  because: A has three neighbors, at 17 V, 5 V and 0 V, and no current source feeds it. With kΩ on the bottom, each term is in mA.
- do: 'Multiply by 20: 10(V − 17) + 4(V − 5) + 5V = 0, so 19V = 190 and V = 10 V.'
  because: "20 is the smallest number that 2, 5 and 4 all divide."
- do: 'Currents leaving A: [[10 − 17|2]] = −3.5 mA, [[10 − 5|5]] = 1 mA and [[10|4]] = 2.5 mA.'
  because: The minus sign says that 3.5 mA comes in from the 17 V supply. The 1 mA goes into the 5 V battery, so that battery is being charged.
a: A is at 10 V. 3.5 mA arrives through the 2 kΩ, 1 mA leaves through the 5 kΩ, and 2.5 mA leaves through the load
check: 'In: 3.5 mA. Out: 1 + 2.5 = 3.5 mA. And 10 V lies between the lowest neighbor, 0 V, and the highest, 17 V.'
```

## The trap

Mixing directions in one node equation. If one resistor current is written as leaving the node and the next as arriving, each term looks right and the sum is wrong. Put the voltage of the node you are at first in every top: [[V − 17|2]], [[V − 5|5]], [[V|4]].

## Other ways to see it

```quarry-ways
- label: 'Nodes: how high is each point'
  text: Think of the node voltages as heights above the ground node. Every resistor is a slope between two heights, and its current runs downhill at [[V_{a} − V_{b}|R]]. Once the heights are known, so is the current in every resistor.
- label: 'Meshes: a current for each window'
  text: Draw the circuit flat and send one clockwise current around each window. A resistor on the outer edge carries one of these currents. A resistor between two windows carries the difference of its two. The worked example's circuit has two windows, so it gives two equations, one in each row here.
  visual:
    kind: matrix_grid
    params:
      heading: Two windows, KVL
      labels:
      - I1
      - I2
      - volts
      rows:
      - - 6
        - -4
        - 17
      - - -4
        - 9
        - -5
      augmented: true
    caption: "6I1 − 4I2 = 17 and −4I1 + 9I2 = −5, with the currents in mA. They give I1 = 3.5 and I2 = 1."
- label: A shortcut you can check by eye
  text: At a node fed only through resistors, the voltage is an average of the voltages around it, and the smaller resistors pull harder. So the answer must lie between the lowest and the highest of its neighbors. A result outside that range shows a slip.
```

## Common mistakes

```quarry-counter
- wrong: Every current in a node equation has to be written as leaving.
  why: KCL asks for one direction kept through the whole equation. Turn the sign of every term around, and leaving becomes arriving.
  right: '[[17 − V|2]] + [[5 − V|5]] + [[0 − V|4]] = 0, with all three arriving, gives V = 10 V as well.'
- wrong: Mesh analysis works on every circuit.
  why: Windows exist only in a drawing with no crossing wires, and some circuits cannot be drawn that way.
  right: Use nodal analysis when the circuit cannot be drawn flat. It needs no flat drawing.
```

## Tips

- With resistances in kΩ and voltages in V, every term of a node equation is in mA.
- Clear the fractions first. Multiply every term, the right side included.
- A current source on the outer edge of a window sets that window's current, so that window needs no KVL equation.

## Reminders

```quarry-remind
- skill: Ohm's law and resistor dividers
  text: The current from a to b through R is I = [[V_{a} − V_{b}|R]]. Nodal analysis puts that into KCL, and mesh analysis puts V = I · R into KVL.
- skill: Two equations with two unknowns
  text: Multiply the equations so that one unknown has opposite numbers in front, add them, and put the result back.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/dc-circuit-analysis/kirchhoff-nodal-and-mesh-analysis/ladder/rung-1-a-divider-by-nodes
  title: 'Rung 1: a divider by nodes'
  q: A 24 V supply feeds node A through 3.9 kΩ, and 8.1 kΩ runs from A to ground. Find the voltage at A with one node equation.
  steps:
  - do: '[[V − 24|3.9]] + [[V|8.1]] = 0.'
    because: Two resistors meet at A, and nothing else feeds it.
  - do: "8.1(V − 24) + 3.9V = 0, so 12V = 194.4 and V = 16.2 V."
    because: Multiply every term by 3.9 · 8.1 to clear both bottoms.
  a: "16.2 V"
  check: It is a voltage divider, and 24 · [[8.1|12]] = 16.2 V.
- id: electrical-engineering/dc-circuit-analysis/kirchhoff-nodal-and-mesh-analysis/ladder/rung-2-a-current-source
  title: 'Rung 2: a current source'
  q: A current source pushes 6 mA into node A. From A, 2.5 kΩ runs to ground and 7.5 kΩ runs to a 3 V battery whose − end is at ground. Find the voltage at A.
  steps:
  - do: '[[V|2.5]] + [[V − 3|7.5]] = 6.'
    because: The currents leaving through the resistors add up to the 6 mA pushed in.
  - do: 'Multiply by 7.5: 3V + V − 3 = 45, so 4V = 48 and V = 12 V.'
    because: "7.5 ÷ 2.5 = 3 and 6 · 7.5 = 45."
  a: "12 V"
  check: '[[12|2.5]] = 4.8 mA and [[12 − 3|7.5]] = 1.2 mA leave, and 4.8 + 1.2 = 6 mA.'
- id: electrical-engineering/dc-circuit-analysis/kirchhoff-nodal-and-mesh-analysis/ladder/rung-3-the-same-circuit-by-windows
  title: 'Rung 3: the same circuit by windows'
  q: Solve the worked example again by mesh analysis. Ground runs along the foot of the drawing, and both sources have their + ends at the top. The left window holds the 17 V supply, the 2 kΩ and the 4 kΩ. The right window holds the 4 kΩ, the 5 kΩ and the 5 V battery. Let I_{1} and I_{2} be their clockwise currents.
  steps:
  - do: 'Left: 17 − 2I_{1} − 4(I_{1} − I_{2}) = 0, so 6I_{1} − 4I_{2} = 17.'
    because: The supply is a rise. The shared 4 kΩ carries I_{1} down and I_{2} up, so I_{1} − I_{2} in all.
  - do: 'Right: −4(I_{2} − I_{1}) − 5I_{2} − 5 = 0, so −4I_{1} + 9I_{2} = −5.'
    because: Going clockwise, you go into the 5 V battery at its + end, which is a drop.
  - do: 'Twice the first equation plus three times the second: 12I_{1} − 8I_{2} − 12I_{1} + 27I_{2} = 34 − 15, so 19I_{2} = 19 and I_{2} = 1 mA.'
    because: The multiples are chosen so that I_{1} cancels.
  - do: "6I_{1} = 17 + 4 = 21, so I_{1} = 3.5 mA. The 4 kΩ carries 3.5 − 1 = 2.5 mA downward."
    because: Put I_{2} back into the first equation, then take the difference for the shared resistor.
  a: I_{1} = 3.5 mA and I_{2} = 1 mA, so the load carries 2.5 mA
  check: The load's voltage is 2.5 · 4 = 10 V, which is the node voltage found before. Around the outer edge, 17 − 2 · 3.5 − 5 · 1 − 5 = 0.
- id: electrical-engineering/dc-circuit-analysis/kirchhoff-nodal-and-mesh-analysis/ladder/rung-4-two-unknown-nodes
  title: 'Rung 4: two unknown nodes'
  q: An 18 V supply feeds node A through 2 kΩ. From A, 6 kΩ runs to ground and 3 kΩ runs to node B. From B, 1.8 kΩ runs to ground, and a current source pushes 4 mA into B. Find both node voltages.
  steps:
  - do: 'At A: [[V_{A} − 18|2]] + [[V_{A}|6]] + [[V_{A} − V_{B}|3]] = 0. Multiply by 6 and halve: 3V_{A} − V_{B} = 27.'
    because: "3(V_{A} − 18) + V_{A} + 2(V_{A} − V_{B}) = 0 gives 6V_{A} − 2V_{B} = 54."
  - do: 'At B: [[V_{B} − V_{A}|3]] + [[V_{B}|1.8]] = 4. Multiply by 9: −3V_{A} + 8V_{B} = 36.'
    because: "3(V_{B} − V_{A}) + 5V_{B} = 36."
  - do: 'Add the two equations: 7V_{B} = 63, so V_{B} = 9 V. Then 3V_{A} = 36 and V_{A} = 12 V.'
    because: "3V_{A} and −3V_{A} cancel."
  a: V_{A} = 12 V and V_{B} = 9 V
  check: At A, 3 mA comes in and [[12|6]] + [[12 − 9|3]] = 2 + 1 = 3 mA goes out. At B, 1 + 4 = 5 mA comes in and [[9|1.8]] = 5 mA goes out.
- id: electrical-engineering/dc-circuit-analysis/kirchhoff-nodal-and-mesh-analysis/ladder/rung-5-a-battery-between-two-nodes
  title: 'Rung 5: a battery between two nodes'
  q: A 4.5 V battery is joined between nodes A and B, with its + end at A. Neither node is ground. A current source pushes 6 mA into A. From A, 4 kΩ runs to ground, and from B, 2 kΩ runs to ground. Find both node voltages.
  steps:
  - do: 'Ring around A and B: [[V_{A}|4]] + [[V_{B}|2]] = 6.'
    because: The battery's current is unknown, but it stays inside the ring, so KCL for the ring leaves it out.
  - do: The battery gives V_{A} = V_{B} + 4.5.
    because: Its + end is at A, so A is 4.5 V higher.
  - do: 'Multiply the first equation by 4: V_{A} + 2V_{B} = 24, so 3V_{B} + 4.5 = 24, V_{B} = 6.5 V and V_{A} = 11 V.'
    because: Put V_{B} + 4.5 in place of V_{A}.
  a: V_{A} = 11 V and V_{B} = 6.5 V
  check: '[[11|4]] = 2.75 mA and [[6.5|2]] = 3.25 mA go to ground, and they add to 6 mA. Across the battery, 11 − 6.5 = 4.5 V.'
```

## Flash cards

```quarry-flash
- id: electrical-engineering/dc-circuit-analysis/kirchhoff-nodal-and-mesh-analysis/flash/which-law-does-nodal-analysis-write
  q: Which law does nodal analysis write, and which does mesh analysis write?
  a: Nodal analysis writes KCL at each unknown node. Mesh analysis writes KVL around each window.
- id: electrical-engineering/dc-circuit-analysis/kirchhoff-nodal-and-mesh-analysis/flash/two-windows-share-a-resistor-their
  q: Two windows share a resistor. Their clockwise currents are 5 mA and 2 mA. What does the resistor carry?
  a: "3 mA, the difference of the two, in the direction of the 5 mA."
- id: electrical-engineering/dc-circuit-analysis/kirchhoff-nodal-and-mesh-analysis/flash/when-do-you-draw-a-supernode
  q: When do you draw a supernode?
  a: When a voltage source joins two nodes whose voltages are both unknown.
```
