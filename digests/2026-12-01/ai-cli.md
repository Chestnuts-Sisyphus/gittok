# AI CLI 工具社区动态日报 2026-12-01

> 生成时间: 2026-12-01 09:09 UTC | 覆盖工具: 9 个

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

**Claude Code Skills 社区热点报告**  
*数据截至 2026‑12‑01*  

---  

## 1️⃣ 热门 Skills 排行（按评论/关注度）  

| 排名 | PR 编号 | Skill 名称 / 方向 | 功能概述 | 社区讨论热点 | 当前状态 |
|------|--------|-------------------|----------|--------------|----------|
| 1 | **#1245** | `notion-spec-to-implementation` & `quantitative-resume-auditor` | 将 Notion 中的产品/技术规格页面自动拆解为实现任务、验收标准并生成进度追踪；简历量化审计（自动提取、量化、对比指标）。 | *需求强烈*——企业希望把需求文档直接转化为可执行任务；简历审计被视为招聘自动化新入口。 <br>讨论集中在：API 鉴权、跨项目 Notion 页面遍历、任务依赖图的可视化。 | **Open** |
| 2 | **#1771** | `proofcore-contract-auditor` | 静态安全审计 Solidity / Rust 智能合约，生成 Merkle‑Proof 并锚定至 TON 公链，实现零存储审计凭证。 | 区块链安全是热点；社区关注审计报告的可信度、ProofCore 零存储协议的易用性、以及对多链（以太坊、Solana）支持的路线图。 | **Open** |
| 3 | **#1703** | `md2video‑audio` | 零成本把 Markdown 文档直接渲染为带真人语音解说的 MP4 视频（Marp → Slides → FFmpeg + TTS）。 | 需求来自内容创作者和内部培训；讨论焦点在音频质量、语言支持、字幕同步以及生成成本（GPU/CPU）。 | **Open** |
| 4 | **#525** | `pyxel` | 在 Claude Code 环境中创建、调试、验证基于 Pyxel 的复古游戏；提供帧检查、键盘/手柄输入模拟以及自动回放。 | 游戏开发者社区热议：如何在 headless 环境下捕获帧、实时可视化调试、以及将游戏代码打包为 skill‑bundle。 | **Open** |
| 5 | **#514** | `document-typography` | 对 AI 生成文档进行排版质量检查：孤行、寡句、标题孤页、编号错位等常见版式错误。 | 文档生成质量是多数企业用户的痛点，讨论集中在与现有 `document-skills` 的兼容性、可配置规则以及多语言支持。 | **Open** |
| 6 | **#1615** | `scnet‑hpc` | 通过 SSH + Slurm 为 SCNet 高性能计算集群提供统一的工作流（节点发现、分区选择、作业提交、模块加载）。 | HPC 用户期待“一键”集群交互；讨论围绕安全凭证管理、作业监控回报以及多租户隔离。 | **Open** |
| 7 | **#1980** | `webapp-testing` – 安全修复 | 移除 `with_server.py` 中的 `shell=True`，防止命令注入（CWE‑78）。 | 安全审计驱动的 PR，得到安全团队和多数贡献者的赞同。 | **Open** |
| 8 | **#1742** | `mcp‑builder` – 兼容性修复 | 支持 `mcp>=2` 的 `streamable_http_client` 重命名及自定义 HTTP Header 配置。 | 与内部基础设施升级同步，讨论涉及向后兼容、文档迁移及 CI 通过率。 | **Open** |

> **注**：所有列出的 PR 均仍为 **Open**（未合并），但因为评论/点赞数量极高，已被社区视为 “即将落地” 的关键功能。

---  

## 2️⃣ 社区需求趋势（从 Issues 挖掘）

| 需求方向 | 代表 Issue | 关键诉求 |
|----------|------------|----------|
| **安全与信任** | #492 “Community skills distributed under anthropic/ namespace enable trust boundary abuse” | 防止社区技能冒充官方技能；需要命名空间校验、签名或审计机制。 |
| **组织级共享 & 协作** | #228 “Enable org‑wide skill sharing in Claude.ai” | 在组织内部实现技能库共享、统一授权、链接分发，免去手动上传。 |
| **Skill 触发率/评估可靠性** | #556、#1352 “run_eval.py … trigger rate ≈ 0” | 修复多进程评估、触发检测的误报/漏报，提升 `run_eval.py` 的可信度。 |
| **持久化与迁移** | #62 “All my skills have disappeared …” | 改进本地技能同步、版本迁移与命名冲突检测，防止意外丢失。 |
| **高级推理质量管线** | #1385 “Reasoning Quality Gate Pipeline” | 引入前置校准、对抗审查、交付验证等多阶段质量把关。 |
| **账户可维护性** | #1143 “Ability to change account email address” | 增加账号邮箱修改功能，降低因邮箱失效导致的数据丢失风险。 |
| **新型记忆压缩** | #1329 “compact‑memory” | 为长时任务提供符号化、压缩的记忆表示，降低上下文消耗。 |
| **文档/示例插件去重** | #189 “document‑skills and example‑skills install identical content” | 清理插件重复，避免技能冲突和上下文浪费。 |

**整体趋势**：  
1️⃣ **安全‑信任**（防冒充、注入风险）  
2️⃣ **协作共享**（组织内技能库、跨团队复用）  
3️⃣ **可靠性/可观测性**（评估工具、触发率、持久化）  
4️⃣ **高级自动化/质量**（推理质量管线、记忆压缩）  
5️⃣ **业务场景细分**（文档排版、代码审计、HPC、游戏、视频生成）。

---  

## 3️⃣ 高潜力待合并 Skills（评论活跃、技术价值高）  

| PR 编号 | Skill | 主要价值 | 讨论亮点 | 预计合并窗口 |
|--------|-------|----------|----------|--------------|
| **#1245** | `notion‑spec‑to‑implementation` / `quantitative‑resume‑auditor` | 需求→任务自动化、招聘 AI 化 | Notion API 权限、任务依赖图、跨组织同步 | 1‑2 周 |
| **#1771** | `proofcore‑contract‑auditor` | 区块链安全审计、不可篡改审计凭证 | 多链适配、ProofCore 零存储协议、审计报告格式 | 2‑3 周 |
| **#1703** | `md2video‑audio` | 内容生产“一键”视频化 | TTS 语言质量、字幕同步、渲染资源消耗 | 1‑2 周 |
| **#525** | `pyxel` | Retro‑game 开发完整工作流 | Headless 渲染、帧捕获、CI 集成 | 2‑4 周 |
| **#514** | `document‑typography` | 文档排版质量自动检查 | 多语言规则、与 `document‑skills` 的兼容 | 1‑2 周 |
| **#1615** | `scnet‑hpc` | HPC 集群统一交互 | SSH 凭证管理、Slurm 脚本模板、资源监控 | 3‑4 周 |
| **#1980** | `webapp‑testing`（安全修复） | 消除 `shell=True` 注入风险 | 安全审计、 CI 通过率提升 | 已在内部 CI 通过，预计本周合并 |
| **#1742** | `mcp‑builder`（兼容性） | 支持最新 MCP 2.x API | 向后兼容、文档迁移、 CI 测试覆盖 | 本周合并候选 |

> 这些 PR 均在 **评论数、点赞或关注度** 上位于前列，且大多数实现了 **新功能**（而非单纯 bugfix），因此被视为 **近期落地的高潜力**。

---  

## 4️⃣ Skills 生态洞察  

**一句话总结**：  
> 社区当前最集中诉求是 **“安全可信的协作与自动化”**——即在保证技能来源可信、使用安全的前提下，快速实现跨组织、跨业务场景的工作流自动化与高质量输出。  

---  

> **报告编制**：基于 GitHub `anthropics/skills` PR 与 Issue 数据（截至 2026‑12‑01），仅列出公开可见的讨论热度与状态。若需进一步的量化统计或后续追踪，请联系我们的技术分析团队。

---

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期：** 2026-12-01
**数据来源：** GitHub OpenAI/codex

---

