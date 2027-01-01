---
id: "14c81a2d-36b0-526e-b73c-ebb648c5fdd9"
slug: telescopes-and-observations
title: Telescopes and observations
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/sky-orbits-and-telescopes/telescopes-and-observations
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Telescopes and observations

## In plain words

Put buckets out in the rain, and a wide one catches more than a narrow one. A telescope is a bucket for light. Your eye takes light in through an opening a few millimeters wide. A telescope takes it in through a lens or a mirror that may be meters wide, and brings it all together in one small image. That is its first job, and it lets you see faint things. Its second job is to keep apart what lies close together in the sky, so that two stars do not run into one blur. Both jobs depend on the width of the opening, the **aperture**. Making things look bigger matters least: a blur made bigger is a bigger blur.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Smallest angle told apart (″)
    data:
      values:
      - D: 0.07
        a: 1.977
      - D: 0.08
        a: 1.73
      - D: 0.1
        a: 1.384
      - D: 0.12
        a: 1.153
      - D: 0.15
        a: 0.923
      - D: 0.2
        a: 0.692
      - D: 0.25
        a: 0.554
      - D: 0.3
        a: 0.461
      - D: 0.4
        a: 0.346
      - D: 0.5
        a: 0.277
      - D: 0.75
        a: 0.185
      - D: 1
        a: 0.138
      - D: 1.5
        a: 0.092
      - D: 2
        a: 0.069
    layer:
    - mark: line
      encoding:
        x:
          field: D
          type: quantitative
          title: Width of the mirror (m)
          scale:
            domain:
            - 0
            - 2
        "y":
          field: a
          type: quantitative
          title: Smallest angle (″)
          scale:
            domain:
            - 0
            - 2
    - mark:
        type: rule
        strokeDash:
        - 4
        - 3
      data:
        values:
        - a: 0.8
      encoding:
        "y":
          field: a
          type: quantitative
    - mark: text
      data:
        values:
        - D: 1.45
          a: 0.8
          label: blur of the air
        - D: 1.5
          a: 0.092
          label: mirror alone
      encoding:
        x:
          field: D
          type: quantitative
        "y":
          field: a
          type: quantitative
        text:
          field: label
caption: The smallest angle a telescope can tell apart in green light of 550 nm, against the width of its mirror. The dashed line at 0.8″ is a usual blur of the air on a good mountain. Up to about 17 cm of width the mirror sets the limit. Beyond that the air does, unless the telescope corrects for it.
```

![Smallest angle told apart (″). Smallest angle (″) by Width of the mirror (m). From 1.977 at 0.07 down to 0.069 at 2. A dashed line at 0.8. Marked: blur of the air and mirror alone.](./assets/diagrams/telescopes-and-observations-picture-1.svg)

## Why it works

The first job goes with area: a round mirror D wide has an area of [[π|4]]D², so twice the width collects 4 times the light. The second job has a limit set by light itself. A wave that comes through an opening spreads a little, and this is called **diffraction**. Even a perfect mirror turns a star into a small spot. A wide opening spreads the wave less, and a long wave spreads more, so the angle goes as [[λ|D]]. For a round opening two equal stars can be told apart at 1.22 × [[λ|D]] radians. One radian is 206,265 arcseconds, and 1.22 × 206,265 ≈ 2.52 × 10⁵.

## The rule

Light collected goes as D², where D is the width of the mirror or lens. The smallest angle that one round mirror or lens can tell apart is θ ≈ 2.52 × 10⁵ × [[λ|D]] arcseconds, with λ and D in the same unit. On the ground the air adds its own blur. A small θ is a sharp view.

## How to do it

1. For light, divide the two widths and square the result.
2. For sharpness, write λ and D both in meters, divide, and multiply by 2.52 × 10⁵.
3. Compare θ with the blur of the air, about 0.5″ to 2″. Without correction, the larger of the two sets the limit. If they are about equal, they add up to a blur somewhat larger than either.
4. For several dishes joined together, use 2.06 × 10⁵ × [[λ|B]] with the baseline B.
5. Ask last whether the light gets through the air at all. If not, the telescope has to go to space.

## Table

```quarry-table
head:
- Kind of light
- Does it get through the air?
- Where the telescopes stand
rows:
- - Radio, from about 1 cm to 10 m
  - Yes, even through most clouds
  - On the ground
