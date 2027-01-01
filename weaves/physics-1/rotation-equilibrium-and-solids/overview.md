---
id: d7af24e6-3589-5648-bc4c-4358d06cc53f
slug: overview
title: Rotation, equilibrium, and solids
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/rotation-equilibrium-and-solids
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - rotational-kinematics-and-rolling
  - torque-and-moment-of-inertia
  - moments-of-inertia-and-the-parallel-axis-theorem
  - rotational-energy-and-angular-momentum
  - angular-momentum-as-an-arrow
  - static-equilibrium-and-elasticity
  - shear-squeeze-and-the-elastic-limit
---

# Rotation, equilibrium, and solids

## The story

This unit is about bodies that turn, and about bodies held so that they do not. It starts with angles, rates of turning and wheels that roll, then takes up torque, moment of inertia and the law that joins them. Energy and angular momentum come next, from rolling races to a snowball that sets a sign turning and a fast wheel that swings round instead of dropping. The unit ends with planks and ladders at rest, and with how far solids stretch, lean and shrink under a load. In the problems, unless one of these is named: bodies keep their shape, their mass is spread evenly, axles turn without friction, nothing slips, the air is left out, and angles, rates and torques count as positive counterclockwise or, where a problem names no side to look from, the way the body first turns.

## In picture-book words

```quarry-eli5
text: |-
  Turn a bicycle upside down and push one of its wheels round. Push near the axle and it hardly stirs. Push as hard at the tire and it spins. How far out you push matters as much as how hard. That turning effect is called torque.

  Let go, and the wheel turns on for a while. Most of its mass is out at the rim, and mass far from the axle is slow to get going and slow to stop. A smaller wheel of the same weight, with its mass at its rim too, would spin up faster under the same torque.

  Now lean the bicycle against a wall. Nothing moves, because the pushes on it cancel and so do their turning effects. Look closely enough, and the spokes and the frame have stretched or bent by a hair under the load. Lift the bicycle, and they spring back.
visual:
  kind: vector_plane
  params:
    arrows:
    - - 1
      - 0
      - 1
      - 2
      - F
    - - 5
      - 0
      - 5
      - 2
      - F
    guides:
    - - 0
      - 0
      - 5
      - 0
    angle: []
  caption: The axle is at the origin and the dashed line is a spoke. The same push F has 5 times the turning effect at 5 units from the axle as at 1 unit.
```

## The plan

```quarry-plan
know:
- 'For a point at distance r from a fixed axis, with angles in radians: s = rθ, v = rω, a_{t} = rα and a_{c} = rω².'
- τ = rF sin θ = Fℓ, and Στ = Iα.
- K = [[1|2]]Iω² and L = Iω. With no torque from outside, L keeps its value.
- 'In static equilibrium: ΣF = 0, and Στ = 0 about any point.'
- Stress is [[F|A]], strain is [[ΔL|L_{0}]], and Y is stress over strain.
rebuild:
- The equations for constant α. Rebuild them from the ones for x, v and a by changing the letters.
- The moment of inertia of a rod about its end. Rebuild it from [[1|12]]ML² and the parallel-axis theorem.
- The speed of a body that has rolled down a drop. Rebuild it from Mgh = [[1|2]]Mv² + [[1|2]]I_{cm}ω² with ω = [[v|R]].
- The spring constant of a bar, [[YA|L_{0}]]. Rebuild it from stress = Y · strain.
sheet:
- 'About the center: thin hoop MR² and uniform disk [[1|2]]MR², each about its own axis; thin hollow ball [[2|3]]MR²; uniform solid ball [[2|5]]MR².'
- 'Thin rod, with the axis square to it: [[1|12]]ML² about the middle, [[1|3]]ML² about an end.'
- 'Parallel axes: I = I_{cm} + Md².'
- 'A small object that passes an axis at right angles to it: L = mvℓ. A fast wheel with a level axle, held at one end: Ω = [[Mgr|Iω]].'
- 'Shear: [[F|A]] = S · [[Δx|h]]. Squeeze: ΔP = −B · [[ΔV|V_{0}]].'
- 'rpm to rad/s: multiply by [[2π|60]].'
devices:
- 'Swap the letters: x, v, a, m, F and p become θ, ω, α, I, τ and L.'
- Fingers curl with the turning, and the thumb is the arrow.
- Take torques where the unknown force acts, and it drops out.
```

