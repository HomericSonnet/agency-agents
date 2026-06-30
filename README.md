# Curated Agency Agents

This fork is a deliberately small engineering-focused subset of
`msitarzewski/agency-agents`.

It keeps 10 high-signal agents for code work and removes the broad business,
marketing, sales, growth, academic, and novelty agents from the upstream
collection.

## Why This Fork Exists

The upstream repository is useful as a large prompt catalog, but installing the
whole roster adds too much context noise for day-to-day coding work. This fork
keeps agents that help with a practical engineering loop:

1. Understand the codebase.
2. Choose the smallest safe change.
3. Design only when architecture is actually needed.
4. Implement frontend/backend work.
5. Review code for correctness and security.
6. Verify behavior with evidence.

## Included Agents

### Engineering

- [Codebase Onboarding Engineer](engineering/engineering-codebase-onboarding-engineer.md)
- [Minimal Change Engineer](engineering/engineering-minimal-change-engineer.md)
- [Code Reviewer](engineering/engineering-code-reviewer.md)
- [Software Architect](engineering/engineering-software-architect.md)
- [Backend Architect](engineering/engineering-backend-architect.md)
- [Frontend Developer](engineering/engineering-frontend-developer.md)

### Security

- [Application Security Engineer](security/security-appsec-engineer.md)

### Testing

- [API Tester](testing/testing-api-tester.md)
- [Evidence Collector](testing/testing-evidence-collector.md)
- [Reality Checker](testing/testing-reality-checker.md)

## Removed

Removed categories include academic, design, finance, game development, GIS,
marketing, paid media, product, project management, sales, spatial computing,
specialized, and support.

Removed content includes:

- marketing and growth agents
- sales and outbound agents
- generic business strategy personas
- broad "agency" orchestration playbooks
- inflated claims and showcase material
- non-coding workflow examples

## Usage

Generate integration files:

```bash
./scripts/convert.sh
```

Install into a specific tool:

```bash
./scripts/install.sh --tool codex
./scripts/install.sh --tool claude-code
./scripts/install.sh --tool cursor
```

Install only a subset:

```bash
./scripts/install.sh --tool codex --agent minimal-change-engineer,code-reviewer
./scripts/install.sh --tool claude-code --division engineering
```

## Validation

```bash
./scripts/lint-agents.sh
./scripts/check-divisions.sh
./scripts/check-tools.sh
./scripts/check-agent-originality.sh
```

## Selection Standard

An agent stays in this fork only if it improves coding work directly. A useful
agent must reduce one of these risks:

- misunderstanding an unfamiliar codebase
- changing more code than needed
- weak architecture decisions
- insecure implementation
- untested behavior
- unsupported "looks good" claims

Everything else belongs upstream, not here.

## License

MIT, inherited from the upstream project.
