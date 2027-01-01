---
id: eeba2cf3-6a07-59cd-9a80-7d2a7d0d0faa
slug: overview
title: DC circuit analysis
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/dc-circuit-analysis
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - charge-voltage-current-and-power
  - passive-sign-convention
  - kirchhoffs-current-and-voltage-laws
  - ohms-law-and-resistor-dividers
  - parallel-resistors-and-current-dividers
  - kirchhoff-nodal-and-mesh-analysis
  - dependent-sources
  - linearity-and-superposition
  - superposition-thevenin-and-norton
  - maximum-power-transfer
---

# DC circuit analysis

## The story

This unit is about circuits whose voltages and currents hold steady, known as direct-current or DC circuits. It begins with what charge, current, voltage and power count, and with a way of drawing arrows that tells a part that gives energy from a part that takes it. Two laws by Kirchhoff and one by Ohm then give the equations of a circuit, and you solve it first by folding up series and parallel groups, then by nodal and mesh analysis. The last lessons add dependent sources, superposition, the Thevenin and Norton equivalents, and the load that draws the most power from a source. All the circuits run at 24 V or less.

## In picture-book words

```quarry-eli5
text: |-
  Picture water going around a closed loop of pipe. A pump lifts it, it squeezes through a narrow stretch, it turns a small wheel, and it comes back to the pump. No water is lost on the way. What the pump puts in and the wheel takes out is energy.

  An electric circuit is a loop of the same kind. The battery is the pump, and the lift it gives is the **voltage**. The flow is the **current**. The narrow stretch is a resistor, and how hard it is to squeeze through is its **resistance**.

  This unit is a set of ways to answer one question about such loops: how much flows where? Two rules do most of the work. Whatever flows into a junction flows out again, and whatever is lifted on a trip around the loop comes down again.
visual:
  kind: labeled_schematic
  params:
    template: circuit_basic
    callouts:
    - x: 92
      "y": 100
      label: 'Pump: battery'
    - x: 158
      "y": 50
      label: 'Narrow stretch: resistor'
    - x: 208
      "y": 100
      label: 'Flow: current'
    - x: 160
      "y": 150
      label: 'Wheel: lamp'
  caption: 'The water loop drawn as a circuit: the battery on the left lifts, the resistor at the top is the narrow stretch, and the lamp at the bottom is the wheel.'
```

## The plan

```quarry-plan
know:
- Current is coulombs each second, voltage is joules for each coulomb, and P = V · I.
- 'Arrow in at the + end: P = V · I is the power absorbed. A negative P means that the part delivers.'
- 'KCL: at a node, current in equals current out. KVL: around a loop, rises and drops add to zero.'
- V = I · R for a resistor. Series parts share one current, and parallel parts share one voltage.
- 'To turn a source off: a wire for a voltage source, a gap for a current source, and leave dependent sources alone.'
rebuild:
- 'The voltage divider. Rebuild it from one common current: I = [[V_{s}|R_{1} + R_{2}]], then V_{2} = I · R_{2}.'
- 'The parallel formula. Rebuild it from one common voltage: the currents add, so the reciprocals of the resistances add.'
- The current divider. Rebuild it from V = I · R_{eq}, then divide by the resistance of the path you want.
- P_{max} = [[V_{Th}²|4R_{Th}]]. Rebuild it from half the voltage across a load equal to R_{Th}.
sheet:
- 'Steady flow: I = [[q|t]]. Changing flow: i(t) = [[dq|dt]]. V = [[E|q]]. Arrow in at the + end: P = V · I, and in a resistor also P = I² · R = [[V²|R]].'
- 'Series: R_{eq} = R_{1} + R_{2}. Parallel: R_{eq} = [[R_{1} · R_{2}|R_{1} + R_{2}]].'
- 'Dividers: V_{2} = V_{s} · [[R_{2}|R_{1} + R_{2}]] and I_{1} = I · [[R_{2}|R_{1} + R_{2}]].'
- 'Node equation: the sum of [[this node − other node|R]] equals the current pushed in by current sources. Two unknown nodes with a voltage source between them share one equation.'
- V_{Th} = open-circuit voltage, I_{N} = short-circuit current, R_{Th} = [[V_{Th}|I_{N}]] when I_{N} is not 0.
- 'Most power to a load resistor: R_{L} = R_{Th}.'
devices:
- Voltage across, current through.
- 'Node: in = out. Loop: ups and downs cancel.'
- Zero volts, wire. Zero amperes, gap.
- Milliamperes times kilohms give volts.
```

