---
id: "3ffdd286-0911-5b13-9b56-ed8527938636"
slug: parallax-magnitudes-and-hr-diagram
title: Parallax and the H-R diagram
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/solar-system-and-stars/parallax-magnitudes-and-hr-diagram
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Parallax and the H-R diagram

## In plain words

Hold up a thumb at arm's length and look at it with one eye, then with the other. It jumps against the background, and it jumps less the farther away you hold it. Astronomers do the same with a much wider pair of eyes. They photograph a star when it stands farthest to one side, and again six months later, when Earth is on the other side of its orbit. A near star has shifted against the far ones. Take off the slow drift that the star has of its own, and half of the shift that is left is the star's **parallax**. It gives the distance. Once you know the distance, you can work out how much light the star really gives out each second, its **luminosity**. Then you can sort stars by their light and their temperature, and a pattern appears.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: An H-R diagram
    data:
      values:
      - cls: B
        power: 3
        group: Main seq.
      - cls: A
        power: 1.4
        group: Main seq.
      - cls: F
        power: 0.6
        group: Main seq.
      - cls: G
        power: 0
        group: Main seq.
      - cls: K
        power: -0.6
        group: Main seq.
      - cls: M
        power: -2
        group: Main seq.
      - cls: G
        power: 1.8
        group: Giants
      - cls: K
        power: 2.2
        group: Giants
      - cls: M
        power: 3
        group: Giants
      - cls: B
        power: -1.6
        group: W. dwarfs
      - cls: A
        power: -2.6
        group: W. dwarfs
      - cls: F
        power: -3.3
        group: W. dwarfs
    mark: point
    encoding:
      x:
        field: cls
        type: nominal
        sort: null
        title: Class, hot to cool
      "y":
        field: power
        type: quantitative
        title: Luminosity, power of 10
        scale:
          domain:
          - -4
          - 6
      color:
        field: group
        type: nominal
caption: 'Each dot is a typical star. Up the side is the power of 10 of the luminosity: 0 is the Sun, 2 is 100 Suns, −2 is a hundredth of the Sun. The main sequence runs down to the right, with giants above it and white dwarfs below. The rare O stars lie off the left edge.'
```

![An H-R diagram. Luminosity, power of 10 by Class, hot to cool. Main seq.: 3 at B, 1.4 at A, 0.6 at F, 0 at G, −0.6 at K and −2 at M. Giants: 1.8 at G, 2.2 at K and 3 at M. W. dwarfs: −1.6 at B, −2.6 at A and −3.3 at F.](./assets/diagrams/parallax-magnitudes-and-hr-diagram-picture-1.svg)

## Why it works

Earth's distance from the Sun is the short side of a long, thin triangle with the star at its tip. Make the star twice as far away and the angle at the tip is halved, so distance and angle are in inverse proportion. A **parsec** is the distance at which that angle is exactly 1 arcsecond, which is [[1|3,600]] of a degree. The light we catch has spread evenly over a sphere of area 4π d² with the star at its center, so the brightness here times that whole area gives back everything the star sent out.

## The rule

Distance: d = [[1|p]], with p in arcseconds and d in parsecs. One parsec is 3.26 light-years. Luminosity: L = 4π d² b, where b is the brightness we receive, with no light lost to dust on the way. For L in watts, put d in meters and b in watts per square meter. Size, compared with the Sun: [[L|L_{sun}]] = ([[R|R_{sun}]])² ([[T|T_{sun}]])⁴, where T is the temperature of the surface and T_{sun} = 5,772 K.

## How to do it

1. Turn the parallax into a distance: d = [[1|p]]. Multiply by 3.26 if you want light-years.
2. To compare two stars, use ratios: the luminosity goes with the brightness times the distance squared.
3. To find a radius, divide the star's temperature by the Sun's and raise the answer to the power 4.
4. Divide [[L|L_{sun}]] by that number and take the square root. That is the radius in Suns.
5. Say what it is: near 1 Sun, larger than 10, or near 0.01.

## Table

```quarry-table
head:
- Class
- Surface temperature (K)
- Color
- A star you can look up
rows:
- - O
  - above 30,000
  - blue
  - Naos
