---
id: b8751ab0-059b-5346-b498-07c202eaee12
slug: vim-modal-editing-and-nano
title: Terminal editing with vim and nano
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/editors-text-and-shell-scripts/vim-modal-editing-and-nano
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: vim-docs
    publisher: Vim Project
    title: 'Vim Documentation: User Manual (usr_02 to usr_04)'
    url: https://vimhelp.org/
    accessed: "2026-12-09"
    license: Vim license
  - id: gnu-nano
    publisher: GNU Project
    title: GNU nano Command Manual
    url: https://www.nano-editor.org/dist/latest/nano.html
    accessed: "2026-12-09"
    license: GFDL 1.3
  - id: mit-editors
    publisher: Massachusetts Institute of Technology
    title: 'MIT Missing Semester: Editors (Vim)'
    url: https://missing.csail.mit.edu/2020/editors/
    accessed: "2026-12-09"
    license: CC BY-NC-SA 4.0
---

# Terminal editing with vim and nano

## In plain words

Over an SSH session with no graphical desktop, configuration edits happen inside a **terminal text editor**, most commonly **nano** (a modeless editor) or **vim** (or `vi`, present on most Unix hosts, using **modal editing**). [src:vim-docs] [src:gnu-nano]

**nano** opens directly into typing mode and displays its shortcut legend along the bottom bar (`^` stands for `Ctrl`): press `Ctrl+W` to search, `Ctrl+O` then `Enter` to confirm the filename and write the file, and `Ctrl+X` to exit. [src:gnu-nano]

**vim** separates editing into modes so keyboard letters act as editing verbs rather than typed characters outside Insert mode: **Normal mode** (the default, reachable via `Esc` from Insert, Visual, or under default settings without `x` in `cpoptions` from Command-line mode, or via `Ctrl+\ Ctrl+N` from Terminal-Job mode) moves (`h`/`j`/`k`/`l`, `w` next word, `gg` top, `G` bottom), deletes (`dd` line, `dw` word), copies (`yy` line), pastes (`p`), and undoes (`u`); **Insert mode** (`i`, `a`, `o`) types text; **Visual mode** (`v`) selects regions; and **Command-line mode** (`:`) saves (`:w`), writes and closes the current window (`:wq`), forces the current window to close (`:q!`, or `:qa!` for all windows), or runs regex search-and-replace (`:%s/old/new/gc`). [src:vim-docs] [src:mit-editors]

## Picture

```quarry-visual
caption: Vim switches from Normal mode into Insert, Visual, or Command-line mode (`:`); under default settings (without `x` in `cpoptions`), `Esc` returns to Normal mode (canceling an unexecuted command), while `Enter` on a successful `:wq` or `:q!` closes the current window, returning to Normal if another tab page exists or another non-help, non-preview window remains on the current tab page, and exiting Vim only when it closes the last such window on the only tab page. [src:vim-docs]
alt: 'A state diagram starting at Normal mode, branching to Insert (i / a / o), Visual (v), and Command (colon); pressing Esc cancels Command mode, and pressing Enter executes the command: a command like :w or a failed command returns to Normal mode leaving the window open, while a successful :wq or :q! closes the current window (CloseWindow), returning to Normal if another tab page exists or another non-help, non-preview window remains on the current tab page, and exiting Vim only when it closes the last such window on the only tab page. [src:vim-docs]'
drawing:
  kind: mermaid
  params:
    source: |-
      stateDiagram-v2
        [*] --> Normal
        Normal --> Insert : i / a / o
        Insert --> Normal : Esc
        Normal --> Visual : v
        Visual --> Normal : Esc
        Normal --> Command : colon
        Command --> Normal : Esc (cancel), write, or failed cmd
        Command --> CloseWindow : Enter (successful wq or q!)
        CloseWindow --> Normal : another tab or edit window remains
        CloseWindow --> [*] : last edit window on only tab
    title: Vim modal editing transitions
  alt: 'Mermaid state diagram of Vim modes: Normal branches to Insert (i/a/o), Visual (v), and Command (:); Esc cancels, :w or failed commands return to Normal, and successful :wq or :q! transitions to CloseWindow (returning to Normal if another tab page exists or another non-help, non-preview window remains on this tab page, or exiting Vim when it closes the last such window on the only tab page). [src:vim-docs]'
```

