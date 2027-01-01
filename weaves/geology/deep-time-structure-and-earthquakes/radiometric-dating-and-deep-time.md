---
id: "29d635b8-a03f-5618-8c4e-f05531447c88"
slug: radiometric-dating-and-deep-time
title: Radiometric dating and half-life
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: geology/deep-time-structure-and-earthquakes/radiometric-dating-and-deep-time
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Radiometric dating and half-life

## In plain words

Picture a huge crowd in which everybody tosses a coin once an hour and leaves on heads. Nobody can say who goes next, yet after one hour about half are left, and after two hours about a quarter. Some atoms behave like that crowd. At a moment nobody can predict, each one changes into another kind of atom, and that change is radioactive decay. The starting atom is the **parent**, and what it turns into is the **daughter**. A crystal can hold billions of parents, and in a crowd that size the same share changes in the same time. The time in which half of the parents change is the **half-life**. After one half-life 1 in 2 is left, after two 1 in 4, after three 1 in 8. So a crystal that locked in parents when it formed is a clock. Count the parents and the daughters in it today, and you can work out how many half-lives have gone by.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - "n": 0
        pct: 100
      - "n": 0.5
        pct: 70.7
      - "n": 1
        pct: 50
      - "n": 1.5
        pct: 35.4
      - "n": 2
        pct: 25
      - "n": 2.5
        pct: 17.7
      - "n": 3
        pct: 12.5
      - "n": 3.5
        pct: 8.8
      - "n": 4
        pct: 6.25
    encoding:
      x:
        field: "n"
        type: quantitative
        title: Half-lives gone by
      "y":
        field: pct
        type: quantitative
        title: Percent of atoms
    layer:
    - mark: line
    - mark:
        type: line
        strokeDash:
        - 5
        - 3
      data:
        values:
        - "n": 0
          pct: 0
        - "n": 0.5
          pct: 29.3
        - "n": 1
          pct: 50
        - "n": 1.5
          pct: 64.6
        - "n": 2
          pct: 75
        - "n": 2.5
          pct: 82.3
        - "n": 3
          pct: 87.5
        - "n": 3.5
          pct: 91.2
        - "n": 4
          pct: 93.75
    - mark: text
      data:
        values:
        - "n": 3.2
          pct: 13
          label: parents
        - "n": 3.2
          pct: 74
          label: daughters
      encoding:
        text:
          field: label
caption: In a closed crystal that began with no daughter, and where each decay leaves one daughter, the solid line of parents falls while the dashed line of daughters rises. They cross at one half-life, and together they always make 100%.
```

![Percent of atoms by Half-lives gone by. Solid line: from 100 at 0 down to 6.25 at 4. Dashed line: from 0 at 0 up to 93.75 at 4. Marked: parents and daughters.](./assets/diagrams/radiometric-dating-and-deep-time-picture-1.svg)

## Why it works

Decay happens in the nucleus, the tiny core of the atom. Heat, pressure and chemistry in the crust act on the electrons around it, so burial leaves the half-life as good as unchanged. An atom does not wear out, either: its chance of decaying in the next year is the same however old it is. So each year takes a fixed share of the parents that remain, and a fixed share means that every halving takes equally long. What heat can do is loosen the crystal, so that daughters leak away. That is why a date is only as good as the crystal is tight.

## The rule

With half-life T and N_{0} parents at the start, the parents left after time t are N(t) = N_{0} · ([[1|2]])^{t/T}. Take a crystal that began with no daughter and has neither gained nor lost atoms (a **closed system**), and a parent whose every decay leaves one daughter that you count. Then N_{0} = P + D, and the age is t = T · log(1 + [[D|P]]) ÷ log 2.

## How to do it

1. Ask what the sample is. Something that once lived and is under about 50,000 years old: carbon-14. A crystal from molten rock: potassium or uranium.
2. Ask what moment the date marks. A crystal's clock starts when it has cooled enough to hold its daughters. Carbon-14 starts when living tissue stops taking in new carbon, most often at death.
3. If every decay leaves one daughter that you count, add P and D to get the parents at the start, and find the share left, [[P|P + D]]. For potassium-40 only about 0.107 of the decays make argon-40, so use t = T · log(1 + [[D|0.107 · P]]) ÷ log 2, where D is the argon-40 that decay made in the crystal and that stayed there.
4. If the share is [[1|2]], [[1|4]], [[1|8]] and so on, count the halvings and multiply by the half-life.
5. If it is not, find the number of half-lives from log(1 + [[D|P]]) ÷ log 2, then multiply by the half-life. For potassium-40 put 0.107 · P in place of P.
6. Hold the date against the layers. It has to fit the order you found without it.

## Table

```quarry-table
head:
- Clock
- Half-life
- What it dates
rows:
- - Carbon-14 to nitrogen-14
  - about 5,730 years
  - Wood, charcoal, bone and shell, back to about 50,000 years
