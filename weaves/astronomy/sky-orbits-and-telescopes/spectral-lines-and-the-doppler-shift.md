---
id: dd50f536-7d77-5a40-97a6-83183e6d2840
slug: spectral-lines-and-the-doppler-shift
title: Spectral lines and the Doppler shift
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/sky-orbits-and-telescopes/spectral-lines-and-the-doppler-shift
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Spectral lines and the Doppler shift

## In plain words

Spread sunlight into its colors with care and you find hundreds of thin dark lines across the rainbow. Each line marks a wavelength that atoms on the way have taken out. Every element takes out its own set, as personal as a fingerprint. So the lines tell you what the gas of a star is made of. They tell you one thing more. When a star moves toward you or away from you, all its lines sit a little to one side of their usual places. You know the effect from a siren: its note is higher while it comes and lower once it goes away. This is the **Doppler shift**, and from it you get the star's speed.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: One dark line, at rest and shifted
    data:
      values:
      - w: 485.6
        b: 100
      - w: 485.65
        b: 100
      - w: 485.7
        b: 100
      - w: 485.75
        b: 100
      - w: 485.8
        b: 100
      - w: 485.85
        b: 100
      - w: 485.9
        b: 99.9
      - w: 485.95
        b: 98.7
      - w: 486
        b: 91.3
      - w: 486.05
        b: 68.2
      - w: 486.1
        b: 37.4
      - w: 486.13
        b: 30
      - w: 486.15
        b: 33.4
      - w: 486.2
        b: 61.8
      - w: 486.25
        b: 88.2
      - w: 486.3
        b: 98
      - w: 486.35
        b: 99.8
      - w: 486.4
        b: 100
      - w: 486.45
        b: 100
      - w: 486.5
        b: 100
      - w: 486.55
        b: 100
      - w: 486.6
        b: 100
      - w: 486.65
        b: 100
      - w: 486.7
        b: 100
      - w: 486.75
        b: 100
      - w: 486.8
        b: 100
      - w: 486.85
        b: 100
      - w: 486.9
        b: 100
      - w: 486.95
        b: 100
      - w: 487
        b: 100
    layer:
    - mark: line
      encoding:
        x:
          field: w
          type: quantitative
          title: Wavelength (nm)
          scale:
            domain:
            - 485.6
            - 487
        "y":
          field: b
          type: quantitative
          title: Brightness (%)
          scale:
            domain:
            - 0
            - 120
    - mark: line
      data:
        values:
        - w: 485.6
          b: 100
        - w: 485.65
          b: 100
        - w: 485.7
          b: 100
        - w: 485.75
          b: 100
        - w: 485.8
          b: 100
        - w: 485.85
          b: 100
        - w: 485.9
          b: 100
        - w: 485.95
          b: 100
        - w: 486
          b: 100
        - w: 486.05
          b: 100
        - w: 486.1
          b: 100
        - w: 486.15
          b: 100
        - w: 486.2
          b: 100
        - w: 486.25
          b: 100
        - w: 486.3
          b: 99.9
        - w: 486.35
          b: 98.7
        - w: 486.4
          b: 91.3
        - w: 486.45
          b: 68.2
        - w: 486.5
          b: 37.4
        - w: 486.53
          b: 30
        - w: 486.55
          b: 33.4
        - w: 486.6
          b: 61.8
        - w: 486.65
          b: 88.2
        - w: 486.7
          b: 98
        - w: 486.75
          b: 99.8
        - w: 486.8
          b: 100
        - w: 486.85
          b: 100
        - w: 486.9
          b: 100
        - w: 486.95
          b: 100
        - w: 487
          b: 100
      encoding:
        x:
          field: w
          type: quantitative
        "y":
          field: b
          type: quantitative
    - mark: text
      data:
        values:
        - w: 486.13
          b: 30
          label: at rest
        - w: 486.53
          b: 30
          label: in the star
      encoding:
        x:
          field: w
          type: quantitative
        "y":
          field: b
          type: quantitative
        text:
          field: label
