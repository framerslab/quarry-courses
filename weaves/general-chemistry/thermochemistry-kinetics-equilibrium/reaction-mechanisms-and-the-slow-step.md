---
id: "84b3f051-aa4b-5ddd-8dd1-37b27f8e3523"
slug: reaction-mechanisms-and-the-slow-step
title: Reaction mechanisms and the slow step
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/thermochemistry-kinetics-equilibrium/reaction-mechanisms-and-the-slow-step
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: false
---

# Reaction mechanisms and the slow step

## In plain words

At a sandwich counter one person slices bread in seconds, and the next takes a minute to toast it. However fast the slicing goes, sandwiches come out at the toaster's pace. Many reactions work like that. The balanced equation shows only what goes in and what comes out. The molecules get there in **elementary steps**, each a single event: one molecule breaking up, or two of them colliding. The list of steps is the **mechanism**. When one step is far slower than the others it sets the pace, and it is called the **rate-determining step**. A substance that one step makes and a later step uses up is an **intermediate**. It never shows in the balanced equation.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - x: 0
        E: 0
      - x: 1
        E: 0
      - x: 1.5
        E: 13.2
      - x: 2
        E: 45
      - x: 2.5
        E: 76.8
      - x: 3
        E: 90
      - x: 3.5
        E: 84.1
      - x: 4
        E: 70
      - x: 4.5
        E: 55.9
      - x: 5
        E: 50
      - x: 5.5
        E: 53.8
      - x: 6
        E: 61.3
      - x: 6.5
        E: 65
      - x: 7
        E: 51.1
      - x: 7.5
        E: 17.5
      - x: 8
        E: -16.1
      - x: 8.5
        E: -30
      - x: 10
        E: -30
    layer:
    - mark: line
      encoding:
        x:
          field: x
          type: quantitative
          title: Progress of the reaction
        "y":
          field: E
          type: quantitative
          title: Energy, kJ/mol
          scale:
            domain:
            - -40
            - 108
    - data:
        values:
        - x: 3
          E: 91
          label: slow step
        - x: 7.1
          E: 68
          label: fast step
        - x: 5
          E: 30
          label: intermediate
      mark: text
      encoding:
        x:
          field: x
          type: quantitative
        "y":
          field: E
          type: quantitative
        text:
          field: label
caption: An example of a reaction in two steps, with other things about equal. The first barrier is 90 kJ/mol, so that step is slow. The intermediate sits in the dip between the two peaks. From there the second barrier is only 15 kJ/mol, so that step is fast.
```

![Energy, kJ/mol by Progress of the reaction. From 0 at 0 level to 0 at 1, up to 90 at 3, down to 50 at 5, up to 65 at 6.5, down to −30 at 8.5 and level to −30 at 10. Marked: slow step, fast step and intermediate.](./assets/diagrams/reaction-mechanisms-and-the-slow-step-picture-1.svg)

## Why it works

An elementary step really is the event its equation shows. If one A must hit one B, then doubling either doubles their meetings, so the rate is k[A][B]. For such a step the coefficients are always the orders. A balanced overall equation is a sum of several events, so its coefficients are no guide to the rate, even where they happen to match it. When the slow step comes first, whatever it makes is used up at once, so products appear only as fast as that step runs. Measured rates can prove a mechanism wrong. They cannot prove it right, because another set of steps may fit them too.

## The rule

A mechanism has two tests to pass. Its steps must add up to the balanced equation, and the rate law that its slow step leads to must match the measured one. For an elementary step, A → products has rate k[A], A + B → products has rate k[A][B], and 2 A → products has rate k[A]². An intermediate may not stay in the final rate law.

## How to do it

1. Add the steps and cancel what appears on both sides. Compare with the balanced equation.
2. Sort what canceled. Made first and used later: an intermediate. Used first and given back later: a catalyst.
3. Write the rate law of the slow step from its own coefficients.
4. If that rate law holds an intermediate, and a fast step that runs both ways makes it before the slow step, take that fast step as staying at equilibrium. Set its forward and reverse rates equal, solve for the intermediate, and put the result in.
5. Compare with the measured rate law.

## Worked example

```quarry-example
id: general-chemistry/thermochemistry-kinetics-equilibrium/reaction-mechanisms-and-the-slow-step/example
title: Does this mechanism fit?
q: |-
  At high enough pressure, experiments on 2 NO₂Cl(g) → 2 NO₂(g) + Cl₂(g) find a first-order rate law: rate = k[NO₂Cl]. Test this mechanism.
  Step 1, slow: NO₂Cl → NO₂ + Cl.
  Step 2, fast: NO₂Cl + Cl → NO₂ + Cl₂.
