---
id: f6d32aa7-3b27-5095-b55b-9882a9f21cd9
slug: alternating-current-and-rms-values
title: Alternating current and rms values
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/induction-and-ac-circuits/alternating-current-and-rms-values
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Alternating current and rms values

## In plain words

The current from a battery always runs the same way. That is **direct current**, or DC. The current from a wall outlet turns around again and again, because a turning generator makes it. That is **alternating current**, or AC. An outlet can kill, so keep the circuits of this unit on paper. In AC the electrons only shuffle back and forth, but the energy gets through all the same, as a saw cuts on the way out and on the way back. Over a cycle the voltage averages 0, and it touches its peak only for an instant. So labels give the steady voltage that would make a toaster equally hot. That is the **rms value**. When a label says 120 V, it means this one. The peak is higher.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: A 120 V outlet at 60 cycles a second
    data:
      values:
      - t: 0
        v: 0
      - t: 0.52
        v: 33.1
      - t: 1.04
        v: 64.9
      - t: 1.56
        v: 94.3
      - t: 2.08
        v: 120
      - t: 2.6
        v: 141.1
      - t: 3.12
        v: 156.8
      - t: 3.65
        v: 166.4
      - t: 4.17
        v: 169.7
      - t: 4.69
        v: 166.4
      - t: 5.21
        v: 156.8
      - t: 5.73
        v: 141.1
      - t: 6.25
        v: 120
      - t: 6.77
        v: 94.3
      - t: 7.29
        v: 64.9
      - t: 7.81
        v: 33.1
      - t: 8.33
        v: 0
      - t: 8.85
        v: -33.1
      - t: 9.38
        v: -64.9
      - t: 9.9
        v: -94.3
      - t: 10.42
        v: -120
      - t: 10.94
        v: -141.1
      - t: 11.46
        v: -156.8
      - t: 11.98
        v: -166.4
      - t: 12.5
        v: -169.7
      - t: 13.02
        v: -166.4
      - t: 13.54
        v: -156.8
      - t: 14.06
        v: -141.1
      - t: 14.58
        v: -120
      - t: 15.1
        v: -94.3
      - t: 15.62
        v: -64.9
      - t: 16.15
        v: -33.1
      - t: 16.67
        v: 0
      - t: 17.19
        v: 33.1
      - t: 17.71
        v: 64.9
      - t: 18.23
        v: 94.3
      - t: 18.75
        v: 120
      - t: 19.27
        v: 141.1
      - t: 19.79
        v: 156.8
      - t: 20.31
        v: 166.4
      - t: 20.83
        v: 169.7
      - t: 21.35
        v: 166.4
      - t: 21.88
        v: 156.8
      - t: 22.4
        v: 141.1
      - t: 22.92
        v: 120
      - t: 23.44
        v: 94.3
      - t: 23.96
        v: 64.9
      - t: 24.48
        v: 33.1
      - t: 25
        v: 0
      - t: 25.52
        v: -33.1
      - t: 26.04
        v: -64.9
      - t: 26.56
        v: -94.3
      - t: 27.08
        v: -120
      - t: 27.6
        v: -141.1
      - t: 28.12
        v: -156.8
      - t: 28.65
        v: -166.4
      - t: 29.17
        v: -169.7
      - t: 29.69
        v: -166.4
      - t: 30.21
        v: -156.8
      - t: 30.73
        v: -141.1
      - t: 31.25
        v: -120
      - t: 31.77
        v: -94.3
      - t: 32.29
        v: -64.9
      - t: 32.81
        v: -33.1
      - t: 33.33
        v: 0
    layer:
    - mark: line
      encoding:
        x:
          field: t
          type: quantitative
          title: Time (ms)
        "y":
          field: v
          type: quantitative
          title: Voltage (V)
          scale:
            domain:
            - -200
            - 200
    - mark:
        type: line
        strokeDash:
        - 6
        - 4
      data:
        values:
        - t: 0
          v: 120
        - t: 33.33
          v: 120
      encoding:
        x:
          field: t
          type: quantitative
        "y":
          field: v
          type: quantitative
