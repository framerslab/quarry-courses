---
id: d0512a9a-9f03-597b-8aa2-f41d886ca381
slug: heat-and-specific-heat
title: Heat, temperature, and specific heat
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/thermochemistry-kinetics-equilibrium/heat-and-specific-heat
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Heat, temperature, and specific heat

## In plain words

A cup of boiling water and a bathtub of warm water: which would melt more ice? The bathtub. The cup is hotter, but the tub holds far more. Temperature tells you how hot a thing is. **Heat** is energy on the move from a hotter thing to a cooler one, and it is measured in joules (J). How much heat a change of temperature takes depends on how much stuff there is, what the stuff is, and how many degrees it moves. The **specific heat** of a substance is the heat that warms 1 gram of it by 1 °C. Liquid water needs 4.18 J and copper needs 0.385 J, so the same heat warms a gram of copper about eleven times as far as a gram of water.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - s: water
        rise: 2.4
      - s: aluminum
        rise: 11.1
      - s: copper
        rise: 26
    mark: bar
    encoding:
      x:
        field: s
        type: nominal
        title: "100 g each, given 1,000 J"
      "y":
        field: rise
        type: quantitative
        title: Warming, °C
caption: 'The same 1,000 J given to 100 g of each: water warms by 2.4 °C, aluminum by 11.1 °C and copper by 26.0 °C.'
```

![Warming, °C by 100 g each, given 1,000 J. water 2.4, aluminum 11.1 and copper 26.](./assets/diagrams/heat-and-specific-heat-picture-1.svg)

## Why it works

Temperature follows the average energy of motion of the particles. Heat that goes in is shared among all of them, so twice the mass means twice the particles and half the warming. The kind of substance matters partly for the same reason. A copper atom is more than twice as heavy as an aluminum atom, so a gram of copper holds fewer than half as many atoms to share the heat. In water, some of the energy also goes into loosening the attractions between neighboring molecules, not into speeding them up, and that helps to make its specific heat so large.

## The rule

q = m c ΔT, where q is the heat in joules, m the mass in grams, c the specific heat in J/(g·°C) and ΔT = T_{final} − T_{initial}. A positive q means the object gained heat, and a negative q means it lost heat. The formula holds while the substance stays in one state and does not react, at constant pressure and over a range where c hardly changes. When two objects trade heat only with each other, q_{1} + q_{2} = 0.

## How to do it

1. Write down m, c and the two temperatures. Compute ΔT as final minus initial. A change of 1 °C is also a change of 1 K, so ΔT is the same number on both scales.
2. Multiply: q = m c ΔT. The sign comes out by itself, plus for warming and minus for cooling.
3. To find m, c or ΔT, divide q by the product of the other two.
4. For two objects that end at one shared temperature, write m c ΔT for each, set the sum equal to 0 and solve for the final temperature.
5. Check that the shared temperature lies between the two starting temperatures.

## Table

```quarry-table
head:
- Substance
- c in J/(g·°C)
- Heat to warm 100 g by 10 °C
rows:
- - Liquid water
  - "4.18"
  - "4,180 J"
- - Ice, near 0 °C
  - "2.10"
  - "2,100 J"
- - Steam, near 100 °C
  - "2.08"
  - "2,080 J"
- - Aluminum
  - "0.90"
  - "900 J"
- - Copper
  - "0.385"
  - "385 J"
```

## Worked example

```quarry-example
id: general-chemistry/thermochemistry-kinetics-equilibrium/heat-and-specific-heat/example
title: Water for tea
q: How much heat warms 250 g of water from 15.0 °C to 95.0 °C?
steps:
- do: ΔT = 95.0 − 15.0 = 80.0 °C.
  because: The change is final minus initial.
- do: q = 250 · 4.18 · 80.0 = 83,600 J.
  because: q = m c ΔT, with c = 4.18 J/(g·°C) for liquid water.
- do: "83,600 J = 83.6 kJ."
  because: "1 kJ is 1,000 J."
a: "83.6 kJ, gained by the water"
check: Each degree takes 250 · 4.18 = 1,045 J, and 80 of them take 80 · 1,045 = 83,600 J.
```

## The trap

Putting the final temperature where ΔT belongs. Water that starts at 15 °C and ends at 95 °C has moved 80 °C, so the formula takes 80, not 95.

## Other ways to see it

```quarry-ways
- label: As buckets
  text: 'Think of temperature as the level in a bucket and of heat as the liquid you pour in. Water, with its large specific heat, is a wide bucket: a lot goes in before the level rises. Copper is a narrow one, and one cupful lifts the level a long way.'
- label: With numbers
  text: Give 1,000 J to 100 g of water. Each degree takes 100 · 4.18 = 418 J, so the water warms by 1,000 ÷ 418 = 2.4 °C. For 100 g of copper each degree takes 100 · 0.385 = 38.5 J, and 1,000 ÷ 38.5 = 26.0 °C.
```

## Common mistakes

```quarry-counter
- wrong: "100 g of water and 100 g of copper, both at 60 °C, have the same heat to give as they cool."
  why: The heat depends on the specific heat as well as on the temperature.
  right: Cooling to 20 °C, the water gives out 100 · 4.18 · 40 = 16,720 J and the copper 100 · 0.385 · 40 = 1,540 J.
