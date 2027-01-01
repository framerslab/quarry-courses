---
id: "681befbd-5466-5ce5-bed4-ea6871c88bd8"
slug: overview
title: DC circuits and RC transients
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/dc-circuits-and-rc-transients
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - current-ohms-law-and-power
  - resistivity-and-drift-velocity
  - resistor-networks-and-kirchhoff
  - emf-and-internal-resistance
  - two-loop-circuits
  - rc-charging-and-discharging
  - rc-time-constants-and-energy
  - rc-circuits-with-several-resistors
---

# DC circuits and RC transients

## The story

This unit follows charge around closed paths made of batteries, resistors and capacitors. It starts with one part of a circuit: current, voltage, resistance and power, and what in a wire gives it its resistance. Two rules, one for the points where wires meet and one for closed loops, then turn any network into equations you can solve, with real batteries that lose some voltage inside. A capacitor adds time. Its voltage follows an exponential curve set by the time constant R C, and the last lessons trace where the energy goes and how the curve looks in larger circuits.

## In picture-book words

```quarry-eli5
text: |-
  Think of a garden fountain. A pump lifts the water, the water runs down through pipes and spouts, and it comes back to the pump. None of it is used up on the way. An electric circuit works like that: a battery lifts charge, and the charge comes down through lamps and wires and goes around again.

  How much water flows depends on how high the pump lifts it and how narrow the pipes are. Where a pipe splits, the water splits too, and it joins again further on. Those few ideas are enough to work out any circuit of batteries and resistors.

  Now put an empty tank in the path. It fills fast at first, because nothing pushes back, and then more and more slowly as the level climbs. A capacitor fills with charge in the same way.
visual:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        A[Battery lifts charge] --> B[Wire]
        B --> C[Lamp takes the energy]
        C --> D[Wire]
        D --> A
    title: Once around a circuit
  caption: The charge goes around and around. The energy goes one way, from the battery to the lamp.
```

## The plan

```quarry-plan
know:
- In a resistor V = I R, and P = I V = I² R = [[V²|R]].
- 'Series: the same current, and resistances add. Parallel: the same voltage, and reciprocals add.'
- Current in equals current out at a junction. The voltage changes around a loop add to 0.
- τ = R C. After one τ a capacitor that charges from empty is at 63%, after five at more than 99%.
- An empty capacitor acts like a wire at first. After a long time on steady batteries its branch acts like a cut.
rebuild:
- The series and parallel formulas. Rebuild them from the two rules and V = I R.
- The charging curve. Rebuild it from emf − I R − [[q|C]] = 0 with I = [[dq|dt]].
- The lost half, for a start from empty. Rebuild it as C emf² given less [[1|2]] C emf² stored.
sheet:
- R = [[ρ L|A]] and I = n e A v_{d}.
- 'Terminal voltage: emf − I r while supplying, emf + I r while being charged.'
- 'Signs on a walk: with the arrow −I R, against it +I R. In a battery from − to + it is +emf, from + to − it is −emf.'
- V_{C} = V_{end} + (V_{start} − V_{end}) e^{−t/τ}.
- 'Heat of charging from V_{1} until full: [[1|2]] C (emf − V_{1})².'
devices:
- Amperes are coulombs per second, volts are joules per coulomb, so amperes times volts are watts.
- 'Another door empties the hall faster: a resistor added in parallel lowers the resistance.'
- Start, end, time constant.
```

## Refreshers

