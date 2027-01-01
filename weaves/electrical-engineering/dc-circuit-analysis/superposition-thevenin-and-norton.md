---
id: c0960732-259c-5ce7-ac77-145d8b12876d
slug: superposition-thevenin-and-norton
title: Superposition, Thevenin, and Norton
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/dc-circuit-analysis/superposition-thevenin-and-norton
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Superposition, Thevenin, and Norton

## In plain words

Put a tangle of sources and resistors in a box and let two wires stick out. From outside you can connect one load after another and read the voltage and current of each. If the circuit in the box is linear and has a definite voltage at the wires for each current you draw, no such test can tell it from a box with one voltage source and one resistor in series. That small stand-in is called the **Thevenin equivalent**. Its source is the voltage at the two wires with nothing connected, V_{Th}. Its resistor, R_{Th}, says how much that voltage sags when a load draws current. Unless R_{Th} is 0, the same box can also be drawn as a current source with that resistor in parallel, which is called the **Norton equivalent**. With either one, trying a new load takes one line of work.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - I: 0
        V: 14.4
      - I: 1.2
        V: 9
      - I: 1.8
        V: 6.3
      - I: 3.2
        V: 0
    encoding:
      x:
        field: I
        type: quantitative
        title: Load current (mA)
      "y":
        field: V
        type: quantitative
        title: Load voltage (V)
        scale:
          domain:
          - 0
          - 15
    layer:
    - mark: line
    - mark: point
caption: The worked example seen from its terminals. The line starts at 14.4 V with nothing connected, passes 9 V at 1.2 mA and 6.3 V at 1.8 mA, and ends at 3.2 mA with 0 V.
```

![Load voltage (V) by Load current (mA). 14.4 at 0, 9 at 1.2, 6.3 at 1.8 and 0 at 3.2.](./assets/diagrams/superposition-thevenin-and-norton-picture-1.svg)

## Why it works

Let the load draw a current I from the box. By superposition, the voltage at the terminals has two parts. The sources inside, with no current drawn, give V_{Th}. The current I alone, with the independent sources turned off, takes away a voltage in proportion to I, and the factor is a resistance, R_{Th}. So V = V_{Th} − I · R_{Th}, a straight line. A source V_{Th} in series with R_{Th} has that same line, so it cannot be told apart from the box. The gain is speed: once the box is reduced to V_{Th} and R_{Th}, the voltage of any load resistor is one voltage divider. (A dependent source can make R_{Th} negative. Then check first that R_{Th} + R_{L} is not 0.)

## The rule

The box holds a linear circuit with a definite voltage at its terminals for each current drawn from them, zero included, and its dependent sources are controlled from inside it. V_{Th} is the open-circuit voltage, measured with nothing connected. R_{Th} is the resistance seen from the terminals with every independent source turned off: the volts there for each ampere pushed in. Thevenin: V_{Th} in series with R_{Th} acts like the box for every load. When R_{Th} is not 0, there is also the Norton form: I_{N} = [[V_{Th}|R_{Th}]] in parallel with the same R_{Th}. This I_{N} is the short-circuit current, which a plain wire across the terminals would carry. So when I_{N} is not 0, R_{Th} = [[V_{Th}|I_{N}]].

## How to do it

1. Take the load off, and mark the two terminals a and b.
2. Find the voltage between the open terminals. This is V_{Th}. Use nodal or mesh analysis, a divider, or superposition.
3. Find R_{Th} by the row of the table that fits the circuit.
4. Draw V_{Th} in series with R_{Th}, or, when R_{Th} is not 0, I_{N} = [[V_{Th}|R_{Th}]] in parallel with R_{Th}.
5. Put the load resistor back. If R_{Th} + R_{L} is not 0, V_{L} = V_{Th} · [[R_{L}|R_{Th} + R_{L}]] and I_{L} = [[V_{Th}|R_{Th} + R_{L}]].

## Table

```quarry-table
head:
- What is in the box
- How to find R_{Th}
rows:
- - Independent sources and resistors
  - 'Turn the sources off (voltage source: wire; current source: gap) and combine the resistors as seen from the terminals'
- - Dependent sources as well
  - Divide V_{Th} by the short-circuit current, when that is not 0. Or turn off the independent sources, push a test current of 1 mA into a and out of b, and read the volts from a to b as kilohms
