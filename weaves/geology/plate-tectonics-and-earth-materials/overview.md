---
id: "6d3dd709-aeeb-5675-91ec-dcc97042fbca"
slug: overview
title: Plate tectonics and Earth materials
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/plate-tectonics-and-earth-materials
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - earth-origin-history-and-geobiology
  - earth-interior-and-plate-tectonics
  - ocean-floor-and-marine-geology
  - minerals-and-diagnostic-identification
  - igneous-rocks-magma-and-volcanism
  - weathering-soils-and-sedimentary-rocks
  - metamorphic-rocks-and-facies
---

# Plate tectonics and Earth materials

## The story

This unit is about what Earth is made of and what keeps it moving. It starts with the birth of the planet and the way it sorted itself into core, mantle and crust, then looks at the plates that carry the continents and the sea floor. From there it turns to materials: minerals, the igneous rocks that freeze from melt, the soils and sedimentary rocks that weather makes, and the metamorphic rocks that heat and pressure make from all the others. Each lesson reads one kind of evidence, such as an echo, a scratch, a crystal or a layer of mud.

## In picture-book words

```quarry-eli5
text: |-
  Picture a very slow recycling yard. Old material comes in, is crushed, melted or pressed, and leaves as something new. Nothing is thrown away. The outside of Earth works like that, over millions of years.

  Part of the yard runs on heat from inside Earth. The planet's cold outer shell is cracked into plates that creep along a few centimeters a year. Where two plates pull apart, melted rock rises and freezes into new sea floor. Where one plate dives under another, old sea floor goes back down, and volcanoes grow above it.

  The other part runs on rain, frost, rivers and time. They break rock into sand, mud and soil. Buried deep enough, sand and mud harden into stone. Buried deeper, squeezed and heated, the stone turns into a different one. This unit follows the material around the yard.
visual:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        A[Melted rock] -->|freezes| B[Igneous rock]
        B -->|breaks down| S[Sand and mud]
        S -->|harden| C[Sedimentary rock]
        C -->|heat, pressure| D[Metamorphic rock]
  caption: One trip around the yard. Melt the last rock and the trip starts again, and there are short cuts between all of them.
```

## The plan

```quarry-plan
know:
- 'Earth is about 4.54 billion years old and is sorted by density: metal core, rocky mantle, thin crust.'
- 'Plates are lithosphere: crust plus the stiff top of the mantle. They meet at divergent, convergent and transform boundaries.'
- A mineral is natural, inorganic and solid, with a definite composition and an orderly arrangement of atoms.
- Crystal size hints at how fast an igneous rock cooled. Silica tells its family and much about how stiff its magma was.
- Weathering breaks rock down in place, and erosion carries it away.
- Metamorphic rock changed while it was solid.
rebuild:
- Depth from an echo. Rebuild it from distance = speed · time, and remember that the sound makes the trip twice.
- The full spreading rate. Rebuild it by adding the speeds of the two sides.
- 'Pressure at depth. Rebuild it as the weight of a column of rock 1 m² across: density · gravity · depth.'
- Why a broken rock weathers faster. Rebuild it by counting the faces of a cube before and after you cut it.
sheet:
- ρ = [[m|V]]; 1 g/cm³ = 1,000 kg/m³.
- "1 cm/yr = 10 km/Myr."
- 'Echo: d = [[v · t|2]], v ≈ 1,500 m/s. Age: d ≈ 2,500 + 350√{t} m, t in millions of years, up to about 70.'
- Mafic 45% to under 52% silica, intermediate 52% to 63%, felsic over 63%.
- T = T_{0} + G · z with z in km. P = ρ · g · z with z in m. 1 GPa = 10^{9} Pa.
- 'Mohs tools: fingernail 2.5, copper coin 3.5, glass 5.5, steel nail 6.5.'
devices:
- 'Hungry Ants Prefer Pie: Hadean, Archean, Proterozoic, Phanerozoic.'
- 'Sharp Pencils Sketch Graphs: slate, phyllite, schist, gneiss.'
- 'Old Apples Eventually Become Compost, Really: soil layers O, A, E, B, C, R.'
- 'Runny builds wide, stiff builds steep: shield volcano, stratovolcano.'
```

## Refreshers

