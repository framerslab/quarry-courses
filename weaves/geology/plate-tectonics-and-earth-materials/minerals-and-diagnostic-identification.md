---
id: "6ae7afc2-b789-5c9d-ac8c-8a589a76ca2d"
slug: minerals-and-diagnostic-identification
title: Minerals and crystal identification
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/plate-tectonics-and-earth-materials/minerals-and-diagnostic-identification
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Minerals and crystal identification

## In plain words

Look closely at a piece of granite. It is speckled: glassy gray grains, pink or white blocks, black flakes. The rock is a mixture, and each kind of grain in it is a **mineral**. Think of a wall: the wall is the rock, and the bricks are the minerals. A mineral has a recipe of atoms, fixed within limits, packed in one repeating pattern, and that pattern decides how it behaves. So you can name a mineral by what it does: what it scratches, how it breaks, the color of its powder, how heavy it feels for its size. The color you see first is the weakest clue of all, because a trace of something else can change it.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: 'Mohs hardness: minerals and tools'
    data:
      values:
      - item: Gypsum
        h: 2
      - item: Calcite
        h: 3
      - item: Copper
        h: 3.5
      - item: Glass
        h: 5.5
      - item: Quartz
        h: 7
      - item: Diamond
        h: 10
    mark: bar
    encoding:
      x:
        field: item
        type: nominal
        sort: null
        title: Mineral or tool
      "y":
        field: h
        type: quantitative
        title: Hardness
caption: Each item scratches everything to its left. A copper coin, taken as 3.5, scratches calcite, and glass, 5.5, scratches both.
```

![Mohs hardness: minerals and tools. Hardness by Mineral or tool. Gypsum 2, Calcite 3, Copper 3.5, Glass 5.5, Quartz 7 and Diamond 10.](./assets/diagrams/minerals-and-diagnostic-identification-picture-1.svg)

## Why it works

Every one of these tests reads the pattern of atoms. A scratch tears atoms loose, so hardness shows how tightly they hold on. Cleavage shows the planes across which few or weak ties run. Density shows how heavy the atoms are and how closely they are packed: galena holds lead, one of the heaviest common elements. Color can come from a few stray atoms in a million, which is why the same quartz may be clear, purple, pink or smoky. The pattern stays the same, so hardness, cleavage and streak hardly change.

## The rule

A mineral is a naturally occurring, inorganic solid with a definite chemical composition and an orderly arrangement of atoms. To identify one, test luster, streak, hardness, cleavage or fracture, and density ρ = [[m|V]]. Use color last.

## How to do it

1. Look at the luster: metallic or nonmetallic?
2. Find the hardness between two tools: what is the softest one that scratches the specimen, and the hardest one that it scratches?
3. Turn a freshly broken piece in the light and count the directions of flat, flashing break surfaces. The faces that a crystal grew do not count. If there are no flat breaks, look for curved hollows.
4. Drag it across the tile and read the streak.
5. If two names are left, measure the density, or use the special test for one of them.
6. Never taste a specimen. Some minerals are poisonous.

## Table

```quarry-table
head:
- Family
- Built on
- Examples
rows:
- - Silicates
  - SiO_{4} tetrahedra
  - quartz, feldspar, mica, olivine
- - Carbonates
  - CO_{3}
  - calcite, CaCO_{3}
- - Oxides
  - oxygen, mostly with a metal
  - hematite, Fe_{2}O_{3}; magnetite, Fe_{3}O_{4}
- - Sulfides
  - a metal with sulfur
  - pyrite, FeS_{2}; galena, PbS
- - Sulfates
  - SO_{4}
  - gypsum, CaSO_{4} · 2H_{2}O
- - Halides
  - chlorine, fluorine, bromine or iodine
  - halite, NaCl; fluorite, CaF_{2}
- - Native elements
  - one element alone
  - gold, copper, diamond, graphite
```

## Worked example

```quarry-example
id: geology/plate-tectonics-and-earth-materials/minerals-and-diagnostic-identification/example
title: Gold, or something else?
q: A yellow, metallic lump has a mass of 85 g. Lowered into a measuring cylinder, it raises the water from 40 cm³ to 57 cm³. It scratches glass, and its streak is greenish black. Is it gold?
steps:
- do: 'Volume: 57 − 40 = 17 cm³. Density: [[85|17]] = 5.0 g/cm³.'
  because: The lump pushes aside its own volume of water, and density is mass over volume.
- do: Gold is 19.3 g/cm³, so gold of this size would have a mass of 19.3 · 17 ≈ 328 g.
  because: Mass is density times volume. The lump has about a quarter of that.
