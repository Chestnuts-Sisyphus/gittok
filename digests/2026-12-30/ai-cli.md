# AI CLI 工具社区动态日报 2026-12-30

> 生成时间: 2026-12-30 01:00 UTC | 覆盖工具: 9 个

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

# Claude Code Skills 社区热点报告

**数据范围**：anthropics/skills 仓库（数据截止 2026-12-30）  
**分析对象**：Top 20 PRs（按热度/活跃度）与 Top 15 Issues（按评论数）

---

## 1. 热门 Skills 排行（Top 5）

| 排名 | Skill 名称 | 功能亮点 | 社区关注点 | 状态 |
|------|-----------|---------|-----------|------|
| **1** | **webapp-testing** | 开发服务器生命周期管理（进程组清理、避免 shell=True） | 解决开发服务器泄漏、命令注入安全风险 | 🔴 Open |
| **2** | **mcp-builder** | MCP 协议客户端构建器，支持 HTTP 流式传输与自定义头配置 | 适配 MCP >= 2.0 新 API，修复跨平台兼容性 | 🔴 Open |
| **3** | **skill-creator** | Skill 自动化生成工具（触发器评估、包管理） | Windows 下进程竞争、评估误报、脚本独立执行问题 | 🔴 Open |
| **4** | **xlsx** | Excel 文件处理（工作表级定义名解析、公式重算） | 修复外部链接误判、Windows AF_UNIX 端口访问崩溃 | 🔴 Open |
| **5** | **docx** | Word 文档自动化（LibreOffice 超时处理、修订标记验证） | 提升文档转换稳定性与准确性 | 🔴 Open |

