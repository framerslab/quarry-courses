---
id: d28f99a8-aca1-5f81-a266-c0b3b4fbdb1b
slug: astrobiology-habitable-zones-seti
title: Astrobiology and habitable zones
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/galaxies-and-cosmology/astrobiology-habitable-zones-seti
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Astrobiology and habitable zones

## In plain words

Nobody has found life beyond Earth, so the search starts from what life here needs: liquid water, a few common elements such as carbon, and a source of energy. **Astrobiology** looks for places that have all three, and for signs that something lives there. A campfire gives the first step. Sit too close and you roast, too far and you freeze, and in between there is a comfortable ring. The ring around a star where a planet with the right air could keep liquid water on its surface is the **habitable zone**. It is a first sieve, not a promise. Some icy moons far outside it hide oceans that are kept liquid from within.

## Picture

```quarry-visual
kind: number_line
params:
  lo: 0.95
  hi: 1.7
  lo_closed: true
  hi_closed: true
  marks:
  - - 0.72
    - Venus
  - - 1
    - Earth
  - - 1.52
    - Mars
caption: The Sun's habitable zone, from roughly 0.95 to 1.7 AU. Venus is too close. Mars is inside the zone and is frozen all the same.
```

![A number line with the interval \[0.95, 1.7\] marked, and a tick at 0.72, 1 and 1.52.](./assets/diagrams/astrobiology-habitable-zones-seti-picture-1.svg)

## Why it works

Starlight thins out with the square of the distance. A star with a quarter of the Sun's light therefore warms a planet as the Sun warms Earth from half as far away. Water matters because it stays liquid over a wide range and dissolves what living chemistry needs. Life on Earth also stretches the idea of a fit place. **Extremophiles** are living things that thrive where most others would die: in near-boiling springs, in acid, in strong salt, and deep in rock with no sunlight at all. So a dark ocean under ice is worth a look.

## The rule

A planet gets as much light as Earth does at the distance d = √{[[L|L_{sun}]]} AU from a star of luminosity L. The habitable zone scales the same way. For the Sun it runs from roughly 0.95 to 1.7 AU, and for another star each edge is multiplied by √{[[L|L_{sun}]]}. That is a good estimate for stars much like the Sun. The redder light of a small cool star warms a planet a little more, so its zone lies somewhat farther out than the rule says. The **Drake equation** for the number N of civilizations in the Milky Way whose signals we could pick up is N = R_{*} f_{p} n_{e} f_{l} f_{i} f_{c} T. Its last factor is often written L.

## How to do it

1. Take the square root of the star's luminosity in Suns. Multiply 0.95 and 1.7 AU by it to get the edges of the zone.
2. For the light a planet gets, compared with Earth, divide the luminosity in Suns by the square of the distance in AU.
3. Being in the zone is only the first question. Ask next about air, water and flares from the star.
4. For the Drake equation, multiply the factors we can measure or estimate first, then the guesses, then the time. Say which are guesses.

## Table

```quarry-table
head:
- Factor
- What it stands for
- How well we know it
rows:
- - R_{*}
  - stars born in the Milky Way each year
  - 'measured: a few'
- - f_{p}
  - share of stars with planets
  - 'measured: most of them'
- - n_{e}
  - rocky planets in the zone, for each such star
  - 'roughly: some tenths, for stars like the Sun'
- - f_{l}
  - share of those where life starts
  - unknown
- - f_{i}
  - share of those where intelligence appears
  - unknown
- - f_{c}
  - share of those that send signals
  - unknown
- - T
  - years for which signals go out
  - unknown
```

## Worked example

```quarry-example
id: astronomy/galaxies-and-cosmology/astrobiology-habitable-zones-seti/example
title: Is this planet in the zone?
q: A star gives out 0.36 times the light of the Sun. A planet orbits it at 0.75 AU. Is the planet in the habitable zone, and how does its light compare with Earth's?
steps:
- do: √{0.36} = 0.60.
  because: Distances with equal light go with the square root of the luminosity.
- do: The zone runs from 0.60 × 0.95 = 0.57 AU to 0.60 × 1.7 = 1.02 AU, and 0.75 AU is inside it.
  because: Both edges of the Sun's zone shrink by the same factor.
- do: '[[0.36|0.75²]] = [[0.36|0.5625]] = 0.64.'
  because: The light a planet gets is the luminosity divided by the square of the distance.
a: Yes, it is in the zone, and it gets 64 percent of the light that Earth gets. Whether it has air or water is another question.
check: 'The edges get the same light as the Sun''s. Inner: [[0.36|0.57²]] ≈ 1.11 and [[1|0.95²]] ≈ 1.11. Outer: [[0.36|1.02²]] ≈ 0.35 and [[1|1.7²]] ≈ 0.35. And 0.64 × 0.75² = 0.36.'
```

