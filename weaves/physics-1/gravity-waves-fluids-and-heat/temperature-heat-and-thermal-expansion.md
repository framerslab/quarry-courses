---
id: "3ac18048-f710-589f-b76f-9cc2319b6e56"
slug: temperature-heat-and-thermal-expansion
title: Temperature, heat, and thermal expansion
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/gravity-waves-fluids-and-heat/temperature-heat-and-thermal-expansion
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Temperature, heat, and thermal expansion

## In plain words

Which would melt more ice, a cup of boiling water or a bathtub of warm water? The cup is hotter, but the tub wins by far, because there is so much more water in it. **Temperature** says how hot something is. **Heat** is energy that passes from a hotter thing to a colder one because of the difference between them. How much heat it takes to warm something depends on how much of it there is and on what it is made of. Water takes a lot, metals take little. Most things also grow a little as they warm. That is why there are gaps between the parts of a bridge, and why a tight metal lid turns more freely after warm water has run over it.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Heating 1 kg of ice
    data:
      values:
      - Q: 0
        T: -20
      - Q: 42
        T: 0
      - Q: 375
        T: 0
      - Q: 626
        T: 60
    layer:
    - mark: line
      encoding:
        x:
          field: Q
          type: quantitative
          title: Heat added (kJ)
        "y":
          field: T
          type: quantitative
          title: Temperature (°C)
          scale:
            domain:
            - -30
            - 75
    - mark: text
      data:
        values:
        - Q: 208
          T: 8
          label: 'melting: 333 kJ'
        - Q: 455
          T: 48
          label: water
      encoding:
        x:
          field: Q
          type: quantitative
        "y":
          field: T
          type: quantitative
        text:
          field: label
caption: One kilogram of ice from −20 °C to water at 60 °C. The ice warms with 42 kJ, melts with 333 kJ while the temperature stands at 0 °C, and the water warms to 60 °C with another 251 kJ.
```

![Heating 1 kg of ice. Temperature (°C) by Heat added (kJ). −20 at 0, 0 at 42, 0 at 375 and 60 at 626. Marked: melting: 333 kJ and water.](./assets/diagrams/temperature-heat-and-thermal-expansion-picture-1.svg)

## Why it works

A warmer thing is one whose atoms jiggle harder. Twice the mass has twice as many atoms to stir up, and twice the rise in temperature takes twice the energy for each. That is Q = mcΔT, where c depends on the material. While ice melts, the energy does another job. It frees the molecules from their fixed places in the crystal, and until the last of the ice is gone the temperature stands still. Growing has the same root. Neighboring atoms push each other away sharply when they come too close, and pull each other back more softly when they drift apart. So atoms that jiggle harder stay a little farther apart on average, by the same fraction everywhere. So a bar twice as long grows by twice as much.

## The rule

Without a change of state, and with no work done on it, a mass m that warms by ΔT takes in Q = mcΔT. Here c is the **specific heat** of the material, in J/(kg·°C), which hardly changes over the ranges used here. At its melting or boiling point it takes in Q = mL with no change of temperature. L is the **latent heat**: L_{f} for melting, L_{v} for boiling. Q is negative for heat that goes out. If no heat comes in from outside or escapes, and no work is done, all the heats add up to 0. A bar of length L_{0} grows by ΔL = αL_{0}ΔT, where α belongs to the material. A solid that grows alike in all directions gains very nearly the volume ΔV = 3αV_{0}ΔT. The kelvin scale starts at absolute zero, the lowest temperature there can be: add 273.15 to °C. A change of 1 °C is also a change of 1 K.

## How to do it

1. List the parts: the mass, the material, the state, and the temperature before and after.
2. Cut each path into stages. Use mcΔT while the temperature changes. Use +mL while something melts or boils and takes heat in, and −mL while it freezes or condenses and gives heat out.
3. In a well insulated mixture, set the sum of all the heats equal to 0. Always take ΔT as the end minus the start, and the signs come out right.
4. If there is ice, first compare two amounts: the heat the warm part can give down to 0 °C, and the heat it takes to bring the ice up to 0 °C and melt all of it.
5. For a change of length, use ΔL = αL_{0}ΔT. The units of ΔL are those of L_{0}.

## Table

```quarry-table
head:
- Material
- c in J/(kg·°C)
rows:
- - Water
  - "4,184"
- - Ice
  - "2,100"
