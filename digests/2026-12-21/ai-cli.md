# AI CLI 工具社区动态日报 2026-12-21

> 生成时间: 2026-12-20 22:57 UTC | 覆盖工具: 9 个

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

# Claude Code Skills 社区热点报告（截至 2026‑12‑21）

---

## 1️⃣ 热门 Skills 排行（按社区关注度/评论量排序）

| # | Skill（PR） | 功能概述 | 讨论热点 | 当前状态 |
|---|------------|----------|----------|----------|
| **#1742** | **mcp‑builder – 支持 `mcp>=2` 的 `streamable_http_client` 与自定义 HTTP Header** | 让 MCP 2.0 以上的构建器能够使用新命名的 HTTP 客户端并通过 `create_mcp_http_client` 注入自定义请求头。 | 兼容性回退、跨平台（Linux/Windows）运行时行为、对已有工作流的破坏风险。 | **OPEN** |
| **#1298** | **skill‑creator – 隔离 Trigger Eval、兼容 Windows & 运行时错误** | 改进触发评估（trigger eval）机制，解决 Windows 子进程管道竞争、工具冲突以及运行时异常导致的误报。 | Windows 环境的可靠性、评估准确率下降、对 CI 并行评估的影响。 | **OPEN** |
| **#1245** | **notion‑spec‑to‑implementation & quantitative‑resume‑auditor** | 将 Notion 中的产品/技术规格自动拆解为实现任务；提供简历量化审计（匹配岗位要求、打分）。 | 自动化需求分析、任务拆分粒度、隐私/数据合规（简历处理）。 | **OPEN** |
| **#525** | **pyxel – 复古游戏开发 Skill** | 在 `example-skills` 市场插件中加入 Pyxel，支持 2D 像素艺术、动画、声音、输入时序的完整游戏原型开发与调试。 | 游戏开发入门门槛、示例代码维护、跨平台（Web/桌面）运行。 | **OPEN** |
| **#1980** | **webapp‑testing – 移除 `shell=True` 防止命令注入** | 将 `with_server.py` 中的 `subprocess.Popen(..., shell=True)` 替换为安全的参数列表调用，消除 CWE‑78 注入风险。 | 安全审计、对已有脚本的兼容性、CI 环境的沙箱策略。 | **OPEN** |
| **#1975** | **pptx – 参数校验（`--cols` 不能小于 1）** | 在 `thumbnail.py` 中提前检测 `--cols` 参数，避免 LibreOffice 渲染后才报错。 | 参数验证最佳实践、用户体验提升、错误信息统一。 | **OPEN** |
| **#1792** | **docx – LibreOffice 超时错误处理** | `accept_changes.py` 在 LibreOffice 超时或未成功生成 DOCX 时返回明确错误，并检查输出文件是否已去除修订标记。 | 超时检测、错误可观测性、对大文档的鲁棒性。 | **OPEN** |
| **#1771** | **proofcore‑contract‑auditor – 智能合约审计 & 区块链锚定** | 静态分析 Solidity / Rust 合约，生成零存储 Merkle 证明并写入 TON 公链，实现合约可信审计。 | Web3 开发者需求、链上证明安全性、依赖链外服务的可靠性。 | **OPEN** |

> **注**：以上 PR 均仍为 **OPEN**（未合并），但因评论/关注度高、涉及安全、跨平台兼容或新业务场景，已成为社区焦点。

---

## 2️⃣ 社区需求趋势（从 Issues 抽取）

| 需求方向 | 关键 Issue | 需求要点 |
|----------|------------|----------|
| **安全与信任边界** | #492 “Community skills distributed under anthropic/ namespace enable trust boundary abuse” | 防止社区技能冒充官方技能；建议引入命名空间校验、签名或官方审查流程。 |
| **组织内部技能共享** | #228 “Enable org‑wide skill sharing in Claude.ai” | 支持在企业/团队内部创建、发现、同步技能库，免去手动下载/上传。 |
| **评估与触发可靠性** | #556 “run_eval.py: claude -p never triggers skills/commands” <br> #1352 “run_eval.py parallel workers produce false‑negative trigger rates” | 改进 `run_eval.py` 的触发检测、并行评估稳定性；提供可视化调试/日志。 |
| **内存/状态压缩** | #1329 “compact‑memory (symbolic notation for compact agent state)” | 为长时运行的代理提供紧凑的记忆表示，降低上下文消耗。 |
| **文档/排版质量** | #514 “document‑typography skill: typographic quality control” | 自动检测并修正孤行、寡头段、编号错位等排版问题。 |
| **跨平台兼容** | #1120 “xlsx recalc.py crashes on Windows: unguarded socket.AF_UNIX access” | 解决 Windows 上的系统调用/套接字兼容性，保证所有 Skills 能在多平台运行。 |
| **账户管理** | #1143 “Ability to change account email address” | 提供账号邮件修改功能，防止因邮箱失效导致工作流中断（虽非 Skill 本身，但影响 Skill 使用体验）。 |

