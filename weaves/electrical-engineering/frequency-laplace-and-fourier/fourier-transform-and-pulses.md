---
id: d73950cc-2a04-5362-80b4-0c7f76c660f3
slug: fourier-transform-and-pulses
title: Pulses and the Fourier transform
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/frequency-laplace-and-fourier/fourier-transform-and-pulses
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Pulses and the Fourier transform

## In plain words

Clap once and you make a sound with no clear pitch: it holds a little of very many frequencies. A wave that repeats has separate harmonics, but a single pulse never repeats, so what does it have? Let a short pulse repeat, and then move the repeats farther and farther apart. The harmonics are [[1|T]] apart, so as the period T grows they crowd together. When the next repeat never comes, the bars have merged into one unbroken curve with a value at every frequency. That curve is the **Fourier transform** of the pulse. It shows how much bandwidth a circuit needs to pass the pulse without spoiling its shape. The rule to remember is a trade: for pulses of one shape, the shorter the pulse, the wider its spread of frequencies.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: '|X| of two 5 V pulses, in μV·s'
    data:
      values:
      - f: 0
        x: 10
      - f: 50
        x: 9.84
      - f: 100
        x: 9.35
      - f: 150
        x: 8.58
      - f: 200
        x: 7.57
      - f: 250
        x: 6.37
      - f: 300
        x: 5.05
      - f: 350
        x: 3.68
      - f: 400
        x: 2.34
      - f: 450
        x: 1.09
      - f: 500
        x: 0
      - f: 550
        x: 0.89
      - f: 600
        x: 1.56
      - f: 650
        x: 1.98
      - f: 700
        x: 2.16
      - f: 750
        x: 2.12
      - f: 800
        x: 1.89
      - f: 850
        x: 1.51
      - f: 900
        x: 1.04
      - f: 950
        x: 0.52
      - f: 1000
        x: 0
      - f: 1050
        x: 0.47
      - f: 1100
        x: 0.85
      - f: 1150
        x: 1.12
      - f: 1200
        x: 1.26
    encoding:
      x:
        field: f
        type: quantitative
        title: frequency (kHz)
      "y":
        field: x
        type: quantitative
        title: μV·s
        scale:
          domain:
          - 0
          - 11
    layer:
    - mark: line
    - mark:
        type: line
        strokeDash:
        - 4
        - 3
      data:
        values:
        - f: 0
          x: 5
        - f: 50
          x: 4.98
        - f: 100
          x: 4.92
        - f: 150
          x: 4.82
        - f: 200
          x: 4.68
        - f: 250
          x: 4.5
        - f: 300
          x: 4.29
        - f: 350
          x: 4.05
        - f: 400
          x: 3.78
        - f: 450
          x: 3.49
        - f: 500
          x: 3.18
        - f: 550
          x: 2.86
        - f: 600
          x: 2.52
        - f: 650
          x: 2.18
        - f: 700
          x: 1.84
        - f: 750
          x: 1.5
        - f: 800
          x: 1.17
        - f: 850
          x: 0.85
        - f: 900
          x: 0.55
        - f: 950
          x: 0.26
        - f: 1000
          x: 0
        - f: 1050
          x: 0.24
        - f: 1100
          x: 0.45
        - f: 1150
          x: 0.63
        - f: 1200
          x: 0.78
    - mark: text
      data:
        values:
        - f: 200
          x: 7.57
          label: "2 μs long"
        - f: 100
          x: 4.92
          label: "1 μs long"
      encoding:
        text:
          field: label
caption: 'The worked example''s flat pulse (solid) and one half as long (dashed). The short pulse has half the area, and its first zero is at 1,000 kHz in place of 500 kHz: half as long, twice as wide.'
```

![|X| of two 5 V pulses, in μV·s. μV·s by frequency (kHz). Solid line: from 10 at 0 down to 0 at 500, up to 2.16 at 700, down to 0 at 1000 and up to 1.26 at 1200. Dashed line: from 5 at 0 down to 0 at 1000 and up to 0.78 at 1200. Marked: 2 μs long and 1 μs long.](./assets/diagrams/fourier-transform-and-pulses-picture-1.svg)

## Why it works

For harmonic n, a_{n} − jb_{n} is [[2|T]] times the integral of x(t)e^{−jnω_{0}t} over one period. For a pulse that fits inside one period, that integral does not depend on T at all, except through the frequency nω_{0} at which you read it. Call it X(jω). So one curve X serves every repeat rate. T decides where you read it, and the factor [[2|T]] how large the harmonics come out. The trade follows from the same integral. Play the pulse twice as fast, and it lines up with each test tone the way the old pulse lined up with a tone of half that frequency.

## The rule

The Fourier transform of x(t) is X(jω) = ∫_{−∞}^{∞} x(t)e^{−jωt} dt, for a signal that is short or dies away fast enough for the integral to settle. Its unit is volts times seconds, and X at ω = 0 is the area under the pulse. A flat pulse of height A and width W has |X| = AW times the size of [[sin πfW|πfW]], which is first 0 at f = [[1|W]]. Repeat a pulse every T, without overlap, and harmonic n has the amplitude [[2|T]]|X| read at nf_{0}. For a stable linear circuit whose parts keep their values, the output's transform is H(jω)X(jω).

## How to do it

1. Find the area under the pulse. That is X at frequency 0.
2. Find the width W. For a flat pulse the main part of the spectrum ends at f = [[1|W]].
3. For the size at another frequency, put f into the formula for the flat pulse, with πfW in radians.
4. To see what a circuit does, multiply |X| by the gain at each frequency.
5. For a pulse that repeats, read the curve at f_{0}, 2f_{0}, 3f_{0} and multiply by [[2|T]].

## Worked example

```quarry-example
id: electrical-engineering/frequency-laplace-and-fourier/fourier-transform-and-pulses/example
title: The spread of a single pulse
q: A sensor sends one flat pulse, 5 V high and 2 μs long. Find X at frequency 0, the first frequency at which X is 0, and how far down X is at 250 kHz, in decibels, compared with frequency 0.
steps:
- do: X at frequency 0 is 5 V · 2 μs = 10 μV·s.
  because: It is the area under the pulse.
