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
  - id: docker-what-is-a-container
    publisher: Docker
    title: 'Docker guides: What is a container?'
    url: https://docs.docker.com/learn/content/what-is-a-container/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: docker-engine-security
    publisher: Docker
    title: Docker Engine security
    url: https://docs.docker.com/engine/security/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: kernel-cgroup-v2
    publisher: The Linux Kernel documentation
    title: Control Group v2
    url: https://docs.kernel.org/admin-guide/cgroup-v2.html
    accessed: "2026-12-24"
    license: GPL-2.0
  - id: container-startup-study
    publisher: SCITEPRESS
    title: Comparative Performance Study of Lightweight Hypervisors Used in Container Environment
    url: https://www.scitepress.org/Papers/2021/104405/104405.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "3.1 Low Level Aspect"
  - id: ostep-address-spaces
    publisher: University of Wisconsin-Madison
    title: 'Operating Systems: Three Easy Pieces, chapter 13: The Abstraction: Address Spaces'
    url: https://pages.cs.wisc.edu/~remzi/OSTEP/vm-intro.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: "13.4 Goals"
  - id: docker-resource-constraints
    publisher: Docker
    title: 'Docker Engine: Resource constraints'
    url: https://docs.docker.com/engine/containers/resource_constraints/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: oci-image-config
    publisher: Open Container Initiative
    title: 'OCI Image Format Specification: OCI Image Configuration'
    url: https://github.com/opencontainers/image-spec/blob/main/config.md
    accessed: "2026-12-24"
    license: Apache-2.0
  - id: docker-image-layers
    publisher: Docker
    title: 'Docker guides: How image layers and the build cache work'
    url: https://docs.docker.com/learn/content/how-image-layers-and-the-build-cache-work/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: docker-overlayfs
    publisher: Docker
    title: 'Docker Engine: OverlayFS storage driver'
    url: https://docs.docker.com/engine/storage/drivers/overlayfs-driver/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: docker-multi-container-app
    publisher: Docker
    title: 'Docker guides: Run a multi-container app with Docker Compose'
    url: https://docs.docker.com/learn/content/run-a-multi-container-app-with-compose/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: aws-container-lens-selection
    publisher: Amazon Web Services
    title: 'AWS Well-Architected Framework, Container Build Lens: Selection'
    url: https://docs.aws.amazon.com/wellarchitected/latest/container-build-lens/selection.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: owasp-docker-security
    publisher: OWASP
    title: 'OWASP Cheat Sheet Series: Docker Security Cheat Sheet'
    url: https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
  - id: dockerfile-reference
    publisher: Docker
    title: 'Docker Docs: Dockerfile reference'
    url: https://docs.docker.com/reference/dockerfile/#entrypoint
    accessed: "2026-12-24"
    license: All rights reserved
  - id: docker-runmetrics
    publisher: Docker
    title: 'Docker Engine: Runtime metrics'
    url: https://docs.docker.com/engine/containers/runmetrics/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: aws-containers-vs-vms
    publisher: Amazon Web Services
    title: What's the Difference Between Containers and Virtual Machines?
    url: https://aws.amazon.com/compare/the-difference-between-containers-and-virtual-machines/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: owasp-nodejs-docker
    publisher: OWASP
    title: 'OWASP Cheat Sheet Series: NodeJS Docker Cheat Sheet'
    url: https://cheatsheetseries.owasp.org/cheatsheets/NodeJS_Docker_Cheat_Sheet.html
    accessed: "2026-12-24"
    license: CC BY-SA 4.0
---

# Namespaces, cgroups and images

## In plain words

A Linux container is an ordinary host process isolated by kernel namespaces, placed in cgroups that can limit its CPU, memory, and I/O, and backed by stacked read-only image layers with a thin writable top layer. [src:docker-what-is-a-container] [src:docker-engine-security] Because containers skip booting a separate guest operating system, container startup avoids guest OS boot time, though startup time depends on factors such as the size of the image and its configuration files, and density on the memory footprint of each container. [src:docker-what-is-a-container] [src:container-startup-study]

