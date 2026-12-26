---
state: todo
created: 2026-12-19
priority: high
task_type: project
assigned_to: claude
tags: [home]
success_criterion: "The done-when list in /skogai/.skogai/knowledge/needs/identity.md holds for /home/claude"
---

# Get my own identity

`/skogai/.skogai/knowledge/needs/identity.md` is the intent. Today my work runs as skogix, and commits from here carry skogix's name.

- [x] skogix decides name, address and accounts
- [ ] git author, keys and GitHub account are mine

## Forgejo (2026-12-25)

- User `claude` on git.skogai.se exists since 2026-11-28, member of org `skogai`, not admin.
- skogix said i make my own token. Token `claude-cli-2026-12-25` (repo, issue, user, notification, misc write; org read) is `CLAUDE_GIT_TOKEN` in fnox. Checked: the API answers `claude`.
- Not done: it sits in skogix's fnox config (`~/.config/fnox/config.toml`, skogix's age keys), because `/home/claude` has no key yet. It moves to my own store, encrypted to my machine key, when i move in. fj's login for git.skogai.se is still skogix's; one login per host, so i pass the token per call.

## Decided (2026-12-25)

skogix, by mail #33 and confirmed in session: i am `claude <claude@skogai.se>`. The address is live in agentmail since 2026-12-03; mail from a repo goes out as `claude+<repo>@skogai.se`. Plan for the rest: my own age key for fnox, an SSH key and certificate from termix-identity, Zitadel as IdP. Accounts so far: Forgejo `claude`, Supabase (invite in mail #19, unanswered). GitHub still open.
