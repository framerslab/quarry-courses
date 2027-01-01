---
id: f73c89d5-51be-5501-bcc6-406a77687f33
slug: solar-system-formation-and-planets
title: Solar nebula and planets
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/solar-system-and-stars/solar-system-formation-and-planets
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Solar nebula and planets

## In plain words

The Sun and its planets were made together, about 4.6 billion years ago, from one cloud of gas and dust. This cloud was the **solar nebula**. Gravity pulled it inward. As it shrank it spun faster, as a skater does when she pulls in her arms, and it flattened into a disk with the young Sun at the center. Close to the Sun the disk was too hot for ice, so only rock and metal stayed solid, and small dense planets grew from them. Farther out, water froze. With more solid material to build with, bigger bodies grew, and the biggest pulled in gas as well. That is why Earth is a ball of rock and metal while Jupiter is a giant made mostly of hydrogen and helium.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Average density (g/cm³)
    data:
      values:
      - planet: Mercury
        rho: 5.43
      - planet: Venus
        rho: 5.24
      - planet: Earth
        rho: 5.51
      - planet: Mars
        rho: 3.93
      - planet: Jupiter
        rho: 1.33
      - planet: Saturn
        rho: 0.69
    layer:
    - mark: bar
      encoding:
        x:
          field: planet
          type: nominal
          sort: null
          title: Planet
        "y":
          field: rho
          type: quantitative
          title: Density (g/cm³)
    - mark:
        type: rule
        strokeDash:
        - 4
        - 3
      data:
        values:
        - rho: 1
      encoding:
        "y":
          field: rho
          type: quantitative
caption: The dashed line is water, 1 g/cm³. The four rocky planets stand far above it. Jupiter is near it, and Saturn is below it.
```

![Average density (g/cm³). Density (g/cm³) by Planet. Mercury 5.43, Venus 5.24, Earth 5.51, Mars 3.93, Jupiter 1.33 and Saturn 0.69. A dashed line at 1.](./assets/diagrams/solar-system-formation-and-planets-picture-1.svg)

## Why it works

The distance beyond which the disk was cold enough for water to stay frozen is the **frost line**. In our solar system it is thought to have lain near 2.7 AU, where 1 AU is Earth's distance from the Sun. Inside the line a growing planet could sweep up only the small share of rock and metal. Outside it there was ice as well. In the leading account, bodies out there reached about ten times Earth's mass before the gas was gone, and that gave them gravity enough to hold on to hydrogen and helium, which made up nearly all of the disk.

## The rule

A planet's average density, written with the Greek letter ρ (rho), is its mass divided by its volume: ρ = [[M|V]], with V = [[4|3]] π R³ for a ball of radius R. The four rocky planets, inside the frost line, run from 3.9 to 5.5 g/cm³. The four giants, outside it, run from 0.7 to 1.6 g/cm³.

## How to do it

1. Write the planet's mass M in kilograms and its radius R in meters.
2. Find the volume, V = [[4|3]] π R³, and divide: ρ = [[M|V]].
3. Divide by 1,000 to turn kilograms per cubic meter into grams per cubic centimeter.
4. Compare with what you know: ice about 1.0, rock about 3.3, iron 7.9 g/cm³. A rocky planet well above 3.3 has metal inside. In a planet as large as Earth the weight above also squeezes the rock denser, so not all of the extra is metal.
5. Below 3.3, look at the mass too. Among the round bodies of our solar system, one much lighter than Earth is then most likely ice and rock together, and one many times as heavy as Earth is a giant, wrapped in deep hydrogen and helium.

## Table

```quarry-table
head:
- Planet
- Distance from the Sun (AU)
- Average diameter (Earth = 1)
- Mass (Earth = 1)
- Density (g/cm³)
rows:
- - Mercury
  - "0.39"
  - "0.383"
  - "0.055"
  - "5.43"
- - Venus
  - "0.72"
  - "0.950"
  - "0.815"
  - "5.24"
- - Earth
  - "1"
  - "1"
  - "1"
  - "5.51"
- - Mars
  - "1.52"
  - "0.532"
  - "0.107"
  - "3.93"
- - Jupiter
  - "5.20"
  - "10.97"
  - "318"
  - "1.33"
