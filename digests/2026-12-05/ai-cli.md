# AI CLI 工具社区动态日报 2026-12-05

> 生成时间: 2026-12-05 02:09 UTC | 覆盖工具: 9 个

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

**Claude Code Skills 社区热点报告（截至 2026‑12‑05）**  

---

## 1. 热门 Skills 排行（评论/关注度最高的 5‑8 条 PR）

| 排名 | PR 编号 | Skill 名称 | 功能概述 | 社区讨论热点 | 当前状态 |
|------|--------|------------|----------|--------------|----------|
| 1 | **#1245** | **notion‑spec‑to‑implementation** | 将 Notion 中的产品/技术规格自动拆解为可执行的实现任务、验收标准以及进度追踪。 | • 能否直接写入 Notion 页面？<br>• 对大型规范（数千行）分块处理的性能表现。 | Open |
| 2 | **#1703** | **md2video‑audio** | 零成本将 Markdown 文档转为带真人语音解说的 MP4 视频（Marp 幻灯 + TTS）。 | • 声音质量、语言支持（多语种）<br>• 视频大小与 Claude Code 交互的 token 限制。 | Open |
| 3 | **#525** | **pyxel** | 为 Python Pyxel 库提供完整的 Retro‑Game 开发、调试、帧检视与状态断言能力。 | • 如何在无 UI 环境下捕获帧？<br>• 兼容不同 Pyxel 版本的迁移指南。 | Open |
| 4 | **#514** | **document‑typography** | 检测并修正 AI 生成文档中的排版缺陷（孤行、寡行、编号错位等）。 | • 与现有 `document‑skills` 的重复度<br>• 是否提供自动修正或仅报告。 | Open |
| 5 | **#1771** | **proofcore‑contract‑auditor** | 静态分析 Solidity / Rust 智能合约，生成零存储 Merkle 证明并锚定至 TON 公链。 | • 安全审计准确率、链上证明费用<br>• 与其他链（Ethereum、Arbitrum）兼容性。 | Open |
| 6 | **#1742** | **mcp‑builder (streamable_http_client) 修复** | 兼容 MCP ≥ 2.0，支持自定义 HTTP 头与新模块路径。 | • 对已有 MCP 工作流的向后兼容性<br>• 是否需要在 Skill 中显式声明依赖。 | Open |
| 7 | **#1298** | **skill‑creator：隔离 trigger eval & Windows 适配** | 改进触发评估的可靠性，解决 Windows 子进程管道竞争与运行时错误。 | • Windows 用户的使用门槛<br>• 对并行评估的性能提升。 | Open |
| 8 | **#1681** | **skill‑creator：直接执行 package_skill.py** | 解决 `ModuleNotFoundError`，更新 CLI 帮助与路径引用。 | • 本地调试流程是否更流畅<br>• 对 CI/CD 自动打包的影响。 | Open |

> **注**：上述 PR 均标记为 **Open**（截至 2026‑12‑05），但评论/关注度在社区中居前，表明需求强烈。

---

## 2. 社区需求趋势（从 Issues 提炼的热门方向）

| 需求方向 | 关键 Issue（编号 / 链接） | 需求简述 |
|----------|--------------------------|----------|
| **安全信任边界** | #492 – *Community skills distributed under anthropic/ namespace enable trust boundary abuse* → <https://github.com/anthropics/skills/issues/492> | 防止社区技能冒充官方技能，需命名空间隔离或签名机制。 |
| **组织内技能共享** | #228 – *Enable org‑wide skill sharing in Claude.ai* → <https://github.com/anthropics/skills/issues/228> | 支持组织级库/链接，省去手动上传/下载 .skill 文件。 |
| **评估/触发可靠性** | #556 – *run_eval.py: claude -p never triggers skills/commands* → <https://github.com/anthropics/skills/issues/556> <br>#1352 – *run_eval.py parallel workers cross‑match skill UUIDs* → <https://github.com/anthropics/skills/issues/1352> | 评估脚本的触发率异常低，需要修复并提供更可靠的 CI 检测。 |
| **持久记忆/上下文压缩** | #1329 – *compact‑memory (symbolic notation for compact agent state)* → <https://github.com/anthropics/skills/issues/1329> | 为长时运行的 Agent 提供紧凑的记忆表示，降低上下文消耗。 |
| **文档质量与一致性** | #514 (Skill) 与 #189 – *duplicate document‑skills & example‑skills* → <https://github.com/anthropics/skills/issues/189> | 防止技能重复、提升排版与语义一致性检查。 |
| **多模态/媒体生成** | #1703（Skill） & #1245（Skill） | 期待更多 “从文本到多媒体” 的自动化（视频、音频、图像）能力。 |
| **企业级工作流自动化** | #1615 – *scnet‑hpc* (Skill) <br>#1771 – *proofcore‑contract‑auditor* (Skill) | 需要面向 HPC、区块链、CI/CD 等专业场景的原生 Skill。 |
| **平台可用性/账户管理** | #1143 – *Change account email address* → <https://github.com/anthropics/skills/issues/1143> | 与竞争平台对齐，提供基础账号维护功能。 |

**总体趋势**：社区最迫切希望提升 **安全可信、组织协作、评估可靠性**，同时渴求 **更丰富的自动化工作流（文档→代码、文档→媒体、专业运维）**。

---

## 3. 高潜力待合并 Skills（评论活跃且仍是 Open）

| PR 编号 | Skill | 关键价值 | 主要讨论点 | 预计落地时间 |
|--------|-------|----------|------------|---------------|
| **#1245** | notion‑spec‑to‑implementation | 将业务需求直接转化为可执行任务，缩短需求到实现的周期。 | 与 Notion API 速率限制、任务分块策略。 | 1‑2 个月（已进入代码审查阶段） |
| **#1703** | md2video‑audio | 一键生成带语音解说的教学/汇报视频。 | 多语言 TTS、输出体积控制。 | 1‑2 个月 |
| **#525** | pyxel | 为游戏开发者提供完整的调试/验证框架。 | Headless 渲染、跨平台依赖。 | 2‑3 个月 |
| **#514** | document‑typography | 自动检测排版缺陷，提高文档可读性。 | 与 `document‑skills` 的合并策略。 | 1‑2 个月 |
| **#1771** | proofcore‑contract‑auditor | 区块链智能合约安全审计 + 链上证明。 | 费用模型、跨链兼容。 | 2‑3 个月 |
| **#1742** | mcp‑builder（streamable_http_client） | 兼容最新 MCP，支持自定义 HTTP 头。 | 向后兼容、文档更新。 | 1 个月 |
| **#1298** | skill‑creator（trigger eval & Windows） | 稳定评估触发逻辑，解决 Windows 子进程问题。 | 并行评估性能基准。 | 1‑2 个月 |
| **#1681** | skill‑creator（直接执行 package_skill.py） | 简化本地打包调试流程。 | CI 脚本更新。 | 1 个月 |

> 这些 PR 在 Issue / PR 评论中均出现 **10+ 条讨论**，且多数已提交单元测试或文档，具备 **近期合并** 的潜力。

---

## 4. Skills 生态洞察

> **一句话总结**：*社区正集中力量构建「安全可信、组织协作」的基础设施，同时急需将业务需求、文档与多媒体自动化地转化为可执行的 Claude Code Skill*。

---  

