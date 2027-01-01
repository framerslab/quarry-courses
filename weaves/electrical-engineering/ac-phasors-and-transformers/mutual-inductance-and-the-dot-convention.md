---
id: a1ade1c7-2c08-5121-8fc6-1160c9442bbe
slug: mutual-inductance-and-the-dot-convention
title: Mutual inductance and the dot convention
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/ac-phasors-and-transformers/mutual-inductance-and-the-dot-convention
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Mutual inductance and the dot convention

## In plain words

A changing current in one coil puts a voltage on a second coil beside it, although no wire joins the two. Part of the first coil's magnetic field passes through the second and, when it changes, drives a voltage there. This effect is **mutual inductance**, M, in henries, and it is the same in both directions. The **coupling coefficient** k says how closely the coils are linked, from 0, where neither puts a voltage on the other, to 1, where they share all of their field. Which end of the second coil is positive depends on how the coils are wound, which a circuit drawing cannot show. So the drawing puts a dot at one end of each. When a current into one dot grows, the voltage it puts on the other coil has its + at the dotted end. That agreement is the **dot convention**.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Coil 1
  - Coil 2
  - Sign
  rows:
  - - dotted
    - dotted
    - +M
  - - plain
    - plain
    - +M
  - - dotted
    - plain
    - −M
  - - plain
    - dotted
    - −M
  focus:
  - 1
  - 2
caption: The end that each coil's current enters, dotted or plain, decides the sign of M. Two of a kind give +M.
```

![Values compared in marked rows](./assets/diagrams/mutual-inductance-and-the-dot-convention-picture-1.svg)

## Why it works

Faraday's law says that the size of a coil's voltage is its number of turns times the rate of change of the **flux** through each turn, the amount of magnetic field that passes through. The other coil's part of that flux is in proportion to the other coil's current, and M holds the proportion. Two facts about M follow from energy. The stored energy cannot depend on which current is built up first, so M is the same in both directions. And the stored energy can never be negative, whatever the two currents are, which holds only if M ≤ √{L_{1}L_{2}}.

## The rule

The coils keep their shape and their place, and the magnetic field grows in step with the currents, so that L_{1}, L_{2} and M are fixed numbers. With each current entering its coil's dotted end and each voltage marked + at that end, v_{1} = L_{1}[[di_{1}|dt]] + M[[di_{2}|dt]] and v_{2} = M[[di_{1}|dt]] + L_{2}[[di_{2}|dt]]. If one coil has its current and its + at the plain end instead, both M terms change sign. In every case M = k√{L_{1}L_{2}} with 0 ≤ k ≤ 1. The stored energy is [[1|2]]L_{1}i_{1}² + [[1|2]]L_{2}i_{2}² ± Mi_{1}i_{2}, with the same sign as M in the voltages. In sinusoidal steady state, with phasors, [[d|dt]] becomes jω, so the shared terms are jωMI_{2} and jωMI_{1}, with the same sign as M.

## How to do it

1. Draw an arrow for each current, and mark each coil's voltage + at the end where its current enters.
2. Compare the two ends. Both dotted or both plain: M is added. One of each: M is subtracted.
3. Write each coil's voltage as its own term, L times the slope of its own current, plus or minus M times the slope of the other current.
4. For two coils in series, use L_{1} + L_{2} + 2M or L_{1} + L_{2} − 2M.
5. Check that M is no larger than √{L_{1}L_{2}}.

## Worked example

```quarry-example
id: electrical-engineering/ac-phasors-and-transformers/mutual-inductance-and-the-dot-convention/example
title: The voltage on a coil that carries no current
q: Coils of 20 mH and 45 mH sit side by side with a coupling coefficient of 0.5. Nothing is connected to the 45 mH coil. The current into the dotted end of the 20 mH coil rises steadily from 0 to 0.8 A in 4 ms. Find M and both voltages during the rise.
steps:
- do: M = k√{L_{1}L_{2}} = 0.5√{20 · 45} = 0.5 · 30 = 15 mH.
  because: √{900} = 30, and both inductances are in millihenries, so M is too.
- do: The current grows at 0.8 ÷ 0.004 = 200 A/s.
  because: A steady rise has the same slope all the way.
- do: v_{1} = L_{1}[[di_{1}|dt]] = 0.020 · 200 = 4 V, positive at the dot.
  because: No current flows in coil 2, so coil 1 has only its own term.
