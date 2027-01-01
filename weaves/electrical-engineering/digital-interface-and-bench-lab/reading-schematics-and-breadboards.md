---
id: "65b427b5-1c81-5dbb-a8ad-4ec904f33e12"
slug: reading-schematics-and-breadboards
title: Reading schematics and breadboards
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/digital-interface-and-bench-lab/reading-schematics-and-breadboards
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Reading schematics and breadboards

## In plain words

A subway map tells you which stations are joined, and pays no attention to the bends in the tunnels. A **schematic** is that kind of map for a circuit. Symbols stand for the parts, and lines show what is joined to what. Everything joined by plain line is one node, a single electrical point. A **breadboard** lets you build the circuit without solder. Under its holes lie strips of metal. Each short row of five holes is one strip, so whatever you push into that row is joined together. The long rails along the edges carry the supply and 0 V. Building then means one thing: give every node of the schematic a row of its own.

## Picture

```quarry-visual
kind: stage_tiles
params:
  stages:
  - - Red rail
    - "9 V"
  - - Row A
    - "7.5 V"
  - - Row B
    - "3 V"
  - - Blue rail
    - "0 V"
caption: The worked example as four nodes. R1 bridges the first pair, R2 the second and R3 the third.
```

![A calculation drawn in stages](./assets/diagrams/reading-schematics-and-breadboards-picture-1.svg)

## Why it works

A short wire has almost no resistance, so its whole length is at nearly one voltage. Its shape and its path do not matter to a slow circuit, and a drawing may leave them out. That is why it is enough to get the nodes right: if every lead sits in the right node, the circuit is right, however untidy it looks. Nodes also tell you what to expect. You can work out the voltage of each one before you switch on. A reading that disagrees then points to the part that is wrong.

## The rule

One node, one row, or several rows joined by a wire. Two different nodes never share a row. On the schematic, lines are joined at a dot, or where one line ends on another. Lines that cross without a dot are not joined. Points with the same name, and all points with the same ground symbol, are one node even if no line runs between them.

## How to do it

1. Work only at 24 V DC or less, from a supply with its current limit set. A battery alone has no such limit, and a short circuit can make it and its wires burning hot. So feed the board through a part that limits the current, and put a fuse at the battery's terminal as well. Never bring the wires of a wall outlet to a breadboard.
2. Name the nodes on the schematic, and work out the voltage you expect at each of them.
3. Keep the supply off while you build. Red rail for the supply, blue rail for 0 V, and a row for every other node.
4. Place the chips across the groove first, then the other parts, one node after another. Tick off each lead on the schematic.
5. With the supply still off, check the direction of chips, diodes and marked capacitors, and check that the two rails are not joined.
6. Set the voltage, and set the current limit a little above what the circuit should draw. Switch on, and measure the nodes from the supply down.
7. If a part gets hot, or the supply goes to its current limit, switch off first and look for the reason afterward.

## Table

```quarry-table
head:
- On the schematic
- What it tells you
rows:
- - A dot where lines meet
  - They are joined, one node
- - Lines that cross, no dot
  - Not joined
- - A ground symbol
  - This point belongs to the 0 V node
- - The same label in two places
  - One node, with the line left out
- - A plus sign at a capacitor
  - This lead must be the more positive one
- - A notch or a dot on a chip with two rows of pins
  - With the notch at the top, pin 1 is the first pin on the left, seen from above. A dot stands beside it. The pins count on counterclockwise
```

## Worked example

