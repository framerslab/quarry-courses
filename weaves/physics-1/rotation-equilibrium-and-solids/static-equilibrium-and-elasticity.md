---
id: ede3fbe7-5c35-5354-b98f-73e606c00ee0
slug: static-equilibrium-and-elasticity
title: Static equilibrium and elasticity
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/rotation-equilibrium-and-solids/static-equilibrium-and-elasticity
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Static equilibrium and elasticity

## In plain words

A shelf loaded with books does not fall and does not tip. Two things make that so: the pushes and pulls on it add up to zero, and their turning effects add up to zero as well. A body at rest like this is in **static equilibrium**. The turning effects cancel about every point, so you may work with the point that makes the sums shortest. Whatever holds the load gives a little: a cable stretches, a post gets shorter. **Stress** is the pull divided by the area of a cut straight across the cable. **Strain** is the change in length as a fraction of the length. For a small stretch the two grow together, and their ratio, **Young's modulus** Y, says how stiff the material is.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 0
    - 0
    - 1.35
    - H
  - - 5
    - 0
    - 5
    - -1.5
    - W
  - - 8
    - 0
    - 8
    - -3
    - P
  - - 10
    - 0
    - 10
    - 3.15
    - T
  guides:
  - - 0
    - 0
    - 10
    - 0
  angle: []
caption: The gangplank of the worked example, 5.0 m long and drawn 10 squares wide, with 1 square of height for 200 N. The hinge pushes up with H = 270 N, the plank's weight W = 300 N acts at its middle, the person's weight P = 600 N acts at 4.0 m, and the cable pulls up with T = 630 N.
```

![H from (0, 0) to (0, 1.35). W from (5, 0) to (5, −1.5). P from (8, 0) to (8, −3). T from (10, 0) to (10, 3.15). Dashed guides: (0, 0) to (10, 0).](./assets/diagrams/static-equilibrium-and-elasticity-picture-1.svg)

## Why it works

If ΣF were not zero, the center of mass would accelerate. If Στ were not zero, the body would begin to turn. Why is one point enough? Take a level beam with forces that point up or down. Measure the place of each force along the beam from the point, plus to the right and minus to the left, so that its torque is that place times the force. Move the point a distance d to the right, and every place gets smaller by d. So the sum of the torques changes by −d times ΣF, which is zero. So a sum that is zero about one point is zero about all, and the same holds for slanted forces. As for the weight, gravity pulls on every bit of the body, and near the ground those pulls have the same total and torque as the whole weight acting at the center of mass.

## The rule

When all forces lie in one plane, a rigid body at rest stays at rest if ΣF_{x} = 0, ΣF_{y} = 0 and Στ = 0 about any one point. Its weight acts at its **center of gravity**, which for a uniform beam is the middle. Stress: σ = [[F|A]], in pascals (1 Pa = 1 N/m²), where A is the area cut across the force. Strain: ε = [[ΔL|L_{0}]], a pure number, where L_{0} is the length before loading. For a steady pull or push along a uniform bar, with strains small enough that stress and strain grow in step, σ = Yε, so ΔL = [[FL_{0}|AY]].

## How to do it

1. Draw the body alone, with every outside force at the point where it acts. Put its weight at its center of gravity.
2. Choose the turning point where an unknown force acts, best of all where two do.
3. Write Στ = 0 about that point, with counterclockwise positive, and solve for the unknown that is left in it.
4. Use ΣF_{x} = 0 and ΣF_{y} = 0 to find the other forces. A minus sign in an answer means that the force points the other way.
5. Check by adding the torques about a second point.
6. For a stretch, change the area to m², work out the stress [[F|A]], divide by Y for the strain, and multiply by L_{0}.

## Worked example

```quarry-example
id: physics-1/rotation-equilibrium-and-solids/static-equilibrium-and-elasticity/example
title: A gangplank and its cable
q: A uniform gangplank 5.0 m long weighs 300 N. It is hinged to a dock at one end and held level by an upright steel cable at the other. A person who weighs 600 N stands 4.0 m from the hinge. Find the cable's tension T and the hinge's force H. The cable is 4.0 m long with a cross-section of 3.0 × 10^{−5} m². How far does it stretch (Y = 2.0 × 10^{11} Pa for steel)?
steps:
- do: 'Torques about the hinge: T · 5.0 − 300 · 2.5 − 600 · 4.0 = 0.'
  because: H has no lever arm there. The plank's weight acts at its middle, 2.5 m out.
- do: T = [[750 + 2,400|5.0]] = 630 N.
  because: Solve for the one unknown.
- do: H + 630 − 300 − 600 = 0, so H = 270 N, upward.
  because: The forces up and down add to zero. Nothing pushes sideways, so H has no sideways part.
