---
id: "728970ee-bb0f-5545-ae35-4ed48ec47511"
slug: earth-interior-and-plate-tectonics
title: Earth's interior and plate motion
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/plate-tectonics-and-earth-materials/earth-interior-and-plate-tectonics
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Earth's interior and plate motion

## In plain words

The ground under you is moving, about as fast as your fingernails grow. Earth's cold, stiff outer shell is cracked into large pieces called plates, seven of them very big and many small. The shell is the **lithosphere**: the crust together with the stiff top of the mantle. It rides on the **asthenosphere**, a layer of mantle so hot that it creeps, although it is solid. Picture a sheet of cracked, cold toffee lying on warm, soft toffee. **Plate tectonics** is the account of how the plates move and what they do where they meet. Where two pull apart under the sea, new sea floor forms. Where two push together, one dives or mountains rise. Where two slide past each other, the ground breaks and shakes.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Boundary
  - Motion
  - Sign
  rows:
  - - Divergent
    - apart
    - ridge
  - - Convergent
    - together
    - trench
  - - Transform
    - past
    - fault
  focus: []
caption: Three motions, three kinds of boundary. Where two continents converge, a mountain belt takes the place of the trench.
```

![Values compared in marked rows](./assets/diagrams/earth-interior-and-plate-tectonics-picture-1.svg)

## Why it works

Earth is hot inside and cold outside, and moving plates are the main way the heat gets out. New sea floor is hot and light. As it travels it cools, shrinks and grows denser, until after tens of millions of years its plate is denser than the asthenosphere below. At a trench the edge can then sink, and the weight of the sinking slab drags the rest of the plate behind it. This **slab pull** is the strongest of the driving forces. Plates also slide away from the high ridges, a weaker force called ridge push. It fits that the plates with the longest sinking edges are among the fastest.

## The rule

Plates of stiff lithosphere move over the weak asthenosphere and meet at divergent, convergent and transform boundaries. One plate's average speed away from a ridge, measured straight across the ridge, is v_{one side} = [[d|t]], where d is the distance of a piece of sea floor from the ridge and t is its age. The two plates part at the full spreading rate, the sum of the two sides. If the sides match, v_{full} = 2 · v_{one side}.

## How to do it

1. Name a boundary by its motion: apart is divergent, together is convergent, past each other is transform.
2. If you do not know the motion, read the clues: volcanoes, the depth of the earthquakes, and the shape of the ground.
3. For one plate's speed, divide the distance from the ridge by the age of the sea floor there.
4. For the full spreading rate, add the speeds of the two sides. Double one side only if you know that they match.
5. Change km/Myr to cm/yr by dividing by 10. Myr means a million years.

## Table

```quarry-table
head:
- Layer
- How deep
- Made of
- State
rows:
- - Crust
  - about 7 km thick under the sea, about 40 km on average under land
  - lighter rock
  - solid
- - Lithosphere
  - down to about 100 km, more under old continents
  - the crust and the top of the mantle
  - stiff solid
- - Asthenosphere
  - below the lithosphere, for a few hundred kilometers
  - mantle rock
  - weak solid that creeps
- - Whole mantle
  - from the crust to 2,891 km
  - dense rock rich in magnesium and iron
  - nearly all solid
- - Outer core
  - "2,891 to 5,150 km"
  - mostly iron, with nickel
  - liquid
- - Inner core
  - "5,150 to 6,371 km"
  - mostly iron, with nickel
  - solid
```

## Worked example

```quarry-example
id: geology/plate-tectonics-and-earth-materials/earth-interior-and-plate-tectonics/example
title: Speed from the age of the sea floor
q: Sea floor 207 km east of a ridge is 9 million years old. How fast, on average, has the plate on the east side moved away from the ridge, in cm/yr? If the west side matches it, how fast are the two plates parting?
steps:
- do: 'East side: [[207 km|9 Myr]] = 23 km/Myr.'
  because: That piece of floor was made at the ridge 9 million years ago and has been carried 207 km since.
- do: "23 ÷ 10 = 2.3 cm/yr."
  because: "1 cm/yr is 10 km/Myr."
- do: 'Full rate: 2.3 + 2.3 = 4.6 cm/yr.'
  because: The plates move in opposite directions, so their speeds away from the ridge add.
a: |-
  The east plate moves at 2.3 cm/yr
  The plates part at 4.6 cm/yr
