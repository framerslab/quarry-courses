---
id: ab1053f7-dc6b-5ace-840c-7370bbd5a56a
slug: quoting-exit-codes-help-and-terminal-editors
title: Quoting, exit codes, and editors
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: git-and-command-line/the-unix-shell/quoting-exit-codes-help-and-terminal-editors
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
  - id: pro-git-setup
    publisher: Scott Chacon & Ben Straub / Git Project
    title: 'Pro Git (2nd ed.): First-Time Git Setup'
    url: https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup
    accessed: "2026-12-09"
    license: CC BY-NC-SA 3.0
---

# Quoting, exit codes, and editors

## In plain words

Shell quoting controls which characters the shell expands before running a command, while an **exit code** is the integer a finished command returns to report success (`0`) or failure (non-zero). This lesson covers quoting rules, exit codes, manual pages, job control, and basic terminal editors. [src:posix-shell]

**Single quotes** (`'$USER'`) preserve every character literally. **Double quotes** (`"$USER"`) keep spaces together as one argument while still expanding `$VAR` environment variables and `$(...)` command substitutions. A **backslash** (`\`) escapes the single character immediately after it. [src:gnu-bash]

The special variable `$?` holds the exit code of the last command. Logical lists act on it: `cmd1 && cmd2` runs `cmd2` only if `cmd1` returns `0`, while `cmd1 || cmd2` runs `cmd2` only if `cmd1` fails. Read built-in documentation with `man grep` (press `q` to quit) or `grep --help`, stop a runaway command with `Ctrl+C`, suspend with `Ctrl+Z` and resume with `fg`, and edit files in `nano` (`Ctrl+O` save, `Ctrl+X` exit) or `vim` (`i` to insert, `Esc` for normal mode, `:wq` to save and quit, `:q!` to quit a file without saving, `:cq` to exit non-zero and cancel a Git commit prompt). [src:posix-shell] [src:pro-git-setup]

## Picture

```quarry-visual
caption: Exit code 0 triggers &&; any non-zero exit code triggers ||. [src:posix-shell]
alt: 'A top-down flowchart: Run command 1 flows into an Exit status decision; 0 success branches to Run && command, and non-zero branches to Run || fallback. [src:posix-shell]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        A[Run command 1] --> B{Exit status?}
        B -->|0 success| C[Run && command]
        B -->|non-zero| D[Run || fallback]
    title: Exit status controls && and ||
  alt: 'A top-down flowchart: Run command 1 flows into an Exit status decision; 0 success branches to Run && command, and non-zero branches to Run || fallback. [src:posix-shell]'
```

![A top-down flowchart: Run command 1 flows into an Exit status decision; 0 success branches to Run && command, and non-zero branches to Run || fallback.](./assets/diagrams/quoting-exit-codes-help-and-terminal-editors-picture-1.svg)

## Why it works

Without double quotes, a filename containing a space like `my report.txt` splits into two separate arguments (`my` and `report.txt`), causing commands to fail or touch the wrong files. [src:gnu-bash] Git launches the configured terminal editor when you commit without `-m` or run an interactive rebase, defaulting to `vi` or `vim` unless you set another editor with `git config --global core.editor nano`. [src:pro-git-setup]

## The rule

Quote variables in double quotes (`"$file"`) to preserve spaces while allowing expansion, use single quotes for literal text, and chain dependent steps with `&&` so the next command runs only if the preceding command exits with status `0` (a nonzero status skips the rest of a pure `&&` chain, while the script can continue after the chain). [src:posix-shell] [src:gnu-bash]

## How to do it

1. Wrap variable expansions in double quotes (`ls "$dir"`) and fixed patterns containing `$` or `*` in single quotes (`grep '$PATH' note.txt`). [src:gnu-bash]
2. Inspect the previous exit code immediately with `echo $?`, where `0` means success. [src:posix-shell]
3. Chain commands that depend on prior success with `&&` (for example `mkdir dist && cp app.js dist/`), and provide a fallback with `||`. [src:posix-shell]
4. Open manuals with `man command` (`/` searches, `q` quits) and interrupt stuck processes with `Ctrl+C`.
5. If Git opens `vim`, press `Esc`, then type `:wq` and Enter to save and exit (or `:cq` and Enter to return an error and cancel the Git operation reliably, even when a message is prefilled); set `git config --global core.editor nano` if you prefer `nano`. [src:pro-git-setup]

## Worked example

```quarry-example
- id: git-and-command-line/the-unix-shell/quoting-exit-codes-help-and-terminal-editors/quoting-and-chaining
  title: Compare single vs double quotes and check exit status
  code: |-
    name="Alex"
    echo '$name'
    echo "$name"
    ls missing.txt && echo "found" || echo "not found"
    echo $?
  stdin: ""
  output: |
    $name
    Alex
    ls: missing.txt: No such file or directory
    not found
    0
  text: Single quotes print `$name` verbatim, while double quotes expand it to `Alex`. Because `ls missing.txt` exits non-zero, `&& echo "found"` is skipped and `|| echo "not found"` runs; `echo` itself succeeds, so the final `$?` is `0`. [src:posix-shell]
```

## Trace

```quarry-trace
caption: Trace how quoting changes arguments and how && responds to the preceding command's exit status (assuming touch and echo succeed and missing.txt is absent) [src:gnu-bash] [src:posix-shell]
columns:
- Expression
- Arguments seen by command
- Exit code ($?)
rows:
- cells:
  - '`touch "my note.txt"`'
  - "1 arg: `my note.txt`"
  - "0"
  text: Double quotes keep the space inside a single filename. [src:posix-shell]
- cells:
  - '`echo ''$HOME''`'
  - "1 arg: `$HOME`"
  - "0"
  text: Single quotes prevent `$HOME` from expanding. [src:gnu-bash]
- cells:
  - '`test -f missing.txt`'
  - "2 args: `-f`, `missing.txt`"
  - "1"
  text: The `-f` operator checks whether `missing.txt` names a regular file; because the file is absent, `test` returns non-zero (`1`). [src:posix-shell]
- cells:
  - '`test -f missing.txt && echo ok`'
  - '`echo` does not run'
  - "1"
  text: '`&&` short-circuits on non-zero status and preserves exit code `1`. [src:posix-shell]'
```

## The trap

Using a semicolon (`cmd1 ; cmd2`) runs `cmd2` even when `cmd1` fails. If `cd /nonexistent ; rm -rf *` fails to change directories, the semicolon still executes `rm -rf *` inside your current folder. Always use `&&` (`cd /target && rm -rf build`) when step two depends on step one succeeding. [src:posix-shell]

## Quick checks

```quarry-quick
- id: git-and-command-line/the-unix-shell/quoting-exit-codes-help-and-terminal-editors/single-vs-double-quotes
  q: With `branch=main`, what is the difference between `echo "$branch"` and `echo '$branch'`?
  a: '`echo "$branch"` prints `main`; `echo ''$branch''` prints the literal characters `$branch`.'
  why: Double quotes allow `$variable` expansion, whereas single quotes treat every character literally.
  cite: gnu-bash
- id: git-and-command-line/the-unix-shell/quoting-exit-codes-help-and-terminal-editors/exit-vim-without-saving
  q: Git opened `vim` for a commit message (for example during `git commit --amend`) and you want to cancel the Git operation cleanly without committing. What keys do you press?
  a: Press `Esc`, type `:cq`, and press Enter.
  why: '`Esc` returns `vim` to normal mode, and `:cq` quits without writing while returning a non-zero exit code so Git reliably cancels the operation even when a commit message was prefilled.'
  cite: pro-git-setup
```
