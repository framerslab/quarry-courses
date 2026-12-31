---
id: "74db9572-1a93-52c1-b856-3d528376e90a"
slug: mdps-policies-and-bellman-equations
title: MDPs and the Bellman equation
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: machine-learning/reinforcement-learning-foundations/mdps-policies-and-bellman-equations
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: cs229
    publisher: Stanford University
    title: CS229 Lecture Notes
    url: https://cs229.stanford.edu/main_notes.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: section 2.1, and chapter 19, Reinforcement learning
  - id: d2l-mdp
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: 14.1 Markov Decision Processes'
    url: https://d2l.ai/chapter_reinforcement-learning/mdp.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-dp
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: 14.2 Dynamic Programming'
    url: https://d2l.ai/chapter_reinforcement-learning/value-iter.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: d2l-td
    publisher: Cambridge University Press / D2L.ai
    title: 'Dive into Deep Learning: 14.3 Temporal-Difference Learning'
    url: https://d2l.ai/chapter_reinforcement-learning/qlearning.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: dqn-paper
    publisher: arXiv
    title: Playing Atari with Deep Reinforcement Learning (arXiv:1312.5602)
    url: https://arxiv.org/pdf/1312.5602
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
  - id: cs188-bellman
    publisher: University of California, Berkeley
    title: 'Introduction to Artificial Intelligence (CS 188): 4.2 Solving Markov Decision Processes'
    url: https://inst.eecs.berkeley.edu/~cs188/textbook/mdp/solve.html
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
  - id: rl-overview
    publisher: arXiv
    title: 'Reinforcement Learning: An Overview (arXiv:2412.05265)'
    url: https://arxiv.org/pdf/2412.05265
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: "1.1.2 Episodic vs continual tasks"
  - id: ai-safety-problems
    publisher: arXiv
    title: Concrete Problems in AI Safety (arXiv:1606.06565)
    url: https://arxiv.org/pdf/1606.06565
    accessed: "2026-12-24"
    license: arXiv non-exclusive distribution license 1.0
    section: sections 1 and 4
  - id: gymnasium-mountain-car
    publisher: Farama Foundation
    title: 'Gymnasium Documentation: Mountain Car'
    url: https://gymnasium.farama.org/environments/classic_control/mountain_car/
    accessed: "2026-12-25"
    license: All rights reserved
    section: Reward
---

# MDPs and the Bellman equation

## In plain words

Supervised learning fits predictions to given labels; **reinforcement learning (RL)** learns from sequential interaction, where today's action changes tomorrow's states and rewards. We formalize this loop as a **Markov Decision Process (MDP)** `(S, A, P, R, γ)`, here with finitely many states and actions: at each step `t`, the agent observes state `s_t ∈ S`, chooses action `a_t ∈ A`, receives scalar reward `r_t`, and transitions to `s_{t+1}` according to `P(s' | s, a)`. The **Markov property** means the conditional distribution of both the next state `s_{t+1}` and reward `r_t` depends only on `(s_t, a_t)` and is conditionally independent of earlier states and actions. [src:d2l-mdp] [src:cs229] [src:dqn-paper]

The agent seeks a **policy** `π(a | s)` that maximizes expected discounted **return** `G_t = r_t + γ r_{t+1} + γ² r_{t+2} + ...`, where **discount factor** `γ ∈ [0, 1)` weights near-term rewards above distant ones and keeps infinite sums finite when rewards are uniformly bounded. Two value functions summarize long-term quality: the **state-value function** `V^π(s)` is expected return starting from state `s` under `π`, and the **action-value function** `Q^π(s, a)` is expected return after taking action `a` in `s` and following `π` thereafter. [src:d2l-mdp] [src:d2l-dp] [src:rl-overview]

Under an optimal policy both satisfy the **Bellman optimality equations**: `V*(s) = max_a ∑_{s'} P(s' | s, a) [R(s, a, s') + γ V*(s')]` and `Q*(s, a) = ∑_{s'} P(s' | s, a) [R(s, a, s') + γ max_{a'} Q*(s', a')]`, where the value of a terminal `s'` counts as 0. When `P` and `R` are known, **value iteration** applies this backup repeatedly across all states, which brings `V` ever closer to `V*`. An optimal policy then picks `π*(s) = argmax_a Q*(s, a)`. [src:cs188-bellman] [src:d2l-dp]

