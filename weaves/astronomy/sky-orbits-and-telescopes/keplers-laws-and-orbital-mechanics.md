---
id: "9ebfb861-a609-520c-8e52-b24614585cde"
slug: keplers-laws-and-orbital-mechanics
title: Kepler's laws and gravity
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/sky-orbits-and-telescopes/keplers-laws-and-orbital-mechanics
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Kepler's laws and gravity

## In plain words

Mercury needs 88 days for one trip around the Sun. Earth needs a year, and Neptune 165 years. All the planets keep the same three rules. Johannes Kepler published them in 1609 and 1619, and they are called **Kepler's laws**. First, the path is an ellipse, which is a circle stretched one way, and the Sun sits off its center. Second, a planet hurries when it is near the Sun and slows down when it is far. Third, the wider the path, the longer the year, and one short formula links the two for every planet. The rules hold for asteroids as well, for comets that keep coming back, and with one small change for the planets of other stars. Kepler could say how planets move. Why they move so came later, with Newton: the answer is gravity.

## Picture

```quarry-visual
kind: fntable
params:
  in: a (AU)
  out: P (years)
  x:
  - 0.387
  - 0.723
  - 1
  - 1.524
  - 2.77
  - 5.2
  "y":
  - 0.241
  - 0.615
  - 1
  - 1.88
  - 4.61
  - 11.9
  eval:
  - 2.77
caption: Half the long axis of the orbit, a, and the time for one round, P, for Mercury, Venus, Earth, Mars, the asteroid Ceres (marked) and Jupiter. In every column P × P equals a × a × a, up to rounding. For Ceres both give about 21.3.
```

![A table of the inputs a (AU) and the outputs P (years): 0.387 gives 0.241, 0.723 gives 0.615, 1 gives 1, 1.524 gives 1.88, 2.77 gives 4.61 and 5.2 gives 11.9.](./assets/diagrams/keplers-laws-and-orbital-mechanics-picture-1.svg)

## Why it works

In 1687 Isaac Newton showed that one force explains all three laws. The Sun pulls each planet straight toward itself, and the pull weakens with the square of the distance. A pull that points straight at the Sun can speed a planet up or turn its path, but it cannot change how much area the line to the Sun sweeps each day. That gives the second law. Farther out the pull is weaker, so a planet there is turned more gently and goes more slowly, and it has a longer way around. Both make its year longer, which is the third law. The next lesson works it out in numbers.

## The rule

1. A planet's orbit is an ellipse with the Sun at one focus.
2. The line from the Sun to the planet sweeps equal areas in equal times.
3. P² = a³ for a planet, an asteroid or a returning comet on its orbit around the Sun, with the period P in years and the semi-major axis a in AU. Around a star of M Sun masses, M P² = a³.
The third law leaves out the orbiting body's own mass, which is small beside that of the star, and all three leave out the weak pulls of the other planets.

## How to do it

1. For an orbit around the Sun, in years and AU, use P = a^{3/2} = √{a³}, or the other way a = P^{2/3} = ∛(P²).
2. If you know the nearest and the farthest distance, a is half of their sum.
3. For the two ends of the orbit, use a(1 − e) and a(1 + e).
4. To compare the speeds at those two ends, use this: distance × speed at one end = distance × speed at the other. Leave it at the two ends. In between, the planet does not move at a right angle to the line to the Sun, and the rule fails.
5. Around another star, divide a³ by M before you take the square root.

## Worked example

```quarry-example
id: astronomy/sky-orbits-and-telescopes/keplers-laws-and-orbital-mechanics/example
title: The year of an asteroid
q: An asteroid comes to 1.5 AU from the Sun at its nearest and goes out to 3.5 AU at its farthest. Find its semi-major axis, its eccentricity and its period.
steps:
- do: a = [[1.5 + 3.5|2]] = 2.5 AU.
  because: The nearest and the farthest distance together make the whole long axis, 2a.
- do: e = [[3.5 − 1.5|3.5 + 1.5]] = [[2.0|5.0]] = 0.40.
  because: The difference is 2ae and the sum is 2a. Dividing leaves e.
- do: P² = 2.5³ = 15.625, so P = √{15.625} ≈ 3.95 years.
  because: Kepler's third law, in AU and years. The eccentricity does not enter.
a: |-
  a = 2.5 AU
  e = 0.40
  P ≈ 3.95 years
check: a(1 − e) = 2.5 × 0.60 = 1.5 AU and a(1 + e) = 2.5 × 1.40 = 3.5 AU. And 3.95² ≈ 15.6.
```

