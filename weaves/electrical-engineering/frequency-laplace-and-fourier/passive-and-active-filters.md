---
id: a76ada75-e150-5029-be17-8b4b30c1ceba
slug: passive-and-active-filters
title: Low-pass and high-pass filters, passive and active
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/frequency-laplace-and-fourier/passive-and-active-filters
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Low-pass and high-pass filters, passive and active

## In plain words

A filter is a circuit that keeps some frequencies and turns the others down, as a sieve keeps stones and lets sand through. A **low-pass filter** passes slow changes and turns fast ones down. A **high-pass filter** does the opposite, and it blocks a steady voltage completely. One resistor and one capacitor in series make either kind. At low frequencies the capacitor acts as a gap, so nearly the whole input appears across it. At high frequencies it acts as a wire, and the input appears across the resistor. So you choose where to take the output. A filter made of resistors, capacitors and coils alone is **passive**. An **active filter** adds an amplifier, which can make the signal larger and can keep the next circuit from disturbing the filter.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: 'Gain in dB: low-pass and high-pass'
    data:
      values:
      - r: "0.01"
        g: 0
      - r: "0.0215"
        g: 0
      - r: "0.0464"
        g: -0.01
      - r: "0.1"
        g: -0.04
      - r: "0.215"
        g: -0.2
      - r: "0.464"
        g: -0.85
      - r: "1"
        g: -3.01
      - r: "2.15"
        g: -7.5
      - r: "4.64"
        g: -13.53
      - r: "10"
        g: -20.04
      - r: "21.5"
        g: -26.66
      - r: "46.4"
        g: -33.33
      - r: "100"
        g: -40
    encoding:
      x:
        field: r
        type: nominal
        title: frequency ÷ cutoff
        sort:
        - "0.01"
        - "0.0215"
        - "0.0464"
        - "0.1"
        - "0.215"
        - "0.464"
        - "1"
        - "2.15"
        - "4.64"
        - "10"
        - "21.5"
        - "46.4"
        - "100"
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
    - mark:
        type: line
        strokeDash:
        - 4
        - 3
      data:
        values:
        - r: "0.01"
          g: -40
        - r: "0.0215"
          g: -33.35
        - r: "0.0464"
          g: -26.68
        - r: "0.1"
          g: -20.04
        - r: "0.215"
          g: -13.55
        - r: "0.464"
          g: -7.52
        - r: "1"
          g: -3.01
        - r: "2.15"
          g: -0.85
        - r: "4.64"
          g: -0.2
        - r: "10"
          g: -0.04
        - r: "21.5"
          g: -0.01
        - r: "46.4"
          g: 0
        - r: "100"
          g: 0
    - mark: text
      data:
        values:
        - r: "21.5"
          g: -26.66
          label: low-pass
        - r: "0.0464"
          g: -26.68
          label: high-pass
        - r: "1"
          g: -3.01
          label: both −3 dB at 1
      encoding:
        text:
          field: label
