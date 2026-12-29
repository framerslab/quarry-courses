---
id: ea778904-1c4e-529f-b5bf-e93a86d92f08
slug: permissions-umask-and-acls
title: Permissions, umask, and POSIX ACLs
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/users-permissions-and-access/permissions-umask-and-acls
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: posix-chmod
    publisher: The Open Group / IEEE
    title: IEEE Std 1003.1 (POSIX.1-2024) chmod and umask utilities
    url: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/chmod.html
    accessed: "2026-12-09"
    license: All rights reserved
  - id: man-acl
    publisher: Linux man-pages Project (man7.org)
    title: 'acl(5): Access Control Lists'
    url: https://man7.org/linux/man-pages/man5/acl.5.html
    accessed: "2026-12-09"
    license: Linux man-pages
  - id: arch-acl
    publisher: Arch Linux Project
    title: 'ArchWiki: Access Control Lists'
    url: https://wiki.archlinux.org/title/Access_Control_Lists
    accessed: "2026-12-09"
    license: GFDL 1.3
---

# Permissions, umask, and POSIX ACLs

## In plain words

Linux access control starts with nine **permission bits** (`r`, `w`, `x` for owner, group, and others) that behave differently on directories than on regular files, shaped at creation time by **umask**, and extendable per user or group through **POSIX Access Control Lists (ACLs)**. The kernel checks these bits against the calling process's UID and GIDs on every open or traverse. [src:posix-chmod] [src:man-acl]

