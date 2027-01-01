---
id: "00a1eb74-8a12-5998-8727-359dc8ac0d3f"
slug: overview
title: Forces and Newton's laws
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/forces-and-newtons-laws
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - newtons-laws-and-free-body-diagrams
  - weight-normal-force-tension-and-springs
  - inclines-pulleys-and-coupled-systems
  - atwood-machines-and-connected-blocks
  - friction-drag-and-terminal-velocity
  - friction-on-ramps-and-in-coupled-systems
  - uniform-circular-motion-and-turns
  - banked-curves-and-vertical-circles
---

# Forces and Newton's laws

## The story

The unit before this one described motion. This one asks what changes it. It starts with Newton's three laws and with a sketch that shows one object and every force on it, then goes through the common forces: weight, the push of a surface, the pull of a rope and a spring. Ramps, ropes over pulleys, friction and the drag of the air put the same short method to work. The last two lessons take it around flat bends, banked curves and vertical circles. In the problems, unless one of these is named: the air, with its drag and its lift, is left out, each object counts as one small body that neither tips nor rolls, tires and shoes grip without slipping, and all numbers are for ordinary heights near the ground.

## In picture-book words

```quarry-eli5
text: |-
  Push an empty shopping cart, and it picks up speed quickly. Fill it, give it the same push, and it picks up speed slowly. The more there is to move, the less a push changes.

  Now let go. The cart rolls on without you. It slows down because the wheels rub, the floor drags at them and the air holds it back a little. So your push was never needed to keep the cart moving. It was needed to change how it moves, and to make up for what holds it back.

  At the end of the aisle you turn. Even at a steady pace you have to pull the cart to the side, toward the inside of the bend. Speeding up, slowing down and turning all take a force. This unit shows how to draw the forces on one thing, add them, and read from the sum how its motion changes.
visual:
  kind: value_rows
  params:
    headings:
    - The cart
    - On its way
    - Net force
    rows:
    - - speeds up
      - in a line
      - forward
    - - slows down
      - in a line
      - backward
    - - turns left
      - at one speed
      - to the left
    - - rolls on
      - steady, in line
      - none
    focus:
    - 4
  caption: Every change of the cart's motion takes a net force. Steady rolling in a straight line takes none.
```

## The plan

```quarry-plan
know:
- ΣF = ma, for one object at a time and one axis at a time.
- A net force of 0 means a steady velocity. It does not have to mean rest.
- On a ramp at θ, mg sin θ pulls down the slope and mg cos θ presses into it.
- Static friction has a limit, μ_{s}F_{N}. Kinetic friction has a value, μ_{k}F_{N}.
- A turn at a steady speed is an acceleration v²/r toward the center.
rebuild:
- The acceleration of a coupled system. Rebuild it by adding ΣF = ma for its parts, so that the tension drops out.
- The angle of repose. Rebuild it by setting mg sin θ equal to μ_{s}mg cos θ.
- Terminal velocity. Rebuild it by setting the drag equal to the weight.
- The banked curve. Rebuild it by dividing F_{N} sin θ = [[mv²|r]] by F_{N} cos θ = mg.
sheet:
- 'Hooke''s law: F = −kx, with k in N/m.'
- 'Atwood machine: a = [[(m_{2} − m_{1})g|m_{1} + m_{2}]] and T = [[2m_{1}m_{2}g|m_{1} + m_{2}]].'
- 'Drag, with v the speed through the air or water: F_{d} = [[1|2]]ρC_{d}Av², and v_{t} = √{[[2mg|ρC_{d}A]]}.'
- 'Circles: v = [[2πr|T]] and a_{c} = [[v²|r]] = [[4π²r|T²]].'
- 'Flat curve: v_{max} = √{μ_{s}gr}. Bank without friction: tan θ = [[v²|rg]].'
devices:
- No giver, no arrow.
- Whole system for a, one part for T.
- 'Along the slope takes the sine: a level floor has sin 0° = 0 and no pull along it.'
```

## Refreshers

