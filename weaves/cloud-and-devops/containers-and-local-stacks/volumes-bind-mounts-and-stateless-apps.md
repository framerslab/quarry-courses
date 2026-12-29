---
id: "8d11cf4e-6d49-5c18-b3ca-5a8caa8508ed"
slug: volumes-bind-mounts-and-stateless-apps
title: Volumes and stateless containers
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/containers-and-local-stacks/volumes-bind-mounts-and-stateless-apps
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: docker-volumes
    publisher: Docker
    title: 'Docker Docs: Manage data in Docker (Volumes, Bind Mounts, tmpfs)'
    url: https://docs.docker.com/engine/storage/volumes/
    accessed: "2026-12-09"
  - id: twelve-factor
    publisher: Twelve-Factor.net
    title: 'The Twelve-Factor App: Backing Services, Processes, and Disposability'
    url: https://12factor.net/
    accessed: "2026-12-09"
---

# Volumes and stateless containers

## In plain words

Containers are designed to be disposable: their writable layer disappears when removed, so persistent data belongs in external backing services or runtime-managed named volumes while application processes stay stateless and store zero user session data on local disk. [src:docker-volumes] [src:twelve-factor]

As working memory clears when power drops while disks keep saved files, a container's writable layer disappears on removal unless data lives in a persistent volume. Docker offers three mount choices: named volumes whose storage location and lifecycle Docker manages without requiring a specific host path (though databases like PostgreSQL still need valid ownership and permissions on their data directory), bind mounts mapping a host folder into a container for live source-code editing during development, and tmpfs mounts kept in host memory and discarded when the container stops (disable swapping for the mount with noswap where supported, or disable host swap, to keep tmpfs pages out of disk-backed swap). Declaring named volumes inside a Compose stack keeps database files intact when containers are rebuilt or restarted. [src:docker-volumes]

The Twelve-Factor App standard treats application processes as stateless and share-nothing: any durable state (user sessions, uploads, order rows) lives in an attached backing service such as PostgreSQL, Redis, or object storage referenced by URL. When application containers hold no durable local state, replacing a container or changing replica counts does not discard user sessions or uploaded files stored in those external backing services. [src:twelve-factor]

## Picture

```quarry-visual
caption: Stateless app replicas hold no durable local files; persistent state lives in named volumes or external backing services. [src:docker-volumes] [src:twelve-factor]
alt: Left-to-right flowchart showing App 1 Stateless and App 2 Stateless both connecting to Redis Sessions and Postgres Container, with Postgres Container using a Named Volume. [src:docker-volumes] [src:twelve-factor]
text: Replacing App 1 removes only its ephemeral writable layer while data in Redis and the Postgres named volume remains in those stores. [src:twelve-factor]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        A1[App 1: Stateless] --> R[(Redis Sessions)]
        A2[App 2: Stateless] --> R
        A1 --> DB[Postgres Container]
        A2 --> DB
        DB --> V[(Named Volume)]
    title: Stateless apps and persistent storage
  alt: Flowchart with App 1 Stateless and App 2 Stateless both connecting to Redis Sessions and Postgres Container, with Postgres Container writing to Named Volume. [src:docker-volumes] [src:twelve-factor]
```

![Flowchart with App 1 Stateless and App 2 Stateless both connecting to Redis Sessions and Postgres Container, with Postgres Container writing to Named Volume.](./assets/diagrams/volumes-bind-mounts-and-stateless-apps-picture-1.svg)

## Why it works

Saving uploaded images or login sessions inside a container's local filesystem works on a single host, then breaks across multiple replicas when requests land on a container that lacks the file or a replacement container wipes local disk. Separating stateless compute from durable storage lets multiple replicas share state across container replacements. [src:twelve-factor] [src:docker-volumes]

## The rule

Keep application containers stateless by placing sessions and files in backing services, use named volumes for containerized database persistence, and reserve bind mounts for local development workflows. [src:docker-volumes] [src:twelve-factor]

## How to do it

1. Audit your application for any local disk writes (uploads, sessions, SQLite files) and move them to object storage, a cache, or a managed database. [src:twelve-factor]
2. Attach a named volume (such as pgdata:/var/lib/postgresql/data) for containerized local databases so docker compose down preserves rows. [src:docker-volumes]
3. Use bind mounts (./src:/app/src:ro or rw) only in local development override files, never as the deployment mechanism in production images. [src:docker-volumes]
4. Verify disposability by deleting and recreating an app container mid-session and confirming no user state is lost. [src:twelve-factor]

