# Contributing

Thanks for improving Outfitter.

## Layout

```
packs/tooling/   # build CLIs, MCP, pipelines
packs/testing/   # browser and E2E
packs/devops/    # deploy and infra
```

Each pack is a Claude Code plugin: `.claude-plugin/plugin.json`, plus `skills/`, `commands/`, and optional `agents/`, `rules/`, `hooks/`.

The repo root `.claude-plugin/marketplace.json` lists all three packs so a clone installs with `claude plugins marketplace add "$(pwd)"`.

## Local checks

```bash
claude plugins validate ./packs/tooling
claude plugins validate ./packs/testing
claude plugins validate ./packs/devops
claude plugins validate .
```

CI runs the same validation on pull requests.

## Pack changes

- Keep skill frontmatter (`name`, `description`) accurate; the description drives triggering.
- Prefer one concern per skill. Split rather than bloating a SKILL.md.
- Do not reference private marketplaces or machine-local absolute paths in docs.
- Preserve third-party license files next to the code they cover (for example `webapp-testing/LICENSE.txt`).
- Update the pack README and root README pack tables when you add or remove a skill or command.

## Commits and PRs

- One focused change per PR.
- Describe what a user gains, not the edit trail.
- Link related issues when they exist.

## Voice

User-facing copy: first person where it fits, no em dashes, no hype words, specific over impressive.
