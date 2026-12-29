---
id: "617f6563-8dff-575c-92be-f87fecdf72a9"
slug: probability-rules-and-independence
title: Probability rules and independence
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: statistics/probability-and-random-variables/probability-rules-and-independence
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  keystone: true
---

# Probability rules and independence

## In plain words

Picture a square floor of area 1 with two painted regions, one for event A and one for event B, that can overlap by any amount (or not at all). **Probability** assigns each event a number from 0 to 1 representing its long-run share across independent trials that each give the event the same probability: the fraction of the floor covered by its region. To find the area covered by A or B, the **general addition rule** adds both areas and subtracts their overlap so the shared patch is not counted twice. For **independence**, picture A painted as vertical stripes across the full height of the floor and B as horizontal stripes across the full width: when P(A) > 0, the horizontal B stripes cover the exact same fraction of the vertically striped A region as they do of the whole floor, so learning that A happened does not change the chance of B; for all cases (including P(A) = 0), independence is defined by P(A ∩ B) = P(A) · P(B).

## Picture

```quarry-visual
kind: area
params:
  rows:
  - News (0.40)
  - No News (0.60)
  cols:
  - Sports (0.35)
  - No Sports (0.65)
  cells:
  - - "0.14"
    - "0.26"
  - - "0.21"
    - "0.39"
caption: 'Probability rectangle for News (0.40) and Sports (0.35): overlap 0.14 equals 0.40 × 0.35.'
```

![Probability rectangle for News (0.40) and Sports (0.35): overlap 0.14 equals 0.40 × 0.35.](./assets/diagrams/probability-rules-and-independence-picture-1.svg)

## Why it works

Every valid probability model obeys three axioms: probabilities are nonnegative (P(A) ≥ 0), the entire sample space has total probability 1, and for any countable collection of pairwise disjoint (mutually exclusive) events, the probability of their union equals the sum of their probabilities (countable additivity). Applying normalization and additivity to A and its complement A^{c} gives P(A) + P(A^{c}) = 1, so P(A) = 1 − P(A^{c}) ≤ 1 and every probability lies in [0, 1]. When two events overlap, adding P(A) + P(B) counts the intersection A ∩ B twice, so subtracting P(A ∩ B) once restores the true union probability. Checking independence by comparing P(A ∩ B) against P(A) · P(B) separates genuine independence from disjointness: two disjoint events with positive probabilities (P(A) > 0 and P(B) > 0) can never be independent, because P(A ∩ B) = 0 while P(A) · P(B) > 0, so seeing one rules out the other.

## The rule

For any events A and B: 0 ≤ P(A) ≤ 1, P(S) = 1, **complement** P(A^{c}) = 1 − P(A), and **addition rule** P(A ∪ B) = P(A) + P(B) − P(A ∩ B). Under the **Law of Large Numbers**, when an event has the same probability p on every trial, its relative frequency over many independent trials approaches p; on a finite sample space where every elementary outcome has positive probability, 0 means impossible and 1 means certain, whereas in general (including continuous models) a nonempty event can have probability 0 with long-run frequency 0. Events A and B are **mutually exclusive (disjoint)** if A ∩ B = ∅ (they share no outcomes, which implies P(A ∩ B) = 0), and **independent** if and only if P(A ∩ B) = P(A) · P(B) (which is equivalent to P(B | A) = P(B) whenever P(A) > 0, and still applies when P(A) = 0 even though P(B | A) is undefined). For three or more events, **mutual independence** requires that every subset of two or more events satisfies the product rule (pairwise independence alone does not justify P(A ∩ B ∩ C) = P(A) · P(B) · P(C)).

## How to do it

1. List or count the sample space S using the multiplication or addition principle; when exact counting is impractical, simulate many independent trials to estimate event probabilities (keeping in mind that simulation estimates probabilities and can miss rare possible outcomes).
2. For 'not A', apply the complement rule P(A^{c}) = 1 − P(A); for 'at least one', take the complement of 'none' using P(at least one) = 1 − P(none).
3. For 'A or B', check whether A and B can occur together; always subtract P(A ∩ B) if overlap is possible.
4. For 'A and B', use the product rule P(A ∩ B) = P(A) · P(B) only after verifying that A and B are independent. For three or more events (such as A, B, and C), mutual independence (every subset of two or more events has joint probability equal to the product of its individual probabilities) guarantees P(A ∩ B ∩ C) = P(A) · P(B) · P(C); pairwise independence alone does not guarantee the three-factor product, and conversely the three-factor product equality can hold for a single triple intersection even when the events are not mutually independent.
5. Verify every answer stays inside [0, 1], and verify that disjoint regions covering the entire sample space sum to 1 (while disjoint regions covering a subset sum to the probability of their union).

