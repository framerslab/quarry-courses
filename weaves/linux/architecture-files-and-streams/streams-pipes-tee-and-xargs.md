---
id: "8e8b352a-7381-58fc-8a2b-2f33c95e88c6"
slug: streams-pipes-tee-and-xargs
title: Streams, redirection, tee, and xargs
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/architecture-files-and-streams/streams-pipes-tee-and-xargs
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: posix-redir
    publisher: The Open Group / IEEE
    title: 'IEEE Std 1003.1 (POSIX.1-2024) Shell Command Language: Redirection'
    url: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html
    accessed: "2026-12-09"
    license: All rights reserved
  - id: posix-xargs
    publisher: The Open Group / IEEE
    title: 'IEEE Std 1003.1 (POSIX.1-2024) xargs: construct argument lists'
    url: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/xargs.html
    accessed: "2026-12-09"
    license: All rights reserved
  - id: tlcl-redir
    publisher: William Shotts / LinuxCommand.org
    title: 'The Linux Command Line: Redirection'
    url: https://linuxcommand.org/tlcl.php
    accessed: "2026-12-09"
    license: CC BY-NC-ND 3.0
---

# Streams, redirection, tee, and xargs

## In plain words

Every Linux process opens three **standard streams** by default: **stdin** (file descriptor `0`), **stdout** (file descriptor `1`), and **stderr** (file descriptor `2`). Shell redirection operators (`>`, `>>`, `2>`, `2>&1`) rewire those file descriptors to files or `/dev/null`, while pipes (`|`), `tee`, and `xargs` connect programs into composable administration pipelines. [src:posix-redir] [src:posix-xargs]

Output redirection `cmd > out.txt` truncates and writes stdout, `>>` appends, and `2> err.txt` directs stderr (file descriptor 2) to `err.txt` instead of mixing diagnostics into stdout. To merge both streams into one file, write `cmd > all.log 2>&1` in left-to-right order: first point fd 1 at `all.log`, then duplicate fd 2 to the target fd 1 holds at that point. In an interactive terminal where fd 1 initially points to the terminal, writing `2>&1 > all.log` reverses the order and leaves stderr on the terminal while moving only stdout to `all.log`. [src:posix-redir]

A pipe `cmd1 | cmd2` connects `cmd1`'s stdout directly to `cmd2`'s stdin without creating temporary files. `tee` duplicates a stream so you can watch output on the terminal (or keep piping it) while also writing it to a file: plain `tee file` truncates and overwrites an existing file, whereas `tee -a file` appends to the end without discarding prior lines. `xargs` converts stdin into command-line arguments for tools like `rm`, `chmod`, or `ls` that expect filenames as arguments rather than stdin. Ordinary `xargs` splits input on whitespace and interprets quotes and backslashes; pairing `find ... -print0` with `xargs -0` delimits entries with NUL bytes so filenames containing spaces, quotes, or newlines stay intact as single arguments. [src:posix-xargs] [src:tlcl-redir]

## Picture

```quarry-visual
caption: Redirection merges fd 2 into fd 1, then tee splits the stream to a file and xargs. [src:posix-redir]
alt: 'A left-to-right flowchart: Command outputs fd 1 stdout and fd 2 stderr; 2>&1 merges them; tee writes one copy to run.log and pipes the other into xargs. [src:posix-redir]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        C[Command] -->|fd 1| M[Merge 2>&1]
        C -.->|fd 2| M
        M -->|pipe| T[tee run.log]
        T --> L[(run.log)]
        T -->|stdout| X[xargs]
    title: Streams, 2>&1, tee, and xargs
  alt: 'A left-to-right flowchart: Command outputs fd 1 stdout and fd 2 stderr; 2>&1 merges them; tee writes one copy to run.log and pipes the other into xargs. [src:posix-redir]'
```

![A left-to-right flowchart: Command outputs fd 1 stdout and fd 2 stderr; 2>&1 merges them; tee writes one copy to run.log and pipes the other into xargs.](./assets/diagrams/streams-pipes-tee-and-xargs-picture-1.svg)

## Why it works

POSIX shells wire file descriptors 0, 1, and 2 before executing a command, so utilities read and write stream numbers without hard-coding filenames or terminal paths. [src:posix-redir] `xargs -0` reads NUL-delimited paths from stdin and splits them into batches that fit the system `ARG_MAX` command-line limit while passing filenames containing spaces as single arguments. [src:posix-xargs]

## The rule

Remember redirections evaluate left to right (`> file 2>&1` merges both streams into `file`), use `sudo tee` when writing privileged files from a pipeline, and always pair `find -print0` with `xargs -0` for arbitrary filenames. [src:posix-redir] [src:posix-xargs]

## How to do it

1. Silence noisy error messages during a search by sending stderr to the bit bucket: `find / -name '*.conf' 2>/dev/null`. [src:posix-redir]
2. Capture both normal output and errors into one log with `backup.sh > backup.log 2>&1`. [src:posix-redir]
3. Write output to a root-owned file from a non-root pipeline with `echo 'vm.swappiness=10' | sudo tee /etc/sysctl.d/99-swap.conf`. [src:tlcl-redir]
4. Preview the matched files without deleting them by piping into GNU `xargs -0 printf '%q\n'` (`find . -type f -name '*.tmp' -print0 | xargs -0 printf '%q\n'`), which shell-escapes spaces, quotes, and embedded newlines so each argument prints unambiguously on its own line. [src:posix-xargs]
5. Once the previewed paths match, run the deletion command with NUL delimiters: `find . -type f -name '*.tmp' -print0 | xargs -0 rm -v` (add `-p` to prompt before each batch; `-t` prints each command while still running it). [src:posix-xargs]

