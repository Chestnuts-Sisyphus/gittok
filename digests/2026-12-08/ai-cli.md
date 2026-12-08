# AI CLI 工具社区动态日报 2026-12-08

> 生成时间: 2026-12-08 06:36 UTC | 覆盖工具: 9 个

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

**Claude Code Skills 社区热点报告（截至 2026‑12‑08）**  

---

## 1. 热门 Skills 排行（按社区讨论度/评论活跃度挑选）

| 排名 | PR 编号 & 链接 | 功能概述 | 讨论热点 | 当前状态 |
|------|----------------|----------|----------|----------|
| 1 | **#1742** – <https://github.com/anthropics/skills/pull/1742> | 修复 `mcp-builder` 在 `mcp>=2.0` 中对 `streamable_http_client` 的导入路径及自定义 HTTP 头的配置方式。 | ① 兼容新 MCP 版本；② 自定义 Header 在安全审计中的重要性；③ 需要同步文档示例。 | **OPEN** |
| 2 | **#1298** – <https://github.com/anthropics/skills/pull/1298> | 隔离 Trigger 评估、解决 Windows 子进程管道竞争及运行时错误导致的误报/漏报。 | ① 跨平台（Windows）可靠性；② 触发率评估准确性；③ 对 `skill-creator` 评估框架的影响。 | **OPEN** |
| 3 | **#1245** – <https://github.com/anthropics/skills/pull/1245> | **Notion Spec → Implementation**：把产品/技术规格页面自动拆解为 Notion 任务、验收标准与进度追踪。 | ① 文档到代码的端到端自动化；② 与 Notion API 的权限管理；③ 任务拆分粒度的调优。 | **OPEN** |
| 4 | **#1771** – <https://github.com/anthropics/skills/pull/1771> | **ProofCore Contract Auditor**：对 Solidity / Rust 智能合约进行静态分析，并将审计证明写入 TON 区块链。 | ① Web3 安全需求上升；② 零存储 Merkle 证明的实现细节；③ 合约语言兼容性。 | **OPEN** |
| 5 | **#1703** – <https://github.com/anthropics/skills/pull/1703> | **md2video‑audio**：把 Markdown 文档直接渲染为带真人语音的 MP4 视频（基于 Marp + TTS）。 | ① 多模态交付（文档 → 视频）；② 语音合成质量与版权；③ 资源占用（渲染时间/磁盘）。 | **OPEN** |
| 6 | **#525** – <https://github.com/anthropics/skills/pull/525> | **Pyxel**：为 Python 复古游戏开发提供创建、调试、帧检查等完整工作流。 | ① 教育/娱乐场景的需求；② 对图形帧检测的 API 设计；③ 示例项目的可维护性。 | **OPEN** |
| 7 | **#1980** – <https://github.com/anthropics/skills/pull/1980> | **webapp‑testing**：在 `with_server.py` 中去除 `shell=True`，消除命令注入风险（CWE‑78）。 | ① 安全最佳实践的贯彻；② 对已有测试脚本的兼容性验证。 | **OPEN** |
| 8 | **#1792** – <https://github.com/anthropics/skills/pull/1792> | **docx**：在 `accept_changes.py` 中检测 LibreOffice 超时并验证输出是否真的去除修订痕迹。 | ① 文档合规（审计轨迹）需求；② 超时错误的可观测性。 | **OPEN** |

> **说明**：列表中的 PR 均为 **OPEN**（尚未合并），但因评论、关注度或与关键业务场景（安全、跨平台、文档/代码自动化）关联度高，被视为社区最热议的 Skills。

---

## 2. 社区需求趋势（从 Issues 抽取）

| 需求方向 | 关键 Issue（链接） | 需求核心 |
|----------|-------------------|----------|
| **安全与可信命名空间** | #492 – <https://github.com/anthropics/skills/issues/492> | 防止社区技能冒充官方 `anthropic/` 命名空间，引入信任边界漏洞。 |
| **组织内部技能共享** | #228 – <https://github.com/anthropics/skills/issues/228> | 支持在 Claude .ai 企业组织内直接共享、发现和同步 Skills（无需手动下载/上传）。 |
| **Skill 触发率评估可靠性** | #556 – <https://github.com/anthropics/skills/issues/556>  <br> #1352 – <https://github.com/anthropics/skills/issues/1352> | `run_eval.py` 在并行/大规模评估时几乎不触发 Skills，导致误判。需要更稳健的评估流水线。 |
| **文档/写作质量控制** | #514 – <https://github.com/anthropics/skills/issues/514>  <br> #1487 – <https://github.com/anthropics/skills/issues/1487> | 排版、排版错误、token 泄漏导致上下文窗口耗尽。 |
| **跨平台兼容性（Windows）** | #1120 – <https://github.com/anthropics/skills/issues/1120>  <br> #62 – <https://github.com/anthropics/skills/issues/62> | Windows 环境下的 socket、文件路径、Skill 丢失等问题。 |
| **工作流自动化 & 代码审查** | #1385 – <https://github.com/anthropics/skills/issues/1385>  <br> #1329 – <https://github.com/anthropics/skills/issues/1329> | 质量门（Quality‑Gate）流水线、紧凑记忆（compact‑memory）等新型工作流需求。 |
| **账户/设置可管理性** | #1143 – <https://github.com/anthropics/skills/issues/1143> | 支持在平台内更改登录邮箱，防止因邮箱失效导致的工作空间数据丢失。 |
| **插件/Skill 冲突去重** | #189 – <https://github.com/anthropics/skills/issues/189> | `document-skills` 与 `example-skills` 插件出现重复 Skill，浪费上下文窗口。 |

**趋势概括**：社区最关注 **安全、跨平台可靠性、组织级共享以及高效评估/质量控制** 四大方向。

---

## 3. 高潜力待合并 Skills（评论活跃且技术价值突出的 PR）

