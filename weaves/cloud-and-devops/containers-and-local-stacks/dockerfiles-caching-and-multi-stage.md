---
id: "15005e6e-de3b-5079-a7ac-43d15b6c9c2d"
slug: dockerfiles-caching-and-multi-stage
title: Multi-stage Dockerfiles and security
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/containers-and-local-stacks/dockerfiles-caching-and-multi-stage
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: docker-multistage
    publisher: Docker
    title: 'Docker Docs: Multi-stage builds and Dockerfile best practices'
    url: https://docs.docker.com/build/building/multi-stage/
    accessed: "2026-12-09"
  - id: helsinki-docker
    publisher: University of Helsinki
    title: 'DevOps with Docker: Optimizing Image Size and Security'
    url: https://devopswithdocker.com/
    accessed: "2026-12-09"
---

# Multi-stage Dockerfiles and security

## In plain words

A Dockerfile defines the build recipe for an image; placing lockfile copy and dependency install instructions before copying application source lets the builder reuse cached dependency layers when lockfiles stay unchanged and only application source changes, while multi-stage builds omit compilers and package managers from the final image and run the application as a non-root user. [src:docker-multistage] [src:helsinki-docker]

Each Dockerfile instruction appends a read-only image layer that Docker caches by instruction text and input checksum. Once a layer in a stage changes, subsequent layers in that stage invalidate and rebuild, though a separate final stage can still reuse a COPY --from=builder layer in BuildKit when the rebuilt binary bytes are unchanged. Deleting a file in a later layer only records an overlay whiteout marker to hide it in the merged filesystem while leaving the original file bytes inside the earlier layer tarball. Copying dependency lockfiles and installing packages before copying application source code keeps installs cached when lockfiles do not change, and a .dockerignore file excludes .git directories, local node_modules, and .env files from the build context. [src:docker-multistage] [src:helsinki-docker]

Multi-stage Dockerfiles declare an early builder stage with a full compiler toolchain, then start a clean final FROM stage using a slim or distroless base and COPY only the compiled binary or production bundle. Omitting shells, compilers, and build secrets keeps those files out of the final image layers, and switching to a dedicated non-root USER runs the application under an unprivileged UID rather than UID 0 (root). [src:docker-multistage]

## Picture

```quarry-visual
caption: In this illustrative comparison, the example images are 95.3% smaller for Multi (42 MB) and 98.0% smaller for Distro (18 MB) than for Full SDK (890 MB); the chart measures image size only. [src:docker-multistage]
alt: 'Bar chart of illustrative container image sizes in megabytes: Full SDK at 890 MB, Slim at 240 MB, Multi at 42 MB, and Distro at 18 MB. [src:docker-multistage]'
text: Keeping compilers and test tools out of the final stage omits unused build binaries from the shipped image layers. [src:docker-multistage]
drawing:
  kind: vega_lite
  params:
    spec:
      title: Image size by Dockerfile strategy
      data:
        values:
        - stage: Full SDK
          mb: 890
        - stage: Slim
          mb: 240
        - stage: Multi
          mb: 42
        - stage: Distro
          mb: 18
      mark: bar
      encoding:
        x:
          field: stage
          type: nominal
          sort: null
          title: Base image strategy
        "y":
          field: mb
          type: quantitative
          title: Size (MB)
  alt: 'Bar chart comparing illustrative container image sizes: Full SDK 890 MB, Slim 240 MB, Multi 42 MB, Distro 18 MB. [src:docker-multistage]'
```

![Bar chart comparing illustrative container image sizes: Full SDK 890 MB, Slim 240 MB, Multi 42 MB, Distro 18 MB.](./assets/diagrams/dockerfiles-caching-and-multi-stage-picture-1.svg)

## Why it works

Single-stage SDK images carry compilers, shells, and OS packages that the runtime process does not invoke, and often default to UID 0 (root). Ordering lockfile installation before source copy and using multi-stage builds separates build tools from the final runtime layers. [src:docker-multistage] [src:helsinki-docker]

## The rule

Pin base image tags or digests, exclude local clutter with .dockerignore, copy lockfiles and install dependencies before app source, copy only runtime artifacts into a minimal final stage, and switch to a non-root USER. [src:docker-multistage]

## How to do it

1. Create a .dockerignore file excluding .git, local build outputs, tests, and secret files like .env. [src:helsinki-docker]
2. In the builder stage, COPY package lockfiles first and run dependency installation before COPY . . so code-only edits can reuse cached dependency layers when the build cache is warm and dependency inputs are unchanged. [src:docker-multistage]
3. Start a clean final stage from a pinned slim or distroless base image and COPY --from=builder only the compiled artifact. [src:docker-multistage]
4. Create or select an unprivileged numeric UID (such as USER 65532:65532 or USER 10001) and launch the binary with exec-form ENTRYPOINT or CMD. [src:docker-multistage]

