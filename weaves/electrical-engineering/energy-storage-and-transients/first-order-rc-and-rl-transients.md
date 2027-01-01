---
id: "7bd99606-3174-5a6a-b4df-14375a91c071"
slug: first-order-rc-and-rl-transients
title: First-order RC and RL transients
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/energy-storage-and-transients/first-order-rc-and-rl-transients
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# First-order RC and RL transients

## In plain words

A hot cup of tea cools fast at first and slowly near the end, because the gap between its temperature and the room's drives the cooling. A circuit with one capacitor or one inductor, and otherwise only resistors and constant sources, settles the same way, as long as that part sees a resistance to settle through. It is called a **first-order circuit**. After a switch moves, its capacitor voltage or inductor current heads for a new final value, and the passing change is called a **transient**. The gap left to close shrinks by the same fraction in every equal stretch of time. The stretch in which it shrinks to about 37% of its size is the **time constant**, written τ (the Greek letter tau). After one τ about 63% of the change is done. After five, more than 99% is.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Charging to 8 V, τ = 3 s
    data:
      values:
      - t: 0
        v: 0
      - t: 0.5
        v: 1.23
      - t: 1
        v: 2.27
      - t: 1.5
        v: 3.15
      - t: 2
        v: 3.89
      - t: 2.5
        v: 4.52
      - t: 3
        v: 5.06
      - t: 4
        v: 5.89
      - t: 5
        v: 6.49
      - t: 6
        v: 6.92
      - t: 7.5
        v: 7.34
      - t: 9
        v: 7.6
      - t: 11
        v: 7.8
      - t: 13
        v: 7.9
      - t: 15
        v: 7.95
    encoding:
      x:
        field: t
        type: quantitative
        title: time (s)
      "y":
        field: v
        type: quantitative
        title: volts
        scale:
          domain:
          - 0
          - 10
    layer:
    - mark: line
    - mark: point
      data:
        values:
        - t: 3
          v: 5.06
        - t: 6
          v: 6.92
        - t: 9
          v: 7.6
        - t: 15
          v: 7.95
    - mark: text
      data:
        values:
        - t: 3
          v: 5.06
          label: "63%"
        - t: 6
          v: 6.92
          label: "86%"
        - t: 9
          v: 7.6
          label: "95%"
        - t: 15
          v: 7.95
          label: "99%"
      encoding:
        text:
          field: label
caption: The capacitor of the worked example, volts against seconds. The dots mark one, two, three and five time constants, with the part of the change done by then.
```

![Charging to 8 V, τ = 3 s. volts by time (s). From 0 at 0 up to 7.95 at 15. 5.06 at 3, 6.92 at 6, 7.6 at 9 and 7.95 at 15. Marked: 63%, 86%, 95% and 99%.](./assets/diagrams/first-order-rc-and-rl-transients-picture-1.svg)

## Why it works

In a loop of supply V, resistor and capacitor, the resistor has what the capacitor lacks: V − v = Ri. With i = C [[dv|dt]] that reads RC [[dv|dt]] = V − v. The right side is the gap left, so the gap shrinks at a rate equal to itself divided by RC. The function whose rate of change is −[[1|RC]] times itself is e^{−t/RC}, so the gap is its starting size times that. For an inductor the gap is in the current, and [[L|R]] takes the place of RC. With several resistors, Thevenin's theorem turns them all into one, R_{th}.

## The rule

With constant sources and a finite R_{th} above 0, for t > 0: x(t) = x(∞) + [x(0⁺) − x(∞)] e^{−t/τ}, with τ = R_{th}C for a capacitor and τ = [[L|R_{th}]] for an inductor. Here x is the capacitor's voltage or the inductor's current, and R_{th} is the Thevenin resistance at that part's two terminals with the switch in its new position. The formula also gives any other voltage or current in the circuit, if you use that quantity's own values at 0⁺ and long after.

## How to do it

1. Start: find v_{C} or i_{L} the instant before the switch moves, and carry it across to 0⁺.
2. End: find its DC steady-state value in the new circuit.
3. Pace: take the capacitor or inductor out, set the independent sources to zero, and find R_{th} between the two open terminals. Then τ = R_{th}C or τ = [[L|R_{th}]].
4. Put the three numbers into the formula. Check that t = 0 gives the start, and that a very large t gives the end.
5. For the time to reach a given value, get the exponential alone on one side, then take the natural logarithm.

## Worked example

```quarry-example
id: electrical-engineering/energy-storage-and-transients/first-order-rc-and-rl-transients/example
title: Charging through one resistor
q: An empty 150 μF capacitor and a 20 kΩ resistor are joined in series to an 8 V supply at t = 0. Find τ, the capacitor's voltage v(t), the voltage and the current after 3 s, and the time at which v reaches 6 V.
steps:
- do: 'Start: v(0⁺) = 0 V. End: v(∞) = 8 V.'
  because: The capacitor was empty and cannot jump. Long after, no current flows, so the resistor drops nothing.