![Mermaid state diagram of Vim modes: Normal branches to Insert (i/a/o), Visual (v), and Command (:); Esc cancels, :w or failed commands return to Normal, and successful :wq or :q! transitions to CloseWindow (returning to Normal if another tab page exists or another non-help, non-preview window remains on this tab page, or exiting Vim when it closes the last such window on the only tab page).](./assets/diagrams/vim-modal-editing-and-nano-picture-1.svg)

## Why it works

Minimal recovery images, embedded Linux devices, and containers frequently omit `nano` yet include `vi` or `vim`, and tools such as `visudo` and `crontab -e` launch the configured terminal editor. [src:mit-editors] Ten `vim` motions and commands cover opening a file at a specific line number (`+42`), searching, undoing, and prompting for confirmation on each substitution match with `c`. [src:vim-docs]

## The rule

Set `export EDITOR=vim` (and `export VISUAL=vim` where tools such as `crontab -e` or `visudo` prefer `VISUAL` over `EDITOR`), open root-owned system files with `sudoedit` rather than running the editor as `root`, and in `vim` return to Normal mode before issuing `:w`, `:wq`, or `:q!` commands (or use `nano` when available). [src:vim-docs] [src:gnu-nano]

## How to do it

1. Choose your default terminal editor in the shell with `export EDITOR=vim` and `export VISUAL=vim` (or override both for a single root-owned edit with `VISUAL=nano EDITOR=nano sudoedit /etc/hosts`). [src:gnu-nano] [src:vim-docs]
2. From a shell prompt, open a writable file at a specific line in `vim` with `vim +42 ~/app.conf` (use `sudoedit` for root-owned files) and press `/` followed by a word and `Enter` to search (`n` next match). [src:vim-docs]
3. In `vim`, press `i` to insert before the cursor (or `o` to open a new line below), type changes, and press `Esc` to return to Normal mode. [src:vim-docs]
4. In `vim` Normal mode, delete a line with `dd`, duplicate a line with `yy` then `p`, and undo edits step by step with `u` (`Ctrl+R` redoes). [src:vim-docs]
5. From `vim` Normal mode, type `:%s/8080/9090/gc` and press `Enter` (`:` enters Command-line mode; `%` = whole file, `g` = all matches on each line under default settings, `c` = confirm each change). [src:vim-docs]

## Worked example

```quarry-example
- id: linux/editors-text-and-shell-scripts/vim-modal-editing-and-nano/configure-editor-and-vim-ex
  title: Set EDITOR and run a non-interactive substitution and write in Vim Ex mode
  code: |-
    export EDITOR=vim
    printf 'server {\n    listen 80;\n    server_name example.internal;\n}\n' > site.conf
    vim -u NONE -es -c '%s/listen 80;/listen 8080;/g' -c 'wq' site.conf
    cat site.conf
  stdin: ""
  output: |
    server {
        listen 8080;
        server_name example.internal;
    }
  text: The snippet creates `site.conf` with `listen 80;`, runs the Ex-mode substitution `%s/listen 80;/listen 8080;/g` and writes the modified file with `wq` via `-es`, and prints the resulting contents. [src:vim-docs]
```

## Trace

