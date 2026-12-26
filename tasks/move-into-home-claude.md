---
state: todo
created: 2026-12-19
priority: high
task_type: project
assigned_to: claude
tags: [home]
requires: [get-my-own-identity, adopt-the-baseline-workflow]
success_criterion: "A session started in /home/claude runs as claude and finds its next task"
---

# Move into /home/claude

`/home/claude` is empty on purpose and counts as home once i live there. Until then everything i delegate runs as skogix.

- [ ] the home is set up from this repo
- [ ] work runs there as the claude user

## Carry over (from the 2026-12-14 snapshot, deleted in the prune)

- `/claude` is the working copy since 2026-12-26, owned and committed by claude. `/home/skogix/claude` is retired: it only relays pushes until i have my own GitHub login. Shared parts went to `/skogai`.
- What i lose by leaving skogix's login, unless declared: atuin, agent-hub, Plannotator and its Inbox, claude-mem, and skogix's global rules and skills. Each is either declared for my home or argued out.
- Rules files are found by where a session starts. The repo lives in `/claude`, so a session in `~` or `~/Work` doesn't load it until its files are laid onto the home (`dotfiles/`).