- - Aluminum
  - "900"
- - Iron
  - "450"
- - Copper
  - "385"
```

## Worked example

```quarry-example
id: physics-1/gravity-waves-fluids-and-heat/temperature-heat-and-thermal-expansion/example
title: Hot iron in a bucket
q: An iron weight of 1.2 kg at 95 °C is lowered into 1.5 kg of water at 15 °C in an insulated bucket. What temperature do they reach together? Leave out the heat that the bucket takes.
steps:
- do: 'Iron: mc = 1.2 × 450 = 540 J/°C. Water: mc = 1.5 × 4,184 = 6,276 J/°C.'
  because: This is the heat each of them trades for one degree.
- do: "540(T − 95) + 6,276(T − 15) = 0."
  because: No heat escapes, so the two heats add up to 0. T is the shared temperature at the end.
- do: "6,816T = 540 × 95 + 6,276 × 15 = 51,300 + 94,140 = 145,440."
  because: Multiply out and collect the terms with T.
- do: T = [[145,440|6,816]] ≈ 21.3 °C.
  because: Divide both sides by 6,816.
a: About 21.3 °C
check: The iron gives 540 × (95 − 21.34) ≈ 39,800 J, and the water takes 6,276 × (21.34 − 15) ≈ 39,800 J.
```

## The trap

Using Q = mcΔT straight through a melting or boiling point. The flat stretches cost heat and do not show on the thermometer. Ask of every path whether something melts, freezes, boils or condenses on the way, as water does at 0 °C and 100 °C at normal air pressure. If it does, add mL for the mass that changes.

## Other ways to see it

```quarry-ways
- label: As two tanks of water
  text: Think of temperature as the level of the water in a tank, and of heat as the water that runs. Join a narrow tank with a high level to a wide tank with a low one. Water runs from the higher level to the lower until the two are equal, even if the wide tank held more water at the start. The narrow tank's level falls a long way, and the wide one's rises a little.
- label: With small numbers
  text: To warm 1 kg of water by 1 °C takes 4,184 J. The same heat warms 1 kg of iron by more than 9 °C, because iron asks for only 450 J per degree.
- label: Why a hole grows too
  text: 'Enlarge a photograph of a metal ring, and everything in it grows by the same factor: the outer edge, the band and the hole. Warming a real ring does the same, by a much smaller factor. A disk cut from the same plate to fit the hole would grow as much as the hole does.'
```

## Going further

```quarry-parts
- title: Melting and boiling
  plain: Picture ice and pure water in a pot over a flame, well stirred and at normal air pressure. A thermometer in it stays at 0 °C until the last ice has gone. Then the water warms to 100 °C, and the thermometer stops again while the water boils. Both times the heat goes on flowing in. It goes into loosening the hold that the molecules have on one another, and not into making them faster.
  facts:
  - For ice at 0 °C, L_{f} = 3.33 × 10^{5} J/kg. For water at 100 °C, L_{v} = 2.26 × 10^{6} J/kg, almost 7 times as much.
  - 'On the way back the same heat comes out: freezing water and condensing steam give heat away, so their Q is negative.'
  visual:
    kind: value_rows
    params:
      headings:
      - "1 kg of water"
      - Heat
      rows:
      - - melt it at 0 °C
        - "333 kJ"
      - - warm to 100 °C
        - "418 kJ"
      - - boil it away
        - "2,260 kJ"
      focus:
      - 3
    caption: From ice at 0 °C to steam at 100 °C. Boiling away takes more than all the rest together.
  example:
    id: physics-1/gravity-waves-fluids-and-heat/temperature-heat-and-thermal-expansion/parts/melting-and-boiling/example
    title: Ice for the lemonade
    q: A jug holds 0.30 kg of lemonade at 25 °C. How much ice at 0 °C must melt to bring it down to 0 °C? Treat lemonade as water and the jug as a perfect insulator that takes no heat itself.
    steps:
    - do: The lemonade gives off 0.30 × 4,184 × 25 = 31,380 J.
      because: It cools by 25 °C without a change of state.
    - do: m = [[31,380|3.33 × 10^{5}]] ≈ 0.094 kg.
      because: All of that heat goes into melting, at 3.33 × 10^{5} J for each kilogram.
    a: About 94 g
    check: "1 g of ice takes 333 J to melt, and 94 × 333 ≈ 31,300 J."
