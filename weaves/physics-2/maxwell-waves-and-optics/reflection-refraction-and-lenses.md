---
id: "08f546b7-ee1b-54d5-9b19-3193ab95364b"
slug: reflection-refraction-and-lenses
title: Reflection, Snell, and lenses
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/maxwell-waves-and-optics/reflection-refraction-and-lenses
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Reflection, Snell, and lenses

## In plain words

Look into a shop window in daylight. You see the goods inside, and your own face too. At the glass some light turns back, and some goes through. What turns back leaves at the same slant at which it came. What goes in at a slant changes its direction, because light is slower in glass than in air. This change is **refraction**. Curve the glass, and it can bend all the light from one point so that it meets again in one point. That is what a lens does, and there it makes an image. A curved mirror does the same by reflection. All this holds as long as the glass is much wider than the waves of light, about 500 nm. Then light travels in straight rays.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - -5
    - 5
    - 0
    - 0
    - "1"
  - - 0
    - 0
    - 5
    - 5
    - "2"
  - - 0
    - 0
    - 3.14
    - -5
    - "3"
  guides: []
  angle: []
caption: Light from the upper left (1) meets water at 45° from the normal. One part goes back at 45°, on the other side of the normal (2). The other part goes on in the water, at 32° from the normal (3). The level line is the surface, and the upright line is the normal.
```

![1 from (−5, 5) to (0, 0). 2 from (0, 0) to (5, 5). 3 from (0, 0) to (3.14, −5).](./assets/diagrams/reflection-refraction-and-lenses-picture-1.svg)

## Why it works

At a surface the crests of the wave on both sides have to meet without a break. In glass light is slower, and its frequency is the same, so its crests are closer together. They can match the crests outside only if they stand at another slant. So the ray turns. Measured along the surface, the crests are [[λ|sin θ]] apart, and this has to be one number on both sides: [[λ_{1}|sin θ_{1}]] = [[λ_{2}|sin θ_{2}]]. With λ = [[λ_{0}|n]] this is n_{1} sin θ_{1} = n_{2} sin θ_{2}. The reflected wave stays in the first medium, with the same λ, and so its angle is the same.

## The rule

The **refractive index** of a clear material is n = [[c|v]], where v is the speed of light in it. It is about 1.00 for air, 1.33 for water and 1.5 for common glass.
Reflection: the ray leaves at the angle at which it came, θ_{r} = θ_{i}. Refraction, by Snell's law: n_{1} sin θ_{1} = n_{2} sin θ_{2}. All these angles are measured from the normal.
Thin lenses and spherical mirrors, for rays close to the axis: [[1|f]] = [[1|d_{o}]] + [[1|d_{i}]] and m = [[h_{i}|h_{o}]] = −[[d_{i}|d_{o}]]. The focal length f is positive for what gathers light: a converging lens, or a concave mirror, hollow like the inside of a spoon. It is negative for what spreads light: a diverging lens, or a convex mirror, which bulges like the back of a spoon. For a mirror with the radius R its size is [[R|2]].

## How to do it

1. Draw the normal first, at a right angle to the surface, and measure each angle from it.
2. Into a higher n a slanted ray bends toward the normal. Into a lower n it bends away from it, if it gets out at all. A ray along the normal goes straight on.
3. Write f with its sign. In air, a glass lens that is thicker in the middle than at the edge gathers light, and one that is thinner in the middle spreads it.
4. Solve for the image: [[1|d_{i}]] = [[1|f]] − [[1|d_{o}]], with all lengths in one unit. If the right side is 0, no image forms at any finite distance.
5. Read the signs. For a real object, a positive d_{i} is a real image, upside down. A negative d_{i} is a virtual one, upright.

## Table

```quarry-table
head:
- A real object, and where it stands
- f
- d_{i}
- The image
rows:
- - Converging lens or concave mirror, d_{o} larger than f
  - positive
  - positive
  - real, upside down
- - Converging lens or concave mirror, d_{o} equal to f
  - positive
  - none
  - 'none: the rays leave parallel'
- - Converging lens or concave mirror, d_{o} smaller than f
  - positive
  - negative
  - virtual, upright, larger
- - Diverging lens or convex mirror, any d_{o}
  - negative
  - negative
  - virtual, upright, smaller
- - Flat mirror, any d_{o}
  - infinite
  - −d_{o}
  - virtual, upright, the same size
```

## Worked example

```quarry-example
id: physics-2/maxwell-waves-and-optics/reflection-refraction-and-lenses/example
title: One lens, two images
q: A converging lens has f = 20 cm. An arrow 4.0 cm tall stands first 30 cm and then 10 cm in front of it. Where is the image each time, how tall is it, and is it real?
steps:
- do: 'At 30 cm: [[1|d_{i}]] = [[1|20]] − [[1|30]] = [[3 − 2|60]] = [[1|60]], so d_{i} = 60 cm.'
  because: A converging lens has a positive f, and both lengths are in centimeters.
- do: m = −[[60|30]] = −2.0, so the image is 8.0 cm tall and upside down.
  because: m = −[[d_{i}|d_{o}]]. The minus sign says upside down. The positive d_{i} says real.
