---
id: "3571bdf7-0409-5e45-9e16-3198140d75bf"
slug: special-bits-sudo-and-pam
title: SUID, SGID, sticky bit, sudo, PAM
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/users-permissions-and-access/special-bits-sudo-and-pam
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: man-chmod
    publisher: Linux man-pages Project (man7.org)
    title: 'chmod(1) and inode(7): special file mode bits'
    url: https://man7.org/linux/man-pages/man7/inode.7.html
    accessed: "2026-12-09"
    license: Linux man-pages
  - id: man-sudoers
    publisher: Sudo Project
    title: 'sudoers(5) Manual: default sudo security policy plugin'
    url: https://www.sudo.ws/docs/man/sudoers.man/
    accessed: "2026-12-09"
    license: ISC
  - id: man-pam
    publisher: Linux man-pages Project (man7.org)
    title: 'pam(8): Pluggable Authentication Modules for Linux'
    url: https://man7.org/linux/man-pages/man8/pam.8.html
    accessed: "2026-12-09"
    license: Linux man-pages
---

# SUID, SGID, sticky bit, sudo, PAM

## In plain words

Beyond the nine `rwx` bits, Linux provides three **special mode bits** (**SUID** `4000`, **SGID** `2000`, and the **sticky bit** `1000`), alongside **sudo** for scoped privilege elevation and **PAM** (Pluggable Authentication Modules) for modular authentication and authorization stacks. These mechanisms run specific executables under their owner's UID, propagate directory group ownership, restrict deletion in shared directories, and authorize individual commands through `sudo` without distributing the root password. [src:man-chmod] [src:man-sudoers]

**SUID** (`u+s`) on an executable runs the process with the file owner's effective UID, which is how `/usr/bin/passwd` updates root-owned `/etc/shadow` when invoked by an unprivileged caller. **SGID** (`g+s`) on a directory causes new files and subdirectories created inside it to inherit the directory's group rather than the creator's primary group, and new subdirectories also inherit the SGID bit. The **sticky bit** (`+t`) on a shared writable directory such as `/tmp` (`1777`, displayed as `drwxrwxrwt`) allows users with write permission to create entries while permitting only the entry's owner, the directory's owner, or a suitably privileged process such as `root` to delete or rename them, subject to the usual permission checks. [src:man-chmod]

For administrative tasks, **sudo** grants scoped root or target-user privileges according to `/etc/sudoers` and drop-in files in `/etc/sudoers.d/`, logging invocations according to its configured logging policy. Behind `login`, `sshd`, `passwd`, and `sudo` sits **PAM** (`/etc/pam.d/`), which chains authentication (`auth`), account checks (`account`), password policy (`password`), and session setup (`session`) modules without recompiling applications. [src:man-sudoers] [src:man-pam]

## Picture

```quarry-visual
caption: 'Special mode bits act differently on files versus directories: executing an eligible SUID or SGID binary sets the process''s effective UID (eUID) or GID (eGID) to the file''s owner or group, while the sticky bit on a directory such as /tmp restricts unlinking or renaming entries to the entry owner, directory owner, or a suitably privileged process. [src:man-chmod]'
alt: 'A three-column table comparing SUID (4000: File owner eUID on an eligible binary, Ignored on a directory), SGID (2000: File group eGID on an eligible binary, Inherit group on a directory), and Sticky (1000: Ignored on a file, Limit unlink on a directory), highlighting the Sticky row where only the entry owner, the directory owner, or a suitably privileged process may remove or rename an entry, subject to the usual permission checks. [src:man-chmod]'
drawing:
  kind: value_rows
  params:
    headings:
    - Bit (Octal)
    - On File
    - On Directory
    rows:
    - - SUID (4000)
      - File owner eUID
      - Ignored
    - - SGID (2000)
      - File group eGID
      - Inherit group
    - - Sticky (1000)
      - Ignored
      - Limit unlink
    focus:
    - 3
  alt: 'A three-column table comparing SUID (4000: File owner eUID on an eligible binary, Ignored on a directory), SGID (2000: File group eGID on an eligible binary, Inherit group on a directory), and Sticky (1000: Ignored on a file, Limit unlink on a directory), highlighting the Sticky row where only the entry owner, the directory owner, or a suitably privileged process may remove or rename an entry, subject to the usual permission checks. [src:man-chmod]'
```

![A three-column table comparing SUID (4000: File owner eUID on an eligible binary, Ignored on a directory), SGID (2000: File group eGID on an eligible binary, Inherit group on a directory), and Sticky (1000: Ignored on a file, Limit unlink on a directory), highlighting the Sticky row where only the entry owner, the directory owner, or a suitably privileged process may remove or rename an entry, subject to the usual permission checks.](./assets/diagrams/special-bits-sudo-and-pam-picture-1.svg)

## Why it works

Without the sticky bit on `/tmp`, write permission on the directory lets any local user unlink or rename another user's entries in `/tmp`. [src:man-chmod] Configuring per-user `sudo` rules records the invoking user and command in `sudo`'s configured log and can limit an account to a single command path such as reloading `nginx`. [src:man-sudoers]

## The rule

Edit sudo rules through `visudo` (or `visudo -f /etc/sudoers.d/name`), which locks the file against concurrent edits and checks syntax before installing changes (prompting on syntax errors unless explicitly overridden), grant the narrowest command path needed, and audit SUID binaries. [src:man-sudoers] [src:man-chmod]

## How to do it

