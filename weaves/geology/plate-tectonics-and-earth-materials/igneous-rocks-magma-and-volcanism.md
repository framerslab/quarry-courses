---
id: b16934ef-06f0-58b8-87b6-dfa9d6d55393
slug: igneous-rocks-magma-and-volcanism
title: Igneous rocks, magma, and volcanoes
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/plate-tectonics-and-earth-materials/igneous-rocks-magma-and-volcanism
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Igneous rocks, magma, and volcanoes

## In plain words

Every igneous rock froze from rock that had melted. Melted rock under the ground is **magma**, and once it comes out it is **lava**. Two things shape the rock it becomes. One is the recipe. A melt with little silica, SiO_{2}, usually comes up very hot, runs easily and sets as dark rock. A melt with much silica is usually cooler and stiffer and sets as pale rock. The other is time. Deep down a melt may take thousands of years to freeze, and it grows crystals you can see. Lava freezes far faster, and most of its crystals are too small to see. Sugar syrup does the same: cooled slowly it grows big crystals, and poured on a cold plate it sets as clear candy.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Silica in four lavas (% by weight)
    data:
      values:
      - rock: Basalt
        s: 49
      - rock: Andesite
        s: 60
      - rock: Dacite
        s: 66
      - rock: Rhyolite
        s: 74
    mark: bar
    encoding:
      x:
        field: rock
        type: nominal
        sort: null
        title: Runny left, stiff right
      "y":
        field: s
        type: quantitative
        title: Silica (%)
caption: 'A typical silica content for four lavas: basalt 49%, andesite 60%, dacite 66%, rhyolite 74%. As a rule the melt gets stiffer from left to right.'
```

![Silica in four lavas (% by weight). Silica (%) by Runny left, stiff right. Basalt 49, Andesite 60, Dacite 66 and Rhyolite 74.](./assets/diagrams/igneous-rocks-magma-and-volcanism-picture-1.svg)

## Why it works

Two facts explain most of what you see. First, crystals grow as atoms travel through the melt and settle into place on a crystal's surface. Slow cooling gives them time to reach a few large crystals. Fast cooling starts many tiny ones at once, or none at all, and then the melt sets as glass. Second, silica builds links. A melt poor in silica has few tetrahedra to join and flows freely, while a melt rich in silica is tangled before it is even cold. So texture hints at where a rock froze, and composition hints at how its magma behaved on the way there.

## The rule

Name an igneous rock by texture and composition. **Intrusive** rock froze under the ground, as a rule slowly, with crystals you can see. **Extrusive** rock froze at the surface, as a rule fast, with most crystals too small to see, or as glass. In the simple scheme used here a **mafic** rock holds, by weight, 45% to under 52% silica, an intermediate one 52% to 63%, and a **felsic** one more than 63%. At the same temperature and water content, more silica makes a stiffer melt. The names in the grid are the usual ones for common rocks.

## How to do it

1. Look for crystals. If you can see them all through the rock, it cooled slowly, as a rule. If you cannot, it cooled fast. If there are two sizes, it usually did both.
2. Judge the silica. With no analysis, use the minerals: much quartz and pale feldspar is felsic, much dark pyroxene is mafic.
3. Find the row and the column of the grid and read the name.
4. Predict the volcano: low silica usually flows and makes a shield, and higher silica more often traps gas and builds a stratovolcano.
5. Do not judge a glass by its color. Use its silica content.

## Table

```quarry-table
head:
- Family
- Silica by weight
- Slow cooling
- Fast cooling
- Lava temperature, about
rows:
- - Ultramafic
  - under 45%
  - peridotite
  - very rare
  - hotter than basalt
- - Mafic
  - "45% to under 52%"
  - gabbro
  - basalt
  - "1,100 to 1,200 °C"
- - Intermediate
  - "52% to 63%"
  - diorite
  - andesite
  - "900 to 1,100 °C"
- - Felsic
  - over 63%
  - granite
  - dacite up to about 70%, rhyolite above
  - "700 to 900 °C"
```

## Worked example

```quarry-example
id: geology/plate-tectonics-and-earth-materials/igneous-rocks-magma-and-volcanism/example
title: A dark rock with large crystals
q: A dark, heavy rock is made of interlocking crystals about 6 mm across. Analysis finds 48% silica by weight. Name the rock. What would the same magma have made at the surface? Which kind of volcano does such lava build when it pours out quietly, flow upon flow?
steps:
- do: 'Crystals of 6 mm all through the rock: intrusive.'
  because: Crystals this large, all through a rock, usually need the slow cooling of the depths.
- do: "48% lies between 45% and 52%: mafic."
  because: Those are the limits of the mafic family.
- do: 'Mafic and intrusive: gabbro. Mafic and extrusive: basalt.'
  because: The recipe stays the same and only the column of the grid changes.
