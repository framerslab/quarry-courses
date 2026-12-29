---
id: "776d545c-dbac-5b1b-89ec-265980abfd38"
slug: overview
title: Logic and Boolean algebra
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/propositional-and-predicate-logic
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - propositional-logic-and-truth-tables
  - predicate-logic-and-quantifiers
  - rules-of-inference-and-deduction
  - boolean-algebra-and-normal-forms
---

# Logic and Boolean algebra

## The story

Discrete mathematics begins with an exact language for statements that are unambiguously true or false. This unit builds propositional connectives, truth tables, and logical equivalences, extends them with predicates and quantifiers over domains, formalizes valid deduction through rules of inference, and finishes with Boolean algebra, normal forms, and universal logic gates.

## In picture-book words

```quarry-eli5
text: |-
  Imagine wiring a hallway light controlled by simple on/off wall switches. Each switch sits in only one of two clear states: closed (true, 1) or open (false, 0). Wiring two switches in series means the light turns on only when both switches are closed, while wiring them in parallel means either switch alone completes the circuit.

  Propositional logic turns everyday claims into exact circuits of true and false values. Instead of guessing whether two complicated rules say the same thing, you test every input combination in a table or rewrite the expression with algebraic laws.

  Predicate logic adds variables and quantifiers so one rule can speak about every item in a collection or claim that at least one matching item exists, giving mathematics and computer science a shared foundation for rigorous reasoning.
visual:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        S1[Switch p] --> AND[p AND q]
        S2[Switch q] --> AND
        AND --> OUT((Lamp ON))
    title: Series switches as logical AND
  caption: Both switches p and q must be true before the AND gate drives the output high.
```

## The plan

```quarry-plan
know:
- 'An implication p → q is false in only one case: when p is true and q is false.'
- 'De Morgan''s laws negate compound claims by flipping the connective: ~(p ∧ q) ⇔ ~p ∨ ~q and ~(p ∨ q) ⇔ ~p ∧ ~q.'
- Negating a universal claim produces an existential counterexample, and negating an existential claim produces a universal denial.
- A propositional argument is valid when every truth assignment making all premises true forces the conclusion to be true; a quantified argument is valid when every interpretation satisfying all premises satisfies the conclusion.
- Every Boolean function can be written in canonical Disjunctive Normal Form (OR of minterms) or canonical Conjunctive Normal Form (AND of maxterms) (while general DNF/CNF terms may omit variables), and every Boolean function of positive arity (at least one input wire) can be built using NAND gates alone.
rebuild:
- 'Contrapositive equivalence: write p → q as ~p ∨ q, swap to q ∨ ~p, and rewrite as ~q → ~p so both tables match on all four rows.'
- 'Building NOT, AND, and OR from NAND: tie inputs together for NOT (p NAND p = ~p), invert NAND for AND, and apply De Morgan''s law for OR.'
sheet:
- 'Implication law: p → q ⇔ ~p ∨ q; contrapositive: p → q ⇔ ~q → ~p.'
- 'De Morgan''s laws: ~(p ∧ q) ⇔ ~p ∨ ~q and ~(p ∨ q) ⇔ ~p ∧ ~q.'
- 'Modus Ponens: from p and p → q, deduce q. Modus Tollens: from ~q and p → q, deduce ~p.'
- 'Boolean absorption: x + xy = x and x(x + y) = x.'
- 'Truth-table rows for n independent Boolean variables: 2^{n}.'
devices:
- Implication breaks only when a true promise delivers a false result.
- 'Push ~ in, flip the connective: pushing negation across AND turns it into OR, and across OR turns it into AND.'
- 'Flip the quantifier, negate the predicate: NOT(for all x, P(x)) becomes there exists x with ~P(x).'
```

## Refreshers

