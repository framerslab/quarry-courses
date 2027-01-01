---
id: "0f60824b-8c7a-5296-88fd-74cf02d256fb"
slug: band-pass-and-band-stop-filters
title: Band-pass and band-stop filters
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/frequency-laplace-and-fourier/band-pass-and-band-stop-filters
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Band-pass and band-stop filters

## In plain words

Turning a radio's dial keeps one station and turns down the ones below and above it. A circuit that does this is a **band-pass filter**: it passes one band of frequencies. Its opposite, a **band-stop filter**, turns down one band and passes the rest. A very narrow band-stop filter is also called a notch filter, and it can take a single unwanted tone out of a recording. You know a circuit that does both. In a series loop of a resistor, a coil and a capacitor, the coil and the capacitor cancel at the natural frequency. With ideal parts the whole input then appears across the resistor, and none across the other two together. So the resistor gives the band-pass output, and the coil and capacitor together give the band-stop output.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Gain of the two outputs, Q = 10
    data:
      values:
      - f: 10
        g: 0.103
      - f: 11
        g: 0.131
      - f: 12
        g: 0.172
      - f: 13
        g: 0.238
      - f: 13.8
        g: 0.33
      - f: 14.4
        g: 0.446
      - f: 14.8
        g: 0.567
      - f: 15.14
        g: 0.707
      - f: 15.4
        g: 0.835
      - f: 15.6
        g: 0.928
      - f: 15.75
        g: 0.979
      - f: 15.9155
        g: 1
      - f: 16.1
        g: 0.974
      - f: 16.25
        g: 0.923
      - f: 16.45
        g: 0.834
      - f: 16.74
        g: 0.703
      - f: 17.1
        g: 0.571
      - f: 17.6
        g: 0.444
      - f: 18.3
        g: 0.336
      - f: 19.2
        g: 0.256
      - f: 20.5
        g: 0.192
      - f: 22
        g: 0.15
    encoding:
      x:
        field: f
        type: quantitative
        title: frequency (kHz)
        scale:
          domain:
          - 10
          - 22
      "y":
        field: g
        type: quantitative
        title: gain
        scale:
          domain:
          - 0
          - 1.1
    layer:
    - mark: line
    - mark:
        type: line
        strokeDash:
        - 4
        - 3
      data:
        values:
        - f: 10
          g: 0.995
        - f: 11
          g: 0.991
        - f: 12
          g: 0.985
        - f: 13
          g: 0.971
        - f: 13.8
          g: 0.944
        - f: 14.4
          g: 0.895
        - f: 14.8
          g: 0.824
        - f: 15.14
          g: 0.707
        - f: 15.4
          g: 0.55
        - f: 15.6
          g: 0.372
        - f: 15.75
          g: 0.205
        - f: 15.9155
          g: 0
        - f: 16.1
          g: 0.225
        - f: 16.25
          g: 0.384
        - f: 16.45
          g: 0.551
        - f: 16.74
          g: 0.711
        - f: 17.1
          g: 0.821
        - f: 17.6
          g: 0.896
        - f: 18.3
          g: 0.942
        - f: 19.2
          g: 0.967
        - f: 20.5
          g: 0.981
        - f: 22
          g: 0.989
    - mark: text
      data:
        values:
        - f: 13.8
          g: 0.33
          label: band-pass
        - f: 17.6
          g: 0.896
          label: band-stop
      encoding:
        text:
          field: label
