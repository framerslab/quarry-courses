---
id: "0b8c3217-24d3-59bc-9b14-bcd0932ada34"
slug: users-groups-and-shadow-files
title: Users, groups, and shadow files
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/users-permissions-and-access/users-groups-and-shadow-files
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: man-passwd
    publisher: Linux man-pages Project (man7.org)
    title: 'passwd(5): password file'
    url: https://man7.org/linux/man-pages/man5/passwd.5.html
    accessed: "2026-12-09"
    license: Linux man-pages
  - id: man-shadow
    publisher: Linux man-pages Project (man7.org)
    title: 'shadow(5): shadowed password file'
    url: https://man7.org/linux/man-pages/man5/shadow.5.html
    accessed: "2026-12-09"
    license: Linux man-pages
  - id: debian-users
    publisher: Raphael Hertzog & Roland Mas / Debian Project
    title: 'The Debian Administrator''s Handbook: Managing Users and Groups'
    url: https://www.debian.org/doc/manuals/debian-handbook/
    accessed: "2026-12-09"
    license: GPLv2+ / CC BY-SA 3.0
---

# Users, groups, and shadow files

## In plain words

Linux enforces identity by numeric **UID** (User ID) and **GID** (Group ID), while user-space tools translate those numbers to names through `/etc/passwd` and `/etc/group`. Salted password hashes are stored separately in `/etc/shadow`, whose permissions restrict reads to `root` and the `shadow` group rather than world-readable `/etc/passwd`. [src:man-passwd] [src:man-shadow]

Each colon-separated line in `/etc/passwd` holds seven fields: username, placeholder `x` (signaling a shadow hash), UID, primary GID, comment (GECOS), home directory, and login shell. UID `0` is `root`, low UIDs (typically 1 to 999, depending on distribution) belong to non-interactive **system accounts** running daemons such as `www-data` with `/usr/sbin/nologin`, and UIDs from 1000 upward belong to human users. [src:man-passwd] [src:debian-users]

Every user has one primary group recorded in `/etc/passwd` plus zero or more supplementary groups listed in `/etc/group`. Storing each password as a **salted hash** in `/etc/shadow` means even identical passwords produce different stored strings, and `getent passwd alice` queries both local files and network directory services uniformly. [src:man-shadow] [src:debian-users]

## Picture

```quarry-visual
caption: A local password login using traditional account files resolves a UID from /etc/passwd, verifies /etc/shadow, and loads groups from /etc/group into the session. [src:man-passwd] [src:man-shadow]
alt: 'Four connected stages of a local password login using traditional account files: 1. Lookup reads /etc/passwd UID; 2. Verify checks /etc/shadow hash; 3. Groups loads /etc/group GIDs; 4. Session runs with the account''s UID, primary GID, and supplementary groups. [src:man-passwd] [src:man-shadow]'
drawing:
  kind: stage_tiles
  params:
    stages:
    - - "1. Lookup"
      - /etc/passwd UID
    - - "2. Verify"
      - /etc/shadow hash
    - - "3. Groups"
      - /etc/group GIDs
    - - "4. Session"
      - UID, GID, groups
  alt: 'Four connected stages of a local password login using traditional account files: 1. Lookup reads /etc/passwd UID; 2. Verify checks /etc/shadow hash; 3. Groups loads /etc/group GIDs; 4. Session runs with the account''s UID, primary GID, and supplementary groups. [src:man-passwd] [src:man-shadow]'
```