- - Saturn
  - "9.54"
  - "9.14"
  - "95.2"
  - "0.69"
- - Uranus
  - "19.2"
  - "3.98"
  - "14.5"
  - "1.27"
- - Neptune
  - "30.1"
  - "3.86"
  - "17.1"
  - "1.64"
```

## Worked example

```quarry-example
title: What is Ganymede made of?
q: Jupiter's moon Ganymede has mass 1.482 × 10²³ kg and radius 2.631 × 10⁶ m. Find its average density. If it were made only of rock (3.3 g/cm³) and ice (1.0 g/cm³), what share of its volume would be rock?
steps:
- do: V = [[4|3]] π (2.631 × 10⁶ m)³ ≈ 7.63 × 10¹⁹ m³.
  because: The volume of a ball goes with the cube of its radius.
- do: ρ = [[1.482 × 10²³ kg|7.63 × 10¹⁹ m³]] ≈ 1,940 kg/m³ = 1.94 g/cm³.
  because: "1,000 kg/m³ is the same density as 1 g/cm³."
- do: Call the rock's share of the volume x. Then 3.3x + 1.0(1 − x) = 1.94.
  because: Each cubic centimeter holds x of rock and 1 − x of ice, and together they weigh in at 1.94 grams.
- do: "2.3x = 0.94, so x ≈ 0.41."
  because: "3.3x − 1.0x = 2.3x, and 1.94 − 1.0 = 0.94."
a: "1.94 g/cm³\nAbout 41% rock and 59% ice by volume"
check: "0.41 × 3.3 + 0.59 × 1.0 ≈ 1.35 + 0.59 = 1.94 g/cm³. Against Earth, Ganymede has 0.0248 of the mass and ([[2,631|6,371]])³ ≈ 0.0704 of the volume, and [[0.0248|0.0704]] × 5.51 ≈ 1.94 g/cm³. A body with that much ice took shape where water was frozen, outside the frost line."
id: astronomy/solar-system-and-stars/solar-system-formation-and-planets/example
```

## The trap

Reading a large mass as a high density. Saturn has 95 times Earth's mass, yet its density is 0.69 g/cm³, less than water's, because that mass fills about 760 times Earth's volume. Always divide by the volume.

## Other ways to see it

```quarry-ways
- label: As a picture
  text: 'Follow one cloud down the drawing. It becomes a spinning disk, and the disk has two kinds of place in it: a hot inside, where only rock and metal are solid, and a cold outside, where ice is solid too. Each place builds its own kind of planet.'
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          A[Cloud of gas] --> B[Spinning disk]
          B -->|hot inside| C[Rock and metal]
          B -->|cold outside| D[Rock, metal, ice]
          C --> E[4 rocky planets]
          D --> F[4 giant planets]
    caption: 'One cloud, one disk, two kinds of planet: rocky ones from the hot inside, giants from the cold outside.'
- label: With numbers
  text: 'Take 1,000 kilograms of the gas the Sun is made of. About 980 kilograms is hydrogen and helium, which stays gas everywhere in the disk. About 5 kilograms can make rock and metal. About 15 kilograms can freeze as ices: water first, then ammonia and methane farther out, where it is colder. Where all of that is solid there are 20 kilograms to build with, four times as much as the 5 kilograms close to the Sun.'
- label: By the skater's rule
  text: While gravity pulls a piece of gas straight toward the center, its distance times its sideways speed stays the same. Halve the distance and the speed doubles. That spin held the gas up from the sides. From above and below it went on falling in, and there the streams ran into each other and lost their up and down motion. So the cloud settled into a flat disk. The planets grew inside it, and today all eight circle the Sun the same way round, in orbits tilted by about 7° from Earth's at the most.
```

## Ways to say and write it

```quarry-forms
words: density is mass divided by volume, and the volume of a ball is four thirds of pi times the radius cubed
sentence: Mass and radius together give a planet's density, and the density is a strong clue to what the planet is made of and where it grew.
math:
- ρ = [[M|V]]
- V = [[4|3]] π R³
analogy: Pick up two wrapped boxes of the same size and you know which one holds books and which one holds pillows.
```

## Strategy

```quarry-strategy
title: Reading a large round body of our solar system
steps:
- Work out the density from the mass and the radius.
- Compare it with rock, 3.3 g/cm³.
- If it is lower than rock, compare the mass with Earth's.
flow:
- ask: Is the density above about 3.3 g/cm³?
  "yes": 'Rock with metal inside: a rocky planet or a rocky moon.'
  "no": Go on.