caption: The two outputs of one RC pair, low-pass solid and high-pass dashed. They are mirror images, and they cross at the cutoff frequency, where both are 3 dB down.
```

![Gain in dB: low-pass and high-pass. dB by frequency ÷ cutoff. Solid line: from 0 at 0.01 level to 0 at 0.0215 and down to −40 at 100. Dashed line: from −40 at 0.01 up to 0 at 46.4 and level to 0 at 100. Marked: low-pass, high-pass and both −3 dB at 1.](./assets/diagrams/passive-and-active-filters-picture-1.svg)

## Why it works

The resistor's voltage and the capacitor's voltage add up to the input at every instant, by Kirchhoff's voltage law. So the two transfer functions add up to 1, and what one output loses the other one has. They add as complex numbers: at the cutoff each has the size 0.707, 90° apart. A resistor that loads the output is one more resistance in the circuit. It changes the Thevenin resistance that the capacitor sees, and so the cutoff. An amplifier that draws no current at its input, and holds its output voltage whatever the load takes, keeps the two sides apart. It is called a buffer, and the next unit builds one.

## The rule

For R and C in series with nothing else connected to the output, both filters have f_{c} = [[1|2πRC]]. Low-pass, across C: H = [[1|1 + jf/f_{c}]], with the gain [[1|√{1 + (f/f_{c})²}]]. High-pass, across R: H = [[jf/f_{c}|1 + jf/f_{c}]], with the gain [[f/f_{c}|√{1 + (f/f_{c})²}]]. With a coil in place of the capacitor, f_{c} = [[R|2πL]], and the outputs swap: across R is low-pass and across L is high-pass. When a resistor loads the output, use for R the Thevenin resistance that the capacitor or coil sees. A load across the capacitor also lowers the gain at low frequencies, and a load across the coil lowers it at high frequencies, as in any divider. A buffered filter with an amplifier of gain K has K times these.

## How to do it

1. Replace the capacitor by a gap and then by a wire, and see which tones reach the output.
2. Find the resistance that the capacitor sees, with the source off and the load included.
3. Compute f_{c} = [[1|2πRC]] with that resistance.
4. To design a filter, choose f_{c} between what you want to keep and what you want to lose. Pick C first, then R = [[1|2πf_{c}C]].
5. Work out the gain at the tone you keep and at the tone you lose. If the second is still too large, add a buffered stage.
6. Keep the load at least ten times R, or put a buffer in front of it.

## Worked example

```quarry-example
id: electrical-engineering/frequency-laplace-and-fourier/passive-and-active-filters/example
title: Keep the tilt, lose the shaking
q: A tilt sensor on a small boat gives a voltage that swings slowly, at about 0.5 Hz. The engine adds a shaking at 40 Hz. Design a low-pass filter with f_{c} = 4 Hz from a 2.2 μF capacitor, and find what it does to each of the two. The circuit after it draws almost no current.
steps:
- do: R = [[1|2πf_{c}C]] = [[1|2π(4)(2.2 × 10^{−6})]] ≈ 18,100 Ω.
  because: Solve f_{c} = [[1|2πRC]] for R. Nothing loads the output, so R is all that the capacitor sees.
- do: Take the output across the capacitor.
  because: At low frequencies the capacitor is close to a gap, so the slow swing appears across it.
- do: At 0.5 Hz, [[f|f_{c}]] = 0.125, and the gain is [[1|√{1 + 0.125²}]] ≈ 0.992, or −0.07 dB.
  because: The tilt lies well below the cutoff.
- do: At 40 Hz, [[f|f_{c}]] = 10, and the gain is [[1|√{1 + 10²}]] ≈ 0.0995, or −20.0 dB.
  because: A decade above its cutoff, a one-pole low-pass filter is about 20 dB down.
a: |-
  R ≈ 18.1 kΩ
  The tilt keeps about 99% of its size, and the shaking keeps about 10%
check: At 40 Hz the capacitor has [[1|ωC]] ≈ 1,810 Ω, a tenth of R. The divider gives 1,810 ÷ √{18,100² + 1,810²} ≈ 0.0995. At 0.5 Hz it has about 144,700 Ω, and 144,700 ÷ √{18,100² + 144,700²} ≈ 0.992.
```

## The trap

Wiring two RC stages directly together and multiplying their gains. The second stage draws current through the first stage's resistor. For two equal low-pass stages the gain at ω = [[1|RC]] is [[1|3]], not 0.707 · 0.707 = [[1|2]]. Multiply when a buffer stands between them. Without one, work out the whole circuit at once.

## Other ways to see it

```quarry-ways
- label: At the two extremes
  text: Before any formula, ask what each output gets when the frequency is very low and when it is very high. Draw the capacitor as a gap, then as a wire. Two small drawings tell you which kind of filter you have. The formula is needed only for the place where one behavior turns into the other.
  visual:
    kind: value_rows
    params:
      headings:
      - Output across
      - Low tones
      - High tones
      rows:
      - - capacitor
        - pass
        - turned down
      - - resistor
        - turned down
        - pass
      focus: []
    caption: One resistor and one capacitor in series, with the output taken across one part or the other.
