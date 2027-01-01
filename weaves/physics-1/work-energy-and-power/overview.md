---
id: "3af74e51-b003-5b7d-8c46-665c8c550463"
slug: overview
title: Work, energy, and power
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/work-energy-and-power
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - work-done-by-a-constant-force
  - work-and-the-work-energy-theorem
  - work-done-by-a-changing-force
  - conservative-forces-and-potential-energy
  - potential-energy-and-energy-curves
  - conservation-of-mechanical-energy
  - friction-and-other-nonconservative-forces
  - mechanical-power-and-efficiency
---

# Work, energy, and power

## The story

This unit follows motion by keeping accounts in place of drawing accelerations. It starts with work, which is force counted along a distance, and shows that the net work on an object is the change in its kinetic energy. Forces that change along the way, such as the pull of a spring, are handled with an area. Gravity and springs give back what is put into them, which leads to potential energy, to graphs that show where an object can go, and to the conservation of mechanical energy. The last two lessons add friction and motors, power and efficiency. In the problems, unless one of these is named: the air is still and takes no energy, nothing spins, springs are light and ideal, a surface stays at rest, and all heights are near the ground.

## In picture-book words

```quarry-eli5
text: |-
  Push a bicycle up a hill. Every step costs you effort. At the top you climb on, let go of the brakes and roll, and the bicycle runs faster and faster although nobody is pushing it. What you put in on the way up comes back as speed on the way down.

  Physics keeps books on this. What your push does on the way up is called work. What the bicycle holds because it is high up is potential energy, and what it holds because it moves is kinetic energy. Rolling down changes the one into the other, and as long as nothing rubs, the total stays the same.

  Then you squeeze the brakes. The bicycle slows down, and the brakes get warm. That is where the energy of the motion went. With such books you can tell how fast you will be at the bottom without following every bend of the road. Compare the start with the end, and count what the brakes and the air took.
visual:
  kind: vega_lite
  params:
    spec:
      title: Share of the energy (%)
      data:
        values:
        - at: Top
          kind: height
          p: 100
        - at: Top
          kind: motion
          p: 0
        - at: Halfway
          kind: height
          p: 50
        - at: Halfway
          kind: motion
          p: 50
        - at: Bottom
          kind: height
          p: 0
        - at: Bottom
          kind: motion
          p: 100
      mark: bar
      encoding:
        x:
          field: at
          type: nominal
          title: Place on the hill
        "y":
          field: p
          type: quantitative
          title: Share (%)
          scale:
            domain:
            - 0
            - 125
        color:
          field: kind
          type: nominal
  caption: 'Rolling from rest with no brakes and no air resistance: all height at the top, half and half at half the height, all motion at the bottom.'
```

## The plan

```quarry-plan
know:
- W = Fd cos θ. Along the motion the work is positive, against it negative, at a right angle zero.
- K = [[1|2]]mv², and the net work on an object is ΔK.
- U_{g} = mgy and U_{s} = [[1|2]]kx².
- If only gravity and springs do work, K + U stays the same.
- Kinetic friction from a surface at rest takes f_{k}d out of K + U, with d measured along the path.
- Power is work divided by time. For a force along the motion it is also force times speed.
rebuild:
- The work-energy theorem. Rebuild it from v_{f}² − v_{i}² = 2aΔx, multiplied by [[1|2]]m.
- The [[1|2]] in [[1|2]]kx². Rebuild it from the triangle under the line F = kx.
- The speed √{2gh} after a drop from rest. Rebuild it from mgh = [[1|2]]mv².
sheet:
- W_{net} = K_{f} − K_{i}; W_{c} = −ΔU; W_{nc} = ΔK + ΔU.
- K_{i} + U_{i} + W_{other} = K_{f} + U_{f} + f_{k}d.
- 'F_{x} = −[[ΔU|Δx]] for a tiny step: valley stable, hilltop unstable, turning point where U = E on a slope.'
- P_{avg} = [[W|Δt]]; P = Fv cos θ; e = [[P_{out}|P_{in}]]; 1 hp ≈ 746 W; 1 kWh = 3,600,000 J.
devices:
- With it plus, against it minus, across it nothing.
- Twice the speed, four times the energy. Twice the stretch, four times the energy.
- 'Out over in: what you get, divided by what you pay.'
```

## Refreshers

