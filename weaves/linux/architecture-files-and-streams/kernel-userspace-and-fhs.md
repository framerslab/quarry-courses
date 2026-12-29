---
id: "90266c01-8f8d-5baf-b4cc-12f8137eea70"
slug: kernel-userspace-and-fhs
title: Kernel, user space, and FHS
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/architecture-files-and-streams/kernel-userspace-and-fhs
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: fhs-30
    publisher: The Linux Foundation
    title: Filesystem Hierarchy Standard (FHS) Version 3.0
    url: https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html
    accessed: "2026-12-09"
    license: GFDL 1.1
  - id: linux-man-hier
    publisher: Linux man-pages Project (man7.org)
    title: 'hier(7): description of the filesystem hierarchy'
    url: https://man7.org/linux/man-pages/man7/hier.7.html
    accessed: "2026-12-09"
    license: Linux man-pages
  - id: debian-handbook
    publisher: Raphael Hertzog & Roland Mas / Debian Project
    title: 'The Debian Administrator''s Handbook: Architecture and Filesystems'
    url: https://www.debian.org/doc/manuals/debian-handbook/
    accessed: "2026-12-09"
    license: GPLv2+ / CC BY-SA 3.0
---

# Kernel, user space, and FHS

## In plain words

A **Linux distribution** pairs the privileged **Linux kernel** with unprivileged **user-space** programs such as shells, core utilities, libraries, and a package manager. Because the operating system mediates hardware and files through system calls, every program interacts with disks, devices, and live kernel state inside one unified directory tree governed by the **Filesystem Hierarchy Standard (FHS)**. [src:fhs-30] [src:linux-man-hier]

The kernel executes in protected hardware mode and owns CPU scheduling, memory isolation, networking, and device drivers. User-space programs cannot touch hardware directly; instead they call kernel interfaces such as `open`, `read`, and `execve`. Distributions such as Debian, Ubuntu, Fedora, and Arch share the same kernel design while differing in package formats, release cadence, and default configuration tools. [src:debian-handbook]

Under FHS, top-level paths carry fixed responsibilities: `/etc` holds host-specific configuration files, `/var` stores variable data such as logs (`/var/log`) and caches, `/usr` holds read-mostly binaries and libraries, `/home` holds user directories, `/tmp` holds temporary files, `/dev` exposes device nodes, and `/proc` and `/sys` are virtual in-memory filesystems exposing running processes and kernel parameters. [src:fhs-30] [src:linux-man-hier]

## Picture

```quarry-visual
caption: User-space tools make system calls; Linux exposes devices and kernel state via /dev, /proc, and /sys, while FHS defines directory layout. [src:fhs-30] [src:linux-man-hier]
alt: A top-down flowchart showing user space (shells and daemons) sending system calls to the Linux kernel, which connects to hardware (CPU, RAM, disks), virtual interfaces (/dev, /proc, /sys), and FHS directories (/etc and /var). [src:fhs-30] [src:linux-man-hier]
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        U[User space: shells and daemons] -->|syscalls| K[Linux kernel]
        K --> H[CPU, RAM, disks]
        K --> D["/dev, /proc, /sys"]
        K --> F[FHS: /etc and /var]
    title: Linux kernel, user space, and FHS
  alt: A top-down flowchart showing user space (shells and daemons) sending system calls to the Linux kernel, which connects to hardware (CPU, RAM, disks), virtual interfaces (/dev, /proc, /sys), and FHS directories (/etc and /var). [src:fhs-30] [src:linux-man-hier]
```

![A top-down flowchart showing user space (shells and daemons) sending system calls to the Linux kernel, which connects to hardware (CPU, RAM, disks), virtual interfaces (/dev, /proc, /sys), and FHS directories (/etc and /var).](./assets/diagrams/kernel-userspace-and-fhs-picture-1.svg)

## Why it works

Each user-space process runs in a separate virtual address space, and the kernel enforces memory access boundaries and mediates hardware requests through system calls. [src:debian-handbook] FHS separates static package trees (`/usr`), host-specific configuration (`/etc`), and growing variable state (`/var`) into distinct top-level hierarchies that administrators can back up or mount independently. [src:fhs-30]

## The rule

Place host-specific configuration overrides under `/etc` rather than editing packaged files in `/usr`, store persistent growing data under `/var`, and keep root-level scans or archives on a single filesystem to skip virtual kernel trees. [src:fhs-30] [src:linux-man-hier]

## How to do it

1. Run `uname -r` to print the active Linux kernel version and `cat /etc/os-release` to identify the distribution. [src:debian-handbook]
2. List the root tree with `ls -l /` (or `ls -ld /bin /sbin`) to see whether `/bin` and `/sbin` are symbolic links pointing under `/usr` (such as `/usr/bin` or `/usr/sbin`) on modern distributions. [src:fhs-30]
3. Inspect live hardware and kernel state without third-party tools by reading `/proc/uptime`, `/proc/meminfo`, or `/proc/cpuinfo`. [src:linux-man-hier]
4. Look under `/etc` for static service configuration files and under `/var/log` for rotating runtime logs. [src:fhs-30]
5. Never place long-term data in `/tmp` or `/run`, because both directories are cleared across reboots. [src:fhs-30]

