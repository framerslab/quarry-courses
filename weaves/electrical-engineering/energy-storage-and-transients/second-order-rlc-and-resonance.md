---
id: "59e40bdf-ca49-579f-b30f-b601aaaf3213"
slug: second-order-rlc-and-resonance
title: Second-order RLC and resonance
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/energy-storage-and-transients/second-order-rlc-and-resonance
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Second-order RLC and resonance

## In plain words

A swing trades height for speed and back again until friction stops it, and a loop with an inductor and a capacitor trades energy the same way. Energy moves from the capacitor to the inductor and back while the voltage and the current swing. With no resistance they would swing at the loop's **natural frequency**. A resistor plays the part of friction: it turns some of the energy into heat on every pass. With little resistance the voltage shoots past its final value and swings around it, less each time. That is **ringing**. With a lot of resistance it creeps up with no ringing. The amount in between that settles soonest with no overshoot is **critical damping**. If a source pushes the loop in time with its natural frequency, the current grows large, and that is **resonance**.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Capacitor volts after a 10 V step
    data:
      values:
      - t: 0
        v: 0
      - t: 0.2
        v: 1.12
      - t: 0.4
        v: 3.86
      - t: 0.6
        v: 7.24
      - t: 0.8
        v: 10.39
      - t: 1
        v: 12.68
      - t: 1.2
        v: 13.84
      - t: 1.4
        v: 13.9
      - t: 1.6
        v: 13.11
      - t: 1.8
        v: 11.85
      - t: 2
        v: 10.5
      - t: 2.2
        v: 9.37
      - t: 2.4
        v: 8.66
      - t: 2.6
        v: 8.4
      - t: 2.8
        v: 8.55
      - t: 3
        v: 8.97
      - t: 3.2
        v: 9.51
      - t: 3.4
        v: 10.02
      - t: 3.6
        v: 10.4
      - t: 3.8
        v: 10.61
      - t: 4
        v: 10.63
      - t: 4.2
        v: 10.51
      - t: 4.4
        v: 10.32
      - t: 4.6
        v: 10.1
      - t: 4.8
        v: 9.91
      - t: 5
        v: 9.79
      - t: 5.2
        v: 9.75
      - t: 5.4
        v: 9.76
      - t: 5.6
        v: 9.83
      - t: 5.8
        v: 9.91
      - t: 6
        v: 10
      - t: 6.4
        v: 10.1
      - t: 7
        v: 10.05
    encoding:
      x:
        field: t
        type: quantitative
        title: time (ms)
      "y":
        field: v
        type: quantitative
        title: volts
        scale:
          domain:
          - 0
          - 15
    layer:
    - mark: line
    - mark: line
      data:
        values:
        - t: 0
          v: 0
        - t: 0.2
          v: 0.9
        - t: 0.4
          v: 2.64
        - t: 0.6
          v: 4.42
        - t: 0.8
          v: 5.94
        - t: 1
          v: 7.13
        - t: 1.2
          v: 8.01
        - t: 1.5
          v: 8.88
        - t: 2
          v: 9.6
        - t: 2.5
          v: 9.86
        - t: 3
          v: 9.95
        - t: 4
          v: 10
        - t: 7
          v: 10
    - mark: line
      data:
        values:
        - t: 0
          v: 0
        - t: 0.2
          v: 0.61
        - t: 0.5
          v: 1.89
        - t: 1
          v: 3.68
        - t: 1.5
          v: 5.08
        - t: 2
          v: 6.17
        - t: 2.5
          v: 7.02
        - t: 3
          v: 7.68
        - t: 3.5
          v: 8.19
        - t: 4
          v: 8.59
        - t: 5
          v: 9.14
        - t: 6
          v: 9.48
        - t: 7
          v: 9.69
    - mark: text
      data:
        values:
        - t: 1.4
          v: 13.9
          label: "28 Ω"
        - t: 1.5
          v: 8.88
          label: "100 Ω"
        - t: 3
          v: 7.68
          label: "260 Ω"
      encoding:
        text:
          field: label
