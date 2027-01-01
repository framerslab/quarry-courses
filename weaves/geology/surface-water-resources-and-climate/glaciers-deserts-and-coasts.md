---
id: "0ef282f0-a93d-5edf-b606-c03c335246ff"
slug: glaciers-deserts-and-coasts
title: Glaciers, deserts, and coasts
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/surface-water-resources-and-climate/glaciers-deserts-and-coasts
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Glaciers, deserts, and coasts

## In plain words

Ice, wind and waves all move rock, and each leaves its own mark. Think of three ways to clear a floor. A bulldozer shoves everything together, boulders and dust alike. That is a **glacier**, a thick body of ice that flows under its own weight, and it dumps an unsorted mix called **till**. A hair dryer blows dust away and rolls sand along. That is the wind in a desert. A broom swept at a slant walks the sand along the floor in zigzags. That is the waves on a beach. So when you meet a deposit, look at two things: how well its grains are sorted by size, and what shape they make. Those two clues often name the mover.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Mover
  - Its deposit
  - Its shape
  rows:
  - - Ice
    - unsorted till
    - ridge
  - - Wind
    - sorted sand
    - dune
  - - Waves
    - sorted sand
    - beach
  focus:
  - 1
caption: Two clues, sorting and shape, hint at the mover. Of these three, only ice leaves its load unsorted.
```

![Values compared in marked rows](./assets/diagrams/glaciers-deserts-and-coasts-picture-1.svg)

## Why it works

The three movers differ in how they hold a grain. Ice is a solid, so it can carry a house-sized boulder beside a speck of clay. Water lets grains settle by size. Air is about 800 times less dense than water, so wind floats dust far, moves sand mostly in low hops, and leaves most pebbles behind. Waves add a direction: they run up the beach at a slant but drain straight back down the slope, so each one moves the sand a step along the shore.

## The rule

**Mass balance** of a glacier = gain of snow and ice − loss of ice, over a year. Gain larger: it grows. Loss larger: it shrinks. In both cases its ice moves toward its end.
**Wave base**: a wave stirs the water down to a depth of about [[L|2]], where L is the wavelength, the distance from crest to crest. In shallower water the wave slows, its crests move closer together, and it grows steeper.

## How to do it

1. Look at the grains of a deposit. Clay, sand and boulders mixed together hint at ice or a debris flow. One size hints at wind, waves or steady running water.
2. Look at the shape: a ridge across a valley, a dune with one steep face, a strip of sand along a shore.
3. For a glacier, multiply each zone's area by its yearly gain or loss in meters of water, then subtract loss from gain.
4. For a wave, halve the wavelength and compare it with the depth. If the depth is smaller, the wave feels the bottom.

## Table

```quarry-table
head:
- Mover
- Sorting
- Shapes it leaves
rows:
- - Glacier ice
  - 'none: clay to boulders'
  - ridges at the ice's edge, U-shaped valleys
- - Meltwater
  - good
  - winding ridges, flat sheets of gravel
- - Wind
  - very good
  - dunes, blankets of settled dust
- - Waves
  - very good
  - beaches, narrow strips of sand
```

## Worked example

```quarry-example
id: geology/surface-water-resources-and-climate/glaciers-deserts-and-coasts/example
title: A glacier's year
q: Snow and ice are measured as the depth of water they would make if melted. A glacier's accumulation zone covers 12 km² and gains 1.5 m of water in a year. Its ablation zone covers 8 km² and loses 3.0 m. Find the mass balance as a volume and as an average depth over the whole glacier. Is it growing or shrinking, and which way does its ice move?
steps:
- do: 'Gain: 12,000,000 m² · 1.5 m = 18,000,000 m³.'
  because: "1 km² is 1,000,000 m², and volume is area times depth."
- do: 'Loss: 8,000,000 m² · 3.0 m = 24,000,000 m³.'
  because: The low zone is smaller but loses more from each square meter.
