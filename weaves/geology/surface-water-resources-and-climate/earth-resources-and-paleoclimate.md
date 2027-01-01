---
id: cb1ba13d-15c5-5818-b7a2-2dcff3628346
slug: earth-resources-and-paleoclimate
title: Earth resources and paleoclimate
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/surface-water-resources-and-climate/earth-resources-and-paleoclimate
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Earth resources and paleoclimate

## In plain words

Earth is a slow sorter. Hot water, melted rock, rivers and living things each pick out some materials and leave others. Where they work long enough, something worth finding piles up. Copper is spread through ordinary rock at about 27 grams in every metric ton. Hot water in cracks can dissolve it from a huge volume of rock and drop it in a small one. Rock from which a metal can be dug at a profit is an **ore**. Sorting also keeps a record of past climate. Water made with the lighter kind of oxygen evaporates a little more readily. When that water is stacked on land as ice sheets, the sea is left richer in the heavier kind, and shells on the sea floor store the change.

## Picture

```quarry-visual
kind: stage_tiles
params:
  stages:
  - - Spread out
    - "27 ppm copper"
  - - Hot water
    - dissolves it
  - - It cools
    - copper drops out
  - - Ore
    - "4,400 ppm"
caption: 'Sorting by hot water: copper goes from 27 ppm in ordinary rock to about 4,400 ppm in ore. A ppm, or part per million, is a gram in a metric ton.'
```

![A calculation drawn in stages](./assets/diagrams/earth-resources-and-paleoclimate-picture-1.svg)

## Why it works

Sorting needs a difference to work on. Hot, salty water can hold far more dissolved metal than cool water, so it loads up at depth and drops its load where it cools. Dense grains settle where light ones are swept on. For oxygen the difference is weight. A water molecule with oxygen-18 has a mass of 20 where the common one has 18, about 11% more. The heavy one is slower to evaporate and quicker to rain out, so less of it reaches the polar snow. The ice sheets are therefore poor in oxygen-18, and what they lack stays in the sea.

## The rule

**Concentration factor** = [[share of the metal in the ore|its average share in the crust]], with both shares in the same unit. The share in the ore is its **grade**.
**Delta notation**: δ^{18}O = ([[R of the sample|R of the standard]] − 1) · 1,000, in parts per thousand, written ‰. R is the number of oxygen-18 atoms divided by the number of oxygen-16 atoms.
In shells from the deep sea floor, a higher δ^{18}O means more ice on land, colder deep water, or both.

## How to do it

1. Put both amounts in one unit: 1% = 10,000 ppm, and 1 ppm is 1 gram in a metric ton.
2. Divide the ore's grade by the crust's average for the concentration factor.
3. For δ^{18}O, divide the sample's R by the standard's, subtract 1, and multiply by 1,000.
4. Read the record: a high δ^{18}O in deep-sea shells points to an ice age, and a low one to a warm time.

## Worked example

```quarry-example
id: geology/surface-water-resources-and-climate/earth-resources-and-paleoclimate/example
title: How hard Earth worked for copper
q: Large copper deposits above old magma chambers average about 0.44% copper. Take 27 ppm as the average for the crust of the continents. Find the concentration factor, and the mass of ore that holds 1 metric ton of copper.
steps:
- do: "0.44% = 0.44 · 10,000 = 4,400 ppm."
  because: "1% is 1 in 100 and 1 ppm is 1 in 1,000,000, so 1% is 10,000 ppm."
- do: 'Factor: [[4,400|27]] ≈ 163.'
  because: Ore grade over crustal average, both in ppm.
- do: 'Ore for 1 ton of copper: [[1|0.0044]] ≈ 227 metric tons.'
  because: "0.44% as a decimal is 0.0044, and ore · 0.0044 = 1 ton."
a: |-
  About 163 times the crustal average
  About 227 metric tons of ore for each ton of copper
check: "27 ppm · 163 ≈ 4,400 ppm, and 227 · 0.0044 ≈ 1.0. In ordinary rock at 27 ppm the same ton would be spread through 1,000,000 ÷ 27 ≈ 37,000 tons, and 37,000 ÷ 227 ≈ 163."
```

