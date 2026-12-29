---
id: "608468bb-a9c5-5971-95c4-700fed267f4a"
slug: reading-diffs-logs-and-gitignore
title: Read diffs, commit logs, and .gitignore
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: git-and-command-line/git-snapshots-and-history/reading-diffs-logs-and-gitignore
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: git-diff
    publisher: Git Project
    title: 'Git Reference Manual: git-diff'
    url: https://git-scm.com/docs/git-diff
    accessed: "2026-12-09"
    license: GPL-2.0
  - id: git-log
    publisher: Git Project
    title: 'Git Reference Manual: git-log'
    url: https://git-scm.com/docs/git-log
    accessed: "2026-12-09"
    license: GPL-2.0
  - id: gitignore-doc
    publisher: Git Project
    title: 'Git Reference Manual: gitignore'
    url: https://git-scm.com/docs/gitignore
    accessed: "2026-12-09"
    license: GPL-2.0
---

# Read diffs, commit logs, and .gitignore

## In plain words

Three Git features inspect history and control untracked files: `git diff` compares line changes across the working tree, staging area, and `HEAD`; `git log` lists past commit snapshots in reverse chronological order; and `.gitignore` lists path patterns that Git leaves out of untracked status output and wildcard staging. [src:git-diff] [src:git-log] [src:gitignore-doc]

Plain `git diff` compares your **working tree** against the **staging area** (showing unstaged edits). To inspect what will enter the next commit, run `git diff --staged`, which compares the staging area against `HEAD`. Unified diff hunks open with `@@ -oldStart,count +newStart,count @@`, prefixing removed lines with `-` and added lines with `+`. [src:git-diff]

`git log --oneline -n 5` prints abbreviated commit hashes and subject lines, `--stat` lists modified files per commit, `-p` prints patches, and `git show abc1234` displays one commit in detail. Patterns in `.gitignore` (such as `*.log`, `node_modules/`, and `.env`) exclude matching **untracked** files from `git status` and `git add .`. [src:git-log] [src:gitignore-doc]

## Picture

```quarry-visual
caption: git diff inspects unstaged edits; git diff --staged inspects what commits next. [src:git-diff]
alt: 'A top-down flowchart: Working tree connects via git diff to Staging area, which connects via diff --staged to Last commit HEAD; beside it, Untracked file connects via .gitignore to Ignored by Git.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        W[Working tree] -->|git diff| S[Staging area]
        S -->|diff --staged| H[Last commit HEAD]
        U[Untracked file] -->|.gitignore| X[Ignored by Git]
    title: Diff scopes and .gitignore
  alt: 'A top-down flowchart: Working tree connects via git diff to Staging area, which connects via diff --staged to Last commit HEAD; beside it, Untracked file connects via .gitignore to Ignored by Git.'
```

![A top-down flowchart: Working tree connects via git diff to Staging area, which connects via diff --staged to Last commit HEAD; beside it, Untracked file connects via .gitignore to Ignored by Git.](./assets/diagrams/reading-diffs-logs-and-gitignore-picture-1.svg)

## Why it works

Running `git diff --staged` prints the exact line-by-line patch between `HEAD` and the staging area before `git commit` records it as a permanent snapshot. [src:git-diff] Patterns listed in `.gitignore` tell Git to skip matching untracked paths such as build directories and local `.env` files in `git status` and `git add .`. [src:gitignore-doc]

## The rule

Run `git diff` for unstaged edits, `git diff --staged` for staged edits about to be committed, `git log --oneline -n 5` for compact history, and `.gitignore` to list untracked path patterns. [src:git-diff] [src:git-log] [src:gitignore-doc]

## How to do it

1. Inspect unstaged working-tree edits with `git diff`, reading `-` lines as removed and `+` lines as added. [src:git-diff]
2. After staging with `git add`, verify the exact snapshot going into the next commit using `git diff --staged`.
3. Browse recent history with `git log --oneline -n 10` or inspect a single commit's diff with `git show 7f3a19c`. [src:git-log]
4. Create a `.gitignore` file at the repository root listing patterns like `*.log`, `dist/`, and `.env`, then commit `.gitignore` itself. [src:gitignore-doc]
5. If a file was committed before being added to `.gitignore`, untrack it while keeping the local copy on disk using `git rm --cached .env`. [src:gitignore-doc]

## Worked example