- do: 'Balance: 18,000,000 − 24,000,000 = −6,000,000 m³.'
  because: Mass balance is gain minus loss.
- do: 'Average depth: [[−6,000,000|20,000,000]] = −0.30 m.'
  because: Spread the change over all 12 + 8 = 20 km².
a: |-
  −6 million m³ of water, or −0.30 m averaged over the glacier
  It is shrinking.
  Its ice moves from the high zone toward the low end all the same.
check: To balance the year, the high zone would have to gain 24 ÷ 12 = 2.0 m. It gained 1.5 m, which is 0.5 m short over 12 km², and 0.5 · 12 = 6 million m³.
```

## The trap

Picturing a desert as a sea of sand shaped by wind alone. Sand covers only about one fifth of desert ground, and rare floods, not wind, cut the canyons and build the fans at their mouths.

## Other ways to see it

```quarry-ways
- label: As a test with a jar
  text: 'Put a handful of a deposit in a jar of water, shake it and let it stand. With till, pebbles drop at once, then sand, and the water stays cloudy with clay for hours: a wide range of sizes was in it. With dune sand one even layer comes down in seconds, and the water is soon clear. In a minute the jar does for the till what the ice never did: it sorts it.'
- label: As a bank account
  text: 'A glacier is an account of ice and a beach is an account of sand. Each has income and spending. When income is larger, the glacier or the beach grows; when spending is larger, it shrinks. Neither one has to stop moving to shrink: the ice keeps flowing and the sand keeps drifting while the balance falls.'
- label: As a moving walkway
  text: Suppose ice arrives at a glacier's end at 40 m a year and melting eats 55 m a year from that end. The end moves back 15 m a year, yet the ice goes on flowing forward. A retreating glacier is a walkway whose far end is being cut away faster than it is fed.
  visual:
    kind: note
    params:
      lines:
      - 'Ice arrives: 40 m a year, forward'
      - 'Melting removes: 55 m a year'
      - 'The end moves: 40 − 55 = −15 m a year'
    caption: The end of the ice retreats while the ice itself moves forward.
```

## Ways to say and write it

```quarry-forms
words: A glacier grows when its gain is more than its loss. A wave stirs the water down to about half its wavelength.
sentence: A wave 100 m long begins to feel the bottom where the water is 50 m deep.
math:
- mass balance = gain − loss
- wave base = [[L|2]]
analogy: Unsorted till is a truckload tipped out at once; wind and waves work like sieves.
```

## Strategy

```quarry-strategy
title: Naming the mover from its deposit
steps:
- 'Check the sorting first: no sorting at all points to ice or to a debris flow.'
- Then use the shape and the setting to choose between wind, waves and meltwater.
flow:
- ask: Are clay, sand and boulders mixed together with no layers?
  "yes": Most likely till left by ice, if the stones are scratched or the valley is U-shaped. A debris flow leaves a similar mix at the foot of a steep slope.
  "no": Go on.
- ask: Is it fine sand in a hill with one steep face?
  "yes": A dune, built by wind.
  "no": Go on.
- ask: Is it a strip of sand or rounded pebbles along a shore?
  "yes": A beach, spit or barrier island, built by waves.
  "no": Layered sand and gravel in a winding ridge or a flat sheet below old ice is the work of meltwater.
