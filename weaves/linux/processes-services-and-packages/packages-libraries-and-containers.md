---
id: "3bcf0f5c-4bb5-5f48-9b9e-b18aea928c70"
slug: packages-libraries-and-containers
title: Packages, shared libs, containers
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/processes-services-and-packages/packages-libraries-and-containers
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: debian-pkg
    publisher: Raphael Hertzog & Roland Mas / Debian Project
    title: 'The Debian Administrator''s Handbook: Maintenance and Updates with APT'
    url: https://www.debian.org/doc/manuals/debian-handbook/
    accessed: "2026-12-09"
    license: GPLv2+ / CC BY-SA 3.0
  - id: arch-pacman
    publisher: Arch Linux Project
    title: 'ArchWiki: pacman'
    url: https://wiki.archlinux.org/title/Pacman
    accessed: "2026-12-09"
    license: GFDL 1.3
  - id: man-ldd
    publisher: Linux man-pages Project (man7.org)
    title: 'ldd(1): print shared object dependencies'
    url: https://man7.org/linux/man-pages/man1/ldd.1.html
    accessed: "2026-12-09"
    license: Linux man-pages
  - id: man-namespaces
    publisher: Linux man-pages Project (man7.org)
    title: 'namespaces(7): overview of Linux namespaces'
    url: https://man7.org/linux/man-pages/man7/namespaces.7.html
    accessed: "2026-12-09"
    license: Linux man-pages
---

# Packages, shared libs, containers

## In plain words

Linux distributions install, verify, and upgrade software through **package managers** (`apt`, `dnf`, `pacman`) backed by cryptographically signed repositories, link binaries against reusable **shared libraries** (`.so` files), and isolate workloads with **Linux containers** (namespaces and cgroups on one shared kernel) or **virtual machines** (a hypervisor running separate guest kernels). [src:debian-pkg] [src:man-ldd]

Each major distribution family pairs a low-level archive format with a dependency-resolving package manager: Debian and Ubuntu use `.deb` packages managed by `apt` (`apt update` refreshes index metadata, `apt install`/`apt upgrade` installs and upgrades packages); Fedora and RHEL derivatives use `.rpm` packages managed by `dnf`; and Arch Linux uses `pacman`. From configured repositories, all three resolve dependencies, track every file owned by a package, and verify package authenticity according to repository configuration (for example, APT verifies signed repository metadata and checks package hashes against that metadata). [src:debian-pkg] [src:arch-pacman]

Most Linux binaries are **dynamically linked** to shared libraries in `/usr/lib` (such as `libc.so.6` and `libssl.so.3`); `ldd /usr/bin/ssh` lists a trusted binary's shared library dependencies, `readelf -d` or `objdump -p` inspects direct `NEEDED` dependencies without running the binary, and `ldconfig` refreshes linker metadata (`/etc/ld.so.cache`) for libraries in configured directories. **Containers** isolate process trees, filesystems, and network stacks using kernel **namespaces** and account for and limit CPU and memory via **cgroups** while sharing the host kernel, whereas a **VM** runs under a hypervisor and boots its own guest kernel. [src:man-ldd] [src:man-namespaces]

## Picture

```quarry-visual
caption: Containers share the host kernel via namespaces and cgroups; VMs boot a guest kernel. [src:man-namespaces]
alt: 'A top-down comparison diagram: Host Linux kernel branches left to Namespaces and cgroups to Container app, and right to Hypervisor to Guest kernel to VM app. [src:man-namespaces]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        HK[Host Linux kernel] --> NS[Namespaces + cgroups]
        NS --> C1[Container app]
        HK --> HV[Hypervisor]
        HV --> GK[Guest kernel]
        GK --> V1[VM app]
    title: Containers vs virtual machines
  alt: 'Two-branch flowchart from Host Linux kernel: left path through Namespaces and cgroups to Container app; right path through Hypervisor and Guest kernel to VM app. [src:man-namespaces]'
```

