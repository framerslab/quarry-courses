---
id: ea2acaf7-10c6-5591-b468-636c02680402
slug: general-relativity-and-lensing
title: General relativity and lensing
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/galaxies-and-cosmology/general-relativity-and-lensing
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# General relativity and lensing

## In plain words

Heavy things bend the space and time around them, and that bending is what we feel as gravity. This is the idea of **general relativity**, the theory of gravity that Albert Einstein completed in 1915. Picture two friends who walk straight north from the equator, side by side. They drift together and meet at the pole. Nothing pulls them: the ground itself is curved. In the same way a planet follows the straightest path there is through curved **spacetime**, which means space and time taken as one thing, and that path bends around the Sun. Light follows the curves too. A heavy galaxy therefore bends the light that passes it, and we call that **gravitational lensing**.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 12
    - 0
    - 6
    - 2
    - A
  - - 6
    - 2
    - 0
    - 0
    - A
  - - 12
    - 0
    - 6
    - -2
    - B
  - - 6
    - -2
    - 0
    - 0
    - B
  guides:
  - - 6
    - 2
    - 12
    - 4
  - - 6
    - -2
    - 12
    - -4
  angle: []
caption: We are at the left end, at 0, a distant galaxy is at 12, and a heavy galaxy sits between them at 6. Rays A and B bend as they pass it. We look back along the dashed lines, so we see the distant galaxy on both sides of the heavy one. The angles are drawn far too large.
```

![A from (12, 0) to (6, 2). A from (6, 2) to (0, 0). B from (12, 0) to (6, −2). B from (6, −2) to (0, 0). Dashed guides: (6, 2) to (12, 4); (6, −2) to (12, −4).](./assets/diagrams/general-relativity-and-lensing-picture-1.svg)

## Why it works

Shut yourself in a cabin with no windows. If it stands on Earth, a dropped ball speeds up toward the floor. If it is a rocket in empty space, gaining speed at the same rate, the floor rushes up to the ball and you see the same thing. Einstein took it as a law that no test inside can tell the two apart, as long as the cabin is so small that gravity is the same from wall to wall: the **equivalence principle**. Now shine light across the rocket. While it crosses, the floor gains speed, so the light lands a little lower on the far wall. What holds in the rocket must hold in gravity, so gravity bends light.

## The rule

Light that passes a round mass M at closest distance b bends by the angle θ ≈ [[4GM|c² b]] = [[2R_{s}|b]] in radians. Here R_{s} = [[2GM|c²]] is the Schwarzschild radius, about 2.95 km for each solar mass. Light that leaves the surface of a star of radius R is stretched, as seen from far away, by [[Δλ|λ]] ≈ [[GM|R c²]] = [[R_{s}|2R]]. Both formulas hold when R_{s} is tiny next to b or R. The bending is the same for every wavelength, and M counts all matter, seen or unseen. For a wide round lens such as a galaxy, M is the mass seen inside the circle of radius b, not the whole galaxy.

## How to do it

1. Find the Schwarzschild radius: 2.95 km times the mass in solar masses.
2. Compare it with the distance that matters: b for light passing by, R for light leaving a surface. Go on only if R_{s} is a few percent of it or less.
3. For bending, scale from the Sun: 1.75″ for 1 solar mass at 1 solar radius. The angle grows in proportion to the mass and shrinks in proportion to b.
4. For the redshift, work out [[R_{s}|2R]]. Multiply by c to write it as a speed.
5. For a ring, turn the bending formula around to find the mass seen inside it, near and far along the line of sight.

## Worked example

```quarry-example
id: astronomy/galaxies-and-cosmology/general-relativity-and-lensing/example
title: Light climbing out of a white dwarf
q: Sirius B is a white dwarf with 1.02 times the mass of the Sun and a radius of 5,640 km. By what fraction is the light that leaves its surface stretched? Write the answer as a speed too, with c = 3.00 × 10⁵ km/s.
steps:
- do: R_{s} = 1.02 × 2.95 km ≈ 3.01 km.
  because: The Schwarzschild radius is 2.95 km for each solar mass.
- do: '[[R_{s}|R]] = [[3.01|5,640]] ≈ 0.0005, so the formula for weak gravity applies.'
  because: R_{s} is far less than a few percent of R.
- do: '[[Δλ|λ]] ≈ [[3.01|2 × 5,640]] = [[3.01|11,280]] ≈ 2.67 × 10⁻⁴.'
  because: The stretch is [[R_{s}|2R]].
- do: "2.67 × 10⁻⁴ × 3.00 × 10⁵ km/s = 80.1 km/s."
  because: A shift is written as a speed by multiplying the fraction by c.