## Refreshers

```quarry-refresh
id: electrical-engineering/dc-circuit-analysis/refresh/si-prefixes-and-engineering-notation
title: SI prefixes and engineering notation
plain: Circuit values run from millionths to millions, so a letter in front of the unit stands for a power of ten. Micro (μ) is 10^{−6}, milli (m) is 10^{−3}, kilo (k) is 10³ and mega (M) is 10^{6}. When two quantities multiply, their prefixes multiply too. In this unit, current is in amperes (A), resistance in ohms (Ω) and voltage in volts (V), and an ampere times an ohm is a volt.
why: Powers of ten multiply by adding their exponents. Milli times kilo is 10^{−3} · 10³ = 10^{0} = 1, so the two prefixes cancel. That is why milliamperes times kilohms give volts with no prefix at all.
steps:
- 'The problem: multiply 3.2 mA by 1.5 kΩ.'
- 'Write each prefix as a power of ten: 3.2 · 10^{−3} A and 1.5 · 10³ Ω.'
- 'Multiply the numbers: 3.2 · 1.5 = 4.8.'
- 'Add the exponents: −3 + 3 = 0, and 10^{0} = 1.'
- 'The result is 4.8 V. Check: 0.0032 · 1,500 = 4.8.'
tryit:
- id: electrical-engineering/dc-circuit-analysis/refresh/si-prefixes-and-engineering-notation/try/0-6-ma-times-12-k
  q: "0.6 mA times 12 kΩ?"
  a: "7.2 V, because 0.6 · 12 = 7.2 and milli cancels kilo."
- id: electrical-engineering/dc-circuit-analysis/refresh/si-prefixes-and-engineering-notation/try/9-v-divided-by-1-8-k
  q: "9 V divided by 1.8 kΩ?"
  a: "5 mA, because 9 ÷ 1.8 = 5 and dividing by kilo gives milli."
counter:
- wrong: "2 mA · 4 kΩ = 8 mV."
  why: The milli has already been used up by the kilo.
  right: "2 mA · 4 kΩ = 8 V."
tips:
- mA times kΩ gives V. V divided by kΩ gives mA. V times mA gives mW.
visual:
  kind: value_rows
  params:
    headings:
    - Prefix
    - Multiplies by
    rows:
    - - mega (M)
      - "1,000,000"
    - - kilo (k)
      - "1,000"
    - - milli (m)
      - "0.001"
    - - micro (μ)
      - "0.000001"
    focus:
    - 2
    - 3
  caption: 'Kilo and milli undo each other: 1,000 · 0.001 = 1.'
```

```quarry-refresh
id: electrical-engineering/dc-circuit-analysis/refresh/solving-two-linear-equations
title: Solving a two-variable linear system
plain: 'Two unknowns need two equations, and the two must neither say the same thing twice nor contradict each other. Multiply one equation, or both, so that one unknown has opposite numbers in front of it. Add the equations and that unknown is gone. If an equation has fractions, clear them first: multiply every term, on both sides, by a number that all the bottoms divide.'
why: Multiplying both sides of an equation by the same number, other than 0, keeps it true. Adding two true equations gives a third true one. The multiples are chosen so that the third one has a single unknown left.
steps:
- 'The problem: 4x − y = 10 and −2x + 3y = 15.'
- 'Multiply the second equation by 2, because 4x and −4x will cancel: −4x + 6y = 30.'
- 'Add it to the first: 5y = 40, so y = 8.'
- 'Put y = 8 into the first equation: 4x − 8 = 10, so 4x = 18 and x = 4.5.'
- 'Check in the second: −2 · 4.5 + 3 · 8 = −9 + 24 = 15.'
tryit:
- id: electrical-engineering/dc-circuit-analysis/refresh/solving-two-linear-equations/try/v-6-3-v-5
  q: Take 6 from a voltage V and divide by 3. Add a fifth of V, and the result is 2. Write the equation, clear the fractions and find V.
  a: '[[V − 6|3]] + [[V|5]] = 2. Multiply every term by 15: 5V − 30 + 3V = 30, so 8V = 60 and V = 7.5.'
- id: electrical-engineering/dc-circuit-analysis/refresh/solving-two-linear-equations/try/x-2y-11-and-x
  q: One number plus twice a second number makes 11. The first minus the second makes 2. What are the two numbers?
  a: "5 and 3. Call them x and y: x + 2y = 11 and x − y = 2. Take the second equation from the first: 3y = 9, so y = 3 and x = 5."
counter:
- wrong: '[[V|3]] + [[V|6]] = 2 becomes 2V + V = 2.'
  why: The left side was multiplied by 6 and the right side was not.
  right: "2V + V = 12, so V = 4."
tips:
- Test your two values in the equation you did not use last.
visual:
  kind: matrix_grid
  params:
    heading: Two equations
    labels:
    - x
    - "y"
    - total
    rows:
    - - 4
      - -1
      - 10
    - - -2
      - 3
      - 15
    augmented: true
  caption: "4x − y = 10 and −2x + 3y = 15 in rows. Twice the second row cancels the 4 in the first column."
```

