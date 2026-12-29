---
id: d9a7b80d-36c3-539a-9c63-05f9af3fe6f3
slug: twelve-factor-config-and-shutdown
title: Config, secrets, graceful shutdown
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: backend-development/security-observability-and-scaling/twelve-factor-config-and-shutdown
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: twelve-factor
    publisher: Twelve-Factor.net
    title: 'The Twelve-Factor App: Config, Backing Services, Processes, and Disposability'
    url: https://12factor.net/
    accessed: "2026-12-09"
  - id: k8s-probes
    publisher: Cloud Native Computing Foundation (CNCF)
    title: 'Kubernetes Documentation: Liveness, Readiness, Startup Probes, and Termination'
    url: https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/
    accessed: "2026-12-09"
---

# Config, secrets, graceful shutdown

## In plain words

Following the **Twelve-Factor App** rule, services inject runtime settings and secrets through **environment variables** rather than hardcoding credentials in source code. Validate every required variable (`DATABASE_URL`, `JWT_PUBLIC_KEY`, `PORT`) at startup before listening on a socket so a misconfigured deploy exits before accepting traffic instead of failing on the first live user request, and never commit `.env` secrets to Git. [src:twelve-factor]

Production processes must be **stateless and disposable**: store sessions, uploaded files, and rate-limit counters in shared backing services (PostgreSQL, Redis, S3/R2) rather than local container disk or process RAM, so any replica can serve requests and replacing a container does not discard shared application state. Expose two distinct health endpoints: **`/livez`** (is the process event loop alive, without querying external dependencies?) and **`/readyz`** (has startup completed, is the database reachable, and is this pod still accepting traffic?). [src:twelve-factor] [src:k8s-probes]

During rolling deploys, the orchestrator sends **`SIGTERM`** before `SIGKILL`, giving the server a bounded window to drain active requests gracefully. On `SIGTERM`, fail readiness first (with a brief deregistration pause when the load balancer updates endpoints asynchronously), stop accepting new connections, drain in-flight requests, and close database pools before exiting `0`, keeping the entire sequence within an overall shutdown timeout shorter than the orchestrator's grace period; if that overall timeout expires before drain and cleanup finish, log the stuck requests and force-exit non-zero before `SIGKILL`. [src:twelve-factor] [src:k8s-probes]

## Picture

```quarry-visual
caption: 'Successful SIGTERM shutdown path: a disposable server fails /readyz, stops accepting connections, drains in-flight requests, closes pools, and exits 0. [src:k8s-probes] [src:twelve-factor]'
alt: 'Horizontal flowchart of graceful shutdown: SIGTERM leads to Fail /readyz, then Stop Accept, then Drain In-Flight, then Close Pools, then Exit 0. [src:k8s-probes] [src:twelve-factor]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        S[SIGTERM] --> R[Fail /readyz]
        R --> A[Stop Accept]
        A --> D[Drain In-Flight]
        D --> P[Close Pools]
        P --> E((Exit 0))
    title: Graceful SIGTERM shutdown
  alt: Flowchart from SIGTERM to Fail /readyz, Stop Accept, Drain In-Flight, Close Pools, and Exit 0. [src:k8s-probes] [src:twelve-factor]
```

![Flowchart from SIGTERM to Fail /readyz, Stop Accept, Drain In-Flight, Close Pools, and Exit 0.](./assets/diagrams/twelve-factor-config-and-shutdown-picture-1.svg)

## Why it works

If a server ignores `SIGTERM` or exits immediately while requests are mid-flight, routine deploys can drop active checkouts with `502 Bad Gateway`. Separating `/livez` from `/readyz` also stops a shared database outage that exceeds the liveness failure threshold from causing an orchestrator to restart healthy API containers. [src:k8s-probes] [src:twelve-factor]

## The rule

Validate all environment config at startup, keep processes strictly stateless, separate `/livez` (process alive) from `/readyz` (accepting traffic), and handle `SIGTERM` by flipping readiness to `503`, draining in-flight requests with a bounded timeout, closing pools, and exiting `0` (or force-exiting non-zero if the drain timer expires). [src:twelve-factor] [src:k8s-probes]

## How to do it

