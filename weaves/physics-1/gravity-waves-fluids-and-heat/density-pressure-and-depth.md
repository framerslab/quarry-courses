---
id: "5d5a9691-7581-5aa7-9557-7da635e00bab"
slug: density-pressure-and-depth
title: Density, pressure, and depth
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-1/gravity-waves-fluids-and-heat/density-pressure-and-depth
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Density, pressure, and depth

## In plain words

Walk over deep snow in boots and you sink in. Put on snowshoes and you stay on top. Your weight is the same, but now it rests on a larger area. The force on each square meter is called the **pressure**. Water and air press on things too. Anything that flows, a liquid or a gas, is called a **fluid**. A fluid at rest presses on everything it touches, whichever way the surface faces. Dive into a pool and your ears feel it. The deeper you go, the more water lies above you and has to be held up, so the harder the water presses. How heavy that water is depends on its **density**, the mass of each cubic meter.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Pressure in a lake (kPa)
    data:
      values:
      - h: 0
        P: 101.3
      - h: 10
        P: 199.3
      - h: 20
        P: 297.3
      - h: 30
        P: 395.3
      - h: 40
        P: 493.3
    layer:
    - mark: line
      encoding:
        x:
          field: h
          type: quantitative
          title: Depth (m)
        "y":
          field: P
          type: quantitative
          title: Pressure (kPa)
          scale:
            domain:
            - 0
            - 560
    - mark: point
      data:
        values:
        - h: 0
          P: 101.3
        - h: 10
          P: 199.3
        - h: 20
          P: 297.3
        - h: 30
          P: 395.3
      encoding:
        x:
          field: h
          type: quantitative
        "y":
          field: P
          type: quantitative
    - mark: text
      data:
        values:
        - h: 7.5
          P: 50
          label: "0 m: 101 kPa"
        - h: 16.5
          P: 145
          label: "10 m: 199 kPa"
        - h: 26.5
          P: 243
          label: "20 m: 297 kPa"
        - h: 34.5
          P: 341
          label: "30 m: 395 kPa"
      encoding:
        x:
          field: h
          type: quantitative
        "y":
          field: P
          type: quantitative
        text:
          field: label
caption: The pressure in fresh water at the surface and at 10, 20 and 30 m. At the surface it is that of the air, about 101 kPa (1 kPa is 1,000 newtons on each square meter). Every 10 m of depth adds 98 kPa.
```

![Pressure in a lake (kPa). Pressure (kPa) by Depth (m). 101.3 at 0, 199.3 at 10, 297.3 at 20, 395.3 at 30 and 493.3 at 40. Marked: 0 m: 101 kPa, 10 m: 199 kPa, 20 m: 297 kPa and 30 m: 395 kPa.](./assets/diagrams/density-pressure-and-depth-picture-1.svg)

## Why it works

Mark off a column of still water with area A that reaches from the surface down to depth h. Its volume is Ah, its mass is ρAh, where ρ is the density, and its weight is ρAhg. The air presses on its top with the pressure P_{0}. The column does not fall. So the water under it must push up as hard as the air pushes down, plus the weight: PA = P_{0}A + ρAhg. Divide by A, and the area is gone: P = P_{0} + ρgh. The water around the column only presses on its sides, so it neither lifts it nor pulls it down.

## The rule

Density is ρ = [[m|V]], in kg/m³. The Greek letter ρ is called rho. Pressure is P = [[F|A]], where F is the force at a right angle to the area A. Its unit is the pascal: 1 Pa = 1 N/m². In a fluid at rest that has the same density everywhere, the pressure at depth h is P = P_{0} + ρgh, where P_{0} is the pressure at its surface. That is the absolute pressure. The gauge pressure is the absolute pressure minus that of the air around us, which is about 101.3 kPa at sea level. It is negative where the fluid presses less than the air. Pressure added to an enclosed fluid at rest is passed on in full to every part of it. This is **Pascal's principle**.

## How to do it

1. Turn everything into kilograms, meters and pascals: 1 g/cm³ is 1,000 kg/m³, and 1 kPa is 1,000 Pa.
2. Measure h straight down from the surface, even if the pipe or the wall leans.
3. ρgh is the gauge pressure if the surface is open to the air. Add the pressure of the air, 101.3 kPa at sea level, for the absolute pressure.
4. For the force on a flat surface, multiply pressure by area. If normal air presses on the other side, use the gauge pressure.
5. If the depth changes along the surface, as on an upright wall, use the pressure halfway down a rectangle.

## Table

```quarry-table
head:
- Fluid or solid
- Density (kg/m³)
rows:
- - Fresh water
  - "1,000"
