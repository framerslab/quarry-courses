---
id: "1eaedeb4-0e10-5bc7-9030-6f920b995ee0"
slug: process-lifecycle-and-monitoring
title: Processes, fork/exec, and monitoring
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/processes-services-and-packages/process-lifecycle-and-monitoring
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: man-ps
    publisher: Linux man-pages Project (man7.org)
    title: 'ps(1): report a snapshot of the current processes'
    url: https://man7.org/linux/man-pages/man1/ps.1.html
    accessed: "2026-12-09"
    license: Linux man-pages
  - id: man-proc
    publisher: Linux man-pages Project (man7.org)
    title: 'proc(5): process information pseudo-filesystem'
    url: https://man7.org/linux/man-pages/man5/proc.5.html
    accessed: "2026-12-09"
    license: Linux man-pages
  - id: man-top
    publisher: Linux man-pages Project (man7.org)
    title: 'top(1): display Linux processes'
    url: https://man7.org/linux/man-pages/man1/top.1.html
    accessed: "2026-12-09"
    license: Linux man-pages
  - id: man-signal
    publisher: Linux man-pages Project (man7.org)
    title: 'signal(7): overview of signals'
    url: https://man7.org/linux/man-pages/man7/signal.7.html
    accessed: "2026-12-09"
    license: Linux man-pages
---

# Processes, fork/exec, and monitoring

## In plain words

A **process** is a running instance of a program, identified by a numeric **PID** and linked to its current parent through a **PPID** inside a single tree rooted at PID 1 (`systemd`). Linux launches new programs with a two-step **fork-and-exec** cycle and exposes live process states, CPU load, and memory usage through `/proc`, `ps`, `top`, and `htop`. [src:man-ps] [src:man-proc]

When a shell runs a command, it calls `fork` (or `clone`) to duplicate itself into a child process and then calls `execve` inside the child to replace its code with the target executable while preserving open file descriptors and environment variables. During its life, the kernel schedules each process through states: **R** (running or runnable), **S** (interruptible sleep waiting for I/O or a timer), **D** (uninterruptible disk/kernel I/O sleep), **T** (stopped, such as by `SIGSTOP`, until resumed by `SIGCONT`), and **Z** (zombie). [src:man-ps] [src:man-proc] [src:man-signal]

When a child exits, it enters **zombie (Z)** state, holding no user-space RAM or CPU, until its parent calls `wait` to collect its exit code. If the parent exits first, the child becomes an **orphan** and the kernel reparents it to PID 1 or a child subreaper so an adopting reaper can collect it. Monitor live activity with `ps aux`, `ps -ef`, `top`, `htop`, `uptime`, and `free -h`. [src:man-ps] [src:man-top]

## Picture

```quarry-visual
caption: Processes move between Running, Sleeping, Stopped (paused by `SIGSTOP` and resumed by `SIGCONT`), and Zombie until reaped. [src:man-ps] [src:man-signal]
alt: A state diagram starting at Running, transitioning to Sleeping on wait I/O and back on wake, to Stopped on SIGSTOP and back to Running on SIGCONT, and to Zombie on exit before ending when reaped by its parent. [src:man-ps] [src:man-signal]
drawing:
  kind: mermaid
  params:
    source: |-
      stateDiagram-v2
        [*] --> Running
        Running --> Sleeping : wait I/O
        Sleeping --> Running : wake
        Running --> Stopped : SIGSTOP
        Stopped --> Running : SIGCONT
        Running --> Zombie : exit
        Zombie --> [*] : reaped
    title: Linux process state transitions
  alt: 'State diagram of Linux process states: Running, Sleeping (wait I/O and wake), Stopped (SIGSTOP and SIGCONT), and Zombie (exit until reaped). [src:man-ps] [src:man-signal]'
```

![State diagram of Linux process states: Running, Sleeping (wait I/O and wake), Stopped (SIGSTOP and SIGCONT), and Zombie (exit until reaped).](./assets/diagrams/process-lifecycle-and-monitoring-picture-1.svg)

