---
id: "24ea9eb2-87ac-5dcf-8103-29f4b83d1bf7"
slug: resonance-curves-q-and-bandwidth
title: Resonance curves, Q, and bandwidth
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/energy-storage-and-transients/resonance-curves-q-and-bandwidth
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Resonance curves, Q, and bandwidth

## In plain words

Push a swing in time with its own motion and small pushes build a large swing. Push at another pace and little happens. A series loop of resistor, inductor and capacitor answers a sine-wave voltage the same way. At low frequencies the capacitor holds the current down. At high frequencies the inductor does. At the natural frequency the two cancel, and only the resistor limits the current. Plot the size of the current against frequency and you get a hill with its top there. One number, the **quality factor**, written Q, says how sharp the hill is. The width of the hill at about 71% of its height is the **bandwidth**.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Current in amperes, 2 V source
    data:
      values:
      - f: 200
        i: 0.027
      - f: 250
        i: 0.041
      - f: 300
        i: 0.069
      - f: 325
        i: 0.095
      - f: 345
        i: 0.132
      - f: 360
        i: 0.179
      - f: 370
        i: 0.227
      - f: 378
        i: 0.279
      - f: 385
        i: 0.334
      - f: 392
        i: 0.383
      - f: 398
        i: 0.4
      - f: 404
        i: 0.383
      - f: 411
        i: 0.336
      - f: 418
        i: 0.285
      - f: 427
        i: 0.231
      - f: 440
        i: 0.178
      - f: 455
        i: 0.139
      - f: 475
        i: 0.108
      - f: 500
        i: 0.085
      - f: 550
        i: 0.06
      - f: 600
        i: 0.047
      - f: 700
        i: 0.033
    encoding:
      x:
        field: f
        type: quantitative
        title: frequency (Hz)
      "y":
        field: i
        type: quantitative
        title: amperes
        scale:
          domain:
          - 0
          - 0.45
    layer:
    - mark: line
    - mark: line
      data:
        values:
        - f: 200
          i: 0.026
        - f: 250
          i: 0.038
        - f: 300
          i: 0.057
        - f: 340
          i: 0.078
        - f: 370
          i: 0.094
        - f: 398
          i: 0.1
        - f: 430
          i: 0.093
        - f: 470
          i: 0.077
        - f: 520
          i: 0.059
        - f: 580
          i: 0.046
        - f: 640
          i: 0.038
        - f: 700
          i: 0.032
    - mark: text
      data:
        values:
        - f: 427
          i: 0.231
          label: "5 Ω"
        - f: 370
          i: 0.094
          label: "20 Ω"
      encoding:
        text:
          field: label
