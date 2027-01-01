---
id: eb7b04fd-9773-55ff-83dd-0dc85b747980
slug: parallel-resistors-and-current-dividers
title: Parallel resistors and current dividers
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/dc-circuit-analysis/parallel-resistors-and-current-dividers
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Parallel resistors and current dividers

## In plain words

Open a second checkout in a busy shop and more people get through each minute, even if the second cashier is slow. Resistors side by side do the same for charge. Two resistors are in **parallel** when both ends of one are joined to both ends of the other, so they have the same voltage across them. Each takes its own current, and the supply has to feed both. More current at the same voltage means less resistance, so the pair acts like a single resistor smaller than either one. With a voltage across the pair, equal resistances carry equal currents, and of two unequal ones the smaller takes the larger current. A parallel pair used to share out a current is called a **current divider**.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      R1[R1 = 30 kΩ] -->|0.5 mA| O[Output 7.5 V]
      O -->|0.375 mA| R2[R2 = 20 kΩ]
      O -->|0.125 mA| L[Load 60 kΩ]
caption: 'The loaded divider. The 0.5 mA through R1 splits at the output: the 20 kΩ path takes three times as much as the 60 kΩ path.'
```

![R1 = 30 kΩ leads to Output 7.5 V (0.5 mA). Output 7.5 V leads to R2 = 20 kΩ (0.375 mA) and Load 60 kΩ (0.125 mA).](./assets/diagrams/parallel-resistors-and-current-dividers-picture-1.svg)

## Why it works

Both resistors have the voltage V, so they carry [[V|R_{1}]] and [[V|R_{2}]], and KCL adds these: I = V · ([[1|R_{1}]] + [[1|R_{2}]]). A single resistor R_{eq} would carry [[V|R_{eq}]], so [[1|R_{eq}]] is the sum of the two reciprocals. The amperes a resistor passes for each volt, [[1|R]], are its **conductance**, G, measured in siemens (S). Parallel conductances add, as series resistances do. For the split, V = I · R_{eq}, and dividing by R_{1} leaves I_{1} = I · [[R_{2}|R_{1} + R_{2}]].

## The rule

In parallel, [[1|R_{eq}]] = [[1|R_{1}]] + [[1|R_{2}]] + ⋯, and R_{eq} is less than the smallest of the resistances. For two resistors, R_{eq} = [[R_{1} · R_{2}|R_{1} + R_{2}]]. A current I that splits between two parallel resistors gives I_{1} = I · [[R_{2}|R_{1} + R_{2}]], with the other path's resistance on top.

## How to do it

1. Check that both ends of the resistors sit on the same two nodes. Then they are in parallel.
2. Combine them into one resistor. For two, take the product over the sum.
3. In a mixed circuit, begin at the end farthest from the supply. Combine a series chain or a parallel group, redraw, and repeat until one resistor is left. A circuit that will not fold up this way needs the methods of the next lesson.
4. Find the supply's current from that one resistor.
5. Work back outward. Ohm's law gives the voltage of each group, and the current divider or Ohm's law gives the current in each path.
6. Check with KCL that the path currents add up to the current that split.

## Worked example

```quarry-example
id: electrical-engineering/dc-circuit-analysis/parallel-resistors-and-current-dividers/example
title: What a load does to a divider
q: A divider of 30 kΩ and 20 kΩ across 22.5 V gives 9 V across the 20 kΩ resistor. Now a load that acts like a 60 kΩ resistor is connected across that 20 kΩ. What is the output voltage now, and what current does the load take?
steps:
- do: 'Combine the load with the 20 kΩ resistor: [[20 · 60|20 + 60]] = [[1200|80]] = 15 kΩ.'
  because: Both run from the output to the return wire, so they are in parallel.
- do: The supply sees 30 + 15 = 45 kΩ, so I = [[22.5|45]] = 0.5 mA.
  because: The 30 kΩ resistor is in series with the pair.
