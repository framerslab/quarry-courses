---
id: d0202252-ea3b-55bb-aa6e-660cc0e68774
slug: transfer-functions-and-bode-plots
title: Transfer functions and Bode plots
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/frequency-laplace-and-fourier/transfer-functions-and-bode-plots
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Transfer functions and Bode plots

## In plain words

Through a closed door you hear the bass of a song and lose the cymbals, because the door treats low and high tones differently. A circuit with a capacitor or a coil does the same. Send in one sinusoid, let the circuit settle, and compare. Two numbers tell you what happened: the gain, and the **phase shift**, which is how far the output runs ahead or behind. The circuit's **transfer function** H(jω) packs both into one complex number for each frequency ω. A **Bode plot** draws them as two graphs, the gain in decibels and the phase shift in degrees. Along the bottom, every equal step multiplies the frequency by the same factor, so low and high tones get equal room.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Gain in dB, cutoff at 50,000 rad/s
    data:
      values:
      - w: "500"
        g: 0
      - w: "1.08k"
        g: 0
      - w: "2.32k"
        g: -0.01
      - w: "5k"
        g: -0.04
      - w: "10.8k"
        g: -0.2
      - w: "23.2k"
        g: -0.85
      - w: "50k"
        g: -3.01
      - w: "108k"
        g: -7.53
      - w: "232k"
        g: -13.53
      - w: "500k"
        g: -20.04
      - w: "1.08M"
        g: -26.7
      - w: "2.32M"
        g: -33.33
      - w: "5M"
        g: -40
    encoding:
      x:
        field: w
        type: nominal
        title: ω (rad/s)
        sort:
        - "500"
        - "1.08k"
        - "2.32k"
        - "5k"
        - "10.8k"
        - "23.2k"
        - "50k"
        - "108k"
        - "232k"
        - "500k"
        - "1.08M"
        - "2.32M"
        - "5M"
      "y":
        field: g
        type: quantitative
        title: dB
        scale:
          domain:
          - -45
          - 5
    layer:
    - mark: line
    - mark: point
      data:
        values:
        - w: "50k"
          g: -3.01
    - mark: text
      data:
        values:
        - w: "50k"
          g: -3.01
          label: −3 dB at 50k
      encoding:
        text:
          field: label
caption: The gain half of the worked example's Bode plot. It is flat at 0 dB at low frequencies, 3 dB down at the cutoff, and far above it falls 20 dB for each tenfold step in ω. Three steps along the bottom are a factor of ten.
```

![Gain in dB, cutoff at 50,000 rad/s. dB by ω (rad/s). From 0 at 500 level to 0 at 1.08k and down to −40 at 5M. −3.01 at 50k. Marked: −3 dB at 50k.](./assets/diagrams/transfer-functions-and-bode-plots-picture-1.svg)

## Why it works

In steady state every part with a fixed value obeys V = ZI, and the circuit's equations are linear. So the output phasor is the input phasor times one complex number, whatever the input's size. That number changes with ω only because jωL and [[1|jωC]] do. Multiplying by a complex number multiplies sizes and adds angles, which is why one number can hold a gain and a phase shift. It also explains the two scales of a Bode plot. When stages follow one another, their transfer functions multiply, so on paper their decibels add and their degrees add.

## The rule

For a linear circuit whose parts keep their values, in sinusoidal steady state, H(jω) = [[V_{out}|V_{in}]], one phasor divided by another. The gain is |H(jω)|. The phase shift is the angle of H(jω), which is the output's angle minus the input's. A common form is H(jω) = [[1|1 + jω/ω_{c}]], whose gain is [[1|√{1 + (ω/ω_{c})²}]] and whose phase shift is −arctan([[ω|ω_{c}]]). The **cutoff frequency** is where the gain has dropped to [[1|√{2}]] ≈ 0.707 of its largest value, about 3 dB down: ω_{c} in radians per second, or f_{c} = [[ω_{c}|2π]] in hertz.

## How to do it

1. Write the impedance of each part at ω, and find V_{out} ÷ V_{in} as you would in a DC circuit, often with a voltage divider.
2. For a circuit with one capacitor or one coil, multiply top and bottom until no small fractions are left and the bottom reads 1 + jω times something. That something is [[1|ω_{c}]] when the top is a plain number, or a number times jω.
3. Gain: the size of the top divided by the size of the bottom. Phase shift: the angle of the top minus the angle of the bottom.
4. Work out both numbers well below ω_{c}, at ω_{c} and well above it. Turn the gains into decibels.
5. Plot them against frequency, with one equal step for each factor of ten.
6. Check the ends: at ω = 0 a capacitor is a gap and a coil is a wire, and at very high ω they trade places.

## Worked example

```quarry-example
id: electrical-engineering/frequency-laplace-and-fourier/transfer-functions-and-bode-plots/example
title: A cable that dulls fast signals
q: A probe sends its signal through 8 kΩ, and the long cable to the meter acts like a 2.5 nF capacitor across the meter. The meter itself draws no current. Find H(jω) from the probe to the meter, and the cutoff frequency. Then find the gain and the phase shift at 37,500 rad/s and at 120,000 rad/s.
steps:
- do: The divider gives H(jω) = [[1/(jωC)|R + 1/(jωC)]] = [[1|1 + jωRC]].
  because: The output is the capacitor's share of the total impedance. Multiplying top and bottom by jωC clears the small fractions.
