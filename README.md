<div align="center">

<img src="https://avatars.githubusercontent.com/u/361976930?s=200&v=4" width="84" height="84" alt="GogoStudio Logo" style="border-radius: 18px;" />

# GogoStudio

**Free native desktop AI Agent workbench (MCP · Skills · `@file`) & 1-click config manager for 16 AI coding tools.**  
*Guest Mode & BYOK (OpenAI / Anthropic / Ollama) supported out of the box — zero forced sign-in, zero silent telemetry.*

<p>
  <strong>English</strong> ·
  <a href="./README.zh-CN.md">简体中文</a> ·
  <a href="https://gogoapi.dev/download">Official Download</a> ·
  <a href="https://gogoapi.dev/docs">Docs</a> ·
  <a href="https://github.com/gogoapi-dev/gogo-baton">gogo-baton (MIT)</a>
</p>

<p>
  <a href="https://github.com/gogoapi-dev/gogostudio/releases"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgogoapi.dev%2Freleases%2Flatest.json&query=%24.version&prefix=v&label=latest&color=BE3B28&style=flat-square" alt="Latest Version" /></a>
  <img src="https://img.shields.io/badge/platform-macOS%20(arm64%20%7C%20x64)%20%7C%20Windows%20(x64)-18181B?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/BYOK-OpenAI%20%7C%20Anthropic%20%7C%20Ollama-10B981?style=flat-square" alt="BYOK" />
  <img src="https://img.shields.io/badge/MCP%20%2B%20Skills-1--Click%20Import-7C3AED?style=flat-square" alt="MCP + Skills" />
  <img src="https://img.shields.io/badge/1--Click%20Tools-16%20Clients-2563EB?style=flat-square" alt="16 Tools" />
  <img src="https://img.shields.io/badge/Privacy-Zero%20Silent%20Telemetry-059669?style=flat-square" alt="Zero Telemetry" />
</p>

</div>

---

<div align="center">
  <a href="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/gogostudio-v0.8.0-flagship-promo.mp4" title="Watch the 55s GogoStudio v0.8.0 Flagship Tour (1080p with Narration)">
    <img src="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/gogostudio-v0.8.0-flagship-poster.jpg" width="100%" alt="GogoStudio v0.8.0 55s Flagship Promo — Infinite Thread, 16 CLIs, 163MB Lightweight" />
  </a>
  <p>
    ▶️ <a href="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/gogostudio-v0.8.0-flagship-promo.mp4"><strong>Watch the 55s GogoStudio v0.8.0 Flagship Film (1080p HD · Audio)</strong></a> ·
    <a href="https://gogoapi.dev/download"><strong>Inline Player &amp; Direct Download</strong></a>
  </p>
</div>

## Why GogoStudio?

If you use multiple AI coding tools — **Claude Code, Codex, OpenCode, Cline, Qwen Code, Kimi Code, Qoder, Goose, Cherry Studio** — you already know the pain:

- Hunting down 16 different hidden config paths (`.json`, `.toml`, `.yaml`, `JSONC` with comments, `0600` credentials files)
- Breaking existing MCP servers, plugins, or keybindings — or polluting `$HOME` dotfiles with `.bak` clutter
- Re-configuring the same providers and MCP servers over and over across desktop AI clients
- Worrying about silent telemetry heartbeats, untrusted `.mcp.json` commands, or leaking local secrets

**GogoStudio (v0.7 GA+) solves all of this in one lightweight, security-hardened native desktop app (macOS & Windows):**

