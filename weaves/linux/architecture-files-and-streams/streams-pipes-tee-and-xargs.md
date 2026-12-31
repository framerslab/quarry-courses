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
  - id: man-xargs
    publisher: GNU Findutils (man7.org)
    title: 'xargs(1): build and execute command lines from standard input'
    url: https://man7.org/linux/man-pages/man1/xargs.1.html
    accessed: "2026-12-24"
    license: GPLv3+
  - id: man-stdin
    publisher: Linux man-pages Project (man7.org)
    title: 'stdin(3): standard I/O streams'
    url: https://man7.org/linux/man-pages/man3/stdin.3.html
    accessed: "2026-12-24"
    license: Public domain
  - id: gnu-bash
    publisher: GNU Project / Free Software Foundation
    title: 'Bash Reference Manual: 3.6 Redirections'
    url: https://www.gnu.org/software/bash/manual/bash.html#Redirections
    accessed: "2026-12-23"
    license: GFDL 1.3
    section: Redirections
  - id: debian-reference-shell
    publisher: Osamu Aoki / Debian Project
    title: 'Debian Reference: Chapter 1. GNU/Linux tutorials'
    url: https://www.debian.org/doc/manuals/debian-reference/ch01.en.html#_typical_command_sequences_and_shell_redirection
    accessed: "2026-12-24"
    license: GPL
    section: Typical command sequences and shell redirection
  - id: debian-handbook-user-space
    publisher: Raphael Hertzog & Roland Mas / Debian Project
    title: 'The Debian Administrator''s Handbook: B.5. The User Space'
    url: https://www.debian.org/doc/manuals/debian-handbook/sect.user-space.en.html
    accessed: "2026-12-25"
    license: GPLv2+ / CC BY-SA 3.0
  - id: man-tee
    publisher: GNU Coreutils (man7.org)
    title: 'tee(1): read from standard input and write to standard output and files'
    url: https://man7.org/linux/man-pages/man1/tee.1.html
    accessed: "2026-12-24"
    license: GPLv3+
  - id: bash-pitfalls
    publisher: Greg's Wiki (mywiki.wooledge.org)
    title: 'BashPitfalls: sudo mycmd > /myfile'
    url: https://mywiki.wooledge.org/BashPitfalls#pf53
    accessed: "2026-12-25"
    license: All rights reserved
    section: sudo mycmd > /myfile
  - id: man-printf
    publisher: GNU Coreutils (man7.org)
    title: 'printf(1): format and print data'
    url: https://man7.org/linux/man-pages/man1/printf.1.html
    accessed: "2026-12-24"
    license: GPLv3+
---

# Streams, redirection, tee, and xargs

## In plain words

A program started from a shell normally begins with three open **standard streams**, which it inherits from the shell: **stdin** (file descriptor `0`), **stdout** (file descriptor `1`), and **stderr** (file descriptor `2`). [src:man-stdin] Shell redirection operators (`>`, `>>`, `2>`, `2>&1`) rewire those file descriptors to files or `/dev/null`, while pipes (`|`), `tee`, and `xargs` connect programs into composable administration pipelines. [src:debian-reference-shell] [src:man-tee] [src:posix-xargs]

Output redirection `cmd > out.txt` truncates and writes stdout, `>>` appends, and `2> err.txt` directs stderr (file descriptor 2) to `err.txt` instead of mixing diagnostics into stdout. [src:gnu-bash] [src:debian-reference-shell] To merge both streams into one file, write `cmd > all.log 2>&1` in left-to-right order: first point fd 1 at `all.log`, then duplicate fd 2 to the target fd 1 holds at that point. In an interactive terminal where fd 1 initially points to the terminal, writing `2>&1 > all.log` reverses the order and leaves stderr on the terminal while moving only stdout to `all.log`. [src:gnu-bash] [src:man-stdin]

A pipe `cmd1 | cmd2` connects `cmd1`'s stdout directly to `cmd2`'s stdin without creating temporary files. [src:gnu-bash] [src:debian-handbook-user-space] `tee` duplicates a stream so you can watch output on the terminal (or keep piping it) while also writing it to a file: plain `tee file` truncates and overwrites an existing file, whereas `tee -a file` appends to the end without discarding prior lines. [src:man-tee] `xargs` converts stdin into command-line arguments for tools like `rm`, `chmod`, or `ls` that expect filenames as arguments rather than stdin. Ordinary `xargs` splits input on whitespace and interprets quotes and backslashes; pairing `find ... -print0` with `xargs -0` delimits entries with NUL bytes so filenames containing spaces, quotes, or newlines stay intact as single arguments. [src:man-xargs]

## Picture

```quarry-visual
caption: Redirection merges fd 2 into fd 1, then tee splits the stream to a file and xargs.
alt: 'A left-to-right flowchart: Command outputs fd 1 stdout and fd 2 stderr; 2>&1 merges them; tee writes one copy to run.log and pipes the other into xargs.'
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
  alt: 'A left-to-right flowchart: Command outputs fd 1 stdout and fd 2 stderr; 2>&1 merges them; tee writes one copy to run.log and pipes the other into xargs.'
```

![A left-to-right flowchart: Command outputs fd 1 stdout and fd 2 stderr; 2>&1 merges them; tee writes one copy to run.log and pipes the other into xargs.](./assets/diagrams/streams-pipes-tee-and-xargs-picture-1.svg)

