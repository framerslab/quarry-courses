---
id: ef3d0612-56c6-5813-bcb3-a5303e58e2b4
slug: orbital-speed-and-escape-speed
title: Orbital speed and escape speed
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/sky-orbits-and-telescopes/orbital-speed-and-escape-speed
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Orbital speed and escape speed

## In plain words

Throw a ball level from a high tower and it falls to the ground. Throw it harder and it lands farther away. Now remember that Earth is round, so the ground curves down and away under the ball. If the ball were fast enough, the ground would curve away as quickly as the ball falls, and it would never land. That is an orbit: a fall that keeps missing. The speed that keeps a body on a circle is its **orbital speed**. Close to the ground, with no air in the way, it would be 7.9 km/s. Throw faster than that and the path stretches into an ellipse. At 11.2 km/s, the **escape speed**, the ball never comes back.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Speed around Earth (km/s)
    data:
      values:
      - r: 6.371
        v: 7.91
      - r: 8
        v: 7.06
      - r: 10
        v: 6.31
      - r: 12
        v: 5.76
      - r: 15
        v: 5.15
      - r: 20
        v: 4.46
      - r: 25
        v: 3.99
      - r: 30
        v: 3.64
      - r: 35
        v: 3.37
      - r: 40
        v: 3.16
    layer:
    - mark: line
      encoding:
        x:
          field: r
          type: quantitative
          title: Distance from Earth's center (1,000 km)
          scale:
            domain:
            - 5
            - 40
        "y":
          field: v
          type: quantitative
          title: Speed (km/s)
          scale:
            domain:
            - 0
            - 12
    - mark: line
      data:
        values:
        - r: 6.371
          v: 11.19
        - r: 8
          v: 9.98
        - r: 10
          v: 8.93
        - r: 12
          v: 8.15
        - r: 15
          v: 7.29
        - r: 20
          v: 6.31
        - r: 25
          v: 5.65
        - r: 30
          v: 5.15
        - r: 35
          v: 4.77
        - r: 40
          v: 4.46
      encoding:
        x:
          field: r
          type: quantitative
        "y":
          field: v
          type: quantitative
    - mark: text
      data:
        values:
        - r: 25
          v: 3.99
          label: orbital speed
        - r: 20
          v: 6.31
          label: escape speed
      encoding:
        x:
          field: r
          type: quantitative
        "y":
          field: v
          type: quantitative
        text:
          field: label
caption: The two speeds against the distance from Earth's center. The curves start at the ground, 6,371 km from the center, with 7.9 and 11.2 km/s. Both fall with distance, and at every distance the escape speed is about 1.41 times the orbital speed.
```

![Speed around Earth (km/s). Speed (km/s) by Distance from Earth's center (1,000 km). Solid line: from 7.91 at 6.371 down to 3.16 at 40. Dashed line: from 11.19 at 6.371 down to 4.46 at 40. Marked: orbital speed and escape speed.](./assets/diagrams/orbital-speed-and-escape-speed-picture-1.svg)

## Why it works

To stay on a circle a body must be turned toward the center all the time. That takes an acceleration of [[v²|r]]. Gravity gives [[GM|r²]]. Set the two equal, multiply by r, and v² = [[GM|r]]. The mass of the satellite is not there: a heavy one is pulled harder and is harder to turn by the same factor. To escape, the energy of motion [[1|2]]mv² must pay for the whole climb. Adding up the weakening pull all the way out gives a cost of [[GMm|r]]. So v² = [[2GM|r]]. That is twice the v² of a circle, and the speed is √2 times as large.

## The rule

At distance r from the center of a body of mass M, and with no air: orbital speed on a circle v_{orb} = √{[[GM|r]]}, escape speed v_{esc} = √{[[2GM|r]]} = √2 × v_{orb}, and the period P of the circle from P² = [[4π²r³|GM]]. G = 6.674 × 10⁻¹¹ m³/(kg·s²). Use meters, kilograms and seconds. The mass of the moving body does not matter as long as it is small beside M.

## How to do it

1. Find r, the distance from the center. If a height above the ground is given, add the radius of the planet.
2. Change kilometers to meters.
3. Work out GM once and keep it. For Earth it is 6.674 × 10⁻¹¹ × 5.972 × 10²⁴ ≈ 3.986 × 10¹⁴ m³/s².
4. For a circle use v = √{[[GM|r]]}. To get away for good use √{[[2GM|r]]}.
5. For the time of one round divide 2πr by v.

## Worked example

```quarry-example
id: astronomy/sky-orbits-and-telescopes/orbital-speed-and-escape-speed/example
title: A weather satellite
q: A weather satellite circles 830 km above the ground. Earth's radius is 6,371 km and GM = 3.986 × 10¹⁴ m³/s². How fast does it move, and how long does one round take?
steps:
- do: r = 6,371 + 830 = 7,201 km = 7.201 × 10⁶ m.
  because: Distance counts from Earth's center.
