# Aider Integration

The curated agent roster is consolidated into a single `CONVENTIONS.md` file.
Aider reads this file automatically when it is present in your project root.

## Install

```bash
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool aider
```

## Activate An Agent

Reference the agent by name:

```text
Use the Frontend Developer agent to refactor this component.
Apply the Reality Checker agent to verify this with evidence.
```

## Regenerate

```bash
./scripts/convert.sh --tool aider
```