![Four connected stages of a local password login using traditional account files: 1. Lookup reads /etc/passwd UID; 2. Verify checks /etc/shadow hash; 3. Groups loads /etc/group GIDs; 4. Session runs with the account's UID, primary GID, and supplementary groups.](./assets/diagrams/users-groups-and-shadow-files-picture-1.svg)

## Why it works

Keeping account metadata in world-readable `/etc/passwd` lets unprivileged tools such as `ls -l` resolve numeric UIDs to usernames, while storing password hashes in `/etc/shadow` keeps them unreadable by ordinary local accounts. [src:man-shadow] Assigning each daemon a dedicated system UID with `/usr/sbin/nologin` confines the daemon's filesystem access to files owned by or granted to that UID and refuses interactive shell logins for that account. [src:debian-users]

## The rule

Manage accounts with `useradd`, `usermod -aG`, `passwd`, and `userdel` rather than hand-editing `/etc/passwd` or `/etc/shadow`, and always keep `-a` with `-G` when adding supplementary groups. [src:debian-users] [src:man-passwd]

## How to do it

1. Inspect your own active UID, primary GID, and supplementary groups with `id`. [src:debian-users]
2. Create a regular user with a home directory and Bash shell using `sudo useradd -m -s /bin/bash alice`, set a password with `sudo passwd alice`, and confirm the new account's UID and groups with `id alice`. [src:debian-users]
3. Append a user to an extra group without erasing existing memberships using `sudo usermod -aG docker alice`. [src:debian-users]
4. Look up account or group entries across local and network sources with `getent passwd alice` and `getent group sudo`. [src:man-passwd]
5. Disable password login for an account without deleting its files via `sudo usermod -L alice` (or `sudo passwd -l alice`), which locks the password field in `/etc/shadow` without blocking SSH keys or other non-password logins. [src:man-shadow]

## Worked example

```quarry-example
- id: linux/users-permissions-and-access/users-groups-and-shadow-files/create-and-inspect-user
  title: Create a user, append a supplementary group, and verify identity records
  code: |-
    sudo useradd -m -s /bin/bash maya
    sudo usermod -aG adm maya
    id maya
    getent passwd maya
    ls -l /etc/passwd /etc/shadow
  stdin: ""
  output: |
    uid=1002(maya) gid=1002(maya) groups=1002(maya),4(adm)
    maya:x:1002:1002::/home/maya:/bin/bash
    -rw-r--r-- 1 root root   2410 Dec  9 09:30 /etc/passwd
    -rw-r----- 1 root shadow 1320 Dec  9 09:30 /etc/shadow
  text: On a Debian or Ubuntu host where UID/GID 1002 is free and `adm` has GID 4, `id maya` reports UID 1002, primary GID 1002, and supplementary group `adm` (allocated numeric IDs, file sizes, timestamps, and `/etc/shadow` mode vary by host and distribution). In this sample, `/etc/passwd` is world-readable (`644`) with an `x` placeholder while `/etc/shadow` is `640` (`root:shadow`), restricting reads to `root` and the `shadow` group. [src:man-passwd] [src:man-shadow]
```

## Trace

```quarry-trace
caption: Decode the seven colon-separated fields of a `/etc/passwd` record [src:man-passwd]
columns:
- 'Field #'
- Value
- Meaning
rows:
- cells:
  - "1 and 2"
  - '`maya:x`'
  - Username `maya`; password field stored in `/etc/shadow`
  text: The `x` points authentication libraries to the account's password field in `/etc/shadow`, which can contain a salted hash or a marker that disables password authentication. [src:man-shadow]
- cells:
  - "3 and 4"
  - '`1002:1002`'
  - Numeric UID 1002 and primary GID 1002
  text: Processes carry user and group credentials; new files normally take the creator's filesystem UID, while their GID comes from the creator's filesystem GID or the parent directory when SGID is set. [src:man-passwd] [src:debian-users]
- cells:
  - "5"
  - '`(empty)`'
  - Optional comment / full name (GECOS)
  text: Informational account comment field; it may be left blank or set with `-c`. [src:man-passwd]
- cells:
  - "6 and 7"
  - '`/home/maya:/bin/bash`'
  - Home directory and interactive login shell
  text: Service accounts may set field 7 to `/usr/sbin/nologin` (or another non-interactive shell, depending on the account and distribution) to refuse interactive shell logins. [src:man-passwd]
```

## The trap

Running `sudo usermod -G docker alice` **without `-a` (append)** replaces `alice`'s entire supplementary group list with only `docker`, silently stripping her from `sudo` or `adm`. Even after adding a group properly, an already logged-in user must open a new login session (or start a new shell with `newgrp docker`) for the new membership to take effect. [src:debian-users]

## Quick checks

```quarry-quick
- id: linux/users-permissions-and-access/users-groups-and-shadow-files/usermod-append-flag
  q: Why does `getent passwd alice` find an account on a domain-joined host when `grep '^alice:' /etc/passwd` returns nothing?
  a: '`getent` queries the configured Name Service Switch databases, covering both local files and network directory services rather than `/etc/passwd` alone.'
  why: On hosts backed by LDAP or other directory services, account records live outside local `/etc/passwd` while remaining queryable through `getent`.
  cite: man-passwd
- id: linux/users-permissions-and-access/users-groups-and-shadow-files/why-shadow-separate
  q: After you run `sudo usermod -L maya` on a host where `maya` already has working SSH key authentication and an unexpired account, what does `usermod -L` change for her local password login, her SSH key login, and `/home/maya`?
  a: Her local password login is locked in `/etc/shadow`, `usermod -L` does not block SSH key login (which remains usable if server account checks permit it), and `/home/maya` is unchanged.
  why: '`usermod -L` modifies only the password field in `/etc/shadow` rather than removing authorized keys, expiring the account, or deleting the home directory.'
  cite: man-shadow
- id: linux/users-permissions-and-access/users-groups-and-shadow-files/nologin-shell
  q: On a host using local `/etc/passwd` files without a name-service cache, an administrator accidentally changes `/etc/passwd` from mode `644` to `600` (readable only by `root`). When an unprivileged user runs `ls -l /home`, what appears in the owner column instead of usernames, and why?
  a: Numeric UIDs appear instead of usernames because file metadata stores numeric UIDs and unprivileged tools cannot read `/etc/passwd` to map them to names.
  why: User-space utilities translate inode UIDs through `/etc/passwd`, which stays world-readable while restricted `/etc/shadow` holds password hashes.
  cite: man-passwd
```
