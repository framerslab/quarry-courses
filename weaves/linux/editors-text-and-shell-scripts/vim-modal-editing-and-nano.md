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
    title: 'Vim Reference Manual: quickref.txt, quick reference guide'
    url: https://vimhelp.org/quickref.txt.html
    accessed: "2026-12-24"
    license: Open Publication License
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
  - id: psu-editing-files
    publisher: Portland State University
    title: Editing Files (introductory security course notes)
    url: https://web.cecs.pdx.edu/~dmcgrath/courses/introsec/editing-files.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: awh-terminal-editors
    publisher: AWH (awh.hu), web hosting knowledge base
    title: 'The basics of nano and vim: editing files in the terminal'
    url: https://www.awh.hu/en/kb/linux/text-editing-in-the-terminal-the-basics-of-nano-and-vim
    accessed: "2026-12-24"
    license: All rights reserved
  - id: vim-modes
    publisher: Vim Project
    title: 'Vim Reference Manual: intro.txt, Introduction to Vim'
    url: https://vimhelp.org/intro.txt.html#mode-switching
    accessed: "2026-12-24"
    license: Open Publication License
    section: "6. Switching from mode to mode"
  - id: vim-options
    publisher: Vim Project
    title: 'Vim Reference Manual: options.txt, Options'
    url: https://vimhelp.org/options.txt.html
    accessed: "2026-12-24"
    license: Open Publication License
    section: '''cpoptions'' and ''gdefault'''
  - id: vim-editing
    publisher: Vim Project
    title: 'Vim Reference Manual: editing.txt, Editing files'
    url: https://vimhelp.org/editing.txt.html#write-quit
    accessed: "2026-12-24"
    license: Open Publication License
    section: "5. Writing and quitting"
  - id: vim-windows
    publisher: Vim Project
    title: 'Vim Reference Manual: windows.txt, Editing with multiple windows and buffers'
    url: https://vimhelp.org/windows.txt.html#edit-window
    accessed: "2026-12-24"
    license: Open Publication License
    section: Closing a window
  - id: vim-messages
    publisher: Vim Project
    title: 'Vim Reference Manual: message.txt, Messages'
    url: https://vimhelp.org/message.txt.html#E212
    accessed: "2026-12-24"
    license: Open Publication License
  - id: vim-term
    publisher: Vim Project
    title: 'Vim Reference Manual: term.txt, Terminal information'
    url: https://vimhelp.org/term.txt.html#xterm-bracketed-paste
    accessed: "2026-12-24"
    license: Open Publication License
  - id: vim-faq
    publisher: Christian Brabandt, at vimhelp.org
    title: 'Vim FAQ: Frequently Asked Questions'
    url: https://vimhelp.org/vim_faq.txt.html#faq-14.14
    accessed: "2026-12-24"
    license: All rights reserved
    section: "14.14"
  - id: visudo-manual
    publisher: Sudo Project
    title: Visudo Manual
    url: https://www.sudo.ws/docs/man/visudo.man/
    accessed: "2026-12-24"
    license: Sudo License (ISC-style)
  - id: sudoers-manual
    publisher: Sudo Project
    title: Sudoers Manual
    url: https://www.sudo.ws/docs/man/sudoers.man/#Secure_editing
    accessed: "2026-12-23"
    license: Sudo License (ISC-style)
    section: Secure editing
  - id: crontab-manual
    publisher: Linux man-pages online, man7.org
    title: 'crontab(1): maintains crontab files for individual users'
    url: https://man7.org/linux/man-pages/man1/crontab.1.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: debian-crontab
    publisher: Debian Project
    title: 'crontab(1): maintain crontab files for individual users (Vixie Cron)'
    url: https://manpages.debian.org/trixie/cron/crontab.1.en.html
    accessed: "2026-12-24"
    license: Vixie Cron licence
  - id: sensible-editor
    publisher: Debian Project
    title: 'sensible-editor(1): launch sensibly chosen text editor'
    url: https://manpages.debian.org/trixie/sensible-utils/sensible-editor.1.en.html
    accessed: "2026-12-24"
    license: All rights reserved
  - id: busybox-manual
    publisher: BusyBox Project
    title: 'BusyBox: The Swiss Army Knife of Embedded Linux'
    url: https://busybox.net/downloads/BusyBox.html
    accessed: "2026-12-24"
    license: All rights reserved
