---
id: "9b9cb8ae-ed0d-570a-920d-9a4bf76f1967"
slug: inductors-and-rl-lc-circuits
title: Inductors, RL, and LC circuits
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/induction-and-ac-circuits/inductors-and-rl-lc-circuits
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Inductors, RL, and LC circuits

## In plain words

Pull a loaded boat across still water with a steady pull. It gathers speed, until the drag of the water matches your pull. Let go, and it glides on for a while. A coil lets its current change only little by little, in the same way. With a battery and a resistor, the current climbs along a curve to the value the resistor allows. Put a plain wire in the battery's place, and it dies down along a curve. Now join the coil to a charged capacitor and leave the resistor out. The capacitor empties through the coil, but the current does not stop there. It runs on and charges the capacitor the other way around, then swings back, again and again, like a weight on a spring.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Current in the coil of a door lock
    data:
      values:
      - t: 0
        i: 0
      - t: 2.5
        i: 0.077
      - t: 5
        i: 0.142
      - t: 7.5
        i: 0.197
      - t: 10
        i: 0.243
      - t: 12.5
        i: 0.283
      - t: 15
        i: 0.316
      - t: 17.5
        i: 0.344
      - t: 20
        i: 0.368
      - t: 22.5
        i: 0.388
      - t: 25
        i: 0.406
      - t: 27.5
        i: 0.42
      - t: 30
        i: 0.432
      - t: 32.5
        i: 0.443
      - t: 35
        i: 0.452
      - t: 37.5
        i: 0.459
      - t: 40
        i: 0.465
      - t: 42.5
        i: 0.471
      - t: 45
        i: 0.475
      - t: 47.5
        i: 0.479
      - t: 50
        i: 0.482
      - t: 52.5
        i: 0.485
      - t: 55
        i: 0.487
      - t: 57.5
        i: 0.489
      - t: 60
        i: 0.491
      - t: 62.5
        i: 0.492
      - t: 65
        i: 0.493
      - t: 67.5
        i: 0.494
      - t: 70
        i: 0.495
      - t: 72.5
        i: 0.496
      - t: 75
        i: 0.497
    layer:
    - mark: line
      encoding:
        x:
          field: t
          type: quantitative
          title: Time (ms)
        "y":
          field: i
          type: quantitative
          title: Current (A)
          scale:
            domain:
            - 0
            - 0.6
    - mark:
        type: line
        strokeDash:
        - 6
        - 4
      data:
        values:
        - t: 0
          i: 0.5
        - t: 75
          i: 0.5
      encoding:
        x:
          field: t
          type: quantitative
        "y":
          field: i
          type: quantitative
    - mark:
        type: point
        filled: true
        size: 120
      data:
        values:
        - t: 13.7
          i: 0.3
      encoding:
        x:
          field: t
          type: quantitative
        "y":
          field: i
          type: quantitative
caption: The worked example below. The current starts at 0 and climbs toward the dashed line, 0.50 A. At the dot, after 13.7 ms, it is 0.30 A and the bolt moves.
```

![Current in the coil of a door lock. Current (A) by Time (ms). Solid line: from 0 at 0 up to 0.497 at 75. Dashed line: 0.5 at 0 and 0.5 at 75. 0.3 at 13.7.](./assets/diagrams/inductors-and-rl-lc-circuits-picture-1.svg)

## Why it works

Walk around a loop of a battery, a resistor and a coil: emf − IR − L[[dI|dt]] = 0. The resistor's part grows with the current and leaves less for the coil, so [[dI|dt]] shrinks. The climb fades out as IR comes close to the whole emf.

The loop equation of a capacitor that charges, emf − R[[dq|dt]] − [[q|C]] = 0, has the same form, with other letters. So the solution has the same shape. Where that one has the time RC, this one has [[L|R]].

The current in a coil cannot jump, because a jump would need an infinite voltage.

## The rule

A coil and a resistor in one loop, an **RL circuit**, have the time constant τ = [[L|R]], in seconds for henries and ohms. After a battery is switched on, the current grows from 0 as I = [[emf|R]](1 − e^{−t/τ}). When a plain wire takes the battery's place and the current runs on through R, I = I_{0}e^{−t/τ}.
In an **LC circuit**, a coil and a charged capacitor without resistance, q = Q_{0} cos ω_{0}t with ω_{0} = [[1|√{LC}]] in radians per second. That is f_{0} = [[ω_{0}|2π]] cycles each second. The current is 0 at the start, and its largest size is ω_{0}Q_{0}.

## How to do it

1. For a coil and a resistor in one loop, find τ = [[L|R]]. R is all the resistance of the loop, the coil's own included.
2. Write down the current at the start and in the end. Right after a switch moves, the coil's current is what it was right before. In the end, on a steady source, the coil acts like a plain wire that has only its own resistance.
3. The gap between the two shrinks as e^{−t/τ}, so I = I_{end} + (I_{start} − I_{end})e^{−t/τ}.
4. For the time to reach a current, get e^{−t/τ} alone on one side, take ln of both sides, and multiply by −τ.
5. For a coil and a capacitor, find ω_{0} first. Then use the energy: [[q²|2C]] + [[1|2]]LI² is the same at every moment.

## Table

```quarry-table
head:
- Question
- Capacitor
- Coil
rows:
- - What cannot jump?
  - its voltage
  - its current
