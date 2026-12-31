---
id: "7e8d5b75-276c-5980-8ced-e45f247403f9"
slug: regex-grep-sed-and-awk-pipelines
title: Regex, grep, sed, and awk pipelines
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/editors-text-and-shell-scripts/regex-grep-sed-and-awk-pipelines
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: posix-grep
    publisher: The Open Group / IEEE
    title: IEEE Std 1003.1 (POSIX.1-2024) grep and Regular Expressions
    url: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/grep.html
    accessed: "2026-12-09"
    license: All rights reserved
  - id: posix-sed
    publisher: The Open Group / IEEE
    title: 'IEEE Std 1003.1 (POSIX.1-2024) sed: stream editor'
    url: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/sed.html
    accessed: "2026-12-09"
    license: All rights reserved
  - id: posix-awk
    publisher: The Open Group / IEEE
    title: 'IEEE Std 1003.1 (POSIX.1-2024) awk: pattern scanning and processing language'
    url: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/awk.html
    accessed: "2026-12-09"
    license: All rights reserved
  - id: posix-ere
    publisher: The Open Group / IEEE
    title: 'IEEE Std 1003.1 (POSIX.1-2024) Base Definitions, chapter 9: Regular Expressions'
    url: https://pubs.opengroup.org/onlinepubs/9799919799/basedefs/V1_chap09.html#tag_09_04
    accessed: "2026-12-24"
    license: All rights reserved
    section: "9.4 Extended Regular Expressions"
  - id: gnu-sed
    publisher: GNU Project
    title: 'GNU sed manual: sed, a stream editor'
    url: https://www.gnu.org/software/sed/manual/sed.html#Overview
    accessed: "2026-12-24"
    license: GFDL 1.3
    section: "2.1 Overview and 2.2 Command-Line Options"
  - id: freebsd-sed
    publisher: The FreeBSD Project
    title: 'sed(1): stream editor'
    url: https://man.freebsd.org/cgi/man.cgi?query=sed
    accessed: "2026-12-24"
    license: All rights reserved
  - id: coreutils-toolbox
    publisher: GNU Project
    title: 'GNU Coreutils: Putting the Tools Together'
    url: https://www.gnu.org/software/coreutils/manual/html_node/Putting-the-tools-together.html
    accessed: "2026-12-24"
    license: GFDL 1.3
  - id: coreutils-head
    publisher: GNU Project
    title: 'GNU Coreutils: head, output the first part of files'
    url: https://www.gnu.org/software/coreutils/manual/html_node/head-invocation.html
    accessed: "2026-12-24"
    license: GFDL 1.3
  - id: psu-text-processing
    publisher: Portland State University
    title: 'Unix Text Processing: grep, sed, and awk (course notes)'
    url: https://web.cecs.pdx.edu/~dmcgrath/courses/text_processing.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: posix-shell
    publisher: The Open Group / IEEE
    title: IEEE Std 1003.1 (POSIX.1-2024) Shell Command Language
    url: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/V3_chap02.html#tag_19_02
    accessed: "2026-12-23"
    license: All rights reserved
    section: "2.2 Quoting"
  - id: posix-cut
    publisher: The Open Group / IEEE
    title: 'IEEE Std 1003.1 (POSIX.1-2024) cut: cut out selected fields of each line of a file'
    url: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/cut.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: coreutils-uniq
    publisher: GNU Project
    title: 'GNU Coreutils: uniq, uniquify files'
    url: https://www.gnu.org/software/coreutils/manual/html_node/uniq-invocation.html
    accessed: "2026-12-24"
    license: GFDL 1.3
  - id: coreutils-sort
    publisher: GNU Project
    title: 'GNU Coreutils: sort, sort text files'
    url: https://www.gnu.org/software/coreutils/manual/html_node/sort-invocation.html
    accessed: "2026-12-24"
    license: GFDL 1.3
  - id: sort-manual
    publisher: Linux man-pages online, man7.org
    title: 'sort(1): sort lines of text files'
    url: https://man7.org/linux/man-pages/man1/sort.1.html
    accessed: "2026-12-24"
    license: GPLv3+
  - id: passwd-format
    publisher: Linux man-pages online, man7.org
    title: 'passwd(5): password file'
    url: https://man7.org/linux/man-pages/man5/passwd.5.html
    accessed: "2026-12-23"
    license: All rights reserved
---

# Regex, grep, sed, and awk pipelines

## In plain words

Linux log analysis and configuration transforms use streaming text filters driven by **regular expressions**: `grep -E` filters matching lines, `sed` edits lines as they pass through a stream, `awk` splits each line into numbered fields (`$1`, `$2`, `$NF`) for columnar logic and arithmetic, and `cut`, `sort`, and `uniq -c` group and count extracted values. [src:psu-text-processing]

In **POSIX Extended Regular Expressions** (`grep -E`), `^` anchors the start of a line, `$` anchors the end, `.` matches any single character, `[0-9]+` matches one or more digits, `?` makes the previous token optional, and `(WARN|ERROR)` alternates branches. [src:posix-grep] [src:posix-ere] Single-quote regex arguments so Bash leaves `$`, `*`, and `?` literal for `grep`. [src:posix-shell] [src:posix-grep]

