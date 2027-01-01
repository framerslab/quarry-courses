---
id: dd9be1e1-1077-5a0b-80fc-753b346a5118
slug: overview
title: Surface water, resources, climate
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/surface-water-resources-and-climate
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - mass-wasting-rivers-and-deltas
  - floods-and-recurrence-intervals
  - glaciers-deserts-and-coasts
  - groundwater-aquifers-and-darcys-law
  - aquifers-wells-and-overpumping
  - earth-resources-and-paleoclimate
  - ice-age-cycles-and-the-carbon-thermostat
---

# Surface water, resources, climate

## The story

This unit follows water and ice over the land, under it, and through the climate of the past. It starts on a hillside, where gravity and friction decide what stays up, and follows the loose rock down rivers to deltas. Then it puts numbers on floods, reads the marks left by ice, wind and waves, and goes underground, where Darcy's law tells how fast water creeps through sand and what a well can take. It ends with Earth as a sorter: how metals become ore, how shells and ice keep a record of old climates, and what times the ice ages and steadies the climate over millions of years.

## In picture-book words

```quarry-eli5
text: |-
  Build a steep hill in a sandbox and turn on a garden hose at the top. Some of the hill slides down in a lump. The water cuts a channel, carries sand along, and drops it in a fan where the ground goes flat. Hillsides and rivers work like that. On Earth one storm can do as much, and thousands of years of storms shape whole valleys.

  Now look at where the rest of the water went. It soaked in. Dig a hole beside the hill and water seeps into it, slowly in fine sand and quickly in gravel. That is groundwater, and your hole is a well.

  The sandbox sorts things too: pebbles stay near the top and fine sand travels far. Earth sorts metals in the same patient way until some rock is worth mining. When it is cold it also stacks water on land as ice, and that leaves a mark in the sea that we can read today.
visual:
  kind: mermaid
  params:
    title: Where rain and snow go
    source: |-
      flowchart TD
        A[Rain and snow] --> B[Rivers and ice]
        A --> C[Groundwater]
        B --> D[The sea]
        C --> D
  caption: Some water runs over the land and some soaks through it. Much of both goes back to the sea, and some turns to vapor on the way.
```

## The plan

```quarry-plan
know:
- 'A slope fails when what pulls it down is more than what holds it: F_{S} < 1.'
- Discharge is Q = A · v. While the flow is steady and no water joins or leaves, A · v stays the same along a river.
- A T-year flood has a chance of 1 ÷ T in every year.
- Ice leaves its load unsorted. Water, wind and waves sort by grain size.
- Porosity is space, permeability is ease of flow, and groundwater goes from high head to low head.
- Positive feedback makes a change larger, negative feedback makes it smaller.
rebuild:
- The recurrence interval. Rebuild it from the N + 1 gaps that N peaks leave.
- The speed of groundwater, v = q ÷ n. Rebuild it from the idea that the water has only the gaps to use.
- The factor of 40 under a coast. Rebuild it by balancing a fresh column against a salt one.
- The feedback rule. Rebuild it from total = first change + f · total.
sheet:
- F_{S} = [[resisting force|driving force]]
- 'T = [[1|P]], from a record T ≈ [[N + 1|m]]; at least one in n independent years: 1 − (1 − P)^{n}'
- Wave base = [[L|2]]
- q = K · i, Q = K · i · A, v = [[q|n]]
- V = S_{y} · A · s
- Concentration factor = [[ore grade|crustal average]], with 1% = 10,000 ppm
- δ^{18}O = ([[R of the sample|R of the standard]] − 1) · 1,000
- ΔT = [[ΔT_{0}|1 − f]]
devices:
- Water slows, load drops, the fastest sinkers first.
- Cut bank outside, point bar inside.
- Porosity stores, permeability delivers.
- Near the sea, 1 up means 40 down.
- 'Deep-sea shells: heavy means icy.'
```

## Refreshers