caption: "20 mH and 8 μF with two resistances. With 5 Ω, Q is 10 and the hill reaches 0.4 A. With 20 Ω, Q is 2.5 and it reaches 0.1 A. Both peak at 398 Hz."
```

![Current in amperes, 2 V source. amperes by frequency (Hz). Solid line: from 0.027 at 200 up to 0.4 at 398 and down to 0.033 at 700. Dashed line: from 0.026 at 200 up to 0.1 at 398 and down to 0.032 at 700. Marked: 5 Ω and 20 Ω.](./assets/diagrams/resonance-curves-q-and-bandwidth-picture-1.svg)

## Why it works

Let the current be i = I sin ωt. The resistor's voltage is RI sin ωt. The inductor's is L [[di|dt]] = ωLI cos ωt. The capacitor's is −[[I|ωC]] cos ωt, because C times its slope has to give i back. The last two pull opposite ways at every instant, and what is left of them is (ωL − [[1|ωC]])I cos ωt. A sine and a cosine of one frequency add up like the two legs of a right triangle, and the long side is the size of the source's voltage. The cosine part is 0 when ωL = [[1|ωC]], which is ω = [[1|√{LC}]].

## The rule

Drive a series loop with a sine wave of amplitude V at ω radians per second. Once the transient has died away, the current is a sine wave of the same frequency, with amplitude I = [[V|√{R² + X²}]], where X = ωL − [[1|ωC]], in ohms. It is largest at ω_{0} = [[1|√{LC}]], where I = [[V|R]]. The quality factor is Q = [[ω_{0}L|R]] = [[ω_{0}|2α]]. The bandwidth, between the two frequencies where I is [[1|√{2}]] ≈ 0.707 of its peak, is Δf = [[f_{0}|Q]] in hertz, or [[R|L]] in radians per second. At ω_{0} the inductor and the capacitor each have a voltage of amplitude QV.

## How to do it

1. Find ω_{0} = [[1|√{LC}]] and f_{0} = [[ω_{0}|2π]].
2. Find Q = [[ω_{0}L|R]], with R the whole resistance of the loop, the coil's own included.
3. The top of the hill is at f_{0}, and its height is [[V|R]].
4. The bandwidth is [[f_{0}|Q]]. When Q is about 10 or more, the two edges lie close to f_{0} − [[Δf|2]] and f_{0} + [[Δf|2]].
5. For the current at any other frequency, find X = ωL − [[1|ωC]] first, then I = [[V|√{R² + X²}]].

## Worked example

```quarry-example
id: electrical-engineering/energy-storage-and-transients/resonance-curves-q-and-bandwidth/example
title: The hill of one loop
q: A series loop has L = 20 mH, C = 8 μF and a whole resistance of 5 Ω. A sine-wave source of amplitude 2 V drives it. Find the frequency of the peak, the current there, Q, the bandwidth, and the capacitor's voltage at the peak.
steps:
- do: ω_{0} = [[1|√{1.6 × 10⁻⁷}]] = 2,500 rad/s, and f_{0} = [[2,500|2π]] ≈ 398 Hz.
  because: The peak is at the natural frequency.
- do: 'Peak current: [[2 V|5 Ω]] = 0.4 A.'
  because: At ω_{0} the inductor and the capacitor cancel, and only R is left.
- do: Q = [[ω_{0}L|R]] = [[2,500 × 0.020|5]] = [[50|5]] = 10.
  because: ω_{0}L is 50 Ω.
- do: 'Bandwidth: Δf = [[398|10]] ≈ 39.8 Hz.'
  because: The peak's frequency divided by Q.
- do: 'The capacitor''s voltage: QV = 10 × 2 V = 20 V.'
  because: The peak current times [[1|ω_{0}C]] = 50 Ω, and 0.4 × 50 = 20.
a: |-
  f_{0} ≈ 398 Hz
  0.4 A at the peak
  Q = 10
  Bandwidth ≈ 39.8 Hz
  20 V across the capacitor, ten times the source
check: '[[R|L]] = [[5|0.020]] = 250 rad/s, and [[250|2π]] ≈ 39.8 Hz. And 0.4 A × 5 Ω = 2 V, the whole source, and across the capacitor 0.4 A × 50 Ω = 20 V.'
```

## The trap

Reading "the two cancel" as "each is zero". At the peak the inductor's and the capacitor's voltages are equal and opposite, so together they make 0, but each one is Q times the source. With Q = 50, a 10 V source puts 500 V across the capacitor. That can kill, and it is far above this course's 24 V bench limit, so keep the loops of this lesson on paper.

## Other ways to see it

```quarry-ways
- label: As a hill
  text: Cut the resistance to a quarter. The top of the hill rises to four times the height, the foot of the hill hardly moves, and so the hill gets narrower. A high Q picks out one narrow band of frequencies and turns the others down.
- label: As ringing
  text: Put a wire in the source's place and the energy left in the loop rings, as long as Q is above ½. A loop with a high Q loses a small share of its energy in each cycle, so it rings for many cycles. After about Q cycles the swing has shrunk to about 4% of its size, so you can count the cycles to judge a high Q.
  visual:
    kind: value_rows
    params:
      headings:
      - Q
      - Hill
      - Ringing
      rows:
      - - high
        - narrow
        - many cycles
      - - low, above ½
        - wide
        - few cycles
      - - ½ or less
        - very wide
        - none
      focus: []
    caption: One number describes the hill and the ringing. The hill's width is compared with the frequency of its peak.
