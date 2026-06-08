# Claude Configurations

A personal playbook for Claude Code integration — capturing settings, workflows, and best practices.

## What's in this repo

| File / Folder | Purpose |
|---|---|
| `CLAUDE.md` | Project memory loaded automatically by Claude Code on every session |
| `README.md` | This file — orientation and quick-start guide |

## Claude Code quick-start

### Installation

```bash
npm install -g @anthropic-ai/claude-code
```

### Authentication

```bash
claude auth login
```

### Starting a session

```bash
# Start interactive REPL in the current directory
claude

# Run a one-shot prompt and exit
claude -p "Summarise the changes in the last 5 commits"

# Continue the most recent conversation
claude --continue
```

### Key flags

| Flag | Description |
|---|---|
| `--model <name>` | Choose the Claude model (e.g. `claude-opus-4-5`) |
| `--no-auto-approve` | Require confirmation before every file write / command |
| `--verbose` | Stream full thinking + tool output |
| `--output-format json` | Machine-readable output for scripting |

## Project memory (CLAUDE.md)

Claude Code automatically reads `CLAUDE.md` at the root of any project it opens.
Use it to capture:

- Project overview and architecture decisions
- Coding conventions and style rules
- Common commands (`build`, `test`, `lint`)
- Gotchas and things Claude should *never* do

See [`CLAUDE.md`](./CLAUDE.md) in this repo for a template.

## Useful MCP servers

Claude Code supports [Model Context Protocol](https://modelcontextprotocol.io) servers that extend its capabilities.

```jsonc
// ~/.claude/settings.json  (example)
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "<token>" }
    },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/allowed/dir"]
    }
  }
}
```

## Global settings

`~/.claude/settings.json` controls default behaviour across all projects:

```jsonc
{
  "model": "claude-opus-4-5",
  "autoApprove": ["read_file", "list_directory"],
  "theme": "dark"
}
```

## Tips

- Keep `CLAUDE.md` concise — it is included in every prompt, so token cost matters.
- Use `#` comments in `CLAUDE.md` to leave notes for yourself that Claude will also read.
- Commit `CLAUDE.md` to every project so that team members and CI benefit from the same context.
- Run `claude --dangerously-skip-permissions` only in throw-away sandboxes; never in production environments.
