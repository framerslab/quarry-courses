---
id: cb47a1d5-1159-55cc-b1c2-b11af3d6eb35
slug: boolean-algebra-and-normal-forms
title: Boolean algebra and normal forms
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/propositional-and-predicate-logic/boolean-algebra-and-normal-forms
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Boolean algebra and normal forms

## In plain words

Picture a bank of binary toggle switches where each wire carries 0 (off) or 1 (on) and circuits combine switches with three basic rules: sum (+ for OR), product (· for AND), and complement (~x for NOT). **Boolean algebra** formalizes these operations on {0, 1}. Each switch or its negation (such as x or ~x) is called a literal: **Disjunctive Normal Form (DNF)** joins products of literals with OR (like x · ~y + y), and **Conjunctive Normal Form (CNF)** joins sums of literals with AND. When every product lists all input variables to match one 1-row (a minterm), OR-ing them yields canonical DNF; when every sum lists all variables to block one 0-row (a maxterm), AND-ing them yields canonical CNF. Every Boolean function with at least one input variable (positive arity) can be implemented using **NAND**, defined by x NAND y = ~(x · y), or **NOR**, defined by x NOR y = ~(x + y), alone.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    flowchart LR
      X[Input x] --> N1[NAND x,x]
      Y[Input y] --> N2[NAND y,y]
      N1 -->|~x| N3[NAND]
      N2 -->|~y| N3
      N3 ==> OUT((x OR y))
  title: OR built from three NAND gates
caption: Three NAND gates compute ~(~x · ~y) = x + y, implementing NOT on each input wire and OR at the output.
```

![OR built from three NAND gates. Input x leads to NAND x,x. NAND x,x leads to NAND (~x). Input y leads to NAND y,y. NAND y,y leads to NAND (~y). NAND leads to x OR y (a heavy line). x OR y stands in a circle.](./assets/diagrams/boolean-algebra-and-normal-forms-picture-1.svg)

## Why it works

Every processor ALU, hardware decoder, and SAT solver runs on Boolean algebra. Normal forms guarantee that any truth table translates mechanically into a working gate circuit, algebraic laws shrink gate count, and functional completeness explains why factories can build entire chips from one repeated gate type.

## The rule

Build canonical DNF by OR-ing one minterm per row where f = 1 (empty OR is 0 for the all-zero function) and canonical CNF by AND-ing one maxterm per row where f = 0 (empty AND is 1 for the all-one function); for zero input variables, the single row has empty product 1 as its minterm and empty sum 0 as its maxterm. For all positive-arity Boolean functions (with constants obtained from any input via x + ~x = 1 and x · ~x = 0), NAND alone expresses NOT, AND, and OR, and NOR alone expresses all three, making {NAND} and {NOR} each functionally complete.

## How to do it

1. Write out the target Boolean function's truth table over all 2^{n} bit inputs.
2. To form each DNF minterm on a 1-row, write x when the variable's bit is 1 and ~x when its bit is 0, then multiply (AND) all n literals so the product equals 1 only on that row.
3. To form each CNF maxterm on a 0-row, reverse the sign rule: write x when its bit is 0 and ~x when its bit is 1, then sum (OR) all n literals so the sum equals 0 only on that row.
4. Write products either with a dot or by juxtaposition (complement binds tighter than product, so ~xy means (~x) · y), then simplify redundant literals using x + ~x = 1, x · ~x = 0, x + xy = x (absorption), and x + ~xy = x + y.
5. Replace NOT, AND, and OR gates with equivalent NAND or NOR constructions whenever building from a single universal gate.

## Table

```quarry-table
head:
- Boolean law
- Sum (OR) form
- Product (AND) form
rows:
- - Identity
  - x + 0 = x
  - x · 1 = x
- - Domination
  - x + 1 = 1
  - x · 0 = 0
- - Idempotent
  - x + x = x
  - x · x = x
- - Complement
  - x + ~x = 1
  - x · ~x = 0
- - Absorption
  - x + xy = x
  - x(x + y) = x
- - Distributive
  - x + yz = (x + y)(x + z)
  - x(y + z) = xy + xz
- - De Morgan
  - ~(x + y) = ~x · ~y
  - ~(xy) = ~x + ~y
```

## Worked example

```quarry-example
id: discrete-mathematics/propositional-and-predicate-logic/boolean-algebra-and-normal-forms/example
title: Building and simplifying a DNF formula
q: Find the canonical DNF of f(x, y) that outputs 1 on (1, 0), (1, 1), and (0, 1) and 0 on (0, 0), then simplify it.
steps:
- do: 'Write the three minterms for the 1-rows: x~y for (1, 0), xy for (1, 1), and ~xy for (0, 1).'
  because: Each minterm is 1 on its matching input row and 0 elsewhere.
- do: 'Sum the minterms for canonical DNF: f(x, y) = x~y + xy + ~xy.'
  because: DNF joins all 1-row minterms with OR (+).
- do: 'Duplicate xy (idempotent law) and group: (x~y + xy) + (xy + ~xy) = x(~y + y) + (x + ~x)y.'
  because: Idempotence duplicates xy, and the distributive law factors x out of (x~y + xy) and y out of (xy + ~xy) to expose complementary pairs.
