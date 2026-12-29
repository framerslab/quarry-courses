---
id: "0db6a443-87a6-5c0f-a843-d92d0efa9fbf"
slug: golden-evals-and-retrieval-metrics
title: Golden sets and retrieval metrics
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: ai-engineering/evaluation-and-adaptation/golden-evals-and-retrieval-metrics
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: huyen-ai-eng
    publisher: O'Reilly Media
    title: 'Chip Huyen: AI Engineering: Building Applications with Foundation Models'
    url: https://www.oreilly.com/library/view/ai-engineering/9781098166298/
    accessed: "2026-12-09"
    license: All rights reserved
  - id: nist-ai-rmf
    publisher: National Institute of Standards and Technology (NIST)
    title: Artificial Intelligence Risk Management Framework (AI RMF 1.0)
    url: https://www.nist.gov/itl/ai-risk-management-framework
    accessed: "2026-12-09"
    license: Public domain (US Government)
  - id: openai-pe
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Evaluation Best Practices'
    url: https://developers.openai.com/api/docs/guides/prompt-engineering
    accessed: "2026-12-09"
    license: All rights reserved
  - id: fsdl-llm
    publisher: Full Stack Deep Learning
    title: 'Full Stack Deep Learning: LLM Bootcamp'
    url: https://fullstackdeeplearning.com/llm-bootcamp/
    accessed: "2026-12-09"
    license: All rights reserved
---

# Golden sets and retrieval metrics

## In plain words

An **evaluation harness** scores an AI system automatically on a versioned **golden dataset** of representative queries, tricky edge cases, and expected behaviors. Running deterministic code assertions alongside retrieval metrics like **Recall@k** and **Mean Reciprocal Rank (MRR)** lets teams test prompt, model, or index edits against measured benchmarks before shipping. [src:huyen-ai-eng] [src:nist-ai-rmf]

Deterministic code assertions compare parsed JSON fields, tool names, and status codes against hand-verified expected answers before calling any model judge. Whenever a user surfaces a production failure, redact PII from that input and append it with its expected outcome into the golden eval set as a permanent regression case. Start small (30 to 100 real examples covering normal queries, boundary inputs, and abstention cases provide a concrete starting baseline) and grow the suite from real error analysis. [src:huyen-ai-eng] [src:openai-pe]

Retrieval Recall@k and MRR measure whether expected chunks appear in the retrieved set and how high they rank, whereas generator citation checks measure whether generated claims cite and match the retrieved chunks. Slice overall scores by user intent, language, and document type so localized failures in a high-risk category remain visible alongside the aggregate average. [src:fsdl-llm] [src:nist-ai-rmf]

## Picture

```quarry-visual
caption: Four layered evaluation dimensions covering schema validity, top-k retrieval recall, first-hit ranking, and factual grounding. [src:huyen-ai-eng]
alt: Table listing evaluation metrics (Schema, Recall@5, MRR, Grounded) with what each metric checks (schema conformance, top-5 hits, first hit rank, cited claims) and what each measures (schema validation pass rate, hit fraction, mean reciprocal rank, support rate). [src:huyen-ai-eng]
drawing:
  kind: value_rows
  params:
    headings:
    - Metric
    - Checks
    - Measures
    rows:
    - - Schema
      - Matches schema
      - Schema pass %
    - - Recall@5
      - Top-5 hits
      - Hit fraction
    - - MRR
      - First hit rank
      - Mean 1/rank
    - - Grounded
      - Cited claims
      - Support rate
    focus: []
  alt: Table listing evaluation metrics (Schema, Recall@5, MRR, Grounded) with what each metric checks (schema conformance, top-5 hits, first hit rank, cited claims) and what each measures (schema validation pass rate, hit fraction, mean reciprocal rank, support rate). [src:huyen-ai-eng]
```

![Table listing evaluation metrics (Schema, Recall@5, MRR, Grounded) with what each metric checks (schema conformance, top-5 hits, first hit rank, cited claims) and what each measures (schema validation pass rate, hit fraction, mean reciprocal rank, support rate).](./assets/diagrams/golden-evals-and-retrieval-metrics-picture-1.svg)

## Why it works

Eyeballing three manual chat transcripts (often called vibe-checking) misses silent regressions because editing one phrasing can break older edge cases. [src:huyen-ai-eng] Deterministic code checks run locally without consuming LLM tokens, while retrieval metrics measure search changes directly without running generation calls. [src:fsdl-llm] [src:openai-pe]

## The rule

Build a versioned golden set from real user traffic and failures, run deterministic schema, tool, and retrieval (`Recall@k`, `MRR`) metrics first, and report metrics broken down by failure slice rather than one blended average. [src:huyen-ai-eng] [src:nist-ai-rmf]

## How to do it

