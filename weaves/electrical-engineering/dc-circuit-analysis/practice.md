---
id: "8727704f-50a9-5a13-8cea-649310111ef4"
slug: practice
title: 'DC circuit analysis: practice'
version: "1.0.0"
contentType: exercise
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
---

# DC circuit analysis: practice

## Worked examples

```quarry-examples
- id: electrical-engineering/dc-circuit-analysis/example/a-long-cable-to-a-sign
  title: A long cable to a sign
  q: A 24 V supply feeds an illuminated sign through a cable with two wires, one out and one back. Each wire has a resistance of 0.6 Ω, and the sign draws 2.5 A. What voltage reaches the sign, and what part of the supply's power is lost in the cable?
  steps:
  - do: Each wire drops 2.5 · 0.6 = 1.5 V.
    because: The wires and the sign are in series, so the same 2.5 A passes through each of them.
  - do: 'KVL: 24 − 1.5 − V − 1.5 = 0, so V = 21 V.'
    because: Once around the loop, the current crosses the outgoing wire, the sign and the returning wire.
  - do: 'Cable loss: 2 · 1.5 · 2.5 = 7.5 W. The supply delivers 24 · 2.5 = 60 W.'
    because: P = V · I for each wire and for the supply.
  - do: '[[7.5|60]] = 0.125, which is 12.5%.'
    because: The lost part is the cable's power divided by the supply's.
  a: "21 V reaches the sign, and 12.5% of the power is lost in the cable"
  check: The sign takes 21 · 2.5 = 52.5 W, and 52.5 + 7.5 = 60 W.
- id: electrical-engineering/dc-circuit-analysis/example/which-resistor-has-come-loose
  title: Which resistor has come loose
  q: In a small control box, 18 V feeds node N through 3 kΩ. From N, a 9 kΩ and a 4.5 kΩ resistor each run to ground. A joint at one of these two has broken, so that resistor carries nothing. The supply's current now reads 1.5 mA. Which one is loose, and what was the current before?
  steps:
  - do: The supply sees [[18|1.5]] = 12 kΩ. Take off the 3 kΩ in series, and 9 kΩ is left from N to ground.
    because: All the current passes through the 3 kΩ first.
  - do: So the 9 kΩ is connected, and the 4.5 kΩ is loose.
    because: With the 9 kΩ loose instead, 3 + 4.5 = 7.5 kΩ would give 2.4 mA.
  - do: 'Before the break: [[9 · 4.5|13.5]] = 3 kΩ from N to ground, so I = [[18|3 + 3]] = 3 mA.'
    because: Both resistors were connected, in parallel.
  a: The 4.5 kΩ is loose; the current was 3 mA
  check: Now the voltages are 1.5 · 3 = 4.5 V and 1.5 · 9 = 13.5 V, which add to 18 V. Before the break, 3 mA dropped 9 V in the 3 kΩ and left 9 V at N, and [[9|9]] + [[9|4.5]] = 1 + 2 = 3 mA.
- id: electrical-engineering/dc-circuit-analysis/example/a-bridge-that-will-not-fold-up
  title: A bridge that will not fold up
  q: A 12.5 V supply feeds two dividers side by side. The first has 3 kΩ above node P and 2 kΩ from P to ground. The second has 4 kΩ above node Q and 6 kΩ from Q to ground. A meter that acts like a 1.4 kΩ resistor is joined between P and Q. What current passes through the meter, and which way?
  steps:
  - do: Take the meter off. P is at 12.5 · [[2|5]] = 5 V and Q is at 12.5 · [[6|10]] = 7.5 V.
    because: No two resistors here are in series or in parallel while the meter is in place. Without it there are two plain dividers.
  - do: The Thevenin resistances are [[3 · 2|5]] = 1.2 kΩ at P and [[4 · 6|10]] = 2.4 kΩ at Q.
    because: With the supply replaced by a wire, the two resistors of each divider are in parallel to ground.
  - do: I = [[7.5 − 5|2.4 + 1.4 + 1.2]] = [[2.5|5]] = 0.5 mA.
    because: 'With the meter back, there is one loop: 7.5 V, 2.4 kΩ, the meter, 1.2 kΩ and 5 V.'
  a: "0.5 mA, from Q to P"
  check: With the meter on, P is at 5 + 0.5 · 1.2 = 5.6 V and Q is at 7.5 − 0.5 · 2.4 = 6.3 V. Then KCL at P reads [[12.5 − 5.6|3]] + 0.5 = 2.3 + 0.5 = 2.8 mA in and [[5.6|2]] = 2.8 mA out.
- id: electrical-engineering/dc-circuit-analysis/example/two-windows-and-a-diamond
  title: Two windows and a diamond
  q: The left window of a circuit holds an 8 V supply, a 2 kΩ resistor and a 3 kΩ resistor. The right window shares the 3 kΩ, and it also holds a 4 kΩ resistor and a dependent voltage source of 3I_{x} volts. I_{x} is the current downward in the 3 kΩ, in mA. Going clockwise, both sources are rises. Find the two clockwise window currents.
  steps:
  - do: I_{x} = I_{1} − I_{2}.
    because: In the shared resistor, I_{1} runs down and I_{2} runs up.
  - do: 'Left window: 8 − 2I_{1} − 3(I_{1} − I_{2}) = 0, so 5I_{1} − 3I_{2} = 8.'
    because: 'KVL: one rise and two drops.'
  - do: 'Right window: 3(I_{1} − I_{2}) + 3(I_{1} − I_{2}) − 4I_{2} = 0, so 6I_{1} = 10I_{2} and I_{2} = 0.6I_{1}.'
    because: Going clockwise you climb the 3 kΩ from bottom to top, a rise of 3I_{x}, and the dependent source is another rise of 3I_{x}.
  - do: "5I_{1} − 1.8I_{1} = 8, so 3.2I_{1} = 8, I_{1} = 2.5 mA and I_{2} = 1.5 mA."
    because: Put 0.6I_{1} in place of I_{2} in the first equation.
  a: I_{1} = 2.5 mA and I_{2} = 1.5 mA
  check: Go around the outer edge. I_{x} = 1 mA, so the dependent source gives 3 V. The rises are 8 + 3 = 11 V, and the drops are 2 · 2.5 + 4 · 1.5 = 11 V.
```