## Refreshers

```quarry-refresh
id: physics-1/rotation-equilibrium-and-solids/refresh/radians-and-arc-length
title: Radians, turns and rpm
plain: You can count turning in turns, in degrees or in radians. One radian is the angle whose arc is as long as the radius. The arc of a whole circle is 2πr, which is 2π radius lengths, so one turn is 2π rad or 360°. Rates of turning are often given in turns per minute, written rpm. The formulas of this unit need radians per second.
why: If angles were in degrees, every formula that joins an angle to a distance would need the extra factor [[π|180]]. In radians that factor is 1. A radian is also meters divided by meters, which is the number 1, so r times ω comes out in meters per second.
steps:
- 'The problem: a record turns at 45 rpm. Find its rate in rad/s, and how far a point 0.15 m from the center travels in 2.0 s.'
- 'Turns per second: [[45|60]] = 0.75, because a minute has 60 seconds.'
- 'Radians per second: 0.75 · 2π ≈ 4.71, because each turn is 2π rad.'
- 'Angle in 2.0 s: 4.71 · 2.0 ≈ 9.42 rad.'
- 'Arc: s = rθ = 0.15 · 9.42 ≈ 1.4 m, because each radian is worth one radius of arc.'
- 'Check: in 2.0 s the record makes 1.5 turns, and 1.5 · 2π · 0.15 ≈ 1.4 m.'
tryit:
- id: physics-1/rotation-equilibrium-and-solids/refresh/radians-and-arc-length/try-1
  q: Change 90 rpm to rad/s.
  a: "3π ≈ 9.4 rad/s, because 90 rpm is 1.5 turns each second and 1.5 · 2π = 3π."
- id: physics-1/rotation-equilibrium-and-solids/refresh/radians-and-arc-length/try-2
  q: A wheel of radius 0.25 m turns through 120°. How long is the arc that a point on its rim travels?
  a: About 0.52 m, because 120° is [[2π|3]] ≈ 2.09 rad and 0.25 · 2.09 ≈ 0.52.
visual:
  kind: circle
  params:
    deg: 57.3
    show:
    - radius
    - arc
    labels:
      r: r
      s: s = r
      theta: "1 rad"
  caption: At one radian, about 57.3°, the arc is as long as the radius.
counter:
- wrong: On a wheel of radius 1 m, a quarter turn gives an arc of s = 1 · 90 = 90 m.
  why: s = rθ takes radians, and 90 is a number of degrees.
  right: A quarter turn is [[π|2]] rad, so s ≈ 1.57 m.
tips:
- A radian is a little less than 60°, the corner of a triangle with three equal sides.
```

