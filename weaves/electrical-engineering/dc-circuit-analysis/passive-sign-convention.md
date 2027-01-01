---
id: "4e328a46-1810-5a9f-af7e-ba3e9dd770ea"
slug: passive-sign-convention
title: The passive sign convention
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/dc-circuit-analysis/passive-sign-convention
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# The passive sign convention

## In plain words

A rechargeable battery can feed a circuit or be fed by one. A plus or minus sign can say which, as long as everyone marks the drawing the same way. Mark one end of the part + and the other −, to fix how you measure its voltage. Then draw the current arrow going in at the end marked +. This way of drawing is called the **passive sign convention**. With it, P = V · I comes out positive when the part takes energy from the circuit, as a lamp does, and negative when it gives energy to the circuit, as a battery in use does. It works like the amounts on a bank statement: one column holds them all, and the sign tells money in from money out.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Part
  - Current
  - Power
  rows:
  - - Panel
    - −0.8 A
    - −10.56 W
  - - Lamp
    - "0.5 A"
    - "6.6 W"
  - - Battery
    - "0.3 A"
    - "3.96 W"
  - - Sum
    - "0 A"
    - "0 W"
  focus:
  - 4
caption: Each current is counted into the + end at 13.2 V. The panel delivers, the lamp and the battery absorb, and both columns add to zero.
```

![Values compared in marked rows](./assets/diagrams/passive-sign-convention-picture-1.svg)

## Why it works

Positive charge that moves from a point of higher voltage to a point of lower voltage gives up energy. When the arrow goes in at + and both numbers are positive, that is what happens inside the part, so the energy goes into the part and P = V · I is positive. If positive charge moves from the lower voltage to the higher, it is being lifted, and the part must supply the energy. With the arrow in at +, one of the two numbers is then negative, and so is P. A circuit neither makes energy nor stores it up in wires, so what some parts give, others take. Count every part's power as absorbed, with its sign, and the sum is zero.

## The rule

If the current arrow goes in at the end marked +, the power the part absorbs is P = V · I. If the arrow goes in at the end marked −, the absorbed power is P = −V · I. P > 0 means that the part absorbs energy, and P < 0 means that it delivers energy. The absorbed powers of all the parts of a circuit add to zero.

## How to do it

1. Mark + and − on the part. Either choice is allowed: the marks say how you will measure, not what you expect.
2. Draw the current arrow into the end marked +.
3. If the drawing already has an arrow into the end marked −, use P = −V · I, or turn the arrow around and change the sign of the current.
4. Put in V and I with their signs.
5. Read the result: positive absorbs, negative delivers.
6. Add the powers of all the parts. The total must be 0.

## Worked example

```quarry-example
id: electrical-engineering/dc-circuit-analysis/passive-sign-convention/example
title: A solar panel, a battery, and a lamp
q: A small solar panel, a rechargeable battery that is not full, and a lamp are all joined to the same two wires, which are 13.2 V apart. The panel sends 0.8 A out of its + end. The lamp takes 0.5 A in at its + end, and the other 0.3 A goes into the battery at its + end. Find the power each part absorbs, and say what the battery is doing.
steps:
- do: 'Panel: the current into its + end is −0.8 A, so P = 13.2 · (−0.8) = −10.56 W.'
  because: "0.8 A going out at + is the same as −0.8 A going in at +."
- do: 'Lamp: P = 13.2 · 0.5 = 6.6 W.'
  because: Its current goes in at +, so P = V · I as it stands.
- do: 'Battery: P = 13.2 · 0.3 = 3.96 W.'
  because: Its current also goes in at +. A positive power means that the battery takes energy in. This one is rechargeable and has room for more charge, so it is being charged.
a: Panel −10.56 W, lamp 6.6 W, battery 3.96 W; the battery is charging
check: 'The powers add to zero: −10.56 + 6.6 + 3.96 = 0.'
```

## The trap

Taking a minus sign for a mistake and erasing it. A negative current runs against your arrow, and a negative power belongs to a part that delivers. If you do turn an arrow around, change the sign of its current at the same time.

## Other ways to see it

```quarry-ways
- label: On the drawing
  text: Follow the current around the loop from the battery's + end. It leaves the battery at +, so the battery delivers. It goes into the resistor and into the lamp at their + ends, so both absorb.
  visual:
    kind: labeled_schematic
    params:
      template: circuit_basic
      callouts:
      - x: 92
        "y": 70
        label: Current out
      - x: 92
        "y": 100
        label: Battery P < 0
      - x: 158
        "y": 50
        label: Resistor P > 0
      - x: 160
        "y": 150
        label: Lamp P > 0
    caption: The battery sends current out at its + end and delivers, so P < 0. The resistor and the lamp take it in at their + ends and absorb, so P > 0.
- label: Following one coulomb
  text: One coulomb goes into a 9 V lamp at the + end and comes out at the − end with 9 J less, which became light and heat. Inside the battery that coulomb goes in at the − end and is lifted back to the + end. Those 9 J come out of the battery's own store.
