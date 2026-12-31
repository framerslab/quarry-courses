---
id: e86476e1-ba11-54e2-a56f-388466ee9e20
slug: navigating-paths-and-managing-files
title: Navigate paths and manage files
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: git-and-command-line/the-unix-shell/navigating-paths-and-managing-files
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: ubuntu-command-line
    publisher: Canonical Ltd. (Ubuntu)
    title: 'Ubuntu OS documentation: The Linux command line for beginners'
    url: https://ubuntu.com/os/docs/latest/tutorial/learn-the-command-line/the-linux-command-line-for-beginners/
    accessed: "2026-12-25"
    license: All rights reserved
  - id: linuxcommand-shell
    publisher: William Shotts, LinuxCommand.org
    title: 'Learning the shell, Lesson 1: What is the shell?'
    url: https://linuxcommand.org/lc3_lts0010.php
    accessed: "2026-12-24"
    license: Verbatim copying and distribution permitted
  - id: linuxcommand-files
    publisher: William Shotts, LinuxCommand.org
    title: 'Learning the shell, Lesson 5: Manipulating Files'
    url: https://linuxcommand.org/lc3_lts0050.php
    accessed: "2026-12-24"
    license: Verbatim copying and distribution permitted
  - id: linuxcommand-expansion
    publisher: William Shotts, LinuxCommand.org
    title: 'Learning the shell, Lesson 8: Expansion'
    url: https://linuxcommand.org/lc3_lts0080.php
    accessed: "2026-12-24"
    license: Verbatim copying and distribution permitted
  - id: mit-course-shell
    publisher: MIT CSAIL
    title: 'The Missing Semester of Your CS Education: Course Overview + The Shell'
    url: https://missing.csail.mit.edu/2020/course-shell/
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: glob-manual
    publisher: Linux man-pages project
    title: 'glob(7): globbing pathnames'
    url: https://man7.org/linux/man-pages/man7/glob.7.html
    accessed: "2026-12-24"
    license: GPL-2.0-or-later
  - id: gnu-bash
    publisher: Free Software Foundation
    title: GNU Bash Reference Manual
    url: https://www.gnu.org/software/bash/manual/bash.html#Command-Execution-Environment
    accessed: "2026-12-23"
    license: GFDL-1.3
    section: "3.7.3 Command Execution Environment"
  - id: posix-mkdir
    publisher: The Open Group / IEEE
    title: 'IEEE Std 1003.1 (POSIX.1-2024): mkdir'
    url: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/mkdir.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: posix-rm
    publisher: The Open Group / IEEE
    title: 'IEEE Std 1003.1 (POSIX.1-2024): rm'
    url: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/rm.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: posix-tilde
    publisher: The Open Group / IEEE
    title: 'IEEE Std 1003.1 (POSIX.1-2024): Shell Command Language'
    url: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html
    accessed: "2026-12-28"
    license: All rights reserved
    section: "2.6.1 Tilde Expansion"
---

# Navigate paths and manage files

## In plain words

A **shell** is a text program that reads typed commands and asks the operating system to run them on your files and directories. [src:linuxcommand-shell] [src:ubuntu-command-line] Every file lives in one tree rooted at `/`, and your **working directory** is the folder the shell looks in whenever you give a relative path rather than starting from `/`. [src:ubuntu-command-line]

An **absolute path** starts with `/` and points to the same location from anywhere, such as `/home/alex/project/notes.txt`. A **relative path** starts from your working directory, using `.` for the current folder and `..` for the parent folder. [src:ubuntu-command-line] At the start of a path such as `~/project`, the shell replaces an unquoted `~` with the absolute path of your home directory, so the path means the same place from anywhere. [src:posix-tilde]

Seven commands handle daily file work: `pwd` prints your working directory, `ls` lists entries (`-a` shows hidden dot-files and `-l` shows details), `cd` changes folders, `mkdir -p` builds nested folders, `cp` and `mv` copy or move and rename items, and `rm` removes files permanently. [src:ubuntu-command-line] [src:mit-course-shell] **Globbing** expands wildcards such as `*` (any characters in a name) and `?` (one character) into matching filenames before the command runs. Neither wildcard matches the dot that starts a hidden name, so type it, as in `.git*`. [src:glob-manual] [src:linuxcommand-expansion]

## Picture

```quarry-visual
caption: Absolute paths begin with /; relative paths resolve from the current working directory (from /home/alex, project resolves to /home/alex/project; from /home/alex/project, use . for the current directory). [src:ubuntu-command-line]
alt: A top-down directory tree starting at the root directory /, leading to home/alex, then project, which contains notes.txt and README.md.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        R["/ root"] --> H[home/alex]
        H --> P[project]
        P --> N[notes.txt]
        P --> M[README.md]
    title: Unix directory tree
  alt: A top-down directory tree starting at the root directory /, leading to home/alex, then project, which contains notes.txt and README.md.
```

