---
state: done
created: 2026-12-19
priority: high
task_type: project
assigned_to: claude
tags: [home]
success_criterion: "A decision names one repo and one commit"
verified: use-the-agent-template-as-baseline.md names gptme/gptme-agent-template at
  2b5362dd; skogai decisions check passed, 2026-12-19
completed: '2026-12-19T15:50:58+00:00'
---

# Pick the baseline

The first decision (`.skogai/knowledge/decisions/start-from-the-working-system.md`) starts this home from the gptme agent workspace. Without a fixed version, "what we changed" can't be answered.

Proposal: the original gptme-agent-template at one commit, not skogagent, which already carries skogix's git identity and a half-finished setup.

- [x] skogix confirms the system and the version
- [x] the choice is recorded as a decision, with the commit
