<div align="center">

<img src="https://avatars.githubusercontent.com/u/361976930?s=200&v=4" width="84" height="84" alt="GogoStudio Logo" style="border-radius: 18px;" />

# GogoStudio

**Free native desktop AI Agent workbench & 1-click config manager for 15 AI coding tools.**  
*Guest Mode & BYOK (OpenAI / Anthropic) supported out of the box — zero forced sign-in.*

<p>
  <strong>English</strong> ·
  <a href="./README.zh-CN.md">简体中文</a> ·
  <a href="https://gogoapi.dev/download">Official Download</a> ·
  <a href="https://gogoapi.dev/docs">Docs</a>
</p>

<p>
  <a href="https://github.com/gogoapi-dev/gogostudio/releases"><img src="https://img.shields.io/badge/version-v0.6.3-BE3B28?style=flat-square" alt="Version v0.6.3" /></a>
  <img src="https://img.shields.io/badge/platform-macOS%20(arm64%20%7C%20x64)%20%7C%20Windows%20(x64)-18181B?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/BYOK-OpenAI%20%7C%20Anthropic%20%7C%20Ollama-10B981?style=flat-square" alt="BYOK" />
  <img src="https://img.shields.io/badge/1--Click%20Tools-15%20Clients-2563EB?style=flat-square" alt="15 Tools" />
</p>

</div>

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/integrations-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/integrations-light.png" />
    <img src="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/integrations-dark.png" alt="GogoStudio 15-Tool 1-Click Integrations" width="100%" />
  </picture>
</p>

## Why GogoStudio?

If you use multiple AI coding tools — **Claude Code, Codex, OpenCode, Cline, Qwen Code, Kimi Code, Qoder, Goose, Cherry Studio** — you already know the pain:

- Hunting down 15 different hidden config paths (`.json`, `.toml`, `.yaml`, `JSONC` with comments, `600`-mode credentials files)
- Breaking existing MCP servers, plugins, or keybindings when hand-editing dotfiles
- Forgetting what your original config looked like when you want to roll back
- Switching between OpenAI-compatible (`/v1`) and Anthropic (`/v1/messages`, no trailing `/v1`) endpoints across tools

**GogoStudio solves this in one lightweight native desktop app (macOS & Windows):**

1. **Guest Mode & Full BYOK (Free Forever)** — Launch without an account, plug in your own **OpenAI / Anthropic / DeepSeek / OpenRouter / SiliconFlow / Ollama** endpoints (1-click presets + auto `/models` fetch), and manage all 15 tools + run the local Agent workbench completely free.
2. **Surgical Config Merging + Lossless Rollback** — Only touches provider/model fields, preserves your MCP servers, shortcuts, and JSONC comments, snapshots the true pre-GogoStudio original file (`.bak.orig`) once before writing, and supports **1-click per-tool or full rollback**.
3. **Protocol Compatibility Guard** — Automatically checks whether your active BYOK provider matches each tool's required protocol (`anthropic`, `openai`, `openai-responses`, or `both`) before writing, so you never silently corrupt a config.
4. **Built-in Local AI Agent Workbench** — Mount any local folder for file reading/editing with line-level red/green Diff & persistent revert, controlled shell execution with dangerous-command approval, **native PDF / Word / Excel / PPT parsing**, built-in webpage reader, and an embedded split-pane managed browser.
5. **Local Token Analytics & 26-Week Heatmap** — Even in Guest/BYOK mode, get full local token breakdown (`input / cache read / output`), 3-color per-model stacked charts, turn logs, and a GitHub-style 26-week activity grid.
6. **OS-Level Secret Encryption** — Third-party BYOK API keys are encrypted locally via **macOS Keychain / Windows DPAPI** (`Electron safeStorage`) with `0600` file permissions and never leave your machine.

---

## Screenshots

<details open>
<summary><strong>Local Agent Workbench (Diff Revert, Native PDF/Office Parsing, Managed Browser & WorkPacks)</strong></summary>
<br />
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/agent-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/agent-light.png" />
  <img src="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/agent-dark.png" alt="GogoStudio Local Agent Workbench" width="100%" />
