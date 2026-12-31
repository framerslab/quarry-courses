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
  - id: docker-best-practices
    publisher: Docker
    title: 'Docker Build: Building best practices'
    url: https://docs.docker.com/build/building/best-practices/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: docker-storage
    publisher: Docker
    title: 'Docker Engine: Storage'
    url: https://docs.docker.com/engine/storage/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: docker-keep-data
    publisher: Docker
    title: 'Docker guides: Keep data with volumes and bind mounts'
    url: https://docs.docker.com/learn/content/keep-data-with-volumes-and-bind-mounts/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: postgres-creating-cluster
    publisher: PostgreSQL Global Development Group
    title: 'PostgreSQL Documentation: 18.2. Creating a Database Cluster'
    url: https://www.postgresql.org/docs/current/creating-cluster.html
    accessed: "2026-12-24"
    license: PostgreSQL License
  - id: docker-bind-mounts
    publisher: Docker
    title: 'Docker Engine: Bind mounts'
    url: https://docs.docker.com/engine/storage/bind-mounts/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: vscode-container-user
    publisher: Microsoft
    title: 'Visual Studio Code documentation: Add a non-root user to a container'
    url: https://code.visualstudio.com/remote/advancedcontainers/add-nonroot-user
    accessed: "2026-12-24"
    license: CC BY 3.0 US
  - id: docker-tmpfs
    publisher: Docker
    title: 'Docker Engine: tmpfs mounts'
    url: https://docs.docker.com/engine/storage/tmpfs/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: linux-tmpfs
    publisher: Linux man-pages project
    title: tmpfs(5) - a virtual memory filesystem
    url: https://man7.org/linux/man-pages/man5/tmpfs.5.html
    accessed: "2026-12-24"
    license: Linux-man-pages-copyleft
  - id: linux-swapoff
    publisher: util-linux project
    title: swapon(8), swapoff(8) - enable/disable devices and files for paging and swapping
    url: https://man7.org/linux/man-pages/man8/swapon.8.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: docker-multi-container-app
    publisher: Docker
    title: 'Docker guides: Run a multi-container app with Docker Compose'
    url: https://docs.docker.com/learn/content/run-a-multi-container-app-with-compose/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: compose-down
    publisher: Docker
    title: 'Docker CLI reference: docker compose down'
    url: https://docs.docker.com/reference/cli/docker/compose/down/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: compose-production
    publisher: Docker
    title: 'Docker Compose: Use Compose in production'
    url: https://docs.docker.com/compose/how-tos/production/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: docker-storage-drivers
    publisher: Docker
    title: 'Docker Engine: Storage drivers'
    url: https://docs.docker.com/engine/storage/drivers/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: compose-interpolation
    publisher: Docker
    title: 'Docker Compose: Set, use, and manage variables in a Compose file with interpolation'
    url: https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/
    accessed: "2026-12-28"
    license: All rights reserved
---

# Volumes and stateless containers

## In plain words

Containers are designed to be disposable: their writable layer disappears when removed, so persistent data belongs in external backing services or runtime-managed named volumes while application processes stay stateless and store zero user session data on local disk. [src:docker-best-practices] [src:docker-volumes] [src:twelve-factor]

As working memory clears when power drops while disks keep saved files, a container's writable layer disappears on removal, while files written to a mounted volume stay. [src:docker-storage] Docker's mount choices include named volumes whose storage location and lifecycle Docker manages without requiring a specific host path (though databases like PostgreSQL still need valid ownership and permissions on their data directory), [src:docker-storage] [src:docker-keep-data] [src:postgres-creating-cluster] bind mounts mapping a host folder into a container for live source-code editing during development, [src:docker-bind-mounts] [src:docker-keep-data] and tmpfs mounts kept in host memory and discarded when the container stops (disable swapping for the mount with noswap where supported, or disable host swap, to keep tmpfs pages out of disk-backed swap). [src:docker-tmpfs] [src:linux-tmpfs] [src:linux-swapoff] Declaring named volumes inside a Compose stack keeps database files intact when containers are rebuilt or restarted. [src:docker-multi-container-app]

The Twelve-Factor App standard treats application processes as stateless and share-nothing: any durable state (user sessions, uploads, order rows) lives in an attached backing service such as PostgreSQL, Redis, or object storage referenced by URL. When application containers hold no durable local state, replacing a container or changing replica counts does not discard user sessions or uploaded files stored in those external backing services. [src:twelve-factor] [src:twelve-factor-backing-services]

## Picture

```quarry-visual
caption: Stateless app replicas hold no durable local files; persistent state lives in named volumes or external backing services. [src:docker-volumes] [src:twelve-factor]
alt: Left-to-right flowchart showing App 1 Stateless and App 2 Stateless both connecting to Redis Sessions and Postgres Container, with Postgres Container using a Named Volume.
text: Replacing App 1 removes only its ephemeral writable layer while data in Redis and the Postgres named volume remains in those stores. [src:docker-volumes] [src:twelve-factor]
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
  alt: Flowchart with App 1 Stateless and App 2 Stateless both connecting to Redis Sessions and Postgres Container, with Postgres Container writing to Named Volume.
```

![Flowchart with App 1 Stateless and App 2 Stateless both connecting to Redis Sessions and Postgres Container, with Postgres Container writing to Named Volume.](./assets/diagrams/volumes-bind-mounts-and-stateless-apps-picture-1.svg)

## Why it works

Saving uploaded images or login sessions inside a container works while every request reaches that one container. It breaks when another replica answers without the file, or when a replacement container starts with an empty writable layer. Separating stateless compute from durable storage lets multiple replicas share state across container replacements. [src:twelve-factor] [src:docker-volumes]

