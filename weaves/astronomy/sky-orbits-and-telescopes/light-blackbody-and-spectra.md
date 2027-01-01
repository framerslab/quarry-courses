---
id: "7bbba316-a5b8-5392-828d-48dfbe80ae34"
slug: light-blackbody-and-spectra
title: Light, blackbodies, and spectra
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/sky-orbits-and-telescopes/light-blackbody-and-spectra
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Light, blackbodies, and spectra

## In plain words

Turn up an old light bulb with a dimmer. The wire inside glows dull red, then orange, then yellow-white, and it gets much brighter. You can see from across the room how hot it is. Stars work the same way. Where no dust in between has reddened the light, a reddish star is cooler and a bluish star is hotter, so the color tells you the temperature of a place no thermometer will ever reach. Light spread out by color is called a **spectrum**. A body that takes in all the light that falls on it and glows only because it is hot is called a **blackbody**. Its spectrum depends on one number, its temperature. No real thing is a perfect blackbody, but stars come close.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Glow at each wavelength
    data:
      values:
      - w: 100
        g: 0
      - w: 150
        g: 0.6
      - w: 200
        g: 7.3
      - w: 250
        g: 26.2
      - w: 300
        g: 52
      - w: 350
        g: 75.4
      - w: 400
        g: 91.2
      - w: 450
        g: 98.8
      - w: 483
        g: 100
      - w: 520
        g: 98.7
      - w: 580
        g: 92.7
      - w: 650
        g: 82.6
      - w: 725
        g: 70.9
      - w: 800
        g: 60
      - w: 900
        g: 47.4
      - w: 1000
        g: 37.4
      - w: 1150
        g: 26.4
      - w: 1300
        g: 18.9
      - w: 1500
        g: 12.5
    layer:
    - mark: line
      encoding:
        x:
          field: w
          type: quantitative
          title: Wavelength (nm)
          scale:
            domain:
            - 100
            - 1500
        "y":
          field: g
          type: quantitative
          title: Glow (6,000 K peak = 100)
          scale:
            domain:
            - 0
            - 120
    - mark: line
      data:
        values:
        - w: 100
          g: 0
        - w: 150
          g: 0
        - w: 200
          g: 0.7
        - w: 250
          g: 3.8
        - w: 300
          g: 10.5
        - w: 350
          g: 19.1
        - w: 400
          g: 27.5
        - w: 450
          g: 33.9
        - w: 483
          g: 36.9
        - w: 520
          g: 39
        - w: 580
          g: 40.2
        - w: 650
          g: 39
        - w: 725
          g: 36
        - w: 800
          g: 32.2
        - w: 900
          g: 27
        - w: 1000
          g: 22.3
        - w: 1150
          g: 16.6
        - w: 1300
          g: 12.4
        - w: 1500
          g: 8.5
      encoding:
        x:
          field: w
          type: quantitative
        "y":
          field: g
          type: quantitative
    - mark: line
      data:
        values:
        - w: 100
          g: 0
        - w: 150
          g: 0
        - w: 200
          g: 0
        - w: 250
          g: 0.2
        - w: 300
          g: 1
        - w: 350
          g: 2.5
        - w: 400
          g: 4.5
        - w: 450
          g: 6.8
        - w: 483
          g: 8.3
        - w: 520
          g: 9.8
        - w: 580
          g: 11.6
        - w: 650
          g: 12.8
        - w: 725
          g: 13.2
        - w: 800
          g: 12.9
        - w: 900
          g: 11.9
        - w: 1000
          g: 10.5
        - w: 1150
          g: 8.5
        - w: 1300
          g: 6.8
        - w: 1500
          g: 4.9
      encoding:
        x:
          field: w
          type: quantitative
        "y":
          field: g
          type: quantitative
    - mark: text
      data:
        values:
        - w: 483
          g: 100
          label: "6,000 K"
        - w: 580
          g: 40.2
          label: "5,000 K"
        - w: 725
          g: 13.2
          label: "4,000 K"
      encoding:
        x:
          field: w
          type: quantitative
        "y":
          field: g
          type: quantitative
        text:
          field: label
