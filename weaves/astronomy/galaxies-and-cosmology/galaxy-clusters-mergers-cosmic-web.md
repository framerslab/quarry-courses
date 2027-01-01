---
id: "7f808227-e1fa-599e-af5b-0f572fc83824"
slug: galaxy-clusters-mergers-cosmic-web
title: Galaxy clusters and cosmic web
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/galaxies-and-cosmology/galaxy-clusters-mergers-cosmic-web
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Galaxy clusters and cosmic web

## In plain words

Galaxies live in company. The Milky Way and the Andromeda galaxy, 2.5 million light-years apart, lead a small gathering of more than 50 galaxies called the **Local Group**. Larger gatherings, **galaxy clusters**, hold hundreds to thousands. Farther out still, groups and clusters line up along threads, called filaments, around huge regions with few galaxies, called voids. Think of soap foam, with thin walls and edges around empty bubbles. This pattern is the **cosmic web**. Looking far away also means looking back. Light that set out 5 billion years ago shows a galaxy as it was then, so by looking at many distances we can watch how galaxies grow.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Part
  - Found by
  - Share
  rows:
  - - Stars
    - Starlight
    - Least
  - - Hot gas
    - X-rays
    - More
  - - Dark matter
    - Bent light
    - Most
  focus:
  - 3
caption: The three parts of a galaxy cluster and their shares of its mass. The part that gives off no light has the most.
```

![Values compared in marked rows](./assets/diagrams/galaxy-clusters-mergers-cosmic-web-picture-1.svg)

## Why it works

The early universe was almost perfectly smooth, with some places very slightly denser than others. A denser place pulls in matter from around it, which makes it denser again, while emptier places lose matter. Over billions of years tiny differences grow into filaments, clusters and voids. Dark matter gathers first, because light does not push on it, and ordinary gas falls into the gathered dark matter and makes stars. Small things form first and join into larger ones: galaxies merge, and groups fall into clusters.

## The rule

For a cluster whose galaxies have had time to settle, a rough mass is M ≈ [[v² r|G]]. Here v is the typical full speed of its galaxies around the center: square every speed, take the average, then the square root. And r is the radius of the cluster. The result can be off by a factor of 2 or 3. Light with a lookback time t left when the universe was 13.8 billion years minus t old. In 1 billion years, something that moves at 1 km/s covers 1.02 kpc.

## How to do it

1. For a cluster's mass, put v in km/s and r in kpc into M ≈ [[v² r|G]] with G = 4.30 × 10⁻⁶. Remember that 1 Mpc = 1,000 kpc. If you have only speeds along the line of sight, first take away the speed of the cluster as a whole. Square each speed that is left, take the average, then the square root. Multiply that by √{3}, if the galaxies move in all three directions about equally.
2. Compare the answer with the mass of the stars and the gas. The gap is dark matter.
3. To date an event, subtract its lookback time from 13.8 billion years.
4. For a journey between galaxies, turn km/s into kpc per billion years by multiplying by 1.02, then divide the distance by that.

## Worked example

```quarry-example
id: astronomy/galaxies-and-cosmology/galaxy-clusters-mergers-cosmic-web/example
title: Weigh a cluster by its galaxies
q: The galaxies of a settled cluster move around its center at about 1,500 km/s, and the cluster has a radius of 1.5 Mpc. Its stars and hot gas add up to 1.2 × 10¹⁴ solar masses. Estimate the total mass. How many times the visible mass is that?
steps:
- do: r = 1.5 Mpc = 1,500 kpc.
  because: G = 4.30 × 10⁻⁶ goes with kpc.
- do: M ≈ [[1,500² × 1,500|4.30 × 10⁻⁶]] = [[3.375 × 10⁹|4.30 × 10⁻⁶]] ≈ 7.8 × 10¹⁴ solar masses.
  because: The speeds of the galaxies weigh everything that holds them.
- do: '[[7.8 × 10¹⁴|1.2 × 10¹⁴]] = 6.5.'
  because: Compare the mass that is needed with the mass that is seen.
