---
id: be2f3730-ed48-5f50-ba18-8ad446f8a136
slug: propositional-logic-and-truth-tables
title: Propositional logic and truth tables
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/propositional-and-predicate-logic/propositional-logic-and-truth-tables
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Propositional logic and truth tables

## In plain words

Many everyday rulebooks, from entry badge checks to weather guarantees, build compound yes-or-no conditions from atomic true/false claims using five connectives: negation (~p), conjunction (p ∧ q), disjunction (p ∨ q), implication (p → q), and biconditional (p ↔ q). **Propositional logic** formalizes these truth-functional combinations, and a **truth table** lists all 2^{n} input combinations to test whether two formulas are **logically equivalent** (matching on every row), such as De Morgan's law ~(p ∧ q) ⇔ ~p ∨ ~q.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart LR
      IMP[p -> q] -->|equivalent| DISJ[~p OR q]
      IMP -->|equivalent| CONT[~q -> ~p]
      IMP -.->|NOT equiv| CONV[q -> p]
      CONV -->|equivalent| INV[~p -> ~q]
  title: Implication and its three variants
caption: An implication matches its contrapositive and ~p ∨ q, while converse and inverse pair separately.
```

![Implication and its three variants. p -> q leads to ~p OR q (equivalent), ~q -> ~p (equivalent) and q -> p (NOT equiv, a dashed line). q -> p leads to ~p -> ~q (equivalent).](./assets/diagrams/propositional-logic-and-truth-tables-picture-1.svg)

## Why it works

Natural English hides ambiguity: 'or' sometimes excludes both choices, and 'if' gets tangled with 'only if'. Truth tables remove guesswork by fixing each connective's exact behavior, letting you verify logical identities, rewrite program conditions cleanly, and prove that an implication always matches its contrapositive.

## The rule

An implication p → q is false only when p is True and q is False; p → q ⇔ ~p ∨ q ⇔ ~q → ~p. De Morgan's laws state ~(p ∧ q) ⇔ ~p ∨ ~q and ~(p ∨ q) ⇔ ~p ∧ ~q.

## How to do it

1. Identify each atomic proposition and reserve 2^{n} rows for all combinations of True and False.
2. Evaluate inner parentheses and negations first, then conjunctions (∧), disjunctions (∨), implications (→), and biconditionals (↔); always parenthesize chained implications like (p → q) → r versus p → (q → r), because the two groupings have different truth tables.
3. Classify the final column: all True is a tautology, all False is a contradiction, and mixed entries form a contingency.
4. Compare two columns row by row to confirm logical equivalence (⇔), or transform one formula into the other with equivalence laws.
5. Distinguish p → q from its converse (q → p), inverse (~p → ~q), and equivalent contrapositive (~q → ~p).

## Table

```quarry-table
head:
- p
- q
- ~p
- p ∧ q
- p ∨ q
- p → q
- p ↔ q
rows:
- - T
  - T
  - F
  - T
  - T
  - T
  - T
- - T
  - F
  - F
  - F
  - T
  - F
  - F
- - F
  - T
  - T
  - F
  - T
  - T
  - F
- - F
  - F
  - T
  - F
  - F
  - T
  - T
```

## Worked example

```quarry-example
id: discrete-mathematics/propositional-and-predicate-logic/propositional-logic-and-truth-tables/example
title: Proving ~(p → q) ⇔ p ∧ ~q by equivalence laws
q: Prove that ~(p → q) is logically equivalent to p ∧ ~q without building a truth table.
steps:
- do: Rewrite p → q as ~p ∨ q, turning ~(p → q) into ~(~p ∨ q).
  because: Implication law states p → q ⇔ ~p ∨ q.
- do: Apply De Morgan's law to get ~(~p) ∧ ~q.
  because: Negating a disjunction negates each term and flips ∨ to ∧.
- do: Simplify ~(~p) to p, leaving p ∧ ~q.
  because: Double negation law states ~(~p) ⇔ p.
a: ~(p → q) ⇔ p ∧ ~q
check: 'Check all four rows: ~(p → q) is True only at (p = T, q = F), which is also the only row where p ∧ ~q is True.'
```

## The trap

Assuming that an implication p → q implies its converse q → p, or claiming that p → q is False whenever p is False. When p is False, p → q is always True by definition.

## Other ways to see it

```quarry-ways
- label: As comparing implication with converse and contrapositive
  text: 'Comparing p → q side by side with its contrapositive (~q → ~p) and its converse (q → p) shows why swapping without negating changes meaning: on rows (T, F) and (F, T) the converse flips truth value, whereas the contrapositive matches p → q on all four rows.'
  visual:
    kind: value_rows
    params:
      headings:
      - (p, q)
      - p→q / ~q→~p
      - q → p (conv)
      rows:
      - - (T, T)
        - T / T
        - T
      - - (T, F)
        - F / F
        - T
      - - (F, T)
        - T / T
        - F
      - - (F, F)
        - T / T
        - T
      focus:
      - 2
      - 3
    caption: Rows 2 and 3 separate p → q from its converse (q → p), while p → q and its contrapositive (~q → ~p) agree on every row.
