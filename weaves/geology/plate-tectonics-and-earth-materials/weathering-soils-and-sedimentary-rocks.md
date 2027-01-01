---
id: "43304d19-ff9d-501a-809c-f54b955e2e10"
slug: weathering-soils-and-sedimentary-rocks
title: Weathering, soils, and sediments
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/plate-tectonics-and-earth-materials/weathering-soils-and-sedimentary-rocks
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Weathering, soils, and sediments

## In plain words

Leave a rock in the open for long enough and it comes apart. Frost splits it, roots pry at it, and rain, which is a very weak acid, eats into its grains. Breaking rock down where it stands is **weathering**. Carrying the pieces away is **erosion**. What stays behind mixes with dead leaves and living roots and becomes soil. What is carried off comes to rest somewhere lower as gravel, sand or mud, which geologists call **sediment**. Bury the sediment, squeeze it, let minerals glue the grains together, and you have a sedimentary rock. A sandstone is the crumbs of older hills, and its layers show where and how they came to rest.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      A[Solid rock] -->|weathering| B[Loose grains]
      B -->|carried, laid down| C[Layers of mud]
      C -->|lithification| D[Shale]
caption: One path from rock to rock. Sand in place of mud would end as sandstone.
```

![Solid rock leads to Loose grains (weathering). Loose grains leads to Layers of mud (carried, laid down). Layers of mud leads to Shale (lithification).](./assets/diagrams/weathering-soils-and-sedimentary-rocks-picture-1.svg)

## Why it works

A mineral is most at home in the conditions that made it. Olivine and calcium-rich plagioclase form at the highest temperatures, so cool, wet air suits them least, and they rot first. Quartz forms last and coolest, and its atoms are linked in every direction. Under the same conditions the first to crystallize are, as a rule, the first to weather: the **Goldich stability series** runs in the order of Bowen's reaction series. Feldspar ends up as clay while quartz grains survive the whole trip, and that is why so much soil, mudstone and sandstone is made of clay and quartz.

## The rule

Weathering breaks rock down in place, erosion moves it, and lithification, mostly compaction and cementation, turns sediment into rock. Cutting a cube into n equal parts along each edge leaves its volume the same and makes its total surface n times as large.

## How to do it

1. Ask what the rock is made of: broken grains, crystals grown from water, or remains of living things.
2. If it is broken grains, use their size and shape to name the rock. Sand feels gritty between your fingers. Silt feels like flour. Clay feels smooth, and sticky when it is wet.
3. Read the wear with care: round, even grains of quartz hint at a long trip, or at sand used over again. Sharp, mixed grains with feldspar hint at a short trip.
4. Look for marks in the layers, and read them from the bottom up.
5. To compare surfaces, add up the area of every face before and after the break.

## Table

```quarry-table
head:
- Grain size
- Loose
- As rock
rows:
- - over 2 mm
  - gravel
  - conglomerate if round, breccia if sharp
- - '[[1|16]] mm up to 2 mm'
  - sand
  - sandstone
- - '[[1|256]] mm to under [[1|16]] mm'
  - silt
  - siltstone
- - under [[1|256]] mm
  - clay
  - shale if it splits in sheets, claystone if not
```

## Worked example

```quarry-example
id: geology/plate-tectonics-and-earth-materials/weathering-soils-and-sedimentary-rocks/example
title: How much more surface?
q: A block of granite measures 2 m by 1 m by 1 m. Frost breaks it into 16 cubes with edges of 0.5 m. How does its volume change, and how does its surface change?
steps:
- do: 'Volume before: 2 · 1 · 1 = 2 m³. After: 16 · 0.5³ = 16 · 0.125 = 2 m³.'
  because: Breaking a rock adds and removes nothing.
- do: 'Surface before: 2 · (2 · 1 + 2 · 1 + 1 · 1) = 10 m².'
  because: A block has three pairs of equal faces.
- do: 'Surface after: 16 · 6 · 0.5² = 16 · 1.5 = 24 m².'
  because: Each small cube has six faces of 0.25 m².
- do: '[[24|10]] = 2.4.'
  because: The ratio says how many times more surface the water can reach.
a: |-
  The volume stays 2 m³
  The surface grows from 10 m² to 24 m², 2.4 times as much