```quarry-refresh
id: physics-1/forces-and-newtons-laws/refresh/resolving-angled-vectors-on-tilted-axes
title: Splitting an arrow along tilted axes
plain: Any two directions at right angles can serve as axes, tilted or not. The parts of an arrow along them and the arrow itself make a right triangle, with the arrow as the longest side. The part next to the angle you know is the length of the arrow times the cosine. The part across from that angle is the length times the sine. These are lengths. A part that points against the positive direction of its axis gets a minus sign.
why: Turning the page changes no length and no angle in a triangle. So the rules for sine and cosine hold for tilted axes as they do for level ones.
steps:
- 'The problem: an arrow of length 10 points straight down. One axis runs down a slope that is tilted at 30°, and the other runs straight into the slope. Split the arrow.'
- Find the angle first. The slope is level ground turned by 30°, so the line into the slope is the straight-down line turned by 30°. The arrow makes 30° with the line into the slope.
- 'The part into the slope is next to that angle: 10 cos 30° ≈ 8.66.'
- 'The part down the slope is across from it: 10 sin 30° = 5.'
- 'Check: √{8.66² + 5²} ≈ 10, the length of the arrow.'
tryit:
- id: physics-1/forces-and-newtons-laws/refresh/resolving-angled-vectors-on-tilted-axes/try/down-a-slope-of-15
  q: An arrow of length 20 points straight down. How long is its part down a slope of 15°?
  a: About 5.18, because 20 sin 15° ≈ 20 × 0.2588.
- id: physics-1/forces-and-newtons-laws/refresh/resolving-angled-vectors-on-tilted-axes/try/into-a-slope-of-60
  q: An arrow of length 8 points straight down. How long is its part straight into a slope of 60°?
  a: "4, because 8 cos 60° = 8 × 0.5."
counter:
- wrong: The part along the slope takes the cosine, because the slope is the tilted ground line.
  why: The cosine goes with the axis next to the angle. The tilt θ lies between the arrow and the line into the slope, not between the arrow and the slope.
  right: For an arrow straight down, the part along the slope takes the sine of the tilt.
tips:
- Test with a slope of 0°. An arrow straight down has no part along level ground, and sin 0° = 0.
visual:
  kind: triangle
  params:
    hi:
    - opp
    - adj
    labels:
      opp: "5"
      adj: "8.66"
      hyp: "10"
  caption: The arrow of length 10 is the longest side, with θ = 30°. The triangle is turned to lie flat.
```

```quarry-refresh
id: physics-1/forces-and-newtons-laws/refresh/solving-two-coupled-linear-equations
title: Adding two equations
plain: To find two unknowns here, you need two equations that say different things. If one unknown stands in both with the same number in front, once with a plus sign and once with a minus sign, add the equations, left side to left side and right side to right side. That unknown drops out, and you can solve for the one that is left. Then put its value back into either equation to find the other.
why: An equation stays true when you add the same amount to both sides. The second equation says that its two sides are the same amount, so one may be added on the left and the other on the right.
steps:
- 'The problem: solve T − 12 = 2a and 30 − T = 4a.'
- 'T has a plus sign in the first and a minus sign in the second, so add: (T − 12) + (30 − T) = 2a + 4a.'
- 'Collect: 18 = 6a, so a = 3.'
- 'Put a = 3 into the first: T = 12 + 2 × 3 = 18.'
- 'Check in the second: 30 − 18 = 12, and 4 × 3 = 12.'
tryit:
- id: physics-1/forces-and-newtons-laws/refresh/solving-two-coupled-linear-equations/try/5-and-29
  q: Solve T − 5 = 3a and 29 − T = 5a.
  a: a = 3 and T = 14, because adding gives 24 = 8a.
- id: physics-1/forces-and-newtons-laws/refresh/solving-two-coupled-linear-equations/try/40-and-6a
  q: Solve 40 − T = 2a and T = 6a.
  a: a = 5 and T = 30, because adding gives 40 = 8a.
counter:
- wrong: Adding always removes an unknown.
  why: From T − 12 = 2a and T − 30 = −4a, adding gives 2T, because T has the same sign in both.
  right: With the same sign and the same number in front of it in both, subtract one equation from the other.
tips:
- Check in the equation that you did not use for the last step.
visual:
  kind: note
  params:
    lines:
    - T − 12 = 2a
    - "30 − T = 4a"
    - 'added: 18 = 6a'
    - a = 3, T = 18
  caption: T stands once with a plus sign and once with a minus sign, so it drops out.
```

