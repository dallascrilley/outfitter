# testing

Claude Code pack for browser-based and end-to-end checks: agent-browser workflows, bug hunting, and QA agents.

## Prerequisites

```bash
npm install -g agent-browser
agent-browser install
```

## Install

From a clone of this monorepo (see the root README for the full flow):

```bash
claude plugins install testing@outfitter
```

## Skills

| Skill | Purpose |
|-------|---------|
| `agent-browser` | Navigate, snapshot, interact, and verify in a real browser |
| `webapp-testing` | Interactive webapp testing with agent-browser |
| `find-bugs` | Security and bug review of branch changes |
| `ae-browser-qa-agent` | Multi-agent browser QA orchestration |
| `pinchtab` | PinchTab browser automation skill |
| `peekaboo` | Peekaboo UI inspection skill |

## Commands

| Command | Purpose |
|---------|---------|
| `/test-browser` | Map changed files to routes and run agent-browser |

## Third-party notices

`skills/webapp-testing/` includes Apache License 2.0 material. The full text is in `skills/webapp-testing/LICENSE.txt`.

## License

MIT for original work (see repository root), plus Apache-2.0 for the webapp-testing skill as noted above.