1. Collect 30 to 100 real inputs spanning common queries, edge cases, multi-hop questions, and unanswerable abstention prompts. [src:huyen-ai-eng]
2. Label each example with expected JSON keys, expected tool calls, relevant `doc_id` targets, or concise binary pass criteria. [src:huyen-ai-eng]
3. Run deterministic code assertions first (valid schema, allowed enum, exact tool name, valid citation IDs). [src:openai-pe]
4. Score the retriever independently with Recall@k and MRR across the golden query-to-doc mapping. [src:fsdl-llm]
5. Whenever a production incident occurs, redact PII and append the failing case to the golden suite permanently. [src:huyen-ai-eng]

## Worked example

```quarry-example
- id: ai-engineering/evaluation-and-adaptation/golden-evals-and-retrieval-metrics/compute-recall-and-mrr
  title: Compute Recall@3 and MRR over four retrieval cases
  code: |-
    cases = [
        ("d2", ["d2", "d7", "d1"]),
        ("d5", ["d1", "d5", "d9"]),
        ("d8", ["d3", "d4", "d6"]),
        ("d4", ["d4", "d2", "d9"]),
    ]

    hits = 0
    rr_sum = 0.0
    for expected, retrieved in cases:
        if expected in retrieved:
            hits += 1
            rr_sum += 1.0 / (retrieved.index(expected) + 1)

    print("Recall@3:", hits / len(cases))
    print("MRR:", rr_sum / len(cases))
  stdin: ""
  output: |
    Recall@3: 0.75
    MRR: 0.625
  text: Three of four queries locate their expected document inside the top 3 (`Recall@3 = 0.75`), while reciprocal ranks `1`, `0.5`, `0`, and `1` average to `MRR = 0.625`. [src:huyen-ai-eng] [src:fsdl-llm]
```

## Trace

```quarry-trace
caption: Trace Recall@3 and reciprocal rank per golden query [src:fsdl-llm]
columns:
- Query
- Expected doc
- Rank in top 3
- Reciprocal rank
rows:
- cells:
  - Q1
  - '`d2`'
  - "1"
  - '`1.0`'
  text: Immediate top hit earns full reciprocal rank (`1 / 1 = 1.0`). [src:fsdl-llm]
- cells:
  - Q2
  - '`d5`'
  - "2"
  - '`0.5`'
  text: 'Found at rank 2 inside the top 3: counts as a Recall@3 hit and half reciprocal rank (`1 / 2 = 0.5`). [src:fsdl-llm]'
- cells:
  - Q3
  - '`d8`'
  - Miss
  - '`0.0`'
  text: Missing from the top 3 counts as a Recall@3 miss and contributes `0.0` to MRR. [src:fsdl-llm]
- cells:
  - Q4
  - '`d4`'
  - "1"
  - '`1.0`'
  text: Top hit brings mean reciprocal rank across the four queries to `2.5 / 4 = 0.625`. [src:fsdl-llm]
```

## The trap

Iterating prompts repeatedly against the exact same small eval set until it hits 100 percent causes test-set overfitting: prompts memorize quirks of those 40 examples while failing on unseen user traffic. Hold out a fresh slice of recent production logs that prompt authors never inspect during tuning. [src:huyen-ai-eng] [src:nist-ai-rmf]

## Quick checks

```quarry-quick
- id: ai-engineering/evaluation-and-adaptation/golden-evals-and-retrieval-metrics/qc-mrr-vs-recall
  q: Two retrievers both achieve `Recall@5 = 0.90` and produce identical ranks on every query in the eval set except one, which has a single relevant chunk that Retriever A places at rank 1 while Retriever B places it at rank 5. Which metric distinguishes them?
  a: 'Mean Reciprocal Rank (MRR): on that differing query, Retriever A contributes a reciprocal rank of `1` (`1 / 1`) while Retriever B contributes `0.2` (`1 / 5`), so with all other queries tied, Retriever A has the higher aggregate MRR (and if every hit in their 90 percent Recall@5 landed at rank 1 versus rank 5 with `0` on misses, aggregate MRR would be `0.90` versus `0.18`).'
  why: Recall@5 treats rank 1 and rank 5 identically, whereas MRR averages `1 / rank` across queries (counting `0` on misses), rewarding higher-ranked hits.
  cite: fsdl-llm
- id: ai-engineering/evaluation-and-adaptation/golden-evals-and-retrieval-metrics/qc-slice-hiding
  q: Overall pass rate across 200 golden cases is 95 percent, yet all 10 failures occur on the 20 billing refund questions in the suite. Why is reporting only the aggregate 95 percent misleading?
  a: The 95 percent global average hides that every failure occurs in the billing refund slice, where 10 of 20 cases (50 percent) failed.
  why: Per-slice reporting surfaces localized failures and their exact slice rate (`10 / 20 = 50%`) that blended averages conceal.
  cite: nist-ai-rmf
- id: ai-engineering/evaluation-and-adaptation/golden-evals-and-retrieval-metrics/qc-deterministic-first
  q: Why should you check JSON schema validity and expected tool names with Python assertions instead of an LLM judge?
  a: Python code assertions check schema validity and tool names directly and deterministically without consuming LLM tokens.
  why: Reserve probabilistic model grading for subjective or open-ended criteria that code cannot check directly.
  cite: openai-pe
```
