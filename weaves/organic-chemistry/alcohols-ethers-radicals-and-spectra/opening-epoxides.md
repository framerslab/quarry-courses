---
id: e0fe0cfc-8c4d-58cb-b130-d89ea3f287a8
slug: opening-epoxides
title: Open an epoxide from the right side
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: organic-chemistry/alcohols-ethers-radicals-and-spectra/opening-epoxides
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Open an epoxide from the right side

## In plain words

An epoxide is a ring of two carbons and one oxygen, bent as tight as the arm of a mousetrap. A nucleophile sets it off. It attacks one of the two carbons from the side away from the oxygen, that C−O bond breaks, and the ring springs open. One carbon now holds the nucleophile, and the other holds the oxygen, which ends as an OH. Which of the two carbons is attacked? That depends on acid. A strong nucleophile with no acid takes the less crowded carbon. With acid, a weak nucleophile such as water or an alcohol goes to a tertiary carbon if the ring has one, or to a carbon next to a benzene ring. Either way, the nucleophile and the OH end on opposite faces.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      A[Epoxide] -->|no acid| B[strong Nu]
      A -->|with acid| C[H₂O, ROH or HX]
      B --> D[less crowded C]
      C --> E[tertiary or benzylic C]
  title: Which carbon is attacked?
caption: Nu is the nucleophile. Ask first whether acid is present. Without it, room decides. With it, a tertiary or benzylic carbon wins, if the ring has one. If not, and its two carbons are not alike, a mixture is common.
```

![Which carbon is attacked? Epoxide leads to strong Nu (no acid) and H₂O, ROH or HX (with acid). strong Nu leads to less crowded C. H₂O, ROH or HX leads to tertiary or benzylic C.](./assets/diagrams/opening-epoxides-picture-1.svg)

## Why it works

An alkoxide is a poor leaving group, and an ordinary ether does not give one up to a nucleophile. Here the strain that is let go pays for it, so the attack is a plain SN2, and SN2 goes where there is room. Acid changes the balance. An oxygen with an extra H⁺ pulls hard on both C−O bonds. The bond to a tertiary carbon stretches most, because that carbon bears a partial positive charge best, and even a weak nucleophile is drawn to it. The oxygen covers its own side of the ring until the bond is broken, so in both cases the attack comes from the other side.

## The rule

Strong nucleophile, no acid (HO⁻, RO⁻, RS⁻, N₃⁻, CN⁻, NH₃): attack at the less substituted carbon. Acid with H₂O or ROH, or a strong acid HX: attack at a tertiary or benzylic carbon if there is one. Between a primary and a secondary carbon, acid often gives a mixture. In these openings the nucleophile and the OH end anti, which means trans on a ring. A few epoxides open through a free cation in strong acid, and those can lose the pattern. The product has the nucleophile and the OH on neighboring carbons.

## How to do it

1. Look for acid: H⁺, H₂SO₄ or HX over the arrow, or a strong nucleophile with no acid.
2. Give each ring carbon its class.
3. No acid: mark the less crowded carbon. Acid: mark the tertiary or benzylic one. With acid and no such carbon, attack at both is common.
4. Draw the nucleophile on the marked carbon, on the face away from the oxygen. Leave the oxygen on the other carbon as OH.
5. Check that the two groups are on neighboring carbons and anti.

## Worked example

```quarry-example
id: organic-chemistry/alcohols-ethers-radicals-and-spectra/opening-epoxides/example
title: One epoxide, two products
q: "2-Ethyl-2-methyloxirane has one ring carbon that holds an ethyl and a methyl group, and one that is CH₂. What forms (a) with sodium methanethiolate, CH₃S⁻ Na⁺, followed by water, and (b) with ethanol and a trace of H₂SO₄?"
visual:
  kind: smiles
  params:
    smiles: CCC1(C)CO1
    formula: C5H10O
    name: "2-Ethyl-2-methyloxirane"
  caption: One ring carbon holds two carbon groups. The other is a CH₂.
  given: true
steps:
- do: (a) CH₃S⁻ is a strong nucleophile and there is no acid, so it attacks the CH₂.
  because: The other ring carbon is tertiary and closed to a plain SN2.
