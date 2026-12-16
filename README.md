# org-design-leadership: a Claude skill

A Claude skill for organisation design and leadership questions. It gives the mainstream answer (Galbraith, Mintzberg, RACI/RAPID, Kotter, the established leadership models) and then widens it with progressive lenses:

- **Coleaders** (Finland): coleadership and distributed leadership, organisational clock speed
- **Corporate Rebels**: four ways of coordinating, the 8 trends of progressive workplaces
- **Teal** (Laloux), Holacracy, Sociocracy 3.0
- **Liberating Structures**: for running the redesign conversation itself
- **Beyond Budgeting**, Haier's **RenDanHeYi**, **Humanocracy**, **Team Topologies**, **unFIX**

It also covers ownership transitions (buyouts, succession, boards), Finnish legal constraints, and a critical stance on the evidence for every model, mainstream and progressive alike.

## Install

This repository is a Claude plugin marketplace with one plugin, `org-design-leadership`, which contains the skill. Install it once and you receive every change merged to `main`.

**Claude app (claude.ai / desktop):**

1. Go to **Customize > Plugins** (claude.ai/customize/plugins).
2. Choose **Add > Add marketplace** and enter `mglonnro/org-design-leadership-skill`.
3. Add the **org-design-leadership** plugin, and turn on **Sync automatically** for the marketplace to get updates as they are merged.

A plugin added this way also syncs to Claude Code when you sign in with the same account. On Team and Enterprise plans an Owner may restrict adding marketplaces.

**Claude Code only:**

```
/plugin install org-design-leadership --marketplace mglonnro/org-design-leadership-skill
```

Updates for marketplaces you add yourself are off by default in Claude Code: turn on auto-update for this marketplace under `/plugin` → **Marketplaces**, or run `/plugin marketplace update org-design-leadership-skill`.

If you previously uploaded the skill as a ZIP, remove that copy so Claude doesn't load the skill twice.

## Layout

```
.claude-plugin/marketplace.json                                   marketplace catalog
plugins/org-design-leadership/.claude-plugin/plugin.json          plugin manifest
plugins/org-design-leadership/skills/org-design-leadership/SKILL.md   the skill (edit this)
```

The plugin has no `version` field on purpose, so installs track the latest commit on `main`.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Short version: one change per branch and pull request, keep the frontmatter intact, name the source lens for every idea, and verify factual claims before adding them.
