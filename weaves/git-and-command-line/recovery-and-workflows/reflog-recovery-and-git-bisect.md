---
id: "93450638-e758-512f-ac1e-f6172c83e1d3"
slug: reflog-recovery-and-git-bisect
title: Recover with reflog and git bisect
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: git-and-command-line/recovery-and-workflows/reflog-recovery-and-git-bisect
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pro-git-recovery
    publisher: Scott Chacon & Ben Straub / Git Project
    title: 'Pro Git (2nd ed.): Maintenance and Data Recovery'
    url: https://git-scm.com/book/en/v2/Git-Internals-Maintenance-and-Data-Recovery
    accessed: "2026-12-09"
    license: CC BY-NC-SA 3.0
  - id: pro-git-bisect
    publisher: Scott Chacon & Ben Straub / Git Project
    title: 'Pro Git (2nd ed.): Debugging with Git'
    url: https://git-scm.com/book/en/v2/Git-Tools-Debugging-with-Git
    accessed: "2026-12-09"
    license: CC BY-NC-SA 3.0
  - id: git-bisect-doc
    publisher: Git Project
    title: 'Git Reference Manual: git-bisect'
    url: https://git-scm.com/docs/git-bisect
    accessed: "2026-12-09"
    license: GPL-2.0
  - id: git-data-model
    publisher: Git Project
    title: 'Git Reference Manual: gitdatamodel, Git''s core data model'
    url: https://git-scm.com/docs/gitdatamodel#reflogs
    accessed: "2026-12-25"
    license: GPL-2.0
    section: Reflogs
  - id: git-gc-doc
    publisher: Git Project
    title: 'Git Reference Manual: git-gc'
    url: https://git-scm.com/docs/git-gc
    accessed: "2026-12-25"
    license: GPL-2.0
  - id: git-switch-doc
    publisher: Git Project
    title: 'Git Reference Manual: git-switch'
    url: https://git-scm.com/docs/git-switch
    accessed: "2026-12-23"
    license: GPL-2.0
  - id: pro-git-reset
    publisher: Scott Chacon & Ben Straub / Git Project
    title: 'Pro Git (2nd ed.): Reset Demystified'
    url: https://git-scm.com/book/en/v2/Git-Tools-Reset-Demystified
    accessed: "2026-12-23"
    license: CC BY-NC-SA 3.0
  - id: git-bisect-regressions
    publisher: Git Project
    title: Fighting regressions with git bisect
    url: https://git-scm.com/docs/git-bisect-lk2009
    accessed: "2026-12-25"
    license: GPL-2.0
    section: Bisection algorithm; Using test suites and git bisect together
  - id: git-user-manual-bisect
    publisher: Git Project
    title: 'Git User Manual: How to use bisect to find a regression'
    url: https://git-scm.com/docs/user-manual#using-bisect
    accessed: "2026-12-25"
    license: GPL-2.0
    section: How to use bisect to find a regression
  - id: git-fsck-doc
    publisher: Git Project
    title: 'Git Reference Manual: git-fsck'
    url: https://git-scm.com/docs/git-fsck#Documentation/git-fsck.txt---lost-found
    accessed: "2026-12-25"
    license: GPL-2.0
    section: 'Options: --lost-found'
---

# Recover with reflog and git bisect

## In plain words

`git reflog` shows Git's local log of where `HEAD` has pointed, and `git reflog BRANCH` shows the separate log of one branch. [src:git-data-model] The commits they list stay in the local object database until the entries expire and garbage collection prunes them. [src:git-gc-doc] `git bisect` runs binary search across commit history between a known `good` commit and a `bad` commit. [src:pro-git-bisect]

Every time a commit, branch switch, rebase, or reset moves `HEAD`, Git appends an entry such as `HEAD@{0}` and its target commit hash to the local reflog. [src:pro-git-recovery] [src:git-data-model] [src:git-gc-doc] Running `git switch -c rescue HASH` creates a new branch pointing at that commit hash and its ancestor chain; uncommitted working-tree edits are not recorded in the reflog. [src:git-switch-doc] [src:git-data-model] [src:pro-git-reset]

Given a known `good` commit and a `bad` commit, `git bisect` selects a commit intended to approximately balance the remaining candidates on each step, narrowing a linear 256-commit interval to one commit in about 8 checks. [src:git-user-manual-bisect] [src:git-bisect-regressions] It assumes the fault, once introduced, is present in every later commit of the range. [src:git-bisect-regressions] Running `git bisect run` with an executable check script reads the script's exit code at each checked-out commit (`0` for good, `1` to `124` for bad, `125` to skip an untestable commit, and `128` to `255` to abort the search; avoid `126` and `127`, which shells use for commands that cannot run); `git bisect reset` returns you to the branch or commit that was checked out before `git bisect start`. [src:git-bisect-doc] [src:git-user-manual-bisect]