- - Empty, right after switching on
  - acts like a wire
  - acts like a cut
- - After a long time on a battery
  - acts like a cut
  - acts like a wire
- - Time constant with a resistor
  - RC
  - '[[L|R]]'
- - A larger resistor makes it
  - slower
  - faster
```

## Worked example

```quarry-example
id: physics-2/induction-and-ac-circuits/inductors-and-rl-lc-circuits/example
title: A door lock that takes its time
q: The coil of an electric door lock has an inductance of 0.36 H and a resistance of 24 Ω. It is switched onto a 12 V battery. The bolt moves when the current reaches 0.30 A. Find the time constant, the current in the end, and the time at which the bolt moves. How fast does the current climb at that moment?
steps:
- do: τ = [[0.36|24]] = 0.015 s, and the current in the end is [[12|24]] = 0.50 A.
  because: In the end the current is steady, so only the coil's resistance limits it.
- do: "0.30 = 0.50(1 − e^{−t/τ}), so e^{−t/τ} = 0.40."
  because: Divide by 0.50, then get the exponential alone.
- do: t = −0.015 × ln 0.40 = 0.015 × 0.916 ≈ 0.0137 s.
  because: Take ln of both sides and multiply by −τ.
- do: At that moment the resistance takes 0.30 × 24 = 7.2 V, which leaves 4.8 V. So [[dI|dt]] = [[4.8|0.36]] ≈ 13 A/s.
  because: 'What the resistance does not take drives the change: V = L[[dI|dt]].'
a: "15 ms and 0.50 A\nThe bolt moves after about 14 ms\nThe current climbs at about 13 A/s then"
check: At 13.7 ms the current is 0.50(1 − e^{−13.7/15}) ≈ 0.30 A. The first climb is [[12|0.36]] ≈ 33 A/s. When 40% of the gap is left, 40% of that speed should be left, and 0.40 × 33.3 ≈ 13 A/s.
```

## The trap

Writing τ = LR by analogy with τ = RC. In a circuit with a coil the resistance goes below the line. Test it with the energy: a larger resistance uses up the coil's energy faster, so the current has to die sooner, and τ has to be smaller.

## Other ways to see it

```quarry-ways
- label: By who has the voltage
  text: Share out 12 V between a resistor and a coil. At the first moment no current runs, so the resistor has 0 V and the coil has all 12 V. Later it may be 7 V and 5 V, and in the end 12 V and 0 V. The coil's share sets how fast the current climbs. So the climb fades as the resistor takes over.
- label: By a goal and a speed
  text: At the first moment the current climbs at [[emf|L]] amperes per second, whatever the resistor is. Its goal is [[emf|R]]. At that first speed it would take the goal divided by the speed, which is [[L|R]]. This is the time constant. A larger resistor sets a lower goal, so the current comes close to it sooner.
- label: By the units
  text: A henry is a volt times a second for each ampere, and an ohm is a volt for each ampere. Divide the first by the second. The volts and the amperes cancel, and a second is left. Henries times ohms would not give a time.
