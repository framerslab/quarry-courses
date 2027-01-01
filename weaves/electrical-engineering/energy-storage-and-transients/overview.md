---
id: f2d4bb6c-f5dd-51b1-9e09-4b973ddbc99e
slug: overview
title: Energy storage and transients
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/energy-storage-and-transients
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - capacitors-and-inductors
  - series-and-parallel-capacitors-and-inductors
  - switching-and-dc-steady-state
  - first-order-rc-and-rl-transients
  - second-order-rlc-and-resonance
  - resonance-curves-q-and-bandwidth
---

# Energy storage and transients

## The story

Resistors answer at once. Capacitors and inductors take time, because they store energy, and energy cannot arrive or leave in an instant. This unit starts with the two parts and their laws, then combines them in series and in parallel. It follows a circuit through the moment a switch moves, first with one storage part, where everything fades along one curve, and then with two, where the circuit can ring. It ends with a loop driven by a sine wave, and the frequency at which that loop answers most strongly.

## In picture-book words

```quarry-eli5
text: |-
  Fill a bucket from a tap, and the level climbs bit by bit. It cannot leap. Push a heavy wheel, and it gathers speed bit by bit. It cannot leap either. Two circuit parts are like that. A capacitor collects charge as a bucket collects water. An inductor keeps current going as a heavy wheel keeps turning.

  So when you flip a switch, a circuit with one of these parts needs time to settle. It moves fast at first and slowly near the end, the way a hot cup of tea cools. One number, the time constant, tells you how long that takes.

  Put both parts in one loop and something new can happen. They hand energy back and forth, like a swing going to and fro, until resistance has used it up.
visual:
  kind: vega_lite
  params:
    spec:
      title: Two ways to settle at 10 V
      data:
        values:
        - t: 0
          v: 0
        - t: 0.25
          v: 2.21
        - t: 0.5
          v: 3.93
        - t: 0.75
          v: 5.28
        - t: 1
          v: 6.32
        - t: 1.5
          v: 7.77
        - t: 2
          v: 8.65
        - t: 2.5
          v: 9.18
        - t: 3
          v: 9.5
        - t: 4
          v: 9.82
        - t: 5
          v: 9.93
        - t: 6
          v: 9.98
        - t: 7
          v: 9.99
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
          - t: 3.4
            v: 10.02
          - t: 3.8
            v: 10.61
          - t: 4.2
            v: 10.51
          - t: 4.8
            v: 9.91
          - t: 5.2
            v: 9.75
          - t: 5.8
            v: 9.91
          - t: 6.4
            v: 10.1
          - t: 7
            v: 10.05
      - mark: text
        data:
          values:
          - t: 1
            v: 6.32
            label: one part
          - t: 1.4
            v: 13.9
            label: both parts
        encoding:
          text:
            field: label
  caption: A capacitor's voltage after a 10 V supply is switched on. With one storage part it glides up to 10 V. With both, it can shoot past and swing around 10 V before it settles.
```

## The plan

```quarry-plan
know:
- 'Capacitor: i = C [[dv|dt]], and its voltage cannot jump.'
- 'Inductor: v = L [[di|dt]], and its current cannot jump.'
- 'DC steady state: a capacitor is a gap, and an inductor is a wire.'
- 'One storage part, constant sources, a finite R_{th} above 0: x(t) = x(∞) + [x(0⁺) − x(∞)] e^{−t/τ}, with τ = R_{th}C or [[L|R_{th}]].'
- 'R, L and C in one loop, or all side by side: ω_{0} = [[1|√{LC}]], and α against ω_{0} decides whether the circuit can ring.'
rebuild:
- The energy formulas. Rebuild them by adding up p = vi over time.
- The rules for series and parallel parts. Rebuild them from what the parts share.
- α = [[R|2L]] in series. Rebuild it by going around the loop and trying e^{st}.
- The bandwidth of a series loop, [[R|L]] in radians per second. Rebuild it from [[ω_{0}|Q]] with Q = [[ω_{0}L|R]].
sheet:
- W_{C} = [[1|2]]Cv² and W_{L} = [[1|2]]Li².
- 'Series: α = [[R|2L]], critical at R = 2√{[[L|C]]}. Parallel: α = [[1|2RC]].'
- 'Ringing: ω_{d} = √{ω_{0}² − α²}, fading as e^{−αt}.'
- 'Series loop: Q = [[ω_{0}L|R]] and Δf = [[f_{0}|Q]].'
- e^{−1} ≈ 0.368, e^{−2} ≈ 0.135, e^{−3} ≈ 0.050, e^{−5} ≈ 0.0067, ln 2 ≈ 0.693.
devices:
- A capacitor is a bucket. An inductor is a heavy wheel.
- 'At rest and switched on: C is a wire, L is a gap. Long after: they trade places.'
- 'Start, end, pace: three numbers make the curve.'
```

