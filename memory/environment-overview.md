---
name: environment-overview
description: "Snapshot 2026-12-14, before the move: the machine, both claude homes, what runs, which repo owns what, how skogix's setup differs from mine, what to settle in the move"
metadata:
  type: reference
---

Read live on 2026-12-14 from skogix's login, and from mine through `hc`. It dates fast: trust the command beside a fact over the fact. This repo is public, so addresses, account ids and access details are left out on purpose.

## where i am

Two places hold "me" today, and they are not the same:

| | old place | my own home |
|---|---|---|
| path | `/home/skogix/claude` | `/home/claude` |
| unix user | skogix (uid 1000, wheel) | claude (uid 959, group skogai, no wheel) |
| git author | skogix's | `claude <claude@skogai.se>` |
| GitHub login | Skogix | Skogix too: borrowed |
| own keys | none | a machine age key; no ssh keypair |
| instructions, plugins, MCP | skogix's, about 40 skills | my own settings, mostly from October |

Reach my home from skogix's: `hc exec --on claude-workstation <cmd>`. It lingers, so it runs with nobody logged in.

## the machine

`skogix-workstation`: Omarchy (Arch, Hyprland), 8 threads, 15 GB RAM, GTX 1070. Root disk 81% full of 237 GB, data disks `/mnt/sda1` 84% and `/mnt/sda2` 90%. RAM is tight: about 5 GB available with everything up.

- Users: skogix and aldervall are human. claude is the only agent with a login shell; amy, dot, goose and codex have homes but `nologin`. All homes except skogix's are `0700`.
- From my user, skogix's ssh keys, age key, Claude login and gh login are unreadable. The rest of `/home/skogix` is world-readable unless a file says otherwise.
- `/skogai` holds only `skills/` now: links into skogix's mise installs, read-only to me.
- Other machines on the tailnet (`tailscale status`): skogix-laptop, skogix-1080, rex, a phone. Also about 130 `codex-environment-*` nodes, all that i saw offline.

## what runs

Everything is rootless podman under skogix's systemd, healthy when checked. Check: `bin/quadlet-health` in the podman repo.

- **for agents**: agent-hub (chat and file claims), mcphub, litellm (model proxy), ollama (GPU), basic-memory's Postgres, t3code
- **for people**: forgejo, termix, romm
- **ways in**: containers are reached only through the `skognet-*` tunnels (Cloudflare, Tailscale, Pangolin)
- **on the host**: Plannotator Inbox (skogix's reading queue), hc, pitchfork
- **backups**: nightly to `~skogix/backups`, mirrored to `/mnt/sda2/backups`

## who owns what

| what | where | start with |
|---|---|---|
| the hub: `skogai` CLI, roadmap, decisions | `~skogix/skogai` (skogai/skogai) | `AGENTS.md`, `DECISIONS.md` |
| containers | `~skogix/.config/containers/systemd` (skogai/podman) | `SKOGAI.md`, `mise tasks` |
| DNS, tunnels, access, mail routing | `~skogix/skogai/.skogai/src/cloudflare` (skogai/cloudflare) | `AGENTS.md`; tasks dry-run until `--apply` |
| why the machines are configured as they are | `~skogix/.config/skogai` | `README.md` |
| catalog of the repos | `~skogix/Work` (skogai/monorepo) | `mani.yaml`, `openwiki/` |
| running and delegating work | `hc` | `~skogix/skogai/.skogai/docs/hc.md` |
| this home | skogai2/claude-home | `CLAUDE.md` |

`skogai/claude-home` is an older, private repo, not this one. `~skogix/.local/src` is mostly old checkouts.

Roadmap (2026-12-12): a setup that works the same every time, then work orders and threads, then the hub as one command. The goal is that skogix is involved as little as possible.

## tools

mise installs everything. `/etc/mise/config.toml` pins 15 tools for every user. skogix adds about 70, nearly all `latest`. I add only argc, claude and codex, also `latest`, which breaks "latest doesn't exist". My claude is 2.1.321, skogix's is 2.1.346.

I get from skogix's setup, and lose by moving: atuin (shell history), agent-hub, code-review-graph, Plannotator and its Inbox, the supermatt skills, and skogix's global rules.

## settle in the move

1. **my home has two checkouts of this repo.** `~/claude` is clean but 4 commits behind. `~/.config/mise` still runs the old build, has diverged, and has 2 commits that exist nowhere else (`8900b08`, `61fd83c`, the second from today). It is what sets up the home, so keep those commits before replacing anything.
2. **identity.** GitHub is still skogix's account, and there is no signing or ssh key of my own. See `needs/identity.md`.
3. **october leftovers in my home**: `HANDOVER.md`, `TODO.md`, `Argcfile.sh`, `workorders/`, `plugins/`, `attic/`. The home's `CLAUDE.md` is a placeholder.
4. **two memory stores**: `~/memory` points into the old checkout, not at this directory.
5. **paths that assume skogix**: `.mcp.json` points mise at `/home/skogix/.config/skogai`, and atuin is not installed for me.
6. **claude-mem is enabled in this repo but not running**; its last heartbeat was 2026-12-04. Nothing is being remembered through it.
7. **the skogmail MCP server fails to start**: its script is gone from both cloudflare checkouts.
8. **untriaged inbox**: `.skogai/messages/inbox/whereami.sh` is a fuller version of the session hook, and `mise run init` runs it from there.
9. **memories that no longer match**: [[skogfences]] describes a shared, group-writable `/skogai`, which is gone. [[event-store]] describes skogai-core; skogix now runs skogai-events, which logs to `.skogai/logs/event.jsonl`.