caption: The worked example's loop. Across the resistor (solid) the gain peaks at 1 at 15.9 kHz. Across the coil and capacitor together (dashed) it drops to 0 there. The curves cross at the two edges, where both are 0.707.
```

![Gain of the two outputs, Q = 10. gain by frequency (kHz). Solid line: from 0.103 at 10 up to 1 at 15.9155 and down to 0.15 at 22. Dashed line: from 0.995 at 10 down to 0 at 15.9155 and up to 0.989 at 22. Marked: band-pass and band-stop.](./assets/diagrams/band-pass-and-band-stop-filters-picture-1.svg)

## Why it works

The resistor's share of the input is R ÷ Z, with Z = R + j(ωL − [[1|ωC]]). At the center the bracket is 0 and the share is 1. The gain falls to 0.707 where the bracket is as large as R, either way, because then the size of Z is √{2}R. Setting it to +R and to −R gives the two edges. Solving both shows that the edges differ by [[R|L]] and that their product is [[1|LC]] = ω_{0}². The coil and capacitor together have what the resistor lacks, so by Kirchhoff's voltage law their transfer function is 1 minus the resistor's.

## The rule

For a series loop with ideal parts, f_{0} = [[1|2π√{LC}]] and Q = [[2πf_{0}L|R]]. Band-pass, across R: H = [[1|1 + jQ(f/f_{0} − f_{0}/f)]]. Band-stop, across L and C together: 1 minus that H, which is 0 at f_{0}. The band-pass gain is 0.707 at two edges f_{1} and f_{2} with f_{2} − f_{1} = [[f_{0}|Q]] = [[R|2πL]] and f_{1}f_{2} = f_{0}². A coil with a resistance r of its own lowers the band-pass peak to [[R|R + r]] and puts R + r in place of R in its Q and its bandwidth. It lifts the band-stop floor to [[r|R + r]].

## How to do it

1. Find f_{0} from L and C, then Q and the bandwidth [[f_{0}|Q]].
2. Take the output across R to keep the band, or across L and C together to remove it.
3. For the gain at another frequency, work out x = Q([[f|f_{0}]] − [[f_{0}|f]]). The band-pass gain is [[1|√{1 + x²}]], and the band-stop gain is the size of x divided by √{1 + x²}.
4. To design a loop, start from the bandwidth: L = [[R|2π(f_{2} − f_{1})]]. Then C = [[1|(2πf_{0})²L]].
5. For a wide band, use a high-pass stage with its cutoff at the lower edge, a buffer, and a low-pass stage with its cutoff at the upper edge. The farther apart the two cutoffs lie, the closer the true edges are to them.

## Worked example

```quarry-example
id: electrical-engineering/frequency-laplace-and-fourier/band-pass-and-band-stop-filters/example
title: Listening for one tone
q: A tracking tag sends one tone, and its receiver uses a series loop of 5 mH, 20 nF and 50 Ω with the output across the resistor. Find the center, Q and the bandwidth. By how many decibels is a tone at twice the center frequency turned down?
steps:
- do: LC = (5 × 10^{−3})(20 × 10^{−9}) = 10^{−10} s², so ω_{0} = 100,000 rad/s and f_{0} ≈ 15.9 kHz.
  because: The center is the natural frequency [[1|√{LC}]].
- do: Q = [[ω_{0}L|R]] = [[500|50]] = 10, and the bandwidth is 15.9 ÷ 10 ≈ 1.59 kHz.
  because: At the center the coil has 500 Ω.
- do: At f = 2f_{0}, x = 10(2 − [[1|2]]) = 15.
  because: '[[f|f_{0}]] = 2 and [[f_{0}|f]] = [[1|2]].'
- do: The gain is [[1|√{1 + 15²}]] = [[1|√{226}]] ≈ 0.0665, which is −23.5 dB.
  because: The band-pass gain is 1 over the size of 1 + jx.
a: |-
  Center 15.9 kHz, Q = 10, bandwidth about 1.59 kHz
  A tone at twice the center comes out about 23.5 dB down
check: At 200,000 rad/s the coil has 1,000 Ω and the capacitor 250 Ω, which leaves 750 Ω. The divider gives 50 ÷ √{50² + 750²} ≈ 0.0665. And the bandwidth is [[R|2πL]] = [[50|2π · 0.005]] ≈ 1,592 Hz.
```

## The trap

Taking the band-pass output across the capacitor or the coil alone. At the center each of them has Q times the input: with Q = 10 and a 2 V input that is 20 V, and a larger input can make a voltage that is dangerous to touch. The output that peaks at 1 times the input is the resistor's, and the one that dips to 0 is that of the coil and capacitor together.

## Other ways to see it

```quarry-ways
- label: As three parts that share the input
  text: Far below the center the capacitor's impedance is huge and takes nearly all the voltage. Far above, the coil's is huge and does the same. Only near the center do the two cancel and leave the voltage to the resistor. A small resistor needs the canceling to be nearly exact, so its band is narrow.
