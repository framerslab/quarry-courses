---
id: a1edbfe8-b30a-5591-a8b8-59c66fe904b0
slug: permissions-environment-and-path
title: File permissions, env, and PATH
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: git-and-command-line/the-unix-shell/permissions-environment-and-path
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: posix-chmod
    publisher: The Open Group / IEEE
    title: 'IEEE Std 1003.1 (POSIX.1-2024): chmod'
    url: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/chmod.html
    accessed: "2026-12-09"
    license: All rights reserved
  - id: posix-env
    publisher: The Open Group / IEEE
    title: 'IEEE Std 1003.1 (POSIX.1-2024): Environment Variables'
    url: https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap08.html
    accessed: "2026-12-09"
    license: All rights reserved
  - id: gnu-bash
    publisher: Free Software Foundation
    title: GNU Bash Reference Manual
    url: https://www.gnu.org/software/bash/manual/bash.html
    accessed: "2026-12-09"
    license: GFDL-1.3
---

# File permissions, env, and PATH

## In plain words

Every Unix file carries nine permission bits divided into three groups: owner, group, and others, each granting read (`r`), write (`w`), or execute (`x`) access. When you type a command name without a slash, the shell checks the colon-separated directories stored in your `PATH` environment variable in order to locate the program. [src:posix-chmod] [src:posix-env]

Running `ls -l` prints a ten-character mode string such as `-rwxr-xr-x`. The first character is the file type (`-` for a regular file, `d` for a directory). The remaining nine split into three triads: owner (`rwx`), group (`r-x`), and others (`r-x`). In octal shorthand, `r` is 4, `w` is 2, and `x` is 1, so `rwxr-xr-x` equals `755` and `rw-r--r--` equals `644`. [src:posix-chmod]

The operating system enforces these permissions before reading, writing, or launching any program. **Environment variables** (`env` lists them, `export NAME=value` passes them to child processes) configure tools and include `HOME`, `USER`, and `PATH`. Use `command -v git` to print the exact executable path the shell will launch. [src:posix-env] [src:gnu-bash] Bare `chmod +x` respects `umask` and sets only the unmasked execute bits, whereas `chmod a+x` explicitly sets execute for user, group, and others regardless of `umask`. [src:posix-chmod]

## Picture

```quarry-visual
caption: When the shell searches PATH for an external command, it searches directories from left to right and selects the first executable match. [src:posix-env]
alt: 'A top-down flowchart: running git checks /usr/local/bin first; on not here, it checks /usr/bin; on found with execute permission, it runs /usr/bin/git.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        A[Run: git] --> B["/usr/local/bin"]
        B -->|not here| C["/usr/bin"]
        C -->|found +x| D[Run /usr/bin/git]
    title: How the shell resolves PATH
  alt: 'A top-down flowchart: running git checks /usr/local/bin first; on not here, it checks /usr/bin; on found with execute permission, it runs /usr/bin/git.'
```

![A top-down flowchart: running git checks /usr/local/bin first; on not here, it checks /usr/bin; on found with execute permission, it runs /usr/bin/git.](./assets/diagrams/permissions-environment-and-path-picture-1.svg)

## Why it works

Programs inspect the three permission groups before granting access: SSH refuses a private key readable by group or others, requiring `chmod 600`. [src:posix-chmod] Because `PATH` is configurable and usually excludes the current directory `.` by default, typing a bare script name searches `PATH` rather than the current folder; writing `./deploy.sh` specifies the current directory explicitly whether or not `.` is in `PATH`. [src:posix-env]

## The rule

Change permissions with `chmod` using symbolic flags (`+x`, `go-rwx`) or octal sums (`r=4`, `w=2`, `x=1`), and run scripts in the current folder as `./script.sh` to specify the current directory explicitly whether or not `PATH` includes `.`. [src:posix-chmod] [src:posix-env]

## How to do it

1. Inspect modes with `ls -l file` and read the three triads: owner, group, others. [src:posix-chmod]
2. Make a script runnable for everyone with `chmod a+x script.sh` (explicit `a` ignores `umask`, unlike bare `+x`) or set exact bits with `chmod 755 script.sh`. [src:posix-chmod]
3. Lock down a private key or secret file to owner-only read/write using `chmod 600 secret.key`. [src:posix-chmod]
4. Check which executable a name resolves to with `command -v python3` and inspect `echo "$PATH"`. [src:posix-env]
5. Add a personal bin folder for the current session with `export PATH="$HOME/bin:$PATH"`. [src:gnu-bash]

## Worked example

```quarry-example
- id: git-and-command-line/the-unix-shell/permissions-environment-and-path/make-script-executable
  title: Set execute permission and run a local script
  code: |-
    printf '#!/usr/bin/env bash\necho "All checks ok"\n' > check.sh
    chmod 644 check.sh
    ls -l check.sh
    chmod a+x check.sh
    ls -l check.sh
    ./check.sh
  stdin: ""
  output: |
    -rw-r--r-- 1 alex staff 41 Dec 9 10:00 check.sh
    -rwxr-xr-x 1 alex staff 41 Dec 9 10:00 check.sh
    All checks ok
  text: Before `chmod a+x`, the mode is `644` (`rw-r--r--`), so `./check.sh` would fail with Permission denied. Adding `a+x` sets the execute bit for owner, group, and others regardless of `umask` (`755`), and the leading `./` runs `check.sh` from the current directory explicitly whether or not `.` is on `PATH`. [src:posix-chmod] [src:posix-env]
```

## Trace

```quarry-trace
caption: Convert each permission triad into its octal digit [src:posix-chmod]
columns:
- Group
- Bits
- Weights (4+2+1)
- Octal digit
rows:
- cells:
  - Owner
  - '`rwx`'
  - "4 + 2 + 1"
  - "7"
  text: Owner can read, write, and execute the file. [src:posix-chmod]
- cells:
  - Group
  - '`r-x`'
  - "4 + 0 + 1"
  - "5"
  text: Group members can read and execute, but not modify. [src:posix-chmod]
- cells:
  - Others
  - '`---`'
  - "0 + 0 + 0"
  - "0"
  text: Other users have no access; together the mode is `750`. [src:posix-chmod]
```

## The trap

Writing `PATH=/home/alex/bin` without `:$PATH` overwrites your entire search path so even `ls` and `git` report `command not found` until you restore `PATH` or open a new shell. Always prepend or append to the existing value: `export PATH="$HOME/bin:$PATH"`. Also remember that `chmod 777` gives every user write access and should never be used to fix permission errors. [src:posix-env] [src:gnu-bash]

## Quick checks

```quarry-quick
- id: git-and-command-line/the-unix-shell/permissions-environment-and-path/octal-mode-600
  q: What permission string does `chmod 600 id_ed25519` set on a regular file?
  a: '`-rw-------` (owner read and write only; no group or other permissions).'
  why: "6 equals 4 + 2 (`rw-`) for the owner, and 0 equals `---` for both group and others."
  cite: posix-chmod
- id: git-and-command-line/the-unix-shell/permissions-environment-and-path/why-dot-slash
  q: You made `build.sh` executable in your working directory, yet typing `build.sh` prints `command not found`. Why, and how do you run it?
  a: The shell cannot find `build.sh` through `PATH` (`.` is typically omitted by default); run it with `./build.sh` to specify the current directory explicitly.
  why: The shell searches `PATH` only for bare names without a slash; `./build.sh` provides an explicit relative path regardless of whether `.` is in `PATH`.
  cite: posix-env
```