Unlike virtual machines that boot a full guest operating system on IaaS hypervisors, containers share the host Linux kernel while isolating processes. [src:docker-what-is-a-container] Operating-system virtual memory already isolates each process's address space, and Linux namespaces extend that isolation to filesystems, process trees, and networks. [src:ostep-address-spaces] [src:linux-namespaces] Meanwhile, cgroups v2 meter CPU, memory, and I/O and cap them once a limit is set; when a container reaches its memory limit, the kernel first reclaims what memory it can, and when that is not enough its OOM killer ends processes inside that cgroup, though shared-kernel workloads still require host capacity planning. [src:kernel-cgroup-v2] [src:docker-resource-constraints]

Container images follow the OCI format as an ordered stack of immutable read-only layers. A storage driver such as Docker's OverlayFS driver merges them into one copy-on-write filesystem. [src:oci-image-config] [src:docker-image-layers] [src:docker-overlayfs] Two containers on one host that use the same base image share those read-only bytes on disk and in page cache, while each running container gets its own thin writable layer. [src:docker-image-layers] [src:docker-overlayfs] Running one main process per container keeps PID 1 signal delivery direct and lets an orchestrator scale, restart, and upgrade each service independently, [src:docker-multi-container-app] [src:owasp-nodejs-docker] whereas bundling multiple services into one container couples their deployment, scaling, and container-level restarts, and calls for an in-container supervisor. [src:docker-multi-container-app] [src:aws-container-lens-selection]

## Picture

```quarry-visual
caption: Containers share the host Linux kernel while namespaces isolate views, cgroups can cap resources, and images stack read-only layers. [src:docker-what-is-a-container] [src:docker-engine-security]
alt: Top-down flowchart showing Host Linux Kernel feeding Namespaces and Cgroups, which isolate Container A and Container B, each adding a thin RW layer over shared RO image layers.
text: Sharing the host kernel skips booting a guest OS while copy-on-write layers let multiple containers reference one base image on disk. [src:docker-what-is-a-container] [src:docker-overlayfs]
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
  alt: Flowchart from Host Linux Kernel to Namespaces + Cgroups, branching to Container A RW and Container B RW, both pointing down to Shared RO Image.
```

![Flowchart from Host Linux Kernel to Namespaces + Cgroups, branching to Container A RW and Container B RW, both pointing down to Shared RO Image.](./assets/diagrams/linux-namespaces-cgroups-and-images-picture-1.svg)

## Why it works

Treating a container like a miniature virtual machine (packing SSH daemons, cron, and multiple apps into one image) couples unrelated components under one container lifecycle and calls for a process supervisor to run them. [src:docker-multi-container-app] [src:aws-container-lens-selection] Knowing the kernel primitives also clarifies why one kernel vulnerability can put many containers on a shared host at risk. [src:owasp-docker-security]

## The rule

Run one primary foreground process per container, set explicit CPU and memory cgroup limits, and rely on shared read-only image layers for reproducible runtime environments. [src:aws-container-lens-selection] [src:owasp-docker-security] [src:docker-what-is-a-container]

## How to do it

1. Split auxiliary concerns such as a web server, background worker, and database into separate containers rather than bundling them into one image. [src:docker-multi-container-app]
2. Configure explicit memory and CPU limits (such as --memory=256m --cpus=0.5) on the container launch command before starting the container so cgroups cap its memory and CPU share. [src:docker-resource-constraints] [src:kernel-cgroup-v2]
3. Launch the container with its main process in the foreground as PID 1 using exec form (["node", "server.js"]) so SIGTERM reaches the app directly. [src:dockerfile-reference]
4. After starting the container, inspect its namespace view (such as PIDs via docker exec cache-1 ps, when the image includes ps) and live usage (via docker stats cache-1) so you verify what is isolated from the host. [src:linux-namespaces] [src:docker-runmetrics]

## Worked example

