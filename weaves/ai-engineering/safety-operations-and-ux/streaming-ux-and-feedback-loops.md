---
id: "4451024b-52d6-5f60-8a28-7b2c4ff9f8e0"
slug: streaming-ux-and-feedback-loops
title: Streaming UX and feedback loops
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: ai-engineering/safety-operations-and-ux/streaming-ux-and-feedback-loops
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: openai-streaming
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Streaming API responses'
    url: https://developers.openai.com/api/docs/guides/streaming-responses
    accessed: "2026-12-24"
    license: All rights reserved
  - id: openai-latency
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Latency optimization'
    url: https://developers.openai.com/api/docs/guides/latency-optimization
    accessed: "2026-12-24"
    license: All rights reserved
    section: Make your users wait less
  - id: openai-production
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Production best practices'
    url: https://developers.openai.com/api/docs/guides/production-best-practices
    accessed: "2026-12-24"
    license: All rights reserved
    section: Streaming
  - id: ai-sdk-chatbot
    publisher: Vercel
    title: 'AI SDK documentation: Chatbot'
    url: https://ai-sdk.dev/docs/ai-sdk-ui/chatbot
    accessed: "2026-12-24"
    license: All rights reserved
    section: Cancellation and regeneration
  - id: ai-sdk-structured
    publisher: Vercel
    title: 'AI SDK documentation: Generating Structured Data'
    url: https://ai-sdk.dev/docs/ai-sdk-core/generating-structured-data
    accessed: "2026-12-24"
    license: All rights reserved
    section: Output Types
  - id: azure-content-streaming
    publisher: Microsoft
    title: 'Microsoft Foundry: Content streaming'
    url: https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/content-streaming
    accessed: "2026-12-24"
    license: All rights reserved
  - id: pair-trust
    publisher: Google PAIR
    title: 'People + AI Guidebook: Explainability + Trust'
    url: https://pair.withgoogle.com/chapter/explainability-trust/
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: pair-feedback
    publisher: Google PAIR
    title: 'People + AI Guidebook: Feedback + Control'
    url: https://pair.withgoogle.com/chapter/feedback-controls/
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: hax-scope
    publisher: Microsoft
    title: 'HAX Toolkit, Guidelines for Human-AI Interaction: Guideline 10: Scope services when in doubt'
    url: https://www.microsoft.com/en-us/haxtoolkit/guideline/scope-services-when-in-doubt/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: aws-graceful-degradation
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework, Reliability Pillar: REL05-BP01 Implement graceful degradation to transform applicable hard dependencies into soft dependencies'
    url: https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_mitigate_interaction_failure_graceful_degradation.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: openai-web-search
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Web search'
    url: https://developers.openai.com/api/docs/guides/tools-web-search
    accessed: "2026-12-24"
    license: All rights reserved
    section: Output and citations
  - id: langfuse-signals
    publisher: Langfuse
    title: 'Langfuse Academy: Capturing user signals'
    url: https://langfuse.com/academy/monitoring/capturing-signals
    accessed: "2026-12-24"
    license: All rights reserved
  - id: langfuse-eval-datasets
    publisher: Langfuse
    title: Turn user feedback on AI responses into evaluation datasets
    url: https://langfuse.com/resources/engineering/user-feedback-to-evaluation-datasets
    accessed: "2026-12-24"
    license: All rights reserved
  - id: langfuse-masking
    publisher: Langfuse
    title: 'Langfuse documentation: Masking sensitive LLM data'
    url: https://langfuse.com/docs/observability/features/masking
    accessed: "2026-12-24"
    license: All rights reserved
  - id: edits-paper
    publisher: arXiv
    title: 'Gao et al.: Aligning LLM Agents by Learning Latent Preference from User Edits'
    url: https://arxiv.org/pdf/2404.15269
    accessed: "2026-12-24"
    license: arXiv perpetual non-exclusive license
---

# Streaming UX and feedback loops

## In plain words

**AI product UX** designs around probabilistic outputs and multi-second generation times by **streaming text** as it is generated, surfacing progress states and citations clearly, providing **graceful fallbacks**, and logging **explicit and implicit user feedback** to feed ongoing evaluation and iteration. [src:openai-latency] [src:pair-trust] [src:pair-feedback]

