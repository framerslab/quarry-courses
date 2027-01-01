---
id: e4f1c489-85c4-56c0-8c72-6e377b623ec8
slug: overview
title: Frequency response, Laplace, and Fourier
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/frequency-laplace-and-fourier
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - gain-in-decibels
  - transfer-functions-and-bode-plots
  - straight-line-bode-sketches
  - passive-and-active-filters
  - band-pass-and-band-stop-filters
  - laplace-transforms-and-partial-fractions
  - laplace-s-domain-and-poles-zeros
  - fourier-series-and-spectra
  - fourier-transform-and-pulses
---

# Frequency response, Laplace, and Fourier

## The story

This unit asks how a circuit treats each frequency, and what that says about any signal. It starts with gain in decibels, the transfer function and the Bode plot, and shows how to draw one with straight lines. Then it builds filters: low-pass and high-pass from two parts, band-pass and band-stop from three. The Laplace transform comes next. It turns a circuit's equations into algebra, and its poles show whether a circuit fades, rings or runs away. The unit ends with Fourier's idea that a repeating wave is a sum of sinusoids, and with the unbroken spectrum of a single pulse.

## In picture-book words

```quarry-eli5
text: |-
  White light holds every color. A prism spreads the colors out, so that you can see how much of each is there. A piece of red glass lets the red through and holds back the rest. This unit gives you a prism and a set of colored glasses for voltages.

  The colors of a voltage are its frequencies. **Fourier's method** is the prism: it splits a wave into pure tones, each with its own size. A **filter** is the glass: it lets some tones through and turns the others down. A **Bode plot** is the label on the glass. It says how much of each tone gets through, and how far its peaks are shifted.

  A circuit also has motions of its own, as a bell has its own note. The **Laplace transform** finds them. It tells you whether the circuit, once disturbed, settles down, rings for a while, or runs away.
visual:
  kind: vega_lite
  params:
    spec:
      title: Three tones through a low-pass
      data:
        values:
        - f: "100 Hz"
          v: 1
          side: in
        - f: "100 Hz"
          v: 0.98
          side: out
        - f: "1 kHz"
          v: 1
          side: in
        - f: "1 kHz"
          v: 0.45
          side: out
        - f: "10 kHz"
          v: 1
          side: in
        - f: "10 kHz"
          v: 0.05
          side: out
      mark: bar
      encoding:
        x:
          field: f
          type: nominal
          title: tone
          sort:
          - "100 Hz"
          - "1 kHz"
          - "10 kHz"
        "y":
          field: v
          type: quantitative
          title: volts
          scale:
            domain:
            - 0
            - 1.2
          stack: null
        color:
          field: side
          type: nominal
        xOffset:
          field: side
  caption: Three tones of 1 V go into a filter that keeps low tones, with its cutoff at 500 Hz. The low one comes out nearly whole, the middle one at less than half, and the high one almost gone.
```

## The plan

```quarry-plan
know:
- A voltage gain g is 20 log_{10} g decibels, and the decibels of stages in a chain add, when each is measured with the next one connected.
- 'In steady state H(jω) is the output phasor divided by the input phasor: its size is the gain and its angle is the phase shift.'
- 'One resistor and one capacitor, with nothing else on the output: f_{c} = [[1|2πRC]]. The gain is 3 dB down there. Far into the tones that it turns down, it falls by about 20 dB for each decade.'
- In terms of s the impedances are R, sL and [[1|sC]], when nothing is stored at the start.
- A circuit is stable when every pole of H(s) has a negative real part and the top's power of s is no higher than the bottom's.
- A repeating wave is its average plus harmonics at whole-number multiples of its frequency.
rebuild:
- The 20 in decibels. Rebuild it from power, which goes as the square of the voltage.
- The cutoff frequency. Rebuild it by asking where the capacitor's reactance has the size of the resistance it sees.
- The slopes of a Bode sketch. Rebuild them by looking at 1 + jω/p far below and far above p.
- The transform of a slope, sF(s) − f(0⁻). Rebuild it by integrating by parts.
sheet:
- 'One R and one C: low-pass gain [[1|√{1 + (f/f_{c})²}]]; high-pass gain [[f/f_{c}|√{1 + (f/f_{c})²}]].'
- 'Series loop, output across R: f_{0} = [[1|2π√{LC}]], Q = [[2πf_{0}L|R]], f_{2} − f_{1} = [[f_{0}|Q]], f_{1}f_{2} = f_{0}².'
- 'Pairs for t > 0: 1 and [[1|s]]; e^{−at} and [[1|s + a]]; cos ωt and [[s|s² + ω²]]; sin ωt and [[ω|s² + ω²]].'
- 'Waves between A and −A. Square, half high and half low: amplitudes [[4A|nπ]], odd n only. Triangle, equal slopes up and down: [[8A|n²π²]], odd n only.'
- 'A flat pulse of width W: the first zero of its spectrum is at [[1|W]]. One RC low-pass stage: rise time ≈ [[0.35|f_{c}]].'
devices:
- Ten times the voltage is 20 dB, and twice the voltage is about 6 dB.
- Poles on the left die away. Poles on the right run away.
- Short in time, wide in frequency.
```

