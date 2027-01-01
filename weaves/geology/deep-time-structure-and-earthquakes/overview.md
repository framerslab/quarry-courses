---
id: e233ab07-20c6-5848-9523-829833407fbf
slug: overview
title: Deep time, structure, and quakes
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/deep-time-structure-and-earthquakes
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - relative-dating-and-stratigraphy
  - index-fossils-and-the-geologic-time-scale
  - radiometric-dating-and-deep-time
  - stress-strain-folds-and-faults
  - strike-dip-and-the-depth-of-a-layer
  - earthquake-seismology-and-magnitude
  - locating-an-earthquake-from-p-and-s-waves
  - contour-lines-and-topographic-maps
  - geologic-maps-and-geohazard-mitigation
---

# Deep time, structure, and quakes

## The story

Rock keeps a record, and this unit reads it. First you put layers, breaks and gaps in order without a single date, match layers across the world by their fossils, and then add dates from radioactive crystals. Next you name folds and faults, work out from them how the crust was pushed or pulled, and find how deep a tilted layer lies. Then come earthquakes: why they happen, how their size is stated, and how three stations find where one began. The unit ends with maps: contour lines, the rock under the soil, and the places where the ground can do harm.

## In picture-book words

```quarry-eli5
text: |-
  Think of a wall in an old house. Under the paint is wallpaper, and under the wallpaper is older paint. The bottom coat went on first. A crack that runs through every coat came last. And if somebody penciled a date on one coat before the next coat hid it, you know that everything under the date is older and everything over it is younger.

  The Earth's crust is like that wall. Layers settle one on another, cracks cut through them, and a few crystals carry a date of their own. Geologists work out the order first and the dates second.

  The cracks matter for another reason. Each was made by a push or a pull, and some of them move to this day. When one slips with a jerk, the ground shakes. Knowing which rock lies where, how it is tilted and where it is broken helps people choose where to build and how to warn one another.
visual:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        A[Order of layers] --> B[Dates]
        B --> C[Folds and faults]
        C --> D[Earthquakes]
        D --> E[Maps and safety]
  caption: 'The path of the unit: from the order of layers to maps that keep people safe.'
```

## The plan

```quarry-plan
know:
- Lower is older in layers that are the right way up; a cut is younger than what it cuts; a fragment is older than what holds it.
- One half-life leaves [[1|2]] of the parents, two leave [[1|4]], three leave [[1|8]].
- 'Hanging wall down: normal fault, a pull. Hanging wall up: reverse or thrust fault, a squeeze. Sideways: strike-slip fault, a drag.'
- P-waves come first and cross liquids; S-waves come second and do not.
- 'One step of magnitude: about 32 times the energy. On Richter''s scale it also means waves 10 times as tall at the same distance.'
rebuild:
- The age formula. Rebuild it from N_{0} = P + D and the question how many halvings lead from P + D down to P.
- The distance for each second of S-P time. Rebuild it from the time each wave takes for one kilometer.
- Depth and thickness of a tilted layer. Rebuild them by drawing the right triangle with the dip in it.
sheet:
- N(t) = N_{0} · ([[1|2]])^{t/T}; t = T · log(1 + [[D|P]]) ÷ log 2.
- Depth z = d · tan θ; thickness = w · sin θ.
- d = Δt ÷ ([[1|v_{S}]] − [[1|v_{P}]]); at 6.0 and 3.6 km/s, 9 km for each second.
- M_{w} = [[2|3]](log M_{0} − 9.1), with M_{0} = stiffness × area × slip; energy ratio 10^{1.5ΔM}.
- Gradient = [[climb|level distance]]; tsunami speed v = √{g · h}.
- Paleozoic 538.8, Mesozoic 251.9, Cenozoic 66.0 million years ago.
devices:
- Hang a lamp on the hanging wall; put your feet on the footwall.
- 'Anticline: A-shaped, ancient in the middle.'
- Strike is the waterline; dip is the way the water runs.
- 'P: push, primary, first. S: side to side, secondary, solids only.'
- Contour V's point up the valley.
```

## Refreshers

