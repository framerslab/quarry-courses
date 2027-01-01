---
id: f0cf9cdb-ca57-5e2f-b615-c315b9431d60
slug: charge-conductors-and-insulators
title: Electric charge, conductors and insulators
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: physics-2/electrostatics-and-electric-fields/charge-conductors-and-insulators
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Electric charge, conductors and insulators

## In plain words

Rub a balloon on a wool sweater and the two cling together. Rub two balloons the same way, hang them side by side, and they push apart. The cause is **electric charge**, a property of matter that comes in two kinds, positive and negative. Like kinds push apart and unlike kinds pull together. An ordinary atom holds both in equal amounts: positive protons at its center and negative electrons around them. Rubbing moves some electrons from the wool to the balloon, so the balloon ends up negative and the wool positive by the same amount. No charge was made or lost. A **conductor**, such as copper, lets charge travel: some electrons move freely through the whole piece. In an **insulator**, such as rubber, electrons stay close to where they are.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - Charge (nC)
  - Before
  - After
  rows:
  - - Balloon
    - "0"
    - −3
  - - Sweater
    - "0"
    - "+3"
  - - Total
    - "0"
    - "0"
  focus:
  - 3
caption: Rubbing moves charge from one object to the other. The total stays at zero. The unit nC, the nanocoulomb, is 10^{−9} C.
```

![Values compared in marked rows](./assets/diagrams/charge-conductors-and-insulators-picture-1.svg)

## Why it works

Protons sit deep in the atom's center and stay there. The outer electrons are held more loosely, so in a metal, and in most rubbing, it is electrons that travel. Every electron carries the same charge, −e, so an object's extra charge is always a whole number of electrons too many or too few. In a metal, the outermost electrons belong to the whole piece and not to one atom. That is why charge put on a metal spreads out, and charge put on rubber stays in place.

## The rule

The net charge of an object is q = Ne. Here N is the number of protons minus the number of electrons, and e = 1.60 × 10^{−19} C is the elementary charge. C stands for the coulomb, the unit of charge. Charge is conserved: charges add with their signs, and the total for a group of objects changes only if charge enters or leaves the group.

## How to do it

1. List the objects that can trade charge, and write each charge with its sign.
2. To turn a charge into a number of electrons, write its size in coulombs and divide by e.
3. Read the sign: extra electrons make an object negative, missing electrons make it positive.
4. When electrons move, what one object gains the other loses.
5. Check that the total after the move equals the total before it.

## Table

```quarry-table
head:
- Way to charge something
- What you do
- What it leaves
rows:
- - Rubbing
  - Rub two different neutral insulators together
  - Opposite charges of equal size
- - Contact
  - Touch a charged metal object to a neutral metal one
  - Charge of the same sign on both
- - Induction
  - Hold a charged object near a metal one, connect the metal to the ground with a wire, take the wire away, then take the charged object away
  - Charge of the opposite sign on the metal
```

## Worked example

```quarry-example
id: physics-2/electrostatics-and-electric-fields/charge-conductors-and-insulators/example
title: A rubbed ruler
q: A neutral plastic ruler is rubbed with a neutral cloth. Afterward the ruler carries −7.2 nC. How many electrons moved, which way did they go, and what charge does the cloth carry?
steps:
- do: The ruler is negative, so it gained electrons. They came from the cloth.
  because: Extra electrons make an object negative, and the cloth is the only other object.
- do: The number of electrons that moved is [[7.2 × 10^{−9} C|1.60 × 10^{−19} C]] = 4.5 × 10^{10}.
  because: "7.2 nC is 7.2 × 10^{−9} C, and the charge of each electron has the size 1.60 × 10^{−19} C, so dividing counts them."
- do: The cloth carries +7.2 nC.
  because: The two objects had a total charge of 0 before, so they have a total of 0 after.
