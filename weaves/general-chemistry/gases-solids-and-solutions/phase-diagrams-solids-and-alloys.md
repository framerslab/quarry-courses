---
id: "3b383fe2-f8aa-5940-ad5f-677667fe9bb0"
slug: phase-diagrams-solids-and-alloys
title: Phase diagrams, solids, and alloys
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/gases-solids-and-solutions/phase-diagrams-solids-and-alloys
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Phase diagrams, solids, and alloys

## In plain words

Dry ice is solid carbon dioxide, cold enough to freeze bare skin. A block of it left on a table shrinks away and never makes a puddle. Yet carbon dioxide held at 250 K and 40 atm is a liquid. Whether a substance is solid, liquid or gas depends on temperature and pressure together, so chemists draw a map of it, called a **phase diagram**. Temperature runs along the bottom and pressure up the side. Each region shows the form that lasts under those conditions, and each line is a border where two forms last side by side. The three borders meet at the **triple point**. The border between liquid and gas stops at the **critical point**. Beyond it liquid and gas are one and the same fluid.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - T: 216.6
        P: 5.12
      - T: 220
        P: 5.9
      - T: 226
        P: 7.5
      - T: 232
        P: 9.5
      - T: 238
        P: 11.8
      - T: 244
        P: 14.5
      - T: 250
        P: 17.6
      - T: 256
        P: 21.2
      - T: 262
        P: 25.3
      - T: 268
        P: 29.9
      - T: 274
        P: 35.2
      - T: 280
        P: 41.1
      - T: 286
        P: 47.7
      - T: 292
        P: 55
      - T: 298
        P: 63.3
      - T: 304
        P: 72.6
      - T: 304.1
        P: 72.8
    encoding:
      x:
        field: T
        type: quantitative
        title: Temperature (K)
        scale:
          domain:
          - 180
          - 320
      "y":
        field: P
        type: quantitative
        title: Pressure (atm)
        scale:
          domain:
          - 0
          - 90
    layer:
    - mark: line
      data:
        values:
        - T: 216.6
          P: 5.12
        - T: 220
          P: 5.9
        - T: 226
          P: 7.5
        - T: 232
          P: 9.5
        - T: 238
          P: 11.8
        - T: 244
          P: 14.5
        - T: 250
          P: 17.6
        - T: 256
          P: 21.2
        - T: 262
          P: 25.3
        - T: 268
          P: 29.9
        - T: 274
          P: 35.2
        - T: 280
          P: 41.1
        - T: 286
          P: 47.7
        - T: 292
          P: 55
        - T: 298
          P: 63.3
        - T: 304
          P: 72.6
        - T: 304.1
          P: 72.8
    - mark: line
      data:
        values:
        - T: 180
          P: 0.27
        - T: 185
          P: 0.43
        - T: 190
          P: 0.67
        - T: 194.7
          P: 1
        - T: 200
          P: 1.53
        - T: 205
          P: 2.25
        - T: 210
          P: 3.24
        - T: 214
          P: 4.29
        - T: 216.6
          P: 5.12
    - mark: line
      data:
        values:
        - T: 216.6
          P: 5.12
        - T: 217
          P: 24
        - T: 217.5
          P: 47.2
        - T: 218
          P: 70.5
        - T: 218.4
          P: 89.3
    - mark: point
      data:
        values:
        - T: 216.6
          P: 5.12
        - T: 304.1
          P: 72.8
    - mark: text
      data:
        values:
        - T: 198
          P: 50
          label: solid
        - T: 248
          P: 60
          label: liquid
        - T: 285
          P: 20
          label: gas
        - T: 198
          P: 8
          label: triple point
        - T: 290
          P: 78
          label: critical point
      encoding:
        text:
          field: label
