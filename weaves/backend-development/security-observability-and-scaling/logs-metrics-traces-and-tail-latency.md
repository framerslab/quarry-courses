---
id: e829840e-9be4-5f7a-b426-4631d54d7583
slug: logs-metrics-traces-and-tail-latency
title: Logs, metrics, traces, tail latency
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: backend-development/security-observability-and-scaling/logs-metrics-traces-and-tail-latency
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: otel-docs
    publisher: Cloud Native Computing Foundation (CNCF)
    title: 'OpenTelemetry Documentation: Metrics'
    url: https://opentelemetry.io/docs/concepts/signals/metrics/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: twelve-factor
    publisher: Twelve-Factor.net
    title: 'The Twelve-Factor App: XI. Logs'
    url: https://12factor.net/logs
    accessed: "2026-12-09"
  - id: otel-logs
    publisher: Cloud Native Computing Foundation (CNCF)
    title: 'OpenTelemetry Documentation: Logs'
    url: https://opentelemetry.io/docs/concepts/signals/logs/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: otel-context-propagation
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
  - id: otel-sampling
    publisher: Cloud Native Computing Foundation (CNCF)
    title: 'OpenTelemetry Documentation: Sampling'
    url: https://opentelemetry.io/docs/concepts/sampling/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: otel-pg-instrumentation
    publisher: Cloud Native Computing Foundation (CNCF)
    title: OpenTelemetry instrumentation for pg and pg-pool (README)
    url: https://github.com/open-telemetry/opentelemetry-js-contrib/blob/main/packages/instrumentation-pg/README.md
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: systemd-journald
    publisher: systemd
    title: 'systemd manual pages: systemd-journald.service'
    url: https://www.freedesktop.org/software/systemd/man/latest/systemd-journald.service.html
    accessed: "2026-12-24"
    license: All rights reserved
    section: Stream logging
  - id: aws-instrumentation
    publisher: Amazon Web Services
    title: 'Amazon Builders'' Library: Instrumenting distributed systems for operational visibility'
    url: https://builder.aws.com/content/3EuxPBdIiiUhB5IK47p3O3fxhy7/instrumenting-distributed-systems-for-operational-visibility
    accessed: "2026-12-24"
    license: All rights reserved
  - id: pino-redaction
    publisher: Pino
    title: 'Pino documentation: Redaction'
    url: https://github.com/pinojs/pino/blob/main/docs/redaction.md
    accessed: "2026-12-24"
    license: MIT
  - id: owasp-logging
    publisher: OWASP Foundation
    title: OWASP Logging Cheat Sheet
    url: https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: Data to exclude
  - id: grafana-red
    publisher: Grafana Labs
    title: 'Grafana documentation: Grafana dashboard best practices'
    url: https://grafana.com/docs/grafana/latest/visualizations/dashboards/build-dashboards/best-practices/
    accessed: "2026-12-24"
    license: All rights reserved
    section: RED method
  - id: google-sre-monitoring
    publisher: Google
    title: 'Site Reliability Engineering, chapter 6: Monitoring Distributed Systems'
    url: https://sre.google/sre-book/monitoring-distributed-systems/
    accessed: "2026-12-23"
    license: CC BY-NC-ND 4.0
    section: Worrying About Your Tail
  - id: tail-at-scale
    publisher: Communications of the ACM
    title: 'Jeffrey Dean & Luiz André Barroso: The Tail at Scale'
    url: https://www.barroso.org/publications/TheTailAtScale.pdf
    accessed: "2026-12-24"
    license: All rights reserved
  - id: prometheus-histograms
    publisher: Prometheus Authors
    title: 'Prometheus documentation: Histograms and summaries'
    url: https://prometheus.io/docs/practices/histograms/
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: prometheus-instrumentation
    publisher: Prometheus Authors
    title: 'Prometheus documentation: Instrumentation'
    url: https://prometheus.io/docs/practices/instrumentation/
    accessed: "2026-12-24"
    license: Apache-2.0
    section: Do not overuse labels
---

# Logs, metrics, traces, tail latency

## In plain words

Production debugging rests on three complementary telemetry signals: **structured logs** (discrete JSON event records) [src:otel-logs] [src:otel-context-propagation], **metrics** (aggregated counters and histograms for dashboards and alerts) [src:otel-docs] [src:google-sre-monitoring], and **distributed traces** (timed parent-child spans linked across services by a W3C `traceparent` header). [src:otel-traces] [src:otel-context-propagation] Writing application logs as an event stream to standard output (formatted as JSON by your chosen logger) leaves routing and retention to a collector that the deployment runs, such as `systemd` `journald` or a central log aggregator, instead of per-app log rotation files. [src:twelve-factor] [src:systemd-journald]

Put the `request_id` that the entry middleware assigned on every log record, so that you can find all the lines of one failing request. [src:aws-instrumentation] Route logs through one typed logging module (such as `pino` in Node.js) configured with redaction rules for `authorization`, `cookie`, `password`, and API keys [src:pino-redaction] [src:owasp-logging], and track the **RED metrics** on every route: **Rate** (requests/sec), **Errors** (`5xx` rate), and **Duration** (histogram percentiles). [src:grafana-red]

