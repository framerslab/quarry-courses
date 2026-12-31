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
  - id: man-symlink
    publisher: Linux man-pages Project (man7.org)
    title: 'symlink(7): symbolic link handling'
    url: https://man7.org/linux/man-pages/man7/symlink.7.html
    accessed: "2026-12-24"
    license: BSD-4-Clause-UC
  - id: man-link
    publisher: Linux man-pages Project (man7.org)
    title: 'link(2): make a new name for a file'
    url: https://man7.org/linux/man-pages/man2/link.2.html
    accessed: "2026-12-24"
    license: Linux-man-pages-copyleft
  - id: kernel-ext2
    publisher: The Linux Kernel documentation
    title: The Second Extended Filesystem
    url: https://docs.kernel.org/filesystems/ext2.html#inodes
    accessed: "2026-12-24"
    license: GPL-2.0
    section: Inodes
  - id: kernel-vfs
    publisher: The Linux Kernel documentation
    title: Overview of the Linux Virtual File System
    url: https://docs.kernel.org/filesystems/vfs.html
    accessed: "2026-12-24"
    license: GPL-2.0
  - id: posix-link
    publisher: The Open Group / IEEE
    title: 'IEEE Std 1003.1 (POSIX.1-2024) link(): hard link one file to another file'
    url: https://pubs.opengroup.org/onlinepubs/9799919799/functions/link.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: posix-unlink
    publisher: The Open Group / IEEE
    title: 'IEEE Std 1003.1 (POSIX.1-2024) unlink(): remove a directory entry'
    url: https://pubs.opengroup.org/onlinepubs/9799919799/functions/unlink.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: posix-ls
    publisher: The Open Group / IEEE
    title: 'IEEE Std 1003.1 (POSIX.1-2024) ls: list directory contents'
    url: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/ls.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: gnu-coreutils-ln
    publisher: GNU Project / Free Software Foundation
    title: 'GNU Coreutils manual: ln: Make links between files'
    url: https://www.gnu.org/software/coreutils/manual/coreutils.html#ln-invocation
    accessed: "2026-12-24"
    license: GFDL 1.3
    section: ln invocation
  - id: gnu-coreutils-mv
    publisher: GNU Project / Free Software Foundation
    title: 'GNU Coreutils manual: mv: Move (rename) files'
    url: https://www.gnu.org/software/coreutils/manual/coreutils.html#mv-invocation
    accessed: "2026-12-24"
    license: GFDL 1.3
    section: mv invocation
  - id: gnu-coreutils-readlink
    publisher: GNU Project / Free Software Foundation
    title: 'GNU Coreutils manual: readlink: Print value of a symlink or canonical file name'
    url: https://www.gnu.org/software/coreutils/manual/coreutils.html#readlink-invocation
    accessed: "2026-12-24"
    license: GFDL 1.3
    section: readlink invocation
  - id: man-stat
    publisher: GNU Coreutils (man7.org)
    title: 'stat(1): display file or file system status'
    url: https://man7.org/linux/man-pages/man1/stat.1.html
    accessed: "2026-12-24"
    license: GPLv3+
  - id: man-find
    publisher: GNU Findutils (man7.org)
    title: 'find(1): search for files in a directory hierarchy'
    url: https://man7.org/linux/man-pages/man1/find.1.html
    accessed: "2026-12-24"
    license: GPLv3+
---

# Inodes, hard links, and symlinks

## In plain words

On common Linux filesystems, an **inode** is the metadata structure that holds a file's owner, permissions, size, timestamps, link count, and pointers to its data blocks. The name is kept in a directory, a lookup table that maps readable filenames to inode numbers, which explains how **hard links**, **symbolic links**, and file deletion actually work. [src:kernel-ext2] [src:man-inode]