## Worked example

```quarry-example
id: statistics/probability-and-random-variables/probability-rules-and-independence/example
title: Union, complement, and independence for newsletter readers
q: At a local paper, 40% of readers subscribe to the News digest (A), 35% subscribe to the Sports digest (B), and 14% subscribe to both. Find P(A ∪ B), P(neither), and test whether A and B are independent.
steps:
- do: 'Apply the general addition rule: P(A ∪ B) = P(A) + P(B) − P(A ∩ B) = 0.40 + 0.35 − 0.14 = 0.61.'
  because: Subtracting 0.14 removes the double-count of readers subscribed to both digests.
- do: 'Use the complement rule for neither digest: P((A ∪ B)^{c}) = 1 − 0.61 = 0.39.'
  because: Subscribing to neither is the exact complement of subscribing to at least one.
- do: 'Test independence by multiplying marginals: P(A) · P(B) = 0.40 × 0.35 = 0.14, which equals P(A ∩ B) = 0.14.'
  because: Equality P(A ∩ B) = P(A) · P(B) satisfies the definition of independence.
a: P(A ∪ B) = 0.61, P(neither) = 0.39, and A and B are independent.
check: 'From the four disjoint cells of the area model: the union cells sum to 0.14 (both) + 0.26 (News only) + 0.21 (Sports only) = 0.61, the remaining cell is 1 − 0.61 = 0.39 (total 1.00), and the Sports rate among News readers is [[0.14|0.40]] = 0.35, matching the overall Sports rate P(B) = 0.35 to confirm independence.'
```

## The trap

Confusing 'mutually exclusive (disjoint)' with 'independent'. If two events with positive probability cannot happen together (P(A ∩ B) = 0 while P(A) > 0 and P(B) > 0), they are DEPENDENT because P(A ∩ B) = 0 ≠ P(A) · P(B) and knowing A occurred drops B's chance to 0 (though the overall dependence need not be strong when both probabilities are very small).

## Other ways to see it

```quarry-ways
- label: As a counting tree
  text: When a random process unfolds in stages and each stage offers the same number of choices after every earlier path, the multiplication principle gives the total number of leaves (if later choice counts depend on earlier outcomes, count each branch's continuations separately and add them). When the stages are independent and every option at each stage is equally likely, all leaves have equal probability, so event probability is favorable leaves divided by total leaves. Otherwise, for every path with positive probability so far, label each outgoing branch with its conditional probability given that path (any zero-probability path contributes 0 and has undefined conditional continuation probabilities), multiply the branch probabilities along each favorable path, and add those path probabilities. For example, drawing two marbles without replacement from a bag with 3 red and 1 blue marble gives P(Red first) = [[3|4]] and P(Blue second | Red first) = [[1|3]], so P(Red then Blue) = [[3|4]] × [[1|3]] = [[1|4]], whereas P(Blue first) = [[1|4]] and P(Red second | Blue first) = 1, giving P(Blue then Red) = [[1|4]] × 1 = [[1|4]] and P(one of each color) = [[1|4]] + [[1|4]] = [[1|2]].
  visual:
    kind: count_tree
    params:
      stages:
      - - Spinner 1
        - - Red
          - Blue
          - Green
      - - Coin
        - - H
          - T
    caption: With a fair 3-color spinner and an independent fair coin (so the coin is conditionally fair for every spinner color), 3 · 2 = 6 leaves are equally likely, each with probability [[1|6]].
- label: Through simulation and the Law of Large Numbers
  text: Check every theoretical probability against [0, 1] directly first. As a separate check, you can simulate 10,000 independent repetitions by mapping each outcome's probability to random digits or coins (for example, assigning digits 0–2 to a 30% event and 3–9 to its complement), counting how many simulated trials produce the event, and dividing that count by 10,000 to compare against your formula.
- label: Why 'at least one' flips to 'none'
  text: Directly listing 'at least one failure among three routers' requires summing seven combinations (three with 1 failure, three with 2 failures, and one with 3 failures). Instead, compute P(at least one failure) = 1 − P(zero failures). If the three routers fail mutually independently, P(zero failures) is the product of their three no-failure probabilities. In the dependent case, when each earlier joint no-failure event has positive probability, P(zero failures) equals the product of successive conditional no-failure probabilities; if any earlier joint no-failure event has probability 0, then P(zero failures) = 0 directly.
```