**趋势概括**：社区最迫切希望 **提升安全可信、跨平台稳定性以及组织化协作**，并在此基础上探索 **更高效的状态压缩与文档质量控制**。

---

## 3️⃣ 高潜力待合并 Skills（评论活跃、近期更新）

| PR | 关键价值 | 近期动态 | 合并前景 |
|----|----------|----------|----------|
| **#1742** (mcp‑builder) | 兼容最新 MCP 2.x，解锁自定义 Header，提升 API 调用灵活性。 | 最近一次更新 2026‑10‑08，持续收到兼容性讨论。 | 高 – 只需完成回归测试即可合并。 |
| **#1298** (skill‑creator) | Windows 兼容 & 触发评估隔离，直接提升 CI 稳定性。 | 更新 2026‑09‑16，已解决多数触发误报。 | 中 – 仍待完善文档与跨平台验证。 |
| **#1245** (notion‑spec‑to‑implementation) | 将规格转任务自动化，填补产品管理到代码实现的空白。 | 最近更新 2026‑10‑15，社区对 Notion 集成热度上升。 | 中 – 需完成 Notion API 授权流程。 |
| **#525** (pyxel) | 为教育/创意社区提供完整的复古游戏开发环境。 | 最近更新 2026‑12‑13，已加入示例项目。 | 中 – 仍在完善跨平台打包脚本。 |
| **#1980** (webapp‑testing) | 移除 `shell=True`，解决安全隐患。 | 更新 2026‑11‑01，已通过安全审计。 | 高 – 只需通过 CI 即可合并。 |
| **#1771** (proofcore‑contract‑auditor) | 为 Web3 开发者提供链上审计证明，开辟全新业务场景。 | 更新 2026‑09‑16，已完成基础测试。 | 中 – 需要进一步社区审查（合规、链上费用）。 |
| **#1703** (md2video‑audio) | 将 Markdown 自动转为配音视频，降低内容生产门槛。 | 更新 2026‑09‑15，已实现 Marp + TTS 流程。 | 中 – 仍在优化渲染速度与音频质量。 |

> **备注**：以上 PR 均为 **OPEN**，但因讨论活跃、影响面广、或解决已知安全/兼容问题，预计在下个里程碑（2027‑01）前有较大合并概率。

---

## 4️⃣ Skills 生态洞察（一句话）

> **社区当前最集中的诉求是：提升 Skills 的安全可信与跨平台稳定性，同时通过组织化共享和自动化工作流（如文档生成、规格拆解、状态压缩）来扩大实际业务价值。**

--- 

*所有链接均指向对应的 GitHub PR / Issue，便于直接跟进讨论与代码审阅。*

---

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报

**日期**: 2026-12-21  
**来源**: github.com/github/copilot-cli  
**分析师**: AI 开发工具技术分析师

---

## 1. 今日速览

GitHub Copilot CLI 在 1.0.128 版本引入了 Agent Plugins 1.1 支持后，社区反馈集中在插件加载机制、后台任务处理以及长会话管理等稳定性问题上。虽然暂无新版本发布，但针对 Agent 权限控制、BYOK 模型兼容性和异步命令完成通知等关键问题的讨论正在活跃进行中。

---

## 2. 版本发布

**无新版本发布**  
(当前最新稳定版为 1.0.128，该版本新增 Agent Plugins 1.1 支持)

---

## 3. 社区热点 Issues

### 🔴 高优先级 / 稳定性问题

**#5774** [OPEN] **[Plugins]** 1.0.128 版本回归：插件技能加载失败
- **原因**: 升级到 1.0.128 后，使用 VS Code 文档中定义的 frontmatter 字段（如 `user-invocable`、`argument-hint`）的 SKILL.md 文件无法加载，提示"不支持的字段"。
- **影响**: 严重阻碍了 Agent Plugins 的使用，特别是依赖新字段定义的开发者。
- **反应**: 9 个点赞，社区普遍认为这是 1.0.128 引入严格验证后的破坏性变更。

**#4838** [OPEN] **[Headless Mode]** `skill` 工具在无头模式下间歇性失败
- **原因**: 在 `copilot -p` 模式下，AI 有时无法识别提示词中已列出的可用技能，报错"No model-invocable skills available"。
- **影响**: 影响依赖自动化脚本和 CI/CD 流程的开发者。

**#5818** [OPEN] **[Permissions/Agents]** 重复权限中断与不受支持的子代理模型
- **原因**: 在 Windows 环境下，Autopilot 和 Assisted Permissions 模式下频繁出现权限弹窗，且某些 BYOK 模型被 CLI 阻止（如 Kimi K3.1 Pro）。
- **影响**: 阻碍了自主工程流程，用户体验极差。

