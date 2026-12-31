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
    title: 'Docker Compose: Networking in Compose'
    url: https://docs.docker.com/compose/how-tos/networking/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: compose-features-uses
    publisher: Docker
    title: 'Docker Compose: Why use Compose?'
    url: https://docs.docker.com/compose/intro/features-uses/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: docker-multi-container-app
    publisher: Docker
    title: 'Docker guides: Run a multi-container app with Docker Compose'
    url: https://docs.docker.com/learn/content/run-a-multi-container-app-with-compose/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: compose-container-spec
    publisher: Docker
    title: 'Compose file reference: Container specification'
    url: https://docs.docker.com/reference/compose-file/container-spec/#image
    accessed: "2026-12-24"
    license: All rights reserved
    section: image
  - id: docker-best-practices
    publisher: Docker
    title: 'Docker Build: Building best practices'
    url: https://docs.docker.com/build/building/best-practices/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: compose-startup-order
    publisher: Docker
    title: 'Docker Compose: Control startup and shutdown order in Compose'
    url: https://docs.docker.com/compose/how-tos/startup-order/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: compose-startup-retries
    publisher: Docker
    title: 'Docker Compose 1.8.0 documentation: Controlling startup order in Compose'
    url: https://github.com/docker/compose/blob/1.8.0/docs/startup-order.md
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: docker-first-container
    publisher: Docker
    title: 'Docker guides: Run your first container'
    url: https://docs.docker.com/learn/content/run-your-first-container/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: docker-port-publishing
    publisher: Docker
    title: 'Docker Engine: Port publishing and mapping'
    url: https://docs.docker.com/engine/network/port-publishing/#publishing-ports
    accessed: "2026-12-24"
    license: All rights reserved
    section: Publishing ports
  - id: postgres-pg-isready
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: pg_isready'
    url: https://www.postgresql.org/docs/current/app-pg-isready.html
    accessed: "2026-12-24"
    license: PostgreSQL License
  - id: compose-workload-spec
    publisher: Docker
    title: 'Compose file reference: Workload specification'
    url: https://docs.docker.com/reference/compose-file/workload-spec/#healthcheck
    accessed: "2026-12-24"
    license: All rights reserved
    section: healthcheck
  - id: docker-engine-network
    publisher: Docker
    title: 'Docker Engine: Networking overview'
    url: https://docs.docker.com/engine/network/#dns-services
    accessed: "2026-12-24"
    license: All rights reserved
    section: DNS services
  - id: compose-interpolation
    publisher: Docker
    title: 'Docker Compose: Set, use, and manage variables in a Compose file with interpolation'
    url: https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/
    accessed: "2026-12-28"
    license: All rights reserved
  - id: compose-configs
    publisher: Docker
    title: 'Compose file reference: Configs top-level element'
    url: https://docs.docker.com/reference/compose-file/configs/
    accessed: "2026-12-28"
    license: All rights reserved
---

# Compose stacks and health checks

## In plain words

Docker Compose declares a multi-container application (services, user-defined bridge networks, environment configuration, and readiness health checks) in one version-controlled YAML file so developers and CI runners launch the stack from a shared specification. [src:compose-features-uses] [src:docker-multi-container-app] [src:docker-compose]

As cloud DNS maps service names to backend addresses, a Compose user-defined bridge network resolves each service name to its container IP. Placing a web proxy on a frontend network and placing the database exclusively on a separate backend network removes a direct shared bridge between the proxy and database, while publishing only host ports needed from outside the stack. [src:docker-compose]

Compose builds a service from its Dockerfile or pulls the image that the file names, so contributors reference the same definitions. An image pinned by digest stays the same when its tag moves. [src:docker-multi-container-app] [src:compose-container-spec] [src:docker-best-practices] Because depends_on alone only waits for a container process to start (not for PostgreSQL or Redis to accept connections), pairing each dependency with an explicit healthcheck and condition: service_healthy delays dependent startup until the probe succeeds, though application code still needs startup connection retries. [src:compose-startup-order] [src:compose-startup-retries]

## Picture

```quarry-visual
caption: Compose places containers on separate user-defined bridge networks and waits for the database health check before starting the API. [src:docker-compose] [src:compose-startup-order]
alt: Left-to-right flowchart starting at Proxy :8080 on front-net to API Service; Postgres :5432 reports its healthcheck to a Compose DB Healthy gate that starts API Service once healthy, and API Service connects to Postgres :5432 on back-net.
text: Compose waits for Postgres to report healthy before starting API Service, and embedded DNS resolves db to the Postgres container IP on back-net while Proxy attaches only to front-net. [src:compose-startup-order] [src:docker-compose]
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
  alt: Flowchart starting at Proxy :8080 calling API Service over front-net; Postgres :5432 reports healthcheck to a Compose DB Healthy diamond that starts API Service once healthy, and API Service connects to Postgres :5432 over back-net.
```

![Flowchart starting at Proxy :8080 calling API Service over front-net; Postgres :5432 reports healthcheck to a Compose DB Healthy diamond that starts API Service once healthy, and API Service connects to Postgres :5432 over back-net.](./assets/diagrams/compose-networks-and-healthchecks-picture-1.svg)

## Why it works

Manually launching three containers with long docker run flags can cause port collisions, leave the flags in one person's shell history, and let the API fail when it boots faster than its database. [src:docker-multi-container-app] [src:docker-first-container]

## The rule

Use user-defined Compose networks for service DNS and network segmentation, publish only necessary host ports, and pair depends_on with service_healthy health checks. [src:docker-compose] [src:docker-port-publishing] [src:compose-startup-order]

## How to do it

