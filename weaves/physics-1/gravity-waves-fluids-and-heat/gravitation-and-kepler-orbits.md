---
id: e6b66a79-3fc7-5f06-a0f0-0032e6e66217
slug: gravitation-and-kepler-orbits
title: Gravitation and Kepler orbits
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/gravity-waves-fluids-and-heat/gravitation-and-kepler-orbits
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Gravitation and Kepler orbits

## In plain words

Drop an apple and it falls. The Moon falls too, all the time. It also moves sideways, so fast that its path bends right around Earth and never reaches the ground. An orbit is a fall that keeps missing. One pull explains both: every two masses attract each other. Make either mass twice as large and the pull doubles. Put their centers twice as far apart and only a quarter of the pull is left. How strong the pull is at a given place, in newtons for each kilogram you bring there, is called the **gravitational field**. Near Earth's surface it is 9.8 N/kg, the same g you have used all along.

## Picture

```quarry-visual
kind: graph
params:
  fn: recip2
  a: 9.8
  xr:
  - 1
  - 5
  yr:
  - 0
  - 11
  points:
  - - 1
    - 9.8
    - "9.8"
  - - 2
    - 2.45
    - "2.45"
  - - 3
    - 1.09
    - "1.09"
  - - 4
    - 0.61
    - "0.61"
caption: 'Earth''s gravitational field in N/kg. The bottom axis counts Earth radii from Earth''s center: twice as far leaves a quarter, three times as far a ninth.'
```

![The graph of y = 9.8/x² for x from 1 to 5.](./assets/diagrams/gravitation-and-kepler-orbits-picture-1.svg)

## Why it works

A body of mass M pulls a satellite of mass m with [[GMm|r²]], where G is a fixed number. That is the only force on it, and a circular path needs the inward force [[mv²|r]]. Set the two equal, and m cancels, which is why a loose bolt and the station it came from share one orbit. What is left is v² = [[GM|r]]. One lap is 2πr, so v = [[2πr|T]], and that gives T² = [[4π²|GM]]r³, Kepler's third law. For the second law, gravity pulls along the line to the Sun, so it has no torque about the Sun, and the planet's angular momentum cannot change.

## The rule

Two masses attract each other along the line between them with F = [[Gm_{1}m_{2}|r²]]. Here G = 6.674 × 10^{−11} N·m²/kg², and r runs from center to center of two balls that do not overlap, each with its mass spread evenly around its center. At distance r from a body of mass M the field is g = [[GM|r²]]. Something much lighter than M on a circular orbit has v = √{[[GM|r]]}. Kepler's laws, for a body that stays in orbit: the path is an ellipse with the central body at one focus; the line between the two bodies sweeps equal areas in equal times; and, for a body much lighter than M, T² = [[4π²|GM]]a³, where a is half the long diameter of the ellipse (a = r for a circle). The first law, and the third for an orbit that is not a circle, follow from the inverse-square pull too. Their proofs are longer, so they are stated here without one.

## How to do it

1. Measure r from the center: the radius of the body plus the height above its surface.
2. To compare two places or two orbits, divide one formula by the other. G and M cancel.
3. For a circular orbit, set gravity equal to the centripetal force, [[GMm|r²]] = [[mv²|r]]. Solve for v, and get the period from T = [[2πr|v]].
4. For two orbits around the same body, use ([[T_{2}|T_{1}]])² = ([[a_{2}|a_{1}]])³.
5. On an ellipse, use r_{p}v_{p} = r_{a}v_{a} between the nearest point p and the farthest point a. At those two points the motion is at a right angle to the line between the bodies.

## Table

```quarry-table
head:
- Kepler's law
- What it says
- What it rests on
rows:
- - First
  - The path is an ellipse, with the central body at one focus
  - The pull falls off as [[1|r²]]
- - Second
  - 'Equal areas in equal times: nearer means faster'
  - Angular momentum stays the same
- - Third
  - T² = [[4π²|GM]]a³ for everything much lighter than M that circles it
  - Gravity supplies the centripetal force
```

## Worked example

```quarry-example
id: physics-1/gravity-waves-fluids-and-heat/gravitation-and-kepler-orbits/example
title: A probe around a dwarf planet
q: A probe circles a dwarf planet 190 km above its surface. The dwarf planet has a radius of 410 km and a mass of 6.00 × 10^{20} kg. How fast does the probe move, and how long does one orbit take?
steps:
- do: r = 410 km + 190 km = 600 km = 6.00 × 10^{5} m.
  because: The distance in the formulas starts at the center, not at the surface.
- do: '[[GM|r]] = [[(6.674 × 10^{−11})(6.00 × 10^{20})|6.00 × 10^{5}]] = 66,740 m²/s², so v = √{66,740} ≈ 258 m/s.'
  because: Gravity is the centripetal force, and the probe's own mass has cancelled.
- do: T = [[2πr|v]] ≈ [[2π(6.00 × 10^{5})|258.3]] ≈ 1.46 × 10^{4} s ≈ 4.05 hours.
  because: One lap is the circumference 2πr, covered at a steady speed.
a: |-
  About 258 m/s
  About 4.05 hours
check: 'The third law gives T² = [[4π²(6.00 × 10^{5})³|4.004 × 10^{10}]] ≈ 2.13 × 10^{8} s², and its square root is 1.46 × 10^{4} s. For the speed: 2π(6.00 × 10^{5}) ÷ (1.46 × 10^{4}) ≈ 258 m/s.'
```

