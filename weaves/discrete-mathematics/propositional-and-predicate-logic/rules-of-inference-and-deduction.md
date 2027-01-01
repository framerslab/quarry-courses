---
id: "27d5ceb9-f055-55d4-9620-ca5c336089ae"
slug: rules-of-inference-and-deduction
title: Rules of inference and deduction
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/propositional-and-predicate-logic/rules-of-inference-and-deduction
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Rules of inference and deduction

## In plain words

A careful legal or engineering argument links accepted facts to a conclusion through steps that preserve truth. A **rule of inference** is a formal pattern for deriving a conclusion from premises; a sound rule guarantees that whenever its premises are true, its conclusion is true. A propositional argument is **valid** when no truth assignment makes all premises True while the conclusion is False, and a quantified argument on closed sentences (formulas where every variable is bound by a quantifier) is valid when every interpretation (choice of domain together with predicate meanings) making all premises True also makes the conclusion True. Core rules such as **modus ponens**, **modus tollens**, **disjunctive syllogism**, and **resolution** chain premises into formal deductions.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart TD
      P1[Premise 1: p -> q] --> MT[Modus Tollens]
      P2[Premise 2: ~q] --> MT
      MT --> D1[Step 4: ~p]
      P3[Premise 3: p OR r] --> DS[Disjunctive Syll.]
      D1 --> DS
      DS ==> C((Step 5: r))
  title: Formal deduction chain
caption: Modus tollens produces ~p, which combines with p ∨ r via disjunctive syllogism to force r.
```

![Formal deduction chain. Premise 1: p -> q leads to Modus Tollens. Modus Tollens leads to Step 4: ~p. Premise 2: ~q leads to Modus Tollens. Step 4: ~p leads to Disjunctive Syll. Premise 3: p OR r leads to Disjunctive Syll. Disjunctive Syll. leads to Step 5: r (a heavy line). Step 5: r stands in a circle.](./assets/diagrams/rules-of-inference-and-deduction-picture-1.svg)

## Why it works

Truth tables grow exponentially as distinct variables multiply: n independent propositional variables require 2^{n} rows (so ten distinct variables require 1,024 rows). Rules of inference let mathematicians and automated theorem provers justify conclusions in a handful of modular steps where every single step is already guaranteed valid.

## The rule

A propositional argument with premises P₁, ..., Pₙ and conclusion C is valid if and only if (P₁ ∧ ... ∧ Pₙ) → C is a tautology. To disprove a quantified argument such as '∃x P(x), therefore ∀x P(x)', choose a concrete domain and predicate meaning making every premise True and C False (for instance, domain {1, 2} with P(x): 'x is even' makes ∃x P(x) True at 2 while ∀x P(x) fails at 1). To prove an argument valid, chain verified inference rules (including the core patterns in the reference table below alongside standard rules such as conjunction introduction and simplification) and logical equivalences from the premises to C.

## How to do it

1. Translate each English premise and the target conclusion into symbolic statements.
2. List the given premises as numbered lines in a two-column derivation (Statement | Justification).
3. Apply rules of inference or logical equivalences to derive intermediate facts that move closer to the conclusion.
4. For quantified premises, apply Universal Instantiation to specialize ∀x P(x) to a domain element c, or open a subderivation via Existential Instantiation assuming P(c) for a fresh witness name c from ∃x P(x); use c only inside that subderivation, derive a formula without c, and discharge the temporary assumption P(c) when carrying that conclusion out.
5. Verify that no step commits a fallacy such as affirming the consequent or denying the antecedent.

## Table

```quarry-table
head:
- Rule name
- Premises
- Conclusion
- Role in proofs
rows:
- - Modus Ponens
  - p, p → q
  - q
  - Forward step from hypothesis
- - Modus Tollens
  - ~q, p → q
  - ~p
  - Backward step from false result
- - Hypothetical Syllogism
  - p → q, q → r
  - p → r
  - Chain two implications
- - Disjunctive Syllogism
  - p ∨ q, ~p
  - q
  - Eliminate one branch of OR
- - Resolution
  - p ∨ q, ~p ∨ r
  - q ∨ r
  - Cancel complementary literals
- - Universal Instantiation
  - ∀x P(x), c ∈ D
  - P(c)
  - Apply general rule to element c