## The rule

Keep application containers stateless by placing sessions and files in backing services, use named volumes for containerized database persistence, and reserve bind mounts for local development workflows. [src:twelve-factor] [src:docker-keep-data]

## How to do it

1. Audit your application for any local disk writes (uploads, sessions, SQLite files) and move them to object storage, a cache, or a managed database. [src:twelve-factor] [src:twelve-factor-backing-services]
2. Attach a named volume (such as pgdata:/var/lib/postgresql/data) for containerized local databases so docker compose down preserves rows. [src:docker-multi-container-app]
3. Use bind mounts (./src:/app/src:ro or rw) for code only in local development override files. In production, the code stays inside the image. [src:docker-bind-mounts] [src:compose-production]
4. Verify disposability by deleting and recreating an app container mid-session and confirming no user state is lost.

## Worked example

```quarry-example
- id: cloud-and-devops/containers-and-local-stacks/volumes-bind-mounts-and-stateless-apps/compose-named-volume
  title: Named volumes for Postgres and Redis paired with stateless app config
  code: |-
    services:
      api:
        build: ./api  # the app retries until db and cache accept connections
        environment:
          REDIS_URL: redis://cache:6379/0
          DATABASE_URL: "postgres://app:${DB_PASSWORD:?set it in .env}@db:5432/shop"
          OBJECT_BUCKET: s3://shop-uploads-dev
      cache:
        image: redis:7-alpine
        command: redis-server --appendonly yes
        volumes:
          - sessions:/data
      db:
        image: postgres:16-alpine
        environment:
          POSTGRES_USER: app
          POSTGRES_PASSWORD: "${DB_PASSWORD:?set it in .env}"
          POSTGRES_DB: shop
        volumes:
          - pgdata:/var/lib/postgresql/data
    volumes:
      sessions:
      pgdata:
  stdin: ""
  output: |-
    Expected Compose volume lifecycle (illustrative command summary):
    1. docker compose down    -> removes containers; retains named volumes pgdata and sessions
    2. docker compose up -d   -> db and cache mount them again with prior files intact
    3. docker compose down -v -> explicit -v flag removes both volumes (destructive)
  text: This file has no health checks, so the app has to retry its first connections. The api container declares no local volumes because sessions go to Redis and uploads go to object storage. The db service keeps its files in the pgdata named volume, and the cache service writes Redis's append-only file to the sessions named volume, so orders and sessions persist across docker compose down and up. Compose takes DB_PASSWORD from your shell or, when it is not set there, from a .env file, which you list in .gitignore. Use letters and digits in the password, since it also goes into a URL. [src:compose-interpolation]
```

## Trace

```quarry-trace
caption: Compare container storage options by lifetime, portability, and intended use.
columns:
- Storage type
- Survives container rm?
- Best operational use
rows:
- cells:
  - Writable layer
  - No (deleted with container)
  - Temporary runtime scratch only
  text: Copy-on-write can slow writes, and recreating the container starts an empty layer. [src:docker-storage-drivers]
- cells:
  - Named volume
  - Yes (managed by Docker)
  - Local database files and stateful stores
  text: Managed by Docker without tying the Compose file to a specific host path; can be backed up via a backup container. [src:docker-keep-data] [src:docker-volumes]
- cells:
  - Bind mount
  - Yes (host filesystem path)
  - Local dev live-reload and config files
  text: Depends on host directory layout and, on Linux, UID permissions. [src:docker-bind-mounts] [src:vscode-container-user]
- cells:
  - tmpfs mount
  - No (in host RAM)
  - Short-lived scratch or temporary buffers
  text: A decrypted key or token written here leaves no file on the host's disk, apart from pages that Linux may swap out. [src:docker-tmpfs] [src:linux-tmpfs]
```

## The trap

Running docker compose down -v on a staging or shared host removes the named volumes declared in the Compose file, except those marked external or in use by another container, and permanently deletes the databases in them. [src:compose-down] [src:docker-multi-container-app] Use docker compose down without -v when recreating containers, and back up production databases via managed snapshots outside containers.

## Quick checks

```quarry-quick
- id: cloud-and-devops/containers-and-local-stacks/volumes-bind-mounts-and-stateless-apps/qc-stateless-sessions
  q: A web app stores user login sessions in local container memory, and users are randomly logged out after scaling from 1 to 3 replicas. What fixes this?
  a: Move session state into a shared external backing service such as Redis or a database so any replica can serve any request.
  why: Each login sits in one replica's memory, and the next request can reach a replica that has never seen it.
  cite: twelve-factor
- id: cloud-and-devops/containers-and-local-stacks/volumes-bind-mounts-and-stateless-apps/qc-volume-vs-bind
  q: Why is a named volume preferred over a bind mount for storing a containerized Postgres data directory?
  a: A named volume lets Docker manage the storage location and lifecycle without requiring a specific host path, though PostgreSQL still needs valid ownership and permissions on its data directory.
  why: A host path that suits one computer can be missing, or belong to another user, on the next one.
  cite: docker-volumes
- id: cloud-and-devops/containers-and-local-stacks/volumes-bind-mounts-and-stateless-apps/qc-tmpfs-use
  q: When is a tmpfs mount preferable to a regular container writable layer or named volume?
  a: Use tmpfs for temporary files that should disappear when the container stops; disable swapping for the mount with noswap where supported, or disable host swap, to keep tmpfs pages out of disk-backed swap.
  why: The writable layer and a named volume both keep their files on the host's disk, while a tmpfs mount keeps them in memory.
  cite: docker-tmpfs
```