```quarry-refresh
id: physics-1/rotation-equilibrium-and-solids/refresh/the-two-parts-of-a-slanted-force
title: The two parts of a slanted force
plain: A slanted pull does two jobs at once. Draw it as the long side of a right triangle, with one short side along the bar it pulls on and the other across the bar. If θ is the angle between the pull and the bar, the part along the bar is F cos θ and the part across it is F sin θ.
why: In a right triangle, the sine is the side opposite the angle over the long side, and the cosine is the side next to the angle over the long side. The part across the bar is opposite θ, so it goes with the sine.
steps:
- 'The problem: a rope pulls with 50 N at 37° to a board. Find the part along the board and the part across it.'
- 'Along: 50 · cos 37° ≈ 50 · 0.80 = 40 N, because this side is next to the angle.'
- 'Across: 50 · sin 37° ≈ 50 · 0.60 = 30 N, because this side is opposite the angle.'
- 'Check: 40² + 30² = 2,500 = 50², as the Pythagorean theorem asks.'
tryit:
- id: physics-1/rotation-equilibrium-and-solids/refresh/the-two-parts-of-a-slanted-force/try-1
  q: A 20 N push meets a door at 30° to the door's surface. How large is the part straight across the door?
  a: "10 N, because sin 30° = [[1|2]]."
- id: physics-1/rotation-equilibrium-and-solids/refresh/the-two-parts-of-a-slanted-force/try-2
  q: A 15 N pull is at 90° to a bar. How large is its part along the bar?
  a: "0, because cos 90° = 0. The whole pull is across the bar."
visual:
  kind: vector_plane
  params:
    arrows:
    - - 0
      - 0
      - 4
      - 3
      - F
    - - 0
      - 0
      - 4
      - 0
      - F cos θ
    guides:
    - - 4
      - 0
      - 4
      - 3
    angle:
    - - 1
      - 0
      - θ
  caption: The bar lies along the bottom arrow. The dashed side is the part across the bar, F sin θ. Here F is 5 units long, and its parts are 4 and 3.
counter:
- wrong: The part across the bar is always F sin θ, whichever angle you were given.
  why: If the angle is measured from the line square to the bar, the part across the bar is next to that angle.
  right: Then the part across is F times the cosine. Draw the triangle and see which side the angle touches.
tips:
- Neither part can be larger than the force itself.
```

```quarry-refresh
id: physics-1/rotation-equilibrium-and-solids/refresh/powers-of-ten-in-a-fraction
title: Powers of ten in a fraction
plain: 'The cross-section of a wire is a tiny number of square meters, and the stiffness of steel is a huge number of pascals. Both are written with powers of ten: 3.0 × 10^{−5} means 3.0 divided by 100,000. In a fraction, work with the front numbers and the powers apart. Divide the front numbers, and take the bottom power away from the top one.'
why: "10^{7} is seven tens multiplied together. Dividing by 10^{2} cancels two of them, which leaves 10^{7 − 2}. A power such as 10^{−5} has its tens in the bottom already, so dividing by it brings five tens to the top."
steps:
- 'The problem: work out [[600|1.5 × 10^{−5}]].'
- 'Write the top the same way: 600 = 6.0 × 10^{2}.'
- 'Front numbers: [[6.0|1.5]] = 4.0.'
- 'Powers: 2 − (−5) = 7, because taking away −5 adds 5.'
- 'Answer: 4.0 × 10^{7}.'
- 'Check: 4.0 × 10^{7} × 1.5 × 10^{−5} = 6.0 × 10^{2} = 600.'
tryit:
- id: physics-1/rotation-equilibrium-and-solids/refresh/powers-of-ten-in-a-fraction/try-1
  q: Work out [[8.0 × 10^{6}|2.0 × 10^{11}]].
  a: "4.0 × 10^{−5}, because 8.0 ÷ 2.0 = 4.0 and 6 − 11 = −5."
- id: physics-1/rotation-equilibrium-and-solids/refresh/powers-of-ten-in-a-fraction/try-2
  q: How many square meters are 5.0 mm²?
  a: "5.0 × 10^{−6} m², because 1 mm is 10^{−3} m, and a square of that side has 10^{−3} · 10^{−3} = 10^{−6} m²."
visual:
  kind: note
  params:
    lines:
    - '[[600|1.5 × 10^{−5}]] = [[6.0|1.5]] × 10^{2 − (−5)}'
    - = 4.0 × 10^{7}
  caption: Front numbers divide. Powers subtract.
counter:
- wrong: '[[10^{2}|10^{−5}]] = 10^{−3}.'
  why: That adds the two powers. A division takes the bottom power away.
  right: "2 − (−5) = 7, so the answer is 10^{7}."
tips:
- Dividing by a number between 0 and 1 makes a positive number larger. An area under 1 m² must therefore give a stress in pascals with a larger number than the force in newtons. If yours is smaller, look at the sign of the power.
```

