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
  - id: google-sre-workbook-canary
    publisher: Google / O'Reilly Media
    title: 'The Site Reliability Workbook, chapter 16: Canarying Releases'
    url: https://sre.google/workbook/canarying-releases/
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: aws-well-architected
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: REL08-BP04 Deploy using immutable infrastructure'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel08-bp04.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: argo-rollouts-concepts
    publisher: Argo Project
    title: 'Argo Rollouts: Concepts'
    url: https://argo-rollouts.readthedocs.io/en/stable/concepts/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: argo-rollouts-analysis
    publisher: Argo Project
    title: 'Argo Rollouts: Analysis & Progressive Delivery'
    url: https://argo-rollouts.readthedocs.io/en/stable/features/analysis/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: aws-hands-off-deployments
    publisher: Amazon Web Services
    title: 'The Amazon Builders'' Library: Automating safe, hands-off deployments'
    url: https://builder.aws.com/content/3ErTKQOTKc5NIw031UePBPxTQ6I/automating-safe-hands-off-deployments
    accessed: "2026-12-24"
    license: All rights reserved
  - id: aws-ecs-blue-green-workflow
    publisher: Amazon Web Services
    title: 'Amazon ECS Developer Guide: Amazon ECS blue/green service deployments workflow'
    url: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/blue-green-deployment-how-it-works.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-alb-introduction
    publisher: Amazon Web Services
    title: 'Elastic Load Balancing: What is an Application Load Balancer?'
    url: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: kubernetes-deployment
    publisher: Kubernetes
    title: 'Kubernetes Documentation: Deployments'
    url: https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
    accessed: "2026-12-23"
    license: CC BY 4.0
  - id: kubernetes-pod-termination
    publisher: Kubernetes
    title: 'Kubernetes Documentation: Termination of Pods'
    url: https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: kubernetes-probes
    publisher: Kubernetes
    title: 'Kubernetes Documentation: Liveness, Readiness, and Startup Probes'
    url: https://kubernetes.io/docs/concepts/workloads/pods/probes/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: dora-metrics
    publisher: DORA (Google Cloud)
    title: DORA's software delivery performance metrics
    url: https://dora.dev/guides/dora-metrics/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: unleash-flag-best-practices
    publisher: Unleash
    title: 'Unleash Docs: 11 feature flag best practices for scale'
    url: https://docs.getunleash.io/guides/feature-flag-best-practices
    accessed: "2026-12-24"
    license: All rights reserved
  - id: gitlab-feature-flag-controls
    publisher: GitLab
    title: 'GitLab Docs: Use ChatOps to enable and disable feature flags'
    url: https://docs.gitlab.com/development/feature_flags/controls/
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: Cleaning up
  - id: azure-cloud-native-deployment
    publisher: Microsoft
    title: 'Cloud Adoption Framework: Deploy cloud-native solutions'
    url: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/cloud-native/deploy-cloud-native-solutions
    accessed: "2026-12-24"
    license: All rights reserved
    section: Use in-place deployment for gradual rollout within the same environment
  - id: google-app-engine-splitting
    publisher: Google Cloud
    title: 'App Engine: Splitting traffic'
    url: https://docs.cloud.google.com/appengine/docs/standard/splitting-traffic
    accessed: "2026-12-24"
    license: CC BY 4.0
---

# Rolling, blue-green and canary deploys

## In plain words

Deployment strategies (rolling updates, blue-green cutovers, and progressive canary rollouts) shift live traffic from an older version to a newer version during a release, while feature flags decouple code deployment from user-visible release and automated rollback rules revert traffic when error or latency limits are breached. [src:argo-rollouts-concepts] [src:aws-hands-off-deployments] [src:unleash-flag-best-practices]

Blue-green and canary releases need a way to shift traffic between old and new pools, with health checks on the new one. A load balancer can do it, and so can proxy settings. [src:aws-ecs-blue-green-workflow] [src:aws-alb-introduction] [src:google-sre-workbook-canary] A rolling update swaps instances in batches, and its extra compute depends on the configured surge size, such as maxSurge set to 25 percent. [src:kubernetes-deployment] [src:google-sre-workbook-canary] Blue-green stands up a parallel green environment, runs smoke tests on green, and switches the router from blue to green while open requests on blue finish. While blue is kept ready, rollback switches traffic back to it. [src:aws-ecs-blue-green-workflow] [src:google-sre-workbook-canary]

