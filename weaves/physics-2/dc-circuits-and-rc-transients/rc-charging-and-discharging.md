---
id: "4b227c29-cb78-51c1-8df1-237bd41b121f"
slug: rc-charging-and-discharging
title: RC charging and discharging
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/dc-circuits-and-rc-transients/rc-charging-and-discharging
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# RC charging and discharging

## In plain words

Connect a battery, a resistor and an empty capacitor in one loop. The capacitor fills fast at first, then more and more slowly, like a tire filled from a tank of compressed air: the more pressure there is inside, the weaker the push that is left. Here the battery's voltage is shared. At the start the capacitor has none of it, so the resistor has it all and the current is at its largest. As the capacitor's voltage climbs, the resistor's share shrinks, and so does the current. How long this takes is set by resistance times capacitance, a time called the **time constant** τ, the Greek letter tau. After one τ the capacitor has 63% of its final voltage. After five it has more than 99%.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Capacitor voltage, percent of the largest
    data:
      values:
      - t: 0
        p: 0
        curve: charging
      - t: 0.25
        p: 22.1
        curve: charging
      - t: 0.5
        p: 39.3
        curve: charging
      - t: 0.75
        p: 52.8
        curve: charging
      - t: 1
        p: 63.2
        curve: charging
      - t: 1.25
        p: 71.3
        curve: charging
      - t: 1.5
        p: 77.7
        curve: charging
      - t: 1.75
        p: 82.6
        curve: charging
      - t: 2
        p: 86.5
        curve: charging
      - t: 2.25
        p: 89.5
        curve: charging
      - t: 2.5
        p: 91.8
        curve: charging
      - t: 2.75
        p: 93.6
        curve: charging
      - t: 3
        p: 95
        curve: charging
      - t: 3.5
        p: 97
        curve: charging
      - t: 4
        p: 98.2
        curve: charging
      - t: 4.5
        p: 98.9
        curve: charging
      - t: 5
        p: 99.3
        curve: charging
      - t: 0
        p: 100
        curve: discharging
      - t: 0.25
        p: 77.9
        curve: discharging
      - t: 0.5
        p: 60.7
        curve: discharging
      - t: 0.75
        p: 47.2
        curve: discharging
      - t: 1
        p: 36.8
        curve: discharging
      - t: 1.25
        p: 28.7
        curve: discharging
      - t: 1.5
        p: 22.3
        curve: discharging
      - t: 1.75
        p: 17.4
        curve: discharging
      - t: 2
        p: 13.5
        curve: discharging
      - t: 2.25
        p: 10.5
        curve: discharging
      - t: 2.5
        p: 8.2
        curve: discharging
      - t: 2.75
        p: 6.4
        curve: discharging
      - t: 3
        p: 5
        curve: discharging
      - t: 3.5
        p: 3
        curve: discharging
      - t: 4
        p: 1.8
        curve: discharging
      - t: 4.5
        p: 1.1
        curve: discharging
      - t: 5
        p: 0.7
        curve: discharging
    mark: line
    encoding:
      x:
        field: t
        type: quantitative
        title: Time in time constants (t ÷ τ)
      "y":
        field: p
        type: quantitative
        title: Voltage (%)
      color:
        field: curve
        type: nominal