```quarry-refresh
id: electrical-engineering/dc-circuit-analysis/refresh/adding-reciprocals
title: Adding reciprocals
plain: 'The reciprocal of a number other than 0 is 1 divided by it: the reciprocal of 4 is [[1|4]]. To add two reciprocals, write both with the same bottom number and add the tops. If the sum is the reciprocal of the number you want, turn it over at the end.'
why: Fractions can be added only when they count pieces of one size. Writing [[1|4]] as [[3|12]] cuts it into the same twelfths as [[1|12]], and then the pieces can be counted together.
steps:
- 'The problem: find R when [[1|R]] = [[1|12]] + [[1|4]].'
- Both 12 and 4 divide 12, so write [[1|4]] as [[3|12]].
- 'Add the tops: [[1|12]] + [[3|12]] = [[4|12]].'
- 'So [[1|R]] = [[4|12]]. Turn both sides over: R = [[12|4]] = 3.'
- 'Check: [[1|3]] = [[4|12]], the same sum.'
tryit:
- id: electrical-engineering/dc-circuit-analysis/refresh/adding-reciprocals/try/1-r-1-24-1
  q: The reciprocal of R is the sum of the reciprocals of 24 and 8. What is R?
  a: R = 6, because [[1|24]] + [[3|24]] = [[4|24]].
- id: electrical-engineering/dc-circuit-analysis/refresh/adding-reciprocals/try/1-r-1-10-1
  q: The reciprocal of R is the sum of the reciprocals of 12 and 20. Neither number divides the other. What is R?
  a: R = 7.5, because [[1|12]] + [[1|20]] = [[5|60]] + [[3|60]] = [[8|60]], and 60 ÷ 8 = 7.5.
counter:
- wrong: '[[1|12]] + [[1|4]] = [[1|16]].'
  why: The bottom numbers name the size of the pieces. They are not added.
  right: '[[1|12]] + [[1|4]] = [[4|12]] = [[1|3]].'
tips:
- 'Do not forget the last step: turn the sum over.'
visual:
  kind: fraction_bars
  params:
    fractions:
    - - 1
      - 12
    - - 3
      - 12
    - - 4
      - 12
  caption: One twelfth and three twelfths make four twelfths, which is one third.
```

## Vocabulary

