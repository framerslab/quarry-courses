---
id: "2cf1f136-2a7a-5aae-9d90-c683a482c696"
slug: ohms-law-and-resistor-dividers
title: Ohm's law and resistor dividers
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/dc-circuit-analysis/ohms-law-and-resistor-dividers
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Ohm's law and resistor dividers

## In plain words

It takes more pressure to push water through a thin hose than through a wide one at the same rate. A resistor does to charge what the thin hose does to water. Its **resistance**, R, is the volts it needs for each ampere, measured in ohms (Ω). **Ohm's law** says that a resistor's voltage and current keep in proportion: V = I · R, so twice the voltage drives twice the current. Now join two resistors end to end, so that one current passes through both. They are in **series**. The larger resistance needs the larger part of the voltage, so the pair splits the supply's voltage in the ratio of the resistances. It is called a **voltage divider**, and it makes a small voltage from a larger one.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      S[Supply 22.5 V] --> R1[R1 = 30 kΩ]
      R1 --> O[Output 9 V]
      O --> R2[R2 = 20 kΩ]
      R2 --> G[Return 0 V]
caption: The divider of the worked example. R1 drops 13.5 V, from 22.5 V to 9 V, and R2 drops the last 9 V.
```

![Supply 22.5 V leads to R1 = 30 kΩ. R1 = 30 kΩ leads to Output 9 V. Output 9 V leads to R2 = 20 kΩ. R2 = 20 kΩ leads to Return 0 V.](./assets/diagrams/ohms-law-and-resistor-dividers-picture-1.svg)

## Why it works

Ohm's law is a fact of measurement: metals and manufactured resistors at a steady temperature behave this way. Not every part does. The wire in a filament lamp heats up and resists more, and a diode, a one-way part met in a later unit, follows a curve. For resistors in series, KVL gives V_{s} = I · R_{1} + I · R_{2} = I · (R_{1} + R_{2}), so together they act as one resistance R_{1} + R_{2}. The one current is V_{s} divided by that sum. Multiply it by R_{2} and you have the voltage across R_{2}. One current, so the voltages stand in the ratio of the resistances.

## The rule

For a resistor with the current going in at its + end, V = I · R, and the power it turns into heat is P = I² · R = [[V²|R]]. Series resistances add: R_{eq} = R_{1} + R_{2} + ⋯. In a voltage divider fed by V_{s}, the voltage across R_{2} is V_{2} = V_{s} · [[R_{2}|R_{1} + R_{2}]], provided that nothing else draws current from the point between the two resistors.

## How to do it

1. Check that one current passes through all the resistors, with no branch between them. Then they are in series.
2. Add the resistances.
3. Find the current: the supply's voltage divided by the total resistance.
4. Multiply the current by each resistance to get each voltage, or go straight to one of them with the divider formula.
5. Check that the voltages add up to the supply's.
6. Work out the power of each resistor and compare it with the watts it is rated for.

## Worked example

```quarry-example
id: electrical-engineering/dc-circuit-analysis/ohms-law-and-resistor-dividers/example
title: A divider for a battery monitor
q: A 22.5 V supply feeds R_{1} = 30 kΩ in series with R_{2} = 20 kΩ. The output is taken across R_{2}, and nothing is connected to it yet. Find the current, the voltage across each resistor, and the power each turns into heat.
steps:
- do: 'Total: 30 + 20 = 50 kΩ. Current: I = [[22.5 V|50 kΩ]] = 0.45 mA.'
  because: The resistors are in series, so they act as their sum. Volts divided by kilohms give milliamperes.
- do: V_{1} = 0.45 · 30 = 13.5 V and V_{2} = 0.45 · 20 = 9 V.
  because: The same 0.45 mA passes through both, so Ohm's law gives each voltage.
- do: P_{1} = 13.5 · 0.45 = 6.075 mW and P_{2} = 9 · 0.45 = 4.05 mW.
  because: P = V · I for each resistor, and volts times milliamperes give milliwatts.
