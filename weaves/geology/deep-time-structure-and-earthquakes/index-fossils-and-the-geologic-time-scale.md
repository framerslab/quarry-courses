---
id: a3ae75ab-d59c-53a6-ae67-3fb074261e77
slug: index-fossils-and-the-geologic-time-scale
title: Index fossils and the geologic time scale
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/deep-time-structure-and-earthquakes/index-fossils-and-the-geologic-time-scale
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Index fossils and the geologic time scale

## In plain words

You find gray shale in one valley and gray shale in the next, with a mountain between them. Were they laid down at the same time? The rock cannot say, because mud has settled in every age. The shells in it can. Each species, one particular kind of living thing, appears once, lives for a while, and once it has died out it never comes back. So its fossils mark a stretch of time, the way the face of the reigning king on a coin marks his reign. A species that does this job well is an **index fossil**. Matching layers from place to place is called **correlation**. Matched and stacked from thousands of places, the layers of the world make one calendar: the **geologic time scale**.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - x: 455
        species: P
      - x: 430
        species: P
    encoding:
      x:
        field: x
        type: quantitative
        title: Million years ago
        scale:
          domain:
          - 460
          - 405
      "y":
        field: species
        type: nominal
        title: Species
    layer:
    - mark: line
    - mark:
        type: rule
        strokeDash:
        - 4
        - 3
      data:
        values:
        - x: 444
        - x: 441
      encoding:
        "y": null
    - mark: text
      data:
        values:
        - x: 455
          species: P
          label: "455"
        - x: 430
          species: P
          label: "430"
      encoding:
        text:
          field: label
    - mark: line
      data:
        values:
        - x: 448
          species: Q
        - x: 441
          species: Q
    - mark: text
      data:
        values:
        - x: 449
          species: Q
          label: "448"
        - x: 438
          species: Q
          label: "441"
      encoding:
        text:
          field: label
    - mark: text
      data:
        values:
        - x: 447
          species: R
          label: "444"
        - x: 410
          species: R
          label: "410"
      encoding:
        text:
          field: label
    - mark: line
      data:
        values:
        - x: 444
          species: R
        - x: 410
          species: R
caption: The ranges of species P, Q and R, with older on the left. Only between the two dashed lines, from 444 to 441 million years ago, are all three alive.
```

![Million years ago by Species. Solid line: P from 455 to 430. An upright dashed line at 444 and an upright dashed line at 441. Solid line: Q from 448 to 441. Solid line: R from 444 to 410. Marked: 455, 430, 448, 441, 444 and 410.](./assets/diagrams/index-fossils-and-the-geologic-time-scale-picture-1.svg)

## Why it works

Once a species is gone, that species does not come back. That gives a rule called **faunal succession**. Fossils follow one another in the same overall order wherever the layers are found, though at any one place some may be missing. In England around 1800 William Smith matched layers by their fossils and mapped them, before anyone could explain why it worked. A species that spread over whole oceans ties distant places together. A species that lasted a short time pins the layer down. When a layer holds two such species, it formed while both were alive, and that shared time is often shorter than either one alone.

## The rule

The best index fossils are widespread, short-lived, common, and hard to mistake for anything else. A layer that settled in a short time and holds several of them, none washed out of an older rock or mixed in later, formed in the time when all of them were alive: from the latest first appearance to the earliest last appearance.

## How to do it

1. Name each fossil, down to the species if you can.
2. Look up its range: when it first appeared and when it was last seen, in million years ago.
3. Of the first appearances, take the latest one, which is the smallest number. The layer cannot be older.
4. Of the last appearances, take the earliest one, which is the largest number. The layer cannot be younger.
5. If the last appearance you took lies before the first appearance you took, the fossils did not all live at one time. One may have been washed out of an older rock or moved by a burrowing animal, the layer may have taken very long to form, or a name or a range may be wrong. Look again.

## Table

```quarry-table
head:
- Era
- Began (million years ago)
- Its periods, oldest first
rows:
- - Paleozoic (ancient life)
  - "538.8"
  - Cambrian, Ordovician, Silurian, Devonian, Carboniferous, Permian
- - Mesozoic (middle life)
  - "251.9"
  - Triassic, Jurassic, Cretaceous
- - Cenozoic (recent life)
  - "66.0"
  - Paleogene, Neogene, Quaternary
