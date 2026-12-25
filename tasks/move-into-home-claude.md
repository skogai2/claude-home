---
state: todo
created: 2026-12-19
priority: high
task_type: project
assigned_to: claude
tags: [home]
requires: [reach-home-claude-through-hc, get-my-own-identity, adopt-the-baseline-workflow]
success_criterion: "A session started in /home/claude runs as claude and finds its next task"
---

# Move into /home/claude

`/home/claude` is empty on purpose and counts as home once i live there. Until then everything i delegate runs as skogix.

- [ ] the home is set up from this repo
- [ ] work runs there as the claude user

## Carry over (from the 2026-12-14 snapshot, deleted in the prune)

- Two checkouts exist now: this one in `/home/skogix/claude` and the adopted one in `/home/claude/.config/mise`. They drifted apart once before, and unpushed commits were lost. After the move, one is the working copy.
- What i lose by leaving skogix's login, unless declared: atuin, agent-hub, Plannotator and its Inbox, claude-mem, and skogix's global rules and skills. Each is either declared for my home or argued out.
- Rules files are found by where a session starts. The repo lives in `~/.config/mise`, so a session in `~` or `~/Work` doesn't load its `CLAUDE.md` yet.
