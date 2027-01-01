---
id: "799ce87e-8bce-5fa4-bfc7-a68e612c6f85"
slug: two-loop-circuits
title: Circuits with two loops
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/dc-circuits-and-rc-transients/two-loop-circuits
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Circuits with two loops

## In plain words

Let two batteries, each with a resistor in its path, feed one heater. No two of the three resistors are then in series or in parallel, so this circuit cannot be folded into one resistor. The way through is to let the two rules write equations for you. A **branch** is a path from one junction to the next, and the same current runs along all of it. Give each branch's current a name and an arrow. You may guess the arrows: a wrong guess does no harm. Then write as many clues as there are currents, as in a puzzle where three unknown numbers need three clues. Solve them together and every current comes out. One that comes out negative runs against its arrow.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      A[Battery 12 V] -->|1.0 A| B[3.0 Ω]
      C[Battery 10 V] -->|0.50 A| D[2.0 Ω]
      B --> P[Junction P]
      D --> P
      P -->|1.5 A| H[Heater 6.0 Ω]
      H --> Q[Junction Q]
      Q --> A
      Q --> C
  title: Three branches between P and Q
caption: Two batteries feed one heater. Their currents meet at P, 1.0 + 0.50 = 1.5 A, and part again at Q.
```

![Three branches between P and Q. Battery 12 V leads to 3.0 Ω (1.0 A). 3.0 Ω leads to Junction P. Battery 10 V leads to 2.0 Ω (0.50 A). 2.0 Ω leads to Junction P. Junction P leads to Heater 6.0 Ω (1.5 A). Heater 6.0 Ω leads to Junction Q. Junction Q leads to Battery 12 V and Battery 10 V.](./assets/diagrams/two-loop-circuits-picture-1.svg)

## Why it works

Each unknown current needs an equation. Three branches have three currents, so you need three equations that say different things. Two junctions give one of them, because the second junction repeats the first with the sides swapped. Two loops give the other two.

The signs come from one fact: in a resistor the current runs from the higher potential to the lower. Walk with the arrow and you go down by I R. Walk against it and you go up. If the true current runs against your arrow, the same equations hold with a negative number for I, so the algebra reports the direction by itself.

## The rule

On a walk around a closed loop the changes in the table add to 0. A circuit in one piece, with b branches and N junctions, has b unknown currents. Write the junction rule at N − 1 junctions and the loop rule for b − N + 1 loops. One loop with no junction has one current, and the loop rule gives its one equation. The loops must give equations that do not follow from one another. That is sure when each new loop passes through a branch that the loops before it left out.

## How to do it

1. Fold up any series or parallel group first. Each one saves work.
2. Name a current and draw an arrow in every branch.
3. Write the junction rule at every junction but one.
4. Choose b − N + 1 loops, which is two for three branches and two junctions. Let each new loop take in a branch that the earlier ones left out: then its equation is a new one. Walk around each loop and write its changes with the signs of the table.
5. Use the junction equation to replace one current in the loop equations. Then solve them.
6. Read a negative current as one that runs against its arrow. Keep the minus sign in every equation.
7. Check with a loop you did not use.

## Table

```quarry-table
head:
- You walk through
- Change in voltage
rows:
- - a resistor, with the arrow
  - −I R
- - a resistor, against the arrow
  - +I R
- - a battery, from − to +
  - +emf
- - a battery, from + to −
  - −emf
```

## Worked example

```quarry-example
id: physics-2/dc-circuits-and-rc-transients/two-loop-circuits/example
title: Two batteries, one heater
q: Two branches lead from junction Q up to junction P. One holds a 12 V battery and 3.0 Ω, the other a 10 V battery and 2.0 Ω, and both batteries have their + end toward P. A third branch, a heater of 6.0 Ω, leads from P back to Q. Find the current in each branch.
steps:
- do: 'Name the currents: I_{1} from the 12 V battery to P, I_{2} from the 10 V battery to P, and I_{3} through the heater. At P: I_{1} + I_{2} = I_{3}.'
  because: What arrives at P leaves it through the heater.
- do: 'Loop through the 12 V battery and the heater: 12 − 3 I_{1} − 6 I_{3} = 0.'
  because: The walk goes from − to + in the battery and with the arrow in both resistors.
- do: 'Loop through the 10 V battery and the heater: 10 − 2 I_{2} − 6 I_{3} = 0.'
  because: The same signs, and this loop uses the branch the first one left out.
- do: 'Put I_{1} + I_{2} in place of I_{3}: 9 I_{1} + 6 I_{2} = 12 and 6 I_{1} + 8 I_{2} = 10.'
  because: Now there are two unknowns and two equations.
- do: 'Four times the first is 36 I_{1} + 24 I_{2} = 48. Three times the second is 18 I_{1} + 24 I_{2} = 30. Subtract: 18 I_{1} = 18, so I_{1} = 1.0 A.'
  because: Equal I_{2} terms cancel when you subtract.
- do: I_{2} = [[12 − 9 · 1.0|6]] = 0.50 A, and I_{3} = 1.0 + 0.50 = 1.5 A.
  because: Put I_{1} back into the first equation, then use the junction rule.
