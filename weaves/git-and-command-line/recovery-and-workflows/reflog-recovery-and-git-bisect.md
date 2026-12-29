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
---

# Recover with reflog and git bisect

## In plain words

`git reflog` reads Git's local log of recent `HEAD` and branch pointer positions, listing commit hashes that remain in the local object database until garbage collection expires unreferenced entries, while `git bisect` runs binary search across commit history between a known `good` commit and a `bad` commit. [src:pro-git-recovery] [src:pro-git-bisect]

Every time a commit, branch switch, rebase, or `git reset --hard` moves `HEAD`, Git appends an entry such as `HEAD@{1}` and its target commit hash to the local reflog. Running `git switch -c rescue HASH` creates a new branch pointing at that commit hash and its ancestor chain; uncommitted working-tree edits are not recorded in the reflog. [src:pro-git-recovery]

Given a known `good` commit and a `bad` commit, `git bisect` selects a commit intended to approximately balance the remaining candidates on each step, narrowing a linear 256-commit interval to one commit in about 8 checks. Running `git bisect run` with an executable check script reads the script's exit code at each checked-out commit (`0` for good, `1` to `127` except `125` for bad, `125` to skip an untestable commit, and `128` or greater to abort the search); `git bisect reset` exits detached `HEAD` and returns to the original branch. [src:pro-git-bisect] [src:git-bisect-doc]

## Picture

```quarry-visual
caption: Each bisect check selects a commit intended to approximately balance the remaining candidates, narrowing the search toward the first bad commit. [src:pro-git-bisect]
alt: Top-down flowchart showing git bisect on linear range c1 good..c8 bad, testing balanced candidate c4, branching on good to Keep c5..c8 and on bad to Keep c2..c4.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        A[c1 good..c8 bad] --> B{Test c4}
        B -->|good| C[Keep c5..c8]
        B -->|bad| D[Keep c2..c4]
    title: Binary search with git bisect
  alt: Top-down flowchart showing git bisect on linear range c1 good..c8 bad, testing balanced candidate c4, branching on good to Keep c5..c8 and on bad to Keep c2..c4.
```

![Top-down flowchart showing git bisect on linear range c1 good..c8 bad, testing balanced candidate c4, branching on good to Keep c5..c8 and on bad to Keep c2..c4.](./assets/diagrams/reflog-recovery-and-git-bisect-picture-1.svg)

## Why it works

Moving a branch pointer with `git reset --hard` or deleting a branch with `git branch -D` removes the branch reference without immediately removing the commit objects, and `git reflog` lists the prior `HEAD` commit hashes before expiry. Because `git bisect` chooses commits that approximately balance the remaining candidates on each step, a linear interval of N commits takes on the order of log base 2 of N checks, and `git bisect run` executes a script at each tested commit and classifies it from its exit code. [src:pro-git-recovery] [src:pro-git-bisect]

## The rule

Run `git reflog` and `git switch -c rescue HASH` to restore lost commits; run `git bisect start`, mark `git bisect bad` and `git bisect good`, test manually or automate with `git bisect run ./check.sh`, and always finish with `git bisect reset`. [src:pro-git-recovery] [src:git-bisect-doc]

## How to do it

1. After a `git reset --hard` or deleted branch whose tip `HEAD` previously visited, run `git reflog` to inspect recent `HEAD@{n}` entries and locate the prior commit hash (for a deleted branch tip that was never checked out, use `git fsck --lost-found` to find dangling commits). [src:pro-git-recovery]
2. Create a branch at that commit hash with `git switch -c rescue HASH`.
3. To bisect a regression across history, start a session with `git bisect start`, then mark the broken commit (`git bisect bad`) and an older working commit or tag (`git bisect good v1.0`). [src:pro-git-bisect]
4. Either test each checked-out midpoint commit manually and then record the result with `git bisect good` or `git bisect bad` until one commit remains, or automate the same loop with `git bisect run ./check_bug.sh` (exit `0` = good, `1` to `127` except `125` = bad, `125` = skip, `128` or greater = abort). [src:git-bisect-doc]
5. Run `git bisect reset` once the first bad commit is printed, or if the search aborts early, so Git exits detached `HEAD` and returns to your original branch.

## Worked example

