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
  - id: pro-git-recording
    publisher: Scott Chacon & Ben Straub / Git Project
    title: 'Pro Git (2nd ed.): Recording Changes to the Repository'
    url: https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository
    accessed: "2026-12-23"
    license: CC BY-NC-SA 3.0
  - id: posix-diff
    publisher: The Open Group / IEEE
    title: 'IEEE Std 1003.1 (POSIX.1-2024): diff'
    url: https://pubs.opengroup.org/onlinepubs/9799919799/utilities/diff.html#tag_20_34_10_07
    accessed: "2026-12-25"
    license: All rights reserved
    section: Diff -u or -U Output Format
  - id: pro-git-history
    publisher: Scott Chacon & Ben Straub / Git Project
    title: 'Pro Git (2nd ed.): Viewing the Commit History'
    url: https://git-scm.com/book/en/v2/Git-Basics-Viewing-the-Commit-History
    accessed: "2026-12-25"
    license: CC BY-NC-SA 3.0
  - id: git-show
    publisher: Git Project
    title: 'Git Reference Manual: git-show'
    url: https://git-scm.com/docs/git-show#_description
    accessed: "2026-12-25"
    license: GPL-2.0
    section: DESCRIPTION
  - id: pro-git-what-is-git
    publisher: Scott Chacon & Ben Straub / Git Project
    title: 'Pro Git (2nd ed.): What is Git?'
    url: https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F
    accessed: "2026-12-25"
    license: CC BY-NC-SA 3.0
  - id: github-sensitive-data
    publisher: GitHub
    title: 'GitHub Docs: Removing sensitive data from a repository'
    url: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository#about-removing-sensitive-data-from-a-repository
    accessed: "2026-12-25"
    license: CC BY 4.0
    section: About removing sensitive data from a repository
---

# Read diffs, commit logs, and .gitignore

## In plain words

Three Git features inspect history and control untracked files: `git diff` compares line changes across the working tree, staging area, and `HEAD`; `git log` lists past commit snapshots in reverse chronological order; and `.gitignore` lists path patterns that Git leaves out of untracked status output and out of `git add .`. [src:git-diff] [src:git-log] [src:pro-git-recording]

Plain `git diff` compares your **working tree** against the **staging area** (showing unstaged edits). To inspect what will enter the next commit, run `git diff --staged`, which compares the staging area against `HEAD`, the last commit. Before the first commit it shows everything you have staged. [src:git-diff] Unified diff hunks open with `@@ -oldStart,count +newStart,count @@`, prefixing removed lines with `-` and added lines with `+`; a count of 1 is left out, as in `@@ -1 +1 @@`. [src:posix-diff]

`git log --oneline -n 5` prints the abbreviated hash and subject line of up to five of the newest commits, because `-n` sets the limit; `--stat` lists modified files per commit, `-p` prints patches, and `git show HASH`, with a hash from that log, displays one commit in detail. [src:git-log] [src:pro-git-history] [src:git-show] Patterns in `.gitignore` (such as `*.log`, `node_modules/`, and `.env`) exclude matching **untracked** files from `git status` and `git add .`. [src:gitignore-doc] [src:pro-git-recording]

## Picture

```quarry-visual
caption: git diff inspects unstaged edits; git diff --staged inspects what commits next. [src:git-diff]
alt: 'A top-down flowchart: Working tree connects via git diff to Staging area, which connects via git diff --staged to Last commit HEAD; beside it, Untracked file connects via .gitignore to Ignored by Git.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        W[Working tree] ---|git diff| S[Staging area]
        S ---|git diff --staged| H[Last commit HEAD]
        U[Untracked file] -->|.gitignore| X[Ignored by Git]
    title: Diff scopes and .gitignore
  alt: 'A top-down flowchart: Working tree connects via git diff to Staging area, which connects via git diff --staged to Last commit HEAD; beside it, Untracked file connects via .gitignore to Ignored by Git.'
```

![A top-down flowchart: Working tree connects via git diff to Staging area, which connects via git diff --staged to Last commit HEAD; beside it, Untracked file connects via .gitignore to Ignored by Git.](./assets/diagrams/reading-diffs-logs-and-gitignore-picture-1.svg)

## Why it works

Running `git diff --staged` shows the staged line changes in your text files before `git commit` records it as a permanent snapshot. [src:git-diff] [src:pro-git-recording] [src:pro-git-what-is-git] Ignoring build directories and local `.env` files keeps a broad `git add .` from staging them by accident. [src:gitignore-doc] [src:pro-git-recording]

## The rule

