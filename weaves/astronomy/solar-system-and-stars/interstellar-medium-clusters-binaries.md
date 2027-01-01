---
id: f5d5ade5-c7d5-53d8-a0db-79015fd33d8f
slug: interstellar-medium-clusters-binaries
title: Nebulae, star clusters, binaries
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/solar-system-and-stars/interstellar-medium-clusters-binaries
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Nebulae, star clusters, binaries

## In plain words

On a clear night between November and March, look for the Pleiades, a little knot of six or seven blue-white stars. They are sisters. About 100 million years ago they were born together out of the **interstellar medium**, the thin mixture of gas and dust that lies between the stars. In its coldest and thickest clouds gravity wins, and the gas falls together into new stars, often hundreds or thousands of them at about the same time. Some stay together in a crowd, as these did, which is a star cluster. Many stay with one partner, two stars circling each other, and such a pair is a binary. That is good luck for us. A pair tells you how heavy its stars are, because an orbit depends on mass. A cluster tells you how old its stars are, because they all began together and the heavy ones run out of fuel first.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      A[Cold cloud] --> B[Stars are born]
      B --> C[A pair]
      B --> D[A cluster]
      C -->|orbit| E[Gives the masses]
      D -->|turnoff| F[Gives the age]
caption: One cloud makes many stars. A pair can be weighed by its orbit, and a cluster can be dated by its turnoff.
```

![Cold cloud leads to Stars are born. Stars are born leads to A pair and A cluster. A pair leads to Gives the masses (orbit). A cluster leads to Gives the age (turnoff).](./assets/diagrams/interstellar-medium-clusters-binaries-picture-1.svg)

## Why it works

Gravity ties the size and the period of an orbit to the mass that is pulling, so a pair can be weighed by its orbit. A star on its own has no orbit to show, and its mass is far harder to get. For age, think of fuel. A star's life is its fuel divided by the rate at which it uses it. The fuel goes up with the mass M, and the light goes up as about M^{3.5}, so the life goes as M ÷ M^{3.5} = M^{−2.5}. Heavy stars go first. In a cluster, the heaviest stars left on the main sequence are at the end of their time there, and that time is as long as the cluster is old.

## The rule

Weighing a pair: M_{1} + M_{2} = [[a³|P²]] and M_{1} a_{1} = M_{2} a_{2}, with masses in Suns, P in years and distances in AU. On circular orbits a_{1} and a_{2} are the stars' distances from the balance point, and a = a_{1} + a_{2} is the distance between them. On ovals, take half the long axis of each orbit. Dating a cluster: its age is about 10 billion years × M^{−2.5}, where M is the mass, in Suns, of the stars at the **main-sequence turnoff**, the bright end of what is left of the main sequence. This is fair for M from about 0.5 to 20.

## How to do it

1. For a pair, get the distance a into AU and the period P into years.
2. Work out [[a³|P²]]. That is the two masses together, in Suns.
3. Split it in the opposite ratio to the distances from the balance point: the closer star gets the larger share.
4. For a cluster, draw its H-R diagram and find the turnoff, where the crowded part of the main sequence stops. Leave out a stray star or two above it.
5. Take their mass M and work out 10 billion years × M^{−2.5}.

## Table

```quarry-table
head:
- Property
- Open cluster
- Globular cluster
rows:
- - Stars
  - tens to a few thousand
  - tens of thousands to millions
- - Shape
  - loose, no clear edge
  - a tight ball
- - Where in our galaxy
  - in the flat disk
  - mostly in the halo, the round region around the disk
- - Age
  - from newborn to a few billion years, seldom more
  - mostly 11 to 13 billion years
- - Elements heavier than helium
  - about as much as in the Sun
  - much less than in the Sun
```

## Worked example

```quarry-example
title: Weighing two stars
q: Two stars circle each other once every 28 years and stay 14 AU apart. The first stays 6 AU from the balance point and the second 8 AU. What is the mass of each star, in Suns?
steps:
- do: M_{1} + M_{2} = [[14³|28²]] = [[2,744|784]] = 3.5 Suns.
  because: With AU and years, the distance cubed over the period squared is the total mass in Suns.
- do: M_{1} × 6 = M_{2} × 8, so M_{1} = [[8|6]] M_{2} = [[4|3]] M_{2}.
  because: The two sides balance about the point, and the closer star is the heavier.
- do: '[[4|3]] M_{2} + M_{2} = [[7|3]] M_{2} = 3.5, so M_{2} = 3.5 × [[3|7]] = 1.5 Suns.'
  because: Put the ratio into the total and solve for one mass.
- do: M_{1} = 3.5 − 1.5 = 2.0 Suns.
  because: The two masses add up to the total.