## Worked example

```quarry-example
- id: cloud-and-devops/containers-and-local-stacks/dockerfiles-caching-and-multi-stage/multi-stage-go-dockerfile
  title: Cache-friendly, non-root multi-stage Dockerfile with .dockerignore
  code: |-
    # File 1: .dockerignore
    .git
    .env
    *.md
    *_test.go
    tests/
    tmp/

    # File 2: Dockerfile
    # syntax=docker/dockerfile:1
    FROM golang:1.23-alpine AS builder
    WORKDIR /src
    COPY go.mod go.sum ./
    RUN go mod download
    COPY . .
    RUN CGO_ENABLED=0 GOOS=linux go build -o /out/orders ./cmd/orders

    FROM gcr.io/distroless/static-debian12:nonroot
    WORKDIR /app
    COPY --from=builder /out/orders /app/orders
    USER 65532:65532
    EXPOSE 8080
    ENTRYPOINT ["/app/orders"]
  stdin: ""
  output: ""
  text: 'These two separate files (a .dockerignore and a multi-stage Dockerfile; # syntax=docker/dockerfile:1 is line 1 of the Dockerfile) emit no runtime output on their own. The .dockerignore excludes local clutter, test files, and secret files (.git, .env, *.md, *_test.go, tests/, tmp/) from the build context before COPY . . runs. With a warm cache and unchanged go.mod and go.sum, the dependency steps can reuse cache after a source edit, and BuildKit can also reuse the final COPY layer if the rebuilt binary bytes are unchanged. The final image retains the distroless base filesystem, copies only the compiled binary from the builder stage, and runs as UID 65532 (nonroot). [src:docker-multistage]'
```

## Trace

```quarry-trace
caption: Trace what happens to cache hits, size, and shipped contents under four Dockerfile patterns. [src:docker-multistage]
columns:
- Dockerfile pattern
- Cache or size effect
- Shipped image effect
rows:
- cells:
  - COPY . . before install
  - Edits in COPY . . can invalidate install cache
  - Copying source before installation can ship the same files as copying it afterward
  text: Changes to files included in COPY . . can invalidate the cached install step (a build-cache effect), even when the shipped image files match copying source after installation. [src:helsinki-docker]
- cells:
  - Missing .dockerignore
  - Can send .git and .env to builder if present
  - Can accidentally bake secrets into layers
  text: If .git and .env are present in the build context and no applicable ignore rule excludes them, they can be sent to the builder; files copied into a layer remain readable in that earlier layer even if deleted later. [src:docker-multistage]
- cells:
  - Multi-stage final COPY
  - Leaves behind compilers and build caches from the builder stage unless the final stage copies them
  - Final stage keeps its base image files plus copied artifacts
  text: Compilers and build caches stay in the builder stage unless explicitly copied, while the shipped image still contains files from its chosen final base image and any later instructions in the final stage. [src:docker-multistage]
- cells:
  - USER 65532 (nonroot)
  - No extra runtime layers
  - Runs process without root UID inside container
  text: Runs the application process under an unprivileged UID inside the container namespace instead of UID 0. [src:docker-multistage]
```

## The trap

Deleting a secret file in a later RUN rm secret.key layer does NOT remove it from the image: every layer in an OCI image is immutable, so anyone can extract secret.key from the earlier layer tarball. Never copy credentials into an image; pass build-time tokens only through BuildKit secret mounts and inject runtime secrets at startup. [src:docker-multistage]

## Quick checks

```quarry-quick
- id: cloud-and-devops/containers-and-local-stacks/dockerfiles-caching-and-multi-stage/qc-cache-order
  q: Why should COPY package.json package-lock.json and RUN npm ci appear before COPY . . in a Dockerfile?
  a: So source code edits do not invalidate the cached dependency-installation layer.
  why: Docker invalidates the cache for a layer and every layer below it whenever an input file changes.
  cite: helsinki-docker
- id: cloud-and-devops/containers-and-local-stacks/dockerfiles-caching-and-multi-stage/qc-rm-secret
  q: In a single-stage Dockerfile (or the exported final stage of a multi-stage build), an engineer copies an API key into a layer and deletes it with RUN rm /tmp/key on the next line. Is the key removed from the image pulled by others?
  a: No; the key remains intact inside the earlier immutable image layer and is only hidden by a whiteout marker in the later layer.
  why: Every layer is shipped in the image manifest and can be unpacked independently.
  cite: docker-multistage
- id: cloud-and-devops/containers-and-local-stacks/dockerfiles-caching-and-multi-stage/qc-multistage
  q: What changes in the shipped container image when you use a multi-stage Dockerfile with a minimal or distroless final stage?
  a: Build tools, compilers, package managers, and shells stay in the builder stage and are excluded from the shipped image layers.
  why: Only the final stage's layers are exported to the registry and deployed to production.
  cite: docker-multistage
```
