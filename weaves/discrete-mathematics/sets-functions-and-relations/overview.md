---
id: b36b15d7-8952-522f-a5e8-08bfb9e53c30
slug: overview
title: Sets, functions, and relations
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/sets-functions-and-relations
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - sets-operations-and-power-sets
  - functions-bijections-and-cardinality
  - relations-and-equivalence-classes
  - partial-orders-and-hasse-diagrams
---

# Sets, functions, and relations

## The story

Sets provide the universal containers of discrete mathematics, functions map elements precisely between them, and relations capture structure inside a set. This unit covers set operations, power sets, Cartesian products, injective and bijective mappings, countable versus uncountable infinity, equivalence classes, partial orders, Hasse diagrams, and topological sorting.

## In picture-book words

```quarry-eli5
text: |-
  Think of a set as a clearly labeled collection with no duplicate entries and no fixed order: {red, blue} is the exact same set as {blue, red}. You can combine collections with union, keep shared items with intersection, or list every possible subset inside the power set.

  Functions connect one set to another by sending every input to exactly one output. When no two inputs share the same output (injective) and every element of the declared codomain has at least one input mapped to it (surjective), the pairing is a one-to-one correspondence (a bijection), letting mathematicians compare even infinite sets like integers and real numbers. (Careful with the wording: 'one-to-one' by itself means injective, whereas 'one-to-one correspondence' means bijective — both injective and surjective.)

  Relations generalize functions by allowing elements inside a set to link to zero, one, or many partners: equivalence relations sort elements into clean non-overlapping buckets, while partial orders rank tasks or divisors where some pairs stay incomparable.
visual:
  kind: mermaid
  params:
    source: |-
      flowchart BT
        E["∅"] --> A["{a}"]
        E --> B["{b}"]
        A --> AB["{a, b}"]
        B --> AB
    title: Subset lattice of {a, b}
  caption: The power set of a 2-element set holds 2² = 4 subsets ordered bottom to top by inclusion.
```

## The plan

```quarry-plan
know:
- Two sets A and B are equal iff every element of A belongs to B and every element of B belongs to A (double inclusion).
- A finite set of n elements has 2^{n} subsets in its power set P(A), and |A × B| = |A| · |B|.
- A function is bijective iff it is both injective (distinct inputs give distinct outputs) and surjective (every codomain value is hit); only bijections have two-sided inverses.
- Countably infinite sets (ℕ, ℤ, ℚ) pair bijectively with ℕ, whereas Cantor diagonalization proves ℝ is uncountable.
- Equivalence relations (reflexive, symmetric, transitive) partition a set into disjoint equivalence classes; finite partial orders (reflexive, antisymmetric, transitive) draw as acyclic Hasse diagrams.
rebuild:
- 'Power set size 2^{n}: for each of the n elements, make an independent binary choice (include or exclude), multiplying 2 · 2 · ... · 2 = 2^{n}.'
- 'Hasse diagram from a finite poset: draw every strict pair a < b upward (which already excludes reflexive self-loops), and delete every transitive shortcut edge a → c whenever an intermediate b satisfies a < b < c.'
sheet:
- 'Set De Morgan''s laws: (A ∪ B)'' = A'' ∩ B'' and (A ∩ B)'' = A'' ∪ B''.'
- 'Power set and Cartesian product sizes: |P(A)| = 2^{|A|} and |A × B| = |A| · |B|.'
- 'Injective: f(x₁) = f(x₂) ⇒ x₁ = x₂. Surjective: ∀y ∈ B, there exists x ∈ A with f(x) = y.'
- Equivalence relation = reflexive + symmetric + transitive.
- Partial order = reflexive + antisymmetric + transitive.
devices:
- 'Double inclusion proves set equality: show x ∈ A ⇒ x ∈ B and x ∈ B ⇒ x ∈ A.'
- One-to-one guards against collisions; onto leaves no target untouched.
- Equivalence splits into buckets (RST); partial order builds a hierarchy (RAT).
```

