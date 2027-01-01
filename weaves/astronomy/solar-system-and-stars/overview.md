---
id: "6bafbd1c-716d-5ca3-89e1-49947c1efc76"
slug: overview
title: Solar system and stars
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: astronomy/solar-system-and-stars
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - solar-system-formation-and-planets
  - small-bodies-and-exoplanets
  - the-sun-and-nuclear-fusion
  - parallax-magnitudes-and-hr-diagram
  - interstellar-medium-clusters-binaries
  - stellar-evolution-and-remnants
---

# Solar system and stars

## The story

This unit starts at home, with the disk of gas and dust that made the Sun's planets, and shows how a mass and a radius tell you what a planet is made of. It goes on to the leftovers, the asteroids and comets, and to planets of other stars that are found by watching the star. Then it turns to the Sun, which lives by turning hydrogen into helium. From there it goes out to the other stars: how far away, how bright and how large they are, how heavy and how old. It ends with how stars die and what they leave behind.

## In picture-book words

```quarry-eli5
text: |-
  Think of a hot-air balloon. Its weight pulls it down, and the burner keeps the air inside hot enough to hold it up. A star is in the same position. Its own gravity pulls it in from every side, and nuclear fusion at its center keeps the gas hot and holds it out.

  A huge balloon with a huge burner empties its gas bottles first. Heavy stars are like that. They shine thousands of times as brightly as the Sun and are gone in some millions of years, while small stars sip their fuel and last far longer than the Sun will. When the fuel is gone the center falls in, and what is left depends on how heavy the star was.

  The planets are the scraps left on the floor when the balloon was sewn. The Sun holds more than 99.8% of all the matter in the solar system. Jupiter, Earth, the comets and you are made from what remained.
visual:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        A[Cloud of gas] --> B[A star]
        A --> C[Planets, scraps]
        B --> D[Fuel runs out]
        D --> E[What is left]
  caption: One cloud makes a star and, from the scraps, its planets. The star shines until its fuel runs out.
```

## The plan

```quarry-plan
know:
- Density is mass divided by volume. Water is 1 g/cm³ and rock about 3.3.
- The depth of a transit is the square of the planet's radius over the star's.
- Distance in parsecs is one over the parallax in arcseconds.
- O, B, A, F, G, K, M run from hot to cool, and the H-R diagram has hot on the left.
- "8 Suns at birth divides the two ways a star ends, and 1.4 Suns is the most a white dwarf can hold."
rebuild:
- Why a dip goes as the square. Rebuild it from the areas of two disks.
- The size of a star. Rebuild it from L = 4π R² σ T⁴ by dividing by the same line for the Sun.
- The life of a star. Rebuild M^{−2.5} from fuel, M, divided by light, M^{3.5}.
sheet:
- ρ = [[M|V]], V = [[4|3]] π R³.
- 'Fusion: Δm = 0.0071 m, E = Δm c². The Sun: 3.83 × 10²⁶ J each second.'
- "1 parsec = 3.26 light-years. L = 4π d² b. [[L|L_{sun}]] = ([[R|R_{sun}]])² ([[T|T_{sun}]])⁴."
- M_{1} + M_{2} = [[a³|P²]], in Suns, AU and years.
- Life ≈ 10 billion years × M^{−2.5}. R_{s} = 2.95 km for each Sun.
devices:
- 'Old Bakers Always Find Good Kitchens Messy: O B A F G K M.'
- Square down to the dip, root back up to the size.
- The bigger the star, the shorter the life.
```

## Refreshers

