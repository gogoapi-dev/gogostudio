# Security & Privacy Policy

## Local-First Privacy Guarantees

1. **Zero Upload of Third-Party Keys or Source Code**
   - In Guest Mode / BYOK mode, your API keys, workspace files, terminal outputs, and conversation histories are stored strictly on your local machine.
   - Requests sent using a custom BYOK provider go **directly** from your desktop app to the Base URL you configured — never proxied through GogoAPI servers.

2. **OS-Level Secret Encryption at Rest**
   - Sensitive credentials (`customProviders[].apiKey` and auth tokens) in `gogostudio-state.json` are encrypted using Electron's native `safeStorage` API (**macOS Keychain** / **Windows DPAPI**) whenever available on the host OS.
   - Local state files and credential files (such as `~/.dsh/.credentials.yaml`) are written with strict owner-only (`0600`) file permissions on POSIX systems.

3. **Safe, Reversible Config File Writes**
   - Before modifying any external AI tool config file for the first time, GogoStudio preserves an immutable `.bak.orig` snapshot of your original file.
   - If a config file did not previously exist, GogoStudio writes a `.gogo-created` marker so clicking **Restore** cleanly removes it.
   - Existing unrelated settings (MCP servers, plugins, skills, shortcuts, official accounts) are preserved during merge.

4. **Controlled Local Agent Execution**
   - File edits generate line-level diffs with persistent 1-click revert.
   - Destructive file operations and non-trivial shell commands require explicit user approval (`dangerous-only`, `always`, or `auto-workspace` policies configurable in Settings).

## Reporting a Vulnerability

If you discover a security issue in GogoStudio (local privilege escalation, credential handling, update verification, or config injection):

- Please **do not** open a public issue with exploit details.
- Report it privately via GitHub Security Advisories on this repository, or email **security@gogoapi.dev** with reproduction steps.
- We will acknowledge receipt within 48 hours and coordinate a verified hot-update fix.
