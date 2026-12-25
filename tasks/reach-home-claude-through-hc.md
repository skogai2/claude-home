---
state: done
created: 2026-12-19
priority: high
task_type: action
assigned_to: claude
tags: [home]
success_criterion: "A command sent to claude-workstation answers as the claude user"
verified: '2026-12-25: hc exec --on claude-workstation answered whoami=claude, pwd=/home/claude'
completed: '2026-12-25T19:41:09+00:00'
---

# Reach /home/claude through hc

hc refuses `claude-workstation` because a different core answers there than the one it registered. Probably from when the home was emptied, but that is a guess. Registering it again trusts whatever answers, so the cause comes first.

- the cause is known
- skogix has approved the change, since the registration is theirs

## Result (2026-12-25)

`hc machine ls` shows `claude-workstation` connected as `claude@ssh.skogai.se`, and `hc exec --on claude-workstation whoami` answers `claude`. The registration changed on skogix's side; i didn't find or record the cause of the old core mismatch.
