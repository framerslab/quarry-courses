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
  - id: sutton-barto
    publisher: MIT Press
    title: 'Reinforcement Learning: An Introduction (2nd Edition)'
    url: https://incompleteideas.net/book/the-book-2nd.html
    accessed: "2026-12-09"
    license: CC BY-NC-ND 2.0
  - id: cs229
    publisher: Stanford University
    title: 'CS229 Lecture Notes: Reinforcement Learning and Control'
    url: https://cs229.stanford.edu/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: cmu-10601
    publisher: Carnegie Mellon University
    title: 'CMU 10-601: MDPs and Reinforcement Learning'
    url: https://www.cs.cmu.edu/~mgormley/courses/10601/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: acm-cs2023
    publisher: ACM / IEEE Computer Society
    title: CS2023 Artificial Intelligence and Machine Learning Knowledge Area
    url: https://csed.acm.org/wp-content/uploads/2025/11/CS2023-Report.htm
    accessed: "2026-12-09"
    license: All rights reserved
---

# MDPs and the Bellman equation

## In plain words

Supervised learning predicts on independent snapshots; **reinforcement learning (RL)** learns from sequential interaction where today's action changes tomorrow's states and rewards. We formalize this loop as a **Markov Decision Process (MDP)** `(S, A, P, R, γ)`: at each step `t`, the agent observes state `s_t ∈ S`, chooses action `a_t ∈ A`, receives scalar reward `r_t`, and transitions to `s_{t+1}` according to `P(s' | s, a)`. The **Markov property** means the conditional distribution of both the next state `s_{t+1}` and reward `r_t` depends only on `(s_t, a_t)` and is conditionally independent of earlier states and actions. [src:sutton-barto] [src:cs229]

The agent seeks a **policy** `π(a | s)` that maximizes expected discounted **return** `G_t = r_t + γ r_{t+1} + γ² r_{t+2} + ...`, where **discount factor** `γ ∈ [0, 1)` weights near-term rewards above distant ones and keeps infinite sums finite when rewards are uniformly bounded. Two value functions summarize long-term quality: the **state-value function** `V^π(s)` is expected return starting from state `s` under `π`, and the **action-value function** `Q^π(s, a)` is expected return after taking action `a` in `s` and following `π` thereafter. [src:sutton-barto] [src:cmu-10601]

Both satisfy the **Bellman optimality equations**: `V*(s) = max_a ∑_{s'} P(s' | s, a) [R(s, a, s') + γ V*(s')]` and `Q*(s, a) = ∑_{s'} P(s' | s, a) [R(s, a, s') + γ max_{a'} Q*(s', a')]`. When `P` and `R` are known, **value iteration** applies this backup repeatedly across all states until `V` converges to `V*`, then extracts the greedy optimal policy `π*(s) = argmax_a Q*(s, a)`. [src:sutton-barto] [src:cs229]

## Picture

```quarry-visual
caption: An RL agent sends actions to the environment and receives next states and rewards. [src:sutton-barto]
alt: 'A feedback loop flowchart between Agent (policy pi) and Environment (MDP P, R): Agent sends Action a_t to Environment, and Environment returns Next state s_{t+1} and Reward r_t back to Agent. [src:sutton-barto]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        A[Agent: policy] -->|Action a_t| E[Environment]
        E -->|State s', r_t| A
    title: MDP agent-environment loop
  alt: 'A feedback loop flowchart between Agent (policy pi) and Environment (MDP P, R): Agent sends Action a_t to Environment, and Environment returns Next state s_{t+1} and Reward r_t back to Agent. [src:sutton-barto]'
```

![A feedback loop flowchart between Agent (policy pi) and Environment (MDP P, R): Agent sends Action a_t to Environment, and Environment returns Next state s_{t+1} and Reward r_t back to Agent.](./assets/diagrams/mdps-policies-and-bellman-equations-picture-1.svg)

## Why it works

Modern RL algorithms, from tabular Q-learning to deep RL policy control, rest directly on the MDP abstraction and Bellman recursion. [src:sutton-barto] Choosing a Markov state representation and discount factor `γ` defines the optimization objective and shapes whether the agent converges or exploits unintended reward loopholes. [src:acm-cs2023]

## The rule

Construct a state representation `s` sufficient to determine the conditional distribution of the next state and reward given the action; for uniformly bounded rewards and `0 ≤ γ < 1`, the Bellman optimality operator is a contraction with unique fixed point `V*`. [src:sutton-barto] [src:cs229]

