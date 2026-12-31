---
id: c326bfd5-b39a-5fbb-845b-cca462651103
slug: finding-files-and-reading-manuals
title: Find files and read man pages
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/architecture-files-and-streams/finding-files-and-reading-manuals
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: posix-find
    publisher: The Open Group / IEEE
    title: 'IEEE Std 1003.1 (POSIX.1-2024) find: find files'
    url: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/find.html
    accessed: "2026-12-09"
    license: All rights reserved
  - id: man-man
    publisher: Linux man-pages Project (man7.org)
    title: 'man(1): an interface to the system reference manuals'
    url: https://man7.org/linux/man-pages/man1/man.1.html
    accessed: "2026-12-09"
    license: Linux man-pages
  - id: man-find
    publisher: GNU Findutils (man7.org)
    title: 'find(1): search for files in a directory hierarchy'
    url: https://man7.org/linux/man-pages/man1/find.1.html
    accessed: "2026-12-24"
    license: GPLv3+
  - id: man-locate
    publisher: GNU Findutils (man7.org)
    title: 'locate(1): list files in databases that match a pattern'
    url: https://man7.org/linux/man-pages/man1/locate.1.html
    accessed: "2026-12-24"
    license: GPLv3+
  - id: man-updatedb
    publisher: GNU Findutils (man7.org)
    title: 'updatedb(1): update a file name database'
    url: https://man7.org/linux/man-pages/man1/updatedb.1.html
    accessed: "2026-12-24"
    license: GPLv3+
  - id: debian-handbook-manuals
    publisher: Raphael Hertzog & Roland Mas / Debian Project
    title: 'The Debian Administrator''s Handbook: 7.1. Documentation Sources'
    url: https://www.debian.org/doc/manuals/debian-handbook/solving-problems.en.html#sect.manual-pages
    accessed: "2026-12-24"
    license: GPLv2+ / CC BY-SA 3.0
    section: Manual Pages
  - id: archwiki-man-page
    publisher: Arch Linux (ArchWiki)
    title: man page
    url: https://wiki.archlinux.org/title/Man_page
    accessed: "2026-12-24"
    license: GFDL 1.3
  - id: man-whatis
    publisher: man-db (man7.org)
    title: 'whatis(1): display one-line manual page descriptions'
    url: https://man7.org/linux/man-pages/man1/whatis.1.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: linuxcommand-help
    publisher: William Shotts / LinuxCommand.org
    title: 'Learning the shell, Lesson 6: Working with Commands'
    url: https://linuxcommand.org/lc3_lts0060.php
    accessed: "2026-12-24"
    license: Verbatim copying permitted
  - id: man-less
    publisher: less (man7.org)
    title: 'less(1): display the contents of a file in a terminal'
    url: https://man7.org/linux/man-pages/man1/less.1.html
    accessed: "2026-12-24"
    license: GPL / Less License
  - id: man-stat
    publisher: GNU Coreutils (man7.org)
    title: 'stat(1): display file or file system status'
    url: https://man7.org/linux/man-pages/man1/stat.1.html
    accessed: "2026-12-24"
    license: GPLv3+
  - id: gnu-bash
    publisher: GNU Project / Free Software Foundation
    title: 'Bash Reference Manual: 3.5.8 Filename Expansion'
    url: https://www.gnu.org/software/bash/manual/bash.html#Filename-Expansion
    accessed: "2026-12-23"
    license: GFDL 1.3
    section: Filename Expansion
---

# Find files and read man pages

## In plain words

Linux systems have command-line tools for finding both files and documentation: `find` walks a live directory tree matching names, types, sizes, or modification times, `locate` queries a prebuilt filename index, and `man` opens numbered manual pages right in your terminal. [src:posix-find] [src:man-locate] [src:man-man]

`find` tests the entries from a starting path down: `find /var/log -type f -name '*.log' -mtime -7` matches regular files ending in `.log` modified within the last seven days. Single quotes around `'*.log'` stop the shell from expanding `*` before `find` sees the pattern. [src:man-find] When querying an indexed snapshot rather than walking live directories, `locate` searches the filename database updated periodically by `updatedb`. [src:man-locate]

Manual pages are organized into numbered sections so a section number selects the intended page when commands, configuration formats, and administration tools share a name: section 1 covers user commands (`man 1 passwd`), section 5 covers file formats (`man 5 passwd`), and section 8 covers admin commands (`man 8 mount`). [src:man-man] Use `apropos keyword` (or `man -k keyword`) to search manual summaries and `cmd --help` for concise flag reminders. [src:man-man] [src:linuxcommand-help]

## Picture

