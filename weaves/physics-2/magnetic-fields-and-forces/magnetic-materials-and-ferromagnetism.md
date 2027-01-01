---
id: d7e12da6-826c-5e7b-8e09-268f5dbaa243
slug: magnetic-materials-and-ferromagnetism
title: Iron and other magnetic materials
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/magnetic-fields-and-forces/magnetic-materials-and-ferromagnetism
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Iron and other magnetic materials

## In plain words

Slide an iron rod into a coil, and the field can become hundreds of times as strong with the same current. Each iron atom is a tiny magnet, and neighbors hold each other in line. So iron is made of small patches, and in each patch, a **domain**, all the atoms point the same way. In ordinary iron the domains point in many directions, and their fields cancel. Think of a crowd in which every group of friends looks somewhere else. A coil's field is like a singer who walks on stage: soon most of the crowd faces one way. A material that does this is **ferromagnetic**. Iron, nickel and cobalt are. When the current stops, part of the order may stay, and then you hold a **permanent magnet**.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 3
    - 2
    - 3
    - "1"
  - - 2
    - 1
    - 0
    - 1
    - "2"
  - - 5
    - 3
    - 7
    - 3
    - "1"
  - - 5
    - 1
    - 7
    - 1
    - "2"
  guides:
  - - 3.5
    - 0
    - 3.5
    - 4
  angle: []
caption: Two domains of a piece of iron. Left of the dashed line they point opposite ways, and their fields cancel. Right of it, a coil's field that points to the right has lined them up, and their fields add.
```

![1 from (0, 3) to (2, 3). 2 from (2, 1) to (0, 1). 1 from (5, 3) to (7, 3). 2 from (5, 1) to (7, 1). Dashed guides: (3.5, 0) to (3.5, 4).](./assets/diagrams/magnetic-materials-and-ferromagnetism-picture-1.svg)

## Why it works

An iron atom acts like a small current loop with a magnetic moment. The magnetic pull between two atoms is far too weak to hold them in line against the jiggling of heat. A much stronger effect of quantum physics does that. If a whole block were lined up one way, it would have a strong field around it, and making that field costs energy. So the block splits into domains that cancel. A coil's field favors the domains that point along it, and they grow at the cost of the others. Lined-up atoms work like the turns of a second coil with a huge current.

## The rule

The **relative permeability** μ_{r} of a material says how many times as strong the field becomes when the material fills a toroid, or a coil so long and thin that its ends do not matter. Then B = μ_{r}μ_{0}nI. At open ends a core weakens its own field, so a short iron rod in a coil gains much less. For iron, μ_{r} is not a fixed number. It depends on the kind of iron, on the field and on what was done to the iron before. It falls as the iron saturates. The iron's own part of the field stops at about 2.2 T. Above the **Curie temperature** a material is not ferromagnetic. For iron that is 1,043 K, about 770 °C.

## How to do it

1. Work out the field of the coil alone: μ_{0}nI, or [[μ_{0}NI|2πr]] in a toroid.
2. Multiply it by μ_{r} for the material that fills the coil.
3. For iron, take the coil's own field away from the result. What is left is the iron's part, and about 2.2 T is the most it can be. If it comes out larger, the μ_{r} you used does not hold at this field. The true field is then at most about 2.2 T plus the coil's own.
4. If the iron is well above its Curie temperature, take μ_{r} as about 1.

## Table

```quarry-table
head:
- Material
- Relative permeability μ_{r}
rows:
- - water, copper
  - "0.99999"
- - aluminum
  - "1.00002"
- - hardened carbon steel
  - up to about 100
- - nickel
  - up to about 600
- - iron, 99.8% pure
  - about 150 in a weak field, up to about 5,000
```

## Worked example

```quarry-example
id: physics-2/magnetic-fields-and-forces/magnetic-materials-and-ferromagnetism/example
title: A coil with and without iron
q: A coil of 500 turns is wound evenly around a thin hollow ring. The way around the ring is 25 cm, and the wire carries 0.40 A. How strong is the field in the ring while it is empty? How strong is it when the ring is filled with iron whose relative permeability is 600 at this field?
steps:
- do: n = [[500|0.25]] = 2,000 turns on each meter.
  because: The coil's own field needs the turns on a meter. In a thin ring that is N over the way around, 2πr.
- do: 'Empty: B = (4π × 10^{−7})(2,000)(0.40) ≈ 1.0 × 10^{−3} T.'
  because: Air changes the field by less than one part in a million.
- do: 'With the core: B = 600 × 1.0 × 10^{−3} ≈ 0.60 T.'
  because: The core multiplies the field by μ_{r}.
- do: "0.60 T is below 2.2 T, so the answer can stand."
  because: Iron can give a field of that size.
a: |-
  about 1.0 mT empty
  about 0.60 T with the core
