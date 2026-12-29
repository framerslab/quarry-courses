---
id: d55a461d-56d3-5df0-8cb3-0973b3d567a5
slug: restore-revert-reset-and-stash
title: Restore, revert, reset, and stash
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: git-and-command-line/recovery-and-workflows/restore-revert-reset-and-stash
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pro-git-undoing
    publisher: Scott Chacon & Ben Straub / Git Project
    title: 'Pro Git (2nd ed.): Undoing Things'
    url: https://git-scm.com/book/en/v2/Git-Basics-Undoing-Things
    accessed: "2026-12-09"
    license: CC BY-NC-SA 3.0
  - id: pro-git-reset
    publisher: Scott Chacon & Ben Straub / Git Project
    title: 'Pro Git (2nd ed.): Reset Demystified'
    url: https://git-scm.com/book/en/v2/Git-Tools-Reset-Demystified
    accessed: "2026-12-09"
    license: CC BY-NC-SA 3.0
  - id: pro-git-stashing
    publisher: Scott Chacon & Ben Straub / Git Project
    title: 'Pro Git (2nd ed.): Stashing and Cleaning'
    url: https://git-scm.com/book/en/v2/Git-Tools-Stashing-and-Cleaning
    accessed: "2026-12-09"
    license: CC BY-NC-SA 3.0
---

# Restore, revert, reset, and stash

## In plain words

Picking the right Git undo command depends on two questions: has the change been committed yet, and has that commit already been shared with others? Uncommitted changes use `git restore` or `git stash`, shared commits are undone forward with `git revert`, and private local commits use `git reset` or `git commit --amend`. [src:pro-git-undoing]

Each undo command updates a different combination of Git's three areas: the working tree, the staging area, and the repository history. Running `git restore --staged file` unstages a file while preserving your working-tree edits, whereas `git restore file` overwrites the working tree from the staging area. For unfinished edits you need to set aside before switching branches, `git stash push -m "wip"` stores them on the stash stack until you restore them with `git stash pop` (which drops the stash entry only when it applies without conflicts) or `git stash apply` (which always keeps the stash entry). [src:pro-git-reset] [src:pro-git-stashing]

For unpushed local commits, `git commit --amend` updates the tip commit, while `git reset` moves the branch pointer in three modes: `--soft` leaves the index and working tree unchanged (so the staged diff is whatever differs between the index and the new `HEAD`), `--mixed` (the default) resets the index to the target commit so changes stay unstaged in the working tree, and `--hard` discards uncommitted tracked edits in the working tree too. Once a commit is pushed to a shared branch, never rewrite it: run `git revert HASH` to record a new inverse commit instead. [src:pro-git-undoing] [src:pro-git-reset]

## Picture

```quarry-visual
caption: Pick restore or stash for uncommitted work, revert for shared commits, and reset for local commits. [src:pro-git-undoing]
alt: 'Top-down flowchart decision tree: Committed? No leads to restore or stash; Yes leads to Shared?, where Yes leads to git revert and No leads to git reset.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        Q{Committed?} -->|No| R1[restore or stash]
        Q -->|Yes| B{Shared?}
        B -->|Yes| R2[git revert]
        B -->|No| R3[git reset]
    title: Choosing the right undo command
  alt: 'Top-down flowchart decision tree: Committed? No leads to restore or stash; Yes leads to Shared?, where Yes leads to git revert and No leads to git reset.'
```

![Top-down flowchart decision tree: Committed? No leads to restore or stash; Yes leads to Shared?, where Yes leads to git revert and No leads to git reset.](./assets/diagrams/restore-revert-reset-and-stash-picture-1.svg)

## Why it works

Each Git undo command acts on a different set of areas: `git reset --hard` overwrites tracked working-tree modifications immediately, and resetting a pushed commit alters commit ancestry already fetched by collaborators. Identifying whether changes are uncommitted, local-only, or pushed to a shared branch determines whether `git restore`, `git stash`, `git reset`, `git commit --amend`, or `git revert` applies. [src:pro-git-undoing]

## The rule

Use `git restore --staged` (or a path-specific `git reset HEAD -- <file>`) to unstage without moving the branch, `git restore` to discard working edits, `git stash push -m` to shelve unfinished work, `git commit --amend` or a branch-moving `git reset` to rewrite unpublished history, and `git revert` to undo changes on a shared branch while preserving its history. [src:pro-git-undoing] [src:pro-git-reset]

## How to do it

1. Run `git status` first to check whether changes are untracked, unstaged, staged, or committed relative to your configured upstream, and confirm via your remote or PR whether any commit has already been shared before choosing `reset` or `revert`. [src:pro-git-undoing]
2. Unstage a file without losing edits using `git restore --staged path/to/file`.
3. Shelve unfinished tracked edits before switching branches with `git stash push -m "wip note"`, inspect them with `git stash list`, and restore with `git stash pop` (drops the entry only if it applies without conflicts) or `git stash apply` (keeps the entry). [src:pro-git-stashing]
4. Fix the latest unpushed commit message or include a forgotten staged file with `git commit --amend`.
5. Step back one local unpushed commit while keeping edits using `git reset --soft HEAD~1` (leaves the index and working tree unchanged, so the staged diff is whatever differs between the existing index and the new `HEAD`) or `git reset --mixed HEAD~1` (resets the index to `HEAD~1` so changes stay unstaged in the working tree). [src:pro-git-reset]
6. Undo a commit already pushed to a shared branch by recording a new inverse commit with `git revert HASH`.

