---
id: "1c1f9e4e-f847-5c6f-bbcb-ab882d69ac3d"
slug: practice
title: 'Galaxies and cosmology: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/galaxies-and-cosmology
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Galaxies and cosmology: practice

## Worked examples

```quarry-examples
- id: astronomy/galaxies-and-cosmology/example/from-a-redshift-to-a-mass
  title: From a redshift to a mass
  q: A spiral galaxy has a redshift of 0.0140. Measured along the longest line across it on the sky, the edge of its gas disk is 0.020° from its center, and the gas there circles at 250 km/s. Find the galaxy's distance, the radius of the disk and the mass inside it. Use H_{0} = 70 km/s for each Mpc and c = 3.00 × 10⁵ km/s.
  steps:
  - do: v = 3.00 × 10⁵ × 0.0140 = 4,200 km/s, and d = [[4,200|70]] = 60 Mpc.
    because: The redshift is below 0.1, so v = c z, and then v = H_{0} d.
  - do: r = 60,000 kpc × tan 0.020° ≈ 60,000 × 0.000349 ≈ 20.9 kpc.
    because: The distance and the radius are the two legs of a long, thin right triangle. A tilted disk looks narrowed, but not along its longest line.
  - do: M = [[250² × 20.9|4.30 × 10⁻⁶]] ≈ [[1.31 × 10⁶|4.30 × 10⁻⁶]] ≈ 3.0 × 10¹¹ solar masses.
    because: The speed at the edge weighs everything inside it.
  a: "60 Mpc away, a disk of radius 20.9 kpc, and about 3.0 × 10¹¹ solar masses inside it"
  check: 'Backward: √{[[4.30 × 10⁻⁶ × 3.04 × 10¹¹|20.9]]} ≈ √{62,500} = 250 km/s. And 70 × 60 = 4,200 km/s is 0.0140 of the speed of light, and [[20.9|60,000]] ≈ 0.00035, the tangent of 0.020°.'
- id: astronomy/galaxies-and-cosmology/example/climb-two-rungs
  title: Climb two rungs of the ladder
  q: A Cepheid in galaxy A has the same period as one of the same kind that is 0.80 Mpc away, and looks 400 times fainter. A Type Ia supernova was seen in galaxy A. Another, in galaxy B, looks 100 times fainter than the one in A, after the correction for how fast each faded. How far away are A and B? About what redshift do you expect for B, with H_{0} = 70 km/s for each Mpc?
  steps:
  - do: d_{A} = √{400} × 0.80 = 20 × 0.80 = 16 Mpc.
    because: Two Cepheids with one period give out the same light.
  - do: d_{B} = √{100} × 16 = 10 × 16 = 160 Mpc.
    because: The corrected supernovae are alike too, and the first one now has a known distance.
  - do: v = 70 × 160 = 11,200 km/s, so z ≈ [[11,200|300,000]] ≈ 0.037.
    because: v = H_{0} d, and z ≈ [[v|c]] while z is below about 0.1.
  a: A is 16 Mpc away, B is 160 Mpc away, and B's redshift should be about 0.037.
  check: ([[16|0.80]])² = 400 and ([[160|16]])² = 100. And 300,000 × 0.037 = 11,100 km/s, close to 70 × 160.
- id: astronomy/galaxies-and-cosmology/example/a-quasar-at-redshift-2
  title: A quasar at redshift 2
  q: A quasar at z = 2 gives out 1.0 × 10⁴⁰ W, and its light has traveled for 10.5 billion years. The universe is 13.8 billion years old, and a tenth of the mc² of the gas comes out as light. (a) Where does its red hydrogen line, 656.3 nm in the lab, turn up? (b) How old was the universe when the light left, and how long were distances compared with today? (c) How much gas does its black hole take in each year?
  steps:
  - do: (a) 656.3 × 3 ≈ 1,969 nm.
    because: Every wavelength is multiplied by 1 + z = 3.
  - do: (b) 13.8 − 10.5 = 3.3 billion years, and a_{then} = [[1|3]].
    because: Subtract the lookback time from the age today. The scale factor is [[1|1 + z]].
  - do: (c) m = [[1.0 × 10⁴⁰|9.0 × 10¹⁵]] ≈ 1.11 × 10²⁴ kg/s, and [[1.11 × 10²⁴|6.30 × 10²²]] ≈ 17.6 solar masses a year.
    because: Solve L = 0.1 m c² for m, then use 1 solar mass a year = 6.30 × 10²² kg/s.
  a: |-
    (a) At 1,969 nm, in the infrared.
    (b) 3.3 billion years old, with distances one third of today's.
    (c) About 18 solar masses a year.
  check: '[[1,969|656.3]] ≈ 3.00, 3 × [[1|3]] = 1, 3.3 + 10.5 = 13.8, and 17.6 × 6.30 × 10²² × 9.0 × 10¹⁵ ≈ 1.0 × 10⁴⁰ W.'
```

## Traps

```quarry-traps
- Reading a level rotation curve as a sign that the mass has ended. Level speeds mean that the mass keeps growing with distance.
- Taking the ratio of brightness for the ratio of distance. Of two lamps that are alike, the one that looks 100 times fainter is 10 times as far.
- Using v = c z for a large redshift. Above about 0.1, read 1 + z as a stretch.
- Mixing up dark matter, which gathers and pulls, with dark energy, which is spread evenly and speeds up the expansion.
- Picturing the Big Bang as an explosion at one place in empty space. It was all of space, and it has no center.
- Thinking that a planet in the habitable zone has water, or that colliding galaxies smash their stars together.
```

## Quick checks

```quarry-quick
- id: astronomy/galaxies-and-cosmology/quick/does-gravity-bend-blue-light-more
  q: Does gravity bend blue light more than red light?
  a: No. It bends every wavelength by the same angle, unlike glass.
- id: astronomy/galaxies-and-cosmology/quick/gas-circles-at-200-km-s
  q: Gas circles at 200 km/s both 10 kpc and 30 kpc from a galaxy's center. How do the masses inside compare?
  a: There is 3 times as much inside 30 kpc, because M = [[v² r|G]] grows with r when v is the same.
- id: astronomy/galaxies-and-cosmology/quick/a-quasar-changes-its-brightness-in
  q: A quasar changes its brightness as a whole in a day. What does that say about its size?
  a: The part that gives the light is no more than about one light-day across, since nothing can make a larger source change together faster than light crosses it.
- id: astronomy/galaxies-and-cosmology/quick/what-glows-in-x-rays-between
  q: What glows in X-rays between the galaxies of a cluster, and does it have more mass than all their stars?
  a: Gas at tens of millions of degrees. Yes, it has more mass than all the stars, and dark matter has more than both.
- id: astronomy/galaxies-and-cosmology/quick/a-galaxy-has-z-0-021
  q: A galaxy has z = 0.021. How far away is it, with H_{0} = 70 km/s for each Mpc?
  a: "90 Mpc, because v = 300,000 × 0.021 = 6,300 km/s and 6,300 ÷ 70 = 90."
- id: astronomy/galaxies-and-cosmology/quick/how-warm-was-the-cosmic-microwave
  q: How warm was the cosmic microwave background at z = 9?
  a: About 27 K, because 2.725 K × 10 = 27.25 K.
- id: astronomy/galaxies-and-cosmology/quick/a-star-has-0-16-times
  q: A star has 0.16 times the Sun's light. Where does a planet get as much light as Earth?
  a: At 0.40 AU, because √{0.16} = 0.40.
```