### 1. 今日速览
今日 Codex 仓库呈现出 **“高频更新”与“稳定性挑战”并存** 的态势。开发者们主要集中在桌面应用（Windows/macOS）的配置加载、会话管理以及网络连接问题上，反馈大量关于 `elastic section minimums`（弹性区块最小值）的报错。与此同时，核心团队在过去24小时内密集合并了 20 个 PR，重点覆盖了插件安全、会话恢复、凭证管理和性能监控等底层基础设施的优化。

### 2. 版本发布
*   **Rust Core (CLI):** 0.174.0-alpha.10 至 0.174.0-alpha.14
    *   **摘要：** 核心库进入 0.174.0-alpha 版本链，表明即将发布一个较大的功能更新，目前处于最后的 Alpha 阶段。
*   **Desktop App (Windows):** 26.1120.6357.0
    *   **摘要：** Windows 桌面端发布新版本，修复了启动时的 Scope 实例丢失问题，并尝试解决配置验证问题。

### 3. 社区热点 Issues (Top 10)
*   **#61348 [Feature Request] Make ChatGPT + Work + Codex a continuous engineering workspace**
    *   **重要性：** **社区最高票需求** (49 👍)。
    *   **摘要：** 用户强烈呼吁打破当前“一次性任务”的交互模式，希望将 ChatGPT、工作流和 Codex 整合为一个连续的工程工作区，支持会话记忆和远程协作。
    *   **链接：** [openai/codex Issue #61348](https://github.com/openai/codex/issues/61348)
*   **#62918 [Windows Bug] Send is disabled in new Work chats**
    *   **重要性：** **严重功能性故障** (31 👍)。
    *   **摘要：** Windows 用户无法在新创建的 Work（工作）聊天中发送消息，且应用重启时报错“Connection for host ID local not found”。
    *   **链接：** [openai/codex Issue #62918](https://github.com/openai/codex/issues/62918)
*   **#62669 [Windows Bug] File path breadcrumb flickers**
    *   **重要性：** **UI 交互体验问题** (27 👍)。
    *   **摘要：** 在特定窗口宽度下，文件路径导航栏会持续闪烁，严重影响用户体验。
    *   **链接：** [openai/codex Issue #62669](https://github.com/openai/codex/issues/62669)
*   **#63249 [macOS Bug] App crashes on virtual display changes**
    *   **重要性：** **平台特定稳定性问题** (19 👍)。
    *   **摘要：** 当 macOS 的虚拟显示器发生改变时，桌面应用会在 `CFUUIDCreateString` 处崩溃。
    *   **链接：** [openai/codex Issue #63249](https://github.com/openai/codex/issues/63249)
*   **#54540 [Windows Bug] Workspace routing discovery timeout**
    *   **重要性：** **工作流连接障碍** (16 👍)。
    *   **摘要：** 在执行目标和子代理工作流时，Windows 平台频繁出现“workspace routing discovery timed out”错误。
    *   **链接：** [openai/codex Issue #54540](https://github.com/openai/codex/issues/54540)
*   **#63783 [Windows Bug] Missing scope instance on startup**
    *   **重要性：** **启动失败** (16 👍)。
    *   **摘要：** 更新至 26.1120.6357.0 后，Windows 版本启动报错“Missing scope instance”。
    *   **链接：** [openai/codex Issue #63783](https://github.com/openai/codex/issues/63783)
*   **#64848 [Windows Bug] Configuration validation fails (126000 vs 128000)**
    *   **重要性：** **配置加载阻断** (12 👍)。
    *   **摘要：** Windows 桌面应用配置验证失败，CLI 正常但 GUI 报错，涉及 Token 配额配置不一致。
    *   **链接：** [openai/codex Issue #64848](https://github.com/openai/codex/issues/64848)
*   **#63226 [Web Bug] Temporary limit blocks existing chats**
    *   **重要性：** **服务端限制影响面广** (12 👍)。
    *   **摘要：** 自 11 月 22 日起，Pro 用户打开现有聊天时会遇到“临时限制”错误，导致无法访问历史记录。
    *   **链接：** [openai/codex Issue #63226](https://github.com/openai/codex/issues/63226)
*   **#58817 [VS Code Bug] DisposableStack is not defined**
    *   **重要性：** **扩展生态兼容性** (12 👍)。
    *   **摘要：** VS Code 扩展在发送第二条消息时报错，阻断连续对话。
    *   **链接：** [openai/codex Issue #58817](https://github.com/openai/codex/issues/58817)
*   **#63531 [Windows Bug] Dictation times out after 10 seconds**
    *   **重要性：** **输入功能故障** (11 👍)。
    *   **摘要：** 语音转文字功能在录音 10 秒后超时，临时转录被清除，无法停止录音。
    *   **链接：** [openai/codex Issue #63531](https://github.com/openai/codex/issues/63531)

### 4. 重要 PR 进展 (Top 10)
*   **#64942 [Security] Bind JWT bearer grants to HTTPS proxy hooks**
    *   **内容：** 改进沙盒客户端的认证机制，允许 HTTPS 代理钩子在无上游 JWT 的情况下安全交换令牌。
    *   **链接：** [openai/codex PR #64942](https://github.com/openai/codex/pull/64942)
*   **#64939 [Feature] Expose TypeScript signatures in Code Mode's ALL_TOOLS**
    *   **内容：** 在 Code Mode 中直接暴露 TypeScript 函数签名，方便开发者编写脚本时检查工具的参数和返回类型。
    *   **链接：** [openai/codex PR #64939](https://github.com/openai/codex/pull/64939)
*   **#64935 [Performance] Add critical-path snapshots for turn milestones**
    *   **内容：** 添加关键路径快照功能，以便主机测量到达中间事件时的延迟和耗时。
    *   **链接：** [openai/codex PR #64935](https://github.com/openai/codex/pull/64935)
*   **#64932 [Feature] Recover Cloud sessions with paginated TUI history**
    *   **内容：** 改进云端会话恢复机制，支持通过分页 TUI 历史记录恢复，即使历史记录很长也能成功重连。
    *   **链接：** [openai/codex PR #64932](https://github.com/openai/codex/pull/64932)
*   **#64930 [Feature] Discover local and cloud tasks together in agents overview**
    *   **内容：** 在代理概览中统一发现本地和云端任务，避免从本地会话打开时遗漏已连接的云端任务。
    *   **链接：** [openai/codex PR #64930](https://github.com/openai/codex/pull/64930)
*   **#64923 [Debugging] Record why Responses WebSockets fall back to HTTP**
    *   **内容：** 记录 WebSocket 降级到 HTTP 的具体原因，帮助开发者诊断网络连接问题。
    *   **链接：** [openai/codex PR #64923](https://github.com/openai/codex/pull/64923)
*   **#64920 [Feature] Add crate for one-shot turn milestone watches**
    *   **内容：** 新增 `codex-turn-milestones` crate，支持单次轮次里程碑的监听，用于精确监控生成过程。
    *   **链接：** [openai/codex PR #64920](https://github.com/openai/codex/pull/64920)
*   **#64917 [Feature] Trace capability discovery and cloud catalog refresh**
    *   **内容：** 增强追踪功能，监控插件选择、技能发现和云端目录刷新的耗时与状态。
    *   **链接：** [openai/codex PR #64917](https://github.com/openai/codex/pull/64917)
*   **#64899 [Feature] Use current MCP runtime context for skill dependency OAuth**
    *   **内容：** 优化技能依赖的 OAuth 流程，直接使用当前的 MCP 运行时配置，避免重复构建。
    *   **链接：** [openai/codex PR #64899](https://github.com/openai/codex/pull/64899)
*   **#64893 [Bug Fix] Reject colon-containing plugin archive paths on Windows**
    *   **内容：** 修复 Windows 平台插件解压时的安全漏洞，阻止包含冒号的路径导致文件系统劫持。
    *   **链接：** [openai/codex PR #64893](https://github.com/openai/codex/pull/64893)

### 5. 功能需求趋势
*   **连续工程工作流:** 社区呼声最高的是希望 Codex 能像传统 IDE 或项目管理工具一样，支持跨会话的上下文保持和连续任务处理（#61348）。
*   **插件与扩展生态:** 出现了针对 VS Code 扩展的报错（#58817），同时 PR 中大量涉及 MCP (Model Context Protocol) 运行时、OAuth 依赖和插件路径解析，表明插件生态正在快速成熟。
*   **会话恢复与持久化:** 随着使用深度增加，用户对云端会话跨设备恢复、断线重连以及历史记录分页加载的需求日益增长。

### 6. 开发者关注点
*   **配置一致性问题:** 大量 Issue 反映桌面应用与 CLI 在配置验证（特别是 Token/Context 配额）上存在不一致，导致功能无法正常启动。
*   **稳定性与崩溃:** Windows 和 macOS 平台在特定操作（如虚拟显示器切换、应用重启、唤醒）下频繁崩溃，影响核心工作流。
*   **网络连接与超时:** "workspace routing discovery" 超时和 "server_is_overloaded" 错误反复出现，尤其是在处理复杂任务和子代理时。
*   **合规与权限:** 出现了关于 CLI 自动消费积分且缺乏强制退出机制的法律合规性讨论（#62694），以及沙盒权限提升的细节问题（#64946）。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报
**日期**: 2026-12-01  
**数据来源**: [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

---

## 1. 今日速览

Gemini CLI 昨日发布了 **v0.73.0-nightly.20261201**，核心修复聚焦于工具执行、安全加固及版本管理。社区活跃度极高，共处理 50 个 Issues 和 21 个 PR，重点集中在 **Agent 稳定性**（如 Web 搜索挂起、Generalist 挂起）和 **安全合规**（YOLO 模式支持、权限最小化）方面，显示出项目在向更安全、可靠的生产环境迈进。

---

## 2. 版本发布

**v0.73.0-nightly.20261201.g60f8082b1** (2026-12-01)
*   **修复内容**:
    *   **核心工具**: 修复了 shell 命令在后台运行时输出丢失的问题，并增加了 `maxTurns` 配置支持。
    *   **安全增强**: 修复了 A2A Server 的路径遍历漏洞，强制要求 HTTP 认证；修复了 MCP 服务器中的凭证泄露风险。
    *   **系统兼容**: 修复了 Windows 下 IDE CLI 路径带空格时安装失败的问题，并支持加载符号链接的 Agent 配置文件。
*   **相关链接**: [Release Notes](https://github.com/google-gemini/gemini-cli/compare/v0.73.0-nightly.20261130.g60f8082b1...v0.73.0-nightly.20261201.g60f8082b1) | [PR #30556](https://github.com/google-gemini/gemini-cli/pull/30556)

---

## 3. 社区热点 Issues (Top 10)

这些 Issues 反映了当前开发中最迫切的痛点，热度（评论数）与优先级（P1/P2）较高。

1.  **#22323 [P1/Bug] Subagent 恢复机制缺陷**
    *   **摘要**: `codebase_investigator` subagent 在达到 `MAX_TURNS` 时报告 "GOAL success"，掩盖了中断事实。
    *   **重要性**: 高优先级 Bug，影响任务追踪准确性。
    *   **链接**: [Issue #22323](https://github.com/google-gemini/gemini-cli/issues/22323)

2.  **#21409 [P1/Bug] Generalist Agent 永久挂起**
    *   **摘要**: 在执行文件夹创建等简单操作时，Agent 会无限期挂起，需手动取消。
    *   **重要性**: 影响核心交互体验，已确认可通过禁用子代理解决。
    *   **链接**: [Issue #21409](https://github.com/google-gemini/gemini-cli/issues/21409)

3.  **#19873 [P2/Enhancement] 利用模型原生 Bash 能力**
    *   **摘要**: 探索 Zero-Dependency OS Sandboxing，让 Agent 更好地利用模型对 POSIX 工具（grep, cat等）的 affinity。
    *   **重要性**: 大型功能增强，旨在提升 Agent 的执行效率和安全性。
    *   **链接**: [Issue #19873](https://github.com/google-gemini/gemini-cli/issues/19873)

4.  **#22767 [P2/Bug] Browser Agent 忽略配置覆盖**
    *   **摘要**: Browser Agent 完全忽略 `settings.json` 中的配置（如 `maxTurns`）。
    *   **重要性**: 配置管理失效，影响用户体验。
    *   **链接**: [Issue #22267](https://github.com/google-gemini/gemini-cli/issues/22267)

5.  **#22745 [P2/Feature] AST 感知文件读取与搜索**
    *   **摘要**: 评估使用 AST 工具（如 tilth/glyph）进行更精确的代码库映射，以减少 Token 消耗。
    *   **重要性**: 优化 Token 效率，减少上下文噪音。
    *   **链接**: [Issue #22745](https://github.com/google-gemini/gemini-cli/issues/22745)

6.  **#21968 [P2/Bug] Agent 未充分利用 Skills**
    *   **摘要**: Gemini CLI 自身很少主动调用自定义 Skills（如 git, gradle）。
    *   **重要性**: 影响工具链集成的实际效用。
    *   **链接**: [Issue #21968](https://github.com/google-gemini/gemini-cli/issues/21968)

7.  **#24246 [P2/Bug] 超过 128 个工具时报 400 错误**
    *   **摘要**: 当可用工具超过 128 个时，CLI 遇到 400 错误。
    *   **重要性**: 随着插件增多，工具管理成为瓶颈。
    *   **链接**: [Issue #24246](https://github.com/google-gemini/gemini-cli/issues/24246)

8.  **#22672 [P2/Feature] Agent 应停止破坏性行为**
    *   **摘要**: 在处理 Git 操作或数据库维护时，Agent 有时使用 `git reset --force` 等危险命令。
    *   **重要性**: 安全性与容错性需求。
    *   **链接**: [Issue #22672](https://github.com/google-gemini/gemini-cli/issues/22672)

9.  **#22232 [P2/Feature] 增强 Browser Agent 会话恢复**
    *   **摘要**: 针对持久化会话中的锁定或孤儿进程，实现自动会话接管和恢复。
    *   **重要性**: 提升无头/自动化场景下的稳定性。
    *   **链接**: [Issue #22232](https://github.com/google-gemini/gemini-cli/issues/22232)

10. **#20079 [P2/Bug] Symlink Agent 文件识别失败**
    *   **摘要**: `~/.gemini/agents/` 下的 `.md` 文件如果是符号链接，无法被识别。
    *   **重要性**: 配置文件管理的细节 Bug。
    *   **链接**: [Issue #20079](https://github.com/google-gemini/gemini-cli/issues/20079)

---

## 4. 重要 PR 进展 (Top 10)

昨日的 PR 提交主要集中在安全补丁、核心修复和版本迭代。

1.  **PR #30556**: **[chore/release] bump version to 0.73.0-nightly.20261201**
    *   **内容**: 自动化版本发布流程。
    *   **链接**: [PR #30556](https://github.com/google-gemini/gemini-cli/pull/30556)

2.  **PR #30557**: **fix(core): include bounded initial output when backgrounding shell**
    *   **内容**: 修复 Shell 工具在后台运行时，LLM 输出中丢失初始结果的问题。
    *   **链接**: [PR #30557](https://github.com/google-gemini/gemini-cli/pull/30557)

3.  **PR #30552**: **fix(core): respect active YOLO mode in taint and build file checks**
    *   **内容**: 修复安全检查在 YOLO 模式下失效的问题，确保自动化流程不被阻断。
    *   **链接**: [PR #30552](https://github.com/google-gemini/gemini-cli/pull/30552)

4.  **PR #30538**: **fix(core): load symlinked .md files as agents**
    *   **内容**: 修复了 `loadAgentsFromDirectory` 函数不识别符号链接的问题，支持软链接配置。
    *   **链接**: [PR #30538](https://github.com/google-gemini/gemini-cli/pull/30538)

5.  **PR #30417**: **fix(a2a-server): enforce HTTP auth and prevent restore path traversal**
    *   **内容**: **安全修复**。修复了 A2A Server 中的三个高危漏洞：强制 HTTP 认证、移除硬编码凭证、防止路径遍历攻击。
    *   **链接**: [PR #30417](https://github.com/google-gemini/gemini-cli/pull/30417)

6.  **PR #30456**: **fix(mcp): restrict SA impersonation token recipients**
    *   **内容**: **安全修复**。限制了 Service Account Impersonation 的 Bearer Token 接收范围，防止令牌泄露风险。
    *   **链接**: [PR #30456](https://github.com/google-gemini/gemini-cli/pull/30456)

7.  **PR #30415**: **fix(core): add a time limit to web search**
    *   **内容**: 修复 Web 搜索工具无超时限制导致的 Agent 挂起问题。
    *   **链接**: [PR #30415](https://github.com/google-gemini/gemini-cli/pull/30415)

8.  **PR #30459**: **fix(extensions): add regression tests for simple-git unsafe config flags**
    *   **内容**: 针对 Git 扩展配置的安全性问题添加了回归测试。
    *   **链接**: [PR #30459](https://github.com/google-gemini/gemini-cli/pull/30459)

9.  **PR #30419**: **fix(core): mark folders as truncated when content limit reached**
    *   **内容**: 修复了文件夹结构读取时，当超过 `maxItems` 限制时未正确标记为截断状态的问题。
    *   **链接**: [PR #30419](https://github.com/google-gemini/gemini-cli/pull/30419)

10. **PR #30390**: **fix(core): quote IDE CLI command path on Windows for cmd.exe**
    *   **内容**: 修复 Windows 下 `/ide install` 在 IDE 路径含空格时失败的问题。
    *   **链接**: [PR #30390](https://github.com/google-gemini/gemini-cli/pull/30390)

---

## 5. 功能需求趋势

从 Issues 分析，开发者社区关注的核心趋势如下：

*   **Agent 稳定性与鲁棒性**: 这是目前最热的需求。无论是 `Generalist Agent` 的挂起问题，还是 `Subagent` 的恢复机制，亦或是 `Browser Agent` 的会话锁定，都表明用户希望 Agent 在复杂任务中能像人类专家一样保持稳定和可预测。
*   **安全与权限最小化**: 随着工具链的丰富，**YOLO 模式**的完善（PR #30552）和 MCP/SA 令牌的精细控制（PR #30456）成为重点。开发者越来越关注如何在不牺牲能力的前提下，防止 Agent 执行破坏性操作或泄露凭证。
*   **Token 效率优化**: **AST 感知工具**（Issue #22745）和 **Tactful Extraction**（Issue #19561）的讨论表明，社区开始关注如何通过更智能的代码读取方式（而非全量读取）来降低 Token 消耗，提升长对话的性价比。
*   **配置管理的灵活性**: 包括支持符号链接（PR #30538）、后台运行（Issue #22741）以及按 Workspace 分离策略（Issue #18397），说明用户对工具的灵活性和环境隔离有较高要求。

---

## 6. 开发者关注点

*   **“挂起”是最大痛点**: 多个高优先级 Issue 指出 Agent 在执行特定任务（如 Web 搜索、文件夹操作）时会进入死循环或无限等待。这通常是由于超时机制缺失或模型请求未正确处理中断信号造成的。
*   **工具管理的瓶颈**: Issue #24246 提到的“超过 128 个工具报错”是潜在的技术债，随着插件生态的繁荣，如何优雅地管理工具列表和上下文将是未来的挑战。
*   **破坏性行为的管控**: 开发者强烈建议增加机制来遏制 Agent 使用 `git reset --force` 或 `rm -rf` 等命令，特别是在自动化脚本运行时，防止意外破坏代码库。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报

**日期**: 2026-12-01  
**分析师**: AI 开发工具技术分析师  
**数据来源**: github.com/github/copilot-cli

---

## 1. 今日速览

GitHub Copilot CLI 发布了 **v1.0.118-3** 版本，重点优化了交互体验，默认展示简洁的对话转录，并提供通过快捷键和设置项切换视图的灵活性。与此同时，社区活跃度保持高位，过去24小时内新增了 **26 个 Issue**，主要集中在 MCP (Model Context Protocol) 的 OAuth 认证、会话管理、终端渲染以及 Windows 平台的兼容性问题。

---

## 2. 版本发布

### v1.0.118-3
**发布时间**: 过去24小时内

**新增功能**:
- **默认简洁转录**: 默认以折叠单行形式展示工具调用，Ctrl+O 可切换展开/分组/详细视图；可通过 `/settings timelineExpansion` 设置。

**新增选项**:
- **SDK 会话优化**: 新增 SDK 会话选项，允许在保留其他扩展源的同时，排除会话拥有的扩展。

---

## 3. 社区热点 Issues

### 🔴 认证与 MCP 集成 (高优先级)
1. **#3838 [CLOSED] Drive MCP OAuth not attached**
   - **摘要**: OAuth 浏览器流程显示成功并创建了本地缓存，但 Drive 工具调用仍因缺少认证凭证而失败。
   - **重要性**: 影响基于 Drive 的 MCP 服务器工具调用，是典型的 OAuth 流程与本地存储同步问题。
   - **链接**: [github/copilot-cli Issue #3838](https://github.com/github/copilot-cli/issues/3838)

2. **#4606 [CLOSED] Google Workspace MCP OAuth fails on accounts.google.com trailing-slash issuer mismatch**
   - **摘要**: Google Workspace MCP 端点在浏览器授权流程开始前，因授权服务器 URL 尾部斜杠不匹配导致原生 HTTP 认证失败。
   - **重要性**: 涉及 OAuth 2.0 标准的严格 URL 匹配问题，影响企业级 Google Workspace 集成。
   - **链接**: [github/copilot-cli Issue #4606](https://github.com/github/copilot-cli/issues/4606)

3. **#5611 [OPEN] On OSX, Microsoft Entra sign-in window ignores keyboard input and paste**
   - **摘要**: 在 macOS 上使用 `/login` 登录 Microsoft Entra 时，无法在登录窗口输入或粘贴文本，仅显示光标。
   - **重要性**: 严重的交互阻断问题，影响新用户的首次登录体验。
   - **链接**: [github/copilot-cli Issue #5611](https://github.com/github/copilot-cli/issues/5611)

4. **#5366 [OPEN] Remote MCP OAuth (Microsoft Entra): calls fail after access token expires**
   - **摘要**: 远程 MCP 服务器使用 Microsoft Entra ID 认证时，access token 过期后 `mcp.list` 仍显示已连接，需重启服务器才能恢复。
   - **重要性**: 长期会话下的 Token 管理机制存在缺陷。
   - **链接**: [github/copilot-cli Issue #5366](https://github.com/github/copilot-cli/issues/5366)

5. **#4935 [OPEN] Built-in Slack MCP integration requests full scope superset**
   - **摘要**: 内置 Slack MCP 服务器在认证时请求了包含写权限的完整 Scope 集合，即使仅暴露了读取工具。
   - **重要性**: 安全隐患，过度请求权限可能引起用户对数据泄露的担忧。
   - **链接**: [github/copilot-cli Issue #4935](https://github.com/github/copilot-cli/issues/4935)

### 🟠 终端与交互体验 (用户体验)
6. **#1481 [CLOSED] SHIFT + ENTER should spawn a line break, but executes the prompt instead**
   - **摘要**: SHIFT+ENTER 在大多数聊天应用中用于换行，但在 Copilot CLI 中该组合键会过早执行提示词。
   - **重要性**: 违反用户直觉的快捷键行为，极易导致误操作。
   - **链接**: [github/copilot-cli Issue #1481](https://github.com/github/copilot-cli/issues/1481)

7. **#5624 [OPEN] Cannot select left-most text; session list pane resize divider is in the way**
   - **摘要**: 在会话列表面板打开时，无法选中左侧的最小字符，因为调整宽度的分割线挡住了文本选择。
   - **重要性**: 界面布局的 UI Bug，影响多任务切换时的操作效率。
   - **链接**: [github/copilot-cli Issue #5624](https://github.com/github/copilot-cli/issues/5624)

8. **#4735 [OPEN] Assistant text preceding a tool call is reclassified as reasoning**
   - **摘要**: 模型输出工具调用前的辅助文本被错误分类为推理块，并折叠到 "Thought" 区域中，导致用户不可见。
   - **重要性**: 内容丢失问题，影响开发者获取完整的 AI 上下文。
   - **链接**: [github/copilot-cli Issue #4735](https://github.com/github/copilot-cli/issues/4735)

### 🟡 会话管理与性能
9. **#5607 [OPEN] Reasoning models compact at 30 to 40% of the window**
   - **摘要**: 使用推理模型时，上下文估算错误地计算旧推理 Token，导致会话频繁压缩，丢失大量上下文。
   - **重要性**: 影响复杂任务处理的连贯性，是上下文窗口管理的核心问题。
   - **链接**: [github/copilot-cli Issue #5607](https://github.com/github/copilot-cli/issues/5607)

10. **#5577 [OPEN] v1.0.115 remote CLI session switch hangs with memory leak**
    - **摘要**: 在本地 CLI 和远程 CLI 会话间切换时，出现内存持续增长直至程序卡死的情况。
    - **重要性**: 稳定性问题，远程协作功能受阻。
    - **链接**: [github/copilot-cli Issue #5577](https://github.com/github/copilot-cli/issues/5577)

---

## 4. 重要 PR 进展

*(注：过去24小时内无更新 Pull Requests)*

---

## 5. 功能需求趋势

从当前 Issue 数据分析，社区关注点主要集中在以下三个方向：

1. **MCP (Model Context Protocol) 的健壮性与安全**：
   - OAuth 流程中的 URL 匹配、Token 刷新、Scope 请求权限过大是高频反馈点。开发者正在积极测试各类 MCP 服务器的集成，对协议实现的细节要求越来越高。

2. **上下文窗口与推理模型优化**：
   - 随着推理模型 的普及，如何正确估算 Token、防止上下文被错误压缩成为关键痛点。社区急需更精确的上下文管理机制。

3. **跨平台兼容性与 UI 细节**：
   - macOS 上的输入阻断、Windows AppContainer 下的权限访问、终端渲染的文字折叠问题，显示出平台差异带来的挑战。UI 交互的细节（如快捷键、文本选择）直接影响开发者体验。

---

## 6. 开发者关注点

1. **认证流程的透明度与稳定性**：OAuth 登录失败或 Token 过期时的错误提示和处理机制是开发者最担心的部分。
2. **长会话的内存管理**：远程会话切换时的内存泄漏和上下文丢失是阻碍长时间工作的主要障碍。
3. **模型工具的可用性**：特别是在非交互模式 下，工具列表的准确性直接决定了 Agent 的执行能力。
4. **插件系统的可靠性**：插件 Hooks 在版本更新后失效，说明插件的兼容性测试和版本管理机制尚需完善。

---

**分析师备注**：
GitHub Copilot CLI 正处于快速迭代期，v1.0.118 的发布提升了交互体验，但认证和会话管理仍是当前社区反馈的“拦路虎”。建议开发者关注 OAuth 和 Token 管理的修复进度，同时留意新版本对推理模型上下文管理的改进。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报
**日期**: 2026-12-01  
**来源**: [anomalyco/opencode](https://github.com/anomalyco/opencode)

---

## 1. 今日速览
今日 OpenCode 社区活跃度较高，**免费层问题**成为焦点，单条 Issue 收获 429 条评论，引发大量用户反馈与讨论。同时，桌面端和 TUI 的交互体验（如窗口闪烁、权限提示显示）以及 Linux 平台下的稳定性问题也受到持续关注。开发侧在 TUI 权限处理、Ollama 连接优化及模型缓存机制上取得进展。

---

## 2. 版本发布
**无新版本发布**。

---

## 3. 社区热点 Issues

### 🔴 热点聚焦
**#59387 - Free tier issues: read this first, then post your report here**
*   **重要性**: **最高热度**。这是关于免费层限制的核心问题集，涵盖额度超限、重置失败及桌面端报错。
*   **社区反应**: 429 条评论，32 个点赞，显示大量用户正面临或正在讨论此类问题。
*   **主要症状**: `Free usage exceeded`, `reset never happens`, Desktop 报错等。

### 🔧 核心体验优化
**#33300 - Voice/Speech Input Support for Desktop App**
*   **重要性**: 用户呼声高，解决手动打字痛点。
*   **现状**: 提议中，18 个点赞。

**#28191 - TUI permission prompt - configurable default height and expanded state**
*   **重要性**: 提升终端版交互体验，解决大 Diff 导致的显示问题。
*   **现状**: 14 个点赞，请求配置化 TUI 权限面板。

### 🐛 关键 Bug 修复
**#52266 - Windows: every spawned console process flashes a black window**
*   **重要性**: 严重影响 Windows 用户体验，Git 等进程每秒闪屏。
*   **现象**: 未正确传递 `CREATE_NO_WINDOW` 导致窗口闪烁。

**#67437 - tui: permission prompt does not display message set by permission.evaluate hook**
*   **重要性**: 插件开发者反馈的 TUI 渲染缺陷，影响权限提示的可读性。

**#67486 - codemode: phone redaction mutates Slack timestamps before evaluation**
*   **重要性**: 特定场景下的数据处理 Bug，导致工具调用失败。

### 🌐 平台特定问题
**#67349 - shell(linux): "opencode-pty request timed out" while the command keeps running**
*   **重要性**: Linux 平台守护进程与 PTY 通信超时，导致资源泄漏（管道 FD 累积）。
*   **现象**: 命令在后台持续运行，但桌面端显示超时。

**#66110 - v2: new session sometimes gets the built-in default model instead of the configured model**
*   **重要性**: 配置管理 Bug，导致实际使用的模型与设置不符。

---

## 4. 重要 PR 进展

### 🛠️ 核心功能修复
**#67476 - fix(win32): inherit hidden console so grandchildren stop flashing windows**
*   **内容**: 修复 Windows 下子进程（如 Git）窗口闪烁问题。
*   **影响**: 提升桌面端多进程环境下的视觉体验。

**#67482 - fix(core): use the Modelfile num_ctx as the Ollama context limit**
*   **内容**: 优化 Ollama 连接时的上下文长度获取逻辑。
*   **影响**: 解决因模型配置导致上下文限制不准确的问题。

**#62043 - fix(tui): auto-approve background tab permissions**
*   **内容**: 修复 TUI 中后台标签页权限自动批准的实现。
*   **影响**: 改善终端用户在后台任务处理时的交互流畅度。

**#67446 - feat(core): lazy models.dev hydration, sparse live refresh, and per-provider cache**
*   **内容**: 引入懒加载和按需缓存，优化启动速度和内存占用。
*   **影响**: 针对仅连接少量 Provider 的用户，大幅提升性能。

### 🔌 协议与集成
**#64886 - fix(core): accept Entra's {tenantid} issuer template in MCP OAuth discovery**
*   **内容**: 修复 Microsoft Entra 多租户身份验证发现问题。
*   **影响**: 改善企业级用户使用 MCP 服务的连接成功率。

**#67491 - feat(ide-acp): emit structured lifecycle/completion updates for background shell commands**
*   **内容**: 为后台 Shell 命令提供结构化的生命周期事件。
*   **影响**: 提升开发者对后台任务的追踪和状态感知能力。

---

## 5. 功能需求趋势

1.  **语音交互与输入**: `#33300` 显示用户对桌面端的语音输入支持有强烈需求。
2.  **IDE 深度集成与权限控制**: `#48411` 和 `#28191` 反映了对更精细的执行权限沙箱和 TUI 权限提示配置化的关注。
3.  **多平台兼容性**: 大量 Issue（特别是 `#52266` Windows 闪烁和 `#67349` Linux PTY 超时）集中在跨平台环境下的稳定性。

---

## 6. 开发者关注点

1.  **免费层稳定性**: 用户对免费配额管理极其敏感，尤其是重置逻辑和额度统计的准确性。
2.  **MCP (Model Context Protocol) 连接**: `#52965` 指出 MCP 服务器进程在 Windows 上存在内存泄漏和僵尸进程堆积问题。
3.  **TUI 体验细节**: 包括鼠标滚轮滚动逻辑、转义序列处理以及权限面板的显示逻辑，都是高频反馈点。
4.  **模型配置一致性**: `#66110` 提醒开发者需注意模型配置与实际运行实例的一致性校验。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报
**日期**: 2026-12-01  
**仓库**: [pi-mono](https://github.com/badlogic/pi-mono)  
**分析师**: AI 开发技术团队

---

## 1. 今日速览
今日社区活跃度显著提升，核心议题集中在 **Windows 环境下的终端稳定性**（EIO/EPIPE 导致进程意外退出）与 **OpenCode Go 生态集成**（模型列表漂移与大小限制）。此外，针对 **Anthropic API 代理兼容性**、**Gemini 4 推流中断** 以及 **Prompt 缓存优化** 的修复与讨论成为焦点。

---

## 2. 版本发布
**无新版本发布**（无 24 小时内更新的 Release）。

---

## 3. 社区热点 Issues

1.  **[OPEN] ai: preserve structured provider failure metadata through AssistantMessage**
    *   **作者**: zhangjiadi225 | **评论**: 9
    *   **重要性**: **P0 级架构需求**。Cherry Studio Mobile 需要在终端错误事件中获取 HTTP 状态码和可重试性元数据，以实现更智能的请求重试机制。
    *   [查看详情](https://github.com/earendil-works/pi/issues/11071)

2.  **[OPEN] codemode `only`: deactivating a hidden direct tool re-declares it in the initial tool list**
    *   **作者**: xulongwu4 | **评论**: 5
    *   **重要性**: **核心功能 Bug**。在 `codemode` 模式下，工具声明过滤逻辑存在缺陷，导致工具列表状态不一致，可能影响代码生成的上下文完整性。
    *   [查看详情](https://github.com/earendil-works/pi/issues/11114)

3.  **[CLOSED] [bug, prio:p0] OpenAI drops reasoning items(prefix_mismatch)**
    *   **作者**: SavingFrame | **评论**: 6
    *   **重要性**: **模型兼容性**。用户在升级到 Pi 1.6.0 后频繁遇到推理内容丢失问题，涉及 `prefix_mismatch` 错误。
    *   [查看详情](https://github.com/earendil-works/pi/issues/12367)

4.  **[CLOSED] [bug] gemini-4-neon stops in mid stream**
    *   **作者**: zooko | **评论**: 5
    *   **重要性**: **多模型支持**。通过 OpenRouter 代理时，Gemini 4 Neon 模型在流式输出中频繁中断，原因为上游对 `MALFORMED_RESPONSE` 的处理与 OpenAI 不一致。
    *   [查看详情](https://github.com/earendil-works/pi/issues/12407)

5.  **[OPEN] Add OpenCode Go decision models as classifiers**
    *   **作者**: drucedev | **评论**: 3
    *   **重要性**: **Go 语言生态扩展**。用户希望将 OpenCode Go 订阅中的决策模型（如 `jev-1.14`）集成到 Pi 的分类器列表中。
    *   [查看详情](https://github.com/earendil-works/pi/issues/12484)

6.  **[CLOSED] Windows Git Bash silently truncates long RPC bash commands**
    *   **作者**: Alan5168 | **评论**: 4
    *   **重要性**: **Windows 体验优化**。Windows 环境下长命令被 Git Bash 隐式截断导致执行失败，影响了复杂的系统指令交互。
    *   [查看详情](https://github.com/earendil-works/pi/issues/12340)

7.  **[OPEN] Treat a user or custom message as a turn start only after a completed assistant turn**
    *   **作者**: EnderLiquid | **评论**: 2
    *   **重要性**: **会话压缩逻辑**。当 Pi 进行上下文压缩时，需要确保摘要模型能获得完整的用户请求上下文，防止摘要丢失关键信息。
    *   [查看详情](https://github.com/earendil-works/pi/issues/12514)

8.  **[OPEN] pi-ai: handle streamed tool call arguments in Google Vertex**
    *   **作者**: marcelmarais | **评论**: 2
    *   **重要性**: **Google Vertex AI 支持**。Vertex AI 现已支持流式函数调用参数，Pi 需要更新相关 API 以利用这一特性。
    *   [查看详情](https://github.com/earendil-works/pi/issues/12621)

9.  **[CLOSED] [fix-available] opencode-go returns its 48 MiB body cap as HTTP 400**
    *   **作者**: fenlyin0420 | **评论**: 2
    *   **重要性**: **上下文溢出检测**。OpenCode Go 对超长请求体的限制被错误识别，导致 Pi 认为是上下文溢出而停止压缩会话。
    *   [查看详情](https://github.com/earendil-works/pi/issues/12625)

10. **[CLOSED] [no-action] TUI: URLs in inline code and fenced blocks get no OSC 8**
    *   **作者**: xiaquwan1001 | **评论**: 2
    *   **重要性**: **终端 UI 交互**。终端内渲染的 URL 缺少 OSC 8 超链接支持，导致换行后链接目标识别错误。
    *   [查看详情](https://github.com/earendil-works/pi/issues/12638)

---

## 4. 重要 PR 进展

1.  **[OPEN] fix(tui): terminate fd options with -- before @ file autocomplete queries**
    *   **作者**: acmerfight | **状态**: Open
    *   **内容**: 修复 TUI 自动补全中带 `-` 的文件查询（如 `@-test`）被错误解析的问题。
    *   [查看详情](https://github.com/earendil-works/pi/pull/12720)

2.  **[CLOSED] fix(ai): retry Bedrock "Too many tokens" throttling**
    *   **作者**: acmerfight | **状态**: Closed
    *   **内容**: **已合并**。Bedrock 的 "Too many tokens" 节流错误现在可以像 "Too many requests" 一样自动重试。
    *   [查看详情](https://github.com/earendil-works/pi/pull/12574)

3.  **[CLOSED] fix(coding-agent): queue a prompt into a run another prompt started meanwhile**
    *   **作者**: petrroll | **状态**: Closed
    *   **内容**: **已合并**。修复并发 `prompt()` 调用时的竞态条件，确保同一时间只有一个运行实例。
    *   [查看详情](https://github.com/earendil-works/pi/pull/12708)

4.  **[CLOSED] fix(coding-agent): kill whole process trees of bash commands on Windows**
    *   **作者**: petrroll | **状态**: Closed
    *   **内容**: **已合并**。改进 Windows 下对后台 Bash 进程树的清理逻辑，防止僵尸进程残留。
    *   [查看详情](https://github.com/earendil-works/pi/pull/11854)

5.  **[CLOSED] fix(coding-agent): pass Windows bash commands in an environment variable**
    *   **作者**: petrroll | **状态**: Closed
    *   **内容**: **已合并**。解决 Cygwin/MSYS2 环境下长命令被截断的问题，通过环境变量传递长命令。
    *   [查看详情](https://github.com/earendil-works/pi/pull/12369)

6.  **[CLOSED] fix(coding-agent): clean up and explain the exit when the terminal is lost**
    *   **作者**: petrroll | **状态**: Closed
    *   **内容**: **已合并**。修复终端丢失时进程非优雅退出的问题，确保清理和回调正确触发。
    *   [查看详情](https://github.com/earendil-works/pi/pull/12701)

7.  **[CLOSED] fix(ai): detect OpenCode Go body size limit as context overflow**
    *   **作者**: robopipi[bot] | **状态**: Closed
    *   **内容**: **已合并**。增强 `isContextOverflow()` 逻辑，正确识别 OpenCode Go 48MB 的请求体限制错误。
    *   [查看详情](https://github.com/earendil-works/pi/pull/12700)

8.  **[CLOSED] fix(tui): prefilled input fields put the cursor after the text**
    *   **作者**: acmerfight | **状态**: Closed
    *   **内容**: **已合并**。修复 TUI 输入框光标位置错误，确保输入体验符合预期。
    *   [查看详情](https://github.com/earendil-works/pi/pull/12677)

9.  **[OPEN] feat(mcp,coding-agent): publish a JSON schema for mcp.json**
    *   **作者**: christianklotz | **状态**: Open
    *   **内容**: 提供标准化的 `mcp.json` JSON Schema，提升 MCP 服务的配置准确性和 IDE 支持。
    *   [查看详情](https://github.com/earendil-works/pi/pull/12706)

10. **[CLOSED] docs(p3): add reference artifacts**
    *   **作者**: earendilpixi | **状态**: Closed
    *   **内容**: **已合并**。补充 Chip, Answer 等组件的参考文档。
    *   [查看详情](https://github.com/earendil-works/pi/pull/12721)

---

## 5. 功能需求趋势

1.  **多模型流式传输稳定性**: 针对 Gemini 4 Neon、Google Vertex AI 的流式中断问题，社区呼吁更健壮的错误处理和重试机制。
2.  **Windows 环境适配**: 长命令截断、终端信号丢失、进程树清理是 Windows 用户的高频痛点，相关修复进展迅速。
3.  **OpenCode Go 生态**: 社区对 OpenCode Go 的支持日益深入，包括模型列表同步、决策模型集成以及 48MB 限制的兼容性处理。
4.  **API 代理兼容性**: 针对第三方 Anthropic/Google 代理的兼容性修复（如空 thinking block、MALFORMED_RESPONSE）是保持平台通用性的关键。
5.  **Prompt 缓存优化**: 随着模型上下文窗口的增大，如何正确处理会话压缩、工具声明隐藏以及系统消息保留成为性能优化的核心。

---

## 6. 开发者关注点

*   **稳定性**: Windows 下的 EIO/EPIPE 错误导致 Agent 崩溃是今日最严重的稳定性问题，已通过 PR #12701 等修复。
*   **上下文管理**: OpenCode Go 的 48MB 限制错误和 Prompt 缓存逻辑（#12514, #12615）直接影响会话质量和性能。
*   **模型列表同步**: `opencode-go` 的模型列表漂移问题（#12717）导致用户无法使用新模型。
*   **工具调用**: Codemode 中的工具声明冲突和解析错误（#11114, #12510）阻碍了复杂的代码生成任务。
*   **终端体验**: TUI 中的光标位置、URL 链接和输入体验问题影响日常使用流畅度。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 (2026-12-01)

## 1. 今日速览
今日 Qwen Code 社区主要围绕 **CI/CD 稳定性修复**、**Managed Agent 架构优化** 以及 **Web Shell 交互体验升级** 展开工作。核心更新包括 v0.29.1-nightly 镜像代理修复、外部 Worker 支持提案，以及 Web Shell 移动端交互的改进。

## 2. 版本发布
**v0.29.1-nightly.20261201.1948bd1f**
- **更新摘要**: 修复了 CI 流程中遗留的转录渲染器获取路由问题，确保通过代理、镜像源和验证缓存进行访问，提升构建稳定性。
- **相关链接**: [Release Note](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.1-nightly.20261201.1948bd1f)

## 3. 社区热点 Issues (Top 10)

| # | 标题 | 类型/优先级 | 状态 | 关注点 |
|---|------|------------|------|--------|
| **#18342** | Main CI failed: E2E Tests — no test identified | Bug/P1 | Open | **严重阻塞**：CI 流水线报错无法识别测试，涉及 E2E 测试核心流程，是阻碍代码合并的关键点。 |
| **#18258** | Main CI failed: Managed Agent gate — HostedMonitorRunFaultGatesIT | Bug/P1 | Open | **托管代理故障**：MySQL 环境下的进程崩溃故障门禁测试失败，影响托管代理的高可用性验证。 |
| **#18252** | Main CI failed: E2E Tests — cli/cron-tools | Bug/P1 | Open | **CLI 工具**：定时任务工具注册测试失败，直接影响用户在命令行环境下的工具使用体验。 |
| **#18514** | proposal: Enable pull scheduling for Hosted Harness | Feature/P2 | Open | **架构优化**：提案通过 HTTP 长轮询让 Hosted Harness 主动调度任务，旨在提升托管会话的分配效率。 |
| **#15512** | feat(runtime-broker): external Hosted Workspace profile | Feature/P2 | Open | **外部 Worker**：Phase 2 支持外部预置 Worker 上运行 Hosted 工具，增强多环境部署能力。 |
| **#14019** | feat(web-shell): complete experimental intelligent UI | Feature/P2 | Open | **Web Shell UI**：请求实现智能 UI，允许助手根据任务选择文本、原生组件或隔离 HTML 可视化。 |
| **#384** | 400 InternalError.Algo.InvalidParameter: Tool names are not allowed to be [search] | Bug/P1 | Open | **MCP 工具限制**：搜索工具名被禁止，导致用户配置 MCP 时遇到 400 错误，需排查工具白名单逻辑。 |
| **#16332** | feat(providers): Oracle Cloud Infrastructure (OCI) Generative AI | Feature/P3 | Open | **新模型支持**：社区请求添加 OCI 生成式 AI 提供商预设，扩大模型生态支持。 |
| **#18770** | Shell output: first non-UTF-8 chunk locks output decoder | Bug/P2 | Open | **终端输出乱码**：非 UTF-8 首块导致后续 UTF-8 输出损坏，影响跨平台终端显示的稳定性。 |
| **#18795** | in-process teammates never receive MCP tools | Bug/P2 | Open | **MCP 分发 Bug**：进程内代理团队成员无法接收 MCP 工具，影响多智能体协作场景。 |

## 4. 重要 PR 进展 (Top 10)

| # | 标题 | 类型 | 内容摘要 |
|---|------|------|---------|
| **#18836** | test(ci): align Hosted MySQL fixtures with journal recovery | Test | 调整 Hosted MySQL 测试数据集以匹配日志恢复逻辑，增强测试覆盖率。 |
| **#18834** | fix(managed-agent): refuse close during active automation model turn | Fix | 生命周期 v2 现在拒绝在自动化回合进行中关闭会话，防止数据不一致。 |
| **#18811** | feat(qwen): Translate 0.28 root flags and reject 0.28 tool names | Feature | 将 0.28 版本的命令行参数（如 `-y`）转换为 Harness 内部格式，并拒绝旧版工具名。 |
| **#18827** | feat(daemon): add workspace generation options | Feature | 扩展 `POST /workspace/generate` 接口，支持严格快速模型策略和请求级推理控制。 |
| **#18835** | feat(web-shell): move a session to another workspace | Feature | 在 Web Shell 会话菜单中添加“移动到工作区”功能，支持跨工作区会话迁移。 |
| **#18820** | feat(generated-ui): apply setting to running sessions | Feature | 现在可以实时关闭 Generated UI 设置，立即对运行中的会话生效。 |
| **#18818** | feat(hooks): run command hooks with args in exec form | Feature | 命令钩子现在支持 exec 形式，直接传递参数列表，无需通过 shell 解释。 |
| **#18817** | test(ci): bound 4-hop PID startup wait by wall clock | Test | 限制 4 跳进程树启动等待时间为 10 秒，替代原有的 60 次睡眠计数。 |
| **#18730** | feat(core): run subagents on event-bus kernel by default | Feature | 子代理现在默认在事件总线内核上运行，覆盖所有启动场景。 |
| **#18713** | fix(web-shell): restore secondary color groups and delayed picker | Fix | 修复 Web Shell 中预设会话颜色在不同工作区的显示问题。 |

## 5. 功能需求趋势
- **Managed Agent & Runtime Broker**: 社区高度关注托管代理的调度机制、会话恢复及外部 Worker 的支持（Issue #18514, #15512），这表明项目正从单一客户端向更复杂的分布式/云端架构演进。
- **Web Shell 交互增强**: 移动端折叠输入框、智能 UI、会话迁移等功能（PR #18835, #18767, #14019）显示团队在提升跨平台用户体验。
- **MCP 生态与工具限制**: MCP 工具的配置错误修复与 Oracle 云提供商的请求（Issue #384, #16332）反映了社区对工具生态扩展和兼容性管理的需求。

## 6. 开发者关注点
- **CI/CD 稳定性**: 多个 P1 级 CI 失败（Issue #18342, #18258）是当前开发阻塞的主要因素，社区急需修复以恢复代码合并流程。
- **终端输出与编码**: 非 UTF-8 输出导致的解码器锁定问题（Issue #18770）影响跨平台开发体验。
- **配置迁移与兼容性**: 0.28 版本参数迁移和工具名拒绝机制（PR #18811）显示出维护向后兼容性的重要性。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

**DeepSeek TUI 社区动态日报 – 2026‑12‑01**  

---

## 1️⃣ 今日速览  
- **核心问题聚焦**：ChatGPT auth 在 Windows 环境仍出现 token 验证失败，安全扫描环节缺失 GitHub PAT，导致告警不可读。  
- **社区响应**：相关 Issue 讨论热烈（8 条评论），并已在近期 PR 中加入多项桥接（bridge）和 UI 稳定性修复，为即将到来的 0.10.3 版本铺路。  

---

## 2️⃣ 版本发布  
> **暂无新 Release**（过去 24 h 未检测到发布），请关注即将到来的 **v0.10.3**（计划于本月中旬发布）。

---

## 3️⃣ 社区热点 Issues（按重要性排序，取最近 24 h 可见的 4 条）  

| # | 标题 / 关键点 | 为什么重要 | 社区反应 | 链接 |
|---|---------------|------------|----------|------|
| **7203** | `auth chatgpt` 浏览器登录后，报 *“ChatGPT token signature or identity claims failed verification”*（仅 Windows） | 直接影响 Windows 开发者使用 CodeWhale 登录 OpenAI Codex，阻断工作流。 | 作者 onicli 提出后，已累计 8 条评论，讨论涉及 token 校验逻辑、跨平台差异。 | <https://github.com/codewhale-hq/Codewhale/issues/7203> |
| **7142** *(已关闭)* | `tui: live message window can re‑root mid‑session` – 会导致前序对话丢失 | 影响实时对话的完整性，尤其在长会话或切换窗口时。已在 0.10.3 发行候选中加入自动恢复 Guard。 | 关闭后作者确认修复，评论 6 条，显示社区对该 bug 的高度关注。 | <https://github.com/codewhale-hq/Codewhale/issues/7142> |
| **7626** | `security sweep 2026‑12‑01` – GitHub PAT 未配置导致告警读取 403 | 直接关系到项目安全合规，若告警不可见会掩盖潜在漏洞。 | 由内部 bot 提报，当前暂无评论，提示需要尽快补齐 `GITHUB_CODEWHALE_SECURITY_PAT`。 | <https://github.com/codewhale-hq/Codewhale/issues/7626> |
| **7583** | `health digest 2026‑11‑30` – 每周仓库健康报告 | 为维护者提供全局视角，指出 Rust 构建持续失败等关键风险。 | 自动生成，无人工评论，但报告中的 “Fix the persistent Rust failures on `main`” 为后续工作重点。 | <https://github.com/codewhale-hq/Codewhale/issues/7583> |

> **备注**：24 h 内仅有上述 4 条活跃 Issue，若需要更广阔视角，可参考过去一周的 Issue 列表。

---

## 4️⃣ 重要 PR 进展（挑选 10 条最具影响力的 PR）  

| # | PR 标题 / 核心改动 | 影响范围 | 状态 | 链接 |
|---|-------------------|----------|------|------|
| **7617** | `fix(engine): re‑root the delegated store cutover for a relocated state root` | 解决状态根迁移后 UI 报错，提升会话切换可靠性 | **OPEN** | <https://github.com/codewhale-hq/Codewhale/pull/7617> |
| **7616** | `fix(tui): accept paste in Fleet model search` | 让搜索框支持粘贴，提升 Linux 终端操作体验 | CLOSED | <https://github.com/codewhale-hq/Codewhale/pull/7616> |
| **7615** | `fix(wecom): split long streamed replies into complete messages` | 处理企业微信长回复分段，避免信息截断 | CLOSED | <https://github.com/codewhale-hq/Codewhale/pull/7615> |
| **7614** | `fix(weixin): keep scanning past blank message items` | 微信桥接在多媒体消息中跳过空白项，提高信息完整性 | CLOSED | <https://github.com/codewhale-hq/Codewhale/pull/7614> |
| **7613** | `fix(runtime-sdk): recognize mixed‑case JSON media types for Fleet events` | SDK 对大小写不敏感的 `Content‑Type` 兼容，防止事件丢失 | CLOSED | <https://github.com/codewhale-hq/Codewhale/pull/7613> |
| **7612** | `fix(web): match pasted search phrases with repeated spaces` | 搜索容错提升（多余空格、换行），改善文档检索体验 | CLOSED | <https://github.com/codewhale-hq/Codewhale/pull/7612> |
| **7611** | `fix(bridge): keep long code replies from starting with an empty block` | 桥接层避免首行代码被截断，提升代码回复的可读性 | CLOSED | <https://github.com/codewhale-hq/Codewhale/pull/7611> |
| **7610** | `Preserve multiline text in bridge prompts` | `/prompt` 命令保留换行、缩进，适用于多行示例 | CLOSED | <https://github.com/codewhale-hq/Codewhale/pull/7610> |
| **7609** | `Quote exported developer cache paths` | `dev‑cache.sh` 导出路径加引号，防止空格/单引号导致的脚本错误 | CLOSED | <https://github.com/codewhale-hq/Codewhale/pull/7609> |
| **7620** | `fix(feishu): verify message delivery before treating replies as sent` | 飞书桥接在发送失败时做二次校验，提升消息可靠性 | OPEN | <https://github.com/codewhale-hq/Codewhale/pull/7620> |

> 这些 PR 主要聚焦 **桥接层兼容性、UI 操作便利性、运行时 SDK 稳定性**，是近期社区需求的直接响应。

---

## 5️⃣ 功能需求趋势  

| 关注方向 | 具体需求表现 | 说明 |
|----------|--------------|------|
| **跨平台身份验证** | Windows 上 ChatGPT token 验证失败（Issue 7203） | 需要统一、可靠的 OAuth/浏览器登录实现，避免平台差异。 |
| **实时会话稳定性** | Live message window 重根导致历史对话不可达（Issue 7142） | 稳定的会话树与自动恢复机制是核心体验。 |
| **安全合规** | GitHub PAT 缺失导致安全告警不可读（Issue 7626） | 自动化安全扫描与凭证管理需更友好。 |
| **桥接多平台兼容** | 微信、企业微信、飞书、Telegram 等桥接细节修复（多 PR） | 多渠道聊天机器人逐渐成为必需，需保证消息完整性与格式。 |
| **搜索与文档可用性** | Unicode 高亮、空格容错、粘贴搜索等（PR 7612、7613、7616） | 开发者希望文档搜索更智能、容错率更高。 |
| **开发者工具链** | 开发缓存路径引号、跨平台粘贴、代码块处理（PR 7609、7610、7611） | 提升本地开发、调试效率。 |
| **模型/运行时 SDK** | Fleet 事件路径合并、SSE 帧限制、JSON 类型识别（PR 7619、7613、7622） | 更强的 SDK 支持是上层功能的基石。 |

---

## 6️⃣ 开发者关注点（痛点 & 高频需求）  

1. **认证可靠性** – Windows 环境 token 校验不通过，导致登录阻塞。  
2. **会话持久性** – Live‑message 窗口在会话切换或重根时丢失历史，影响长对话使用。  
3. **安全凭证管理** – 自动安全扫描需要有效的 GitHub PAT，缺失时直接报 403。  
4. **多平台消息一致性** – 各类聊天桥接（WeChat/WeCom/Feishu/Telegram）在长文本、代码块、Markdown 链接等细节上仍有兼容问题。  
5. **搜索容错** – 文档搜索对空格、大小写、Unicode 的容错度不足，影响检索效率。  
6. **开发者工具友好度** – 路径、缓存导出、粘贴操作等细节在跨平台脚本中易出错，需要更健壮的实现。  

*建议*：在即将发布的 **v0.10.3** 中优先覆盖 **auth** 与 **live‑message** 两大核心痛点，同时完善 **安全 token 配置指引**，并继续推动桥接层的统一错误处理框架。

--- 

> 本日报基于 2026‑12‑01 最近 24 h 的 GitHub 活动编撰，供 DeepSeek TUI 开发者与社区管理者快速了解当前热点与趋势。祝开发顺利！  

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*