## Common mistakes

```quarry-counter
- wrong: Rolling a 2 and rolling a 5 on one fair six-sided die cannot happen together, so they are independent.
  why: On a fair six-sided die, both faces have positive probability (P(2) = P(5) = [[1|6]] > 0), so P(2 ∩ 5) = 0 does not equal P(2) · P(5) = [[1|36]]; rolling a 2 rules out rolling a 5 on the same toss.
  right: Rolling a 2 and rolling a 5 on one fair six-sided die are mutually exclusive (disjoint) events with positive probabilities, and therefore dependent.
- wrong: After five heads in a row on a fair coin, tails is now overdue with probability above 0.5.
  why: Independent coin flips have no memory; the Law of Large Numbers dilutes early streaks by adding many future flips, not by forcing corrective tails.
  right: For independent flips of a fair coin, the sixth flip has conditional probability 0.5 for heads and 0.5 for tails given the first five heads.
```

## Tips

- Always test independence with numbers (does P(A ∩ B) equal P(A) · P(B)?) instead of guessing from intuition.
- When you read 'at least one', pause immediately and write 1 − P(none).

## Reminders

```quarry-remind
- skill: Multiplication and addition principles
  text: Stages in sequence multiply outcome counts when each stage offers the same number of choices for every earlier path (if one first-stage choice has 1 continuation and another has 2, add them to get 1 + 2 = 3 outcomes); disjoint either-or groups add outcome counts.
- skill: Two-way tables
  text: A 2×2 table of proportions displays P(A ∩ B), P(A), P(B), and all four disjoint regions at once.
```

## Practice ladder

```quarry-ladder
- id: statistics/probability-and-random-variables/probability-rules-and-independence/ladder/rung-1-die-union
  title: 'Rung 1: overlapping union on a fair die'
  q: Roll one fair six-sided die. Find the probability of rolling an even number (E) or a number greater than 4 (G).
  steps:
  - do: 'List outcomes in S = {1, 2, 3, 4, 5, 6}: E = {2, 4, 6} ([[3|6]]), G = {5, 6} ([[2|6]]), overlap E ∩ G = {6} ([[1|6]]).'
    because: The outcome 6 belongs to both events.
  - do: 'Apply the addition rule: P(E ∪ G) = [[3|6]] + [[2|6]] − [[1|6]] = [[4|6]] = [[2|3]].'
    because: Subtracting [[1|6]] removes the double-count of outcome 6.
  a: '[[2|3]] (about 0.667).'
  check: Listing the union directly gives E ∪ G = {2, 4, 5, 6}, which is 4 of 6 outcomes = [[2|3]].
- id: statistics/probability-and-random-variables/probability-rules-and-independence/ladder/rung-2-at-least-one
  title: 'Rung 2: at least one failure across independent routers'
  q: Three mutually independent backup routers each stay online during a storm with probability 0.90. Find the probability that at least one router goes offline.
  steps:
  - do: 'Find the complement event ''all three stay online'': P(all 3 online) = 0.90 × 0.90 × 0.90 = 0.729.'
    because: Because the three routers are mutually independent (not merely pairwise independent), their joint uptime probability equals the product of the three individual probabilities.
  - do: 'Subtract from 1: P(at least one offline) = 1 − 0.729 = 0.271.'
    because: At least one failing is the exact complement of zero failing.
  a: "0.271 (27.1%)."
  check: "0.9² = 0.81 and 0.81 × 0.9 = 0.729; 0.729 + 0.271 = 1.000."
```

## Flash cards

```quarry-flash
- id: statistics/probability-and-random-variables/probability-rules-and-independence/flash/general-addition
  q: State the general addition rule for P(A ∪ B).
  a: P(A ∪ B) = P(A) + P(B) − P(A ∩ B).
- id: statistics/probability-and-random-variables/probability-rules-and-independence/flash/disjoint-vs-independent
  q: Can two mutually exclusive events with positive probabilities ever be independent?
  a: No. Mutually exclusive means A ∩ B = ∅, which implies P(A ∩ B) = 0, while P(A) · P(B) > 0, so P(A ∩ B) ≠ P(A) · P(B) and they are always dependent.
- id: statistics/probability-and-random-variables/probability-rules-and-independence/flash/independence
  q: independence
  a: Two events A and B are independent when P(A ∩ B) = P(A) · P(B); when P(A) > 0, this means knowing A occurred does not change the probability of B (P(B | A) = P(B)).
```