```

## Going further

```quarry-parts
- title: 'Glaciers: ice that flows'
  plain: Where some snow lasts through every summer, it piles up, packs down and turns to ice. When the ice is thick enough it flows, from the high part that gains toward the low part that loses. The high part is the **accumulation zone**. The low part is the **ablation zone**, where ice is lost by melting or by breaking off into water.
  facts:
  - Ice wears rock in two ways. It freezes onto loose blocks and pulls them out, and the stones held in its base scrape the bedrock below, leaving long scratches.
  - A young river cuts mostly down into its bed, and the slopes above it crumble toward it, so its valley is V-shaped. A glacier fills its valley and grinds the sides too, so it leaves a U shape.
  - High on a mountain, ice scoops a bowl called a **cirque**. Two cirques back to back leave a sharp ridge, an **arête**. Three or more around a peak leave a pointed **horn**.
  - A small side glacier cuts less deeply than the main one. When the ice is gone its valley hangs above the main valley, often with a waterfall.
  - Till piled along the edge or the end of the ice is a **moraine**. Meltwater carries some of the load away, sorts it, and spreads it as an outwash plain, or leaves it as a winding ridge where a tunnel ran under the ice, an **esker**.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - High zone
        - gain > loss
      - - Ice flows
        - to the low zone
      - - Low zone
        - loss > gain
      - - The end
        - till left behind
    caption: Ice moves from the zone that gains to the zone that loses.
- title: 'Deserts: dry ground, wind and rare floods'
  plain: 'A desert is a place that is dry, not a place that is hot or sandy. Many lie near 30° north and south, where air that rose near the equator sinks and warms, so clouds seldom form. Others lie behind mountains, which wring the rain from the wind before it arrives: a **rain shadow**.'
  facts:
  - Sand covers only about one fifth of the world's desert ground. Much of the rest is gravel and bare rock.
  - 'Wind moves grains in three ways. Dust floats: **suspension**. Sand hops close to the ground: **saltation**. Bigger grains are nudged along by the hopping sand: **creep**.'
  - Sand climbs a dune's long, gentle side and slides down its short, steep one, the slip face. The slip face stands at the angle of repose, about 34° in dry sand, and it is on the downwind side.
  - Where dust blows away, or sifts down between the stones, a cover of pebbles is left on top, a **desert pavement**. Blown dust travels on and settles as thick, fertile silt called **loess**.
  - Rain is rare, but little soaks into bare, hard ground. A single storm can send a flood down a dry channel, and such floods cut desert canyons and build the alluvial fans at their mouths.
  visual:
    kind: value_rows
    params:
      headings:
      - Grain
      - How it moves
      - What it makes
      rows:
      - - Dust
        - floats far
        - loess
      - - Sand
        - hops low
        - dunes
      - - Pebbles
        - mostly stay
        - desert pavement
      focus: []
    caption: Wind sorts a desert floor by grain size.
- title: 'Coasts: waves that bend and beaches that drift'
  plain: Waves slow where the water is shallow. A wave front that comes in at a slant reaches shallow water at one end first, so that end lags and the front swings toward the shore. This bending is **refraction**. It turns waves in toward a **headland**, a point of land that sticks out, and spreads them thin in the bays between.
  facts:
  - Headlands take the strongest waves. Sea cliffs, arches and lone rock towers called sea stacks are what is left as a headland is worn back. The sand settles in the quieter bays.
  - The bending is seldom complete, so waves reach the beach at a small slant. Water runs up at a slant and drains straight back, and the sand zigzags along the shore. This is **longshore drift**.
  - Drifting sand that reaches a bay can build a narrow finger across its mouth, a **spit**. Long, low **barrier islands** of sand lie off many gentle coasts.
  - About 20,000 years ago, when ice sheets were largest, the sea stood about 125 m lower. As they melted it rose and drowned river valleys, which are bays today.
  - Where the land is rising, old beaches and platforms cut by waves stand as steps above the sea.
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
      - - 2
        - 0
        - 4
        - 3
        - up
      - - 4
        - 3
        - 4
        - 0
        - back
      guides:
      - - -1
        - 0
        - 6
        - 0
      angle: []
    caption: 'Up at a slant, straight back down: two waves move a grain 4 steps along the shore, the dashed line.'
```

## Common mistakes

```quarry-counter
- wrong: A retreating glacier flows back up its valley.
  why: Ice is pulled by its own weight and moves toward its lower end. Only the position of that end moves back, because it is melting faster than ice arrives.
  right: The ice moves forward while the end moves back.