- - Microwaves
  - In part
  - On high, dry ground and in space
- - Infrared
  - Only in some bands of wavelength
  - On high, dry mountains and in space
- - Visible
  - Yes, when the sky is clear
  - On the ground and in space
- - Ultraviolet
  - Only the waves closest to visible light
  - Mostly in space
- - X-rays and gamma rays
  - "No"
  - In space. Some telescopes on the ground catch the flashes that the strongest gamma rays make in the air.
```

## Worked example

```quarry-example
id: astronomy/sky-orbits-and-telescopes/telescopes-and-observations/example
title: A garden telescope and a big one
q: An amateur has a mirror 0.20 m wide, and an observatory has one 4.0 m wide. How many times as much light does the big one collect? What is the smallest angle for each in green light, 550 nm, if the air is left out? What does a night with a blur of 0.8″ do to the two?
steps:
- do: 'Light: ([[4.0|0.20]])² = 20² = 400.'
  because: The area goes as the square of the width.
- do: 'Small mirror: 2.52 × 10⁵ × [[5.50 × 10⁻⁷|0.20]] ≈ 0.69″.'
  because: "550 nm = 5.50 × 10⁻⁷ m, so both lengths are in meters."
- do: 'Large mirror: 0.69″ ÷ 20 ≈ 0.035″.'
  because: The angle goes as 1 divided by the width, and it is 20 times as wide.
- do: The air's 0.8″ is larger than both, so neither shows detail finer than about 0.8″.
  because: The larger blur sets the limit, unless the telescope corrects for the air. In the small one its own 0.69″ comes on top, so it does a little worse than that.
a: "400 times as much light\n0.69″ and 0.035″ without the air\non that night neither shows detail finer than about 0.8″"
check: 'Areas: π × 0.10² ≈ 0.0314 m² and π × 2.0² ≈ 12.57 m², 400 times as much. Angles: 2.52 × 10⁵ × 5.50 × 10⁻⁷ = 0.1386, and 0.1386 ÷ 0.20 ≈ 0.69″ and 0.1386 ÷ 4.0 ≈ 0.035″, both smaller than 0.8″.'
```

## The trap

Dividing nanometers by meters. For 550 nm and 0.20 m, 550 ÷ 0.20 = 2,750 gives an angle of many full turns. Write 5.50 × 10⁻⁷ m first. For visible light and a mirror wider than a hand, the answer must come out near an arcsecond or below.

## Other ways to see it

```quarry-ways
- label: Headlights on a dark road
  text: A car far away at night shows one light. As it comes nearer, the light splits into two headlights. The angle between them has become large enough for your eye. **Angular resolution** is the smallest angle at which two lights still look like two. A sharper telescope has a smaller number.
- label: Waves in step
  text: Light from a star reaches the whole mirror in step, and at the center of the image all of it adds up. A little to the side, waves from one edge have farther to go than waves from the other, get out of step and cancel. The wider the mirror, the smaller the sideways move that does this, and the smaller the spot.
```

## Going further

```quarry-parts
- title: Lens or mirror
  plain: A **refractor** collects light with a lens, which bends it. A **reflector** collects light with a curved mirror. All large telescopes for visible light built in the last hundred years are reflectors, for reasons that have to do with glass.
  facts:
  - A lens bends blue light more than red, so the colors do not meet in one point and bright stars get colored edges. A mirror sends all colors the same way.
  - Light has to go through a lens, so it can be held only at its rim, and a heavy lens sags. The largest working refractor has a lens about 1 meter wide. It stands at Yerkes Observatory, opened in 1897.
  - A mirror can be held from behind and put together from many pieces. The Extremely Large Telescope in Chile is designed with a mirror 39 meters wide made of 798 pieces.
