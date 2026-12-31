---
id: f0643403-46c6-5330-bb90-85d2efc451cd
slug: overview
title: The Unix shell
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: git-and-command-line/the-unix-shell
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - navigating-paths-and-managing-files
  - permissions-environment-and-path
  - quoting-exit-codes-help-and-terminal-editors
  - streams-redirection-and-pipes
  - searching-filtering-and-small-shell-scripts
---

# The Unix shell

## The story

Move through directories, set file permissions, control quoting and exit codes, connect commands with pipes and redirection, and turn repeated filter pipelines into small shell scripts.

## Vocabulary

```quarry-vocab
- id: working-directory
  term: working directory
  plain: The folder the shell currently operates in; every relative path starts from this directory.
- id: path-variable
  term: PATH
  plain: A colon-separated environment variable listing the directories the shell searches when you run a command by name.
- id: exit-code
  term: exit code
  plain: 'The integer status returned when a command ends: zero signals success, and any nonzero value signals failure.'
- id: standard-streams
  term: standard streams
  plain: 'The three data channels a Unix program normally starts with: standard input (stdin), standard output (stdout), and standard error (stderr).'
- id: pipe
  term: pipe
  plain: The vertical bar operator | that feeds the standard output of one command directly into the standard input of the next.
- id: shebang
  term: shebang
  plain: 'The opening #! line of a script, such as #!/usr/bin/env bash, telling the operating system which interpreter runs the file.'
```