1. Parse and type-check all environment variables into one immutable `config` object at boot; exit non-zero immediately with a clear variable name (never its value) if required config is missing or invalid. [src:twelve-factor]
2. Store uploads, sessions, and caches in shared backing services so adding or replacing replicas keeps shared state accessible across instances. [src:twelve-factor]
3. Keep `/livez` strictly in-memory (`200 OK` while the event loop responds) and check startup completion, core backing-store reachability, and shutdown state in `/readyz` (`503` once shutting down). [src:k8s-probes]
4. Set an overall shutdown deadline shorter than the orchestrator's `terminationGracePeriodSeconds` (for example, an application-chosen 25 s total shutdown budget inside a 30 s grace period, started when `SIGTERM` arrives) so the readiness deregistration pause, request drain, and pool close fit before `SIGKILL` terminates the process. [src:k8s-probes]
5. On `SIGTERM`, start that overall shutdown deadline timer, flip `/readyz` to `503` (pausing briefly within the budget if the load balancer deregisters endpoints asynchronously), call `server.close()` to stop accepting new connections, drain in-flight requests, and close DB/Redis pools before exiting `0`; if the overall deadline expires before drain and cleanup finish, log the stuck requests and force-exit non-zero before `SIGKILL`. [src:k8s-probes] [src:twelve-factor]

## Worked example

```quarry-example
- id: backend-development/security-observability-and-scaling/twelve-factor-config-and-shutdown/config-and-sigterm-drain
  title: Validate startup config and simulate a SIGTERM lifecycle drain
  code: |
    function loadConfig(env) {
      for (const key of ["DATABASE_URL", "PORT"]) {
        if (!env[key]) throw new Error(`Missing required env: ${key}`);
      }
      const port = Number(env.PORT);
      if (!Number.isInteger(port) || port < 1 || port > 65535) throw new Error("Invalid PORT");
      let parsed;
      try { parsed = new URL(env.DATABASE_URL); } catch { throw new Error("Invalid DATABASE_URL"); }
      if (parsed.protocol !== "postgres:" || !parsed.hostname || parsed.pathname.length <= 1) {
        throw new Error("Invalid DATABASE_URL");
      }
      return Object.freeze({ dbUrl: parsed.href, port });
    }

    function simulateLifecycle() {
      const state = { alive: true, ready: true, accepting: true, inFlight: 2, poolClosed: false };
      return {
        livez: () => (state.alive ? 200 : 500),
        readyz: () => (state.ready ? 200 : 503),
        onSigterm: (drainedWithinTimeout) => {
          state.ready = false;
          state.accepting = false;
          const drained = drainedWithinTimeout ? state.inFlight : 0;
          state.inFlight -= drained;
          if (state.inFlight > 0) {
            return {
              readyzAfter: state.ready ? 200 : 503,
              accepting: state.accepting,
              drained,
              stuckLogged: state.inFlight,
              poolClosed: state.poolClosed,
              exitCode: 1
            };
          }
          state.poolClosed = true;
          return {
            readyzAfter: state.ready ? 200 : 503,
            accepting: state.accepting,
            drained,
            poolClosed: state.poolClosed,
            exitCode: 0
          };
        }
      };
    }

    const cfg = loadConfig({ DATABASE_URL: "postgres://db/app", PORT: "8080" });
    const app = simulateLifecycle();
    console.log("Boot port:", cfg.port, "livez:", app.livez(), "readyz:", app.readyz());
    console.log("SIGTERM drained:", JSON.stringify(app.onSigterm(true)));
    const stuckApp = simulateLifecycle();
    console.log("SIGTERM timeout:", JSON.stringify(stuckApp.onSigterm(false)));
  stdin: ""
  output: |
    Boot port: 8080 livez: 200 readyz: 200
    SIGTERM drained: {"readyzAfter":503,"accepting":false,"drained":2,"poolClosed":true,"exitCode":0}
    SIGTERM timeout: {"readyzAfter":503,"accepting":false,"drained":0,"stuckLogged":2,"poolClosed":false,"exitCode":1}
  text: '`loadConfig` validates `PORT` as an integer in `1..65535` and parses `DATABASE_URL` with `new URL(...)` requiring a `postgres:` scheme, non-empty hostname, and database path before freezing the config object. `simulateLifecycle` models both `SIGTERM` paths: when in-flight requests drain within the timer (`onSigterm(true)`), it closes the pool and exits `0`; when the drain timer expires with requests active (`onSigterm(false)`), it logs the 2 stuck requests and force-exits `1` without closing the pool underneath them. [src:twelve-factor] [src:k8s-probes]'
```

## Trace