```quarry-refresh
id: geology/deep-time-structure-and-earthquakes/refresh/half-life-fractions-and-exponents
title: Halving again and again
plain: Halve a number, halve the result, and go on. After n halvings you have multiplied by [[1|2]] n times, which is written ([[1|2]])^{n}. So 1 halving leaves [[1|2]], 2 leave [[1|4]], 3 leave [[1|8]], and 4 leave [[1|16]]. The bottom number doubles each time.
why: Each halving takes half of what is there now, not half of the start. That is why the pieces get smaller and smaller and never run out.
steps:
- 'The problem: start with 240 and halve it 4 times.'
- 'Write the share that is left: ([[1|2]])^{4} = [[1|16]], because 2 · 2 · 2 · 2 = 16.'
- 'Multiply: 240 · [[1|16]] = 15.'
- 'Check by hand: 240, 120, 60, 30, 15.'
tryit:
- id: geology/deep-time-structure-and-earthquakes/refresh/half-life-fractions-and-exponents/try/96-halved-5-times
  q: Start with 96 and halve it 5 times. What is left?
  a: "3, because ([[1|2]])^{5} = [[1|32]] and 96 ÷ 32 = 3."
- id: geology/deep-time-structure-and-earthquakes/refresh/half-life-fractions-and-exponents/try/how-many-halvings-leave-1-64
  q: How many halvings leave [[1|64]] of the start?
  a: "6, because 2 · 2 · 2 · 2 · 2 · 2 = 64, six factors of 2."
counter:
- wrong: Two halvings leave nothing, since two halves make a whole.
  why: The second halving takes half of the half that was left, not another half of the start.
  right: Two halvings leave [[1|2]] · [[1|2]] = [[1|4]].
tips:
- 'Count the halvings on your fingers: 2, 4, 8, 16, 32 are the bottom numbers.'
visual:
  kind: fntable
  params:
    in: Halvings
    out: What is left
    x:
    - 0
    - 1
    - 2
    - 3
    - 4
    "y":
    - 240
    - 120
    - 60
    - 30
    - 15
    eval:
    - 4
  caption: "240 halved four times leaves 15."
```

```quarry-refresh
id: geology/deep-time-structure-and-earthquakes/refresh/powers-of-ten-and-base-10-logs
title: Powers of ten and logarithms
plain: 'The logarithm of a number, written log, asks one question: to what power must 10 be raised to give this number? log 100 = 2, because 10² = 100. log 1,000 = 3, because 10³ = 1,000. For numbers in between, a calculator gives a decimal: log 50 ≈ 1.699, because 10^{1.699} is about 50. Adding 1 to a logarithm means multiplying the number by 10.'
why: Logarithms turn repeated multiplying into counting. That also answers questions with other bases. How many times must you double 1 to reach 5? The answer is log 5 ÷ log 2, because each doubling adds the same amount, log 2, to the logarithm.
steps:
- 'The problem: solve 2^{n} = 5.'
- 'Take the logarithm of both sides: n · log 2 = log 5, because n doublings add log 2 to the logarithm n times.'
- 'Divide: n = log 5 ÷ log 2 ≈ 0.6990 ÷ 0.3010 ≈ 2.32.'
- 'Check: 2^{2.32} ≈ 4.99, which is 5 within rounding.'
tryit:
- id: geology/deep-time-structure-and-earthquakes/refresh/powers-of-ten-and-base-10-logs/try/log-100000
  q: What is log 100,000?
  a: "5, because 10^{5} = 100,000."
- id: geology/deep-time-structure-and-earthquakes/refresh/powers-of-ten-and-base-10-logs/try/solve-2-n-10
  q: Solve 2^{n} = 10.
  a: 'n = log 10 ÷ log 2 ≈ 1 ÷ 0.3010 ≈ 3.32. Check: 2^{3.32} ≈ 9.99.'
counter:
- wrong: log 5 ÷ log 2 is log 2.5, since 5 ÷ 2 = 2.5.
  why: Dividing two logarithms is not the logarithm of the quotient. log 2.5 is log 5 − log 2 ≈ 0.398.
  right: log 5 ÷ log 2 ≈ 2.32. Find each logarithm first, then divide.
tips:
- A number between 10 and 100 has a logarithm between 1 and 2. Use that to catch slips of the keys.
visual:
  kind: fntable
  params:
    in: Number
    out: Its log
    x:
    - 1
    - 10
    - 100
    - 1000
    - 10000
    "y":
    - 0
    - 1
    - 2
    - 3
    - 4
    eval:
    - 1000
  caption: Each step of 1 in the bottom row is a factor of 10 in the top row.
```

