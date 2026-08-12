# tooling

Claude Code pack for designing and building reusable tools: CLIs, MCP servers, pipelines, justfiles, and structural search.

## Install

From a clone of this monorepo (see the root README for the full flow):

```bash
claude plugins install tooling@outfitter
```

## Skills

| Skill | Purpose |
|-------|---------|
| `create-cli` | Design CLI surface area: args, flags, subcommands, help, output formats |
| `dc-cli-kit` | Build TypeScript CLIs with the dc-cli-kit framework |
| `mcporter` | List, call, auth, and codegen against MCP servers |
| `pipeline` | Chain multi-step workflows |
| `justfile-designer` | Generate, enhance, and audit justfiles |
| `ast-grep` | Structural code search with AST rules |
| `ast-grep-rule-discovery` | Mine patterns and write `sg test` rules |
| `coding-agent` | Drive headless coding agents as background processes |
| `openai-docs` | Current OpenAI product and API guidance via docs MCP |
| `skill-creator` | Create, eval, and improve Claude skills |

## Commands

| Command | Purpose |
|---------|---------|
| `/build-tool` | Build a reusable tool and register it |
| `/tool-index` | Manage a per-project tool index |

## License

MIT (see repository root). Pack contents are part of [Outfitter](https://github.com/dallascrilley/outfitter).
