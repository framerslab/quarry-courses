---
id: d3421b2a-72f5-54fb-bad6-5d62318f0dbe
slug: finite-automata-and-regular-languages
title: Finite automata and regular languages
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: discrete-mathematics/graphs-trees-and-automata/finite-automata-and-regular-languages
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
---

# Finite automata and regular languages

## In plain words

Picture a subway turnstile with two positions, Locked and Unlocked: dropping a coin unlocks it and pushing through locks it again, so the turnstile remembers only its current position, never how many commuters passed earlier. A **deterministic finite automaton (DFA)** models that fixed-memory machine, taking one fixed step per input symbol and accepting when the final state belongs to the accepting set F. A **nondeterministic finite automaton (NFA)** relaxes that rule by allowing multiple arrows for the same symbol (in the diagram below, reading 0 at q₀ can both stay at q₀ and branch to q₁) as well as empty-input λ-jumps, while a **regular expression** describes text patterns concisely with choice, concatenation, and repetition (such as (0|1)*01 for any binary string ending in '01'). All three models capture the exact same **regular languages**, whereas finite memory prevents them from recognizing languages like {0^{n}1^{n} : n ≥ 0}.

## Picture

```quarry-visual
kind: mermaid
params:
  source: |-
    stateDiagram-v2
      state "q2 (accept)" as q2
      [*] --> q0
      q0 --> q0 : 0
      q0 --> q0 : 1
      q0 --> q1 : 0
      q1 --> q2 : 1
  title: NFA accepting strings ending in 01
caption: This 3-state NFA has both 0 and 1 self-loops at q₀, then transitions on 0 to q₁ and on 1 into accepting state q₂.
```

![NFA accepting strings ending in 01. The start leads to q0. q0 leads to q1 (0). q0 leads back to itself (0, 1). q1 leads to q2 (accept) (1).](./assets/diagrams/finite-automata-and-regular-languages-picture-1.svg)

## Why it works

Compiler lexical analyzers, network protocol state machines, and text search engines rely heavily on finite automata. Once compiled into a fixed DFA, scanning a length-n input takes O(n) time and constant working memory (though not every regex engine compiles directly to a DFA). Understanding their limits shows why nested structures such as balanced parentheses need memory beyond finite automata.

## The rule

