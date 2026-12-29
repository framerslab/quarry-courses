---
id: "36d6176b-d530-5edc-9030-f0de84a11030"
slug: compose-networks-and-healthchecks
title: Compose stacks and health checks
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/containers-and-local-stacks/compose-networks-and-healthchecks
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: docker-compose
    publisher: Docker
    title: 'Docker Compose Specification: Networking and Startup Order'
    url: https://docs.docker.com/compose/
    accessed: "2026-12-09"
  - id: helsinki-docker
    publisher: University of Helsinki
    title: 'DevOps with Docker: Docker Compose'
    url: https://devopswithdocker.com/
    accessed: "2026-12-09"
---

# Compose stacks and health checks

## In plain words

Docker Compose declares a multi-container application (services, user-defined bridge networks, environment configuration, and readiness health checks) in one version-controlled YAML file so developers and CI runners launch the stack from a shared specification. [src:docker-compose] [src:helsinki-docker]

As cloud DNS maps service names to backend addresses, a Compose user-defined bridge network resolves each service name to its container IP. Placing a web proxy on a frontend network and placing the database exclusively on a separate backend network removes a direct shared bridge between the proxy and database, while publishing only host ports needed from outside the stack. [src:docker-compose]

Compose builds each service from its multi-stage Dockerfile or pulls a pinned image digest so contributors reference the same image definitions. Because depends_on alone only waits for a container process to start (not for PostgreSQL or Redis to accept connections), pairing each dependency with an explicit healthcheck and condition: service_healthy delays dependent startup until the probe succeeds, though application code still needs startup connection retries. [src:docker-compose] [src:helsinki-docker]

## Picture

```quarry-visual
caption: Compose places containers on separate user-defined bridge networks and waits for the database health check before starting the API. [src:docker-compose]
alt: Left-to-right flowchart starting at Proxy :8080 on front-net to API Service; Postgres :5432 reports its healthcheck to a Compose DB Healthy gate that starts API Service once healthy, and API Service connects to Postgres :5432 on back-net. [src:docker-compose]
text: Compose waits for Postgres to report healthy before starting API Service, and embedded DNS resolves db to the Postgres container IP on back-net while Proxy attaches only to front-net. [src:docker-compose]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        Web[Proxy :8080] -->|front-net| API[API Service]
        DB[(Postgres :5432)] -->|healthcheck| HC{Compose: DB Healthy?}
        HC -->|Yes: start API| API
        API -->|back-net| DB
    title: Compose bridge networks and health gate
  alt: Flowchart starting at Proxy :8080 calling API Service over front-net; Postgres :5432 reports healthcheck to a Compose DB Healthy diamond that starts API Service once healthy, and API Service connects to Postgres :5432 over back-net. [src:docker-compose]
```

![Flowchart starting at Proxy :8080 calling API Service over front-net; Postgres :5432 reports healthcheck to a Compose DB Healthy diamond that starts API Service once healthy, and API Service connects to Postgres :5432 over back-net.](./assets/diagrams/compose-networks-and-healthchecks-picture-1.svg)

## Why it works

Manually launching three containers with long docker run flags causes port collisions, drifted flags between laptops, and startup failures when an API boots faster than its database. Declarative Compose specs keep local stack definitions version-controlled in one file. [src:docker-compose] [src:helsinki-docker]

## The rule

Use user-defined Compose networks for service DNS and network segmentation, publish only necessary host ports, and pair depends_on with service_healthy health checks. [src:docker-compose]

## How to do it

1. Define each container service (proxy, api, db) in compose.yaml with pinned image versions or build contexts. [src:docker-compose]
2. Create separate bridge networks (such as frontend and backend) so only the API attaches to both and the proxy and database do not share a network. [src:docker-compose]
3. Add a real protocol healthcheck (such as pg_isready -h 127.0.0.1 for Postgres TCP readiness or an HTTP probe for an API) with interval, timeout, and retries. [src:docker-compose]
4. Gate dependent services with depends_on condition: service_healthy and handle brief connection retries in application startup code too. [src:helsinki-docker]

## Worked example

