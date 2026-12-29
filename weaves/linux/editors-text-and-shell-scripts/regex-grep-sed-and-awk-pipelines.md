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
---

# Regex, grep, sed, and awk pipelines

## In plain words

Linux log analysis and configuration transforms use streaming text filters driven by **regular expressions**: `grep -E` filters matching lines, `sed` edits lines as they pass through a stream, `awk` splits each line into numbered fields (`$1`, `$2`, `$NF`) for columnar logic and arithmetic, and `cut`, `sort`, and `uniq -c` group and count extracted values. [src:posix-grep] [src:posix-awk]

In **POSIX Extended Regular Expressions** (`grep -E`), `^` anchors the start of a line, `$` anchors the end, `.` matches any single character, `[0-9]+` matches one or more digits, `?` makes the previous token optional, and `(WARN|ERROR)` alternates branches. Single-quote regex arguments so Bash leaves `$`, `*`, and `?` literal for `grep`. [src:posix-grep]

`sed` prints every line by default (including unchanged lines) as it runs editing commands such as `sed 's/old/new/g'` (`g` replaces all matches per line, whereas omitting `g` replaces only the first match per line; use an alternate delimiter like `sed 's|/var/tmp|/srv/tmp|g'` for paths) and `sed -n '/ERROR/p'` (suppressing default output with `-n` and printing only matched lines with `p`, or substituted lines with `s/.../.../p`). `awk` processes columnar records: `awk -F: '$3 >= 1000 { print $1, $7 }' /etc/passwd` splits on `:`, tests numeric UID field 3, and prints username and shell. Pipe extracted keys through `LC_ALL=C sort | LC_ALL=C uniq -c | sort -rn` to group, count, and rank values. [src:posix-sed] [src:posix-awk]

## Picture

```quarry-visual
caption: 'Each stage reshapes the stream: matching lines narrow to one key per line, then collapse into ranked frequency counts. [src:posix-awk]'
alt: 'A left-to-right pipeline diagram: Raw logs to grep -E to awk fields to sort to uniq -c to sort -rn. [src:posix-awk]'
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
  alt: Six-stage horizontal pipeline flowchart from Raw logs through grep -E, awk fields, sort, uniq -c, to sort -rn. [src:posix-awk]
```

![Six-stage horizontal pipeline flowchart from Raw logs through grep -E, awk fields, sort, uniq -c, to sort -rn.](./assets/diagrams/regex-grep-sed-and-awk-pipelines-picture-1.svg)

## Why it works

Streaming filters such as `grep -E`, `sed`, and line-oriented `awk` programs process text one record at a time without holding the entire file in RAM, while stages that require global ordering such as `sort` must read the input before emitting sorted output. [src:posix-awk] Because every stage reads and emits plain lines over standard streams, utilities compose directly through `|`. [src:posix-grep] [src:posix-sed]

## The rule

Single-quote regex, `sed`, and `awk` programs so the shell leaves `$1` and `*` literal, run `LC_ALL=C sort | LC_ALL=C uniq -c` to count byte-for-byte distinct lines across the whole input (appending `sort -rn` to rank by descending count), and preview `sed` output on stdout before modifying files in place. [src:posix-grep] [src:posix-sed] [src:posix-awk]

## How to do it

1. Filter lines with Extended Regex using `grep -E '^(ERROR|CRIT) ' /var/log/app.log` (add `-n` for line numbers, `-i` for case-insensitive, `-v` to invert). [src:posix-grep]
2. Substitute paths in `sed` using `|` as delimiter: `sed 's|/opt/old|/opt/new|g' app.conf` (add `-i.bak` only after verifying stdout). [src:posix-sed]
3. Group and count rows with status `500` by request path with `awk`: `awk '$9 == 500 { count[$7]++ } END { for (p in count) print count[p], p }' access.log` (or sum a numeric column such as `$3` with `s += $3`). [src:posix-awk]
4. Slice fixed-delimiter columns with `cut -d: -f1,6 /etc/passwd`. [src:posix-awk]
5. Count and rank the most frequent values using `LC_ALL=C sort | LC_ALL=C uniq -c | sort -rn | head -n 10`. [src:posix-grep]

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
  text: '`grep -E ''" 5[0-9]{2} ''` matches a 5xx HTTP status code immediately after the closing quote of the request string in `access.log` (avoiding false matches on response byte counts such as `512`), `awk ''{ print $7 }''` extracts the request path column, `LC_ALL=C sort` groups identical paths byte-for-byte so `LC_ALL=C uniq -c` counts them, and `sort -rn` ranks the counts in descending order. The `sed -nE` pipeline prints only the rewritten `Port` line. [src:posix-grep] [src:posix-sed] [src:posix-awk]'
