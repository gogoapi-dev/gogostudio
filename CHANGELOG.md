# Changelog

All notable milestone releases of **GogoStudio** are documented here. Minor polish updates ship automatically via the Ed25519-signed in-app delta hot-update engine.

## v0.7.0 GA — 2026-11-28
**MCP Ecosystem, 1-Click Local MCP Import, Skills System & GA Security Hardening**
- **Full MCP Support (Stdio & Streamable HTTP)**: Connect external MCP servers with automatic macOS login-shell `PATH` hydration, Windows `.cmd` safe escaping, `Mcp-Session-Id` persistence, concurrent init deduplication, and process-group cleanup.
- **1-Click Import from Local Tools**: Auto-scan and deduplicate existing `mcpServers` from **Claude Code, Cursor, Codex, and Windsurf** with checkbox preview and encrypted persistence.
- **3-Tier Isolated Skills & Research Subagents**: Built-in (`code-audit`, `web-debug`, `release-check`), global (`~/.claude/skills`, `~/.gogostudio/skills`), and workspace skills (isolated so workspace skills never hijack built-in/global names).
- **Composer `@file` Fuzzy Picker & Capability Pill**: Type `@` inside a mounted workspace to fuzzy-search and insert relative file paths; inspect active MCP servers & Skills right from the composer toolbar.
- **Built-in Web Search, Background Tasks & BYOK Resilience**: Multi-engine `web_search` (`cn.bing.com` / `www.bing.com` / DuckDuckGo with 5-min cache), background dev-server task manager (`start` / `logs` / `stop` with process-group kill), Anthropic `thinking + signature` & DeepSeek `reasoning_content` replay, truncated tool-arg recovery, and Anthropic BYOK `max_tokens` auto-fallback.
- **GA Security Hardening**:
  - **Workspace Trust Guard**: Blocks untrusted `.mcp.json` / project rules / skills by `workspacePath + SHA-256`; previews full commands & highlights dangerous injection env vars (`NODE_OPTIONS`, `DYLD_*`, `LD_PRELOAD`, etc.) in red.
  - **Ed25519-Signed Hot Updates**: Verifies delta bundles against a pinned Ed25519 public key + SHA-256 + anti-downgrade check; locks official `webOrigin` / `apiOrigin`.
  - **3-Tier Approval & Anti-Exfiltration**: Distinct `always` / `dangerous-only` / `auto-workspace` semantics, per-MCP `trustedAutoApprove`, strict `file://` workspace preview isolation, DNS-resolved per-hop SSRF blocking in `fetch_webpage`, URL query/`#hash`/subdomain exfiltration guards, `save_memory` confirmation, and same-origin token isolation.

## v0.6.3 — 2026-11-27
**UI Polish & Guest Creative Studios**
- Opened **Canvas, Image & Video** studios for direct guest browsing and template preview (only Billing keeps the login gate).
- Fixed custom BYOK model brand icons by matching model IDs first (`Claude`, `DeepSeek`, `GLM`, `Doubao`, `Qwen`, `Kimi`, `Gemini`, `Grok`, etc.).
- Polished `ModelPicker` custom provider groups and aligned Overview KPI card heights.

## v0.6.2 — 2026-11-27
**Full Local Analytics for Guest & BYOK Mode**
- Upgraded all 4 top Overview KPI cards, 26-week local contribution heatmap, 14-day trend bars, 3-color stacked per-model breakdown, and clickable local turn logs for Guest/BYOK mode.

## v0.6.1 — 2026-11-27
**BYOK Pre-Launch Security & Ergonomics Hardening**
- Protocol Compatibility Guard across all 15 integrations, OS Keychain/DPAPI encryption via `Electron safeStorage`, dynamic BYOK provider naming, 6 vendor presets & 1-click `/models` import.

## v0.6.0 — 2026-11-27
**Guest Mode & BYOK Custom Providers**
- Added Guest Mode ("Enter without signing in") and full BYOK support for custom OpenAI (`/v1`) and Anthropic endpoints.

## v0.5.1 — 2026-11-27
**15-Tool 1-Click Setup, Global Profiles & Live Menu-Bar Panel**
- Expanded 1-click integrations from 9 to 15 tools, added Global Scenario Profiles (`Budget` / `Flagship`) and live menu-bar Tray status panel.

## v0.4.12 — 2026-11-27
**Native PDF/Office Parsing, Web Fetch & Live `tok/s`**
- Native text & table extraction for PDF, Word (`.docx`), Excel (`.xlsx`), and PowerPoint (`.pptx`).

## v0.4.2 — 2026-11-25
**Initial macOS & Windows Release**
- Launched GogoStudio Desktop with 9-tool 1-click config sync, local Agent workbench, and 26-week Token heatmap.
