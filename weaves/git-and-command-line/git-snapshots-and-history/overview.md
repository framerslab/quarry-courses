---
id: dbbe8d66-93ae-58b5-b3c5-78b6619778f1
slug: overview
title: Git snapshots and history
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: git-and-command-line/git-snapshots-and-history
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - git-config-ssh-keys-and-commits
  - reading-diffs-logs-and-gitignore
---

# Git snapshots and history

## The story

Configure Git and SSH keys, record project snapshots across the working tree and staging area, read diffs and commit logs, and list untracked path patterns in .gitignore.

## Vocabulary

```quarry-vocab
- id: repository
  term: repository
  plain: The .git database storing every committed project snapshot, branch pointer, and history metadata.
- id: staging-area
  term: staging area
  plain: The index file between your working tree and repository where you assemble the exact changes for the next commit.
- id: commit
  term: commit
  plain: An immutable snapshot of the staged project tree stored with its author, timestamp, and message, and linked to any parent commits.
- id: ssh-key-pair
  term: SSH key pair
  plain: A public key uploaded to a Git host and a matching private key stored locally on disk for SSH key-based authentication.
- id: gitignore
  term: ".gitignore"
  plain: A repository file listing path patterns that Git excludes from untracked listings and from `git add .`, applying only to files not already tracked in the index.
```
