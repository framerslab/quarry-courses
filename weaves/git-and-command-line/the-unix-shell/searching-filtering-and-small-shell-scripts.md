---
id: f50a462e-373a-5719-881b-53de7e56e568
slug: searching-filtering-and-small-shell-scripts
title: Search text and write shell scripts
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: git-and-command-line/the-unix-shell/searching-filtering-and-small-shell-scripts
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: mit-shell-tools
    publisher: MIT CSAIL
    title: 'The Missing Semester of Your CS Education: Shell Tools and Scripting'
    url: https://missing.csail.mit.edu/2020/shell-tools/
    accessed: "2026-12-09"
    license: CC BY-NC-SA 4.0
  - id: gnu-toolbox
    publisher: GNU Project
    title: 'GNU Coreutils: Putting the Tools Together'
    url: https://www.gnu.org/software/coreutils/manual/html_node/Putting-the-tools-together.html
    accessed: "2026-12-24"
    license: GFDL-1.3
  - id: linuxcommand-redirection
    publisher: William Shotts, LinuxCommand.org
    title: 'Learning the shell, Lesson 7: I/O Redirection'
    url: https://linuxcommand.org/lc3_lts0070.php
    accessed: "2026-12-24"
    license: Verbatim copying and distribution permitted
  - id: ubuntu-command-line
    publisher: Canonical Ltd. (Ubuntu)
    title: 'Ubuntu OS documentation: The Linux command line for beginners'
    url: https://ubuntu.com/os/docs/latest/tutorial/learn-the-command-line/the-linux-command-line-for-beginners/
    accessed: "2026-12-25"
    license: All rights reserved
  - id: posix-find
    publisher: The Open Group / IEEE
    title: 'IEEE Std 1003.1 (POSIX.1-2024): find'
    url: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/find.html
    accessed: "2026-12-23"
    license: All rights reserved
  - id: gnu-grep
    publisher: GNU Project
    title: GNU Grep Manual
    url: https://www.gnu.org/software/grep/manual/grep.html
    accessed: "2026-12-24"
    license: GFDL-1.3
  - id: posix-uniq
    publisher: The Open Group / IEEE
    title: 'IEEE Std 1003.1 (POSIX.1-2024): uniq'
    url: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/uniq.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: posix-head
    publisher: The Open Group / IEEE
    title: 'IEEE Std 1003.1 (POSIX.1-2024): head'
    url: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/head.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: posix-xargs
    publisher: The Open Group / IEEE
    title: 'IEEE Std 1003.1 (POSIX.1-2024): xargs'
    url: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/xargs.html
    accessed: "2026-12-23"
    license: All rights reserved
  - id: gnu-bash
    publisher: Free Software Foundation
    title: GNU Bash Reference Manual
    url: https://www.gnu.org/software/bash/manual/bash.html#The-Set-Builtin
    accessed: "2026-12-23"
    license: GFDL-1.3
    section: "4.3.1 The Set Builtin; also 3.2.3 Pipelines, 3.5.7 Word Splitting and 3.8 Shell Scripts"
---

# Search text and write shell scripts

## In plain words

Unix text tools are small, single-purpose commands that you combine through pipes: `find` locates files by name or type, `grep` filters matching lines, `sort`, `uniq`, `wc`, `head`, and `tail` order, reduce, or count them, and `xargs` hands them to another command as arguments. [src:gnu-toolbox] [src:linuxcommand-redirection] [src:mit-shell-tools] Saving a command sequence in a file with a **shebang** line turns it into a reusable shell script. [src:mit-shell-tools] [src:gnu-toolbox]

