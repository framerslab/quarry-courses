---
id: "16f64156-1e7f-55df-bc43-86dbe8731140"
slug: overview
title: Security, observability, and scaling
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: backend-development/security-observability-and-scaling
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - api-security-and-testing-pyramids
  - logs-metrics-traces-and-tail-latency
  - twelve-factor-config-and-shutdown
  - scaling-replication-and-resilience
---

# Security, observability, and scaling

## The story

Guard APIs with DTO allowlists and SSRF egress checks, verify routes with real-database integration and OpenAPI contract tests, instrument structured logs, metrics, and traces around tail latency, ship Twelve-Factor services with bounded SIGTERM drains, and apply read replicas, sharding, and circuit breakers.

## Vocabulary

```quarry-vocab
- id: ssrf
  term: SSRF
  plain: 'Server-Side Request Forgery: tricking a backend into sending a request to a destination that the attacker picks, such as a private network address or a cloud metadata service.'
- id: mass-assignment
  term: Mass assignment
  plain: Binding raw request JSON directly onto a database model so callers overwrite restricted fields such as role, verified, or balance.
- id: tail-latency
  term: Tail latency (p95 / p99)
  plain: The upper end of a response-time distribution, capturing the slowest responses experienced by callers rather than the median or mean.
- id: graceful-shutdown
  term: Graceful shutdown
  plain: Handling SIGTERM by failing readiness checks, stopping new connections, finishing in-flight requests, and closing pools before exiting.
- id: circuit-breaker
  term: Circuit breaker
  plain: A resilience state machine (Closed, Open, Half-Open) that fails fast when an upstream dependency is down instead of stalling every worker.
```