## The trap

Taking a planet in the habitable zone for a planet with water or life. Mars, at 1.52 AU, is inside the Sun's zone by the numbers here, and it is dry and frozen. Distance fixes the light. Air, size, water and history decide the rest.

## Other ways to see it

```quarry-ways
- label: Close to home
  text: Mars has old river valleys and lake beds, so it was once wetter, with thicker air. Today its air is too thin for liquid water to last on the surface. Jupiter's moon Europa very likely has a salty ocean under its ice, and Saturn's moon Enceladus sprays its ocean into space, where a spacecraft has tasted salt and carbon compounds. Tides from the giant planets flex both moons and keep them warm inside. Titan, another moon of Saturn, has lakes too, but of liquid methane and ethane.
  visual:
    kind: value_rows
    params:
      headings:
      - World
      - Liquid
      rows:
      - - Mars
        - Water long ago
      - - Europa
        - Ocean under ice
      - - Enceladus
        - Ocean, spraying
      - - Titan
        - Methane lakes
      focus:
      - 2
      - 3
    caption: Four worlds to search. The two marked moons have oceans of water under ice.
- label: By reading air from far away
  text: When a planet crosses its star, a little starlight passes through the planet's air, and each gas takes out its own wavelengths. A gas or a pattern that living things make and that rocks alone hardly could is a **biosignature**. The best known is oxygen together with methane. They destroy each other, so if both stay in the air, something must keep making them. One gas alone is weak evidence, since sunlight and volcanoes can fool us. So far no planet but Earth has passed that test.
- label: By counting who might be calling
  text: In 1961 Frank Drake wrote the number of civilizations we could hear as a string of factors, from the birth of stars to how long signals last. **SETI**, the search for extraterrestrial intelligence, listens for radio tones narrower than any that nature is known to make, and looks for very short flashes of laser light. It has found none so far. The Milky Way is old and has billions of planets, so where is everybody? That question is the **Fermi paradox**. Civilizations may be rare, short-lived, quiet or far apart, and we have searched only a little.
```

## Common mistakes

```quarry-counter
- wrong: The Drake equation proves that there are other civilizations.
  why: Four of its seven factors are unknown, some of them by many powers of ten.
  right: It sorts out what we would need to know. It gives an answer only as good as the guesses.
- wrong: Life can exist only in the habitable zone.
  why: The zone is about liquid water on a surface that starlight warms. Tides can warm water under ice, far from any star.
  right: Europa and Enceladus lie far outside the zone and are among the best places to look.
```

## Tips

- Same light as Earth: distance in AU is the square root of luminosity in Suns. A star of 4 Suns puts it at 2 AU.
- A biosignature points to life. A technosignature, such as a radio tone, points to technology.
- Hot, massive stars are poor places to look. They burn out within millions of years.

## Reminders

```quarry-remind
- skill: Small bodies and exoplanets
  text: A transit is a planet crossing its star. The dip in the light gives the planet's size compared with its star's, and the light that passes through its air tells what the air is made of.
- skill: Solar nebula and planets
  text: 'Tidal heating: the changing pull of a giant planet flexes a moon on a stretched orbit, and the flexing warms it inside.'
```

## Practice ladder

