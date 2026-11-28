<div align="center">

<img src="https://avatars.githubusercontent.com/u/361976930?s=200&v=4" width="84" height="84" alt="GogoStudio Logo" style="border-radius: 18px;" />

# GogoStudio

**免费原生桌面端 AI Agent 工作台（MCP · Skills · `@文件`）& 15 款 AI 编程工具一键配置管家**  
*支持免登录与自定义 OpenAI / Anthropic / Ollama 接口（BYOK），零强制绑号，开箱即用。*

<p>
  <a href="./README.md">English</a> ·
  <strong>简体中文</strong> ·
  <a href="https://gogoapi.dev/download">官网下载</a> ·
  <a href="https://gogoapi.dev/docs">使用文档</a>
</p>

<p>
  <a href="https://github.com/gogoapi-dev/gogostudio/releases"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgogoapi.dev%2Freleases%2Flatest.json&query=%24.version&prefix=v&label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=BE3B28&style=flat-square" alt="最新版本" /></a>
  <img src="https://img.shields.io/badge/平台-macOS%20(arm64%20%7C%20x64)%20%7C%20Windows%20(x64)-18181B?style=flat-square" alt="平台" />
  <img src="https://img.shields.io/badge/BYOK-OpenAI%20%7C%20Anthropic%20%7C%20Ollama-10B981?style=flat-square" alt="BYOK" />
  <img src="https://img.shields.io/badge/MCP%20%2B%20Skills-一键导入本机-7C3AED?style=flat-square" alt="MCP + Skills" />
  <img src="https://img.shields.io/badge/一键接入-15%20款工具-2563EB?style=flat-square" alt="15 款工具" />
</p>

</div>

---

https://github.com/user-attachments/assets/49893e12-61de-4f0a-9b13-b79aa6a7cf61

## 为什么做 GogoStudio？

如果你平时同时在用 **Claude Code、Codex、OpenCode、Cline、Qwen Code、Kimi Code、Qoder、Goose、Cherry Studio** 等 AI 编程工具，一定踩过这些坑：

- 每换一次 Key 或模型，都要去翻十几个隐藏目录手动改 `.json` / `.toml` / `.yaml`（甚至带注释的 JSONC 和要求 `0600` 权限的凭据文件）
- 手改配置时一不小心把原有的 **MCP、插件、快捷键或官方账号** 给覆盖没了
- 每个桌面 AI 客户端都要把同一套 MCP 重新填一遍
- 担心打开陌生仓库里的 `.mcp.json` 被静默执行命令或外传本地密钥

**GogoStudio（v0.7 正式版起）把这些痛点一次收进了一个经过安全加固的原生桌面端（macOS & Windows）：**

1. **免登录 + 全功能 BYOK（永久免费）**：打开软件可直接免登录进入，接入你自己的 **DeepSeek / OpenAI / Anthropic / OpenRouter / 硅基流动 / 本地 Ollama**（6 款一键预设 + 自动拉取 `/models`），所有本地功能完整开放、零阉割。
2. **15 款工具一键同步 + 无损回滚**：字段级合并绝不破坏原有 MCP / 快捷键与 JSONC 注释；首次写入永久留存 `.bak.orig` 原始快照；按协议防呆拦截误写；随时支持**单工具恢复**或**一键全部还原为接入前原状**。
3. **完整 MCP 生态 + 一键导入本机已有 MCP**：同时支持 **Stdio** 与 **Streamable HTTP**（自动补齐 macOS 登录 Shell `PATH`、兼容 Windows `.cmd`、透传 `Mcp-Session-Id`）；支持一键扫描并去重导入你本机 **Claude Code / Cursor / Codex / Windsurf** 里已配好的 MCP 服务，免重复折腾。
4. **真·原生本地 AI Agent 工作台（`@文件` · Skills · 联网搜索 · 后台任务）**：挂载任意本地目录即可红绿行级 Diff 改代码并一键撤销；输入 `@` 模糊检索并插入项目文件；内置**三层隔离 Skills 技能体系**（内置 / 全局 / 项目）、**只读调研子代理**、**后台长驻任务管理**（起 dev server 看实时日志/按进程组清理）、**原生解析 PDF / Word / Excel / PPT**、多引擎联网搜索与内置分屏沙箱浏览器。
5. **GA 级安全防线**：**项目级信任守卫**（打开陌生仓库绝不自动启动 `.mcp.json`，弹窗完整展示命令并对 `NODE_OPTIONS`/`DYLD_*`/`LD_PRELOAD` 等高危注入环境变量标红告警）；真实分层的**三级审批策略**；**Ed25519 数字签名**热更新校验；**macOS Keychain / Windows DPAPI** 系统级加密（`0600` 权限）与逐跳 DNS 解析 **SSRF 防护**。
6. **本机 Token 统计与 26 周贡献热力图**：即使完全免登录使用 BYOK，概览页也完整提供本机 `新入 / 缓读 / 输出` Token 构成、按模型三色堆叠分布、26 周活跃网格与本机对话明细。