## The trap

Putting the height above the ground where the formula wants the distance from the center. At a height of 400 km, r is 6,371 + 400 = 6,771 km. Put in 400 km and the pull comes out nearly 300 times too large.

## Other ways to see it

```quarry-ways
- label: As a cannon on a tower
  text: Picture a round Earth that does not turn, with no air and nothing in the way. Fire a ball level from a low tower. In the first second, while it is still close to the tower, it falls about 4.9 m below the line along which it was aimed, whether it is slow or fast. Over 7.9 km, Earth's surface curves away from that line by about 4.9 m too. So a ball fired at about 7.9 km/s stays at the same height above the ground, second after second, all the way around.
- label: In years and astronomical units
  text: 'For orbits around the Sun, measure time in years and distance in astronomical units. One astronomical unit, 1 AU, is about 150 million km, very nearly the a of Earth''s own orbit. Earth has T = 1 and a = 1, so in these units the constant in the third law is 1, and T² = a³. For Mars a = 1.524 AU: 1.524³ ≈ 3.54, and √3.54 ≈ 1.88 years.'
  visual:
    kind: fntable
    params:
      in: a (AU)
      out: T (years)
      x:
      - 1
      - 4
      - 9
      - 16
      "y":
      - 1
      - 8
      - 27
      - 64
    caption: 'T² = a³ around the Sun: four times as far takes eight times as long.'
- label: Why the areas are equal
  text: In a short time Δt, the line from the Sun to a planet sweeps out very nearly a thin triangle, and the shorter the time, the better the fit. Its base is r and its height is v_{s}Δt, where v_{s} is the part of the velocity across the line. So its area is [[1|2]]rv_{s}Δt. The angular momentum is L = mrv_{s}, so the area swept each second is [[L|2m]]. L stays the same, and so does the area.
```

## Common mistakes

```quarry-counter
- wrong: Astronauts float because there is no gravity where they are.
  why: The space station is about 400 km up. There g is ([[6,371|6,771]])² ≈ 0.89 of its value on the ground, about 8.7 m/s².
  right: The station and everyone in it fall together, so nothing presses them against the floor.
- wrong: A heavier satellite must move faster to stay on the same orbit.
  why: Twice the mass needs twice the centripetal force, and gravity pulls twice as hard. The mass cancels.
  right: On one circular orbit, every satellite has the same speed.
```

## Tips

- Farther out means slower and longer: as r grows, v falls and T rises.
- Learn GM for Earth as one number, 3.986 × 10^{14} m³/s². It saves multiplying G by M each time.

## Reminders

```quarry-remind
- skill: Uniform circular motion and turns
  text: Moving in a circle at a steady speed takes a net inward force [[mv²|r]]. Some real force has to supply it. Here it is gravity.
- skill: Rotational energy and angular momentum
  text: With no torque about a point, the angular momentum about that point stays the same. For a small body it is mrv when the motion is at a right angle to r.
```

## Practice ladder