```quarry-vocab
- id: electrical-engineering/dc-circuit-analysis/term/charge
  term: charge
  plain: The property of particles that electricity moves, counted in coulombs (C). It comes in two kinds, positive and negative.
  like: The water in a closed loop of pipe.
  example: A current of 2 A for 3 s carries 6 C.
  visual:
    kind: note
    params:
      lines:
      - q = I · t
      - "2 A · 3 s = 6 C"
    caption: Charge is current times time.
- id: electrical-engineering/dc-circuit-analysis/term/current
  term: current
  plain: The charge that passes a point each second, in amperes (A). A current is positive when positive charge would move along its arrow, and negative when it would move against it.
  like: Liters of water passing through a pipe each second.
  example: "27 C in 90 s is a current of 0.3 A."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Charge
        - "27 C"
      - - Time
        - "90 s"
      - - Current
        - "0.3 A"
    caption: 'Divide the charge by the time: 27 ÷ 90 = 0.3.'
- id: electrical-engineering/dc-circuit-analysis/term/voltage
  term: voltage
  plain: 'The difference in electric potential between two points, in volts (V): the joules that each coulomb gives up on the way from the higher point to the lower one, or gains on the way up.'
  like: The height of a waterfall, from top to bottom.
  example: "2.5 C giving up 45 J means 18 V."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Energy
        - "45 J"
      - - Charge
        - "2.5 C"
      - - Voltage
        - "18 V"
    caption: 'Divide the energy by the charge: 45 ÷ 2.5 = 18.'
- id: electrical-engineering/dc-circuit-analysis/term/power
  term: power
  plain: The energy a part takes in each second, in watts (W). For any part it is the voltage across it times the current that goes in at its + end. A negative power means that the part gives energy out.
  like: 'How hard a water wheel works: the height of the fall and the flow together.'
  example: "4.8 V and 0.3 A make 1.44 W."
  visual:
    kind: note
    params:
      lines:
      - P = V · I
      - "4.8 V · 0.3 A = 1.44 W"
    caption: Joules for each coulomb, times coulombs each second.
- id: electrical-engineering/dc-circuit-analysis/term/passive-sign-convention
  term: passive sign convention
  plain: Drawing the current arrow into the end marked +, so that P = V · I is positive for a part that absorbs and negative for one that delivers.
  like: One column on a bank statement, with a sign that tells money in from money out.
  example: A 7.4 V battery sending 0.45 A out of its + end has P = −3.33 W.
  visual:
    kind: value_rows
    params:
      headings:
      - Arrow goes in
      - Power
      rows:
      - - at the + end
        - P = V · I
      - - at the − end
        - P = −V · I
      focus:
      - 1
    caption: The marked row is the passive sign convention.
- id: electrical-engineering/dc-circuit-analysis/term/node
  term: node
  plain: All the points of a circuit that are joined to one another by wire alone, with no part between them. The wires of a drawing have no resistance, so a node has one voltage throughout.
  like: 'A pond: its surface has one level everywhere.'
  example: Three parts whose ends are all twisted together meet at one node.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          A[Wire in] -->|0.9 A| N[Node N]
          N -->|0.35 A| B[Wire out]
          N -->|0.55 A| C[Wire out]
    caption: 'One node with three wires: 0.9 A in, 0.35 A and 0.55 A out.'
- id: electrical-engineering/dc-circuit-analysis/term/kirchhoff-s-current-law
  term: Kirchhoff's current law
  plain: At every node, the currents flowing in add up to the currents flowing out. Its short name is KCL.
  like: 'Water pipes at a joint: what comes in goes out.'
  example: "2.6 A and 0.75 A in, 1.9 A and 1.45 A out."
  visual:
    kind: note
    params:
      lines:
      - 'in: 2.6 + 0.75 = 3.35 A'
      - 'out: 1.9 + 1.45 = 3.35 A'
    caption: The two sums at a node are equal.
- id: electrical-engineering/dc-circuit-analysis/term/kirchhoff-s-voltage-law
  term: Kirchhoff's voltage law
  plain: Around every closed loop, the voltage rises and drops add to zero. Its short name is KVL.
  like: 'A walk that ends where it began: the climbs equal the descents.'
  example: "21 V up, then 8.2 V, 3.7 V and 9.1 V down."
  visual:
    kind: note
    params:
      lines:
      - "21 − 8.2 − 3.7 − 9.1 = 0"
    caption: One rise and three drops around a loop.
- id: electrical-engineering/dc-circuit-analysis/term/resistance
  term: resistance
  plain: The volts a resistor needs for each ampere through it, in ohms (Ω).
  like: How narrow a hose is.
  example: "8 V across it and 2 mA through it means 4 kΩ."
  visual:
    kind: note
    params:
      lines:
      - R = [[V|I]]
      - "8 V ÷ 2 mA = 4 kΩ"
    caption: Volts for each ampere are ohms.
- id: electrical-engineering/dc-circuit-analysis/term/ohm-s-law
  term: Ohm's law
  plain: 'The voltage across a resistor is its current times its resistance: V = I · R.'
  like: Twice the push, twice the flow, through the same hose.
  example: "15 mA through 470 Ω makes 7.05 V."
  visual:
    kind: fntable
    params:
      in: V
      out: mA in 1.5 kΩ
      x:
      - 0
      - 3
      - 6
      - 9
      - 12
      "y":
      - 0
      - 2
      - 4
      - 6
      - 8
      eval:
      - 6
    caption: 'In a 1.5 kΩ resistor the current keeps in step with the voltage: 6 V gives 4 mA.'
- id: electrical-engineering/dc-circuit-analysis/term/series
  term: series
  plain: Parts joined end to end with no branch between them, so that one current passes through all of them.
  like: Beads on a single string.
  example: "1.2 kΩ, 2.7 kΩ and 3.6 kΩ in series act as 7.5 kΩ."
  visual:
    kind: note
    params:
      lines:
      - R_{eq} = R_{1} + R_{2} + R_{3}
      - "1.2 + 2.7 + 3.6 = 7.5 kΩ"
    caption: Series resistances add.
- id: electrical-engineering/dc-circuit-analysis/term/voltage-divider
  term: voltage divider
  plain: Two resistors in series that share out a voltage in the ratio of their resistances.
  like: Two people splitting a bill by the size of their orders.
  example: "30 kΩ and 20 kΩ across 22.5 V have 13.5 V and 9 V."
  visual:
    kind: value_rows
    params:
      headings:
      - Resistor
      - Voltage
      rows:
      - - "30 kΩ"
        - "13.5 V"
      - - "20 kΩ"
        - "9 V"
      - - "50 kΩ in all"
        - "22.5 V"
      focus:
      - 3
    caption: Three fifths of the resistance has three fifths of the voltage.
- id: electrical-engineering/dc-circuit-analysis/term/parallel
  term: parallel
  plain: Parts joined to each other at both ends, so that all of them have the same voltage.
  like: Checkouts side by side in a shop.
  example: "35 Ω and 14 Ω in parallel act as 10 Ω."
  visual:
    kind: note
    params:
      lines:
      - R_{eq} = [[R_{1} · R_{2}|R_{1} + R_{2}]]
      - "490 ÷ 49 = 10 Ω"
    caption: The product over the sum, for two resistors in parallel.
- id: electrical-engineering/dc-circuit-analysis/term/conductance
  term: conductance
  plain: The amperes a resistor passes for each volt across it, in siemens (S). It is 1 divided by the resistance.
  like: How wide a hose is.
  example: 'A 5 kΩ resistor passes 0.2 mA for each volt: 0.2 mS.'
  visual:
    kind: note
    params:
      lines:
      - G = [[1|R]]
      - "1 ÷ 5 kΩ = 0.2 mS"
    caption: Conductance is resistance turned over.
- id: electrical-engineering/dc-circuit-analysis/term/current-divider
  term: current divider
  plain: Two resistors in parallel that share out a current. Each path's share is the other path's resistance over the sum of the two.
  like: 'A river that forks: the freer channel takes more of the water.'
  example: "0.5 mA into 20 kΩ and 60 kΩ splits into 0.375 mA and 0.125 mA."
  visual:
    kind: value_rows
    params:
      headings:
      - Path
      - Current
      rows:
      - - "20 kΩ"
        - "0.375 mA"
      - - "60 kΩ"
        - "0.125 mA"
      - - Both
        - "0.5 mA"
      focus:
      - 3
    caption: A third of the resistance takes three times the current.
- id: electrical-engineering/dc-circuit-analysis/term/ground
  term: ground
  plain: The node whose voltage is called 0. All the other node voltages are measured from it.
  like: Sea level on a map of heights.
  example: With ground at the battery's − end, the + end of a 9 V battery is at 9 V.
  visual:
    kind: number_line
    params:
      lo: 0
      hi: 17
      lo_closed: true
      hi_closed: true
      marks:
      - - 0
        - ground
      - - 10
        - node A
      - - 17
        - supply
    caption: 'Heights above ground in one circuit: node A at 10 V and the supply''s + end at 17 V.'
- id: electrical-engineering/dc-circuit-analysis/term/nodal-analysis
  term: nodal analysis
  plain: Solving a circuit by giving each node a voltage and writing KCL at every node whose voltage is unknown, or once for two such nodes with a voltage source between them.
  like: Finding the level of each pond from what flows in and out of it.
  example: '[[V − 17|2]] + [[V − 5|5]] + [[V|4]] = 0 gives V = 10 V.'
  visual:
    kind: note
    params:
      lines:
      - '[[V − 17|2]] + [[V − 5|5]] + [[V|4]] = 0'
      - "19V = 190"
      - V = 10 V
    caption: One unknown node, one equation.
- id: electrical-engineering/dc-circuit-analysis/term/mesh-analysis
  term: mesh analysis
  plain: Solving a circuit drawn flat by giving each window a current that runs around it and writing KVL for each window.
  like: Runners on two oval tracks that share one straight.
  example: Windows with 3.5 mA and 1 mA send 2.5 mA through the resistor they share.
  visual:
    kind: matrix_grid
    params:
      heading: One row for each window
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
    caption: Two windows give two equations, with the answers I1 = 3.5 mA and I2 = 1 mA.
- id: electrical-engineering/dc-circuit-analysis/term/supernode
  term: supernode
  plain: Two nodes of unknown voltage joined by a voltage source, taken together in one KCL equation because the source's own current is unknown.
  like: 'Two rooms counted as one: people moving between them do not change the total.'
  example: With a 4.5 V battery between A and B, its + end at A, write one KCL for both, and V_{A} = V_{B} + 4.5.
  visual:
    kind: note
    params:
      lines:
      - '[[V_{A}|4]] + [[V_{B}|2]] = 6'
      - V_{A} − V_{B} = 4.5
    caption: One KCL for the pair, and one equation from the source between them.
- id: electrical-engineering/dc-circuit-analysis/term/independent-source
  term: independent source
  plain: On paper, a source that keeps its own value whatever the rest of the circuit does. A voltage source holds a voltage, and a current source drives a current.
  like: A radio that plays at one volume whatever happens in the room.
  example: A 9 V battery is close to a 9 V voltage source.
  visual:
    kind: value_rows
    params:
      headings:
      - Source
      - It keeps
      rows:
      - - Voltage
        - its volts
      - - Current
        - its amperes
      focus: []
    caption: Each kind holds one quantity and leaves the other to the circuit.
- id: electrical-engineering/dc-circuit-analysis/term/current-source
  term: current source
  plain: On paper, a source that drives a set current, whatever voltage that takes. A real one can do so only up to some highest voltage.
  like: A pump that moves the same liters each minute, however high the pipe.
  example: A 6 mA current source pushes 6 mA into 1 kΩ, at 6 V, or into 2 kΩ, at 12 V.
  visual:
    kind: value_rows
    params:
      headings:
      - Load
      - Current
      - Voltage
      rows:
      - - "1 kΩ"
        - "6 mA"
        - "6 V"
      - - "2 kΩ"
        - "6 mA"
        - "12 V"
      focus: []
    caption: The current stays at 6 mA, and the voltage follows the load.
- id: electrical-engineering/dc-circuit-analysis/term/dependent-source
  term: dependent source
  plain: A source whose voltage or current is set by another voltage or current in the same circuit. It is drawn as a diamond.
  like: Power steering, which pushes as hard as you turn.
  example: A source marked 2I_{x} pushes 2 mA when I_{x} = 1 mA.
  visual:
    kind: machine
    params:
      input: Ix = 1 mA
      rule: "2 × Ix"
      output: "2 mA"
    caption: The controlling current goes in, and the source's current comes out.
- id: electrical-engineering/dc-circuit-analysis/term/linear
  term: linear
  plain: Said of a circuit in which multiplying every independent source by one number multiplies every voltage and current by it, and the effects of separate sources add. Independent sources, fixed resistors and sources set in proportion to a voltage or current make linear circuits.
  like: 'A recipe: twice the ingredients, twice the cake.'
  example: If 8 V drives 3.2 mA through a resistor in the circuit, 16 V drives 6.4 mA.
  visual:
    kind: value_rows
    params:
      headings:
      - Source
      - Current
      rows:
      - - "8 V"
        - "3.2 mA"
      - - "11 V"
        - "4.4 mA"
      - - "16 V"
        - "6.4 mA"
      focus: []
    caption: Every row has 0.4 mA for each volt.
- id: electrical-engineering/dc-circuit-analysis/term/superposition
  term: superposition
  plain: Finding a voltage or current in a linear circuit by letting each independent source act alone and adding the results.
  like: Adding the light of two lamps on one page.
  example: "7.8 V from one source and 6 V from the other make 13.8 V."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Source 1
        - "7.8 V"
      - - Source 2
        - "6 V"
      - - Both
        - "13.8 V"
    caption: One pass for each independent source, then add.
- id: electrical-engineering/dc-circuit-analysis/term/short-circuit
  term: short circuit
  plain: A wire without resistance between two points, so that the voltage between them is 0 whatever the current is.
  like: An open door between two rooms.
  example: A voltage source that is turned off is replaced by a short circuit.
  visual:
    kind: note
    params:
      lines:
      - 'short circuit: V = 0'
      - stands in for a voltage source that is off
    caption: Zero volts, wire.
- id: electrical-engineering/dc-circuit-analysis/term/open-circuit
  term: open circuit
  plain: A gap between two points, so that the current between them is 0 whatever the voltage is.
  like: A raised drawbridge.
  example: A current source that is turned off is replaced by an open circuit.
  visual:
    kind: note
    params:
      lines:
      - 'open circuit: I = 0'
      - stands in for a current source that is off
    caption: Zero amperes, gap.
- id: electrical-engineering/dc-circuit-analysis/term/thevenin-equivalent
  term: Thevenin equivalent
  pronunciation: TEV-uh-nin
  plain: One voltage source V_{Th} in series with one resistor R_{Th} that acts, at two terminals, like a whole linear circuit with a definite open-circuit voltage.
  like: 'A stunt double: from where you stand, there is no difference.'
  example: A box that reads 2.4 V open and 1.8 V with 9 kΩ across it is 2.4 V in series with 3 kΩ.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          V[2.4 V source] --> R[RTh = 3 kΩ]
          R --> L[Any load]
    caption: 'The box of the example: 2.4 V in series with 3 kΩ, then the load.'
- id: electrical-engineering/dc-circuit-analysis/term/norton-equivalent
  term: Norton equivalent
  plain: One current source I_{N} in parallel with one resistor R_{Th} that acts, at two terminals, like a whole linear circuit whose R_{Th} is not 0.
  like: The same stunt double in a different coat.
  example: "3.2 mA in parallel with 4.5 kΩ is the same box as 14.4 V in series with 4.5 kΩ."
  visual:
    kind: note
    params:
      lines:
      - I_{N} = [[V_{Th}|R_{Th}]]
      - "14.4 V ÷ 4.5 kΩ = 3.2 mA"
    caption: The Norton current from the Thevenin pair.
- id: electrical-engineering/dc-circuit-analysis/term/source-transformation
  term: source transformation
  plain: Swapping a voltage source V in series with R for a current source [[V|R]] in parallel with the same R, its arrow toward the + terminal, or back again.
  like: Writing one amount in another currency.
  example: "7.5 V in series with 2.5 kΩ becomes 3 mA in parallel with 2.5 kΩ."
  visual:
    kind: note
    params:
      lines:
      - "7.5 V in series with 2.5 kΩ"
      - "3 mA in parallel with 2.5 kΩ"
    caption: Two forms of one source. The resistor keeps its value.
- id: electrical-engineering/dc-circuit-analysis/term/maximum-power-transfer-theorem
  term: maximum power transfer theorem
  plain: For a source with a fixed V_{Th} and R_{Th}, the load resistor that takes the most power has R_{L} = R_{Th}.
  like: The middle gear of a bicycle.
  example: "14.4 V and 4.5 kΩ give a 4.5 kΩ load 11.52 mW, and every other load less."
  visual:
    kind: value_rows
    params:
      headings:
      - Load
      - Power
      rows:
      - - "3.5 kΩ"
        - "11.34 mW"
      - - "4.5 kΩ"
        - "11.52 mW"
      - - "7.5 kΩ"
        - "10.8 mW"
      focus:
      - 2
    caption: The most power goes to the load equal to R_{Th}, 4.5 kΩ.
- id: electrical-engineering/dc-circuit-analysis/term/matched-load
  term: matched load
  plain: A load whose resistance equals the Thevenin resistance of the source that feeds it. It takes the most power, and R_{Th} takes as much again.
  like: A gear that suits the rider.
  example: "80 Ω is the matched load for a source with R_{Th} = 80 Ω."
  visual:
    kind: note
    params:
      lines:
      - R_{L} = R_{Th}
      - P_{max} = [[V_{Th}²|4R_{Th}]]
    caption: Equal resistances, half the voltage each.
```