- do: v = √{[[3.986 × 10¹⁴|7.201 × 10⁶]]} = √{5.535 × 10⁷} ≈ 7,440 m/s.
  because: The orbital speed on a circle.
- do: P = [[2π × 7.201 × 10⁶|7,440]] ≈ 6,080 s ≈ 101 min.
  because: The way around, divided by the speed. 6,080 ÷ 60 ≈ 101.
a: |-
  about 7.44 km/s
  about 101 minutes
check: P² = [[4π² × (7.201 × 10⁶)³|3.986 × 10¹⁴]] ≈ 3.70 × 10⁷ s², and √{3.70 × 10⁷} ≈ 6,080 s. With that time the speed is [[2π × 7.201 × 10⁶|6,080]] ≈ 7,440 m/s.
```

## The trap

Putting the height above the ground where r belongs. A satellite 830 km up is 7,201 km from Earth's center. With 830 km in the formula you would get about 22 km/s, more than the escape speed at the ground.

## Other ways to see it

```quarry-ways
- label: How far the ground drops away
  text: 'Let go of a stone and it falls 4.9 meters in the first second. Now go 7.9 km level over a round Earth: the ground lies 4.9 meters lower there. So at 7.9 km/s you fall 4.9 meters in a second, and the ground has dropped by the same 4.9 meters. You are as high as before. Your path has turned with Earth, and it goes on turning.'
- label: A ball and a hill without a top
  text: 'Climbing away from Earth is like rolling up a hill that gets less steep all the way but never quite ends. A slow ball rolls back. A faster one gets higher before it rolls back. There is one starting speed at which it is never quite stopped: it gets slower and slower, as near to rest as you like, and never turns around. That is the escape speed. Any faster, and it keeps some speed for good.'
```

## Going further

```quarry-parts
- title: Newton's law of gravity
  plain: 'Any two bodies pull on each other. For two balls, such as a planet and its moon, the pull grows with both masses and weakens with the square of the distance between their centers: F = G [[Mm|r²]]. G is a fixed number, 6.674 × 10⁻¹¹ m³/(kg·s²), the same everywhere. Count r from the center of a ball, not from its surface. The formula also serves for bodies of any shape that are small beside the distance between them.'
  facts:
  - Twice the distance gives a quarter of the pull, three times the distance a ninth.
  - Divide the force by the small mass m and you have the acceleration of a falling body, [[GM|r²]]. The mass m is gone, so heavy and light things fall alike.
  - At Earth's surface [[GM|r²]] = [[3.986 × 10¹⁴|(6.371 × 10⁶)²]] ≈ 9.8 m/s², the number you know from falling stones.
  visual:
    kind: fntable
    params:
      in: distance
      out: pull
      x:
      - "1"
      - "2"
      - "3"
      - "4"
      - "10"
      "y":
      - "1"
      - "1/4"
      - "1/9"
      - "1/16"
      - "1/100"
      eval:
      - "2"
    caption: Distance from the center in Earth radii, and the pull compared with the pull at the ground.
- title: Weighing a planet from its moon
  plain: 'On a circle the speed is the way around divided by the time for one round, [[2πr|P]]. Put that into v² = [[GM|r]] and solve for P². You get Kepler''s third law again, now with the mass in it: P² = [[4π²r³|GM]]. So if you see a small body go around a big one, its distance and its period give the mass of the big one.'
  facts:
  - M = [[4π²r³|GP²]], with r in meters and P in seconds. The answer is in kilograms. This is for a small body that is light beside the big one.
  - The same formula with a in place of r holds for ellipses.
  - The mass of the small body does not enter. You weigh the center, not the satellite.
