---
id: "14c04eac-43c7-5974-880e-b62f8c26f09b"
slug: git-config-ssh-keys-and-commits
title: Configure Git, SSH keys, and commits
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: git-and-command-line/git-snapshots-and-history/git-config-ssh-keys-and-commits
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: pro-git-setup
    publisher: Scott Chacon & Ben Straub / Git Project
    title: 'Pro Git (2nd ed.): First-Time Git Setup'
    url: https://git-scm.com/book/en/v2/Getting-Started-First-Time-Git-Setup
    accessed: "2026-12-09"
    license: CC BY-NC-SA 3.0
  - id: pro-git-recording
    publisher: Scott Chacon & Ben Straub / Git Project
    title: 'Pro Git (2nd ed.): Recording Changes to the Repository'
    url: https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository
    accessed: "2026-12-09"
    license: CC BY-NC-SA 3.0
  - id: openssh-keygen
    publisher: OpenBSD Project
    title: 'OpenSSH Manual: ssh-keygen(1)'
    url: https://man.openbsd.org/ssh-keygen.1
    accessed: "2026-12-09"
    license: ISC / BSD
  - id: pro-git-version-control
    publisher: Scott Chacon & Ben Straub / Git Project
    title: 'Pro Git (2nd ed.): About Version Control'
    url: https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control#_distributed_version_control_systems
    accessed: "2026-12-24"
    license: CC BY-NC-SA 3.0
    section: Distributed Version Control Systems
  - id: pro-git-what-is-git
    publisher: Scott Chacon & Ben Straub / Git Project
    title: 'Pro Git (2nd ed.): What is Git?'
    url: https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F
    accessed: "2026-12-25"
    license: CC BY-NC-SA 3.0
  - id: gitlab-ssh
    publisher: GitLab
    title: 'GitLab Docs: Use SSH keys with GitLab'
    url: https://docs.gitlab.com/user/ssh/
    accessed: "2026-12-25"
    license: CC BY-SA 4.0
  - id: openbsd-chmod
    publisher: OpenBSD Project
    title: 'OpenBSD manual pages: chmod(1)'
    url: https://man.openbsd.org/chmod.1#Absolute_modes
    accessed: "2026-12-25"
    license: All rights reserved
    section: Absolute modes
  - id: swc-git-repository
    publisher: Software Carpentry
    title: 'Version Control with Git: Creating a Repository'
    url: https://swcarpentry.github.io/git-novice/03-create.html
    accessed: "2026-12-25"
    license: CC BY 4.0
  - id: pro-git-internals
    publisher: Scott Chacon & Ben Straub / Git Project
    title: 'Pro Git (2nd ed.): Git Internals - Plumbing and Porcelain'
    url: https://git-scm.com/book/en/v2/Git-Internals-Plumbing-and-Porcelain
    accessed: "2026-12-25"
    license: CC BY-NC-SA 3.0
  - id: git-data-model
    publisher: Git Project
    title: 'Git Reference Manual: gitdatamodel'
    url: https://git-scm.com/docs/gitdatamodel
    accessed: "2026-12-25"
    license: GPL-2.0
  - id: pro-git-remotes
    publisher: Scott Chacon & Ben Straub / Git Project
    title: 'Pro Git (2nd ed.): Working with Remotes'
    url: https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes#_pushing_remotes
    accessed: "2026-12-23"
    license: CC BY-NC-SA 3.0
    section: Pushing to Your Remotes
  - id: ssh-userauth
    publisher: IETF
    title: 'RFC 4252: The Secure Shell (SSH) Authentication Protocol'
    url: https://www.rfc-editor.org/rfc/rfc4252.html#section-7
    accessed: "2026-12-24"
    license: IETF Trust Legal Provisions
    section: "7. Public Key Authentication Method: \"publickey\""
  - id: openssh-features
    publisher: OpenBSD Project
    title: 'OpenSSH: Features'
    url: https://www.openssh.org/features.html
    accessed: "2026-12-25"
    license: All rights reserved
  - id: git-init
    publisher: Git Project
    title: 'Git Reference Manual: git-init'
    url: https://git-scm.com/docs/git-init#Documentation/git-init.txt--bbranch-name
    accessed: "2026-12-25"
    license: GPL-2.0
    section: -b <branch-name>