- do: 'The oxygen stays on the tertiary carbon, and water gives it an H: CH₃S−CH₂−C(OH)(CH₃)−CH₂CH₃.'
  because: The C−O bond that broke is the one to the CH₂.
- do: (b) The acid puts an H⁺ on the ring oxygen, and ethanol attacks the tertiary carbon.
  because: Ethanol is a weak nucleophile, and the tertiary carbon carries most of the positive charge.
- do: 'The ethanol loses its extra H⁺: HO−CH₂−C(OCH₂CH₃)(CH₃)−CH₂CH₃.'
  because: Losing it gives the acid back, so a trace of acid is enough.
a: |-
  (a) 2-Methyl-1-(methylsulfanyl)butan-2-ol, with S on the CH₂ carbon
  (b) 2-Ethoxy-2-methylbutan-1-ol, with the ethoxy group on the tertiary carbon
check: Add the formulas. (a) C₅H₁₀O + CH₄S = C₆H₁₄OS. (b) C₅H₁₀O + C₂H₆O = C₇H₁₆O₂. The products drawn have these formulas, and in each one the new group and the OH are on neighboring carbons.
```

## The trap

Choosing the less crowded carbon by habit when acid is present. Look over the arrow first. If there is H⁺ and a tertiary carbon in the ring, the new group goes on the tertiary carbon.

## Other ways to see it

```quarry-ways
- label: As two different questions
  text: Without acid the nucleophile asks where there is room. With acid it asks which carbon is hungrier for electrons. The first answer is the carbon with fewer groups. The second is the carbon that would make the steadier cation.
- label: With the angle
  text: The three atoms sit at the corners of a triangle, so the angles add up to 180° and each is about 60°. An sp³ atom prefers about 109.5°. Each angle of the ring is squeezed by some 50°, and that stored strain is what an ordinary ether lacks.
  visual:
    kind: smiles
    params:
      smiles: C1CO1
      formula: C2H4O
      name: Oxirane, the smallest epoxide
    caption: 'Three atoms in a ring: two CH₂ groups and an oxygen.'
```

## Common mistakes

```quarry-counter
- wrong: With acid, the nucleophile always ends on the more substituted carbon.
  why: A secondary carbon bears a partial positive charge only a little better than a primary one, and it is more crowded. The two effects pull in opposite directions.
  right: 'A tertiary or benzylic carbon wins clearly. Between a primary and a secondary carbon there is a mixture: 2-methyloxirane and HCl give mainly 1-chloropropan-2-ol, with Cl on the CH₂.'
- wrong: In acid the ring opens to a free cation, so the nucleophile can come from both faces.
  why: The C−O bond is stretched, not gone, when the nucleophile arrives. The oxygen covers one face until then.
  right: Expect anti opening on a ring in acid as well as in base.
```

## Tips

- No acid: room decides. Acid: charge decides.
- On a ring, a peroxy acid and then water with acid turn an alkene into the trans diol, and OsO₄ gives the cis diol.
- All of this is for paper. Many of the substances in this lesson are hazardous, and not all of them are named here. Sodium hydroxide, sodium alkoxides and sodium thiolates burn skin and eyes. Oxirane is a gas that burns and explodes readily, is a poison and causes cancer. OsO₄ is a poison that evaporates and harms eyes and lungs, peroxy acids can explode, and sodium azide and sodium cyanide are strong poisons.

## Reminders

```quarry-remind
- skill: Syn and anti additions, and ozonolysis
  text: A peroxy acid, RCO₃H, turns an alkene into an epoxide in one syn step. Two groups that were cis on the C=C are cis on the epoxide.
- skill: Carbocation stability and shifts
  text: Tertiary and benzylic carbons bear a positive charge best. The same order works for the partial charge in a protonated epoxide.
