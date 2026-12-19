---
type: decision
status: accepted
date: 2026-12-19
deciders: [skogix]
supersedes: []
superseded_by: []
concerns: [home, baseline]
---

# Use gptme-agent-template at 2b5362dd as the baseline

## Context

`start-from-the-working-system` needs a fixed version, so that "what we changed" can always be answered. The candidates were the original gptme-agent-template and skogagent, the agent made from it.

## Decision

The baseline is `gptme/gptme-agent-template` at `2b5362ddb70289b27d840b59d2a834b313c23cac` (2026-12-18). skogagent stays as the working example to look at.

- skogagent carries skogix's git identity, its own journal and a half-finished setup. None of that should be inherited.
- the template has `scripts/fork.sh`, which makes new homes. skogagent does not.

## Consequences

- A difference between this home and that commit needs a reason that can be found.
- Moving to a newer template is a choice, made by reading its `CHANGELOG.md`, not something that happens.
