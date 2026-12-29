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
    title: 'OpenTelemetry Documentation: Logs, Metrics, Traces, and W3C Context Propagation'
    url: https://opentelemetry.io/docs/concepts/signals/
    accessed: "2026-12-09"
  - id: twelve-factor
    publisher: Twelve-Factor.net
    title: 'The Twelve-Factor App: XI. Logs'
    url: https://12factor.net/logs
    accessed: "2026-12-09"
  - id: kleppmann-ddia
    publisher: O'Reilly Media
    title: 'Martin Kleppmann: Designing Data-Intensive Applications (Tail Latency & Percentiles)'
    url: https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/
    accessed: "2026-12-09"
---

# Logs, metrics, traces, tail latency

## In plain words

Production debugging rests on three complementary telemetry signals: **structured logs** (discrete JSON event records), **metrics** (aggregated counters and histograms for dashboards and alerts), and **distributed traces** (timed parent-child spans linked across services by a W3C `traceparent` header). Writing application logs as an event stream to standard output (formatted as JSON by your chosen logger) hands routing and retention to host collectors such as `systemd` `journald` and centralized log aggregators instead of managing per-app log rotation files. [src:twelve-factor] [src:otel-docs]

Every structured log record carries the `request_id` assigned by entry middleware so engineers can correlate log lines for a failing request across layers. Route logs through one typed logging module (such as `pino` in Node.js) configured with redaction rules for `authorization`, `cookie`, `password`, and API keys, and track the **RED metrics** on every route: **Rate** (requests/sec), **Errors** (`5xx` rate), and **Duration** (histogram percentiles). [src:otel-docs]

Averages hide tail spikes: for example, an endpoint with a `35 ms` mean can have 1 in 100 calls wait `420 ms` (**p99 tail latency**). When a web page waits for 15 to 20 independent parallel API calls to finish before rendering, a 1% slow tail affects roughly 14% to 18% of page loads (`1 - 0.99^15 ≈ 14%`, `1 - 0.99^20 ≈ 18%`). Duration histograms quantify p95 and p99 latency distributions, while trace spans record per-hop timings across connection-pool queuing, SQL queries, and upstream calls. [src:otel-docs] [src:kleppmann-ddia]

## Picture

```quarry-visual
caption: 'Illustrative latency percentiles: p50 is 18 ms while p99 reaches 420 ms, showing why averages hide tail latency. [src:kleppmann-ddia]'
alt: Bar chart of illustrative API response latency across percentiles (p50, p90, p95, p99), where the bars stay low through the median and rise sharply at the p99 tail. [src:kleppmann-ddia]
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
  alt: Vega-Lite bar chart of illustrative response latency across p50, p90, p95, and p99 showing a steep increase at the p99 tail. [src:kleppmann-ddia]
```

![Vega-Lite bar chart of illustrative response latency across p50, p90, p95, and p99 showing a steep increase at the p99 tail.](./assets/diagrams/logs-metrics-traces-and-tail-latency-picture-1.svg)

## Why it works

When an incident hits at 3 a.m., unformatted `console.log("failed")` lines without `request_id`, route templates, or percentile histograms force engineers to search raw text manually. Correlated structured logs, low-cardinality metrics, and trace spans provide direct visibility into failing requests and slow hops. [src:otel-docs]

## The rule

Emit single-line JSON logs to `stdout` through one redacting logger carrying `request_id` and `trace_id`; measure RED metrics with low-cardinality labels (`route`, `status_class`); and alert on error rate and p95/p99 latency rather than means. [src:twelve-factor] [src:otel-docs]

## How to do it

1. Configure redaction paths (`req.headers.authorization`, `req.headers.cookie`, `*.password`, `*.token`) inside your shared logger so those fields are masked before emission. [src:otel-docs]
2. Record one canonical completion log per request with `request_id`, `trace_id`, `method`, normalized `route` (`/v1/orders/:id`), `status`, and `duration_ms`. [src:otel-docs]
3. Label Prometheus or OpenTelemetry metrics with low-cardinality dimensions (`route` template, `method`, `status_class`); avoid putting `user_id` or raw URLs in metric labels. [src:otel-docs]
4. Propagate the W3C `traceparent` header on all outbound HTTP and queue calls so distributed spans stitch into one waterfall. [src:otel-docs]
5. Track latency with histogram buckets (combining matching bucket boundaries across pods to estimate fleet-wide p50, p95, and p99) instead of relying on arithmetic averages. [src:otel-docs]

## Worked example

