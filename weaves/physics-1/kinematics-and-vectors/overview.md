---
id: dc5a1bcc-5789-5f47-bb2c-ed90bd6a30d3
slug: overview
title: Kinematics and vectors
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/kinematics-and-vectors
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - units-and-dimensional-analysis
  - vectors-and-components
  - position-velocity-and-acceleration
  - motion-graphs-and-1d-kinematics
  - free-fall
  - projectile-and-relative-motion
  - range-and-flight-time
  - relative-velocity-and-reference-frames
---

# Kinematics and vectors

## The story

This unit describes motion before it asks what causes it. It starts with measuring: units, and a check that catches wrong formulas. It then trades slanted arrows for pairs of numbers, gives position, velocity and acceleration exact meanings, and reads them from graphs. One area under one line gives the four equations of constant acceleration. Free fall, projectiles, range and relative velocity put those few ideas to work, first along a line and then in two dimensions. In the problems each thing that moves counts as a point, and the air is left out unless it is named.

## In picture-book words

```quarry-eli5
text: |-
  Spread a blanket on the grass and let an ant walk straight across it. While the ant walks, pull the blanket slowly sideways. To the blanket, the ant goes straight across. A friend who sits on the grass sees something else: the ant moves along a slant, because the blanket carries it sideways all the while.

  Neither view is wrong. One is measured from the blanket, and the other is measured from the grass. The slant your friend sees is two plain motions laid together: the ant's own walk, and the slide of the blanket.

  That is how this unit works. A motion that looks hard is taken apart into motions along straight lines. Each of those is a short calculation, and the clock ties them together again.
visual:
  kind: vector_plane
  params:
    arrows:
    - - 0
      - 0
      - 4
      - 0
      - blanket
    - - 4
      - 0
      - 4
      - 2
      - ant
    - - 0
      - 0
      - 4
      - 2
      - seen
    guides: []
    angle: []
  caption: In the same time the blanket slides 4 squares and the ant walks 2 squares across it. Your friend sees the slant.
```

## The plan

```quarry-plan
know:
- A square or a cube of a unit squares or cubes the conversion factor.
- The component along the axis the angle is measured from takes the cosine; the other takes the sine.
- The slope of position against time is velocity. The slope of velocity against time is acceleration, and the area under it is displacement.
- 'In free fall with +y upward, a = −9.8 m/s² all the way: going up, at the top and coming down.'
- A projectile's horizontal and vertical motions share only the time.
rebuild:
- The four constant-acceleration equations. Rebuild them from the trapezoid under the velocity graph, together with v = v_{0} + at.
- Flight time and range on level ground. Rebuild them from the time to the top, doubled, times the steady forward speed.
- A formula you half remember. Test it by its dimensions.
sheet:
- v = v_{0} + at; Δx = [[1|2]](v_{0} + v)t; Δx = v_{0}t + [[1|2]]at²; v² = v_{0}² + 2aΔx.
- R = √{R_{x}² + R_{y}²} and tan θ = [[R_{y}|R_{x}]] for R_{x} ≠ 0, with the direction read from the signs of R_{x} and R_{y}.
- 'Level ground: T = [[2v_{0} sin θ|g]], H = [[v_{0}² sin²θ|2g]], R = [[v_{0}² sin 2θ|g]].'
- v_{AC} = v_{AB} + v_{BC} and v_{BA} = −v_{AB}.
devices:
- 'Down by slopes, back by areas: position, velocity, acceleration.'
- Same signs speed up, different signs slow down.
- 'Inner letters match and drop out: AB and BC make AC.'
```

## Refreshers