a: "4.5 × 10^{10} electrons moved from the cloth to the ruler. The cloth carries +7.2 nC."
check: (4.5 × 10^{10})(1.60 × 10^{−19} C) = 7.2 × 10^{−9} C, and −7.2 nC + 7.2 nC = 0.
```

## The trap

Thinking that a positive object gained protons. In metal, plastic and cloth the protons stay in their atoms. An object becomes positive by losing electrons.

## Other ways to see it

```quarry-ways
- label: As a ledger
  text: Treat charge like money that passes between two people. One pays 3 and the other receives 3. Both balances change, by opposite amounts, and the sum of the two does not.
- label: Why a neutral scrap is pulled too
  text: Bring a negative comb near a scrap of paper. The electrons in the paper shift a tiny bit away from the comb, so the near side is left slightly positive and the far side slightly negative. Charges act more strongly at short range, so the pull on the near side beats the push on the far side. The scrap is pulled, although its total charge is zero. This shift of charge inside an object is called **polarization**.
  visual:
    kind: value_rows
    params:
      headings:
      - Place
      - Charge
      rows:
      - - Comb
        - negative
      - - Paper near side
        - slightly +
      - - Paper far side
        - slightly −
      focus:
      - 2
    caption: The side of the paper near a negative comb is left slightly positive, so the comb pulls it.
```

## Common mistakes

```quarry-counter
- wrong: A neutral object has no charge in it.
  why: It is full of charge. It holds as many electrons as protons, so the two kinds add to zero.
  right: Neutral means that the net charge is zero.
- wrong: Only a metal can be charged.
  why: A balloon is an insulator, and it holds extra charge well because the charge cannot travel away.
  right: Both can be charged. On a conductor the extra charge spreads out; on an insulator it stays where it was put.
```

## Tips

- Negative: extra electrons. Positive: missing electrons.
- A full coulomb is a huge amount of static charge. Expect nanocoulombs or microcoulombs in problems about rubbed objects.
- With some materials, rubbing also carries small charged bits of the material across. The totals balance in the same way.

## Reminders

```quarry-remind
- skill: Metric prefixes for charge
  text: "1 nC = 10^{−9} C and 1 µC = 10^{−6} C."
```

## Practice ladder

```quarry-ladder
- id: physics-2/electrostatics-and-electric-fields/charge-conductors-and-insulators/ladder/rung-1-count-and-sign
  title: 'Rung 1: count and sign'
  q: A sheet of paper loses 3.0 × 10^{8} electrons to a plastic folder. Both were neutral. What charge does each have now?
  steps:
  - do: The charge that moved has the size (3.0 × 10^{8})(1.60 × 10^{−19} C) = 4.8 × 10^{−11} C.
    because: Each electron carries the size e.
  - do: The paper has +4.8 × 10^{−11} C and the folder has −4.8 × 10^{−11} C.
    because: The paper is missing electrons, and the folder has the same number extra.
  a: |-
    Paper: +4.8 × 10^{−11} C, which is +48 pC.
    Folder: −48 pC.
  check: (4.8 × 10^{−11} C) ÷ (1.60 × 10^{−19} C) = 3.0 × 10^{8} electrons, and the two charges add to 0, the total before the move.
- id: physics-2/electrostatics-and-electric-fields/charge-conductors-and-insulators/ladder/rung-2-a-charge-that-cannot-be
  title: 'Rung 2: a charge that cannot be'
  q: Two students report the net charge of a droplet of mist. One says 8.0 × 10^{−19} C, the other 6.0 × 10^{−19} C. Which value is impossible?
  steps:
  - do: '[[8.0 × 10^{−19}|1.60 × 10^{−19}]] = 5.'
    because: Divide by e to see how many elementary charges the value holds.
  - do: '[[6.0 × 10^{−19}|1.60 × 10^{−19}]] = 3.75.'
    because: A droplet cannot be short of three quarters of an electron, so this value fails.
  a: "6.0 × 10^{−19} C is impossible. 8.0 × 10^{−19} C means that five electrons are missing."
  check: The possible sizes near it are 3e = 4.8 × 10^{−19} C and 4e = 6.4 × 10^{−19} C, and 6.0 × 10^{−19} C lies between them.