caption: The phase diagram of carbon dioxide. The borders meet at the triple point, 217 K and 5.1 atm. The border between liquid and gas ends at the critical point, 304 K and 72.8 atm.
```

![Pressure (atm) by Temperature (K). Solid line: from 5.12 at 216.6 up to 72.8 at 304.1. Dashed line: from 0.27 at 180 up to 5.12 at 216.6. Dotted line: 5.12 at 216.6, 24 at 217, 47.2 at 217.5, 70.5 at 218 and 89.3 at 218.4. 5.12 at 216.6 and 72.8 at 304.1. Marked: solid, liquid, gas, triple point and critical point.](./assets/diagrams/phase-diagrams-solids-and-alloys-picture-1.svg)

## Why it works

Heat shakes molecules apart, and pressure crowds them together. Gas takes up by far the most room, so raising the pressure favors a liquid or a solid, and raising the temperature favors the gas. On a border the two forms trade molecules at equal rates, so neither one grows. Which way the border between solid and liquid leans depends on which of the two is denser. In most substances the solid is, so squeezing favors the solid and the line leans to the right. Ice is less dense than liquid water. Squeezing favors the liquid, and water's line leans to the left.

## The rule

Find the point (T, P). Inside a region one phase lasts, on a border two (until the liquid-gas border ends at the critical point), and at the triple point three. The normal melting point is where the border between solid and liquid crosses P = 1 atm, and the normal boiling point is where the border between liquid and gas does. A substance whose triple point lies above 1 atm, such as carbon dioxide, has neither. Below the pressure of the triple point no liquid lasts, and heating turns the solid straight into gas, which is **sublimation**. Above the critical temperature no pressure can make a separate liquid. Above both the critical temperature and the critical pressure the substance is a **supercritical fluid**. (At far higher pressures it can turn solid.)

## How to do it

1. Mark the temperature and the pressure, and read the region you are in.
2. For heating or cooling at a fixed pressure, draw a level line through the point. For squeezing at a fixed temperature, draw an upright one.
3. Name each border the line crosses. Solid to liquid is melting, liquid to gas is boiling, solid to gas is sublimation. The reverse changes are freezing, condensing and deposition.
4. Compare the pressure with that of the triple point to see whether a liquid can appear.
5. For a solid, go on to ask what its particles are and what holds them. The two parts of this lesson sort them.

## Worked example

```quarry-example
id: general-chemistry/gases-solids-and-solutions/phase-diagrams-solids-and-alloys/example
title: Two ways to warm carbon dioxide
q: Solid carbon dioxide is warmed from 180 K to 290 K. Say what happens (a) at 1.0 atm, where its solid and gas share a border at 195 K, and (b) at 40 atm, where its liquid and gas share one at 279 K. The triple point is at 217 K and 5.1 atm, and the solid-liquid border runs up from it nearly upright.
steps:
- do: (a) The level line at 1.0 atm lies below the triple point, 5.1 atm.
  because: Below that pressure no liquid lasts.
- do: It crosses one border, from solid to gas, at 195 K.
  because: The solid sublimes.
- do: (b) The line at 40 atm lies above the triple point and below the critical point, 72.8 atm.
  because: So it crosses the liquid region.
- do: It meets the solid-liquid border near 217 K and the liquid-gas border at 279 K.
  because: The solid-liquid border is nearly upright, so it stays close to the triple point's 217 K.
a: |-
  (a) It sublimes at 195 K, with no liquid.
  (b) It melts near 217 K and boils at 279 K.
check: Path (a) stays at 1.0 atm, below 5.1 atm all the way, so it can meet no liquid. At 290 K liquid and gas share a border at about 52 atm. Path (b) ends at 40 atm, below that border, so it must end as gas.
```

## The trap

Expecting every solid to melt at 1 atm. Look at the triple point first. If its pressure is above 1 atm, as with carbon dioxide, the solid turns straight into gas.

## Other ways to see it

```quarry-ways
- label: As a walk on the map
  text: 'Heating at a fixed pressure is a walk to the right, and squeezing at a fixed temperature is a walk upward. Each border you cross is a change of phase. Warm carbon dioxide at 1 atm and you walk along the bottom of the map: from solid into gas at 195 K, which is −78 °C, with no liquid on the way.'
  visual:
    kind: vega_lite
    params:
      spec:
        data:
          values:
          - T: 216.6
            P: 5.12
          - T: 220
            P: 5.9
          - T: 226
            P: 7.5
          - T: 232
            P: 9.5
          - T: 238
            P: 11.8
        encoding:
          x:
            field: T
            type: quantitative
            title: Temperature (K)
            scale:
              domain:
              - 180
              - 240
          "y":
            field: P
            type: quantitative
            title: Pressure (atm)
            scale:
              domain:
              - 0
              - 12
        layer:
        - mark: line
          data:
            values:
            - T: 216.6
              P: 5.12
            - T: 220
              P: 5.9
            - T: 226
              P: 7.5
            - T: 232
              P: 9.5
            - T: 238
              P: 11.8
        - mark: line
          data:
            values:
            - T: 180
              P: 0.27
            - T: 185
              P: 0.43
            - T: 190
              P: 0.67
            - T: 194.7
              P: 1
            - T: 200
              P: 1.53
            - T: 205
              P: 2.25
            - T: 210
              P: 3.24
            - T: 214
              P: 4.29
            - T: 216.6
              P: 5.12
        - mark: line
          data:
            values:
            - T: 216.6
              P: 5.12
            - T: 216.75
              P: 12
        - mark:
            type: rule
            strokeDash:
            - 4
            - 3
          data:
            values:
            - P: 1
          encoding:
            x: null
            "y":
              field: P
              type: quantitative
              title: Pressure (atm)
              scale:
                domain:
                - 0
                - 12
        - mark: point
          data:
            values:
            - T: 194.7
              P: 1
        - mark: text
          data:
            values:
            - T: 200
              P: 8
              label: solid
            - T: 224
              P: 10.5
              label: liquid
            - T: 230
              P: 3
              label: gas
            - T: 185
              P: 1.1
              label: "1 atm"
          encoding:
            text:
              field: label
    caption: The bottom of the same map. The level dashed line at 1 atm passes from solid to gas at 195 K. It runs below the triple point, so it never meets the liquid.
