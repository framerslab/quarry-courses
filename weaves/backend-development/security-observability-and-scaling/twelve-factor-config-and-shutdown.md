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
    title: 'The Twelve-Factor App: IX. Disposability'
    url: https://12factor.net/disposability
    accessed: "2026-12-24"
    license: All rights reserved
  - id: k8s-probes
    publisher: Cloud Native Computing Foundation (CNCF)
    title: 'Kubernetes Documentation: Liveness, Readiness, and Startup Probes'
    url: https://kubernetes.io/docs/concepts/workloads/pods/probes/
    accessed: "2026-12-24"
    license: CC BY 4.0
  - id: twelve-factor-config
    publisher: Twelve-Factor.net
    title: 'The Twelve-Factor App: III. Config'
    url: https://12factor.net/config
    accessed: "2026-12-24"
    license: All rights reserved
  - id: twelve-factor-processes
    publisher: Twelve-Factor.net
    title: 'The Twelve-Factor App: VI. Processes'
    url: https://12factor.net/processes
    accessed: "2026-12-24"
    license: All rights reserved
  - id: twelve-factor-backing-services
    publisher: Twelve-Factor.net
    title: 'The Twelve-Factor App: IV. Backing services'
    url: https://12factor.net/backing-services
    accessed: "2026-12-24"
    license: All rights reserved
  - id: envalid
    publisher: Envalid
    title: 'Envalid: environment variable validation for Node (README)'
    url: https://github.com/af/envalid
    accessed: "2026-12-24"
    license: MIT
  - id: express-rate-limit-stores
    publisher: express-rate-limit
    title: 'express-rate-limit documentation: Data Stores'
    url: https://express-rate-limit.mintlify.app/reference/stores
    accessed: "2026-12-24"
    license: All rights reserved
  - id: k8s-pod-lifecycle
    publisher: Cloud Native Computing Foundation (CNCF)
    title: 'Kubernetes Documentation: Pod Lifecycle'
    url: https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/
    accessed: "2026-12-23"
    license: CC BY 4.0
  - id: k8s-deployment
    publisher: Cloud Native Computing Foundation (CNCF)
    title: 'Kubernetes Documentation: Deployments'
    url: https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
    accessed: "2026-12-23"
    license: CC BY 4.0
  - id: k8s-virtual-ips
    publisher: Cloud Native Computing Foundation (CNCF)
    title: 'Kubernetes Documentation: Virtual IPs and Service Proxies'
    url: https://kubernetes.io/docs/reference/networking/virtual-ips/#minsyncperiod
    accessed: "2026-12-24"
    license: CC BY 4.0
    section: minSyncPeriod
  - id: spring-boot-probes
    publisher: Broadcom (Spring)
    title: 'Spring Boot Reference: Endpoints, Kubernetes Probes'
    url: https://docs.spring.io/spring-boot/reference/actuator/endpoints.html#actuator.endpoints.kubernetes-probes
    accessed: "2026-12-24"
    license: All rights reserved
    section: Kubernetes Probes
  - id: terminus
    publisher: GoDaddy
    title: 'terminus: graceful shutdown and Kubernetes readiness / liveness checks for Node.js (README)'
    url: https://github.com/godaddy/terminus
    accessed: "2026-12-24"
    license: MIT
  - id: lightship
    publisher: Lightship
    title: 'Lightship (README): readiness, liveness and graceful shutdown of Node.js applications'
    url: https://github.com/gajus/lightship
    accessed: "2026-12-24"
    license: BSD-3-Clause
    section: Timeouts
  - id: http-graceful-shutdown
    publisher: http-graceful-shutdown
    title: 'http-graceful-shutdown (README): Option Explanation'
    url: https://github.com/sebhildebrandt/http-graceful-shutdown
    accessed: "2026-12-24"
    license: MIT
    section: Option Explanation
  - id: express-shutdown
    publisher: OpenJS Foundation
    title: 'Express documentation: Health Checks and Graceful Shutdown'
    url: https://expressjs.com/en/advanced/healthcheck-graceful-shutdown/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: aws-alb-502
    publisher: Amazon Web Services
    title: 'Elastic Load Balancing: Troubleshoot your Application Load Balancers'
    url: https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html#http-502-issues
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
    section: 'HTTP 502: Bad gateway'
  - id: aws-rds-proxy
    publisher: Amazon Web Services
    title: 'Amazon RDS User Guide: Amazon RDS Proxy'
    url: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: k8s-lifecycle-hooks
    publisher: Cloud Native Computing Foundation (CNCF)
    title: 'Kubernetes Documentation: Container Lifecycle Hooks'
    url: https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/
    accessed: "2026-12-28"
    license: CC BY 4.0
    section: 'Container hooks: PreStop'
---

# Config, secrets, graceful shutdown

## In plain words