---

# Configure Git, SSH keys, and commits

## In plain words

Git is a distributed version control system that records a project's history as a chain of **snapshots** rather than per-file patch lists. [src:pro-git-version-control] [src:pro-git-what-is-git] You configure your identity before your first commit, generate an SSH key pair for authenticating to a remote host, and move file changes through the working tree, the **staging area**, and the local repository. [src:pro-git-setup] [src:gitlab-ssh] [src:pro-git-what-is-git]

Configure your name, email, default branch, and editor once with `git config --global` (`user.name`, `user.email`, `init.defaultBranch main`, and `core.editor`). [src:pro-git-setup] Inside an existing repository, omit `--global` to set a different name, email, or editor for that repository alone. [src:pro-git-setup] For remote repositories, generate an Ed25519 **SSH key pair** with `ssh-keygen -t ed25519`: you upload the `.pub` public key to your Git host while keeping the private key on disk with owner-only `chmod 600` permissions. [src:openssh-keygen] [src:gitlab-ssh] [src:openbsd-chmod]

Inside a project folder, `git init` creates a hidden `.git` directory that stores the repository's object database, branch pointers, and configuration. [src:pro-git-internals] [src:swc-git-repository] The recording workflow follows four steps: edit files in the working tree, inspect changes with `git status`, stage chosen files with `git add`, and record an immutable snapshot with `git commit -m "message"`. [src:pro-git-recording] [src:git-data-model]

## Picture

```quarry-visual
caption: Changes move from working tree to staging area, local .git repo, and remote host. [src:pro-git-what-is-git] [src:pro-git-remotes]
alt: A top-down flowchart showing Working tree linked by git add to Staging area, linked by git commit to Local .git repo, linked by git push over SSH to Remote host.
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        W[Working tree] -->|git add| S[Staging area]
        S -->|git commit| L[(Local .git repo)]
        L -->|git push over SSH| R[(Remote host)]
    title: Git areas from edit to remote
  alt: A top-down flowchart showing Working tree linked by git add to Staging area, linked by git commit to Local .git repo, linked by git push over SSH to Remote host.
```

![A top-down flowchart showing Working tree linked by git add to Staging area, linked by git commit to Local .git repo, linked by git push over SSH to Remote host.](./assets/diagrams/git-config-ssh-keys-and-commits-picture-1.svg)

## Why it works

Git separates the staging area from the working tree so you can edit several files and use `git add <file>` to choose which of those edits go into the next commit. [src:pro-git-recording] During SSH public-key authentication, the client signs the session identifier and its login request with the local private key, and the remote host verifies that signature with the uploaded public key, so the private key is not transmitted over the network. [src:ssh-userauth] [src:openssh-features]

## The rule

Set `user.name` and `user.email` with `git config --global` (or omit `--global` for a single repository), share only the `.pub` SSH public key, and always check `git status` before staging (`git add`) and committing (`git commit`). [src:pro-git-setup] [src:pro-git-recording] [src:gitlab-ssh]

## How to do it

1. Set your global identity, default branch, and editor: `git config --global user.name "Alex Rivera"`, `git config --global user.email "alex@example.com"`, `git config --global init.defaultBranch main`, and `git config --global core.editor nano`. [src:pro-git-setup]
2. Generate an SSH key pair with `ssh-keygen -t ed25519 -C "alex@example.com"` and accept the suggested path `~/.ssh/id_ed25519` (if it asks to overwrite an existing key, answer `n` and use that key pair). Restrict the private key's permissions to owner read and write with `chmod 600 ~/.ssh/id_ed25519`, and copy only `~/.ssh/id_ed25519.pub` to your Git host. [src:openssh-keygen] [src:openbsd-chmod] [src:gitlab-ssh]
3. Initialize a repository in your project folder with `git init`, create or edit `README.md`, and inspect its state with `git status`. [src:swc-git-repository] [src:pro-git-recording]
4. Stage specific files with `git add README.md`, run `git status` again to confirm what is staged, and commit with `git commit -m "Add project README"`.

## Worked example

