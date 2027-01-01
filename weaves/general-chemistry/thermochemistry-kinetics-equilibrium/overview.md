---
id: "51a0668a-d556-53c9-964d-928174c264d9"
slug: overview
title: Thermochemistry, kinetics, equilibrium
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/thermochemistry-kinetics-equilibrium
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - heat-and-specific-heat
  - calorimetry-and-heating-curves
  - enthalpy-hess-law-and-bond-energies
  - standard-enthalpies-of-formation
  - rate-laws-arrhenius-and-catalysis
  - integrated-rate-laws-and-half-life
  - reaction-mechanisms-and-the-slow-step
  - equilibrium-constants-and-the-reaction-quotient
  - chemical-equilibrium-ice-and-shifts
---

# Thermochemistry, kinetics, equilibrium

## The story

This unit asks three questions about a chemical reaction. The first is how much heat it gives out or takes in: you measure that with a thermometer in a cup of water, or work it out from other reactions, from bonds, or from a table. The second is how fast it goes, and what concentration, temperature and a catalyst do to its speed. The third is where it settles when it can run both ways, and how the settled mixture answers when you disturb it.

## In picture-book words

```quarry-eli5
text: |-
  Think of a small bakery. The first question is about heat: how much energy does it take to bake a loaf? The second is about speed: how many loaves come out in an hour, and would a hotter oven help? The third is about the shelf. When loaves are sold as fast as they are baked, the number on the shelf stops changing, though the baker and the customers are both busy.

  Chemists ask the same three questions about every reaction. How much heat does it give out or take in? How fast does it go? And if it can run both ways, where does it settle?

  The three answers are separate. A reaction can give out a great deal of heat and yet go so slowly that you never see it happen. A fast one can settle with half of its starting material left.
visual:
  kind: stage_tiles
  params:
    stages:
    - - Heat
      - ΔH
    - - Speed
      - rate and k
    - - Balance
      - K and Q
  caption: 'Three questions about one reaction, and the letters that answer them: ΔH for heat, the rate and k for speed, K and Q for balance.'
```

## The plan

```quarry-plan
know:
- q = m c ΔT. The reaction's heat has the opposite sign to the water's.
- 'ΔH < 0: exothermic, heat out. ΔH > 0: endothermic, heat in.'
- Orders in a rate law come from experiment, not from the balanced equation.
- K is products over reactants, each raised to its coefficient, without pure solids and liquids.
- 'Q < K: go right. Q > K: go left. Only a change of temperature changes K.'
rebuild:
- Products minus reactants of ΔH_{f}° gives ΔH°. Rebuild it from the detour through the elements.
- Broken minus formed for bond energies. Rebuild it from paying first and being paid back.
- The first-order half-life. Rebuild it by putting [[1|2]][A]₀ into the first-order equation.
- The direction of a shift. Rebuild it by asking what the disturbance does to Q.
sheet:
- 'Water: c = 4.18 J/(g·°C), ΔH_{fus} = 6.01 kJ/mol, ΔH_{vap} = 40.65 kJ/mol. 1 food Calorie = 4.184 kJ.'
- 'Zero order: [A] = [A]₀ − kt. First: ln[A] = ln[A]₀ − kt. Second: [[1|[A] ]] = [[1|[A]₀ ]] + kt.'
- k = A e^{−E_{a}/(RT)} and ln([[k₂|k₁]]) = [[E_{a}|R]]([[1|T₁]] − [[1|T₂]]), with R = 8.314 J/(mol·K).
- K_{p} = K_{c}(RT)^{Δn}, with R = 0.08206 L·atm/(mol·K).
- 'Reverse an equation: −ΔH and [[1|K]]. Multiply by n: nΔH and K^{n}. Add two: add ΔH, multiply K.'
devices:
- 'Slope: grams. Flat: moles.'
- 'Broken minus formed: pay, then be paid.'
- 'Catalyst: used, then made. Intermediate: made, then used.'
```

## Refreshers