```quarry-example
- id: cloud-and-devops/containers-and-local-stacks/linux-namespaces-cgroups-and-images/run-bounded-container
  title: Running a resource-bounded container and inspecting its isolated view
  code: |-
    # Run one foreground process with explicit cgroup limits
    docker run -d --name cache-1 \
      --memory=256m --cpus=0.5 \
      --read-only --tmpfs /tmp:size=32m \
      redis:7-alpine

    # The same process: its PID inside the container, then its PID on the host
    docker exec cache-1 ps -o pid,comm
    docker inspect --format "{{.State.Pid}}" cache-1
    docker stats --no-stream --format "{{.Name}} {{.MemUsage}} {{.CPUPerc}}" cache-1
  stdin: ""
  output: |-
    Illustrative output (docker run -d prints the new container ID, ps lists itself, and docker stats reports live measurements):
    9f8c2a1b3e4d5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f0a
    PID   COMMAND
        1 redis-server
       14 ps
    48213
    cache-1 4.2MiB / 256MiB 0.40%
  text: The commands set a 256 MiB memory limit, a half-CPU quota, and a read-only root filesystem with a writable tmpfs mount at /tmp, and docker run -d prints the created container ID. Inside the container's PID namespace redis-server runs as PID 1, because the image's start script replaces itself with the server through exec. A start script that launches the app without exec can stay PID 1 itself. [src:dockerfile-reference] On the Linux host the same process has another PID, 48213 here, which docker inspect prints. ps and docker stats reflect live runtime output.
```

## Trace

```quarry-trace
caption: Compare containers and virtual machines across four isolation and overhead dimensions.
columns:
- Property
- Virtual machine
- Linux container
rows:
- cells:
  - Kernel
  - Own guest OS kernel
  - Shares host Linux kernel
  text: Every container on a host runs on that host's kernel, so a program that needs another kernel needs another host or a virtual machine. [src:docker-what-is-a-container] [src:linux-namespaces]
- cells:
  - Startup time
  - Varies; includes guest OS boot
  - Varies; skips guest OS boot
  text: When the image is not on the host yet, getting it there adds to the wait. [src:docker-image-layers]
- cells:
  - Disk footprint
  - Each VM disk image has a workload-dependent size
  - Shared read-only layers (size varies by image)
  text: The container runtime can reuse stored image layers across containers, and OverlayFS lets containers share those read-only lower layers, though both VM disk images and shared container layers can exceed a gigabyte. [src:docker-image-layers] [src:docker-overlayfs] [src:aws-containers-vs-vms]
- cells:
  - Resource cap
  - Hypervisor vCPU/RAM slice
  - Linux cgroups CPU/RAM limit
  text: Without cgroup limits, one container can consume all host memory. [src:docker-resource-constraints] [src:docker-engine-security]
```

## The trap

Using shell form CMD node server.js instead of exec form CMD ["node", "server.js"] starts the app through /bin/sh, which can stay PID 1 in front of it. [src:dockerfile-reference] [src:owasp-nodejs-docker] When the orchestrator sends SIGTERM during a rolling deploy, a shell that stays PID 1 often fails to forward the signal, delaying shutdown until a hard SIGKILL drops active user requests. [src:owasp-nodejs-docker] [src:dockerfile-reference]

## Quick checks

```quarry-quick
- id: cloud-and-devops/containers-and-local-stacks/linux-namespaces-cgroups-and-images/qc-ns-vs-cgroup
  q: What is the distinct role of Linux namespaces versus Linux cgroups in running a container?
  a: Namespaces control what a process can see (PIDs, mounts, network), while cgroups control how much CPU, memory, and I/O it can use.
  why: The two are separate kernel mechanisms, so a process can be isolated without a limit or limited without being isolated.
  cite: linux-namespaces
- id: cloud-and-devops/containers-and-local-stacks/linux-namespaces-cgroups-and-images/qc-one-process
  q: Why is bundling an API server and a PostgreSQL database into the same container discouraged?
  a: Putting both services in one container couples their deployment, scaling, upgrades, and container-level restarts; separate containers let the orchestrator manage each service independently.
  why: In a combined container, one health check has to cover both programs, and restarting the container for one of them stops the other too.
  cite: docker-multi-container-app
- id: cloud-and-devops/containers-and-local-stacks/linux-namespaces-cgroups-and-images/qc-cow-layers
  q: If five containers on one host run from the same base image whose read-only image layers total 120 MB without modifying base files, how many copies of those 120 MB read-only layers are stored on disk?
  a: One shared copy of the 120 MB read-only layers, plus a thin writable layer per container.
  why: Each writable layer holds only what its own container changes, so unchanged base files are not copied.
  cite: docker-image-layers
```
