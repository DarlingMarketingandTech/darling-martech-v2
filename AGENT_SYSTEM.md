# Agent system (Darling MarTech)

This file orients **modular agent workflows** (classification, hooks, validation) alongside the main product rules in [`CLAUDE.md`](CLAUDE.md) (mirrored in [`.cursorrules`](.cursorrules)).

- **Hook worker & gates:** [`agent-system/docs/agent-system-usage.md`](agent-system/docs/agent-system-usage.md)
- **Design / strategy validation:** [`agent-system/docs/`](agent-system/docs/)

## MCP tools

Use MCP integrations **intentionally**—only when they materially improve the task. Prefer the codebase and local commands first; avoid defaulting to external tools.

**Canonical guide:** [`docs/agent/mcp-tool-usage.md`](docs/agent/mcp-tool-usage.md) (tool choice, job-type priorities, cautions, compact prompt snippet).

Do not overuse MCPs or treat the installed stack as a checklist for every prompt.