```quarry-refresh
id: geology/plate-tectonics-and-earth-materials/refresh/density
title: Density
plain: '**Density** is how much mass is packed into each unit of volume: ρ = [[m|V]]. The letter ρ is the Greek rho, said like row. Weigh a stone to get its mass. Lower it all the way into water in a measuring cylinder, and the rise of the water is its volume, as long as the stone neither soaks up water nor dissolves. A pebble and a boulder of the same rock have the same density.'
why: Twice as much of the same rock has twice the mass and twice the volume, and the two twos cancel in the fraction. What is left depends on the material and not on the size of the piece.
steps:
- 'The problem: a stone has a mass of 162 g and raises the water from 200 cm³ to 254 cm³. Find its density.'
- 'Volume first: 254 − 200 = 54 cm³, because the stone pushes aside its own volume of water.'
- 'Divide mass by volume: ρ = [[162 g|54 cm³]] = 3.0 g/cm³.'
- 'Check: 3.0 · 54 = 162 g.'
tryit:
- id: geology/plate-tectonics-and-earth-materials/refresh/density/try/a-quartz-pebble
  q: A quartz pebble has a mass of 79.5 g and a volume of 30 cm³. What is its density?
  a: "79.5 ÷ 30 = 2.65 g/cm³."
- id: geology/plate-tectonics-and-earth-materials/refresh/density/try/a-piece-of-mantle-rock
  q: Mantle rock has a density of 3.3 g/cm³. What is the mass of 120 cm³ of it?
  a: "3.3 · 120 = 396 g, because mass is density times volume."
counter:
- wrong: A boulder of granite is denser than a chip of granite.
  why: It has more mass, but it has more volume in the same proportion.
  right: Both have a density of about 2.7 g/cm³.
tips:
- 'Grams and cubic centimeters go together. So do kilograms and cubic meters: 1 g/cm³ = 1,000 kg/m³.'
- Water is 1.0 g/cm³, so a stone of 2.7 g/cm³ is 2.7 times as heavy as the same volume of water.
visual:
  kind: vega_lite
  params:
    spec:
      title: Density in g/cm³
      data:
        values:
        - m: Water
          r: 1
        - m: Granite
          r: 2.7
        - m: Basalt
          r: 2.9
        - m: Mantle
          r: 3.3
        - m: Earth
          r: 5.51
      mark: bar
      encoding:
        x:
          field: m
          type: nominal
          sort: null
          title: Material
        "y":
          field: r
          type: quantitative
          title: g/cm³
  caption: Water 1.0, granite 2.7, basalt 2.9, the top of the mantle 3.3, and Earth as a whole 5.51.
```

```quarry-refresh
id: geology/plate-tectonics-and-earth-materials/refresh/rates-cm-yr-and-km-myr
title: 'Rates: cm/yr and km/Myr'
plain: 'Plates move a few centimeters a year, and maps are in kilometers and millions of years. So you often need to go from cm/yr to km/Myr, where Myr means a million years. The rule is short: multiply by 10. A plate that moves 1 cm in a year moves 10 km in a million years.'
why: In a million years 1 cm/yr adds up to 1,000,000 cm. A kilometer is 100,000 cm. Dividing, 1,000,000 ÷ 100,000 = 10 km.
steps:
- 'The problem: a plate moves at 3.5 cm/yr. How far does it go in 8 million years?'
- 'Change the unit: 3.5 · 10 = 35 km/Myr.'
- 'Distance is speed times time: 35 · 8 = 280 km.'
- 'Check in centimeters: 3.5 · 8,000,000 = 28,000,000 cm, and 28,000,000 ÷ 100,000 = 280 km.'
tryit:
- id: geology/plate-tectonics-and-earth-materials/refresh/rates-cm-yr-and-km-myr/try/how-far
  q: How far does a plate go in 15 million years at 6 cm/yr?
  a: "60 km/Myr · 15 Myr = 900 km."
- id: geology/plate-tectonics-and-earth-materials/refresh/rates-cm-yr-and-km-myr/try/how-fast
  q: A plate moved 420 km in 14 million years. What is its speed in cm/yr?
  a: "420 ÷ 14 = 30 km/Myr, which is 3 cm/yr."
counter:
- wrong: "20 km/Myr is 200 cm/yr."
  why: Going back to cm/yr divides by 10. A speed of 200 cm in a year would be far faster than any plate.
  right: "20 km/Myr is 2 cm/yr."
tips:
- Most plates move at about 1 to 15 cm/yr. An answer far outside that is worth checking.
visual:
  kind: note
  params:
    lines:
    - "1 cm in 1 year"
    - "1,000,000 cm in 1 Myr"
    - = 10,000 m
    - = 10 km
  caption: One centimeter a year is ten kilometers in a million years.
```