caption: After one time constant a capacitor that charges from empty is at 63%, and a discharging one is down to 37%. After five the change is nearly complete.
```

![Capacitor voltage, percent of the largest. Voltage (%) by Time in time constants (t ÷ τ). charging: from 0 at 0 up to 99.3 at 5. discharging: from 100 at 0 down to 0.7 at 5.](./assets/diagrams/rc-charging-and-discharging-picture-1.svg)

## Why it works

Walk around the loop at any time t: emf − I R − [[q|C]] = 0. The current is the rate at which the charge grows, I = [[dq|dt]], so R [[dq|dt]] = emf − [[q|C]]. The right side is the gap between the battery's voltage and the capacitor's: the smaller the gap, the slower the filling.

Separate the variables: [[dq|C emf − q]] = [[dt|R C]]. Integrate from q = 0 at t = 0: −ln(1 − [[q|C emf]]) = [[t|R C]]. Undo the logarithm: q = C emf (1 − e^{−t/(R C)}). The voltage of a capacitor, [[q|C]], cannot jump, because a jump would need an infinite current.

## The rule

The time constant is τ = R C, in seconds for ohms and farads.
Charging from empty: V_{C} = emf (1 − e^{−t/τ}) and I = [[emf|R]] e^{−t/τ}.
Discharging from V_{0} through R: V_{C} = V_{0} e^{−t/τ}, with a current of size [[V_{0}|R]] e^{−t/τ} that runs the other way.
Both are cases of one formula, for any start and a steady end: V_{C} = V_{end} + (V_{start} − V_{end}) e^{−t/τ}.

## How to do it

1. Find τ = R C. Kilohms times microfarads give milliseconds, and megohms (millions of ohms) times microfarads give seconds.
2. Write down the voltage at the start and at the end. An empty capacitor starts at 0 and ends at the emf. A discharging one ends at 0.
3. For the voltage at a time, put [[t|τ]] into the formula.
4. For the time to reach a voltage, get e^{−t/τ} alone on one side, take ln of both sides, and multiply by −τ.
5. For the current, divide the resistor's voltage by R. When charging, that voltage is emf − V_{C}. In a discharge it is V_{C}.
6. Check with the loop rule. While a battery charges the capacitor, the resistor's voltage and the capacitor's add to the emf. In a discharge the two are equal.

## Table

```quarry-table
head:
- After
- 'Charging: part of the final voltage'
- 'Discharging: part of the first voltage'
rows:
- - "1 τ"
  - "63.2%"
  - "36.8%"
- - "2 τ"
  - "86.5%"
  - "13.5%"
- - "3 τ"
  - "95.0%"
  - "5.0%"
- - "4 τ"
  - "98.2%"
  - "1.8%"
- - "5 τ"
  - "99.3%"
  - "0.7%"
```

## Worked example

```quarry-example
id: physics-2/dc-circuits-and-rc-transients/rc-charging-and-discharging/example
title: The pause before an alarm
q: When a door opens, a 9.0 V battery starts to charge an empty 20 µF capacitor through 150 kΩ. The alarm sounds when the capacitor reaches 6.0 V. Find the time constant, the current at the start, the voltage and the current after 4.5 s, and how long the pause is.
steps:
- do: τ = R C = (150 × 10³)(20 × 10^{−6}) = 3.0 s.
  because: "150 kΩ times 20 µF is 3,000 ms."
- do: At the start I = [[9.0 V|150 kΩ]] = 0.060 mA = 60 µA.
  because: The capacitor is empty, so the whole 9.0 V is across the resistor.
- do: 'At 4.5 s: V_{C} = 9.0 (1 − e^{−1.5}) = 9.0 (1 − 0.223) = 7.0 V.'
  because: "4.5 s is 1.5 time constants."
- do: 'At 4.5 s: I = 60 · e^{−1.5} = 60 · 0.223 = 13 µA.'
  because: The current falls from its first value along the same exponential.
- do: 'The pause: 9.0 (1 − e^{−t/3.0}) = 6.0 gives e^{−t/3.0} = [[1|3]], so t = 3.0 · ln 3 = 3.3 s.'
  because: At 6.0 V a third of the gap is left. Taking ln of both sides frees t, and −ln([[1|3]]) = ln 3 = 1.10.
a: |-
  τ = 3.0 s
  Current at the start: 60 µA
  After 4.5 s: 7.0 V and 13 µA
  The pause: 3.3 s
check: 'At the start 60 µA · 150 kΩ = 9.0 V, the whole emf. At 4.5 s, with more digits, the resistor has 13.4 µA · 150 kΩ = 2.0 V, and 7.0 + 2.0 = 9.0 V. The pause: 9.0 (1 − e^{−3.3/3.0}) = 9.0 · 0.667 = 6.0 V.'
```

## The trap

Using 1 − e^{−t/τ} for the current. The charge and the voltage of a filling capacitor grow, so they carry the 1 −. The current is how fast it fills. That is largest at the first instant and falls toward zero as e^{−t/τ}, in charging and in discharging alike.

## Other ways to see it

```quarry-ways
- label: Follow the gap
  text: Look only at the gap between the voltage now and the final voltage. In each time constant it shrinks to 37% of what it was. Charging from empty to 9.0 V, the gap goes 9.0 V, 3.3 V, 1.2 V, 0.45 V. A discharge is the same story with 0 V as the final value.