- - B
  - "10,000 to 30,000"
  - blue-white
  - Rigel
- - A
  - "7,300 to 10,000"
  - white
  - Sirius A
- - F
  - "6,000 to 7,300"
  - yellow-white
  - Procyon A
- - G
  - "5,300 to 6,000"
  - yellow
  - the Sun
- - K
  - "3,900 to 5,300"
  - orange
  - Arcturus
- - M
  - below 3,900
  - red
  - Proxima Centauri
```

## Worked example

```quarry-example
title: How far away and how big is Epsilon Eridani?
q: The star Epsilon Eridani has a parallax of 0.3122 arcsecond. Its surface is at 5,020 K and its luminosity is 0.33 of the Sun's. Find its distance in parsecs and in light-years, and its radius in Suns.
steps:
- do: d = [[1|0.3122]] ≈ 3.20 pc, and 3.20 × 3.26 ≈ 10.4 light-years.
  because: The distance in parsecs is one over the parallax in arcseconds.
- do: '[[T|T_{sun}]] = 5,020 ÷ 5,772 ≈ 0.870, and 0.870⁴ ≈ 0.573.'
  because: Each square meter gives out light in proportion to T⁴, so this surface gives 0.573 of what the Sun's gives.
- do: ([[R|R_{sun}]])² = 0.33 ÷ 0.573 ≈ 0.576.
  because: L = R² T⁴ in Suns, so divide the luminosity by the temperature factor.
- do: '[[R|R_{sun}]] = √{0.576} ≈ 0.76.'
  because: The square root undoes the square.
a: "3.20 parsecs, or 10.4 light-years\nAbout 0.76 of the Sun's radius"
check: "0.76² × 0.870⁴ ≈ 0.578 × 0.573 ≈ 0.33. For the distance, 1 ÷ 3.20 ≈ 0.313 arcsecond, and 10.4 ÷ 3.26 ≈ 3.19 pc. The star is a little smaller, cooler and fainter than the Sun, a class K star on the main sequence."
id: astronomy/solar-system-and-stars/parallax-magnitudes-and-hr-diagram/example
```

## The trap

Reading the temperature along the bottom of the H-R diagram like an ordinary axis. It runs backward, with hot on the left and cool on the right. A dot at the far right is one of the coolest stars, not one of the hottest.

## Other ways to see it

```quarry-ways
- label: As a triangle
  text: Draw a line from the star to the Sun, and a short one from the Sun to Earth. The Sun sits at the square corner. The angle at the star is the parallax. Move the star farther away and the triangle gets longer and the angle smaller.
  visual:
    kind: triangle
    params:
      hi:
      - opp
      - adj
      labels:
        opp: "1 AU"
        adj: d
        hyp: ""
    caption: The star is at the left tip and the Sun at the square corner. The angle θ at the star is the parallax p. A real one is thousands of times thinner than this.
- label: With numbers
  text: The units are chosen so that the arithmetic is one division. An angle of 1 arcsecond means 1 parsec. Half the angle means twice the distance, and a tenth of the angle means ten times the distance.
  visual:
    kind: fntable
    params:
      in: p (arcseconds)
      out: d (parsecs)
      x:
      - 1
      - 0.5
      - 0.1
      - 0.01
      "y":
      - 1
      - 2
      - 10
      - 100
      eval:
      - 0.1
    caption: 'Read down: a parallax of 0.1 arcsecond means 10 parsecs.'
- label: As two lights at night
  text: A bicycle lamp across the road and a lighthouse on the horizon can look equally bright. Your eye cannot tell which is the stronger light until you know how far off each one is. The night sky is full of such pairs, and parallax is what tells them apart.
