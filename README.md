<h1 align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="docs/assets/banner-mobile.svg">
    <img src="docs/assets/banner.svg" alt="Maverick: ticket in, reviewed pull request out, and watched after" width="100%">
  </picture>
</h1>

<p align="center"><a href="https://github.com/igorvieira/maverick/actions/workflows/test.yml"><img src="https://github.com/igorvieira/maverick/actions/workflows/test.yml/badge.svg" alt="Test Setup" width="96"></a> <img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT License" width="58"> <img src="https://img.shields.io/badge/works%20with-Claude%20Code%20%C2%B7%20Codex%20%C2%B7%20Grok-6e7781" alt="Works with Claude Code, Codex and Grok" width="170"></p>

<p align="center"><a href="#quick-start">Quick start</a> · <a href="#how-it-works">How it works</a> · <a href="#for-agents-and-bots">For agents and bots</a> · <a href="#language-packs">Language packs</a> · <a href="#commands">Commands</a></p>

<p>Maverick plans a task, asks you once, then implements, reviews, tests and opens the pull request on its own.</p>

<table>
  <tbody>
    <tr>
      <td valign="top"><b>🟢 One approval</b><br>The plan is the only interruption. Every open question comes with a default.</td>
      <td valign="top"><b>🧩 Six language packs</b><br>Go, TypeScript, Rust, Python, Rails and Elixir are detected from your repo.</td>
    </tr>
    <tr>
      <td valign="top"><b>🛡️ No regressions</b><br>Existing tests are never deleted or skipped. QA checks before delivery.</td>
      <td valign="top"><b>🤖 Built for bots</b><br>Headless mode has a JSON contract: one call to plan, one to ship.</td>
    </tr>
  </tbody>
</table>

## Quick start

```bash
# Once per machine (Claude Code and/or Codex must be on PATH)
curl -fsSL https://raw.githubusercontent.com/igorvieira/maverick/main/install.sh | bash

# Once per repo — packs are detected from the repo's files
cd /path/to/your/repo && maverick-setup project
```

Fill in `.claude/maverick/project.md` with this repo's build and test commands, layout, accepted variants and ticket prefix. Keep secrets out. Then, in Claude Code or Codex:

```text
/maverick TICKET-123
/maverick --local "Add dark mode toggle"
```

Re-run the install command to update. Requirements for the default workflow: `git` and `bash`; `jq` is used for MCP setup and pack detection (or pass `--pack`). The optional MCP picker is a Rust CLI command; see [MCP servers](docs/mcp.md).

## How it works

Maverick keeps the workflow, language packs and project-specific rules separate. The project adapter lives in the repo where you use Maverick; no company-specific data belongs in this repository.

<img src="docs/assets/flow.svg" alt="Flow: task, plan, you approve, implement, review and QA with fix loop (max 3), pull request">

The plan is the only approval checkpoint. Reviewers check the diff, then QA runs tests and a regression check before delivery.

<details>
<summary>Diagram source</summary>

```mermaid
flowchart LR
    T[Ticket or local task] --> A[Project adapter]
    A --> P[Planner + red team]
    P -->|you approve once| I[Implement]
    I --> R[Review]
    R -->|fix loop, max 3| I
    R --> Q[QA + regression check]
    Q --> PR[Pull request]
```

</details>

## For agents and bots

A dispatcher can drive Maverick without a human at the keyboard between the plan and execution calls. The last stdout line is JSON: an object for `plan`, `execute` and `show`, and an array for `list`.

```bash
maverick-dispatch plan "api: fix the login timeout"
# → {"status":"plan_ready","run":"<run-id>","plan":"<path-to-plan.md>"}

maverick-dispatch execute --run <run-id> "ok"
# → {"status":"completed","pr":"https://github.com/.../pull/42","branch":"...","summary":"...","run":"<run-id>"}

maverick-dispatch list
# → [{"run_id":"...","phase":"...","repo":"...","executor":"...","task":"..."}]
```

