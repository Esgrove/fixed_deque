---
description: Commit message format and prefix conventions
trigger: model_decision
alwaysApply: false
---

# Commit messages

- Start with an area prefix when one fits, followed by a colon and a concise imperative summary.
  Examples include `docs:`, `ci:`, `build:`, and `serde:`.
  Changes to the deque itself usually have no narrower area and omit the prefix.
- Use `cargo update` as the whole message for a plain dependency refresh commit.
- Choose the most specific applicable area. Omit a prefix when none of the established areas fits naturally.
- Never use `feat:` or `chore:`, and never use scoped forms such as `feat(area):` or `refactor(area):`.
- Write the body in the semantic line break style used by the project prose.
- Keep each commit focused on one logical unit of work.
