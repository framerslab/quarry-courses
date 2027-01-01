---
id: "89e1d873-ddff-5344-9c9c-86aa5deb1a64"
slug: recurrences-and-asymptotic-growth
title: Recurrences and asymptotic growth
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/combinatorics-recurrences-and-probability/recurrences-and-asymptotic-growth
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Recurrences and asymptotic growth

## In plain words

Picture tracking a savings balance computed each month from the two prior months, or counting how many page-splits find a name in a sorted phone book. A **recurrence relation** defines each term of a sequence, or the work of a recursive algorithm, from smaller earlier terms. When a sequence updates by adding fixed multiples of its previous two terms, testing exponential growth factors turns the recurrence into an algebraic equation whose **characteristic roots** yield a direct closed-form formula. When a recursive algorithm instead splits an input into equal-sized smaller subproblems and combines their answers with polynomial work (stopping at a constant-cost base case), comparing how fast the subproblem count grows against the combining work classifies total runtime through the **Master Theorem**. Another approach encodes an entire sequence into one algebraic series whose n-th coefficient stores the n-th term, called an ordinary generating function. Finally, to compare how runtimes scale on huge inputs while ignoring hardware speedups and small-input noise, **Big-O** sets a long-run upper ceiling, **Big-Omega** sets a long-run lower floor, and **Big-Theta** pins down the tight long-run growth class.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: 'Growth rates: n, n log2 n, and n^2'
    data:
      values:
      - "n": 2
        work: 2
        cls: "n"
      - "n": 4
        work: 4
        cls: "n"
      - "n": 8
        work: 8
        cls: "n"
      - "n": 16
        work: 16
        cls: "n"
      - "n": 2
        work: 2
        cls: n log n
      - "n": 4
        work: 8
        cls: n log n
      - "n": 8
        work: 24
        cls: n log n
      - "n": 16
        work: 64
        cls: n log n
      - "n": 2
        work: 4
        cls: n^2
      - "n": 4
        work: 16
        cls: n^2
      - "n": 8
        work: 64
        cls: n^2
      - "n": 16
        work: 256
        cls: n^2
    mark: line
    encoding:
      x:
        field: "n"
        type: quantitative
        title: Input size n
      "y":
        field: work
        type: quantitative
        title: Operations
      color:
        field: cls
        type: nominal
