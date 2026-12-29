---
id: "3331a810-6c87-520b-865b-f53ba3639a53"
slug: vectors-and-linear-combinations
title: Vectors and linear combinations
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linear-algebra/vectors-and-linear-systems/vectors-and-linear-combinations
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Vectors and linear combinations

## In plain words

A **vector** in ℝⁿ is an ordered list of n real numbers ⟨v₁, v₂, ..., vₙ⟩ that adds component by component and scales by multiplying every entry by a real scalar. A **linear combination** c₁v₁ + c₂v₂ + ... + c_{k}v_{k} adds scaled vectors together, and the **span** of a vector set is the collection of all linear combinations those vectors can reach.

## Picture

```quarry-visual
kind: vector_plane
params:
  arrows:
  - - 0
    - 0
    - 2
    - 1
    - u
  - - 0
    - 0
    - 1
    - 3
    - v
  - - 0
    - 0
    - 5
    - 5
    - "2u + v"
  guides:
  - - 0
    - 0
    - 4
    - 2
  - - 4
    - 2
    - 5
    - 5
  angle: []
caption: Doubling u = ⟨2, 1⟩ to ⟨4, 2⟩ and adding v = ⟨1, 3⟩ reaches 2u + v = ⟨5, 5⟩.
```

![u from (0, 0) to (2, 1). v from (0, 0) to (1, 3). 2u + v from (0, 0) to (5, 5). Dashed guides: (0, 0) to (4, 2); (4, 2) to (5, 5).](./assets/diagrams/vectors-and-linear-combinations-picture-1.svg)

## Why it works

Many central problems in linear algebra ask which outputs you can build by scaling and adding basic building blocks (linear combinations and span). Seeing a column of numbers simultaneously as an arrow in space and as a data record lets geometric pictures guide algebra in two, three, or a thousand dimensions.

## The rule

For u = ⟨u₁, ..., uₙ⟩, v = ⟨v₁, ..., vₙ⟩, and scalar c ∈ ℝ: u + v = ⟨u₁ + v₁, ..., uₙ + vₙ⟩ and cu = ⟨cu₁, ..., cuₙ⟩. Vector b lies in span{v₁, ..., v_{k}} if and only if c₁v₁ + ... + c_{k}v_{k} = b has at least one scalar solution (c₁, ..., c_{k}).

## How to do it

1. Verify that all vectors being added share the exact same dimension n.
2. Multiply every component of each vector by its assigned scalar weight first.
3. Add corresponding entries position by position from component 1 through component n.
4. To test whether b lies in span{v₁, ..., v_{k}} for small systems you can already solve directly (such as one vector or a 2 × 2 system), write c₁v₁ + ... + c_{k}v_{k} = b for the unknown weights cᵢ and check if a solution exists; you will test arbitrary systems using Gaussian elimination in Lesson 3.

## Table

```quarry-table
head:
- Vectors in ℝ³
- Geometric shape of span
- Condition
rows:
- - Zero vector only {0}
  - Single point (the origin)
  - All weights give ⟨0, 0, 0⟩
- - One nonzero vector {u}
  - Line through the origin
  - All multiples cu
- - Two non-parallel vectors {u, v}
  - Plane through the origin
  - Neither is a multiple of the other
- - Three non-coplanar vectors
  - All of ℝ³
  - Neither of the first two vectors is a scalar multiple of the other, and the third lies outside their span
```

## Worked example

```quarry-example
id: linear-algebra/vectors-and-linear-systems/vectors-and-linear-combinations/example
title: Computing a linear combination in ℝ³
q: Given u = ⟨2, −1, 3⟩ and v = ⟨−1, 4, 2⟩, compute 3u − 2v.
steps:
- do: "3u = ⟨3 · 2, 3 · (−1), 3 · 3⟩ = ⟨6, −3, 9⟩."
  because: Scalar multiplication multiplies every entry of u by 3.
- do: "2v = ⟨2 · (−1), 2 · 4, 2 · 2⟩ = ⟨−2, 8, 4⟩."
  because: Multiply every entry of v by 2 before subtracting.
- do: "3u − 2v = ⟨6 − (−2), −3 − 8, 9 − 4⟩ = ⟨8, −11, 5⟩."
  because: Subtract matching coordinates component by component.
a: ⟨8, −11, 5⟩
check: 'Add 2v back to ⟨8, −11, 5⟩: ⟨8 − 2, −11 + 8, 5 + 4⟩ = ⟨6, −3, 9⟩ = 3u.'
```