- do: τ = RC = (20 × 10³ Ω)(150 × 10⁻⁶ F) = 3 s.
  because: With the supply set to zero, the capacitor sees only the 20 kΩ.
- do: v(t) = 8 + (0 − 8)e^{−t/3} = 8(1 − e^{−t/3}) V, with t in seconds.
  because: The three numbers go into the formula.
- do: 'At t = 3 s: v = 8(1 − e^{−1}) ≈ 8(0.632) ≈ 5.06 V, and i = [[8 V − 5.06 V|20 kΩ]] ≈ 0.147 mA.'
  because: The resistor has the gap across it, and Ohm's law gives the current.
- do: 'For 6 V: 8(1 − e^{−t/3}) = 6 gives e^{−t/3} = [[1|4]], so t = 3 ln 4 ≈ 4.16 s.'
  because: Get the exponential alone, then take the logarithm of both sides.
a: |-
  τ = 3 s
  v(t) = 8(1 − e^{−t/3}) V
  5.06 V and 0.147 mA at 3 s
  6 V at about 4.16 s
check: The gap must go from 8 V to 2 V, which is two halvings. Each halving takes τ ln 2 ≈ 2.08 s, and two of them take 4.16 s. At 3 s the resistor has 0.147 mA × 20 kΩ ≈ 2.94 V, and 2.94 + 5.06 = 8 V.
```

## The trap

Putting the wrong resistance into τ. Use the resistance that the capacitor or inductor sees with the switch in its new position, not one resistor picked by eye and not the resistance of the old circuit. One capacitor can charge with one τ and empty with another.

## Other ways to see it

```quarry-ways
- label: As a shrinking gap
  text: Watch what is left to do, not what has been done. Each time constant multiplies the gap by e^{−1}, about 0.368. Start with a gap of 100% and read along the row.
  visual:
    kind: fntable
    params:
      in: t
      out: gap
      x:
      - "0"
      - "1τ"
      - "2τ"
      - "3τ"
      - "4τ"
      - "5τ"
      "y":
      - "100%"
      - "36.8%"
      - "13.5%"
      - "5.0%"
      - "1.8%"
      - "0.7%"
    caption: The gap left after each time constant, rounded.
- label: As three numbers
  text: 'Every answer in this lesson is built from three numbers: where the quantity starts, where it ends, and its time constant. Find the three, put them into one formula, and you are done.'
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Start
        - x(0⁺)
      - - End
        - x(∞)
      - - Pace
        - τ = RC or L/R
      - - Answer
        - x(t)
    caption: Start, end and pace fix the whole curve.
- label: As a line that bends
  text: Draw a straight line that leaves the start of the curve with the curve's own slope. It meets the final value at exactly t = τ. The real curve bends away from that line, because the push behind it fades as the gap closes.
```

## Common mistakes

```quarry-counter
- wrong: One time constant does 63%, so two do 126%.
  why: The second time constant does 63% of the gap that is left, not of the whole change.
  right: After 2τ the gap is 0.368² ≈ 0.135 of its first size, so about 86.5% is done.
- wrong: A larger resistor slows an RL circuit, as it slows an RC circuit.
  why: τ = RC grows with R, and τ = [[L|R]] shrinks with R.
  right: With 90 mH, 45 Ω gives 2 ms and 90 Ω gives 1 ms.