## The trap

Putting days or kilometers into P² = a³. The short form works only in years and AU, and only around a star with the mass of the Sun. With days or kilometers the two sides do not match. For the Moon or a satellite, the center is Earth and not the Sun, and you need the formula of the next lesson.

## Other ways to see it

```quarry-ways
- label: With two pegs and a loop of string
  text: Take a board with two blunt pegs in it, lay a loop of string around them, and draw with a pencil that keeps the loop tight. The curve is an **ellipse**, and each peg stands at a **focus**. Kepler's first law says that an orbit is an ellipse with the Sun at one focus. At the other focus there is nothing.
  visual:
    kind: conic_section
    params:
      view: ellipse
    caption: 'A strongly stretched ellipse. Half its long axis is 5 and each focus is 3 from the center. Planets'' orbits are far rounder: drawn at this size, Earth''s would look like a circle.'
- label: As slices of a pie
  text: Draw a line from the Sun to a planet and let it sweep along for 30 days. Kepler's second law says that the line sweeps the same area in every 30 days, wherever the planet is. Near the Sun the line is short, so the planet must run far to fill the slice. Far from the Sun the line is long, and a short walk fills it. So a planet is fastest at its nearest point and slowest at its farthest.
- label: With small numbers
  text: 'Compare two planets that move on circles, one at 1 AU and one at 4 AU. The second path is 4 times as long. If both moved equally fast, the outer year would be 4 times as long. In fact it is 8 times as long, because 8 × 8 = 64 = 4 × 4 × 4. The outer planet also moves at half the speed. That is Kepler''s third law: P² = a³.'
```

## Going further