caption: A dark line of hydrogen at rest, at 486.13 nm, and the same line in the star of the worked example, at 486.53 nm. The whole line has moved to a longer wavelength, so the star is moving away.
```

![One dark line, at rest and shifted. Brightness (%) by Wavelength (nm). Solid line: from 100 at 485.6 level to 100 at 485.85, down to 30 at 486.13, up to 100 at 486.4 and level to 100 at 487. Dashed line: from 100 at 485.6 level to 100 at 486.25, down to 30 at 486.53, up to 100 at 486.8 and level to 100 at 487. Marked: at rest and in the star.](./assets/diagrams/spectral-lines-and-the-doppler-shift-picture-1.svg)

## Why it works

Say a star sends out f crests each second and moves away at speed v. Between one crest and the next it has moved v ÷ f farther from you. So the second crest has that much more way to go, and every wave reaches you longer by Δλ = [[v|f]]. At rest the wavelength would be λ_{0} = [[c|f]]. Divide the one by the other: f cancels, and [[Δλ|λ_{0}]] = [[v|c]]. Coming toward you, the star makes each wave shorter by the same rule. Motion across your line of sight brings the star neither nearer nor farther, so at speeds far below that of light it leaves no shift worth counting.

## The rule

Each line of an atom belongs to a jump between two of its energy levels, and its photons carry the difference. If a line that lies at λ_{0} at rest is seen at λ, the source moves along your line of sight at v_{r} = c × [[λ − λ_{0}|λ_{0}]], with c = 3.00 × 10⁵ km/s. A plus sign means away from you (**redshift**), a minus sign toward you (**blueshift**). The rule is for speeds far below that of light. At a tenth of it the answer is off by about 5%.

## How to do it

1. Find which line you see by its pattern with its neighbors, and look up its wavelength at rest, λ_{0}.
2. Subtract in this order: seen minus at rest.
3. Divide by λ_{0}, not by the wavelength you see.
4. Multiply by 3.00 × 10⁵ km/s and read the sign: plus away, minus toward.
5. Check with a second line. Lines of the same star give very nearly the same speed. If one is far off, look first whether you have taken it for the wrong line. It may also come from gas that streams away from the star.

## Worked example

```quarry-example
id: astronomy/sky-orbits-and-telescopes/spectral-lines-and-the-doppler-shift/example
title: Coming or going
q: A dark line of hydrogen lies at 486.13 nm in the laboratory. In the spectrum of a star you find it at 486.53 nm. Is the star coming or going, and how fast?
steps:
- do: Δλ = 486.53 − 486.13 = +0.40 nm.
  because: Seen minus at rest. Plus means longer, so the star is going away.
- do: '[[0.40|486.13]] ≈ 0.000823.'
  because: The shift as a part of the wavelength. The nanometers cancel.
- do: v_{r} = 3.00 × 10⁵ × 0.000823 ≈ 247 km/s.
  because: The shift is the same part of the wavelength as the speed is of the speed of light.
a: It is moving away at about 247 km/s.
check: 'Go back: 486.13 × [[247|3.00 × 10⁵]] ≈ 0.40 nm, and 486.13 + 0.40 = 486.53 nm, the wavelength that was seen.'
```

## The trap

Subtracting the wrong way around. At rest minus seen turns every star that goes away into one that comes closer. Seen minus at rest: longer is plus, and plus is away.

## Other ways to see it

```quarry-ways
- label: Ripples from a paddling duck
  text: 'A duck that bobs in one place sends out round ripples, evenly spaced. If it paddles forward while it bobs, each new ripple starts a little farther ahead. In front of the duck the ripples are crowded, behind it they are stretched. Light from a moving star does the same: crowded, or shorter, if the star comes toward you, stretched, or longer, if it goes away.'
- label: Steps on a staircase
  text: You can stand on a step of a staircase but not between two steps. An atom holds its energy in the same way, in fixed amounts called **energy levels**. It can climb by taking in a photon that brings exactly the missing amount, or by a hard knock from another particle. When it drops to a lower step, it can give out a photon that carries exactly the difference. Each kind of atom has its own staircase, and so its own wavelengths.