```quarry-trace
caption: Compare liveness (/livez) and readiness (/readyz) health probes during incidents
columns:
- Probe
- What it checks
- Action on failure
rows:
- cells:
  - '`/livez` (Liveness)'
  - Process loop is responsive (no DB check)
  - After consecutive failures reach the configured threshold, the kubelet terminates the container and applies its restart policy (restarting under the default `Always` policy, or leaving it stopped under `Never`).
  text: A failed liveness probe can recover a wedged or deadlocked event loop if the applicable restart policy restarts the container (under the default `Always` policy, the kubelet restarts it; under `Never`, it leaves the container stopped); unlike readiness, adding a database check here can trigger repeated container terminations during a brief database outage. [src:k8s-probes]
- cells:
  - '`/readyz` (Readiness)'
  - Not shutting down + core backing store ready
  - Once failures reach the configured threshold, Kubernetes marks the Pod unready; once that change propagates, normal Service routing stops sending it new traffic without restarting the container.
  text: Returning `503` does not remove a Pod from traffic immediately because probe thresholds and endpoint propagation take time; once the backing store recovers or warmup finishes, the Pod passes `/readyz` again and rejoins Service routing without restarting the container. [src:k8s-probes]
- cells:
  - Startup config check
  - All required env vars parsed and valid
  - Immediate non-zero exit before opening port.
  text: Exiting before binding keeps a misconfigured replica from becoming ready; rollout settings (`maxUnavailable`, `maxSurge`) constrain the rollout, while the number of healthy old replicas still serving also depends on replica readiness and rollout progress. [src:twelve-factor] [src:k8s-probes]
- cells:
  - Shutdown timeout guard
  - Readiness pause, request drain, and pool close finish before the earlier application shutdown deadline (shorter than `SIGKILL`)
  - Log stuck requests and force-exit non-zero before `SIGKILL`.
  text: If keep-alive sockets or active handlers remain open when the application shutdown deadline expires, the process logs the stuck requests and exits non-zero rather than waiting for `SIGKILL`. [src:k8s-probes]
```

## The trap

Checking PostgreSQL inside `/livez` (liveness) turns a shared database outage lasting past the liveness failure threshold into a cascading restart storm: Kubernetes restarts healthy API containers and adds cold connection reconnect pressure to the recovering database. Put dependency checks strictly on `/readyz`, never `/livez`. [src:k8s-probes]

## Quick checks

```quarry-quick
- id: backend-development/security-observability-and-scaling/twelve-factor-config-and-shutdown/qc-livez-vs-readyz
  q: During an incident, Pod A's event loop freezes completely while Pod B remains responsive internally but loses connectivity to PostgreSQL. Which pod should fail its liveness probe (`/livez`) to trigger a restart, and which should fail only its readiness probe (`/readyz`)?
  a: Pod A should fail `/livez` so the kubelet terminates the deadlocked container after consecutive failures reach its threshold and applies the Pod's configured restart policy (restarting under the default `Always` policy, or leaving it stopped under `Never`; a frozen loop also fails readiness). Pod B should keep `/livez` passing and fail only `/readyz` so Kubernetes marks it unready without terminating the container.
  why: Liveness failures trigger container termination followed by the Pod's configured restart policy, whereas readiness failures remove unready pods from Service routing without terminating containers during dependency outages.
  cite: k8s-probes
- id: backend-development/security-observability-and-scaling/twelve-factor-config-and-shutdown/qc-sigterm-order
  q: When a container receives `SIGTERM` during a rolling deploy, why must it fail `/readyz` and drain in-flight requests BEFORE closing the database pool?
  a: Flipping `/readyz` to `503` first (with a brief deregistration pause when load balancers update endpoints asynchronously) signals load balancers and readiness probes to stop sending new traffic to the Pod; keeping the database pool open while in-flight requests drain lets active handlers finish their queries and transactions before closing the pool and exiting `0` (if the shutdown deadline expires with requests still active, log the stuck requests and force-exit non-zero without closing the pool underneath them).
  why: Draining HTTP traffic first lets in-flight handlers finish their database queries within the bounded drain window before sockets close.
  cite: twelve-factor
- id: backend-development/security-observability-and-scaling/twelve-factor-config-and-shutdown/qc-stateless-uploads
  q: Why does saving user-uploaded files to `./uploads/` on a container's local disk break horizontal scaling?
  a: A replica generally cannot read uploads stored on another replica's local disk, and removing or replacing the container can discard its local writable layer. Shared durable storage lets any replica serve the file and preserves it across container replacement.
  why: Twelve-Factor services treat backing object storage (S3/R2) as an attached shared resource.
  cite: twelve-factor
```