- do: 'Stress: σ = [[630|3.0 × 10^{−5}]] = 2.1 × 10^{7} Pa.'
  because: Stress is force over cross-section.
- do: 'Strain: [[2.1 × 10^{7}|2.0 × 10^{11}]] = 1.05 × 10^{−4}. Stretch: 1.05 × 10^{−4} · 4.0 = 4.2 × 10^{−4} m.'
  because: Strain is stress over Y, and stretch is strain times the length before loading.
a: |-
  T = 630 N
  H = 270 N upward
  The cable stretches about 0.42 mm
check: 'Torques about the cable''s end: 300 · 2.5 + 600 · 1.0 = 1,350 N·m one way and 270 · 5.0 = 1,350 N·m the other way.'
```

## The trap

Leaving the beam's own weight out of the torques, or hanging it at the far end. A uniform beam's weight acts at its middle, so for a level beam its lever arm about a hinge at one end is half of the beam's length.

## Other ways to see it

```quarry-ways
- label: As a choice that hides a force
  text: A force has no torque about a point on its own line. So choose the turning point where a force you do not know acts, and that force drops out of the sum. At a hinge, both parts of the hinge's force drop out at once, and one equation gives the cable's pull.
- label: As two seesaws
  text: 'For a plank on two supports, picture it turning about the left support: the right one must carry all of the turning effect. Then picture it turning about the right support, and you have the left one. The two answers must add up to the whole load, which is a free check.'
- label: As a bundle of fibers
  text: Think of a cable as many equal fibers side by side. Twice as many fibers share the pull, so each carries half as much and stretches half as far. Make the cable twice as long, and there is twice as much to stretch. So the stretch goes as [[FL_{0}|A]], and Y in the bottom says how stiff the fibers are.
```

## Common mistakes

```quarry-counter
- wrong: If the forces on a body add up to zero, the body must stay at rest.
  why: Push one end of a ruler north and the other end south with equal forces. ΣF is 0, but both forces turn the ruler the same way.
  right: Equilibrium needs Στ = 0 as well.
- wrong: A cable with twice the cross-section has twice the Young's modulus.
  why: Y belongs to the material. It is stress over strain, and both already allow for the cable's size.
  right: Y is the same. With twice the cross-section, the same load gives half of the stress and half of the stretch.
- wrong: A hinge can only push up.
  why: When a slanted cord pulls a bar toward the wall, something must push the bar away from the wall.
  right: A hinge can push or pull in any direction. Give it a sideways part and an upward part, and let the equations find both.
```

## Tips

- If a support comes out with a negative push, it would have to pull down. A trestle cannot, so the plank tips.
- 1 mm² = 10^{−6} m². An area in mm² with a force in N gives the stress in units of 10^{6} Pa.

## Reminders

```quarry-remind
- skill: Torque and moment of inertia
  text: τ = rF sin θ, plus for counterclockwise. A 10 N weight 2 m to the right of the point gives −20 N·m.
- skill: Newton's laws and free-body diagrams
  text: A free-body diagram shows only the forces that act on the body, never the forces it puts on other things.
```

## Practice ladder

```quarry-ladder
- id: physics-1/rotation-equilibrium-and-solids/static-equilibrium-and-elasticity/ladder/rung-1-a-hanging-mobile
  title: 'Rung 1: a hanging mobile'
  q: A light stick hangs level from a thread. A 40 g star hangs from it 12 cm to the left of the thread. Where must a 30 g moon hang?
  steps:
  - do: 'About the thread: 40 · 12 = 30 · x.'
    because: The two turning effects must be equal and opposite. Each weight is a mass times 9.8 m/s², which is on both sides and cancels, so grams and centimeters may stay.
  - do: x = [[480|30]] = 16 cm.
    because: Divide both sides by 30.
  a: "16 cm to the right of the thread"
  check: The lighter piece hangs farther out, and 40 · 12 = 480 = 30 · 16.
- id: physics-1/rotation-equilibrium-and-solids/static-equilibrium-and-elasticity/ladder/rung-2-a-plank-on-two-trestles
  title: 'Rung 2: a plank on two trestles'
  q: A uniform plank 3.0 m long weighs 120 N and rests on a trestle at each end. A painter who weighs 600 N stands 1.0 m from the left end. How much does each trestle carry?
  steps:
  - do: 'About the left end: R · 3.0 = 120 · 1.5 + 600 · 1.0 = 780, so R = 260 N.'
    because: The left trestle's push has no lever arm there.
  - do: 'Left trestle: 120 + 600 − 260 = 460 N.'
    because: The two pushes up must equal the 720 N of weight.
  a: |-
    Left 460 N
    Right 260 N
  check: 'About the right end: 120 · 1.5 + 600 · 2.0 = 1,380, and 460 · 3.0 = 1,380.'