caption: By n = 16, quadratic growth n² = 256 already towers over n log₂ n = 64 (the Θ(n log n) growth class of merge sort, whose exact operation count depends on which operations are counted) and linear n = 16.
```

![Growth rates: n, n log2 n, and n^2. Operations by Input size n. n: 2 at 2, 4 at 4, 8 at 8 and 16 at 16. n log n: 2 at 2, 8 at 4, 24 at 8 and 64 at 16. n^2: 4 at 2, 16 at 4, 64 at 8 and 256 at 16.](./assets/diagrams/recurrences-and-asymptotic-growth-picture-1.svg)

## Why it works

Recursive algorithms (from binary search and merge sort to dynamic programming) naturally yield a recurrence for their step count. Converting a recurrence into a closed form or asymptotic Θ bound predicts whether an algorithm finishes quickly or stalls out at scale.

## The rule

For a second-order recurrence aₙ = c₁a_{n − 1} + c₂a_{n − 2} with c₂ ≠ 0 and real characteristic roots (c₁² + 4c₂ ≥ 0), solve r² − c₁r − c₂ = 0: distinct real roots (c₁² + 4c₂ > 0) give aₙ = αr₁^{n} + βr₂^{n}, and a repeated nonzero real root r ≠ 0 (c₁² + 4c₂ = 0) gives aₙ = (α + βn)r^{n} (complex conjugate roots when c₁² + 4c₂ < 0 use the same distinct-root formula over ℂ and are outside this lesson's real-root examples; if c₂ = 0, use aₙ = c₁a_{n − 1} directly for n ≥ 2 with the given a₀ and a₁). For T(n) = aT(n/b) + Θ(n^{d}) with a ≥ 1, b > 1, d ≥ 0, and constant-cost base case, compare log_{b} a with d (Master Theorem). f(n) = O(g(n)) iff there exist c > 0 and n₀ such that |f(n)| ≤ c|g(n)| for all n ≥ n₀.

## How to do it

1. Classify the recurrence by how the argument shrinks before picking a tool: additive index shifts (such as aₙ depending linearly on a_{n − 1} and a_{n − 2} with constant coefficients) call for the characteristic-root strategy below or generating functions, whereas multiplicative input resizing (such as T(n) calling T(n/b) with a combine cost) calls for a recursion tree or the Master Theorem.
2. Check generating-function intuition: define the ordinary generating function as the formal power series G(x) = ∑_{n=0}^{∞} aₙ x^{n}, then multiply a recurrence such as aₙ = r a_{n − 1} (for n ≥ 1) by x^{n} and sum from n = 1 to ∞. On the left, ∑_{n=1}^{∞} aₙ x^{n} omits only the n = 0 term a₀, so it equals G(x) − a₀; on the right, factoring out rx and setting m = n − 1 reindexes ∑_{n=1}^{∞} r a_{n − 1} x^{n} into rx ∑_{m=0}^{∞} a_{m} x^{m} = rx G(x). Equating both sides yields (1 − rx)G(x) = a₀, so G(x) = [[a₀|1 − rx]] = a₀ ∑_{n=0}^{∞} r^{n} x^{n} (formally valid for every r without requiring |rx| < 1 because multiplying (1 − rx) · ∑_{n=0}^{∞} r^{n} x^{n} yields constant term 1 and coefficient r^{n} − r · r^{n − 1} = 0 on every x^{n} for n ≥ 1).
3. For divide-and-conquer T(n) = aT(n/b) + Θ(n^{d}) with a ≥ 1, b > 1, d ≥ 0, positive asymptotic work, and n over powers of b (or floor/ceiling rounding with a constant-cost base case covering all small n ≤ n₀ so that every n > n₀ strictly shrinks under ceil(n/b) < n), compare branching exponent log_{b} a against combine cost d: d > log_{b} a gives Θ(n^{d}); d = log_{b} a gives Θ(n^{d} log n); d < log_{b} a gives Θ(n^{log_{b} a}).
4. To prove an asymptotic bound directly, pick a threshold n₀ past any small-n sign flips and bound lower-order terms by fractions or multiples of the leading term: replace lower-order terms upward to exhibit an upper witness c for O(g(n)), absorb subtracted lower-order terms into a fraction of the leading term to exhibit a lower witness c' > 0 for Ω(g(n)) (|f(n)| ≥ c'|g(n)| for all n ≥ n₀), and pair both witnesses for Θ(g(n)).
5. Rank functions along the asymptotic growth ladder (holding eventually for sufficiently large n; e.g., 2³ = 8 > 3! = 6 at n = 3, whereas 2^{n} < n! for every n ≥ 4): 1 < log n < n < n log n < n² < 2^{n} < n!.

## Table

```quarry-table
head:
- Recurrence / Class
- Closed form / Asymptotic bound
- Canonical example
rows:
- - T(n) = T(n/2) + Θ(1)
  - Θ(log n) (Master d = log₂ 1 = 0)
  - Binary search
- - T(n) = 2T(n/2) + Θ(n)
  - Θ(n log n) (Master d = log₂ 2 = 1)
  - Merge sort
- - T(n) = 2T(n/2) + Θ(1)
  - Θ(n) (Master d = 0 < log₂ 2 = 1)
  - Perfect binary tree traversal (n leaves, Θ(1) per internal node)
- - aₙ = 2a_{n − 1} + 1, a₀ = 0
  - aₙ = 2^{n} − 1 = Θ(2^{n})
  - Tower of Hanoi moves
- - G(x) = [[1|1 − rx]]
  - ∑_{n=0}^{∞} r^{n} x^{n}
  - Generating function of geometric sequence