## The trap

Dividing numbers in different units. 0.44 ÷ 27 looks like a tiny factor, but the 0.44 is in percent and the 27 in ppm. Turn the percent into ppm first: 4,400 ÷ 27 ≈ 163.

## Other ways to see it

```quarry-ways
- label: By who did the sorting
  text: Every ore has a sorter behind it. Ask what moved the metal and what made it stop. Hot water stops carrying copper when it cools or meets different rock. In a cooling magma chamber heavy crystals sink and form layers. A river drops gold where it slows, since gold is far denser than sand. Warm tropical rain washes most other things out of the soil and leaves aluminum and iron behind.
  visual:
    kind: value_rows
    params:
      headings:
      - Sorter
      - What it gathers
      rows:
      - - Hot water
        - copper, gold
      - - Cooling magma
        - chromium
      - - Rivers
        - gold in gravel
      - - Tropical rain
        - aluminum
      focus: []
    caption: Four sorters and a metal that each one gathers.
- label: By how many times richer
  text: Put the ore beside ordinary rock and ask how many times richer it is. Iron is common, about 4% of the upper crust, so an iron ore is typically only some 10 times richer. Gold is a few thousandths of a gram in a ton, so a gold ore is typically hundreds or thousands of times richer. As a rule a rarer metal needs more sorting. Its price and the cost of digging count as well.
- label: As a bag of marbles
  text: 'Fill a bag with white and blue marbles, mostly white. Each time you scoop, the whites slip out a little more often. Put the scoops in a freezer and do not return them: the bag gets bluer. Pour the scoops back and the bag is as it was. The bag is the sea, blue is heavy oxygen, and the freezer is the ice sheets.'
```

## Ways to say and write it

```quarry-forms
words: The concentration factor is how many times richer the ore is than ordinary rock.
sentence: During an ice age the shells on the deep sea floor hold more oxygen-18 than they do in a warm time.
math:
- factor = [[ore grade|crustal average]]
- δ^{18}O = ([[R of the sample|R of the standard]] − 1) · 1,000
analogy: An ore body is a drawer where Earth has put one kind of thing away; ordinary rock is the untidy room.
```

## Strategy

```quarry-strategy
title: Could this place hold an ordinary oil field?
steps:
- 'An ordinary field needs four things together: a source rock, enough heat, a reservoir rock, and a seal that closes it off. Gas made by microbes, and oil that never left its source rock, follow other rules.'
- One missing thing is enough to say no. All four together only make the place worth a closer look.
flow:
- ask: Is there a source rock, a mud rock rich in buried life, that has been hot enough for long enough?
  "yes": Go on.
  "no": No oil was made.
- ask: Is there a porous and permeable rock that the oil could reach?
  "yes": Go on.
  "no": There is no reservoir to pump from.
- ask: Does a layer that blocks oil close that rock off, as an arch, a fault or a wedge of clay can?
  "yes": 'The place is worth a closer look: oil or gas may be there.'
  "no": Oil would have risen and leaked away.
```

## Going further

