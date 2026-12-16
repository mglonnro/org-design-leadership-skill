# Contributing

Thanks for helping improve this skill. It is read by Claude as instructions, so every line changes how Claude answers. Edit with that in mind.

## How to propose a change

1. Create a branch, edit `plugins/org-design-leadership/skills/org-design-leadership/SKILL.md`, open a pull request.
2. Keep one topic per pull request (e.g. "add Sociocracy 3.0 patterns", "fix Yhteistoimintalaki thresholds"), so it can be reviewed and discussed on its own.
3. Explain in the PR description what changes in Claude's behaviour, and give sources for any new factual claim.

## Format rules

- Keep the YAML frontmatter at the top (`name`, `description`) intact. The `description` decides when the skill is used; change it only on purpose.
- Plain markdown only. Keep the existing heading structure.
- Keep the file focused. If a lens grows beyond a screenful, propose moving it to its own reference file instead.

## Editorial rules

These mirror the skill's own style section:

- **Name the source lens** for each idea so the reader can trace it.
- **No "progressive is better" framing.** Hierarchy is a legitimate design choice with known costs; every model, mainstream or progressive, gets the same scrutiny.
- **Be concrete:** decision domains, meetings, roles, first steps.
- **Verify current facts** (people, publications, events, laws) against a primary source before adding them, and cite it in the PR. Laws in particular change: check Finlex for the current consolidated text.
- **No proprietary or client material.** This is a public repo.
