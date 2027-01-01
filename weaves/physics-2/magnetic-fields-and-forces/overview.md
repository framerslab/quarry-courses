---
id: a4413cb0-443f-5dcf-8021-820111012ce3
slug: overview
title: Magnetic fields and forces
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/magnetic-fields-and-forces
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - magnetic-fields-and-the-magnetic-force
  - lorentz-force-and-orbits
  - crossed-fields-and-mass-spectrometers
  - wires-loops-and-hall-effect
  - torque-on-a-current-loop
  - fields-of-arcs-and-loops
  - biot-savart-and-parallel-wires
  - amperes-law-and-solenoids
  - thick-wires-cables-and-toroids
  - magnetic-materials-and-ferromagnetism
---

# Magnetic fields and forces

## The story

This unit is about the second field of electricity, the magnetic one. The first half asks what a magnetic field does. It pushes moving charges sideways and can bend their paths into circles, it pushes on wires, and it turns coils, as in a motor. The second half asks where the field comes from. Every current makes one, and two laws let you work it out: the Biot-Savart law piece by piece, and Ampere's law in one stroke where the arrangement is symmetric. The last lesson puts iron into a coil and follows what its atoms add.

## In picture-book words

```quarry-eli5
text: |-
  Picture yourself gliding over smooth ice. A friend glides beside you with a hand on your shoulder and pushes, but only sideways, never from behind and never from in front. You do not get faster or slower. You turn, and if the friend goes on pushing equally hard, you go around in a circle. A magnetic field that is the same everywhere does that to a charge that moves across it.

  If you stand still on the ice, this friend leaves you alone. And if you hold hands with a long line of gliding people, the whole line is pushed sideways together. That is how a field pushes a wire with a current, which is full of moving charges.

  Where does such a friend come from? From other moving charges. A current in a wire makes a field around itself, a coil makes a stronger one, and a piece of iron adds the fields of its own atoms.
visual:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        A[A current here] --> B[Magnetic field around it]
        B --> C[Push on a moving charge there]
        C --> D[Its path bends]
    title: From one current to another
  caption: Moving charges make the field, and the field pushes other moving charges. The first half of the unit follows the last two boxes, the second half the first two.
```

## The plan

```quarry-plan
know:
- F = |q|vB sin θ, at right angles to v and to B. Fingers along v, curl to B, thumb along the force on a positive charge.
- A steady magnetic field can turn a moving charge, and it never changes its speed.
- F = ILB sin θ for a straight wire in a uniform field.
- The field of a long straight wire runs in circles and falls as one over the distance. Parallel wires attract when their currents run the same way.
- Inside a long coil, away from its ends, B = μ_{0}nI, with n the turns on each meter.
- An iron core multiplies a small field. What the iron adds ends at about 2.2 T.
rebuild:
- 'The orbit across a uniform field: set qvB = [[mv²|r]], with q the size of the charge, and get r = [[mv|qB]]. Then T = [[2πr|v]] = [[2πm|qB]].'
- 'The velocity selector: set qE = qvB, and get v = [[E|B]].'
- 'The Hall voltage: V_{H} = v_{d}Bw with I = nqwtv_{d}.'
- 'The field of a wire, a coil or a toroid: B times the length of path it runs along = μ_{0}I_{enc}.'
sheet:
- μ_{0} ≈ 4π × 10^{−7} T·m/A, so [[μ_{0}|2π]] ≈ 2 × 10^{−7} and [[μ_{0}|4π]] ≈ 1 × 10^{−7}.
- V_{H} = [[IB|nqt]], with t along the field.
- μ = NIA, τ = μB sin θ, U = −μB cos θ, with θ between the field and the arrow μ, which stands square to the coil.
- 'Center of an arc, with φ in radians: [[μ_{0}Iφ|4πR]]. Center of a loop: [[μ_{0}I|2R]]. Its axis: [[μ_{0}IR²|2(R² + x²)^{3/2}]].'
- 'Two long parallel wires: [[F|L]] = [[μ_{0}I_{1}I_{2}|2πd]].'
- 'Inside a solid wire with an even current: [[μ_{0}Ir|2πR²]]. Inside a toroid: [[μ_{0}NI|2πr]].'
devices:
- 'Three jobs for the right hand. A force: fingers v, curl to B, thumb F. A wire: thumb with the current, fingers with the field. A loop: fingers with the current, thumb with the field.'
- A dot is the tip of a dart that comes toward you, and a cross is the tail of one that flies away.
- 'Momentum over qB: the harder it is to turn, the wider the circle.'
```