- - Uranium-235 to lead-207
  - "704 million years"
  - Zircon crystals in igneous rock and volcanic ash
- - Potassium-40 to argon-40
  - "1.25 billion years"
  - Volcanic rock. Only about 1 decay in 9 makes argon, so its age formula has an extra factor
- - Uranium-238 to lead-206
  - "4.47 billion years"
  - Zircon again, a second clock in the same crystal
```

## Worked example

```quarry-example
id: geology/deep-time-structure-and-earthquakes/radiometric-dating-and-deep-time/example
title: A zircon counted in halvings
q: Zircon is a hard crystal that takes in uranium as it grows and shuts lead out. One zircon from a granite has stayed closed since it grew. It holds 420 atoms of lead-207 for every 60 atoms of uranium-235. How long ago did it crystallize? The half-life is 704 million years.
steps:
- do: 'Parents at the start: 60 + 420 = 480.'
  because: Zircon shuts out nearly all lead as it grows, and this one stayed closed. So this lead-207 was once uranium-235, one atom for one atom.
- do: 'Share left: [[60|480]] = [[1|8]].'
  because: "60 parents remain out of 480."
- do: '[[1|8]] = ([[1|2]])³, so 3 half-lives have gone by.'
  because: "1 → [[1|2]] → [[1|4]] → [[1|8]] is three halvings."
- do: "3 · 704 = 2,112 million years."
  because: Each half-life lasts 704 million years.
a: About 2,112 million years ago, or 2.1 billion years
check: 'With the age formula: [[D|P]] = 420 ÷ 60 = 7, and log 8 = 3 · log 2, so log 8 ÷ log 2 = 3.'
```

## The trap

Reading [[D|P]] as if it were the share left. A ratio of 3 does not mean that [[1|3]] is left, and it does not mean three half-lives. It means 1 part parent and 3 parts daughter, so [[1|4]] is left and two half-lives have gone by.

## Other ways to see it

```quarry-ways
- label: As halves of what is left
  text: 'Each half-life takes half of what is left: first half of the start, then half of that half, and so on. So the curve drops fast at first and then ever more slowly: 1, [[1|2]], [[1|4]], [[1|8]], [[1|16]].'
  visual:
    kind: graph
    params:
      fn: exp
      base: 0.5
      xr:
      - 0
      - 5
      yr:
      - 0
      - 1.1
      points:
      - - 0
        - 1
        - all
      - - 1
        - 0.5
        - "1/2"
      - - 2
        - 0.25
        - "1/4"
      - - 3
        - 0.125
        - "1/8"
      - - 4
        - 0.0625
        - "1/16"
    caption: The share of parents left, against the number of half-lives gone by.
- label: By counting daughters
  text: 'Take a parent such as uranium-235, where each decay ends in one daughter that you count. If the crystal held no daughter at the start and has neither gained nor lost parents or daughters since, parents plus daughters today equal the parents at the start. So D daughters for every P parents tell the time: a ratio [[D|P]] of 1 is one half-life, 3 is two, 7 is three. In a name such as uranium-235 the number counts the particles in the nucleus; atoms of one element with different numbers are its isotopes.'
  visual:
    kind: fntable
    params:
      in: Half-lives
      out: D ÷ P
      x:
      - 0
      - 1
      - 2
      - 3
      - 4
      "y":
      - 0
      - 1
      - 3
      - 7
      - 15
      eval:
      - 2
    caption: After two half-lives 1 part in 4 is parent and 3 parts are daughter, so D ÷ P = 3.