Canary deployments route a small slice of real requests (for example 5 percent, then 25 percent, then 50 percent, then 100 percent) to the new version while evaluating 5xx error rates and p99 latency against fixed thresholds or a baseline. [src:google-sre-workbook-canary] [src:aws-hands-off-deployments] [src:argo-rollouts-analysis] Deploying an immutable artifact promoted by digest lets rollback target the previously deployed digest without rebuilding from source. [src:aws-hands-off-deployments] Feature flags go one step further by letting teams ship dormant code to production and toggle exposure through configuration without redeploying. [src:unleash-flag-best-practices]

## Picture

```quarry-visual
caption: Illustrative step chart of canary traffic allocations (%) over deployment minutes from v1 to v2; error and latency gates are evaluated separately and are not plotted.
alt: 'Illustrative dual-line step chart of traffic allocation percentages across minutes 0, 10, 20, 30, and 40: v1 steps down from 100 to 95, 75, 50, and 0 percent while v2 steps up from 0 to 5, 25, 50, and 100 percent.'
text: Holding traffic at illustrative weights such as 5 percent and 25 percent gives monitoring checks a window to evaluate error and latency thresholds before advancing allocation. [src:argo-rollouts-analysis] [src:google-sre-workbook-canary]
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
  alt: Illustrative step chart showing v1 stepping from 100 to 0 percent and v2 stepping from 0 to 100 percent across minutes 0, 10, 20, 30, and 40.
```

![Illustrative step chart showing v1 stepping from 100 to 0 percent and v2 stepping from 0 to 100 percent across minutes 0, 10, 20, 30, and 40.](./assets/diagrams/rolling-blue-green-and-canary-deploys-picture-1.svg)

## Why it works

Stopping an entire service to swap binaries takes the service offline and sends 100 percent of requests to the new version at once. [src:argo-rollouts-concepts] Progressive traffic shifting limits initial request exposure during rollout, and two DORA metrics show how a team's releases go: change fail rate, the share of deployments that need immediate intervention, and failed deployment recovery time, how long it takes to recover from one. [src:google-sre-workbook-canary] [src:dora-metrics]

## The rule

Choose rolling updates when spare compute capacity is tight, [src:kubernetes-deployment] blue-green when both versions can run in separate environments but must take turns serving live traffic, [src:argo-rollouts-concepts] or canary with metric abort gates when you want staged request exposure on high-traffic services. [src:google-sre-workbook-canary] [src:argo-rollouts-analysis]

## How to do it

1. Confirm graceful shutdown (drain in-flight connections on SIGTERM) and readiness probes before enabling live version swaps. [src:kubernetes-pod-termination] [src:kubernetes-probes]
2. Match the rollout strategy to cost and risk: rolling for routine stateless updates, blue-green when both versions can run in separate environments but must take turns serving live traffic, or canary for gradual live validation. [src:aws-well-architected] [src:kubernetes-deployment] [src:argo-rollouts-concepts]
3. Define quantitative abort thresholds, measured on the canary's own requests (such as 5xx error rate over 1 percent or p99 latency rising over 2x baseline) that trigger automatic rollback. [src:aws-hands-off-deployments] [src:argo-rollouts-analysis]
4. Put high-risk product behavior behind a runtime feature flag with a named owner and a removal date, and test the release with the flag on and with it off. [src:unleash-flag-best-practices]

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
          scope: canary-only
          metrics:
            - name: http_5xx_rate
              max_threshold: 0.01
            - name: p99_latency_ms
              max_threshold: 250
          on_failure: rollback_to_previous_digest
  stdin: ""
  output: |-
    Illustrative rollout scenario against this declarative policy (YAML alone emits no output and does not execute a rollout):
    - Step weight=5%: sample 5xx=0.002 (<= 0.01), p99=112ms (<= 250ms) -> within limits
    - Step weight=25%: sample 5xx=0.024 (> 0.01), p99=410ms (> 250ms) -> both limits breached
    - Policy action: on_failure shifts weight to 0% on v2.14.0 and 100% back to v2.13.4
  text: The policy's keys are illustrative, and a real tool has its own schema. The metrics cover only requests that the canary served, because a fault in 5 percent of traffic can hide in the rate of the whole service. In this scenario, both metrics pass at the 5 percent weight and breach their configured thresholds at the 25 percent weight, so the policy calls for rollback to the previous digest. A 25 percent routing weight targets an approximate request share rather than imposing a hard cap on observed request share or distinct exposed users. [src:google-app-engine-splitting]
