---
id: "0af8bb2b-9cf6-5cf5-9da3-c619649fd384"
slug: acids-bases-ph-and-weak-equilibria
title: Weak acids, weak bases, and their salts
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: general-chemistry/acids-thermo-electrochem-nuclear/acids-bases-ph-and-weak-equilibria
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Weak acids, weak bases, and their salts

## In plain words

Some acids hand over practically every proton; others hold on to most of theirs. In 0.10 M acetic acid, the acid of vinegar, only about 13 molecules in every 1,000 have given up a proton at any moment. Protons keep moving both ways, like a parcel passed back and forth through a doorway, and the count on each side settles. An acid like this is called a **weak acid**. Weak does not mean dilute: it says how firmly the proton is held. One number tells you how far the split goes, the equilibrium constant of the split. It is written K_{a} for an acid and K_{b} for a base.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Acetic acid ionized (%)
    data:
      values:
      - c: "1.0 M"
        p: 0.42
      - c: "0.10 M"
        p: 1.31
      - c: "0.010 M"
        p: 4.1
      - c: "0.0010 M"
        p: 12.38
    mark: bar
    encoding:
      x:
        field: c
        type: nominal
        title: Concentration
      "y":
        field: p
        type: quantitative
        title: Percent
caption: 'The share of acetic acid that is split into ions: 0.42% at 1.0 M, 1.3% at 0.10 M, 4.1% at 0.010 M and 12% at 0.0010 M. At all four concentrations most of the acid is whole.'
```

![Acetic acid ionized (%). Percent by Concentration. 0.42 at 1.0 M, 1.31 at 0.10 M, 4.1 at 0.010 M and 12.38 at 0.0010 M.](./assets/diagrams/acids-bases-ph-and-weak-equilibria-picture-1.svg)

## Why it works

Multiply the constant of an acid by the constant of its own conjugate base and most of it cancels: [[ [H₃O⁺][A⁻] | [HA] ]] · [[ [HA][OH⁻] | [A⁻] ]] = [H₃O⁺][OH⁻] = K_{w}. So the two are tied together: the weaker the acid, the stronger its conjugate base. That is why some salts change the pH of water. Dissolve sodium formate and the formate ion, the conjugate base of a weak acid, pulls protons off water and leaves OH⁻ behind. Chloride comes from a strong acid. Its pull is so feeble that it changes nothing.

## The rule

For HA + H₂O ⇌ H₃O⁺ + A⁻, K_{a} = [[ [H₃O⁺][A⁻] | [HA] ]]. For B + H₂O ⇌ BH⁺ + OH⁻, K_{b} = [[ [BH⁺][OH⁻] | [B] ]]. For a conjugate pair at 25 °C, K_{a} · K_{b} = K_{w} = 1.0 × 10⁻¹⁴. By definition pK_{a} = −log₁₀K_{a}, so the smaller the pK_{a}, the stronger the acid.

## How to do it

1. Write the reaction with water. An acid makes H₃O⁺ and uses K_{a}; a base makes OH⁻ and uses K_{b}.
2. Set up an ICE table: initial, change, equilibrium. Start from the acid or the base alone in water, at a concentration C, and let x be the amount that splits. Then C − x is left and x of each ion has formed.
3. Solve K_{a} = [[x²|C − x]]. If x comes out below 5% of C, the shortcut x = √{K_{a} · C} is close enough. If not, solve the quadratic. Both leave out the ions of water itself, so they hold only when x is well above √{K_{w}}, which is 10⁻⁷ M at 25 °C.
4. Turn x into a pH with the common logarithm. For an acid x is [H₃O⁺], so pH = −log₁₀(x). For a base x is [OH⁻], so −log₁₀(x) is the pOH and at 25 °C the pH is 14.00 − pOH.
5. For a salt, take one ion at a time and use the table. If one ion acts, treat it as the weak acid or weak base it is. If both act, as in ammonium formate, they compete, and these steps do not give the pH.

## Table

```quarry-table
head:
- Ion in the salt
- Comes from
- Effect on water
rows:
- - Na⁺, K⁺, Ca²⁺
  - strong bases
  - none
- - Cl⁻, Br⁻, I⁻, NO₃⁻, ClO₄⁻
  - strong acids
  - none
- - HCOO⁻, CH₃COO⁻, F⁻, CN⁻
  - weak acids
  - basic
