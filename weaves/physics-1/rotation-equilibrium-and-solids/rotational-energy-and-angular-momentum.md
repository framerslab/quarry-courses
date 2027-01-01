---
id: "5c8053c2-bcf7-551e-a534-96241c145ebf"
slug: rotational-energy-and-angular-momentum
title: Rotational energy and angular momentum
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/rotation-equilibrium-and-solids/rotational-energy-and-angular-momentum
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Rotational energy and angular momentum

## In plain words

A heavy spinning wheel can keep a lamp lit as it slows down, so a turning body holds energy. That is its **rotational kinetic energy**, [[1|2]]Iω², the partner of [[1|2]]mv². Turning has a partner of momentum too: the **angular momentum** L = Iω. When no torque acts from outside, L keeps its value. Picture someone turning slowly on a swivel chair with a book held out in each hand. She pulls the books in. Her moment of inertia drops, L cannot change, so ω rises and she turns faster. Her energy rises too. It comes from her arms, which had to pull the books inward while the books tended to fly off along a straight line.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Speed after a 0.90 m drop (m/s)
    data:
      values:
      - shape: Slider
        v: 4.2
      - shape: Ball
        v: 3.55
      - shape: Disk
        v: 3.43
      - shape: Hoop
        v: 2.97
    mark: bar
    encoding:
      x:
        field: shape
        type: nominal
        title: One slides, three roll
      "y":
        field: v
        type: quantitative
        title: Speed (m/s)
caption: 'From rest down a 0.90 m drop: a frictionless slider reaches 4.20 m/s, a rolling solid ball 3.55, a disk 3.43 and a hoop 2.97. The more of the energy goes into turning, the slower the body moves along.'
```

![Speed after a 0.90 m drop (m/s). Speed (m/s) by One slides, three roll. Slider 4.2, Ball 3.55, Disk 3.43 and Hoop 2.97.](./assets/diagrams/rotational-energy-and-angular-momentum-picture-1.svg)

## Why it works

Each bit of a turning body moves at speed rω, so it has kinetic energy [[1|2]]mr²ω². All the bits share one ω, so the sum is [[1|2]](Σmr²)ω² = [[1|2]]Iω². For angular momentum, multiply Στ = Iα by a short time Δt in which the net torque is steady: with I fixed, ΣτΔt = IΔω, the change in Iω. The law ΣτΔt = ΔL holds even when a body changes its shape, because the torques its own parts give one another cancel in pairs. So with no torque from outside, ΔL = 0, and Iω is the same before and after.

## The rule

Rotational kinetic energy about a fixed axis: K = [[1|2]]Iω², in joules. A body that rolls has both kinds, K = [[1|2]]Mv² + [[1|2]]I_{cm}ω², with v = Rω when it does not slip. Angular momentum about a fixed axis: L = Iω, in kg·m²/s. A steady net torque from outside changes it by ΣτΔt = ΔL and does work τΔθ. **Conservation of angular momentum**: if the net torque from outside is zero, the total L stays the same. For a body that changes its shape and turns as a whole before and after, that is I_{1}ω_{1} = I_{2}ω_{2}.

## How to do it

1. Ask what stays the same. With no torque from outside about the axis, L does. If nothing slides or rubs and gravity alone does work, the mechanical energy does.
2. For a body that rolls down a drop h from rest, write Mgh = [[1|2]]Mv² + [[1|2]]I_{cm}ω² and put ω = [[v|R]].
3. Solve for the speed: v = √{[[2gh|1 + c]]}, where c = [[I_{cm}|MR²]] is the number in front of MR² in the table of shapes.
4. For a body that changes shape, or for bodies that turn about one shared axis and join, with no torque from outside about that axis, set the total Iω before equal to the total Iω after.
5. Then compare [[1|2]]Iω² before and after. If it fell, find out where the rest went. Often rubbing turned it into heat. If it rose, something did work.

## Table

```quarry-table
head:
- Motion along a line
- Turning about a fixed axis
rows:
- - mass m
  - moment of inertia I
- - velocity v
  - angular velocity ω
- - ΣF = ma
  - Στ = Iα
- - kinetic energy [[1|2]]mv²
  - kinetic energy [[1|2]]Iω²
- - momentum p = mv
  - angular momentum L = Iω
- - impulse of the net force F_{avg}Δt = Δp
  - angular impulse of the net torque τ_{avg}Δt = ΔL
- - work of a steady force along the motion, FΔx
  - work of a steady torque about the axis, τΔθ
```

## Worked example

```quarry-example
id: physics-1/rotation-equilibrium-and-solids/rotational-energy-and-angular-momentum/example
title: A ball, a hoop and a slider
q: Three bodies start from rest at the top of a ramp and drop a height of 0.90 m. A uniform solid ball and a thin hoop roll without slipping. A block slides without friction. How fast is each one moving at the bottom (g = 9.8 m/s²)?
steps:
- do: 'Block: Mgh = [[1|2]]Mv², so v = √{2gh} = √{17.64} = 4.2 m/s.'
  because: The block does not turn, so all the energy goes into moving along.
