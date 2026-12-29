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
  - id: posix-utilities
    publisher: The Open Group / IEEE
    title: IEEE Std 1003.1 (POSIX.1-2024) Shell & Utilities
    url: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/contents.html
    accessed: "2026-12-09"
    license: All rights reserved
  - id: mit-shell-tools
    publisher: MIT CSAIL
    title: 'The Missing Semester of Your CS Education: Shell Tools and Scripting'
    url: https://missing.csail.mit.edu/2020/shell-tools/
    accessed: "2026-12-09"
    license: CC BY-NC-SA 4.0
---

# Search text and write shell scripts

## In plain words

Unix text tools are small, single-purpose commands that you combine through pipes: `find` locates files by name or type, `grep` filters matching lines, and `sort`, `uniq`, `wc`, `head`, `tail`, and `xargs` summarize results. Saving a command sequence in a file with a **shebang** line turns it into a reusable shell script. [src:posix-utilities] [src:mit-shell-tools]

`grep -in "error" app.log` searches case-insensitively (`-i`) with line numbers (`-n`), while `grep -rn "TODO" src/` searches recursively across directories. `find src -type f -name "*.py"` locates files by attributes rather than content. Because `uniq` collapses only adjacent identical lines, piping results into `sort | uniq -c | sort -nr | head -n 5` groups matching lines first, counts duplicates, and shows the top five, while `wc -l` counts lines and `xargs` turns `stdin` into command arguments, splitting on whitespace by default. [src:posix-utilities]

A small script begins with `#!/usr/bin/env bash` and `set -euo pipefail` (`-e` exits on an unhandled failing command, while commands tested by `||`, `&&`, or `if` are handled and do not trigger an exit; `-u` treats unset variables as errors; and `-o pipefail` propagates a failing pipeline stage) so errors, unset variables, and failing pipeline stages stop execution rather than silently continuing. Positional arguments arrive in `$1`, `$2`, and `$@`, and `chmod u+x` lets you run the script directly as `./summarize.sh app.log`. [src:mit-shell-tools]

## Picture

```quarry-visual
caption: grep reads the log file, each subsequent stage receives the previous stage's stdout, and head keeps the top ranked lines. [src:posix-utilities]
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

Because `uniq` compares each line only with the immediately preceding line, `sort` must run before `uniq -c`; without sorting first, identical lines separated by another line are counted separately. [src:posix-utilities] By default a shell reports only the exit status of the rightmost stage of a pipe, so `set -euo pipefail` exits on command errors, unset variables, and any failing left stage. [src:mit-shell-tools]

## The rule

Build filter pipelines one stage at a time (`find` for files, `grep` for text, `sort | uniq -c` for frequency counts), and wrap repeatable scripts with `#!/usr/bin/env bash`, `set -euo pipefail`, and quoted `"$1"` arguments. [src:posix-utilities] [src:mit-shell-tools]

## How to do it

1. Locate files with `find . -type f -name "*.log"` and search inside files with `grep -rn "ERROR" src/`. [src:posix-utilities]
2. Sort lines before deduplicating or counting: `sort tags.txt | uniq -c | sort -nr | head -n 5`. [src:posix-utilities]
3. Pass filenames from `find` to another tool using null delimiters so a name containing spaces stays one argument: `find src -name "*.txt" -print0 | xargs -0 wc -l`. [src:posix-utilities]
4. Create a script such as `report.sh` starting with `#!/usr/bin/env bash` and `set -euo pipefail`, quoting every variable such as `"$1"`. [src:mit-shell-tools]
5. Run `chmod u+x report.sh` and execute it with `./report.sh app.log`.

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
    printf 'INFO ok\nERROR timeout\nERROR disk-full\nERROR timeout\nERROR timeout\n' > app.log
    ./top-errors.sh app.log
  stdin: ""
  output: |2
          3 ERROR timeout
          1 ERROR disk-full
  text: Writing the 5-line sample `app.log` and running `./top-errors.sh app.log` binds `$1` to `app.log`, filters lines containing `ERROR`, sorts them so matching messages are adjacent, counts duplicates with `uniq -c`, sorts numerically descending (`-nr`), and keeps the top two lines. Checking `[ "$?" -eq 1 ]` treats `grep`'s no-match status (`1`) as a valid empty summary under `set -o pipefail` while still failing on unreadable logs (`2`). [src:posix-utilities] [src:mit-shell-tools]
```

## Trace

```quarry-trace
caption: Trace five log lines through grep, sort, uniq -c, and head -n 2 [src:posix-utilities]
columns:
- Stage
- Lines passing out
rows:
- cells:
  - Input file
  - '`INFO ok`, `ERROR timeout`, `ERROR disk-full`, `ERROR timeout`, `ERROR timeout`'
  text: Five lines total, with four errors and one info line. [src:posix-utilities]
- cells:
  - '`grep "ERROR"`'
  - '`ERROR timeout`, `ERROR disk-full`, `ERROR timeout`, `ERROR timeout`'
  text: '`INFO ok` is dropped, leaving `ERROR timeout` first, then `ERROR disk-full`, then two adjacent `ERROR timeout` lines. [src:posix-utilities]'
- cells:
  - '`sort`'
  - '`ERROR disk-full`, `ERROR timeout`, `ERROR timeout`, `ERROR timeout`'
  text: Sorting groups all `ERROR timeout` lines together. [src:posix-utilities]
- cells:
  - '`uniq -c | sort -nr | head -n 2`'
  - '`3 ERROR timeout`, `1 ERROR disk-full`'
  text: '`uniq -c` counts each adjacent run, and `sort -nr` puts the highest count first. [src:posix-utilities]'
```

## The trap

Running `uniq` without `sort` misses non-adjacent duplicates, and piping `find ... | xargs rm` breaks if any filename contains a space because default `xargs` splits on whitespace. Always put `sort` before `uniq`, and pair `find ... -print0` with `xargs -0` (or `find ... -exec ... +`) whenever filenames might contain spaces. [src:posix-utilities] [src:mit-shell-tools]

## Quick checks

```quarry-quick
- id: git-and-command-line/the-unix-shell/searching-filtering-and-small-shell-scripts/sort-before-uniq
  q: 'A file contains three lines in order: `red`, `blue`, `red`. What does `uniq -c` output if you skip `sort` first?'
  a: '`1 red`, `1 blue`, `1 red` (three separate lines instead of `2 red`).'
  why: '`uniq` collapses only adjacent identical lines, so `sort` must group matching lines first.'
  cite: posix-utilities
- id: git-and-command-line/the-unix-shell/searching-filtering-and-small-shell-scripts/set-pipefail-purpose
  q: What does adding `set -o pipefail` change in a bash script containing `cmd1 | cmd2`?
  a: The pipeline returns a non-zero exit code if any stage fails, not only the rightmost command.
  why: Without `pipefail`, a failing `cmd1` is masked whenever `cmd2` exits with status `0`.
  cite: mit-shell-tools
```