## Picture

```quarry-visual
caption: Each bisect check selects a commit intended to approximately balance the remaining candidates, narrowing the search toward the first bad commit. [src:pro-git-bisect]
alt: Top-down flowchart showing git bisect on linear range c1 good to c8 bad, testing balanced candidate c4, branching on good to Keep c5 to c8 and on bad to Keep c2 to c4.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        A[c1 good to c8 bad] --> B{Test c4}
        B -->|good| C[Keep c5 to c8]
        B -->|bad| D[Keep c2 to c4]
    title: Binary search with git bisect
  alt: Top-down flowchart showing git bisect on linear range c1 good to c8 bad, testing balanced candidate c4, branching on good to Keep c5 to c8 and on bad to Keep c2 to c4.
```

![Top-down flowchart showing git bisect on linear range c1 good to c8 bad, testing balanced candidate c4, branching on good to Keep c5 to c8 and on bad to Keep c2 to c4.](./assets/diagrams/reflog-recovery-and-git-bisect-picture-1.svg)

## Why it works

`git reset --hard HEAD~1` moves the branch reference back one commit and `git branch -D` deletes a branch reference, but neither removes the commit objects immediately. [src:pro-git-recovery] [src:git-data-model] Halving the candidates makes a wide search cheap: in a linear history, twice as many commits cost `git bisect` about one more check. [src:git-bisect-regressions]

## The rule

Find a lost commit with `git reflog` and save it with `git switch -c rescue HASH`. Find the commit that introduced a fault with `git bisect`, and finish with `git bisect reset`. [src:pro-git-recovery] [src:git-switch-doc] [src:git-bisect-doc]

## How to do it

1. After a `git reset --hard HEAD~1` or a deleted branch, run `git reflog` and find the hash of the lost commit among the `HEAD@{n}` entries. If it is not there, look through the dangling commits that `git fsck --lost-found` lists. [src:pro-git-recovery] [src:git-fsck-doc]
2. Create a branch at that commit hash with `git switch -c rescue HASH`.
3. To bisect a regression, first commit or stash your edits. Check out a commit where you have seen the fault and start a session with `git bisect start`. Mark that commit with `git bisect bad`, then mark an older working commit or tag with `git bisect good v1.0`. [src:pro-git-bisect]
4. Either test each checked-out commit manually and then record the result with `git bisect good` or `git bisect bad` until one commit remains, or automate the same loop with `git bisect run ../check_bug.sh`, an executable script kept outside the repository, so no checkout touches it. The script reports each result with the exit codes given above. [src:git-bisect-doc]
5. Run `git bisect reset` once Git prints the first bad commit, or the few candidates left when a skipped commit sits next to it, or if the search aborts early, so Git returns you to the branch or commit you started from.

## Worked example

```quarry-example
- id: git-and-command-line/recovery-and-workflows/reflog-recovery-and-git-bisect/rescue-and-bisect-demo
  title: Recover a hard-reset commit via reflog and run automated git bisect
  code: |-
    # After an accidental git reset --hard HEAD~2 from c8 (b7c8d9e) to c6 (a1b2c3d); v1.0 is c1
    # (7 candidate commits, c2 to c8; ../check_bug.sh exits 0 on c2 to c4 and 1 from c5 = 4d8c2f1 onward)
    git reflog -n 3
    git switch -c rescue b7c8d9e
    git bisect start
    git bisect bad HEAD
    git bisect good v1.0
    git bisect run ../check_bug.sh
    git bisect reset
  stdin: ""
  output: |
    a1b2c3d HEAD@{0}: reset: moving to HEAD~2
    b7c8d9e HEAD@{1}: commit: Add billing guard
    e4f5a60 HEAD@{2}: commit: Add parser test
    Switched to a new branch 'rescue'
    status: waiting for both good and bad commits
    status: waiting for good commit(s), bad commit known
    Bisecting: 3 revisions left to test after this (roughly 2 steps)
    [3a7b5d0c1e2f3a4b5c6d7e8f9a0b1c2d3e4f5a6b] Add helper
    running '../check_bug.sh'
    Bisecting: 1 revision left to test after this (roughly 1 step)
    [a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0] Refactor config loader
    running '../check_bug.sh'
    Bisecting: 0 revisions left to test after this (roughly 0 steps)
    [4d8c2f1a3b5c7d9e0f1a2b3c4d5e6f7a8b9c0d1e] Add cache layer
    running '../check_bug.sh'
    4d8c2f1a3b5c7d9e0f1a2b3c4d5e6f7a8b9c0d1e is the first bad commit
    commit 4d8c2f1a3b5c7d9e0f1a2b3c4d5e6f7a8b9c0d1e
    Author: Alex Rivera <alex@example.com>
    Date:   Tue Dec 8 14:20:00 2026 +0000

        Add cache layer

     src/cache.py | 12 ++++++++++++
     1 file changed, 12 insertions(+)
    bisect found first bad commit
    Previous HEAD position was 4d8c2f1 Add cache layer
    Switched to branch 'rescue'
  text: After the reset, `git reflog -n 3` listed `b7c8d9e` at `HEAD@{1}` as the commit `HEAD` pointed to before the reset, and `git switch -c rescue b7c8d9e` created the `rescue` branch at `b7c8d9e`. Next, `git bisect` selected balanced candidates across the 7 candidate commits (the 6 commits strictly between `v1.0` and `HEAD`, plus `HEAD` itself, excluding `v1.0`), running `../check_bug.sh` at each checkout until reporting `4d8c2f1` as the first bad commit, and `git bisect reset` returned to `rescue`.
```

