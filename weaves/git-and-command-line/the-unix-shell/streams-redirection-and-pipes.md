---
id: "1fae54c5-059f-5fd8-a90f-095333115750"
slug: streams-redirection-and-pipes
title: Streams, redirection, and pipes
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: git-and-command-line/the-unix-shell/streams-redirection-and-pipes
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: posix-shell
    publisher: The Open Group / IEEE
    title: 'IEEE Std 1003.1 (POSIX.1-2024): Shell Command Language'
    url: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html
    accessed: "2026-12-09"
    license: All rights reserved
  - id: gnu-bash
    publisher: Free Software Foundation
    title: GNU Bash Reference Manual
    url: https://www.gnu.org/software/bash/manual/bash.html
    accessed: "2026-12-09"
    license: GFDL-1.3
  - id: stdin-manual
    publisher: Linux man-pages project
    title: 'stdin(3): standard I/O streams'
    url: https://man7.org/linux/man-pages/man3/stdin.3.html
    accessed: "2026-12-24"
    license: Public domain
  - id: linuxcommand-redirection
    publisher: William Shotts, LinuxCommand.org
    title: 'Learning the shell, Lesson 7: I/O Redirection'
    url: https://linuxcommand.org/lc3_lts0070.php
    accessed: "2026-12-24"
    license: Verbatim copying and distribution permitted
  - id: null-manual
    publisher: Linux man-pages project
    title: 'null(4): data sink'
    url: https://man7.org/linux/man-pages/man4/null.4.html
    accessed: "2026-12-24"
    license: GPL-2.0-or-later
  - id: ubuntu-command-line
    publisher: Canonical Ltd. (Ubuntu)
    title: 'Ubuntu OS documentation: The Linux command line for beginners'
    url: https://ubuntu.com/os/docs/latest/tutorial/learn-the-command-line/the-linux-command-line-for-beginners/
    accessed: "2026-12-25"
    license: All rights reserved
---

# Streams, redirection, and pipes

## In plain words

A Unix program normally starts with three standard data streams: **standard input** (`stdin`, file descriptor `0`) for reading data, **standard output** (`stdout`, `1`) for normal results, and **standard error** (`stderr`, `2`) for diagnostics. [src:stdin-manual] Redirection connects these streams to files, while a **pipe** (`|`) connects one command's stdout directly to the next command's stdin. [src:gnu-bash] [src:posix-shell]

By default, `stdin` reads from the keyboard and both `stdout` and `stderr` write to the terminal screen. [src:linuxcommand-redirection] [src:stdin-manual] Redirection rewires those channels before the command executes: `>` writes `stdout` to a file (creating or replacing it), `>>` appends to the end of a file, `2>` redirects `stderr`, and `2>&1` sends `stderr` to wherever `stdout` is currently pointed. [src:gnu-bash]

Sending output to `/dev/null` discards it quietly (for instance `2>/dev/null` hides permission warnings). [src:null-manual] A pipeline such as `cat list.txt | sort | wc -l` passes data from stage to stage without temporary files of your own to name and delete, and by default carries `stdout` only while leaving `stderr` visible on the terminal. [src:ubuntu-command-line] [src:gnu-bash] [src:stdin-manual]

## Picture

```quarry-visual
caption: Redirection and pipes route stdout (1) separately from stderr (2). [src:gnu-bash]
alt: 'A left-to-right flowchart: stdin 0 feeds into command; solid arrow stdout 1 leads to pipe or >, while dashed arrow stderr 2 leads to terminal/2>.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        I[stdin 0] --> P[command]
        P -->|stdout 1| O[pipe or >]
        P -.->|stderr 2| E[terminal/2>]
    title: Standard streams of a command
  alt: 'A left-to-right flowchart: stdin 0 feeds into command; solid arrow stdout 1 leads to pipe or >, while dashed arrow stderr 2 leads to terminal/2>.'
```

![A left-to-right flowchart: stdin 0 feeds into command; solid arrow stdout 1 leads to pipe or >, while dashed arrow stderr 2 leads to terminal/2>.](./assets/diagrams/streams-redirection-and-pipes-picture-1.svg)

## Why it works

When a program writes its error messages to `stderr`, they stay out of the saved file and of the next command in a pipe unless you send them there. [src:stdin-manual] [src:gnu-bash] Redirecting `> output.log 2>&1` merges both streams into one log file when you want a single transcript of a build or test run. [src:gnu-bash]

## The rule