- wrong: Any ridge left by a glacier is unsorted till.
  why: An esker was laid down by a stream in a tunnel under the ice, and running water sorts what it carries.
  right: A moraine is till. An esker is layered sand and gravel.
```

## Tips

- Mixed sizes hint at ice, one size at wind or water.
- Dunes: the steep face is downwind. On a crescent dune with its steep face between the horns, the horns point downwind too.
- A wall across a beach takes sand from the neighbor the drift was heading for.

## Reminders

```quarry-remind
- skill: Mass wasting, rivers, and deltas
  text: Gravity drives the ice of a glacier and the flash floods of a desert, as it drives a hillside and a river.
- skill: Mass wasting, rivers, and deltas
  text: The angle of repose, about 34° in dry sand, also sets how steep a dune's slip face can stand.
```

## Practice ladder

```quarry-ladder
- id: geology/surface-water-resources-and-climate/glaciers-deserts-and-coasts/ladder/rung-1-does-the-wave-touch-the-sand
  title: 'Rung 1: does the wave touch the sand?'
  q: A swell has a wavelength of 90 m. Does its motion reach the bottom where the sea is 60 m deep? Where it is 20 m deep?
  steps:
  - do: 'Wave base: [[90|2]] = 45 m.'
    because: A wave's motion fades out at about half its wavelength.
  - do: "60 m is deeper than 45 m, so hardly at all. 20 m is shallower than 45 m, so yes."
    because: A wave's motion fades steadily with depth, and below the wave base too little is left to matter.
  a: |-
    At 60 m hardly at all
    Yes at 20 m
  check: A wave whose base lies at 60 m is 2 · 60 = 120 m long, and this one is shorter. A wave whose base lies at 20 m is 2 · 20 = 40 m long, and this one is longer.
- id: geology/surface-water-resources-and-climate/glaciers-deserts-and-coasts/ladder/rung-2-the-dune-and-the-road
  title: 'Rung 2: the dune and the road'
  q: Seen from the air, a crescent-shaped dune has its steep face and both of its horns on the south side and its long, gentle slope on the north side. It moved 45 m in 3 years. Which way does the wind blow, and how long until the dune reaches a road 210 m to the south?
  steps:
  - do: The wind blows from north to south.
    because: Sand climbs the gentle side and slides down the steep one, so the steep face is downwind. The thin ends of the crescent move faster than its middle, so the horns point downwind too.
  - do: 'Speed: 45 ÷ 3 = 15 m a year, toward the south.'
    because: A dune moves downwind as sand goes from one side to the other.
  - do: 'Time: 210 ÷ 15 = 14 years.'
    because: Distance divided by speed, if the wind stays the same.
  a: |-
    The wind blows from north to south.
    About 14 years
  check: "14 years at 15 m a year is 210 m."
- id: geology/surface-water-resources-and-climate/glaciers-deserts-and-coasts/ladder/rung-3-a-wall-across-the-beach
  title: 'Rung 3: a wall across the beach'
  q: Longshore drift carries 120,000 m³ of sand a year northward along a beach. A town builds a stone wall out into the water, and the wall stops 75% of the sand. North of the wall the waves are as strong as before and go on carrying 120,000 m³ a year away. What happens to the beach on each side of the wall?
  steps:
  - do: 'Stopped: 0.75 · 120,000 = 90,000 m³ a year.'
    because: The sand comes from the south, so it piles up on the south side.
  - do: 'Passing: 120,000 − 90,000 = 30,000 m³ a year.'
    because: What is not stopped goes on north.
  - do: 'North side: 30,000 comes in and the waves carry 120,000 away, so it loses 90,000 m³ a year.'
    because: The wall changes what arrives, not what the waves take.
  a: |-
    South side: grows by 90,000 m³ a year
    North side: shrinks by 90,000 m³ a year
  check: The wall makes no sand. The 90,000 m³ gained on one side equal the 120,000 − 30,000 = 90,000 m³ lost on the other.