```quarry-parts
- title: First, the Sun in the middle
  plain: People long took Earth for the center of everything. The planets made that hard to believe. Mars drifts east among the stars for about two years, then stops, runs back to the west for some ten weeks, stops again and goes on east. The backward run is called **retrograde motion**. In 1543 Nicolaus Copernicus published a plan with the Sun in the middle, and in it the backward run is no riddle. Earth is on an inner, faster track. When it overtakes Mars, Mars seems to slip back, as a slower car does while you pass it.
  facts:
  - In 1610 Galileo Galilei turned a telescope to the sky and saw four moons going around Jupiter. So not everything goes around Earth.
  - He also saw Venus change from a thin crescent to a nearly full disk. To look nearly full, Venus must be beyond the Sun as seen from us. So Venus goes around the Sun.
  - Tycho Brahe had measured the places of the planets for many years, by eye and with great care. Kepler worked with his numbers. No circle would fit those of Mars, and an ellipse did.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Direction of Mars (degrees east)
        data:
          values:
          - t: -120
            dir: -22.3
          - t: -112
            dir: -17.8
          - t: -104
            dir: -13.6
          - t: -96
            dir: -9.5
          - t: -88
            dir: -5.8
          - t: -80
            dir: -2.3
          - t: -72
            dir: 0.8
          - t: -64
            dir: 3.5
          - t: -56
            dir: 5.6
          - t: -48
            dir: 7.1
          - t: -40
            dir: 7.9
          - t: -32
            dir: 7.8
          - t: -24
            dir: 6.9
          - t: -16
            dir: 5.2
          - t: -8
            dir: 2.8
          - t: 0
            dir: 0
          - t: 8
            dir: -2.8
          - t: 16
            dir: -5.2
          - t: 24
            dir: -6.9
          - t: 32
            dir: -7.8
          - t: 40
            dir: -7.9
          - t: 48
            dir: -7.1
          - t: 56
            dir: -5.6
          - t: 64
            dir: -3.5
          - t: 72
            dir: -0.8
          - t: 80
            dir: 2.3
          - t: 88
            dir: 5.8
          - t: 96
            dir: 9.5
          - t: 104
            dir: 13.6
          - t: 112
            dir: 17.8
          - t: 120
            dir: 22.3
        layer:
        - mark: line
          encoding:
            x:
              field: t
              type: quantitative
              title: Days from closest approach
              scale:
                domain:
                - -120
                - 120
            "y":
              field: dir
              type: quantitative
              title: Degrees east
              scale:
                domain:
                - -25
                - 25
        - mark: text
          data:
            values:
            - t: -36.3
              dir: 7.97
              label: turns back
            - t: 0
              dir: 0
              label: moves west
            - t: 36.3
              dir: -7.97
              label: turns again
          encoding:
            x:
              field: t
              type: quantitative
            "y":
              field: dir
              type: quantitative
            text:
              field: label
    caption: 'The direction in which Mars is seen, worked out for two circular orbits of 1 AU and 1.52 AU. The curve climbs while Mars moves east. For about 72 days around the closest approach it falls: Mars moves west.'
  example:
    id: astronomy/sky-orbits-and-telescopes/keplers-laws-and-orbital-mechanics/parts/first-the-sun-in-the-middle/example
    title: How often Earth passes Mars
    q: Earth goes around the Sun in 1.000 year and Mars in 1.881 years. How often does Earth overtake Mars?
    steps:
    - do: '[[1|S]] = [[1|1.000]] − [[1|1.881]] ≈ 1 − 0.5316 = 0.4684 per year.'
      because: This is the lapping rule from the phases of the Moon. Earth is the fast one.
    - do: S = [[1|0.4684]] ≈ 2.135 years.
      because: Turn both sides over.
    a: every 2.135 years, about 780 days
    check: In 2.135 years Earth makes 2.135 rounds and Mars 2.135 ÷ 1.881 ≈ 1.135. The difference is one round.
- title: The parts of an orbit
  plain: Two numbers give an ellipse its size and its shape. The **semi-major axis**, a, is half of the long axis. The **eccentricity**, e, is the distance from the center to a focus divided by a. It is 0 for a circle and comes close to 1 for a long, thin orbit. The point nearest the Sun is the **perihelion**, and the farthest is the **aphelion**.
  facts:
  - Nearest distance = a(1 − e). Farthest distance = a(1 + e).
  - Added together they make 2a, so a is the middle of the two. And e is their difference divided by their sum.
  - 'Eccentricities: Venus 0.007, Earth 0.017, Mars 0.094, Mercury 0.206. Many comets have more than 0.9.'
- title: Around other stars
  plain: A star with more mass pulls harder, so a planet on an orbit of the same size goes around in less time. The third law takes this in with one more letter. Let M be the mass of the star, counted in Suns. Then M × P² = a³, with P in years and a in AU as before.
  facts:
  - For the Sun M = 1, and P² = a³ comes back.
  - 'Read the other way, M = [[a³|P²]]: time one round, measure the size of the orbit, and you have weighed the star.'
  - If the two bodies are close in mass, as in many pairs of stars, M is the sum of the two, and a belongs to the orbit of one as seen from the other.
```

## Common mistakes

```quarry-counter
- wrong: A long, thin orbit takes more time than a circle with the same semi-major axis.
  why: The planet on the thin orbit goes farther out, but it also comes closer in, where it is fast. In the third law there is only a, and nothing about the shape.
  right: With a = 9 AU every orbit takes 27 years, thin or round.
- wrong: The Sun is at the center of Earth's orbit.
  why: It is at a focus, 0.017 × 149.6 million km ≈ 2.5 million km from the center.
  right: That offset is why Earth is nearer in January than in July.
- wrong: In retrograde motion a planet turns around and flies back.
  why: The planet keeps going the same way around the Sun. Only the direction in which we see it swings back, while Earth passes.
  right: Retrograde motion is a change in our view, not in the planet's path.
```

## Tips

- The second law follows one planet around its own orbit. The third law compares different orbits around the same star.
- Check the direction for an orbit around the Sun. For a above 1 AU, P is above 1 year and its number is larger than that of a. For a below 1 AU, P is below 1 year and its number is the smaller one.

## Reminders

```quarry-remind
- skill: Laps of two bodies
  text: The faster of two bodies laps the slower one every S, with [[1|S]] = [[1|P_{fast}]] − [[1|P_{slow}]].
- skill: Fraction exponents
  text: 'a^{3/2} means the square root of a³: 4^{3/2} = √{64} = 8.'
```

## Practice ladder

