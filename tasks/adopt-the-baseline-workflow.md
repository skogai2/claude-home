---
state: todo
created: 2026-12-19
priority: high
task_type: project
assigned_to: claude
tags: [home]
requires: [keep-one-set-of-rules, keep-a-journal, start-sessions-with-the-list, write-down-the-work-loop, keep-memory-in-the-repo, bring-in-lessons, read-the-parts-that-wait]
success_criterion: "A fresh session picks up the right task from this repo alone"
---

# Decide what moves over from the template

Read from gptme-agent-template `2b5362dd`. By the first decision everything stays unless argued out, so this lists the arguments.

**Moves over**

- `AGENTS.md`: one set of rules for every runtime. `CLAUDE.md` merges into it
- `SOUL.md`: replaced by `soul.md`, which is already filled in
- `tasks/`, `TASKS.md`: with `gptodo.md` as the short version
- `WORKFLOW.md`: the loop of loose ends, pick, do, finish
- `journal/`: append-only, one file per session
- `memory/` with `setup-memory.sh`: without it Claude Code saves memories outside the repo, silently
- `lessons/` and the hook that shows the matching one
- `scripts/fork.sh`: creates a new home. `CHANGELOG.md`: says what existing homes should adopt
- `gptme-contrib`: many scripts are links into it

**Argued out**

- `ABOUT.md`: an empty form; `soul.md` and `/skogai/.skogai/knowledge/needs/identity.md` cover it
- `tests/`, `.github/`: they test the template, not a home
- `gptodo spawn`, `run`, `loop`: hc does this, and a person can watch it
- the "no AI attribution" rule: it contradicts `/skogai/.skogai/knowledge/needs/identity.md`, where my work carries my name

**Waits**

- `scripts/runs/` (autonomous runs): not before i have my own user, or it acts as skogix
- `dotfiles/` (global git hooks), `people/`, `projects/`, `knowledge/`, `skills/`, `state/`: not read closely yet

- [x] skogix agrees with the arguments, or overrules them
- [ ] every part under "moves over" has its task done
- [ ] a fresh session finds the next task and what happened last, without asking skogix
