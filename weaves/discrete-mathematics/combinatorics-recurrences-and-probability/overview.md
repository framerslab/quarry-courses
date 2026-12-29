---
id: "584e9a69-d481-54e5-959d-1d94dbb352d1"
slug: overview
title: Combinatorics and probability
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/combinatorics-recurrences-and-probability
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - counting-permutations-and-combinations
  - pigeonhole-and-inclusion-exclusion
  - recurrences-and-asymptotic-growth
  - discrete-probability-and-tail-bounds
---

# Combinatorics and probability

## The story

Counting finite configurations accurately unlocks both algorithm cost analysis and discrete probability. This unit builds permutations, combinations, stars and bars, the pigeonhole principle, inclusion-exclusion, solving linear recurrences, generating-function intuition, asymptotic Big-O and Big-Theta growth, Bayes' theorem, indicator expectations, variance, and Markov and Chebyshev tail bounds.

## In picture-book words

```quarry-eli5
text: |-
  Suppose you build a four-character PIN or deal a five-card hand. Listing every possibility by hand takes hours, yet two core rules (adding counts of mutually exclusive cases, and multiplying stage counts when each stage offers the same number of choices regardless of earlier choices; otherwise counting branches separately) count millions of possibilities in one line.

  Counting rules also prove guarantees without listing anything: put 13 socks into 12 drawers and at least one drawer must hold two socks (the pigeonhole principle). When regions overlap, inclusion-exclusion subtracts each double-counted overlap cleanly.

  The same counting mindset drives recursive algorithms and random events: recurrences express a big task in terms of smaller subproblems, Big-O compares how fast workloads grow, and discrete probability measures the fraction of outcomes in an event whenever a finite sample space has equally likely outcomes (and more generally, on a discrete sample space, sums the probabilities of the outcomes in the event), while expectation and tail bounds predict how tightly random totals cluster around their average.
visual:
  kind: pascal
  params:
    rows: 5
    mark: 4
  caption: Row 4 of Pascal's triangle (1, 4, 6, 4, 1) counts subsets of size k from 4 items and sums to 2⁴ = 16.
```

## The plan

```quarry-plan
know:
- Without repetition, use permutations P(n, k) when order matters and combinations C(n, k) when order does not (choosing k from n distinct items); with repetition, ordered selections of k ≥ 0 items from n ≥ 1 types give n^{k} outcomes, while unordered selections of r ≥ 0 identical items across n ≥ 1 distinct types (or bins) use stars and bars C(r + n − 1, n − 1) = C(r + n − 1, r) (with n = 0 bins, there is 1 empty selection when r = 0 and 0 selections when r > 0).
- The Generalized Pigeonhole Principle guarantees at least ceil(N / k) objects share one of k boxes.
- Inclusion-Exclusion adds single sets, subtracts pairwise intersections, adds triple intersections, and alternates signs to avoid overcounting.
- Second-order constant-coefficient linear homogeneous recurrences aₙ = c₁a_{n − 1} + c₂a_{n − 2} with c₂ ≠ 0 solve via characteristic roots r₁, r₂ (when c₂ = 0, use aₙ = c₁a_{n − 1} directly for n ≥ 2 with the given a₀ and a₁); Master Theorem and Big-O/Theta classify algorithm growth rates.
- Linearity of expectation E[X + Y] = E[X] + E[Y] holds even for dependent variables whenever E[X] and E[Y] are finite (or both sides are well-defined), while Markov and Chebyshev bound tail probabilities from mean and variance alone.
rebuild:
- 'Stars and bars: line up n identical stars and k − 1 divider bars; choosing which k − 1 of the n + k − 1 slots hold bars yields C(n + k − 1, k − 1).'
- 'Linearity of expectation for Binomial(n, p): write X = X₁ + ... + Xₙ where each indicator Xᵢ has E[Xᵢ] = p, giving E[X] = np immediately without summing binomial probabilities.'
sheet:
- 'P(n, k) = [[n!|(n − k)!]], C(n, k) = [[n!|k!(n − k)!]], Binomial Theorem: (x + y)^{n} = ∑_{k=0}^{n} C(n, k) x^{n − k} y^{k}.'
- 'PIE (2 and 3 sets): |A ∪ B| = |A| + |B| − |A ∩ B|; |A ∪ B ∪ C| = |A| + |B| + |C| − |A ∩ B| − |A ∩ C| − |B ∩ C| + |A ∩ B ∩ C|.'
- 'Characteristic equation for aₙ = c₁a_{n − 1} + c₂a_{n − 2}: r² − c₁r − c₂ = 0.'
- 'Bayes'' Theorem (for P(A) > 0, P(B) > 0): P(A | B) = [[P(B &#124; A) · P(A)|P(B)]].'
- 'Markov (X ≥ 0 almost surely, a > 0): P(X ≥ a) ≤ [[E[X]|a]]; Chebyshev (finite μ, 0 < σ < ∞, k > 0): P(|X − μ| ≥ kσ) ≤ [[1|k²]].'
devices:
- 'At least one = Total − None: when a prompt asks for ''at least one'', count the complement and subtract from the total instead of adding overlapping cases.'
- Divide out k! when every unordered outcome has exactly k! ordered representations (with repetition, different unordered outcomes can have different numbers of orderings, so dividing by k! fails).
- Expectation adds whenever the expectations are finite (even under dependence); for finite variances, independence guarantees Var(X + Y) = Var(X) + Var(Y), while zero covariance is the exact condition (dependent variables can still have zero covariance).
```