```

## Ways to say and write it

```quarry-forms
words: the distance in parsecs is one over the parallax in arcseconds
sentence: Parallax gives the distance, distance and brightness give the luminosity, and luminosity and temperature give the size.
math:
- d = [[1|p]]
- L = 4π d² b
- '[[L|L_{sun}]] = ([[R|R_{sun}]])² ([[T|T_{sun}]])⁴'
analogy: From a moving train the fence posts rush past while the hills hardly stir. How fast a thing slides by tells you how near it is.
```

## Strategy

```quarry-strategy
title: What kind of star is it?
steps:
- Find the distance from the parallax.
- Find the luminosity from the distance and the brightness.
- Set the luminosity beside the temperature.
flow:
- ask: Is it cool, below about 5,000 K, and yet much brighter than the Sun?
  "yes": 'A giant or a supergiant: upper right.'
  "no": Go on.
- ask: Is it hotter than the Sun and yet much fainter?
  "yes": 'A white dwarf: lower left.'
  "no": Most likely a main-sequence star.
```

## Going further

```quarry-parts
- title: 'Magnitudes: a scale that runs backward'
  plain: Greek astronomers called the brightest stars first magnitude and the faintest ones sixth. Our scale grew out of that, so a larger number means a fainter star. It is set so that 5 magnitudes are a factor of exactly 100 in brightness. One magnitude is then a factor of about 2.512, because 2.512 multiplied by itself five times is very nearly 100. How bright a star looks from Earth is its apparent magnitude, m. How bright it would look from 10 parsecs is its absolute magnitude, M, and that compares stars fairly.
  facts:
  - 'The Sun: apparent magnitude −26.7, because it is so close. Absolute magnitude +4.8: from 10 parsecs it would be a faint star.'
  - At 100 parsecs a star is ten times as far away as at 10 parsecs. It is 100 times as faint, and so its m is 5 more than its M.
  - In general, with no dust on the way, m − M = 5 log₁₀([[d|10]]), with d in parsecs.
  visual:
    kind: number_line
    params:
      lo: -30
      hi: 10
      lo_closed: false
      hi_closed: false
      marks:
      - - -26.7
        - Sun
      - - -12.7
        - full Moon
      - - -1.5
        - Sirius
      - - 6
        - faintest by eye
    caption: 'Apparent magnitudes. The farther left, the brighter: the Sun is near −27, the full Moon near −13, and the faintest stars you can see near 6.'
- title: 'O B A F G K M: classes by temperature'
  plain: Spread a star's light into a spectrum and you see dark lines, where atoms near the star's surface have taken light out. Which lines show depends mainly on how hot that surface is. Astronomers sorted the spectra into classes with letters for names, and later put them in order of temperature. From hot to cool the order is O, B, A, F, G, K, M. Each class is cut into steps, numbered from 0, the hottest, to 9. The Sun is a G2 star. The table gives rounded limits; books differ by a few hundred kelvins.
  facts:
  - The letters stand for nothing. They are left over from an older order.
  - 'Color goes with temperature: the hottest stars look blue and the coolest look red.'
- title: Reading the Hertzsprung-Russell diagram
  plain: 'Give every star a dot. Put its luminosity up the side and its temperature along the bottom, with hot on the left. That chart is the **Hertzsprung-Russell diagram**, or H-R diagram. The dots do not scatter evenly. About nine in ten lie along one band, from hot and bright at the upper left to cool and faint at the lower right. The band is the **main sequence**, and its stars fuse hydrogen in their cores, as the Sun does. Stars at the upper right are cool and yet bright, so they must be huge: red giants and supergiants. Stars at the lower left are hot and yet faint, so they must be tiny: white dwarfs.'
  facts:
  - Up the side, each step multiplies the light by the same factor, so that very faint and very bright stars fit on one chart.
  - A star moves about on this chart as it ages. The chart shows light and temperature, not places in the sky.
  visual:
    kind: value_rows
    params:
      headings:
      - Star
      - Radius in Suns
      rows:
      - - White dwarf
        - about 0.01
      - - The Sun
        - "1"
      - - Red giant
        - "10 to 300"
      - - Supergiant
        - "30 to 1,500"
      focus:
      - 2
    caption: Rough sizes. A white dwarf is about as wide as Earth, and the largest supergiants would swallow the orbit of Mars.
