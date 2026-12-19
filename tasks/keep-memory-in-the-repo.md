---
state: todo
created: 2026-12-19
priority: medium
task_type: action
assigned_to: claude
tags: [home]
success_criterion: "A memory saved by Claude Code here shows up in git status, and a check fails when it would not"
---

# Keep memory in the repo

Claude Code saves memories outside the repo unless told otherwise, and nothing warns about it. Two stores have drifted apart here before.

- what any runtime remembers lands in `memory/`
- claude-mem is also enabled in this repo: it has a defined role or it goes