```quarry-refresh
id: physics-2/dc-circuits-and-rc-transients/refresh/prefixes-from-micro-to-mega
title: Prefixes from micro to mega
plain: Circuits use very small currents and capacitances and very large resistances, so their units wear prefixes. Micro (µ) is a millionth, 10^{−6}. Milli (m) is a thousandth, 10^{−3}. Kilo (k) is a thousand, 10³. Mega (M) is a million, 10^{6}. A prefix is a number, so you can multiply and divide prefixes as you do powers of ten.
why: Powers of ten multiply by adding their exponents. Kilo times micro is 10³ · 10^{−6} = 10^{−3}, which is milli. That is how kilohms times microfarads give milliseconds.
steps:
- 'The problem: multiply 150 kΩ by 20 µF.'
- 'Write each prefix as a power of ten: 150 × 10³ Ω and 20 × 10^{−6} F.'
- 'Multiply the numbers: 150 · 20 = 3,000. Add the exponents: 3 − 6 = −3.'
- The product is 3,000 × 10^{−3} = 3.0. Ohms times farads are seconds, so it is 3.0 s.
- 'Check by the prefixes: kilo times micro is milli, and 3,000 ms is 3.0 s.'
tryit:
- id: physics-2/dc-circuits-and-rc-transients/refresh/prefixes-from-micro-to-mega/try-1
  q: Write 45 mA in amperes.
  a: "0.045 A, because 45 × 10^{−3} = 0.045."
- id: physics-2/dc-circuits-and-rc-transients/refresh/prefixes-from-micro-to-mega/try-2
  q: Divide 6.0 V by 2.0 kΩ. Give the answer in milliamperes.
  a: "3.0 mA, because dividing by 10³ is the same as multiplying by 10^{−3}."
visual:
  kind: value_rows
  params:
    headings:
    - Prefix
    - Means
    - Example
    rows:
    - - mega, M
      - "1,000,000"
      - "3 MΩ"
    - - kilo, k
      - "1,000"
      - "150 kΩ"
    - - milli, m
      - "0.001"
      - "45 mA"
    - - micro, µ
      - "0.000001"
      - "20 µF"
    focus: []
  caption: Each prefix in this list is 1,000 times the next, except for the step from kilo to milli, which is 1,000,000.
counter:
- wrong: Reading 20 µF as 0.020 F.
  why: That is milli. Micro is a thousand times smaller.
  right: "20 µF = 20 × 10^{−6} F = 0.000020 F."
tips:
- Capital M is mega and small m is milli, and they differ by a factor of a billion.
```

```quarry-refresh
id: physics-2/dc-circuits-and-rc-transients/refresh/exponential-growth-and-decay
title: Exponential growth and decay
plain: 'Some quantities change by the same factor in equal times. A decay may go 100, 50, 25, 12.5: a half each time. Such a decay is written with the number e ≈ 2.718, as y = y_{0} e^{−x}, where y_{0} is the start and x counts how much time has gone by. Each time x grows by 1, y is multiplied by e^{−1} = 0.368. The natural logarithm ln undoes e: if e^{−x} = 0.5, then −x = ln 0.5 = −0.693. A growth has +x in place of −x.'
why: The number e is chosen for its slope. The slope of y_{0} e^{−x} at every point is −y, the height itself with a minus sign. So whenever something falls at a rate in proportion to how much is left, this curve describes it.
steps:
- 'The problem: y = 80 e^{−t/5}, with t in seconds. Find y at t = 10, and the time when y = 20.'
- At t = 10 the exponent is −[[10|5]] = −2. y = 80 e^{−2} = 80 · 0.135 = 10.8.
- 'For y = 20, divide by 80 to leave the exponential alone: e^{−t/5} = 0.25.'
- 'Take ln of both sides: −[[t|5]] = ln 0.25 = −1.386.'
- 'Multiply by −5: t = 6.93 s, about 6.9 s.'
- 'Check: 80 e^{−6.93/5} = 80 · 0.25 = 20. And 10 s is later than 6.9 s, so y has to be smaller there, and 10.8 is less than 20.'
tryit:
- id: physics-2/dc-circuits-and-rc-transients/refresh/exponential-growth-and-decay/try-1
  q: y = 60 e^{−t/4}. What is y at t = 4?
  a: About 22, because 60 e^{−1} = 60 · 0.368 = 22.1.
- id: physics-2/dc-circuits-and-rc-transients/refresh/exponential-growth-and-decay/try-2
  q: e^{−t/4} = 0.10. What is t?
  a: About 9.2, because −[[t|4]] = ln 0.10 = −2.303.
visual:
  kind: graph
  params:
    fn: exp
    a: 100
    b: -1
    xr:
    - 0
    - 5
    yr:
    - 0
    - 110
    points:
    - - 0
      - 100
      - "100"
    - - 1
      - 36.8
      - "36.8"
    - - 2
      - 13.5
      - "13.5"
    - - 3
      - 5
      - "5.0"
  caption: y = 100 e^{−x}. Each step of 1 to the right leaves 36.8% of the height before it.
counter:
- wrong: e^{−2} is twice e^{−1}, or half of it.
  why: Adding 1 to x multiplies by 0.368. It does not add or halve.
  right: e^{−2} = 0.368 · 0.368 = 0.135.
tips:
- 'Three numbers cover most problems: e^{−1} = 0.37, e^{−2} = 0.14 and ln 2 = 0.69.'
- Use the ln key of a calculator, not log. On most calculators the log key undoes powers of 10.
```