caption: Two cycles of the voltage at a 120 V outlet, 16.7 ms each. It swings between +170 V and −170 V. The dashed line, 120 V, is the steady voltage that heats a resistor equally.
```

![A 120 V outlet at 60 cycles a second. Voltage (V) by Time (ms). Solid line: from 0 at 0 up to 169.7 at 4.17, down to −169.7 at 12.5, up to 169.7 at 20.83, down to −169.7 at 29.17 and up to 0 at 33.33. Dashed line: 120 at 0 and 120 at 33.33.](./assets/diagrams/alternating-current-and-rms-values-picture-1.svg)

## Why it works

The heat a resistor makes each second is I²R, so what counts is the average of I². Take I = I_{0} sin ωt. At every moment sin² ωt + cos² ωt = 1. Over a full cycle the two squares have the same average, because a cosine is a sine moved by a quarter cycle. So each averages [[1|2]], and the average of I² is [[1|2]]I_{0}².

The steady current with that square is [[I_{0}|√{2}]]. The letters rms stand for root mean square, and the name is the recipe read from back to front: square, take the mean, take the root.

## The rule

An alternating voltage that swings as a sine wave is V = V_{0} sin ωt, with the clock started as it rises through 0. V_{0} is its peak. The **frequency** f is the number of cycles each second, in hertz (Hz), and ω = 2πf. One cycle takes T = [[1|f]]. For a sine wave V_{rms} = [[V_{0}|√{2}]] ≈ 0.707V_{0} and I_{rms} = [[I_{0}|√{2}]]. In a resistor the average power is P_{avg} = I_{rms}²R = [[V_{rms}²|R]] = V_{rms}I_{rms}. For a sine wave that is half of the peak power V_{0}I_{0}.

## How to do it

1. Read the numbers on outlets and appliances as rms values, unless the word peak stands there. A plain meter shows the rms value of a sine wave too, but it can be wrong for a wave of another shape.
2. For a sine wave, multiply by √{2} ≈ 1.414 to get from rms to peak. From peak to rms, divide by it.
3. For heat and average power in a resistor, put rms values into the rules you know from direct current.
4. For the voltage at one moment, use the peak: V = V_{0} sin 2πft, with t counted from a rise through 0 and the calculator set to radians.
5. For a wave of another shape, go back to the name. Square it, take the mean over one cycle, then the root.

## Table

```quarry-table
head:
- Outlet
- Rms value
- Peak
- Cycles each second
rows:
- - United States
  - "120 V"
  - about 170 V
  - "60"
- - Great Britain
  - "230 V"
  - about 325 V
  - "50"
```

## Worked example

```quarry-example
id: physics-2/induction-and-ac-circuits/alternating-current-and-rms-values/example
title: What a hair dryer draws
q: A hair dryer is marked 120 V and 1,440 W. Treat it as a resistor. Find its rms current, the peak of its current, its resistance, and the greatest power it takes at any moment.
steps:
- do: I_{rms} = [[1,440|120]] = 12 A.
  because: The label gives the average power and the rms voltage, and P_{avg} = V_{rms}I_{rms}.
- do: I_{0} = 12 × 1.414 ≈ 17 A.
  because: The peak is √{2} times the rms value.
- do: R = [[120|12]] = 10 Ω.
  because: Ohm's law holds for rms values, because both are the same fraction of their peaks.
- do: The greatest power is 2 × 1,440 = 2,880 W.
  because: The average is half of the peak power.
a: "12 A rms, about 17 A at the peak\n10 Ω\n2,880 W"
check: 'From the peaks: 169.7 V × 16.97 A ≈ 2,880 W. And 12² × 10 = 1,440 W, as on the label.'
```

## The trap

Putting the peak current into I²R and calling the result the average power. That is the power at the crest of the wave, twice the average. For heat over time, use the rms value, or halve the peak power.

## Other ways to see it

```quarry-ways
- label: With two small numbers
  text: Send 1 A through a resistor of 1 Ω for a while, then 3 A for the same time. The power turned into heat is 1 W, then 9 W, on average 5 W. The steady current that gives 5 W is √{5} ≈ 2.2 A. That is the rms value. The plain average, 2 A, would give only 4 W. Large currents count for more, because heat goes with the square.
- label: By the shape of the square
  text: Square a sine wave with the peak 1. The new curve never goes below 0. It swings evenly between 0 and 1, so it lies as much above the middle as below it. Its average is [[1|2]].
  visual:
    kind: graph
    params:
      fn: cos
      A: -0.5
      w: 2
      phi: 0
      B: 0.5
      xr:
      - 0
      - 6.2832
      yr:
      - -1.3
      - 1.3
      marks:
      - midline
      compare:
        fn: sin
        A: 1
        w: 1
        phi: 0
        B: 0
    caption: 'Dashed: sin x over one cycle. Solid: its square, which swings evenly around [[1|2]].'
```

## Common mistakes

```quarry-counter
- wrong: The voltage at a 120 V outlet never goes above 120 V.
  why: "120 V is the rms value. The wave swings beyond it."
  right: Twice in each cycle it is about 170 V in size, once each way.
- wrong: Dividing the peak by √{2} gives the rms value of any wave.
  why: The [[1|2]] behind it is the average of the square of a sine.
  right: A voltage that jumps between +5 V and −5 V has the square 25 all the time, so its rms value is 5 V.