```quarry-refresh
id: geology/plate-tectonics-and-earth-materials/refresh/weight-percent
title: Weight percent
plain: A weight percent says how many grams of one thing there are in every 100 g of the whole. A lava with 50% silica by weight holds 50 g of silica in each 100 g of lava. To find a percent, divide the part by the whole and multiply by 100.
why: Percent means out of a hundred. The fraction part over whole is the share of one unit, and multiplying by 100 stretches it to a share of a hundred.
steps:
- 'The problem: 40 kg of rock holds 22 kg of silica. What percent is silica?'
- 'Divide the part by the whole: [[22|40]] = 0.55.'
- 'Multiply by 100: 55%.'
- 'Check the other way: 55% of 40 kg is 0.55 · 40 = 22 kg.'
tryit:
- id: geology/plate-tectonics-and-earth-materials/refresh/weight-percent/try/silica-in-a-sample
  q: A sample of 250 g holds 180 g of silica. What percent is that?
  a: "180 ÷ 250 = 0.72, so 72%."
- id: geology/plate-tectonics-and-earth-materials/refresh/weight-percent/try/grams-from-a-percent
  q: How many grams of silica are in 300 g of a rock that is 48% silica?
  a: "0.48 · 300 = 144 g."
counter:
- wrong: Mix equal weights of a 40% rock and a 60% rock and you get 100%.
  why: Percents of different wholes do not add. The whole has doubled too.
  right: 'It is 50%: from 100 g of each, 40 g + 60 g = 100 g of silica in 200 g.'
tips:
- When some of the thing you count is taken away, both the part and the whole change. Work out both before you divide.
visual:
  kind: note
  params:
    lines:
    - part ÷ whole · 100%
    - "22 kg ÷ 40 kg = 0.55"
    - "0.55 · 100% = 55%"
  caption: The part over the whole, times 100.
```

```quarry-refresh
id: geology/plate-tectonics-and-earth-materials/refresh/dividing-powers-of-ten
title: Dividing powers of ten
plain: 'Planets and pressures need large numbers, so they are written with powers of ten: 6 × 10^{24} means 6 with 24 zeros after it. To divide two such numbers, divide the fronts and subtract the exponents. Big units save writing too: a gigapascal, GPa, is 10^{9} pascals, and the pascal, Pa, is the unit of pressure.'
why: "10^{5} ÷ 10^{3} is (10 · 10 · 10 · 10 · 10) ÷ (10 · 10 · 10). Three tens cancel and two are left, which is 10^{5 − 3} = 10²."
steps:
- 'The problem: work out (8.4 × 10^{9}) ÷ (2.0 × 10^{6}).'
- 'Fronts: 8.4 ÷ 2.0 = 4.2.'
- 'Exponents: 9 − 6 = 3.'
- So the answer is 4.2 × 10³ = 4,200.
- 'Check: 4,200 · 2,000,000 = 8,400,000,000 = 8.4 × 10^{9}.'
tryit:
- id: geology/plate-tectonics-and-earth-materials/refresh/dividing-powers-of-ten/try/two-large-numbers
  q: Work out (9 × 10^{12}) ÷ (3 × 10^{9}).
  a: "3 × 10³ = 3,000."
- id: geology/plate-tectonics-and-earth-materials/refresh/dividing-powers-of-ten/try/pascals-to-gigapascals
  q: Write 6.4 × 10^{8} Pa in GPa.
  a: "0.64 GPa, because 10^{8} ÷ 10^{9} = 10^{−1} = 0.1 and 6.4 · 0.1 = 0.64."
counter:
- wrong: "10^{12} ÷ 10^{9} = 10^{[[12|9]]}."
  why: Dividing cancels tens one by one, so the exponents subtract. They do not divide.
  right: "10^{12} ÷ 10^{9} = 10³."
tips:
- Do the fronts and the exponents as two separate small sums.
visual:
  kind: note
  params:
    lines:
    - (8.4 × 10^{9}) ÷ (2.0 × 10^{6})
    - "8.4 ÷ 2.0 = 4.2"
    - "9 − 6 = 3"
    - = 4.2 × 10³
  caption: Divide the fronts, subtract the exponents.
```