## Worked example

```quarry-example
- id: linux/architecture-files-and-streams/streams-pipes-tee-and-xargs/redirect-tee-and-null-xargs
  title: Merge stdout and stderr into a log and count lines across filenames with spaces
  code: |-
    (
      export LC_ALL=C
      WORK_DIR=$(mktemp -d) || exit 1
      cd "$WORK_DIR" || exit 1
      mkdir -p demo
      printf 'a\nb\n' > "demo/api server.log"
      printf 'c\n' > demo/worker.log
      ls demo/worker.log demo/missing.log > check.log 2>&1
      cat check.log
      find demo -type f -name '*.log' -print0 | sort -z | xargs -0 wc -l | tee counts.txt
    )
  stdin: ""
  output: |
    ls: cannot access 'demo/missing.log': No such file or directory
    demo/worker.log
    2 demo/api server.log
    1 demo/worker.log
    3 total
  text: On GNU/Linux, this subshell sets `LC_ALL=C`, moves into a temporary directory from `mktemp -d` (exiting the subshell if `mktemp` or `cd` fails), creates `demo/api server.log` and `demo/worker.log`, and captures both the `ls` error message and `demo/worker.log` in `check.log` via `> check.log 2>&1`. Pairing `-print0` with GNU `sort -z` and `xargs -0` passes `demo/api server.log` as one argument despite its space, and `tee` writes the GNU `wc -l` line counts to stdout and `counts.txt` (exact error wording and column alignment vary by utility implementation). [src:posix-redir] [src:posix-xargs]
```

## Trace

```quarry-trace
caption: Trace fd 1 and fd 2 destinations across four redirection and pipe patterns (starting from an interactive terminal) [src:posix-redir]
columns:
- Redirection
- fd 1 (stdout) goes to
- fd 2 (stderr) goes to
rows:
- cells:
  - '`cmd > out.log`'
  - '`out.log`'
  - Terminal
  text: Plain `>` redirects file descriptor 1 only, leaving file descriptor 2 attached to the terminal. [src:posix-redir]
- cells:
  - '`cmd > out.log 2> err.log`'
  - '`out.log`'
  - '`err.log`'
  text: Separate redirections point fd 1 to `out.log` and fd 2 to `err.log` independently, keeping normal output and diagnostics in distinct files. [src:posix-redir]
- cells:
  - '`cmd 2>/dev/null | wc -l`'
  - Pipe to `wc -l` (fd 0)
  - '`/dev/null` (discarded)'
  text: The pipe connects fd 1 to `wc -l`'s stdin (fd 0), while `2>/dev/null` sends fd 2 to `/dev/null` so diagnostics neither print to the terminal nor enter the pipe. [src:posix-redir]
- cells:
  - '`cmd 2>&1 | tee all.log`'
  - '`tee` -> terminal & `all.log`'
  - '`tee` -> terminal & `all.log`'
  text: The pipe wires stdout first; `2>&1` then attaches stderr to that same pipe before `tee` splits it. [src:tlcl-redir]
```

## The trap

Running `sudo echo '10.0.0.5 db' >> /etc/hosts` fails with `Permission denied` even with `sudo`, because your **unprivileged shell** opens `>> /etc/hosts` before launching `sudo echo`. Instead, pipe into `sudo tee -a /etc/hosts >/dev/null` so the privileged `tee` process opens the file. [src:tlcl-redir] [src:posix-redir]

## Quick checks

```quarry-quick
- id: linux/architecture-files-and-streams/streams-pipes-tee-and-xargs/redir-order-bug
  q: A nightly script `sync.sh` must append its stdout and stderr to `/var/log/sync.log` without overwriting earlier runs. Which redirection form should you use, and why does `>` fail that requirement?
  a: Use `sync.sh >> /var/log/sync.log 2>&1`; plain `>` truncates the file before writing, erasing previous runs.
  why: '`>>` opens fd 1 in append mode on `/var/log/sync.log` before `2>&1` duplicates fd 1 onto fd 2, preserving earlier log lines while capturing both streams.'
  cite: posix-redir
- id: linux/architecture-files-and-streams/streams-pipes-tee-and-xargs/why-sudo-tee
  q: You want `build.sh` to send error diagnostics only to `build.err`, while normal output displays on the terminal and saves to `build.out`. Which pipeline achieves that?
  a: '`build.sh 2> build.err | tee build.out`.'
  why: '`2> build.err` routes fd 2 directly to `build.err` without merging it into the pipe, while the pipe feeds fd 1 into `tee build.out` so stdout prints to the terminal and writes to `build.out`.'
  cite: tlcl-redir
- id: linux/architecture-files-and-streams/streams-pipes-tee-and-xargs/print0-xargs
  q: From a directory whose only entry is the regular file `q4 report.txt`, you run `find . -type f -name '*.txt' | xargs chmod 640`. What two wrong filename arguments does `chmod` receive, and which `find`/`xargs` flag pair passes `./q4 report.txt` as one intact argument?
  a: Plain `xargs` splits on the space and invokes `chmod 640 ./q4 report.txt` (passing `./q4` and `report.txt` as two separate nonexistent paths instead of `./q4 report.txt`). Pairing `find . -type f -name '*.txt' -print0 | xargs -0 chmod 640` delimits entries with NUL bytes so `./q4 report.txt` arrives as a single argument.
  why: Because NUL bytes cannot appear in POSIX filenames, `-print0` and `-0` preserve spaces, quotes, and embedded newlines without relying on whitespace splitting.
  cite: posix-xargs
```
