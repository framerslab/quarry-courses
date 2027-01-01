---
id: "2af56c7c-72f4-5c40-b055-e03a4a43b650"
slug: fourier-series-and-spectra
title: Fourier series and harmonic spectra
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/frequency-laplace-and-fourier/fourier-series-and-spectra
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Fourier series and harmonic spectra

## In plain words

A violin and a flute can play one and the same note, and you still tell them apart, because each sound is a different mix of pure tones. Any repeating wave you meet in a circuit is such a mix. The tone at the wave's own frequency is called the **fundamental**. The others run at exactly two times, three times, four times that frequency, and so on. Together with the fundamental they are called the **harmonics**, and any of them may be missing. A steady part, the wave's average, may be added. The sum is the wave's **Fourier series**, and the list of how large each part is, frequency by frequency, is its **spectrum**. A linear circuit whose parts keep their values treats each tone on its own. So you send each one through H(jω) and add up what comes out.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Volts at each frequency
    data:
      values:
      - f: "0"
        v: 1.5
        side: in
      - f: "0"
        v: 1.5
        side: out
      - f: "500"
        v: 1.91
        side: in
      - f: "500"
        v: 0.854
        side: out
      - f: "1000"
        v: 0
        side: in
      - f: "1000"
        v: 0
        side: out
      - f: "1500"
        v: 0.637
        side: in
      - f: "1500"
        v: 0.105
        side: out
      - f: "2000"
        v: 0
        side: in
      - f: "2000"
        v: 0
        side: out
      - f: "2500"
        v: 0.382
        side: in
      - f: "2500"
        v: 0.038
        side: out
    mark: bar
    encoding:
      x:
        field: f
        type: nominal
        title: frequency (Hz)
        sort:
        - "0"
        - "500"
        - "1000"
        - "1500"
        - "2000"
        - "2500"
      "y":
        field: v
        type: quantitative
        title: volts
        scale:
          domain:
          - 0
          - 2.3
        stack: null
      color:
        field: side
        type: nominal
      xOffset:
        field: side
caption: The spectrum of the worked example, before and after the filter. The average at 0 Hz passes whole, and the higher a harmonic is, the more of it is lost. The even harmonics are 0.
```

![Volts at each frequency. volts by frequency (Hz). in: 1.5 at 0, 1.91 at 500, 0 at 1000, 0.637 at 1500, 0 at 2000 and 0.382 at 2500. out: 1.5 at 0, 0.854 at 500, 0 at 1000, 0.105 at 1500, 0 at 2000 and 0.038 at 2500.](./assets/diagrams/fourier-series-and-spectra-picture-1.svg)

## Why it works

A product of two cosines at n and m times the fundamental is half the sum of two cosines, at n + m and n − m times the fundamental. When n and m differ, both average to 0 over a period. When they are equal, one of them is cos 0 = 1, and the average is [[1|2]]. The same holds for two sines, and a sine times a cosine always averages to 0. So multiplying the wave by one test tone and averaging picks out one coefficient. In a linear circuit superposition does the rest: the response to a sum is the sum of the responses.

## The rule

A wave with period T and ω_{0} = [[2π|T]] is x(t) = a_{0} + Σ_{n = 1}^{∞} (a_{n} cos nω_{0}t + b_{n} sin nω_{0}t). With each integral taken over one period, a_{0} = [[1|T]] ∫ x(t) dt, a_{n} = [[2|T]] ∫ x(t) cos nω_{0}t dt and b_{n} = [[2|T]] ∫ x(t) sin nω_{0}t dt. Harmonic n has the amplitude √{a_{n}² + b_{n}²}. This holds for every wave made of a finite number of smooth pieces in each period; at a jump the sum gives the middle of the jump. After a linear circuit whose parts keep their values, in steady state, harmonic n is multiplied by H(jnω_{0}), and the average by H(0).

## How to do it

1. Find the period T. The fundamental is f_{0} = [[1|T]] and harmonic n is at nf_{0}.
2. Find the average, and take it off. What is left may be a wave from the table.
3. Look for symmetry. If the second half of each period is the first half upside down, only odd harmonics are there. If x(−t) = −x(t) there are only sines, and if x(−t) = x(t) only cosines.
4. Take the amplitudes from the table, or work out a_{n} and b_{n} from the integrals.
5. For a circuit's output, multiply each amplitude by the gain at that harmonic's own frequency, and the average by H(0), with its sign.
6. Stop when all the harmonics that you leave out are too small to matter. One small or missing harmonic does not show that. Look at how fast the amplitudes fall.

## Table

```quarry-table
head:
- Wave between A and −A
- Amplitude of harmonic n
- Which n
rows:
- - Square, half high and half low
  - '[[4A|nπ]]'
  - odd only