```quarry-example
- id: git-and-command-line/git-snapshots-and-history/reading-diffs-logs-and-gitignore/inspect-staged-diff-and-log
  title: Read a staged unified diff and compact commit log
  code: |-
    mkdir -p /home/alex/greet-repo && cd /home/alex/greet-repo
    git init -q -b main
    git config user.name "Alex Rivera"
    git config user.email "alex@example.com"
    printf 'Hello world\nWelcome\n' > hello.txt
    git status -s
    git add hello.txt
    git status -s
    git commit -q -m "Add hello.txt greeting"
    printf 'Hello Git\nWelcome\n' > hello.txt
    git status -s
    git add hello.txt
    git status -s
    git diff --staged
    git commit -m "Update greeting text"
    git log --oneline -n 2
  stdin: ""
  output: |
    ?? hello.txt
    A  hello.txt
     M hello.txt
    M  hello.txt
    diff --git a/hello.txt b/hello.txt
    index <blob-1>..<blob-2> 100644
    --- a/hello.txt
    +++ b/hello.txt
    @@ -1,2 +1,2 @@
    -Hello world
    +Hello Git
     Welcome
    [main <hash-2>] Update greeting text
     1 file changed, 1 insertion(+), 1 deletion(-)
    <hash-2> Update greeting text
    <hash-1> Add hello.txt greeting
  text: 'Each commit checks `git status -s` before staging and before committing (`??` then `A ` for the new file, and ` M` then `M ` for the edit). After the first commit (`<hash-1>`), editing `hello.txt` and staging it makes `git diff --staged` show the blob transition `<blob-1>..<blob-2>` and hunk `@@ -1,2 +1,2 @@`: `Hello world` (`-`) is replaced by `Hello Git` (`+`), while `Welcome` stays unchanged. `git commit` writes `<hash-2>` and `git log --oneline -n 2` lists both commits newest-first. [src:git-diff] [src:git-log]'
```

## Trace

```quarry-trace
caption: Trace what git diff and git diff --staged output after editing and staging [src:git-diff]
columns:
- Action
- '`git diff` output'
- '`git diff --staged` output'
rows:
- cells:
  - Edit `app.txt` (line 1 -> v2)
  - Shows v1 -> v2
  - Empty
  text: The change sits only in the working tree, not in the staging area.
- cells:
  - '`git add app.txt`'
  - Empty
  - Shows v1 -> v2
  text: Working tree and staging area now match, while staging differs from `HEAD`. [src:git-diff]
- cells:
  - Edit `app.txt` again (v2 -> v3)
  - Shows v2 -> v3
  - Shows v1 -> v2
  text: Unstaged and staged diffs report two separate differences simultaneously. [src:git-diff]
- cells:
  - '`git commit -m "v2"`'
  - Shows v2 -> v3
  - Empty
  text: '`HEAD` catches up to v2; only the unstaged v2 -> v3 edit remains. [src:git-diff]'
```

## The trap

Adding a pattern like `.env` to `.gitignore` does NOT stop Git from tracking a file that was already committed earlier. `.gitignore` applies only to untracked files. To stop tracking an already-committed file without deleting it from your disk, run `git rm --cached .env` and commit that removal (and rotate any secret that entered history). [src:gitignore-doc]

## Quick checks

```quarry-quick
- id: git-and-command-line/git-snapshots-and-history/reading-diffs-logs-and-gitignore/why-git-diff-empty
  q: You edited `notes.txt`, ran `git add notes.txt`, and then ran `git diff`, which printed nothing. Why is it empty, and which command shows your staged changes?
  a: '`git diff` compares the working tree to the staging area, which now match; run `git diff --staged` to compare staged changes against `HEAD`.'
  why: Once a change is staged, the difference lives between the staging area and the last commit, not between the working tree and staging.
  cite: git-diff
- id: git-and-command-line/git-snapshots-and-history/reading-diffs-logs-and-gitignore/ignore-already-tracked
  q: 'You added `secrets.env` to `.gitignore`, yet Git still reports `modified: secrets.env` because it was committed last week. How do you untrack it without deleting the local file?'
  a: Run `git rm --cached secrets.env` and commit the change.
  why: '`.gitignore` only ignores untracked paths; `git rm --cached` removes the file from Git''s index while keeping the file in your working tree.'
  cite: gitignore-doc
```