```quarry-refresh
id: astronomy/solar-system-and-stars/refresh/inverse-square-law-and-sphere-surface-area
title: The inverse-square law of starlight
plain: Light from a star spreads out in every direction. As long as nothing on the way soaks it up, at distance d it covers a sphere of area 4π d². Go twice as far away and the same light covers four times the area, so each square meter gets a quarter as much. The brightness you receive is b = [[L|4π d²]], where L is the light given out each second.
why: In clear space the star's light is not used up on the way. It is shared out over a larger and larger sphere, and the area of a sphere goes with the square of its radius.
steps:
- 'The problem: Saturn is 9.5 times as far from the Sun as Earth is. How strong is sunlight there, compared with sunlight at Earth?'
- The area to be covered is 9.5² ≈ 90 times as large, to two figures.
- 'So each square meter gets [[1|90]] as much light: about 1.1%.'
- 'Check: 1.1% × 90 = 99%, which is the whole to within rounding.'
tryit:
- q: Two identical lamps stand 3 m and 12 m from you. How bright does the far one look, compared with the near one?
  a: '[[1|16]] as bright: it is 12 ÷ 3 = 4 times as far, and 4² = 16.'
  id: astronomy/solar-system-and-stars/refresh/inverse-square-law-and-sphere-surface-area/try/two-identical-lamps-stand-3-m
- q: Two identical stars differ in brightness by a factor of 49. How many times as far away is the fainter one?
  a: "7 times, because 7² = 49."
  id: astronomy/solar-system-and-stars/refresh/inverse-square-law-and-sphere-surface-area/try/two-identical-stars-differ-in-brightness
counter:
- wrong: Three times as far away means one-third as bright.
  why: The light spreads over an area, and the area grows as 3² = 9.
  right: Three times as far away means [[1|9]] as bright.
tips:
- 'From distance to brightness, square and turn over: 3 times as far is [[1|9]] as bright. From brightness to distance, turn over and take the square root: [[1|9]] as bright is √{9} = 3 times as far.'
visual:
  kind: graph
  params:
    fn: recip2
    a: 1
    h: 0
    k: 0
    xr:
    - 0.5
    - 5
    yr:
    - 0
    - 4
    points:
    - - 1
      - 1
      - (1, 1)
    - - 2
      - 0.25
      - (2, 1/4)
    - - 4
      - 0.0625
      - (4, 1/16)
  caption: 'Across: distance, with 1 for the starting place. Up: brightness. At twice the distance it is a quarter, and at 4 times a sixteenth.'
```

```quarry-refresh
id: astronomy/solar-system-and-stars/refresh/ratios-powers-and-density
title: Density of a ball, with powers of ten
plain: 'Density says how much mass is packed into each piece of volume: ρ = [[M|V]]. A ball of radius R has the volume V = [[4|3]] π R³. The numbers for planets are huge, so write them as a number times a power of ten. To multiply, add the exponents. To divide, subtract them. To cube, multiply the exponent by 3.'
why: "10² × 10³ is (10 · 10) · (10 · 10 · 10), five tens in all, which is why the exponents add. Cubing writes the same power three times, so its exponent is added three times."
steps:
- 'The problem: Pluto has mass 1.30 × 10²² kg and radius 1.188 × 10⁶ m. Find its density.'
- 'Cube the radius: 1.188³ ≈ 1.677, and (10⁶)³ = 10¹⁸.'
- 'Volume: [[4|3]] π × 1.677 × 10¹⁸ ≈ 7.02 × 10¹⁸ m³, because [[4|3]] π ≈ 4.189.'
- 'Divide: 1.30 ÷ 7.02 ≈ 0.185, and 10²² ÷ 10¹⁸ = 10⁴, so ρ ≈ 1,850 kg/m³.'
- "1,000 kg/m³ is 1 g/cm³, so Pluto's density is 1.85 g/cm³."
- 'Check: 1,850 × 7.02 × 10¹⁸ ≈ 1.30 × 10²² kg.'
tryit:
- q: A planet has 2 times Earth's radius and 16 times its mass. How does its density compare with Earth's?
  a: 'Twice Earth''s: the volume is 2³ = 8 times Earth''s, and 16 ÷ 8 = 2.'
  id: astronomy/solar-system-and-stars/refresh/ratios-powers-and-density/try/a-planet-has-2-times-earth-s
- q: Turn 7,900 kg/m³, the density of iron, into g/cm³.
  a: "7.9 g/cm³, because 7,900 ÷ 1,000 = 7.9."
  id: astronomy/solar-system-and-stars/refresh/ratios-powers-and-density/try/turn-7-900-kg-m3-the-density-of
counter:
- wrong: A planet with twice the radius has twice the volume.
  why: It is twice as wide, twice as deep and twice as high, and 2 · 2 · 2 = 8.
  right: It has 8 times the volume.
tips:
- Check your exponents first. For a planet of our Sun the density in kg/m³ should come out between about 600 and 6,000.
visual:
  kind: fntable
  params:
    in: Material
    out: g/cm³
    x:
    - Ice
    - Water
    - Rock
    - Iron
    "y":
    - 0.9
    - 1
    - 3.3
    - 7.9
    eval:
    - Rock
  caption: Densities to compare with. Ice squeezed deep inside a moon is a little denser than the ice in a glass.
```