- id: geology/surface-water-resources-and-climate/glaciers-deserts-and-coasts/ladder/rung-4-a-boulder-in-retreating-ice
  title: 'Rung 4: a boulder in retreating ice'
  q: In the last kilometer of a glacier the ice moves at 120 m a year, and melting removes 150 m a year from its end. A boulder is frozen deep into the ice 600 m up from the end, so it comes out only at the end. How fast does the end move, and after how many years does the boulder melt out?
  steps:
  - do: The end moves back 150 − 120 = 30 m a year.
    because: Melting removes more than the flow supplies.
  - do: The boulder moves forward at 120 m a year, so the gap closes at 120 + 30 = 150 m a year.
    because: The boulder rides the ice forward while the end comes back to meet it.
  - do: 'Time: 600 ÷ 150 = 4 years.'
    because: Distance divided by the speed at which the gap closes.
  a: |-
    The end retreats 30 m a year.
    The boulder melts out after 4 years.
  check: In 4 years the boulder moves 480 m forward and the end moves 120 m back, and 480 + 120 = 600 m.
- id: geology/surface-water-resources-and-climate/glaciers-deserts-and-coasts/ladder/rung-5-why-a-wave-front-swings
  title: 'Rung 5: why a wave front swings'
  q: In water much shallower than its wavelength, a wave moves at about v = √{g · h}, where g = 9.8 m/s² and h is the depth in meters. One end of a long wave front is over water 10 m deep. The other end is over 2.5 m. How fast does each end move, and which way does the front turn?
  steps:
  - do: 'Deep end: √{9.8 · 10} = √{98} ≈ 9.9 m/s.'
    because: Put h = 10 in the formula.
  - do: 'Shallow end: √{9.8 · 2.5} = √{24.5} ≈ 4.95 m/s.'
    because: Put h = 2.5 in the formula.
  - do: 'The front swings: its shallow end lags, and the wave heads more toward the shallow side.'
    because: The deep end gets ahead while the shallow end lags, so the line between them swings, as a marching row does when one end slows.
  a: |-
    About 9.9 m/s at the deep end
    About 4.95 m/s at the shallow end
    The wave turns toward the shallow side, and its front swings until it lies more nearly along the shore.
  check: 'The depths are in the ratio 4 to 1, and √{4} = 2, so one end must go twice as fast as the other: 9.9 ÷ 4.95 = 2.'
```

## Flash cards

```quarry-flash
- id: geology/surface-water-resources-and-climate/glaciers-deserts-and-coasts/flash/till-and-dune-sand-which-one
  q: 'Till and dune sand: which one is sorted by size, and why?'
  a: Dune sand. Wind leaves behind the grains it cannot move and blows the dust away, while ice carries clay and boulders alike and drops them together.
- id: geology/surface-water-resources-and-climate/glaciers-deserts-and-coasts/flash/how-deep-does-a-wave-70
  q: How deep does a wave 70 m long stir the water?
  a: To about 35 m, half its wavelength.
- id: geology/surface-water-resources-and-climate/glaciers-deserts-and-coasts/flash/why-is-a-glacier-s-valley
  q: Why is a glacier's valley U-shaped and a young river's V-shaped?
  a: Ice fills the valley and grinds its floor and sides. A young river cuts mostly down into its bed, and the slopes above crumble toward it.
- id: geology/surface-water-resources-and-climate/glaciers-deserts-and-coasts/flash/what-makes-sand-travel-along-a
  q: What makes sand travel along a beach?
  a: Waves run up at a slant and drain straight back, so each wave shifts the sand a step along the shore.
- id: geology/surface-water-resources-and-climate/glaciers-deserts-and-coasts/flash/glacier
  q: glacier
  a: a thick body of ice that flows under its own weight
```