caption: How much light a blackbody gives off at each wavelength, at three temperatures. The highest point of the 6,000 K curve is set to 100. The peaks lie at 483 nm for 6,000 K, 580 nm for 5,000 K and 725 nm for 4,000 K. The hotter body is brighter at every wavelength.
```

![Glow at each wavelength. Glow (6,000 K peak = 100) by Wavelength (nm). Solid line: from 0 at 100 up to 100 at 483 and down to 12.5 at 1500. Dashed line: from 0 at 100 level to 0 at 150, up to 40.2 at 580 and down to 8.5 at 1500. Dotted line: from 0 at 100 level to 0 at 200, up to 13.2 at 725 and down to 4.9 at 1500. Marked: 6,000 K, 5,000 K and 4,000 K.](./assets/diagrams/light-blackbody-and-spectra-picture-1.svg)

## Why it works

The particles of a warm body jostle all the time, and jostled electric charges give off light. In a hotter body they jostle harder. So it gives off more photons of every kind, and most of all more of those that need much energy, which are the short ones. The peak moves toward the blue, and the total climbs steeply. At twice the temperature the average photon carries twice the energy, and 8 times as many photons leave each square meter every second. Together that makes 2 × 8 = 16 times the power, which is 2⁴. What the body is made of does not matter.

## The rule

For a blackbody at temperature T in kelvins, the spectrum peaks at λ_{max} = [[2.898 × 10⁶ nm·K|T]] (**Wien's law**), and each square meter of surface gives off F = σT⁴ watts, with σ = 5.67 × 10⁻⁸ W/(m²·K⁴) (the **Stefan-Boltzmann law**). For every kind of light in empty space, c = λf.

## How to do it

1. Change the temperature to kelvins before anything else: add 273 to degrees Celsius.
2. For the peak, divide 2.898 × 10⁶ by T. The answer is in nanometers.
3. To get a temperature from a peak, divide 2.898 × 10⁶ by the wavelength in nanometers.
4. To compare two surfaces, square meter against square meter, use [[F_{2}|F_{1}]] = ([[T_{2}|T_{1}]])⁴. The σ cancels.
5. To compare whole stars, multiply by the ratio of their surfaces, which goes as the square of the width.

## Table

```quarry-table
head:
- Kind of light
- Wavelength
- What shines in it
rows:
- - Radio, with microwaves
  - longer than 1 mm
  - cold gas between the stars, electrons in magnetic fields
- - Infrared
  - about 700 nm to 1 mm
  - warm dust, planets, people
- - Visible
  - about 400 to 700 nm
  - stars like the Sun
- - Ultraviolet
  - "10 to 400 nm"
  - the hottest stars
- - X-rays
  - "0.01 to 10 nm"
  - gas at millions of degrees
- - Gamma rays
  - shorter than 0.01 nm
  - exploding stars and other violent events
```

## Worked example

```quarry-example
id: astronomy/sky-orbits-and-telescopes/light-blackbody-and-spectra/example
title: The temperature of a white star
q: The spectrum of a star peaks at 420 nm. How hot is its surface, and how many times as much light does each square meter of it give off as a square meter of the Sun, at 5,772 K?
steps:
- do: T = [[2.898 × 10⁶|420]] = 6,900 K.
  because: Wien's law, solved for the temperature. The nanometers cancel.
- do: '[[F_{star}|F_{Sun}]] = ([[6,900|5,772]])⁴ ≈ 1.1954⁴.'
  because: The Stefan-Boltzmann law for both, divided. The constant σ cancels.
- do: "1.1954² ≈ 1.429 and 1.429² ≈ 2.04."
  because: A fourth power is a square, squared again.
a: "6,900 K\nabout twice as much light (2.04 times)"
check: 'The hotter star must have the shorter peak: 420 nm against the Sun''s 502 nm, and 502 ÷ 420 ≈ 1.195, the same ratio as the temperatures. Each square meter gives off 5.67 × 10⁻⁸ × 6,900⁴ ≈ 1.285 × 10⁸ W, and the Sun''s gives off 6.29 × 10⁷ W: 2.04 times as much.'
```

## The trap

Leaving the temperature in degrees Celsius. A stove ring at 650 °C is not twice as hot as one at 325 °C in these laws. In kelvins it is 923 against 598, a ratio of about 1.543, and 1.543⁴ ≈ 5.7, not 16.

## Other ways to see it

```quarry-ways
- label: As a curve you can pull
  text: 'Count the temperature x in thousands of kelvins, and the peak wavelength y in micrometers, where 1 micrometer is 1,000 nanometers. Then the law for the peak, Wien''s law, reads y ≈ [[2.9|x]], close to the curve y = [[3|x]] shown here. Follow the curve: at twice the temperature the peak lies at half the wavelength.'
  visual:
    kind: explorer
    name: transformations
    params:
      fn: recip
      a: 3
      b: 1
      h: 0
      k: 0
    caption: The curve y = 3/x. Only its right half, where x is above 0, stands for temperatures.