- - Seawater
  - "1,025"
- - Ice at 0 °C
  - "917"
- - Air at 20 °C, at sea level
  - "1.2"
```

## Worked example

```quarry-example
id: physics-1/gravity-waves-fluids-and-heat/density-pressure-and-depth/example
title: A camera on the floor of a lake
q: A camera lies on the floor of a lake, 18 m down. Its flat window measures 5.0 cm by 4.0 cm, and inside the case there is air at 101.3 kPa. What is the absolute pressure of the water there, and what net force pushes on the window?
steps:
- do: ρgh = 1,000 × 9.8 × 18 = 176,400 Pa.
  because: This is the gauge pressure, the part that the water adds.
- do: P = 101,300 + 176,400 = 277,700 Pa ≈ 278 kPa.
  because: The air presses on the lake, and the water passes that pressure on.
- do: A = 0.050 × 0.040 = 0.0020 m².
  because: The pascal is a newton on a square meter, so the area must be in square meters.
- do: F = 176,400 × 0.0020 ≈ 353 N, inward.
  because: The air inside pushes back with 101.3 kPa, so only the gauge pressure is left over.
a: |-
  About 278 kPa
  About 353 N inward
check: 'The water straight above 0.0020 m² fills 0.0020 × 18 = 0.036 m³. That is 36 kg, and it weighs 36 × 9.8 ≈ 353 N. For the pressure, take the column above 1 m²: 18 m³ of water weigh 18,000 × 9.8 = 176,400 N, and the air adds 101,300 N, 277,700 N in all.'
```

## The trap

Mixing gauge and absolute pressure. A tire gauge that reads 220 kPa means 220 kPa more than the air outside, so about 321 kPa in all. Both numbers are right, and they answer different questions. Write "gauge" or "absolute" beside every pressure you find.

## Other ways to see it

```quarry-ways
- label: As a stack of books
  text: Lay books on your hand one at a time. Your hand holds up all of them, and the book in the middle holds up only those above it. Water is stacked in the same way. Each layer holds up what lies above it, so the lowest layer is pressed hardest.
- label: A lake and a thin tube
  text: 'Stand an open tube, as wide as your thumb, beside a lake. Fill it to the same height, and join the two at the bottom with a pipe. If the lake pressed harder there, water would stream into the tube and lift its level above the lake''s. That does not happen: the two levels stay equal. At the same depth the pressure is the same, however wide the water is.'
- label: The air has weight too
  text: We live at the bottom of a deep layer of air. On every square meter of ground it presses with about 101,300 N, the weight of some 10 metric tons. You do not notice, because the same pressure acts from every side and also inside you.
```

## Going further

```quarry-parts
- title: The hydraulic lift
  plain: 'Picture a thin cylinder joined to a wide one, both full of oil and each closed by a piston. A push on the thin one adds pressure everywhere in the oil, and under the wide piston it acts on a larger area. So a small force on one side holds up a large weight on the other. You pay with distance: the small piston has to move much farther.'
  facts:
  - With both pistons at about the same height, [[F_{1}|A_{1}]] = [[F_{2}|A_{2}]].
  - The oil that leaves one side arrives on the other, so A_{1}d_{1} = A_{2}d_{2}. It follows that F_{1}d_{1} = F_{2}d_{2}. Without friction and leaks, the work is the same on both sides.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Small piston
        - "120 N"
      - - In the oil
        - "300 kPa"
      - - Large piston
        - "18,000 N"
    caption: The pressure is the same on both sides. The small piston has 4.0 cm² and the large one 600 cm², 150 times the area, so its force is 150 times as large.
  example:
    id: physics-1/gravity-waves-fluids-and-heat/density-pressure-and-depth/parts/the-hydraulic-lift/example
    title: Lift a van by hand
    q: In a hand-pumped lift, the small piston has an area of 4.0 cm² and the large one 600 cm². You push the small one with 120 N. How large a weight can the lift hold up, and how far must the small piston move in all to raise it by 2.0 cm?
    steps:
    - do: The areas are in the ratio 600 ÷ 4.0 = 150, so F_{2} = 150 × 120 = 18,000 N.
      because: The pressure is the same under both pistons, so the force goes with the area.
    - do: The small piston moves 150 × 2.0 = 300 cm = 3.0 m.
      because: The volume that leaves the thin cylinder fills the wide one.
    a: "18,000 N\n3.0 m, in many short strokes"
    check: 'Work in: 120 × 3.0 = 360 J. Work out: 18,000 × 0.020 = 360 J.'