```

## Going further

```quarry-parts
- title: Three kinds of spectrum
  plain: What you see depends on what the light comes from and what it has passed through. Three simple cases cover most of the sky, and an ordinary star is the third.
  facts:
  - '**Continuous spectrum**: all colors without a gap. It comes from something hot and dense, such as the wire of a light bulb or the deep layers of a star.'
  - '**Emission lines**: bright lines on a dark ground. They come from thin, hot gas, whose atoms drop to lower levels and give out their own wavelengths. A glowing gas cloud shows them.'
  - '**Absorption lines**: dark lines on a bright ground. They appear when light from something hot and dense passes through cooler, thinner gas. In a star, the outer gas does this to the light from below.'
  visual:
    kind: value_rows
    params:
      headings:
      - You look at
      - You see
      rows:
      - - hot, dense body
        - every color
      - - hot, thin gas
        - bright lines
      - - body behind gas
        - dark lines
      focus:
      - 3
    caption: In the marked row the light of a hot, dense body has come through cooler, thinner gas. An ordinary star is like that.
- title: The lines of hydrogen
  plain: Hydrogen is the simplest atom and the most common one in stars. Four of its lines lie in visible light. If you find dark lines at these four places, the star has hydrogen in its outer gas. The energy a photon carries is E = [[hc|λ]], with h = 6.626 × 10⁻³⁴ J·s, and for each line it equals the gap between two energy levels of the atom.
  facts:
  - "656.3 nm: red. Astronomers call it H-alpha."
  - "486.1 nm: blue-green, H-beta."
  - "434.0 nm and 410.2 nm: violet."
  - Atoms are the same everywhere, so hydrogen in a far galaxy has the same pattern of lines as hydrogen in a laboratory.
  visual:
    kind: number_line
    params:
      lo: 400
      hi: 700
      lo_closed: true
      hi_closed: true
      notation: false
      marks:
      - - 410.2
        - "410.2"
      - - 434
        - "434.0"
      - - 486.1
        - "486.1"
      - - 656.3
        - "656.3"
    caption: The four lines on the visible stretch, from violet at 400 nm to red at 700 nm. The spacing is the fingerprint.
```

## Common mistakes

```quarry-counter
- wrong: A star with a redshift looks red.
  why: At 247 km/s a line moves by less than a thousandth of its wavelength, far too little for the eye. The color of a star comes mainly from its temperature.
  right: A redshift is seen in the places of the lines, measured against a laboratory.
- wrong: A star whose lines are not shifted stands still.
  why: The shift shows only the part of the motion along your line of sight.
  right: It may be moving fast across the sky. That part is found from its change of place over the years.
- wrong: A dark line means that no light at all comes at that wavelength.
  why: The gas takes out much of the light there and sends some of it on again in all directions.
  right: The line is darker than its surroundings, not black.
```

## Tips

- Red for running away, blue for bearing down on you.
- A quick size: 1 km/s moves a line in visible light by about 0.002 nm, so stars need sharp instruments.

## Reminders

```quarry-remind
- skill: Wavelength, frequency and photons
  text: c = λf, and a photon of shorter wavelength carries more energy.
```

## Practice ladder

```quarry-ladder
- id: astronomy/sky-orbits-and-telescopes/spectral-lines-and-the-doppler-shift/ladder/rung-1-a-line-of-calcium
  title: 'Rung 1: a line of calcium'
  q: A strong dark line of calcium lies at 393.37 nm at rest. In a star it is seen at 393.27 nm. What does that say about the star's motion?
  steps:
  - do: Δλ = 393.27 − 393.37 = −0.10 nm.
    because: The line is seen at a shorter wavelength, so the sign is minus.
  - do: v_{r} = 3.00 × 10⁵ × [[−0.10|393.37]] ≈ −76 km/s.
    because: Shift over rest wavelength, times the speed of light.
  a: The star is coming toward us at about 76 km/s.
  check: '−76 ÷ (3.00 × 10⁵) ≈ −0.000253, and −0.000253 × 393.37 ≈ −0.10 nm: a shorter wave, so the star comes toward us.'
