# Security

## Reporting a vulnerability

Email **dallas@dallascrilley.com** with:

- A description of the issue
- Steps to reproduce
- Impact you expect
- Any suggested fix

I aim to acknowledge reports within a few business days.

## Scope

Outfitter is markdown-first Claude Code plugin content (skills, commands, agents, rules, hooks). Treat anything a skill tells an agent to run as untrusted input against your own environment: review commands before approving tool use, and keep secrets out of skill files and eval fixtures.

## Out of scope

- Issues that require a private marketplace or private sibling repos
- Vulnerabilities in third-party CLIs that skills call (`agent-browser`, `rclone`, `gh`, `hcloud`, and so on); report those upstream
- Social-engineering prompts that only work if the operator approves destructive tool use without reading them