- title: On the main sequence, mass decides
  plain: 'Weigh the stars of the main sequence, by the method of the next lesson, and a rule appears: the heavier the star, the brighter it is, and steeply so. A heavier star needs more pressure to hold itself up, so its core is hotter, and fusion speeds up enormously with temperature.'
  facts:
  - '[[L|L_{sun}]] ≈ ([[M|M_{sun}]])^{3.5}, where M is now the mass.'
  - Twice the Sun's mass gives 2^{3.5} ≈ 11 times its light. Half the mass gives about 0.09 of its light.
  - This is an average drawn from measured stars, fair from about 0.5 to 20 Suns and rough outside that range. It holds for the main sequence only.
  visual:
    kind: fntable
    params:
      in: Mass (Suns)
      out: Light (Suns)
      x:
      - 0.5
      - 1
      - 2
      - 5
      - 10
      "y":
      - "0.09"
      - "1"
      - "11"
      - "280"
      - "3,200"
      eval:
      - 2
    caption: Mass and light on the main sequence, from the 3.5 power. Ten times the mass gives about 3,200 times the light.
```

## Common mistakes

```quarry-counter
- wrong: A star of magnitude 5 is brighter than a star of magnitude 1.
  why: The scale began as a ranking, with first magnitude for the brightest.
  right: Magnitude 1 is brighter, by a factor of 2.512⁴, about 40.
- wrong: A red giant is bright because it is very hot.
  why: Red is the color of a cool surface. Each square meter of it gives out less light than a square meter of the Sun.
  right: A red giant is bright because it has so many square meters.
- wrong: The parallax is the whole shift you see in six months.
  why: In six months Earth moves 2 AU, across the full width of its orbit. The definition uses 1 AU.
  right: The parallax is half of the widest shift that Earth's orbit gives the star.
```

## Tips

- Small parallax, great distance. If your answer grows when the angle grows, you have multiplied where you should divide.
- Before you read an H-R diagram, find the Sun: class G, luminosity 1. Everything else is up, down, left or right of it.

## Reminders

```quarry-remind
- skill: A side from an angle and a side
  text: 'Parallax is a right triangle: the side across from the tiny angle p is 1 AU, and the long side beside it is the distance d.'
- skill: Common and natural logarithms
  text: 'Magnitudes count factors, not amounts: each step multiplies the brightness by the same number. That is a logarithm at work, and so is the side of the H-R diagram.'
- skill: Light, blackbodies, and spectra
  text: A ball of radius R has a surface of 4π R², and each square meter gives out σ T⁴, so a whole star gives out L = 4π R² σ T⁴. Divide by the same line for the Sun and 4πσ cancels.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: a distance'
  q: Tau Ceti has a parallax of 0.2775 arcsecond. How far away is it, in parsecs and in light-years?
  steps:
  - do: d = [[1|0.2775]] ≈ 3.60 pc.
    because: One over the parallax.
  - do: "3.60 × 3.26 ≈ 11.7 light-years."
    because: Each parsec is 3.26 light-years.
  a: "3.60 parsecs, or 11.7 light-years"
  check: "1 ÷ 3.60 ≈ 0.278 arcsecond, and 11.7 ÷ 3.26 ≈ 3.59 pc."
  id: astronomy/solar-system-and-stars/parallax-magnitudes-and-hr-diagram/ladder/rung-1-a-distance
