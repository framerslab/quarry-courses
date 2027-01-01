---
id: "7e5ce623-8547-50c8-a21c-323e6b774ac1"
slug: cosmic-distances-and-light-travel-time
title: Cosmic distances and light-travel time
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/sky-orbits-and-telescopes/cosmic-distances-and-light-travel-time
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Cosmic distances and light-travel time

## In plain words

Nothing travels faster than light, and in space even light needs time. It takes 1.3 seconds from the Moon to you, a little over 8 minutes from the Sun, and more than 4 years from the nearest star after the Sun. That makes light a good measuring tape. The distance light covers in one year is a **light-year**. It is a length, as "an hour's drive" is a length. Inside the solar system a shorter unit fits better: the average distance from Earth to the Sun, called the **astronomical unit**, or AU. Because light needs time, looking far away is also looking back. You see a star as it was when its light set out, not as it is tonight.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - To cross
  - Light needs
  rows:
  - - Earth to Moon
    - "1.3 seconds"
  - - Earth to Sun
    - "8.3 minutes"
  - - Sun to Neptune
    - "4.2 hours"
  - - to nearest star
    - "4.25 years"
  focus:
  - 4
caption: The four distances are 384,400 km, 1 AU, 30 AU and 4.25 light-years. The marked row is the first step to another star. It is about 9,000 times as long as the step before it.
```

![Values compared in marked rows](./assets/diagrams/cosmic-distances-and-light-travel-time-picture-1.svg)

## Why it works

Light works as a measuring tape because its speed in empty space never changes. It is 299,792 kilometers a second for every color and every star. So a travel time turns into a distance by one multiplication. A year holds 365.25 × 86,400 ≈ 3.156 × 10⁷ seconds, and 2.998 × 10⁵ × 3.156 × 10⁷ ≈ 9.46 × 10¹² kilometers. That is one light-year. Kilometers would work too, but the nearest star would then be 40 million million of them away, and nobody can compare such numbers at a glance. A unit is chosen so that the distances you use most come out near 1 or 10.

## The rule

Distance = speed of light × travel time, with a speed of 2.998 × 10⁵ km/s. 1 AU ≈ 1.496 × 10⁸ km, which light crosses in 8.32 minutes. 1 light-year (ly) ≈ 9.46 × 10¹² km ≈ 63,200 AU. Astronomers also use the **parsec** (pc): 1 pc ≈ 3.26 ly ≈ 206,000 AU. It is the distance from which 1 AU looks 1 arcsecond wide.

## How to do it

1. Pick the unit that fits: kilometers near Earth, AU among the planets, light-years or parsecs among the stars.
2. Write the change of unit as a fraction whose old unit cancels, such as [[9.46 × 10¹² km|1 ly]].
3. For a travel time, divide the distance by the speed of light. A distance in light-years is already the time in years.
4. For a signal that goes out and comes back, count the distance twice.
5. To say when the light left, take the travel time away from today's date.

## Worked example

```quarry-example
id: astronomy/sky-orbits-and-telescopes/cosmic-distances-and-light-travel-time/example
title: A call to a distant probe
q: A space probe is 24 AU from Earth. The control room sends it a radio command, and the probe answers at once. Radio waves travel at the speed of light. How long does the control room wait for the answer, and how far away is the probe in kilometers?
steps:
- do: 'One way: 24 × 8.32 min ≈ 200 min.'
  because: Light needs 8.32 minutes for each AU.
- do: 'There and back: 2 × 200 min = 400 min, which is about 6.7 hours.'
  because: The command goes out, and the answer has to come back. 400 ÷ 60 ≈ 6.7.
- do: 'Distance: 24 × 1.496 × 10⁸ km ≈ 3.59 × 10⁹ km.'
  because: "24 × 1.496 ≈ 35.9, and 35.9 × 10⁸ = 3.59 × 10⁹."
a: |-
  about 6.7 hours
  about 3.59 × 10⁹ km
check: '[[3.59 × 10⁹ km|2.998 × 10⁵ km/s]] ≈ 1.20 × 10⁴ s = 200 min for one way, and twice that is 400 min, about 6.7 hours.'
```

## The trap

Reading "light-year" as a time. "It happened 5 light-years ago" makes no sense, as "it happened 5 kilometers ago" makes none. A star 5 light-years away sends light that is 5 years old: the distance is in light-years, the age in years.

## Other ways to see it

```quarry-ways
- label: Shrink it
  text: Make a model in which Earth stands 1 meter from the Sun. The Moon is then 2.6 millimeters from Earth. Neptune, the farthest planet, is 30 meters from the Sun, across the street. The nearest star, Proxima Centauri, is about 269 kilometers away, a drive of some hours. Between the planets and the stars there is almost nothing.
- label: As old mail
  text: Starlight is like a letter. It tells you how things were on the day it was posted. A letter from the Sun is 8 minutes old. A letter from a star 100 light-years away was written a century ago, and the news in it cannot be hurried.
```

## Common mistakes

```quarry-counter
- wrong: If a star 600 light-years away exploded tonight, we would see it tonight.
  why: The light of the explosion still has 600 light-years to cross, and nothing faster can bring the news.
  right: We would see it in about 600 years. Until then the star would look unchanged.