A **hard link** (`ln target alias`) adds a second directory entry pointing to the exact same inode number on the same filesystem, incrementing the inode's link count by one. [src:posix-link] [src:man-symlink] Because both names share one inode, writing in place through either path (such as with `>>`) changes the same data, although an editor that saves by replacing the file gives that one name a new inode. Removing one name with `rm` only decrements the link count; the kernel frees the data blocks only when the link count reaches zero and no process keeps the file open. [src:man-symlink] [src:posix-unlink] Linux filesystems forbid hard links to directories to keep the directory tree acyclic, and a hard link cannot lead from one filesystem to another, because an inode number has a meaning only within its own filesystem. [src:man-symlink] [src:man-link]

A **symbolic link** or **symlink** (`ln -s target alias`) creates a separate file with its own inode whose content is a path string pointing to the target. Unlike hard links, symlinks can cross different mounted filesystems and can point to directories, but when the target is deleted or moved so that the stored path leads nowhere, the symlink is left **dangling** (broken). [src:man-symlink] [src:kernel-ext2] [src:posix-ln]

## Picture

```quarry-visual
caption: In this example, hard links app.log and app.bak share sample inode 48120, whereas symlink latest.log has its own sample inode 48125 storing the target path app.log.
alt: 'A left-to-right diagram: app.log and app.bak both point to sample Inode 48120 which points to Data blocks, while latest.log points to sample Inode 48125 (symlink) which references the path string app.log.'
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
  alt: 'A left-to-right diagram: app.log and app.bak both point to sample Inode 48120 which points to Data blocks, while latest.log points to sample Inode 48125 (symlink) which references the path string app.log.'
```

![A left-to-right diagram: app.log and app.bak both point to sample Inode 48120 which points to Data blocks, while latest.log points to sample Inode 48125 (symlink) which references the path string app.log.](./assets/diagrams/inodes-hard-links-and-symlinks-picture-1.svg)

## Why it works

When a process opens a file path, the kernel follows directory entries to the file's inode, and the inode leads to the data blocks. [src:kernel-vfs] [src:kernel-ext2] Separating metadata and data blocks from filenames lets operations such as renaming a file within one filesystem or switching a versioned symlink update directory entries without copying the underlying file data. [src:kernel-ext2] [src:gnu-coreutils-mv] [src:man-symlink]

## The rule

Use `ln -s` (symbolic links) for directories, cross-filesystem pointers, and versioned release paths, and reserve hard links (`ln`) for alternate names to a regular file within the same filesystem. [src:man-symlink] [src:posix-ln]

## How to do it

1. Run `ls -li` to view a file's inode number, link count, and size, or `stat filename` to view its timestamps too. [src:posix-ls] [src:man-stat]
2. In a new practice directory, create a file with `echo draft > report.txt`, add a hard link with `ln report.txt report-hard.txt`, and confirm with `ls -li` that both names share one inode number. [src:posix-ln] [src:man-symlink]
3. In the same directory, run `mkdir -p releases/v2` and `ln -s releases/v2 current`, then find the `l` file type and arrow in `ls -l`. If `current` were already a directory or a link to one, `ln` would put the new link inside that directory. [src:posix-ln] [src:posix-ls]
4. Resolve a symlink chain to its canonical absolute path with `readlink -f current`. [src:gnu-coreutils-readlink]
5. Break the link on purpose: run `rm -r releases`, then `find . -xtype l`. It lists `./current`, because the path stored in the link leads nowhere. [src:man-find]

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
  text: This subshell creates a temporary directory with `mktemp -d`, exits if `mktemp` or `cd` fails, and creates `data.txt`, hard link `hard.txt`, and symlink `soft.txt` inside it (inode numbers, owner, group, and timestamps vary by host). In this sample, `data.txt` and `hard.txt` share inode 48120 with link count 2, so `hard.txt` keeps reading `v1` after `rm data.txt`, while `soft.txt` has its own inode 48125 storing the string `data.txt` and fails to open once `data.txt` is removed.