```quarry-refresh
id: general-chemistry/thermochemistry-kinetics-equilibrium/refresh/subtracting-a-negative-number
title: Subtracting a negative number
plain: 'Taking away a negative number is the same as adding the positive one: a − (−b) = a + b. Heats of reaction are often negative, so this comes up each time you subtract one from another.'
why: Think of a debt. If someone takes away a debt of 45 dollars from you, you are 45 dollars better off. Taking away −45 adds 45.
steps:
- 'The problem: compute −120 − (−45).'
- 'Two minus signs meet, so write a plus: −120 + 45.'
- 'Start at −120 and move 45 toward 0: −75.'
- 'Check: −75 + (−45) = −120, the number you started from.'
tryit:
- id: general-chemistry/thermochemistry-kinetics-equilibrium/refresh/subtracting-a-negative-number/try/30-12
  q: "30 − (−12)?"
  a: "42, because 30 + 12 = 42."
- id: general-chemistry/thermochemistry-kinetics-equilibrium/refresh/subtracting-a-negative-number/try/200-260
  q: −200 − (−260)?
  a: "60, because −200 + 260 = 60."
counter:
- wrong: −120 − (−45) = −165.
  why: That is −120 − 45. The second minus sign was lost.
  right: −120 + 45 = −75.
tips:
- Keep parentheses around a negative number until the minus sign in front of it has been dealt with.
visual:
  kind: note
  params:
    lines:
    - a − (−b) = a + b
    - −120 − (−45) = −120 + 45 = −75
  caption: Two minus signs that meet make a plus.
```

```quarry-refresh
id: general-chemistry/thermochemistry-kinetics-equilibrium/refresh/natural-logarithms-and-exponentials
title: Natural logarithms and powers of e
plain: 'The number e is about 2.718. The natural logarithm of a positive number x, written ln x, is the power that e must be raised to in order to give x. So ln and powers of e undo each other: ln(e^{u}) = u, and e^{ln x} = x. ln 1 = 0, and the ln of a number between 0 and 1 is negative.'
why: In many reactions the amount left after a time t follows e^{−kt}. The time sits up in the exponent, and taking ln of both sides brings it down to where you can solve for it.
steps:
- 'The problem: solve 0.30 = e^{−0.0150t} for t.'
- 'Take ln of both sides, because ln undoes the power of e: ln 0.30 = −0.0150t.'
- A calculator gives ln 0.30 = −1.204.
- 'Divide by −0.0150: t = 80.3.'
- 'Check: 0.0150 · 80.3 = 1.2045, and e^{−1.2045} = 0.300.'
tryit:
- id: general-chemistry/thermochemistry-kinetics-equilibrium/refresh/natural-logarithms-and-exponentials/try/ln-e-2-5
  q: ln(e^{−2.5})?
  a: −2.5, because ln undoes the power of e.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/refresh/natural-logarithms-and-exponentials/try/solve-e-x-5
  q: Solve e^{x} = 5.
  a: x = ln 5 = 1.609.
counter:
- wrong: ln 8 − ln 2 = ln 6.
  why: Subtracting logarithms divides the numbers.
  right: ln 8 − ln 2 = ln([[8|2]]) = ln 4 = 1.386.
tips:
- Use the ln key, not the log key. log uses powers of 10.
visual:
  kind: note
  params:
    lines:
    - ln(e^{u}) = u
    - e^{ln x} = x
    - ln([[a|b]]) = ln a − ln b
  caption: ln and powers of e undo each other, and for positive a and b the ln of a ratio is a difference.
```

