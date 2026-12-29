---
id: "8946671a-58e6-55b7-bada-b1b3d38f5537"
slug: latency-caching-and-model-routing
title: Latency, caching, and routing
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: ai-engineering/safety-operations-and-ux/latency-caching-and-model-routing
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: nim-metrics
    publisher: NVIDIA
    title: 'NVIDIA NIM Benchmarking documentation: Metrics'
    url: https://docs.nvidia.com/nim/benchmarking/llm/latest/metrics.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: databricks-inference
    publisher: Databricks
    title: 'Databricks Blog: LLM Inference Performance Engineering: Best Practices'
    url: https://www.databricks.com/blog/llm-inference-performance-engineering-best-practices
    accessed: "2026-12-24"
    license: All rights reserved
  - id: nvidia-inference
    publisher: NVIDIA
    title: 'NVIDIA Technical Blog: Mastering LLM Techniques: Inference Optimization'
    url: https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: openai-prompt-caching
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Prompt caching'
    url: https://developers.openai.com/api/docs/guides/prompt-caching
    accessed: "2026-12-24"
    license: All rights reserved
  - id: openai-latency
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Latency optimization'
    url: https://developers.openai.com/api/docs/guides/latency-optimization
    accessed: "2026-12-24"
    license: All rights reserved
  - id: token-prices
    publisher: arXiv
    title: 'Yadavalli: Dynamic Template Selection for Output Token Generation Optimization: MLP-Based and Transformer Approaches'
    url: https://arxiv.org/pdf/2511.20683
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: routing-survey
    publisher: arXiv
    title: 'Moslem & Kelleher: Dynamic Model Routing and Cascading for Efficient LLM Inference: A Survey'
    url: https://arxiv.org/pdf/2603.04445
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: openai-agents-guide
    publisher: OpenAI
    title: A practical guide to building agents
    url: https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: Selecting your models
  - id: hf-quantization
    publisher: Hugging Face
    title: 'Transformers documentation: Quantization concepts'
    url: https://huggingface.co/docs/transformers/main/en/quantization/concept_guide
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: otel-inference
    publisher: OpenTelemetry
    title: 'GenAI semantic conventions: span gen_ai.client.inference'
    url: https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/registry/spans/gen_ai.client.inference.md
    accessed: "2026-12-24"
    license: Apache-2.0
    section: Attributes
  - id: langfuse-tracing
    publisher: Langfuse
    title: 'Langfuse documentation: LLM Observability & Application Tracing'
    url: https://langfuse.com/docs/observability/overview
    accessed: "2026-12-24"
    license: All rights reserved
  - id: langfuse-cost
    publisher: Langfuse
    title: 'Langfuse documentation: Model Usage & Cost Tracking'
    url: https://langfuse.com/docs/observability/features/token-and-cost-tracking
    accessed: "2026-12-24"
    license: All rights reserved
---

# Latency, caching, and routing

## In plain words

Serving foundation models balances two distinct latency phases (first, **time to first token (TTFT)** driven by network round-trip, queueing, and prompt prefill; second, **decode throughput** in tokens per second driven by memory bandwidth) against per-token API spend. [src:nim-metrics] [src:databricks-inference] [src:openai-prompt-caching] Four techniques target different parts of that profile: **prompt caching** reuses KV states for identical static prefixes, [src:openai-prompt-caching] **model routing cascades** assign routine and complex requests to different model tiers, [src:routing-survey] **quantization** stores self-hosted weights in lower-bit integers, [src:hf-quantization] and structured **trace observability** records per-span latency, token counts, cache hits, and spend. [src:langfuse-tracing] [src:langfuse-cost]

Prefill time grows with the uncached input, and once the first token is there, the rest take `(output tokens - 1) / tokens per second`. [src:nim-metrics] [src:nvidia-inference] [src:databricks-inference] When the system prompt and the tool definitions stand unchanged at the start of every request, that prefix can be reused from the cache, provided it is long enough and the entry has not expired. Reuse ends at the first token that differs. [src:openai-prompt-caching] [src:openai-latency] In one comparison of major providers, output tokens cost 4 to 8 times as much as input tokens. They also set the decode time, so ask for short formats and put a `max_tokens` cap on the reply. [src:token-prices] [src:databricks-inference] [src:openai-latency]

