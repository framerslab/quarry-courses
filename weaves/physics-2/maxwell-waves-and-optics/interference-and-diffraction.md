---
id: df9627cc-8380-5cca-9510-a8d46e817808
slug: interference-and-diffraction
title: Interference and diffraction
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/maxwell-waves-and-optics/interference-and-diffraction
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Interference and diffraction

## In plain words

Look at a soap bubble. Soapy water has no color, and yet bands of green and pink slide over it. What you see there is light that was reflected at the outside of the thin skin and light that was reflected at its inside. Where the two waves are in step they add up, and a color is bright. Where they are half a wave out of step they weaken each other, and that color is missing. This meeting of waves is **interference**. Light that passes two narrow slits shows it as a row of bright and dark bands on a screen. And light that passes one narrow slit spreads out, which is **diffraction**. It sets a limit to how fine a detail an eye or a telescope can see.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Bright and dark bands of two slits
    data:
      values:
      - "y": -6
        I: 0
      - "y": -5.875
        I: 1
      - "y": -5.75
        I: 3.8
      - "y": -5.625
        I: 8.4
      - "y": -5.5
        I: 14.6
      - "y": -5.375
        I: 22.2
      - "y": -5.25
        I: 30.9
      - "y": -5.125
        I: 40.2
      - "y": -5
        I: 50
      - "y": -4.875
        I: 59.8
      - "y": -4.75
        I: 69.1
      - "y": -4.625
        I: 77.8
      - "y": -4.5
        I: 85.4
      - "y": -4.375
        I: 91.6
      - "y": -4.25
        I: 96.2
      - "y": -4.125
        I: 99
      - "y": -4
        I: 100
      - "y": -3.875
        I: 99
      - "y": -3.75
        I: 96.2
      - "y": -3.625
        I: 91.6
      - "y": -3.5
        I: 85.4
      - "y": -3.375
        I: 77.8
      - "y": -3.25
        I: 69.1
      - "y": -3.125
        I: 59.8
      - "y": -3
        I: 50
      - "y": -2.875
        I: 40.2
      - "y": -2.75
        I: 30.9
      - "y": -2.625
        I: 22.2
      - "y": -2.5
        I: 14.6
      - "y": -2.375
        I: 8.4
      - "y": -2.25
        I: 3.8
      - "y": -2.125
        I: 1
      - "y": -2
        I: 0
      - "y": -1.875
        I: 1
      - "y": -1.75
        I: 3.8
      - "y": -1.625
        I: 8.4
      - "y": -1.5
        I: 14.6
      - "y": -1.375
        I: 22.2
      - "y": -1.25
        I: 30.9
      - "y": -1.125
        I: 40.2
      - "y": -1
        I: 50
      - "y": -0.875
        I: 59.8
      - "y": -0.75
        I: 69.1
      - "y": -0.625
        I: 77.8
      - "y": -0.5
        I: 85.4
      - "y": -0.375
        I: 91.6
      - "y": -0.25
        I: 96.2
      - "y": -0.125
        I: 99
      - "y": 0
        I: 100
      - "y": 0.125
        I: 99
      - "y": 0.25
        I: 96.2
      - "y": 0.375
        I: 91.6
      - "y": 0.5
        I: 85.4
      - "y": 0.625
        I: 77.8
      - "y": 0.75
        I: 69.1
      - "y": 0.875
        I: 59.8
      - "y": 1
        I: 50
      - "y": 1.125
        I: 40.2
      - "y": 1.25
        I: 30.9
      - "y": 1.375
        I: 22.2
      - "y": 1.5
        I: 14.6
      - "y": 1.625
        I: 8.4
      - "y": 1.75
        I: 3.8
      - "y": 1.875
        I: 1
      - "y": 2
        I: 0
      - "y": 2.125
        I: 1
      - "y": 2.25
        I: 3.8
      - "y": 2.375
        I: 8.4
      - "y": 2.5
        I: 14.6
      - "y": 2.625
        I: 22.2
      - "y": 2.75
        I: 30.9
      - "y": 2.875
        I: 40.2
      - "y": 3
        I: 50
      - "y": 3.125
        I: 59.8
      - "y": 3.25
        I: 69.1
      - "y": 3.375
        I: 77.8
      - "y": 3.5
        I: 85.4
      - "y": 3.625
        I: 91.6
      - "y": 3.75
        I: 96.2
      - "y": 3.875
        I: 99
      - "y": 4
        I: 100
      - "y": 4.125
        I: 99
      - "y": 4.25
        I: 96.2
      - "y": 4.375
        I: 91.6
      - "y": 4.5
        I: 85.4
      - "y": 4.625
        I: 77.8
      - "y": 4.75
        I: 69.1
      - "y": 4.875
        I: 59.8
      - "y": 5
        I: 50
      - "y": 5.125
        I: 40.2
      - "y": 5.25
        I: 30.9
      - "y": 5.375
        I: 22.2
      - "y": 5.5
        I: 14.6
      - "y": 5.625
        I: 8.4
      - "y": 5.75
        I: 3.8
      - "y": 5.875
        I: 1
      - "y": 6
        I: 0
    mark: line
    encoding:
      x:
        field: "y"
        type: quantitative
        title: Place on the screen (mm)
        scale:
          domain:
          - -6
          - 6
      "y":
        field: I
        type: quantitative
        title: Brightness (% of the peak)
        scale:
          domain:
          - 0
          - 100
