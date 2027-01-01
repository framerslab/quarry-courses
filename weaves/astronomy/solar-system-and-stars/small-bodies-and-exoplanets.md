---
id: "1e931b0e-699a-5fbd-a5e8-c5a2d884f717"
slug: small-bodies-and-exoplanets
title: Small bodies and exoplanets
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/solar-system-and-stars/small-bodies-and-exoplanets
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Small bodies and exoplanets

## In plain words

When the planets had formed, a great many smaller pieces were left over. The rocky ones are asteroids. The icy ones, which grow tails when they come near the Sun, are comets. They are the stuff that planets were built from, and much of it has hardly changed since. Other stars have planets too, and a planet that circles another star is an **exoplanet**. It is almost always lost in the glare, so astronomers watch the star instead. If the planet passes in front of it, the star dims a little, and the size of the dip gives the size of the planet. If the planet swings the star to and fro, the star's light shifts a little, and the size of the shift tells how heavy the planet must be at the least.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: 'A transit: 0.09% of the light lost'
    data:
      values:
      - hour: 0
        light: 100
      - hour: 1.2
        light: 100
      - hour: 1.3
        light: 99.91
      - hour: 4.7
        light: 99.91
      - hour: 4.8
        light: 100
      - hour: 6
        light: 100
    mark: line
    encoding:
      x:
        field: hour
        type: quantitative
        title: Time (hours)
      "y":
        field: light
        type: quantitative
        title: Star's light (%)
        scale:
          domain:
          - 99.88
          - 100.02
caption: The star of the worked example, watched for six hours. Its light drops from 100% to 99.91% while the planet crosses.
```

![A transit: 0.09% of the light lost. Star's light (%) by Time (hours). 100 at 0, 100 at 1.2, 99.91 at 1.3, 99.91 at 4.7, 100 at 4.8 and 100 at 6.](./assets/diagrams/small-bodies-and-exoplanets-picture-1.svg)

## Why it works

In visible light an ordinary planet shines only by the starlight it reflects. Seen from another star, in visible light, the Sun would outshine Jupiter about a billion times. The star is the thing you can measure, so both methods look for the planet's mark on the star. A planet in front of a star hides part of a bright disk, and the areas of two disks compare as the squares of their radii. A planet also pulls on its star exactly as hard as the star pulls on it. The star is far heavier, so it moves far less, and the two speeds are in the opposite ratio to the two masses.

## The rule

Size: while the whole planet is in front of the star, and with the star's disk taken as evenly bright, the share of light lost, called the **transit depth**, is [[ΔF|F]] = ([[R_{planet}|R_{star}]])². Mass: M_{planet} v_{planet} = M_{star} v_{star}, where each v is the speed around the balance point the two share. The Doppler shift shows only the part of v_{star} that points toward us or away, so a wobble alone gives the least mass the planet can have.

## How to do it

1. Write the dip as a decimal: 1% is 0.01. Its square root is R_{planet} ÷ R_{star}. Multiply by the radius of the star.
2. Turn the time between dips into years. That is the period P. Then a³ = M_{star} P² gives the distance a in AU, with the star's mass in Suns. The planet's own mass is too small beside the star's to count.
3. For the mass, find the planet's speed. On a circular orbit it is v_{planet} = 2πa ÷ P, with a in meters and P in seconds.
4. Then M_{planet} = M_{star} × v_{star} ÷ v_{planet}, where v_{star} is the height of the star's wobble.
5. With a mass and a radius, work out the density, as you did for Ganymede.

## Worked example

```quarry-example
title: A planet you cannot see
q: A star has 0.80 of the Sun's mass and 0.80 of its radius. Every 12.0 days it dims by 0.09%. The Sun's radius is 109 Earth radii. How many Earth radii is the planet, and how far from its star does it circle?
steps:
- do: R_{planet} ÷ R_{star} = √{0.0009} = 0.03.
  because: "0.09% is 0.0009, and the dip is the square of the ratio of the radii."
- do: R_{planet} = 0.03 × 0.80 × 109 ≈ 2.6 Earth radii.
  because: The star's radius is 0.80 of the Sun's 109 Earth radii.
- do: P = 12.0 ÷ 365.25 ≈ 0.03285 year, so P² ≈ 0.0010794.
  because: The solar-system form of Kepler's third law takes years.
- do: a³ = 0.80 × 0.0010794 ≈ 0.000864, so a ≈ 0.095 AU.
  because: a³ = M_{star} P² with the star's mass in Suns, and 0.095 is the cube root of 0.000864, to two figures.
a: |-
  About 2.6 Earth radii, between Earth and Neptune in size
  About 0.095 AU from its star, a quarter of Mercury's distance from the Sun