- - NH₄⁺, CH₃NH₃⁺
  - weak bases
  - acidic
- - Al³⁺, Fe³⁺
  - small metal ions with a high charge
  - acidic
```

## Worked example

```quarry-example
id: general-chemistry/acids-thermo-electrochem-nuclear/acids-bases-ph-and-weak-equilibria/example
title: The pH of formic acid
q: Formic acid, HCOOH, is the acid that many ants spray. Find the pH of a 0.45 M solution at 25 °C and the percent of the acid that is ionized, which means split into ions. K_{a} = 1.8 × 10⁻⁴.
steps:
- do: HCOOH + H₂O ⇌ H₃O⁺ + HCOO⁻. At equilibrium [H₃O⁺] = [HCOO⁻] = x and [HCOOH] = 0.45 − x.
  because: Each molecule that splits makes one of each ion.
- do: 'Shortcut: x = √{(1.8 × 10⁻⁴)(0.45)} = √{8.1 × 10⁻⁵} = 9.0 × 10⁻³ M.'
  because: If x is small beside 0.45, then 0.45 − x is close to 0.45.
- do: 'Test it: [[0.0090|0.45]] = 0.020, which is 2.0%.'
  because: "2.0% is below 5%, so the shortcut stands, and it is also the percent ionized."
- do: pH = −log₁₀(9.0 × 10⁻³) = 2.05.
  because: x is [H₃O⁺].
a: |-
  pH 2.05
  2.0% ionized
check: Without the shortcut, x² + (1.8 × 10⁻⁴)x − 8.1 × 10⁻⁵ = 0 gives x = 8.91 × 10⁻³ M, which is 2.0% of 0.45 M, and −log₁₀(8.91 × 10⁻³) = 2.05.
visual:
  kind: value_rows
  params:
    headings:
    - Row
    - HCOOH
    - H₃O⁺
    rows:
    - - Initial
      - "0.45"
      - "0"
    - - Change
      - −x
      - +x
    - - Equilibrium
      - "0.45 − x"
      - x
    focus:
    - 3
  caption: The ICE table in M. HCOO⁻ has the same column as H₃O⁺. The 10⁻⁷ M of H₃O⁺ from water itself is too small to count here.
```

## The trap

Reading x as [H₃O⁺] when the solution makes OH⁻. A weak base alone in water makes OH⁻, and so does a salt such as sodium formate. Write its reaction with water, which has the constant K_{b}. Then x is [OH⁻], and −log₁₀(x) is the pOH, not the pH.

## Other ways to see it

```quarry-ways
- label: As a contest for the proton
  text: 'When an acid HA is in water, two bases pull on the same proton: water, and the A⁻ that is left behind. In a strong acid, water wins nearly every time. In a weak acid, A⁻ pulls harder than water does, so with the usual weak acids, at everyday concentrations, most of the protons end up back on HA. A hard pull by A⁻ and a weak acid HA are two views of one fact.'
- label: With numbers
  text: On paper, dilute 1.0 M acetic acid ten times. If the same 0.42% stayed split, [H₃O⁺] would drop ten times, from 0.0042 M to 0.00042 M. But K_{a} = [[ [H₃O⁺][A⁻]|[HA] ]] ≈ [[ [H₃O⁺]²|[HA] ]] has to keep its value, and [HA] is now about a tenth, so [H₃O⁺]² can fall only about ten times. [H₃O⁺] itself then falls about √{10}, or 3.2, times, to 0.0013 M, which is 1.3% of 0.10 M. A larger share is split, although there is less H₃O⁺ in each liter.
```

## Common mistakes

```quarry-counter
- wrong: "0.45 M formic acid has pH −log₁₀(0.45) = 0.35."
  why: That treats every molecule as split. Only 2.0% are.
  right: '[H₃O⁺] is 9.0 × 10⁻³ M and the pH is 2.05.'
- wrong: A weak acid is a dilute acid.
  why: Weak describes how much of the acid splits. Dilute describes how much acid is in the water.
  right: "0.0010 M HCl is a dilute solution of a strong acid. 5 M acetic acid is a concentrated solution of a weak one."