## Vocabulary

```quarry-vocab
- id: physics-1/rotation-equilibrium-and-solids/term/angular-velocity
  term: angular velocity
  pronunciation: ANG-gyuh-ler vuh-LOS-ih-tee
  plain: 'How fast an angle changes, in radians per second: ω = [[Δθ|Δt]] while the rate is steady. Counterclockwise counts as positive.'
  like: How quickly the hand of a clock sweeps round.
  example: Two turns each second is 4π ≈ 12.6 rad/s.
  visual:
    kind: circle
    params:
      deg: 90
      show:
      - radius
      - arc
      labels:
        r: r
        s: vt
        theta: ωt
    caption: At a steady rate, in time t the body turns through ωt and a point on it travels vt.
- id: physics-1/rotation-equilibrium-and-solids/term/angular-acceleration
  term: angular acceleration
  pronunciation: ANG-gyuh-ler ak-sel-uh-RAY-shun
  plain: 'How fast the angular velocity changes, in rad/s²: α = [[Δω|Δt]] while the change is steady.'
  like: A fan getting up to speed after you switch it on.
  example: 'Steadily from 2 rad/s to 8 rad/s in 3 s: α = 2 rad/s².'
  visual:
    kind: graph
    params:
      fn: line
      m: 2
      c: 2
      xr:
      - 0
      - 4
      yr:
      - 0
      - 10
      points:
      - - 0
        - 2
        - "2 rad/s"
      - - 3
        - 8
        - "8 rad/s"
    caption: ω drawn upward against time in seconds. The slope of the line is α = 2 rad/s².
- id: physics-1/rotation-equilibrium-and-solids/term/rolling-without-slipping
  term: rolling without slipping
  plain: Rolling in which the point of the wheel that touches the ground is at rest for that instant, so the axle moves at v = Rω.
  like: 'A measuring wheel pushed along a path: each turn counts one circumference.'
  example: A wheel of radius 0.50 m turning at 4 rad/s rolls at 2 m/s.
  visual:
    kind: note
    params:
      lines:
      - 'top: 2v'
      - 'axle: v = Rω'
      - 'touching point: 0'
    caption: Speeds over the ground at three heights of a rolling wheel.
- id: physics-1/rotation-equilibrium-and-solids/term/torque
  term: torque
  pronunciation: tork
  plain: 'The turning effect of a force about an axis: τ = rF sin θ, the force times its lever arm, in newton-meters (N·m).'
  like: The twist you give a jar's lid.
  example: "50 N square to a wrench, 0.30 m from the bolt: τ = 15 N·m."
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 5
        - 0
        - r
      - - 5
        - 0
        - 5
        - 3
        - F
      guides: []
      angle: []
    caption: A force square to r, tending to turn it counterclockwise about the origin. Its torque is rF.
- id: physics-1/rotation-equilibrium-and-solids/term/lever-arm
  term: lever arm
  plain: The perpendicular distance from the axis to the line along which a force acts, ℓ = r sin θ.
  like: The shortest walk from the hinge to the force's line.
  example: At 2 m and 30°, the lever arm is 2 · [[1|2]] = 1 m.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 4
        - 0
        - 6
        - 2
        - F
      guides:
      - - 0
        - 0
        - 4
        - 0
      - - 4
        - 0
        - 2
        - -2
      - - 0
        - 0
        - 2
        - -2
      angle: []
    caption: The dashed segment from the origin that meets the force's line squarely, at (2, −2), is the lever arm.
- id: physics-1/rotation-equilibrium-and-solids/term/moment-of-inertia
  term: moment of inertia
  pronunciation: MOH-ment uv ih-NER-shuh
  plain: 'How strongly a body resists a change in its turning about an axis: I = Σmr², in kg·m².'
  like: A long pole held by its end is harder to swing than a short one of the same weight.
  example: A 2 kg weight 3 m from the axis has I = 2 · 3² = 18 kg·m².
  visual:
    kind: note
    params:
      lines:
      - "2 kg at 1 m: 2 kg·m²"
      - "2 kg at 2 m: 8 kg·m²"
      - "2 kg at 3 m: 18 kg·m²"
    caption: The same weight counts for more, the farther out it sits.
- id: physics-1/rotation-equilibrium-and-solids/term/parallel-axis-theorem
  term: parallel-axis theorem
  plain: 'I = I_{cm} + Md²: moving the axis a distance d away from the center of mass, parallel to itself, adds Md².'
  like: A fixed charge for turning, plus one for the distance.
  example: 'I_{cm} = 1 kg·m², M = 2 kg, d = 3 m: I = 1 + 18 = 19 kg·m².'
  visual:
    kind: note
    params:
      lines:
      - 'through the center: I_{cm}'
      - 'a distance d away: I_{cm} + Md²'
    caption: Start from the axis through the center of mass, then add Md².
- id: physics-1/rotation-equilibrium-and-solids/term/rotational-kinetic-energy
  term: rotational kinetic energy
  plain: The energy a body has because it is turning, K = [[1|2]]Iω², in joules.
  like: What a spinning top spends as it runs down.
  example: 'I = 2 kg·m² at 3 rad/s: K = [[1|2]] · 2 · 9 = 9 J.'
  visual:
    kind: note
    params:
      lines:
      - 'moving along: [[1|2]]mv²'
      - 'turning: [[1|2]]Iω²'
      - 'rolling: both, added'
    caption: Two kinds of kinetic energy, and a rolling body has both.
- id: physics-1/rotation-equilibrium-and-solids/term/angular-momentum
  term: angular momentum
  pronunciation: ANG-gyuh-ler moh-MEN-tum
  plain: 'The amount of turning a body carries about an axis: Iω for a turning body, mvℓ for a small object that moves at right angles to the axis, in kg·m²/s.'
  like: Momentum, for going round.
  example: A wheel with I = 4 kg·m² at 3 rad/s carries L = 12 kg·m²/s.
  visual:
    kind: note
    params:
      lines:
      - 'books held out: 4.2 · 2.0 = 8.4'
      - 'books pulled in: 2.8 · 3.0 = 8.4'
    caption: On a swivel chair, I falls and ω rises, and their product Iω stays the same.
- id: physics-1/rotation-equilibrium-and-solids/term/precession
  term: precession
  pronunciation: pree-SESH-un
  plain: The slow swing of a spinning body's axle when a torque acts at right angles to its angular momentum.
  like: The slow circle that the handle of a leaning top draws.
  example: On a level axle, a torque of 2 N·m on L = 10 kg·m²/s swings the axle at 0.2 rad/s.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 5
        - 0
        - L
      - - 5
        - 0
        - 5
        - 1
        - ΔL
      guides:
      - - 0
        - 0
        - 5
        - 1
      angle: []
    caption: 'Seen from above: the torque adds ΔL sideways, and the axle turns to the dashed line.'
- id: physics-1/rotation-equilibrium-and-solids/term/static-equilibrium
  term: static equilibrium
  pronunciation: STAT-ik ee-kwuh-LIB-ree-um
  plain: The state of a body at rest on which the forces add up to zero and the torques about any point add up to zero.
  like: A level seesaw with nobody moving.
  example: 'A uniform 100 N beam on two end supports: 50 N up from each.'
  visual:
    kind: balance
    params:
      left: "40 · 12"
      right: "30 · 16"
    caption: Weight times distance is the same on both sides, so a seesaw at rest stays at rest.
- id: physics-1/rotation-equilibrium-and-solids/term/center-of-gravity
  term: center of gravity
  plain: The point where a body's whole weight may be taken to act. Near the ground it is the center of mass.
  like: The spot under a tray where one finger holds it level.
  example: For a uniform plank 4 m long, it is 2 m from either end.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 2
        - 0
        - 2
        - -2
        - W
      guides:
      - - 0
        - 0
        - 4
        - 0
      angle: []
    caption: The dashed line is a uniform plank. One arrow at its middle stands for all of its weight.
- id: physics-1/rotation-equilibrium-and-solids/term/stress
  term: stress
  plain: The force on a surface or a cut divided by its area, in pascals (1 Pa = 1 N/m²).
  like: A heel presses harder into a floor than a flat shoe does.
  example: "200 N on 4 × 10^{−5} m² is 5 × 10^{6} Pa."
  visual:
    kind: note
    params:
      lines:
      - stress = [[F|A]]
      - 'same force, half the area:'
      - twice the stress
    caption: Stress says how crowded the force is.
- id: physics-1/rotation-equilibrium-and-solids/term/strain
  term: strain
  plain: A change in size or shape as a fraction of the size before the load. It has no unit.
  like: A pay raise given as a share of the pay.
  example: A 2 m wire that stretches by 1 mm has a strain of 0.0005.
  visual:
    kind: note
    params:
      lines:
      - 'stretch: [[ΔL|L_{0}]]'
      - 'shear: [[Δx|h]]'
      - 'squeeze: [[ΔV|V_{0}]]'
    caption: Three kinds of strain, each a change over a size.
- id: physics-1/rotation-equilibrium-and-solids/term/youngs-modulus
  term: Young's modulus
  pronunciation: YUNGZ MOJ-uh-lus
  plain: 'How stiff a material is against a stretch: the stress divided by the strain, Y, in pascals.'
  like: Why a steel wire gives less than a nylon cord of the same size.
  example: Steel has about 2.0 × 10^{11} Pa and aluminum about 7.0 × 10^{10} Pa.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Young's modulus
        data:
          values:
          - m: Aluminum
            "Y": 70
          - m: Steel
            "Y": 200
        mark: bar
        encoding:
          x:
            field: m
            type: nominal
            title: Material
          "y":
            field: "Y"
            type: quantitative
            title: Y (10⁹ Pa)
    caption: Under the same stress, a steel bar stretches about one third as much as an aluminum bar of the same length.
- id: physics-1/rotation-equilibrium-and-solids/term/shear-modulus
  term: shear modulus
  pronunciation: sheer MOJ-uh-lus
  plain: 'How stiff a material is against shear: the shear stress divided by the shear strain, S, in pascals.'
  like: How firmly the cards of a deck cling to one another.
  example: A stress of 3,000 Pa that gives a strain of 0.01 means S = 3 × 10^{5} Pa.
  visual:
    kind: note
    params:
      lines:
      - '[[F|A]] = S · [[Δx|h]]'
      - F runs along the face A
    caption: Shear stress is the shear modulus times the shear strain.
- id: physics-1/rotation-equilibrium-and-solids/term/bulk-modulus
  term: bulk modulus
  pronunciation: bulk MOJ-uh-lus
  plain: 'How strongly a material resists being squeezed from every side: B = −ΔP ÷ [[ΔV|V_{0}]], in pascals.'
  like: In a stopped syringe, water will not give under your thumb, and air will.
  example: Water has about 2.2 × 10^{9} Pa.
  visual:
    kind: note
    params:
      lines:
      - ΔP = −B · [[ΔV|V_{0}]]
      - more pressure, less volume
    caption: The minus sign keeps B positive.
- id: physics-1/rotation-equilibrium-and-solids/term/elastic-limit
  term: elastic limit
  plain: The largest stress from which a body goes back to its first size and shape when the load comes off.
  like: The point where a bent paper clip stays bent.
  example: A rod with a limit of 2.5 × 10^{8} Pa springs back from 2.0 × 10^{8} Pa, and stays longer after 3.0 × 10^{8} Pa.
  visual:
    kind: note
    params:
      lines:
      - 'below the limit: springs back'
      - 'above the limit: stays changed'
    caption: What happens when the load is taken off.
```