| Status | Meaning | Exit |
|---|---|---:|
| `plan_ready` | Show the plan to a human and pass their reply to `execute`. | 0 |
| `completed` | Pull request opened. | 0 |
| `blocked` | Draft pull request with a `## Blocker` section. | 0 |
| `failed` | Executor failed or produced no result. | 1 |
| `error` | Invalid input or dispatcher configuration. | 2 |

After the plan is approved, Maverick does not ask again. A hard blocker is reported in a draft pull request. The executor cannot force-push, push to `main`/`master` or merge a pull request. See the [agent contract](AGENTS.md) for inputs, files and guarantees.

## Language packs

Six packs share a common contract for detection, planning, implementation and capability-routed review:

| Pack | Detected by | Always reviews |
|---|---|---|
| Go | `go.mod` | Idiom |
| TypeScript (Node.js + UI) | `tsconfig.json` or `package.json` | Type safety |
| Rust | `Cargo.toml` | Idiom |
| Python | `pyproject.toml`, `requirements.txt` or `setup.py` | Idiom |
| Rails | `Gemfile` + `config/application.rb` | Idiom |
| Elixir | `mix.exs` | Idiom |

Choose packs explicitly with `maverick-setup project . --pack typescript --pack rust`. Domain, application flow, adapters, eventing and architecture reviewers join when the plan touches them. See [the pack specification](docs/language-packs.md) for detection, routing, adapter overrides and limitations.

## Commands

| Command | What it does |
|---|---|
| `/maverick` | Plans and carries a task through QA and a pull request. |
| `/review-resolver` | Works through pull request review comments with regression protection. |
| `/senior-architect` | Architecture analysis and system design. |
| `/senior-frontend` | Frontend, design-system and Figma-aware work. |
| `/senior-security` | Vulnerability review, dependency audit and secrets detection. |
| `/senior-qa` | Tests and visual QA. |

## More

<details>
<summary>Install and setup commands</summary>

| You want | Command |
|---|---|
| Install or update Maverick on this machine | `curl -fsSL https://raw.githubusercontent.com/igorvieira/maverick/main/install.sh \| bash` |
| Set up workflow and detected packs in a repo | `maverick-setup project` |
| Select packs explicitly | `maverick-setup project . --pack typescript --pack rust` |
| Configure a CLI installed later | `maverick-setup claude` or `maverick-setup codex` |
| Install another branch or location | `MAVERICK_HOME=~/tools/maverick MAVERICK_REF=my-branch bash install.sh` |
| Run setup from a clone | `./setup.sh` with the same arguments as `maverick-setup` |

</details>

<details>
<summary>MCP servers — Serena, Figma, Linear, GitHub, Chrome DevTools</summary>

The interactive picker compares suggested servers for Claude Code, Codex and Grok. It never removes servers or writes secrets. The GitHub token is read from `GITHUB_PAT` at runtime. See [the picker guide](docs/mcp.md).

</details>

<details>
<summary>Discord via Hermes</summary>

Send tasks from Discord and get pull requests back, with one interruption per task: the plan. See [Hermes setup and the Ralph Loop option](docs/hermes.md).

</details>

<details>
<summary>Experimental Rust runtime</summary>

A separate local runtime prototype records runs, transitions and artifacts; it does not execute agents. The Markdown workflow above remains the current interface. Read [runtime status, CLI commands and storage details](docs/runtime.md).

</details>

<details>
<summary>Project adapter and personal knowledge</summary>

The four layers are the core workflow, language packs, shared principles and the consuming repo's `.claude/maverick/project.md` adapter. Project-specific conventions stay in that adapter. Optional playbooks live in `.knowledge/` at the root of the consuming checkout and can be indexed by capabilities. See [the knowledge guide](docs/knowledge.md).

</details>

> **Guarantees** · No regressions: existing tests are not deleted or skipped without explicit authorization. This repository contains no company-specific data; CI runs an org-data deny-list. Secrets stay in environment files, never in config or prompts.

## License

MIT