Streaming over Server-Sent Events sends the text in pieces while the model is generating, instead of holding it until the reply is complete. The model does about the same work either way. An event can carry several tokens or no text, and buffering on the way can delay it. [src:openai-streaming] [src:openai-production]

A thumbs-up or thumbs-down exists only when a user clicks it. Implicit signals, such as edits, copies, retries, and abandoned turns, also cover the turns without a rating and point to cases worth reviewing for the golden eval set. [src:langfuse-signals] [src:langfuse-eval-datasets] Acceptance rate and edit distance can show whether a change helped, provided that both versions get similar requests, as in an A/B test. [src:langfuse-signals] [src:edits-paper]

## Picture

```quarry-visual
caption: In this illustration, streamed time to first token stays at 350 ms across the four output lengths while buffered wait grows with output length; perceived wait and time to finish can still vary.
alt: 'Illustrative line chart comparing example wait-to-first-text times in milliseconds across output lengths 100, 200, 300, and 400 tokens: Buffered rises linearly from 1200 to 2400, 3600, and 4800 ms, while Streamed time to first token stays at 350 ms.'
drawing:
  kind: vega_lite
  params:
    spec:
      title: 'Wait to first text: buffered vs streamed'
      data:
        values:
        - tokens: 100
          ms: 1200
          mode: Buffered
        - tokens: 200
          ms: 2400
          mode: Buffered
        - tokens: 300
          ms: 3600
          mode: Buffered
        - tokens: 400
          ms: 4800
          mode: Buffered
        - tokens: 100
          ms: 350
          mode: Streamed
        - tokens: 200
          ms: 350
          mode: Streamed
        - tokens: 300
          ms: 350
          mode: Streamed
        - tokens: 400
          ms: 350
          mode: Streamed
      mark: line
      encoding:
        x:
          field: tokens
          type: quantitative
          title: Output tokens
        "y":
          field: ms
          type: quantitative
          title: Wait to first text (ms)
        color:
          field: mode
          type: nominal
  alt: 'Illustrative line chart comparing example wait-to-first-text times in milliseconds across output lengths 100, 200, 300, and 400 tokens: Buffered rises linearly from 1200 to 2400, 3600, and 4800 ms, while Streamed time to first token stays at 350 ms.'
```

![Illustrative line chart comparing example wait-to-first-text times in milliseconds across output lengths 100, 200, 300, and 400 tokens: Buffered rises linearly from 1200 to 2400, 3600, and 4800 ms, while Streamed time to first token stays at 350 ms.](./assets/diagrams/streaming-ux-and-feedback-loops-picture-1.svg)

## Why it works

A person who sees the first lines early can start reading, or stop a wrong answer before it is finished. A blank screen gives no sign that anything works, so people may leave or send the request again. [src:openai-latency]

## The rule

Stream interactive text with tool progress and a cancel control. [src:openai-latency] [src:ai-sdk-chatbot] Design a fallback for timeouts and low-confidence answers. [src:aws-graceful-degradation] [src:hax-scope] Log ratings and accept, edit, and retry events under one `trace_id`. [src:langfuse-signals] [src:langfuse-eval-datasets]

## How to do it

1. Stream text over Server-Sent Events (SSE) and show a short status message ("Searching 4 docs") while retrieval or a tool call runs. [src:openai-streaming] [src:openai-latency]
2. Provide a visible Cancel button, drafts that a person can edit before sending, and a fallback screen (such as showing retrieved source links directly when generation times out). [src:ai-sdk-chatbot] [src:aws-graceful-degradation]
3. Show confidence cues and clickable source citations beside factual claims so users can inspect the underlying source snippets directly. [src:pair-trust] [src:openai-web-search]
4. Record the user's actions (such as `copied`, `edited`, `retried`) and one final outcome for each turn, linked by `trace_id` alongside optional one-click feedback tags. [src:langfuse-signals] [src:langfuse-eval-datasets]
5. Sample high-edit and retried traces weekly, scrub PII, and promote recurring failure patterns into your golden eval suite. [src:langfuse-signals] [src:langfuse-eval-datasets] [src:langfuse-masking]

## Worked example

