---
id: "2d7237a2-0053-58f6-bfc5-0ce45d0d9056"
slug: metamorphic-rocks-and-facies
title: Metamorphic rocks and P-T facies
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/plate-tectonics-and-earth-materials/metamorphic-rocks-and-facies
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Metamorphic rocks and P-T facies

## In plain words

Put dough in a hot oven and it comes out as bread. It never melted, yet its texture and its substance have changed. Rock can do the same. Heat it, squeeze it, or let hot water seep through it for long enough, and its minerals regrow, most often into new ones, while the rock stays solid. That change is **metamorphism**, and the rock it started from is the **protolith**. Limestone becomes marble, and shale becomes slate. Different heat and different squeezing make different minerals, so the rock carries a record of the conditions it reached. Read the record and you can estimate how deep and how hot a piece of the crust has been.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Setting
  - Heat
  - Pressure
  rows:
  - - Magma
    - high
    - low
  - - Belt
    - rising
    - rising
  - - Slab
    - low
    - high
  focus: []
caption: 'Three places where rock changes: beside a body of magma, inside a mountain belt, and in a sinking slab.'
```

![Values compared in marked rows](./assets/diagrams/metamorphic-rocks-and-facies-picture-1.svg)

## Why it works

A mineral is a pattern of atoms, and each pattern is the most stable one only within its own range of heat and pressure. Outside that range another pattern is more stable, and the old one gives way to it if the atoms can move. Heat shakes atoms loose, so they can move, a little at a time, through solid rock and along the thin films of water between grains, and settle into the pattern that fits. Pressure favors patterns that take up less room, and so deep rocks hold dense minerals such as garnet. On the way back up the rock cools and often dries out. Then the atoms can hardly move, and the deep minerals stay as they are. Where water does get in, some of them change back.

## The rule

At a depth of z kilometers the temperature is T = T_{0} + G · z, where T_{0} is the temperature at the surface and G, the geothermal gradient, is the rise in °C for each kilometer, taken as the same all the way down. The weight of the rock above gives a pressure of about P = ρ · g · z, this time with z in meters, ρ the average density of the rock above in kg/m³, and g = 9.8 m/s². For a rock of a given recipe, the point (T, P) points to the facies.

## How to do it

1. Look for foliation. If the minerals line up in sheets or bands, the rock was squeezed harder from one side than from the others.
2. If there is none, scratch it. In a lab, with eye protection and a specimen that a trained person has cleared, test it with acid. Marble made of calcite is soft and fizzes. Quartzite scratches glass and does not fizz.
3. Work out T with z in kilometers and G in °C/km.
4. Work out P with z in meters. Divide by 10^{9} to turn pascals into gigapascals, GPa.
5. Compare. Hot at low pressure points to contact. Both rising together points to a mountain belt. High pressure with little heat points to a subduction zone.

## Table

```quarry-table
head:
- Protolith
- Metamorphic rock
- Foliated?
rows:
- - Shale
  - slate, phyllite, schist, gneiss, as grade rises
  - "yes"
- - Granite
  - gneiss
  - "yes"
- - Basalt
  - greenschist, then amphibolite; blueschist and eclogite in subduction zones
  - often; eclogite little
- - Limestone
  - marble
  - little or none
- - Quartz sandstone
  - quartzite
  - little or none
```

## Worked example

```quarry-example
id: geology/plate-tectonics-and-earth-materials/metamorphic-rocks-and-facies/example
title: What does a mountain belt do at 24 km?
q: In a mountain belt the temperature rises by 26 °C for each kilometer, from 15 °C at the surface. The rock above has an average density of 2,750 kg/m³. Find the temperature and the pressure at a depth of 24 km. Which facies forms there? Use g = 9.8 m/s².
steps:
- do: T = 15 + 26 · 24 = 15 + 624 = 639 °C.
  because: The gradient adds 26 °C for each of the 24 km.
- do: z = 24 km = 24,000 m.
  because: Density and gravity are in meters, so the depth has to be too.
- do: P = 2,750 · 9.8 · 24,000 ≈ 6.47 × 10^{8} Pa ≈ 0.65 GPa.
  because: Pressure is the weight of the column of rock on each square meter.
- do: "639 °C lies between 500 and 700 °C, and heat and pressure rose together: amphibolite facies."
  because: Those are the limits, about, for the middle of the three facies of mountain belts.
