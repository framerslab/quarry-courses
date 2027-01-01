---
id: "7a48fa41-1b46-53e8-8988-3fbe95c68481"
slug: zener-voltage-references
title: Zener diodes as voltage references
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/analog-electronics-and-power/zener-voltage-references
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Zener diodes as voltage references

## In plain words

A water tank with an overflow pipe keeps its level. As long as more water comes in than is used, the extra runs away through the pipe, and the level stays at the pipe's height. A **Zener diode** is an overflow pipe for voltage. Pushed backward, any diode blocks up to a certain voltage and then gives way. A Zener is made to give way at a chosen voltage, such as 5.6 V, and to take no harm from it while its current is limited. Joined across a load, behind a series resistor, it lets the extra current run past the load and holds the voltage in place. This is a **shunt regulator**: the part that regulates sits beside the load, not in line with it.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Output of the 5.6 V Zener circuit, R = 200 Ω
    data:
      values:
      - i: 0
        v: 5.6
        s: supply 12 V
      - i: 32
        v: 5.6
        s: supply 12 V
      - i: 40
        v: 4
        s: supply 12 V
      - i: 0
        v: 5.6
        s: supply 9 V
      - i: 17
        v: 5.6
        s: supply 9 V
      - i: 40
        v: 1
        s: supply 9 V
    mark: line
    encoding:
      x:
        field: i
        type: quantitative
        title: Load current (mA)
      "y":
        field: v
        type: quantitative
        title: Output (V)
      color:
        field: s
        type: nominal
        title: Line
caption: 'The worked example, drawn for an ideal Zener that holds 5.6 V down to zero current: up to 17 mA of load at 9 V, and up to 32 mA at 12 V. A real one keeps 5 mA for itself, so count on 12 mA and 27 mA.'
```

![Output of the 5.6 V Zener circuit, R = 200 Ω. Output (V) by Load current (mA). supply 12 V: 5.6 at 0, 5.6 at 32 and 4 at 40. supply 9 V: 5.6 at 0, 5.6 at 17 and 1 at 40.](./assets/diagrams/zener-voltage-references-picture-1.svg)

## Why it works

Call the supply V_{in}, the Zener voltage V_{Z}, the series resistor R and the load current I_{L}. KVL gives the resistor V_{in} − V_{Z}, so it carries [[V_{in} − V_{Z}|R]]. KCL at the output gives the Zener what the load does not take. If the supply rises, the resistor drops more, and the Zener swallows the extra current. If the load takes more, the Zener takes less. Its voltage hardly changes in either case, because in breakdown its curve is steep, like the forward curve of a diode. When the Zener's share reaches zero, nothing is left to hold the voltage.

## The rule

A Zener is fitted in reverse, with its cathode toward +. While it conducts, V_{out} = V_{Z} and I_{Z} = [[V_{in} − V_{Z}|R]] − I_{L}. V_{Z} is its **breakdown voltage**. It needs some smallest current I_{Z,min} to hold steady. Two worst cases size the parts. Lowest supply and largest load: R ≤ [[V_{in,min} − V_{Z}|I_{L,max} + I_{Z,min}]]. Highest supply and smallest load: the Zener's power is V_{Z} times the I_{Z} of that case, and its rating must be well above that. A real Zener has a small resistance r_{z}, so its voltage moves by r_{z} times the change of its current.

## How to do it

1. Write down the range of the supply and the range of the load current.
2. At the lowest supply and the largest load, choose R so that the Zener keeps its smallest current.
3. At the highest supply and the smallest load, find the Zener's current and its power. Choose a part rated for about twice that power.
4. Find the resistor's power at the highest supply as well.
5. Check any given load: find I_{Z}. If it is below the Zener's smallest current, the output is not held. If it comes out negative, the Zener is off, and with a resistor as the load the circuit is a plain divider.

## Worked example

```quarry-example
id: electrical-engineering/analog-electronics-and-power/zener-voltage-references/example
title: A steady 5.6 V from an unsteady supply
q: A supply wanders between 9 V and 12 V. A 5.6 V Zener, which needs at least 5 mA, is to feed a load that takes from 0 to 12 mA. Find the largest series resistor, and the most power that the Zener and the resistor turn into heat.
steps:
- do: At 9 V the resistor has 9 − 5.6 = 3.4 V and must carry 12 + 5 = 17 mA.
  because: The lowest supply and the largest load leave the least for the Zener.