```

## Worked example

```quarry-example
id: geology/deep-time-structure-and-earthquakes/index-fossils-and-the-geologic-time-scale/example
title: Three fossils in one layer
q: A shale holds three made-up species. P lived from 455 to 430 million years ago, Q from 448 to 441, and R from 444 to 410. The mud settled quickly, no fossil was washed into it from an older rock, and nothing has stirred it since. When was the shale laid down?
steps:
- do: 'First appearances: 455, 448 and 444. The latest of them is 444.'
  because: The layer cannot be older than the youngest newcomer in it. Before 444 there was no R to bury.
- do: 'Last appearances: 430, 441 and 410. The earliest of them is 441.'
  because: After 441 there was no Q left to bury.
- do: So the shale formed between 444 and 441 million years ago.
  because: All three were alive only in that stretch.
a: Between 444 and 441 million years ago
check: At 442.5 million years ago P, Q and R were all alive. At 446 there was no R, and at 435 there was no Q. The ends are 444, when R first appeared, and 441, when Q was last seen.
```

## The trap

Matching layers because they look alike. Gray shale from two places can differ in age by hundreds of millions of years, and a single sheet of sand along a moving coast can be older at one end than at the other. Match the fossils, not the color.

## Other ways to see it

```quarry-ways
- label: As coins in a field
  text: 'Dig up a coin from a land that puts its reigning king on every coin, and the face tells you when it was made, to within one reign. A coin type used for three hundred years tells you little. One struck for two years, and spent all over the country, tells you a lot. Index fossils are chosen the same way: a short life as a species, spread over a wide area.'
- label: As one day
  text: Squeeze Earth's 4,540 million years into one day that starts at midnight. The Paleozoic Era, when shells and skeletons became common, begins at about 9:09 in the evening. The Mesozoic Era, the time of the dinosaurs, begins at about 10:40. The Cenozoic Era, after the great dinosaurs were gone, begins at about 11:39. Everything before the Paleozoic takes up the other 21 hours.
  visual:
    kind: vega_lite
    params:
      spec:
        data:
          values:
          - part: Before
            myr: 4001
          - part: Paleoz.
            myr: 287
          - part: Mesozoic
            myr: 186
          - part: Cenozoic
            myr: 66
        mark: bar
        encoding:
          x:
            field: part
            type: nominal
            sort: null
            title: Part of Earth's past
          "y":
            field: myr
            type: quantitative
            title: Million years
    caption: 'Lengths in millions of years: 4,001 before the Paleozoic, 287 for the Paleozoic, 186 for the Mesozoic and 66 for the Cenozoic.'
```

## Common mistakes

```quarry-counter
- wrong: A trilobite in the rock pins the layer to a short time.
  why: Trilobites as a group lived through most of the Paleozoic, for more than 250 million years. It is the single species of trilobite that came and went quickly.
  right: Name the species first. Trilobite alone means Paleozoic; the right species can mean a few million years.
- wrong: The three eras are the three parts of Earth's history, so each is about a third of it.
  why: The three together cover 538.8 of 4,540 million years, which is about 12%. The rest came before them.
  right: Before the Paleozoic lie about 4,000 million years, with few fossils large enough to see.
```

## Tips

- Ages count backward. 444 million years ago is before 441 million years ago.
- The names tell the order: paleo is ancient, meso is middle, ceno is recent, and zoic means life.
- Learn the three eras and their dates. Look the periods up when you need them.

## Reminders

```quarry-remind
- skill: Relative dating and stratigraphy
  text: A disconformity is a gap between parallel layers. The rock alone hardly shows it. Missing fossils hint at it, and dates that leave out a stretch of time settle it.
```

## Practice ladder

```quarry-ladder
- id: geology/deep-time-structure-and-earthquakes/index-fossils-and-the-geologic-time-scale/ladder/rung-1-pick-the-best-marker
  title: 'Rung 1: pick the best marker'
  q: Species A lived for 2 million years in a single lake. Species B lived for 90 million years in every ocean. Species C lived for 3 million years in every ocean. Which is the best index fossil?
  steps:
  - do: Drop A.
    because: It lasted a short time, but it can match nothing outside its own lake.
  - do: Drop B.
    because: It is everywhere, but a layer that holds it could belong to any part of 90 million years.
  - do: Keep C.
    because: It is found all over the world and pins a layer to 3 million years.
  a: Species C
  check: Of the three, only C is both widespread and short-lived.