a: "639 °C and about 0.65 GPa: amphibolite facies"
check: 'Go backward: (639 − 15) ÷ 26 = 24 km for the heat, and 6.47 × 10^{8} ÷ (2,750 · 9.8) ≈ 24,000 m for the pressure. For the facies, 639 lies between 500 and 700.'
```

## The trap

Taking foliation for the layers of the old sediment. The beds lie as the mud settled. The foliation faces the squeeze, and it can cut straight across the beds, as it does in many slates.

## Other ways to see it

```quarry-ways
- label: As straws under a press
  text: Scatter drinking straws on a table and push them together between two rulers. They turn until they lie side by side, across the direction of the push. Flat grains of mica do this in a rock that is squeezed harder from one side than from the others. They turn, and new ones grow, in sheets that face the squeeze. This layering is **foliation**. A push that is equal from all sides makes a rock denser but lines nothing up.
- label: As a map of heat and pressure
  text: Draw temperature across and pressure up. Every rock at depth is a point on this map, and as it is buried or heated the point moves. Beside a body of magma the temperature jumps while the pressure stays low. In a mountain belt both climb together. In a sinking slab the pressure climbs fast and the temperature lags behind. The minerals in the finished rock tell you which part of the map it reached.
  visual:
    kind: vega_lite
    params:
      spec:
        title: 'Three paths: pressure in GPa'
        data:
          values:
          - t: 5
            p: 0
            path: Subduction
          - t: 285
            p: 0.99
            path: Subduction
          - t: 485
            p: 1.71
            path: Subduction
          - t: 15
            p: 0
            path: Collision
          - t: 327
            p: 0.32
            path: Collision
          - t: 639
            p: 0.65
            path: Collision
          - t: 115
            p: 0.11
            path: Contact
          - t: 600
            p: 0.11
            path: Contact
        mark: line
        encoding:
          x:
            field: t
            type: quantitative
            title: Temperature (°C)
            scale:
              domain:
              - 0
              - 800
          "y":
            field: p
            type: quantitative
            title: Pressure (GPa)
            scale:
              domain:
              - 0
              - 2.2
          color:
            field: path
            type: nominal
          strokeDash:
            field: path
            type: nominal
            scale:
              domain:
              - Subduction
              - Collision
              - Contact
              range:
              - - 1
                - 0
              - - 5
                - 3
              - - 2
                - 2
    caption: 'Solid line: a cold slab gains pressure fast. Dashed line: a collision warms its rock as it buries it. Dotted line: magma heats rock that stays at one depth.'
```

## Ways to say and write it

```quarry-forms
words: temperature is the surface temperature plus the gradient times the depth, and pressure is density times gravity times depth
sentence: At 10 km, with 25 °C for each kilometer and 15 °C at the surface, the rock is at 265 °C.
math:
- T = T_{0} + G · z
- P = ρ · g · z
- "1 GPa = 10^{9} Pa"
analogy: The bottom book in a stack carries the weight of all the books above it, and a deep rock carries all the rock above it.
```

## Strategy

```quarry-strategy
title: From a rock to its setting
steps:
- 'Texture: foliated or not.'
- 'Minerals: the main ones, and any index mineral.'
- 'Setting: match heat and pressure to a place.'
flow:
- ask: Did it come from a basalt, and does it hold blue amphibole (glaucophane), or red garnet with a green pyroxene rich in sodium and no feldspar?
  "yes": 'Blueschist or eclogite: a subduction zone.'
  "no": Go on.
- ask: Is it foliated?
  "yes": Most likely regional metamorphism, as in a mountain belt. Use the size of the micas and the index mineral to judge the grade.
  "no": Go on.
- ask: Does it lie beside an igneous body?
  "yes": Probably contact metamorphism.
  "no": Marble or quartzite can form in either setting. Look at the rocks around it.
```

## Going further

```quarry-parts
- title: Two settings
  plain: '**Contact metamorphism** happens where magma bakes the rock around it. It reaches from a few centimeters to a few kilometers from the magma. **Regional metamorphism** changes rock across a whole mountain belt, where plates push together and rock is buried, heated and squeezed all at once.'
  facts:
  - 'Contact: hot, usually at low pressure, with little squeezing from the side. A typical result is hornfels, a hard rock with no layers.'
  - 'Regional: hot, under high pressure, and squeezed from the side. Typical results are slate, schist and gneiss.'
  - Hot water moving through cracks speeds up both, because it carries atoms from place to place.
- title: The ladder from shale
  plain: Heat and squeeze shale more and more, and it climbs through four foliated rocks. The mica grains start too small to see and end large. How far a rock has climbed is its **metamorphic grade**.
  facts:
  - 'Slate: splits into flat, dull sheets. The micas are too small to see.'
  - 'Phyllite: a silky shine. The micas are a little larger.'
  - 'Schist: glittering mica that you can see, often with garnets.'
  - 'Gneiss: light and dark bands, because the minerals have separated into layers.'
  - Beyond gneiss, part of the rock melts. The mixed result is called migmatite, part metamorphic and part igneous.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          A[Shale] --> B[Slate]
          B --> C[Phyllite]
          C --> D[Schist]
          D --> E[Gneiss]
    caption: Rising heat and squeezing, from top to bottom. The mica grains grow at each step until, in gneiss, light and dark bands take over.
