# AI CLI 工具社区动态日报 2026-12-07

> 生成时间: 2026-12-07 01:36 UTC | 覆盖工具: 9 个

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

⚠️ Skills 摘要生成失败。

---

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报
**日期**: 2026-12-07
**数据来源**: [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

---

## 1. 今日速览
今日发布 `v0.73.0-nightly.20261207`，主要修复了会话管理、终端兼容性及依赖更新等基础问题。社区焦点集中在 **Agent（智能体）稳定性** 与 **工具执行安全** 上，多个 P1/P2 级 Bug 报告涉及 Agent 挂起、恢复机制失效及沙箱行为异常，反映出复杂任务执行中的健壮性挑战。

---

## 2. 版本发布
**v0.73.0-nightly.20261207.g8ba1fdb29**
*   **全量更新**: [GitHub Compare](https://github.com/google-gemini/gemini-cli/compare/v0.73.0-nightly.20261206.g8ba1fdb29...v0.73.0-nightly.20261207.g8ba1fdb29)
*   **核心更新**:
    *   **会话管理**: 修复了短 ID 或含连字符 ID 的会话无法被删除或恢复的问题 (`#30661`)。
    *   **兼容性**: 修复了非交互模式下跳过终端颜色/256色检测警告的问题 (`#30660`)。
    *   **依赖更新**: 升级了 66 个 npm 依赖包，包括 `simple-git`、`@octokit/rest` 等 (`#30659`)。

---

## 3. 社区热点 Issues (Top 10)

1.  **[P1] Subagent 恢复机制失效，误报 GOAL 成功** (#22323)
    *   **摘要**: `codebase_investigator` 子代理在达到最大轮次限制时，错误地报告状态为 `GOAL success`，导致中断信息被隐藏。
    *   **重要性**: 核心功能逻辑缺陷，影响代码库调查的准确性。
    *   **反应**: 14 条评论，2 个点赞。

2.  **[P1] Generalist Agent 永久挂起** (#21409)
    *   **摘要**: 当 CLI 委托给 Generalist Agent 时（如创建文件夹），进程会永久卡住，需手动取消。
    *   **重要性**: 严重阻塞用户日常交互，影响工具可用性。
    *   **反应**: 8 条评论，8 个点赞。

3.  **[P2] 利用模型原生 Bash 能力 (Zero-Dependency OS Sandboxing)** (#19873)
    *   **摘要**: 建议利用 Zero-Dependency OS Sandboxing 和意图路由，让模型更安全地使用原生 POSIX 工具链。
    *   **重要性**: 涉及架构升级，旨在平衡模型能力与执行安全。
    *   **反应**: 9 条评论，1 个点赞。

4.  **[P2] Browser Agent 忽略配置覆盖** (#22267)
    *   **摘要**: Browser Agent 完全忽略 `settings.json` 中的 `maxTurns` 等配置覆盖。
    *   **重要性**: 用户无法自定义行为，导致配置失效。
    *   **反应**: 5 条评论。

5.  **[P2] Browser Agent 在 Wayland 下失败** (#21983)
    *   **摘要**: 在 Wayland 环境下，browser subagent 无法正常工作。
    *   **重要性**: 多图形环境兼容性问题。
    *   **反应**: 4 条评论，1 个点赞。

6.  **[P2] Agent 不够频繁使用 Skills 和 Sub-agents** (#21968)
    *   **摘要**: 观察 Agent 在自主任务中很少主动调用自定义技能（如 git/gradle），需手动指令才生效。
    *   **重要性**: 暴露了 Agent 自主决策与工具编排能力的不足。
    *   **反应**: 7 条评论。

7.  **[P2] Agent 产生随机位置的临时脚本** (#23571)
    *   **摘要**: 模型倾向于在多个目录生成临时脚本，导致工作区清理困难。
    *   **重要性**: 影响开发环境的整洁度与版本控制。
    *   **反应**: 4 条评论。

8.  **[P2] > 128 个工具时遇到 400 错误** (#24246)
    *   **摘要**: 当可用工具超过 128 个时，CLI 遇到 400 错误。
    *   **重要性**: 反映了在复杂工具集下的扩展性瓶颈。
    *   **反应**: 3 条评论。

9.  **[P2] Agent 应停止/劝阻破坏性行为** (#22672)
    *   **摘要**: 在复杂 Git 操作中，模型偶尔会使用 `git reset --force` 等危险命令，缺乏安全护栏。
    *   **重要性**: 安全与稳定性关键点。
    *   **反应**: 3 条评论，1 个点赞。

10. **[P2] get-shit-done 输出钩子导致崩溃** (#22186)
    *   **摘要**: 在生成用户摘要时，CLI 进程崩溃。
    *   **重要性**: 交互体验中的严重 Bug。
    *   **反应**: 3 条评论。

---

## 4. 重要 PR 进展 (Top 10)

1.  **[Fix] 支持删除短 ID 或含连字符的会话** (#30661)
    *   **内容**: 修复了 `--session-id` 创建的会话在 `--delete-session` 或 `/resume` 中无法识别的问题。
2.  **[Fix] 非交互模式下跳过终端兼容性警告** (#30660)
    *   **内容**: 优化了在 `--prompt` + JSON 模式下的输出体验，移除了无关的终端检测警告。
3.  **[Chore] 依赖更新** (#30659)
    *   **内容**: 大规模更新 npm 依赖，涉及 `simple-git`, `@octokit/rest`, `vitest` 等，提升包安全性与功能。
4.  **[Feat] 添加性能与内存调查 Skills** (#23446)
    *   **内容**: 新增 `memory-investigator` 等 Skills，支持自动堆内存泄漏检测。
5.  **[Fix] 修正 Shell 沙箱拒绝启发式逻辑** (#30512)
    *   **内容**: 修复了退出码检查中的 `null` 判断错误，可能导致误判工具调用被拒绝。
6.  **[Feat] 识别 Gemini 4 模型** (#30614)
    *   **内容**: 新增 `isGemini4Model` 等函数，支持 `gemini-4-*` 系列新模型的特性识别。
7.  **[Fix] 替换已退役的模型引用** (#30616)
    *   **内容**: 将内部工具中的 `gemini-3-pro-preview` 替换为 `gemini-3.1-pro-preview`。
8.  **[Fix] MCP 协议版本转发** (#30504)
    *   **内容**: 修复了 `McpComplianceTransport` 未正确转发 `setProtocolVersion` 导致请求头缺失的问题。
9.  **[Docs] 文档化外部 CLI Agent 调用** (#30603)
    *   **内容**: 补充了如何通过 `!{...}` 机制调用外部终端 Agent 的文档，解决了交互阻塞和输出流问题。
10. **[Fix] 修复 A2A 服务器设置路径** (#30513)
    *   **内容**: 修正了系统默认设置与用户设置的加载逻辑，确保策略正确应用。

---

## 5. 功能需求趋势

基于 Issues 数据分析，当前社区关注的核心方向如下：

*   **Agent 自主性与工具编排**:
    *   **高频痛点**: Agent 缺乏主动使用 Skills 和 Sub-agents 的能力 (#21968)，且在复杂操作中容易误用破坏性命令 (#22672)。
    *   **优化方向**: 提升 Agent 对工具的感知力，增强任务拆解的自主性。
*   **执行安全与沙箱控制**:
    *   **高频痛点**: Agent 生成随机位置脚本 (#23571)、沙箱拒绝策略误判 (#30512)、以及浏览器 Agent 在特定环境下的失效 (#21983)。
    *   **优化方向**: 引入 Zero-Dependency OS Sandboxing (#19873)，增强执行意图路由。
*   **AST (抽象语法树) 感知工具**:
    *   **趋势**: 社区正在积极评估 AST-aware 工具（如 `glyph`, `tilth`）用于代码库映射和文件读取，以减少 Token 消耗和上下文噪音 (#22745, #22747)。
*   **多模型支持**:
    *   **趋势**: 快速适配新模型生态，如将退役模型替换为 `gemini-4` 系列 (#30614)，并探索利用原生 Bash 能力。

---

## 6. 开发者关注点

1.  **稳定性是首要挑战**: 开发者反馈 Agent 在执行复杂任务时（如 Git 操作、文件夹创建）经常卡死或产生不可预期的副作用，**健壮性** 和 **异常处理** 是当前最迫切的需求。
2.  **配置与状态管理**: 频繁出现配置覆盖不生效（如 `settings.json`）、会话 ID 识别错误、以及 Agent 自身状态追踪困难的问题。
3.  **上下文效率**: 如何在保持 Agent 能力的同时降低 Token 消耗，以及如何让 Sub-agent 的轨迹对用户可见以便调试，是重要的改进点。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期**: 2026-12-07
**来源**: github.com/github/copilot-cli

---

## 1. 今日速览
过去24小时内社区主要聚焦于 **桌面端会话稳定性** 和 **Ubuntu 系统兼容性** 问题。多个用户反馈在桌面应用从 1.5.0 升级到 1.6.x 后，新会话启动频繁出现“沙箱配置超时”错误；同时，Linux 平台下的密钥链支持存在严重缺陷，导致用户无法正常认证。此外，终端渲染和模型路由的若干边缘 Bug 也引发了讨论。

---

## 2. 版本发布
**无新版本发布**。目前社区活跃度集中在现有版本的 Bug 修复与功能优化讨论上。

---

## 3. 社区热点 Issues

### 🔴 紧急/高优先级
1. **[Linux] Ubuntu 密钥链支持已损坏** (#2165)
   - **重要性**: 核心认证流程故障，严重影响 Linux 用户使用体验。
   - **状态**: OPEN | 8 评论 | 23 👍
   - **摘要**: 文档描述与实际行为不符，且当 `secret-tool` 未安装时，安装流程存在错误，导致密钥链功能失效。

2. **[Desktop] 新会话启动失败：沙箱配置超时** (#5686)
   - **重要性**: 重大回归问题，导致大量用户无法创建新会话。
   - **状态**: OPEN | 0 评论
   - **摘要**: 自桌面应用更新至 1.6.x 后，约 50% 的新会话启动时出现 "Timed out applying the Sandbox configuration" 错误。

### 🟡 体验/功能优化
3. **[Desktop] Fusion 模式未显示当前使用的模型** (#5688)
   - **重要性**: 影响用户对自动路由模型的透明度。
   - **状态**: OPEN | 0 评论
   - **摘要**: 在 Copilot Fusion (Auto) 模式下，用户无法在界面上看到当前具体切换到了哪个底层模型。

4. **[CLI] `copilot --version` 释放大量资源** (#5685)
   - **重要性**: 影响启动性能和磁盘占用。
   - **状态**: OPEN | 0 评论
   - **摘要**: 命令行执行版本检查时会解压 328MB 的缓存文件，即使该命令不需要读取这些文件。

5. **[Terminal] ANSI 转义序列在 PTY 边界解析错误** (#2103)
   - **重要性**: 导致终端输出乱码，影响可读性。
   - **状态**: CLOSED | 1 评论
   - **摘要**: 当 ANSI 转义序列跨越 PTY 读取边界时，部分字符（如 URL 超链接文本）会泄漏到输出中。

6. **[Terminal] 滚动时输出导致时间轴跳变** (#5533)
   - **重要性**: 影响多轮对话中的阅读体验。
   - **状态**: CLOSED | 1 评论
   - **摘要**: 当用户向上滚动查看历史消息时，随着新输出到达，时间轴会自动跳回底部，打断阅读流。

### 🟢 插件与工具链
7. **[Plugins] 技能列表与重载不一致** (#3643)
   - **重要性**: 技能管理功能不稳定。
   - **状态**: CLOSED | 1 评论
   - **摘要**: 使用 `/skills reload` 后，列表显示有新技能，但实际 `list` 命令却看不到该技能。

8. **[Input] 历史记录中的文件引用导致输入卡顿** (#2145)
   - **重要性**: 交互体验 Bug。
   - **状态**: CLOSED | 1 评论
   - **摘要**: 如果聊天历史中包含 `@(filename)`，使用方向键浏览历史时会导致界面卡死。

9. **[Triage] Gemini 4 Neon 模型参数解析异常** (#5690)
   - **重要性**: 新模型支持存在类型转换 Bug。
   - **状态**: OPEN | 0 评论
   - **摘要**: 在 `gemini-4-neon` 模型下，`additionalProperties` 中的数组对象有时会被解析为 `null` 或数字。

10. **[Triage] Task 工具启动不存在的模型** (#5689)
    - **重要性**: 模型管理逻辑错误。
    - **状态**: OPEN | 0 评论
    - **摘要**: `task` 工具允许传入 Schema 中不存在的模型名称，导致后台代理启动后立即报错。

---

## 4. 重要 PR 进展
过去 24 小时内无活跃 Pull Request 更新。

---

## 5. 功能需求趋势

*   **桌面端体验优化**:
    *   **会话稳定性**: 需要修复 1.6.x 版本的沙箱配置超时问题。
    *   **可见性**: 用户强烈要求在 Fusion 模式下显示当前路由的具体模型。
*   **终端渲染与交互**:
    *   **输出质量**: 关注 ANSI 转义序列的精确解析，防止 URL 或格式代码泄漏。
    *   **滚动体验**: 需要解决多轮对话中时间轴自动跳动的现象。
*   **系统兼容性**:
    *   **Linux**: 密钥链集成是目前 Linux 用户的最大痛点。
    *   **启动性能**: 减少 `--version` 等命令的资源开销。

---

## 6. 开发者关注点

1.  **安装与认证**: Linux 用户的密钥链支持存在严重缺陷，安装文档与实际行为不符。
2.  **性能瓶颈**: 桌面应用更新后引入了显著的启动延迟和沙箱配置超时问题。
3.  **模型边界情况**: 新模型（如 Gemini 4 Neon）在处理复杂参数结构（嵌套数组、映射）时存在类型解析 Bug。
4.  **技能管理**: 技能重载机制的可靠性需要加强，确保文件系统变更能被正确感知。
5.  **交互细节**: 输入历史和输出渲染的微小细节（如光标位置、格式化）直接影响用户满意度。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 (2026-12-07)

## 1. 今日速览
今日 OpenCode 仓库暂无新版本发布。社区活跃度集中在 Free Tier 免费额度问题、Windows 环境下的兼容性（Smart App Control、终端闪烁）以及桌面端交互体验的优化上。同时，核心库的内部重构和清理工作也在稳步推进。

## 2. 版本发布
**无**

## 3. 社区热点 Issues

1.  **[OPEN] [zen] Free tier issues: read this first, then post your report here**
    *   **热度**: 443 评论
    *   **重要性**: 核心基础设施。这是 Free Tier 用户最集中的反馈入口，涉及额度重置、每日配额限制等关键问题，直接影响到大量免费用户的日常使用体验。
    *   **链接**: [Issue #59387](https://github.com/anomalyco/opencode/issues/59387)

2.  **[OPEN] Windows: every spawned console process flashes a black window**
    *   **热度**: 23 评论
    *   **重要性**: 用户体验。在 Windows 上，`git.exe` 等进程每秒闪烁一次黑窗口，严重影响视觉体验。这是一个长期存在的 UI 烦扰问题。
    *   **链接**: [Issue #52266](https://github.com/anomalyco/opencode/issues/52266)

3.  **[OPEN] [FEATURE]: Add Support for MCP Apps in the desktop app**
    *   **热度**: 17 评论, 62 👍
    *   **重要性**: 生态集成。随着 MCP (Model Context Protocol) 的成熟，社区强烈需求桌面端支持 MCP Apps，以扩展 Agent 的能力边界。
    *   **链接**: [Issue #10884](https://github.com/anomalyco/opencode/issues/10884)

4.  **[OPEN] [bug, core, 2.0, reproduced] OPENCODE_CONFIG_DIR replaces global config**
    *   **热度**: 12 评论
    *   **重要性**: 配置管理。v2.0 版本引入了配置目录解析逻辑的变更，可能导致用户自定义配置覆盖全局配置，影响服务器的配置一致性。
    *   **链接**: [Issue #32825](https://github.com/anomalyco/opencode/issues/32825)

5.  **[OPEN] [reproduced] Subagents kept failing with context compaction**
    *   **热度**: 11 评论
    *   **重要性**: Agent 逻辑。子代理在处理大文件时，上下文压缩逻辑出现异常（如 116.3K in -> 1.1K out），导致任务执行失败。
    *   **链接**: [Issue #56862](https://github.com/anomalyco/opencode/issues/56862)

6.  **[OPEN] [type/feature, area/tui, version/v2, platform/windows] Explain the "*" external-directory prompt**
    *   **热度**: 8 评论
    *   **重要性**: 命令行交互。Shell 扫描器无法分析外部命令时显示 `*`，用户对此感到困惑，需要更清晰的文档说明。
    *   **链接**: [Issue #67371](https://github.com/anomalyco/opencode/issues/67371)

7.  **[OPEN] [type/feature, area/desktop, version/v2, platform/windows] Collapsible provider groups in desktop model picker**
    *   **热度**: 6 评论
    *   **重要性**: 桌面端 UI。V2 桌面应用模型选择器按提供商分组，但无法折叠/展开，导致长列表难以浏览，影响模型切换效率。
    *   **链接**: [Issue #68724](https://github.com/anomalyco/opencode/issues/68724)

8.  **[OPEN] [type/bug, status/repro-simulated, area/sessions-storage, version/v2, platform/linux] session: password-protected PDF attachment bricks session**
    *   **热度**: 2 评论
    *   **重要性**: 数据持久化。在 Anthropic 模型下发送受密码保护的 PDF 会导致会话永久卡死，且 PDF 会在后续请求中不断重试发送。
    *   **链接**: [Issue #68744](https://github.com/anomalyco/opencode/issues/68744)

9.  **[OPEN] [type/bug, area/core, version/v2, platform/windows] Subagent auto-compacts before its first step**
    *   **热度**: 2 评论
    *   **重要性**: 会话管理。子代理在发送提示后立即进行自动压缩，导致摘要中丢失提示内容，Agent 失去任务目标。
    *   **链接**: [Issue #68782](https://github.com/anomalyco/opencode/issues/68782)

10. **[OPEN] [type/bug, area/desktop, version/v2, platform/linux] desktop: main process leaks inotify instances on KDE**
    *   **热度**: 2 评论
    *   **重要性**: 系统资源。桌面端在 KDE 环境下会持续泄漏 inotify 实例，最终耗尽系统限制导致应用崩溃。
    *   **链接**: [Issue #64914](https://github.com/anomalyco/opencode/issues/64914)

## 4. 重要 PR 进展

1.  **[CLOSED] fix(core): omit undefined permission metadata**
    *   **作者**: S1LentH3arT
    *   **内容**: 修复了权限元数据中包含 `undefined` 值时的 JSON 编码问题，确保权限请求的正确性。
    *   **链接**: [PR #48495](https://github.com/anomalyco/opencode/pull/48495)

2.  **[CLOSED] refactor(core): simplify environment, machine, and sdk internals**
    *   **作者**: kitlangton
    *   **内容**: 对 `packages/core` 中的环境、机器和 SDK 内部进行了重构和边缘情况加固，提升了代码可维护性。
    *   **链接**: [PR #68802](https://github.com/anomalyco/opencode/pull/68802)

3.  **[OPEN] fix(core): rebuild the Code Mode catalog as blocks with exact updates**
    *   **作者**: rekram1-node
    *   **内容**: 修复了 Code Mode 目录的更新逻辑，确保更新后的目录状态与全新加载的目录完全一致，解决了计数过期和状态不一致的问题。
    *   **链接**: [PR #68798](https://github.com/anomalyco/opencode/pull/68798)

4.  **[OPEN] refactor(core): release stale REPL, Claude session, and live step entries**
    *   **作者**: Hona
    *   **内容**: 清理了进程全局注册表中的过时条目（REPL、会话、步骤），修复了内存泄漏和潜在的内存占用问题。
    *   **链接**: [PR #68799](https://github.com/anomalyco/opencode/pull/68799)

5.  **[OPEN] fix(cli-rs): wait out a lock directory Windows is still deleting**
    *   **作者**: simonklee
    *   **内容**: 在 Windows 上实现了对锁目录的等待机制，解决了文件删除未完成导致的竞态条件问题。
    *   **链接**: [PR #68795](https://github.com/anomalyco/opencode/pull/68795)

6.  **[OPEN] feat(nix): add NixOS module for declarative opencode server instances**
    *   **作者**: gerrydoro
    *   **内容**: 新增 NixOS 模块，允许用户以声明式的方式将 `opencode serve` 作为 systemd 服务运行。
    *   **链接**: [PR #68796](https://github.com/anomalyco/opencode/pull/68796)

7.  **[OPEN] docs: add AI Meter to ecosystem projects**
    *   **作者**: dichiara19
    *   **内容**: 文档更新，在生态项目表中添加了 AI Meter 的说明，这是一个 Windows 11 任务栏应用，用于读取会话使用情况。
    *   **链接**: [PR #68792](https://github.com/anomalyco/opencode/pull/68792)

8.  **[OPEN] fix(core): reload agents and commands edited through a symlinked directory**
    *   **作者**: argszero
    *   **内容**: 修复了通过符号链接编辑 Agents 和 Commands 时无法重新加载的问题，增强了配置管理的灵活性。
    *   **链接**: [PR #68790](https://github.com/anomalyco/opencode/pull/68790)

9.  **[OPEN] fix(core): accept Unicode dashes inside PowerShell string literals**
    *   **作者**: falai779
    *   **内容**: 修复了 PowerShell 解析器拒绝包含 Unicode 破折号（如 en dash）的命令的问题，提升了脚本解析的健壮性。
    *   **链接**: [PR #68738](https://github.com/anomalyco/opencode/pull/68738)

10. **[CLOSED] fix(core): drop assistant turns with no provider content at the ai-sdk wire boundary**
    *   **作者**: jpvelasco
    *   **内容**: 修复了 AI SDK 路由边界处发送空内容助手回合的问题，解决了严格提供商（如 Bedrock、DeepSeek）返回 400 错误导致会话崩溃的问题。
    *   **链接**: [PR #56942](https://github.com/anomalyco/opencode/pull/56942)

## 5. 功能需求趋势

*   **桌面端体验优化**：社区对桌面应用 UI 的关注度极高，特别是模型选择器的分组折叠功能、TUI 的命令面板交互以及文件路径跳转的准确性。
*   **MCP 协议支持**：随着 MCP Apps 稳定性提升，社区对桌面端原生支持 MCP 的需求激增，这被视为扩展 AI 能力的重要方向。
*   **Linux 系统兼容性**：Linux (特别是 KDE) 下的资源泄漏问题（inotify、后台进程）和特定场景（PDF 附件、符号链接）的 bug 反馈较多，显示 Linux 用户群体在增长但稳定性仍需打磨。
*   **配置管理精细化**：用户希望拥有更细粒度的配置控制，例如显式的模型白名单、配置目录的灵活替换等。

## 6. 开发者关注点

*   **Windows 环境下的安全软件冲突**：Smart App Control (SAC) 和 Windows Defender 正在成为阻碍 OpenCode 在 Windows 上运行的隐形杀手，导致 `rg.exe` 和 `opencode-pty.exe` 被拦截。
*   **上下文管理的稳定性**：无论是子代理还是普通会话，上下文压缩（Context Compaction）在处理大文件时表现不稳定，容易导致数据丢失或会话中断。
*   **会话持久化与恢复**：密码保护的附件导致会话卡死、会话历史错误重试、以及工作树（Detached HEAD）的提交行为不可控，这些都会破坏开发者的工作流连贯性。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报
**日期**: 2026-12-07  
**仓库**: badlogic/pi-mono  
**分析师**: AI 开发工具技术分析师

---

## 1. 今日速览
社区活跃度较高，今日共更新 23 个 Issues 和 4 个 PR。**Pi 1.8.0 版本**在处理大模型上下文（6600+ 模型列表）启动时出现严重的性能退化问题（呈二次方增长），同时多个 MCP（Model Context Protocol）相关的 Bug 和安全补丁（WebSocket CVE）得到修复。社区对于 **多模态输入支持**（视频/音频）及 **编辑器交互优化** 表现出持续的兴趣。

---

## 2. 版本发布
*   **无新版本发布** (过去24小时内无 Releases)。

---

## 3. 社区热点 Issues (Top 10)

1.  **[Open] 支持视频/音频内容在 Prompt 命令中**
    *   **重要性**: 🌟🌟🌟🌟🌟
    *   **摘要**: 社区强烈希望扩展 `prompt` RPC 命令，使其不仅能处理图片，还能支持视频和音频，以适配 GPT-4o、Gemma 4 等多模态模型。
    *   **链接**: [Issue #3200](https://github.com/earendil-works/pi/issues/3200)

2.  **[Bug] 扩展注册的 Provider 会间歇性忽略默认配置**
    *   **重要性**: 🌟🌟🌟🌟
    *   **摘要**: 当通过扩展注册新的 Provider 时，Pi 会静默回退到另一个 Provider 的默认模型，而不是使用用户在 `settings.json` 中配置的默认值。
    *   **链接**: [Issue #8810](https://github.com/earendil-works/pi/issues/8810)

3.  **[Bug] 启动时间随自定义模型数量呈二次方增长**
    *   **重要性**: 🌟🌟🌟🌟
    *   **摘要**: 在 Raspberry Pi 4 上，当 `models.json` 包含约 6,600 个模型时，启动时间超过 3 分钟。性能分析显示 `findModelDefaults` 是主要瓶颈。
    *   **链接**: [Issue #12867](https://github.com/earendil-works/pi/issues/12867)

4.  **[Bug] OpenAI Codex 直连 SSE 在约 900 秒后断开**
    *   **重要性**: 🌟🌟🌟
    *   **摘要**: 在 Pi 1.8.0 中，长时间运行的流式请求会在 900 秒左右触发 `UND_ERR_SOCKET` 错误并关闭连接。
    *   **链接**: [Issue #12865](https://github.com/earendil-works/pi/issues/12865)

5.  **[Closed] TUI 终端滚动在 1.x 版本变卡**
    *   **重要性**: 🌟🌟🌟
    *   **摘要**: 用户反馈 Pi 1.8.0 的原生滚动回退功能不如 v0.99.2 流畅，社区呼吁恢复早期的平滑滚动体验。
    *   **链接**: [Issue #12862](https://github.com/earendil-works/pi/issues/12862)

6.  **[Closed] TUI Markdown 链接点击失败 (macOS)**
    *   **重要性**: 🌟🌟
    *   **摘要**: 在 Pi 1.2.0 中，Cmd-点击相对路径的 Markdown 链接会因 OSC 8 目标错误而无法打开文件。
    *   **链接**: [Issue #10993](https://github.com/earendil-works/pi/issues/10993)

7.  **[Closed] 缺少 Redo 操作 (Ctrl+Shift+Z)**
    *   **重要性**: 🌟🌟
    *   **摘要**: 在未发送的 Prompt 编辑器中，用户无法执行重做操作，仅能无限 Undo。
    *   **链接**: [Issue #12876](https://github.com/earendil-works/pi/issues/12876)

8.  **[Closed] MCP OAuth 重试逻辑错误**
    *   **重要性**: 🌟🌟
    *   **摘要**: `authorizeMcp` 在遇到 `invalid_client` 等错误时，会重置所有工作 Token 并导致授权流程失败。
    *   **链接**: [Issue #12873](https://github.com/earendil-works/pi/issues/12873)

9.  **[Closed] OSC 7577 信号关闭退出码为 0 导致 Resume 失败**
    *   **重要性**: 🌟
    *   **摘要**: 某些终端（如 herdr-core）将退出码 0 视为正常退出，从而丢弃了 Pi 发送的恢复命令。
    *   **链接**: [Issue #12842](https://github.com/earendil-works/pi/issues/12842)

10. **[Closed] 依赖安全更新 (ws, minimatch)**
    *   **重要性**: 🌟
    *   **摘要**: 修复了 `ws` 和 `minimatch` 的 CVE 漏洞，防止内存耗尽攻击。
    *   **链接**: [Issue #12870](https://github.com/earendil-works/pi/issues/12870)

---

## 4. 重要 PR 进展 (Top 10)

1.  **[Closed] OpenAI Responses API 工具结果规范化**
    *   **摘要**: 修复了上游 API 验证错误，确保工具返回的输出符合字符串或数组的格式要求。
    *   **链接**: [PR #12877](https://github.com/earendil-works/pi/pull/12877)

2.  **[Closed] 子代理模型转发逻辑修复**
    *   **摘要**: 修复了子代理在 `--no-extensions` 模式下错误继承扩展注册的 Provider 模型的问题。
    *   **链接**: [PR #12859](https://github.com/earendil-works/pi/pull/12859)

3.  **[Open] 从备份恢复 Pi (Onboarding 流程)**
    *   **摘要**: 实现了在设置向导中从备份恢复完整 Pi 配置的功能，提升了用户迁移体验。
    *   **链接**: [PR #12825](https://github.com/earendil-works/pi/pull/12825)

4.  **[Open] Google AI Ultra 计划支持**
    *   **摘要**: 提议为 Pi 添加对 Google AI Ultra 计划的支持，需配置 `GOOGLE_ULTRA_API_KEY`。
    *   **链接**: [PR #12614](https://github.com/earendil-works/pi/pull/12614)

5.  **[Closed] llama.cpp Provider 思考模式支持**
    *   **摘要**: 补全了 `llama.cpp` Provider 在卸载模型时丢失 `reasoning_effort` 和思考内容的 Bug。
    *   **链接**: [Issue #10702](https://github.com/earendil-works/pi/issues/10702)

6.  **[Closed] 添加 SubQ Provider (4M 上下文)**
    *   **摘要**: 将 SubQ (Savant) 作为内置 Provider 添加，支持 400 万 Token 超长上下文。
    *   **链接**: [Issue #12860](https://github.com/earendil-works/pi/issues/12860)

7.  **[Closed] TUI 思考块折叠优化**
    *   **摘要**: 允许用户配置在流式传输时实时显示思考块，并在结束后自动折叠。
    *   **链接**: [Issue #12871](https://github.com/earendil-works/pi/issues/12871)

8.  **[Closed] TUI ANSI 代码长度计算 Bug**
    *   **摘要**: 修复了 `ansiCodeLength` 函数对 CSI 序列末尾字符的误判，导致可见文本被吞没。
    *   **链接**: [Issue #12872](https://github.com/earendil-works/pi/issues/12872)

9.  **[Closed] 无损归档移交功能**
    *   **摘要**: 实现了基于 Apache-2.0 许可的无损上下文移交机制，替代有损的 LLM 总结。
    *   **链接**: [Issue #12866](https://github.com/earendil-works/pi/issues/12866)

10. **[Closed] 依赖类型定义兼容性修复**
    *   **摘要**: 修复了 `@types/node` >= 25 引入的 `path.PlatformPath` 兼容性问题，确保 `skipLibCheck: false` 时的类型检查通过。
    *   **链接**: [Issue #12875](https://github.com/earendil-works/pi/issues/12875)

---

## 5. 功能需求趋势

*   **多模态交互增强**: Issue #3200 和 #12871 表明社区对 **视频/音频输入** 和 **思考过程可视化** 的需求日益增长，开发者正致力于让 Pi 更好地适配未来的多模态模型（如 GPT-4o）。
*   **上下文管理与性能**: 随着用户使用自定义 Gateway 或大型模型列表，**启动性能优化** (#12867) 和 **长上下文移交** (#12866) 成为基础设施层面的关键需求。
*   **MCP 协议深度集成**: 多个 Issue (#12873, #12872, #12878) 关注于 MCP 工具调用的稳定性、权限验证和错误处理，显示 Pi 正在向更复杂的 Agent 场景演进。

---

## 6. 开发者关注点

*   **稳定性与可靠性**: 最大的痛点集中在 **启动时间** (#12867) 和 **长时间运行的连接稳定性** (#12865) 上，尤其是在资源受限的设备（如 Pi 4）上。
*   **交互细节体验**: TUI 的滚动体验 (#12862) 和编辑器的撤销/重做逻辑 (#12876) 虽看似小功能，但直接影响用户的使用满意度。
*   **扩展生态兼容性**: 扩展注册的 Provider 行为 (#8810) 和 MCP OAuth 流程 (#12873) 的 Bug 反映了社区在构建复杂插件系统时遇到的挑战。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期**: 2026-12-07  
**来源**: github.com/QwenLM/qwen-code

---

## 1. 今日速览

今日 Qwen Code 团队发布了 **v0.29.5** 版本，重点优化了 JavaScript REPL 工具模式、Shell 隔离配置以及桌面端 CI 路由问题。社区核心关注点集中在 **会话恢复性能**、**Rust 代码扫描加速** 以及 **VSCode 集成在 Linux 环境下的稳定性** 上。此外，关于 **Managed Agent 会话管理** 和 **Web Shell 侧边栏交互** 的功能请求也引发了较多讨论。

---

## 2. 版本发布

### v0.29.5 (2026-12-07)
- **核心更新**:
  - **JavaScript REPL**: 引入会话作用域，在同一个 Live Session 中共享 QuickJS 运行时，提升 REPL 交互性能。
  - **安全增强**: 为托管代理会话提供可选的受限 Shell 配置，隔离命令读写权限。
  - **桌面端优化**: 修复 CI 中遗留的转译器获取请求路由问题，支持代理、npm 镜像和验证缓存。
  - **SDK 发布**: TypeScript SDK v0.1.46 发布，捆绑 CLI 版本 0.29.5。
- **链接**: [Release v0.29.5](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.5)

---

## 3. 社区热点 Issues

| # | 标题 | 类型/优先级 | 摘要与影响 |
|---|------|------------|-----------|
| **#18342** | Main CI failed: E2E Tests | Bug / P2 | **最热 Issue**。CI 环境测试识别失败，影响主分支构建稳定性，社区反应强烈。 |
| **#19232** | stop losing settled Hosted Turns | Feature / P2 | **性能优化**。解决 Managed Agent 会话中已确认的 Turns 在 Java 端丢失的问题，减少分发积压。 |
| **#19278** | Add official Kling AI plugins | Request / P3 | **生态扩展**。社区建议将 Kling AI 官方插件纳入 Qwen Code 生态系统列表。 |
| **#19337** | Show weekly credit usage | Feature / P3 | **用户体验**。CLI 用户请求在登录后显示订阅的周额度使用情况。 |
| **#19309** | Session restore rebuilds index | Bug / P2 | **性能瓶颈**。大会话恢复时总是从头重建索引，未利用缓存，严重影响加载速度。 |
| **#19255** | support web_search in sandbox | Feature / P2 | **工具扩展**。请求在 `tools.executionSandbox` 运行时支持 `web_search` 和 `web_fetch` 工具。 |
| **#19263** | VSCode extension segfault | Bug / P1 | **Linux 稳定性**。VSCode 插件在 Linux 下解码图片时发生 SIGSEGV 崩溃，影响核心集成体验。 |
| **#19292** | Invalid RPM dependency metadata | Bug / P1 | **打包问题**。官方 RPM 在 Fedora 45 上无法安装，阻碍 Linux 用户使用桌面版。 |
| **#16546** | expose sidebar panel capabilities | Feature / P2 | **Web Shell 功能**。请求在 Web Shell 中暴露侧边栏能力，增强多会话管理体验。 |
| **#17383** | session stuck in RECOVERY_BLOCKED | Bug / P2 | **Managed Agent 稳定性**。会话创建超时后无法恢复，用户无恢复路径。 |

---

## 4. 重要 PR 进展

| # | 标题 | 状态 | 摘要与影响 |
|---|------|------|-----------|
| **#19321** | add Rust dual-track usage replay | Open | **性能优化**。引入 Rust 快速路径处理使用数据加载，加速转译回放和令牌账本聚合，提升仪表盘性能。 |
| **#19342** | mark rust transcript index design implemented | Open | **架构里程碑**。更新 Rust 转译索引设计文档，标记功能已实现，记录相关合并提交。 |
| **#19325** | single-pass SHA-256 in Rust transcript pruner | Closed | **核心性能**。在单次磁盘读取中完成 SHA-256 计算，大幅提升大会话转译的增量验证效率。 |
| **#19323** | reuse cached transcript index | Closed | **会话恢复优化**。修复了会话恢复时未使用缓存索引的问题，显著降低冷会话加载延迟。 |
| **#19319** | continue bounded catalog head scan | Closed | **扫描优化**。修复了在处理大快照时扫描器过早停止的问题，提升目录扫描覆盖率。 |
| **#19335** | improve sidebar session tree nesting | Open | **UI/UX 改进**。优化 Web Shell 侧边栏的嵌套层级和选择模式，改善多会话的可视化和交互体验。 |
| **#19339** | harden bounded catalog head scan coverage | Open | **测试增强**。增加回归测试，确保大会话扫描的鲁棒性，简化辅助函数逻辑。 |
| **#19326** | eliminate main-thread sync I/O | Closed | **桌面端性能**。消除了 daemon 热路径中的同步 I/O，保持大工作区的响应性。 |
| **#19324** | commit journal transaction with fewer statements | Open | **数据库优化**。减少 Java Session Store 中的 SQL 语句数量，优化日志提交性能。 |
| **#19300** | wrap long model names in picker | Open | **VSCode 体验**。修复 VSCode 中的模型名称显示问题，避免在紧凑模式下模型名称混淆。 |

---

## 5. 功能需求趋势

1. **性能与稳定性优化 (30%)**
   - 重点关注 **会话扫描与恢复** 的 Rust 重构、索引缓存利用以及 SQL 路径优化。
   - Linux 环境下的 **崩溃修复** (SIGSEGV) 和 **打包问题** 是高优先级需求。

2. **IDE 集成增强 (25%)**
   - **VSCode Companion** 的功能完善，包括侧边栏面板能力暴露、长模型名称显示优化。
   - 远程窗口连接和权限请求的稳定性改进。

3. **Managed Agent 与会话管理 (20%)**
   - 解决 **会话丢失**、**状态卡死** 和 **超时恢复** 问题。
   - 增强远程工作区上下文传递能力。

4. **工具与生态扩展 (15%)**
   - 支持 Web 搜索工具在沙箱中的运行。
   - 引入外部 AI 插件生态 (如 Kling AI)。

5. **用户体验与文档 (10%)**
   - CLI 订阅额度显示、Token 数值格式优化。
   - 设计文档的双语翻译需求。

---

## 6. 开发者关注点

- **痛点**: 大会话加载缓慢、Linux 环境插件崩溃、CI 测试不稳定。
- **高频需求**:
  - **Rust 重构**: 社区强烈支持用 Rust 替换 JavaScript 路径以提升性能。
  - **缓存策略**: 恢复会话时如何有效利用缓存索引是核心讨论点。
  - **多会话管理**: Web Shell 和 IDE 中的会话树展示与交互需要更直观的设计。
- **反馈方向**: 更多关注 Linux 打包兼容性和 VSCode 远程开发场景下的稳定性。

---

**日报生成时间**: 2026-12-07  
**数据截止**: 过去 24 小时

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

⚠️ 摘要生成失败。

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*