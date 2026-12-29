---
id: ec940371-d0a6-560f-b250-2fee446e2683
slug: q-learning-and-exploration
title: Q-learning and exploration
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/reinforcement-learning-foundations/q-learning-and-exploration
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: sutton-barto
    publisher: MIT Press
    title: 'Reinforcement Learning: An Introduction (2nd Edition)'
    url: https://incompleteideas.net/book/the-book-2nd.html
    accessed: "2026-12-09"
    license: CC BY-NC-ND 2.0
  - id: cmu-10601
    publisher: Carnegie Mellon University
    title: 'CMU 10-601: Temporal-Difference Learning and Q-Learning'
    url: https://www.cs.cmu.edu/~mgormley/courses/10601/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: cs229
    publisher: Stanford University
    title: 'CS229 Lecture Notes: Reinforcement Learning and Control'
    url: https://cs229.stanford.edu/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: acm-cs2023
    publisher: ACM / IEEE Computer Society
    title: CS2023 Artificial Intelligence and Machine Learning Knowledge Area
    url: https://csed.acm.org/wp-content/uploads/2025/11/CS2023-Report.htm
    accessed: "2026-12-09"
    license: All rights reserved
---

# Q-learning and exploration

## In plain words

In real environments, agents rarely receive the exact transition probabilities `P(s' | s, a)` upfront; they learn **model-free** from sampled experience `(s, a, r, s')`. **Tabular Q-learning** maintains a lookup table `Q[s, a]` and updates it after each nonterminal transition using a **temporal-difference (TD)** bootstrap step: `Q[s, a] ← Q[s, a] + α · (r + γ max_{a'} Q[s', a'] − Q[s, a])`, where `δ = r + γ max_{a'} Q[s', a'] − Q[s, a]` is the **TD error** (at terminal transitions, the target is `r` alone). [src:sutton-barto] [src:cmu-10601]

Because the target uses `max_{a'} Q[s', a']` (the greedy action under the current `Q` estimates) regardless of which action the agent selects next, Q-learning is **off-policy**: it can learn optimal values `Q*` even while following an exploratory behavior policy. That creates the **exploration-exploitation tradeoff** (as in multi-armed bandits): exploiting picks the highest current estimate, while exploring tries other actions to gather data on unvisited paths. [src:sutton-barto] [src:acm-cs2023]

An **epsilon-greedy policy** mixes both: with probability `eps`, pick a uniformly random legal action; otherwise pick `argmax_a Q[s, a]`. Under zero-initialized `Q` with `eps = 0` (purely greedy selection), if one suboptimal action receives a positive reward and its estimate stays positive while untried actions remain at zero, the greedy policy can stay stuck on that action instead of trying alternatives. Starting with high `eps` (such as `1.0`) and decaying it toward a floor (such as `0.05`) schedules more random actions early in training and more greedy actions later. [src:sutton-barto] [src:cs229]

## Picture

```quarry-visual
caption: In this chart, the plotted mean episode return rises from -40 at episode 0 to 62 at episode 500. [src:sutton-barto]
alt: A line chart of average episode return rising across training episodes from -40 at episode 0 through -10 at 100, 18 at 200, 42 at 300, 56 at 400, to a final plotted value of 62 at episode 500. [src:sutton-barto]
drawing:
  kind: vega_lite
  params:
    spec:
      title: Q-learning return over episodes
      data:
        values:
        - ep: 0
          ret: -40
        - ep: 100
          ret: -10
        - ep: 200
          ret: 18
        - ep: 300
          ret: 42
        - ep: 400
          ret: 56
        - ep: 500
          ret: 62
      mark: line
      encoding:
        x:
          field: ep
          type: quantitative
          title: Training episodes
        "y":
          field: ret
          type: quantitative
          title: Mean episode return
  alt: A line chart of average episode return rising across training episodes from -40 at episode 0 through -10 at 100, 18 at 200, 42 at 300, 56 at 400, to a final plotted value of 62 at episode 500. [src:sutton-barto]
```

![A line chart of average episode return rising across training episodes from -40 at episode 0 through -10 at 100, 18 at 200, 42 at 300, 56 at 400, to a final plotted value of 62 at episode 500.](./assets/diagrams/q-learning-and-exploration-picture-1.svg)

## Why it works

Tabular Q-learning demonstrates how an agent updates sequential action values from sampled transitions without a model of environment dynamics. [src:sutton-barto] Off-policy TD updates and exploration schedules also appear directly in function-approximation RL. [src:cmu-10601]

## The rule

Update `Q[s, a]` using the terminal-aware TD target (`r` alone when `done=True`, otherwise `r + γ max Q[s', :]`), explore with a decaying epsilon-greedy schedule, and evaluate trained policies with `eps = 0` on fresh random seeds. [src:sutton-barto]

## How to do it