Following the **Twelve-Factor App** rule, services inject runtime settings and secrets through **environment variables** rather than hardcoding credentials in source code. [src:twelve-factor-config] Validate every required variable (`DATABASE_URL`, `JWT_PUBLIC_KEY`, `PORT`) at startup before listening on a socket so a misconfigured deploy exits before accepting traffic instead of failing on the first live user request [src:envalid], and never commit `.env` secrets to Git. [src:twelve-factor-config]

Production processes must be **stateless and disposable** [src:twelve-factor] [src:twelve-factor-processes]: store sessions, uploaded files, and rate-limit counters in shared backing services (PostgreSQL, Redis, S3/R2) rather than local container disk or process RAM, so any replica can serve requests and replacing a container does not discard shared application state. [src:twelve-factor-processes] [src:twelve-factor-backing-services] [src:express-rate-limit-stores] Expose two distinct health endpoints: **`/livez`** (is the process event loop alive, without querying external dependencies?) and **`/readyz`** (has startup completed, is the database reachable, and is this pod still accepting traffic?). [src:k8s-probes] [src:spring-boot-probes]

During rolling deploys, the orchestrator sends **`SIGTERM`** before `SIGKILL`, giving the server a bounded window to drain active requests gracefully. [src:k8s-pod-lifecycle] [src:express-shutdown] On `SIGTERM`, fail readiness first (with a brief deregistration pause when the load balancer updates endpoints asynchronously), stop accepting new connections, drain in-flight requests, and close database pools before exiting `0` [src:terminus] [src:express-shutdown], keeping the entire sequence within an overall shutdown timeout shorter than the orchestrator's grace period; if that overall timeout expires before drain and cleanup finish, log the stuck requests and force-exit non-zero before `SIGKILL`. A frozen event loop cannot run that timer, and then `SIGKILL` ends the process. [src:lightship] [src:http-graceful-shutdown]

## Picture

```quarry-visual
caption: 'Successful SIGTERM shutdown path: a disposable server fails /readyz, stops accepting connections, drains in-flight requests, closes pools, and exits 0. [src:terminus] [src:express-shutdown]'
alt: 'Horizontal flowchart of graceful shutdown: SIGTERM leads to Fail /readyz, then Stop Accept, then Drain In-Flight, then Close Pools, then Exit 0.'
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
  alt: Flowchart from SIGTERM to Fail /readyz, Stop Accept, Drain In-Flight, Close Pools, and Exit 0.
```

![Flowchart from SIGTERM to Fail /readyz, Stop Accept, Drain In-Flight, Close Pools, and Exit 0.](./assets/diagrams/twelve-factor-config-and-shutdown-picture-1.svg)

## Why it works

If a server ignores `SIGTERM` or exits immediately while requests are mid-flight, routine deploys can drop active checkouts with `502 Bad Gateway`. [src:aws-alb-502] [src:terminus] Separating `/livez` from `/readyz` also stops a shared database outage that exceeds the liveness failure threshold from causing an orchestrator to restart healthy API containers. [src:k8s-probes] [src:spring-boot-probes]

## The rule

Validate all environment config at startup [src:envalid], keep processes strictly stateless [src:twelve-factor-processes], separate `/livez` (process alive) from `/readyz` (accepting traffic) [src:k8s-probes], and handle `SIGTERM` by flipping readiness to `503`, draining in-flight requests with a bounded timeout, closing pools, and exiting `0` (or force-exiting non-zero if the drain timer expires). [src:terminus] [src:express-shutdown] [src:lightship]

## How to do it

1. Parse and type-check all environment variables into one immutable `config` object at boot; exit non-zero immediately with a clear variable name (never its value) if required config is missing or invalid. [src:envalid]
2. Test that the replicas are stateless: stop one while a user is signed in, and check that another replica finds the session and the uploaded files. [src:twelve-factor-processes] [src:twelve-factor-backing-services]
3. Keep `/livez` strictly in-memory (`200 OK` while the event loop responds) and check startup completion, core backing-store reachability, and shutdown state in `/readyz` (`503` once shutting down). [src:k8s-probes] [src:spring-boot-probes] [src:terminus]
4. Set an overall shutdown deadline shorter than the orchestrator's `terminationGracePeriodSeconds` (for example, an application-chosen 25 s total shutdown budget inside a 30 s grace period, started when `SIGTERM` arrives) so the readiness deregistration pause, request drain, and pool close fit before `SIGKILL` terminates the process. [src:http-graceful-shutdown] [src:k8s-pod-lifecycle] If the Pod has a `preStop` hook, take its run time off this budget, because the grace period starts before the hook runs. [src:k8s-lifecycle-hooks]
5. On `SIGTERM`, start that overall shutdown deadline timer, flip `/readyz` to `503` (pausing briefly within the budget if the load balancer deregisters endpoints asynchronously), call `server.close()` to stop accepting new connections, drain in-flight requests, and close DB/Redis pools before exiting `0` [src:terminus] [src:express-shutdown]; if the deadline expires first, log the stuck requests and exit non-zero. [src:lightship] [src:http-graceful-shutdown]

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
  text: '`loadConfig` validates `PORT` as an integer in `1..65535` and parses `DATABASE_URL` with `new URL(...)` requiring a `postgres:` scheme, non-empty hostname, and database path before freezing the config object. `simulateLifecycle` models both `SIGTERM` paths: when in-flight requests drain within the timer (`onSigterm(true)`), it closes the pool and exits `0`; when the drain timer expires with requests active (`onSigterm(false)`), it logs the 2 stuck requests and force-exits `1` without closing the pool underneath them.'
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
  - After consecutive failures reach the configured threshold, the kubelet terminates the container and applies its restart policy (restarting under the default `Always` policy, or leaving it stopped under `Never`). [src:k8s-pod-lifecycle]
  text: A restart can free a deadlocked event loop. With a database check in this probe, a database outage could terminate healthy containers again and again. [src:k8s-probes] [src:spring-boot-probes]
