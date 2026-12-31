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
  - id: pro-git-commit
    publisher: Scott Chacon & Ben Straub / Git Project
    title: 'Pro Git (2nd ed.): Recording Changes to the Repository'
    url: https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository#_committing_changes
    accessed: "2026-12-23"
    license: CC BY-NC-SA 3.0
    section: Committing Your Changes
  - id: git-var-docs
    publisher: Git Project
    title: 'git-var: show a Git logical variable'
    url: https://git-scm.com/docs/git-var#Documentation/git-var.txt-GITEDITOR
    accessed: "2026-12-24"
    license: GPL-2.0
    section: GIT_EDITOR
  - id: mit-course-shell
    publisher: MIT CSAIL
    title: 'The Missing Semester of Your CS Education: Course Overview + The Shell'
    url: https://missing.csail.mit.edu/2020/course-shell/
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: linuxcommand-job-control
    publisher: William Shotts, LinuxCommand.org
    title: 'Learning the shell, Lesson 10: Job Control'
    url: https://linuxcommand.org/lc3_lts0100.php
    accessed: "2026-12-24"
    license: Verbatim copying and distribution permitted
  - id: gnu-nano
    publisher: GNU nano project
    title: The GNU nano text editor
    url: https://www.nano-editor.org/dist/latest/nano.html
    accessed: "2026-12-23"
    license: All rights reserved
  - id: vim-quickref
    publisher: Vim project, on vimhelp.org (maintained by Carlo Teubner)
    title: 'Vim reference manual: quickref.txt'
    url: https://vimhelp.org/quickref.txt.html
    accessed: "2026-12-24"
    license: Open Publication License
  - id: vim-cquit
    publisher: Vim project, on vimhelp.org (maintained by Carlo Teubner)
    title: 'Vim reference manual: quickfix.txt, :cquit'
    url: https://vimhelp.org/quickfix.txt.html#%3Acq
    accessed: "2026-12-24"
    license: Open Publication License
    section: :cq
  - id: posix-test
    publisher: The Open Group / IEEE
    title: 'IEEE Std 1003.1 (POSIX.1-2024): test'
    url: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/test.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: mit-shell-tools
    publisher: MIT CSAIL
    title: 'The Missing Semester of Your CS Education: Shell Tools and Scripting'
    url: https://missing.csail.mit.edu/2020/shell-tools/
    accessed: "2026-12-23"
    license: CC BY-NC-SA 4.0
---

# Quoting, exit codes, and editors

## In plain words

Shell quoting controls which characters the shell expands before running a command, while an **exit code** is the integer a finished command returns to report success (`0`) or failure (non-zero). This lesson covers quoting rules, exit codes, manual pages, job control, and basic terminal editors. [src:gnu-bash]