```quarry-parts
- title: Ore, resources and reserves
  plain: Whether rock is ore depends on money as well as on metal. The same rock can be ore in a year of high prices and waste in a year of low ones.
  facts:
  - A **resource** is a deposit that could be worth extracting now or may be one day.
  - A **reserve** is the part of it that could be extracted at a profit today, with today's prices and methods.
  - 'So reserves can grow while a mine is being dug: a higher price or a cheaper method moves rock from resource to reserve, and a new find can add more.'
  - Batteries, magnets and wires lean on a few metals. Lithium gathers in salty water under dry basins and in some coarse granites, and copper gathers above old magma chambers.
  visual:
    kind: value_rows
    params:
      headings:
      - Part
      - Known to exist
      - Pays today
      rows:
      - - Reserve
        - "yes"
        - "yes"
      - - Rest of it
        - yes or likely
        - no, or unknown
      focus:
      - 1
    caption: Reserves are the part of the resource that is known to pay at today's prices.
- title: Energy from buried life and hot rock
  plain: Coal is made of plants that sank in swamps. Most oil and much natural gas come from tiny water life buried in mud, on sea floors and in lakes. Burial heats the mud, and over millions of years the heat turns its remains into oil, or into gas if it gets hotter. Some gas is made by microbes at low heat.
  facts:
  - Oil and gas are lighter than the water that fills the rock around them, so they rise until something stops them.
  - They stop under a **seal**, a layer such as shale or salt that they cannot get through. The porous rock beneath it, full of oil or gas, is the **reservoir**.
  - The seal must close over the top, as an arch of folded rock does, or the oil slips out at the side. A shape that holds it is a **trap**.
  - Where hot rock lies near the surface, hot water or steam can turn a turbine. That is **geothermal** energy, and it burns nothing.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Source rock
        - life in mud
      - - Heat
        - makes oil, gas
      - - Reservoir
        - holds it
      - - Seal and trap
        - stop it rising
    caption: 'Four things in a row: miss one and there is no ordinary oil field.'
- title: Two archives of past climate
  plain: Snow on an ice sheet packs into ice and shuts small bubbles of air inside. On the sea floor, shells settle in layers. Drill down through either and you go back in time.
  facts:
  - Bubbles hold old air itself. Over the 800,000 years before the industrial age its carbon dioxide stayed between about 174 and 299 ppm, low in ice ages and high in warm times. The world average in 2024 was about 423 ppm. In air, ppm counts molecules in a million, not grams in a ton.
  - The shells in the picture hold about 3.2‰ today and held about 5.0‰ some 20,000 years ago, near the coldest part of the last ice age.
  - The ice itself reads the other way. Colder air rains out its heavy water sooner, so the snow of cold times has a lower δ^{18}O.
  visual:
    kind: vega_lite
    params:
      spec:
        title: δ18O in deep-sea shells (‰)
        data:
          values:
          - ka: 0
            d: 3.23
          - ka: 10
            d: 3.52
          - ka: 20
            d: 4.99
          - ka: 30
            d: 4.62
          - ka: 40
            d: 4.55
          - ka: 50
            d: 4.34
          - ka: 60
            d: 4.6
          - ka: 70
            d: 4.32
          - ka: 80
            d: 3.9
          - ka: 90
            d: 4.06
          - ka: 100
            d: 3.81
          - ka: 110
            d: 4.04
          - ka: 120
            d: 3.27
          - ka: 130
            d: 3.67
          - ka: 140
            d: 4.98
          - ka: 150
            d: 4.75
          - ka: 160
            d: 4.69
          - ka: 170
            d: 4.5
          - ka: 180
            d: 4.39
          - ka: 190
            d: 4.28
          - ka: 200
            d: 3.53
          - ka: 210
            d: 3.57
          - ka: 220
            d: 3.98
          - ka: 230
            d: 4.3
          - ka: 240
            d: 3.44
          - ka: 250
            d: 4.5
          - ka: 260
            d: 4.46
          - ka: 270
            d: 4.51
          - ka: 280
            d: 4.14
          - ka: 290
            d: 4.1
          - ka: 300
            d: 4.02
          - ka: 310
            d: 3.8
          - ka: 320
            d: 3.66
          - ka: 330
            d: 3.3
          - ka: 340
            d: 4.6
          - ka: 350
            d: 4.67
          - ka: 360
            d: 4.54
          - ka: 370
            d: 4.36
          - ka: 380
            d: 4.19
          - ka: 390
            d: 3.96
          - ka: 400
            d: 3.32
          - ka: 410
            d: 3.15
          - ka: 420
            d: 3.77
        mark: line
        encoding:
          x:
            field: ka
            type: quantitative
            title: Thousands of years ago
          "y":
            field: d
            type: quantitative
            title: δ18O (‰)
            scale:
              domain:
              - 3
              - 5.2
    caption: Real data, one point for each 10,000 years, from the average of 57 sea-floor records by Lisiecki and Raymo (2005). The values are measured against a standard called VPDB. Today is at the left. High points to an ice age.
```

