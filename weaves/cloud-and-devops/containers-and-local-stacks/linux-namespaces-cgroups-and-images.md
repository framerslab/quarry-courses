---
id: "35065ead-d80d-5d92-924c-e295a5699d5f"
slug: linux-namespaces-cgroups-and-images
title: Namespaces, cgroups and images
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: cloud-and-devops/containers-and-local-stacks/linux-namespaces-cgroups-and-images
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: linux-namespaces
    publisher: Linux man-pages project
    title: namespaces(7) - Overview of Linux namespaces
    url: https://man7.org/linux/man-pages/man7/namespaces.7.html
    accessed: "2026-12-09"
  - id: linux-cgroups
    publisher: Linux man-pages project
    title: cgroups(7) - Linux control groups
    url: https://man7.org/linux/man-pages/man7/cgroups.7.html
    accessed: "2026-12-09"
  - id: helsinki-docker
    publisher: University of Helsinki
    title: 'DevOps with Docker: Containers and Images'
    url: https://devopswithdocker.com/
    accessed: "2026-12-09"
  - id: devops-se-one-proc
    publisher: Stack Exchange
    title: 'DevOps Stack Exchange: Why it is recommended to run only one process in a container'
    url: https://devops.stackexchange.com/questions/447/why-it-is-recommended-to-run-only-one-process-in-a-container
    accessed: "2026-12-09"
---

# Namespaces, cgroups and images

## In plain words

A Linux container is an ordinary host process isolated by kernel namespaces, bounded in CPU, memory, and I/O by cgroups, and backed by stacked read-only image layers with a thin writable top layer. Because containers skip booting a separate guest operating system, container startup avoids guest OS boot time, though actual startup speed and density depend on the workload and runtime. [src:linux-namespaces] [src:linux-cgroups] [src:helsinki-docker]

Unlike virtual machines that boot a full guest operating system on IaaS hypervisors, containers share the host Linux kernel while isolating processes. Operating-system virtual memory already isolates each process's address space, and Linux namespaces extend that isolation to filesystems, process trees, and networks. Meanwhile, cgroups v2 meter and cap CPU, memory, and I/O allocations; when a container exceeds its memory limit, the kernel OOM killer targets processes inside that cgroup rather than letting it allocate unbounded host RAM, though shared-kernel workloads still require host capacity planning. [src:linux-namespaces] [src:linux-cgroups]

Container images follow the OCI format as an ordered stack of immutable read-only layers merged through a copy-on-write overlay filesystem. Two containers built from the same base image share those read-only bytes on disk and in page cache, while each running container gets its own thin writable layer. Running one main process per container keeps PID 1 signal delivery direct and lets an orchestrator scale, restart, and upgrade each service independently, whereas bundling multiple services into one container couples their deployment, scaling, and container-level restarts unless you add an in-container supervisor and custom health checks. [src:helsinki-docker] [src:devops-se-one-proc]

## Picture

```quarry-visual
caption: Containers share the host Linux kernel while namespaces isolate views, cgroups cap resources, and images stack read-only layers. [src:linux-namespaces] [src:linux-cgroups]
alt: Top-down flowchart showing Host Linux Kernel feeding Namespaces and Cgroups, which isolate Container A and Container B, each adding a thin RW layer over shared RO image layers. [src:linux-namespaces] [src:linux-cgroups]
text: Sharing the host kernel skips booting a guest OS while copy-on-write layers let multiple containers reference one base image on disk. [src:helsinki-docker]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        K[Host Linux Kernel] --> NS[Namespaces + Cgroups]
        NS --> CA[Container A: RW]
        NS --> CB[Container B: RW]
        CA --> RO[(Shared RO Image)]
        CB --> RO
    title: Container kernel and layer model
  alt: Flowchart from Host Linux Kernel to Namespaces + Cgroups, branching to Container A RW and Container B RW, both pointing down to Shared RO Image. [src:linux-namespaces] [src:helsinki-docker]
```

![Flowchart from Host Linux Kernel to Namespaces + Cgroups, branching to Container A RW and Container B RW, both pointing down to Shared RO Image.](./assets/diagrams/linux-namespaces-cgroups-and-images-picture-1.svg)

## Why it works

Treating a container like a miniature virtual machine (packing SSH daemons, cron, and multiple apps into one image) couples unrelated components under one container lifecycle, complicates health checks, and requires a supervisor to manage crashes. Knowing the kernel primitives also clarifies why kernel vulnerabilities affect every container on a shared host. [src:devops-se-one-proc] [src:linux-namespaces]

## The rule

Run one primary foreground process per container, set explicit CPU and memory cgroup limits, and rely on shared read-only image layers for reproducible runtime environments. [src:linux-cgroups] [src:devops-se-one-proc]

## How to do it