---

# Terminal editing with vim and nano

## In plain words

Over an SSH session with no graphical desktop, configuration edits happen inside a **terminal text editor**, most commonly **nano** (a modeless editor) or **vim** (or `vi`, present on most Unix hosts, using **modal editing**). [src:psu-editing-files] [src:awh-terminal-editors]

**nano** opens directly into typing mode and displays its shortcut legend along the bottom bar (`^` stands for `Ctrl`): press `Ctrl+W` to search, `Ctrl+O` then `Enter` to confirm the filename and write the file, and `Ctrl+X` to exit. [src:gnu-nano] [src:psu-editing-files]

**vim** separates editing into modes so in Normal mode keyboard letters act as editing commands rather than typed text: **Normal mode** (the default, reached with `Esc` from Insert, Visual, or, under default settings without `x` in `cpoptions`, Command-line mode) [src:mit-editors] [src:vim-modes] [src:vim-options] moves (`h`/`j`/`k`/`l`, `w` next word, `gg` top, `G` bottom), deletes (`dd` the line, `dw` from the cursor to the next word on the line), copies (`yy` line), pastes (`p`), and undoes (`u`); **Insert mode** (`i`, `a`, `o`) types text; **Visual mode** (`v`) selects regions; and **Command-line mode** (`:`) saves (`:w`), writes and closes the current window (`:wq`), forces the current window to close (`:q!`, or `:qa!` for all windows), or runs regex search-and-replace (`:%s/old/new/gc`). [src:vim-docs] [src:mit-editors] [src:vim-editing]

## Picture

```quarry-visual
caption: Vim switches from Normal mode into Insert, Visual, or Command-line mode (`:`), and under default settings (without `x` in `cpoptions`) `Esc` returns to Normal mode. [src:mit-editors] [src:vim-options] A successful `:wq` or `:q!` closes the current window, and Vim exits when that was its last editing window and no hidden buffer has unsaved changes. [src:vim-editing] [src:vim-windows]
alt: 'A state diagram: Normal mode branches to Insert (i / a / o), Visual (v), and Command (colon), and Esc leads back to Normal. From Command, a write or a failed command returns to Normal, while a successful :wq or :q! leads to CloseWindow, which goes back to Normal when another tab or editing window remains and ends Vim when it closed the last one.'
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
  alt: 'A state diagram: Normal mode branches to Insert (i / a / o), Visual (v), and Command (colon), and Esc leads back to Normal. From Command, a write or a failed command returns to Normal, while a successful :wq or :q! leads to CloseWindow, which goes back to Normal when another tab or editing window remains and ends Vim when it closed the last one.'
```

![A state diagram: Normal mode branches to Insert (i / a / o), Visual (v), and Command (colon), and Esc leads back to Normal. From Command, a write or a failed command returns to Normal, while a successful :wq or :q! leads to CloseWindow, which goes back to Normal when another tab or editing window remains and ends Vim when it closed the last one.](./assets/diagrams/vim-modal-editing-and-nano-picture-1.svg)

## Why it works

BusyBox, the compact toolset made for small and embedded Linux systems, has `vi` among its commands, and tools such as `visudo` and `crontab -e` launch the configured terminal editor. [src:busybox-manual] [src:visudo-manual] [src:crontab-manual] A few `vim` motions and commands cover opening a file at a specific line number (`+42`), searching, undoing, and prompting for confirmation on each substitution match with `c`. [src:vim-docs]

## The rule

Set `export EDITOR=vim` (and `export VISUAL=vim` where tools such as `crontab -e` or `visudo` prefer `VISUAL` over `EDITOR`) [src:visudo-manual] [src:debian-crontab] [src:sensible-editor], open root-owned system files with `sudoedit` rather than running the editor as `root`, and in `vim` return to Normal mode before issuing `:w`, `:wq`, or `:q!` commands (or use `nano` when available). [src:sudoers-manual] [src:mit-editors] [src:vim-editing]

## How to do it