- - Dependent sources and resistors only
  - 'V_{Th} is 0, so test from outside: push a test current into a and out of b, and read the voltage from a to b. When R_{Th} is not 0, you can also apply a test voltage and read the current. R_{Th} is the volts over the amperes'
```

## Worked example

```quarry-example
id: electrical-engineering/dc-circuit-analysis/superposition-thevenin-and-norton/example
title: One circuit, two loads
q: A 19.2 V supply feeds node N through 4 kΩ, and 12 kΩ runs from N to ground. A 1.5 kΩ resistor leads from N to terminal a, and terminal b is ground. Find the Thevenin and Norton equivalents at a and b. Then find the voltage of a 7.5 kΩ load and of a 3.5 kΩ load.
steps:
- do: V_{Th} = 19.2 · [[12|4 + 12]] = 14.4 V.
  because: With nothing connected, no current passes through the 1.5 kΩ, so it drops 0 V and a is at the voltage of N.
- do: R_{Th} = 1.5 + [[4 · 12|4 + 12]] = 1.5 + 3 = 4.5 kΩ.
  because: With the supply replaced by a wire, the 4 kΩ and 12 kΩ both run from N to ground. The 1.5 kΩ is in series with that pair.
- do: I_{N} = [[14.4|4.5]] = 3.2 mA.
  because: The Norton current is V_{Th} divided by R_{Th}.
- do: 'With 7.5 kΩ: V_{L} = 14.4 · [[7.5|12]] = 9 V. With 3.5 kΩ: V_{L} = 14.4 · [[3.5|8]] = 6.3 V.'
  because: Each load makes a voltage divider with R_{Th}.
a: "14.4 V in series with 4.5 kΩ, or 3.2 mA in parallel with 4.5 kΩ; the loads get 9 V and 6.3 V"
check: 'Put the 7.5 kΩ load on the original circuit. It draws [[9|7.5]] = 1.2 mA, so N is at 9 + 1.2 · 1.5 = 10.8 V. Into N comes [[19.2 − 10.8|4]] = 2.1 mA, and out goes [[10.8|12]] + 1.2 = 0.9 + 1.2 = 2.1 mA. With 3.5 kΩ the load draws [[6.3|3.5]] = 1.8 mA and N is at 9 V: [[19.2 − 9|4]] = 2.55 mA comes in, and [[9|12]] + 1.8 = 2.55 mA goes out. With a wire from a to b, N is at 4.8 V, and the wire carries [[4.8|1.5]] = 3.2 mA.'
```

## The trap

Looking for V_{Th} with the load in place. V_{Th} belongs to the open terminals, so take the load off first. And keep the short circuit on paper: a wire across a real battery or supply can carry enough current to burn you. On the bench, use two readings with safe loads, as in rung 2.

## Other ways to see it

```quarry-ways
- label: A battery that sags
  text: A worn 1.5 V cell shows 1.5 V when nothing is connected and 1.2 V when it feeds a lamp with 0.1 A. The missing 0.3 V is lost inside the cell. It behaves like 1.5 V in series with 0.3 ÷ 0.1 = 3 Ω, and nobody had to open it.
- label: One step at a time
  text: 'A voltage source V in series with R can be swapped for a current source [[V|R]] in parallel with the same R, its arrow toward the terminal that was +. That swap is called a **source transformation**. Use it to fold the worked example''s circuit up from the supply toward the wires: swap, combine, swap back, add the last resistor.'
  visual:
    kind: stage_tiles
    params:
      stages:
      - - To current
        - "4.8 mA, 4 kΩ"
      - - Join 12 kΩ
        - "4.8 mA, 3 kΩ"
      - - To voltage
        - "14.4 V, 3 kΩ"
      - - Add 1.5 kΩ
        - "14.4 V, 4.5 kΩ"
    caption: "19.2 V with 4 kΩ becomes 4.8 mA beside 4 kΩ. Beside 12 kΩ that makes 3 kΩ. Back to 14.4 V with 3 kΩ, plus 1.5 kΩ in series."