- label: As two substances side by side
  text: Ordinary air presses with 1 atm. Water's triple point lies far below that, at 0.0060 atm, so ice in a warm room melts. Carbon dioxide's lies above it, at 5.1 atm, so dry ice cannot melt there. The same room, two triple points, two results.
  visual:
    kind: value_rows
    params:
      headings:
      - Triple point
      - T
      - P (atm)
      rows:
      - - Water
        - "0.01 °C"
        - "0.0060"
      - - CO₂
        - −56.6 °C
        - "5.1"
      focus: []
    caption: At 1 atm you are above water's triple point and below that of carbon dioxide.
- label: As a surface that vanishes
  text: Imagine a strong glass tube, and only imagine it, because a real one can burst. It holds exactly the amount of carbon dioxide that would fill it at the critical point. At 25 °C about half of the space is then liquid and half is gas. As it warms, the liquid swells and grows thinner while the gas above it grows denser. At 31 °C the two have the same density, and the surface between them fades out. That is the critical point.
```

## Going further

```quarry-parts
- title: Four kinds of crystal
  plain: 'In a **crystal** the particles sit in a pattern that repeats in every direction. What the particles are, and what holds them, decides how the solid behaves. Bonding sorts crystals into four kinds: **ionic**, **molecular**, **covalent-network** and **metallic** solids. To melt a molecular crystal you only have to pull whole molecules apart. To melt a covalent network you have to break covalent bonds, which takes a far higher temperature.'
  facts:
  - 'Ionic, such as salt, NaCl: ions held by the pull of opposite charges. Hard but brittle. Conducts electricity when melted or dissolved, but hardly at all as a solid.'
  - 'Molecular, such as naphthalene, C₁₀H₈, used in mothballs: whole molecules held by intermolecular forces. Soft, melts at a low temperature, does not conduct.'
  - 'Covalent network, such as quartz, SiO₂, or diamond: atoms joined by covalent bonds throughout. Most are very hard, melt at a very high temperature if they melt at all, and do not conduct. Graphite is the exception: it is soft and conducts.'
  - 'Metallic, such as aluminum: metal atoms that share their outer electrons. Conducts as a solid, and most bend without breaking.'
  - Glass has no repeating pattern. It is an amorphous solid, and it softens over a range of temperatures instead of melting at one.
  visual:
    kind: value_rows
    params:
      headings:
      - Solid
      - Melts at
      rows:
      - - Naphthalene
        - "80 °C"
      - - Aluminum
        - "660 °C"
      - - Salt, NaCl
        - "801 °C"
      - - Silica, SiO₂
        - "1,710 °C"
      focus: []
    caption: 'One solid of each kind. The molecular one melts lowest and the covalent network highest. Metals vary a great deal: mercury melts at −39 °C.'
  example:
    id: general-chemistry/gases-solids-and-solutions/phase-diagrams-solids-and-alloys/parts/four-kinds-of-crystal/example
    title: Sort four unknown solids
    q: Four solids are one of each kind. Solid A melts at 712 °C, shatters under a hammer, and conducts only when melted. Solid B melts at 95 °C and never conducts. Solid C conducts as a solid and can be hammered into foil. Solid D scratches glass, does not conduct, and has not melted at 2,000 °C. Which is which?
    steps:
    - do: C is metallic.
      because: Of the four kinds, only a metal conducts as a solid and can be hammered into foil.
    - do: A is ionic.
      because: Its charges are locked in the crystal and move once it melts.
    - do: B is molecular and D is a covalent network.
      because: Neither conducts, but B melts low, so only weak forces hold its molecules together. D is hard and has not melted at 2,000 °C, which fits a network of covalent bonds.
    a: |-
      A: ionic
      B: molecular
      C: metallic
      D: covalent network
    check: 'Each kind is used once. Without the first sentence D could also be ionic: magnesium oxide does not melt at 2,000 °C either.'