## Refreshers

```quarry-refresh
id: discrete-mathematics/combinatorics-recurrences-and-probability/refresh/factorials-and-cancellation
title: Factorials and ratio cancellation
plain: 'Picture arranging books on a shelf or awarding gold, silver, and bronze medals out of 10 runners: the factorial n! = n · (n − 1) · ... · 2 · 1 counts all linear orderings of n distinct items (with 0! = 1 by convention). To count only the top 3 medalists from 10 runners, dividing 10! by the 7! orderings of the unplaced runners cancels 7! from numerator and denominator, leaving 10 · 9 · 8 directly instead of multiplying out millions first; in general, dividing n! by k! (for k ≤ n) cancels k! to leave the integer product n · (n − 1) · ... · (k + 1). In combination counts C(n, k) = [[n!|k!(n − k)!]] (the number of unordered k-item choices from n items), canceling the larger of the two denominator factorials against n! shrinks the arithmetic before reducing.'
why: Computing 12! = 479,001,600 before dividing by 9! wastes multiplications (and by 13! = 6,227,020,800 factorials already overflow a signed 32-bit integer), whereas canceling 9! leaves 12 · 11 · 10 = 1,320 instantly.
steps:
- 'The problem: simplify [[10!|7! · 3!]] without computing 10! in full.'
- 'Expand 10! down to the larger denominator factorial 7!: 10! = 10 · 9 · 8 · 7!.'
- Cancel 7! from numerator and denominator, leaving [[10 · 9 · 8|3 · 2 · 1]].
- 'Simplify 3 into 9 (giving 3) and 2 into 8 (giving 4): 10 · 3 · 4 = 120.'
- 'Check: multiplying 120 by 3! = 6 gives 720, which equals the numerator product 10 · 9 · 8 = 720.'
tryit:
- id: discrete-mathematics/combinatorics-recurrences-and-probability/refresh/factorials-and-cancellation/try/simplify-9-fact-over-6-fact
  q: Compute [[9!|6!]].
  a: "9 · 8 · 7 = 504."
- id: discrete-mathematics/combinatorics-recurrences-and-probability/refresh/factorials-and-cancellation/try/why-zero-factorial-is-one
  q: Why is 0! defined as 1 rather than 0?
  a: There is exactly 1 way to arrange zero objects (the empty arrangement), and 0! = 1 keeps C(n, n) = [[n!|n! · 0!]] = 1 valid.
counter:
- wrong: '[[8!|4!]] = 2! = 2.'
  why: Factorials do not divide termwise inside the symbol.
  right: '[[8!|4!]] = 8 · 7 · 6 · 5 = 1,680.'
tips:
- Always cancel the larger factorial in the denominator first before multiplying any remaining factors.
- 'Remember C(n, k) = C(n, n − k): computing C(100, 98) is identical to computing C(100, 2) = 4,950.'
visual:
  kind: stage_tiles
  params:
    stages:
    - - Rewrite 10!
      - "10 · 9 · 8 · 7!"
    - - Cancel 7!
      - (10·9·8) / 6
    - - Reduce
      - "10 · 3 · 4 = 120"
  caption: Canceling 7! before multiplying evaluates C(10, 3) = 120 mentally.
```