- do: 'At 10 cm: [[1|d_{i}]] = [[1|20]] − [[1|10]] = −[[1|20]], so d_{i} = −20 cm.'
  because: The arrow stands inside the focal length. The light does not meet behind the lens, so the image is virtual.
- do: m = −[[−20|10]] = +2.0, so the image is 8.0 cm tall and upright.
  because: Two minus signs make a plus. This is how a magnifying glass works.
a: |-
  At 30 cm: 60 cm behind the lens, 8.0 cm tall, upside down, real
  At 10 cm: 20 cm from the lens on the arrow's side, 8.0 cm tall, upright, virtual
check: 'Forward: [[1|30]] + [[1|60]] = [[3|60]] = [[1|20]], and [[1|10]] − [[1|20]] = [[1|20]]. Both give f = 20 cm. In both cases the image is twice as far from the lens as the arrow, so it has to be twice as tall.'
visual:
  kind: value_rows
  params:
    headings:
    - Arrow at
    - Image at
    - Kind
    rows:
    - - "30 cm"
      - "+60 cm"
      - real, m = −2
    - - "10 cm"
      - −20 cm
      - virtual, m = +2
    focus: []
  caption: Outside the focal length of 20 cm the image is real. Inside it is virtual.
```

## The trap

Giving [[1|d_{i}]] as the answer. In the example [[1|20]] − [[1|30]] ≈ 0.017, and that is one divided by the distance. Turn the fraction over at the end: the image stands at 60 cm.

## Other ways to see it

```quarry-ways
- label: From two pairs of triangles
  text: Draw an object, a converging lens and a real image. The ray through the center of the lens makes two triangles of the same shape. So in size [[h_{i}|h_{o}]] = [[d_{i}|d_{o}]]. The ray that comes in at the height of the tip, parallel to the axis, bends through the far focal point. It makes two more, and they give [[h_{i}|h_{o}]] = [[d_{i} − f|f]]. Set the two equal and divide by d_{i}. What is left is [[1|d_{o}]] = [[1|f]] − [[1|d_{i}]], the equation of the lens.
- label: With three rays
  text: Draw three rays from the tip of the object to a thin converging lens. One comes in parallel to the axis and bends through the far focal point. One goes straight on through the center of the lens. One comes along a line through the near focal point and leaves parallel to the axis. If the object stands beyond the focal point, they meet at the tip of a real image. If it stands inside, they spread behind the lens. Trace them back, and they meet at the tip of a virtual one.
- label: As a fan of colors
  text: Sunlight holds all visible wavelengths, from violet to red. In glass the index is a little larger for violet than for red, so violet turns a little more at each face of a prism. The colors leave the prism side by side, as a fan from red to violet. Drops of water do the same in a rainbow.
```

## Going further

```quarry-parts
- title: When no light gets out
  plain: Look up at a slant from under water, and the surface can be a perfect mirror. Light that goes from water toward air bends away from the normal. Make its angle in the water larger, and the ray outside comes closer and closer to the surface. At one angle it runs along the surface. This is the **critical angle** θ_{c}. At any larger angle there is no way out, and all of the light is reflected. A glass fiber carries the light pulses of a computer network in this way. The light meets the wall of the core at such large angles that it stays inside for many kilometers.
  facts:
  - 'The light has to come from the medium with the higher index: n_{1} > n_{2}.'
  - sin θ_{c} = [[n_{2}|n_{1}]], because at θ_{c} the angle outside is 90°, and its sine is 1.
- title: Real images and virtual images
  plain: 'Rays that come in parallel to the axis of a converging lens meet at one point behind it, the focal point, at the distance f. Never look at the Sun through a lens: its light would burn your eye. Now put an object in front of the lens, farther away than f. The light from each of its points meets again behind the lens and makes a **real image**, which you can catch on a screen. Move the object closer than f, and its light spreads on behind the lens and never meets. To an eye there it seems to come from a larger object farther back. This is a **virtual image**, and no screen can catch it. The lens is a magnifying glass now.'
  facts:
  - A positive d_{i} means a real image. It lies behind a lens, or in front of a mirror.
  - A negative d_{i} means a virtual image. It lies on the object's side of a lens, or behind a mirror.
  - Of a real object, a diverging lens or a convex mirror makes a virtual image, upright and smaller.
```

## Common mistakes

```quarry-counter
- wrong: Light that goes from air into glass is totally reflected if its angle is large enough.
  why: Going into the higher index it bends toward the normal, so there is always a way in. A sine of [[1.5|1.0]] belongs to no angle.
  right: Total internal reflection needs light that comes from the medium with the higher index.
- wrong: Cover the lower half of a camera's lens, and the lower half of the picture goes dark.
  why: Each point of the scene sends light through all parts of the lens. The open half alone can bring it together.
  right: The whole picture stays, and it gets darker.
```

## Tips

- Opticians give the strength of a lens in diopters, [[1|f]] with f in meters. A lens of −2.0 diopters has f = −0.50 m and helps nearsighted eyes.
- With two lenses in a row, the image of the first is the object of the second. Its distance from the second lens is the gap between the lenses minus the first d_{i}. The two magnifications multiply.

## Reminders

```quarry-remind
- skill: Wave speed, frequency, and nanometers
  text: In a medium with the index n light travels at [[c|n]]. Its frequency stays, and its waves are [[λ_{0}|n]] long.
