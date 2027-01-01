---
id: "085bc0bd-79db-5dc6-a5d6-b8a28f74e1c8"
slug: supermassive-black-holes-and-quasars
title: Giant black holes and quasars
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/galaxies-and-cosmology/supermassive-black-holes-and-quasars
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Giant black holes and quasars

## In plain words

Stars near the center of the Milky Way race around a spot where we see almost nothing. Whatever sits there has the mass of about 4.3 million Suns in a space smaller than our Solar System: a **supermassive black hole**, named Sagittarius A*. Most large galaxies have one, with millions to billions of solar masses. A black hole gives off no light of its own. The gas around it can. Gas spirals inward like water around a drain, forms a hot, flat **accretion disk**, and shines before it falls in. A galaxy center that is being fed this way is an **active galactic nucleus**. The brightest ones, **quasars**, outshine all the stars of their galaxies.

## Picture

```quarry-visual
kind: mermaid
params:
  title: How a quasar shines
  source: |-
    flowchart LR
      G[Cold gas] --> D[Hot disk]
      D --> L[Light]
      D -->|in some| J[Jets]
      D --> B[Black hole]
caption: Gas gathers in a disk, and the disk gives off light. Some of the gas falls into the black hole. Some is blown away, in some quasars as jets.
```

![How a quasar shines. Cold gas leads to Hot disk. Hot disk leads to Light, Jets (in some) and Black hole.](./assets/diagrams/supermassive-black-holes-and-quasars-picture-1.svg)

## Why it works

Falling things gain speed, and near a black hole they gain a great deal. Gas usually arrives already turning around the hole, so it cannot fall straight in. It settles into a disk, where faster inner rings slide past slower outer ones. The friction turns the energy of the fall into heat, and the disk glows. By the time gas crosses the edge, roughly a tenth of its mc² has left as light. Turning hydrogen into helium, which powers the Sun, frees 0.7 percent. That is how a disk about the size of the Solar System can beat a whole galaxy of stars.

## The rule

A small body that circles a much heavier one weighs it: M ≈ [[a³|P²]], with the mass M in solar masses, half the long axis of the orbit a in AU, and the period P in years. When a mass m falls into a well-fed black hole each second, the disk shines with about L = 0.1 m c². The 0.1 is a usual estimate: the true share depends on the spin, and a starved black hole gives far less. A glowing region that brightens or fades as a whole in a time t, counted where it is, is no more than about c t across.

## How to do it

1. For the mass, take the orbit of something light, such as a star: cube a in AU, square P in years, and divide.
2. For the edge of a black hole that does not spin, multiply 2.95 km by the mass in solar masses.
3. For the light, first turn the feeding rate into kilograms a second: 1 solar mass a year is 6.30 × 10²² kg/s. Then multiply by 0.1 c² = 9.0 × 10¹⁵ J/kg.
4. For the largest possible size, multiply c by the time the light took to change. One light-hour is 7.2 AU.

## Worked example

```quarry-example
id: astronomy/galaxies-and-cosmology/supermassive-black-holes-and-quasars/example
title: Weigh the center of the Milky Way
q: The star S2 goes around Sagittarius A* once in 16.05 years. Half the long axis of its orbit is 1,031 AU, and at its closest it is 119 AU away. All the way around, its path is the one that a single compact mass would give it. What mass does it circle, and how closely packed must that mass be?
steps:
- do: a³ = 1,031³ ≈ 1.096 × 10⁹ and P² = 16.05² ≈ 257.6.
  because: M = [[a³|P²]] in AU, years and solar masses.
- do: M = [[1.096 × 10⁹|257.6]] ≈ 4.25 × 10⁶ solar masses.
  because: S2 is tiny next to this, so the whole mass belongs to the center.
- do: All of it lies within 119 AU of the center.
  because: S2 moves as if all the mass sat at one central point, also when it is closest. So the mass must lie inside that distance.
a: About 4.25 million solar masses, packed inside 119 AU. That many stars in so small a space would blaze, and that many dark ones would soon crash and fall together. We see almost nothing, so the mass is taken to be a black hole. In 2022 astronomers published a picture of the hot gas around it, with the dark middle that a black hole should have.
check: 'Run it backward: P = √{[[a³|M]]} = √{[[1.096 × 10⁹|4.25 × 10⁶]]} ≈ √{257.9} ≈ 16.06 years.'
```

## The trap