- id: physics-1/rotation-equilibrium-and-solids/static-equilibrium-and-elasticity/ladder/rung-3-a-slanted-cord
  title: 'Rung 3: a slanted cord'
  q: An awning bar 1.5 m long, uniform and weighing 40 N, is hinged to a wall. A cord from its outer end runs up to the wall and holds it level, making 35° with the bar. Find the cord's tension and the hinge's force on the bar, sideways and upward.
  steps:
  - do: 'About the hinge: T sin 35° · 1.5 = 40 · 0.75, so T sin 35° = 20 N and T ≈ [[20|0.574]] ≈ 35 N.'
    because: Only the upward part of the cord's pull turns the bar about the hinge.
  - do: 'Sideways: the cord pulls the bar toward the wall with T cos 35° ≈ 34.9 · 0.819 ≈ 29 N, so the hinge pushes outward with 29 N.'
    because: ΣF_{x} = 0.
  - do: 'Upward: the hinge gives 40 − 20 = 20 N.'
    because: ΣF_{y} = 0, and the cord already holds up 20 N.
  a: |-
    T ≈ 35 N
    Hinge: about 29 N away from the wall and 20 N up
  check: 'About the outer end: the hinge''s 20 N at 1.5 m gives 30 N·m, and the weight at 0.75 m gives 40 · 0.75 = 30 N·m the other way.'
- id: physics-1/rotation-equilibrium-and-solids/static-equilibrium-and-elasticity/ladder/rung-4-when-a-plank-tips
  title: 'Rung 4: when a plank tips'
  q: A uniform plank 4.0 m long and weighing 200 N lies on a loading dock with 1.5 m of it sticking out past the edge. A crate that weighs 250 N is slid out along it. How far past the edge can the crate's middle go before the plank tips?
  steps:
  - do: The plank's middle is 2.0 m from its outer end, so it lies 2.0 − 1.5 = 0.50 m back from the edge.
    because: The weight of a uniform plank acts at its middle.
  - do: On the point of tipping, the dock pushes only at the edge.
    because: The rest of the plank is about to lift off, so nothing else pushes up on it.
  - do: 'About the edge: 250x = 200 · 0.50, so x = 0.40 m.'
    because: The dock's push has no lever arm at the edge.
  a: "0.40 m past the edge"
  check: 'The balance point of plank and crate is then right at the edge: (250 · 0.40 − 200 · 0.50) ÷ 450 = 0.'
- id: physics-1/rotation-equilibrium-and-solids/static-equilibrium-and-elasticity/ladder/rung-5-tuning-a-steel-string
  title: 'Rung 5: tuning a steel string'
  q: A guitar string of high-strength steel wire, which stays elastic at this pull, has diameter 0.25 mm. A length of 0.65 m is drawn tight with 70 N. By how much does it stretch (Y = 2.0 × 10^{11} Pa)?
  steps:
  - do: 'Area: A = π · (1.25 × 10^{−4})² ≈ 4.91 × 10^{−8} m².'
    because: The radius is half of 0.25 mm, which is 1.25 × 10^{−4} m.
  - do: 'Stress: [[70|4.91 × 10^{−8}]] ≈ 1.43 × 10^{9} Pa.'
    because: A small pull on a very thin string is a large stress.
  - do: 'Strain: [[1.43 × 10^{9}|2.0 × 10^{11}]] ≈ 0.0071. Stretch: 0.0071 · 0.65 ≈ 0.0046 m.'
    because: Strain is stress over Y, and stretch is strain times length.
  a: About 4.6 mm
  check: 'In one step: [[70 · 0.65|4.91 × 10^{−8} · 2.0 × 10^{11}]] = [[45.5|9,820]] ≈ 0.0046 m.'
```

## Flash cards

```quarry-flash
- id: physics-1/rotation-equilibrium-and-solids/static-equilibrium-and-elasticity/flash/what-must-add-up-to-zero
  q: What must add up to zero for a rigid body at rest?
  a: The forces, in every direction, and the torques about any one point.
- id: physics-1/rotation-equilibrium-and-solids/static-equilibrium-and-elasticity/flash/where-does-the-weight-of-a
  q: Where does the weight of a uniform beam act?
  a: At its middle, which is its center of gravity.
- id: physics-1/rotation-equilibrium-and-solids/static-equilibrium-and-elasticity/flash/what-are-the-units-of-stress
  q: What are the units of stress, strain and Young's modulus?
  a: Pascals (N/m²) for stress and for Y. Strain has no unit, because it is a length over a length.
```
