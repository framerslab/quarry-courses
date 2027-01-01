---
id: b220cfd9-4c04-5096-b1b0-fa896aea2498
slug: overview
title: Galaxies and cosmology
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/galaxies-and-cosmology
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - general-relativity-and-lensing
  - galaxies-distance-ladder-dark-matter
  - supermassive-black-holes-and-quasars
  - galaxy-clusters-mergers-cosmic-web
  - expanding-universe-and-redshift
  - big-bang-cmb-and-dark-energy
  - astrobiology-habitable-zones-seti
---

# Galaxies and cosmology

## The story

This unit goes from single galaxies to the universe as a whole. It starts with Einstein's picture of gravity, which also shows how light can weigh things we cannot see. Then it measures how far away galaxies are and how heavy they are, and meets dark matter, giant black holes and the web that galaxies form. The second half follows the expansion of the universe back to a hot beginning and looks at the dark energy that is speeding it up. The last lesson asks where life might be, and how we would know.

## In picture-book words

```quarry-eli5
text: |-
  Fly over a country at night. Towns are islands of light, roads join them in glowing threads, and between the threads lies dark land. The universe looks like that from far enough away. The islands are galaxies, most of them with millions to trillions of stars. They gather in groups and clusters, and these line up along threads with great dark spaces between.

  The lights do not show you everything. When astronomers weigh galaxies by how fast things circle in them, most of the weight turns out to be something that does not shine at all. They call it dark matter.

  Now imagine that the land itself is stretching, so that every town slowly gets farther from every other. Run that backward and everything was once close together and very hot. That beginning was 13.8 billion years ago, and we can see its glow.
visual:
  kind: stage_tiles
  params:
    stages:
    - - Milky Way
      - "100,000 ly"
    - - Local Group
      - "10 million ly"
    - - Coma Cluster
      - "20 million ly"
    - - Galaxy walls
      - "100+ million ly"
  caption: How wide things are, in light-years (ly). The Milky Way is one member of the Local Group. The Coma Cluster and the great walls of galaxies are larger gatherings farther off.
```

## The plan

```quarry-plan
know:
- Gravity bends light, slows clocks and reddens light that climbs out of it. Lensing counts all the mass, seen or unseen.
- 'Level rotation curves mean that a galaxy''s mass keeps growing beyond its stars: dark matter.'
- 'The distance ladder: parallax, then Cepheids, then Type Ia supernovae.'
- The farther a galaxy, the faster its distance grows. Redshift measures how much the universe has stretched.
- 'Three supports of the Big Bang: the expansion, the helium and the background light. Today: 68 percent dark energy, 27 percent dark matter, 5 percent ordinary matter.'
rebuild:
- The mass inside an orbit. Set [[v²|r]] equal to [[GM|r²]] and solve for M.
- The square root in distance ratios. Light thins out with the square of the distance, so undo a square.
- The Hubble time. Divide 1 Mpc by the speed of a galaxy that is 1 Mpc away.
- 'The quarter of helium. Count 2 neutrons with 14 protons: one helium nucleus of mass 4 out of 16.'
sheet:
- 'R_{s} = [[2GM|c²]], 2.95 km for each solar mass. Where gravity is weak, bending: θ ≈ [[4GM|c² b]], 1.75″ at the Sun''s edge. Gravitational redshift, seen from far away: [[R_{s}|2R]].'
- M = [[v² r|G]] with G = 4.30 × 10⁻⁶ for kpc, km/s and solar masses. [[d_{2}|d_{1}]] = √{[[b_{1}|b_{2}]]}.
- 'Black holes: M = [[a³|P²]] from the orbit of a light body, in solar masses, AU and years. Light: about L = 0.1 m c², with m the mass that falls in each second. Size of the part that flickers: no more than about c t.'
- v = H_{0} d with H_{0} ≈ 70 km/s for each Mpc. 1 + z = [[λ_{seen}|λ_{sent}]] = [[a_{now}|a_{then}]]. T = 2.725 K × (1 + z).
- 'Same light as Earth: d = √{[[L|L_{sun}]]} AU. N = R_{*} f_{p} n_{e} f_{l} f_{i} f_{c} T.'
devices:
- Level speed, more mass.
- Dark matter pulls together. Dark energy drives apart.
- Far away is long ago.
```

## Refreshers

