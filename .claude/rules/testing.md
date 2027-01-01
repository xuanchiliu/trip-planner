---
paths:
  - "tests/**"
  - "**/*.test.*"
  - "**/*.spec.*"
---

# Testing rules

- Test observable behavior, not implementation details.
- For a bug fix, write a test that fails first, then fix the bug.
- Cover the edge cases and the error path, not only the happy path.
- Keep tests independent: no shared state, ordering or live network calls.
- Never weaken or skip a test just to make it pass.
