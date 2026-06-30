# Contributing

This fork is intentionally small. It is not a general prompt marketplace.

## Scope

Accepted changes:

- Improve one of the retained engineering, security, or testing agents.
- Add concrete examples that make an agent more useful in code work.
- Fix conversion, install, or validation scripts.
- Remove vague, inflated, or outdated instructions.

Rejected changes:

- Marketing, sales, growth, social media, academic, finance, HR, or generic
  business agents.
- New divisions unless there is a strong coding-workflow reason.
- Large prompt expansions that add tone without improving behavior.
- Claims like "production ready", "battle-tested", or "100%" without evidence.

## Agent Standard

Every retained agent should be:

- specific enough to change model behavior
- short enough to avoid context noise
- grounded in concrete deliverables
- compatible with the conversion scripts
- useful for repository work in Codex, Claude Code, Cursor, or similar tools

Run checks before submitting:

```bash
./scripts/lint-agents.sh
./scripts/check-divisions.sh
./scripts/check-tools.sh
./scripts/check-agent-originality.sh
```
