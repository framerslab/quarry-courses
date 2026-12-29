---
id: bc46b143-8755-5a76-b4a2-1a60e4d22a7d
slug: overview
title: Safety, operations, and AI UX
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: ai-engineering/safety-operations-and-ux
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - prompt-injection-and-owasp-risks
  - guardrails-and-nist-ai-rmf
  - latency-caching-and-model-routing
  - streaming-ux-and-feedback-loops
---

# Safety, operations, and AI UX

## The story

Harden AI applications for real traffic: defend against direct and indirect prompt injection under OWASP LLM risks, layer guardrails using the NIST AI RMF lifecycle, optimize TTFT, caching, routing, and traces, and build streaming interfaces with feedback flywheels.

## Vocabulary

```quarry-vocab
- id: indirect-prompt-injection
  term: indirect prompt injection
  plain: An attack where malicious instructions hidden inside external data (such as a web page, email, or retrieved PDF) steer the model when that data enters its context.
- id: excessive-agency
  term: excessive agency
  plain: An OWASP LLM vulnerability arising when a model is granted overly broad tools, write permissions, or autonomous actions without least-privilege bounds or approvals.
- id: nist-ai-rmf
  term: NIST AI RMF
  plain: The National Institute of Standards and Technology AI Risk Management Framework organizing trustworthy AI practices into Govern, Map, Measure, and Manage functions.
- id: ttft
  term: time to first token (TTFT)
  plain: The time from sending a request until the client receives the first generated token. Network, queueing, and prompt prefill make up most of it.
- id: prompt-caching
  term: prompt caching
  plain: Reusing saved attention key-value (KV) states for an identical start of the prompt, so the server does not compute them again.
- id: data-flywheel
  term: feedback flywheel
  plain: A recurring loop that captures explicit ratings and implicit user signals (edits, copies, retries) to expand golden evals and inform prompt, retrieval, or model updates.
```