- title: When the air blurs the view
  plain: Warm and cool air keep mixing above you, and each pocket of air bends light a little differently. Stars twinkle, and in a telescope they swell to a blur about half an arcsecond to 2 arcseconds wide. Astronomers call this blur the **seeing**. It does not get better with a wider mirror.
  facts:
  - '**Adaptive optics** measures how the air bends the light, on a bright star or on a spot that a laser makes high in the air, and reshapes a small flexible mirror hundreds of times a second to undo it.'
  - A telescope in space has no air in front of it. The Hubble Space Telescope, 2.4 meters wide, can tell apart about 0.05″.
- title: Many dishes as one
  plain: Radio waves are long, so even a large dish sees only a coarse picture. The way out is to use several dishes at once and combine their signals. Such a set is an **interferometer**. It tells apart angles about as small as one dish could that was as wide as the distance between the outermost dishes, the **baseline**.
  facts:
  - For dishes joined over a baseline B the smallest angle is about [[λ|B]] radians, which is 2.06 × 10⁵ × [[λ|B]] arcseconds. The factor 1.22 belongs to one round opening and drops out.
  - Two dishes sharpen the view only along the line between them, and B counts as the source sees it. So large sets have many dishes, spread in several directions.
  - The set collects only as much light as its dishes together. It gains sharpness, not brightness.
  - The ALMA dishes in Chile can be spread over 16 km and work as one telescope of that width.
```

## Common mistakes

```quarry-counter
- wrong: Space telescopes see better because they are closer to the stars.
  why: An orbit 500 km up brings a telescope nearer to the closest star by about one part in 80 billion.
  right: They see better because no air blurs or swallows the light.
- wrong: With a stronger eyepiece any telescope shows any detail.
  why: An eyepiece makes the image larger. Detail that the mirror and the air have blurred is already lost in it.
  right: For finer detail you need a wider mirror, a shorter wavelength or steadier air.
```

## Tips

- For green light, 0.14″ divided by the width in meters gives the smallest angle.
- Never point a telescope or binoculars at the Sun unless a filter made for the Sun covers the front. Without it the light injures the eye at once.

## Reminders

```quarry-remind
- skill: Light, blackbodies, and spectra
  text: The temperature of a source sets the light it shines in. A blackbody at 30 K, as cold as the dust between the stars, peaks near 0.1 mm, in the infrared. One at 10 million K would peak near 0.3 nm, in X-rays. So no single telescope sees everything.
- skill: Degrees, arcminutes, and arcseconds
  text: "1° = 60′ = 3,600″. An arcsecond is the width of a small coin seen from about 4 km away."
```

## Practice ladder

```quarry-ladder
- id: astronomy/sky-orbits-and-telescopes/telescopes-and-observations/ladder/rung-1-better-than-the-eye
  title: 'Rung 1: better than the eye'
  q: In the dark the opening of your eye is about 6 mm wide. How many times as much light does a telescope 15 cm wide take in?
  steps:
  - do: "15 cm = 150 mm, and 150 ÷ 6 = 25."
    because: Both widths must be in the same unit.
  - do: "25² = 625."
    because: Light goes as the area, the square of the width.
  a: "625 times as much"
  check: 'Areas: π × 75² ≈ 17,671 mm² and π × 3² ≈ 28.27 mm², and 17,671 ÷ 28.27 ≈ 625.'