## Traps

```quarry-traps
- Using the supply's voltage in V = I · R for a resistor that has only part of it.
- Dropping the minus sign when current comes out of a part at its + end, so that a source seems to absorb.
- Keeping a divider's open value after a load has been connected to it.
- Mixing currents that arrive and currents that leave on one side of a node equation.
- Turning off a dependent source in superposition or while finding R_{Th}.
- Adding the powers from separate superposition passes instead of adding the currents first.
- Matching the load to a power supply. The supply's own resistance then turns as much power into heat as the load gets.
```

## Quick checks

```quarry-quick
- id: electrical-engineering/dc-circuit-analysis/quick/a-charger-moves-450-c-in
  q: A charger moves 450 C in 5 minutes at a steady rate. What is the current?
  a: "1.5 A, because 5 minutes is 300 s and 450 ÷ 300 = 1.5."
- id: electrical-engineering/dc-circuit-analysis/quick/a-part-has-6-2-v
  q: A part has 6.2 V across it, and 0.5 A comes out of it at its + end. What power does it absorb?
  a: '−3.1 W: it delivers 3.1 W.'
- id: electrical-engineering/dc-circuit-analysis/quick/a-node-receives-0-42-a
  q: A node receives 0.42 A and 0.38 A, and a third wire takes 0.55 A away. What does the fourth wire do?
  a: It takes 0.25 A away, because 0.8 − 0.55 = 0.25.
- id: electrical-engineering/dc-circuit-analysis/quick/16-v-is-across-5-k
  q: "16 V is across 5 kΩ and 3 kΩ in series. What is the voltage across the 3 kΩ?"
  a: "6 V, because 16 · [[3|8]] = 6."
- id: electrical-engineering/dc-circuit-analysis/quick/5-k-and-45-k-in
  q: "5 kΩ and 45 kΩ in parallel?"
  a: "4.5 kΩ, because [[5 · 45|50]] = 4.5, which is less than 5."
- id: electrical-engineering/dc-circuit-analysis/quick/node-a-is-at-7-v
  q: Node A is at 7 V, and 2 kΩ joins it to a node at 10 V. What does the node equation at A write for this resistor, and what does the sign mean?
  a: '[[7 − 10|2]] = −1.5 mA leaving, so 1.5 mA arrives at A.'
- id: electrical-engineering/dc-circuit-analysis/quick/a-circuit-has-a-9-v
  q: A circuit has a 9 V source, a 3 mA current source and a dependent source. How many superposition passes does it need?
  a: Two, one for each independent source. The dependent source stays on in both.
- id: electrical-engineering/dc-circuit-analysis/quick/worked-out-on-paper-a-box
  q: Worked out on paper, a linear circuit in a box gives 6 V open and 4 mA into a short circuit. Which load draws the most power from it?
  a: "1.5 kΩ, because R_{Th} = [[6 V|4 mA]] = 1.5 kΩ and the best load resistor equals it."
```
