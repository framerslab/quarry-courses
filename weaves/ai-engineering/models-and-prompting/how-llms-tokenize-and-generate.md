---
id: c248aa8b-eac9-56c3-af34-d055d7213cbc
slug: how-llms-tokenize-and-generate
title: Tokenization, context, and sampling
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: ai-engineering/models-and-prompting/how-llms-tokenize-and-generate
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: jurafsky-slp3
    publisher: Stanford University
    title: 'Dan Jurafsky & James H. Martin: Speech and Language Processing (3rd ed. draft), chapter 7: Transformers and Pretraining'
    url: https://web.stanford.edu/~jurafsky/slp3/7.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: Decoding
  - id: slp3-tokens
    publisher: Stanford University
    title: 'Dan Jurafsky & James H. Martin: Speech and Language Processing (3rd ed. draft), chapter 2: Words and Tokens'
    url: https://web.stanford.edu/~jurafsky/slp3/2.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: 'Subword Tokenization: Byte-Pair Encoding'
  - id: openai-advanced
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Advanced usage'
    url: https://developers.openai.com/api/docs/guides/advanced-usage
    accessed: "2026-12-24"
    license: All rights reserved
  - id: openai-api
    publisher: OpenAI
    title: 'OpenAI API Reference: Create a model response'
    url: https://developers.openai.com/api/reference/resources/responses/methods/create
    accessed: "2026-12-24"
    license: All rights reserved
  - id: openai-logprobs
    publisher: OpenAI
    title: 'OpenAI Cookbook: Using logprobs'
    url: https://developers.openai.com/cookbook/examples/using_logprobs
    accessed: "2026-12-24"
    license: All rights reserved
  - id: openai-help
    publisher: OpenAI
    title: 'OpenAI Help Center: Best practices for prompt engineering with the OpenAI API'
    url: https://help.openai.com/en/articles/6654000-best-practices-for-prompt-engineering-with-the-openai-api
    accessed: "2026-12-24"
    license: All rights reserved
  - id: microsoft-pe
    publisher: Microsoft
    title: 'Microsoft Foundry: Prompt engineering techniques'
    url: https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/prompt-engineering
    accessed: "2026-12-24"
    license: All rights reserved
  - id: mistral-temperature
    publisher: Mistral AI
    title: 'Mistral documentation: Temperature'
    url: https://docs.mistral.ai/resources/cookbooks/concept-deep-dive-sampling-temperature
    accessed: "2026-12-24"
    license: All rights reserved
  - id: nova-tools
    publisher: Amazon Web Services
    title: 'Amazon Nova User Guide: Tool calling systems'
    url: https://docs.aws.amazon.com/nova/latest/userguide/prompting-tools-function.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: vllm-faq
    publisher: vLLM
    title: 'vLLM documentation: Frequently Asked Questions'
    url: https://docs.vllm.ai/en/latest/usage/faq/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: anthropic-tokens
    publisher: Anthropic
    title: 'Claude Platform Docs: Token counting'
    url: https://platform.claude.com/docs/en/build-with-claude/token-counting
    accessed: "2026-12-24"
    license: All rights reserved
  - id: strawberry
    publisher: arXiv
    title: 'Cosma et al.: The Strawberry Problem: Emergence of Character-level Understanding in Tokenized Language Models'
    url: https://arxiv.org/pdf/2505.14172
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: fsdl-prompt
    publisher: Full Stack Deep Learning
    title: 'LLM Bootcamp: Learn to Spell: Prompt Engineering'
    url: https://fullstackdeeplearning.com/llm-bootcamp/spring-2023/prompt-engineering/
    accessed: "2026-12-24"
    license: All rights reserved
    section: Character-level operations are hard
  - id: cs231n
    publisher: Stanford University
    title: 'CS231n Deep Learning for Computer Vision: Linear classification: Support Vector Machine, Softmax'
    url: https://cs231n.github.io/linear-classify/
    accessed: "2026-12-24"
    license: All rights reserved
    section: 'Practical issues: Numeric stability'
  - id: otel-inference
    publisher: OpenTelemetry
    title: 'GenAI semantic conventions: span gen_ai.client.inference'
    url: https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/registry/spans/gen_ai.client.inference.md
    accessed: "2026-12-24"
    license: Apache-2.0
    section: Attributes
---

# Tokenization, context, and sampling

## In plain words

An **autoregressive language model** generates text one subword **token** at a time by predicting a probability distribution over its vocabulary from all prior tokens in its **context window**. [src:jurafsky-slp3] How text maps to tokens and how the next token is picked affect latency, billing, truncation, and how repeatable the output is. [src:openai-advanced]