- - Triangle, equal slopes up and down
  - '[[8A|n²π²]]'
  - odd only
- - Sawtooth, one ramp and one jump
  - '[[2A|nπ]]'
  - all
```

## Worked example

```quarry-example
id: electrical-engineering/frequency-laplace-and-fourier/fourier-series-and-spectra/example
title: A clock signal through an RC filter
q: A chip's output is 3 V for 1 ms, then 0 V for 1 ms, over and over. It feeds a one-pole low-pass filter with a gain of 1 at 0 Hz and a cutoff of 250 Hz. Find the average at the output and the first two harmonics there that are not 0.
steps:
- do: T = 2 ms, so f_{0} = 500 Hz. The average is 1.5 V.
  because: The wave repeats every 2 ms, and it is high for half of that time.
- do: Less its average, it is a square wave between 1.5 V and −1.5 V. The amplitudes are [[4 · 1.5|π]] ≈ 1.91 V at 500 Hz and a third of that, 0.637 V, at 1,500 Hz.
  because: The table gives [[4A|nπ]] for odd n. There is nothing at 1,000 Hz.
- do: The gains are 1 at 0 Hz, [[1|√{1 + 2²}]] ≈ 0.447 at 500 Hz, and [[1|√{1 + 6²}]] ≈ 0.164 at 1,500 Hz.
  because: 'Each harmonic meets the filter at its own [[f|f_{c}]]: 500 ÷ 250 = 2 and 1,500 ÷ 250 = 6.'
- do: The output has an average of 1.5 V, [[6|π√{5}]] ≈ 0.854 V at 500 Hz, and [[2|π√{37}]] ≈ 0.105 V at 1,500 Hz.
  because: The circuit is linear, so each part is scaled on its own. Here [[6|π]] and [[2|π]] are the input's amplitudes, and [[1|√{5}]] and [[1|√{37}]] are the gains.
a: |-
  Average 1.5 V
  0.854 V at 500 Hz
  0.105 V at 1,500 Hz
check: 'The average of 3 V and 0 V, for equal times, is 1.5 V. Undo the gains: 0.854 · √{5} ≈ 1.91 V and 0.105 · √{37} ≈ 0.64 V, the first and the third harmonic of the square wave.'
```

## The trap

Using the gain at the fundamental for the whole wave. A square wave at 500 Hz also has parts at 1,500 Hz, 2,500 Hz and beyond, and the filter treats each one differently. That is why the shape changes and not only the size.

## Other ways to see it

```quarry-ways
- label: As building with sines
  text: Take a sine of height [[4|π]]. Add a third of it at three times the frequency, then a fifth of it at five times. Already the sum looks like a square wave between 1 and −1. Each new odd harmonic makes the sides steeper. Away from the jumps the sum comes closer and closer to the square wave. Close to a jump it overshoots, and with many harmonics the overshoot settles at about 9% of the jump. More of them make that spike narrower, but it does not go away.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Harmonics 1, 3 and 5 added up
        data:
          values:
          - t: 0
            v: 0
          - t: 0.025
            v: 0.57
          - t: 0.05
            v: 0.99
          - t: 0.075
            v: 1.18
          - t: 0.1
            v: 1.15
          - t: 0.125
            v: 1.02
          - t: 0.15
            v: 0.91
          - t: 0.175
            v: 0.89
          - t: 0.2
            v: 0.96
          - t: 0.225
            v: 1.06
          - t: 0.25
            v: 1.1
          - t: 0.275
            v: 1.06
          - t: 0.3
            v: 0.96
          - t: 0.325
            v: 0.89
          - t: 0.35
            v: 0.91
          - t: 0.375
            v: 1.02
          - t: 0.4
            v: 1.15
          - t: 0.425
            v: 1.18
          - t: 0.45
            v: 0.99
          - t: 0.475
            v: 0.57
          - t: 0.5
            v: 0
          - t: 0.525
            v: -0.57
          - t: 0.55
            v: -0.99
          - t: 0.575
            v: -1.18
          - t: 0.6
            v: -1.15
          - t: 0.625
            v: -1.02
          - t: 0.65
            v: -0.91
          - t: 0.675
            v: -0.89
          - t: 0.7
            v: -0.96
          - t: 0.725
            v: -1.06
          - t: 0.75
            v: -1.1
          - t: 0.775
            v: -1.06
          - t: 0.8
            v: -0.96
          - t: 0.825
            v: -0.89
          - t: 0.85
            v: -0.91
          - t: 0.875
            v: -1.02
          - t: 0.9
            v: -1.15
          - t: 0.925
            v: -1.18
          - t: 0.95
            v: -0.99
          - t: 0.975
            v: -0.57
          - t: 1
            v: 0
        encoding:
          x:
            field: t
            type: quantitative
            title: time in periods
          "y":
            field: v
            type: quantitative
            title: volts
            scale:
              domain:
              - -1.5
              - 1.5
        layer:
        - mark: line
        - mark:
            type: line
            strokeDash:
            - 4
            - 3
          data:
            values:
            - t: 0
              v: 1
            - t: 0.5
              v: 1
            - t: 0.5
              v: -1
            - t: 1
              v: -1
    caption: Three sines (solid) already follow a square wave between 1 V and −1 V (dashed).
