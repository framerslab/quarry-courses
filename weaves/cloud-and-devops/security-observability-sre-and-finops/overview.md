---
id: "3f8ebad4-5d5f-53ca-b458-c3152b2120bf"
slug: overview
title: Security, observability, SRE and FinOps
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/security-observability-sre-and-finops
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - iam-oidc-secrets-and-supply-chain
  - metrics-logs-traces-and-alerting
  - slos-error-budgets-and-postmortems
  - cloud-cost-models-and-finops
---

# Security, observability, SRE and FinOps

## The story

Secure cloud identities and build supply chains without static keys, instrument systems with metrics, structured logs, and distributed traces, govern reliability through SLO error budgets and blameless postmortems, and manage cloud spend with FinOps.

## Vocabulary

```quarry-vocab
- id: cloud-and-devops/security-observability-sre-and-finops/term/least-privilege
  term: Principle of least privilege
  plain: Granting every human user, CI runner, and workload only the exact permissions and resource scopes needed for its task, for the shortest possible time.
- id: cloud-and-devops/security-observability-sre-and-finops/term/oidc-workload-identity
  term: OIDC workload identity
  plain: Short-lived federated authentication where a CI runner or Kubernetes Pod exchanges a signed OpenID Connect token for temporary cloud credentials without storing static access keys.
- id: cloud-and-devops/security-observability-sre-and-finops/term/sbom
  term: Software Bill of Materials (SBOM)
  plain: A machine-readable inventory of the OS packages, libraries, and versions that a tool finds in a built container image or binary.
- id: cloud-and-devops/security-observability-sre-and-finops/term/golden-signals
  term: Four golden signals
  plain: 'The core SRE telemetry set for user-facing systems: latency, traffic, errors, and saturation.'
- id: cloud-and-devops/security-observability-sre-and-finops/term/error-budget
  term: Error budget
  plain: The permissible fraction of failed requests or downtime (100 percent minus the SLO target) allowed over a defined measurement window.
- id: cloud-and-devops/security-observability-sre-and-finops/term/finops
  term: FinOps
  plain: Cloud financial governance that aligns engineering, finance, and product teams around cost visibility, right-sizing, commitment pricing, and unit economics.
```
