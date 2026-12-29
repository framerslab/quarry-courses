---
id: f3bd3c36-0690-5fcb-892b-acb85663bce2
slug: resolving-merge-conflicts
title: Resolve merge conflicts
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: git-and-command-line/branching-merging-and-collaboration/resolving-merge-conflicts
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pro-git-conflicts
    publisher: Scott Chacon & Ben Straub / Git Project
    title: 'Pro Git (2nd ed.): Basic Merge Conflicts'
    url: https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging#_basic_merge_conflicts
    accessed: "2026-12-09"
    license: CC BY-NC-SA 3.0
  - id: git-merge-doc
    publisher: Git Project
    title: 'Git Reference Manual: git-merge'
    url: https://git-scm.com/docs/git-merge
    accessed: "2026-12-09"
    license: GPL-2.0
---

# Resolve merge conflicts

## In plain words

A **merge conflict** happens when a three-way merge sees two branches that modified overlapping lines since their common ancestor, or when one branch edited a file the other deleted. Git never guesses which change wins: it pauses the merge, inserts conflict markers into the affected files, and waits for your resolution. [src:pro-git-conflicts]

Run `git status` to see every conflicted file listed under `Unmerged paths`. Inside each file, Git marks the competing regions with three delimiter lines: `<<<<<<< HEAD` starts your current branch's lines, `=======` separates the two versions, and `>>>>>>> fix` closes the incoming branch's lines. [src:pro-git-conflicts]

To resolve a conflict, open the file in a terminal editor such as `nano` or `vim`, keep the right combination of lines, delete all three marker lines completely, and stage the file with `git add` to declare it resolved. Once every unmerged file is staged, run `git commit` to record the merge commit, or run `git merge --abort` beforehand to cancel the merge and return to the pre-merge state. [src:git-merge-doc]

## Picture

```quarry-visual
caption: When main and fix make incompatible edits after base, git merge fix pauses for manual resolution; the drawn merge commit represents the completed merge after resolution. [src:pro-git-conflicts]
alt: Git commit graph showing main and fix diverging from base with incompatible commits fix edit and main edit, followed by the completed merge commit joining fix into main.
drawing:
  kind: mermaid
  params:
    source: |-
      gitGraph
        commit id: "base"
        branch fix
        commit id: "fix edit"
        checkout main
        commit id: "main edit"
        merge fix
    title: Divergent edits and resolved merge
  alt: Git commit graph showing main and fix diverging from base with incompatible commits fix edit and main edit, followed by the completed merge commit joining fix into main.
```

![Git commit graph showing main and fix diverging from base with incompatible commits fix edit and main edit, followed by the completed merge commit joining fix into main.](./assets/diagrams/resolving-merge-conflicts-picture-1.svg)

## Why it works

Three-way merging compares both branch tips against their shared merge base so non-overlapping edits combine automatically, while overlapping edits require human intent before recording a two-parent merge commit. [src:pro-git-conflicts] [src:git-merge-doc]

## The rule

Run `git status` to find unmerged files, edit each file to keep the right final code and remove all `<<<<<<<`, `=======`, and `>>>>>>>` markers, run `git add` on each resolved file, and finish with `git commit` (or cancel with `git merge --abort`). [src:pro-git-conflicts] [src:git-merge-doc]

## How to do it

1. Run `git status` when `git merge` reports `CONFLICT` and inspect the files listed under `Unmerged paths`. [src:pro-git-conflicts]
2. Open the first conflicted file in your editor and read both sides around `=======` (`HEAD` above, incoming branch below).
3. Edit the file to keep `HEAD`, keep the incoming side, or combine lines from both.
4. Delete every `<<<<<<<`, `=======`, and `>>>>>>>` marker line and verify unstaged edits with `git diff --check`.
5. Stage each resolved file with `git add filename`, then verify staged changes with `git diff --cached --check`.
6. Finish the merge with `git commit`, or cancel back to the pre-merge commit with `git merge --abort`. [src:git-merge-doc]

## Worked example

```quarry-example
- id: git-and-command-line/branching-merging-and-collaboration/resolving-merge-conflicts/resolve-config-conflict
  title: Resolve a conflicted config file and complete the merge
  code: |-
    git merge fix
    git status -s
    cat config.ini
    # Edit config.ini to keep timeout=60 and remove all markers
    printf 'timeout=60\nretries=3\n' > config.ini
    git add config.ini
    git commit --no-edit
  stdin: ""
  output: |
    Auto-merging config.ini
    CONFLICT (content): Merge conflict in config.ini
    Automatic merge failed; fix conflicts and then commit the result.
    UU config.ini
    <<<<<<< HEAD
    timeout=30
    =======
    timeout=60
    retries=3
    >>>>>>> fix
    [main 7a9c3e2] Merge branch 'fix'
  text: '`UU` in `git status -s` marks an unmerged file modified by both branches. After replacing the conflict block with the intended lines and deleting all marker lines, `git add config.ini` marks the conflict resolved and `git commit` creates the two-parent merge commit. [src:pro-git-conflicts] [src:git-merge-doc]'
```

## Trace

```quarry-trace
caption: Trace file and repository state from a paused conflict through git add to the merge commit [src:pro-git-conflicts]
columns:
- Command
- Working tree
- Staging area
- Merge state
rows:
- cells:
  - '`git merge fix`'
  - Markers in `config.ini`
  - '`config.ini` unmerged (`UU`)'
  - Paused mid-merge
  text: Git pauses before creating a commit because both branches made incompatible edits to line 1 of `config.ini` (identical edits can merge cleanly). [src:pro-git-conflicts]
- cells:
  - Edit `config.ini`
  - Resolved lines, no markers
  - Still marked unmerged
  - Paused mid-merge
  text: Editing disk files alone does not clear Git's unmerged index entries.
- cells:
  - '`git add config.ini`'
  - Resolved lines
  - Staged as resolved
  - Ready to commit
  text: '`git add config.ini` records the file''s current contents in the index and marks the conflict resolved; Git does not verify the resolution. [src:pro-git-conflicts]'
- cells:
  - '`git commit`'
  - Resolved lines
  - Clean (matches `HEAD`)
  - Complete (2 parents)
  text: Records the two-parent merge commit linking both branch tips. [src:git-merge-doc]
```

## The trap

Never run `git add` while conflict markers remain in the file: Git treats `git add` as the resolution signal and records literal `<<<<<<< HEAD` lines in the commit. Run `git diff --check` before staging and `git diff --cached --check` after `git add` (before committing) to list any remaining conflict markers, and start merges from a clean working tree so `git merge --abort` has no unstaged edits to reconcile when restoring the pre-merge state. [src:pro-git-conflicts] [src:git-merge-doc]

## Quick checks

```quarry-quick
- id: git-and-command-line/branching-merging-and-collaboration/resolving-merge-conflicts/which-side-is-head
  q: In a conflict block delimited by `<<<<<<< HEAD`, `=======`, and `>>>>>>> fix`, which branch's lines appear above `=======`?
  a: The branch currently checked out (`HEAD`) when you ran `git merge`.
  why: '`HEAD` labels your current branch, while the section below `=======` shows the incoming branch (`fix`).'
  cite: pro-git-conflicts
- id: git-and-command-line/branching-merging-and-collaboration/resolving-merge-conflicts/cancel-conflicted-merge
  q: You ran `git merge experimental` onto `main`, hit twelve conflicted files, and want to cancel the merge. Which command cancels the merge?
  a: '`git merge --abort`.'
  why: '`git merge --abort` stops the in-progress merge and restores your branch to its pre-merge state.'
  cite: git-merge-doc
```