---

## 界面预览

<details open>
<summary><strong>本地 Agent 工作台（行级 Diff 撤销、@文件、PDF/Office 原生解析、内置分屏浏览器）</strong></summary>
<br />
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/agent-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/agent-light.png" />
  <img src="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/agent-dark.png" alt="GogoStudio 本地 Agent 工作台" width="100%" />
</picture>
</details>

<details>
<summary><strong>15 款主流工具一键接入与无损回滚中心</strong></summary>
<br />
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/integrations-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/integrations-light.png" />
  <img src="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/integrations-dark.png" alt="GogoStudio 15 款工具一键接入" width="100%" />
</picture>
</details>

<details>
<summary><strong>概览看板（26 周贡献热力图、三色模型统计与调用明细）</strong></summary>
<br />
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/overview-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/overview-light.png" />
  <img src="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/overview-dark.png" alt="GogoStudio 概览看板" width="100%" />
</picture>
</details>

<details>
<summary><strong>10+ 内置与自定义工作包（WorkPacks）</strong></summary>
<br />
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/packs-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/packs-light.png" />
  <img src="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/packs-dark.png" alt="GogoStudio 工作包" width="100%" />
</picture>
</details>

---

## 支持一键接入与回滚的 15 款工具

| 工具 | 配置文件路径 | 协议要求 | 写入保护机制 |
| :--- | :--- | :---: | :--- |
| **Claude Code CLI** | `~/.claude/settings.json` | `anthropic` | 保留原配置，自动映射 Sonnet / Opus / Haiku 默认模型 |
| **Codex / ChatGPT CLI** | `~/.codex/config.toml`、`auth.json`、模型目录 | `openai-responses` | 保留原有 MCP、插件与 Skills，同步完整模型目录 JSON |
| **DeepSeek Harness** | `~/.dsh/profiles/desktop/cordis.patch.yml`、`.credentials.yaml` | `openai` | 保留原官方账号，凭据文件强制 `0600` 权限 |
| **OpenCode** | `~/.config/opencode/opencode.json` | `openai` | 增量合并供应商并开启 `setCacheKey: true` |
| **Cline (CLI & VS Code)** | `~/.cline/data/settings/providers.json`、`models.json` | `openai` | 写入 `openai-compatible` 与完整模型列表 |
| **Qwen Code CLI** | `~/.qwen/settings.json` | `openai` | 保留原有 `modelProviders`，打开 `qwen` 直接可用 |
| **OpenClaw** | `~/.openclaw/openclaw.json` | `openai` | 严格遵循 Schema 合并，支持热重载 |
| **Kimi Code** | `~/.kimi-code/config.toml` | `openai` | 安全追加标记块，不破坏原官方登录段 |
| **Qoder（国际版 + 国内版）** | `~/.qoder/settings.json`、`~/.qoder-cn/settings.json` | `anthropic` | 双版本同时适配自定义供应商列表 |
| **ZCode** | `~/.zcode/v2/config.json` | `anthropic` | 保留官方账号，追加自定义模型组 |
| **WorkBuddy** | `~/.workbuddy/models.json` | `both` | 兼容保留原有自定义节点 |
| **CodeBuddy** | `~/.codebuddy/models.json` | `both` | 追加自定义节点并自动备份 |
| **Factory Droid** | `~/.factory/settings.json` | `both` | 按模型与协议自动匹配 `anthropic` / `openai` / `generic` |
| **Goose (CLI & 桌面端)** | `custom_providers/gogoapi.json` | `openai` | 生成声明式自定义供应商文件 |
| **Cherry Studio** | `cherrystudio://providers/api-keys?...` | `both` | 原生协议链接一键唤起导入，不改动本地 SQLite |

> 同时提供一键复制通用参数，适配 **Cursor、Roo Code、Chatbox、Continue、Zed、Dify** 等任意支持自定义接口的客户端。

---

## 下载安装（`v0.7` 底座 · 启动自动热更至最新 `v0.7.x`）

本安装包为 `v0.7.0` 原生底座，内置 **Ed25519 数字签名增量热更新引擎**（约 700 KB 补丁，香港高速对象存储分发）——首次安装启动后几秒内即自动无感升级至最新 `v0.7.x` 补丁，日常小版本更新无需反复重新下载安装包。