```

## Going further

```quarry-parts
- title: The swing between a coil and a capacitor
  plain: 'Join a charged capacitor to a coil without resistance. The capacitor drives a current, which grows slowly, because the coil holds it back. When the capacitor is empty, the current is at its largest, and the coil will not let it stop. It runs on and piles up charge on the other plate, until the capacitor is full again, the other way around. Then everything runs backward. All the while the energy moves back and forth: from the electric field of the capacitor to the magnetic field of the coil, and back.'
  facts:
  - The loop rule says [[q|C]] + L[[dI|dt]] = 0, with I = [[dq|dt]]. So [[d²q|dt²]] = −[[1|LC]]q.
  - A weight m on a spring of stiffness k obeys [[d²x|dt²]] = −[[k|m]]x, the same equation. L stands where the mass stands, [[1|C]] where the stiffness stands, the charge q where the position stands, and the current where the velocity stands.
  - So the charge, let go from rest, swings as a cosine with ω_{0}² = [[1|LC]], as the weight does with ω² = [[k|m]].
  visual:
    kind: value_rows
    params:
      headings:
      - Time
      - Capacitor
      - Current
      rows:
      - - start
        - full
        - "0"
      - - "1/4 cycle"
        - empty
        - largest
      - - "1/2 cycle"
        - full, reversed
        - "0"
      - - "3/4 cycle"
        - empty
        - largest, back
      focus:
      - 2
      - 4
    caption: One full swing. After the last row the capacitor fills up as at the start. In the marked rows the capacitor is empty, and all of the energy sits in the coil.
  example:
    id: physics-2/induction-and-ac-circuits/inductors-and-rl-lc-circuits/parts/the-swing-between-a-coil-and-a-capacitor/example
    title: How fast and how much
    q: A capacitor of 2.0 µF is charged to 10 V and switched across a coil of 20 mH without resistance. How many times a second does the charge swing back and forth, and what is the largest current?
    steps:
    - do: LC = 0.020 × 2.0 × 10^{−6} = 4.0 × 10^{−8} s², so ω_{0} = [[1|2.0 × 10^{−4}]] = 5,000 rad/s.
      because: ω_{0} = [[1|√{LC}]], and the root of 4.0 × 10^{−8} is 2.0 × 10^{−4}.
    - do: f_{0} = [[5,000|2π]] ≈ 800 swings a second.
      because: One swing is 2π radians.
    - do: Q_{0} = 2.0 × 10^{−6} × 10 = 2.0 × 10^{−5} C, and the largest current is 5,000 × 2.0 × 10^{−5} = 0.10 A.
      because: The slope of Q_{0} cos ω_{0}t is at most ω_{0}Q_{0}.
    a: |-
      About 800 times a second
      0.10 A
    check: 'The energy has to match. Full capacitor: [[1|2]] × 2.0 × 10^{−6} × 10² = 1.0 × 10^{−4} J. Largest current: [[1|2]] × 0.020 × 0.10² = 1.0 × 10^{−4} J. And 800 swings of 1.26 ms each fill about one second.'