```quarry-refresh
id: geology/surface-water-resources-and-climate/refresh/slope-as-rise-over-run
title: Slope as rise over run
plain: 'The slope of a line or a hillside is how far it goes up divided by how far it goes across: slope = [[rise|run]]. A path that climbs 3 m while you walk 12 m across has slope 3 ÷ 12 = 0.25.'
why: Dividing by the run gives the climb for one step across, so a short steep path and a long one can be compared.
steps:
- 'The problem: a stream drops from 84 m to 80 m above the sea over 200 m. Find its slope.'
- 'Find the drop: 84 − 80 = 4 m.'
- 'Divide by the distance across: 4 ÷ 200 = 0.02.'
- 'Check: 0.02 · 200 = 4 m.'
tryit:
- id: geology/surface-water-resources-and-climate/refresh/slope-as-rise-over-run/try/a-ramp-rises-1-5-m
  q: A ramp rises 1.5 m over 6 m. What is its slope?
  a: "0.25, because 1.5 ÷ 6 = 0.25."
- id: geology/surface-water-resources-and-climate/refresh/slope-as-rise-over-run/try/a-slope-of-0-004-runs
  q: A slope of 0.004 runs for 500 m. How far does it drop?
  a: "2 m, because 0.004 · 500 = 2."
counter:
- wrong: A slope has the unit meters.
  why: A rise in meters over a run in meters cancels the unit.
  right: A slope is a plain number, the same in feet as in meters.
tips:
- Rise on top, run at the bottom.
- Put both lengths in the same unit first.
visual:
  kind: triangle
  params:
    hi:
    - opp
    - adj
    labels:
      opp: rise 3
      adj: run 4
      hyp: length 5
  caption: Rise 3 over run 4 is a slope of 0.75. The slanted side, 5 long, is not needed.
```

```quarry-refresh
id: geology/surface-water-resources-and-climate/refresh/multiplying-amounts-with-their-units
title: Multiplying amounts with their units
plain: Units multiply as numbers do. Meters times meters is square meters, m². Times meters again it is cubic meters, m³. A flow in m³ a second times seconds gives m³, because the seconds cancel.
why: 'A unit is a factor: 3 m is 3 times one meter. So 3 m · 2 m is 6 times a meter times a meter, which is 6 m².'
steps:
- 'The problem: water runs at 0.02 m³ a second. How much comes in an hour?'
- An hour is 60 · 60 = 3,600 seconds.
- "0.02 m³ a second · 3,600 seconds = 72 m³."
- 'Check: 72 ÷ 3,600 = 0.02.'
tryit:
- id: geology/surface-water-resources-and-climate/refresh/multiplying-amounts-with-their-units/try/a-tank-is-5-m-long
  q: A tank is 5 m long, 2 m wide and 1.5 m deep. What does it hold?
  a: "15 m³, because 5 · 2 · 1.5 = 15."
- id: geology/surface-water-resources-and-climate/refresh/multiplying-amounts-with-their-units/try/how-many-square-meters-are-3
  q: How many square meters are 3 km²?
  a: "3,000,000 m², because 1 km² is 1,000 m · 1,000 m."
counter:
- wrong: "1 km² is 1,000 m²."
  why: Both the length and the width are 1,000 m.
  right: "1 km² = 1,000 · 1,000 = 1,000,000 m²."
tips:
- Write the unit beside every number and cancel as you go.
- A square kilometer is a million square meters.
visual:
  kind: stage_tiles
  params:
    stages:
    - - Length
      - "4 m"
    - - Times width
      - · 3 m → 12 m²
    - - Times depth
      - · 2 m → 24 m³
  caption: 'Follow the unit: each length you multiply by raises the power of the meter by one, from m to m² to m³.'
```

