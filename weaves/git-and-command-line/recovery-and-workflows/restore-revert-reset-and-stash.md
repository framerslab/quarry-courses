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
  - id: git-user-manual-mistakes
    publisher: Git Project
    title: 'Git User Manual: Fixing mistakes'
    url: https://git-scm.com/docs/user-manual#fixing-mistakes
    accessed: "2026-12-25"
    license: GPL-2.0
    section: Fixing mistakes
  - id: git-user-manual-dangling
    publisher: Git Project
    title: 'Git User Manual: Dangling objects'
    url: https://git-scm.com/docs/user-manual#dangling-objects
    accessed: "2026-12-25"
    license: GPL-2.0
    section: Dangling objects
  - id: git-overview-doc
    publisher: Git Project
    title: 'Git Reference Manual: git (Reset, restore and revert)'
    url: https://git-scm.com/docs/git#_reset_restore_and_revert
    accessed: "2026-12-25"
    license: GPL-2.0
    section: Reset, restore and revert
  - id: git-restore-doc
    publisher: Git Project
    title: 'Git Reference Manual: git-restore'
    url: https://git-scm.com/docs/git-restore
    accessed: "2026-12-25"
    license: GPL-2.0
  - id: git-reset-doc
    publisher: Git Project
    title: 'Git Reference Manual: git-reset'
    url: https://git-scm.com/docs/git-reset
    accessed: "2026-12-25"
    license: GPL-2.0
  - id: git-stash-doc
    publisher: Git Project
    title: 'Git Reference Manual: git-stash'
    url: https://git-scm.com/docs/git-stash
    accessed: "2026-12-25"
    license: GPL-2.0
  - id: git-status-doc
    publisher: Git Project
    title: 'Git Reference Manual: git-status'
    url: https://git-scm.com/docs/git-status
    accessed: "2026-12-25"
    license: GPL-2.0
  - id: git-fsck-doc
    publisher: Git Project
    title: 'Git Reference Manual: git-fsck'
    url: https://git-scm.com/docs/git-fsck#Documentation/git-fsck.txt---lost-found
    accessed: "2026-12-25"
    license: GPL-2.0
    section: 'Options: --lost-found'
  - id: git-data-model
    publisher: Git Project
    title: 'Git Reference Manual: gitdatamodel, Git''s core data model'
    url: https://git-scm.com/docs/gitdatamodel#reflogs
    accessed: "2026-12-25"
    license: GPL-2.0
    section: Reflogs
  - id: git-revert-doc
    publisher: Git Project
    title: 'Git Reference Manual: git-revert'
    url: https://git-scm.com/docs/git-revert
    accessed: "2026-12-28"
    license: GPL-2.0
  - id: git-user-manual-push
    publisher: Git Project
    title: 'Git User Manual: What to do when a push fails'
    url: https://git-scm.com/docs/user-manual#forcing-push
    accessed: "2026-12-28"
    license: GPL-2.0
    section: What to do when a push fails
---

# Restore, revert, reset, and stash

## In plain words

Picking the right Git undo command depends on two questions: has the change been committed yet, and has that commit already been shared with others? Uncommitted changes use `git restore` or `git stash`, shared commits are undone forward with `git revert`, and private local commits use `git reset` or `git commit --amend`. [src:git-user-manual-mistakes]

The commands here work on a repository that already has a commit. Each one changes one or more of Git's three areas: the working tree, the staging area, and the repository history. [src:pro-git-reset] [src:git-overview-doc] Running `git restore --staged file` resets the staged copy to the last commit and leaves the working-tree file as it is, whereas `git restore file` overwrites the working tree from the staging area. [src:pro-git-undoing] [src:git-restore-doc] For unfinished edits to tracked files you need to set aside before switching branches, `git stash push -m "wip"` stores them on the stash stack until you restore them with `git stash pop` (which drops the stash entry only when it applies without conflicts) or `git stash apply` (which always keeps the stash entry). Add `--index` to either one if you had staged anything: without it, a change that stood only in the staging area does not come back. [src:pro-git-stashing] [src:git-stash-doc]