- title: Measuring pressure with a column
  plain: Picture a tall tube, closed at the top, that stands in a bowl of water with no air left inside it. The air outside presses on the water in the bowl and pushes some of it up the tube. It stops when the column in the tube presses as hard as the air does. The height of the column measures the pressure of the air. A tool that does this is a barometer.
  facts:
  - For water, h = [[P_{0}|ρg]] = [[101,300|1,000 × 9.8]] ≈ 10.3 m, if the space above the column is empty. In truth a little water vapor fills it, and at 20 °C that takes off about 0.2 m. A denser liquid needs a shorter column.
  - Bend a tube like a U and leave one side open to the air. A gas on the other side moves the liquid. If the liquid stands higher by h on the open side, the gauge pressure of the gas is ρgh. If it stands lower by h, the gauge pressure is −ρgh.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Air presses
        - "101.3 kPa"
      - - "1 m of water"
        - "9.8 kPa"
      - - Column
        - "10.3 m"
    caption: Divide the pressure of the air by what each meter of water adds. A column of 10.3 m presses as hard as the whole layer of air above us.
  example:
    id: physics-1/gravity-waves-fluids-and-heat/density-pressure-and-depth/parts/measuring-pressure-with-a-column/example
    title: A bent tube on a gas line
    q: A U-shaped tube holds water. One side is joined to a gas line and the other is open to the air. The water stands 14 cm higher on the open side. What is the gauge pressure of the gas?
    steps:
    - do: Look at the level of the water on the gas side. On the open side, 14 cm of water lie above that level.
      because: In one still fluid, the pressure is the same at the same height.
    - do: ρgh = 1,000 × 9.8 × 0.14 = 1,372 Pa.
      because: The gas holds up those 14 cm of water, on top of the pressure of the air.
    a: About 1.4 kPa above the air
    check: "10.3 m of water balance 101.3 kPa, so 0.14 m balance 101.3 × 0.14 ÷ 10.3 ≈ 1.4 kPa."
```

## Common mistakes

```quarry-counter
- wrong: A wide tank presses harder on each square meter of its floor than a narrow one filled to the same height.
  why: The wide tank holds more water, but it also has more floor to carry it.
  right: At the same depth in the same fluid, the pressure is the same. The total force on the floor is larger, because the floor is.
- wrong: You pull a drink up a straw.
  why: Nothing in the straw has a hold on the drink. You take away some of the air in the straw, and the air outside, which presses on the drink, pushes it up.
  right: The outside air does the lifting. That is why no straw, however strong the pump, can raise water by more than about 10.3 m.
```

## Tips

- Ten meters of fresh water add 98 kPa, almost as much as all the air above us. Use that to check an answer in seconds.
- Pressure has no direction. The force it makes does: at a right angle to whatever surface is there.

## Reminders

```quarry-remind
- skill: Newton's laws and free-body diagrams
  text: Something that stays at rest has a net force of 0. The pushes up add up to the pushes down.
```

## Practice ladder

```quarry-ladder
- id: physics-1/gravity-waves-fluids-and-heat/density-pressure-and-depth/ladder/rung-1-boots-and-snowshoes
  title: 'Rung 1: boots and snowshoes'
  q: A hiker of 60 kg stands on snow, first in boots that touch 0.040 m² of it, then on snowshoes that touch 0.30 m². Compare the pressures.
  steps:
  - do: The force is the weight, 60 × 9.8 = 588 N.
    because: The hiker stands still, so the snow carries the whole weight.
  - do: 'Boots: 588 ÷ 0.040 = 14,700 Pa. Snowshoes: 588 ÷ 0.30 = 1,960 Pa.'
    because: Pressure is force divided by area.
  a: "14,700 Pa in boots, 1,960 Pa on snowshoes"
  check: The area is 7.5 times as large, and 14,700 ÷ 7.5 = 1,960.