- cells:
  - '`/readyz` (Readiness)'
  - Not shutting down + core backing store ready
  - Once failures reach the configured threshold, Kubernetes marks the Pod unready; once that change propagates, normal Service routing stops sending it new traffic without restarting the container. [src:k8s-probes] [src:k8s-virtual-ips]
  text: 'This takes some time: the probe runs at intervals, and the change has to reach the routing rules. The Pod gets traffic again after `/readyz` has passed often enough and that change has spread. [src:k8s-probes] [src:k8s-virtual-ips]'
- cells:
  - Startup config check
  - All required env vars parsed and valid
  - Immediate non-zero exit before opening port.
  text: Exiting before binding keeps a misconfigured replica from becoming ready; rollout settings (`maxUnavailable`, `maxSurge`) constrain the rollout, while the number of healthy old replicas still serving also depends on replica readiness and rollout progress. [src:k8s-probes] [src:k8s-deployment]
- cells:
  - Shutdown timeout guard
  - Readiness pause, request drain, and pool close finish within the application's own deadline, set before `SIGKILL` is due
  - Log stuck requests and force-exit non-zero before `SIGKILL`.
  text: When the grace period ends, `SIGKILL` goes to every process in the Pod's containers that still runs, a frozen one included, so the stuck requests have to be logged before that. [src:k8s-pod-lifecycle]
```

## The trap

Checking PostgreSQL inside `/livez` (liveness) turns a shared database outage lasting past the liveness failure threshold into a cascading restart storm: under the default `Always` restart policy, Kubernetes restarts healthy API containers, and their new connections add load to the recovering database. [src:k8s-probes] [src:spring-boot-probes] [src:aws-rds-proxy] Put dependency checks strictly on `/readyz`, never `/livez`. [src:k8s-probes] [src:spring-boot-probes]

## Quick checks

```quarry-quick
- id: backend-development/security-observability-and-scaling/twelve-factor-config-and-shutdown/qc-livez-vs-readyz
  q: During an incident, Pod A's event loop freezes completely while Pod B remains responsive internally but loses connectivity to PostgreSQL. Which pod should fail its liveness probe (`/livez`) to trigger a restart, and which should fail only its readiness probe (`/readyz`)?
  a: Pod A should fail `/livez` so the kubelet terminates the deadlocked container after consecutive failures reach its threshold and applies the Pod's configured restart policy (restarting under the default `Always` policy, or leaving it stopped under `Never`; a frozen loop also fails readiness). Pod B should keep `/livez` passing and fail only `/readyz` so Kubernetes marks it unready without terminating the container.
  why: A restart can free a frozen process, but restarting a responsive one does nothing for a shared database that is down.
  cite: k8s-probes
- id: backend-development/security-observability-and-scaling/twelve-factor-config-and-shutdown/qc-sigterm-order
  q: When a container receives `SIGTERM` during a rolling deploy, why must it fail `/readyz` and drain in-flight requests BEFORE closing the database pool?
  a: Flipping `/readyz` to `503` first (with a brief deregistration pause when load balancers update endpoints asynchronously) signals load balancers and readiness probes to stop sending new traffic to the Pod; keeping the database pool open while in-flight requests drain lets active handlers finish their queries and transactions before closing the pool and exiting `0`.
  why: If the pool closed first, a handler in the middle of an order would fail its next query, and the client would get an error for work that was almost finished.
  cite: twelve-factor
- id: backend-development/security-observability-and-scaling/twelve-factor-config-and-shutdown/qc-stateless-uploads
  q: Why does saving user-uploaded files to `./uploads/` on a container's local disk break horizontal scaling?
  a: A replica generally cannot read uploads stored on another replica's local disk, and removing or replacing the container can discard its local writable layer. Shared durable storage lets any replica serve the file and preserves it across container replacement.
  why: Twelve-Factor services treat backing object storage (S3/R2) as an attached shared resource.
  cite: twelve-factor-processes
```