```

## Worked example

```quarry-example
id: discrete-mathematics/combinatorics-recurrences-and-probability/recurrences-and-asymptotic-growth/example
title: Solving a linear recurrence with distinct roots
q: Solve aₙ = 5a_{n − 1} − 6a_{n − 2} for n ≥ 2 with initial conditions a₀ = 1 and a₁ = 4.
steps:
- do: Form the characteristic equation r² − 5r + 6 = 0 and factor it as (r − 2)(r − 3) = 0, giving distinct roots r₁ = 2 and r₂ = 3.
  because: Setting aₙ = r^{n} and dividing by r^{n − 2} produces the characteristic quadratic.
- do: 'Write the general solution: aₙ = α · 2^{n} + β · 3^{n}.'
  because: Both 2^{n} and 3^{n} satisfy aₙ = 5a_{n − 1} − 6a_{n − 2} (for instance, 5 · 2^{n − 1} − 6 · 2^{n − 2} = 4 · 2^{n − 2} = 2^{n}, and likewise for 3^{n}), so any linear combination does too; because the roots 2 ≠ 3 are distinct, α + β = a₀ and 2α + 3β = a₁ have a unique solution (α, β) for any initial pair, which uniquely determines every later term.
- do: 'Apply a₀ = 1 and a₁ = 4: α + β = 1 and 2α + 3β = 4. Subtracting 2(α + β = 1) gives β = 2, and thus α = −1.'
  because: Doubling α + β = 1 to 2α + 2β = 2 matches the 2α term in 2α + 3β = 4, so subtracting cancels α to leave β = 4 − 2 = 2, and substituting β = 2 back into α + β = 1 gives α = −1.
- do: 'Write the closed form: aₙ = 2 · 3^{n} − 2^{n}.'
  because: Substituting α = −1 and β = 2 completes the solution.
a: aₙ = 2 · 3^{n} − 2^{n}
check: 'Verify for all n ≥ 0 directly: at n = 0, 2 · 3⁰ − 2⁰ = 2 − 1 = 1 = a₀; at n = 1, 2 · 3¹ − 2¹ = 6 − 2 = 4 = a₁; and for arbitrary n ≥ 2, 5a_{n − 1} − 6a_{n − 2} = 5(2 · 3^{n − 1} − 2^{n − 1}) − 6(2 · 3^{n − 2} − 2^{n − 2}) = (30 − 12) · 3^{n − 2} − (10 − 6) · 2^{n − 2} = 18 · 3^{n − 2} − 4 · 2^{n − 2} = 2 · 3^{n} − 2^{n} = aₙ.'
```

## The trap

Writing aₙ = αr^{n} + βr^{n} when r is a repeated characteristic root (which collapses to one term (α + β)r^{n} and cannot match arbitrary initial conditions whenever a₁ ≠ ra₀), or thinking Big-O means 'exact runtime' instead of an asymptotic upper bound.

## Other ways to see it

```quarry-ways
- label: As a divide-and-conquer recursion tree
  text: 'Expanding T(n) = 2T(n/2) + n for a power of two n ≥ 2 shows why merge sort runs in Θ(n log n): each of the log₂ n internal levels contributes n work (level 0 is internal for n ≥ 2 and does n work; level 1 is internal for n ≥ 4 and does 2(n/2) = n work), and the separate leaf level contributes nT(1) = Θ(n) work.'
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart TD
          R[Level 0: n] --> L1[n/2]
          R --> R1[n/2]
          L1 --> L2[n/4]
          L1 --> M1[n/4]
          R1 --> M2[n/4]
          R1 --> R2[n/4]
      title: First three levels of T(n) = 2T(n/2) + n
    caption: For a power of two n ≥ 8, these first three internal levels (sizes n, n/2, n/4) each sum to n work; continuing the halving down to size 1 gives log₂ n internal levels of n work apiece plus one leaf level contributing nT(1) = Θ(n), totaling Θ(n log n).