- label: With base e
  text: 'Tables for geologists often list a decay constant λ (the Greek letter lambda) in place of the half-life. The number e, about 2.718, is a base for powers as 10 is, and ln is the logarithm to that base: ln 2 ≈ 0.693. With them the same curve is written N(t) = N_{0}e^{−λt}, where λ = [[ln 2|T]] and T is the half-life. A short half-life has a large λ.'
```

## Common mistakes

```quarry-counter
- wrong: Carbon-14 can date a dinosaur bone.
  why: The great dinosaurs died out 66 million years ago. After about 50,000 years, nearly nine half-lives, less than [[1|400]] of the carbon-14 is left, too little to tell from stray traces.
  right: Date a volcanic ash above the bone and one below it with uranium or potassium.
- wrong: The zircon grains in a sandstone give the age of the sandstone.
  why: The grains crystallized in some older rock, and wearing loose does not start their clocks over.
  right: 'They give a limit: the sandstone is younger than its youngest grain.'
```

## Tips

- For uranium in a zircon, write down P, D and P + D before anything else.
- In the formula any logarithm works, base 10 or base e, as long as both logs are the same kind.
- The daughter of carbon-14 is nitrogen-14, which cannot be told from the nitrogen that was in the sample already. So with carbon-14 you never count daughters: you compare the carbon-14 that is left with the level in living things.
- Real carbon-14 dates get corrections. The amount in the air has not been quite steady. And the carbon dissolved in water can start with another share of carbon-14 than the air, often a lower one in the sea, so the date of a shell may need a correction of its own.

## Reminders

```quarry-remind
- skill: Halving again and again
  text: '([[1|2]])³ = [[1|8]]: three halvings leave one part in eight.'
- skill: Relative dating and stratigraphy
  text: Superposition puts a layer between the ash below it and the ash above it, so two dated ashes give an oldest and a youngest limit for rock that has no clock of its own.
```

## Practice ladder

```quarry-ladder
- id: geology/deep-time-structure-and-earthquakes/radiometric-dating-and-deep-time/ladder/rung-1-count-down
  title: 'Rung 1: count down'
  q: A made-up isotope has a half-life of 20 days, and each decay leaves one daughter that does not decay. You start with 640 atoms of it and no daughters, in a closed box. About how many are left after 60 days, and how many daughters are there?
  steps:
  - do: "60 ÷ 20 = 3 half-lives."
    because: Count how many times 20 days fit.
  - do: "640 → 320 → 160 → 80."
    because: Halve what is left, three times.
  - do: 'Daughters: 640 − 80 = 560.'
    because: Each parent that is gone left one daughter.
  a: About 80 parents and 560 daughters
  check: "560 ÷ 80 = 7, the ratio that belongs to three half-lives."
- id: geology/deep-time-structure-and-earthquakes/radiometric-dating-and-deep-time/ladder/rung-1-radiocarbon-charcoal
  title: 'Rung 2: radiocarbon age of a twig in a packrat heap'
  q: Packrats still carry fresh juniper twigs to an old heap in a dry cave. Take each twig as a young shoot, bitten off in the year it grew. Each gram of carbon in this week's twig holds 32 times as much carbon-14 as a gram of carbon in a twig from the base of the heap. Carbon-14 has a half-life of 5,730 years. How many years ago was the base twig bitten off its tree?
  steps:
  - do: 'Turn the ratio into halvings: the base twig holds [[1|32]] of the fresh level, and [[1|32]] = ([[1|2]])⁵, so n = 5 half-lives have passed.'
    because: 'The fresh twig shows the level the base twig started from, taking the carbon-14 in the air as steady. Five halvings bring that level down: 1 → [[1|2]] → [[1|4]] → [[1|8]] → [[1|16]] → [[1|32]].'
  - do: 'Multiply by the half-life of carbon-14: t = 5 · 5,730 = 28,650 yr.'
    because: A growing tree keeps taking in carbon-14 from the air. Once the twig was bitten off, its carbon-14 only decayed, so the count starts there.
  a: About 28,650 years ago, taking the carbon-14 in the air as steady.
  check: 'With the age formula: for every atom left, 31 have decayed, so [[D|P]] = 31 and t = 5,730 · log 32 ÷ log 2 = 5,730 · 5 = 28,650 yr. That is inside the 50,000-year reach of carbon-14.'
