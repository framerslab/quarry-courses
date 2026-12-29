---
id: "3ca9ec16-188c-5c04-8a8f-114cebebff6a"
slug: jobs-signals-and-memory-layout
title: Jobs, signals, and process memory
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/processes-services-and-packages/jobs-signals-and-memory-layout
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: man-signal
    publisher: Linux man-pages Project (man7.org)
    title: 'signal(7): overview of signals'
    url: https://man7.org/linux/man-pages/man7/signal.7.html
    accessed: "2026-12-09"
    license: Linux man-pages
  - id: gnu-jobs
    publisher: GNU Project
    title: 'GNU Bash Reference Manual: Job Control'
    url: https://www.gnu.org/software/bash/manual/bash.html
    accessed: "2026-12-09"
    license: GFDL 1.3
  - id: man-proc-pid
    publisher: Linux man-pages Project (man7.org)
    title: 'proc_pid_status(5): process memory and status in /proc'
    url: https://man7.org/linux/man-pages/man5/proc_pid_status.5.html
    accessed: "2026-12-09"
    license: Linux man-pages
---

# Jobs, signals, and process memory

## In plain words

Linux shells control interactive tasks through **job control** (`&`, `Ctrl+Z`, `bg`, `fg`, `jobs`) and steer running processes with **signals**, short asynchronous kernel notifications sent to a process. Meanwhile, the kernel gives a typical user-space process its own isolated **virtual address space** (though Linux tasks such as threads can share an address space) split into executable code, data, heap, and stack regions. [src:man-signal] [src:gnu-jobs]