- do: Basalt lava that pours out quietly runs far, so flow upon flow builds a shield volcano.
  because: Low silica means few links in the melt. With much gas or water in it, the same lava can also burst out and build a steep cone.
a: |-
  The rock is gabbro
  At the surface it would be basalt, and quiet flows of basalt build a shield volcano
check: "48% is mafic, and the grid gives the mafic row two names: gabbro with visible crystals, basalt without. Mauna Loa in Hawaii is a shield volcano, and it is built of basalt flows."
```

## The trap

Calling every dark rock basalt. Gabbro is dark and cooled at depth. Obsidian is black and rich in silica. Look at the crystals first, then at the silica.

## Other ways to see it

```quarry-ways
- label: As a grid read backward
  text: Go from the rock to its history. Suppose granite lies bare on a hilltop. It most likely froze kilometers down, and the land has risen since and lost the rock that lay on top. A rhyolite in the next valley has much the same recipe, but it froze at the surface when it erupted. One row of the grid holds both rocks, and the step from one column to the other is, as a rule, a depth of kilometers.
  visual:
    kind: value_rows
    params:
      headings:
      - Silica
      - Deep
      - Surface
      rows:
      - - High
        - granite
        - rhyolite
      - - Medium
        - diorite
        - andesite
      - - Low
        - gabbro
        - basalt
      focus: []
    caption: The recipe picks the row and the place of cooling picks the column. These are the usual names for common rocks, and rarer kinds are left out.
- label: As honey and water
  text: '**Viscosity** is how strongly a fluid resists flowing. Honey has more of it than water. The more silica a melt holds, the more of its tetrahedra link into chains and webs, and the more stiffly it flows. Cooling makes it stiffer too. Now add gas. Most magmas hold water and other gases in solution, and these form bubbles as the magma rises. In runny basalt most bubbles rise and escape, and the lava usually pours out. In stiff magma more bubbles are trapped, the pressure builds, and the magma can burst into ash.'
- label: As a history in two chapters
  text: Some rocks hold large crystals set in a fine-grained mass, a texture called **porphyritic**. The usual history has two chapters. In the first the magma sat at depth and a few crystals grew large. In the second it rose to the surface or close to it, and the melt left between them froze quickly. Other histories can give the same look, such as two magmas that mixed.
```

## Ways to say and write it

```quarry-forms
words: crystal size hints at how fast it cooled, and silica tells what it was made of
sentence: A rock with visible crystals and 48% silica is usually a gabbro, and the same melt cooled at the surface is usually a basalt.
math:
- silica in % = [[mass of SiO_{2}|mass of rock]] · 100%
- 'mafic: 45% to under 52%; intermediate: 52% to 63%; felsic: over 63%'
analogy: Bread and crackers come from nearly the same dough. The baking makes the difference.
```

## Strategy

```quarry-strategy
title: Naming an igneous rock
steps:
- Texture first.
- Then the silica content or the minerals.
- Then read the grid.
flow:
- ask: Can you see crystals all through the rock?
  "yes": 'Intrusive. By silica: granite, diorite, gabbro, or peridotite under 45%.'
  "no": Go on.
- ask: Is it glass?
  "yes": 'Volcanic glass: obsidian if it is solid and rich in silica, pumice if it is a pale froth. Both froze too fast for most crystals.'
  "no": Go on.
- ask: Are there large crystals in a fine mass?
  "yes": Porphyritic. The fine mass froze fast, most often at the surface, so name it by its silica as you would a lava.
  "no": 'Extrusive and fine-grained. By silica: rhyolite, dacite, andesite or basalt.'
```

## Going further

```quarry-parts
- title: The rock cycle
  plain: Rock does not stay one kind forever. The **rock cycle** is the set of paths by which one kind of rock turns into another. Melting and freezing make igneous rock. Breaking down and burying make sedimentary rock. Heat and pressure without melting make metamorphic rock.
  facts:
  - Any kind can take any path. Granite may melt again, or be squeezed into metamorphic rock, or crumble into sand.
  - Heat from inside Earth and the moving plates drive the deep part. The Sun and gravity, through rain, ice and rivers, drive the part at the surface.
  visual:
    kind: mermaid
    params:
      title: One way around the rock cycle
      source: |-
        flowchart TD
          A[Magma] -->|cools| B[Igneous rock]
          B -->|weathers| S[Sediment]
          S -->|hardens| C[Sedimentary rock]
          C -->|heat, pressure| D[Metamorphic rock]
    caption: Weathering makes loose sediment, and burial hardens it into sedimentary rock. If metamorphic rock melts, the path begins again at the top.