caption: Light of 600 nm, two slits 0.30 mm apart, and a screen 2.0 m away. The bright bands are 4.0 mm apart. Halfway between them the two waves cancel.
```

![Bright and dark bands of two slits. Brightness (% of the peak) by Place on the screen (mm). From 0 at −6 up to 100 at −4, down to 0 at −2, up to 100 at 0, down to 0 at 2, up to 100 at 4 and down to 0 at 6.](./assets/diagrams/interference-and-diffraction-picture-1.svg)

## Why it works

Light from two slits takes two ways to the screen, and mostly one is longer. At the angle θ the extra way is d sin θ, the short side of a right triangle with the long side d. If the extra way is a whole number of wavelengths, crest meets crest, and it is bright. If it is half a wavelength more, crest meets trough, and it is dark.

One slit does this with itself. At its first dark place the ways from its two edges differ by one wavelength. Each bit of one half then has a partner in the other, half a wavelength behind, and they cancel in pairs.

## The rule

One wave of a single color falls straight on the slits, and the screen is far away.
Two narrow slits a distance d apart are bright where d sin θ = mλ. They are dark where d sin θ = (m + [[1|2]])λ. Here m is 0, ±1, ±2 and so on. Near the middle of the screen the bright bands are Δy ≈ [[λL|d]] apart.
One slit of width a is dark where a sin θ = mλ, with m = ±1, ±2 and so on, but not 0. For small angles its bright middle band is about [[2λL|a]] wide.

## How to do it

1. Ask first what the light passes. For one slit, a sin θ = mλ marks dark places. For two slits or a grating, d sin θ = mλ marks bright ones.
2. Write λ, a, d and L in meters.
3. For a small angle use y ≈ L sin θ. For a large one find θ from its sine, then y = L tan θ.
4. For a thin film write the three indices in the order in which the light meets them, and count the steps up. Each step up is a flip.
5. For a telescope or an eye, set the angle between two points, [[s|L]], equal to 1.22[[λ|D]].

## Table

```quarry-table
head:
- What the light passes
- Equation
- What m = 1 marks
- What you see
rows:
- - Two slits, d apart
  - d sin θ = mλ
  - the first bright band beside the middle
  - even bands, about [[λL|d]] apart
- - One slit, a wide
  - a sin θ = mλ, without m = 0
  - the first dark place
  - a middle band about twice as wide as the others
- - A grating, lines d apart
  - d sin θ = mλ
  - the first bright line beside the middle
  - narrow bright lines with dark between them
```

## Worked example

```quarry-example
id: physics-2/maxwell-waves-and-optics/interference-and-diffraction/example
title: A coat that wears thin
q: The glass of a phone screen has n = 1.51. A clear coat with n = 1.35 on it weakens reflections. The coat is 105 nm thick when new, and 85 nm after two years of wiping. Light falls straight on from the air. Which visible wavelength does it reflect least when new, and which when worn?
steps:
- do: 'Count the flips. From air to coat the index goes up, 1.00 to 1.35: a flip. From coat to glass it goes up again, 1.35 to 1.51: a second flip.'
  because: A wave that is reflected from a higher index turns upside down. Here both do, so the flips change nothing between them.