```quarry-refresh
id: physics-1/kinematics-and-vectors/refresh/right-triangle-sine-and-cosine
title: Right-triangle sine and cosine
plain: In a right triangle, pick one of the two smaller angles and call it θ. The longest side is the hypotenuse. The cosine of θ is the side next to θ divided by the hypotenuse, and the sine of θ is the side across from θ divided by the hypotenuse. So if you know the hypotenuse and θ, two multiplications give you the other sides.
why: All right triangles with the same θ have the same shape, one a scaled copy of another. Scaling multiplies every side by the same number, so the ratio of two sides depends only on θ.
steps:
- 'The problem: a ramp 5.0 m long rises at 20° from the ground. How high is its top, and how much ground does it cover?'
- The ramp is the hypotenuse, because it lies across from the right angle.
- The height is across from the 20° angle, so it is 5.0 sin 20° ≈ 5.0 × 0.342 = 1.71 m.
- The ground is next to the angle, so it is 5.0 cos 20° ≈ 5.0 × 0.940 = 4.70 m.
- 'Check: √{1.71² + 4.70²} ≈ 5.0, the length of the ramp.'
tryit:
- id: physics-1/kinematics-and-vectors/refresh/right-triangle-sine-and-cosine/try/hypotenuse-18-angle-30
  q: The hypotenuse is 18 cm and θ is 30°. How long is the side across from θ?
  a: "9 cm, because 18 sin 30° = 18 × [[1|2]] = 9."
- id: physics-1/kinematics-and-vectors/refresh/right-triangle-sine-and-cosine/try/hypotenuse-13-side-5
  q: The hypotenuse is 13 m and the side next to θ is 5 m. What is cos θ, and how long is the third side?
  a: cos θ = [[5|13]], and the third side is √{169 − 25} = 12 m.
counter:
- wrong: The horizontal side always takes the cosine.
  why: The names go by the angle. If θ is measured from the vertical, the vertical side is the one next to it.
  right: The side next to θ takes the cosine, whichever way it lies.
tips:
- Both sides must come out shorter than the hypotenuse, since the sine and the cosine of an angle between 0° and 90° are less than 1.
visual:
  kind: triangle
  params:
    hi:
    - opp
    - adj
    labels:
      opp: "1.71 m"
      adj: "4.70 m"
      hyp: "5.0 m"
  caption: 'A 5.0 m ramp at θ = 20°: 5.0 sin θ is its height, and 5.0 cos θ is the ground it covers.'
```

```quarry-refresh
id: physics-1/kinematics-and-vectors/refresh/powers-of-ten-and-scientific-notation
title: Powers of ten and scientific notation
plain: Scientific notation writes a positive number as a number that is at least 1 and less than 10, times a power of ten. A negative number is written the same way, with a minus sign in front. So 72,000 is 7.2 × 10⁴, and 0.0045 is 4.5 × 10^{−3}. The digits in front are the **significant figures**. In a measured number they are the ones that the measurement supports. This unit gives most results to three of them and writes ≈ where it has rounded.
why: The power of ten carries the size, and the digits in front carry the detail. Multiplying two powers of ten adds the exponents, because 10² × 10³ is ten written as a factor five times.
steps:
- 'The problem: a machine turns out 72,000 m of thread in 3,600 s. How much is that each second?'
- 'Write both in scientific notation: 7.2 × 10⁴ and 3.6 × 10³, because then the digits and the sizes can be handled one at a time.'
- 'Divide the front numbers: [[7.2|3.6]] = 2.0.'
- 'Subtract the exponents: 10^{4 − 3} = 10¹, because dividing takes factors of ten away.'
- 'Together: 2.0 × 10¹ = 20 m each second. Check: 20 × 3,600 = 72,000.'
tryit:
- id: physics-1/kinematics-and-vectors/refresh/powers-of-ten-and-scientific-notation/try/product
  q: Compute (4 × 10⁵) × (3 × 10^{−2}).
  a: "1.2 × 10⁴, because 4 × 3 = 12, 5 − 2 = 3, and 12 × 10³ = 1.2 × 10⁴."
- id: physics-1/kinematics-and-vectors/refresh/powers-of-ten-and-scientific-notation/try/three-figures
  q: Round 0.064172 to three significant figures, and write it in scientific notation.
  a: "0.0642, which is 6.42 × 10^{−2}. The zeros in front only place the decimal point, so they do not count."
counter:
- wrong: "10^{−3} is a negative number."
  why: 'A negative exponent divides: 10^{−3} = [[1|10³]].'
  right: "10^{−3} = 0.001, a small positive number."
tips:
- Keep one or two extra digits while you work, and round only the last result.
visual:
  kind: note
  params:
    lines:
    - 'kilo (k): 10³ = 1,000'
    - 'centi (c): 10^{−2} = 0.01'
    - 'milli (m): 10^{−3} = 0.001'
  caption: 'Three prefixes to know: a kilometer is 1,000 m, a centimeter 0.01 m and a millimeter 0.001 m.'
```

