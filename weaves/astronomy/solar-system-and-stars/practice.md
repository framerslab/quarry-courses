---
id: f0dc3dc8-c171-5cba-ab3d-c463e18065ca
slug: practice
title: 'Solar system and stars: practice'
version: "1.0.0"
contentType: exercise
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
---

# Solar system and stars: practice

## Worked examples

```quarry-examples
- title: A faint dot that turns out to be a giant
  q: A star has a parallax of 0.020 arcsecond and a surface at 4,500 K. The light we receive from it is 1.0 × 10⁻¹² of the light we receive from the Sun. One parsec is 206,265 AU. How far away is the star, how much light does it give out, and how large is it?
  steps:
  - do: d = [[1|0.020]] = 50 pc = 50 × 206,265 ≈ 1.0313 × 10⁷ AU.
    because: One over the parallax gives parsecs. The Sun is at 1 AU, so AU make the comparison plain.
  - do: '[[L|L_{sun}]] = (1.0313 × 10⁷)² × 1.0 × 10⁻¹² ≈ 106.4.'
    because: Luminosity goes with brightness times distance squared.
  - do: '[[T|T_{sun}]] = 4,500 ÷ 5,772 ≈ 0.7796, and 0.7796⁴ ≈ 0.3694.'
    because: Each square meter gives out light in proportion to T⁴.
  - do: ([[R|R_{sun}]])² = 106.4 ÷ 0.3694 ≈ 288, so R ≈ 17.0 Suns.
    because: Divide by the temperature factor, then take the square root.
  a: "50 parsecs\nAbout 106 times the Sun's light\nAbout 17 times the Sun's radius"
  check: "1 ÷ 50 = 0.020 arcsecond. From that far the Sun would look 1 ÷ (1.0313 × 10⁷)² ≈ 9.40 × 10⁻¹⁵ as bright as it does to us, and this star looks 106 times as bright as that. And 17.0² × 0.3694 ≈ 107, the same up to rounding. Cooler than the Sun and yet far brighter, it belongs at the upper right of the H-R diagram: a red giant."
  id: astronomy/solar-system-and-stars/example/a-faint-dot-that-turns-out-to-be-a-giant
- title: Dating a cluster from its light alone
  q: The stars at a cluster's turnoff give out 30 times as much light as the Sun. Take the light of a main-sequence star as M^{3.5}, with M in Suns, and the Sun's life there as 10 billion years. Estimate the mass of these stars and the age of the cluster.
  steps:
  - do: M^{3.5} = 30, so M = 30^{1 ÷ 3.5} ≈ 2.64 Suns.
    because: On the main sequence the light is about M^{3.5}. Raising to the power 1 ÷ 3.5 undoes the power 3.5; use a calculator.
  - do: 'Fuel over rate: 2.64 ÷ 30 = 0.088 of the Sun''s.'
    because: A star's life goes with its mass and against its light.
  - do: "0.088 × 10 billion years = 0.88 billion years."
    because: The Sun's life on the main sequence is about 10 billion years.
  a: |-
    About 2.6 Suns
    About 900 million years old
  check: "2.64^{3.5} = 2.64³ × √{2.64} ≈ 18.4 × 1.625 = 29.9, and 2.64^{−2.5} ≈ 1 ÷ 11.3 ≈ 0.088."
  id: astronomy/solar-system-and-stars/example/dating-a-cluster-from-its-light-alone
- title: The partner nobody can see
  q: A star of 15 Suns circles something dark every 9.0 days. The two stay 0.25 AU apart. How heavy is the dark thing? What is it most likely to be, and how large is its event horizon if it does not spin?
  steps:
  - do: P = 9.0 ÷ 365.25 ≈ 0.02464 year, and P² ≈ 0.000607.
    because: The rule for a pair takes years.
  - do: M_{1} + M_{2} = [[0.25³|0.000607]] = [[0.015625|0.000607]] ≈ 25.7 Suns.
    because: The distance cubed over the period squared is the total mass in Suns.
  - do: 'The dark thing: 25.7 − 15 = 10.7 Suns.'
    because: Take the star away from the total.
  - do: It is most likely a black hole, with R_{s} = 10.7 × 2.95 ≈ 32 km.
    because: It is far too heavy for a white dwarf or a neutron star, and an ordinary star of 10.7 Suns would shine brightly.
  a: |-
    About 10.7 Suns
    Most likely a black hole, about 32 km from its center to its event horizon
  check: "25.7 × 0.000607 ≈ 0.0156, and 0.25³ ≈ 0.0156. Then 15 + 10.7 = 25.7, and 32 ÷ 10.7 ≈ 3.0 km for each Sun."
  id: astronomy/solar-system-and-stars/example/the-partner-nobody-can-see
- title: Our own solar system, seen from far away
  q: Somebody near another star happens to see the Sun's planets edge on. Take the planets as balls. Jupiter's average radius is 10.97 Earth radii, and it takes 11.9 years for a lap. The Sun is 109 Earth radii. How deep are the dips made by Jupiter and by Earth, and how often does each come?
  steps:
  - do: 'Jupiter: ([[10.97|109]])² ≈ 0.1006² ≈ 0.0101 = 1.01%.'
    because: The dip is the square of the ratio of the radii.
  - do: 'Earth: ([[1|109]])² ≈ 0.0000842 ≈ 0.0084%.'
    because: The same rule with Earth's radius.
  - do: Jupiter's dip comes once in 11.9 years and Earth's once a year.
    because: A planet crosses its star once in each lap.
  a: |-
    Jupiter: about 1.0%, every 11.9 years
    Earth: about 0.0084%, every year
  check: Jupiter's dip should be 10.97² ≈ 120 times as deep as Earth's, and 0.0084% × 120 ≈ 1.01%. By Kepler's third law a lap at 5.20 AU takes √{5.20³} ≈ 11.9 years. The big planet is plain to see but needs patience. The small one comes often but needs a very steady telescope.
  id: astronomy/solar-system-and-stars/example/our-own-solar-system-seen-from-far-away
```