- label: As constant factors and shifts in Big-O
  text: 'Big-O absorbs fixed positive slopes m and additive shifts b: for any fixed m > 0 and fixed b, taking n ≥ 2|b|/m ensures |b| ≤ mn/2, so (m/2)n ≤ mn + b ≤ (3m/2)n, proving y = mn + b = Θ(n) (whereas a positive constant line such as y = 1 is Θ(1)). Comparing several positive-slope lines against y = 1 illustrates how all of them stay within constant multiples of n.'
  visual:
    kind: vega_lite
    params:
      spec:
        title: Constant factors in Theta(n) vs Theta(1)
        data:
          values:
          - "n": 1
            "y": 1
            fn: y = 1 (Theta(1))
          - "n": 4
            "y": 1
            fn: y = 1 (Theta(1))
          - "n": 8
            "y": 1
            fn: y = 1 (Theta(1))
          - "n": 16
            "y": 1
            fn: y = 1 (Theta(1))
          - "n": 1
            "y": 3.5
            fn: y = 0.5n + 3 (Theta(n))
          - "n": 4
            "y": 5
            fn: y = 0.5n + 3 (Theta(n))
          - "n": 8
            "y": 7
            fn: y = 0.5n + 3 (Theta(n))
          - "n": 16
            "y": 11
            fn: y = 0.5n + 3 (Theta(n))
          - "n": 1
            "y": 3
            fn: y = 2n + 1 (Theta(n))
          - "n": 4
            "y": 9
            fn: y = 2n + 1 (Theta(n))
          - "n": 8
            "y": 17
            fn: y = 2n + 1 (Theta(n))
          - "n": 16
            "y": 33
            fn: y = 2n + 1 (Theta(n))
          - "n": 1
            "y": 6
            fn: y = 4n + 2 (Theta(n))
          - "n": 4
            "y": 18
            fn: y = 4n + 2 (Theta(n))
          - "n": 8
            "y": 34
            fn: y = 4n + 2 (Theta(n))
          - "n": 16
            "y": 66
            fn: y = 4n + 2 (Theta(n))
        mark: line
        encoding:
          x:
            field: "n"
            type: quantitative
            title: Input size n
          "y":
            field: "y"
            type: quantitative
            title: Value y
          color:
            field: fn
            type: nominal
    caption: Every line y = mn + b with fixed m > 0 and fixed b stays in Θ(n), while the flat positive line y = 1 stays in Θ(1).
```

## Ways to say and write it

```quarry-forms
words: Characteristic roots solve second-order constant-coefficient linear homogeneous recurrences directly; Master Theorem compares the branching exponent log_{b} a against the per-call combine exponent d (making depth-j total combine work Θ(n^{d}(a / b^{d})^{j})); Big-Theta captures tight long-run growth.
sentence: An ordinary generating function represents a sequence as the formal power series G(x) = ∑_{n=0}^{∞} aₙ x^{n}; such a series need not have an algebraic closed form.
math:
- 'Generating-function shifts for G(x) = ∑_{n=0}^{∞} aₙ x^{n}: ∑_{n=1}^{∞} a_{n − 1} x^{n} = xG(x) and ∑_{n=2}^{∞} a_{n − 2} x^{n} = x²G(x), turning aₙ = c₁a_{n − 1} + c₂a_{n − 2} into (1 − c₁x − c₂x²)G(x) = a₀ + (a₁ − c₁a₀)x'
- f(n) = Θ(g(n)) ⇔ f(n) = O(g(n)) ∧ f(n) = Ω(g(n)) (∃ c₁, c₂ > 0, n₀ such that c₁|g(n)| ≤ |f(n)| ≤ c₂|g(n)| for all n ≥ n₀)
analogy: A generating function is a clothesline where x^{n} pins term aₙ onto peg n so formal series algebra manipulates the whole sequence at once.
```

## Strategy

```quarry-strategy
title: Solving a second-order constant-coefficient linear homogeneous recurrence
steps:
- For a genuine second-order recurrence, rewrite aₙ − c₁a_{n − 1} − c₂a_{n − 2} = 0 and form the characteristic quadratic r² − c₁r − c₂ = 0.
- Factor or apply the quadratic formula to get the two nonzero roots r₁ and r₂, then use the root-multiplicity check below to write the general form.
- Plug in n = 0 and n = 1 to build a 2 × 2 linear system for α and β (α + β = a₀ and αr₁ + βr₂ = a₁ for distinct roots; α = a₀ and (α + β)r = a₁ for a repeated root r) and solve for α and β.
- Confirm both initial values a₀ and a₁ and substitute your closed form into the recurrence to verify it holds for all n ≥ 2.
flow:
- ask: Are the two characteristic roots r₁ and r₂ equal?
  "yes": 'Multiply the second basis term by n: aₙ = (α + βn)r^{n}, where r = r₁ = r₂ ≠ 0.'
  "no": 'Use the linear combination of both powers: aₙ = αr₁^{n} + βr₂^{n}.'