`sed` prints every line by default (including unchanged lines) as it runs editing commands such as `sed 's/old/new/g'` (`g` replaces all matches per line, whereas omitting `g` replaces only the first match per line; use an alternate delimiter like `sed 's|/var/tmp|/srv/tmp|g'` for paths) and `sed -n '/ERROR/p'` (suppressing default output with `-n` and printing only matched lines with `p`, or substituted lines with `s/.../.../p`). [src:posix-sed] `awk` processes columnar records: `awk -F: '$3 >= 1000 { print $1, $7 }' /etc/passwd` splits on `:`, tests numeric UID field 3, and prints username and shell. [src:posix-awk] [src:passwd-format] Pipe extracted keys through `LC_ALL=C sort | LC_ALL=C uniq -c | sort -rn` to group, count, and rank values. [src:coreutils-toolbox] [src:sort-manual]

## Picture

```quarry-visual
caption: 'Each stage reshapes the stream: matching lines narrow to one key per line, then collapse into ranked frequency counts. [src:psu-text-processing]'
alt: 'A left-to-right pipeline diagram: Raw logs to grep -E to awk fields to sort to uniq -c to sort -rn.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        R[Raw logs] --> G[grep -E]
        G --> A[awk fields]
        A --> S[sort]
        S --> U[uniq -c]
        U --> N[sort -rn]
    title: Streaming log analysis pipeline
  alt: Six-stage horizontal pipeline flowchart from Raw logs through grep -E, awk fields, sort, uniq -c, to sort -rn.
```

![Six-stage horizontal pipeline flowchart from Raw logs through grep -E, awk fields, sort, uniq -c, to sort -rn.](./assets/diagrams/regex-grep-sed-and-awk-pipelines-picture-1.svg)

## Why it works

Streaming filters such as `grep -E`, `sed`, and line-oriented `awk` programs process text one record at a time without holding the entire file in RAM, while stages that require global ordering such as `sort` must read the input before emitting sorted output. [src:psu-text-processing] [src:coreutils-sort] Because every stage reads and emits plain lines over standard streams, utilities compose directly through `|`. [src:psu-text-processing]

## The rule

Single-quote regex, `sed`, and `awk` programs so the shell leaves `$1` and `*` literal [src:posix-shell], run `LC_ALL=C sort | LC_ALL=C uniq -c` to count byte-for-byte distinct lines across the whole input (appending `sort -rn` to rank by descending count) [src:sort-manual] [src:coreutils-uniq] [src:coreutils-toolbox], and preview `sed` output on stdout before modifying files in place. [src:gnu-sed]

## How to do it

1. Filter lines with Extended Regex using `grep -E '^(ERROR|CRIT) ' /var/log/app.log` (add `-n` for line numbers, `-i` for case-insensitive, `-v` to invert). [src:posix-grep]
2. Substitute paths in `sed` using `|` as delimiter: `sed 's|/opt/old|/opt/new|g' app.conf` (add `-i.bak` only after verifying stdout; it replaces an older `app.conf.bak`). [src:posix-sed] [src:gnu-sed]
3. In an access log laid out like the example below, field 9 is the status and field 7 is the requested path with any query string. Count status `500` rows per request target with `awk`: `awk '$9 == 500 { count[$7]++ } END { for (p in count) print count[p], p }' access.log`. [src:posix-awk]
4. Slice fixed-delimiter columns with `cut -d: -f1,6 /etc/passwd`. [src:posix-cut]
5. Count and rank the most frequent values using `LC_ALL=C sort | LC_ALL=C uniq -c | sort -rn | head -n 10`. [src:coreutils-toolbox] [src:sort-manual] [src:coreutils-head]

## Worked example

```quarry-example
- id: linux/editors-text-and-shell-scripts/regex-grep-sed-and-awk-pipelines/count-5xx-endpoints
  title: Filter 5xx HTTP errors with grep -E, extract paths with awk, and rank with sort/uniq
  code: |-
    cat <<'EOF' > access.log
    10.0.0.1 - - [09/Dec/2026:10:00:01 +0000] "POST /api/checkout HTTP/1.1" 502 512
    10.0.0.2 - - [09/Dec/2026:10:00:02 +0000] "POST /api/checkout HTTP/1.1" 511 512
    10.0.0.3 - - [09/Dec/2026:10:00:03 +0000] "GET /api/health HTTP/1.1" 503 128
    10.0.0.4 - - [09/Dec/2026:10:00:04 +0000] "GET /api/home HTTP/1.1" 200 1024
    EOF
    grep -E '" 5[0-9]{2} ' access.log | awk '{ print $7 }' | LC_ALL=C sort | LC_ALL=C uniq -c | sort -rn
    printf '#Port 22\nPermitRootLogin no\n' | sed -nE 's/^#?Port .*/Port 2222/p'
  stdin: ""
  output: |2
          2 /api/checkout
          1 /api/health
    Port 2222
  text: '`grep -E ''" 5[0-9]{2} ''` matches a 5xx HTTP status code immediately after the closing quote of the request string in `access.log` (avoiding false matches on response byte counts such as `512`), `awk ''{ print $7 }''` extracts the request path column (which would include a query string), `LC_ALL=C sort` groups identical paths byte-for-byte so `LC_ALL=C uniq -c` counts them, and `sort -rn` ranks the counts in descending order. The `sed -nE` pipeline prints only the rewritten `Port` line.'