- do: v_{2} = M[[di_{1}|dt]] = 0.015 · 200 = 3 V, positive at the dot.
  because: The current enters a dot and grows, so the other dotted end is positive. Coil 2's own term is 0.
a: M = 15 mH, v_{1} = 4 V and v_{2} = 3 V, each positive at the dotted end
check: 'Both voltages come from the same slope, so v_{2} ÷ v_{1} must equal M ÷ L_{1}: 3 ÷ 4 = 0.75 and 15 ÷ 20 = 0.75. And 4 V held for 4 ms is 0.016 V·s, which is 0.020 H · 0.8 A.'
```

## The trap

Writing +M because the formula has a plus sign. The plus belongs to one choice of arrows, both into dotted ends or both into plain ends. Look at the two ends first and pick the sign before you put in any number.

## Other ways to see it

```quarry-ways
- label: As one coil seen from outside
  text: 'Join two coils in series, so that one current i runs through both. If it enters both dots, the fields help each other and the pair acts like a single coil of L_{1} + L_{2} + 2M. Turn one coil around and the fields fight: L_{1} + L_{2} − 2M. The 2 is there because each coil puts a voltage on the other.'
  visual:
    kind: note
    params:
      lines:
      - L_{1} = 5 mH, L_{2} = 7 mH, M = 2 mH
      - 'Helping: 5 + 7 + 2 · 2 = 16 mH'
      - 'Fighting: 5 + 7 − 2 · 2 = 8 mH'
    caption: 'The same two coils in series: turning one around changes 16 mH into 8 mH.'
- label: As a choice of arrows
  text: 'Redraw an arrow and no coil notices. Say that M = 2 mH, both arrows enter dots, and i_{2} grows by 100 A each second. Then coil 1 gets +0.002 · 100 = 0.2 V from it. Now turn the arrow of i_{2} around. Along its new arrow the same current falls by 100 A each second, and M counts as minus: −0.002 · (−100) = 0.2 V again. The sign of M goes with the arrows you drew, and the voltage stays what it was.'
- label: With small numbers
  text: Let M = 2 mH. A current into the dot of coil 1 that grows by 500 A each second puts 0.002 · 500 = 1 V on coil 2, dotted end positive. Hold the current steady at any value and the 1 V disappears. Let it fall at the same rate and the 1 V comes back with its ends swapped.
```

## Common mistakes

```quarry-counter
- wrong: A steady 3 A in one coil keeps a steady voltage on its neighbor.
  why: The voltage is M times the slope of the current, and a steady current has a slope of 0.
  right: The voltage it adds on its neighbor is 0 V. It adds one only while it is changing.
- wrong: Coils of 4 mH and 9 mH can be wound so that M = 7 mH.
  why: M is at most √{4 · 9} = 6 mH. With 7 mH some pair of currents would store less than no energy.
  right: Any M from 0 to 6 mH is possible, which is k from 0 to 1.
```

## Tips

- Into the dot and growing: plus at the other dot.
- Moving both dots changes nothing. Moving one dot changes the sign of every M.
- Two coils in series share 2M, not M, because each acts on the other.

## Reminders

```quarry-remind
- skill: Capacitors and inductors
  text: A coil's own voltage is v = L[[di|dt]], and it stores [[1|2]]Li². A second coil nearby adds an M term to each.
- skill: Impedance and AC steady state
  text: In sinusoidal steady state, with phasors, [[d|dt]] becomes jω, so L[[di|dt]] becomes jωLI. M[[di|dt]] becomes jωMI in the same way.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/ac-phasors-and-transformers/mutual-inductance-and-the-dot-convention/ladder/rung-1-how-tightly-coupled
  title: 'Rung 1: how tightly coupled'
  q: Coils of 8 mH and 50 mH have a mutual inductance of 9 mH. Find the coupling coefficient.
  steps:
  - do: The largest M these coils could have is √{8 · 50} = √{400} = 20 mH.
    because: At k = 1, M = √{L_{1}L_{2}}.
  - do: k = 9 ÷ 20 = 0.45.
    because: k is the share of that largest value which is reached.
  a: k = 0.45
  check: "0.45 · 20 = 9 mH."