```

## Worked example

```quarry-example
id: discrete-mathematics/propositional-and-predicate-logic/rules-of-inference-and-deduction/example
title: Multi-step deduction from four premises
q: Given premises (1) ~p ∧ q, (2) r → p, (3) ~r → s, and (4) s → t, deduce t.
steps:
- do: From (1) ~p ∧ q, deduce (5) ~p.
  because: Simplification extracts either conjunct from an AND premise.
- do: From (2) r → p and (5) ~p, deduce (6) ~r.
  because: Modus tollens infers ~r when the consequent p is false.
- do: From (3) ~r → s and (6) ~r, deduce (7) s.
  because: Modus ponens infers s from ~r and ~r → s.
- do: From (4) s → t and (7) s, deduce (8) t.
  because: Modus ponens finishes the chain from s to t.
a: t is validly deduced.
check: Premise (1), ~p ∧ q, uniquely forces p = F and q = T in every assignment satisfying the premises; then (2) r → p forces r = F, (3) ~r → s forces s = T, and (4) s → t forces t = T, so no assignment makes all premises True while t is False.
```

## The trap

Confusing modus tollens (~q and p → q ⇒ ~p) with the invalid fallacy of denying the antecedent (~p and p → q ⇒ ~q). A false hypothesis tells you nothing about q.

## Other ways to see it

```quarry-ways
- label: As numbered deduction stages
  text: In a numbered deduction, premise lines are marked as premises and each inferred line cites its rule and any earlier lines it uses, making the argument mechanically checkable line by line.
  visual:
    kind: stage_tiles
    params:
      stages:
      - - "1. Premise"
        - a ∧ ~b
      - - "2. Premise"
        - a → c
      - - "3. Simp (1)"
        - a
      - - "4. MP (3, 2)"
        - c
    caption: Premise lines 1 and 2 are labeled as premises; line 3 cites Simplification on line 1, and line 4 cites Modus Ponens on lines 3 and 2 to deduce c.
- label: As validity versus soundness
  text: 'Validity checks the structure alone: ''If pigs fly then 2 + 2 = 5; pigs fly; therefore 2 + 2 = 5'' is valid (using modus ponens) yet unsound as an argument because a premise is false. Notice the distinction: a sound rule preserves truth in each step, whereas a sound argument is both valid and built from true premises.'
```

## Ways to say and write it

```quarry-forms
words: 'Run two separate checks on any argument: first test validity by trying to find an assignment (or domain and predicate meanings) with all premises True and the conclusion False; then test soundness by checking whether the premises actually hold.'
sentence: Propositional inference rules correspond to tautologies linking premises to their conclusion, whereas quantified rules such as universal instantiation rely on domain and quantifier semantics rather than propositional tautologies alone.
math:
- (p ∧ (p → q)) → q
- (~q ∧ (p → q)) → ~p
- ((p ∨ q) ∧ (~p ∨ r)) → (q ∨ r)
analogy: 'Valid inference rules are leak-proof pipes: if clean truth enters every inlet, only truth can emerge at the outlet.'
```

## Strategy

```quarry-strategy
title: Constructing a multi-step deduction
steps:
- Scan for standalone literals (an atomic proposition like p or the negation of an atom like ~q) that can unlock implications via modus ponens or modus tollens.
- Split conjunction premises (a ∧ b) using Simplification to expose usable pieces.
- 'Work backward from the goal: ask which rule produces the conclusion''s shape.'
- Cite the exact rule and line numbers beside every new line.
flow:
- ask: Do you have p → q and either p or ~q?
  "yes": Apply modus ponens (from p) or modus tollens (from ~q) immediately.
  "no": Check for hypothetical syllogism (chaining arrows) or rewrite an implication as ~p ∨ q for resolution.
```

## Common mistakes

```quarry-counter
- wrong: If it rains the street is wet; it did not rain; therefore the street is dry.
  why: Denying the antecedent (~p) ignores other causes like a street sweeper; when p = F and q = T, both premises are True while ~q is False.
  right: Combining the conditional premise 'if it rains, the street is wet' (p → q) with 'the street is NOT wet' (~q) lets modus tollens validly deduce that it did not rain (~p).