Thinking that the central black hole holds the galaxy together. Sagittarius A* has about 4.3 million solar masses. The mass inside the Sun's orbit around the center is about 100 billion. The black hole is 0.004 percent of that, and it rules only the innermost few light-years.

## Other ways to see it

```quarry-ways
- label: By size
  text: The edge of a black hole that does not spin grows in proportion to its mass, 2.95 km for each solar mass. Spin makes it somewhat smaller. The numbers are smaller than you might expect. The edge of Sagittarius A* would fit well inside Mercury's orbit. Even a black hole of a billion solar masses would fit inside the orbit of Neptune, which is 30 AU from the Sun.
  visual:
    kind: value_rows
    params:
      headings:
      - Solar masses
      - Edge (km)
      - Edge (AU)
      rows:
      - - "1"
        - "2.95"
        - "2 × 10⁻⁸"
      - - "4.3 million"
        - "1.27 × 10⁷"
        - "0.085"
      - - "1 billion"
        - "2.95 × 10⁹"
        - "19.7"
      focus:
      - 2
    caption: Mass and Schwarzschild radius, the edge of a black hole without spin, go up together. The middle row is Sagittarius A*.
- label: By feeding
  text: The same black hole can be dark for ages and then blaze. What changes is the supply of gas. Sagittarius A* gets very little and is faint. A quasar takes in roughly a Sun's worth of gas a year, some far more. Many active centers also shoot out two thin streams of fast particles, called jets, that can run far beyond the galaxy.
- label: By flicker
  text: Ask a stadium to clap once, all together, on a shout from the middle. The far seats clap late, because the shout takes time to reach them. A glowing object has the same problem, and its fastest messenger is light. If it brightens as a whole in a few hours, the part that glows cannot be much more than a few light-hours across. Quasars pack the light of a galaxy into a space like that.
```

## Common mistakes

```quarry-counter
- wrong: The light of a quasar comes out of the black hole.
  why: Nothing that has crossed the edge gets out again, light included.
  right: The light comes from hot gas outside the edge.
- wrong: A black hole sucks in everything around it.
  why: From far away its gravity is the same as that of any other body with the same mass.
  right: Stars such as S2 orbit Sagittarius A* again and again. Most gas circles too. It sinks in as friction and magnetic fields take its turning motion away.
```

## Tips

- Fast flicker means small. The light of a whole galaxy from so small a place, for millions of years, means a giant black hole at work.
- Keep the units together: AU with years for orbits, kilograms a second with c² in m²/s² for light.
- Gas that falls into a well-fed black hole frees about 14 times as much energy from each kilogram as hydrogen fusion does.

## Reminders

```quarry-remind
- skill: Kepler's laws and gravity
  text: 'Kepler''s third law as Newton widened it: for a light body around a heavy one, M P² = a³ in solar masses, years and AU.'
- skill: The Sun and nuclear fusion
  text: Four hydrogen nuclei weigh 0.7 percent more than the helium nucleus they become. The difference leaves as energy, E = m c².
```

## Practice ladder