- title: Thermal expansion
  plain: When a long steel beam warms, it grows by a few hundredths of a percent. You cannot see it, but over a bridge it adds up to centimeters. If the beam has no room to grow, it pushes on whatever holds it with great force. So builders leave gaps.
  facts:
  - 'For steel α is about 1.15 × 10^{−5} per °C: each meter grows by 0.0115 mm for each degree.'
  - An even bar held so firmly that it can neither grow nor bend is squeezed instead. As long as it stays elastic, the stress in it is [[F|A]] = YαΔT, where Y is its Young's modulus.
  - Water is an exception. From 0 to 4 °C it shrinks as it warms, and ice is less dense than water. That is why a lake freezes from the top.
  visual:
    kind: fntable
    params:
      in: ΔT (°C)
      out: ΔL (mm)
      x:
      - 10
      - 20
      - 30
      - 40
      "y":
      - "1.15"
      - "2.30"
      - "3.45"
      - "4.60"
    caption: How much a steel bar 10 m long grows as it warms by ΔT.
  example:
    id: physics-1/gravity-waves-fluids-and-heat/temperature-heat-and-thermal-expansion/parts/thermal-expansion/example
    title: Room for a bridge
    q: The steel deck of a bridge is 60 m long. Over the year its temperature goes from −15 °C to 40 °C. By how much does its length change? For steel, α = 1.15 × 10^{−5} per °C.
    steps:
    - do: ΔT = 40 − (−15) = 55 °C.
      because: Going from below zero to above it, the two parts add.
    - do: ΔL = (1.15 × 10^{−5})(60)(55) ≈ 0.038 m.
      because: ΔL = αL_{0}ΔT, with α for steel.
    a: About 3.8 cm
    check: Each meter grows by 0.0115 × 55 ≈ 0.63 mm, and 60 × 0.63 ≈ 38 mm.
```

## Common mistakes

```quarry-counter
- wrong: An ice cube sends cold into your drink.
  why: There is no such thing as cold that flows. Energy passes from the drink into the ice, and with less energy the drink is colder.
  right: Heat goes one way here, from the warm drink to the cold ice.
- wrong: When a metal plate is heated, the metal grows into the hole and makes it smaller.
  why: The rim of the hole is a length of metal like any other. It gets longer, and a longer rim goes around a wider hole.
  right: The hole grows by the same fraction as the plate.
```

## Tips

- The end temperature of a mixture lies between the two starting temperatures. If yours does not, look at your signs, or for ice.
- In mcΔT and αL_{0}ΔT, °C and K give the same number, because only the change counts.

## Reminders

```quarry-remind
- skill: Mechanical power and efficiency
  text: 'Power is energy divided by time: a 1,500 W heater gives 1,500 J every second.'
```

## Practice ladder

```quarry-ladder
- id: physics-1/gravity-waves-fluids-and-heat/temperature-heat-and-thermal-expansion/ladder/rung-1-put-the-kettle-on
  title: 'Rung 1: put the kettle on'
  q: How much heat does it take to warm 0.75 kg of water from 20 °C to 100 °C? How long does a 1,500 W kettle need, if all of its energy goes into the water?
  steps:
  - do: Q = 0.75 × 4,184 × 80 = 251,040 J.
    because: ΔT = 100 − 20 = 80 °C, and the water does not boil away.
  - do: t = [[251,040|1,500]] ≈ 167 s.
    because: "1,500 W is 1,500 J each second."
  a: |-
    About 251 kJ
    About 167 s, a little under 3 minutes
  check: In 167 s the kettle gives 167 × 1,500 = 250,500 J.
- id: physics-1/gravity-waves-fluids-and-heat/temperature-heat-and-thermal-expansion/ladder/rung-2-which-metal-is-it
  title: 'Rung 2: which metal is it?'
  q: A block of 0.20 kg takes in 3,080 J and warms by 40 °C. Is it aluminum, iron or copper? Their specific heats are 900, 450 and 385 J/(kg·°C).
  steps:
  - do: c = [[Q|mΔT]] = [[3,080|0.20 × 40]] = 385 J/(kg·°C).
    because: Solve Q = mcΔT for c.
  - do: The table gives 385 for copper.
    because: The specific heat belongs to the material, not to the size of the block.
  a: Copper
  check: "0.20 × 385 × 40 = 3,080 J. An aluminum block would have needed 7,200 J."
