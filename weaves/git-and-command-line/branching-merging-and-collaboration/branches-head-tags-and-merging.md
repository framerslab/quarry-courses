---
id: "5b102205-4557-54e1-b3c3-827b8984ed69"
slug: branches-head-tags-and-merging
title: Branches, HEAD, tags, and merging
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: git-and-command-line/branching-merging-and-collaboration/branches-head-tags-and-merging
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pro-git-branching
    publisher: Scott Chacon & Ben Straub / Git Project
    title: 'Pro Git (2nd ed.): Basic Branching and Merging'
    url: https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging
    accessed: "2026-12-09"
    license: CC BY-NC-SA 3.0
  - id: git-switch-doc
    publisher: Git Project
    title: 'Git Reference Manual: git-switch'
    url: https://git-scm.com/docs/git-switch
    accessed: "2026-12-09"
    license: GPL-2.0
  - id: pro-git-tagging
    publisher: Scott Chacon & Ben Straub / Git Project
    title: 'Pro Git (2nd ed.): Git Basics - Tagging'
    url: https://git-scm.com/book/en/v2/Git-Basics-Tagging
    accessed: "2026-12-09"
    license: CC BY-NC-SA 3.0
---

# Branches, HEAD, tags, and merging

## In plain words

A **branch** in Git is a movable pointer to a single commit, and `HEAD` is the pointer indicating which branch is currently checked out. Creating a branch writes one small reference file holding a commit hash without copying project folders, and `git merge` integrates branches through a fast-forward move or a three-way merge. [src:pro-git-branching]

Each commit snapshot links back to its parent commit, so switching branches changes which snapshot chain defines your working tree. Use `git switch` to move between existing branches and `git switch -c name` to create and enter a new branch; `git switch` separates branch switching from file restoration, which older guides combined under `git checkout`. Checking out a tag or raw commit hash directly puts you in **detached `HEAD`** state, where any new commit needs a branch (`git switch -c fix`) before switching away. [src:git-switch-doc]

Running `git merge dev` from `main` performs a **fast-forward merge** if `main` stayed at the divergence point, moving the `main` pointer directly to `dev`. If both branches gained commits, Git runs a **three-way merge** using their common ancestor and creates a two-parent merge commit. `git branch -d dev` deletes a branch pointer only when its commits are already merged into the current branch and refuses to delete an unmerged branch. For releases, `git tag -a v1.0 -m "Release 1.0"` writes a standalone annotated tag object in Git's object database storing the tagger's name, email, timestamp, and release message alongside the target commit, whereas a lightweight tag (`git tag v1.0`) writes only a plain named ref file pointing straight to a commit hash. [src:pro-git-branching] [src:pro-git-tagging]

## Picture

```quarry-visual
caption: Branch dev diverges at c2 v1.0 while main adds c3 before a three-way merge joins both tips. [src:pro-git-branching]
alt: Git commit graph showing main advancing through c1 and c2 v1.0, branch dev branching from c2 v1.0 to commit d1, main adding c3, and a merge dev commit joining c3 and d1 on main.
drawing:
  kind: mermaid
  params:
    source: |-
      gitGraph
        commit id: "c1"
        commit id: "c2 v1.0"
        branch dev
        commit id: "d1"
        checkout main
        commit id: "c3"
        merge dev
    title: Branching and three-way merge
  alt: Git commit graph showing main advancing through c1 and c2 v1.0, branch dev branching from c2 v1.0 to commit d1, main adding c3, and a merge dev commit joining c3 and d1 on main.
```

![Git commit graph showing main advancing through c1 and c2 v1.0, branch dev branching from c2 v1.0 to commit d1, main adding c3, and a merge dev commit joining c3 and d1 on main.](./assets/diagrams/branches-head-tags-and-merging-picture-1.svg)

## Why it works

Commits recorded on a topic branch advance only that branch pointer and leave `main` unchanged until a merge runs. In `git log --oneline --graph`, a fast-forward merge appears as a single linear commit chain, whereas a three-way merge draws a branch fork and a two-parent merge commit where the lines rejoin. [src:pro-git-branching]

## The rule

Create and enter a branch with `git switch -c name`, integrate into `main` with `git switch main` and `git merge name`, clean up merged pointers with `git branch -d name`, and mark releases with annotated tags (`git tag -a`). [src:pro-git-branching] [src:pro-git-tagging]

## How to do it

