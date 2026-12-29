---
id: "8346c0b0-fdde-5282-a088-89620bffcdbb"
slug: rolling-blue-green-and-canary-deploys
title: Rolling, blue-green and canary deploys
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/ci-cd-and-safe-releases/rolling-blue-green-and-canary-deploys
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: humble-farley
    publisher: Pearson / Addison-Wesley
    title: 'Jez Humble and David Farley: Continuous Delivery: Releasing and Deploying'
    url: https://www.pearson.com/en-us/subject-catalog/p/continuous-delivery-reliable-software-releases-through-build-test-and-deployment-automation/P200000009113/9780321601919
    accessed: "2026-12-09"
  - id: aws-well-architected
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: Deployment Strategies'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html
    accessed: "2026-12-09"
  - id: google-sre
    publisher: Google / O'Reilly Media
    title: 'Site Reliability Engineering: Release Engineering'
    url: https://sre.google/sre-book/table-of-contents/
    accessed: "2026-12-09"
---

# Rolling, blue-green and canary deploys

## In plain words

Deployment strategies (rolling updates, blue-green cutovers, and progressive canary rollouts) shift live traffic from an older version to a newer version during a release, while feature flags decouple code deployment from user-visible release and automated rollback rules revert traffic when error or latency limits are breached. [src:humble-farley] [src:aws-well-architected]

Blue-green and canary releases rely on Layer 7 load balancers and health checks to shift traffic between old and new pools. A rolling update swaps instances in batches whose extra compute overhead depends on the configured surge size (such as maxSurge set to 25 percent, compared with running a second full fleet when maxSurge is below 100 percent). Blue-green stands up a parallel green environment, runs smoke tests on green, and switches the router from blue to green so rollback switches traffic back to blue. [src:aws-well-architected] [src:humble-farley]

Canary deployments route a small slice of real requests (for example 5 percent, then 25 percent, then 50 percent, then 100 percent) to the new version while evaluating 5xx error rates and p99 latency against fixed thresholds or a baseline. Deploying an immutable artifact promoted by digest lets rollback target the previously deployed digest without rebuilding from source. Feature flags go one step further by letting teams ship dormant code to production and toggle exposure through configuration without redeploying. [src:aws-well-architected] [src:google-sre]

## Picture

```quarry-visual
caption: Illustrative step chart of canary traffic allocations (%) over deployment minutes from v1 to v2; error and latency gates are evaluated separately and are not plotted. [src:aws-well-architected]
alt: 'Illustrative dual-line step chart of traffic allocation percentages across minutes 0, 10, 20, 30, and 40: v1 steps down from 100 to 95, 75, 50, and 0 percent while v2 steps up from 0 to 5, 25, 50, and 100 percent. [src:aws-well-architected]'
text: Holding traffic at illustrative weights such as 5 percent and 25 percent gives monitoring checks a window to evaluate error and latency thresholds before advancing allocation. [src:aws-well-architected]
drawing:
  kind: vega_lite
  params:
    spec:
      title: Canary rollout traffic split (%)
      data:
        values:
        - min: 0
          pct: 100
          ver: v1
        - min: 10
          pct: 95
          ver: v1
        - min: 20
          pct: 75
          ver: v1
        - min: 30
          pct: 50
          ver: v1
        - min: 40
          pct: 0
          ver: v1
        - min: 0
          pct: 0
          ver: v2
        - min: 10
          pct: 5
          ver: v2
        - min: 20
          pct: 25
          ver: v2
        - min: 30
          pct: 50
          ver: v2
        - min: 40
          pct: 100
          ver: v2
      mark:
        type: line
        interpolate: step-after
      encoding:
        x:
          field: min
          type: quantitative
          title: Minutes since deploy start
        "y":
          field: pct
          type: quantitative
          title: Traffic (%)
        color:
          field: ver
          type: nominal
  alt: Illustrative step chart showing v1 stepping from 100 to 0 percent and v2 stepping from 0 to 100 percent across minutes 0, 10, 20, 30, and 40. [src:aws-well-architected]
```

![Illustrative step chart showing v1 stepping from 100 to 0 percent and v2 stepping from 0 to 100 percent across minutes 0, 10, 20, 30, and 40.](./assets/diagrams/rolling-blue-green-and-canary-deploys-picture-1.svg)

## Why it works

Stopping an entire service to swap binaries takes the service offline and sends 100 percent of requests to the new version at once. Progressive traffic shifting limits initial request exposure during rollout and aligns with DORA metrics such as change failure rate and recovery time. [src:humble-farley] [src:aws-well-architected]

## The rule

Choose rolling updates when spare compute capacity is tight, blue-green when both versions can run in separate environments but must take turns serving live traffic, or canary with metric abort gates when you want staged request exposure on high-traffic services. [src:aws-well-architected] [src:humble-farley]

## How to do it

1. Confirm graceful shutdown (drain in-flight connections on SIGTERM) and readiness probes before enabling live version swaps. [src:aws-well-architected]
2. Match the rollout strategy to cost and risk: rolling for routine stateless updates, blue-green when both versions can run in separate environments but must take turns serving live traffic, or canary for gradual live validation. [src:humble-farley]
3. Define quantitative abort thresholds (such as 5xx error rate over 1 percent or p99 latency rising over 2x baseline) that trigger automatic rollback. [src:google-sre]
4. Wrap high-risk product behavior in a runtime feature flag so engineers can disable a code path via configuration without waiting for a new deploy. [src:humble-farley]