```quarry-refresh
id: geology/deep-time-structure-and-earthquakes/refresh/tangent-and-sine-in-a-right-triangle
title: Tangent and sine in a right triangle
plain: 'A right triangle has one square corner. Pick one of the other corners and call its angle θ (the Greek letter theta). The side across from it is the opposite side. The side that runs from it to the square corner is the adjacent side. The longest side is the hypotenuse. Then tan θ = [[opposite|adjacent]] and sin θ = [[opposite|hypotenuse]]. A calculator gives both for any angle between 0° and 90°. The key marked tan^{−1}, the inverse tangent, works the other way around: it takes a tangent and gives the angle, so tan^{−1} 1 = 45°.'
why: All right triangles with the same θ have the same shape. A bigger one has all its sides longer by the same factor, so the ratios stay the same. That is why one number, tan θ, serves for a paper triangle and for a hillside.
steps:
- 'The problem: a ramp rises at 10° over a level distance of 50 m. How high does it get?'
- The height is opposite the 10°, and the 50 m are adjacent to it, so use the tangent.
- Height = 50 · tan 10° ≈ 50 · 0.1763 ≈ 8.8 m.
- 'Check: 8.8 ÷ 50 = 0.176, and tan 10° ≈ 0.176.'
tryit:
- id: geology/deep-time-structure-and-earthquakes/refresh/tangent-and-sine-in-a-right-triangle/try/a-45-slope
  q: A slope drops at 45° over a level distance of 70 m. How far down is its end?
  a: "70 m, because tan 45° = 1."
- id: geology/deep-time-structure-and-earthquakes/refresh/tangent-and-sine-in-a-right-triangle/try/a-ladder-at-30
  q: A plank 12 m long leans at 30° to the ground. How high is its upper end?
  a: "6 m, because the plank is the hypotenuse and 12 · sin 30° = 12 · 0.5 = 6."
counter:
- wrong: The plank of 12 m at 30° reaches 12 · tan 30° = 6.9 m.
  why: The tangent needs the adjacent side, the one along the ground. The plank is the hypotenuse.
  right: 'Use the sine: 12 · sin 30° = 6 m.'
tips:
- Set the calculator to degrees. If tan 45° does not come out as 1, it is in another unit.
visual:
  kind: triangle
  params:
    hi:
    - opp
    - adj
    labels:
      opp: "8.8 m"
      adj: "50 m"
      hyp: ramp
  caption: 'The ramp, not to scale: θ = 10° at the left, 50 m along the ground and 8.8 m up.'
```

## Vocabulary

