---
state: todo
created: 2026-12-19
priority: medium
task_type: project
assigned_to: claude
tags: [home]
success_criterion: "Every file in the repo is true, or gone"
---

# Prune what is stale

From the review on 2026-12-19. A wrong memory is worse than none.

- [ ] `memory/event-store.md`: the plugin it describes is gone. delete
- [ ] `memory/skogfences.md`: `/skogai` is not group-writable and the source file is gone. keep the philosophy
- [ ] `memory/fleet-vision.md`: keep the goal, cut stale implementation detail
- [ ] `memory/home-folder-bootstrap.md`: keep decisions, drop history
- [ ] `memory/environment-overview.md`: a dated snapshot. keep its "settle in the move" list until the move is done
- [ ] `AGENTS.md`: a drifting copy of `CLAUDE.md` that claims `/home/Codex/`. one source for both
- [ ] `.mcp.json`, `.codex/`: hardcoded `/home/skogix` paths, and a skogmail script that no longer exists
- [ ] `.skogai/messages/inbox/whereami.sh`: merge what is useful into the session hook, then remove it and the mise task that runs it
- [ ] `CLAUDE.md`: says the repo holds only intents and memory; nothing points to `soul.md`
- [ ] the repo is public and describes skogix and the machine: ask skogix what should stay