## Refreshers

```quarry-refresh
id: physics-2/magnetic-fields-and-forces/refresh/vector-cross-product-and-right-hand-rule
title: Vector cross product and right-hand rule
plain: An arrow in mathematics, a vector, has a size and a direction. The cross product of two arrows, written A × B, is a third arrow. Its size is AB sin θ, where θ is the angle between the two when they start at one point. It stands at right angles to both. To find which way it points, hold out your right hand with the fingers along the first arrow, and curl them toward the second. Your thumb shows A × B.
why: 'Two arrows that start at one point and do not lie along one line span a flat sheet, a plane. Through that point exactly one line stands square to the plane. The product has to lie on this line, but it could point either way along it. The right hand settles which way. This is a convention: everyone uses the same hand, so everyone gets the same answer. For two arrows along one line the product is zero, and zero needs no direction.'
steps:
- 'The problem: A is 4 long and points east. B is 3 long and lies on the level ground too, 30° from east toward north. Find A × B.'
- 'Size: 4 · 3 · sin 30° = 12 · 0.5 = 6.'
- The line square to both runs up and down, because both arrows lie on level ground.
- 'Right hand: fingers point east and curl toward north, and the thumb points up. So A × B is 6 long and points up.'
- 'In the other order the fingers start along B and curl back toward A, and the thumb points down: B × A = −(A × B).'
tryit:
- id: physics-2/magnetic-fields-and-forces/refresh/vector-cross-product-and-right-hand-rule/try-1
  q: A points north and B points up. Which way does A × B point?
  a: East. Fingers point north and curl upward, and the thumb points east.
- id: physics-2/magnetic-fields-and-forces/refresh/vector-cross-product-and-right-hand-rule/try-2
  q: Two arrows are 7 and 2 long and point the same way. How large is their cross product?
  a: "0, because the angle between them is 0° and sin 0° = 0."
visual:
  kind: vector_plane
  params:
    arrows:
    - - 0
      - 0
      - 4
      - 0
      - A
    - - 0
      - 0
      - 2.6
      - 1.5
      - B
    guides:
    - - 2.6
      - 1.5
      - 2.6
      - 0
    angle:
    - - 0
      - 1
      - θ
  caption: Seen from above, with east to the right and north at the top. Only the part of B across A counts, the dashed line, B sin θ long. A × B points up, toward you.
counter:
- wrong: Multiplying the two lengths and leaving out the angle.
  why: AB is the size only when the arrows are at right angles, where sin 90° = 1.
  right: Always put in sin θ. For arrows along one line the product is zero.
tips:
- If your hand cannot curl the way you need, turn the whole hand over. The fingers only bend toward the palm.
```

```quarry-refresh
id: physics-2/magnetic-fields-and-forces/refresh/uniform-circular-motion-centripetal-force
title: Uniform circular motion
plain: A body that goes around a circle at a steady speed changes its direction all the time, and a change of direction is an acceleration. It points to the center of the circle and has the size [[v²|r]]. By Newton's second law something must supply a force of size [[mv²|r]] toward the center. This is called the centripetal force. It can be the pull of a string, the grip of tires or, in this unit, a magnetic push. One lap is 2πr long, so it takes the time T = [[2πr|v]].
why: In a short time the velocity arrow keeps its length and swings a little toward the center. A faster body swings its arrow faster, and the arrow is longer too, so the speed counts twice, as v². On a wider circle the same speed turns the arrow more slowly, so r stands at the bottom.
steps:
- 'The problem: a 0.20 kg puck slides on smooth, level ice and is held by a level string. It goes around a circle of radius 0.50 m at 3.0 m/s. Find the force of the string and the time for one lap.'
- The force toward the center is [[mv²|r]] = [[0.20 · 3.0²|0.50]] = [[1.8|0.50]] = 3.6 N, and the string alone gives it.
- One lap is 2πr = 2π · 0.50 ≈ 3.14 m long.
- 'The time is distance over speed: 3.14 ÷ 3.0 ≈ 1.05 s.'
tryit:
- id: physics-2/magnetic-fields-and-forces/refresh/uniform-circular-motion-centripetal-force/try-1
  q: At 3.0 m/s the puck needs 3.6 N. Now it goes twice as fast on the same circle. What force does the string give?
  a: "14.4 N, four times as much, because the speed is squared."
- id: physics-2/magnetic-fields-and-forces/refresh/uniform-circular-motion-centripetal-force/try-2
  q: A runner needs 60 s for one lap of a circular track with a radius of 40 m. How fast does she run?
  a: About 4.2 m/s, because 2π · 40 ≈ 251 m, and 251 ÷ 60 ≈ 4.2.
visual:
  kind: stage_tiles
  params:
    stages:
    - - Force needed
      - "3.6 N"
    - - One lap
      - "3.14 m"
    - - Lap time
      - "1.05 s"
  caption: 'The 0.20 kg puck at 3.0 m/s on its string of 0.50 m: the force [[mv²|r]] first, then the lap of 2πr.'
counter:
- wrong: Adding a centripetal force to the drawing, next to the pull of the string.
  why: Centripetal is the name of a job, not of one more force. Here the string does the job.
  right: Find the real force that points to the center, and set it equal to [[mv²|r]].
tips:
- Let go of the string, and the puck slides off straight ahead, along its velocity, not outward.
```