- id: astronomy/sky-orbits-and-telescopes/telescopes-and-observations/ladder/rung-2-less-waiting
  title: 'Rung 2: less waiting'
  q: A telescope 2.0 m wide needs 45 minutes to collect enough light from a faint galaxy. How long does one 6.0 m wide need for the same amount?
  steps:
  - do: ([[6.0|2.0]])² = 9.
    because: It is 3 times as wide, so it collects 9 times as much light each minute.
  - do: "45 min ÷ 9 = 5 min."
    because: Nine times as fast means a ninth of the time.
  a: "5 minutes"
  check: 'Width squared times minutes gives the light: 2.0² × 45 = 180 and 6.0² × 5 = 180.'
- id: astronomy/sky-orbits-and-telescopes/telescopes-and-observations/ladder/rung-3-webb-in-the-infrared
  title: 'Rung 3: Webb in the infrared'
  q: The James Webb Space Telescope has a mirror 6.5 m wide. What is the smallest angle it can tell apart in infrared light of 2,000 nm?
  steps:
  - do: "2,000 nm = 2.0 × 10⁻⁶ m."
    because: Meters over meters, so the units cancel.
  - do: θ = 2.52 × 10⁵ × [[2.0 × 10⁻⁶|6.5]] ≈ 0.078″.
    because: "2.52 × 10⁵ × 2.0 × 10⁻⁶ = 0.504, and 0.504 ÷ 6.5 ≈ 0.078. There is no air in space to add a blur."
  a: about 0.078″
  check: 'Against the 4.0 m mirror of the worked example the wave is 2,000 ÷ 550 ≈ 3.64 times as long and the mirror 1.625 times as wide: 0.0347″ × 3.64 ÷ 1.625 ≈ 0.078″.'
- id: astronomy/sky-orbits-and-telescopes/telescopes-and-observations/ladder/rung-4-a-coarse-ear
  title: 'Rung 4: from one dish to many'
  q: A radio dish is 64 m wide and receives waves 21 cm long. What is its smallest angle? At that wavelength, how far apart must two joined dishes stand to tell apart two sources 1.0″ from each other, in the direction of the line between the dishes?
  steps:
  - do: θ = 2.52 × 10⁵ × [[0.21|64]] ≈ 827″.
    because: "21 cm = 0.21 m."
  - do: "827″ ÷ 60 ≈ 13.8′, nearly half the width of the Moon."
    because: "60 arcseconds make 1 arcminute, and the Moon is about 31′ wide."
  - do: 'Baseline: B = 2.06 × 10⁵ × [[0.21 m|1.0]] ≈ 43,300 m, about 43 km.'
    because: Solve θ = 2.06 × 10⁵ × [[λ|B]] for B. Here the source stands at a right angle to the line between the dishes, so B is their full distance.
  a: |-
    about 827″, or 13.8′
    about 43 km apart
  check: One round dish 43.3 km wide would reach 827″ × 64 ÷ 43,300 ≈ 1.22″. Without the factor 1.22 for a round opening that is 1.0″.
```

## Flash cards

```quarry-flash
- id: astronomy/sky-orbits-and-telescopes/telescopes-and-observations/flash/a-mirror-is-5-times-as
  q: A mirror is 5 times as wide as another. How much more light does it collect, and how does its smallest angle compare?
  a: "25 times as much light, and an angle a fifth as large."
- id: astronomy/sky-orbits-and-telescopes/telescopes-and-observations/flash/why-are-large-telescopes-built-with
  q: Why are large telescopes built with mirrors and not with lenses?
  a: A mirror sends all colors the same way and can be held from behind. A lens spreads the colors and sags, because it can be held only at its rim.
- id: astronomy/sky-orbits-and-telescopes/telescopes-and-observations/flash/what-does-joining-radio-dishes-far
  q: What does joining radio dishes far apart improve, and what does it not?
  a: It improves sharpness, which follows the baseline. The light collected is only that of the dishes together.
- id: astronomy/sky-orbits-and-telescopes/telescopes-and-observations/flash/diffraction
  q: Diffraction
  a: A wave that comes through an opening spreads a little, and this is called diffraction.
```
