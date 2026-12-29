---
id: ea21d2d5-8ce2-5bb6-ae7d-77cd27aa8762
slug: guardrails-and-nist-ai-rmf
title: Guardrails and NIST AI RMF
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: ai-engineering/safety-operations-and-ux/guardrails-and-nist-ai-rmf
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: nist-ai-rmf
    publisher: National Institute of Standards and Technology (NIST)
    title: 'Artificial Intelligence Risk Management Framework (AI RMF 1.0): AI RMF Core'
    url: https://airc.nist.gov/airmf-resources/airmf/5-sec-core/
    accessed: "2026-12-24"
    license: Public domain (US Government)
  - id: nist-genai
    publisher: National Institute of Standards and Technology (NIST)
    title: 'NIST AI 600-1: Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile'
    url: https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf
    accessed: "2026-12-24"
    license: Public domain (US Government)
    section: Suggested Actions to Manage GAI Risks
  - id: langchain-guardrails
    publisher: LangChain
    title: 'LangChain documentation: Guardrails'
    url: https://docs.langchain.com/oss/python/langchain/guardrails
    accessed: "2026-12-24"
    license: All rights reserved
  - id: openai-guardrails-cookbook
    publisher: OpenAI
    title: 'OpenAI Cookbook: How to implement LLM guardrails'
    url: https://developers.openai.com/cookbook/examples/how_to_use_guardrails
    accessed: "2026-12-24"
    license: All rights reserved
  - id: openai-agents-guide
    publisher: OpenAI
    title: A practical guide to building agents
    url: https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: Guardrails
  - id: openai-agents-guardrails
    publisher: OpenAI
    title: 'OpenAI Agents SDK documentation: Guardrails'
    url: https://openai.github.io/openai-agents-python/guardrails/
    accessed: "2026-12-24"
    license: MIT
    section: Execution modes
  - id: openai-guardrails
    publisher: OpenAI
    title: 'OpenAI Guardrails Python documentation: Quickstart'
    url: https://openai.github.io/openai-guardrails-python/quickstart/
    accessed: "2026-12-24"
    license: MIT
    section: Token Usage Tracking
  - id: openai-guardrails-pii
    publisher: OpenAI
    title: 'OpenAI Guardrails Python documentation: Contains PII'
    url: https://openai.github.io/openai-guardrails-python/ref/checks/pii/
    accessed: "2026-12-24"
    license: MIT
  - id: openai-guardrails-urls
    publisher: OpenAI
    title: 'OpenAI Guardrails Python documentation: URL Filter'
    url: https://openai.github.io/openai-guardrails-python/ref/checks/urls/
    accessed: "2026-12-25"
    license: MIT
  - id: openai-citations
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Citation Formatting'
    url: https://developers.openai.com/api/docs/guides/citation-formatting
    accessed: "2026-12-24"
    license: All rights reserved
  - id: openai-latency
    publisher: OpenAI
    title: 'OpenAI Developer Docs: Latency optimization'
    url: https://developers.openai.com/api/docs/guides/latency-optimization
    accessed: "2026-12-24"
    license: All rights reserved
    section: Make fewer requests
  - id: owasp-llm
    publisher: OWASP Foundation
    title: 'OWASP Top 10 for LLM Applications 2025: LLM01:2025 Prompt Injection'
    url: https://genai.owasp.org/llmrisk/llm01-prompt-injection/
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: owasp-cheat-sheet
    publisher: OWASP Foundation
    title: 'OWASP Cheat Sheet Series: LLM Prompt Injection Prevention Cheat Sheet'
    url: https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-appconfig
    publisher: Amazon Web Services
    title: 'AWS AppConfig User Guide: What is AWS AppConfig?'
    url: https://docs.aws.amazon.com/appconfig/latest/userguide/what-is-appconfig.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: AWS AppConfig use cases
---

# Guardrails and NIST AI RMF

## In plain words

**Guardrails** are deterministic and model-based safety checks placed before input reaches a foundation model and before output reaches a user (covering PII redaction, topic scope, toxicity, schema compliance, and policy enforcement). [src:langchain-guardrails] [src:openai-guardrails-cookbook] The **NIST AI Risk Management Framework (AI RMF 1.0)** organizes governance around four interacting functions: **Govern** (which applies across the other three), **Map**, **Measure**, and **Manage**. [src:nist-ai-rmf]