```

## Tips

- Compare with a strong acid of the same concentration and as many protons. The weak one must come out at a higher pH.
- Al³⁺ and Fe³⁺ carry no protons of their own. They pull so hard on the electrons of the water molecules around them that those molecules let protons go.

## Reminders

```quarry-remind
- skill: Equilibrium, ICE tables, Le Chatelier
  text: An equilibrium constant is products over reactants, each raised to its coefficient. Water is left out here because it is the solvent.
```

## Practice ladder

```quarry-ladder
- id: general-chemistry/acids-thermo-electrochem-nuclear/acids-bases-ph-and-weak-equilibria/ladder/rung-1-the-constant-from-a-reading
  title: 'Rung 1: the constant from a reading'
  q: A 0.200 M solution of a weak acid HA reads pH 2.90. Find K_{a}.
  steps:
  - do: x = [H₃O⁺] = 10^{−2.90} = 1.26 × 10⁻³ M, and [A⁻] is the same.
    because: Each HA that splits gives one of each ion.
  - do: '[HA] = 0.200 − 0.00126 = 0.199 M.'
    because: The part that split is A⁻ now, not HA.
  - do: K_{a} = [[(1.26 × 10⁻³)²|0.199]] = 8.0 × 10⁻⁶.
    because: Put the equilibrium row into K_{a}.
  a: K_{a} = 8.0 × 10⁻⁶
  check: √{(8.0 × 10⁻⁶)(0.200)} ≈ 1.26 × 10⁻³, and −log₁₀(1.26 × 10⁻³) = 2.90.
- id: general-chemistry/acids-thermo-electrochem-nuclear/acids-bases-ph-and-weak-equilibria/ladder/rung-2-a-weak-base
  title: 'Rung 2: a weak base'
  q: Find the pH of 0.32 M ammonia, NH₃, at 25 °C. K_{b} = 1.8 × 10⁻⁵.
  steps:
  - do: NH₃ + H₂O ⇌ NH₄⁺ + OH⁻, so x is [OH⁻] and x = √{(1.8 × 10⁻⁵)(0.32)} = 2.4 × 10⁻³ M.
    because: A base makes OH⁻, so use K_{b}. The test gives 0.0024 ÷ 0.32 = 0.75%, well below 5%.
  - do: pOH = −log₁₀(2.4 × 10⁻³) = 2.62, and pH = 14.00 − 2.62 = 11.38.
    because: Minus the logarithm of [OH⁻] is the pOH, so that comes first.
  a: pH 11.38
  check: (2.4 × 10⁻³)² ÷ 0.32 = 1.8 × 10⁻⁵, and the pH is above 7, as a base must be.
- id: general-chemistry/acids-thermo-electrochem-nuclear/acids-bases-ph-and-weak-equilibria/ladder/rung-3-the-shortcut-fails
  title: 'Rung 3: the shortcut fails'
  q: Find the pH of 0.060 M methylamine, CH₃NH₂, at 25 °C. K_{b} = 4.4 × 10⁻⁴.
  steps:
  - do: 'Shortcut: √{(4.4 × 10⁻⁴)(0.060)} = 5.1 × 10⁻³ M, which is 8.6% of 0.060 M.'
    because: "8.6% is above 5%, so 0.060 − x is not close to 0.060. Drop the shortcut."
  - do: x² + (4.4 × 10⁻⁴)x − 2.64 × 10⁻⁵ = 0.
    because: Multiply K_{b} = [[x²|0.060 − x]] through by 0.060 − x and bring everything to one side.
  - do: x = [[−4.4 × 10⁻⁴ + √{(4.4 × 10⁻⁴)² + 4(2.64 × 10⁻⁵)}|2]] = 4.92 × 10⁻³ M.
    because: Quadratic formula, positive root.
  - do: pOH = 2.31, so pH = 11.69.
    because: x is [OH⁻].
  a: pH 11.69
  check: (4.92 × 10⁻³)² ÷ (0.060 − 0.00492) ≈ 4.4 × 10⁻⁴, the given K_{b}.