## Common mistakes

```quarry-counter
- wrong: Reserves are all the metal that is left in the ground.
  why: A reserve counts only what pays to extract today. Much more metal lies in rock that is too poor, too deep or undiscovered.
  right: Reserves are a working stock that changes with prices, methods and new finds.
- wrong: Shells with a high δ^{18}O grew in a warm world, because warmth evaporates more water.
  why: Evaporated water that rains back into the sea changes nothing for the ocean as a whole. The lasting change comes from light water kept on land as ice, and cold deep water raises the number in the shells further.
  right: In the deep-sea record a high δ^{18}O points to more ice on land, colder deep water or both. A second clue to the temperature tells the two apart.
- wrong: Oil lies in underground lakes.
  why: It fills the gaps between grains and the cracks of a rock, as groundwater does.
  right: A reservoir is a porous, permeable rock with oil in its gaps.
```

## Tips

- By weight, 1 ppm = 1 gram in a metric ton, and 1% = 10,000 ppm.
- Deep-sea shells: heavy means icy.
- For any ore, ask two things: what moved the metal, and what made it stop?

## Reminders

```quarry-remind
- skill: Weathering, soils, and sediments
  text: Weathering of silicate rocks takes CO_{2} out of the air and sends it to the sea as dissolved bicarbonate, where shells lock it into limestone.
- skill: Glaciers, deserts, and coasts
  text: When ice sheets grow, sea level falls and the sea is left richer in oxygen-18. When they melt, both shifts reverse.
- skill: Groundwater and Darcy's law
  text: Porosity is space and permeability is ease of flow. An oil reservoir needs both, as an aquifer does.
```

## Practice ladder

