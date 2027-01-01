---
id: "5e8a3452-1c8e-5471-be34-f0d1f8ab93ba"
slug: fluid-statics-and-dynamics
title: Fluid statics and dynamics
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/gravity-waves-fluids-and-heat/fluid-statics-and-dynamics
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Fluid statics and dynamics

## In plain words

Push a beach ball under water and it shoots back up. The water presses on it from all sides, and harder on its deep side than on its shallow side. What is left over is a push upward, called the **buoyant force**. It is as large as the weight of the water that the ball has pushed aside. Differences of pressure move water too. Where a full pipe gets narrower, the water runs faster, because in every second the same amount must get through a smaller gap. To speed water up, something has to push it forward: a higher pressure behind than ahead. So where a level pipe is narrow, the water runs faster and its pressure is lower.

## Picture

```quarry-visual
kind: labeled_schematic
params:
  template: free_body
  callouts:
  - x: 150
    "y": 28
    label: "107.8 N up"
  - x: 150
    "y": 172
    label: "98.0 N down"
  - x: 226
    "y": 100
    label: side push
  - x: 78
    "y": 100
    label: side push
caption: The pushes of water on a cube with sides of 0.10 m, its top 1.0 m below the surface. The side pushes cancel. The water under the cube pushes up with 107.8 N, the water above it pushes down with 98.0 N, and 9.8 N upward are left. That is the weight of 1 liter of water, the volume of the cube. These are the forces of the gauge pressure. The pressure of the air adds as much below as above, so it changes nothing.
```

![Free-body force diagram: side push points to the right, 98.0 N down points down, side push points to the left, 107.8 N up points up](./assets/diagrams/fluid-statics-and-dynamics-picture-1.svg)

## Why it works

Take the body away and fill its place with the same fluid. That fluid would stay at rest, so the fluid around it holds up exactly its weight. The surroundings press in the same way on whatever fills the place, so they push the body up equally hard. Now follow a small volume V along a pipe. The pressure behind does the work P_{1}V on it, because the force is P_{1}A and area times distance is V. The pressure ahead takes P_{2}V. The difference becomes kinetic and potential energy. Divide by V and you have pressure, [[1|2]]ρv² and ρgy. Bernoulli's equation is the work-energy theorem divided by volume.

## The rule

A fluid of density ρ_{f} at rest, which also reaches under a body, pushes it up with F_{B} = ρ_{f}V_{sub}g, where V_{sub} is the volume of the body that is under the surface. This is **Archimedes' principle**. In a stiff pipe that is always full, without branches or leaks, a liquid that keeps its density flows with A_{1}v_{1} = A_{2}v_{2}. This is the **continuity equation**. Here v is the speed of the liquid, taken as the same all across the pipe, and Av is the volume that passes each second. If the flow is steady, the density stays the same, friction can be left out and no pump stands in between, then along the path of the flow P_{1} + [[1|2]]ρv_{1}² + ρgy_{1} = P_{2} + [[1|2]]ρv_{2}² + ρgy_{2}. This is **Bernoulli's equation**. The pressures in it may both be gauge or both absolute.

## How to do it

1. For a body in a fluid, draw a free-body diagram: the weight mg down, F_{B} up, and any string or floor. A body that hangs in water from a string pulls on it with T = mg − F_{B}.
2. Take the density of the fluid and the volume under the surface for F_{B}. Take the density of the body for its weight.
3. For a flow, use A_{1}v_{1} = A_{2}v_{2} first. It gives the missing speed.
4. Then write Bernoulli's equation for two places on one path, and cross out what is the same at both: ρgy in a level pipe, P where both places are open to the air.

## Table

```quarry-table
head:
- Term
- What it is, for each cubic meter
- Where Bernoulli's equation holds, it grows when
rows:
- - P
  - Work that the pressure can do
  - the sum of the other two shrinks
- - '[[1|2]]ρv²'
  - Kinetic energy
  - the pipe gets narrower
- - ρgy
  - Potential energy
  - the pipe goes up
```

## Worked example

```quarry-example
id: physics-1/gravity-waves-fluids-and-heat/fluid-statics-and-dynamics/example
title: A narrow place in a pipe
q: Water runs at 1.5 m/s through a level pipe with an area of 12 cm². Farther on, the pipe narrows to 4.0 cm². The pressure in the wide part is 160 kPa. Find the speed and the pressure in the narrow part. Leave out friction.
steps:
- do: v_{2} = [[A_{1}v_{1}|A_{2}]] = [[12 × 1.5|4.0]] = 4.5 m/s.
  because: The same volume passes both places each second. The areas can stay in cm², because their units cancel.
- do: P_{1} − P_{2} = [[1|2]]ρ(v_{2}² − v_{1}²) = 500 × (20.25 − 2.25) = 9,000 Pa.
  because: The pipe is level, so ρgy is the same at both places and drops out.
- do: P_{2} = 160,000 − 9,000 = 151,000 Pa.
  because: The water is faster there, so the pressure is lower.
a: "4.5 m/s\n151 kPa"
check: 'Wide part: 160,000 + 500 × 1.5² = 161,125 Pa. Narrow part: 151,000 + 500 × 4.5² = 161,125 Pa.'
```