## Why it works

The kernel tracks each process state under the scheduler, so inspecting the `STAT` column in `ps` shows whether tasks are queued as runnable (`R`), blocked in uninterruptible I/O (`D`), or waiting to be reaped as zombies (`Z`). [src:man-ps] Reading `/proc/PID` directly exposes process metadata on minimal systems that do not include `htop`. [src:man-proc]

## The rule

Use `ps aux` or `ps -eo pid,ppid,stat,pcpu,pmem,comm` for point-in-time snapshots, compare system-wide `load average` (which includes runnable `R` and uninterruptible `D` tasks) against system-wide logical CPU capacity (using `nproc` only when the calling process's available CPU count matches the host's system-wide count, since CPU affinity or container limits can make `nproc` smaller), and triage `Z` entries by inspecting their `PPID` rather than sending signals to the defunct PID. [src:man-ps] [src:man-top]

## How to do it

1. View the parent-child process tree with `ps -ef --forest` or `pstree -p`. [src:man-ps]
2. List top CPU or memory consumers with `ps aux --sort=-%cpu | head -n 6` or `ps aux --sort=-%mem | head -n 6`. [src:man-ps]
3. Read the 1-, 5-, and 15-minute load averages from `uptime` (or `top`'s summary line, backed by `/proc/loadavg`) and compare them against the host's system-wide logical CPU count to judge whether demand is rising, steady, or easing. [src:man-proc] [src:man-top]
4. Check memory usage with `free -h`, focusing on the `available` column rather than `free` because Linux uses unused RAM for caches that it can later reclaim. [src:man-proc]
5. Inspect a running process's command line, open files, and current working directory via `/proc/PID/cmdline`, `/proc/PID/fd`, and `/proc/PID/cwd`. [src:man-proc]

## Worked example

```quarry-example
- id: linux/processes-services-and-packages/process-lifecycle-and-monitoring/inspect-processes-and-memory
  title: Inspect top CPU processes, core count, load average, and available memory
  code: |-
    nproc
    uptime
    ps -eo pid,ppid,stat,pcpu,pmem,comm --sort=-pcpu | head -n 4
    ps -eo pid,ppid,stat,comm | awk '$3 ~ /^Z/'
    free -h
  stdin: ""
  output: "4\n 10:15:02 up 12 days,  3:40,  1 user,  load average: 0.42, 0.38, 0.31\n    PID    PPID STAT %CPU %MEM COMMAND\n   2410       1 Ssl   8.4  3.2 python3\n   1102       1 Ss    0.3  0.8 nginx\n    912       1 Ss    0.1  0.4 sshd\n   2488    2410 Z    worker <defunct>\n               total        used        free      shared  buff/cache   available\nMem:            15Gi       2.4Gi       1.8Gi       120Mi        11Gi        12Gi\nSwap:          2.0Gi          0B       2.0Gi\n"
  text: On an unconstrained 4-CPU host, a load average of `0.42` is low across four logical CPUs. The first `ps` command shows the top three CPU consumers, and the second filters for `Z` state, revealing PID 2488 (`worker <defunct>`) whose parent is PID 2410. In `free -h`, `1.8Gi` is completely unused (`free`), while `12Gi` is estimated as `available`, reflecting memory Linux expects to reclaim from parts of `buff/cache` (which includes page cache, buffers, and some slab memory). [src:man-ps] [src:man-proc]
```

## Trace

```quarry-trace
caption: Interpret common `STAT` codes reported by `ps` and `top` [src:man-ps]
columns:
- STAT code
- Meaning
- Operational takeaway
rows:
- cells:
  - '`R`'
  - Running or runnable on CPU queue
  - Runnable count exceeding the host's system-wide logical CPUs indicates CPU contention [src:man-ps] [src:man-top]
  text: The scheduler cycles runnable processes across available logical CPUs. [src:man-ps]
- cells:
  - '`S`'
  - Interruptible sleep
  - Idle wait for sockets, timers, or user input
  text: Waiting for network sockets, timers, or signals keeps idle daemons in `S` state until an event wakes them. [src:man-ps]
- cells:
  - '`D`'
  - Uninterruptible sleep (usually disk/NFS I/O)
  - Signals can become pending during uninterruptible sleep and are normally acted on once the task returns from kernel I/O [src:man-ps]
  text: Tasks remaining in `D` state often point to blocked storage or an unresponsive network mount. [src:man-ps]
- cells:
  - '`Z`'
  - Zombie (defunct)
  - Already exited; remains until parent (`PPID`) or an adopting reaper calls `wait` [src:man-ps]
  text: Because a zombie holds no user-space RAM or CPU, only a process-table slot, trace its `PPID` with `ps -ef --forest` or `pstree -p` to see which parent process failed to call `wait`. [src:man-ps]
```

## The trap

Two common operational mistakes are panicking over a low `free` column in `free -h` and running `kill -9` on a zombie (`Z`) PID. When `free` looks small, verify actual memory pressure by checking `available` alongside `Swap` usage in `free -h` (and `MemAvailable` in `/proc/meminfo`) before sizing up RAM or restarting services. When `ps` shows a `Z` task, inspect its parent with `ps -o pid,ppid,stat,comm -p PPID` instead of signaling the defunct PID: fix the parent so it calls `wait` on exited children, or restart the parent so an adopting reaper (PID 1 or a child subreaper) collects the orphaned zombie when the old parent exits. [src:man-ps] [src:man-proc]

## Quick checks

```quarry-quick
- id: linux/processes-services-and-packages/process-lifecycle-and-monitoring/reap-zombie-process
  q: Why does `kill -9 2488` fail to remove a process shown in state `Z` (zombie) with PPID 2410?
  a: PID 2488 has already exited, so `SIGKILL` cannot remove its entry; its process-table slot disappears when its parent (PID 2410) calls `wait`, or when PID 2410 exits and an adopting reaper (PID 1 or a child subreaper) collects it.
  why: A zombie holds no user-space RAM or CPU, only a process-table slot, so accumulating zombies point to a bug or hang in the parent (`PPID`) rather than a runaway child.
  cite: man-ps
- id: linux/processes-services-and-packages/process-lifecycle-and-monitoring/free-vs-available-ram
  q: On a 16 GiB database server, `free -h` shows `420Mi` in `free`, `11Gi` in `buff/cache`, and `9.4Gi` in `available`. Does the small `free` value indicate that a new 2 GiB allocation is expected to force immediate swapping, and why?
  a: Not according to the kernel's estimate. Although only `420Mi` is completely unused (`free`), `available` estimates that roughly `9.4Gi` can be allocated without swapping by reclaiming pages from `buff/cache` (actual behavior still depends on reclaimability at allocation time).
  why: After starting the 2 GiB workload, run `free -h` again and check `/proc/meminfo` (`MemAvailable`) alongside `Swap` used to confirm whether `available` dropped as expected without growing swap usage.
  cite: man-proc
- id: linux/processes-services-and-packages/process-lifecycle-and-monitoring/load-average-cores
  q: A 4-CPU server reports a 5-minute load average of `1.20`. What does this figure indicate, and why can it not by itself establish whether the CPU is saturated right now?
  a: A load average of `1.20` is low relative to 4 logical CPUs over the 5-minute window, but it cannot by itself establish current CPU saturation because it is a 5-minute average that combines runnable (`R`) tasks and tasks in uninterruptible sleep (`D`).
  why: Comparing system-wide load average to the host's logical CPU count gauges overall demand, whereas checking current CPU saturation requires inspecting live runnable tasks and CPU states with `ps` or `top`.
  cite: man-top
```
