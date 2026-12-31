---
id: "56fe800f-2150-551f-9f25-8cbf2e61ef0d"
slug: overview
title: Containers and local stacks
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/containers-and-local-stacks
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - linux-namespaces-cgroups-and-images
  - dockerfiles-caching-and-multi-stage
  - compose-networks-and-healthchecks
  - volumes-bind-mounts-and-stateless-apps
---

# Containers and local stacks

## The story

Understand how Linux namespaces, cgroups, and layered images package reproducible software while sharing the host kernel, write lean non-root multi-stage Dockerfiles, and wire multi-container stacks with networks, health checks, and persistent volumes.

## Vocabulary

```quarry-vocab
- id: cloud-and-devops/containers-and-local-stacks/term/namespace
  term: Linux namespace
  plain: A kernel feature that partitions global system resources (such as process IDs, network interfaces, and mount trees) so processes inside a container see only their own isolated view.
- id: cloud-and-devops/containers-and-local-stacks/term/cgroup
  term: Control group (cgroup)
  plain: A Linux kernel mechanism that meters and enforces CPU, memory, and I/O limits across a group of processes.
- id: cloud-and-devops/containers-and-local-stacks/term/image-layer
  term: Image layer
  plain: An immutable, content-addressed filesystem diff, produced by a Dockerfile instruction that changes files. The stacked layers together form a container image's filesystem.
- id: cloud-and-devops/containers-and-local-stacks/term/multi-stage-build
  term: Multi-stage build
  plain: A Dockerfile using multiple FROM stages so compilers and build tools stay in an early builder stage while only compiled artifacts are copied into a minimal final runtime image.
- id: cloud-and-devops/containers-and-local-stacks/term/named-volume
  term: Named volume
  plain: Storage managed by the container runtime outside a container's ephemeral writable layer so state survives container deletion and image upgrades.
- id: cloud-and-devops/containers-and-local-stacks/term/backing-service
  term: Backing service
  plain: Any service an application uses over the network (such as a database, cache, queue, or mail server), reached through a URL or credentials kept in its configuration.
```
