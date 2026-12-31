---
id: "14c2dc66-7843-57b4-bfad-19dcc2ba484b"
slug: writing-safe-bash-scripts
title: Defensive Bash scripts and debugging
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/editors-text-and-shell-scripts/writing-safe-bash-scripts
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: gnu-bash-script
    publisher: GNU Project
    title: 'GNU Bash Reference Manual: The Set Builtin and Shell Scripts'
    url: https://www.gnu.org/software/bash/manual/bash.html
    accessed: "2026-12-09"
    license: GFDL 1.3
  - id: mit-shell
    publisher: Massachusetts Institute of Technology
    title: 'MIT Missing Semester: Shell Tools and Scripting'
    url: https://missing.csail.mit.edu/2020/shell-tools/
    accessed: "2026-12-09"
    license: CC BY-NC-SA 4.0
  - id: linuxcommand-errors
    publisher: William Shotts, LinuxCommand.org
    title: 'Writing shell scripts, Lesson 14: Errors and Signals and Traps (Oh My!), Part 1'
    url: https://linuxcommand.org/lc3_wss0140.php
    accessed: "2026-12-24"
    license: Verbatim copying and distribution permitted
  - id: linuxcommand-traps
    publisher: William Shotts, LinuxCommand.org
    title: 'Writing shell scripts, Lesson 15: Errors and Signals and Traps (Oh, My!), Part 2'
    url: https://linuxcommand.org/lc3_wss0150.php
    accessed: "2026-12-24"
    license: Verbatim copying and distribution permitted
  - id: gnu-grep
    publisher: GNU Project
    title: GNU Grep Manual
    url: https://www.gnu.org/software/grep/manual/grep.html#Exit-Status
    accessed: "2026-12-24"
    license: GFDL 1.3
    section: "2.3 Exit Status"
  - id: coreutils-mktemp
    publisher: GNU Project
    title: 'GNU Coreutils: mktemp, create temporary file or directory'
    url: https://www.gnu.org/software/coreutils/manual/html_node/mktemp-invocation.html
    accessed: "2026-12-24"
    license: GFDL 1.3
  - id: coreutils-options
    publisher: GNU Project
    title: 'GNU Coreutils: Common options'
    url: https://www.gnu.org/software/coreutils/manual/html_node/Common-options.html
    accessed: "2026-12-24"
    license: GFDL 1.3
  - id: shellcheck-readme
    publisher: ShellCheck project
    title: 'ShellCheck: a shell script static analysis tool'
    url: https://github.com/koalaman/shellcheck
    accessed: "2026-12-24"
    license: GPLv3
  - id: shellcheck-ls-loop
    publisher: ShellCheck project
    title: 'ShellCheck Wiki, SC2045: Iterating over ls output is fragile. Use globs.'
    url: https://www.shellcheck.net/wiki/SC2045
    accessed: "2026-12-24"
    license: All rights reserved
---

# Defensive Bash scripts and debugging

## In plain words

A **Bash script** commonly starts with a portable **shebang** (`#!/usr/bin/env bash`), enables strict failure options (`set -euo pipefail`) when appropriate, quotes expansions where word splitting or pathname expansion is unintended (`"$var"`, `"$@"`), structures logic with `[[ ... ]]` conditionals, loops, and `local` function variables, and registers cleanup for temporary files with `trap`. [src:mit-shell] [src:gnu-bash-script] [src:linuxcommand-traps]

By default, Bash continues after a failed command, expands unset variable names to empty strings, and sets a pipeline's exit status to that of its last command. [src:linuxcommand-errors] [src:gnu-bash-script] Enabling `set -euo pipefail` changes all three behaviors: `-e` exits on non-zero exit codes where `errexit` applies, `-u` aborts on unset variables, and `-o pipefail` returns the exit status of the rightmost non-zero stage in a pipeline, or `0` if every stage succeeds. Handle expected non-zero exits explicitly (`if cmd; then ...` or `cmd || fallback`). [src:gnu-bash-script]