- wrong: A hot object at 90 °C and cool water at 18 °C meet halfway, at 54 °C.
  why: Halfway is right only when both trade the same heat for each degree, that is, when m c is equal.
  right: In rung 3 the water's m c is about ten times the metal's, so they settle at 24.7 °C, near the water's start.
```

## Tips

- Work out m c first. It is the heat the object trades for each degree.
- The larger the specific heat, the smaller the swing in temperature.

## Reminders

```quarry-remind
- skill: Significant figures
  text: 'A product keeps as many significant figures as its least exact factor: 150 · 4.18 · 4.3 is good to two figures because of the 4.3.'
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/thermochemistry-kinetics-equilibrium/heat-and-specific-heat/ladder/rung-1-a-pan-that-cools
  title: 'Rung 1: a pan that cools'
  q: A 320 g aluminum pan cools from 180 °C to 30 °C. What is q for the pan?
  steps:
  - do: ΔT = 30 − 180 = −150 °C.
    because: Final minus initial is negative when a thing cools.
  - do: q = 320 · 0.90 · (−150) = −43,200 J.
    because: The minus sign carries through.
  a: 'q = −43,200 J: the pan loses about 43 kJ'
  check: The pan gives up 320 · 0.90 = 288 J for each degree, and 150 · 288 = 43,200 J.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/heat-and-specific-heat/ladder/rung-2-name-the-metal
  title: 'Rung 2: name the metal'
  q: A 75.0 g block takes in 1,440 J and warms from 21.0 °C to 71.0 °C. Is it aluminum, with a specific heat of 0.90 J/(g·°C), or copper, with 0.385?
  steps:
  - do: ΔT = 71.0 − 21.0 = 50.0 °C.
    because: Final minus initial.
  - do: c = [[q|m ΔT]] = [[1,440|75.0 · 50.0]] = 0.384 J/(g·°C).
    because: Divide q by the product of the other two.
  - do: The table gives 0.385 for copper and 0.90 for aluminum.
    because: Each substance has its own specific heat.
  a: Copper
  check: Aluminum would have needed 75.0 · 0.90 · 50.0 = 3,375 J, more than twice the heat it was given.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/heat-and-specific-heat/ladder/rung-3-hot-metal-in-cool-water
  title: 'Rung 3: hot metal in cool water'
  q: Hot metal burns, and water can spit from it, so this takes goggles and tongs. A 120 g piece of aluminum at 90.0 °C is lowered with tongs into 250 g of water at 18.0 °C in an insulated cup. What temperature do they settle at?
  steps:
  - do: 'Heat for each degree: metal 120 · 0.90 = 108 J, water 250 · 4.18 = 1,045 J.'
    because: m c is the heat a thing trades for each degree.
  - do: "108(T − 90.0) + 1,045(T − 18.0) = 0."
    because: They trade heat only with each other, so the two q's add up to 0.
  - do: "1,153T = 9,720 + 18,810 = 28,530, so T = 24.7 °C."
    because: Collect the T terms on one side and divide.
  a: "24.7 °C"
  check: The metal loses 108 · (90.0 − 24.744) = 7,048 J and the water gains 1,045 · (24.744 − 18.0) = 7,047 J. They agree except for rounding.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/heat-and-specific-heat/ladder/rung-4-a-specific-heat-from-the-water
  title: 'Rung 4: a specific heat from the water'
  q: 'With the same goggles and tongs, because hot metal burns: an 80.0 g piece of metal at 99.0 °C is moved with tongs into 150 g of water at 20.0 °C in an insulated cup. Both settle at 24.3 °C. Find the metal''s specific heat.'
  steps:
  - do: 'Water: q = 150 · 4.18 · (24.3 − 20.0) = 2,696 J.'
    because: Everything about the water is known, so start there.
  - do: 'Metal: q = −2,696 J and ΔT = 24.3 − 99.0 = −74.7 °C.'
    because: What the water gained, the metal lost.
  - do: c = [[−2,696|80.0 · (−74.7)]] = 0.45 J/(g·°C).
    because: Two negatives divide to a positive. The 4.3 °C change has two significant figures, so the answer keeps two.
  a: "0.45 J/(g·°C)"
  check: "80.0 · 0.45 · 74.7 ≈ 2,689 J, close to the 2,696 J the water gained."
```

## Flash cards

```quarry-flash
- id: general-chemistry/thermochemistry-kinetics-equilibrium/heat-and-specific-heat/flash/how-many-joules-warm-10-g
  q: How many joules warm 10 g of water by 1 °C?
  a: "41.8 J, because 10 · 4.18 · 1 = 41.8."
- id: general-chemistry/thermochemistry-kinetics-equilibrium/heat-and-specific-heat/flash/what-does-a-negative-q-say
  q: What does a negative q say about an object?
  a: It lost heat.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/heat-and-specific-heat/flash/same-mass-same-heat-which-warms
  q: 'Same mass, same heat: which warms more, copper or water?'
  a: Copper, because its specific heat is smaller.
```
