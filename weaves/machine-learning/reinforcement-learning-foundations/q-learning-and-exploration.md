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
  - id: d2l-td
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: 14.3 Temporal-Difference Learning'
    url: https://d2l.ai/chapter_reinforcement-learning/qlearning.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-exploration
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: 14.4 Exploration'
    url: https://d2l.ai/chapter_reinforcement-learning/exploration.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: dqn-paper
    publisher: arXiv
    title: Playing Atari with Deep Reinforcement Learning (arXiv:1312.5602)
    url: https://arxiv.org/pdf/1312.5602
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: mastering-rl-td
    publisher: Tim Miller, The University of Queensland
    title: 'Mastering Reinforcement Learning: Temporal difference reinforcement learning'
    url: https://mastering-rl.github.io/value-based/temporal-difference-learning.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: gymnasium-train
    publisher: Farama Foundation
    title: 'Gymnasium Documentation: Training an Agent'
    url: https://gymnasium.farama.org/introduction/train_agent/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: rl-generalization
    publisher: arXiv
    title: A Dissection of Overfitting and Generalization in Continuous Reinforcement Learning (arXiv:1806.07937)
    url: https://arxiv.org/pdf/1806.07937
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
---

# Q-learning and exploration

## In plain words

In real environments, agents rarely receive the exact transition probabilities `P(s' | s, a)` upfront. They can estimate a model from sampled experience `(s, a, r, s')`, or learn values from it directly, which is called **model-free** learning. **Tabular Q-learning** maintains a lookup table `Q[s, a]` and updates it after each nonterminal transition using a **temporal-difference (TD)** bootstrap step: `Q[s, a] ← Q[s, a] + α · (r + γ max_{a'} Q[s', a'] − Q[s, a])`, where `δ = r + γ max_{a'} Q[s', a'] − Q[s, a]` is the **TD error** (at terminal transitions, the target is `r` alone). [src:d2l-td]

Because the target uses `max_{a'} Q[s', a']` (the value of the greedy action under the current `Q` estimates) regardless of which action the agent selects next, Q-learning is **off-policy**: it can learn optimal values `Q*` while following an exploratory behavior policy, as long as that policy keeps trying every action in every state and the step size `α` shrinks suitably over time. That policy has to balance the **exploration-exploitation tradeoff** (as in multi-armed bandits): exploiting picks the highest current estimate, while exploring tries other actions to gather data on unvisited paths. [src:d2l-td] [src:d2l-exploration] [src:gymnasium-train]

An **epsilon-greedy policy** mixes both: with probability `eps`, pick a uniformly random legal action; otherwise pick `argmax_a Q[s, a]`. Under zero-initialized `Q` with `eps = 0` (purely greedy selection), if one suboptimal action receives a positive reward and its estimate stays positive while untried actions remain at zero, the greedy policy can stay stuck on that action instead of trying alternatives. [src:d2l-td] [src:d2l-exploration] Starting with high `eps` (such as `1.0`) and decaying it toward a floor (such as `0.05`) schedules more random actions early in training and more greedy actions later. [src:d2l-td]

## Picture

```quarry-visual
caption: In this chart, the plotted mean episode return rises from -40 at episode 0 to 62 at episode 500.
alt: A line chart of average episode return rising across training episodes from -40 at episode 0 through -10 at 100, 18 at 200, 42 at 300, 56 at 400, to a final plotted value of 62 at episode 500.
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
  alt: A line chart of average episode return rising across training episodes from -40 at episode 0 through -10 at 100, 18 at 200, 42 at 300, 56 at 400, to a final plotted value of 62 at episode 500.
```

![A line chart of average episode return rising across training episodes from -40 at episode 0 through -10 at 100, 18 at 200, 42 at 300, 56 at 400, to a final plotted value of 62 at episode 500.](./assets/diagrams/q-learning-and-exploration-picture-1.svg)

## Why it works

Tabular Q-learning demonstrates how an agent updates sequential action values from sampled transitions without a model of environment dynamics. [src:d2l-td] Off-policy TD updates and exploration schedules also appear directly in function-approximation RL. [src:d2l-td] [src:dqn-paper]

## The rule

Use `r` alone as the target when the episode terminates, and `r + γ max Q[s', :]` over the legal actions otherwise. [src:d2l-td] Explore with a decaying `eps`, and evaluate with `eps = 0` on fresh random seeds. [src:gymnasium-train] [src:rl-generalization]

## How to do it