- title: Three ways to melt a rock
  plain: The mantle is solid, so something has to change before it melts. Three changes do it, and each belongs to certain places.
  facts:
  - 'Less pressure: under a ridge or a hot spot, hot mantle rises, the squeeze on it eases, and it begins to melt although it gets no hotter. This is **decompression melting**.'
  - 'Added water: above a sinking slab, water that leaves the slab lowers the melting temperature of the hot mantle. This is **flux melting**.'
  - 'Added heat: hot magma that collects in the crust of a continent can melt some of the rock around it, and the new melt is often rich in silica.'
- title: Crystals form in order
  plain: A magma does not freeze all at once, as water does at 0 °C. It freezes over a range of several hundred degrees, and each mineral has its turn. The usual order, for a magma that starts out mafic, is **Bowen's reaction series**. Few magmas run through all of it, because the recipe, the water and the pressure decide which minerals form. In the picture, minerals at the top form first, near 1,200 °C, and those at the bottom last, near 700 °C.
  facts:
  - 'Left branch, the dark minerals: olivine, then pyroxene, amphibole and black mica (biotite). In that order their tetrahedra share more and more corners.'
  - 'Right branch, the pale mineral plagioclase feldspar: it changes smoothly from calcium-rich to sodium-rich.'
  - If early crystals separate from the melt, for example by sinking, the melt that is left has a new recipe. This is **fractional crystallization**. The early crystals usually hold less silica than the melt, so the melt that is left holds more, and dark magma can give rise to paler rock.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          A[Olivine] --> B[Pyroxene]
          B --> C[Amphibole]
          C --> D[Biotite mica]
          D --> G[K feldspar]
          E[Plagioclase, Ca] --> F[more Ca than Na]
          F --> H[more Na than Ca]
          H --> I[Plagioclase, Na]
          I --> G
          G --> J[Quartz]
    caption: Bowen's reaction series, hottest at the top. Two branches run side by side and meet at potassium feldspar and quartz. Pale mica (muscovite) forms near the end as well.
- title: Volcanoes and what they threaten
  plain: Runny lava spreads far and builds a **shield volcano**, wide and gently sloped, such as Mauna Loa in Hawaii. Stiffer lava and layers of ash pile up into a steep **stratovolcano**, such as Mount St. Helens. The steep ones explode more often, because stiff magma traps gas. A shield volcano has dangers of its own, such as fast lava and blasts where magma meets water.
  facts:
  - A **pyroclastic flow** is a cloud of hot gas, ash and broken rock that races along the ground, often faster than 100 km/h.
  - A **lahar** is a mudflow of water, volcanic ash and rock of every size. It can follow a river valley for tens of kilometers.
  - A **caldera** is a wide basin that forms when the ground falls in above a magma chamber that has lost much of its magma.
```

## Common mistakes

```quarry-counter
- wrong: The hottest magma makes the most violent eruptions.
  why: Basalt is the hottest common magma and the runniest, so its gas slips away.
  right: Cooler magma rich in silica is stiff and traps gas, and it explodes more often.
- wrong: Granite and rhyolite differ because they come from different magmas.
  why: Their silica and their minerals can be the same.
  right: 'They differ in cooling: granite slowly at depth, rhyolite fast at the surface.'
```

## Tips

- Learn the grid as three pairs: granite and rhyolite, diorite and andesite, gabbro and basalt.
- Mafic comes from magnesium and ferrum, the Latin word for iron. Felsic comes from feldspar and silica.
- Holes left by gas bubbles mean the rock froze at or near the surface.

## Reminders

```quarry-remind
- skill: Earth's interior and plate motion
  text: Under a ridge the mantle melts because its pressure drops. Above a sinking slab it melts because water gets in.
- skill: Weight percent
  text: "10 g of silica in 25 g of rock is [[10|25]] · 100% = 40%."
```

## Practice ladder

```quarry-ladder
- id: geology/plate-tectonics-and-earth-materials/igneous-rocks-magma-and-volcanism/ladder/rung-1-pale-and-fine
  title: 'Rung 1: pale and fine'
  q: A pale rock has crystals too small to see and 74% silica. Name it and its twin from the depths.
  steps:
  - do: 'No visible crystals: extrusive. 74% silica: felsic.'
    because: "74% is over 63%."
  - do: Felsic and extrusive, with more than about 70% silica, is rhyolite. Its slowly cooled twin is granite.
    because: They share a row of the grid.
  a: Rhyolite; its twin is granite.
  check: "74% is over 63%, and over 70%, the rough line between dacite and rhyolite. Granite stands in the same row, in the column of slow cooling."