## The trap

Assuming any two nonzero vectors in ℝ² span the whole plane. If one vector is a scalar multiple of the other (such as ⟨2, 3⟩ and ⟨−4, −6⟩), both lie on the same line and their span is only that line.

## Other ways to see it

```quarry-ways
- label: As arrows in space
  text: Put the tail of v at the tip of u to draw u + v. For a nonzero vector, scaling by c > 1 stretches the arrow and scaling by c < 0 reverses its direction; scaling the zero vector always leaves 0 unchanged.
- label: As ordered coordinate lists
  text: In code or data tables, a vector in ℝⁿ is an ordered list of n numbers, so addition and scaling run the same loop whether n = 2 or n = 1,000.
- label: As a coordinate arrow with components
  text: Draw a nonzero vector v = ⟨x, y⟩ from the origin to (x, y); dashed horizontal and vertical guides show its components, and changing either coordinate can change the length, the direction, or both (for example, changing ⟨3, 0⟩ to ⟨5, 0⟩ preserves direction, while changing ⟨3, 4⟩ to ⟨−3, 4⟩ preserves length 5).
  visual:
    kind: vector_plane
    params:
      arrows:
      - - 0
        - 0
        - 3
        - 4
        - v
      - - 0
        - 0
        - 5
        - 2
        - w
      guides:
      - - 3
        - 0
        - 3
        - 4
      - - 0
        - 4
        - 3
        - 4
      - - 5
        - 0
        - 5
        - 2
      - - 0
        - 2
        - 5
        - 2
      angle: []
    caption: Vectors v = ⟨3, 4⟩ (length 5) and w = ⟨5, 2⟩ (length √{29}) show how components determine length and direction.
```

## Ways to say and write it

```quarry-forms
words: Three times u minus two times v scales each vector first and subtracts matching components.
sentence: A vector lies in the span of a set when scalar weights combine that set to hit it.
math:
- u + v = ⟨u₁ + v₁, ..., uₙ + vₙ⟩
- cu = ⟨cu₁, ..., cuₙ⟩
- b = c₁v₁ + c₂v₂ + ... + c_{k}v_{k}
analogy: Each vector is a fixed compass step; their span is every address you can reach using any scaled mix of those steps.
```

## Strategy

```quarry-strategy
title: Testing whether b is a linear combination
steps:
- Write the vector equation c₁v₁ + ... + c_{k}v_{k} = b.
- Equate each coordinate row to form a system of linear equations in c₁, ..., c_{k}.
- Solve for the weights c₁, ..., c_{k} (using two-equation, two-variable elimination from the refresher when equating coordinates gives two equations in two unknowns, or Gaussian elimination once introduced in Lesson 3 for general systems).
- Plug the weights back into c₁v₁ + ... + c_{k}v_{k} to verify every coordinate matches b.
flow:
- ask: Do all vectors have the same number of entries?
  "yes": Write one equation per coordinate for the unknown weights.
  "no": 'Stop: vectors of different dimensions cannot be added.'
- ask: Does the weight system have at least one solution?
  "yes": b lies in the span of the vectors.
  "no": b lies outside their span.
```

## Common mistakes

```quarry-counter
- wrong: span{⟨1, 2⟩, ⟨−2, −4⟩} = ℝ² because there are two vectors.
  why: ⟨−2, −4⟩ = −2⟨1, 2⟩ adds no new direction outside the line through ⟨1, 2⟩.
  right: span{⟨1, 2⟩, ⟨−2, −4⟩} is only the line of multiples of ⟨1, 2⟩.
```

## Tips

- Think of a linear combination as choosing slider weights c₁, c₂, ... on each vector.
- Always include the zero vector ⟨0, ..., 0⟩ in every span by setting all weights to 0.

## Reminders

```quarry-remind
[]
```

## Practice ladder

