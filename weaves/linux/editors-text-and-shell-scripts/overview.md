---
id: a5fb6912-c6f1-5355-ad0d-c935dd58b009
slug: overview
title: Editors, text, and shell scripts
version: "1.0.0"
contentType: reference
publishing:
  license: CC-BY-4.0
quarry:
  id: linux/editors-text-and-shell-scripts
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  lessons:
  - vim-modal-editing-and-nano
  - environment-variables-and-profiles
  - regex-grep-sed-and-awk-pipelines
  - writing-safe-bash-scripts
---

# Editors, text, and shell scripts

## The story

Edit configuration files with vim and nano, control exported environment variables and shell startup profiles, transform log streams with regular expressions, grep, sed, and awk, and write defensive Bash scripts.

## Vocabulary

```quarry-vocab
- id: modal-editor
  term: modal editor
  plain: A text editor such as vim where keystrokes are navigation or commands in Normal mode and become typed text in modes such as Insert mode.
- id: environment-variable
  term: environment variable
  plain: A key-value setting marked with export so child processes inherit it from the shell, such as PATH, EDITOR, or LANG.
- id: extended-regex
  term: POSIX Extended Regular Expression
  plain: A pattern language used by grep -E and awk where +, ?, |, and () work as operators without backslash escaping.
- id: stream-editor
  term: stream editor
  plain: A non-interactive filter such as sed or awk that transforms text line by line from stdin or files onto stdout.
- id: strict-mode
  term: Bash strict mode
  plain: Enabling set -euo pipefail in a Bash script so that most unhandled command failures, unset variables, and failed pipeline stages stop execution.
```