- label: As a bar chart
  text: Draw the harmonics as bars, with frequency across and size up. That picture is the spectrum. A pure sine is one bar. A square wave is a row of bars at 1, 3, 5, 7 times its frequency, each lower than the last. The bars leave out when each tone peaks, so a full description adds an angle for every bar.
- label: As a test with one tone
  text: How much of harmonic 3 is in a wave? Multiply the wave by a cosine at three times its frequency, and average over one period. Every other harmonic goes up as often as down in that product and averages to 0. What is left is half the height of harmonic 3's cosine part, so double the average. Do the same with a sine to find its sine part. The two parts are at right angles, so the harmonic's size is √{a_{3}² + b_{3}²}, with a_{3} for the cosine part and b_{3} for the sine part.
```

## Common mistakes

```quarry-counter
- wrong: A square wave at 2 kHz has harmonics at 4 kHz, 6 kHz, 8 kHz and so on.
  why: Its second half is its first half upside down, and that leaves no room for even harmonics.
  right: 'They are at 6 kHz, 10 kHz, 14 kHz: the odd multiples only.'
- wrong: The peak of a wave is the sum of the peaks of its harmonics.
  why: The harmonics peak at different moments. In a square wave of height 1, the amplitudes 1.27, 0.42, 0.25 and so on would add up without limit.
  right: Add the harmonics as functions of time. For the RMS value, add the averages of the squares of all the parts, and take the square root.
```

## Tips

- A wave with jumps has harmonics that fall like [[1|n]]. A wave with corners but no jumps has harmonics that fall like [[1|n²]].
- Moving a wave in time changes the angles of its harmonics, and leaves their amplitudes alone.
- Adding a steady voltage changes only a_{0}.

## Reminders

```quarry-remind
- skill: Low-pass and high-pass filters, passive and active
  text: A filter multiplies each harmonic by its gain at that harmonic's own frequency. A low-pass filter keeps the average and turns the high harmonics down.
- skill: Superposition, Thevenin, and Norton
  text: In a linear circuit you may find the response to each part of the input alone, and add the responses.
- skill: RMS values and AC power factor
  text: The RMS value is the root of the average of the square. For a sinusoid it is the peak divided by √{2}.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/frequency-laplace-and-fourier/fourier-series-and-spectra/ladder/rung-1-where-the-harmonics-lie
  title: 'Rung 1: where the harmonics lie'
  q: A sawtooth wave repeats every 4 ms. At which frequencies are its fundamental and its fifth harmonic, and what is ω_{0}?
  steps:
  - do: f_{0} = 1 ÷ 0.004 = 250 Hz, and the fifth harmonic is at 5 · 250 = 1,250 Hz.
    because: Harmonic n runs n times as fast as the wave itself.
  - do: ω_{0} = 2π · 250 ≈ 1,571 rad/s.
    because: One cycle is 2π radians.
  a: "250 Hz and 1,250 Hz, with ω_{0} ≈ 1,571 rad/s"
  check: The fifth harmonic's period is 4 ÷ 5 = 0.8 ms, and 1 ÷ 0.0008 = 1,250 Hz. In one period of 4 ms, 1,571 · 0.004 ≈ 6.28 radians go by, which is 2π.