1. **Guest Mode, Full BYOK & Read-Only Migration (Free Forever)** — Launch without an account, plug in your own **OpenAI / Anthropic / DeepSeek / OpenRouter / SiliconFlow / Ollama** endpoints (6 one-click presets + auto `/models` fetch), or **read-only import** existing providers from **Magpie** and **CC-Switch** without touching source files.
2. **16-Tool 1-Click Sync + Clean `$HOME` Backup Vault** — Surgical field-level merging (including **Claude Code, Codex, DeepSeek Harness, Pi Coding Agent**, etc.) preserves your MCP servers, shortcuts, and JSONC comments; isolates all backups in `~/.gogostudio/backups/` (zero `$HOME` pollution); never silently resurrects deleted configs; and supports **1-click per-tool or full rollback**.
3. **Full MCP Ecosystem + 1-Click Local MCP Import** — Supports both **Stdio** and **Streamable HTTP** MCP servers (`Mcp-Session-Id` aware, macOS login-shell `PATH` hydrated, Windows `.cmd` safe). Click **Import from Local Tools** to auto-discover & deduplicate existing MCP servers from **Claude Code, Cursor, Codex, and Windsurf** in 3 seconds.
4. **Layered Multi-Model Agent, Live Voice & Full-Height Browser Split (`@file` · Skills · BG Tasks)** — Mount any folder for line-level red/green Diff editing with persistent revert, dictate prompts hands-free via **real-time dual-engine voice STT** (`~220 ms`, VAD auto-segmentation), route **Research Subagents** to fast/cheap models (e.g., DeepSeek/GLM), auto-delegate screenshots to a cached **Vision Helper** for text-only main models, bind a client-side **pre-TTFT Fallback** (zero local proxy port), load **3-tier isolated Skills**, parse **PDF / Word / Excel / PPT**, and inspect live pages in an **edge-to-edge split-pane browser with automatic CDP dark-mode sync**.
5. **Zero Silent Telemetry & Live Outbound Audit Log** — Zero background heartbeats or anonymous device tracking. Inspect the last 50 outbound requests (origin, path, status, latency — keys/queries strictly stripped) live in memory inside Settings, alongside **Workspace Trust Guard** (red-flagging `NODE_OPTIONS`/`DYLD_*`/`LD_PRELOAD`), **Ed25519-signed** hot updates, **OS Keychain / DPAPI** (`0600`), idle WebView memory reclamation (`~163 MB` idle), and DNS-resolved **SSRF** protection.
6. **Local 26-Week Heatmap & Token/TPS Thermal Receipt** — Even in Guest/BYOK mode, get split per-model token breakdown (`input / cache read / output`, subagent & vision accounted separately), 26-week activity grid, and 1-click **2x Retina Token & TPS Thermal Receipt** PNG export (`tok/s`, `TTFT`, cache hit rate).
7. **Infinite Thread & Invisible Epoch Relay (`v0.8.0`, Powered by Open-Source [`gogo-baton`](https://github.com/gogoapi-dev/gogo-baton))** — Never open a new chat or type `/clear` again: decouples the continuous UI thread from the LLM context frame, spills oversized tool outputs (`>4 KB`) at write time without mutating warm Prompt Cache prefixes, silently hands off a fresh epoch on cold-cache return (`>80K`) or `160K` sweet-spot with zero popups, and optionally installs `gogo-baton` Hooks right from the 1-click Claude Code sync card.
8. **6 Flagship Executable WorkPacks & Verified Turn Receipts (`v0.8.1`)** — Goes beyond generic prompt cards with Pre-flight Launch Sheets, 200ms local runtime detection (`Python / FFmpeg / Whisper / Git / Node`), 3 bundled stdlib Python helpers (PDF electronic seal check, zero-vision-token FFmpeg keyframe extraction, zero-CDN bilingual PDF compiler), true heterogeneous Dual-Model Review, Web Self-Heal Loop inside the built-in browser, and 1-click verified Turn Thermal Receipts right beside Revert Turn.
9. **Docked Live Progress, 90s Subagent Guard & Explicit Abort Resume (`v0.8.2`)** — Keeps long multi-step runs readable and controllable with a single-line docked task progress bar above the composer, 90s independent subagent timeouts with live progress streaming (pausing during user approval), explicit abort bars with 1-click continuation on the latest turn, clean primary/secondary deliverable grouping (auto-removing deleted temp files), and static-HTML-aware Tab suggestions.

---

## Screenshots

<details open>
<summary><strong>Local Agent Workbench (Diff Revert, @file, Native PDF/Office Parsing, Managed Browser &amp; Infinite Thread)</strong></summary>
<br />
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/agent-dark.png?v=0.8.0" />
  <source media="(prefers-color-scheme: light)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/agent-light.png?v=0.8.0" />
  <img src="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/agent-dark.png?v=0.8.0" alt="GogoStudio Local Agent Workbench" width="100%" />
</picture>
</details>

<details>
<summary><strong>16-Tool 1-Click Integrations, Claude Code gogo-baton Hooks &amp; Lossless Rollback</strong></summary>
<br />
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/integrations-dark.png?v=0.8.0" />
  <source media="(prefers-color-scheme: light)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/integrations-light.png?v=0.8.0" />
  <img src="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/integrations-dark.png?v=0.8.0" alt="GogoStudio 16-Tool 1-Click Integrations" width="100%" />
</picture>
</details>

<details>
<summary><strong>Overview Dashboard (26-Week Heatmap, Stacked Model Breakdown &amp; Usage Logs)</strong></summary>
<br />
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/overview-dark.png?v=0.8.0" />
  <source media="(prefers-color-scheme: light)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/overview-light.png?v=0.8.0" />
  <img src="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/overview-dark.png?v=0.8.0" alt="GogoStudio Overview Dashboard" width="100%" />
</picture>
</details>

<details>
<summary><strong>16 Built-in WorkPacks &amp; Custom Role Templates</strong></summary>
<br />
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/packs-dark.png?v=0.8.0" />
  <source media="(prefers-color-scheme: light)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/packs-light.png?v=0.8.0" />
  <img src="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/packs-dark.png?v=0.8.0" alt="GogoStudio WorkPacks" width="100%" />
</picture>
</details>

---

## 16 Supported AI Coding & Office Tools (1-Click Sync + Rollback)

| Tool | Config Target | Protocol | Key Behavior |
| :--- | :--- | :---: | :--- |
| **Claude Code CLI** | `~/.claude/settings.json` | `anthropic` | Preserves existing settings; maps Sonnet / Opus / Haiku defaults |
| **Codex / ChatGPT CLI** | `~/.codex/config.toml`, `auth.json`, model catalog | `openai-responses` | Preserves MCP/plugins/skills; syncs full model catalog JSON |
| **DeepSeek Harness** | `~/.dsh/profiles/desktop/cordis.patch.yml`, `.credentials.yaml` | `openai` | Preserves official account; writes `0600` credentials safely |
| **Pi Coding Agent** | `~/.pi/agent/models.json` | `both` | Injects custom provider & model catalog (`0600`), preserves existing entries |
| **OpenCode** | `~/.config/opencode/opencode.json` | `openai` | Appends provider block with `setCacheKey: true` |
| **Cline (CLI & VS Code)** | `~/.cline/data/settings/providers.json`, `models.json` | `openai` | Configures `openai-compatible` provider + model catalog |
| **Qwen Code CLI** | `~/.qwen/settings.json` | `openai` | Preserves existing `modelProviders`; skips login screen |
| **OpenClaw** | `~/.openclaw/openclaw.json` | `openai` | Schema-safe provider merge with hot-reload support |
| **Kimi Code** | `~/.kimi-code/config.toml` | `openai` | Appends marked TOML block without touching official auth |
| **Qoder (Global + CN)** | `~/.qoder/settings.json`, `~/.qoder-cn/settings.json` | `anthropic` | Syncs both global & CN BYOK provider entries |
| **ZCode** | `~/.zcode/v2/config.json` | `anthropic` | Injects custom provider while preserving official account |
| **WorkBuddy** | `~/.workbuddy/models.json` | `both` | Appends custom nodes alongside existing custom models |
| **CodeBuddy** | `~/.codebuddy/models.json` | `both` | Appends custom nodes with automatic original backup |
| **Factory Droid** | `~/.factory/settings.json` | `both` | Appends `customModels` & auto-matches protocol per model |
| **Goose (CLI & Desktop)** | `custom_providers/gogoapi.json` | `openai` | Writes declarative custom provider JSON |
| **Cherry Studio** | `cherrystudio://providers/api-keys?...` | `both` | Native deep-link import without touching SQLite DB |

> Also works via universal copyable parameters with **Cursor, Roo Code, Chatbox, Continue, Zed, Dify**, and any OpenAI/Anthropic-compatible client.

---

## Download & Install (`v0.7` Base · Auto Hot-Updates to Latest `v0.8.x`)

Install the `v0.7.0` base binary once — on first launch GogoStudio automatically verifies and applies the latest **Ed25519-signed** `v0.8.x` delta hot-update patch (~720 KB) in seconds, with no reinstall needed.

| Platform | Package | Direct Download |
| :--- | :--- | :--- |
| **macOS (Apple Silicon — M1/M2/M3/M4)** | DMG (~107 MB) | [Download v0.7.0 arm64 DMG](https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/releases/GogoStudio-0.7.0-arm64.dmg) |
| **macOS (Intel)** | DMG (~111 MB) | [Download v0.7.0 x64 DMG](https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/releases/GogoStudio-0.7.0-x64.dmg) |
| **Windows (64-bit Portable)** | ZIP (~116 MB) | [Download v0.7.0 Win x64 ZIP](https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/releases/GogoStudio-0.7.0-win-x64.zip) |

Or visit the official download page: **[https://gogoapi.dev/download](https://gogoapi.dev/download)**

<details>
<summary><strong>First-Launch Tips (macOS Gatekeeper & Windows SmartScreen)</strong></summary>

Community builds are not yet commercially notarized.
- **macOS**: After dragging `GogoStudio.app` into `/Applications`, if macOS says the app cannot be verified or is damaged, run once in Terminal:
  ```bash
  xattr -cr /Applications/GogoStudio.app
  ```
  *(Or open **System Settings → Privacy & Security** and click **Open Anyway**.)*
- **Windows**: Unzip the archive and launch `GogoStudio.exe`. If Windows SmartScreen appears, click **More info → Run anyway**.

</details>

---

## Free BYOK vs. Optional GogoAPI Native Account

GogoStudio is completely usable without signing up. If you optionally sign in with a [GogoAPI](https://gogoapi.dev) account, you unlock unified cloud features on top of the free local workbench:

| Capability | Guest Mode / BYOK (Free) | GogoAPI Native Account (Optional) |
| :--- | :---: | :---: |
| Local AI Agent (Files, Diff Revert, `@file`, Terminal, BG Tasks, PDF/Office, Browser) | ✅ Full | ✅ Full |
| MCP Servers (Stdio & HTTP) + 1-Click Local MCP Import + 3-Tier Skills | ✅ Full | ✅ Full |
| 16-Tool 1-Click Config Sync, Read-Only Magpie/CC-Switch Import & Clean Backup Vault | ✅ Full | ✅ Full |
| Zero Silent Telemetry, Live Outbound Audit Log, Workspace Trust & Keychain Encryption | ✅ Full | ✅ Full |
| Local 26-Week Heatmap, Layered Subagent/Vision Routing & Token/TPS Thermal Receipt | ✅ Full | ✅ Full |
| Global 1-Click Scenario Profiles (**Budget / Flagship**) & Tray Switch | — | ✅ Included |
| Auto-Sync Latest Multi-Vendor Model Catalog + Live `tok/s` Telemetry | — | ✅ Included |
| Cross-Tool Cloud Billing, Cache Savings & 26-Week Full-Device Heatmap | — | ✅ Included |
| Node Canvas, HD Image & Video Studios (Previewable in Guest Mode) | 👀 Browse & Preview | ✅ Generate (New accounts get ¥1 trial credit) |

---

## Security & Privacy

- **Workspace Trust Guard**: Project `.mcp.json` servers, rules, and project skills never auto-run until you inspect full commands & red-flagged injection env vars and explicitly trust that directory + SHA-256 hash.
- **Ed25519 Signed Hot Updates**: Delta update bundles are verified against a hardcoded Ed25519 public key + SHA-256 + anti-downgrade check before extraction.
- **Encrypted Local Secrets**: BYOK keys, MCP `env`/`headers`, and tokens are encrypted via `Electron safeStorage` (macOS Keychain / Windows DPAPI) with `0600` file permissions and zero upload.

See [SECURITY.md](./SECURITY.md) for the complete security architecture.

---

## Feedback & Roadmap

This repository is the official distribution, changelog, and issue tracker for **GogoStudio**.
- Found a bug or config schema change in one of the 15 tools? [Open a Bug Report](https://github.com/gogoapi-dev/gogostudio/issues/new?template=bug_report.yml)
- Want us to add 1-click config support for another AI coding CLI / IDE? [Request a Tool Integration](https://github.com/gogoapi-dev/gogostudio/issues/new?template=tool_request.yml)
- Have an idea for the workbench? [Open a Feature Request](https://github.com/gogoapi-dev/gogostudio/issues/new?template=feature_request.yml)

---

<div align="center">
  Built with care by <a href="https://gogoapi.dev">GogoAPI</a> · <a href="./CHANGELOG.md">Changelog</a> · <a href="./SECURITY.md">Security</a>
</div>
