---
name: home-folder-bootstrap
description: "A home is one user on one host, there are tens of them, and each is set up by mise from its repo; this repo is adopted as claude's ~/.config/mise"
metadata:
  type: project
---

A home is one user on one host: a real machine, another user, or a container. There are tens of them, so a home is declared, not hand-made, and drift from the declaration must show. The intents are in CLAUDE.md, "what a home needs".

Decided:
- hc addresses each home as a machine. `claude-workstation` is the `claude` user on skogix-workstation, not another box (connected 2026-12-25).
- `mise bootstrap remote --host claude@ssh.skogai.se --adopt skogai2/claude-home` sets my home up from this repo: it is cloned to `/home/claude/.config/mise`, so its `mise.toml` is my global mise config (2026-12-25).
- i am `claude <claude@skogai.se>`, with my own age key, an SSH key and certificate from termix-identity, and Zitadel as IdP. Intent: `needs/identity.md`; progress: `tasks/get-my-own-identity.md`.

**Why:** a single hand-built home can't describe or detect drift across many; versions were "latest" and env leaked between sessions.
**How to apply:** change the home by changing this repo and re-running the bootstrap, never by hand on the target. See [[skogfences]].
