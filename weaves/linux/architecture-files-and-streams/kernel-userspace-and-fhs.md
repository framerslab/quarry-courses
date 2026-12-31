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
    publisher: FreeDesktop Filesystem Hierarchy Standard Project
    title: Filesystem Hierarchy Standard, Version 3.0
    url: https://specifications.freedesktop.org/fhs/latest-single/
    accessed: "2026-12-25"
    license: FHS copying permission (verbatim and modified copies)
  - id: debian-handbook
    publisher: Raphael Hertzog & Roland Mas / Debian Project
    title: 'The Debian Administrator''s Handbook: B.4. Some Tasks Handled by the Kernel'
    url: https://www.debian.org/doc/manuals/debian-handbook/sect.kernel-role-and-tasks.en.html
    accessed: "2026-12-25"
    license: GPLv2+ / CC BY-SA 3.0
  - id: debian-handbook-hierarchy
    publisher: Raphael Hertzog & Roland Mas / Debian Project
    title: 'The Debian Administrator''s Handbook: B.2. Organization of the Filesystem Hierarchy'
    url: https://www.debian.org/doc/manuals/debian-handbook/sect.filesystem-hierarchy.en.html
    accessed: "2026-12-24"
    license: GPLv2+ / CC BY-SA 3.0
  - id: debian-handbook-user-space
    publisher: Raphael Hertzog & Roland Mas / Debian Project
    title: 'The Debian Administrator''s Handbook: B.5. The User Space'
    url: https://www.debian.org/doc/manuals/debian-handbook/sect.user-space.en.html
    accessed: "2026-12-25"
    license: GPLv2+ / CC BY-SA 3.0
  - id: debian-faq
    publisher: Debian Project
    title: 'The Debian GNU/Linux FAQ: Chapter 1. Definitions and overview'
    url: https://www.debian.org/doc/manuals/debian-faq/basic-defs.en.html
    accessed: "2026-12-24"
    license: Debian FAQ copying permission (verbatim and modified copies)
  - id: linux-kernel-labs
    publisher: Linux Kernel Labs
    title: 'Linux Kernel Labs lectures: Introduction'
    url: https://linux-kernel-labs.github.io/refs/heads/master/lectures/intro.html
    accessed: "2026-12-25"
    license: All rights reserved
  - id: redhat-linux-kernel
    publisher: Red Hat
    title: What is the Linux kernel?
    url: https://www.redhat.com/en/topics/linux/what-is-the-linux-kernel
    accessed: "2026-12-24"
    license: All rights reserved
  - id: archwiki-distributions
    publisher: Arch Linux (ArchWiki)
    title: Arch compared to other distributions
    url: https://wiki.archlinux.org/title/Arch_compared_to_other_distributions
    accessed: "2026-12-24"
    license: GFDL 1.3
  - id: man-syscalls
    publisher: Linux man-pages Project (man7.org)
    title: 'syscalls(2): Linux system calls'
    url: https://man7.org/linux/man-pages/man2/syscalls.2.html
    accessed: "2026-12-24"
    license: Linux-man-pages-copyleft
  - id: kernel-vfs
    publisher: The Linux Kernel documentation
    title: Overview of the Linux Virtual File System
    url: https://docs.kernel.org/filesystems/vfs.html
    accessed: "2026-12-24"
    license: GPL-2.0
  - id: kernel-proc
    publisher: The Linux Kernel documentation
    title: The /proc Filesystem
    url: https://docs.kernel.org/filesystems/proc.html
    accessed: "2026-12-24"
    license: GPL-2.0
  - id: tldp-proc
    publisher: The Linux Documentation Project
    title: 'Linux Filesystem Hierarchy: 1.14. /proc'
    url: https://tldp.org/LDP/Linux-Filesystem-Hierarchy/html/proc.html
    accessed: "2026-12-24"
    license: GFDL
  - id: man-inode
    publisher: Linux man-pages Project (man7.org)
    title: 'inode(7): file inode information'
    url: https://man7.org/linux/man-pages/man7/inode.7.html#NOTES
    accessed: "2026-12-23"
    license: Linux-man-pages-copyleft
    section: NOTES
  - id: man-uname
    publisher: GNU Coreutils (man7.org)
    title: 'uname(1): print system information'
    url: https://man7.org/linux/man-pages/man1/uname.1.html
    accessed: "2026-12-24"
    license: GPLv3+
  - id: man-os-release
    publisher: systemd (man7.org)
    title: 'os-release(5): operating system identification'
    url: https://man7.org/linux/man-pages/man5/os-release.5.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: man-logrotate
    publisher: logrotate (man7.org)
    title: 'logrotate(8): rotates, compresses, and mails system logs'
    url: https://man7.org/linux/man-pages/man8/logrotate.8.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: man-tar
    publisher: GNU tar (man7.org)
    title: 'tar(1): an archiving utility'
    url: https://man7.org/linux/man-pages/man1/tar.1.html
    accessed: "2026-12-23"
    license: GPLv3+
  - id: man-du
    publisher: GNU Coreutils (man7.org)
    title: 'du(1): estimate file space usage'
    url: https://man7.org/linux/man-pages/man1/du.1.html
    accessed: "2026-12-24"
    license: GPLv3+
  - id: man-rsync
    publisher: rsync project (man7.org)
    title: 'rsync(1): a fast, versatile, remote (and local) file-copying tool'
    url: https://man7.org/linux/man-pages/man1/rsync.1.html
    accessed: "2026-12-23"
    license: GPL
  - id: debian-reference-backup
    publisher: Osamu Aoki / Debian Project
    title: 'Debian Reference: Chapter 10. Data management'
    url: https://www.debian.org/doc/manuals/debian-reference/ch10.en.html#_backup_and_recovery_policy
    accessed: "2026-12-24"
    license: GPL
    section: Backup and recovery policy
  - id: man-journalctl
    publisher: systemd project (man7.org)
    title: 'journalctl(1): print log entries from the systemd journal'
    url: https://man7.org/linux/man-pages/man1/journalctl.1.html
    accessed: "2026-12-29"
    license: LGPL-2.1-or-later