```quarry-example
- id: ai-engineering/safety-operations-and-ux/streaming-ux-and-feedback-loops/feedback-signal-summary
  title: Summarize one outcome per turn to spot eval candidates
  code: |-
    # one final outcome for each turn
    events = [
        {"trace": "t1", "action": "accepted"},
        {"trace": "t2", "action": "edited"},
        {"trace": "t3", "action": "accepted"},
        {"trace": "t4", "action": "retried"},
        {"trace": "t5", "action": "accepted"},
    ]

    total = len(events)
    accepted = sum(1 for e in events if e["action"] == "accepted")
    review_ids = [e["trace"] for e in events if e["action"] in {"edited", "retried"}]

    print(f"Accept rate: {round(100 * accepted / total)}%")
    print("Queue for eval review:", review_ids)
  stdin: ""
  output: |
    Accept rate: 60%
    Queue for eval review: ['t2', 't4']
  text: 'Three of the five turns ended as `accepted` (60 percent), and the script queues the edited and the retried trace (`t2`, `t4`) for review. With several events for one turn, the same division would not give a rate per turn. An edit is a reason to look, not proof of a fault: the user may only have changed a name.'
```

## Trace

```quarry-trace
caption: Interpret implicit and explicit user signals
columns:
- User signal
- Type
- Likely meaning
- Flywheel action
rows:
- cells:
  - Copy / insert unchanged
  - Implicit positive
  - Draft met user need
  - Track acceptance baseline
  text: The signal is weak for a single case, because people also copy a bad answer to show it to someone. The rate over many turns says more. [src:langfuse-signals]
- cells:
  - Heavy edit before send
  - Implicit corrective
  - Format, tone, or detail gap
  - Diff original vs edited for evals
  text: The edited text shows what the user wanted instead. Review it before you use it as an ideal output. [src:langfuse-eval-datasets]
- cells:
  - Immediate regenerate
  - Implicit negative
  - Wrong or unhelpful answer
  - Inspect retrieval and prompt trace
  text: One regenerate may mean only that the user wanted a second version. A rise in the rate after a release is the stronger sign. [src:langfuse-signals]
- cells:
  - Thumbs-down + reason
  - Explicit negative
  - A defect, with the user's reason
  - Promote redacted case to golden set
  text: The signal is missing on every turn that nobody rated, but the reason says what to look for. [src:langfuse-signals]
```

## The trap

Streaming raw JSON straight into a UI component, or streaming text that has not cleared a strict safety check, can show a broken widget or disallowed text before it is taken back. [src:ai-sdk-structured] [src:azure-content-streaming] Stream plain prose, and hold strict JSON until it is complete and valid. Hold text until it has passed whenever a strict check applies: a check that looks at one chunk at a time can miss a phrase that is split over two. [src:openai-latency]

## Quick checks

```quarry-quick
- id: ai-engineering/safety-operations-and-ux/streaming-ux-and-feedback-loops/qc-streaming-benefit
  q: Does streaming over Server-Sent Events reduce total GPU computation time, or does it change when the client displays the first text?
  a: It changes when the client can show the first text. The prefill and decode work stays roughly the same.
  why: The model has to generate the same tokens in both modes. Sending them earlier saves the user's waiting time, not GPU time.
  cite: openai-production
- id: ai-engineering/safety-operations-and-ux/streaming-ux-and-feedback-loops/qc-implicit-vs-explicit
  q: Why should an AI product log implicit signals like edits, copies, and retries in addition to thumbs-up/down buttons?
  a: They cover the turns in which nobody clicks a rating, and edited or retried answers point to cases worth reviewing.
  why: An edited draft also shows what the user wanted instead, which a thumbs-down does not.
  cite: langfuse-signals
- id: ai-engineering/safety-operations-and-ux/streaming-ux-and-feedback-loops/qc-graceful-fallback
  q: A RAG assistant's LLM provider times out during a traffic spike, yet hybrid search already returned 3 relevant help articles. What is a strong graceful fallback UX?
  a: Display the 3 retrieved source links directly instead of an empty error screen.
  why: The search has already succeeded, and the user can often solve the problem from the articles while generation is unavailable.
  cite: aws-graceful-degradation
```
