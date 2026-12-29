---
id: "15afb431-57ca-53aa-b7d7-058c539e3c31"
slug: inodes-hard-links-and-symlinks
title: Inodes, hard links, and symlinks
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/architecture-files-and-streams/inodes-hard-links-and-symlinks
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: man-inode
    publisher: Linux man-pages Project (man7.org)
    title: 'inode(7): file inode information'
    url: https://man7.org/linux/man-pages/man7/inode.7.html
    accessed: "2026-12-09"
    license: Linux man-pages
  - id: posix-ln
    publisher: The Open Group / IEEE
    title: 'IEEE Std 1003.1 (POSIX.1-2024) ln: link files'
    url: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/ln.html
    accessed: "2026-12-09"
    license: All rights reserved
  - id: tlcl-files
    publisher: William Shotts / LinuxCommand.org
    title: 'The Linux Command Line: Manipulating Files and Links'
    url: https://linuxcommand.org/tlcl.php
    accessed: "2026-12-09"
    license: CC BY-NC-ND 3.0
---

# Inodes, hard links, and symlinks

## In plain words

On Linux filesystems, an **inode** is the metadata structure that holds a file's owner, permissions, size, timestamps, link count, and pointers to its data blocks, never its filename. Directories are lookup tables that map human-readable filenames to inode numbers, which explains how **hard links**, **symbolic links**, and file deletion actually work. [src:man-inode] [src:posix-ln]

A **hard link** (`ln target alias`) adds a second directory entry pointing to the exact same inode number on the same filesystem, incrementing the inode's link count by one. Because both names share one inode, editing either path updates the same data blocks, and removing one name with `rm` only decrements the link count; the kernel frees the data blocks only when the link count reaches zero and no process keeps the file open. Linux filesystems forbid hard links to directories to keep the directory tree acyclic, and hard links cannot span mount points because inode numbers are unique only within a single filesystem. [src:man-inode] [src:posix-ln]

A **symbolic link** or **symlink** (`ln -s target alias`) creates a separate file with its own inode whose content is a path string pointing to the target. Unlike hard links, symlinks can cross different mounted filesystems and can point to directories, though deleting or moving the target leaves a **dangling** (broken) symlink behind. [src:posix-ln] [src:tlcl-files]

## Picture

```quarry-visual
caption: In this example, hard links app.log and app.bak share sample inode 48120, whereas symlink latest.log has its own sample inode 48125 storing the target path app.log. [src:man-inode]
alt: 'A left-to-right diagram: app.log and app.bak both point to sample Inode 48120 which points to Data blocks, while latest.log points to sample Inode 48125 (symlink) which references the path string app.log. [src:man-inode]'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart LR
        A[app.log] --> I1[Inode 48120]
        B[app.bak] --> I1
        I1 --> D[(Data blocks)]
        S[latest.log] --> I2[Inode 48125]
        I2 -.->|path string| A
    title: Hard links vs symbolic links
  alt: 'A left-to-right diagram: app.log and app.bak both point to sample Inode 48120 which points to Data blocks, while latest.log points to sample Inode 48125 (symlink) which references the path string app.log. [src:man-inode]'
```

![A left-to-right diagram: app.log and app.bak both point to sample Inode 48120 which points to Data blocks, while latest.log points to sample Inode 48125 (symlink) which references the path string app.log.](./assets/diagrams/inodes-hard-links-and-symlinks-picture-1.svg)

## Why it works

Every file path opened by a process resolves directory entries to an inode before the kernel checks permissions or reads data blocks. [src:man-inode] Separating metadata and data blocks from filenames lets operations such as renaming a file within one filesystem or switching a versioned symlink update directory entries without copying the underlying file data. [src:man-inode] [src:posix-ln]

## The rule

Use `ln -s` (symbolic links) for directories, cross-filesystem pointers, and versioned release paths, and reserve hard links (`ln`) for alternate names to a regular file within the same filesystem. [src:posix-ln] [src:man-inode]

## How to do it

1. Run `ls -li` or `stat filename` to view a file's inode number, link count, size, and timestamps. [src:man-inode]
2. Create a hard link on the same filesystem with `ln report.txt report-hard.txt` and confirm both share one inode number. [src:posix-ln]
3. Create a symbolic link with `ln -s /srv/releases/v2 /srv/current` and verify the `l` file type and arrow in `ls -l`. [src:posix-ln]
4. Resolve a symlink chain to its canonical absolute path with `readlink -f /srv/current`. [src:tlcl-files]
5. Check for dangling symlinks inside a folder with `find /etc -xtype l` after removing old targets so you can clean up broken links. [src:tlcl-files]

## Worked example