Use `>` to overwrite and `>>` to append `stdout`, `2>` to capture `stderr`, `> log.txt 2>&1` (in that order) to capture both streams together, and `|` to pass `stdout` to another command's `stdin`. [src:posix-shell] [src:gnu-bash]

## How to do it

1. Save a command's output with `ls -1 src > files.txt`, which replaces any `files.txt` already there, or add new lines with `echo "done" >> files.txt`. [src:posix-shell]
2. Separate error messages into their own log using `ls src missing 1> ok.txt 2> err.txt`.
3. Combine stdout and stderr into one file by redirecting stdout first, then pointing descriptor 2 to the current target of descriptor 1: `cmd > run.log 2>&1`. [src:gnu-bash]
4. Feed one command's output into another with a pipe: `ls -1 | wc -l` counts the lines `ls` prints, normally one for each name that is not hidden.
5. Discard error messages you do not need, without hiding the results, using `find /etc -name "*.conf" 2>/dev/null`.

## Worked example

```quarry-example
- id: git-and-command-line/the-unix-shell/streams-redirection-and-pipes/separate-stdout-and-stderr
  title: Split stdout and stderr into separate files
  code: |-
    d=$(mktemp -d) && cd "$d" &&
    touch existing.txt &&
    ls existing.txt missing.txt > out.txt 2> err.txt
    cat out.txt
    cat err.txt
  stdin: ""
  output: |
    existing.txt
    ls: cannot access 'missing.txt': No such file or directory
  text: '`mktemp -d` makes a new empty folder, and `&&` stops the chain if that fails, so no file of yours is overwritten. The error message is worded a little differently on macOS. With `existing.txt` present and `missing.txt` absent, `>` captures descriptor 1 (`existing.txt`) in `out.txt`, while `2>` captures descriptor 2 (the missing-file error) in `err.txt`. Neither stream pollutes the other. [src:gnu-bash]'
```

## Trace

```quarry-trace
caption: Trace where descriptor 1 and descriptor 2 point under each redirection
columns:
- Redirection
- stdout (1) goes to
- stderr (2) goes to
rows:
- cells:
  - '`cmd > a.txt`'
  - '`a.txt` (overwritten)'
  - inherited destination (terminal if unchanged)
  text: Only descriptor 1 is redirected; descriptor 2 keeps its inherited destination (the terminal if stderr already points there). [src:posix-shell]
- cells:
  - '`cmd >> a.txt`'
  - '`a.txt` (appended)'
  - inherited destination (terminal if unchanged)
  text: '`>>` preserves existing content and writes at the end; descriptor 2 keeps its inherited destination. [src:posix-shell]'
- cells:
  - '`cmd > a.txt 2>&1`'
  - '`a.txt`'
  - '`a.txt`'
  text: Descriptor 1 is pointed to `a.txt` first, then descriptor 2 copies that target. [src:gnu-bash]
- cells:
  - '`cmd 2>&1 > a.txt`'
  - '`a.txt`'
  - original stdout destination (terminal if unchanged)
  text: 'Order matters: descriptor 2 copied the original stdout destination (the terminal if stdout started there) before descriptor 1 moved to `a.txt`. [src:gnu-bash]'
```

## The trap

Never redirect a command's output back into the same file it is reading, as in `sort names.txt > names.txt`. The shell opens and truncates `names.txt` to zero bytes for `>` before `sort` even begins reading, wiping out your file. Write to a temporary name and move it into place on success: `sort names.txt > names.tmp && mv names.tmp names.txt`. [src:gnu-bash]

## Quick checks

```quarry-quick
- id: git-and-command-line/the-unix-shell/streams-redirection-and-pipes/order-of-2-to-1
  q: Why does `cmd 2>&1 > all.log` fail to write error messages into `all.log`?
  a: Redirections apply left to right, so `2>&1` copies `stdout`'s original destination (such as the terminal) before `> all.log` moves `stdout` to the file.
  why: 'To send both streams to `all.log`, point `stdout` to the file first: `cmd > all.log 2>&1`.'
  cite: gnu-bash
- id: git-and-command-line/the-unix-shell/streams-redirection-and-pipes/truncate-same-file
  q: What happens if you run `sort scores.txt > scores.txt`?
  a: '`scores.txt` becomes empty because the shell truncates it before `sort` reads it.'
  why: The shell sets up redirections before it starts the command. Sorting into a new file and renaming it on success keeps the data.
  cite: posix-shell
```