![Two-branch flowchart from Host Linux kernel: left path through Namespaces and cgroups to Container app; right path through Hypervisor and Guest kernel to VM app.](./assets/diagrams/packages-libraries-and-containers-picture-1.svg)

## Why it works

Configured distribution repositories verify package metadata and track every file installed under system directories, so updates and removals follow package records rather than manual file tracking. [src:debian-pkg] When a dynamically linked program fails to launch with a missing `.so` error, checking its library resolution tells you whether a required runtime package is absent or whether `/etc/ld.so.cache` needs rebuilding with `sudo ldconfig` after configuring a custom library path. [src:man-ldd] Choosing between a container and a VM comes down to kernel requirements: workloads that must run a different OS kernel or kernel version require a hypervisor-backed VM, whereas workloads compatible with the host Linux kernel can be isolated as host processes using namespaces and cgroups. [src:man-namespaces]

## The rule

Prefer distribution packages over untracked manual installs, refresh APT indexes (`sudo apt update`) when needed before installing or upgrading, use `ldd` to inspect loader resolution only on trusted binaries, and inspect direct dependency names of untrusted binaries with a static ELF reader instead. [src:debian-pkg] [src:man-ldd]

## How to do it

1. Refresh local repository metadata when needed and install a package on Debian/Ubuntu with `sudo apt update && sudo apt install -y ripgrep` (or `sudo dnf install ripgrep` on Fedora/RHEL, `sudo pacman -Syu ripgrep` on Arch). [src:debian-pkg] [src:arch-pacman]
2. Find which installed package owns a file with `dpkg -S /usr/bin/awk` (Debian/Ubuntu) or `rpm -qf /usr/bin/awk` (Fedora/RHEL). [src:debian-pkg]
3. List the shared libraries a trusted executable links against with `ldd /usr/bin/curl` and look for any `not found` entries (use `readelf -d` or `objdump -p` for untrusted binaries). [src:man-ldd]
4. Rebuild the shared library cache after adding a custom library path in `/etc/ld.so.conf.d/` by running `sudo ldconfig`. [src:man-ldd]
5. Inspect active namespaces and cgroups of a process on the host via `lsns` and `cat /proc/PID/cgroup`. [src:man-namespaces]

## Worked example

```quarry-example
- id: linux/processes-services-and-packages/packages-libraries-and-containers/package-owner-and-ldd
  title: 'Sample transcript: identify the owning package of /usr/bin/ssh and inspect its shared libraries'
  code: |-
    dpkg -S /usr/bin/ssh
    ldd /usr/bin/ssh | grep -E 'linux-vdso|libcrypto|libz|libc\.so|ld-linux'
  stdin: ""
  output: "openssh-client: /usr/bin/ssh\n\tlinux-vdso.so.1 (0x00007ffd5c9f0000)\n\tlibcrypto.so.3 => /lib/x86_64-linux-gnu/libcrypto.so.3 (0x00007f4a1c200000)\n\tlibz.so.1 => /lib/x86_64-linux-gnu/libz.so.1 (0x00007f4a1c1e0000)\n\tlibc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f4a1bf00000)\n\t/lib64/ld-linux-x86-64.so.2 (0x00007f4a1c650000)\n"
  text: On a Debian-based host with `openssh-client` installed through APT, `dpkg -S /usr/bin/ssh` maps `/usr/bin/ssh` to `openssh-client`, while `ldd /usr/bin/ssh` filtered with `grep -E` prints the matching lines from that trusted binary's dependency listing (showing kernel-supplied `linux-vdso.so.1`, which has no filesystem path, resolved shared library paths such as `libcrypto`, `libz`, and `libc`, and the dynamic linker; exact SONAME versions, ordering, additional linked libraries such as GSSAPI, and load addresses depend on the installed build and runtime environment). [src:debian-pkg] [src:man-ldd]
```

## Trace