```quarry-example
- id: git-and-command-line/git-snapshots-and-history/git-config-ssh-keys-and-commits/first-commit-flow
  title: Initialize a repository, stage a file, and record a commit
  code: |-
    mkdir -p ~/notes-repo && cd ~/notes-repo
    git init -b main
    git config user.name "Alex Rivera"
    git config user.email "alex@example.com"
    echo "# Notes" > README.md
    git status -s
    git add README.md
    git status -s
    git commit -m "Add initial README"
  stdin: ""
  output: |
    Initialized empty Git repository in /home/alex/notes-repo/.git/
    ?? README.md
    A  README.md
    [main (root-commit) <commit-hash>] Add initial README
     1 file changed, 1 insertion(+)
     create mode 100644 README.md
  text: The new folder goes in your home directory, which is `/home/alex` here; choose another name if you already have a `notes-repo`. `git init -b main` explicitly creates the initial `main` branch, and `git config` sets repository-local author identity for this example (use `--global` to apply across all repositories). [src:git-init] [src:pro-git-setup] The first `git status -s` shows `??` for the untracked file, `git add` copies its contents into the staging area, the second `git status -s` confirms `A  README.md` is staged, and `git commit` writes the first snapshot on `main` (printing its generated abbreviated `<commit-hash>`). [src:pro-git-recording]
```

## Trace

```quarry-trace
caption: Trace README.md across the working tree, staging area, and repository [src:pro-git-recording]
columns:
- Command
- Working tree
- Staging area
- Local repo (HEAD)
rows:
- cells:
  - '`git init -b main`'
  - empty
  - empty
  - no commits
  text: Creates the hidden `.git` folder on initial branch `main` with no tracked files yet.
- cells:
  - '`echo "# Notes" > README.md`'
  - '`README.md` (v1)'
  - empty
  - no commits
  text: The file exists on disk as untracked (`??`), not staged yet.
- cells:
  - '`git status -s`'
  - '`README.md` (v1)'
  - empty
  - no commits
  text: Status prints `?? README.md`, confirming the untracked file before staging. [src:pro-git-recording]
- cells:
  - '`git add README.md`'
  - '`README.md` (v1)'
  - '`README.md` (v1)'
  - no commits
  text: Staging captures the current content of `README.md`. [src:pro-git-recording]
- cells:
  - '`git status -s`'
  - '`README.md` (v1)'
  - '`README.md` (v1)'
  - no commits
  text: Status prints `A  README.md`, confirming the file is staged before committing. [src:pro-git-recording]
- cells:
  - '`git commit -m "Add README"`'
  - '`README.md` (v1)'
  - '`README.md` (v1)'
  - '`README.md` (v1)'
  text: Git writes a commit referencing the staged snapshot and advances the current branch (`main`, chosen by `git init -b main`) to it. [src:git-data-model] [src:git-init]
```

## The trap

Editing a file again after running `git add` does NOT update the staged copy: `git commit` records the exact version from when `git add` ran, leaving the newer edit unstaged. Always run `git status` before committing, and stage the file again if you edited it after `git add`. [src:pro-git-recording] Never paste or commit your private SSH key (`~/.ssh/id_ed25519` without `.pub`). [src:gitlab-ssh] [src:openssh-keygen]

## Quick checks

```quarry-quick
- id: git-and-command-line/git-snapshots-and-history/git-config-ssh-keys-and-commits/edit-after-add
  q: You stage `app.py` with `git add app.py`, add one more line to `app.py`, and immediately run `git commit -m "Update app"`. Is the extra line included in that commit?
  a: No. The commit stores the version captured when `git add app.py` ran; the extra line stays unstaged in the working tree.
  why: '`git add` copies the file''s content into the staging area at that moment, and a later edit does not update that copy.'
  cite: pro-git-recording
- id: git-and-command-line/git-snapshots-and-history/git-config-ssh-keys-and-commits/which-ssh-key-uploads
  q: After running `ssh-keygen -t ed25519`, you see `id_ed25519` and `id_ed25519.pub`. Which file do you upload to a Git hosting service?
  a: '`id_ed25519.pub` (the public key); `id_ed25519` stays secret on your machine.'
  why: The remote host stores your public key to verify signatures made by your private key without ever seeing the private key.
  cite: openssh-keygen
```