1. Split auxiliary concerns such as a web server, background worker, and database into separate containers rather than bundling them into one image. [src:devops-se-one-proc]
2. Configure explicit memory and CPU limits (such as --memory=256m --cpus=0.5) on the container launch command before starting the container so cgroups cap its memory and CPU share. [src:linux-cgroups]
3. Launch the container with its main process in the foreground as PID 1 using exec form (["node", "server.js"]) so SIGTERM reaches the app directly. [src:helsinki-docker]
4. After starting the container, inspect its namespace view (such as PIDs via docker exec ps) and live usage (via docker stats) so you verify what is isolated from the host. [src:linux-namespaces]

## Worked example

```quarry-example
- id: cloud-and-devops/containers-and-local-stacks/linux-namespaces-cgroups-and-images/run-bounded-container
  title: Running a resource-bounded container and inspecting its isolated view
  code: |-
    # Run one foreground process with explicit cgroup limits
    docker run -d --name api-1 \
      --memory=256m --cpus=0.5 \
      --read-only --tmpfs /tmp:size=32m \
      registry.example/orders-api:1.4.2

    # Inspect PID namespace inside container vs host
    docker exec api-1 ps -eo pid,comm
    docker stats --no-stream --format "{{.Name}} {{.MemUsage}} {{.CPUPerc}}" api-1
  stdin: ""
  output: |-
    Illustrative output (docker run -d prints the new container ID; the image entrypoint determines which process is PID 1, ps lists itself, and docker stats reports live measurements): [src:linux-namespaces] [src:linux-cgroups]
    9f8c2a1b3e4d5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f0a
    PID COMMAND
      1 orders-api
     14 ps
    api-1 48.2MiB / 256MiB 3.40%
  text: The commands set a 256 MiB memory limit, a half-CPU quota, and a read-only root filesystem with a writable tmpfs mount at /tmp, and docker run -d prints the created container ID. Inside the container's PID namespace, whichever process the image entrypoint launches runs as PID 1 (orders-api in this illustrative image), while ps and docker stats reflect live runtime output. [src:linux-namespaces] [src:linux-cgroups]
```

## Trace

```quarry-trace
caption: Compare containers and virtual machines across four isolation and overhead dimensions. [src:linux-namespaces] [src:helsinki-docker]
columns:
- Property
- Virtual machine
- Linux container
rows:
- cells:
  - Kernel
  - Own guest OS kernel
  - Shares host Linux kernel
  text: Hardware hypervisors isolate guest kernels; containers isolate via namespaces. [src:linux-namespaces]
- cells:
  - Startup time
  - Varies; includes guest OS boot
  - Varies; skips guest OS boot
  text: Startup time varies with the workload and runtime. Containers skip guest OS boot, but neither startup range is guaranteed. [src:helsinki-docker]
- cells:
  - Disk footprint
  - Each VM disk image has a workload-dependent size
  - Shared read-only layers (size varies by image)
  text: The container runtime can reuse stored image layers across containers, and OverlayFS lets containers share those read-only lower layers, though both VM disk images and shared container layers vary in size by workload and can exceed a gigabyte. [src:helsinki-docker]
- cells:
  - Resource cap
  - Hypervisor vCPU/RAM slice
  - Linux cgroups CPU/RAM limit
  text: Without cgroup limits, one container can consume all host memory. [src:linux-cgroups]
```

## The trap

Using shell form CMD node server.js instead of exec form CMD ["node", "server.js"] wraps the app inside /bin/sh as PID 1. When the orchestrator sends SIGTERM during a rolling deploy, /bin/sh often fails to forward the signal, delaying shutdown until a hard SIGKILL drops active user requests. [src:helsinki-docker] [src:devops-se-one-proc]

## Quick checks

```quarry-quick
- id: cloud-and-devops/containers-and-local-stacks/linux-namespaces-cgroups-and-images/qc-ns-vs-cgroup
  q: What is the distinct role of Linux namespaces versus Linux cgroups in running a container?
  a: Namespaces control what a process can see (PIDs, mounts, network), while cgroups control how much CPU, memory, and I/O it can use.
  why: Isolation of visibility (namespaces) and isolation of resource consumption (cgroups) are two separate kernel mechanisms.
  cite: linux-namespaces
- id: cloud-and-devops/containers-and-local-stacks/linux-namespaces-cgroups-and-images/qc-one-process
  q: Why is bundling an API server and a PostgreSQL database into the same container discouraged?
  a: Putting both services in one container couples their deployment, scaling, upgrades, and container-level restarts; separate containers let the orchestrator manage each service independently.
  why: Running one concern per container lets orchestrators manage each service independently, whereas a combined container would need a custom health check to identify which service failed and an in-container supervisor to restart processes individually.
  cite: devops-se-one-proc
- id: cloud-and-devops/containers-and-local-stacks/linux-namespaces-cgroups-and-images/qc-cow-layers
  q: If five containers run from the same base image whose read-only image layers total 120 MB without modifying base files, how many copies of those 120 MB read-only layers are stored on disk?
  a: One shared copy of the 120 MB read-only layers, plus a thin writable layer per container.
  why: Overlay copy-on-write filesystems share immutable image layers across all containers derived from the same image.
  cite: helsinki-docker
```