- do: The reflection is weakest where 2nt = [[1|2]]λ_{0}, so λ_{0} = 4nt.
  because: With two flips, half a wavelength of extra path puts the two waves out of step. The next such wavelength is a third as long, which is ultraviolet.
- do: 'New: 4 × 1.35 × 105 = 567 nm. Worn: 4 × 1.35 × 85 = 459 nm.'
  because: The index stays, so the wavelength shrinks in step with the thickness.
a: "567 nm, a yellow-green, when new\n459 nm, a blue, when worn"
check: Inside the new coat this light has waves of [[567|1.35]] = 420 nm, and the way there and back, 210 nm, is half of that. Inside the worn coat it is [[459|1.35]] = 340 nm, and 170 nm is half of it again.
visual:
  kind: stage_tiles
  params:
    stages:
    - - Air to coat
      - a flip
    - - Coat to glass
      - a flip
    - - New, 105 nm
      - "567 nm"
    - - Worn, 85 nm
      - "459 nm"
  caption: Two flips even out, so the coat reflects the wavelength 4nt least. For a thinner coat that is a shorter one.
```

## The trap

Reading m = 1 as the first bright band behind one slit. With a = 0.10 mm, λ = 500 nm and L = 1.5 m, a sin θ = λ gives the place 7.5 mm from the middle, and there it is dark. The next bright band has its peak farther out, near 11 mm.

## Other ways to see it

```quarry-ways
- label: A bubble and a lens
  text: 'The skin of a bubble has air on both sides: 1.00, 1.33, 1.00. There is one step up, so one flip. Where the skin is far thinner than a wave, only the flip counts. The two waves almost cancel, and the bubble looks black there. A coat on a lens can have the indices 1.00, 1.38 and 1.52. There are two steps up, and the flips even out. So a coat of a quarter of a wave, t = [[λ_{0}|4n]], weakens the reflection of that color.'
- label: Two slits that are not so narrow
  text: 'Real slits have a width, and each spreads its light as one slit does. The fine bands of the pair lie under this broad pattern. Where a bright band of the pair falls on a dark place of the single slit, it is missing. If d is three times a, that happens to the third band: d sin θ = 3λ and a sin θ = λ are the same angle.'
- label: Why short waves see more
  text: 'In θ_{min} ≈ 1.22[[λ|D]] a small angle means fine detail. So there are two ways to see more: a wider opening, as in a large telescope, or shorter waves. An electron microscope takes the second way. The waves of its electrons are far shorter than those of light.'