```

## Common mistakes

```quarry-counter
- wrong: Astronauts float in a space station because there is no gravity up there.
  why: At 400 km up, r is 6,771 km, and the pull is (6,371 ÷ 6,771)² ≈ 0.89 of the pull at the ground.
  right: They float because they and the station fall together, all the way around Earth.
- wrong: A satellite with twice the mass must go faster to stay up.
  why: It is pulled twice as hard and is twice as hard to turn. In v² = [[GM|r]] the only mass is that of the planet.
  right: On circles of the same size around Earth all satellites move at the same speed.
- wrong: Nothing can leave Earth without reaching 11.2 km/s.
  why: That speed is for something that coasts from the ground, with no engine. And farther out the escape speed is lower.
  right: A rocket whose engine keeps pushing can leave more slowly. Once the engine stops, it needs the escape speed of the place where it is.
```

## Tips

- On circles, farther out means slower. If your outer satellite comes out faster than your inner one, you have r in the wrong place.
- In low orbits around Earth speeds are 7 to 8 km/s and one round takes about an hour and a half. Use that to catch a slip with kilometers and meters.

## Reminders

```quarry-remind
- skill: Kepler's third law
  text: P² = a³ in years and AU around the Sun. The form here holds around any body, in meters, kilograms and seconds.
- skill: Dividing powers of ten
  text: 'Subtract the exponents: [[10¹⁴|10⁶]] = 10⁸.'
```

## Practice ladder

```quarry-ladder
- id: astronomy/sky-orbits-and-telescopes/orbital-speed-and-escape-speed/ladder/rung-1-one-earth-radius-up
  title: 'Rung 1: one Earth radius up'
  q: A probe is 6,371 km above the ground, which is one Earth radius. How strong is Earth's pull on it there, compared with the ground?
  steps:
  - do: On the ground r is 1 Earth radius. Up there r is 1 + 1 = 2 Earth radii.
    because: Distance counts from the center.
  - do: The pull is [[1|2²]] = [[1|4]] of what it was.
    because: It goes as 1 divided by the square of the distance.
  a: a quarter as strong
  check: '[[3.986 × 10¹⁴|(1.2742 × 10⁷)²]] ≈ 2.46 m/s², and 9.82 ÷ 4 ≈ 2.46.'
- id: astronomy/sky-orbits-and-telescopes/orbital-speed-and-escape-speed/ladder/rung-2-leaving-ceres
  title: 'Rung 2: leaving Ceres'
  q: Ceres, the largest asteroid, has a mass of 9.39 × 10²⁰ kg and a radius of 4.70 × 10⁵ m. What is the escape speed from its surface?
  steps:
  - do: "2GM = 2 × 6.674 × 10⁻¹¹ × 9.39 × 10²⁰ ≈ 1.2534 × 10¹¹ m³/s²."
    because: 'Put the numbers in and add the exponents: −11 + 20 = 9, and 2 × 6.674 × 9.39 ≈ 125.34.'
  - do: '[[1.2534 × 10¹¹|4.70 × 10⁵]] ≈ 2.667 × 10⁵ m²/s².'
    because: Divide by the radius.
  - do: v_{esc} = √{2.667 × 10⁵} ≈ 516 m/s.
    because: Take the root. That is far below Earth's 11.2 km/s.
  a: about 516 m/s
  check: The orbital speed at the surface is √{[[6.267 × 10¹⁰|4.70 × 10⁵]]} ≈ 365 m/s, and 365 × 1.414 ≈ 516.