```

## Common mistakes

```quarry-counter
- wrong: More resistance in the series loop makes the peak sharper.
  why: R is underneath in Q = [[ω_{0}L|R]] and on top in the bandwidth [[R|L]].
  right: More resistance in the loop makes the hill lower and wider.
- wrong: A loop with Q = 20 at 60 kHz has a bandwidth of 60 × 20 = 1,200 kHz.
  why: A higher Q is a narrower hill, so the bandwidth is f_{0} divided by Q.
  right: '[[60 kHz|20]] = 3 kHz.'
```

## Tips

- Q has no unit: it is ohms divided by ohms.
- Memory cue, for one L, one C and one source: high Q, high and narrow hill, long ringing.
- The 0.707 points are also called the half-power points, because 0.707² ≈ 0.5 and the resistor's power goes as I².

## Reminders

```quarry-remind
- skill: Second-order RLC and resonance
  text: ω_{0} = [[1|√{LC}]] is the pace at which the loop would swing with no resistance, and α = [[R|2L]] says how fast the swing of a series loop dies away.
- skill: Sine waves in time
  text: The slope of sin ωt is ω cos ωt, and the slope of −cos ωt is ω sin ωt. A wave a sin ωt + b cos ωt has the amplitude √{a² + b²}.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/energy-storage-and-transients/resonance-curves-q-and-bandwidth/ladder/rung-1-q-from-the-parts
  title: 'Rung 1: Q from the parts'
  q: A series loop has R = 4 Ω, L = 5 mH and C = 0.5 μF. Find f_{0}, Q and the bandwidth.
  steps:
  - do: LC = 2.5 × 10⁻⁹ s², so ω_{0} = [[1|5 × 10⁻⁵]] = 20,000 rad/s and f_{0} ≈ 3,183 Hz.
    because: √{2.5 × 10⁻⁹} = 5 × 10⁻⁵.
  - do: Q = [[20,000 × 0.005|4]] = [[100|4]] = 25.
    because: Q = [[ω_{0}L|R]].
  - do: Δf = [[3,183|25]] ≈ 127 Hz.
    because: Δf = [[f_{0}|Q]].
  a: |-
    f_{0} ≈ 3,183 Hz
    Q = 25
    Bandwidth ≈ 127 Hz
  check: '[[1|ω_{0}C]] = [[1|20,000 × 0.5 × 10⁻⁶]] = 100 Ω, the same as ω_{0}L, as it must be at the peak. And [[R|L]] = 800 rad/s, which is [[800|2π]] ≈ 127 Hz, and 20,000 ÷ 800 = 25.'
- id: electrical-engineering/energy-storage-and-transients/resonance-curves-q-and-bandwidth/ladder/rung-2-q-from-a-measured-curve
  title: 'Rung 2: Q from a measured curve'
  q: The current in a series loop, driven by a sine wave of fixed amplitude, peaks at 60.0 kHz. To the nearest 0.1 kHz, it is 0.707 of the peak at 58.5 kHz and at 61.5 kHz. Find the bandwidth and Q.
  steps:
  - do: Δf = 61.5 − 58.5 = 3 kHz.
    because: The bandwidth is the distance between the two 0.707 points.
  - do: Q = [[f_{0}|Δf]] = [[60|3]] = 20.
    because: Solve Δf = [[f_{0}|Q]] for Q.
  a: "3 kHz and Q = 20"
  check: "60 kHz ÷ 20 = 3 kHz, the distance between the edges. The edges also fit the peak: in a series loop it lies at the square root of their product, and √{58.5 × 61.5} ≈ 60.0 kHz."