- do: It scratches glass, so it is harder than 5.5. Gold, at about 2.5 to 3, would not.
  because: A mineral scratches what is softer than itself.
- do: 'Brassy color, density 5.0, harder than glass, greenish black streak: pyrite, FeS_{2}.'
  because: All four results fit pyrite and three of them rule out gold.
a: No. It is pyrite, with a density of 5.0 g/cm³.
check: "5.0 · 17 = 85 g, the measured mass. The streak alone settles it too: gold leaves a yellow streak."
```

## The trap

Naming a mineral by its color. Purple may be quartz, fluorite or apatite, and quartz may be clear, purple, pink or nearly black. Hardness, cleavage and streak come first.

## Other ways to see it

```quarry-ways
- label: As five questions
  text: 'Did nature make it? Is it solid? Is it inorganic, unlike sugar, wax or protein? Does it have a definite recipe? Are its atoms in an orderly, repeating pattern? Five times yes makes a mineral. The ice of a glacier passes. Volcanic glass fails the last question, because it froze too fast for a pattern to form. Bone fails the third: it is living tissue, a weave of protein stiffened with tiny crystals of calcium phosphate.'
- label: As linked building blocks
  text: 'Oxygen and silicon are the two most common elements in Earth''s crust. One silicon atom sits among four oxygen atoms that mark the corners of a small pyramid, the **silica tetrahedron**, SiO_{4}. Two tetrahedra can share a corner oxygen, and the more corners are shared, the farther the links can reach: none are shared in olivine, two in the chains of pyroxene, three in the sheets of mica, and all four in the frame of quartz and feldspar. Minerals built this way are the **silicates**. They make up more than 90% of the crust, the light rock that rose to the top as Earth sorted itself.'
  visual:
    kind: value_rows
    params:
      headings:
      - Linkage
      - Shared
      - O per unit
      rows:
      - - Single
        - "0"
        - "4"
      - - Chain
        - "2"
        - "3"
      - - Sheet
        - "3"
        - "2.5"
      - - Frame
        - "4"
        - "2"
      focus: []
    caption: 'The more corners each tetrahedron shares, the fewer oxygen atoms there are for each tetrahedron. Examples, from the top: olivine, pyroxene, mica, quartz. In mica, aluminum sits in some of the tetrahedra in place of silicon.'
- label: As one element in two patterns
  text: Diamond and graphite are both pure carbon. In diamond each atom is tied tightly to four neighbors, in all directions, and no other mineral can scratch it. In graphite the atoms make flat sheets with weak ties between them, so sheets rub off on paper as a pencil mark. The atoms are the same and the patterns differ, so they are two minerals.
```

## Ways to say and write it

```quarry-forms
words: density is mass divided by volume, and specific gravity is how many times as dense as water a thing is
sentence: A specimen of 85 grams that pushes up the water by 17 cubic centimeters has a density of 5.0 grams for each cubic centimeter.
math:
- ρ = [[m|V]]
- specific gravity = [[ρ|ρ_{water}]]
- oxygen atoms for each tetrahedron = 4 − [[shared corners|2]]
analogy: A doctor does not name an illness by the color of your coat. A few good tests settle it.
```

## Strategy

```quarry-strategy
title: Naming an unknown mineral
steps:
- Luster first.
- Then hardness against glass.
- Then cleavage, streak and one special test. The questions sort the common minerals named in this lesson, not every mineral there is.
flow:
- ask: Is the luster metallic?
  "yes": Use streak and density. Greenish black and 5.0 is pyrite, gray and 7.5 with cubes is galena, red-brown is hematite, black and strongly magnetic is magnetite.
  "no": Go on.
- ask: Does it scratch glass?
  "yes": 'Red-brown streak: hematite. No cleavage, clear or white, with curved hollows: quartz. Two directions near 90°, pale or pink: feldspar. The same two directions, dark green to black: pyroxene. Green and grainy: olivine.'
  "no": Go on.
- ask: Does it fizz in dilute acid?
  "yes": Calcite.
  "no": 'Red-brown streak: hematite. Then look at the breaks. Thin springy sheets: mica. Cubes: halite. Four directions: fluorite. None of these, and a fingernail scratches it: gypsum or talc.'
```

## Going further

```quarry-parts
- title: Hardness
  plain: '**Hardness** is how well a mineral resists being scratched. The **Mohs hardness scale** ranks ten minerals from 1 to 10. Each one scratches those below it and is scratched by those above it.'
  facts:
  - 'The ten: talc 1, gypsum 2, calcite 3, fluorite 4, apatite 5, orthoclase feldspar 6, quartz 7, topaz 8, corundum 9, diamond 10.'
  - 'Tools, with rough values: a fingernail 2.5, a copper coin 3.5, window glass 5.5, a steel nail 6.5. Metals and glass vary, so the exercises take these numbers as given.'
  - Wipe the mark with a cloth. A true scratch is a groove, and a line of powder wipes off.
  - 'Safety: wear eye protection, lay the glass flat on a table, and push the stone across it away from you, never toward a hand.'
