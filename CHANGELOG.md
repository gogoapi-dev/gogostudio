# Changelog

All notable milestone releases and delta hot-updates of **GogoStudio** are documented here. Minor `v0.8.x` updates ship automatically via the Ed25519-signed in-app delta hot-update engine (~755 KB) on top of the `v0.7.0` base binary.

## v0.8.2 (Hot Update) — 2026-12-01
**Docked Live Task Progress Bar, 90s Subagent Timeout & Live Progress, Explicit Abort Resume & Cleaner Deliverable Grouping**
- **Docked Single-Truth Progress Bar (`DockedPlanBar`)**: Replaced scattered historical per-message plan cards with a single-line docked progress bar directly above the composer (click to expand with bounded scroll, scoped strictly to the latest turn, transitions cleanly to a static paused state when interrupted, dismissible when done or paused, and auto-resets on session switch).
- **Subagent 90s Independent Timeout & Step-by-Step Progress**: Isolated research subagents with an independent `AbortController` and 90s timeout (timer pauses while awaiting user approval, fallback to the main model shares the same deadline, and parallel subagents use reference counting for live status cleanup). Streams live step progress into the status bar instead of waiting silently.
- **Explicit Abort State & Safe Resume**: Persists token usage and abort reason across both in-loop and stream-level cancellations with clean `tool_use/tool_result` recovery (no orphan 400s on next turn), showing a subtle abort bar with a 1-click **Continue** action scoped strictly to the latest message.
- **Deliverable Card Cleanup & Primary/Secondary Grouping**: Immediately removes deleted temporary files from the deliverable strip, preserves total line counts when a file is written and then edited in the same turn, highlights previewable HTML/SVG entry files above a collapsible supporting CSS/JS row, and suppresses false build/typecheck Tab suggestions on pure static HTML projects while retaining detection for npm/Vite/TS/SCSS repos.
- **Cache-Safe Runtime Nudges**: Guides text-only models (without a vision helper) to prefer `browser_snapshot`/`browser_eval` over redundant screenshots and adds a subtle 6-step plan reminder inside the current tool batch without mutating the Prompt Cache prefix.

## v0.8.1 (Hot Update) — 2026-12-01
**6 Flagship Executable WorkPacks, Pre-flight Tool Probe Sheet, Built-in Local Python Helpers & Verified Turn Receipts**
- **6 Flagship Executable Engines + 6 Quick Workflows**: Rebuilt `WorkPacks` with semantic Lucide icons, mini execution pipeline strips, and a **Pre-flight Launch Sheet** (folder picker, zero-copy file drag-drop, heterogeneous dual-model selector, execution modes, Dry-Run safety lock & direct send) covering:
  1. `Web Self-Heal Loop` (start dev server → inspect & capture errors in built-in browser → red/green Diff fix → visual re-verify & revert)
  2. `Dual-Model Review` (heterogeneous draft model + independent blind-review model via `spawn_subagent` explicit `model` override, P0/P1/P2 checklist)
  3. `Bilingual PDF Lab` (layout-preserving bilingual HTML/print-PDF translation with zero-CDN compiler)
  4. `Media-to-Notes & Clips` (local audio/video transcription + zero-vision-token FFmpeg keyframe capture into illustrated Markdown notes)
  5. `Repo Explorer & Spec Pilot` (architecture map + Mermaid diagram + spec-before-code workflow)
  6. `Zero-Cloud Safe Kit` (local Python/FFmpeg batch processing with electronic PDF seal check, Dry-Run table, outbound network audit & 1-click revert)
- **200ms Local Runtime Probe & 3 Built-in Stdlib Python Scripts**: Automatically detects local `Python 3 / FFmpeg / Whisper / Git / Node.js` versions in Pre-flight with OS-matched 1-click copy install hints, and ships 3 zero-dependency stdlib Python helpers (`check_pdf_seal.py`, `extract_keyframes.py`, `build_bilingual_html.py`) over delta hot-update.
- **Verified Turn Thermal Receipt**: Added a subtle **Print Turn Receipt** action beside **Revert Turn** exporting a 2× PNG thermal receipt stamped with real verified session badges (`BATON RELAY`, `DUAL-MODEL REVIEW`, `ZERO-CLOUD · LOCAL SCRIPT ONLY`, `PROMPT CACHE HIT`).

