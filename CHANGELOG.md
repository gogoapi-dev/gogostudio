# Changelog

All notable milestone releases of **GogoStudio** are documented here. Minor polish updates ship automatically via the in-app delta hot-update engine.

## v0.6.3 — 2026-11-27
**UI Polish & Guest Creative Studios**
- Opened **Canvas, Image & Video** studios for direct guest browsing and template preview (only Billing keeps the login gate). Clicking Generate or Sign In intercepts cleanly to trigger the native desktop login modal and auto-refreshes into the authenticated session.
- Fixed custom BYOK model brand icons by matching model IDs first (`Claude`, `DeepSeek`, `GLM`, `Doubao`, `Qwen`, `Kimi`, `Gemini`, `Grok`, etc.) before falling back to provider `vendorKey`.
- Polished `ModelPicker` custom provider groups with a `Server` icon + `protocol · count` header, removed duplicate protocol pills on rows, reused model guides for known models, and fixed bottom BYOK button clipping.
- Aligned Overview KPI card heights with single-line non-wrapping token subtext and hid unused reload/popout buttons on guest-gated views.

## v0.6.2 — 2026-11-27
**Full Local Analytics for Guest & BYOK Mode**
- Upgraded all 4 top Overview KPI cards for Guest/BYOK mode: active custom endpoint health probing & latency pill, split local token counts (`input / cache read / output`), real local cache hit rate, active days, streak & daily peak.
- Enabled 26-week local contribution heatmap, 14-day trend bars, and 3-color stacked per-model breakdown (`Tokens / Turns` toggle + cross-filtering) without requiring cloud login.
- Upgraded bottom tabs for Guest/BYOK mode into **Local Turn Logs** (click to jump directly into session), **Custom Endpoints**, and **Available Models**.

## v0.6.1 — 2026-11-27
**BYOK Pre-Launch Security & Ergonomics Hardening**
- **Protocol Compatibility Guard**: Tagged all 15 integrations (`anthropic`, `openai`, `openai-responses`, `both`); prevents mismatched BYOK writes and auto-skips incompatible tools during batch setup.
- **OS-Level Key Encryption**: Encrypted `customProviders[].apiKey` and sensitive credentials via `Electron safeStorage` (macOS Keychain / Windows DPAPI) with `0600` file permissions.
- **Dynamic Provider Naming**: Eliminated hardcoded `"GogoAPI"` names in generated configs and Cherry Studio deep links when writing custom BYOK endpoints.
- **BYOK Quick Presets & Auto `/models` Fetch**: Added 1-click presets for DeepSeek, OpenAI, Anthropic, OpenRouter, SiliconFlow & Ollama, plus 1-click `/models` import on OpenAI-compatible endpoints.
- **Exact Model+Provider Routing**: Synced `activeProviderId` on model selection to prevent routing collisions when duplicate model IDs exist across providers.

## v0.6.0 — 2026-11-27
**Guest Mode & BYOK Custom Providers**
- Added **Guest Mode** ("Enter without signing in") and full **BYOK (Bring Your Own Key)** support for custom OpenAI (`/v1`) and Anthropic endpoints across Local Agent, WorkPacks, and 15 tool integrations.

## v0.5.4 — 2026-11-27
**Lossless Original Backup & JSONC Guard**
- Snapshots true pre-GogoStudio original config files once as `.bak.orig` (never overwritten by later profile switches) and marks newly created configs with `.gogo-created` for clean removal on restore.
- Added comment-safe JSONC stripping for tools whose config files contain comments or trailing commas.

## v0.5.3 — 2026-11-27
**Embedded Split-Pane Agent Browser**
- Built-in managed browser pane inside the Agent workbench for live dynamic page inspection, form filling, session persistence, visual diagnosis, and 1-click user takeover.

## v0.5.1 — 2026-11-27
**15-Tool 1-Click Setup, Global Profiles & Live Menu-Bar Panel**
- Expanded 1-click integrations from 9 to 15 tools (added Qwen Code, OpenClaw, Cline, Factory Droid, Goose & Cherry Studio deep-link).
- Added Global Scenario Profiles (**Budget Daily** vs **Flagship Power**) and live menu-bar Tray status panel.

## v0.4.12 — 2026-11-27
**Native PDF/Office Parsing, Web Fetch & Live `tok/s`**
- Native text & table extraction for PDF, Word (`.docx`), Excel (`.xlsx`), and PowerPoint (`.pptx`).
- Added built-in read-only webpage reader (`fetch_webpage`) and real streaming `tok/s` telemetry in `ModelPicker`.

## v0.4.5 — 2026-11-26
**In-App Delta Hot-Update Engine**
- Shipped ~500 KB delta hot updates over HK high-speed storage plus automatic long-context compaction.

## v0.4.2 — 2026-11-25
**Initial macOS & Windows Release**
- Launched GogoStudio Desktop with 9-tool 1-click config sync, local Agent workbench, and 26-week Token heatmap.
