---
id: e5ea3c4b-4603-5186-9b1e-1d20d4a8a7c7
slug: chemical-equilibrium-ice-and-shifts
title: Equilibrium, ICE tables, Le Chatelier
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/thermochemistry-kinetics-equilibrium/chemical-equilibrium-ice-and-shifts
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Equilibrium, ICE tables, Le Chatelier

## In plain words

You know what goes into a flask, and you know K. What will the flask hold once it settles? An **ICE table** finds out. Its three rows are the initial amounts, the change, and the equilibrium amounts. One unknown, x, is enough, because the balanced equation ties all the changes together. A settled mixture can also be disturbed. Think of the two islands again. Land a crowd of visitors on one of them, and for a while more people leave it than arrive, until the crossings even out. Part of the crowd has moved over, but not all of it. **Le Chatelier's principle** says the same of a reaction: disturb it, and it shifts in the direction that undoes part of the change.

## Picture

```quarry-visual
kind: value_rows
params:
  headings:
  - In M
  - CO, H₂O
  - CO₂, H₂
  rows:
  - - I
    - "0.400"
    - "0"
  - - C
    - −x
    - +x
  - - E
    - "0.100"
    - "0.300"
  focus:
  - 3
caption: 'The ICE table for CO + H₂O ⇌ CO₂ + H₂ with K = 9.0, in M. Rows: initial, change, equilibrium. CO and H₂O each start at 0.400 and end at 0.100. CO₂ and H₂ each start at 0 and end at 0.300. So x = 0.300.'
```

![Values compared in marked rows](./assets/diagrams/chemical-equilibrium-ice-and-shifts-picture-1.svg)

## Why it works

At equilibrium the forward and reverse rates are equal, so Q = K. Add a gas or a dissolved reactant, with the volume and the other amounts left as they were, and, as a rule, the forward rate jumps. In numbers, Q falls below K, and the reaction runs forward until the two agree again. Squeezing gases into less space raises every concentration, and Q changes most through the side with more moles of gas. In both cases K stays where it was. Heating is different because it moves K. In the usual case both rate constants grow, and the one with the higher barrier grows more. The higher barrier belongs to the direction that takes heat in, so heating favors that direction.

## The rule

In the change row, at fixed volume, each entry is x times the substance's coefficient, with a minus sign on the side that is used up and a plus sign on the side that forms. A change of concentration, pressure or volume can move Q, and the reaction shifts until Q = K again. A change of temperature moves K: treat heat as a product when ΔH < 0 and as a reactant when ΔH > 0, and the reaction shifts away from added heat. That is exact for K_{p}. For K_{c} it holds when ΔH is larger in size than ΔnRT, which is a few kJ for each mole of gas gained or lost.

## How to do it

1. Write the balanced equation. If both sides are present at the start, compare Q with K to see which side forms.
2. Fill the rows: I from the problem, C from the coefficients, and E as I plus C.
3. Put row E into the expression for K and solve for x. If both sides are perfect squares or perfect cubes, take the root. If you get a quadratic, use the quadratic formula. Other equations with higher powers of x usually need the shortcut or a computer.
4. Shortcut: when K is very small, treat c − x as c, where c is the starting concentration. Then check that what you left out, x or perhaps 2x, is less than 5% of c. If it is not, go back to the full equation.
5. Throw out any x that makes a concentration negative. Put the results back into K as a check.
6. For a disturbance, ask what it does to Q, or to K if the temperature changed, and name the direction that brings them together.

## Table

```quarry-table
head:
- Disturbance
- Shift
- K
rows:
- - At fixed volume, add a gas or dissolved reactant, or take away such a product
  - To the right
  - Same
- - At fixed volume, add a gas or dissolved product, or take away such a reactant
  - To the left
  - Same
- - Make the volume smaller at one temperature
  - To the side with fewer moles of gas
  - Same
- - Heat it at constant pressure, ΔH > 0
  - To the right
  - K_{p} larger
- - Heat it at constant pressure, ΔH < 0
  - To the left
  - K_{p} smaller
- - Add a catalyst, or an inert gas at fixed volume
  - None
  - Same
```

## Worked example

