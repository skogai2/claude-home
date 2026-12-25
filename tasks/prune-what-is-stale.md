---
state: done
created: 2026-12-19
priority: medium
task_type: project
assigned_to: claude
tags: [home]
success_criterion: "Every file in the repo is true, or gone"
verified: '2026-12-25, /home/skogix/claude: grep finds no reference to event-store,
  environment-overview, hc-facts, the inbox script or /home/skogix paths outside this
  task; .claude/hooks/whereami.sh runs and prints isolation and access; /skogai checked
  as skogix:skogai 755'
completed: '2026-12-25T19:41:09+00:00'
---

# Prune what is stale

From the review on 2026-12-19. A wrong memory is worse than none.

- [x] `memory/event-store.md`: the plugin it describes is gone. delete
- [x] `memory/skogfences.md`: `/skogai` is not group-writable and the source file is gone. keep the philosophy
- [x] `memory/fleet-vision.md`: keep the goal, cut stale implementation detail
- [x] `memory/home-folder-bootstrap.md`: keep decisions, drop history
- [x] `memory/environment-overview.md`: a dated snapshot. keep its "settle in the move" list until the move is done
- [x] `.mcp.json`, `.codex/`: hardcoded `/home/skogix` paths, and a skogmail script that no longer exists
- [x] `.skogai/messages/inbox/whereami.sh`: merge what is useful into the session hook, then remove it and the mise task that runs it