- do: The first zero is at 1 ÷ 2 μs = 500 kHz.
  because: sin πfW is first 0, after f = 0, when fW = 1.
- do: At 250 kHz, πfW = π · 0.5 = [[π|2]]. The factor is sin [[π|2]] ÷ [[π|2]] = [[2|π]] ≈ 0.637.
  because: fW = 250,000 · 0.000002 = 0.5.
- do: "20 log_{10} 0.637 ≈ −3.9 dB."
  because: X is a voltage times a time, so the ratio takes the 20.
a: "10 μV·s, 500 kHz, and about 3.9 dB down at 250 kHz"
check: A 500 kHz tone completes exactly one cycle in 2 μs, so its product with the flat pulse averages to 0. A 250 kHz tone completes half a cycle. Line its upper half up with the pulse, and the average of that half is [[2|π]] of its peak.
```

## The trap

Judging the bandwidth from how often a pulse comes. A 2 μs pulse sent once a second needs as wide a circuit as one sent a thousand times a second. The width of the pulse sets how far its spectrum spreads. The repeat rate sets how close together the harmonics lie and how large they are, but not how far they reach.

## Other ways to see it

```quarry-ways
- label: As a slower and slower repeat
  text: Repeat a 1 ms pulse every 4 ms and its harmonics lie 250 Hz apart. Repeat it every 100 ms and they lie 10 Hz apart. The bars get closer and lower, but the outline that they trace keeps its shape, because the outline belongs to the pulse and not to the repeating.
  visual:
    kind: value_rows
    params:
      headings:
      - Repeats every
      - Bars lie apart
      rows:
      - - "4 ms"
        - "250 Hz"
      - - "10 ms"
        - "100 Hz"
      - - "100 ms"
        - "10 Hz"
      - - never
        - unbroken curve
      focus:
      - 4
    caption: The spacing of the harmonics is 1 ÷ T. It shrinks to nothing as the repeats move apart.
- label: As the Laplace transform on one line
  text: Take a signal that is 0 before t = 0 and then fades fast enough for the Laplace integral to settle at s = jω. Its Fourier transform is its Laplace transform with s = jω. A fade e^{−5t} that starts at t = 0 has [[1|s + 5]], so its Fourier transform is [[1|5 + jω]]. You have met that curve as the shape of a one-pole low-pass filter.
```

## Common mistakes

```quarry-counter
- wrong: A shorter pulse is a smaller signal, so it needs less bandwidth.
  why: Its area is smaller, but its spectrum spreads farther before it dies out.
  right: Half the length needs twice the bandwidth.
- wrong: '|X| = 10 μV·s at some frequency means that a tone of 10 μV is there.'
  why: 'A single pulse has no bar at any one frequency. X is voltage times time, a density: how much there is for each hertz of width.'
  right: 'Only a repeating pulse has tones with a size in volts: [[2|T]] times |X|.'
```

## Tips

- Width sets the spread, and the repeat rate sets the spacing.
- Sharp edges need high frequencies. The spectrum of a smooth hump dies out faster at high frequencies than that of a flat pulse of the same length.
- Rise time times bandwidth is about 0.35 for one RC stage.

## Reminders

```quarry-remind
- skill: Fourier series and harmonic spectra
  text: A repeating wave has harmonics at n times [[1|T]], each with the amplitude √{a_{n}² + b_{n}²}.