- label: With three stars
  text: A cool star, the Sun and a hot star have their peaks in three different kinds of light. Your eye sees only the part of each spectrum between about 400 and 700 nanometers. The cool star gives more red there and the hot star more blue.
  visual:
    kind: value_rows
    params:
      headings:
      - Surface
      - Peak
      - Light
      rows:
      - - "3,000 K"
        - "966 nm"
        - infrared
      - - "5,772 K, Sun"
        - "502 nm"
        - visible
      - - "10,000 K"
        - "290 nm"
        - ultraviolet
      focus:
      - 2
    caption: Peak wavelength = 2,898,000 ÷ temperature.
- label: Square meter by square meter
  text: Each square meter of the Sun's surface gives off about 63 million watts. If the surface had half the temperature, each square meter would give off only a sixteenth of that, about 3.9 million watts, because 2 × 2 × 2 × 2 = 16. A small change in temperature makes a large change in light.
```

## Going further

```quarry-parts
- title: What light is
  plain: 'Light is a wave, a ripple that needs no water and no air. The distance from one crest to the next is its **wavelength**, λ. The number of crests that pass you each second is its **frequency**, f, counted in hertz (Hz). Your eye reads wavelength as color: violet near 400 nanometers, red near 700. A nanometer (nm) is a billionth of a meter, 10⁻⁹ m. Radio waves, X-rays and the rest are the same kind of wave with other wavelengths.'
  facts:
  - In empty space all light moves at c ≈ 3.00 × 10⁸ m/s. If f crests pass each second and each is λ long, the wave moves λ × f per second, so c = λf.
  - Light arrives in small packets called **photons**. The shorter the wavelength, the more energy one photon carries.
  - 'Temperatures are counted in kelvins (K), from the lowest temperature there can be: K = °C + 273.15. Here 273 is close enough.'
```

## Common mistakes

```quarry-counter
- wrong: Red stars are hotter than blue stars, as on a water tap.
  why: The colors on a tap are only a sign. In light, red is the long wavelength, and λ_{max} = [[2.898 × 10⁶ nm·K|T]] says that long peaks belong to low temperatures.
  right: Red stars have surfaces near 3,000 K, blue stars of 10,000 K and more.
- wrong: The Sun's peak is at 502 nm, which is green, so the Sun should look green.
  why: The peak is broad. The Sun sends much light of every visible color, and the eye reads the mix as white.
  right: Above the air the Sun looks white. No star looks green to the eye.
- wrong: Things at room temperature give off no light.
  why: At 293 K the peak is at about 9,900 nm. That is infrared light, which the eye cannot see.
  right: Everything glows. Cool things glow in light we need instruments to see.
```

## Tips

- Remember one star and scale from it: the Sun, 5,772 K, peak at 502 nm.
- Short waves go with high frequency and with much energy in each photon. In the glow of a hot body, a peak at short waves goes with a high temperature.

## Reminders

```quarry-remind
- skill: The reciprocal curve
  text: 'In y = [[k|x]] the product xy stays the same: twice the x gives half the y.'
- skill: Fourth powers
  text: 'Square twice: 3⁴ = 9² = 81, and ([[1|2]])⁴ = [[1|16]].'
