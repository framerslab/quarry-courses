---
id: "00a65ffb-bbcf-59b0-b0dc-3224327eaf46"
slug: maximum-power-transfer
title: Maximum power transfer
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/dc-circuit-analysis/maximum-power-transfer
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Maximum power transfer

## In plain words

On a bicycle you give the most power in a middle gear. In the lowest gear your legs spin against almost nothing, and in the highest they can hardly turn. A source with resistance inside it is similar. A very small load resistor draws a large current but gets almost no voltage. A very large one gets almost all the voltage but hardly any current. Power is voltage times current, so both ends give little, and the most lies in between. It comes when the load's resistance equals the source's own Thevenin resistance. This result is the **maximum power transfer theorem**, and a load chosen this way is called a **matched load**. R_{Th} then turns as much power into heat as the load gets, so matching is for getting the most power out of a weak source. It is not for power supplies.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - RL: 0
        P: 0
      - RL: 0.5
        P: 4.15
      - RL: 1
        P: 6.85
      - RL: 2
        P: 9.82
      - RL: 3
        P: 11.06
      - RL: 4.5
        P: 11.52
      - RL: 6
        P: 11.28
      - RL: 7.5
        P: 10.8
      - RL: 9
        P: 10.24
      - RL: 12
        P: 9.14
      - RL: 15
        P: 8.18
      - RL: 18
        P: 7.37
    encoding:
      x:
        field: RL
        type: quantitative
        title: Load resistance (kΩ)
      "y":
        field: P
        type: quantitative
        title: Load power (mW)
        scale:
          domain:
          - 0
          - 13
    layer:
    - mark: line
    - mark: point
      data:
        values:
        - RL: 4.5
          P: 11.52
caption: The load's power for 14.4 V and 4.5 kΩ. It climbs steeply, peaks at 11.52 mW when the load is 4.5 kΩ, and falls slowly for larger loads.
```

![Load power (mW) by Load resistance (kΩ). From 0 at 0 up to 11.52 at 4.5 and down to 7.37 at 18. 11.52 at 4.5.](./assets/diagrams/maximum-power-transfer-picture-1.svg)

## Why it works

The load's current is [[V_{Th}|R_{Th} + R_{L}]], so its power is P = [[V_{Th}² · R_{L}|(R_{Th} + R_{L})²]]. To make P large, make [[(R_{Th} + R_{L})²|R_{L}]] small. Multiply out and rearrange, and that fraction equals 4R_{Th} + [[(R_{L} − R_{Th})²|R_{L}]]. The first part is fixed. The second part is a square over a positive number, so it is never negative, and it is 0 only when R_{L} = R_{Th}. There the fraction is as small as it can be, 4R_{Th}, and P = [[V_{Th}²|4R_{Th}]] is as large as it can be.

## The rule

For a source with a fixed V_{Th}, not 0, and a fixed R_{Th} above 0, a load resistor takes the most power when R_{L} = R_{Th}. That power is P_{max} = [[V_{Th}²|4R_{Th}]]. The load then has half of V_{Th} across it. The efficiency here is the load's power divided by all the power that V_{Th} delivers. It is [[R_{L}|R_{Th} + R_{L}]], so 50% at the match. The equivalent does not tell what a circuit inside a box wastes.

## How to do it

1. Check what you may choose. The theorem is about choosing the load for a source that is given.
2. Take the load off and find V_{Th} and R_{Th} at its terminals.
3. Set R_{L} = R_{Th}.
4. Work out P_{max} = [[V_{Th}²|4R_{Th}]].
5. Check with P = V · I: the voltage is half of V_{Th}, and the current is [[V_{Th}|2R_{Th}]].

## Worked example

```quarry-example
id: electrical-engineering/dc-circuit-analysis/maximum-power-transfer/example
title: The best load for a box
q: A box has the Thevenin equivalent 14.4 V in series with 4.5 kΩ. Which load takes the most power from it, and how much? How much does a 9 kΩ load take, and what is the efficiency, counted from V_{Th}?
steps:
- do: R_{L} = R_{Th} = 4.5 kΩ.
  because: The source is given and the load is ours to choose, so the theorem applies.