## The trap

Putting the density of the body into F_{B}. The push comes from the fluid, so ρ_{f} is the fluid's density. And only the part under the surface counts, so for a floating body V_{sub} is smaller than its whole volume.

## Other ways to see it

```quarry-ways
- label: With numbers, face by face
  text: Sink a cube with sides of 0.10 m until its top is 1.0 m deep. Each face has 0.010 m². The gauge pressure is 9,800 Pa on the top and 10,780 Pa on the bottom, so the water pushes down with 98.0 N and up with 107.8 N. Sink it ten meters deeper and both grow by the same 980 N. The difference stays 9.8 N.
- label: As a river
  text: Take a river that neither rises nor falls, with no stream joining it. In every second, as much water must pass through its narrow, shallow stretch as through its wide, deep one. It can do that only by running faster in the narrow one. Wide and deep means slow, narrow and shallow means fast.
- label: Ride along with a drop
  text: Travel with one drop through a level pipe that gets narrow and then wide again. On the way out of the narrow part you slow down. Something must be holding you back, so the pressure ahead of you is now higher than the pressure behind. That is how the pressure climbs again after a narrow place. Where the pipe has its old width, you have your old speed, and without friction the pressure has its old value.
```

## Going further

```quarry-parts
- title: Floating and sinking
  plain: Hold a body under water and let go. If it is denser than water, its weight wins and it sinks. If it is less dense, it rises, and part of it comes out. It bobs until the water has slowed it down, and comes to rest where the water it still pushes aside weighs as much as the whole body.
  facts:
  - A body that floats at rest, held up by the fluid alone, has ρ_{f}V_{sub}g = mg, so the part under the surface is [[V_{sub}|V]] = [[ρ_{body}|ρ_{f}]].
  - Ice has [[917|1,025]] ≈ 0.89 of the density of seawater. So about nine tenths of an iceberg is under water.
  - Count the hollow parts too. A steel ship floats because hull and air together are less dense than water.
  visual:
    kind: fntable
    params:
      in: density
      out: under water
      x:
      - 250
      - 500
      - 560
      - 917
      - 1000
      "y":
      - "25%"
      - "50%"
      - "56%"
      - "91.7%"
      - "100%"
    caption: 'Bodies of different density, in kg/m³, let go in fresh water, and how much of each is under water. The last one is as dense as the water: it stays wholly under and neither rises nor sinks.'
  example:
    id: physics-1/gravity-waves-fluids-and-heat/fluid-statics-and-dynamics/parts/floating-and-sinking/example
    title: A swimming platform
    q: A swimming platform of solid wood is 2.5 m long, 2.0 m wide and 0.25 m thick. Its wood has a density of 560 kg/m³, and it floats flat on a lake. How deep does it sit? By this sum, how many people of 70 kg each could it carry, spread evenly, before its top goes under?
    steps:
    - do: The fraction under water is 560 ÷ 1,000 = 0.56, so the platform sits 0.56 × 0.25 = 0.14 m deep.
      because: The platform is a flat box, so the depth under water goes with the volume under water.
    - do: V = 2.5 × 2.0 × 0.25 = 1.25 m³. The platform has a mass of 560 × 1.25 = 700 kg.
      because: Mass is density times volume.
    - do: With its top level with the water, it pushes aside 1,000 × 1.25 = 1,250 kg of water. So it can carry 1,250 − 700 = 550 kg.
      because: It floats as long as the water it can push aside has at least the mass of platform and people together.
    - do: "550 ÷ 70 ≈ 7.9, so 7 people is the most."
      because: The eighth would bring the load to 560 kg, which is more than 550 kg. A real platform is kept well below such a limit.
    a: "0.14 m deep\n7 people"
    check: The 0.11 m above the water have a volume of 5.0 × 0.11 = 0.55 m³, room for 550 kg of water.
- title: Water from a hole
  plain: 'Picture an open barrel with a small hole in its side, below the water line. If friction is small, the water comes out as fast as if it had fallen freely from the surface to the hole. That is energy again: what the water at the top loses in height, the water in the jet has as speed.'
  facts:
  - The surface and the jet are both open to the air, and the surface hardly moves. Bernoulli's equation leaves ρgh = [[1|2]]ρv², so v = √{2gh}. This is Torricelli's law.
  - Here h is the depth of the hole below the surface, not its height above the ground.
  visual:
    kind: fntable
    params:
      in: h (m)
      out: v (m/s)
      x:
      - "0.1"
      - "0.4"
      - "0.9"
      - "1.6"
      "y":
      - "1.4"
      - "2.8"
      - "4.2"
      - "5.6"
    caption: The speed of the jet for holes at four depths. Four times as deep, twice as fast.
  example:
    id: physics-1/gravity-waves-fluids-and-heat/fluid-statics-and-dynamics/parts/water-from-a-hole/example
    title: A leak in a rain barrel
    q: A round hole with an area of 0.50 cm² opens in a wide rain barrel, 0.90 m below the water's surface. How fast does the water come out? About how long does it take to fill a 10 liter bucket, if the jet is as wide as the hole and the surface hardly sinks?
    steps:
    - do: v = √{2 × 9.8 × 0.90} = √{17.64} = 4.2 m/s.
      because: The barrel is wide, so its surface sinks very slowly.
    - do: Av = (0.50 × 10^{−4})(4.2) = 2.1 × 10^{−4} m³ each second.
      because: Area times speed is the volume that passes in one second. 1 cm² is 10^{−4} m².
    - do: t = [[0.010|2.1 × 10^{−4}]] ≈ 48 s.
      because: "10 liters are 0.010 m³."
    a: "4.2 m/s\nAbout 48 s"
    check: "2.1 × 10^{−4} m³ is 0.21 liters, and 0.21 × 48 ≈ 10 liters. From a sharp-edged hole the jet draws in to about 0.6 of the hole's area, so a real bucket takes a good deal longer."
```