- title: When the swing dies away
  plain: Every ordinary coil has some resistance, so each swing turns a little of the energy into heat. The next swing is smaller. With a small resistance the circuit rings like a bell and fades slowly. With a larger one it fades sooner. Beyond a certain resistance it does not swing at all. The capacitor empties and that is the end of it, like a door with a stiff closer that shuts without swinging past.
  facts:
  - The height of the swings shrinks as e^{−t/τ}, here with τ = [[2L|R]].
  - The circuit swings only while R is smaller than 2√{[[L|C]]}. When R is much smaller than that, f_{0} is a very good value for the frequency.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Charge as a share of the first charge
        data:
          values:
          - t: 0
            q: 1
          - t: 0.05
            q: 0.969
          - t: 0.1
            q: 0.88
          - t: 0.15
            q: 0.738
          - t: 0.2
            q: 0.555
          - t: 0.25
            q: 0.342
          - t: 0.3
            q: 0.114
          - t: 0.35
            q: -0.116
          - t: 0.4
            q: -0.333
          - t: 0.45
            q: -0.524
          - t: 0.5
            q: -0.679
          - t: 0.55
            q: -0.788
          - t: 0.6
            q: -0.845
          - t: 0.65
            q: -0.85
          - t: 0.7
            q: -0.802
          - t: 0.75
            q: -0.706
          - t: 0.8
            q: -0.569
          - t: 0.85
            q: -0.401
          - t: 0.9
            q: -0.212
          - t: 0.95
            q: -0.014
          - t: 1
            q: 0.179
          - t: 1.05
            q: 0.356
          - t: 1.1
            q: 0.508
          - t: 1.15
            q: 0.624
          - t: 1.2
            q: 0.699
          - t: 1.25
            q: 0.729
          - t: 1.3
            q: 0.714
          - t: 1.35
            q: 0.656
          - t: 1.4
            q: 0.558
          - t: 1.45
            q: 0.429
          - t: 1.5
            q: 0.276
          - t: 1.55
            q: 0.111
          - t: 1.6
            q: -0.058
          - t: 1.65
            q: -0.218
          - t: 1.7
            q: -0.362
          - t: 1.75
            q: -0.479
          - t: 1.8
            q: -0.564
          - t: 1.85
            q: -0.613
          - t: 1.9
            q: -0.623
          - t: 1.95
            q: -0.594
          - t: 2
            q: -0.529
          - t: 2.05
            q: -0.434
          - t: 2.1
            q: -0.314
          - t: 2.15
            q: -0.178
          - t: 2.2
            q: -0.034
          - t: 2.25
            q: 0.108
          - t: 2.3
            q: 0.24
          - t: 2.35
            q: 0.354
          - t: 2.4
            q: 0.444
          - t: 2.45
            q: 0.504
          - t: 2.5
            q: 0.531
          - t: 2.55
            q: 0.526
          - t: 2.6
            q: 0.488
          - t: 2.65
            q: 0.421
          - t: 2.7
            q: 0.33
          - t: 2.75
            q: 0.221
          - t: 2.8
            q: 0.101
          - t: 2.85
            q: -0.022
          - t: 2.9
            q: -0.141
          - t: 2.95
            q: -0.248
          - t: 3
            q: -0.337
          - t: 3.05
            q: -0.404
          - t: 3.1
            q: -0.444
          - t: 3.15
            q: -0.455
          - t: 3.2
            q: -0.439
          - t: 3.25
            q: -0.396
          - t: 3.3
            q: -0.329
          - t: 3.35
            q: -0.245
          - t: 3.4
            q: -0.147
          - t: 3.45
            q: -0.042
          - t: 3.5
            q: 0.062
          - t: 3.55
            q: 0.16
          - t: 3.6
            q: 0.246
          - t: 3.65
            q: 0.315
          - t: 3.7
            q: 0.362
          - t: 3.75
            q: 0.386
          - t: 3.8
            q: 0.386
          - t: 3.85
            q: 0.362
          - t: 3.9
            q: 0.317
          - t: 3.95
            q: 0.253
          - t: 4
            q: 0.175
          - t: 4.05
            q: 0.088
          - t: 4.1
            q: -0.001
          - t: 4.15
            q: -0.089
          - t: 4.2
            q: -0.169
          - t: 4.25
            q: -0.237
          - t: 4.3
            q: -0.288
          - t: 4.35
            q: -0.321
          - t: 4.4
            q: -0.333
          - t: 4.45
            q: -0.324
          - t: 4.5
            q: -0.295
          - t: 4.55
            q: -0.25
          - t: 4.6
            q: -0.19
          - t: 4.65
            q: -0.119
          - t: 4.7
            q: -0.044
          - t: 4.75
            q: 0.033
          - t: 4.8
            q: 0.106
          - t: 4.85
            q: 0.17
          - t: 4.9
            q: 0.222
          - t: 4.95
            q: 0.26
          - t: 5
            q: 0.28
        mark: line
        encoding:
          x:
            field: t
            type: quantitative
            title: Time (ms)
          "y":
            field: q
            type: quantitative
            title: Charge ÷ first charge
    caption: The circuit of the example below, with 10 Ω. Every 1.26 ms the charge comes back to the same side, each time to 73% of the peak before.
  example:
    id: physics-2/induction-and-ac-circuits/inductors-and-rl-lc-circuits/parts/when-the-swing-dies-away/example
    title: How long it rings
    q: The coil of 20 mH, joined to the capacitor of 2.0 µF, turns out to have 10 Ω. In what time do its swings shrink to 37% of their height, and how many swings is that? What resistance would stop the swinging altogether?
    steps:
    - do: τ = [[2 × 0.020|10]] = 4.0 × 10^{−3} s.
      because: After one τ the factor e^{−t/τ} is e^{−1} ≈ 0.37.
    - do: One swing takes T = [[2π|5,000]] ≈ 1.26 ms, so that is [[4.0|1.26]] ≈ 3.2 swings.
      because: ω_{0} was 5,000 rad/s, and so small a resistance hardly changes it.
    - do: The limit is 2√{[[0.020|2.0 × 10^{−6}]]} = 2√{10,000} = 200 Ω.
      because: At 2√{[[L|C]]} and above there is no swing.
    a: "4.0 ms, about 3.2 swings\n200 Ω or more"
    check: After one swing e^{−1.26/4.0} ≈ 0.73 is left. In the picture the first peak after the start is at 0.73, and around 4.0 ms the height of the swings is about 0.37.
