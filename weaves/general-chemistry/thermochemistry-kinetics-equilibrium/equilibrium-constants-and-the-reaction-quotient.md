---
id: "3f9fb324-23ce-57cf-a8f5-1bbb9b85ddeb"
slug: equilibrium-constants-and-the-reaction-quotient
title: Equilibrium constants and the reaction quotient
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/thermochemistry-kinetics-equilibrium/equilibrium-constants-and-the-reaction-quotient
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Equilibrium constants and the reaction quotient

## In plain words

Two islands are joined by ferries, and people cross both ways all day. Once as many people leave each island as arrive, the number on each stops changing, although the ferries never stop. A reversible reaction, written with the sign ⇌, settles in the same way. When its forward and reverse reactions run at the same rate, the amounts hold still. That state is **dynamic equilibrium**. The amounts are steady, and seldom equal. At a given temperature one fraction always settles to the same value: the products multiplied together over the reactants, each raised to its coefficient. That value is the **equilibrium constant**, K. The same fraction with the amounts present now is the **reaction quotient**, Q. Comparing Q with K tells you which way the reaction will go.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    data:
      values:
      - t: 0
        c: 0.9
      - t: 1
        c: 0.744
      - t: 2
        c: 0.629
      - t: 4
        c: 0.481
      - t: 6
        c: 0.399
      - t: 8
        c: 0.354
      - t: 10
        c: 0.33
      - t: 12
        c: 0.316
      - t: 14
        c: 0.309
      - t: 16
        c: 0.305
      - t: 18
        c: 0.303
      - t: 20
        c: 0.301
    layer:
    - mark: line
      encoding:
        x:
          field: t
          type: quantitative
          title: Time, s
        "y":
          field: c
          type: quantitative
          title: Concentration, M
          scale:
            domain:
            - 0
            - 0.95
    - data:
        values:
        - t: 0
          c: 0
        - t: 1
          c: 0.156
        - t: 2
          c: 0.271
        - t: 4
          c: 0.419
        - t: 6
          c: 0.501
        - t: 8
          c: 0.546
        - t: 10
          c: 0.57
        - t: 12
          c: 0.584
        - t: 14
          c: 0.591
        - t: 16
          c: 0.595
        - t: 18
          c: 0.597
        - t: 20
          c: 0.599
      mark: line
      encoding:
        x:
          field: t
          type: quantitative
        "y":
          field: c
          type: quantitative
    - data:
        values:
        - t: 16
          c: 0.61
          label: B, 0.60 M
        - t: 16
          c: 0.32
          label: A, 0.30 M
      mark: text
      encoding:
        x:
          field: t
          type: quantitative
        "y":
          field: c
          type: quantitative
        text:
          field: label
caption: A ⇌ B starts with 0.90 M of A and no B. A falls toward 0.30 M and B climbs toward 0.60 M, and both lines level off. K = 0.60 ÷ 0.30 = 2.0.
```

![Concentration, M by Time, s. Solid line: from 0.9 at 0 down to 0.301 at 20. Dashed line: from 0 at 0 up to 0.599 at 20. Marked: B, 0.60 M and A, 0.30 M.](./assets/diagrams/equilibrium-constants-and-the-reaction-quotient-picture-1.svg)

## Why it works

Take a reaction with one step each way, A ⇌ B. The forward rate is k_{f}[A] and the reverse rate is k_{r}[B]. At equilibrium the two are equal, so [[ [B]|[A] ]] = [[k_{f}|k_{r}]]. A ratio of two rate constants depends on the temperature and on nothing you pour in. With more steps the result is the same, because every step is in balance. When Q is below K there is too little product for the reverse reaction to keep up, so the forward reaction gains until Q reaches K. A pure solid or liquid has the same concentration however much of it there is, so it is left out.

## The rule

For a A + b B ⇌ c C + d D, K_{c} = [[ [C]ᶜ[D]ᵈ|[A]ᵃ[B]ᵇ ]] with the molarities at equilibrium, in a dilute solution or a gas at modest pressure. The gas problems of this unit take their gases as ideal, whatever the pressure. K_{p} is the same fraction with partial pressures, and K_{p} = K_{c}(RT)^{Δn}, where Δn is the moles of gas on the right minus the moles of gas on the left. With pressures in atm, R = 0.08206 L·atm/(mol·K). Leave out pure solids and pure liquids. If Q < K the reaction goes to the right, if Q > K it goes to the left, and if Q = K it is at equilibrium.

## How to do it

1. Balance the equation and mark each state.
2. Write products over reactants, each raised to its coefficient. Leave out every (s) and (l).
3. For K, put in the amounts at equilibrium. For Q, put in the amounts right now.
4. Compare Q with K. The reaction moves the way that brings Q to K.
5. To go from K_{c} to K_{p}, count the moles of gas on each side for Δn and use T in kelvins.

## Table

```quarry-table
head:
- What you do to the equation
- What happens to ΔH
- What happens to K
rows:
- - Reverse it
  - It changes sign
  - It becomes [[1|K]]