```quarry-refresh
id: physics-1/forces-and-newtons-laws/refresh/solving-for-a-squared-unknown
title: Solving for a squared unknown
plain: When the unknown is squared, get the square alone first, then take the square root. From 3v² = 75 follows v² = 25, and then v = 5. The number −5 has the square 25 too, but a speed is not negative, so for a speed you keep 5.
why: The 3 multiplies v² and not v, so clear it away first. Then the square stands alone, and the square root undoes it. The root gives the size of v, and for a speed the size is all you need.
steps:
- 'The problem: solve [[2v²|5]] = 90 for a speed v.'
- 'Multiply both sides by 5, to clear the fraction: 2v² = 450.'
- 'Divide both sides by 2, to free the square: v² = 225.'
- 'Take the root: v = 15.'
- 'Check: 2 × 225 ÷ 5 = 90.'
tryit:
- id: physics-1/forces-and-newtons-laws/refresh/solving-for-a-squared-unknown/try/0-4-v-squared
  q: Solve 0.4v² = 14.4 for a speed v.
  a: "6, because v² = 14.4 ÷ 0.4 = 36."
- id: physics-1/forces-and-newtons-laws/refresh/solving-for-a-squared-unknown/try/nine-times-under-the-root
  q: The number under a square root becomes 9 times as large. How does the root change?
  a: It becomes 3 times as large, because √{9n} = 3√{n}.
counter:
- wrong: From v² = 50 follows v = 25.
  why: That halves the number. The square of 25 is 625.
  right: v = √{50} ≈ 7.07.
tips:
- 'Estimate first: √{50} lies between 7 and 8, because 7² = 49 and 8² = 64.'
visual:
  kind: fntable
  params:
    in: v
    out: v²
    x:
    - 1
    - 2
    - 3
    - 4
    - 5
    - 6
    "y":
    - 1
    - 4
    - 9
    - 16
    - 25
    - 36
  caption: 'Read upward for the root: 25 below, 5 above. Twice the number has four times the square.'
```

## Vocabulary