```quarry-refresh
id: general-chemistry/thermochemistry-kinetics-equilibrium/refresh/solving-equilibrium-proportions-and-squares
title: Solving for an amount that is squared
plain: 'When a fraction with x² on top, and nothing higher than x² below, equals a number, clear the fraction first. That usually gives a quadratic equation, ax² + bx + c = 0, and the quadratic formula gives x = [[−b ± √{b² − 4ac}|2a]]. If both the top and the bottom are perfect squares, there is a shorter way: take the square root of both sides.'
why: Multiplying both sides by the bottom keeps them equal and frees x from the fraction. The formula can give two answers. Put each back into the first equation, and keep the one that leaves no amount negative.
steps:
- 'The problem: solve [[x²|0.45 − x]] = 0.16 for a positive x.'
- 'Multiply both sides by 0.45 − x: x² = 0.072 − 0.16x.'
- 'Bring everything to one side: x² + 0.16x − 0.072 = 0.'
- 'Under the root: 0.16² + 4 · 0.072 = 0.3136, and √{0.3136} = 0.56.'
- x = [[−0.16 + 0.56|2]] = 0.20. The other root, −0.36, is negative.
- 'Check: [[0.20²|0.45 − 0.20]] = [[0.040|0.25]] = 0.16.'
tryit:
- id: general-chemistry/thermochemistry-kinetics-equilibrium/refresh/solving-equilibrium-proportions-and-squares/try/solve-both-squares
  q: Solve [[x²|(0.50 − x)²]] = 16 for x between 0 and 0.50.
  a: 'x = 0.40: the square root gives [[x|0.50 − x]] = 4, so 5x = 2.0.'
- id: general-chemistry/thermochemistry-kinetics-equilibrium/refresh/solving-equilibrium-proportions-and-squares/try/positive-root
  q: What is the positive root of x² + 0.10x − 0.06 = 0?
  a: "0.20, because √{0.01 + 0.24} = 0.50 and (−0.10 + 0.50) ÷ 2 = 0.20."
counter:
- wrong: '[[x²|0.45 − x]] = 0.16 gives [[x|0.45 − x]] = 0.40 by a square root.'
  why: The bottom is not squared, so its root is √{0.45 − x}.
  right: Clear the fraction and use the quadratic formula.
tips:
- Put your x back into the first equation. It takes a few seconds and catches most slips.
visual:
  kind: note
  params:
    lines:
    - '[[x²|0.45 − x]] = 0.16'
    - x² + 0.16x − 0.072 = 0
    - x = 0.20
  caption: Clear the fraction, then solve the quadratic.
```

## Vocabulary