- ask: Is the mass many times Earth's?
  "yes": A giant, with a deep layer of hydrogen and helium.
  "no": Most likely a small body of ice mixed with rock.
```

## Going further

```quarry-parts
- title: 'Layers: the heavy material sinks'
  plain: 'A young planet was hot enough to melt, from the crashes that built it and from the radioactive atoms inside it. In a molten ball, iron sinks and lighter rock floats, as cream rises in milk. The result is layers: a core of iron, a thick mantle of rock around it, and a thin crust of lighter rock on top. A small body then cools faster than a large one, because it has more surface for each kilogram inside.'
  facts:
  - Earth's iron core reaches about 3,480 km from the center, a little over half of the 6,371 km to the surface.
  - The Moon and Mercury are small and lost their heat fast, and their volcanoes died out long ago. Earth is large enough to be hot inside today, and that heat drives its volcanoes and its moving plates.
  visual:
    kind: labeled_schematic
    params:
      template: earth_layers
      callouts:
      - x: 146
        "y": 100
        label: Inner core
      - x: 176
        "y": 96
        label: Outer core
      - x: 116
        "y": 68
        label: Mantle
      - x: 192
        "y": 54
        label: Crust
    caption: Earth cut open. Iron fills the core, rock makes the mantle, and the crust is drawn much thicker than it is.
- title: 'Craters: the age of a surface'
  plain: Rocks from space have struck every solid surface since the planets formed. Lava, ice, wind and water rub the marks out. So a crowded surface is an old one, and a surface with few craters was made new more recently. On one planet or moon, count the craters of one size on equal areas, and you can put its surfaces in order of age. This works until a surface is so full that each new crater wipes out an old one.
  facts:
  - The Moon's bright highlands are packed with craters. Its dark plains are lava that flooded the lowlands later, and they have far fewer.
  - Venus and Earth have few craters, because volcanoes and other forces have renewed most of the surface.
  - Craters date the surface, not the whole planet.
  visual:
    kind: fntable
    params:
      in: Plain
      out: Craters per 1,000 km²
      x:
      - A
      - B
      "y":
      - 3
      - 1
      eval:
      - A
    caption: Two plains on one moon, hit equally often and worn equally little. Plain A is more crowded than plain B, so its surface is older.
  example:
    title: Which plain is older?
    q: On one moon, plain A covers 20,000 km² and has 60 craters wider than 1 km. Plain B covers 50,000 km² and has 50. Which surface is older?
    steps:
    - do: 'Plain A: 60 ÷ 20 = 3 craters for every 1,000 km².'
      because: "20,000 km² is 20 lots of 1,000 km². The areas differ, so compare equal pieces."
    - do: 'Plain B: 50 ÷ 50 = 1 crater for every 1,000 km².'
      because: "50,000 km² is 50 lots of 1,000 km²."
    a: Plain A
    check: "3 is more than 1, so A has been collecting craters for longer. How many times as old it is, the counts do not tell: far more rocks were falling when the solar system was young."
    id: astronomy/solar-system-and-stars/solar-system-formation-and-planets/parts/craters-the-age-of-a-surface/example
