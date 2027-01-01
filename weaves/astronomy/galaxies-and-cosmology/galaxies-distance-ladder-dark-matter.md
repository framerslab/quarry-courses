---
id: baca6579-7db3-59be-92b4-ee5bd09ffe37
slug: galaxies-distance-ladder-dark-matter
title: Galaxies and dark matter
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/galaxies-and-cosmology/galaxies-distance-ladder-dark-matter
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Galaxies and dark matter

## In plain words

A galaxy is a huge family of stars, gas and dust held together by gravity. Ours is the **Milky Way**, a disk about 100,000 light-years across, with the Sun roughly 27,000 light-years from the center. Two questions open up every other galaxy. How far away is it? Compare how bright something in it looks with how bright you know it really is. How heavy is it? Watch how fast its outer parts circle, because faster circling needs stronger gravity. The second question brought a surprise. Stars and gas far from the center move so fast that the matter we can see could not hold them. Something unseen adds its pull, and we call it **dark matter**.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Speed (km/s) in the Milky Way
    data:
      values:
      - r: 8.2
        v: 229
        Curve: Measured
      - r: 12
        v: 223
        Curve: Measured
      - r: 16
        v: 216
        Curve: Measured
      - r: 20
        v: 209
        Curve: Measured
      - r: 25
        v: 200
        Curve: Measured
      - r: 8.2
        v: 229
        Curve: Mass ends
      - r: 12
        v: 189
        Curve: Mass ends
      - r: 16
        v: 164
        Curve: Mass ends
      - r: 20
        v: 147
        Curve: Mass ends
      - r: 25
        v: 131
        Curve: Mass ends
    mark: line
    encoding:
      x:
        field: r
        type: quantitative
        title: Distance from center (kpc)
      "y":
        field: v
        type: quantitative
        title: Speed (km/s)
        scale:
          domain:
          - 0
          - 250
      color:
        field: Curve
        type: nominal
      strokeDash:
        field: Curve
        type: nominal
        scale:
          domain:
          - Measured
          - Mass ends
          range:
          - - 1
            - 0
          - - 6
            - 4
caption: 'The solid line is what is measured: speeds fall slowly, from 229 km/s at the Sun''s distance to 200 km/s at 25 kpc. The dashed line shows where they would go if the mass ended at the Sun''s distance: down to 131 km/s.'
```

![Speed (km/s) in the Milky Way. Speed (km/s) by Distance from center (kpc). Measured: 229 at 8.2, 223 at 12, 216 at 16, 209 at 20 and 200 at 25. Mass ends: 229 at 8.2, 189 at 12, 164 at 16, 147 at 20 and 131 at 25.](./assets/diagrams/galaxies-distance-ladder-dark-matter-picture-1.svg)

## Why it works

A star keeps to a circle only because gravity keeps pulling it inward. Set the pull that a circle needs, [[v²|r]], equal to the pull of the mass inside, [[GM|r²]], and solve: M = [[v² r|G]]. Speed and distance therefore weigh everything inside the orbit, whether it shines or not. A graph of v against r is called a **rotation curve**. If nearly all the mass sat in the bright middle, M would stop growing and the curve would fall. In spiral galaxies it stays nearly level, so M keeps growing far beyond the last bright stars.

## The rule

For two objects with the same true brightness, and no dust in between to dim either one, [[d_{2}|d_{1}]] = √{[[b_{1}|b_{2}]]}, where d is the distance and b is how bright each one looks. For matter that circles at speed v at distance r from the center, the mass inside is M = [[v² r|G]]. With M in solar masses, r in kpc and v in km/s, G = 4.30 × 10⁻⁶. The formula is exact when the mass is arranged like a ball, the same in every direction, and it is a good estimate for a disk. When v stays the same, M grows in proportion to r.

## How to do it

1. Decide what the question wants: a distance or a mass.
2. For a distance, use an object whose true brightness you know, and compare it with one of the same kind at a known distance.
3. Take the square root of the ratio of how bright they look. If the two truly give out different amounts of light, L_{1} and L_{2}, multiply that ratio by [[L_{2}|L_{1}]] before you take the root.
4. For a mass, put v in km/s and r in kpc into M = [[v² r|G]] with G = 4.30 × 10⁻⁶.
5. Take away all the ordinary matter you can count, stars and gas. What is left is mostly dark matter.

## Worked example

```quarry-example
id: astronomy/galaxies-and-cosmology/galaxies-distance-ladder-dark-matter/example
title: Weigh the Milky Way twice
q: Stars 8.2 kpc from the center of the Milky Way circle at 229 km/s, and stars 25 kpc out circle at about 200 km/s. Find the mass inside each distance. All the galaxy's stars together have about 6.1 × 10¹⁰ solar masses, and its gas roughly 1.0 × 10¹⁰. What does the comparison show?
steps:
- do: 'Inside 8.2 kpc: M = [[229² × 8.2|4.30 × 10⁻⁶]] ≈ [[4.30 × 10⁵|4.30 × 10⁻⁶]] = 1.00 × 10¹¹ solar masses.'
  because: M = [[v² r|G]], with v in km/s and r in kpc.
