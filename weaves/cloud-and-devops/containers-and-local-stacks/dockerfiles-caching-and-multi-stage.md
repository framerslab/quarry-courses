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
  - id: docker-first-dockerfile
    publisher: Docker
    title: 'Docker guides: Write your first Dockerfile'
    url: https://docs.docker.com/learn/content/write-your-first-dockerfile/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: docker-image-layers
    publisher: Docker
    title: 'Docker guides: How image layers and the build cache work'
    url: https://docs.docker.com/learn/content/how-image-layers-and-the-build-cache-work/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: docker-build-cache
    publisher: Docker
    title: 'Docker Build: Docker build cache'
    url: https://docs.docker.com/build/cache/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: docker-shrink-image
    publisher: Docker
    title: 'Docker guides: Shrink your image with multi-stage builds'
    url: https://docs.docker.com/learn/content/shrink-your-image-with-multi-stage-builds/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: distroless
    publisher: Google
    title: Distroless container images
    url: https://github.com/GoogleContainerTools/distroless
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: docker-best-practices
    publisher: Docker
    title: 'Docker Build: Building best practices'
    url: https://docs.docker.com/build/building/best-practices/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: buildkit-solver
    publisher: Moby project
    title: 'BuildKit developer documentation: Buildkit solver design'
    url: https://github.com/moby/buildkit/blob/master/docs/dev/solver.md
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: docker-overlayfs
    publisher: Docker
    title: 'Docker Engine: OverlayFS storage driver'
    url: https://docs.docker.com/engine/storage/drivers/overlayfs-driver/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: oci-image-layer
    publisher: Open Container Initiative
    title: 'OCI Image Format Specification: Image Layer Filesystem Changeset'
    url: https://github.com/opencontainers/image-spec/blob/main/layer.md
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: owasp-nodejs-docker
    publisher: OWASP
    title: 'OWASP Cheat Sheet Series: NodeJS Docker Cheat Sheet'
    url: https://cheatsheetseries.owasp.org/cheatsheets/NodeJS_Docker_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: docker-running-containers
    publisher: Docker
    title: 'Docker Engine: Running containers'
    url: https://docs.docker.com/engine/containers/run/#user
    accessed: "2026-12-24"
    license: All rights reserved
    section: User
  - id: docker-build-secrets
    publisher: Docker
    title: 'Docker Build: Build secrets'
    url: https://docs.docker.com/build/building/secrets/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: owasp-docker-security
    publisher: OWASP
    title: 'OWASP Cheat Sheet Series: Docker Security Cheat Sheet'
    url: https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: docker-build-context
    publisher: Docker
    title: 'Docker Build: Build context'
    url: https://docs.docker.com/build/concepts/context/
    accessed: "2026-12-28"
    license: All rights reserved
    section: ".dockerignore files"
  - id: docker-cache-invalidation
    publisher: Docker
    title: 'Docker Build: Build cache invalidation'
    url: https://docs.docker.com/build/cache/invalidation/
    accessed: "2026-12-28"
    license: All rights reserved
---

# Multi-stage Dockerfiles and security

## In plain words

A Dockerfile defines the build recipe for an image; copying the dependency manifest and lockfile and installing packages before copying application source lets the builder reuse cached dependency layers when lockfiles stay unchanged and only application source changes, [src:docker-first-dockerfile] [src:docker-image-layers] while a multi-stage build keeps compilers out of the final image, a distroless base also leaves out the package manager, and a USER instruction that names an unprivileged user keeps the application from running as root. [src:docker-shrink-image] [src:distroless] [src:docker-best-practices]