**Model routing** sends routine queries (classification, extraction, FAQ lookup) to a smaller model and harder ones to a larger model. [src:routing-survey] [src:openai-agents-guide] [src:openai-latency] For self-hosted models, **quantization**, in the form shown here, stores weights in 8-bit or 4-bit integers instead of 16-bit floats, moving fewer weight bytes per generated token during memory-bandwidth-bound decode. Measure the effect on latency and quality on your own hardware and evals. [src:hf-quantization] [src:databricks-inference]

## Picture

```quarry-visual
caption: Illustrative cost per 1,000 queries across all-large, prefix-cached, and routed serving setups under sample pricing.
alt: 'Illustrative bar chart comparing example cost in cents per 1,000 queries across three serving setups: All-large at 450 cents, Cached at 210 cents, and Routed at 95 cents.'
drawing:
  kind: vega_lite
  params:
    spec:
      title: Cost per 1,000 queries (cents)
      data:
        values:
        - setup: All-large
          cents: 450
        - setup: Cached
          cents: 210
        - setup: Routed
          cents: 95
      mark: bar
      encoding:
        x:
          field: setup
          type: nominal
          title: Serving setup
        "y":
          field: cents
          type: quantitative
          title: Cents
  alt: 'Illustrative bar chart comparing example cost in cents per 1,000 queries across three serving setups: All-large at 450 cents, Cached at 210 cents, and Routed at 95 cents.'
```

![Illustrative bar chart comparing example cost in cents per 1,000 queries across three serving setups: All-large at 450 cents, Cached at 210 cents, and Routed at 95 cents.](./assets/diagrams/latency-caching-and-model-routing-picture-1.svg)

## Why it works

Sending every simple intent-classification call to a large reasoning model pays its token rates and its delay even where a smaller model passes the evals. [src:openai-agents-guide] [src:routing-survey] [src:openai-latency] Without a trace for each step, a team sees that p95 latency or spend went up but not which step caused it. [src:langfuse-tracing] [src:langfuse-cost] [src:openai-latency]

## The rule

Keep the static start of the prompt unchanged, and limit output length. [src:openai-prompt-caching] [src:openai-latency] Route routine traffic to a small model that passes your evals, and escalate the rest. [src:openai-agents-guide] [src:routing-survey] Log latency, tokens, cache hits, and cost for each step. [src:langfuse-tracing] [src:langfuse-cost] [src:otel-inference]

## How to do it

1. Measure TTFT, inter-token latency (time per output token), and p95 total duration separately for every endpoint. [src:nim-metrics] [src:openai-latency]
2. Move dynamic timestamps, request IDs, and user text to the end of the prompt so the static leading prefix stays byte-identical and eligible for prompt caching. [src:openai-prompt-caching]
3. Benchmark a small model against your large model on your golden eval set to measure which query slices meet your accuracy threshold on the small tier. [src:openai-agents-guide] [src:openai-latency]
4. Add an escalation cascade: if the small model's answer fails a quality check or comes with low confidence, automatically retry on the large model. [src:routing-survey]
5. Emit structured trace records (`trace_id`, `prompt_version`, `model`, `in_tokens`, `cached_tokens`, `out_tokens`, `ttft_ms`, `cost_usd`) for every call. [src:otel-inference] [src:langfuse-cost]

## Worked example