## Worked example

```quarry-example
- id: cloud-and-devops/ci-cd-and-safe-releases/rolling-blue-green-and-canary-deploys/canary-policy-spec
  title: Progressive canary rollout with automated metric abort gates
  code: |-
    strategy:
      canary:
        steps:
          - setWeight: 5
          - pause: { duration: 10m }
          - setWeight: 25
          - pause: { duration: 10m }
          - setWeight: 50
          - pause: { duration: 10m }
          - setWeight: 100
        analysis:
          metrics:
            - name: http_5xx_rate
              max_threshold: 0.01
            - name: p99_latency_ms
              max_threshold: 250
          on_failure: rollback_to_previous_digest
  stdin: ""
  output: |-
    Illustrative rollout scenario against this declarative policy (YAML alone emits no output and does not execute a rollout): [src:aws-well-architected] [src:google-sre]
    - Step weight=5%: sample 5xx=0.002 (<= 0.01), p99=112ms (<= 250ms) -> within limits
    - Step weight=25%: sample 5xx=0.024 (> 0.01), p99=410ms (> 250ms) -> both limits breached
    - Policy action: on_failure shifts weight to 0% on v2.14.0 and 100% back to v2.13.4
  text: In this illustrative scenario, both metrics pass at the 5 percent weight and breach their configured thresholds at the 25 percent weight, so the policy calls for rollback to the previous digest. A 25 percent routing weight targets an approximate request share rather than imposing a hard cap on observed request share or distinct exposed users. [src:aws-well-architected] [src:google-sre]
```

## Trace

```quarry-trace
caption: 'Compare four release strategies across three operational factors: extra compute cost, rollback speed, and blast radius. [src:humble-farley] [src:aws-well-architected]'
columns:
- Strategy
- Extra compute cost
- Rollback speed and blast radius
rows:
- cells:
  - Rolling update
  - Low (configurable surge batch) [src:aws-well-architected]
  - Rollback redeploys prior version; mixed versions coexist [src:aws-well-architected]
  text: Common default for stateless services when v1 and v2 are compatible. [src:aws-well-architected]
- cells:
  - Blue-green
  - Up to 100% extra if both fleets are fully provisioned [src:humble-farley]
  - Router switches full traffic between blue and green [src:humble-farley]
  text: Two equally sized fleets use twice the baseline compute in total (100 percent extra) so environments stay separate when two versions take turns serving live traffic. [src:humble-farley]
- cells:
  - Canary rollout
  - Low to moderate [src:aws-well-architected]
  - Reverts weight to 0% on abort; exposure tracks active step weight [src:aws-well-architected]
  text: During pauses, evaluate metrics against thresholds or a baseline before increasing traffic. These checks can be manual or automated. [src:aws-well-architected]
- cells:
  - Feature flags
  - No parallel fleet required [src:humble-farley]
  - Config toggle without redeploying binaries [src:humble-farley]
  text: Separates dark-launching code from exposing features to customers. [src:humble-farley]
```

## The trap

Leaving stale feature flags in the codebase forever multiplies untestable code combinations and eventually causes incidents when an old flag is flipped by mistake. Give every release flag an owner and delete it in a cleanup PR once rollout reaches 100 percent. [src:humble-farley]

## Quick checks

```quarry-quick
- id: cloud-and-devops/ci-cd-and-safe-releases/rolling-blue-green-and-canary-deploys/qc-blue-green-cost
  q: What is the main infrastructure tradeoff of blue-green deployment compared with a rolling update?
  a: Blue-green runs two environments in parallel, which can require roughly twice the application compute if both are fully provisioned, whereas a rolling update usually needs less spare capacity.
  why: Rolling updates replace a subset of nodes at a time, whereas blue-green runs a parallel green environment so the router can switch traffic between blue and green.
  cite: humble-farley
- id: cloud-and-devops/ci-cd-and-safe-releases/rolling-blue-green-and-canary-deploys/qc-canary-gate
  q: Why is an automated canary deployment ineffective if no health or metric check runs during each pause window?
  a: Without health or metric checks (against fixed thresholds or a baseline), a timed pause gives an automated rollout no signal to stop on a regression, so a faulty canary can advance to 100 percent traffic unless manual approval halts it.
  why: Automated canary rollouts abort bad releases early only when telemetry gates evaluate error or latency thresholds during pause windows.
  cite: aws-well-architected
- id: cloud-and-devops/ci-cd-and-safe-releases/rolling-blue-green-and-canary-deploys/qc-flag-decouple
  q: How does a feature flag differ from a deployment strategy like blue-green?
  a: A deployment strategy changes which software version receives live traffic (by replacing running instances or switching traffic between parallel environments), whereas a feature flag controls which code path executes for users inside an already-deployed version.
  why: Feature flags decouple technical deployment from product exposure and allow toggling a code path via configuration without redeploying.
  cite: humble-farley
```