## Refreshers

```quarry-refresh
id: discrete-mathematics/sets-functions-and-relations/refresh/function-domains-and-codomains
title: Domains, codomains, and images
plain: 'Think of a delivery network where every package leaves a depot for one assigned city on the map: all cities listed on the map form the codomain, while the cities that actually receive a package form the image. Formally, a function f : A → B assigns every input in its domain A to exactly one output in its codomain B, and its image (or range) is the subset of codomain values actually produced by f, which may be strictly smaller than B.'
why: 'Whether a rule is surjective depends directly on the declared codomain B: keeping the domain fixed at ℝ and changing B from ℝ to [0, ∞) turns f(x) = x² from non-surjective (missing negative values) into surjective (since each y ≥ 0 has real preimage x = √{y}) without altering the formula.'
steps:
- 'The problem: for f : ℤ → ℤ defined by f(n) = 2n, identify the domain, codomain, and image.'
- 'Read the domain from the left of the arrow: A = ℤ (all integers).'
- 'Read the codomain from the right of the arrow: B = ℤ (all integers).'
- 'List the outputs {f(n) : n ∈ ℤ} = {..., −4, −2, 0, 2, 4, ...} = 2ℤ, the set of even integers.'
- 'Check: every output f(n) = 2n is even (image ⊆ 2ℤ), every even integer 2k equals f(k) at input k ∈ ℤ (2ℤ ⊆ image), and 2n = 3 has no integer solution, confirming the image is exactly 2ℤ and a proper subset of codomain ℤ.'
tryit:
- id: discrete-mathematics/sets-functions-and-relations/refresh/function-domains-and-codomains/try/image-of-square-on-three-ints
  q: 'For f : {−2, −1, 0, 1, 2} → ℕ (with ℕ = {0, 1, 2, ...}) defined by f(x) = x², what is the image of f?'
  a: '{0, 1, 4}, because (−2)² = 2² = 4 and (−1)² = 1² = 1.'
- id: discrete-mathematics/sets-functions-and-relations/refresh/function-domains-and-codomains/try/why-codomain-differs-from-image
  q: Give an example of a function whose image is strictly smaller than its codomain.
  a: 'For example, f : ℤ → ℤ given by f(n) = 3n has codomain ℤ, while its image is only the multiples of 3 (missing integers such as 1 and 2).'
counter:
- wrong: A mapping sending input 1 to both 3 and 5 is a function.
  why: A function must assign each domain element to exactly one output, never two.
  right: Two outputs from one input form a relation, not a function.
tips:
- 'Always specify domain, codomain, and rule: three pieces define a function completely.'
- Two distinct inputs may share an output (as in (−2)² = 2² = 4) and the rule stays a valid function.
visual:
  kind: mapping
  params:
    pairs:
    - - -1
      - 1
    - - 0
      - 0
    - - 1
      - 1
    - - 2
      - 4
    ok: true
  caption: Each input sends exactly one arrow, so f(x) = x² is a valid function even when −1 and 1 share output 1.
```