- wrong: The Sun is 8.3 light-years away.
  why: Its light needs 8.3 minutes, not years. A light-year is about 63,200 times as far as the Sun.
  right: The Sun is 8.3 light-minutes away, which is 1 AU.
```

## Tips

- Feel for size: seconds to the Moon, minutes to the Sun, about four hours to Neptune, years to the stars, a hundred thousand years across our galaxy, the Milky Way.
- A parsec is a little over 3 light-years. If a change from parsecs gives fewer light-years than parsecs, you divided where you should have multiplied.

## Reminders

```quarry-remind
- skill: Powers of ten
  text: 'To multiply, multiply the numbers in front and add the exponents: (2 × 10³) × (4 × 10⁵) = 8 × 10⁸.'
```

## Practice ladder

```quarry-ladder
- id: astronomy/sky-orbits-and-telescopes/cosmic-distances-and-light-travel-time/ladder/rung-1-an-echo-from-an-asteroid
  title: 'Rung 1: an echo from an asteroid'
  q: A radar pulse is sent to a small asteroid that passes Earth. The echo comes back 14.0 seconds later. How far away is the asteroid, in kilometers and in AU? Radar is a radio wave.
  steps:
  - do: One way takes 14.0 ÷ 2 = 7.00 s.
    because: The pulse goes there and back.
  - do: "2.998 × 10⁵ km/s × 7.00 s ≈ 2.10 × 10⁶ km."
    because: Distance is speed times time, and radio waves move at the speed of light.
  - do: '[[2.10 × 10⁶|1.496 × 10⁸]] ≈ 0.0140 AU.'
    because: Divide by the kilometers in one AU.
  a: "2.10 × 10⁶ km, or 0.0140 AU"
  check: "0.0140 AU × 8.32 min per AU ≈ 0.1165 min, and 0.1165 × 60 ≈ 7.0 s."
- id: astronomy/sky-orbits-and-telescopes/cosmic-distances-and-light-travel-time/ladder/rung-2-out-of-the-light-year
  title: 'Rung 2: out of the light-year'
  q: A star is 15 light-years away. How far is that in kilometers?
  steps:
  - do: "15 ly × [[9.46 × 10¹² km|1 ly]]."
    because: Light-years cancel and kilometers stay.
  - do: "15 × 9.46 = 141.9, so the distance is 141.9 × 10¹² ≈ 1.42 × 10¹⁴ km."
    because: Moving the point two places left raises the power of ten by 2.
  a: about 1.42 × 10¹⁴ km
  check: 'Go through AU: 15 × 63,200 = 948,000 AU, and 948,000 × 1.496 × 10⁸ ≈ 1.42 × 10¹⁴ km.'
- id: astronomy/sky-orbits-and-telescopes/cosmic-distances-and-light-travel-time/ladder/rung-3-the-year-the-light-left
  title: 'Rung 3: the year the light left'
  q: A catalog gives a star's distance as 40 parsecs. You look at it in 2030. In about which year did the light you see leave the star?
  steps:
  - do: "40 pc × 3.26 ly per pc ≈ 130 ly."
    because: Light-years tell the travel time directly.
  - do: The light has traveled for about 130 years.
    because: Light crosses one light-year in one year.
  - do: "2030 − 130 = 1900."
    because: Go back by the travel time.
  a: about 1900
  check: "40 × 206,000 AU = 8.24 × 10⁶ AU, and [[8.24 × 10⁶|63,200]] ≈ 130 ly."
- id: astronomy/sky-orbits-and-telescopes/cosmic-distances-and-light-travel-time/ladder/rung-4-a-trip-to-a-star
  title: 'Rung 4: a trip to a star'
  q: A spacecraft leaves the solar system at 20 km/s, far faster than a rifle bullet. How long would it need to cover 5.0 light-years at that speed?
  steps:
  - do: Light is [[3.00 × 10⁵|20]] = 15,000 times as fast as the spacecraft.
    because: Compare the two speeds. The units cancel. Two figures are enough here, so 3.00 × 10⁵ km/s will do for light.
  - do: Light needs 5.0 years for the trip.
    because: That is what 5.0 light-years means.
  - do: The spacecraft needs 15,000 × 5.0 = 75,000 years.
    because: At a speed 15,000 times smaller, the same distance takes 15,000 times as long.
  a: about 75,000 years
  check: '[[5.0 × 9.46 × 10¹² km|20 km/s]] ≈ 2.37 × 10¹² s, and dividing by 3.156 × 10⁷ s per year gives about 75,000 years.'
```

## Flash cards

```quarry-flash
- id: astronomy/sky-orbits-and-telescopes/cosmic-distances-and-light-travel-time/flash/light-year
  q: Light-year
  a: The distance light covers in one year, about 9.46 × 10¹² km.
- id: astronomy/sky-orbits-and-telescopes/cosmic-distances-and-light-travel-time/flash/jupiter-is-5-2-au-from
  q: Jupiter is 5.2 AU from the Sun. About how many minutes does sunlight need to get there?
  a: About 43 minutes, because 5.2 × 8.32 ≈ 43.
- id: astronomy/sky-orbits-and-telescopes/cosmic-distances-and-light-travel-time/flash/why-is-looking-far-away-also
  q: Why is looking far away also looking back in time?
  a: Light needs time to cross the distance, so you see the object as it was when the light left it.
```