## Refreshers

```quarry-refresh
id: electrical-engineering/energy-storage-and-transients/refresh/rates-of-change-with-units
title: Rates of change with units
plain: '[[dv|dt]] says how fast v is changing at one instant. On a graph of v against t it is the slope. Where the graph is a straight line, the slope is the change in v divided by the time it took. Its unit is the unit of v for each second, so a voltage has a slope in volts per second (V/s) and a current has one in amperes per second (A/s).'
why: A slope compares two amounts, the rise and the time. Dividing them gives the rise for one second at that pace, even when the climb itself lasts only a few thousandths of a second.
steps:
- 'The problem: a voltage goes in a straight line from 1 V to 7 V in 2 ms. Find [[dv|dt]].'
- 'The change: 7 − 1 = 6 V, later value minus earlier value.'
- 'The time: 2 ms = 0.002 s, because milli means one thousandth.'
- '[[dv|dt]] = [[6 V|0.002 s]] = 3,000 V/s.'
- 'Check: at 3 V in each millisecond, 2 ms gives 6 V.'
tryit:
- id: electrical-engineering/energy-storage-and-transients/refresh/rates-of-change-with-units/try/a-current-falls
  q: A current falls in a straight line from 90 mA to 30 mA in 4 ms. Its slope?
  a: −15 A/s, because [[0.030 − 0.090|0.004]] = −15.
- id: electrical-engineering/energy-storage-and-transients/refresh/rates-of-change-with-units/try/a-voltage-rests
  q: A voltage stays at 24 V for 10 s. Its slope?
  a: "0 V/s, because it does not change."
counter:
- wrong: "6 V in 2 ms is a slope of 3 V/s."
  why: The time was left in milliseconds, so 3 is in volts per millisecond.
  right: "3 V/ms = 3,000 V/s."
tips:
- Write the time in seconds before you divide.
visual:
  kind: graph
  params:
    fn: line
    m: 3
    c: 1
    xr:
    - 0
    - 3
    yr:
    - 0
    - 10
    points:
    - - 0
      - 1
      - "0 ms, 1 V"
    - - 2
      - 7
      - "2 ms, 7 V"
  caption: 'Volts against milliseconds: the line climbs 3 V in each millisecond.'
```