```

## Common mistakes

```quarry-counter
- wrong: Since 5n = O(n²) is false, 5n is only O(n).
  why: 'Big-O is an upper bound (like ≤): 5n ≤ 5n² for all n ≥ 1, so 5n = O(n²) is true. What fails is 5n = Θ(n²).'
  right: "5n = O(n) and 5n = O(n²) are both true; use Θ(n) to express a tight bound."
```

## Tips

- Evaluate your closed form at n = 2 and n = 3 and compare against stepping the recurrence by hand from a₀ and a₁ to catch sign or algebra slips right away.
- For a polynomial of degree d with nonzero leading term, drop lower-order terms and leading constants right away for a Θ(n^{d}) target, then pick n₀ large enough that negative lower-order terms stay smaller than half the leading term.

## Reminders

```quarry-remind
- skill: Strong induction and invariants
  text: Strong induction verifies closed-form solutions to recurrences like Fibonacci or Master Theorem bounds.
```

## Practice ladder

```quarry-ladder
- id: discrete-mathematics/combinatorics-recurrences-and-probability/recurrences-and-asymptotic-growth/ladder/repeated-characteristic-root
  title: Solving a recurrence with a repeated root
  q: Solve aₙ = 6a_{n − 1} − 9a_{n − 2} with a₀ = 2 and a₁ = 9.
  steps:
  - do: Characteristic equation r² − 6r + 9 = (r − 3)² = 0 has repeated root r = 3, giving general form aₙ = (α + βn) · 3^{n}.
    because: 'Both 3^{n} and n · 3^{n} satisfy aₙ = 6a_{n − 1} − 9a_{n − 2} (checking n · 3^{n}: 6(n − 1)3^{n − 1} − 9(n − 2)3^{n − 2} = (2(n − 1) − (n − 2))3^{n} = n · 3^{n}), so every combination (α + βn) · 3^{n} does too; for any initial pair (a₀, a₁), choosing α = a₀ and β = a₁/3 − a₀ matches both starting values, and the recurrence uniquely determines all later terms.'
  - do: Use a₀ = 2 ⇒ α = 2; use a₁ = 9 ⇒ (2 + β) · 3 = 9 ⇒ 2 + β = 3 ⇒ β = 1.
    because: Solve directly for α and β from the two initial conditions.
  - do: Conclude aₙ = (2 + n) · 3^{n}.
    because: Substituting α = 2 and β = 1 into the repeated-root general solution aₙ = (α + βn) · 3^{n} yields (2 + n) · 3^{n}.
  a: aₙ = (2 + n) · 3^{n}
  check: 'Verify for all n ≥ 0 directly: at n = 0, (0 + 2) · 3⁰ = 2 = a₀; at n = 1, (1 + 2) · 3¹ = 9 = a₁; and for arbitrary n ≥ 2, 6a_{n − 1} − 9a_{n − 2} = 6(n + 1) · 3^{n − 1} − 9n · 3^{n − 2} = (2(n + 1) − n) · 3^{n} = (n + 2) · 3^{n} = aₙ.'
- id: discrete-mathematics/combinatorics-recurrences-and-probability/recurrences-and-asymptotic-growth/ladder/master-theorem-comparison
  title: Classifying recurrences via the Master Theorem
  q: Use the Master Theorem to give tight Θ bounds for (a) T(n) = 4T(n/2) + n and (b) T(n) = 4T(n/2) + n².
  steps:
  - do: Compute the critical exponent log_{b} a = log₂ 4 = 2 for both recurrences.
    because: a = 4 subproblems of size n/2 (b = 2) yield n^{log₂ 4} = n² leaves.
  - do: 'For (a), combine cost is n¹ (d = 1 < 2), so leaves dominate: T(n) = Θ(n²). For (b), d = 2 = log₂ 4, so all log₂ n + 1 levels (log₂ n internal levels plus the leaf level) balance at Θ(n²) each: T(n) = Θ(n² log n).'
    because: Master Theorem compares combine exponent d directly against log_{b} a.
  a: (a) Θ(n²); (b) Θ(n² log n).
  check: In (a), for n a power of two, internal-level work doubles down to n²/2 while the leaf level has n² base cases (giving n² leaf work when each base case has unit cost, Θ(n²) overall); in (b), the log₂ n internal levels contribute n² work apiece (n² log₂ n altogether) and the single leaf level contributes Θ(n²), giving Θ(n² log n) total.