```quarry-ladder
- id: linear-algebra/vectors-and-linear-systems/vectors-and-linear-combinations/ladder/add-two-plane-vectors
  title: Adding two vectors in ℝ²
  q: Compute ⟨3, −2⟩ + ⟨−5, 7⟩.
  steps:
  - do: 'First component: 3 + (−5) = −2.'
    because: Add the first entries together.
  - do: 'Second component: −2 + 7 = 5, giving ⟨−2, 5⟩.'
    because: Add the second entries together.
  a: ⟨−2, 5⟩
  check: ⟨−2, 5⟩ − ⟨−5, 7⟩ = ⟨3, −2⟩.
- id: linear-algebra/vectors-and-linear-systems/vectors-and-linear-combinations/ladder/scale-a-three-space-vector
  title: Scaling a vector by a negative number
  q: Compute −4⟨2, −3, 1⟩.
  steps:
  - do: 'Multiply each entry by −4: (−4)(2) = −8, (−4)(−3) = 12, (−4)(1) = −4.'
    because: A scalar c multiplies every component's magnitude by |c| (here |−4| = 4), and a negative sign reverses every component's sign.
  - do: Write the result ⟨−8, 12, −4⟩.
    because: Keep components in their original positions.
  a: ⟨−8, 12, −4⟩
  check: Dividing every entry of ⟨−8, 12, −4⟩ by −4 recovers ⟨2, −3, 1⟩.
- id: linear-algebra/vectors-and-linear-systems/vectors-and-linear-combinations/ladder/find-weights-for-target-vector
  title: Finding linear combination weights
  q: Write b = ⟨5, 1⟩ as c₁⟨2, 1⟩ + c₂⟨1, −1⟩.
  steps:
  - do: Match components to get 2c₁ + c₂ = 5 and c₁ − c₂ = 1.
    because: Two vectors are equal only when every matching coordinate is equal.
  - do: 'Add the equations: 3c₁ = 6, so c₁ = 2.'
    because: +c₂ and −c₂ cancel directly.
  - do: Substitute c₁ = 2 into c₁ − c₂ = 1 to find c₂ = 1.
    because: Substituting c₁ = 2 gives 2 − c₂ = 1, and rearranging gives c₂ = 2 − 1 = 1.
  a: c₁ = 2, c₂ = 1, so b = 2⟨2, 1⟩ + 1⟨1, −1⟩
  check: "2⟨2, 1⟩ + ⟨1, −1⟩ = ⟨4, 2⟩ + ⟨1, −1⟩ = ⟨5, 1⟩."
- id: linear-algebra/vectors-and-linear-systems/vectors-and-linear-combinations/ladder/test-span-of-one-vector
  title: Checking membership in a one-vector span
  q: Determine whether ⟨4, 6⟩ and ⟨2, 4⟩ lie in span{⟨2, 3⟩}.
  steps:
  - do: 'For ⟨4, 6⟩, test c⟨2, 3⟩ = ⟨4, 6⟩: 2c = 4 gives c = 2, and 3(2) = 6 matches.'
    because: One consistent scalar c works for both entries.
  - do: For ⟨2, 4⟩, 2c = 2 requires c = 1, but 3(1) = 3 ≠ 4.
    because: No single scalar scales ⟨2, 3⟩ to ⟨2, 4⟩.
  a: ⟨4, 6⟩ is in the span (with c = 2); ⟨2, 4⟩ is not
  check: 'Every vector c⟨2, 3⟩ = ⟨2c, 3c⟩ lies on y = [[3|2]]x, and conversely any ⟨x, [[3|2]]x⟩ = (x/2)⟨2, 3⟩ is in the span: ⟨4, 6⟩ = 2⟨2, 3⟩ belongs, whereas ⟨2, 4⟩ fails 4 = [[3|2]](2) and does not.'
```

## Flash cards

```quarry-flash
- id: linear-algebra/vectors-and-linear-systems/vectors-and-linear-combinations/flash/compute-2u-plus-v
  q: Compute 2⟨1, −3⟩ + ⟨4, 5⟩.
  a: ⟨6, −1⟩, because ⟨2, −6⟩ + ⟨4, 5⟩ = ⟨6, −1⟩.
- id: linear-algebra/vectors-and-linear-systems/vectors-and-linear-combinations/flash/zero-vector-always-in-span
  q: Why does the zero vector lie in the span of any nonempty set of vectors?
  a: Setting every scalar weight cᵢ = 0 gives 0v₁ + ... + 0v_{k} = 0.
```
