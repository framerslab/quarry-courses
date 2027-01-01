---
id: a40e9278-ca34-5a7c-89de-ea5d8c3c9b0b
slug: practice
title: 'Deep time, structure, and quakes: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/deep-time-structure-and-earthquakes
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Deep time, structure, and quakes: practice

## Worked examples

```quarry-examples
- id: geology/deep-time-structure-and-earthquakes/example/isotopic-age-general-log
  title: Two clocks in one crystal
  q: A zircon holds 0.400 atoms of lead-207 for each atom of uranium-235 (half-life 704 million years) and 0.0545 atoms of lead-206 for each atom of uranium-238 (half-life 4,468 million years). It held no lead when it grew. Work out both ages. Do the two clocks agree to within 1%?
  steps:
  - do: 'First clock: 704 · log 1.400 ÷ log 2 ≈ 704 · 0.14613 ÷ 0.30103 ≈ 341.7 million years.'
    because: The age is the half-life times log(1 + [[D|P]]) ÷ log 2, with [[D|P]] = 0.400.
  - do: 'Second clock: 4,468 · log 1.0545 ÷ log 2 ≈ 4,468 · 0.023047 ÷ 0.30103 ≈ 342.1 million years.'
    because: The same formula with the other half-life and [[D|P]] = 0.0545.
  - do: Before rounding they are about 341.74 and 342.07, so they differ by about 0.33 million years, or 0.1%.
    because: "342.07 − 341.74 = 0.33, and 0.33 ÷ 342 is about 0.001."
  a: Both give about 342 million years, and they agree to within 1%. That is what a crystal that stayed closed would show.
  check: 'Go forward by 342 million years: 2^{342 ÷ 704} ≈ 1.400 and 2^{342 ÷ 4,468} ≈ 1.0545, the two values of 1 + [[D|P]]. Had the crystal lost part of its lead at some time in between, the two ages would usually disagree, because the clocks run at different rates.'
- id: geology/deep-time-structure-and-earthquakes/example/when-did-the-fault-move
  title: When did the fault move, and how fast?
  q: A fault shifts an ash layer dated at 36 million years by 210 m. A dike dated at 29 million years crosses the fault without a break, at an angle at which any later slip would show. When did the fault move, and what is the slowest average rate at which it can have moved?
  steps:
  - do: It moved after 36 million years ago.
    because: It cuts the ash, so the ash was there first.
  - do: It had stopped by 29 million years ago.
    because: Had it moved later, it would have shifted the dike.
  - do: So all 210 m fit into 36 − 29 = 7 million years.
    because: Those are the widest limits the dates allow.
  - do: 'Slowest average rate: 210 ÷ 7 = 30 m in a million years, or 0.03 mm a year.'
    because: The longest time gives the lowest rate, and 30,000 mm ÷ 1,000,000 years = 0.03 mm a year.
  a: Between 36 and 29 million years ago, at an average of at least 30 m in a million years
  check: "30 · 7 = 210 m. Had it moved for only 3 of those 7 million years, the rate would have been 70 m in a million years. That is faster, so 30 is the lowest."
- id: geology/deep-time-structure-and-earthquakes/example/a-fault-that-stores-slip
  title: A fault that stores slip
  q: Two plates slide past each other at 35 mm a year, all of it along one fault, and that fault is locked. In its last earthquake it slipped 4.2 m. How many years of plate motion does it take to store that much again? If a patch 150 km long and 12 km wide, measured down the slope of the fault, slips 4.2 m on average, what is the magnitude? Take a stiffness of 3 × 10¹⁰ N/m².
  steps:
  - do: "4.2 m = 4,200 mm, and 4,200 ÷ 35 = 120 years."
    because: While the fault is locked, the rock beside it bends by the amount the plates move.
  - do: 'Area: 150,000 · 12,000 = 1.8 × 10⁹ m².'
    because: Write both lengths in meters.
  - do: M_{0} = 3 × 10¹⁰ · 1.8 × 10⁹ · 4.2 ≈ 2.27 × 10²⁰ N·m, and log M_{0} = 20.36.
    because: Moment is stiffness times area times slip.
  - do: M_{w} = [[2|3]](20.36 − 9.1) = [[2|3]] · 11.26 ≈ 7.5.
    because: Put the logarithm in the rule for moment magnitude.
  a: About 120 years, and about magnitude 7.5
  check: "120 · 35 = 4,200 mm. The magnitude before rounding is 7.504, and 1.5 · 7.504 + 9.1 = 20.356, the logarithm of 2.27 × 10²⁰. The 120 years is no timetable: the next slip may be larger or smaller, and it may come early or late."
- id: geology/deep-time-structure-and-earthquakes/example/tsunami-shoaling-speed
  title: The slow last stretch
  q: A tsunami crosses 378 km of ocean 4,500 m deep, and then 42 km of shallow sea 45 m deep, before it reaches a harbor. How long does each stretch take? Use v = √{g · h} with g = 9.8 m/s².
  steps:
  - do: 'Deep water: v = √{9.8 · 4,500} = √{44,100} = 210 m/s, so 378,000 ÷ 210 = 1,800 s = 30 minutes.'
    because: Time is distance over speed, with the distance in meters and the speed in m/s.
  - do: 'Shallow water: v = √{9.8 · 45} = √{441} = 21 m/s, so 42,000 ÷ 21 = 2,000 s, about 33 minutes.'
    because: A hundredth of the depth gives a tenth of the speed.
  - do: 'Together: 1,800 + 2,000 = 3,800 s, about 63 minutes.'
    because: The wave crosses one stretch after the other.
  a: "30 minutes and about 33 minutes, a little over an hour together"
  check: 'The shallow stretch is one ninth as long, and the wave is ten times slower there, so it should take ten ninths of 30 minutes: 33.3 minutes.'
```