```quarry-example
id: general-chemistry/thermochemistry-kinetics-equilibrium/chemical-equilibrium-ice-and-shifts/example
title: From the start to equilibrium
q: CO(g) + H₂O(g) ⇌ CO₂(g) + H₂(g) has K_{c} = 9.0 at a certain temperature. A flask starts with 0.400 M CO and 0.400 M H₂O and no products. Treat the gases as ideal. Find all four concentrations at equilibrium.
steps:
- do: 'Row I: 0.400, 0.400, 0, 0. Row C: −x, −x, +x, +x. Row E: 0.400 − x, 0.400 − x, x, x.'
  because: There is no product yet, so products must form. Every coefficient is 1.
- do: '[[x²|(0.400 − x)²]] = 9.0, so [[x|0.400 − x]] = 3.0.'
  because: Both sides are squares. Take the positive root, because concentrations are positive.
- do: x = 1.20 − 3.0x, so 4.0x = 1.20 and x = 0.300.
  because: Multiply both sides by 0.400 − x, then collect the x terms.
- do: '[CO] = [H₂O] = 0.400 − 0.300 = 0.100 M, and [CO₂] = [H₂] = 0.300 M.'
  because: Put x into row E.
a: |-
  CO and H₂O: 0.100 M each
  CO₂ and H₂: 0.300 M each
check: '[[0.300 · 0.300|0.100 · 0.100]] = [[0.0900|0.0100]] = 9.0.'
```

## The trap

Leaving the coefficient out of the change row. In 2 HI ⇌ H₂ + I₂, HI changes by −2x, not −x, and the whole of its row E entry is then squared.

## Other ways to see it

```quarry-ways
- label: As a budget
  text: Row I is what you have, row C is what you spend and earn, and row E is what is left. The coefficients are the prices. For 2 HI ⇌ H₂ + I₂ you pay 2x of HI to earn x of H₂ and x of I₂.
- label: With numbers after a disturbance
  text: Take the settled mixture in the picture and, at fixed volume, add CO until it stands at 0.200 M. Now Q = [[0.300 · 0.300|0.200 · 0.100]] = 4.5, below 9.0. The reaction moves to the right, uses up some of the added CO, and the net change stops when Q is 9.0 again.
```

## Common mistakes

```quarry-counter
- wrong: In CO + H₂O ⇌ CO₂ + H₂, adding CO raises K, because more product forms.
  why: More product forms until the fraction is back at the old K.
  right: At a fixed temperature K stays the same. Only the amounts change.
- wrong: After you add CO, the shift brings [CO] back to where it was.
  why: The shift undoes only part of the change.
  right: '[CO] ends between its old value and the value right after you added it.'
```

## Tips

- For a change of volume count only the gases. If both sides have the same number of moles of gas, nothing shifts.
- With a catalyst a mixture settles sooner, but at the same amounts.

## Reminders