```

## Tips

- In your head, for a sine wave: the peak is the rms value plus about 40%.
- An answer about heat, wattage or a label wants the rms value. An answer about one moment or about insulation wants the peak.

## Reminders

```quarry-remind
- skill: Motional emf and generators
  text: A coil that turns f times each second in a field makes the voltage NBAω sin ωt, with ω = 2πf.
- skill: Current, Ohm's law, and power
  text: A resistor turns the power I²R = [[V²|R]] into heat.
```

## Practice ladder

```quarry-ladder
- id: physics-2/induction-and-ac-circuits/alternating-current-and-rms-values/ladder/rung-1-from-a-screen-to-a
  title: 'Rung 1: from a screen to a label'
  q: The voltage of an outlet, drawn on a screen, follows V = 325 sin 314t, in volts and seconds. What voltage and what frequency belong on its label?
  steps:
  - do: V_{rms} = [[325|1.414]] ≈ 230 V.
    because: The number in front of the sine is the peak, and the label wants the rms value.
  - do: f = [[314|2π]] ≈ 50 Hz.
    because: The number in front of t is ω = 2πf.
  a: "230 V and 50 Hz"
  check: 'Back again: 230 × 1.414 ≈ 325, and 2π × 50 ≈ 314. This is the row for Great Britain in the table.'
- id: physics-2/induction-and-ac-circuits/alternating-current-and-rms-values/ladder/rung-2-one-moment
  title: 'Rung 2: one moment'
  q: At a 120 V outlet with 60 Hz, the voltage passes through 0 on its way up. What is it 2.0 ms later?
  steps:
  - do: V_{0} = 120 × 1.414 ≈ 170 V.
    because: For the voltage at a moment you need the peak.
  - do: ωt = 2π × 60 × 0.0020 ≈ 0.754 rad.
    because: Start the clock at the moment when the voltage is 0 and rising.
  - do: V = 170 × sin 0.754 ≈ 170 × 0.685 ≈ 116 V.
    because: The angle is in radians.
  a: About 116 V
  check: In the picture the curve crosses 120 V at 2.08 ms, a little later.
- id: physics-2/induction-and-ac-circuits/alternating-current-and-rms-values/ladder/rung-3-on-for-a-quarter-of
  title: 'Rung 3: on for a quarter of the time'
  q: A controller sends 6.0 A through a heater of 5.0 Ω for a quarter of every cycle and nothing for the rest. What is the rms current, and what is the average power?
  steps:
  - do: The squares are 36 for a quarter of the time and 0 for the rest. Their mean is 36 × 0.25 = 9.0.
    because: This is no sine wave, so go back to the name.
  - do: I_{rms} = √{9.0} = 3.0 A.
    because: The root comes last.
  - do: P_{avg} = 3.0² × 5.0 = 45 W.
    because: The rms current heats like a steady one.
  a: "3.0 A and 45 W"
  check: 'Directly: while it is on, the heater takes 6.0² × 5.0 = 180 W, and a quarter of that is 45 W. The plain average of the current, 1.5 A, would give only 11 W.'
- id: physics-2/induction-and-ac-circuits/alternating-current-and-rms-values/ladder/rung-4-will-it-hold
  title: 'Rung 4: will it hold'
  q: The insulation of a part fails if the voltage across it goes above 250 V, even for a moment. Take the voltage of an outlet as a steady sine wave. Does the voltage of a 120 V outlet stay below that? Does the voltage of a 230 V outlet?
  steps:
  - do: "120 V: the peak is 120 × 1.414 ≈ 170 V, below 250 V."
    because: What breaks insulation is the highest voltage, not the rms value. Real outlets also have short surges, so real insulation needs a wide margin.
  - do: "230 V: the peak is 230 × 1.414 ≈ 325 V, above 250 V."
    because: The voltage gets there twice in every cycle, once each way.
  a: At 120 V yes, at 230 V no
  check: 'The other way around: a sine wave with the peak 250 V has the rms value [[250|1.414]] ≈ 177 V, which lies between 120 V and 230 V.'
```

## Flash cards

```quarry-flash
- id: physics-2/induction-and-ac-circuits/alternating-current-and-rms-values/flash/what-does-the-rms-value-of
  q: What does the rms value of an alternating voltage tell you?
  a: The steady voltage that would heat a resistor equally.
- id: physics-2/induction-and-ac-circuits/alternating-current-and-rms-values/flash/the-peak-of-a-sine-wave
  q: The peak of a sine wave is 14 V. What is its rms value?
  a: About 10 V, because 14 ÷ 1.414 ≈ 9.9.
- id: physics-2/induction-and-ac-circuits/alternating-current-and-rms-values/flash/how-does-the-average-power-in
  q: How does the average power in a resistor compare with the peak power, for a sine wave?
  a: It is half of it, because sin² averages [[1|2]] over a cycle.
```