Inside Bash, `[[ ... ]]` suppresses word splitting and pathname expansion on its operands, supports regex matching (`=~`), and allows `&&` and `||` directly. [src:gnu-bash-script] Declare variables inside functions with `local` so they do not overwrite globals, iterate over arguments with `for f in "$@"`, iterate over matching files with `for f in *.log` (enabling `shopt -s nullglob` if zero matches should produce an empty list rather than the literal string `*.log`), read lines with `while IFS= read -r line || [[ -n $line ]]`, and register `trap 'rm -rf -- "$tmp"' EXIT` so temporary directories are removed when the script exits. [src:gnu-bash-script] [src:mit-shell] [src:linuxcommand-traps] Trace execution with `bash -x script.sh` and lint statically with `shellcheck`. [src:gnu-bash-script] [src:shellcheck-readme]

## Picture

```quarry-visual
caption: In this example pattern, the script enables `set -euo pipefail`, creates a temporary workspace and registers an `EXIT` trap, and validates its arguments (choosing exit status `1` on invalid usage); Bash runs the `EXIT` trap on ordinary shell exit after registration (including exits caused by `errexit`), though `SIGKILL` prevents the trap from running. [src:gnu-bash-script] [src:linuxcommand-traps]
alt: 'A top-down flowchart: Start (set -euo pipefail) to mktemp -d + register EXIT trap to Args valid? to No goes to Print usage + exit 1 (example status) to EXIT trap cleanup; Yes goes to Run quoted cmds to On shell exit also goes to EXIT trap cleanup.'
drawing:
  kind: mermaid
  params:
    source: |-
      flowchart TD
        S[Start: set -euo pipefail] --> M[mktemp -d + register EXIT trap]
        M --> A{Args valid?}
        A -->|No| E[Print usage + exit 1]
        A -->|Yes| W[Run quoted cmds]
        E --> T[EXIT trap cleanup]
        W -->|On shell exit| T
    title: Defensive Bash script lifecycle
  alt: 'Flowchart of a defensive Bash script: set -euo pipefail, mktemp -d with EXIT trap registration, argument check branching to usage plus exit 1 or quoted commands, both converging on EXIT trap cleanup.'
```

![Flowchart of a defensive Bash script: set -euo pipefail, mktemp -d with EXIT trap registration, argument check branching to usage plus exit 1 or quoted commands, both converging on EXIT trap cleanup.](./assets/diagrams/writing-safe-bash-scripts-picture-1.svg)

## Why it works

Without explicit error handling, a failed `cd /srv/tmp` lets a following `rm -rf *` operate in the wrong working directory, and a pipeline whose upstream backup command fails while `gzip` succeeds can exit `0` and leave a truncated archive. [src:linuxcommand-errors] [src:gnu-bash-script] Enabling `set -euo pipefail` makes Bash stop on those failures (aborting when an unset parameter expands or when a command or pipeline exits non-zero where `errexit` applies, unless tested in `if`/`while` or on the left of `||`), while `shellcheck`, a static analysis tool, flags quoting and syntax bugs. [src:gnu-bash-script] [src:shellcheck-readme]

## The rule

Enable `set -euo pipefail` when a script should halt on unexpected failures and wrap commands that may legitimately exit non-zero (such as `grep` finding no matches) with `if` or `|| status=$?` [src:gnu-bash-script] [src:gnu-grep]; keep word splitting off by quoting expansions (especially `"$@"` and filenames) and attach temporary-directory `EXIT` cleanup immediately after `mktemp -d`. [src:gnu-bash-script] [src:coreutils-mktemp] [src:linuxcommand-traps]

## How to do it