```quarry-refresh
id: discrete-mathematics/propositional-and-predicate-logic/refresh/binary-truth-states
title: Binary truth states
plain: 'A logical statement takes exactly one of two truth values: True (1) or False (0), never both and never neither. Representing truth values as single bits connects logical reasoning directly to digital circuits and conditional checks in code.'
why: Every truth table and Boolean gate relies on two crisp, mutually exclusive states so every combination can be listed completely.
steps:
- 'The problem: decide whether ''7 is prime'' and ''x + 2 = 5'' are propositions.'
- 'Check ''7 is prime'': 7 has only 1 and 7 as positive divisors, so the claim is definitely True.'
- 'Check ''x + 2 = 5'': without a value assigned to x, the sentence has no fixed truth value.'
- Conclude that '7 is prime' is a proposition, whereas 'x + 2 = 5' is an open predicate until x is chosen or quantified.
- 'Check: testing every integer from 2 through 6 confirms none divides 7 evenly, so ''7 is prime'' is a True proposition by definition; for ''x + 2 = 5'', x = 3 gives True (3 + 2 = 5) while x = 0 gives False (0 + 2 ≠ 5), confirming it is an open predicate.'
tryit:
- id: discrete-mathematics/propositional-and-predicate-logic/refresh/binary-truth-states/try/is-question-a-proposition
  q: Is 'What time does the train leave?' a proposition?
  a: No, because a question is neither true nor false.
- id: discrete-mathematics/propositional-and-predicate-logic/refresh/binary-truth-states/try/count-rows-for-three-vars
  q: How many truth assignments exist for three independent atomic propositional variables p, q, and r?
  a: "2³ = 8 distinct combinations of True and False."
counter:
- wrong: A false mathematical claim like '2 + 2 = 5' is not a proposition.
  why: Being false means the statement has a definite truth value (False), which qualifies it as a proposition.
  right: '''2 + 2 = 5'' is a false proposition.'
tips:
- Commands, questions, and expressions with unbound variables are not propositions.
- With n independent variables, expect 2^{n} rows in a complete truth table.
visual:
  kind: bit_tickets
  params:
    width: 3
  caption: Three binary variables generate 2³ = 8 complete truth-value combinations.
```

```quarry-refresh
id: discrete-mathematics/propositional-and-predicate-logic/refresh/evaluating-compound-conditions
title: Evaluating compound conditions
plain: 'Compound conditions combine smaller propositions using three rules: NOT (~p) flips True and False, AND (p ∧ q) is True only when both parts are True, and inclusive OR (p ∨ q) is True whenever at least one part is True. Precedence runs parentheses first, then NOT, then AND, then OR, so every expression evaluates to one definite truth value.'
why: Misreading operator precedence can change a condition's truth value (flipping True to False or False to True) in both formal proofs and program branch checks.
steps:
- 'The problem: evaluate ~p ∧ (q ∨ r) when p = False, q = False, r = True.'
- 'Evaluate inside parentheses first: q ∨ r = False ∨ True = True (inclusive OR is True when at least one input is True).'
- 'Apply NOT to p: ~p = ~False = True (NOT flips False to True).'
- 'Combine with AND: True ∧ True = True (AND is True when both inputs are True).'
- 'Check against the assignment (p = F, q = F, r = T): p = False makes ~p = True and r = True makes q ∨ r = True regardless of q, so both inputs to the outer AND are True and the full expression is True.'
tryit:
- id: discrete-mathematics/propositional-and-predicate-logic/refresh/evaluating-compound-conditions/try/negate-and-compare
  q: Evaluate ~(True ∧ False) ∨ False.
  a: True, because True ∧ False is False, its negation is True, and True ∨ False is True.
- id: discrete-mathematics/propositional-and-predicate-logic/refresh/evaluating-compound-conditions/try/precedence-not-and-or
  q: How does operator precedence parenthesize ~p ∨ q ∧ r?
  a: (~p) ∨ (q ∧ r), because precedence groups negation tightest, then conjunction, then disjunction (without mandating which grouped subexpression is evaluated first once truth values are assigned).
counter:
- wrong: In ~(p ∧ q), negate p first and then combine with q.
  why: Parentheses wrap the whole conjunction, so p ∧ q must finish before ~ flips the outcome.
  right: Evaluate p ∧ q inside the parentheses first, or apply De Morgan's law to get ~p ∨ ~q.
tips:
- Use parentheses whenever mixing AND, OR, and implication so readers never have to guess precedence.
- 'Short-circuit check: an AND with any False factor is False; an OR with any True term is True.'
visual:
  kind: stage_tiles
  params:
    stages:
    - - Inside ( )
      - F ∨ T = T
    - - Negate p
      - ~F = T
    - - Combine AND
      - T ∧ T = T
  caption: Evaluating ~p ∧ (q ∨ r) step by step for p = F, q = F, r = T yields True.
```

