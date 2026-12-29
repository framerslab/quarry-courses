---
id: ea186600-5c77-52c8-bd9c-709ee1fc1213
slug: rebasing-and-cherry-picking-safely
title: Rebase and cherry-pick commits
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: git-and-command-line/branching-merging-and-collaboration/rebasing-and-cherry-picking-safely
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pro-git-rebase
    publisher: Scott Chacon & Ben Straub / Git Project
    title: 'Pro Git (2nd ed.): Rebasing'
    url: https://git-scm.com/book/en/v2/Git-Branching-Rebasing
    accessed: "2026-12-09"
    license: CC BY-NC-SA 3.0
  - id: git-cherry-pick-doc
    publisher: Git Project
    title: 'Git Reference Manual: git-cherry-pick'
    url: https://git-scm.com/docs/git-cherry-pick
    accessed: "2026-12-09"
    license: GPL-2.0
  - id: git-push-doc
    publisher: Git Project
    title: 'Git Reference Manual: git-push'
    url: https://git-scm.com/docs/git-push
    accessed: "2026-12-09"
    license: GPL-2.0
---

# Rebase and cherry-pick commits

## In plain words

**Rebasing** and **cherry-picking** both replay changes from existing commits onto a new base, producing brand-new commits with new hashes and a linear history. While `git rebase` replays an entire local branch and interactive rebase edits or combines local commits before review, `git cherry-pick` copies one specific commit onto your current branch. [src:pro-git-rebase] [src:git-cherry-pick-doc]

Because each replayed commit receives a new parent pointer, its SHA hash changes even when its file diff stays identical. On private branches, `git rebase main` moves your commits onto the latest tip of `main`, and `git rebase -i main` opens an editor where each commit line accepts an action before code review: `pick` keeps the commit, `reword` edits its message, `squash` combines it into the previous commit while letting you edit the combined message, and `fixup` combines it into the previous commit while discarding its message. [src:pro-git-rebase]

The rule of rebasing follows directly from changing hashes: avoid rebasing commits already pushed to a shared branch unless everyone affected coordinates the history rewrite. When updating a rewritten branch on a remote, run `git push --force-with-lease` instead of bare `--force`; `--force-with-lease` makes Git reject the push if the remote branch no longer matches the expected commit. [src:pro-git-rebase] [src:git-push-doc]

## Picture

```quarry-visual
caption: Cherry-picking f2 from feat onto main writes a new commit (pick f2) with a new hash without merging f1. [src:git-cherry-pick-doc]
alt: Git commit graph showing branch feat adding commits f1 and f2 from c1, while main advances to c2 and applies a new commit pick f2 replaying f2 onto c2.
drawing:
  kind: mermaid
  params:
    source: |-
      gitGraph
        commit id: "c1"
        branch feat
        commit id: "f1"
        commit id: "f2"
        checkout main
        commit id: "c2"
        commit id: "pick f2"
    title: Cherry-pick one commit onto main
  alt: Git commit graph showing branch feat adding commits f1 and f2 from c1, while main advances to c2 and applies a new commit pick f2 replaying f2 onto c2.
```

![Git commit graph showing branch feat adding commits f1 and f2 from c1, while main advances to c2 and applies a new commit pick f2 replaying f2 onto c2.](./assets/diagrams/rebasing-and-cherry-picking-safely-picture-1.svg)

## Why it works

Rebasing rewrites a private feature branch's parent pointers onto the updated base commit so the resulting history is a single linear chain of commits with no merge commit. [src:pro-git-rebase] Cherry-picking applies the diff of one specific commit onto a target branch as a new commit without pulling in the remaining commits from the source branch. [src:git-cherry-pick-doc]

## The rule

Rebase or squash unshared local branches (or shared branches only when everyone affected coordinates the rewrite), resolving conflicts per commit with `git add` and `git rebase --continue`; use `git cherry-pick HASH` to port one commit across branches, and prefer `git push --force-with-lease` over bare `--force`. [src:pro-git-rebase] [src:git-push-doc]

## How to do it

1. Fetch remote updates first with `git fetch origin` so `origin/main` is current.
2. Switch to your private feature branch (`git switch feat`) and replay it onto `origin/main` with `git rebase origin/main`. [src:pro-git-rebase]
3. If a conflict pauses the rebase, resolve the markers, run `git add file`, and resume with `git rebase --continue` (or cancel the rebase with `git rebase --abort`).
4. Edit or combine local commits before review using `git rebase -i origin/main`, choosing `reword`, `squash`, or `fixup` on follow-up commits.
5. Update your own rewritten pull-request branch on the remote with `git push --force-with-lease`. [src:git-push-doc]
6. To port one standalone commit onto another branch, switch to the target branch (`git switch main`) and run `git cherry-pick abc1234`. [src:git-cherry-pick-doc]

