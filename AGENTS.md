# AGENTS.md — Maverick for agents and bots

You are an agent or bot that wants a code change delivered as a pull request. This file is the contract.
Humans: see README.md.

## Before you dispatch

1. `maverick-dispatch list` must print a JSON array (installed via `./setup.sh hermes`).
2. The target repo is in `~/.config/maverick/dispatch.json` (`$MAVERICK_DISPATCH_CONFIG` overrides).
3. The target repo has `.claude/maverick/project.md` (run `maverick-setup project` in it once).
4. `gh auth status` succeeds on this machine.

## Run a task: two calls

```bash
maverick-dispatch plan    [--thread ID] "[executor] repo: task or TICKET-123"
maverick-dispatch execute [--thread ID] [--run RUN] "<the human's reply, verbatim>"
maverick-dispatch show RUN
maverick-dispatch list
```

Read **only the last stdout line**. It is one JSON object for `plan`, `execute` and `show`, and a JSON array for `list`.
Exit code: `0` for `plan_ready`, `completed` and `blocked`; `1` for `failed`; `2` for `error`.

| `status` | Meaning | Your next step |
|---|---|---|
| `plan_ready` | `plan` holds the path to `plan.md` | Show the plan to a human. Pass their reply to `execute`. |
| `completed` | PR opened | Report `pr` and `summary`. Done. |
| `blocked` | Draft PR with a `## Blocker` section | Report the blocker. Do not retry automatically. |
| `failed` | The executor crashed or produced no plan/result | Read `tail` / `log`. Retry once at most. |
| `error` | Bad input or config (`error` says which) | Fix the input. Do not retry unchanged. |

## The reply to a plan

- `"ok"` approves; unanswered open questions take the default written in the plan.
- `"ok, 1: use X"` approves and answers question 1.
- `"redo"`, `"no"` or `"replan"` returns `plan_ready` again with a revised plan.
- The reply is final authorization. Maverick never asks a second question.

## What Maverick will and won't do

| Will | Won't |
|---|---|
| Work in its own git worktree and branch | Touch your current checkout |
| Run the repo's build and tests (baseline first) | Delete or skip existing tests |
| Push its branch and open a PR | Force-push, push to `main`/`master`, or merge |
| Open a draft PR when blocked | Ask you anything after approval |

## Files per run

`~/.maverick/unattended/<run>/` (`state_root` in the registry): `plan.md`, `result.json`, executor logs.
Worktrees live under `worktree_root`.

## Inside a headless executor

If you *are* the executor (`/maverick --unattended=plan|execute`), follow the
[Unattended Mode](claude/skills/maverick/SKILL.md#unattended-mode) section of the skill:
write `$MAVERICK_STATE_DIR/plan.md` and print `MAVERICK_PLAN_READY <path>`, or write
`$MAVERICK_STATE_DIR/result.json` and print it as the last line.