```quarry-refresh
id: discrete-mathematics/combinatorics-recurrences-and-probability/refresh/logarithms-and-geometric-sums
title: Logarithms and geometric series
plain: 'Picture folding a 16-inch strip of paper in half repeatedly until it reaches 1 inch (16 → 8 → 4 → 2 → 1 takes 4 folds), or bouncing a ball whose height halves on every rebound: when n = 2^{k} for a nonnegative integer k, the base-2 logarithm log₂ n counts how many exact halvings take n down to 1, and in general for any n > 0, log₂ n = k iff 2^{k} = n (for example, log₂ 3 lies between 1 and 2 because 2¹ = 2 < 3 < 4 = 2²). Adding successive powers of a constant ratio r, where each term is the previous term times r (like a bouncing ball''s successive heights) gives the finite geometric sum ∑_{i=0}^{k} r^{i} = [[r^{k+1} − 1|r − 1]] for r ≠ 1, and when |r| < 1 letting k → ∞ gives the infinite geometric sum ∑_{i=0}^{∞} r^{i} = [[1|1 − r]]. Both appear constantly when solving divide-and-conquer recurrences.'
why: For a divide-and-conquer recurrence T(n) = aT(n/b) + n^{d} (with n a power of b), each call branches into a child calls of size n/b, so total work per internal level multiplies by a / b^{d} from one level to the next across log_{b} n internal levels (log_{b} n + 1 levels including the leaves); geometric sums reveal whether the root, the leaves, or all levels together dominate total runtime.
steps:
- 'The problem: evaluate 1 + 2 + 4 + 8 + 16 + 32 using the geometric sum formula.'
- Identify first term 1, ratio r = 2, and highest exponent k = 5 (since 2⁵ = 32).
- 'Substitute into [[r^{k+1} − 1|r − 1]]: [[2⁶ − 1|2 − 1]] = 64 − 1 = 63.'
- Notice that the total 63 is 1 less than twice the largest term 32.
- 'Check by direct addition: 1 + 2 + 4 + 8 + 16 + 32 = 63.'
tryit:
- id: discrete-mathematics/combinatorics-recurrences-and-probability/refresh/logarithms-and-geometric-sums/try/log2-of-1024
  q: Evaluate log₂(1,024).
  a: "10, because 2^{10} = 1,024."
- id: discrete-mathematics/combinatorics-recurrences-and-probability/refresh/logarithms-and-geometric-sums/try/infinite-geometric-half
  q: What is the infinite sum 1 + [[1|2]] + [[1|4]] + [[1|8]] + ...?
  a: Taking the limit as k → ∞ of the partial sums [[1 − (1/2)^{k+1}|1 − 1/2]] gives [[1|1 − 1/2]] = 2, so a geometrically shrinking tree is dominated by its root.
counter:
- wrong: A recursion tree with work n + [[n|2]] + [[n|4]] + ... takes Θ(n log n) total work.
  why: Because the work halves at each level, the geometric sum is bounded by 2n = Θ(n), not Θ(n log n).
  right: Summing the halving terms gives n + [[n|2]] + [[n|4]] + ... < 2n, so the total work is Θ(n).
tips:
- For r > 1, the last term dominates a geometric sum; for 0 < r < 1, the first term dominates.
- Base changes in logarithms only multiply by a constant (log₂ n = log₁₀ n / log₁₀ 2), so Big-O drops the log base.
visual:
  kind: fntable
  params:
    in: "n"
    out: log₂ n
    x:
    - 1
    - 2
    - 4
    - 8
    - 16
    - 32
    "y":
    - 0
    - 1
    - 2
    - 3
    - 4
    - 5
    eval:
    - 16
  caption: Doubling the input n adds only 1 to log₂ n, capturing how binary halving depth grows slowly.
```

## Vocabulary

