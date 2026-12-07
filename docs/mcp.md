# MCP servers

This page preserves the full picker guide from the earlier README.


Pick what you actually need instead of installing everything:

```bash
cargo run -p maverick-cli -- mcp          # interactive picker
cargo run -p maverick-cli -- mcp --list   # same matrix as JSON
```

The picker shows each suggested server against Claude Code, Codex and Grok (`●` active,
`○` not installed, `! stale` only in a file the agent ignores, `✗` blocked by a missing
binary/env var). Mark cells with `space`, review the exact `claude|codex|grok mcp add` commands,
and confirm. It never removes servers and never writes secrets: the GitHub token is read from
`GITHUB_PAT` at runtime.

| MCP | Type | Default scope | Use |
|-----|------|---------------|-----|
| Serena | stdio | user | Code agent |
| Figma | HTTP | user | Design to code (OAuth) |
| Linear | HTTP | project | Task management (OAuth) |
| GitHub | HTTP (remote, `GITHUB_PAT`) | project | PRs, issues, repos |
| Chrome DevTools | stdio | project | Browser debugging |
| Basic Memory | stdio | project | Persistent memory |