Averages hide tail spikes: for example, an endpoint with a `35 ms` mean can have a **p99 latency** of `420 ms`: about 99% of its calls finish within that time, and the slowest ones can take longer. Suppose 1 in 100 calls is slow and a web page waits for 15 to 20 independent parallel calls before it renders: then roughly 14% to 18% of page loads are slow (`1 - 0.99^15 ≈ 14%`, `1 - 0.99^20 ≈ 18%`). [src:google-sre-monitoring] [src:tail-at-scale] Duration histograms let you estimate p95 and p99, while trace spans record per-hop timings across connection-pool queuing, SQL queries, and upstream calls. [src:prometheus-histograms] [src:otel-traces] [src:otel-pg-instrumentation]

## Picture

```quarry-visual
caption: 'Illustrative latency percentiles: p50 is 18 ms while p99 reaches 420 ms, showing why averages hide tail latency. [src:google-sre-monitoring]'
alt: Bar chart of illustrative API response latency across percentiles (p50, p90, p95, p99), where the bars stay low through the median and rise sharply at the p99 tail.
drawing:
  kind: vega_lite
  params:
    spec:
      title: API latency percentiles (ms)
      data:
        values:
        - pct: p50
          ms: 18
        - pct: p90
          ms: 45
        - pct: p95
          ms: 110
        - pct: p99
          ms: 420
      mark: bar
      encoding:
        x:
          field: pct
          type: nominal
          title: Percentile
        "y":
          field: ms
          type: quantitative
          title: Latency (ms)
  alt: Vega-Lite bar chart of illustrative response latency across p50, p90, p95, and p99 showing a steep increase at the p99 tail.
```

![Vega-Lite bar chart of illustrative response latency across p50, p90, p95, and p99 showing a steep increase at the p99 tail.](./assets/diagrams/logs-metrics-traces-and-tail-latency-picture-1.svg)

## Why it works

When an incident hits at 3 a.m., unformatted `console.log("failed")` lines without `request_id`, route templates, or percentile histograms force engineers to search raw text manually. [src:otel-logs] Correlated structured logs, low-cardinality metrics, and trace spans provide direct visibility into failing requests and slow hops. [src:otel-logs] [src:otel-traces] [src:aws-instrumentation]

## The rule

Emit single-line JSON logs to `stdout` through one redacting logger carrying `request_id` and `trace_id` [src:twelve-factor] [src:pino-redaction] [src:aws-instrumentation]; measure RED metrics with low-cardinality labels (`route`, `status_class`) [src:grafana-red] [src:otel-docs]; and alert on error rate and p95/p99 latency rather than means. [src:grafana-red] [src:google-sre-monitoring]

## How to do it

1. Configure the exact redaction path of every secret field (`req.headers.authorization`, `req.headers.cookie`, `req.body.password`, `req.body.token`) inside your shared logger so those fields are masked before emission. Test it with a sample record, because a field at a path you did not list is logged as it is. [src:pino-redaction]
2. Record one canonical completion log per request with `request_id`, `trace_id`, `method`, normalized `route` (`/v1/orders/:id`), `status`, and `duration_ms`. [src:aws-instrumentation]
3. Label Prometheus or OpenTelemetry metrics with low-cardinality dimensions (`route` template, `method`, `status_class`); avoid putting `user_id` or raw URLs in metric labels. [src:otel-docs] [src:prometheus-instrumentation]
4. Send the W3C `traceparent` header on HTTP and queue calls between your own services (leave it off calls to hosts you do not trust), and have each receiving service or worker extract it and start its span from it, so distributed spans stitch into one waterfall. [src:otel-context-propagation]
5. Track latency with histogram buckets (combining matching bucket boundaries across pods to estimate fleet-wide p50, p95, and p99) instead of relying on arithmetic averages. [src:prometheus-histograms] [src:google-sre-monitoring]

## Worked example

```quarry-example
- id: backend-development/security-observability-and-scaling/logs-metrics-traces-and-tail-latency/redact-and-percentile
  title: Emit redacted JSON logs with correlation IDs and compute p50 vs p99 latency
  code: |
    const SECRET_KEYS = new Set(["authorization", "cookie", "password", "token", "api_key"]);

    function redact(value) {
      if (Array.isArray(value)) return value.map(redact);
      if (value === null || typeof value !== "object") return value;
      const out = {};
      for (const [k, v] of Object.entries(value)) {
        out[k] = SECRET_KEYS.has(k.toLowerCase()) ? "[REDACTED]" : redact(v);
      }
      return out;
    }

    function nearestRank(sorted, p) {
      const idx = Math.ceil((p / 100) * sorted.length) - 1;
      return sorted[Math.max(0, Math.min(sorted.length - 1, idx))];
    }

    const logLine = redact({
      request_id: "req-9",
      trace_id: "4bf92f3577b34da6a3ce929d0e0e4736",
      route: "/v1/orders/:id",
      authorization: "Bearer s3cr3t",
      duration_ms: 420
    });
    const latencies = [12, 14, 15, 16, 18, 20, 22, 28, 45, 110, 420];
    console.log(JSON.stringify(logLine));
    console.log(`p50=${nearestRank(latencies, 50)}ms p90=${nearestRank(latencies, 90)}ms p99=${nearestRank(latencies, 99)}ms`);
  stdin: ""
  output: |
    {"request_id":"req-9","trace_id":"4bf92f3577b34da6a3ce929d0e0e4736","route":"/v1/orders/:id","authorization":"[REDACTED]","duration_ms":420}
    p50=20ms p90=110ms p99=420ms
  text: The logger masks `authorization`, and would mask a listed key at any depth, before emitting a single valid JSON line carrying both `request_id` and `trace_id`, and the 11-sample sorted latency array shows a `420 ms` nearest-rank p99 tail even though the median (`p50`) is `20 ms`.
```

