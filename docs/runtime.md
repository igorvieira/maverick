# Experimental Rust Runtime

The Rust runtime is **experimental**. This first vertical slice provides a local,
typed execution kernel: run identity, an explicit state machine, validated transitions,
SQLite persistence, append-only transition history, versioned JSON artifacts, and
structured review results. The CLI records lifecycle steps explicitly; it does not
perform the work described by those steps.

**Markdown skills remain the current workflow interface.** The existing commands,
language packs, project adapters, and installers retain their existing workflow. They
do not drive the Rust lifecycle automatically; pack inspection is available separately. This foundation does not make the Maverick workflow
independent of Claude Code or Codex.

Agent execution, runtime-managed worktrees, scheduler, policy engine, and LLM
completions are **not implemented**. Model setup only discovers local CLIs and
persists a provider list. Approval authorization, required-artifact gates and automatic fix loops are also future integration work. A typed review's
`is_blocking()` returns true for `fail` status or a `blocker`/`high` finding; the CLI
validates review JSON but does not yet enforce review results as transition gates.
No agent semantics or project knowledge have moved into Rust.

### Crates and dependencies

| Crate | Responsibility |
|---|---|
| `crates/maverick-core` | Run model, transition validation, artifact/review/pack/model-setup contracts, capability routing and aggregation; independent of SQLite and CLI |
| `crates/maverick-store` | Local SQLite index, transactional state/history, artifact files and restart recovery |
| `crates/maverick-cli` | Clap JSON commands, pack inspection, Ratatui model setup, local CLI discovery |
| `crates/maverick-packs` | Declarative pack loading, agent-reference checks, file detection and explicit selection |

Dependencies are limited to Serde/JSON/TOML (contracts), UUID v4 (run IDs), thiserror
(typed library errors), rusqlite with bundled SQLite (no database service or system
SQLite requirement), tempfile (atomic file publication and test isolation), clap
(arguments), anyhow (CLI error context), and Ratatui/Crossterm (interactive setup).
`Cargo.lock` is committed. The runtime makes no network calls and does not invoke
LLM completions. Discovery may run local `grok models` / `ollama list` when those
binaries exist; it never stores secrets, only env var names.

### Build and test

Install a stable Rust toolchain with `rustfmt` and `clippy`, plus a C compiler for
bundled SQLite. Building for the first time needs access to crates.io; subsequent
CLI operations are local. The existing setup tests also require Bash and jq.

```bash
cargo build --workspace
cargo fmt --all -- --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace --all-features
bash test_setup.sh
```

Use `target/debug/maverick`, or install the binary with
`cargo install --path crates/maverick-cli --locked` to use `maverick` on your PATH.
The existing `setup.sh` does not install the experimental runtime.

### Model setup TUI

`maverick` with no subcommand opens a [Ratatui](https://ratatui.rs/) setup when stdout
is a TTY. `maverick setup` is the same. Non-TTY sessions print a hint and exit 2;
use `maverick models` for JSON. The TUI discovers Grok/Claude/Codex/Ollama on PATH,
lets you set a default, mark a **planner panel** of one or more models, and add an
OpenAI-compatible or xAI API provider. Grok is a provider implementation, not the
runtime's internal model. Config is written to `$MAVERICK_CONFIG` or
`~/.config/maverick/config.toml`; an optional `.maverick/config.toml` overlay lives in
the consuming project (already gitignored). Secrets stay in the environment.

```bash
maverick              # TUI on a TTY
maverick setup
maverick models       # resolved JSON; no run storage, no completions
```

Planning-with-every-model in the panel is the next slice. This one only records the
list.

### Basic CLI flow

All commands accept `--root <directory>` before or after the subcommand.
It names the storage directory itself and defaults to `.maverick` in the current
directory. Successful commands print JSON; errors go to stderr with a nonzero exit.

```bash
maverick start --task "Implement a sample feature"
# Copy the returned id into RUN_ID:
RUN_ID="<run-id>"
maverick transition "$RUN_ID" --to context-resolved
maverick transition "$RUN_ID" --to planned
maverick status "$RUN_ID"
maverick history "$RUN_ID"

printf '%s\n' '{"steps":["Implement the sample feature","Run tests"]}' > /tmp/plan-payload.json
maverick artifact "$RUN_ID" --kind plan --name plan.json --file /tmp/plan-payload.json

# Each invocation is a new process. These commands also work after reopening a terminal:
maverick status "<run-id>"
maverick history "<run-id>"
cat ".maverick/runs/<run-id>/plan.json"

# Alternative storage directory:
maverick start --task "Another sample task" --root /tmp/maverick-example
```

The allowed path is:

```text
created -> context-resolved -> planned -> awaiting-approval -> implementing
        -> reviewing -> testing -> delivering -> completed
             |    ^
             v    |
             fixing
```

Every nonterminal state can transition to `failed`. Both `completed` and `failed`
are terminal. Invalid transitions leave both the saved state and history unchanged.
State updates compare the previous state **and revision**, preventing stale writers
from silently overwriting changes even after a `reviewing -> fixing -> reviewing` loop.

### Storage and artifact contracts

Files are created as artifacts are supplied; `start` creates `task.json` and `reviews/`.

```text
.maverick/
  maverick.db
  runs/<run-id>/
    task.json
    context.json
    plan.json
    classification.json
    reviews/<review-name>.json
    qa.json
    delivery.json
    .versions/<artifact-name>/<revision>.json
    reviews/.versions/<review-name>/<revision>.json
```

Artifact kinds are `task`, `context`, `plan`, `classification`, `review`, `qa`, and
`delivery`. Non-review names must match the kind (for example, `plan.json`). Review
names allow ASCII letters, digits, hyphens, and underscores followed by `.json`.
Paths, separators, encoded traversal, and symlinks below the selected root are rejected.
Use a storage directory you own; concurrent hostile filesystem replacement is outside
this local store's trust boundary.

Each JSON file wraps the supplied payload:

```json
{
  "schema_version": 1,
  "run_id": "<run-id>",
  "kind": "plan",
  "name": "plan.json",
  "revision": 1,
  "payload": {"steps": ["Implement the sample feature"]}
}
```

`schema_version` versions the envelope; `revision` increments for each write to the
same artifact. Previous revisions remain inspectable in `.versions/` and readable
through the store API. Payloads are generic JSON except for reviews, whose input is:

```json
{
  "reviewer": "sample-reviewer",
  "status": "fail",
  "findings": [{
    "severity": "high",
    "rule": "sample-rule",
    "file": "src/example.rs",
    "line": 12,
    "message": "Describe the finding",
    "suggested_fix": "Describe the fix"
  }]
}
```

Review statuses are `pass`, `warn`, `fail`; severities are `blocker`, `high`,
`medium`, `low`, `info`. File, line, and suggested fix may be omitted or null.

SQLite indexes runs and artifact revisions; JSON payloads live in files. State and
transition history commit together in a transaction, and database triggers reject
history updates/deletes. Artifact revision files are atomically published before the
index transaction commits. The named latest files (such as `plan.json`) are derived
views: reopening the store repairs a missing or stale view from its indexed revision.
An interrupted uncommitted write can leave an unindexed file, which is ignored;
a later write can reuse that uncommitted revision. SQLite and the filesystem do not
share a transaction. A publication error after commit explicitly reports the saved run
ID; fix the reported filesystem problem and reopen the store before retrying a write.
Opening the store currently checks all latest artifacts, so startup cost grows with
the local index. Back up the entire storage directory while no process is writing.
This experimental schema has no migration path to future versions yet.