- title: Minerals that mark the heat
  plain: An **index mineral** is one that forms only within a certain range of heat and pressure, so finding it tells you the conditions. In rocks made from shale, a walk toward the hot middle of a mountain belt meets them one after another.
  facts:
  - 'Often in this order: chlorite, biotite, garnet, staurolite, kyanite, sillimanite.'
  - Chlorite marks low grade, near 300 °C. Sillimanite marks high grade, near 600 °C and more.
  - Kyanite and sillimanite have the same formula, Al_{2}SiO_{5}, in two patterns of atoms. Kyanite is the denser and forms at higher pressure. Sillimanite forms at higher temperature.
- title: 'Facies: a name for the conditions'
  plain: A **metamorphic facies** is the set of minerals that rocks form within one range of heat and pressure. Most facies are named after what basalt turns into there. The limits are approximate, and they shift with the pressure and with the kind of rock.
  facts:
  - 'Mountain belts, by rising heat: greenschist facies, about 300 to 500 °C; amphibolite facies, about 500 to 700 °C; granulite facies, above about 700 °C.'
  - 'Beside magma: hornfels facies, hot at low pressure.'
  - 'Subduction zones: blueschist facies, roughly 200 to 500 °C at about 0.6 to 1.5 GPa, and then, deeper, at still higher pressure, eclogite facies. The pressure is high for so little heat.'
  - 'At the start of burial, below about 300 °C and at low pressure: zeolite facies and others like it.'
```

## Common mistakes

```quarry-counter
- wrong: Metamorphic rock is rock that melted and froze again.
  why: If a rock melts, what freezes is an igneous rock.
  right: Metamorphic rock changed while it was solid. When only part of it melts, the mixed rock is a migmatite.
- wrong: Marble has no foliation, so it was never under pressure.
  why: Calcite grains are blocky, not flat. Even a strong squeeze often leaves no layers in them that you can see.
  right: A marble without layers can come from the middle of a mountain belt. Look at the rocks beside it.
```

## Tips

- Remember the ladder as Sharp Pencils Sketch Graphs: slate, phyllite, schist, gneiss.
- In the crust, each kilometer of depth adds close to 0.03 GPa. Use that to test a pressure.
- Keep two units for one depth: kilometers for the temperature, meters for the pressure.

## Reminders

```quarry-remind
- skill: Weathering, soils, and sediments
  text: Shale, sandstone and limestone, the common sedimentary rocks, are the starting material for slate, quartzite and marble.
- skill: Earth's interior and plate motion
  text: A slab sinking in a subduction zone goes deep while it is cold. Two continents in collision thicken the crust, and the buried rock has time to warm up.
- skill: Dividing powers of ten
  text: "10^{8} ÷ 10^{9} = 10^{−1} = 0.1, so 10^{8} Pa is 0.1 GPa."
```

## Practice ladder

```quarry-ladder
- id: geology/plate-tectonics-and-earth-materials/metamorphic-rocks-and-facies/ladder/rung-1-temperature-alone
  title: 'Rung 1: temperature alone'
  q: Shale is buried to 12 km and squeezed from the side in a mountain belt, where the gradient is 25 °C/km and the surface is at 15 °C. What temperature does it reach, and what rock would you expect?
  steps:
  - do: T = 15 + 25 · 12 = 315 °C.
    because: Surface temperature plus gradient times depth.
  - do: "315 °C at 12 km, squeezed from the side, is low grade, in the lower part of the greenschist facies: most likely slate."
    because: Slate is the first step of the ladder from shale.
  a: "315 °C; most likely slate"
  check: "315 − 15 = 300, and 300 ÷ 12 = 25 °C/km. And 315 °C lies near the bottom of the 300 to 500 °C of the greenschist facies, where shale has climbed only the first step."
- id: geology/plate-tectonics-and-earth-materials/metamorphic-rocks-and-facies/ladder/rung-2-two-white-rocks
  title: 'Rung 2: two white rocks'
  q: Two white metamorphic rocks show no foliation. The first scratches glass and does not fizz in dilute acid. Glass scratches the second, and it fizzes. Name each rock and its protolith.
  steps:
  - do: 'The first is harder than 5.5 and does not fizz: quartz, so the rock is quartzite, from quartz sandstone.'
    because: Quartz has hardness 7.
  - do: 'The second is softer than 5.5 and fizzes: calcite, so the rock is marble, from limestone.'
    because: Calcite has hardness 3 and gives off carbon dioxide in acid.
  a: |-
    Quartzite from quartz sandstone
    Marble from limestone
  check: Quartz, 7, is harder than glass and does not fizz. Calcite, 3, is softer than glass and does. Both have blocky grains, which seldom show layers, so the lack of foliation fits both.