steps:
- do: 'Add the steps: 2 NO₂Cl + Cl → 2 NO₂ + Cl + Cl₂. Cancel Cl: 2 NO₂Cl → 2 NO₂ + Cl₂.'
  because: 'The first test: the sum is the balanced equation.'
- do: Cl atoms are an intermediate.
  because: Step 1 makes them and step 2 uses them up.
- do: The slow step gives rate = k[NO₂Cl].
  because: It is elementary, with one NO₂Cl on the left.
- do: That is the measured rate law.
  because: The second test.
a: It passes both tests, so it is a possible mechanism
check: Doubling [NO₂Cl] doubles k[NO₂Cl], which is what a first-order law measured by experiment means. A single collision of two NO₂Cl molecules would give rate = k[NO₂Cl]² and make the rate 4 times as large.
```

## The trap

Mixing up catalysts and intermediates. Both cancel when you add the steps, so look at which happens first: a catalyst is used first and made again, and an intermediate is made first and then used.

## Other ways to see it

```quarry-ways
- label: As a line at a counter
  text: Put a second slicer at the sandwich counter and nothing changes, because the toaster still sets the pace. Adding a substance that enters only after the slow step does as little. Its order is 0.
- label: By the order of appearance
  text: 'A wrench hangs on the wall before the job, comes down for the first step and is hung back after the last. That is a catalyst: there at the start and there at the end. A half-made part does not exist at the start, comes off the first bench and is used up at a later one. That is an intermediate. Read a mechanism from the top and ask of each substance that cancels which of the two it is.'
```

## Common mistakes

```quarry-counter
- wrong: rate = k₂[NOBr₂][NO] is a finished rate law for rung 4.
  why: NOBr₂ is an intermediate. Nobody puts it into the flask, so its concentration is not something you can choose.
  right: 'Replace it with the reactants it came from: rate = k[NO]²[Br₂].'
- wrong: A mechanism that gives the measured rate law is proved.
  why: Another set of steps can have the same slow-step rate law.
  right: It is a possible mechanism. Finding its intermediate in the mixture would support it further.
```

## Tips

- Order of a reactant that enters only after the slow step: 0.
- An elementary step with three molecules colliding at once is rare. A mechanism that needs one deserves a second look.

## Reminders

```quarry-remind
- skill: Rate laws
  text: rate = k[A]ᵐ[B]ⁿ, and for an overall reaction m and n come from experiment.
- skill: Adding equations
  text: As in Hess's law, whatever appears on both sides cancels.
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/thermochemistry-kinetics-equilibrium/reaction-mechanisms-and-the-slow-step/ladder/rung-1-add-and-sort
  title: 'Rung 1: add and sort'
  q: |-
    High in the atmosphere, chlorine atoms destroy ozone in two steps.
    Step 1: Cl + O₃ → ClO + O₂.
    Step 2: ClO + O → Cl + O₂.
    Write the overall reaction, and name the catalyst and the intermediate.
  steps:
  - do: 'Add: Cl + O₃ + ClO + O → ClO + O₂ + Cl + O₂. Cancel Cl and ClO: O₃ + O → 2 O₂.'
    because: Both stand on both sides.
  - do: Cl is the catalyst.
    because: Step 1 uses it and step 2 gives it back.
  - do: ClO is the intermediate.
    because: Step 1 makes it and step 2 uses it up.
  a: O₃ + O → 2 O₂, with Cl as the catalyst and ClO as the intermediate
  check: 'Oxygen atoms: 3 + 1 = 4 on the left and 2 · 2 = 4 on the right.'