```

## Tips

- To test if an argument is invalid, try setting the conclusion to False first and see whether all premises can stay True.
- Worked scope example for Existential Instantiation: from ∃x (Even(x) ∧ Prime(x)) and ∀x (Even(x) → DivByTwo(x)), introduce a fresh witness c with Even(c) ∧ Prime(c), deduce DivByTwo(c), and apply Existential Generalization (which infers ∃x P(x) from P(c)) to conclude ∃x DivByTwo(x) so the temporary name c never escapes into the final conclusion.

## Reminders

```quarry-remind
- skill: Propositional logic and truth tables
  text: An implication p → q is false only when p is true and q is false, which justifies both modus ponens and modus tollens.
- skill: Predicate logic and quantifiers
  text: A universal statement ∀x P(x) asserts that P(x) holds for every element in the domain, which justifies the Universal Instantiation rule introduced in this lesson.
```

## Practice ladder

```quarry-ladder
- id: discrete-mathematics/propositional-and-predicate-logic/rules-of-inference-and-deduction/ladder/spotting-affirming-the-consequent
  title: Spotting affirming the consequent
  q: 'Is the argument ''Premises: p → q and q; Conclusion: p'' valid? Prove your answer.'
  steps:
  - do: Search for a truth assignment that makes all premises True and the conclusion False.
    because: One counterexample row disproves validity.
  - do: 'Choose p = False and q = True: p → q = (F → T) = True, q = True, yet conclusion p = False.'
    because: This assignment satisfies every premise while making the conclusion False.
  a: Invalid (fallacy of affirming the consequent)
  check: The formula ((p → q) ∧ q) → p evaluates to (T ∧ T) → F = F when p = F and q = T.
- id: discrete-mathematics/propositional-and-predicate-logic/rules-of-inference-and-deduction/ladder/applying-resolution
  title: Applying the resolution rule
  q: From premises (~p ∨ q) and (p ∨ r) and ~r, deduce q.
  steps:
  - do: Apply resolution to (~p ∨ q) and (p ∨ r) to cancel p and ~p, yielding q ∨ r.
    because: Each premise is an OR of literals; resolution drops the complementary pair (p and ~p) and joins the remaining literals (q and r) with OR.
  - do: Combine q ∨ r with ~r using disjunctive syllogism to obtain q.
    because: Eliminating the false disjunct r forces q to be True.
  a: q
  check: With r = F, (p ∨ r) forces p = T, and then (~p ∨ q) becomes (F ∨ q), forcing q = T.
- id: discrete-mathematics/propositional-and-predicate-logic/rules-of-inference-and-deduction/ladder/universal-modus-ponens
  title: Universal instantiation with modus ponens
  q: Given '∀n ∈ ℤ (MultipleOfSix(n) → Even(n))' and 'MultipleOfSix(18)', deduce 'Even(18)'.
  steps:
  - do: 'Apply Universal Instantiation to the first premise with n = 18: MultipleOfSix(18) → Even(18).'
    because: A universal claim over ℤ holds for every specific integer in the domain.
  - do: Apply Modus Ponens to MultipleOfSix(18) and MultipleOfSix(18) → Even(18) to deduce Even(18).
    because: The hypothesis holds for 18, forcing the conclusion for 18.
  a: Even(18)
  check: If Even(18) were False while MultipleOfSix(18) were True, then MultipleOfSix(18) → Even(18) would be False and 18 would falsify the universal premise ∀n ∈ ℤ (MultipleOfSix(n) → Even(n)).
```

## Flash cards

```quarry-flash
- id: discrete-mathematics/propositional-and-predicate-logic/rules-of-inference-and-deduction/flash/modus-tollens-pattern
  q: What conclusion does modus tollens draw from p → q and ~q?
  a: ~p.
- id: discrete-mathematics/propositional-and-predicate-logic/rules-of-inference-and-deduction/flash/name-fallacy-from-q
  q: What fallacy claims p from p → q and q?
  a: Affirming the consequent.
- id: discrete-mathematics/propositional-and-predicate-logic/rules-of-inference-and-deduction/flash/resolution-conclusion
  q: What does resolution deduce from (p ∨ q) and (~p ∨ r)?
  a: q ∨ r.
- id: discrete-mathematics/propositional-and-predicate-logic/rules-of-inference-and-deduction/flash/rule-of-inference
  q: rule of inference
  a: a formal pattern for deriving a conclusion from premises; a sound rule guarantees that whenever its premises are true, its conclusion is true.
```
