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
    publisher: Pearson / InformIT
    title: 'Jez Humble and David Farley: Continuous Delivery, chapter 5: Deployment Pipeline Practices'
    url: https://www.informit.com/articles/article.aspx?p=1621865&seqNum=3
    accessed: "2026-12-24"
    license: All rights reserved
  - id: google-sre-overload
    publisher: Google / O'Reilly Media
    title: 'Site Reliability Engineering, chapter 22: Addressing Cascading Failures'
    url: https://sre.google/sre-book/addressing-cascading-failures/
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: aws-well-architected
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: REL07-BP04 Load test your workload'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel07-bp04.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: humble-farley-commit-stage
    publisher: Pearson / InformIT
    title: 'Jez Humble and David Farley: Continuous Delivery, chapter 5: The Commit Stage'
    url: https://www.informit.com/articles/article.aspx?p=1621865&seqNum=4
    accessed: "2026-12-24"
    license: All rights reserved
  - id: swe-google-ci
    publisher: Google / O'Reilly Media
    title: 'Software Engineering at Google, chapter 23: Continuous Integration'
    url: https://abseil.io/resources/swe-book/html/ch23.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: swe-google-testing-overview
    publisher: Google / O'Reilly Media
    title: 'Software Engineering at Google, chapter 11: Testing Overview'
    url: https://abseil.io/resources/swe-book/html/ch11.html
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: google-sre-testing
    publisher: Google / O'Reilly Media
    title: 'Site Reliability Engineering, chapter 17: Testing for Reliability'
    url: https://sre.google/sre-book/testing-reliability/
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: google-sre-handling-overload
    publisher: Google / O'Reilly Media
    title: 'Site Reliability Engineering, chapter 21: Handling Overload'
    url: https://sre.google/sre-book/handling-overload/
    accessed: "2026-12-23"
    license: CC BY-NC-ND 4.0
    section: Deciding to Retry
  - id: aws-qa-integration-tests
    publisher: Amazon Web Services
    title: 'AWS Well-Architected DevOps Guidance: [QA.FT.2] Validate system interactions and data flows with integration tests'
    url: https://docs.aws.amazon.com/wellarchitected/latest/devops-guidance/qa.ft.2-validate-system-interactions-and-data-flows-with-integration-tests.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-qa-performance-testing
    publisher: Amazon Web Services
    title: 'AWS Well-Architected DevOps Guidance: [QA.NT.2] Validate system reliability with performance testing'
    url: https://docs.aws.amazon.com/wellarchitected/latest/devops-guidance/qa.nt.2-validate-system-reliability-with-performance-testing.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-rel05-bp02
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: REL05-BP02 Throttle requests'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel05-bp02.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-rel05-bp03
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: REL05-BP03 Control and limit retry calls'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel05-bp03.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: aws-rel05-bp05
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework: REL05-BP05 Set client timeouts'
    url: https://docs.aws.amazon.com/wellarchitected/latest/framework/rel05-bp05.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: azure-bulkhead
    publisher: Microsoft
    title: 'Azure Architecture Center: Bulkhead pattern'
    url: https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead
    accessed: "2026-12-24"
    license: All rights reserved
  - id: mdn-retry-after
    publisher: MDN Web Docs (Mozilla)
    title: 'HTTP reference: Retry-After header'
    url: https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Retry-After
    accessed: "2026-12-24"
    license: CC BY-SA 2.5
---

# Pipeline tests and capacity limits

## In plain words

A deployment testing pyramid runs unit tests on every pushed change, targeted integration and post-deploy smoke checks on promoted builds, and periodic load tests to measure saturation ceilings, paired with runtime overload shedding to bound queues during traffic spikes. [src:swe-google-ci] [src:google-sre-testing] [src:aws-well-architected]

Unit tests exercise single functions or modules in isolation without external I/O or full-stack environments and therefore require fewer resources per test case, [src:swe-google-testing-overview] [src:google-sre-testing] integration tests check database queries and API contracts, [src:aws-qa-integration-tests] smoke tests confirm a freshly deployed environment answers critical health and checkout routes, [src:google-sre-testing] [src:humble-farley] and load or soak tests probe for memory leaks and thread-pool exhaustion under concurrency. [src:aws-qa-performance-testing] [src:google-sre-overload] Adding a permanent regression case to the automated pipeline after resolving a production bug checks that failure scenario on subsequent builds. [src:google-sre-testing]

Every service has a finite capacity ceiling. Past it, a service that queues all excess work sees queue depth and latency climb, and retries can amplify traffic into a retry storm. [src:google-sre-overload] [src:aws-rel05-bp03] Load testing probes that knee of the curve before peak traffic arrives, and overload controls (bounded queues, concurrency limits, rate limits, and returning HTTP 429 or 503 responses) reject excess work immediately rather than queueing requests in memory. [src:aws-well-architected] [src:google-sre-overload] [src:aws-rel05-bp02]

## Picture

```quarry-visual
caption: Put the bulk of automated checks in fast unit tests and reserve slower smoke and load runs for promoted builds. [src:swe-google-testing-overview] [src:swe-google-ci]
alt: 'Bar chart of illustrative automated test counts by pipeline tier: Unit at 400, Integ at 80, Smoke at 15, and Load at 4.'
text: The sample counts fall from 400 to 4. A test that needs a full environment usually costs more to run than a unit test, so a team keeps fewer of them. [src:swe-google-testing-overview]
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
  alt: 'Bar chart showing illustrative test counts by tier: Unit 400, Integ 80, Smoke 15, Load 4.'
```

![Bar chart showing illustrative test counts by tier: Unit 400, Integ 80, Smoke 15, Load 4.](./assets/diagrams/pipeline-testing-and-overload-shedding-picture-1.svg)

