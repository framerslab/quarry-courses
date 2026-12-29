---
id: a6dcde08-c5ba-5718-b4b2-b5f85d2b11c3
slug: overview
title: Users, permissions, and access
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/users-permissions-and-access
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - users-groups-and-shadow-files
  - permissions-umask-and-acls
  - special-bits-sudo-and-pam
---

# Users, permissions, and access

## The story

Manage Linux user and group databases, compute file and directory permissions with chmod, chown, umask, and POSIX ACLs, and configure SUID, SGID, sticky bits, PAM stacks, and scoped sudo rules.

## Vocabulary

```quarry-vocab
- id: uid-gid
  term: UID and GID
  plain: Numeric user and group identifiers the Linux kernel checks for every permission decision; UID 0 always belongs to root.
- id: shadow-file
  term: /etc/shadow
  plain: The restricted system file storing salted password hashes and password-aging rules, unreadable by ordinary users.
- id: umask
  term: umask
  plain: A per-process permission mask whose bits are cleared from default permissions (0666 for files, 0777 for directories) when new entries are created.
- id: acl
  term: POSIX ACL
  plain: An Access Control List attached to a file or directory that grants or restricts permissions for specific extra users or groups beyond owner, group, and others.
- id: sudoers
  term: sudoers policy
  plain: The rule set in /etc/sudoers and /etc/sudoers.d/ defining which users may run specific commands with elevated privileges.
```