```quarry-example
- id: git-and-command-line/recovery-and-workflows/reflog-recovery-and-git-bisect/rescue-and-bisect-demo
  title: Recover a hard-reset commit via reflog and run automated git bisect
  code: |-
    # After an accidental git reset --hard HEAD~2 from c8 (b7c8d9e) to c6 (a1b2c3d); v1.0 is c1
    # (7 candidate commits c2..c8; ./check_bug.sh exits 0 on c2..c4 and 1 from c5 = 4d8c2f1 onward)
    git reflog -n 3
    git switch -c rescue b7c8d9e
    git bisect start
    git bisect bad HEAD
    git bisect good v1.0
    git bisect run ./check_bug.sh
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
    running  './check_bug.sh'
    Bisecting: 1 revision left to test after this (roughly 1 step)
    [a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0] Refactor config loader
    running  './check_bug.sh'
    Bisecting: 0 revisions left to test after this (roughly 0 steps)
    [4d8c2f1a3b5c7d9e0f1a2b3c4d5e6f7a8b9c0d1e] Add cache layer
    running  './check_bug.sh'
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
  text: After the reset, `git reflog -n 3` listed `b7c8d9e` at `HEAD@{1}` as the commit `HEAD` pointed to before the reset, and `git switch -c rescue b7c8d9e` created the `rescue` branch at `b7c8d9e`. Next, `git bisect` selected balanced candidates across the 7 candidate commits (the 6 commits strictly between `v1.0` and `HEAD`, plus `HEAD` itself, excluding `v1.0`), running `./check_bug.sh` at each checkout until reporting `4d8c2f1` as the first bad commit, and `git bisect reset` returned to `rescue`. [src:pro-git-recovery] [src:git-bisect-doc]
```

## Trace

```quarry-trace
caption: Trace git bisect narrowing an 8-commit range (c1 good to c8 bad) to culprit c5 in 3 checks [src:pro-git-bisect]
columns:
- Command / result
- Active interval
- Checked-out commit
rows:
- cells:
  - '`git bisect start && git bisect bad c8 && git bisect good c1`'
  - '`c2..c8` (7 commits)'
  - '`c4` (midpoint)'
  text: Git excludes known-good `c1` and starts at `c4` near the middle of the seven candidate commits `c2..c8`. [src:pro-git-bisect]
- cells:
  - Test passes -> `git bisect good`
  - '`c5..c8` (4 commits)'
  - '`c6` (midpoint)'
  text: Ruling out `c2..c4` reduces the candidate set from seven commits to four, `c5..c8`, and Git checks out `c6`. [src:pro-git-bisect]
- cells:
  - Test fails -> `git bisect bad`
  - '`c5..c6` (2 commits)'
  - '`c5` (midpoint)'
  text: Marking `c6` bad narrows the search to `c5..c6`, and Git checks out `c5`. [src:pro-git-bisect]
- cells:
  - Test fails -> `git bisect bad`
  - '`c5` isolated'
  - '`c5` (HEAD remains on `c5`)'
  text: '`c4` was good and `c5` is bad, so Git reports `c5` as the first bad commit while `HEAD` stays on `c5`. [src:pro-git-bisect]'
- cells:
  - '`git bisect reset`'
  - (session closed)
  - Original branch tip
  text: Exits detached `HEAD` and checks out the original branch. [src:git-bisect-doc]
```

## The trap

Do not expect `git reflog` to list uncommitted edits overwritten by `git reset --hard`: the reflog records only commits that `HEAD` pointed to. Unstaged edits never added to Git are lost, and while an unreferenced staged blob may survive until pruning and appear via `git fsck --lost-found` (and a blob already referenced by a commit remains in that commit), neither restores the staged index snapshot. Run `git bisect reset` after isolating the culprit so Git does not remain in detached `HEAD` mode on an older commit. [src:pro-git-recovery] [src:git-bisect-doc]

## Quick checks

```quarry-quick
- id: git-and-command-line/recovery-and-workflows/reflog-recovery-and-git-bisect/what-reflog-recovers
  q: After running `git reset --hard HEAD~1`, which repository state does `git reflog` record, and which states does it omit?
  a: '`git reflog` records the commit IDs that `HEAD` pointed to before and after the reset; it omits unstaged working-tree edits and the staged index snapshot (an unreferenced staged blob may survive until pruning and appear via `git fsck --lost-found`, whereas a blob already referenced by a commit remains in that commit, and neither restores the index snapshot).'
  why: '`git reflog` logs local `HEAD` and branch reference movements between commits, not uncommitted working-tree or index state.'
  cite: pro-git-recovery
- id: git-and-command-line/recovery-and-workflows/reflog-recovery-and-git-bisect/bisect-run-exit-codes
  q: In `git bisect run ./test_bug.sh`, what exit codes tell Git a commit is good, bad, skipped, or that bisect should abort?
  a: Exit code `0` means good, exit codes `1` to `127` (except `125`) mean bad, `125` tells Git to skip that commit, and statuses `128` or greater abort the search.
  why: '`git bisect run` relies on POSIX process exit status conventions to classify each midpoint commit automatically.'
  cite: git-bisect-doc
```
