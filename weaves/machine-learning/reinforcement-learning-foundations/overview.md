---
id: "693e1b58-1f57-5e2c-a62c-7ad6c3e9f311"
slug: overview
title: Reinforcement learning foundations
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/reinforcement-learning-foundations
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - mdps-policies-and-bellman-equations
  - q-learning-and-exploration
---

# Reinforcement learning foundations

## The story

Model sequential decision problems as Markov Decision Processes, solve exact value recursions with the Bellman equation, and learn optimal policies from interaction using tabular Q-learning and epsilon-greedy exploration.

## Vocabulary

```quarry-vocab
- id: markov-decision-process
  term: Markov Decision Process (MDP)
  plain: A mathematical framework (S, A, P, R, γ) for sequential decisions where the next state and reward depend only on the current state and action.
- id: policy
  term: policy
  plain: A rule π(a | s) specifying which action (or probability distribution over actions) an agent chooses in every state.
- id: bellman-equation
  term: Bellman equation
  plain: A recursive identity expressing a state's value as the expected immediate reward plus the expected discounted value of the next state.
- id: td-error
  term: temporal-difference (TD) error
  plain: The gap between a bootstrap target and the current stored estimate. In Q-learning it is r + γ max Q(s', a') − Q(s, a), or r − Q(s, a) when s' is a terminal state.
- id: epsilon-greedy
  term: epsilon-greedy policy
  plain: An exploration strategy that selects a random action with probability eps and otherwise chooses the action with the highest estimated value.
```