- do: 'Inside 25 kpc: M = [[200² × 25|4.30 × 10⁻⁶]] = [[1.00 × 10⁶|4.30 × 10⁻⁶]] ≈ 2.33 × 10¹¹ solar masses.'
  because: The same formula at the larger distance.
- do: 'Stars and gas: 6.1 × 10¹⁰ + 1.0 × 10¹⁰ = 7.1 × 10¹⁰, and [[2.33 × 10¹¹|7.1 × 10¹⁰]] ≈ 3.3.'
  because: Compare the mass that gravity needs with all the matter that is seen.
a: About 1.0 × 10¹¹ solar masses inside 8.2 kpc and 2.3 × 10¹¹ inside 25 kpc. That is 3.3 times the mass of all the stars and gas, so most of the mass is unseen.
check: 'Turn the formula around: v = √{[[4.30 × 10⁻⁶ × 2.33 × 10¹¹|25]]} ≈ √{40,100} ≈ 200 km/s, and √{[[4.30 × 10⁻⁶ × 1.00 × 10¹¹|8.2]]} ≈ √{52,400} ≈ 229 km/s. And 3.3 × 7.1 × 10¹⁰ ≈ 2.3 × 10¹¹.'
```

## The trap

Reading a level rotation curve as a sign that the mass has run out. For planets, speeds fall because there is hardly any mass outside the Sun. A level curve says the reverse. In M = [[v² r|G]] with v fixed, twice the distance means twice the mass.

## Other ways to see it

```quarry-ways
- label: Beside the planets
  text: Almost all the mass of the Solar System is in the Sun, so speeds fall as you go out. Earth moves at 30 km/s. Neptune, 30 times as far from the Sun, moves at 5.4 km/s. A spiral galaxy does not behave like that. Its outer gas keeps pace with stars much farther in, as if there were always more mass to come.
- label: With the Milky Way's own numbers
  text: At the Sun's distance from the center, 8.2 kpc, stars circle at 229 km/s. If the mass ended there, stars at 25 kpc would circle at 131 km/s. They circle at about 200 km/s. The gap is the pull of matter that lies between 8.2 and 25 kpc, where few stars shine.
- label: By other routes
  text: Circling stars are one line of evidence among several. Galaxies in clusters move too fast for the matter we see. Light from far away is bent more than the visible matter can bend it. The oldest light in the universe carries a pattern that needs about five times as much dark matter as ordinary matter. These methods share almost nothing, and they give the same answer.
```

## Going further

```quarry-parts
- title: Kinds of galaxies
  plain: Galaxies are sorted by shape, and shape goes with color. A galaxy with plenty of cold gas keeps making stars, and the brightest young stars are hot, blue and short-lived. When the gas runs out, the blue stars die first, and yellow and red ones remain.
  facts:
  - 'Spiral: a flat, turning disk with arms, rich in gas and dust, with young blue stars in the arms. Most, the Milky Way among them, have a bar of stars across the center.'
  - 'Elliptical: a smooth ball or egg of mostly old stars, with little cold gas. The stars orbit in all directions.'
  - 'Lenticular: a disk with no arms and few new stars.'
  - 'Irregular: no regular shape. Many are small and rich in gas.'
  visual:
    kind: value_rows
    params:
      headings:
      - Kind
      - Shape
      - Stars
      rows:
      - - Spiral
        - Disk, arms
        - All ages
      - - Elliptical
        - Ball, egg
        - Old
      - - Lenticular
        - Plain disk
        - Old
      - - Irregular
        - No form
        - Many new
      focus:
      - 1
    caption: Four kinds of galaxies. The Milky Way is a spiral.