When the builder has a cache, it reuses an instruction's result while the base image, the steps before it, and its own text stay the same and, for COPY and ADD, the copied files do too. A RUN instruction is not checked against what it downloads, so an unchanged install command keeps its old result. [src:docker-image-layers] [src:docker-cache-invalidation] An instruction that changes files adds a read-only layer; EXPOSE and CMD change none and only set metadata. [src:docker-image-layers] Once a layer in a stage changes, subsequent layers in that stage invalidate and rebuild, though a separate final stage can still reuse a COPY --from=builder layer in BuildKit when the rebuilt binary bytes are unchanged. [src:docker-image-layers] [src:buildkit-solver] Deleting a file in a later layer only records an overlay whiteout marker to hide it in the merged filesystem while leaving the original file bytes inside the earlier layer tarball. [src:docker-overlayfs] [src:oci-image-layer] A .dockerignore file keeps the paths it lists, such as .git, node_modules, and .env files, out of the build context. [src:docker-image-layers] [src:docker-first-dockerfile] [src:owasp-nodejs-docker]

Multi-stage Dockerfiles declare an early builder stage with a full compiler toolchain, then start a clean final FROM stage using a slim or distroless base and COPY only the compiled binary or production bundle. [src:docker-multistage] [src:docker-shrink-image] [src:distroless] Omitting shells, compilers, and build secrets keeps those files out of the final image layers. [src:distroless] [src:owasp-nodejs-docker]

## Picture

```quarry-visual
caption: In this illustrative comparison, the example images are 95.3% smaller for Multi (42 MB) and 98.0% smaller for Distro (18 MB) than for Full SDK (890 MB); the chart measures image size only.
alt: 'Bar chart of illustrative container image sizes in megabytes: Full SDK at 890 MB, Slim at 240 MB, Multi at 42 MB, and Distro at 18 MB.'
text: Size is one gain. A new host may also download less before it can start the container. [src:docker-shrink-image]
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
  alt: 'Bar chart comparing illustrative container image sizes: Full SDK 890 MB, Slim 240 MB, Multi 42 MB, Distro 18 MB.'
```

![Bar chart comparing illustrative container image sizes: Full SDK 890 MB, Slim 240 MB, Multi 42 MB, Distro 18 MB.](./assets/diagrams/dockerfiles-caching-and-multi-stage-picture-1.svg)

## Why it works

Single-stage SDK images carry compilers, shells, and OS packages that the runtime process does not invoke, and often default to UID 0 (root). An attacker who breaks into such a container finds those tools and root rights waiting. [src:docker-shrink-image] [src:docker-running-containers]

## The rule

Pin the base image to a version tag, or to a digest when it must not change at all, exclude local clutter with .dockerignore, copy manifests and lockfiles and install dependencies before app source, copy only runtime artifacts into a minimal final stage, and switch to a non-root USER. [src:docker-best-practices] [src:docker-shrink-image]

## How to do it

1. Create a .dockerignore file excluding .git, local build outputs, tests, and secret files like .env. [src:docker-first-dockerfile] [src:owasp-nodejs-docker]
2. In the builder stage, COPY the dependency manifest and its lockfile first (such as package.json and package-lock.json) and run dependency installation before COPY . . so code-only edits can reuse cached dependency layers when the build cache is warm and dependency inputs are unchanged. [src:docker-image-layers]
3. Start a clean final stage from a pinned slim or distroless base image and COPY --from=builder only the compiled artifact. [src:docker-shrink-image] [src:distroless] [src:docker-best-practices]
4. Create or select an unprivileged numeric UID (such as USER 65532:65532 or USER 10001) and launch the binary with exec-form ENTRYPOINT or CMD. [src:docker-best-practices] [src:distroless]

## Worked example

