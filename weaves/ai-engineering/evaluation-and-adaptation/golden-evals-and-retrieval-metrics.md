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
  - id: openai-pe
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Evaluation Best Practices'
    url: https://developers.openai.com/api/docs/guides/evaluation-best-practices
    accessed: "2026-12-24"
    license: All rights reserved
  - id: nist-ai-rmf
    publisher: National Institute of Standards and Technology (NIST)
    title: Artificial Intelligence Risk Management Framework (AI RMF 1.0), NIST AI 100-1
    url: https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
    accessed: "2026-12-24"
    license: Public domain (US Government)
    section: "3.1 Valid and Reliable"
  - id: anthropic-evals
    publisher: Anthropic
    title: Demystifying evals for AI agents
    url: https://www.anthropic.com/research/demystifying-evals-for-ai-agents
    accessed: "2026-12-24"
    license: All rights reserved
  - id: databricks-datasets
    publisher: Databricks
    title: 'Databricks documentation: Building MLflow evaluation datasets'
    url: https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/build-eval-dataset
    accessed: "2026-12-24"
    license: All rights reserved
  - id: databricks-schema
    publisher: Databricks
    title: 'Databricks documentation: Evaluation dataset reference'
    url: https://docs.databricks.com/aws/en/mlflow3/genai/eval-monitor/concepts/eval-datasets
    accessed: "2026-12-24"
    license: All rights reserved
  - id: phoenix-code
    publisher: Arize AI
    title: 'Phoenix documentation: Code evaluators'
    url: https://arize.com/docs/phoenix/evaluation/concepts-evals/code-evaluators
    accessed: "2026-12-24"
    license: All rights reserved
  - id: promptfoo-checks
    publisher: Promptfoo
    title: 'Promptfoo documentation: Deterministic Metrics for LLM Output Validation'
    url: https://www.promptfoo.dev/docs/configuration/expected-outputs/deterministic/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: haystack-stats
    publisher: deepset
    title: 'Haystack documentation: Statistical Evaluation'
    url: https://docs.haystack.deepset.ai/docs/statistical-evaluation
    accessed: "2026-12-24"
    license: All rights reserved
  - id: elastic-rank-eval
    publisher: Elastic
    title: 'Elasticsearch Reference: Ranking evaluation'
    url: https://www.elastic.co/docs/reference/elasticsearch/rest-apis/search-rank-eval
    accessed: "2026-12-25"
    license: All rights reserved
  - id: alce
    publisher: arXiv
    title: 'Gao et al.: Enabling Large Language Models to Generate Text with Citations'
    url: https://arxiv.org/pdf/2305.14627
    accessed: "2026-12-24"
    license: arXiv perpetual non-exclusive license
  - id: google-slices
    publisher: Google
    title: 'Machine Learning Crash Course: Production ML systems: Monitoring pipelines'
    url: https://developers.google.com/machine-learning/crash-course/production-ml-systems/monitoring
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: Check metrics for important data slices
  - id: medprompt
    publisher: arXiv
    title: 'Nori et al.: Can Generalist Foundation Models Outcompete Special-Purpose Tuning? Case Study in Medicine'
    url: https://arxiv.org/pdf/2311.16452
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: "3.2 Sound Testing Methodology"
  - id: crumqs
    publisher: arXiv
    title: 'Liu et al.: Investigating Retrieval-Augmented Generation Systems on Unanswerable, Uncheatable, Realistic, Multi-hop Queries'
    url: https://arxiv.org/pdf/2510.11956
    accessed: "2026-12-24"
    license: arXiv perpetual non-exclusive license
  - id: prompt-butterfly
    publisher: arXiv
    title: 'Salinas & Morstatter: The Butterfly Effect of Altering Prompts: How Small Changes and Jailbreaks Affect Large Language Model Performance'
    url: https://arxiv.org/pdf/2401.03729
    accessed: "2026-12-24"
    license: CC BY 4.0
---

# Golden sets and retrieval metrics

## In plain words

An **evaluation harness** scores an AI system automatically on a versioned **golden dataset** of representative queries, tricky edge cases, and expected behaviors. [src:anthropic-evals] [src:databricks-datasets] [src:openai-pe] Running deterministic code assertions alongside retrieval metrics like **Recall@k** and **Mean Reciprocal Rank (MRR)** lets teams compare a prompt, model, or code change with the last version before shipping. [src:anthropic-evals] [src:elastic-rank-eval] [src:databricks-datasets]

Deterministic code assertions compare the output's JSON structure, tool names, and exact values with the expected ones, and a model judge is kept for what code cannot check. [src:phoenix-code] [src:promptfoo-checks] When a failure shows up in production, remove personal data from that input and add it with its expected outcome to the golden set, so the same failure is caught if it returns. [src:anthropic-evals] [src:openai-pe] [src:databricks-datasets] Start small, and let the suite grow as new problems come up. [src:anthropic-evals] [src:openai-pe]

Retrieval Recall@k and MRR measure whether expected chunks appear in the retrieved set and how high the first of them ranks, whereas generator citation checks measure whether generated claims cite and match the retrieved chunks. [src:elastic-rank-eval] [src:haystack-stats] [src:alce] Slice overall scores by segments (for example user intent, language, or document type) so failures in one category stay visible next to the average. [src:google-slices] [src:nist-ai-rmf]

## Picture