```quarry-refresh
id: physics-1/kinematics-and-vectors/refresh/solving-a-quadratic-equation
title: Solving a quadratic equation
plain: 'An equation with an unknown squared, such as 2t² − 7t + 3 = 0, can have two solutions. Bring everything to one side so that the other side is 0, read off the three numbers a, b and c in at² + bt + c = 0, and put them into the quadratic formula: t = [[−b ± √{b² − 4ac}|2a]]. The sign ± means that you work it out twice, once with + and once with −.'
why: 'A square hides a sign: both 5² and (−5)² are 25. Undoing the square of a number other than 0 therefore gives two values, and the ± keeps both.'
steps:
- 'The problem: solve 2t² − 7t = −3.'
- 'Add 3 to both sides: 2t² − 7t + 3 = 0, because the formula needs 0 on one side.'
- Read off a = 2, b = −7 and c = 3, each with its sign.
- 'Put them in: t = [[7 ± √{49 − 24}|4]] = [[7 ± 5|4]].'
- 'So t = 3 or t = 0.5. Check both: 2 × 9 − 7 × 3 = 18 − 21 = −3, and 2 × 0.25 − 7 × 0.5 = 0.5 − 3.5 = −3.'
tryit:
- id: physics-1/kinematics-and-vectors/refresh/solving-a-quadratic-equation/try/factors
  q: Solve t² − t − 6 = 0.
  a: t = 3 or t = −2, because [[1 ± √{1 + 24}|2]] = [[1 ± 5|2]].
- id: physics-1/kinematics-and-vectors/refresh/solving-a-quadratic-equation/try/no-middle-term
  q: Solve 5t² = 80 for a time t after 0.
  a: t = 4, because t² = 16 and only the positive solution is after 0.
counter:
- wrong: Both solutions of the equation always answer the question.
  why: The equation knows nothing of the story. If the motion in the story begins at time 0, a time before 0 solves the equation and is no answer.
  right: Find both, then keep those that fit the story.
tips:
- If b² − 4ac is negative, no real number solves the equation. In a motion problem that means the thing never gets there.
visual:
  kind: note
  params:
    lines:
    - at² + bt + c = 0
    - t = [[−b ± √{b² − 4ac}|2a]]
  caption: The quadratic formula, for a ≠ 0.
```

## Vocabulary