```

## Going further

```quarry-parts
- title: One narrow slit
  plain: Light that passes a narrow slit does not stay in a narrow beam. It spreads, and the narrower the slit, the more it spreads. On a distant screen there is a bright band in the middle, with dark places and much fainter bands on both sides of it. The rule for the dark places looks like the one for two slits, but there it marked what is bright.
  facts:
  - The first dark places lie at sin θ = [[λ|a]], one on each side of the middle.
  - For small angles the middle band is about twice as wide as each of the others.
  visual:
    kind: vega_lite
    params:
      spec:
        title: The bands behind one slit
        data:
          values:
          - "y": -22.5
            I: 0
          - "y": -22.125
            I: 0
          - "y": -21.75
            I: 0.1
          - "y": -21.375
            I: 0.3
          - "y": -21
            I: 0.4
          - "y": -20.625
            I: 0.7
          - "y": -20.25
            I: 0.9
          - "y": -19.875
            I: 1.1
          - "y": -19.5
            I: 1.4
          - "y": -19.125
            I: 1.5
          - "y": -18.75
            I: 1.6
          - "y": -18.375
            I: 1.6
          - "y": -18
            I: 1.6
          - "y": -17.625
            I: 1.5
          - "y": -17.25
            I: 1.3
          - "y": -16.875
            I: 1
          - "y": -16.5
            I: 0.7
          - "y": -16.125
            I: 0.5
          - "y": -15.75
            I: 0.2
          - "y": -15.375
            I: 0.1
          - "y": -15
            I: 0
          - "y": -14.625
            I: 0.1
          - "y": -14.25
            I: 0.3
          - "y": -13.875
            I: 0.6
          - "y": -13.5
            I: 1.1
          - "y": -13.125
            I: 1.7
          - "y": -12.75
            I: 2.3
          - "y": -12.375
            I: 3
          - "y": -12
            I: 3.6
          - "y": -11.625
            I: 4.1
          - "y": -11.25
            I: 4.5
          - "y": -10.875
            I: 4.7
          - "y": -10.5
            I: 4.7
          - "y": -10.125
            I: 4.4
          - "y": -9.75
            I: 3.9
          - "y": -9.375
            I: 3.2
          - "y": -9
            I: 2.4
          - "y": -8.625
            I: 1.6
          - "y": -8.25
            I: 0.8
          - "y": -7.875
            I: 0.2
          - "y": -7.5
            I: 0
          - "y": -7.125
            I: 0.3
          - "y": -6.75
            I: 1.2
          - "y": -6.375
            I: 2.9
          - "y": -6
            I: 5.5
          - "y": -5.625
            I: 9
          - "y": -5.25
            I: 13.5
          - "y": -4.875
            I: 19
          - "y": -4.5
            I: 25.5
          - "y": -4.125
            I: 32.7
          - "y": -3.75
            I: 40.5
          - "y": -3.375
            I: 48.8
          - "y": -3
            I: 57.3
          - "y": -2.625
            I: 65.7
          - "y": -2.25
            I: 73.7
          - "y": -1.875
            I: 81.1
          - "y": -1.5
            I: 87.5
          - "y": -1.125
            I: 92.8
          - "y": -0.75
            I: 96.8
          - "y": -0.375
            I: 99.2
          - "y": 0
            I: 100
          - "y": 0.375
            I: 99.2
          - "y": 0.75
            I: 96.8
          - "y": 1.125
            I: 92.8
          - "y": 1.5
            I: 87.5
          - "y": 1.875
            I: 81.1
          - "y": 2.25
            I: 73.7
          - "y": 2.625
            I: 65.7
          - "y": 3
            I: 57.3
          - "y": 3.375
            I: 48.8
          - "y": 3.75
            I: 40.5
          - "y": 4.125
            I: 32.7
          - "y": 4.5
            I: 25.5
          - "y": 4.875
            I: 19
          - "y": 5.25
            I: 13.5
          - "y": 5.625
            I: 9
          - "y": 6
            I: 5.5
          - "y": 6.375
            I: 2.9
          - "y": 6.75
            I: 1.2
          - "y": 7.125
            I: 0.3
          - "y": 7.5
            I: 0
          - "y": 7.875
            I: 0.2
          - "y": 8.25
            I: 0.8
          - "y": 8.625
            I: 1.6
          - "y": 9
            I: 2.4
          - "y": 9.375
            I: 3.2
          - "y": 9.75
            I: 3.9
          - "y": 10.125
            I: 4.4
          - "y": 10.5
            I: 4.7
          - "y": 10.875
            I: 4.7
          - "y": 11.25
            I: 4.5
          - "y": 11.625
            I: 4.1
          - "y": 12
            I: 3.6
          - "y": 12.375
            I: 3
          - "y": 12.75
            I: 2.3
          - "y": 13.125
            I: 1.7
          - "y": 13.5
            I: 1.1
          - "y": 13.875
            I: 0.6
          - "y": 14.25
            I: 0.3
          - "y": 14.625
            I: 0.1
          - "y": 15
            I: 0
          - "y": 15.375
            I: 0.1
          - "y": 15.75
            I: 0.2
          - "y": 16.125
            I: 0.5
          - "y": 16.5
            I: 0.7
          - "y": 16.875
            I: 1
          - "y": 17.25
            I: 1.3
          - "y": 17.625
            I: 1.5
          - "y": 18
            I: 1.6
          - "y": 18.375
            I: 1.6
          - "y": 18.75
            I: 1.6
          - "y": 19.125
            I: 1.5
          - "y": 19.5
            I: 1.4
          - "y": 19.875
            I: 1.1
          - "y": 20.25
            I: 0.9
          - "y": 20.625
            I: 0.7
          - "y": 21
            I: 0.4
          - "y": 21.375
            I: 0.3
          - "y": 21.75
            I: 0.1
          - "y": 22.125
            I: 0
          - "y": 22.5
            I: 0
        mark: line
        encoding:
          x:
            field: "y"
            type: quantitative
            title: Place on the screen (mm)
            scale:
              domain:
              - -22.5
              - 22.5
          "y":
            field: I
            type: quantitative
            title: Brightness (% of the peak)
            scale:
              domain:
              - 0
              - 100
    caption: Light of 500 nm, a slit 0.10 mm wide, and a screen 1.5 m away. It is dark at 7.5 mm, 15 mm and 22.5 mm from the middle. The side bands have less than 5% of the brightness in the middle.