- do: RC = (8 × 10³)(2.5 × 10^{−9}) = 2 × 10^{−5} s, so ω_{c} = 50,000 rad/s and f_{c} = 50,000 ÷ 2π ≈ 7,960 Hz.
  because: The bottom is 1 + jω/ω_{c} when ω_{c} = [[1|RC]].
- do: At 37,500 rad/s, [[ω|ω_{c}]] = 0.75. The gain is [[1|√{1 + 0.75²}]] = [[1|1.25]] = 0.8, or −1.94 dB, and the phase shift is −arctan 0.75 ≈ −36.9°.
  because: The size of 1 + jx is √{1 + x²} and its angle is arctan x. An angle in the bottom counts with a minus sign.
- do: At 120,000 rad/s, [[ω|ω_{c}]] = 2.4. The gain is [[1|√{1 + 2.4²}]] = [[1|2.6]] ≈ 0.385, or −8.30 dB, and the phase shift is −arctan 2.4 ≈ −67.4°.
  because: Above the cutoff the part with j is the larger one, so the angle is past −45°.
a: |-
  H(jω) = [[1|1 + jω/50,000]], with f_{c} ≈ 7.96 kHz
  At 37,500 rad/s: gain 0.8 (−1.94 dB), phase shift about −36.9°
  At 120,000 rad/s: gain about 0.385 (−8.30 dB), phase shift about −67.4°
check: The capacitor has [[1|ωC]] ≈ 10,667 Ω at 37,500 rad/s and 3,333 Ω at 120,000 rad/s. With the 8 kΩ the whole path is 13,333 Ω and 8,667 Ω. And 10,667 ÷ 13,333 ≈ 0.8, and 3,333 ÷ 8,667 ≈ 0.385. The angles are −arctan [[8,000|10,667]] ≈ −36.9° and −arctan [[8,000|3,333]] ≈ −67.4°.
visual:
  kind: value_rows
  params:
    headings:
    - ω ÷ cutoff
    - Gain
    - Phase shift
    rows:
    - - "0.1"
      - −0.04 dB
      - −5.7°
    - - "1"
      - −3.01 dB
      - −45°
    - - "10"
      - −20.04 dB
      - −84.3°
    - - "100"
      - −40.0 dB
      - −89.4°
    focus:
    - 2
  caption: The same H(jω) at four more frequencies, from a tenth of the cutoff to a hundred times it.
```

## The trap

Mixing radians and hertz. [[1|RC]] is ω_{c}, in radians per second. To mark it on an axis in hertz, divide by 2π first. A cutoff that is off by a factor of about 6.28 is nearly always this slip.

## Other ways to see it

```quarry-ways
- label: As a test, one frequency at a time
  text: Feed a circuit a sinusoid at a low frequency and write down its gain and its phase shift. Raise the frequency, wait, and write down two numbers again. After a dozen frequencies you can draw both graphs, and you never had to look inside the box. The formula for H(jω) gives the same graphs from the parts, before anything is built.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Phase shift in degrees
        data:
          values:
          - w: "500"
            p: -0.6
          - w: "1.08k"
            p: -1.2
          - w: "2.32k"
            p: -2.7
          - w: "5k"
            p: -5.7
          - w: "10.8k"
            p: -12.2
          - w: "23.2k"
            p: -24.9
          - w: "50k"
            p: -45
          - w: "108k"
            p: -65.2
          - w: "232k"
            p: -77.8
          - w: "500k"
            p: -84.3
          - w: "1.08M"
            p: -87.3
          - w: "2.32M"
            p: -88.8
          - w: "5M"
            p: -89.4
        encoding:
          x:
            field: w
            type: nominal
            title: ω (rad/s)
            sort:
            - "500"
            - "1.08k"
            - "2.32k"
            - "5k"
            - "10.8k"
            - "23.2k"
            - "50k"
            - "108k"
            - "232k"
            - "500k"
            - "1.08M"
            - "2.32M"
            - "5M"
          "y":
            field: p
            type: quantitative
            title: degrees
            scale:
              domain:
              - -90
              - 0
        layer:
        - mark: line
        - mark: point
          data:
            values:
            - w: "50k"
              p: -45
        - mark: text
          data:
            values:
            - w: "50k"
              p: -45
              label: −45° at 50k
          encoding:
            text:
              field: label
    caption: The second graph of the worked example's Bode plot. Three steps along the bottom are a factor of ten. The output falls behind the input, by 45° at 50,000 rad/s and by nearly 90° at very high frequencies.