```quarry-example
- id: cloud-and-devops/containers-and-local-stacks/compose-networks-and-healthchecks/compose-stack-yaml
  title: Segmented Compose stack with DNS discovery and database health check
  code: |-
    services:
      proxy:
        image: nginx:1.27-alpine
        ports:
          - "127.0.0.1:8080:80"
        networks: [frontend]
        depends_on:
          api:
            condition: service_healthy
      api:
        build: ./api
        environment:
          DATABASE_URL: postgres://app:devpass@db:5432/orders
        networks: [frontend, backend]
        depends_on:
          db:
            condition: service_healthy
        healthcheck:
          test: ["CMD-SHELL", "wget -qO- http://127.0.0.1:8080/healthz || exit 1"]
          interval: 5s
          timeout: 3s
          retries: 5
      db:
        image: postgres:16-alpine
        environment:
          POSTGRES_USER: app
          POSTGRES_PASSWORD: devpass
          POSTGRES_DB: orders
        networks: [backend]
        healthcheck:
          test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U app -d orders"]
          interval: 5s
          timeout: 3s
          retries: 5
    networks:
      frontend: {}
      backend:
        internal: true
  stdin: ""
  output: |-
    Illustrative stack behavior (actual startup duration and connections depend on runtime): [src:docker-compose]
    - Networks: frontend (bridge) and backend (internal: true)
    - db attaches only to backend, leaves port 5432 unpublished, and checks TCP readiness via pg_isready -h 127.0.0.1
    - api attaches to frontend and backend, targets db:5432 via Compose DNS, waits for db condition: service_healthy, and checks HTTP readiness at /healthz
    - proxy attaches only to frontend, publishes 127.0.0.1:8080:80, and waits for api condition: service_healthy
  text: The Compose file places proxy on frontend, db on internal backend without publishing port 5432, and api on both while gating api startup on TCP pg_isready and proxy startup on api's /healthz healthcheck; actual startup timing and connection handling depend on the runtime. [src:docker-compose]
```

## Trace

```quarry-trace
caption: Trace how Compose resolves names, ports, and startup ordering across four cases. [src:docker-compose]
columns:
- Compose setting
- Container behavior
- Network or startup outcome
rows:
- cells:
  - 'ports: 127.0.0.1:8080:8080'
  - Binds host loopback address
  - Intended for Docker host only (pre-28.0.0 L2 caveat)
  text: Loopback publishing is intended to restrict access to the Docker host. On Docker Engine versions before 28.0.0, hosts on the same layer-2 network could also reach the port. [src:docker-compose]
- cells:
  - Host db inside API
  - Embedded Docker DNS
  - Resolves db to Postgres container IP
  text: No static IP addresses are needed on user-defined bridge networks. [src:docker-compose]
- cells:
  - depends_on without health
  - Waits for container start
  - API may crash before Postgres listens
  text: Process start does not mean the database finished initialization. [src:helsinki-docker]
- cells:
  - 'internal: true network'
  - No default gateway route
  - Database has no default route to internet
  text: Omits a default gateway on the backend bridge network so containers attached only to it lack outbound internet routing. [src:docker-compose]
```

## The trap

Using localhost:5432 inside the API container does not reach the Postgres container: each container has its own network namespace, so localhost points to the API container itself rather than Postgres. Address sibling containers by their Compose service name (such as db:5432). [src:docker-compose] [src:helsinki-docker]

## Quick checks

```quarry-quick
- id: cloud-and-devops/containers-and-local-stacks/compose-networks-and-healthchecks/qc-localhost-trap
  q: Inside a Compose stack with services named api and db, why does connecting to localhost:5432 from api fail?
  a: Each container has its own network namespace, so localhost inside api refers to api itself rather than db.
  why: Use the service name db:5432 so Compose's embedded DNS resolves the database container's bridge IP.
  cite: docker-compose
- id: cloud-and-devops/containers-and-local-stacks/compose-networks-and-healthchecks/qc-depends-on
  q: 'Why does listing depends_on: [db] without a healthcheck still produce occasional startup errors?'
  a: 'Without condition: service_healthy, Compose starts the dependent container as soon as the db container process starts without waiting for PostgreSQL readiness, leaving startup order dependent on timing so the API can connect before PostgreSQL accepts connections on port 5432.'
  why: A readiness healthcheck verifies the service can accept connections before starting dependents.
  cite: docker-compose
- id: cloud-and-devops/containers-and-local-stacks/compose-networks-and-healthchecks/qc-port-exposure
  q: 'If api talks to db over a Compose bridge network, does db need a ports: "5432:5432" mapping to accept connections from api?'
  a: No; containers on the same Compose network talk directly over container ports without publishing them to the host.
  why: Publishing unnecessary database ports to the host widens exposure without helping container-to-container communication.
  cite: helsinki-docker
```