- id: astronomy/sky-orbits-and-telescopes/orbital-speed-and-escape-speed/ladder/rung-3-the-mass-of-mars
  title: 'Rung 3: the mass of Mars'
  q: The moon Phobos goes around Mars at 9.378 × 10⁶ m from the planet's center, once every 27,550 seconds. What is the mass of Mars?
  steps:
  - do: M = [[4π²r³|GP²]].
    because: Solve P² = [[4π²r³|GM]] for M.
  - do: "4π²r³ = 39.48 × (9.378 × 10⁶)³ ≈ 39.48 × 8.248 × 10²⁰ ≈ 3.256 × 10²² m³."
    because: "9.378³ ≈ 824.8, and 10⁶ cubed is 10¹⁸."
  - do: GP² = 6.674 × 10⁻¹¹ × 27,550² ≈ 6.674 × 10⁻¹¹ × 7.590 × 10⁸ ≈ 0.05066 m³/kg.
    because: Square the period first.
  - do: M ≈ [[3.256 × 10²²|0.05066]] ≈ 6.43 × 10²³ kg.
    because: Divide. That is a bit more than a tenth of Earth's mass.
  a: about 6.43 × 10²³ kg
  check: Phobos moves at [[2π × 9.378 × 10⁶|27,550]] ≈ 2,139 m/s, and M = [[v²r|G]] = [[2,139² × 9.378 × 10⁶|6.674 × 10⁻¹¹]] ≈ 6.43 × 10²³ kg.
- id: astronomy/sky-orbits-and-telescopes/orbital-speed-and-escape-speed/ladder/rung-4-the-stretch-behind-the-tides
  title: 'Rung 4: the stretch behind the tides'
  q: For the Moon GM = 4.903 × 10¹² m³/s². Its center is 3.844 × 10⁸ m from Earth's center, and Earth's radius is 6.37 × 10⁶ m. How much harder does the Moon pull on the near side of Earth than on Earth's center? How strong would this stretch be if the Moon were half as far away?
  steps:
  - do: 'At the center: [[4.903 × 10¹²|(3.844 × 10⁸)²]] ≈ 3.318 × 10⁻⁵ m/s².'
    because: Gravity's acceleration is GM over the distance squared.
  - do: 'At the near side, 3.7803 × 10⁸ m away: [[4.903 × 10¹²|(3.7803 × 10⁸)²]] ≈ 3.431 × 10⁻⁵ m/s².'
    because: The near side is one Earth radius closer to the Moon.
  - do: The difference is 0.113 × 10⁻⁵ = 1.13 × 10⁻⁶ m/s².
    because: Tides come from the difference, not from the whole pull.
  - do: At 1.922 × 10⁸ m the same steps give 1.327 × 10⁻⁴ at the center and 1.420 × 10⁻⁴ at the near side. The difference is about 9.3 × 10⁻⁶ m/s².
    because: Half of 3.844 × 10⁸ is 1.922 × 10⁸, and the near side is then at 1.8583 × 10⁸ m.
  a: |-
    about 1.13 × 10⁻⁶ m/s², about a ten-millionth of the pull that gives you your weight
    at half the distance about 9.3 × 10⁻⁶ m/s², some 8 times as strong
  check: 'For a body far away the stretch is close to [[2GMR|r³]], where R is Earth''s radius: [[2 × 4.903 × 10¹² × 6.37 × 10⁶|(3.844 × 10⁸)³]] ≈ 1.10 × 10⁻⁶ m/s². With r³ below the line, half the distance gives 2³ = 8 times as much.'
```

## Flash cards

```quarry-flash
- id: astronomy/sky-orbits-and-telescopes/orbital-speed-and-escape-speed/flash/escape-speed-is-how-many-times
  q: At one place, the escape speed is how many times the orbital speed on a circle?
  a: √2 times, about 1.41, because v² is twice as large.
- id: astronomy/sky-orbits-and-telescopes/orbital-speed-and-escape-speed/flash/one-satellite-is-4-times-as
  q: Two satellites move on circles around Earth, one 4 times as far from the center as the other. How do their speeds compare?
  a: The outer one moves at half the speed, because v goes as 1 ÷ √{r} and √4 = 2.
- id: astronomy/sky-orbits-and-telescopes/orbital-speed-and-escape-speed/flash/what-two-measurements-of-a-moon
  q: Which two measurements of a moon give you the mass of its planet?
  a: 'The size of its orbit and its period: M = [[4π²r³|GP²]]. Here r is the distance from the planet''s center on a circle, and half the long axis on an ellipse.'
```