- label: As a race with the time constant
  text: After a sudden change of the input, a capacitor fed through a resistor makes up about 63% of the difference in one time constant, RC. A slow wave gives it time, so the capacitor's voltage follows. A fast wave has turned around before the capacitor has moved far, so little of it shows. The border is where the two paces match, at ω = [[1|RC]]. With RC = 1 ms that is 1,000 rad/s, about 159 Hz.
```

## Common mistakes

```quarry-counter
- wrong: One resistor and one capacitor can be chosen so that a 1 V tone comes out at 2 V.
  why: The two voltages are the legs of a right triangle whose long side is the input, so neither can be larger than the input.
  right: 'The gain is at most 1. For more, add an amplifier: that is an active filter.'
- wrong: A high-pass filter with f_{c} = 100 Hz removes a 60 Hz hum.
  why: "60 Hz is only a little below the cutoff. The gain there is [[0.6|√{1 + 0.6²}]] ≈ 0.51."
  right: It halves the hum. A tone that is to go must lie far below the cutoff, or you need more stages.
```

## Tips

- Test f = 0 first. If a steady voltage gets through, it is no high-pass filter.
- Low-pass across C, high-pass across R. With a coil, swap the two.
- Well below its cutoff, a high-pass filter's gain is about [[f|f_{c}]]. Well above its cutoff, a low-pass filter's is about [[f_{c}|f]].

## Reminders

```quarry-remind
- skill: Transfer functions and Bode plots
  text: 'On a filter''s Bode plot you read three things: how flat the gain is where tones pass, the cutoff 3 dB down, and how steeply the gain falls beyond it.'
- skill: Superposition, Thevenin, and Norton
  text: To find the resistance that a part sees, take the part out, turn the independent sources off, and combine what is left.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/frequency-laplace-and-fourier/passive-and-active-filters/ladder/rung-1-remove-a-steady-voltage
  title: 'Rung 1: remove a steady voltage'
  q: A microphone stage gives a steady 2.5 V with a 0.2 V tone at 440 Hz on top. It feeds 0.1 μF in series with 47 kΩ, and the output is taken across the resistor. What comes out?
  steps:
  - do: The steady 2.5 V gives 0 V at the output.
    because: At f = 0 the capacitor is a gap. No current flows, so the resistor has no voltage.
  - do: f_{c} = [[1|2π(47,000)(0.1 × 10^{−6})]] ≈ 33.9 Hz.
    because: The high-pass output has the same cutoff formula.
  - do: At 440 Hz, [[f|f_{c}]] ≈ 13.0, and the gain is [[13.0|√{1 + 13.0²}]] ≈ 0.997. The tone comes out at about 0.199 V.
    because: The tone is far above the cutoff, so almost all of it passes.
  a: The tone alone, at about 0.199 V
  check: At 440 Hz the capacitor has about 3,620 Ω, and 47,000 ÷ √{47,000² + 3,620²} ≈ 0.997.
- id: electrical-engineering/frequency-laplace-and-fourier/passive-and-active-filters/ladder/rung-2-take-the-output-across-a-coil
  title: 'Rung 2: take the output across a coil'
  q: A 30 Ω resistor and a 1.5 mH coil are in series across the input, and the output is the coil's voltage. Which kind of filter is it? Find ω_{c}, and the gain at 5,000 rad/s.
  steps:
  - do: It is a high-pass filter.
    because: At low frequencies the coil is close to a wire, which has no voltage. At high frequencies it is close to a gap, which has all of it.
  - do: ω_{c} = [[R|L]] = [[30|0.0015]] = 20,000 rad/s.
    because: That is where ωL equals R.
  - do: At 5,000 rad/s, [[ω|ω_{c}]] = 0.25, and the gain is [[0.25|√{1 + 0.25²}]] ≈ 0.243, or −12.3 dB.
    because: Use the high-pass gain with [[ω|ω_{c}]] in place of [[f|f_{c}]].
  a: High-pass; ω_{c} = 20,000 rad/s; gain about 0.243 (−12.3 dB)
  check: At 5,000 rad/s, ωL = 7.5 Ω, and 7.5 ÷ √{30² + 7.5²} ≈ 0.243.