**#5823** [OPEN] **[Async Shell]** 快速异步后台命令的完成通知延迟
- **原因**: 当两个并发的 PowerShell 异步命令运行时，较短的命令完成不会触发会话唤醒，直到较长的命令完成。
- **影响**: 降低了自动化任务响应的实时性。

### 🟡 中优先级 / 功能增强

**#5656** [OPEN] **[Sessions]** 长会话中 `/remote` 切换失效
- **原因**: 在长时间运行的会话中，`/remote on` 命令可能失效，导致 GitHub 移动端无法同步会话状态。

**#5817** [OPEN] **[Context Memory]** 会话恢复时提示缓存重写
- **原因**: 使用 `--session-id` 在新进程中恢复会话时，大部分历史对话似乎被重写进了提示缓存，可能导致上下文丢失。

**#5822** [OPEN] **[Sub-agents]** 后台子代理有时无法获取工具
- **原因**: 某些后台子代理的首次模型调用显示 `availableToolCount: 0`，仅依赖提示词回答。

**#5820** [OPEN] **[BYOK Models]** 思考模式兼容性问题
- **原因**: 对于不支持关闭思考模式的 BYOK 模型（如 Kimi K3.1 Pro），后台 shell 完成后启动的新回合因思考模式被禁用而返回 400 错误。

**#5821** [OPEN] **[Content Filtering]** 内容过滤导致回复被完全阻断
- **原因**: 某些请求因内容过滤被拦截，返回空内容，且无法恢复。

### 🟢 已关闭 / 修复

**#4987** [CLOSED] **[Input]** 粘贴文件路径自动创建文件附件
- **状态**: 已关闭。开发者反馈粘贴路径会误创建文件附件，现已修复。

**#2845** [CLOSED] **[Agents]** 自定义 Agent 启动时 UI 显示模型名称不一致
- **状态**: 已关闭。修复了自定义 Agent 默认模型与全局模型不一致时的 UI 显示错误。

**#2173** [CLOSED] **[Tools]** SHELL 工具可读取工作目录外文件
- **状态**: 已关闭。修复了 `--allow-tool 'shell'` 可能导致的安全访问范围扩大问题。

**#1123** [CLOSED] **[Tools]** 自动创建不存在的目录
- **状态**: 已关闭。修复了创建文件时中间目录不存在导致失败的问题。

---

## 4. 重要 PR 进展

**无新 Pull Request 更新**  
(过去 24 小时内无 PR 动态)

---

## 5. 功能需求趋势

基于今日更新的 Issues，社区关注的焦点主要集中在以下几个方面：

1.  **Agent Plugins 生态稳定性**:
    - 开发者正在探索 Agent Plugins 1.1 的新特性（如 `user-invocable` 字段），但遇到了严格的验证机制导致的兼容性问题。
    - 趋势：对插件开发工具链的反馈多于功能需求，更多是在调试配置。

2.  **高级会话管理与上下文感知**:
    - 长会话的恢复、`/remote` 同步以及提示缓存的使用效率成为热点。
    - 趋势：随着 Copilot CLI 被用于更复杂的工程任务，会话的连续性和状态管理变得至关重要。

3.  **权限控制与自主工程**:
    - Windows 平台下的权限弹窗过于频繁，阻碍了"自主工程"的体验。
    - 趋势：开发者希望在不牺牲安全性的前提下，减少人工干预，实现真正的自动化。

4.  **多模型与 BYOK 支持**:
    - 针对 Kimi K3.1 Pro 等特定模型（特别是 BYOK 场景）的思考模式兼容性问题。
    - 趋势：随着 BYOK（Bring Your Own Key）在企业中的普及，对不同模型 API 行为的适配需求增加。

---

## 6. 开发者关注点

