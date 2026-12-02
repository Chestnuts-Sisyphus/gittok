# AI CLI 工具社区动态日报 2026-12-02

> 生成时间: 2026-12-02 15:51 UTC | 覆盖工具: 9 个

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenAI Codex](https://github.com/openai/codex)
- [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- [GitHub Copilot CLI](https://github.com/github/copilot-cli)
- [Kimi Code CLI](https://github.com/MoonshotAI/kimi-cli)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Pi](https://github.com/badlogic/pi-mono)
- [Qwen Code](https://github.com/QwenLM/qwen-code)
- [DeepSeek TUI](https://github.com/Hmbown/DeepSeek-TUI)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## 横向对比



---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

**Claude Code Skills 社区热点报告（截至 2026‑12‑02）**  

---

## 1. 热门 Skills 排行（按讨论热度/评论数挑选）

| 排名 | PR 编号 & 链接 | 功能简述 | 社区讨论热点 | 当前状态 |
|------|----------------|----------|--------------|----------|
| 1 | **[#1742](https://github.com/anthropics/skills/pull/1742)** – `mcp-builder` 支持 `mcp>=2` 的 `streamable_http_client` 与自定义 HTTP Header | 让 Claude Code 在新版 MCP（>= 2.0.0）下仍能使用流式 HTTP 客户端，并可通过 `create_mcp_http_client` 注入自定义 Header。 | ① 与 MCP 版本兼容性破裂导致大量 Skill 调用失败；② 需要统一的 Header 注入方式以避免安全隐患。 | **Open** |
| 2 | **[#1298](https://github.com/anthropics/skills/pull/1298)** – `skill-creator` 触发评估隔离 & Windows 兼容性 | 将触发评估（trigger eval）从主进程中隔离，解决 Windows 下 `select()` 失效和运行时崩溃的问题。 | ① 多平台稳定性是使用 `skill‑creator` 的硬需求；② 评估误报导致的优化失效引发大量用户投诉。 | **Open** |
| 3 | **[#1245](https://github.com/anthropics/skills/pull/1245)** – `notion-spec-to-implementation` & `quantitative-resume-auditor` | 将 Notion 中的产品/技术规格自动拆解为可执行的 Claude Code 任务；简历量化审计帮助招聘流程实现数据驱动。 | ① 自动化需求（从需求到实现）的强烈呼声；② 对简历评审的公平性与可量化指标的期待。 | **Open** |
| 4 | **[#1771](https://github.com/anthropics/skills/pull/1771)** – `proofcore-contract-auditor`（Web3 合约审计） | 静态分析 Solidity / Rust 合约，生成零存储 Merkle 证明并锚定至 TON 区块链。 | ① 区块链安全审计在社区中逐步升温；② 对审计结果可追溯、可链上验证的需求。 | **Open** |
| 5 | **[#1703](https://github.com/anthropics/skills/pull/1703)** – `md2video-audio` | 将 Markdown 文档一键转为带人声配音的 MP4 视频（Marp + TTS），零成本生成演示视频。 | ① 内容创作与培训材料的“文档→视频”自动化；② 对生成视频质量（字幕同步、音色）进行细化的反馈。 | **Open** |
| 6 | **[#1980](https://github.com/anthropics/skills/pull/1980)** – `webapp-testing` 去除 `shell=True` | 替换 `with_server.py` 中的 `subprocess.Popen(..., shell=True)`，消除命令注入风险（CWE‑78）。 | ① 安全审计驱动的代码硬化；② 社区对运行时安全的敏感度提升。 | **Open** |
| 7 | **[#1792](https://github.com/anthropics/skills/pull/1792)** – `docx` LibreOffice 超时检测 | 在 `accept_changes.py` 中加入 LibreOffice 超时错误捕获并校验输出是否真的去除了修订标记。 | ① 文档处理可靠性（尤其在大文件、低算力环境下）成为痛点；② 需要更细粒度的错误报告。 | **Open** |
| 8 | **[#525](https://github.com/anthropics/skills/pull/525)** – `pyxel` 复古游戏开发套件 | 提供完整的 Pyxel 开发、调试、帧检查与状态验证工作流，帮助用户在 Claude Code 中创建 8‑bit 游戏。 | ① “创意‑编程”类 Skill 受关注，尤其是对教学/入门用户；② 期待更丰富的可视化调试工具。 | **Open** |

> **说明**：以上 PR 均标记为 **Open**（尚未合并），但因评论/关注度高、涉及核心需求或安全/平台兼容性问题，被视为社区热点。

---

## 2. 社区需求趋势（从 Issues 抽取）

| 需求方向 | 代表 Issue（链接） | 需求概述 |
|----------|--------------------|----------|
| **安全/信任边界** | **[#492](https://github.com/anthropics/skills/issues/492)** – “Community skills distributed under `anthropic/` namespace enable trust boundary abuse” | 防止社区贡献的 Skill 冒充官方 Skill，需实现命名空间验证、签名或可视化来源标记。 |
| **组织级共享与协作** | **[#228](https://github.com/anthropics/skills/issues/228)** – “Enable org‑wide skill sharing in Claude.ai” | 期待在组织内部直接共享 Skill（类似内部插件库），而不是手动下载/上传。 |
| **评估/触发可靠性** | **[#556](https://github.com/anthropics/skills/issues/556)** – “run_eval.py: claude -p never triggers skills/commands” <br> **[#1352](https://github.com/anthropics/skills/issues/1352)** – “run_eval.py parallel workers cross‑match skill UUIDs, producing false‑negative trigger rates” | 评估框架在多线程/并发情况下出现 0% 触发率，导致自动化评测失效。 |
| **记忆/上下文压缩** | **[#1329](https://github.com/anthropics/skills/issues/1329)** – “compact‑memory (symbolic notation for compact agent state)” | 长时任务需要更紧凑的记忆表示，以降低上下文消耗。 |
| **质量保障流水线** | **[#1385](https://github.com/anthropics/skills/issues/1385)** – “Reasoning Quality Gate Pipeline” | 提议在任务执行前后加入校准、对抗审查和交付验证三个质量门。 |
| **用户体验/账户管理** | **[#1143](https://github.com/anthropics/skills/issues/1143)** – “Ability to change account email address” | 与竞争平台相比，Claude 仍缺少更改主账户邮箱的自助功能。 |
| **文档/Skill 重复与可视化** | **[#189](https://github.com/anthropics/skills/issues/189)** – “document‑skills and example‑skills plugins install identical content” | 需要清晰的插件/Skill 分类以及去重机制，避免重复加载占用上下文。 |
| **资源消耗控制** | **[#1487](https://github.com/anthropics/skills/issues/1487)** – “`claude‑api` skill eagerly injects ~156k tokens, exhausting the context window” | 对大体量 Token 注入进行限制或分块处理，防止一次性耗尽上下文。 |

> **总体趋势**：安全可信、组织协作、评估可靠性、记忆压缩、质量控制与资源管理是社区最迫切的四大需求。

---

## 3. 高潜力待合并 Skills（评论活跃、需求匹配度高）

| PR 编号 & 链接 | 关键价值 | 近期落地可能性 |
|----------------|----------|----------------|
| **[#1742](https://github.com/anthropics/skills/pull/1742)** – MCP 2.x 兼容 & Header 注入 | 直接解决大量用户因 MCP 升级导致的 Skill 失效；安全性提升（自定义 Header） | ★★（已在 2026‑10‑08 更新，测试通过） |
| **[#1298](https://github.com/anthropics/skills/pull/1298)** – `skill‑creator` 触发评估隔离 & Windows 支持 | 跨平台稳定性是 `skill‑creator` 的基石，社区已有大量 bug 报告。 | ★★（最近 2026‑09‑16 更新，修复关键错误） |
| **[#1245](https://github.com/anthropics/skills/pull/1245)** – Notion Spec → Implementation & Resume Auditor | 自动化需求到实现的闭环，是企业用户最期待的“需求落地”功能。 | ★（功能完整，仍在审阅文档） |
| **[#1771](https://github.com/anthropics/skills/pull/1771)** – Proofcore 合约审计 | 区块链安全是快速增长的细分市场，已有 ProofCore 官方合作方参与。 | ★（技术实现已完成，等待安全审计） |
| **[#1703](https://github.com/anthropics/skills/pull/1703)** – md2video‑audio | 内容创作者对“一键生成视频”需求强烈，已在内部 Demo 中获得正面反馈。 | ★（UI/输出质量仍在微调） |
| **[#525](https://github.com/anthropics/skills/pull/525)** – Pyxel Retro‑Game Skill | 教育/创意编程社区活跃，PR 已在 2026‑11‑01 被社区多次点赞。 | ★（文档与示例仍需完善） |
| **[#514](https://github.com/anthropics/skills/pull/514)** – Document‑Typography 质量控制 | 文档排版错误是日常使用的痛点，已有人提交改进建议。 | ★（已通过初步测试） |
| **[#1980](https://github.com/anthropics/skills/pull/1980)** – Webapp‑Testing `shell=False` | 安全硬化类 PR 通常优先合并，已有安全团队审阅。 | ★★（已在 2026‑11‑01 更新） |

> **合并优先级** 建议：先处理 **[#1742]**、**[#1298]**、**[#1980]**（安全/兼容性），随后是需求落地类 **[#1245]**、**[#1703]**，最后是行业垂直（**[#1771]**）与创意（**[#525]**）方向。

---

## 4. Skills 生态洞察（一句话）

> **当前社区最集中的诉求是：提升 Skills 的安全可靠性、跨平台兼容性以及在组织内部的协作/自动化流畅度，同时期待通过新型工作流（文档‑代码‑视频）和记忆压缩技术提升生产力。**

--- 

*本报告基于截至 2026‑12‑02 的 GitHub PR / Issue 数据，旨在帮助 Anthropic 内部产品、社区运营及贡献者快速聚焦最迫切的改进方向。*

---

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报

**日期：** 2026-12-02  
**来源：** GitHub [openai/codex](https://github.com/openai/codex)

---

## 1. 今日速览

**Rust 0.173.0 版本发布**，重点优化了终端渲染与 Markdown 数学公式显示能力。然而，社区反馈主要集中在跨平台（Windows/macOS/iOS）的稳定性问题，特别是远程控制功能的列表为空、权限沙箱配置错误以及 MCP 服务器内存泄漏。此外，关于 12 月配额合并导致的高昂使用成本引发了大量用户的强烈抗议。

---

## 2. 版本发布

### **rust-v0.173.0** (最新稳定版)
本次发布引入了更精细的终端布局控制与数学公式渲染改进。
*   **新功能：**
    *   自定义状态行支持左对齐、居中、右对齐及全宽分布。
    *   **Terminal Markdown 渲染增强**：支持 Mermaid 流程图的多行标签、数学公式下划线，以及 `\widetilde` 符号的单字符渲染。
*   **链接：** [Release 0.173.0](https://github.com/openai/codex/releases/tag/rust-v0.173.0)

---

## 3. 社区热点 Issues

以下 Issues 获得了社区最高关注度（评论数 > 10）：

**1. [iOS Remote 列表回归 Bug] (#36040)**
*   **评论：** 135
*   **重要性：** 高危 Bug。iOS 客户端在连接 macOS 远程主机时，无法正确显示项目列表，严重影响远程协作体验。
*   **链接：** [Issue #36040](https://github.com/openai/codex/issues/36040)

**2. [MCP 服务器内存泄漏] (#30408)**
*   **评论：** 75
*   **重要性：** 性能隐患。MCP 服务器进程在会话关闭后未清理，导致 RSS 内存占用超过 9GB，长期运行会消耗大量系统资源。
*   **链接：** [Issue #30408](https://github.com/openai/codex/issues/30408)

**3. [12月配额合并引发抗议] (#58530)**
*   **评论：** 74 | **点赞：** 110
*   **重要性：** 付费用户强烈抗议。社区普遍认为将 ChatGPT 和 Codex/Work 的使用量合并计算 Token 会导致 Pro 用户的实际成本急剧上升，破坏了付费价值。
*   **链接：** [Issue #58530](https://github.com/openai/codex/issues/58530)

**4. [Windows 快速重启连接失败] (#62722)**
*   **评论：** 31
*   **重要性：** 用户体验痛点。Windows 用户在重启 Codex 应用时，无法通过 Host ID 找到本地连接，导致无法快速恢复工作。
*   **链接：** [Issue #62722](https://github.com/openai/codex/issues/62722)

**5. [文件路径面包屑闪烁] (#62669)**
*   **评论：** 28
*   **重要性：** UI 细节 Bug。在特定窗口宽度下，文件路径导航栏会持续闪烁，造成视觉干扰。
*   **链接：** [Issue #62669](https://github.com/openai/codex/issues/62669)

**6. [iOS 冷启动项目列表为空] (#60799)**
*   **评论：** 17
*   **重要性：** 逻辑错误。应用重启后，远程任务列表无法正确初始化，尽管通过推送通知打开的会话是正常的。
*   **链接：** [Issue #60799](https://github.com/openai/codex/issues/60799)

**7. [AirPods 语音输入失效] (#62725)**
*   **评论：** 12
*   **重要性：** 硬件交互问题。桌面应用更新后，macOS 用户的 AirPods Pro 语音输入功能失效。
*   **链接：** [Issue #62725](https://github.com/openai/codex/issues/62725)

**8. [Windows Work 权限配置失效] (#61995)**
*   **评论：** 3 | **点赞：** 4
*   **重要性：** 安全配置异常。用户明明选择了 "Full access"，但新会话却收到了受限的 "workspace-write" 权限，阻碍本地插件运行。
*   **链接：** [Issue #61995](https://github.com/openai/codex/issues/61995)

**9. [配额重置后异常消耗] (#65278)**
*   **评论：** 1 | **点赞：** 0
*   **重要性：** 计费争议。用户报告在重置配额后，短短几分钟内使用率从 0% 飙升至 99%，疑似计费逻辑存在严重缺陷。
*   **链接：** [Issue #65278](https://github.com/openai/codex/issues/65278)

**10. [数据丢失风险] (#37419)**
*   **评论：** 3
*   **重要性：** 数据安全。Windows 平台下，运行中的应用可能删除 CODEX_HOME 目录，导致 400+ 个会话线程丢失且无日志记录。
*   **链接：** [Issue #37419](https://github.com/openai/codex/issues/37419)

---

## 4. 重要 PR 进展

过去 24 小时内，大量 PR 被合并，主要集中在权限管理、TUI 交互优化和 OAuth 配置上。

1.  **[PR #65236] 默认 OpenAI 会话使用自动审批**
    *   **内容：** 针对 `guardian_approval` 启用的会话，当未指定审批人时，自动应用 `auto_review` 策略，简化配置流程。
    *   **链接：** [PR #65236](https://github.com/openai/codex/pull/65236)

2.  **[PR #65238] TUI 颜色实时刷新**
    *   **内容：** 修复终端主题切换后，编辑器返回时 TUI 界面仍显示旧颜色的问题，增强跨终端兼容性。
    *   **链接：** [PR #65238](https://github.com/openai/codex/pull/65238)

3.  **[PR #65212] OAuth SSH 隧道 WebSocket 回退**
    *   **内容：** 为 `codex tcp-tunnel` 添加 WebSocket fallback，解决网络环境屏蔽 HTTP/2 CONNECT 导致的 SSH 连接失败问题。
    *   **链接：** [PR #65212](https://github.com/openai/codex/pull/65212)

4.  **[PR #65241] Git 属性策略预取**
    *   **内容：** 在线程启动时后台预取 Git 权限策略，避免首次请求时长达 5 秒的阻塞。
    *   **链接：** [PR #65241](https://github.com/openai/codex/pull/65241)

5.  **[PR #65234] 解耦本地 Provider 设置**
    *   **内容：** 允许 TUI 和 CLI 直接传递 Provider 配置，支持通过自定义 URL 连接 Ollama 或 LM Studio 等本地服务。
    *   **链接：** [PR #65234](https://github.com/openai/codex/pull/65234)

6.  **[PR #65200] 配置服务器 OAuth 需要 Client ID**
    *   **内容：** 修复 OAuth 发现机制在没有配置 Client ID 时可能选择错误客户端的安全隐患。
    *   **链接：** [PR #65200](https://github.com/openai/codex/pull/65200)

7.  **[PR #65211] 显示 Staged 变更**
    *   **内容：** 修复 `/diff` 命令未显示暂存区变更的问题，确保用户能看到即将提交的代码修改。
    *   **链接：** [PR #65211](https://github.com/openai/codex/pull/65211)

8.  **[PR #65218] 支持环境上下文中的模型 ID**
    *   **内容：** 在环境恢复时，使用模型视角的 ID（如 `env731`）来标记环境，确保上下文一致性。
    *   **链接：** [PR #65218](https://github.com/openai/codex/pull/65218)

9.  **[PR #65216] TUI 对话宽度限制**
    *   **内容：** 新增 `config.toml` 配置项 `tui.max_conversation_width`，防止在大屏终端上对话内容过宽导致阅读困难。
    *   **链接：** [PR #65216](https://github.com/openai/codex/pull/65216)

10. **[PR #65186] 云端语音信令与保护**
    *   **内容：** 添加账户绑定的 WebSocket 通道，并保护实时诊断数据（如 SDP、音频负载），防止敏感信息泄露。
    *   **链接：** [PR #65186](https://github.com/openai/codex/pull/65186)

---

## 5. 功能需求趋势

从当前 Issue 数据分析，开发者社区的关注点主要集中在以下几个方向：

*   **跨平台远程协作体验优化：** 这是一个高频痛点。无论是 iOS 的项目列表为空 (#60799, #36040)，还是 macOS Remote 的侧边栏缺失 (#49209)，亦或是 Windows 的快速重启失败 (#62722)，都表明**远程连接的可靠性**和**数据同步**是当前最迫切的需求。
*   **权限与沙箱管理：** 随着用户对本地插件和沙箱执行权限的需求增加，**权限配置的直观性**和**安全性**（如 #61995, #64039）成为了焦点。开发者希望在不牺牲安全的前提下，更灵活地控制 AI 的执行环境。
*   **配额与成本控制：** "12月配额合并" (#58530, #62938) 引发了广泛的付费用户不满。社区强烈呼吁**保留独立的 Codex/Work 限额**或提供更透明的计费方式，防止 Plus 用户因模型切换而导致成本失控。
*   **性能与资源管理：** MCP 服务器的内存泄漏 (#30408) 和桌面应用的高 CPU 占用 (#60113) 是影响长期使用体验的关键因素。

---

## 6. 开发者关注点

*   **TUI/CLI 交互细节：** 许多 Bug 涉及终端颜色 (#65238)、输入法兼容性 (#35599) 和剪贴板功能 (#65174)，这表明 CLI 用户对**交互体验的精致度**有较高要求。
*   **沙箱执行失败：** 在 Flutter 等开发环境的沙箱命令执行失败 (#15038) 以及 SSH 连接被拒绝 (#64039)，说明**沙箱与外部网络/系统的集成**仍需加强。
*   **模型可用性与兼容性：** 出现了关于特定模型（如 gpt-6.2-sol）在 CLI 中不可用 (#65271) 以及并发线程因 429 错误卡死 (#63861) 的问题，反映了**模型后端服务的稳定性**和**并发处理能力**是开发者非常关心的基础设施问题。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报

**日期**: 2026-12-02  
**数据来源**: [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)  
**分析师**: AI 开发工具技术分析师

---

## 1. 今日速览

Gemini CLI 在 12 月 2 日迎来了 v0.73.0-nightly 的预览更新，重点修复了 Agent 恢复逻辑、Session 关闭机制以及 Google Cloud 项目 ID 的回退支持等核心问题。同时，社区在 Agent 行为优化、工具调用超时控制以及 AST 感知代码库探索等方面提出了大量建设性反馈，显示项目正处于从“可用”向“智能”演进的关键阶段。

---

## 2. 版本发布

### v0.73.0-nightly.20261202.ge98c23e8a (今日发布)
*   **核心修复**: 统一支持 `GOOGLE_CLOUD_PROJECT_ID` 环境变量的回退机制，提升多环境部署的兼容性。
*   **ACP 改进**: 实现了 `session/close` 能力声明，优化 Agent 会话管理。
*   **Nightly 版本**: 针对最新开发动态的快速迭代版本。

### v0.73.0-preview.2 (昨日发布)
*   **CLI 修复**: 修复了 Windows 环境下特定命令的展开问题。
*   **工具链**: 修复了 `read_file` 对二进制文件（音频/视频）在剥离思考过程后的处理逻辑。

---

## 3. 社区热点 Issues (Top 10)

| ID | 标题 | 重要性/类型 | 关键词 | 状态 |
| :--- | :--- | :--- | :--- | :--- |
| **#22323** | Subagent 恢复逻辑 Bug (MAX_TURNS 报告为成功) | 🔴 P1 Bug | Subagent, Goal Success, MAX_TURNS | Open |
| **#19873** | 利用 Bash 原生能力进行安全沙箱执行 | 🟢 Enhancement | Zero-Dependency, OS Sandboxing, Bash | Open |
| **#21409** | Generalist Agent 持久挂起问题 | 🔴 P1 Bug | Generalist, Hang, Timeout | Open |
| **#22745** | AST 感知文件读取与搜索的影响评估 | 🟢 Feature | AST aware, Codebase mapping | Open |
| **#21968** | Agent 自主使用 Skills 和 Subagents 不够 | 🟡 P2 Bug | Skills, Subagents, Autonomy | Open |
| **#22232** | 浏览器代理的 Session 失效自动恢复 | 🟢 Feature | Browser Agent, Lock Recovery | Open |
| **#22267** | Browser Agent 忽略 `settings.json` 配置 | 🟡 P2 Bug | Config, Settings.json, Overrides | Open |
| **#23571** | Agent 频繁在随机位置生成临时脚本 | 🟡 P2 Bug | Shell execution, Cleanup | Open |
| **#21983** | Browser Agent 在 Wayland 环境下失败 | 🟡 P2 Bug | Wayland, Browser | Open |
| **#24246** | 工具超过 128 个时遇到 400 错误 | 🟡 P2 Bug | Tools, API Limit | Open |

**分析**:
*   **Agent 稳定性是首要关注点**：#22323 和 #21409 均涉及 Agent 在特定场景下崩溃或挂起，属于 P1 级别的阻塞性 Bug。
*   **架构演进方向明确**：#19873 和 #22745 提出了利用 AST (抽象语法树) 工具进行更精确的代码探索，这是提升 Agent 智能度和效率的重要技术路线。
*   **配置与体验优化**：#22267 和 #23571 反映了当前 Agent 在复杂配置和工具执行过程中的鲁棒性不足，直接影响用户体验。

---

## 4. 重要 PR 进展 (Top 10)

| ID | 标题 | 类型 | 描述 |
| :--- | :--- | :--- | :--- |
| **#30591** | 修复二进制文件 ACK 转换丢失问题 | 🔧 Fix | 修复 `read_file` 返回二进制数据时，在剥离思考过程后丢失 ACK 的问题，避免上下文损坏。 |
| **#30590** | 添加工具调用超时配置 | ✨ Feature | 引入 `tools.callTimeout` 配置项，防止工具调用无限期挂起，提升系统鲁棒性。 |
| **#30587** | 修复超大单行日志读取截断 | 🔧 Fix | 修复 `read_background_output` 在处理超过 64KB 日志时的截断和乱码问题。 |
| **#30585** | 修复登出时未清除 API Key | 🔧 Fix | 修复 `/auth signout` 命令未完全清理本地缓存的 Gemini API Key 的问题。 |
| **#30584** | 在 ACP 中传递账号配额信息 | 📊 Feature | 在 ACP (Agent Communication Protocol) 响应中包含用户的 Code Assist 账号配额，提升客户端感知。 |
| **#30579** | 防止损坏的 Policy 文件导致权限丢失 | 🔧 Fix | 防止 `sandbox.toml` 解析错误时意外启用默认配置，导致读写权限和覆盖限制失效。 |
| **#30550** | 保留嵌入式文本资源的 URI 和 MIME 类型 | 🔧 Fix | 修复 MCP 资源转换中丢失资源来源信息的 Bug。 |
| **#30552** | 在 YOLO 模式下尊重安全检查 | 🔧 Fix | 修复在 YOLO (快速批准) 模式下，某些安全检查被绕过的问题。 |
| **#30578** | 版本号更新至 v0.74.0-nightly | 📝 Changelog | 自动化版本更新，准备发布下个夜间版本。 |
| **#30523** | 修复 Hook 触发器正则匹配问题 | 🔧 Fix | 修复 Claude SessionStart Hook 在迁移后无法正常触发的问题。 |

---

## 5. 功能需求趋势

从 Issue 和 PR 的分析来看，社区关注点主要集中在以下三个方向：

1.  **Agent 智能度与自主性提升 (Agent Autonomy)**
    *   **趋势**: 社区不再满足于 Agent 仅执行指令，而是希望它能更主动地调用 Skills 和 Subagents (#21968)。
    *   **技术方向**: 探索 AST (抽象语法树) 感知的工具，以减少 Token 消耗并提高代码分析的精度 (#22745, #19873)。

2.  **安全性与鲁棒性增强 (Safety & Stability)**
    *   **趋势**: 随着工具调用能力的增强，如何防止 Agent 生成恶意脚本 (#23571) 或执行破坏性操作 (#22672) 成为焦点。
    *   **技术方向**: 引入更精细的沙箱控制、工具调用超时机制 (#30590) 以及 Session 失效后的自动恢复机制 (#22232)。

3.  **开发者体验优化 (DX)**
    *   **趋势**: 开发者希望更好地控制 Agent 的行为，例如通过配置文件灵活管理 Agent (#22267) 以及支持本地 Agent 后台运行 (#22741)。
    *   **技术方向**: 改进错误提示信息 (#30591)、优化 Token 使用效率 (#19561) 以及增强日志的可读性 (#30587)。

---

## 6. 开发者关注点

*   **Agent 挂起与恢复**: 这是目前最严重的痛点。无论是 Generalist Agent 的无限等待 (#21409)，还是 Subagent 恢复时的逻辑错误 (#22323)，都直接导致用户无法正常工作。
*   **配置管理**: Agent 对 `settings.json` 的支持不完善，以及工具调用配置的缺失，增加了使用门槛。
*   **上下文管理**: 大量 Issue 提到了 Token 消耗问题 (#19561) 和上下文 "rot" (#18836)，开发者急需更高效的上下文管理和文件读取策略。
*   **Linux/Wayland 支持**: 虽然目前主要在 X11 上测试，但 Wayland 环境下的浏览器 Agent 失败 (#21983) 限制了 Linux 用户的体验。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期**: 2026-12-02  
**分析师**: AI 开发工具技术分析师

---

## 1. 今日速览
GitHub Copilot CLI 今日发布 **v1.0.119** 版本，重点优化了会话恢复能力、MCP 服务器稳定性及 Windows 环境下的工具兼容性。社区关注度集中在会话管理、MPC 服务器集成及模型配置的稳定性上，同时新增了对程序恢复协议的支持。

---

## 2. 版本发布：v1.0.119
今日发布了多个 v1.0.119 补丁版本，主要改进包括：
- **新增**: 支持在设置中启用“更改会话目录”工具，允许代理在会话中切换工具目录而不重新加载项目配置；支持终端程序恢复协议（OSC 7577）自动恢复本地会话。
- **修复**: 解决了 pnpm 12 安装、uv 工具命令在沙箱中的兼容性问题；修复了 `/clear` 命令导致未发送提示丢失的问题；改进了 Ctrl+C 中断时的状态显示。
- **改进**: 改进了辅助权限的确认流程，对于仅由 Copilot 文件工具修改的本地 Git 提交可跳过确认。

---

## 3. 社区热点 Issues

| ID | 标题 | 作者 | 状态 | 关键词 | 摘要 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| #4946 | HTTP 400 `content[].thinking` after background shell completion | eliam | Open | sessions, models | 后台 Shell 完成后通知引发 HTTP 400 错误，影响新回合。 |
| #5440 | Agent Plugins 1.0: `.instructions.md` files ignored | jdeboscker | Open | context-memory, plugins | v1.0.0 格式的插件规则文件被静默忽略。 |
| #4203 | Remote MCP OAuth expired token forces re-auth | ulugbekna | Open | authentication, mcp | 访问令牌过期时未尝试刷新，强制重新交互式登录。 |
| #5611 | Microsoft Entra sign-in ignores keyboard input (Mac) | rmarable | Open | authentication | 登录窗口无法输入或粘贴内容，严重影响 macOS 用户体验。 |
| #4950 | BYOK custom providers: forced greedy sampling | bmazzarol-bunnings | Open | context-memory, models | 自定义提供商被强制使用 `temperature=0`，导致推理模型退化。 |
| #4680 | CLI sends wrong model ID to custom endpoint | arisng | Open | models | CLI 发送错误模型 ID（如 gpt-5.4-nano），导致会话中断。 |
| #4773 | Repeated MCP discovery reports "Found 0 tools" | m-nash | Open | mcp, tools | 已加载命名空间的 MCP 工具被误报为“找到 0 个工具”。 |
| #5627 | HTTP MCP initialization fails after macOS VPN reconnect | MrAshRhodes | Closed | networking, mcp | VPN 分流 DNS 重连后，bundled copilot-runtime 无法恢复。 |
| #5577 | v1.0.115 remote CLI session switch causes memory leak | haroldrandom | Open | sessions | 切换远程会话导致内存持续增长，最终导致本地机器不可用。 |
| #4920 | Local stdio MCP server dropped during session swap | RoboMario | Open | sessions, mcp | 会话启动时本地 stdio MCP 服务器被静默丢弃。 |

---

## 4. 重要 PR 进展

| ID | 标题 | 作者 | 状态 | 摘要 |
| :--- | :--- | :--- | :--- | :--- |
| #5634 | Revise LICENSE.md to add French translation | nkasuku | Open | 更新许可证，增加法语翻译及魁北克法律合规细节。 |

---

## 5. 功能需求趋势

基于 Issue 数据分析，当前社区关注点主要集中在以下三个方向：

1. **会话管理与持久化**
   - **热点**: 远程会话切换、会话恢复、会话目录迁移。
   - **趋势**: 开发者希望在不同终端或机器间无缝切换会话，并保留上下文和工具状态。

2. **MCP 服务器集成与稳定性**
   - **热点**: HTTP MCP 认证、OAuth 令牌刷新、MCP 工具发现。
   - **趋势**: 社区对 MCP 的企业级集成（如 AWS WAF、Google Workspace）需求强烈，关注点在于认证失败和连接断开后的自动恢复机制。

3. **模型与配置管理**
   - **热点**: BYOK 提供商的采样参数、模型 ID 传递、交互模式下的 MCP 兼容性。
   - **趋势**: 开发者在使用自定义模型时，更关注 CLI 如何正确传递配置，以及如何在交互/非交互模式下保持 MCP 工具的可用性。

---

## 6. 开发者关注点

- **认证体验**: macOS 下的交互式登录窗口存在严重的输入阻塞问题，影响开发效率。
- **权限管理**: 企业环境下的权限审批流程复杂，部分操作被静默拒绝或导致代理挂起。
- **终端兼容性**: 新增的 Kitty 图形协议支持在 Ghostty 和 Rex 终端中渲染失败，影响可视化体验。
- **配置灵活性**: `/clear` 命令重置会话导致当前模型和 MCP 配置丢失，缺乏按会话保存的机制。

---

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报
**日期**: 2026-12-02  
**分析师**: AI 开发工具技术分析师

---

## 1. 今日速览
过去 24 小时内，OpenCode 社区活跃度较高，主要集中在 **Windows 平台兼容性修复**（包括 Code Mode 的构建崩溃、CLI 参数解析问题）、**账单支付问题**（意大利用户及全球订阅续费失败）以及 **新导航实验** 的推进。尽管没有新的正式版本发布，但多个关键 Bug 已在 PR 中被修复，社区正在积极解决 v2 版本中的遗留问题。

---

## 2. 版本发布
**无新版本发布**。

---

## 3. 社区热点 Issues
以下挑选了 10 个在过去 24 小时内更新且关注度高的 Issues：

*   **#45278 [OPEN] Payment Declined After 3 Months Despite No Issue With Card or Bank** (50 👍)
    *   **重要性**: 高频账单问题，影响订阅续费。
    *   **摘要**: 用户报告现有支付方式突然被拒，尽管卡片和银行均无异常。这可能与 Stripe 或平台端的风控策略更新有关。
*   **#52958 [CLOSED] [Billing] OpenCode Go subscription: all payment methods declined from Italy (EU)** (37 👍)
    *   **重要性**: 区域性支付基础设施故障。
    *   **摘要**: 意大利用户在订阅时所有支付方式均被拒，涉及物理卡、Apple Pay 及虚拟卡。该 Issue 已关闭，可能已通过平台端修复。
*   **#67586 [CLOSED] [Windows][Critical Data Loss] Recursive Deletion Resulted in the Loss of 200+ GB of Personal and Project Data** (12 👍)
    *   **重要性**: 严重数据丢失事故。
    *   **摘要**: 用户在 Windows 端执行删除操作时意外丢失了 200GB+ 数据。此问题已解决，强调了 CLI 工具的安全性和确认机制。
*   **#67591 [OPEN] open code service status command not recoginized** (12 👍)
    *   **重要性**: CLI 基础功能可用性问题。
    *   **摘要**: 用户在 PowerShell 中无法识别 `service status` 命令，且重启应用后问题依旧。
*   **#67693 [OPEN] billing: "Free usage limit reached" for MiMo-V2.6-Flash Free in one session while another session with the same model works** (5 👍)
    *   **重要性**: 免费额度计算逻辑 Bug。
    *   **摘要**: 同一账号、同一模型在不同会话中表现不一致，部分会话提示免费额度耗尽，影响用户体验。
*   **#65106 [OPEN] cli: --param is still ignored for METHOD /path on v2.1.4** (4 👍)
    *   **重要性**: 功能回归 Bug。
    *   **摘要**: 一个已修复的 PR 被关闭未合并，导致 CLI 参数传递功能在最新版本中失效。
*   **#67720 [CLOSED] cli: --server from a Windows client sends local cwd, Linux server rejects every request** (4 👍)
    *   **重要性**: 跨平台 CLI 路径处理问题。
    *   **摘要**: Windows 客户端通过 `--server` 连接 Linux 服务器时，因发送相对路径导致所有请求被拒（HTTP 500）。
*   **#65378 [OPEN] desktop: no way to remove/delete a project from the GUI project panel** (4 👍)
    *   **重要性**: GUI 用户体验缺陷。
    *   **摘要**: 用户无法通过桌面应用 GUI 删除不再使用的项目，只能手动修改配置文件，这是长期存在的痛点。
*   **#67798 [CLOSED] [BUG]: Code Mode minified builds break Effect-returning host functions** (2 👍)
    *   **重要性**: 构建系统与运行时兼容性。
    *   **摘要**: 压缩构建导致特定函数运行时崩溃，已被快速修复。
*   **#67792 [OPEN] Card payment problem (a kind of solution)** (2 👍)
    *   **重要性**: 支付问题排查与变通方案。
    *   **摘要**: 用户提供了通过移除所有支付方式并在控制台重新订阅来绕过平台拒付问题的临时解决方案。

---

## 4. 重要 PR 进展
以下挑选了 10 个在过去 24 小时内更新且重要的 Pull Requests：

*   **#67725 [CLOSED] fix(codemode): detect host work by shape so minified builds don't break Bun, fetch and agent()** (修复 Code Mode 崩溃)
    *   **摘要**: 修复了 v2.0.0-dev-1384 版本在压缩构建时，`Bun.write`、`fetch` 等原生 API 调用报错的问题。通过检测函数形状而非类名来识别 Host Work，确保了生产环境稳定性。
*   **#67799 [OPEN] fix(codemode): detect psychoscript HostWork without relying on class name** (Code Mode 稳定性增强)
    *   **摘要**: 修复了上一次 PR 中可能遗漏的边缘情况，进一步增强了 Code Mode 在不同构建环境下的鲁棒性。
*   **#67793 [CLOSED] feat(app): add the New navigation experiment** (新导航实验)
    *   **摘要**: 推出了全新的导航架构，旨在替换旧的侧边栏布局（Tab groups、Organize vertical sidebar 等），提供更现代化的交互体验。
*   **#67795 [OPEN] feat(app): New navigation advanced settings, archive and row layout** (新导航 UI 细节)
    *   **摘要**: 新导航实验的 UI 细节完善，包括高级设置、归档功能及行布局调整。
*   **#67785 [OPEN] feat(data): share cards for benchmarks and model speed** (数据分享功能)
    *   **摘要**: 为基准测试和模型速度对比页面添加了分享卡片功能，方便社区展示性能数据。
*   **#67582 [OPEN] fix(app): stop a running session with Escape from outside the composer** (会话控制修复)
    *   **摘要**: 修复了在 Timeline 或按钮区域点击 Escape 键无法中断会话的问题，提升了用户对会话的控制力。
*   **#67811 [OPEN] test(core): skip bash cases that macOS bash 3.2 cannot run** (测试环境兼容性)
    *   **摘要**: 调整了核心测试逻辑，跳过 macOS bash 3.2 版本无法执行的测试用例，确保 CI 流水线在旧版 macOS 上通过。
*   **#67791 [OPEN] fix(tui): keep autocomplete selection visible on light menus** (TUI 交互修复)
    *   **摘要**: 修复了在浅色主题下，自动补全菜单的选中项背景与前景色融合导致的可见性问题。
*   **#67779 [OPEN] feat: navigate to sessions by ID from the command palette** (命令面板增强)
    *   **摘要**: 允许用户通过命令面板直接跳转到指定 ID 的会话，提升了会话管理的便捷性。
*   **#66680 [OPEN] docs: document the experimental todowrite tool in v2** (文档更新)
    *   **摘要**: 补充了 v2 版本中 `todowrite` 工具的文档说明，帮助用户了解该实验性功能的使用方法。

---

## 5. 功能需求趋势
从 Issues 和 PR 的分析来看，社区当前的关注点集中在：

1.  **跨平台与稳定性**: 大量关于 Windows (CLI, Desktop, Code Mode) 和 macOS (TUI 崩溃, Bash 版本) 的反馈，表明 v2 版本在非 Linux 环境下的兼容性仍需打磨。
2.  **工具与集成**: 
    *   **MCP (Model Context Protocol)**: 社区持续关注 MCP 服务器管理（如重复进程累积）以及新扩展的支持（如 Tasks, Files）。
    *   **IDE 集成**: 部分用户通过 Web UI 使用，期望 Agent 工具能直接读写附件，以及桌面应用的项目管理（删除项目）体验。
3.  **用户体验 (UX)**: 新导航实验的反馈热烈，显示用户对界面重构有较高期待。同时，会话控制（中断会话）和命令面板的易用性也是高频改进点。

---

## 6. 开发者关注点
*   **构建与运行时**: 开发者对 Code Mode 在生产构建（Minified）下的行为非常敏感，任何导致 `TypeError` 或运行时崩溃的代码变动都会被迅速反馈。
*   **数据安全**: CLI 工具的误操作（如误删 200GB 数据）引发了对权限控制和确认机制的担忧。
*   **支付与订阅**: 尽管问题多，但开发者似乎更倾向于通过平台控制台手动处理支付问题，而不是深入排查 Stripe 或银行端的具体原因。
*   **本地开发环境**: Windows 和 macOS 上的开发环境配置（如 Bash 版本、路径处理）经常成为阻碍测试通过的因素。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报
**日期**: 2026-12-02  
**数据源**: [github.com/badlogic/pi-mono](https://github.com/badlogic/pi-mono)  
**分析师**: AI 开发工具技术分析师

---

## 1. 今日速览

今日社区活跃度较高，主要聚焦于 **安全漏洞修复**（`cross-spawn` 依赖升级）和 **终端渲染问题**（颜色查询泄漏、输入法键位支持）。同时，针对 **DeepSeek** 和 **Gemini** 适配器的优化以及 **技能内存占用** 的改进也引发了较多关注。值得注意的是，多个关于 MCP (Model Context Protocol) 和持久化运行时的功能需求正在推进中。

---

## 2. 版本发布

*   **无新版本发布** (Latest Releases 为空)。

---

## 3. 社区热点 Issues (Top 10)

**#10256: 0.99.x 终端颜色查询泄漏及编辑器弹窗问题** (26 👍)
*   **重要性**: 高。涉及 Windows (mintty/ConPTY) 下的终端渲染与交互体验，影响用户在启动和输入时的视觉干扰。
*   **社区反应**: 讨论热烈，涉及 Windows Terminal 与 ConPTY 的兼容性问题。
*   **链接**: [Issue #10256](https://github.com/earendil-works/pi/issues/10256)

**#10386: 持久化运行时支持 Coding-Agent 扩展** (7 👍)
*   **重要性**: 高。旨在解决 AgentSession 后端运行时的性能与扩展性问题，是未来多 Agent 协作的关键基础设施。
*   **社区反应**: 正在讨论实现方案，包括扩展 API 事件对齐。
*   **链接**: [Issue #10386](https://github.com/earendil-works/pi/issues/10386)

**#11921: MCP Direct 工具在搜索中未被识别** (3 👍)
*   **重要性**: 中。配置了 `"exposure": "direct"` 的 MCP 工具在 `tool_search` 中无法被正确调用，限制了解耦架构的灵活性。
*   **社区反应**: 开发者反馈该问题导致直接服务器工具难以集成。
*   **链接**: [Issue #11921](https://github.com/earendil-works/pi/issues/11921)

**#12648: pi-env 守护进程超时检查逻辑缺陷** (2 👍)
*   **重要性**: 中。30秒静默检查在 Daemon 的 `hello` 之前触发，导致启动较慢的 Daemon 失败，影响环境配置的稳定性。
*   **社区反应**: 用户报告配置超时失败，需调整超时时间或移除预检查。
*   **链接**: [Issue #12648](https://github.com/earendil-works/pi/issues/12648)

**#12749: Windows 上 MCP stdio 进程僵尸问题** (2 👍)
*   **重要性**: 中。Windows 下关闭 Pi 主进程后，MCP stdio 子进程无法被清理，可能导致资源泄漏。
*   **社区反应**: 提出可能需要更激进的进程树终止策略。
*   **链接**: [Issue #12749](https://github.com/earendil-works/pi/issues/12749)

**#12770: 子 Agent 共享 ModelRuntime 导致虚拟模型注册失效** (2 👍)
*   **重要性**: 中。子代理复用父级运行时时，扩展注册的虚拟模型被覆盖，导致路由失效。
*   **社区反应**: 提到 "extension ctx is stale" 错误。
*   **链接**: [Issue #12770](https://github.com/earendil-works/pi/issues/12770)

**#12729: `cross-spawn` 版本被锁定在 7.0.6 (高危)** (1 👍)
*   **重要性**: 极高。该版本存在 **GHSA-GHV9-86VM-4V8M** 关键安全漏洞（命令注入），但项目仍锁定旧版本。
*   **社区反应**: 安全团队紧急关注，要求升级至 7.1.2。
*   **链接**: [Issue #12729](https://github.com/earendil-works/pi/issues/12729)

**#12776: DeepSeek 响应工具调用批次包含尾部文本** (1 👍)
*   **重要性**: 中。DeepSeek 适配器在处理工具调用时，将助手文本混入了工具调用批次，导致解析错误。
*   **社区反应**: 在切换到 DeepSeek 模型时复现。
*   **链接**: [Issue #12776](https://github.com/earendil-works/pi/issues/12776)

**#12777: 配置文件检查时 `unsafe-owner` 警报误报** (1 👍)
*   **重要性**: 低。当进程无法读取自身 UID 时，安全检查逻辑错误地标记文件所有者不安全。
*   **社区反应**: 在特定 Linux 环境下触发。
*   **链接**: [Issue #12777](https://github.com/earendil-works/pi/issues/12777)

**#12779: Pi-Durable 认证缺失时错误信息误导** (1 👍)
*   **重要性**: 中。认证失败时报 "Provider is not configured"，而非 "Missing API Key"，增加排查难度。
*   **社区反应**: 期望错误信息更加具体。
*   **链接**: [Issue #12779](https://github.com/earendil-works/pi/issues/12779)

---

## 4. 重要 PR 进展 (Top 10)

**#12780: Bump `cross-spawn` to 7.1.2 (已合并)**
*   **内容**: 修复了 GHSA-GHV9-86VM-4V8M 关键安全漏洞。从锁定 7.0.6 升级到 7.1.2，防止 Windows 批处理文件命令注入。
*   **链接**: [PR #12780](https://github.com/earendil-works/pi/pull/12780)

**#12781: 修复技能加载时的内存泄漏 (已合并)**
*   **内容**: 修复 `loadSkillFromFile` 将整个 `SKILL.md` 内容保留在内存中的问题。通过拷贝字符串而非切片，释放了不必要的内存占用。
*   **链接**: [PR #12781](https://github.com/earendil-works/pi/pull/12781)

**#12750: 修复终端颜色回复丢失起始标记 (已合并)**
*   **内容**: 解决了终端颜色查询 (OSC 10/11) 在某些主机中回复晚于 DA1 标记，导致颜色显示混乱或中断。覆盖了多个相关的终端渲染问题。
*   **链接**: [PR #12750](https://github.com/earendil-works/pi/pull/12750)

**#12757: 对齐 MCP 登录 UI 和提示 (已合并)**
*   **内容**: 修复了 `/mcp` 扩展与 CLI 命令 (`pi mcp login`) 在处理 `auth.provider` 服务器时的 UI 一致性问题。
*   **链接**: [PR #12757](https://github.com/earendil-works/pi/pull/12757)

**#12763: 修复会话导出头部的计数错误 (已合并)**
*   **内容**: 修复了导出会话时，头部 `usage` 统计仅包含助手消息，而忽略了缓存预热、工具结果等额外用量的统计。
*   **链接**: [PR #12763](https://github.com/earendil-works/pi/pull/12763)

**#12754: 暴露 llama 客户端给扩展 (已合并)**
*   **内容**: 允许扩展程序直接使用 `LlamaClient` 进行登录/登出操作，以便扩展管理自己的 llama 服务器实例。
*   **链接**: [PR #12754](https://github.com/earendil-works/pi/pull/12754)

**#12751: 修复 `pi auth login llama.cpp` 失败 (已合并)**
*   **内容**: 修复了在未注册 Catalog 时，`pi auth login llama.cpp` 报 "Unknown provider" 的问题，确保内置 Provider 能被正确识别。
*   **链接**: [PR #12751](https://github.com/earendil-works/pi/pull/12751)

**#12740: 修复 Shift 键在输入框和树搜索中的行为 (已合并)**
*   **内容**: 修复了 xterm `modifyOtherKeys` 和 Kitty 键盘协议下，Shift+Backspace/Delete 键被错误丢弃或延迟的问题。
*   **链接**: [PR #12740](https://github.com/earendil-works/pi/pull/12740)

**#12744: 修复浏览器连接在服务器关闭后残留 (已合并)**
*   **内容**: 修复了关闭 Loopback HTTP 服务器时，浏览器预连接的 Socket 没有被正确关闭的问题。
*   **链接**: [PR #12744](https://github.com/earendil-works/pi/pull/12744)

**#12725: 修复 OAuth 回调服务器的 Socket 泄漏 (已合并)**
*   **内容**: 在关闭 OAuth 回调服务器时，显式调用 `server.close()` 并设置 `connection: close`，防止浏览器预连接残留。
*   **链接**: [PR #12725](https://github.com/earendil-works/pi/pull/12725)

---

## 5. 功能需求趋势

1.  **多模型与适配器扩展**:
    *   社区持续要求为新的云端推理服务（如 DeepInfra, Nebius, Ollama Cloud, SiliconFlow 等）添加适配器支持（Issue #11370）。
    *   针对 Google Gemini 4 的 `automaticContinuation` 优化需求（Issue #12586）。

2.  **MCP (Model Context Protocol) 深度集成**:
    *   对 **Durable Runtime** 和 Coding-Agent 扩展的集成讨论增多（Issue #10386），旨在支持更复杂的 Agent 逻辑。
    *   Direct exposure 工具的可见性与搜索问题（Issue #11921）。

3.  **终端体验与输入法兼容性**:
    *   针对特定终端（如 macOS bash timeout, Windows ConPTY）的渲染和键位支持修复（Issue #10797, PR #12740）。

4.  **内存管理与性能优化**:
    *   技能文件加载导致的内存占用问题（Issue #12649, PR #12781）被频繁提及，反映了多会话场景下的资源管理挑战。

---

## 6. 开发者关注点

*   **安全合规**: `cross-spawn` 7.0.6 的漏洞导致社区高度紧张，这是本日最紧迫的技术债务。
*   **Windows 兼容性**: 多个 Issue 指出 Windows 环境（尤其是 ConPTY 和 PowerShell）下的渲染、进程管理和输入法支持存在缺陷。
*   **错误信息可读性**: 开发者反馈部分错误信息（如认证缺失、守护进程超时）不够明确，增加了调试成本。
*   **架构扩展性**: 子 Agent 继承 ModelRuntime 导致的上下文失效问题，暴露了当前架构在处理复杂多 Agent 场景时的不足。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期**: 2026-12-02  
**来源**: [github.com/QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)

---

## 1. 今日速览
- **版本迭代**: 今日发布了 SDK TypeScript v0.1.43 及 CLI v0.29.2，重点增强了对会话技能的只读 API 支持。
- **核心进展**: 项目正致力于将 1.0 Preview 内核逐步迁移至主分支，同时修复了 Managed Agent 在多副本环境下的关键 Bug。
- **测试状态**: CI 环境中仍存在多个 E2E 测试和 Managed Agent Gate 失败，主要涉及 MySQL 和 Shell 性能问题。

---

## 2. 版本发布

### SDK TypeScript v0.1.43
- **捆绑 CLI 版本**: CLI v0.29.2
- **核心更新**:
  - 新增只读 API `GET /v1/agents/sessions/{sessionId}/skills`，用于获取用户可调用的会话技能列表。
  - Web Shell 设置中的 Models 支持针对特定模型启用“Think”功能。

### CLI v0.29.2
- **主要特性**:
  - 修复了 CI 流程中遗留转录渲染器的代理路由问题。
  - 增强了代理管理的稳定性。

---

## 3. 社区热点 Issues

### 🔴 高优先级/阻塞
1. **#18342 - Main CI failed: E2E Tests** (198 👍)
   - **原因**: E2E 测试识别失败，影响主分支构建稳定性。
   - **影响**: 可能导致新代码合并受阻，需紧急修复。

2. **#18258 - Main CI failed: Managed Agent gate** (116 👍)
   - **原因**: MySQL 8.4 环境下的进程崩溃测试失败。
   - **影响**: 影响托管代理的稳定性。

### 🐛 关键 Bug
3. **#18857 - bug(core): PermissionManager.evaluateCompoundCommand 性能问题** (5 👍)
   - **问题**: 在 WASM 中解析大型 heredoc 命令会导致 CPU 100% 占用。
   - **影响**: 用户会话卡顿甚至被 SIGKILL。

4. **#18985 - Standalone auto-update: OSS mirror 缺失** (2 👍)
   - **问题**: 阿里云 OSS 镜像未同步 v0.28.5 之后的版本，导致自动更新失败。
   - **影响**: 部分网络环境用户无法升级。

### 🚀 功能提案
5. **#18514 - proposal(managed-agent): Enable pull scheduling for Hosted Harness** (25 👍)
   - **内容**: 允许托管 Harness 实例通过 HTTP 长轮询从 Java 控制平面拉取任务。
   - **价值**: 提升分布式调度灵活性。

6. **#17045 - tracking(core): land the 1.0 Preview loop kernel on main** (24 👍)
   - **内容**: 追踪将 1.0 Preview 事件驱动内核逐步迁移至主分支。
   - **意义**: 核心架构升级的关键里程碑。

### 🔧 其他关注
7. **#18970 - bug(git): startup warning for log.showSignature** (3 👍)
   - **问题**: Qwen 启动时注入的 git 配置导致警告。
8. **#18943 - feat(serve): list first-turn sub-session launches** (2 👍)
   - **需求**: 在 composer 芯片中展示首次子会话启动状态。

---

## 4. 重要 PR 进展

### 🛠️ 修复与优化
1. **#18968 - fix(ci): unblock the Managed MySQL gate**
   - 修复 MySQL 测试门禁，包括性能测试豁免和重试机制。

2. **#18991 - perf(lint): adopt Oxlint dual-track**
   - 引入 Oxlint 与 ESLint 并行检查，提升代码质量检查速度。

3. **#18996 - fix(cli): keep unclosed fence whole**
   - 修复流式分割器在代码块边界处的截断问题。

### 🚀 功能增强
4. **#18887 - feat(web-shell): surface GitHub PR attention signals**
   - 在会话列表中展示 GitHub PR 的关注状态。

5. **#18955 - feat(managed-agent): Make ACP v1 stateless**
   - 使托管代理 ACP v1 服务无状态化，支持多副本部署。

6. **#18922 - feat(web-shell): add idle-guarded bulk delete**
   - 侧边栏新增空闲保护下的批量删除和全选功能。

7. **#18975 - feat(hooks): block action on failure**
   - 允许 Hook 在失败时设置 `onFailure: "block"`，阻止工具使用。

---

## 5. 功能需求趋势

1. **多会话管理**:
   - 社区频繁讨论 `create_sub_session` 的状态展示和调度优化。
2. **托管代理稳定性**:
   - 多副本环境下的数据一致性和生命周期管理是核心议题。
3. **性能优化**:
   - Web Shell 的内存占用、Shell 命令解析性能及 CI 构建速度备受关注。
4. **Git 集成**:
   - 对 Git 配置注入和 PR 状态同步的需求增加。

---

## 6. 开发者关注点

- **CI/CD 稳定性**: 多个 E2E 测试失败和 Gate 失败成为阻碍合并的主要因素。
- **跨平台兼容性**: Windows 下的自动更新和 Linux 下的 Shell 性能问题需优先解决。
- **架构升级**: 1.0 Preview 内核迁移和 Managed Agent 无状态化是长期技术目标。

---

**数据截止时间**: 2026-12-02 24:00  
**报告生成**: AI 开发工具技术分析师

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

**DeepSeek TUI 社区动态日报 – 2026‑12‑02**  

---

## 1️⃣ 今日速览  
- 本日社区聚焦在 **传输可靠性**（bounded retries）与 **大文件会话加载** 的关键缺陷上，相关 Issue 已经打开并得到热烈讨论。  
- 多项 **安全审计** 与 **依赖升级**（Nix、JavaScript）在 PR 层面持续推进，代码库的健康度保持上升趋势。  

---

## 2️⃣ 版本发布  
*暂无新 Release，上一版仍在稳步使用中。*  

---

## 3️⃣ 社区热点 Issues（共 5 条，全部列出）  

| 编号 | 标题 | 关键点 | 社区反馈 |
|------|------|--------|----------|
| **#7579** | feat(stream): opt‑in bounded retries for transport failures with unknown outcome | 为网络错误提供可选的重试机制，防止“outcome_unknown”导致的会话卡死。 | 发起者已提供复现日志，已有 2 条评论，期待在下个里程碑加入实现。 |
| **#7648** | Skills: the on‑demand switch left no way to make a specific skill reliably present | 按需加载的 Skill 在切换后缺乏持久化保证，影响插件化体验。 | 讨论聚焦在 “always_load” 与 “budget regression”，建议在 Skill Index 中加入显式声明。 |
| **#7653** | bug(session): a linear session whose trunk exceeds 8 MiB is unopenable, and the refusal names no remedy | 会话历史超过 8 MiB 时无法恢复，错误信息不友好。 | 该 bug 直接导致用户数据丢失，已标记为高优先级，等待修复方案。 |
| **#7651** | security sweep 2026‑12‑02 | 自动安全扫描失效：`GITHUB_CODEWHALE_SECURITY_PAT` 缺失导致 403。 | 与 #7626、#7581 形成系列问题，已指派 bot 生成临时凭证，后续会完善 CI。 |
| **#7641** | bug(subagent): a hard 16 MiB cap on subagents.v3.json silently discards finished agents | 子代理状态文件大小上限导致已完成任务被抛弃，未提示。 | 影响后台任务持久化，已请求提升上限或提供分片存储方案。 |

> **为什么重要**：上述 Issues 均涉及 **可靠性、数据完整性、以及安全**，是影响用户生产力的关键痛点；社区已表现出强烈需求，后续优先级预计提升。

---

## 4️⃣ 重要 PR 进展（挑选 10 条）  

| 编号 | 标题 | 功能/修复要点 | 备注 |
|------|------|---------------|------|
| **#7652** | fix(engine): hide shell tools in Plan mode | 在 Plan 阶段隐藏不可执行的 `bash` 等工具，避免误选。 | 直接提升交互体验，已获 0 👍，待审。 |
| **#7650** | feat(metrics): show cache read, hit rate and reasoning per model in the text report | 文本报告新增缓存读取、命中率、推理次数统计。 | 让用户更清晰了解模型成本，符合 #6011 需求。 |
| **#7649** | fix(sandbox): refuse workspace‑write commands when the bubblewrap probe fails | 当 `bwrap` 探测失败时，禁止写入操作，防止意外泄漏。 | 关键安全修复，已通过 CI。 |
| **#7617** | fix(engine): re‑root the delegated store cutover for a relocated state root | 修复状态根目录迁移后子代理存储失效的问题。 | 解决 #7617 中的会话切换异常。 |
| **#7566** | build(deps): bump codewhale‑hq/Codewhale to new commit | 更新核心依赖，包含多项安全和性能补丁。 | 依赖升级，保持代码库新鲜。 |
| **#7644** | build(deps‑dev): bump gt from 2.22.4 → 2.28.5 (web) | 前端翻译库升级，修复已知的 Unicode 边界错误。 | 前端显示更稳健。 |
| **#7647** | chore(deps): bump fenix (nix) | Nix 工具链升级，提供最新 Rust 编译器和分析器。 | 对 Nix 用户友好。 |
| **#7646** | chore(deps): bump nixpkgs | 更新 Nixpkgs 包集合，包含 Prometheus 导出器等新增组件。 | 改善 CI 环境一致性。 |
| **#7645** | chore(deps‑dev): bump wrangler (web) | Cloudflare Workers SDK 升级至 4.169.0。 | 支持新版 Workers 功能。 |
| **#7640** | fix(bridges): preserve longer Markdown fences across replies | 修复跨消息时 Markdown 长 fence 被截断的展示问题。 | 提升文档/教程渲染准确性。 |

> **总体评估**：本轮 PR 以 **安全/沙箱强化**、**依赖升级** 与 **用户可视化** 为主线，显示出团队对 **稳健性** 与 **可观测性** 的持续投入。

---

## 5️⃣ 功能需求趋势  

从当前 Issue（5 条）中提炼的热点方向：

1. **传输可靠性 & 重试机制**（#7579） – 网络不确定性仍是主要痛点。  
2. **Skill 持久化 & 按需加载**（#7648） – 插件化生态需要更细粒度的加载控制。  
3. **大规模会话存储**（#7653、#7641） – 随着用户会话体积增长，文件大小上限成为瓶颈。  
4. **安全凭证管理**（#7651） – 自动化安全扫描的凭证配置仍不完善。  
5. **子代理/分布式执行可靠性**（#7641） – 子任务结果持久化需要更弹性的存储方案。  

> **趋势结论**：社区正从“功能完备”转向 **可靠性、可伸缩性与安全**，尤其关注 **网络恢复、会话持久化** 与 **插件生态的可控加载**。

---

## 6️⃣ 开发者关注点  

| 高频痛点 | 具体表现 | 建议方向 |
|----------|----------|----------|
| **会话文件大小限制** | 超过 8 MiB/16 MiB 会导致加载失败或数据丢失。 | 引入分块存储或可配置阈值，提供错误提示与恢复指引。 |
| **网络异常处理** | “outcome_unknown” 错误无自动重试，导致卡顿。 | 实现可选的 bounded‑retry 机制（已在 Issue 中提出）。 |
| **Skill 持久化** | 按需加载后 Skill 失效，影响插件使用。 | 在 Skill Index 中加入显式 “always_load” 标记或缓存层。 |
| **安全凭证缺失** | CI 扫描 403，阻断安全报告生成。 | 自动检测并提醒缺失 PAT，提供安全凭证模板。 |
| **沙箱可靠性** | bwrap 探测失败时仍尝试写入，潜在安全风险。 | 强化 sandbox‑probe 失败的回退策略（已在 PR #7649 实现）。 |

**行动建议**：在下个迭代里，优先安排 **会话存储扩容** 与 **网络重试** 两大功能；同步完善 **安全凭证 CI 检查**，以避免生产环境的突发阻断。

---  

*本日报基于 2026‑12‑02 过去 24 小时内的 GitHub 活动生成，旨在帮助 DeepSeek TUI 开发者快速捕捉社区热点与技术趋势。*  

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*