A DFA is a 5-tuple M = (Q, Σ, δ, q₀, F) consisting of a finite state set Q, a finite alphabet Σ, a transition function δ : Q × Σ → Q giving one next state per (state, symbol) pair, a start state q₀ ∈ Q, and an accepting set F ⊆ Q. Its extended transition function δ*(q, w) processes a string via δ*(q, λ) = q and δ*(q, wa) = δ(δ*(q, w), a), and M accepts w iff δ*(q₀, w) ∈ F. An NFA allows zero, one, or many next states plus λ-transitions (which consume no input symbol and may move to another state or self-loop on the same state), accepting w iff at least one path from q₀ consumes w and ends in F. Regular expressions (built from atoms a ∈ Σ, λ, and ∅ using union R|S, concatenation RS, and Kleene star R*), NFAs, and DFAs all define the exact same regular languages (Kleene's theorem).

## How to do it

1. Identify the exact finite piece of memory the machine must track (such as remainder mod 3, parity of 1s, or the last two symbols read) and assign one state per memory value.
2. Mark the start state q₀ and every accepting state in F: for a DFA (or an NFA without λ-transitions), q₀ ∈ F iff the empty string λ belongs to the language; in an NFA with λ-transitions, λ is accepted iff the λ-closure of {q₀} (all states reachable from q₀ via zero or more λ-transitions) intersects F.
3. For a DFA, verify EVERY state has exactly one outgoing arrow for EVERY symbol in Σ (add a dead/trap state if invalid patterns must stay rejected forever).
4. Convert an NFA (with or without λ-transitions) to a DFA by subset construction: define the λ-closure of a state set as all states reachable from it by zero or more λ-transitions, start at the λ-closure of {q₀}, form each next DFA state for reachable subset S and symbol a as the λ-closure of the union of all a-successors of states in S, and mark a subset accepting whenever it contains at least one NFA accepting state.
5. Convert a regular expression to an equivalent λ-NFA with one start and one accepting state by structural induction: base cases use two states with an a-edge for symbol a ∈ Σ, a λ-edge for λ, and no edge for ∅. Always take fresh vertex-disjoint copies of the operand automata N(R) and N(S) before wiring them (for instance, building 00 requires two separate copies of N(0) so linking the first accept to the second start does not loop back and accept 0⁺ (one or more 0s)): for union R|S, add a new start with λ-edges into both starts and a new accept with λ-edges from both accepts; for concatenation RS, link N(R)'s accept to N(S)'s start with a λ-edge; and for star R*, add a new start and new accept with λ-edges from new start to N(R)'s start and directly to new accept, plus λ-edges from N(R)'s accept back to N(R)'s start and forward to new accept.
6. Convert a DFA back to a regular expression by state elimination: add a fresh start s with a λ-edge to q₀ and a fresh sole accepting state t with λ-edges from every state in F, initialize each ordered pair's label R_{ij} as the union of all direct transition labels from i to j (including the newly added λ-edges, or ∅ if no direct edge exists), eliminate all original states k one by one via R_{ij} ← R_{ij} | R_{ik} R_{kk}* R_{kj}, and read the resulting expression on the edge from s to t.
7. Prove a language like {0^{n}1^{n} : n ≥ 0} is non-regular (that no DFA recognizes it) via the pigeonhole principle: any k-state DFA must send two distinct prefixes 0^{i} and 0^{j} (0 ≤ i < j ≤ k) to the same state, so appending the shared suffix 1^{i} routes 0^{i}1^{i} (which must accept) and 0^{j}1^{i} (which must reject) to the exact same final state, a contradiction.

## Table

```quarry-table
head:
- Model
- Transitions per (state, symbol)
- Expressive power
rows:
- - DFA
  - Exactly 1 next state (deterministic)
  - All regular languages; O(n) scan
- - NFA
  - "0, 1, or many next states (+ optional λ jumps)"
  - Exact same regular languages (via subset construction)
- - Regular expression
  - Not applicable (expression syntax uses Σ, ∅, λ with union |, concat, star *)
  - Exact same regular languages (Kleene's theorem)
- - Non-regular language
  - Not applicable (needs unbounded memory, e.g., {0^{n}1^{n}})
  - No DFA or NFA recognizes it ({0^{n}1^{n}} is recognized by a pushdown automaton; some non-regular languages have no Turing-machine recognizer)
```

## Worked example

```quarry-example
id: discrete-mathematics/graphs-trees-and-automata/finite-automata-and-regular-languages/example
title: Building a DFA for binary numbers divisible by 3
q: Design a 3-state DFA over Σ = {0, 1} that accepts binary strings representing integers divisible by 3 (reading most-significant bit first; treat λ as 0).
steps:
- do: Define three states q₀, q₁, q₂ representing the current binary value's remainder modulo 3 (0, 1, or 2), with start state q₀ and accept set F = {q₀}.
  because: Only the current remainder mod 3 matters when appending a new bit.
- do: 'Derive the transition rule: appending bit b ∈ {0, 1} multiplies the current value by 2 and adds b, so δ(q_{r}, b) = q_{(2r + b) mod 3}.'
  because: In base 2, appending bit b shifts every existing bit one place to the left, doubling each bit's power-of-2 place value (so the existing value v becomes 2v), and the new rightmost bit in the 2⁰ = 1 place adds b ∈ {0, 1}.
- do: 'Fill all six transitions: from q₀: 0→q₀, 1→q₁; from q₁: 0→q₂, 1→q₀; from q₂: 0→q₁, 1→q₂.'
  because: 'Check all six entries modulo 3: from q₀, 2(0) + 0 = 0 ≡ 0 and 2(0) + 1 = 1 ≡ 1; from q₁, 2(1) + 0 = 2 ≡ 2 and 2(1) + 1 = 3 ≡ 0; from q₂, 2(2) + 0 = 4 ≡ 1 and 2(2) + 1 = 5 ≡ 2 (mod 3).'
- do: 'Trace ''110'' (binary 6): q₀ -(1)→ q₁ -(1)→ q₀ -(0)→ q₀ ∈ F (Accepted). Trace ''101'' (binary 5): q₀ -(1)→ q₁ -(0)→ q₂ -(1)→ q₂ ∉ F (Rejected).'
  because: "6 ≡ 0 (mod 3) accepts and 5 ≡ 2 (mod 3) rejects."
a: States {q₀, q₁, q₂}, start/accept q₀, with δ(q_{r}, b) = q_{(2r + b) mod 3}.
check: 'Verify the invariant by induction on prefix length: the empty prefix λ has value 0 ≡ 0 (mod 3) and starts in q₀. If a prefix w of binary value v lands in q_{r} with r = v mod 3, appending bit b ∈ {0, 1} yields value 2v + b ≡ 2r + b (mod 3) and transitions via δ(q_{r}, b) = q_{(2r + b) mod 3}, keeping the state index equal to the remainder modulo 3. Because q₀ is the sole accepting state, the DFA accepts w iff 3 divides its binary value (for example, ''1001'' = 9 traces q₀ → q₁ → q₂ → q₁ → q₀).'
```

## The trap

Leaving a symbol transition out of a DFA state (or drawing two arrows with the same symbol from one state), which turns the machine into an NFA rather than a valid DFA: whenever a forbidden prefix must stay rejected forever, route every invalid symbol into an explicit rejecting trap state that loops to itself on every symbol in Σ.

## Other ways to see it

```quarry-ways
- label: As a complete DFA transition table
  text: 'Writing δ(q, a) as a grid verifies determinism at a glance: every cell holds exactly one state, confirming zero missing or ambiguous transitions.'
  visual:
    kind: value_rows
    params:
      headings:
      - State
      - On 0
      - On 1
      rows:
      - - q₀ (start, acc)
        - q₀
        - q₁
      - - q₁ (odd 1s)
        - q₁
        - q₀
      focus:
      - 1
    caption: Every (state, symbol) entry names one unique next state for the even-1s DFA.
- label: As tracing an NFA's active state set on input '1001'
  text: 'Watch how the lesson''s 3-state ends-in-''01'' NFA runs on ''1001'' by updating the set of states it can occupy simultaneously after each symbol: start in {q₀}; on ''1'', q₀ moves to {q₀}; on the first ''0'', q₀ branches to {q₀, q₁} (staying ready at q₀ while testing a candidate start of ''01'' at q₁); on the second ''0'', the old q₁ branch dies (no 0-edge) while q₀ spawns a fresh {q₀, q₁}; on the final ''1'', q₀ stays at q₀ and q₁ advances to q₂, giving {q₀, q₂}, which accepts because q₂ is accepting.'
```

## Ways to say and write it

```quarry-forms
words: A DFA summarizes an entire prefix of arbitrary length inside one of finitely many states, whereas an NFA summarizes that prefix as the subset of all states reachable after reading it (including states reached via λ-transitions).
sentence: 'Complementation shows a practical difference between DFAs and NFAs: swapping accepting and non-accepting states (F → Q \ F) on a complete DFA immediately recognizes Σ* \ L, whereas flipping accepting states on an NFA can fail because a string may have both an accepting and a rejecting path.'
math:
- 'M = (Q, Σ, δ, q₀, F), δ : Q × Σ → Q; δ*(q, λ) = q, δ*(q, wa) = δ(δ*(q, w), a)'
- 'L(M) = {w ∈ Σ* : δ*(q₀, w) ∈ F}'
analogy: A DFA is like an elevator floor indicator that tracks only which floor the car sits on, forgetting the full sequence of earlier stops while still knowing which next floor a button press will reach.
```

## Strategy

```quarry-strategy
title: Designing a DFA from a language description
steps:
- 'Ask: ''After reading a prefix, what finite summary determines whether future suffixes will lead to acceptance?'''
- 'Create one state for each distinct summary (e.g., remainder mod 3 has 3 states; ending in ''01'' uses 3 states tracking the longest current suffix that is also a prefix of ''01'': λ, ''0'', or ''01'').'
- Verify each outgoing transition preserves the prefix meaning assigned to its target state (establishing correctness); if you also want a minimal DFA, remove any state unreachable from q₀ and merge any distinct states that agree on all future suffixes.
- 'Test the DFA on edge strings: λ, single symbols, short accepted strings, and tricky rejected strings.'
flow:
- ask: Can every prefix be summarized by finitely many equivalence classes that completely determine which future suffixes lead to acceptance?
  "yes": Encode those finitely many summary classes into Q and fill out δ(q, a) completely.
  "no": No DFA exists (whether due to unbounded counting like {0^{n}1^{n}} or unbounded order comparison like binary palindromes); prove non-regularity by exhibiting infinitely many pairwise distinguishable prefixes and applying the pigeonhole principle.
```

## Common mistakes

```quarry-counter
- wrong: NFAs can recognize strictly more languages than DFAs because NFAs can guess the right path.
  why: Subset construction converts ANY n-state NFA into an equivalent DFA with at most 2^{n} states recognizing the exact same language.
  right: NFAs can be exponentially more compact than DFAs, yet DFAs and NFAs recognize the exact same class of regular languages.
```

## Tips

- Verify a DFA by checking every (state, symbol) pair individually to confirm each has exactly one outgoing transition (counting |Q| × |Σ| arrows alone can miss a duplicate on one pair paired with a missing arrow on another, or multi-label arrows).
- When building a non-regularity proof from two colliding prefixes x and y, choose the distinguishing suffix z by completing x alone into a string xz ∈ L (for example, from colliding prefixes 0^{i} and 0^{j} in {0^{n}1^{n}}, complete 0^{i} with z = 1^{i}; for palindromes from 0^{i}1 and 0^{j}1, complete 0^{i}1 with z = 0^{i}), then verify that the exact same z fails to complete y (yz ∉ L).

## Reminders

```quarry-remind
- skill: Pigeonhole and inclusion-exclusion
  text: The pigeonhole principle directly proves finite automata cannot recognize {0^{n}1^{n}} because k + 1 prefixes collide inside k states.
- skill: Sets, operations, and power sets
  text: Subset construction builds a DFA whose states come directly from the power set P(Q) of the NFA's states.
```

## Practice ladder

```quarry-ladder
- id: discrete-mathematics/graphs-trees-and-automata/finite-automata-and-regular-languages/ladder/regex-to-language-matching
  title: Reading regular expressions precisely
  q: Describe in plain words the language over Σ = {0, 1} given by the regular expression 0(0|1)*1, and test '01', '0', and '01101'.
  steps:
  - do: 'Read the three concatenated pieces: mandatory leading ''0'', then zero or more arbitrary bits (0|1)*, then mandatory trailing ''1''.'
    because: Kleene star * permits 0 or more repetitions of (0|1).
  - do: 'Test the three strings: ''01'' matches (middle is λ); ''0'' fails (lacks trailing 1); ''01101'' matches (starts with 0, ends with 1).'
    because: Every string of length ≥ 2 starting with 0 and ending with 1 belongs to the language.
  a: All binary strings that start with 0 and end with 1; '01' and '01101' match, '0' does not.
  check: 'Double-inclusion check for the language: every string in L(0(0|1)*1) equals 0 · u · 1 for some u ∈ {0, 1}*, so it has length ≥ 2, starts with 0, and ends with 1; conversely, any binary string of length ≥ 2 starting with 0 and ending with 1 splits as 0 · u · 1 with middle substring u ∈ (0|1)*, so it matches. For the three samples, ''01'' = 0 · λ · 1 and ''01101'' = 0 · 110 · 1 match, whereas ''0'' has length 1 and cannot supply both endpoints.'
- id: discrete-mathematics/graphs-trees-and-automata/finite-automata-and-regular-languages/ladder/subset-construction-nfa-to-dfa
  title: Converting an NFA to a DFA by subset construction
  q: An NFA for strings ending in '01' has states {q₀, q₁, q₂} (start q₀, accept q₂) with transitions q₀ -(0)→ {q₀, q₁}, q₀ -(1)→ {q₀}, q₁ -(1)→ {q₂}. Compute the DFA transitions starting from {q₀}.
  steps:
  - do: 'From {q₀}: on 0 go to {q₀, q₁}; on 1 stay at {q₀}.'
    because: Reading 0 could stay in q₀ or begin '01' at q₁.
  - do: 'From {q₀, q₁}: on 0 go to {q₀, q₁} ∪ ∅ = {q₀, q₁}; on 1 go to {q₀} ∪ {q₂} = {q₀, q₂} (accepting since q₂ ∈ subset).'
    because: Take the union of transitions across every state in the subset.
  - do: 'From {q₀, q₂}: on 0 go to {q₀, q₁}; on 1 go to {q₀}. All three reachable subsets are now closed.'
    because: State q₂ has no outgoing transitions on 0 or 1, so the union of successors from {q₀, q₂} equals the successors of q₀ alone ({q₀, q₁} on 0 and {q₀} on 1), and neither target introduces a new subset.
  a: 'In state order {q₀}, {q₀, q₁}, {q₀, q₂} (accepting), the transition pairs on (0, 1) are: {q₀} → ({q₀, q₁}, {q₀}); {q₀, q₁} → ({q₀, q₁}, {q₀, q₂}); {q₀, q₂} → ({q₀, q₁}, {q₀}).'
  check: 'Check each pair against NFA successors: from {q₀}: 0→{q₀, q₁}, 1→{q₀}; from {q₀, q₁}: 0→{q₀, q₁} ∪ ∅ = {q₀, q₁}, 1→{q₀} ∪ {q₂} = {q₀, q₂}; from {q₀, q₂}: 0→{q₀, q₁} ∪ ∅ = {q₀, q₁}, 1→{q₀} ∪ ∅ = {q₀}. Tracing ''001'' lands in {q₀, q₂} (accepts).'
- id: discrete-mathematics/graphs-trees-and-automata/finite-automata-and-regular-languages/ladder/proving-palindromes-not-regular
  title: Proving binary palindromes are not regular
  q: 'Use the Pigeonhole Principle to prove that no DFA can recognize the language of binary palindromes L = {w ∈ {0, 1}* : w = w^{R}}, where w^{R} is the reversal of w.'
  steps:
  - do: Suppose for contradiction that a DFA M with k ≥ 1 states recognizes L. Feed M the k + 1 distinct prefixes 0^{m}1 for m = 0, 1, ..., k (namely 1, 01, 001, ..., 0^{k}1).
    because: Each prefix ends with a single 1 that separates its leading run of 0s from any suffix appended afterward, and there are k + 1 prefixes for only k states.
  - do: By the Pigeonhole Principle, two distinct prefixes 0^{i}1 and 0^{j}1 (with 0 ≤ i < j ≤ k) land in the same state q = δ*(q₀, 0^{i}1) = δ*(q₀, 0^{j}1).
    because: Mapping k + 1 prefixes into k states forces a state collision.
  - do: 'Append the shared suffix 0^{i} to both prefixes: because both reach q, M ends in the same final state on 0^{i}10^{i} and 0^{j}10^{i}. Yet 0^{i}10^{i} ∈ L (it equals its own reversal) whereas 0^{j}10^{i} ∉ L (its reversal is 0^{i}10^{j} ≠ 0^{j}10^{i} since i < j), a contradiction.'
    because: Once two prefixes merge into one state, a DFA must make the same accept/reject decision after reading any common suffix.
  a: 'No DFA can recognize L = {w ∈ {0, 1}* : w = w^{R}}, so binary palindromes are not regular.'
  check: The reversal of 0^{i}10^{i} is 0^{i}10^{i} (matching forward and backward, so in L), while 0^{j}10^{i} starts with j zeros before its unique 1 whereas its reversal 0^{i}10^{j} starts with i < j zeros (so 0^{j}10^{i} ∉ L), confirming the contradiction for every k ≥ 1.
```

## Flash cards

```quarry-flash
- id: discrete-mathematics/graphs-trees-and-automata/finite-automata-and-regular-languages/flash/dfa-vs-nfa-power
  q: Do NFAs recognize a strictly larger set of languages than DFAs?
  a: No; subset construction converts any NFA into an equivalent DFA (proving NFAs and DFAs recognize the exact same regular languages), and Kleene's theorem establishes equivalence with regular expressions.
- id: discrete-mathematics/graphs-trees-and-automata/finite-automata-and-regular-languages/flash/subset-construction-max-states
  q: An NFA with n states converts into an equivalent DFA with at most how many states?
  a: At most 2^{n} states (one per subset in the power set P(Q)).
- id: discrete-mathematics/graphs-trees-and-automata/finite-automata-and-regular-languages/flash/classic-non-regular-language
  q: Give a canonical example of a language that no finite automaton can recognize, and explain why in one line.
  a: '{0^{n}1^{n} : n ≥ 0}: in any k-state DFA, two distinct prefixes 0^{i} and 0^{j} (i < j) must land in the same state by the pigeonhole principle, yet appending 1^{i} requires accepting 0^{i}1^{i} while rejecting 0^{j}1^{i}, a contradiction.'
```