- do: 'Output: 0.5 mA · 15 kΩ = 7.5 V.'
  because: The whole 0.5 mA passes through the pair, which acts as 15 kΩ.
- do: 'Load current: 0.5 · [[20|20 + 60]] = 0.125 mA.'
  because: In a current divider the other path's resistance goes on top.
a: The output falls from 9 V to 7.5 V, and the load takes 0.125 mA
check: Ohm's law gives [[7.5|60]] = 0.125 mA in the load and [[7.5|20]] = 0.375 mA in the 20 kΩ resistor, which add to 0.5 mA. The 30 kΩ resistor drops 0.5 · 30 = 15 V, and 15 + 7.5 = 22.5 V.
```

## The trap

Working out a divider and then connecting something to it as if nothing had changed. The load sits in parallel with the lower resistor, the pair is smaller than that resistor alone, and the output falls: here from 9 V to 7.5 V.

## Other ways to see it

```quarry-ways
- label: Counting milliamperes for each volt
  text: A 5 kΩ resistor passes 0.2 mA for each volt across it, and a 20 kΩ resistor passes 0.05 mA. Side by side they pass 0.25 mA for each volt. A single resistor that does the same is 1 V ÷ 0.25 mA = 4 kΩ.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - "5 kΩ"
        - "0.2 mA per V"
      - - "20 kΩ"
        - "0.05 mA per V"
      - - Together
        - "0.25 mA per V"
      - - Acts as
        - "4 kΩ"
    caption: Add what each path passes for one volt, then turn the total back into a resistance.
- label: Equal resistors
  text: Put three 9 kΩ resistors side by side and each carries a third of the current. The group needs only a third of the voltage that one alone would need for that current, so it acts as 9 ÷ 3 = 3 kΩ. With n equal resistors, divide by n.
```

## Common mistakes

```quarry-counter
- wrong: All the current takes the path of least resistance.
  why: Every path across the same two nodes has the same voltage, so every path carries [[V|R]].
  right: Between 20 kΩ and 60 kΩ, three quarters of the current takes the 20 kΩ and one quarter takes the 60 kΩ.
- wrong: "20 kΩ and 60 kΩ in parallel make 80 kΩ."
  why: Adding the resistances is for a series chain. A second path lets more current through, never less.
  right: '[[20 · 60|80]] = 15 kΩ, less than the smaller of the two.'
```

## Tips

- Check every parallel answer: it must be less than the smallest resistance in the group.
- Two equal resistors in parallel act as half of one.
- A load of ten times the lower resistor or more takes less than a tenth off a divider's output.

## Reminders

```quarry-remind
- skill: Adding reciprocals
  text: 'Find a common bottom number, add, then turn the result over: [[1|3]] + [[1|6]] = [[3|6]], and turned over that is 2.'
- skill: Voltage divider
  text: V_{2} = V_{s} · [[R_{2}|R_{1} + R_{2}]] holds while nothing else draws current from the output.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/dc-circuit-analysis/parallel-resistors-and-current-dividers/ladder/rung-1-two-into-one
  title: 'Rung 1: two into one'
  q: What single resistance does 35 Ω in parallel with 14 Ω act as?
  steps:
  - do: R_{eq} = [[35 · 14|35 + 14]] = [[490|49]].
    because: 'Two resistors in parallel: the product over the sum.'
  - do: R_{eq} = 10 Ω.
    because: "490 ÷ 49 = 10. It is less than 14 Ω, as it must be."
  a: "10 Ω"
  check: '[[1|35]] + [[1|14]] = [[2|70]] + [[5|70]] = [[7|70]] = [[1|10]].'