## Traps

```quarry-traps
- Trusting a pile of layers without checking which way was up.
- Taking the age of the sand grains for the age of the sandstone.
- Reading the ratio of daughters to parents as the share of parents that is left.
- Naming a fault before finding the hanging wall.
- 'Treating magnitude as a plain number: one step up is about 32 times the energy.'
- Multiplying the S-P time by the speed of one wave.
- Measuring depth from a distance that does not run straight down the dip.
```

## Quick checks

```quarry-quick
- id: geology/deep-time-structure-and-earthquakes/quick/a-fault-shifts-shale-but-not
  q: A fault shifts shale. Sandstone was laid down over the worn end of the fault and is not shifted. Did the fault move before or after the sandstone was laid down?
  a: Before. Had it moved later, it would have shifted the sandstone too.
- id: geology/deep-time-structure-and-earthquakes/quick/a-layer-holds-two-species-one
  q: A layer that settled quickly holds two species. Neither was washed in from older rock, and nothing has stirred the layer since. One lived from 300 to 285 million years ago, the other from 290 to 270. When was the layer laid down?
  a: Between 290 and 285 million years ago, when both were alive.
- id: geology/deep-time-structure-and-earthquakes/quick/a-quarter-of-the-uranium-235
  q: A crystal has lost uranium-235 only by decay, and a quarter of it is left. How old is the crystal? The half-life is 704 million years.
  a: "1,408 million years. A quarter means two half-lives, and 2 · 704 = 1,408."
- id: geology/deep-time-structure-and-earthquakes/quick/a-fault-slopes-down-to-the
  q: A fault slopes down to the south, and the rock on its south side has moved down. Which fault is it?
  a: A normal fault. The south side lies over the slope, so it is the hanging wall, and it dropped.
- id: geology/deep-time-structure-and-earthquakes/quick/a-layer-dips-30-to-the
  q: A layer dips 30° to the west. A well stands 100 m west of the outcrop on level ground. How deep is the layer there? tan 30° ≈ 0.577.
  a: About 58 m, because 100 · 0.577 = 57.7.
- id: geology/deep-time-structure-and-earthquakes/quick/how-many-times-the-energy-of
  q: How many times the energy of a magnitude 4 earthquake does a magnitude 7 send out?
  a: 'About 32,000 times: three steps are 10^{1.5 · 3} = 10^{4.5}, about 31,600.'
- id: geology/deep-time-structure-and-earthquakes/quick/the-s-wave-comes-8-s
  q: The S-wave comes 8 s after the P-wave. How far away is the earthquake, at 6.0 and 3.6 km/s?
  a: "72 km, because 8 · 9 = 72."
- id: geology/deep-time-structure-and-earthquakes/quick/two-points-are-300-m-apart
  q: Two points are 300 m apart, measured on the level. One is on the 80 m line and one on the 95 m line. What is the gradient between them?
  a: "5%, because 15 ÷ 300 = 0.05."
```