Before attention runs, a tokenizer using **Byte-Pair Encoding (BPE)** turns raw strings into integer token IDs. [src:slp3-tokens] [src:jurafsky-slp3] Byte-level BPE starts from a base vocabulary of all 256 possible byte values, so the UTF-8 bytes of any text can be written as merged or single-byte tokens, with no unknown words. [src:slp3-tokens] Common English words often occupy one token, whereas words of other languages, long numbers, and runs of white space tend to split into several tokens. [src:slp3-tokens] [src:microsoft-pe]

At each decoding step the transformer outputs raw scores called **logits** across the vocabulary and turns them into probabilities via softmax. Dividing logits by a positive **temperature** `T` reshapes that curve: below 1 it moves probability toward the top tokens, and above 1 it spreads probability across alternatives. The setting `T = 0` is a case of its own: there is no division, and the decoder picks a highest-scoring token (greedy decoding). [src:jurafsky-slp3] [src:mistral-temperature] **Top-p (nucleus) sampling** trims the low-probability tail. **Logprobs** show how much probability the model gave to each token, such as a classification label. [src:jurafsky-slp3] [src:openai-logprobs] Where the server accepts a random seed, passing one makes sampled output more stable from run to run, though batching and limited numeric precision can still shift the logits and change which token is sampled. [src:vllm-faq]

## Picture

```quarry-visual
caption: Raising temperature flattens next-token probability across candidate cities for the same fixed logits. [src:jurafsky-slp3]
alt: Illustrative grouped bar chart comparing softmax next-token probabilities computed from fixed logits for four candidate tokens (Paris, Lyon, Nice, Rome) at T=0.2 versus T=1.2. At T=0.2, Paris takes 88 percent while Lyon, Nice, and Rome take 7, 3, and 2 percent. At T=1.2, taking the sixth root of each probability and renormalizing spreads mass to 36.3, 23.8, 20.7, and 19.3 percent.
drawing:
  kind: vega_lite
  params:
    spec:
      title: Temperature reshapes token odds
      data:
        values:
        - token: Paris
          prob: 88
          temp: T=0.2
        - token: Lyon
          prob: 7
          temp: T=0.2
        - token: Nice
          prob: 3
          temp: T=0.2
        - token: Rome
          prob: 2
          temp: T=0.2
        - token: Paris
          prob: 36.3
          temp: T=1.2
        - token: Lyon
          prob: 23.8
          temp: T=1.2
        - token: Nice
          prob: 20.7
          temp: T=1.2
        - token: Rome
          prob: 19.3
          temp: T=1.2
      mark: bar
      encoding:
        x:
          field: token
          type: nominal
          sort: null
          title: Candidate token
        "y":
          field: prob
          type: quantitative
          title: Probability (%)
        color:
          field: temp
          type: nominal
        xOffset:
          field: temp
          type: nominal
  alt: Illustrative grouped bar chart comparing softmax next-token probabilities computed from fixed logits for four candidate tokens (Paris, Lyon, Nice, Rome) at T=0.2 versus T=1.2. At T=0.2, Paris takes 88 percent while Lyon, Nice, and Rome take 7, 3, and 2 percent. At T=1.2, taking the sixth root of each probability and renormalizing spreads mass to 36.3, 23.8, 20.7, and 19.3 percent.
```

![Illustrative grouped bar chart comparing softmax next-token probabilities computed from fixed logits for four candidate tokens (Paris, Lyon, Nice, Rome) at T=0.2 versus T=1.2. At T=0.2, Paris takes 88 percent while Lyon, Nice, and Rome take 7, 3, and 2 percent. At T=1.2, taking the sixth root of each probability and renormalizing spreads mass to 36.3, 23.8, 20.7, and 19.3 percent.](./assets/diagrams/how-llms-tokenize-and-generate-picture-1.svg)

## Why it works

A hosted model is usually billed for both input tokens and generated tokens. In OpenAI's API, a request too long for the context window fails with an error or, where truncation is on, loses the earliest items of the conversation. [src:openai-advanced] [src:openai-api] Working on subword tokens rather than characters also helps explain why models often fail at counting the letters in a word, a job better given to code. [src:strawberry] [src:fsdl-prompt]

## The rule

Budget `input_tokens + max_output_tokens <= context_window`, counted with the model's real tokenizer. [src:openai-advanced] [src:anthropic-tokens] Where the model accepts a temperature, set it low (`0` to `0.2`) for factual extraction and classification. [src:openai-help] [src:mistral-temperature] [src:microsoft-pe] Adjust temperature or top-p, not both at once. [src:microsoft-pe]

## How to do it

1. Count tokens for system instructions, retrieved context, and user input with the target model's tokenizer rather than guessing by word count. [src:openai-advanced] [src:anthropic-tokens]
2. Set an explicit `max_output_tokens` ceiling inside the remaining context window to cap generated token length per call. [src:openai-api] [src:openai-advanced]
3. Where the model accepts a temperature, set it near `0` for extraction, classification, and tool calls, [src:openai-help] [src:mistral-temperature] [src:nova-tools] and raise it (for example to `0.7`) when diverse drafts are wanted. [src:microsoft-pe]
4. Record model version, temperature, top-p, and seed in request logs so a later run can use the same settings when you investigate a regression. [src:otel-inference] [src:openai-advanced]
5. Before a label's logprob decides when to use a fallback, compare logprobs with actual correctness on labeled examples and choose the threshold there. A high logprob can belong to a wrong label. [src:openai-logprobs]

