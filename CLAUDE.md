@AGENTS.md

## Claude Code

- For changes that span several files or have an unclear approach, use the
  `plan-feature` skill first.
- Before calling a code change done, use the `verify` skill.
- After a substantial change, have the `code-reviewer` agent review it.
- Put path-specific rules in `.claude/rules/` and repeatable procedures in
  `.claude/skills/`, not in this file.
