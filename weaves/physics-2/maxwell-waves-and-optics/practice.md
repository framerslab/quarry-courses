---
id: "48e01884-6834-5fb3-ad51-e34f833a7e4d"
slug: practice
title: 'Maxwell, waves, and optics: practice'
version: "1.0.0"
contentType: exercise
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/maxwell-waves-and-optics
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Maxwell, waves, and optics: practice

## Worked examples

```quarry-examples
- id: physics-2/maxwell-waves-and-optics/example/soap-bubble-constructive
  title: A soap film that shines green
  q: White light falls straight on a soap film that has air on both sides. The film has n = 1.33. What is the smallest thickness at which it reflects green light of 532 nm most strongly?
  steps:
  - do: 'At the front the index goes up, 1.00 to 1.33, so this reflection flips. At the back it goes down, 1.33 to 1.00: no flip.'
    because: A wave that is reflected from a higher index turns upside down, which is a shift of half a wave.
  - do: The two waves are in step where 2nt = [[1|2]]λ_{0}, for the thinnest film.
    because: One flip puts them half a wave apart. The way through the film and back has to add another half.
  - do: t = [[λ_{0}|4n]] = [[532|4 × 1.33]] = 100 nm.
    because: Solve for t. It is a quarter of the wavelength in the film.
  a: "100 nm"
  check: In the film the waves are [[532|1.33]] = 400 nm long. The way there and back, 200 nm, is half of that. With the half from the flip it is one whole wave, so the two are in step. A thinner film adds less than half a wave, so this is the smallest thickness.
- id: physics-2/maxwell-waves-and-optics/example/telescope-rayleigh-resolution
  title: A telescope and the Moon
  q: A telescope in space has a mirror 2.40 m wide. What is the smallest angle between two points that it can show as two, in light of 500 nm? How far apart are two such points on the Moon, 3.84 × 10^{8} m away?
  steps:
  - do: θ_{min} = 1.22[[λ|D]] = 1.22 × [[5.00 × 10^{−7}|2.40]] ≈ 2.54 × 10^{−7} rad.
    because: The mirror is a round opening, so Rayleigh's rule gives the limit. In space no air blurs the picture.
  - do: s = Lθ_{min} = 3.84 × 10^{8} × 2.54 × 10^{−7} ≈ 98 m.
    because: For so small an angle in radians, the distance between the points is the distance to them times the angle. The landers on the Moon are only a few meters wide, so they are far too small to show.
  a: "2.54 × 10^{−7} rad\nAbout 98 m"
  check: 'Back to the light: λ = [[sD|1.22L]] = [[98 × 2.40|1.22 × 3.84 × 10^{8}]] ≈ 5.0 × 10^{−7} m, the 500 nm of the question.'
```

## Traps

```quarry-traps
- Thinking that E and B of a light wave take turns. They stand at a right angle in space, but they rise and fall together.
- Using cos² θ for unpolarized light. The first ideal polarizer lets half of it through.
- Measuring the angles of Snell's law from the surface. They are measured from the normal.
- Writing a positive focal length for a diverging lens or a convex mirror. Theirs is negative.
- Taking a sin θ = mλ of one slit for the bright bands. It marks the dark places.
- Counting only one face of a thin film. Each face can flip the wave that it reflects.
```

## Quick checks

```quarry-quick
- id: physics-2/maxwell-waves-and-optics/quick/1
  q: The electric field of a light wave in empty space has the peak 600 V/m. What is the peak of its magnetic field?
  a: "2.0 × 10^{−6} T, because [[600|3.00 × 10^{8}]] = 2.0 × 10^{−6}."
- id: physics-2/maxwell-waves-and-optics/quick/2
  q: A light beam falls straight on a black wall, and then on a perfect mirror. How do the two pressures compare?
  a: The mirror feels twice as much, [[2I|c]] and not [[I|c]], because the light is sent back and not only stopped.
- id: physics-2/maxwell-waves-and-optics/quick/3
  q: Light of 100 W/m² that swings upright meets an ideal polarizer whose axis is turned by 60°. How much gets through?
  a: "25 W/m², because cos 60° = 0.50 and 100 × 0.50² = 25."
- id: physics-2/maxwell-waves-and-optics/quick/4
  q: Diamond has n = 2.42. What is its critical angle against air?
  a: "24.4°, because sin θ_{c} = [[1.00|2.42]] ≈ 0.413."
- id: physics-2/maxwell-waves-and-optics/quick/5
  q: An object stands 40 cm in front of a converging lens with f = 20 cm. Where is its image, and what is it like?
  a: "40 cm behind the lens, because [[1|20]] − [[1|40]] = [[1|40]]. It is real, upside down and as large as the object."
- id: physics-2/maxwell-waves-and-optics/quick/6
  q: Can one diverging lens make a real image of a real object?
  a: No. With a negative f and a positive d_{o}, [[1|d_{i}]] = [[1|f]] − [[1|d_{o}]] is always negative.
- id: physics-2/maxwell-waves-and-optics/quick/7
  q: The distance between two slits is doubled. What happens to the spacing of the bright bands?
  a: It halves, because Δy ≈ [[λL|d]].
- id: physics-2/maxwell-waves-and-optics/quick/8
  q: What is at θ = 0 behind a single slit?
  a: The brightest place of all. The first dark places are at m = 1 and m = −1, one on each side.
- id: physics-2/maxwell-waves-and-optics/quick/9
  q: A telescope gets a mirror twice as wide. What happens to the smallest angle it can resolve?
  a: It halves, because θ_{min} ≈ 1.22[[λ|D]].
```