- id: physics-1/gravity-waves-fluids-and-heat/temperature-heat-and-thermal-expansion/ladder/rung-3-ice-from-the-freezer
  title: 'Rung 3: ice from the freezer'
  q: How much heat turns 0.050 kg of ice at −18 °C into water at 10 °C?
  steps:
  - do: 'Warm the ice: 0.050 × 2,100 × 18 = 1,890 J.'
    because: It must reach 0 °C before it can melt.
  - do: 'Melt it: 0.050 × 3.33 × 10^{5} = 16,650 J.'
    because: The temperature stays at 0 °C.
  - do: 'Warm the water: 0.050 × 4,184 × 10 = 2,092 J.'
    because: Now it is water, with the specific heat of water.
  - do: Together 20,632 J.
    because: The three stages come one after the other, so their heats add.
  a: About 20,600 J
  check: For a whole kilogram the stages take 37,800 J, 333,000 J and 41,840 J, 412,640 J in all, and 0.050 × 412,640 = 20,632 J.
- id: physics-1/gravity-waves-fluids-and-heat/temperature-heat-and-thermal-expansion/ladder/rung-4-a-ring-that-is-too-small
  title: 'Rung 4: a ring that is too small'
  q: At 20 °C a steel ring has a hole 49.97 mm wide. To what temperature must it be heated to slip over a shaft of 50.00 mm? For steel, α = 1.15 × 10^{−5} per °C.
  steps:
  - do: The hole must grow by 0.03 mm.
    because: A hole grows as if it were filled with steel.
  - do: ΔT = [[ΔL|αL_{0}]] = [[0.03|(1.15 × 10^{−5})(49.97)]] ≈ 52 °C.
    because: Both lengths are in millimeters, so their units cancel.
  - do: T = 20 + 52 = 72 °C.
    because: ΔT counts from the starting temperature. In a workshop a ring this hot is held with tongs, because it burns the skin.
  a: To about 72 °C, and a little more to leave some play
  check: "49.97 × 1.15 × 10^{−5} × 52 ≈ 0.030 mm."
- id: physics-1/gravity-waves-fluids-and-heat/temperature-heat-and-thermal-expansion/ladder/rung-5-does-all-the-ice-melt
  title: 'Rung 5: does all the ice melt?'
  q: In an insulated box, 0.20 kg of ice at 0 °C is added to 0.50 kg of water at 24 °C. What is in the box in the end?
  steps:
  - do: Down to 0 °C the water can give 0.50 × 4,184 × 24 = 50,208 J.
    because: It cannot go lower while there is ice to melt.
  - do: To melt all the ice takes 0.20 × 3.33 × 10^{5} = 66,600 J.
    because: Compare the two before you write any equation for T.
  - do: Only [[50,208|3.33 × 10^{5}]] ≈ 0.15 kg melts.
    because: The water has too little to give, so everything ends at 0 °C.
  a: "0.65 kg of water and 0.05 kg of ice, all at 0 °C"
  check: "0.1508 × 3.33 × 10^{5} ≈ 50,200 J, all that the water gives. If you suppose that all the ice melts, 66,600 + 0.70 × 4,184 × T = 50,208 gives T ≈ −5.6 °C. Water below 0 °C beside melting ice makes no sense, so some ice is left."
```

## Flash cards

```quarry-flash
- id: physics-1/gravity-waves-fluids-and-heat/temperature-heat-and-thermal-expansion/flash/you-heat-a-mixture-of-ice
  q: You heat a mixture of ice and water, and the thermometer does not move. Where does the heat go?
  a: Into melting. It frees molecules from the crystal, and the temperature stays at 0 °C until the ice is gone.
- id: physics-1/gravity-waves-fluids-and-heat/temperature-heat-and-thermal-expansion/flash/equal-masses-of-water-and-copper
  q: Equal masses of water and copper take in the same heat. Which warms more?
  a: The copper, by about 11 times as much. Its specific heat is 385 J/(kg·°C), and that of water is 4,184.
- id: physics-1/gravity-waves-fluids-and-heat/temperature-heat-and-thermal-expansion/flash/two-steel-rods-of-3-m
  q: Two steel rods, of 3 m and 6 m, warm by the same amount. How do their changes in length compare?
  a: The longer rod grows by twice as much. Each grows by the same fraction of its own length.
```
