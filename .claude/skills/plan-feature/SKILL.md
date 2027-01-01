---
name: plan-feature
description: Plan a feature or multi-file change before writing code. Use when work spans several files or the approach is unclear.
argument-hint: "[what to build]"
---

Plan this work: $ARGUMENTS

1. Read the relevant code, `docs/architecture.md` and related records in `docs/decisions/`.
2. Ask the user only about choices that change the result and that the code cannot answer.
3. Write a short plan: the goal, the files to change, the steps in order, how each
   will be verified, and any risks.
4. Get the user's approval before editing code.