```quarry-refresh
id: physics-1/work-energy-and-power/refresh/the-cosine-from-0-to-180
title: The cosine from 0° to 180°
plain: Take an arrow of length 1 that points along +x, and turn it. The cosine of the angle tells how far the arrow reaches along x. At 0° it reaches 1. At 60° it reaches [[1|2]]. At 90° it points straight up and reaches 0. Beyond 90° it leans back, so the cosine is negative, down to −1 at 180°. An arrow of another length reaches its length times the cosine.
why: In a right triangle the cosine is the side next to the angle divided by the hypotenuse. With a hypotenuse of 1, that side is the reach along x. Letting the reach be negative carries the idea past 90°.
steps:
- 'The problem: an arrow 8 units long points 120° away from +x. How far does it reach along x?'
- "120° is 60° short of straight back, so cos 120° = −cos 60° = −[[1|2]], because the arrow leans back as far as an arrow at 60° leans forward."
- 'Multiply by the length: 8 × (−[[1|2]]) = −4.'
- The arrow reaches 4 units backward. The minus sign is the direction.
tryit:
- id: physics-1/work-energy-and-power/refresh/the-cosine-from-0-to-180/try/length-20-at-135
  q: An arrow 20 units long points 135° away from +x. How far does it reach along x?
  a: About −14.1, because cos 135° = −cos 45° ≈ −0.707.
- id: physics-1/work-energy-and-power/refresh/the-cosine-from-0-to-180/try/reach-3-of-5
  q: An arrow 5 units long reaches 3 units along +x. What angle does it make with +x?
  a: About 53.1°, because cos θ = [[3|5]] = 0.6.
counter:
- wrong: A cosine cannot be negative, because no side of a triangle is.
  why: Past 90° the arrow leans back. The cosine is its reach along +x, and that can point back.
  right: The cosine is negative for angles between 90° and 180°.
tips:
- 'A quick picture settles the sign: leaning forward is positive, straight up is 0, leaning back is negative.'
visual:
  kind: vector_plane
  params:
    arrows:
    - - 0
      - 0
      - 6
      - 0
      - +x
    - - 0
      - 0
      - -3
      - 4
      - "5"
    guides:
    - - -3
      - 4
      - -3
      - 0
    angle: []
  caption: An arrow of length 5 that leans back. The dashed line meets the x axis at −3, so cos θ = −[[3|5]], and θ, measured from +x, is about 127°.
```

```quarry-refresh
id: physics-1/work-energy-and-power/refresh/undoing-a-square
title: Undoing a square
plain: Many equations of this unit hold a squared letter, such as 54 = [[1|2]] × 3 × v². Get the square alone on one side first. Then take the square root of both sides. Unless the square is 0, two numbers have it, one positive and one negative, so think about which one the question means. A speed is never negative.
why: The square root asks which number was squared. If v² = 36, then v is 6 or −6, because 6 × 6 and (−6) × (−6) are both 36.
steps:
- 'The problem: solve 54 = [[1|2]] × 3 × v² for a speed v.'
- 'Multiply both sides by 2: 108 = 3v², because that removes the [[1|2]].'
- 'Divide both sides by 3: 36 = v², so the square stands alone.'
- 'Take the positive root: v = 6. Check: [[1|2]] × 3 × 36 = 54.'
tryit:
- id: physics-1/work-energy-and-power/refresh/undoing-a-square/try/solve-for-x
  q: Solve 2.5 = [[1|2]] × 20 × x² for a positive x.
  a: x = 0.5, because x² = [[2.5|10]] = 0.25.
- id: physics-1/work-energy-and-power/refresh/undoing-a-square/try/triple-x
  q: x becomes three times as large. What happens to 7x²?
  a: It becomes 9 times as large, because (3x)² = 9x².
counter:
- wrong: √{9 + 16} = 3 + 4 = 7.
  why: The root belongs to the whole sum, 25. And 7² is 49, not 25.
  right: √{9 + 16} = √{25} = 5. Add first, then take the root.
tips:
- Put your answer back into the first equation. It takes ten seconds and finds most slips.
visual:
  kind: fntable
  params:
    in: v
    out: v²
    x:
    - −6
    - −3
    - "0"
    - "3"
    - "6"
    "y":
    - "36"
    - "9"
    - "0"
    - "9"
    - "36"
    solve: "36"
  caption: 'Two inputs give 36: −6 and 6. A speed must be the 6.'
```

