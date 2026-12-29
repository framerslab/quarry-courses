---
id: "1bca59c1-40a8-5041-8aff-3317f4a74c2b"
slug: overview
title: Branching, merging, and collaboration
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: git-and-command-line/branching-merging-and-collaboration
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - branches-head-tags-and-merging
  - resolving-merge-conflicts
  - remotes-forks-and-pull-requests
  - rebasing-and-cherry-picking-safely
---

# Branching, merging, and collaboration

## The story

Create and switch branches, tag releases, resolve merge conflicts, synchronize work through remotes, forks, and pull requests, and replay local commits with rebase and cherry-pick.

## Vocabulary

```quarry-vocab
- id: branch
  term: branch
  plain: A movable named pointer to a single commit that advances automatically as you record new commits on it.
- id: head-pointer
  term: HEAD
  plain: Git's pointer to the currently checked-out branch, or directly to a commit hash when in detached HEAD state.
- id: fast-forward-merge
  term: fast-forward merge
  plain: A merge where the receiving branch has no new commits since divergence, so Git moves its pointer forward to the merged branch tip.
- id: three-way-merge
  term: three-way merge
  plain: A merge that combines two diverged branch tips against their common ancestor and records a merge commit with two parents.
- id: annotated-tag
  term: annotated tag
  plain: A standalone release object in Git recording the tagger, date, release message, and exact commit hash.
- id: merge-conflict
  term: merge conflict
  plain: A pause during a merge or rebase when two branches edit overlapping lines or one edits a file the other deleted.
- id: remote-tracking-branch
  term: remote-tracking branch
  plain: A read-only local reference such as origin/main recording where a branch pointed on a remote during the last fetch.
- id: rebase
  term: rebase
  plain: Replaying a sequence of local commits onto a new base commit, creating new commits with new hashes.
```