```

## Tips

- Half of any gap closes in τ ln 2 ≈ 0.693τ. Halving in your head is a quick check on a time.
- For most purposes a first-order circuit has settled after 5τ, with 0.7% left to go.
- Give a coil's current a path before you open its switch. With no path the voltage can climb high enough to arc across the switch or break a part. With a DC supply the usual path is a diode across the coil, its banded end on the supply's + side, so that it blocks while the supply is on. The unit on analog electronics shows how it works.

## Reminders

```quarry-remind
- skill: Capacitors and inductors
  text: A capacitor's voltage and an inductor's current cannot jump, and with nothing changing i_{C} = 0 and v_{L} = 0. That gives you the start and the end.
- skill: Superposition, Thevenin, and Norton
  text: To find R_{th}, take the capacitor or inductor out, replace each independent voltage source by a wire and each independent current source by a gap, and find the resistance seen from the two open terminals.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/energy-storage-and-transients/first-order-rc-and-rl-transients/ladder/rung-1-emptying-a-capacitor
  title: 'Rung 1: emptying a capacitor'
  q: A 10 μF capacitor at 5 V is joined across a 100 kΩ resistor at t = 0. Find its voltage after 2 s.
  steps:
  - do: τ = (100 × 10³ Ω)(10 × 10⁻⁶ F) = 1 s.
    because: One resistor and one capacitor.
  - do: Start 5 V, end 0 V, so v(t) = 5e^{−t} V.
    because: With no supply the final value is 0, and the formula keeps only the shrinking gap.
  - do: v(2) = 5e^{−2} ≈ 5(0.135) ≈ 0.68 V.
    because: "2 s is two time constants."
  a: About 0.68 V
  check: 'Two steps of 0.368: 5 × 0.368 = 1.84, and 1.84 × 0.368 ≈ 0.68.'
- id: electrical-engineering/energy-storage-and-transients/first-order-rc-and-rl-transients/ladder/rung-2-a-coil-switched-on
  title: 'Rung 2: a coil switched on'
  q: A 9 V supply is switched onto a 45 Ω resistor and a 90 mH inductor in series, with no current at the start. Find the current i(t), and its value after 2 ms.
  steps:
  - do: τ = [[L|R]] = [[0.090 H|45 Ω]] = 0.002 s = 2 ms.
    because: For an inductor the resistance goes underneath.
  - do: Start 0 A, end [[9 V|45 Ω]] = 0.2 A.
    because: The current cannot jump, and long after the inductor acts as a wire.
  - do: i(t) = 0.2(1 − e^{−t/2}) A, with t in milliseconds.
    because: The three numbers go into the formula.
  - do: 'i at 2 ms: 0.2(1 − e^{−1}) ≈ 0.126 A.'
    because: One time constant does 63.2% of the change.
  a: |-
    i(t) = 0.2(1 − e^{−t/2}) A, t in ms
    About 0.126 A at 2 ms
  check: At t = 0 the slope is 0.2 A ÷ 2 ms = 100 A/s, and the inductor then has 0.090 H × 100 A/s = 9 V, the whole supply, as it must with no current in the resistor. At 2 ms the resistor has 0.126 A × 45 Ω ≈ 5.7 V, about 63% of the 9 V.
- id: electrical-engineering/energy-storage-and-transients/first-order-rc-and-rl-transients/ladder/rung-3-a-start-that-is-not-zero
  title: 'Rung 3: a start that is not zero'
  q: A 40 μF capacitor at 4 V is switched onto a 12 V supply through 5 kΩ, + end to + end. When does it reach 10 V?
  steps:
  - do: τ = (5 × 10³ Ω)(40 × 10⁻⁶ F) = 0.2 s.
    because: One resistor and one capacitor.
  - do: Start 4 V, end 12 V, so v(t) = 12 + (4 − 12)e^{−t/0.2} = 12 − 8e^{−5t} V.
    because: The gap at the start is 8 V, not 12 V.
  - do: "12 − 8e^{−5t} = 10 gives e^{−5t} = [[2|8]] = [[1|4]]."
    because: Get the exponential alone.
  - do: "5t = ln 4, so t = 0.2 ln 4 ≈ 0.277 s."
    because: Take the logarithm, then divide by 5.
  a: About 0.277 s
  check: At 0.277 s, 5t = 1.385 and e^{−1.385} ≈ 0.250, and 12 − 8(0.25) = 10 V.