- do: R = [[3.4|0.017]] = 200 Ω.
  because: A larger resistor would bring in less than 17 mA.
- do: At 12 V with no load, the resistor and the Zener carry [[12 − 5.6|200]] = 32 mA.
  because: The highest supply brings in the most current, and with no load the Zener takes all of it.
- do: The Zener makes 5.6 · 0.032 ≈ 0.18 W, and the resistor 6.4 · 0.032 ≈ 0.2 W.
  because: Power is voltage times current for each part.
a: "200 Ω, about 0.18 W in the Zener and about 0.2 W in the resistor, so half-watt parts will do"
check: At 9 V, 3.4 V ÷ 200 Ω = 17 mA, which is 12 mA for the load and 5 mA for the Zener. At 12 V the supply gives 12 · 0.032 = 0.384 W, and 0.179 + 0.205 = 0.384 W.
```

## The trap

Checking the Zener's heat with the load joined. The Zener is hottest when the load is unplugged, because then it takes the whole current. In a shunt regulator, no load is the hardest case for the Zener.

## Other ways to see it

```quarry-ways
- label: Sharing one current
  text: While the Zener holds its voltage, the series resistor has a fixed voltage across it, so its current is fixed too. The load takes the share it wants, and the Zener takes the rest. Here 32 mA comes through the resistor.
  visual:
    kind: value_rows
    params:
      headings:
      - Load takes
      - Zener takes
      - Output
      rows:
      - - "0 mA"
        - "32 mA"
        - "5.6 V"
      - - "12 mA"
        - "20 mA"
        - "5.6 V"
      - - "27 mA"
        - "5 mA"
        - "5.6 V"
      - - "40 mA"
        - "0 mA"
        - "4 V"
      focus:
      - 4
    caption: "12 V through 200 Ω into a 5.6 V Zener that needs 5 mA. Up to a load of 27 mA it holds. At 40 mA the Zener is off, and the output has fallen."
- label: What it is good for
  text: 'While the supply is steady and the Zener holds, the resistor brings in the same current whether the load uses it or not. So it has to be sized for the largest load, and the most is wasted when the load takes little. For a few milliamperes that is cheap and good enough. Its best use is as a reference: a fixed voltage that feeds almost nothing and that other circuits compare with. The next lesson builds on that.'
```

## Common mistakes

```quarry-counter
- wrong: A Zener is fitted like any other diode, with its anode toward +.
  why: Forward, it is an ordinary silicon diode and holds only about 0.7 V.
  right: Its cathode, the end with the stripe, goes toward +, so that it works in reverse breakdown.
- wrong: A Zener can be joined straight across a supply to bring its voltage down.
  why: In breakdown the curve is steep, so a supply above V_{Z} would drive a current that nothing limits.
  right: A series resistor takes the difference between the supply and V_{Z}, and it sets the current.
```

## Tips

- On a real circuit, measure V_{in} and V_{out} with the load joined. [[V_{in} − V_{out}|R]] less the load's current is what the Zener has, and it must be at least the Zener's smallest current.
- If the load never goes to zero, the Zener stays cooler. Size it for zero anyway, in case the load is unplugged.

## Reminders

```quarry-remind
- skill: Diodes, LEDs, and rectifiers
  text: Guess whether a diode conducts, solve, and check. For a Zener in reverse, the check is that I_{Z} is at least its smallest current.
- skill: Component power ratings and thermal margin
  text: Choose a part rated for about twice the power that it will meet.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/analog-electronics-and-power/zener-voltage-references/ladder/rung-1-find-the-zener-s-share
  title: 'Rung 1: find the Zener''s share'
  q: "10.7 V feeds a 4.7 V Zener through 300 Ω. The load takes 8 mA. Find the Zener's current and its power."
  steps:
  - do: The resistor carries [[10.7 − 4.7|300]] = 20 mA.
    because: It has 6 V across it while the Zener holds 4.7 V.
  - do: I_{Z} = 20 − 8 = 12 mA.
    because: 'KCL: the Zener takes what the load leaves.'
  - do: P = 4.7 · 12 = 56.4 mW.
    because: Volts times milliamperes give milliwatts.
  a: "12 mA and 56.4 mW"
  check: 'The supply gives 10.7 · 20 = 214 mW. The resistor takes 6 · 20 = 120, the load 4.7 · 8 = 37.6 and the Zener 56.4: 214 mW in all.'