- label: By halves
  text: The gap halves every τ ln 2, about 0.69 τ, because e^{−ln 2} = [[1|2]]. With τ = 3.0 s that is every 2.1 s. From empty, the capacitor is half full after 2.1 s, three quarters full after 4.2 s and seven eighths full after 6.2 s.
- label: By the first slope
  text: At the first instant the voltage of an empty capacitor climbs at the rate [[emf|τ]]. If it kept that rate it would reach the full emf after exactly one time constant. It slows down on the way, so it gets to 63%.
- label: Why ohms times farads is seconds
  text: An ohm is a volt per ampere and a farad is a coulomb per volt. Multiply them and the volts cancel, which leaves coulombs per ampere. An ampere is a coulomb per second, so what is left is a second.
```

## Common mistakes

```quarry-counter
- wrong: After one time constant the capacitor is full.
  why: The filling slows down all the way. After one τ 37% of the gap is left.
  right: From empty it is 63% full after one τ and 99.3% full after five.
- wrong: A larger resistor leaves the capacitor with a lower voltage in the end.
  why: In the end no current runs, so the resistor has no voltage across it, whatever its size.
  right: The final voltage is the emf. R changes only how long it takes.
```

## Tips

- Test a formula at both ends. At t = 0, e^{0} = 1. After a very long time e^{−t/τ} is as good as 0.
- The voltage never passes its final value, so the number you take ln of lies between 0 and 1. If it does not, look for a slip.
- A capacitor can stay charged long after the supply is off, and a large one at a high voltage can give a dangerous shock. Let it drain through a resistor for at least five time constants, and check it with a voltmeter before anyone touches it.

## Reminders

```quarry-remind
- skill: Exponential growth and decay
  text: 'ln undoes e: from e^{−t/3.0} = [[1|3]] you get t = 3.0 · ln 3.'
- skill: Capacitors and dielectrics
  text: 'A capacitor''s voltage is its charge over its capacitance: 60 µC on 20 µF is 3.0 V.'
```

## Practice ladder

```quarry-ladder
- id: physics-2/dc-circuits-and-rc-transients/rc-charging-and-discharging/ladder/rung-1-how-long-is-long-enough
  title: 'Rung 1: how long is long enough'
  q: An empty 100 µF capacitor charges through 4.7 kΩ. What is the time constant, how long are five time constants, and how full is the capacitor then?
  steps:
  - do: τ = 4.7 · 100 = 470 ms = 0.47 s.
    because: Kilohms times microfarads give milliseconds.
  - do: "5 τ = 5 · 0.47 = 2.35 s, about 2.4 s."
    because: The time constant is known, so multiply it.
  - do: V_{C} = emf (1 − e^{−5}) = emf (1 − 0.0067) = 0.993 emf.
    because: The time is 5 τ, so the exponent is −5, and less than 1% of the gap is left.
  a: |-
    τ = 0.47 s
    5 τ = 2.35 s, about 2.4 s
    The capacitor is then 99.3% full
  check: Each time constant leaves 0.368 of the gap, and 0.368^{5} = 0.0067 of it after five. The capacitor passes 99% a little sooner, at τ · ln 100 = 0.47 · 4.61 = 2.2 s.
- id: physics-2/dc-circuits-and-rc-transients/rc-charging-and-discharging/ladder/rung-2-letting-it-drain
  title: 'Rung 2: letting it drain'
  q: A 4.0 µF capacitor is charged to 25 V and then joined to a 3.0 MΩ resistor. Find its voltage and the current after 24 s.
  steps:
  - do: τ = 3.0 · 4.0 = 12 s.
    because: Megohms times microfarads give seconds.
  - do: V = 25 e^{−24/12} = 25 e^{−2} = 25 · 0.1353 = 3.38 V, about 3.4 V.
    because: There is no battery in the loop, so the voltage falls toward 0. 24 s is two time constants.
  - do: I = [[3.38 V|3.0 MΩ]] = 1.1 µA.
    because: The resistor has the capacitor's voltage across it. Volts divided by megohms give microamperes.
  a: "3.4 V and 1.1 µA"
  check: 'By the logarithm: ln([[25|3.38]]) = 2.0, so 3.38 V comes after two time constants, 24 s. The current started at [[25|3.0]] = 8.3 µA, and 8.3 · 0.135 = 1.1 µA.'