- do: 'Apply complement and identity laws: x · 1 + 1 · y = x + y.'
  because: Both sums of complements equal 1, leaving simple OR.
a: 'Canonical DNF: x~y + xy + ~xy; simplified: x + y'
check: For the canonical DNF x~y + xy + ~xy, x~y = 1 only at (1, 0), xy = 1 only at (1, 1), and ~xy = 1 only at (0, 1), while all three minterms equal 0 at (0, 0); likewise x + y outputs 0 only at (0, 0) and 1 on all three other rows, matching f(x, y) on all four rows.
```

## The trap

Treating Boolean algebra like ordinary number algebra by dropping the Boolean distributive law x + yz = (x + y)(x + z) or forgetting absorption x + xy = x, leaving circuits with redundant gates.

## Other ways to see it

```quarry-ways
- label: As choosing DNF versus CNF by 1-row count
  text: On a 4-variable truth table (16 rows), canonical DNF needs one minterm per 1-row while canonical CNF needs one maxterm per 0-row, so their counts always sum to 16. Switching from DNF to CNF once more than half the rows output 1 cuts the starting expression size before simplification.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Shorter canonical form by 1-row count (4 vars, 16 rows)
        data:
          values:
          - ones: "2 ones (DNF)"
            terms: 2
          - ones: "4 ones (DNF)"
            terms: 4
          - ones: "8 ones (tie)"
            terms: 8
          - ones: "12 ones (CNF)"
            terms: 4
          - ones: "14 ones (CNF)"
            terms: 2
        mark: bar
        encoding:
          x:
            field: ones
            type: nominal
            sort: null
            title: "1-rows in 16-row table (best form)"
          "y":
            field: terms
            type: quantitative
            title: Canonical terms needed
    caption: Choosing DNF when fewer than 8 rows output 1 and CNF when more than 8 output 1 caps canonical size at 8 terms out of 16 rows.
- label: As dual identities
  text: 'Boolean algebra obeys the Principle of Duality: for any valid identity written using AND (·), OR (+), complement (~), and constants 0 and 1, swapping + with · and 0 with 1 produces another valid identity (for derived gates, either expand them first or also swap NAND with NOR, since the dual of x NAND y = ~(x · y) is x NOR y = ~(x + y)). Notice how x + yz = (x + y)(x + z) holds as the dual of x(y + z) = xy + xz even though it fails in ordinary number algebra.'
```

## Ways to say and write it

```quarry-forms
words: Read DNF as a list of winning switch settings that turn a circuit ON (one AND-gate per winning pattern, joined by OR), and read CNF as a list of veto rules that block every 0-row (one OR-gate per veto, joined by AND).
sentence: 'With any supplied input wire x, NAND alone even builds constants: x NAND (x NAND x) = ~(x · ~x) = 1, and inverting that output gives 0, showing how either NAND or NOR implements every positive-arity Boolean function.'
math:
- ~x = x NAND x = x NOR x
- x · y = (x NAND y) NAND (x NAND y) = (x NOR x) NOR (y NOR y)
- x + y = (x NAND x) NAND (y NAND y) = (x NOR y) NOR (x NOR y)
analogy: Minterms act like individual keys for every winning lock combination, and DNF wires those keys in parallel.
```

## Strategy

```quarry-strategy
title: Choosing and simplifying normal forms
steps:
- Check first whether the task requires canonical form (keep every full-variable term) or permits a simplified DNF/CNF expression.
- 'Handle constant functions up front: an all-zero table needs no minterms (DNF = 0) and an all-one table needs no maxterms (CNF = 1).'
- Scan for terms that differ in exactly one variable (such as xy and x~y), duplicating a shared term by idempotence (xy = xy + xy) whenever it lets two separate pairs factor at once.
- 'Simplify with the laws matching your target form: for DNF, collapse paired products via Ay + A~y = A(y + ~y) = A and apply absorption x + xy = x; for CNF, use the dual laws (A + y)(A + ~y) = A + y · ~y = A and x(x + y) = x (algebraic simplification shortens expressions without guaranteeing a globally minimal form).'
flow:
- ask: Does the task require a specific normal form (DNF or CNF)?
  "yes": 'Honor the requested form directly: build canonical DNF from the 1-rows or canonical CNF from the 0-rows; retain every full-variable term unchanged when canonical form is requested, and preserve the DNF (OR of products) or CNF (AND of sums) structure whenever simplification is allowed.'
  "no": 'Compare the 1-rows and 0-rows: choose canonical DNF when there are fewer 1-rows, canonical CNF when there are fewer 0-rows, and either form on a tie.'
```

## Common mistakes

```quarry-counter
- wrong: For zero-row (x, y) = (1, 0), the maxterm is (x + ~y).
  why: Plugging in x = 1, y = 0 gives 1 + 1 = 1 instead of 0.
  right: The maxterm for (1, 0) is (~x + y), since ~1 + 0 = 0 + 0 = 0.