```quarry-visual
caption: For the shared name passwd, whatis passwd lists matching entries in the manual indexes it searches with their section numbers so you can open man 1 passwd (command manual) or man 5 passwd (the /etc/passwd file format manual) instead of relying on default section order. [src:archwiki-man-page] [src:man-whatis] [src:man-man]
alt: 'A three-column table showing a worked choice for the shared manual name passwd (columns Command, Section, Result): whatis passwd lists matching entries in the manual indexes it searches, with their section numbers; man 1 passwd opens the Section 1 command manual; and man 5 passwd (highlighted) opens the Section 5 file format manual for /etc/passwd.'
drawing:
  kind: value_rows
  params:
    headings:
    - Command
    - Section
    - Result
    rows:
    - - whatis passwd
      - Indexed
      - List of entries
    - - man 1 passwd
      - Section 1
      - Command manual
    - - man 5 passwd
      - Section 5
      - Format manual
    focus:
    - 3
  alt: 'A three-column table showing a worked choice for the shared manual name passwd (columns Command, Section, Result): whatis passwd lists matching entries in the manual indexes it searches, with their section numbers; man 1 passwd opens the Section 1 command manual; and man 5 passwd (highlighted) opens the Section 5 file format manual for /etc/passwd.'
```

![A three-column table showing a worked choice for the shared manual name passwd (columns Command, Section, Result): whatis passwd lists matching entries in the manual indexes it searches, with their section numbers; man 1 passwd opens the Section 1 command manual; and man 5 passwd (highlighted) opens the Section 5 file format manual for /etc/passwd.](./assets/diagrams/finding-files-and-reading-manuals-picture-1.svg)

## Why it works

When manual pages are installed alongside a host's packages, `man` searches the local reference pages for those installed commands and file formats rather than external examples that may target a different version or distribution. [src:man-man] [src:archwiki-man-page] During troubleshooting, a log created since the last `updatedb` run, or a path excluded from it, is missing from the `locate` index, so querying the filesystem directly with `find` is required when up-to-date paths or metadata predicates such as size and modification time matter. [src:man-locate] [src:man-updatedb] [src:posix-find]

## The rule

Use `find` for live trees, metadata filters, or batched actions (previewing paths with `-print` before destructive commands), reserve `locate` for filename lookups against the `updatedb` index, and use `whatis` or `apropos` to pinpoint the right local `man` section before editing a service. [src:man-find] [src:man-locate] [src:debian-handbook-manuals]

## How to do it

1. Start `find` in the narrowest directory that can hold the file, such as `find /etc -type f -name '*.conf'`, because it walks everything below that point. [src:posix-find]
2. Filter by size or age using `-size +100M` (over 100 MiB) or `-mtime +30` (modification age rounded down to whole days is greater than 30, i.e., at least 31 full days). [src:man-find]
3. Inspect metadata on matched files with `-exec stat {} +` or list paths with `-print` before running a destructive command. [src:posix-find] [src:man-stat]
4. Find relevant manual pages by topic with `apropos firewall` or list matching entries and section numbers from the searched manual indexes with `whatis passwd`. [src:debian-handbook-manuals] [src:archwiki-man-page] [src:man-whatis]
5. Inside `man`, whose usual pager is `less`, type `/`, a pattern, and `Enter` to search forward, then `n` for the next match and `q` to quit. [src:man-man] [src:man-less]

## Worked example

```quarry-example
- id: linux/architecture-files-and-streams/finding-files-and-reading-manuals/find-large-logs-and-man-sections
  title: Filter files by size and age with quoted find globs and batched -exec
  code: |-
    (
      export LC_ALL=C
      WORK_DIR=$(mktemp -d) || exit 1
      cd "$WORK_DIR" || exit 1
      mkdir -p demo_logs/app
      truncate -s 14M demo_logs/app/worker.log
      printf 'ok\n' > demo_logs/app/small.log
      find demo_logs -maxdepth 2 -type f -name '*.log' -size +10M
      find demo_logs -maxdepth 2 -type f -name '*.log' -size +10M -mtime -1 -exec stat -c '%n %s' {} +
    )
  stdin: ""
  output: |
    demo_logs/app/worker.log
    demo_logs/app/worker.log 14680064
  text: On GNU/Linux, this subshell creates a temporary directory containing `demo_logs/app/worker.log` (a 14 MiB sparse file, `14680064` bytes) and `demo_logs/app/small.log` (3 bytes), then searches `demo_logs` up to depth 2. Quoting `'*.log'` passes the literal glob to `find`, `-size +10M` selects only `worker.log`, and `-exec stat -c '%n %s' {} +` passes the matched paths to `stat` in batches instead of starting it once per file (here one match needs one call). [src:man-find] [src:posix-find]
```

