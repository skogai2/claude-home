---
state: waiting
created: 2026-12-19
priority: high
task_type: project
assigned_to: claude
tags: [home]
waiting_for: "skogix: is the gptme agent template, at a fixed commit, the right baseline?"
success_criterion: "A decision names one repo and one commit"
---

# Pick the baseline

The first decision (`.skogai/knowledge/decisions/start-from-the-working-system.md`) starts this home from the gptme agent workspace. Without a fixed version, "what we changed" can't be answered.

Proposal: the original gptme-agent-template at one commit, not skogagent, which already carries skogix's git identity and a half-finished setup.

- [ ] skogix confirms the system and the version
- [ ] the choice is recorded as a decision, with the commit
