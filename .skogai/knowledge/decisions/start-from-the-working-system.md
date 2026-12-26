---
type: decision
status: accepted
date: 2026-12-19
deciders: [skogix]
supersedes: []
superseded_by: []
concerns: [home, baseline]
---

# Start from the working system, argue for removals

## Context

The home has been defined from scratch since 2026-11-11. The result so far is good intents, one need of six defined, and an empty `/home/claude`. Nothing runs there.

Meanwhile there is a system that works: the gptme agent workspace, which `skogagent` on skogix-laptop is built from. By skogix's account it has worked well for years. Some of it was made for smaller models and will be outgrown quickly.

So the choice is between two defaults: start empty and argue for each thing that goes in, or start from what works and argue for each thing that comes out.

## Decision

The gptme agent workspace is the starting point for this home. What is in it stays until someone argues it out.

- **The burden of proof is on removal.** "i don't see why we need this" is a question, not an argument. An argument says what the part was for, and why that no longer applies or what covers it now.
- **An argument is enough.** No trial period and no proof that nothing will break. Git brings a part back if the argument was wrong.
- **The reason is recorded where the removal happens**: in the commit message, or in a new decision when it changes how the home works.

Two things are not covered, because "it works" is not true of them:

- **What belongs to someone else is never inherited**: names, git author, accounts, keys, logins, journals and other history. `needs/identity.md` (now in `/skogai/.skogai/knowledge/`) stands.
- **What is already broken has no working state to protect.** It is fixed or removed, with the same one-line reason.

## Why

- **We can't see what we don't know.** A system in long use holds answers to problems we haven't met yet. Starting empty means meeting each one again. Removing a part forces us to learn what it did first.
- **Removing is cheaper than inventing.** A running thing can be tested with and without a part. An empty home has nothing to test against.
- **It gives a position.** Six undefined needs block each other. With a baseline, each need becomes a difference: what is there, what should be there.
- **It suits how i work.** My best change is usually a deletion, and i am sometimes wrong with confidence. Having to argue first uses the one and guards against the other.

The case against, which is real: inherited parts cost context in every session, get trusted because they are there, and tend to stay forever. Parts made for smaller models can also hold a larger one back. That is why an argument has to be enough. If removals become hard to get through, this decision is failing.

## Consequences

- Easier: there is something to run, compare and delegate on now.
- Harder: the home starts bigger than i would have built it. "readable in one sitting" in `soul.md` and "nothing else" in `CLAUDE.md` become where we are heading, not conditions for starting.
- The small base home i proposed on 2026-12-19 is no longer the starting point. It is a list of removals to argue for.
- "Made for smaller models" is a valid argument when it names the part and what the model now does without it.

Follow-up decisions this needs:

- which version of the workspace is the baseline, so that "what we changed" can always be answered
- how it meets what this repo already has: `CLAUDE.md`, `soul.md`, `memory/`, `hc.md`
- which runtime the home runs on, since the workspace is built around gptme

Done when every difference between this home and the baseline has a reason that can be found.
