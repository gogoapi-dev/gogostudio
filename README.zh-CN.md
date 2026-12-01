<div align="center">

<img src="https://avatars.githubusercontent.com/u/361976930?s=200&v=4" width="84" height="84" alt="GogoStudio Logo" style="border-radius: 18px;" />

# GogoStudio

**免费原生桌面端 AI Agent 工作台（MCP · Skills · `@文件`）& 16 款 AI 编程工具一键配置管家**  
*支持免登录与自定义 OpenAI / Anthropic / Ollama 接口（BYOK），零强制绑号，零静默遥测。*

<p>
  <a href="./README.md">English</a> ·
  <strong>简体中文</strong> ·
  <a href="https://gogoapi.dev/download">官网下载</a> ·
  <a href="https://gogoapi.dev/docs">使用文档</a> ·
  <a href="https://github.com/gogoapi-dev/gogo-baton">gogo-baton 开源内核</a>
</p>

<p>
  <a href="https://github.com/gogoapi-dev/gogostudio/releases"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgogoapi.dev%2Freleases%2Flatest.json&query=%24.version&prefix=v&label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=BE3B28&style=flat-square" alt="最新版本" /></a>
  <img src="https://img.shields.io/badge/平台-macOS%20(arm64%20%7C%20x64)%20%7C%20Windows%20(x64)-18181B?style=flat-square" alt="平台" />
  <img src="https://img.shields.io/badge/BYOK-OpenAI%20%7C%20Anthropic%20%7C%20Ollama-10B981?style=flat-square" alt="BYOK" />
  <img src="https://img.shields.io/badge/MCP%20%2B%20Skills-一键导入本机-7C3AED?style=flat-square" alt="MCP + Skills" />
  <img src="https://img.shields.io/badge/一键接入-16%20款工具-2563EB?style=flat-square" alt="16 款工具" />
  <img src="https://img.shields.io/badge/隐私-零静默遥测-059669?style=flat-square" alt="零静默遥测" />
</p>

</div>

---

<div align="center">
  <a href="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/gogostudio-v0.8.0-flagship-promo.mp4" title="观看 55 秒 GogoStudio v0.8.0 旗舰有声宣传片">
    <img src="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/gogostudio-v0.8.0-flagship-poster.jpg" width="100%" alt="GogoStudio v0.8.0 55 秒有声旗舰宣传片 — 无限单对话 / 16 款 CLI / 163MB 轻量" />
  </a>
  <p>
    ▶️ <a href="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/gogostudio-v0.8.0-flagship-promo.mp4"><strong>点击播放 55 秒 GogoStudio v0.8.0 旗舰宣传片（1080p 有声解说）</strong></a> ·
    <a href="https://gogoapi.dev/download"><strong>官网内嵌播放与高速直链下载</strong></a>
  </p>
</div>

## 为什么做 GogoStudio？

如果你平时同时在用 **Claude Code、Codex、OpenCode、Cline、Qwen Code、Kimi Code、Qoder、Goose、Cherry Studio** 等 AI 编程工具，一定踩过这些坑：

- 每换一次 Key 或模型，都要去翻十几个隐藏目录手动改 `.json` / `.toml` / `.yaml`（甚至带注释的 JSONC 和要求 `0600` 权限的凭据文件）
- 手改配置时一不小心把原有的 **MCP、插件、快捷键或官方账号** 给覆盖没了，或者被工具往 `$HOME` 里塞满 `.bak` 伴生垃圾
- 换工具时要把 Magpie / CC-Switch 里的供应商和本机 MCP 重新配一遍
- 担心客户端在后台静默上报遥测、或打开陌生仓库里的 `.mcp.json` 被静默执行命令

**GogoStudio（v0.7 正式版起）把这些痛点一次收进了一个经过安全加固的原生桌面端（macOS & Windows）：**

