# mbriggs-skills

Marshall's personal skills, as one plugin in a single-repo plugin marketplace. This repo is the only source of truth for these skills across claude.ai chat (web, desktop, mobile), Cowork, and Claude Code on every machine.

## Structure

```
.claude-plugin/
  marketplace.json         # Marketplace catalog; lists plugins by relative path
plugins/
  mbriggs-skills/
    .claude-plugin/
      plugin.json          # Plugin manifest (name, description, mcpServers). No version field.
    skills/
      {skill-name}/
        SKILL.md           # Skill entry point (frontmatter + instructions)
        ...                # Supporting files (personas, frameworks, templates)
```

All skills currently live in the single `mbriggs-skills` plugin and go to every surface. If that ever needs to change (e.g. keep dev-only skills out of chat), add a second folder under `plugins/` and a second entry in `marketplace.json`.

## How changes reach every device

1. Commit and push to `master` here. **Pushing is the release.**
2. claude.ai pulls it (the marketplace is added on the account with **Sync automatically** on). Direct pushes don't trigger that sync by themselves, so the job in `.github/workflows/sync-to-claude.yml` follows each one with a one-line merged pull request. README.md says why.
3. Chat and Cowork get the new version; Claude Code downloads it as `mbriggs-skills@synced` at the next session start (`/reload-plugins` to load mid-session).

### Rules that keep it from drifting

- **Pull before you start and again after you push.** The sync job adds a small commit to `master` after every direct push.
- **Edit only in this repo.** Files under `~/.claude/plugins/synced/` are overwritten by the next sync.
- **Don't save skill edits from a chat skill card.** That creates a separate standalone skill on the account. From chat, make the change as a commit/PR to this repo instead.
- **Don't keep copies elsewhere** with the same names (`~/.claude/skills/`, or a per-machine `/plugin install` of this marketplace). Same-named local copies win over the synced one and go stale.
- **To test before pushing:** `claude --plugin-dir ./plugins/mbriggs-skills` loads the working copy for one session and overrides the synced copy.

## Versioning

No `version` field in `plugin.json` or `marketplace.json`, on purpose. For a relative-path plugin in a git-hosted marketplace, the version is the commit SHA, so every push is a new version. Don't add `version` back — a pinned version stops updates until someone bumps it.

## Adding a skill

1. Create `plugins/mbriggs-skills/skills/{skill-name}/SKILL.md` with frontmatter (`name`, `description`) and full instructions.
2. Keep every supporting file inside that skill's folder. No shared top-level directories (paths outside the plugin folder are rejected).
3. Add a row to the Skills table in `README.md`, including which surfaces it works on.

## Conventions

- Skill directories use kebab-case; `SKILL.md` is always the entry point.
- Skills that need project config read overrides from `.claude/{skill-name}/` in the consuming project; end-user templates go in `skills/{skill-name}/templates/`.
- Skills are pure markdown orchestration. Anything that needs a local process (like the bundled Playwright MCP) only works in Claude Code and Cowork, not chat — note that in the README.
- Keep skills general-purpose; project-specific detail belongs in project-local overrides.