- id: electrical-engineering/dc-circuit-analysis/parallel-resistors-and-current-dividers/ladder/rung-2-sharing-a-current
  title: 'Rung 2: sharing a current'
  q: A current of 3.6 mA splits between a 2.2 kΩ resistor and a 6.8 kΩ resistor in parallel. How much does each carry?
  steps:
  - do: 'In the 2.2 kΩ: 3.6 · [[6.8|2.2 + 6.8]] = 3.6 · [[6.8|9]] = 2.72 mA.'
    because: The other path's resistance goes on top.
  - do: 'In the 6.8 kΩ: 3.6 − 2.72 = 0.88 mA.'
    because: 'KCL: the rest of the current takes the other path.'
  a: "2.72 mA in the 2.2 kΩ and 0.88 mA in the 6.8 kΩ"
  check: 'The voltages agree: 2.72 · 2.2 = 5.984 V and 0.88 · 6.8 = 5.984 V.'
- id: electrical-engineering/dc-circuit-analysis/parallel-resistors-and-current-dividers/ladder/rung-3-three-paths
  title: 'Rung 3: three paths'
  q: Resistors of 18 kΩ, 30 kΩ and 45 kΩ are in parallel across 13.5 V. Find the resistance they act as and the current the supply gives.
  steps:
  - do: '[[1|18]] + [[1|30]] + [[1|45]] = [[5|90]] + [[3|90]] + [[2|90]] = [[10|90]], so R_{eq} = 9 kΩ.'
    because: With three paths, add the reciprocals and turn the sum over. The product over the sum works for two only.
  - do: I = [[13.5|9]] = 1.5 mA.
    because: Volts divided by kilohms give milliamperes.
  a: "9 kΩ and 1.5 mA"
  check: 'Path by path: [[13.5|18]] = 0.75 mA, [[13.5|30]] = 0.45 mA and [[13.5|45]] = 0.3 mA, which add to 1.5 mA.'
- id: electrical-engineering/dc-circuit-analysis/parallel-resistors-and-current-dividers/ladder/rung-4-fold-up-then-unfold
  title: 'Rung 4: fold up, then unfold'
  q: A 20.25 V supply feeds node N through 1.5 kΩ. From N, a 9 kΩ resistor goes to the return wire. A second path from N to the return wire has 2.1 kΩ and then 2.4 kΩ. Find the supply's current and the voltage across the 2.4 kΩ resistor.
  steps:
  - do: 'Second path: 2.1 + 2.4 = 4.5 kΩ. With the 9 kΩ in parallel: [[9 · 4.5|13.5]] = 3 kΩ.'
    because: 'Begin far from the supply: first the series pair, then the parallel group.'
  - do: The supply sees 1.5 + 3 = 4.5 kΩ, so I = [[20.25|4.5]] = 4.5 mA.
    because: One resistor is left, so Ohm's law gives the current.
  - do: N is at 4.5 · 3 = 13.5 V, so the second path carries [[13.5|4.5]] = 3 mA.
    because: 'Unfold: the 3 kΩ group has 13.5 V across it, and so does each of its paths.'
  - do: 'Across the 2.4 kΩ: 3 · 2.4 = 7.2 V.'
    because: Ohm's law with that path's own current.
  a: "4.5 mA and 7.2 V"
  check: The 9 kΩ carries [[13.5|9]] = 1.5 mA, and 1.5 + 3 = 4.5 mA. The 2.1 kΩ drops 6.3 V, and 6.3 + 7.2 = 13.5 V.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/dc-circuit-analysis/parallel-resistors-and-current-dividers/flash/6-k-and-30-k-in
  q: "6 kΩ and 30 kΩ in parallel act as what?"
  a: "5 kΩ, because [[6 · 30|36]] = 5."
- id: electrical-engineering/dc-circuit-analysis/parallel-resistors-and-current-dividers/flash/what-do-resistors-in-parallel-have
  q: What do resistors in parallel have in common?
  a: 'The voltage: both ends of each sit on the same two nodes.'
- id: electrical-engineering/dc-circuit-analysis/parallel-resistors-and-current-dividers/flash/what-happens-to-a-divider-s
  q: What happens to a divider's output when you connect a load across it?
  a: It falls, because the load and the lower resistor in parallel act as a smaller resistance.
```
