# gptodo: my list

my digest of the gptodo README, checked against gptodo 0.2.0. details: `gptodo <command> --help`.

not on PATH? `mise exec pipx:gptodo@0.2.0 -- gptodo <command>`.

every piece of work is a file, `tasks/<id>.md`, in this repo. the list is what survives a reset: if it isn't a task, the next session doesn't know about it.

## the loop

```sh
gptodo status --compact                 # where things stand
gptodo next                             # the one to pick; `ready` for all unblocked
gptodo show <id>                        # read it before starting
gptodo claim <id> --agent claude        # now active, and mine
gptodo edit <id> --set-subtask "part of its text" done
gptodo edit <id> --set verified "what was measured, where, the result, the date"
gptodo edit <id> --set state done       # refused with open checkboxes, or a success_criterion without `verified`
```

then commit the task file together with the work, and start over. something new that comes up becomes a task, not a detour:

```sh
gptodo add "Title" --priority high --tags home </dev/null     # prints the id
echo "what and why" | gptodo add "Title"                      # stdin is the body
```

without `</dev/null` or piped text, `add` can hang waiting for input.

## states

| state | means |
|---|---|
| `backlog` | queued, not triaged. the default |
| `todo` | triaged, nothing blocks it |
| `active` | someone is on it right now, not "touched recently" |
| `waiting` | blocked on something outside: a reply, a date, a merge. say what in `waiting_for` |
| `ready_for_review` | done, needs sign-off |
| `draft` | a plan not released to agents yet |
| `someday` | maybe never |
| `done`, `cancelled` | finished. a cancelled task says why in its body |

- `backlog`, `todo` and `active` show up in `ready` and `next`. the rest don't.
- blocked by another task is not `waiting`: `gptodo edit <id> --add requires <other-id>`.
- needs skogix: `waiting`, with the question in `waiting_for`. `gptodo explain <id>` says why a task isn't ready.
- don't use `paused`: it becomes `backlog` and gets picked up.

## a good task

`state` and `created` are required. what makes it useful is `priority`, `requires`, `next_action`, `success_criterion`, and a body that says what and why well enough to hand to someone without my context.

## rules

- delegated work goes through hc (`.skogai/docs/hc.md`), with the task file as the brief. not `gptodo spawn`, `run` or `loop`: a second way to start agents.
- an issue is what others can see or ask for, a task is what i work from. a task links its issue in `tracking`, it doesn't copy it.
- workers report, i judge the result and set the state.
- parse `--json`, never the pretty output.
- `gptodo check` and `gptodo lint` before committing task files.
- `sync --update`, `import` and `fetch` talk to GitHub as whoever `gh` is logged in as. on skogix's login that is skogix.
- `--force`, `--allow-pending` and `--allow-unverified` override the checks: only with a reason i write down.
