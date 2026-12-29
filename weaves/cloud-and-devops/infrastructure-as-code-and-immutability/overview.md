---
id: "81747369-2e73-5ef4-b6b5-733976a92b61"
slug: overview
title: Infrastructure as Code and drift
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/infrastructure-as-code-and-immutability
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - declarative-iac-and-plan-apply
  - state-files-locking-and-drift
  - immutable-servers-and-env-parity
---

# Infrastructure as Code and drift

## The story

Replace manual cloud console clicks with versioned, declarative Infrastructure as Code, coordinate remote state with locking and drift checks, and instantiate staging and production from shared IaC modules and versioned images.

## Vocabulary

```quarry-vocab
- id: cloud-and-devops/infrastructure-as-code-and-immutability/term/declarative-iac
  term: Declarative IaC
  plain: Infrastructure definitions stating the desired end state of networks, compute, and databases so the engine computes the exact API calls needed to reach it.
- id: cloud-and-devops/infrastructure-as-code-and-immutability/term/idempotency
  term: Idempotency
  plain: The property that applying the same infrastructure definition multiple times produces the exact same result without creating duplicate resources.
- id: cloud-and-devops/infrastructure-as-code-and-immutability/term/state-file
  term: State file
  plain: A structured record mapping logical resources declared in IaC files to real cloud resource identifiers and attributes.
- id: cloud-and-devops/infrastructure-as-code-and-immutability/term/configuration-drift
  term: Configuration drift
  plain: Divergence between live cloud infrastructure and its version-controlled IaC code, typically caused by manual console edits or out-of-band scripts.
- id: cloud-and-devops/infrastructure-as-code-and-immutability/term/immutable-infrastructure
  term: Immutable infrastructure
  plain: An operational model where servers and images are never patched in place; every update builds a fresh image and replaces old instances.
```