| PR 编号 & 链接 | 亮点 | 预计落地时间（依据最近更新时间） |
|----------------|------|-----------------------------------|
| **#1742** – <https://github.com/anthropics/skills/pull/1742> | 解决了 `mcp-builder` 在最新 MCP 版本的兼容性问题，影响所有使用 MCP 进行 API 调度的用户。 | 已在 2026‑10‑08 更新，预计 1‑2 周内合并。 |
| **#1298** – <https://github.com/anthropics/skills/pull/1298> | 大幅提升 Trigger 评估的准确性，尤其在 Windows 环境下的稳定性。 | 最近更新 2026‑09‑16，合并窗口可能在下次发布（2026‑12‑中）。 |
| **#1245** – <https://github.com/anthropics/skills/pull/1245> | 将 Notion 作为需求管理平台接入 Claude Code，开启“规格→实现”自动化新场景。 | 2026‑10‑15 最新更新，已有几位贡献者关注，预计 2027‑01 前合并。 |
| **#1771** – <https://github.com/anthropics/skills/pull/1771> | Web3 安全审计需求强劲，Skill 本身已通过内部安全审查。 | 2026‑09‑16 更新，合并可能随下一次安全‑focused 发行版。 |
| **#1703** – <https://github.com/anthropics/skills/pull/1703> | 多模态交付（Markdown → 视频）是内容生产的热点需求，已完成端到端实现。 | 2026‑09‑15 更新，预计在 2026‑12‑的功能预览中开放。 |
| **#525** – <https://github.com/anthropics/skills/pull/525> | 为教育/游戏开发者提供完整的 Pyxel 工作流，社区已有示例项目。 | 2026‑11‑01 更新，合并可能在 2026‑12‑的“创意”插件集中。 |

> 这些 PR 均已超过 **2 周** 的活跃讨论，且涉及的功能与社区需求（安全、跨平台、自动化）高度吻合，故评为 **高潜力**。

---

## 4. Skills 生态洞察

> **一句话总结**：社区当前最集中的诉求是 **“在保证安全与跨平台可靠性的前提下，提升组织化共享与自动化工作流（尤其是文档‑代码闭环）”，并迫切需要更精准的 Skill 触发评估工具。**

---  

*本报告基于截至 2026‑12‑08 的公开 PR 与 Issue 数据编制，供产品策划、社区运营及贡献者参考。*

---

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

你好！我是专注于 AI 开发工具的技术分析师。基于 2026-12-08 的 GitHub 数据，以下是 **Gemini CLI** 的社区动态日报。

---

### 📅 2026-12-08 Gemini CLI 社区动态日报

#### 1. 今日速览
今日 **Gemini CLI** 社区活跃度极高，发布了两个版本更新：正式版 **v0.72.1**（修复关键补丁）和夜间构建版 **v0.73.0-nightly**（包含 GCP 镜像生命周期管理优化）。社区焦点集中在 **Agent（智能体）的稳定性与安全性**，特别是 Subagent 在达到最大轮次后的恢复机制、浏览器 Agent 的配置覆盖问题以及 Agent 的自我认知能力提升。同时，针对大工具集的 400 错误限制和 AST（抽象语法树）感知工具的探索也引发了广泛关注。