```

## Trace

```quarry-trace
caption: Match each text-processing task to a Unix filter
columns:
- Task
- Tool
- Key idiom
rows:
- cells:
  - Match lines by pattern
  - '`grep -E`'
  - '`grep -En ''(WARN|ERR)'' app.log`'
  text: '`grep -E` selects lines containing an extended regular expression match; use `-x` to require a whole-line match and `-v` to invert selection. [src:posix-grep]'
- cells:
  - Substitute text in a stream
  - '`sed`'
  - '`sed ''s|old|new|g'' file`'
  text: Prints the transformed stream to stdout; an alternate delimiter such as `|` lets you write literal `/` characters in the pattern or replacement without escaping those slashes. [src:posix-sed]
- cells:
  - Filter/sum columns
  - '`awk`'
  - '`awk -F, ''BEGIN { s = 0 } $3 > 100 { s += $3 } END { print s }'' sales.csv`'
  text: '`awk` splits whitespace or custom `-F` delimiters and runs numeric logic on fields (assuming `$3` contains numeric data; without `BEGIN { s = 0 }`, an unassigned `s` prints an empty line when no rows qualify, whereas initializing `s = 0` prints `0`). [src:posix-awk]'
- cells:
  - Count duplicates
  - '`sort` + `uniq -c`'
  - '`LC_ALL=C sort items.txt | LC_ALL=C uniq -c | sort -rn`'
  text: '`uniq` compares only **adjacent** lines, so run `sort` before `uniq -c` when counting duplicates across the whole input. [src:coreutils-uniq]'
```

## The trap

Double-quoting an `awk` script (`awk "{ print $1 }"`) causes Bash to expand `$1` to the shell's first positional parameter before `awk` runs; when `$1` is empty, `awk` executes `{ print }` and prints the entire line (`$0`) instead of column 1 (a non-empty `$1` is pasted into the program, so what `awk` runs then depends on that text). [src:posix-shell] [src:posix-awk] Wrap `awk` programs in single quotes (`awk '{ print $1 }'`) [src:posix-shell], and note that `sed -i` syntax differs between GNU Linux (`sed -i` without a backup suffix) and BSD/macOS (`sed -i ''` for no backup), while supplying a suffix such as `sed -i.bak` works on both and replaces an older backup of that name. [src:gnu-sed] [src:freebsd-sed] [src:psu-text-processing]

## Quick checks

```quarry-quick
- id: linux/editors-text-and-shell-scripts/regex-grep-sed-and-awk-pipelines/sort-before-uniq
  q: When requests from the same client IP appear on non-adjacent lines of `access.log`, why does `awk '{print $1}' access.log | uniq -c` split that IP across multiple counts unless `sort` sits in between?
  a: '`uniq` only collapses **adjacent** duplicate lines; when identical IP addresses are separated by other rows, `uniq -c` counts each contiguous run separately instead of combining them.'
  why: Use `sort | uniq -c` (or aggregate in an `awk` associative array) when counting frequency across non-adjacent lines.
  cite: coreutils-uniq
- id: linux/editors-text-and-shell-scripts/regex-grep-sed-and-awk-pipelines/single-quote-awk
  q: On an access log line ending in `"GET /api/ping HTTP/1.1" 200 512`, why does `grep -E ' 5[0-9]{2}' access.log` produce a false match, and how can you constrain the match to the HTTP status field using surrounding log syntax or `awk`?
  a: '` 5[0-9]{2}` matches the space-prefixed response byte count ` 512` even though the HTTP status is `200`. Constrain the pattern with the closing quote of the request and a trailing space (`grep -E ''" 5[0-9]{2} '' access.log`) or test field `$9` directly in `awk` (`awk ''$9 >= 500 && $9 < 600'' access.log`).'
  why: Because `grep -E` searches anywhere on each line, matching surrounding syntax (the closing `"` before the status) or checking the exact column index in `awk` keeps byte counts and timestamps out of status filters.
  cite: posix-grep
- id: linux/editors-text-and-shell-scripts/regex-grep-sed-and-awk-pipelines/sed-alt-delimiter
  q: You run `printf 'a=1 b=1\nc=2\n' | sed 's/1/9/'` versus `printf 'a=1 b=1\nc=2\n' | sed -n 's/1/9/gp'`. How do the two outputs differ?
  a: The first command prints both lines and replaces only the first `1` on line 1 (`a=9 b=1` and `c=2`). The second command uses `-n` and the `p` flag on `s/1/9/gp` to suppress unmatched lines (omitting `c=2`) and `g` to replace every `1` on line 1 (`a=9 b=9`).
  why: Use the first form to pass a whole file through with its edits, and the second to list only the lines that changed.
  cite: posix-sed
```