Run `git diff` for unstaged edits, `git diff --staged` for staged edits about to be committed, `git log --oneline -n 5` for compact history. List the untracked paths Git should ignore in `.gitignore`. [src:git-diff] [src:git-log] [src:gitignore-doc]

## How to do it

1. Inspect unstaged working-tree edits with `git diff`, reading `-` lines as removed and `+` lines as added. [src:git-diff]
2. After staging with `git add`, review the changes going into the next commit with `git diff --staged`.
3. Browse recent history with `git log --oneline -n 10` or copy a hash from that list to inspect one commit's diff with `git show HASH`. [src:git-log] [src:git-show]
4. Once those changes are committed, create a `.gitignore` file at the repository root listing patterns like `*.log`, `dist/`, and `.env`, then stage and commit `.gitignore` itself. [src:gitignore-doc] [src:pro-git-recording]
5. If a file was committed before being added to `.gitignore`, untrack it while keeping the local copy on disk using `git rm --cached .env`. [src:gitignore-doc] [src:pro-git-recording]

## Worked example

```quarry-example
- id: git-and-command-line/git-snapshots-and-history/reading-diffs-logs-and-gitignore/inspect-staged-diff-and-log
  title: Read a staged unified diff and compact commit log
  code: |-
    mkdir -p ~/greet-repo && cd ~/greet-repo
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
    git log --oneline --no-decorate -n 2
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
  text: 'Choose another folder name if you already have a `greet-repo`. Each commit checks `git status -s` before staging and before committing (`??` then `A ` for the new file, and ` M` then `M ` for the edit). [src:pro-git-recording] After the first commit (`<hash-1>`), editing `hello.txt` and staging it makes `git diff --staged` show the blob transition `<blob-1>..<blob-2>` and hunk `@@ -1,2 +1,2 @@`: `Hello world` (`-`) is replaced by `Hello Git` (`+`), while `Welcome` stays unchanged. [src:git-diff] [src:posix-diff] `git commit` writes `<hash-2>` and `git log --oneline --no-decorate -n 2` lists both commits newest-first, without the branch names Git adds when it prints to a terminal. [src:pro-git-recording] [src:pro-git-history]'
```

## Trace

```quarry-trace
caption: Trace what git diff and git diff --staged output after editing and staging a file already committed at v1 [src:git-diff]
columns:
- Action
- '`git diff` output'
- '`git diff --staged` output'
rows:
- cells:
  - Edit `app.txt` (line 1 -> v2)
  - Shows v1 -> v2
  - Empty
  text: The staging area and `HEAD` both hold v1, so the change sits only in the working tree.
- cells:
  - '`git add app.txt`'
  - Empty
  - Shows v1 -> v2
  text: Working tree and staging area now match, while staging differs from `HEAD`. [src:pro-git-recording] [src:git-diff]
- cells:
  - Edit `app.txt` again (v2 -> v3)
  - Shows v2 -> v3
  - Shows v1 -> v2
  text: Unstaged and staged diffs report two separate differences simultaneously. [src:pro-git-recording]
- cells:
  - '`git commit -m "v2"`'
  - Shows v2 -> v3
  - Empty
  text: '`HEAD` catches up to v2; only the unstaged v2 -> v3 edit remains. [src:pro-git-recording] [src:git-diff]'
```

## The trap

Adding a pattern like `.env` to `.gitignore` does NOT stop Git from tracking a file that was already committed earlier. `.gitignore` applies only to untracked files. [src:gitignore-doc] To stop tracking an already-committed file without deleting it from your disk, run `git rm --cached .env` and commit that removal (and rotate any secret that entered history). [src:pro-git-recording] [src:github-sensitive-data]

## Quick checks

```quarry-quick
- id: git-and-command-line/git-snapshots-and-history/reading-diffs-logs-and-gitignore/why-git-diff-empty
  q: You edited `notes.txt`, ran `git add notes.txt`, and then ran `git diff`, which printed nothing. Why is it empty, and which command shows your staged changes?
  a: '`git diff` compares the working tree to the staging area, which now match; run `git diff --staged` to compare staged changes against `HEAD`.'
  why: '`git add` copied the edited file into the staging area, so the remaining difference is between that copy and the last commit.'
  cite: git-diff
- id: git-and-command-line/git-snapshots-and-history/reading-diffs-logs-and-gitignore/ignore-already-tracked
  q: 'You added `secrets.env` to `.gitignore`, yet Git still reports `modified: secrets.env` because it was committed last week. How do you untrack it without deleting the local file?'
  a: Run `git rm --cached secrets.env` and commit the change.
  why: '`.gitignore` only ignores untracked paths; `git rm --cached` removes the file from Git''s index while keeping the file in your working tree.'
  cite: gitignore-doc
```