```quarry-ladder
- id: astronomy/sky-orbits-and-telescopes/keplers-laws-and-orbital-mechanics/ladder/rung-1-from-size-to-year
  title: 'Rung 1: from size to year'
  q: A small body goes around the Sun with a = 2.25 AU. How long is its year?
  steps:
  - do: P = √{a³} = (√{a})³.
    because: The order of the root and the cube does not matter. Taking the root first keeps the numbers small.
  - do: √{2.25} = 1.5 and 1.5³ = 3.375.
    because: "1.5 × 1.5 = 2.25, and 2.25 × 1.5 = 3.375."
  a: "3.375 years"
  check: "3.375² ≈ 11.39 and 2.25³ ≈ 11.39."
- id: astronomy/sky-orbits-and-telescopes/keplers-laws-and-orbital-mechanics/ladder/rung-2-from-year-to-size
  title: 'Rung 2: from year to size'
  q: A comet comes back every 125 years. What is its semi-major axis?
  steps:
  - do: a = ∛(P²) = (∛125)².
    because: Solve P² = a³ for a. Again the root may come first.
  - do: ∛125 = 5 and 5² = 25.
    because: "5 × 5 × 5 = 125."
  a: "25 AU"
  check: "25³ = 15,625 and 125² = 15,625."
- id: astronomy/sky-orbits-and-telescopes/keplers-laws-and-orbital-mechanics/ladder/rung-3-fast-near-slow-far
  title: 'Rung 3: fast near, slow far'
  q: A comet passes the Sun at its nearest point, 0.80 AU away, at 46.3 km/s. Its farthest point is 24 AU from the Sun. How fast is it there?
  steps:
  - do: In a short time t it sweeps a thin triangle of area [[1|2]] × distance × speed × t.
    because: At the two ends of the long axis the comet moves at a right angle to the line to the Sun, so speed × t is the base and the distance is the height.
  - do: 'Equal areas in equal times: 0.80 × 46.3 = 24 × v.'
    because: The factors [[1|2]] and t are the same on both sides.
  - do: v = [[0.80 × 46.3|24]] ≈ 1.54 km/s.
    because: Divide by 24.
  a: about 1.54 km/s
  check: It is 24 ÷ 0.80 = 30 times as far out, and 46.3 ÷ 30 ≈ 1.54.
- id: astronomy/sky-orbits-and-telescopes/keplers-laws-and-orbital-mechanics/ladder/rung-4-a-planet-of-a-small-star
  title: 'Rung 4: a planet of a small star'
  q: A star has half the mass of the Sun, M = 0.50. A planet goes around it in 40.0 days. How large is its orbit?
  steps:
  - do: P = [[40.0|365.25]] ≈ 0.1095 year.
    because: The formula wants years.
  - do: a³ = M P² = 0.50 × 0.1095² ≈ 0.00600.
    because: The third law for a star of M Sun masses.
  - do: a = ∛0.00600 ≈ 0.182 AU.
    because: Take the cube root. A calculator gives it as 0.00600^{1/3}.
  a: about 0.18 AU
  check: '[[a³|P²]] = [[0.182³|0.1095²]] ≈ [[0.00603|0.01199]] ≈ 0.50, the mass of the star.'
```

## Flash cards

```quarry-flash
- id: astronomy/sky-orbits-and-telescopes/keplers-laws-and-orbital-mechanics/flash/what-does-kepler-s-second-law
  q: Where on its orbit is a planet fastest, and which law says so?
  a: At its nearest point to the Sun. By Kepler's second law the line to the Sun sweeps equal areas in equal times, and there the line is shortest.
- id: astronomy/sky-orbits-and-telescopes/keplers-laws-and-orbital-mechanics/flash/a-body-orbits-the-sun-at
  q: A body orbits the Sun with a = 100 AU. How long is its year?
  a: "1,000 years, because (√{100})³ = 10³ = 1,000."
- id: astronomy/sky-orbits-and-telescopes/keplers-laws-and-orbital-mechanics/flash/why-does-mars-sometimes-move-backward
  q: Why does Mars sometimes move backward among the stars?
  a: Earth overtakes it on an inner, faster track, so Mars seems to slip back for a while.
- id: astronomy/sky-orbits-and-telescopes/keplers-laws-and-orbital-mechanics/flash/kepler-s-laws
  q: Kepler's laws
  a: "1. A planet's orbit is an ellipse with the Sun at one focus. 2. The line from the Sun to the planet sweeps equal areas in equal times. 3. P² = a³ for a planet, an asteroid or a returning comet on its orbit around the Sun, with the period P in years and the semi-major axis a in AU."
```