| 系统平台 | 安装包类型 | 高速直链下载 |
| :--- | :--- | :--- |
| **macOS（Apple Silicon — M1/M2/M3/M4）** | DMG（~107 MB） | [下载 v0.7.0 arm64 DMG](https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/releases/GogoStudio-0.7.0-arm64.dmg) |
| **macOS（Intel 芯片）** | DMG（~111 MB） | [下载 v0.7.0 x64 DMG](https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/releases/GogoStudio-0.7.0-x64.dmg) |
| **Windows（64 位绿色版）** | ZIP（~116 MB） | [下载 v0.7.0 Win x64 ZIP](https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/releases/GogoStudio-0.7.0-win-x64.zip) |

也可前往官网下载页查看详细说明：**[https://gogoapi.dev/download](https://gogoapi.dev/download)**

<details>
<summary><strong>首次打开系统安全提示说明（macOS / Windows）</strong></summary>

社区发行版暂未购买商业代码签名：
- **macOS**：拖入「应用程序」后，如提示“无法验证开发者”或“已损坏”，打开终端执行这一行即可正常启动：
  ```bash
  xattr -cr /Applications/GogoStudio.app
  ```
  *（或在「系统设置 → 隐私与安全性」底部点击「仍要打开」。）*
- **Windows**：解压 ZIP 后双击 `GogoStudio.exe`；若弹出蓝色 SmartScreen 提示，点「更多信息 → 仍要运行」即可。

</details>

---

## 免费 BYOK 与可选 GogoAPI 原生账号对比

GogoStudio 本身完全免登录免费使用；如果你需要一站式多模型网关，也可以按需登录 [GogoAPI](https://gogoapi.dev) 账号解锁云端协同能力：

| 能力 | 免登录 / BYOK 模式（免费） | GogoAPI 原生账号（按需可选） |
| :--- | :---: | :---: |
| 本地 Agent（Diff 撤销、`@文件`、终端审批、后台任务、PDF/Office、沙箱浏览器） | ✅ 完整可用 | ✅ 完整可用 |
| MCP 服务（Stdio/HTTP）+ 一键导入本机已有 MCP + 三层隔离 Skills | ✅ 完整可用 | ✅ 完整可用 |
| 15 款工具一键接入、协议兼容保护与无损回滚中心 | ✅ 完整可用 | ✅ 完整可用 |
| 项目级信任守卫、三级审批与 Keychain / DPAPI 系统级加密 | ✅ 完整可用 | ✅ 完整可用 |
| 本机 26 周贡献热力图、三色模型构成与本机明细 | ✅ 完整可用 | ✅ 完整可用 |
| 全局「省钱主力档 / 满血攻坚档」一键切档与系统菜单栏托盘切档 | — | ✅ 原生支持 |
| 自动同步最新全模型目录与真实流式 `tok/s` 测速 | — | ✅ 原生支持 |
| 跨 15 款工具全端云端账单、真实缓存省钱统计与 26 周全端热力图 | — | ✅ 原生支持 |
| 无限画布 / 灵感生图 / 影视视频（免登录可自由浏览预览） | 👀 免登录逛界面 | ✅ 点击即生成（新号赠 ¥1 体验金） |

---

## 隐私与安全承诺

- **项目级信任守卫**：打开陌生目录绝不自动执行 `.mcp.json` 或注入项目规则，首次提示完整命令并对高危注入环境变量标红告警，文件变更自动重审。
- **Ed25519 数字签名热更新**：热更新包解压前强制通过硬编码公钥验签 + SHA-256 + 防降级校验。
- **系统级密钥加密**：第三方 BYOK 密钥与 MCP `env`/`headers` 经 `Electron safeStorage`（macOS Keychain / Windows DPAPI）加密存储（`0600` 权限），请求直连你填的端点，零上传。

完整安全架构说明见 [SECURITY.md](./SECURITY.md)。

---

## 反馈与共建

本仓库为 **GogoStudio** 的官方发布、更新日志与问题追踪仓库：
- 遇到某款工具配置格式变动或 Bug？[提交 Bug 反馈](https://github.com/gogoapi-dev/gogostudio/issues/new?template=bug_report.yml)
- 希望新增哪款 AI 编程工具的一键接入适配？[申请适配新工具](https://github.com/gogoapi-dev/gogostudio/issues/new?template=tool_request.yml)
- 有更好的产品交互建议？[提交功能建议](https://github.com/gogoapi-dev/gogostudio/issues/new?template=feature_request.yml)

---

<div align="center">
  Built with care by <a href="https://gogoapi.dev">GogoAPI</a> · <a href="./CHANGELOG.md">更新日志</a> · <a href="./SECURITY.md">安全说明</a>
</div>