a: |-
  First star: 2.0 Suns
  Second star: 1.5 Suns
check: "2.0 × 6 = 12 and 1.5 × 8 = 12, and (2.0 + 1.5) × 28² = 2,744 = 14³."
id: astronomy/solar-system-and-stars/interstellar-medium-clusters-binaries/example
```

## The trap

Putting days or kilometers into M_{1} + M_{2} = [[a³|P²]]. The rule gives Suns only when a is in AU and P is in years. Change the units first.

## Other ways to see it

```quarry-ways
- label: A pair, as a seesaw
  text: Two stars circle a balance point that lies between them, like two people on a seesaw that turns. The heavier one sits closer in. If one star is twice as far from the point as the other, it is half as heavy.
  visual:
    kind: note
    params:
      lines:
      - M_{1} a_{1} = M_{2} a_{2}
      - "2.0 × 6 = 12"
      - "1.5 × 8 = 12"
    caption: A star of 2.0 Suns at 6 AU balances one of 1.5 Suns at 8 AU.
- label: A cluster, as a box of candles
  text: 'Suppose somebody lit a box of candles, all at one moment, and that each kind of candle burns for a known time: the big ones flare and are gone in an hour, the small ones last all night. You walk in later. Find the kind that is guttering out as you watch. The time that kind burns for is how long ago the box was lit.'
```

## Ways to say and write it

```quarry-forms
words: the two masses together, in Suns, are the size of the orbit in AU, cubed, over the period in years, squared
sentence: An orbit weighs a pair of stars, and the turnoff dates a cluster.
math:
- M_{1} + M_{2} = [[a³|P²]]
- M_{1} a_{1} = M_{2} a_{2}
- age ≈ 10 billion years × M^{−2.5}
analogy: You can judge how strong two people in a tug of war are only while they pull against each other. A lone star has nobody at the other end of the rope.
```

## Strategy

```quarry-strategy
title: Which question are you asking?
steps:
- Decide whether you want a mass or an age.
- For a mass, look for a partner and its orbit.
- For an age, look for the cluster the star belongs to.
flow:
- ask: Is the star one of a pair with a measured orbit?
  "yes": Use a³ ÷ P² for the two masses together, then the balance point to split them.
  "no": Go on.
- ask: Does the star belong to a cluster?
  "yes": Find the turnoff, read its mass, and work out the age.
  "no": Its mass and age have to be estimated from its light and temperature, with models of stars.
```

## Going further

```quarry-parts
- title: 'Gas: clouds that glow, reflect or hide'
  plain: A cloud in space is called a nebula. Near hot young O and B stars, ultraviolet light tears the electrons off hydrogen atoms. When they join up again the gas glows red, and astronomers call such a region an H II region, said "H two". A dusty cloud near a star can shine by reflected light. It looks blue, because small grains scatter blue light best. A thick cloud with no star to light it shows as a black patch against the stars behind it.
  facts:
  - By mass the interstellar medium is about 99% gas, nearly all of it hydrogen and helium, and about 1% dust.
  - In the coldest clouds, at 10 to 20 K, hydrogen atoms pair up as molecules. These molecular clouds are where stars form.
  - The gas of an H II region is at about 10,000 K. Its red glow is the hydrogen line at 656.3 nanometers.
  visual:
    kind: value_rows
    params:
      headings:
      - Nebula
      - What you see
      rows:
      - - Emission
        - red glow
      - - Reflection
        - blue haze
      - - Dark
        - black patch
      focus: []
    caption: Three ways a cloud shows itself. An H II region is an emission nebula.
- title: 'Dust: dimmer and redder'
  plain: Grains of dust, as fine as smoke, take light out of a beam that passes through them. The dimming is called extinction. They take out more blue than red, so what gets through is redder, as the setting Sun is reddened by the air. That is interstellar reddening. It is not a Doppler shift. Dust changes the balance of the colors, but each spectral line stays at its own wavelength.
  facts:
  - Infrared light passes through dust far better than visible light does, so infrared telescopes can see stars being born inside dark clouds.
  - A star behind dust looks fainter. If you work out its distance from its brightness and forget the dust, you will think it is farther away than it is. A distance from parallax is not fooled.
