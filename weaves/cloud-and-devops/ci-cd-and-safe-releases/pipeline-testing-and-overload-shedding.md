---
id: "796862ff-13dc-5bfe-b5fc-8c658f41b293"
slug: pipeline-testing-and-overload-shedding
title: Pipeline tests and capacity limits
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/ci-cd-and-safe-releases/pipeline-testing-and-overload-shedding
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
    title: 'Jez Humble and David Farley: Continuous Delivery: Automated Acceptance and Capacity Testing'
    url: https://www.pearson.com/en-us/subject-catalog/p/continuous-delivery-reliable-software-releases-through-build-test-and-deployment-automation/P200000009113/9780321601919
    accessed: "2026-12-09"
  - id: google-sre-overload
    publisher: Google / O'Reilly Media
    title: 'Site Reliability Engineering: Handling Overload and Addressing Cascading Failures'
    url: https://sre.google/sre-book/handling-overload/
    accessed: "2026-12-09"
  - id: aws-well-architected
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: Performance Efficiency and Reliability'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html
    accessed: "2026-12-09"
---

# Pipeline tests and capacity limits

## In plain words

A deployment testing pyramid runs unit tests on every commit, targeted integration and post-deploy smoke checks on promoted builds, and periodic load tests to measure saturation ceilings, paired with runtime overload shedding to bound queues during traffic spikes. [src:humble-farley] [src:google-sre-overload]

Commit-stage gates check syntax and isolated logic on every change, reserving integration, smoke, and capacity tests for promoted artifacts. Unit tests exercise single functions or modules in isolation without external I/O or full-stack environments and therefore require fewer resources per test case, integration tests check database queries and API contracts, smoke tests confirm a freshly deployed environment answers critical health and checkout routes, and load or soak tests probe for memory leaks and thread-pool exhaustion under concurrency. Adding a permanent regression case to the automated pipeline after resolving a production bug checks that failure scenario on subsequent builds. [src:humble-farley]

Every service has a finite capacity ceiling beyond which queue depth and latency climb and retries can amplify traffic into a retry storm. Load testing probes that knee of the curve before peak traffic arrives, and overload controls (bounded queues, concurrency limits, rate limits, and returning HTTP 429 or 503 responses) reject excess work immediately rather than queueing requests in memory. [src:google-sre-overload] [src:aws-well-architected]

## Picture

```quarry-visual
caption: Put the bulk of automated checks in fast unit tests and reserve slower smoke and load runs for promoted builds. [src:humble-farley]
alt: 'Bar chart of illustrative automated test counts by pipeline tier: Unit at 400, Integ at 80, Smoke at 15, and Load at 4. [src:humble-farley]'
text: Placing more checks in fast unit suites and fewer checks in heavier full-stack suites concentrates commit-stage checks on fast feedback while reserving broader tests for promoted builds. [src:humble-farley]
drawing:
  kind: vega_lite
  params:
    spec:
      title: Test counts across pipeline stages
      data:
        values:
        - tier: Unit
          tests: 400
        - tier: Integ
          tests: 80
        - tier: Smoke
          tests: 15
        - tier: Load
          tests: 4
      mark: bar
      encoding:
        x:
          field: tier
          type: nominal
          sort: null
          title: Pipeline test tier
        "y":
          field: tests
          type: quantitative
          title: Test count
  alt: 'Bar chart showing illustrative test counts by tier: Unit 400, Integ 80, Smoke 15, Load 4. [src:humble-farley]'
```

![Bar chart showing illustrative test counts by tier: Unit 400, Integ 80, Smoke 15, Load 4.](./assets/diagrams/pipeline-testing-and-overload-shedding-picture-1.svg)

## Why it works

An inverted pyramid stuffed with brittle end-to-end UI tests takes an hour per commit and fails randomly, teaching engineers to ignore red builds. Conversely, shipping without load tests or concurrency caps leaves teams blind to the exact request rate where database connection pools saturate and take down every endpoint at once. [src:humble-farley] [src:google-sre-overload]

## The rule

Layer fast unit checks on commits, integration and smoke gates on staging deployments, and regular capacity tests against production-like limits, while enforcing bounded queues and fast load shedding at runtime. [src:humble-farley] [src:google-sre-overload]

## How to do it

1. Run deterministic unit tests on every commit with a strict time budget (under 5 minutes) to preserve fast developer feedback. [src:humble-farley]
2. Run contract/integration tests against containerized backing services (such as Postgres in Compose) and run read/write smoke probes immediately after staging deploys. [src:humble-farley]
3. Execute automated load and soak tests against staging before major launches to record peak sustainable RPS and the latency knee. [src:aws-well-architected]
4. Configure explicit request timeouts, connection-pool caps, and HTTP 429/503 load shedding with Retry-After headers so excess traffic is rejected immediately rather than queued in memory during spikes. [src:google-sre-overload]