## Why it works

An inverted pyramid stuffed with brittle end-to-end UI tests can hold up a change for hours and fail at random, teaching engineers to ignore red builds. [src:swe-google-testing-overview] [src:swe-google-ci] Conversely, shipping without load tests leaves a team to learn only at a real peak at what demand a component fails, and an exhausted connection pool can stop a client's calls to every service that shares the pool. [src:aws-well-architected] [src:azure-bulkhead]

## The rule

Layer fast unit checks on every pushed change, [src:humble-farley-commit-stage] integration and smoke gates on staging deployments, [src:swe-google-ci] [src:humble-farley] and regular capacity tests against production-like limits, [src:aws-qa-performance-testing] while enforcing bounded queues and fast load shedding at runtime. [src:google-sre-overload]

## How to do it

1. Run deterministic unit tests on every pushed change with a strict time budget (under 5 minutes) to preserve fast developer feedback. [src:humble-farley-commit-stage] [src:swe-google-testing-overview]
2. Run contract/integration tests against containerized backing services (such as Postgres in Compose) and run read/write smoke probes immediately after staging deploys. [src:aws-qa-integration-tests] [src:humble-farley]
3. Execute automated load and soak tests against staging before major launches to record peak sustainable RPS and the latency knee. [src:aws-well-architected] [src:aws-qa-performance-testing]
4. Configure explicit request timeouts, connection-pool caps, [src:aws-rel05-bp05] [src:aws-well-architected] and HTTP 429/503 load shedding with Retry-After headers [src:mdn-retry-after] so excess traffic is rejected immediately rather than queued in memory during spikes. [src:google-sre-overload]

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
      on_limit_exceeded:
        status: 503
        header: "Retry-After: 2"
      client_retries:
        max_attempts: 2
        backoff: exponential_with_jitter
  stdin: ""
  output: |-
    Illustrative evaluation summary (declarative policy YAML only; produces no trace without a load runner and server runtime):
    - Sample 500 RPS run (p95=142ms, errors=0.001, mem_growth=1.2%) meets the stated capacity_gate thresholds
    - When a 900 RPS burst puts more than 200 requests in flight, the excess requests receive HTTP 503 with Retry-After: 2 instead of queuing unboundedly (actual served RPS, rejection latency, and recovery time depend on the server runtime)
  text: The gate runs before release and fails the build when a measured value passes its threshold. The policy runs in the live service, and its cap of two attempts means that a client adds at most one retry for each request.
```

## Trace

```quarry-trace
caption: Trace how four testing and overload defenses behave under normal commits and sudden traffic spikes.
columns:
- Mechanism
- When or where it runs
- Failure mode it detects or mitigates
rows:
- cells:
  - Unit + regression gate
  - Every push to a PR
  - Logic regressions reaching main
  text: The author hears of a failure while the change is fresh in mind, which can make its cause quicker to find. [src:swe-google-ci]
- cells:
  - Post-deploy smoke test
  - Staging and prod deploy
  - Broken configuration or missing routes after deployment
  text: Unit tests often replace outside services with mocks, so they can pass while the deployed configuration is wrong. [src:humble-farley] [src:google-sre-testing]
- cells:
  - Load / soak test
  - Scheduled or pre-release
  - Memory leaks and pool exhaustion
  text: A short run can miss a slow leak, so a soak test holds the load for longer than a test of peak load does. [src:aws-qa-performance-testing]
- cells:
  - Load shedding + jitter
  - Live production edge/app
  - Queue growth and retry storms
  text: The server limits the work it accepts, and the clients spread out the retries that its rejections cause. [src:google-sre-overload] [src:aws-rel05-bp02]
```

## The trap

Retrying failed requests immediately in a tight loop without exponential backoff and random jitter can turn a minor slowdown into a major one: many clients retry in lockstep, and even a cap of three attempts a request can nearly triple the requests to an already struggling backend. [src:aws-rel05-bp03] [src:google-sre-handling-overload] Always cap retry attempts and add randomized jitter. [src:aws-rel05-bp03]

## Quick checks

```quarry-quick
- id: cloud-and-devops/ci-cd-and-safe-releases/pipeline-testing-and-overload-shedding/qc-pyramid
  q: Why should a CI pipeline contain far more unit tests than end-to-end browser or full-stack load tests?
  a: Unit tests isolate single functions or modules without external I/O or full-stack environments, so each case requires fewer resources and CI can run many of them per change while reserving heavier end-to-end and load tests for critical workflows and capacity checks.
  why: Engineers wait for the commit checks on every change, so a gate can hold many cases only when each one is cheap to run.
  cite: swe-google-testing-overview
- id: cloud-and-devops/ci-cd-and-safe-releases/pipeline-testing-and-overload-shedding/qc-shedding
  q: When traffic temporarily doubles beyond a service's maximum capacity, why is rejecting excess requests immediately with HTTP 503 better than queuing all of them indefinitely?
  a: Returning HTTP 503 immediately rejects excess requests once concurrency or queue caps are reached rather than queueing those requests in memory, whereas unbounded queuing accumulates waiting work in memory until requests time out or memory is exhausted.
  why: The rejected client learns at once that it has to back off, and the accepted requests do not wait behind work that will time out anyway.
  cite: google-sre-overload
- id: cloud-and-devops/ci-cd-and-safe-releases/pipeline-testing-and-overload-shedding/qc-jitter
  q: Why do resilient client retry policies add random jitter to exponential backoff?
  a: Jitter spreads retries across time so thousands of clients do not hammer the recovering server in synchronized waves.
  why: Backoff alone sets how long each client waits, and clients that share the same schedule can return at the same moment.
  cite: google-sre-overload
```