- title: 'Clusters: reading the turnoff'
  plain: 'Draw the H-R diagram of a young cluster with many stars, and its main sequence reaches all the way up to hot blue ones. (A small cluster may never have had any, so this clock needs a rich one.) Come back in a billion years and the top has gone: those stars have used up the hydrogen in their cores and moved off to the right as giants. The main sequence is eaten away from the bright end down, like a candle. The place where the crowd of stars stops is the turnoff, and it is a clock.'
  facts:
  - The stars of a cluster are all at nearly the same distance from us. So, where the dust in front is the same for all of them, those that look brighter really are brighter, and the diagram can be drawn before the distance is known.
  - The two kinds of cluster are compared in the table of this lesson. The Pleiades are an open cluster.
  - A few stray blue stars may stand above the turnoff. Most of them have taken gas from a partner or merged with it, so they look younger than they are.
  visual:
    kind: fntable
    params:
      in: Turnoff mass (Suns)
      out: Age (billion years)
      x:
      - 5
      - 3
      - 2
      - 1.5
      - 1
      "y":
      - 0.18
      - 0.64
      - 1.8
      - 3.6
      - 10
      eval:
      - 2
    caption: The lighter the stars at the turnoff, the older the cluster. Ages from 10 billion years × M^{−2.5}.
- title: Three ways to catch a pair
  plain: In a visual binary you see both stars, and you can watch them go round each other. In a spectroscopic binary the lines of the spectrum swing to and fro as the stars come toward us and go away. Most of these pairs are too close together to be seen apart. In an eclipsing binary we see the orbit nearly edge on, so that one star passes in front of the other. On a circular orbit the light of the pair then dips twice in every lap.
  facts:
  - Nearly half of the stars like the Sun have at least one companion star.
  - 'An eclipsing binary in which the lines of both stars swing gives the most: both masses and both radii.'
  - On a circular orbit the deeper dip is the one in which the hotter star is covered.
  visual:
    kind: vega_lite
    params:
      spec:
        title: An eclipsing pair
        data:
          values:
          - lap: 0
            light: 100
          - lap: 0.2
            light: 100
          - lap: 0.24
            light: 60
          - lap: 0.26
            light: 60
          - lap: 0.3
            light: 100
          - lap: 0.7
            light: 100
          - lap: 0.74
            light: 85
          - lap: 0.76
            light: 85
          - lap: 0.8
            light: 100
          - lap: 1
            light: 100
        mark: line
        encoding:
          x:
            field: lap
            type: quantitative
            title: Part of one lap
          "y":
            field: light
            type: quantitative
            title: Light (%)
            scale:
              domain:
              - 50
              - 105
    caption: One lap of a made-up pair on a circular orbit. The light drops to 60% when the hotter star is covered and to 85% when the cooler one is, half a lap later.
```

## Common mistakes

```quarry-counter
- wrong: The brighter star of a pair must be the heavier one.
  why: That is safe only when both are on the main sequence. In some close pairs a swollen giant has lost gas to its partner and is now the lighter of the two.
  right: Let the orbit weigh them. The heavier star is the one nearer the balance point.
- wrong: A cluster full of bright blue stars must be an old one that has had time to grow.
  why: Bright blue stars on the main sequence are heavy, and heavy stars last only millions of years.
  right: Blue main-sequence stars mean the cluster is young.
```

## Tips

- Test the rule on Earth and the Sun: a = 1 AU and P = 1 year give a mass of 1 Sun.
- Color gone red, lines in place: dust. Lines moved: motion.

## Reminders

```quarry-remind
- skill: Kepler's laws and gravity
  text: 'For a planet of the Sun, P² = a³. Newton added the masses: (M_{1} + M_{2}) P² = a³, which works for any two bodies that circle each other.'
- skill: Parallax and the H-R diagram
  text: The main sequence runs from hot, bright, heavy stars at the upper left to cool, faint, light ones at the lower right. A cluster loses it from the upper left down.
```

## Practice ladder

```quarry-ladder
- title: 'Rung 1: how empty is empty?'
  q: A cubic centimeter of the air you breathe holds about 2.5 × 10¹⁹ molecules. A typical cubic centimeter between the stars holds about 1 atom. How wide a cube of space would hold as many atoms as one cubic centimeter of air holds molecules?
  steps:
  - do: The cube must have a volume of 2.5 × 10¹⁹ cubic centimeters.
    because: There is one atom in each.
  - do: 'Its side is the cube root: about 2.9 × 10⁶ cm.'
    because: "2.9³ ≈ 24.4, close to 25, and the cube root of 10¹⁸ is 10⁶; note that 2.5 × 10¹⁹ = 25 × 10¹⁸."
  - do: "2.9 × 10⁶ cm = 29 km."
    because: One kilometer is 10⁵ centimeters.
  a: A cube about 29 kilometers wide
  check: (2.9 × 10⁶)³ ≈ 2.4 × 10¹⁹, which is 2.5 × 10¹⁹ to within rounding.
  id: astronomy/solar-system-and-stars/interstellar-medium-clusters-binaries/ladder/rung-1-how-empty-is-empty