#### 2. 版本发布
*   **v0.72.1 (Patch Release)**
    *   **内容**：通过 cherry-pick 修复了 v0.72.0 版本中的一个关键问题，并创建了 v0.72.1 版本以修复特定缺陷。
    *   **链接**：[GitHub Release](https://github.com/google-gemini/gemini-cli/releases/tag/v0.72.1)
*   **v0.73.0-nightly.20261208.g1de1add13 (Nightly)**
    *   **内容**：主要更新了 GCP（Google Cloud Platform）沙箱镜像的生命周期管理。新发布的容器镜像现在会自动标记为 `update-available`，以便用户识别哪些镜像已被取代。
    *   **链接**：[GitHub Release](https://github.com/google-gemini/gemini-cli/releases/tag/v0.73.0-nightly.20261208.g1de1add13)

#### 3. 社区热点 Issues (Top 10)
社区关注的焦点主要集中在 Agent 的可靠性、配置机制以及安全边界。

1.  **Subagent 在 MAX_TURNS 后的恢复机制** (Issue #22323)
    *   **重要性**：P1 级严重 Bug。当 `codebase_investigator` 子代理达到最大轮次限制时，系统错误地将其状态报告为 "GOAL success"，导致中断被隐藏，严重影响调试体验。
    *   **评论数**：14 👍 2

2.  **Generalist Agent 挂起问题** (Issue #21409)
    *   **重要性**：P1 级严重 Bug。通用 Agent 经常在执行简单操作（如创建文件夹）时无限期挂起，甚至等待一小时，目前建议通过指令禁止其调用子代理来规避。
    *   **评论数**：8 👍 8

3.  **利用 Zero-Dependency OS Sandboxing** (Issue #19873)
    *   **重要性**：P2 级增强提案。旨在让 Gemini 3 模型更好地利用其原生的 Bash 能力，通过零依赖的 OS 沙箱和意图路由来安全地探索代码库，提升效率。
    *   **评论数**：9 👍 1

4.  **AST 感知工具的探索与评估** (Issue #22745, #22746, #22747)
    *   **重要性**：P2/P3 级技术探索。社区正在密集讨论引入 AST（抽象语法树）感知的文件读取和搜索工具，以减少 Token 消耗并更精确地定位代码结构。
    *   **评论数**：7-2

5.  **Browser Agent 忽略配置覆盖** (Issue #22267)
    *   **重要性**：P2 级 Bug。Browser Agent 完全忽略了 `settings.json` 中的 `maxTurns` 等全局配置，可能导致会话失控。
    *   **评论数**：5 👍 0

6.  **Agent 应停止或劝阻破坏性行为** (Issue #22672)
    *   **重要性**：P2 级安全关注。在复杂的 Git 操作中，模型偶尔会使用 `git reset --force` 等危险命令，社区呼吁增强 Agent 的安全意识。
    *   **评论数**：4 👍 1

7.  **~/.gemini/agents 下的 Symlink 认知问题** (Issue #20079)
    *   **重要性**：P2 级 Bug。如果用户使用符号链接创建自定义 Agent，系统无法正确识别该文件。
    *   **评论数**：5 👍 0

8.  **模型在随机位置生成临时脚本** (Issue #23571)
    *   **重要性**：P2 级体验问题。模型在受限执行模式下倾向于在多个目录生成临时脚本，增加了清理工作区的负担。
    *   **评论数**：4 👍 0

9.  **Agent 自我认知与 CLI 标志准确性** (Issue #21432)
    *   **重要性**：P3 级增强。Agent 需要更好地了解自身机制，提供准确的 CLI 标志和热键信息，从而更好地作为专家向导服务用户。
    *   **评论数**：2 👍 0

10. **Subagent 轨迹的可见性** (Issue #22598)
    *   **重要性**：P3 级增强。Subagent 的轨迹虽然被保存，但目前难以通过 `/chat share` 等功能直接查看，不利于评估和调试。
    *   **评论数**：2 👍 1

#### 4. 重要 PR 进展 (Top 10)
开发者们正积极修复核心稳定性问题并优化工具链。

1.  **[PR #30675] Strip PSModulePath for Windows PowerShell ACL checks**
    *   **内容**：修复了从 PowerShell 7 (pwsh) 启动 Gemini CLI 时，Windows ACL 安全检查因环境变量冲突而失败的问题。
    *   **状态**：Open

2.  **[PR #30645] Preserve defaults for null schema sections**
    *   **内容**：修复了当 `settings.json` 中的特定对象字段为 `null` 时，CLI 启动会抛出 `TypeError` 崩溃的问题。
    *   **状态**：Open

3.  **[PR #30674] Bump version to v0.73.0-nightly.20261208**
    *   **内容**：自动化版本更新。
    *   **状态**：Open

4.  **[PR #30672] Omit global npm/npx from default sandbox image**
    *   **内容**：优化了默认沙箱镜像，默认不包含全局 `npm`/`npx`，以减小镜像体积并提高安全性，同时提供明确的 opt-in 选项。
    *   **状态**：Closed

5.  **[PR #30671] Sweep orphaned projects.json tmp files on init**
    *   **内容**：修复了 `gemini --version` 等快速命令执行后，在 `~/.gemini/` 目录下遗留大量零字节临时文件的问题。
    *   **状态**：Open

6.  **[PR #30629] Tag superseded sandbox images with lifecycle tags**
    *   **内容**：在 GCP Artifact Registry 发布新镜像时，自动标记旧镜像为 `update-available`，改善镜像管理体验。
    *   **状态**：Closed

7.  **[PR #30552] Respect active YOLO mode in taint and build file checks**
    *   **内容**：修复了 `YOLO` 模式（免审批模式）在污点和构建文件检查中的行为，确保在信任模式下跳过不必要的确认。
    *   **状态**：Open

8.  **[PR #30551] Preserve shared non-circular references in safeJsonStringify**
    *   **内容**：修复了序列化 JSON 时因全局 WeakSet 未清理导致共享引用（如 OpenTelemetry 指标数据）丢失的问题。
    *   **状态**：Open

9.  **[PR #30590] Add configurable per-tool-call timeout**
    *   **内容**：新增 `tools.callTimeout` 配置项，允许开发者限制单个工具调用的最大执行时间，防止长时间阻塞。
    *   **状态**：Open

10. **[PR #30585] Clear saved Gemini API key on /auth signout**
    *   **内容**：修复了 `/auth signout` 命令只清除 OAuth 凭证但未清除 CLI 本地缓存的 Gemini API Key 的问题。
    *   **状态**：Open

#### 5. 功能需求趋势
从 Issues 和 PR 的分析来看，社区需求主要集中在以下三个方向：

*   **Agent 感知与能力提升**：
    *   **自我认知**：Agent 需要基于运行时数据（而非静态文档）来准确了解自己的 CLI 标志、热键和机制（如 PR #29382, #21432）。
    *   **工具使用效率**：探索 **AST 感知工具** 以减少 Token 消耗，精确读取代码结构（如 PR #19561, Issue #22745）。
*   **安全与稳定性边界**：
    *   **破坏性行为控制**：防止 Agent 在执行 Git 等操作时使用危险的 `--force` 或 `reset` 命令（Issue #22672）。
    *   **工具集限制**：解决当可用工具超过 128 个时出现的 400 错误，优化工具范围过滤（Issue #24246）。
*   **配置与持久化**：
    *   **持久化任务跟踪**：从上下文记忆转向基于文件系统的持久化任务追踪，解决会话中断导致的任务丢失问题（Issue #18836）。

#### 6. 开发者关注点
*   **交互式 Prompt 卡死**：在创建 Vite 等需要交互式输入的项目时，CLI 经常卡在交互提示符处，缺乏自动处理机制（Issue #22465）。
*   **环境配置复杂性**：Windows 用户在配置环境变量（如 `PSModulePath`）时遇到的兼容性问题，以及 `settings.json` 的默认值处理（PR #30645）。
*   **清理与资源管理**：临时目录泄漏和临时脚本在文件系统中随机分布，增加了工作区管理的混乱度（PR #30671, Issue #23571）。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

**GitHub Copilot CLI 社区动态日报**  
*2026‑12‑08*  

---

## 1️⃣ 今日速览  
- **v1.0.123‑2** 正式发布，带来 Windows 沙箱权限回退、增量恢复以及会话日志查看器等关键改进。  
- 社区热点聚焦 **跨端会话同步**、**沙箱/权限配置失效** 与 **免费版 Linux 模型访问受阻** 等核心痛点，相关 Issue 讨论热度最高。  
- 仅有一条 PR（#4770）在本日更新，说明当前开发主要在内部迭代，外部贡献仍待进一步激活。

---

## 2️⃣ 版本发布  

| 版本 | 发布时间 | 关键更新 | 备注 |
|------|----------|----------|------|
| **v1.0.123‑2** | 2026‑12‑08（最近 24 h） | - Windows 主机在组织策略阻止沙箱时，尝试使用更窄权限重新创建沙箱。<br>- 沙箱执行中途被阻止时，可手动补全路径后继续执行，无需重新运行已完成的步骤。<br>- 会话日志查看器（Session Log Viewer）画布可 **加载、检查、配置、选择、导航**。 | 对企业 Windows 环境兼容性提升显著。 |
| **v1.0.123‑1** | 2026‑12‑08 | - 改进 **Session Log Viewer** 交互体验。<br>- 内容过滤阻止回复时，仅显示一次 “模型返回了空内容” 的提示，避免重复。<br>- `pytest` 警告与回溯在压缩 shell 输出中保持独立。 | 小幅 UI/体验优化。 |
| **v1.0.123‑0** | 2026‑12‑08 | - 当技能描述超过 **prompt budget** 时，CLI 会给出警告并指向 `SKILL_CHAR_BUDGET` 配置项。<br>- 新增 **程序化工具调用**（tool calling）选项，默认关闭，需在 `/settings` 中手动开启并重启。 | 为插件生态提供更细粒度的控制。 |
| **v1.0.122** | 2026‑12‑07 | - 组织可在 **allow‑all** 模式下强制使用沙箱，外部工具仍需单独授权。<br>- 在 MCP 配置中加入 `workspaceIndependent: true`，提升本地 MCP 服务器跨工作区的可用性。 | 为企业部署提供更灵活的安全策略。 |

> **链接**：  
> - v1.0.123‑2 → <https://github.com/github/copilot-cli/releases/tag/v1.0.123-2>  
> - v1.0.123‑1 → <https://github.com/github/copilot-cli/releases/tag/v1.0.123-1>  
> - v1.0.123‑0 → <https://github.com/github/copilot-cli/releases/tag/v1.0.123-0>  
> - v1.0.122   → <https://github.com/github/copilot-cli/releases/tag/v1.0.122>

---

## 3️⃣ 社区热点 Issues（精选 10 条）

| # | 标题 & 链接 | 关键原因 | 社区反应 |
|---|------------|----------|----------|
| **4082** | **跨应用会话同步** – <https://github.com/github/copilot-cli/issues/4082> | CLI 与桌面 App 会话互通需求，直接影响跨设备工作流。 | 5 条评论，获 **19** 👍，呼声最高。 |
| **5571** | **GHE.com‑only 登录导致 Updater 失败** – <https://github.com/github/copilot-cli/issues/5571> | 企业版凭证在 Windows 环境下失效，阻断自动更新，危及安全合规。 | 7 条评论，持续跟进中。 |
| **5615** | **sandbox / disabledSkills 配置未生效** – <https://github.com/github/copilot-cli/issues/5615> | 权限控制失效导致潜在安全风险，影响 SDK 与交互式会话。 | 2 条评论，已获 1 👍，开发者关注度上升。 |
| **5651** | **远程 MCP 服务器频繁要求重新登录** – <https://github.com/github/copilot-cli/issues/5651> | OAuth 凭证持久化缺失，导致用户频繁中断工作流。 | 2 条评论，问题已被标记 “needs‑human”。 |
| **5699** | **恢复经典 transcript 作为可选项** – <https://github.com/github/copilot-cli/issues/5699> | 1.0.120 移除的完整推理日志被多数用户视为调试必备。 | 1 条评论，获 **2** 👍，需求明确。 |
| **5586** | **Windows UNC 路径被内容过滤拦截** – <https://github.com/github/copilot-cli/issues/5586> | 1.0.114 回归导致合法网络共享路径不可用，影响企业内部脚本。 | 1 条评论，已标记回归。 |
| **5700** | **免费版 Linux 无模型可用** – <https://github.com/github/copilot-cli/issues/5700> | 免费用户在 Linux 上被策略误拦，限制了 Copilot 的普及。 | 新建 Issue，尚无评论，但潜在影响大。 |
| **5701** | **Scheduled prompts 在 macOS 睡眠后停止** – <https://github.com/github/copilot-cli/issues/5701> | 定时任务是自动化核心，睡眠后失效导致业务中断。 | 0 评论，但已被标记 “bug”。 |
| **5702** | **sessionEnd hook 在 ACP 会话结束时不触发** – <https://github.com/github/copilot-cli/issues/5702> | 清理/日志钩子失效，影响插件开发者的资源回收。 | 新建 Issue，暂无评论。 |
| **5698** | **可选的 PII 检测** – <https://github.com/github/copilot-cli/issues/5698> | 合规与隐私是企业用户的硬性需求，提前过滤个人信息可降低风险。 | 0 评论，但已被多位开发者点星。 |

> 以上 Issue 之所以入选：**影响面广**、**安全合规**、**用户体验** 以及 **社区互动**（评论/点赞）均居前列。

---

## 4️⃣ 重要 PR 进展（本日更新）

| # | 标题 & 链接 | 主要内容 |
|---|------------|----------|
| **4770** | **Document the WebSocket responses opt‑out** – <https://github.com/github/copilot-cli/pull/4770> | 为使用受限网络环境的用户提供 **WebSocket 响应关闭** 的文档说明，帮助快速定位 “400 input item ID does not belong to this connection” 错误的根因。 |

> 目前仅有该 PR 在 24 h 内有活动，说明外部贡献仍在萌芽阶段，后续可期待更多社区 PR。

---

## 5️⃣ 功能需求趋势（从 Issues 中提炼）

| 趋势 | 代表 Issue |
|------|-------------|
| **跨端会话同步** | #4082 |
| **沙箱/权限细粒度控制** | #5615、#5696、#5694 |
| **安全合规（PII、供应链检查）** | #5698、#5694 |
| **Windows 企业策略兼容** | #5571、#5586 |
| **免费/低成本使用体验** | #5700 |
| **自动化与调度可靠性** | #5701、#5702 |
| **可视化调试/日志** | #5699、#4082（日志查看器） |
| **模型接入与多模型支持** | #5690（Gemini 4 Neon 参数问题） |
| **环境变量/敏感信息处理** | #5692 |
| **插件/SDK 兼容性** | #5492（SDK 包名变更） |

> 趋势显示 **安全/合规** 与 **企业级可操作性** 是当前社区的核心关注点，随后是 **跨平台稳定性** 与 **免费用户可达性**。

---

## 6️⃣ 开发者关注点（痛点 & 高频需求）

1. **身份验证与更新失效**  
   - GHE.com 登录、OAuth 凭证失效导致 Updater、远程 MCP 频繁重新登录（#5571、#5651）。  
   - 需要更稳健的凭证缓存与企业 SSO 集成。

2. **沙箱与权限配置不可靠**  
   - `sandbox`、`disabledSkills`、`preToolUse` 参数在运行时未生效（#5615、#5696），影响安全防护。  

3. **Windows 内容过滤回归**  
   - UNC 路径、长文件路径被组织策略误拦，导致脚本执行失败（#5586、#5095）。  

4. **免费版模型可用性受限**  
   - Linux 上的 Free 账户被策略错误阻断模型调用（#5700），限制了入门用户体验。  

5. **自动化调度不可靠**  
   - `cron`/`after` 计划任务在 macOS 睡眠或重启后失效（#5701），破坏 CI/DevOps 流程。  

6. **会话与日志可视化需求**  
   - 用户希望跨 CLI 与 Desktop App 共享会话（#4082）以及恢复完整的 transcript 以便调试（#5699）。  

7. **合规检测**  
   - 对提示/附件进行 PII 检测（#5698）以及对安装包进行供应链安全检查（#5694）被视为企业上线前必备功能。  

8. **插件生态兼容**  
   - SDK 包名改动导致旧插件失效（#5492），需要迁移指南或向后兼容层。

> **建议方向**：在下一轮发布中优先修复 **身份验证/凭证持久化**、**沙箱权限生效** 与 **Windows 内容过滤回归**，并在文档中明确 **跨端会话同步** 与 **PII 检测** 的配置方式，以提升企业用户信任度并鼓励社区贡献。  

---  

**温馨提示**：以上信息均基于公开的 GitHub 数据，若有最新进展请及时关注官方 Release 与 Issue 页面。祝您使用 Copilot CLI 顺利 🚀.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报 (2026-12-08)

## 1. 今日速览
今日 Pi 社区活跃度较高，主要集中在修复 Windows 环境下的进程管理问题、性能优化以及 MCP (Model Context Protocol) 相关的集成改进。值得注意的是，针对 Windows 下 MCP 服务器僵尸进程清理的修复以及 JSON 模式下的退出码规范是今日最受关注的修复项。此外，多个关于会话文件并发处理和性能瓶颈的长期 Issue 依然在活跃讨论中。

## 2. 版本发布
**无新版本发布** (过去24小时无 Releases)。

## 3. 社区热点 Issues (Top 10)

**#10256 - [bug] Windows mintty 终端颜色查询泄漏与编辑器误开**
*   **重要性**: 高 - 影响所有使用 Windows mintty 或 ConPTY 的用户，属于核心交互体验问题。
*   **状态**: [CLOSED]
*   **摘要**: 在 0.99.x 版本中，启动时自动打开外部编辑器，且终端颜色查询结果 (`;0;rgb:...`) 混入提示词中，导致主题失效。该问题在 0.87.1 中正常，但在 Windows Terminal 外的终端中重现。
*   **链接**: [GitHub Issue #10256](https://github.com/earendil-works/pi/issues/10256)

**#10956 - [bug] cacheWarming "idle" 模式下暖机失效**
*   **重要性**: 高 - 影响长对话中的上下文管理和缓存性能。
*   **状态**: [OPEN]
*   **摘要**: 在 `cacheWarming: "idle"` 模式下，`continuationProbability` 永远为 1，从未降为 0.15。这导致会话在稳定后显示 "Inactive"，无法触发缓存预热决策。
*   **链接**: [GitHub Issue #10956](https://github.com/earendil-works/pi/issues/10956)

**#12887 - [bug] Windows 工具执行时出现重复的 ENAMETOOLONG 异常**
*   **重要性**: 中高 - 影响在 Windows 上使用 PowerShell 等工具时的稳定性。
*   **状态**: [CLOSED]
*   **摘要**: 在文件同步任务中，Pi 遇到两次 `spawn ENAMETOOLONG` 异常。这些异常出现在 `codemode` 调用 PowerShell 之后，但在导出的会话记录中找不到对应的工具结果。
*   **链接**: [GitHub Issue #12887](https://github.com/earendil-works/pi/issues/12887)

**#12749 - [bug] Windows 上 MCP stdio 服务器僵尸进程无法清理**
*   **重要性**: 中高 - 影响资源管理和系统稳定性。
*   **状态**: [OPEN]
*   **摘要**: 当 Pi 主程序被强制关闭时，启动的 stdio MCP 服务器及其子进程在 Windows 上无法被回收。`close()` 方法在强制关闭时未运行，且 `killProcessTree` 在特定目录下失效。
*   **链接**: [GitHub Issue #12749](https://github.com/earendil-works/pi/issues/12749)

**#12242 - [bug] Compaction 总结文本持续增长 (17k -> 164k)**
*   **重要性**: 中 - 影响长会话的性能和存储。
*   **状态**: [OPEN]
*   **摘要**: 在一次长会话中，经过九次压缩后，总结文本从 17k 字符激增至 164k 字符。第九次压缩耗时 588 秒，消耗 75k 输出 token。更新提示词要求 "保留所有信息"，但似乎导致了无限膨胀。
*   **链接**: [GitHub Issue #12242](https://github.com/earendil-works/pi/issues/12242)

**#12483 - [bug] 自动压缩失败导致无限重试**
*   **重要性**: 中 - 影响长时间运行会话的可用性。
*   **状态**: [OPEN]
*   **摘要**: 遇到模型输出限制 (128k) 导致的自动压缩失败后，系统会继续正常工作并立即触发下一次压缩，形成无限循环，直到手动停止。
*   **链接**: [GitHub Issue #12483](https://github.com/earendil-works/pi/issues/12483)

**#12912 - [untriaged] JWT 解码使用原生 `atob()` 处理 UTF-8**
*   **重要性**: 中 - 安全与兼容性隐患。
*   **状态**: [CLOSED]
*   **摘要**: 两个 JWT 辅助函数直接使用原生 `atob()` 解码 Base64URL 编码的 UTF-8 载荷，可能导致解码失败或产生乱码，尤其是在处理非 ASCII 字符时。
*   **链接**: [GitHub Issue #12912](https://github.com/earendil-works/pi/issues/12912)

**#12899 - [untriaged] 长会话打字延迟严重**
*   **重要性**: 中 - 用户体验关键指标。
*   **状态**: [CLOSED]
*   **摘要**: 在拥有 226k 条目 (428MB) 的会话中，每次按键导致主线程 CPU 消耗约 314ms。问题根源在于 Footer 组件在每次渲染时重新计算上下文使用情况和总使用量。
*   **链接**: [GitHub Issue #12899](https://github.com/earendil-works/pi/issues/12899)

**#12889 - [untriaged] 主题切换后旧的状态消息显示错误文本**
*   **重要性**: 中 - UI 显示逻辑缺陷。
*   **状态**: [CLOSED]
*   **摘要**: 切换主题后，旧的灰色（信息）状态消息会显示最新一条灰色消息的文本，而黄色警告保持正常。这可能导致用户看到过时或错误的信息。
*   **链接**: [GitHub Issue #12889](https://github.com/earendil-works/pi/issues/12889)

**#12208 - [bug] JSON 模式在 Agent 错误后仍成功退出**
*   **重要性**: 中 - CLI 行为一致性。
*   **状态**: [OPEN]
*   **摘要**: 当助手消息的 `stopReason` 为 "error" 时，`pi --mode json` 退出码为 0（成功），而文本模式为 1。开发者期望 JSON 模式在遇到错误时也返回非零退出码。
*   **链接**: [GitHub Issue #12208](https://github.com/earendil-works/pi/issues/12208)

## 4. 重要 PR 进展 (Top 10)

**PR #12908 - fix(coding-agent): JSON 模式下失败时返回非零退出码**
*   **状态**: [CLOSED]
*   **摘要**: 修复了当 JSON 模式下出现 Agent 错误时，程序错误地返回退出码 0 的问题，与文本模式保持一致。
*   **链接**: [GitHub PR #12908](https://github.com/earendil-works/pi/pull/12908)

**PR #12903 - fix(coding-agent): 从 LLAMA_BASE_URL 刷新 llama.cpp 目录**
*   **状态**: [CLOSED]
*   **摘要**: 修复了内置 llama.cpp 提供商的配置冲突问题。当使用环境变量 `LLAMA_BASE_URL` 而非 `/login` 时，Hook 读取逻辑不一致，导致目录刷新失败。
*   **链接**: [GitHub PR #12903](https://github.com/earendil-works/pi/pull/12903)

**PR #12909 - [untriaged] 消息级工具调用上限 + 退化循环检测**
*   **状态**: [CLOSED]
*   **摘要**: 增加硬性限制，防止单条助手消息中产生过多的垃圾工具调用（如报告中的 ~1000 次 bash 调用），并添加退化循环检测机制。
*   **链接**: [GitHub PR #12909](https://github.com/earendil-works/pi/pull/12909)

**PR #12911 - [untriaged] 为浏览器和 Worker 导出纯会话辅助函数**
*   **状态**: [CLOSED]
*   **摘要**: 请求从 `session-manager.ts` 导出纯函数入口点，使 `@earendil-works/pi-coding-agent` 能在浏览器和 Web Worker 环境中使用。
*   **链接**: [GitHub PR #12911](https://github.com/earendil-works/pi/pull/12911)

**PR #12905 - [untriaged] 修复使用 CRLF 的自定义技能无法注册**
*   **状态**: [CLOSED]
*   **摘要**: 修复了在 Windows 上使用 CRLF 换行符创建的自定义技能，在 Pi 启动诊断时报 "description is required" 错误的问题。
*   **链接**: [GitHub PR #12905](https://github.com/earendil-works/pi/pull/12905)

**PR #12912 - [untriaged] 修复 JWT 解码的 UTF-8 兼容性**
*   **状态**: [CLOSED]
*   **摘要**: 修复了 `decodeJwt` 和 `extractAccountId` 函数使用原生 `atob()` 导致的 UTF-8 解码问题。
*   **链接**: [GitHub PR #12912](https://github.com/earendil-works/pi/pull/12912)

**PR #12910 - [untriaged] RPC 客户端无法匹配工具调用对话框**
*   **状态**: [CLOSED]
*   **摘要**: 增加信息传递，使 RPC 客户端能够了解 `blockedKind` 等待的具体内容，从而将权限请求与具体的工具调用关联起来。
*   **链接**: [GitHub PR #12910](https://github.com/earendil-works/pi/pull/12910)

**PR #12904 - [untriaged] 按需加载 highlight.js 和 mermaid**
*   **状态**: [CLOSED]
*   **摘要**: 将 `highlight.js` 和 `lovely-mermaid` 的加载从启动时改为按需加载，并优化了 Markdown 转换器以跳过不含 mermaid 代码的文本，减少启动时间和内存占用。
*   **链接**: [GitHub PR #12904](https://github.com/earendil-works/pi/pull/12904)

**PR #12901 - [untriaged] 修复基于 Azure 的 MCP 认证刷新流程**
*   **状态**: [CLOSED]
*   **摘要**: 修复了与 Azure 认证相关的 MCP 支持问题，此前该问题已被上游 SDK 修复，此 PR 确保集成正确。
*   **链接**: [GitHub PR #12901](https://github.com/earendil-works/pi/pull/12901)

**PR #12907 - [untriaged] 优化 worker bundle 构建速度**
*   **状态**: [CLOSED]
*   **摘要**: 修复了 worker bundle 构建速度异常变慢的问题，原因是工作进程的运行目录（macOS /tmp）积累了过多文件，导致打包器扫描变慢。
*   **链接**: [GitHub PR #12907](https://github.com/earendil-works/pi/pull/12907)

## 5. 功能需求趋势

从今日的数据来看，社区关注点集中在以下几个方向：

1.  **Windows 环境稳定性与进程管理**: 多个 Issue 和 PR 专门针对 Windows 下的僵尸进程清理 (`#12749`), `ENAMETOOLONG` 异常 (`#12887`) 以及 bash 命令树形进程杀除 (`#11854`)。这表明 Windows 作为主要桌面平台，其底层进程和工具调用机制仍需大量打磨。
2.  **性能优化与长会话体验**: `#12899` (打字延迟) 和 `#12242` (Compaction 文本膨胀) 是社区长期反馈的痛点。开发者正在寻求通过代码重构（如按需加载、优化渲染逻辑）来提升长会话的流畅度。
3.  **MCP (Model Context Protocol) 深度集成**: 无论是修复认证 (`#12901`)、工具加载 (`#12888`) 还是僵尸进程清理，都显示出社区对 MCP 的依赖度日益增加，且需要更健壮的底层支持。
4.  **外部工具与系统交互**: 社区需求扩展到了如何更好地与系统原生工具（如 PowerShell）交互，以及如何规范 CLI 工具的退出码行为（`#12208`）。

## 6. 开发者关注点

*   **进程隔离与清理**: 在多进程或长时间运行的会话中，如何确保外部工具和 MCP 服务器的进程被正确回收是首要关注点。
*   **数据完整性**: 长会话中的数据一致性（如 `#12266` 提到的会话分叉问题）和错误处理（如 `#12483` 的无限重试）是开发者最担心的稳定性问题。
*   **跨平台兼容性**: Windows 特有的终端行为（mintty, ConPTY）和文件系统限制（路径长度）导致了大量特定的 bug 反馈。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期**: 2026-12-08  
**分析师**: AI 开发工具技术分析师

---

## 1. 今日速览
今日 Qwen Code 社区发布 v0.29.6 版本，重点修复了扩展子代理的 `maxTurns` 限制机制。社区活跃度极高，CI 测试失败问题依然占据主要位置，主要集中在 E2E 测试和托管代理稳定性上。开发者正积极跟进性能优化（如会话导出、SQL 热路径优化）和跨客户端同步的修复。

---

## 2. 版本发布
### **v0.29.6**
*   **更新内容**:
    *   **核心功能**: 扩展子代理现在可以声明编译时验证的 `maxTurns` 限制，并作为每回合模型轮次上限执行。
    *   **托管代理可靠性**: 修复了托管 Harness 中死会话持有者立即关闭排队提示的问题。
    *   **SDK 更新**: TypeScript SDK (v0.1.47) 捆绑了 CLI v0.29.6。
    *   **桌面端**: 发布 Qwen Code Desktop v0.29.6。
*   **下载链接**: [GitHub Release](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.6)

---

## 3. 社区热点 Issues

1.  **[OPEN] Main CI failed: E2E Tests — no test identified (#18342)**
    *   **重要性**: 🔴 **最高优先级**。CI 构建失败，且最新测试未完成，可能阻塞后续开发。
    *   **反应**: 评论数高达 **243**，是今日最活跃的 Issue。
    *   [查看详情](https://github.com/QwenLM/qwen-code/issues/18342)

2.  **[OPEN] Main CI failed: Managed Agent gate (#18258)**
    *   **重要性**: 🔴 **高优先级**。托管代理的 MySQL 8.4 环境测试持续失败。
    *   **反应**: 评论数 **220**，涉及 Java Full SDK 测试。
    *   [查看详情](https://github.com/QwenLM/qwen-code/issues/18258)

3.  **[OPEN] proposal: stop losing settled Hosted Turns (#19232)**
    *   **重要性**: 🟡 **性能优化**。追踪了托管代理会话分发积压和已接受但未处理的回合问题。
    *   **反应**: 评论数 **26**，由核心贡献者 doudouOUC 提出。
    *   [查看详情](https://github.com/QwenLM/qwen-code/issues/19232)

4.  **[OPEN] Desktop AppImage: gray window on current Mesa (#18486)**
    *   **重要性**: 🟡 **桌面端体验**。Linux 下 AppImage 窗口渲染问题影响用户使用。
    *   **反应**: 评论数 **5**，涉及 `libwayland-client` 版本兼容性。
    *   [查看详情](https://github.com/QwenLM/qwen-code/issues/18486)

5.  **[OPEN] OpenAI-compatible providers backed by vLLM: every request 400s (#14112)**
    *   **重要性**: 🟡 **兼容性**。vLLM 后端集成时工具定义序列化问题。
    *   **反应**: 评论数 **5**，影响 DeepSeek/GLM 模型调用。
    *   [查看详情](https://github.com/QwenLM/qwen-code/issues/14112)

6.  **[OPEN] Cross-client workspace slug mismatch (#19380)**
    *   **重要性**: 🟡 **集成体验**。VSCode 扩展与 Desktop 客户端之间会话存储路径不一致。
    *   **反应**: 评论数 **5**，导致会话在不同客户端间不可见。
    *   [查看详情](https://github.com/QwenLM/qwen-code/issues/19380)

7.  **[OPEN] perf(serve): eliminate active-workspace session catalog cache thrashing (#19442)**
    *   **重要性**: 🟡 **性能瓶颈**。针对大型工作区（6000+文件）会话列表查询导致的延迟问题。
    *   **反应**: 评论数 **3**，由核心开发者 wenshao 提出修复方案。
    *   [查看详情](https://github.com/QwenLM/qwen-code/issues/19442)

8.  **[OPEN] Desktop auto-update stuck at 0.28.4 (#19312)**
    *   **重要性**: 🟡 **安装与更新**。桌面端自动更新失败，用户无法升级到 0.29.x。
    *   **反应**: 评论数 **4**，OSS 镜像同步问题。
    *   [查看详情](https://github.com/QwenLM/qwen-code/issues/19312)

9.  **[OPEN] Chinese punctuation requires two keypresses on Windows (#16430)**
    *   **重要性**: 🟢 **UI/UX**。Windows 下中文输入法打字体验问题。
    *   **反应**: 评论数 **3**，历史遗留问题。
    *   [查看详情](https://github.com/QwenLM/qwen-code/issues/16430)

10. **[OPEN] Nightly CodeQL scan did not finish (#18408)**
    *   **重要性**: 🟢 **安全扫描**。代码质量扫描任务失败，影响安全面板更新。
    *   **反应**: 评论数 **12**。
    *   [查看详情](https://github.com/QwenLM/qwen-code/issues/18408)

---

## 4. 重要 PR 进展

1.  **[OPEN] fix(serve): bound permission waits on unattached sub-sessions (#19257)**
    *   **内容**: 修复了非人为触发的子会话权限请求可能无限等待的问题，引入了可配置的超时机制。
    *   [查看详情](https://github.com/QwenLM/qwen-code/pull/19257)

2.  **[OPEN] feat(extensions): support single-store multi-version workspace extensions (#18526)**
    *   **内容**: 允许不同工作区安装同一扩展的不同版本，全局安装与工作区版本隔离。
    *   [查看详情](https://github.com/QwenLM/qwen-code/pull/18526)

3.  **[OPEN] fix(core,cli): isolate shared-process environment across concurrent daemon sessions (#19453)**
    *   **内容**: 修复了多会话并发运行时环境状态污染的问题，确保 `session-id` 等环境变量隔离。
    *   [查看详情](https://github.com/QwenLM/qwen-code/pull/19453)

4.  **[OPEN] fix(acp-bridge,web-shell,sdk): isolate persisted approval-mode changes per session (#19451)**
    *   **内容**: 修复了会话级别的权限模式持久化变更在共享工作区中互相覆盖的问题。
    *   [查看详情](https://github.com/QwenLM/qwen-code/pull/19451)

5.  **[OPEN] feat(ask-user): add structured recommended option field and complete CLI i18n (#19426)**
    *   **内容**: 改进 CLI 交互式提问的国际化支持，引入结构化的“推荐”选项字段。
    *   [查看详情](https://github.com/QwenLM/qwen-code/pull/19426)

6.  **[OPEN] perf(serve): eliminate active-workspace session catalog cache thrashing and sync directory stats (#19458)**
    *   **内容**: 大幅优化会话目录缓存，消除同步目录统计导致的延迟和资源浪费。
    *   [查看详情](https://github.com/QwenLM/qwen-code/pull/19458)

7.  **[OPEN] fix(core): address post-merge review notes on session titling (#19489)**
    *   **内容**: 修复会话标题生成逻辑，特别是针对投影会话的标题锚定问题。
    *   [查看详情](https://github.com/QwenLM/qwen-code/pull/19489)

8.  **[OPEN] feat(release): host export transcript renderer on Aliyun OSS (#19469)**
    *   **内容**: 将导出的聊天记录 HTML 渲染器迁移至阿里云 OSS，提升全球访问速度和缓存效率。
    *   [查看详情](https://github.com/QwenLM/qwen-code/pull/19469)

9.  **[OPEN] feat(managed-agent): enforce maxTurns for extension subagents (#19280)**
    *   **内容**: 实现了 v0.29.6 的核心功能，对扩展子代理的轮次进行编译时验证和运行时限制。
    *   [查看详情](https://github.com/QwenLM/qwen-code/pull/19280)

10. **[OPEN] test(core): pin per-path discovery stat count on failure and correct coverage claims (#19479)**
    *   **内容**: 修复了发现统计测试中的覆盖率误报问题，增强测试的健壮性。
    *   [查看详情](https://github.com/QwenLM/qwen-code/pull/19479)

---

## 5. 功能需求趋势

1.  **性能优化 (Performance)**
    *   **热点**: 会话导出阻塞、SQL 热路径查询、目录统计开销、会话列表缓存抖动。
    *   **趋势**: 社区高度关注系统在大规模工作区下的响应速度和资源占用，特别是 `serve` 守护进程和托管代理的稳定性。

2.  **跨客户端集成 (Cross-Client Integration)**
    *   **热点**: VSCode 扩展与 Desktop 之间的会话同步、工作区 Slug 不匹配。
    *   **趋势**: 用户希望在多 IDE 环境中无缝切换，数据存储机制的一致性是当前集成体验的主要阻碍。

3.  **扩展系统 (Extensions)**
    *   **热点**: 扩展版本管理、多版本工作区存储、权限隔离。
    *   **趋势**: 支持更复杂的扩展生态，允许不同项目使用不同版本的同一插件，且互不干扰。

4.  **兼容性增强 (Compatibility)**
    *   **热点**: Linux Mesa 图形驱动、vLLM 后端支持、桌面端自动更新。
    *   **趋势**: 试图覆盖更广泛的操作系统和 LLM 后端，提升桌面客户端的易用性。

---

## 6. 开发者关注点

*   **CI/CD 稳定性**: 连续的 CI 测试失败（特别是 E2E 和 Java Full SDK 测试）是开发者最大的痛点，严重影响了合并代码的信心。
*   **桌面端体验**: Windows 中文输入法、Linux 窗口渲染、自动更新卡顿等问题在桌面用户中反馈较多，影响产品口碑。
*   **资源管理**: 针对大文件项目的内存占用和 CPU 占用（如 903MB RSS 突增）有明确的性能优化需求。
*   **架构重构**: 社区开始讨论将 `qwen serve` 拆分为独立包，以降低 CLI 包的复杂度和耦合度。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

**DeepSeek TUI 社区动态日报 – 2026‑12‑08**  

---

## 1. 今日速览
- 过去 24 小时内社区没有发布新版本。  
- 仅有三条健康报告类 Issue（#7583、#7738、#7737）和一条文档改进 PR（#7740）更新，关注点主要集中在代码库健康、CI 阻塞以及中文术语统一。  

---

## 2. 版本发布
> **暂无**（过去 24 小时未检测到任何 Release）。

---

## 3. 社区热点 Issues（全部 3 条）

| 编号 | 标题 | 关键点 | 社区反应 / 影响 | 链接 |
|------|------|--------|----------------|------|
| #7583 | **health digest 2026‑11‑30** *(CLOSED)* | 周报显示 `main` 分支的 Rust 构建持续失败，需要尽快定位并修复。 | 仅 1 条评论，说明问题已被记录但尚未解决。 | https://github.com/codewhale-hq/Codewhale/issues/7583 |
| #7738 | **health digest 2026‑12‑07** *(OPEN)* | 本周 CI 被 `serde_json` 安全 Advisory 阻塞，建议升级依赖并恢复流水线。 | 仍未关闭，表明 CI 停滞已影响开发者的提交节奏。 | https://github.com/codewhale-hq/Codewhale/issues/7738 |
| #7737 | **security sweep 2026‑12‑07** *(OPEN)* | 每日安全扫描未发现需立即处理的漏洞，但报告了 CodeQL 警报读取失败的情况。 | 无评论，说明社区暂未介入；但提醒需检查安全扫描配置。 | https://github.com/codewhale-hq/Codewhale/issues/7737 |

*说明：由于本次时间窗口内仅有上述 3 条 Issue，已全部列出，未能满足“10 条”需求。*

---

## 4. 重要 PR 进展（唯一 PR）

| 编号 | 标题 | 目的/内容 | 当前状态 | 链接 |
|------|------|-----------|----------|------|
| #7740 | **docs(zh_hans): unify split terminology and extend the glossary** | 对简体中文文档中的术语进行统一，消除同一英文词对应多个中文译法的混乱；同步并扩展术语表。 | OPEN（2026‑12‑08 创建） | https://github.com/codewhale-hq/Codewhale/pull/7740 |

*说明：本日报仅检测到 1 条 PR，已完整展示。*

---

## 5. 功能需求趋势（基于当前 Issues）

1. **CI 健康与依赖安全**  
   - 两条健康报告均指向 CI 阻塞（Rust 构建失败、serde_json 安全 Advisory），显示社区急需提升持续集成的可靠性与依赖升级自动化。  

2. **代码安全可视化**  
   - Nightly security sweep（#7737）虽未产生具体警报，但提示 CodeQL 报告读取异常，暗示对安全扫描结果的可访问性有需求。  

3. **文档一致性**  
   - PR #7740 体现出对多语言文档（尤其是中文）的统一和可维护性关注，说明社区对使用门槛的降低仍在持续推进。  

---

## 6. 开发者关注点

| 痛点 | 说明 |
|------|------|
| **CI 持续失败** | Rust 构建长期不成功导致开发者无法提交或合并代码，需快速定位根因并提供修复方案。 |
| **依赖安全阻塞** | `serde_json` 的安全 Advisory 直接阻断流水线，表明自动化安全升级机制仍不完善。 |
| **安全扫描可读性** | CodeQL 报告读取失败让安全团队难以评估风险，亟需改进扫描结果的呈现与权限配置。 |
| **文档术语不统一** | 中文文档中同一概念出现多种译法，影响新手上手和跨语言协作，需要统一术语库并保持同步。 |

---

> **温馨提示**：本日报基于 GitHub 仓库 `Hmbown/DeepSeek‑TUI`（实际为 `codewhale-hq/Codewhale`）过去 24 小时的公开数据生成。若后续有新 Release、Issue 或 PR，请及时关注官方仓库动态。

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*