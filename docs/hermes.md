# Discord via Hermes (optional)

Send tasks from a Discord channel and get PRs back, with **one** interruption per task: the plan.
[Hermes Agent](https://github.com/NousResearch/hermes-agent) is the dispatcher; Claude Code, Codex
or Grok do the work through `/maverick --unattended`.

```bash
./setup.sh hermes   # skill + maverick-dispatch/maverick-report + ~/.config/maverick/dispatch.json
```

```
#maverick  "api: fix the login timeout"        → thread, worktree, plan (🔕 silent progress)
           @you plan ready — answer once        → "ok" / "ok, 1: use X" / "redo"
           (autonomous: implement → QA → PR)   → 🔕 silent phase reports via webhook
           @you ✅ PR #42                       (or ⚠️ draft PR with the blocker — never a question)
```

Prefixes: `[codex]` / `[grok]` picks the executor, `<repo>:` picks a repo from `dispatch.json`.
The setup prints the `~/.hermes/config.yaml` snippet; the bot token and the channel webhook stay in
`~/.hermes/.env` and `~/.config/maverick/secrets.env`, never in this repo.

For Codex, also copy `codex/AGENTS.md` into the consuming repo if you want the project template. The experimental Rust binary is optional and is not part of this install; see [Experimental Rust Runtime](runtime.md#experimental-rust-runtime).

## Ralph Loop (optional)

Maverick works best with the `ralph-loop` plugin for autonomous execution:

```bash
/ralph-loop:ralph-loop "/maverick TICKET-123" --max-iterations 30 --completion-promise "MAVERICK_COMPLETE"
```

The plugin is available in the official Claude Code marketplace.

See [the experimental Rust runtime](runtime.md) for its status; it is separate from the Hermes workflow.
