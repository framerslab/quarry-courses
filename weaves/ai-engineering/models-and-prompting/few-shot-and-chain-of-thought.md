---
id: "8da650aa-ee98-574d-b77d-0a2ae395b9a3"
slug: few-shot-and-chain-of-thought
title: Few-shot and step-by-step prompts
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: ai-engineering/models-and-prompting/few-shot-and-chain-of-thought
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: anthropic-pe
    publisher: Anthropic
    title: 'Anthropic Documentation: Prompt Engineering Overview'
    url: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview
    accessed: "2026-12-09"
    license: All rights reserved
  - id: openai-pe
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Prompt Engineering Guide'
    url: https://developers.openai.com/api/docs/guides/prompt-engineering
    accessed: "2026-12-09"
    license: All rights reserved
  - id: jurafsky-slp3
    publisher: Stanford University
    title: 'Dan Jurafsky & James H. Martin: Speech and Language Processing (3rd Ed. Draft)'
    url: https://web.stanford.edu/~jurafsky/slp3/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: huyen-ai-eng
    publisher: O'Reilly Media
    title: 'Chip Huyen: AI Engineering: Building Applications with Foundation Models'
    url: https://www.oreilly.com/library/view/ai-engineering/9781098166298/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: stanford-cs224n
    publisher: Stanford University
    title: 'Stanford CS 224N: Natural Language Processing with Deep Learning'
    url: https://web.stanford.edu/class/cs224n/
    accessed: "2026-12-09"
    license: All rights reserved
---

# Few-shot and step-by-step prompts

## In plain words

**Few-shot prompting** illustrates expected format and boundary decisions through a small set of worked input-output examples, while **chain-of-thought (CoT)** decomposition asks the model to emit intermediate steps before a final answer. Both patterns supply concrete demonstrations or intermediate workspace when abstract rules alone leave gray areas. [src:jurafsky-slp3] [src:anthropic-pe]

Place few-shot input-output examples inside explicit delimiters under the system rubric so they stand apart from live user records. Include examples spanning every output class, including ambiguous edge cases and abstentions, so the prompt demonstrates each label boundary instead of repeating one class. [src:anthropic-pe] [src:huyen-ai-eng]

For multi-step arithmetic, policy triage, or debugging, asking a non-reasoning model to emit structured intermediate reasoning before the final label allocates extra forward passes to subproblems. On dedicated reasoning models that perform hidden internal deliberation, keep prompts focused on clear constraints and success criteria rather than scripting verbose step-by-step scratchpads. [src:openai-pe] [src:stanford-cs224n]

## Picture

```quarry-visual
caption: Escalate prompting complexity only when simpler baselines miss eval targets. [src:huyen-ai-eng]
alt: 'Four stacked illustrative stage tiles showing a progressive prompting workflow: Zero-shot (Direct), Few-shot (3 examples), Steps (Plan first), and Verify (Check rule). [src:anthropic-pe] [src:huyen-ai-eng]'
drawing:
  kind: stage_tiles
  params:
    stages:
    - - Zero-shot
      - Direct
    - - Few-shot
      - "3 examples"
    - - Steps
      - Plan first
    - - Verify
      - Check rule
  alt: 'Four stacked illustrative stage tiles showing a progressive prompting workflow: Zero-shot (Direct), Few-shot (3 examples), Steps (Plan first), and Verify (Check rule). [src:anthropic-pe] [src:huyen-ai-eng]'
```

![Four stacked illustrative stage tiles showing a progressive prompting workflow: Zero-shot (Direct), Few-shot (3 examples), Steps (Plan first), and Verify (Check rule).](./assets/diagrams/few-shot-and-chain-of-thought-picture-1.svg)

## Why it works

Each generated token runs one transformer pass; asking for a final verdict on token 1 compresses all multi-step logic into a single pass, whereas emitting intermediate steps places earlier sub-results in context for later attention layers. [src:jurafsky-slp3] [src:stanford-cs224n] Meanwhile, two to five diverse few-shot examples supply concrete formatting templates and boundary demonstrations in fewer tokens than long prose descriptions. [src:anthropic-pe]

## The rule

Start with a clear zero-shot prompt, add balanced diverse few-shot examples covering edge cases and abstentions, and separate reasoning fields from final answer fields so downstream code parses only the verdict. [src:anthropic-pe] [src:huyen-ai-eng]

## How to do it