```

## Trace

```quarry-trace
caption: Trace link count, open file references, and block allocation when unlinking a file held open by a process (sample inode 91042)
columns:
- Event
- Link count / Open fds
- Inode and data blocks
rows:
- cells:
  - Daemon creates and opens `worker.log`
  - '`1` link / `1` open fd'
  - Allocated (sample inode 91042)
  text: Creating `worker.log` allocates an inode with link count 1, and opening it adds an active file descriptor held by the daemon. [src:man-inode] [src:kernel-vfs]
- cells:
  - Daemon writes log data to `worker.log`
  - '`1` link / `1` open fd'
  - Data blocks allocated
  text: Data writes allocate blocks referenced by inode 91042 while the directory entry remains visible under `worker.log`. [src:kernel-ext2]
- cells:
  - Operator runs `rm worker.log`
  - '`0` links / `1` open fd'
  - Still allocated (name removed)
  text: Unlinking removes the directory entry and drops the link count to 0, while the kernel keeps inode 91042 and its data blocks allocated as long as an open file descriptor or other reference (such as a memory mapping) remains. [src:posix-unlink]
- cells:
  - Daemon closes its fd (no other refs)
  - '`0` links / `0` open refs'
  - Inode and blocks freed
  text: Once the link count is 0 and no open file descriptors or other kernel references (such as memory mappings) remain on inode 91042, the kernel reclaims the inode and frees its data blocks. [src:posix-unlink]
```

## The trap

Relative symbolic links are resolved relative to the **symlink's own directory**, not your current working directory when you ran `ln -s`. Running `ln -s app.conf /etc/app/active.conf` from `/home/alex` makes `/etc/app/active.conf` look for `/etc/app/app.conf`, not `/home/alex/app.conf`. Use an absolute target path or `ln -sr` (GNU coreutils) when linking across directories. [src:gnu-coreutils-ln]

## Quick checks

```quarry-quick
- id: linux/architecture-files-and-streams/inodes-hard-links-and-symlinks/symlink-vs-hardlink-scope
  q: On a server where `/mnt/data` and `/srv` are separate mounted filesystems and `/srv/current` does not exist, a deploy script runs `ln /mnt/data/releases/v2 /srv/current` to point `/srv/current` at the directory `/mnt/data/releases/v2`, and `ln` fails. What two hard-link limits does that command violate, and which command creates the pointer instead?
  a: 'On Linux, hard links cannot target directories (keeping the directory tree acyclic) and cannot cross different filesystems (because inode numbers are unique only within one filesystem). Use a symbolic link instead: `ln -s /mnt/data/releases/v2 /srv/current`.'
  why: A symbolic link allocates its own inode storing the target path string `/mnt/data/releases/v2`, so it can reference a directory and span mount points.
  cite: man-symlink
- id: linux/architecture-files-and-streams/inodes-hard-links-and-symlinks/deleted-open-file
  q: A running daemon opened `/var/log/huge.log` (link count 1) before you run `rm /var/log/huge.log` and keeps its file descriptor open. Why does `rm` remove the filename from `/var/log` while the file's data blocks remain allocated?
  a: Unlinking removes the directory entry and drops the inode's link count to 0, but the kernel keeps the inode and its data blocks allocated until every open file reference (such as the daemon's descriptor) is closed.
  why: Holding that open descriptor alone keeps the inode active in the kernel even with no directory entry left, so freeing the blocks requires having the daemon close its descriptor (such as via a log-reopen reload or daemon restart), provided no other open references remain.
  cite: posix-unlink
- id: linux/architecture-files-and-streams/inodes-hard-links-and-symlinks/relative-symlink-base
  q: When you create a relative symlink `/srv/bin/tool -> ../app/tool`, which directory is `..` resolved from?
  a: From `/srv/bin`, the directory containing the symlink itself.
  why: Stepping up one level (`..`) from `/srv/bin` reaches `/srv`, so `/srv/bin/tool` resolves to `/srv/app/tool`.
  cite: gnu-coreutils-ln
```