1. **免登录 + 全功能 BYOK + 只读一键迁移（永久免费）**：打开软件可直接免登录进入，接入你自己的 **DeepSeek / OpenAI / Anthropic / OpenRouter / 硅基流动 / 本地 Ollama**（6 款一键预设 + 自动拉取 `/models`），并支持**纯只读一键导入本机 Magpie / CC-Switch 供应商配置**（绝不改动源文件）。
2. **16 款工具一键同步 + `$HOME` 零污染备份仓**：字段级合并（覆盖 **Claude Code、Codex、DeepSeek Harness、Pi Coding Agent** 等 16 款）绝不破坏原有 MCP / 快捷键与 JSONC 注释；所有备份统一隔离收纳在 `~/.gogostudio/backups/`，绝不弄脏 `$HOME` 目录、绝不后台复活已删配置，支持**单工具或一键全部还原**。
3. **完整 MCP 生态 + 一键导入本机已有 MCP**：同时支持 **Stdio** 与 **Streamable HTTP**（自动补齐 macOS 登录 Shell `PATH`、兼容 Windows `.cmd`、透传 `Mcp-Session-Id`）；支持一键扫描并去重导入你本机 **Claude Code / Cursor / Codex / Windsurf** 里已配好的 MCP 服务，免重复折腾。
4. **分层多模型 Agent、实时语音听写 & 通顶分屏浏览器（`@文件` · Skills · 后台任务）**：挂载目录即可行级 Diff 改代码并撤销；支持 **双活实时语音听写**（`~220ms` 延迟、停顿自动分句上屏）、将 **研究子代理** 独立路由给 DeepSeek/GLM 等便宜快模型、为纯文本主模型自动委派并缓存 **视觉辅助看图**、在客户端调用层绑定 **首字输出前自动主备 Fallback**（绝不开本地反代端口）与模型别名；内置三层隔离 Skills、后台任务管理、PDF/Office 原生解析与**通顶贴边内置分屏浏览器（支持 Electron CDP 网页暗黑模式自动适配）**。
5. **零静默遥测 + 本地外发请求透明日志**：默认彻底移除后台心跳与匿名设备追踪，设置页内置**纯内存 50 条外发请求透明日志**（自动剥离 Key/Query，随时抓包核验）；配合 **项目级信任守卫**（对 `NODE_OPTIONS`/`DYLD_*`/`LD_PRELOAD` 标红告警）、**Ed25519 数字签名**热更新、**Keychain / DPAPI** 系统加密（`0600`）、闲置 WebView 进程释放（空载约 `163 MB`）与逐跳 DNS **SSRF 防护**。
6. **本机 26 周热力图 & Token/TPS 热敏小票**：免登录纯 BYOK 同样提供完整本地统计（主模型 / 子代理 / 视觉调用独立分账），并支持一键生成 **2x 高清锯齿热敏实测小票 PNG**（印出实测 `tok/s`、首字延迟 `TTFT` 与缓存命中率）。
7. **无限单对话 · 隐形换棒（`v0.8.0`，原生内置开源内核 [`gogo-baton`](https://github.com/gogoapi-dev/gogo-baton)）**：彻底告别聊长了被迫新建窗口或敲 `/clear`——底层将 UI 连续消息流与发给大模型的上下文帧解耦，超长工具日志在写入时自动落盘截断、热缓存期绝不改旧前缀；仅在缓存过期回来（`>80K`）或达到 `160K` 甜点线时后台静默切新 Epoch（0 弹窗，前台仅留一条极淡可展开灰线），并支持在「一键接入 → Claude Code」卡片里顺手勾选安装 `gogo-baton` Hooks。
8. **6 大本机独占可执行王牌工作包 & 战果热敏小票（`v0.8.1`）**：告别通用提示词卡片，全面升级为带 Pre-flight 启动台、200ms 本机运行时探测（`Python / FFmpeg / Whisper / Git / Node`）与 3 个内置标准库 Python 辅助脚本（电子发票签章检测、零视觉 Token FFmpeg 关键帧提取、零 CDN 双语对照 HTML 编译器）的确定性闭环，覆盖网页自检修复闭环、真异构双模型左右互搏、双语 PDF 精译、音视频转图文笔记、全仓 Spec 开发与零上传本地批处理；每轮任务结束可在回滚旁一键打印带实测战果印章的 PNG 热敏小票。
9. **吸底实时任务进度条、子代理 90s 独立超时与显式续跑（`v0.8.2`）**：输入框上方新增单行吸底进度条（点击就地展开、切换会话自动重置），研究子代理拆分独立 90s 超时并实时透传步进状态（人工审批期间暂停计时，不再拖死主线程）；中断后保留用量与显式状态条并支持在最新一轮一键继续执行；交付物卡片自动剔除已删临时文件并按预览入口与配套源码主次分层，同时修正纯静态 HTML 页面的 Tab 推荐误判。

---

## 界面预览

<details open>
<summary><strong>本地 Agent 工作台（无限单对话、行级 Diff 撤销、@文件、PDF/Office 解析与内置分屏浏览器）</strong></summary>
<br />
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/agent-dark.png?v=0.8.0" />
  <source media="(prefers-color-scheme: light)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/agent-light.png?v=0.8.0" />
  <img src="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/agent-dark.png?v=0.8.0" alt="GogoStudio 本地 Agent 工作台" width="100%" />
</picture>
</details>

<details>
<summary><strong>16 款主流工具一键接入、Claude Code gogo-baton 护盾与无损回滚中心</strong></summary>
<br />
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/integrations-dark.png?v=0.8.0" />
  <source media="(prefers-color-scheme: light)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/integrations-light.png?v=0.8.0" />
  <img src="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/integrations-dark.png?v=0.8.0" alt="GogoStudio 16 款工具一键接入" width="100%" />
</picture>
</details>

<details>
<summary><strong>概览看板（26 周贡献热力图、三色模型统计与调用明细）</strong></summary>
<br />
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/overview-dark.png?v=0.8.0" />
  <source media="(prefers-color-scheme: light)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/overview-light.png?v=0.8.0" />
  <img src="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/overview-dark.png?v=0.8.0" alt="GogoStudio 概览看板" width="100%" />
</picture>
</details>

<details>
<summary><strong>16 个内置与自定义工作包（WorkPacks）</strong></summary>
<br />
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/packs-dark.png?v=0.8.0" />
  <source media="(prefers-color-scheme: light)" srcset="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/packs-light.png?v=0.8.0" />
  <img src="https://gogoapi-media-1319841569.cos.ap-hongkong.myqcloud.com/static/studio/packs-dark.png?v=0.8.0" alt="GogoStudio 工作包" width="100%" />
</picture>
</details>

---

## 支持一键接入与回滚的 16 款工具

| 工具 | 配置文件路径 | 协议要求 | 写入保护机制 |
| :--- | :--- | :---: | :--- |
| **Claude Code CLI** | `~/.claude/settings.json` | `anthropic` | 保留原配置，自动映射 Sonnet / Opus / Haiku 默认模型 |
| **Codex / ChatGPT CLI** | `~/.codex/config.toml`、`auth.json`、模型目录 | `openai-responses` | 保留原有 MCP、插件与 Skills，同步完整模型目录 JSON |
| **DeepSeek Harness** | `~/.dsh/profiles/desktop/cordis.patch.yml`、`.credentials.yaml` | `openai` | 保留原官方账号，凭据文件强制 `0600` 权限 |
| **Pi Coding Agent** | `~/.pi/agent/models.json` | `both` | 注入自定义供应商与模型列表（`0600` 权限），保留原有配置 |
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

## 下载安装（`v0.7` 底座 · 启动自动热更至最新 `v0.8.x`）

本安装包为 `v0.7.0` 原生底座，内置 **Ed25519 数字签名增量热更新引擎**（约 720 KB 补丁，香港高速对象存储分发），首次安装启动后几秒内即自动无感升级至最新 `v0.8.x` 补丁，日常小版本更新无需反复重新下载安装包。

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
| 16 款工具一键接入、只读导入 Magpie/CC-Switch 与 `$HOME` 隔离备份仓 | ✅ 完整可用 | ✅ 完整可用 |
| 零静默遥测、外发请求透明日志、项目信任守卫与 Keychain 系统加密 | ✅ 完整可用 | ✅ 完整可用 |
| 本机 26 周热力图、分层子代理/视觉路由、首字前 Fallback 与热敏小票 | ✅ 完整可用 | ✅ 完整可用 |
| 全局「省钱主力档 / 满血攻坚档」一键切档与系统菜单栏托盘切档 | — | ✅ 原生支持 |
| 自动同步最新全模型目录与真实流式 `tok/s` 测速 | — | ✅ 原生支持 |
| 跨 16 款工具全端云端账单、真实缓存省钱统计与 26 周全端热力图 | — | ✅ 原生支持 |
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