- id: physics-2/electrostatics-and-electric-fields/charge-conductors-and-insulators/ladder/rung-3-two-metal-balls-touch
  title: 'Rung 3: two metal balls touch'
  q: Two identical metal balls on plastic handles, far from everything else, carry +9.0 nC and −4.0 nC. They touch and are pulled apart. What charge does each have now, and how many electrons moved?
  steps:
  - do: The total is 9.0 − 4.0 = +5.0 nC.
    because: Charge is conserved, and the plastic handles let none escape.
  - do: Each ball ends with +2.5 nC.
    because: Charge moves freely in metal. The balls are identical and nothing else is near, so neither can end with more than the other.
  - do: The first ball went from +9.0 nC to +2.5 nC, a change of −6.5 nC, so it took in [[6.5 × 10^{−9}|1.60 × 10^{−19}]] = 4.1 × 10^{10} electrons.
    because: A change toward negative means electrons came in.
  a: "+2.5 nC on each. About 4.1 × 10^{10} electrons moved from the second ball to the first."
  check: (4.06 × 10^{10})(1.60 × 10^{−19} C) = 6.5 × 10^{−9} C. The second ball changed from −4.0 nC to +2.5 nC, which is +6.5 nC, so it lost as many electrons as the first one gained.
- id: physics-2/electrostatics-and-electric-fields/charge-conductors-and-insulators/ladder/rung-4-charging-without-touching
  title: 'Rung 4: charging without touching'
  q: A neutral metal ball stands on a glass post. A negative rod is held near it, without touching. The ball is connected to the ground by a wire, and 2.0 × 10^{10} electrons leave it. The wire is taken away, and then the rod. What charge is left on the ball? What would be left if the rod went away first, with the wire in place? The ground here is the Earth itself, so large that it can take in or give out electrons without changing.
  steps:
  - do: The rod pushes electrons in the ball away, and the wire gives them a path into the ground.
    because: Both the rod and the electrons are negative, and electrons move freely in metal.
  - do: 'With the wire gone, the ball is short of 2.0 × 10^{10} electrons: q = +(2.0 × 10^{10})(1.60 × 10^{−19} C) = +3.2 nC.'
    because: The path back is cut before the rod leaves, and glass is an insulator.
  - do: If the rod goes first, the ball ends neutral.
    because: Nothing holds the electrons off any more, and the wire lets them return until the ball has none missing.
  a: "+3.2 nC. With the rod taken away first, 0."
  check: '(3.2 × 10^{−9} C) ÷ (1.60 × 10^{−19} C) = 2.0 × 10^{10} electrons. The sign is opposite to the rod''s, as the table says for induction. With the wire still there and no rod near, nothing keeps electrons off the ball, so it ends as it began: neutral.'
```

## Flash cards

```quarry-flash
- id: physics-2/electrostatics-and-electric-fields/charge-conductors-and-insulators/flash/can-an-object-have-a-net
  q: Can an object have a net charge of 2.4 × 10^{−19} C?
  a: No. That is 1.5 times e, and a net charge is a whole number times e.
- id: physics-2/electrostatics-and-electric-fields/charge-conductors-and-insulators/flash/two-identical-metal-balls-carry-6
  q: Two identical metal balls, far from everything else, carry +6 nC and −2 nC. They touch. What does each carry now?
  a: "+2 nC, half of the total of +4 nC."
- id: physics-2/electrostatics-and-electric-fields/charge-conductors-and-insulators/flash/what-lets-charge-spread-over-a
  q: What lets charge spread over a metal but not over rubber?
  a: A metal has electrons that can travel through the whole piece. In rubber they stay close to where they were put.
```
