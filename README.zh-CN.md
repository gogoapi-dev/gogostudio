<div align="center">

<img src="https://avatars.githubusercontent.com/u/361976930?s=200&v=4" width="84" height="84" alt="GogoStudio Logo" style="border-radius: 18px;" />

# GogoStudio

**免费原生桌面端 AI Agent 工作台 & 15 款 AI 编程工具一键配置管家**  
*支持免登录与自定义 OpenAI / Anthropic 接口（BYOK），零强制绑号，开箱即用。*

<p>
  <a href="./README.md">English</a> ·
  <strong>简体中文</strong> ·
  <a href="https://gogoapi.dev/download">官网下载</a> ·
  <a href="https://gogoapi.dev/docs">使用文档</a>
</p>

<p>
  <a href="https://github.com/gogoapi-dev/gogostudio/releases"><img src="https://img.shields.io/badge/版本-v0.6.3-BE3B28?style=flat-square" alt="v0.6.3" /></a>
  <img src="https://img.shields.io/badge/平台-macOS%20(arm64%20%7C%20x64)%20%7C%20Windows%20(x64)-18181B?style=flat-square" alt="平台" />
  <img src="https://img.shields.io/badge/BYOK-OpenAI%20%7C%20Anthropic%20%7C%20Ollama-10B981?style=flat-square" alt="BYOK" />
  <img src="https://img.shields.io/badge/一键接入-15%20款工具-2563EB?style=flat-square" alt="15 款工具" />
</p>

</div>

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/integrations-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/integrations-light.png" />
    <img src="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/integrations-dark.png" alt="GogoStudio 15 款工具一键接入" width="100%" />
  </picture>
</p>

## 为什么做 GogoStudio？

如果你平时同时在用 **Claude Code、Codex、OpenCode、Cline、Qwen Code、Kimi Code、Qoder、Goose、Cherry Studio** 等 AI 编程工具，一定踩过这些坑：

- 每换一次 Key 或模型，都要去翻十几个隐藏目录手动改 `.json` / `.toml` / `.yaml`（甚至带注释的 JSONC 和要求 `0600` 权限的凭据文件）
- 手改配置时一不小心把原有的 **MCP、插件、快捷键或官方账号** 给覆盖没了
- 想回退到以前的配置，却忘了当初备份在哪里
- OpenAI 协议要带 `/v1`，Anthropic 协议不能带 `/v1`，动不动填错报 404

**GogoStudio 把这些脏活累活收进了一个轻量的原生桌面端（macOS & Windows）：**

1. **免登录 + 全功能 BYOK（永久免费）**：打开软件可直接免登录进入，接入你自己的 **DeepSeek / OpenAI / Anthropic / OpenRouter / 硅基流动 / 本地 Ollama**（内置常用预设 + 一键拉取 `/models`），免费使用全部 15 款工具配置管理与本地 Agent 工作台。
2. **字段级合并 + 无损一键回滚**：写入前只改接口与模型字段，绝不破坏原有 MCP / 插件 / 快捷键与 JSONC 注释；首次写入自动永久保留原始备份（`.bak.orig`），随时支持**单工具恢复**或**一键全部还原为接入前原状**。
3. **协议兼容性保护**：15 款工具均标注所需协议（`anthropic` / `openai` / `openai-responses` / `both`），选中自定义供应商时自动识别不匹配工具并拦截误写，批量配置自动跳过不兼容项。
4. **内置本地 AI Agent 工作台**：挂载任意本地目录即可读写代码（红绿行级 Diff 预览与持久化撤销）、高危审批终端执行、**原生解析 PDF / Word / Excel / PPT 文档**、只读抓取网页正文，以及内置分屏托管浏览器（支持随时接管与截图诊断）。
5. **本机 Token 统计与 26 周贡献热力图**：即使完全免登录使用 BYOK，概览页也完整提供本机 `新入 / 缓读 / 输出` Token 构成、按模型三色堆叠分布、26 周活跃网格与本机对话明细。
6. **系统级密钥加密存储**：所有第三方 API Key 均通过 **macOS Keychain / Windows DPAPI**（`Electron safeStorage`）加密落盘（`0600` 权限），绝不上传你的私钥或本地代码。

---

## 界面预览

<details open>
<summary><strong>本地 Agent 工作台（行级 Diff 撤销、PDF/Office 原生解析、内置分屏浏览器）</strong></summary>
<br />
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/agent-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/agent-light.png" />
  <img src="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/agent-dark.png" alt="GogoStudio 本地 Agent 工作台" width="100%" />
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

## 下载安装（最新 `v0.6.3`）

安装包内置 **增量热更新引擎**（约 640 KB 补丁，香港高速对象存储分发），首次安装后启动即自动秒级热更至最新 `v0.6.3+`，后续无需反复重装。

| 系统平台 | 安装包类型 | 高速直链下载 |
| :--- | :--- | :--- |
| **macOS（Apple Silicon — M1/M2/M3/M4）** | DMG（~107 MB） | [下载 arm64 DMG](https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/releases/GogoStudio-0.4.2-arm64.dmg) |
| **macOS（Intel 芯片）** | DMG（~111 MB） | [下载 x64 DMG](https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/releases/GogoStudio-0.4.2-x64.dmg) |
| **Windows（64 位绿色版）** | ZIP（~120 MB） | [下载 Win x64 ZIP](https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/releases/GogoStudio-0.4.2-win-x64.zip) |

也可前往官网下载页查看详细说明：**[https://gogoapi.dev/download](https://gogoapi.dev/download)**

<details>
<summary><strong>首次打开系统安全提示说明（macOS / Windows）</strong></summary>

公测版暂未购买商业代码签名：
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
| 本地 Agent（文件 Diff 撤销、终端审批、PDF/Office 解析、托管浏览器） | ✅ 完整可用 | ✅ 完整可用 |
| 10+ 内置与自定义工作包（WorkPacks） | ✅ 完整可用 | ✅ 完整可用 |
| 15 款工具一键接入、协议兼容保护与无损回滚中心 | ✅ 完整可用 | ✅ 完整可用 |
| 本机 26 周贡献热力图、三色模型构成与本机明细 | ✅ 完整可用 | ✅ 完整可用 |
| Keychain / DPAPI 系统级本地加密存储 | ✅ 完整可用 | ✅ 完整可用 |
| 全局「省钱主力档 / 满血攻坚档」一键切档与系统菜单栏托盘切档 | — | ✅ 原生支持 |
| 自动同步最新全模型目录与真实流式 `tok/s` 测速 | — | ✅ 原生支持 |
| 跨 15 款工具全端云端账单、真实缓存省钱统计与 26 周全端热力图 | — | ✅ 原生支持 |
| 无限画布 / 灵感生图 / 影视视频（免登录可自由浏览预览） | 👀 免登录逛界面 | ✅ 点击即生成（新号赠 ¥1 体验金） |

---

## 隐私与安全承诺

- **本地数据零上传**：你的第三方 BYOK 密钥、挂载代码仓库和历史对话仅留在你本机磁盘。
- **系统级加密存盘**：敏感 API Key 经 `Electron safeStorage`（macOS Keychain / Windows DPAPI）加密存储，状态文件权限为 `0600`。
- **绝对可回滚**：所有配置文件首次修改前自动创建 `.bak.orig` 原始快照，新建文件打 `.gogo-created` 标记，随时无损还原。

完整安全说明见 [SECURITY.md](./SECURITY.md)。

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