- title: The cosmic distance ladder
  plain: 'No single method reaches all the way out, so each one sets the scale for the next. That chain is the **cosmic distance ladder**. Its upper rungs are **standard candles**: objects whose true brightness we can work out without knowing how far away they are.'
  facts:
  - Parallax is geometry from Earth's orbit. It reaches stars in our part of the Milky Way.
  - '**Cepheids** are giant stars that swell and shrink on a regular beat. The slower the beat, the more light they give out, which Henrietta Swan Leavitt discovered. Two of the same kind with the same beat give out very nearly the same light. Cepheids close enough for parallax set the scale. They reach galaxies tens of Mpc away.'
  - '**Type Ia supernovae** are white dwarfs blown apart by fusion. The ones that fade more slowly are brighter, and correcting for that makes them nearly alike. Galaxies that hold both Cepheids and a supernova set the scale. Supernovae reach billions of light-years.'
  visual:
    kind: fntable
    params:
      in: days per beat
      out: light given out
      x:
      - 3
      - 10
      - 30
      - 50
      "y":
      - 0.31
      - 1
      - 2.9
      - 4.8
      eval:
      - 30
    caption: Cepheids, with the visible light of a 10-day one counted as 1. A 30-day Cepheid gives out 2.9 times as much. Rounded from Cepheids near us.
- title: Halos of dark matter
  plain: The unseen matter is not flat like the disk. It forms a rounded cloud many times wider than the stars. The cloud runs through the disk as well, and the galaxy sits in the middle of it. It is called a **dark matter halo**.
  facts:
  - The Milky Way's halo has very roughly 10¹² solar masses. All its stars together have about 6 × 10¹⁰.
  - What dark matter is made of is not known. It has shown itself only through gravity.
  - In the universe as a whole there is about five times as much of it as of ordinary matter.
```

## Common mistakes

```quarry-counter
- wrong: Dark matter is dust or dim stars that nobody has spotted.
  why: Dust dims starlight and glows in infrared, so it shows. Dim stars and other small dark bodies would now and then make a star behind them flare up by lensing. A watch over 33 million stars for almost seven years found far too few flares.
  right: Such bodies are at most a small share of the Milky Way's halo. The rest is something else.
- wrong: A galaxy begins as an elliptical and grows spiral arms as it ages.
  why: The chart of galaxy shapes sorts galaxies. It is not a timeline.
  right: 'Change often goes the other way: when two large spirals merge, the result is often an elliptical.'
```

## Tips

- Same true brightness, but looks 100 times fainter: 10 times as far.
- Use G = 4.30 × 10⁻⁶ only with kpc, km/s and solar masses. In meters, kilograms and seconds G has a different number.
- Speeds that fall like [[1|√{r}]] mean the mass has ended. Level speeds mean it goes on.

## Reminders

```quarry-remind
- skill: Parallax and the H-R diagram
  text: 'Parallax gives a star''s distance by geometry alone: 1 divided by the parallax in arcseconds is the distance in parsecs. That makes it the bottom rung of the distance ladder.'
- skill: Stellar evolution and remnants
  text: A Type Ia supernova is the explosion of a white dwarf. In the classic picture the star has gathered mass until it nears the Chandrasekhar limit, 1.4 M_{sun}. Some seem to explode with less.
```

## Practice ladder

```quarry-ladder
- id: astronomy/galaxies-and-cosmology/galaxies-distance-ladder-dark-matter/ladder/rung-1-two-cepheids-with-one-beat
  title: 'Rung 1: two Cepheids with one beat'
  q: Two Cepheids of the same kind, in different galaxies, have the same period. The nearer one is 0.80 Mpc away. The other looks 49 times fainter, and no dust dims it. How far away is it?
  steps:
  - do: Both give out the same amount of light.
    because: The period of a Cepheid sets its true brightness, for stars of the same kind.
  - do: '[[d_{2}|d_{1}]] = √{49} = 7, so d_{2} = 7 × 0.80 = 5.6 Mpc.'
    because: Light thins out with the square of the distance, so the distance goes with the square root.
  a: "5.6 Mpc"
  check: ([[5.6|0.80]])² = 7² = 49.