- label: As a high-pass and a low-pass in a chain
  text: For a wide band, put a high-pass filter first, then a buffer, then a low-pass filter with a higher cutoff. The first removes what is too low and the second what is too high. What survives both is the band in between, with its edges close to the two cutoffs when those lie far apart.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - High-pass
        - over 200 Hz
      - - Buffer
        - no loading
      - - Low-pass
        - under 5 kHz
      - - Together
        - ≈ 0.2 to 5 kHz
    caption: Two one-pole filters with a buffer between them make a wide band-pass filter.
```

## Common mistakes

```quarry-counter
- wrong: A band with edges at 800 Hz and 1,250 Hz has its center halfway between them, at 1,025 Hz.
  why: The coil and the capacitor trade places when the frequency is multiplied and when it is divided by one factor, so equal factors match, not equal distances.
  right: 'The center is √{800 · 1,250} = 1,000 Hz: 1,000 ÷ 800 and 1,250 ÷ 1,000 are both 1.25.'
- wrong: The two outputs cross at a gain of 0.5, since together they make 1.
  why: They add up to 1 as complex numbers. At an edge one is 45° ahead and the other 45° behind.
  right: 'Both gains are [[1|√{2}]] ≈ 0.707 there. Their squares make 1: [[1|2]] + [[1|2]].'
```

## Tips

- For a high Q the center lies almost halfway between the edges. For a low Q use the square root.
- Smaller R, narrower band, as long as the coil's own resistance is smaller still.
- On a Bode plot, a band-pass curve of this kind is the same on both sides of f_{0}.

## Reminders

```quarry-remind
- skill: Resonance curves, Q, and bandwidth
  text: The current in a series loop peaks at f_{0} = [[1|2π√{LC}]], and the hill is [[f_{0}|Q]] wide. The resistor's voltage follows the current, so it has the same hill.
- skill: Low-pass and high-pass filters, passive and active
  text: A buffer between two stages lets you multiply their gains.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/frequency-laplace-and-fourier/band-pass-and-band-stop-filters/ladder/rung-1-from-the-two-edges
  title: 'Rung 1: from the two edges'
  q: A series-loop band-pass filter is 3 dB down at 800 Hz and at 1,250 Hz. Find its center, its bandwidth and Q.
  steps:
  - do: f_{0} = √{800 · 1,250} = √{1,000,000} = 1,000 Hz.
    because: The product of the edges is f_{0}².
  - do: The bandwidth is 1,250 − 800 = 450 Hz, and Q = 1,000 ÷ 450 ≈ 2.22.
    because: Bandwidth is [[f_{0}|Q]], solved for Q.
  a: "1,000 Hz, 450 Hz, Q ≈ 2.22"
  check: At 1,250 Hz, x = [[1,000|450]](1.25 − 0.8) = 1, so the gain is [[1|√{2}]], as an edge must have.
- id: electrical-engineering/frequency-laplace-and-fourier/band-pass-and-band-stop-filters/ladder/rung-2-a-notch-with-a-real-coil
  title: 'Rung 2: a notch with a real coil'
  q: A band-stop filter has a 390 Ω resistor in series with a coil and a capacitor, and the output is taken across the coil and capacitor together. The coil's wire has 10 Ω of its own. How far down is the tone at the center?
  steps:
  - do: At the center the coil and capacitor cancel, and 10 Ω is left between the output terminals.
    because: The reactances cancel, but the resistance of the wire stays.
  - do: The gain is 10 ÷ (390 + 10) = 0.025, or −32.0 dB.
    because: What is left is a divider of two resistances.
  a: About 32 dB down, and not removed completely
  check: "0.025 is a quarter of a tenth: −20 − 12 = −32 dB."