**Single quotes** (`'$USER'`) preserve every character literally. **Double quotes** (`"$USER"`) keep spaces together as one argument while still expanding `$VAR` variables and `$(...)` command substitutions. Outside quotes, a **backslash** (`\`) makes the next character literal, as in `my\ report.txt`, and at the end of a line it continues the command on the next line. Inside single quotes it is an ordinary character. [src:posix-shell] [src:gnu-bash]

The special variable `$?` holds the exit code of the command or pipeline that finished last. Logical lists act on it: `cmd1 && cmd2` runs `cmd2` only if `cmd1` returns `0`, while `cmd1 || cmd2` runs `cmd2` only if `cmd1` fails. [src:posix-shell] Read built-in documentation with `man grep` (press `q` to quit) or `grep --help` [src:mit-course-shell], interrupt a runaway command with `Ctrl+C`, which ends most programs, suspend with `Ctrl+Z` and resume with `fg` [src:linuxcommand-job-control] [src:gnu-bash], and edit files in `nano` (`Ctrl+O` and Enter to save, `Ctrl+X` to exit) [src:gnu-nano] or `vim` (`i` to insert, `Esc` for normal mode, `:wq` to save and quit, `:q!` to quit a file without saving, `:cq` to exit non-zero and cancel a Git commit prompt). [src:vim-quickref] [src:vim-cquit]

## Picture

```quarry-visual
caption: Exit code 0 triggers &&; any non-zero exit code triggers ||. In `a && b || c`, `c` also runs when `b` fails. [src:posix-shell]
alt: 'A top-down flowchart: Run command 1 flows into an Exit status decision; 0 success branches to Run && command, non-zero branches to Run || fallback, and a non-zero status of the && command leads to Run || fallback as well. [src:posix-shell]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        A[Run command 1] --> B{Exit status?}
        B -->|0 success| C["Run && command"]
        B -->|non-zero| D["Run || fallback"]
        C -->|non-zero| D
    title: Exit status controls && and ||
  alt: 'A top-down flowchart: Run command 1 flows into an Exit status decision; 0 success branches to Run && command, non-zero branches to Run || fallback, and a non-zero status of the && command leads to Run || fallback as well. [src:posix-shell]'
```

![A top-down flowchart: Run command 1 flows into an Exit status decision; 0 success branches to Run && command, non-zero branches to Run || fallback, and a non-zero status of the && command leads to Run || fallback as well.](./assets/diagrams/quoting-exit-codes-help-and-terminal-editors-picture-1.svg)

## Why it works

Without quotes or a backslash, a filename containing a space like `my report.txt` splits into two separate arguments (`my` and `report.txt`), causing commands to fail or touch the wrong files. [src:gnu-bash] Git opens a text editor when you commit staged changes without `-m`. It takes the `GIT_EDITOR` variable first, then the `core.editor` setting, then the `VISUAL` and `EDITOR` variables, and otherwise a built-in default, usually `vi`. [src:pro-git-commit] [src:git-var-docs]

## The rule

Put variables in double quotes (`"$file"`) and literal text in single quotes, and join two steps with `&&` when the second needs the first to succeed. [src:posix-shell] [src:gnu-bash]

## How to do it

1. Wrap variable expansions in double quotes (`ls "$dir"`) and fixed patterns containing `$` or `*` in single quotes (`grep '$PATH' note.txt`). [src:gnu-bash]
2. Inspect the previous exit code immediately with `echo $?`, where `0` means success. [src:gnu-bash]
3. Chain commands that depend on prior success with `&&` (for example `mkdir dist && cp app.js dist/`), and provide a fallback with `||`. [src:posix-shell]
4. Open manuals with `man grep` (`/` searches, `q` quits) and send a stuck command an interrupt with `Ctrl+C`.
5. If Git opens `vim`, press `Esc`, then type `:wq` and Enter to save and exit (or `:cq` and Enter to return an error and cancel the Git operation reliably, even when a message is prefilled) [src:vim-quickref] [src:vim-cquit]; run `git config --global core.editor nano` if you prefer `nano` and `GIT_EDITOR` is not set. [src:pro-git-setup]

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
    ls: cannot access 'missing.txt': No such file or directory
    not found
    0
  text: Single quotes print `$name` verbatim, while double quotes expand it to `Alex`. Because `ls missing.txt` exits non-zero (its message is worded a little differently on macOS), `&& echo "found"` is skipped and `|| echo "not found"` runs; `echo` itself succeeds, so the final `$?` is `0`. [src:posix-shell]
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
  text: The `-f` operator checks whether `missing.txt` names a regular file; because the file is absent, `test` returns non-zero (`1`). [src:posix-test]
- cells:
  - '`test -f missing.txt && echo ok`'
  - '`echo` does not run'
  - "1"
  text: '`&&` short-circuits on non-zero status and preserves exit code `1`. [src:posix-shell]'
```

## The trap

At the prompt, a semicolon (`cmd1 ; cmd2`) runs `cmd2` even when `cmd1` fails. If `cd /nonexistent ; rm -rf *` fails to change directories, the semicolon still executes `rm -rf *` inside your current folder. [src:mit-shell-tools] Always use `&&` (`cd /target && rm -rf build`) when step two depends on step one succeeding. [src:posix-shell]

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
  cite: vim-cquit
```