```quarry-refresh
id: astronomy/galaxies-and-cosmology/refresh/linear-slopes-and-proportional-models
title: Proportional quantities
plain: 'Two quantities are proportional when one is always the same number times the other: y = k x, with a k that is not 0. Double x and y doubles. Cut x in half and y is cut in half. The graph is a straight line through 0, and its slope is k. To go from y back to x, divide by k.'
why: Several laws in this unit have this shape. A galaxy's speed is proportional to its distance, and a black hole's radius is proportional to its mass. One known pair, other than 0 and 0, then gives you all the others.
steps:
- 'The problem: a hose fills an empty pool at a steady 12 liters a minute. How much water is in after 35 minutes, and when are there 300 liters?'
- The amount is proportional to the time, so y = 12 x.
- 'Forward: 12 × 35 = 420 liters.'
- 'Backward: [[300|12]] = 25 minutes.'
- 'Check: [[420|35]] = 12 and [[300|25]] = 12, the same slope both times.'
tryit:
- id: astronomy/galaxies-and-cosmology/refresh/linear-slopes-and-proportional-models/try/forward
  q: y = 70 x. What is y when x = 30?
  a: "2,100, because 70 × 30 = 2,100."
- id: astronomy/galaxies-and-cosmology/refresh/linear-slopes-and-proportional-models/try/backward
  q: y = 70 x. Which x gives y = 5,600?
  a: "80, because 5,600 ÷ 70 = 80."
counter:
- wrong: y = 12 x + 50 is proportional too, since its graph is a straight line.
  why: At x = 0 it gives 50, not 0, so doubling x does not double y.
  right: Only a line through 0 is a proportion.
tips:
- 'First look at x = 0: there y must be 0 too. Then divide y by x for every pair in which x is not 0. In a proportion the answer is the same every time, so one pair that differs is enough to rule it out.'
visual:
  kind: fntable
  params:
    in: minutes
    out: liters
    x:
    - 0
    - 10
    - 25
    - 35
    "y":
    - 0
    - 120
    - 300
    - 420
    eval:
    - 35
    solve: 300
  caption: "12 liters a minute: 420 liters after 35 minutes, and 300 liters after 25."
```

```quarry-refresh
id: astronomy/galaxies-and-cosmology/refresh/ratios-with-squares-and-square-roots
title: Ratios with squares and square roots
plain: 'Light spreads out as it travels, so a lamp 3 times as far away looks 3² = 9 times fainter. To run this backward, take a square root: a lamp that looks 9 times fainter is √{9} = 3 times as far away. You never need to know how bright either lamp is, only that they are alike.'
why: At 3 times the distance the same light covers a sphere with 3² = 9 times the area, so each square meter gets one ninth. Undoing a square is what a square root does.
steps:
- 'The problem: two lamps are alike. The first is 40 m away. The second looks 36 times fainter. How far away is it?'
- 'Take the square root of the ratio: √{36} = 6, so it is 6 times as far.'
- "6 × 40 m = 240 m."
- 'Check: [[240|40]] = 6, and 6² = 36, so it does look 36 times fainter.'
tryit:
- id: astronomy/galaxies-and-cosmology/refresh/ratios-with-squares-and-square-roots/try/forward
  q: A lamp is moved to 4 times its distance. How many times fainter does it look?
  a: "16 times, because 4² = 16."
- id: astronomy/galaxies-and-cosmology/refresh/ratios-with-squares-and-square-roots/try/backward
  q: One of two lamps that are alike looks 400 times fainter. How many times as far away is it?
  a: "20 times, because √{400} = 20."
counter:
- wrong: "100 times fainter means 100 times as far away."
  why: That forgets the square. At 100 times the distance a lamp looks 10,000 times fainter.
  right: "100 times fainter means √{100} = 10 times as far."
tips:
- From distance to faintness, square. From faintness to distance, take the root.
visual:
  kind: fntable
  params:
    in: times as far
    out: times fainter
    x:
    - 1
    - 2
    - 3
    - 6
    - 10
    "y":
    - 1
    - 4
    - 9
    - 36
    - 100
    solve: 36
  caption: The lower row is the square of the upper row. Read upward to take the square root.
```

