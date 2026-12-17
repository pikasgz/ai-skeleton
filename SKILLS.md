# Agent Skills

Skills package task-specific knowledge and repeatable procedures. Keep repository-wide rules/context in `AGENTS.md`; put task workflows here.

## Structure
Prefer one focused directory per skill:
```
skills/<name>/
  SKILL.md
  scripts/       # optional
  references/    # optional
  assets/        # optional
```

## Authoring
- Write in English; state purpose, activation criteria, inputs, procedure, outputs, dependencies, and limitations.
- Make steps deterministic and verifiable; distinguish requirements from recommendations.
- Assume no tools, credentials, network, or file access unless explicitly available.
- Never include secrets or private user data.
- Link shared references instead of duplicating them. Keep examples minimal, executable, and placeholders explicit.

## Maintenance
- Update skills when workflows or interfaces change.
- Validate scripts/examples when practical; document external requirements.
- Consolidate overlap or define clear boundaries; avoid conflicting procedures.