```quarry-trace
caption: Match common package administration tasks across Debian/Ubuntu, Fedora/RHEL, and Arch [src:debian-pkg] [src:arch-pacman]
columns:
- Task
- apt (Debian/Ubuntu)
- dnf (Fedora/RHEL)
- pacman (Arch)
rows:
- cells:
  - Upgrade system
  - '`apt update && apt upgrade`'
  - '`dnf upgrade`'
  - '`pacman -Syu`'
  text: Synchronize metadata and upgrade together on rolling distributions such as Arch (`pacman -Syu`). [src:arch-pacman]
- cells:
  - Install package
  - '`apt install pkg`'
  - '`dnf install pkg`'
  - '`pacman -S pkg`'
  text: On Debian/Ubuntu, run `apt update` first when local indexes may be stale; on Arch, run `pacman -S pkg` only on an already up-to-date system, or `pacman -Syu pkg` when syncing repository databases (avoiding `pacman -Sy pkg` partial upgrades). [src:debian-pkg] [src:arch-pacman]
- cells:
  - Remove package
  - '`apt remove pkg`'
  - '`dnf remove pkg`'
  - '`pacman -Rs pkg`'
  text: On Debian and Ubuntu, `apt autoremove` removes packages installed automatically as dependencies that are no longer needed. [src:debian-pkg]
- cells:
  - Find file owner
  - '`dpkg -S /path`'
  - '`rpm -qf /path`'
  - '`pacman -Qo /path`'
  text: Reports which installed package owns a binary or configuration file on disk. [src:debian-pkg] [src:arch-pacman]
```

## The trap

Do not run `ldd` on an **untrusted binary**, because some dynamic loaders can execute code embedded in the binary while resolving dependencies. Use `objdump -p binary | grep NEEDED` or `readelf -d binary` on untrusted executables instead to list their direct shared-library dependencies without running them. On Arch Linux, avoid partial upgrades (`pacman -Sy pkg` without `-u`), because installing a newer binary against older shared libraries can break linked dependencies. [src:man-ldd] [src:arch-pacman]

## Quick checks

```quarry-quick
- id: linux/processes-services-and-packages/packages-libraries-and-containers/apt-update-vs-upgrade
  q: What does `sudo apt update` do on Debian and Ubuntu, and why run it before upgrading packages?
  a: '`sudo apt update` refreshes local repository metadata so APT can locate available versions, including new security updates, rather than relying on stale local indexes.'
  why: Running `apt update` changes no installed binaries on disk; follow it with `sudo apt upgrade` (or `sudo apt install pkg`) to download and apply packages against the refreshed signed metadata.
  cite: debian-pkg
- id: linux/processes-services-and-packages/packages-libraries-and-containers/containers-vs-vms
  q: 'A host runs Linux 6.8 and must host two workloads: one requiring a separate guest kernel version and another needing only isolated process trees, network stacks, and CPU/memory limits. Which workload requires a VM and which can run in a Linux container?'
  a: The workload requiring a separate kernel version requires a VM under a hypervisor because a VM boots its own guest kernel. The workload needing only process/network isolation and resource limits can run in a Linux container using namespaces and cgroups on the shared 6.8 host kernel.
  why: Because container workloads run as processes on the host kernel, host operators can inspect their isolation directly with `lsns` and `cat /proc/PID/cgroup`, whereas a VM's internal processes run inside its guest kernel.
  cite: man-namespaces
- id: linux/processes-services-and-packages/packages-libraries-and-containers/check-missing-shared-lib
  q: 'A trusted binary fails with `error while loading shared libraries: libfoo.so.2: cannot open shared object file`. Which command shows whether the dynamic loader resolves `libfoo.so.2`?'
  a: Run `ldd /path/to/binary` and look for the entry reporting `libfoo.so.2 => not found`.
  why: Unlike static readers such as `readelf -d` (which only print `NEEDED` names from the binary header), `ldd` invokes the dynamic loader to resolve each library against configured search paths and `/etc/ld.so.cache`.
  cite: man-ldd
```