a: About 7.8 × 10¹⁴ solar masses, some 6.5 times what is seen. Even if the estimate were 3 times too high, the visible matter would not be enough.
check: 'Backward: v = √{[[4.30 × 10⁻⁶ × 7.8 × 10¹⁴|1,500]]} ≈ √{2.24 × 10⁶} ≈ 1,500 km/s. And 6.5 × 1.2 × 10¹⁴ = 7.8 × 10¹⁴.'
```

## The trap

Picturing colliding galaxies as colliding cars. Galaxies are nearly all empty space, so their stars pass one another. What collides is gas. What changes the shape of the galaxies is gravity, which bends the paths of stars that never touch.

## Other ways to see it

```quarry-ways
- label: By what a cluster is made of
  text: 'The stars of the galaxies are the smallest share of a cluster''s mass. Between the galaxies lies gas at 30 to 100 million degrees, which glows in X-rays and has more mass than all the stars. Dark matter, around the galaxies and between them, has several times the mass of the gas and the stars together. Three separate scales say so: the speeds of the galaxies, the heat of the gas, and the bending of light from behind the cluster.'
- label: By a collision of galaxies
  text: Stars are so far apart that two galaxies can pass through each other with almost no two stars touching. Their gas clouds do run into each other. Squeezed gas bursts into new stars, called a starburst, and some of it sinks to the center, where it can feed a black hole and light up a quasar. Gravity pulls long tails of stars out of both. If the galaxies lack the speed to part, they settle into one, often an elliptical. That is a **galaxy merger**.
  visual:
    kind: value_rows
    params:
      headings:
      - In a merger
      - What happens
      rows:
      - - Stars
        - Pass by
      - - Gas clouds
        - Collide, shine
      - - Outer stars
        - Drawn to tails
      - - In the end
        - One galaxy
      focus:
      - 2
    caption: Four things that happen when two spirals merge. The gas is what collides.
- label: By a collision that sorted the matter
  text: In the Bullet Cluster, two clusters ran through each other. The galaxies passed. The hot gas, which is most of the ordinary matter, collided and lagged behind in the middle. Lensing shows that most of the mass went with the galaxies, not with the gas. So most of the mass there is something that passes through almost untouched, as dark matter should.
- label: By looking back in time
  text: The time that light has spent on its way is its **lookback time**. Early galaxies turn out to be smaller, richer in gas and less regular than those of today. New stars formed fastest about 10 billion years ago, and the rate has dropped since. Bright quasars were most common around the same era, when the universe was 2 to 3 billion years old.
```

## Common mistakes

```quarry-counter
- wrong: The Bullet Cluster can be explained by ordinary gas with stronger gravity.
  why: Then the bending of light would be strongest around the gas, where most of the ordinary matter is.
  right: The bending is strongest around the galaxies, away from the gas. Most of the mass is something other than the gas.
- wrong: Quasars are as common today as they ever were.
  why: Counts of quasars by distance peak at a lookback time of 10 to 12 billion years. Nearby ones are rare.
  right: Most giant black holes near us are quiet, because little gas reaches them.
```

## Tips

- Order of size: star, galaxy, group, cluster, filament.
- A void is not quite empty. It has far fewer galaxies than its surroundings.
- Far away means long ago. The farther the galaxy, the younger the universe you see it in.

## Reminders

```quarry-remind
- skill: Galaxies and dark matter
  text: Each galaxy sits in its own halo of dark matter. In a cluster, the galaxies and their halos sit inside one much larger halo.
- skill: General relativity and lensing
  text: Gravity bends light by an amount that depends on all the mass, so lensing weighs a cluster whatever it is made of.
```

## Practice ladder

```quarry-ladder
- id: astronomy/galaxies-and-cosmology/galaxy-clusters-mergers-cosmic-web/ladder/rung-1-dating-a-galaxy
  title: 'Rung 1: dating a galaxy'
  q: Light from a galaxy has been on its way for 9.5 billion years. How old was the universe when the light set out? What percent of its present age is that?
  steps:
  - do: "13.8 − 9.5 = 4.3 billion years."
    because: The universe is 13.8 billion years old, and the light left 9.5 billion years ago.
  - do: '[[4.3|13.8]] ≈ 0.31, or 31 percent.'
    because: Divide the age then by the age now.
  a: "4.3 billion years old, about 31 percent of its present age"
  check: "4.3 + 9.5 = 13.8, and 0.31 × 13.8 ≈ 4.3."