## Worked example

```quarry-example
- id: git-and-command-line/recovery-and-workflows/restore-revert-reset-and-stash/stash-and-revert-workflow
  title: Stash unfinished edits, switch to main, and revert a pushed commit
  code: |-
    # Starting on feat-export with an unstaged edit to export.py; commit a1b2c3d ("Break login timeout") is on main
    git stash push -m "export wip"
    git switch main
    git revert --no-edit a1b2c3d
    git switch feat-export
    git stash pop
  stdin: ""
  output: "Saved working directory and index state On feat-export: export wip\nSwitched to branch 'main'\n[main 9f4e2b1] Revert \"Break login timeout\"\n 1 file changed, 1 insertion(+), 1 deletion(-)\nSwitched to branch 'feat-export'\nOn branch feat-export\nChanges not staged for commit:\n  (use \"git add <file>...\" to update what will be committed)\n  (use \"git restore <file>...\" to discard changes in working directory)\n\tmodified:   export.py\n\nno changes added to commit (use \"git add\" and/or \"git commit -a\")\nDropped refs/stash@{0} (4c8d1a9e2f3b5c6d7a8b9c0d1e2f3a4b5c6d7e8f)\n"
  text: '`git stash push -m` shelves the incomplete work on `feat-export` before switching to `main`. On shared `main`, `git revert a1b2c3d` records a brand-new inverse commit (`9f4e2b1`) instead of rewriting history, and `git stash pop` restores the shelved edits back onto `feat-export`. [src:pro-git-undoing] [src:pro-git-stashing]'
```

## Trace

```quarry-trace
caption: Compare which of Git's three areas each undo and reset command modifies [src:pro-git-reset]
columns:
- Command
- HEAD / branch
- Staging area
- Working tree
rows:
- cells:
  - '`git restore --staged f`'
  - Unchanged
  - Reset to `HEAD`
  - Unchanged (edits kept)
  text: Resets `f` in the staging area to `HEAD` without modifying the working-tree file.
- cells:
  - '`git restore f`'
  - Unchanged
  - Unchanged
  - Overwritten from staging
  text: Discards unstaged modifications in `f`.
- cells:
  - '`git reset --soft HEAD~1`'
  - Moves back 1
  - Unchanged
  - Unchanged
  text: Leaves the index and working tree unchanged; the staged diff is whatever differs between the index and the new `HEAD`, so existing staged edits can alter or cancel changes from the removed commit while previously unstaged edits remain unstaged. [src:pro-git-reset]
- cells:
  - '`git reset --mixed HEAD~1`'
  - Moves back 1
  - Reset to `HEAD~1`
  - Unchanged (edits kept)
  text: 'Default mode: moves the branch pointer back one commit and unstages changes while keeping them on disk. [src:pro-git-reset]'
- cells:
  - '`git reset --hard HEAD~1`'
  - Moves back 1
  - Reset to `HEAD~1`
  - Reset to `HEAD~1` (wiped)
  text: Moves the branch pointer back one commit and destructively discards uncommitted edits in tracked files. [src:pro-git-reset]
- cells:
  - '`git revert a1b2c3d`'
  - Advances +1
  - Matches new commit
  - Inverse diff applied
  text: Adds a new inverse commit on top of `HEAD` without rewriting existing commits. [src:pro-git-undoing]
```

## The trap

Do not run `git reset --hard` or `git restore <file>` (without `--staged`) on uncommitted work you want to keep: unstaged edits that were never added to Git are overwritten immediately, and neither unstaged edits nor staged index contents are recorded in `git reflog` (Git writes staged file contents as unreferenced blob objects until garbage collection prunes them, which `git fsck --lost-found` lists). Plain `git stash` skips untracked files unless `-u` (`--include-untracked`) is passed. [src:pro-git-reset] [src:pro-git-stashing]

## Quick checks

```quarry-quick
- id: git-and-command-line/recovery-and-workflows/restore-revert-reset-and-stash/revert-vs-reset-shared
  q: A broken commit was already pushed to `origin/main` and fetched by teammates. Should you undo it with `git reset --hard HEAD~1` or `git revert HASH`?
  a: '`git revert HASH`, because it adds a new inverse commit without rewriting shared history.'
  why: Resetting a pushed branch changes existing commit ancestry and forces collaborators into conflicts.
  cite: pro-git-undoing
- id: git-and-command-line/recovery-and-workflows/restore-revert-reset-and-stash/stash-apply-vs-pop
  q: How does `git stash apply` differ from `git stash pop`?
  a: '`git stash apply` re-applies the stashed changes while keeping the entry on the stash stack; `git stash pop` also removes the entry when it applies without conflicts.'
  why: With `apply`, the stash entry remains on the stack rather than being dropped after application.
  cite: pro-git-stashing
```
