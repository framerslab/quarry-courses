---
id: "94aab21d-2015-5111-afeb-21ceec431b73"
slug: overview
title: Momentum and collisions
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/momentum-and-collisions
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - linear-momentum-and-impulse
  - conservation-of-momentum
  - elastic-and-inelastic-collisions
  - collisions-in-two-dimensions
  - find-the-center-of-mass
  - center-of-mass-and-rocket-thrust
  - the-rocket-equation
---

# Momentum and collisions

## The story

This unit is about one quantity that pushes can pass around but never make or destroy. It starts with momentum, mass times velocity, and with impulse, the force and time that change it. Forces between the members of a group cancel in pairs. If nothing outside pushes, the total momentum of the group stays the same, and that is the main key to collisions along a line and in a plane, however strong the forces were. The center of mass then shows how a whole group moves. The last two lessons use all of it on a thing that throws part of itself away: a rocket. In the problems, unless one of these is named: each object counts as a point that is not spinning, nothing outside pushes along the way, the air is left out, and every kinetic energy is that of moving along.

## In picture-book words

```quarry-eli5
text: |-
  Lay a ruler on a smooth table and line up three equal, hard coins along its edge so that they touch. Flick a fourth, equal coin straight along the ruler into the row. If they are lined up well, it stops almost at once, and the coin at the far end shoots off. Something went through the row and came out at the other end.

  That something is momentum: how much is moving, times how fast, with a direction. Things that push on each other can pass it on or share it out. As long as nothing outside pushes, they cannot make any of it, and they cannot lose any.

  Which coin leaves, and how fast, also depends on how cleanly the coins bounce. But however they do it, the total cannot change. You need not know the forces inside a collision. Count the momentum before and the momentum after, and the two must match.
visual:
  kind: value_rows
  params:
    headings:
    - Coin
    - Before
    - After
    rows:
    - - the flicked one
      - moving
      - almost at rest
    - - the next two
      - at rest
      - almost at rest
    - - the last one
      - at rest
      - moving
    focus: []
  caption: The momentum goes in at one end of the row and comes out at the other.
```

## The plan

```quarry-plan
know:
- Momentum is mass times velocity, and it has a direction.
- The impulse of the net force equals the change in momentum.
- Without a net outside force, the total momentum of a system stays the same, on each axis by itself.
- Every isolated collision keeps the total momentum. Only an elastic one keeps the total kinetic energy.
- Inside forces cannot change the velocity of the center of mass.
rebuild:
- The impulse-momentum theorem. Rebuild it from ΣF = ma and a = [[Δv|Δt]].
- The velocities after an elastic collision along a line. Rebuild them from the momentum equation and "they part as fast as they met".
- The thrust of a rocket. Rebuild it from the momentum that the gas takes away in one second.
sheet:
- p = mv; J = F_{avg}Δt = Δp; ΣF_{avg} = [[Δp|Δt]]; K = [[p²|2m]].
- 'Sticking: v_{f} = [[m_{1}v_{1i} + m_{2}v_{2i}|m_{1} + m_{2}]]. Elastic along a line: v_{2f} − v_{1f} = v_{1i} − v_{2i}.'
- 'Elastic along a line, second object at rest: v_{1f} = [[m_{1} − m_{2}|m_{1} + m_{2}]]v_{1i} and v_{2f} = [[2m_{1}|m_{1} + m_{2}]]v_{1i}.'
- x_{cm} = [[Σmx|M]]; p_{total} = Mv_{cm}; ΣF_{ext} = Ma_{cm}.
- F_{thrust} = v_{ex}[[Δm|Δt]]; with steady v_{ex}, one line of thrust and no outside force, Δv = v_{ex} ln([[m_{0}|m_{f}]]).
devices:
- Momentum across the hit, energy after it.
- 'Net force over time: momentum. Net force along the way, over distance: kinetic energy.'
- Halve the mass, gain 0.69 of the exhaust speed.
```

## Refreshers