- id: astronomy/galaxies-and-cosmology/galaxy-clusters-mergers-cosmic-web/ladder/rung-2-marbles-and-plates
  title: 'Rung 2: marbles and plates'
  q: (a) Shrink the Sun, 1.39 × 10⁶ km across, to a marble 1 cm across. How far off is the nearest star system, which is really 4.0 × 10¹³ km away? (b) Shrink the Milky Way, 100,000 light-years across, to a plate 25 cm across. How far off is Andromeda, which is 2.5 million light-years away?
  steps:
  - do: (a) [[4.0 × 10¹³|1.39 × 10⁶]] ≈ 2.9 × 10⁷ Sun widths, so 2.9 × 10⁷ cm = 290 km.
    because: One Sun width is 1 cm on this scale, and 1 km is 100,000 cm.
  - do: (b) [[2,500,000|100,000]] = 25 plate widths, and 25 × 25 cm = 625 cm, or about 6 m.
    because: One galaxy width is 25 cm on this scale.
  a: (a) About 290 km. (b) About 6 m. Marbles 290 km apart almost never meet, but plates 6 m apart can. That is why galaxies collide and stars do not.
  check: "290 km ÷ 1 cm = 29 million widths between stars, against 25 widths between the galaxies."
- id: astronomy/galaxies-and-cosmology/galaxy-clusters-mergers-cosmic-web/ladder/rung-3-andromeda-is-coming
  title: 'Rung 3: Andromeda is coming'
  q: Andromeda is 770 kpc away and comes closer by 110 km each second. How long would it take to reach us at that steady speed? Give two reasons why the real story will differ.
  steps:
  - do: "110 × 1.02 ≈ 112 kpc in each billion years."
    because: "1 km/s covers 1.02 kpc in a billion years."
  - do: '[[770|112]] ≈ 6.9 billion years.'
    because: Time is distance divided by speed.
  - do: First, gravity speeds the two up as they near each other. Second, a sideways motion that is hard to measure, and the pull of neighbor galaxies, decide whether they hit or swing past.
    because: The steady-speed sum uses only the motion straight toward us.
  a: About 6.9 billion years at a steady speed. In truth gravity speeds the two up, so a direct hit would come sooner, and a motion sideways may make them miss. A study from 2024 puts the chance of a merger within 10 billion years at about one half.
  check: "112 kpc × 6.9 ≈ 773 kpc, which is 770 kpc up to rounding."
- id: astronomy/galaxies-and-cosmology/galaxy-clusters-mergers-cosmic-web/ladder/rung-4-could-galaxies-leave-a-void
  title: 'Rung 4: has it had time to settle?'
  q: The galaxies of a cluster 3.0 Mpc across move at about 1,500 km/s. How long does one crossing take? A filament is 30 Mpc long, and a galaxy drifts along it at 300 km/s. How long would it need for the whole length at that speed? Compare both times with the 13.8 billion years since the Big Bang.
  steps:
  - do: 'Cluster: 1,500 × 1.02 = 1,530 kpc in each billion years, and [[3,000|1,530]] ≈ 2.0 billion years.'
    because: "1 km/s covers 1.02 kpc in a billion years, and 3.0 Mpc is 3,000 kpc."
  - do: 'Filament: 300 × 1.02 = 306 kpc in each billion years, and [[30,000|306]] ≈ 98 billion years.'
    because: The same rule, with 30 Mpc = 30,000 kpc.
  - do: '[[13.8|2.0]] = 6.9 crossings of the cluster, and [[98|13.8]] ≈ 7.1 times the age of the universe for the filament.'
    because: Divide to compare each time with the age of the universe.
  a: About 2.0 billion years for the cluster and about 98 billion for the filament. At most about 7 crossings of the cluster fit into the age of the universe, so a cluster that gathered early has had time to settle, and one that gathered late may not. A galaxy that drifts at 300 km/s has had time for only about a seventh of the filament, so such drifts cannot have mixed it from end to end.
  check: At 1,500 km/s, 2.0 billion years give 1,530 × 2.0 = 3,060 kpc, about 3.0 Mpc. At 300 km/s, 98 billion years give 306 × 98 ≈ 30,000 kpc.
```

## Flash cards

```quarry-flash
- id: astronomy/galaxies-and-cosmology/galaxy-clusters-mergers-cosmic-web/flash/what-has-the-most-mass-in
  q: 'What has the most mass in a galaxy cluster: stars, hot gas or dark matter?'
  a: Dark matter. The hot gas comes second and the stars last.
- id: astronomy/galaxies-and-cosmology/galaxy-clusters-mergers-cosmic-web/flash/what-does-the-bullet-cluster-show
  q: What does the Bullet Cluster show?
  a: Most of its mass went through the collision with the galaxies, away from the gas. That mass is dark matter.
- id: astronomy/galaxies-and-cosmology/galaxy-clusters-mergers-cosmic-web/flash/what-happens-to-the-stars-when
  q: What happens to the stars when two galaxies collide?
  a: Almost none of them touch. Gravity changes their paths, and the gas clouds are what collide.
```
