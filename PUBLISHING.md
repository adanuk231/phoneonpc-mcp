# Publishing the agent kit (internal)

This folder becomes its own public GitHub repo (planned: `adanuk231/iphone-desk-agent`; rename
everything if the product name changes - see marketing/deskmirror/growth/NAME-SHORTLIST.md).
Researched 2026-10-07; details in the memory note `mcp-distribution`.

## Before anything is published
- [ ] Final product name (the folder says "iPhone Desk" / `iphone-desk` throughout).
- [ ] Privacy policy URL (Anthropic and OpenAI both require one). Content: everything stays on
      the PC; screenshots go only to the AI app the user connected; the licence check is the
      only call leaving the LAN.
- [ ] Prove the flow on an iPhone with Developer Mode off (board task p1).
- [ ] LICENSE file (MIT) in the public repo.
- [ ] A Store/installer build that contains the MCP server (it ships inside the app from
      v0.4.40 on: `iPhoneDesk.exe --mcp` and `http://127.0.0.1:8772/mcp`).

## Where it goes, in order of value
1. **Anthropic directory, as a plugin** - claude.ai/directory/manage (any paid plan, free).
   Lists in Claude Code's `claude-plugins-official` and Cowork; not in Claude chat. Needs: public
   repo, README of 40+ words, LICENSE, privacy policy, data-handling answers. Tools carry
   `title` and read-only / destructive hints already. Our `.mcp.json` is an HTTP URL on
   127.0.0.1 (no binary in the plugin, so nothing for review to hold).
2. **Our own marketplace** (works today, no review): `/plugin marketplace add <repo>`.
3. **Codex plugin** - `codex plugin marketplace add <repo>`; the OpenAI Plugin Directory takes
   only public HTTPS servers, so a listing there waits for a relay (not planned for v1).
   Check `.codex-plugin/plugin.json` against developers.openai.com/codex/plugins/build before
   publishing - its field names are from research, not yet tried.
4. **MCP Registry** (`mcp-publisher`, `server.json`): needs a package it knows (npm, PyPI,
   NuGet, OCI, or an .mcpb on GitHub Releases). Ours is inside a Windows app, so this waits for
   a thin connector package (e.g. an .mcpb whose server runs `iPhoneDesk.exe --mcp`).
5. **Cline marketplace** (GitHub issue on cline/mcp-marketplace, 400x400 logo,
   llms-install.md - done), **Cursor directory**, **Smithery**, **Glama / PulseMCP** (claim).

## Not possible without a cloud relay
ChatGPT (OpenAI Plugin Directory) and claude.ai web/mobile connectors accept only remote HTTPS
servers with OAuth. That needs our own relay service carrying the phone's screenshots, a
heavier privacy policy and a security review. Decide on demand, not for v1.

## Later: Microsoft Store (MSIX) build
- Declare an App Execution Alias (`iphonedesk.exe`) so configs never point into WindowsApps.
- Writes to other apps' AppData files are virtualized under MSIX (new files) - AiConnect only
  edits Claude Desktop's existing config; for the Store build switch Claude Desktop to a .mcpb.
- Windows' On-device Agent Registry (MSIX app extension `com.microsoft.windows.ai.mcpServer`):
  Windows 11 only, preview; test whether a contained server can reach the app at all.