a: "0.45 mA; 13.5 V and 9 V; 6.075 mW and 4.05 mW"
check: The divider formula gives V_{2} = 22.5 · [[20|50]] = 9 V. The voltages add to 13.5 + 9 = 22.5 V. The powers add to 10.125 mW, which is 22.5 V · 0.45 mA.
```

## The trap

Putting the supply's voltage into V = I · R for one resistor of a series pair. V is the voltage across that resistor alone. With 22.5 V across 30 kΩ and 20 kΩ in series, the current is [[22.5|50]] mA, not [[22.5|20]] mA.

## Other ways to see it

```quarry-ways
- label: A straight line through zero
  text: 'Join a resistor, a supply of 12 V or less and a current meter in one loop. Measure the current at several voltages and plot the pairs. The points lie on a straight line through zero. A smaller resistance gives a steeper line, because each volt drives more current. Never put the current meter straight across the supply: it acts as a short circuit, and the large current can burn you.'
  visual:
    kind: vega_lite
    params:
      spec:
        data:
          values:
          - V: 0
            I: 0
          - V: 6
            I: 4
          - V: 12
            I: 8
        encoding:
          x:
            field: V
            type: quantitative
            title: Voltage (V)
          "y":
            field: I
            type: quantitative
            title: Current (mA)
            scale:
              domain:
              - 0
              - 10
        layer:
        - mark: line
        - mark: line
          data:
            values:
            - V: 0
              I: 0
            - V: 6
              I: 2
            - V: 12
              I: 4
        - mark: text
          data:
            values:
            - V: 9
              I: 6
              label: "1.5 kΩ"
            - V: 9
              I: 3
              label: "3 kΩ"
          encoding:
            text:
              field: label
    caption: 'At 12 V the 1.5 kΩ resistor passes 8 mA and the 3 kΩ resistor passes 4 mA: twice the resistance, half the current.'
- label: Shares of a whole
  text: 'In a divider of 30 kΩ and 20 kΩ, the whole is 50 kΩ. The 20 kΩ resistor is two fifths of it, so it has two fifths of the voltage: 9 V out of 22.5 V. You can read a divider this way without working out the current.'
- label: What doubling does
  text: Keep the resistor and double the voltage. The current doubles as well. The power goes up four times, because both factors of P = V · I have doubled.
```

## Common mistakes

```quarry-counter
- wrong: Every part has a fixed R, so V = I · R finds the current of anything.
  why: Ohm's law describes resistors. In a lamp or a diode the ratio of V to I changes with the current.
  right: Use V = I · R for resistors and a part's own curve for the rest. KCL and KVL hold for all of them.
- wrong: The smaller resistor of a divider gets the larger voltage, because current passes through it more freely.
  why: Both resistors carry the same current, so V = I · R is larger where R is larger.
  right: Across 22.5 V, the 30 kΩ resistor has 13.5 V and the 20 kΩ resistor has 9 V.
```

## Tips

- Milliamperes times kilohms give volts, so most bench sums need no powers of ten.
- In the divider formula, the resistor you measure across goes on top.
- A resistor can turn energy only into heat, so its power is never negative.

## Reminders

```quarry-remind
- skill: Charge, voltage, current, and power
  text: Power P = V · I combines with Ohm's law V = I · R to give P = I² · R and P = [[V²|R]].
- skill: Kirchhoff's voltage law
  text: Around a closed loop the rises and drops add to zero, so the drops of a series chain add up to the supply's voltage.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/dc-circuit-analysis/ohms-law-and-resistor-dividers/ladder/rung-1-one-resistor
  title: 'Rung 1: one resistor'
  q: A 470 Ω resistor carries 15 mA. Find the voltage across it and the power it turns into heat.
  steps:
  - do: V = I · R = 0.015 A · 470 Ω = 7.05 V.
    because: Ohm's law, with the current in amperes.
  - do: P = V · I = 7.05 V · 15 mA = 105.75 mW.
    because: Volts times milliamperes give milliwatts.
  a: "7.05 V and 105.75 mW"
  check: P = I² · R = 0.015² · 470 = 0.10575 W, the same, and 7.05 V ÷ 15 mA = 0.47 kΩ.