```quarry-refresh
id: physics-2/dc-circuits-and-rc-transients/refresh/solving-two-linear-equations
title: Solving two linear equations
plain: Two unknown numbers need two equations that say different things. Multiply the equations until one unknown has the same number in front of it in both. Subtract one equation from the other, and that unknown is gone. If the two numbers differ only in their sign, as 2 and −2 do, add the equations instead. In the pairs here one unknown is left, and you can solve for it. Put it back into either of the first two equations to find the other.
why: 'Both equations hold at the same time, so you may take equal amounts from equal amounts: the left side of one from the left side of the other, and the right side from the right side. Circuits with two loops lead to exactly such pairs.'
steps:
- 'The problem: 5 x + 2 y = 16 and 3 x + 4 y = 18.'
- 'Double the first equation, so that both have 4 y: 10 x + 4 y = 32.'
- 'Subtract the second from it: 7 x = 14, so x = 2.'
- 'Put x = 2 into the first equation: 10 + 2 y = 16, so y = 3.'
- 'Check in both equations: 5 · 2 + 2 · 3 = 16 and 3 · 2 + 4 · 3 = 18.'
tryit:
- id: physics-2/dc-circuits-and-rc-transients/refresh/solving-two-linear-equations/try-1
  q: Solve 4 x + y = 14 and 2 x + 3 y = 12.
  a: 'x = 3 and y = 2. Double the second equation and subtract the first: 5 y = 10.'
- id: physics-2/dc-circuits-and-rc-transients/refresh/solving-two-linear-equations/try-2
  q: Solve x + y = 2 and 3 x − 2 y = 11.
  a: 'x = 3 and y = −1. Double the first equation and add the second: 5 x = 15.'
visual:
  kind: stage_tiles
  params:
    stages:
    - - Twice the first
      - "10 x + 4 y = 32"
    - - Less the second
      - "7 x = 14"
    - - Divide by 7
      - x = 2
  caption: Both equations hold 4 y once the first is doubled, so subtracting removes y.
counter:
- wrong: From 10 x + 4 y = 32 and 3 x + 4 y = 18, writing 7 x = 32.
  why: Only the left sides were subtracted.
  right: 'Subtract the right sides too: 7 x = 32 − 18 = 14.'
tips:
- Check the pair of answers in both of the first equations, because a wrong pair can fit one of them.
- A negative answer is a fine answer. In a circuit it carries a direction.
- If both unknowns vanish at once, the two equations say the same thing or contradict each other. No single pair of answers comes out of them.
```

## Vocabulary