check: 'Empty: 2,000 turns on a meter with 0.40 A count like 800 turns on a meter with 1 A, and 0.80 × 1.26 mT ≈ 1.0 mT. Without iron, 0.60 T would take 600 times the current: 240 A, and (4π × 10^{−7})(2,000)(240) ≈ 0.60 T.'
```

## The trap

Treating μ_{r} as a fixed number and multiplying on without a limit. An answer of 5 T or 10 T for an iron core with a small coil is a sign that μ_{r} was used where it does not hold. Take the coil's own field away, and compare what is left with 2.2 T before you trust such an answer.

## Other ways to see it

```quarry-ways
- label: As a curve that bends over
  text: Turn up the coil's current from zero. At first the iron answers with a large, growing field of its own. Then more and more of its atoms are in line. Once all of them are, the iron has given everything it has. This is called **saturation**. From there on, only the coil's own small field adds to the total.
  visual:
    kind: vega_lite
    params:
      spec:
        title: A simplified iron core
        data:
          values:
          - own: 0
            B: 0
          - own: 1
            B: 0.8
          - own: 2
            B: 1.6
          - own: 2.75
            B: 2.2
          - own: 5
            B: 2.20225
          - own: 8
            B: 2.20525
        mark: line
        encoding:
          x:
            field: own
            type: quantitative
            title: Field of the coil alone (mT)
          "y":
            field: B
            type: quantitative
            title: Field with the core (T)
    caption: 'A drawing board version of iron: 800 times the coil''s field up to 2.2 T. From there on only the coil''s own field is added. Real iron bends over gradually.'
- label: Three answers to a magnet
  text: Hold a magnet from the fridge to different things. A few are pulled hard. Most of the others react so weakly that you notice nothing without a very strong magnet. In everyday words we say that they are not magnetic.
  visual:
    kind: value_rows
    params:
      headings:
      - Kind
      - The magnet
      - Examples
      rows:
      - - ferromagnetic
        - pulls hard
        - iron, nickel
      - - paramagnetic
        - pulls a little
        - aluminum
      - - diamagnetic
        - pushes a little
        - copper, water
      focus:
      - 1
    caption: Three common kinds of materials. Of these, only the first has domains. The examples of the other two change a field by only one or two parts in 100,000.
```

## Common mistakes

```quarry-counter
- wrong: A magnet picks up anything made of metal.
  why: Aluminum and copper are metals, but they have no domains. A magnet pulls or pushes them so weakly that you do not feel it.
  right: 'It picks up ferromagnetic materials: iron, most steels, nickel and cobalt.'
- wrong: An iron magnet keeps its strength until it melts.
  why: Iron melts at 1,538 °C. The jiggling of heat breaks the order in the domains long before that, at about 770 °C.
  right: It is not a magnet above its Curie temperature. When it cools with no magnetic field around it, domains form again, but they point in many directions.
```

## Tips

- Soft iron lets go of its order at a small push the other way, so it suits magnets that must switch on and off. Hardened steel holds on to it.
- In an iron core almost the whole field belongs to the iron. The coil only gives the order.
- Handle strong magnets with care. Two of them can snap together and crush a finger, swallowed ones can kill, and they can disturb a pacemaker.

## Reminders

```quarry-remind
- skill: Ampere's law and solenoids
  text: An empty long coil has B = μ_{0}nI. With 1,000 turns on a meter and 1 A that is about 1.3 mT.
- skill: Torque on a current loop
  text: A loop of area A with the current I has the magnetic moment IA. In a field it turns until its moment points along the field.
```

## Practice ladder

```quarry-ladder
- id: physics-2/magnetic-fields-and-forces/magnetic-materials-and-ferromagnetism/ladder/rung-1-read-off-the-permeability
  title: 'Rung 1: read off the permeability'
  q: A toroid gives 1.5 mT when it is empty. With one alloy that fills it, the same current gives 0.66 T. What is μ_{r} of the alloy at this field? Does it behave like iron or like aluminum?
  steps:
  - do: μ_{r} = [[0.66|1.5 × 10^{−3}]] = 440.
    because: μ_{r} is the field with the material divided by the field without it.
  - do: The alloy behaves like iron.
    because: The table gives hundreds or thousands for iron and nickel, and almost exactly 1 for aluminum and copper.
  a: "440, and like iron"
  check: "440 × 1.5 mT = 660 mT = 0.66 T. Aluminum, with 1.00002, would add only 0.00003 mT to the 1.5 mT."
- id: physics-2/magnetic-fields-and-forces/magnetic-materials-and-ferromagnetism/ladder/rung-2-the-same-field-for-less
  title: 'Rung 2: the same field for less'
  q: An empty toroid needs 5.0 A for the field you want. A core that fills it has μ_{r} = 250 at that field. Which current does the coil need with the core? How does the heat that its wire gives off each second change?
  steps:
  - do: I = [[5.0|250]] = 0.020 A.
    because: The core multiplies the field by 250, so the coil has to make only one part in 250 of it.
  - do: The heat each second falls to [[1|250²]] = [[1|62,500]] of what it was.
    because: The power turned into heat is I²R, and the resistance of the wire is the same.
  a: "0.020 A\n62,500 times less heat each second"
  check: 'Forward: 0.020 A gives [[1|250]] of the empty coil''s field, and the core brings it back up, 250 times. For the heat, (0.020 ÷ 5.0)² = 0.000016, and 1 ÷ 62,500 is the same.'