- id: geology/plate-tectonics-and-earth-materials/metamorphic-rocks-and-facies/ladder/rung-3-a-cold-slab
  title: 'Rung 3: a cold slab'
  q: Basalt in a sinking slab reaches 35 km. The slab is cold, and its temperature rises by only 8 °C for each kilometer from 5 °C. The rock above averages 2,900 kg/m³. Find T and P, and name the facies.
  steps:
  - do: T = 5 + 8 · 35 = 285 °C.
    because: Rock conducts heat slowly, and the slab sinks faster than it can warm up.
  - do: P = 2,900 · 9.8 · 35,000 ≈ 9.95 × 10^{8} Pa ≈ 0.99 GPa.
    because: Pressure depends on the depth and the rock above, not on the heat.
  - do: "285 °C and 0.99 GPa lie within the blueschist facies, 200 to 500 °C at about 0.6 to 1.5 GPa."
    because: Only a subduction zone takes rock this deep while it is this cool.
  a: "285 °C and about 0.99 GPa: blueschist facies"
  check: 'Go backward: (285 − 5) ÷ 8 = 35 km, and 9.95 × 10^{8} ÷ (2,900 · 9.8) ≈ 35,000 m. In the mountain belt of the worked example, which starts at 15 °C and gains 26 °C/km, the same depth would be at 925 °C.'
- id: geology/plate-tectonics-and-earth-materials/metamorphic-rocks-and-facies/ladder/rung-4-beside-the-magma
  title: 'Rung 4: beside the magma'
  q: Shale lies at a depth of 4 km beside a body of granite, and it was never buried deeper. The rock above averages 2,700 kg/m³, the gradient is 25 °C/km and the surface is at 15 °C. Its minerals show that it reached 600 °C. Find the pressure. Can burial explain the heat? Which rock would you expect?
  steps:
  - do: P = 2,700 · 9.8 · 4,000 ≈ 1.06 × 10^{8} Pa ≈ 0.11 GPa.
    because: Density times gravity times depth in meters.
  - do: Burial alone gives T = 15 + 25 · 4 = 115 °C, about 485 °C too little.
    because: The gradient sets the temperature of ordinary rock at that depth.
  - do: So the magma that became the granite heated it. Hot at low pressure is the hornfels facies, and the rock is hornfels.
    because: With little squeezing from the side, nothing lines the grains up.
  a: 'About 0.11 GPa. Burial cannot explain 600 °C, so magma did it: hornfels.'
  check: 'Go backward: 1.06 × 10^{8} ÷ (2,700 · 9.8) ≈ 4,000 m. To reach 600 °C by burial at 25 °C/km takes (600 − 15) ÷ 25 = 23.4 km, not 4.'
```

## Flash cards

```quarry-flash
- id: geology/plate-tectonics-and-earth-materials/metamorphic-rocks-and-facies/flash/how-do-contact-and-regional-metamorphism
  q: How do contact and regional metamorphism differ?
  a: 'Contact: magma bakes the rock around it. Regional: a whole mountain belt is buried, heated and squeezed.'
- id: geology/plate-tectonics-and-earth-materials/metamorphic-rocks-and-facies/flash/metamorphism
  q: metamorphism
  a: The regrowth of a rock's minerals, most often into new ones, under heat, squeezing or hot water, while the rock stays solid.
- id: geology/plate-tectonics-and-earth-materials/metamorphic-rocks-and-facies/flash/name-the-four-foliated-rocks-that
  q: Name the four foliated rocks that shale becomes, from low to high grade.
  a: Slate, phyllite, schist, gneiss.
- id: geology/plate-tectonics-and-earth-materials/metamorphic-rocks-and-facies/flash/what-are-the-protoliths-of-marble
  q: What are the protoliths of marble and quartzite?
  a: Limestone and quartz sandstone.
- id: geology/plate-tectonics-and-earth-materials/metamorphic-rocks-and-facies/flash/which-facies-belong-to-subduction-zones
  q: Which facies belong to subduction zones, and why?
  a: Blueschist and eclogite. The slab goes deep, to high pressure, while it is cold.
- id: geology/plate-tectonics-and-earth-materials/metamorphic-rocks-and-facies/flash/metamorphic-grade
  q: metamorphic grade
  a: How far heat and squeezing have changed a rock, from low to high.
- id: geology/plate-tectonics-and-earth-materials/metamorphic-rocks-and-facies/flash/how-hot-is-rock-at-20
  q: How hot is rock at 20 km if the gradient is 25 °C/km and the surface is at 15 °C?
  a: "515 °C: 15 + 25 · 20."
```