check: "2.6 ÷ (0.80 × 109) ≈ 0.0298, and 0.0298² ≈ 0.00089, a dip of 0.09%. For the orbit, 0.0952³ ≈ 0.000863, the same up to rounding."
id: astronomy/solar-system-and-stars/small-bodies-and-exoplanets/example
```

## The trap

Taking the dip itself for the ratio of the radii. A 1% dip does not mean that the planet is 1% as wide as the star. It is 10% as wide, because 0.10² = 0.01.

## Other ways to see it

```quarry-ways
- label: As a coin on a lit screen
  text: Lay a coin on a round, evenly lit screen that is ten times as wide. The coin covers a circle one-tenth as wide as the screen, and so one-hundredth of its area. The light drops by 1%. A planet crossing a star does the same thing.
  visual:
    kind: graph
    params:
      fn: square
      a: 0.01
      h: 0
      k: 0
      xr:
      - 0
      - 20
      yr:
      - 0
      - 4
      points:
      - - 5
        - 0.25
        - "5% as wide"
      - - 10
        - 1
        - "10% as wide"
      - - 15
        - 2.25
        - "15% as wide"
    caption: 'Across: the planet''s width as a percentage of the star''s. Up: the percentage of the light that is lost. Twice as wide means four times as much light lost.'
- label: As two skaters
  text: Two skaters hold hands and turn around each other, one much heavier than the other. The light one flies in a wide circle. The heavy one steps round in a small one. Someone who could see only the heavy skater would know from that small circle that there was a partner, and how long each turn took. A heavier partner would pull the skater round in a wider circle. The star is the heavy skater, and the planet is the light one.
```

## Ways to say and write it

```quarry-forms
words: while the whole planet is in front of an evenly bright star, the share of light lost is the planet's radius over the star's radius, all squared
sentence: The dip gives the planet's size, the wobble gives its least mass, and a planet that shows both gives up its density.
math:
- '[[ΔF|F]] = ([[R_{planet}|R_{star}]])²'
- R_{planet} = R_{star} √{[[ΔF|F]]}
- M_{planet} = M_{star} [[v_{star}|v_{planet}]]
analogy: A moth crossing a porch light is too far away to see, but the flicker tells you how big it is.
```

## Strategy

```quarry-strategy
title: What a star's light can tell you
steps:
- Look for dips that repeat on a steady beat.
- Look for spectral lines that swing to and fro on a steady beat.
- Where you have both, put the mass and the radius together.
flow:
- ask: Does the star dim on a steady beat?
  "yes": Take the radius from the depth of the dip and the period from the time between dips.
  "no": Go on.
- ask: Do its spectral lines swing to and fro?
  "yes": Take the period from the wave and the least mass from its height.
  "no": 'Neither method shows a planet. One may be there all the same: small, far out or on a tilted orbit.'
```

## Going further

```quarry-parts
- title: 'Leftovers: asteroids, comets and where they are kept'
  plain: Asteroids are lumps of rock and metal. Most circle in the main belt between Mars and Jupiter, where Jupiter's pull kept them from gathering into a planet. Comets are lumps of ice and dust, often a few kilometers wide, and they come from two cold stores. The Kuiper Belt is a thick disk of icy bodies beyond Neptune. The Oort Cloud is a huge hollow ball of them around the whole solar system, so far out that nobody has seen it. We infer it from comets that fall in from every direction.
  facts:
  - All the asteroids together have less mass than the Moon.
  - Comets with laps shorter than about 200 years mostly come from the region of the Kuiper Belt. Comets with very long laps come from the Oort Cloud.
  - 'Near the Sun a comet''s ice turns straight into gas. The comet grows a cloud around its solid center and two tails: a straight one of gas and a curved one of dust.'
  - The Oort Cloud may reach out to 100,000 AU, more than a light-year.
  visual:
    kind: value_rows
    params:
      headings:
      - Where
      - Distance (AU)
      rows:
      - - Asteroid belt
        - "2 to 3.5"
      - - Kuiper Belt
        - "30 to 50"
      - - Oort Cloud
        - "2,000 and up"
      focus: []
    caption: Distances from the Sun. Earth is at 1 AU and Neptune at 30 AU.
