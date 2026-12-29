---
id: af68ea95-586f-528a-89a0-6eb19b199b7e
slug: remotes-forks-and-pull-requests
title: Remotes, forks, and pull requests
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: git-and-command-line/branching-merging-and-collaboration/remotes-forks-and-pull-requests
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pro-git-remotes
    publisher: Scott Chacon & Ben Straub / Git Project
    title: 'Pro Git (2nd ed.): Working with Remotes'
    url: https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes
    accessed: "2026-12-09"
    license: CC BY-NC-SA 3.0
  - id: pro-git-remote-branches
    publisher: Scott Chacon & Ben Straub / Git Project
    title: 'Pro Git (2nd ed.): Remote Branches'
    url: https://git-scm.com/book/en/v2/Git-Branching-Remote-Branches
    accessed: "2026-12-09"
    license: CC BY-NC-SA 3.0
  - id: pro-git-pr
    publisher: Scott Chacon & Ben Straub / Git Project
    title: 'Pro Git (2nd ed.): Contributing to a Project'
    url: https://git-scm.com/book/en/v2/GitHub-Contributing-to-a-Project
    accessed: "2026-12-09"
    license: CC BY-NC-SA 3.0
---

# Remotes, forks, and pull requests

## In plain words

A Git **remote** is a named URL bookmark for another copy of a repository, typically `origin` for your clone or fork and `upstream` for the original project. Collaboration separates fetching commits into read-only remote-tracking branches from merging them locally, and pull requests present branch diffs for review before merging. [src:pro-git-remotes] [src:pro-git-pr]

`git clone` copies a remote repository and registers its URL as `origin`. Over SSH, Git authenticates using the local private key and the public key registered on the host. After registering the shared repository as `upstream` (`git remote add upstream URL`), running `git fetch upstream` downloads new commits into `upstream/main` without modifying local branches or files, unlike `git pull`, which runs `git fetch` followed by a merge or rebase into the current branch. [src:pro-git-remote-branches]

Publish a feature branch with `git push -u origin feat-x` so Git sets `origin/feat-x` as its upstream tracking branch, then open a pull request from your fork's `feat-x` branch into the upstream repository's `main` branch. Because a pull request tracks your branch pointer, responding to code review means adding new commits on `feat-x` locally and running `git push` to update the same pull request in place. [src:pro-git-pr]

## Picture

```quarry-visual
caption: 'Fork workflow: fetch upstream, push a feature branch, open a pull request, and push review fixes. [src:pro-git-pr]'
alt: Sequence diagram across Local, Fork, and Upstream showing fetch upstream from Upstream to Local, push origin feat to Fork, open pull request to Upstream, review comments back to Local, push fix to PR on Fork, and merge into main on Upstream.
drawing:
  kind: mermaid
  params:
    source: |-
      sequenceDiagram
        participant Dev as Local
        participant Fork as Fork
        participant Up as Upstream
        Up -->> Dev: fetch upstream
        Dev->>Fork: push origin feat
        Fork->>Up: open pull request
        Up -->> Dev: review comments
        Dev->>Fork: push fix to PR
        Fork->>Up: merge into main
    title: Fork and pull request flow
  alt: Sequence diagram across Local, Fork, and Upstream showing fetch upstream from Upstream to Local, push origin feat to Fork, open pull request to Upstream, review comments back to Local, push fix to PR on Fork, and merge into main on Upstream.
```

![Sequence diagram across Local, Fork, and Upstream showing fetch upstream from Upstream to Local, push origin feat to Fork, open pull request to Upstream, review comments back to Local, push fix to PR on Fork, and merge into main on Upstream.](./assets/diagrams/remotes-forks-and-pull-requests-picture-1.svg)

## Why it works

Branch protection rules on a hosting service reject direct pushes to `main` and require commits to arrive through a pull request. Running `git fetch` updates remote-tracking refs without altering local branches or the working tree, so `git log main..origin/main` lists incoming commits prior to merging; keeping `origin` pointed at the fork and `upstream` pointed at the source repository separates personal push targets from the shared base history. [src:pro-git-remote-branches] [src:pro-git-pr]

## The rule

Use `git fetch` to update remote-tracking branches before integrating, `git push -u origin branch` to publish a branch with upstream tracking, and subsequent `git push` commands on that branch to update an open pull request. [src:pro-git-remotes] [src:pro-git-pr]

## How to do it