```quarry-vocab
- id: physics-1/kinematics-and-vectors/term/si-units
  term: SI units
  pronunciation: ess-eye YOO-nits
  plain: 'The one set of units that science shares. This course starts from three of them: the meter for length, the kilogram for mass and the second for time.'
  like: One currency that every shop accepts.
  example: A speed in SI units is in meters per second.
  visual:
    kind: note
    params:
      lines:
      - 'length: meter, m'
      - 'mass: kilogram, kg'
      - 'time: second, s'
    caption: The three SI units of this unit.
- id: physics-1/kinematics-and-vectors/term/dimension
  term: dimension
  pronunciation: dih-MEN-shun
  plain: 'The kind of quantity something is, whatever unit it is written in: a length L, a mass M, a time T, or powers of these multiplied together.'
  like: Dollars, euros and yen are units; money is the kind of thing.
  example: Miles per hour and meters per second both have the dimension L/T.
  visual:
    kind: note
    params:
      lines:
      - 'speed: L/T'
      - 'area: L²'
      - 'acceleration: L/T²'
    caption: Three quantities and their dimensions.
- id: physics-1/kinematics-and-vectors/term/dimensional-analysis
  term: dimensional analysis
  pronunciation: dih-MEN-shuh-nul uh-NAL-ih-sis
  plain: Testing or building a formula by checking that both sides, and all terms that are added, have the same dimension.
  like: Checking that a bill in dollars adds up only dollars.
  example: In x = vt the right side is (L/T) × T = L, a length, like the left side.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Speed v
        - L/T
      - - Times t
        - L/T × T
      - - Result
        - L
    caption: Speed times time leaves a length.
- id: physics-1/kinematics-and-vectors/term/vector
  term: vector
  pronunciation: VEK-ter
  plain: A quantity with a size and a direction, drawn as an arrow. Displacement, velocity and acceleration are vectors.
  like: '"Two streets over, toward the river" in place of "two streets away".'
  example: A wind of 4 m/s toward the north is a vector.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 3
        - 2
        - v
      guides:
      - - 3
        - 0
        - 3
        - 2
      angle: []
    caption: 'The vector v = (3, 2): 3 along x and 2 along y.'
- id: physics-1/kinematics-and-vectors/term/scalar
  term: scalar
  pronunciation: SKAY-ler
  plain: A quantity that is one number, usually with a unit, and has no direction, such as a mass, a time or a speed.
  like: The number of kilograms printed on a bag of flour.
  example: "12 s and 3 kg are scalars."
  visual:
    kind: note
    params:
      lines:
      - 'scalar: 5 m/s'
      - 'vector: 5 m/s toward the east'
    caption: A speed is a scalar; a velocity is a vector.
- id: physics-1/kinematics-and-vectors/term/magnitude
  term: magnitude
  pronunciation: MAG-nih-tood
  plain: The size of a vector, shown by the length of its arrow. It is never negative.
  like: The length of a road, whichever way you drive it.
  example: The vector (−8, 15) m has the magnitude 17 m.
  visual:
    kind: note
    params:
      lines:
      - R = √{R_{x}² + R_{y}²}
      - √{(−8)² + 15²} = 17
    caption: The magnitude from the components.
- id: physics-1/kinematics-and-vectors/term/component
  term: component
  pronunciation: kum-POH-nent
  aliases:
  - components
  plain: The part of a vector along one axis, a number with a sign. Two components, one for x and one for y, hold everything about a vector in a plane.
  like: Blocks east and blocks north in place of one slanted line.
  example: A 10 m move at 30° from +x has the components 8.66 m and 5.00 m.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 4
        - 0
        - x part
      - - 4
        - 0
        - 4
        - 3
        - "y"
      - - 0
        - 0
        - 4
        - 3
        - A
      guides: []
      angle: []
    caption: The two parts, placed head to tail, make the vector A.
- id: physics-1/kinematics-and-vectors/term/displacement
  term: displacement
  pronunciation: dis-PLAYSS-ment
  plain: The change of position, end minus start, with its direction. It ignores the path taken between the two.
  like: How far off you parked from where you began, not the miles on the meter.
  example: One full lap of a track is a displacement of 0.
  visual:
    kind: walk
    params:
      lo: -2
      hi: 6
      start: 1
      moves:
      - 4
      - -2
    caption: 'From 1 to 3: a displacement of +2, although the steps add up to 6.'
- id: physics-1/kinematics-and-vectors/term/velocity
  term: velocity
  pronunciation: vuh-LOSS-ih-tee
  plain: The rate at which position changes, with its direction, in meters per second. Average velocity is displacement divided by time.
  like: A speedometer reading together with a compass heading.
  example: Moving 12 m west in 4 s is an average velocity of 3 m/s west.
  visual:
    kind: graph
    params:
      fn: line
      m: 2
      c: 0
      xr:
      - 0
      - 4
      yr:
      - 0
      - 9
      points:
      - - 0
        - 0
        - "0 s"
      - - 3
        - 6
        - "3 s, 6 m"
    caption: Position against time. The slope, 6 m in 3 s, is a velocity of 2 m/s.
- id: physics-1/kinematics-and-vectors/term/speed
  term: speed
  pronunciation: speed
  plain: The size of the velocity, without its direction. Average speed is the distance covered divided by the time.
  like: What the needle on a dashboard shows.
  example: Velocities of +5 m/s and −5 m/s have the same speed, 5 m/s.
  visual:
    kind: value_rows
    params:
      headings:
      - Velocity
      - Speed
      rows:
      - - "+5 m/s"
        - "5 m/s"
      - - −5 m/s
        - "5 m/s"
      focus: []
    caption: Opposite velocities, equal speeds.
- id: physics-1/kinematics-and-vectors/term/acceleration
  term: acceleration
  pronunciation: ak-sel-er-AY-shun
  plain: The rate at which velocity changes, in meters per second, per second. Speeding up, slowing down and turning are all accelerations.
  like: 'On a straight road: how fast the speedometer''s needle moves, not where it stands.'
  example: From 3 m/s to 11 m/s in 4 s is an average acceleration of 2 m/s².
  visual:
    kind: graph
    params:
      fn: line
      m: 2
      c: 3
      xr:
      - 0
      - 4
      yr:
      - 0
      - 12
      points:
      - - 0
        - 3
        - "3 m/s"
      - - 4
        - 11
        - "11 m/s"
    caption: Velocity against time. The slope, 8 m/s in 4 s, is an acceleration of 2 m/s².
- id: physics-1/kinematics-and-vectors/term/kinematics
  term: kinematics
  pronunciation: kin-uh-MAT-iks
  plain: The description of motion by position, velocity, acceleration and time, without asking what causes it.
  like: Reporting a match without explaining the tactics.
  example: Finding how long a drop takes is kinematics. Asking why things fall is not.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Position
        - 'slope: velocity'
      - - Velocity
        - 'slope: accel.'
      - - Acceleration
        - 'area: back up'
    caption: Slopes lead from position to velocity to acceleration, and areas lead back.
- id: physics-1/kinematics-and-vectors/term/free-fall
  term: free fall
  pronunciation: FREE fawl
  plain: Motion under gravity alone. Near the ground its acceleration is about 9.8 m/s² downward, whatever the mass, going up as well as down.
  like: A ball in the air after it leaves your hand and before anything touches it.
  example: After 1 s of falling from rest, the speed is 9.8 m/s.
  visual:
    kind: fntable
    params:
      in: time (s)
      out: speed
      x:
      - "0"
      - "1"
      - "2"
      - "3"
      "y":
      - "0"
      - "9.8"
      - "19.6"
      - "29.4"
    caption: 'Dropped from rest: the speed in m/s grows by 9.8 every second.'
- id: physics-1/kinematics-and-vectors/term/reference-frame
  term: reference frame
  pronunciation: REF-er-ens fraym
  plain: The surroundings that an observer treats as standing still, and from which positions and velocities are measured.
  like: The train, for a passenger; the platform, for someone waiting.
  example: In the train's frame your seat is at rest. In the platform's frame it moves.
  visual:
    kind: value_rows
    params:
      headings:
      - Frame
      - Your seat
      rows:
      - - the train
        - "0 m/s"
      - - the platform
        - "20 m/s"
      focus: []
    caption: One seat in two frames, on a train that runs at 20 m/s.
- id: physics-1/kinematics-and-vectors/term/projectile-motion
  term: projectile motion
  pronunciation: pruh-JEK-tul MOH-shun
  aliases:
  - projectile
  plain: 'The motion of a projectile, an object that has been launched and moves under gravity alone: steady sideways, free fall up and down.'
  like: A thrown ball between the hand and the ground.
  example: Water from a hose is in projectile motion if the air hardly slows it.
  visual:
    kind: note
    params:
      lines:
      - 'across: x = v_{0x}t'
      - 'up: y = y_{0} + v_{0y}t − [[1|2]]gt²'
      - 'one clock: t'
    caption: Two motions that share one clock. Here x counts from the launch point.
- id: physics-1/kinematics-and-vectors/term/trajectory
  term: trajectory
  pronunciation: truh-JEK-tuh-ree
  plain: The path that a moving object follows through space. Near the ground and with no air resistance, a projectile's trajectory is a parabola unless it moves straight up and down.
  like: The trail a sparkler leaves in the dark.
  example: A ball launched at 45° and 14 m/s follows y = x − [[x²|20]].
  visual:
    kind: graph
    params:
      fn: square
      a: -0.05
      h: 10
      k: 5
      xr:
      - 0
      - 20
      yr:
      - 0
      - 7
      points:
      - - 0
        - 0
        - launch
      - - 10
        - 5
        - top
      - - 20
        - 0
        - landing
    caption: 'Height against distance in meters for a launch at 45° and 14 m/s: top at 5 m, landing at 20 m.'
- id: physics-1/kinematics-and-vectors/term/range
  term: range
  pronunciation: raynj
  plain: The horizontal distance from the launch of a projectile to its landing.
  like: How far a long jumper gets, measured along the ground.
  example: At 14 m/s and 45° over level ground, the range is 20 m.
  visual:
    kind: note
    params:
      lines:
      - R = [[v_{0}² sin 2θ|g]]
      - only for a level landing
    caption: The range over level ground.
- id: physics-1/kinematics-and-vectors/term/relative-velocity
  term: relative velocity
  pronunciation: REL-uh-tiv vuh-LOSS-ih-tee
  aliases:
  - Galilean velocity rule
  plain: 'The velocity of one thing measured from another. Velocities chain by adding: v_{AC} = v_{AB} + v_{BC}.'
  like: How fast the car in the next lane creeps past your window.
  example: Two cars go the same way at 30 and 26 m/s. Measured from the slower one, the faster one moves forward at 4 m/s.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 5
        - 0
        - P
      - - 0
        - 0
        - 0
        - 3
        - Q
      - - 0
        - 3
        - 5
        - 0
        - P−Q
      guides: []
      angle: []
    caption: Two ships' velocities, P and Q. The arrow from the head of Q to the head of P is P's velocity measured from Q.
```