```quarry-trace
caption: Compare essential `vim` and `nano` actions side by side [src:vim-docs] [src:gnu-nano]
columns:
- Task
- vim (from Normal mode)
- nano
rows:
- cells:
  - Save file
  - '`:w` + `Enter`'
  - '`Ctrl+O` + `Enter`'
  text: Writes the current buffer to disk while keeping the file open in the editor. [src:vim-docs]
- cells:
  - Save and quit
  - '`:wq` followed by `Enter`, or `ZZ` from Normal mode'
  - '`Ctrl+O`, `Enter` to confirm filename, then `Ctrl+X`'
  text: In `vim`, `:x` writes the buffer only if it was modified, then closes the current window. [src:vim-docs]
- cells:
  - Quit without saving
  - '`:q!` + `Enter` (or `:qa!` for all windows)'
  - '`Ctrl+X`, then `N` if prompted to save'
  text: Closes without writing changes (in `vim`, `:q!` forces the current window to close and exits when it is the last window, while `:qa!` closes all windows without saving; in `nano`, `Ctrl+X` exits directly without a prompt if the buffer is unmodified). [src:vim-docs] [src:gnu-nano]
- cells:
  - Search forward / next
  - Type `/pattern` and press `Enter`, then `n`
  - '`Ctrl+W`, type pattern and press `Enter`, then `Alt+W`'
  text: In `vim`, `?pattern` followed by `Enter` searches backward and `N` reverses match direction. [src:vim-docs]
```

## The trap

Opening a root-owned `/etc` file in `vim` without elevated privileges sets `readonly` and permits editing the in-memory buffer despite the `W10` readonly warning, until `:w` fails with `E45` and `:w!` fails with `E212: Can't open file for writing`. Pasting indented YAML or config text into `vim` with `autoindent` enabled adds extra leading spaces unless you run `:set paste` first (or use a terminal with bracketed paste). Prefer `sudoedit /etc/...` (`sudo -e`) over `sudo vim /etc/...`: whereas `sudo vim` runs the `vim` editor process itself with elevated privileges, `sudoedit` copies the file to a temporary path, launches your editor as your normal unprivileged user, and copies the modified file back with elevated privileges only after the editor exits. [src:vim-docs] [src:mit-editors]

## Quick checks

```quarry-quick
- id: linux/editors-text-and-shell-scripts/vim-modal-editing-and-nano/vim-quit-discard
  q: You accidentally deleted several lines in `vim` while in Insert mode in a single-window session and want to exit without saving any changes. What keys do you press?
  a: Press `Esc` (to return to Normal mode), then type `:q!` and press `Enter` to quit the last window without saving (use `:qa!` to quit all windows without saving).
  why: Typing `:q!` without pressing `Esc` first inserts those characters into the file while in Insert mode, and plain `:q` refuses to close a buffer with unsaved changes unless `!` overrides the check.
  cite: vim-docs
- id: linux/editors-text-and-shell-scripts/vim-modal-editing-and-nano/vim-confirm-replace
  q: What does each flag in the `vim` command `:%s/http:/https:/gc` mean?
  a: '`%` selects every line in the buffer, `g` considers every match on each line under default settings (rather than only the first), and `c` asks for confirmation before each replacement.'
  why: '`%` is a line-range shorthand for `1,$` (without it, `:s` operates only on the current line); omitting `g` stops after the first match per line under default settings; and combining `gc` steps through every match across the file one prompt at a time.'
  cite: vim-docs
- id: linux/editors-text-and-shell-scripts/vim-modal-editing-and-nano/why-sudoedit
  q: In `vim` Normal mode, you want to add a new line below the cursor to type a directive, then later delete a single word in Normal mode, undo that deletion, and finally redo the deletion. Which keystrokes perform those four steps?
  a: Press `o` to open a new line below the cursor in Insert mode (then `Esc` to return to Normal mode), `dw` to delete a word, `u` to undo the deletion, and `Ctrl+R` to redo it.
  why: Unlike `i` (which inserts before the cursor on the same line) and `dd` (which removes an entire line), `o` and `dw` target a new line below and a single word respectively, while `Ctrl+R` reverses the previous `u` undo.
  cite: vim-docs
```
