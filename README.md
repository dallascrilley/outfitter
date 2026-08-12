# Outfitter: Claude Code packs to build, test, and deploy

Plugin packs that equip a Claude Code agent with the skills, commands, and rules I use when building tools, verifying UI, and shipping deploys.

## Packs

| Pack | What it does |
|------|----------------|
| [`tooling`](packs/tooling/) | Design and implement CLIs, MCP servers, pipelines, justfiles, and structural search |
| [`testing`](packs/testing/) | Browser and E2E workflows with agent-browser, bug finding, and QA agents |
| [`devops`](packs/devops/) | Deploy docs, post-deploy verify, rclone transfers, Hetzner Cloud, GitHub CI setup |

Each pack is a standalone Claude Code plugin (its own `.claude-plugin/plugin.json`). Install only the packs you need.

## Provenance

Outfitter is **packaging and workflow content** for Claude Code (markdown skills, commands, agents, rules). It is not an application runtime. Some skills are first-party; others are third-party or derived—see [NOTICE](NOTICE) and any per-skill `LICENSE` files (for example `packs/testing/skills/webapp-testing/LICENSE.txt`).

## Install

Outfitter installs from a local clone. Register the clone as a marketplace source, then install packs by name. No hosted marketplace is required.

```bash
git clone https://github.com/dallascrilley/outfitter.git
cd outfitter

# Register this clone (use an absolute path; bare "." is rejected by the CLI)
claude plugins marketplace add "$(pwd)"

# Install the packs you want
claude plugins install tooling@outfitter
claude plugins install testing@outfitter
claude plugins install devops@outfitter
```

Equivalent from the parent directory: `claude plugins marketplace add ./outfitter`.

After install, restart Claude Code (or start a new session) so skills and commands load.

### Validate without installing

```bash
claude plugins validate ./packs/tooling
claude plugins validate ./packs/testing
claude plugins validate ./packs/devops
claude plugins validate .   # marketplace manifest
```

### Update

```bash
cd /path/to/outfitter
git pull
claude plugins marketplace update outfitter
claude plugins update tooling@outfitter   # repeat per installed pack
```

### Remove

```bash
claude plugins uninstall tooling@outfitter
claude plugins uninstall testing@outfitter
claude plugins uninstall devops@outfitter
claude plugins marketplace remove outfitter
```

## Prerequisites by pack

| Pack | Optional host tools |
|------|---------------------|
| tooling | `ast-grep` / `sg` for structural search skills |
| testing | `npm install -g agent-browser && agent-browser install` |
| devops | `rclone`, `gh`; `hcloud` for the Hetzner skill |

## What each pack contains

### tooling

- **Skills:** `create-cli`, `dc-cli-kit`, `mcporter`, `pipeline`, `justfile-designer`, `ast-grep`, `ast-grep-rule-discovery`, `coding-agent`, `openai-docs`, `skill-creator`
- **Commands:** `/build-tool`, `/tool-index`

### testing

- **Skills:** `agent-browser`, `webapp-testing`, `find-bugs`, `ae-browser-qa-agent`, `pinchtab`, `peekaboo`
- **Commands:** `/test-browser`
- **Agents / rules:** browser tester agent; browser-testing rule

### devops

- **Skills:** `rclone`, `github-ci-setup`, `hetzner-cloud`
- **Commands:** `/deploy-docs`, `/deploy-verify`
- **Agents / rules:** deployment-verification agent; deploy-safety rule

## Non-goals

- This is not a hosted marketplace and is not published through one.
- Packs do not install host binaries for you; install `agent-browser`, `rclone`, `gh`, and friends yourself.
- Skills assume Claude Code. They are not free-standing CLI products.
- I am not trying to cover every stack. Packs match workflows I actually run.

## License

MIT. Copyright Dallas Crilley 2025-2026. See [LICENSE](LICENSE).

### Third-party

The `webapp-testing` skill under `packs/testing/skills/webapp-testing/` carries an [Apache License 2.0](packs/testing/skills/webapp-testing/LICENSE.txt). That file stays with the skill; Apache terms apply to that material.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Security reports: [SECURITY.md](SECURITY.md).