```quarry-vocab
- id: physics-1/forces-and-newtons-laws/term/force
  term: force
  pronunciation: forss
  plain: A push or a pull that one thing gives another. It has a size, in newtons, and a direction.
  like: A hand on a door, a magnet on a nail, the Earth on an apple.
  example: A rope that pulls a boat forward with 90 N gives it a force.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 4
        - 0
        - F
      guides: []
      angle: []
    caption: A force F as an arrow. Its length shows the size and its head the direction.
- id: physics-1/forces-and-newtons-laws/term/net-force
  term: net force
  pronunciation: net forss
  plain: The sum of all the forces on one object, added as vectors and written ΣF.
  like: What is left over in a tug of war.
  example: "5 N to the right and 2 N to the left make a net force of 3 N to the right."
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 1
        - 5
        - 1
        - "5 N"
      - - 0
        - 1
        - -2
        - 1
        - "2 N"
      - - 0
        - -1
        - 3
        - -1
        - net 3 N
      guides: []
      angle: []
    caption: Above, the two forces. Below, their sum.
- id: physics-1/forces-and-newtons-laws/term/free-body-diagram
  term: free-body diagram
  pronunciation: free BOD-ee DY-uh-gram
  plain: A sketch of one object alone, with an arrow for each force that other things put on it.
  like: A bill that lists what one person owes and leaves everyone else out.
  example: 'For a book on a table it shows two arrows: the weight, down, and the table''s push, up.'
  visual:
    kind: labeled_schematic
    params:
      template: free_body
      callouts:
      - x: 150
        "y": 32
        label: normal
      - x: 150
        "y": 168
        label: weight
      - x: 222
        "y": 100
        label: pull
      - x: 82
        "y": 100
        label: friction
    caption: A box of mass m pulled along a floor, drawn alone with its four forces.
- id: physics-1/forces-and-newtons-laws/term/newton
  term: newton
  pronunciation: NOO-tun
  plain: The SI unit of force, N. A net force of 1 N gives a mass of 1 kg an acceleration of 1 m/s².
  like: About the weight of a small apple in your hand.
  example: A 1 kg bag of sugar weighs 9.8 N.
  visual:
    kind: note
    params:
      lines:
      - "1 N = 1 kg·m/s²"
      - "100 g weighs about 1 N"
    caption: The unit of force, built from kilogram, meter and second.
- id: physics-1/forces-and-newtons-laws/term/inertia
  term: inertia
  pronunciation: ih-NUR-shuh
  plain: The tendency of every object to keep its velocity, at rest or moving. The more mass an object has, the harder it is to change its velocity.
  like: A loaded cart that is hard to start and hard to stop.
  example: When a bus brakes hard, a loose bag on its smooth floor slides on toward the front.
  visual:
    kind: value_rows
    params:
      headings:
      - Net force
      - Velocity
      rows:
      - - "0"
        - stays as it is
      - - not 0
        - changes
      focus:
      - 1
    caption: Without a net force, inertia keeps the velocity as it is.
- id: physics-1/forces-and-newtons-laws/term/equilibrium
  term: equilibrium
  pronunciation: ee-kwih-LIB-ree-um
  plain: The state of an object whose forces add to 0, so that its velocity does not change. A later unit adds what keeps it from starting to turn.
  like: A tug of war that neither side is winning.
  example: A lamp that hangs still and an elevator that rises steadily are both in equilibrium.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 3
        - 0
        - "3 N"
      - - 0
        - 0
        - -3
        - 0
        - "3 N"
      guides: []
      angle: []
    caption: 'Equal forces in opposite directions on one object: the net force is 0.'
- id: physics-1/forces-and-newtons-laws/term/weight
  term: weight
  pronunciation: wayt
  plain: 'The force with which the Earth, or another planet or moon, pulls an object down: mg, in newtons. Mass, in kilograms, is the same everywhere; weight is not.'
  like: What your arms feel as you hold a heavy bag still.
  example: A 4.0 kg pack weighs 39.2 N on Earth and 6.48 N on the Moon.
  visual:
    kind: fntable
    params:
      in: mass (kg)
      out: weight (N)
      x:
      - "1"
      - "2"
      - "5"
      - "10"
      "y":
      - "9.8"
      - "19.6"
      - "49"
      - "98"
    caption: Near the ground each kilogram weighs 9.8 N.
- id: physics-1/forces-and-newtons-laws/term/normal-force
  term: normal force
  pronunciation: NOR-mul forss
  plain: The push of a surface on an object that touches it, at right angles to the surface. It is as large as it must be to keep the object from sinking in.
  like: A mattress that pushes back as hard as you press on it.
  example: A level table pushes up on a 3 kg pot with 29.4 N.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 1.5
        - 2.6
        - "N"
      guides:
      - - -3
        - 1.73
        - 3
        - -1.73
      angle: []
    caption: On a tilted surface (dashed) the normal force N points straight out of the surface, not straight up.
- id: physics-1/forces-and-newtons-laws/term/tension
  term: tension
  pronunciation: TEN-shun
  plain: The pull that a taut rope, cord or string gives to what is tied to it. It points along the rope, away from the object.
  like: The tug you feel when a dog reaches the end of its leash.
  example: A cord that holds a 0.80 kg plant at rest has a tension of 7.84 N.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - -4
        - 0
        - -1.5
        - 0
        - T
      - - 4
        - 0
        - 1.5
        - 0
        - T
      guides:
      - - -1.5
        - 0
        - 1.5
        - 0
      angle: []
    caption: A light rope between two hands pulls each hand toward the middle with the same tension T.
- id: physics-1/forces-and-newtons-laws/term/spring-constant
  term: spring constant
  pronunciation: spring KON-stunt
  plain: 'The number k that says how stiff a spring is: the force in newtons for each meter of stretch or squeeze.'
  like: The difference between the spring in a pen and one in a car.
  example: A spring that needs 10 N for 4 cm has k = 10 ÷ 0.04 = 250 N/m.
  visual:
    kind: graph
    params:
      fn: line
      m: 2.5
      c: 0
      xr:
      - 0
      - 8
      yr:
      - 0
      - 22
      points:
      - - 4
        - 10
        - "4 cm, 10 N"
    caption: Force in newtons against stretch in centimeters. The slope is 2.5 N for each cm, or 250 N/m.
- id: physics-1/forces-and-newtons-laws/term/coupled-system
  term: coupled system
  pronunciation: KUP-uld SIS-tum
  plain: Two or more bodies that move together. In this unit they are tied by one rope over a fixed pulley, or stand in a row, and they share one size of acceleration.
  like: The cars of a train.
  example: A cart on a track and a weight that hangs from its string over a pulley.
  visual:
    kind: note
    params:
      lines:
      - a = [[net driving force|total mass]]
      - then T from one part alone
    caption: The whole system first, one part second.
- id: physics-1/forces-and-newtons-laws/term/atwood-machine
  term: Atwood machine
  pronunciation: AT-wood muh-SHEEN
  plain: Two weights that hang from the two ends of one rope over a pulley.
  like: Two buckets in a well, one going down as the other comes up.
  example: With 4 kg and 6 kg it speeds up at 1.96 m/s², a fifth of g.
  visual:
    kind: note
    params:
      lines:
      - 'drives: (m_{2} − m_{1})g'
      - 'moves: m_{1} + m_{2}'
    caption: The difference of the weights drives, and the sum of the masses is moved.
- id: physics-1/forces-and-newtons-laws/term/static-friction
  term: static friction
  pronunciation: STAT-ik FRIK-shun
  plain: The friction between surfaces that do not slide over each other. It is as large as needed to prevent the slide, up to the limit μ_{s}F_{N}.
  like: A hand that pushes back as hard as you push, until it gives way.
  example: With a limit of 50 N, a push of 40 N is met by 40 N of static friction.
  visual:
    kind: fntable
    params:
      in: push (N)
      out: friction (N)
      x:
      - 0
      - 20
      - 40
      - 50
      "y":
      - 0
      - 20
      - 40
      - 50
    caption: A box with a limit of 50 N. Up to the limit, static friction equals the push.
- id: physics-1/forces-and-newtons-laws/term/kinetic-friction
  term: kinetic friction
  pronunciation: kih-NET-ik FRIK-shun
  plain: The friction between surfaces that slide over each other. It points against the sliding and has the size μ_{k}F_{N}.
  like: The steady rub of a sled on snow.
  example: With μ_{k} = 0.35 and F_{N} = 100 N, kinetic friction is 35 N.
  visual:
    kind: note
    params:
      lines:
      - f_{k} = μ_{k}F_{N}
      - 'direction: against the sliding'
    caption: For one normal force, kinetic friction has about one size, whatever the push along the surface.
- id: physics-1/forces-and-newtons-laws/term/coefficient-of-friction
  term: coefficient of friction
  pronunciation: koh-uh-FISH-unt uv FRIK-shun
  plain: The number μ that says how strongly two surfaces grip. It has no unit. Kinetic friction divided by the normal force is μ_{k}. The largest static friction divided by the normal force is μ_{s}.
  like: A low number for ice under a skate, a high one for rubber on a dry road.
  example: If 200 N of normal force allow at most 80 N of static friction, μ_{s} = 0.40.
  visual:
    kind: fntable
    params:
      in: F_N (N)
      out: friction (N)
      x:
      - 10
      - 20
      - 40
      - 80
      "y":
      - 3
      - 6
      - 12
      - 24
    caption: 'Kinetic friction for μ_{k} = 0.30: always 0.30 of the normal force.'
- id: physics-1/forces-and-newtons-laws/term/drag
  term: drag
  pronunciation: drag
  plain: 'The force with which air or water holds back a body that moves through it. It grows with speed: for everyday sizes and speeds, with the square of the speed.'
  like: The push you feel when you wade fast through a pool.
  example: At twice the speed a cyclist meets four times the drag.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 0
      k: 0
      xr:
      - 0
      - 4
      yr:
      - 0
      - 16
      points:
      - - 1
        - 1
        - "1"
      - - 2
        - 4
        - "4"
      - - 3
        - 9
        - "9"
    caption: 'Drag against speed, each measured in multiples of a first value: speed 2 gives drag 4, speed 3 gives drag 9.'
- id: physics-1/forces-and-newtons-laws/term/terminal-velocity
  term: terminal velocity
  pronunciation: TUR-mih-nul vuh-LOSS-ih-tee
  plain: The steady velocity of a falling body on which the forces balance. In air that means that the drag is as large as the weight. A body let go from rest comes closer and closer to it.
  like: A feather that floats down without getting any faster.
  example: In a model with the drag coefficient C_{d} = 0.50, a round ball of ice 2 cm across falls at about 20 m/s and no faster.
  visual:
    kind: value_rows
    params:
      headings:
      - Speed
      - Drag
      - a
      rows:
      - - "0"
        - "0"
        - g
      - - half
        - ¼ mg
        - ¾ g
      - - terminal
        - mg
        - "0"
      focus:
      - 3
    caption: A body dropped from rest through air, with drag that grows as v². As the speed grows, the acceleration a shrinks to 0.
- id: physics-1/forces-and-newtons-laws/term/angle-of-repose
  term: angle of repose
  pronunciation: ANG-gul uv rih-POHZ
  plain: The steepest tilt at which an object stays at rest on a surface, held by static friction alone. Its tangent is μ_{s}.
  like: How far you can tip a tray before the cups slide.
  example: For μ_{s} = 0.40 it is about 22°.
  visual:
    kind: fntable
    params:
      in: μ_s
      out: angle
      x:
      - "0.25"
      - "0.50"
      - "0.75"
      - "1.00"
      "y":
      - "14°"
      - "27°"
      - "37°"
      - "45°"
    caption: tan θ = μ_{s}, with the angles rounded to whole degrees.
- id: physics-1/forces-and-newtons-laws/term/uniform-circular-motion
  term: uniform circular motion
  pronunciation: YOO-nih-form SUR-kyuh-ler MOH-shun
  plain: Motion around a circle at a steady speed. The speed stays the same, and the direction of the velocity turns all the time.
  like: A child on a merry-go-round at full, steady speed.
  example: The tip of a clock's second hand is in uniform circular motion if the hand sweeps smoothly.
  visual:
    kind: circle
    params:
      deg: 60
      show:
      - arc
      labels:
        r: r
        s: vΔt
        theta: θ
    caption: In the time Δt a body at speed v covers the arc vΔt, and the radius r turns through the angle θ.
- id: physics-1/forces-and-newtons-laws/term/period
  term: period
  pronunciation: PEER-ee-ud
  plain: The time T for one full lap of a circle.
  like: The time from one pass of the same horse on a merry-go-round to the next.
  example: A wheel that turns 5 times a second has a period of 0.20 s.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - One lap
        - "2πr"
      - - Time for it
        - T
      - - Speed
        - v = 2πr ÷ T
    caption: The period ties the speed to the radius.
- id: physics-1/forces-and-newtons-laws/term/centripetal-acceleration
  term: centripetal acceleration
  pronunciation: sen-TRIP-ih-tul ak-sel-er-AY-shun
  plain: The acceleration toward the center of a circular path, of size v²/r. It changes the direction of the velocity, not the speed.
  like: The steady tug on a leash that makes a dog run in a circle around you.
  example: At 8 m/s on a bend of radius 32 m it is 64 ÷ 32 = 2.0 m/s².
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 3
        - 3
        - 3
        - v
      - - 0
        - 3
        - 0
        - 1
        - a
      guides:
      - - 0
        - 0
        - 0
        - 1
      angle: []
    caption: 'For a body on a circle around (0, 0): the velocity v runs along the circle and the acceleration a points to the center.'
- id: physics-1/forces-and-newtons-laws/term/banked-curve
  term: banked curve
  pronunciation: bankt kurv
  plain: A bend in a road or a track that is tilted, higher on the outside, so that the push of the surface leans toward the center of the bend.
  like: The steep turns at the ends of a cycling track.
  example: A bend of radius 60 m banked at 10° needs no sideways grip at about 10 m/s.
  visual:
    kind: note
    params:
      lines:
      - F_{N} cos θ = mg
      - F_{N} sin θ = [[mv²|r]]
      - tan θ = [[v²|rg]]
    caption: A banked curve without friction. The third line is the second divided by the first.
```