```quarry-refresh
id: physics-2/magnetic-fields-and-forces/refresh/powers-of-ten
title: Powers of ten
plain: 'Charges and masses of particles are tiny numbers and their speeds are huge ones, so they are written with powers of ten. 10³ is 1,000 and 10^{−3} is 0.001. The exponent says how many places the decimal point moves: to the right for plus, to the left for minus. To multiply, add the exponents. To divide, subtract the exponent at the bottom.'
why: "10³ × 10² is five tens multiplied together, so the exponents add. Dividing by 10² takes two tens away again. A negative exponent means tens at the bottom: 10^{−2} is [[1|10²]]."
steps:
- 'The problem: work out [[(1.6 × 10^{−19})(3.0 × 10^{5})|2.0 × 10^{−27}]].'
- 'Numbers first: 1.6 × 3.0 = 4.8, and 4.8 ÷ 2.0 = 2.4.'
- 'Exponents at the top: −19 + 5 = −14.'
- 'Take away the exponent at the bottom: −14 − (−27) = −14 + 27 = 13.'
- 'Together: 2.4 × 10^{13}.'
tryit:
- id: physics-2/magnetic-fields-and-forces/refresh/powers-of-ten/try-1
  q: Work out (2.0 × 10^{−7})(4.5 × 10^{3}).
  a: "9.0 × 10^{−4}, because 2.0 × 4.5 = 9.0 and −7 + 3 = −4."
- id: physics-2/magnetic-fields-and-forces/refresh/powers-of-ten/try-2
  q: Write 0.25 mT in teslas.
  a: "2.5 × 10^{−4} T, because milli is 10^{−3} and 0.25 is 2.5 × 10^{−1}."
visual:
  kind: value_rows
  params:
    headings:
    - Prefix
    - Means
    - Example
    rows:
    - - milli, m
      - "10⁻³"
      - "1.5 mT"
    - - micro, μ
      - "10⁻⁶"
      - "50 μT"
    - - centi, c
      - "10⁻²"
      - "6.0 cm"
    focus: []
  caption: The prefixes this unit uses. Write each as a power of ten before you calculate.
counter:
- wrong: Dividing by 10^{−27} makes a positive number smaller.
  why: Dividing by 10^{−27} is the same as multiplying by 10^{27}, so a positive number grows.
  right: Subtracting −27 from the exponent adds 27 to it.
tips:
- Do the exponents on paper and only the plain numbers on the calculator. Many slips are lost minus signs in an exponent.
```

## Vocabulary