check: 'Do it in two stages. Cut the block into 2 cubes of 1 m: 2 · 6 = 12 m². Halve every edge of those: the surface doubles, to 24 m².'
```

## The trap

Using one word for a chain of events. Rain and frost loosen the rock of a cliff: that is weathering, because the rock breaks where it stands. A block then falls and a river takes it away: that is erosion, because the rock moves. Ask at each step whether the rock is breaking or moving.

## Other ways to see it

```quarry-ways
- label: As a sugar cube
  text: Drop a sugar cube into cold tea and it dissolves slowly. Crush it first and it dissolves much faster. The amount of sugar is the same, but the crushed sugar touches far more tea. Rock works that way too. Every new crack that opens to the surface lets water and air reach rock that was sealed inside, so breaking a rock speeds up the chemistry that rots it.
  visual:
    kind: value_rows
    params:
      headings:
      - Parts
      - Cubes
      - Surface
      rows:
      - - "1"
        - "1"
        - "6 cm²"
      - - "2"
        - "8"
        - "12 cm²"
      - - "3"
        - "27"
        - "18 cm²"
      - - "4"
        - "64"
        - "24 cm²"
      focus: []
    caption: A cube with 1 cm edges, cut into equal parts along each edge. The volume stays 1 cm³ and the surface grows.
- label: As a machine that sorts
  text: 'A flood can roll boulders. A steady river carries sand. Mud settles best where the water is slow. So as a current slows it tends to drop the largest grains first and the finest last, and it sorts them on the way. Travel does something more: it knocks the corners off. Large, sharp, mixed grains hint at a short trip. Small, round grains of one size hint at a long one, but they may also have been washed to and fro in one place, or have come out of an older sandstone.'
```

## Ways to say and write it

```quarry-forms
words: break it smaller and there is more surface for the same amount of rock
sentence: A cube cut into 3 parts along each edge becomes 27 small cubes with 3 times the surface.
math:
- surface of a cube = 6s²
- 'n³ cubes of edge [[s|n]]: n³ · 6 · [[s²|n²]] = n · 6s²'
analogy: Shredded cheese melts sooner than the block it came from.
```

## Strategy

```quarry-strategy
title: Naming a sedimentary rock
steps:
- Decide what it is made of, limy material first.
- For grains, use size and shape.
- Add what the layers say about the place.
flow:
- ask: Does the whole rock fizz in dilute acid, and not only the cement between its grains? (A lab test, for a specimen that a trained person has cleared.)
  "yes": Limestone, even if it is made of broken shells.
  "no": Go on.
- ask: Is it made of broken grains?
  "yes": 'Clastic. Name it by grain size: conglomerate or breccia, sandstone, siltstone, shale.'
  "no": Go on.
- ask: Is it black, light in weight and does it leave soot on your fingers?
  "yes": Coal.
  "no": 'Interlocking crystals that are soft: rock salt or rock gypsum. Very hard and smooth: chert, made of silica.'
```

## Going further

```quarry-parts
- title: Two kinds of weathering
  plain: '**Mechanical weathering** breaks rock into smaller pieces of the same minerals. **Chemical weathering** changes the minerals themselves. They work together, because each piece that breaks off gives water a fresh surface.'
  facts:
  - 'Frost: water grows by about 9% as it freezes. Shut in a crack, it pushes the walls apart.'
  - '**Hydrolysis**: slightly acid water turns feldspar into clay and carries off the potassium, sodium or calcium.'
  - '**Dissolution**: the same water takes limestone away in solution. That is how most caves form.'
  - '**Oxidation**: the iron in dark minerals rusts and stains rock and soil red, brown or yellow.'
  - 'Climate: chemical weathering is fastest where it is warm and wet. Frost does most where the temperature often crosses 0 °C.'
- title: Soil comes in layers
  plain: 'Soil forms where water, air and living things work on broken rock, or on sediment that was carried in. Over hundreds to thousands of years the ground sorts itself into layers. Each layer is a **soil horizon**. Five things decide what soil you get: the climate, the living things, the slope, the parent material and the time.'
  facts:
  - 'O: dead leaves and other plant remains.'
  - 'A: the topsoil, dark with decayed plants and full of roots.'
  - 'E: a pale layer that has lost much of its clay and iron to water seeping down. Many soils have none.'
  - 'B: the subsoil, where clay and iron from above often collect.'
  - 'C: broken, partly weathered parent material. Under it lies R, the bedrock, which is not soil.'
  - 'Erosion: bare plowed slopes can lose topsoil many times faster than new soil forms.'
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          O[O: plant litter] --- A[A: dark topsoil]
          A --- E[E: washed out]
          E --- B[B: clay and iron]
          B --- C[C: broken rock]
          C --- R[R: bedrock]
    caption: A full soil profile from the surface down. Water carries clay and iron out of E and leaves them in B.
