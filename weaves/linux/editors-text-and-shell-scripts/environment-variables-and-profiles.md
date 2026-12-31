---
id: "78f22005-2e47-5d01-b536-539bda05c3d7"
slug: environment-variables-and-profiles
title: Environment, PATH, and shell startup
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/editors-text-and-shell-scripts/environment-variables-and-profiles
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: gnu-bash-startup
    publisher: GNU Project
    title: 'GNU Bash Reference Manual: Bash Startup Files and Environment'
    url: https://www.gnu.org/software/bash/manual/bash.html
    accessed: "2026-12-09"
    license: GFDL 1.3
  - id: posix-env
    publisher: The Open Group / IEEE
    title: IEEE Std 1003.1 (POSIX.1-2024) Environment Variables and env
    url: https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap08.html
    accessed: "2026-12-09"
    license: All rights reserved
  - id: archwiki-bash
    publisher: ArchWiki
    title: Bash
    url: https://wiki.archlinux.org/title/Bash
    accessed: "2026-12-24"
    license: GFDL 1.3 or later
    section: Configuration files
  - id: archwiki-prompt
    publisher: ArchWiki
    title: Bash/Prompt customization
    url: https://wiki.archlinux.org/title/Bash/Prompt_customization
    accessed: "2026-12-24"
    license: GFDL 1.3 or later
    section: Prompts
  - id: linuxcommand-startup
    publisher: William Shotts, LinuxCommand.org
    title: 'Writing shell scripts, Lesson 2: Editing the scripts you already have'
    url: https://linuxcommand.org/lc3_wss0020.php
    accessed: "2026-12-24"
    license: Verbatim copying and distribution permitted
  - id: coreutils-env
    publisher: GNU Project
    title: 'GNU Coreutils: env, run a command in a modified environment'
    url: https://www.gnu.org/software/coreutils/manual/html_node/env-invocation.html
    accessed: "2026-12-24"
    license: GFDL 1.3
  - id: coreutils-printenv
    publisher: GNU Project
    title: 'GNU Coreutils: printenv, print all or some environment variables'
    url: https://www.gnu.org/software/coreutils/manual/html_node/printenv-invocation.html
    accessed: "2026-12-24"
    license: GFDL 1.3
  - id: crontab-format
    publisher: Linux man-pages online, man7.org
    title: 'crontab(5): files used to schedule the execution of programs'
    url: https://man7.org/linux/man-pages/man5/crontab.5.html
    accessed: "2026-12-23"
    license: All rights reserved
  - id: systemd-exec
    publisher: systemd project, freedesktop.org
    title: 'systemd.exec(5): execution environment configuration'
    url: https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html#Environment%20Variables%20in%20Spawned%20Processes
    accessed: "2026-12-24"
    license: All rights reserved
    section: Environment Variables in Spawned Processes
---

# Environment, PATH, and shell startup

## In plain words

Every Bash session keeps two scopes of named settings: **shell variables**, which stay with the shell, and exported **environment variables** (`export NAME=value`), which the programs it starts normally inherit. Which dotfiles load those variables, `PATH` entries, and aliases depends on whether Bash starts as a **login shell** or an **interactive non-login shell**. [src:gnu-bash-startup]

Writing `APP_ENV=prod` sets a shell-only variable when that name was never exported (an exported name stays exported); running `export APP_ENV=prod` places it into the process environment shown by `env` (remove it with `unset APP_ENV`). [src:gnu-bash-startup] [src:coreutils-env] The colon-separated `PATH` variable determines which directories the shell searches in order for bare command names, while `alias ll='ls -la'` creates interactive shorthand and **shell functions** accept arguments for multi-step shortcuts. [src:posix-env] [src:gnu-bash-startup]

When you log in over SSH or a console, Bash starts as a **login shell**: it reads `/etc/profile` if readable and then the **first readable** file among `~/.bash_profile`, `~/.bash_login`, or `~/.profile` (whether `~/.bashrc` also runs depends on whether that selected profile sources it). [src:archwiki-bash] [src:gnu-bash-startup] When Bash is invoked interactively without being a login shell (for example, opening a typical desktop terminal tab or running bare `bash` at a prompt), it starts as an **interactive non-login shell** and reads `/etc/bash.bashrc` (when configured by the distribution) and `~/.bashrc`; by contrast, non-interactive invocations such as `bash -c '...'` or scripts skip those interactive dotfiles by default, although Bash may read `~/.bashrc` for a command sent through SSH (`ssh host command`). [src:linuxcommand-startup] [src:archwiki-bash] [src:gnu-bash-startup] After editing a dotfile, apply that edited file in the active shell with `source <file>` (for example, `source ~/.bashrc` or `. ~/.bashrc` after editing `~/.bashrc`, or `source ~/.profile` after editing `~/.profile`). [src:gnu-bash-startup]