## Why it works

The shell sets up file descriptors 0, 1, and 2 before it starts a command, so utilities read and write stream numbers without hard-coding filenames or terminal paths. [src:gnu-bash] [src:man-stdin] `xargs -0` reads NUL-delimited paths from stdin and splits them into batches that fit the system `ARG_MAX` command-line limit while passing filenames containing spaces as single arguments. [src:posix-xargs]

## The rule

Remember redirections evaluate left to right (`> file 2>&1` merges both streams into `file`), use `sudo tee` when writing privileged files from a pipeline, and always pair `find -print0` with `xargs -0` for arbitrary filenames. [src:gnu-bash] [src:bash-pitfalls] [src:posix-xargs]

## How to do it

1. Silence noisy error messages during a search by sending stderr to the bit bucket: `find / -name '*.conf' 2>/dev/null`. [src:debian-reference-shell]
2. Capture both normal output and errors into one log with `backup.sh > backup.log 2>&1`. [src:debian-reference-shell]
3. Write output to a root-owned file from a non-root pipeline with `echo 'vm.swappiness=10' | sudo tee /etc/sysctl.d/99-swap.conf`. This replaces any file of that name, so look first, and use `tee -a` to keep its lines. [src:bash-pitfalls]
4. Preview the matched files without deleting them by piping into GNU `xargs -0 -r printf '%q\n'` (`find . -type f -name '*.tmp' -print0 | xargs -0 -r printf '%q\n'`), which shell-escapes spaces, quotes, and embedded newlines so each argument prints unambiguously on its own line. With `-r`, `xargs` runs nothing when no file matched. [src:man-xargs] [src:man-printf]
5. Once the previewed paths match, run the deletion command with NUL delimiters: `find . -type f -name '*.tmp' -print0 | xargs -0 -r rm -v` (add `-p` to prompt before each batch; `-t` prints each command while still running it). [src:posix-xargs]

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
  text: On GNU/Linux, this subshell sets `LC_ALL=C`, moves into a temporary directory from `mktemp -d` (exiting the subshell if `mktemp` or `cd` fails), creates `demo/api server.log` and `demo/worker.log`, and captures both the `ls` error message and `demo/worker.log` in `check.log` via `> check.log 2>&1`. Pairing `-print0` with GNU `sort -z` and `xargs -0` passes `demo/api server.log` as one argument despite its space, and `tee` writes the GNU `wc -l` line counts to stdout and `counts.txt` (exact error wording and column alignment vary by utility implementation).
```

## Trace

```quarry-trace
caption: Trace fd 1 and fd 2 destinations across four redirection and pipe patterns (starting from an interactive terminal)
columns:
- Redirection
- fd 1 (stdout) goes to
- fd 2 (stderr) goes to
rows:
- cells:
  - '`cmd > out.log`'
  - '`out.log`'
  - Terminal
  text: Plain `>` redirects file descriptor 1 only, leaving file descriptor 2 attached to the terminal. [src:gnu-bash] [src:man-stdin]
- cells:
  - '`cmd > out.log 2> err.log`'
  - '`out.log`'
  - '`err.log`'
  text: Separate redirections point fd 1 to `out.log` and fd 2 to `err.log` independently, keeping normal output and diagnostics in distinct files. [src:debian-reference-shell]
- cells:
  - '`cmd 2>/dev/null | wc -l`'
  - Pipe to `wc -l` (fd 0)
  - '`/dev/null` (discarded)'
  text: The pipe connects fd 1 to `wc -l`'s stdin (fd 0), while `2>/dev/null` sends fd 2 to `/dev/null` so diagnostics neither print to the terminal nor enter the pipe. [src:debian-reference-shell]
- cells:
  - '`cmd 2>&1 | tee all.log`'
  - '`tee` -> terminal & `all.log`'
  - '`tee` -> terminal & `all.log`'
  text: The pipe wires stdout first; `2>&1` then attaches stderr to that same pipe before `tee` splits it. [src:gnu-bash] [src:man-tee]
```

## The trap

Running `sudo echo '10.0.0.5 db' >> /etc/hosts` fails with `Permission denied` even with `sudo`, because your **unprivileged shell** opens `>> /etc/hosts` before launching `sudo echo`. Instead, pipe into `sudo tee -a /etc/hosts >/dev/null` so the privileged `tee` process opens the file. [src:bash-pitfalls] [src:gnu-bash] [src:man-tee]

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
  cite: man-tee
- id: linux/architecture-files-and-streams/streams-pipes-tee-and-xargs/print0-xargs
  q: From a directory whose only entry is the regular file `q4 report.txt`, you run `find . -type f -name '*.txt' | xargs chmod 640`. What two wrong filename arguments does `chmod` receive, and which `find`/`xargs` flag pair passes `./q4 report.txt` as one intact argument?
  a: Plain `xargs` splits on the space and invokes `chmod 640 ./q4 report.txt` (passing `./q4` and `report.txt` as two separate nonexistent paths instead of `./q4 report.txt`). Pairing `find . -type f -name '*.txt' -print0 | xargs -0 chmod 640` delimits entries with NUL bytes so `./q4 report.txt` arrives as a single argument.
  why: Because NUL bytes cannot appear in POSIX filenames, `-print0` and `-0` preserve spaces, quotes, and embedded newlines without relying on whitespace splitting.
  cite: posix-xargs
```