- id: electrical-engineering/frequency-laplace-and-fourier/band-pass-and-band-stop-filters/ladder/rung-3-a-wide-band-from-two-stages
  title: 'Rung 3: a wide band from two stages'
  q: A one-pole high-pass stage with a cutoff of 200 Hz feeds a buffer, and the buffer feeds a one-pole low-pass stage with a cutoff of 5,000 Hz. Far inside its own band each part has a gain of 1. Find the gain of the chain at 1,000 Hz and at 100 Hz.
  steps:
  - do: At 1,000 Hz the high-pass stage has [[5|√{1 + 5²}]] ≈ 0.981, and the low-pass stage has [[1|√{1 + 0.2²}]] ≈ 0.981.
    because: "1,000 ÷ 200 = 5 and 1,000 ÷ 5,000 = 0.2."
  - do: The chain has 0.981 · 0.981 ≈ 0.962, or −0.34 dB.
    because: The buffer keeps the stages apart, so their gains multiply.
  - do: At 100 Hz the high-pass stage has [[0.5|√{1 + 0.5²}]] ≈ 0.447 and the low-pass stage about 1. The chain has about 0.447, or −7.0 dB.
    because: "100 Hz is an octave below the first cutoff and far below the second."
  a: About 0.962 (−0.34 dB) at 1,000 Hz, and about 0.447 (−7.0 dB) at 100 Hz
  check: "1,000 is √{200 · 5,000}, the middle of the band on a Bode plot, so the two stages take equal amounts there, and [[1|1 + 0.2²]] = [[1|1.04]] ≈ 0.962. At 100 Hz the high-pass gain is [[1|√{1 + 2²}]] = [[1|√{5}]] ≈ 0.447."
- id: electrical-engineering/frequency-laplace-and-fourier/band-pass-and-band-stop-filters/ladder/rung-4-a-notch-to-order
  title: 'Rung 4: a notch to order'
  q: Design a series-loop notch filter with ideal parts, centered at 50 kHz, with 3 dB edges 4 kHz apart and a 100 Ω resistor. Find Q, L, C and the two edges.
  steps:
  - do: Q = 50 ÷ 4 = 12.5.
    because: 'The band-stop output has the same edges as the band-pass output: at the edges x is 1 or −1, and both gains are 0.707.'
  - do: L = [[100|2π · 4,000]] ≈ 3.98 mH.
    because: The bandwidth in hertz is [[R|2πL]].
  - do: C = [[1|(2π · 50,000)²(3.98 × 10^{−3})]] ≈ 2.55 nF.
    because: Square ω_{0} = [[1|√{LC}]] and solve for C.
  - do: f_{2} − f_{1} = 4 kHz and f_{1}f_{2} = 2,500 kHz² give f_{1} ≈ 48.04 kHz and f_{2} ≈ 52.04 kHz.
    because: 'Put f_{2} = f_{1} + 4 into the product: f_{1}² + 4f_{1} − 2,500 = 0, so f_{1} = −2 + √{2,504}.'
  a: Q = 12.5, L ≈ 3.98 mH, C ≈ 2.55 nF, edges at about 48.04 and 52.04 kHz
  check: 'At the center the coil has 2π · 50,000 · 0.00398 ≈ 1,250 Ω, which is 12.5 times the 100 Ω, and the capacitor has 1 ÷ (2π · 50,000 · 2.55 × 10^{−9}) ≈ 1,250 Ω as well. The edges fit too: 52.04 − 48.04 = 4, and 48.04 · 52.04 ≈ 2,500.'
```

## Flash cards

```quarry-flash
- id: electrical-engineering/frequency-laplace-and-fourier/band-pass-and-band-stop-filters/flash/series-r-l-and-c-where
  q: Series R, L and C. Where do you take the band-stop output?
  a: Across the coil and the capacitor together. At f_{0} they cancel, so the output there is 0.
- id: electrical-engineering/frequency-laplace-and-fourier/band-pass-and-band-stop-filters/flash/edges-at-2-khz-and-8
  q: A series-loop band-pass filter has edges at 2 kHz and 8 kHz. What is its center frequency?
  a: "4 kHz, because √{2 · 8} = 4."
- id: electrical-engineering/frequency-laplace-and-fourier/band-pass-and-band-stop-filters/flash/a-real-notch-lets-a-little
  q: A real notch lets a little of its center tone through. Why?
  a: The coil's wire has resistance, and that part does not cancel.
```