- title: Thin films
  plain: A thin film sends back light from both of its faces. The second wave also goes through the film and back, which is a way of 2t for a film of the thickness t. Inside the film the waves are shorter, [[λ_{0}|n]], so the way 2t counts as 2nt. One more thing counts. A wave that is reflected from a medium of higher index turns upside down, and that is a shift of half a wave. One that is reflected from a lower index does not flip. So write down the three indices and count the steps up.
  facts:
  - All this is for light that falls straight on, and λ_{0} is its wavelength in empty space. Bright means the strongest reflection and dark the weakest. The dark is complete only if the two waves are equally strong.
  - 'One flip in all: bright where 2nt = (m + [[1|2]])λ_{0}, dark where 2nt = mλ_{0}, with m = 0, 1, 2 and so on.'
  - 'No flip or two flips: bright where 2nt = mλ_{0}, dark where 2nt = (m + [[1|2]])λ_{0}.'
- title: Many slits
  plain: 'A **diffraction grating** is a plate with very many fine lines, hundreds on each millimeter. Its bright places lie where those of two slits with the same spacing lie: d sin θ = mλ. But with many slits a small step to the side is enough to make the waves cancel. So the bright places are narrow lines, with dark between them. Away from the middle each color has its own angle, so the grating spreads light into a clean row of colors. From such rows astronomers read what the stars are made of.'
  facts:
  - With 500 lines on each millimeter, d = [[1|500]] mm = 2.0 × 10^{−6} m.
  - A line reaches a screen in front of the grating only if sin θ = [[mλ|d]] lies between −1 and 1.
  - The more slits the light passes, the narrower the bright lines are.
- title: How fine a detail can be
  plain: A star is a point to us, but even a perfect telescope shows it as a small round spot with faint rings. Its mirror is an opening too, and the light spreads behind it. Two stars that are closer together than the radius of that spot run into one. A wider mirror or shorter waves make the spot smaller and the picture finer.
  facts:
  - For a round opening of the diameter D, two points can be told apart if the angle between them is at least about θ_{min} ≈ 1.22[[λ|D]], in radians. This is Rayleigh's rule.
  - It is a rule of thumb for perfect optics, where only the spreading of the light blurs the picture. Moving air or a poor lens makes it worse.
```

## Common mistakes

```quarry-counter
- wrong: A narrower slit makes a narrower band of light.
  why: The middle band is about [[2λL|a]] wide, and the width of the slit stands below the line.
  right: Half the slit makes the band twice as wide.
- wrong: One slit is dark at m = 0, because a sin θ = mλ marks the dark places.
  why: Straight ahead the ways from all parts of the slit are equally long, so all the waves arrive in step.
  right: The middle is the brightest place. The dark ones begin at m = 1 and m = −1.
```

## Tips

- For the highest order of a grating, divide d by λ and take the largest whole number below the result. If [[d|λ]] is exactly 4, it is 3, because the fourth order would leave along the grating.
- Put two slits and their screen under water, and the bands move closer together. All the waves are shorter there, by the factor n.

## Reminders

```quarry-remind
- skill: Small-angle approximation in optics
  text: For a band near the middle of a distant screen, sin θ ≈ [[y|L]].
- skill: Reflection, Snell, and lenses
  text: 'In a medium with the index n light is slower than in empty space, and its waves are shorter: [[λ_{0}|n]].'
