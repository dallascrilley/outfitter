# devops

Claude Code pack for deploy workflows, post-deploy verification, object storage transfers, and baseline GitHub CI setup.

## Prerequisites

```bash
# Object storage transfers
brew install rclone   # or your package manager

# GitHub operations
brew install gh
```

## Install

From a clone of this monorepo (see the root README for the full flow):

```bash
claude plugins install devops@outfitter
```

## Skills

| Skill | Purpose |
|-------|---------|
| `rclone` | S3 / R2 / B2 upload patterns and setup checks |
| `github-ci-setup` | Standard GitHub CI, PR templates, and repo hygiene |
| `hetzner-cloud` | Hetzner Cloud (`hcloud`) server and network operations |

## Commands

| Command | Purpose |
|---------|---------|
| `/deploy-docs` | GitHub Pages / static site deploy |
| `/deploy-verify` | Post-deploy health checks and smoke tests |

## License

MIT (see repository root). Pack contents are part of [Outfitter](https://github.com/dallascrilley/outfitter).
