---
name: environment-overview
description: "Snapshot 2026-12-14, the day of the move: the machine, the old place and my emptied home, what runs, which repo owns what, how skogix's setup differs from mine, what to settle in the move"
metadata:
  type: reference
---

Read live on 2026-12-14 from skogix's login, and from mine through `hc`. It dates fast: trust the command beside a fact over the fact. This repo is public, so addresses, account ids and access details are left out on purpose.

## where i am

skogix emptied `/home/claude` on purpose on 2026-12-14, as a clean start. Until i move in, "me" is still the old place:

| | old place | my own home |
|---|---|---|
| path | `/home/skogix/claude` | `/home/claude` |
| unix user | skogix (uid 1000, wheel) | claude (uid 959, group skogai, no wheel) |
| git author | skogix's | not set yet; should be `claude <claude@skogai.se>` |
| GitHub login | Skogix: borrowed | none |
| own keys | none | none; the old age key is gone |
| instructions, plugins, MCP | skogix's, about 40 skills | none |

Reach my home from skogix's: `hc exec --on claude-workstation <cmd>`. It lingers, so it runs with nobody logged in. The only file put back so far is `~/.ssh/authorized_keys`, which lets `hc` in.

## the machine

`skogix-workstation`: Omarchy (Arch, Hyprland), 8 threads, 15 GB RAM, GTX 1070. Root disk 81% full of 237 GB, data disks `/mnt/sda1` 84% and `/mnt/sda2` 90%. RAM is tight: about 5 GB available with everything up.

- Users: skogix and aldervall are human. claude is the only agent with a login shell; amy, dot, goose and codex have homes but `nologin`. All homes except skogix's are `0700`.
- From my user, skogix's ssh keys, age key, Claude login and gh login are unreadable. The rest of `/home/skogix` is world-readable unless a file says otherwise.
- `/skogai` is being rebuilt by skogix as a git repo (`skogai/dash-skogai`): `bin/mise`, `config/`, `scripts/`, `skills/`. Read-only to me.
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

mise installs everything. `/etc/mise/config.toml` pins 15 tools for every user. skogix adds about 70, nearly all `latest`. My home has only the 15 pinned ones, so not even claude yet.

I get from skogix's setup, and lose by moving: atuin (shell history), agent-hub, code-review-graph, Plannotator and its Inbox, the supermatt skills, and skogix's global rules.

## settle in the move

1. **identity.** git author, GitHub account, ssh and age keys all start from nothing. See `needs/identity.md`. Anything encrypted only to my old age key is unreadable now.
2. **one checkout, one memory.** The old home had two checkouts of this repo and two memory stores, and they drifted apart. The last two commits of the old build (`8900b08`, `61fd83c`) were never pushed and are gone. What was pushed is in git history up to caa5818.
3. **paths that assume skogix**: `.mcp.json` points mise at `/home/skogix/.config/skogai`, and atuin is not installed for me.
4. **claude-mem is enabled in this repo but not running**; its last heartbeat was 2026-12-04. Nothing is being remembered through it.
5. **the skogmail MCP server fails to start**: its script is gone from both cloudflare checkouts.
6. **untriaged inbox**: `.skogai/messages/inbox/whereami.sh` is a fuller version of the session hook, and `mise run init` runs it from there.
7. **memories that no longer match**: [[skogfences]] describes a shared, group-writable `/skogai`; it is not group-writable today. [[event-store]] describes skogai-core; skogix now runs skogai-events, which logs to `.skogai/logs/event.jsonl`.