- do: 'For the rollers: Mgh = [[1|2]]Mv² + [[1|2]](cMR²)([[v|R]])² = [[1|2]]Mv²(1 + c).'
  because: Rolling without slipping means ω = [[v|R]], and R² cancels.
- do: 'Ball, c = [[2|5]]: v = √{[[17.64|1.4]]} = √{12.6} ≈ 3.55 m/s.'
  because: M cancels, so v² = [[2gh|1 + c]].
- do: 'Hoop, c = 1: v = √{[[17.64|2]]} = √{8.82} ≈ 2.97 m/s.'
  because: A hoop has I = MR².
a: |-
  Block 4.2 m/s
  Ball about 3.55 m/s
  Hoop about 2.97 m/s
check: 'Each kilogram of any of them loses 8.82 J of potential energy on the way down. The ball: [[1|2]] · 12.6 = 6.30 J moving and [[1|2]] · 0.4 · 12.6 = 2.52 J turning, 8.82 J in all. The hoop: 4.41 J and 4.41 J, 8.82 J in all.'
```

## The trap

Taking the kinetic energy to be conserved because the angular momentum is. With L fixed, the energy is [[L²|2I]], so it changes whenever I does. Use L for the change itself, then work out the energy afresh.

## Other ways to see it

```quarry-ways
- label: As one energy shared two ways
  text: 'Let round bodies roll from rest down a drop h without slipping. Each has Mgh to spend. A uniform solid ball puts [[5|7]] of it into moving along and [[2|7]] into turning. A thin hoop splits it in half. So the hoop has less left for speed and falls behind the ball. Mass and radius cancel: a small solid ball and a large one tie.'
- label: As a fixed amount of turning
  text: 'With L fixed, K = [[1|2]]Iω² can be written [[L²|2I]]. Halve I, and ω doubles and K doubles. Double I, and both halve. L stays put, while the energy goes the other way from I: up when I falls, down when it rises.'
- label: As a table of partners
  text: Read each row of the table from left to right. Write I where you see m, θ for x, ω for v, α for a, τ for F and L for p, and a law for motion along a line becomes the law for turning about a fixed axis. A 2 kg body at 3 m/s has p = 6 kg·m/s, and a wheel of 2 kg·m² at 3 rad/s has L = 6 kg·m²/s.
```

## Common mistakes

```quarry-counter
- wrong: A heavy ball rolls down a ramp faster than a light one.
  why: In Mgh = [[1|2]]Mv²(1 + c) the mass appears in every term and cancels, and so does the radius.
  right: Uniform solid balls of any mass and size tie. A different shape, with a different c, does not.
- wrong: Static friction uses up energy when a ball rolls without slipping.
  why: The point of the ball that touches the ramp is at rest at that instant, so the friction force on it moves through no distance and does no work.
  right: On a hard ramp the mechanical energy is conserved. The friction only shares it between moving along and turning.
```

## Tips

- Smaller c wins the rolling race: solid ball, then disk, then hollow ball, then hoop.
- When L is conserved, ω goes up by the same factor by which I goes down.

## Reminders

```quarry-remind
- skill: Conservation of mechanical energy
  text: 'With only gravity doing work, Mgh at the top equals the kinetic energy at the bottom: a 1 m drop from rest gives v = √{2 · 9.8 · 1} ≈ 4.4 m/s without turning.'
- skill: Elastic and inelastic collisions
  text: When bodies hit and stick, with no push from outside, momentum is conserved and some kinetic energy becomes heat. Joining spins works the same way with L.
```

## Practice ladder

```quarry-ladder
- id: physics-1/rotation-equilibrium-and-solids/rotational-energy-and-angular-momentum/ladder/rung-1-the-energy-in-a-flywheel
  title: 'Rung 1: the energy in a flywheel'
  q: A flywheel is a heavy wheel that stores energy by spinning. One with I = 0.50 kg·m² turns at 1,200 rpm. How much energy does it hold, and for how long could that energy light a 10 W lamp if none were lost?
  steps:
  - do: ω = 1,200 · [[2π|60]] = 40π ≈ 125.7 rad/s.
    because: The energy formula needs rad/s.
  - do: K ≈ [[1|2]] · 0.50 · 125.7² ≈ 3,950 J.
    because: K = [[1|2]]Iω².
  - do: t = [[3,950|10]] = 395 s.
    because: "10 W is 10 J each second."
  a: |-
    About 3,950 J
    About 395 s, between 6 and 7 minutes
  check: ω² = 1,600π² ≈ 15,791, and one quarter of that is about 3,948.
