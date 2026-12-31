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
    title: 'The Twelve-Factor App: XI. Logs'
    url: https://12factor.net/logs
    accessed: "2026-12-23"
    license: All rights reserved
  - id: otel-context
    publisher: Cloud Native Computing Foundation (CNCF)
    title: 'OpenTelemetry Documentation: Context propagation'
    url: https://opentelemetry.io/docs/concepts/context-propagation/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: otel-traces
    publisher: Cloud Native Computing Foundation (CNCF)
    title: 'OpenTelemetry Documentation: Traces'
    url: https://opentelemetry.io/docs/concepts/signals/traces/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: w3c-trace-context
    publisher: World Wide Web Consortium (W3C)
    title: Trace Context, W3C Recommendation
    url: https://www.w3.org/TR/trace-context/
    accessed: "2026-12-24"
    license: W3C Software and Document License
  - id: prometheus-naming
    publisher: Prometheus Authors
    title: 'Prometheus documentation: Metric and label naming'
    url: https://prometheus.io/docs/practices/naming/
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: prometheus-histograms
    publisher: Prometheus Authors
    title: 'Prometheus documentation: Histograms and summaries'
    url: https://prometheus.io/docs/practices/histograms/
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: prometheus-query-examples
    publisher: Prometheus Authors
    title: 'Prometheus documentation: Query examples'
    url: https://prometheus.io/docs/prometheus/latest/querying/examples/
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: prometheus-alerting-rules
    publisher: Prometheus Authors
    title: 'Prometheus documentation: Alerting rules'
    url: https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: cloudflare-prometheus
    publisher: Cloudflare
    title: 'The Cloudflare Blog: How Cloudflare runs Prometheus at scale'
    url: https://blog.cloudflare.com/how-cloudflare-runs-prometheus-at-scale/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: google-sre-workbook-monitoring
    publisher: Google / O'Reilly Media
    title: 'The Site Reliability Workbook, chapter 4: Monitoring'
    url: https://sre.google/workbook/monitoring/
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: google-sre-workbook-on-call
    publisher: Google / O'Reilly Media
    title: 'The Site Reliability Workbook, chapter 8: On-Call'
    url: https://sre.google/workbook/on-call/
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: google-sre-overload
    publisher: Google / O'Reilly Media
    title: 'Site Reliability Engineering, chapter 22: Addressing Cascading Failures'
    url: https://sre.google/sre-book/addressing-cascading-failures/
    accessed: "2026-12-24"
    license: CC BY-NC-ND 4.0
  - id: gcp-structured-logging
    publisher: Google Cloud
    title: 'Cloud Logging documentation: Structured logging'
    url: https://docs.cloud.google.com/logging/docs/structured-logging
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: gcp-log-entry
    publisher: Google Cloud
    title: 'Cloud Logging API reference: LogEntry'
    url: https://docs.cloud.google.com/logging/docs/reference/v2/rest/v2/LogEntry#HttpRequest
    accessed: "2026-12-25"
    license: CC BY 4.0
    section: HttpRequest
  - id: owasp-logging
    publisher: OWASP Foundation
    title: OWASP Logging Cheat Sheet
    url: https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: amazon-dynamo-paper
    publisher: Association for Computing Machinery (ACM)
    title: 'Dynamo: Amazon''s Highly Available Key-value Store (SOSP 2007)'
    url: https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf
    accessed: "2026-12-24"
    license: All rights reserved
  - id: prometheus-operators
    publisher: Prometheus Authors
    title: 'Prometheus documentation: Operators'
    url: https://prometheus.io/docs/prometheus/latest/querying/operators/
    accessed: "2026-12-28"
    license: Apache-2.0
    section: Logical/set binary operators
---

# Metrics, logs, traces and alerts

## In plain words

Observability correlates three telemetry pillars (numeric metrics, structured JSON logs, and distributed request traces) around the four golden signals, [src:otel-primer] [src:otel-context] [src:google-sre-monitoring] while symptom-based alerts target user-facing error or latency thresholds rather than noisy host-level causes. [src:google-sre-monitoring]

Tracking the four golden signals (latency, traffic, errors, and saturation) exposes when a service approaches its capacity ceiling and begins shedding load. [src:google-sre-monitoring] [src:google-sre-overload] Prometheus-style metrics stay compact when label cardinality is bounded, using counters (monotonically increasing totals like http_requests_total), [src:prometheus-naming] [src:prometheus-types] gauges (instant values like active_connections), and histograms (bucketed distributions that estimate upper-tail percentiles such as p95 and p99, whereas the mean measures the arithmetic average across all requests). [src:prometheus-types] [src:prometheus-histograms] [src:google-sre-workbook-monitoring]