a: "12 V battery: 1.0 A\n10 V battery: 0.50 A\nHeater: 1.5 A"
check: 'The outer loop, which was not used: 12 − 3 · 1.0 + 2 · 0.50 − 10 = 0 V. The power: the batteries give 12 · 1.0 + 10 · 0.50 = 17 W, and the resistors take 3.0 + 0.50 + 13.5 = 17 W.'
```

## The trap

Turning an arrow around halfway. A current comes out as −0.75 A, you redraw its arrow, and you go on with the old equations and +0.75. Now half of the work uses one direction and half uses the other. Keep the arrow and the minus sign to the end, and say the true direction in the answer.

## Other ways to see it

```quarry-ways
- label: By the voltage of one point
  text: 'Call Q 0 V and let P be at V volts. Each branch current is then a difference in voltage over a resistance, and one equation at P holds everything: [[12 − V|3]] + [[10 − V|2]] = [[V|6]]. Multiply by 6: 24 − 2 V + 30 − 3 V = V, so V = 9.0 V. The currents follow: 1.0 A, 0.50 A and 1.5 A.'
- label: One battery at a time
  text: 'The equations are linear: each current and each emf stands in them to the first power, and none is multiplied by another. So the effects of the two batteries add. Take the circuit of the worked example: 12 V with 3.0 Ω, 10 V with 2.0 Ω, and a heater of 6.0 Ω. On the drawing, put a wire in place of the 10 V battery and leave every resistor where it is. The 12 V battery alone then sends [[2|3]] A through the heater. Put the wire in place of the 12 V battery instead, and the 10 V battery alone sends [[5|6]] A. Together: [[4|6]] + [[5|6]] = [[9|6]] = 1.5 A. Do this on paper only, because a real wire across a battery is a dangerous short circuit.'
```

## Common mistakes

```quarry-counter
- wrong: Current always comes out of the + end of a battery.
  why: A stronger source elsewhere in the circuit can push it back in.
  right: In rung 2 the 9.0 V battery drives 0.75 A into the + end of the 6.0 V battery and charges it.
- wrong: 'Left loop, right loop and outer loop: three equations for the three currents.'
  why: The outer loop is the left loop less the right loop, so it says nothing new, and the junction rule was never used.
  right: Take one junction and two loops. Keep the outer loop for the check.
```

## Tips

- Count before you solve: as many equations as unknown currents.
- The power is a second check. The batteries' I · emf add up to all the I² R, with a minus sign for a battery that is being charged.

## Reminders

```quarry-remind
- skill: Solving two linear equations
  text: 'Make the numbers in front of one unknown equal, then subtract: 36 a + 24 b = 48 less 18 a + 24 b = 30 leaves 18 a = 18.'
- skill: Resistors and Kirchhoff's rules
  text: 'Around any closed loop the rises and drops add to zero: 12 − 3.0 − 9.0 = 0 V.'
```

## Practice ladder

```quarry-ladder
- id: physics-2/dc-circuits-and-rc-transients/two-loop-circuits/ladder/rung-1-two-sources-in-one-loop
  title: 'Rung 1: two sources in one loop'
  q: A 14 V supply, a 2.0 Ω resistor, a rechargeable 5.0 V battery and a 4.0 Ω resistor form one loop. Through the 2.0 Ω resistor the + end of the supply leads to the + end of the battery. Find the current. Is the battery being charged?
  steps:
  - do: 'Walk the way the supply pushes: 14 − 2.0 I − 5.0 − 4.0 I = 0.'
    because: You cross the supply from − to + and the battery from + to −, and you walk with the current in both resistors.
  - do: "9.0 = 6.0 I, so I = 1.5 A."
    because: Collect the volts on one side and the currents on the other.
  - do: The battery is being charged.
    because: I came out positive, so the current does enter the battery at its + end.
  a: "1.5 A, and yes, the battery is being charged"
  check: The drops are 3.0 V, 5.0 V and 6.0 V, which add to 14 V.
- id: physics-2/dc-circuits-and-rc-transients/two-loop-circuits/ladder/rung-2-a-current-below-zero
  title: 'Rung 2: a current below zero'
  q: 'Keep the layout of the worked example: two branches with batteries lead from Q to P, both + ends toward P. One has a 9.0 V battery and 1.0 Ω, the other a rechargeable 6.0 V battery and 2.0 Ω. The third branch is a 10 Ω resistor from P to Q. Find the three currents.'
  steps:
  - do: I_{1} + I_{2} = I_{3}, 9 − I_{1} − 10 I_{3} = 0 and 6 − 2 I_{2} − 10 I_{3} = 0.
    because: The arrows and the loops are the ones of the worked example.
  - do: 'Replace I_{3}: 11 I_{1} + 10 I_{2} = 9 and 10 I_{1} + 12 I_{2} = 6.'
    because: The junction equation removes one unknown.
  - do: 'Six times the first less five times the second: 66 I_{1} − 50 I_{1} = 54 − 30, so I_{1} = [[24|16]] = 1.5 A.'
    because: Both then hold 60 I_{2}, which cancels.
  - do: I_{2} = [[6 − 10 · 1.5|12]] = −0.75 A, and I_{3} = 1.5 − 0.75 = 0.75 A.
    because: Keep the minus sign when you use I_{2} again.
  a: "9.0 V battery: 1.5 A out\n6.0 V battery: 0.75 A in, against the arrow, so it is being charged\n10 Ω resistor: 0.75 A"
  check: 'Outer loop: 9 − 1 · 1.5 + 2 · (−0.75) − 6 = 9 − 1.5 − 1.5 − 6 = 0 V. Power: the 9.0 V battery gives 13.5 W. The 6.0 V battery takes 4.5 W, and the resistors take 2.25 + 1.125 + 5.625 = 9.0 W, which makes 13.5 W.'