```

## Practice ladder

```quarry-ladder
- id: astronomy/sky-orbits-and-telescopes/light-blackbody-and-spectra/ladder/rung-1-from-wavelength-to-frequency
  title: 'Rung 1: from wavelength to frequency'
  q: Red light has a wavelength of 650 nm. What is its frequency?
  steps:
  - do: "650 nm = 650 × 10⁻⁹ m = 6.50 × 10⁻⁷ m."
    because: The speed is in meters a second, so the wavelength must be in meters.
  - do: f = [[c|λ]] = [[3.00 × 10⁸|6.50 × 10⁻⁷]] ≈ 4.62 × 10¹⁴ Hz.
    because: Solve c = λf for f. Dividing by 10⁻⁷ adds 7 to the exponent.
  a: about 4.62 × 10¹⁴ Hz
  check: "6.50 × 10⁻⁷ × 4.62 × 10¹⁴ ≈ 3.00 × 10⁸ m/s."
- id: astronomy/sky-orbits-and-telescopes/light-blackbody-and-spectra/ladder/rung-2-a-glowing-stove
  title: 'Rung 2: a glowing stove'
  q: The ring of an electric stove is at 650 °C and glows dull red. At what wavelength does its spectrum peak? Why can you see it glow at all?
  steps:
  - do: T = 650 + 273 = 923 K.
    because: The laws need kelvins.
  - do: λ_{max} = [[2.898 × 10⁶|923]] ≈ 3,140 nm.
    because: Wien's law. This is far outside the visible stretch, in the infrared.
  - do: The curve has a thin tail toward short waves. It reaches a little below 700 nm, into the red end of what you can see.
    because: A blackbody gives off some light at every wavelength, not only at the peak.
  a: about 3,140 nm, in the infrared; you see the end of its short-wavelength tail, which is red
  check: "923 K is about 0.16 of the Sun's 5,772 K, and 502 nm ÷ 0.16 ≈ 3,140 nm."
- id: astronomy/sky-orbits-and-telescopes/light-blackbody-and-spectra/ladder/rung-3-why-a-sunspot-looks-dark
  title: 'Rung 3: why a sunspot looks dark'
  q: The dark middle of a sunspot is at about 3,900 K, and the surface around it at 5,772 K. Count light of all wavelengths together. How much does a square meter of the spot give off, compared with a square meter beside it?
  steps:
  - do: '[[3,900|5,772]] ≈ 0.6757.'
    because: The ratio of the temperatures is all you need.
  - do: "0.6757² ≈ 0.4566 and 0.4566² ≈ 0.208."
    because: The light goes as the fourth power.
  a: about 21% as much
  check: σ × 3,900⁴ ≈ 1.31 × 10⁷ W/m² and σ × 5,772⁴ ≈ 6.29 × 10⁷ W/m², and 1.31 ÷ 6.29 ≈ 0.208.
- id: astronomy/sky-orbits-and-telescopes/light-blackbody-and-spectra/ladder/rung-4-large-and-cool-or-small-and-hot
  title: 'Rung 4: large and cool, or small and hot'
  q: Star A is 3 times as wide as star B, and its temperature is half that of B. Which star gives off more light in all?
  steps:
  - do: 'Surface: A has 3² = 9 times the surface of B.'
    because: The surface of a ball grows with the square of its width.
  - do: 'Per square meter: A gives ([[1|2]])⁴ = [[1|16]] as much as B.'
    because: Fourth power of the temperature.
  - do: 'In all: 9 × [[1|16]] = [[9|16]] ≈ 0.56.'
    because: The total is the surface times the light of each square meter.
  a: Star B. Star A gives off only about 0.56 times as much.
  check: To match B, star A would need 16 times its surface, so it would have to be √{16} = 4 times as wide. It is only 3 times as wide.
```

## Flash cards

```quarry-flash
- id: astronomy/sky-orbits-and-telescopes/light-blackbody-and-spectra/flash/a-star-s-spectrum-peaks-at
  q: A star's spectrum peaks at 725 nm. About how hot is its surface?
  a: About 4,000 K, because 2.898 × 10⁶ ÷ 725 ≈ 4,000.
- id: astronomy/sky-orbits-and-telescopes/light-blackbody-and-spectra/flash/the-temperature-of-a-surface-triples
  q: The temperature of a surface triples. By what factor does its light grow?
  a: By 3⁴ = 81.
- id: astronomy/sky-orbits-and-telescopes/light-blackbody-and-spectra/flash/which-has-the-shorter-wavelength-blue
  q: Which has the shorter wavelength, blue light or red light?
  a: Blue light. It lies toward the 400 nm end of the visible stretch, red toward the 700 nm end.
```