- label: As an arrow that turns and shrinks
  text: Draw the input's phasor as an arrow of length 1 that points right. The output's phasor is then H(jω) itself. In the worked example's circuit it starts out level with the input and equally long. As ω rises it swings clockwise and shrinks. At one frequency it is 0.5 − j0.5, which is 0.707 long and points 45° down. Its tip travels along a half circle and closes in on the origin.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 10
        - 0
        - in
      - - 0
        - 0
        - 5
        - -5
        - out
      guides: []
      angle:
      - - 0
        - 1
        - φ
    caption: Ten squares are 1. The input is 1 ∠ 0° and the output is 0.5 − j0.5 ≈ 0.707 ∠ −45°, so the phase shift φ is −45°.
- label: Why the frequency axis multiplies
  text: A tenfold step in frequency is a **decade**, and a doubling is an **octave**. The range of hearing, about 20 Hz to 20 kHz, is three decades. On an axis marked in equal hertz, everything below 1 kHz would sit in the first twentieth of the page. With equal decades each part gets a third. It helps in another way too. In the formula [[1|1 + jω/ω_{c}]] only the ratio [[ω|ω_{c}]] counts, so a circuit of this kind with ten times the ω_{c} has the same curve, moved one decade to the right.
```

## Common mistakes

```quarry-counter
- wrong: At ω = ω_{c}, H = [[1|1 + j]], so the gain is [[1|1 + 1]] = 0.5.
  why: "1 and j are at right angles, so the size of 1 + j is √{1² + 1²} = √{2}, not 2."
  right: The gain is [[1|√{2}]] ≈ 0.707. In one resistance it is the power that is halved.
- wrong: Nothing above the cutoff frequency gets through.
  why: The gain bends down gradually. The cutoff is a mark on a smooth curve, not a wall.
  right: At twice the cutoff of [[1|1 + jω/ω_{c}]], the gain is still [[1|√{5}]] ≈ 0.447.
```

## Tips

- [[ω|ω_{c}]] and [[f|f_{c}]] are the same number, because the 2π cancels. Use whichever unit you were given.
- A phase shift of −45° marks the cutoff of [[1|1 + jω/ω_{c}]].
- A negative phase shift means that the output lags the input.

## Reminders

```quarry-remind
- skill: Impedance and AC steady state
  text: A transfer function is the output phasor divided by the input phasor, found with the impedances R, jωL and [[1|jωC]].
- skill: The size and the angle of a quotient
  text: To divide complex numbers, divide their sizes and subtract their angles.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/frequency-laplace-and-fourier/transfer-functions-and-bode-plots/ladder/rung-1-use-a-transfer-function
  title: 'Rung 1: use a transfer function'
  q: At 300 rad/s a circuit has H(j300) = 0.25 ∠ −60°. Its input is 8 cos(300t + 10°) V. Write the steady output, and give the gain in decibels.
  steps:
  - do: 'Output phasor: (0.25 ∠ −60°)(8 ∠ 10°) = 2 ∠ −50° V.'
    because: 'The transfer function multiplies the input phasor: sizes multiply and angles add.'
  - do: v_{out}(t) = 2 cos(300t − 50°) V, and 20 log_{10} 0.25 ≈ −12.0 dB.
    because: The frequency stays the input's. The gain is 0.25.
  a: "2 cos(300t − 50°) V, and about −12.0 dB"
  check: The peaks give 2 ÷ 8 = 0.25, and the angles give −50° − 10° = −60°.
- id: electrical-engineering/frequency-laplace-and-fourier/transfer-functions-and-bode-plots/ladder/rung-2-a-coil-in-the-divider
  title: 'Rung 2: a coil in the divider'
  q: A 90 Ω resistor and an ideal 15 mH coil are in series across the input, and the output is taken across the resistor. Find H(jω) and ω_{c}, and the gain and phase shift at 12,000 rad/s.
  steps:
  - do: H(jω) = [[R|R + jωL]] = [[1|1 + jωL/R]].
    because: The output is the resistor's share. Dividing top and bottom by R leaves 1 on top.
  - do: ω_{c} = [[R|L]] = [[90|0.015]] = 6,000 rad/s.
    because: The bottom is 1 + jω/ω_{c} when ω_{c} = [[R|L]].
  - do: At 12,000 rad/s, [[ω|ω_{c}]] = 2, so the gain is [[1|√{5}]] ≈ 0.447, or −6.99 dB, and the phase shift is −arctan 2 ≈ −63.4°.
    because: "1 + j2 has the size √{5} and the angle arctan 2."
  a: H(jω) = [[1|1 + jω/6,000]]; gain about 0.447 (−6.99 dB), phase shift about −63.4°
  check: At 12,000 rad/s the coil has j180 Ω. The path is √{90² + 180²} ≈ 201.2 Ω, and 90 ÷ 201.2 ≈ 0.447. The path's angle is arctan [[180|90]] ≈ 63.4°, and the output lags by that much.