## Refreshers

```quarry-refresh
id: electrical-engineering/frequency-laplace-and-fourier/refresh/base-ten-logarithms
title: Base-ten logarithms
plain: 'log_{10} x answers one question: ten to which power makes x? Ten to the power 2 is 100, so log_{10} 100 = 2. Ten to the power −1 is 0.1, so log_{10} 0.1 = −1. Numbers in between have logarithms in between: log_{10} 2 ≈ 0.301. A product turns into a sum, a power turns into a multiple, and only numbers above 0 have a logarithm.'
why: 'Multiplying powers of ten adds their exponents: 10² · 10³ = 10⁵. A logarithm is an exponent, so the logarithm of a product is the sum of the logarithms. Raising to a power multiplies the exponent, so log_{10} x² = 2 log_{10} x.'
steps:
- 'The problem: find log_{10} 400 from log_{10} 2 ≈ 0.301.'
- 'Split the number: 400 = 2² · 10².'
- 'Turn powers into multiples and the product into a sum: 2 · 0.301 + 2.'
- 'Add: log_{10} 400 ≈ 2.602.'
- 'Check: 400 lies between 100 and 1,000, so its logarithm must lie between 2 and 3.'
tryit:
- id: electrical-engineering/frequency-laplace-and-fourier/refresh/base-ten-logarithms/try/a-thousandth
  q: log_{10} 0.001?
  a: −3, because 10^{−3} = 0.001.
- id: electrical-engineering/frequency-laplace-and-fourier/refresh/base-ten-logarithms/try/five-from-two
  q: Find log_{10} 5 from log_{10} 2 ≈ 0.301.
  a: 'About 0.699: 5 = 10 ÷ 2, so subtract, 1 − 0.301.'
counter:
- wrong: log_{10}(100 + 10) = 2 + 1 = 3.
  why: Only a product turns into a sum. 100 + 10 is 110, and 10³ is 1,000.
  right: log_{10}(100 · 10) = 3, and log_{10} 110 ≈ 2.04.
tips:
- 'Count the zeros: log_{10} 10,000 = 4. For 0.0001, count the places: −4.'
visual:
  kind: fntable
  params:
    in: x
    out: log₁₀ x
    x:
    - "0.01"
    - "0.1"
    - "1"
    - "2"
    - "5"
    - "10"
    - "100"
    - "1,000"
    "y":
    - −2
    - −1
    - "0"
    - "0.301"
    - "0.699"
    - "1"
    - "2"
    - "3"
  caption: Each step of ten times in x adds 1 to the logarithm. The values for 2 and 5 are rounded.
```