## v0.8.0 (Milestone Hot Update) — 2026-11-30
**Infinite Thread & Invisible Epoch Relay (Native `gogo-baton@0.1.0` Engine) + 1-Click Claude Code Hooks**
- **Infinite Thread · Dual-Track Decoupling**: Natively integrates our MIT open-source [`gogo-baton@0.1.0`](https://github.com/gogoapi-dev/gogo-baton) (`gogo-baton/core`) engine (`+27.7 KB` net in `main.cjs`, 0 external runtime dependencies). Decouples the continuous UI thread (`uiMessages`) from the LLM context frame (`epochContext`) so you never have to open a new chat or type `/clear`.
- **3 Hidden Prompt-Cache Killers Fixed**: Switched system prompt timestamp from per-second to `YYYY-MM-DD` (strict byte-immutable prefix within each epoch), removed old `.slice(-24)` prefix-breaking truncation, and added Anthropic `cache_control: { type: "ephemeral" }` breakpoints (with automatic BYOK 400 fallback).
- **Write-Time SpillStore + Silent Dual-Trigger Relay**: Oversized tool outputs (`>4 KB` or `>120 lines`) spill to `~/.gogo-baton/` at write time (leaving head 30 + tail 30 + path without mutating warm prefixes). Silently compiles a 5-section local checkpoint and starts a fresh epoch only on ① cold-cache return (`TTL expired` & `>80K`) or ② context sweet-spot (`≥160K`) — enforcing `tool_use/tool_result` pairing and wholesale `thinking` strip across epochs across Anthropic, OpenAI Chat, and OpenAI Responses protocols.
- **Zero-Bloat UI & Claude Code Hooks**: Zero popups or noisy gauges — renders only a whisper-quiet clickable divider when an invisible relay occurs (`已无感接力上下文 · 省 XX% Token`). The **1-Click Sync → Claude Code** card now includes an optional checkbox to install/uninstall `gogo-baton` Hooks (preserving existing `statusLine` via `--chain`).

## v0.7.8 – v0.7.14 (Hot Updates) — 2026-11-29 – 2026-11-30
**Workbench Polish, In-Pane Browser Preview & Zero-Cost Tab Suggestions**
- **3-Step Onboarding & BYOK Hardening (`v0.7.8`)**: Dual-protocol BYOK support, 3-step first-run onboarding, zero-telemetry UA + local Key accounting, anti-blank tab switching, and automatic model list refresh.
- **Model Picker & Responsive Split-Pane (`v0.7.9 – v0.7.10`)**: Unified model capability badges with web, fixed Gemini mini classification, and resolved narrow split-pane composer clipping.
- **Focused 720px Reader & Tab Ghost Suggestions (`v0.7.11 – v0.7.12`)**: Narrowed workbench stream to a calm 720px reading column and added zero-cost local Tab ghost reply suggestions (strictly filtered to skip small talk).
- **Quiet Breathing Indicator & In-Pane `file://` Preview (`v0.7.13 – v0.7.14`)**: Simplified active-work animation to a subtle breathing dot, routed HTML/web previews through the built-in managed browser, and fixed `file://` preview & trace collapse ergonomics.

## v0.7.7 (Hot Update) — 2026-11-29
**Real-Time Voice Dictation, Full-Height Browser Split & Warm Charcoal Workbench**
- **Real-Time Continuous Voice Dictation**: Dual-engine STT (`SenseVoiceSmall` primary + `Groq Whisper` automatic failover, ~220 ms latency) with VAD auto-segmentation, live typing as you speak, terracotta mic stop control, and silence energy gating to filter background noise.
- **Seamless Full-Height Right Browser Split**: Edge-to-edge 46px tab bar aligned with the main titlebar, compact domain address bar, minimal floating takeover capsule, and automatic Electron CDP dark-mode sync with 1-click toggle.
- **Warm Charcoal Workbench & Two-State Layered Composer**: Refined warm charcoal dark palette, borderless top navigation, two-state layered composer (workspace tray on empty session / focused single card in active chat), vendor logos preserved on `ModelPicker`, Skills & Plugins moved to the left sidebar, and browser toggle moved to the titlebar.

## v0.7.6 (Hot Update) — 2026-11-28
**Production Bundle Minification & Clean Packaging**
- Enabled `esbuild --minify --legal-comments=none` across Electron main/preload/boot bundles (`main.cjs` reduced from 483 KB to 295 KB) with strict zero-sourcemap enforcement and whitelisted hot-update packing.

## v0.7.5 (Hot Update) — 2026-11-28
**Read-Only Magpie/CC-Switch Import, Pi Coding Agent (#16) & Layered Multi-Model Routing**
- **1-Click Read-Only Provider Import**: Auto-scan local `Magpie` and `CC-Switch` configs (strictly read-only, zero mutations to source files) with deduplication preview and `safeStorage` encrypted import.
- **16th Supported Tool — Pi Coding Agent**: Native `~/.pi/agent/models.json` sync (`0600` permissions, isolated backup vault).
- **Layered Subagent & Vision Helper Routing**: Route `research` subagents to fast/cheap BYOK models (with graceful fallback) and auto-delegate images for text-only main models with cached `visionSummary` and split local token accounting.
- **Pre-TTFT Client-Side Fallback & Model Aliases**: Automatic fallback to a secondary BYOK endpoint only before the first output token on `429 / 5xx` (zero local proxy ports), plus custom `Model Alias` mapping.

## v0.7.4 (Hot Update) — 2026-11-28
**Zero Silent Telemetry, Live Outbound Audit Log, Clean `$HOME` Backup Vault & Thermal Receipt**
- **Zero Silent Telemetry + Outbound Audit Log**: Permanently removed background heartbeat telemetry & `install-id.txt`; added a zero-persistence, in-memory 50-entry outbound request audit log in Settings (strictly strips keys, tokens, headers & query strings).
- **Clean `$HOME` Backup Vault**: Isolated all external tool backups into `~/.gogostudio/backups/<toolId>/` so user tool directories stay spotless; restore cleans up legacy sidecar backups too.
- **Memory & Idle WebView Reclamation**: Automatic hibernation of idle creative `<webview>` panes (`~163 MB` total across 4 processes idle) + live process memory diagnostics & 1-click cache clear (preserving login cookies).
- **Token & TPS Thermal Receipt (PNG)**: 2x Retina serrated thermal receipt card (`tok/s`, `TTFT`, cache hit rate, token breakdown) with 1-click copy (`⌘V`) and PNG download.

## v0.7.1 – v0.7.3 (Hot Updates) — 2026-11-28
**Composer & Managed Browser Ergonomics**
- Refined adaptive single-row composer toolbar, GogoStudio dot-paper canvas tray, 14px sculpted browser frame, and warm cinnabar-amber control aura.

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