```

## Common mistakes

```quarry-counter
- wrong: A larger inductance leaves a lower current in the end.
  why: In the end the current is steady. Then only the resistance takes a voltage, whatever L is.
  right: The final current is [[emf|R]]. L decides only how long it takes to get there.
- wrong: In an LC circuit everything stops at the moment the capacitor is empty.
  why: At that moment the current is at its largest. A current of 0 would mean that the energy had vanished.
  right: The current runs on and charges the capacitor the other way around.
```

## Tips

- Capacitor: the voltage cannot jump. Coil: the current cannot jump. Write that quantity down first, before anything else.
- In an LC circuit without resistance, square the current as a share of its largest value and the voltage as a share of its own. The two squares add up to 1.

## Reminders

```quarry-remind
- skill: RC charging and discharging
  text: After one time constant 63% of the change is done and 37% is left, because e^{−1} ≈ 0.37. After five, less than 1% is left.
- skill: Simple harmonic motion and resonance
  text: If the second derivative of a quantity is −ω² times the quantity itself, it swings as a sine wave with that ω. Let go from rest, it is its first value times cos ωt.
- skill: Self-inductance and mutual inductance
  text: The voltage across a coil without resistance has the size L|[[dI|dt]]|, and its field holds [[1|2]]LI².
```

## Practice ladder

```quarry-ladder
- id: physics-2/induction-and-ac-circuits/inductors-and-rl-lc-circuits/ladder/rung-1-two-time-constants
  title: 'Rung 1: two time constants'
  q: A coil of 60 mH and a resistor, 150 Ω in all, are switched onto 9.0 V. Find the time constant, the current in the end, and the current after 0.80 ms.
  steps:
  - do: τ = [[0.060|150]] = 4.0 × 10^{−4} s, or 0.40 ms.
    because: Henries over ohms are seconds.
  - do: In the end I = [[9.0|150]] = 0.060 A.
    because: With a steady current only the 150 Ω take a voltage.
  - do: "0.80 ms is 2τ, so I = 0.060(1 − e^{−2}) = 0.060 × 0.865 ≈ 0.052 A."
    because: e^{−2} ≈ 0.135.
  a: "0.40 ms\n60 mA in the end\nAbout 52 mA after 0.80 ms"
  check: The gap goes from 60 mA to 22 mA to 8 mA in two time constants, each time to 37%. And 60 − 8 = 52.
- id: physics-2/induction-and-ac-circuits/inductors-and-rl-lc-circuits/ladder/rung-2-the-first-moment-and-the-end
  title: 'Rung 2: the first moment and the end'
  q: 'A 10 V battery feeds a 5.0 Ω resistor, and after it the path splits into two branches: a 15 Ω resistor in one, a coil without resistance in the other. Find the battery''s current right after the switch closes, and after a long time. Then a switch cuts the battery off. What is the voltage across the 15 Ω resistor right after that?'
  steps:
  - do: 'First moment: the coil acts like a cut, so I = [[10|5.0 + 15]] = 0.50 A.'
    because: The coil had no current before, so it has none right after.
  - do: 'Long after: the coil acts like a wire and carries everything, so I = [[10|5.0]] = 2.0 A.'
    because: With 0 V across the coil, the 15 Ω beside it also has 0 V and no current.
  - do: 'Battery cut off: the coil''s 2.0 A have only the 15 Ω to run through, so the voltage is 2.0 × 15 = 30 V.'
    because: The coil's current cannot jump, so it is 2.0 A at that moment.
  a: "0.50 A, then 2.0 A\n30 V, for a moment"
  check: At the first moment 0.50 × 5.0 + 0.50 × 15 = 10 V, and in the end 2.0 × 5.0 = 10 V, as the battery asks. The 30 V is more than the battery has. Its energy comes from the field that the 2.0 A built up in the coil, and the voltage falls as that field empties.
- id: physics-2/induction-and-ac-circuits/inductors-and-rl-lc-circuits/ladder/rung-3-a-magnet-runs-down
  title: 'Rung 3: a magnet runs down'
  q: An electromagnet of 4.0 H and 0.50 Ω carries 20 A. Take its inductance as fixed. A switch built for it takes the supply away and joins the two ends of the coil at the same moment, so that the current runs on through the coil alone. Without such a path the coil would make a dangerous arc. How long does it take until the current is down to 5.0 A? How much heat has the coil made by then?
  steps:
  - do: τ = [[4.0|0.50]] = 8.0 s.
    because: The current now runs around through the coil's own resistance.
  - do: "5.0 = 20e^{−t/τ}, so t = 8.0 × ln 4 ≈ 11 s."
    because: e^{−t/τ} = 0.25, and −ln 0.25 = ln 4 ≈ 1.386.
  - do: Heat = [[1|2]] × 4.0 × (20² − 5.0²) = 2.0 × 375 = 750 J.
    because: What the field loses, the resistance turns into heat.
  a: |-
    About 11 s
    750 J
  check: To a quarter is two halvings, and each takes 8.0 × ln 2 ≈ 5.5 s. A quarter of the current holds a sixteenth of the first 800 J, which is 50 J, and 800 − 50 = 750.