```quarry-ladder
- id: physics-1/gravity-waves-fluids-and-heat/gravitation-and-kepler-orbits/ladder/rung-1-height-is-not-distance
  title: 'Rung 1: height is not distance'
  q: A satellite circles two Earth radii above the ground. Compare Earth's pull on it there with its weight on the ground.
  steps:
  - do: r = R + 2R = 3R.
    because: Add the radius of Earth to the height.
  - do: The pull is [[1|3²]] = [[1|9]] of the weight on the ground.
    because: The pull goes as [[1|r²]], and only r has changed.
  a: '[[1|9]] of its weight on the ground'
  check: "9.8 ÷ 9 ≈ 1.09 N/kg, the value marked at 3 radii in the picture."
- id: physics-1/gravity-waves-fluids-and-heat/gravitation-and-kepler-orbits/ladder/rung-2-the-field-on-another-planet
  title: 'Rung 2: the field on another planet'
  q: A planet has 3 times the mass of Earth and 2 times its radius. How large is g at its surface?
  steps:
  - do: Compared with Earth, g = [[GM|r²]] is multiplied by [[3|2²]] = [[3|4]].
    because: Three times the mass multiplies by 3, and twice the radius divides by 4.
  - do: g = 0.75 × 9.8 = 7.35 m/s².
    because: On Earth the same formula gives 9.8.
  a: "7.35 m/s², three quarters of Earth's"
  check: Working back, 7.35 × 4 ÷ 3 = 9.8.
- id: physics-1/gravity-waves-fluids-and-heat/gravitation-and-kepler-orbits/ladder/rung-3-two-moons
  title: 'Rung 3: two moons'
  q: A planet's inner moon circles it in 16 hours. A second moon circles 2.25 times as far from the planet's center. How long does the second moon take?
  steps:
  - do: ([[T_{2}|16 h]])² = 2.25³.
    because: Both moons circle the same planet, so the constant in the third law cancels.
  - do: T_{2} = 16 × √{2.25³} = 16 × 3.375 = 54 hours.
    because: The square root of 2.25³ is 1.5³ = 3.375.
  a: "54 hours"
  check: The outer moon goes 2.25 times as far around in 3.375 times the time, so its speed is [[2.25|3.375]] = [[1|1.5]] of the inner one. That is [[1|√{2.25}]], as v = √{[[GM|r]]} says.
- id: physics-1/gravity-waves-fluids-and-heat/gravitation-and-kepler-orbits/ladder/rung-4-a-long-thin-orbit
  title: 'Rung 4: a long, thin orbit'
  q: At its nearest, a comet is 0.80 AU from the Sun and moves at 45.6 km/s. At its farthest it is 12 AU away. How fast does it move there, and how long is one trip around the Sun?
  steps:
  - do: v_{a} = [[r_{p}v_{p}|r_{a}]] = [[0.80 × 45.6|12]] = 3.04 km/s.
    because: 'At the nearest and the farthest point, rv is the same: the angular momentum divided by the mass.'
  - do: a = [[0.80 + 12|2]] = 6.4 AU.
    because: The two distances together make the long diameter, and a is half of it.
  - do: T = √{6.4³} ≈ 16.2 years.
    because: Around the Sun, T² = a³ in years and astronomical units.
  a: "3.04 km/s\nAbout 16.2 years"
  check: "12 × 3.04 ≈ 36.5 and 0.80 × 45.6 ≈ 36.5, so rv is the same at both ends. And 16.2² ≈ 262 ≈ 6.4³."
- id: physics-1/gravity-waves-fluids-and-heat/gravitation-and-kepler-orbits/ladder/rung-5-weigh-a-planet
  title: 'Rung 5: weigh a planet'
  q: A small moon circles a planet at 2.00 × 10^{8} m from the planet's center, once every 3.00 days. What is the mass of the planet?
  steps:
  - do: T = 3.00 × 86,400 s = 2.592 × 10^{5} s.
    because: G is in meters, kilograms and seconds, so the time must be in seconds.
  - do: M = [[4π²r³|GT²]] = [[4π²(2.00 × 10^{8})³|(6.674 × 10^{−11})(2.592 × 10^{5})²]].
    because: Solve Kepler's third law for M.
  - do: M ≈ [[3.158 × 10^{26}|4.484]] ≈ 7.04 × 10^{25} kg.
    because: The top is 39.48 × 8.00 × 10^{24}, and the bottom is 6.674 × 10^{−11} × 6.718 × 10^{10}.
  a: About 7.04 × 10^{25} kg
  check: The moon moves at v = [[2πr|T]] ≈ 4,848 m/s, and M = [[v²r|G]] gives 7.04 × 10^{25} kg again.
```

## Flash cards

```quarry-flash
- id: physics-1/gravity-waves-fluids-and-heat/gravitation-and-kepler-orbits/flash/a-satellite-is-500-km-up
  q: A satellite is 500 km up. What do you put in for r?
  a: Earth's radius plus 500 km. The distance r starts at Earth's center.
- id: physics-1/gravity-waves-fluids-and-heat/gravitation-and-kepler-orbits/flash/why-does-a-planet-move-faster
  q: Why does a planet move faster when it is nearer the Sun?
  a: As it comes nearer it falls toward the Sun, so gravity speeds it up. Potential energy turns into kinetic energy.
- id: physics-1/gravity-waves-fluids-and-heat/gravitation-and-kepler-orbits/flash/an-asteroid-circles-the-sun-at
  q: An asteroid circles the Sun at 2.25 AU. How long does one orbit take?
  a: 'About 3.4 years: T² = 2.25³, so T = 1.5³ = 3.375.'
```

## More pictures

```quarry-visuals
- kind: conic_section
  params:
    view: ellipse
  caption: An ellipse and its two foci. For every point P on it, the distances to F₁ and F₂ add to the same total. In a planet's orbit the Sun sits at one focus, and nothing sits at the other.
```

![Ellipse with a fixed distance sum](./assets/diagrams/gravitation-and-kepler-orbits-picture-2.svg)