## Picture

```quarry-visual
caption: An RL agent sends actions to the environment and receives next states and rewards. [src:d2l-mdp]
alt: 'A feedback loop flowchart between Agent (policy pi) and Environment (MDP P, R): Agent sends Action a_t to Environment, and Environment returns Next state s_{t+1} and Reward r_t back to Agent.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        A[Agent: policy] -->|Action a_t| E[Environment]
        E -->|State s', r_t| A
    title: MDP agent-environment loop
  alt: 'A feedback loop flowchart between Agent (policy pi) and Environment (MDP P, R): Agent sends Action a_t to Environment, and Environment returns Next state s_{t+1} and Reward r_t back to Agent.'
```

![A feedback loop flowchart between Agent (policy pi) and Environment (MDP P, R): Agent sends Action a_t to Environment, and Environment returns Next state s_{t+1} and Reward r_t back to Agent.](./assets/diagrams/mdps-policies-and-bellman-equations-picture-1.svg)

## Why it works

Many RL algorithms, from tabular Q-learning to deep Q-networks, model the task as an MDP and solve its Bellman optimality equation approximately, from experienced transitions. [src:d2l-td] [src:dqn-paper] How the state is represented decides whether the task is Markov, and the designer picks the discount factor `γ` and the reward; the agent then optimizes the reward as written, loopholes included. [src:d2l-mdp]

## The rule

Define the state so that, together with the action, it determines the distribution of the next state and reward. [src:d2l-mdp] With bounded rewards and `0 ≤ γ < 1`, value iteration then converges to `V*`. [src:d2l-dp]

## How to do it

1. Specify the exact state space `S`, legal actions `A`, transition probabilities `P(s' | s, a)`, terminal absorbing states (`V(terminal) = 0`), and scalar reward function `R`. [src:d2l-mdp]
2. Choose discount `γ` to match planning horizon (`γ = 0` is purely myopic; `γ = 0.9` to `0.99` plans many steps ahead). [src:rl-overview] [src:d2l-mdp]
3. Initialize `V(s) = 0` for all states and iterate the Bellman optimality backup across non-terminal states until `max |V_new − V| < 1e-6`. [src:d2l-dp]
4. Compute `Q(s, a)` from the final `V` and pick the action with the highest value. `V` stops within `1e-6 · γ / (1 − γ)` of `V*`, so when two action values lie closer than twice that, lower the tolerance before you trust the choice. [src:d2l-dp]
5. Check for reward hacking: verify that positive step bonuses cannot entice the agent into infinite loops instead of reaching the goal. [src:ai-safety-problems] [src:d2l-mdp]

## Worked example

```quarry-example
- id: machine-learning/reinforcement-learning-foundations/mdps-policies-and-bellman-equations/value-iteration-chain-mdp
  title: Run synchronous Bellman value iteration on a 3-state MDP
  code: |-
    gamma = 0.9
    # States: 0 (Start), 1 (Mid), 2 (Goal terminal)
    # Actions at state 0: 'stay' -> (r=0, s'=0), 'right' -> (r=-1, s'=1)
    # Actions at state 1: 'right' -> (r=10, s'=2)
    transitions = {
        0: {"stay": (0.0, 0), "right": (-1.0, 1)},
        1: {"right": (10.0, 2)},
    }
    V = {0: 0.0, 1: 0.0, 2: 0.0}

    for sweep in (1, 2, 3):
        V_next = {2: 0.0}
        for s in (0, 1):
            V_next[s] = max(r + gamma * V[s_next] for r, s_next in transitions[s].values())
        V = V_next
        print(f"Sweep {sweep}: V(0)={V[0]:.1f}, V(1)={V[1]:.1f}, V(2)={V[2]:.1f}")

    q0 = {a: round(r + gamma * V[sn], 1) for a, (r, sn) in transitions[0].items()}
    print("Q*(0, a):", q0)
  stdin: ""
  output: |
    Sweep 1: V(0)=0.0, V(1)=10.0, V(2)=0.0
    Sweep 2: V(0)=8.0, V(1)=10.0, V(2)=0.0
    Sweep 3: V(0)=8.0, V(1)=10.0, V(2)=0.0
    Q*(0, a): {'stay': 7.2, 'right': 8.0}
  text: On sweep 1, `V(1)` captures the `+10.0` goal reward while `V(0)` picks `stay` (`0.0 > −1.0`). On sweep 2, the goal value propagates backward through `γ = 0.9`, lifting `right` in state 0 to `−1.0 + 0.9 × 10.0 = 8.0`, so `V(0) = 8.0`. On sweep 3, `stay` rises to `0.9 × 8.0 = 7.2`, which is less than `8.0`, so moving right is optimal.
```