1. Initialize table `Q` of shape `(|S|, |A|)` to zeros (or small optimistic values to encourage visiting untried actions). [src:sutton-barto]
2. Choose action `a` via epsilon-greedy: random action if `rng.random() < eps`, else `argmax_a Q[s, a]` with random tie-breaking. [src:sutton-barto]
3. Compute the TD target as `r` if `s'` is terminal (`done`), else `r + gamma * np.max(Q[s_next])`. [src:cmu-10601]
4. Apply `Q[s, a] += alpha * (td_target - Q[s, a])` with step size `α` around `0.1` to `0.5` and decay `eps` across episodes. [src:sutton-barto]
5. Evaluate the learned greedy policy (`eps = 0`) across multiple test episodes rather than judging solely by noisy training returns. [src:cs229]

## Worked example

```quarry-example
- id: machine-learning/reinforcement-learning-foundations/q-learning-and-exploration/tabular-q-update-trace
  title: Trace two off-policy tabular Q-learning TD updates in Python [src:sutton-barto]
  code: |-
    alpha, gamma = 0.5, 0.9
    q_sa = 2.0
    r = 1.0
    q_next_actions = [4.0, 6.0]  # max Q(s', a') = 6.0

    for step in (1, 2):
        td_target = r + gamma * max(q_next_actions)
        td_error = td_target - q_sa
        q_sa = q_sa + alpha * td_error
        print(f"Step {step}: target={td_target:.1f}, td_error={td_error:.1f} -> Q(s,a)={q_sa:.1f}")
  stdin: ""
  output: |
    Step 1: target=6.4, td_error=4.4 -> Q(s,a)=4.2
    Step 2: target=6.4, td_error=2.2 -> Q(s,a)=5.3
  text: The Bellman target equals `1.0 + 0.9 × 6.0 = 6.4`. With `α = 0.5`, each transition halves the remaining TD error (`4.4 → 2.2`), moving `Q(s, a)` smoothly from `2.0 → 4.2 → 5.3` toward the target `6.4`. [src:sutton-barto] [src:cmu-10601]
```

## Trace

```quarry-trace
caption: Compare Q-learning (off-policy) against SARSA (on-policy) [src:sutton-barto]
columns:
- Algorithm
- Bootstrap target
- Behavior near hazards
rows:
- cells:
  - Q-learning (off-policy)
  - r + γ max_{a'} Q(s', a') (nonterminal; r at termination)
  - In cliff walking, takes shortest path along the cliff edge
  text: Targets maximum expected return under the task's rewards and dynamics, assuming greedy next play and ignoring exploratory slips during training; at termination the target is `r`. [src:sutton-barto]
- cells:
  - SARSA (on-policy)
  - r + γ Q(s', a'_taken) (nonterminal; r at termination)
  - In cliff walking, takes a wider detour away from the cliff edge
  text: Target uses the actual next exploratory action `a'_taken`, pricing epsilon-greedy slips into `Q`; at termination the target is `r`. [src:sutton-barto]
```

## The trap

Forgetting to zero out the bootstrap term at terminal states (`if done: target = r` instead of `r + gamma * max(Q[s_next])`) corrupts terminal values whenever `Q[terminal]` is nonzero or states wrap around. A second bug is decaying `eps` to `0` too quickly under zero initialization: if one suboptimal action keeps a positive estimate while untried actions remain at zero, a purely greedy agent can get stuck choosing that suboptimal action instead of exploring higher-return paths. [src:sutton-barto]

## Quick checks

```quarry-quick
- id: machine-learning/reinforcement-learning-foundations/q-learning-and-exploration/why-off-policy
  q: Why is tabular Q-learning called an off-policy algorithm?
  a: Its update target uses `max_{a'} Q(s', a')` (the greedy action under the current `Q` estimates) even while the agent selects actions using a different exploratory behavior policy such as epsilon-greedy.
  why: The learned target policy differs from the behavior policy generating experience.
  cite: sutton-barto
- id: machine-learning/reinforcement-learning-foundations/q-learning-and-exploration/zero-epsilon-failure
  q: What goes wrong if you run Q-learning from scratch with `eps = 0` (purely greedy action selection) and zero-initialized `Q`?
  a: Purely greedy Q-learning can get stuck choosing a suboptimal action when its estimate stays positive while untried actions remain at zero, instead of exploring higher-return actions.
  why: Without exploration, untried state-action pairs stay at their initial zero estimates as long as the chosen action's estimate stays positive.
  cite: sutton-barto
- id: machine-learning/reinforcement-learning-foundations/q-learning-and-exploration/terminal-td-target
  q: When transition `(s, a, r, s')` reaches a terminal goal state (`done=True`), what should the Q-learning TD target be?
  a: The immediate reward `r` alone, with no `γ max Q(s', a')` bootstrap term added.
  why: No future rewards can be collected after an episode terminates.
  cite: cmu-10601
```