- id: physics-2/magnetic-fields-and-forces/magnetic-materials-and-ferromagnetism/ladder/rung-3-too-good-to-be-true
  title: 'Rung 3: too good to be true'
  q: You measure μ_{r} = 900 for an iron core in a weak field. Then you raise the current until the coil's own field is 12 mT, and you expect 900 × 12 mT = 10.8 T. What is wrong with that, and what is the most you can get?
  steps:
  - do: "10.8 T is far more than iron can give, so μ_{r} = 900 cannot hold at this current."
    because: The iron's part of the field ends at about 2.2 T, when all of its atoms are in line.
  - do: At most B ≈ 2.2 + 0.012 ≈ 2.2 T.
    because: The coil's own 12 mT adds to what the iron can give.
  a: μ_{r} = 900 was measured in a weak field and does not hold here. You get about 2.2 T at most.
  check: Even at that limit the core multiplies the field by only 2.2 ÷ 0.012 ≈ 180, much less than 900.
- id: physics-2/magnetic-fields-and-forces/magnetic-materials-and-ferromagnetism/ladder/rung-4-a-rod-that-remembers
  title: 'Rung 4: a rod that remembers'
  q: A long steel rod sits in a coil. At 1.2 A the field in the rod is 0.80 T. When the current is switched off, 0.35 T is left. Only when 0.50 A runs the other way is the field zero. Which part of the field stayed? Can one formula B = μ_{r}μ_{0}nI with a fixed μ_{r} describe this rod?
  steps:
  - do: '[[0.35|0.80]] ≈ 0.44, so about 44% stayed.'
    because: Some domains keep their new direction when the current stops.
  - do: No. At I = 0 the formula gives zero, but the rod has 0.35 T.
    because: The field of the rod depends on what was done to it before, not on the present current alone.
  a: |-
    about 44%
    No fixed μ_{r} can describe it.
  check: "44% of 0.80 T is 0.35 T. A second place where the formula fails: at 0.50 A the other way it gives a field that is not zero, but the measured field is zero."
- id: physics-2/magnetic-fields-and-forces/magnetic-materials-and-ferromagnetism/ladder/rung-5-where-the-limit-comes-from
  title: 'Rung 5: where the limit comes from'
  q: Each atom of lined-up iron adds a magnetic moment of 2.05 × 10^{−23} A·m². A cubic meter of iron holds 8.5 × 10^{28} atoms. Compare a long, thin rod, lined up along its length, with a long coil, and find the field that the rod's atoms make inside it.
  steps:
  - do: One cubic meter of iron has the moment (8.5 × 10^{28})(2.05 × 10^{−23}) ≈ 1.74 × 10^{6} A·m². For each cubic meter that is 1.74 × 10^{6} A/m.
    because: Lined-up moments add like plain numbers. Divided by the volume in cubic meters, A·m² becomes A/m.
  - do: A long coil has the moment nLIA in the volume LA, which is nI for each cubic meter.
    because: It has nL turns, and each has the moment IA.
  - do: So the rod acts like a coil with nI = 1.74 × 10^{6} A/m, and B = μ_{0} × 1.74 × 10^{6} ≈ 2.2 T.
    because: In a rod much longer than it is wide, lined-up atoms act like a current around its surface, as the turns of a coil do. So the same moment in each cubic meter makes the same field, B = μ_{0}nI.
  a: about 2.2 T
  check: A real coil with 1,000 turns on a meter would need about 1,740 A for this, and 4π × 10^{−7} × 1,000 × 1,740 ≈ 2.19 T.
```

## Flash cards

```quarry-flash
- id: physics-2/magnetic-fields-and-forces/magnetic-materials-and-ferromagnetism/flash/what-is-a-domain-in-a
  q: What is a domain in a piece of iron?
  a: A small patch in which all the atoms point the same way.
- id: physics-2/magnetic-fields-and-forces/magnetic-materials-and-ferromagnetism/flash/why-does-an-iron-nail-that
  q: Why does an iron nail that has never been near a magnet not act as one?
  a: Its domains point in many directions, so their fields cancel.
- id: physics-2/magnetic-fields-and-forces/magnetic-materials-and-ferromagnetism/flash/a-coil-gives-2-0-mt
  q: A toroid gives 2.0 mT when empty. What does it give when a core of μ_{r} = 300 fills it, and is that possible for iron?
  a: "0.60 T. It is possible, because it is below 2.2 T."
```