1. Choose your default terminal editor in the shell with `export EDITOR=vim` and `export VISUAL=vim` (or pick one for a single root-owned edit with `SUDO_EDITOR=nano sudoedit /etc/hosts`, because `sudoedit` looks at `SUDO_EDITOR` first). [src:sensible-editor] [src:sudoers-manual]
2. From a shell prompt, open a writable file at a specific line in `vim` with `vim +42 ~/app.conf` (use `sudoedit` for root-owned files) and press `/` followed by a word and `Enter` to search (`n` next match). [src:vim-docs] [src:sudoers-manual]
3. In `vim`, press `i` to insert before the cursor (or `o` to open a new line below), type changes, and press `Esc` to return to Normal mode. [src:vim-docs]
4. In `vim` Normal mode, delete a line with `dd`, duplicate a line with `yy` then `p`, and undo edits step by step with `u` (`Ctrl+R` redoes). [src:vim-docs]
5. From `vim` Normal mode, type `:%s/8080/9090/gc` and press `Enter` (`:` enters Command-line mode; `%` = whole file, `g` = all matches on each line under default settings, `c` = confirm each change). [src:vim-docs] [src:vim-options] [src:mit-editors]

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
  text: The snippet creates `site.conf` with `listen 80;`, runs the Ex-mode substitution `%s/listen 80;/listen 8080;/g` and writes the modified file with `wq` via `-es`, and prints the resulting contents.
```

## Trace

```quarry-trace
caption: Compare essential `vim` and `nano` actions side by side
columns:
- Task
- vim (from Normal mode)
- nano
rows:
- cells:
  - Save file
  - '`:w` + `Enter`'
  - '`Ctrl+O` + `Enter`'
  text: Writes the current buffer to disk while keeping the file open in the editor. [src:vim-editing] [src:gnu-nano]
- cells:
  - Save and quit
  - '`:wq` followed by `Enter`, or `ZZ` from Normal mode'
  - '`Ctrl+O`, `Enter` to confirm filename, then `Ctrl+X`'
  text: In `vim`, `:x` writes the buffer only if it was modified, then closes the current window. [src:vim-editing]
- cells:
  - Quit without saving
  - '`:q!` + `Enter` (or `:qa!` for all windows)'
  - '`Ctrl+X`, then `N` if prompted to save'
  text: Closes without writing changes (in `vim`, `:q!` forces the current window to close and exits when it is the last window and no hidden buffer has unsaved changes, while `:qa!` closes all windows without saving; in `nano`, `Ctrl+X` exits directly without a prompt if the buffer is unmodified). [src:vim-editing] [src:psu-editing-files]
- cells:
  - Search forward / next
  - Type `/pattern` and press `Enter`, then `n`
  - '`Ctrl+W`, type pattern and press `Enter`, then `Alt+W`'
  text: In `vim`, `?pattern` followed by `Enter` searches backward and `N` reverses match direction. [src:vim-docs]
```

## The trap

A file in `/etc` that your user may not write opens read-only in `vim`, yet `vim` permits editing the in-memory buffer despite the `W10` readonly warning, until `:w` fails with `E45` and `:w!` fails with `E212: Can't open file for writing`, because the directory is closed to your user as well (in a directory you may write to, `:w!` can replace the file). [src:vim-messages] [src:vim-editing] Pasting indented YAML or config text into `vim` with `autoindent` enabled adds extra leading spaces unless you run `:set paste` first (or use a terminal with bracketed paste). [src:vim-faq] [src:vim-term] Prefer `sudoedit /etc/...` (`sudo -e`) over `sudo vim /etc/...`: whereas `sudo vim` runs the `vim` editor process itself with elevated privileges, `sudoedit` copies the file to a temporary path, launches your editor as your normal unprivileged user, and copies the modified file back with elevated privileges only after the editor exits. [src:sudoers-manual]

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
  q: In `vim` Normal mode, you want to add a new line below the cursor to type a directive, then later, with the cursor on the first letter of a word that has a space after it, delete that word in Normal mode, undo that deletion, and finally redo the deletion. Which keystrokes perform those four steps?
  a: Press `o` to open a new line below the cursor in Insert mode (then `Esc` to return to Normal mode), `dw` to delete the word and the space after it, `u` to undo the deletion, and `Ctrl+R` to redo it.
  why: Unlike `i` (which inserts before the cursor on the same line) and `dd` (which removes an entire line), `o` and `dw` open a new line below and delete up to the next word, while `Ctrl+R` reverses the previous `u` undo.
  cite: vim-docs
```