caption: The same 20 mH and 8 μF with three resistors. 28 Ω overshoots to 14 V and rings. 100 Ω, critical damping, settles soonest with no overshoot. 260 Ω creeps.
```

![Capacitor volts after a 10 V step. volts by time (ms). Solid line: from 0 at 0 up to 13.9 at 1.4, down to 8.4 at 2.6, up to 10.63 at 4, down to 9.75 at 5.2, up to 10.1 at 6.4 and level to 10.05 at 7. Dashed line: from 0 at 0 up to 10 at 4 and level to 10 at 7. Dotted line: from 0 at 0 up to 9.69 at 7. Marked: 28 Ω, 100 Ω and 260 Ω.](./assets/diagrams/second-order-rlc-and-resonance-picture-1.svg)

## Why it works

Around a series loop the supply V equals the inductor's voltage L [[di|dt]], plus the resistor's Ri, plus the capacitor's v. One current runs through all three, so i = C [[dv|dt]], and the equation holds v, its slope, and the slope of its slope. With a constant supply, v is the final value V plus a part that changes. Try e^{st} for that part. It fits when s² + [[R|L]]s + [[1|LC]] = 0. Two different real roots mean two plain decays, and the table shows what two equal ones give. When R is small the number under the root is negative, the roots are complex, and the change is a sine wave inside a shrinking exponential. That is ringing.

## The rule

For L, C and a resistance R above 0 in one series loop, ω_{0} = [[1|√{LC}]] in radians per second, f_{0} = [[ω_{0}|2π]] in hertz, and α = [[R|2L]] per second. The roots are s = −α ± √{α² − ω_{0}²}. The loop is underdamped when α < ω_{0}. Started away from its final state, it then rings at ω_{d} = √{ω_{0}² − α²} while the swing fades as e^{−αt}. It is critically damped when α = ω_{0}, which in the series loop takes R = 2√{[[L|C]]}. It is overdamped when α > ω_{0}. With R, L and C all in parallel, ω_{0} is the same but α = [[1|2RC]].

## How to do it

1. Set the sources to zero and look at the shape. One loop through R, L and C is the series case. All three side by side is the parallel case.
2. Find ω_{0} = [[1|√{LC}]] with L in henries and C in farads.
3. Find α from the formula for that shape: [[R|2L]] in series, [[1|2RC]] in parallel.
4. Compare α with ω_{0} and name the case. If it is underdamped, find ω_{d}.
5. If you need the whole curve, take its form from the table. Set A and B from two facts at 0⁺: the capacitor's voltage, and its slope, which is the capacitor's current divided by C.

## Table

```quarry-table
head:
- Case
- Capacitor voltage, with v(∞) its final value
rows:
- - Underdamped, 0 < α < ω_{0}
  - v(∞) + e^{−αt}(A cos ω_{d}t + B sin ω_{d}t)
- - Critically damped, α = ω_{0}
  - v(∞) + (A + Bt)e^{−αt}
- - Overdamped, α > ω_{0}
  - v(∞) + Ae^{s_{1}t} + Be^{s_{2}t}
```

## Worked example

```quarry-example
id: electrical-engineering/energy-storage-and-transients/second-order-rlc-and-resonance/example
title: Will this loop ring?
q: A series loop has R = 28 Ω, L = 20 mH and C = 8 μF. Find ω_{0}, f_{0} and α, name the case, find the frequency at which it rings, and find the resistance that would end the ringing.
steps:
- do: LC = (0.020 H)(8 × 10⁻⁶ F) = 1.6 × 10⁻⁷ s², so ω_{0} = [[1|√{1.6 × 10⁻⁷}]] = 2,500 rad/s.
  because: √{1.6 × 10⁻⁷} = 4 × 10⁻⁴ s, and its reciprocal is 2,500.
- do: f_{0} = [[2,500|2π]] ≈ 398 Hz.
  because: One cycle is 2π radians.
- do: α = [[R|2L]] = [[28|2 × 0.020]] = 700 per second.
  because: The three parts are in one series loop.
- do: "700 < 2,500, so the loop is underdamped, and ω_{d} = √{2,500² − 700²} = √{5,760,000} = 2,400 rad/s."
  because: α is below ω_{0}, so the loop rings, a little slower than ω_{0}.
- do: 'Critical damping: R = 2√{[[L|C]]} = 2√{[[0.020|8 × 10⁻⁶]]} = 2√{2,500} = 100 Ω.'
  because: Set [[R|2L]] equal to [[1|√{LC}]] and solve for R.
