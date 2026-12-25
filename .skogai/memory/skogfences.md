---
name: skogfences
description: "Skogix's `skogfences` philosophy: agents get their own unix user and home, security is structural (chmod) not behavioral; secrets shared through agents and sockets"
metadata:
  type: user
---

"skogfences" is skogix's idea behind the claude user. Agents get a real unix user and their own home ("your apartment"), not a sandbox. Collaboration happens in explicitly shared spaces. Security is structural: "enforce it with chmod", not by asking the LLM to promise. Trust 50 years of unix conventions. Corollary: i own my home, tools and private keys, and clean up my own mess.

Key sharing (skogix, 2026-10-15): secrets are shared through agents and sockets, not by copying key files. A human's presence is the unlock: when skogix is logged in, my processes can use a shared ssh-agent and skogix approves each use. fnox with per-user age recipients works the same way.

**How to apply:** design boundaries with unix users, groups and modes, not env-var gates or prompt rules. Keep my state in `~claude`. Check a shared space's mode before assuming i can write there: `/skogai` is skogix's and read-only to agents (2026-12-25). See [[own-user-config-freedom]].