- id: geology/plate-tectonics-and-earth-materials/igneous-rocks-magma-and-volcanism/ladder/rung-2-a-black-glass
  title: 'Rung 2: a black glass'
  q: Obsidian is black and holds about 75% silica. Is it mafic? How did it cool?
  steps:
  - do: "75% is over 63%, so it is felsic."
    because: The silica content decides the family. The black comes from tiny specks and traces of iron, spread through the glass.
  - do: It is glass, so it cooled too fast for crystals, or was too stiff for them to grow.
    because: In a stiff melt atoms move slowly and do not reach a crystal in time.
  a: No, it is felsic. It most likely cooled fast, at or near the surface, as a melt too stiff for crystals to grow.
  check: "75% is far above 63%, whatever the color. A glass with no crystals, even under a lens, fits fast cooling."
- id: geology/plate-tectonics-and-earth-materials/igneous-rocks-magma-and-volcanism/ladder/rung-3-two-sizes-of-crystal
  title: 'Rung 3: two sizes of crystal'
  q: A gray lava with 59% silica holds white feldspar crystals 5 mm long in a mass too fine to see. Name the rock and tell its most likely history.
  steps:
  - do: "59% lies between 52% and 63%: intermediate. The mass is fine: extrusive. So it is an andesite."
    because: The fine mass is what froze at the surface.
  - do: 'Large crystals in a fine mass: porphyritic.'
    because: Two sizes usually mean two speeds of cooling.
  - do: Most likely the magma first cooled slowly at depth and grew the feldspar. Then it erupted and the rest froze fast.
    because: The large crystals must be older, because the fine mass is packed around them.
  a: 'Porphyritic andesite: most likely slow cooling at depth, then an eruption.'
  check: 'Both words of the name fit. 59% and a lava: andesite. Large crystals in a fine mass: porphyritic. The large ones were there first, because the fine mass froze around them.'
- id: geology/plate-tectonics-and-earth-materials/igneous-rocks-magma-and-volcanism/ladder/rung-4-what-is-left-in-the
  title: 'Rung 4: what is left in the melt'
  q: A chamber holds 100 units of magma by mass, 50% of it silica. Then 25 units of early crystals, 40% silica, sink to the floor. What percentage of the melt that is left is silica? Has its family changed?
  steps:
  - do: 'Silica at the start: 0.50 · 100 = 50 units. Silica in the crystals: 0.40 · 25 = 10 units.'
    because: Mass of silica is its share times the total mass.
  - do: 'Silica left: 50 − 10 = 40 units, in 100 − 25 = 75 units of melt.'
    because: What sinks is gone from the melt.
  - do: '[[40|75]] ≈ 0.533, so 53.3%.'
    because: The share is the part divided by the new whole.
  a: About 53.3%. The melt has moved from mafic to intermediate.
  check: 'Put it back together: 0.533 · 75 + 0.40 · 25 ≈ 40 + 10 = 50 units of silica.'
```

## Flash cards

```quarry-flash
- id: geology/plate-tectonics-and-earth-materials/igneous-rocks-magma-and-volcanism/flash/intrusive
  q: intrusive
  a: Said of igneous rock that froze under the ground. As a rule it cooled slowly and has crystals you can see.
- id: geology/plate-tectonics-and-earth-materials/igneous-rocks-magma-and-volcanism/flash/extrusive
  q: extrusive
  a: Said of igneous rock that froze at the surface. As a rule it cooled fast, so most of its crystals are too small to see, or it is glass.
- id: geology/plate-tectonics-and-earth-materials/igneous-rocks-magma-and-volcanism/flash/magma
  q: magma
  a: Melted rock under the ground. Once it comes out it is lava.
- id: geology/plate-tectonics-and-earth-materials/igneous-rocks-magma-and-volcanism/flash/what-does-the-size-of-the
  q: What does the size of the crystals in an igneous rock tell you?
  a: 'As a rule, how fast it cooled: large crystals slowly at depth, tiny ones or glass fast at the surface.'
- id: geology/plate-tectonics-and-earth-materials/igneous-rocks-magma-and-volcanism/flash/porphyritic
  q: porphyritic
  a: Large crystals set in a fine-grained mass, usually from slow cooling followed by fast cooling.
- id: geology/plate-tectonics-and-earth-materials/igneous-rocks-magma-and-volcanism/flash/name-the-three-changes-that-melt
  q: Name the three changes that melt rock.
  a: Less pressure, added water, added heat.
- id: geology/plate-tectonics-and-earth-materials/igneous-rocks-magma-and-volcanism/flash/fractional-crystallization
  q: fractional crystallization
  a: Early crystals separate from a melt and leave it with a new recipe. The melt that is left usually holds more silica than before.
- id: geology/plate-tectonics-and-earth-materials/igneous-rocks-magma-and-volcanism/flash/pyroclastic-flow
  q: pyroclastic flow
  a: A cloud of hot gas, ash and broken rock that races along the ground.
```