a: |-
  ω_{0} = 2,500 rad/s and f_{0} ≈ 398 Hz
  α = 700 per second: underdamped
  It rings at 2,400 rad/s, about 382 Hz
  R = 100 Ω or more ends the ringing
check: The roots are s = −700 ± j2,400, where j² = −1. Their sum is −1,400 = −[[R|L]], and their product is 700² + 2,400² = 6,250,000 = [[1|LC]], as the quadratic asks. In hertz, 2π × 398 ≈ 2,500 and 2π × 382 ≈ 2,400. With 100 Ω, α = 100 ÷ 0.040 = 2,500 = ω_{0}.
```

## The trap

Comparing α with f_{0}, which is in hertz. In the worked example α = 700 per second is above f_{0} = 398 Hz and looks overdamped, yet the loop rings. Compare α with ω_{0} = 2,500 rad/s.

## Other ways to see it

```quarry-ways
- label: As energy that moves
  text: 'Charge an 8 μF capacitor to 12 V and join it to a 20 mH coil with no resistance and no current. The capacitor starts with [[1|2]](8 × 10⁻⁶)(12²) = 0.576 mJ. A quarter of a cycle later its voltage is 0 and the coil holds all of it: [[1|2]](0.020)i² = 0.576 mJ gives i = 0.24 A. That current then charges the capacitor the other way round, and the trade runs back.'
  visual:
    kind: value_rows
    params:
      headings:
      - Cycle
      - In C
      - In L
      rows:
      - - "0"
        - "0.576 mJ"
        - "0"
      - - ¼
        - "0"
        - "0.576 mJ"
      - - ½
        - "0.576 mJ"
        - "0"
      - - ¾
        - "0"
        - "0.576 mJ"
      focus: []
    caption: 'One full cycle with no resistance: the same energy, first in the capacitor, then in the coil.'
- label: As a swing in air, water and honey
  text: Pull a swing back and let go. In air it goes back and forth many times. Under water it passes the middle a few times, less far each time. In honey it sinks slowly to the middle and never passes it. Critical damping is the border, the thinnest liquid in which it never passes the middle. The swing is the same each time. Only the friction differs, and in the loop the friction is R.
- label: As a contest of two numbers
  text: ω_{0} says how fast the loop would swing with no resistance. α says how fast the resistance makes the motion die. Compare them and you know the kind of motion before you solve anything.
  visual:
    kind: value_rows
    params:
      headings:
      - Test
      - Case
      rows:
      - - α < ω₀
        - underdamped
      - - α = ω₀
        - critical
      - - α > ω₀
        - overdamped
      focus: []
    caption: Underdamped rings. Critical is the border. Overdamped creeps.
```

## Common mistakes

```quarry-counter
- wrong: An underdamped loop rings at ω_{0}.
  why: The resistance slows the swing. Only a loop with no resistance swings at ω_{0} itself.
  right: 'It rings at ω_{d} = √{ω_{0}² − α²}: 2,400 rad/s in the worked example, not 2,500.'
- wrong: A larger resistor always damps an RLC circuit more.
  why: In series α = [[R|2L]] grows with R. In parallel α = [[1|2RC]] shrinks with R.
  right: Raise R to calm a series loop, and lower R to calm a parallel circuit.
```

## Tips

- Units check: henries × farads make seconds squared, so [[1|√{LC}]] is per second, which radians per second are.
- The ratio [[α|ω_{0}]] is called the damping ratio. Below 1 the circuit can ring, at 1 it is critical, and above 1 it creeps.
- The envelope of the ringing has the time constant [[1|α]], so after about [[5|α]] less than 1% of the ringing is left.

## Reminders

```quarry-remind
- skill: First-order RC and RL transients
  text: One storage part gives one decay, with one time constant. A capacitor and an inductor together give an equation of second order, which can decay in two ways at once or ring.
- skill: The quadratic formula
  text: s² + 2αs + ω_{0}² = 0 has the roots s = −α ± √{α² − ω_{0}²}. When α² − ω_{0}² is negative, its root is j√{ω_{0}² − α²}, with j² = −1. Engineers write j because i is the current.
