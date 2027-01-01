---
id: "181c2f34-2e25-552f-b321-a57db3a18a77"
slug: overview
title: Induction and AC circuits
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/induction-and-ac-circuits
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - magnetic-flux
  - faradays-law-and-lenzs-law
  - motional-emf-and-generators
  - self-and-mutual-inductance
  - inductors-and-rl-lc-circuits
  - alternating-current-and-rms-values
  - ac-reactance-and-phasors
  - impedance-and-power-factor
  - rlc-impedance-and-transformers
---

# Induction and AC circuits

## The story

This unit is about magnetic fields that change and what they do in circuits. It starts by counting how much field goes through a loop, and then shows that a change of this amount makes a voltage, which is how generators work. A coil feels its own changes too, so its current settles or swings instead of jumping. From there the unit turns to the alternating current of a wall outlet: how it is measured, how coils and capacitors hold it back, and how much power it delivers. It ends with circuits that pick out one frequency and with transformers, which trade current for voltage.

## In picture-book words

```quarry-eli5
text: |-
  Think of a flashlight with a crank. There is no battery in it, only a magnet, a coil of wire and a lamp. Turn the crank, and the magnet spins next to the coil, and the lamp lights. Stop, and it goes dark. A magnet that stays where it is does nothing for the lamp, however strong it is. The change does the work.

  Now unscrew the lamp and turn the crank again. It has become lighter to turn. The light was not free: your hand paid for it, by pushing against the coil's own magnetism.

  The current that comes out runs back and forth, because the magnet's north and south poles pass the coil in turn. Back and forth has a rhythm, and circuits can care about rhythm, as a swing does. That is how a radio listens to one station and leaves out the others.
visual:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        A[Hand turns crank] --> B[Magnet spins]
        B --> C[Field in coil changes]
        C --> D[Current runs]
        D --> E[Lamp lights]
    title: A flashlight with a crank
  caption: Each step needs the one before it. If the magnet stops, the field in the coil stops changing, and the lamp goes dark.
```

## The plan

```quarry-plan
know:
- In a uniform field Φ = BA cos θ, with θ from the normal. The emf is −N[[dΦ|dt]].
- The induced current works against the change of the flux, not against the field.
- A coil's current cannot jump. τ = [[L|R]], and ω_{0} = [[1|√{LC}]].
- The rms value of a sine wave is its peak divided by √{2}.
- X_{L} = ωL with the voltage ahead, X_{C} = [[1|ωC]] with the voltage behind.
- A transformer multiplies the voltage by [[N_{2}|N_{1}]] and divides the current by it.
rebuild:
- emf = Bℓv. Rebuild it from the area a rod sweeps over in one second.
- The emf of a generator, NBAω sin ωt. Rebuild it as the slope of the flux linkage NBA cos ωt, with the sign turned around.
- The inductance of a solenoid. Rebuild it from B = μ_{0}nI and L = [[NΦ|I]].
- The impedance. Rebuild it by drawing the three voltages as arrows.
- The frequency of resonance. Rebuild it from ωL = [[1|ωC]].
sheet:
- 'Force on a sliding rod: [[B²ℓ²v|R]]. Charge that passes, in size: [[N|R]] · |ΔΦ|.'
- 'Long solenoid without iron: L = μ_{0}n²Aℓ. Energy: [[1|2]]LI², and [[B²|2μ_{0}]] in each cubic meter.'
- 'Current in a coil: I_{end} + (I_{start} − I_{end})e^{−t/τ}.'
- In series Z = √{R² + (X_{L} − X_{C})²}, tan φ = [[X_{L} − X_{C}|R]], P_{avg} = V_{rms}I_{rms} cos φ.
- Q = [[ω_{0}L|R]], and the band is Δf = [[f_{0}|Q]] wide.
devices:
- Grows, push back. Shrinks, prop up.
- 'CIVIL: in a C, I before V. V before I in an L.'
- More turns, more volts, fewer amperes.
```

## Refreshers