```quarry-refresh
id: geology/surface-water-resources-and-climate/refresh/percent-and-parts-per-million
title: Percent and parts per million
plain: Percent means out of a hundred, and ppm means parts per million, out of 1,000,000. Both are ways to write a fraction. Because a million is ten thousand hundreds, 1% = 10,000 ppm.
why: 'Small shares are awkward in percent: 0.0027% is hard to read, and 27 ppm is the same amount.'
steps:
- 'The problem: write 0.05% in ppm.'
- "0.05% means 0.05 out of 100."
- 'Multiply by 10,000: 0.05 · 10,000 = 500, so it is 500 ppm.'
- 'Check: 500 ÷ 1,000,000 = 0.0005, and 0.05 ÷ 100 = 0.0005.'
tryit:
- id: geology/surface-water-resources-and-climate/refresh/percent-and-parts-per-million/try/write-2-in-ppm
  q: Write 2% in ppm.
  a: "20,000 ppm, because 2 · 10,000 = 20,000."
- id: geology/surface-water-resources-and-climate/refresh/percent-and-parts-per-million/try/write-150-ppm-in-percent
  q: Write 150 ppm in percent.
  a: "0.015%, because 150 ÷ 10,000 = 0.015."
counter:
- wrong: "0.5% is smaller than 60 ppm, because 0.5 is smaller than 60."
  why: The two numbers are in different units.
  right: "0.5% = 5,000 ppm, which is much larger than 60 ppm."
tips:
- 'Percent to ppm: times 10,000.'
- By weight, 1 ppm is 1 gram in a metric ton, since a metric ton is 1,000,000 grams.
visual:
  kind: note
  params:
    lines:
    - "1% = 10,000 ppm"
    - "0.1% = 1,000 ppm"
    - "0.0001% = 1 ppm"
  caption: One percent is ten thousand parts per million.
```

```quarry-refresh
id: geology/surface-water-resources-and-climate/refresh/powers-of-a-number-below-1
title: Powers of a number below 1
plain: 'A power is a repeated product: 0.8³ = 0.8 · 0.8 · 0.8. When the number is between 0 and 1, each factor takes a share of what is there, so the powers get smaller.'
why: Taking 80% of something leaves less than you had. Taking 80% again takes it of that smaller amount.
steps:
- 'The problem: find 0.8³.'
- "0.8 · 0.8 = 0.64."
- "0.64 · 0.8 = 0.512."
- 'Check: as fractions, ([[4|5]])³ = [[64|125]] = 0.512.'
tryit:
- id: geology/surface-water-resources-and-climate/refresh/powers-of-a-number-below-1/try/find-0-5-to-the-fourth
  q: Find 0.5 to the fourth power.
  a: "0.0625, because 0.5 · 0.5 = 0.25 and 0.25 · 0.25 = 0.0625."
- id: geology/surface-water-resources-and-climate/refresh/powers-of-a-number-below-1/try/which-is-larger-0-9-or
  q: Which is larger, 0.9² or 0.9³?
  a: "0.9², because 0.81 is larger than 0.729."
counter:
- wrong: "0.9^{10} = 0.9 · 10 = 9."
  why: A power multiplies the number by itself, not by the exponent.
  right: "0.9^{10} ≈ 0.35, which is below 1 as it must be."
tips:
- Between 0 and 1, more factors means less.
- On a calculator use the key marked x^{y} or ^.
visual:
  kind: fntable
  params:
    in: "n"
    out: "0.8 to the n"
    x:
    - 0
    - 1
    - 2
    - 3
    - 4
    "y":
    - 1
    - 0.8
    - 0.64
    - 0.512
    - 0.4096
  caption: Each entry is 0.8 times the one before it.
```

## Vocabulary