```quarry-example
id: electrical-engineering/digital-interface-and-bench-lab/reading-schematics-and-breadboards/example
title: From a drawing to a board
q: A schematic shows a 9 V supply, R1 = 1 kΩ from the supply to node A, R2 = 3 kΩ from A to node B, and R3 = 2 kΩ from B to ground. A 10 μF capacitor with a plus sign at B goes from B to ground. How many nodes are there? Which leads share a row? What should each node measure?
steps:
- do: 'The nodes are the supply, A, B and 0 V. That makes 4: the two rails and two rows.'
  because: Each part has its two ends in two different nodes.
- do: Row A holds R1 and R2. Row B holds R2, R3 and the capacitor's plus lead. The red rail feeds R1, and the blue rail takes R3 and the other capacitor lead.
  because: Go through the nodes one at a time and list every lead that touches each of them.
- do: The current is [[9 V|1 + 3 + 2 kΩ]] = 1.5 mA.
  because: In a steady DC circuit no current enters the capacitor, so the three resistors are in series.
- do: A is at 9 − 1.5 · 1 = 7.5 V, and B is at 1.5 · 2 = 3 V.
  because: Milliamperes times kilohms give volts.
a: "4 nodes\nA: R1, R2. B: R2, R3 and the capacitor's plus lead\nExpect 9 V, 7.5 V, 3 V and 0 V"
check: 'R2 should have 1.5 · 3 = 4.5 V across it, and 7.5 − 3 = 4.5 V. Four parts have 8 leads: 1 on the red rail, 2 in row A, 3 in row B and 2 on the blue rail.'
```

## The trap

Putting a chip in backward. The supply then reaches the wrong pins, and the chip can overheat at once. Find pin 1 by the notch or the dot, and compare the supply pin and the 0 V pin with the data sheet before you switch on.

## Other ways to see it

```quarry-ways
- label: As a guest list
  text: Write down each node, and beside it every lead that belongs there. The supply's node has the red wire and one end of R1. Node A has the other end of R1 and one end of R2. A row on the board is a table for one such group. Seat each lead at its table, and the circuit is built.
- label: What lies under the holes
  text: Turn the board in your mind so that you look at its strips. The rows end at the groove down the middle, so the two halves of the board are separate. A chip sits across the groove with one line of pins on each side, and each pin gets a row to itself.
  visual:
    kind: value_rows
    params:
      headings:
      - These holes
      - Joined?
      rows:
      - - "5 in one row"
        - "yes"
      - - row to row
        - "no"
      - - over the groove
        - "no"
      - - along a rail
        - 'mostly: check'
      focus:
      - 2
      - 3
    caption: On some boards the rails are cut in the middle. Check yours with a meter while nothing is connected.
```

## Common mistakes

```quarry-counter
- wrong: Two lines cross on the schematic, so the wires are joined there.
  why: A drawing on flat paper cannot avoid crossings. They mean nothing without a dot.
  right: Only a dot joins them, or a line that ends on another line. If a drawing is unclear, ask what the circuit would do each way.
- wrong: A chip can sit on one side of the groove, with all its pins in the same half.
  why: The pins that face each other would then share rows, and each such pair would be joined.
  right: Set the chip across the groove, so that every pin has its own row.
```

## Tips

- Red wires for the supply, black for 0 V, other colors for signals. A wrong wire then shows at a glance.
- Keep wires short. Long loops pick up interference, and they matter more the faster the circuit is.
- Breadboard contacts are made for small currents. Read the limit in the maker's data sheet, and keep circuits that draw more off the board.

## Reminders