- id: electrical-engineering/frequency-laplace-and-fourier/transfer-functions-and-bode-plots/ladder/rung-3-a-divider-with-two-resistors
  title: 'Rung 3: a divider with two resistors'
  q: The input feeds a node through 6 kΩ. From the node to ground run a 3 kΩ resistor and, beside it, a 0.05 μF capacitor. The output is the node's voltage. Find the gain at very low frequencies and the cutoff frequency in hertz.
  steps:
  - do: Take the capacitor out. The Thevenin voltage at its terminals is [[3|6 + 3]]V_{in} = [[1|3]]V_{in}, and the Thevenin resistance is [[6 · 3|6 + 3]] = 2 kΩ.
    because: One resistor and one voltage make the same divider as in the worked example.
  - do: H(jω) = [[1/3|1 + jωR_{th}C]], so at very low frequencies the gain is [[1|3]], or −9.54 dB.
    because: At ω = 0 the capacitor is a gap, and only the two resistors are left.
  - do: ω_{c} = [[1|(2,000)(0.05 × 10^{−6})]] = 10,000 rad/s, so f_{c} ≈ 1,590 Hz.
    because: The capacitor sees 2 kΩ, not 6 kΩ.
  a: Gain [[1|3]] (about −9.54 dB), and f_{c} ≈ 1,590 Hz
  check: At 10,000 rad/s the capacitor has j0.0005 S, the same size as [[1|6,000]] + [[1|3,000]] = 0.0005 S. Equal parts at right angles are the sign of a cutoff. With the capacitor taken out, 3 ÷ (6 + 3) is the gain.
- id: electrical-engineering/frequency-laplace-and-fourier/transfer-functions-and-bode-plots/ladder/rung-4-two-stages-in-a-row
  title: 'Rung 4: two stages in a row'
  q: Two stages, each with H(jω) = [[1|1 + jf/2,000]] and f in hertz, follow one another, and neither disturbs the other. Find the gain and phase shift of the pair at 2,000 Hz. Then find the pair's own cutoff frequency.
  steps:
  - do: At 2,000 Hz each stage has −3.01 dB and −45°, so the pair has −6.02 dB and −90°.
    because: The transfer functions multiply, so decibels add and degrees add.
  - do: 'With x = [[f|2,000]], the pair''s gain is [[1|√{1 + x²}]] · [[1|√{1 + x²}]] = [[1|1 + x²]]. Set it to [[1|√{2}]]: x² = √{2} − 1 ≈ 0.414.'
    because: The pair's largest gain is 1, and its cutoff is where the gain is 0.707 of that.
  - do: x ≈ 0.6436, so f ≈ 0.6436 · 2,000 ≈ 1,287 Hz.
    because: Take the root and multiply by 2,000 Hz.
  a: −6.02 dB and −90° at 2,000 Hz; the pair's cutoff is about 1,287 Hz
  check: At 1,287 Hz each stage has the gain [[1|√{1.414}]] ≈ 0.841, and 0.841² ≈ 0.707. At 2,000 Hz the pair has [[1|(1 + j)²]] = [[1|2j]] = −0.5j, a gain of a half at −90°.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/frequency-laplace-and-fourier/transfer-functions-and-bode-plots/flash/what-does-h-j-tell-you
  q: What does H(jω) tell you about a circuit?
  a: Its size is the gain at ω, and its angle is the phase shift at ω.
- id: electrical-engineering/frequency-laplace-and-fourier/transfer-functions-and-bode-plots/flash/what-is-the-cutoff-frequency
  q: What is the cutoff frequency?
  a: Where the gain has dropped to about 0.707 of its largest value, which is about 3 dB down.
- id: electrical-engineering/frequency-laplace-and-fourier/transfer-functions-and-bode-plots/flash/which-two-graphs-make-a-bode
  q: Which two graphs make a Bode plot?
  a: The gain in decibels and the phase shift in degrees, each against frequency on an axis with equal steps for equal factors.
- id: electrical-engineering/frequency-laplace-and-fourier/transfer-functions-and-bode-plots/flash/h-1-1-j2-the-gain
  q: H = [[1|1 + j2]]. The gain?
  a: '[[1|√{5}]] ≈ 0.447, about −7 dB.'
```