- label: Two drawings, one behavior
  text: Test the two equivalents with nothing connected, with a load, and with a wire across the terminals. They agree each time, so outside the box there is no difference between them.
  visual:
    kind: value_rows
    params:
      headings:
      - Connect
      - Thevenin
      - Norton
      rows:
      - - Nothing
        - "14.4 V"
        - "14.4 V"
      - - "7.5 kΩ"
        - "9 V"
        - "9 V"
      - - A wire
        - "3.2 mA"
        - "3.2 mA"
      focus:
      - 2
    caption: "14.4 V in series with 4.5 kΩ, and 3.2 mA in parallel with 4.5 kΩ, give the same result for every test."
```

## Common mistakes

```quarry-counter
- wrong: In the Norton equivalent the resistor goes in series with the current source.
  why: In series, the source would push I_{N} through any load, whatever its size, and the open terminals would have no steady voltage.
  right: The resistor goes in parallel, so that I_{N} · R_{Th} = V_{Th} appears at the open terminals.
- wrong: With nothing connected, the Thevenin equivalent wastes no power, so neither does the real circuit.
  why: The equivalent copies what happens at the terminals. It says nothing about the heat inside the box.
  right: In the worked example, 19.2 V drives 1.2 mA through 4 kΩ and 12 kΩ with no load, which is 23.04 mW of heat.
```

## Tips

- Open for the voltage, short for the current, and their ratio for the resistance.
- If a load equal to R_{Th} is connected, the voltage falls to half of V_{Th}. On a bench, that finds the R_{Th} of a weak signal source.
- Finding all three of V_{Th}, I_{N} and R_{Th} by separate routes is a check, since V_{Th} = I_{N} · R_{Th}.
- A box with R_{Th} = 0 is a pure voltage source. It has no Norton form, because [[V_{Th}|R_{Th}]] would divide by 0. A pure current source has no Thevenin form, because its open terminals have no definite voltage.

## Reminders

```quarry-remind
- skill: Superposition
  text: 'One pass for each independent source, the others off: wire for a voltage source, gap for a current source. Then add.'
- skill: Voltage divider
  text: V_{2} = V_{s} · [[R_{2}|R_{1} + R_{2}]]. Here V_{s} is V_{Th}, R_{1} is R_{Th} and R_{2} is the load.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/dc-circuit-analysis/superposition-thevenin-and-norton/ladder/rung-1-swap-the-form
  title: 'Rung 1: swap the form'
  q: Turn 7.5 V in series with 2.5 kΩ into its Norton equivalent.
  steps:
  - do: I_{N} = [[7.5|2.5]] = 3 mA.
    because: A wire across the terminals would carry V_{Th} divided by R_{Th}.
  - do: The resistor stays 2.5 kΩ and goes in parallel with the current source.
    because: With nothing connected, the 3 mA must pass through it to make the open voltage.
  a: "3 mA in parallel with 2.5 kΩ"
  check: 'Open terminals: 3 mA · 2.5 kΩ = 7.5 V, the same as before.'
- id: electrical-engineering/dc-circuit-analysis/superposition-thevenin-and-norton/ladder/rung-2-from-two-readings
  title: 'Rung 2: from two readings'
  q: The output of a sensor acts as a linear circuit. It reads 2.4 V with nothing connected and 1.8 V with a 9 kΩ resistor across it. Find its Thevenin equivalent.
  steps:
  - do: V_{Th} = 2.4 V.
    because: It is the reading with nothing connected.
  - do: With the resistor on, I = [[1.8|9]] = 0.2 mA.
    because: Ohm's law for the resistor you added.
  - do: R_{Th} = [[2.4 − 1.8|0.2]] = 3 kΩ.
    because: The 0.6 V that went missing was dropped across R_{Th} by that current.
  a: "2.4 V in series with 3 kΩ"
  check: "2.4 · [[9|3 + 9]] = 1.8 V, as measured."
