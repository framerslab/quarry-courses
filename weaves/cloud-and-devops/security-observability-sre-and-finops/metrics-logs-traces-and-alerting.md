---
id: "3301fd81-97b9-5945-a8c0-086510d3093b"
slug: metrics-logs-traces-and-alerting
title: Metrics, logs, traces and alerts
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/security-observability-sre-and-finops/metrics-logs-traces-and-alerting
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: otel-primer
    publisher: OpenTelemetry / CNCF
    title: 'OpenTelemetry Documentation: Observability Primer (Metrics, Logs, Traces)'
    url: https://opentelemetry.io/docs/concepts/observability-primer/
    accessed: "2026-12-09"
  - id: prometheus-types
    publisher: Prometheus / CNCF
    title: 'Prometheus Documentation: Metric Types and Naming Best Practices'
    url: https://prometheus.io/docs/concepts/metric_types/
    accessed: "2026-12-09"
  - id: google-sre-monitoring
    publisher: Google / O'Reilly Media
    title: 'Site Reliability Engineering: Monitoring Distributed Systems'
    url: https://sre.google/sre-book/monitoring-distributed-systems/
    accessed: "2026-12-09"
  - id: twelve-factor
    publisher: Twelve-Factor.net
    title: 'The Twelve-Factor App: Logs'
    url: https://12factor.net/
    accessed: "2026-12-09"
---

# Metrics, logs, traces and alerts

## In plain words

Observability correlates three telemetry pillars (numeric metrics, structured JSON logs, and distributed request traces) around the four golden signals, while symptom-based alerts target user-facing error or latency thresholds rather than noisy host-level causes. [src:otel-primer] [src:google-sre-monitoring]

Tracking the four golden signals (latency, traffic, errors, and saturation) exposes when a service approaches its capacity ceiling and begins shedding load. Prometheus-style metrics stay compact when label cardinality is bounded, using counters (monotonically increasing totals like http_requests_total), gauges (instant values like active_connections), and histograms (bucketed distributions that estimate upper-tail percentiles such as p95 and p99, whereas the mean measures the arithmetic average across all requests). [src:prometheus-types] [src:google-sre-monitoring]

Status-code metrics classify responses by HTTP code class (such as 4xx versus 5xx), structured JSON logs written to stdout under the Twelve-Factor logs rule record per-request event fields with a shared trace_id, and distributed trace spans record downstream hop timings under that same trace_id so queries link a metrics spike to matching trace spans and log lines. Keep unbounded identifiers (such as request_id or an opaque non-PII customer_id, subject to privacy and PII redaction rules) out of metric labels and record them only in structured logs or trace attributes. Page on-call engineers on user-facing symptoms (elevated 5xx errors or tail latency), not on cause-based noise like brief CPU spikes that affect zero requests. [src:otel-primer] [src:twelve-factor] [src:prometheus-types]

## Picture

```quarry-visual
caption: In this illustrative sample, tail latency (p99 at 340 ms) exceeds the 250 ms SLO while median latency (p50 at 28 ms) remains low. [src:google-sre-monitoring]
alt: 'Bar chart of illustrative sample HTTP latency percentiles in milliseconds: p50 at 28 ms, p90 at 65 ms, p95 at 110 ms, and p99 at 340 ms, with a solid horizontal threshold rule at 250 ms. [src:google-sre-monitoring] [src:prometheus-types]'
text: An average can obscure tail latency; this sample chart plots percentile values, with p99 at 340 ms above the 250 ms threshold while p50 stays at 28 ms. [src:prometheus-types] [src:google-sre-monitoring]
drawing:
  kind: vega_lite
  params:
    spec:
      title: Latency percentiles vs 250ms SLO
      data:
        values:
        - pct: p50
          ms: 28
        - pct: p90
          ms: 65
        - pct: p95
          ms: 110
        - pct: p99
          ms: 340
      layer:
      - mark: bar
        encoding:
          x:
            field: pct
            type: nominal
            title: Percentile
          "y":
            field: ms
            type: quantitative
            title: Latency (ms)
      - mark: rule
        data:
          values:
          - ms: 250
        encoding:
          "y":
            field: ms
            type: quantitative
  alt: Bar chart showing illustrative sample latency percentiles (p50 28 ms, p90 65 ms, p95 110 ms, p99 340 ms) with a solid horizontal SLO rule at 250 ms. [src:google-sre-monitoring]
```

![Bar chart showing illustrative sample latency percentiles (p50 28 ms, p90 65 ms, p95 110 ms, p99 340 ms) with a solid horizontal SLO rule at 250 ms.](./assets/diagrams/metrics-logs-traces-and-alerting-picture-1.svg)

## Why it works

Unstructured plain-text logs lack trace correlation across microservices, average latency masks painful timeouts affecting high-value requests, and cause-based paging (alerting every time one Pod hits 85 percent CPU) causes alert fatigue until on-call engineers miss real outages. [src:google-sre-monitoring] [src:otel-primer]

## The rule

Emit Prometheus counters, gauges, and histograms for the four golden signals (traffic, errors, saturation, and latency), write structured JSON logs to stdout carrying trace_id, propagate distributed trace context across services, and page strictly on actionable user-facing symptoms. [src:google-sre-monitoring] [src:otel-primer]

## How to do it