## Vocabulary

```quarry-vocab
- id: geology/plate-tectonics-and-earth-materials/term/differentiation
  term: planetary differentiation
  pronunciation: PLAN-uh-tair-ee dif-uh-ren-shee-AY-shun
  plain: 'The sorting of a hot young planet by density: metal sinks to the center and lighter rock stays outside.'
  like: Oil, water and sand settling in a shaken jar.
  example: Earth's iron sank and made the core.
  visual:
    kind: labeled_schematic
    params:
      template: earth_layers
      callouts:
      - x: 88
        "y": 96
        label: Crust
      - x: 112
        "y": 128
        label: Mantle
      - x: 177
        "y": 92
        label: Core
    caption: The densest material is at the center. The crust is drawn too thick, so that you can see it.
- id: geology/plate-tectonics-and-earth-materials/term/great-oxidation-event
  term: Great Oxidation Event
  pronunciation: grayt ok-sih-DAY-shun ih-VENT
  plain: The time, from about 2.4 billion years ago, when oxygen made by microbes first began to stay in Earth's air.
  like: A bath that fills only when the tap runs faster than the drain.
  example: Iron in the sea had used up the oxygen before that.
  visual:
    kind: mermaid
    params:
      source: |-
        timeline
          4.54 Ga : Earth forms
          2.4 Ga : Oxygen stays
          Today : 21% oxygen
    caption: Ga means billion years ago. Oxygen begins to stay in the air near the middle of Earth's history.
- id: geology/plate-tectonics-and-earth-materials/term/mass-extinction
  term: mass extinction
  pronunciation: mass ik-STINGK-shun
  plain: A geologically short time in which a large share of all species dies out across the world.
  like: Many shops on every street closing in the same week.
  example: The one 66 million years ago ended the dinosaurs, birds aside.
  visual:
    kind: note
    params:
      lines:
      - "443 million years ago"
      - "372 million years ago"
      - "252 million years ago: the largest"
      - "201 million years ago"
      - "66 million years ago: the latest"
    caption: The five great mass extinctions, in millions of years ago.
- id: geology/plate-tectonics-and-earth-materials/term/lithosphere
  term: lithosphere
  pronunciation: LITH-uh-sfeer
  plain: 'Earth''s stiff outer shell: the crust together with the cold, stiff top of the mantle. Its pieces are the plates.'
  like: A sheet of cracked, cold toffee.
  example: Under old sea floor it is about 100 km thick.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Crust
        - stiff
      - - Top mantle
        - stiff
      - - Below
        - creeps
    caption: The first two together are the lithosphere. The third is the asthenosphere.
- id: geology/plate-tectonics-and-earth-materials/term/asthenosphere
  term: asthenosphere
  pronunciation: as-THEN-uh-sfeer
  plain: The hot, weak layer of the mantle under the plates. It is solid, but it creeps.
  like: Warm toffee that bends slowly under a weight.
  example: The plates move over it a few centimeters a year.
  visual:
    kind: note
    params:
      lines:
      - 'Plates: stiff, on top'
      - 'Asthenosphere: weak, below'
      - Both are solid
    caption: Weak does not mean liquid.
- id: geology/plate-tectonics-and-earth-materials/term/seafloor-spreading
  term: seafloor spreading
  pronunciation: SEE-flor SPRED-ing
  plain: The making of new sea floor at a mid-ocean ridge as two plates move apart. Each new strip splits, and each plate carries a part of it away.
  like: Two moving belts that start side by side and run in opposite directions.
  example: Floor 9 million years old lies 207 km from a ridge that adds 2.3 cm a year on that side.
  visual:
    kind: value_rows
    params:
      headings:
      - Age
      - West
      - East
      rows:
      - - "0 Myr"
        - "0 km"
        - "0 km"
      - - "3 Myr"
        - "69 km"
        - "69 km"
      - - "9 Myr"
        - "207 km"
        - "207 km"
      focus: []
    caption: Distance from a ridge that adds 2.3 cm a year on each side. The two sides mirror each other. Myr means million years.
- id: geology/plate-tectonics-and-earth-materials/term/subduction-zone
  term: subduction zone
  pronunciation: sub-DUK-shun zohn
  plain: A place where one plate bends down under another and sinks into the mantle, marked by a deep trench.
  like: The end of a moving belt, where it turns under.
  example: The Nazca Plate sinks under South America.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          A[Old sea floor] --> B[Trench]
          B --> C[Down into mantle]
    caption: Old sea floor reaches the trench and goes down.
- id: geology/plate-tectonics-and-earth-materials/term/bathymetry
  term: bathymetry
  pronunciation: buh-THIM-ih-tree
  plain: The measuring and mapping of the depth of the sea floor.
  like: A map of hills and valleys, for land under water.
  example: An echo of 4 s means a depth of 3,000 m.
  visual:
    kind: note
    params:
      lines:
      - Echo after 4 s
      - "1,500 m/s · 4 s ÷ 2 = 3,000 m"
      - The sound goes down and back, so halve it.
    caption: The echo time covers the way down and the way back.
- id: geology/plate-tectonics-and-earth-materials/term/abyssal-plain
  term: abyssal plain
  pronunciation: uh-BIS-ul playn
  plain: A very flat stretch of deep sea floor, where fine mud has buried the rough lava.
  like: A plowed field under deep, smooth snow.
  example: Much of the floor on both sides of the North Atlantic.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Top
        - flat
      - - Middle
        - fine mud
      - - Under it
        - rough lava
    caption: The mud makes it flat, not the lava.
- id: geology/plate-tectonics-and-earth-materials/term/hydrothermal-vent
  term: hydrothermal vent
  pronunciation: hy-druh-THUR-mul vent
  plain: A spring on the sea floor where sea water, heated by hot rock, comes out loaded with dissolved metals.
  like: A hot spring under kilometers of water.
  example: Black smokers build chimneys of metal sulfide.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          A[Cold sea water] -->|sinks| B[Cracks in hot rock]
          B -->|hot water rises| C[Vent]
    caption: Water goes down cold, is heated by the rock and comes back carrying metals.
- id: geology/plate-tectonics-and-earth-materials/term/carbonate-compensation-depth
  term: carbonate compensation depth
  pronunciation: KAR-buh-nayt kom-pen-SAY-shun depth
  plain: The depth in the sea at which calcium carbonate shells dissolve as fast as they arrive, so none pile up below it.
  like: 'The snow line on a mountain: white above it, bare below.'
  example: It lies at about 4 to 5 km in most of today's ocean.
  visual:
    kind: value_rows
    params:
      headings:
      - Floor
      - Limy ooze
      rows:
      - - above it
        - stays
      - - below it
        - dissolves
      focus: []
    caption: Above the depth shells pile up, and below it they are gone.
- id: geology/plate-tectonics-and-earth-materials/term/mineral
  term: mineral
  pronunciation: MIN-er-ul
  plain: A naturally occurring, inorganic solid with a definite chemical composition and an orderly arrangement of atoms.
  like: One kind of brick in a wall. The wall is the rock.
  example: Quartz, calcite and ice are minerals. Volcanic glass is not.
  visual:
    kind: note
    params:
      lines:
      - Natural? Solid? Inorganic?
      - A definite recipe?
      - Atoms in an orderly pattern?
      - 'Five times yes: a mineral'
    caption: A mineral passes all five tests.
- id: geology/plate-tectonics-and-earth-materials/term/silicate
  term: silicate
  pronunciation: SIL-ih-kayt
  plain: 'A mineral built from silica tetrahedra: one silicon atom among four oxygen atoms, alone or linked at the corners.'
  like: Pyramids of building blocks joined at their corners.
  example: Olivine, mica, feldspar and quartz.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Olivine
        - single
      - - Pyroxene
        - chain
      - - Mica
        - sheet
      - - Quartz
        - frame
    caption: The tetrahedra link more and more from olivine to quartz.
- id: geology/plate-tectonics-and-earth-materials/term/mohs-hardness
  term: Mohs hardness scale
  pronunciation: mohz HARD-nes skayl
  plain: A ranking of ten minerals from 1, talc, to 10, diamond. Each one scratches those below it.
  like: 'Places in a race: they give the order, not the gaps.'
  example: Quartz, 7, scratches glass, 5.5. Calcite, 3, does not.
  visual:
    kind: note
    params:
      lines:
      - fingernail 2.5
      - copper coin 3.5
      - glass 5.5
      - steel nail 6.5
    caption: Four common tools with a rough place on the scale.
- id: geology/plate-tectonics-and-earth-materials/term/cleavage
  term: cleavage
  pronunciation: KLEE-vij
  plain: The habit of a mineral to split along flat planes, where the ties between its atoms are weakest.
  like: Firewood that splits along the grain.
  example: Mica peels into sheets, and halite breaks into cubes.
  visual:
    kind: value_rows
    params:
      headings:
      - Mineral
      - Splits into
      rows:
      - - Mica
        - sheets
      - - Halite
        - cubes
      - - Calcite
        - slant blocks
      focus: []
    caption: The planes of splitting give each mineral its own shape of fragment.
- id: geology/plate-tectonics-and-earth-materials/term/streak
  term: streak
  pronunciation: streek
  plain: The color of a mineral's powder, seen when you drag it across an unglazed tile.
  like: The mark of a crayon, which may differ from its wrapper.
  example: Pyrite looks golden and leaves a greenish black streak.
  visual:
    kind: value_rows
    params:
      headings:
      - Mineral
      - Streak
      rows:
      - - Pyrite
        - green-black
      - - Gold
        - yellow
      - - Hematite
        - red-brown
      focus: []
    caption: The powder is a better guide than the surface.
- id: geology/plate-tectonics-and-earth-materials/term/rock-cycle
  term: rock cycle
  pronunciation: rok SY-kul
  plain: The set of paths by which igneous, sedimentary and metamorphic rock turn into one another.
  like: A recycling yard with three bins and paths between all of them.
  example: Granite crumbles to sand, and the sand hardens into sandstone.
  visual:
    kind: note
    params:
      lines:
      - 'melt, then freeze: igneous'
      - 'break, then bury: sedimentary'
      - 'heat, squeeze: metamorphic'
    caption: What happens to the rock decides what it becomes next.
- id: geology/plate-tectonics-and-earth-materials/term/viscosity
  term: viscosity
  pronunciation: vis-KOS-ih-tee
  plain: How strongly a fluid resists flowing.
  like: Honey has a high one and water a low one.
  example: At the same temperature and water content, and with no crystals in either, a melt with 74% silica is far stiffer than a melt with 49%.
  visual:
    kind: value_rows
    params:
      headings:
      - Magma
      - Silica
      - Flow
      rows:
      - - Basalt
        - "49%"
        - runny
      - - Rhyolite
        - "74%"
        - stiff
      focus: []
    caption: More silica, more links, more resistance.
- id: geology/plate-tectonics-and-earth-materials/term/mafic
  term: mafic
  pronunciation: MAF-ik
  plain: Said of magma or rock with 45% to under 52% silica, rich in magnesium and iron, and usually dark.
  like: A dark, runny syrup.
  example: Basalt and gabbro.
  visual:
    kind: value_rows
    params:
      headings:
      - Mafic rock
      - Cooled
      rows:
      - - Gabbro
        - slowly
      - - Basalt
        - fast
      focus: []
    caption: The two common mafic rocks have the same recipe and different cooling.
- id: geology/plate-tectonics-and-earth-materials/term/felsic
  term: felsic
  pronunciation: FEL-sik
  plain: Said of magma or rock with more than 63% silica, rich in quartz and feldspar, and usually pale.
  like: A pale, stiff paste.
  example: Granite, dacite and rhyolite.
  visual:
    kind: value_rows
    params:
      headings:
      - Family
      - Silica
      rows:
      - - Mafic
        - "45 to under 52%"
      - - Intermediate
        - "52 to 63%"
      - - Felsic
        - over 63%
      focus:
      - 3
    caption: Felsic rock is the most silica-rich of the three families.
- id: geology/plate-tectonics-and-earth-materials/term/bowens-reaction-series
  term: Bowen's reaction series
  pronunciation: BOH-enz ree-AK-shun SEER-eez
  plain: The usual order in which minerals form as a magma cools, from olivine near 1,200 °C to quartz near 700 °C.
  like: Guests who usually leave a party in the same order.
  example: Olivine is already solid while the silica for quartz is part of the melt.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - First
        - olivine
      - - Then
        - pyroxene
      - - Later
        - biotite
      - - Last
        - quartz
    caption: 'The series, shortened: three dark minerals and then quartz. The hottest is at the top.'
- id: geology/plate-tectonics-and-earth-materials/term/weathering
  term: weathering
  pronunciation: WETH-er-ing
  plain: The breaking down of rock where it stands, by frost, roots, water and air.
  like: A painted fence that peels and rots without being moved.
  example: Slightly acid rain turns feldspar into clay.
  visual:
    kind: value_rows
    params:
      headings:
      - Process
      - Rock
      rows:
      - - Weathering
        - breaks down
      - - Erosion
        - moves away
      focus:
      - 1
    caption: Weathering happens in place. Erosion carries the pieces off.
- id: geology/plate-tectonics-and-earth-materials/term/soil-horizon
  term: soil horizon
  pronunciation: soyl huh-RY-zun
  plain: One of the layers that a soil sorts itself into, from plant litter at the top to broken rock at the bottom.
  like: The layers of a cake seen from the side.
  example: The A horizon is the dark topsoil.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - A
        - topsoil
      - - B
        - clay, iron
      - - C
        - broken rock
    caption: The three horizons that most soils have. O and E are found in some.
- id: geology/plate-tectonics-and-earth-materials/term/lithification
  term: lithification
  pronunciation: lith-ih-fih-KAY-shun
  plain: The turning of loose sediment into rock, mostly by compaction and cementation.
  like: Damp sand pressed into a bucket, with glue poured in.
  example: Sand becomes sandstone.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Sand
        - loose
      - - Pressed
        - compaction
      - - Glued
        - cementation
      - - Sandstone
        - rock
    caption: Press the grains together, then glue them.
- id: geology/plate-tectonics-and-earth-materials/term/protolith
  term: protolith
  pronunciation: PROH-tuh-lith
  plain: The rock that a metamorphic rock was before it changed.
  like: The dough that a loaf of bread was.
  example: Limestone is the protolith of marble.
  visual:
    kind: value_rows
    params:
      headings:
      - Before
      - After
      rows:
      - - Limestone
        - Marble
      - - Sandstone
        - Quartzite
      - - Shale
        - Slate
      focus: []
    caption: The protolith on the left, the metamorphic rock on the right.
- id: geology/plate-tectonics-and-earth-materials/term/foliation
  term: foliation
  pronunciation: foh-lee-AY-shun
  plain: The layering in a metamorphic rock whose minerals line up in sheets or bands, lying across the direction of the squeeze.
  like: Straws pushed together until they lie side by side.
  example: Slate splits along it.
  visual:
    kind: value_rows
    params:
      headings:
      - Rock
      - Foliated
      rows:
      - - Slate
        - "yes"
      - - Schist
        - "yes"
      - - Marble
        - little
      - - Quartzite
        - little
      focus:
      - 1
      - 2
    caption: Rocks with flat mica grains show it. Rocks with blocky grains hardly do.
- id: geology/plate-tectonics-and-earth-materials/term/index-mineral
  term: index mineral
  pronunciation: IN-deks MIN-er-ul
  plain: A mineral that forms only within a certain range of heat and pressure, so it tells the conditions a rock reached.
  like: A paper strip that changes color at one temperature.
  example: Sillimanite in a schist means high heat.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Low heat
        - chlorite
      - - Medium
        - garnet
      - - High heat
        - sillimanite
    caption: Three index minerals in rocks that began as shale.
- id: geology/plate-tectonics-and-earth-materials/term/metamorphic-facies
  term: metamorphic facies
  pronunciation: met-uh-MOR-fik FAY-sheez
  plain: The set of minerals that rocks form within one range of heat and pressure, and the name for that range.
  like: A region on a map, with temperature across and pressure up.
  example: "639 °C at 0.65 GPa lies in the amphibolite facies."
  visual:
    kind: value_rows
    params:
      headings:
      - Setting
      - Facies
      rows:
      - - Magma
        - hornfels
      - - Mountains
        - greenschist
      - - Cold slab
        - blueschist
      focus: []
    caption: 'A typical facies for each setting. One setting can hold several: hotter mountain roots go on to amphibolite and granulite.'
```