## Worked example

```quarry-example
- id: linux/architecture-files-and-streams/kernel-userspace-and-fhs/inspect-kernel-and-fhs
  title: Inspect kernel version, distribution metadata, and virtual /proc entries
  code: |-
    uname -sr
    grep -E '^(NAME|VERSION_ID)=' /etc/os-release
    head -n 2 /proc/meminfo
    ls -ld /bin /etc /var/log
  stdin: ""
  output: |
    Linux 6.8.0-49-generic
    NAME="Ubuntu"
    VERSION_ID="24.04"
    MemTotal:       16384000 kB
    MemFree:         4120512 kB
    lrwxrwxrwx 1 root root    7 Apr 22 09:00 /bin -> usr/bin
    drwxr-xr-x 118 root root 4096 Dec  9 08:15 /etc
    drwxrwxr-x 14 root syslog 4096 Dec  9 08:15 /var/log
  text: '`uname -sr` queries the kernel directly, `/etc/os-release` identifies the user-space distribution, `/proc/meminfo` synthesizes live memory numbers on read, and `ls -ld` shows `/bin` merged into `/usr/bin`. [src:fhs-30] [src:linux-man-hier]'
```

## Trace

```quarry-trace
caption: Match common system administration files to their FHS directories [src:fhs-30]
columns:
- Path
- Backing store
- Role
rows:
- cells:
  - '`/etc/ssh/sshd_config`'
  - Disk (persistent)
  - Host-wide SSH daemon configuration
  text: Host configuration lives under `/etc` and should never contain executable binaries. [src:fhs-30]
- cells:
  - '`/var/log/syslog`'
  - Disk (growing)
  - Runtime log messages written by services
  text: Variable runtime files belong under `/var` so administrators can mount `/var` on a separate filesystem from `/`. [src:fhs-30]
- cells:
  - '`/proc/cpuinfo`'
  - Virtual (procfs, generated by the kernel on read)
  - Architecture-dependent CPU information (such as processor model, core count, and feature flags)
  text: Many `/proc` entries, including `/proc/cpuinfo`, report 0 bytes in `ls -l` because the kernel formats their contents on read rather than storing them on disk. [src:linux-man-hier]
- cells:
  - '`/dev/null`'
  - Virtual device node
  - Character device that discards written bytes
  text: '`/dev` exposes device nodes rather than ordinary disk files; reading `/dev/null` immediately returns EOF, so commands can also use it as an empty input stream. [src:linux-man-hier]'
```

## The trap

Because `/proc` and `/sys` appear as ordinary directories, copying or archiving `/` recursively without staying on one filesystem tries to read virtual kernel files such as `/proc/kcore` and can hang or fill the disk. Pass `--one-file-system` to `tar` (never `-x`, which selects extraction in `tar`) and `-x` (`--one-file-system`) to `du` or `rsync` when starting from `/`. [src:fhs-30] [src:linux-man-hier]

## Quick checks

```quarry-quick
- id: linux/architecture-files-and-streams/kernel-userspace-and-fhs/etc-vs-var
  q: You need to customize a packaged service's settings on one server and direct its rotating request logs to a separate disk partition so log growth cannot fill `/`. Under FHS, which top-level directory holds the host configuration override instead of editing `/usr`, and which top-level directory should that separate log partition mount under?
  a: Place the host-specific configuration override under `/etc` rather than editing packaged files in `/usr`, and mount the separate log storage under `/var` (for example, `/var/log`).
  why: Keeping host configuration in `/etc` separates local edits from read-mostly package trees in `/usr`, while isolating growing runtime files under `/var` lets administrators mount `/var` or `/var/log` on its own filesystem.
  cite: fhs-30
- id: linux/architecture-files-and-streams/kernel-userspace-and-fhs/proc-virtual
  q: Why does `ls -l /proc/meminfo` show a file size of 0 bytes even though `cat /proc/meminfo` prints memory statistics?
  a: '`/proc` is a virtual kernel filesystem whose entries are generated dynamically in memory when a program reads them.'
  why: '`ls -l` inspects file metadata without reading the entry''s contents, so procfs reports a size of `0` bytes because no fixed byte count exists on disk beforehand; `cat` opens and reads the entry, which triggers the kernel to emit the current statistics.'
  cite: linux-man-hier
- id: linux/architecture-files-and-streams/kernel-userspace-and-fhs/kernel-vs-userspace
  q: How does a user-space utility such as `ls` read directory entries from disk?
  a: It invokes kernel system calls rather than accessing storage hardware directly.
  why: The Linux kernel runs in privileged mode and enforces hardware, memory, and permission isolation for all user-space processes.
  cite: debian-handbook
```