```quarry-refresh
id: electrical-engineering/energy-storage-and-transients/refresh/exponential-decay-and-logarithms
title: Exponential decay and natural logarithms
plain: 'e is a number, about 2.718. A quantity that follows e^{−t/τ}, with τ a fixed time, is multiplied by e^{−1} ≈ 0.368 each time t grows by τ, so it shrinks by the same fraction in every equal stretch of time. The natural logarithm ln undoes the exponential: ln(e^{u}) = u. Use it to find a time.'
why: In e^{−(t + τ)/τ} the exponent is −t/τ − 1, and adding exponents multiplies powers. So one more τ always multiplies the value by e^{−1}, wherever you start. The slope of e^{−t/τ} is −[[1|τ]] times the value itself.
steps:
- 'The problem: solve 20e^{−t/4} = 4 for t.'
- 'Divide by 20, so that the exponential stands alone: e^{−t/4} = 0.2.'
- 'Take ln of both sides: −[[t|4]] = ln 0.2 = −ln 5 ≈ −1.609.'
- 'Multiply by −4: t = 4 ln 5 ≈ 6.44.'
- 'Check: e^{−6.44/4} = e^{−1.61} ≈ 0.2, and 20 × 0.2 = 4.'
tryit:
- id: electrical-engineering/energy-storage-and-transients/refresh/exponential-decay-and-logarithms/try/three-steps-down
  q: A voltage follows 100e^{−t/2} mV, with t in seconds. What is it at t = 6 s, to the nearest millivolt?
  a: "5 mV, because the exponent is −3 and 100e^{−3} ≈ 4.98."
- id: electrical-engineering/energy-storage-and-transients/refresh/exponential-decay-and-logarithms/try/half-life
  q: A current shrinks as e^{−t/6}, with t in milliseconds. After how long is half of it left?
  a: 'About 4.16 ms: e^{−t/6} = 0.5 gives t = 6 ln 2 ≈ 4.16.'
counter:
- wrong: ln(20e^{−t/4}) = 20 · (−[[t|4]]).
  why: The logarithm of a product is a sum, so the 20 does not stay in front.
  right: ln(20e^{−t/4}) = ln 20 − [[t|4]]. Dividing by 20 first avoids the question.
tips:
- ln of a number between 0 and 1 is negative, so the two minus signs cancel and the time comes out positive.
visual:
  kind: graph
  params:
    fn: exp
    a: 20
    b: -0.25
    h: 0
    k: 0
    xr:
    - 0
    - 16
    yr:
    - 0
    - 22
    points:
    - - 0
      - 20
      - "20"
    - - 4
      - 7.36
      - "7.36"
    - - 8
      - 2.71
      - "2.71"
  caption: "20e^{−t/4}: each time t grows by 4, the value is multiplied by about 0.368."
```

```quarry-refresh
id: electrical-engineering/energy-storage-and-transients/refresh/sine-waves-in-time
title: Sine waves in time
plain: 'y = A sin ωt swings between A and −A. A is its **amplitude**. ω (omega) is its angular frequency in radians per second. One full cycle is 2π radians, so the wave makes f = [[ω|2π]] cycles each second, and f is in hertz (Hz). A sine and a cosine of the same ω add up to one wave: a sin ωt + b cos ωt has the amplitude √{a² + b²}. The slope of sin ωt is ω cos ωt, and the slope of cos ωt is −ω sin ωt.'
why: A cosine is a sine moved by a quarter cycle, a right angle. So a and b act as the two legs of a right triangle, and the amplitude is its long side. In symbols, √{a² + b²} sin(ωt + φ) opens up into exactly those two terms when cos φ = [[a|√{a² + b²}]] and sin φ = [[b|√{a² + b²}]].
steps:
- 'The problem: find the amplitude and the frequency of 8 sin 300t + 15 cos 300t.'
- Both parts have ω = 300 rad/s, so they add up to one wave.
- 'Amplitude: √{8² + 15²} = √{64 + 225} = √{289} = 17.'
- 'Frequency: f = [[300|2π]] ≈ 47.7 Hz.'
- 'Check: at the moment when sin 300t = [[8|17]] and cos 300t = [[15|17]], the sum is [[64 + 225|17]] = 17. And 2π × 47.7 ≈ 300 rad/s.'
tryit:
- id: electrical-engineering/energy-storage-and-transients/refresh/sine-waves-in-time/try/a-wave-in-hertz
  q: The frequency of sin 1,000t, in hertz?
  a: About 159 Hz, because [[1,000|2π]] ≈ 159.
- id: electrical-engineering/energy-storage-and-transients/refresh/sine-waves-in-time/try/two-waves-added
  q: 'Two voltages add: 20 sin 50t volts and 21 cos 50t volts. What is the amplitude of the sum?'
  a: "29 V, because 20² + 21² = 841 = 29²."
counter:
- wrong: "8 sin 300t + 15 cos 300t has the amplitude 8 + 15 = 23."
  why: The two parts do not reach their tops at the same moment.
  right: √{8² + 15²} = 17.
tips:
- ω and f measure the same pace. ω is about 6.28 times f.
visual:
  kind: graph
  params:
    fn: sin
    A: 2
    w: 1
    phi: 0
    B: 0
    xr:
    - 0
    - 9
    yr:
    - -3
    - 3
    marks:
    - amplitude
    - period
  caption: A sine wave of amplitude 2. One cycle is 2π radians.
```

## Vocabulary