## Picture

```quarry-visual
caption: During ordinary interactive Bash login startup, Bash reads `/etc/profile` if readable, then the first readable user profile in the listed order (which may source `~/.bashrc`); interactive non-login tabs read `~/.bashrc`. [src:gnu-bash-startup]
alt: 'A top-down flowchart: Login shell flows through /etc/profile (if readable) to the first readable file among ~/.bash_profile, ~/.bash_login, or ~/.profile, which optionally sources ~/.bashrc if configured; Interactive non-login tab flows into ~/.bashrc. [src:gnu-bash-startup]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        L[Login shell: SSH] --> EP["/etc/profile (if readable)"]
        EP --> UP[First readable: ~/.bash_profile, ~/.bash_login, or ~/.profile]
        UP -.->|if configured| BR[~/.bashrc]
        I[Interactive non-login tab] --> BR
    title: Bash startup file order
  alt: 'Flowchart comparing Bash startup paths: SSH login shell reads /etc/profile (if readable), then first readable of ~/.bash_profile, ~/.bash_login, or ~/.profile (optionally sourcing ~/.bashrc); interactive non-login tab reads ~/.bashrc directly. [src:gnu-bash-startup] [src:archwiki-bash]'
```

![Flowchart comparing Bash startup paths: SSH login shell reads /etc/profile (if readable), then first readable of ~/.bash_profile, ~/.bash_login, or ~/.profile (optionally sourcing ~/.bashrc); interactive non-login tab reads ~/.bashrc directly.](./assets/diagrams/environment-variables-and-profiles-picture-1.svg)

## Why it works

Knowing which startup files login versus non-login shells read explains why an `export PATH=...` added to `~/.bash_profile` runs at an SSH login, while a new desktop terminal tab does not read that file and has the change only if it inherited it from the session that started it, or why a `systemd` service does not inherit variables from `~/.bashrc`. [src:archwiki-bash] [src:linuxcommand-startup] [src:systemd-exec] When a custom binary or alias shares a name with a system command, `type -a cmd` lists every place that defines the name, and plain `type cmd` tells which one the shell would run. [src:gnu-bash-startup]

## The rule

Put one-time login environment exports (`PATH`, `EDITOR`) in the first readable file Bash selects from `~/.bash_profile`, `~/.bash_login`, and `~/.profile` (or in a file that selected profile sources) [src:gnu-bash-startup] [src:archwiki-bash], put interactive prompt settings, aliases, and functions in `~/.bashrc` [src:archwiki-bash] [src:archwiki-prompt] [src:linuxcommand-startup], and do not assume non-interactive `cron` or `systemd` jobs read either file. [src:gnu-bash-startup] [src:crontab-format] [src:systemd-exec]

## How to do it

1. Inspect exported environment variables with `env` or print one variable with `printenv PATH`. [src:coreutils-env] [src:coreutils-printenv]
2. Pass a variable to one command without changing your shell environment by prefixing it: `LC_ALL=C sort data.txt`. [src:gnu-bash-startup]
3. Check whether a command name resolves to an alias, shell function, builtin, or disk executable with `type -a ls`. [src:gnu-bash-startup]
4. Prepend a personal tools directory to `PATH` in your login profile with `export PATH="$HOME/.local/bin:$PATH"`, noting that executables placed in `$HOME/.local/bin` take precedence over system binaries of the same name. [src:posix-env] [src:archwiki-bash]
5. Apply edits to `~/.bashrc` in your active terminal without logging out by running `source ~/.bashrc` (not `bash ~/.bashrc`, which runs in a child shell that exits when finished). [src:gnu-bash-startup]

## Worked example

```quarry-example
- id: linux/editors-text-and-shell-scripts/environment-variables-and-profiles/export-vs-shell-var
  title: Contrast a local shell variable with an exported environment variable
  code: |-
    LOCAL_ONLY=hidden
    export SHARED_VAL=visible
    bash -c 'echo "local=[$LOCAL_ONLY] shared=[$SHARED_VAL]"'
    shopt -s expand_aliases
    alias ll='ls -la'
    type cd ll
  stdin: ""
  output: |
    local=[] shared=[visible]
    cd is a shell builtin
    ll is aliased to `ls -la'
  text: With ordinary Bash defaults and initially unset variables, the child `bash -c` process inherits `SHARED_VAL` because it was exported, whereas `LOCAL_ONLY` stays empty inside the child. Enabling `shopt -s expand_aliases` (on by default in interactive shells, off by default in non-interactive scripts) lets `type cd ll` distinguish the shell builtin `cd` from the alias `ll` (add `-a` to `type` to list every place that defines a name, including disk executables in `PATH`). [src:gnu-bash-startup]
