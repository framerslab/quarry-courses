---
id: "921b2422-42b0-53b5-a02c-e441396f6164"
slug: practice
title: 'Sky, orbits, and telescopes: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/sky-orbits-and-telescopes
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Sky, orbits, and telescopes: practice

## Worked examples

```quarry-examples
- id: astronomy/sky-orbits-and-telescopes/example/a-comet-out-to-beyond-saturn
  title: A comet that goes out beyond Saturn
  q: A comet comes to 1.2 AU from the Sun at its nearest and goes out to 10.8 AU at its farthest. How long is its period? How many times as fast is it at its nearest point as at its farthest? How long does sunlight need to reach it at its farthest point?
  steps:
  - do: a = [[1.2 + 10.8|2]] = 6.0 AU, so P = √{6.0³} = √{216} ≈ 14.7 years.
    because: Kepler's third law needs half of the long axis, in AU.
  - do: 'Speeds: [[v_{near}|v_{far}]] = [[10.8|1.2]] = 9.'
    because: At the two ends of the orbit, distance × speed is the same, by the second law.
  - do: 'Light: 10.8 × 8.32 min ≈ 90 min.'
    because: Light needs 8.32 minutes for each AU.
  a: |-
    about 14.7 years
    9 times as fast
    about 90 minutes
  check: "14.7² ≈ 216. At the two ends 1.2 × 9 = 10.8 × 1. And 10.8 × 1.496 × 10⁸ km ÷ 2.998 × 10⁵ km/s ≈ 5,390 s ≈ 90 min."
- id: astronomy/sky-orbits-and-telescopes/example/a-full-moon-at-the-equinox
  title: A full Moon at the equinox
  q: The Moon is full on the day of the March equinox. You are at latitude 28° north. At about what time is the Moon highest, and about how high is it then? What are the tides like on most coasts?
  steps:
  - do: The full Moon is opposite the Sun, so it is highest about midnight.
    because: It is 180° east of the Sun, and 180° ÷ 15° per hour is 12 hours after noon.
  - do: The Sun is at declination 0°, so the point opposite is at 0° too. The Moon is within about 5° of it.
    because: The Moon's orbit is tilted by about 5° to the ecliptic.
  - do: Highest altitude ≈ 90° − |28° − 0°| = 62°, give or take 5°.
    because: The rule for the highest altitude, with δ ≈ 0°.
  - do: These are spring tides, higher and lower than usual.
    because: At full Moon the Sun and the Moon pull along one line.
  a: |-
    about midnight
    about 62°, between 57° and 67°
    spring tides, the strong ones
  check: The celestial equator crosses the meridian at 90° − 28° = 62°, and the Moon is near it. At an equinox the Sun sets about 6 pm. The full Moon rises then and is highest 6 hours later, at midnight. Sun, Earth and Moon are nearly in line, as spring tides need.
- id: astronomy/sky-orbits-and-telescopes/example/one-star-one-spectrum
  title: One star, one spectrum
  q: The spectrum of a star 25 light-years away peaks at 322 nm. The hydrogen line that lies at 656.28 nm at rest is seen at 656.08 nm. How hot is the surface, how much light does each square meter give off compared with the Sun at 5,772 K, and how does the star move? If you look in 2030, when did the light leave?
  steps:
  - do: T = [[2.898 × 10⁶|322]] = 9,000 K.
    because: Wien's law. The peak lies in the ultraviolet, so the star is hotter than the Sun.
  - do: ([[9,000|5,772]])⁴ ≈ 1.559⁴ ≈ 5.9.
    because: Light per square meter goes as T⁴.
  - do: v_{r} = 3.00 × 10⁵ × [[656.08 − 656.28|656.28]] ≈ 3.00 × 10⁵ × (−0.000305) ≈ −91 km/s.
    because: Seen minus at rest is −0.20 nm. The minus sign means toward us.
  - do: "2030 − 25 = 2005."
    because: Light needs one year for each light-year.
  a: "9,000 K\nabout 5.9 times as much\ntoward us at about 91 km/s\nin 2005"
  check: "9,000 × 322 = 2.898 × 10⁶, and 1.559² ≈ 2.43 with 2.43² ≈ 5.9. Going back, 656.28 × [[−91|3.00 × 10⁵]] ≈ −0.20 nm, a shorter wave, so the star comes toward us. And 2005 + 25 = 2030."
- id: astronomy/sky-orbits-and-telescopes/example/a-planet-beside-its-star
  title: A planet beside its star
  q: A planet circles a star of the Sun's mass at 5.0 AU. The star is 10 parsecs away. How long is the planet's year? How far from the star does it stand in the sky when it is widest to the side? Could a space telescope 2.4 m wide tell the two apart in light of 800 nm?
  steps:
  - do: P = √{5.0³} = √{125} ≈ 11.2 years.
    because: The star has the mass of the Sun, so P² = a³ holds.
  - do: 'Angle: [[5.0|10]] = 0.50″.'
    because: From 1 parsec away, 1 AU looks 1″ wide. Five times the width gives 5″, and ten times the distance makes it a tenth of that.
  - do: θ = 2.52 × 10⁵ × [[8.00 × 10⁻⁷|2.4]] = 0.084″.
    because: "800 nm = 8.00 × 10⁻⁷ m, and there is no air to add a blur."
  - do: "0.50″ is about 6 times 0.084″, so the width of the mirror allows it."
    because: 'The gap must be larger than the smallest angle. The harder part is the glare: in visible light the Sun outshines Jupiter about a billion times.'
  a: |-
    about 11.2 years
    0.50″
    yes, as far as sharpness goes; the star's glare is the real difficulty
  check: "11.2² ≈ 125 = 5.0³. 10 pc = 2.06 × 10⁶ AU, and 57.3 × 3,600 × 5.0 ÷ (2.06 × 10⁶) ≈ 0.50″, which is 6 times 0.084″ up to rounding."
```