```quarry-vocab
- id: electrical-engineering/energy-storage-and-transients/term/capacitor
  term: capacitor
  plain: Two metal plates with an insulator between them. It holds charge, stores energy in an electric field, and carries a current only while its voltage changes.
  like: 'A bucket: water runs in, and the level climbs.'
  example: A 5 μF capacitor whose voltage climbs at 100 V/s carries 0.5 mA.
  visual:
    kind: note
    params:
      lines:
      - q = Cv
      - i = C [[dv|dt]]
      - W_{C} = [[1|2]]Cv²
    caption: Charge, current and energy of a capacitor.
- id: electrical-engineering/energy-storage-and-transients/term/capacitance
  term: capacitance
  plain: How much charge a capacitor holds for each volt across it, C = [[q|v]], measured in farads (F).
  like: How wide a bucket is.
  example: "9 μC of charge at 3 V means 3 μF."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Charge
        - "9 μC"
      - - Voltage
        - "3 V"
      - - Divide
        - "3 μF"
    caption: Charge divided by voltage.
- id: electrical-engineering/energy-storage-and-transients/term/inductor
  term: inductor
  plain: A coil of wire. It stores energy in a magnetic field. If its wire has no resistance, it has a voltage across it only while its current changes.
  like: 'A heavy wheel: a push speeds it up, and it keeps going.'
  example: A coil with a steady 3 A in it has no voltage across it, if its wire has no resistance.
  visual:
    kind: note
    params:
      lines:
      - v = L [[di|dt]]
      - W_{L} = [[1|2]]Li²
    caption: Voltage and energy of an inductor.
- id: electrical-engineering/energy-storage-and-transients/term/inductance
  term: inductance
  plain: How much voltage a coil shows for each ampere per second of change in its current, L, measured in henries (H).
  like: How heavy the wheel is.
  example: "50 mH with a current that changes at 20 A/s shows 1 V."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Inductance
        - "0.050 H"
      - - Slope of i
        - "20 A/s"
      - - Multiply
        - "1 V"
    caption: Inductance times the slope of the current.
- id: electrical-engineering/energy-storage-and-transients/term/dc-steady-state
  term: DC steady state
  plain: The state of a circuit with constant sources, long after the last switch moved, when no voltage and no current changes any more.
  like: A bucket whose level has stopped moving.
  example: A capacitor charged through a resistor from 7 V rests at 7 V, with no current.
  visual:
    kind: value_rows
    params:
      headings:
      - Part
      - Acts as
      rows:
      - - Capacitor
        - a gap
      - - Inductor
        - a wire
      focus: []
    caption: What the two storage parts act as once nothing changes.
- id: electrical-engineering/energy-storage-and-transients/term/transient
  term: transient
  plain: The passing change in a circuit's voltages and currents between one steady state and the next.
  like: The minutes in which a cup of tea cools to the temperature of the room.
  example: After a switch closes, a capacitor's climb from 0 V to 8 V is a transient.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Settled
        - "0 V"
      - - Transient
        - climbing
      - - Settled
        - "8 V"
    caption: The change between two settled states.
- id: electrical-engineering/energy-storage-and-transients/term/first-order-circuit
  term: first-order circuit
  plain: A circuit of resistors and sources that has one capacitor or one inductor once like parts are combined, where no ideal source fixes that capacitor's voltage or that inductor's current.
  like: One bucket with one tap.
  example: A supply that charges one capacitor through a resistor, with a second resistor across the capacitor, forms a first-order circuit.
  visual:
    kind: note
    params:
      lines:
      - 'One storage part: one decay'
      - e^{−t/τ}
    caption: One storage part gives one time constant.
- id: electrical-engineering/energy-storage-and-transients/term/time-constant
  term: time constant
  plain: The time τ in which the gap to the final value shrinks to e^{−1}, about 36.8%, of its size; R_{th}C with a capacitor, [[L|R_{th}]] with an inductor.
  like: How long a cup of tea takes to lose about 63% of its extra warmth.
  example: "20 kΩ with 150 μF gives τ = 3 s."
  visual:
    kind: value_rows
    params:
      headings:
      - Time
      - Gap left
      - Done
      rows:
      - - "1τ"
        - "36.8%"
        - "63.2%"
      - - "2τ"
        - "13.5%"
        - "86.5%"
      - - "3τ"
        - "5.0%"
        - "95.0%"
      - - "5τ"
        - "0.7%"
        - "99.3%"
      focus:
      - 1
    caption: The gap left and the change done.
- id: electrical-engineering/energy-storage-and-transients/term/natural-frequency
  term: natural frequency
  plain: The pace ω_{0} = [[1|√{LC}]], in radians per second, at which the voltage and the current of a capacitor and an inductor would swing if nothing resisted.
  like: The pace at which a swing goes back and forth when nobody pushes.
  example: "20 mH with 8 μF gives 2,500 rad/s, about 398 Hz."
  visual:
    kind: note
    params:
      lines:
      - ω_{0} = [[1|√{LC}]]
      - f_{0} = [[ω_{0}|2π]]
    caption: In radians per second, and in hertz.
- id: electrical-engineering/energy-storage-and-transients/term/ringing
  term: ringing
  plain: The swinging of a voltage or a current around its final value, smaller each time, after a change that leaves the circuit away from that value. It can happen only when α is above 0 and below ω_{0}.
  like: A bell that sounds on after one tap, and fades.
  example: With 28 Ω, 20 mH and 8 μF in series, a 10 V step first shoots up to 14 V.
  visual:
    kind: fntable
    params:
      in: t in ms
      out: v
      x:
      - 0
      - 1.3
      - 2.6
      - 3.9
      - 5.2
      "y":
      - "0 V"
      - "14.0 V"
      - "8.4 V"
      - "10.6 V"
      - "9.7 V"
    caption: Tops and bottoms around 10 V, each closer than the last.
- id: electrical-engineering/energy-storage-and-transients/term/critical-damping
  term: critical damping
  plain: The border between ringing and creeping, α = ω_{0}. From rest it is the quickest way to settle with no overshoot.
  like: A door closer set so that the door shuts soon and does not bang.
  example: "20 mH and 8 μF in series are critically damped by 100 Ω in the loop."
  visual:
    kind: note
    params:
      lines:
      - α = ω_{0}
      - 'Series: R = 2√{[[L|C]]}'
    caption: The resistance that ends the ringing.
- id: electrical-engineering/energy-storage-and-transients/term/resonance
  term: resonance
  plain: The strong answer of a circuit with an inductor and a capacitor when it is driven at its natural frequency. In a series loop it is the current that grows large.
  like: Small pushes on a swing, each one in time.
  example: A 2 V source drives 0.4 A through a 5 Ω loop at 398 Hz, and only 27 mA at twice that frequency.
  visual:
    kind: value_rows
    params:
      headings:
      - Drive at
      - Current
      rows:
      - - "200 Hz"
        - "0.027 A"
      - - "398 Hz"
        - "0.4 A"
      - - "700 Hz"
        - "0.033 A"
      focus:
      - 2
    caption: "20 mH, 8 μF and 5 Ω in series, driven by 2 V: the current peaks at 398 Hz."
- id: electrical-engineering/energy-storage-and-transients/term/quality-factor
  term: quality factor
  plain: The number Q that says how sharp a circuit's resonance is. For a series loop Q = [[ω_{0}L|R]], and it equals the peak frequency divided by the bandwidth.
  like: How long a bell sounds after one tap.
  example: A loop that peaks at 60 kHz with a bandwidth of 3 kHz has Q = 20.
  visual:
    kind: note
    params:
      lines:
      - Q = [[ω_{0}L|R]]
      - Q = [[f_{0}|Δf]]
    caption: Q from the parts, and Q from the curve.
- id: electrical-engineering/energy-storage-and-transients/term/bandwidth
  term: bandwidth
  plain: The distance between the two frequencies, one on each side of the peak, at which a series loop's current is [[1|√{2}]] ≈ 0.707 of its largest value.
  like: The width of a hill measured at about 71% of its height.
  example: Edges at about 58.5 kHz and 61.5 kHz make a bandwidth of 3 kHz.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Upper edge
        - "61.5 kHz"
      - - Lower edge
        - "58.5 kHz"
      - - Subtract
        - "3 kHz"
    caption: Upper edge minus lower edge.
```