- id: geology/deep-time-structure-and-earthquakes/radiometric-dating-and-deep-time/ladder/rung-3-not-a-whole-number-of-halvings
  title: 'Rung 3: not a whole number of halvings'
  q: A zircon grew in magma shortly before an eruption threw it out with the ash. It held no lead when it grew and has stayed closed since. It holds 30 atoms of lead-207 for every 100 atoms of uranium-235 (half-life 704 million years). How old is the ash?
  steps:
  - do: '[[D|P]] = 30 ÷ 100 = 0.30, so 1 + [[D|P]] = 1.30.'
    because: The formula needs the parents at the start over the parents now, 130 ÷ 100.
  - do: 'Half-lives: log 1.30 ÷ log 2 ≈ 0.11394 ÷ 0.30103 ≈ 0.3785.'
    because: This asks how many doublings make 1.30.
  - do: "0.3785 · 704 = 266.464, about 266 million years."
    because: Multiply the half-lives by their length.
  a: About 266 million years old
  check: 'Go forward again: ([[1|2]])^{0.3785} ≈ 0.769, and 100 ÷ 130 ≈ 0.769.'
- id: geology/deep-time-structure-and-earthquakes/radiometric-dating-and-deep-time/ladder/rung-2-bracketing-sedimentary-beds
  title: 'Rung 4: a layer between two ashes'
  q: A turtle was buried whole as mud settled over it, and the mud is now mudstone. The mudstone lies on a volcanic ash dated at 96.4 million years and under another dated at 94.9 million years. Both ashes fell from the air and were not moved again, and their dates come from crystals that grew shortly before each eruption. Zircon grains in the mudstone itself give 1,100 million years. How old is the turtle?
  steps:
  - do: The mudstone is younger than 96.4 and older than 94.9 million years.
    because: It lies on the first ash and under the second. Ash settles within days of an eruption, and its crystals grew shortly before it, so each date marks its own layer.
  - do: Set the 1,100 aside.
    because: Those grains are scraps of an older rock. Their clocks started when that rock crystallized and did not start over when they landed in mud.
  a: Between 96.4 and 94.9 million years old
  check: 'Every date fits the order: grains 1,100, lower ash 96.4, turtle, upper ash 94.9. Older things lie lower or inside.'
- id: geology/deep-time-structure-and-earthquakes/radiometric-dating-and-deep-time/ladder/rung-3-argon-loss-effect
  title: 'Rung 5: a clock that leaked'
  q: A crystal has lived through exactly one half-life of uranium-235, 704 million years, and holds 50 parents and 50 daughters. Then hot water passes through and carries off 20 of the daughters. What age does the formula give now, and is it too old or too young?
  steps:
  - do: 'New ratio: [[D|P]] = 30 ÷ 50 = 0.60.'
    because: "50 − 20 = 30 daughters are left, and the parents stayed."
  - do: 'Half-lives: log 1.60 ÷ log 2 ≈ 0.678.'
    because: The formula takes the 0.60 at face value.
  - do: "0.678 · 704 ≈ 477 million years."
    because: Multiply by the half-life.
  a: About 477 million years, which is too young
  check: 'Go forward: 2^{0.678} ≈ 1.60, which is 1 + 0.60. Fewer daughters look like less time, so a leak of daughters, with the parents all in place, pulls the age down. Here it hides 227 of the 704 million years.'
```

## Flash cards

```quarry-flash
- id: geology/deep-time-structure-and-earthquakes/radiometric-dating-and-deep-time/flash/half-life
  q: half-life
  a: The time in which half of the parents change.
- id: geology/deep-time-structure-and-earthquakes/radiometric-dating-and-deep-time/flash/a-crystal-holds-15-daughters-for
  q: A closed crystal that began with no lead holds 15 atoms of lead-207 for every atom of uranium-235. How many half-lives have gone by?
  a: Four. 1 part in 16 is parent, and [[1|16]] = ([[1|2]])^{4}.
- id: geology/deep-time-structure-and-earthquakes/radiometric-dating-and-deep-time/flash/daughters-leaked-out-of-a-crystal
  q: Daughters leaked out of a crystal, and its parents stayed. Is its age too old or too young?
  a: 'Too young: fewer daughters look like less time.'
```