```

## Practice ladder

```quarry-ladder
- id: physics-2/maxwell-waves-and-optics/interference-and-diffraction/ladder/1
  title: 'Rung 1: two slits'
  q: Light of 600 nm falls straight on two narrow slits that are 0.30 mm apart. The screen is 2.0 m away. How far apart are the bright bands near the middle, and how far from the middle is the third one, m = 3?
  steps:
  - do: Δy = [[λL|d]] = [[6.00 × 10^{−7} × 2.0|3.0 × 10^{−4}]] = 4.0 × 10^{−3} m.
    because: All lengths in meters. Near the middle the bands are evenly spaced.
  - do: y_{3} = 3 × 4.0 mm = 12 mm.
    because: The middle band is m = 0, so the third one beside it is three steps away.
  a: "4.0 mm\n12 mm"
  check: 'The exact way: sin θ = [[3λ|d]] = [[1.80 × 10^{−6}|3.0 × 10^{−4}]] = 0.0060, which is an angle of 0.344°. Then y = 2.0 × tan 0.344° ≈ 0.012 m. So small an angle allows the short way.'
- id: physics-2/maxwell-waves-and-optics/interference-and-diffraction/ladder/2
  title: 'Rung 2: one slit'
  q: Light of 500 nm falls straight on a slit 0.10 mm wide. The screen is 1.5 m away. How far from the middle is the first dark place, and how wide is the middle band?
  steps:
  - do: y_{1} ≈ [[λL|a]] = [[5.00 × 10^{−7} × 1.5|1.0 × 10^{−4}]] = 7.5 × 10^{−3} m.
    because: The first dark place is at a sin θ = λ, and for so small an angle sin θ ≈ [[y|L]].
  - do: The middle band is 2 × 7.5 = 15 mm wide.
    because: It reaches from the first dark place on one side to the first on the other.
  a: "7.5 mm\n15 mm"
  check: 'Back from the band to the light: [[a × 15 mm|2L]] = [[1.0 × 10^{−4} × 0.015|2 × 1.5]] = 5.0 × 10^{−7} m, the 500 nm we began with.'
- id: physics-2/maxwell-waves-and-optics/interference-and-diffraction/ladder/3
  title: 'Rung 3: a grating'
  q: A grating has 500 lines on each millimeter. Light of 500 nm falls straight on it. At what angle is the first bright line, m = 1? What is the highest order that a very wide screen in front of the grating can show?
  steps:
  - do: d = [[1 mm|500]] = 2,000 nm, so sin θ_{1} = [[500|2,000]] = 0.250 and θ_{1} ≈ 14.5°.
    because: d sin θ = mλ with m = 1, and both lengths in nanometers.
  - do: sin θ = m × 0.250, which is 0.750 for m = 3 and 1 for m = 4. So the highest order is 3, at 48.6°.
    because: The fourth would leave at 90°, along the grating, and never meet a screen in front.
  a: "14.5°\nThe third order, at 48.6°"
  check: "2,000 × sin 48.6° ≈ 1,500 nm, which is three wavelengths, and 2,000 × sin 14.5° ≈ 500 nm, which is one."
```

## Flash cards

```quarry-flash
- id: physics-2/maxwell-waves-and-optics/interference-and-diffraction/flash/1
  q: Near the middle of a distant screen, how far apart are the bright bands of two slits?
  a: About Δy = [[λL|d]].
- id: physics-2/maxwell-waves-and-optics/interference-and-diffraction/flash/2
  q: Light falls straight on a surface. When does the reflected wave flip?
  a: When it is reflected from a medium with a higher index.
- id: physics-2/maxwell-waves-and-optics/interference-and-diffraction/flash/3
  q: What does θ_{min} ≈ 1.22[[λ|D]] tell you about a telescope?
  a: The smallest angle between two points that it can show as two, if nothing else blurs the picture.
```

## More pictures

```quarry-visuals
- kind: explorer
  name: sinusoid
  params:
    a: 1
    b: 1
    c: 0
    d: 0
  caption: 'The dashed wave stays. Slide φ to shift the other one. At φ = π it is half a wave behind, and each of its crests stands over a trough: added up, the two would cancel.'
```

![graph](./assets/diagrams/interference-and-diffraction-picture-2.svg)