- title: 'Rung 2: a star of the wrong color'
  q: A star's spectrum has the lines of a hot blue class B star, and every line is at its laboratory wavelength. Yet the star looks orange. Is it cool, is it rushing away from us, or is something in the way?
  steps:
  - do: It is not cool.
    because: Which lines appear depends on the temperature of the surface, and these belong to a hot star.
  - do: It is not rushing away.
    because: Motion away from us would move every line to a longer wavelength, and these have not moved.
  - do: So dust lies between us and the star.
    because: Dust takes out more blue than red and leaves the lines where they are.
  a: Dust is in the way
  check: 'The answer can be tested: seen in infrared light, which passes through dust, the star should look much less dimmed.'
  id: astronomy/solar-system-and-stars/interstellar-medium-clusters-binaries/ladder/rung-2-a-star-of-the-wrong-color
- title: 'Rung 3: the age of a cluster'
  q: At the turnoff of a cluster the stars have 1.6 times the Sun's mass. About how old is the cluster?
  steps:
  - do: "1.6^{2.5} = 1.6² × √{1.6} ≈ 2.56 × 1.265 ≈ 3.24."
    because: A power of 2.5 is a square times a square root.
  - do: "10 billion ÷ 3.24 ≈ 3.1 billion years."
    because: 'A negative power means divide: M^{−2.5} = [[1|M^{2.5}]].'
  a: About 3 billion years
  check: 'By fuel and rate: the light is 1.6^{3.5} ≈ 5.18 Suns, and 1.6 ÷ 5.18 ≈ 0.309 of the Sun''s 10 billion years, which is 3.1 billion.'
  id: astronomy/solar-system-and-stars/interstellar-medium-clusters-binaries/ladder/rung-3-the-age-of-a-cluster
- title: 'Rung 4: a pair too close to see apart'
  q: The lines of a star swing in two sets, always in opposite directions, so it is really two stars. We see the orbit edge on, and it is circular. One star moves at 20 km/s and the other at 40 km/s, and a lap takes 100 days. Find the two masses. One AU is 1.496 × 10⁸ km.
  steps:
  - do: M_{1} ÷ M_{2} = 40 ÷ 20 = 2, where M_{1} is the slower star.
    because: Both go round in the same time, so the slower star has the smaller circle and is the heavier.
  - do: "2πa = (20 + 40) km/s × 100 × 86,400 s ≈ 5.18 × 10⁸ km, so a ≈ 8.25 × 10⁷ km ≈ 0.552 AU."
    because: The two circles together are as long as one circle of radius a = a_{1} + a_{2}. A day has 86,400 seconds.
  - do: P = 100 ÷ 365.25 ≈ 0.274 year.
    because: The rule takes years.
  - do: M_{1} + M_{2} = [[0.552³|0.274²]] ≈ [[0.168|0.0751]] ≈ 2.24 Suns.
    because: The distance cubed over the period squared.
  - do: M_{2} = 2.24 ÷ 3 ≈ 0.75 and M_{1} = 2 × 0.75 = 1.5 Suns.
    because: The masses are 2 parts and 1 part, 3 parts in all.
  a: About 1.5 Suns (the slower star) and 0.75 Suns (the faster one)
  check: "1.5 × 20 = 0.75 × 40 = 30, so the slower star balances the faster one. For the size of the two, (1.5 + 0.75) × 0.274² ≈ 0.169 and 0.552³ ≈ 0.168: the same up to rounding."
  id: astronomy/solar-system-and-stars/interstellar-medium-clusters-binaries/ladder/rung-4-a-pair-too-close-to-see-apart
```

## Flash cards

```quarry-flash
- q: Two stars circle each other at 1 AU with a period of half a year. What is their total mass?
  a: "4 Suns, because 1³ ÷ 0.5² = 1 ÷ 0.25 = 4."
  id: astronomy/solar-system-and-stars/interstellar-medium-clusters-binaries/flash/two-stars-circle-each-other-at
- q: Why does dust make a star look redder?
  a: It takes more blue light than red out of the beam.
  id: astronomy/solar-system-and-stars/interstellar-medium-clusters-binaries/flash/why-does-dust-make-a-star
- q: Which is older as a rule, an open cluster or a globular cluster?
  a: 'A globular cluster: most are 11 to 13 billion years old.'
  id: astronomy/solar-system-and-stars/interstellar-medium-clusters-binaries/flash/which-is-older-as-a-rule
- q: What does the turnoff of a cluster tell you?
  a: 'Its age: the stars at the turnoff are finishing the hydrogen in their cores.'
  id: astronomy/solar-system-and-stars/interstellar-medium-clusters-binaries/flash/what-does-the-turnoff-of-a
```