- label: As algebraic rewriting
  text: 'Instead of building a 16-row table for four variables, rewrite step by step using laws: start with ((p ∧ q) ∨ (p ∧ ~q)) ∨ (r ∧ s ∧ ~r). Factor p by distributivity to get p ∧ (q ∨ ~q), and group r ∧ ~r inside r ∧ s ∧ ~r (which is False because r and ~r cannot both be True, making False ∧ s ⇔ False). Then (p ∧ True) ∨ False ⇔ p, collapsing a four-variable expression without evaluating sixteen rows.'
- label: As program condition checks
  text: In software, rejecting an entry when ~(is_member ∧ has_ticket) is identical to rejecting when ~is_member ∨ ~has_ticket. De Morgan's laws let you simplify nested boolean guards without altering any test outcome.
```

## Ways to say and write it

```quarry-forms
words: In plain English, denying 'the door is locked OR the alarm is armed' gives 'the door is not locked AND the alarm is not armed' (De Morgan on OR), and denying 'if the sensor trips, the valve closes' gives 'the sensor trips AND the valve does not close'.
sentence: When a formula has many variables, pushing negations inward with De Morgan's laws and checking whether two expressions reduce to the same simplified form avoids building a large truth table.
math:
- p ↔ q ⇔ (p → q) ∧ (q → p)
- p ∨ (q ∧ r) ⇔ (p ∨ q) ∧ (p ∨ r)
- p ∧ (q ∨ r) ⇔ (p ∧ q) ∨ (p ∧ r)
analogy: A guarantee 'if it rains, I bring an umbrella' breaks only on a rainy day with no umbrella.
```

## Strategy

```quarry-strategy
title: Testing logical equivalence of two formulas
steps:
- Count the distinct variables to decide between a truth table (0 to 3 variables, giving 1, 2, 4, or 8 rows) or algebraic laws (4 or more).
- Replace every p → q with ~p ∨ q and every p ↔ q with (p → q) ∧ (q → p).
- Push negations inward with De Morgan's laws and cancel double negations.
- Compare simplified forms or check whether every row agrees.
flow:
- ask: Are there 3 or fewer variables?
  "yes": Build a truth table of 2^{n} rows and compare both columns row by row.
  "no": Rewrite implications into ~p ∨ q and apply valid equivalence laws (such as De Morgan, double negation, complement, domination, and distributive laws) to derive one formula from the other.
- ask: Did a full truth table or a valid chain of rewrites settle equivalence?
  "yes": Agreement on every truth-table row or a chain of valid equivalence rewrites proves equivalence; a single disagreeing truth assignment disproves it.
  "no": Test candidate assignments to hunt for a counterexample row, or switch to an exhaustive truth table over all 2^{n} rows.
```

## Common mistakes

```quarry-counter
- wrong: The negation of 'If it rains, the ground gets wet' is 'If it does not rain, the ground does not get wet'.
  why: That sentence is the inverse (~p → ~q), which can be True at the same time as the original statement.
  right: 'The negation of p → q is p ∧ ~q: ''It rains and the ground does not get wet.'''
- wrong: When both p and q are True, the disjunction p ∨ q is False because 'or' means 'one or the other, not both'.
  why: 'Logical disjunction (∨) is inclusive OR: it holds whenever at least one of p or q is True, including when both are True.'
  right: True ∨ True evaluates to True; use exclusive OR ((p ∨ q) ∧ ~(p ∧ q)) only when 'both' must be excluded.