- id: electrical-engineering/analog-electronics-and-power/zener-voltage-references/ladder/rung-2-a-load-that-asks-for-too-much
  title: 'Rung 2: a load that asks for too much'
  q: In the circuit of rung 1, with 10.7 V, 300 Ω and a 4.7 V Zener, a load of 150 Ω takes the place of the first one. What is the output voltage?
  steps:
  - do: At 4.7 V the load would take [[4.7|150]] ≈ 31.3 mA.
    because: First suppose that the Zener holds its voltage.
  - do: Only 20 mA comes through the resistor, so the Zener cannot be conducting.
    because: Its share would be 20 − 31.3, which is negative.
  - do: V_{out} = 10.7 · [[150|450]] ≈ 3.57 V.
    because: With the Zener off, the two resistors are a plain divider.
  a: About 3.57 V
  check: "3.57 V is below 4.7 V, so the Zener is indeed off."
- id: electrical-engineering/analog-electronics-and-power/zener-voltage-references/ladder/rung-3-how-steady-is-it
  title: 'Rung 3: how steady is it'
  q: The 4.7 V Zener of rung 1, behind 300 Ω on 10.7 V, acts like a source in series with r_{z} = 8 Ω. With no load, the supply rises by 1.54 V. How far does the output rise?
  steps:
  - do: The current rises by [[1.54|300 + 8]] = 0.005 A.
    because: For the change alone, the series resistor and r_{z} are in series.
  - do: The output rises by 0.005 · 8 = 0.04 V.
    because: Only r_{z} turns the change of current into a change at the output.
  a: By 40 mV
  check: 'By a divider: 1.54 · [[8|308]] = 0.04 V. The rise of the supply reaches the output 38.5 times smaller.'
- id: electrical-engineering/analog-electronics-and-power/zener-voltage-references/ladder/rung-4-a-reference-and-an-op-amp
  title: 'Rung 4: a reference and an op-amp'
  q: A 3.3 V Zener feeds the + input of a non-inverting amplifier with R_{f} = 12 kΩ and R_{g} = 22 kΩ. What is the output, and what does the Zener notice when the load on the op-amp changes?
  steps:
  - do: V_{out} = 3.3 · (1 + [[12|22]]) = 3.3 · [[34|22]] = 5.1 V.
    because: It is the gain of a non-inverting amplifier.
  - do: The Zener notices nothing.
    because: The + input takes no current, so the Zener's current and voltage stay the same. The op-amp's supply feeds the load.
  a: "5.1 V, and nothing"
  check: 'KCL at the − input: [[5.1 − 3.3|12]] = 0.15 mA arrives and [[3.3|22]] = 0.15 mA leaves. Neither current comes from the Zener.'
```

## Flash cards

```quarry-flash
- id: electrical-engineering/analog-electronics-and-power/zener-voltage-references/flash/15-v-feeds-a-6-2-v
  q: "15 V feeds a 6.2 V Zener through 440 Ω, and the load takes 13 mA. What does the Zener carry?"
  a: "7 mA. The resistor carries 8.8 ÷ 0.44 = 20 mA, and 20 − 13 = 7."
- id: electrical-engineering/analog-electronics-and-power/zener-voltage-references/flash/when-is-the-zener-of-a
  q: When is the Zener of a shunt regulator hottest?
  a: At the highest supply voltage with the load unplugged.
- id: electrical-engineering/analog-electronics-and-power/zener-voltage-references/flash/what-happens-to-a-zener-circuit
  q: What happens to a Zener circuit when the load wants more current than the series resistor brings in?
  a: The Zener stops conducting, and the output falls below V_{Z}.
```
