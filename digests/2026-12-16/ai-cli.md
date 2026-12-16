# AI CLI 工具社区动态日报 2026-12-16

> 生成时间: 2026-12-16 09:01 UTC | 覆盖工具: 9 个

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

**Claude Code Skills 社区热点报告（截至 2026‑12‑16）**  

---

## 1. 热门 Skills 排行（评论/关注度最高的 5‑8 条 PR）

| 排名 | PR 编号 & 链接 | 功能概述 | 社区讨论热点 | 当前状态 |
|------|----------------|----------|--------------|----------|
| 1 | **#1742** – <https://github.com/anthropics/skills/pull/1742> | 为 `mcp-builder` 添加对 `mcp≥2` 的兼容：使用新版 `streamable_http_client` 并支持自定义 HTTP 头。 | 兼容性破坏导致现有构建脚本失效；社区关心向后兼容与升级路径。 | **Open** |
| 2 | **#1298** – <https://github.com/anthropics/skills/pull/1298> | 隔离 Trigger 评估、解决 Windows 子进程管道竞争、处理运行时异常。 | 跨平台（尤其是 Windows）运行不稳定；提升评估准确性被大量评论提及。 | **Open** |
| 3 | **#1245** – <https://github.com/anthropics/skills/pull/1245> | **Notion Spec → Implementation**：把 Notion 中的产品/技术规范自动拆解为实现任务、验收标准、进度追踪。 | “从文档到代码”工作流需求强烈，尤其在产品团队中。 | **Open** |
| 4 | **#525** – <https://github.com/anthropics/skills/pull/525> | **Pyxel** retro‑game 开发技能：完整的 2D 像素游戏创建、调试、播放。 | 社区对创意/娱乐类 Skill 的好奇度高，讨论集中在示例代码与资源管理。 | **Open** |
| 5 | **#1980** – <https://github.com/anthropics/skills/pull/1980> | 移除 `with_server.py` 中的 `shell=True`，防止命令注入（CWE‑78）。 | 安全审计、最小化攻击面成为焦点；多位安全研究员参与评论。 | **Open** |
| 6 | **#1792** – <https://github.com/anthropics/skills/pull/1792> | `docx` Skill：LibreOffice 超时现在返回错误，并在输出检查后才标记成功。 | 文档处理可靠性提升、错误可追溯性受到赞扬。 | **Open** |
| 7 | **#1771** – <https://github.com/anthropics/skills/pull/1771> | **proofcore‑contract‑auditor**：对 Solidity / Rust 智能合约做静态分析并在 TON 链上锚定审计证明。 | Web3/区块链开发者需求激增，讨论围绕审计准确度与链上证明机制。 | **Open** |
| 8 | **#1703** – <https://github.com/anthropics/skills/pull/1703> | **md2video‑audio**：把 Markdown 直接编译为带真人语音的 MP4 视频。 | 多媒体内容生成、营销与教学场景的兴趣高涨；有人测试生成质量。 | **Open** |

> **注**：列表基于 PR 在“热门 Pull Requests”榜单的排序、最近更新日期以及社区评论量（多数 PR 没有公开的 👍 数，但在 Issue/Discussion 中被频繁引用）。

---

## 2. 社区需求趋势（从 Issues 提炼的热点方向）

| 需求方向 | 关键 Issue 示例 | 需求背后的业务场景 |
|----------|----------------|-------------------|
| **安全与信任** | #492 – “anthropic/ 命名空间的信任边界滥用” (46 条评论) | 防止恶意社区 Skill 冒充官方 Skill，保护企业内部授权。 |
| **组织级 Skill 共享** | #228 – “在 Claude.ai 中实现全组织 Skill 共享” (17 条评论) | 大型团队希望通过内部库快速复用 Skill，降低分发成本。 |
| **评估/触发可靠性** | #556 – “run_eval.py 触发率为 0%” (13 条评论) <br> #1352 – “并行 workers 导致误报” (6 条评论) | 需要更稳健的自动评估框架，确保 Skill 被正确触发并计量。 |
| **资源/上下文管理** | #1487 – “claude‑api Skill 注入 156k token，耗尽上下文” (5 条评论) <br> #1329 – “compact‑memory：紧凑的 Agent 状态表示” (10 条评论) | 对大模型的 token 预算敏感，期待压缩记忆/上下文的工具。 |
| **跨平台兼容性** | #1120 – “xlsx recalc.py 在 Windows 崩溃” (5 条评论) <br> #1298 – “Windows 子进程管道竞争” (在 PR 中已讨论) | 企业常用 Windows 环境需要无缝运行。 |
| **文档质量与可视化** | #514 – “document‑typography：排版质量检查” (未列出评论数) <br> #1703 – “md2video‑audio” (多媒体文档生成) | 高质量文档、报告与演示在企业内部传播中仍是关键需求。 |
| **工作流自动化** | #1245 – “Notion Spec → Implementation” (新 Skill) <br> #1615 – “scnet‑hpc：HPC 集群作业调度” (8 条评论) | 从需求捕获到代码实现、从本地开发到 HPC 计算的端到端自动化。 |
| **Web / 前端测试** | #1976 – “webapp‑testing：正确报告 textarea/select” (5 条评论) <br> #1980 – “避免 shell=True 注入风险” (安全） | 自动化 UI 测试、渗透测试需求持续增长。 |

> **总体趋势**：社区在 **安全可信、组织协同、评估可靠性、上下文效率** 四个维度上最为集中，同时对 **业务流程自动化**（Spec → Code、HPC、文档生成）保持强烈期待。

---

## 3. 高潜力待合并 Skills（评论活跃且技术价值突出的 PR）