- id: astronomy/sky-orbits-and-telescopes/spectral-lines-and-the-doppler-shift/ladder/rung-2-where-to-look
  title: 'Rung 2: where to look'
  q: A star comes toward us at 30 km/s. At what wavelength will you find the hydrogen line that lies at 656.28 nm at rest?
  steps:
  - do: '[[v_{r}|c]] = [[−30|3.00 × 10⁵]] = −0.00010.'
    because: Toward us is minus.
  - do: Δλ = −0.00010 × 656.28 ≈ −0.066 nm.
    because: The wavelength changes by the same part.
  - do: λ = 656.28 − 0.066 ≈ 656.21 nm.
    because: Add the shift, with its sign, to the rest wavelength.
  a: about 656.21 nm
  check: "656.21 − 656.28 = −0.07 nm, and 3.00 × 10⁵ × [[−0.07|656.28]] ≈ −32 km/s, which is −30 km/s within the rounding of the last digit."
- id: astronomy/sky-orbits-and-telescopes/spectral-lines-and-the-doppler-shift/ladder/rung-3-two-lines-out-of-place
  title: 'Rung 3: two lines out of place'
  q: In the light of a galaxy you find two lines, at 494.9 nm and 668.2 nm. You suspect they are the hydrogen lines of 486.1 nm and 656.3 nm. Test the idea, and give the speed that the Doppler rule finds.
  steps:
  - do: '[[494.9 − 486.1|486.1]] = [[8.8|486.1]] ≈ 0.0181.'
    because: The first line, as a part of its rest wavelength.
  - do: '[[668.2 − 656.3|656.3]] = [[11.9|656.3]] ≈ 0.0181.'
    because: The second line, the same way. Both parts agree, as they must if the idea is right.
  - do: v_{r} = 3.00 × 10⁵ × 0.0181 ≈ 5,430 km/s, away from us.
    because: Both lines are seen at longer wavelengths.
  a: |-
    The two shifts agree, so the lines fit hydrogen.
    about 5,430 km/s, moving away
  check: 'A shift multiplies every wavelength by the same number, so the ratio of two lines stays: 668.2 ÷ 494.9 ≈ 1.350 and 656.3 ÷ 486.1 ≈ 1.350. And at 5,430 km/s the first line moves by 486.1 × [[5,430|3.00 × 10⁵]] ≈ 8.8 nm.'
- id: astronomy/sky-orbits-and-telescopes/spectral-lines-and-the-doppler-shift/ladder/rung-4-the-size-of-a-step
  title: 'Rung 4: the size of a step'
  q: How much energy does an atom of hydrogen give out in one photon of 656.3 nm, and in one of 486.1 nm?
  steps:
  - do: E = [[6.626 × 10⁻³⁴ × 3.00 × 10⁸|6.563 × 10⁻⁷]] ≈ 3.03 × 10⁻¹⁹ J.
    because: E = [[hc|λ]], with 656.3 nm = 6.563 × 10⁻⁷ m.
  - do: E = [[6.626 × 10⁻³⁴ × 3.00 × 10⁸|4.861 × 10⁻⁷]] ≈ 4.09 × 10⁻¹⁹ J.
    because: The shorter wave carries more, so the atom has come down by a larger gap.
  a: "3.03 × 10⁻¹⁹ J\n4.09 × 10⁻¹⁹ J"
  check: 'Energy goes as 1 ÷ wavelength: 656.3 ÷ 486.1 ≈ 1.35, and 4.09 ÷ 3.03 ≈ 1.35.'
```

## Flash cards

```quarry-flash
- id: astronomy/sky-orbits-and-telescopes/spectral-lines-and-the-doppler-shift/flash/a-cloud-of-thin-hot-gas
  q: A cloud of thin, hot gas glows against a dark sky. Which kind of spectrum does it show?
  a: 'Emission lines: bright lines at the wavelengths of its own atoms.'
- id: astronomy/sky-orbits-and-telescopes/spectral-lines-and-the-doppler-shift/flash/a-line-moves-from-500-0
  q: A line moves from 500.0 nm at rest to 500.1 nm. How fast is the source moving, and which way?
  a: "60 km/s away from you, because 0.1 ÷ 500.0 × 3.00 × 10⁵ = 60."
- id: astronomy/sky-orbits-and-telescopes/spectral-lines-and-the-doppler-shift/flash/why-does-each-element-have-its
  q: Why does each element have its own set of lines?
  a: Its atoms have their own energy levels, and each line belongs to a jump between two of them.
```