```quarry-refresh
id: physics-2/induction-and-ac-circuits/refresh/sinusoidal-waves-and-phase-angles
title: Reading a sine wave
plain: A quantity that swings evenly back and forth, and starts from 0 on its way up, is written y = A sin ωt. A is its peak, the farthest it gets from 0. The number ω in front of t says how fast the angle grows, in radians each second. One full swing is 2π radians. So with f swings each second ω = 2πf, and one swing takes T = [[1|f]] = [[2π|ω]].
why: The sine repeats when its angle has grown by 2π. If that happens f times each second, the angle grows by 2πf each second. The radian is used because it gives the slope of a sine wave its simplest form.
steps:
- 'The problem: y = 8 sin 40πt, with t in seconds. Find the peak, the swings each second, the time of one swing, and y at t = 0.010 s.'
- 'The peak is the number in front: 8.'
- ω = 40π, so f = [[40π|2π]] = 20 swings each second.
- One swing takes T = [[1|20]] = 0.050 s.
- At t = 0.010 s the angle is 40π × 0.010 = 0.4π ≈ 1.257 radians, and y = 8 × sin 1.257 ≈ 8 × 0.951 ≈ 7.6.
- 'Check: 20 swings of 0.050 s each fill one second. The first peak comes after a quarter of a swing, at 0.0125 s, so at 0.010 s the wave should be a little below 8 and rising. It is.'
tryit:
- id: physics-2/induction-and-ac-circuits/refresh/sinusoidal-waves-and-phase-angles/try-1
  q: A wave makes 50 swings each second. What is ω?
  a: About 314 rad/s, because 2π × 50 ≈ 314.2.
- id: physics-2/induction-and-ac-circuits/refresh/sinusoidal-waves-and-phase-angles/try-2
  q: y = 3 sin 10t, with t in seconds. How long is one swing?
  a: About 0.63 s, because [[2π|10]] ≈ 0.628.
visual:
  kind: graph
  params:
    fn: sin
    A: 1
    w: 1
    phi: 0
    B: 0
    xr:
    - 0
    - 6.2832
    yr:
    - -1.5
    - 1.5
    marks:
    - amplitude
    - period
  caption: One swing of y = sin x. It starts at 0, peaks after a quarter of the way, and is back after 2π.
counter:
- wrong: sin 1.257 ≈ 0.022.
  why: The calculator took 1.257 as degrees.
  right: In radians sin 1.257 ≈ 0.951. Set the calculator to radians whenever ωt stands in the sine.
tips:
- 'Two values worth having ready: 60 swings each second is ω ≈ 377 rad/s, and 50 is ω ≈ 314 rad/s.'
```

```quarry-refresh
id: physics-2/induction-and-ac-circuits/refresh/the-slope-of-a-sine-wave
title: The slope of a sine wave
plain: The slope of a curve says how fast it climbs at a point. For y = A sin ωt the slope is Aω cos ωt. It is steepest where the wave crosses 0. There it is Aω on the way up and −Aω on the way down. At the peaks it is 0, because the wave stops climbing before it turns. For y = A cos ωt the slope is −Aω sin ωt.
why: 'Follow a sine wave with your finger. It climbs fastest at the start, slows down toward the peak, stands still for an instant, then falls. That is what a cosine looks like when you read off its heights. The ω comes from speed: a wave that swings twice as often has to make the same climb in half the time.'
steps:
- 'The problem: y = 0.20 sin 50t, with t in seconds. How fast does y change at most, and when?'
- 'Multiply by the number in front of t and turn the sine into a cosine: the slope is 0.20 × 50 cos 50t = 10 cos 50t.'
- A cosine stays between −1 and 1, so y changes by at most 10 each second, up or down.
- 'That happens where cos 50t is 1 or −1: at t = 0, and again each time y passes through 0.'
- 'Check with a small step: from t = 0 to 0.001 s, y goes from 0 to 0.20 × sin 0.05 ≈ 0.0100. Divided by 0.001 s, that is 10 each second.'
tryit:
- id: physics-2/induction-and-ac-circuits/refresh/the-slope-of-a-sine-wave/try-1
  q: What is the slope of y = 4 sin 30t at t = 0?
  a: "120, because 4 × 30 × cos 0 = 120."
- id: physics-2/induction-and-ac-circuits/refresh/the-slope-of-a-sine-wave/try-2
  q: Where is the slope of y = 5 cos 20t equal to 0?
  a: At its highest and lowest points, where it turns around.
visual:
  kind: graph
  params:
    fn: cos
    A: 1
    w: 1
    phi: 0
    B: 0
    xr:
    - 0
    - 6.2832
    yr:
    - -1.5
    - 1.5
    compare:
      fn: sin
      A: 1
      w: 1
      phi: 0
      B: 0
  caption: 'Dashed: sin x. Solid: its slope, cos x. Where the dashed wave peaks, the solid one crosses 0.'
counter:
- wrong: The slope of sin 50t is cos 50t.
  why: The factor 50 is missing. The steepest climb of this wave is 50 times that of sin t.
  right: The slope of sin 50t is 50 cos 50t.
tips:
- The slope of a sine wave is a wave of the same rhythm, a quarter of a swing earlier.
```