## Traps

```quarry-traps
- Using a light-year as a time. It is the distance light covers in a year.
- Leaving off the minus sign of a southern latitude or a southern declination in 90° − |φ − δ|.
- Explaining the phases of the Moon by Earth's shadow. That shadow touches the Moon only in a lunar eclipse.
- Using P² = a³ with days or kilometers, or around a body whose mass is not the Sun's. Then the mass is missing.
- Counting r from the ground and not from the center in the laws of gravity.
- Putting degrees Celsius into Wien's law or the Stefan-Boltzmann law. Both need kelvins.
- Mixing nanometers with meters in the rule for the smallest angle, or reading a small angle as a poor result. Small is sharp.
```

## Quick checks

```quarry-quick
- id: astronomy/sky-orbits-and-telescopes/quick/light-of-a-far-galaxy
  q: A galaxy is 2.5 million light-years away. How old is the light you see from it tonight?
  a: "2.5 million years, because light crosses one light-year in one year."
- id: astronomy/sky-orbits-and-telescopes/quick/latitude-from-polaris
  q: You see Polaris 64° above the horizon. What is your latitude, to within a degree?
  a: "64° north. The celestial pole stands as high as your latitude, and Polaris is less than 1° from it."
- id: astronomy/sky-orbits-and-telescopes/quick/lowest-noon-sun-in-the-south
  q: At latitude 30° south, on which of the four special days of the year is the noon Sun lowest?
  a: At the June solstice. The Sun is then 23.4° north, at the greatest angle from a southern place.
- id: astronomy/sky-orbits-and-telescopes/quick/moon-rising-at-sunset
  q: The Moon rises at about the time the Sun sets. About what phase is it?
  a: Close to full Moon. The two are on opposite sides of the sky.
- id: astronomy/sky-orbits-and-telescopes/quick/a-close-in-planet
  q: A small planet orbits a star of the Sun's mass at 0.25 AU. How long is its year?
  a: "0.125 year, about 46 days, because (√{0.25})³ = 0.5³ = 0.125."
- id: astronomy/sky-orbits-and-telescopes/quick/two-peaks
  q: Take two stars as blackbodies. The spectrum of one peaks at 350 nm, that of the other at 700 nm. Which is hotter, and how much more light does each square meter of it give off?
  a: The one at 350 nm. It has twice the temperature, so each square meter gives off 2⁴ = 16 times as much.
- id: astronomy/sky-orbits-and-telescopes/quick/lines-toward-the-blue
  q: All the lines of a star lie at slightly shorter wavelengths than in the laboratory. Which way is the star moving?
  a: Toward you. Shorter means a blueshift, a minus sign.
- id: astronomy/sky-orbits-and-telescopes/quick/x-rays-from-the-ground
  q: Would a very wide mirror on a high mountain let you see the X-rays of hot gas in space?
  a: No. The air stops X-rays, whatever the width of the mirror. The telescope has to be in space.
```