- title: Alloys
  plain: An **alloy** is a metal mixed with one or more other elements to get properties that the pure metal lacks. If the added atoms are close in size to the host's and much like them, they can take the places of host atoms. That is a **substitutional alloy**, and brass, which is zinc in copper, is one. If the added atoms are much smaller, they can sit in the gaps between host atoms. That is an **interstitial alloy**, and carbon dissolved in iron, one of the forms that carbon takes in steel, is one. In both, atoms of the wrong size roughen the smooth layers of the metal. The layers slide past each other less freely, so the alloy is usually harder than the pure metal.
  facts:
  - 'Copper atoms have a radius of 128 pm (picometers: 1 pm is 10^{−12} m) and zinc atoms 133 pm, about 4 percent apart, so zinc can take copper''s place.'
  - Iron atoms have a radius of 124 pm and carbon atoms about 77 pm. Carbon sits in the gaps, and since it is larger than the gap it strains the iron around it.
  - 'Stainless steel is both kinds at once: chromium takes the place of iron, and carbon sits in the gaps.'
  example:
    id: general-chemistry/gases-solids-and-solutions/phase-diagrams-solids-and-alloys/parts/alloys/example
    title: Which kind of alloy?
    q: 'Both jobs here are for trained people with the right equipment: molten metal and red-hot iron burn badly, and fine carbon powder can catch fire. A jeweler melts silver (radius 144 pm) into gold (144 pm). A toolmaker heats iron (124 pm) in carbon powder, and carbon atoms (77 pm) work their way in. Name the kind of each alloy.'
    steps:
    - do: Silver and gold atoms are the same size.
      because: An atom of equal size fits a host's place in the pattern but is far too big for a gap.
    - do: Carbon has [[77|124]] = 0.62 of iron's radius.
      because: As a rule an atom this much smaller does not hold an iron atom's place. It is a tight fit between them, and it pushes its neighbors apart a little.
    a: |-
      Gold with silver: substitutional
      Iron with carbon: interstitial
    check: X-rays show where the atoms are. In gold with silver both kinds stand in the places of one pattern. In iron with carbon the iron keeps its pattern, a little stretched, and the carbon sits between.
```

## Common mistakes

```quarry-counter
- wrong: Solid salt conducts electricity, because it is made of ions.
  why: A current needs charges that can travel, and in the crystal every ion is held in its place.
  right: Salt conducts when it is melted or dissolved, because then its ions move.
- wrong: Carbon dioxide and silica, SiO₂, the substance of quartz, should melt at similar temperatures, since carbon and silicon are in the same group.
  why: Carbon dioxide is separate molecules with weak forces between them. Silica is one network of covalent bonds.
  right: Dry ice turns to gas at −78 °C. Silica melts near 1,710 °C.
```

## Tips

- Squeezing favors the denser phase. For nearly every substance that is the solid. For water it is the liquid.
- Normal means at 1 atm. Water's normal boiling point is 100 °C. In the thinner air of a high mountain it boils at a lower temperature.

## Reminders

```quarry-remind
- skill: Intermolecular forces
  text: Dispersion forces, dipole-dipole forces and hydrogen bonds act between molecules and are far weaker than the covalent bonds within them.
- skill: Kelvin temperature
  text: "304 K is 304 − 273 = 31 °C."
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/gases-solids-and-solutions/phase-diagrams-solids-and-alloys/ladder/rung-1-read-a-region
  title: 'Rung 1: read a region'
  q: At 250 K carbon dioxide's liquid-gas border lies at 17.6 atm. Which phase lasts at 250 K and 10 atm? Which at 250 K and 40 atm?
  steps:
  - do: "250 K is warmer than the solid-liquid border, which is near 217 K, so neither point is solid."
    because: The border is nearly upright on the map.
  - do: "10 atm is below 17.6 atm, so the first point is gas. 40 atm is above it, so the second is liquid."
    because: Pressure favors the form that takes less room.
  a: "10 atm: gas\n40 atm: liquid"
  check: In the picture the point (250, 40) lies above the liquid-gas curve and (250, 10) below it.