- id: physics-2/dc-circuits-and-rc-transients/two-loop-circuits/ladder/rung-3-an-unknown-battery
  title: 'Rung 3: an unknown battery'
  q: The same layout again, both + ends toward P. One branch has an 8.0 V battery and 2.0 Ω, the next a rechargeable battery of unknown emf and 1.0 Ω. The third is a 5.0 Ω resistor from P to Q. An ammeter shows 1.0 A in it, from P to Q. Find the unknown emf.
  steps:
  - do: 'First loop: 8.0 − 2.0 I_{1} − 5.0 · 1.0 = 0, so I_{1} = 1.5 A.'
    because: This loop has only one unknown left. Start where you know the most.
  - do: 'At P: I_{2} = 1.0 − 1.5 = −0.50 A.'
    because: I_{1} + I_{2} = I_{3}, and more arrives from the first battery than the resistor takes.
  - do: 'Second loop: emf − 1.0 · (−0.50) − 5.0 = 0, so emf = 4.5 V.'
    because: The minus sign of the current goes into the loop equation as it stands.
  a: "4.5 V"
  check: 'The resistor holds P at 5.0 V above Q. The first branch agrees: 8.0 − 1.5 · 2.0 = 5.0 V. So does the second: a battery of 4.5 V that is charged with 0.50 A through 1.0 Ω has 4.5 + 0.50 = 5.0 V across its branch.'
- id: physics-2/dc-circuits-and-rc-transients/two-loop-circuits/ladder/rung-4-a-resistor-across-the-middle
  title: 'Rung 4: a resistor across the middle'
  q: A 12 V battery feeds two paths side by side. The left path is 2.5 Ω, then point M, then 7.0 Ω. The right path is 8.0 Ω, then point N, then 2.0 Ω. A 3.0 Ω resistor joins M to N. Find the current in it and the battery's current.
  steps:
  - do: Call the battery's − end 0 V, so its + end is at 12 V. Let M be at x volts and N at y volts.
    because: Six currents are unknown, but only two potentials. Each current is a difference in potential divided by a resistance.
  - do: 'At M: [[12 − x|2.5]] = [[x|7]] + [[x − y|3]]. Multiply by 105 and collect: 92 x − 35 y = 504.'
    because: What comes down through 2.5 Ω leaves through 7.0 Ω and through the middle.
  - do: 'At N: [[12 − y|8]] + [[x − y|3]] = [[y|2]]. Multiply by 24 and collect: 23 y − 8 x = 36.'
    because: What comes down through 8.0 Ω and through the middle leaves through 2.0 Ω.
  - do: 'From the second x = [[23 y − 36|8]]. Put it into the first: 229.5 y = 918, so y = 4.0 V and x = 7.0 V.'
    because: Two equations, two unknowns.
  - do: 'Middle: [[7.0 − 4.0|3.0]] = 1.0 A, from M to N. Battery: [[12 − 7.0|2.5]] + [[12 − 4.0|8.0]] = 2.0 + 1.0 = 3.0 A.'
    because: The battery's current is the sum of what enters the two paths.
  a: "1.0 A from M to N\nBattery: 3.0 A"
  check: 'At the bottom [[7.0|7.0]] + [[4.0|2.0]] = 1.0 + 2.0 = 3.0 A returns to the battery. The small loop at the top: 2.0 · 2.5 + 1.0 · 3.0 = 8.0 V, the same as 1.0 · 8.0 = 8.0 V on the right.'
```

## Flash cards

```quarry-flash
- id: physics-2/dc-circuits-and-rc-transients/two-loop-circuits/flash/you-walk-through-a-resistor-against
  q: You walk through a resistor against the current's arrow. What is the change in voltage?
  a: +I R. Current runs from high to low, and you go the other way.
- id: physics-2/dc-circuits-and-rc-transients/two-loop-circuits/flash/a-circuit-has-3-branches-and
  q: A circuit has 3 branches and 2 junctions. How many junction equations and how many loop equations do you need?
  a: One junction equation and two loop equations.
- id: physics-2/dc-circuits-and-rc-transients/two-loop-circuits/flash/a-branch-current-comes-out-as
  q: A branch current comes out as −0.2 A. What does the minus sign say?
  a: "0.2 A runs in that branch, against the arrow you drew."
```