```quarry-vocab
- id: physics-2/dc-circuits-and-rc-transients/term/electric-current
  term: electric current
  pronunciation: ih-LEK-trik KUR-unt
  plain: How much charge passes a point each second, I = [[dQ|dt]], in amperes. 1 A is 1 coulomb per second.
  like: Skiers passing a gate each minute.
  example: A steady 2.0 A carries 120 C in a minute.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Charge
        - "120 C"
      - - Time
        - "60 s"
      - - Current
        - "2.0 A"
    caption: 'Charge divided by time: 120 coulombs in 60 seconds is 2.0 coulombs each second.'
- id: physics-2/dc-circuits-and-rc-transients/term/resistance
  term: resistance
  pronunciation: rih-ZIS-tuns
  plain: 'How many volts it takes to drive each ampere through a part: R = [[V|I]]. It is measured in ohms (Ω).'
  like: A narrow, bumpy ski run lets fewer people down.
  example: If 12 V drives 3.0 A through a lamp, the lamp has 4.0 Ω.
  visual:
    kind: note
    params:
      lines:
      - R = [[V|I]]
      - "12 V ÷ 3.0 A = 4.0 Ω"
    caption: Resistance is volts for each ampere.
- id: physics-2/dc-circuits-and-rc-transients/term/ohms-law
  term: Ohm's law
  pronunciation: ohmz law
  plain: 'For many materials at a fixed temperature the resistance is the same at every voltage, so voltage and current grow in step: V = I R.'
  like: Twice the push, twice the flow.
  example: A 4.0 Ω resistor takes 1.0 A at 4.0 V and 3.0 A at 12 V.
  visual:
    kind: graph
    params:
      fn: line
      m: 4
      c: 0
      xr:
      - 0
      - 5
      yr:
      - 0
      - 22
      points:
      - - 1
        - 4
        - "1 A, 4 V"
      - - 3
        - 12
        - "3 A, 12 V"
    caption: 'Volts against amperes for 4.0 Ω: a straight line through zero.'
- id: physics-2/dc-circuits-and-rc-transients/term/electric-power
  term: electric power
  pronunciation: ih-LEK-trik POW-er
  plain: The energy delivered to a part of a circuit each second, P = I V, in watts. In a resistor all of it becomes heat.
  like: 'A waterfall: more water, or a longer drop, brings more energy down each second.'
  example: "2.0 A at 12 V is 24 W, or 24 J each second."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Current
        - "2.0 C/s"
      - - Voltage
        - "12 J/C"
      - - Power
        - "24 J/s"
    caption: Coulombs each second times joules each coulomb.
- id: physics-2/dc-circuits-and-rc-transients/term/resistivity
  term: resistivity
  pronunciation: ree-zis-TIV-ih-tee
  plain: How strongly a material resists current, whatever the size of the piece. It is the ρ in R = [[ρ L|A]], in ohm meters.
  like: The clutter on a hallway floor, whatever the hallway's length or width.
  example: Copper at 20 °C has a resistivity of 1.72 × 10^{−8} Ω·m.
  visual:
    kind: value_rows
    params:
      headings:
      - Metal at 20 °C
      - "1 m long, 1 mm²"
      rows:
      - - Copper
        - "0.0172 Ω"
      - - Aluminum wire
        - "0.0283 Ω"
      focus: []
    caption: Two wires of the same size. The metal alone makes the difference.
- id: physics-2/dc-circuits-and-rc-transients/term/drift-velocity
  term: drift velocity
  pronunciation: drift vuh-LOS-ih-tee
  plain: The slow average motion of a wire's free electrons along it while a current runs, v_{d} = [[I|n e A]].
  like: A crowd that mills about and edges forward as a whole.
  example: At 10 A in a 2.5 mm² copper wire it is about 0.30 mm/s.
  visual:
    kind: note
    params:
      lines:
      - v_{d} = [[I|n e A]]
      - "10 A in 2.5 mm² of copper"
      - "0.30 mm each second"
    caption: The electrons creep, although the lamp lights at once.
- id: physics-2/dc-circuits-and-rc-transients/term/series
  term: series
  pronunciation: SEER-eez
  plain: Parts one after another on a single path, with no junction between them. They carry the same current, and resistances add.
  like: 'Cars in a single lane: the same cars pass every point.'
  example: "40 Ω, 60 Ω and 20 Ω in series are 120 Ω."
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart LR
          A[Battery +] --> B[40 Ω]
          B --> C[60 Ω]
          C --> D[20 Ω]
          D --> E[Battery −]
    caption: One path, so one current.
- id: physics-2/dc-circuits-and-rc-transients/term/parallel
  term: parallel
  pronunciation: PAIR-uh-lel
  plain: Parts that join the same two points. They have the same voltage, and the reciprocals of their resistances add.
  like: Several doors between the same two rooms.
  example: Two 10 Ω resistors in parallel are 5.0 Ω.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart LR
          A[Point P] --> B[10 Ω]
          A --> C[10 Ω]
          B --> D[Point Q]
          C --> D
    caption: Both resistors join P to Q, so both have the same voltage.
- id: physics-2/dc-circuits-and-rc-transients/term/equivalent-resistance
  term: equivalent resistance
  pronunciation: ih-KWIV-uh-lunt rih-ZIS-tuns
  plain: The one resistance that could stand in for a whole group and draw the same current from the same voltage.
  like: One wide door that empties a hall as fast as two narrow ones.
  example: "10 Ω and 15 Ω in parallel act like 6.0 Ω."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Multiply
        - "10 · 15 = 150"
      - - Add
        - "10 + 15 = 25"
      - - Divide
        - "150 ÷ 25 = 6.0"
    caption: 'Two resistors in parallel: the product over the sum, here in ohms.'
- id: physics-2/dc-circuits-and-rc-transients/term/kirchhoffs-rules
  term: Kirchhoff's rules
  pronunciation: KEERK-hofs roolz
  plain: 'The junction rule: current in equals current out where wires meet. The loop rule: the changes in voltage around a closed loop add to zero.'
  like: Cars at a crossroads, and a hike that ends at the height where it began.
  example: If 5 A arrives at a split and 2 A takes one branch, 3 A takes the other.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart LR
          A[5 A arrives] --> J[Junction]
          J --> B[2 A leaves]
          J --> C[3 A leaves]
    caption: "5 = 2 + 3: no charge goes missing at a junction."
- id: physics-2/dc-circuits-and-rc-transients/term/branch
  term: branch
  pronunciation: branch
  plain: A path from one junction to the next. The same current runs along all of it.
  like: A stretch of road between two crossroads.
  example: Two batteries that feed one heater side by side make three branches.
  visual:
    kind: note
    params:
      lines:
      - "3 branches"
      - "3 unknown currents"
      - "3 equations"
    caption: One unknown current for each branch.
- id: physics-2/dc-circuits-and-rc-transients/term/electromotive-force
  term: emf
  aliases:
  - electromotive force
  pronunciation: ee-em-EF
  plain: The energy a battery or another source gives to each coulomb that passes through it, in volts. The letters stand for electromotive force.
  like: The height to which a pump lifts each liter.
  example: A battery with an emf of 6.0 V gives 6.0 J to each coulomb.
  visual:
    kind: note
    params:
      lines:
      - emf = energy per coulomb
      - "6.0 V = 6.0 J for each C"
    caption: An emf is an energy per charge, not a force.
- id: physics-2/dc-circuits-and-rc-transients/term/internal-resistance
  term: internal resistance
  pronunciation: in-TUR-nul rih-ZIS-tuns
  plain: The resistance of the inside of a battery or another source, written r. It turns part of the source's energy into heat.
  like: Friction inside a pump.
  example: With r = 0.80 Ω, a current of 1.2 A loses 0.96 V inside.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - The emf
        - "6.0 V"
      - - Lost inside
        - "0.96 V"
      - - At the ends
        - "5.04 V"
    caption: What is left at the terminals after the loss inside.
- id: physics-2/dc-circuits-and-rc-transients/term/terminal-voltage
  term: terminal voltage
  pronunciation: TUR-muh-nul VOHL-tij
  plain: 'The voltage between a battery''s two ends: emf − I r while it gives current, emf + I r while it is being charged.'
  like: The water pressure at the tap, after the losses in the pump.
  example: "12.6 V and 0.040 Ω, charged with 15 A: 13.2 V."
  visual:
    kind: value_rows
    params:
      headings:
      - The battery
      - Its voltage
      rows:
      - - gives current
        - below the emf
      - - carries none
        - at the emf
      - - takes current
        - above the emf
      focus: []
    caption: The direction of the current decides on which side of the emf the terminal voltage lies.
- id: physics-2/dc-circuits-and-rc-transients/term/time-constant
  term: time constant
  pronunciation: tym KON-stunt
  plain: The time τ = R C in which the gap between a capacitor's voltage and its final voltage shrinks to 37% of what it was.
  like: 'How long a tire takes to fill: a bigger tire or a thinner hose takes longer.'
  example: "2.0 kΩ and 50 µF give τ = 100 ms = 0.10 s."
  visual:
    kind: value_rows
    params:
      headings:
      - After
      - Filled
      rows:
      - - "1 τ"
        - "63%"
      - - "2 τ"
        - "86%"
      - - "3 τ"
        - "95%"
      - - "5 τ"
        - "99%"
      focus:
      - 1
    caption: A capacitor that charges from empty.
```
