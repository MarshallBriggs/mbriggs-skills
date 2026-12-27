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
| `kickoff` | Ends a session cleanly: saves the live state in the repo, then opens the next session itself (or prints a paste block where it cannot). | Claude Code |
| `group-review` | Sends two or three independent reviewers at any piece of work (a design, plan, document, list or code), each from a different real-world viewpoint, then confirms what they found and fixes what is real. | Chat (one viewpoint at a time), Cowork, Claude Code |
| `my-turn` | Hands work over for manual testing: what was already checked, then one numbered list of what only you can check. | Claude Code |
| `cleanup` | Merges finished work the way the repo's rules say, then removes merged branches and idle worktrees, using only git's safe commands. | Claude Code |
| `bedtime` | Keeps the current work going overnight without questions, on a branch, and leaves a morning report. | Claude Code |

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

## Why is GitHub making pull requests by itself?

Small pull requests called "Sync direct push ... to Claude" are expected. There is nothing to do.

- **What happens:** when a change is pushed straight to `master`, a job opens a one-line pull request
  and merges it, usually within half a minute. The line is only a marker, in
  `plugins/mbriggs-skills/.last-direct-push`.
- **Why:** "Sync automatically" on claude.ai does not notice direct pushes to a personal marketplace.
  It does notice merged pull requests. This is a Claude bug:
  https://github.com/anthropics/claude-code/issues/95456
- **Where it lives:** `.github/workflows/sync-to-claude.yml`. It needs one repository setting:
  Settings, Actions, General, "Allow GitHub Actions to create and approve pull requests".
- **If skills stop updating:** look at the Actions tab for a failed run. Meanwhile, use "Check for
  updates" on claude.ai (plugins page, Add, Manage marketplaces, the menu beside the marketplace).
- **When to remove it:** once that bug is fixed. Delete the job file and the marker file, turn the
  setting off, and remove this section.

## License

MIT