For unpushed local commits, `git commit --amend` replaces the tip commit with a new one, while `git reset` moves the branch pointer in three common modes: `--soft` leaves the index and working tree unchanged (so the staged diff is whatever differs between the index and the new `HEAD`), `--mixed` (the default) resets the index to the target commit and leaves your files as they are, and `--hard` discards uncommitted tracked edits in the working tree too, and may overwrite untracked files. [src:git-user-manual-mistakes] [src:pro-git-reset] [src:git-reset-doc] Once a commit is pushed to a shared branch, never rewrite it: from a clean working tree, run `git revert HASH` to record a new inverse commit instead, and resolve any conflict with later changes when Git asks. A merge commit also needs `-m` with the number of the parent whose line you keep. [src:git-user-manual-mistakes] [src:git-revert-doc]

## Picture

```quarry-visual
caption: Pick restore or stash for uncommitted work, revert for shared commits, and reset for local commits. [src:git-user-manual-mistakes]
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

The undo commands differ in what they overwrite: `git reset --hard` overwrites tracked working-tree modifications immediately, while `git restore --staged` touches only the staging area. [src:git-overview-doc] [src:pro-git-reset] [src:git-reset-doc] A reset moves only your local branch, so removing a pushed commit from the remote would also take a forced push. That rewrites the history collaborators have fetched, and their later merges from it can go wrong; a revert adds a commit they can pull as usual. [src:git-user-manual-mistakes] [src:git-user-manual-push]

## The rule

Use `git restore` for uncommitted edits, `git stash` to shelve them, `git reset` to undo unpublished commits, and `git revert` for commits already shared. [src:pro-git-undoing] [src:pro-git-reset] [src:git-user-manual-mistakes]

## How to do it

1. Run `git status` first to check whether changes are untracked, unstaged, staged, or committed relative to your configured upstream, and confirm via your remote or PR whether any commit has already been shared before choosing `reset` or `revert`. [src:git-status-doc] [src:git-user-manual-mistakes]
2. If you staged a file by mistake, run `git restore --staged path/to/file`, then `git status` to check that it has left the list of changes to be committed.
3. Shelve unfinished tracked edits before switching branches with `git stash push -m "wip note"`, list them with `git stash list`, and restore with `git stash pop` (drops the entry only if it applies without conflicts) or `git stash apply` (keeps the entry). Add `--index` if you had staged anything. [src:pro-git-stashing] [src:git-stash-doc]
4. Change the latest unpushed commit with `git commit --amend`. It takes in everything staged, so check `git status` first if you only mean to fix the message. [src:pro-git-undoing]
5. Step back one local unpushed commit (any but the repository's first) while keeping your files as they are, using `git reset --soft HEAD~1` (leaves the index and working tree unchanged, so the staged diff is whatever differs between the existing index and the new `HEAD`) or `git reset --mixed HEAD~1` (resets the index to `HEAD~1`). [src:pro-git-reset]
6. Undo a commit already pushed to a shared branch by recording a new inverse commit with `git revert HASH` and pushing it. Start from a clean working tree; if later changes conflict, resolve them, stage the files, and run `git revert --continue` before you push. [src:git-revert-doc]

## Worked example

```quarry-example
- id: git-and-command-line/recovery-and-workflows/restore-revert-reset-and-stash/stash-and-revert-workflow
  title: Stash unfinished edits, switch to main, and revert a pushed commit
  code: |-
    # Starting on feat-export with an unstaged edit to export.py; commit a1b2c3d ("Break login timeout") is on main
    git stash push -m "export wip"
    git switch main
    git revert --no-edit a1b2c3d
    git push origin main
    git switch feat-export
    git stash pop
  stdin: ""
  output: "Saved working directory and index state On feat-export: export wip\nSwitched to branch 'main'\n[main 9f4e2b1] Revert \"Break login timeout\"\n 1 file changed, 1 insertion(+), 1 deletion(-)\nSwitched to branch 'feat-export'\nOn branch feat-export\nChanges not staged for commit:\n  (use \"git add <file>...\" to update what will be committed)\n  (use \"git restore <file>...\" to discard changes in working directory)\n\tmodified:   export.py\n\nno changes added to commit (use \"git add\" and/or \"git commit -a\")\nDropped refs/stash@{0} (4c8d1a9e2f3b5c6d7a8b9c0d1e2f3a4b5c6d7e8f)\n"
  text: '`git stash push -m` shelves the incomplete work on `feat-export` before switching to `main`. On shared `main`, `git revert a1b2c3d` records a brand-new inverse commit (`9f4e2b1`) instead of rewriting history, and `git push origin main` shares it. Git can print more, such as how a branch stands against its remote and what the push sent; those lines are left out here. Then `git stash pop` restores the shelved edits back onto `feat-export`. [src:git-user-manual-mistakes]'