```

## Tips

- Quick sign check on three-variable terms: substitute the target row directly into the term you wrote, such as (x, y, z) = (0, 1, 0) into DNF minterm ~x · y · ~z (giving 1 · 1 · 1 = 1) or CNF maxterm (x + ~y + z) (giving 0 + 0 + 0 = 0); any reversed literal immediately yields the wrong output.
- To convert a DNF expression directly into CNF without rebuilding a truth table, apply OR-over-AND distribution x + yz = (x + y)(x + z) repeatedly (for example, rewriting xy + z as (x + z)(y + z)).

## Reminders

```quarry-remind
- skill: Propositional logic and truth tables
  text: Boolean 0 and 1 match False and True, and Boolean complement, product, and sum match NOT, AND, and OR.
```

## Practice ladder

```quarry-ladder
- id: discrete-mathematics/propositional-and-predicate-logic/boolean-algebra-and-normal-forms/ladder/cnf-from-zero-rows
  title: Building CNF from zero rows
  q: Write the canonical CNF for f(x, y) that outputs 0 only at (0, 1) and (1, 0).
  steps:
  - do: 'Build the maxterm for (0, 1): (x + ~y).'
    because: A maxterm must evaluate to 0 at its target row, so 0 stays plain (x) and 1 is negated (~y).
  - do: 'Build the maxterm for (1, 0): (~x + y).'
    because: At (1, 0), ~1 + 0 = 0 + 0 = 0.
  - do: 'Multiply (AND) the maxterms: f(x, y) = (x + ~y)(~x + y).'
    because: CNF forces the output to 0 on every zero row and 1 on all remaining rows.
  a: (x + ~y)(~x + y)
  check: 'At (0, 0): (0 + 1)(1 + 0) = 1; at (1, 1): (1 + 0)(0 + 1) = 1; at (0, 1) and (1, 0): 0.'
- id: discrete-mathematics/propositional-and-predicate-logic/boolean-algebra-and-normal-forms/ladder/proving-absorption-law
  title: Simplifying with absorption
  q: Simplify x + xy + x~z using Boolean algebra laws.
  steps:
  - do: 'Factor x from every term using identity and distributive laws: x(1 + y + ~z).'
    because: x = x · 1 lets you pull out the common factor x.
  - do: Evaluate 1 + y + ~z = 1, leaving x · 1 = x.
    because: By domination, 1 OR anything equals 1.
  a: x
  check: When x = 0 all three terms are 0; when x = 1 the first term alone forces the sum to 1.
- id: discrete-mathematics/propositional-and-predicate-logic/boolean-algebra-and-normal-forms/ladder/proving-and-or-not-incomplete
  title: Checking why {AND, OR} is not functionally complete
  q: Explain why no circuit built solely from AND and OR gates (with no NOT) can compute ~x.
  steps:
  - do: Feed x = 1 into every input wire of any circuit built solely from AND and OR gates (with no constant 0 input).
    because: Both 1 · 1 = 1 and 1 + 1 = 1 preserve the value 1 across every gate.
  - do: 'Propagate through every gate: the output stays 1 on all-1 inputs. If constant 0 and 1 inputs are also allowed, note that AND and OR are monotone (raising any input from 0 to 1 never lowers the output), and composing monotone gates yields a monotone function.'
    because: When input wires stay the same or rise from 0 to 1, each upstream gate outputs a value that stays the same or rises, so every downstream AND or OR gate also receives nondecreasing inputs and produces a nondecreasing output.
  - do: Since ~x maps x = 1 to 0 and drops from 1 to 0 as x rises from 0 to 1, no AND/OR-only circuit can compute ~x.
    because: Without constants every AND/OR circuit outputs 1 on all-1 inputs, and even with constants every AND/OR circuit is monotone whereas ~x is nonmonotone.
  a: Without constant 0 inputs, every {AND, OR} circuit outputs 1 on all-1 inputs; even with constant inputs allowed, every {AND, OR} circuit is monotone, so neither can compute the nonmonotone function ~x.
  check: 'Verify monotonicity directly: for a ≤ a'' and b ≤ b'' in {0, 1}, a · b ≤ a'' · b'' and a + b ≤ a'' + b'', so any composition of AND and OR gates preserves monotonicity. By contrast, ~0 = 1 > 0 = ~1 drops as x rises from 0 to 1, proving ~x cannot be built from AND and OR alone.'
```

## Flash cards

```quarry-flash
- id: discrete-mathematics/propositional-and-predicate-logic/boolean-algebra-and-normal-forms/flash/dnf-definition
  q: How do you construct canonical DNF from a truth table?
  a: OR together one minterm for each row where the output equals 1.
- id: discrete-mathematics/propositional-and-predicate-logic/boolean-algebra-and-normal-forms/flash/nand-not-gate
  q: How do you build a NOT gate from a single NAND gate?
  a: 'Feed the same input x into both inputs: x NAND x = ~(x · x) = ~x.'
- id: discrete-mathematics/propositional-and-predicate-logic/boolean-algebra-and-normal-forms/flash/boolean-absorption
  q: Simplify x + xy in Boolean algebra.
  a: 'x, by the absorption law: x(1 + y) = x · 1 = x.'
```