- title: 'Air: why Venus is an oven and Mars a freezer'
  plain: Sunlight warms the ground, and warm ground gives off infrared light, which you feel as heat near a stove. Some gases, such as carbon dioxide and water vapor, let sunlight in but absorb much of the infrared on its way out. The surface warms until as much energy leaves as arrives. That extra warmth is called the **greenhouse effect**. Venus lies under a crushing blanket of carbon dioxide. Mars has carbon dioxide too, but so little air that it holds almost no heat.
  facts:
  - 'Venus: 92 bar of air, almost all carbon dioxide. The surface is at 737 K, about 510 K warmer than it would be with no greenhouse effect.'
  - 'Earth: 1 bar. The surface averages 288 K, about 34 K warmer.'
  - 'Mars: 0.006 bar. The surface averages about 214 K, only about 4 K warmer.'
  - In a runaway greenhouse, warming puts more water vapor into the air and the vapor brings more warming, until the oceans are gone. Venus may have lost its water that way.
  - Mars is light, so its gravity holds air weakly, and it lost its magnetic field long ago. Since then most of its early air has escaped to space, much of it stripped off by the stream of particles from the Sun.
  visual:
    kind: value_rows
    params:
      headings:
      - Planet
      - Pressure
      - Surface
      rows:
      - - Venus
        - "92 bar"
        - "737 K"
      - - Earth
        - "1 bar"
        - "288 K"
      - - Mars
        - "0.006 bar"
        - "214 K"
      focus:
      - 1
    caption: Air pressure and average surface temperature. One bar is about the pressure of the air at sea level on Earth.
- title: 'Giant moons: heat with little sunshine'
  plain: Jupiter and Saturn have moons as large as small planets, and some are active inside although sunlight there is weak. Io circles close to Jupiter on a slightly oval path, kept oval by the pulls of its neighbor moons. Jupiter's grip on it tightens and loosens on every lap, so the whole moon flexes, and the rubbing inside makes heat, as a paper clip warms when you bend it back and forth. This is **tidal heating**.
  facts:
  - Io is the most volcanic world known.
  - Europa very probably has an ocean of liquid water under its shell of ice.
  - Enceladus, a small moon of Saturn, sprays water from an ocean inside it out into space.
  - Titan, Saturn's largest moon, has thick air made mostly of nitrogen, and rivers and lakes of liquid methane and ethane.
  - Ganymede, the largest moon of all, is wider than the planet Mercury.
  visual:
    kind: value_rows
    params:
      headings:
      - Moon
      - Known for
      rows:
      - - Io
        - volcanoes
      - - Europa
        - hidden ocean
      - - Enceladus
        - water jets
      - - Titan
        - thick air
      focus:
      - 1
      - 2
      - 3
    caption: Io and Europa circle Jupiter; Enceladus and Titan circle Saturn. The marked rows are the moons that tidal heating keeps active.
```

## Common mistakes

```quarry-counter
- wrong: Venus is hotter than Earth because it is closer to the Sun.
  why: Its clouds throw most of the sunlight back, so on average a square meter of Venus takes in less than a square meter of Earth does.
  right: Venus is hot because 92 bar of carbon dioxide slows the heat on its way out.
- wrong: Under Jupiter's clouds there is a solid surface you could stand on.
  why: The hydrogen is squeezed harder and harder with depth until it behaves as a liquid. There is no edge between the two.
  right: Jupiter has no surface to land on. Its heavier material is gathered toward the center.
```

## Tips

- Compare every density with water, 1 g/cm³. Saturn is the only planet of our Sun below it.
- The frost line falls between Mars and Jupiter: four rocky planets inside, four giants outside.

## Reminders

```quarry-remind
- skill: Volume of pyramids, cones, and spheres
  text: A ball of radius R has volume V = [[4|3]] π R³. Twice the radius means 2³ = 8 times the volume.
- skill: Orbital speed and escape speed
  text: A moon's distance and period give the mass of its planet, by Newton's form of Kepler's third law. That is where the M in ρ = [[M|V]] comes from.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: sort two worlds'
  q: World A has density 3.93 g/cm³ and circles the Sun at 1.52 AU. World B has density 0.69 g/cm³ and circles at 9.54 AU. Which one is rocky, and on which side of the frost line, 2.7 AU, is each?
  steps:
  - do: A is denser than rock, 3.3 g/cm³, so it is rock with some metal. B is lighter than water, so it must be mostly hydrogen and helium.
    because: Density shows what fills a planet.
  - do: "1.52 is less than 2.7, and 9.54 is more than 2.7."
    because: Inside the frost line only rock and metal were solid; outside it there was ice as well.
  a: |-
    A is rocky and lies inside the frost line
    B is a giant and lies outside it
  check: 'Look them up in the table: A is Mars and B is Saturn.'
  id: astronomy/solar-system-and-stars/solar-system-formation-and-planets/ladder/rung-1-sort-two-worlds