```quarry-refresh
id: physics-2/induction-and-ac-circuits/refresh/adding-arrows-at-a-right-angle
title: Adding arrows at a right angle
plain: To add two arrows, place the tail of the second at the tip of the first. The sum runs from the first tail to the last tip. If the two stand at a right angle, they are the short sides of a right triangle, and the sum is the long side. So its length is the root of the two squares added, and its angle has the tangent up over across.
why: This is the theorem of Pythagoras, a² + b² = c². The sum is shorter than the two lengths added, because the way straight across a corner is shorter than the way around it.
steps:
- 'The problem: add an arrow of 9 to the right and one of 12 up. Find the length and the angle.'
- 'Square and add: 9² + 12² = 81 + 144 = 225.'
- 'Take the root: √{225} = 15.'
- The tangent of the angle above the first arrow is [[12|9]] ≈ 1.333, so the angle is about 53°.
- 'Check: 15 is more than 12, the longer of the two, and less than 9 + 12 = 21. And 15 × cos 53° ≈ 9.0, the arrow to the right.'
tryit:
- id: physics-2/induction-and-ac-circuits/refresh/adding-arrows-at-a-right-angle/try-1
  q: Add an arrow of 5 to the right and one of 12 down. How long is the sum?
  a: "13, because 25 + 144 = 169. It points down to the right."
- id: physics-2/induction-and-ac-circuits/refresh/adding-arrows-at-a-right-angle/try-2
  q: Add an arrow of 20 up and one of 8 down. What is the sum?
  a: "12 up. On one line, opposite arrows subtract."
visual:
  kind: vector_plane
  params:
    arrows:
    - - 0
      - 0
      - 9
      - 0
      - "9"
    - - 9
      - 0
      - 9
      - 12
      - "12"
    - - 0
      - 0
      - 9
      - 12
      - "15"
    guides: []
    angle:
    - - 0
      - 2
      - "53°"
  caption: "9 to the right, then 12 up. The sum is 15 long and rises at about 53°."
counter:
- wrong: √{9² + 12²} = 9 + 12.
  why: The root of a sum is not the sum of the roots.
  right: 'Add the squares first: √{225} = 15.'
tips:
- First combine all arrows that lie on one line. Then use Pythagoras once.
```

## Vocabulary