- id: electrical-engineering/dc-circuit-analysis/ohms-law-and-resistor-dividers/ladder/rung-2-three-in-series
  title: 'Rung 2: three in series'
  q: Resistors of 1.2 kΩ, 2.7 kΩ and 3.6 kΩ are in series across an 18 V supply. Find the current and the three voltages.
  steps:
  - do: R_{eq} = 1.2 + 2.7 + 3.6 = 7.5 kΩ, so I = [[18|7.5]] = 2.4 mA.
    because: Series resistances add, and one current passes through all three.
  - do: The voltages are 2.4 · 1.2 = 2.88 V, 2.4 · 2.7 = 6.48 V and 2.4 · 3.6 = 8.64 V.
    because: Milliamperes times kilohms give volts.
  a: "2.4 mA; 2.88 V, 6.48 V and 8.64 V"
  check: "2.88 + 6.48 + 8.64 = 18 V."
- id: electrical-engineering/dc-circuit-analysis/ohms-law-and-resistor-dividers/ladder/rung-3-choosing-a-resistor
  title: 'Rung 3: choosing a resistor'
  q: You want 3.3 V from a 15 V supply with a divider, and you have chosen 33 kΩ for the resistor across the output. What must the other resistor be?
  steps:
  - do: I = [[3.3 V|33 kΩ]] = 0.1 mA.
    because: The voltage and the resistance of the output resistor are both known.
  - do: The other resistor drops 15 − 3.3 = 11.7 V, so it is [[11.7 V|0.1 mA]] = 117 kΩ.
    because: KVL gives its voltage, and the series current is the same.
  a: "117 kΩ"
  check: "15 · [[33|117 + 33]] = 15 · 0.22 = 3.3 V."
- id: electrical-engineering/dc-circuit-analysis/ohms-law-and-resistor-dividers/ladder/rung-4-how-much-can-it-take
  title: 'Rung 4: how much can it take'
  q: A 900 Ω resistor is rated to turn at most 0.25 W into heat for as long as you like. What is the highest steady voltage it can take, and is 18 V within its rating?
  steps:
  - do: P = [[V²|R]], so V² = P · R = 0.25 · 900 = 225 and V = 15 V.
    because: Use the form of the power formula that holds the known R and the wanted V.
  - do: At 18 V, P = [[18²|900]] = [[324|900]] = 0.36 W.
    because: Test the second question with the same formula.
  a: "15 V at most; at 18 V it would turn 0.36 W into heat, more than its 0.25 W rating, so 18 V is too much: the resistor could overheat and fail"
  check: "18 V is 1.2 times 15 V, so the power is 1.2² = 1.44 times 0.25 W, which is 0.36 W. At 15 V the current is [[15|900]] = [[1|60]] A, and 15 · [[1|60]] = 0.25 W."
```

## Flash cards

```quarry-flash
- id: electrical-engineering/dc-circuit-analysis/ohms-law-and-resistor-dividers/flash/8-v-across-a-resistor-drives
  q: "8 V across a resistor drives 2 mA through it. What is R?"
  a: "4 kΩ, because [[8 V|2 mA]] = 4 kΩ."
- id: electrical-engineering/dc-circuit-analysis/ohms-law-and-resistor-dividers/flash/what-do-resistors-in-series-have
  q: What do resistors in series have in common?
  a: 'The current: the same one passes through all of them.'
- id: electrical-engineering/dc-circuit-analysis/ohms-law-and-resistor-dividers/flash/the-voltage-across-r-2-in-a
  q: The voltage across R_{2} in a divider of R_{1} and R_{2} fed by V_{s}?
  a: V_{s} · [[R_{2}|R_{1} + R_{2}]], with nothing else connected between them.
```