Status-code metrics classify responses by HTTP code class (such as 4xx versus 5xx), [src:prometheus-query-examples] [src:google-sre-workbook-monitoring] structured JSON logs written to stdout under the Twelve-Factor logs rule record per-request event fields with a shared trace_id, [src:twelve-factor] [src:gcp-structured-logging] [src:otel-context] and distributed trace spans record downstream hop timings under that same trace_id so an engineer can go from a metrics spike to the logs of that service and time, and from there follow one trace_id to its trace, if that request was sampled and stored. [src:otel-traces] [src:otel-context] Keep unbounded identifiers (such as request_id or an opaque non-PII customer_id, subject to privacy and PII redaction rules) out of metric labels and record them only in structured logs or trace attributes. [src:prometheus-naming] [src:otel-traces] [src:owasp-logging] Page on-call engineers on user-facing symptoms (elevated 5xx errors or tail latency), not on cause-based noise like brief CPU spikes that affect zero requests. [src:google-sre-monitoring]

## Picture

```quarry-visual
caption: In this illustrative sample, tail latency (p99 at 340 ms) exceeds the 250 ms SLO while median latency (p50 at 28 ms) remains low.
alt: 'Bar chart of illustrative sample HTTP latency percentiles in milliseconds: p50 at 28 ms, p90 at 65 ms, p95 at 110 ms, and p99 at 340 ms, with a solid horizontal threshold rule at 250 ms.'
text: An average can obscure tail latency; [src:google-sre-monitoring] this sample chart plots percentile values, with p99 at 340 ms above the 250 ms threshold while p50 stays at 28 ms.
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
  alt: Bar chart showing illustrative sample latency percentiles (p50 28 ms, p90 65 ms, p95 110 ms, p99 340 ms) with a solid horizontal SLO rule at 250 ms.
```

![Bar chart showing illustrative sample latency percentiles (p50 28 ms, p90 65 ms, p95 110 ms, p99 340 ms) with a solid horizontal SLO rule at 250 ms.](./assets/diagrams/metrics-logs-traces-and-alerting-picture-1.svg)

## Why it works

Plain-text logs make correlation across microservices harder, because each service's format has to be parsed to find a trace ID, [src:otel-primer] [src:gcp-structured-logging] average latency hides slow responses that hit important customers, [src:google-sre-monitoring] [src:amazon-dynamo-paper] and cause-based paging (alerting every time one Pod hits 85 percent CPU) can cause alert fatigue, so that on-call engineers miss a real outage. [src:google-sre-monitoring]

## The rule

Emit Prometheus counters, gauges, and histograms for the four golden signals (traffic, errors, saturation, and latency), [src:google-sre-monitoring] [src:prometheus-types] write structured JSON logs to stdout carrying trace_id, [src:twelve-factor] [src:gcp-structured-logging] propagate distributed trace context across services, [src:otel-context] and page strictly on actionable user-facing symptoms. [src:google-sre-monitoring]

## How to do it

1. Instrument every HTTP boundary with metrics for latency (histogram), traffic (counter), errors (counter by status class), and saturation (gauge). [src:google-sre-monitoring] [src:prometheus-types] [src:google-sre-workbook-monitoring]
2. Emit structured JSON logs to stdout [src:twelve-factor] [src:gcp-structured-logging] with level, service, route, status, duration_ms, and trace_id, omitting passwords, tokens, and raw PII. [src:owasp-logging] [src:gcp-log-entry]
3. Propagate W3C traceparent headers across HTTP and queue hops via OpenTelemetry so distributed traces connect gateway, API, and DB spans. [src:otel-context] [src:w3c-trace-context] [src:otel-primer]
4. Audit every paging alert monthly: each page must map to user impact, link to a runbook, and be silenced or turned into a ticket if no immediate human action is needed. [src:google-sre-monitoring] [src:prometheus-alerting-rules] [src:google-sre-workbook-on-call]

## Worked example

