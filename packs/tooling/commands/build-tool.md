---
description: Build a new reusable tool (CLI, MCP server, justfile recipe, pipeline, or script) and register it in the tool index
argument-hint: [description of the tool to build]
---

# Build Tool

Build a reusable tool for: $ARGUMENTS

## Instructions

1. **Clarify the surface.** Decide whether this is a CLI, MCP server, justfile recipe, pipeline step, or small script. Prefer the smallest form that a later agent can invoke without re-deriving the workflow.

2. **Design before coding.**
   - CLI: use the `create-cli` skill for args, flags, help, and exit codes; use `dc-cli-kit` when the implementation is TypeScript.
   - MCP: use the `mcporter` skill for server interaction and codegen patterns.
   - Task runner: use `justfile-designer` for recipes and conventions.
   - Multi-step automation: use the `pipeline` skill.
   - Structural refactors or lint rules: use `ast-grep` / `ast-grep-rule-discovery`.

3. **Implement and verify.** Write the tool, add a minimal smoke path (help text, dry-run, or unit check), and run it once against a real example.

4. **Register.** After the tool works, register it with `/tool-index add` and sync the catalog with `/tool-index sync` so the next session can find it.