```quarry-refresh
id: physics-1/work-energy-and-power/refresh/areas-under-straight-lines
title: Areas under straight lines
plain: 'The space between a graph and the horizontal axis can often be cut into rectangles and triangles. A rectangle is width times height. A triangle is half of its width times its height. Where a slanted line runs from one height to another, the space is a trapezoid: its width times the average of the two heights. An area below the axis is counted as negative, and is then called a signed area.'
why: A diagonal cuts a rectangle into two equal triangles, so each is half of it. In a trapezoid, the part of the slanted line above the average height fills exactly the gap left below it.
steps:
- 'The problem: a line runs from (2, 10) to (6, 30). How large is the area between it and the horizontal axis?'
- The width is 6 − 2 = 4, because you count along the bottom.
- 'Cut off the rectangle below height 10: 4 × 10 = 40.'
- 'The triangle on top of it is 4 wide and 30 − 10 = 20 tall: [[1|2]] × 4 × 20 = 40.'
- 'Together 80. Check with the average height: [[10 + 30|2]] = 20, and 4 × 20 = 80.'
tryit:
- id: physics-1/work-energy-and-power/refresh/areas-under-straight-lines/try/one-triangle
  q: A line climbs from (0, 0) to (5, 12). What is the area under it?
  a: "30, because [[1|2]] × 5 × 12 = 30."
- id: physics-1/work-energy-and-power/refresh/areas-under-straight-lines/try/below-the-axis
  q: A graph stays at −4 from x = 1 to x = 4. What is its signed area?
  a: −12. It is 3 wide and 4 deep, and it lies below the axis, so it counts as negative.
counter:
- wrong: The area of a triangle is its width times its height.
  why: That is the whole rectangle around it.
  right: 'Take half: [[1|2]] × width × height.'
tips:
- Read the widths from the axis numbers and not from how wide the drawing looks.
visual:
  kind: vega_lite
  params:
    spec:
      title: A trapezoid of area 80
      data:
        values:
        - x: 2
          "y": 10
        - x: 6
          "y": 30
      layer:
      - mark: area
        encoding:
          x:
            field: x
            type: quantitative
            title: x
            scale:
              domain:
              - 0
              - 8
          "y":
            field: "y"
            type: quantitative
            title: "y"
            scale:
              domain:
              - 0
              - 35
      - mark:
          type: line
          strokeDash:
          - 5
          - 3
        data:
          values:
          - x: 2
            "y": 10
          - x: 6
            "y": 10
        encoding:
          x:
            field: x
            type: quantitative
          "y":
            field: "y"
            type: quantitative
  caption: The dashed line at height 10 cuts it into a rectangle of 40 and a triangle of 40.
```

```quarry-refresh
id: physics-1/work-energy-and-power/refresh/percent-as-a-decimal
title: Percent as a decimal
plain: Percent means "out of 100", so 85% is [[85|100]] = 0.85. To take 85% of an amount, multiply it by 0.85. To go the other way, from the part back to the whole, divide by 0.85. To write a fraction as a percent, divide and then multiply by 100.
why: If part = 0.85 × whole, then dividing both sides by 0.85 leaves the whole alone. Dividing undoes multiplying.
steps:
- 'The problem: 30 is 40% of some number. What is the number?'
- Write 40% as 0.40, because percent means out of 100.
- 'Write the sentence as an equation: 30 = 0.40 × n.'
- 'Divide both sides by 0.40: n = 75.'
- 'Check: 0.40 × 75 = 30. The whole is larger than the part, as it must be for a share below 100%.'
tryit:
- id: physics-1/work-energy-and-power/refresh/percent-as-a-decimal/try/find-the-percent
  q: What percent of 250 is 60?
  a: "24%, because [[60|250]] = 0.24."
- id: physics-1/work-energy-and-power/refresh/percent-as-a-decimal/try/find-the-whole
  q: "72 is 90% of which number?"
  a: "80, because [[72|0.90]] = 80."
counter:
- wrong: To undo "times 0.8", multiply by 1.2.
  why: "100 × 0.8 = 80, but 80 × 1.2 = 96."
  right: 'Divide by 0.8: 80 ÷ 0.8 = 100.'
tips:
- Before you calculate, ask whether the answer should be larger or smaller than the number you have.
visual:
  kind: note
  params:
    lines:
    - 'whole × 0.40 = part: 75 × 0.40 = 30'
    - 'part ÷ 0.40 = whole: 30 ÷ 0.40 = 75'
  caption: Multiply to get the part, divide to get the whole.
```