```quarry-refresh
id: astronomy/galaxies-and-cosmology/refresh/logarithmic-scales-and-orders-of-magnitude
title: Parsecs, light-years and powers of ten
plain: 'Astronomers measure long distances in parsecs (pc). One parsec is 3.26 light-years. A thousand parsecs is a kiloparsec (kpc), and a million is a megaparsec (Mpc). Stars near us are a few parsecs apart, a galaxy is tens of kiloparsecs across, and neighboring clusters are many megaparsecs apart. Numbers this large are written with powers of ten: 6.1 × 10¹⁰ is 61,000,000,000.'
why: Each formula in this unit expects certain units. A distance in Mpc put where kpc belongs is 1,000 times too small, and the answer comes out wrong.
steps:
- 'The problem: Andromeda is 770 kpc away. Write that in Mpc and in millions of light-years.'
- "1 Mpc is 1,000 kpc, so divide: [[770|1,000]] = 0.77 Mpc."
- "1 Mpc is 3.26 million light-years, so multiply: 0.77 × 3.26 ≈ 2.5 million light-years."
- 'Check: 770,000 pc × 3.26 = 2,510,200 light-years.'
tryit:
- id: astronomy/galaxies-and-cosmology/refresh/logarithmic-scales-and-orders-of-magnitude/try/kpc-to-ly
  q: The Sun is 8.2 kpc from the center of the Milky Way. How many light-years is that?
  a: About 27,000, because 8,200 × 3.26 = 26,732.
- id: astronomy/galaxies-and-cosmology/refresh/logarithmic-scales-and-orders-of-magnitude/try/ly-to-mpc
  q: The Virgo Cluster is 54 million light-years away. How many Mpc is that?
  a: About 16.6, because 54 ÷ 3.26 ≈ 16.6.
counter:
- wrong: A light-year is a length of time.
  why: It is the distance that light covers in a year, about 9.5 × 10¹² km.
  right: Light from 2.5 million light-years away has traveled for 2.5 million years.
tips:
- To multiply powers of ten, add the exponents. To divide, subtract them.
visual:
  kind: stage_tiles
  params:
    stages:
    - - "1 pc"
      - "3.26 ly"
    - - "1 kpc"
      - "1,000 pc"
    - - "1 Mpc"
      - "1,000 kpc"
  caption: Each step up from the parsec is 1,000 times longer.
```

## Vocabulary