```quarry-example
- id: cloud-and-devops/containers-and-local-stacks/dockerfiles-caching-and-multi-stage/multi-stage-go-dockerfile
  title: Cache-friendly, non-root multi-stage Dockerfile with .dockerignore
  code: |-
    # File 1: .dockerignore
    .git
    **/.env*
    *.md
    **/*_test.go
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
  text: 'These two separate files (a .dockerignore and a multi-stage Dockerfile; # syntax=docker/dockerfile:1 is line 1 of the Dockerfile) emit no runtime output on their own. The .dockerignore excludes local clutter, test files, and secret files (.git, **/.env*, *.md, **/*_test.go, tests/, tmp/) from the build context before COPY . . runs. A pattern that starts with **/ matches in every folder. [src:docker-build-context] With a warm cache and unchanged go.mod and go.sum, the dependency steps can reuse cache after a source edit, and BuildKit can also reuse the final COPY layer if the rebuilt binary bytes are unchanged. The final image retains the distroless base filesystem, copies only the compiled binary from the builder stage, and runs as UID 65532 (nonroot).'
```

## Trace

```quarry-trace
caption: Trace what happens to cache hits, size, and shipped contents under four Dockerfile patterns.
columns:
- Dockerfile pattern
- Cache or size effect
- Shipped image effect
rows:
- cells:
  - COPY . . before install
  - Edits in COPY . . can invalidate install cache
  - Copying source before installation can ship the same files as copying it afterward
  text: After an edit to a copied file, the dependencies can be downloaded and installed again, which makes the build slower. [src:docker-image-layers]
- cells:
  - Missing .dockerignore
  - Can send .git and .env to builder if present
  - Can accidentally bake secrets into layers
  text: In the stage that ships, COPY . . can write them into a layer, and whoever pulls the image can unpack that layer. [src:docker-first-dockerfile] [src:owasp-nodejs-docker]
- cells:
  - Multi-stage final COPY
  - Leaves behind compilers and build caches from the builder stage unless the final stage copies them
  - Final stage keeps its base image files plus copied artifacts
  text: 'The base image of the final stage then decides which tools remain: a distroless one leaves out the shell and the package manager. [src:docker-shrink-image] [src:distroless]'
- cells:
  - USER 65532 (nonroot)
  - No extra runtime layers
  - Runs process without root UID inside container
  text: Folders that belong to root are then usually closed to the app's writes, so give this UID the folders it has to write to. [src:docker-running-containers]
```

## The trap

Deleting a secret file in a later RUN rm secret.key layer does NOT remove it from the image: every layer in an OCI image is immutable, so whoever pulls it can extract secret.key from the earlier layer tarball. [src:docker-image-layers] [src:oci-image-layer] [src:owasp-nodejs-docker] Never copy credentials into an image; pass build-time tokens through BuildKit secret mounts and inject runtime secrets at startup. [src:docker-build-secrets] [src:owasp-docker-security]

## Quick checks

```quarry-quick
- id: cloud-and-devops/containers-and-local-stacks/dockerfiles-caching-and-multi-stage/qc-cache-order
  q: Why should COPY package.json package-lock.json ./ and RUN npm ci appear before COPY . . in a Dockerfile?
  a: So source code edits do not invalidate the cached dependency-installation layer.
  why: When a copied file changes, Docker rebuilds that COPY and every later instruction in the same stage.
  cite: docker-image-layers
- id: cloud-and-devops/containers-and-local-stacks/dockerfiles-caching-and-multi-stage/qc-rm-secret
  q: In a single-stage Dockerfile (or the exported final stage of a multi-stage build), an engineer copies an API key into a layer and deletes it with RUN rm /tmp/key on the next line. Is the key removed from the image pulled by others?
  a: No; the key remains intact inside the earlier immutable image layer and is only hidden by a whiteout marker in the later layer.
  why: An image is shipped as separate layers, so whoever pulls it can unpack the earlier layer on its own.
  cite: owasp-nodejs-docker
- id: cloud-and-devops/containers-and-local-stacks/dockerfiles-caching-and-multi-stage/qc-multistage
  q: What changes in the shipped container image when you use a multi-stage Dockerfile with a minimal or distroless final stage?
  a: Build tools and compilers stay in the builder stage and are excluded from the shipped image layers; a distroless final stage also leaves out the package manager and the shell.
  why: Only the final stage's layers are exported to the registry and deployed to production.
  cite: docker-multistage
```