## Trace

```quarry-trace
caption: Distinguish the core quantities of a Markov Decision Process
columns:
- Symbol
- Meaning
- Role
rows:
- cells:
  - γ (gamma)
  - Discount factor in [0, 1)
  - Balances immediate vs delayed rewards
  text: With uniformly bounded rewards, `0 ≤ γ < 1` keeps infinite-horizon returns finite and makes the discounted Bellman operator a contraction on bounded value functions. [src:d2l-mdp] [src:d2l-dp]
- cells:
  - V*(s)
  - Optimal state value
  - Best expected return from state s
  text: Equals `max_a Q*(s, a)` over the finitely many actions of a non-terminal state. [src:d2l-dp]
- cells:
  - Q*(s, a)
  - Optimal action value
  - Expected return after taking action a, then acting optimally
  text: Knowing `Q*` yields the optimal policy directly (`argmax_a`) without needing `P`. [src:d2l-dp]
```

## The trap

Adding positive per-step shaping rewards (such as `+1` for surviving or approaching a goal) can create an infinite positive-reward loop where the agent circles forever instead of finishing the task. [src:d2l-mdp] Make finishing worth more than any such loop, and test the policy that results: a bonus too small to cause circling can still make it worse. A negative step cost (`−1`) instead makes every extra step cost something, which favors reaching the goal sooner. [src:d2l-dp] [src:gymnasium-mountain-car]

## Quick checks

```quarry-quick
- id: machine-learning/reinforcement-learning-foundations/mdps-policies-and-bellman-equations/discount-factor-role
  q: How does an optimal policy change if you set the discount factor `γ = 0` versus `γ = 0.95`?
  a: At `γ = 0`, the agent becomes completely myopic and maximizes only immediate reward `r_t`, whereas `γ = 0.95` accounts for rewards dozens of steps into the future.
  why: Every term `γ^k r_{t+k}` for `k ≥ 1` vanishes when `γ = 0`.
  cite: d2l-mdp
- id: machine-learning/reinforcement-learning-foundations/mdps-policies-and-bellman-equations/why-q-over-v
  q: Why is knowing `Q*(s, a)` more directly actionable than knowing `V*(s)` when you do not know the transition model `P(s' | s, a)`?
  a: With `Q*(s, a)`, picking the optimal action takes only `argmax_a Q*(s, a)`. With `V*(s)` alone, you must look one step ahead, which takes the rewards and `P(s' | s, a)`, or fresh samples of each action's rewards and next states.
  why: Q-learning learns `Q` directly from experience, so choosing an action needs no model of the environment.
  cite: d2l-dp
- id: machine-learning/reinforcement-learning-foundations/mdps-policies-and-bellman-equations/markov-assumption
  q: What does the Markov property require of the state representation `s_t`?
  a: The probability distribution of the next state and reward depends only on `(s_t, a_t)` and is conditionally independent of all earlier states and actions.
  why: 'For example, when a speed carries over from step to step, position alone is not enough: earlier positions would say more about the next one. Adding the speed to `s_t` restores the property if nothing else carries over.'
  cite: d2l-mdp
```