```quarry-example
- id: backend-development/security-observability-and-scaling/logs-metrics-traces-and-tail-latency/redact-and-percentile
  title: Emit redacted JSON logs with correlation IDs and compute p50 vs p99 latency
  code: |
    const SECRET_KEYS = new Set(["authorization", "cookie", "password"]);

    function redact(obj) {
      const out = {};
      for (const [k, v] of Object.entries(obj)) {
        out[k] = SECRET_KEYS.has(k.toLowerCase()) ? "[REDACTED]" : v;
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
  text: The logger masks `authorization` before emitting a single valid JSON line carrying both `request_id` and `trace_id`, and the 11-sample sorted latency array shows a `420 ms` nearest-rank p99 tail even though the median (`p50`) is `20 ms`. [src:otel-docs]
```

## Trace

```quarry-trace
caption: Match each observability pillar to its primary operational question
columns:
- Signal
- Best for
- Cardinality rule
rows:
- cells:
  - Structured logs
  - Exact context of one failing `request_id`
  - High cardinality OK (`user_id`, `order_id`), redact secrets.
  text: Emit JSON lines to `stdout` so platforms collect them uniformly. [src:twelve-factor]
- cells:
  - RED metrics
  - Real-time alerts, dashboards, SLO burn rate
  - Strictly low cardinality (`route`, `method`, `status_class`).
  text: Putting unbounded IDs in metric labels causes time-series memory explosions. [src:otel-docs]
- cells:
  - Distributed traces
  - Which hop (DB, Redis, API) caused a slow p99
  - Sample a small baseline fraction of healthy traffic while retaining error and slow traces.
  text: W3C `traceparent` links parent and child spans across network boundaries; sampling a small baseline fraction while retaining error and slow traces controls trace volume. [src:otel-docs]
- cells:
  - Histograms (p95/p99)
  - Spotting tail spikes invisible in mean latency
  - Combine histogram buckets using matching boundaries across pods.
  text: The overall mean is the request-count-weighted mean of per-pod means (an unweighted average of pod means can differ whenever pod request counts are unequal and pod means vary); combine histogram buckets with matching boundaries before estimating a fleet-wide percentile. [src:otel-docs] [src:kleppmann-ddia]
```

## The trap

Adding `user_id` or raw URL paths (`/v1/orders/984123`) as Prometheus metric labels causes unbounded time-series growth (**cardinality explosion**) that can exhaust metrics-server memory and degrade scraping or queries as traffic grows. Likewise, logging entire `req.headers` or `req.body` objects unredacted leaks JWTs, session cookies, and passwords straight into shared log storage. [src:otel-docs]

## Quick checks

```quarry-quick
- id: backend-development/security-observability-and-scaling/logs-metrics-traces-and-tail-latency/qc-metric-cardinality
  q: Why must you label HTTP duration metrics by route template (`/v1/users/:id`) instead of the raw request URL (`/v1/users/84920`)?
  a: Raw URLs have unbounded cardinality, creating a distinct metric series per ID that can exhaust monitoring memory and break route-level aggregation.
  why: Metrics require bounded label sets; high-cardinality IDs belong in structured logs and trace attributes instead.
  cite: otel-docs
- id: backend-development/security-observability-and-scaling/logs-metrics-traces-and-tail-latency/qc-tail-amplification
  q: A checkout page waits for 10 independent parallel backend calls to render, and each call has a 5% slow tail (`p95`). Roughly what share of page loads hit the slow tail (`1 - 0.95^10`), and which telemetry signal isolates which downstream hop caused it?
  a: Roughly 40% of page loads (`1 - 0.95^10 ≈ 40%`) hit the slow tail because rendering waits for the slowest call. Inspect distributed traces (linked by W3C `traceparent`) to see which downstream hop (SQL, Redis, or upstream API) contributed the latency.
  why: All 10 independent calls must finish outside the 5% slow tail (`0.95^10 ≈ 60%`) for the page to stay fast, so fan-out turns a 5% per-call tail into roughly a 40% slow-page rate (`1 - 0.95^10 ≈ 40%`); unlike aggregate route histograms, a trace waterfall aligns parent and child spans on one timeline to pinpoint which dependency held up that specific request.
  cite: kleppmann-ddia
- id: backend-development/security-observability-and-scaling/logs-metrics-traces-and-tail-latency/qc-stdout-logs
  q: A service migrates from one VM to 12 ephemeral containers; previously it wrote rotated `.log` files to local disk and dumped raw `req.headers` on errors. What two logging changes should the team make, and what failure does each change prevent?
  a: Emit structured JSON event streams to `stdout` so host collectors (`systemd`/`journald` or centralized aggregators) collect and retain logs outside ephemeral containers, and route logging through one typed logger configured with redaction paths (`authorization`, `cookie`, `password`, API tokens) that mask those fields before emission.
  why: Ephemeral containers discard local disk state on replacement, and unredacted header dumps expose bearer tokens and session cookies to anyone querying centralized logs.
  cite: twelve-factor
```