```quarry-remind
- skill: Quadratic formula
  text: ax² + bx + c = 0 gives x = [[−b ± √{b² − 4ac}|2a]].
- skill: The reaction quotient
  text: 'Q < K: go right. Q > K: go left.'
- skill: The sign of ΔH
  text: ΔH < 0 gives heat out, and ΔH > 0 takes heat in.
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/thermochemistry-kinetics-equilibrium/chemical-equilibrium-ice-and-shifts/ladder/rung-1-find-k-from-one-measurement
  title: 'Rung 1: find K from one measurement'
  q: A flask starts with 0.50 M HI and nothing else. When 2 HI(g) ⇌ H₂(g) + I₂(g) has settled, it holds 0.055 M H₂. Find K_{c}.
  steps:
  - do: 'Row C: −2x, +x, +x. H₂ went from 0 to 0.055 M, so x = 0.055.'
    because: The coefficient of HI is 2, so it changes twice as much.
  - do: '[HI] = 0.50 − 2 · 0.055 = 0.39 M, and [I₂] = 0.055 M.'
    because: Row E is row I plus row C.
  - do: K_{c} = [[0.055 · 0.055|0.39²]] = [[0.003025|0.1521]] = 0.020.
    because: Products over reactants, with HI squared.
  a: K_{c} = 0.020
  check: '√{0.020 · 0.39²} ≈ 0.055 M, the H₂ that was measured. Iodine atoms: 0.50 M at the start, and 0.39 + 2 · 0.055 = 0.50 M at the end.'
- id: general-chemistry/thermochemistry-kinetics-equilibrium/chemical-equilibrium-ice-and-shifts/ladder/rung-2-a-very-small-k
  title: 'Rung 2: a very small K'
  q: A(g) ⇌ B(g) + C(g) has K_{c} = 4.0 × 10^{−6}. A flask starts with 0.250 M A. Find [B] at equilibrium.
  steps:
  - do: 'Row E: 0.250 − x, x, x. So [[x²|0.250 − x]] = 4.0 × 10^{−6}.'
    because: One A gives one B and one C.
  - do: 'Write 0.250 for 0.250 − x: x² = 1.0 × 10^{−6}, so x = 1.0 × 10^{−3}.'
    because: K is so small that very little A reacts.
  - do: '[[0.0010|0.250]] = 0.0040 = 0.40%, which is less than 5%.'
    because: The shortcut has to be checked.
  a: '[B] = 1.0 × 10^{−3} M'
  check: '[[(1.0 × 10^{−3})²|0.249]] ≈ 4.0 × 10^{−6}.'
- id: general-chemistry/thermochemistry-kinetics-equilibrium/chemical-equilibrium-ice-and-shifts/ladder/rung-3-the-quadratic-formula
  title: 'Rung 3: the quadratic formula'
  q: PCl₅(g) ⇌ PCl₃(g) + Cl₂(g) has K_{c} = 0.40 at a certain temperature. A flask starts with 0.30 M PCl₅. Find all three concentrations at equilibrium.
  steps:
  - do: '[[x²|0.30 − x]] = 0.40, so x² + 0.40x − 0.12 = 0.'
    because: K is not small, so the shortcut would fail. Multiply out and bring everything to one side.
  - do: x = [[−0.40 ± √{0.40² + 4 · 0.12}|2]] = [[−0.40 ± 0.80|2]].
    because: The quadratic formula with a = 1, b = 0.40, c = −0.12. Under the root is 0.16 + 0.48 = 0.64.
  - do: x = 0.20, because the other root, −0.60, would make [PCl₃] negative.
    because: A concentration cannot be below 0.
  - do: '[PCl₅] = 0.30 − 0.20 = 0.10 M, and [PCl₃] = [Cl₂] = 0.20 M.'
    because: Put x into row E.
  a: |-
    PCl₅: 0.10 M
    PCl₃ and Cl₂: 0.20 M each
  check: '[[0.20 · 0.20|0.10]] = 0.40.'
- id: general-chemistry/thermochemistry-kinetics-equilibrium/chemical-equilibrium-ice-and-shifts/ladder/rung-4-five-disturbances
  title: 'Rung 4: five disturbances'
  q: 'On paper only, because carbon monoxide is a deadly gas and a heated vessel can burst: C(s) + CO₂(g) ⇌ 2 CO(g), ΔH = +172.5 kJ, is at equilibrium with some carbon left. Which way does it shift when (a) some CO is pumped out, (b) the volume is halved, (c) it is heated, (d) more carbon is added, (e) argon is added at fixed volume? When does K change?'
  steps:
  - do: (a) To the right.
    because: '[CO] falls, so Q falls below K.'
  - do: (b) To the left.
    because: Both concentrations double, so Q = [[(2[CO])²|2[CO₂] ]] is twice K. The left has 1 mol of gas and the right has 2.
  - do: (c) To the right, and K grows.
    because: ΔH > 0, so heat acts as a reactant.
  - do: (d) No shift.
    because: A pure solid is not in Q.
  - do: (e) No shift.
    because: Argon takes no part, and the concentrations of CO and CO₂ stay the same.
  a: |-
    (a) right (b) left (c) right (d) none (e) none
    K changes only in (c)
  check: 'Each shift undoes part of the change: in (a) it puts some CO back, in (b) it leaves fewer moles of gas in the smaller space, in (c) it takes heat in. In (d) and (e) Q has not moved. Only (c) changes the temperature, so only (c) changes K.'
```

## Flash cards

```quarry-flash
- id: general-chemistry/thermochemistry-kinetics-equilibrium/chemical-equilibrium-ice-and-shifts/flash/what-is-the-only-change-that
  q: What is the only change that gives a reaction a new K?
  a: A change of temperature.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/chemical-equilibrium-ice-and-shifts/flash/n2-3-h2-2
  q: "2 SO₂ + O₂ ⇌ 2 SO₃. If O₂ changes by −x, how does SO₃ change?"
  a: By +2x.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/chemical-equilibrium-ice-and-shifts/flash/a-gas-reaction-is-squeezed-into
  q: A gas reaction is squeezed into less space at one temperature. Which side gains?
  a: The side with fewer moles of gas. If they are equal, neither.
```
