# Integrations

This directory documents generated formats for the curated 10-agent roster.

## Generate Files

```bash
./scripts/convert.sh
```

## Install

```bash
./scripts/install.sh --tool codex
./scripts/install.sh --tool claude-code
./scripts/install.sh --tool cursor
```

Project-scoped tools such as Cursor, OpenCode, Aider, Windsurf, and Qwen should
be installed from the target project root.

## Supported Tools

- Claude Code
- GitHub Copilot
- Antigravity
- Gemini CLI
- OpenCode
- OpenClaw
- Cursor
- Aider
- Windsurf
- Kimi Code
- Qwen Code
- Codex
- Osaurus
- Hermes

Tool-specific notes live in the subdirectories.