- id: physics-2/dc-circuits-and-rc-transients/rc-charging-and-discharging/ladder/rung-3-a-leak-on-the-shelf
  title: 'Rung 3: a leak on the shelf'
  q: A 10 µF capacitor is charged to 10 V and left with nothing connected. After 90 s a meter that takes almost no current shows 7.0 V. The charge leaks through the material between the plates. What is the resistance of that material?
  steps:
  - do: "7.0 = 10 e^{−90/τ}, so e^{−90/τ} = 0.70."
    because: The leak is a discharge through an unknown resistance.
  - do: '[[90|τ]] = −ln 0.70 = 0.357, so τ = [[90|0.357]] = 252 s.'
    because: Taking ln brings the exponent down.
  - do: R = [[τ|C]] = [[252|10 × 10^{−6}]] = 2.5 × 10^{7} Ω = 25 MΩ.
    because: τ = R C, and C is known.
  a: about 25 MΩ
  check: "25 MΩ · 10 µF = 250 s, and 10 e^{−90/250} = 10 · 0.698 = 7.0 V."
- id: physics-2/dc-circuits-and-rc-transients/rc-charging-and-discharging/ladder/rung-4-a-start-that-is-not-empty
  title: 'Rung 4: a start that is not empty'
  q: A capacitor holds 2.0 V when it is joined through a resistor to an 8.0 V battery, + end to + end. The time constant is 2.0 s. Find the voltage after 2.0 s and the time at which it reaches 5.0 V.
  steps:
  - do: V_{C} = 8.0 + (2.0 − 8.0) e^{−t/2.0} = 8.0 − 6.0 e^{−t/2.0}.
    because: The start is 2.0 V, the end is 8.0 V, and the gap of 6.0 V is what shrinks.
  - do: 'At 2.0 s: 8.0 − 6.0 · 0.368 = 5.8 V.'
    because: One time constant leaves 36.8% of the gap.
  - do: 'For 5.0 V: 6.0 e^{−t/2.0} = 3.0, so e^{−t/2.0} = [[1|2]] and t = 2.0 · ln 2 = 1.39 s, about 1.4 s.'
    because: At 5.0 V half of the gap is left, and ln 2 = 0.693.
  a: "5.8 V after 2.0 s\n5.0 V after 1.4 s"
  check: Look at the gap to 8.0 V. At 2.0 s it is 8.0 − 5.8 = 2.2 V, and [[2.2|6.0]] = 0.37 of the first gap is what one time constant leaves. At 1.39 s the formula gives 8.0 − 6.0 · 0.499 = 5.0 V. At t = 0 it gives 2.0 V, the start.
```

## Flash cards

```quarry-flash
- id: physics-2/dc-circuits-and-rc-transients/rc-charging-and-discharging/flash/what-percent-of-the-final-voltage
  q: What percent of its final voltage does a capacitor that charges from empty have after one time constant?
  a: "63%, because 1 − e^{−1} = 0.632."
- id: physics-2/dc-circuits-and-rc-transients/rc-charging-and-discharging/flash/when-is-the-charging-current-largest
  q: When is the charging current largest, and what is it then?
  a: 'At the first instant: [[emf|R]] for an empty capacitor.'
- id: physics-2/dc-circuits-and-rc-transients/rc-charging-and-discharging/flash/why-can-the-voltage-of-a
  q: Why can the voltage of a capacitor not jump?
  a: Its voltage is q ÷ C, and a jump in charge would need an infinite current.
- id: physics-2/dc-circuits-and-rc-transients/rc-charging-and-discharging/flash/2-0-k-and-30-f
  q: "2.0 kΩ and 30 µF: what is the time constant?"
  a: "60 ms, because kilohms times microfarads give milliseconds."
```