- skill: The product rule
  text: The slope of a product is the slope of the first factor times the second, plus the first factor times the slope of the second.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/energy-storage-and-transients/second-order-rlc-and-resonance/ladder/rung-1-the-natural-frequency
  title: 'Rung 1: the natural frequency'
  q: Find ω_{0} and f_{0} for a 4 mH inductor with a 0.1 μF capacitor.
  steps:
  - do: LC = (4 × 10⁻³)(0.1 × 10⁻⁶) = 4 × 10⁻¹⁰ s², and its square root is 2 × 10⁻⁵ s.
    because: Henries times farads make seconds squared.
  - do: ω_{0} = [[1|2 × 10⁻⁵]] = 50,000 rad/s, and f_{0} = [[50,000|2π]] ≈ 7,960 Hz.
    because: Take the reciprocal, then divide by 2π for hertz.
  a: "50,000 rad/s, about 7.96 kHz"
  check: "50,000² × 4 × 10⁻¹⁰ = 1, as ω_{0}²LC must be, and 2π × 7,960 ≈ 50,000."
- id: electrical-engineering/energy-storage-and-transients/second-order-rlc-and-resonance/ladder/rung-2-three-resistors-three-motions
  title: 'Rung 2: three resistors, three motions'
  q: Take the loop of the worked example, L = 20 mH and C = 8 μF, and set R to 20 Ω, 100 Ω and 260 Ω in turn. Name the case each time.
  steps:
  - do: 'α = [[R|0.040]]: 20 Ω gives 500, 100 Ω gives 2,500, and 260 Ω gives 6,500 per second.'
    because: "2L = 0.040 H each time."
  - do: ω_{0} = 2,500 rad/s each time.
    because: It depends on L and C, not on R.
  - do: "500 < 2,500 is underdamped, 2,500 = 2,500 is critically damped, and 6,500 > 2,500 is overdamped."
    because: Compare α with ω_{0}.
  a: "20 Ω: underdamped\n100 Ω: critically damped\n260 Ω: overdamped"
  check: The border is R = 2√{[[L|C]]} = 100 Ω, and 20 < 100 < 260.
- id: electrical-engineering/energy-storage-and-transients/second-order-rlc-and-resonance/ladder/rung-3-two-decays-at-once
  title: 'Rung 3: two decays at once'
  q: A series loop has R = 50 Ω, L = 50 mH and C = 125 μF. Find the two roots and the time constant of each decay. When both decays are present, which one is the last to fade?
  steps:
  - do: α = [[50|2 × 0.050]] = 500 per second, and ω_{0} = [[1|√{6.25 × 10⁻⁶}]] = 400 rad/s.
    because: LC = 0.050 × 125 × 10⁻⁶ = 6.25 × 10⁻⁶ s².
  - do: '√{500² − 400²} = √{90,000} = 300, so s = −500 ± 300: the roots are −200 and −800 per second.'
    because: α > ω_{0}, so both roots are real.
  - do: The time constants are [[1|200]] s = 5 ms and [[1|800]] s = 1.25 ms.
    because: e^{−200t} shrinks to 37% when 200t = 1, and so for 800.
  - do: After 5 ms, e^{−1} ≈ 37% of the slow part is left, and e^{−4} ≈ 2% of the fast part. The slow part is the last to fade.
    because: "5 ms is one time constant of the first and four of the second."
  a: |-
    s = −200 and s = −800 per second
    5 ms and 1.25 ms
    The slow one, 5 ms, is the last to fade
  check: The sum of the roots is −1,000 = −[[50|0.050]], and their product is 160,000 = 400². And 200 × 0.005 = 1 and 800 × 0.00125 = 1.