- id: physics-1/rotation-equilibrium-and-solids/rotational-energy-and-angular-momentum/ladder/rung-2-the-swivel-chair
  title: 'Rung 2: the swivel chair'
  q: A person on a swivel chair with books held out turns at 2.0 rad/s, with a total moment of inertia of 4.2 kg·m². She pulls the books in on the level and holds them there, and the total falls to 2.8 kg·m². Leave out friction. Find her new angular velocity and the work her arms did.
  steps:
  - do: "4.2 · 2.0 = 2.8 · ω, so ω = [[8.4|2.8]] = 3.0 rad/s."
    because: No torque from outside about the upright axis, so L stays at 8.4 kg·m²/s.
  - do: 'Before: K = [[1|2]] · 4.2 · 2.0² = 8.4 J. After: K = [[1|2]] · 2.8 · 3.0² = 12.6 J.'
    because: Energy is worked out afresh at each stage; nothing says that it is conserved here.
  - do: 'Work done: 12.6 − 8.4 = 4.2 J.'
    because: The extra energy came from her arms pulling the books inward.
  a: "3.0 rad/s\n4.2 J"
  check: K = [[L²|2I]] gives [[70.56|8.4]] = 8.4 J before and [[70.56|5.6]] = 12.6 J after.
- id: physics-1/rotation-equilibrium-and-solids/rotational-energy-and-angular-momentum/ladder/rung-3-a-plate-dropped-on-a-turntable
  title: 'Rung 3: a plate dropped on a turntable'
  q: A turntable with I = 0.030 kg·m² turns freely at 5.0 rad/s. A plate that is not turning, with I = 0.020 kg·m² about its center, drops flat onto it, centered on the axle. They rub until they turn together. Find the shared angular velocity and the energy that this rubbing turns into heat.
  steps:
  - do: 'L before: 0.030 · 5.0 + 0 = 0.15 kg·m²/s.'
    because: Only the turntable is turning.
  - do: (0.030 + 0.020)ω = 0.15, so ω = 3.0 rad/s.
    because: The rubbing is between the two, so it is not a torque from outside, and L keeps its value.
  - do: 'K before: [[1|2]] · 0.030 · 5.0² = 0.375 J. K after: [[1|2]] · 0.050 · 3.0² = 0.225 J. Heat: 0.15 J.'
    because: 'Bodies that end up turning as one make a completely inelastic collision: L is conserved and kinetic energy is not.'
  a: "3.0 rad/s\n0.15 J"
  check: The turntable loses 0.030 · 2.0 = 0.060 kg·m²/s and the plate gains 0.020 · 3.0 = 0.060 kg·m²/s.
- id: physics-1/rotation-equilibrium-and-solids/rotational-energy-and-angular-momentum/ladder/rung-4-a-tool-against-a-grindstone
  title: 'Rung 4: a tool against a grindstone'
  q: A grindstone is a uniform solid disk of mass 10 kg and radius 0.20 m, turning freely at 15 rad/s. A tool pressed on its rim rubs against the motion with a steady friction force of 4.0 N for 2.5 s. Find the angular velocity afterward and the energy the stone loses.
  steps:
  - do: I = [[1|2]] · 10 · 0.20² = 0.20 kg·m², so L = 0.20 · 15 = 3.0 kg·m²/s at first.
    because: The stone is a disk turning about its own axis.
  - do: τ = −0.20 · 4.0 = −0.80 N·m, so ΔL = −0.80 · 2.5 = −2.0 kg·m²/s.
    because: The friction acts along the rim against the turning, and ΣτΔt = ΔL.
  - do: L = 3.0 − 2.0 = 1.0 kg·m²/s, so ω = [[1.0|0.20]] = 5.0 rad/s.
    because: ω = [[L|I]].
  - do: K falls from [[1|2]] · 0.20 · 15² = 22.5 J to [[1|2]] · 0.20 · 5.0² = 2.5 J, a loss of 20 J.
    because: The rubbing turns kinetic energy into heat.
  a: "5.0 rad/s\n20 J"
  check: At an average of 10 rad/s for 2.5 s the stone turns 25 rad, and the friction's work is τΔθ = −0.80 · 25 = −20 J, the energy that is lost.
```

## Flash cards

```quarry-flash
- id: physics-1/rotation-equilibrium-and-solids/rotational-energy-and-angular-momentum/flash/when-is-the-angular-momentum-of
  q: When is the angular momentum of a system conserved?
  a: When the net torque on it from outside is zero.
- id: physics-1/rotation-equilibrium-and-solids/rotational-energy-and-angular-momentum/flash/what-kinetic-energy-does-a-body
  q: What kinetic energy does a body have when it rolls?
  a: '[[1|2]]Mv² for moving along, plus [[1|2]]I_{cm}ω² for turning.'
- id: physics-1/rotation-equilibrium-and-solids/rotational-energy-and-angular-momentum/flash/a-disk-rolls-what-share-of
  q: A uniform disk rolls without slipping. What share of its kinetic energy is turning?
  a: 'One third: moving and turning stand as 1 to [[1|2]].'
```