```

## Trace

```quarry-trace
caption: 'Compare four release strategies across three operational factors: extra compute cost, rollback speed, and blast radius.'
columns:
- Strategy
- Extra compute cost
- Rollback speed and blast radius
rows:
- cells:
  - Rolling update
  - Low (configurable surge batch) [src:kubernetes-deployment]
  - Rollback redeploys prior version; mixed versions coexist [src:kubernetes-deployment]
  text: Common default for stateless services when v1 and v2 are compatible. [src:kubernetes-deployment]
- cells:
  - Blue-green
  - Up to 100% extra if both fleets are fully provisioned [src:google-sre-workbook-canary]
  - Router switches full traffic between blue and green [src:aws-ecs-blue-green-workflow] [src:google-sre-workbook-canary]
  text: The extra cost lasts while both fleets run. Once the old fleet is removed, going back needs a new deploy. [src:google-sre-workbook-canary] [src:argo-rollouts-concepts]
- cells:
  - Canary rollout
  - A small canary fleet at first; more when the old fleet is kept whole until the end
  - Reverts weight to 0% on abort; exposure tracks active step weight [src:argo-rollouts-analysis] [src:google-sre-workbook-canary]
  text: During pauses, evaluate metrics against thresholds or a baseline before increasing traffic. These checks can be manual or automated. [src:argo-rollouts-analysis] [src:google-sre-workbook-canary]
- cells:
  - Feature flags
  - No parallel fleet required [src:azure-cloud-native-deployment]
  - Config toggle without redeploying binaries [src:unleash-flag-best-practices]
  text: Until you delete it, the flag is one more branch in the code to test. [src:unleash-flag-best-practices]
```

## The trap

Leaving stale feature flags in the codebase multiplies the combinations of code paths to test, and reusing an old flag's name risks switching an outdated feature back on by mistake. [src:gitlab-feature-flag-controls] [src:unleash-flag-best-practices] Give every release flag an owner and delete it in a cleanup PR once rollout reaches 100 percent. [src:unleash-flag-best-practices]

## Quick checks

```quarry-quick
- id: cloud-and-devops/ci-cd-and-safe-releases/rolling-blue-green-and-canary-deploys/qc-blue-green-cost
  q: What is the main infrastructure tradeoff of blue-green deployment compared with a rolling update?
  a: Blue-green runs two environments in parallel, which can require roughly twice the application compute if both are fully provisioned, whereas a rolling update usually needs less spare capacity.
  why: While the old environment is kept running, rollback is a traffic switch. A rolling update has to deploy the old version again, batch by batch.
  cite: google-sre-workbook-canary
- id: cloud-and-devops/ci-cd-and-safe-releases/rolling-blue-green-and-canary-deploys/qc-canary-gate
  q: Why is an automated canary deployment ineffective if no health or metric check runs between its steps?
  a: Without health or metric checks (against fixed thresholds or a baseline), a timed pause gives an automated rollout no signal to stop on a regression, so a faulty canary can advance to 100 percent traffic unless manual approval halts it.
  why: Small exposure limits the harm only if something notices the fault before the next step.
  cite: google-sre-workbook-canary
- id: cloud-and-devops/ci-cd-and-safe-releases/rolling-blue-green-and-canary-deploys/qc-flag-decouple
  q: How does a feature flag differ from a deployment strategy like blue-green?
  a: A deployment strategy changes which software version receives live traffic (by replacing running instances or switching traffic between parallel environments), whereas a feature flag controls which code path executes for users inside an already-deployed version.
  why: New code can reach production switched off, and a later configuration change can show it to a few users first.
  cite: unleash-flag-best-practices
```