- id: electrical-engineering/energy-storage-and-transients/second-order-rlc-and-resonance/ladder/rung-4-the-whole-curve
  title: 'Rung 4: the whole curve'
  q: A series loop has a resistance of 44 Ω, a 12.5 mH coil, a 3.2 μF capacitor and an ideal supply, which has given 13.2 V for a long time. In one instant the supply drops to 1.5 V. Find the capacitor's voltage v(t) from that instant on. Does it ever go below 0 V?
  steps:
  - do: α = [[44|2 × 0.0125]] = 1,760 per second and ω_{0} = [[1|√{4 × 10⁻⁸}]] = 5,000 rad/s. So ω_{d} = √{5,000² − 1,760²} = 4,680 rad/s.
    because: LC = 0.0125 × 3.2 × 10⁻⁶ = 4 × 10⁻⁸ s². And α is below ω_{0}, so the loop is underdamped.
  - do: v(t) = 1.5 + e^{−1,760t}(A cos 4,680t + B sin 4,680t).
    because: It is the underdamped row of the table, and the capacitor ends at the supply's new voltage.
  - do: v(0⁺) = 13.2 gives 1.5 + A = 13.2, so A = 11.7.
    because: The capacitor had settled at the old 13.2 V, and its voltage cannot jump. At t = 0 the cosine is 1 and the sine is 0.
  - do: The slope at 0⁺ is −1,760A + 4,680B = 0, so B = [[1,760 × 11.7|4,680]] = 4.4.
    because: Use the product rule at t = 0. e^{−1,760t} has the slope −1,760 there, and the bracket is A. Then e^{−1,760t} is 1, and the bracket has the slope −4,680A sin 0 + 4,680B cos 0 = 4,680B. The sum is 0, because the slope of v is [[i|C]], and the inductor holds the current at 0 at the first instant.
  - do: The first low point comes at 4,680t = π, so t ≈ 0.671 ms. There v = 1.5 − 11.7e^{−1,760π/4,680} ≈ 1.5 − 11.7(0.3068) ≈ −2.09 V.
    because: With these A and B the cosine parts of the slope cancel. What is left is a negative constant times e^{−1,760t} sin 4,680t, which is next 0 when 4,680t = π. There the cosine is −1 and the sine is 0. Every later swing is smaller.
  a: |-
    v(t) = 1.5 + e^{−1,760t}(11.7 cos 4,680t + 4.4 sin 4,680t) V, with t in seconds
    Yes: it falls to about −2.09 V at 0.671 ms
  check: At t = 0 the formula gives 1.5 + 11.7 = 13.2 V, and its slope is −1,760 × 11.7 + 4,680 × 4.4 = −20,592 + 20,592 = 0. At the low point, 1,760 × 0.000671 ≈ 1.181 and e^{−1.181} ≈ 0.307, so v is about 3.59 V below 1.5 V. That is more than 1.5 V, so it passes 0.
- id: electrical-engineering/energy-storage-and-transients/second-order-rlc-and-resonance/ladder/rung-5-the-three-side-by-side
  title: 'Rung 5: the three side by side'
  q: A 500 Ω resistor, a 20 mH inductor and a 0.5 μF capacitor are all in parallel. Name the case. Then say what changes when R is raised to 1 kΩ.
  steps:
  - do: ω_{0} = [[1|√{0.020 × 0.5 × 10⁻⁶}]] = [[1|√{10⁻⁸}]] = 10,000 rad/s.
    because: The formula for ω_{0} is the same in parallel.
  - do: α = [[1|2RC]] = [[1|2 × 500 × 0.5 × 10⁻⁶]] = 2,000 per second.
    because: The three share one voltage, so this is the parallel case.
  - do: "2,000 < 10,000, so it is underdamped. With 1 kΩ, α falls to 1,000 per second."
    because: R sits underneath, so doubling it halves α.
  a: |-
    Underdamped
    With 1 kΩ the ringing dies away half as fast
  check: 'The ringing fades with the time constant [[1|α]] = 2RC: 2 × 500 × 0.5 × 10⁻⁶ = 0.5 ms, and with 1 kΩ it is 1 ms, twice as long.'
```

## Flash cards

```quarry-flash
- id: electrical-engineering/energy-storage-and-transients/second-order-rlc-and-resonance/flash/the-natural-frequency-of-an-lc
  q: The natural frequency of an LC loop?
  a: ω_{0} = [[1|√{LC}]] in radians per second.
- id: electrical-engineering/energy-storage-and-transients/second-order-rlc-and-resonance/flash/a-circuit-has-less-than
  q: A circuit has α above 0 and below ω_{0}. What can a sudden change set off?
  a: 'Ringing: the circuit is underdamped.'
- id: electrical-engineering/energy-storage-and-transients/second-order-rlc-and-resonance/flash/for-a-series-loop-and
  q: α for a series loop, and for a parallel circuit?
  a: '[[R|2L]] in series, and [[1|2RC]] in parallel.'
```