```

## Practice ladder

```quarry-ladder
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/opening-epoxides/ladder/rung-1-two-equal-carbons
  title: 'Rung 1: two equal carbons'
  q: Oxirane, a ring of two CH₂ groups and an oxygen, reacts with one molecule of ammonia, NH₃. What is the product?
  steps:
  - do: The nitrogen attacks one CH₂, and the C−O bond of that carbon breaks.
    because: The two carbons are alike, so either one will do.
  - do: 'An H⁺ moves from nitrogen to oxygen: H₂N−CH₂CH₂−OH.'
    because: After the attack N has a positive charge and O a negative one.
  a: "2-Aminoethanol, H₂N−CH₂CH₂−OH"
  check: C₂H₄O + NH₃ = C₂H₇NO. The product has 2 + 4 + 1 = 7 hydrogens.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/opening-epoxides/ladder/rung-2-on-a-ring
  title: 'Rung 2: on a ring'
  q: The epoxide of cyclopentene reacts with sodium azide, NaN₃, and then with water. Is the product cis or trans, and is it one mirror-image form or both?
  steps:
  - do: Azide attacks one of the two ring carbons from the face away from the oxygen.
    because: It is an SN2 attack, and the oxygen covers the other face.
  - do: The N₃ and the OH are on opposite faces, so the product is trans.
    because: The oxygen stays on the face where it was.
  - do: Attack at the one carbon gives one mirror-image form, and attack at the other gives the other form, in equal amounts.
    because: The two carbons of this epoxide are mirror images of each other.
  a: trans-2-Azidocyclopentan-1-ol, both mirror-image forms in equal amounts
  check: The oxygen never leaves its face, and N₃ came from the other one, so cis is ruled out. The epoxide has a mirror plane and cannot turn plane-polarized light, and neither can the 50 to 50 product.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/opening-epoxides/ladder/rung-3-a-marked-oxygen
  title: 'Rung 3: a marked oxygen'
  q: "2-Phenyloxirane has a CH₂ and a CH that holds a benzene ring. It is opened in water with a little acid. All the oxygen in the water is the heavy isotope ¹⁸O. Which carbon of the diol, C₆H₅−CH(OH)−CH₂−OH, ends up with most of the ¹⁸O?"
  steps:
  - do: With acid present, the oxygen of the ring takes an H⁺ and both C−O bonds loosen.
    because: This is the acid path.
  - do: Water attacks the CH next to the benzene ring.
    because: The ring shares the positive charge, so that carbon carries most of it.
  - do: The ring oxygen, which is ordinary ¹⁶O, stays on the CH₂.
    because: Only the bond to the CH was broken.
  a: The CH next to the benzene ring
  check: Follow both oxygens. The one from water, ¹⁸O, made the new bond, and it made it to the CH. The one that was in the ring, ¹⁶O, kept its bond to the CH₂. If water had gone to the CH₂, the two labels would sit the other way round.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/opening-epoxides/ladder/rung-4-close-the-ring-again
  title: 'Rung 4: close the ring again'
  q: In base, trans-2-bromocyclohexan-1-ol turns into the epoxide of cyclohexene. Its cis isomer does not. Why?
  steps:
  - do: Base takes the H⁺ of the OH, and the oxygen attacks the neighboring carbon, which holds Br.
    because: This is a Williamson ether synthesis inside one molecule.
  - do: The attack has to come from the side opposite Br.
    because: SN2 works from behind the leaving group.
  - do: In the trans isomer the O and the Br are on opposite faces of the ring. In the cis isomer they are on the same face.
    because: That is what trans and cis mean on a ring.
  a: Only in the trans isomer can the oxygen reach the back of the C−Br bond.
  check: Run it the other way. HBr opens the epoxide of cyclohexene to the trans bromo alcohol, never to the cis one, because opening is anti as well.
```

## Flash cards

```quarry-flash
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/opening-epoxides/flash/an-epoxide-meets-a-strong-nucleophile
  q: An epoxide meets a strong nucleophile and no acid. Which carbon is attacked?
  a: The less crowded one. The attack is a plain SN2, and SN2 goes where there is room.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/opening-epoxides/flash/an-epoxide-with-a-tertiary-carbon
  q: An epoxide with a tertiary carbon meets methanol and acid. Which carbon is attacked?
  a: The tertiary one, because that carbon bears a partial positive charge best.
- id: organic-chemistry/alcohols-ethers-radicals-and-spectra/opening-epoxides/flash/how-do-the-nucleophile-and-the
  q: How do the nucleophile and the OH end up on a ring?
  a: Trans, on opposite faces, in the ordinary openings with acid or without it.
```