1. Initialize table `Q` of shape `(|S|, |A|)` to zeros (or to high, optimistic values to encourage visiting untried actions). [src:d2l-td] [src:d2l-exploration]
2. Choose action `a` via epsilon-greedy: a random legal action if `rng.random() < eps`, else the legal action with the highest `Q[s, a]`, with random tie-breaking. [src:d2l-td]
3. Take action `a` and observe the reward `r`, the next state `s_next`, and whether the episode terminated. The TD target is `r` if it did, else `r + gamma * np.max(Q[s_next])`. A training limit from outside the task that cuts an episode short is no termination, so keep the bootstrap term there. Where some actions are illegal in `s_next`, take the maximum over the legal ones only. [src:d2l-td]
4. Apply `Q[s, a] += alpha * (td_target - Q[s, a])` with a step size `α` such as `0.1` or `0.5`, and decay `eps` across episodes. With random rewards, a constant `α` leaves the estimates fluctuating, so shrink it when you want them to settle. [src:d2l-td]
5. Evaluate the learned greedy policy (`eps = 0`) across multiple test episodes rather than judging solely by noisy training returns. [src:gymnasium-train] [src:d2l-td]

## Worked example

```quarry-example
- id: machine-learning/reinforcement-learning-foundations/q-learning-and-exploration/tabular-q-update-trace
  title: Trace two off-policy tabular Q-learning TD updates in Python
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
  text: The Bellman target equals `1.0 + 0.9 × 6.0 = 6.4`. With `α = 0.5` and the next state's values held fixed, each update halves the remaining TD error (`4.4 → 2.2`), moving `Q(s, a)` smoothly from `2.0 → 4.2 → 5.3` toward the target `6.4`.
```

## Trace

```quarry-trace
caption: Compare Q-learning (off-policy) against SARSA (on-policy) [src:mastering-rl-td]
columns:
- Algorithm
- Bootstrap target
- Behavior near hazards
rows:
- cells:
  - Q-learning (off-policy)
  - r + γ max_{a'} Q(s', a') (nonterminal; r at termination)
  - In cliff walking, takes the shortest path along the cliff edge [src:mastering-rl-td]
  text: Targets maximum expected return under the task's rewards and dynamics, assuming greedy next play and ignoring exploratory slips during training; at termination the target is `r`. [src:d2l-td] [src:mastering-rl-td]
- cells:
  - SARSA (on-policy)
  - r + γ Q(s', a'_taken) (nonterminal; r at termination)
  - In cliff walking with steady exploration, takes a wider detour away from the edge [src:mastering-rl-td]
  text: Target uses the action `a'_taken` that the behavior policy actually picks next, greedy or exploratory, so epsilon-greedy slips are priced into `Q`; at termination the target is `r`. [src:d2l-td] [src:mastering-rl-td]
```

## The trap

Forgetting to zero out the bootstrap term at terminal states (`if terminated: target = r` instead of `r + gamma * max(Q[s_next])`) credits a terminal state with a future it does not have, so an optimistic or stale entry in that row can distort the target. [src:d2l-td] A second bug is decaying `eps` to `0` too quickly under zero initialization: if one suboptimal action keeps a positive estimate while untried actions remain at zero, a purely greedy agent can get stuck choosing that suboptimal action instead of exploring higher-return paths. [src:d2l-exploration] [src:gymnasium-train]

## Quick checks

```quarry-quick
- id: machine-learning/reinforcement-learning-foundations/q-learning-and-exploration/why-off-policy
  q: Why is tabular Q-learning called an off-policy algorithm?
  a: Its update target uses `max_{a'} Q(s', a')` (the value of the greedy action under the current `Q` estimates) even while the agent selects actions using a different exploratory behavior policy such as epsilon-greedy.
  why: SARSA, by contrast, puts the action that its behavior policy takes next into the target, which makes it on-policy.
  cite: d2l-td
- id: machine-learning/reinforcement-learning-foundations/q-learning-and-exploration/zero-epsilon-failure
  q: What goes wrong if you run Q-learning from scratch with `eps = 0` (purely greedy action selection) and zero-initialized `Q`?
  a: Purely greedy Q-learning can get stuck choosing a suboptimal action when its estimate stays positive while untried actions remain at zero, instead of exploring higher-return actions.
  why: Only the chosen action is updated, so its positive estimate keeps winning the comparison with the untouched zeros.
  cite: d2l-exploration
- id: machine-learning/reinforcement-learning-foundations/q-learning-and-exploration/terminal-td-target
  q: When transition `(s, a, r, s')` reaches a terminal goal state (`terminated=True`), what should the Q-learning TD target be?
  a: The immediate reward `r` alone, with no `γ max Q(s', a')` bootstrap term added.
  why: No future rewards can be collected after an episode terminates.
  cite: d2l-td
```
