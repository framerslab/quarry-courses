---
id: "1d3b62d3-8800-5047-94ec-7eafcad78eee"
slug: straight-line-bode-sketches
title: Bode plots from straight lines
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: electrical-engineering/frequency-laplace-and-fourier/straight-line-bode-sketches
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Bode plots from straight lines

## In plain words

You can draw a good Bode plot with a ruler, because its curves hug straight lines. Think of a hiking trail with signposts. Between two posts the slope stays the same, and at each post it changes by a fixed amount. The posts are **corner frequencies**, and each one comes from one factor of H(jω). A factor 1 + jω/p in the bottom is a pole factor: from its corner p on, it bends the gain line down by 20 dB for every decade. A factor 1 + jω/z on top is a zero factor: from its corner z on, it bends the line up by the same amount. Find the starting level, find the corners, and draw from post to post.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: 'Gain in dB: lines and true curve'
    data:
      values:
      - w: "10"
        g: -6.02
      - w: "21.5"
        g: -6.02
      - w: "46.4"
        g: -6.01
      - w: "100"
        g: -5.98
      - w: "215"
        g: -5.83
      - w: "464"
        g: -5.18
      - w: "1k"
        g: -3.05
      - w: "2.15k"
        g: 1.28
      - w: "4.64k"
        g: 6.66
      - w: "10k"
        g: 11.01
      - w: "21.5k"
        g: 13.14
      - w: "46.4k"
        g: 13.78
      - w: "100k"
        g: 13.94
      - w: "215k"
        g: 13.97
      - w: "464k"
        g: 13.98
      - w: "1M"
        g: 13.98
    encoding:
      x:
        field: w
        type: nominal
        title: ω (rad/s)
        sort:
        - "10"
        - "21.5"
        - "46.4"
        - "100"
        - "215"
        - "464"
        - "1k"
        - "2.15k"
        - "4.64k"
        - "10k"
        - "21.5k"
        - "46.4k"
        - "100k"
        - "215k"
        - "464k"
        - "1M"
      "y":
        field: g
        type: quantitative
        title: dB
        scale:
          domain:
          - -10
          - 20
    layer:
    - mark: line
    - mark:
        type: line
        strokeDash:
        - 4
        - 3
      data:
        values:
        - w: "10"
          g: -6.02
        - w: "1k"
          g: -6.02
        - w: "10k"
          g: 13.98
        - w: "1M"
          g: 13.98
    - mark: text
      data:
        values:
        - w: "1k"
          g: -6.02
          label: zero at 1k
        - w: "10k"
          g: 13.98
          label: pole at 10k
      encoding:
        text:
          field: label
caption: The worked example, with three steps to a factor of ten along the bottom. The dashed straight lines are level at −6 dB, climb one decade, and are level at +14 dB. The solid true curve rounds off both corners by about 3 dB.
```

![Gain in dB: lines and true curve. dB by ω (rad/s). Solid line: from −6.02 at 10 level to −6.02 at 21.5, up to 13.98 at 464k and level to 13.98 at 1M. Dashed line: −6.02 at 10, −6.02 at 1k, 13.98 at 10k and 13.98 at 1M. Marked: zero at 1k and pole at 10k.](./assets/diagrams/straight-line-bode-sketches-picture-1.svg)

## Why it works

Take one pole factor, [[1|1 + jω/p]]. Well above p its size is close to [[p|ω]], so ten times the frequency gives a tenth of the gain, which is −20 dB, and its angle is close to that of [[1|j]], −90°. At ω = p the two parts are equal, so the true gain is [[1|√{2}]], 3 dB under the lines, and the angle is −45°. H is a product of such factors. In decibels a product becomes a sum, and a sum of straight lines is again made of straight lines.

## The rule

Write H(jω) as a number K, times factors 1 + jω/z on top, over factors 1 + jω/p in the bottom, where every corner z and p is a real number above 0. (A pair of complex poles, as in a circuit that rings, needs a curve of its own.) The gain line starts level at 20 log_{10} |K|. Its slope rises by 20 dB per decade at each z and falls by 20 dB per decade at each p. The phase line starts at 0° for K > 0. Each zero adds 90° and each pole takes 90° away, in a straight line from a tenth of its corner to ten times its corner. A factor jω alone on top makes the starting line climb by 20 dB per decade and adds 90° everywhere. That line, drawn on if need be, passes 20 log_{10} |K| at ω = 1 rad/s. A factor jω alone in the bottom does the opposite.

## How to do it

1. Pull a plain number out of every factor until each reads 1 + jω/corner: jω + 500 is 500(1 + jω/500). Gather the numbers into K.
2. List the corners from low to high, each marked zero or pole.
3. Draw the start: level at 20 log_{10} |K|, unless there is a factor jω alone.
4. Go right. At each corner change the slope by +20 or −20 dB per decade.
5. For the phase, draw 45° per decade from a tenth of each corner to ten times it, and add the lines.
6. Round off each lone corner: the true gain is about 3 dB under a pole corner and 3 dB over a zero corner.

## Worked example

```quarry-example
id: electrical-engineering/frequency-laplace-and-fourier/straight-line-bode-sketches/example
title: A treble boost
q: A tone control that lifts the treble has H(jω) = [[5(jω + 1,000)|jω + 10,000]]. Draw its gain with straight lines. Then compare the lines with the true gain at 1,000 rad/s.
steps:
- do: H(jω) = [[5 · 1,000|10,000]] · [[1 + jω/1,000|1 + jω/10,000]], so K = 0.5, or −6.0 dB.
  because: Pull 1,000 out of the top and 10,000 out of the bottom, so that both factors start with 1.