**链接**：
- webapp-testing: [anthropics/skills PR #2045](https://github.com/anthropics/skills/pull/2045)
- mcp-builder: [anthropics/skills PR #1742](https://github.com/anthropics/skills/pull/1742)
- skill-creator: [anthropics/skills PR #1298](https://github.com/anthropics/skills/pull/1298)
- xlsx: [anthropics/skills PR #2019](https://github.com/anthropics/skills/pull/2019)
- docx: [anthropics/skills PR #1792](https://github.com/anthropics/skills/pull/1792)

---

## 2. 社区需求趋势

从 Issues 中提炼出社区最期待的新 Skill 方向：

| 需求类型 | 典型 Issue | 需求描述 |
|---------|-----------|---------|
| **跨组织协作** | [#228](https://github.com/anthropics/skills/issues/228) | 希望支持企业级内 Skill 共享与库管理，避免手动传输 |
| **AI 质量管控** | [#1385](https://github.com/anthropics/skills/issues/1385) | 推荐建立端到端推理质量门控（校准→对抗审查→交付验证） |
| **记忆与状态管理** | [#1329](https://github.com/anthropics/skills/issues/1329) | 提议 `compact-memory` Skill，用符号化表示压缩长周期状态 |
| **安全与信任边界** | [#492](https://github.com/anthropics/skills/issues/492) | 警告社区 Skill 滥用 `anthropic/` 命名空间，建议命名隔离 |
| **文档与教学** | [#1730](https://github.com/anthropics/skills/issues/1730) | 清理学院指南中的失效链接，提升文档可用性 |

---

## 3. 高潜力待合并 Skills（Top 4）

| PR 编号 | Skill | 亮点 | 预计影响 |
|---------|------|------|---------|
| **#2045** | webapp-testing | 彻底解决服务器泄漏与 shell 注入风险 | 提升测试稳定性与安全性 |
| **#1742** | mcp-builder | 完全适配 MCP 2.0 协议与自定义头配置 | 扩展 HTTP 客户端生态 |
| **#1298** | skill-creator | 修复 Windows 触发器评估与运行时失败处理 | 提升 Skill 创建工具鲁棒性 |
| **#2019** | xlsx | 修复工作表级定义名解析与外部链接误判 | 提升数据处理准确性 |

**链接**：[anthropics/skills PRs 列表](https://github.com/anthropics/skills/pulls?q=is%3Apr+is%3Aopen+sort%3Acomments-desc)

---

## 4. Skills 生态洞察

> **当前社区最集中的诉求：跨平台稳定性与安全性加固。**
> 
> 从 Top 20 PRs 看，大量工作集中在修复 Windows 兼容性、进程管理泄漏、命令注入风险以及协议版本升级（如 MCP 2.0）。同时，Issues 中关于企业协作、AI 质量门控和记忆管理的提案，表明社区正从“单工具可用”向“企业级安全与协作生态”演进。

**数据来源**：[anthropics/skills GitHub 仓库](https://github.com/anthropics/skills)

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
**日期：** 2026-12-30  
**来源：** github.com/github/copilot-cli

---

## 1. 今日速览

GitHub Copilot CLI 于 12 月 30 日发布 **v1.0.130-17** 版本，重点优化了 Fusion 响应速度并修复了会话恢复时的插件兼容性问题。社区活跃度持续高企，当前共有 22 个 Issues 在过去 24 小时内更新，主要聚焦于 MCP (Model Context Protocol) 远程连接稳定性、Windows/Linux 平台沙箱权限以及模型切换时的配置同步等核心体验问题。

---

## 2. 版本发布

**v1.0.130-17** (2026-12-30)

*   **【改进 Improved】**
    *   **Fusion 性能提升：** 当路由到支持 GPT 模型时，Fusion 开始处理首个提示词的速度显著加快。
*   **【修复 Fixed】**
    *   **会话恢复兼容性：** 即使安装的插件具有无效的 manifest JSON，也能在新会话和恢复的会话中正常启动健康扩展。
    *   **信用额度限制：** 修复了 AI 信用额度限制恢复后，Autopilot 立即停止会话的逻辑缺陷。

**v1.0.130-16** (2026-12-30)

*   **【改进 Improved】**
    *   **安装体积优化：** 大幅缩减了 Copilot CLI 在 macOS、Windows 和 Linux 上的下载及安装包体积。
*   **【修复 Fixed】**
    *   **上下文显示：** 修复了在发送第一条消息之前，CLI 页脚中上下文使用量显示不正确的问题。
    *   **索引速度：** 改进了 `/chronicle reindex` 在处理大型本地历史记录时的完成速度，并确保已完成的索引工作不会丢失。

---

## 3. 社区热点 Issues

以下选取了过去 24 小时内更新且关注度较高的 10 个 Issues：

1.  **[OPEN] Assistant text preceding a tool call is reclassified as reasoning (#4735)**
    *   **重要性：** 核心渲染逻辑缺陷。
    *   **摘要：** 当模型输出包含大量推理块、用户可见文本块和工具调用时，CLI 错误地将用户可见文本折叠进 "Thought" 区域，导致用户无法看到重要信息。
    *   **反应：** 5 个 👍。

2.  **[OPEN] Remote MCP transient 5xx marks server failed with no retry (#4466)**
    *   **重要性：** 关键连接稳定性问题。
    *   **摘要：** 远程 MCP 服务器在 `initialize` 阶段遇到临时 5xx 错误（如 502）后，会被永久标记为失败，且不会进行重试，导致会话无法建立。
    *   **反应：** 3 个评论。

3.  **[OPEN] Tool sandbox preflight fails on Ubuntu 26.04 (#5052)**
    *   **重要性：** 新系统平台兼容性。
    *   **摘要：** 在 Ubuntu 26.04 上，工具沙箱初始化失败，报错提示 `network.proxy` 需要 unprivileged user 和 network namespaces，尽管直接测试通过。
    *   **反应：** 3 个评论。

4.  **[OPEN] BYOK: Changing reasoning effort via /model sends stale value (#5776)**
    *   **重要性：** 自定义模型配置同步。
    *   **摘要：** 使用自定义 BYOK 提供商时，通过 `/model` 命令切换推理强度后，UI 更新了，但实际 API 请求仍发送旧的 `reasoning.effort` 值。
    *   **反应：** 2 个评论。

5.  **[OPEN] Billing-locked account blocks ALL local stdio MCP servers (#5879)**
    *   **重要性：** 账户权限与 MCP 生态。
    *   **摘要：** 账户处于计费锁定状态时，所有本地 stdio MCP 服务器被阻止连接，且错误信息被错误地标记为受托管策略阻止。
    *   **反应：** 1 个评论。

6.  **[OPEN] Cloud session via SDK times out (#5877)**
    *   **重要性：** 云端会话启动问题。
    *   **摘要：** 使用 Node SDK 创建云端会话时，65 秒后超时，报错 "remote sandbox ... CLI host did not connect in time"。
    *   **反应：** 0 个评论。

7.  **[OPEN] Runtime server never reaps bash tool shells causing EAGAIN (#5876)**
    *   **重要性：** 进程管理与资源泄漏。
    *   **摘要：** Runtime 进程不回收 bash 工具调用的僵尸进程，导致僵尸进程堆积（如 15 小时内产生 1940 个），最终导致 `fork` 失败。
    *   **反应：** 0 个评论。

8.  **[OPEN] Fusion High: Luna exhausts judge budget on reasoning (#5873)**
    *   **重要性：** 高级推理模式稳定性。
    *   **摘要：** 在 Fusion High 级联模式下，Luna 评估器在推理过程中耗尽了 4096 token 的预算，导致返回 `invalid_output`。
    *   **反应：** 0 个评论。

9.  **[CLOSED] Feature request: Persistent directory allow list across sessions (#3050)**
    *   **重要性：** 权限管理用户体验。
    *   **摘要：** 请求在会话间持久化目录允许列表，避免每次启动新会话都需要重新授权已批准的目录。该 Issue 已被关闭。
    *   **反应：** 1 个评论，14 个 👍。

10. **[OPEN] Repository hooks are skipped for subagents (#5874)**
    *   **重要性：** 安全与钩子机制。
    *   **摘要：** 当启用 `COPILOT_ALLOW_ALL=true` 时，`.github/hooks` 中的 `preToolUse` 钩子对主代理生效，但对子代理（subagent）无效，存在安全风险。
    *   **反应：** 0 个评论。

---

## 4. 重要 PR 进展

*过去 24 小时内暂无 Pull Requests 更新。*

---

## 5. 功能需求趋势

从 Issues 中提炼出的社区主要关注方向：

*   **MCP (Model Context Protocol) 稳定性：** 社区对远程 MCP 服务器连接、重试机制以及计费锁定状态下的 MCP 连接控制表现出高度关注。这是目前连接层最频繁的痛点。
*   **跨会话权限持久化：** 开发者强烈需要 `/add-dir` 或权限批准在会话重启后依然生效，目前的每次新会话重新授权极大地降低了工作效率。
*   **模型配置与 UI 同步：** 在切换模型、推理强度或使用自定义模型时，CLI 的配置项与实际 API 请求之间的同步问题频发。
*   **平台兼容性：** 新版 Windows 11 和 Ubuntu 26.04 的沙箱权限问题依然存在，社区期待针对新系统的适配更新。
*   **多工具共存：** 由于 Copilot CLI 与 Claude Code 等工具可能共享目录配置，开发者迫切需要一种方式来禁用 CLI 自动加载 `.claude` 目录下的配置，以避免冲突。

---

## 6. 开发者关注点

1.  **僵尸进程泄漏：** `Runtime server` 进程不回收子进程是长期运行环境中的严重隐患，可能耗尽系统资源。
2.  **编码丢失：** 编辑 Windows 1252 编码的文件时，Copilot CLI 强制将其转为 UTF-8，导致文件内容损坏，这是一个破坏性 Bug。
3.  **交互式终端体验：** 当权限提示框超出终端高度时，回车键失效，导致会话卡死，严重影响了非交互式脚本的使用。
4.  **Cloud Session 启动超时：** SDK 启动云端会话的稳定性较差，影响了依赖 CLI Runtime 的上层应用集成。

---
**分析师备注：** 社区反馈显示 Copilot CLI 正在快速迭代以支持更复杂的 Agent 和 MCP 生态，但在底层进程管理、跨平台兼容性以及多工具配置隔离方面仍有大量待解问题。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报
**日期：** 2026-12-30  
**分析对象：** [anomalyco/opencode](https://github.com/anomalyco/opencode)  
**分析师：** AI 开发工具技术分析师

---

## 1. 今日速览
OpenCode 在 2026 年 12 月 30 日迎来了 **v2.7.0** 版本发布，核心亮点是新增了在代码模式下调用 OpenCode API 的能力。同时，社区活跃度极高，今日新增 50 个 Issue 和 20 个 PR，主要围绕 Linux 平台的稳定性（死锁、崩溃、渲染问题）以及桌面端的交互体验优化。

---

## 2. 版本发布：v2.7.0
**发布时间：** 2026-12-30 (过去24小时)
**核心更新：**
*   **Code Mode API 增强**：脚本现在可以通过 `fetch("opencode:///api/...")` 调用白名单的 API 路由，由新的 `opencode_api` 权限控制。这极大地增强了在编辑器内自动调用 AI 服务的能力。
*   **依赖更新**：版本标签固定了 Rune 仓库的特定提交 (`68bbb641cc`)，该提交引入了新的光标闪烁钩子。

---

## 3. 社区热点 Issues (Top 10)
社区反馈主要集中在 Linux 平台的稳定性、桌面端渲染 Bug 以及模型行为控制上。

| Issue | 标题 | 重要性/反应 |
| :--- | :--- | :--- |
| [#70743](https://github.com/anomalyco/opencode/issues/70743) | **Server deadlocks in serve --service mode** | **P0 级严重 Bug**。Linux 下后台服务启动约 2 分钟后所有线程进入 `futex_do_wait` 状态，CPU 占用 0% 但服务无法响应，导致重启死循环。 |
| [#56862](https://github.com/anomalyco/opencode/issues/56862) | **Subagents failing with context compaction** | **高热度**。子代理在读取大文件时上下文压缩失败，导致上下文超限，影响复杂任务处理。 |
| [#54816](https://github.com/anomalyco/opencode/issues/54816) | **TUI: local Markdown links opened in browser** | **体验痛点**。在 TUI 中点击本地文件链接时错误地尝试通过 HTTP 打开，而非在编辑器中导航。 |
| [#51071](https://github.com/anomalyco/opencode/issues/51071) | **Subagent model overrides without auth** | **安全/控制问题**。子代理工具允许父模型在不经用户明确授权的情况下覆盖模型选择，存在潜在滥用风险。 |
| [#71923](https://github.com/anomalyco/opencode/issues/71923) | **Expose composer editing APIs for Desktop Rune** | **插件开发需求**。桌面端插件开发者急需获得模态编辑器的键盘和编辑 API，以便构建更丰富的编辑器体验。 |
| [#73703](https://github.com/anomalyco/opencode/issues/73703) | **SIGSEGV in bundled Bun 1.4.4 runtime** | **平台兼容性**。Linux 打包版本反复崩溃，需排查 Bun 运行时与系统的兼容性问题。 |
| [#74871](https://github.com/anomalyco/opencode/issues/74871) | **Embedded surface freeze permanently** | **桌面端 Bug**。Web 嵌入式交互在首次指针输入后永久冻结，严重影响插件交互体验。 |
| [#77243](https://github.com/anomalyco/opencode/issues/77243) | **Tool call waits 12 hours on invalid reply** | **超时机制缺陷**。本地 MCP 服务器返回无效 JSON 时，客户端没有及时报错而是进入 12 小时超时等待。 |
| [#71153](https://github.com/anomalyco/opencode/issues/71153) | **Opt-in strict mode for tool calls** | **功能增强需求**。希望为工具调用增加可选的严格模式，以防止模型在非严格模式下滥用工具。 |
| [#69370](https://github.com/anomalyco/opencode/issues/69370) | **Support projectless sessions with isolated workspaces** | **会话灵活性**。请求支持无项目根目录的会话，允许用户在沙盒环境中进行纯实验性开发。 |

---

## 4. 重要 PR 进展 (Top 10)
今日有多个关键 PR 已被合并或更新，主要修复了 v2.7.0 引入的回归问题，并增强了桌面端功能。

| PR | 标题 | 内容摘要 |
| :--- | :--- | :--- |
| [#77293](https://github.com/anomalyco/opencode/pull/77293) | **fix(core): keep @input examples in templates** | 修复了 Code Mode 在解析模板字符串和块注释时错误移除 `@input` 示例的问题。 |
| [#77291](https://github.com/anomalyco/opencode/pull/77291) | **fix(core): keep emoji whole when cutting titles** | 修复了侧边栏标题截断时导致 Emoji 变成孤立代理对（乱码）的 Bug。 |
| [#77290](https://github.com/anomalyco/opencode/pull/77290) | **fix(core): avoid splitting surrogate pairs** | 同样针对标题截断问题，使用 `TextBoundary.head` 确保不分割代理对。 |
| [#77289](https://github.com/anomalyco/opencode/pull/77289) | **fix(core): preserve input blocks inside templates** | 修复了代码模式解析器在遇到闭合标签时误删模板内容的逻辑错误。 |
| [#77286](https://github.com/anomalyco/opencode/pull/77286) | **fix(client,cli): leave unresponsive service running** | 修复了当后台服务响应缓慢时，CLI 强制替换服务导致现有会话丢失的问题。 |
| [#77292](https://github.com/anomalyco/opencode/pull/77292) | **fix(core): wait past shutdown deadline for sqlite** | 修复了服务重启时 SQLite 锁未释放导致的启动阻塞问题。 |
| [#77009](https://github.com/anomalyco/opencode/pull/77009) | **feat(desktop): add full panel focus mode** | **已合并**。为桌面端增加了“专注模式”，全屏显示面板，隐藏时间轴，提供沉浸式写作体验。 |
| [#77151](https://github.com/anomalyco/opencode/pull/77151) | **feat(desktop): add experimental voice-reactive dictation** | 桌面端新增实验性语音听写反馈功能，提升打字体验。 |
| [#72037](https://github.com/anomalyco/opencode/pull/72037) | **fix(core): reject orphaned OAuth credentials** | 修复了遗留的 OAuth 凭据在没有正确处理程序时被误解析的问题。 |
| [#77284](https://github.com/anomalyco/opencode/pull/77284) | **feat(ai): decouple @opencode/ai release** | 解耦了 AI 包的发布流程，增加了自动化的 Changelog 生成，便于独立维护。 |

---

## 5. 功能需求趋势
从 Issue 数据分析，社区开发者的关注点主要集中在以下几个方向：

1.  **多项目/多目录支持**：用户希望在单个会话中管理多个相关项目（如微服务架构），而不是局限于单一项目根目录。
2.  **桌面端交互增强**：对桌面端（Rune）的 UI/UX 提出了大量需求，包括模态编辑器 API、专注模式、拼写检查、以及修复 Web 嵌入式内容的渲染和交互问题。
3.  **会话与权限控制**：对会话隔离性（无项目会话）和权限粒度（如 `worktree_remove` 的权限隔离）的需求日益增长。
4.  **模型与工具调用稳定性**：关注模型工具调用的严格模式、上下文管理（压缩/超限）以及 MCP 服务的容错处理。

---

## 6. 开发者关注点
*   **Linux 平台稳定性**：这是目前反馈最集中的痛点。包括后台服务死锁、Bun 运行时崩溃、以及 Myanmar 文本渲染乱码等问题，严重影响了 Linux 用户的开发体验。
*   **开发工具链**：社区正在积极构建插件生态（如 Desktop Vim 插件），因此对暴露更多底层 API（如键盘、编辑器状态）的需求非常迫切。
*   **API 集成能力**：v2.7.0 的 Code Mode API 调用功能非常受期待，这被视为提升 OpenCode 作为“代码编辑器”而非单纯 AI 聊天工具的关键一步。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报
**日期**: 2026-12-30  
**来源**: [pi-mono](https://github.com/badlogic/pi-mono)

---

## 1. 今日速览
过去24小时内，Pi 社区活跃度持续走高，共处理了 50 个 Issues 和 2 个 Pull Requests。社区高度关注 **Windows 平台的兼容性与稳定性**（如 MSYS 环境识别、孤儿进程清理），同时 **Pi Roam** 功能（如 HTTPS 访问、原生终端集成、插件管理）成为新的开发热点。开发者在 AI 提示结构化、缓存机制优化及 MCP 协议支持上也提出了多项深度需求。

---

## 2. 版本发布
*无新 Release*

---

## 3. 社区热点 Issues

**1. Windows 环境支持与稳定性**
*   **#7547**: [OPEN] Windows sink-thread 使用指南与问题排查 (108 👍)
    *   **摘要**: 作为一个拥有海量开发者的平台，Windows 上的 Pi 运行方式多样，导致核心开发者难以确定精力应聚焦于修复 Bug、文档完善还是提升开箱即用体验。
    *   **重要性**: 核心生态问题，直接影响 Windows 用户基数。
*   **#9129**: [OPEN] Windows bash 超时导致管道进程孤立 (9 👍)
    *   **摘要**: Git for Windows 环境下，bash 命令超时未能正确终止整个管道，导致进程残留。
    *   **重要性**: 关键的功能 Bug，影响本地代码执行任务。

**2. Pi Roam 新功能与集成**
*   **#13445**: [OPEN] macOS: 打开自托管 Pi 的 HTTPS 地址 (6 👍)
    *   **摘要**: 请求在 Mac App 中添加“Open Pi at Address...”功能，支持通过 HTTPS 链接或设备分享链接打开会话。
    *   **重要性**: 提升远程协作与自托管体验的关键 UI 改进。
*   **#13847**: [CLOSED] Pi Roam: 从插件启动原生终端 (2 👍)
    *   **摘要**: 请求暴露 Web API，允许通过插件在特定文件夹直接启动内置终端。
    *   **重要性**: 极大增强插件与系统的交互能力。

**3. AI 交互与协议优化**
*   **#11071**: [OPEN] ai: 保留结构化 Provider 失败元数据 (13 👍)
    *   **摘要**: 需要在 `AssistantMessage` 中统一 HTTP 状态码、错误码及重试策略的契约，以便外部应用（如 Cherry Studio Mobile）进行故障诊断。
    *   **重要性**: 提升错误处理的标准化与可观测性。
*   **#13816**: [CLOSED] MCP: 修复 UTF-8 字符跨块截断问题 (2 👍)
    *   **摘要**: 修复 StdioTransport 中多字节字符在 stderr 流中可能被截断的问题。
    *   **重要性**: 关键的协议兼容性修复，防止乱码。

**4. 性能与缓存机制**
*   **#10956**: [OPEN] cacheWarming "idle" 模式失效 (25 👍)
    *   **摘要**: 当上下文包含自定义或压缩消息时，空闲缓存预热机制会静默停止，导致后续事件概率固定为 1。
    *   **重要性**: 影响长对话会话的上下文管理效率。

**5. 其他高频关注**
*   **#13852**: [OPEN] Pi 无法识别 MSYS2/UCRT64 为 POSIX 环境 (1 👍)
    *   **摘要**: 请求正确处理 Windows 下的 MSYS POSIX 环境，以便开发工具正常运行。
*   **#13832**: [CLOSED] streamProxy 忽略 SSE 数据字段空格 (2 👍)
    *   **摘要**: 修复 `data:{}` 和 `data: {}` 格式解析不一致导致文本丢失的问题。

---

## 4. 重要 PR 进展

1.  **#13850**: [CLOSED] feat(roam): 添加 Coding Rail 行扩展点
    *   **内容**: 为 Coding 应用的侧边栏添加了 `CodingRailRowExtensions`，允许插件在 Places 树的特定行前后插入自定义 UI。
    *   **影响**: 增强了 Pi Roam 和 Coding 应用的可扩展性。

2.  **#13814**: [CLOSED] feat(coding-agent): 暴露 ExtensionCommandContext 的 Prompt 来源
    *   **内容**: 修复了扩展命令无法区分调用来源的问题（TUI vs API），并暴露了 `options.source`。
    *   **影响**: 提升了命令系统的可编程性和调试能力。

---

## 5. 功能需求趋势

*   **跨平台一致性**: 社区频繁反馈 Windows (MSYS2/Git Bash) 和 macOS 下的终端交互差异，**Windows 生态支持**是当前最大的痛点。
*   **远程协作与自托管**: **Pi Roam** 相关需求激增，特别是 HTTPS 访问、会话分享、远程终端启动以及插件管理的安全性（密码/密钥管理）。
*   **数据与协议标准化**: 
    *   **AI 消息结构化**: 强烈要求在 `AssistantMessage` 中标准化 Provider 错误信息。
    *   **MCP 协议增强**: 关注多字节字符传输及 StdioTransport 的稳定性。
*   **性能与体验**: 关注长对话的缓存预热机制、以及 TUI 界面在处理大量工具调用时的显示优化。

---

## 6. 开发者关注点

*   **环境配置复杂性**: Windows 用户普遍感到配置路径和运行方式复杂，缺乏统一的最佳实践。
*   **进程管理**: Git Bash 环境下的进程清理（孤儿进程）和内存泄漏（Node.js 模块）是高频 Bug。
*   **UI/UX 细节**: TUI 界面在处理多字节字符（中文）时的渲染偏移、全屏模式下的滚动条对齐等问题仍需打磨。
*   **插件 API 透明度**: 开发者希望更清晰地了解 Prompt 模板是如何被注入和扩展的，以及命令是如何被触发的。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期：** 2026-12-30  
**来源：** [GitHub: QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)

---

## 1. 今日速览
- **版本迭代**：今日发布 `v0.34.1-preview.0` 预览版，主要修复了测试稳定性问题。
- **核心改进**：社区聚焦于 Web Shell 的响应式 UI 改进、Managed Agent 的跨工作区任务代理能力以及 CI 流水线的性能优化。
- **关键修复**：解决了多起 CI 失败问题，特别是 Windows 每日构建中的内存溢出和测试超时问题，以及 Web Shell 中背景任务更新遮挡主回答的 UI Bug。

---

## 2. 版本发布
### v0.34.1-preview.0 (2026-12-30)
本次预览版主要侧重于测试环境的稳定性修复。
- **修复**：解决了 `readonly-diagnosis` 和 `forbidden-tool process` 的测试超时与竞态条件问题。
- **更新**：SDK TypeScript 版本同步至 0.1.64，捆绑 CLI 版本为 0.34.0。

---

## 3. 社区热点 Issues

### 🔴 CI 稳定性与性能 (优先级 P1/P2)
1. **#18998** - [Tracking: E2E CI Pipeline Speed Optimization](https://github.com/QwenLM/qwen-code/issues/18998)
   - **重要性**：社区集体关注 CI 流水线耗时过长（45-50分钟），涉及缓存、测试结构和工作流优化，旨在提升开发效率。
2. **#22978** - [Windows Nightly: CLI Suite Stalls at First Failure](https://github.com/QwenLM/qwen-code/issues/22978)
   - **重要性**：自 12 月 25 日起，Windows 每日构建因 CI 配置问题（`--bail=1`）导致 61 个测试文件中仅执行第一个失败即停止，且常触达 120 分钟超时限制。
3. **#23150** - [Windows Script Tests Run Out of Memory](https://github.com/QwenLM/qwen-code/issues/23150)
   - **重要性**：Windows 脚本测试在运行 `serve-pair.test.js` 时因无限轮询导致内存溢出，影响了最新的测试分 lane 策略。

### 🐛 核心功能 Bug
4. **#23098** - [Mid-turn Queued Message Redeliver Loop](https://github.com/QwenLM/qwen-code/issues/23098)
   - **重要性**：P1 级 Bug，消息在代理未完成时进入队列并无限循环重发，严重影响会话体验。
5. **#23017** - [Image Replay Omission or Misordering](https://github.com/QwenLM/qwen-code/issues/23017)
   - **重要性**：图像重放机制在处理历史图像时可能遗漏或错位，影响视觉上下文的一致性。
6. **#23127** - [Managed Agent: Background Shell Blocks Later Turns](https://github.com/QwenLM/qwen-code/issues/23127)
   - **重要性**：Managed Agent 的后台 Shell 执行可能会阻塞后续回合，导致会话卡死。

### 🎨 UI/UX 体验
7. **#23152** - [Web Shell: Turn Collapse Hides Main Prompt Answer](https://github.com/QwenLM/qwen-code/issues/23152)
   - **重要性**：当背景任务通知在主回答显示后到达时，折叠视图会错误地隐藏主回答内容。
8. **#23077** - [Web Shell: Multi-question Card Footer Overflows](https://github.com/QwenLM/qwen-code/issues/23077)
   - **重要性**：窄侧边栏（~350px）下多问题卡片布局溢出，且按钮样式层级混乱。

### 🔐 安全与架构
9. **#22614** - [Private Security Report No Reply](https://github.com/QwenLM/qwen-code/issues/22614)
   - **重要性**：用户提交安全报告后未收到确认，询问提交修复的途径，涉及漏洞响应流程。
10. **#21209** - [ACP Protocol Package Sharing](https://github.com/QwenLM/qwen-code/issues/21209)
    - **重要性**：架构重构请求，旨在统一 `daemon`, `ACP bridge`, `serve` 和客户端之间的协议包，减少代码重复。

---

## 4. 重要 PR 进展

### 🚀 新功能开发
1. **#23167** - [feat(web-shell): Responsive HTML Artifact Preview](https://github.com/QwenLM/qwen-code/pull/23167)
   - **内容**：新增响应式 HTML 工件预览工作台，支持桌面/平板/移动端及自定义视口，完善刷新与源切换控制。
2. **#23166** - [feat(web-shell): Distinguish Artifact Sources and Snapshots](https://github.com/QwenLM/qwen-code/pull/23166)
   - **内容**：区分工件快照与当前工作区源，实现状态（当前/已更改/缺失/不可用）标记，并强制 SHA-256 验证。
3. **#23163** - [feat(web-shell): Confirm PR Body Dependencies](https://github.com/QwenLM/qwen-code/pull/23163)
   - **内容**：完善 PR 依赖确认机制，防止覆盖绑定，依赖于 PR #23009 和 #23145。
4. **#22906** - [feat(managed-agent): Cross-workspace Task Delegation](https://github.com/QwenLM/qwen-code/pull/22906)
   - **内容**：允许 Managed Agent 在不同工作区间委托任务，模仿 `qwen serve` 的会话委托行为。
5. **#22809** - [feat(managed-agent): Ephemeral GitHub Actions Runners](https://github.com/QwenLM/qwen-code/pull/22809)
   - **内容**：在配对的 Linux 主机上启用和耗尽临时 GitHub Actions 运行器，实现更灵活的资源管理。

### 🛠️ 修复与优化
6. **#23168** - [test(cli): Settle Cancelled Mock Streams](https://github.com/QwenLM/qwen-code/pull/23168)
   - **内容**：修复 CLI 流测试中取消流未正确结束的问题，防止 Promise 永久挂起。
7. **#23145** - [fix(core): Lock PR Bindings Before Deletion](https://github.com/QwenLM/qwen-code/pull/23145)
   - **内容**：在删除会话记录前锁定 PR 绑定，防止并发冲突导致的数据不一致（A8）。
8. **#23155** - [fix(web-shell): Keep Main Prompt Visible](https://github.com/QwenLM/qwen-code/pull/23155)
   - **内容**：修复背景任务更新遮挡主回答的问题，确保折叠视图下用户可见主响应。
9. **#23000** - [feat(core): Recovery After Uncertain Sub-session Dispatch](https://github.com/QwenLM/qwen-code/pull/23000)
   - **内容**：改进不确定分发的恢复机制，区分未发送提示与超时等待，提供只读恢复步骤。
10. **#23009** - [feat(session): Bind Exact Upstream to Delivery PR](https://github.com/QwenLM/qwen-code/pull/23009)
    - **内容**：允许会话为特定的交付 PR 绑定精确的上游链接，增强 PR 管理的精确性（A2）。

---

## 5. 功能需求趋势
- **Web Shell 体验升级**：高频请求集中在 UI 的响应式设计、布局溢出修复以及工件（Artifact）的快照与源管理上。
- **Managed Agent 能力增强**：社区强烈需求跨工作区的任务委托、后台 Shell 的稳定性以及对临时 GitHub Runner 的管理能力。
- **CI/CD 流水线优化**：开发者对缩短 CI 时间（目标 45-50 分钟 -> 更短）和修复 Windows 平台的测试稳定性有持续关注。
- **会话管理精细化**：对子会话的恢复、不可知分发的处理以及 PR 依赖绑定的精确控制需求增加。

---

## 6. 开发者关注点
- **Windows 平台兼容性**：大量 Issue 和 PR 涉及 Windows 特有的内存管理、路径处理和 UI 渲染问题，需要特别关注。
- **测试稳定性**：多个 CI 失败涉及测试的竞态条件（Flaky Tests）和超时问题，自动化修复机制正在介入。
- **会话持久化与并发**：随着会话复杂度增加，如何安全地处理并发会话删除、PR 绑定锁定以及消息重发逻辑是核心痛点。
- **安全性反馈**：安全报告的响应流程需要更透明和及时，以建立开发者对安全报告系统的信任。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI 社区动态日报（2026‑12‑30）

---

## 1️⃣ 今日速览  
- 本日社区活跃度最高，**7 条 PR** 获得更新，覆盖配置警告、会话恢复、跨语言文档、外部搜索后端等多项关键改进。  
- **2 条 Issue** 中，性能提升（git oxide 替代）和后台任务超时误报成为焦点，均得到广泛讨论。  

---

## 2️⃣ 版本发布  
> 本日暂无正式 Release。  

---

## 3️⃣ 社区热点 Issues  

| 编号 | 标题 / 标签 | 关键点 | 社区反馈 | 链接 |
|------|------------|--------|----------|------|
| **#5618** | `enhancement, performance` – Replace internal `git` CLI reads with gix (gitoxide) | 提议在即将到来的 **v0.11** 架构发布中，引入 **gitoxide**（gix）以提升 Git 操作的速度与可靠性，避免在补丁版中匆忙实现。 | 作者 LmeSzinc 已得到多位核心维护者认可，讨论集中在迁移成本与对旧版 MSRV 的影响。 | [GitHub Issue #5618](https://github.com/codewhale-hq/Codewhale/issues/5618) |
| **#8031** | `bug, needs-triage` – Background task marked as failed due to wall‑time timeout after its thread completed successfully | 背景任务在实际完成后仍因墙钟超时被错误标记为 **failed**，导致错误报告与实际运行状态不一致。 | 仅有创建者报告，尚未产生复现或讨论，急需 triage。 | [GitHub Issue #8031](https://github.com/codewhale-hq/Codewhale/issues/8031) |

> **说明**：本日 Issue 数量有限，已将全部 2 条列出，均为当前社区关注的热点。

---

## 4️⃣ 重要 PR 进展  

| 编号 | 标题 / 标签 | 主要改动 | 影响范围 | 链接 |
|------|------------|----------|----------|------|
| **#7993** (已关闭) | `fix(config)` – Warn that `[fleet.roles]` is ignored and drop its unused presets | 在 `config.toml` 中检测并提示无效的 `fleet.roles` 配置，防止用户误以为已生效。 | 全体用户的配置安全性提升。 | [PR #7993](https://github.com/codewhale-hq/Codewhale/pull/7993) |
| **#7996** | `area:localization, lang:zh` – Retire superseded guides & verify docs & release inventories | 清理已废弃的中文指南，统一文档与发布清单，防止误导。 | 中文社区文档质量显著提升。 | [PR #7996](https://github.com/codewhale-hq/Codewhale/pull/7996) |
| **#8030** | `fix` – Keep interrupted sessions visible in title search | 修复崩溃后会话搜索只显示已保存会话、丢失恢复标记的问题，确保“检查点会话”在 UI 中可见。 | 会话管理与恢复体验改善。 | [PR #8030](https://github.com/codewhale-hq/Codewhale/pull/8030) |
| **#8029** | `fix(command-contract)` – Roll token counts over to the next unit after rounding | 令 `format_tokens` 在四舍五入后自动切换单位（K → M → B），并去除不必要的小数位。 | token 显示更符合用户预期，尤其在大模型计费场景。 | [PR #8029](https://github.com/codewhale-hq/Codewhale/pull/8029) |
| **#8025** | `feat(web)` – Add SerpApi Google search as an opt‑in backend | 为 Web 模块引入 **SerpApi** 作为可选的 Google 搜索后端，提升搜索结果的准确性与速率。 | 开发者可自行开启，扩展搜索能力。 | [PR #8025](https://github.com/codewhale-hq/Codewhale/pull/8025) |
| **#8028** | `fix` – Recognise iTerm2 over SSH for desktop notifications | 修正在 SSH 环境下 iTerm2 终端的通知检测逻辑，使远程会话也能收到本地桌面提醒。 | 对使用 iTerm2 远程开发的用户友好度提升。 | [PR #8028](https://github.com/codewhale-hq/Codewhale/pull/8028) |
| **#8027** | `fix(mcp)` – Refuse to add a server under an existing name | 防止 `codewhale mcp add` 覆盖同名服务器配置，保留原有环境、头部信息与限额。 | 服务器管理安全性显著提升。 | [PR #8027](https://github.com/codewhale-hq/Codewhale/pull/8027) |

> **说明**：共计 7 条 PR，已全部列出，均涉及性能、可靠性或用户体验的关键改进。

---

## 5️⃣ 功能需求趋势  

| 方向 | 体现的 Issue / PR | 背后需求 |
|------|-------------------|----------|
| **性能与底层依赖** | Issue #5618（gitoxide 替代） | 更快的 Git 操作、降低 CLI 调用开销。 |
| **任务可靠性** | Issue #8031（后台任务误报） | 准确的任务状态反馈，避免误判导致的误操作。 |
| **配置可视化 & 警示** | PR #7993（fleet.roles 警告） | 防止配置沉默失效，引导用户正确使用。 |
| **跨平台通知** | PR #8028（iTerm2 over SSH） | 远程开发场景下的即时桌面提醒。 |
| **会话恢复** | PR #8030（中断会话显示） | 崩溃后仍能看到并恢复会话，提升容错。 |
| **计数展示精准化** | PR #8029（token 单位四舍五入） | 大模型计费、监控时的数值直观性。 |
| **多语言文档同步** | PR #7996（中文指南清理） | 保证不同语言的文档一致性，降低使用门槛。 |
| **外部服务集成** | PR #8025（SerpApi） | 为搜索、检索等功能提供可选的高质量后端。 |
| **服务器管理安全** | PR #8027（MCP 名称冲突） | 防止配置误覆盖，提升运维安全。 |

---

## 6️⃣ 开发者关注点（痛点 & 高频需求）  

1. **底层性能瓶颈** – 对 Git 操作的高频调用导致延迟，社区期待使用 `gitoxide` 等更轻量实现。  
2. **任务状态不一致** – 背景任务完成后仍被标记为超时失败，影响监控与调度逻辑。  
3. **配置误导** – 某些 `config.toml` 项未被实际读取，用户容易产生误解，需要明确警告或文档说明。  
4. **会话恢复不完整** – 崩溃后会话元数据丢失，导致 UI 中搜索不到已保存的会话。  
5. **跨终端/远程通知缺失** – iTerm2 通过 SSH 使用时通知失效，影响远程工作流。  
6. **计数显示不精准** – Token、字数等单位四舍五入后展示不符合直觉，尤其在计费场景。  
7. **多语言文档同步** – 中文文档仍指向已废弃的计划，需同步更新以避免信息错位。  
8. **外部搜索后端需求** – 部分用户希望使用更可靠的搜索服务（如 SerpApi），以提升检索质量。  
9. **服务器配置安全** – 添加同名服务器时的覆盖行为被认为危险，需加入冲突检测。  

> **总体建议**：后续里程碑（v0.11）应优先解决性能（gitoxide）和任务状态一致性两个核心痛点，同时继续完善配置验证、会话恢复以及跨平台通知的细节，以提升整体开发者体验。

--- 

*本报告基于 2026‑12‑29~2026‑12‑30 之间的 GitHub 活动生成，供 DeepSeek TUI 社区成员快速了解最新动向。*

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*