```quarry-ladder
- id: geology/surface-water-resources-and-climate/earth-resources-and-paleoclimate/ladder/rung-1-a-common-metal
  title: 'Rung 1: a common metal'
  q: The upper crust is 3.92% iron. A rich iron ore is 62% iron. Find the concentration factor.
  steps:
  - do: Both amounts are in percent, so they can be divided as they stand.
    because: The units have to match, and here they do.
  - do: '[[62|3.92]] ≈ 15.8.'
    because: Ore grade over crustal average.
  a: About 16
  check: "3.92 · 15.8 ≈ 61.9, close to 62."
- id: geology/surface-water-resources-and-climate/earth-resources-and-paleoclimate/ladder/rung-2-rock-for-a-ring
  title: 'Rung 2: rock for a ring'
  q: An ore holds 2 grams of gold in each metric ton, and the mill recovers 90% of it. How much ore goes into a ring with 5 grams of gold? If the crust averages 0.002 ppm, what is the concentration factor?
  steps:
  - do: 'Recovered: 0.90 · 2 = 1.8 grams from each ton.'
    because: A tenth of the gold stays in the waste.
  - do: 'Ore: [[5|1.8]] ≈ 2.8 metric tons.'
    because: Grams needed over grams from each ton.
  - do: 'Factor: 2 grams in a ton is 2 ppm, and [[2|0.002]] = 1,000.'
    because: A metric ton is 1,000,000 grams, so 1 gram in a ton is 1 ppm.
  a: |-
    About 2.8 metric tons of ore
    A factor of 1,000
  check: "2.8 tons · 1.8 grams a ton = 5.04 grams, close to 5. And 0.002 · 1,000 = 2 ppm."
- id: geology/surface-water-resources-and-climate/earth-resources-and-paleoclimate/ladder/rung-3-a-shell-against-a-standard
  title: 'Rung 3: a shell against a standard'
  q: A laboratory's standard has R = 0.002000. A shell has R = 0.002007. Find δ^{18}O of the shell. Is the shell richer or poorer in oxygen-18 than the standard?
  steps:
  - do: '[[0.002007|0.002000]] = 1.0035.'
    because: Divide the sample's R by the standard's.
  - do: (1.0035 − 1) · 1,000 = 3.5.
    because: The difference is small, so it is written in parts per thousand.
  - do: "3.5 is positive, so the shell is richer."
    because: A sample equal to the standard would give 0.
  a: δ^{18}O = 3.5‰, richer in oxygen-18
  check: "3.5 parts per thousand of 0.002000 is 0.000007, the difference between the two values of R."
- id: geology/surface-water-resources-and-climate/earth-resources-and-paleoclimate/ladder/rung-4-how-low-was-the-sea
  title: 'Rung 4: how low was the sea?'
  q: Deep-sea shells had δ^{18}O near 5.0‰ in the last ice age and have 3.2‰ today. Suppose that 1.0‰ of the difference came from ice on land and the rest from colder deep water, and that the sea stood 125 m lower then. At an earlier time the ice part of the shift was 0.4‰. About how much lower was the sea then?
  steps:
  - do: 'Whole shift: 5.0 − 3.2 = 1.8‰, of which 1.8 − 1.0 = 0.8‰ is from cold water.'
    because: Shells record both the water's oxygen and its temperature, so the two parts have to be pulled apart.
  - do: 'Ice alone: 125 m goes with 1.0‰.'
    because: Water stacked on land as ice lowers the sea and leaves it heavier at the same time.
  - do: "0.4 · 125 = 50 m."
    because: Assume the two change in proportion.
  a: About 50 m lower
  check: "0.4‰ is two fifths of 1.0‰, and two fifths of 125 m is 50 m. Using the whole 1.8‰ would have been a mistake, because the part that comes from cold water says nothing about how much ice there was."
- id: geology/surface-water-resources-and-climate/earth-resources-and-paleoclimate/ladder/rung-5-when-the-price-falls
  title: 'Rung 5: when the price falls'
  q: A deposit holds 40 million metric tons of rock with 0.50% copper. A mill would recover 85% of the copper. All costs together come to 30 dollars for each ton of rock, and everything else that a mine needs is in place. Is the rock a reserve when copper sells for 9,000 dollars a ton? When it sells for 6,500?
  steps:
  - do: 'Copper recovered from 1 ton of rock: 0.0050 · 0.85 = 0.00425 tons.'
    because: The grade as a decimal, times the share that is recovered.
  - do: 'At 9,000 dollars: 0.00425 · 9,000 = 38.25 dollars for each ton of rock.'
    because: That is more than the 30 dollars it costs.
  - do: 'At 6,500 dollars: 0.00425 · 6,500 ≈ 27.63 dollars.'
    because: That is less than the 30 dollars it costs.
  a: |-
    At 9,000 dollars: yes, it is a reserve.
    At 6,500 dollars: no. The 200,000 tons of copper are there all the same, as a resource.
  check: "0.0050 · 40 million = 200,000 tons of copper. The price at which it breaks even is 30 ÷ 0.00425 ≈ 7,059 dollars, which lies between the two."
```

## Flash cards

```quarry-flash
- id: geology/surface-water-resources-and-climate/earth-resources-and-paleoclimate/flash/write-0-03-in-ppm
  q: Write 0.03% in ppm.
  a: "300 ppm, because 1% = 10,000 ppm."
- id: geology/surface-water-resources-and-climate/earth-resources-and-paleoclimate/flash/what-turns-a-resource-into-a
  q: What turns a resource into a reserve without any new rock being found?
  a: A higher price or a cheaper method, so that extracting it pays.
- id: geology/surface-water-resources-and-climate/earth-resources-and-paleoclimate/flash/why-is-the-sea-richer-in
  q: Why is the sea richer in oxygen-18 during an ice age?
  a: Water with light oxygen evaporates a little more readily, and during an ice age it is kept on land as ice.
- id: geology/surface-water-resources-and-climate/earth-resources-and-paleoclimate/flash/what-four-things-does-an-oil
  q: What four things does an ordinary oil field need?
  a: A source rock, enough heat, a reservoir rock, and a seal that closes over a trap.
```