---

# Kernel, user space, and FHS

## In plain words

A **Linux distribution** pairs the privileged **Linux kernel** with unprivileged **user-space** programs such as shells, core utilities, libraries, and a package manager. [src:debian-faq] [src:debian-handbook-user-space] [src:linux-kernel-labs] Programs ask the kernel for files, devices, and network connections through system calls. Files from every mounted disk, device nodes, and much live kernel state appear in one directory tree, whose usual layout is described by the **Filesystem Hierarchy Standard (FHS)**. [src:debian-handbook] [src:linux-kernel-labs] [src:debian-handbook-hierarchy]

The kernel runs in the processor's privileged mode and handles CPU scheduling, memory isolation, networking, and device drivers. [src:redhat-linux-kernel] [src:linux-kernel-labs] Ordinary user-space programs leave the hardware to the kernel and ask for its services through system calls such as `open`, `read`, and `execve`. [src:redhat-linux-kernel] [src:man-syscalls] Distributions such as Debian, Ubuntu, Fedora, and Arch share the same kernel design while differing in package formats, release cadence, and installation and maintenance tools. [src:debian-faq] [src:archwiki-distributions]

Under FHS, top-level paths carry fixed responsibilities: `/etc` holds host-specific configuration files, `/var` stores variable data such as logs (`/var/log`) and caches, `/usr` holds read-mostly binaries and libraries, `/home` holds user directories, `/tmp` holds temporary files, `/dev` exposes device nodes [src:fhs-30], and `/proc` and `/sys` are virtual in-memory filesystems exposing running processes and kernel parameters. [src:fhs-30] [src:kernel-proc] [src:kernel-vfs]

## Picture

```quarry-visual
caption: User-space tools make system calls; Linux exposes devices and kernel state via /dev, /proc, and /sys, while FHS defines directory layout. [src:linux-kernel-labs] [src:debian-handbook] [src:fhs-30]
alt: A top-down flowchart showing user space (shells and daemons) sending system calls to the Linux kernel, which connects to hardware (CPU, RAM, disks), virtual interfaces (/dev, /proc, /sys), and FHS directories (/etc and /var).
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
  alt: A top-down flowchart showing user space (shells and daemons) sending system calls to the Linux kernel, which connects to hardware (CPU, RAM, disks), virtual interfaces (/dev, /proc, /sys), and FHS directories (/etc and /var).
```

![A top-down flowchart showing user space (shells and daemons) sending system calls to the Linux kernel, which connects to hardware (CPU, RAM, disks), virtual interfaces (/dev, /proc, /sys), and FHS directories (/etc and /var).](./assets/diagrams/kernel-userspace-and-fhs-picture-1.svg)

## Why it works