- id: electrical-engineering/frequency-laplace-and-fourier/fourier-series-and-spectra/ladder/rung-2-from-the-integrals
  title: 'Rung 2: from the integrals'
  q: A voltage is 8 V for the first quarter of each period and 0 V for the rest. Find its average and the amplitude of its fundamental.
  steps:
  - do: The average is 8 · [[1|4]] = 2 V.
    because: The voltage is there for a quarter of the time.
  - do: Write u = ω_{0}t, so that a period is 2π and the voltage is on from 0 to [[π|2]]. Then a_{1} = [[1|π]] ∫ 8 cos u du = [[8|π]](sin [[π|2]] − sin 0) = [[8|π]] V.
    because: With u, the factor [[2|T]] and dt become [[1|π]] and du. The integral of the cosine is the sine.
  - do: b_{1} = [[1|π]] ∫ 8 sin u du = [[8|π]](cos 0 − cos [[π|2]]) = [[8|π]] V.
    because: The integral of the sine is minus the cosine.
  - do: The amplitude is √{([[8|π]])² + ([[8|π]])²} = [[8√{2}|π]] ≈ 3.60 V.
    because: The cosine part and the sine part are at right angles.
  a: Average 2 V, fundamental about 3.60 V
  check: 'Start the clock in the middle of the pulse, so that it is on from −[[π|4]] to [[π|4]]. Then the sine part is 0, and the cosine part is [[1|π]] · 8 · 2 sin [[π|4]] = [[16|π]] · 0.7071 ≈ 3.60 V. Moving the clock leaves the amplitude alone. The average is the area over the period: 8 · [[π|2]] ÷ 2π = 2 V.'
- id: electrical-engineering/frequency-laplace-and-fourier/fourier-series-and-spectra/ladder/rung-3-the-rms-value-of-a-sum
  title: 'Rung 3: the RMS value of a sum'
  q: Find the RMS value of v(t) = 3 + 4 cos ω_{0}t + 2 sin 3ω_{0}t, in volts.
  steps:
  - do: The averages of the three squares are 3² = 9, [[4²|2]] = 8 and [[2²|2]] = 2.
    because: A sinusoid's square averages half the square of its peak. A steady voltage's square is itself steady.
  - do: They add up to 19, so V_{rms} = √{19} ≈ 4.36 V.
    because: In the square of the sum, every product of two different parts averages to 0.
  a: About 4.36 V
  check: In a 1 Ω resistor the three parts deliver 9 W, 8 W and 2 W on average, 19 W in all, and √{19 W · 1 Ω} ≈ 4.36 V.
- id: electrical-engineering/frequency-laplace-and-fourier/fourier-series-and-spectra/ladder/rung-4-steady-voltage-from-pulses
  title: 'Rung 4: a steady voltage from pulses'
  q: A switch gives 10 V for 30% of every 20 μs and 0 V for the rest. An RC low-pass filter with a cutoff of 500 Hz follows, with nothing else on its output. For such pulses of height V that are on for the fraction D of the time, harmonic n has the amplitude [[2V|nπ]] times the size of sin nπD. Find the average at the output and the amplitude of the fundamental there.
  steps:
  - do: The average is 0.3 · 10 = 3 V, and the filter passes it whole.
    because: The gain at f = 0 is 1.
  - do: The fundamental is at 1 ÷ 20 μs = 50 kHz with the amplitude [[20|π]] sin 0.3π ≈ 6.37 · 0.809 ≈ 5.15 V.
    because: V = 10, n = 1 and D = 0.3 in the formula.
  - do: At 50 kHz the gain is [[1|√{1 + 100²}]] ≈ 0.01, so about 0.0515 V is left.
    because: "50 kHz is a hundred times the cutoff, two decades above it."
  a: "3 V, with about 51.5 mV of the fundamental on top"
  check: 'Over a whole period the capacitor''s current averages to 0, so the resistor keeps none of the average: 3 V. Two decades above the cutoff a tone is 40 dB down, and 5.15 V ÷ 100 = 51.5 mV. The formula for the pulses agrees with rung 2: V = 8 and D = [[1|4]] give [[16|π]] sin 45° ≈ 3.60 V.'
```

## Flash cards

```quarry-flash
- id: electrical-engineering/frequency-laplace-and-fourier/fourier-series-and-spectra/flash/what-is-a-harmonic-of-a
  q: What is a harmonic of a repeating wave?
  a: One of the pure tones that make up the wave, at a whole number times the wave's own frequency.
- id: electrical-engineering/frequency-laplace-and-fourier/fourier-series-and-spectra/flash/what-is-a0-in-a-fourier
  q: What is a_{0} in a Fourier series?
  a: The average of the wave over one period.
- id: electrical-engineering/frequency-laplace-and-fourier/fourier-series-and-spectra/flash/the-harmonic-amplitudes-of-a-square
  q: The harmonic amplitudes of a square wave between A and −A?
  a: '[[4A|nπ]] for odd n, and 0 for even n.'
- id: electrical-engineering/frequency-laplace-and-fourier/fourier-series-and-spectra/flash/how-does-a-linear-circuit-change
  q: A wave goes through a linear circuit whose parts keep their values. How does its spectrum change, in steady state?
  a: It multiplies each harmonic by its own H(jnω_{0}), and adds no new frequency.
```
