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
    title: 'Claude Platform Docs: Prompting best practices'
    url: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
    accessed: "2026-12-24"
    license: All rights reserved
  - id: openai-pe
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Prompt Engineering Guide'
    url: https://developers.openai.com/api/docs/guides/prompt-engineering
    accessed: "2026-12-09"
    license: All rights reserved
  - id: wei-cot
    publisher: arXiv
    title: 'Wei et al.: Chain-of-Thought Prompting Elicits Reasoning in Large Language Models'
    url: https://arxiv.org/pdf/2201.11903
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: zhao-calibrate
    publisher: arXiv
    title: 'Zhao et al.: Calibrate Before Use: Improving Few-Shot Performance of Language Models'
    url: https://arxiv.org/pdf/2102.09690
    accessed: "2026-12-24"
    license: arXiv perpetual non-exclusive license
  - id: prompt-report
    publisher: arXiv
    title: 'Schulhoff et al.: The Prompt Report: A Systematic Survey of Prompt Engineering Techniques'
    url: https://arxiv.org/pdf/2406.06608
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: Few-Shot Prompting Design Decisions
  - id: abstention-survey
    publisher: arXiv
    title: 'Wen et al.: Know Your Limits: A Survey of Abstention in Large Language Models'
    url: https://arxiv.org/pdf/2407.18418
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: Prompting-based methods
  - id: structure-tax
    publisher: Association for Computational Linguistics
    title: 'Kumar et al.: Structure Tax: How Structured Output affects LLMs Performance'
    url: https://aclanthology.org/2026.aacl-long.209.pdf
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: openai-reasoning
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Reasoning best practices'
    url: https://developers.openai.com/api/docs/guides/reasoning-best-practices
    accessed: "2026-12-24"
    license: All rights reserved
  - id: openai-accuracy
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Optimizing LLM Accuracy'
    url: https://developers.openai.com/api/docs/guides/optimizing-llm-accuracy
    accessed: "2026-12-24"
    license: All rights reserved
  - id: openai-advanced
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Advanced usage'
    url: https://developers.openai.com/api/docs/guides/advanced-usage
    accessed: "2026-12-24"
    license: All rights reserved
---

# Few-shot and step-by-step prompts

## In plain words

**Few-shot prompting** illustrates expected format and boundary decisions through a small set of worked input-output examples, while **chain-of-thought (CoT)** decomposition asks the model to emit intermediate steps before a final answer. Both patterns supply concrete demonstrations or intermediate workspace when abstract rules alone leave gray areas. [src:openai-pe] [src:anthropic-pe] [src:wei-cot]

Place few-shot input-output examples inside explicit delimiters under the system rubric so that the model can tell them apart from instructions. [src:openai-pe] [src:anthropic-pe]

For multi-step arithmetic, commonsense, or symbolic problems, asking a non-reasoning model to write its intermediate steps before the final answer lets it spend more computation on the problems that need more steps. [src:wei-cot] [src:openai-reasoning] On dedicated reasoning models that perform hidden internal deliberation, keep prompts focused on clear constraints and success criteria rather than scripting verbose step-by-step scratchpads. [src:openai-reasoning]

## Picture

```quarry-visual
caption: Escalate prompting complexity only when simpler baselines miss eval targets. [src:openai-accuracy]
alt: 'Four stacked illustrative stage tiles showing a progressive prompting workflow: Zero-shot (Direct), Few-shot (3 examples), Steps (Plan first), and Verify (Check rule).'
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
  alt: 'Four stacked illustrative stage tiles showing a progressive prompting workflow: Zero-shot (Direct), Few-shot (3 examples), Steps (Plan first), and Verify (Check rule).'
```

![Four stacked illustrative stage tiles showing a progressive prompting workflow: Zero-shot (Direct), Few-shot (3 examples), Steps (Plan first), and Verify (Check rule).](./assets/diagrams/few-shot-and-chain-of-thought-picture-1.svg)

## Why it works

Each generated token can draw only on the tokens before it. Asking a model without hidden reasoning for the final verdict first commits it before any step is worked; steps written first can inform the verdict. [src:structure-tax]

## The rule

Start with a clear zero-shot prompt. [src:openai-accuracy] When it misses the target, add balanced, diverse examples that cover edge cases and abstentions. [src:anthropic-pe] [src:prompt-report] [src:abstention-survey] Keep reasoning and the final answer in separate fields, so downstream code reads only the verdict. [src:anthropic-pe]

## How to do it