Defense-in-depth guardrails layer deterministic input redaction, runtime policy checks, and output filtering around every model call to address OWASP LLM risks. [src:openai-agents-guide] [src:langchain-guardrails] [src:owasp-llm] Input guardrails scrub secrets and personally identifiable information (emails, government IDs, API keys) using local regex or schema rules at zero LLM token cost before sending prompts to third-party APIs or storing logs, [src:openai-guardrails-pii] [src:openai-guardrails] [src:langchain-guardrails] while output guardrails inspect responses for forbidden patterns, broken schemas, or unverified citations before releasing text to the user. [src:owasp-llm] [src:openai-citations] A pattern rule catches only what it was written for, so a name or an unusual format can pass.

NIST AI RMF links daily engineering controls to organizational accountability: **Govern** sets ownership, acceptable use, and incident response across all functions; [src:nist-ai-rmf] [src:nist-genai] **Map** documents intended users, data provenance, and foreseeable harms; [src:nist-ai-rmf] [src:nist-genai] **Measure** tests reliability, bias, and robustness with documented test sets and red-teaming, before release and regularly in operation; [src:nist-ai-rmf] [src:nist-genai] and **Manage** runs content filters and monitoring alerts in production and sets the criteria for deactivating a system. [src:nist-genai]

## Picture

```quarry-visual
caption: NIST AI RMF aligns the technical side of managing AI risk with an organization's policies through four interacting functions. [src:nist-ai-rmf]
alt: 'Four stacked tiles representing the four interacting functions of the NIST AI RMF, with Govern applying across Map, Measure, and Manage: Govern (Policy), Map (Risk scope), Measure (Eval tests), and Manage (Guardrails).'
drawing:
  kind: stage_tiles
  params:
    stages:
    - - Govern
      - Policy
    - - Map
      - Risk scope
    - - Measure
      - Eval tests
    - - Manage
      - Guardrails
  alt: 'Four stacked tiles representing the four interacting functions of the NIST AI RMF, with Govern applying across Map, Measure, and Manage: Govern (Policy), Map (Risk scope), Measure (Eval tests), and Manage (Guardrails).'
```

![Four stacked tiles representing the four interacting functions of the NIST AI RMF, with Govern applying across Map, Measure, and Manage: Govern (Policy), Map (Risk scope), Measure (Eval tests), and Manage (Guardrails).](./assets/diagrams/guardrails-and-nist-ai-rmf-picture-1.svg)

## Why it works

Chaining model-based checks sequentially adds each check's latency to the request path; [src:openai-latency] running local regex, schema, and allowlist rules first consumes zero LLM tokens, [src:openai-guardrails] [src:openai-guardrails-urls] [src:langchain-guardrails] and a model-based classifier that runs concurrently with the reply adds less latency than one that has to finish first. [src:openai-agents-guardrails] The NIST AI RMF makes risk tracking an ongoing task rather than a launch checklist, with clear responsibilities, metrics chosen for the most significant risks, and a way to deactivate a system that strays from its intended use. [src:nist-ai-rmf]

## The rule

Run local deterministic guardrails (PII scrubbing, length caps, schema checks, allowlists) on every call. [src:openai-agents-guide] [src:openai-guardrails-urls] [src:owasp-llm] Add classifier checks where the risk justifies the extra compute. [src:openai-agents-guide] [src:langchain-guardrails] [src:openai-agents-guardrails] Track risks across NIST Govern, Map, Measure, and Manage. [src:nist-ai-rmf]

## How to do it

1. Document the system's intended scope, forbidden topics, and data-retention rules (NIST Govern and Map) before launch. [src:nist-ai-rmf] [src:nist-genai]
2. Put the scrubber and the length and allowlist checks on the server, before the first log line and before the first call to an external provider. [src:openai-guardrails-pii] [src:owasp-cheat-sheet] [src:openai-guardrails-urls]
3. On high-risk endpoints, choose between a classifier that finishes before the model starts and one that runs alongside generation and holds the reply until it passes. The second is faster, but an agent may already have run a tool when the check fails, so put the first kind in front of tools with side effects. [src:openai-agents-guardrails] [src:openai-guardrails-cookbook] [src:openai-latency]
4. Run the schema, leak-pattern, and citation checks before any part of a reply is released, and add a classifier there only when the risk warrants it. [src:owasp-llm] [src:openai-guardrails] [src:langchain-guardrails]
5. Maintain a kill switch and fallback response path (NIST Manage) so operators can disable or roll back misbehaving prompts or models without a full redeploy. [src:nist-ai-rmf] [src:nist-genai] [src:aws-appconfig]