```quarry-vocab
- id: physics-2/induction-and-ac-circuits/term/magnetic-flux
  term: magnetic flux
  pronunciation: mag-NET-ik fluks
  plain: 'How much magnetic field goes through a loop: its strength, times the area, times a factor for the tilt. In a uniform field Φ = BA cos θ, in webers.'
  like: 'Rain through a hoop: how hard it falls, how large the hoop is, how you tilt it.'
  example: A field of 0.50 T, face on through 0.040 m², gives 0.020 Wb.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 2
        - 0
        - 8
        - 0
        - "n"
      - - 2
        - 0
        - 6
        - 3
        - B
      guides:
      - - 2
        - -3
        - 2
        - 3
      - - 6
        - 3
        - 6
        - 0
      angle:
      - - 0
        - 1
        - θ
    caption: The loop is the dashed upright line, seen from its edge, and n is its normal. Only the part of B along n goes through it.
- id: physics-2/induction-and-ac-circuits/term/normal
  term: normal
  pronunciation: NOR-mul
  plain: The line at a right angle to a flat surface. The tilt of a loop in a field is measured from it.
  like: A flagpole on flat ground.
  example: A frame that lies flat on a table has a normal that points straight up or straight down.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 3
        - 1
        - 3
        - 6
        - "n"
      guides:
      - - -1
        - 1
        - 7
        - 1
      angle: []
    caption: The dashed line is a flat loop, seen from its edge. The arrow n is its normal.
- id: physics-2/induction-and-ac-circuits/term/weber
  term: weber
  pronunciation: VAY-ber
  plain: 'The unit of magnetic flux, Wb. One weber is one tesla through one square meter, face on: 1 Wb = 1 T·m².'
  like: A liter for rain that went through a hoop.
  example: A flux that changes by 1 Wb each second makes 1 V in each turn.
  visual:
    kind: note
    params:
      lines:
      - "1 Wb = 1 T·m²"
      - "1 Wb each second = 1 V"
    caption: The unit of flux, and what its change makes.
- id: physics-2/induction-and-ac-circuits/term/flux-linkage
  term: flux linkage
  pronunciation: fluks LINK-ij
  plain: The flux through all the turns of a coil, added up. If each of the N turns holds the same flux Φ, it is NΦ.
  like: One draft that chills every person in a row.
  example: "120 turns with 1.2 × 10^{−4} Wb in each have 0.0144 Wb."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - One turn
        - "0.00012 Wb"
      - - Turns
        - × 120
      - - Linkage
        - "0.0144 Wb"
    caption: The same flux goes through every turn, so it counts once for each.
- id: physics-2/induction-and-ac-circuits/term/faradays-law
  term: Faraday's law
  pronunciation: FAIR-uh-dayz law
  plain: 'A changing flux through a coil makes a voltage in it, as large as the rate of change times the number of turns: emf = −N[[dΦ|dt]].'
  like: A bell that rings while the door moves, not while it stands open.
  example: "50 turns whose flux falls steadily by 0.010 Wb in 0.10 s have 5.0 V."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Change
        - "0.010 Wb"
      - - Each second
        - "0.10 Wb/s"
      - - "50 turns"
        - "5.0 V"
    caption: Change, divided by time, times turns.
- id: physics-2/induction-and-ac-circuits/term/induced-emf
  term: induced emf
  pronunciation: in-DOOST ee-em-EF
  plain: A voltage made by a change of magnetic flux. It is there even when the circuit is open. A closed circuit turns it into a current.
  like: A slope that is there whether or not water runs down it.
  example: A voltmeter on an open coil shows a brief voltage when you push a magnet in.
  visual:
    kind: value_rows
    params:
      headings:
      - The coil is
      - Emf
      - Current
      rows:
      - - open
        - "yes"
        - "no"
      - - closed
        - "yes"
        - "yes"
      focus:
      - 2
    caption: While the flux changes. The current needs a closed path, the emf does not.
- id: physics-2/induction-and-ac-circuits/term/lenzs-law
  term: Lenz's law
  pronunciation: LEN-siz law
  plain: An induced current flows in the direction in which its own magnetic field opposes the change of the flux that drives it.
  like: Someone who opens a window when it gets warmer and puts on a sweater when it gets colder.
  example: Push a north pole toward a metal ring, and the ring's near side turns into a north pole and pushes back.
  visual:
    kind: value_rows
    params:
      headings:
      - Flux of B
      - Own field
      rows:
      - - grows
        - against B
      - - shrinks
        - along B
      focus: []
    caption: B is the field from outside, and the own field is the one the loop's current makes. It answers the change of the flux, not B itself.
- id: physics-2/induction-and-ac-circuits/term/motional-emf
  term: motional emf
  pronunciation: MOH-shuh-nul ee-em-EF
  plain: The emf in a wire that moves across a magnetic field, Bℓv when the wire, its motion and the field are all at right angles.
  like: Water that piles up at one end of a tray you push.
  example: "0.40 m of wire at 2.0 m/s through 0.75 T has 0.60 V."
  visual:
    kind: note
    params:
      lines:
      - emf = Bℓv
      - "0.75 × 0.40 × 2.0 = 0.60 V"
    caption: Field times length times speed.
- id: physics-2/induction-and-ac-circuits/term/generator
  term: generator
  pronunciation: JEN-uh-ray-ter
  plain: A machine that turns motion into electrical energy, by turning a coil in a magnetic field or a magnet beside a coil.
  like: An electric motor run backward.
  example: A coil that turns 60 times each second in a uniform field makes 60 cycles of voltage each second.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart LR
          A[Work on the shaft] --> B[Coil turns]
          B --> C[Flux changes]
          C --> D[Voltage]
    caption: The energy comes from whatever turns the shaft.
- id: physics-2/induction-and-ac-circuits/term/eddy-current
  term: eddy current
  aliases:
  - eddy currents
  pronunciation: ED-ee KUR-unt
  plain: A current that runs in closed loops inside a solid piece of metal when the flux through it changes.
  like: The small whirls behind an oar.
  example: The pan on an induction stove gets hot from eddy currents in its own bottom.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart LR
          A[Flux in metal changes] --> B[Loops of current]
          B --> C[Heat]
          B --> D[Drag on the motion]
    caption: Useful in a stove or a brake, a loss in the core of a transformer.
- id: physics-2/induction-and-ac-circuits/term/inductance
  term: self-inductance
  aliases:
  - inductance
  pronunciation: self in-DUK-tuns
  plain: 'How strongly a coil opposes changes of its own current: the flux linkage that each ampere of it makes, L = [[NΦ|I]], in henries.'
  like: 'The mass of a cart: the more there is, the harder a change of speed.'
  example: In a coil of 0.50 H without resistance, a current that grows by 4.0 A each second needs 2.0 V.
  visual:
    kind: note
    params:
      lines:
      - V = L[[dI|dt]]
      - "0.50 × 4.0 = 2.0 V"
    caption: Inductance times the rate of change of the current.
- id: physics-2/induction-and-ac-circuits/term/inductor
  term: inductor
  pronunciation: in-DUK-ter
  plain: A coil made for its inductance. It keeps the current through it from changing quickly and holds energy in its magnetic field.
  like: A flywheel that evens out the turning of an engine.
  example: An inductor of 0.36 H with 0.50 A holds 0.045 J.
  visual:
    kind: note
    params:
      lines:
      - energy = [[1|2]]LI²
      - '[[1|2]] × 0.36 × 0.50² = 0.045 J'
    caption: The energy that sits in the field of a coil.
- id: physics-2/induction-and-ac-circuits/term/henry
  term: henry
  aliases:
  - henries
  pronunciation: HEN-ree
  plain: The unit of inductance, H. A coil of 1 H without resistance has 1 V across it while its current changes by 1 A each second.
  like: The kilogram of a coil.
  example: Many coils on a circuit board have microhenries. A relay coil can have about 1 H.
  visual:
    kind: note
    params:
      lines:
      - "1 H = 1 V·s/A"
      - "1 H = 1 Wb/A"
    caption: Two ways to write the same unit.
- id: physics-2/induction-and-ac-circuits/term/mutual-inductance
  term: mutual inductance
  pronunciation: MYOO-choo-ul in-DUK-tuns
  plain: 'How strongly a changing current in one coil makes an emf in another: M = [[N_{2}Φ_{2}|I_{1}]], in henries, so emf_{2} = −M[[dI_{1}|dt]].'
  like: A step on one end of a dock that rocks the boat tied to it.
  example: With M = 0.040 H, a current that changes by 200 A each second makes 8.0 V in the other coil.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Coil 1
        - "200 A/s"
      - - M
        - "0.040 H"
      - - Coil 2
        - "8.0 V"
    caption: The two coils share flux, not wire.
- id: physics-2/induction-and-ac-circuits/term/rl-circuit
  term: RL circuit
  pronunciation: ar-EL SUR-kit
  plain: A loop with a resistor and a coil. Its current moves toward its final value with the time constant τ = [[L|R]].
  like: A towed boat that gathers speed until the drag matches the pull.
  example: "0.36 H and 24 Ω have τ = 15 ms."
  visual:
    kind: value_rows
    params:
      headings:
      - After
      - Current
      rows:
      - - "1 τ"
        - "63%"
      - - "2 τ"
        - "86%"
      - - "3 τ"
        - "95%"
      - - "5 τ"
        - "99%"
      focus:
      - 1
    caption: The current after a battery is switched on, as a share of its final value.
- id: physics-2/induction-and-ac-circuits/term/lc-circuit
  term: LC circuit
  pronunciation: el-SEE SUR-kit
  plain: A loop with a coil and a capacitor. Without resistance its charge swings back and forth, with ω_{0} = [[1|√{LC}]], and its energy moves between the two.
  like: A weight that bobs on a spring.
  example: "20 mH and 2.0 µF swing about 800 times each second."
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart LR
          A[Energy in capacitor] --> B[Energy in coil]
          B --> A
    caption: The energy goes back and forth. Without resistance none is lost.
- id: physics-2/induction-and-ac-circuits/term/direct-current
  term: direct current
  aliases:
  - DC
  pronunciation: dih-REKT KUR-unt
  plain: A current that always runs the same way, as from a battery. DC for short.
  like: A river.
  example: A flashlight with batteries runs on direct current.
  visual:
    kind: graph
    params:
      fn: line
      m: 0
      c: 1
      xr:
      - 0
      - 6.2832
      yr:
      - -1.5
      - 1.5
    caption: 'Current against time: a level line.'
- id: physics-2/induction-and-ac-circuits/term/alternating-current
  term: alternating current
  aliases:
  - AC
  pronunciation: AWL-ter-nay-ting KUR-unt
  plain: A current that keeps turning around, as from a wall outlet. AC for short.
  like: The tide in a channel, in and out.
  example: At 60 Hz the current makes 60 full cycles each second.
  visual:
    kind: graph
    params:
      fn: sin
      A: 1
      w: 1
      phi: 0
      B: 0
      xr:
      - 0
      - 12.5664
      yr:
      - -1.5
      - 1.5
    caption: Two cycles of an alternating current, against time.
- id: physics-2/induction-and-ac-circuits/term/frequency
  term: frequency
  pronunciation: FREE-kwun-see
  plain: The number of full cycles each second, f, in hertz (Hz).
  like: The beats each minute of a song, counted by the second.
  example: At 50 Hz one cycle takes [[1|50]] s = 0.020 s, and ω = 2πf ≈ 314 rad/s.
  visual:
    kind: note
    params:
      lines:
      - f = 50 Hz
      - T = 1 ÷ f = 0.020 s
      - ω = 2πf ≈ 314 rad/s
    caption: One rhythm, given three ways.
- id: physics-2/induction-and-ac-circuits/term/rms-value
  term: rms value
  pronunciation: ar-em-ES VAL-yoo
  plain: The steady voltage or current that would heat a resistor as much as the alternating one does. For a sine wave it is the peak divided by √{2}.
  like: One steady pace that covers the ground as well as a run with stops.
  example: A peak of 170 V is about 120 V rms.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Peak
        - "170 V"
      - - Divide by √2
        - ÷ 1.414
      - - Rms
        - "120 V"
    caption: From the peak to the number on the label.
- id: physics-2/induction-and-ac-circuits/term/reactance
  term: reactance
  pronunciation: ree-AK-tuns
  plain: The volts for each ampere of alternating current in a coil, X_{L} = ωL, or a capacitor, X_{C} = [[1|ωC]]. In ohms, but without heat.
  like: A swing that takes your push and gives it back.
  example: At ω = 1,000 rad/s a coil of 30 mH has 30 Ω and a capacitor of 20 µF has 50 Ω.
  visual:
    kind: value_rows
    params:
      headings:
      - When f rises
      - Its ohms
      rows:
      - - coil
        - grow
      - - capacitor
        - shrink
      - - resistor
        - stay
      focus: []
    caption: How the three parts answer to a higher frequency.
- id: physics-2/induction-and-ac-circuits/term/phasor
  term: phasor
  pronunciation: FAY-zer
  plain: An arrow that stands for a voltage or current that swings as a sine wave. Its length is the peak, it turns once in each cycle, and its height is the value at that moment.
  like: The hand of a clock, seen by how high its tip is.
  example: Peaks of 30 V and 16 V, a quarter cycle apart, add up to a peak of 34 V.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 4
        - 3
        - "5"
      guides:
      - - 4
        - 3
        - 4
        - 0
      angle: []
    caption: An arrow of length 5, stopped at one moment. The dashed height, 3, is the value then.
- id: physics-2/induction-and-ac-circuits/term/impedance
  term: impedance
  pronunciation: im-PEE-duns
  plain: The volts for each ampere of a whole alternating-current circuit, Z, in ohms. In series Z = √{R² + (X_{L} − X_{C})²}.
  like: The straight way home after a walk east and then north.
  example: "24 Ω of resistance with 32 Ω of reactance left over gives 40 Ω."
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 6
        - 0
        - "24"
      - - 6
        - 0
        - 6
        - 8
        - "32"
      - - 0
        - 0
        - 6
        - 8
        - "40"
      guides: []
      angle: []
    caption: Resistance across, reactance up, impedance along the slant. 1 unit stands for 4 Ω.
- id: physics-2/induction-and-ac-circuits/term/power-factor
  term: power factor
  pronunciation: POW-er FAK-ter
  plain: The share of rms volts times rms amperes that becomes average power. For sine waves it is cos φ, a number from 0 to 1.
  like: The part of a slanted pull that moves the wagon forward.
  example: "120 V and 3.0 A at a power factor of 0.60 give 216 W."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Volts × amps
        - "120 × 3.0 = 360"
      - - Power factor
        - × 0.60
      - - Average power
        - "216 W"
    caption: What the wires carry, and what is used.
- id: physics-2/induction-and-ac-circuits/term/resonance
  term: resonance
  pronunciation: REZ-uh-nuns
  plain: The strong answer of a circuit to its own frequency. In series the coil's and the capacitor's voltages cancel there, and only the resistance limits the current.
  like: A child on a swing, pushed at the right moments.
  example: "1.0 mH and 1.0 × 10^{−8} F resonate at 50.3 kHz."
  visual:
    kind: note
    params:
      lines:
      - X_{L} = X_{C}
      - Z = R
      - f_{0} = [[1|2π√{LC}]]
    caption: Three ways to say that a series circuit is at resonance.
- id: physics-2/induction-and-ac-circuits/term/quality-factor
  term: quality factor
  aliases:
  - Q
  pronunciation: KWOL-ih-tee FAK-ter
  plain: 'How sharply a series circuit answers to its own frequency: Q = [[ω_{0}L|R]] = [[f_{0}|Δf]], where Δf is the width of the band it answers to.'
  like: A good bell rings one clear note, a clay pot a dull one.
  example: A circuit at 810 kHz with a band of 10 kHz has Q = 81.
  visual:
    kind: value_rows
    params:
      headings:
      - Resistance
      - Q
      - Peak
      rows:
      - - "40 Ω"
        - "7.9"
        - high, narrow
      - - "120 Ω"
        - "2.6"
        - low, broad
      focus: []
    caption: 'The two curves of the last lesson: three times the resistance, a third of the Q.'
- id: physics-2/induction-and-ac-circuits/term/transformer
  term: transformer
  pronunciation: trans-FOR-mer
  plain: 'Two coils that share their magnetic flux, usually on one iron core. An alternating voltage on the first makes one on the second, in the ratio of the turns: [[V_{2}|V_{1}]] = [[N_{2}|N_{1}]].'
  like: A pair of gears that trades force for speed.
  example: "900 turns on 120 V and 120 turns on the other side give 16 V."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - First coil
        - "900 turns, 120 V"
      - - Iron core
        - same flux
      - - Second coil
        - "120 turns, 16 V"
    caption: A step down, from an outlet to a doorbell.
- id: physics-2/induction-and-ac-circuits/term/primary
  term: primary
  pronunciation: PRY-mair-ee
  plain: The coil of a transformer that is joined to the source.
  like: The pedal side of a bicycle chain.
  example: In a doorbell's transformer the primary sits on the 120 V of the outlet.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart LR
          A[Source] --> B[Primary]
          B --> C[Iron core]
          C --> D[Secondary]
          D --> E[Load]
    caption: The primary is on the side where the energy comes in.
- id: physics-2/induction-and-ac-circuits/term/secondary
  term: secondary
  pronunciation: SEK-un-dair-ee
  plain: The coil of a transformer that is joined to whatever uses the power.
  like: The wheel side of a bicycle chain.
  example: In a doorbell's transformer the secondary gives 16 V to the bell.
  visual:
    kind: value_rows
    params:
      headings:
      - Secondary has
      - Voltage
      - Current
      rows:
      - - more turns
        - higher
        - smaller
      - - fewer turns
        - lower
        - larger
      focus: []
    caption: Compared with the primary.
```
