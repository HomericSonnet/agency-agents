# Cursor Integration

Converts the curated roster into Cursor `.mdc` rule files. Rules are
project-scoped, so install them from your project root.

## Install

```bash
cd /your/project
/path/to/agency-agents/scripts/install.sh --tool cursor
```

This creates `.cursor/rules/<agent-slug>.mdc` files in your project.

## Activate A Rule

```text
@frontend-developer Review this React component for performance issues.
@code-reviewer Review this diff for correctness and maintainability.
```

## Regenerate

```bash
./scripts/convert.sh --tool cursor
```