```quarry-refresh
id: physics-1/momentum-and-collisions/refresh/signed-velocity-subtraction
title: Subtracting signed velocities
plain: Along a line, a plus or a minus sign in front of a velocity tells the direction. A change is always the value after minus the value before, signs included. When a thing turns around, the two velocities have opposite signs, and the size of the change is the sum of their two sizes.
why: Going from +3 to −2 on a number line means walking 3 back to 0 and then 2 more. The steps add up, and subtracting a number of the opposite sign does this adding for you.
steps:
- 'The problem: a toy car rolls at +3 m/s, bumps into a wall and comes back at −2 m/s. By how much did its velocity change?'
- 'Write after minus before: Δv = −2 − (+3), because a change counts from the start to the end.'
- 'Work it out: −2 − 3 = −5 m/s.'
- 'Check on the number line: from 3, five steps to the left end at −2.'
tryit:
- id: physics-1/momentum-and-collisions/refresh/signed-velocity-subtraction/try/from-minus-7-to-plus-4
  q: A velocity goes from −7 m/s to +4 m/s. What is the change?
  a: "+11 m/s, because 4 − (−7) = 4 + 7."
- id: physics-1/momentum-and-collisions/refresh/signed-velocity-subtraction/try/from-minus-9-to-minus-4
  q: A velocity goes from −9 m/s to −4 m/s. What is the change?
  a: "+5 m/s, because −4 − (−9) = −4 + 9. The thing moves the same way as before, but more slowly."
counter:
- wrong: From +3 m/s to −2 m/s is a change of 1 m/s.
  why: That compares the speeds, 3 and 2, and forgets that the direction is reversed.
  right: The change is −5 m/s.
tips:
- Put a negative number in parentheses before you subtract it.
visual:
  kind: walk
  params:
    lo: -4
    hi: 5
    start: 3
    moves:
    - -3
    - -2
  caption: 'From +3 back to 0, and on to −2: a change of −5.'
```

```quarry-refresh
id: physics-1/momentum-and-collisions/refresh/two-equations-with-two-unknowns
title: Two equations with two unknowns
plain: To find two unknown numbers here, you need two equations that say different things. Use one equation to write one unknown in terms of the other. Put that expression into the second equation, where only one unknown is left. Solve for it, then go back for the other.
why: Both equations are true at the same time, for the same two numbers. So wherever the second one says y, you may write what the first one says y equals.
steps:
- 'The problem: 4x + y = 14 and y = x − 1.'
- 'The second equation says what y is, so put it into the first: 4x + (x − 1) = 14.'
- 'Collect: 5x − 1 = 14, so 5x = 15 and x = 3.'
- 'Go back: y = 3 − 1 = 2.'
- 'Check in the first equation: 4 × 3 + 2 = 14.'
tryit:
- id: physics-1/momentum-and-collisions/refresh/two-equations-with-two-unknowns/try/x-plus-2y
  q: Solve x + 2y = 11 and y = x + 1.
  a: x = 3 and y = 4, because x + 2(x + 1) = 11 gives 3x = 9.
- id: physics-1/momentum-and-collisions/refresh/two-equations-with-two-unknowns/try/3x-plus-2y
  q: Solve 3x + 2y = 4 and y − x = 7.
  a: x = −2 and y = 5. First y = x + 7, and then 3x + 2(x + 7) = 4 gives 5x = −10.
counter:
- wrong: "4x + 2(x − 1) = 6x − 1."
  why: The 2 multiplies everything in the parentheses, the −1 as well.
  right: "4x + 2(x − 1) = 6x − 2."
tips:
- Check the pair in the equation that you did not use in the last step.
visual:
  kind: note
  params:
    lines:
    - y = x − 1
    - "4x + y = 14"
    - "4x + (x − 1) = 14"
    - x = 3, y = 2
  caption: The first line replaces y in the second.
```