- - Multiply it by n
  - It is multiplied by n
  - It becomes K^{n}
- - Add two equations
  - The two are added
  - The two are multiplied
```

## Worked example

```quarry-example
id: general-chemistry/thermochemistry-kinetics-equilibrium/equilibrium-constants-and-the-reaction-quotient/example
title: Which way will it go?
q: CO(g) + H₂O(g) ⇌ CO₂(g) + H₂(g) has K_{c} = 9.4 at 700 K. A vessel at 700 K holds 0.25 M CO, 0.10 M H₂O, 0.30 M CO₂ and 0.50 M H₂. Treat the gases as ideal. Which way does the reaction go?
steps:
- do: Q = [[ [CO₂][H₂]|[CO][H₂O] ]].
  because: Products over reactants. Every coefficient is 1 and everything is a gas.
- do: Q = [[0.30 · 0.50|0.25 · 0.10]] = [[0.150|0.025]] = 6.0.
  because: Use the amounts that are there now.
- do: "6.0 < 9.4, so the reaction goes to the right."
  because: Q is too small, so more product must form.
a: 'To the right: CO and H₂O are used up, and CO₂ and H₂ form'
check: 'Let 0.01 M react: Q = [[0.31 · 0.51|0.24 · 0.09]] ≈ 7.3. Moving to the right does bring Q closer to 9.4.'
```

## The trap

Reading equilibrium as equal amounts. What is equal is the two rates. In the picture the reaction settles with twice as much B as A.

## Other ways to see it

```quarry-ways
- label: As a needle and a mark
  text: K is a mark on a dial and Q is the needle. While a product that counts in Q is missing and every reactant that counts is present, Q is 0. As a reactant that counts in it runs out, with the products present, Q climbs without limit. From either side the reaction moves the needle toward the mark, and there it comes to rest.
- label: By the size of K
  text: A K far above 1, such as 10^{8}, usually means that products take over before balance is reached. A K far below 1, such as 10^{−8}, usually means that hardly any product forms. Near 1, both sides are usually present in fair amounts. How much forms depends on what you start with too.
- label: With numbers from the picture
  text: At the start Q = 0 ÷ 0.90 = 0. After 2 s it is 0.271 ÷ 0.629 = 0.43, and after 6 s it is 0.501 ÷ 0.399 = 1.3. Q climbs toward 2.0 and stops there.
```

## Common mistakes

```quarry-counter
- wrong: At equilibrium the reaction has stopped.
  why: Molecules keep reacting both ways, at equal rates, so the totals do not change.
  right: The amounts are constant because forward and reverse reactions cancel each other.
- wrong: For C(s) + CO₂(g) ⇌ 2 CO(g), K_{c} = [[ [CO]²|[C][CO₂] ]].
  why: Carbon is a pure solid. A bigger lump is more carbon, not more concentrated carbon.
  right: K_{c} = [[ [CO]²|[CO₂] ]].
```

## Tips

- Mark Q and K on a number line and draw an arrow from Q to K. It points the way the reaction goes.
- When both sides have the same number of moles of gas, Δn = 0 and K_{p} = K_{c}.

## Reminders

```quarry-remind
- skill: Hess's law
  text: When you add equations, you add their ΔH values. For K, you multiply.