- do: P_{max} = [[14.4²|4 · 4.5]] = [[207.36|18]] = 11.52 mW.
  because: Volts squared divided by kilohms give milliwatts.
- do: 'With 9 kΩ: I = [[14.4|13.5]] mA, and P = I² · 9 = 10.24 mW.'
  because: '[[14.4|13.5]] = [[16|15]], and [[256|225]] · 9 = 10.24.'
- do: Its efficiency is [[9|4.5 + 9]] = [[2|3]], about 67%.
  because: The same current passes through both resistances, so the powers stand in the ratio of the resistances.
a: "4.5 kΩ takes the most, 11.52 mW; a 9 kΩ load takes 10.24 mW at about 67% efficiency"
check: At the match the load has 7.2 V and carries [[14.4|9]] = 1.6 mA, and 7.2 · 1.6 = 11.52 mW. With 9 kΩ, V_{Th} delivers 14.4 · [[16|15]] = 15.36 mW, and [[10.24|15.36]] = [[2|3]].
```

## The trap

Matching a power supply to its load. At the match, the supply's own resistance turns as much power into heat as the load gets. A supply for a motor or a lamp should have an R_{Th} far smaller than the load. Match only when you need the most power from a weak source and can afford to waste as much again.

## Other ways to see it

```quarry-ways
- label: Three loads on one source
  text: Take 14.4 V in series with 4.5 kΩ and try three loads. The smaller load gets more current, the larger one gets more voltage, and the matched one gets the most power.
  visual:
    kind: value_rows
    params:
      headings:
      - Load
      - Current
      - Power
      rows:
      - - "3.5 kΩ"
        - "1.8 mA"
        - "11.34 mW"
      - - "4.5 kΩ"
        - "1.6 mA"
        - "11.52 mW"
      - - "7.5 kΩ"
        - "1.2 mA"
        - "10.8 mW"
      focus:
      - 2
    caption: The matched load, 4.5 kΩ, takes 11.52 mW. A load on either side of it takes less.
- label: Half and half
  text: At the match, R_{Th} and the load are equal and carry the same current. So they share the voltage equally, and they share the power equally. The load gets half of V_{Th} and half of the power that V_{Th} delivers.
```

## Common mistakes

```quarry-counter
- wrong: A smaller load resistor always draws more power, because it draws more current.
  why: Below R_{Th} the voltage falls faster than the current rises.
  right: From 14.4 V and 4.5 kΩ, a 3.5 kΩ load draws 1.8 mA but takes 11.34 mW, less than the 11.52 mW of the matched load.
- wrong: The load that takes the most power is the most efficient one.
  why: Efficiency is [[R_{L}|R_{Th} + R_{L}]], and it keeps growing as the load's resistance grows.
  right: The matched load runs at 50%. The 9 kΩ load runs at about 67% with less power.
```

## Tips

- The peak is flat. A load of twice R_{Th}, or of half R_{Th}, takes eight ninths of the most possible, about 89%.
- At the match the load has half of V_{Th}. If the size of its voltage is above half of that of V_{Th}, the load is larger than R_{Th}.
- Ask first which one you may change, the load or the source.

## Reminders

```quarry-remind
- skill: Thevenin equivalent
  text: Seen from its terminals, a linear circuit is V_{Th} in series with R_{Th}.
- skill: Squaring a sum
  text: (a + b)² = a² + 2ab + b² and (a − b)² = a² − 2ab + b², so (a + b)² = 4ab + (a − b)².
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/dc-circuit-analysis/maximum-power-transfer/ladder/rung-1-from-a-thevenin-source
  title: 'Rung 1: from a Thevenin source'
  q: A signal source has V_{Th} = 6.4 V and R_{Th} = 80 Ω. What is the greatest power it can give a load, and which load takes it?
  steps:
  - do: R_{L} = 80 Ω.
    because: The load must equal R_{Th}.
  - do: P_{max} = [[6.4²|4 · 80]] = [[40.96|320]] = 0.128 W.
    because: Put the two values into the formula, with ohms giving watts.
  a: "0.128 W, in an 80 Ω load"
  check: The load has 3.2 V, so P = [[3.2²|80]] = [[10.24|80]] = 0.128 W.