## Vocabulary

```quarry-vocab
- id: discrete-mathematics/propositional-and-predicate-logic/term/proposition
  term: proposition
  pronunciation: prop-uh-ZISH-un
  plain: A declarative sentence that is unambiguously either True or False, never both.
  like: A locked binary switch that sits firmly at 1 or 0 with no middle position.
  example: '''11 is prime'' is a true proposition; ''4 > 9'' is a false proposition.'
  visual:
    kind: bit_keys
    params:
      meanings:
      - "False"
      - "True"
      example_bits: "101"
    caption: 'Each bit holds one of two truth states: Key A reads 0 as False and 1 as True, while Key B reverses the convention (0 = True, 1 = False) to show that the two distinct states matter rather than the label choice.'
- id: discrete-mathematics/propositional-and-predicate-logic/term/tautology
  term: tautology
  pronunciation: taw-TOL-uh-jee
  plain: Any propositional formula that evaluates to True under every truth assignment (including the constant True when included in the language).
  like: A weather bet covering both 'it rains' and 'it does not rain' so it wins no matter what.
  example: p ∨ ~p is a tautology because either p or its negation is true on every row.
  visual:
    kind: value_rows
    params:
      headings:
      - p
      - ~p
      - p ∨ ~p
      rows:
      - - T
        - F
        - T
      - - F
        - T
        - T
      focus:
      - 1
      - 2
    caption: Every row of p ∨ ~p evaluates to True, making it a tautology.
- id: discrete-mathematics/propositional-and-predicate-logic/term/predicate
  term: predicate
  pronunciation: PRED-ih-kit
  plain: A statement template P(x) containing one or more variables that becomes a proposition once values are supplied or quantified.
  like: A test function returning True or False once you pass an input argument.
  example: 'P(n): ''n is divisible by 3'' becomes True for n = 9 and False for n = 10.'
  visual:
    kind: machine
    params:
      input: n = 9
      rule: 'P(n): 3 divides n'
      output: "True"
    caption: Supplying a domain value turns a predicate template into a definite truth value.
- id: discrete-mathematics/propositional-and-predicate-logic/term/quantifier
  term: quantifier
  pronunciation: KWON-tuh-fy-er
  plain: 'A logical symbol stating how many elements of a domain satisfy a predicate: all of them (universal ∀) or at least one (existential ∃).'
  like: Checking whether every seat in a row is taken versus whether any single seat is free.
  example: ∀x ∈ ℝ, x² ≥ 0 claims every real square is nonnegative.
  visual:
    kind: predicate_slots
    params:
      slots:
      - true
      - true
      - false
      - true
    caption: One open slot makes 'at least one slot is open' true and 'every slot is occupied' false.
- id: discrete-mathematics/propositional-and-predicate-logic/term/modus-ponens
  term: modus ponens
  pronunciation: MOH-dus POH-nenz
  plain: The deduction rule stating that if p is true and p → q is true, then q must be true.
  like: Crossing a bridge once you confirm both that the bridge stands and you are at its entrance.
  example: From 'n is divisible by 6' and 'if 6 divides n then 3 divides n', deduce '3 divides n'.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart LR
          P[p is True] --> MP[Modus Ponens]
          IMP[p -> q is True] --> MP
          MP ==> Q((q is True))
      title: Modus ponens
    caption: Confirming the hypothesis p alongside p → q deductively forces conclusion q.
- id: discrete-mathematics/propositional-and-predicate-logic/term/minterm
  term: minterm
  pronunciation: MIN-term
  plain: A Boolean product (AND) containing every input variable either plain or complemented so it equals 1 on exactly one truth-table row.
  like: A unique barcode matching one exact row of switches and returning 0 on every other row.
  example: For inputs (x, y) = (1, 0), the matching minterm is x · ~y.
  visual:
    kind: value_rows
    params:
      headings:
      - x
      - "y"
      - x · ~y
      rows:
      - - "0"
        - "0"
        - "0"
      - - "0"
        - "1"
        - "0"
      - - "1"
        - "0"
        - "1"
      - - "1"
        - "1"
        - "0"
      focus:
      - 3
    caption: The minterm x · ~y equals 1 on row (1, 0) and 0 on all three remaining rows.
```