```

## Tips

- To check quickly whether a conditional p → q is equivalent to another formula, compare the exact rows where each formula evaluates to False before attempting a longer algebraic derivation.
- When checking a biconditional p ↔ q, treat it as p → q and q → p together: it evaluates to True exactly when p and q share the same truth value (both True or both False).

## Reminders

```quarry-remind
[]
```

## Practice ladder

```quarry-ladder
- id: discrete-mathematics/propositional-and-predicate-logic/propositional-logic-and-truth-tables/ladder/classify-implication-tautology
  title: Checking a tautology
  q: Determine whether (p ∧ q) → p is a tautology, contradiction, or contingency.
  steps:
  - do: Rewrite (p ∧ q) → p as ~(p ∧ q) ∨ p.
    because: Apply the implication law a → b ⇔ ~a ∨ b.
  - do: Apply De Morgan's law to obtain (~p ∨ ~q) ∨ p; reorder to p ∨ (~p ∨ ~q) and regroup to (p ∨ ~p) ∨ ~q.
    because: De Morgan's law rewrites ~(p ∧ q) as ~p ∨ ~q; then OR is commutative (swapping terms preserves truth value, moving p to the front) and associative (regrouping parentheses pairs p with ~p).
  - do: Replace p ∨ ~p with True, giving True ∨ ~q ⇔ True.
    because: The law of excluded middle (complement law) gives p ∨ ~p ⇔ True, and the domination law makes True ∨ ~q equal to True.
  a: Tautology
  check: If p ∧ q is True, then p must be True; so the implication can never hit True → False.
- id: discrete-mathematics/propositional-and-predicate-logic/propositional-logic-and-truth-tables/ladder/contrapositive-vs-converse
  title: Distinguishing converse from contrapositive
  q: Over the domain of integers ℤ, for 'If n is divisible by 4, then n is even', write the converse and contrapositive and state which holds for every integer n.
  steps:
  - do: 'Identify p: ''4 divides n'' and q: ''n is even''.'
    because: Separating hypothesis and conclusion prevents swapping the wrong halves.
  - do: 'Converse (q → p): ''If n is even, then 4 divides n.'' Contrapositive (~q → ~p): ''If n is odd, then 4 does not divide n.'''
    because: Converse swaps p and q; contrapositive both swaps and negates them.
  - do: 'Test n = 6 on the converse: 6 is even, yet 4 does not divide 6, so the converse is False. For the contrapositive, every multiple of 4 has the form 4k = 2(2k) and is therefore even, so no odd integer is divisible by 4, confirming the contrapositive is True for every n ∈ ℤ.'
    because: One counterexample (n = 6) refutes the universal converse, while the contrapositive is logically equivalent to the true original statement.
  a: 'Converse (False): If n is even, then 4 divides n. Contrapositive (True): If n is odd, then 4 does not divide n.'
  check: 'Verify both independently: 6 = 2 · 3 is even while 6 ÷ 4 leaves remainder 2 (converse False), and any odd integer n = 2m + 1 leaves remainder 1 or 3 upon division by 4, never 0 (contrapositive True).'
- id: discrete-mathematics/propositional-and-predicate-logic/propositional-logic-and-truth-tables/ladder/de-morgan-three-way
  title: Negating a three-part condition
  q: Use De Morgan's laws to simplify ~(p ∨ (~q ∧ r)).
  steps:
  - do: 'Apply De Morgan to the outer disjunction: ~p ∧ ~(~q ∧ r).'
    because: Negating an OR produces the AND of the negated parts.
  - do: Apply De Morgan to ~(~q ∧ r) to get ~(~q) ∨ ~r = q ∨ ~r.
    because: First, De Morgan's law negates ~(~q ∧ r) to ~(~q) ∨ ~r; then the double negation law simplifies ~(~q) to q, leaving q ∨ ~r.
  - do: 'Combine results: ~p ∧ (q ∨ ~r).'
    because: Parentheses preserve the grouping around the inner disjunction.
  a: ~p ∧ (q ∨ ~r)
  check: 'Truth-table check across all 8 rows in (p, q, r) order: whenever p = T, all 4 rows evaluate to False on both formulas; when p = F, (F, F, T) gives False on both, while (F, F, F), (F, T, F), and (F, T, T) give True on both, confirming agreement on all 8 assignments.'
```

## Flash cards

```quarry-flash
- id: discrete-mathematics/propositional-and-predicate-logic/propositional-logic-and-truth-tables/flash/only-false-case-of-implication
  q: Under what single truth assignment is p → q False?
  a: When p is True and q is False.
- id: discrete-mathematics/propositional-and-predicate-logic/propositional-logic-and-truth-tables/flash/negation-of-implication
  q: What compound proposition is logically equivalent to ~(p → q)?
  a: p ∧ ~q.
- id: discrete-mathematics/propositional-and-predicate-logic/propositional-logic-and-truth-tables/flash/de-morgan-conjunction
  q: Rewrite ~(p ∧ q) using De Morgan's law.
  a: ~p ∨ ~q.
```