## Worked example

```quarry-example
- id: ai-engineering/models-and-prompting/how-llms-tokenize-and-generate/token-budget-and-temperature
  title: Check a context budget and compare temperature softmax
  code: |-
    import math

    context_limit = 8192
    prompt_tokens = 450 + 2400 + 342
    max_output = 1024
    headroom = context_limit - prompt_tokens - max_output
    print("Prompt:", prompt_tokens, "Headroom:", headroom)

    logits = [4.0, 2.5, 1.5, 1.0]
    for temp in (0.5, 1.5):
        scaled = [z / temp for z in logits]
        top = max(scaled)
        exps = [math.exp(s - top) for s in scaled]
        probs = [round(e / sum(exps), 2) for e in exps]
        print(f"T={temp}:", probs)
  stdin: ""
  output: |
    Prompt: 3192 Headroom: 3976
    T=0.5: [0.94, 0.05, 0.01, 0.0]
    T=1.5: [0.59, 0.22, 0.11, 0.08]
  text: Subtracting max(scaled) before exp keeps the exponentials from overflowing. [src:cs231n] Lowering temperature to 0.5 concentrates 94 percent of probability onto the highest logit, whereas raising it to 1.5 lifts the trailing three tokens to 41 percent combined.
```

## Trace

```quarry-trace
caption: Trace how decoding parameters alter selection on the same logits
columns:
- Setting
- Top token share
- Tail behavior
- Best fit
rows:
- cells:
  - '`T = 0` (greedy)'
  - "100%: a highest-scoring token is picked"
  - Never picked
  - Extraction and JSON fields
  text: With no sampling, the same logits give the same token as long as ties are broken the same way. [src:jurafsky-slp3]
- cells:
  - '`T = 0.2`, `top_p = 1`'
  - Larger than at `T = 1` when logits differ
  - Smaller than at `T = 1`, and can still be picked
  - Grounded Q&A and summaries
  text: 'The size of the effect depends on the gap between logits: two tokens with nearly equal logits keep nearly equal probabilities even at 0.2. [src:jurafsky-slp3]'
- cells:
  - '`T = 1.0`, `top_p = 0.9`'
  - Depends on the logits
  - Dropped after the smallest top set that reaches 90%
  - Brainstorming and variants
  text: A peaked distribution keeps few candidates and a flat one keeps many, so the number can change from step to step. [src:jurafsky-slp3]
```

## The trap

Estimating context usage with a fixed rule like "one word equals one token" fails on long numbers, runs of white space, and languages other than English: in one textbook example, 16 Spanish words took 33 tokens. [src:slp3-tokens] [src:microsoft-pe] Count tokens with the target model's tokenizer before truncating or packing context. [src:anthropic-tokens]

## Quick checks

```quarry-quick
- id: ai-engineering/models-and-prompting/how-llms-tokenize-and-generate/qc-budget-overflow
  q: A model has a 16,384-token context window. Your prompt uses 14,500 tokens and `max_output_tokens` is set to 2,048. By how many tokens does the requested total exceed the window, and how many output tokens fit if the full prompt is kept?
  a: The requested total is 16,548 tokens, exceeding the 16,384-token window by 164 tokens; retaining the full prompt leaves room for at most 1,884 output tokens.
  why: Context windows bound the sum of input and output tokens (`14,500 + 2,048 = 16,548`, which is 164 above `16,384`; `16,384 - 14,500 = 1,884`). API overflow behavior varies by provider, such as returning a validation error or truncating input.
  cite: openai-advanced
- id: ai-engineering/models-and-prompting/how-llms-tokenize-and-generate/qc-temperature-direction
  q: You want more repeatable classification labels across repeated API calls to a model that accepts a temperature. Should you lower it toward `0` or raise it toward `1.5`?
  a: Lower temperature toward `0`.
  why: Dividing logits by a smaller temperature widens gaps before softmax, concentrating probability onto the highest-scoring token.
  cite: jurafsky-slp3
- id: ai-engineering/models-and-prompting/how-llms-tokenize-and-generate/qc-bpe-bytes
  q: Why does byte-level BPE avoid producing unknown-token placeholders even when given rare emojis or new code identifiers?
  a: Its base vocabulary includes all 256 possible byte values, so the bytes of any character are valid tokens.
  why: Every Unicode string can be written as UTF-8 bytes. An emoji that the vocabulary does not hold as one token is written as several, and none of them is unknown.
  cite: slp3-tokens
```