a: '[[Δλ|λ]] ≈ 2.67 × 10⁻⁴, the same shift as a speed of about 80 km/s'
check: 'Astronomers measured the shift with the Hubble Space Telescope: 80.7 km/s, give or take 0.8. The formula''s 80.1 km/s agrees.'
```

## The trap

Treating gravity like a glass lens. Glass bends blue light more than red, so it can spread white light into a rainbow. Gravity bends every wavelength by the same angle, so radio waves and visible light from the same spot arrive along the same path, and each spot of a lensed galaxy keeps its color.

## Other ways to see it

```quarry-ways
- label: With clocks and light waves
  text: 'Time runs slower lower down. Near the ground, two clocks whose heights differ by h run at rates that differ by the fraction [[g h|c²]], where g = 9.81 m/s² is the strength of gravity at the surface. The effect is tiny, yet satellite navigation has to correct for it: a clock on a GPS satellite gains about 38 millionths of a second a day, and light covers about 11 km in that time. The crests of a light wave are like the ticks of a clock. Light that climbs away from a star arrives with its crests farther apart, so it looks redder. That is **gravitational redshift**.'
  visual:
    kind: value_rows
    params:
      headings:
      - GPS clock
      - Each day
      rows:
      - - Weaker gravity
        - "45 µs fast"
      - - Orbital speed
        - "7 µs slow"
      - - Together
        - "38 µs fast"
      focus:
      - 3
    caption: Two effects on a GPS clock, in millionths of a second (µs) a day. Height wins over speed.
- label: As a ring in the sky
  text: 'Put a heavy galaxy straight between us and a more distant one. Light that would have missed us is bent inward on every side, so the far galaxy appears as a circle of light around the near one: an **Einstein ring**. A little off the line, the ring breaks into arcs or into two or four separate images. Farther out, where the bending is weak, the shapes of thousands of background galaxies are stretched very slightly, and averaging them gives a map of the mass in front.'
- label: Beside Newton's law
  text: Where gravity is weak and speeds are small next to light, Newton's law and general relativity give almost the same orbits. They part in small, measurable ways. Mercury's orbit turns by an extra 43″ a century that Newton's law does not explain and Einstein's theory does. For light that grazes the Sun, treating light as fast particles under Newton's law gives a bending of 0.88″. Einstein's theory gives twice that, 1.75″. Photographs taken during the solar eclipse of 1919 favored Einstein's value, and radio measurements since then agree with it to far better than 1 percent.
```

## Common mistakes

```quarry-counter
- wrong: Only black holes bend light.
  why: The bending depends on the mass and on how closely the light passes, and any mass will do.
  right: The Sun bends starlight by 1.75″ at its edge, and galaxies bend light enough to draw arcs and rings.
- wrong: A clock deep in gravity runs fast.
  why: Light that climbs out of gravity arrives with its crests farther apart. Crests are like ticks, so the ticks of the lower clock arrive farther apart too.
  right: Seen from higher up, the lower clock runs slow. A person beside it notices nothing odd.
```

## Tips

- Two numbers to scale from: 2.95 km for each solar mass, and 1.75″ at the edge of the Sun.
- If b or R is only a few times R_{s}, as it is near a black hole, these formulas fail. That needs the full theory.
- Motion away from us also reddens light. Before you use a redshift, ask what caused it.

## Reminders

```quarry-remind
- skill: Stellar evolution and remnants
  text: The Schwarzschild radius is R_{s} = [[2GM|c²]]. A mass squeezed inside it is a black hole.
- skill: Kepler's laws and gravity
  text: Newton's law says that gravity weakens with the square of the distance, and it gives the right orbits wherever gravity is weak. The bodies must also move slowly beside light.
```

## Practice ladder

```quarry-ladder
- id: astronomy/galaxies-and-cosmology/general-relativity-and-lensing/ladder/rung-1-farther-from-the-sun
  title: 'Rung 1: farther from the Sun'
  q: Light that grazes the edge of the Sun bends by 1.75″. How much does light bend if its closest point is 2.5 solar radii from the Sun's center?
  steps:
  - do: The mass is the same and b is 2.5 times as large, so the angle is 2.5 times smaller.
    because: In θ ≈ [[4GM|c² b]] the angle shrinks in proportion to b.
  - do: θ = [[1.75″|2.5]] = 0.70″.
    because: Divide the angle at the edge by 2.5.
  a: "0.70″"
  check: "0.70 × 2.5 = 1.75."
