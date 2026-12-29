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
  - id: posix-utilities
    publisher: The Open Group / IEEE
    title: IEEE Std 1003.1 (POSIX.1-2024) Shell & Utilities
    url: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/contents.html
    accessed: "2026-12-09"
    license: All rights reserved
  - id: tlcl-navigation
    publisher: William Shotts / LinuxCommand.org
    title: 'The Linux Command Line: Navigation and Manipulating Files'
    url: https://linuxcommand.org/tlcl.php
    accessed: "2026-12-09"
    license: CC BY-NC-ND 3.0
---

# Navigate paths and manage files

## In plain words

A **shell** is a text program that reads typed commands and asks the operating system to run them on your files and directories. Every file lives in one tree rooted at `/`, and your **working directory** is the folder the shell looks in whenever you give a relative path rather than starting from `/`. [src:posix-utilities]

An **absolute path** starts with `/` and points to the same location from anywhere, such as `/home/alex/project/notes.txt`. A **relative path** starts from your working directory, using `.` for the current folder, `..` for the parent folder, and `~` as shorthand for your home directory. [src:tlcl-navigation]

Seven commands handle daily file work: `pwd` prints your working directory, `ls` lists entries (`-a` shows hidden dot-files and `-l` shows details), `cd` changes folders, `mkdir -p` builds nested folders, `cp` and `mv` copy or move and rename items, and `rm` removes files permanently. **Globbing** expands wildcards such as `*` (any characters) and `?` (one character) into matching filenames before the command runs. [src:posix-utilities]

## Picture

```quarry-visual
caption: Absolute paths begin with /; relative paths resolve from the current working directory (from /home/alex, project resolves to /home/alex/project; from /home/alex/project, use . for the current directory). [src:tlcl-navigation]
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

Every program you launch from a terminal inherits your shell's working directory, so a relative path like `data/seeds.txt` resolves to a different file if you change folders first. [src:posix-utilities] Because the shell expands globs like `*.log` before invoking a command, you can inspect what a pattern matches with `echo *.log` before passing it to `cp`, `mv`, or `rm`. [src:tlcl-navigation]

## The rule

Start a path with `/` for an absolute address from the root, or omit `/` to resolve from the current working directory; check `pwd` before running destructive commands like `rm`. [src:posix-utilities]

## How to do it

1. Run `pwd` to confirm your current working directory and `ls -la` to list regular and hidden files. [src:posix-utilities]
2. Move with `cd target` for a subfolder, `cd ..` for the parent, or `cd ~` for your home directory.
3. Create directories with `mkdir -p project/src` and empty files with `touch project/README.md`.
4. Copy files with `cp a.txt b.txt` (add `-r` for folders) and move or rename with `mv old.txt new.txt`.
5. Preview wildcards with `echo *.txt` before removing files with `rm` or directories with `rm -r`. [src:tlcl-navigation]

## Worked example

```quarry-example
- id: git-and-command-line/the-unix-shell/navigating-paths-and-managing-files/create-and-organize
  title: Build a project tree and move files with a glob
  code: |-
    mkdir -p /home/alex/project/docs /home/alex/project/src
    cd /home/alex/project
    touch notes.txt plan.txt src/main.sh
    mv *.txt docs/
    pwd
    ls docs
  stdin: ""
  output: |
    /home/alex/project
    notes.txt
    plan.txt
  text: '`mkdir -p` creates both parent and child directories without failing if a parent exists. The glob `*.txt` expands to `notes.txt plan.txt`, and `mv` moves both into `docs/`. [src:posix-utilities]'
```

## Trace

```quarry-trace
caption: Trace working directory and folder contents across four shell commands [src:posix-utilities]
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
  text: The `-p` option creates intermediate directories automatically. [src:posix-utilities]
- cells:
  - '`cd app/logs`'
  - /home/alex/app/logs
  - Enters nested folder
  text: The relative path `app/logs` is resolved from `/home/alex`.
- cells:
  - '`cd ..`'
  - /home/alex/app
  - Moves up one level
  text: The special entry `..` always points to the parent directory. [src:tlcl-navigation]
```

## The trap

`rm` does not move files to a graphical Trash folder: removed files are unlinked immediately, and `rm -rf` deletes an entire directory tree without prompting. Adding a stray space in `rm -rf build /` turns one path into two arguments and targets `/`. Always check `pwd` and test globs with `echo` or `ls` first, or pass `-i` to prompt before each deletion. [src:tlcl-navigation]

## Quick checks

```quarry-quick
- id: git-and-command-line/the-unix-shell/navigating-paths-and-managing-files/relative-parent-path
  q: Your working directory is `/home/alex/project/src`. Which absolute path does `../docs/guide.md` refer to?
  a: '`/home/alex/project/docs/guide.md`.'
  why: '`..` moves up from `src` to `/home/alex/project`, and `docs/guide.md` descends from there.'
  cite: tlcl-navigation
- id: git-and-command-line/the-unix-shell/navigating-paths-and-managing-files/hidden-files-flag
  q: Which option makes `ls` display hidden files such as `.gitignore` whose names begin with a dot?
  a: '`ls -a` (all entries).'
  why: By default `ls` skips names starting with `.`; `-a` includes every directory entry including dot-files.
  cite: posix-utilities
```