1. Start scripts with `#!/usr/bin/env bash`, enable options such as `set -euo pipefail` when appropriate, create any temporary workspace with `tmp=$(mktemp -d)`, and immediately attach `trap 'rm -rf -- "$tmp"' EXIT` so it is removed on shell exit. [src:mit-shell] [src:coreutils-mktemp] [src:gnu-bash-script]
2. Validate required arguments before running main work (for example, `[[ $# -ge 1 ]] || { echo "Usage: $0 DIR" >&2; exit 1; }` or assign `target="${1:?Pass a target directory}"`). [src:gnu-bash-script]
3. Quote variable expansions where word splitting or globbing would be unintended (`wc -l -- "$file"`) and use `--` to end options before filenames that might start with `-`. [src:gnu-bash-script] [src:coreutils-options]
4. Read lines verbatim using `while IFS= read -r line || [[ -n $line ]]; do ...; done < file`, where `IFS=` preserves leading and trailing whitespace, `-r` disables backslash escapes, and the `[[ -n $line ]]` test keeps a last line that has no newline. [src:gnu-bash-script]
5. Debug scripts with `bash -n script.sh` (syntax check only), `bash -x script.sh` (execution trace), and `shellcheck script.sh` (static analysis). [src:gnu-bash-script] [src:shellcheck-readme]

## Worked example

```quarry-example
- id: linux/editors-text-and-shell-scripts/writing-safe-bash-scripts/defensive-backup-function
  title: A defensive Bash script with strict mode, local variables, quoting, and EXIT trap
  code: |-
    cat <<'EOF' > check_dir.sh
    #!/usr/bin/env bash
    set -euo pipefail

    tmp_dir=$(mktemp -d)
    trap 'rm -rf -- "$tmp_dir"' EXIT

    check_dir() {
      local target="$1"
      if [[ ! -d "$target" ]]; then
        echo "Missing directory: $target" >&2
        return 1
      fi
      printf 'OK: %s\n' "$target"
    }

    check_dir "${1:?Pass a target directory}"
    EOF
    mkdir -p ./sample_conf
    bash check_dir.sh ./sample_conf
  stdin: ""
  output: |
    OK: ./sample_conf
  text: The example writes `check_dir.sh`, creates `./sample_conf`, and runs `bash check_dir.sh ./sample_conf`. Inside the script, `${1:?...}` prints `Pass a target directory` on stderr and exits if argument 1 is missing, `local target` keeps `target` scoped to `check_dir`, `[[ ! -d "$target" ]]` is true when the argument is not an existing directory, and the `EXIT` trap removes `$tmp_dir` when the script exits.
```

## Trace

```quarry-trace
caption: Trace how each option in `set -euo pipefail` and `bash -x` changes Bash behavior
columns:
- Option
- Without it
- With it
rows:
- cells:
  - '`set -e`'
  - An ordinary command's non-zero status does not by itself terminate the script (explicit exits and other fatal errors can still end it) [src:gnu-bash-script]
  - Exits on a non-zero status only where `errexit` applies [src:gnu-bash-script]
  text: Exceptions include commands tested by `if` or `while`, statuses inverted by `!`, the left-hand `cmd` of a `cmd || fallback` list (a failure in `fallback` can trigger `errexit` when the list runs outside another exempt context), and individual non-final pipeline stages (with `pipefail`, a failed non-final stage can make the pipeline as a whole return non-zero). [src:gnu-bash-script]
- cells:
  - '`set -u`'
  - If `$TAREGT_DIR` is unset, it expands to an empty string (if set, it uses its value) [src:gnu-bash-script]
  - Triggers an `unbound variable` error during expansion, before the command runs [src:gnu-bash-script]
  text: Catches an unset variable typo during expansion before `rm -rf "$TAREGT_DIR/"` can evaluate to `rm -rf "/"`. [src:gnu-bash-script] [src:linuxcommand-errors]
- cells:
  - '`set -o pipefail`'
  - '`false | true` returns exit status `0` [src:gnu-bash-script] [src:mit-shell]'
  - '`false | true` returns non-zero status `1` [src:gnu-bash-script] [src:mit-shell]'
  text: Under `set -eo pipefail`, wrap a pipeline whose upstream failure should be inspected rather than aborting immediately with `if` or `|| status=$?` so you can branch on the rightmost failing stage's exit code. [src:gnu-bash-script]
- cells:
  - '`bash -x`'
  - Execution tracing is off by default; commands still produce normal output and diagnostics [src:gnu-bash-script]
  - Traces simple commands and certain control constructs after expansion, prefixing each trace line with `PS4` (default `+ `, with repeated `+` at deeper levels) [src:gnu-bash-script]
  text: Shows expanded simple commands and variable values using the `PS4` trace prefix during debugging (along with `for`, `case`, `select` and arithmetic `for` commands). [src:gnu-bash-script]
```