```quarry-vocab
- id: geology/deep-time-structure-and-earthquakes/term/strata
  term: strata
  pronunciation: STRAY-tuh
  plain: Layers of rock that were laid down one on another. One of them is a stratum.
  like: Coats of paint on an old door.
  example: 'Sandstone on shale on limestone: three strata.'
  visual:
    kind: note
    params:
      lines:
      - 'sandstone: youngest'
      - shale
      - 'limestone: oldest'
    caption: Three strata, the right way up.
- id: geology/deep-time-structure-and-earthquakes/term/superposition
  term: superposition
  pronunciation: soo-per-puh-ZISH-un
  plain: The rule that, in layers nobody has turned over, each layer is younger than the one under it.
  like: The top newspaper on the pile is today's.
  example: Shale lying on limestone is the younger of the two.
  visual:
    kind: note
    params:
      lines:
      - 'up: younger'
      - 'down: older'
    caption: True only while the stack is the right way up.
- id: geology/deep-time-structure-and-earthquakes/term/dike
  term: dike
  pronunciation: dyk
  plain: A sheet of once-molten rock that cuts across the layers around it.
  like: Glue that ran into a crack and set.
  example: A dike of basalt cutting shale is younger than the shale.
  visual:
    kind: note
    params:
      lines:
      - 'dike: cuts across layers'
      - 'sill: lies between layers'
    caption: Two kinds of sheet, told apart by how they meet the layers.
- id: geology/deep-time-structure-and-earthquakes/term/unconformity
  term: unconformity
  pronunciation: un-kun-FOR-mih-tee
  plain: A buried surface where rock was worn away or none was laid down, with younger layers on top. It marks a gap in the record.
  like: Pages torn out of the middle of a diary.
  example: Level gravel on the worn edges of tilted shale.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - "1 Old layers"
        - tilted
      - - "2 Erosion"
        - worn flat
      - - "3 New layers"
        - on top
    caption: How an angular unconformity comes about.
- id: geology/deep-time-structure-and-earthquakes/term/index-fossil
  term: index fossil
  pronunciation: IN-deks FOS-ul
  plain: The fossil of a species that was widespread, common and short-lived, so that it pins the layer holding it to a short stretch of time.
  like: A coin struck for two years and spent all over the country.
  example: A sea shell found on every continent that lasted 3 million years.
  visual:
    kind: value_rows
    params:
      headings:
      - Species
      - Time
      - Where
      rows:
      - - good
        - short
        - wide
      - - poor
        - long
        - wide
      - - poor
        - short
        - one lake
      focus:
      - 1
    caption: 'A good index fossil needs both: a short time and a wide area.'
- id: geology/deep-time-structure-and-earthquakes/term/geologic-time-scale
  term: geologic time scale
  pronunciation: jee-uh-LOJ-ik TYM skayl
  plain: The calendar of Earth's past, built by matching layers all over the world, and divided into eons, eras and periods.
  like: A calendar whose months have different lengths.
  example: The Jurassic is a period of the Mesozoic Era.
  visual:
    kind: value_rows
    params:
      headings:
      - Era
      - Began
      rows:
      - - Paleozoic
        - "538.8"
      - - Mesozoic
        - "251.9"
      - - Cenozoic
        - "66.0"
      focus: []
    caption: The three latest eras and when each began, in million years ago.
- id: geology/deep-time-structure-and-earthquakes/term/parent
  term: parent
  pronunciation: PAIR-unt
  plain: An atom of a radioactive kind before it decays.
  like: A kernel of corn that has not popped yet.
  example: Uranium-235 is the parent of lead-207, which it reaches in a chain of steps.
  visual:
    kind: note
    params:
      lines:
      - parent → daughter
      - uranium-235 → lead-207
    caption: What the atom is before the change, on the left.
- id: geology/deep-time-structure-and-earthquakes/term/daughter
  term: daughter
  pronunciation: DAW-ter
  plain: The atom that a radioactive parent turns into when it decays.
  like: The popped corn.
  example: Lead-207 is the final daughter of uranium-235.
  visual:
    kind: note
    params:
      lines:
      - parents left + daughters
      - = parents at the start
    caption: True in a closed crystal that began with no daughter, if each lost parent leaves one daughter.
- id: geology/deep-time-structure-and-earthquakes/term/half-life
  term: half-life
  pronunciation: HAF-lyf
  plain: The time in which half of a large number of atoms of a radioactive kind change into another kind. It stays the same however many are left.
  like: A cup of which you drink half of what is left every hour.
  example: Uranium-235 has a half-life of 704 million years.
  visual:
    kind: fntable
    params:
      in: Half-lives
      out: Parents left (%)
      x:
      - 0
      - 1
      - 2
      - 3
      "y":
      - 100
      - 50
      - 25
      - 12.5
      eval:
      - 1
    caption: Each half-life halves what is left.
- id: geology/deep-time-structure-and-earthquakes/term/stress
  term: stress
  pronunciation: stres
  plain: 'Force spread over an area: how hard each patch of rock is pulled, squeezed or dragged sideways.'
  like: Your weight on one heel, or on a whole snowshoe.
  example: Tension, compression and shear are three kinds of stress.
  visual:
    kind: note
    params:
      lines:
      - 'tension: a pull'
      - 'compression: a squeeze'
      - 'shear: a sideways drag'
    caption: Three kinds of stress.
- id: geology/deep-time-structure-and-earthquakes/term/strain
  term: strain
  pronunciation: strayn
  plain: The change of shape or size that stress causes in a rock.
  like: The stretch of a rubber band, not the pull on it.
  example: A layer 100 m long squeezed to 90 m is shortened by 10%. That is the size of its strain.
  visual:
    kind: note
    params:
      lines:
      - 'before: 100 m'
      - 'after: 90 m'
      - 'size of the strain: 10 ÷ 100 = 10%'
    caption: Strain compares the change with the size at the start.
- id: geology/deep-time-structure-and-earthquakes/term/fault
  term: fault
  pronunciation: fawlt
  plain: A break in rock along which the two sides have moved past each other.
  like: A cracked plate whose halves no longer line up.
  example: An ash layer that stops at a break and goes on 25 m lower.
  visual:
    kind: value_rows
    params:
      headings:
      - Fault
      - Stress
      rows:
      - - Normal
        - pull
      - - Reverse
        - squeeze
      - - Strike-slip
        - drag
      focus: []
    caption: Three kinds of fault, each with its stress.
- id: geology/deep-time-structure-and-earthquakes/term/hanging-wall
  term: hanging wall
  pronunciation: HANG-ing wawl
  plain: The block of rock that lies over a sloping fault. The block under the fault is the footwall.
  like: The roof of a tunnel dug along the fault.
  example: On a fault sloping down to the east, the hanging wall is on the east.
  visual:
    kind: note
    params:
      lines:
      - 'over the fault: hanging wall'
      - 'under the fault: footwall'
    caption: Which block is which depends on the slope, not on what moved.
- id: geology/deep-time-structure-and-earthquakes/term/thrust-fault
  term: thrust fault
  pronunciation: THRUST fawlt
  plain: A reverse fault with a gentle slope, on which the hanging wall has moved up and over the footwall. By the convention used here the slope is 45° or less.
  like: One playing card pushed up over the next.
  example: Limestone 500 million years old lying on shale 440 million years old.
  visual:
    kind: angle
    params:
      deg: 30
      hi: term
      label: "30°"
    caption: A reverse fault that slopes at 30° is a thrust fault.
- id: geology/deep-time-structure-and-earthquakes/term/anticline
  term: anticline
  pronunciation: AN-tih-klyn
  plain: 'A fold with its oldest layer in the core. An upright one has the shape of an arch: its layers slope away from the middle, and worn flat it shows its oldest layer there.'
  like: A rug pushed up into a ridge.
  example: Bands aged 380, 400, 430, 400 and 380 million years.
  visual:
    kind: note
    params:
      lines:
      - young, old, oldest, old, young
      - slopes point outward
    caption: Walking across a worn anticline.
- id: geology/deep-time-structure-and-earthquakes/term/syncline
  term: syncline
  pronunciation: SIN-klyn
  plain: 'A fold with its youngest layer in the core. An upright one has the shape of a trough: its layers slope toward the middle, and worn flat it shows its youngest layer there.'
  like: A hammock seen from the end.
  example: Bands aged 430, 400, 380, 400 and 430 million years.
  visual:
    kind: note
    params:
      lines:
      - old, young, youngest, young, old
      - slopes point inward
    caption: Walking across a worn syncline.
- id: geology/deep-time-structure-and-earthquakes/term/strike-and-dip
  term: strike and dip
  pronunciation: stryk and dip
  plain: 'Two angles that fix a tilted layer: strike is the compass direction of its level line, and dip is how far its steepest way down lies below level.'
  like: The ridge of a roof, and the slope the rain runs down.
  example: Strike north, dip 25° to the east.
  visual:
    kind: angle
    params:
      deg: -25
      hi: term
      label: "25°"
    caption: 'Seen along the strike: the level line, and the layer dipping 25° below it.'
- id: geology/deep-time-structure-and-earthquakes/term/epicenter
  term: epicenter
  pronunciation: EP-ih-sen-ter
  plain: The point on the ground straight above the focus, the place underground where the slip of an earthquake begins.
  like: The spot on a floor right above a lamp in the cellar.
  example: A focus 36 km down has its epicenter 36 km above it.
  visual:
    kind: note
    params:
      lines:
      - 'epicenter: on the ground'
      - straight below it
      - 'focus: where slip begins'
    caption: The epicenter is on the map, and the focus is under it.
- id: geology/deep-time-structure-and-earthquakes/term/p-wave
  term: P-wave
  pronunciation: PEE wayv
  plain: The fastest seismic wave. It pushes and pulls the ground along the way it travels, and it passes through solids and liquids.
  like: A shove passed down a line of people.
  example: At 6.0 km/s it covers 90 km in 15 s.
  visual:
    kind: note
    params:
      lines:
      - 'P: push and pull'
      - about 6 km/s near the surface
      - solids and liquids
    caption: 'P for primary: it arrives first.'
- id: geology/deep-time-structure-and-earthquakes/term/s-wave
  term: S-wave
  pronunciation: ES wayv
  plain: The slower of the two waves that cross the inside of the Earth. In the record of a nearby earthquake it comes second. It shakes the ground at a right angle to the way it travels, and it passes through solids only.
  like: A wave sent along a flicked rope.
  example: At 3.6 km/s it covers 90 km in 25 s.
  visual:
    kind: note
    params:
      lines:
      - 'S: side to side'
      - about 3.6 km/s near the surface
      - solids only
    caption: 'S for secondary: it arrives second.'
- id: geology/deep-time-structure-and-earthquakes/term/s-p-time
  term: S-P time
  pronunciation: ES PEE tym
  plain: The number of seconds between the arrival of the P-wave and the arrival of the S-wave at one station. It gives the distance to the focus.
  like: The seconds between the lightning and the thunder.
  example: At 6.0 and 3.6 km/s, 17 s means 153 km.
  visual:
    kind: fntable
    params:
      in: S-P time (s)
      out: Distance (km)
      x:
      - 1
      - 5
      - 10
      - 17
      "y":
      - 9
      - 45
      - 90
      - 153
      eval:
      - 17
    caption: Each second stands for 9 km at these speeds.
- id: geology/deep-time-structure-and-earthquakes/term/moment-magnitude
  term: moment magnitude
  pronunciation: MOH-ment MAG-nih-tood
  plain: The size of an earthquake at its source, worked out from the stiffness of the rock, the area that slipped and how far it slipped.
  like: The wattage of a lamp, which does not depend on where you sit.
  example: The 2011 earthquake off Tohoku, Japan, had a moment magnitude of 9.1.
  visual:
    kind: note
    params:
      lines:
      - M_{0} = stiffness × area × slip
      - M_{w} = [[2|3]](log M_{0} − 9.1)
    caption: First the moment in newton meters, then its logarithm.
- id: geology/deep-time-structure-and-earthquakes/term/intensity
  term: intensity
  pronunciation: in-TEN-sih-tee
  plain: How strongly an earthquake shook one place, judged by what people felt and what was damaged, written in Roman numerals.
  like: How bright a lamp makes your page.
  example: One earthquake gave a town on rock VI and a town on wet mud VIII.
  visual:
    kind: value_rows
    params:
      headings:
      - Question
      - Answer
      rows:
      - - How big?
        - magnitude
      - - How hard?
        - intensity
      focus:
      - 2
    caption: One moment magnitude for the earthquake, one intensity for each place.
- id: geology/deep-time-structure-and-earthquakes/term/contour-line
  term: contour line
  pronunciation: KON-toor lyn
  plain: A line on a map that joins points of the same height.
  like: The shoreline of a lake at one water level.
  example: Walk along the 340 m line and you neither climb nor drop.
  visual:
    kind: note
    params:
      lines:
      - 'lines close: steep'
      - 'lines far apart: gentle'
      - 'V at a stream: upstream'
    caption: Three things that contour lines tell you.
- id: geology/deep-time-structure-and-earthquakes/term/topographic-map
  term: topographic map
  pronunciation: top-uh-GRAF-ik map
  plain: A map that shows the shape of the land with contour lines.
  like: A hill sliced into level sheets and seen from above.
  example: A hiking map with lines at every 10 m of height.
  visual:
    kind: value_rows
    params:
      headings:
      - Map
      - Shows
      rows:
      - - Topographic
        - height
      - - Geologic
        - rock
      focus:
      - 1
    caption: 'Two maps of one place: its shape, and the rock under the soil.'
- id: geology/deep-time-structure-and-earthquakes/term/liquefaction
  term: liquefaction
  pronunciation: lik-wih-FAK-shun
  plain: What happens when loose, water-soaked ground is shaken so hard that it loses its strength for a while and acts like a liquid.
  like: Wet sand at the beach when you wiggle your feet in it.
  example: A building on filled-in bay land tilts in an earthquake.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Wet sand
        - holds a house
      - - Strong shaking
        - grains let go
      - - For a while
        - acts as liquid
    caption: 'In an earthquake it takes three things: loose grains, water and strong shaking.'
- id: geology/deep-time-structure-and-earthquakes/term/lahar
  term: lahar
  pronunciation: LAH-har
  plain: A flood of mud and volcanic rock that runs down the valleys of a volcano, often started by melted ice or heavy rain.
  like: Wet concrete pouring down a riverbed.
  example: A town on a valley floor 25 km from a volcano can lie in its path.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Eruption
        - melts ice
      - - Water
        - picks up ash
      - - Lahar
        - fills the valley
    caption: Water, loose volcanic rock and a valley to run down.
```