1. Clone your fork with `git clone git@github.com:alex/app.git`, enter the cloned folder with `cd app`, and verify remotes with `git remote -v`. [src:pro-git-remotes]
2. Register the shared repository as `upstream`: `git remote add upstream git@github.com:org/app.git`.
3. Download upstream updates without touching local files using `git fetch upstream`. [src:pro-git-remote-branches]
4. Start a feature branch from the latest upstream base: `git switch -c fix-parser upstream/main`.
5. Commit your changes and publish the branch with tracking set: `git push -u origin fix-parser`.
6. Open a pull request from your fork's `fix-parser` branch into the upstream repository's `main` branch; push follow-up review commits to `fix-parser` with `git push`. [src:pro-git-pr]

## Worked example

```quarry-example
- id: git-and-command-line/branching-merging-and-collaboration/remotes-forks-and-pull-requests/fetch-inspect-and-push-pr
  title: Fetch upstream, inspect new commits, and push a pull-request branch
  code: |-
    # Inside a cloned fork (origin) where local main is one commit behind upstream/main and parser.sh already exists
    git remote add upstream git@github.com:org/app.git
    git fetch upstream
    git log --oneline main..upstream/main
    git switch -c fix-parser upstream/main
    echo "fix" >> parser.sh && git add parser.sh && git commit -m "Fix empty line"
    git push -u origin fix-parser
  stdin: ""
  output: |
    From github.com:org/app
     * [new branch]      main -> upstream/main
    9d2e4f1 Handle trailing spaces
    branch 'fix-parser' set up to track 'upstream/main'.
    Switched to a new branch 'fix-parser'
    [fix-parser 3b7c1a0] Fix empty line
     1 file changed, 1 insertion(+)
    To github.com:alex/app.git
     * [new branch]      fix-parser -> fix-parser
    branch 'fix-parser' set up to track 'origin/fix-parser'.
  text: '`git fetch upstream` updates `upstream/main` without modifying local `main`. Inspecting `main..upstream/main` shows commit `9d2e4f1` before branching off `upstream/main`, and `-u` links local `fix-parser` to `origin/fix-parser` for future review pushes. [src:pro-git-remote-branches] [src:pro-git-pr]'
```

## Trace

```quarry-trace
caption: Trace local and remote-tracking pointers across a fork-and-PR workflow [src:pro-git-remote-branches]
columns:
- Command
- local `main`
- '`upstream/main`'
- '`origin/fix-parser`'
rows:
- cells:
  - '`git fetch upstream`'
  - '`c1`'
  - '`c2`'
  - (not created)
  text: Updates read-only `upstream/main` while leaving local `main` untouched.
- cells:
  - '`git switch -c fix-parser upstream/main`'
  - '`c1`'
  - '`c2`'
  - (not created)
  text: Creates local branch `fix-parser` at `c2` from `upstream/main`; `origin/fix-parser` does not exist yet.
- cells:
  - '`git commit -m "Fix" && git push -u origin fix-parser`'
  - '`c1`'
  - '`c2`'
  - '`f1`'
  text: Publishes `f1` to your fork and records tracking metadata. [src:pro-git-remote-branches]
- cells:
  - Open pull request (`fix-parser` -> `upstream/main`)
  - '`c1`'
  - '`c2`'
  - '`f1`'
  text: Creates a pull request on the host following `fix-parser` on the fork (`origin/fix-parser` is the local remote-tracking ref for that branch); opening the pull request leaves the listed refs unchanged. [src:pro-git-pr]
- cells:
  - '`git commit -m "Review fix" && git push`'
  - '`c1`'
  - '`c2`'
  - '`f2`'
  text: Advances the existing pull request in place without opening a new PR. [src:pro-git-pr]
```

## The trap

`git pull` is not a read-only check: it runs `git fetch` and immediately merges or rebases into the current branch, producing merge conflicts if local and remote commits have diverged. Do not commit pull-request changes directly onto `main` in a fork, because the fork's `main` then diverges from `upstream/main` on future syncs. [src:pro-git-remote-branches] [src:pro-git-pr]

## Quick checks

```quarry-quick
- id: git-and-command-line/branching-merging-and-collaboration/remotes-forks-and-pull-requests/fetch-vs-pull
  q: How does `git fetch origin` differ from `git pull origin main`?
  a: '`git fetch` downloads commits into remote-tracking refs without altering your local branches; `git pull` also merges or rebases them into your current branch.'
  why: '`git fetch` updates `origin/main` without merging, so `git log main..origin/main` lists the incoming commits before you integrate them.'
  cite: pro-git-remote-branches
- id: git-and-command-line/branching-merging-and-collaboration/remotes-forks-and-pull-requests/update-pull-request
  q: A reviewer requests one change on your open pull request from your fork's `fix-parser` branch. How do you update the pull request?
  a: Commit the requested fix locally on `fix-parser` and run `git push`; the open pull request updates automatically.
  why: A pull request watches the branch pointer on your fork rather than freezing a single commit.
  cite: pro-git-pr
```