1. Instrument every HTTP boundary with metrics for latency (histogram), traffic (counter), errors (counter by status class), and saturation (gauge). [src:google-sre-monitoring]
2. Emit structured JSON logs to stdout with level, service, route, status, duration_ms, and trace_id, omitting passwords, tokens, and raw PII. [src:twelve-factor]
3. Propagate W3C traceparent headers across HTTP and queue hops via OpenTelemetry so distributed traces connect gateway, API, and DB spans. [src:otel-primer]
4. Audit every paging alert monthly: each page must map to user impact, link to a runbook, and be silenced or turned into a ticket if no immediate human action is needed. [src:google-sre-monitoring]

## Worked example

```quarry-example
- id: cloud-and-devops/security-observability-sre-and-finops/metrics-logs-traces-and-alerting/golden-signals-telemetry
  title: Correlated structured JSON log and PromQL golden-signal queries
  code: |-
    # 1. Structured JSON log written to stdout (32-hex-char W3C trace_id)
    {"ts":"2026-12-09T14:22:08Z","level":"error","service":"orders-api",
     "route":"/v1/checkout","status":503,"duration_ms":342,"trace_id":"4bf92f3577b34da6a3ce929d0e0e4736"}

    # 2. PromQL: 5m 5xx error ratio and estimated p99 latency for orders-api
    # Error rate:
    sum(rate(http_requests_total{service="orders-api",status=~"5.."}[5m]))
      / sum(rate(http_requests_total{service="orders-api"}[5m]))
    # p99 latency:
    histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket{service="orders-api"}[5m])))
  stdin: ""
  output: |-
    Hand-written walkthrough (these static log and PromQL snippets emit no output without live metric samples, alert rules, or trace spans): [src:otel-primer] [src:prometheus-types]
    - With suitable metric samples, the two PromQL expressions compute a five-minute 5xx error ratio and estimate p99 latency for orders-api
    - A separate alerting rule evaluates the threshold; an explicit for: duration is optional because the alert expression itself can test for a sustained condition
    - Querying trace_id=4bf92f3577b34da6a3ce929d0e0e4736 correlates the JSON log entry with distributed trace spans sharing that trace ID
  text: 'With suitable metric samples, the two PromQL expressions compute a five-minute 5xx error ratio and estimate p99 latency for orders-api using bounded metric labels, while the shared 32-hex-character trace_id correlates the structured JSON log entry with spans sharing that ID; alerting rules are configured separately, with an optional for: duration or a sustained condition in the expression itself. [src:otel-primer] [src:prometheus-types]'
```

## Trace

```quarry-trace
caption: Match each observability pillar and metric type to the question it answers best. [src:otel-primer] [src:prometheus-types]
columns:
- Telemetry signal
- Cardinality / cost
- Primary debugging role
rows:
- cells:
  - Metrics (Counter/Hist)
  - Compact when label cardinality is bounded
  - Real-time dashboards and alerting
  text: Compact when label cardinality is bounded. Storage grows with the number of time series. [src:prometheus-types]
- cells:
  - Structured logs (JSON)
  - High detail, higher storage
  - Exact event context and error payloads
  text: Structured fields such as trace_id, route, and status can be filtered directly by key. [src:otel-primer]
- cells:
  - Distributed traces
  - Sampled request trees
  - Pinpointing which downstream hop is slow
  text: Shows parent-child spans across gateways, APIs, and queries. [src:otel-primer]
- cells:
  - High-cardinality labels
  - Explodes time-series RAM
  - NEVER put user_id or order_id in metrics
  text: Keep unique IDs in logs and trace attributes, never metric labels. [src:prometheus-types]
```

## The trap

Adding unbounded high-cardinality labels such as user_id, request_id, or full URL paths with IDs to Prometheus metrics creates millions of separate time series and crashes the monitoring server with out-of-memory errors. Keep metric labels bounded (service, route template, status class) and place high-cardinality IDs in structured logs and trace spans. [src:prometheus-types]

## Quick checks

```quarry-quick
- id: cloud-and-devops/security-observability-sre-and-finops/metrics-logs-traces-and-alerting/qc-p99-vs-avg
  q: Why do SRE dashboards monitor p95 and p99 latency histograms instead of mean (average) response time?
  a: Fast responses dominate the mean, hiding severe slowdowns experienced by the slowest 1 to 5 percent of requests (often the most complex or high-value user actions).
  why: Histograms sum bucket counts across replicas and estimate tail quantiles from the aggregated distribution.
  cite: google-sre-monitoring
- id: cloud-and-devops/security-observability-sre-and-finops/metrics-logs-traces-and-alerting/qc-symptom-alert
  q: Why should paging alerts fire on user-facing symptoms like elevated 5xx error rates rather than high CPU on one container?
  a: A brief CPU spike can finish without causing user-facing errors or latency breaches, so cause-based pages create noise and alert fatigue, whereas symptom-based alerts (such as elevated 5xx rates, tail latency breaches, or sustained error-budget burn) fire on user-impacting behavior.
  why: Symptom-based alerts tie paging thresholds directly to user-visible error rates or tail latency.
  cite: google-sre-monitoring
- id: cloud-and-devops/security-observability-sre-and-finops/metrics-logs-traces-and-alerting/qc-cardinality
  q: Why should an opaque non-PII identifier such as request_id or customer_id go into structured JSON logs and trace spans (under privacy controls) instead of as a Prometheus metric label?
  a: Each unique label value creates a new time series in memory, so unbounded IDs cause cardinality explosion that overwhelms the metrics backend.
  why: Metrics require low-cardinality bounded dimensions; logs and traces store per-request identifiers outside time-series indexes.
  cite: prometheus-types
```
