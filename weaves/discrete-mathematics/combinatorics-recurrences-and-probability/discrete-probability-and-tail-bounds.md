---
id: "46b11d7e-ab42-5dec-b5cd-7cd977d1f001"
slug: discrete-probability-and-tail-bounds
title: Discrete probability and tail bounds
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/combinatorics-recurrences-and-probability/discrete-probability-and-tail-bounds
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Discrete probability and tail bounds

## In plain words

Compare flipping a coin 10 times to count heads with rolling a die until the first 6 appears: both repeat independent trials with a fixed success probability p, yet the first fixes the number of trials (**binomial**) while the second waits for the first success (**geometric**). **Discrete probability** assigns nonnegative weights summing to 1 across distinct outcomes. When an alarm fires that can be either a true fault or a false alert, narrowing attention to alarm-firing runs computes **conditional probability**, and flipping a monitor's accuracy into the chance of a real fault given an alert uses **Bayes' theorem**. A **random variable** attaches a number to each outcome: its **expectation** E[X] gives its long-run average across independent repetitions, and its **variance** Var(X) measures spread around that average. Finally, a **tail probability** measures the chance that a random outcome crosses an extreme upper threshold P(X ≥ a) or lower threshold P(X ≤ a), and **Markov's** and **Chebyshev's inequalities** bound those extreme tail chances from the mean and variance alone.

## Picture

```quarry-visual
kind: vega_lite
params:
  spec:
    title: Binomial(n=6, p=0.5) with mean 3
    data:
      values:
      - k: 0
        prob: 0.015625
      - k: 1
        prob: 0.09375
      - k: 2
        prob: 0.234375
      - k: 3
        prob: 0.3125
      - k: 4
        prob: 0.234375
      - k: 5
        prob: 0.09375
      - k: 6
        prob: 0.015625
    layer:
    - mark: bar
      encoding:
        x:
          field: k
          type: quantitative
          title: Heads k
        "y":
          field: prob
          type: quantitative
          title: P(X = k)
    - mark: rule
      data:
        values:
        - k: 3
      encoding:
        x:
          field: k
          type: quantitative
caption: Binomial(6, 0.5) concentrates tightly around its mean μ = 3 (solid line), with small tail mass at 0 and 6.
```

![Binomial(n=6, p=0.5) with mean 3. P(X = k) by Heads k. 0.015625 at 0, 0.09375 at 1, 0.234375 at 2, 0.3125 at 3, 0.234375 at 4, 0.09375 at 5 and 0.015625 at 6. An upright line at 3.](./assets/diagrams/discrete-probability-and-tail-bounds-picture-1.svg)

## Why it works

Randomized algorithms, spam filters, medical screening tests, and reliability engineering all rest on discrete probability. Linearity of expectation lets you compute average collision, match, or runtime counts without tracking tangled joint distributions, while tail bounds turn limited summary statistics into worst-case failure guarantees when the full distribution is unknown (tightness depends on the threshold and available moments, and loose bounds can equal or exceed 1).

## The rule