`grep -in "error" app.log` searches case-insensitively (`-i`) with line numbers (`-n`), while `grep -rn "TODO" src/` searches recursively across directories. [src:gnu-grep] `find src -type f -name "*.py"` locates files by attributes rather than content. [src:posix-find] Because `uniq` collapses only adjacent identical lines, piping results into `sort | uniq -c | sort -nr | head -n 5` groups matching lines first, counts duplicates, and shows the top five [src:posix-uniq] [src:gnu-toolbox] [src:posix-head], while `wc -l` counts lines by the newline that ends each one [src:ubuntu-command-line] and `xargs` turns `stdin` into command arguments, by default splitting on whitespace and treating quotes and backslashes specially. [src:posix-xargs]

A small script begins with `#!/usr/bin/env bash` and `set -euo pipefail` (`-e` exits on an unhandled failing command, while commands tested by `||`, `&&`, or `if` are handled and do not trigger an exit; `-u` treats unset variables as errors; and `-o pipefail` propagates a failing pipeline stage) so errors, unset variables, and failing pipeline stages stop execution rather than silently continuing. [src:mit-shell-tools] [src:gnu-bash] Positional arguments arrive in `$1`, `$2`, and `$@`, and `chmod u+x` lets you run the script directly as `./summarize.sh app.log`. [src:mit-shell-tools] [src:gnu-bash]

## Picture

```quarry-visual
caption: grep reads the log file, each subsequent stage receives the previous stage's stdout, and head keeps the top ranked lines. [src:linuxcommand-redirection] [src:gnu-toolbox]
alt: 'A top-down pipeline flowchart: grep ERROR log feeds into sort lines, then uniq -c count, then sort -nr rank, then head top.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        A[grep ERROR log] --> B[sort lines]
        B --> C[uniq -c count]
        C --> D[sort -nr rank]
        D --> E[head top]
    title: Chaining filters in a pipeline
  alt: 'A top-down pipeline flowchart: grep ERROR log feeds into sort lines, then uniq -c count, then sort -nr rank, then head top.'
```

![A top-down pipeline flowchart: grep ERROR log feeds into sort lines, then uniq -c count, then sort -nr rank, then head top.](./assets/diagrams/searching-filtering-and-small-shell-scripts-picture-1.svg)

## Why it works

By default a shell reports only the exit status of the rightmost stage of a pipe, so a failure further left goes unnoticed. With `set -euo pipefail`, an unhandled failure of any stage stops the script. [src:gnu-bash]

## The rule

Build filter pipelines one stage at a time (`find` for files, `grep` for text, `sort | uniq -c` for frequency counts), and wrap repeatable scripts with `#!/usr/bin/env bash`, `set -euo pipefail`, and quoted `"$1"` arguments. [src:gnu-toolbox] [src:mit-shell-tools] [src:gnu-bash]

## How to do it

1. Locate files with `find . -type f -name "*.log"` and search inside files with `grep -rn "ERROR" src/`. [src:posix-find] [src:gnu-grep]
2. To count every copy of a line, sort the lines first: `sort tags.txt | uniq -c | sort -nr | head -n 5`. [src:posix-uniq] [src:gnu-toolbox]
3. Pass filenames from `find` to another tool using null delimiters so a name containing spaces stays one argument: `find src -type f -name "*.txt" -print0 | xargs -0 wc -l`. [src:posix-find] [src:posix-xargs]
4. Create `report.sh` with three lines: `#!/usr/bin/env bash`, then `set -euo pipefail`, then a pipeline that reads the file named by the first argument, `sort "$1" | uniq -c | sort -nr`. Keep `$1` in double quotes. [src:mit-shell-tools] [src:gnu-bash]
5. Run `chmod u+x report.sh` and execute it with `./report.sh app.log`, where `app.log` is a file you have.

## Worked example