## Worked example

```quarry-example
- id: cloud-and-devops/containers-and-local-stacks/volumes-bind-mounts-and-stateless-apps/compose-named-volume
  title: Named volume for Postgres paired with stateless app config
  code: |-
    services:
      api:
        image: registry.example/shop-api:2.1.0
        environment:
          REDIS_URL: redis://cache:6379/0
          DATABASE_URL: postgres://app:devpass@db:5432/shop
          OBJECT_BUCKET: s3://shop-uploads-prod
      cache:
        image: redis:7-alpine
      db:
        image: postgres:16-alpine
        environment:
          POSTGRES_USER: app
          POSTGRES_PASSWORD: devpass
          POSTGRES_DB: shop
        volumes:
          - pgdata:/var/lib/postgresql/data
    volumes:
      pgdata:
  stdin: ""
  output: |-
    Expected Compose volume lifecycle (illustrative command summary): [src:docker-volumes]
    1. docker compose down    -> removes containers; retains named volume pgdata
    2. docker compose up -d   -> db mounts existing pgdata with prior files intact
    3. docker compose down -v -> explicit -v flag removes pgdata (destructive)
  text: The api container declares no local volumes because sessions go to Redis and uploads go to object storage, while db declares POSTGRES_PASSWORD and mounts the pgdata named volume so database files persist across docker compose down and up. [src:docker-volumes] [src:twelve-factor]
```

## Trace

```quarry-trace
caption: Compare container storage options by lifetime, portability, and intended use. [src:docker-volumes]
columns:
- Storage type
- Survives container rm?
- Best operational use
rows:
- cells:
  - Writable layer
  - No (deleted with container)
  - Temporary runtime scratch only
  text: Slower copy-on-write I/O and wiped on recreate. [src:docker-volumes]
- cells:
  - Named volume
  - Yes (managed by Docker)
  - Local database files and stateful stores
  text: Managed by Docker without tying the Compose file to a specific host path; can be backed up via volume snapshots or a backup container. [src:docker-volumes]
- cells:
  - Bind mount
  - Yes (host filesystem path)
  - Local dev live-reload and config files
  text: Depends on host directory layout and UID permissions. [src:docker-volumes]
- cells:
  - tmpfs mount
  - No (in host RAM)
  - Short-lived scratch or temporary buffers
  text: The mount is discarded when the container stops; disable swapping for the mount with noswap where supported, or disable host swap, to keep tmpfs pages out of disk-backed swap. [src:docker-volumes]
```

## The trap

Running docker compose down -v in a staging or shared host wipes every named volume declared in the Compose file, permanently deleting local databases. Use docker compose down without -v when recreating containers, and back up production databases via managed snapshots outside containers. [src:docker-volumes]

## Quick checks

```quarry-quick
- id: cloud-and-devops/containers-and-local-stacks/volumes-bind-mounts-and-stateless-apps/qc-stateless-sessions
  q: A web app stores user login sessions in local container memory, and users are randomly logged out after scaling from 1 to 3 replicas. What fixes this?
  a: Move session state into a shared external backing service such as Redis or a database so any replica can serve any request.
  why: Twelve-Factor processes are stateless and share-nothing; sticky local memory breaks horizontal scaling and restarts.
  cite: twelve-factor
- id: cloud-and-devops/containers-and-local-stacks/volumes-bind-mounts-and-stateless-apps/qc-volume-vs-bind
  q: Why is a named volume preferred over a bind mount for storing a containerized Postgres data directory?
  a: A named volume lets Docker manage the storage location and lifecycle without requiring a specific host path, though PostgreSQL still needs valid ownership and permissions on its data directory.
  why: Bind mounts couple containers to specific host directory paths across macOS, Linux, and CI hosts, whereas named volumes decouple storage from host paths while still requiring appropriate directory permissions.
  cite: docker-volumes
- id: cloud-and-devops/containers-and-local-stacks/volumes-bind-mounts-and-stateless-apps/qc-tmpfs-use
  q: When is a tmpfs mount preferable to a regular container writable layer or named volume?
  a: Use tmpfs for temporary files that should disappear when the container stops; disable swapping for the mount with noswap where supported, or disable host swap, to keep tmpfs pages out of disk-backed swap.
  why: tmpfs mounts store files in host memory and discard them on container stop, and Linux can page tmpfs contents to disk-backed swap unless swapping is disabled on the mount (noswap where supported) or on the host.
  cite: docker-volumes
```