```

## Trace

```quarry-trace
caption: Compare which of Git's three areas each command modifies [src:pro-git-reset]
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
  - Unchanged
  text: Resets `f` in the staging area to `HEAD` without modifying the working-tree file.
- cells:
  - '`git restore f`'
  - Unchanged
  - Unchanged
  - Overwritten from staging
  text: Discards unstaged modifications in `f`.
- cells:
  - '`git stash push`'
  - Unchanged
  - Reset to `HEAD`
  - Reset to `HEAD`
  text: Saves the staged and unstaged edits of tracked files on the stash, then sets both areas back to `HEAD`. [src:pro-git-stashing] [src:git-stash-doc]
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
  text: 'Default mode: moves the branch pointer back one commit and resets the index, leaving the files on disk as they are. [src:pro-git-reset]'
- cells:
  - '`git reset --hard HEAD~1`'
  - Moves back 1
  - Reset to `HEAD~1`
  - Reset to `HEAD~1` (wiped)
  text: Moves the branch pointer back one commit and destructively discards uncommitted edits in tracked files. It may overwrite untracked files as well. [src:pro-git-reset] [src:git-reset-doc]
- cells:
  - '`git revert a1b2c3d`'
  - Advances +1
  - Matches new commit
  - Inverse diff applied
  text: On a clean working tree and without conflicts, adds a new inverse commit on top of `HEAD` without rewriting existing commits. [src:git-user-manual-mistakes] [src:git-revert-doc]
```

## The trap

Do not run `git reset --hard` or `git restore <file>` (without `--staged`) on uncommitted work you want to keep: unstaged edits that were never added to Git are overwritten immediately, `git reset --hard` may overwrite untracked files as well, and neither unstaged edits nor staged index contents are recorded in `git reflog` [src:pro-git-undoing] [src:pro-git-reset] [src:git-data-model] (`git add` did store the staged contents as blob objects, so after a reset `git fsck --lost-found` can list them until garbage collection prunes them). [src:git-user-manual-dangling] [src:git-fsck-doc] Plain `git stash` skips untracked files unless `-u` (`--include-untracked`) is passed. [src:pro-git-stashing]

## Quick checks

```quarry-quick
- id: git-and-command-line/recovery-and-workflows/restore-revert-reset-and-stash/revert-vs-reset-shared
  q: A broken commit, not a merge, was already pushed to `origin/main` and fetched by teammates. Should you undo it with `git reset --hard HEAD~1` or `git revert HASH`?
  a: '`git revert HASH`, because it adds a new inverse commit without rewriting shared history.'
  why: A reset moves only your local branch; changing `origin/main` would then take a forced push, which rewrites history teammates already fetched.
  cite: git-user-manual-mistakes
- id: git-and-command-line/recovery-and-workflows/restore-revert-reset-and-stash/stash-apply-vs-pop
  q: How does `git stash apply` differ from `git stash pop`?
  a: '`git stash apply` re-applies the stashed changes while keeping the entry on the stash stack; `git stash pop` also removes the entry when it applies without conflicts.'
  why: Keeping the entry is useful when you want to apply the same changes to another branch as well.
  cite: pro-git-stashing
```