*报告基于 GitHub 上截至 2026‑12‑05 的 Pull Request 与 Issue 数据编撰，供内部产品规划与社区运营参考。*

---

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报

**日期**: 2026-12-05  
**分析师**: AI 开发工具技术分析师

---

## 1. 今日速览
今日 OpenAI Codex 仓库发布了 **rust-v0.176.0-alpha.13** 及多个预发布版本，主要集中在 CLI 和桌面应用（MSIX）的稳定性和性能优化。社区反馈依然集中在 **Windows 平台**上的沙箱泄漏、会话连接丢失以及桌面应用 UI/UX 的交互问题，其中关于 "Quick relaunch" 和权限选择器的 Bug 热度最高。

---

## 2. 版本发布
**最新 Release**: `rust-v0.176.0-alpha.13`
*   **发布状态**: 24小时内发布，为预发布版本。
*   **更新摘要**: 虽然具体的 Release Notes 未在数据中详细列出，但该版本紧随多个 Alpha 版本（alpha.4 - alpha.13），表明 Codex CLI 正在快速迭代，可能涉及 Rust 核心库的修复或功能补丁。

---

## 3. 社区热点 Issues
**#62722 [Windows] Quick relaunch fails with “Connection for host ID local not found”** (38 评论)
*   **重要性**: 🔴 **严重**。这是 Windows 用户最频繁遇到的崩溃场景，涉及应用启动时的核心连接服务失败。
*   **社区反应**: 10 个点赞，说明问题影响面广。
*   **详情**: 用户在使用 Microsoft Store 包版本（26.1117）时，应用在退出后重启时常报错，提示找不到本地主机 ID。

**#62975 [Windows] Permissions selector disappears after sending first message** (37 评论)
*   **重要性**: 🔴 **严重**。影响 ChatGPT Work 模式的核心交互流程，导致会话被限制。
*   **社区反应**: 15 个点赞，反馈非常活跃。
*   **详情**: 用户报告在发送第一条消息后，Work 设置中的权限选择器消失，导致无法切换本地/云端模式，会话被锁定。

**#34061 [CLI] Insane Codex Disk Usage from Subagents** (25 评论)
*   **重要性**: 🟡 **性能**。影响开发效率，特别是使用复杂子代理时。
*   **详情**: 用户反馈在使用 gpt-5.6 模型时，子代理会导致磁盘使用量激增，可能引发存储空间不足或性能下降。

**#35940 [Windows] Codex sandbox leaks one logon session per invocation** (23 评论)
*   **重要性**: 🔴 **安全/稳定性**。严重的资源泄漏问题，可能导致 Windows 登录会话膨胀。
*   **详情**: Windows 环境下，每次调用 `codex sandbox` 都会创建一个新的交互式登录会话，如果不重启，系统资源会被耗尽。

**#63642 [Windows] Stale Computer Use UUIDs in executor-plugin snapshots** (20 评论)
*   **重要性**: 🟡 **功能**。涉及 Computer Use（计算机使用）功能的稳定性。
*   **详情**: 桌面重启后，旧的 Computer Use 原生管道 UUID 仍保留在快照中，导致新会话无法正常工作。

---

## 4. 重要 PR 进展
**PR #65815**: Let app-server clients choose a web search backend per thread (已合并)
*   **内容**: 引入 `useSearchMcp` 参数，允许用户在线程级别选择使用 Search MCP 或原生网络搜索。
*   **意义**: 提升了搜索功能的灵活性，给用户更多控制权。

**PR #65812**: Omit skill descriptions from model-facing catalogs by default (已合并)
*   **内容**: 默认在模型面向的目录中省略技能描述，只保留名称和路径。
*   **意义**: 优化了模型上下文的 Token 消耗，使技能列表更加精简高效。

**PR #65810**: Allow approved inference providers with managed gateway enrollment (已合并)
*   **内容**: 修复了托管网关注册后无法使用其他推理提供商的问题。
*   **意义**: 解除了企业用户在统一网关策略下的推理提供商选择限制。

**PR #65808**: Move TUI transcript history edits into `ThreadView` (已合并)
*   **内容**: 重构了 TUI（终端界面）中历史记录的编辑逻辑，将其集中管理。
*   **意义**: 提升了终端界面在流式回复和计划生成时的显示稳定性。

**PR #65786**: Support long Git paths in Windows plugin checkouts (已合并)
*   **内容**: 在 Windows 插件检出时支持长路径（`core.longpaths=true`）。
*   **意义**: 解决了 Windows 系统下插件仓库路径过长导致的 Git checkout 失败问题。

---

## 5. 功能需求趋势
通过分析过去24小时的 Issues，可以提炼出以下社区关注方向：

1.  **Windows 平台稳定性**: 超过 60% 的热榜 Issue 涉及 Windows 平台，主要集中在沙箱会话管理、应用重启连接丢失以及权限控制逻辑。
2.  **Work 模式与权限管理**: 大量反馈集中在 ChatGPT Work 模式下的权限选择器 UI 漂移和设置持久化问题。
3.  **Subagent（子代理）成本与性能**: 开发者开始关注子代理的上下文继承和 Token 消耗问题（如 Issue #64133, #65766），希望优化大模型调用的成本控制。
4.  **MCP (Model Context Protocol) 优化**: 社区对 MCP 的 Dispatch 机制、Guardian 审批流程以及目录缓存提出了改进建议（如 Issue #59686）。

---