```quarry-vocab
- id: physics-2/magnetic-fields-and-forces/term/magnetic-field
  term: magnetic field
  pronunciation: mag-NET-ik feeld
  plain: What fills the space around a magnet or a current and pushes charges that move across it. At each point it has a strength B, in teslas, and a direction.
  like: 'A wind map: an arrow for every place.'
  example: At the Earth's surface it is 25 to 65 μT, and a compass needle that can turn freely lines up with it.
  visual:
    kind: value_rows
    params:
      headings:
      - Where
      - Field
      rows:
      - - Earth's surface
        - "25 to 65 μT"
      - - fridge magnet
        - about 1 mT
      - - body scanner
        - "1.5 T"
      focus: []
    caption: Three fields, each far stronger than the one before.
- id: physics-2/magnetic-fields-and-forces/term/tesla
  term: tesla
  pronunciation: TES-luh
  plain: The unit of the magnetic field. 1 T pushes with 1 N on 1 C that flies straight across it at 1 m/s, or on 1 m of wire across it with 1 A.
  like: A unit for how hard the sideways push is.
  example: "1 T = 1 N/(A·m), and 1 mT is a thousandth of it."
  visual:
    kind: note
    params:
      lines:
      - "1 T = 1 N·s/(C·m)"
      - "1 T = 1 N/(A·m)"
      - "1 T = 1,000 mT"
    caption: The same unit from the push on a charge and from the push on a wire.
- id: physics-2/magnetic-fields-and-forces/term/uniform-field
  term: uniform field
  pronunciation: YOO-nih-form feeld
  plain: A field that has the same strength and the same direction at every point of a region.
  like: A steady wind over a wide, flat field.
  example: Well inside a long solenoid the field is close to uniform.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 2
        - 4
        - 2
        - B
      - - 0
        - 1
        - 4
        - 1
        - B
      - - 0
        - 0
        - 4
        - 0
        - B
      guides: []
      angle: []
    caption: 'Three places in a uniform field: equally long arrows, all one way.'
- id: physics-2/magnetic-fields-and-forces/term/right-hand-rule
  term: right-hand rule
  pronunciation: ryt HAND rool
  plain: 'How to find the direction of a magnetic force: fingers of the right hand along the velocity, curl them toward the field, and the thumb shows the force on a positive charge.'
  like: A signpost you always carry with you.
  example: A positive charge that moves east in a field that points north is pushed up.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Fingers
        - along v
      - - Curl
        - toward B
      - - Thumb
        - along the force
    caption: The force on a positive charge. For a negative one, turn it around.
- id: physics-2/magnetic-fields-and-forces/term/lorentz-force
  term: Lorentz force
  pronunciation: LOR-ents fors
  plain: 'The electric and the magnetic force on a charge together: F = q(E + v × B).'
  like: A push along the road and a nudge from the side, felt at once.
  example: In a velocity selector the two parts cancel for an ion that flies through at the speed [[E|B]].
  visual:
    kind: value_rows
    params:
      headings:
      - Part
      - Acts on
      - Direction
      rows:
      - - electric
        - every charge
        - along E
      - - magnetic
        - moving charges
        - across v and B
      focus: []
    caption: The two parts, qE and q(v × B), for a positive charge.
- id: physics-2/magnetic-fields-and-forces/term/cyclotron-frequency
  term: cyclotron frequency
  pronunciation: SY-kluh-tron FREE-kwun-see
  plain: 'How many laps a charge of size q makes each second in a uniform field: f = [[qB|2πm]]. Far below the speed of light, its speed does not matter.'
  like: 'A playground swing: big and small swings take about the same time.'
  example: An electron in 0.50 mT makes 14 million laps each second.
  visual:
    kind: fntable
    params:
      in: speed
      out: laps/s
      x:
      - "1 v"
      - "2 v"
      - "3 v"
      "y":
      - f
      - f
      - f
    caption: Twice or three times the speed, the same number of laps each second.
- id: physics-2/magnetic-fields-and-forces/term/velocity-selector
  term: velocity selector
  pronunciation: vuh-LOS-ih-tee sih-LEK-ter
  plain: Crossed electric and magnetic fields whose pushes on an ion are opposite. Only ions with the speed v = [[E|B]] fly straight on.
  like: A gate that opens only for walkers at the right pace.
  example: "45,000 N/C and 0.30 T let through 1.5 × 10^{5} m/s."
  visual:
    kind: value_rows
    params:
      headings:
      - Speed
      - Stronger push
      - Path
      rows:
      - - below E/B
        - electric
        - bends one way
      - - E/B
        - neither
        - straight
      - - above E/B
        - magnetic
        - the other way
      focus:
      - 2
    caption: A narrow slit passes only speeds close to the one in the middle row.
- id: physics-2/magnetic-fields-and-forces/term/ion
  term: ion
  aliases:
  - ions
  pronunciation: EYE-on
  plain: An atom or a group of atoms with a charge, because it has lost or gained electrons.
  like: A bank account that does not stand at zero.
  example: A magnesium atom that has lost one electron has the charge +1.60 × 10^{−19} C.
  visual:
    kind: value_rows
    params:
      headings:
      - Electrons
      - Charge
      rows:
      - - one lost
        - +e
      - - two lost
        - "+2e"
      - - one gained
        - −e
      focus: []
    caption: The size e is 1.60 × 10^{−19} C.
- id: physics-2/magnetic-fields-and-forces/term/mass-spectrometer
  term: mass spectrometer
  pronunciation: mas spek-TROM-ih-ter
  plain: A device that sorts ions by their mass for each unit of charge. In a magnetic field, at the same speed and charge, the heavier ones swing around in wider circles.
  like: A bend in the road that heavy trucks take wider than small cars.
  example: At 1.5 × 10^{5} m/s in 0.50 T, two kinds of magnesium land 1.2 cm apart.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Selector
        - one speed
      - - Field B₂
        - half a circle
      - - Landing
        - "2r from the slit"
    caption: The path of an ion through the device.
- id: physics-2/magnetic-fields-and-forces/term/hall-effect
  term: Hall effect
  pronunciation: hawl ih-FEKT
  plain: The small voltage across a strip that carries a current through a magnetic field, because the field drives the moving charges to one edge.
  like: A crosswind that pushes everyone on a bridge toward one railing.
  example: "20 A through a copper strip 0.10 mm thick in 1.2 T gives about 18 μV."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Drift
        - along the strip
      - - Push
        - to one edge
      - - Voltage
        - across the strip
    caption: V_{H} = [[IB|nqt]], with the thickness t along the field.
- id: physics-2/magnetic-fields-and-forces/term/hall-voltage
  term: Hall voltage
  pronunciation: hawl VOHL-tij
  plain: The voltage from edge to edge of a strip in the Hall effect, V_{H} = [[IB|nqt]]. It grows with the field, so it can measure one.
  like: A tilt in a tray of water that tells you how hard it is being pushed.
  example: At a fixed current, a field twice as strong gives twice the Hall voltage.
  visual:
    kind: fntable
    params:
      in: field
      out: voltage
      x:
      - "0.25 T"
      - "0.50 T"
      - "0.75 T"
      "y":
      - "4 mV"
      - "8 mV"
      - "12 mV"
    caption: A field meter whose strip gives 4 mV in 0.25 T.
- id: physics-2/magnetic-fields-and-forces/term/magnetic-moment
  term: magnetic moment
  pronunciation: mag-NET-ik MOH-munt
  plain: 'How strongly a coil acts as a magnet: μ = NIA, in A·m². It points square to the coil, along the right thumb when the fingers follow the current.'
  like: The strength and the pointing direction of a compass needle.
  example: "80 turns of 15 cm² with 0.50 A have μ = 0.060 A·m²."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Turns
        - "80"
      - - Current
        - "0.50 A"
      - - Area
        - "0.0015 m²"
      - - Moment
        - "0.060 A·m²"
    caption: Multiply the first three to get the fourth.
- id: physics-2/magnetic-fields-and-forces/term/biot-savart-law
  term: Biot-Savart law
  pronunciation: BEE-oh suh-VAR law
  plain: 'The rule for the field of one short piece of a steady current: dB = [[μ_{0}|4π]] · [[I ds sin θ|r²]]. Add the fields of all the pieces, as arrows, to get the whole field.'
  like: Adding the light of many small lamps.
  example: Around a full circle it adds up to [[μ_{0}I|2R]] at the center.
  visual:
    kind: fntable
    params:
      in: distance
      out: field
      x:
      - "1"
      - "2"
      - "3"
      "y":
      - "1"
      - "1/4"
      - "1/9"
    caption: The field of one short piece at one, two and three times the distance in the same direction.
- id: physics-2/magnetic-fields-and-forces/term/permeability-of-free-space
  term: permeability of free space
  aliases:
  - magnetic constant
  pronunciation: per-mee-uh-BIL-ih-tee uv free spays
  plain: The constant μ_{0} ≈ 4π × 10^{−7} T·m/A. It says how much field a current makes in empty space.
  like: An exchange rate between amperes and teslas.
  example: "20 A at 2 cm from a long wire: 2 × 10^{−7} × [[20|0.02]] = 200 μT."
  visual:
    kind: note
    params:
      lines:
      - μ_{0} ≈ 4π × 10^{−7} T·m/A
      - '[[μ_{0}|2π]] ≈ 2 × 10^{−7}'
      - '[[μ_{0}|4π]] ≈ 1 × 10^{−7}'
    caption: With wires and arcs the π cancels, and the round numbers are left.
- id: physics-2/magnetic-fields-and-forces/term/right-hand-grip-rule
  term: right-hand grip rule
  pronunciation: ryt HAND grip rool
  plain: 'How to find the field around a wire: grip it with the right hand, thumb along the current, and the fingers wrap around the way the field does.'
  like: Holding a bicycle handlebar with the thumb stretched out along it.
  example: Around a current that comes toward you the field runs counterclockwise.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 2
        - 0
        - 2
        - 1.5
        - B
      - - -2
        - 0
        - -2
        - -1.5
        - B
      guides:
      - - 0
        - 0
        - 2
        - 0
      - - 0
        - 0
        - -2
        - 0
      angle: []
    caption: A current that comes toward you at (0, 0). On its right the field points up, on its left down.
- id: physics-2/magnetic-fields-and-forces/term/amperes-law
  term: Ampere's law
  pronunciation: AM-peerz law
  plain: 'Around any closed path, the sum of the field along the path is μ_{0} times the net steady current through it: ∮ B · ds = μ_{0}I_{enc}.'
  like: A walk around a post in a ring of wind.
  example: Once around a wire with 10 A gives 12.6 μT·m on every circle.
  visual:
    kind: value_rows
    params:
      headings:
      - Path
      - Length
      - Current
      rows:
      - - around a wire
        - "2πr"
        - I
      - - in a solenoid
        - L
        - nLI
      - - in a toroid
        - "2πr"
        - NI
      focus: []
    caption: The length on which B runs along the path, and the current through the path. In every row B times the length equals μ₀ times the current.
- id: physics-2/magnetic-fields-and-forces/term/solenoid
  term: solenoid
  pronunciation: SOH-luh-noyd
  plain: A long coil wound like a spring. Away from its ends, the field inside is even and runs along the coil, B = μ_{0}nI, and the field outside is close to zero.
  like: A paper towel tube with thread wound tightly along its whole length.
  example: "2,400 turns on a meter with 1.8 A give 5.4 mT."
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Turns ÷ length
        - "600 ÷ 0.25 m"
      - - "n"
        - "2,400 per meter"
      - - B at 1.8 A
        - "5.4 mT"
    caption: Divide by the length first.
- id: physics-2/magnetic-fields-and-forces/term/toroid
  term: toroid
  pronunciation: TOR-oyd
  plain: A coil wound closely around a ring. Its field runs in circles inside the ring, B = [[μ_{0}NI|2πr]], and is close to zero everywhere else.
  like: A solenoid bent around until its two ends meet, like a doughnut.
  example: "400 turns with 1.5 A give 2.4 mT at 5.0 cm from the center of the hole."
  visual:
    kind: value_rows
    params:
      headings:
      - Place
      - Turns counted
      - Field
      rows:
      - - in the hole
        - "0"
        - "0"
      - - inside the ring
        - "N"
        - falls as 1/r
      - - outside
        - N − N
        - "0"
      focus:
      - 2
    caption: Only a circle inside the ring has a net current through it.
- id: physics-2/magnetic-fields-and-forces/term/coaxial-cable
  term: coaxial cable
  pronunciation: koh-AK-see-ul KAY-bul
  plain: A cable with a core in the middle and a sheath around it. Equal currents run out in one and back in the other, so there is no field outside.
  like: 'A pencil: the lead is the core and the painted skin is the sheath.'
  example: With 2.5 A both ways the field is 0.25 mT at 2.0 mm, in the insulation, and zero outside.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Core
        - "+2.5 A"
      - - Sheath
        - −2.5 A
      - - Net
        - "0 A"
    caption: A circle around the whole cable catches both currents.
- id: physics-2/magnetic-fields-and-forces/term/ferromagnetism
  term: ferromagnetism
  aliases:
  - ferromagnetic
  pronunciation: FAIR-oh-MAG-nuh-tiz-um
  plain: The strong magnetism of iron, nickel, cobalt and many of their alloys, whose atoms hold each other in line in patches called domains.
  like: Groups of friends in a crowd, each group facing one way.
  example: An iron core can make a coil's field hundreds of times as strong.
  visual:
    kind: value_rows
    params:
      headings:
      - Iron
      - Its domains
      - Its field
      rows:
      - - plain
        - point every way
        - cancels
      - - in a coil
        - mostly lined up
        - adds
      focus:
      - 2
    caption: The atoms are magnets in both rows. Only their order differs.
- id: physics-2/magnetic-fields-and-forces/term/domain
  term: domain
  pronunciation: doh-MAYN
  plain: A small patch in a ferromagnetic material in which the magnetic moments of all the atoms point the same way.
  like: One table at a party where everybody follows the same talk.
  example: In a nail that is not magnetized the domains point in many directions.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 1.5
        - 0
        - "1"
      - - 2
        - 0
        - 3.5
        - 0
        - "2"
      - - 6
        - 0
        - 4.5
        - 0
        - "3"
      - - 8
        - 0
        - 6.5
        - 0
        - "4"
      guides:
      - - 4
        - -1
        - 4
        - 1
      angle: []
    caption: Four atoms, two in each of two domains. The dashed line is the border between the domains.
- id: physics-2/magnetic-fields-and-forces/term/permanent-magnet
  term: permanent magnet
  pronunciation: PUR-muh-nunt MAG-nit
  plain: A piece of ferromagnetic material in which much of the order of the domains stays without any current.
  like: A crowd that goes on facing the stage after the singer has left.
  example: A fridge magnet makes a field of about 1 mT with no current in any wire.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - No current
        - "0 T"
      - - Current on
        - "0.80 T"
      - - Off again
        - "0.35 T"
    caption: 'A steel rod in a coil: part of the field stays when the current stops.'
- id: physics-2/magnetic-fields-and-forces/term/relative-permeability
  term: relative permeability
  pronunciation: REL-uh-tiv per-mee-uh-BIL-ih-tee
  plain: How many times as strong the field becomes when a material fills a toroid, or a coil so long and thin that its ends do not matter. It is written μ_{r}.
  like: An amplifier's volume setting.
  example: With μ_{r} = 600, the 1.0 mT of a toroid becomes 0.60 T.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Coil alone
        - "1.0 mT"
      - - Core
        - × 600
      - - Together
        - "0.60 T"
    caption: The factor 600 holds at this field. Near saturation it is smaller.
- id: physics-2/magnetic-fields-and-forces/term/saturation
  term: saturation
  pronunciation: sach-uh-RAY-shun
  plain: The state in which all the atoms of a ferromagnetic material are in line, so what it adds to the field cannot grow. For iron that is about 2.2 T.
  like: A sponge that is full.
  example: Where a coil's own field is 12 mT, an iron core gives at most about 2.2 T, not 900 times 12 mT.
  visual:
    kind: fntable
    params:
      in: coil alone
      out: with iron
      x:
      - "1 mT"
      - "2 mT"
      - "5 mT"
      - "8 mT"
      "y":
      - "0.8 T"
      - "1.6 T"
      - "2.2 T"
      - "2.2 T"
    caption: 'The simplified core of the last lesson: first in step, and then nearly flat, because the iron adds no more.'
- id: physics-2/magnetic-fields-and-forces/term/curie-temperature
  term: Curie temperature
  pronunciation: KYOOR-ee TEM-pruh-chur
  plain: The temperature above which a ferromagnetic material loses its lined-up order. For iron it is 1,043 K, about 770 °C.
  like: The point at which a crowd is too restless to face one way.
  example: A red-hot nail at 800 °C is not pulled the way a cold one is.
  visual:
    kind: value_rows
    params:
      headings:
      - Iron at
      - Its domains
      rows:
      - - "20 °C"
        - in order
      - - "770 °C"
        - break up
      - - "800 °C"
        - none
      - - "1,538 °C"
        - none, it melts
      focus:
      - 2
    caption: The order is lost long before the iron melts.
```