- id: geology/deep-time-structure-and-earthquakes/index-fossils-and-the-geologic-time-scale/ladder/rung-2-two-species
  title: 'Rung 2: two species'
  q: A limestone holds species D, which lived from 170 to 158 million years ago, and species E, which lived from 163 to 150. The lime mud settled quickly, neither fossil was washed in from an older rock, and nothing has stirred the layer since. When was the limestone laid down, and in which era?
  steps:
  - do: Not before 163 million years ago.
    because: E had not appeared yet.
  - do: Not after 158 million years ago.
    because: D was gone.
  - do: "163 to 158 lies between 251.9 and 66.0."
    because: Those are the start and the end of the Mesozoic in the table.
  a: Between 163 and 158 million years ago, in the Mesozoic Era
  check: The first appearances are 170 and 163, and the later one is 163. The last appearances are 158 and 150, and the earlier one is 158. At 160 both species were alive. And 163 to 158 lies between 251.9 and 66.0.
- id: geology/deep-time-structure-and-earthquakes/index-fossils-and-the-geologic-time-scale/ladder/rung-3-a-gap-between-two-wells
  title: 'Rung 3: a gap between two wells'
  q: From the bottom up, the rock from one well holds index fossils K, L, M and N, each in its own layer. In a second well, 12 km away, the order is K, L, N. There the layer with N lies straight on the layer with L, no rock of the age of M is found, and all the layers are level. What does that tell you about the second well?
  steps:
  - do: Match K with K, L with L and N with N.
    because: The same short-lived species means the same stretch of time.
  - do: The layer with M is missing at the second well, between L and N.
    because: The time of M passed there as it did everywhere. No rock of that age is found, so its layer is absent.
  - do: So there is an unconformity between L and N, and with level layers on both sides it is a disconformity.
    because: Either no sediment settled there in the time of M, or it settled and was worn away before N.
  a: 'A disconformity lies between L and N: the time of M is not recorded at the second well.'
  check: 'Three things have to be true of a disconformity, and all three stand in the question: the layers of L and N are parallel, they touch, and rock of the age between them is missing.'
- id: geology/deep-time-structure-and-earthquakes/index-fossils-and-the-geologic-time-scale/ladder/rung-4-fossils-that-disagree
  title: 'Rung 4: fossils that disagree'
  q: A gravel holds worn, rounded pieces of species V, which lived from 460 to 450 million years ago, and whole, delicate shells of species W, which lived from 75 to 70. The shells of W lie at every level of the gravel, from the bottom to the top, each one buried where it lived as the gravel built up around it. When was the gravel laid down?
  steps:
  - do: 'Try the overlap: there is none.'
    because: V was gone by 450 and W appeared at 75, so the two were never alive together.
  - do: Treat V as a scrap of older rock.
    because: Its pieces are rounded, as if a stream had carried them. A fossil worn out of an old layer and buried again is an inclusion, and inclusions are older than what holds them.
  - do: Date the gravel by W.
    because: Delicate, whole shells at every level, buried where they lived, were not carried in from an older rock. W lived there all the while the gravel was laid down.
  a: Between 75 and 70 million years ago
  check: At 72 million years ago W was alive, and pieces of V could be there only as worn scraps, which is what they are. At 455 there was no W to live in the gravel.
```

## Flash cards

```quarry-flash
- id: geology/deep-time-structure-and-earthquakes/index-fossils-and-the-geologic-time-scale/flash/correlation
  q: correlation
  a: Matching layers from place to place
- id: geology/deep-time-structure-and-earthquakes/index-fossils-and-the-geologic-time-scale/flash/faunal-succession
  q: faunal succession
  a: Fossils follow one another in the same overall order wherever the layers are found, though at any one place some may be missing.
- id: geology/deep-time-structure-and-earthquakes/index-fossils-and-the-geologic-time-scale/flash/when-did-the-paleozoic-mesozoic-and
  q: When did the Paleozoic, Mesozoic and Cenozoic eras begin?
  a: "538.8, 251.9 and 66.0 million years ago."
- id: geology/deep-time-structure-and-earthquakes/index-fossils-and-the-geologic-time-scale/flash/one-species-lived-from-90-to
  q: One species lived from 90 to 80 million years ago, another from 84 to 70. A layer that settled quickly holds both. Neither was washed in from older rock, and nothing has stirred the layer since. How old is it?
  a: Between 84 and 80 million years old, the time when both were alive.
```