```quarry-vocab
- id: discrete-mathematics/combinatorics-recurrences-and-probability/term/binomial-coefficient
  term: binomial coefficient
  pronunciation: by-NOH-mee-ul koh-uh-FISH-unt
  plain: The count C(n, k) = [[n!|k!(n − k)!]] of k-element subsets of an n-element set, also the coefficient of x^{k} y^{n − k} in (x + y)^{n}.
  like: Choosing k teammates for a starting squad out of n players where positions are interchangeable.
  example: C(5, 2) = [[5 · 4|2 · 1]] = 10 distinct pairs from 5 items.
  visual:
    kind: pascal
    params:
      rows: 5
      mark: 5
    caption: 'Row 5 displays all six binomial coefficients C(5, k): 1, 5, 10, 10, 5, 1.'
- id: discrete-mathematics/combinatorics-recurrences-and-probability/term/pigeonhole-principle
  term: pigeonhole principle
  pronunciation: PIJ-un-hohl PRIN-suh-pul
  plain: If N objects are placed into k boxes with N > k, at least one box contains at least 2 objects (more generally, at least ceil(N / k) objects).
  like: Assigning 367 people to 366 possible birthdays forces at least two people to share a birthday.
  example: Among 25 students born across 12 months, at least one month holds ceil(25/12) = 3 students.
  visual:
    kind: grouped_marks
    params:
      groups: 4
      solid: 2
      open: 0
      loose: 1
      label: Boxes
    caption: Placing 9 items across 4 boxes leaves 1 extra mark that forces at least one box to hold 3 items.
- id: discrete-mathematics/combinatorics-recurrences-and-probability/term/recurrence-relation
  term: recurrence relation
  pronunciation: rih-KUR-uns rih-LAY-shun
  plain: An equation defining the n-th term aₙ of a sequence in terms of earlier terms like a_{n − 1} and a_{n − 2}, paired with initial conditions.
  like: A savings account rule computing next month's balance from this month's balance plus interest.
  example: 'Fibonacci recurrence: Fₙ = F_{n − 1} + F_{n − 2} with F₀ = 0, F₁ = 1.'
  visual:
    kind: fntable
    params:
      in: "n"
      out: Fₙ
      x:
      - 0
      - 1
      - 2
      - 3
      - 4
      - 5
      - 6
      "y":
      - 0
      - 1
      - 1
      - 2
      - 3
      - 5
      - 8
      eval:
      - 6
    caption: From F₂ onward, each Fibonacci term adds the two entries immediately to its left (such as 3 + 5 = 8), starting from the initial values F₀ = 0 and F₁ = 1.
- id: discrete-mathematics/combinatorics-recurrences-and-probability/term/big-o-notation
  term: Big-O and Big-Theta
  pronunciation: big OH and big THAY-tuh
  plain: f(n) = O(g(n)) means f grows at most as fast as a constant multiple of g for large n; f(n) = Θ(g(n)) means g bounds f tightly both above and below.
  like: Comparing how greeting each of n guests once (Θ(n)) scales against introducing every pair of guests (Θ(n²)), while ignoring a fixed five-minute setup time.
  example: "3n² + 20n + 5 = Θ(n²) because for n ≥ 1, 3n² ≤ 3n² + 20n + 5 ≤ 28n²."
  visual:
    kind: graph
    params:
      fn: square
      a: 1
      xr:
      - 0
      - 5
      yr:
      - 0
      - 25
      compare:
        fn: line
        m: 3
        c: 2
    caption: Quadratic growth n² (solid) crosses linear growth 3n + 2 (dashed) at n = (3 + √{17})/2 ≈ 3.56, so for every integer n ≥ 4, n² exceeds 3n + 2.
- id: discrete-mathematics/combinatorics-recurrences-and-probability/term/indicator-random-variable
  term: indicator random variable
  pronunciation: IN-dih-kay-ter RAN-dum VAIR-ee-uh-bul
  plain: A 0/1 random variable I_{A} equal to 1 when event A occurs and 0 otherwise, whose expectation equals P(A) directly.
  like: A scoreboard light that flips to 1 when a specific trial succeeds and stays 0 otherwise.
  example: For a fair coin, if Iᵢ = 1 when flip i is Heads, then E[Iᵢ] = P(Heads) = [[1|2]] (for a general coin, E[Iᵢ] = P(Heads)).
  visual:
    kind: value_rows
    params:
      headings:
      - Outcome
      - I(A)
      - Probability
      rows:
      - - Event A occurs
        - "1"
        - p
      - - Event A fails
        - "0"
        - "1 − p"
      focus:
      - 1
    caption: Because 1 · p + 0 · (1 − p) = p, an indicator's expected value equals its event probability.
- id: discrete-mathematics/combinatorics-recurrences-and-probability/term/variance
  term: variance
  pronunciation: VAIR-ee-uns
  plain: 'For a random variable with finite second moment E[X²] < ∞, the expected squared spread from its mean: Var(X) = E[(X − μ)²] = E[X²] − (E[X])², with standard deviation σ = √{Var(X)}.'
  like: Measuring how tightly darts cluster around their own average landing point (a tight cluster off to one side still has low variance, even if it misses the bullseye).
  example: For a fair coin indicator (p = 0.5), E[X] = 0.5 and Var(X) = 0.5(1 − 0.5) = 0.25.
  visual:
    kind: vega_lite
    params:
      spec:
        title: Tight vs wide spread (mean = 3)
        data:
          values:
          - x: "1"
            p: 0.2
            g: Wide
          - x: "2"
            p: 0.2
            g: Wide
          - x: "3"
            p: 0.2
            g: Wide
          - x: "4"
            p: 0.2
            g: Wide
          - x: "5"
            p: 0.2
            g: Wide
          - x: "2"
            p: 0.25
            g: Tight
          - x: "3"
            p: 0.5
            g: Tight
          - x: "4"
            p: 0.25
            g: Tight
        mark: bar
        encoding:
          x:
            field: x
            type: nominal
            title: Outcome
          "y":
            field: p
            type: quantitative
            title: Probability
          color:
            field: g
            type: nominal
          xOffset:
            field: g
            type: nominal
    caption: Both share mean 3, yet the tight distribution has far smaller variance than the flat uniform one.
```