```quarry-vocab
- id: geology/surface-water-resources-and-climate/term/mass-wasting
  term: mass wasting
  plain: Rock and soil moving down a slope under their own weight, with no river, ice or wind to carry them.
  like: A heap of laundry sliding off a chair.
  example: A cliff that drops blocks onto a road is mass wasting.
  visual:
    kind: value_rows
    params:
      headings:
      - Kind
      - How it moves
      rows:
      - - Fall
        - through the air
      - - Slide
        - as one piece
      - - Flow
        - like wet cement
      focus: []
    caption: Kinds of mass wasting, by how the material moves.
- id: geology/surface-water-resources-and-climate/term/angle-of-repose
  term: angle of repose
  pronunciation: ANG-gul uv rih-POHZ
  plain: The steepest angle at which a heap of loose grains can rest. For dry, loose sand it is about 34°.
  like: The side of a heap of sugar on a table.
  example: A wall of dry sand cut at 40° slides until it is no steeper than about 34°.
  visual:
    kind: angle
    params:
      deg: 34
      label: "34°"
    caption: Dry, loose sand rests at up to about 34°.
- id: geology/surface-water-resources-and-climate/term/factor-of-safety
  term: factor of safety
  plain: The force that can hold a slope divided by the force that pulls it down. Above 1 the slope holds; below 1 it fails.
  like: How many times over a shelf could bear its load.
  example: "540 kN of grip against 660 kN of push gives about 0.82, and the slope fails."
  visual:
    kind: note
    params:
      lines:
      - F_{S} = [[resisting|driving]]
      - 'F_{S} > 1: holds'
      - 'F_{S} < 1: fails'
    caption: Compare the ratio with 1.
- id: geology/surface-water-resources-and-climate/term/discharge
  term: discharge
  pronunciation: DIS-charj
  plain: 'The volume of water that passes a cross-section of a river each second: area times average speed, in m³/s.'
  like: Counting the bathtubs of water that pass under a bridge each second.
  example: "3 m² of water moving at 0.8 m/s is 2.4 m³/s."
  visual:
    kind: note
    params:
      lines:
      - Q = A · v
      - "3 · 0.8 = 2.4 m³/s"
    caption: Area times speed.
- id: geology/surface-water-resources-and-climate/term/delta
  term: delta
  plain: A body of sediment that a river builds where it enters a lake or the sea and its current dies away.
  like: The pile where a conveyor belt ends.
  example: The Mississippi has built a large delta into the Gulf.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - River
        - carries load
      - - Sea or lake
        - current dies
      - - Delta
        - load piles up
    caption: Why a delta forms.
- id: geology/surface-water-resources-and-climate/term/recurrence-interval
  term: recurrence interval
  plain: 'The average time between years whose peak flow reaches a given level: one over its yearly chance.'
  like: A die with T sides, rolled once a year.
  example: A flow with a 4% chance each year has a recurrence interval of 25 years.
  visual:
    kind: note
    params:
      lines:
      - T = [[N + 1|m]]
      - P = [[1|T]]
    caption: Large T, small chance.
- id: geology/surface-water-resources-and-climate/term/till
  term: till
  plain: The unsorted mix of clay, sand and boulders that a glacier lays down, under the ice or where the ice melts.
  like: A tipped truckload of rubble.
  example: A bank of clay with scratched boulders in it, and no layers, is till.
  visual:
    kind: value_rows
    params:
      headings:
      - Deposit
      - Grain sizes
      - Layers
      rows:
      - - Till
        - many, mixed
        - none
      - - Dune sand
        - nearly one size
        - "yes"
      focus:
      - 1
    caption: Till beside sand from a dune.
- id: geology/surface-water-resources-and-climate/term/moraine
  term: moraine
  pronunciation: muh-RAYN
  plain: A ridge or mound of till piled up along the edge or at the end of a glacier.
  like: The ridge that a snowplow leaves at the end of its push.
  example: A ridge of mixed clay and boulders curving across a valley marks where the ice once ended.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Ice
        - brings its load
      - - At the end
        - ice melts
      - - Moraine
        - till piles up
    caption: How a moraine forms.
- id: geology/surface-water-resources-and-climate/term/wave-base
  term: wave base
  plain: The depth below which a wave hardly stirs the water, about half its wavelength.
  like: How far down a spoon stirs a deep pot.
  example: A wave 80 m long stirs down to about 40 m.
  visual:
    kind: note
    params:
      lines:
      - wave base = [[L|2]]
      - "80 ÷ 2 = 40 m"
    caption: Half the distance from crest to crest.
- id: geology/surface-water-resources-and-climate/term/longshore-drift
  term: longshore drift
  plain: The movement of sand along a beach, made by waves that run up at a slant and drain straight back.
  like: A broom swept at a slant, stroke after stroke.
  example: Sand piles up on one side of a wall built across a beach.
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 2
        - 3
        - up
      - - 2
        - 3
        - 2
        - 0
        - back
      guides:
      - - -1
        - 0
        - 4
        - 0
      angle: []
    caption: One wave moves a grain 2 steps along the shore, the dashed line.
- id: geology/surface-water-resources-and-climate/term/porosity
  term: porosity
  pronunciation: puh-ROSS-ih-tee
  plain: The share of the ground's volume that is empty space, as a decimal or a percent.
  like: The number of places in a parking lot.
  example: "140 cm³ of gaps in 500 cm³ of sediment is 0.28."
  visual:
    kind: note
    params:
      lines:
      - n = [[volume of gaps|whole volume]]
      - "140 ÷ 500 = 0.28"
    caption: Gaps over the whole.
- id: geology/surface-water-resources-and-climate/term/water-table
  term: water table
  plain: The surface in the ground at which water stands in a shallow open hole. Below it all the gaps are full of water.
  like: The level of the water in a glass of wet sand.
  example: In an unconfined aquifer, water in a shallow well stands at the water table.
  visual:
    kind: value_rows
    params:
      headings:
      - Zone
      - In the gaps
      rows:
      - - Above it
        - air and water
      - - Below it
        - water only
      focus:
      - 2
    caption: Above and below the water table. Just above it, a thin band can be full of water too, drawn up into the finest gaps.
- id: geology/surface-water-resources-and-climate/term/head
  term: head
  plain: The height at which water stands in a well, measured from a fixed level such as the sea. Groundwater moves from high head to low head.
  like: The height of water in a clear standpipe.
  example: Ground at 104 m with water 8.2 m down gives a head of 95.8 m.
  visual:
    kind: note
    params:
      lines:
      - head = ground − depth to water
      - "104 − 8.2 = 95.8 m"
    caption: Height, not depth.
- id: geology/surface-water-resources-and-climate/term/hydraulic-conductivity
  term: hydraulic conductivity
  pronunciation: hy-DRAW-lik kon-duk-TIV-ih-tee
  plain: 'The number K that tells how readily ground lets water through: the flow for a gradient of 1, in m/day.'
  like: The width of the lanes in a parking lot.
  example: Medium sand is near 40 m/day and clay near 0.0004 m/day.
  visual:
    kind: value_rows
    params:
      headings:
      - Ground
      - K in m/day
      rows:
      - - Coarse sand
        - "60"
      - - Medium sand
        - "40"
      - - Silt
        - "0.2"
      - - Clay
        - "0.0004"
      focus: []
    caption: Rounded values from a U.S. Geological Survey report.
- id: geology/surface-water-resources-and-climate/term/aquifer
  term: aquifer
  pronunciation: AK-wih-fer
  plain: Rock or sediment that holds water and lets enough of it through to feed a well or a spring.
  like: A soaked sponge that you can draw from.
  example: A bed of sand and gravel under a valley is often an aquifer.
  visual:
    kind: value_rows
    params:
      headings:
      - Ground
      - Space
      - Flow
      rows:
      - - Sand
        - "yes"
        - "yes"
      - - Clay
        - "yes"
        - very slow
      focus:
      - 1
    caption: An aquifer needs both.
- id: geology/surface-water-resources-and-climate/term/aquitard
  term: aquitard
  pronunciation: AK-wih-tard
  plain: A layer, such as clay or shale, that water crosses only very slowly.
  like: A raincoat with very small holes.
  example: A clay layer over a full sand aquifer can keep its water under pressure.
  visual:
    kind: note
    params:
      lines:
      - K = 0.0004 m/day, i = 1.5
      - q = 0.0006 m/day
    caption: Tiny flow, even with a steep gradient.
- id: geology/surface-water-resources-and-climate/term/cone-of-depression
  term: cone of depression
  plain: The funnel-shaped dip that pumping makes in the water level around a well.
  like: The dip around a straw in crushed ice.
  example: Two cones that meet lower the water in both wells.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Pump
        - level drops
      - - Rings shrink
        - steeper slope
      - - Funnel
        - water flows in
    caption: How the funnel forms.
- id: geology/surface-water-resources-and-climate/term/specific-yield
  term: specific yield
  plain: The share of the ground's volume that drains out by its own weight when the water table falls. It is less than the porosity.
  like: What drips out of a sponge that you lift but do not squeeze.
  example: Sand with porosity 0.25 may yield 0.22 and keep 0.03.
  visual:
    kind: note
    params:
      lines:
      - "0.25 = 0.22 + 0.03"
      - porosity = drains + stays
    caption: What drains and what stays.
- id: geology/surface-water-resources-and-climate/term/ore
  term: ore
  plain: Rock from which a metal or another useful mineral can be extracted at a profit.
  like: A page with enough words on it to be worth copying.
  example: Rock with 0.44% copper can be ore when copper is dear and the deposit is large.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Rock
        - "27 ppm copper"
      - - Sorting
        - "163 times"
      - - Ore
        - "4,400 ppm"
    caption: From rock to ore.
- id: geology/surface-water-resources-and-climate/term/concentration-factor
  term: concentration factor
  plain: 'How many times richer an ore is than the average crust: ore grade over crustal average, in the same unit.'
  like: How many times stronger a strong coffee is than a weak one.
  example: "4,400 ppm in the ore over 27 ppm in the crust is about 163."
  visual:
    kind: note
    params:
      lines:
      - '[[4,400 ppm|27 ppm]] ≈ 163'
    caption: Same unit above and below.
- id: geology/surface-water-resources-and-climate/term/reserve
  term: reserve
  plain: The part of a known deposit that could be extracted at a profit today, with today's prices and methods.
  like: The money in your pocket, not all you may ever earn.
  example: When the price falls, some rock drops out of the reserve, though its metal is all there.
  visual:
    kind: value_rows
    params:
      headings:
      - Deposit
      - Pays today
      rows:
      - - Reserve
        - "yes"
      - - Other resource
        - no, or unknown
      focus:
      - 1
    caption: What makes a reserve.
- id: geology/surface-water-resources-and-climate/term/milankovitch-cycles
  term: Milankovitch cycles
  pronunciation: mih-LAN-koh-vich SY-kulz
  plain: Slow, regular changes in Earth's orbit, tilt and wobble, about 100,000, 41,000 and 23,000 years long, that shift sunlight between seasons and latitudes.
  like: Three clocks with different periods, ticking at once.
  example: When northern summers get less sun, snow can last from year to year.
  visual:
    kind: value_rows
    params:
      headings:
      - Cycle
      - Years, about
      rows:
      - - Eccentricity
        - "100,000"
      - - Tilt
        - "41,000"
      - - Precession
        - "23,000"
      focus: []
    caption: The three cycles.
- id: geology/surface-water-resources-and-climate/term/positive-feedback
  term: positive feedback
  plain: A chain of effects that ends by making the first change larger.
  like: A microphone squealing beside its own loudspeaker.
  example: Less ice, more sunlight absorbed, warmer, less ice again.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Warmer
        - less ice
      - - Darker sea
        - absorbs more
      - - Warmer
        - less ice again
    caption: The change comes back larger.
- id: geology/surface-water-resources-and-climate/term/negative-feedback
  term: negative feedback
  plain: A chain of effects that ends by making the first change smaller.
  like: A thermostat that turns the heater off when the room is warm.
  example: More carbon dioxide, warmer and wetter, faster weathering, less carbon dioxide.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - More CO2
        - warmer, wetter
      - - Weathering
        - runs faster
      - - Less CO2
        - cooler again
    caption: The change is made smaller.
```
