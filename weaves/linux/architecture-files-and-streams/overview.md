---
id: cd8c806d-4231-51ce-a271-9f2fccd132c0
slug: overview
title: Architecture, files, and streams
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/architecture-files-and-streams
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - kernel-userspace-and-fhs
  - inodes-hard-links-and-symlinks
  - finding-files-and-reading-manuals
  - streams-pipes-tee-and-xargs
---

# Architecture, files, and streams

## The story

Separate the Linux kernel from user-space utilities, map the Filesystem Hierarchy Standard, trace how inodes distinguish hard links from symlinks, locate files with find and locate, read numbered man pages, and route standard streams with pipes, tee, and xargs.

## Vocabulary

```quarry-vocab
- id: kernel
  term: kernel
  plain: The privileged core of the operating system that manages CPU scheduling, virtual memory, hardware devices, and filesystems.
- id: user-space
  term: user space
  plain: The unprivileged memory region where shells, daemons, and applications run and request services from the kernel through system calls.
- id: fhs
  term: Filesystem Hierarchy Standard
  plain: The layout specification that defines standard roles for top-level Linux directories such as /etc, /var, /usr, /dev, and /proc.
- id: inode
  term: inode
  plain: A filesystem metadata record storing a file's owner, permissions, timestamps, link count, and pointers to its data blocks. A directory maps the filename to it.
- id: file-descriptor
  term: file descriptor
  plain: A non-negative integer handle a process uses for open I/O channels, starting with 0 (stdin), 1 (stdout), and 2 (stderr).
```