| PR 编号 & 链接 | 关键价值 | 近期落地可能性 |
|----------------|----------|----------------|
| **#1742** – <https://github.com/anthropics/skills/pull/1742> | 解决 `mcp-builder` 与新版 MCP 库不兼容的问题，影响大量内部 CI/CD pipeline。 | 已更新 2026‑10‑08，维护者已标记 “ready for review”。 |
| **#1298** – <https://github.com/anthropics/skills/pull/1298> | Windows 子进程兼容与 Trigger 评估隔离，直接提升跨平台可用性。 | 最近一次更新 2026‑09‑16，核心维护者在追踪 CI 结果。 |
| **#1245** – <https://github.com/anthropics/skills/pull/1245> | 连接 Notion 与 Claude Code，打开“文档到实现”新场景。 | 2026‑10‑15 更新，已通过内部演示，期待合并后发布。 |
| **#1980** – <https://github.com/anthropics/skills/pull/1980> | 消除 `shell=True` 引入的命令注入风险，直接关联安全审计需求（Issue #492）。 | 2026‑11‑01 更新，安全团队已批准。 |
| **#1771** – <https://github.com/anthropics/skills/pull/1771> | 为区块链智能合约提供审计与链上证明，满足 Web3 开发者增长需求。 | 2026‑09‑16 更新，PR 已通过技术评审。 |
| **#1703** – <https://github.com/anthropics/skills/pull/1703> | Markdown → 视频/音频的“一键”生成，打开内容创作新市场。 | 2026‑09‑15 更新，已有内部营销团队试用。 |
| **#514** – <https://github.com/anthropics/skills/pull/514> | 文档排版质量控制（孤行、寡行、编号错位），对所有生成文档都有通用价值。 | 2026‑03‑13 更新，已进入 “beta‑test” 阶段。 |
| **#1997** – <https://github.com/anthropics/skills/pull/1997> | 修正 YAML front‑matter 解析，直接提升 `skill‑creator` 的元数据准确性。 | 2026‑10‑19 更新，后续会进入自动化包装流程。 |

> **合并预期**：以上 PR 均已进入维护者的 “awaiting merge” 状态，若无新阻碍，预计在 2027‑01‑中旬前陆续合并。

---

## 4. Skills 生态洞察

> **一句话概括**：社区当前最迫切的诉求是 **提升安全可信、跨平台稳健性，同时通过自动化工作流把业务文档、代码审计和多媒体产出无缝集成到 Claude Code**。

--- 

*本报告基于 GitHub 上公开的 PR/Issue 数据，若有最新动态请关注仓库的实时更新。*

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

你好！我是专注于 AI 开发工具的技术分析师。基于 GitHub Copilot CLI 的最新数据，为您生成 2026-12-16 的社区动态日报。

---

### 📅 GitHub Copilot CLI 社区动态日报
**日期：** 2026-12-16
**来源：** github.com/github/copilot-cli

#### 1. 今日速览
GitHub Copilot CLI 今日发布 **v1.0.128** 系列更新，重点增强了 **Agent 插件 1.1 支持**、**MCP 配置**以及 **GPT-6.3 Astra 模型的音频附件功能**。与此同时，社区活跃度较高，主要集中在 **Windows 环境下的凭据管理器泄漏**、**新模型支持**（DeepSeek、GPT-6.3）以及 **会话与引导功能的稳定性**问题上。

#### 2. 版本发布
**v1.0.128 系列 (2026-12-16)**
*   **新增功能：**
    *   **Agent 插件 1.1 支持**：引入了可移植钩子、技能配置，以及 MCP 配置文件和扩展支持。
    *   **音频附件支持**：现在可以在使用 GPT-6.3 Astra 模型时，直接附加 WAV、MP3、M4A、WebM 和 Ogg 格式的录音。
    *   **组织模型偏好**：允许组织配置 CLI 会话优先使用用户的保存模型而非组织默认模型。
*   **改进：**
    *   **Shell 启动优化**：PowerShell 7.6+ 在 Windows 上的启动速度显著提升，且修复了调试器附加问题。
    *   **会话持久化**：使用 `--host-environment` 重启后，连接客户端添加的项目保持相同的 ID 和工作区可用性。
    *   **模型容错**：当当前模型被退役或禁用时，自动切换到可用模型。