- title: From loose grains to rock
  plain: '**Lithification** is the turning of loose sediment into rock. Two processes do most of it, and they can overlap. **Compaction**: the weight of newer layers presses the grains together and squeezes water out. **Cementation**: minerals such as calcite or silica grow from the water between the grains and glue them. The rocks come in three classes, by what they are made of.'
  facts:
  - '**Clastic** rocks are made of broken pieces of older rock: sandstone, shale, conglomerate.'
  - 'Chemical rocks grew out of water: rock salt and rock gypsum, left behind when salty water dried up.'
  - 'Biological rocks come from living things: most limestone, from shells, and coal, from plants.'
- title: Reading an old landscape
  plain: Sedimentary layers keep marks of the place where they settled. Learn a few marks and you can read a cliff from the bottom up, oldest layer first, if the stack was never turned over.
  facts:
  - 'Cross-beds, thin layers that slope inside a thicker one: dunes or ripples that moved with wind or water. As a rule they slope down the way the current went.'
  - 'Normally graded beds, coarse at the bottom and fine at the top: often a current that slowed down, such as a turbidity current on the sea floor.'
  - 'Mud cracks: most often mud that dried in the open air.'
  - 'Reefs of tropical coral: a warm, shallow sea. Beds of sea shells: the floor of a sea. Coal: a swamp. Rock salt: a sea or lake that was drying up.'
```

## Common mistakes

```quarry-counter
- wrong: Conglomerate and breccia are made of different minerals.
  why: Both are gravel glued into rock, and the pieces may be of any kind.
  right: The shape differs. Round pieces have been worn, as stones in a river are, and make a conglomerate. Sharp pieces have hardly been worn and make a breccia.
- wrong: Bedrock turns into soil once it is broken small.
  why: Crushed rock holds no decayed plants, no living things and no layers.
  right: Soil needs broken rock, water, air, living things and time.
```

## Tips

- For the soil layers from the top, remember: Old Apples Eventually Become Compost, Really, for O, A, E, B, C, R.
- Clay has two meanings: a grain size under [[1|256]] mm, and a family of soft, sheet-like minerals. Most clay-size grains are clay minerals.
- Big grains need strong currents. Fine grains often mean quiet water.

## Reminders

```quarry-remind
- skill: Igneous rocks, magma, and volcanoes
  text: 'Bowen''s reaction series: olivine first and hottest, quartz last and coolest.'
- skill: Minerals and crystal identification
  text: Quartz has hardness 7 and no cleavage, so it wears down slowly.
```

## Practice ladder

```quarry-ladder
- id: geology/plate-tectonics-and-earth-materials/weathering-soils-and-sedimentary-rocks/ladder/rung-1-name-it-by-its-grains
  title: 'Rung 1: name it by its grains'
  q: A rock is made of round quartz grains about 0.3 mm across, all nearly the same size. Name it. What do its grains hint at?
  steps:
  - do: '[[1|16]] mm is about 0.06 mm, and 0.3 mm lies between that and 2 mm: sand, so the rock is a sandstone.'
    because: Clastic rocks are named by grain size.
  - do: 'Round, even, and nothing but quartz: worn and sorted for a long time.'
    because: Wear rounds the grains, water or wind sorts them, and weathering removes the feldspar. That can happen on one long trip or over several short ones.
  a: Sandstone. Its grains hint at a long trip, at long washing to and fro, or at sand from an older sandstone.
  check: "0.06 is less than 0.3 and 0.3 is less than 2, so the grains are sand and the rock is a sandstone, whatever the sand went through."