```quarry-example
- id: ai-engineering/safety-operations-and-ux/latency-caching-and-model-routing/two-tier-routing-savings
  title: Compare modeled totals for an 80/20 small-to-large model router
  code: |-
    def call_cost(in_tok: int, out_tok: int, in_per_m: float, out_per_m: float) -> float:
        return (in_tok * in_per_m + out_tok * out_per_m) / 1_000_000

    in_tok, out_tok, reqs = 2000, 300, 1000
    small = call_cost(in_tok, out_tok, 0.25, 1.00)
    large = call_cost(in_tok, out_tok, 3.00, 15.00)

    all_large = reqs * large
    routed = int(reqs * 0.8) * small + int(reqs * 0.2) * large
    savings_pct = round(100 * (all_large - routed) / all_large, 1)

    print(f"All-large: ${all_large:.2f}")
    print(f"Routed 80/20: ${routed:.2f} (saves {savings_pct}%)")
  stdin: ""
  output: |
    All-large: $10.50
    Routed 80/20: $2.74 (saves 73.9%)
  text: The sample uses 1,000 requests of 2,000 input and 300 output tokens, at $0.25/$1.00 for the small tier and $3.00/$15.00 for the large one per million tokens. Here a router picks one model for each request. If instead every request tried the small model first, the 200 that move on would pay for both, and the total would be $2.90.
```

## Trace

```quarry-trace
caption: Diagnostic trace metrics for spotting production bottlenecks
columns:
- Symptom
- Key trace metric
- Likely cause
- First fix
rows:
- cells:
  - Long wait before text starts
  - High `ttft_ms`
  - Oversized prompt, queueing, or cache miss
  - Trim context; fix static prefix
  text: A long uncached prompt lengthens prefill and delays the first token; time spent in the queue and on the network counts toward the same wait. [src:nim-metrics] [src:openai-latency]
- cells:
  - Long stream duration
  - High `out_tokens` or high time per output token
  - Verbose replies or low decode tokens/sec
  - Inspect tokens/sec; tighten format and `max_tokens`
  text: 'The two causes need different fixes: a shorter format cuts the token count, and it does nothing for a low token rate. [src:databricks-inference] [src:openai-latency] [src:nim-metrics]'
- cells:
  - Sudden spend spike
  - Zero `cached_tokens`
  - Possibly a changed prefix, such as a new timestamp at its start
  - Compare billed and cached tokens with the baseline; inspect the start of the prompt
  text: Zero `cached_tokens` says that nothing came from the cache, not why. More traffic or longer replies can also raise the bill. [src:openai-prompt-caching]
```

## The trap

Placing a per-request timestamp like `Current time: 2026-12-09T19:45:02Z` near the start of the system prompt ends prompt cache reuse at that point, for everything after it. Put the timestamp in the trailing user message instead, or use only the date if that is enough. [src:openai-prompt-caching]

## Quick checks

```quarry-quick
- id: ai-engineering/safety-operations-and-ux/latency-caching-and-model-routing/qc-cache-buster
  q: 'Adding `Request ID: <uuid>` at the very top of your system prompt causes cached input tokens to drop to zero. Why?'
  a: A cached prefix is reused only up to the first token that differs, and the UUID is different in every request from the first line on.
  why: The rules after the ID have not changed, but they are processed again. With the ID at the end, the unchanged part comes first and can be reused if it is long enough.
  cite: openai-prompt-caching
- id: ai-engineering/safety-operations-and-ux/latency-caching-and-model-routing/qc-ttft-vs-tps
  q: A streaming endpoint emits the first token in 300 ms, yet takes 12 seconds to finish a 600-token essay. Is the bottleneck TTFT or decode duration?
  a: 'Decode duration: the 599 tokens after the first one.'
  why: TTFT is only 0.3 seconds; generating the remaining 599 tokens across the remaining 11.7 seconds (~51 tokens/sec) accounts for nearly the entire 12-second response.
  cite: databricks-inference
- id: ai-engineering/safety-operations-and-ux/latency-caching-and-model-routing/qc-quantization-intuition
  q: How does 4-bit weight quantization affect memory-bandwidth-bound autoregressive token generation on a GPU?
  a: Decode is often memory-bandwidth bound, and storing weights in 4 bits instead of 16-bit floats cuts the weight bytes transferred per generated token by roughly fourfold.
  why: Fewer bytes also free GPU memory. The speedup is usually less than fourfold and depends on hardware, kernels, and batch size, so measure it.
  cite: hf-quantization
```
