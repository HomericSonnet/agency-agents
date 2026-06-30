# Antigravity Integration

Installs the curated roster as Antigravity skills. Each agent is prefixed with
`agency-` to avoid conflicts with existing skills.

## Install

```bash
./scripts/install.sh --tool antigravity
```

This copies generated files from `integrations/antigravity/` to
`~/.gemini/antigravity/skills/`.

## Activate A Skill

```text
Use the agency-frontend-developer skill to review this component.
```

Common slugs:

- `agency-frontend-developer`
- `agency-backend-architect`
- `agency-code-reviewer`
- `agency-reality-checker`

## Regenerate

```bash
./scripts/convert.sh --tool antigravity
```