1. Establish a zero-shot baseline score on a small test set before adding extra prompt tokens. [src:huyen-ai-eng]
2. Select 3 to 5 representative few-shot examples covering each label class, including one ambiguous boundary case and one "unknown" or abstention case. [src:anthropic-pe]
3. Include equal counts across label classes and shuffle or rotate example order across runs so no single class dominates the demonstration block or stays permanently pinned to the final slot before the query. [src:anthropic-pe]
4. On standard chat models performing multi-step rules, emit a brief `reasoning` field before the `decision` field; on dedicated reasoning models, provide concise criteria without forcing redundant prose scratchpads. [src:openai-pe]
5. Measure accuracy, latency, and input/output token cost before keeping any added examples or step prompts. [src:huyen-ai-eng]

## Worked example

```quarry-example
- id: ai-engineering/models-and-prompting/few-shot-and-chain-of-thought/balanced-few-shot-format
  title: Assemble balanced few-shot examples with explicit labels
  code: |-
    EXAMPLES = [
        {"text": "Charged twice for invoice 91", "label": "billing"},
        {"text": "Invoice PDF crashes when clicking export", "label": "bug"},
        {"text": "Thanks for the quick update.", "label": "none"},
    ]

    lines = []
    for idx, ex in enumerate(EXAMPLES, 1):
        lines.append(f"Example {idx} input: {ex['text']}")
        lines.append(f"Example {idx} label: {ex['label']}")

    block = "\n".join(lines)
    print(f"Classes covered: {len({e['label'] for e in EXAMPLES})}")
    print(block)
  stdin: ""
  output: |
    Classes covered: 3
    Example 1 input: Charged twice for invoice 91
    Example 1 label: billing
    Example 2 input: Invoice PDF crashes when clicking export
    Example 2 label: bug
    Example 3 input: Thanks for the quick update.
    Example 3 label: none
  text: This balanced set covers all three labels with one example per class, including the negative `none` class and a borderline ticket (`Invoice PDF crashes when clicking export`) labeled `bug` rather than `billing`, so the prompt demonstrates both non-actionable input and the boundary between the two active classes. [src:anthropic-pe] [src:huyen-ai-eng]
```

## Trace

```quarry-trace
caption: Compare prompt patterns by token cost and error mode [src:huyen-ai-eng]
columns:
- Pattern
- Extra tokens
- Strength
- Failure risk
rows:
- cells:
  - Zero-shot
  - Minimal
  - Low-token starting baseline
  - Drifts on subtle edge labels
  text: Measure zero-shot first to establish a baseline for comparing accuracy and token cost against later prompt changes. [src:huyen-ai-eng]
- cells:
  - Few-shot (3-5)
  - Moderate input tokens
  - Supplies concrete input-output format and boundary examples
  - Label bias if examples are skewed
  text: Equal class counts in the example block remove class imbalance in the demonstrations themselves instead of repeating one majority label. [src:anthropic-pe]
- cells:
  - Step-by-step CoT
  - Higher output tokens
  - Allocates intermediate tokens to multi-step checks
  - Adds latency; post-hoc rationalization
  text: Per-token pricing and generation latency for output versus input tokens depend on the model and provider, and emitting extra reasoning tokens adds decode steps. [src:openai-pe]
```

## The trap

Putting the final answer field *before* the reasoning field in a JSON template defeats step-by-step decomposition: because generation is strictly left-to-right, the model commits to the answer first and only rationalizes it afterward. Always generate brief reasoning before the verdict field when using CoT. [src:jurafsky-slp3] [src:huyen-ai-eng]

## Quick checks

```quarry-quick
- id: ai-engineering/models-and-prompting/few-shot-and-chain-of-thought/qc-order-of-fields
  q: In a non-reasoning model JSON response with `reasoning` and `verdict` keys, which key should appear first if you want the verdict conditioned on the reasoning, and why?
  a: Put `reasoning` before `verdict` if the verdict should be generated using that reasoning; either key order is valid JSON, but left-to-right decoding lets later tokens depend on earlier ones.
  why: Autoregressive decoding imposes no required JSON key order, yet emitting `verdict` first means the model generates the verdict before the reasoning tokens exist in context.
  cite: jurafsky-slp3
- id: ai-engineering/models-and-prompting/few-shot-and-chain-of-thought/qc-skewed-shots
  q: You supply five few-shot examples for a spam filter and all five are labeled `spam`. What failure mode does this introduce?
  a: 'Majority-label bias: the model over-classifies legitimate messages as `spam`.'
  why: Few-shot prompts need balanced examples across every valid label, including negative and borderline cases.
  cite: anthropic-pe
- id: ai-engineering/models-and-prompting/few-shot-and-chain-of-thought/qc-reasoning-models
  q: When calling a dedicated reasoning model that already runs internal deliberation, what should your prompt emphasize instead of manual step-by-step scripts?
  a: Clear task goals, constraints, edge-case rules, and exact output format.
  why: Over-scripting internal reasoning steps can clash with a reasoning model's trained deliberation process and waste tokens.
  cite: openai-pe
```