Appending `&` starts a job in the background, `Ctrl+Z` sends `SIGTSTP` to pause a foreground task, `bg %1` resumes job 1 in the background, and `fg %1` brings it back to the terminal. Because a terminal hangup can send `SIGHUP` to the controlling process and an interactive Bash shell normally forwards `SIGHUP` to its jobs unless configured to exempt them, long tasks use `nohup`, a terminal multiplexer (`tmux`), or a `systemd` service. Send signals by PID with `kill` or by name with `pkill`: `SIGINT` (2, `Ctrl+C`) interrupts interactively, `SIGHUP` (1) tells many daemons to reload config, `SIGTERM` (15, `kill`'s default) can be caught so the process runs its shutdown handler, and `SIGKILL` (9) cannot be caught or ignored. Shells conventionally report a process ended by signal `N` as exit status `128 + N` (for example, `128 + 15 = 143` for `SIGTERM` and `128 + 9 = 137` for `SIGKILL`), though a program can also exit with that code explicitly. [src:man-signal] [src:gnu-jobs]

A typical user-space process sees a virtual memory layout where executable machine **code** occupies readable, executable, nonwritable mappings, while writable static **data**, a **heap** growing upward for dynamic allocations, and a **stack** growing downward for function call frames occupy writable mappings. Tools like `ps` report **VSZ** (total virtual address space mapped, including shared libraries) and **RSS** (resident physical RAM pages loaded, including shared pages), while `/proc/PID/smaps_rollup` reports **PSS** (a proportional share of resident memory across processes sharing pages). If a host exhausts physical RAM and swap, the kernel **OOM killer** terminates a selected process with `SIGKILL` and logs the PID and process name in kernel logs (`dmesg -T`). [src:man-proc-pid] [src:man-signal]

## Picture

```quarry-visual
caption: In a typical user-space process (Linux tasks can also share an address space), stack, heap, and writable data occupy writable mappings while executable code typically occupies readable, executable, nonwritable mappings. [src:man-proc-pid]
alt: A typical user-space process virtual memory schematic showing Stack at the top (Call frames growing down), Free space, Heap below (Dynamic alloc growing up), Data (Globals and static data), and Code (Exec code, nonwritable). [src:man-proc-pid]
drawing:
  kind: labeled_schematic
  params:
    template: memory_stack_heap
    callouts:
    - x: 150
      "y": 39
      label: Call frames (grows down)
    - x: 150
      "y": 130
      label: Dynamic alloc (grows up)
    - x: 150
      "y": 151
      label: Globals and static data
    - x: 150
      "y": 169
      label: Exec code (nonwritable)
  alt: 'Virtual memory layout diagram stacked top to bottom: Stack (call frames growing down), Free space, Heap (dynamic allocations growing up), Data (globals and static), and nonwritable Code. [src:man-proc-pid]'
```

![Virtual memory layout diagram stacked top to bottom: Stack (call frames growing down), Free space, Heap (dynamic allocations growing up), Data (globals and static), and nonwritable Code.](./assets/diagrams/jobs-signals-and-memory-layout-picture-1.svg)

## Why it works

Separate user-space processes typically run in distinct virtual address spaces, so pointers in one process refer only to its own mapped pages rather than another process's address space, and virtual mappings do not occupy physical RAM frames until pages become resident. [src:man-proc-pid] Because the kernel delivers pending signals when returning to user space, catchable signals invoke registered handlers, whereas `SIGKILL` terminates without running user-space handlers and a task in uninterruptible kernel I/O delays even `SIGKILL` until the kernel call finishes. [src:man-signal]

## The rule

Normally try `kill PID` (`SIGTERM`, 15) first and check the explicit process state with `ps -p PID -o stat=` (plain `ps -p PID` omits the `STAT` column, though it can mark a zombie as `<defunct>` in the command column) before escalating to `kill -9 PID` (`SIGKILL`); use `RSS` for resident physical memory (including shared pages) and `PSS` for a proportional share of resident memory rather than `VSZ`. [src:man-signal] [src:man-proc-pid]

## How to do it

1. Pause a foreground command with `Ctrl+Z`, list shell jobs with `jobs -l`, and resume job 1 in the background with `bg %1` or foreground with `fg %1`. [src:gnu-jobs]
2. Keep a shell job alive across SSH disconnects using `nohup ./sync.sh > sync.log 2>&1 &` (or run inside `tmux`). [src:gnu-jobs]
3. Request shutdown with `kill -TERM PID` (equivalent to plain `kill PID`), or signal a daemon to reload configuration with `kill -HUP PID`. [src:man-signal]
4. Verify the process state with `ps -p PID -o stat=` after `SIGTERM` (a `Z` state confirms it has already exited and is awaiting reaping), and send `kill -KILL PID` (`kill -9 PID`) only if it remains running and unresponsive. [src:man-signal]
5. Inspect resident memory (`RSS`) versus mapped virtual space (`VSZ`) with `ps -o pid,rss,vsz,comm -p PID` (or `Pss` in `/proc/PID/smaps_rollup`), and check `dmesg -T | grep -i oom` for entries matching the exited PID or process name. [src:man-proc-pid]

## Worked example

```quarry-example
- id: linux/processes-services-and-packages/jobs-signals-and-memory-layout/signals-jobs-and-rss
  title: Run a background job, inspect RSS vs VSZ, and stop it with SIGTERM
  code: |-
    sleep 300 &
    jobs -l
    ps -o pid,rss,vsz,stat,comm -p $!
    kill -TERM $!
    wait $! 2>/dev/null; echo "exit=$?"
  stdin: ""
  output: |
    [1] 4102
    [1]+  4102 Running                 sleep 300 &
        PID   RSS    VSZ STAT COMMAND
       4102  1840   8520 S    sleep
    exit=143
  text: '`$!` holds the PID of the most recent background job (4102). `RSS` is 1840 KiB of resident physical RAM versus 8520 KiB mapped virtual space (`VSZ`). Terminating with `SIGTERM` (15) produces shell exit code `128 + 15 = 143`. [src:man-signal] [src:gnu-jobs]'
```

## Trace

```quarry-trace
caption: Compare five common Linux signals [src:man-signal]
columns:
- Signal (Number)
- Catchable?
- Typical action
rows:
- cells:
  - '`SIGHUP` (1)'
  - "Yes"
  - Terminal hangup; daemons often reload configuration
  text: Unlike `SIGTERM`, many daemons treat `SIGHUP` as a non-fatal reload trigger; check `systemctl status` or daemon logs afterward to verify the PID stayed unchanged while new settings loaded. [src:man-signal]
- cells:
  - '`SIGINT` (2)'
  - "Yes"
  - Interactive interrupt sent by `Ctrl+C`
  text: Programs can catch `SIGINT` to run interrupt handlers before stopping. [src:man-signal]
- cells:
  - '`SIGTERM` (15)'
  - "Yes"
  - Default `kill` signal; termination request
  text: Unlike `SIGKILL`, catching `SIGTERM` lets a daemon flush user-space buffers, close database transactions, and remove lock files before exiting; absence from `ps -p PID -o stat=` confirms the PID has been removed from the process table. [src:man-signal]
- cells:
  - '`SIGKILL` (9)'
  - "No"
  - Forced kernel termination (shell exit status 137 under `128 + 9`) [src:man-signal] [src:gnu-jobs]
  text: Check `dmesg -T | grep -i oom` for the PID or process name to tell whether a status-`137` termination came from the kernel OOM killer rather than a manual `kill -9`. [src:man-signal]
- cells:
  - '`SIGTSTP` (20 on x86)'
  - "Yes"
  - Pauses a foreground job via `Ctrl+Z` [src:gnu-jobs]
  text: Resumed later with `fg` or `bg`, which sends `SIGCONT` (18 on x86; both numbers vary across Linux architectures). [src:gnu-jobs] [src:man-signal]
```

## The trap

Sending `kill -9` directly to a database or worker process bypasses its shutdown handlers, which can lose data still in user-space buffers, leave lock files on disk, or abort in-flight transactions. Running `pkill -f python` without previewing `pgrep -af python` first can match unrelated processes whose command line contains `python`. Preview matches with `pgrep -af` and try `SIGTERM` (15) first. [src:man-signal]

## Quick checks

```quarry-quick
- id: linux/processes-services-and-packages/jobs-signals-and-memory-layout/sigterm-vs-sigkill
  q: Why should you send `SIGTERM` (15) before `SIGKILL` (9) when stopping a service?
  a: '`SIGTERM` can be caught so the service can run its own shutdown handler, whereas `SIGKILL` cannot be caught or ignored, so the service cannot run shutdown code in response.'
  why: Waiting after `SIGTERM` and checking `ps -p PID -o stat=` gives a database or worker a chance to flush user-space buffers and release lock files, escalating to `SIGKILL` only if the process remains running and unresponsive.
  cite: man-signal
- id: linux/processes-services-and-packages/jobs-signals-and-memory-layout/exit-code-137
  q: A batch job ends with exit status `137` during a memory spike. Which signal is consistent with that status under the shell convention, and why does status `137` alone not establish an OOM kill?
  a: '`SIGKILL` (signal 9) is consistent with `137` because shells conventionally report termination by signal `N` as `128 + N` (`128 + 9 = 137`), but a program can also exit with code `137` explicitly, and a memory spike alone does not confirm an OOM kill.'
  why: Because `128 + 9 = 137` matches both `SIGKILL` and an explicit `exit 137`, inspect kernel logs (`dmesg -T`) for an OOM entry matching the exited PID or process name.
  cite: man-signal
- id: linux/processes-services-and-packages/jobs-signals-and-memory-layout/rss-vs-vsz
  q: Between `VSZ` and `RSS` in `ps` output, which column reports resident physical RAM pages loaded for a process (including shared pages), and why is `VSZ` typically larger?
  a: '`RSS` (Resident Set Size) reports resident physical RAM pages loaded in memory (including shared pages); `VSZ` is typically larger because it counts the entire mapped virtual address space, including unbacked and shared regions.'
  why: Because `RSS` counts shared resident library pages in every sharing process, read `Pss` in `/proc/PID/smaps_rollup` when summing physical RAM across multiple worker processes.
  cite: man-proc-pid
```
