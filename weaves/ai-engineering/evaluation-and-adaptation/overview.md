---
id: "72ccfceb-b80e-5b29-9abe-43fd1cfab219"
slug: overview
title: Evaluation and model adaptation
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: ai-engineering/evaluation-and-adaptation
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - golden-evals-and-retrieval-metrics
  - llm-as-judge-and-ci-gates
  - prompting-rag-and-fine-tuning
---

# Evaluation and model adaptation

## The story

Measure AI applications rigorously before changing prompts or weights: build golden datasets with deterministic assertions and retrieval metrics, calibrate LLM-as-judge rubrics behind CI regression gates, and decide cleanly among prompting, RAG, and SFT or LoRA fine-tuning.

## Vocabulary

```quarry-vocab
- id: golden-eval-set
  term: golden evaluation set
  plain: A curated, versioned collection of real user inputs, edge cases, and expected answers or rubrics used to measure quality on the same inputs across changes.
- id: recall-at-k
  term: Recall@k
  plain: The fraction of relevant documents for a query retrieved inside the top k results (which equals a binary hit or miss when each query has one relevant document).
- id: mrr
  term: Mean Reciprocal Rank (MRR)
  plain: The average of 1 / rank of the first relevant result across queries, rewarding retrievers that place the right chunk at rank 1 rather than rank 5.
- id: llm-as-judge
  term: LLM-as-judge
  plain: Using a calibrated language model with a concrete rubric to grade open-ended outputs at scale when exact string matching is too rigid.
- id: sft
  term: supervised fine-tuning (SFT)
  plain: Post-training a foundation model on curated input-output demonstrations to specialize its formatting, style, domain jargon, or latency profile.
- id: lora
  term: LoRA (Low-Rank Adaptation)
  plain: A parameter-efficient fine-tuning method that freezes base model weights and trains small low-rank adapter matrices added to selected weight layers.
```