- id: electrical-engineering/ac-phasors-and-transformers/mutual-inductance-and-the-dot-convention/ladder/rung-2-into-the-plain-end
  title: 'Rung 2: into the plain end'
  q: Two coils have M = 6 mH, and coil 2 is not connected to anything. The current into the plain end of coil 1, the one without a dot, grows at 300 A/s. Find the size of the voltage on coil 2 and say which end is positive.
  steps:
  - do: 'The size is M times the slope: 0.006 · 300 = 1.8 V.'
    because: Coil 2 carries no current, so the shared term is the only one.
  - do: The plain end of coil 2 is positive.
    because: Growing current into the plain end is growing current out of the dot, the opposite of the dot convention's case, so the signs swap.
  a: "1.8 V, positive at the plain end of coil 2"
  check: Call the current into the dot i_{1}. It has the slope −300 A/s, so the dotted end is at 0.006 · (−300) = −1.8 V compared with the plain end.
- id: electrical-engineering/ac-phasors-and-transformers/mutual-inductance-and-the-dot-convention/ladder/rung-3-m-from-two-measurements
  title: 'Rung 3: M from two measurements'
  q: Two coils in series measure 56 mH together. With one of them turned around they measure 24 mH. One coil alone measures 10 mH. Find M, the other coil's inductance and k.
  steps:
  - do: 'Subtract: (L_{1} + L_{2} + 2M) − (L_{1} + L_{2} − 2M) = 4M = 56 − 24 = 32, so M = 8 mH.'
    because: The larger reading is the pair that helps. Subtracting removes both inductances.
  - do: 'Add: 2(L_{1} + L_{2}) = 80, so L_{1} + L_{2} = 40 mH, and the other coil has 40 − 10 = 30 mH.'
    because: Adding removes M.
  - do: k = [[8|√{10 · 30}]] = [[8|√{300}]] ≈ 0.462.
    because: k = M ÷ √{L_{1}L_{2}}.
  a: M = 8 mH, the other coil is 30 mH, k ≈ 0.462
  check: "10 + 30 + 16 = 56 mH and 10 + 30 − 16 = 24 mH. And 0.462√{300} ≈ 8."
- id: electrical-engineering/ac-phasors-and-transformers/mutual-inductance-and-the-dot-convention/ladder/rung-4-energy-with-one-current-reversed
  title: 'Rung 4: energy with one current reversed'
  q: Coils of 40 mH and 10 mH have M = 12 mH. At one moment 1.5 A enters the dot of the first coil and 2 A leaves the dot of the second. How much energy is stored?
  steps:
  - do: 'Each coil''s own energy: [[1|2]] · 40 · 1.5² = 45 mJ and [[1|2]] · 10 · 2² = 20 mJ.'
    because: Millihenries times amperes squared give millijoules.
  - do: The shared energy is −Mi_{1}i_{2} = −12 · 1.5 · 2 = −36 mJ.
    because: One current enters a dot and the other leaves one, so the fields fight and the sign is minus.
  - do: The total is 45 + 20 − 36 = 29 mJ.
    because: Add the three terms.
  a: "29 mJ"
  check: Build it up in two moves. Raising the first current alone stores 45 mJ. Holding it at 1.5 A while the second rises to 2 A out of its dot puts −12 mH times the second current's slope on coil 1, which returns 1.5 · 12 · 2 = 36 mJ to the first source, while the second source adds 20 mJ. That is 45 − 36 + 20 = 29 mJ.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/ac-phasors-and-transformers/mutual-inductance-and-the-dot-convention/flash/what-does-the-dot-convention-say
  q: What does the dot convention say?
  a: When a current into one coil's dot grows, the voltage it puts on the other coil has its + at the dotted end.
- id: electrical-engineering/ac-phasors-and-transformers/mutual-inductance-and-the-dot-convention/flash/the-largest-m-for-coils-of
  q: The largest M for coils of 2 mH and 18 mH?
  a: "6 mH, because √{2 · 18} = 6."
- id: electrical-engineering/ac-phasors-and-transformers/mutual-inductance-and-the-dot-convention/flash/two-coupled-coils-in-series-fields
  q: Two coupled coils in series, fields helping. The total inductance?
  a: L_{1} + L_{2} + 2M.
- id: electrical-engineering/ac-phasors-and-transformers/mutual-inductance-and-the-dot-convention/flash/when-is-the-shared-energy-negative
  q: When is the shared energy negative?
  a: 'When one current enters a dotted end and the other enters a plain end: the fields fight.'
```