- do: The corners are a zero at 1,000 rad/s and a pole at 10,000 rad/s.
  because: The factor on top is a zero factor and the one in the bottom is a pole factor.
- do: The line is level at −6 dB up to 1,000 rad/s, climbs 20 dB over one decade to +14 dB at 10,000 rad/s, and is level from there on.
  because: The zero adds 20 dB per decade, and the pole takes it away again.
- do: At 1,000 rad/s the true gain is 0.5 · [[√{1 + 1²}|√{1 + 0.1²}]] ≈ 0.5 · 1.407 ≈ 0.704, or −3.05 dB.
  because: The size of each factor is √{1 + (ω/corner)²}. The line says −6.02 dB, so the curve is 3 dB over it.
a: |-
  Level at −6 dB, a climb of 20 dB from 1,000 to 10,000 rad/s, then level at +14 dB
  The true gain at 1,000 rad/s is about −3 dB, 3 dB over the lines
check: At ω = 0, H is 5 · 1,000 ÷ 10,000 = 0.5, or −6.0 dB. At very high ω the numbers 1,000 and 10,000 hardly matter, so H is close to 5, and 20 log_{10} 5 ≈ 14.0 dB. At 1,000 rad/s the sizes of top and bottom are 7,071 and 10,050, and their ratio is 0.704.
```

## The trap

Reading K before the factors start with 1. In [[9,000|jω + 300]] the starting gain is not 9,000 but 9,000 ÷ 300 = 30. Put ω = 0 into H to check: what is left is K, when no factor jω stands alone.

## Other ways to see it

```quarry-ways
- label: As two extremes and a corner
  text: Look at 1 + jω/p. Far below the corner the 1 is all that counts, so the factor does nothing. Far above it the 1 is lost beside jω/p, so the factor grows tenfold in each decade. Two straight lines describe those two extremes, and they meet at ω = p. The true curve rounds off the corner between them.
- label: As a count of slopes
  text: Walk along the axis and keep a running count. Each zero corner adds 1 and each pole corner takes 1 away. The slope is the count times 20 dB per decade. A count of −2 is 40 dB down for each decade.
  visual:
    kind: value_rows
    params:
      headings:
      - Stretch
      - Count
      - Slope
      rows:
      - - below 1,000
        - "0"
        - level
      - - to 10,000
        - "+1"
        - "+20 dB/dec"
      - - above 10,000
        - "0"
        - level
      focus:
      - 2
    caption: 'The worked example: a zero at 1,000 rad/s and a pole at 10,000 rad/s.'
```

## Common mistakes

```quarry-counter
- wrong: The true gain passes through the point where the two straight lines meet.
  why: At a lone corner the two parts of 1 + jω/p are equal and at right angles, so the factor's size is √{2}, not 1.
  right: The true gain is about 3 dB under a pole corner and about 3 dB over a zero corner.
- wrong: Two poles at one corner frequency bend the line down by 20 dB per decade.
  why: Each factor takes its own 20 dB per decade, even when they sit at the same place.
  right: The slope falls by 40 dB per decade, and the true gain at that corner is 6 dB under the lines.
```

## Tips

- A fall of 20 dB per decade is about 6 dB per octave: twice the frequency, half the gain.
- Final slope: (number of zeros − number of poles) times 20 dB per decade, with a jω alone on top counted as a zero and one alone in the bottom as a pole.
- The phase line of one factor is never more than 6° from the true curve.

## Reminders

```quarry-remind
- skill: Gain in decibels
  text: Gains that multiply have decibels that add. A gain of a tenth is −20 dB.
- skill: Transfer functions and Bode plots
  text: At the corner of [[1|1 + jω/ω_{c}]] the gain is 3 dB down and the phase shift is −45°.
```

## Practice ladder

```quarry-ladder
- id: electrical-engineering/frequency-laplace-and-fourier/straight-line-bode-sketches/ladder/rung-1-one-pole
  title: 'Rung 1: one pole'
  q: Use straight lines to find the gain in decibels of H(jω) = [[40|1 + jω/200]] at 20,000 rad/s.
  steps:
  - do: The line starts at 20 log_{10} 40 ≈ 32.0 dB and is level up to 200 rad/s.
    because: The factor already starts with 1, so K = 40.
  - do: "20,000 is two decades above 200, so the gain is 32.0 − 2 · 20 = −8.0 dB."
    because: One pole costs 20 dB in each decade.
  a: About −8.0 dB
  check: The true gain is 40 ÷ √{1 + 100²} ≈ 0.400, which is −7.96 dB.