```quarry-example
- id: cloud-and-devops/security-observability-sre-and-finops/metrics-logs-traces-and-alerting/golden-signals-telemetry
  title: Correlated structured JSON log and PromQL golden-signal queries
  code: |-
    # 1. Structured JSON log written to stdout (32-hex-char W3C trace_id)
    {"ts":"2026-12-09T14:22:08Z","level":"error","service":"orders-api","route":"/v1/checkout","status":503,"duration_ms":342,"trace_id":"4bf92f3577b34da6a3ce929d0e0e4736"}

    # 2. PromQL: 5m 5xx error ratio and estimated p99 latency for orders-api
    # Error rate:
    (sum(rate(http_requests_total{service="orders-api",status=~"5.."}[5m])) or vector(0))
      / sum(rate(http_requests_total{service="orders-api"}[5m]))
    # p99 latency:
    histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket{service="orders-api"}[5m])))
  stdin: ""
  output: |-
    Hand-written walkthrough (these static log and PromQL snippets emit no output without live metric samples, alert rules, or trace spans):
    - With suitable metric samples, the two PromQL expressions compute a five-minute 5xx error ratio and estimate p99 latency for orders-api
    - A separate alerting rule evaluates the threshold; an explicit for: duration is optional because the alert expression itself can test for a sustained condition
    - Querying trace_id=4bf92f3577b34da6a3ce929d0e0e4736 correlates the JSON log entry with distributed trace spans sharing that trace ID
  text: This example shows a log line and two of the four signals, errors and latency. Traffic, saturation, trace propagation, and paging rules need their own setup. The first query divides 5xx responses by all responses. While the service has traffic, or vector(0) gives a ratio of 0 instead of an empty result when no 5xx series exists. [src:prometheus-operators] A 0 can also hide a new 5xx series that has too few samples for rate(). The second reads the le buckets, so its precision depends on where the bucket boundaries lie. [src:prometheus-histograms] The trace_id is the 32-hex-digit trace ID that the W3C traceparent header carries. [src:w3c-trace-context]
```

## Trace

```quarry-trace
caption: Match each telemetry signal to the question it answers best, and see what one labeling habit costs.
columns:
- Signal or labeling practice
- Cardinality / cost
- Primary debugging role
rows:
- cells:
  - Metrics (Counter/Hist)
  - Compact when label cardinality is bounded
  - Real-time dashboards and alerting
  text: Storage grows with the number of time series. [src:prometheus-naming]
- cells:
  - Structured logs (JSON)
  - High detail, higher storage
  - Exact event context and error payloads
  text: Structured fields such as trace_id, route, and status can be filtered directly by key. [src:gcp-structured-logging]
- cells:
  - Distributed traces
  - Sampled request trees
  - Pinpointing which downstream hop is slow
  text: Each span records when it began and ended, so a long child span points to the slow hop. [src:otel-primer] [src:otel-traces]
- cells:
  - High-cardinality labels
  - Explodes time-series RAM
  - Avoid user_id or order_id as metric labels
  text: Logs and trace attributes are the place for unique IDs. [src:prometheus-naming] [src:google-sre-workbook-monitoring] [src:otel-traces]
```

## The trap

Adding unbounded high-cardinality labels such as user_id, request_id, or full URL paths with IDs to Prometheus metrics can create millions of separate time series and crash the monitoring server with out-of-memory errors. [src:prometheus-naming] [src:cloudflare-prometheus] Keep metric labels bounded (service, route template, status class) and place high-cardinality IDs in structured logs and trace spans. [src:google-sre-workbook-monitoring] [src:otel-traces]

## Quick checks

```quarry-quick
- id: cloud-and-devops/security-observability-sre-and-finops/metrics-logs-traces-and-alerting/qc-p99-vs-avg
  q: Why do SRE dashboards monitor p95 and p99 latency histograms instead of mean (average) response time?
  a: The mean folds every request into one number, so it can hide how slow the slowest 1 to 5 percent of requests are, and those can belong to some of the most important customers.
  why: Histograms sum bucket counts across replicas and estimate tail quantiles from the aggregated distribution.
  cite: google-sre-monitoring
- id: cloud-and-devops/security-observability-sre-and-finops/metrics-logs-traces-and-alerting/qc-symptom-alert
  q: Why should paging alerts fire on user-facing symptoms like elevated 5xx error rates rather than high CPU on one container?
  a: A brief CPU spike can finish without causing user-facing errors or latency breaches, so cause-based pages create noise and alert fatigue, whereas symptom-based alerts (such as elevated 5xx rates, tail latency breaches, or sustained error-budget burn) fire on user-impacting behavior.
  why: A team that is paged for noise learns to ignore pages, including the one that matters.
  cite: google-sre-monitoring
- id: cloud-and-devops/security-observability-sre-and-finops/metrics-logs-traces-and-alerting/qc-cardinality
  q: Why should an opaque non-PII identifier such as request_id or customer_id go into structured JSON logs and trace spans (under privacy controls) instead of as a Prometheus metric label?
  a: Each new combination of label values creates a new time series in memory, so unbounded IDs can cause a cardinality explosion that overwhelms the metrics backend.
  why: Metrics require low-cardinality bounded dimensions; logs and traces store per-request identifiers outside time-series indexes.
  cite: prometheus-naming
```