- id: astronomy/galaxies-and-cosmology/galaxies-distance-ladder-dark-matter/ladder/rung-2-the-speed-that-should-fall
  title: 'Rung 2: the speed that should fall'
  q: In a spiral galaxy, stars 4 kpc from the center circle at 240 km/s. If there were no mass beyond 4 kpc, how fast would gas at 36 kpc circle? The gas is in fact measured at 240 km/s. How many times as much mass lies inside 36 kpc as inside 4 kpc?
  steps:
  - do: 'With M fixed, v = √{[[GM|r]]}, and r is 9 times as large, so v is √{9} = 3 times smaller: [[240|3]] = 80 km/s.'
    because: Without more mass, the speed falls with the square root of the distance.
  - do: 'With v the same, M = [[v² r|G]] grows with r: [[36|4]] = 9 times.'
    because: v² and G cancel in the ratio, and only r is left.
  a: "80 km/s if the mass ended at 4 kpc. The measured speed needs 9 times as much mass inside 36 kpc."
  check: 'With M fixed, v² r stays the same: 80² × 36 = 240² × 4 = 230,400. And 9 times the mass at 9 times the distance leaves [[GM|r]] unchanged, so the speed stays 240 km/s.'
- id: astronomy/galaxies-and-cosmology/galaxies-distance-ladder-dark-matter/ladder/rung-3-two-cepheids-with-different-beats
  title: 'Rung 3: two Cepheids with different beats'
  q: Cepheid 1 has a period of 10 days and lies 0.77 Mpc away. Cepheid 2 has a period of 30 days, gives out 2.9 times as much light, and looks 100 times fainter. How far away is Cepheid 2?
  steps:
  - do: '[[d_{2}|d_{1}]] = √{2.9 × 100} = √{290} ≈ 17.0.'
    because: Cepheid 2 has more light to spread, so it must be farther than its faintness alone suggests.
  - do: d_{2} = 17.0 × 0.77 ≈ 13.1 Mpc.
    because: Multiply the known distance by the ratio.
  a: About 13 Mpc
  check: '[[13.1|0.77]] ≈ 17.0. Brightness goes as light over distance squared: [[2.9|17.0²]] = [[2.9|289]] ≈ 0.0100, which is 100 times fainter.'
- id: astronomy/galaxies-and-cosmology/galaxies-distance-ladder-dark-matter/ladder/rung-4-the-unseen-share
  title: 'Rung 4: the unseen share'
  q: Hydrogen gas 30 kpc from the center of a galaxy circles at 180 km/s. The stars and gas inside that distance add up to 5.0 × 10¹⁰ solar masses. What percent of the mass inside 30 kpc is unseen?
  steps:
  - do: M = [[180² × 30|4.30 × 10⁻⁶]] = [[972,000|4.30 × 10⁻⁶]] ≈ 2.26 × 10¹¹ solar masses.
    because: The speed of the gas weighs everything inside its orbit.
  - do: 'Unseen: 2.26 × 10¹¹ − 0.50 × 10¹¹ = 1.76 × 10¹¹ solar masses.'
    because: Take away the matter that can be seen.
  - do: '[[1.76|2.26]] ≈ 0.78, or 78 percent.'
    because: A share is the part divided by the whole.
  a: About 78 percent
  check: The visible share is [[0.50|2.26]] ≈ 0.22, and 0.78 + 0.22 = 1.
```

## Flash cards

```quarry-flash
- id: astronomy/galaxies-and-cosmology/galaxies-distance-ladder-dark-matter/flash/what-does-a-level-rotation-curve
  q: What does a level rotation curve say about a galaxy's mass?
  a: The mass inside keeps growing in proportion to the distance, far beyond the last bright stars.
- id: astronomy/galaxies-and-cosmology/galaxies-distance-ladder-dark-matter/flash/which-cepheid-gives-out-more-light
  q: Which Cepheid gives out more light, one with a 5-day period or one with a 30-day period?
  a: The 30-day one. The slower the beat, the more light.
- id: astronomy/galaxies-and-cosmology/galaxies-distance-ladder-dark-matter/flash/two-type-ia-supernovae-are-alike
  q: Two Type Ia supernovae are alike, and one looks 25 times fainter. How much farther away is it?
  a: "5 times as far, because √{25} = 5."
- id: astronomy/galaxies-and-cosmology/galaxies-distance-ladder-dark-matter/flash/why-are-the-arms-of-a
  q: Why are the arms of a spiral galaxy blue?
  a: They hold cold gas that keeps making stars, and the brightest young stars are hot and blue.
```