```quarry-refresh
id: electrical-engineering/frequency-laplace-and-fourier/refresh/the-size-and-angle-of-a-quotient
title: The size and the angle of a quotient
plain: The complex number a + jb has the size √{a² + b²}. When a is above 0 its angle is arctan([[b|a]]). To divide two complex numbers, divide their sizes and subtract the angle of the bottom from the angle of the top. You never need to multiply out the fraction to learn its size and angle.
why: A complex number is its size times e^{jθ}, with θ its angle. Dividing exponentials subtracts their exponents, so the angles subtract, and the sizes are ordinary numbers that divide.
steps:
- 'The problem: find the size and the angle of [[j10|8 + j6]].'
- 'The top, j10, points straight up: size 10, angle 90°.'
- The bottom has the size √{8² + 6²} = 10 and the angle arctan([[6|8]]) ≈ 36.9°.
- 'Divide the sizes and subtract the angles: 10 ÷ 10 = 1 and 90° − 36.9° = 53.1°.'
- 'Check by multiplying out: [[j10(8 − j6)|100]] = 0.6 + j0.8, whose size is 1 and whose angle is arctan([[0.8|0.6]]) ≈ 53.1°.'
tryit:
- id: electrical-engineering/frequency-laplace-and-fourier/refresh/the-size-and-angle-of-a-quotient/try/one-over-a-sum
  q: The size and the angle of [[1|1 + j√{3}]]?
  a: "0.5 and −60°. The bottom has the size √{1 + 3} = 2 and the angle arctan √{3} = 60°."
- id: electrical-engineering/frequency-laplace-and-fourier/refresh/the-size-and-angle-of-a-quotient/try/a-sum-over-j
  q: The size and the angle of [[1 + j|j]]?
  a: √{2} ≈ 1.41 and −45°, because 45° − 90° = −45°.
counter:
- wrong: The size of 1 + j3 is 1 + 3 = 4.
  why: "1 points right and j3 points up. They are the legs of a right triangle."
  right: The size is √{1 + 9} ≈ 3.16.
tips:
- With 1 on top, the angle of the fraction is the angle of the bottom with its sign changed.
visual:
  kind: vector_plane
  params:
    arrows:
    - - 0
      - 0
      - 0
      - 10
      - top
    - - 0
      - 0
      - 8
      - 6
      - bottom
    guides:
    - - 8
      - 0
      - 8
      - 6
    angle:
    - - 1
      - 0
      - θ
  caption: The top j10 and the bottom 8 + j6 are both 10 long, so their quotient has the size 1. The angle θ between them, about 53.1°, is the quotient's angle.
```

```quarry-refresh
id: electrical-engineering/frequency-laplace-and-fourier/refresh/splitting-a-fraction-into-simple-ones
title: Splitting a fraction into simple ones
plain: 'Two simple fractions add up to one larger one. Here you go the other way: you start from a fraction whose bottom is a product, such as x(x + 2), and find the simple fractions it is made of, [[A|x]] + [[B|x + 2]]. This is called splitting into **partial fractions**. It works like this when the top''s highest power of x is lower than the bottom''s, and the bottom is a product of different factors, each of them x or x with a number added or taken away, such as x and x + 2. Then each factor gets its own fraction with a plain number on top.'
why: Multiply both sides by x. Then only the first fraction loses its x in the bottom. Put in x = 0, and the second fraction, which now has the factor x on top, vanishes. What is left is A. Covering up the factor x and putting in x = 0 does both moves at once.
steps:
- 'The problem: split [[5x + 4|x(x + 2)]].'
- 'For A, cover up x and put in x = 0: [[4|2]] = 2.'
- 'For B, cover up x + 2 and put in x = −2: [[−10 + 4|−2]] = 3.'
- So the fraction is [[2|x]] + [[3|x + 2]].
- 'Check at x = 1: the fraction is [[9|3]] = 3, and 2 + 1 = 3.'
tryit:
- id: electrical-engineering/frequency-laplace-and-fourier/refresh/splitting-a-fraction-into-simple-ones/try/a-constant-on-top
  q: Split [[51|(x + 3)(x + 20)]].
  a: '[[3|x + 3]] − [[3|x + 20]]. At x = −3 the rest is 51 ÷ 17 = 3, and at x = −20 it is 51 ÷ (−17) = −3.'
- id: electrical-engineering/frequency-laplace-and-fourier/refresh/splitting-a-fraction-into-simple-ones/try/a-minus-in-the-factor
  q: Split [[17x − 39|x(x − 13)]].
  a: '[[3|x]] + [[14|x − 13]]. At x = 0 the rest is −39 ÷ (−13) = 3, and at x = 13 it is 182 ÷ 13 = 14.'
counter:
- wrong: '[[1|x]] + [[1|x + 2]] = [[2|2x + 2]].'
  why: Fractions add over a common bottom. Tops and bottoms are not added separately.
  right: '[[1|x]] + [[1|x + 2]] = [[2x + 2|x(x + 2)]].'
tips:
- Covering up works for a factor such as x + 2 that appears once, when the top's highest power is lower than the bottom's.
visual:
  kind: note
  params:
    lines:
    - '[[5x + 4|x(x + 2)]] = [[A|x]] + [[B|x + 2]]'
    - 'Cover x, put in 0: A = 2'
    - 'Cover x + 2, put in −2: B = 3'
  caption: One cover-up for each factor of the bottom.
```