On a regular file, `r` (4) reads bytes, `w` (2) edits bytes, and `x` (1) allows execution. On a **directory**, `r` lists filenames inside it, `w` creates or unlinks entries (allowing a user who also has traversal `x` on the directory to delete another user's file unless the sticky bit restricts removal), and `x` grants **traversal** (`cd` into it or access a known path beneath it). `chown user:group` changes ownership, and `chmod` updates modes symbolically or in octal (`755`, `644`, `600`). [src:posix-chmod]

When a program creates a file or directory inside a parent directory with no default ACL, the kernel masks off bits set in the process's **umask** from base modes `0666` (files, never executable by default) and `0777` (directories): a typical umask of `0022` produces `0644` files and `0755` directories. When the parent directory carries a default ACL, Linux inherits that ACL instead of applying `umask`, clearing any permissions absent from the requested mode. When three triads are too coarse, such as granting one extra user read access without creating a new group, `setfacl` attaches or modifies per-user or per-group POSIX ACL entries (indicated by a `+` in `ls -l`) and `getfacl` displays them. [src:man-acl] [src:arch-acl]

## Picture

```quarry-visual
caption: 'Octal modes sum r=4, w=2, x=1 per triad: 755 for scripts/dirs, 644 docs, 600 keys. [src:posix-chmod]'
alt: A bar chart comparing permission triad weights (Owner, Group, Others) for octal modes 755 (7, 5, 5), 644 (6, 4, 4), and 600 (6, 0, 0). [src:posix-chmod]
drawing:
  kind: vega_lite
  params:
    spec:
      title: Octal Triad Values by Mode
      data:
        values:
        - triad: Owner
          bits: 7
          mode: "755"
        - triad: Group
          bits: 5
          mode: "755"
        - triad: Others
          bits: 5
          mode: "755"
        - triad: Owner
          bits: 6
          mode: "644"
        - triad: Group
          bits: 4
          mode: "644"
        - triad: Others
          bits: 4
          mode: "644"
        - triad: Owner
          bits: 6
          mode: "600"
        - triad: Group
          bits: 0
          mode: "600"
        - triad: Others
          bits: 0
          mode: "600"
      mark: bar
      encoding:
        x:
          field: triad
          type: nominal
          sort: null
          title: Permission Triad
        "y":
          field: bits
          type: quantitative
          title: Octal Digit (0-7)
          scale:
            domain:
            - 0
            - 7
        color:
          field: mode
          type: nominal
        xOffset:
          field: mode
          type: nominal
  alt: A bar chart comparing permission triad weights (Owner, Group, Others) for octal modes 755 (7, 5, 5), 644 (6, 4, 4), and 600 (6, 0, 0). [src:posix-chmod]
```

![A bar chart comparing permission triad weights (Owner, Group, Others) for octal modes 755 (7, 5, 5), 644 (6, 4, 4), and 600 (6, 0, 0).](./assets/diagrams/permissions-umask-and-acls-picture-1.svg)

## Why it works

Understanding directory `x` and `w` semantics explains why a user with read access to `/srv/app/config.yml` receives `Permission denied` if `/srv/app` lacks `x`, and why deleting a file depends on write and execute permissions on its parent directory (absent a sticky bit), not write permission on the file itself. [src:posix-chmod] Process `umask` sets default creation bits across new files and directories, and POSIX ACLs attach explicit per-user or per-group entries without opening the `others` triad to world-writable `0777`. [src:man-acl]

## The rule

Compute new modes under `umask` with bitwise masking (`base & ~umask`, never decimal subtraction) unless a parent default ACL governs creation, give directories `x` to allow traversal, and use `setfacl -m` (or `setfacl -d -m` for inherited rules) when an extra user or group needs access. [src:posix-chmod] [src:man-acl]

## How to do it

1. Change owner and group together with `sudo chown -R www-data:www-data /var/www/site`. [src:posix-chmod]
2. Apply conditional execute bits recursively using capital `X`: `chmod -R u+rwX,go+rX,go-w /srv/docs` (sets `x` only on directories and files that already have an execute bit set). [src:posix-chmod]
3. Check your current mask with `umask` (or `umask -S` for symbolic view) and tighten private workspaces with `umask 0077`. [src:posix-chmod]
4. Grant a specific user read/execute access via ACL with `setfacl -m u:maya:rx /srv/reports` and verify with `getfacl /srv/reports`. [src:man-acl]
5. Set default inherited ACLs for future files inside a shared folder with `setfacl -d -m g:ops:rwX /srv/shared`. [src:arch-acl]

## Worked example

```quarry-example
- id: linux/users-permissions-and-access/permissions-umask-and-acls/umask-and-acl-demo
  title: Observe umask defaults and grant a per-user POSIX ACL
  code: |-
    umask 0022
    umask
    touch notes.txt && mkdir logs
    ls -ld notes.txt logs
    setfacl -m u:maya:r notes.txt
    ls -l notes.txt
    getfacl -c notes.txt
  stdin: ""
  output: "0022\ndrwxr-xr-x 2 alex staff 4096 Dec  9 09:40 logs\n-rw-r--r-- 1 alex staff    0 Dec  9 09:40 notes.txt\n-rw-r--r--+ 1 alex staff   0 Dec  9 09:40 notes.txt\nuser::rw-\nuser:maya:r--\ngroup::r--\nmask::r--\nother::r--\n"
  text: In a fresh directory with no inherited default ACL on an ACL-enabled filesystem where user `maya` exists, setting `umask 0022` creates `notes.txt` with mode `0644` (`0666 & ~0022`) and `logs` with mode `0755` (`0777 & ~0022`). After `setfacl`, `ls -l` appends `+` to the mode string to indicate extended ACL entries displayed by `getfacl` (owner, group, directory size, and timestamps reflect the sample host). [src:posix-chmod] [src:man-acl]
```

## Trace

```quarry-trace
caption: Compute effective file and directory modes across common umask values when the parent directory has no default ACL [src:posix-chmod]
columns:
- umask
- New file (from 0666)
- New dir (from 0777)
- Typical use
rows:
- cells:
  - '`0022`'
  - '`0644` (`rw-r--r--`)'
  - '`0755` (`rwxr-xr-x`)'
  - Standard multi-user default
  text: Clears write permission for group and others while keeping read access. [src:posix-chmod]
- cells:
  - '`0002`'
  - '`0664` (`rw-rw-r--`)'
  - '`0775` (`rwxrwxr-x`)'
  - User Private Groups (collaborative)
  text: Allows group members to edit shared files when paired with a shared directory group. [src:posix-chmod]
- cells:
  - '`0027`'
  - '`0640` (`rw-r-----`)'
  - '`0750` (`rwxr-x---`)'
  - Team-only service logs and configs
  text: Clears all access for others while letting group members read. [src:posix-chmod]
- cells:
  - '`0077`'
  - '`0600` (`rw-------`)'
  - '`0700` (`rwx------`)'
  - Private keys and sensitive backups
  text: Removes every bit for group and others so only the owner can read or traverse. [src:posix-chmod]
```

## The trap

Calculating new file permissions by plain decimal subtraction (subtracting the umask from `666`) breaks on odd umask digits. With `umask 0027`, `0666` has no execute bit to clear in the first place, so bitwise masking `0666 & ~0027` gives `0640`, NOT `639` (and with `umask 0111`, files receive `0666`, not `555`). Always apply bitwise AND-NOT (`base & ~umask`), and never run `chmod -R 644 dir/` because removing `x` from subdirectories locks everyone out of them; use `chmod -R u+rwX,go+rX` instead. [src:posix-chmod]

## Quick checks

```quarry-quick
- id: linux/users-permissions-and-access/permissions-umask-and-acls/directory-execute-bit
  q: A directory has mode `0644` (`drw-r--r--`) owned by `alex`. Why can `alex` list filenames with `ls` yet fail to `cd` into it or read a file inside?
  a: Traversing a directory or opening files inside it requires the execute (`x`) bit on the directory.
  why: On directories, `r` reads names only; `x` grants search/traversal permission to reach inodes beneath it.
  cite: posix-chmod
- id: linux/users-permissions-and-access/permissions-umask-and-acls/umask-bitwise-mask
  q: In a directory with no default ACL and process `umask 0037`, what octal permissions do a new regular file created with requested mode `0666` and a new directory created with requested mode `0777` receive?
  a: The file receives `0640` and the directory receives `0740`.
  why: Bitwise masking `base & ~0037` clears `w` and `x` (3) from group and `rwx` (7) from others against base `0666` for files (`0640`) and `0777` for directories (`0740`).
  cite: posix-chmod
- id: linux/users-permissions-and-access/permissions-umask-and-acls/acl-plus-sign
  q: For an ordinary unprivileged user `maya` who is neither `root` nor a member of group `finance` and opens `/srv/reports/q4.csv` directly, what clue in `-rw-r-----+ 1 root finance 4096 Dec 9 q4.csv` explains how she can read the file despite `---` for others, and which command displays the extra permission entries?
  a: The `+` after the nine mode bits indicates an extended POSIX ACL on `/srv/reports/q4.csv` that can grant `maya` (or another group she belongs to) read access despite `---` for others; run `getfacl /srv/reports/q4.csv` to display the exact ACL entries.
  why: Extended POSIX ACLs grant permissions to named users or additional groups independently of the `others` triad, so `ls -l` alone cannot show who has access when `+` is present.
  cite: man-acl
```