```quarry-refresh
id: physics-1/momentum-and-collisions/refresh/natural-logarithms
title: Natural logarithms
plain: 'The letter e stands for a fixed number, about 2.718. The natural logarithm of a positive number y, written ln y, is the power to which e must be raised to give y. So ln and "e to the power" undo each other: if e^{x} = y, then x = ln y. A calculator has a key for each. Two values are worth knowing: ln 1 = 0 and ln 2 ≈ 0.693.'
why: 'Multiplying two powers of e adds their exponents: e^{a} × e^{b} = e^{a + b}. Read backward, this says that the logarithm of a product is the sum of the logarithms, ln(ab) = ln a + ln b.'
steps:
- 'The problem: find x if e^{x} = 5.'
- 'Take the natural logarithm of both sides, because ln undoes e to a power: x = ln 5.'
- The calculator gives ln 5 ≈ 1.609.
- 'Check: e^{1.609} ≈ 5.00.'
tryit:
- id: physics-1/momentum-and-collisions/refresh/natural-logarithms/try/ln-8
  q: Use ln 2 ≈ 0.693 to find ln 8 without the ln key.
  a: About 2.079. Since 8 = 2 × 2 × 2, ln 8 = ln 2 + ln 2 + ln 2 ≈ 3 × 0.693.
- id: physics-1/momentum-and-collisions/refresh/natural-logarithms/try/ln-y-is-0-10
  q: If ln y = 0.10, what is y?
  a: About 1.105, because y = e^{0.10}.
counter:
- wrong: ln(2 + 3) = ln 2 + ln 3.
  why: The rule turns a product into a sum. It says nothing about the logarithm of a sum.
  right: ln 2 + ln 3 = ln 6 ≈ 1.792, while ln(2 + 3) = ln 5 ≈ 1.609.
tips:
- Numbers above 1 have a positive logarithm, and numbers between 0 and 1 a negative one.
visual:
  kind: fntable
  params:
    in: "y"
    out: ln y
    x:
    - "1"
    - "2"
    - "4"
    - "8"
    "y":
    - "0"
    - "0.693"
    - "1.386"
    - "2.079"
  caption: Each time y doubles, ln y goes up by 0.693.
```

## Vocabulary