```quarry-refresh
id: discrete-mathematics/sets-functions-and-relations/refresh/composing-two-functions
title: Composing two functions
plain: 'Picture two assembly machines linked in sequence so the output of the first machine feeds directly into the input of the second. Given g : A → B and f : B → C, the composition (f ∘ g)(x) = f(g(x)) runs g first and feeds its result into f. Composition is associative, yet order matters: the reverse composition g ∘ f may be undefined when C ≠ A, and even when both orders are defined, they can give different outputs.'
why: 'Two-sided inverses are defined directly through composition using identity functions (where id_{S}(x) = x sends every element of a set S to itself): for f : A → B and g : B → A, g = f⁻¹ requires both g ∘ f = id_{A} and f ∘ g = id_{B}. Compositions of injections, surjections, or bijections also preserve those properties automatically.'
steps:
- 'The problem: for f(x) = x + 3 and g(x) = 2x on ℤ, compare (f ∘ g)(4) and (g ∘ f)(4).'
- 'Compute (f ∘ g)(4) = f(g(4)): composition runs the right-hand rule g first to get intermediate value g(4) = 2 · 4 = 8, which then feeds into f to give f(8) = 8 + 3 = 11.'
- 'Compute (g ∘ f)(4) = g(f(4)): here the right-hand rule f runs first to get intermediate value f(4) = 4 + 3 = 7, which then feeds into g to give g(7) = 2 · 7 = 14.'
- 'Compare outputs: 11 ≠ 14, confirming f ∘ g ≠ g ∘ f.'
- 'Check via the composite formulas: f(g(x)) = 2x + 3 gives 2 · 4 + 3 = 11 at x = 4, while g(f(x)) = 2(x + 3) = 2x + 6 gives 2 · 4 + 6 = 14 at x = 4, verifying both outputs.'
tryit:
- id: discrete-mathematics/sets-functions-and-relations/refresh/composing-two-functions/try/compose-shift-and-square
  q: If f(x) = x² and g(x) = x − 5, evaluate (f ∘ g)(8).
  a: f(g(8)) = f(3) = 9.
- id: discrete-mathematics/sets-functions-and-relations/refresh/composing-two-functions/try/inverse-composition-identity
  q: If f(x) = 3x − 1 and f⁻¹(y) = [[y + 1|3]], compute (f⁻¹ ∘ f)(5).
  a: f(5) = 14, then f⁻¹(14) = [[15|3]] = 5, returning the original input.
counter:
- wrong: In (f ∘ g)(x), apply f first and g second.
  why: Function composition reads right to left, matching the nested parentheses f(g(x)).
  right: Evaluate the inner function g(x) first, then apply f to that output.
tips:
- Rewrite f ∘ g as f(g(x)) right away so inner-to-outer evaluation is unmistakable.
- Check that the image of g fits inside the domain of f before composing.
visual:
  kind: compose
  params:
    x: "4"
    inner: 'g: 2x'
    mid: "8"
    outer: 'f: x + 3'
    out: "11"
  caption: Composition (f ∘ g)(4) feeds 4 into g first to produce 8, then into f to output 11.
```

## Vocabulary

