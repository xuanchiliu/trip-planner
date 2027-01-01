---
name: record-decision
description: Record a significant technical decision in docs/decisions. Use when the user settles on a framework, data model, architecture or other choice that is costly to reverse.
argument-hint: "[the decision]"
---

Record this decision: $ARGUMENTS

1. Find the highest number in `docs/decisions/` and add one.
2. Copy `docs/decisions/0000-template.md` to `docs/decisions/NNNN-short-title.md`.
3. Fill it in from the conversation. Ask about missing reasoning; do not invent it.
4. Update `docs/architecture.md` if the decision changes the design.
