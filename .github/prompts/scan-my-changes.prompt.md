---
description: "Quick security scan of staged/changed files only before commit"
---
Scan only the files that have been modified or staged for commit in this repository. Use `git diff --name-only` and `git diff --cached --name-only` to identify changed files, then run the full vulnerability analysis on just those files. Report findings in the same format as a full scan.