## 6. 开发者关注点
*   **连接服务**: "Connection for host ID local not found" 是目前最令人头疼的启动问题，阻碍了日常使用。
*   **UI 交互细节**: macOS 上的文本闪烁（#22860）和 Windows 上的音量控制异常（#60161）虽然不是致命问题，但严重影响了用户体验。
*   **沙箱隔离**: Windows 沙箱的会话泄漏问题（#35940）和路径限制（#65786）是技术实施层面的核心痛点。
*   **资源监控**: 开发者强烈需要更清晰的磁盘使用监控和更细粒度的配额管理（如 Issue #64133 提到的 5 小时配额消耗过快）。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报
**日期**: 2026-12-05  
**来源**: [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

---

## 1. 今日速览
今日发布了 **v0.73.0-nightly.20261205**，重点改进了 Docker 构建流程和依赖管理。社区活跃度高，共更新 50 个 Issues 和 31 个 PR，主要围绕 **Agent（代理）稳定性**（如浏览器代理崩溃、子代理恢复机制）和 **代码库映射效率**（AST 工具集成）展开讨论。

---

## 2. 版本发布
**v0.73.0-nightly.20261205.g8ba1fdb29** (2026-12-05)
- **重构**: 使用优化的多阶段 Node 22 运行时构建 Docker 镜像，移除对完整 `node_modules` 的依赖，提升分发效率。
- **依赖更新**: 同步更新工作区依赖和沙箱运行时版本。

---

## 3. 社区热点 Issues (Top 10)

| # | 标题 | 优先级/类型 | 关键问题 | 社区反应 |
|---|------|------------|---------|---------|
| **22323** | Subagent 在 MAX_TURNS 后恢复机制异常 | P1/严重 | 子代理达到最大轮次后仍报告 "GOAL success"，导致中断被隐藏 | 14 评论，需修复逻辑 |
| **21409** | Generalist Agent 永久挂起 | P1/严重 | 调用子代理时无限等待，创建文件夹等简单操作均失败 | 8 评论，影响核心体验 |
| **19873** | 利用模型原生 Bash 能力 | P2/增强 | Gemini 3 模型擅长 POSIX 工具链，需在安全沙箱下释放原生能力 | 9 评论，架构优化方向 |
| **21968** | Agent 未充分使用 Skills | P2/功能 | 自定义 Skills（如 git/gradle）被忽略，需手动指令才调用 | 7 评论，用户体验痛点 |
| **22232** | 浏览器代理会话恢复 | P2/增强 | 持久会话模式下进程锁死时，缺乏自动接管和恢复机制 | 6 评论，自动化需求 |
| **22267** | Browser Agent 忽略配置 | P2/Bug | `settings.json` 中的 `maxTurns` 等设置被完全忽略 | 5 评论，配置失效 |
| **20079** | Symlink 代理文件未识别 | P2/Bug | `~/.gemini/agents/` 中的符号链接被跳过 | 5 评论，文件系统兼容性 |
| **23571** | 随机生成临时脚本 | P2/Bug | 限制 Shell 执行后，模型在多个目录生成乱序脚本 | 4 评论，清理成本高 |
| **24246** | 工具数 > 128 导致 400 错误 | P2/Bug | 工具过多时 API 报错，需优化工具过滤策略 | 3 评论，性能瓶颈 |
| **22672** | Agent 破坏性行为控制 | P2/安全 | 需防止模型误用 `git reset --force` 等危险命令 | 3 评论，安全加固 |

---

## 4. 重要 PR 进展 (Top 10)

| # | 标题 | 状态 | 内容摘要 |
|---|------|------|---------|
| **30601** | Docker 多阶段 Node 22 构建 | 已合并 | 移除 tarball 依赖，直接分发打包的 CLI 和 `node-pty` 模块 |
| **30628** | npm 依赖批量更新 | 开放 | 升级 65 个依赖包，包括 `simple-git` 和 `@octokit/rest` |
| **30535** | 非交互模式支持 `/skill-name` | 开放 | 完善 Skill 激活流程，支持命令行参数直接加载技能 |
| **30516** | WSL2 图像粘贴修复 | 开放 | 修复 WSLg 环境下 `Alt+V` 失效问题，增加 BMP 回退方案 |
| **30491** | Hook 工具调用 ID 支持 | 开放 | 在 `BeforeTool`/`AfterTool` 钩子中注入 `tool_call_id` |
| **30489** | CRLF 行尾规范化 | 开放 | 统一文件写入差异计算逻辑，避免 Windows 环境下的冲突 |
| **30629** | GCP 镜像生命周期标记 | 开放 | 自动标记旧版本沙箱镜像为 `update-available` |
| **30609** | 会话删除错误传播 | 开放 | 修复 `EACCES` 等非 `ENOENT` 错误被静默的问题 |
| **30608** | 避免误报受信任命令 | 开放 | 修复 `/dev/null` 和 `grep -e` 触发误报的问题 |
| **30496** | 检查点恢复失败处理 | 开放 | 恢复失败时保留历史记录，避免无限重放 |

---

## 5. 功能需求趋势

1. **Agent 智能化与稳定性**  
   - 社区高度关注子代理（Subagent）的恢复机制、挂起问题及 Skills 的自动调用。未来需加强代理的自我感知和错误恢复能力。
   
2. **代码库操作效率**  
   - 大量 Issue 讨论 **AST 感知工具**（如 `glyph`、`tilth`）的集成，旨在减少 Token 消耗并提高代码映射精度。

3. **安全与权限控制**  
   - 需增强对破坏性命令（如 `git reset`）的检测，以及会话锁定时的自动接管机制。

---

## 6. 开发者关注点

- **跨平台兼容性**: WSL2 图像粘贴、Symlink 识别等环境适配问题频发。
- **性能优化**: 工具数量过多时的 API 限制、临时文件乱序生成等问题影响效率。
- **配置透明度**: `settings.json` 覆盖机制失效，导致用户自定义设置无法生效。

---

**链接汇总**: [所有 Issues](https://github.com/google-gemini/gemini-cli/issues) | [所有 PRs](https://github.com/google-gemini/gemini-cli/pulls)

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

**日报日期**：2026-12-05  
**关注项目**：GitHub Copilot CLI  
**分析周期**：过去 24 小时

---

### 1. 今日速览
GitHub Copilot CLI 在过去 24 小时内发布了 **v1.0.122** 版本，主要增强了 **MCP 服务器权限管理** 和 **浏览器自动化能力**。社区热度集中在 **会话管理**、**MCP 集成** 以及 **企业级权限控制** 等方向，反映出用户对自动化工作流和安全性需求的日益增长。

---

### 2. 版本发布
**v1.0.122-1** (2026-12-05)
- **新增功能**：
  - 允许组织配置 **allow-all 模式**，但强制要求启用沙箱机制，同时保持外部工具的独立授权。
- **改进内容**：
  - 升级 **Browser Use** 至 0.3.0，优化了浏览器配置文件提示、iframe 截图处理及前进/后退导航的可靠性。

**v1.0.122-0** (2026-12-04)
- **新增功能**：
  - 在 MCP 配置中设置 `workspaceIndependent: true`，加快本地 MCP 工具在跨工作区间的可用性。
- **改进内容**：
  - 新增 `COPILOT_OTEL_FILE_EXPORTER_MAX_BYTES` 环境变量，支持本地 OpenTelemetry 导出的基于大小的日志轮转（文件归档不会自动删除）。

**v1.0.121** (2026-12-04)
- **新增功能**：
  - 支持在 `/settings` 中使用 `transparentBackground` 设置，保持终端透明度与 GitHub 主题的兼容。
  - 支持从 HTTPS ZIP 档案安装市场插件，并可选 SHA-256 校验。
- **改进内容**：
  - 优化了之前未成功显示的后续问题提示。

---

### 3. 社区热点 Issues
以下为过去 24 小时内评论数最多的 10 个 Issue，涵盖了核心功能反馈与 Bug 报告：

1. **#92 /ask 模式需求**  
   - **热度**：9 评论  
   - **摘要**：用户希望有一个 `/ask` 命令，仅用于向 LLM 提问而不执行代码编辑或终端命令。当前 Copilot 总是默认处于 Agent 模式。  
   - **链接**：[github/copilot-cli Issue #92](https://github.com/github/copilot-cli/issues/92)

2. **#4606 Google Workspace MCP OAuth 认证失败**  
   - **热度**：8 评论  
   - **摘要**：Google Workspace MCP 端点在浏览器授权流程前，因 `accounts.google.com/` 尾随斜杠导致认证失败。  
   - **链接**：[github/copilot-cli Issue #4606](https://github.com/github/copilot-cli/issues/4606)

3. **#5440 Agent Plugins 1.0 配置文件被忽略**  
   - **热度**：7 评论  
   - **摘要**：使用 Agent Plugins 1.0.0 格式打包时，`.instructions.md` 和 `applyTo` 前置元数据被静默忽略。  
   - **链接**：[github/copilot-cli Issue #5440](https://github.com/github/copilot-cli/issues/5440)

4. **#5611 macOS Entra 登录窗口输入失效**  
   - **热度**：6 评论  
   - **摘要**：在 macOS 上使用 `/login` 选择 Entra 组织时，登录窗口无法输入文本或粘贴，但光标显示正常。  
   - **链接**：[github/copilot-cli Issue #5611](https://github.com/github/copilot-cli/issues/5611)

5. **#5577 v1.0.115 远程会话切换内存泄漏**  
   - **热度**：6 评论  
   - **摘要**：从本地 CLI 切换到远程会话时，本地机器内存持续增长直至不可用，且伴随大量认证变更日志。  
   - **链接**：[github/copilot-cli Issue #5577](https://github.com/github/copilot-cli/issues/5577)

6. **#4683 PowerShell ConstrainedLanguage 模式报错**  
   - **热度**：5 评论  
   - **摘要**：在 AppLocker/WDAC 限制的 PowerShell ConstrainedLanguage 模式下，每个 shell 命令都会输出虚假错误。  
   - **链接**：[github/copilot-cli Issue #4683](https://github.com/github/copilot-cli/issues/4683)

7. **#3518 恢复/取消归档项目会话功能**  
   - **热度**：5 评论  
   - **摘要**：用户希望支持恢复被误删的归档会话，或将其暂停后重新激活，以避免丢失长时间积累的上下文。  
   - **链接**：[github/copilot-cli Issue #3518](https://github.com/github/copilot-cli/issues/3518)

8. **#2644 支持 Shift+箭头与 Ctrl+A 文本选择**  
   - **热度**：5 评论  
   - **摘要**：当前输入框不支持标准 GUI 风格的文本选择快捷键，影响大段文本编辑体验。  
   - **链接**：[github/copilot-cli Issue #2644](https://github.com/github/copilot-cli/issues/2644)

9. **#4378 GitHub Enterprise Cloud MCP 注册策略失败**  
   - **热度**：3 评论  
   - **摘要**：在数据驻留实例上，MCP 注册策略获取 401/403 错误，导致所有用户配置的 MCP 服务器被静默屏蔽。  
   - **链接**：[github/copilot-cli Issue #4378](https://github.com/github/copilot-cli/issues/4378)

10. **#5034 隐藏 verbose MCP 状态通知**  
    - **热度**：3 评论  
    - **摘要**：用户希望添加设置以屏蔽 MCP 连接/断开及工具可用性的冗长通知。  
    - **链接**：[github/copilot-cli Issue #5034](https://github.com/github/copilot-cli/issues/5034)

---

### 4. 重要 PR 进展
过去 24 小时内主要更新为依赖项升级：

1. **#5680 依赖项更新**  
   - **作者**：dependabot[bot]  
   - **摘要**：将容器 `/container` 目录中的 debian 版本从 `a72b443` 升级至 `8aa5a7b` (trixie-slim)，提升镜像安全性。  
   - **链接**：[github/copilot-cli PR #5680](https://github.com/github/copilot-cli/pull/5680)

---

### 5. 功能需求趋势
从 Issue 数据中提炼出社区关注的三大方向：
1. **会话管理增强**：恢复归档会话、暂停/恢复会话、会话重命名等需求占比最高，反映出用户对长时间运行会话的持久化管理需求。
2. **MCP 集成与权限**：MCP 服务器认证、注册策略、权限控制及通知屏蔽的讨论频繁，显示企业用户对安全性与可控性的重视。
3. **交互体验优化**：包括输入框文本选择、登录窗口输入支持、思考块自动折叠等 UI/UX 细节改进呼声强烈。

---

### 6. 开发者关注点
- **性能与稳定性**：远程会话内存泄漏、会话切换卡顿等问题被多次提及，影响大规模部署体验。
- **企业级合规性**：Windows ConstrainedLanguage 模式下的兼容性问题及 MCP 权限策略错误，是企业用户的核心痛点。
- **自动化工作流**：用户希望在不执行代码编辑的情况下进行纯问答（/ask 模式），或对 MCP 服务器有更精细的权限控制。

--- 

**日报结束**。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报
**日期**: 2026-12-05
**来源**: github.com/anomalyco/opencode

---

## 1. 今日速览
OpenCode 生态系统今日迎来 v2.4.5 版本更新，重点修复了 MCP 服务器断连后的状态管理问题。社区活跃度极高，Free Tier（免费层）相关报错问题引发广泛讨论（单条 Issue 获赞超 32 次），同时针对 Web UI 交互体验、插件 API 扩展以及 Code Mode 稳定性优化的 PR 数量显著增加。

---

## 2. 版本发布
### **v2.4.5** (2026-12-05)
本次更新主要提升了核心服务的健壮性：
*   **MCP 服务器连接增强**：修复了当 MCP 服务器意外断开连接时，工具列表会丢失的问题。现在，断线后的工具将保持可用状态并在下次调用时自动重连，新会话将使用服务器保存的工具列表，无需等待重新连接。
*   **其他维护**：修复了 TUI 配置保存队列中可能覆盖最新配置的 UI 渲染问题，以及针对 Code Mode 的多项运行时错误修复。

---

## 3. 社区热点 Issues
以下是过去 24 小时内最受开发者关注的热点问题：

1.  **[FREE TIER] Free tier issues: read this first, then post your report here** (#59387)
    *   **热度**: ⭐⭐⭐⭐⭐ (440 comments, 32 👍)
    *   **重要性**: **核心基础设施痛点**。这是 OpenCode 免费用户最集中的反馈入口，涵盖了额度耗尽、重置失败、桌面端版本报错等高频问题，反映了免费层服务的稳定性挑战。
    *   [链接](https://github.com/anomalyco/opencode/issues/59387)

2.  **[FEATURE] Expose the V2 TUI composer to plugins** (#51209)
    *   **热度**: ⭐⭐⭐ (16 comments, 9 👍)
    *   **重要性**: **插件生态扩展**。开发者希望插件能够直接操作 V2 版本的 TUI（终端界面）输入框，这对于编写自动化插件或增强交互体验至关重要。
    *   [链接](https://github.com/anomalyco/opencode/issues/51209)

3.  **[BUG] Agent unexpectedly switches model from DeepSeek V4.1 Flash to GLM-5.3-Flash** (#68314)
    *   **热度**: ⭐⭐⭐ (7 comments)
    *   **重要性**: **模型切换稳定性**。自动化运行过程中模型意外切换会导致上下文丢失，严重影响生产环境任务的可靠性。
    *   [链接](https://github.com/anomalyco/opencode/issues/68314)

4.  **[BUG] Reverting a prompt automatically pastes clipboard contents** (#68312)
    *   **热度**: ⭐⭐ (6 comments)
    *   **重要性**: **Web UI 交互体验**。这是一个典型的“令人抓狂”的 UI Bug，撤销操作意外触发粘贴，严重破坏用户体验。
    *   [链接](https://github.com/anomalyco/opencode/issues/68312)

5.  **[BUG] ACP ends registered-command streaming before later execution cycles finish** (#53914)
    *   **热度**: ⭐⭐ (8 comments)
    *   **重要性**: **ACP (Agent Communication Protocol) 兼容性**。涉及与 Zed 等编辑器的集成问题，命令执行流的中断可能导致自动化任务失败。
    *   [链接](https://github.com/anomalyco/opencode/issues/53914)

6.  **[BUG] Poor mobile web experience** (#7990)
    *   **热度**: ⭐⭐ (6 comments)
    *   **重要性**: **Web 端跨平台体验**。移动端布局错位、菜单无法访问等历史遗留问题仍未解决，限制了 OpenCode 在移动场景的可用性。
    *   [链接](https://github.com/anomalyco/opencode/issues/7990)

7.  **[BUG] Browser tool does not respect the remote server's proxy settings** (#50476)
    *   **热度**: ⭐⭐ (5 comments)
    *   **重要性**: **企业级部署痛点**。当 Desktop 连接到远程服务器时，浏览器工具绕过了服务器端代理配置，这对需要内网访问的企业用户是重大障碍。
    *   [链接](https://github.com/anomalyco/opencode/issues/50476)

8.  **[FEATURE] Configurable model fallback on transient errors and timeouts** (#48991)
    *   **热度**: ⭐⭐ (6 comments)
    *   **重要性**: **高可用性设计**。允许用户配置模型在遇到超时或临时错误时的自动降级策略，是构建健壮自动化工作流的关键需求。
    *   [链接](https://github.com/anomalyco/opencode/issues/48991)

9.  **[BUG] Drag-selection freezes the interface when mouse capture is enabled** (#51056)
    *   **热度**: ⭐⭐ (5 comments)
    *   **重要性**: **TUI 交互性能**。鼠标拖拽选中文本导致界面卡死，说明底层渲染循环或事件处理存在死锁风险。
    *   [链接](https://github.com/anomalyco/opencode/issues/51056)

10. **[BUG] Attached AVIF images are silently dropped from model context in V2** (#41722)
    *   **热度**: ⭐⭐ (5 comments)
    *   **重要性**: **图像支持完整性**。V2 版本不再支持 AVIF 格式图片，导致用户上传的高级格式图片被丢弃，降低了工具的实用性。
    *   [链接](https://github.com/anomalyco/opencode/issues/41722)

---

## 4. 重要 PR 进展
以下 PR 在过去 24 小时内获得了开发者的关注或合并：

1.  **fix(tui): keep superseded config saves off the UI** (#68407)
    *   **内容**: 修复 TUI 配置保存队列的 UI 渲染问题，防止旧的配置覆盖最新的保存，确保用户界面显示的是最新状态。
    *   [链接](https://github.com/anomalyco/opencode/pull/68407)

2.  **fix(core): keep hook-appended messages out of the cached prefix** (#68391)
    *   **内容**: 修复插件在 `hook("context")` 中追加的消息被错误地计入缓存前缀的问题，防止历史上下文污染新对话。
    *   [链接](https://github.com/anomalyco/opencode/pull/68391)

3.  **feat(core): store pasted attachments in the blob store** (#67909)
    *   **内容**: **重大功能更新**。将用户粘贴的附件保存为真实文件，而不是仅仅作为引用。这使得 Agent 可以直接打开和操作这些附件文件。
    *   [链接](https://github.com/anomalyco/opencode/pull/67909)

4.  **feat(core): run a function's source as an automation's code** (#68392)
    *   **内容**: 优化 Code Mode 中的自动化代码执行方式，解决了双重转义（嵌套 JavaScript 字符串）导致的代码执行错误。
    *   [链接](https://github.com/anomalyco/opencode/pull/68392)

5.  **feat(tui): add setting to hide prompt shortcut hints** (#68395)
    *   **内容**: 新增设置选项，允许用户隐藏提示行下方的快捷键提示（如 `tab agents`），为高级用户提供更干净的界面。
    *   [链接](https://github.com/anomalyco/opencode/pull/68395)

6.  **fix(core): refuse to suspend a Code Mode script holding an unconsumed fetch response** (#68386)
    *   **内容**: 修复 Code Mode 脚本在持有未处理的网络请求响应时被意外挂起的问题，防止自动化任务卡死。
    *   [链接](https://github.com/anomalyco/opencode/pull/68386)

7.  **feat(plugin): let TUI plugins insert text into the prompt** (#68393)
    *   **内容**: 为 TUI 插件 API 添加 `insert()` 等方法，允许插件直接向输入框插入文本，呼应了 Feature Request #51209。
    *   [链接](https://github.com/anomalyco/opencode/pull/68393)

8.  **fix(core): replace agent script polling, tighten fetch response tracking** (#68401)
    *   **内容**: 重构 Code Mode 的脚本轮询机制，收紧对网络请求的追踪，并修复了清理失败作业时的 Bug，提升了 Code Mode 的稳定性。
    *   [链接](https://github.com/anomalyco/opencode/pull/68401)

9.  **feat(core): add Antigravity ACP turn backend** (#68406)
    *   **内容**: 新增 `antigravity` 提供商，允许通过本地的 `agy acp` 代理进行交互式会话，扩展了支持的外部 Agent 类型。
    *   [链接](https://github.com/anomalyco/opencode/pull/68406)

10. **fix(core): keep Bun.gc out of the workerd bundle** (#68399)
    *   **内容**: 修复打包问题，确保 `Bun.gc()` 不会被错误地包含在 `workerd` 捆绑包中，避免运行时错误。
    *   [链接](https://github.com/anomalyco/opencode/pull/68399)

---

## 5. 功能需求趋势
从 Issue 数据分析，当前社区关注的功能方向主要集中在：

1.  **插件 API 丰富化**: 大量请求聚焦于让插件能更深层次地介入系统（如修改 TUI、访问文件系统、操作输入框）。
2.  **稳定性与高可用**: 针对 Code Mode 的长时间运行任务、网络请求超时、脚本挂起等“长尾”问题的修复需求极高。
3.  **跨平台体验**: Web UI 在移动端和 Caps Lock 等特定输入场景下的兼容性问题依然突出。
4.  **模型与上下文管理**: 模型切换异常、缓存机制（Cache Breakpoint）对历史记录的影响是技术讨论的焦点。

---

## 6. 开发者关注点
*   **体验至上**: 开发者对 UI 的微小瑕疵（如撤销粘贴错误、快捷键冲突、移动端布局）反馈非常积极，说明社区对精致的用户体验有极高要求。
*   **配置持久化**: TUI 配置设置（如侧边栏宽度、快捷键提示显示）无法保存是反复出现的问题，反映出配置系统需要更完善的持久化机制。
*   **调试困难**: 当遇到长时间运行的自动化任务卡死或模型意外切换时，缺乏清晰的错误日志和恢复机制是开发者最大的痛点。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报
**日期**: 2026-12-05  
**来源**: [github.com/badlogic/pi-mono](https://github.com/badlogic/pi-mono)

---

## 1. 今日速览
Pi 项目今日活跃度较高，主要聚焦于 **Windows 平台兼容性优化** 和 **Durable（持久化）功能的改进**。社区反馈了关于 Windows 下 `sink-thread` 使用方式、缓存预热失效、以及 MCP (Model Context Protocol) 服务端清理等问题。同时，针对 JSON Schema 2020-12 版本的兼容性修复和 Bedrock 适配器细节调整也在持续推进中。

---

## 2. 版本发布
*无新发布。*

---

## 3. 社区热点 Issues (Top 10)

| ID | 标题 | 重要性分析 |
| :--- | :--- | :--- |
| **#7547** | **[Windows] sink-thread 如何使用？** | **高热度**：101 个评论，是 Windows 用户最集中的痛点。讨论了如何在 Windows 上运行 Pi 及核心维护策略。 |
| **#10956** | **cacheWarming "idle" 行为异常** | **高影响**：缓存预热机制在特定场景下完全失效（0概率触发），直接影响开发体验和资源利用率。 |
| **#8829** | **wrapUIPromptContext 复制丢失原型方法** | **核心 Bug**：底层 SDK 的浅拷贝逻辑导致 UI 上下文丢失关键方法，影响扩展开发。 |
| **#9815** | **mistral API 不遵守 Retry-After 头** | **稳定性**：导致 429 限流错误处理不当，直接影响 API 调用的稳定性。 |
| **#10386** | **[Durable] 支持 AgentSession 后端运行时** | **架构演进**：核心功能增强，旨在让扩展在持久化环境中获得更强的能力。 |
| **#9129** | **Windows bash 超时导致子进程孤儿化** | **环境兼容**：涉及 Git for Windows (MSYS2) 环境下的进程管理问题，影响终端使用。 |
| **#10015** | **bash 截断通知大小计算错误** | **UI 细节**：当输出行大于 50KB 时，截断字符数显示为 0，属于严重的显示 Bug。 |
| **#12208** | **JSON mode 在 Agent 错误时错误退出** | **行为一致性**：JSON 模式与文本模式的错误处理逻辑不一致，可能影响自动化脚本。 |
| **#11217** | **Windows 下 Ctrl + 滚轮无法缩放** | **交互体验**：Windows Terminal 中特定环境下快捷键失效。 |
| **#12807** | **registerProvider 触发全量刷新** | **性能**：每次注册 Provider 都会触发模型运行时刷新，在动态模型管理中存在性能隐患。 |

---

## 4. 重要 PR 进展 (Top 10)

| ID | 标题 | 内容摘要 |
| :--- | :--- | :--- |
| **#12837** | **[coding-agent] 限制每轮增长的工作量** | 优化长会话性能，避免每次工具调用都重建完整的上下文树。 |
| **#12831** | **[coding-agent] 管理员托管设置** | 新增管理员配置功能，允许通过系统级文件覆盖用户/项目设置。 |
| **#12825** | **[p4] 备份恢复流程** | 在 Onboarding 流程中增加从备份恢复 Pi 的功能。 |
| **#12814** | **[codemode] 修复 JSON Schema 兼容性** | 修复 Draft 2020-12 下 `prefixItems` 的渲染错误，确保 MCP 工具类型定义准确。 |
| **#12822** | **[ai] Bedrock 适配器拒绝自定义 fetch** | 修复 Bedrock 适配器忽略 `StreamOptions.fetch` 的问题，确保自定义 HTTP 处理器生效。 |
| **#12818** | **[coding-agent] keybindings.json 解析警告** | 修复 JSON 格式错误（如尾随逗号）被静默忽略的问题，现在会给出警告。 |
| **#12817** | **[coding-agent] 项目级 autoload 处理修复** | 修复 `autoload: false` 项目包与全局包冲突时的更新逻辑。 |
| **#12763** | **[coding-agent] 导出会话头部统计修复** | 修复导出会话时 usage 统计不完整的问题，现在包含缓存、工具结果等所有数据。 |
| **#12635** | **[chord] macOS/BSD 进程锁修复** | 修复信号导致进程锁文件残留，防止后续启动失败。 |
| **#12614** | **[feat] Google AI Ultra 计划** | 探索或添加 Google AI 高级计划的集成支持。 |

---

## 5. 功能需求趋势

*   **Windows 平台全栈支持**：从 Issues #7547 和 #9129 来看，Windows (特别是 Git for Windows/MSYS2 环境) 仍然是社区反馈最集中的领域，涉及进程管理、剪贴板、快捷键等底层兼容性问题。
*   **Durable (持久化) 能力增强**：#10386 和 #12306 表明社区强烈希望 Pi 的 Durable 功能能更紧密地集成 Agent Session，并支持在恢复工作流时对请求进行更细粒度的控制。
*   **MCP (Model Context Protocol) 生态完善**：社区关注点集中在 MCP 服务器的生命周期管理（如 #12749 Windows 下清理）、配置解析（#12818）以及协议本身的兼容性（#12814）。
*   **扩展开发体验 (XDE)**：#8829 和 #12837 反映了开发者对扩展上下文传递机制和性能优化的关注，希望在扩展中能更安全地传递对象并减少不必要的性能开销。

---

## 6. 开发者关注点

*   **性能瓶颈**：长会话下的性能优化（#12837）以及频繁的 Provider 注册导致的刷新开销（#12807）是开发者关注的焦点。
*   **错误处理一致性**：JSON 模式 (#12208) 和 API 重试机制 (#9815) 的错误处理逻辑需要更加统一和透明。
*   **配置与安全**：
    *   **认证状态**：#12826 指出使用裸模型 ID (如 `gpt-5.5`) 检查状态时会报错，而使用完整路径 (`openai/gpt-5.5`) 正常，这影响了脚本的健壮性。
    *   **依赖安全**：#12835/12834 提到 `undici` 依赖版本过低存在 TLS 安全漏洞，需要尽快升级。
*   **细节体验**：终端输出截断计算错误 (#10015) 和 JSON 解析静默失败 (#12818) 虽小，但严重破坏了开发者的信任感。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 (2026-12-05)

## 1. 今日速览
Qwen Code 仓库在今日发布了 **v0.29.4-nightly** 版本，包含对 Rust 会话扫描器设计的更新及 SDK 的版本同步。社区活跃度维持高位，**CI 稳定性** 仍是当前最大的关注焦点，尤其是托管代理 和 E2E 测试 相关的失败案例。此外，针对 Oracle Cloud Infrastructure (OCI) 的生成式 AI 提供商支持提案获得了社区的讨论。

## 2. 版本发布
**v0.29.4-nightly.20261204.dc0f3308**
*   **更新内容**:
    *   **文档**: 标记 Rust 会话扫描器设计为已实现 (PR #19117)。
    *   **SDK**: 发布 TypeScript SDK v0.1.45，该版本捆绑了 CLI v0.29.4。
    *   **CLI**: 发布 v0.29.4-nightly 版本。

## 3. 社区热点 Issues (Top 10)

1.  **#14724 - CI 失败: Managed Agent gate (546 评论)**
    *   **重要性**: 🔴 **P0 级**。这是目前最严重的阻塞问题，涉及托管代理测试中 MySQL 进程崩溃的重复性失败。
    *   **社区反应**: 尽管已关闭，但极高的评论数表明该问题在过去数周内反复出现，严重影响了代码合并流程。

2.  **#18342 - CI 失败: E2E Tests (226 评论)**
    *   **重要性**: 🔴 **P0 级**。端到端测试失败，特别是关于 cron 工具注册的测试，导致主分支无法正常推进。

3.  **#18258 - CI 失败: HostedMonitorRunFaultGatesIT (167 评论)**
    *   **重要性**: 🔴 **P0 级**。涉及托管监控进程故障门限的测试失败，主要在 Java SDK 环境下复现。

4.  **#18252 - CI 失败: E2E Tests - cron-tools (103 评论)**
    *   **重要性**: 🔴 **P0 级**。与 #18342 类似，同样是 cron 工具相关的测试失败，影响 CI 流水线。

5.  **#18264 - CI 失败: Qwen Code CI (84 评论)**
    *   **重要性**: 🟠 **P1 级**。通用 CI 流水线失败，虽然没有具体的测试识别，但阻塞了所有代码提交的验证。

6.  **#19192 - WebShell 工具标记失败 (3 评论)**
    *   **重要性**: 🟡 **P1 级 (UI Bug)**。用户报告在 WebShell 会话中，即使工具执行成功，UI 仍显示“执行失败”，直到几秒后才刷新为成功状态。
    *   **链接**: [Issue #19192](https://github.com/QwenLM/qwen-code/issues/19192)

7.  **#16332 - Feature Request: OCI Generative AI Provider (8 评论)**
    *   **重要性**: 🟡 **P3 级**。社区提出了添加 Oracle Cloud Infrastructure (OCI) 生成式 AI 作为内置提供商的提案，符合 Tier 1 流程。
    *   **链接**: [Issue #16332](https://github.com/QwenLM/qwen-code/issues/16332)

8.  **#19131 - GitHub Actions 启动失败 (4 评论)**
    *   **重要性**: 🟠 **P1 级**。作者指出所有 `pull_request_target` 工作流在启动阶段就失败，导致无法进行自动化审查，严重阻碍 PR 流程。
    *   **链接**: [Issue #19131](https://github.com/QwenLM/qwen-code/issues/19131)

9.  **#18724 - PR #15924 需要审查 (4 评论)**
    *   **重要性**: 🟢 **Review Request**。这是一个代码合并的加速请求，PR 涉及内存提取窗口的优化，作者认为已具备合并条件。
    *   **链接**: [Issue #18724](https://github.com/QwenLM/qwen-code/issues/18724)

10. **#19211 - 后续跟进: Overload Copy Guard Expansion (2 评论)**
    *   **重要性**: 🟢 **Technical Debt**。针对上一轮合并的 overload 诊断功能进行第 4 轮收敛，解决遗留的 guard 扩展问题。
    *   **链接**: [Issue #19211](https://github.com/QwenLM/qwen-code/issues/19211)

## 4. 重要 PR 进展 (Top 10)

1.  **#19134 - fix(web-shell): isolate Arabic thresholds, arbitrate slow-routes table**
    *   **状态**: Open
    *   **内容**: 修复了与 overload 诊断相关的 7 个非阻塞审查延期问题，特别是阿拉伯语阈值的读取方向错误。
    *   **链接**: [PR #19134](https://github.com/QwenLM/qwen-code/pull/19134)

2.  **#18858 - feat(verify-pr): add host-orchestrated bwrap backend**
    *   **状态**: Open
    *   **内容**: 为 Linux 上的 `trusted-shared-kernel` 验证轮次添加了基于 Bubblewrap (bwrap) 的轻量级沙箱后端，替代了之前可能不安全的挂载方式。
    *   **链接**: [PR #18858](https://github.com/QwenLM/qwen-code/pull/18858)

3.  **#19176 - feat(managed-agent): support approvalMode for extension subagents**
    *   **状态**: Closed (Merged)
    *   **内容**: 允许扩展子代理声明 `approvalMode`，增强了托管代理系统的权限控制能力。
    *   **链接**: [PR #19176](https://github.com/QwenLM/qwen-code/pull/19176)

4.  **#19155 - perf(serve,web-shell): batch autofix-pr watch polling**
    *   **状态**: Closed (Merged)
    *   **内容**: 优化 Web Shell 的轮询机制，通过批量请求和自适应刷新频率，减少不必要的资源消耗。
    *   **链接**: [PR #19155](https://github.com/QwenLM/qwen-code/pull/19155)

5.  **#19194 - perf(managed-agent): keep Harness work poll open**
    *   **状态**: Closed (Merged)
    *   **内容**: 改进托管代理的控制平面逻辑，当 Harness 已开始加载某些任务时，保持轮询连接开启，避免任务重新被分发。
    *   **链接**: [PR #19194](https://github.com/QwenLM/qwen-code/pull/19194)

6.  **#19209 - docs(web-fetch): clarify Markdown return behavior**
    *   **状态**: Open
    *   **内容**: 完善 web_fetch 文档，明确区分 Markdown 直接返回和请求模型回答的区别，以及服务端实际返回的内容类型。
    *   **链接**: [PR #19209](https://github.com/QwenLM/qwen-code/pull/19209)

7.  **#19210 - test(qqbot): check retained text counts on cron retry**
    *   **状态**: Open
    *   **内容**: 新增针对 QQ 机器人 cron 重试机制的测试，验证在发送失败时的文本保留计数逻辑。
    *   **链接**: [PR #19210](https://github.com/QwenLM/qwen-code/pull/19210)

8.  **#17276 - fix(web-shell): show copy menu on row chrome**
    *   **状态**: Open
    *   **内容**: 修复 Web Shell 复制菜单的显示逻辑，当选择范围跨越行头时也能正确显示“复制”选项。
    *   **链接**: [PR #17276](https://github.com/QwenLM/qwen-code/pull/17276)

9.  **#16571 - feat(web-shell): pin the read-turn prompt in split view**
    *   **状态**: Open
    *   **内容**: 在 Split View（分屏视图）中启用“固定回合提示”功能，提升多面板会话的上下文感知能力。
    *   **链接**: [PR #16571](https://github.com/QwenLM/qwen-code/pull/16571)

10. **#18086 - fix(core): count pending message after compaction**
    *   **状态**: Open
    *   **内容**: 修复消息压缩逻辑中的计数 Bug，防止在消息处于待发送状态时压缩导致输出预算计算错误。
    *   **链接**: [PR #18086](https://github.com/QwenLM/qwen-code/pull/18086)

## 5. 功能需求趋势

*   **CI/CD 稳定性优化**: 社区高度关注测试套件的稳定性和 GitHub Actions 工作流的可靠性，多次出现高优先级的 CI 失败报告。
*   **多模型/多云支持**: 社区开始探索集成更多云服务提供商，如 **Oracle Cloud Infrastructure (OCI)**，以满足不同环境的 AI 开发需求。
*   **WebShell 交互体验**: 针对 WebShell 的 UI 细节（如复制菜单、工具执行状态同步、分屏视图）有持续的改进需求。

## 6. 开发者关注点

*   **测试环境一致性**: 频繁出现的 MySQL 8.4 和 Java 21 环境下的测试失败，反映出跨环境测试的一致性仍是痛点。
*   **开发工具链**: 开发者关注 CLI 的健壮性（如插件安装时的 stdin 处理）以及终端集成（TUI/Ink）的性能优化。
*   **权限与沙箱**: 在托管代理和 WebShell 环境中，如何安全地管理工具权限、进程隔离以及状态同步是核心技术挑战。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

**DeepSeek TUI 社区动态日报 – 2026‑12‑05**  

---

## 1️⃣ 今日速览
- 本日社区未发布新版本。  
- 关键议题围绕 **Android/Termux 持久化存储权限** 与 **安全审计（Security Sweep）** 两个高优先级 Issue。  
- PR 活动异常活跃，14 条 PR 中 10 条涉及依赖升级、功能扩展（GenMagic provider、Metrics 改进）以及文档完善。

---

## 2️⃣ 版本发布
> **暂无**（过去 24 h 内没有新 Release）。

---

## 3️⃣ 社区热点 Issues（全部 2 条，已标记为高关注）

| 编号 | 标题 / 关键标签 | 重要原因 | 当前状态 & 社区反馈 | 链接 |
|------|----------------|----------|--------------------|------|
| **#7680** | `Android/Termux: delegated durable store admission fails opening '/' (EACCES)`  <br>**标签**：`area:tui` `area:install` `area:core` `area:state` `area:mobile` | 在 Android/Termux 环境下 TUI 启动时因根目录权限受限导致子代理会话关闭，影响移动端用户的使用体验。 | 仍 **OPEN**，报告者提供完整日志，暂无评论。社区期待快速修复，以保证移动端部署可用。 | https://github.com/codewhale-hq/Codewhale/issues/7680 |
| **#7679** | `security sweep 2026-12-04`  <br>**标签**：`area:install` `area:state` `accessibility` | Nightly 安全审计无法读取安全警报列表，说明 CI 环境缺失 `GITHUB_CODEWHALE_SECURITY_PAT` 权限，导致安全状态不可见。 | 仍 **OPEN**，报告由自动化机器人生成，暂无人工跟进。此问题关系到整个仓库的安全可视化，需尽快补齐 token 权限。 | https://github.com/codewhale-hq/Codewhale/issues/7679 |

*（因为本周期仅有上述 2 条 Issue，已全部列出，后续若出现更多 Issue，可补充至 10 条）*

---

## 4️⃣ 重要 PR 进展（挑选 10 条代表性 PR）

| 编号 | 标题 / 关键标签 | 核心改动 | 影响范围 | 链接 |
|------|----------------|----------|----------|------|
| **#7687** | `feat(providers): add GenMagic OpenAI‑compatible provider` | 新增 `genmagic` 供应商描述、默认覆盖、golden test 与文档，实现对 GenMagic 模型的原生支持。 | 为用户提供更多可选的大语言模型后端，提升生态兼容性。 | https://github.com/codewhale-hq/Codewhale/pull/7687 |
| **#7686** | `chore(deps): bump regex from 1.13.1 → 1.13.2` | 升级 `regex` crate，修复若干正则匹配边界 case。 | 稳定性提升，防止潜在正则崩溃。 | https://github.com/codewhale-hq/Codewhale/pull/7686 |
| **#7685** | `chore(deps): bump jsonwebtoken from 11.1.0 → 12.0.0` | 升级 `jsonwebtoken` 至 12.x，包含安全修补与 API 改进。 | 提升 JWT 相关功能的安全性与兼容性。 | https://github.com/codewhale-hq/Codewhale/pull/7685 |
| **#7684** | `chore(deps): bump the windows group with 2 updates` | 更新 `windows-sys` 与 `windows` 两个 crate，提升 Windows 平台兼容性。 | 改善 Windows CI 与本地构建体验。 | https://github.com/codewhale-hq/Codewhale/pull/7684 |
| **#7683** | `chore(deps): bump codewhale-hq/Codewhale` | 将子模块指向最新 commit（0c95c032），同步主仓库最新改动。 | 保持依赖同步，避免潜在冲突。 | https://github.com/codewhale-hq/Codewhale/pull/7683 |
| **#7678** | `feat(metrics): per‑role usage and cost for Fleet roles` | 在 `codewhale metrics --roles` 中加入角色维度的使用量、成本与回收率统计。 | 为企业/团队提供更细粒度的费用分析。 | https://github.com/codewhale-hq/Codewhale/pull/7678 |
| **#7650** | `feat(metrics): show cache read, hit rate and reasoning per model` | 文本报告新增缓存读取次数、命中率以及推理次数统计。 | 让开发者更直观了解模型缓存效率，便于调优。 | https://github.com/codewhale-hq/Codewhale/pull/7650 |
| **#7677** | `docs(memory): describe the authoritative store.sqlite3 and candidate captures` | 完善 `MEMORY.md` 文档，解释全局与工作区 SQLite 存储机制及捕获策略。 | 减少新手对持久化记忆的误解，提升可维护性。 | https://github.com/codewhale-hq/Codewhale/pull/7677 |
| **#7674** | `docs(keybindings): clarify tui.toml folding` (已关闭) | 修正文档中关于 `tui.toml` 与 `settings.toml` 的描述错误。 | 防止用户在自定义快捷键时产生误导。 | https://github.com/codewhale-hq/Codewhale/pull/7674 |
| **#7682** | `chore(deps): bump softprops/action‑gh‑release` | 将 GitHub Release Action 升级至 3.0.5。 | 确保自动发布流程使用最新安全补丁。 | https://github.com/codewhale-hq/Codewhale/pull/7682 |

> 其余 PR（#7566、#7570、#7681、#7680 等）已在列表中，但因已关闭或与本日报主题关联度稍低，未列入重点。

---

## 5️⃣ 功能需求趋势（从本日 Issue 中提炼）

| 趋势方向 | 具体表现 |
|----------|----------|
| **移动端兼容性** | Issue #7680 直接指出 Android/Termux 环境下的文件系统权限问题，说明移动端使用场景日益增多，社区期待更好的权限抽象与持久化方案。 |
| **安全审计透明化** | Issue #7679 报告 CI 安全审计 token 缺失，表明对仓库安全状态的实时可视化需求强烈，尤其是在 CI/CD 自动化环境中。 |
| **依赖安全升级** | 多条 PR 聚焦依赖 bump（regex、jsonwebtoken、windows、action‑gh‑release），显示社区对依赖安全与兼容性的高度关注。 |
| **可观测性与成本控制** | PR #7678、#7650 对 metrics 功能的细化（角色成本、缓存命中率）反映出对运行时资源消耗、成本透明度的需求日益增长。 |
| **模型生态扩展** | 新增 GenMagic provider（#7687）说明用户希望快速接入更多第三方 LLM 提供商，降低供应商锁定。 |

---

## 6️⃣ 开发者关注点（痛点 & 高频需求）

1. **权限与文件系统抽象**  
   - Android/Termux 环境的根目录权限限制导致启动失败，急需在 TUI 引擎层提供可配置的工作目录或沙盒化存储方案。  

2. **CI 安全凭证缺失**  
   - 自动化安全扫描无法获取警报，说明 CI 环境缺少必要的 PAT 权限；建议在仓库 README/CI 文档中明确安全 token 的配置方法。  

3. **依赖安全与兼容性**  
   - 频繁的依赖升级 PR 体现了对潜在漏洞的防御需求，开发者希望维护者能在每次 release 中提供 *dependency audit* 报告。  

4. **成本可视化**  
   - 新增的 metrics 扩展（角色成本、缓存命中）得到积极响应，显示团队在大规模部署（Fleet）时对费用控制的迫切需求。  

5. **模型供应商多样化**  
   - GenMagic provider 的加入表明社区希望在不受 OpenAI 限制的情况下灵活切换模型，期待后续更多 “兼容层” 实现。  

6. **文档准确性**  
   - 多篇 docs PR（memory、keybindings）修正旧有描述，提示文档维护仍是阻碍新手上手的关键点，建议建立文档审校 CI。  

---

> **结语**：今天的社区活动显示 DeepSeek TUI 正在稳步提升跨平台兼容性、依赖安全以及运行时可观测性。建议维护团队优先解决 Android/Termux 权限问题与 CI 安全 token 配置，以保持移动端与 CI 流程的健康运行。祝大家编码愉快！  

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*