```quarry-visual
caption: Four layered evaluation dimensions covering schema validity, top-k retrieval recall, first-hit ranking, and factual grounding.
alt: Table listing evaluation metrics (Schema, Recall@5, MRR, Grounded) with what each metric checks (schema conformance, top-5 hits, first hit rank, cited claims) and what each measures (schema validation pass rate, share of all relevant documents found in the top 5, mean reciprocal rank, support rate).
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
      - '% of relevant'
    - - MRR
      - First hit rank
      - Mean 1/rank
    - - Grounded
      - Cited claims
      - Support rate
    focus: []
  alt: Table listing evaluation metrics (Schema, Recall@5, MRR, Grounded) with what each metric checks (schema conformance, top-5 hits, first hit rank, cited claims) and what each measures (schema validation pass rate, share of all relevant documents found in the top 5, mean reciprocal rank, support rate).
```

![Table listing evaluation metrics (Schema, Recall@5, MRR, Grounded) with what each metric checks (schema conformance, top-5 hits, first hit rank, cited claims) and what each measures (schema validation pass rate, share of all relevant documents found in the top 5, mean reciprocal rank, support rate).](./assets/diagrams/golden-evals-and-retrieval-metrics-picture-1.svg)

## Why it works

Eyeballing three manual chat transcripts (often called vibe-checking) can miss a regression, because an edit that helps one phrasing can break an older edge case. [src:openai-pe] [src:anthropic-evals] [src:prompt-butterfly] Deterministic code checks run without consuming LLM tokens, while retrieval metrics score the retriever on its own against labeled documents. [src:phoenix-code] [src:haystack-stats]

## The rule

Build a versioned golden set from real user traffic and failures. [src:databricks-datasets] [src:anthropic-evals] Run deterministic schema, tool, and retrieval checks (`Recall@k`, `MRR`) first. [src:anthropic-evals] [src:promptfoo-checks] [src:elastic-rank-eval] Report results for each slice as well as the average. [src:google-slices] [src:nist-ai-rmf]

## How to do it

1. Collect 20 to 50 real inputs spanning common queries, edge cases, multi-hop questions, and unanswerable abstention prompts. [src:anthropic-evals] [src:openai-pe] [src:crumqs]
2. Label each example with expected JSON keys, expected tool calls, relevant `doc_id` targets, or concise binary pass criteria. [src:databricks-schema] [src:promptfoo-checks] [src:anthropic-evals]
3. Run deterministic code assertions first (valid schema, the expected tool and its arguments, exact matches). [src:anthropic-evals] [src:promptfoo-checks] [src:phoenix-code]
4. Score the retriever on its own with Recall@k and MRR, using only the queries that have a relevant document. Score the unanswerable ones by whether the system abstains, because Recall@k is undefined when nothing is relevant. [src:haystack-stats] [src:elastic-rank-eval]
5. Run the whole suite after each prompt, model, or retrieval change, and compare each slice with the last version. [src:openai-pe] [src:google-slices]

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
  text: Three of four queries locate their expected document inside the top 3 (`Recall@3 = 0.75`), while reciprocal ranks `1`, `0.5`, `0`, and `1` average to `MRR = 0.625`.
```

## Trace

```quarry-trace
caption: Trace Recall@3 and reciprocal rank per golden query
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
  text: MRR looks only at the first relevant document, so what stands at ranks 2 and 3 changes nothing. [src:elastic-rank-eval] [src:haystack-stats]
- cells:
  - Q2
  - '`d5`'
  - "2"
  - '`0.5`'
  text: Recall@3 counts this query the same as Q1. Only the reciprocal rank shows the lower place.
- cells:
  - Q3
  - '`d8`'
  - Miss
  - '`0.0`'
  text: The document may sit at rank 4 or be missing from the index; a list of three cannot tell which.
- cells:
  - Q4
  - '`d4`'
  - "1"
  - '`1.0`'
  text: The four values add up to 2.5, so the MRR is `2.5 / 4 = 0.625`.
```

## The trap

Iterating prompts repeatedly against the exact same small eval set until it hits 100 percent risks test-set overfitting: prompts can fit the quirks of those examples and do worse on unseen user traffic. [src:medprompt] Hold out a fresh slice of recent production logs that prompt authors never inspect during tuning. [src:medprompt] [src:databricks-datasets]

## Quick checks

```quarry-quick
- id: ai-engineering/evaluation-and-adaptation/golden-evals-and-retrieval-metrics/qc-mrr-vs-recall
  q: Two retrievers both achieve `Recall@5 = 0.90` and produce identical ranks on every query in the eval set except one, which has a single relevant chunk that Retriever A places at rank 1 while Retriever B places it at rank 5. Which metric distinguishes them?
  a: Mean Reciprocal Rank (MRR). On that query Retriever A scores `1` (`1 / 1`) and Retriever B scores `0.2` (`1 / 5`). All other queries are tied, so A has the higher average.
  why: Recall@5 asks only whether the chunk is among the five, so rank 1 and rank 5 look the same to it.
  cite: elastic-rank-eval
- id: ai-engineering/evaluation-and-adaptation/golden-evals-and-retrieval-metrics/qc-slice-hiding
  q: Overall pass rate across 200 golden cases is 95 percent, yet all 10 failures occur on the 20 billing refund questions in the suite. Why is reporting only the aggregate 95 percent misleading?
  a: All 10 failures are billing refund questions, so that slice fails 10 of 20 cases (50 percent), which the average hides.
  why: The slice is a tenth of the suite, so even a complete failure there would lower the average by only 10 points.
  cite: google-slices
- id: ai-engineering/evaluation-and-adaptation/golden-evals-and-retrieval-metrics/qc-deterministic-first
  q: Why should you check JSON schema validity and expected tool names with Python assertions instead of an LLM judge?
  a: The assertions give the same verdict every time and use no LLM tokens.
  why: A judge can misread a field or change its verdict between runs. It is worth that risk only for criteria that code cannot check.
  cite: phoenix-code
```