- id: astronomy/galaxies-and-cosmology/general-relativity-and-lensing/ladder/rung-2-where-the-angle-comes-from
  title: 'Rung 2: where 1.75″ comes from'
  q: The Sun's radius is 695,700 km. Use θ ≈ [[2R_{s}|b]] to find the bending of light that grazes the Sun, first in radians and then in arcseconds. One radian is 206,265″.
  steps:
  - do: θ = [[2 × 2.95|695,700]] ≈ 8.48 × 10⁻⁶ radians.
    because: R_{s} is 2.95 km for the Sun, and b is the Sun's radius.
  - do: "8.48 × 10⁻⁶ × 206,265″ ≈ 1.75″."
    because: Multiply radians by the number of arcseconds in one radian.
  a: "8.48 × 10⁻⁶ radians, or 1.75″"
  check: 'The first formula agrees: [[4GM|c² b]] = [[4 × 1.327 × 10²⁰|(9.00 × 10¹⁶)(6.957 × 10⁸)]] ≈ 8.48 × 10⁻⁶, with GM of the Sun in m³/s² and lengths in meters.'
- id: astronomy/galaxies-and-cosmology/general-relativity-and-lensing/ladder/rung-3-two-clocks
  title: 'Rung 3: two clocks'
  q: One clock stands in a valley and an identical one on a ridge 1,000 m higher. Which one gets ahead, and by how much in a year of 3.156 × 10⁷ s? Use g = 9.81 m/s² and c = 3.00 × 10⁸ m/s.
  steps:
  - do: The ridge clock gets ahead.
    because: Time runs slower lower down.
  - do: '[[g h|c²]] = [[9.81 × 1,000|9.00 × 10¹⁶]] = 1.09 × 10⁻¹³.'
    because: This is the fraction by which the two rates differ.
  - do: "1.09 × 10⁻¹³ × 3.156 × 10⁷ s ≈ 3.44 × 10⁻⁶ s."
    because: The gap is the fraction times the time that passes.
  a: The ridge clock, by about 3.4 millionths of a second a year
  check: At that rate a gap of 1 s takes [[1|3.44 × 10⁻⁶]] ≈ 291,000 years, and 291,000 years × 3.156 × 10⁷ s × 1.09 × 10⁻¹³ ≈ 1.0 s.
- id: astronomy/galaxies-and-cosmology/general-relativity-and-lensing/ladder/rung-4-the-mass-inside-a-ring
  title: 'Rung 4: the mass inside a ring'
  q: The light of an Einstein ring passes a round galaxy 5.0 kpc from its center and bends by 1.5″. How many solar masses are seen inside the ring, counted all along the line of sight? The stars seen inside it add up to 1.1 × 10¹¹ solar masses. How much is unseen? Use 1 kpc = 3.086 × 10¹⁶ km and 695,700 km for the Sun's radius.
  steps:
  - do: b = 5.0 × 3.086 × 10¹⁶ km = 1.543 × 10¹⁷ km, which is [[1.543 × 10¹⁷|695,700]] ≈ 2.22 × 10¹¹ solar radii.
    because: To scale from the Sun, write b in solar radii.
  - do: M = [[1.5|1.75]] × 2.22 × 10¹¹ ≈ 1.90 × 10¹¹ solar masses.
    because: The angle is 1.75″ times the mass divided by b, in the Sun's units, so the mass is the angle times b, divided by 1.75″.
  - do: "1.90 × 10¹¹ − 1.1 × 10¹¹ = 0.8 × 10¹¹ solar masses."
    because: Lensing counts all the mass that we see inside the ring, bright or dark, so take away what shines.
  a: About 1.9 × 10¹¹ solar masses in all, of which about 0.8 × 10¹¹ is unseen
  check: 'From θ ≈ [[2R_{s}|b]]: R_{s} = [[1.5|206,265]] × [[1.543 × 10¹⁷ km|2]] ≈ 5.61 × 10¹¹ km, and 5.61 × 10¹¹ ÷ 2.95 ≈ 1.90 × 10¹¹ solar masses. Of these, 1.1 × 10¹¹ shine and 0.8 × 10¹¹ do not.'
```

## Flash cards

```quarry-flash
- id: astronomy/galaxies-and-cosmology/general-relativity-and-lensing/flash/what-does-the-equivalence-principle-say
  q: What does the equivalence principle say?
  a: No test inside a small cabin, where gravity is the same from wall to wall, can tell standing in gravity from gaining speed at the same rate in a rocket.
- id: astronomy/galaxies-and-cosmology/general-relativity-and-lensing/flash/which-clock-runs-slower-one-in
  q: Which clock runs slower, one in a valley or one on a mountain?
  a: The one in the valley. Time runs slower lower down.
- id: astronomy/galaxies-and-cosmology/general-relativity-and-lensing/flash/einstein-ring
  q: Einstein ring
  a: Light that would have missed us is bent inward on every side, so the far galaxy appears as a circle of light around the near one.
- id: astronomy/galaxies-and-cosmology/general-relativity-and-lensing/flash/why-can-lensing-find-matter-that
  q: Why can lensing find matter that gives off no light?
  a: The bending depends on all the mass, seen or unseen.
```