## How to do it

1. Specify the exact state space `S`, legal actions `A`, terminal absorbing states (`V(terminal) = 0`), and scalar reward function `R`. [src:sutton-barto]
2. Choose discount `γ` to match planning horizon (`γ = 0` is purely myopic; `γ = 0.9` to `0.99` plans many steps ahead). [src:cs229]
3. Initialize `V(s) = 0` for all states and iterate the Bellman optimality backup across non-terminal states until `max |V_new − V| < 1e-6`. [src:sutton-barto]
4. Compute `Q*(s, a)` from converged `V*` to verify which action maximizes immediate reward plus discounted next-state value. [src:cmu-10601]
5. Check for reward hacking: verify that positive step bonuses cannot entice the agent into infinite loops instead of reaching the goal. [src:acm-cs2023]

## Worked example

```quarry-example
- id: machine-learning/reinforcement-learning-foundations/mdps-policies-and-bellman-equations/value-iteration-chain-mdp
  title: Run synchronous Bellman value iteration on a 3-state MDP [src:sutton-barto]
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
  text: On sweep 1, `V(1)` captures the `+10.0` goal reward while `V(0)` picks `stay` (`0.0 > −1.0`). On sweep 2, the goal value propagates backward through `γ = 0.9`, lifting `Q*(0, right)` to `−1.0 + 0.9 × 10.0 = 8.0`, which beats `Q*(0, stay) = 7.2` and locks in the optimal right-moving policy. [src:sutton-barto] [src:cs229]
```

## Trace

```quarry-trace
caption: Distinguish the core quantities of a Markov Decision Process [src:sutton-barto]
columns:
- Symbol
- Meaning
- Role
rows:
- cells:
  - γ (gamma)
  - Discount factor in [0, 1)
  - Balances immediate vs delayed rewards
  text: With uniformly bounded rewards, `0 ≤ γ < 1` keeps infinite-horizon returns finite and makes the discounted Bellman operator a contraction on bounded value functions. [src:cs229]
- cells:
  - V*(s)
  - Optimal state value
  - Best expected return from state s
  text: Equals `max_a Q*(s, a)` at every non-terminal state. [src:sutton-barto]
- cells:
  - Q*(s, a)
  - Optimal action value
  - Return after taking action a then optimal
  text: Knowing `Q*` yields the optimal policy directly (`argmax_a`) without needing `P`. [src:sutton-barto]
```

## The trap

Adding positive per-step shaping rewards (such as `+1` for surviving or approaching a goal) can create an infinite positive-reward loop where the agent circles forever instead of finishing the task. Keep terminal goal bonuses dominating or use negative step costs (`−1`) when shortest-path completion is desired. [src:sutton-barto] [src:acm-cs2023]

## Quick checks

```quarry-quick
- id: machine-learning/reinforcement-learning-foundations/mdps-policies-and-bellman-equations/discount-factor-role
  q: How does an optimal policy change if you set the discount factor `γ = 0` versus `γ = 0.95`?
  a: At `γ = 0`, the agent becomes completely myopic and maximizes only immediate reward `r_t`, whereas `γ = 0.95` accounts for rewards dozens of steps into the future.
  why: Every term `γ^k r_{t+k}` for `k ≥ 1` vanishes when `γ = 0`.
  cite: sutton-barto
- id: machine-learning/reinforcement-learning-foundations/mdps-policies-and-bellman-equations/why-q-over-v
  q: Why is knowing `Q*(s, a)` more directly actionable than knowing `V*(s)` when you do not know the transition model `P(s' | s, a)`?
  a: With `Q*(s, a)`, picking the optimal action evaluates `argmax_a Q*(s, a)` directly, whereas extracting an action from `V*(s)` requires knowing `P(s' | s, a)` to look one step ahead.
  why: Model-free algorithms like Q-learning learn `Q` directly so action selection needs no environment simulator.
  cite: sutton-barto
- id: machine-learning/reinforcement-learning-foundations/mdps-policies-and-bellman-equations/markov-assumption
  q: What does the Markov property require of the state representation `s_t`?
  a: The probability distribution of the next state and reward depends only on `(s_t, a_t)` and is conditionally independent of all earlier states and actions.
  why: If hidden velocity or cooldown state affects outcomes, it must be included inside `s_t` so the process remains Markov.
  cite: cs229
```