```quarry-example
- id: git-and-command-line/the-unix-shell/searching-filtering-and-small-shell-scripts/count-top-errors
  title: Summarize log errors with a small script
  code: |-
    cat <<'EOF' > top-errors.sh
    #!/usr/bin/env bash
    set -euo pipefail

    logfile="$1"
    { grep "ERROR" "$logfile" || [ "$?" -eq 1 ]; } | sort | uniq -c | sort -nr | head -n 2
    EOF
    chmod u+x top-errors.sh
    printf 'INFO ok\nERROR timeout\nERROR disk-full\nERROR timeout\nERROR timeout\n' > sample-errors.log
    ./top-errors.sh sample-errors.log
  stdin: ""
  output: |2
          3 ERROR timeout
          1 ERROR disk-full
  text: Try this in an empty folder, because it replaces files of the same names. Writing the 5-line file `sample-errors.log` and running `./top-errors.sh sample-errors.log` binds `$1` to `sample-errors.log`, filters lines containing `ERROR`, sorts them so matching messages are adjacent, counts duplicates with `uniq -c`, sorts numerically descending (`-nr`), and keeps the top two lines. [src:mit-shell-tools] [src:linuxcommand-redirection] [src:gnu-toolbox] Checking `[ "$?" -eq 1 ]` treats `grep`'s no-match status (`1`) as a valid empty summary under `set -o pipefail` while an unreadable log (`grep` status `2`) still makes the script fail, with status `1` from the test. With thousands of different messages, `head` can close the pipe before `sort` finishes, and `pipefail` then reports a failure although the two lines are right. [src:gnu-grep] [src:gnu-bash]
```

## Trace

```quarry-trace
caption: Trace five log lines through grep, sort, uniq -c, and head -n 2
columns:
- Stage
- Lines passing out
rows:
- cells:
  - Input file
  - '`INFO ok`, `ERROR timeout`, `ERROR disk-full`, `ERROR timeout`, `ERROR timeout`'
  text: Five lines total, with four errors and one info line.
- cells:
  - '`grep "ERROR"`'
  - '`ERROR timeout`, `ERROR disk-full`, `ERROR timeout`, `ERROR timeout`'
  text: '`INFO ok` is dropped, leaving `ERROR timeout` first, then `ERROR disk-full`, then two adjacent `ERROR timeout` lines.'
- cells:
  - '`sort`'
  - '`ERROR disk-full`, `ERROR timeout`, `ERROR timeout`, `ERROR timeout`'
  text: Sorting groups all `ERROR timeout` lines together.
- cells:
  - '`uniq -c | sort -nr | head -n 2`'
  - '`3 ERROR timeout`, `1 ERROR disk-full`'
  text: '`uniq -c` counts each adjacent run, and `sort -nr` puts the highest count first. [src:posix-uniq] [src:gnu-toolbox]'
```

## The trap

Running `uniq` without `sort` misses non-adjacent duplicates, and piping `find ... | xargs rm` breaks if a filename contains a space or a quote, because default `xargs` splits on whitespace and interprets quotes. [src:posix-uniq] [src:posix-xargs] To count every copy of a line, put `sort` before `uniq`, and pair `find ... -print0` with `xargs -0` (or use `find ... -exec wc -l {} +`, which needs no `xargs`) whenever filenames might contain spaces. [src:posix-uniq] [src:posix-find]

## Quick checks

```quarry-quick
- id: git-and-command-line/the-unix-shell/searching-filtering-and-small-shell-scripts/sort-before-uniq
  q: 'A file contains three lines in order: `red`, `blue`, `red`. What does `uniq -c` output if you skip `sort` first?'
  a: '`1 red`, `1 blue`, `1 red` (three separate lines instead of `2 red`).'
  why: '`uniq` collapses only adjacent identical lines, so `sort` must group matching lines first.'
  cite: posix-uniq
- id: git-and-command-line/the-unix-shell/searching-filtering-and-small-shell-scripts/set-pipefail-purpose
  q: What does adding `set -o pipefail` change in a bash script containing `cmd1 | cmd2`?
  a: The pipeline returns a non-zero exit code if any stage fails, not only the rightmost command.
  why: Without `pipefail`, a failing `cmd1` is masked whenever `cmd2` exits with status `0`.
  cite: gnu-bash
```
