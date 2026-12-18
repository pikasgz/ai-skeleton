# AGENTS.md

AI Skeleton is a public, reusable collection of agent instructions, templates, skills, and orchestration guidance.

## Repository Rules
- Keep repository content in English; keep the portable baseline in `AGENTS-SKELETON.md` without duplicating it elsewhere.
- Put task workflows in `skills/<name>/SKILL.md`, orchestration guidance in `orchestrators/`, and generic templates in `templates/` with project-specific placeholders marked.
- Prefer tool-agnostic guidance; label unavoidable tool-specific instructions.
- Never publish secrets, credentials, personal/proprietary data, sensitive paths, or internal infrastructure details.
- Test examples or label them illustrative. Validate affected links, examples, and scripts.
- Read root and applicable nested instructions before editing; review the final diff and report validation limits.

## Contributions
- Keep changes focused and documented; preserve compatibility unless a deliberate break is documented.
- Do not claim tool or workflow support unless requirements and behavior are documented.

## Git clone protocol

- When providing a `git clone` command for a GitHub repository, use its SSH remote URL (`git@github.com:OWNER/REPOSITORY.git`) instead of HTTPS.
- Prefer SSH URLs consistently for public and private GitHub repositories. This requires the user's SSH key to be configured with GitHub and authorized for private repositories.