```quarry-refresh
id: astronomy/solar-system-and-stars/refresh/powers-that-are-not-whole-numbers
title: Powers that are not whole numbers
plain: 'A power of one-half is a square root: 9^{0.5} = √{9} = 3. A power such as 3.5 splits into a whole part and a half: 4^{3.5} = 4³ × 4^{0.5} = 64 × 2 = 128. A negative power means one over the same power without the minus sign: 4^{−2.5} = [[1|4^{2.5}]].'
why: Exponents add when you multiply, so 4^{0.5} × 4^{0.5} = 4¹ = 4. A power of a positive number is positive, and the positive number that gives 4 when it is multiplied by itself is the square root of 4. In the same way 4^{2.5} × 4^{−2.5} = 4⁰ = 1, so 4^{−2.5} has to be one over 4^{2.5}.
steps:
- 'The problem: work out 9^{−2.5}.'
- 'Take care of the minus sign: 9^{−2.5} = [[1|9^{2.5}]].'
- 'Split the power: 9^{2.5} = 9² × √{9} = 81 × 3 = 243.'
- So 9^{−2.5} = [[1|243]] ≈ 0.0041.
- 'Check: 9 is 3², so 9^{2.5} = 3⁵ = 243. And 243 × [[1|243]] = 1, as 9^{2.5} × 9^{−2.5} = 9⁰ must be.'
tryit:
- q: "4^{1.5}?"
  a: "8, because 4 × √{4} = 4 × 2 = 8."
  id: astronomy/solar-system-and-stars/refresh/powers-that-are-not-whole-numbers/try/4-1-5
- q: "16^{−0.5}?"
  a: '[[1|4]], because √{16} = 4 and the minus sign puts it under 1.'
  id: astronomy/solar-system-and-stars/refresh/powers-that-are-not-whole-numbers/try/16-0-5
counter:
- wrong: "4^{−2.5} is a negative number."
  why: The minus sign is in the exponent. It turns the number over; it does not change its sign.
  right: "4^{−2.5} = [[1|32]], a small positive number."
tips:
- On a calculator, use the key marked xʸ or ^, and put the exponent in parentheses.
visual:
  kind: note
  params:
    lines:
    - "4^{2.5} = 4² × √{4}"
    - = 16 × 2 = 32
    - "4^{−2.5} = [[1|32]]"
  caption: Split the power, then turn the answer over for a minus sign.
```

## Vocabulary

