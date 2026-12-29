---
id: d5cfbe57-cd2b-57f6-899b-970e5810d623
slug: overview
title: Processes, services, and packages
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/processes-services-and-packages
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - process-lifecycle-and-monitoring
  - jobs-signals-and-memory-layout
  - boot-sequence-and-systemd-units
  - journalctl-cron-and-timers
  - packages-libraries-and-containers
---

# Processes, services, and packages

## The story

Track the Linux process lifecycle, signals, and virtual memory, manage boot sequences, systemd services, cron jobs, timers, and journalctl logs, and manage software packages while distinguishing shared libraries, containers, and virtual machines.

## Vocabulary

```quarry-vocab
- id: pid-ppid
  term: PID and PPID
  plain: The unique Process ID assigned by the kernel to a running program and the Parent Process ID of its current parent process.
- id: zombie-process
  term: zombie process
  plain: A terminated process (state Z) that has released its memory and open files but keeps one process-table slot until its parent reads its exit status.
- id: signal
  term: signal
  plain: An asynchronous kernel notification sent to a process, such as SIGTERM (15) to request shutdown handling or SIGKILL (9) to force termination without a handler.
- id: systemd-unit
  term: systemd unit
  plain: A declarative configuration file (such as .service or .timer) that tells PID 1 systemd how to start, monitor, restart, and order a system resource.
- id: shared-library
  term: shared library
  plain: A compiled .so code object loaded dynamically at runtime so multiple binaries share common routines such as libc without duplicating them.
```