- title: 'Rung 2: six magnitudes'
  q: One star has apparent magnitude 3.0 and another 9.0. Which looks brighter, and how many times as bright?
  steps:
  - do: The star of magnitude 3.0 looks brighter.
    because: 'The scale runs backward: a smaller number is a brighter star.'
  - do: The gap is 9.0 − 3.0 = 6 magnitudes, which is 5 and 1 more.
    because: Split off a 5, whose factor is exactly 100.
  - do: "100 × 2.512 ≈ 251."
    because: Each single magnitude is a factor of 2.512, and steps on this scale multiply.
  a: The magnitude 3.0 star looks about 250 times as bright
  check: 'The factor for one magnitude, six times over: 2.512^{6} ≈ 251.'
  id: astronomy/solar-system-and-stars/parallax-magnitudes-and-hr-diagram/ladder/rung-2-six-magnitudes
- title: 'Rung 3: equally bright, not equally strong'
  q: Two stars look equally bright. One is 4 parsecs away and gives out exactly as much light as the Sun. The other is 20 parsecs away. What is its luminosity?
  steps:
  - do: The second star is 20 ÷ 4 = 5 times as far away.
    because: Compare distances by dividing.
  - do: Its light is spread over 5² = 25 times the area.
    because: The area of the sphere is 4π d².
  - do: So it must give out 25 times as much light to look the same.
    because: L = 4π d² b with the same b.
  a: "25 times the Sun's luminosity"
  check: "25 times the light over 25 times the area gives the same brightness."
  id: astronomy/solar-system-and-stars/parallax-magnitudes-and-hr-diagram/ladder/rung-3-equally-bright-not-equally-strong
- title: 'Rung 4: a star the size of a planet'
  q: Sirius B, the faint partner of Sirius, has a surface at 25,370 K and a luminosity of only 0.0245 of the Sun's. The Sun's radius is 695,700 km. Find the radius of Sirius B in kilometers.
  steps:
  - do: '[[T|T_{sun}]] = 25,370 ÷ 5,772 ≈ 4.395, and 4.395⁴ ≈ 373.'
    because: Each square meter of Sirius B gives out 373 times as much light as one of the Sun's.
  - do: ([[R|R_{sun}]])² = 0.0245 ÷ 373 ≈ 0.0000657.
    because: Divide the luminosity by the temperature factor.
  - do: '[[R|R_{sun}]] = √{0.0000657} ≈ 0.0081.'
    because: The square root undoes the square.
  - do: "0.0081 × 695,700 ≈ 5,600 km, to two figures."
    because: Turn Suns into kilometers.
  a: About 5,600 km
  check: "0.0081² × 373 ≈ 0.0245. Earth's radius is 6,371 km, so this star is a little smaller than Earth: a white dwarf."
  id: astronomy/solar-system-and-stars/parallax-magnitudes-and-hr-diagram/ladder/rung-4-a-star-the-size-of-a-planet
```

## Flash cards

```quarry-flash
- q: A star's parallax is 0.05 arcsecond. How far away is it?
  a: "20 parsecs, because 1 ÷ 0.05 = 20."
  id: astronomy/solar-system-and-stars/parallax-magnitudes-and-hr-diagram/flash/a-star-s-parallax-is-0-05-arcsecond
- q: Name the classes of stars from hottest to coolest.
  a: O, B, A, F, G, K, M.
  id: astronomy/solar-system-and-stars/parallax-magnitudes-and-hr-diagram/flash/name-the-classes-of-stars-from
- q: What is a star's absolute magnitude?
  a: How bright it would look from 10 parsecs.
  id: astronomy/solar-system-and-stars/parallax-magnitudes-and-hr-diagram/flash/what-is-a-star-s-absolute-magnitude
- q: Where on the H-R diagram are the white dwarfs, and why?
  a: 'At the lower left: they are hot, but so small that they are faint.'
  id: astronomy/solar-system-and-stars/parallax-magnitudes-and-hr-diagram/flash/where-on-the-h-r-diagram-are
```