```quarry-remind
- skill: Resistors in series
  text: 'They carry one current, and their resistances add: 1 + 3 + 2 = 6 kΩ.'
- skill: Capacitors in DC steady state
  text: Once nothing changes any more, a capacitor carries no current, like a gap.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/digital-interface-and-bench-lab/reading-schematics-and-breadboards/ladder/rung-1-count-the-nodes
  title: 'Rung 1: count the nodes'
  q: Line P runs across the page. Line Q crosses it, and there is no dot. Line S ends on P, at a dot. How many nodes do the three lines make?
  steps:
  - do: S and P are one node.
    because: They meet at a dot.
  - do: Q is a node of its own.
    because: It crosses P without a dot, so it passes by.
  a: "2 nodes"
  check: 'On the board you would need two rows: one for P and S, and one for Q.'
- id: electrical-engineering/digital-interface-and-bench-lab/reading-schematics-and-breadboards/ladder/rung-2-both-leads-in-one-row
  title: 'Rung 2: both leads in one row'
  q: An LED that needs about 2 V is to run from 5 V through 1 kΩ. By mistake, both leads of the resistor, the supply's wire and the LED's lead are all in one row. What current was planned, and what happens now if the supply's limit is set to 20 mA?
  steps:
  - do: 'Planned: [[5 − 2|1 kΩ]] = 3 mA.'
    because: The resistor takes the 3 V that the LED leaves over.
  - do: With both leads in one row, the strip joins the ends of the resistor, and it drops 0 V.
    because: Both ends are the same node.
  - do: The LED now gets as much as the supply allows, 20 mA.
    because: Nothing else in the loop limits the current. The supply lowers its voltage until 20 mA is kept.
  a: "3 mA was planned. Now the supply's limit alone decides, and the LED gets 20 mA."
  check: 'Planned: 3 mA · 1 kΩ = 3 V for the resistor, and 3 + 2 = 5 V. Now the LED alone is across the supply. At the full 5 V it would take far more than 20 mA, so the limit does act.'
- id: electrical-engineering/digital-interface-and-bench-lab/reading-schematics-and-breadboards/ladder/rung-3-find-the-loose-lead
  title: 'Rung 3: find the loose lead'
  q: In the worked example, one resistor makes no contact. You measure 9 V at A and 0 V at B. Which resistor is it?
  steps:
  - do: With a gap in the loop, no current flows, so every resistor that does make contact drops 0 V.
    because: Voltage across a resistor is current times resistance.
  - do: A is at 9 V, so R1 makes contact and joins A to the supply. B is at 0 V, so R3 makes contact and joins B to ground.
    because: Without current, both ends of a resistor are at the same voltage.
  - do: The gap is at R2.
    because: It is the only place where the voltage changes, and it is the only part left.
  a: R2
  check: The other cases look different. With R1 loose, A and B are both at 0 V. With R3 loose, both are at 9 V.
  visual:
    kind: value_rows
    params:
      headings:
      - Loose part
      - A
      - B
      rows:
      - - none
        - "7.5 V"
        - "3 V"
      - - R1
        - "0 V"
        - "0 V"
      - - R2
        - "9 V"
        - "0 V"
      - - R3
        - "9 V"
        - "9 V"
      focus:
      - 3
    caption: Two readings are enough to tell the four cases apart.
- id: electrical-engineering/digital-interface-and-bench-lab/reading-schematics-and-breadboards/ladder/rung-4-what-the-current-limit-does
  title: 'Rung 4: what the current limit does'
  q: A circuit should draw 45 mA from 5 V, and the limit is set to 100 mA. A stray wire of 0.2 Ω joins the two rails. At the low voltage that is left, take the circuit's own current as nothing. What voltage is left between the rails, and how much heat is in the wire? Compare that with a limit of 3 A.
  steps:
  - do: The wire would take [[5 V|0.2 Ω]] = 25 A, so the supply goes to its limit.
    because: A supply with a current limit lowers its voltage until the limit is kept.
  - do: At 100 mA the wire has 0.1 · 0.2 = 0.02 V across it and takes 0.1² · 0.2 = 0.002 W.
    because: V = IR and P = I²R. All of the current takes the wire.
  - do: At 3 A it has 0.6 V across it and takes 3² · 0.2 = 1.8 W.
    because: "30 times the current makes 900 times the heat."
  a: "20 mV and 2 mW with the limit at 100 mA, against 0.6 V and 1.8 W at 3 A"
  check: 'Voltage times current gives the same powers: 0.02 · 0.1 = 0.002 W and 0.6 · 3 = 1.8 W. In a thin wire or a single contact, 1.8 W can burn a finger.'
```

## Flash cards

```quarry-flash
- id: electrical-engineering/digital-interface-and-bench-lab/reading-schematics-and-breadboards/flash/two-lines-cross-without-a-dot
  q: Two lines cross without a dot. Are they joined?
  a: No. They pass each other.
- id: electrical-engineering/digital-interface-and-bench-lab/reading-schematics-and-breadboards/flash/why-does-a-chip-sit-across
  q: Why does a chip sit across the groove of a breadboard?
  a: The groove separates the rows on its two sides, so facing pins are not joined.
- id: electrical-engineering/digital-interface-and-bench-lab/reading-schematics-and-breadboards/flash/what-do-you-set-before-you
  q: What do you set before you switch a bench supply on?
  a: The voltage, and a current limit a little above what the circuit should draw.
```
