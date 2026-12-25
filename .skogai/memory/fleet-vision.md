---
name: fleet-vision
description: "Why hc exists for me: I run a crew of persona agents from /home/claude as the Admiral, and their live state is visible to skogix"
metadata:
  type: project
---

skogix (2026-11-15): the end state is that i manage and orchestrate a whole "ship" of agents from my own home, `/home/claude`, as my own user. First jobs for the fleet: build 10+ home directories and get ~250 repos under management.

The shape, bottom up: personas become hc templates; templates become live terminals; each terminal reports its own status through hc; skogix sees the crew's state without asking me. "we react to immutable event stores": history comes from events, not from parsing screens. The personas and the fleet UI live in `~skogix/Work/repos/skogfleet`.

**How to apply:** build the pilot on one home (mine) end to end before scaling. Crew status comes from hc, never guessed from output. Running work: `hc.md` in the repo root.