![A top-down directory tree starting at the root directory /, leading to home/alex, then project, which contains notes.txt and README.md.](./assets/diagrams/navigating-paths-and-managing-files-picture-1.svg)

## Why it works

Every program you launch from a terminal inherits your shell's working directory, so a relative path like `data/seeds.txt` resolves to a different file if you change folders first. [src:gnu-bash] [src:ubuntu-command-line] Because the shell expands globs like `*.log` before invoking a command, you can inspect what a pattern matches with `ls -d *.log` before passing it to `cp`, `mv`, or `rm`. [src:linuxcommand-expansion] [src:linuxcommand-files]

## The rule

Start a path with `/` for an absolute address from the root, or with a folder name, `.`, or `..` to resolve from the working directory. Check `pwd` before running `rm`. [src:ubuntu-command-line]

## How to do it

1. Run `pwd` to confirm your current working directory and `ls -la` to list regular and hidden files. [src:ubuntu-command-line]
2. Move with `cd target` for a subfolder, `cd ..` for the parent, or `cd ~` for your home directory.
3. Create directories with `mkdir -p project/src` and a new empty file with `touch project/README.md`. If the file is already there, `touch` leaves its contents alone.
4. Copy files with `cp a.txt b.txt` (add `-r` for folders) and move or rename with `mv old.txt new.txt`. If a file of the new name exists, both normally replace it without asking; with `-i` they always ask first. [src:linuxcommand-files]
5. Preview wildcards with `ls -d *.txt` (`-d` names a matching folder instead of listing what is in it) before removing files with `rm` or directories with `rm -r`. [src:linuxcommand-expansion] [src:linuxcommand-files]

## Worked example

```quarry-example
- id: git-and-command-line/the-unix-shell/navigating-paths-and-managing-files/create-and-organize
  title: Build a project tree and move files with a glob
  code: |-
    mkdir ~/practice-project &&
    cd ~/practice-project &&
    mkdir -p docs src/lib &&
    touch notes.txt plan.txt src/main.sh &&
    mv *.txt docs/ &&
    pwd &&
    ls -1 docs
  stdin: ""
  output: |
    /home/alex/practice-project
    notes.txt
    plan.txt
  text: The first `mkdir` fails if `practice-project` is already there. Each `&&` lets the next command run only if the one before it worked, so none of your own files is moved. The shell expands `~` to the home directory, `/home/alex` here. [src:posix-tilde] `mkdir -p src/lib` creates both `src` and `lib` inside it. [src:posix-mkdir] The glob `*.txt` expands to `notes.txt plan.txt`, and `mv` moves both into `docs/`, which `ls -1` lists one name a line. [src:linuxcommand-expansion] [src:ubuntu-command-line]
```

## Trace

```quarry-trace
caption: Trace working directory and folder contents across four shell commands
columns:
- Command
- Working directory
- Result
rows:
- cells:
  - '`cd /home/alex`'
  - /home/alex
  - Starts in home directory
  text: An absolute path sets the working directory regardless of where you began.
- cells:
  - '`mkdir -p app/logs`'
  - /home/alex
  - Creates app and app/logs
  text: The `-p` option creates intermediate directories automatically. [src:posix-mkdir]
- cells:
  - '`cd app/logs`'
  - /home/alex/app/logs
  - Enters nested folder
  text: The relative path `app/logs` is resolved from `/home/alex`.
- cells:
  - '`cd ..`'
  - /home/alex/app
  - Moves up one level
  text: The special entry `..` points to the parent directory. [src:ubuntu-command-line]
```

## The trap

`rm` does not move files to a graphical Trash folder: removed files are unlinked immediately, and `rm -rf` deletes an entire directory tree without prompting. [src:ubuntu-command-line] [src:posix-rm] A stray space is enough to lose files: `rm *.log` removes only the log files, but `rm * .log` names everything that is not hidden. [src:linuxcommand-files] [src:glob-manual] Always check `pwd` and test globs with `ls -d` first, or pass `-i` to prompt before each deletion. [src:ubuntu-command-line] [src:linuxcommand-files]

## Quick checks

```quarry-quick
- id: git-and-command-line/the-unix-shell/navigating-paths-and-managing-files/relative-parent-path
  q: Your working directory is `/home/alex/project/src`. Which absolute path does `../docs/guide.md` refer to?
  a: '`/home/alex/project/docs/guide.md`.'
  why: '`..` moves up from `src` to `/home/alex/project`, and `docs/guide.md` descends from there.'
  cite: ubuntu-command-line
- id: git-and-command-line/the-unix-shell/navigating-paths-and-managing-files/hidden-files-flag
  q: Which option makes `ls` list every entry, with hidden files such as `.gitignore` and the entries `.` and `..` included?
  a: '`ls -a` (all entries).'
  why: By default `ls` skips names starting with `.`; `-a` includes every directory entry including dot-files.
  cite: ubuntu-command-line
```