- skill: Partial pressure
  text: In a gas mixture each gas has its own pressure, P = [[n|V]] RT, which is its molarity times RT.
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/thermochemistry-kinetics-equilibrium/equilibrium-constants-and-the-reaction-quotient/ladder/rung-1-write-the-expression
  title: 'Rung 1: write the expression'
  q: Write K_{p} for (a) C(s) + CO₂(g) ⇌ 2 CO(g) and (b) NH₄Cl(s) ⇌ NH₃(g) + HCl(g). P_{X} stands for the partial pressure of X.
  steps:
  - do: (a) K_{p} = [[(P_{CO})²|P_{CO₂}]].
    because: Solid carbon is left out, and the coefficient 2 becomes a power.
  - do: (b) K_{p} = P_{NH₃} · P_{HCl}.
    because: The only reactant is a solid, so nothing is left for the bottom.
  a: |-
    (a) K_{p} = [[(P_{CO})²|P_{CO₂}]]
    (b) K_{p} = P_{NH₃} · P_{HCl}
  check: In (a) CO is the product and has the coefficient 2, so its pressure stands on top, squared, and CO₂, the reactant, stands below. In (b) both gases are products with the coefficient 1. No solid appears.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/equilibrium-constants-and-the-reaction-quotient/ladder/rung-2-k-from-a-settled-mixture
  title: 'Rung 2: K from a settled mixture'
  q: A flask in which N₂O₄(g) ⇌ 2 NO₂(g) has settled holds 0.050 M N₂O₄ and 0.13 M NO₂. Find K_{c} at that temperature.
  steps:
  - do: K_{c} = [[ [NO₂]²|[N₂O₄] ]].
    because: The coefficient 2 becomes a power.
  - do: K_{c} = [[0.13²|0.050]] = [[0.0169|0.050]] = 0.34.
    because: Square first, then divide.
  a: K_{c} = 0.34
  check: "0.34 · 0.050 = 0.017, and √{0.017} = 0.13, the NO₂ concentration."
- id: general-chemistry/thermochemistry-kinetics-equilibrium/equilibrium-constants-and-the-reaction-quotient/ladder/rung-3-from-pressures-to-concentrations
  title: 'Rung 3: from pressures to concentrations'
  q: For C(s) + CO₂(g) ⇌ 2 CO(g), K_{p} = 1.7 at 1,000 K with pressures in atm. Find K_{c}.
  steps:
  - do: Δn = 2 − 1 = 1.
    because: 'Count gas only: 2 mol of CO on the right and 1 mol of CO₂ on the left.'
  - do: RT = 0.08206 · 1,000 = 82.06.
    because: T is in kelvins, and this R goes with atm.
  - do: K_{c} = [[K_{p}|(RT)^{1}]] = [[1.7|82.06]] = 0.021.
    because: Divide both sides of K_{p} = K_{c}(RT)^{Δn} by RT.
  a: K_{c} = 0.021
  check: "0.0207 · 82.06 ≈ 1.7."
- id: general-chemistry/thermochemistry-kinetics-equilibrium/equilibrium-constants-and-the-reaction-quotient/ladder/rung-4-change-the-equation
  title: 'Rung 4: change the equation'
  q: CO(g) + H₂O(g) ⇌ CO₂(g) + H₂(g) has K = 9.4 at 700 K. Find K for 2 CO₂(g) + 2 H₂(g) ⇌ 2 CO(g) + 2 H₂O(g) at 700 K.
  steps:
  - do: 'Reversed: [[1|9.4]] = 0.106.'
    because: Products and reactants trade places in the fraction.
  - do: 'Doubled: 0.106² = 0.011.'
    because: Every coefficient doubles, so every power doubles.
  a: K = 0.011
  check: '[[1|0.0113]] ≈ 88.5, and √{88.5} = 9.4.'
```

## Flash cards

```quarry-flash
- id: general-chemistry/thermochemistry-kinetics-equilibrium/equilibrium-constants-and-the-reaction-quotient/flash/what-is-equal-at-dynamic-equilibrium
  q: What is equal at dynamic equilibrium?
  a: The forward rate and the reverse rate.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/equilibrium-constants-and-the-reaction-quotient/flash/q-0-50-and-k
  q: Q = 0.50 and K = 2.0. Which way does the reaction go?
  a: To the right, because Q < K.
- id: general-chemistry/thermochemistry-kinetics-equilibrium/equilibrium-constants-and-the-reaction-quotient/flash/k-is-5-0-what-is-k
  q: K is 5.0. What is K for the reverse reaction?
  a: '[[1|5.0]] = 0.20.'
```