1. Check your current branch with `git status` or `git branch` before branching. [src:pro-git-branching]
2. Create and switch to a topic branch in one step: `git switch -c feat-cli`. [src:git-switch-doc]
3. Stage and commit your work on `feat-cli`; `HEAD` stays attached to `feat-cli` and advances its pointer.
4. Switch back with `git switch main` and integrate changes with `git merge feat-cli`.
5. Delete the merged branch pointer with `git branch -d feat-cli`.
6. Mark a release commit with an annotated tag: `git tag -a v1.0 -m "Initial release"`. [src:pro-git-tagging]

## Worked example

```quarry-example
- id: git-and-command-line/branching-merging-and-collaboration/branches-head-tags-and-merging/branch-merge-and-tag
  title: Create a branch, merge back into main, and tag a release
  code: |-
    # Starting on main at commit a1b2c3d ("Add initial README") without version.txt
    git switch -c dev
    echo "v2" > version.txt
    git add version.txt && git commit -m "Bump version"
    git switch main
    git merge dev
    git branch -d dev
    git tag -a v1.0 -m "Release 1.0"
    git log --oneline -n 2
  stdin: ""
  output: |
    Switched to a new branch 'dev'
    [dev 4e8a1b2] Bump version
     1 file changed, 1 insertion(+)
     create mode 100644 version.txt
    Switched to branch 'main'
    Updating a1b2c3d..4e8a1b2
    Fast-forward
     version.txt | 1 +
     1 file changed, 1 insertion(+)
     create mode 100644 version.txt
    Deleted branch dev (was 4e8a1b2).
    4e8a1b2 (HEAD -> main, tag: v1.0) Bump version
    a1b2c3d Add initial README
  text: Because `main` had no new commits since `dev` branched off, `git merge dev` performed a fast-forward move to `4e8a1b2`. Deleting `dev` removes only the extra pointer; the commit stays reachable from `main` and pinned by annotated tag `v1.0`. [src:pro-git-branching] [src:pro-git-tagging]
```

## Trace

```quarry-trace
caption: Trace HEAD and branch pointers across branching, diverging commits, and a three-way merge [src:pro-git-branching]
columns:
- Command
- HEAD
- main
- dev
rows:
- cells:
  - '`git switch -c dev`'
  - '`dev`'
  - '`c2`'
  - '`c2`'
  text: Creates `dev` pointing at `c2` and attaches `HEAD` to `dev`.
- cells:
  - '`git commit -m "d1"`'
  - '`dev`'
  - '`c2`'
  - '`d1` (p: `c2`)'
  text: Only `dev` advances; `main` stays at `c2`.
- cells:
  - '`git switch main && git commit -m "c3"`'
  - '`main`'
  - '`c3` (p: `c2`)'
  - '`d1`'
  text: Both branches now diverge from common ancestor `c2`.
- cells:
  - '`git merge dev`'
  - '`main`'
  - '`m1` (p: `c3`, `d1`)'
  - '`d1`'
  text: Three-way merge creates `m1` combining both lines of work. [src:pro-git-branching]
- cells:
  - '`git branch -d dev`'
  - '`main`'
  - '`m1`'
  - (deleted)
  text: Removes the pointer `dev` while keeping commit `d1` reachable from `m1`.
```

## The trap

Do not delete branches with uppercase `git branch -D` by default: unlike `-d`, which refuses to delete an unmerged branch, `-D` deletes the branch pointer regardless of merge status. Also use annotated tags (`git tag -a`) rather than lightweight tags for releases because lightweight tags omit tagger and message metadata. [src:pro-git-branching] [src:pro-git-tagging]

## Quick checks

```quarry-quick
- id: git-and-command-line/branching-merging-and-collaboration/branches-head-tags-and-merging/fast-forward-condition
  q: Branch `dev` adds one commit `d1` after `c2`, while `main` stays at `c2`. What does `git switch main && git merge dev` do?
  a: It performs a fast-forward merge, moving the `main` pointer directly to `d1` without creating a merge commit.
  why: Because `c2` is a direct ancestor of `d1` and `main` has no diverging commits, Git moves `main` directly to `d1`.
  cite: pro-git-branching
- id: git-and-command-line/branching-merging-and-collaboration/branches-head-tags-and-merging/annotated-vs-lightweight-tag
  q: What metadata does an annotated tag (`git tag -a rel-2026.4 -m "Q2 cut"`) preserve that a lightweight tag (`git tag rel-2026.4`) omits?
  a: An annotated tag writes a standalone tag object storing the tagger's name, email, timestamp, and release note, whereas a lightweight tag is only a named ref pointing straight to a commit hash.
  why: Release markers like `rel-2026.4` need who cut the release, when it was created, and the release message recorded inside Git's history, which only the `-a` flag stores.
  cite: pro-git-tagging
```