- title: Cleavage and fracture
  plain: '**Cleavage** is the habit of splitting along flat planes, where the ties between atoms are weakest. A break that follows no such plane is a **fracture**.'
  facts:
  - Mica has one direction of cleavage, so it peels into thin sheets.
  - Halite, which is rock salt, has three directions at right angles, so it breaks into cubes.
  - Calcite has three directions that are not at right angles, so it breaks into slanted blocks.
  - Quartz has none. It breaks in smooth, curved hollows, as thick glass does. This is **conchoidal fracture**.
  visual:
    kind: value_rows
    params:
      headings:
      - Mineral
      - Planes
      - Angles
      rows:
      - - Mica
        - "1"
        - ""
      - - Halite
        - "3"
        - "90°"
      - - Calcite
        - "3"
        - not 90°
      - - Quartz
        - "0"
        - ""
      focus: []
    caption: Count the directions of splitting first, then judge the angles between them. One direction or none has no angle to judge.
- title: Luster and streak
  plain: '**Luster** is the way a surface reflects light. It is metallic, like a new coin, or nonmetallic: glassy, pearly, waxy or dull. **Streak** is the color of a mineral''s powder. You see it when you drag the specimen across an unglazed white tile.'
  facts:
  - Hematite, an iron oxide, may look black, silver or red. Its streak is red to red-brown whatever it looks like.
  - Pyrite looks like brass or gold. Its streak is greenish black.
  - The tile has a hardness near 6.5. A harder mineral scratches the tile and may leave no useful streak of its own.
- title: Density, acid and magnets
  plain: Some minerals look alike and differ in weight. Others give themselves away by one special reaction.
  facts:
  - 'Density in g/cm³: quartz 2.65, calcite 2.71, pyrite 5.0, galena 7.5, pure gold 19.3.'
  - '**Specific gravity** is a density divided by the density of water, 1.0 g/cm³. It has the same number as the density in g/cm³, and no unit.'
  - 'Acid: a drop of dilute hydrochloric acid makes calcite fizz, because carbon dioxide gas comes off. This belongs in a lab, with eye protection and a trained person who has cleared the specimen. Some sulfides give off a poisonous gas in acid, so never try it on an unknown stone by yourself.'
  - 'Magnet: magnetite, an iron oxide, pulls strongly on a magnet.'
```

## Common mistakes

```quarry-counter
- wrong: Volcanic glass, called obsidian, is a mineral, because it is natural, solid and rich in silica.
  why: Its atoms lie in no repeating pattern. The lava froze before they could line up.
  right: Obsidian is a glass and counts as a rock, not a mineral.
- wrong: Diamond, 10, is twice as hard as apatite, 5.
  why: The Mohs numbers are places in a line, like first and second in a race. They do not say how large the gaps are.
  right: Diamond scratches apatite. How much harder it is takes another kind of test, and the answer is far more than twice.
- wrong: A quartz crystal has flat sides, so quartz has cleavage.
  why: The sides are faces that the crystal grew. Cleavage shows only when a crystal breaks.
  right: Broken quartz has curved hollows and no flat planes.
```

## Tips

- Test a hidden or freshly broken spot. A weathered surface can be softer and have another color.
- Seen from every side, cleavage repeats: many small steps flash at the same moment, because they are parallel.
- Geologists differ about crystals made by living things, such as the calcite of a shell. Many of them count the calcite as a mineral, though not the whole shell.

## Reminders

```quarry-remind
- skill: Density
  text: 'Volume from water: the level after minus the level before.'
- skill: Earth's origin and geobiology
  text: The crust is the light rock that rose as Earth sorted itself, rich in silicon and oxygen.
```

## Practice ladder

```quarry-ladder
- id: geology/plate-tectonics-and-earth-materials/minerals-and-diagnostic-identification/ladder/rung-1-two-clear-crystals
  title: 'Rung 1: two clear crystals'
  q: Two clear crystals look the same, and both are named in this lesson. A copper coin (3.5) scratches the first, and it breaks into slanted blocks. The second scratches glass and breaks in curved hollows. Name them.
  steps:
  - do: 'The first is softer than 3.5 and has cleavage that is not at right angles: calcite.'
    because: Calcite has hardness 3 and three slanted directions.
  - do: 'The second is harder than 5.5 with conchoidal fracture: quartz.'
    because: Quartz has hardness 7 and no cleavage.
  a: The first is calcite, the second is quartz.
  check: In a lab, a drop of dilute acid makes the first fizz and leaves the second unchanged.
