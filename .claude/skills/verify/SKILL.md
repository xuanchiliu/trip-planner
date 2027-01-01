---
name: verify
description: Check that a code change works before calling it done. Use after implementing or fixing something.
---

1. Review the full diff. Remove debug code and unrelated edits.
2. Run the lint, typecheck and test commands listed in `AGENTS.md`. If none are
   listed, look in the project config and add what you find to `AGENTS.md`.
3. Exercise the changed behavior directly, including one failure case.
4. Fix problems the change caused, then rerun the failed checks.
5. Report what ran, what passed, what failed and what could not be checked.
