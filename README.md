# joelhooks/skills

Public-safe, generally useful agent skills promoted out of private or project-specific workflows.

## Promotion rule

- Keep private/operator-specific adaptations in `joelhooks/dark-wizard/skills`.
- Keep product/domain doctrine in its owning repo.
- Promote here when a skill is useful across projects and can be shared without machine-specific state, private Brain paths, secrets, customer data, or paid/private source material.
- Record upstream/private inspiration as `basis:` when useful, but rewrite the skill so it stands on its own.

## Skills

- [`uncomplect`](skills/uncomplect/SKILL.md) - Replace accidental architecture by separating braided concerns, deepening interfaces, and optimizing modules for deletion.
- [`vision-forge`](skills/vision-forge/SKILL.md) - Create a scoped vision document for external actors and decision boundaries.

## Install

List the skills:

```bash
npx skills add joelhooks/skills --list
```

Install one globally:

```bash
npx skills add joelhooks/skills --skill uncomplect --global
```

## Shape

```txt
skills/<skill-name>/SKILL.md
```

Each skill is concise, trigger-rich, and portable across agent harnesses.