## Worked example

```quarry-example
- id: git-and-command-line/branching-merging-and-collaboration/rebasing-and-cherry-picking-safely/rebase-and-cherry-pick-demo
  title: Rebase a feature branch onto main and cherry-pick a single fix
  code: |-
    # Starting on main at 2a0d4f7 ("Update README"), with diverged branch feat holding two commits
    git switch feat
    git rebase main
    git log --oneline -n 3
    git switch main
    git cherry-pick 8f2a1d4
  stdin: ""
  output: |
    Switched to branch 'feat'
    Successfully rebased and updated refs/heads/feat.
    8f2a1d4 Fix rounding edge case
    5c1b9e0 Add parser flag
    2a0d4f7 Update README
    Switched to branch 'main'
    [main 6d9e3c1] Fix rounding edge case
     Date: Wed Dec 9 14:22:10 2026 +0000
     1 file changed, 2 insertions(+), 1 deletion(-)
  text: '`git rebase main` replayed `feat`''s commits on top of `2a0d4f7` with new hashes (`5c1b9e0` and `8f2a1d4`). Switching to `main` and running `git cherry-pick 8f2a1d4` copied only the rounding fix onto `main` as a fresh commit `6d9e3c1` without bringing in `5c1b9e0`. [src:pro-git-rebase] [src:git-cherry-pick-doc]'
```

## Trace

```quarry-trace
caption: Trace commit hashes and parents during a rebase and `--force-with-lease` push [src:pro-git-rebase]
columns:
- Command
- '`main` tip'
- '`feat` commit chain'
- '`origin/feat`'
rows:
- cells:
  - Initial diverged state
  - '`c2` (p: `c1`)'
  - '`f1` (p: `c1`) -> `f2` (p: `f1`)'
  - '`origin/feat` at `f2`'
  text: Both branches share ancestor `c1`.
- cells:
  - '`git rebase main` on `feat`'
  - '`c2`'
  - '`f1''` (p: `c2`) -> `f2''` (p: `f1''`)'
  - '`origin/feat` still at `f2`'
  text: Replayed commits receive brand-new hashes `f1'` and `f2'`. [src:pro-git-rebase]
- cells:
  - '`git push --force-with-lease`'
  - '`c2`'
  - '`f1''` -> `f2''`'
  - '`origin/feat` moves to `f2''` if remote matches expected tip `f2`'
  text: Checks that the remote `feat` tip matches the locally recorded expected tip (`f2`, unless a fetch updated the local tracking ref) and rejects the update if it differs. [src:git-push-doc]
```

## The trap

Avoid rebasing commits on a shared branch such as `main` after teammates have fetched them unless everyone affected coordinates the rewrite: replacing their ancestors with new commit hashes can leave collaborators with diverged histories, duplicate commits, and reconciliation conflicts. Do not substitute bare `git push --force` for `git push --force-with-lease`, because `--force` overwrites the remote ref regardless of commits pushed since your last fetch; because bare `--force-with-lease` compares against the local tracking ref (which a background fetch advances), `--force-with-lease=feat:HASH` checks an explicit hash and completes the push only if the remote branch still points at `HASH`. [src:pro-git-rebase] [src:git-push-doc]

## Quick checks

```quarry-quick
- id: git-and-command-line/branching-merging-and-collaboration/rebasing-and-cherry-picking-safely/why-not-rebase-shared
  q: Why should you avoid rebasing commits that teammates have already pulled onto their machines without coordinating first?
  a: Rebasing rewrites commits with new hashes while teammates retain the old history, which can cause divergent histories, duplicate commits, and reconciliation conflicts.
  why: Because each replayed commit gets a new parent pointer, its hash changes and no longer matches the shared history teammates fetched.
  cite: pro-git-rebase
- id: git-and-command-line/branching-merging-and-collaboration/rebasing-and-cherry-picking-safely/force-with-lease-check
  q: What check does `git push --force-with-lease` perform that `git push --force` skips?
  a: It verifies that the remote branch still points to the commit your current remote-tracking ref expects (or an explicit expected commit ID via `--force-with-lease=branch:HASH`), aborting if the remote differs.
  why: Git refuses the push if the remote branch no longer points to the expected commit; specifying an explicit pre-rebase hash pins that comparison to that hash even if a background fetch updated the local tracking ref.
  cite: git-push-doc
```