check: In 9 million years at 46 km/Myr a gap of 46 · 9 = 414 km opens, and half of 414 is 207.
```

## The trap

Picturing the mantle as a sea of melted rock. Nearly all of it is solid, and S waves cross it, which they could not do through a liquid. It flows the way ice in a glacier flows, as a solid that creeps, but far more slowly.

## Other ways to see it

```quarry-ways
- label: With waves from earthquakes
  text: A large earthquake sends two kinds of wave through the planet. **P waves** squeeze and stretch the material they cross, like a push passed along a line of railway cars, and they travel through solids and liquids. **S waves** shake it from side to side. A liquid has no stiffness against sideways shaking, so S waves cannot enter it. At a depth of 2,891 km they stop. That is how we know that the outer core is liquid. Deeper than 5,150 km the core is solid again.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Wave speed in km/s by depth
        data:
          values:
          - d: 25
            v: 8.11
            wave: P wave
          - d: 670
            v: 10.75
            wave: P wave
          - d: 1771
            v: 12.54
            wave: P wave
          - d: 2890
            v: 13.72
            wave: P wave
          - d: 2891
            v: 8.06
            wave: P wave
          - d: 4071
            v: 9.58
            wave: P wave
          - d: 5149
            v: 10.36
            wave: P wave
          - d: 5150
            v: 11.03
            wave: P wave
          - d: 6371
            v: 11.26
            wave: P wave
          - d: 25
            v: 4.49
            wave: S wave
          - d: 670
            v: 5.95
            wave: S wave
          - d: 1771
            v: 6.83
            wave: S wave
          - d: 2890
            v: 7.26
            wave: S wave
          - d: 2891
            v: 0
            wave: S wave
          - d: 5149
            v: 0
            wave: S wave
          - d: 5150
            v: 3.5
            wave: S wave
          - d: 6371
            v: 3.67
            wave: S wave
        mark: line
        encoding:
          x:
            field: d
            type: quantitative
            title: Depth (km)
          "y":
            field: v
            type: quantitative
            title: Speed (km/s)
            scale:
              domain:
              - 0
              - 16
          color:
            field: wave
            type: nominal
          strokeDash:
            field: wave
            type: nominal
            scale:
              domain:
              - P wave
              - S wave
              range:
              - - 1
                - 0
              - - 5
                - 3
    caption: The upper, solid line is the P wave and the lower, dashed line is the S wave. The S wave drops to zero at 2,891 km, where the liquid outer core begins. From 5,150 km down the inner core is solid, and P waves that enter it set off new S waves there.
- label: As a scan of the mantle
  text: A hospital scanner sends rays through a body from many sides and combines them into a picture. **Seismic tomography** does this with earthquake waves. It compares the arrival times of a very large number of waves that crossed the mantle in all directions. Waves that pass through stiffer rock, stiffer most often because it is colder, arrive early. Waves that pass through softer rock, most often hotter, arrive late. The pictures show cold slabs of old sea floor sinking beneath the deep trenches at the ocean's edge, some of them far down into the mantle.
- label: As two moving belts
  text: 'Down the middle of an ocean such as the Atlantic runs a chain of undersea mountains, a mid-ocean ridge. Under it hot mantle rises, melts in part and freezes as new sea floor. The new strip splits, and each part rides away on its own plate. That is **seafloor spreading**. As the lava cools, tiny magnetic grains in it take on the direction of Earth''s magnetic field and keep it, and the field has reversed many times. So the floor carries magnetic stripes, and those on one side of the ridge mirror those on the other. Where a ridge has spread steadily for a few million years, the distance straight out from it grows in a straight line with age: d = v · t. In the table every 2 million years add the same 50 km, which is what a straight line means.'
  visual:
    kind: fntable
    params:
      in: Age (Myr)
      out: Distance (km)
      x:
      - 0
      - 2
      - 4
      - 6
      - 8
      "y":
      - 0
      - 50
      - 100
      - 150
      - 200
      eval:
      - 2
    caption: A ridge that adds 2.5 cm a year on this side, which is 25 km in a million years. Sea floor of age 0 is at the ridge.
```

## Ways to say and write it

```quarry-forms
words: speed is distance from the ridge divided by the age of the sea floor
sentence: Sea floor that is 9 million years old and 207 km from its ridge has moved at 23 km for every million years.
math:
- v_{one side} = [[d|t]]
- v_{full} = v_{left} + v_{right}
- "1 cm/yr = 10 km/Myr"
analogy: 'A dot of paint on a moving belt: its distance from the start and the time since you painted it give the belt''s speed.'
```

## Strategy

```quarry-strategy
title: Naming a boundary from clues
steps:
- Look for volcanoes, and what kind.
- Look at how deep the earthquakes go.
- 'Look at the shape: ridge, trench, mountain belt or straight fault.'
flow:
- ask: Do the earthquakes get deeper in one direction, below 100 km?
  "yes": Convergent, a subduction zone. The plate that sinks goes down in the direction in which they deepen.
  "no": Go on.