1. Define each container service (proxy, api, db) in compose.yaml with pinned image versions or build contexts. [src:docker-multi-container-app] [src:compose-container-spec]
2. Create separate bridge networks (such as frontend and backend) so only the API attaches to both and the proxy and database do not share a network. [src:docker-compose]
3. Add a real protocol healthcheck (such as pg_isready -h 127.0.0.1 for Postgres TCP readiness or an HTTP probe for an API) with interval, timeout, and retries. [src:postgres-pg-isready] [src:compose-workload-spec]
4. Gate dependent services with depends_on condition: service_healthy and handle brief connection retries in application startup code too. [src:compose-startup-order] [src:compose-startup-retries]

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
        configs:
          - source: proxy_conf
            target: /etc/nginx/conf.d/default.conf
        networks: [frontend]
        depends_on:
          api:
            condition: service_healthy
      api:
        build: ./api  # app listens on 0.0.0.0:8080; image has a shell and wget
        environment:
          DATABASE_URL: "postgres://app:${DB_PASSWORD:?set it in .env}@db:5432/orders"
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
          POSTGRES_PASSWORD: "${DB_PASSWORD:?set it in .env}"
          POSTGRES_DB: orders
        networks: [backend]
        healthcheck:
          test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U app -d orders"]
          interval: 5s
          timeout: 3s
          retries: 5
    configs:
      proxy_conf:
        content: |  # needs Docker Compose 2.23.1 or later
          server {
            listen 80;
            location / { proxy_pass http://api:8080; }
          }
    networks:
      frontend: {}
      backend:
        internal: true
  stdin: ""
  output: |-
    Illustrative stack behavior (actual startup duration and connections depend on runtime):
    - Networks: frontend (bridge) and backend (internal: true)
    - db attaches only to backend, leaves port 5432 unpublished, and checks TCP readiness via pg_isready -h 127.0.0.1
    - api attaches to frontend and backend, targets db:5432 via Compose DNS, waits for db condition: service_healthy, and checks HTTP readiness at /healthz
    - proxy attaches only to frontend, publishes 127.0.0.1:8080:80, forwards requests to api:8080, and waits for api condition: service_healthy
  text: The Compose file places proxy on frontend, db on internal backend without publishing port 5432, and api on both while gating api startup on TCP pg_isready and proxy startup on api's /healthz healthcheck. The api image has to include a shell and wget, which a distroless image leaves out, and the app has to listen on 0.0.0.0, not only on localhost, for the proxy to reach it. Inline configs content needs Docker Compose 2.23.1 or later. [src:compose-configs] Compose takes DB_PASSWORD from your shell or, when it is not set there, from a .env file beside the Compose file, and stops when neither sets it. [src:compose-interpolation] Keep that .env file out of Git, and use letters and digits, since the password also goes into a URL. Outside local work, give the API a database role that has only the rights it needs.
```

## Trace

```quarry-trace
caption: Trace how Compose resolves names, ports, and startup ordering across four cases.
columns:
- Compose setting
- Container behavior
- Network or startup outcome
rows:
- cells:
  - 'ports: 127.0.0.1:8080:8080'
  - Binds host loopback address
  - Intended for Docker host only (pre-28.0.0 L2 caveat)
  text: Loopback publishing is intended to restrict access to the Docker host. On Docker Engine versions before 28.0.0, hosts on the same layer-2 network could also reach the port. [src:docker-port-publishing]
- cells:
  - Host db inside API
  - Embedded Docker DNS
  - Resolves db to Postgres container IP
  text: No static IP addresses are needed on user-defined bridge networks. [src:docker-compose]
- cells:
  - depends_on without health
  - Waits for container start
  - API may crash before Postgres listens
  text: Process start does not mean the database finished initialization. [src:compose-startup-order]
- cells:
  - 'internal: true network'
  - No default gateway route
  - Database has no default route to internet
  text: A container attached only to this network cannot download from the internet at run time either, so its image has to hold what it needs. [src:docker-compose]
```

## The trap

Using localhost:5432 inside the API container does not reach the Postgres container: each container has its own network namespace, so localhost points to the API container itself rather than Postgres. Address sibling containers by their Compose service name (such as db:5432). [src:docker-engine-network] [src:docker-compose]

## Quick checks

```quarry-quick
- id: cloud-and-devops/containers-and-local-stacks/compose-networks-and-healthchecks/qc-localhost-trap
  q: Inside a Compose stack with services named api and db, why does connecting to localhost:5432 from api fail?
  a: Each container has its own network namespace, so localhost inside api refers to api itself rather than db.
  why: Use the service name db:5432 so Compose's embedded DNS resolves the database container's bridge IP.
  cite: docker-compose
- id: cloud-and-devops/containers-and-local-stacks/compose-networks-and-healthchecks/qc-depends-on
  q: 'Why does listing depends_on: [db] without a healthcheck still produce occasional startup errors?'
  a: 'Without condition: service_healthy, Compose starts the dependent container as soon as the db container process starts without waiting for PostgreSQL readiness, so the API can connect before PostgreSQL accepts connections on port 5432.'
  why: After its process starts, PostgreSQL can still be creating or recovering its files, and a client that connects over the network too early is refused.
  cite: compose-startup-order
- id: cloud-and-devops/containers-and-local-stacks/compose-networks-and-healthchecks/qc-port-exposure
  q: 'If api talks to db over a Compose bridge network, does db need a ports: ["5432:5432"] mapping to accept connections from api?'
  a: No; containers on the same Compose network talk directly over container ports without publishing them to the host.
  why: Publishing unnecessary database ports to the host widens exposure without helping container-to-container communication.
  cite: docker-compose
```
