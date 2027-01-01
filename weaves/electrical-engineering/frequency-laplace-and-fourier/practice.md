---
id: "882bf5bc-5793-5c95-9174-118904ce80e1"
slug: practice
title: 'Frequency response, Laplace, and Fourier: practice'
version: "1.0.0"
contentType: exercise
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
---

# Frequency response, Laplace, and Fourier: practice

## Worked examples

```quarry-examples
- id: electrical-engineering/frequency-laplace-and-fourier/example/what-is-in-the-box
  title: What is in the box?
  q: A sealed box has an input and an output. At 500 Hz its gain is 0.8, at 1,600 Hz it is 0.385, and a steady voltage passes unchanged. Could this be one resistor and one capacitor? If so, find the cutoff frequency, and find C for R = 5.1 kΩ.
  steps:
  - do: A steady voltage passes and higher tones are turned down, so test the low-pass gain [[1|√{1 + x²}]] with x = [[f|f_{c}]].
    because: A one-pole low-pass filter has the gain 1 at f = 0.
  - do: 'At 500 Hz: 1 + x² = [[1|0.8²]] = 1.5625, so x = 0.75 and f_{c} = 500 ÷ 0.75 ≈ 667 Hz.'
    because: Square the gain and turn it over to free x.
  - do: 'Test the other reading: at 1,600 Hz x = 1,600 ÷ 666.7 = 2.4, and the gain should be [[1|√{1 + 5.76}]] = [[1|2.6]] ≈ 0.385. It is.'
    because: One reading between 0 and 1 always fits some f_{c}. Only a second one can prove the guess wrong.
  - do: C = [[1|2πf_{c}R]] = [[1|2π(666.7)(5,100)]] ≈ 46.8 nF.
    because: Solve f_{c} = [[1|2πRC]] for C.
  a: The readings fit one R and one C, with f_{c} ≈ 667 Hz and C ≈ 46.8 nF
  check: RC = 5,100 · 46.8 × 10^{−9} ≈ 2.387 × 10^{−4} s, and 1 ÷ (2π · 2.387 × 10^{−4}) ≈ 667 Hz.
- id: electrical-engineering/frequency-laplace-and-fourier/example/from-a-circuit-to-its-sketch
  title: From a circuit to its sketch
  q: The input reaches a node through a 90 kΩ resistor with a 10 nF capacitor in parallel with it. From the node to ground runs a 10 kΩ resistor, and the output is the node's voltage. Find H(jω) and sketch its gain with straight lines.
  steps:
  - do: The 90 kΩ and the capacitor in parallel have the impedance [[R_{1}|1 + jωR_{1}C]], with R_{1} = 90 kΩ.
    because: Product over sum, then multiply top and bottom by jωC.
  - do: The divider with R_{2} = 10 kΩ gives H(jω) = [[R_{2}(1 + jωR_{1}C)|R_{1} + R_{2} + jωR_{1}R_{2}C]] = [[R_{2}|R_{1} + R_{2}]] · [[1 + jωR_{1}C|1 + jωR_{p}C]], with R_{p} = [[R_{1}R_{2}|R_{1} + R_{2}]] = 9 kΩ.
    because: Clear the fraction, then pull R_{1} + R_{2} out of the bottom so that it starts with 1.
  - do: K = 10 ÷ 100 = 0.1, or −20 dB. The zero is at [[1|R_{1}C]] ≈ 1,110 rad/s and the pole at [[1|R_{p}C]] ≈ 11,100 rad/s.
    because: R_{1}C = 0.9 ms and R_{p}C = 0.09 ms.
  - do: The line is level at −20 dB up to 1,110 rad/s, climbs 20 dB in one decade, and is level at 0 dB from 11,100 rad/s on.
    because: The zero starts the climb and the pole ends it.
  a: |-
    H(jω) = 0.1 · [[1 + jω/1,111|1 + jω/11,111]]
    The sketch: level at −20 dB, a climb from about 1,110 to 11,100 rad/s, then level at 0 dB
  check: 'At very high ω the capacitor is a wire around the 90 kΩ, so the output equals the input: 0 dB. At ω = 0 it is a gap, and the resistors give 10 ÷ 100. At 1,111 rad/s the capacitor has 90 kΩ, as much as the resistor in parallel with it. At 11,111 rad/s it has 9 kΩ, as much as R_{p}. Those are the corners.'
- id: electrical-engineering/frequency-laplace-and-fourier/example/a-fading-input
  title: A fading input
  q: A circuit with H(s) = [[40|s + 40]] is at rest. From t = 0 its input is 6e^{−10t} V. Find the output, and the time and height of its peak.
  steps:
  - do: V_{out}(s) = [[40|s + 40]] · [[6|s + 10]] = [[240|(s + 10)(s + 40)]].
    because: The transform of 6e^{−10t} is [[6|s + 10]], and the output is H times the input.
  - do: 'Cover up each factor: 240 ÷ 30 = 8 at s = −10, and 240 ÷ (−30) = −8 at s = −40.'
    because: The two factors appear once each.
  - do: v_{out}(t) = 8e^{−10t} − 8e^{−40t} V.
    because: One fade comes from the input and the other from the circuit's own pole.
  - do: The slope is 0 when 10e^{−10t} = 40e^{−40t}, so e^{30t} = 4 and t = [[ln 4|30]] ≈ 0.046 s. There v_{out} ≈ 8(0.630 − 0.157) ≈ 3.78 V.
    because: At a peak the voltage has stopped rising and has not begun to fall.
  a: v_{out}(t) = 8e^{−10t} − 8e^{−40t} V, with a peak of about 3.78 V at about 46 ms
  check: H(s) says that [[dv_{out}|dt]] + 40v_{out} = 40v_{in}. So at the peak, where the slope is 0, the output equals the input. The input there is 6 · 0.630 ≈ 3.78 V.
- id: electrical-engineering/frequency-laplace-and-fourier/example/a-3-khz-tone-from-a-1
  title: A 3 kHz tone from a 1 kHz square wave
  q: A square wave between 5 V and −5 V repeats 1,000 times a second. It feeds a series-loop band-pass filter with a center of 3 kHz, Q = 12 and a gain of 1 at the center. Find the size of the 1, 3 and 5 kHz tones at the output.
  steps:
  - do: At the input they have [[20|π]] ≈ 6.37 V, a third of it, 2.12 V, and a fifth of it, 1.27 V.
    because: A square wave between A and −A has the amplitudes [[4A|nπ]] for odd n.
  - do: At 1 kHz, x = 12([[1|3]] − 3) = −32, and the gain is [[1|√{1 + 32²}]] ≈ 0.0312.
    because: x = Q([[f|f_{0}]] − [[f_{0}|f]]), and only its size counts for the gain.
  - do: At 3 kHz the gain is 1. At 5 kHz, x = 12([[5|3]] − [[3|5]]) = 12.8, and the gain is [[1|√{1 + 12.8²}]] ≈ 0.0779.
    because: "3 kHz is the center, where x = 0."
  - do: The output has 6.37 · 0.0312 ≈ 0.20 V, 2.12 V, and 1.27 · 0.0779 ≈ 0.10 V.
    because: Each tone is scaled by the gain at its own frequency.
  a: 'About 0.20 V at 1 kHz, 2.12 V at 3 kHz and 0.10 V at 5 kHz: almost a pure 3 kHz tone'
  check: With Q = 12 the coil and the capacitor each have 12 times the loop's resistance R at 3 kHz. At 1 kHz they have 4R and 36R, and 4 − 36 = −32. At 5 kHz they have 20R and 7.2R, and 20 − 7.2 = 12.8. Those are the two values of x.
```