- id: general-chemistry/acids-thermo-electrochem-nuclear/acids-bases-ph-and-weak-equilibria/ladder/rung-4-salts-in-water
  title: 'Rung 4: salts in water'
  q: KNO₃, NH₄Br and sodium formate, HCOONa, are each dissolved in water. Say whether each solution is acidic, basic or neutral. Then find the pH of 0.20 M HCOONa at 25 °C. For formic acid K_{a} = 1.8 × 10⁻⁴.
  steps:
  - do: 'KNO₃: neutral. NH₄Br: acidic. HCOONa: basic.'
    because: K⁺, NO₃⁻, Br⁻ and Na⁺ do nothing. NH₄⁺ is the conjugate acid of a weak base, and HCOO⁻ is the conjugate base of a weak acid.
  - do: K_{b} = [[K_{w}|K_{a}]] = [[1.0 × 10⁻¹⁴|1.8 × 10⁻⁴]] = 5.6 × 10⁻¹¹.
    because: For a conjugate pair the two constants multiply to K_{w}.
  - do: x = [OH⁻] = √{(5.6 × 10⁻¹¹)(0.20)} = 3.3 × 10⁻⁶ M.
    because: HCOO⁻ + H₂O ⇌ HCOOH + OH⁻, and x is far below 5% of 0.20 M.
  - do: pOH = 5.48, so pH = 8.52.
    because: −log₁₀[OH⁻] is the pOH.
  a: |-
    KNO₃ neutral, NH₄Br acidic, HCOONa basic
    pH 8.52 for 0.20 M HCOONa
  check: (3.3 × 10⁻⁶)² ÷ 0.20 ≈ 5.4 × 10⁻¹¹, which is K_{b} within rounding. The pH is above 7, as it must be for a basic salt, and only a little, because formate is a very weak base.
- id: general-chemistry/acids-thermo-electrochem-nuclear/acids-bases-ph-and-weak-equilibria/ladder/rung-5-an-acid-with-two-protons
  title: 'Rung 5: an acid with two protons'
  q: 'Carbon dioxide in water, together with the little of it that has turned into H₂CO₃, acts as one weak acid that can lose two protons: K_{a1} = 4.4 × 10⁻⁷ for the first and K_{a2} = 4.7 × 10⁻¹¹ for the second. A sparkling water holds 0.034 M of dissolved carbon dioxide in all. Find the pH and [CO₃²⁻].'
  steps:
  - do: 'First proton: x = [H₃O⁺] = [HCO₃⁻] = √{(4.4 × 10⁻⁷)(0.034)} = 1.22 × 10⁻⁴ M, so pH = 3.91.'
    because: The second constant is about 10,000 times smaller, so the first step makes practically all the hydronium.
  - do: 'Second proton: 4.7 × 10⁻¹¹ = [[ [H₃O⁺][CO₃²⁻] | [HCO₃⁻] ]], so [CO₃²⁻] = 4.7 × 10⁻¹¹ M.'
    because: '[H₃O⁺] and [HCO₃⁻] are equal, so they cancel and leave K_{a2} alone.'
  a: |-
    pH 3.91
    [CO₃²⁻] = 4.7 × 10⁻¹¹ M
  check: The second step adds 4.7 × 10⁻¹¹ M of H₃O⁺ to 1.22 × 10⁻⁴ M, which changes nothing you could measure. Leaving it out of the pH was fair.
```

## Flash cards

```quarry-flash
- id: general-chemistry/acids-thermo-electrochem-nuclear/acids-bases-ph-and-weak-equilibria/flash/how-do-you-get-kb-of
  q: How do you get K_{b} of a conjugate base from K_{a} of its acid?
  a: 'Divide: K_{b} = [[K_{w}|K_{a}]].'
- id: general-chemistry/acids-thermo-electrochem-nuclear/acids-bases-ph-and-weak-equilibria/flash/is-a-solution-of-nh4br-acidic
  q: Is a solution of NH₄Br acidic, basic or neutral?
  a: Acidic. Br⁻ does nothing, and NH₄⁺, the conjugate acid of the weak base NH₃, gives protons to water.
- id: general-chemistry/acids-thermo-electrochem-nuclear/acids-bases-ph-and-weak-equilibria/flash/one-acid-has-pka-3-7-and
  q: One acid has pK_{a} 3.7 and another 4.8. Which is stronger?
  a: The one with pK_{a} 3.7. A smaller pK_{a} means a larger K_{a}.
- id: general-chemistry/acids-thermo-electrochem-nuclear/acids-bases-ph-and-weak-equilibria/flash/when-may-you-not-use-the
  q: When may you not use the shortcut x = √{K_{a} · C}?
  a: When x comes out at 5% of C or more, which calls for the quadratic, or when x is not well above the 10⁻⁷ M that water makes by itself.
```