- id: physics-2/induction-and-ac-circuits/inductors-and-rl-lc-circuits/ladder/rung-4-choose-the-capacitor
  title: 'Rung 4: choose the capacitor'
  q: The search coil of a metal detector has 0.50 mH. Joined to a capacitor, it is to swing 10,000 times a second. What capacitance does it need?
  steps:
  - do: ω_{0} = 2π × 10,000 ≈ 6.28 × 10^{4} rad/s.
    because: Each swing is 2π radians.
  - do: ω_{0}² = [[1|LC]], so C = [[1|ω_{0}²L]] = [[1|3.95 × 10^{9} × 5.0 × 10^{−4}]] ≈ 5.1 × 10^{−7} F.
    because: Square both sides first. Then C is alone in one step.
  a: About 0.51 µF
  check: 'Forward: LC = 5.0 × 10^{−4} × 5.07 × 10^{−7} ≈ 2.53 × 10^{−10} s², its root is 1.59 × 10^{−5} s, and [[1|2π × 1.59 × 10^{−5}]] ≈ 10,000 a second.'
- id: physics-2/induction-and-ac-circuits/inductors-and-rl-lc-circuits/ladder/rung-5-share-the-energy
  title: 'Rung 5: share the energy'
  q: A 5.0 µF capacitor charged to 40 V is switched across a coil of 8.0 mH without resistance. How large does the current get, and when is it first that large? How large is the capacitor's voltage at a moment when the current is 0.60 A?
  steps:
  - do: The energy is [[1|2]] × 5.0 × 10^{−6} × 40² = 4.0 × 10^{−3} J.
    because: At the start all of it sits in the capacitor.
  - do: '[[1|2]] × 0.0080 × I² = 4.0 × 10^{−3}, so I² = 1.0 and I = 1.0 A.'
    because: At the largest current all of it sits in the coil.
  - do: √{LC} = √{4.0 × 10^{−8}} = 2.0 × 10^{−4} s. A quarter of a cycle is [[π|2]] × 2.0 × 10^{−4} ≈ 3.1 × 10^{−4} s.
    because: One cycle takes [[2π|ω_{0}]] = 2π√{LC}, and the capacitor is first empty after a quarter of it.
  - do: At 0.60 A the coil holds [[1|2]] × 0.0080 × 0.60² = 1.44 × 10^{−3} J. That leaves 2.56 × 10^{−3} J, so V² = [[2 × 2.56 × 10^{−3}|5.0 × 10^{−6}]] = 1,024 and V has the size 32 V.
    because: The two energies always add up to 4.0 mJ. They do not say which plate is the positive one at that moment.
  a: "1.0 A, first after 0.31 ms\n32 V in size"
  check: At 0.314 ms the angle ω_{0}t is 5,000 × 0.000314 = 1.57, a quarter of a cycle, where the current is largest. At the other moment the current is 0.60 of its largest value and the voltage is [[32|40]] = 0.80 of its own. A sine and a cosine of one angle satisfy 0.60² + 0.80² = 1.
```

## Flash cards

```quarry-flash
- id: physics-2/induction-and-ac-circuits/inductors-and-rl-lc-circuits/flash/what-is-the-time-constant-of
  q: What is the time constant of a coil and a resistor in one loop?
  a: τ = [[L|R]]. More resistance makes it shorter.
- id: physics-2/induction-and-ac-circuits/inductors-and-rl-lc-circuits/flash/right-after-a-switch-closes-how
  q: Right after a switch closes, how does a coil act that had no current before?
  a: Like a cut in the wire, because its current cannot jump.
- id: physics-2/induction-and-ac-circuits/inductors-and-rl-lc-circuits/flash/where-is-the-energy-of-an
  q: Where is the energy of an LC circuit without resistance at the moment its capacitor is empty?
  a: All of it is in the magnetic field of the coil, and the current is at its largest.
```