- title: 'Dwarf planets: round, but not alone'
  plain: 'In 2006 the International Astronomical Union wrote down what counts as a planet of our Sun. It circles the Sun. It is heavy enough for its own gravity to pull it round. And it has cleared the neighborhood of its orbit, which means that nothing else there comes near it in mass. A body that passes the first two tests, fails the third and is not a moon is a **dwarf planet**. Pluto fails the third: it shares its region with thousands of other icy bodies.'
  facts:
  - 'Five are recognized: Ceres in the asteroid belt, and Pluto, Haumea, Makemake and Eris out beyond Neptune.'
  - Eris is a little smaller than Pluto and a little heavier. Finding it is what forced the question.
  visual:
    kind: note
    params:
      lines:
      - 'Circles the Sun: yes'
      - 'Pulled round: yes'
      - 'Orbit cleared: no'
      - 'Pluto: a dwarf planet'
    caption: The three tests, put to Pluto.
- title: 'The wobble: weighing a planet by its star'
  plain: As the star swings toward us, the lines in its spectrum shift a little to the blue, and as it swings away they shift to the red. That is the Doppler shift. Plot the star's speed along our line of sight against time, plus for away and minus for toward, and you get a wave around its average. From crest to crest is one lap of the planet. If the orbit is a circle and we see it edge on, the height of the wave is the star's full speed around the balance point, and that speed gives the planet's mass.
  facts:
  - Jupiter swings the Sun at 12.5 meters per second, about as fast as a racing cyclist.
  - 'Earth swings the Sun at 0.09 meters per second: 9 centimeters each second.'
  - If we see the orbit at a slant, part of the motion is hidden from us and the planet looks lighter than it is.
  visual:
    kind: explorer
    name: sinusoid
    params:
      a: 2
      b: 1
      c: 0
      d: 0
    caption: The star's speed away from us (up) and toward us (down), lap after lap. A heavier planet makes a taller wave. A planet with a shorter lap makes crests that come closer together.
- title: What has been found
  plain: 'By the end of 2026 more than 6,400 exoplanets had been confirmed, about three in four of them by transits and most of the rest by wobbles. Many are like nothing near the Sun. A hot Jupiter is a gas giant that circles its star in a few days. A super-Earth or a mini-Neptune is a planet between Earth and Neptune in size, and those are common. The first surveys turned up many hot Jupiters because they are easy to find: a big planet makes a deep dip, and one close to its star crosses it often and makes a tall wave. They are in fact rare.'
  facts:
  - Hot Jupiters most likely formed beyond the frost line and moved inward later, drawn by the gas of the disk or by other planets. How it happened is an open question.
  - A transit needs luck. For a planet as far out as Earth, only about 1 line of sight in 215 shows it crossing a star like the Sun.
  - 'A few planets far from their stars have been photographed directly. Others gave themselves away by lensing: their star''s gravity made a star behind it look brighter for a while, and the planet''s own gravity added a short extra blip.'
  visual:
    kind: vega_lite
    params:
      spec:
        title: Confirmed exoplanets by method
        data:
          values:
          - method: Transit
            "n": 4803
          - method: Wobble
            "n": 1207
          - method: Lensing
            "n": 296
          - method: Photo
            "n": 99
          - method: Other
            "n": 83
        mark: bar
        encoding:
          x:
            field: method
            type: nominal
            sort: null
            title: How each was found
          "y":
            field: "n"
            type: quantitative
            title: Planets
    caption: 'NASA''s list in December 2026: 6,488 planets, 4,803 of them found by transits and 1,207 by wobbles.'
```

## Common mistakes

```quarry-counter
- wrong: A comet's tail streams out behind it, like smoke behind a train.
  why: There is no air in space to drag the tail back. Sunlight and the stream of particles from the Sun push the gas and dust away from the Sun.
  right: The gas tail points straight away from the Sun, and the dust tail bends back from it a little. On the way out, the comet travels with its gas tail in front.
- wrong: A wobble of the star gives the planet's exact mass.
  why: Only motion toward us or away shifts the light. An orbit seen at a slant hides part of the motion.
  right: A wobble alone gives the least mass. A transit as well shows that the orbit is nearly edge on, and then the least mass is very close to the true one.
```

## Tips

- Square to go from size to dip. Take the square root to go from dip to size.
- Both methods favor big planets close to their stars. Keep that in mind when you read any count of exoplanets.

## Reminders

```quarry-remind
- skill: Spectral lines and the Doppler shift
  text: 'The Doppler shift is [[Δλ|λ]] = [[v|c]]: lines move to longer wavelengths when the source moves away and to shorter ones when it comes closer.'
- skill: A sinusoidal function is a repeating wave
  text: For a circular orbit, the star's speed along our line of sight is a sine wave, and one period of the wave is one lap of the planet.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: from size to dip'
  q: A planet's radius is one-twentieth of its star's. By what percentage does the star dim while the planet crosses it?
  steps:
  - do: ([[1|20]])² = [[1|400]].
    because: The light lost is the ratio of the areas, which is the square of the ratio of the radii.
  - do: '[[1|400]] = 0.0025 = 0.25%.'
    because: Multiply a decimal by 100 to get a percentage.
  a: "0.25%"
  check: √{0.0025} = 0.05, which is one-twentieth.
  id: astronomy/solar-system-and-stars/small-bodies-and-exoplanets/ladder/rung-1-from-size-to-dip