```quarry-vocab
- id: astronomy/galaxies-and-cosmology/term/general-relativity
  term: general relativity
  pronunciation: JEN-er-ul rel-uh-TIV-ih-tee
  plain: Einstein's theory of gravity. Mass and energy curve space and time, and things follow the straightest paths through them.
  like: Walkers on a round Earth who drift together though nothing pulls them.
  example: It gives 1.75″ for the bending of starlight at the Sun's edge.
  visual:
    kind: note
    params:
      lines:
      - Mass curves spacetime.
      - Curved spacetime guides motion.
    caption: The theory in two lines.
- id: astronomy/galaxies-and-cosmology/term/spacetime
  term: spacetime
  pronunciation: SPAYS-tym
  plain: 'Space and time taken as one thing with four directions: three of space and one of time.'
  like: An appointment, which needs both a place and an hour.
  example: A planet's path around the Sun is a straightest path through curved spacetime.
  visual:
    kind: note
    params:
      lines:
      - "3 directions of space"
      - + 1 of time
      - = 4 in all
    caption: What spacetime puts together.
- id: astronomy/galaxies-and-cosmology/term/equivalence-principle
  term: equivalence principle
  pronunciation: ih-KWIV-uh-lens PRIN-sih-pul
  plain: The law that no test inside a small cabin, where gravity is the same from wall to wall, can tell standing in gravity from gaining speed at the same rate in empty space.
  like: The press of the floor in an elevator that starts upward.
  example: Light curves toward the floor in the rocket, so it must curve in gravity as well.
  visual:
    kind: value_rows
    params:
      headings:
      - Cabin
      - A ball
      - Light
      rows:
      - - On Earth
        - Falls
        - Bends
      - - In a rocket
        - Falls
        - Bends
      focus: []
    caption: Both cabins show the same things inside.
- id: astronomy/galaxies-and-cosmology/term/gravitational-lensing
  term: gravitational lensing
  pronunciation: grav-ih-TAY-shun-ul LEN-zing
  plain: The bending of light by the gravity of something heavy between us and the source. It can shift, stretch, brighten or repeat the image.
  like: A lamp seen through the foot of a wine glass.
  example: A galaxy straight in front of another can turn it into a ring of light.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 12
        - 0
        - 6
        - 2
        - A
      - - 6
        - 2
        - 0
        - 0
        - A
      guides:
      - - 6
        - 2
        - 12
        - 4
      angle: []
    caption: One ray from a galaxy at 12 bends near a mass at 6 and reaches us at 0. The dashed line shows where we see it.
- id: astronomy/galaxies-and-cosmology/term/gravitational-redshift
  term: gravitational redshift
  pronunciation: grav-ih-TAY-shun-ul RED-shift
  plain: The stretching of light that climbs away from something heavy, as it is seen from farther up.
  like: A ball thrown upward gets slower. Light cannot get slower, so it gets redder.
  example: Light from the white dwarf Sirius B is stretched by about 2.7 parts in 10,000.
  visual:
    kind: note
    params:
      lines:
      - '[[Δλ|λ]] ≈ [[R_{s}|2R]]'
      - 'Sirius B: 2.67 × 10⁻⁴'
    caption: The stretch at the surface of a star of radius R.
- id: astronomy/galaxies-and-cosmology/term/milky-way
  term: Milky Way
  pronunciation: MIL-kee way
  plain: Our own galaxy, a barred spiral about 100,000 light-years across.
  like: A city seen from inside, as a band of lights along the horizon.
  example: The Sun is roughly 27,000 light-years from its center.
  visual:
    kind: note
    params:
      lines:
      - "100,000 light-years across"
      - 'Sun to center: 27,000 light-years'
    caption: The size of the Milky Way and our place in it.
- id: astronomy/galaxies-and-cosmology/term/rotation-curve
  term: rotation curve
  pronunciation: roh-TAY-shun kurv
  plain: A graph of how fast stars and gas circle in a galaxy at each distance from the center.
  like: Lap speeds written beside each lane of a running track.
  example: The Milky Way's curve falls only from 229 to 200 km/s between 8.2 and 25 kpc.
  visual:
    kind: fntable
    params:
      in: kpc
      out: km/s
      x:
      - 8.2
      - 12
      - 16
      - 20
      - 25
      "y":
      - 229
      - 223
      - 216
      - 209
      - 200
    caption: Speeds in the Milky Way, nearly level.
- id: astronomy/galaxies-and-cosmology/term/dark-matter
  term: dark matter
  pronunciation: dark MAT-er
  plain: Matter that gives off, blocks and scatters no light we can detect, and that we know only by its gravity.
  like: Wind, which you know by the leaves it moves.
  example: There is about five times as much of it as of ordinary matter.
  visual:
    kind: note
    params:
      lines:
      - 'Dark matter: 27 percent'
      - 'Ordinary matter: 5 percent'
    caption: Shares of today's energy in the universe.
- id: astronomy/galaxies-and-cosmology/term/dark-matter-halo
  term: dark matter halo
  pronunciation: dark MAT-er HAY-loh
  plain: The rounded cloud of dark matter in which a galaxy or a cluster sits, many times wider than its stars.
  like: The dark tree that holds up a string of lights.
  example: The Milky Way's halo has very roughly 10¹² solar masses.
  visual:
    kind: note
    params:
      lines:
      - 'Stars: 6 × 10¹⁰ M_{sun}'
      - 'Halo: about 10¹² M_{sun}'
    caption: The Milky Way's stars and its halo.
- id: astronomy/galaxies-and-cosmology/term/cosmic-distance-ladder
  term: cosmic distance ladder
  pronunciation: KOZ-mik DIS-tuns LAD-er
  plain: The chain of methods for measuring distance in which each one sets the scale for the next one out.
  like: Measuring a room with a ruler, then a street in rooms.
  example: Parallax sets the scale for Cepheids, and Cepheids for Type Ia supernovae.
  visual:
    kind: mermaid
    params:
      title: Three rungs
      source: |-
        flowchart LR
          P[Parallax] --> C[Cepheids]
          C --> S[Type Ia]
    caption: Each rung sets the scale for the next.
- id: astronomy/galaxies-and-cosmology/term/standard-candle
  term: standard candle
  pronunciation: STAN-derd KAN-dul
  plain: An object whose true brightness we can work out without knowing its distance, so that how bright it looks tells us how far away it is.
  like: A street lamp of a known make, seen down a long road.
  example: Cepheids and Type Ia supernovae.
  visual:
    kind: fntable
    params:
      in: times fainter
      out: times as far
      x:
      - 4
      - 9
      - 25
      - 100
      "y":
      - 2
      - 3
      - 5
      - 10
    caption: 'For two candles that are alike: distance goes with the square root.'
  aliases:
  - standard candles
- id: astronomy/galaxies-and-cosmology/term/cepheid
  term: Cepheid
  pronunciation: SEF-ee-id
  aliases:
  - Cepheids
  - Cepheid variable
  plain: A giant star that swells and shrinks on a regular beat. The slower the beat, the more light it gives out.
  like: 'A bell: the deeper the tone, the larger the bell.'
  example: A 30-day Cepheid gives out about 2.9 times the light of a 10-day one.
  visual:
    kind: fntable
    params:
      in: days
      out: light
      x:
      - 3
      - 10
      - 30
      - 50
      "y":
      - 0.31
      - 1
      - 2.9
      - 4.8
    caption: Period and visible light, with a 10-day Cepheid counted as 1. Rounded from Cepheids near us.
- id: astronomy/galaxies-and-cosmology/term/type-ia-supernova
  term: Type Ia supernova
  pronunciation: type wun-AY soo-per-NOH-vuh
  aliases:
  - Type Ia supernovae
  plain: The explosion of a white dwarf by runaway fusion. After a correction for how quickly it fades, its peak brightness is nearly always the same.
  like: A flare gun that always burns about as brightly.
  example: In 1998 such explosions showed that the expansion is speeding up.
  visual:
    kind: note
    params:
      lines:
      - White dwarf
      - Runaway fusion
      - Nearly the same peak
    caption: Why it works as a standard candle.
- id: astronomy/galaxies-and-cosmology/term/supermassive-black-hole
  term: supermassive black hole
  pronunciation: soo-per-MASS-iv blak hohl
  plain: A black hole of millions to billions of solar masses at the center of a galaxy.
  like: A single very heavy stone in the middle of a wide pond.
  example: Sagittarius A*, with about 4.3 million solar masses.
  visual:
    kind: note
    params:
      lines:
      - Sagittarius A*
      - "4.3 million solar masses"
      - 'Edge, without spin: 0.085 AU'
    caption: The black hole at the center of the Milky Way.
- id: astronomy/galaxies-and-cosmology/term/accretion-disk
  term: accretion disk
  pronunciation: uh-KREE-shun disk
  plain: A flat, turning disk of gas around a black hole or a star. Friction heats it and makes it glow while the gas works its way inward.
  like: Water that circles a drain before it goes down.
  example: Around a well-fed black hole, about a tenth of the mc² of the gas leaves as light.
  visual:
    kind: note
    params:
      lines:
      - L = 0.1 m c²
      - 'm: mass that falls in each second'
    caption: The light of a disk around a well-fed black hole.
- id: astronomy/galaxies-and-cosmology/term/active-galactic-nucleus
  term: active galactic nucleus
  pronunciation: AK-tiv guh-LAK-tik NOO-klee-us
  aliases:
  - AGN
  - active galactic nuclei
  plain: The bright center of a galaxy whose supermassive black hole is being fed with gas.
  like: A furnace that is lit only while someone shovels in coal.
  example: Quasars are the brightest kind.
  visual:
    kind: value_rows
    params:
      headings:
      - Center
      - Gas
      - Light
      rows:
      - - Quiet
        - Little
        - Faint
      - - Active
        - Steady
        - Bright
      - - Quasar
        - Plenty
        - Brightest
      focus:
      - 2
      - 3
    caption: What the black hole is fed decides how bright the center is.
- id: astronomy/galaxies-and-cosmology/term/quasar
  term: quasar
  pronunciation: KWAY-zar
  plain: A galaxy center so bright that it outshines all the galaxy's stars. A supermassive black hole powers it by taking in gas.
  like: One floodlight that drowns out the lights of a whole city.
  example: A quasar that takes in half a solar mass a year shines like 740 billion Suns.
  visual:
    kind: mermaid
    params:
      title: What powers a quasar
      source: |-
        flowchart LR
          G[Gas] --> D[Hot disk]
          D --> L[Light]
          D --> B[Black hole]
    caption: The light comes from the disk, outside the black hole.
  aliases:
  - quasars
- id: astronomy/galaxies-and-cosmology/term/local-group
  term: Local Group
  pronunciation: LOH-kul groop
  plain: The gathering of more than 50 galaxies to which the Milky Way and Andromeda belong.
  like: Two towns with their villages.
  example: Andromeda is 2.5 million light-years from us.
  visual:
    kind: note
    params:
      lines:
      - Two large spirals
      - One smaller spiral
      - Dozens of dwarf galaxies
    caption: Who is in the Local Group.
- id: astronomy/galaxies-and-cosmology/term/galaxy-cluster
  term: galaxy cluster
  pronunciation: GAL-uk-see KLUS-ter
  aliases:
  - galaxy clusters
  plain: Hundreds to thousands of galaxies held together by gravity, with hot gas between them and dark matter around them.
  like: A large city beside the village of the Local Group.
  example: The Virgo Cluster has some 2,000 galaxies and is 54 million light-years away.
  visual:
    kind: note
    params:
      lines:
      - Stars of the galaxies
      - Hot gas
      - Dark matter
    caption: What a cluster is made of, from the smallest share of the mass to the largest.
- id: astronomy/galaxies-and-cosmology/term/cosmic-web
  term: cosmic web
  pronunciation: KOZ-mik web
  plain: 'The largest pattern in the universe: threads and sheets of galaxies around huge regions with few galaxies.'
  like: Soap foam, with walls and edges around empty bubbles.
  example: Clusters sit where threads meet.
  visual:
    kind: value_rows
    params:
      headings:
      - Part
      - Galaxies
      rows:
      - - Cluster
        - Crowded
      - - Filament
        - Many
      - - Void
        - Few
      focus: []
    caption: The parts of the web, from crowded to nearly empty.
- id: astronomy/galaxies-and-cosmology/term/galaxy-merger
  term: galaxy merger
  pronunciation: GAL-uk-see MUR-jer
  plain: Two or more galaxies that fall together and become one. Stars hardly ever touch, but gas clouds collide and make new stars.
  like: Two crowds that walk through each other and end as one.
  example: Two merged spirals often leave an elliptical.
  visual:
    kind: note
    params:
      lines:
      - Stars pass
      - Gas collides
      - One galaxy remains
    caption: What happens in a merger.
- id: astronomy/galaxies-and-cosmology/term/lookback-time
  term: lookback time
  pronunciation: LOOK-bak tym
  plain: How long the light we see has been on its way. We see the object as it was that long ago.
  like: A postcard that tells you how a friend was last month.
  example: With a lookback time of 9.5 billion years, the universe was 4.3 billion years old.
  visual:
    kind: note
    params:
      lines:
      - "13.8 − 9.5 = 4.3"
      - billion years
    caption: Age now, minus lookback time, is the age then.
- id: astronomy/galaxies-and-cosmology/term/hubble-lemaitre-law
  term: Hubble-Lemaître law
  pronunciation: HUB-ul luh-MET-ruh law
  aliases:
  - Hubble's law
  plain: 'The distance to a far galaxy grows at a speed proportional to the distance: v = H_{0} d.'
  like: Raisins in rising dough.
  example: At 45 Mpc the speed is 70 × 45 = 3,150 km/s.
  visual:
    kind: fntable
    params:
      in: d (Mpc)
      out: v (km/s)
      x:
      - 10
      - 45
      - 80
      - 120
      "y":
      - 700
      - 3150
      - 5600
      - 8400
      eval:
      - 45
    caption: "70 km/s for each Mpc."
- id: astronomy/galaxies-and-cosmology/term/hubble-constant
  term: Hubble constant
  pronunciation: HUB-ul KON-stunt
  plain: 'The slope of the Hubble-Lemaître law: how much speed each Mpc of distance adds. It is written H_{0} and is about 70 km/s for each Mpc.'
  like: The rate of swelling written on a recipe for dough.
  example: With 70 km/s for each Mpc, a galaxy 10 Mpc away recedes at 700 km/s.
  visual:
    kind: note
    params:
      lines:
      - H_{0} = [[v|d]]
      - '[[3,150 km/s|45 Mpc]] = 70'
    caption: Speed divided by distance.
- id: astronomy/galaxies-and-cosmology/term/cosmological-redshift
  term: cosmological redshift
  pronunciation: koz-muh-LOJ-ih-kul RED-shift
  plain: The lengthening of light waves by the stretching of space while the light travels. 1 + z is the factor by which they have grown.
  like: A wave drawn on a rubber band that is pulled longer.
  example: At z = 3 every wave arrives 4 times as long.
  visual:
    kind: fntable
    params:
      in: z
      out: "1 + z"
      x:
      - 0
      - 1
      - 2
      - 3
      - 4
      "y":
      - 1
      - 2
      - 3
      - 4
      - 5
      eval:
      - 3
    caption: Redshift and the stretch it stands for.
- id: astronomy/galaxies-and-cosmology/term/scale-factor
  term: scale factor
  pronunciation: skayl FAK-ter
  plain: How long the distances between far-apart galaxies are, compared with today. Today it is 1. When light of redshift z left, it was [[1|1 + z]].
  like: The zoom setting on a map.
  example: At z = 4 it was 0.20.
  visual:
    kind: fntable
    params:
      in: z
      out: a
      x:
      - 0
      - 1
      - 3
      - 4
      - 9
      "y":
      - "1"
      - "0.50"
      - "0.25"
      - "0.20"
      - "0.10"
      eval:
      - 4
    caption: The larger the redshift, the closer together the galaxies were.
- id: astronomy/galaxies-and-cosmology/term/big-bang
  term: Big Bang
  pronunciation: big bang
  plain: The hot, dense beginning of the expansion, 13.8 billion years ago, everywhere at once.
  like: A film of the expansion played backward to its start.
  example: Its leftover helium and its glow can both be measured.
  visual:
    kind: note
    params:
      lines:
      - 'Then: hot and dense'
      - 'Now: 2.725 K and thin'
    caption: The universe has cooled as it grew.
- id: astronomy/galaxies-and-cosmology/term/big-bang-nucleosynthesis
  term: Big Bang nucleosynthesis
  pronunciation: big bang noo-klee-oh-SIN-thuh-sis
  plain: 'The making of the first atomic nuclei in the first minutes: hydrogen, about 25 percent helium by mass, and traces of a few others.'
  like: An oven that is hot for a few minutes only.
  example: "100 neutrons and 700 protons give 200 units of helium out of 800."
  visual:
    kind: vega_lite
    params:
      spec:
        title: First ordinary matter, percent
        data:
          values:
          - E: Hydrogen
            P: 75
          - E: Helium
            P: 25
        mark: bar
        encoding:
          x:
            field: E
            type: nominal
            sort: null
            title: Element
          "y":
            field: P
            type: quantitative
            title: Percent
            scale:
              domain:
              - 0
              - 100
    caption: About 75 percent hydrogen and 25 percent helium.
- id: astronomy/galaxies-and-cosmology/term/cosmic-microwave-background
  term: cosmic microwave background
  pronunciation: KOZ-mik MY-kroh-wayv BAK-grownd
  aliases:
  - CMB
  plain: The oldest light there is to see. It was set free about 380,000 years after the Big Bang and now arrives as microwaves with a temperature of 2.725 K.
  like: The last warmth of an oven that was switched off long ago.
  example: At z = 1,090 the same glow was at about 2,970 K.
  visual:
    kind: value_rows
    params:
      headings:
      - The glow
      - Then
      - Now
      rows:
      - - Temperature
        - "2,973 K"
        - "2.725 K"
      - - Peak
        - "975 nm"
        - "1.06 mm"
      focus: []
    caption: The glow when it set out and as it arrives. Both have changed by a factor of 1,091.
- id: astronomy/galaxies-and-cosmology/term/cosmic-inflation
  term: cosmic inflation
  pronunciation: KOZ-mik in-FLAY-shun
  plain: The idea that the universe grew enormously in a tiny fraction of a second at the start, which would explain why it is so even and so flat.
  like: A wrinkled balloon blown up until any small patch looks flat.
  example: It explains why the CMB has nearly one temperature all over the sky.
  visual:
    kind: note
    params:
      lines:
      - 'Puzzle 1: so even'
      - 'Puzzle 2: so flat'
      - 'Idea: a burst of growth'
    caption: Two puzzles and one idea.
- id: astronomy/galaxies-and-cosmology/term/dark-energy
  term: dark energy
  pronunciation: dark EN-er-jee
  plain: The name for whatever is making the expansion of the universe speed up. What it is, nobody knows.
  like: A slope that slowly turns downhill under a rolling ball.
  example: It is about 68 percent of the energy of the universe today.
  visual:
    kind: fntable
    params:
      in: z
      out: matter's share
      x:
      - "2"
      - "0.30"
      - "0"
      "y":
      - "93%"
      - "50%"
      - "32%"
    caption: Matter's share falls toward today. The rest is dark energy.
- id: astronomy/galaxies-and-cosmology/term/astrobiology
  term: astrobiology
  pronunciation: AS-troh-by-OL-uh-jee
  plain: The study of where life could exist beyond Earth, how it might begin, and what signs of it we could detect.
  like: Looking for a neighbor by checking which houses have water and light.
  example: Sampling the spray of Enceladus for the ingredients of life.
  visual:
    kind: note
    params:
      lines:
      - Liquid water
      - Common elements
      - A source of energy
    caption: The three needs that guide the search.
- id: astronomy/galaxies-and-cosmology/term/habitable-zone
  term: habitable zone
  pronunciation: HAB-ih-tuh-bul zohn
  plain: The range of distances from a star at which a rocky planet with suitable air could keep liquid water on its surface.
  like: The comfortable ring around a campfire.
  example: For the Sun it runs from roughly 0.95 to 1.7 AU.
  visual:
    kind: number_line
    params:
      lo: 0.95
      hi: 1.7
      lo_closed: true
      hi_closed: true
      marks:
      - - 0.72
        - Venus
      - - 1
        - Earth
      - - 1.52
        - Mars
    caption: The Sun's zone in AU.
- id: astronomy/galaxies-and-cosmology/term/extremophile
  term: extremophile
  pronunciation: ek-STREE-muh-fyl
  aliases:
  - extremophiles
  plain: A living thing that thrives where most others would die, such as in near-boiling, very salty or very acid water.
  like: A plant that grows best in a crack in hot pavement.
  example: Microbes that live deep in rock without any sunlight.
  visual:
    kind: note
    params:
      lines:
      - Hot springs
      - Strong acid
      - Strong salt
      - Deep rock
    caption: Places where extremophiles live.
- id: astronomy/galaxies-and-cosmology/term/biosignature
  term: biosignature
  pronunciation: BY-oh-SIG-nuh-cher
  plain: Something we can measure that living things make and that lifeless causes hardly could.
  like: Smoke from a chimney, a hint that somebody is home.
  example: Oxygen together with methane in a planet's air.
  visual:
    kind: value_rows
    params:
      headings:
      - Gas found
      - Hint of life
      rows:
      - - CO₂ alone
        - Weak
      - - O₂ alone
        - Some
      - - O₂ and CH₄
        - Stronger
      focus:
      - 3
    caption: Two gases that destroy each other say more than one alone, if both stay in the air.
- id: astronomy/galaxies-and-cosmology/term/drake-equation
  term: Drake equation
  pronunciation: drayk ih-KWAY-zhun
  plain: Seven factors that multiply to the number of civilizations in the Milky Way whose signals we could pick up. Most of them are guesses.
  like: A guess at how many piano tuners work in a city.
  example: "2 × 1 × 0.4 × 0.1 × 0.05 × 0.2 × 5,000 = 4."
  visual:
    kind: note
    params:
      lines:
      - N = R_{*} f_{p} n_{e} f_{l} f_{i} f_{c} T
    caption: The first two factors are measured, the third is a rough estimate, and the last four are unknown.
- id: astronomy/galaxies-and-cosmology/term/seti
  term: SETI
  pronunciation: SET-ee
  plain: 'The search for extraterrestrial intelligence: looking for radio tones, laser flashes and other signs of technology.'
  like: Turning a radio dial and listening for a voice.
  example: Frank Drake's Project Ozma listened to nearby stars in 1960.
  visual:
    kind: note
    params:
      lines:
      - Narrow radio tones
      - Laser flashes
    caption: Two kinds of signal that are searched for. Natural sources, and our own radio noise, have to be ruled out first.
- id: astronomy/galaxies-and-cosmology/term/fermi-paradox
  term: Fermi paradox
  pronunciation: FAIR-mee PAIR-uh-doks
  plain: The puzzle that the Milky Way is old and full of planets, and yet we see no sign of any other civilization.
  like: An old, large hotel in which you hear nobody.
  example: If the nearest one is 44,000 light-years away, an answer takes 88,000 years.
  visual:
    kind: note
    params:
      lines:
      - Rare?
      - Short-lived?
      - Far apart?
      - Quiet?
    caption: Some possible answers.
```