## Worked example

```quarry-example
- id: cloud-and-devops/ci-cd-and-safe-releases/pipeline-testing-and-overload-shedding/load-test-and-shedding
  title: Staging load-test threshold gate and overload-shedding policy
  code: |-
    capacity_gate:
      target_rps: 500
      duration: 15m
      pass_criteria:
        p95_latency_ms: "<= 180"
        error_rate: "<= 0.005"
        max_memory_growth_pct: 5
    overload_policy:
      max_in_flight_requests: 200
      queue_timeout_ms: 150
      on_limit_exceeded:
        status: 503
        header: "Retry-After: 2"
      client_retries:
        max_attempts: 2
        backoff: exponential_with_jitter
  stdin: ""
  output: |-
    Illustrative evaluation summary (declarative policy YAML only; produces no trace without a load runner and server runtime): [src:google-sre-overload] [src:aws-well-architected]
    - Sample 500 RPS run (p95=142ms, errors=0.001, mem_growth=1.2%) meets the stated capacity_gate thresholds
    - Under a 900 RPS burst with max_in_flight_requests=200, excess requests beyond the concurrency cap receive HTTP 503 with Retry-After: 2 instead of queuing unboundedly (actual served RPS, rejection latency, and recovery time depend on the server runtime)
  text: This specification declares staging pass thresholds and an overload policy capping in-flight work at 200 concurrent requests with HTTP 503 responses; actual served throughput, rejection latency, and recovery behavior depend on the load runner and runtime implementation. [src:google-sre-overload]
```

## Trace

```quarry-trace
caption: Trace how four testing and overload defenses behave under normal commits and sudden traffic spikes. [src:humble-farley] [src:google-sre-overload]
columns:
- Mechanism
- Where it runs
- Failure mode it detects or mitigates
rows:
- cells:
  - Unit + regression gate
  - Every PR commit
  - Logic regressions reaching main
  text: Runs quickly with focused scope on each pull request. [src:humble-farley]
- cells:
  - Post-deploy smoke test
  - Staging and prod deploy
  - Broken configuration or missing routes after deployment
  text: A smoke test detects broken configuration or missing routes after deployment that unit tests with mocks do not exercise. [src:humble-farley]
- cells:
  - Load / soak test
  - Scheduled or pre-release
  - Memory leaks and pool exhaustion
  text: Measures throughput limits before peak traffic events hit production. [src:aws-well-architected]
- cells:
  - Load shedding + jitter
  - Live production edge/app
  - Queue growth and retry storms
  text: Rejects excess work immediately with HTTP 429 or 503 rather than queueing requests in memory once configured limits are reached. [src:google-sre-overload]
```

## The trap

Retrying failed requests immediately in a tight loop without exponential backoff and random jitter turns a minor slowdown into a self-inflicted denial-of-service attack: every timed-out client retries at once, doubling or tripling load on an already struggling backend. Always cap retry attempts and add randomized jitter. [src:google-sre-overload]

## Quick checks

```quarry-quick
- id: cloud-and-devops/ci-cd-and-safe-releases/pipeline-testing-and-overload-shedding/qc-pyramid
  q: Why should a CI pipeline contain far more unit tests than end-to-end browser or full-stack load tests?
  a: Unit tests isolate single functions or modules without external I/O or full-stack environments, so each case requires fewer resources and CI can run many of them per commit while reserving heavier end-to-end and load tests for critical workflows and capacity checks.
  why: Because unit tests execute single modules in isolation without booting full environments, running large numbers of them per commit uses fewer CI resources than running full-stack end-to-end or load suites on every change.
  cite: humble-farley
- id: cloud-and-devops/ci-cd-and-safe-releases/pipeline-testing-and-overload-shedding/qc-shedding
  q: When traffic temporarily doubles beyond a service's maximum capacity, why is rejecting excess requests immediately with HTTP 503 better than queuing all of them indefinitely?
  a: Returning HTTP 503 immediately rejects excess requests once concurrency or queue caps are reached rather than queueing those requests in memory, whereas unbounded queuing accumulates waiting work in memory until requests time out or memory is exhausted.
  why: When active traffic exceeds configured concurrency or queue limits, load shedding immediately rejects excess requests with HTTP 429 or 503 so work within capacity does not sit behind an unbounded queue.
  cite: google-sre-overload
- id: cloud-and-devops/ci-cd-and-safe-releases/pipeline-testing-and-overload-shedding/qc-jitter
  q: Why do resilient client retry policies add random jitter to exponential backoff?
  a: Jitter spreads retries across time so thousands of clients do not hammer the recovering server in synchronized waves.
  why: Synchronized retries create thundering herds that keep an overloaded backend down.
  cite: google-sre-overload
```