- title: 'Rung 2: a small star helps'
  q: Seen from far away, Earth would dim the Sun by 0.0084%. How deep would the dip be if Earth crossed a star one-quarter as wide as the Sun?
  steps:
  - do: R_{planet} ÷ R_{star} becomes 4 times as large.
    because: The planet is the same, and the star's radius is divided by 4.
  - do: The dip becomes 4² = 16 times as deep.
    because: The dip goes with the square of the ratio.
  - do: "16 × 0.0084% ≈ 0.13%."
    because: "0.134 rounds to 0.13."
  a: About 0.13%
  check: The Sun is 109 Earths wide, so this star is 109 ÷ 4 = 27.25 Earths wide, and (1 ÷ 27.25)² ≈ 0.001347, which is 0.13% to two figures. Small planets are far less trouble to find in front of small stars.
  id: astronomy/solar-system-and-stars/small-bodies-and-exoplanets/ladder/rung-2-a-small-star-helps
- title: 'Rung 3: how hard does Jupiter swing the Sun?'
  q: Jupiter has 318 Earth masses and moves at 13,100 meters per second. The Sun has 333,000 Earth masses. How fast does Jupiter make the Sun move?
  steps:
  - do: v_{Sun} = 13,100 × [[318|333,000]].
    because: M_{planet} v_{planet} = M_{star} v_{star}, so the star's speed is the planet's speed times the ratio of the masses.
  - do: "318 ÷ 333,000 ≈ 0.000955, and 13,100 × 0.000955 ≈ 12.5 m/s."
    because: The Sun is about 1,050 times as heavy as Jupiter, so it moves about 1,050 times as slowly.
  a: "12.5 m/s"
  check: "333,000 × 12.5 ≈ 4.16 million, and 318 × 13,100 ≈ 4.17 million: the two sides balance."
  id: astronomy/solar-system-and-stars/small-bodies-and-exoplanets/ladder/rung-3-how-hard-does-jupiter-swing-the-sun
- title: 'Rung 4: weigh it, then open it'
  q: The star of the worked example, with 0.80 of the Sun's mass (266,000 Earth masses), is also seen to swing at 2.6 m/s. Its planet moves at 86,300 m/s and has 2.6 Earth radii. Find the planet's mass and its density. Earth's density is 5.51 g/cm³.
  steps:
  - do: M_{planet} = 266,000 × [[2.6|86,300]] ≈ 8.0 Earth masses.
    because: The masses are in the opposite ratio to the speeds.
  - do: This is very nearly the true mass, not only the least one.
    because: The planet crosses its star, so we see its orbit nearly edge on, and hardly any of the motion is hidden.
  - do: 'Volume: 2.6³ ≈ 17.6 times Earth''s. Density: [[8.0|17.6]] × 5.51 ≈ 2.5 g/cm³.'
    because: Volume goes with the cube of the radius.
  a: |-
    About 8.0 Earth masses
    About 2.5 g/cm³
  check: "2.5 ÷ 5.51 × 17.6 ≈ 8.0. The planet is less dense than rock, so it must carry a thick layer of something lighter, such as water or gas."
  id: astronomy/solar-system-and-stars/small-bodies-and-exoplanets/ladder/rung-4-weigh-it-then-open-it
```

## Flash cards

```quarry-flash
- q: A star dims by 1% when a planet crosses it. How wide is the planet compared with the star?
  a: One-tenth as wide, because 0.10² = 0.01.
  id: astronomy/solar-system-and-stars/small-bodies-and-exoplanets/flash/a-star-dims-by-1-when
- q: What can you read from a star's wobble?
  a: The planet's period and the least mass it can have.
  id: astronomy/solar-system-and-stars/small-bodies-and-exoplanets/flash/what-can-you-read-from-a
- q: 'Kuiper Belt and Oort Cloud: what shape is each?'
  a: The Kuiper Belt is a thick disk beyond Neptune. The Oort Cloud is a hollow ball around the whole solar system.
  id: astronomy/solar-system-and-stars/small-bodies-and-exoplanets/flash/kuiper-belt-and-oort-cloud-what
- q: Which test of a planet does Pluto fail?
  a: 'The third: it has not cleared the neighborhood of its orbit. Thousands of other icy bodies share it.'
  id: astronomy/solar-system-and-stars/small-bodies-and-exoplanets/flash/which-test-of-a-planet-does
```