## Trace

```quarry-trace
caption: Compare how `find`, `locate`, and `man` answer different admin questions
columns:
- Need
- Command
- Why this tool fits
rows:
- cells:
  - Regular files under `/etc` with data modification time less than 24 hours old (including future timestamps) [src:posix-find]
  - '`find /etc -type f -mtime -1`'
  - Checks file data modification timestamps reported by the filesystem
  text: '`-type f` selects regular files and `-mtime -1` tests file data modification time against a 24-hour threshold (unlike `locate`, which searches only indexed filenames). [src:posix-find] [src:man-locate]'
- cells:
  - Filename lookup in the paths indexed by `updatedb`
  - '`locate sshd_config`'
  - Queries the prebuilt `updatedb` database
  text: This lookup returns indexed matches such as `/etc/ssh/sshd_config` without walking `/`, but a newly written drop-in file like `/etc/ssh/sshd_config.d/99-local.conf` will not appear until `updatedb` indexes it (and paths excluded by `updatedb` configuration are skipped). [src:man-locate] [src:man-updatedb]
- cells:
  - Format of `/etc/crontab`
  - '`man 5 crontab`'
  - Section 5 documents file formats
  text: Running plain `man crontab` selects the first installed match in the configured section order (section 1 before section 5 on standard Linux configurations), so passing `5` explicitly opens the file-format page. [src:man-man]
- cells:
  - Unknown command or topic
  - '`apropos archive`'
  - Searches manual short descriptions
  text: '`apropos` (equivalent to `man -k`) lists matching manual page names, section numbers, and short descriptions across commands, file formats, and other manual sections. [src:man-man] [src:debian-handbook-manuals]'
```

## The trap

Omitting quotes in `find /var/log -name *.log` lets the shell expand `*.log` against your **current working directory** first. Under default POSIX/Bash globbing, when no local file matches `*.log` the shell leaves the pattern unchanged so the command appears to work, whereas one local match (`a.log`) makes `find` silently search only for `a.log` and two `.log` files trigger a syntax error (such as GNU `find`'s `paths must precede expression`). Always wrap `find` patterns in single quotes: `-name '*.log'`. [src:man-find] [src:gnu-bash]

## Quick checks

```quarry-quick
- id: linux/architecture-files-and-streams/finding-files-and-reading-manuals/quote-find-glob
  q: On a GNU/Linux host with default POSIX/Bash globbing, an engineer runs `find /etc -name *.conf` from `/tmp` (which has no `.conf` files) and gets results, then runs the same command from a directory whose only `.conf` file is `app.conf` and gets a wrong result. Why did moving to a directory with `app.conf` change what `find` searched for, and how do you rewrite the command so it behaves the same from any working directory?
  a: 'With no `.conf` files in `/tmp`, default POSIX/Bash globbing leaves unquoted `*.conf` unchanged, whereas in a directory containing `app.conf` the shell expands `*.conf` to `app.conf` before invoking `find` (so `find` searches `/etc` only for `app.conf`). Rewrite it with single quotes: `find /etc -name ''*.conf''`.'
  why: Single quotes prevent shell pathname expansion against the current working directory, so `find` receives the literal pattern `*.conf` regardless of where the command is invoked.
  cite: posix-find
- id: linux/architecture-files-and-streams/finding-files-and-reading-manuals/man-section-five
  q: What is the difference between `man 1 crontab` and `man 5 crontab`?
  a: Section 1 documents the `crontab` user command, while section 5 documents the syntax and fields of the crontab file format.
  why: Manual pages separate executable command options (section 1) from configuration file syntax (section 5), and `whatis crontab` lists matching entries and section numbers in the searched manual indexes for a shared name.
  cite: man-man
- id: linux/architecture-files-and-streams/finding-files-and-reading-manuals/locate-freshness
  q: During a disk-full incident on `/var/log`, you work in a root shell and need every regular `.log` file larger than 100 MiB whose data modification time is less than 24 hours old, including files created minutes ago. Why is `locate` unsuitable here, and which `find` command lists those live matches?
  a: '`locate` queries a prebuilt filename index updated periodically by `updatedb`, so it misses recently created files and cannot filter by live size or modification time. Run `find /var/log -type f -name ''*.log'' -size +100M -mtime -1`.'
  why: '`find` walks the live `/var/log` tree and checks each file''s current type (`-type f`), quoted name pattern (`''*.log''`), size (`-size +100M`), and 24-hour modification-time predicate (`-mtime -1`).'
  cite: man-locate
```