1. Establish a zero-shot baseline score on a small test set before adding extra prompt tokens. [src:openai-accuracy]
2. Start with 3 to 5 representative examples, or one per label when there are more labels than that. Include an ambiguous boundary case, and an "unknown" case whose text does not say enough to decide. [src:anthropic-pe] [src:prompt-report] [src:abstention-survey]
3. Give each label the same number of examples, then try several example orders on the test set. Models can favor a label that appears often or near the end of the examples. [src:prompt-report] [src:zhao-calibrate]
4. On standard chat models that have to apply rules in several steps, ask for a brief `reasoning` field before the `decision` field. [src:structure-tax]
5. Measure accuracy, latency, and input/output token cost before keeping any added examples or step prompts. [src:openai-accuracy] [src:openai-advanced]

## Worked example

```quarry-example
- id: ai-engineering/models-and-prompting/few-shot-and-chain-of-thought/balanced-few-shot-format
  title: Assemble balanced few-shot examples with explicit labels
  code: |-
    EXAMPLES = [
        {"text": "Charged twice for invoice 91", "label": "billing"},
        {"text": "Invoice PDF crashes when clicking export", "label": "bug"},
        {"text": "Thanks for the quick update.", "label": "none"},
        {"text": "It happened again today.", "label": "unknown"},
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
    Classes covered: 4
    Example 1 input: Charged twice for invoice 91
    Example 1 label: billing
    Example 2 input: Invoice PDF crashes when clicking export
    Example 2 label: bug
    Example 3 input: Thanks for the quick update.
    Example 3 label: none
    Example 4 input: It happened again today.
    Example 4 label: unknown
  text: The set has one example for each of the four labels. `Invoice PDF crashes when clicking export` mentions an invoice and is labeled `bug`, so it shows the boundary with `billing`. `none` marks a message that needs no action, and `unknown` marks one that does not say enough to decide. The printed order is one of 24 that a test set can compare.
```

## Trace

```quarry-trace
caption: Compare prompt patterns by token cost and error mode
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
  - Can miss subtle edge labels
  text: 'Say zero-shot scores 92 of 100 and three examples bring 93: that one answer costs the added tokens on every request.'
- cells:
  - Few-shot (3-5)
  - Moderate input tokens
  - Supplies concrete input-output format and boundary examples
  - Label bias if examples are skewed
  text: Four `spam` examples beside one `not spam` can teach the ratio instead of the rule. [src:zhao-calibrate]
- cells:
  - Step-by-step CoT
  - Higher output tokens
  - Allocates intermediate tokens to multi-step checks
  - Adds latency; a written step can be wrong
  text: For some models an output token has a different price from an input token, and each extra reasoning token the model writes adds time to the call. [src:openai-advanced]
```

## The trap

Putting the final answer field *before* the reasoning field in a JSON template defeats step-by-step decomposition in a model without hidden reasoning. Generation runs left to right, so the model commits to the answer first and the reasoning comes too late to inform it. Put brief reasoning before the verdict field when using CoT. [src:structure-tax]

## Quick checks

```quarry-quick
- id: ai-engineering/models-and-prompting/few-shot-and-chain-of-thought/qc-order-of-fields
  q: In a non-reasoning model JSON response with `reasoning` and `verdict` keys, which key should appear first if you want the verdict conditioned on the reasoning, and why?
  a: Put `reasoning` before `verdict` if the verdict should be generated using that reasoning; either key order is valid JSON, but left-to-right decoding lets later tokens depend on earlier ones.
  why: Autoregressive decoding imposes no required JSON key order, yet emitting `verdict` first means the model generates the verdict before the reasoning tokens exist in context.
  cite: structure-tax
- id: ai-engineering/models-and-prompting/few-shot-and-chain-of-thought/qc-skewed-shots
  q: You supply five few-shot examples for a spam filter and all five are labeled `spam`. What failure mode does this introduce?
  a: 'Majority-label bias: the model can label legitimate messages as `spam`.'
  why: A model can favor the label it sees most in the examples. Adding legitimate messages in equal number, some of them borderline, removes that imbalance.
  cite: zhao-calibrate
- id: ai-engineering/models-and-prompting/few-shot-and-chain-of-thought/qc-reasoning-models
  q: When calling a dedicated reasoning model that already runs internal deliberation, what should your prompt emphasize instead of manual step-by-step scripts?
  a: Clear task goals, constraints, edge-case rules, and exact output format.
  why: The model plans its own intermediate steps, so a hand-written script adds tokens and can hold it to a worse plan.
  cite: openai-reasoning
```