- id: geology/plate-tectonics-and-earth-materials/minerals-and-diagnostic-identification/ladder/rung-2-close-in-on-the-hardness
  title: 'Rung 2: close in on the hardness'
  q: A purple crystal scratches a copper coin (3.5), and glass (5.5) scratches the crystal. It splits cleanly in four directions. A chart says that fluorite does this and that apatite has no good cleavage. Which is it?
  steps:
  - do: 'Hardness: more than 3.5 and less than 5.5.'
    because: It scratches the coin (3.5) and is scratched by the glass (5.5).
  - do: On the scale that leaves fluorite, 4, and apatite, 5.
    because: They are the only two of the ten between 3.5 and 5.5.
  - do: 'Four clean directions of splitting: fluorite.'
    because: The cleavage separates the two that hardness left.
  a: Fluorite
  check: Fluorite has hardness 4, which lies between 3.5 and 5.5, and it splits in four directions. Purple was no help, because apatite can be purple too.
- id: geology/plate-tectonics-and-earth-materials/minerals-and-diagnostic-identification/ladder/rung-3-count-the-oxygen-in-a
  title: 'Rung 3: count the oxygen in a sheet'
  q: In the sheets of talc, each silica tetrahedron shares 3 of its 4 corner oxygens with neighbors. How many oxygen atoms do the linked tetrahedra hold for each silicon atom?
  steps:
  - do: 'One corner is not shared: it counts as 1 whole oxygen.'
    because: It belongs to this tetrahedron alone.
  - do: 'Three corners are shared: each counts as [[1|2]], so together 3 · [[1|2]] = 1.5.'
    because: A shared oxygen is split between two tetrahedra.
  - do: "1 + 1.5 = 2.5 oxygen atoms for each silicon atom."
    because: Add the whole and the half shares.
  a: "2.5, which is 5 oxygen atoms for every 2 silicon atoms"
  check: The rule 4 − [[3|2]] = 2.5 gives the same. With all 4 shared it gives 4 − 2 = 2, the formula of quartz, SiO_{2}.
- id: geology/plate-tectonics-and-earth-materials/minerals-and-diagnostic-identification/ladder/rung-4-from-minerals-to-a-rock
  title: 'Rung 4: from minerals to a rock'
  q: By volume, a granite is 30% quartz (2.65 g/cm³), 60% feldspar (2.60 g/cm³) and 10% black mica (3.00 g/cm³). What is the density of the rock?
  steps:
  - do: 'In 1 cm³ of rock: quartz 0.30 · 2.65 = 0.795 g, feldspar 0.60 · 2.60 = 1.560 g, mica 0.10 · 3.00 = 0.300 g.'
    because: Mass is volume times density, mineral by mineral.
  - do: "0.795 + 1.560 + 0.300 = 2.655 g in 1 cm³."
    because: The rock is the sum of its grains.
  a: About 2.66 g/cm³
  check: 'Do it again for 100 cm³: 30 · 2.65 + 60 · 2.60 + 10 · 3.00 = 79.5 + 156 + 30 = 265.5 g, which is 2.655 g for each cm³.'
```

## Flash cards

```quarry-flash
- id: geology/plate-tectonics-and-earth-materials/minerals-and-diagnostic-identification/flash/what-five-things-make-a-mineral
  q: What five things make a mineral?
  a: It is natural, inorganic and solid, with a definite composition and an orderly arrangement of atoms.
- id: geology/plate-tectonics-and-earth-materials/minerals-and-diagnostic-identification/flash/silica-tetrahedron
  q: silica tetrahedron
  a: One silicon atom among four oxygen atoms that mark the corners of a small pyramid.
- id: geology/plate-tectonics-and-earth-materials/minerals-and-diagnostic-identification/flash/fracture
  q: fracture
  a: A break that follows no plane of cleavage.
- id: geology/plate-tectonics-and-earth-materials/minerals-and-diagnostic-identification/flash/luster
  q: luster
  a: The way a mineral's surface reflects light, metallic or nonmetallic.
- id: geology/plate-tectonics-and-earth-materials/minerals-and-diagnostic-identification/flash/specific-gravity
  q: specific gravity
  a: A density divided by the density of water. It has no unit.
- id: geology/plate-tectonics-and-earth-materials/minerals-and-diagnostic-identification/flash/a-mineral-scratches-copper-and-glass
  q: A mineral scratches a copper coin (3.5), and glass (5.5) scratches the mineral. Between which two numbers is its hardness?
  a: Between 3.5 and 5.5.
```