- id: electrical-engineering/dc-circuit-analysis/superposition-thevenin-and-norton/ladder/rung-3-two-sources-inside
  title: 'Rung 3: two sources inside'
  q: A 16 V supply feeds terminal a through 5 kΩ, a current source pushes 2 mA into a, and 20 kΩ runs from a to b, which is ground. Find V_{Th} by superposition, then R_{Th} and I_{N}.
  steps:
  - do: "16 V alone: 16 · [[20|25]] = 12.8 V. The current source alone: 2 · [[5 · 20|25]] = 2 · 4 = 8 V. So V_{Th} = 20.8 V."
    because: One pass for each independent source, then add.
  - do: R_{Th} = [[5 · 20|25]] = 4 kΩ.
    because: 'Both sources off: the supply is a wire and the current source a gap, so the two resistors are in parallel.'
  - do: I_{N} = [[20.8|4]] = 5.2 mA.
    because: The Norton current is V_{Th} divided by R_{Th}.
  a: V_{Th} = 20.8 V, R_{Th} = 4 kΩ and I_{N} = 5.2 mA
  check: Work out the short circuit directly. With a wire from a to b, the supply sends [[16|5]] = 3.2 mA and the current source 2 mA, and the 20 kΩ carries nothing. 3.2 + 2 = 5.2 mA. Open, the 20 kΩ takes [[20.8|20]] = 1.04 mA, and [[16 − 20.8|5]] + 2 = 1.04 mA comes in.
- id: electrical-engineering/dc-circuit-analysis/superposition-thevenin-and-norton/ladder/rung-4-a-dependent-source-inside
  title: 'Rung 4: a dependent source inside'
  q: A 16.5 V supply feeds terminal a through 3 kΩ, which carries I_{x} toward a. A dependent source pushes 2I_{x} into a, and 4.5 kΩ runs from a to b, which is ground. The open voltage is 13.5 V, as found in the lesson on dependent sources. Find I_{N} and R_{Th}.
  steps:
  - do: With a wire from a to b, a is at 0 V, so I_{x} = [[16.5|3]] = 5.5 mA.
    because: The controlling current changes when the terminals are shorted, so it is worked out afresh.
  - do: I_{N} = I_{x} + 2I_{x} = 16.5 mA.
    because: The 4.5 kΩ has 0 V across it and carries nothing, so all the current takes the wire.
  - do: R_{Th} = [[13.5 V|16.5 mA]] = [[9|11]] kΩ, about 818 Ω.
    because: With a dependent source, divide the open voltage by the short-circuit current.
  a: I_{N} = 16.5 mA and R_{Th} = [[9|11]] kΩ, about 818 Ω
  check: In the lesson on superposition, 2.2 mA pushed into this node with the supply off raised it by 1.8 V, and [[1.8|2.2]] = [[9|11]] kΩ.
- id: electrical-engineering/dc-circuit-analysis/superposition-thevenin-and-norton/ladder/rung-5-no-independent-source-at-all
  title: 'Rung 5: no independent source at all'
  q: Between terminal a and ground there is a 6 kΩ resistor and a dependent current source that pushes 0.1V mA into a, where V is the voltage at a in volts. Find the Thevenin equivalent.
  steps:
  - do: V_{Th} = 0.
    because: Nothing sets the circuit going. With nothing connected, [[V|6]] = 0.1V holds only for V = 0.
  - do: 'Push a test current of 1 mA into a: [[V|6]] = 0.1V + 1.'
    because: What leaves through the resistor equals what the two sources push in.
  - do: 'Multiply by 30: 5V = 3V + 30, so V = 15 V and R_{Th} = [[15 V|1 mA]] = 15 kΩ.'
    because: R_{Th} is the test voltage divided by the test current.
  a: V_{Th} = 0 and R_{Th} = 15 kΩ
  check: At 15 V the resistor takes 2.5 mA, the dependent source gives 1.5 mA and the test source gives 1 mA. The resistance seen is larger than 6 kΩ, because the dependent source helps to hold the voltage up.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/dc-circuit-analysis/superposition-thevenin-and-norton/flash/what-is-v-th-and-how
  q: What is V_{Th}, and how is it measured?
  a: The voltage between the two terminals with nothing connected to them.
- id: electrical-engineering/dc-circuit-analysis/superposition-thevenin-and-norton/flash/a-box-has-v-th-10
  q: A linear sensor acts at its two wires like 1.35 V in series with 450 Ω. Draw it with a current source instead. How large is the source, and where does the resistor go?
  a: A 3 mA source with the 450 Ω in parallel, because [[1.35 V|450 Ω]] = 3 mA.
- id: electrical-engineering/dc-circuit-analysis/superposition-thevenin-and-norton/flash/how-do-you-find-r-th-when
  q: How do you find R_{Th} when the circuit holds a dependent source and an independent one?
  a: Turn off the independent source, push in a test current and divide the voltage by it. Or divide V_{Th} by the short-circuit current, when that is not 0.
```