## The trap

Parsing `ls` output in a loop (`for f in $(ls *.log)`) splits filenames on spaces and re-expands glob characters; loop over globs directly (`for f in *.log; do ...`) instead. [src:shellcheck-ls-loop] Also watch for `set -e` with `grep`: `grep` exits `1` when zero lines match and `2` (or greater than `1`) on errors such as an unreadable file. Writing `matches=$(grep -c ERR app.log)` aborts under `set -e` on zero matches, while `|| true` also suppresses status `2` errors; capture the status instead (`status=0; matches=$(grep -c ERR app.log) || status=$?`) and treat `[[ $status -eq 1 ]]` as zero matches while failing on `[[ $status -gt 1 ]]`. [src:gnu-grep] [src:gnu-bash-script] [src:mit-shell]

## Quick checks

```quarry-quick
- id: linux/editors-text-and-shell-scripts/writing-safe-bash-scripts/set-u-unbound-var
  q: With `work_dir` initially unset and `set -u` enabled, a script defines `setup() { local work_dir="/tmp/job"; }`, calls `setup`, and then runs `echo "$work_dir"`. What happens at `echo "$work_dir"`, and how would behavior differ if `local` were omitted?
  a: With `local`, `work_dir` exists only inside `setup`, so once `setup` returns it is unset in the caller and `set -u` aborts `echo "$work_dir"` with an unbound-variable error. Without `local`, `work_dir` is assigned globally and `echo "$work_dir"` prints `/tmp/job`.
  why: When a function returns, Bash gives each `local` name back the state it had in the caller, which here is unset.
  cite: gnu-bash-script
- id: linux/editors-text-and-shell-scripts/writing-safe-bash-scripts/pipefail-behavior
  q: With `set -eo pipefail` enabled, a script runs `status=0; (exit 2) | (exit 1) | true || status=$?`. Does the script exit early, and what value is stored in `status`?
  a: The script does not exit early because the pipeline sits on the left side of `||` (where `errexit` does not trigger) and the right-hand assignment `status=$?` succeeds. Under `pipefail`, the pipeline returns the exit status of the rightmost failing stage, so `status` is `1`.
  why: Capturing `$?` with `|| status=$?` lets a script under `set -eo pipefail` inspect non-zero exit codes (such as distinguishing `grep` status `1` for no match from status `2` for an error) while `pipefail` surfaces the rightmost failing pipeline stage.
  cite: gnu-bash-script
- id: linux/editors-text-and-shell-scripts/writing-safe-bash-scripts/safe-file-loop
  q: 'A Bash script forwards its arguments with `ls -l -- "$@"` versus `ls -l -- $@`, and is invoked as `./show.sh "my report.txt" "q4.pdf"`. How do those two versions behave differently, and what happens if the script runs `: "${1:?Pass at least one file}"` with no arguments?'
  a: 'Quoted `"$@"` preserves each positional argument as its own word (`my report.txt` and `q4.pdf`), whereas unquoted `$@` splits `my report.txt` into `my` and `report.txt`. With no arguments, `: "${1:?Pass at least one file}"` writes `Pass at least one file` to stderr and exits non-zero.'
  why: Double-quoting `"$@"` keeps spaces inside individual filenames intact across wrapper scripts, while `${1:?...}` aborts the script with a diagnostic on stderr when a required parameter is missing or empty; the `:` command does nothing with a value that is there.
  cite: gnu-bash-script
```
