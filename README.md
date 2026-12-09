# mbriggs-skills

Marshall Briggs's personal Claude skills, packaged as a single plugin in a single-repo marketplace.

This repo is the **one source of truth**. Push to `master` and every surface picks it up:

```
edit (Claude Code on any machine / Claude Code on the web / GitHub)
        │  git push
        ▼
MarshallBriggs/mbriggs-skills  ──sync automatically──▶  claude.ai account
                                                          ├─ Chat (web, desktop, mobile)
                                                          ├─ Cowork
                                                          └─ Claude Code on every signed-in machine (mbriggs-skills@synced)
```

## Install

### Recommended: once, on your claude.ai account

1. Go to **Customize → Plugins** (claude.ai/customize/plugins) → **Add → Add marketplace**.
2. Enter `MarshallBriggs/mbriggs-skills`.
3. Add the `mbriggs-skills` plugin, then open the marketplace and turn on **Sync automatically**.

That's it. Chat and Cowork use it right away; Claude Code (v2.1.273+, signed in with your claude.ai account, not an API key) downloads it as `mbriggs-skills@synced` at the next session start.

> Don't also install it per machine with `/plugin install`. A machine-installed copy with the same name wins over the synced copy and won't follow your account's updates. If you installed it that way before, remove it:
>
> ```bash
> claude plugin marketplace remove mbriggs-skills
> ```

### Claude Code only (no claude.ai account sync)

```bash
claude plugin marketplace add MarshallBriggs/mbriggs-skills
claude plugin install mbriggs-skills@mbriggs-skills
```

Then turn on auto-update for the marketplace in `/plugin` → **Marketplaces** (it's off by default for personal marketplaces).

## Skills

| Skill | What it does | Works in |
|---|---|---|
| `analysis-story-deck` | At the end of an analysis session, inventories the findings (chat, multi-tab artifact, refreshed queries) into a Finds Log, helps you shape the story you lead, then builds a Claude Slides deck plus a one-page PDF summary diagram. | Chat, Cowork (Claude Code falls back to .pptx/PDF files) |
| `grill-me` | Interviews you exhaustively about a feature, idea, or procedure until no open questions remain, then outputs a dossier (PRD, GitHub issue, spec, or freeform). | Chat, Cowork, Claude Code |
| `playtest` | Autonomous UX playtest: simulates a user persona navigating your app in a real browser and produces structured feedback, bug, and competitive reports. | Claude Code, Cowork (needs Playwright MCP) |
| `smoketest` | Reads the git diff, builds a tailored checklist, and verifies the changes in a real browser. | Claude Code, Cowork (needs Playwright MCP) |

The plugin bundles the Playwright MCP server (`npx @playwright/mcp`). It's a local server, so it loads in Claude Code and in Cowork sessions that run on your computer; chat ignores it. `playtest` and `smoketest` appear in chat but can't drive a browser there.

In Claude Code, invoke as `/mbriggs-skills:<skill>`.

### playtest customization

The skill works with generic personas, but you'll get better results with project-local overrides:

| What | Template | Override path |
|------|----------|---------------|
| App config (required) | — | `.claude/playtest/config.md` |
| Custom personas | [persona_template.md](plugins/mbriggs-skills/skills/playtest/templates/persona_template.md) | `.claude/playtest/personas/*.md` |
| Competitive landscape | [competitive_landscape_template.md](plugins/mbriggs-skills/skills/playtest/templates/competitive_landscape_template.md) | `.claude/playtest/competitive_landscape.md` |
| Evaluation framework | — | `.claude/playtest/evaluation_framework.md` |

See the [project setup guide](plugins/mbriggs-skills/skills/playtest/templates/project_setup_guide.md). Running `/mbriggs-skills:playtest` without a config walks you through setup.

### smoketest customization

Project config lives at `.claude/smoketest/config.md` and is scaffolded on first run (template: [config_template.md](plugins/mbriggs-skills/skills/smoketest/templates/config_template.md)).

## License

MIT
