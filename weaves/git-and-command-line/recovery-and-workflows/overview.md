---
id: "9170a94c-130b-5fda-9644-d08515053630"
slug: overview
title: Recovery and workflows
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: git-and-command-line/recovery-and-workflows
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - restore-revert-reset-and-stash
  - reflog-recovery-and-git-bisect
---

# Recovery and workflows

## The story

Choose the right undo command for uncommitted edits, local commits, and shared history, shelve half-finished changes with stash, rescue lost commits from the reflog, and isolate regressions with git bisect.

## Vocabulary

```quarry-vocab
- id: git-restore
  term: git restore
  plain: The modern Git command that discards uncommitted working-tree edits or unstages files from the staging area.
- id: git-revert
  term: git revert
  plain: A Git command that records a new commit containing the inverse patch of an earlier commit while leaving existing commits unchanged.
- id: git-reset
  term: git reset
  plain: A local history command that moves the current branch pointer to another commit, optionally updating the staging area and working tree.
- id: stash
  term: stash
  plain: A temporary local stack in Git that saves uncommitted edits and resets tracked working-tree files to `HEAD` until `git stash pop` or `git stash apply` restores them.
- id: reflog
  term: reflog
  plain: Git's local log of recent `HEAD` and branch pointer positions, recording each commit hash that those references pointed to.
- id: git-bisect
  term: git bisect
  plain: A Git debugging command that runs binary search between a known good commit and a bad commit to pinpoint a regression.
```