- ask: Is there a ridge or rift with basalt lava?
  "yes": Divergent.
  "no": Go on.
- ask: Is there a wide belt of high mountains with a continent on both sides and no trench?
  "yes": Convergent, two continents in collision.
  "no": If two plates slide past each other along a long fault, it is a transform. A fault inside one plate is no plate boundary.
```

## Going further

```quarry-parts
- title: 'Divergent: plates move apart'
  plain: At a **divergent boundary** two plates separate. Under the sea this makes a mid-ocean ridge. On land it stretches the crust into a rift valley.
  facts:
  - 'Builds: new sea floor of basalt, a dark lava rock.'
  - 'Earthquakes: shallow. Volcanoes: many, mostly with runny lava.'
  - 'Examples: the Mid-Atlantic Ridge; the East African Rift.'
- title: 'Convergent: plates move together'
  plain: At a **convergent boundary** two plates push together. Where the edge of one plate is sea floor and the edge of the other is a continent, the sea floor is the denser, and it bends down into the mantle. Where both edges are sea floor, the older and colder one usually goes down. The place is a **subduction zone**, and a deep trench marks it. As the slab sinks, water is driven out of it, and that makes the hot mantle above melt. A line of volcanoes usually grows where the slab is about 100 km down. Where both edges are continents, neither sinks far. The crust crumples and thickens into mountains.
  facts:
  - 'Earthquakes: shallow at the trench and deeper along the sinking slab, down to about 700 km.'
  - 'Ocean under continent: the Nazca Plate goes under South America, and the Andes rise.'
  - 'Ocean under ocean: a curved chain of volcanic islands, such as the Marianas.'
  - 'Continent against continent: India pushes into Asia, and the Himalaya rise.'
  visual:
    kind: mermaid
    params:
      title: Why a slab feeds volcanoes
      source: |-
        flowchart TD
          A[Sea floor sinks] --> B[Slab loses water]
          B --> C[Mantle melts]
          C --> D[Volcanoes above]
    caption: Water from the sinking slab, far more than heat from it, starts the melting.
- title: 'Transform: plates slide past'
  plain: At a **transform boundary** two plates slide past each other. Crust is neither made nor destroyed.
  facts:
  - 'Earthquakes: shallow, and some of them large. Volcanoes: as a rule none.'
  - Most transform faults are short breaks that cut across a mid-ocean ridge.
  - 'Example on land: the San Andreas Fault in California.'
- title: 'Hot spots: volcanoes inside a plate'
  plain: Some volcanoes stand far from any boundary, above a **hot spot**, a place where unusually hot mantle rises. The hot spot stays nearly in place while the plate moves over it. Each volcano is carried away in turn and goes quiet, and a new one grows behind it. Hawaii is the young end of such a chain.
  facts:
  - The islands get older in the direction in which the plate moves.
  - The length of the track from the hot spot to an island, divided by the island's age, gives the plate's average speed over the hot spot since the island formed.
```

## Common mistakes

```quarry-counter
- wrong: The lithosphere is another name for the crust.
  why: The crust is marked off by what it is made of. The lithosphere is marked off by how stiff it is, and it takes in the cold, stiff top of the mantle as well.
  right: Crust plus stiff top of the mantle is the lithosphere, and the plates are pieces of it.
- wrong: The inner core is solid, so it must be cooler than the liquid outer core.
  why: It is at least as hot. The pressure at the center is so great that iron stays solid at that heat.
  right: The inner core is solid because of pressure, in spite of the heat.
- wrong: A chain of volcanic islands always marks a plate boundary.
  why: A hot spot can feed volcanoes thousands of kilometers from any boundary.
  right: Check the ages. Islands that get steadily older in one direction point to a plate moving over a hot spot.
```

## Tips

- 1 cm/yr is 10 km/Myr. Remember it once and every speed in this unit follows.
- Old sea floor is cold, dense and deep. New sea floor is hot, light and high.
- Before you double a rate, ask whether it belongs to one side or to both.

## Reminders

```quarry-remind
- skill: 'Rates: cm/yr and km/Myr'
  text: 'Multiply cm/yr by 10 to get km/Myr: 3 cm/yr is 30 km/Myr.'
- skill: Earth's origin and geobiology
  text: Early in its history Earth sorted itself by density into a metal core, a rocky mantle and a thin crust.