## Common mistakes

```quarry-counter
- wrong: A stone that sinks deeper is pushed up harder.
  why: The pressure grows on the top and on the bottom by the same amount, so the difference stays as it was.
  right: Once it is wholly under water, the buoyant force is the same at every depth, as long as the density of the water is.
- wrong: In a narrow place the water is squeezed, so its pressure is higher there.
  why: Then the water would be pushed backward on its way in, and it would slow down. But it must speed up to get through.
  right: On a level pipe, faster water has the lower pressure.
```

## Tips

- Compare densities, not weights, to tell what floats. A heavy log floats and a light coin sinks.
- Half the width of a round pipe is a quarter of the area, and four times the speed.

## Reminders

```quarry-remind
- skill: Density, pressure, and depth
  text: 'In a fluid at rest the pressure grows by ρgh over a depth h: 9,800 Pa for each meter of fresh water.'
- skill: Conservation of mechanical energy
  text: 'What is lost in height comes back as speed: mgh = [[1|2]]mv². Divide by the volume and it reads ρgh = [[1|2]]ρv².'
```

## Practice ladder

```quarry-ladder
- id: physics-1/gravity-waves-fluids-and-heat/fluid-statics-and-dynamics/ladder/rung-1-a-stone-on-a-scale
  title: 'Rung 1: a stone on a scale'
  q: A stone of 3.0 kg with a volume of 0.0012 m³ hangs from a spring scale, wholly under water. What does the scale read?
  steps:
  - do: F_{B} = 1,000 × 0.0012 × 9.8 = 11.76 N.
    because: Use the density of the water and the volume of the stone.
  - do: T = 3.0 × 9.8 − 11.76 = 29.4 − 11.76 = 17.64 N.
    because: At rest, the scale and the water share the weight.
  a: About 17.6 N
  check: The stone pushes aside 1.2 kg of water, so the scale carries 3.0 − 1.2 = 1.8 kg, and 1.8 × 9.8 = 17.64 N.
- id: physics-1/gravity-waves-fluids-and-heat/fluid-statics-and-dynamics/ladder/rung-2-a-statue-in-two-liquids
  title: 'Rung 2: a statue in two liquids'
  q: A small stone statue reads 6.5 N on a spring scale in air and 4.0 N when it hangs wholly under water. What is the density of the stone? What would the scale read with the statue under oil of 900 kg/m³?
  steps:
  - do: In water F_{B} = 6.5 − 4.0 = 2.5 N.
    because: The water carries what the scale has lost. The push of the air is too small to matter.
  - do: '[[ρ_{body}|ρ_{water}]] = [[6.5|2.5]] = 2.6, so ρ_{body} = 2,600 kg/m³.'
    because: The weight is ρ_{body}Vg and the buoyant force is ρ_{water}Vg. Vg cancels.
  - do: In oil F_{B} = 0.90 × 2.5 = 2.25 N.
    because: The volume is the same, and the oil has 0.90 times the density of water.
  - do: The scale reads 6.5 − 2.25 = 4.25 N.
    because: The oil carries less than the water did, so more is left for the scale.
  a: "2,600 kg/m³\n4.25 N in oil"
  check: V = [[2.5|9,800]] ≈ 2.55 × 10^{−4} m³ and m = [[6.5|9.8]] ≈ 0.663 kg, so m ÷ V ≈ 2,600 kg/m³. In oil that volume pushes aside 2.55 × 10^{−4} × 900 ≈ 0.230 kg, which weighs 2.25 N, and 6.5 − 2.25 = 4.25 N.
- id: physics-1/gravity-waves-fluids-and-heat/fluid-statics-and-dynamics/ladder/rung-3-a-float-on-a-leash
  title: 'Rung 3: a float on a leash'
  q: A net float of 0.15 kg with a volume of 0.60 liters is tied to the bottom of a pond and is wholly under water. How hard does it pull on its string?
  steps:
  - do: F_{B} = 1,000 × 0.00060 × 9.8 = 5.88 N, and mg = 0.15 × 9.8 = 1.47 N.
    because: "1 liter is 0.001 m³."
  - do: F_{B} = mg + T, so T = 5.88 − 1.47 = 4.41 N.
    because: Here the string pulls down, on the same side as the weight.
  a: About 4.4 N
  check: The float pushes aside 0.60 kg of water and has 0.15 kg itself. The difference, 0.45 kg, weighs 4.41 N.
- id: physics-1/gravity-waves-fluids-and-heat/fluid-statics-and-dynamics/ladder/rung-4-a-nozzle
  title: 'Rung 4: a nozzle'
  q: Water flows at 1.2 m/s through a level hose 2.0 cm wide inside and leaves through a nozzle 0.80 cm wide. How fast is the jet, and what is the gauge pressure in the hose near the nozzle? Leave out friction.
  steps:
  - do: The areas are in the ratio ([[2.0|0.80]])² = 2.5² = 6.25, so v_{2} = 6.25 × 1.2 = 7.5 m/s.
    because: The area of a circle goes with the square of its width.
  - do: P_{1} = [[1|2]]ρ(v_{2}² − v_{1}²) = 500 × (56.25 − 1.44) = 27,405 Pa.
    because: The jet is open to the air, so its gauge pressure is 0.
  a: "7.5 m/s\nAbout 27.4 kPa"
  check: Straight up, a jet of 7.5 m/s could rise [[56.25|19.6]] ≈ 2.87 m. The hose has [[27,405 + 720|9,800]] ≈ 2.87 m of water to give, the same.
- id: physics-1/gravity-waves-fluids-and-heat/fluid-statics-and-dynamics/ladder/rung-5-down-the-hill
  title: 'Rung 5: down the hill'
  q: A pipe brings spring water down a hillside. At the top it has an area of 30 cm², a speed of 0.60 m/s and a gauge pressure of 20 kPa. At the bottom, 25 m lower, the area is 10 cm². What is the gauge pressure there? Leave out friction.
  steps:
  - do: v_{2} = [[30 × 0.60|10]] = 1.8 m/s.
    because: One third of the area, three times the speed.
  - do: P_{2} = P_{1} + ρg(y_{1} − y_{2}) + [[1|2]]ρ(v_{1}² − v_{2}²).
    because: This is Bernoulli's equation, solved for P_{2}.
  - do: P_{2} = 20,000 + 9,800 × 25 + 500 × (0.36 − 3.24) = 20,000 + 245,000 − 1,440 = 263,560 Pa.
    because: Going down adds pressure. Speeding up takes a little away.
  a: About 264 kPa
  check: 'Bernoulli''s sum in kPa, with y = 0 at the bottom. At the top: 20 + 0.18 + 245 = 265.18. At the bottom: 263.56 + 1.62 + 0 = 265.18.'
```

## Flash cards

```quarry-flash
- id: physics-1/gravity-waves-fluids-and-heat/fluid-statics-and-dynamics/flash/an-iron-ball-and-a-wooden
  q: An iron ball and a wooden ball of the same size are held under water. On which is the buoyant force larger?
  a: On neither. They push aside the same volume of water, so the water pushes both up equally hard.
- id: physics-1/gravity-waves-fluids-and-heat/fluid-statics-and-dynamics/flash/a-block-floats-with-two-fifths
  q: A block floats with two fifths of its volume under fresh water. What is its density?
  a: "400 kg/m³, two fifths of the density of the water."
- id: physics-1/gravity-waves-fluids-and-heat/fluid-statics-and-dynamics/flash/water-in-a-level-pipe-speeds
  q: Water runs steadily through a level pipe without a pump in it, and speeds up where the pipe narrows. What happens to its pressure, and why?
  a: It falls. Only a higher pressure behind than ahead can push the water forward to a higher speed.
```