- skill: Euler's formula
  text: e^{−jωt} = cos ωt − j sin ωt, so one integral with e^{−jωt} does the work of the cosine and the sine integrals together.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/frequency-laplace-and-fourier/fourier-transform-and-pulses/ladder/rung-1-spacing-and-spread
  title: 'Rung 1: spacing and spread'
  q: A flat pulse 1 ms wide repeats every 8 ms. How far apart are the harmonics, and which is the first harmonic that is missing?
  steps:
  - do: The harmonics are 1 ÷ 8 ms = 125 Hz apart.
    because: The period sets the spacing.
  - do: The curve is first 0 at 1 ÷ 1 ms = 1,000 Hz, and 1,000 ÷ 125 = 8. The eighth harmonic is missing.
    because: The width of the pulse sets the zeros, and harmonic 8 falls on the first one.
  a: "125 Hz apart; the eighth harmonic is missing"
  check: The pulse is on for D = [[1|8]] of the time, and sin nπD is 0 at n = 8.
- id: electrical-engineering/frequency-laplace-and-fourier/fourier-transform-and-pulses/ladder/rung-2-a-fade-that-starts-at-0
  title: 'Rung 2: a fade that starts at 0'
  q: x(t) = 4e^{−200t} V for t > 0 and 0 V before. Find X(jω), its value at ω = 0, and the frequency in hertz at which |X| is 3 dB lower.
  steps:
  - do: X(jω) = [[4|200 + jω]].
    because: The Laplace transform is [[4|s + 200]], the signal starts at t = 0 and fades, so put s = jω.
  - do: At ω = 0 it is 4 ÷ 200 = 0.02 V·s.
    because: That is the area under the fade.
  - do: '|X| is 3 dB lower at ω = 200 rad/s, which is 200 ÷ 2π ≈ 31.8 Hz.'
    because: There the two parts of 200 + jω are equal, as at a cutoff frequency.
  a: X(jω) = [[4|200 + jω]], 0.02 V·s, about 31.8 Hz
  check: At ω = 200 rad/s the size is 4 ÷ √{200² + 200²} = [[0.02|√{2}]] V·s, which is 0.707 of the value at ω = 0, or 3 dB less.
- id: electrical-engineering/frequency-laplace-and-fourier/fourier-transform-and-pulses/ladder/rung-3-from-the-curve-to-the-harmonics
  title: 'Rung 3: from the curve to the harmonics'
  q: A flat pulse 6 V high and 1 ms wide repeats every 5 ms. Use its transform to find the amplitude of the fundamental.
  steps:
  - do: AW = 6 V · 1 ms = 0.006 V·s and f_{0} = 1 ÷ 5 ms = 200 Hz.
    because: These are the area under one pulse and the first frequency at which the curve is read.
  - do: At 200 Hz, πfW = 0.2π ≈ 0.6283, and [[sin 0.6283|0.6283]] ≈ 0.9355. So |X| ≈ 0.005613 V·s.
    because: fW = 200 · 0.001 = 0.2. The angle is in radians.
  - do: The amplitude is [[2|0.005]] · 0.005613 ≈ 2.25 V.
    because: Harmonic n has [[2|T]] times |X| at its own frequency.
  a: About 2.25 V
  check: The formula for repeated pulses gives [[2 · 6|π]] sin 0.2π ≈ 3.82 · 0.588 ≈ 2.25 V.
- id: electrical-engineering/frequency-laplace-and-fourier/fourier-transform-and-pulses/ladder/rung-4-how-fast-an-edge-can-be
  title: 'Rung 4: how fast an edge can be'
  q: A step passes through one RC low-pass stage. Its rise time is the time from 10% to 90% of the final value, and it must be at most 70 ns. What is the lowest cutoff frequency that will do?
  steps:
  - do: With v = V(1 − e^{−t/RC}), 10% is reached at t = −RC ln 0.9 and 90% at t = −RC ln 0.1.
    because: Set 1 − e^{−t/RC} to 0.1 and then to 0.9, and take logarithms.
  - do: The rise time is RC(ln 0.9 − ln 0.1) = RC ln 9 ≈ 2.2RC.
    because: Subtract the first time from the second.
  - do: Since RC = [[1|2πf_{c}]], the rise time is [[ln 9|2πf_{c}]] ≈ [[0.35|f_{c}]].
    because: ln 9 ÷ 2π ≈ 0.350.
  - do: f_{c} ≥ 0.35 ÷ 70 ns = 5 MHz.
    because: A higher cutoff gives a shorter rise time.
  a: About 5 MHz
  check: At 5 MHz, RC = 1 ÷ (2π · 5 × 10^{6}) ≈ 31.8 ns, and 2.2 · 31.8 ≈ 70 ns.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/frequency-laplace-and-fourier/fourier-transform-and-pulses/flash/what-does-a-single-pulse-have
  q: What does a single pulse have in place of harmonics?
  a: 'One unbroken curve over all frequencies: its Fourier transform.'
- id: electrical-engineering/frequency-laplace-and-fourier/fourier-transform-and-pulses/flash/a-pulse-is-made-half-as
  q: A flat pulse is made half as long. What happens to its spectrum?
  a: 'It spreads twice as wide: the first zero moves to twice the frequency.'
- id: electrical-engineering/frequency-laplace-and-fourier/fourier-transform-and-pulses/flash/x-at-frequency-0-tells-you
  q: X at frequency 0 tells you what about a pulse?
  a: The area under it, in volts times seconds.
```