## Vocabulary

```quarry-vocab
- id: electrical-engineering/frequency-laplace-and-fourier/term/gain
  term: gain
  plain: The size of a circuit's output voltage divided by the size of its input voltage, at one frequency.
  like: How much a magnifying glass enlarges.
  example: "5 mV in and 0.2 V out is a gain of 40."
  visual:
    kind: machine
    params:
      input: "5 mV"
      rule: gain 40
      output: "0.2 V"
    caption: The gain multiplies the size of the input.
- id: electrical-engineering/frequency-laplace-and-fourier/term/decibel
  term: decibel
  plain: 'A unit for ratios, written dB: 10 log_{10} of a ratio of powers, or 20 log_{10} of a ratio of voltages. The two agree when both voltages are across equal resistances.'
  like: 'Octaves on a piano: equal steps for equal ratios.'
  example: A voltage gain of 1,000 is 60 dB.
  visual:
    kind: value_rows
    params:
      headings:
      - Voltage ×
      - Power ×
      - dB
      rows:
      - - "10"
        - "100"
        - "20"
      - - "2"
        - "4"
        - "6"
      - - "1"
        - "1"
        - "0"
      - - "0.707"
        - "0.5"
        - −3
      focus:
      - 1
    caption: One number of decibels for the voltage ratio and for the power ratio that goes with it in a fixed resistance, rounded.
- id: electrical-engineering/frequency-laplace-and-fourier/term/transfer-function
  term: transfer function
  plain: 'The output of a linear circuit whose parts keep their values, divided by its input: as phasors in steady state for H(jω), or as transforms with nothing stored at the start for H(s).'
  like: A recipe that says what is done to every tone.
  example: Across the capacitor of an RC pair, H(jω) = [[1|1 + jωRC]].
  visual:
    kind: machine
    params:
      input: "2 ∠ 0° V"
      rule: times 0.5 ∠ −60°
      output: "1 ∠ −60° V"
    caption: At one frequency H is one complex number, and it multiplies the input phasor.
- id: electrical-engineering/frequency-laplace-and-fourier/term/bode-plot
  term: Bode plot
  plain: Two graphs of a transfer function, the gain in decibels and the phase shift in degrees, against frequency on an axis where equal steps multiply it by equal factors.
  like: A map with one sheet for heights and one for directions.
  example: For [[1|1 + jω/ω_{c}]] the straight lines of the gain graph are level up to ω_{c} and then fall 20 dB per decade.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Far below
        - "0 dB, 0°"
      - - At the cutoff
        - −3 dB, −45°
      - - Decade above
        - −20 dB, −84°
    caption: Three places on the Bode plot of a one-pole low-pass circuit.
- id: electrical-engineering/frequency-laplace-and-fourier/term/cutoff-frequency
  term: cutoff frequency
  plain: The frequency at which a filter's gain has dropped to [[1|√{2}]] ≈ 0.707 of its largest value, about 3 dB down.
  like: 'The shoreline: a mark on ground that slopes all the way.'
  example: "10 kΩ with 10 nF gives f_{c} ≈ 1.59 kHz."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - RC
        - "0.1 ms"
      - - "1 ÷ RC"
        - "10,000 rad/s"
      - - ÷ 2π
        - "1.59 kHz"
    caption: From the time constant to radians per second to hertz.
- id: electrical-engineering/frequency-laplace-and-fourier/term/decade
  term: decade
  plain: A tenfold step in frequency. A twofold step is an octave.
  like: One more zero at the end of a number.
  example: From 50 Hz to 5 kHz is two decades.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Start
        - "50 Hz"
      - - One decade
        - "500 Hz"
      - - Two decades
        - "5 kHz"
    caption: Each decade multiplies by ten.
- id: electrical-engineering/frequency-laplace-and-fourier/term/low-pass-filter
  term: low-pass filter
  plain: A circuit that passes frequencies below its cutoff and turns down those above it.
  like: A closed door that lets the bass through.
  example: A resistor with the output taken across a capacitor after it.
  visual:
    kind: value_rows
    params:
      headings:
      - f ÷ cutoff
      - Gain
      rows:
      - - "0.1"
        - "0.995"
      - - "1"
        - "0.707"
      - - "10"
        - "0.0995"
      focus:
      - 2
    caption: A one-pole low-pass filter a decade below, at, and a decade above its cutoff.
- id: electrical-engineering/frequency-laplace-and-fourier/term/high-pass-filter
  term: high-pass filter
  plain: A circuit that passes frequencies above its cutoff, turns down those below it, and blocks a steady voltage.
  like: A sieve that keeps the stones and loses the sand.
  example: A capacitor in the path, with the output taken across a resistor after it.
  visual:
    kind: value_rows
    params:
      headings:
      - f ÷ cutoff
      - Gain
      rows:
      - - "0"
        - "0"
      - - "0.1"
        - "0.0995"
      - - "1"
        - "0.707"
      - - "10"
        - "0.995"
      focus:
      - 3
    caption: 'A one-pole high-pass filter: nothing of a steady voltage, nearly all of a high tone.'
- id: electrical-engineering/frequency-laplace-and-fourier/term/active-filter
  term: active filter
  plain: A filter with an amplifier in it. The amplifier can raise the gain above 1 and can keep the load from changing the filter.
  like: A sieve with a helper who hands the sand on.
  example: An RC pair followed by an amplifier with a gain of 2.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - RC pair
        - sets the cutoff
      - - Amplifier
        - gain 2
      - - Load
        - cannot disturb
    caption: The amplifier stands between the filter and the load.
- id: electrical-engineering/frequency-laplace-and-fourier/term/band-pass-filter
  term: band-pass filter
  plain: A circuit that passes the frequencies between two edges and turns down those on both sides.
  like: A radio dial that lets one station through.
  example: A series loop of R, L and C with the output across R.
  visual:
    kind: value_rows
    params:
      headings:
      - Frequency
      - Gain
      rows:
      - - ½ of center
        - "0.0665"
      - - center
        - "1"
      - - "2 × center"
        - "0.0665"
      focus:
      - 2
    caption: A series loop with Q = 10. Half and twice the center frequency come out equally small.
- id: electrical-engineering/frequency-laplace-and-fourier/term/band-stop-filter
  term: band-stop filter
  plain: A circuit that turns down the frequencies between two edges and passes those on both sides. A very narrow one is a notch filter.
  like: A net with one hole closed.
  example: A series loop of R, L and C with the output across L and C together.
  visual:
    kind: value_rows
    params:
      headings:
      - Frequency
      - Gain
      rows:
      - - ½ of center
        - "0.998"
      - - center
        - "0"
      - - "2 × center"
        - "0.998"
      focus:
      - 2
    caption: The other output of the same loop, with ideal parts and Q = 10.
- id: electrical-engineering/frequency-laplace-and-fourier/term/laplace-transform
  term: Laplace transform
  plain: The function F(s) = ∫_{0}^{∞} f(t)e^{−st} dt made from f(t). It turns taking a slope into multiplying by s, less the starting value.
  like: A translation into a language in which the work is short.
  example: e^{−7t} for t > 0 has the transform [[1|s + 7]].
  visual:
    kind: note
    params:
      lines:
      - "1 and [[1|s]]"
      - e^{−at} and [[1|s + a]]
      - '[[df|dt]] and sF(s) − f(0⁻)'
    caption: Two pairs and the rule for a slope.
- id: electrical-engineering/frequency-laplace-and-fourier/term/pole
  term: pole
  plain: A value of s that makes the bottom of H(s) equal to 0 once common factors are cancelled. Each pole p stands for a motion e^{pt} of the circuit's own.
  like: The note a bell sounds, however you strike it.
  example: '[[12|s + 40]] has a pole at −40: a fade with a time constant of 25 ms.'
  visual:
    kind: value_rows
    params:
      headings:
      - Real part
      - Motion
      rows:
      - - below 0
        - fades
      - - "0"
        - goes on
      - - above 0
        - grows
      focus:
      - 1
    caption: What the real part of a pole decides, for poles that appear once.
- id: electrical-engineering/frequency-laplace-and-fourier/term/zero-of-a-transfer-function
  term: zero
  plain: A value of s that makes the top of H(s) equal to 0 once common factors are cancelled. An input e^{st} at that s leaves nothing in the output but the circuit's own motions.
  like: The one note a room swallows.
  example: '[[s|s + 50]] has a zero at 0, so it blocks a steady voltage.'
  visual:
    kind: note
    params:
      lines:
      - H(s) = [[6(s + 9)|(s + 2)(s + 15)]]
      - 'Zero: −9'
      - 'Poles: −2 and −15'
    caption: Zeros come from the top, and poles from the bottom.
- id: electrical-engineering/frequency-laplace-and-fourier/term/stable-circuit
  term: stable circuit
  plain: A circuit in which an input that stays within limits always gives an output that stays within limits.
  like: 'A ball in a bowl: push it and it comes to rest again.'
  example: Poles at −3 ± j50 are stable. Poles at ±j50 are not.
  visual:
    kind: value_rows
    params:
      headings:
      - Poles
      - Stable
      rows:
      - - −3 ± j50
        - "yes"
      - - ±j50
        - "no"
      - - "3 ± j50"
        - "no"
      focus:
      - 1
    caption: Every pole must have a real part below 0.
- id: electrical-engineering/frequency-laplace-and-fourier/term/fourier-series
  term: Fourier series
  plain: A repeating wave written as its average plus sinusoids at whole-number multiples of its own frequency.
  like: A chord written out note by note.
  example: A square wave of ±1 V is [[4|π]](sin ω_{0}t + [[1|3]] sin 3ω_{0}t + [[1|5]] sin 5ω_{0}t + ⋯).
  visual:
    kind: vega_lite
    params:
      spec:
        title: Harmonics of a ±1 V square wave
        data:
          values:
          - "n": "1"
            v: 1.273
          - "n": "2"
            v: 0
          - "n": "3"
            v: 0.424
          - "n": "4"
            v: 0
          - "n": "5"
            v: 0.255
          - "n": "6"
            v: 0
          - "n": "7"
            v: 0.182
        mark: bar
        encoding:
          x:
            field: "n"
            type: nominal
            title: harmonic
          "y":
            field: v
            type: quantitative
            title: volts
            scale:
              domain:
              - 0
              - 1.4
    caption: 'Only odd harmonics, falling as 1/n: 1.27 V, 0.42 V, 0.25 V, 0.18 V.'
- id: electrical-engineering/frequency-laplace-and-fourier/term/harmonic
  term: harmonic
  plain: One of the pure tones in a repeating wave, at a whole number times the wave's frequency. The first harmonic is called the fundamental.
  like: The overtones that make a violin sound like a violin.
  example: A wave that repeats 60 times a second has its third harmonic at 180 Hz.
  visual:
    kind: fntable
    params:
      in: "n"
      out: Hz
      x:
      - 1
      - 2
      - 3
      - 4
      - 5
      "y":
      - 60
      - 120
      - 180
      - 240
      - 300
    caption: The harmonics of a wave that repeats 60 times a second.
- id: electrical-engineering/frequency-laplace-and-fourier/term/spectrum
  term: spectrum
  plain: 'How much of each frequency a signal holds: separate bars for a repeating wave, one unbroken curve for a single pulse.'
  like: The colors that a prism spreads out.
  example: The spectrum of a pure sine wave is one bar.
  visual:
    kind: value_rows
    params:
      headings:
      - Signal
      - Spectrum
      rows:
      - - pure tone
        - one bar
      - - repeating wave
        - many bars
      - - single pulse
        - unbroken curve
      focus: []
    caption: Three signals and the kind of spectrum each one has.
- id: electrical-engineering/frequency-laplace-and-fourier/term/fourier-transform
  term: Fourier transform
  plain: The function X(jω) = ∫_{−∞}^{∞} x(t)e^{−jωt} dt of a signal that is short, or dies away fast enough. It is the signal's spectrum, one unbroken curve.
  like: The outline left when the bars of a chart merge.
  example: A flat 2 μs pulse has its first zero at 500 kHz.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - "4 μs pulse"
        - zero at 250 kHz
      - - "2 μs pulse"
        - zero at 500 kHz
      - - "1 μs pulse"
        - zero at 1 MHz
    caption: 'Three flat pulses: the shorter the pulse, the wider its spectrum.'
```