## Vocabulary

```quarry-vocab
- id: physics-1/work-energy-and-power/term/work
  term: work
  pronunciation: wurk
  plain: 'A force times the displacement along it: W = Fd cos θ for a constant force and a straight move. It is a number with a sign, measured in joules.'
  like: Moving a sofa counts. Leaning on a wall does not.
  example: A 20 N push along 3 m of motion does 60 J of work.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 8
        - 0
        - d
      - - 0
        - 0
        - 3
        - 2
        - F
      guides:
      - - 3
        - 2
        - 3
        - 0
      angle:
      - - 0
        - 1
        - θ
    caption: The part of F along d, up to the dashed line, does the work.
- id: physics-1/work-energy-and-power/term/joule
  term: joule
  pronunciation: jool
  aliases:
  - joules
  plain: 'The unit of work and of energy, written J: the work of a force of 1 N along 1 m. It equals 1 kg·m²/s².'
  like: Lifting a small apple by about one meter.
  example: A 2 kg cart moving at 1 m/s has 1 J of kinetic energy.
  visual:
    kind: note
    params:
      lines:
      - "1 J = 1 N·m"
      - "1 J = 1 kg·m²/s²"
    caption: One joule, written two ways.
- id: physics-1/work-energy-and-power/term/dot-product
  term: dot product
  pronunciation: dot PROD-ukt
  plain: 'A way to multiply two vectors that gives a plain number: size times size times the cosine of the angle between them, or F_{x}d_{x} + F_{y}d_{y}.'
  like: Asking how much two arrows agree.
  example: (3, 4) · (5, −2) = 15 − 8 = 7.
  visual:
    kind: fntable
    params:
      in: angle
      out: "10 · 3 · cos θ"
      x:
      - "0°"
      - "60°"
      - "90°"
      - "180°"
      "y":
      - "30"
      - "15"
      - "0"
      - −30
    caption: Arrows of sizes 10 and 3. Their dot product goes from 30 through 0 to −30.
- id: physics-1/work-energy-and-power/term/net-work
  term: net work
  pronunciation: net wurk
  plain: The sum of the works of all the forces on an object, each with its sign.
  like: The bottom line of a receipt with charges and refunds.
  example: "+50 J from a push and −20 J from friction make a net work of +30 J."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Push
        - "+50 J"
      - - Friction
        - −20 J
      - - Net work
        - "+30 J"
    caption: Works add with their signs.
- id: physics-1/work-energy-and-power/term/kinetic-energy
  term: kinetic energy
  pronunciation: kih-NET-ik EN-er-jee
  plain: 'The energy an object has because it moves: K = [[1|2]]mv². It is never negative and has no direction.'
  like: What the brakes must take away to stop you.
  example: A 3 kg ball at 4 m/s has K = [[1|2]] × 3 × 16 = 24 J.
  visual:
    kind: graph
    params:
      fn: square
      a: 0.5
      h: 0
      k: 0
      xr:
      - 0
      - 5
      yr:
      - 0
      - 14
      points:
      - - 2
        - 2
        - "2 J"
      - - 4
        - 8
        - "8 J"
    caption: K in joules against speed in m/s for a mass of 1 kg.
- id: physics-1/work-energy-and-power/term/work-energy-theorem
  term: work-energy theorem
  pronunciation: wurk EN-er-jee THEER-um
  plain: 'The net work on an object equals the change in its kinetic energy: W_{net} = K_{f} − K_{i}.'
  like: Deposits minus withdrawals equal the change in the balance.
  example: "30 J of net work on an object with K = 10 J leaves it with K = 40 J."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - K at the start
        - "10 J"
      - - Net work
        - "+30 J"
      - - K at the end
        - "40 J"
    caption: The net work is added to the kinetic energy that was there.
- id: physics-1/work-energy-and-power/term/spring-constant
  term: spring constant
  pronunciation: spring KON-stunt
  plain: 'The number k that tells how stiff a spring is: how many newtons it pulls back for each meter of stretch. Its unit is N/m.'
  like: A soft mattress has a small one, a car's suspension a large one.
  example: With k = 300 N/m, a stretch of 0.10 m pulls back with 30 N.
  visual:
    kind: graph
    params:
      fn: line
      m: 2
      c: 0
      xr:
      - 0
      - 5
      yr:
      - 0
      - 11
      points:
      - - 0
        - 0
        - relaxed
      - - 4
        - 8
        - "4 cm, 8 N"
    caption: Force in newtons against stretch in centimeters. The slope, 2 N for each cm, is k = 200 N/m.
- id: physics-1/work-energy-and-power/term/conservative-force
  term: conservative force
  pronunciation: kun-SUR-vuh-tiv forss
  plain: A force whose work between two points is the same on every path. Its work around a closed path is 0. Gravity and ideal springs are the examples here.
  like: A deposit you get back in full, by whichever road you return.
  example: 'Carry a stone up a tower and down again: gravity''s work adds up to 0 J.'
  visual:
    kind: value_rows
    params:
      headings:
      - Force
      - Round trip
      rows:
      - - gravity
        - "0 J"
      - - ideal spring
        - "0 J"
      - - friction
        - below 0 J
      focus:
      - 1
      - 2
    caption: The work of each force over a trip that ends where it began, with the friction of sliding over a floor at rest. The marked rows are conservative.
- id: physics-1/work-energy-and-power/term/nonconservative-force
  term: nonconservative force
  pronunciation: non-kun-SUR-vuh-tiv forss
  plain: A force whose work depends on the path taken, such as kinetic friction or air drag. It has no potential energy.
  like: 'A road toll: the longer way costs more, and nobody pays it back.'
  example: Friction of 5 N takes 10 J over a 2 m path and 20 J over a 4 m path between the same points.
  visual:
    kind: fntable
    params:
      in: path (m)
      out: work (J)
      x:
      - "2"
      - "4"
      - "6"
      "y":
      - −10
      - −20
      - −30
    caption: A friction force of 5 N on longer and longer paths between the same two points.
- id: physics-1/work-energy-and-power/term/potential-energy
  term: potential energy
  pronunciation: puh-TEN-shul EN-er-jee
  aliases:
  - gravitational potential energy
  - elastic potential energy
  plain: 'Energy that a conservative force can give back, fixed by position: mgy for gravity and [[1|2]]kx² for a spring. Its change is ΔU = −W_{c}.'
  like: Water behind a dam, ready to run down.
  example: A 2 kg book raised by 3 m gains 2 × 9.8 × 3 = 58.8 J.
  visual:
    kind: note
    params:
      lines:
      - 'gravity: U_{g} = mgy'
      - 'spring: U_{s} = [[1|2]]kx²'
      - 'either way: ΔU = −W_{c}'
    caption: The two potential energies of this unit.
- id: physics-1/work-energy-and-power/term/equilibrium
  term: equilibrium
  pronunciation: ee-kwuh-LIB-ree-um
  aliases:
  - stable equilibrium
  - unstable equilibrium
  plain: A place where the net force is 0. It is stable if the object comes back after a small nudge, and unstable if it moves away.
  like: A marble at the bottom of a bowl, or balanced on top of a ball.
  example: A relaxed spring holds a block on a smooth table in stable equilibrium.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 0
      k: 0
      xr:
      - -3
      - 3
      yr:
      - -1
      - 9
      points:
      - - 0
        - 0
        - stable
    caption: U against x. The bottom of the valley is a stable equilibrium.
- id: physics-1/work-energy-and-power/term/turning-point
  term: turning point
  pronunciation: TUR-ning poynt
  plain: A place where all of the energy is potential, U = E, on a sloping part of the curve. The object stops there for an instant and goes back.
  like: The highest point your feet reach on a swing.
  example: With U = x² and E = 4 J, the turning points are x = −2 m and x = 2 m.
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      h: 0
      k: 0
      xr:
      - -3
      - 3
      yr:
      - 0
      - 9
      hlines:
      - 4
      points:
      - - -2
        - 4
        - turns
      - - 2
        - 4
        - turns
    caption: U = x² in joules and the level line E = 4 J. They cross at the turning points.
- id: physics-1/work-energy-and-power/term/mechanical-energy
  term: mechanical energy
  pronunciation: muh-KAN-ih-kul EN-er-jee
  plain: Kinetic plus potential energy, E = K + U, with gravity and springs both counted in U.
  like: Cash and savings counted together.
  example: K = 12 J and U = 30 J make a mechanical energy of 42 J.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Kinetic
        - "12 J"
      - - Potential
        - "30 J"
      - - Mechanical
        - "42 J"
    caption: E = K + U.
- id: physics-1/work-energy-and-power/term/conservation-of-mechanical-energy
  term: conservation of mechanical energy
  pronunciation: kon-ser-VAY-shun uv muh-KAN-ih-kul EN-er-jee
  plain: 'While only gravity and springs do work, K + U has the same value at every moment: K_{i} + U_{i} = K_{f} + U_{f}.'
  like: Moving money between two of your own accounts.
  example: A smooth slide 5 m high gives every rider who starts from rest a speed of √{2 × 9.8 × 5} ≈ 9.9 m/s.
  visual:
    kind: value_rows
    params:
      headings:
      - Place
      - U
      - K
      rows:
      - - top
        - "40 J"
        - "0 J"
      - - middle
        - "20 J"
        - "20 J"
      - - bottom
        - "0 J"
        - "40 J"
      focus: []
    caption: Every row adds up to 40 J.
- id: physics-1/work-energy-and-power/term/thermal-energy
  term: thermal energy
  pronunciation: THUR-mul EN-er-jee
  plain: The energy of the disordered motion of the tiny particles inside things, and of the pulls between them. When friction adds to it, the surfaces get warmer.
  like: A crowd milling about, as against a crowd marching one way.
  example: Friction of 8 N along 5 m makes 40 J of thermal energy.
  visual:
    kind: note
    params:
      lines:
      - ΔE_{th} = f_{k}d
      - "8 N × 5 m = 40 J"
    caption: The thermal energy made by kinetic friction.
- id: physics-1/work-energy-and-power/term/conservation-of-energy
  term: conservation of energy
  pronunciation: kon-ser-VAY-shun uv EN-er-jee
  plain: The law that the total energy of everything that takes part, with every form counted, stays the same. It can change its form or pass from one thing to another.
  like: Money that changes hands and currencies but is never printed or burned.
  example: A book sliding to rest turns 6 J of kinetic energy into 6 J of thermal energy.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Kinetic before
        - "6 J"
      - - Kinetic after
        - "0 J"
      - - Thermal made
        - "6 J"
    caption: The form changes and the total does not.
- id: physics-1/work-energy-and-power/term/power
  term: power
  pronunciation: POW-er
  plain: 'How fast work is done or energy is passed on: P = [[W|Δt]] on average, or P = Fv for a force along the motion.'
  like: How fast a tap runs, not how full the tub is.
  example: "600 J of work done in 3 s is a power of 200 W."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Work
        - "600 J"
      - - Time
        - "3 s"
      - - Power
        - "200 W"
    caption: Divide the work by the time.
- id: physics-1/work-energy-and-power/term/watt
  term: watt
  pronunciation: wot
  aliases:
  - watts
  plain: 'The unit of power, written W: one joule every second. A kilowatt is 1,000 W, and a horsepower is about 746 W.'
  like: Lifting a small apple by a meter every second.
  example: A 1,200 W hair dryer takes in 1,200 J each second.
  visual:
    kind: note
    params:
      lines:
      - "1 W = 1 J/s"
      - "1 kW = 1,000 W"
      - "1 hp ≈ 746 W"
    caption: Three units of power.
- id: physics-1/work-energy-and-power/term/kilowatt-hour
  term: kilowatt-hour
  pronunciation: KIL-uh-wot OW-er
  aliases:
  - kilowatt-hours
  plain: The energy that a power of 1 kilowatt passes on in 1 hour, written kWh. It is an amount of energy, 3,600,000 J, and not a power.
  like: The unit on an electricity bill.
  example: A 100 W fan that runs for 10 hours uses 1 kWh.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Power
        - "1,000 W"
      - - Time
        - "3,600 s"
      - - Energy
        - "3,600,000 J"
    caption: Power times time is energy.
- id: physics-1/work-energy-and-power/term/efficiency
  term: efficiency
  pronunciation: ih-FISH-un-see
  plain: The useful energy that comes out of a machine divided by the energy that goes in. It is a number from 0 to 1, often written in percent.
  like: The share of your pay that is left after the deductions.
  example: A motor that takes in 500 W and delivers 400 W has an efficiency of 0.80, or 80%.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - In
        - "500 W"
      - - Out
        - "400 W"
      - - Efficiency
        - "80%"
    caption: 'Out divided by in: 400 ÷ 500 = 0.80.'
```