- id: discrete-mathematics/combinatorics-recurrences-and-probability/recurrences-and-asymptotic-growth/ladder/big-theta-formal-witness-proof
  title: Formal Big-Theta proof requiring n₀ > 1
  q: Prove formally that n² − 10n = Θ(n²) by providing explicit positive constants c₁, c₂ and a threshold n₀ > 1 such that c₁n² ≤ |n² − 10n| ≤ c₂n² for all n ≥ n₀.
  steps:
  - do: 'Upper bound (O(n²)): for all n ≥ 10, n² − 10n ≥ 0 and subtracting 10n ≥ 0 leaves n² − 10n ≤ 1 · n², so take c₂ = 1.'
    because: For n ≥ 10, n² − 10n = n(n − 10) ≥ 0 so |n² − 10n| = n² − 10n, and dropping the subtracted nonnegative term 10n bounds it above by n².
  - do: 'Lower bound (Ω(n²)): require 10n ≤ [[1|2]]n², which simplifies (for n > 0) to n ≥ 20. For all n ≥ 20, n² − 10n ≥ n² − [[1|2]]n² = [[1|2]]n², so take c₁ = [[1|2]] and n₀ = 20.'
    because: Choosing n₀ = 20 guarantees the subtracted linear term 10n is at most half of n², leaving at least [[1|2]]n² for every n ≥ 20 (whereas n₀ = 1 fails because |n² − 10n| = 0 at n = 10, and for c₁ = [[1|2]] it already fails at n = 7 where |49 − 70| = 21 < [[49|2]]).
  - do: 'Combine both bounds: [[1|2]]n² ≤ |n² − 10n| ≤ 1 · n² for all n ≥ 20, proving n² − 10n = Θ(n²).'
    because: Exhibiting positive witnesses c₁ = [[1|2]], c₂ = 1, and threshold n₀ = 20 satisfies the exact definition of Θ(n²).
  a: n² − 10n = Θ(n²) with witnesses c₁ = [[1|2]], c₂ = 1, and n₀ = 20.
  check: 'Verify both inequalities algebraically for all n ≥ 20: n² − (n² − 10n) = 10n > 0 confirms n² − 10n ≤ n², and (n² − 10n) − [[1|2]]n² = [[1|2]]n² − 10n = [[1|2]]n(n − 20) ≥ 0 confirms n² − 10n ≥ [[1|2]]n² (with equality at n = 20, where 20² − 10(20) = 200 = [[1|2]](20²)).'
```

## Flash cards

```quarry-flash
- id: discrete-mathematics/combinatorics-recurrences-and-probability/recurrences-and-asymptotic-growth/flash/repeated-root-general-solution
  q: What is the general solution of a second-order linear homogeneous recurrence with a single repeated nonzero root r ≠ 0?
  a: aₙ = (α + βn)r^{n}, with α and β set by the initial conditions.
- id: discrete-mathematics/combinatorics-recurrences-and-probability/recurrences-and-asymptotic-growth/flash/generating-function-geometric
  q: Which sequence has ordinary generating function G(x) = [[1|1 − 3x]]?
  a: aₙ = 3^{n} (1, 3, 9, 27, ...).
- id: discrete-mathematics/combinatorics-recurrences-and-probability/recurrences-and-asymptotic-growth/flash/master-theorem-merge-sort
  q: What tight bound does the Master Theorem give for T(n) = 8T(n/2) + Θ(n²)?
  a: Θ(n³), because log₂ 8 = 3 exceeds the combine exponent d = 2, so leaf work dominates.
```