- id: general-chemistry/thermochemistry-kinetics-equilibrium/reaction-mechanisms-and-the-slow-step/ladder/rung-2-which-reactant-does-not-count
  title: 'Rung 2: which reactant does not count'
  q: |-
    P + 2 Q → R goes in two steps.
    Step 1, slow: P + Q → X.
    Step 2, fast: X + Q → R.
    Predict the rate law.
  steps:
  - do: The slow step has one P and one Q on the left, so rate = k[P][Q].
    because: It is elementary, so its own coefficients are the orders.
  - do: The order in Q is 1, although the overall equation has 2 Q.
    because: The second Q joins after the slow step, so it does not affect the pace.
  a: rate = k[P][Q]
  check: Doubling [P] alone, or [Q] alone, doubles how often P meets Q, and k[P][Q] doubles as well. The steps add up to P + 2 Q → R once X cancels.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/reaction-mechanisms-and-the-slow-step/ladder/rung-3-a-catalyst-in-the-rate-law
  title: 'Rung 3: a catalyst in the rate law'
  q: |-
    Iodide ions speed up the breakdown of hydrogen peroxide.
    Step 1, slow: H₂O₂ + I⁻ → H₂O + IO⁻.
    Step 2, fast: H₂O₂ + IO⁻ → H₂O + O₂ + I⁻.
    Find the overall reaction and the rate law. What happens to the rate if [I⁻] is doubled?
  steps:
  - do: 'Add and cancel I⁻ and IO⁻: 2 H₂O₂ → 2 H₂O + O₂.'
    because: I⁻ is used and given back, and IO⁻ is made and used up.
  - do: rate = k[H₂O₂][I⁻].
    because: Both are on the left of the slow step.
  - do: Doubling [I⁻] doubles the rate.
    because: The order in I⁻ is 1.
  a: "2 H₂O₂ → 2 H₂O + O₂; rate = k[H₂O₂][I⁻]; the rate doubles"
  check: 'The sum has 4 H and 4 O on each side. In the rate law [I⁻] stands to the power 1, and 2¹ = 2. A catalyst may stand there: each I⁻ that step 1 uses comes back in step 2.'
- id: general-chemistry/thermochemistry-kinetics-equilibrium/reaction-mechanisms-and-the-slow-step/ladder/rung-4-a-fast-step-before-the-slow-one
  title: 'Rung 4: a fast step before the slow one'
  q: "2 NO(g) + Br₂(g) → 2 NOBr(g) may go this way.\nStep 1, fast in both directions: NO + Br₂ → NOBr₂, with rate constant k₁, and back again with rate constant k₋₁.\nStep 2, slow: NOBr₂ + NO → 2 NOBr, with rate constant k₂.\nFind the rate law in terms of NO and Br₂."
  steps:
  - do: 'Slow step: rate = k₂[NOBr₂][NO].'
    because: But NOBr₂ is an intermediate, so it has to be replaced.
  - do: 'Step 1 runs both ways at nearly equal rates: k₁[NO][Br₂] = k₋₁[NOBr₂].'
    because: Both directions are fast, and the slow step drains away very little NOBr₂.
  - do: '[NOBr₂] = [[k₁|k₋₁]][NO][Br₂].'
    because: Divide both sides by k₋₁.
  - do: rate = [[k₂k₁|k₋₁]][NO]²[Br₂] = k[NO]²[Br₂].
    because: Put the result into the slow step. NO now appears twice, and the three constants make one constant.
  a: rate = k[NO]²[Br₂], with k = [[k₂k₁|k₋₁]]
  check: 'Put the result back into step 1: k₋₁ · [[k₁|k₋₁]][NO][Br₂] = k₁[NO][Br₂], so its two rates are equal. Step 2 then runs at k₂ · [[k₁|k₋₁]][NO][Br₂] · [NO], which is the answer. The steps add up to 2 NO + Br₂ → 2 NOBr.'
```

## Flash cards

```quarry-flash
- id: general-chemistry/thermochemistry-kinetics-equilibrium/reaction-mechanisms-and-the-slow-step/flash/when-are-coefficients-the-orders-of
  q: When can you safely read the orders of a rate law from the coefficients?
  a: When the equation is a single elementary step.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/reaction-mechanisms-and-the-slow-step/flash/step-1-makes-x-and-step
  q: Step 1 makes X and step 2 uses it up. What is X?
  a: An intermediate.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/reaction-mechanisms-and-the-slow-step/flash/what-two-tests-must-a-mechanism
  q: What two tests must a mechanism pass?
  a: Its steps add up to the balanced equation, and its slow step gives the measured rate law.
```