-   **兼容性回归**: 1.0.128 版本引入的 Agent Plugins 1.1 严格验证导致了现有技能包无法加载，需要尽快修复以恢复用户体验。
-   **无头模式可靠性**: 在 CI/CD 和自动化脚本中使用的 `-p` 模式存在间歇性技能解析失败的风险，影响自动化流程的稳定性。
-   **模型 API 差异**: 不同的 LLM 提供商对"思考模式"的支持程度不同，CLI 需要更好地处理这些 API 差异（如 BYOK 场景下的 400 错误）。
-   **异步任务反馈**: 后台异步命令的完成通知延迟可能导致会话阻塞，影响交互流畅度。
-   **权限自动化**: 在 Windows 环境下，频繁的权限确认是阻碍 Copilot CLI 成为主力开发工具的主要障碍之一。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报
**日期**: 2026-12-21
**分析对象**: [anomalyco/opencode](https://github.com/anomalyco/opencode)

## 1. 今日速览
OpenCode 2.6.6 版本发布，引入了跨 Web 与远程服务器的实验性 GUI 插件功能，实现了插件隔离机制。社区本周活跃度极高，主要集中在桌面端权限交互优化、会话管理增强以及 Unix 平台进程监控的性能问题修复上。

## 2. 版本发布
**v2.6.6** (2026-12-20 发布)
本次更新引入了 **GUI 插件的新跨平台支持**。
*   **核心亮点**: 实验性 GUI 插件现在可以在 OpenCode Web 以及 Desktop 远程服务器环境中运行。这些插件在服务器之间是隔离的，不会干扰宿主服务器的插件加载。
*   **性能优化**: 通过升级 `rune` 框架版本，大幅降低了 Markdown 文档渲染时的首帧延迟和内存占用。

## 3. 社区热点 Issues

1.  **[FEATURE] 可调整会话内容宽度** (#53382)
    *   **重要性**: 高频 UI 需求，影响多窗口用户的阅读体验。
    *   **反馈**: 获得社区 10 个点赞，作者详细列举了历史相关 Issue 和 PR，表明这是一个长期被关注但尚未完全解决的痛点。

2.  **[BUG] TUI --auto 权限请求卡死后台标签页** (#44007)
    *   **重要性**: 影响自动化脚本和批处理任务。
    *   **反馈**: 11 个点赞。描述了在 V2 TUI 中，`--auto` 模式下只有当前选中的标签页会自动通过权限请求，后台标签页会一直阻塞，直到用户手动切换。

3.  **[BUG] 闲置会话重启后置顶** (#63920)
    *   **重要性**: 会话列表排序逻辑异常。
    *   **反馈**: 描述了服务重启后，没有任何用户操作的闲置会话会获得新的 `time_updated` 时间戳并跳到列表顶部，干扰用户查找活跃会话。

4.  **[BUG] Windows 桌面端权限提示设计引导用户永久授权** (#72109)
    *   **重要性**: 用户体验与隐私安全设计。
    *   **反馈**: 16 个点赞。指出 Desktop 的权限弹窗将 "Allow once" 隐藏在下拉菜单，迫使或诱导用户选择 "Always allow"，改变了原生系统的默认行为。

5.  **[BUG] Windows 11 GTX 750 Ti 2.6.6 崩溃** (#74156)
    *   **重要性**: 显卡兼容性问题。
    *   **反馈**: 提到在 Renderer=Automatic 设置下，使用 WARP 软件渲染器时发生 0xC0000005 访问违例崩溃。

6.  **[FEATURE] 禁用服务启动时的自动恢复** (#56032)
    *   **重要性**: 资源控制与成本管理。
    *   **反馈**: 13 个点赞。背景服务在启动时会无条件恢复所有挂起会话，导致未完成的回合消耗 Token，用户希望增加配置选项来阻止此行为。

7.  **[BUG] Edit 工具在特定路径下挂起** (#64869)
    *   **重要性**: 编辑功能的稳定性。
    *   **反馈**: 描述在后台服务中，`edit` 工具在特定文件上会无限期挂起，而 `write` 工具在相同路径上却能正常工作。

8.  **[BUG] MCP 本地服务器参数解析错误** (#69658)
    *   **重要性**: MCP (Model Context Protocol) 集成稳定性。
    *   **反馈**: 在 Windows 上启动包含引号的本地 MCP 服务器时失败，v2.5.1 引入了回归，v2.5.0 正常。

9.  **[BUG] iPhone Web App 代理选择器无法滚动** (#74159)
    *   **重要性**: 移动端 Web 体验。
    *   **反馈**: 在 iOS Safari 的独立 Web App 模式下，无法滚动选择代理，导致无法切换模型。

10. **[BUG] 重复的服务器条目导致提示卡住** (#74150)
    *   **重要性**: Web 端连接管理。
    *   **反馈**: 当内置 Web 连接和手动添加的同名服务器使用不同凭证时，提示会卡在 "Waiting to send..."。

## 4. 重要 PR 进展

1.  **[FIX] 修复 Unix 客户端关闭时的无时限等待** (#74157)
    *   **内容**: 修复了 Unix 平台下 `DisconnectMonitor::finish` 在完成响应后无时限等待客户端关闭的问题，增加了超时控制。
    *   **状态**: 正在处理。

2.  **[FEATURE] MCP 登出与重新认证控制** (#74153)
    *   **内容**: 为 Desktop、Web 和 TUI 添加了 MCP 的登出和重新认证功能，增加了 OAuth 行的菜单选项。
    *   **状态**: 正在处理。

3.  **[REFACTOR] 移除 env_secrets 实验性功能** (#74135)
    *   **内容**: 移除了实验性的环境变量 Secrets 功能，标志着该功能已经成熟或不再计划推进。
    *   **状态**: 正在处理。

4.  **[FIX] 修复 Agent 选择器的滚动问题** (#74160)
    *   **内容**: 针对 iPhone 独立 Web App 和触摸输入场景，修复了 Agent、Effort 和 Speed 选择器的滚动问题。
    *   **状态**: 正在处理。

5.  **[CHORE] 升级 Rune 版本以优化性能** (#74158)
    *   **内容**: 将 Rune 框架版本更新至 `95bb3fcb3b11`，显著减少了首帧绘制延迟和内存占用。
    *   **状态**: 已关闭。

6.  **[FIX] 修复文件树滚动定位** (#74119)
    *   **内容**: 点击聊天中的链接打开文件时，现在能正确滚动文件树以显示目标路径。
    *   **状态**: 正在处理。

7.  **[FIX] 重试 WebSocket 断开续传** (#65237)
    *   **内容**: 修复了在完整模式下，WebSocket 增量续传被拒绝后的自动重试逻辑。
    *   **状态**: 已关闭 (自动化清理)。

8.  **[FIX] 停止归档会话的预热循环** (#65235)
    *   **内容**: 修复了归档会话后，后台服务仍在发送 keep-alive 请求的问题。
    *   **状态**: 已关闭 (自动化清理)。

9.  **[FIX] 恢复 Wake 通知和弹窗刷新** (#74152)
    *   **内容**: 修复了 Wave 34 相关的窗口唤醒、通知标签和弹窗刷新问题。
    *   **状态**: 已关闭。

10. **[FIX] 修复 Git 颜色输出导致的差异生成问题** (#65238)
    *   **内容**: 禁用了在生成差异补丁时的 Git ANSI 颜色输出，防止污染输出。
    *   **状态**: 已关闭 (自动化清理)。

## 5. 功能需求趋势

从本周的 Issue 反馈来看，社区对以下三个方向的需求最为集中：

1.  **桌面端交互与权限管理优化**：
    *   大量反馈集中在 Windows 平台（占比最高），包括权限弹窗的 UX 设计（避免诱导用户永久授权）、窗口隐藏/显示逻辑、以及侧边栏的分组与图标显示。
2.  **会话与状态管理的精细化控制**：
    *   用户希望对会话行为有更多控制权，例如：可调整窗口宽度、禁用自动恢复、区分后台 Shell 的等待状态、自动关联工作仓库等。
3.  **多平台与移动端体验**：
    *   针对 iOS Safari 独立 Web App 的滚动 bug 反馈较多，同时 Linux 平台下的进程监控性能（/proc 读取）和 Unix 下的 PTY 连接超时问题也受到了关注。

## 6. 开发者关注点

*   **性能瓶颈**: Linux 平台在处理大量 PTY 列表时的 CPU 消耗（约 1.9s - 6.2s）以及 Windows 上的渲染崩溃，是当前影响使用体验的主要技术痛点。
*   **稳定性回归**: MCP 服务器参数解析错误以及 TUI 自动审批功能的 Bug，表明在引入新特性（如 MCP、TUI V2）时，边缘情况的处理仍需加强。
*   **架构清理**: 开发者对移除实验性功能（如 `env_secrets`）表示欢迎，这有助于减少维护负担并稳定系统架构。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报 (2026-12-21)

## 1. 今日速览
过去24小时内，Pi 仓库**无新版本发布**，但活跃度极高。社区主要聚焦于 **Compaction（上下文压缩）机制** 的优化，特别是针对大模型推理预算的精细化管理。同时，**WSL 剪贴板延迟** 和 **llama.cpp 模型配置** 两大基础设施问题引发了大量关注。

## 2. 版本发布
*暂无新版本发布。*

## 3. 社区热点 Issues (Top 10)

1.  **#7553 [OPEN] Configurable thinking level/model for compaction**
    *   **重要性**：核心架构优化。当前压缩操作无法独立设置推理级别，强制复用当前会话的级别，导致推理模型的预算被压缩任务侵占。
    *   **反应**：获得 5 个赞，处于讨论阶段。

2.  **#12242 [OPEN] Compaction summary grows on every update (17k to 164k chars)**
    *   **重要性**：严重性能与稳定性问题。用户报告在长时间会话中，压缩摘要呈指数级增长（9次压缩后从 17k 增至 164k 字符），导致延迟飙升（单次压缩耗时 588 秒）。
    *   **反应**：零点赞，显示为 Bug。

3.  **#12565 [CLOSED] Option to keep pre-compaction messages visible**
    *   **重要性**：用户体验改进。允许在交互式记录中保留压缩前的消息，而非默认丢弃，方便调试或查看上下文。
    *   **反应**：2 个赞，已关闭。

4.  **#13421 [CLOSED] Request-size overflow recovery can't shrink images**
    *   **重要性**：大文件处理修复。在启用 byte 限制的提供商上，当请求体过大导致 413 错误时，系统未能正确移除图片以恢复请求，导致会话崩溃。

5.  **#13408 [CLOSED] Resume drops all built-in tools after ENOSPC write tear**
    *   **重要性**：数据完整性修复。磁盘空间不足导致会话写入中断时，恢复功能会丢失所有内置工具，严重影响可用性。

6.  **#13418 [CLOSED] llama.cpp provider: thinking levels for models without effort levels**
    *   **重要性**：模型适配。为 llama.cpp 路由中仅支持“开启/关闭”思考功能的模型补充了更多推理级别选项，解决了界面显示不全的问题。

7.  **#13410 [CLOSED] ChatGPT sign-in lists OpenAI models its Codex catalog can't use**
    *   **重要性**：OAuth 登录兼容性。修复了通过 ChatGPT 登录时，模型列表中包含 Codex 目录无法使用的模型（如 `gpt-4o-mini`）导致请求 400 错误的问题。

8.  **#13413 [CLOSED] MCP connection metadata can invalidate the prompt-cache prefix**
    *   **重要性**：缓存管理。修复了 MCP 连接元数据的更新导致 Prompt Cache 前缀失效，从而破坏 Anthropic 提示缓存优化的问题。

9.  **#13402 [CLOSED] read/bash: untruncated output has no completeness signal**
    *   **重要性**：终端交互。修复了长行输出（如 minified JS）在没有截断标记时，模型无法区分输出是否完整，导致处理逻辑错误。

10. **#13411 [CLOSED] WSL: Ctrl+V on a text clipboard waits 1.1 s for a PowerShell image probe**
    *   **重要性**：终端性能。修复了在 WSL 中粘贴纯文本时，系统仍会等待 PowerShell 进行图像探测，导致不必要的 1.1s 延迟。

## 4. 重要 PR 进展 (Top 10)

1.  **#13422 [OPEN] fix(pi-roam): bundle libatomic for Linux x64 and ARM64 installs**
    *   **内容**：解决 Debian 12 和 Ubuntu 24.04 ARM64 服务器环境下安装器因缺少 `libatomic.so.1` 而失败的问题，将依赖库打包进安装包。

2.  **#13405 [CLOSED] fix(durable): keep tool arguments when a call ends before its partial commits**
    *   **内容**：修复了 `toolcall_end` 事件在提交前移除解析器导致参数丢失的问题，确保进度快照能正确保存文件路径等关键信息。

3.  **#13378 [CLOSED] fix(pi-roam): keep an answered request card in place while it's reread**
    *   **内容**：修复了在回答代理请求时，请求卡片在记录中跳动、位置不稳定的问题，提升交互流畅度。

4.  **#12925 [CLOSED] feat(p4,chord,durable): rename p4's names to pi**
    *   **内容**：重大的重构 PR，将内部代号 `p4` 全面重命名为 `pi`，涉及插件、接口、路由、存储及工具名称的统一更新。

5.  **#12895 [CLOSED] feat(p4): a Pi's files in the XDG base directories**
    *   **内容**：遵循现代 Linux 标准，将 Pi 的配置文件从 `~/.pi/p4/` 迁移到 XDG 规范目录（如 `~/.config/pi/`），提升跨发行版兼容性。

6.  **#13391 [CLOSED] fix(pi-roam): keep overlay scrollbars off the rows' trailing controls**
    *   **内容**：macOS 滚动条 UI 修复，防止滚动条覆盖设置开关和数值，改善窄屏下的可读性。

7.  **#13314 [CLOSED] fix(pi) improve onboarding app**
    *   **内容**：重构新手引导应用，使其更直观（单步引导、返回/下一步按钮），并在结束时支持分享到手机。

8.  **#13412 [CLOSED] fix(pi-roam): after a skipped intro the dashed lines meet the tile and the slot**
    *   **内容**：视觉修复，解决在跳过开场动画后，引导虚线与方块/插槽之间的位置错位问题。

9.  **#13352 [CLOSED] fix(pi-roam): no press on a first-run part still arriving**
    *   **内容**：修复了在首屏动画播放期间，点击界面仍能触发下方未完全加载的方块交互，防止误操作。

10. **#13403 [CLOSED] pi-durable: Allow a per-Harness token estimator**
    *   **内容**：增强持久化存储的 Token 估算灵活性，允许应用层提供自定义的 Token 估算器，以适应翻译等特殊场景下的大体积工具输出。

## 5. 功能需求趋势

*   **Compaction 机制精细化**：社区对压缩功能的关注度极高，主要集中在两个方向：1) **独立配置推理级别**（#7553），避免压缩任务抢占推理模型的预算；2) **解决摘要膨胀问题**（#12242），防止上下文压缩导致性能雪崩。
*   **XDG 标准化与 Linux 兼容性**：随着项目成熟，开发者在 PR #12895 中推动文件系统迁移至 XDG 规范，并在 PR #13422 中修复了 ARM64 和特定 Linux 发行版的底层依赖问题。
*   **Prompt Cache 的稳定性**：针对 Anthropic Cache 的兼容性问题（#13413）和 Moonshot 提供商的缓存参数映射（#13409）修复，显示出社区对长上下文对话性能优化的持续追求。

## 6. 开发者关注点

*   **大文件/图片处理瓶颈**：在资源受限的提供商上（如本地 llama.cpp 或 byte 限制 API），如何有效管理请求体大小（#13421）以及如何处理超大输出文件（#13402）是当前的主要痛点。
*   **工具定义的扩展性**：开发者希望在扩展环境中能更灵活地访问和包装工具定义（#13420），这有助于构建更复杂的插件生态。
*   **终端交互体验**：WSL 剪贴板延迟（#13411）和终端输出的完整性信号（#13402）直接影响开发效率，是高频反馈的底层体验问题。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 (2026-12-21)

**报告人**：AI 开发工具技术分析师  
**数据源**：GitHub QwenLM/qwen-code  
**统计时间**：2026-12-20 23:59:00 UTC - 2026-12-21 23:59:00 UTC

---

## 1. 今日速览

- **v0.30.9 正式发布**：Qwen Code 迎来 v0.30.9 版本，主要修复了 AOT 编译环境下的 JavaScript Worker 运行时问题，并优化了 CLI 重启机制。
- **CI 稳定性提升**：尽管今日有多个 CI 失败报告，但社区通过自动化工具快速收敛了部分测试用例，特别是针对 Managed Agent 的并发测试。
- **Web Shell 功能增强**：多个 PR 正在推进 Web Shell 的模型管理、会话历史记录及移动端体验优化，标志着产品向更完善的交互体验迈进。

---

## 2. 版本发布

### v0.30.9 (2026-12-20)
**主要更新**：
- **AOT 优化**：AOT 安装现在使用捆绑的解释器运行 JavaScript Workers，保持 CLI 重启功能，并在缺失解释器时报告错误而非递归调用。
- **CLI 修复**：修复了历史报告去重问题，优化了 Worker 运行逻辑。
- **桌面端同步**：Desktop v0.30.9 同步更新上述修复。
- **SDK 更新**：TypeScript SDK v0.1.59 及 v0.1.58 重新捆绑了 CLI v0.30.9。

> **已知问题**：v0.30.8 版本因 Managed runtime 资源下载失败（HTTP 403/404）导致 `qwen serve --managed` 无法运行。

---

## 3. 社区热点 Issues (Top 10)

| # | 标题 | 作者 | 状态 | 关键词 | 社区反应 |
|---|------|------|------|--------|----------|
| **#19676** | Main CI failed: Qwen Code CI — scripts/tests/ts-file-size-ratchet.test.js | qwen-code-dev-bot | CLOSED | CI/CD, 性能监控 | 142 评论，主要讨论 CI 失败的临时性与覆盖范围。 |
| **#20732** | Main CI failed: Qwen Code CI — no test identified (latest: 2026-12-20) | qwen-code-dev-bot | CLOSED | CI/CD, 测试覆盖 | 123 评论，标记为临时性失败，等待最新 push 验证。 |
| **#21246** | Main CI failed: Managed Agent gate — ManagedExtensionTransportTest.concurrent409RetriesBothSucceedWithoutClobberingNewerConfirmedEpoch | qwen-code-dev-bot | CLOSED | Managed Agent, 并发测试 | 33 评论，涉及分布式环境下的竞态条件修复。 |
| **#20334** | Main CI failed: Qwen Code CI — src/serve/server-default-bridge-wiring.test.ts | qwen-code-dev-bot | CLOSED | CI/CD, 桥接测试 | 29 评论，关注服务端桥接逻辑的稳定性。 |
| **#20783** | Main CI failed: E2E Tests — no test identified (latest: 2026-12-20) | qwen-code-dev-bot | CLOSED | E2E, 端到端测试 | 28 评论，标记为临时性失败。 |
| **#21250** | Main CI failed: Managed Agent gate — WorkspaceCreationAdmissionLockMySqlIT.lockingResolutionSeesChangesAfterAnEarlierReadView | qwen-code-dev-bot | CLOSED | Managed Agent, MySQL | 26 评论，涉及数据库锁机制与事务隔离的讨论。 |
| **#21268** | Evaluate Bun AOT for faster CLI and ACP cold starts and lower memory use | yiliang114 | OPEN | 性能优化, Bun AOT | 18 评论，社区关注前端运行时优化方向。 |
| **#19476** | tracking(serve): move qwen serve into its own package, with no behavior change | qqqys | OPEN | 架构重构, 服务模块化 | 12 评论，长期追踪的架构拆分需求。 |
| **#20832** | Main CI failed: Qwen Code CI — src/session-retirement.test.ts | qwen-code-dev-bot | CLOSED | CI/CD, 会话管理 | 7 评论，关注会话清理逻辑的健壮性。 |
| **#5966** | 0.19.3 UI不定期错误，中文输入法完全无效 | aspnmy | OPEN | UI/UX, 输入法支持 | 7 评论，中文用户反馈的输入体验问题。 |

---

## 4. 重要 PR 进展 (Top 10)

| # | 标题 | 作者 | 类型 | 关键词 | 说明 |
|---|------|------|------|--------|------|
| **#21403** | feat(serve,sdk,web-shell): add tracked prompt links with send attribution and lightweight manager dialog | wenshao | 功能 | 追踪链接, 模态框 | 为 Web Shell 添加可追踪的提示链接和轻量级管理对话框。 |
| **#21659** | feat(cli): add Managed local MySQL parity to qwen daemon lifecycle | wenshao | 功能 | 本地 MySQL, 生命周期 | 完成本地 Managed Agent 模式下 MySQL 8+ 的后台守护进程生命周期管理。 |
| **#20714** | feat(web-shell): keep model picks local to the session and defer busy switches | wenshao | 功能 | 模型选择, 会话隔离 | 优化 Web Shell 模型选择，避免意外更改全局默认设置。 |
| **#21088** | feat(web-shell): compact ranked follow-ups and offer subtask drafts | wenshao | 功能 | 响应式 UI, 子任务 | 压缩排名建议并支持子任务草稿，提升交互效率。 |
| **#17553** | test(integration): stabilize TUI teammate transcript and editor permission waits | qwen-code-dev-bot | 测试 | 稳定性, 权限等待 | 修复集成测试中 TUI 同伴转录和编辑器权限等待的不稳定性。 |
| **#20718** | feat(web-shell): show session model history and switch back without changing defaults | wenshao | 功能 | 模型历史, 会话切换 | 在 Web Shell 中显示会话模型历史，支持仅当前会话切换。 |
| **#21666** | fix(core): let the catalog cap Gemini 3 and 4 image models' output | Shizoqua | 修复 | 模型输出限制, Gemini | 修复 Gemini 3.x/4.x 图像模型的输出 token 限制问题。 |
| **#21239** | fix(web-shell): hint expandable live shell groups and tighten waiting cards | wenshao | 修复 | UI 交互, 响应式布局 | 优化 Web Shell 中可扩展的 Shell 组和等待卡片的显示。 |
| **#21582** | feat(channels): add managed GitLab adapter on the shared channel architecture | wenshao | 功能 | GitLab, 频道架构 | 在共享频道架构上添加受管 GitLab 适配器。 |
| **#21479** | feat(managed-agent,web-shell): share GitHub PR support between Managed Agent and Daemon | wenshao | 功能 | PR 支持, 多租户 | 在 Managed Agent 和 Daemon 之间共享 GitHub PR 支持。 |

---

## 5. 功能需求趋势

从 Issue 和 PR 中提炼出社区最关注的方向：

1. **性能与运行时优化**
   - **Bun AOT 编译**：社区对使用 Bun 的 AOT 编译器以减少冷启动时间和内存占用表现出浓厚兴趣。
   - **CI/CD 稳定性**：大量 Issue 关注 CI 失败的临时性与覆盖范围，反映了对测试稳定性的需求。

2. **Web Shell 交互体验**
   - **模型管理增强**：包括模型历史记录、会话隔离、模型性能监控等功能。
   - **移动端适配**：如 PR #21653 提到的移动端侧边栏标题和 PR 元数据优化。

3. **Managed Agent 与多租户**
   - **本地 MySQL 支持**：PR #21659 完成本地 Managed Agent 模式下 MySQL 的生命周期管理。
   - **PR 支持共享**：PR #21479 实现了 Managed Agent 和 Daemon 之间的 GitHub PR 共享支持。

4. **架构与可维护性**
   - **服务模块化**：Issue #19476 追踪将 `qwen serve` 移至独立包的长期重构工作。
   - **代码组织**：PR #21641 提出将 `packages/acp-bridge/src/` 按领域拆分测试和模块。

---

## 6. 开发者关注点

1. **CI 失败的临时性与覆盖范围**
   - 3 个 CI 失败 Issue 获得超过 100 条评论，主要讨论 CI 失败的临时性（Provisional）以及是否需要关闭。

2. **输入法支持问题**
   - Issue #5966 反映了中文输入法在 UI 中的失效问题，已有 7 条评论，但尚未得到明确修复方案。

3. **模型输出限制**
   - Issue #18629 和 PR #21666 关注 Gemini 2.5/3.x/4.x 模型的输出 token 限制，涉及配置表与实际限制的匹配问题。

4. **内存与缓存优化**
   - Issue #14203 提到 Request-tail memory catalog 导致的重复提示词处理问题，影响混合模型（llama.cpp / Ollama）的性能。

---

**链接汇总**：
- [GitHub Qwen Code](https://github.com/QwenLM/qwen-code)

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

⚠️ 摘要生成失败。

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*