- id: electrical-engineering/frequency-laplace-and-fourier/straight-line-bode-sketches/ladder/rung-2-where-the-gain-is-1
  title: 'Rung 2: where the gain is 1'
  q: Find the starting level and the corner of H(jω) = [[9,000|jω + 300]], and the frequency at which its gain line crosses 0 dB.
  steps:
  - do: H(jω) = [[9,000|300(1 + jω/300)]] = [[30|1 + jω/300]].
    because: Pull 300 out of the bottom before you read K.
  - do: The line is level at 20 log_{10} 30 ≈ 29.5 dB up to 300 rad/s.
    because: K = 30 and the only corner is a pole at 300.
  - do: 'Beyond the corner the gain falls in proportion to [[1|ω]]. It goes from 30 to 1 when ω grows 30 times: 30 · 300 = 9,000 rad/s.'
    because: "0 dB is a gain of 1, and well above a lone pole the gain is close to [[Kp|ω]]."
  a: "29.5 dB, a pole at 300 rad/s, and 0 dB at about 9,000 rad/s"
  check: The true gain at 9,000 rad/s is 9,000 ÷ √{9,000² + 300²} ≈ 0.9994, very close to 1.
- id: electrical-engineering/frequency-laplace-and-fourier/straight-line-bode-sketches/ladder/rung-3-the-phase-of-two-poles
  title: 'Rung 3: the phase of two poles'
  q: An amplifier has K > 0 and pole corners at 2,000 rad/s and 80,000 rad/s. Use the straight lines to find its phase shift at 2,000 rad/s and at 80,000 rad/s.
  steps:
  - do: The first pole's phase line runs from 0° at 200 to −90° at 20,000 rad/s. The second's runs from 0° at 8,000 to −90° at 800,000 rad/s.
    because: Each line reaches from a tenth of its corner to ten times its corner.
  - do: 'At 2,000 rad/s: −45° + 0° = −45°.'
    because: The first pole is at its corner, and the second pole's line has not begun.
  - do: 'At 80,000 rad/s: −90° − 45° = −135°.'
    because: The first pole's line has finished, and the second pole is at its corner.
  a: −45° and −135°
  check: The exact values are −45° − arctan 0.025 ≈ −46.4° and −arctan 40 − 45° ≈ −133.6°, each within 2° of the lines.
- id: electrical-engineering/frequency-laplace-and-fourier/straight-line-bode-sketches/ladder/rung-4-a-factor-j-on-its-own
  title: 'Rung 4: a factor jω on its own'
  q: Draw the gain line of H(jω) = [[0.1jω|(1 + jω/100)(1 + jω/4,000)]], and read off its highest level and the frequencies at which it crosses 0 dB.
  steps:
  - do: At ω = 1 the line is at 20 log_{10} 0.1 = −20 dB, and it climbs 20 dB per decade.
    because: The factor jω on top is alone, so the start is a climb and not a level.
  - do: It crosses 0 dB at 10 rad/s and reaches +20 dB at 100 rad/s.
    because: 'Each decade adds 20 dB: from 1 to 10, then from 10 to 100.'
  - do: From 100 to 4,000 rad/s it is level at +20 dB. After that it falls 20 dB per decade and crosses 0 dB at 40,000 rad/s.
    because: The first pole cancels the climb, and the second pole turns the line down.
  a: |-
    The highest level is +20 dB, from 100 to 4,000 rad/s
    The line crosses 0 dB at 10 and at 40,000 rad/s
  check: Below both corners the gain is close to 0.1ω, which is 1 at 10 rad/s. Between them it is close to 0.1ω ÷ [[ω|100]] = 10, or 20 dB. Above both it is close to [[0.1 · 100 · 4,000|ω]] = [[40,000|ω]], which is 1 at 40,000 rad/s.
```

## Flash cards

```quarry-flash
- id: electrical-engineering/frequency-laplace-and-fourier/straight-line-bode-sketches/flash/what-does-a-pole-factor-do
  q: What does a pole factor do to the gain line beyond its corner?
  a: It lowers the slope by 20 dB per decade.
- id: electrical-engineering/frequency-laplace-and-fourier/straight-line-bode-sketches/flash/k-and-the-corner-of-600
  q: K and the corner of [[600|jω + 50]]?
  a: K = 12, and a pole at 50 rad/s.
- id: electrical-engineering/frequency-laplace-and-fourier/straight-line-bode-sketches/flash/over-which-stretch-does-one-factor
  q: Over which stretch does one factor's phase line change?
  a: From a tenth of its corner to ten times its corner, by 90° in all.
```