- id: general-chemistry/gases-solids-and-solutions/phase-diagrams-solids-and-alloys/ladder/rung-2-squeeze-some-ice
  title: 'Rung 2: squeeze some ice'
  q: Ice is held at −1 °C and squeezed harder and harder. Its border with liquid water leans left, by about 1 °C for each 130 atm. What happens first?
  steps:
  - do: Squeezing at a fixed temperature is a walk straight up from (−1 °C, 1 atm).
    because: Only the pressure changes.
  - do: At about 130 atm the walk meets the leaning border, and the ice melts.
    because: Liquid water is denser than ice, so pressure favors it.
  a: It melts at a pressure of about 130 atm.
  check: 'The border moves by about 1 °C for each 130 atm, so 130 atm brings it from 0 °C to −1 °C, where the ice is. Carbon dioxide does the opposite: its border leans right, so its liquid, a little warmer than the melting point, freezes when it is squeezed.'
- id: general-chemistry/gases-solids-and-solutions/phase-diagrams-solids-and-alloys/ladder/rung-3-a-pressure-that-does-not-move
  title: 'Rung 3: a pressure that does not move'
  q: 'A thought experiment, never one to try, because the gas rushes out hard, freezes skin and can smother: a steel cylinder at 25 °C holds liquid carbon dioxide with gas above it, and the pressure inside is 63.5 atm. Half of the carbon dioxide is let out into the open air. Some liquid is left, and the cylinder comes back to 25 °C. What is the pressure inside?'
  steps:
  - do: Liquid and gas are both present, so the cylinder sits on the liquid-gas border.
    because: Two phases last side by side only on a border.
  - do: At 25 °C that border lies at 63.5 atm, so the pressure is 63.5 atm again.
    because: Liquid evaporates to replace the gas that left.
  a: "63.5 atm"
  check: The amount of carbon dioxide does not appear on the map at all. That is why such cylinders are weighed to find out how much is left.
- id: general-chemistry/gases-solids-and-solutions/phase-diagrams-solids-and-alloys/ladder/rung-4-around-the-end-of-the-line
  title: 'Rung 4: around the end of the line'
  q: Carbon dioxide has its critical point at 304 K and 72.8 atm, and at 290 K its liquid-gas border lies at about 52 atm. It is held at 310 K and 90 atm. (a) What is it? (b) It is cooled to 290 K at 90 atm. Does it ever cross the liquid-gas border?
  steps:
  - do: "310 K is above 304 K and 90 atm is above 72.8 atm."
    because: Both are past the critical point.
  - do: At 90 atm the level line passes above the end of the liquid-gas border.
    because: The border stops at 72.8 atm.
  - do: At 290 K the border is at about 52 atm, and 90 atm is above that, so the end state is liquid.
    because: It became a liquid without passing a border.
  a: |-
    (a) A supercritical fluid
    (b) No. It ends as a liquid, and no surface ever forms on the way.
  check: 'On the picture, 310 K and 90 atm lies to the right of the critical point and above it, since 310 is more than 304 and 90 is more than 72.8. The level line at 90 atm runs above the whole liquid-gas border, whose top is at 72.8 atm, and it ends at 290 K far above the border''s 52 atm, in the liquid. Another road does cross: let the pressure fall to 40 atm first, then cool past 290 K, down to 270 K. Now the border is crossed at 279 K, and liquid gathers with a surface you could see.'
```

## Flash cards

```quarry-flash
- id: general-chemistry/gases-solids-and-solutions/phase-diagrams-solids-and-alloys/flash/what-meets-at-the-triple-point
  q: What meets at the triple point of a phase diagram?
  a: The three borders. Solid, liquid and gas last together there.
- id: general-chemistry/gases-solids-and-solutions/phase-diagrams-solids-and-alloys/flash/why-does-dry-ice-leave-no
  q: Why does dry ice leave no puddle at 1 atm?
  a: "1 atm is below the pressure of carbon dioxide's triple point, 5.1 atm, so no liquid can last."
- id: general-chemistry/gases-solids-and-solutions/phase-diagrams-solids-and-alloys/flash/which-kind-of-solid-conducts-only
  q: Which kind of solid conducts only when melted or dissolved?
  a: An ionic solid.
- id: general-chemistry/gases-solids-and-solutions/phase-diagrams-solids-and-alloys/flash/what-makes-an-alloy-interstitial
  q: What makes an alloy interstitial?
  a: The added atoms are small enough to sit in the gaps between the host metal's atoms.
- id: general-chemistry/gases-solids-and-solutions/phase-diagrams-solids-and-alloys/flash/supercritical-fluid
  q: supercritical fluid
  a: Above both the critical temperature and the critical pressure the substance is a supercritical fluid.
```