```

## Trace

```quarry-trace
caption: Compare how Bash loads startup files across three invocation modes, contrasted with a `systemd` service environment
columns:
- Context
- Example launch
- Files read or config source
rows:
- cells:
  - Interactive login
  - '`ssh user@host` or `bash -l`'
  - Bash reads `/etc/profile` if readable, then the first readable file among `~/.bash_profile`, `~/.bash_login`, and `~/.profile` [src:gnu-bash-startup]
  text: A readable `~/.bash_profile` takes precedence in Bash's startup search and can explicitly source `~/.profile`. [src:gnu-bash-startup]
- cells:
  - Interactive non-login
  - New terminal tab or `bash`
  - '`/etc/bash.bashrc` (distro-specific) and `~/.bashrc` [src:archwiki-bash] [src:gnu-bash-startup]'
  text: Used for interactive prompts (`PS1`), aliases, completions, and interactive functions. [src:archwiki-prompt] [src:archwiki-bash] [src:linuxcommand-startup]
- cells:
  - Non-interactive script
  - '`./deploy.sh` or `cron`'
  - Skips `~/.profile` and `~/.bashrc` by default (can source `$BASH_ENV` if set; login invocations follow login startup rules) [src:gnu-bash-startup]
  text: Set the `PATH` entries and variables a job needs inside its script, or as plain `NAME=value` lines (without `export`) in the `crontab` file, instead of assuming interactive dotfiles ran. [src:gnu-bash-startup] [src:crontab-format]
- cells:
  - Systemd service
  - '`systemctl start app`'
  - Does not read Bash dotfiles; set via `Environment=` / `EnvironmentFile=` in the unit [src:systemd-exec]
  text: Services launched by PID 1 receive a clean unit environment rather than an interactive user shell environment. [src:systemd-exec]
```

## The trap

Creating a readable `~/.bash_profile` on Ubuntu or Debian stops Bash from reading `~/.profile` at login, skipping any `PATH` additions defined only in `~/.profile` unless `~/.bash_profile` sources it. [src:gnu-bash-startup] [src:linuxcommand-startup]

## Quick checks

```quarry-quick
- id: linux/editors-text-and-shell-scripts/environment-variables-and-profiles/export-needed-for-children
  q: In a shell where `API_URL` was never set, you run `API_URL=https://internal.test` and then run `./client.py`, yet `./client.py` cannot see `API_URL`. Why?
  a: Without `export`, `API_URL` is a local shell variable and is not placed in the environment inherited by child processes.
  why: Use `export API_URL=...` (or prefix the single invocation `API_URL=... ./client.py`) to expose it to children.
  cite: posix-env
- id: linux/editors-text-and-shell-scripts/environment-variables-and-profiles/source-vs-subshell
  q: You edit `~/.profile` to add `export RELEASE=2.4` and run `bash ~/.profile` in your active login terminal, then run `printenv RELEASE` and get no output. Why did `RELEASE` fail to appear in your terminal, and which command applies the file to the active shell?
  a: Running `bash ~/.profile` launched a child shell that exported `RELEASE` only inside the child before exiting, leaving the parent shell unchanged. Run `source ~/.profile` (or `. ~/.profile`) so the current shell executes the commands directly.
  why: A child process inherits a copy of its parent's environment and cannot modify variables or aliases in the parent shell process.
  cite: gnu-bash-startup
- id: linux/editors-text-and-shell-scripts/environment-variables-and-profiles/bash-profile-shadows-profile
  q: A server account has readable `~/.bash_profile`, `~/.bash_login`, and `~/.profile` files that do not source each other. You add `export EDITOR=vim` to `~/.bash_login` and reconnect over SSH, yet `printenv EDITOR` is empty. Which file did Bash read instead, and how do you make the export take effect?
  a: Bash read `~/.bash_profile` (the first readable file in its login search order) and stopped before reading `~/.bash_login` or `~/.profile`. Move `export EDITOR=vim` into `~/.bash_profile` (or a file it explicitly sources) and start a new login shell or run `source ~/.bash_profile`.
  why: Before editing a login dotfile on an unfamiliar server, check `ls -la ~` for `~/.bash_profile`, `~/.bash_login`, and `~/.profile` to see which one exists first, then confirm the export with `printenv EDITOR` after sourcing it.
  cite: gnu-bash-startup
```