Over a countable sample space (writing ~A for the complement of event A): conditional (P(B) > 0): P(A | B) = [[P(A ∩ B)|P(B)]]; Bayes (P(A) > 0, P(B) > 0): P(A | B) = [[P(B &#124; A)P(A)|P(B)]]. Independence: events A and B are independent iff P(A ∩ B) = P(A)P(B); discrete random variables X and Y are independent iff P(X = x, Y = y) = P(X = x)P(Y = y) for all values x, y. Expectation: E[X] = ∑_{x} x · P(X = x) when E[|X|] = ∑_{x} |x| · P(X = x) < ∞. Linearity: E[X + Y] = E[X] + E[Y] whenever E[X] and E[Y] are finite (or both sides are well-defined), even under dependence. For finite variances, Var(X + Y) = Var(X) + Var(Y) + 2 · Cov(X, Y), where Cov(X, Y) = E[(X − E[X])(Y − E[Y])] = E[XY] − E[X]E[Y]; independence implies Cov(X, Y) = 0, and Var(X + Y) = Var(X) + Var(Y) whenever Cov(X, Y) = 0. Tail probabilities P(X ≥ a) and P(X ≤ a) are defined for any random variable even without a finite mean; Markov (X ≥ 0 almost surely, meaning P(X ≥ 0) = 1, and a > 0): P(X ≥ a) ≤ [[E[X]|a]]; Chebyshev (finite mean μ, 0 < σ < ∞, k > 0): P(|X − μ| ≥ kσ) ≤ [[1|k²]].

## How to do it

1. To evaluate P(A | B), first write out both events explicitly and identify their overlap A ∩ B (for example, on a fair 6-sided die with A = {6} and B = {2, 4, 6}, the overlap is A ∩ B = {6} of probability 1/6 inside P(B) = 3/6, giving P(A | B) = (1/6)/(3/6) = 1/3).
2. Apply Bayes' Theorem by expanding the denominator with the Law of Total Probability: P(B) = P(B ∩ A) + P(B ∩ ~A), which equals P(B | A)P(A) + P(B | ~A)P(~A) whenever P(A) > 0 and P(~A) > 0.
3. To find an expectation from a probability table, multiply each possible value by its probability and sum across all outcomes; for a 0/1 indicator I_{A}, the zero outcome drops out and leaves E[I_{A}] = P(A).
4. Decompose a complicated count X into a sum of 0/1 indicator variables X = I₁ + ... + Iₙ and apply linearity E[X] = ∑ P(Aᵢ), even when the indicators depend on each other.
5. Match the trial model before applying standard formulas: for n independent trials with fixed success probability p per trial, the success count follows Binomial(n, p) with mean np and variance np(1 − p); for independent trials with fixed success probability p > 0 repeated until the first success, the trial count follows Geometric(p) with mean [[1|p]] and variance [[1 − p|p²]].
6. Bound tail probabilities from mean and variance: for X ≥ 0 and a > 0, split E[X] = ∑_{x < a} x · P(X = x) + ∑_{x ≥ a} x · P(X = x); because X ≥ 0 makes every term in the first sum nonnegative (so ∑_{x < a} x · P(X = x) ≥ 0) and replacing each x ≥ a by a gives ∑_{x ≥ a} x · P(X = x) ≥ a · P(X ≥ a), we get E[X] ≥ a · P(X ≥ a) and Markov's bound P(X ≥ a) ≤ E[X]/a. Applying the same split to the nonnegative variable (X − μ)² with threshold t² > 0 gives Chebyshev's bound P(|X − μ| ≥ t) ≤ Var(X)/t².

## Table

```quarry-table
head:
- Distribution / Bound
- Mean / Formula
- Variance / Condition
rows:
- - Bernoulli(p) (single trial)
  - E[X] = p
  - Var(X) = p(1 − p)
- - Binomial(n, p) (successes in n independent fixed-p trials)
  - E[X] = np, P(X = k) = C(n, k)p^{k}(1 − p)^{n − k} (for 0 < p < 1; at endpoints, Binomial(n, 0) = 0 and Binomial(n, 1) = n with probability 1, matching empty-product 0⁰ = 1)
  - Var(X) = np(1 − p)
- - Geometric(p) (trials to first success, independent fixed p, 0 < p ≤ 1)
  - E[X] = [[1|p]], P(X = k) = (1 − p)^{k − 1}p for k = 1, 2, ... (for 0 < p < 1; at p = 1, Geometric(1) = 1 with probability 1, matching empty-product 0⁰ = 1)
  - Var(X) = [[1 − p|p²]] (memoryless)
- - Markov's inequality
  - P(X ≥ a) ≤ [[E[X]|a]]
  - Requires X ≥ 0 and a > 0
- - Chebyshev's inequality
  - P(|X − μ| ≥ t) ≤ [[Var(X)|t²]]
  - Any X with finite μ, σ² and t > 0
```

## Worked example

```quarry-example
id: discrete-mathematics/combinatorics-recurrences-and-probability/discrete-probability-and-tail-bounds/example
title: Bayes' Theorem on a rare-event screening test
q: A server fault occurs in 2% of runs. An automated monitor flags 95% of real faults and falsely flags 5% of healthy runs. Given that the monitor fires an alert, what is the probability a real fault occurred?
steps:
- do: 'Record priors and likelihoods: P(F) = 0.02, P(~F) = 0.98, P(A | F) = 0.95, and P(A | ~F) = 0.05.'
  because: Separating base rate P(F) from test accuracy avoids base-rate neglect.
- do: Compute total alert probability P(A) = P(A | F)P(F) + P(A | ~F)P(~F) = (0.95)(0.02) + (0.05)(0.98) = 0.019 + 0.049 = 0.068.
  because: An alert comes from either a true fault or a false alarm.
- do: 'Apply Bayes'' Theorem: P(F | A) = [[0.019|0.068]] = [[19|68]] ≈ 0.2794 (about 27.9%).'
  because: Divide the true-positive branch by all alert branches.
a: '[[19|68]] (approximately 27.9%).'
check: Out of 1,000 runs, expect 20 faults (19 flagged) and 980 healthy runs (49 falsely flagged), giving 19 / (19 + 49) = 19/68.
```

## The trap

Confusing disjoint (mutually exclusive) events with independent events, or equating P(A | B) with P(B | A).

## Other ways to see it

```quarry-ways
- label: As a Bayes probability tree
  text: 'When a disease affects 1% of people and a test has 99% sensitivity and 5% false-positive rate, a probability tree exposes why false positives outnumber true positives: 0.99 · 0.01 = 0.0099 true positives versus 0.05 · 0.99 = 0.0495 false positives.'
  visual:
    kind: mermaid
    params:
      source: |-
        flowchart LR
          P[Population] -->|1% Sick| S[Sick]
          P -->|99% Well| W[Well]
          S -->|99% Pos| TP((0.0099 TP))
          S -->|1% Neg| FN((0.0001 FN))
          W -->|5% Pos| FP((0.0495 FP))
          W -->|95% Neg| TN((0.9405 TN))
      title: Bayes base-rate tree
    caption: All four leaves sum to 1 (0.0099 + 0.0001 + 0.0495 + 0.9405), and with a 1% base rate, false positives (0.0495) are five times more common than true positives (0.0099).
- label: As linearity of expectation on dependent events
  text: Suppose n guests grab hats uniformly at random from a pile. For n ≥ 2, whether guest 1 gets their own hat affects guest 2's odds, so the indicators I₁, ..., Iₙ are not independent (when n = 1, there is only one indicator and no second guest). Yet E[Iᵢ] = 1/n for every guest, so by linearity of expectation E[matches] = n · (1/n) = 1 for every n ≥ 1 (even n = 1,000,000).
```

## Ways to say and write it

```quarry-forms
words: Bayes inverts conditional probabilities using base rates; indicator variables turn complex expectations into direct sums; Markov and Chebyshev bound rare extremes.
sentence: Linearity of expectation splits an average count of overlapping events into a sum of indicator expectations even under dependence, whereas joint event probabilities use P(A ∩ B) = P(A)P(B | A) when P(A) > 0 (or P(A | B)P(B) when P(B) > 0), which simplifies to P(A)P(B) under independence.
math:
- P(A | B) = [[P(B &#124; A)P(A)|P(B &#124; A)P(A) + P(B &#124; ~A)P(~A)]] (P(A), P(~A), P(B) > 0)
- E[∑ Iᵢ] = ∑ P(Aᵢ); Var(X) = E[X²] − (E[X])² (when E[X²] < ∞)
analogy: 'Markov''s bound is like knowing a room''s average wealth is $100: at most half the room can hold $200 or more if nobody has negative wealth.'
```

## Strategy

```quarry-strategy
title: Choosing the right probability tool
steps:
- If a problem flips 'P(Test+ | Disease)' to ask 'P(Disease | Test+)', set up Bayes' Theorem with Total Probability.
- If asked for the expected count of matching pairs, fixed points, or collisions, define 0/1 indicators and sum their probabilities.
- 'When finding Var(X + Y) for dependent indicators I_{A} and I_{B}, test whether covariance vanishes by checking E[I_{A}I_{B}] = P(A ∩ B) directly against P(A)P(B): for two cards drawn without replacement from 52, P(both Aces) = (4/52)(3/51) < (4/52)², so Cov(I₁, I₂) < 0 and you must include + 2 · Cov(I₁, I₂) rather than adding Var(I₁) + Var(I₂) alone.'
flow:
- ask: Do you know finite Var(X) in addition to E[X]?
  "yes": For a > μ, translate X ≥ a to deviation t = a − μ and compute Chebyshev's bound Var(X) / t² (comparing against Markov's E[X]/a when X ≥ 0 to keep the tighter valid bound).
  "no": Confirm X ≥ 0 almost surely and a > 0, then apply Markov's inequality P(X ≥ a) ≤ E[X] / a.
```

## Common mistakes

```quarry-counter
- wrong: Rolling a 2 and rolling a 5 on the same single roll of a fair 6-sided die are disjoint, so they must be independent.
  why: On one roll of a fair 6-sided die, the events {2} and {5} are disjoint so P({2} ∩ {5}) = 0, whereas P({2}) · P({5}) = [[1|6]] · [[1|6]] = [[1|36]] ≠ 0 (on one roll of a loaded die, the product is P({2})P({5}), which is nonzero whenever both faces have positive probability and can equal 0 if a face has probability 0).
  right: 'Positive-probability disjoint events are dependent, not independent: knowing one occurs forces the other''s conditional probability to 0, so P(A ∩ B) = 0 ≠ P(A)P(B).'
```

## Tips

- Check for zero-probability events before conditioning: if P(A) = 0, then P(B | A) is undefined (so do not write P(A)P(B | A)), yet the intersection probability is immediately P(A ∩ B) = 0 (since A ∩ B ⊆ A) and A is automatically independent of every event B (as 0 = 0 · P(B)).
- Never apply Markov's inequality unless X ≥ 0 almost surely: taking negative values with positive probability removes the guarantee (even though the inequality can happen to hold for some signed variables, it fails when negative outcomes pull E[X] down; for instance, X ∈ {−10, 2} equally likely has E[X] = −4, making E[X]/2 = −2 < 1/2 = P(X ≥ 2)).

## Reminders

```quarry-remind
- skill: Counting, permutations, combinations
  text: The Binomial distribution probability C(n, k)p^{k}(1 − p)^{n − k} counts all k-success orderings with C(n, k).
```

## Practice ladder

```quarry-ladder
- id: discrete-mathematics/combinatorics-recurrences-and-probability/discrete-probability-and-tail-bounds/ladder/linearity-expected-hat-matches
  title: Indicator expectation for rank matches across two shuffled decks
  q: Two standard 52-card decks (13 ranks, 4 suits each) are shuffled independently into uniformly random orders (each of the 52! permutations equally likely) and turned over one card at a time. What is the expected number of positions where both decks show the same rank (regardless of suit)?
  steps:
  - do: For each position i ∈ {1..52}, define indicator Iᵢ = 1 if deck 1 and deck 2 show the same rank at position i, else 0.
    because: The total number of rank matches is X = I₁ + I₂ + ... + I₅₂.
  - do: Compute E[Iᵢ] = P(same rank at position i) = [[4|52]] = [[1|13]] for every position i ∈ {1..52}.
    because: Because the two decks are shuffled independently and uniformly, conditioning on deck 1's card at position i leaves all 52 cards of deck 2 equally likely at position i, and 4 of those 52 cards share that card's rank.
  - do: 'Apply linearity of expectation: E[X] = ∑_{i=1}^{52} [[1|13]] = 52 · [[1|13]] = 4.'
    because: Linearity holds for finite expectations even though matches at different positions are dependent.
  a: "4 rank matches on average."
  check: Fix deck 1. Across all 52! equally likely orders of deck 2, each of the 52 positions matches 4 cards in deck 2, and each matching card sits at that position in 51! orders, giving 52 · 4 · 51! = 4 · 52! total rank matches and mean 4.
- id: discrete-mathematics/combinatorics-recurrences-and-probability/discrete-probability-and-tail-bounds/ladder/geometric-expected-rolls
  title: Geometric distribution waiting time
  q: You make independent rolls of a fair 6-sided die until you see a 6. What is the probability it takes exactly 4 rolls, and what is the expected number of rolls?
  steps:
  - do: 'Model with Geometric(p = [[1|6]]): 3 failures followed by 1 success gives P(X = 4) = ([[5|6]])³([[1|6]]) = [[125|1,296]] ≈ 0.0965.'
    because: Rolls are independent with failure probability [[5|6]] and success probability [[1|6]].
  - do: Compute the expected waiting time E[X] = [[1|p]] = [[1|1/6]] = 6 rolls.
    because: 'First confirm μ = E[X] is finite (the direct partial-sum check below shows every partial sum Mₙ = ∑_{j=1}^{n} j · (5/6)^{j − 1}(1/6) stays below 6 and converges, making subtraction of (5/6)μ valid). Because die rolls are independent, failing on the first roll leaves future rolls distributed identically to the start (memorylessness): roll 1 succeeds with probability 1/6 (1 roll total) or fails with probability 5/6 (1 roll plus μ expected remaining rolls), giving μ = 1 + (5/6)μ, which solves to (1/6)μ = 1 and μ = 6 (in general E[X] = 1/p).'
  a: P(X = 4) = [[125|1,296]] and E[X] = 6 rolls.
  check: 'Direct count for P(X = 4): 5³ · 1 = 125 four-roll sequences end in the first 6 out of 6⁴ = 1,296 equally likely sequences, giving 125/1,296. For the mean, evaluate the finite partial sum Mₙ = ∑_{j=1}^{n} j · (5/6)^{j − 1}(1/6) directly: subtracting (5/6)Mₙ term by term gives (1/6)Mₙ = (1/6)(∑_{k=0}^{n − 1} (5/6)^{k} − n(5/6)^{n}), so multiplying by 6 and applying the finite geometric sum yields Mₙ = 6(1 − (5/6)^{n}) − n(5/6)^{n} = 6 − (n + 6)(5/6)^{n}. Because (5/6)^{n} decays exponentially faster than n + 6 grows, (n + 6)(5/6)^{n} → 0 as n → ∞, proving E[X] = lim_{n → ∞} Mₙ = 6 is finite and equals 6.'
- id: discrete-mathematics/combinatorics-recurrences-and-probability/discrete-probability-and-tail-bounds/ladder/markov-vs-chebyshev-coin-flips
  title: Comparing Markov and Chebyshev bounds
  q: Make 100 independent flips of a fair coin and let X be the number of Heads. Bound P(X ≥ 70) using both Markov's inequality and Chebyshev's inequality.
  steps:
  - do: 'Compute Binomial(100, 0.5) parameters: μ = E[X] = 50 and Var(X) = 100(0.5)(0.5) = 25 (so σ = 5).'
    because: Each flip is independent with p = 0.5.
  - do: 'Markov bound: since X ≥ 0, P(X ≥ 70) ≤ [[50|70]] = [[5|7]] (about 0.7143, so at most 0.715).'
    because: Markov uses only nonnegativity and the mean μ = 50.
  - do: 'Chebyshev bound: X ≥ 70 implies |X − 50| ≥ 20 = 4σ, so P(X ≥ 70) ≤ P(|X − 50| ≥ 20) ≤ [[25|20²]] = [[25|400]] = [[1|16]] = 0.0625.'
    because: Every outcome with X ≥ 70 lies at least 70 − 50 = 20 units away from the mean μ = 50, so {X ≥ 70} is a subset of {|X − 50| ≥ 20} and Chebyshev's two-sided bound Var(X)/t² = 25/400 also bounds the requested upper tail.
  a: 'Markov: ≤ [[5|7]] (at most 0.715); Chebyshev: ≤ [[1|16]] = 0.0625.'
  check: For Markov, since X ≥ 0, outcomes with X ≥ 70 alone contribute at least 70 · P(X ≥ 70) to E[X] = 50, confirming P(X ≥ 70) ≤ 50/70 = 5/7. For Chebyshev, X ≥ 70 lies at least 4σ = 20 above μ = 50, giving two-sided bound 1/4² = 1/16 = 0.0625 (and because Binomial(100, 0.5) is symmetric around 50, the one-sided tail is at most 0.03125).
```

## Flash cards

```quarry-flash
- id: discrete-mathematics/combinatorics-recurrences-and-probability/discrete-probability-and-tail-bounds/flash/linearity-requires-independence
  q: Does E[X + Y] = E[X] + E[Y] require X and Y to be independent?
  a: No. Linearity holds for dependent as well as independent random variables whenever E[X] and E[Y] are finite (or more generally whenever both sides are well-defined).
- id: discrete-mathematics/combinatorics-recurrences-and-probability/discrete-probability-and-tail-bounds/flash/markov-requirement
  q: What condition must X satisfy to apply Markov's inequality P(X ≥ a) ≤ E[X] / a?
  a: X ≥ 0 almost surely (nonnegative with probability 1) and a > 0.
- id: discrete-mathematics/combinatorics-recurrences-and-probability/discrete-probability-and-tail-bounds/flash/chebyshev-three-sigma
  q: By Chebyshev's inequality, for a random variable with finite mean and positive finite standard deviation 0 < σ < ∞, what is the maximum probability it lands at least 3 standard deviations from its mean?
  a: At most [[1|3²]] = [[1|9]] (about 11.1%). (If σ = 0, the event |X − μ| ≥ 3σ reduces to |X − μ| ≥ 0, which has probability 1.)
```