```quarry-vocab
- id: physics-1/momentum-and-collisions/term/linear-momentum
  term: linear momentum
  pronunciation: LIN-ee-er moh-MEN-tum
  aliases:
  - momentum
  plain: The mass of an object times its velocity, p = mv, in kg·m/s. It is a vector that points along the velocity.
  like: How long a steady push would need to stop the thing.
  example: A 4 kg cart moving at 3 m/s to the left has 12 kg·m/s to the left.
  visual:
    kind: note
    params:
      lines:
      - p = mv
      - "4 kg × 3 m/s = 12 kg·m/s"
    caption: Momentum is mass times velocity.
- id: physics-1/momentum-and-collisions/term/impulse
  term: impulse
  pronunciation: IM-puls
  plain: The average force times the time it acts, in N·s. The impulse of the net force on an object equals the change in its momentum.
  like: A bill you can pay with a small force over a long time or a large one briefly.
  example: "20 N for 0.5 s is an impulse of 10 N·s."
  visual:
    kind: vega_lite
    params:
      spec:
        data:
          values:
          - t: 0
            F: 0
          - t: 0.02
            F: 300
          - t: 0.04
            F: 0
        mark: area
        encoding:
          x:
            field: t
            type: quantitative
            title: Time (s)
          "y":
            field: F
            type: quantitative
            title: Force (N)
    caption: 'The impulse is the area under the graph: [[1|2]] × 0.04 s × 300 N = 6 N·s.'
- id: physics-1/momentum-and-collisions/term/system
  term: system
  pronunciation: SIS-tum
  plain: The things you choose to count together. A force between two of them is internal; a force from anything else is external.
  like: 'Everyone on one phone plan: calls inside it and calls out of it.'
  example: For two carts that collide, take both carts as the system.
  visual:
    kind: value_rows
    params:
      headings:
      - Force on a cart
      - Kind
      rows:
      - - from the other
        - internal
      - - from the track
        - external
      - - from your hand
        - external
      focus: []
    caption: The system is the two carts.
- id: physics-1/momentum-and-collisions/term/external-force
  term: external force
  pronunciation: ek-STUR-nul fors
  aliases:
  - external forces
  plain: A force on a member of a system from something that does not belong to the system. Only external forces can change the total momentum.
  like: Money that comes into a family from an employer, not from one another.
  example: For two carts on a track, friction from the track is an external force.
  visual:
    kind: note
    params:
      lines:
      - Δp_{total} = J_{ext}
    caption: The change in the total momentum is the external impulse.
- id: physics-1/momentum-and-collisions/term/isolated-system
  term: isolated system
  pronunciation: EYE-suh-lay-tid SIS-tum
  plain: A system on which the net external force is zero, so that its total momentum does not change.
  like: Friends who trade cards only with one another.
  example: Two gliders on an air track, watched along the track, come close to it.
  visual:
    kind: note
    params:
      lines:
      - ΣF_{ext} = 0
      - p_{total} before = p_{total} after
    caption: No net push from outside, no change in the total.
- id: physics-1/momentum-and-collisions/term/conservation-of-momentum
  term: conservation of momentum
  pronunciation: kon-ser-VAY-shun uv moh-MEN-tum
  plain: The rule that the total momentum of a system stays the same as long as the net external force on it is zero.
  like: 'Pouring water between cups: the amounts change, and the total does not.'
  example: Two riders at rest push apart with +72 and −72 kg·m/s. The total stays 0.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - -5
        - 0
        - one
      - - 0
        - 0
        - 5
        - 0
        - other
      guides: []
      angle: []
    caption: 'After a push-off from rest: two opposite momenta of equal size.'
- id: physics-1/momentum-and-collisions/term/elastic-collision
  term: elastic collision
  pronunciation: ih-LAS-tik kuh-LIZH-un
  plain: A collision that keeps the total kinetic energy. With no push from outside it keeps the total momentum too, and along a line the two objects part as fast as they met.
  like: Two hard steel balls that click apart come close to it.
  example: A cart at 3 m/s hits an equal cart at rest. The first stops, and the second leaves at 3 m/s.
  visual:
    kind: value_rows
    params:
      headings:
      - Equal carts
      - Before
      - After
      rows:
      - - first
        - "3 m/s"
        - "0"
      - - second
        - "0"
        - "3 m/s"
      focus: []
    caption: In an elastic collision along a line, equal carts trade velocities.
- id: physics-1/momentum-and-collisions/term/inelastic-collision
  term: inelastic collision
  pronunciation: in-ih-LAS-tik kuh-LIZH-un
  plain: A collision after which the total kinetic energy is not what it was. In most of them some of it turns into heat, sound and lasting dents. With no push from outside, the total momentum is kept.
  like: A ball that does not bounce back to the height it fell from.
  example: Two carts meet at 2 m/s and part at 1.2 m/s.
  visual:
    kind: value_rows
    params:
      headings:
      - Total
      - Before
      - After
      rows:
      - - momentum
        - "3.0 kg·m/s"
        - "3.0 kg·m/s"
      - - kinetic energy
        - "3.0 J"
        - "2.52 J"
      focus:
      - 2
    caption: The momentum is kept, and some kinetic energy is lost.
- id: physics-1/momentum-and-collisions/term/completely-inelastic-collision
  term: completely inelastic collision
  pronunciation: kum-PLEET-lee in-ih-LAS-tik kuh-LIZH-un
  plain: A collision after which the objects stick together and share one velocity. It loses as much kinetic energy as conservation of momentum allows.
  like: Two lumps of dough that become one lump.
  example: A 1 kg cart at 8 m/s sticks to a 3 kg cart at rest, and both move at 2 m/s.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Before
        - "1 kg at 8 m/s"
      - - Stick
        - "4 kg together"
      - - After
        - "2 m/s"
    caption: The momentum is 8 kg·m/s before and after.
- id: physics-1/momentum-and-collisions/term/center-of-mass
  term: center of mass
  pronunciation: SEN-ter uv mas
  plain: 'The average position of the mass of a thing or a group, with each part counted in proportion to its mass: x_{cm} = [[Σmx|M]].'
  like: The spot where a hammer balances on one finger.
  example: "1 kg at 0 m and 3 kg at 4 m have their center of mass at 3 m."
  visual:
    kind: number_line
    params:
      lo: 0
      hi: 4
      lo_closed: true
      hi_closed: true
      marks:
      - - 0
        - "1 kg"
      - - 3
        - CM
      - - 4
        - "3 kg"
    caption: The center of mass (CM) lies closer to the heavier part.
- id: physics-1/momentum-and-collisions/term/thrust
  term: thrust
  pronunciation: thrust
  aliases:
  - rocket thrust
  plain: 'The forward force that a rocket gets from the gas it throws backward: the exhaust speed times the burn rate, in newtons, with any push of the gas pressure counted into the exhaust speed.'
  like: The shove you feel when you throw something heavy.
  example: Throwing out 5 kg of gas each second at 2,000 m/s gives a thrust of 10,000 N.
  visual:
    kind: note
    params:
      lines:
      - F_{thrust} = v_{ex}[[Δm|Δt]]
    caption: Exhaust speed times mass thrown out per second.
- id: physics-1/momentum-and-collisions/term/exhaust-speed
  term: exhaust speed
  pronunciation: ig-ZAWST speed
  plain: The speed at which the gas leaves a rocket, measured from the rocket itself. Its symbol is v_{ex}.
  like: How fast a ball leaves your hand on a moving bus, seen by you.
  example: A rocket moving at 500 m/s with an exhaust speed of 2,000 m/s leaves gas that moves backward at 1,500 m/s.
  visual:
    kind: value_rows
    params:
      headings:
      - Seen from
      - Rocket
      - Gas
      rows:
      - - the rocket
        - "0"
        - −2,000 m/s
      - - outside
        - "+500 m/s"
        - −1,500 m/s
      focus:
      - 1
    caption: The exhaust speed is the size of the gas's velocity seen from the rocket.
- id: physics-1/momentum-and-collisions/term/burn-rate
  term: burn rate
  pronunciation: BURN rayt
  plain: The mass of gas that a rocket engine throws out per second, [[Δm|Δt]], in kg/s.
  like: How fast a tap empties a tank, in kilograms per second.
  example: "128 kg of fuel used up in 40 s is a burn rate of 3.2 kg/s."
  visual:
    kind: fntable
    params:
      in: time (s)
      out: mass (kg)
      x:
      - "0"
      - "10"
      - "20"
      - "30"
      - "40"
      "y":
      - "250"
      - "218"
      - "186"
      - "154"
      - "122"
    caption: At 3.2 kg/s the rocket gets 32 kg lighter every 10 s.
- id: physics-1/momentum-and-collisions/term/mass-ratio
  term: mass ratio
  pronunciation: mas RAY-shee-oh
  plain: The whole mass of a rocket at the start of a burn divided by its whole mass at the end, [[m_{0}|m_{f}]]. It has no unit.
  like: How many times heavier a full suitcase is than the same suitcase after unpacking.
  example: From 800 kg down to 500 kg, the mass ratio is 1.6.
  visual:
    kind: note
    params:
      lines:
      - '[[m_{0}|m_{f}]] = [[800 kg|500 kg]] = 1.6'
    caption: The start on top, the end below.
- id: physics-1/momentum-and-collisions/term/rocket-equation
  term: rocket equation
  pronunciation: ROK-it ih-KWAY-zhun
  aliases:
  - Tsiolkovsky rocket equation
  plain: 'The velocity that a rocket gains along its thrust in a burn with a steady exhaust speed and no net outside force: the exhaust speed times the natural logarithm of the mass ratio.'
  like: A price list on which twice the speed costs far more than twice the fuel.
  example: With 3,000 m/s and a mass ratio of 1.6, the gain is about 1,410 m/s.
  visual:
    kind: note
    params:
      lines:
      - Δv = v_{ex} ln([[m_{0}|m_{f}]])
    caption: Exhaust speed times the logarithm of the mass ratio.
```
