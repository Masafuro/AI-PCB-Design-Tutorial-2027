# Repository Rules

## Development Workspace (`SANDBOX/`)

- **Perform all development work under `SANDBOX/`.** All experiments, drafts, prototypes, scripts, generated artifacts, and active design work must live inside `SANDBOX/`.
- Everything under `SANDBOX/` (and lowercase `sandbox/` on case-sensitive filesystems) is excluded from Git via `.gitignore`. Do not force-add (`git add -f`) files from `SANDBOX/`.
- Do **not** create, modify, or promote files outside `SANDBOX/` (such as `hardware/`, `library/`, `mcp/`, or `docs/`) unless the user explicitly instructs you to do so.

## Related Rules

- When operating EasyEDA Pro via MCP, follow [mcp/easyeda/agent_rules.md](mcp/easyeda/agent_rules.md).