- id: electrical-engineering/energy-storage-and-transients/resonance-curves-q-and-bandwidth/ladder/rung-3-half-the-resistance
  title: 'Rung 3: half the resistance'
  q: The resistance of a series loop is cut in half, and nothing else changes. What happens to f_{0}, the peak current, Q and the bandwidth?
  steps:
  - do: f_{0} stays the same.
    because: It depends on L and C only.
  - do: The peak current [[V|R]] and Q = [[ω_{0}L|R]] both double.
    because: R is underneath in both.
  - do: The bandwidth, [[R|L]] in radians per second, is cut in half.
    because: R is on top.
  a: |-
    f_{0} is unchanged
    The peak current and Q double
    The bandwidth halves
  check: 'Q times the bandwidth in hertz is f_{0}: 2 times as much and [[1|2]] as much give 1 times as much, so f_{0} has not moved. And at the peak, the same volts across half the ohms drive twice the amperes.'
- id: electrical-engineering/energy-storage-and-transients/resonance-curves-q-and-bandwidth/ladder/rung-4-away-from-the-peak
  title: 'Rung 4: away from the peak'
  q: Drive the loop of the worked example (5 Ω, 20 mH, 8 μF, 2 V) at 5,000 rad/s, twice its natural frequency. Find the amplitude of the current.
  steps:
  - do: ωL = 5,000 × 0.020 = 100 Ω, and [[1|ωC]] = [[1|5,000 × 8 × 10⁻⁶]] = 25 Ω.
    because: Doubling ω doubles the first and halves the second.
  - do: X = 100 − 25 = 75 Ω.
    because: The two work against each other.
  - do: I = [[2|√{5² + 75²}]] = [[2|√{5,650}]] ≈ 0.0266 A = 26.6 mA.
    because: R and X combine like the legs of a right triangle.
  a: About 26.6 mA, against 400 mA at the peak
  check: X is so much larger than R that I is close to [[2|75]] ≈ 0.0267 A.
- id: electrical-engineering/energy-storage-and-transients/resonance-curves-q-and-bandwidth/ladder/rung-5-a-loop-to-order
  title: 'Rung 5: a loop to order'
  q: A series loop has to peak at 10 kHz with a bandwidth of 400 Hz. The inductor is 2 mH. Find Q, the whole resistance R, and C.
  steps:
  - do: Q = [[10,000|400]] = 25.
    because: Q = [[f_{0}|Δf]].
  - do: ω_{0} = 2π × 10,000 ≈ 62,832 rad/s, so ω_{0}L ≈ 125.7 Ω and R = [[125.7|25]] ≈ 5.03 Ω.
    because: Solve Q = [[ω_{0}L|R]] for R.
  - do: C = [[1|ω_{0}²L]] = [[1|(62,832)² × 0.002]] ≈ 1.27 × 10⁻⁷ F = 0.127 μF.
    because: Square ω_{0} = [[1|√{LC}]] and solve for C.
  a: |-
    Q = 25
    R ≈ 5.03 Ω, the coil's own resistance included
    C ≈ 0.127 μF
  check: With R before rounding, 5.0265 Ω, [[R|L]] = [[5.0265|0.002]] ≈ 2,513 rad/s, and [[2,513|2π]] ≈ 400 Hz. And [[1|2π√{0.002 × 0.127 × 10⁻⁶}]] ≈ 10.0 kHz.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/energy-storage-and-transients/resonance-curves-q-and-bandwidth/flash/what-limits-the-current-in-a
  q: What limits the current in a series loop at its peak?
  a: 'Only the resistance: I = [[V|R]].'
- id: electrical-engineering/energy-storage-and-transients/resonance-curves-q-and-bandwidth/flash/q-of-a-series-loop
  q: Q of a series loop?
  a: Q = [[ω_{0}L|R]].
- id: electrical-engineering/energy-storage-and-transients/resonance-curves-q-and-bandwidth/flash/a-series-loop-with-q-30
  q: A series loop with Q = 30 is driven by 0.5 V at its peak. How large is the capacitor's voltage?
  a: "15 V, because it is Q times the source: 30 × 0.5 = 15."
```
