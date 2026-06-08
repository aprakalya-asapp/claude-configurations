# Claude Code — Project Memory

This file is read automatically by Claude Code at the start of every session.
Keep it up to date so Claude always has the right context.

---

## Repository purpose

This is a personal configurations and playbook repository for Claude Code integration.
It contains documentation, example settings, and conventions used across projects.

## Common commands

```bash
# Install Claude Code globally
npm install -g @anthropic-ai/claude-code

# Authenticate
claude auth login

# Start an interactive session in the current directory
claude

# One-shot prompt (non-interactive)
claude -p "Your prompt here"
```

## Conventions

- Prefer `--no-auto-approve` when running Claude Code in CI pipelines.
- Always commit `CLAUDE.md` to project roots so context is shared with collaborators.
- Use `--output-format json` when integrating Claude Code output into scripts.

## Do not

- Commit secrets or API keys to this repository.
- Use `--dangerously-skip-permissions` outside of isolated sandboxes.