Each user-space process normally runs in a separate virtual address space, and the kernel enforces memory access boundaries and mediates hardware requests through system calls. [src:linux-kernel-labs] [src:debian-handbook] [src:redhat-linux-kernel] FHS separates static package trees (`/usr`), host-specific configuration (`/etc`), and growing variable state (`/var`) into distinct top-level hierarchies, so administrators can back up static and variable files on different schedules and keep `/usr` or `/var` on a filesystem of its own. [src:fhs-30]

## The rule

Keep your configuration changes under `/etc`, not in packaged files under `/usr`, and store persistent growing data under `/var`. When you archive `/`, stay on one filesystem to skip the virtual kernel trees, then archive separately mounted trees such as `/home` too. [src:fhs-30] [src:man-tar] [src:debian-reference-backup]

## How to do it

1. Run `uname -r` to print the release of the running Linux kernel and `cat /etc/os-release` to identify the distribution. [src:man-uname] [src:man-os-release]
2. List the root tree with `ls -l /` (or `ls -ld /bin /sbin`) to see whether `/bin` and `/sbin` are symbolic links pointing under `/usr` (such as `/usr/bin` or `/usr/sbin`) on modern distributions. [src:debian-handbook-hierarchy]
3. Inspect live hardware and kernel state without third-party tools by reading `/proc/uptime`, `/proc/meminfo`, or `/proc/cpuinfo`. [src:kernel-proc]
4. When a service misbehaves, read its settings under `/etc`, then the log files it keeps under `/var/log`, where older messages sit in rotated files such as `syslog.1`. For a service that logs to the systemd journal, run `journalctl -u` with the service's name. [src:fhs-30] [src:man-logrotate] [src:man-journalctl]
5. Never place long-term data in `/tmp` or `/run`: nothing in `/run` survives a reboot, and `/tmp` is often emptied at boot. [src:fhs-30] [src:debian-handbook-hierarchy]

## Worked example

```quarry-example
- id: linux/architecture-files-and-streams/kernel-userspace-and-fhs/inspect-kernel-and-fhs
  title: Inspect kernel release, distribution metadata, and virtual /proc entries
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
    lrwxrwxrwx   1 root root      7 Apr 22  2024 /bin -> usr/bin
    drwxr-xr-x 118 root root   4096 Dec  9 08:15 /etc
    drwxrwxr-x  14 root syslog 4096 Dec  9 08:15 /var/log
  text: '`uname -sr` queries the kernel directly, `/etc/os-release` identifies the user-space distribution [src:man-uname] [src:man-os-release], `/proc/meminfo` synthesizes live memory numbers on read [src:man-inode] [src:kernel-proc], and `ls -ld` shows `/bin` merged into `/usr/bin`. Versions, sizes, and dates vary by host. [src:debian-handbook-hierarchy]'
```

## Trace

```quarry-trace
caption: Match common system administration files to their FHS directories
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
  text: Logs and other variable data that must outlast a reboot belong under `/var`, which administrators can mount on a separate filesystem, while `/run` holds state of the current boot. [src:fhs-30]
- cells:
  - '`/proc/cpuinfo`'
  - Virtual (procfs, generated by the kernel on read)
  - Architecture-dependent CPU information (such as processor model, core count, and feature flags)
  text: Many `/proc` entries, including `/proc/cpuinfo`, report 0 bytes in `ls -l` because the kernel formats their contents on read rather than storing them on disk. [src:man-inode] [src:tldp-proc]
- cells:
  - '`/dev/null`'
  - Virtual device node
  - Character device that discards written bytes
  text: '`/dev` exposes device nodes rather than ordinary disk files; reading `/dev/null` immediately returns EOF, so commands can also use it as an empty input stream. [src:fhs-30]'
```

## The trap

Because `/proc` and `/sys` appear as ordinary directories, copying or archiving `/` recursively without staying on one filesystem tries to read virtual kernel files such as `/proc/kcore`, which exposes the machine's memory and is useless in a backup. [src:debian-reference-backup] [src:tldp-proc] Pass `--one-file-system` to `tar` (never `-x`, which selects extraction in `tar`) and `-x` (`--one-file-system`) to `du` or `rsync` when starting from `/`. These options also skip other mounted filesystems, so archive a separate `/home` or `/var` with a command of its own. [src:man-tar] [src:man-du] [src:man-rsync]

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
  cite: man-inode
- id: linux/architecture-files-and-streams/kernel-userspace-and-fhs/kernel-vs-userspace
  q: How does a user-space utility such as `ls` read directory entries from disk?
  a: It invokes kernel system calls rather than accessing storage hardware directly.
  why: The kernel runs the disk drivers and checks permissions, so `ls` has to ask it for the names and gets only what the account may see.
  cite: debian-handbook
```