```quarry-example
- id: linux/architecture-files-and-streams/inodes-hard-links-and-symlinks/compare-hard-and-soft-links
  title: Compare inode numbers and survival after deleting the original name
  code: |-
    (
      WORK_DIR=$(mktemp -d) || exit 1
      cd "$WORK_DIR" || exit 1
      echo "v1" > data.txt
      ln data.txt hard.txt
      ln -s data.txt soft.txt
      ls -li data.txt hard.txt soft.txt
      rm data.txt
      cat hard.txt
      cat soft.txt
    )
  stdin: ""
  output: "48120 -rw-r--r-- 2 alex staff 3 Dec  9 09:00 data.txt\n48120 -rw-r--r-- 2 alex staff 3 Dec  9 09:00 hard.txt\n48125 lrwxrwxrwx 1 alex staff 8 Dec  9 09:00 soft.txt -> data.txt\nv1\ncat: soft.txt: No such file or directory\n"
  text: This subshell creates a temporary directory with `mktemp -d`, exits if `mktemp` or `cd` fails, and creates `data.txt`, hard link `hard.txt`, and symlink `soft.txt` inside it (inode numbers, owner, group, and timestamps vary by host). In this sample, `data.txt` and `hard.txt` share inode 48120 with link count 2, so `hard.txt` keeps reading `v1` after `rm data.txt`, while `soft.txt` has its own inode 48125 storing the string `data.txt` and fails to open once `data.txt` is removed. [src:man-inode] [src:posix-ln]
```

## Trace

```quarry-trace
caption: Trace link count, open file references, and block allocation when unlinking a file held open by a process (sample inode 91042) [src:man-inode]
columns:
- Event
- Link count / Open fds
- Inode and data blocks
rows:
- cells:
  - Daemon creates and opens `worker.log`
  - '`1` link / `1` open fd'
  - Allocated (sample inode 91042)
  text: Creating `worker.log` allocates an inode with link count 1, and opening it adds an active file descriptor held by the daemon. [src:man-inode]
- cells:
  - Daemon writes log data to `worker.log`
  - '`1` link / `1` open fd'
  - Data blocks allocated
  text: Data writes allocate blocks referenced by inode 91042 while the directory entry remains visible under `worker.log`. [src:man-inode]
- cells:
  - Operator runs `rm worker.log`
  - '`0` links / `1` open fd'
  - Still allocated (name removed)
  text: Unlinking removes the directory entry and drops the link count to 0, while the kernel keeps inode 91042 and its data blocks allocated as long as an open file descriptor or other reference (such as a memory mapping) remains. [src:man-inode]
- cells:
  - Daemon closes its fd (no other refs)
  - '`0` links / `0` open refs'
  - Inode and blocks freed
  text: Once the link count is 0 and no open file descriptors or other kernel references (such as memory mappings) remain on inode 91042, the kernel reclaims the inode and frees its data blocks. [src:man-inode]
```

## The trap

Relative symbolic links are resolved relative to the **symlink's own directory**, not your current working directory when you ran `ln -s`. Running `ln -s app.conf /etc/app/active.conf` from `/home/alex` makes `/etc/app/active.conf` look for `/etc/app/app.conf`, not `/home/alex/app.conf`. Use an absolute target path or `ln -sr` (GNU coreutils) when linking across directories. [src:posix-ln] [src:tlcl-files]

## Quick checks

```quarry-quick
- id: linux/architecture-files-and-streams/inodes-hard-links-and-symlinks/symlink-vs-hardlink-scope
  q: On a server where `/mnt/data` and `/srv` are separate mounted filesystems, a deploy script runs `ln /mnt/data/releases/v2 /srv/current` to point `/srv/current` at the directory `/mnt/data/releases/v2`, and `ln` fails. What two hard-link limits does that command violate, and which command creates the pointer instead?
  a: 'On Linux, hard links cannot target directories (keeping the directory tree acyclic) and cannot cross different filesystems (because inode numbers are unique only within one filesystem). Use a symbolic link instead: `ln -s /mnt/data/releases/v2 /srv/current`.'
  why: A symbolic link allocates its own inode storing the target path string `/mnt/data/releases/v2`, so it can reference a directory and span mount points.
  cite: man-inode
- id: linux/architecture-files-and-streams/inodes-hard-links-and-symlinks/deleted-open-file
  q: A running daemon opened `/var/log/huge.log` (link count 1) before you run `rm /var/log/huge.log` and keeps its file descriptor open. Why does `rm` remove the filename from `/var/log` while the file's data blocks remain allocated?
  a: Unlinking removes the directory entry and drops the inode's link count to 0, but the kernel keeps the inode and its data blocks allocated until every open file reference (such as the daemon's descriptor) is closed.
  why: Holding that open descriptor alone keeps the inode active in the kernel even with no directory entry left, so freeing the blocks requires having the daemon close its descriptor (such as via a log-reopen reload or daemon restart), provided no other open references remain.
  cite: man-inode
- id: linux/architecture-files-and-streams/inodes-hard-links-and-symlinks/relative-symlink-base
  q: When you create a relative symlink `/srv/bin/tool -> ../app/tool`, which directory is `..` resolved from?
  a: From `/srv/bin`, the directory containing the symlink itself.
  why: Stepping up one level (`..`) from `/srv/bin` reaches `/srv`, so `/srv/bin/tool` resolves to `/srv/app/tool`.
  cite: posix-ln
```