- id: geology/plate-tectonics-and-earth-materials/weathering-soils-and-sedimentary-rocks/ladder/rung-2-a-field-that-is-losing
  title: 'Rung 2: a field that is losing its soil'
  q: A plowed field has 30 cm of topsoil. It loses 2.0 mm a year, and 0.1 mm of new soil forms each year. How long will the topsoil last at this rate?
  steps:
  - do: 'Net loss: 2.0 − 0.1 = 1.9 mm a year.'
    because: New soil makes up for part of what is lost.
  - do: "30 cm = 300 mm, and 300 ÷ 1.9 ≈ 158 years."
    because: Use one unit, then divide the depth by the loss for each year.
  a: About 158 years
  check: "158 · 1.9 ≈ 300 mm. To form 300 mm of soil at 0.1 mm a year takes 3,000 years."
- id: geology/plate-tectonics-and-earth-materials/weathering-soils-and-sedimentary-rocks/ladder/rung-3-mud-becomes-shale
  title: 'Rung 3: mud becomes shale'
  q: A layer of mud 12 m thick is 60% water by volume and 40% grains. Buried, it is squeezed until water fills only 10% of the volume. The layer keeps its area, and no grains are lost. How thick is the shale?
  steps:
  - do: 'Grains: 0.40 · 12 = 4.8 m of solid, if you stacked them with no gaps.'
    because: Compaction pushes water out and leaves the grains.
  - do: 'In the shale the grains fill 90%: 4.8 ÷ 0.90 ≈ 5.3 m.'
    because: If 90% of the thickness is 4.8 m, the whole is 4.8 ÷ 0.90.
  a: About 5.3 m, less than half of what it was
  check: "0.90 · 5.33 ≈ 4.8 m of grains, the same as before."
- id: geology/plate-tectonics-and-earth-materials/weathering-soils-and-sedimentary-rocks/ladder/rung-4-read-a-cliff
  title: 'Rung 4: read a cliff'
  q: From bottom to top a cliff that was never turned over shows a sandstone of clean, even, rounded sand with huge cross-beds and the tracks of land animals, then a shale with ripple marks and sea shells, then a limestone built by a reef of tropical shallow-water corals. What most likely happened here?
  steps:
  - do: 'Bottom: desert dunes.'
    because: Huge cross-beds in clean, even sand fit dunes moved by wind, and the tracks show dry land.
  - do: 'Middle: a muddy sea floor.'
    because: Sea shells mean salt water, and ripples show that water moved over the mud. So much mud suggests that land was not far off.
  - do: 'Top: a warm, clear, shallow sea.'
    because: Reefs of this kind grow in warm, shallow water with little mud.
  a: Most likely a desert was flooded by the sea, and later the water cleared and a reef grew.
  check: 'Go up the cliff and test each step: tracks of land animals, then sea shells, then a reef that needs clear water. The stack was never turned over, so the oldest layer is at the bottom and the sea came in after the dunes.'
```

## Flash cards

```quarry-flash
- id: geology/plate-tectonics-and-earth-materials/weathering-soils-and-sedimentary-rocks/flash/sediment
  q: sediment
  a: Loose material such as gravel, sand, mud or shells that has settled at the surface or on the sea floor.
- id: geology/plate-tectonics-and-earth-materials/weathering-soils-and-sedimentary-rocks/flash/erosion
  q: erosion
  a: Carrying away the pieces that weathering has loosened, by water, wind, ice or gravity.
- id: geology/plate-tectonics-and-earth-materials/weathering-soils-and-sedimentary-rocks/flash/what-does-hydrolysis-turn-feldspar-into
  q: What does hydrolysis turn feldspar into?
  a: Clay.
- id: geology/plate-tectonics-and-earth-materials/weathering-soils-and-sedimentary-rocks/flash/name-the-two-steps-of-lithification
  q: Name the two main processes of lithification.
  a: Compaction and cementation.
- id: geology/plate-tectonics-and-earth-materials/weathering-soils-and-sedimentary-rocks/flash/goldich-stability-series
  q: Goldich stability series
  a: 'The order in which minerals weather under the same conditions: as a rule the first to crystallize from a magma are the first to rot, and quartz lasts longest.'
- id: geology/plate-tectonics-and-earth-materials/weathering-soils-and-sedimentary-rocks/flash/mud-cracks-in-a-shale-tell
  q: Mud cracks in a shale tell you what about the place?
  a: Most often, that the mud dried in the open air.
- id: geology/plate-tectonics-and-earth-materials/weathering-soils-and-sedimentary-rocks/flash/a-cube-is-cut-into-5
  q: A cube is cut into 5 equal parts along each edge. How many times larger is its total surface?
  a: "5 times."
```