```quarry-vocab
- term: solar nebula
  pronunciation: SOH-lar NEB-yuh-luh
  plain: The cloud of gas and dust, and the spinning disk it became, from which the Sun and its planets formed.
  like: The one lump of dough that a whole tray of buns was cut from.
  example: Earth's iron and Jupiter's hydrogen both came from the solar nebula.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          A[Solar nebula] --> B[The Sun]
          A --> C[The planets]
    caption: The Sun and its planets came from one cloud.
  id: astronomy/solar-system-and-stars/term/solar-nebula
- id: astronomy/solar-system-and-stars/term/frost-line
  term: frost line
  pronunciation: FRAWST line
  plain: The distance from a young star beyond which its disk is cold enough for water to stay frozen.
  like: The snow line on a mountain, above which the snow does not melt.
  example: In our solar system it is thought to have lain near 2.7 AU.
  visual:
    kind: number_line
    params:
      lo: 0
      hi: 6
      lo_closed: true
      hi_closed: false
      marks:
      - - 1
        - Earth
      - - 2.7
        - frost line
      - - 5.2
        - Jupiter
    caption: Distances from the Sun in AU. Earth is inside the frost line and Jupiter outside it.
- term: greenhouse effect
  pronunciation: GREEN-howss ih-FEKT
  plain: The extra warmth of a planet's surface when gases in its air let sunlight in but absorb much of the infrared light on its way out.
  like: A blanket, which warms you by slowing the heat that leaves you.
  example: It makes Venus about 510 K warmer than it would be otherwise, and Earth about 34 K warmer.
  visual:
    kind: value_rows
    params:
      headings:
      - Planet
      - Without
      - With
      rows:
      - - Venus
        - "227 K"
        - "737 K"
      - - Earth
        - "254 K"
        - "288 K"
      - - Mars
        - "210 K"
        - "214 K"
      focus:
      - 1
    caption: Average surface temperature with the greenhouse effect, and the temperature the planet would have without it if it threw back the same share of sunlight as now.
  id: astronomy/solar-system-and-stars/term/greenhouse-effect
- term: tidal heating
  pronunciation: TY-dul HEE-ting
  plain: Heat made inside a moon or planet when a neighbor's changing pull keeps flexing it.
  like: A paper clip that warms as you bend it back and forth.
  example: Jupiter's pull keeps Io hot inside, and Io is covered in volcanoes.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          A[Oval orbit] --> B[Changing pull]
          B --> C[Moon flexes]
          C --> D[Heat inside]
    caption: How an oval orbit ends up as heat inside a moon.
  id: astronomy/solar-system-and-stars/term/tidal-heating
- term: dwarf planet
  pronunciation: dworf PLAN-it
  plain: 'A body that circles the Sun and is round from its own gravity, but has not cleared the neighborhood of its orbit, and is not a moon. A planet has cleared it: nothing else there comes near it in mass.'
  like: A round guest at a table that it has to share with a crowd.
  example: Pluto and Ceres are dwarf planets.
  visual:
    kind: value_rows
    params:
      headings:
      - Test
      - Earth
      - Pluto
      rows:
      - - Orbits Sun
        - "yes"
        - "yes"
      - - Round
        - "yes"
        - "yes"
      - - Path clear
        - "yes"
        - "no"
      focus:
      - 3
    caption: The third test is the one Pluto fails.
  id: astronomy/solar-system-and-stars/term/dwarf-planet
- term: exoplanet
  pronunciation: EK-soh-plan-it
  plain: A planet that circles a star other than the Sun.
  like: 'A house in another town: the same kind of thing, a different street.'
  example: By the end of 2026 more than 6,400 had been confirmed.
  visual:
    kind: note
    params:
      lines:
      - 'Planet of the Sun: planet'
      - 'Planet of another star:'
      - exoplanet
    caption: The word says which star, not what the planet is like.
  id: astronomy/solar-system-and-stars/term/exoplanet
- id: astronomy/solar-system-and-stars/term/transit-depth
  term: transit depth
  pronunciation: TRAN-zit depth
  plain: The share of a star's light that is lost while a planet stands wholly in front of it. For an evenly bright star it is the square of the planet's radius divided by the star's.
  like: How much a lamp dims when a moth crosses it.
  example: A planet one-tenth as wide as its star has a transit depth of 0.01, or 1%.
  visual:
    kind: fntable
    params:
      in: Planet ÷ star
      out: Depth (%)
      x:
      - 0.01
      - 0.05
      - 0.1
      - 0.2
      "y":
      - 0.01
      - 0.25
      - 1
      - 4
      eval:
      - 0.1
    caption: Ratio of the radii on top, depth below. Twice the ratio gives four times the depth.
- term: proton-proton chain
  pronunciation: PROH-ton PROH-ton chayn
  plain: The steps by which stars like the Sun turn four protons into one nucleus of helium.
  like: A relay in which each meeting hands on a bigger piece.
  example: Two protons make heavy hydrogen, a third makes helium-3, and two of those make helium-4.
  visual:
    kind: note
    params:
      lines:
      - 'in: 4 protons'
      - 'out: 1 helium-4 nucleus'
      - "2 positrons, 2 neutrinos"
      - and energy
    caption: What the chain uses and what it gives, in all.
  id: astronomy/solar-system-and-stars/term/proton-proton-chain
- id: astronomy/solar-system-and-stars/term/hydrostatic-equilibrium
  term: hydrostatic equilibrium
  pronunciation: hy-droh-STAT-ik ee-kwih-LIB-ree-um
  plain: The balance, at every depth inside a star, between gravity, which pulls each layer inward, and the pressure of the gas, which is higher below the layer than above it and so pushes it outward.
  like: A balloon that keeps its size, with the air pushing out as hard as the rubber pulls in.
  example: It has kept the Sun shining steadily for billions of years.
  visual:
    kind: value_rows
    params:
      headings:
      - Which wins
      - The star
      rows:
      - - Gravity
        - shrinks
      - - Pressure
        - swells
      - - Neither
        - keeps its size
      focus:
      - 3
    caption: The marked row is hydrostatic equilibrium.
- term: photosphere
  pronunciation: FOH-toh-sfeer
  plain: The thin layer of the Sun or another star that its light escapes from; it is what we see as the surface.
  like: 'The top of a fog bank: it looks like an edge, but you could fall straight through it.'
  example: The Sun's photosphere is at about 5,800 K.
  visual:
    kind: fntable
    params:
      in: Place
      out: Temperature (K)
      x:
      - Center
      - Photosphere
      - Corona
      "y":
      - "15.7 million"
      - "5,800"
      - over 1 million
      eval:
      - Photosphere
    caption: The photosphere is the coolest of the three.
  id: astronomy/solar-system-and-stars/term/photosphere
- term: sunspot
  pronunciation: SUN-spot
  plain: A patch of the Sun's surface that a strong magnetic field keeps cooler, and so darker, than its surroundings.
  like: A glowing coal among white-hot ones.
  example: A spot at 4,100 K gives out about a quarter as much light per square meter as the surface around it.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Light from each square meter (%)
        data:
          values:
          - place: Surface
            light: 100
          - place: Spot
            light: 25
        mark: bar
        encoding:
          x:
            field: place
            type: nominal
            sort: null
            title: Where
          "y":
            field: light
            type: quantitative
            title: Light (%)
    caption: A sunspot at 4,100 K beside a surface at 5,770 K.
  id: astronomy/solar-system-and-stars/term/sunspot
- term: parallax
  pronunciation: PAIR-uh-laks
  plain: The angle that Earth's distance from the Sun, 1 AU, covers as seen from a star. It is half of the widest shift in our sky that Earth's trip around the Sun gives the star.
  like: The jump of your thumb against the wall when you change eyes.
  example: Tau Ceti has a parallax of 0.2775 arcsecond.
  visual:
    kind: triangle
    params:
      hi:
      - opp
      labels:
        opp: "1 AU"
        adj: distance
        hyp: ""
    caption: The star is at the left tip, and the angle there is the parallax.
  id: astronomy/solar-system-and-stars/term/parallax
- id: astronomy/solar-system-and-stars/term/parsec
  term: parsec
  pronunciation: PAR-sek
  plain: 'The distance at which a star has a parallax of exactly 1 arcsecond: 3.26 light-years, or 206,265 AU.'
  like: A yardstick cut to fit the way the measurement is made.
  example: A star with a parallax of 0.25 arcsecond is 4 parsecs away.
  visual:
    kind: fntable
    params:
      in: Parsecs
      out: Light-years
      x:
      - 1
      - 2
      - 5
      - 10
      "y":
      - 3.26
      - 6.52
      - 16.3
      - 32.6
      eval:
      - 1
    caption: Multiply parsecs by 3.26 to get light-years.
- term: luminosity
  pronunciation: loo-mih-NOSS-ih-tee
  plain: The light and heat a star gives out in all directions each second, however far away it is.
  like: The wattage printed on a bulb, which does not change when you walk away.
  example: The Sun's luminosity is 3.83 × 10²⁶ joules per second.
  visual:
    kind: note
    params:
      lines:
      - 'L: what the star gives out'
      - 'b: what reaches us'
      - L = 4π d² b
    caption: Brightness depends on distance. Luminosity does not.
  id: astronomy/solar-system-and-stars/term/luminosity
- term: Hertzsprung-Russell diagram
  pronunciation: HURTS-sprung RUSS-ul DY-uh-gram
  plain: A chart of stars with luminosity up the side and surface temperature along the bottom, hot on the left; also called the H-R diagram.
  like: 'A chart of people by height and weight: most fall along one band.'
  example: Red giants are at its upper right and white dwarfs at its lower left.
  aliases:
  - H-R diagram
  visual:
    kind: value_rows
    params:
      headings:
      - Light
      - Hot, left
      - Cool, right
      rows:
      - - Bright
        - blue stars
        - red giants
      - - Faint
        - w. dwarfs
        - red dwarfs
      focus: []
    caption: The four corners. The main sequence runs from the blue stars to the red dwarfs; w. dwarfs are white dwarfs.
  id: astronomy/solar-system-and-stars/term/hertzsprung-russell-diagram
- id: astronomy/solar-system-and-stars/term/main-sequence
  term: main sequence
  pronunciation: mayn SEE-kwens
  plain: The band of the H-R diagram, from hot and bright to cool and faint, where stars fuse hydrogen in their cores. Most of a star's life is spent there.
  like: The working years of a long life.
  example: The Sun is a main-sequence star of class G2.
  visual:
    kind: vega_lite
    params:
      spec:
        title: The main sequence
        data:
          values:
          - cls: B
            power: 3
          - cls: A
            power: 1.4
          - cls: F
            power: 0.6
          - cls: G
            power: 0
          - cls: K
            power: -0.6
          - cls: M
            power: -2
        mark: line
        encoding:
          x:
            field: cls
            type: nominal
            sort: null
            title: Class, hot to cool
          "y":
            field: power
            type: quantitative
            title: Luminosity, power of 10
    caption: Typical luminosities as powers of 10, with the Sun at 0. The band runs down to the right.
- term: interstellar medium
  pronunciation: in-ter-STEL-er MEE-dee-um
  plain: The thin gas and dust that lie between the stars, about 99% gas and 1% dust by mass.
  like: The haze between the hills, so thin that you notice it only over a great distance.
  example: A typical cubic centimeter of it holds about one atom.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Share of the mass (%)
        data:
          values:
          - part: Gas
            share: 99
          - part: Dust
            share: 1
        mark: bar
        encoding:
          x:
            field: part
            type: nominal
            sort: null
            title: Part
          "y":
            field: share
            type: quantitative
            title: Share (%)
    caption: Dust is about 1% of the mass, yet it does most of the dimming of starlight.
  id: astronomy/solar-system-and-stars/term/interstellar-medium
- term: main-sequence turnoff
  pronunciation: mayn SEE-kwens TURN-awf
  plain: The bright end of what is left of a cluster's main sequence, where stars are using up the hydrogen in their cores.
  like: The top of a candle, which marks how long it has been burning.
  example: A turnoff at 2 Suns means an age of about 1.8 billion years.
  visual:
    kind: number_line
    params:
      lo: 0
      hi: 6
      lo_closed: false
      hi_closed: false
      marks:
      - - 1
        - "10 billion years"
      - - 2
        - "1.8 billion"
      - - 5
        - "0.18 billion"
    caption: 'Along the line: the mass at the turnoff, in Suns. Above it: the age of the cluster.'
  id: astronomy/solar-system-and-stars/term/main-sequence-turnoff
- term: red giant
  pronunciation: red JY-unt
  plain: A star that has used up the hydrogen in its core and swollen to tens or hundreds of times its old size, with a cool, reddish surface.
  like: Bread dough that has risen far beyond the bowl.
  example: The Sun will be one in about 5 billion years.
  visual:
    kind: fntable
    params:
      in: Star
      out: Radius (Suns)
      x:
      - The Sun now
      - Red giant
      "y":
      - "1"
      - "10 to 300"
      eval:
      - Red giant
    caption: A red giant is bright because it is large, not because it is hot.
  id: astronomy/solar-system-and-stars/term/red-giant
- term: white dwarf
  pronunciation: wyte dworf
  plain: The bare core that a star born below about 8 Suns leaves behind, as wide as Earth and held up by the push of its tightly squeezed electrons.
  like: The ember that is left when the flames are gone.
  example: Sirius B packs 1.02 Suns of mass into a ball smaller than Earth.
  visual:
    kind: value_rows
    params:
      headings:
      - Body
      - Radius (km)
      rows:
      - - Earth
        - "6,371"
      - - Sirius B
        - "5,640"
      focus:
      - 2
    caption: Sirius B, a white dwarf, is a little smaller than Earth and more than 300,000 times as heavy.
  id: astronomy/solar-system-and-stars/term/white-dwarf
- id: astronomy/solar-system-and-stars/term/chandrasekhar-limit
  term: Chandrasekhar limit
  pronunciation: chun-druh-SHAY-kar LIM-it
  plain: The greatest mass, about 1.4 Suns, that squeezed electrons can hold up in a white dwarf.
  like: 'The load printed on a bridge: beyond it, the bridge gives way.'
  example: A typical white dwarf, of about 0.6 Suns, is safely below it.
  visual:
    kind: number_line
    params:
      lo: 0
      hi: 1.4
      lo_closed: false
      hi_closed: true
      marks:
      - - 0.6
        - typical
      - - 1.02
        - Sirius B
      - - 1.4
        - limit
    caption: Masses of white dwarfs, in Suns. The limit is about 1.4.
- term: supernova
  pronunciation: soo-per-NOH-vuh
  plain: 'The explosion of a star: either the core of a heavy star collapses, or runaway fusion of carbon tears a white dwarf apart.'
  like: A building brought down in seconds after standing for centuries.
  example: For days or weeks one supernova can give out as much light as billions of Suns.
  visual:
    kind: value_rows
    params:
      headings:
      - Kind
      - What explodes
      rows:
      - - Type II
        - a heavy star
      - - Type Ia
        - a white dwarf
      focus: []
    caption: Two kinds of supernova. Type II shows hydrogen lines and Type Ia does not.
  id: astronomy/solar-system-and-stars/term/supernova
- term: neutron star
  pronunciation: NOO-tron star
  plain: A collapsed core made almost wholly of neutrons, with more mass than the Sun in a ball the width of a city.
  like: A ball in which every sugar cube holds the mass of a mountain.
  example: A pulsar is a neutron star whose beam, of radio waves in most of them, sweeps past us as it spins.
  visual:
    kind: value_rows
    params:
      headings:
      - What is left
      - Width (km)
      rows:
      - - White dwarf
        - about 11,000
      - - Neutron star
        - about 24
      focus:
      - 2
    caption: Sirius B, a white dwarf, beside a neutron star. The smaller body is the heavier one.
  id: astronomy/solar-system-and-stars/term/neutron-star
- term: black hole
  pronunciation: blak hohl
  plain: A body so compact that nothing inside its edge, the event horizon, can get out again, light included.
  like: A river that runs faster and faster toward a fall until no swimmer can turn back.
  example: The black hole at the center of our galaxy has the mass of about 4 million Suns.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          A[Core over 3 Suns] --> B[Nothing holds it]
          B --> C[Black hole]
    caption: Where neutrons cannot hold a core up, nothing known can.
  id: astronomy/solar-system-and-stars/term/black-hole
- id: astronomy/solar-system-and-stars/term/schwarzschild-radius
  term: Schwarzschild radius
  pronunciation: SHVARTS-shilt RAY-dee-us
  plain: 'The radius of the event horizon of a black hole that does not spin: R_{s} = [[2 G M|c²]], about 2.95 km for each Sun of mass.'
  like: The brink of the waterfall, past which no boat comes back.
  example: For a black hole of 10 Suns it is about 30 km.
  visual:
    kind: circle
    params:
      deg: 60
      show:
      - radius
      labels:
        r: radius
        s: ""
        theta: ""
    caption: The circle is the event horizon, and R_{s} is its radius.
- term: gravitational waves
  pronunciation: grav-ih-TAY-shun-ul wayvz
  plain: Ripples in space and time that spread out from heavy bodies circling or striking each other, and stretch and squeeze whatever they pass through.
  like: The ripples that run out over a pond from two boats turning about each other.
  example: LIGO first caught them on 14 September 2015, from two merging black holes.
  visual:
    kind: graph
    params:
      fn: sin
      A: 1
      w: 1
      phi: 0
      B: 0
      xr:
      - 0
      - 12.566
      yr:
      - -1.5
      - 1.5
    caption: Stretch and squeeze over time, while the two bodies are far apart and circle steadily. In the last moments before they merge the ripples come faster and faster.
  id: astronomy/solar-system-and-stars/term/gravitational-waves
```