```

## Common mistakes

```quarry-counter
- wrong: A 9 V battery with 0.2 A leaving its + end absorbs 9 · 0.2 = 1.8 W.
  why: The current goes in at the − end, so the formula needs its minus sign.
  right: P = −1.8 W. The battery delivers 1.8 W.
- wrong: The power of a battery is always negative.
  why: While a battery is being charged, the current goes in at its + end and energy goes into it.
  right: A battery delivers while it feeds a circuit and absorbs while it is charged. The sign of P tells you which.
```

## Tips

- Arrow in at +, no extra sign. Arrow in at −, one minus sign.
- A resistor or a lamp can only absorb. If one comes out negative, look for a sign you dropped.
- Add up all the powers at the end. A total that is not 0, apart from rounding, shows that a sign or a number is wrong.

## Reminders

```quarry-remind
- skill: Multiplying signed numbers
  text: 'One negative factor makes a product negative, and two make it positive: 5 · (−0.22) = −1.1.'
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/dc-circuit-analysis/passive-sign-convention/ladder/rung-1-arrow-into-the-plus-end
  title: 'Rung 1: arrow into the + end'
  q: The current arrow goes into a small motor at its + end. The voltage is 14 V and the current is 0.65 A. Find the power, and say whether the motor absorbs or delivers.
  steps:
  - do: P = V · I = 14 · 0.65 = 9.1 W.
    because: The arrow goes in at +, so no minus sign is added.
  - do: P > 0, so the motor absorbs.
    because: Positive means that energy goes into the part.
  a: "9.1 W, absorbed"
  check: 'In 10 s, 6.5 C goes through and gives up 14 J each: 91 J in 10 s is 9.1 W.'
- id: electrical-engineering/dc-circuit-analysis/passive-sign-convention/ladder/rung-2-arrow-out-of-the-plus-end
  title: 'Rung 2: arrow out of the + end'
  q: A 7.4 V battery sends 0.45 A out of its + end. What power does it absorb, with the sign?
  steps:
  - do: The current goes into the battery at the − end, so P = −V · I.
    because: What leaves at + must have come in at −.
  - do: P = −7.4 · 0.45 = −3.33 W.
    because: The minus sign says that the battery delivers 3.33 W.
  a: '−3.33 W: the battery delivers 3.33 W'
  check: 'In 10 s, 4.5 C leaves with 7.4 J each: 33.3 J given out in 10 s is 3.33 W.'
- id: electrical-engineering/dc-circuit-analysis/passive-sign-convention/ladder/rung-3-a-negative-reading
  title: 'Rung 3: a negative reading'
  q: On a drawing the arrow goes into part X at its + end. A meter gives V = 5 V and I = −0.22 A. Which way does the current run, and what is part X doing?
  steps:
  - do: 'The current runs against the arrow: 0.22 A comes out of X at its + end.'
    because: A negative current is a current in the opposite direction.
  - do: P = 5 · (−0.22) = −1.1 W.
    because: The arrow goes in at +, so P = V · I, with the sign of the reading kept.
  a: "0.22 A comes out at the + end, and X delivers 1.1 W"
  check: 'Turn the arrow around: now it goes in at − with I = 0.22 A, and P = −V · I = −1.1 W again.'
- id: electrical-engineering/dc-circuit-analysis/passive-sign-convention/ladder/rung-4-the-part-you-cannot-reach
  title: 'Rung 4: the part you cannot reach'
  q: Four parts make up a circuit. Three of them absorb −18 W, 7.5 W and 4.25 W. The fourth is inside a sealed box, and 0.5 A goes in at its + end. Find its power and its voltage.
  steps:
  - do: −18 + 7.5 + 4.25 + P_{4} = 0, so P_{4} = 6.25 W.
    because: The absorbed powers of a whole circuit add to zero.
  - do: V_{4} = [[P_{4}|I]] = [[6.25|0.5]] = 12.5 V.
    because: Its arrow goes in at +, so P = V · I.
  a: "6.25 W absorbed, at 12.5 V"
  check: The one part that delivers gives 18 W, and 7.5 + 4.25 + 6.25 = 18. At 12.5 V, 0.5 A makes 6.25 W.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/dc-circuit-analysis/passive-sign-convention/flash/where-does-the-current-arrow-go
  q: Where does the current arrow go in under the passive sign convention?
  a: At the end marked +.
- id: electrical-engineering/dc-circuit-analysis/passive-sign-convention/flash/a-part-has-p-15-w
  q: A part has P = −15 W under the passive sign convention. What is it doing?
  a: It delivers 15 W to the rest of the circuit.
- id: electrical-engineering/dc-circuit-analysis/passive-sign-convention/flash/what-do-the-absorbed-powers-of
  q: What do the absorbed powers of all the parts of a circuit add up to?
  a: 'Zero: what some parts give, the others take.'
```