</picture>
</details>

<details>
<summary><strong>Overview Dashboard (26-Week Heatmap, Stacked Model Breakdown & Usage Logs)</strong></summary>
<br />
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/overview-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/overview-light.png" />
  <img src="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/overview-dark.png" alt="GogoStudio Overview Dashboard" width="100%" />
</picture>
</details>

<details>
<summary><strong>10+ Built-in WorkPacks & Custom Role Templates</strong></summary>
<br />
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/packs-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/packs-light.png" />
  <img src="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/packs-dark.png" alt="GogoStudio WorkPacks" width="100%" />
</picture>
</details>

---

## 15 Supported AI Coding & Office Tools (1-Click Sync + Rollback)

| Tool | Config Target | Protocol | Key Behavior |
| :--- | :--- | :---: | :--- |
| **Claude Code CLI** | `~/.claude/settings.json` | `anthropic` | Preserves existing settings; maps Sonnet / Opus / Haiku defaults |
| **Codex / ChatGPT CLI** | `~/.codex/config.toml`, `auth.json`, model catalog | `openai-responses` | Preserves MCP/plugins/skills; syncs full model catalog JSON |
| **DeepSeek Harness** | `~/.dsh/profiles/desktop/cordis.patch.yml`, `.credentials.yaml` | `openai` | Preserves official account; writes `0600` credentials safely |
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

## Download & Install (`v0.6.3`)

GogoStudio ships with a **built-in delta hot-update engine** (~640 KB patches). Install the base binary once and it automatically updates in-app to the latest `v0.6.3+` in seconds.

| Platform | Package | Direct Download |
| :--- | :--- | :--- |
| **macOS (Apple Silicon — M1/M2/M3/M4)** | DMG (~107 MB) | [Download arm64 DMG](https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/releases/GogoStudio-0.4.2-arm64.dmg) |
| **macOS (Intel)** | DMG (~111 MB) | [Download x64 DMG](https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/releases/GogoStudio-0.4.2-x64.dmg) |
| **Windows (64-bit Portable)** | ZIP (~120 MB) | [Download Win x64 ZIP](https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/releases/GogoStudio-0.4.2-win-x64.zip) |

Or visit the official download page: **[https://gogoapi.dev/download](https://gogoapi.dev/download)**

<details>
<summary><strong>First-Launch Tips (macOS Gatekeeper & Windows SmartScreen)</strong></summary>

Public beta builds are not yet commercially notarized.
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
| Local AI Agent (Files, Diff Revert, Terminal, PDF/Office, Browser) | ✅ Full | ✅ Full |
| 10+ Built-in & Custom WorkPacks | ✅ Full | ✅ Full |
| 15-Tool 1-Click Config Sync, Protocol Guard & Lossless Rollback | ✅ Full | ✅ Full |
| Local 26-Week Heatmap, Model Breakdown & Turn Logs | ✅ Full | ✅ Full |
| OS Keychain / DPAPI Encrypted Local Key Storage | ✅ Full | ✅ Full |
| Global 1-Click Scenario Profiles (**Budget / Flagship**) & Tray Switch | — | ✅ Included |
| Auto-Sync Latest Multi-Vendor Model Catalog + Live `tok/s` Telemetry | — | ✅ Included |
| Cross-Tool Cloud Billing, Cache Savings & 26-Week Full-Device Heatmap | — | ✅ Included |
| Node Canvas, HD Image & Video Studios (Previewable in Guest Mode) | 👀 Browse & Preview | ✅ Generate (New accounts get ¥1 trial credit) |

---

## Security & Privacy

- **Zero Telemetry on Your Keys or Code**: Your BYOK API keys, workspace files, and chat histories stay strictly on your local disk.
- **Encrypted Key Storage**: API keys are encrypted at rest via `Electron safeStorage` (macOS Keychain / Windows DPAPI) with `0600` file permissions.
- **Reversible Dotfile Edits**: Every first write creates a permanent `.bak.orig` snapshot (or `.gogo-created` marker for new files) so you can always restore to the exact untouched state.

See [SECURITY.md](./SECURITY.md) for full details.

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
