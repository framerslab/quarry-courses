---
id: a08b5a62-66b9-50d6-b845-838287a5e499
slug: overview
title: CI/CD pipelines and controlled releases
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/ci-cd-and-safe-releases
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - ci-gates-and-artifact-promotion
  - rolling-blue-green-and-canary-deploys
  - pipeline-testing-and-overload-shedding
  - zero-downtime-database-migrations
---

# CI/CD pipelines and controlled releases

## The story

Build automated delivery pipelines that run commit checks, promote immutable artifacts across environments, shift traffic progressively across releases, test capacity limits, and evolve shared database schemas in staged steps.

## Vocabulary

```quarry-vocab
- id: cloud-and-devops/ci-cd-and-safe-releases/term/continuous-integration
  term: Continuous integration
  plain: The practice of merging small code changes frequently to a shared branch while automated build, lint, and test gates check each pushed change.
- id: cloud-and-devops/ci-cd-and-safe-releases/term/artifact-promotion
  term: Artifact promotion
  plain: Deploying the exact same immutable build artifact, identified by its cryptographic digest, from staging to production without rebuilding from source.
- id: cloud-and-devops/ci-cd-and-safe-releases/term/canary-release
  term: Canary release
  plain: Routing a small slice of live production traffic (such as 5 percent) to a new version first, checking error and latency metrics before widening rollout.
- id: cloud-and-devops/ci-cd-and-safe-releases/term/blue-green-deployment
  term: Blue-green deployment
  plain: Running two identical production environments where green hosts the new release, smoke tests pass on green, and the router switches traffic from blue to green.
- id: cloud-and-devops/ci-cd-and-safe-releases/term/load-shedding
  term: Load shedding
  plain: Deliberately rejecting excess or low-priority requests early with fast 429 or 503 responses to bound queue depth and memory growth during overload.
- id: cloud-and-devops/ci-cd-and-safe-releases/term/expand-and-contract
  term: Expand-and-contract migration
  plain: A multi-step schema change that adds new columns or tables first, dual-writes and backfills while old and new app versions coexist, switches reads, and drops old columns last.
```