```quarry-ladder
- id: astronomy/galaxies-and-cosmology/supermassive-black-holes-and-quasars/ladder/rung-1-the-edge-of-sagittarius-a
  title: 'Rung 1: the edge of Sagittarius A*'
  q: Find the Schwarzschild radius of a black hole of 4.3 million solar masses, in km and in AU. Compare it with Mercury's distance from the Sun, 0.39 AU. Use 1 AU = 1.496 × 10⁸ km.
  steps:
  - do: R_{s} = 2.95 km × 4.3 × 10⁶ ≈ 1.27 × 10⁷ km.
    because: The Schwarzschild radius is 2.95 km for each solar mass.
  - do: '[[1.27 × 10⁷|1.496 × 10⁸]] ≈ 0.085 AU.'
    because: Divide by the number of kilometers in 1 AU.
  - do: '[[0.085|0.39]] ≈ 0.22.'
    because: Compare the two distances.
  a: "1.27 × 10⁷ km, or 0.085 AU: about a fifth of Mercury's distance from the Sun"
  check: "0.085 × 1.496 × 10⁸ km ≈ 1.27 × 10⁷ km, and 0.22 × 0.39 AU ≈ 0.086 AU."
- id: astronomy/galaxies-and-cosmology/supermassive-black-holes-and-quasars/ladder/rung-2-the-size-of-a-flicker
  title: 'Rung 2: the size of a flicker'
  q: A quasar brightens sharply as a whole within 10 hours, counted at the quasar. About how large can the glowing region be, in AU? Use c = 3.00 × 10⁵ km/s and 1 AU = 1.496 × 10⁸ km.
  steps:
  - do: "10 hours = 36,000 s, so c t = 3.00 × 10⁵ × 36,000 = 1.08 × 10¹⁰ km."
    because: Nothing that makes the whole region brighten together can cross it faster than light.
  - do: '[[1.08 × 10¹⁰|1.496 × 10⁸]] ≈ 72 AU.'
    because: Divide by the number of kilometers in 1 AU.
  a: No more than about 72 AU across
  check: One light-hour is 7.2 AU, and 10 × 7.2 = 72. Neptune's orbit is about 60 AU across.
- id: astronomy/galaxies-and-cosmology/supermassive-black-holes-and-quasars/ladder/rung-3-light-from-falling-gas
  title: 'Rung 3: light from falling gas'
  q: A well-fed black hole takes in half a solar mass of gas a year. How much light does its disk give out, in watts and in Suns? The Sun gives out 3.83 × 10²⁶ W.
  steps:
  - do: m = 0.5 × 6.30 × 10²² = 3.15 × 10²² kg each second.
    because: One solar mass a year is 6.30 × 10²² kg/s.
  - do: L = 3.15 × 10²² × 9.0 × 10¹⁵ ≈ 2.84 × 10³⁸ W.
    because: Each kilogram gives about 0.1 c² = 9.0 × 10¹⁵ J of light on its way in.
  - do: '[[2.84 × 10³⁸|3.83 × 10²⁶]] ≈ 7.4 × 10¹¹.'
    because: Divide by the light of one Sun.
  a: "2.84 × 10³⁸ W, about 740 billion Suns"
  check: Half a solar mass is 0.5 × 1.99 × 10³⁰ = 9.95 × 10²⁹ kg. A tenth of its mc² is 8.96 × 10⁴⁵ J, and spread over 3.156 × 10⁷ s that is 2.84 × 10³⁸ W. And 7.4 × 10¹¹ × 3.83 × 10²⁶ W ≈ 2.83 × 10³⁸ W.
- id: astronomy/galaxies-and-cosmology/supermassive-black-holes-and-quasars/ladder/rung-4-how-much-a-quasar-eats
  title: 'Rung 4: how much a quasar eats'
  q: A quasar gives out 2.0 × 10³⁹ W. How many solar masses of gas does it take in each year? How much hydrogen would stars have to turn into helium each year to give the same light?
  steps:
  - do: m = [[L|0.1 c²]] = [[2.0 × 10³⁹|9.0 × 10¹⁵]] ≈ 2.22 × 10²³ kg each second.
    because: Solve L = 0.1 m c² for m.
  - do: '[[2.22 × 10²³|6.30 × 10²²]] ≈ 3.5 solar masses a year.'
    because: One solar mass a year is 6.30 × 10²² kg/s.
  - do: 'Fusion frees 0.7 percent of mc² where the disk frees 10 percent, so it needs [[10|0.7]] ≈ 14.3 times as much: 3.5 × 14.3 ≈ 50.'
    because: Less energy from each kilogram means more kilograms for the same light.
  a: About 3.5 solar masses of gas a year. Stars would have to fuse about 50 solar masses of hydrogen a year.
  check: 'Hydrogen: 50 × 6.30 × 10²² kg/s × 0.007 × 9.0 × 10¹⁶ J/kg ≈ 1.98 × 10³⁹ W. Gas: 3.5 × 6.30 × 10²² kg/s × 9.0 × 10¹⁵ J/kg ≈ 1.98 × 10³⁹ W.'
```

## Flash cards

```quarry-flash
- id: astronomy/galaxies-and-cosmology/supermassive-black-holes-and-quasars/flash/where-does-a-quasar-s-light
  q: Where does a quasar's light come from?
  a: From a hot disk of gas that is spiraling into a supermassive black hole.
- id: astronomy/galaxies-and-cosmology/supermassive-black-holes-and-quasars/flash/how-do-we-know-the-mass
  q: How do we know the mass of Sagittarius A*?
  a: 'From the orbits of stars around it: M = [[a³|P²]] gives about 4.3 million solar masses.'
- id: astronomy/galaxies-and-cosmology/supermassive-black-holes-and-quasars/flash/a-source-brightens-in-2-hours
  q: A glowing region brightens as a whole in 2 hours. About how large can it be?
  a: "2 light-hours, or about 14 AU."
```