- title: 'Rung 2: a density from Earth ratios'
  q: Uranus has 14.5 times Earth's mass and an average radius 3.98 times Earth's. Earth's density is 5.51 g/cm³. Find the density of Uranus.
  steps:
  - do: 'Volume: 3.98³ ≈ 63.0 times Earth''s.'
    because: Volume goes with the cube of the radius, and [[4|3]] π cancels when you compare two balls.
  - do: 'Density: 14.5 ÷ 63.0 ≈ 0.230 times Earth''s.'
    because: Density is mass divided by volume, so its ratio is the ratio of the masses divided by the ratio of the volumes.
  - do: "0.230 × 5.51 ≈ 1.27 g/cm³."
    because: Multiply Earth's density by the ratio.
  a: "1.27 g/cm³"
  check: 'Work backward: 1.27 ÷ 5.51 × 63.0 ≈ 14.5 Earth masses.'
  id: astronomy/solar-system-and-stars/solar-system-formation-and-planets/ladder/rung-2-a-density-from-earth-ratios
- title: 'Rung 3: spin-up'
  q: Early on, a ring of gas in the cloud falls in to one-fifth of its radius. Nothing outside it slows its turning, so the skater's rule holds. How many times as fast does it move, and how many times as often does it go round?
  steps:
  - do: 'Speed: 5 times as fast.'
    because: Distance times sideways speed stays the same, so one-fifth of the distance needs five times the speed.
  - do: One lap is one-fifth as long.
    because: The length of a circle is 2πr.
  - do: 'Time for a lap: [[1|5]] ÷ 5 = [[1|25]] of what it was.'
    because: Time is length divided by speed.
  a: "5 times as fast\n25 times as often"
  check: 'Laps per year go with speed divided by radius: 5 ÷ [[1|5]] = 25.'
  id: astronomy/solar-system-and-stars/solar-system-formation-and-planets/ladder/rung-3-spin-up
- title: 'Rung 4: which planet drinks in more sunlight?'
  q: Venus is 0.723 as far from the Sun as Earth is. Its bright clouds throw back 77% of the sunlight that falls on the planet. Earth throws back 29%. Averaged over the whole planet, how does the sunlight that a square meter of Venus takes in compare with that of a square meter of Earth?
  steps:
  - do: 'Sunlight arriving at Venus: 1 ÷ 0.723² ≈ 1.91 times Earth''s.'
    because: Light spreads out as the square of the distance.
  - do: 'Taken in at Venus: 0.23 × 1.91 ≈ 0.44. At Earth: 0.71 × 1 = 0.71.'
    because: 'What is not thrown back is taken in: 1 − 0.77 = 0.23 and 1 − 0.29 = 0.71.'
  - do: "0.44 ÷ 0.71 ≈ 0.62."
    because: Divide to compare the two.
  a: A square meter of Venus takes in only about 62% as much as one of Earth
  check: "0.62 × 0.71 ≈ 0.44. So the 737 K surface of Venus is the work of its air, not of its nearness to the Sun."
  id: astronomy/solar-system-and-stars/solar-system-formation-and-planets/ladder/rung-4-which-planet-drinks-in-more-sunlight
```

## Flash cards

```quarry-flash
- q: Why do all eight planets circle the Sun the same way round, in nearly one plane?
  a: They grew in one flat, spinning disk.
  id: astronomy/solar-system-and-stars/solar-system-formation-and-planets/flash/why-do-all-eight-planets-circle
- q: What was solid inside the frost line, and what outside it?
  a: 'Inside: rock and metal. Outside: ice as well.'
  id: astronomy/solar-system-and-stars/solar-system-formation-and-planets/flash/what-was-solid-inside-the-frost
- q: What does a surface crowded with craters tell you?
  a: 'It is old: little has rubbed the craters out.'
  id: astronomy/solar-system-and-stars/solar-system-formation-and-planets/flash/what-does-a-surface-crowded-with
- q: What keeps the inside of Io hot?
  a: 'Tidal heating: Jupiter''s changing pull flexes the moon on every lap.'
  id: astronomy/solar-system-and-stars/solar-system-formation-and-planets/flash/what-keeps-the-inside-of-io
```