## Traps

```quarry-traps
- Taking 10 log_{10} of a voltage ratio, or 20 log_{10} of a power ratio.
- Reading [[1|RC]] as hertz. It is in radians per second, and f_{c} is that divided by 2π.
- Reading the starting gain of a Bode plot before every factor begins with 1.
- Designing a filter and then forgetting the load, or multiplying the gains of stages that have no buffer between them.
- Leaving out the starting value when a slope is transformed.
- Using the final value theorem on a voltage that never settles.
- Applying one gain to a whole square wave, when each harmonic has its own.
```

## Quick checks

```quarry-quick
- id: electrical-engineering/frequency-laplace-and-fourier/quick/a-one-pole-low-pass-circuit
  q: A one-pole low-pass circuit has a gain of 1 at low frequencies, and it shifts a tone by −60°. What is its gain at that tone's frequency?
  a: "0.5. The angle gives [[ω|ω_{c}]] = tan 60° = √{3}, and [[1|√{1 + 3}]] = 0.5."
- id: electrical-engineering/frequency-laplace-and-fourier/quick/one-zero-and-three-poles-the
  q: One zero and three poles, no factor jω alone. How steep is the gain line beyond the last corner?
  a: 'It falls 40 dB per decade: one step up and three down, at 20 dB each.'
- id: electrical-engineering/frequency-laplace-and-fourier/quick/how-many-decibels-down-is-a
  q: "2 μF and 500 Ω make a high-pass filter. Find its cutoff frequency. How far down is a tone at a tenth of it?"
  a: About 159 Hz, because RC = 1 ms. The tone is about 20 dB down, since the gain there is close to 0.1.
- id: electrical-engineering/frequency-laplace-and-fourier/quick/a-series-loop-passes-3-khz
  q: A series-loop band-pass filter has edges at 3 kHz and 12 kHz. Where is its peak?
  a: At 6 kHz, because √{3 · 12} = 6. The peak is an equal factor from both edges.
- id: electrical-engineering/frequency-laplace-and-fourier/quick/v-t-for-9-over-s
  q: Which v(t) has the transform [[63|s(s + 9)]]?
  a: "7 − 7e^{−9t}, because the fraction splits into [[7|s]] − [[7|s + 9]]."
- id: electrical-engineering/frequency-laplace-and-fourier/quick/poles-at-40-j300-what-do
  q: A circuit has poles at −40 ± j300. What does it do after a disturbance, and is it stable?
  a: It rings at 300 rad/s and fades with a time constant of 25 ms. It is stable, because the real part is negative.
- id: electrical-engineering/frequency-laplace-and-fourier/quick/a-wave-is-10-v-half
  q: A wave is 10 V for half of each 5 ms and 0 V for the other half. How much of it is at 0 Hz, and how much at 400 Hz?
  a: "5 V at 0 Hz, its average. Nothing at 400 Hz: that is the second harmonic, and this wave has only odd ones."
- id: electrical-engineering/frequency-laplace-and-fourier/quick/a-single-pulse-has-its-first
  q: The spectrum of a single flat pulse is first 0 at 4 MHz. How long is the pulse?
  a: "0.25 μs, because the first zero is at 1 divided by the width."
```