- id: electrical-engineering/frequency-laplace-and-fourier/passive-and-active-filters/ladder/rung-3-a-load-moves-the-cutoff
  title: 'Rung 3: a load moves the cutoff'
  q: A low-pass filter of 10 kΩ and 4.7 nF works as planned with nothing connected. Then a 10 kΩ resistor is joined across the capacitor as a load. Find the cutoff before and after, and the gain at low frequencies after.
  steps:
  - do: 'Before: f_{c} = [[1|2π(10,000)(4.7 × 10^{−9})]] ≈ 3,390 Hz.'
    because: The capacitor sees the 10 kΩ alone.
  - do: 'After: the capacitor sees 10 kΩ beside 10 kΩ, which is 5 kΩ, so f_{c} ≈ 6,770 Hz.'
    because: With the source off, both resistors join the capacitor's two terminals.
  - do: The gain at low frequencies is [[10|10 + 10]] = 0.5, or −6.0 dB.
    because: With the capacitor as a gap, the two resistors form a divider.
  a: "3,390 Hz before, 6,770 Hz after, and a low-frequency gain of 0.5"
  check: Far above both cutoffs the capacitor alone decides. There the loaded gain is close to 0.5 · [[6,770|f]] = [[3,385|f]] and the unloaded one is close to [[3,390|f]], the same within rounding.
- id: electrical-engineering/frequency-laplace-and-fourier/passive-and-active-filters/ladder/rung-4-how-many-stages
  title: 'Rung 4: how many stages'
  q: A disturbance lies at five times the cutoff of a one-pole low-pass filter. It must come out at least 40 dB down. How many equal stages does that take, with a buffer between each two? What does the chain do at the cutoff frequency of one stage?
  steps:
  - do: One stage has the gain [[1|√{1 + 5²}]] = [[1|√{26}]] ≈ 0.196, or −14.1 dB.
    because: '[[f|f_{c}]] = 5.'
  - do: Two stages give −28.3 dB and three give −42.4 dB. So three are needed.
    because: With buffers the stages do not disturb each other, and their decibels add.
  - do: At the cutoff of one stage, the chain is 3 · 3.01 ≈ 9.0 dB down.
    because: Each stage takes 3.01 dB there.
  a: Three stages; the chain is about 9.0 dB down at the cutoff of one stage
  check: '[[1|26√{26}]] ≈ 0.00754, which is about −42.4 dB. At f_{c}, ([[1|√{2}]])³ ≈ 0.354, which is about −9.0 dB. The price is an earlier bend: the signal you keep must lie well below f_{c}.'
```

## Flash cards

```quarry-flash
- id: electrical-engineering/frequency-laplace-and-fourier/passive-and-active-filters/flash/r-and-c-in-series-where
  q: R and C in series. Where do you take a high-pass output?
  a: Across the resistor. At high frequencies the capacitor acts as a wire, and the input appears across R.
- id: electrical-engineering/frequency-laplace-and-fourier/passive-and-active-filters/flash/rc-0-01-s-the-cutoff
  q: RC = 0.01 s. The cutoff frequency in hertz?
  a: About 15.9 Hz, because [[1|2π · 0.01]] ≈ 15.9.
- id: electrical-engineering/frequency-laplace-and-fourier/passive-and-active-filters/flash/what-does-a-buffer-do-for
  q: What does an ideal buffer do for a filter?
  a: It draws no current from the filter and holds its own output voltage, so the load cannot change the filter's gain or cutoff.
```