```quarry-vocab
- id: discrete-mathematics/sets-functions-and-relations/term/power-set
  term: power set
  pronunciation: POW-er set
  plain: The set P(A) whose elements are all possible subsets of A, including the empty set ∅ and A itself.
  like: Every distinct pizza topping combination you can build from n available toppings, including plain cheese.
  example: P({1, 2}) = {∅, {1}, {2}, {1, 2}}, which has 2² = 4 elements.
  visual:
    kind: value_rows
    params:
      headings:
      - Bits
      - Subset
      - Size
      rows:
      - - "00"
        - ∅
        - "0"
      - - "01"
        - '{2}'
        - "1"
      - - "10"
        - '{1}'
        - "1"
      - - "11"
        - '{1, 2}'
        - "2"
      focus:
      - 1
      - 4
    caption: Each 2-bit string selects one subset of {1, 2}, showing why |P(A)| = 2^{|A|}.
- id: discrete-mathematics/sets-functions-and-relations/term/cartesian-product
  term: Cartesian product
  pronunciation: kar-TEE-zhun PROD-ukt
  plain: The set A × B of all ordered pairs (a, b) with first entry a ∈ A and second entry b ∈ B.
  like: A chessboard grid pairing every file letter {a..h} with every rank number {1..8}.
  example: '{a, b} × {1, 2} = {(a, 1), (a, 2), (b, 1), (b, 2)}.'
  visual:
    kind: area
    params:
      rows:
      - a
      - b
      cols:
      - "1"
      - "2"
      cells:
      - - (a, 1)
        - (a, 2)
      - - (b, 1)
        - (b, 2)
    caption: Pairing two rows with two columns builds the 2 · 2 = 4 ordered pairs of {a, b} × {1, 2}.
- id: discrete-mathematics/sets-functions-and-relations/term/bijection
  term: bijection
  pronunciation: by-JEK-shun
  plain: 'A function f : A → B that is simultaneously injective (one-to-one) and surjective (onto), pairing every element of A with a unique partner in B.'
  like: Assigned stadium seating where every ticket holder gets a seat and zero seats stay empty.
  example: 'f : ℤ → ℤ given by f(n) = n + 5 is a bijection with inverse f⁻¹(m) = m − 5.'
  visual:
    kind: mapping
    params:
      pairs:
      - - 1
        - 6
      - - 2
        - 7
      - - 3
        - 8
      ok: true
    caption: 'Sample of f(n) = n + 5 restricted to {1, 2, 3} → {6, 7, 8}: every input hits a distinct output and covers every target in {6, 7, 8}, illustrating a reversible bijection.'
- id: discrete-mathematics/sets-functions-and-relations/term/countable-set
  term: countable set
  pronunciation: KOWN-tuh-bul set
  plain: A set that is either finite (admitting a finite list of its elements, including the empty list for ∅) or countably infinite (admitting a bijective listing a₀, a₁, a₂, ... indexed by ℕ = {0, 1, 2, ...}).
  like: An infinite hotel whose guests can all receive distinct room numbers 0, 1, 2, ....
  example: ℤ is countably infinite via 0, 1, −1, 2, −2, 3, −3, ....
  visual:
    kind: fntable
    params:
      in: n ∈ ℕ
      out: f(n) ∈ ℤ
      x:
      - 0
      - 1
      - 2
      - 3
      - 4
      - 5
      "y":
      - 0
      - 1
      - -1
      - 2
      - -2
      - 3
      eval:
      - 4
    caption: Listing 0, then alternating positive and negative integers gives one bijection between ℕ and ℤ (reversing the signs to 0, −1, 1, −2, 2, ... gives another).
- id: discrete-mathematics/sets-functions-and-relations/term/equivalence-relation
  term: equivalence relation
  pronunciation: ih-KWIV-uh-luns rih-LAY-shun
  plain: A binary relation on a set A that is reflexive, symmetric, and transitive, partitioning A into non-overlapping equivalence classes.
  like: Sorting a deck of cards by suit so every card lands in exactly one of four piles.
  example: 'Congruence modulo 3 (a ≡ b (mod 3)) splits ℤ into three classes: [0], [1], and [2].'
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart LR
          Z[Integers Z] --> C0["Class 0: ..., -3, 0, 3, 6, ..."]
          Z --> C1["Class 1: ..., -2, 1, 4, 7, ..."]
          Z --> C2["Class 2: ..., -1, 2, 5, 8, ..."]
      title: Equivalence classes mod 3
    caption: Congruence modulo 3 partitions all integers ℤ into three disjoint infinite residue classes, each shown with representative members.
- id: discrete-mathematics/sets-functions-and-relations/term/hasse-diagram
  term: Hasse diagram
  pronunciation: HAH-suh DY-uh-gram
  plain: A minimal upward drawing of a finite partial order obtained by omitting all self-loops and transitive shortcut edges.
  like: A clean family or prerequisite chart showing only direct parent-to-child links.
  example: In the divisibility Hasse diagram of {1, 2, 4}, draw 1 → 2 and 2 → 4, omitting the transitive edge 1 → 4.
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart BT
          N1[1] --> N2[2]
          N2 --> N4[4]
      title: Divisibility Hasse diagram on {1, 2, 4}
    caption: For ({1, 2, 4}, ∣), omitting self-loops and the transitive edge 1 → 4 leaves only the direct covering steps 1 → 2 and 2 → 4.
```
