# MemoryX Cursor Plugin

Cursor plugin for [MemoryX](https://memoryx.cloud): **metadata only** — rules plus MCP and hook references. The MCP server and all hooks run via the published package `@t0ken.ai/memoryx-mcp-server`; nothing is built or run from inside this repo.

## What this plugin provides

- **Rules** (`rules/`): **memoryx.mdc** — generic rules (when to call tools, save_memory content and metadata). **memoryx-cursor.mdc** — Cursor-only (sessionStart, stop, sessionEnd).
- **MCP** (`.mcp.json`): Points to `npx -y @t0ken.ai/memoryx-mcp-server` for tools (search_memory, save_memory, list_memory, delete_memory, get_account_info).
- **Hooks** (`hooks/hooks.json`): sessionStart, preCompact, postToolUse (with **matcher**: git push/merge/tag, gh pr create, glab mr create — only for these commands, not every tool). Save_memory reminders run only when the agent runs a matching git/MR command. All invoke `npx -y @t0ken.ai/memoryx-mcp-server --hook=...`.

## Installation

1. Install this plugin from the Cursor marketplace (or team marketplace).
2. No build step. Ensure Node.js 18+ for the npx-invoked MCP server.
3. Reload the window after installing so rules, hooks, and MCP are loaded.

## Plugin structure

- `.cursor-plugin/plugin.json` — manifest
- `rules/` — `memoryx.mdc` (generic), `memoryx-cursor.mdc` (Cursor-only)
- `hooks/hooks.json` — three hooks; postToolUse matcher is git push/merge/tag, gh pr create, glab mr create (only those commands get save_memory reminders)
- `.mcp.json` — MCP: `npx -y @t0ken.ai/memoryx-mcp-server`
- `package.json` — metadata only (no dependencies)
- `assets/logo.svg` — plugin logo

## License

MIT