- id: physics-1/gravity-waves-fluids-and-heat/density-pressure-and-depth/ladder/rung-2-the-density-of-a-bar
  title: 'Rung 2: the density of a bar'
  q: A metal bar measures 5.0 cm by 4.0 cm by 20 cm and has a mass of 3.6 kg. What is its density in kg/m³?
  steps:
  - do: V = 0.050 × 0.040 × 0.20 = 0.00040 m³.
    because: Turn each length into meters before multiplying.
  - do: ρ = [[3.6|0.00040]] = 9,000 kg/m³.
    because: Density is mass divided by volume.
  a: "9,000 kg/m³"
  check: 'In grams and centimeters: 3,600 g ÷ 400 cm³ = 9.0 g/cm³, nine times as dense as water.'
- id: physics-1/gravity-waves-fluids-and-heat/density-pressure-and-depth/ladder/rung-3-three-times-the-air
  title: 'Rung 3: three times the air'
  q: How deep in the sea is the absolute pressure three times that at the surface?
  steps:
  - do: 'The water must add twice the pressure of the air: ρgh = 2 × 101,300 = 202,600 Pa.'
    because: One of the three parts is there already, at the surface.
  - do: h = [[202,600|1,025 × 9.8]] ≈ 20.2 m.
    because: Seawater has a density of 1,025 kg/m³.
  a: About 20 m
  check: "1,025 × 9.8 × 20.17 ≈ 202,600 Pa, and adding 101,300 gives 303,900 = 3 × 101,300."
- id: physics-1/gravity-waves-fluids-and-heat/density-pressure-and-depth/ladder/rung-4-oil-on-water
  title: 'Rung 4: oil on water'
  q: In an open tank, a layer of oil 0.60 m deep floats on 1.5 m of water. The oil's density is 850 kg/m³. What is the gauge pressure at the bottom?
  steps:
  - do: The oil adds 850 × 9.8 × 0.60 = 4,998 Pa.
    because: This is the gauge pressure where the oil meets the water.
  - do: The water adds 1,000 × 9.8 × 1.5 = 14,700 Pa.
    because: The water starts with the oil's pressure at its top and adds its own ρgh.
  - do: Together 19,698 Pa ≈ 19.7 kPa.
    because: Each layer holds up everything above it.
  a: About 19.7 kPa
  check: The oil presses like 0.85 × 0.60 = 0.51 m of water. With the 1.5 m that makes 2.01 m, and 2.01 × 9,800 = 19,698 Pa.
- id: physics-1/gravity-waves-fluids-and-heat/density-pressure-and-depth/ladder/rung-5-a-gate-that-holds-back
  title: 'Rung 5: a gate that holds back a canal'
  q: An upright gate 2.0 m wide holds back water 1.2 m deep. Air is on its other side. What net force do the water and the air put on the gate?
  steps:
  - do: The gauge pressure is 0 at the surface and 1,000 × 9.8 × 1.2 = 11,760 Pa at the bottom.
    because: Air presses on the canal and on the back of the gate alike, so it cancels.
  - do: The average is 11,760 ÷ 2 = 5,880 Pa.
    because: The pressure grows in a straight line, and the gate is equally wide all the way down.
  - do: F = 5,880 × 2.0 × 1.2 = 14,112 N.
    because: Average pressure times wet area.
  a: About 14,100 N
  check: 'In one line: F = [[1|2]]ρgwh² = 0.5 × 1,000 × 9.8 × 2.0 × 1.2² = 14,112 N, with the width w and the depth h. How long the canal is plays no part.'
```

## Flash cards

```quarry-flash
- id: physics-1/gravity-waves-fluids-and-heat/density-pressure-and-depth/flash/a-pressure-gauge-reads-0-what
  q: A pressure gauge reads 0. What is the absolute pressure?
  a: That of the air around it, about 101.3 kPa at sea level. A gauge shows the difference from the pressure of the air.
- id: physics-1/gravity-waves-fluids-and-heat/density-pressure-and-depth/flash/what-does-the-pressure-in-still
  q: What does the pressure in still water depend on, besides the pressure on its surface?
  a: 'On its density, the depth and g: P = P_{0} + ρgh. The width and the shape of the container play no part.'
- id: physics-1/gravity-waves-fluids-and-heat/density-pressure-and-depth/flash/in-a-hydraulic-lift-the-large
  q: In a hydraulic lift the large piston has 50 times the area of the small one. What happens to the force, and what to the distance?
  a: The force is 50 times as large, and the distance is [[1|50]] as long. With no friction, the work is the same.
```
