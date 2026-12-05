---
up:
  - "[[Skill Map]]"
related:
  - "[[project-intake]]"
created: 2026-07-27
tool: Claude / Cowork
status: active
---

# Things 3 MCP

Claude-specific dependency — not portable. If this AIOS ever moves to a different AI tool, this connection needs to be re-established there; the skills that depend on it (`project-intake`) would need to be re-pointed.

## Server

- **Name/source:** [hald/things-mcp](https://github.com/hald/things-mcp) — MIT licensed, 531 stars, actively maintained (11 releases). Wraps the [Things.py](https://github.com/thingsapi/things.py) library and the Things URL Scheme.
- **Version:** v0.8.1 (latest release as of setup, June 2026)
- **Install method:** `uvx things-mcp` via Claude Desktop config, `command` pointed at the full path to `uvx` (e.g. `/opt/homebrew/bin/uvx`) rather than just `uvx` — Claude Desktop is a GUI app and doesn't inherit shell PATH, so the bare command failed to spawn on first try. Requires Things 3 with "Enable Things URLs" turned on (Settings → General).

## Why this one

Full reasoning: [decision chat](https://claude.ai/share/0dffc4c1-47e2-411b-9967-ab691f6173a0)

- **Safety screen first:** started from Things' own support guidance on connecting AI tools ([culturedcode.com support article](https://culturedcode.com/things/support/articles/5510170/)) — safe methods are Things URL Scheme, Apple Shortcuts, AppleScript, and Mail to Things; unsafe is writing directly to the database or any tool asking for Things Cloud credentials.
- **Alternatives considered:** audited 7 Claude↔Things3 connectors against that guidance. Six passed as safe (all use URL Scheme and/or AppleScript): `hald/things-mcp`, `rossshannon/Things3-MCP`, `hildersantos/things-mcp`, `drjforrest/mcp-things3`, `ebowman/mcp-server-things`, `chavierto/things3-mcp`. One failed: `mattydsmith/things-cloud-mcp` — requires your actual Things Cloud username/password to talk to Cultured Code's unofficial sync protocol, which is exactly the pattern Things warns against. Ruled out immediately.
- **Final comparison — hald/things-mcp vs. rossshannon/Things3-MCP:** both safe and roughly equivalent on that front (same `things.py` local-SQLite read approach, writes via URL Scheme/AppleScript only). hald's won on:
  - Maturity/activity — 531 stars vs. 36, updated within the last two months vs. dormant since Oct 2025
  - Broader toolset — bulk-update-todos, pagination on reads, tag-usage/cleanup tool, optional HTTP transport
  - Leans on Things URL Scheme (the more "official" sanctioned method) for writes, only dropping to AppleScript for the two operations URL Scheme can't do (add-area, update-area) — rossshannon's uses AppleScript for all writes
  - rossshannon's had a couple of genuinely nice features hald's lacks (random-sampling inbox-grooming tools, a documented Markdown-checklist-in-notes workaround) but wasn't enough to outweigh the maintenance/feature gap

## Known issues

- Two connections were registered at setup (`things` and `Things_MCP`, identical tools) — likely a duplicate from initial setup. `Things_MCP` is the one currently in use. Resolve/remove the duplicate when convenient.

## Used by

- [[project-intake]] — pushes next actions directly to Things (personal side, "💃🏽 Next Actions" area, 7 GTD contexts)