```

## Trace

```quarry-trace
caption: Match each text-processing task to a Unix filter [src:posix-grep] [src:posix-sed] [src:posix-awk]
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
  - '`awk -F, ''BEGIN { s = 0 } $3 > 100 { s += $3 } END { print s }''`'
  text: '`awk` splits whitespace or custom `-F` delimiters and runs numeric logic on fields (assuming `$3` contains numeric data; without `BEGIN { s = 0 }`, an unassigned `s` prints an empty line when no rows qualify, whereas initializing `s = 0` prints `0`). [src:posix-awk]'
- cells:
  - Count duplicates
  - '`sort` + `uniq -c`'
  - '`LC_ALL=C sort items.txt | LC_ALL=C uniq -c | sort -rn`'
  text: '`uniq` compares only **adjacent** lines, so run `sort` before `uniq -c` when counting duplicates across the whole input. [src:posix-awk]'
```

## The trap

Double-quoting an `awk` script (`awk "{ print $1 }"`) causes Bash to expand `$1` to the shell's first positional parameter before `awk` runs; when `$1` is empty, `awk` executes `{ print }` and prints the entire line (`$0`) instead of column 1 (and if `$1` is non-empty, `awk` evaluates that expanded token instead). Wrap `awk` programs in single quotes (`awk '{ print $1 }'`), and note that `sed -i` syntax differs between GNU Linux (`sed -i` without a backup suffix) and BSD/macOS (`sed -i ''` for no backup), while supplying a suffix such as `sed -i.bak` works on both. [src:posix-awk] [src:posix-sed]

## Quick checks

```quarry-quick
- id: linux/editors-text-and-shell-scripts/regex-grep-sed-and-awk-pipelines/sort-before-uniq
  q: When requests from the same client IP appear on non-adjacent lines of `access.log`, why does `awk '{print $1}' access.log | uniq -c` split that IP across multiple counts unless `sort` sits in between?
  a: '`uniq` only collapses **adjacent** duplicate lines; when identical IP addresses are separated by other rows, `uniq -c` counts each contiguous run separately instead of combining them.'
  why: Use `sort | uniq -c` (or aggregate in an `awk` associative array) when counting frequency across non-adjacent lines.
  cite: posix-awk
- id: linux/editors-text-and-shell-scripts/regex-grep-sed-and-awk-pipelines/single-quote-awk
  q: On an access log line ending in `"GET /api/ping HTTP/1.1" 200 512`, why does `grep -E ' 5[0-9]{2}' access.log` produce a false match, and how can you constrain the match to the HTTP status field using surrounding log syntax or `awk`?
  a: '` 5[0-9]{2}` matches the space-prefixed response byte count ` 512` even though the HTTP status is `200`. Constrain the pattern with the closing quote of the request and a trailing space (`grep -E ''" 5[0-9]{2} '' access.log`) or test field `$9` directly in `awk` (`awk ''$9 >= 500 && $9 < 600'' access.log`).'
  why: Because `grep -E` searches anywhere on each line, matching surrounding syntax (the closing `"` before the status) or checking the exact column index in `awk` keeps byte counts and timestamps out of status filters.
  cite: posix-grep
- id: linux/editors-text-and-shell-scripts/regex-grep-sed-and-awk-pipelines/sed-alt-delimiter
  q: You run `printf 'a=1 b=1\nc=2\n' | sed 's/1/9/'` versus `printf 'a=1 b=1\nc=2\n' | sed -n 's/1/9/gp'`. How do the two outputs differ?
  a: The first command prints both lines and replaces only the first `1` on line 1 (`a=9 b=1` and `c=2`). The second command uses `-n` and the `p` flag on `s/1/9/gp` to suppress unmatched lines (omitting `c=2`) and `g` to replace every `1` on line 1 (`a=9 b=9`).
  why: Without `g`, `sed`'s `s` command stops after the first match on each line; without `-n`, `sed` prints every line by default (including unchanged `c=2`), whereas `-n` suppresses default printing so only lines marked by `p` are written to stdout.
  cite: posix-sed
```