#### 3. 社区热点 Issues
1.  **#5591: Windows 凭据管理器溢出导致其他应用崩溃**
    *   **重要性**：高。Copilot CLI 在 Windows 上积累了大量无效的 `copilot-keychain-chunk` 和 `copilot-mcp-oauth` 凭据，导致 Windows 凭据管理器被填满，进而阻止了包括 Azure CLI 在内的其他应用程序进行身份验证。
    *   **链接**：[Issue #5591](https://github.com/github/copilot-cli/issues/5591)

2.  **#5771: Windows Entra 登录失败 (AADSTS65002)**
    *   **重要性**：高。在 Windows 上使用 Copilot CLI 1.0.127 登录 Microsoft Entra ID 时出现错误，阻止用户访问 Microsoft 365 Copilot 模型。
    *   **链接**：[Issue #5771](https://github.com/github/copilot-cli/issues/5771)

3.  **#5769: Agent Merge 插件在 PR 审批后无法合并**
    *   **重要性**：中。桌面版 Agent Merge 插件在 PR 通过检查和审批后，未能触发合并操作，导致状态卡在 `last_run_at`。
    *   **链接**：[Issue #5769](https://github.com/github/copilot-cli/issues/5769)

4.  **#5768: 输出语言无法可靠固定为韩语**
    *   **重要性**：中。尽管用户设置了韩语偏好，Copilot CLI 的回复仍不一致地显示为英文，影响非英语用户的体验。
    *   **链接**：[Issue #5768](https://github.com/github/copilot-cli/issues/5768)

5.  **#5767: DeepSeek 模型 400 错误**
    *   **重要性**：中。在使用 `deepseek-flash-v4.1-1214` 模型时出现 400 错误，提示 `thinking` 模式的内容必须正确传递给 API。
    *   **链接**：[Issue #5767](https://github.com/github/copilot-cli/issues/5767)

6.  **#5766: 新会话首次提示失败，回退到已退役模型**
    *   **重要性**：中。Copilot 免费账户的新会话首次提示失败，系统错误地尝试回退到已被退役的 `gpt-5.5` 模型。
    *   **链接**：[Issue #5766](https://github.com/github/copilot-cli/issues/5766)

7.  **#5770: GitHub Mobile 队列 CLI 提示后失去引导控制权**
    *   **重要性**：中。在移动端重开聊天时，提示队列可见但无法对会话进行引导，限制了远程协作的流畅性。
    *   **链接**：[Issue #5770](https://github.com/github/copilot-cli/issues/5770)

8.  **#5473: Windows 凭据条目泄漏 (旧 Issue 更新)**
    *   **重要性**：中。关于 `copilot-keychain-chunk` 凭据在 Windows 上不断累积导致 Vault 溢出的持续反馈。
    *   **链接**：[Issue #5473](https://github.com/github/copilot-cli/issues/5473)

9.  **#5611: macOS Entra 登录窗口忽略键盘输入**
    *   **重要性**：低。在 macOS 上登录时，Entra 窗口无法接受键盘输入或粘贴，影响新用户首次登录体验。
    *   **链接**：[Issue #5611](https://github.com/github/copilot-cli/issues/5611)

10. **#5765: CLI 无法调用 WebMCP 工具，仅通过 UI 点击**
    *   **重要性**：低。当浏览器 MCP 服务器提供 WebMCP 工具时，CLI 应优先调用这些工具，而非盲目点击 UI。
    *   **链接**：[Issue #5765](https://github.com/github/copilot-cli/issues/5765)

#### 4. 重要 PR 进展
*   **无**（过去24小时内无新增 Pull Request 更新）。

#### 5. 功能需求趋势
从 Issues 分析来看，社区最关注的功能方向集中在：
*   **跨平台稳定性**：尤其是 **Windows 平台的凭据管理器泄漏**问题，这直接影响工具的可用性。
*   **多模型支持与兼容性**：关于 **DeepSeek** 等第三方模型的支持（#5767），以及对 **GPT-6.3 Astra** 和已退役模型（如 gpt-5.5）的回退机制。
*   **会话管理**：远程会话的引导控制权以及会话状态的持久化。
*   **特定语言体验**：非英语（韩语）用户的语言偏好设置问题。

#### 6. 开发者关注点
*   **凭据管理安全**：开发者普遍担心 CLI 在后台过度使用 Windows 凭据管理器，导致系统级权限冲突（Issue #5591, #5473）。
*   **模型可用性**：随着模型更迭（GPT-5.5 退役），CLI 的自动降级机制是否健壮成为焦点（Issue #5766）。
*   **集成体验**：在 VS Code 和移动端集成时的交互细节（光标跳转、输入框锁定）影响开发者的使用舒适度（Issue #3410, #5770）。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报
**日期：** 2026-12-16
**数据范围：** 过去24小时 (2026-12-15 ~ 2026-12-16)

---

### 1. 今日速览
今日 OpenCode 社区活跃度较高，主要集中在桌面端（Desktop）的稳定性修复与性能优化，特别是解决了渲染卡顿、布局锁定及剪贴板问题。同时，核心 SDK 的错误处理逻辑得到显著改进，提高了 AI 交互的鲁棒性。社区对桌面版作为独立产品的可靠性及功能完善度提出了更高期待。

### 2. 版本发布
**无** 新版本发布。

---

### 3. 社区热点 Issues

1.  **#55378: Assistant 结束推理但无内容/工具调用时的静默失败**
    *   **重要性:** 核心交互逻辑 Bug，导致 Agent 在特定场景下“静默停止”，用户无法获知原因。
    *   **反应:** 20条评论，4个点赞，被标记为高优先级重现问题。
    *   [查看详情](https://github.com/anomalyco/opencode/issues/55378)

2.  **#8689: 支持从 AI 消息回滚/分叉**
    *   **重要性:** 限制当前只能从用户消息分叉，无法从 AI 生成的内容继续对话，严重限制工作流灵活性。
    *   **反应:** 17条评论，29个点赞，核心功能增强请求。
    *   [查看详情](https://github.com/anomalyco/opencode/issues/8689)

3.  **#71549: Windows 桌面版 Dev 1467 版本卡顿严重**
    *   **重要性:** 从 Rune 迁移后 UI 响应迟缓，影响用户体验。
    *   **反应:** 6条评论，已关闭，与 PR #71624 相关修复。
    *   [查看详情](https://github.com/anomalyco/opencode/issues/71549)

4.  **#71591: DeepSeek V4.1 Flash 报错 "unknown finish reason"**
    *   **重要性:** 持续存在的 Provider 兼容性问题，影响特定模型的使用。
    *   **反应:** 5条评论，用户强烈要求尽快修复。
    *   [查看详情](https://github.com/anomalyco/opencode/issues/71591)

5.  **#71524: TUI 会话默认选中 "max" 推理变体，覆盖用户配置**
    *   **重要性:** 意外的高成本行为，可能导致用户在不知情的情况下产生高额费用。
    *   **反应:** 4条评论，已关闭。
    *   [查看详情](https://github.com/anomalyco/opencode/issues/71524)

6.  **#71576: 图片附件被拒绝，尽管 API 报告支持**
    *   **重要性:** 多模态功能不稳定，阻碍视觉任务的进行。
    *   **反应:** 3条评论，涉及自定义 Provider 配置。
    *   [查看详情](https://github.com/anomalyco/opencode/issues/71576)

7.  **#71587: 暂停在公共网站列表桌面版，直到其稳定**
    *   **重要性:** 社区对 Desktop 版本的成熟度表示担忧，建议暂时低调处理以避免负面反馈。
    *   **反应:** 3条评论。
    *   [查看详情](https://github.com/anomalyco/opencode/issues/71587)

8.  **#66190: 桌面版会话行菜单功能不完整**
    *   **重要性:** 增强桌面版会话管理效率的请求。
    *   **反应:** 4条评论，3个点赞。
    *   [查看详情](https://github.com/anomalyco/opencode/issues/66190)

9.  **#71603: 英文后接中文标点显示乱码**
    *   **重要性:** 跨语言输入的渲染 Bug，影响文档编写体验。
    *   **反应:** 3条评论。
    *   [查看详情](https://github.com/anomalyco/opencode/issues/71603)

10. **#66949: Goal Reviewer 误判用户指令导致暂停**
    *   **重要性:** 审查插件逻辑缺陷，影响自动化任务的连续性。
    *   **反应:** 3条评论，已关闭。
    *   [查看详情](https://github.com/anomalyco/opencode/issues/66949)

---

### 4. 重要 PR 进展

1.  **PR #71630: 修复确定性 AI SDK 错误不重试**
    *   **内容:** 修复了 `failure()` 函数仅处理 `APICallError` 的问题，确保本地 `@ai-sdk/provider` 抛出的确定性错误（如 `UnsupportedFunctionalityError`）能被正确分类和处理。
    *   **状态:** Open (Closed Issue #71626)
    *   [查看详情](https://github.com/anomalyco/opencode/pull/71630)

2.  **PR #71620: 修复压缩检查点标签未转义**
    *   **内容:** 修复了将摘要和上下文插入 XML 标签时未转义闭合标签（如 `</summary>`），可能导致 XML 解析错误的 Bug。
    *   **状态:** Open (Closed Issue #71618)
    *   [查看详情](https://github.com/anomalyco/opencode/pull/71620)

3.  **PR #71579: 桌面版自动生成 "What's New" 高亮**
    *   **内容:** 为 Dev 版本的自动更新增加了自动生成更新日志的功能，提升用户体验。
    *   **状态:** Open
    *   [查看详情](https://github.com/anomalyco/opencode/pull/71579)

4.  **PR #71622: 忽略构建脚本中的 manifest.json**
    *   **内容:** 修复了 Windows/macOS 桌面版打包构建失败的问题，解除了依赖链阻塞。
    *   **状态:** Closed
    *   [查看详情](https://github.com/anomalyco/opencode/pull/71622)

5.  **PR #71615: 升级 Rune 依赖版本**
    *   **内容:** 将桌面版依赖的 `anomalyco/rune` 核心库升级到特定版本，修复潜在的渲染和布局问题。
    *   **状态:** Closed
    *   [查看详情](https://github.com/anomalyco/opencode/pull/71615)

6.  **PR #71616: 修复剪贴板和 Passkey 桥接安装顺序**
    *   **内容:** 修复了 Linux Wayland 下剪贴板功能失效，以及 macOS 下 Passkey 功能的问题。
    *   **状态:** Closed
    *   [查看详情](https://github.com/anomalyco/opencode/pull/71616)

7.  **PR #71617: 提升 Node Fetch 请求超时时间**
    *   **内容:** 将 Node.js 环境下 Provider 请求的 5 分钟超时限制延长，解决长时间运行会话可能出现的超时中断。
    *   **状态:** Open
    *   [查看详情](https://github.com/anomalyco/opencode/pull/71617)

8.  **PR #71623: 支持 LiteLLM 网关独立登录**
    *   **内容:** 为 `experimental.litellm_gateways` 功能增加了设计草案，支持为不同的 LiteLLM 网关配置独立的认证信息。
    *   **状态:** Open (设计审查中)
    *   [查看详情](https://github.com/anomalyco/opencode/pull/71623)

9.  **PR #71500: 将 CommandCode 消息拒绝视为上下文溢出**
    *   **内容:** 修复了长会话中 HTTP 400 错误提示不明确的问题，统一错误处理逻辑。
    *   **状态:** Open
    *   [查看详情](https://github.com/anomalyco/opencode/pull/71500)

10. **PR #71628: 从源码构建无头 CLI**
    *   **内容:** 引入 `thorn.js`，允许用户从源码构建并运行 OpenCode 的无头命令行界面。
    *   **状态:** Open
    *   [查看详情](https://github.com/anomalyco/opencode/pull/71628)

---

### 5. 功能需求趋势
1.  **桌面端稳定性与性能:** 社区对 Desktop 版本的性能（卡顿、渲染）和可靠性极为关注，甚至呼吁暂时下架以集中精力修复。
2.  **多模态与跨语言:** 图片输入支持（Vision）及中英文混排显示的 Bug 反复出现，显示出对多模态能力的迫切需求。
3.  **高级会话管理:** 从 AI 消息分叉、会话行菜单增强、以及独立的成本/使用统计命令是高频请求。
4.  **安全性配置:** 关于 `external_directory` 权限在 Shell 工具中的执行差异是一个重要的安全配置痛点。

### 6. 开发者关注点
*   **核心 SDK 错误处理:** 确定性错误（如功能不支持）被误判为未知 Provider 错误是一个深层次的架构问题，修复 PR #71630 和 #71627 受到高度关注。
*   **XML 解析安全性:** `compaction checkpoints` 中 XML 标签的转义问题虽小，但可能导致会话崩溃，属于高频技术债。
*   **模型配置陷阱:** TUI 中 "max" 推理变体自动覆盖配置导致费用激增，提醒开发者需关注配置的精细化管理。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报
**日期**: 2026-12-16  
**分析范围**: GitHub Repository `badlogic/pi-mono`

---

## 1. 今日速览
今日社区动态主要集中在 **Windows 环境下的终端体验优化** 与 **MCP (Model Context Protocol) 工具能力的增强**。核心 Issue #9656 持续引发热议，反馈在 Zellij 多路复用器中 Windows 全屏模式下的滚动行为异常；同时，社区密集提交了关于 **MCP 协议解析错误修复** 以及 **多模型架构支持** 的代码，显示出对提升跨平台兼容性和扩展性的强烈关注。

---

## 2. 版本发布
**无新版本发布**。

---

## 3. 社区热点 Issues

1.  **[OPEN] Mouse wheel scrolls prompt history instead of transcript in fullscreen on Windows + Zellij** (#9656)
    *   **重要性**: 🔴 **高**。核心交互 Bug，影响 Windows 用户在 Zellij 等多路复用器中的使用体验。
    *   **详情**: 在全屏模式下，鼠标滚轮在 Zellij 内部滚动时，会错误地滚动编辑器的提示历史而不是对话记录。
    *   **反应**: 获得 16 个评论和 7 个点赞，热度极高，已有开发者提供了临时变通方案。

2.  **[OPEN] On Windows, bash timeout kill leaves pipeline processes orphaned** (#9129)
    *   **重要性**: 🔴 **高**。进程管理安全漏洞。当 Bash 命令超时被终止时，管道中的子进程可能未被正确清理，变成孤儿进程。
    *   **详情**: Git for Windows (MSYS2) 环境下，`taskkill` 执行后，管道的中间阶段可能残留，导致系统资源泄漏或行为异常。

3.  **[CLOSED] Add `/exit` Alias for `/quit`** (#4538)
    *   **重要性**: 🟡 **中**。提升 CLI 用户体验的便利性功能。
    *   **详情**: 用户反馈希望增加 `/exit` 作为 `/quit` 的别名，以保持命令行工具的通用性（类似大多数 Shell）。

4.  **[CLOSED] isMcpInputSchemaDeclarable allows non-object root type...** (#13235)
    *   **重要性**: 🔴 **高**。架构修复。MCP 协议解析逻辑存在漏洞，允许非对象类型的 Schema 通过校验，导致所有请求失败。
    *   **详情**: 修复了 `isMcpInputSchemaDeclarable` 和 `normalizeMcpInputSchema` 函数，确保 MCP 工具的输入 Schema 必须是对象类型。

5.  **[CLOSED] MCP stdio reports an extra parse error when an oversized line arrives in chunks** (#13236)
    *   **重要性**: 🟡 **中**。协议解析稳定性修复。当大行数据被分块读取时，解析逻辑会产生额外的错误报告。
    *   **详情**: 修复了行读取器在处理超长行分段时的逻辑，防止在报告大小限制错误后继续将剩余行误判为新消息。

6.  **[CLOSED] perf(tui): keystroke latency grows with retained context size** (#13230)
    *   **重要性**: 🟡 **中**。性能优化。当保留上下文达到窗口上限时，键盘输入延迟会显著增加。
    *   **详情**: 优化了 `buildContext` 逻辑，减少在高上下文负载下的性能开销。

7.  **[CLOSED] Manual /compact during a running turn aborts the turn instead of waiting for idle** (#12854)
    *   **重要性**: 🟡 **中**。交互逻辑修复。在 Agent 正在运行时手动触发 `/compact`，会导致当前回合被强制中止，而非等待空闲。
    *   **详情**: 修复了 `AgentSession.compact()` 的竞态条件处理逻辑。

8.  **[CLOSED] Gateway 429 with a text-embedded retry delay is never retried...** (#13219)
    *   **重要性**: 🟡 **中**。网络重试机制修复。遇到包含重试延迟的 429 错误时，系统未执行重试，导致静默失败。
    *   **详情**: 修复了错误处理逻辑，使其能够正确解析并等待 HTTP 429 响应中的延迟时间。

9.  **[CLOSED] Source builds ignore pi.dev model catalogs published before the build** (#13229)
    *   **重要性**: 🟡 **中**。构建系统 Bug。本地构建时可能无法获取构建发布前更新的远程模型目录。
    *   **详情**: 修复了 `generatedAt` 时间戳检查逻辑，确保 `isNewer()` 检查能正确识别更新。

10. **[CLOSED] fdclone on Debian/Ubuntu hijacks the TTY** (#13233)
    *   **重要性**: 🟡 **中**。终端检测 Bug。在某些 Linux 发行版上，`pi` 可能错误地检测到 `fdclone` 工具而非终端。
    *   **详情**: 修复了 `commandExists` 对 `fd` 的回退逻辑，防止在特定环境下加载错误的 TUI。

---

## 4. 重要 PR 进展

1.  **feat(coding-agent): run ACPv2 agents as selectable virtual models** (#13234)
    *   **内容**: 暴露请求范围的流式处理和空闲边界提交功能给扩展。允许通过 ACPv2 或本地 stdio 连接，无需重新执行远程工具即可关联提示插入与空闲状态。
    *   **状态**: 已关闭。

2.  **feat(env,p4): terminals and kept terminals on Windows through ConPTY** (#13225)
    *   **内容**: 在 Windows 上通过 ConPTY (伪控制台 API) 实现终端支持，并捆绑了一个控制台宿主程序，解决了原生 Windows 环境下终端不可用的问题。
    *   **状态**: 已关闭。

3.  **feat(ai): decision and image models in models.json** (#13224)
    *   **内容**: 允许在 `models.json` 中声明决策（分类器）和图像模型，并支持通过 `modelOverrides` 进行覆盖。
    *   **状态**: 已关闭。

4.  **feat(p4): agents' files in ~/.config/pi on every machine; Windows config in ~\.config\pi** (#13205)
    *   **内容**: Windows 配置路径重构，统一使用 `~\.config\pi`，解决了跨平台配置文件管理不一致的问题。
    *   **状态**: 已关闭。

5.  **fix(p4): documents: the agents' write takes a base** (#13200)
    *   **内容**: 修复文档编辑逻辑，确保 Agent 的写入操作基于正确的基准版本，防止用户编辑的内容被 Agent 的静默回滚覆盖。
    *   **状态**: 已关闭。

6.  **fix(p4): a dropped http response is collected on Node before 26** (#13203)
    *   **内容**: 修复 Node.js 早期版本中未正确处理的 HTTP 响应收集导致的超时问题。
    *   **状态**: 已关闭。

7.  **fix(ai): use claude-sonnet-4-6 in the Cloudflare AI Gateway e2e test** (#13221)
    *   **内容**: 更新 Cloudflare AI 网关测试中的模型引用，从 `claude-sonnet-4-5` 升级到 `claude-sonnet-4-6` 以符合上游最新列表。
    *   **状态**: 已关闭。

8.  **fix(ai): add glm-5.4 and deepseek-v4.1-flash-1214 to qwen-token-plan-individual** (#13207)
    *   **内容**: 补充了两个新模型 ID 到 Token Plan Individual 配置中，修复了 `/model` 命令无法选择这两个模型的问题。
    *   **状态**: 已关闭。

9.  **feat(p4): Home screen restyling (ERNDL-1862)** (#13195)
    *   **内容**: 重构 Pi 的主页界面，采用居中布局的紧凑型边框盒子设计，提供更清晰的状态概览。
    *   **状态**: 已关闭。

10. **feat(p4): documents: comments on the page, and their row in the transcript** (#13201)
    *   **内容**: 为 Markdown 文档添加了行内评论功能，并在对话记录中显示评论所在的行号，增强了文档协作体验。
    *   **状态**: 已关闭。

---

## 5. 功能需求趋势

1.  **Windows 终端体验 (Windows Terminal/Tmux/Zellij)**: 社区对 Windows 环境下的 TUI 交互（如滚动、PTY 支持）反馈非常集中，这是目前最高频的痛点之一。
2.  **MCP 协议深度集成**: 多个 Issue 和 PR 聚焦于 MCP 的 Schema 校验、解析错误修复以及工具分发逻辑，表明 Pi 正在向更完善的 MCP 客户端方向发展。
3.  **多模型架构支持**: 社区对决策模型（Classifier）和图像模型的配置支持呼声很高，希望摆脱单一 Chat 模型的限制。
4.  **文档协作**: `p4` (Pi 的 Web/桌面前端) 的文档功能更新迅速，显示出社区对“人机协作编辑文档”场景的强烈兴趣。

---

## 6. 开发者关注点

*   **性能瓶颈**: `keystroke latency` 随上下文大小增长的问题表明，在处理大量历史记录时的性能优化仍是开发者的核心关注点。
*   **进程生命周期管理**: Windows 环境下的进程树终止和管道清理是导致不稳定性的常见原因。
*   **错误处理与日志**: 社区开发者频繁指出“静默失败”的情况（如 429 错误未重试、429 错误无内容输出），强调需要更好的错误透明度。
*   **配置一致性**: 跨平台配置路径和模型列表的同步问题导致构建和运行时的不一致，需要更严谨的配置管理机制。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期**: 2026-12-16
**来源**: github.com/QwenLM/qwen-code

---

## 1. 今日速览
Qwen Code 发布了 **v0.30.3** 版本，重点优化了 Web Shell 的 PR 交互体验（如直接刷新 PR、Dismiss Requested Changes）并修复了 Goal Verifier 的反馈保留机制。与此同时，社区持续关注 CI/CD 稳定性、Linux 环境兼容性以及 MCP（模型上下文协议）功能的完善。

---

## 2. 版本发布

### v0.30.3 (2026-12-16)
**核心更新**：
- **Web Shell 增强**：Session PR 详情卡片新增 "Update Branch" 和 "Dismiss Requested Changes" 操作，支持 PR 单独刷新。
- **会话体验优化**：Sessions 支持自动压缩一次并重试挂起的任务；Web Shell 改进了对齐的沙箱验证信号。
- **Bug 修复**：修复了 Goal Verifier 反馈未正确传递至模型导致拒绝原因丢失的问题。

**相关链接**：
- [Release Notes](https://github.com/QwenLM/qwen-code/releases/tag/v0.30.3)

---

## 3. 社区热点 Issues

### 🔴 严重/阻塞级
1. **#14724: Main CI failed: Managed Agent gate — no test identified**
   - **重要性**: 高。涉及核心 CI 机制故障，且已有 700+ 评论，是当前社区最关注的系统性问题。
   - **反应**: 开发者持续报告该问题，可能影响日常开发流程。
   - [链接](https://github.com/QwenLM/qwen-code/issues/14724)

2. **#20878: Main CI failed: Qwen Code CI — src/serve/routes/session-route-table.test.ts**
   - **重要性**: 高。涉及路由注册测试失败，直接影响服务端稳定性。
   - **反应**: 已被标记为 CLOSED，但反映了 CI 流水线的脆弱性。
   - [链接](https://github.com/QwenLM/qwen-code/issues/20878)

3. **#18601: Arch Linux packaging conflicts with Node 26**
   - **重要性**: 高。跨平台兼容性问题，影响 Linux 用户的安装体验。
   - **反应**: 用户指出 Arch 官方包强制依赖 Node 24，而引擎要求 >=22，导致冲突。
   - [链接](https://github.com/QwenLM/qwen-code/issues/18601)

### 🟡 功能与体验
4. **#19337: Show weekly credit usage for Qwen Subscription login**
   - **重要性**: 中。订阅用户急需可视化额度使用情况。
   - **反应**: 用户希望在前端或 CLI 中显示使用百分比及重置时间。
   - [链接](https://github.com/QwenLM/qwen-code/issues/19337)

5. **#19430: CLI leaves terminal modes enabled on exit**
   - **重要性**: 中。Linux 终端交互体验痛点，影响在 Midnight Commander 等工具中的使用。
   - **反应**: 用户反馈退出后箭头键失效。
   - [链接](https://github.com/QwenLM/qwen-code/issues/19430)

6. **#20858: feat(web-shell): improve standalone embedder APIs**
   - **重要性**: 中。针对嵌入式场景的扩展点增强，支持附件、能力声明等。
   - **反应**: 开发者寻求更细粒度的控制接口。
   - [链接](https://github.com/QwenLM/qwen-code/issues/20858)

7. **#20772: OpenTUI: bold and italic markdown text is invisible with light themes**
   - **重要性**: 中。UI 渲染问题，影响 TUI 模式的可读性。
   - **反应**: 明确指出特定主题下文本不可见。
   - [链接](https://github.com/QwenLM/qwen-code/issues/20772)

---

## 4. 重要 PR 进展

1. **#20890: fix(managed-agent): populate llmContent on Hosted PostToolUse**
   - **内容**: 修复托管代理中工具响应 payload 的字段填充，确保符合 ACP 协议规范。
   - [链接](https://github.com/QwenLM/qwen-code/pull/20890)

2. **#20809: feat(serve): expose POST /session/:id/external-records**
   - **内容**: 开放原生 JSONL 持久化接口，允许宿主平台直接写入会话记录。
   - [链接](https://github.com/QwenLM/qwen-code/pull/20809)

3. **#20866: fix(web-shell): show icon-only watch states in sidebar**
   - **内容**: 优化 Web Shell 侧边栏会话行的图标显示，提升视觉紧凑性。
   - [链接](https://github.com/QwenLM/qwen-code/pull/20866)

4. **#20889: perf(cli): defer cursor-only Hosted event ingest**
   - **内容**: 性能优化，延迟处理仅光标事件，减少内存和 CPU 消耗。
   - [链接](https://github.com/QwenLM/qwen-code/pull/20889)

5. **#20885: refactor(serve): wire settings into the package**
   - **内容**: 重构 serve 包，使其能正确依赖 settings 层，为后续拆包做准备。
   - [链接](https://github.com/QwenLM/qwen-code/pull/20885)

6. **#20884: fix(core): deliver SubagentStart additionalContext**
   - **内容**: 修复子代理启动 Hook 的上下文传递问题，确保额外信息到达模型。
   - [链接](https://github.com/QwenLM/qwen-code/pull/20884)

7. **#20820: feat(serve,web-shell): surface daemon resource headroom**
   - **内容**: 新增资源水位监控，在 Web Shell 中展示内存和磁盘余量，防止过载。
   - [链接](https://github.com/QwenLM/qwen-code/pull/20820)

8. **#20761: feat(ci): add PR test growth ceiling and shard duration reporter**
   - **内容**: 增强测试稳定性，引入测试增长上限和分片时长报告。
   - [链接](https://github.com/QwenLM/qwen-code/pull/20761)

9. **#20623: feat(web-shell): add direct workspace PR entries**
   - **内容**: Web Shell 新增直接打开 Workspace PR 的入口，支持移动端布局。
   - [链接](https://github.com/QwenLM/qwen-code/pull/20623)

10. **#20641: feat(core,serve,sdk,web-shell): persist archivedAt ledger**
    - **内容**: 实现会话归档持久化和服务器端排序，增强数据可靠性。
    - [链接](https://github.com/QwenLM/qwen-code/pull/20641)

---

## 5. 功能需求趋势

- **Web Shell 交互深化**：社区持续推动 PR 交互、会话状态展示和移动端适配的改进。
- **MCP 协议增强**：工具调用元数据、权限确认和资源发现是当前 MCP 相关 Issue 的焦点。
- **性能与资源管理**：高并发场景下的内存监控、事件推送延迟优化需求显著。
- **跨平台兼容性**：Linux/Arch 打包、终端模式保留等问题凸显了平台差异带来的挑战。

---

## 6. 开发者关注点

- **CI/CD 稳定性**：Managed Agent Gate 的测试识别问题亟待解决，否则阻碍核心开发。
- **CLI 交互细节**：终端模式残留、箭头键失效等细节问题严重影响 Linux 用户使用。
- **API 与 SDK 清晰度**：部分 API 文档（如 `UserPromptSubmit`）需进一步明确，防止误用。
- **扩展机制**：开发者希望获得更灵活的扩展点，尤其是在 Embedder 和 MCP 集成场景。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

**DeepSeek TUI 社区动态日报 – 2026‑12‑16**  

---

## 1️⃣ 今日速览  
- 过去 24 小时内 **无新 Release**，但社区对 **`prune_context`** 工具的可用性与缓存安全性产生了强烈争议。  
- Windows 平台出现 **300+ 并发 `git.exe` 子进程** 导致 CPU 飙升的严重性能事故，引发紧急修复需求。  
- 多项关键 PR（会话角色、工具链安全、文档本地化）在本日完成合并或关闭，标志着底层功能与跨语言支持的快速迭代。

---

## 2️⃣ 版本发布  
> **暂无** 新的 Release。当前最新的正式版仍为 `v0.10.5`（2026‑12‑14），后续更新将在 PR 合并后同步发布。

---

## 3️⃣ 社区热点 Issues（全部 5 条）  

| # | 标题 & 链接 | 关键点 | 社区反响 |
|---|------------|--------|----------|
| **7770** | **bug(tools): `prune_context` 可发现但不可调度**  <br/>[Issue #7770](https://github.com/codewhale-hq/Codewhale/issues/7770) | `prune_context` 被模型识别却因工具目录不匹配被拒绝，导致上下文释放失效。 | 已有 4 条评论，开发者在讨论工具发现‑调度层的实现分歧，期待统一 API。 |
| **7810** | **bug(tools): `prune_context` 会破坏缓存前缀且缺少 opt‑out**  <br/>[Issue #7810](https://github.com/codewhale-hq/Codewhale/issues/7810) | 同样涉及 `prune_context`，但聚焦其对缓存安全的副作用以及缺少禁用开关。 | 0 条评论（新建），表明问题刚被发现，可能与 7770 同源，需要一次性解决。 |
| **7808** | **enhancement: 预览 `/purge` 将删除的消息**  <br/>[Issue #7808](https://github.com/codewhale-hq/Codewhale/issues/7808) | 提议在 UI 中加入“将被清除的消息预览”，提升用户对历史清理的可控性。 | 2 条评论，社区对 UX 改进持积极态度，期待实现。 |
| **7809** | **300+ 并发 git.exe 子进程导致 CPU 饱和（Windows）**  <br/>[Issue #7809](https://github.com/codewhale-hq/Codewhale/issues/7809) | Windows 环境下 TUI 会意外生成大量 git 进程，系统几乎卡死。 | 1 条评论，已有人在尝试复现，急需修补。 |
| **7811** | **security sweep 2026‑12‑16**  <br/>[Issue #7811](https://github.com/codewhale-hq/Codewhale/issues/7811) | 夜间安全审计报告，发现 GitHub Alert API 读取受限、默认凭证被使用等问题。 | 0 条评论，属于内部安全通报，但提醒后续权限管理要加强。 |

*共计 5 条 Issue，已覆盖全部最近活跃条目。*

---

## 4️⃣ 重要 PR 进展（挑选 10 条）  

| # | 标题 & 链接 | 变更概览 |
|---|------------|----------|
| **7764** | **feat(session): conversation‑scoped session roles**  <br/>[PR #7764](https://github.com/codewhale-hq/Codewhale/pull/7764) | 引入会话角色（如 “code reviewer”），在会话生命周期内注入固定身份前缀，提升多角色协作的安全性与可追溯性。 |
| **7804** | **Windows fixes for 0.10.5: plugin snapshots, PowerShell off PATH, Python checker**  <br/>[PR #7804](https://github.com/codewhale-hq/Codewhale/pull/7804) | 解决 Windows 上插件快照只读、PowerShell 环境变量冲突以及 Python 版本检测错误等关键兼容性问题。 |
| **7801** | **fix(runtime): enforce blocking tool hooks for ACP turns**  <br/>[PR #7801](https://github.com/codewhale-hq/Codewhale/pull/7801) | 在 ACP（Agent Control Plane）阶段强制执行阻塞工具钩子，防止工具调用在文件修改前产生副作用。 |
| **7800** | **docs(zh_hans): cover the desktop app and bring 19 pages up to date**  <br/>[PR #7800](https://github.com/codewhale-hq/Codewhale/pull/7800) | 完成 19 章节中文文档的同步更新，覆盖桌面应用使用说明，提升中文社区可读性。 |
| **7799** | **fix(engine): preserve parent tool controls in child sessions**  <br/>[PR #7799](https://github.com/codewhale-hq/Codewhale/pull/7799) | 子会话继承父会话的工具权限控制，确保 `write`、`write_file` 等工具的授权一致性。 |
| **7797** | **fix(engine): avoid self‑referential tool suggestions**  <br/>[PR #7797](https://github.com/codewhale-hq/Codewhale/pull/7797) | 去除对已被阻断的工具进行模糊建议，防止模型循环请求同一不可用工具。 |
| **7805** | **fix(tui): distinguish skills history from catalog previews**  <br/>[PR #7805](https://github.com/codewhale-hq/Codewhale/pull/7805) | 将 `skills_context` 历史记录与 “Available skills” 预览分离显示，提升诊断信息的明确性。 |
| **7683** | **chore(deps): bump Codewhale to c3330dc3**  <br/>[PR #7683](https://github.com/codewhale-hq/Codewhale/pull/7683) | 依赖升级，包含安全补丁和性能改进。 |
| **7773** | **chore(deps): bump dtolnay/rust-toolchain to 1.120.0**  <br/>[PR #7773](https://github.com/codewhale-hq/Codewhale/pull/7773) | Rust 编译链升级，带来语言新特性和编译器优化。 |
| **7645** | **chore(deps): bump wrangler to 4.169.0**  <br/>[PR #7645](https://github.com/codewhale-hq/Codewhale/pull/7645) | Cloudflare Workers 工具链更新，间接提升 Web 前端部署的安全性与兼容性。 |

*其余 PR（如 #7681、#7644）主要是依赖清理，未列入本次重点。*

---

## 5️⃣ 功能需求趋势  

| 方向 | 需求来源 | 代表 Issue / PR |
|------|----------|-----------------|
| **工具链安全 & 可控性** | `prune_context` 失效、工具自引用问题 | #7770、#7810、#7797 |
| **跨平台性能** | Windows 下 `git.exe` 进程暴涨 | #7809、#7804 |
| **会话角色 & 多身份协作** | 新增会话角色功能 | #7764 |
| **UX 细节 & 可预览** | `/purge` 预览、技能历史区分 | #7808、#7805 |
| **本地化文档** | 中文文档同步更新 | #7800 |
| **安全合规** | Nightly security sweep | #7811 |

总体来看，**安全/权限控制** 与 **跨平台性能** 是当前最热点的两大需求；同时社区对 **多角色协作** 与 **可视化诊断** 的兴趣正在上升。

---

## 6️⃣ 开发者关注点（高频痛点）  

1. **`prune_context` 的实现不一致** – 既找不到工具，又会破坏缓存，导致模型在长对话中出现上下文泄漏。  
2. **Windows 环境下的资源泄露** – 大量 git 子进程导致系统卡顿，迫切需要进程池或限速机制。  
3. **工具调用的阻塞与回滚** – 开发者希望在工具执行前能够拦截并回滚，防止对工作区产生不可逆改动（PR #7801）。  
4. **用户体验细节** – 对 `/purge`、技能预览等操作缺乏可视化提示，影响操作信心。  
5. **文档与本地化** – 中文文档更新滞后，影响中文社区的采纳速度。  

> **建议**：后续迭代可以将 `prune_context` 的 API 与调度层统一抽象、加入可选禁用开关；在 Windows 端实现子进程限流或统一调度；并在 UI 中加入“操作预览”模块，以降低误操作风险。

--- 

*以上内容基于截至 2026‑12‑16 的 GitHub 活动，供 DeepSeek TUI 开发者与社区成员参考。*

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*