- id: electrical-engineering/dc-circuit-analysis/maximum-power-transfer/ladder/rung-2-from-a-norton-source
  title: 'Rung 2: from a Norton source'
  q: A source is given as 5 mA in parallel with 1.6 kΩ. What is the greatest power a load can draw from it?
  steps:
  - do: V_{Th} = 5 · 1.6 = 8 V, with R_{Th} = 1.6 kΩ.
    because: Turn the Norton form into the Thevenin form first.
  - do: P_{max} = [[8²|4 · 1.6]] = [[64|6.4]] = 10 mW.
    because: Volts squared divided by kilohms give milliwatts.
  a: "10 mW, in a 1.6 kΩ load"
  check: At the match the 5 mA splits equally, so the load carries 2.5 mA, and 2.5² · 1.6 = 10 mW.
- id: electrical-engineering/dc-circuit-analysis/maximum-power-transfer/ladder/rung-3-work-backward
  title: 'Rung 3: work backward'
  q: Of all possible load resistors, 1.25 kΩ takes the most power from a source, and it takes 45 mW. Find the size of V_{Th} and of the load's current.
  steps:
  - do: R_{Th} = 1.25 kΩ.
    because: The load that takes the most power equals R_{Th}.
  - do: V_{Th}² = 4 · R_{Th} · P_{max} = 4 · 1.25 · 45 = 225, so V_{Th} = 15 V.
    because: Solve P_{max} = [[V_{Th}²|4R_{Th}]] for V_{Th}².
  - do: I = [[15|1.25 + 1.25]] = 6 mA.
    because: The two equal resistances are in series across V_{Th}.
  a: "15 V and 6 mA"
  check: "6² · 1.25 = 36 · 1.25 = 45 mW."
- id: electrical-engineering/dc-circuit-analysis/maximum-power-transfer/ladder/rung-4-when-the-load-is-fixed
  title: 'Rung 4: when the load is fixed'
  q: A 30 Ω heating pad must be fed from one of two 12 V sources. One has 30 Ω of resistance inside it, and the other has 2 Ω. Which one gives the pad more power?
  steps:
  - do: "30 Ω source: I = [[12|60]] = 0.2 A, and P = 0.2² · 30 = 1.2 W."
    because: The inner resistance and the pad are in series.
  - do: "2 Ω source: I = [[12|32]] = 0.375 A, and P = 0.375² · 30, about 4.22 W."
    because: Less resistance inside leaves more current for the same pad.
  - do: Take the 2 Ω source.
    because: Here the load is fixed and the source is chosen, so the theorem does not apply. The smallest inner resistance is best.
  a: 'The 2 Ω source: about 4.22 W against 1.2 W'
  check: The pad has 6 V from the first source and 11.25 V from the second, and [[6²|30]] = 1.2 W and [[11.25²|30]] ≈ 4.22 W. The efficiencies are [[30|32]], about 94%, and [[30|60]] = 50%. The source that matches is the worse choice.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/dc-circuit-analysis/maximum-power-transfer/flash/which-load-takes-the-most-power
  q: Which load resistor takes the most power from a source with a given R_{Th}?
  a: The one with R_{L} = R_{Th}.
- id: electrical-engineering/dc-circuit-analysis/maximum-power-transfer/flash/v-th-6-v-and-r-th
  q: A weak linear source reads 4.6 V with nothing connected. Its matched load carries 0.5 mA. How much power does that load take?
  a: "1.15 mW: at the match the load has half of the open voltage, and 2.3 V · 0.5 mA = 1.15 mW."
- id: electrical-engineering/dc-circuit-analysis/maximum-power-transfer/flash/what-part-of-the-power-is
  q: When the load is matched, what part of the power that V_{Th} delivers is lost in R_{Th}?
  a: Half of it.
```