## Worked example

```quarry-example
- id: ai-engineering/safety-operations-and-ux/guardrails-and-nist-ai-rmf/pii-input-scrubber
  title: Redact emails and SSN patterns before upstream calls or logs
  code: |-
    import re

    EMAIL_RE = re.compile(r"[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}")
    SSN_RE = re.compile(r"\b\d{3}-\d{2}-\d{4}\b")

    def redact_pii(text: str) -> tuple[str, int]:
        text, n_email = EMAIL_RE.subn("[EMAIL]", text)
        text, n_ssn = SSN_RE.subn("[SSN]", text)
        return text, n_email + n_ssn

    clean, count = redact_pii("Contact dana@example.com about SSN 123-45-6789.")
    print(clean)
    print("Redactions:", count)
  stdin: ""
  output: |
    Contact [EMAIL] about SSN [SSN].
    Redactions: 2
  text: The function replaces matching emails and SSNs before the text goes to a model API or a trace store, and it counts the matches without keeping them. It misses what the two patterns do not describe, such as an SSN written without dashes.
```

## Trace

```quarry-trace
caption: Match each NIST AI RMF function to concrete engineering artifacts
columns:
- RMF function
- Core question
- Concrete artifact
rows:
- cells:
  - Govern
  - Who owns risk and policy?
  - Approval policy + incident playbook
  text: Without a named owner, it can stay unclear who may stop a release after a bad measurement. [src:nist-ai-rmf]
- cells:
  - Map
  - Where can harm occur?
  - Data inventory + threat model
  text: The harms found here decide what the next function has to test. [src:nist-ai-rmf] [src:nist-genai]
- cells:
  - Measure
  - How well does it hold up?
  - Golden evals + red-team pass rates
  text: Testing goes on after the release, because users, attackers, and the data change. [src:nist-ai-rmf]
- cells:
  - Manage
  - How do we contain failures?
  - Live guardrails + alerts + rollback
  text: The criteria for switching a system off have to exist before the day they are needed. [src:nist-genai] [src:nist-ai-rmf]
```

## The trap

Chaining several LLM-based guardrail calls one after another before and after the main reply adds the wait of each call and can increase false-positive refusals on benign user queries. [src:openai-latency] [src:openai-guardrails-cookbook] Measure both latency overhead and false-refusal rate on real benign traffic for every guardrail you add. [src:owasp-cheat-sheet] [src:openai-latency]

## Quick checks

```quarry-quick
- id: ai-engineering/safety-operations-and-ux/guardrails-and-nist-ai-rmf/qc-nist-four-functions
  q: What are the four core functions of the NIST AI Risk Management Framework (AI RMF 1.0)?
  a: Govern, Map, Measure, and Manage.
  why: Govern applies across the organization while Map, Measure, and Manage interact across risk identification, quantitative evaluation, and live controls.
  cite: nist-ai-rmf
- id: ai-engineering/safety-operations-and-ux/guardrails-and-nist-ai-rmf/qc-guardrail-latency
  q: Why should deterministic regex and schema guardrails run before slower model-based safety classifiers?
  a: Local regex and schema checks consume zero LLM tokens and can reject clear pattern violations or schema bugs early so rejected requests do not invoke the classifier.
  why: The saving holds for the requests that a rule rejects. A subtle attack passes the rules, which is why the classifier stays behind them.
  cite: openai-guardrails
- id: ai-engineering/safety-operations-and-ux/guardrails-and-nist-ai-rmf/qc-false-refusal
  q: Why must a guardrail eval set include benign edge-case queries alongside adversarial attacks?
  a: They show whether the filter refuses valid requests, which its attack-blocking score cannot show.
  why: A guardrail that rejects everything blocks 100 percent of the attacks. The benign cases reveal the fault; how often it happens to real users needs a representative sample of real traffic.
  cite: openai-guardrails-cookbook
```