## Trace

```quarry-trace
caption: Trace git bisect narrowing an 8-commit range (c1 good to c8 bad) to culprit c5 in 3 checks
columns:
- Command / result
- Active interval
- Checked-out commit
rows:
- cells:
  - '`git bisect start && git bisect bad c8 && git bisect good c1`'
  - '`c2 to c8` (7 commits)'
  - '`c4` (leaves 3 or 4)'
  text: Git excludes known-good `c1` and starts at `c4` near the middle of the seven candidate commits `c2 to c8`.
- cells:
  - Test passes -> `git bisect good`
  - '`c5 to c8` (4 commits)'
  - '`c6` (leaves 2 or 2)'
  text: Ruling out `c2 to c4` reduces the candidate set from seven commits to four, `c5 to c8`, and Git checks out `c6`.
- cells:
  - Test fails -> `git bisect bad`
  - '`c5 to c6` (2 commits)'
  - '`c5` (leaves 1 or 1)'
  text: Marking `c6` bad narrows the search to `c5 to c6`, and Git checks out `c5`.
- cells:
  - Test fails -> `git bisect bad`
  - '`c5` isolated'
  - '`c5` (HEAD remains on `c5`)'
  text: '`c4` was good and `c5` is bad, so Git reports `c5` as the first bad commit while `HEAD` stays on `c5`.'
- cells:
  - '`git bisect reset`'
  - (session closed)
  - Original branch tip
  text: Checks out the branch that was checked out before `git bisect start`. [src:git-user-manual-bisect]
```

## The trap

Do not expect `git reflog` to list uncommitted edits overwritten by `git reset --hard`: a reflog records only the commits that `HEAD` or a branch pointed to. Unstaged edits never added to Git are lost [src:pro-git-reset] [src:git-data-model], and while an unreferenced staged blob may survive until pruning and appear via `git fsck --lost-found` (and a blob already referenced by a commit remains in that commit), neither restores the staged index snapshot. [src:git-data-model] [src:git-gc-doc] [src:git-fsck-doc]

## Quick checks

```quarry-quick
- id: git-and-command-line/recovery-and-workflows/reflog-recovery-and-git-bisect/what-reflog-recovers
  q: After running `git reset --hard HEAD~1`, which repository state does `git reflog` record, and which states does it omit?
  a: '`git reflog` records the commit IDs that `HEAD` pointed to before and after the reset; it omits unstaged working-tree edits and the staged index snapshot (an unreferenced staged blob may survive until pruning and appear via `git fsck --lost-found`, whereas a blob already referenced by a commit remains in that commit, and neither restores the index snapshot).'
  why: Each time `HEAD` moves, the new entry names the commits before and after the move. It stores nothing from your working files or the staging area.
  cite: pro-git-recovery
- id: git-and-command-line/recovery-and-workflows/reflog-recovery-and-git-bisect/bisect-run-exit-codes
  q: You write a check script for `git bisect run ../check_bug.sh`. Which exit codes tell Git that the commit is good, that it cannot be tested, and that the search must stop?
  a: '`0` means good, `125` skips a commit that cannot be tested, and `128` to `255` aborts the search.'
  why: A code from `1` to `124` marks the commit bad. Git reserves `125` for skipping because shells already use `126` and `127` to report commands that cannot run, so keep those two out of your script.
  cite: git-bisect-doc
```