## Traps

```quarry-traps
- Forgetting to cube. Twice the radius is 8 times the volume, and a density worked out with the radius alone is far off.
- Taking the square root of a percentage. A dip of 0.09% is 0.0009, and its root is 0.03. The root of 0.09 is ten times as large.
- Dividing by milliarcseconds. Many catalogs give parallax in thousandths of an arcsecond. Turn 50 mas into 0.050 arcsecond before you use d = [[1|p]].
- Using the rule L ≈ M^{3.5} for a giant or a white dwarf. It holds for main-sequence stars only.
- Rounding the temperature ratio too early. It is raised to the power 4, so an error of 1% in it becomes an error of about 4%.
- Comparing a star's birth mass with 1.4 Suns. That limit is for the white dwarf that is left, not for the star that made it.
```

## Quick checks

```quarry-quick
- q: Why did the giant planets grow beyond the frost line and not inside it?
  a: Ice was solid there, so there was far more material to build with. The largest bodies then had enough gravity to hold hydrogen and helium.
  id: astronomy/solar-system-and-stars/quick/why-did-the-giant-planets-grow
- q: A large, round moon of Saturn has an average density of 1.2 g/cm³. What is it most likely made of?
  a: 'Ice, with some rock: it is a little denser than ice and much less dense than rock.'
  id: astronomy/solar-system-and-stars/quick/a-moon-has-an-average-density
- q: A star dims by 0.04% when a planet crosses it. How wide is the planet compared with the star?
  a: One-fiftieth as wide, because √{0.0004} = 0.02.
  id: astronomy/solar-system-and-stars/quick/a-star-dims-by-0-04-when
- q: How much energy comes from fusing 1 kg of hydrogen?
  a: About 6.4 × 10¹⁴ J, because 0.0071 × 9.00 × 10¹⁶ ≈ 6.4 × 10¹⁴.
  id: astronomy/solar-system-and-stars/quick/how-much-energy-comes-from-fusing
- q: A star's parallax is 0.04 arcsecond. How far away is it?
  a: "25 parsecs, or about 82 light-years, because 1 ÷ 0.04 = 25 and 25 × 3.26 = 81.5."
  id: astronomy/solar-system-and-stars/quick/a-star-s-parallax-is-0-04-arcsecond
- q: Two stars have the same temperature, and one gives out 100 times as much light. How do their radii compare?
  a: The brighter one is 10 times as wide, because light goes with the area and 10² = 100.
  id: astronomy/solar-system-and-stars/quick/two-stars-have-the-same-temperature
- q: A cluster's turnoff is at stars of 1 Sun. About how old is it, and which kind of cluster is it likely to be?
  a: About 10 billion years old, and so most likely a globular cluster.
  id: astronomy/solar-system-and-stars/quick/a-cluster-s-turnoff-is-at-stars
- q: How far is it from the center to the event horizon of a black hole of 12 Suns that does not spin?
  a: About 35 km, because 12 × 2.95 = 35.4.
  id: astronomy/solar-system-and-stars/quick/how-far-is-it-from-the
```