- skill: Maxwell's equations and light
  text: Light is a wave of an electric and a magnetic field. In empty space it travels at c ≈ 3.00 × 10^{8} m/s.
```

## Practice ladder

```quarry-ladder
- id: physics-2/maxwell-waves-and-optics/reflection-refraction-and-lenses/ladder/1
  title: 'Rung 1: into the water'
  q: A narrow beam of light in air meets a calm water surface at 45.0° from the normal. The water has n = 1.33. At what angle does the beam go on, and how fast is the light in the water?
  steps:
  - do: "1.00 × sin 45.0° = 1.33 × sin θ_{2}, so sin θ_{2} = [[0.7071|1.33]] ≈ 0.5317 and θ_{2} ≈ 32.1°."
    because: Snell's law. Water has the higher index, so the beam should bend toward the normal, and it does.
  - do: v = [[c|n]] = [[3.00 × 10^{8}|1.33]] ≈ 2.26 × 10^{8} m/s.
    because: n = [[c|v]], solved for v.
  a: "32.1° from the normal\n2.26 × 10^{8} m/s"
  check: 'The sines should be to each other as the speeds are: [[sin 32.1°|sin 45.0°]] ≈ 0.752, and [[2.26|3.00]] ≈ 0.753. Both are close to [[1|1.33]] ≈ 0.752.'
- id: physics-2/maxwell-waves-and-optics/reflection-refraction-and-lenses/ladder/2
  title: 'Rung 2: the wall of a fiber'
  q: The core of a glass fiber has n = 1.50, and the glass around it has n = 1.44. Light in the core meets the wall between them. What is the critical angle there?
  steps:
  - do: sin θ_{c} = [[n_{2}|n_{1}]] = [[1.44|1.50]] = 0.960.
    because: At the critical angle the ray outside runs along the wall, at 90° from the normal, and sin 90° = 1.
  - do: θ_{c} ≈ 73.7°.
    because: It is the angle whose sine is 0.960. Light that meets the wall at a larger angle stays in the core.
  a: "73.7° from the normal"
  check: Try both sides of it in Snell's law. At 73° the sine outside is [[1.50 × sin 73°|1.44]] ≈ 0.996, so a ray gets out, at about 85°. At 74° it would have to be about 1.001, and no angle has such a sine.
- id: physics-2/maxwell-waves-and-optics/reflection-refraction-and-lenses/ladder/3
  title: 'Rung 3: a lens that spreads light'
  q: A lens with f = −15 cm stands 30 cm from a printed letter. Where is the image of the letter, how large is it, and is it real?
  steps:
  - do: '[[1|d_{i}]] = [[1|−15]] − [[1|30]] = −[[2|30]] − [[1|30]] = −[[1|10]], so d_{i} = −10 cm.'
    because: The focal length of a diverging lens goes in with its minus sign.
  - do: m = −[[−10|30]] = +[[1|3]].
    because: m = −[[d_{i}|d_{o}]]. The plus sign says upright.
  a: "10 cm from the lens, on the letter's side\nA third as large, and upright\nVirtual"
  check: 'Forward: [[1|30]] − [[1|10]] = −[[2|30]] = −[[1|15]], and that is one divided by the given f, −15 cm. And it has to be like this: a diverging lens makes a virtual, upright, smaller image of any real object.'
```

## Flash cards

```quarry-flash
- id: physics-2/maxwell-waves-and-optics/reflection-refraction-and-lenses/flash/1
  q: Light goes at a slant from air into glass. Which way does it bend?
  a: Toward the normal, because glass has the higher index.
- id: physics-2/maxwell-waves-and-optics/reflection-refraction-and-lenses/flash/2
  q: Which two things does total internal reflection need?
  a: Light that comes from the medium with the higher index, and an angle from the normal larger than θ_{c}, where sin θ_{c} = [[n_{2}|n_{1}]].
- id: physics-2/maxwell-waves-and-optics/reflection-refraction-and-lenses/flash/3
  q: For a real object, d_{i} comes out positive and m negative. What kind of image is it?
  a: A real one, upside down.
- id: physics-2/maxwell-waves-and-optics/reflection-refraction-and-lenses/flash/refraction
  q: refraction
  a: What goes in at a slant changes its direction, because light is slower in glass than in air. This change is refraction.
- id: physics-2/maxwell-waves-and-optics/reflection-refraction-and-lenses/flash/refractive-index
  q: refractive index
  a: The refractive index of a clear material is n = [[c|v]], where v is the speed of light in it.
```

## More pictures

```quarry-visuals
- kind: explorer
  name: unit-circle
  params:
    deg: 30
  caption: 'Snell''s law compares the sines of two angles, not the angles. Go from 30° to 60°: the angle doubles, but its sine grows only from 0.50 to about 0.87.'
```

![point on the unit circle](./assets/diagrams/reflection-refraction-and-lenses-picture-2.svg)