- id: electrical-engineering/energy-storage-and-transients/first-order-rc-and-rl-transients/ladder/rung-4-two-resistors-two-time-constants
  title: 'Rung 4: two resistors, two time constants'
  q: A 9 V supply feeds a node through a switch and 2 kΩ. From the node to ground run 4 kΩ and an empty 20 μF capacitor. The switch closes at t = 0. Find the capacitor's voltage after 40 ms. Then compare τ with its value after the switch opens again.
  steps:
  - do: 'Closed: V_{th} = 9 · [[4|2 + 4]] = 6 V.'
    because: With the capacitor taken out, the two resistors form a divider.
  - do: R_{th} = [[2 · 4|2 + 4]] = [[4|3]] kΩ.
    because: With the supply set to zero, both resistors run from the node to ground, side by side.
  - do: τ = ([[4|3]] × 10³ Ω)(20 × 10⁻⁶ F) = [[80|3]] ms ≈ 26.7 ms.
    because: τ = R_{th}C.
  - do: "40 ms is 1.5 time constants, so v = 6(1 − e^{−1.5}) ≈ 6(0.777) ≈ 4.66 V."
    because: Start 0 V, end 6 V.
  - do: 'Open: the capacitor sees only the 4 kΩ, so τ = (4 × 10³)(20 × 10⁻⁶) = 80 ms.'
    because: No current can return through the open switch.
  a: |-
    About 4.66 V
    τ is 26.7 ms closed and 80 ms open
  check: "80 ÷ 26.7 ≈ 3, and 4 kΩ ÷ [[4|3]] kΩ = 3. At 40 ms the gap is 6 − 4.66 = 1.34 V, which is 0.223 of 6 V, and ln 0.223 ≈ −1.5."
- id: electrical-engineering/energy-storage-and-transients/first-order-rc-and-rl-transients/ladder/rung-5-a-coil-whose-supply-is-cut
  title: 'Rung 5: a coil whose supply is cut'
  q: Work this one on paper only. A coil of 0.24 H with a resistance of 120 Ω carries a steady 0.1 A from a 12 V supply. A switch cuts the supply off, and the only path left for the current is a resistor R across the coil. Find the voltage across R at the first instant, and τ, for R = 10 kΩ and for R = 30 Ω.
  steps:
  - do: At 0⁺ the coil still carries 0.1 A, and all of it goes through R.
    because: An inductor's current does not jump, whatever R is.
  - do: 'R = 10 kΩ: 0.1 A × 10,000 Ω = 1,000 V. R = 30 Ω: 0.1 A × 30 Ω = 3 V.'
    because: Ohm's law for R.
  - do: τ = [[0.24|10,120]] ≈ 23.7 μs for 10 kΩ, and τ = [[0.24|150]] = 1.6 ms for 30 Ω.
    because: The current goes around one loop, so the coil's 120 Ω adds to R.
  a: "10 kΩ: 1,000 V, τ ≈ 23.7 μs\n30 Ω: 3 V, τ = 1.6 ms"
  check: 'Both voltages stand for the same current: [[1,000|10,000]] = [[3|30]] = 0.1 A. And τ times the whole resistance gives the inductance back: 23.7 μs × 10,120 Ω ≈ 0.24 H and 1.6 ms × 150 Ω = 0.24 H.'
```

## Flash cards

```quarry-flash
- id: electrical-engineering/energy-storage-and-transients/first-order-rc-and-rl-transients/flash/write-the-formula-for-every-first-order
  q: Write the formula for a first-order transient with constant sources and a finite R_{th} above 0.
  a: x(t) = x(∞) + [x(0⁺) − x(∞)] e^{−t/τ}.
- id: electrical-engineering/energy-storage-and-transients/first-order-rc-and-rl-transients/flash/the-time-constant-with-a-capacitor
  q: The time constant with a capacitor, and with an inductor?
  a: τ = R_{th}C with a capacitor, and τ = [[L|R_{th}]] with an inductor.
- id: electrical-engineering/energy-storage-and-transients/first-order-rc-and-rl-transients/flash/how-long-does-half-of-the
  q: How long does half of the change take?
  a: τ ln 2, about 0.693τ.
```