```quarry-vocab
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/heat
  term: heat
  plain: Energy that moves from a hotter thing to a cooler one because of the difference in temperature. It is measured in joules.
  like: Money on its way from one account to another.
  example: Warming 1 g of water by 1 °C takes 4.18 J of heat.
  visual:
    kind: note
    params:
      lines:
      - hot → cool
      - 'q > 0: heat gained'
      - 'q < 0: heat lost'
    caption: Heat flows from hot to cool, and its sign says who gained it.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/specific-heat
  term: specific heat
  plain: The heat that warms 1 gram of a substance by 1 °C.
  like: 'The width of a bucket: how much goes in before the level rises.'
  example: Water 4.18 J/(g·°C), copper 0.385 J/(g·°C).
  visual:
    kind: note
    params:
      lines:
      - q = m c ΔT
      - 'water: c = 4.18'
      - 'copper: c = 0.385'
    caption: c is the specific heat, in J/(g·°C).
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/calorimetry
  term: calorimetry
  plain: Measuring the heat of a change by the temperature change of the water or the device around it.
  like: Weighing a letter by how far it pushes down the scale.
  example: "125 g of solution warms by 4.3 °C, so the reaction gave out 2.25 kJ."
  visual:
    kind: note
    params:
      lines:
      - q_{rxn} = −m c ΔT
      - q_{rxn} = −C_{cal} ΔT
    caption: The reaction's heat is minus the heat of its surroundings.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/system
  term: system
  plain: The part you are studying, usually the reacting chemicals. Signs of heat are given from its point of view.
  like: The one account whose statement you are reading.
  example: The acid and the base in the cup.
  visual:
    kind: note
    params:
      lines:
      - 'system: the chemicals'
      - 'surroundings: all the rest'
    caption: The system and its surroundings.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/surroundings
  term: surroundings
  plain: 'Everything around the system that can trade heat with it: the water, the cup, the thermometer, the room.'
  like: Everybody the account pays or is paid by.
  example: The water whose temperature you read.
  visual:
    kind: note
    params:
      lines:
      - q_{system} = −q_{surroundings}
    caption: What one side loses the other gains.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/exothermic
  term: exothermic
  plain: Giving out heat. ΔH is negative, and the surroundings usually get warmer.
  like: A campfire.
  example: 'Mixing a strong acid and a strong base: ΔH = −56 kJ/mol.'
  visual:
    kind: number_line
    params:
      lo: -100
      hi: 0
      marks:
      - - -56
        - acid + base
      - - 0
        - "0"
    caption: Exothermic changes have ΔH below 0, such as −56 kJ/mol for a strong acid with a strong base.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/endothermic
  term: endothermic
  plain: Taking in heat. ΔH is positive, and the surroundings usually get cooler.
  like: Ice melting in your hand and chilling it.
  example: 'Boiling water: ΔH = +40.65 kJ/mol.'
  visual:
    kind: number_line
    params:
      lo: 0
      hi: 60
      marks:
      - - 0
        - "0"
      - - 6
        - melting
      - - 40.65
        - boiling
    caption: 'Endothermic changes have ΔH above 0: about 6 kJ/mol to melt ice and 40.65 kJ/mol to boil water.'
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/enthalpy
  term: enthalpy
  pronunciation: EN-thal-pee
  plain: A state function H of a substance. Its change, ΔH, is the heat gained or lost in a change at constant pressure when the only work is pushing back the air.
  like: 'Height above sea level: only the difference between two places matters.'
  example: ΔH = −296.8 kJ when 1 mole of sulfur burns to SO₂.
  visual:
    kind: note
    params:
      lines:
      - ΔH = H_{end} − H_{start}
      - ΔH = q at constant pressure
    caption: The enthalpy change is the heat at constant pressure.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/heating-curve
  term: heating curve
  plain: A graph of temperature against the heat added, at one pressure. For a pure substance it climbs while one state gets warmer and stays flat while the state changes.
  like: A staircase with sloping steps.
  example: For water the flat stretches are at 0 °C and 100 °C.
  visual:
    kind: note
    params:
      lines:
      - 'slope: q = m c ΔT'
      - 'flat: q = n ΔH_{fus} or n ΔH_{vap}'
    caption: Slopes use grams, and flat stretches use moles.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/state-function
  term: state function
  plain: A quantity whose change depends only on where you start and where you finish, not on the route.
  like: Height gained on a hike, but not the distance walked.
  example: Enthalpy is a state function. Heat by itself is not.
  visual:
    kind: note
    params:
      lines:
      - 'route 1: −280.7 − 296.9 = −577.6'
      - 'route 2: −577.6'
    caption: Two routes from tin to SnO₂ with the same ΔH, in kJ.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/hess-law
  term: Hess's law
  plain: If a reaction can be written as a sum of steps, its ΔH is the sum of the ΔH values of the steps.
  like: Adding the climbs of each day of a hike.
  example: "+280.7 kJ and −577.6 kJ add up to −296.9 kJ."
  visual:
    kind: note
    params:
      lines:
      - 'A → B: ΔH₁'
      - 'B → C: ΔH₂'
      - 'A → C: ΔH₁ + ΔH₂'
    caption: Equations add, and so do their ΔH values.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/bond-energy
  term: bond energy
  plain: The average energy it takes to break 1 mole of one kind of bond in gas molecules.
  like: The price of cutting one kind of rope.
  example: O=O 498 kJ/mol, F–F 159 kJ/mol.
  visual:
    kind: vega_lite
    params:
      spec:
        data:
          values:
          - b: F–F
            e: 159
          - b: H–H
            e: 436
          - b: O=O
            e: 498
          - b: N≡N
            e: 945
        mark: bar
        encoding:
          x:
            field: b
            type: nominal
            title: Bond
          "y":
            field: e
            type: quantitative
            title: kJ/mol
    caption: 'Bond energies in kJ/mol: F–F 159, H–H 436, O=O 498, N≡N 945.'
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/standard-enthalpy-of-formation
  term: standard enthalpy of formation
  plain: The enthalpy change when 1 mole of a compound is made from its elements in their reference forms, under standard conditions.
  like: A height measured from sea level.
  example: 'CO₂(g): −393.5 kJ/mol. O₂(g): 0.'
  visual:
    kind: note
    params:
      lines:
      - C(graphite) + O₂(g) → CO₂(g)
      - ΔH_{f}° = −393.5 kJ/mol
    caption: One mole of the compound, made from its elements.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/reaction-rate
  term: reaction rate
  plain: How fast a concentration changes as a reaction runs, divided by the substance's coefficient. The unit is usually M/s.
  like: 'The speed of a car: distance over time.'
  example: NO₂ appears at 0.0120 M/s with coefficient 4, so the rate is 0.0030 M/s.
  visual:
    kind: note
    params:
      lines:
      - rate = [[change of concentration|coefficient · time]]
    caption: One rate for the whole reaction. For a reactant, add a minus sign.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/rate-law
  term: rate law
  plain: 'An equation, found by experiment, that gives the rate from the concentrations: rate = k[A]ᵐ[B]ⁿ.'
  like: A recipe that says how much each ingredient counts.
  example: 'rate = k[A][B]²: doubling [B] makes the rate 4 times as large.'
  visual:
    kind: note
    params:
      lines:
      - rate = k[A]ᵐ[B]ⁿ
    caption: The rate constant k, the concentrations and their orders m and n.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/order
  term: order
  aliases:
  - orders
  plain: The power of a concentration in a rate law. The overall order is the sum of the powers.
  like: How hard one volume knob turns the sound up.
  example: In rate = k[A][B]² the order in B is 2 and the overall order is 3.
  visual:
    kind: fntable
    params:
      in: order
      out: rate
      x:
      - 0
      - 1
      - 2
      "y":
      - × 1
      - × 2
      - × 4
    caption: 'What doubling one concentration does to the rate: times 1 for order 0, times 2 for order 1, times 4 for order 2.'
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/rate-constant
  term: rate constant
  plain: The number k in a rate law. It changes with the temperature and with a catalyst, but not with the concentrations.
  like: The gear a bicycle is in.
  example: k = 0.30 M^{−2}·s^{−1} for the worked example of the rate-law lesson.
  visual:
    kind: note
    params:
      lines:
      - k = A e^{−E_{a}/(RT)}
    caption: The rate constant depends on the barrier and on the temperature.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/activation-energy
  term: activation energy
  plain: The energy that colliding molecules need to reach the strained arrangement from which products can form, written E_{a}.
  like: The climb to a mountain pass.
  example: With E_{a} = 60 kJ/mol, going from 298 K to 318 K makes a reaction 4.6 times as fast.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - Start
        - "0 kJ/mol"
      - - Top
        - "75 kJ/mol"
      - - End
        - −40 kJ/mol
    caption: From the start up to the top is the activation energy, 75 kJ/mol. From the start to the end is ΔH, −40 kJ/mol.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/arrhenius-equation
  term: Arrhenius equation
  pronunciation: ah-RAY-nee-us
  plain: The equation k = A e^{−E_{a}/(RT)}, which gives the rate constant from the activation energy and the temperature in kelvins.
  like: A price list that says how much speed a little warmth buys.
  example: A lower E_{a} or a higher T makes k larger.
  visual:
    kind: note
    params:
      lines:
      - k = A e^{−E_{a}/(RT)}
      - ln k = ln A − [[E_{a}|R]] · [[1|T]]
    caption: 'The second line is the first after taking ln: a straight line in 1/T.'
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/catalyst
  term: catalyst
  plain: A substance that speeds a reaction up by opening a path with a lower activation energy, and that is not used up.
  like: 'A tunnel through the mountain: same valleys, less climbing.'
  example: Iodide ions in the breakdown of hydrogen peroxide.
  visual:
    kind: note
    params:
      lines:
      - 'E_{a}: lower'
      - 'k: larger'
      - 'ΔH and K: the same'
    caption: What a catalyst changes and what it leaves alone.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/integrated-rate-law
  term: integrated rate law
  plain: An equation that gives the concentration left after a time t. There is one for each rate law k[A]ⁿ.
  like: A timetable, where the rate law is a speedometer.
  example: 'First order: ln[A] = ln[A]₀ − kt.'
  visual:
    kind: note
    params:
      lines:
      - "0: [A] = [A]₀ − kt"
      - "1: ln[A] = ln[A]₀ − kt"
      - "2: [[1|[A] ]] = [[1|[A]₀ ]] + kt"
    caption: The integrated rate laws of orders 0, 1 and 2.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/half-life
  term: half-life
  plain: The time in which half of a reactant is used up, written t_{1/2}.
  like: Folding a strip of paper in half again and again.
  example: 'First order with k = 0.0866 per hour: 8.00 hours.'
  visual:
    kind: fntable
    params:
      in: half-lives
      out: '% left'
      x:
      - 0
      - 1
      - 2
      - 3
      - 4
      "y":
      - "100"
      - "50"
      - "25"
      - "12.5"
      - "6.25"
    caption: 'First order: 100, 50, 25, 12.5 and 6.25 percent left after 0 to 4 half-lives.'
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/elementary-step
  term: elementary step
  aliases:
  - elementary steps
  plain: 'One single event in a reaction: a molecule breaking up or a few colliding. Its coefficients are the orders of its rate law.'
  like: One move in a chess game.
  example: Cl + O₃ → ClO + O₂ has rate = k[Cl][O₃].
  visual:
    kind: note
    params:
      lines:
      - 'A → products: k[A]'
      - 'A + B → products: k[A][B]'
    caption: For an elementary step the rate law can be read from the equation.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/mechanism
  term: mechanism
  plain: The list of elementary steps by which a reaction happens. The steps add up to the balanced equation.
  like: The stops of a journey, not only its start and end.
  example: NO₂Cl → NO₂ + Cl, then NO₂Cl + Cl → NO₂ + Cl₂.
  visual:
    kind: note
    params:
      lines:
      - NO₂Cl → NO₂ + Cl
      - NO₂Cl + Cl → NO₂ + Cl₂
      - 'sum: 2 NO₂Cl → 2 NO₂ + Cl₂'
    caption: Two steps and their sum.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/rate-determining-step
  term: rate-determining step
  plain: The slowest step of a mechanism by far. It sets the pace of the whole reaction.
  like: The toaster at a sandwich counter.
  example: Slow step NO₂Cl → NO₂ + Cl gives rate = k[NO₂Cl].
  visual:
    kind: note
    params:
      lines:
      - 'step 1, slow: sets the pace'
      - 'step 2, fast: keeps up'
    caption: The slow step decides the rate.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/intermediate
  term: intermediate
  plain: A substance that one step of a mechanism makes and a later step uses up. It does not appear in the balanced equation.
  like: 'Dough: you make it and use it, and nobody orders it.'
  example: ClO, when chlorine atoms destroy ozone.
  visual:
    kind: note
    params:
      lines:
      - Cl + O₃ → ClO + O₂
      - ClO + O → Cl + O₂
    caption: 'ClO is made first and then used up: an intermediate. Cl is used first and then given back: a catalyst.'
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/dynamic-equilibrium
  term: dynamic equilibrium
  plain: The state in which a forward reaction and its reverse run at the same rate, so the amounts stay the same while both go on.
  like: Two islands whose ferries carry as many people out as in.
  example: A ⇌ B at rest with 0.30 M A and 0.60 M B.
  visual:
    kind: note
    params:
      lines:
      - forward rate = reverse rate
      - amounts steady, not equal
    caption: The rates are equal. The amounts need not be.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/equilibrium-constant
  term: equilibrium constant
  plain: The value K that products over reactants, each raised to its coefficient, takes at equilibrium at a given temperature.
  like: A mark on a dial where the needle comes to rest.
  example: CO + H₂O ⇌ CO₂ + H₂ has K = 9.4 at 700 K.
  visual:
    kind: note
    params:
      lines:
      - a A + b B ⇌ c C + d D
      - K_{c} = [[ [C]ᶜ[D]ᵈ|[A]ᵃ[B]ᵇ ]]
    caption: Products on top, reactants below, coefficients as powers.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/reaction-quotient
  term: reaction quotient
  plain: The same fraction as K, worked out with the amounts present at any moment, written Q.
  like: The needle on the dial before it reaches the mark.
  example: 'Q = 6.0 and K = 9.4: the reaction goes to the right.'
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          A[Q and K] -->|Q < K| B[go right]
          A -->|Q = K| C[at rest]
          A -->|Q > K| D[go left]
    caption: 'Q below K: go right. Q equal to K: at rest. Q above K: go left.'
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/ice-table
  term: ICE table
  plain: A table with rows for the initial amounts, the change and the equilibrium amounts, used to find what a mixture settles to.
  like: 'A budget: what you have, what moves, what is left.'
  example: "0.400 − x = 0.100 M of CO when x = 0.300."
  visual:
    kind: value_rows
    params:
      headings:
      - In M
      - HI
      - H₂, I₂
      rows:
      - - I
        - "0.50"
        - "0"
      - - C
        - −2x
        - +x
      - - E
        - "0.39"
        - "0.055"
      focus:
      - 3
    caption: "2 HI ⇌ H₂ + I₂ from 0.50 M HI, with x = 0.055: HI ends at 0.39 M, H₂ and I₂ at 0.055 M each."
- id: general-chemistry/thermochemistry-kinetics-equilibrium/term/le-chatelier-s-principle
  term: Le Chatelier's principle
  pronunciation: luh shah-tuh-LYAY
  plain: A mixture at equilibrium that is disturbed shifts in the direction that undoes part of the change.
  like: A crowd that spreads out when more people come in.
  example: Remove CO₂ from a settled mixture, and the reaction makes more of it.
  visual:
    kind: note
    params:
      lines:
      - 'change an amount: Q moves'
      - 'change the temperature: K moves'
      - then the reaction brings Q to K
    caption: A disturbance moves Q or K, and the reaction closes the gap.
```
