---
type: decision
status: accepted
date: 2026-12-19
deciders: [skogix]
supersedes: []
superseded_by: []
concerns: [home, tasks]
---

# Use gptodo as it is, behind skogai

## Context

Tasks are files first: one Markdown file per task, with frontmatter, in the repo the work belongs to. gptodo is the tool skogix already uses on them. The question is whether to use it, or to rebuild the parts we want inside `skogai`.

What was checked on 2026-12-19, with gptodo 0.2.0 from PyPI (published by the gptme-contrib project):

- it reads, checks and orders this repo's `tasks/` without any setup, in about 0.2 s
- 0.1.0 at gptme-contrib `8cd6fa13` is about 16,700 lines of Python. Much of it is state rules, dependencies, recurrence, locking and GitHub sync
- `skogai` runs any `skogai-<name>` executable as a subcommand

## Decision

Use gptodo unchanged, at an exact version. Rebuild nothing now.

- **The files are the contract, not the program.** Anything that reads and writes the same frontmatter is compatible. That is the only legacy compatibility we promise.
- **`skogai tasks` may become a thin front** that passes through to gptodo. It adds what is ours and reimplements nothing.
- **A part is rebuilt only when gptodo is in the way**, with the case written down.
- **Agents are started by hc**, not by `gptodo spawn`, `run` or `loop`.
- **Tasks and GitHub issues have separate jobs.** An issue is what others can see or ask for. A task is what an agent works from. A task links its issue in `tracking`; it does not copy it.

## Consequences

- Easier: it works today, and upstream maintains it.
- Harder: we follow upstream's frontmatter. A version bump is a change we review.
- Leaving is cheap: the files stay readable without the tool.

Follow-up: the hub keeps its work in GitHub issues today. Whether other repos get `tasks/` too is decided there, not here.
