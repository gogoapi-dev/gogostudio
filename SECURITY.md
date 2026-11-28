# Security & Privacy Policy

GogoStudio v0.7.0 GA was hardened through two full read-only security audits prior to public release.

## Core Security Guarantees

1. **Zero Silent Telemetry & Verifiable Outbound Request Log (v0.7.4+)**
   - GogoStudio performs **zero background heartbeats, zero anonymous device tracking, and zero silent analytics uploads** — in both Guest/BYOK mode and signed-in mode.
   - In Guest Mode / BYOK mode, your API keys, MCP credentials, workspace files, terminal outputs, and conversation histories stay strictly on your local machine; requests go **directly** from your desktop app to the Base URL you configured — never proxied through GogoAPI servers or local proxy ports.
   - Settings includes a **live in-memory Outbound Request Audit Log** (last 50 requests, zero disk persistence, strictly stripping query strings, API keys, tokens, headers, and bodies) so you can verify every outbound endpoint at any time against tools like Proxyman or Charles.

2. **OS-Level Secret Encryption at Rest (`0600`)**
   - Sensitive credentials (`customProviders[].apiKey`, `mcpServers[].env`, `mcpServers[].headers`, and auth tokens) in `gogostudio-state.json` are encrypted using Electron's native `safeStorage` API (**macOS Keychain** / **Windows DPAPI**).
   - Both `gogostudio-state.json` and `gogostudio-sessions.json` (plus `~/.dsh/.credentials.yaml` and `~/.pi/agent/models.json`) are written with strict owner-only (`0600`) POSIX permissions.
   - If OS keyring decryption ever fails after a signature change, original ciphertexts are preserved rather than overwritten, and the UI surfaces an honest status notice.

3. **Workspace Trust Guard (Anti-RCE & Prompt Injection Isolation)**
   - Mounting an untrusted repository **never** auto-spawns `.mcp.json` / `.gogomcp.json` commands or injects project rules / project skills.
   - Trust is bound to `workspacePath + SHA-256` of project config files; any modification invalidates trust and re-prompts with full command previews and red alerts for dangerous runtime injection env vars (`NODE_OPTIONS`, `DYLD_*`, `LD_PRELOAD`, `PYTHONSTARTUP`, `BASH_ENV`, `PATH`, etc.).
   - Workspace skills cannot override built-in or user global skills.

4. **Ed25519-Signed Delta Hot Updates & Origin Locking**
   - In-app delta hot-update bundles are verified against a **hardcoded Ed25519 public key**, SHA-256 hash, HTTPS origin, path-traversal checks, and anti-downgrade protection before extraction.
   - `webOrigin` / `apiOrigin` cannot be tampered with by renderer IPC; embedded webviews enforce strict same-origin token isolation (`https://gogoapi.dev`) and route external links to the system browser.

5. **3-Tier Approval, SSRF & Anti-Exfiltration Controls**
   - Distinct `always`, `dangerous-only`, and `auto-workspace` approval modes protect shell commands, external MCP tool calls (opt-in per-server `trustedAutoApprove`), and cross-session global memory writes.
   - `fetch_webpage` manually follows redirects (max 5 hops) with DNS resolution IP checks blocking loopback, private RFC1918, link-local, CGNAT, and IPv6 `[::1]` / `::ffff:127.0.0.1` addresses plus a 2 MB streaming cap.
   - Sandboxed Agent browser restricts `file://` strictly to `.html/.htm/.svg` preview files inside the mounted workspace and blocks remote pages from escalating to `file://`.
   - Subagents share the exact same risk classification, approval prompts, and URL exfiltration detection (query / `#hash` / long subdomain) as the main Agent.

6. **Isolated Dotfile Backup Vault & Read-Only Migration (`~/.gogostudio/backups/`)**
   - External tool config backups and created-file markers are stored exclusively inside `~/.gogostudio/backups/<toolId>/` (zero `.bak` clutter inside `~/.claude`, `~/.codex`, or `$HOME`), and GogoStudio never silently resurrects deleted user configs on startup.
   - Importing providers from **Magpie / CC-Switch** or MCP servers from **Claude Code / Cursor / Codex / Windsurf** is strictly read-only and never modifies source files.

## Reporting a Vulnerability

If you discover a security issue in GogoStudio:
- Please **do not** open a public issue with exploit details.
- Report it privately via GitHub Security Advisories on this repository, or email **security@gogoapi.dev** with reproduction steps.
- We will acknowledge receipt within 48 hours and ship an Ed25519-signed hot-update fix.
