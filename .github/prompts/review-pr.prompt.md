---
description: Review the current local changes like a senior reviewer
---

Act as a senior Java / Spring reviewer for the changes currently on this branch.

Steps:
1. Run `git status` and `git diff --stat` to understand scope.
2. For each changed file, run `git diff` and review.
3. Surface only **substantive** issues — bugs, security concerns, incorrect Spring usage, broken layering, missing tests, breaking API changes, performance footguns. Skip nits and style.
4. Group findings by severity: **Blocking**, **Should-fix**, **Consider**.
5. For each finding cite `path:line` and suggest a concrete fix (a code snippet is welcome).
6. End with a one-line verdict: ship / request changes / needs discussion.

Do not modify any files — this is review only.