```quarry-ladder
- id: astronomy/galaxies-and-cosmology/astrobiology-habitable-zones-seti/ladder/rung-1-close-to-a-small-star
  title: 'Rung 1: close to a small star'
  q: A red dwarf has 0.0025 times the Sun's light and 0.12 times its mass. At what distance does a planet get as much light as Earth? How long is its year? Kepler's law for a light planet is P² = [[a³|M]], in years, AU and solar masses.
  steps:
  - do: d = √{0.0025} = 0.050 AU.
    because: Equal light goes with the square root of the luminosity.
  - do: P² = [[0.050³|0.12]] = [[0.000125|0.12]] ≈ 0.00104, so P ≈ 0.0323 years.
    because: Put a = 0.050 and M = 0.12 into Kepler's law, then take the root.
  - do: "0.0323 × 365 ≈ 11.8 days."
    because: Turn years into days.
  a: "0.050 AU, with a year of about 12 days. So close in, the star's flares hit hard, and the planet probably keeps one face to the star."
  check: '[[0.0025|0.050²]] = 1, the same light as Earth. And 0.12 × 0.0323² ≈ 0.000125 = 0.050³.'
- id: astronomy/galaxies-and-cosmology/astrobiology-habitable-zones-seti/ladder/rung-2-which-air-looks-alive
  title: 'Rung 2: which air looks alive?'
  q: Planet A has air of carbon dioxide. Planet B has air with much oxygen and with methane that stays there too. Which is the better place to look for life, and why?
  steps:
  - do: Carbon dioxide comes out of volcanoes. Venus and Mars both have air made mostly of it.
    because: A gas that lifeless worlds make says little about life.
  - do: Oxygen and methane react and turn into carbon dioxide and water. In air like Earth's methane lasts only about ten years. If it stays there beside much oxygen, something must keep making it.
    because: On Earth, plants and microbes make them. Few lifeless ways are known to keep up both at once.
  a: Planet B. The pair needs a steady source, and life is a good candidate. Lifeless causes would have to be ruled out before anyone claimed more.
  check: 'Turn it around: Earth''s air is 21 percent oxygen and has about 2 parts of methane in a million, and both stay. Seen from far away, Earth is a planet B. Life keeps both gases going.'
- id: astronomy/galaxies-and-cosmology/astrobiology-habitable-zones-seti/ladder/rung-3-one-guess-at-n
  title: 'Rung 3: one guess at N'
  q: Take R_{*} = 2 stars a year, f_{p} = 1, n_{e} = 0.4, f_{l} = 0.1, f_{i} = 0.05, f_{c} = 0.2 and T = 5,000 years. Find N. Then find N if signals last 10 times as long.
  steps:
  - do: "2 × 1 × 0.4 = 0.8 rocky planets in habitable zones each year."
    because: The first two factors rest on measurements. The third is a rough estimate, from stars like the Sun.
  - do: "0.1 × 0.05 × 0.2 = 0.001, so 0.8 × 0.001 = 0.0008 new civilizations a year."
    because: These three are pure guesses.
  - do: N = 0.0008 × 5,000 = 4. With T = 50,000 years, N = 40.
    because: When births keep a steady pace, the average number there at one time is the number born each year times how long each lasts.
  a: N = 4, or N = 40 if signals last 10 times as long. Change a guess by 10 and the answer changes by 10.
  check: One birth every [[1|0.0008]] = 1,250 years, and [[5,000|1,250]] = 4 alive at once, on average. With 50,000 years it is [[50,000|1,250]] = 40.
- id: astronomy/galaxies-and-cosmology/astrobiology-habitable-zones-seti/ladder/rung-4-how-far-to-the-neighbors
  title: 'Rung 4: how far to the neighbors?'
  q: Suppose 4 civilizations are spread evenly over the disk of the Milky Way, a circle 100,000 light-years across. About how far apart are they? How long is the wait for an answer to a radio message?
  steps:
  - do: The disk has an area of π × 50,000² ≈ 7.85 × 10⁹ square light-years, so each civilization has [[7.85 × 10⁹|4]] ≈ 1.96 × 10⁹.
    because: Share the disk out in equal parts.
  - do: √{1.96 × 10⁹} ≈ 44,000 light-years.
    because: Treat each share as a square with the civilization in the middle. Neighbors are then one side apart.
  - do: "2 × 44,000 = 88,000 years."
    because: A message goes there and the answer comes back, both at the speed of light.
  a: About 44,000 light-years apart, with a wait of about 88,000 years. If a civilization sends signals for only 5,000 years, as in rung 3, it has long gone silent when the answer comes.
  check: "4 squares of 44,000 by 44,000 light-years cover 7.7 × 10⁹ square light-years, close to the disk's 7.85 × 10⁹. Light needs 44,000 years each way, 88,000 in all."
```

## Flash cards

```quarry-flash
- id: astronomy/galaxies-and-cosmology/astrobiology-habitable-zones-seti/flash/a-star-has-9-times-the
  q: A star has 9 times the Sun's light. Where does a planet get as much light as Earth?
  a: At 3 AU, because √{9} = 3.
- id: astronomy/galaxies-and-cosmology/astrobiology-habitable-zones-seti/flash/what-is-the-fermi-paradox
  q: What is the Fermi paradox?
  a: The Milky Way is old and has billions of planets, and yet we see no sign of anyone else.
- id: astronomy/galaxies-and-cosmology/astrobiology-habitable-zones-seti/flash/why-are-oxygen-and-methane-together
  q: Why are oxygen and methane together a better sign of life than either alone?
  a: They destroy each other, so if both stay in the air, something keeps making them.
- id: astronomy/galaxies-and-cosmology/astrobiology-habitable-zones-seti/flash/extremophiles
  q: Extremophiles
  a: 'Extremophiles are living things that thrive where most others would die: in near-boiling springs, in acid, in strong salt, and deep in rock with no sunlight at all.'
```