```

## Practice ladder

```quarry-ladder
- id: geology/plate-tectonics-and-earth-materials/earth-interior-and-plate-tectonics/ladder/rung-1-how-wide-is-the-ocean
  title: 'Rung 1: how wide is the ocean?'
  q: Two continents that once touched have parted at a steady full rate of 2.5 cm/yr. How wide is the ocean between them after 120 million years?
  steps:
  - do: "2.5 cm/yr = 25 km/Myr."
    because: Multiply cm/yr by 10.
  - do: "25 · 120 = 3,000 km."
    because: Distance is speed times time, and the full rate already counts both sides.
  a: "3,000 km"
  check: "3,000 km ÷ 120 Myr = 25 km/Myr = 2.5 cm/yr."
- id: geology/plate-tectonics-and-earth-materials/earth-interior-and-plate-tectonics/ladder/rung-2-how-long-did-it-take
  title: 'Rung 2: how long did it take?'
  q: An ocean basin is 5,000 km wide and opened at a steady full rate of 4 cm/yr. How long did it take to open?
  steps:
  - do: "4 cm/yr = 40 km/Myr."
    because: The width is in kilometers, so put the speed in kilometers too.
  - do: "5,000 ÷ 40 = 125 Myr."
    because: Time is distance divided by speed.
  a: "125 million years"
  check: "40 km/Myr for 125 Myr is 5,000 km."
- id: geology/plate-tectonics-and-earth-materials/earth-interior-and-plate-tectonics/ladder/rung-3-sides-that-do-not-match
  title: 'Rung 3: sides that do not match'
  q: The same magnetic stripe, 5 million years old, lies 120 km west of a ridge and 150 km east of it. Find the full spreading rate.
  steps:
  - do: 'West: 120 ÷ 5 = 24 km/Myr. East: 150 ÷ 5 = 30 km/Myr.'
    because: Each side has its own speed.
  - do: "24 + 30 = 54 km/Myr = 5.4 cm/yr."
    because: The full rate is the sum. Doubling one side would give 4.8 or 6.0, both wrong.
  a: "5.4 cm/yr"
  check: The two stripes are 120 + 150 = 270 km apart, and 270 ÷ 5 = 54 km/Myr.
- id: geology/plate-tectonics-and-earth-materials/earth-interior-and-plate-tectonics/ladder/rung-4-read-the-clues
  title: 'Rung 4: read the clues'
  q: South of a chain of volcanic islands the sea floor drops into a trench 8 km deep. Earthquakes are shallow at the trench and get deeper toward the north, down to 400 km. Name the boundary and say which plate sinks.
  steps:
  - do: The trench, the deepening earthquakes and the line of volcanoes mean a subduction zone, a convergent boundary.
    because: Only a sinking slab takes rock that is cold enough for earthquakes so far below 100 km.
  - do: The slab is deeper toward the north, so the plate on the south side sinks northward.
    because: The earthquakes happen in and along the slab, so they trace it down.
  a: A subduction zone. The southern plate sinks under the plate that carries the islands.
  check: 'Try the other plate: if the northern one sank, the earthquakes would deepen toward the south, and they do not. The islands stand north of the trench, over the sinking slab, where volcanoes belong.'
```

## Flash cards

```quarry-flash
- id: geology/plate-tectonics-and-earth-materials/earth-interior-and-plate-tectonics/flash/plate-tectonics
  q: plate tectonics
  a: the account of how the plates move and what they do where they meet
- id: geology/plate-tectonics-and-earth-materials/earth-interior-and-plate-tectonics/flash/what-shows-that-the-outer-core
  q: What shows that the outer core is liquid?
  a: S waves stop at its edge, 2,891 km down, because a liquid has no stiffness against sideways shaking.
- id: geology/plate-tectonics-and-earth-materials/earth-interior-and-plate-tectonics/flash/seismic-tomography
  q: seismic tomography
  a: 'A picture of the mantle made from the arrival times of very many earthquake waves: early through colder rock, late through hotter rock.'
- id: geology/plate-tectonics-and-earth-materials/earth-interior-and-plate-tectonics/flash/name-the-three-kinds-of-plate
  q: Name the three kinds of plate boundary and the motion at each.
  a: Divergent, apart. Convergent, together. Transform, past each other.
- id: geology/plate-tectonics-and-earth-materials/earth-interior-and-plate-tectonics/flash/slab-pull
  q: slab pull
  a: the weight of the sinking slab drags the rest of the plate behind it
- id: geology/plate-tectonics-and-earth-materials/earth-interior-and-plate-tectonics/flash/hot-spot
  q: hot spot
  a: A place where unusually hot mantle rises. It stays nearly in place while the plate moves over it.
```