## Trace

```quarry-trace
caption: Match each observability pillar to its primary operational question
columns:
- Signal
- Best for
- How to handle the data
rows:
- cells:
  - Structured logs
  - Exact context of one failing `request_id`
  - High cardinality OK (`user_id`, `order_id`), redact secrets.
  text: Put the `trace_id` on the line as well, so you can jump from the log record to the matching trace. [src:otel-logs]
- cells:
  - RED metrics
  - Real-time alerts, dashboards, SLO burn rate
  - Strictly low cardinality (`route`, `method`, `status_class`).
  text: Each combination of label values is a time series of its own, so one label with a value per user multiplies the series. [src:prometheus-instrumentation]
- cells:
  - Distributed traces
  - Which hop (DB, Redis, API) caused a slow p99
  - Sample a small baseline fraction of healthy traffic while retaining error and slow traces.
  text: 'When a trace starts, nobody knows whether it will be slow or hold an error, so this choice needs tail sampling: the spans are collected first, and then the trace is kept or dropped. [src:otel-sampling]'
- cells:
  - Histograms (p95/p99)
  - Spotting tail spikes invisible in mean latency
  - Combine histogram buckets using matching boundaries across pods.
  text: 'The fleet''s mean is the mean of the pod means, weighted by their request counts. Percentiles do not combine that way: add up the bucket counts of all pods first, then estimate the percentile. [src:prometheus-histograms]'
```

## The trap

Adding `user_id` or raw URL paths (`/v1/orders/984123`) as Prometheus metric labels causes unbounded time-series growth (**cardinality explosion**) that can exhaust memory, since every extra label set costs the metrics server RAM, CPU, disk, and network. [src:otel-docs] [src:prometheus-instrumentation] Likewise, logging entire `req.headers` or `req.body` objects unredacted leaks JWTs, session cookies, and passwords straight into shared log storage. [src:owasp-logging]

## Quick checks

```quarry-quick
- id: backend-development/security-observability-and-scaling/logs-metrics-traces-and-tail-latency/qc-metric-cardinality
  q: Why must you label HTTP duration metrics by route template (`/v1/users/:id`) instead of the raw request URL (`/v1/users/84920`)?
  a: Raw URLs have unbounded cardinality, creating a distinct metric series per ID that can exhaust monitoring memory and break route-level aggregation.
  why: Each distinct combination of label values creates another time series, so a label with one value per user multiplies them. Put such IDs in logs and trace attributes instead.
  cite: otel-docs
- id: backend-development/security-observability-and-scaling/logs-metrics-traces-and-tail-latency/qc-tail-amplification
  q: A checkout page waits for 10 independent parallel backend calls to render, and each call has a 5% slow tail (`p95`). Roughly what share of page loads hit the slow tail (`1 - 0.95^10`), and which telemetry signal isolates which downstream hop caused it?
  a: Roughly 40% of page loads (`1 - 0.95^10 ≈ 40%`) hit the slow tail because rendering waits for the slowest call. Inspect distributed traces (linked by W3C `traceparent`) to see which downstream hop (SQL, Redis, or upstream API) contributed the latency.
  why: All 10 independent calls must finish outside the 5% slow tail (`0.95^10 ≈ 60%`) for the page to stay fast, so fan-out turns a 5% per-call tail into roughly a 40% slow-page rate (`1 - 0.95^10 ≈ 40%`); unlike aggregate route histograms, a trace waterfall aligns parent and child spans on one timeline to pinpoint which dependency held up that specific request.
  cite: tail-at-scale
- id: backend-development/security-observability-and-scaling/logs-metrics-traces-and-tail-latency/qc-stdout-logs
  q: A service migrates from one VM to 12 ephemeral containers; previously it wrote rotated `.log` files to local disk and dumped raw `req.headers` on errors. What two logging changes should the team make, and what failure does each change prevent?
  a: Emit structured JSON event streams to `stdout` and run a collector (`systemd`/`journald` or a central aggregator) that keeps the logs outside the ephemeral containers, and route logging through one typed logger configured with redaction paths (`authorization`, `cookie`, `password`, API tokens) that mask those fields before emission.
  why: Ephemeral containers discard local disk state on replacement, and unredacted header dumps expose bearer tokens and session cookies to anyone querying centralized logs.
  cite: twelve-factor
```