1. Inspect SUID and sticky bits on system paths with `ls -ld /tmp /usr/bin/passwd` (lowercase `s`/`t` means `x` is also set; uppercase `S`/`T` means `x` is missing). [src:man-chmod]
2. Create a shared team folder with SGID group inheritance: `sudo mkdir /srv/team && sudo chgrp devs /srv/team && sudo chmod 2775 /srv/team`. [src:man-chmod]
3. Check which commands your own account is allowed to run via `sudo -l`. [src:man-sudoers]
4. Edit a scoped drop-in file with `sudo visudo -f /etc/sudoers.d/deploy` (mode `0440`), leaving `/etc/sudoers` unchanged. [src:man-sudoers]
5. Inspect how a service authenticates users by reading its PAM stack in `/etc/pam.d/sudo` or `/etc/pam.d/sshd`. [src:man-pam]

## Worked example

```quarry-example
- id: linux/users-permissions-and-access/special-bits-sudo-and-pam/check-special-bits-and-sudo
  title: Inspect SUID, sticky bit, and a scoped sudoers drop-in policy
  code: |-
    ls -ld /tmp /usr/bin/passwd
    sudo cat /etc/sudoers.d/web-reload
    sudo -l -U deploy
  stdin: ""
  output: |
    drwxrwxrwt 12 root root  4096 Dec  9 09:45 /tmp
    -rwsr-xr-x  1 root root 68208 Apr 10  2024 /usr/bin/passwd
    deploy ALL=(root) /usr/bin/systemctl reload nginx
    User deploy may run the following commands on host1:
        (root) /usr/bin/systemctl reload nginx
  text: On this sample host (sizes, timestamps, and hostname vary by system), `/tmp` displays `t` (`1777`) restricting removal or renaming to the entry owner, directory owner, or a suitably privileged process, `/usr/bin/passwd` displays `s` (`4755`) so it runs with root's effective UID to update `/etc/shadow`, and `sudo cat` plus `sudo -l -U deploy` (both requiring sufficient privileges) show that `deploy` is authorized only for `/usr/bin/systemctl reload nginx`. [src:man-chmod] [src:man-sudoers]
```

## Trace

```quarry-trace
caption: Read special-bit mode strings in `ls -l` output [src:man-chmod]
columns:
- Mode string
- Octal
- Meaning
rows:
- cells:
  - '`-rwsr-xr-x`'
  - '`4755`'
  - SUID + owner execute set (lowercase `s`)
  text: Executing the binary sets the process's effective UID to the file owner's UID when Linux honors SUID, as used by utilities like `passwd` and `sudo`. [src:man-chmod]
- cells:
  - '`drwxrwsr-x`'
  - '`2775`'
  - SGID + group execute on directory
  text: Lowercase `s` in the group execute slot (character 7 of `drwxrwsr-x`) confirms both SGID (`2000`) and group traversal (`g+x`) are enabled; uppercase `S` indicates SGID without group execute. [src:man-chmod]
- cells:
  - '`drwxrwxrwt`'
  - '`1777`'
  - Sticky bit + world writable directory
  text: Lowercase `t` in the final slot (character 10 of `drwxrwxrwt`) shows that both the sticky bit (`1000`) and world traversal (`o+x`) are set; uppercase `T` means the sticky bit is set without `o+x`. [src:man-chmod]
- cells:
  - '`-rwSr-xr-x`'
  - '`4655`'
  - SUID set WITHOUT owner execute (uppercase `S`)
  text: Uppercase `S` or `T` warns that the underlying `x` bit is off, usually a misconfiguration. [src:man-chmod]
```

## The trap

Editing `/etc/sudoers` directly with `nano` or `vim` can introduce a syntax error that breaks `sudo` for every administrator, locking you out of root access on a remote server. Keep an already-open root shell when editing `/etc/pam.d/` or `sudoers` (since even a syntactically valid policy mistake can block elevation or logins), and never grant `sudo` access to interactive editors or pagers like `vim` or `less` unless you intend full shell access as the configured target user (such as `root`, since both can spawn shells). [src:man-sudoers] [src:man-pam]

## Quick checks

```quarry-quick
- id: linux/users-permissions-and-access/special-bits-sudo-and-pam/sticky-bit-purpose
  q: A shared dropbox `/srv/uploads` owned by `ops` has mode `1777`, and `alice` creates `report.csv` inside it. Who can remove or rename `report.csv`?
  a: Only `alice` (the entry owner), `ops` (the directory owner), or a suitably privileged process such as `root`, subject to the usual permission checks.
  why: With the sticky bit (`1000`) set on `/srv/uploads`, ordinary write permission on the directory does not allow another user such as `bob` to unlink or rename `alice`'s entry.
  cite: man-chmod
- id: linux/users-permissions-and-access/special-bits-sudo-and-pam/sgid-shared-dir
  q: Directory `/var/shared/docs` has group `editors` and mode `2775`. When `maya` (primary group `maya`) creates a file `notes.md` and a subdirectory `drafts/` inside it, what group and special bit do they receive?
  a: Both `notes.md` and `drafts/` inherit group `editors`, and the new subdirectory `drafts/` also inherits the SGID bit (`2000`).
  why: SGID on a directory propagates its group to new entries and sets SGID on new subdirectories so nested folders continue inheriting group `editors`.
  cite: man-chmod
- id: linux/users-permissions-and-access/special-bits-sudo-and-pam/why-visudo
  q: After saving a syntax typo directly into `/etc/sudoers` with `vim` on a remote server, administrators can no longer run `sudo`. How would editing through `visudo` have prevented that failure, and why does `visudo` alone still not remove the need to keep an already-open root shell?
  a: '`visudo` locks `/etc/sudoers` against concurrent edits and checks syntax before installing changes (prompting on syntax errors unless explicitly overridden), stopping typos from going live. An already-open root shell is still needed because a syntactically valid policy mistake can still block elevation.'
  why: Syntax checking catches malformed lines before `sudo` reads them, while an open root shell preserves recovery access if a valid rule accidentally removes administrative privileges.
  cite: man-sudoers
```
