# Agent Skills

This document defines repository conventions for reusable agent skills.

## Purpose

A skill packages task-specific knowledge, repeatable procedures, and supporting resources. Keep general repository behavior and project context in `AGENTS.md`; keep task execution guidance in skills.

## Structure

Prefer one directory per skill:

```text
skills/
  skill-name/
    SKILL.md
    scripts/
    references/
    assets/
```

Only add supporting directories when the skill needs them. Keep each skill focused on one coherent capability.

## Authoring

- Write skill instructions in English.
- State the skill's purpose, when to use it, required inputs, procedure, expected outputs, and limitations.
- Make steps deterministic and verifiable where possible.
- Distinguish mandatory steps from recommendations.
- Do not assume access to tools, credentials, networks, or local files unless explicitly available.
- Never embed secrets or private user data.
- Prefer links to shared references over duplicating long instructions.
- Keep examples minimal and executable; clearly label placeholders.

## Maintenance

- Update a skill when its workflow or supporting interfaces change.
- Validate scripts and examples when practical.
- Document required tools and external dependencies.
- Avoid overlapping skills with conflicting procedures; consolidate or define clear boundaries.
