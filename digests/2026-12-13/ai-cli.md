# AI CLI 工具社区动态日报 2026-12-13

> 生成时间: 2026-12-13 08:18 UTC | 覆盖工具: 9 个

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

# OpenAI Codex 社区动态日报
**日期：** 2026-12-13
**数据来源：** github.com/openai/codex

---

## 1. 今日速览

今日 OpenAI Codex 仓库发布了稳定版 `rust-v0.177.4` 及两个 Alpha 版本。**社区热点主要集中在“容量满载”与“权限状态管理”两类 Bug 上**。大量用户（尤其是 Plus 订阅者）反馈在 Linux 和 Windows 平台出现模型容量错误（HTTP 502/329-359s 延迟），尽管配额充足；同时，CLI 的后台守护进程自动启动、以及 TUI 会话切换时的权限继承问题引发了广泛讨论。

---

## 2. 版本发布

*   **rust-v0.177.4** (稳定版)
    *   **摘要**：本次更新修复了多项 TUI (终端界面) 体验问题，包括 Vim 键位导航支持、Markdown 双向文本渲染修正、鼠标滚轮滚动禁用后的兼容性修复，以及会话分支（Fork）时的权限和 Git 快照管理逻辑优化。
*   **rust-v0.178.0-alpha.5** / **rust-v0.178.0-alpha.4** (预览版)
    *   **摘要**：继续推进 v0.178.0 的开发，重点在于完善沙箱环境下的工具调用行为、模型刷新重试机制以及代码模式主机的构建优化。

---

## 3. 社区热点 Issues (Top 10)

**#64618 - [Windows] 反复的容量错误与服务器端重试延迟**
*   **重要性**：**最高优先级**。这是今日热度最高的 Issue，涉及 Windows 桌面端与 CLI 的连接稳定性。
*   **详情**：用户报告在拥有充足 Plus 配额的情况下，依然遭遇服务器端 329-359 秒的重试延迟和 HTTP 502 错误，涉及 `gpt-6.2-sol` 等模型。作者指出该问题在原生 HTTP/SSE 下重现。
*   **链接**：[openai/codex Issue #64618](https://github.com/openai/codex/issues/64618)

**#47270 - [Desktop] 浏览器标签页无法被识别或控制**
*   **重要性**：影响核心功能“Browser Use”。
*   **详情**：用户反馈 Codex 桌面端无法发现或控制 Chrome 浏览器的内置标签页，导致自动化任务失效。
*   **链接**：[openai/codex Issue #47270](https://github.com/openai/codex/issues/47270)

**#30043 - [macOS] 沙箱应用启动即崩溃 (SIGABRT)**
*   **重要性**：安全性与稳定性问题，影响 macOS 用户体验。
*   **详情**：从 Codex 沙箱启动 GUI 应用（如 Chrome）会在 `_RegisterApplication` 处崩溃，这是一个广泛的系统级集成 Bug。
*   **链接**：[openai/codex Issue #30043](https://github.com/openai/codex/issues/30043)

**#66603 - [Auth] 账号特定的访问失败与授权错误**
*   **重要性**：账号隔离与权限验证问题。
*   **详情**：特定账号在桌面端和 Web 端均出现 HTTP 403/502 错误，且影响范围较广（4/5 账号受影响），属于系统性的账号级故障。
*   **链接**：[openai/codex Issue #66603](https://github.com/openai/codex/issues/66603)

**#48195 - [CLI] `daemon_auto_start` 应设为可选而非默认**
*   **重要性**：**用户呼声最高**。点赞数高达 199，反映了开发者对系统资源占用和隐私的担忧。
*   **详情**：用户希望将后台守护进程的自动启动设为 `opt-in`，因为默认开启且自我更新可能会带来性能开销和安全隐患。
*   **链接**：[openai/codex Issue #48195](https://github.com/openai/codex/issues/48195)

**#16669 - [App] 调整聊天内容宽度**
*   **重要性**：UI/UX 体验优化。
*   **详情**：用户希望在 Codex App 中手动调整聊天区域的宽度，目前即使隐藏侧边栏，内容区域依然较窄。
*   **链接**：[openai/codex Issue #16669](https://github.com/openai/codex/issues/16669)

**#63226 - [Web] 聊天加载失败错误阻挡所有会话**
*   **重要性**：Web 端可用性。
*   **详情**：11月22日至今出现的“临时限制阻止加载”错误，导致 Pro 用户无法打开现有对话。
*   **链接**：[openai/codex Issue #63226](https://github.com/openai/codex/issues/63226)

**#59112 - [Safety] “Daybreak Blue” 模型误报安全过滤**
*   **重要性**：模型安全策略的过度拦截。
*   **详情**：用户报告合法的图形开发代码被安全过滤器反复拒绝，影响正常工作流。
*   **链接**：[openai/codex Issue #59112](https://github.com/openai/codex/issues/59112)

**#64194 - [Windows] 新建 GPT Work 对话的发送按钮永久禁用**
*   **重要性**：特定场景下的功能性 Bug。
*   **详情**：Windows 桌面端在创建新对话时，发送按钮无法激活，导致无法进行交互。
*   **链接**：[openai/codex Issue #64194](https://github.com/openai/codex/issues/64194)

**#60765 - [Plugins] iCloud 插件粘贴密码失败**
*   **重要性**：第三方集成问题。
*   **详情**：iCloud 插件连接时，手动输入密码可行，但粘贴 App-Specific Password 失败，影响插件使用。
*   **链接**：[openai/codex Issue #60765](https://github.com/openai/codex/issues/60765)

---

## 4. 重要 PR 进展 (Top 10)

*   **PR #67617**: **支持 Vim 键位导航**。允许在 TUI 中使用 `h`/`l` 在空提示符和命令中心之间导航，提升了终端用户的操作效率。
*   **PR #67597**: **修复 Markdown 双向文本渲染**。解决了特定情况下标题渲染错乱的问题，提升了 TUI 可读性。
*   **PR #67596**: **修复鼠标禁用下的滚动问题**。确保在禁用鼠标捕获时，终端滚轮事件仍能正常触发滚动。
*   **PR #67583**: **复用 Git 快照**。在 Thread 切换或分支时复用初始 Git 快照，避免了元数据不一致。
*   **PR #67523**: **统一 `exec` 子命令的提示词处理**。确保 `resume` 和 `fork` 命令正确处理管道输入，避免静默忽略数据。
*   **PR #67519**: **保护 `fork` 时的权限**。防止默认启动设置覆盖已保存线程的权限配置，保证会话一致性。
*   **PR #67512**: **保护 TUI 会话分支的父级设置**。确保 Fork 操作不会意外修改父会话的权限和根目录。
*   **PR #67511**: **恢复会话时保留根目录**。修复了 Resume 时根目录列表被覆盖导致路径错误的问题。
*   **PR #67508**: **TUI 权限作用域隔离**。确保输入队列在切换线程时被清除，防止将旧线程的权限应用到新线程。
*   **PR #67412**: **Bazel 构建 V8 沙箱**。优化了 Code Mode 主机的构建流程，仅在必要时下载 V8。

---

## 5. 功能需求趋势

1.  **CLI 可配置性增强**：社区强烈呼吁增加对后台守护进程（Daemon）的控制权，倾向于将自动启动设为默认关闭。
2.  **UI 自定义**：用户希望获得更大的编辑空间，要求调整聊天内容宽度，以适应大屏显示器。
3.  **跨平台稳定性**：macOS 沙箱 GUI 启动、Windows 应用更新循环以及浏览器集成是高频反馈点。

---

## 6. 开发者关注点

*   **容量与连接危机**：目前“容量满载”和“连接超时”是最高频的痛点，大量用户在多个平台报告 `HTTP 502` 和 `329s retry` 错误，暗示可能存在服务端负载或网络层面的不稳定。
*   **权限管理的复杂性**：在 TUI 和 CLI 的多会话切换、分支操作中，权限（`permissions`）的继承、覆盖和验证逻辑变得非常复杂，容易导致状态不一致。
*   **模型安全策略误杀**：高推理模型（如 `GPT-6.2-Sol`）的“Daybreak Blue”策略被反馈过度拒绝合法的代码请求，影响了生产力工具的实用性。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

**AI 开发工具技术分析师 - 2026-12-13 日报**

### 1. 今日速览
Gemini CLI 社区今日活跃，发布了 v0.75.0-nightly.20261213 版本，主要修复了 Windows 路径匹配、Shell 注释解析及 MCP 提示发现等核心问题。社区焦点集中在 Agent 行为优化与安全增强，特别是针对 Subagent 恢复机制、沙箱限制以及浏览器代理的稳定性进行了深入讨论，整体开发热度较高。

### 2. 版本发布
**v0.75.0-nightly.20261213.g2ecf9dce4**
*   **发布日期**: 2026-12-13
*   **更新摘要**: 这是一个 Nightly 版本，主要包含以下修复：
    *   **Core**: 修复了 Shell 命令检查与 Bash 词边界解析的对齐问题，改进了注释和行延续的处理。
    *   **Core**: 修复了扫描过程中子目录消失时的警告逻辑，避免误报 ENOENT 错误。
    *   **CLI**: 修复了 MCP 提示发现的分页问题，确保多页 Prompt 能被正确注册为斜杠命令。
    *   **CLI**: 修复了 Windows 环境下 VSCode IDE Companion 的路径匹配不敏感问题。
    *   **Core**: 修复了计划路由中不可用模型的跳过逻辑。

### 3. 社区热点 Issues (Top 10)
1.  **[P1] Subagent 恢复机制 Bug (#22323)**
    *   **重要性**: 高。核心 Bug，导致 subagent 在达到 `MAX_TURNS` 限制时错误地报告为“GOAL success”，隐藏了实际的中断状态。
    *   **反应**: 14 条评论，2 个点赞。已标记为 Bot Triaged 和 Need Retesting。
    *   [Issue Link](https://github.com/google-gemini/gemini-cli/issues/22323)

2.  **[P1] Generalist Agent 挂起问题 (#21409)**
    *   **重要性**: 高。Generalist agent 经常无限期挂起，即使在简单操作（如创建文件夹）时也会发生。
    *   **反应**: 8 条评论，8 个点赞。用户反馈严重影响了工作流，建议通过指令避免使用 subagent 来绕过此问题。
    *   [Issue Link](https://github.com/google-gemini/gemini-cli/issues/21409)

3.  **[P2] 利用模型原生 Bash 能力 (#19873)**
    *   **重要性**: 中高。提出利用 Zero-Dependency OS Sandboxing 和 Post-Execution Intent Routing 来发挥 Gemini 3 模型的原生 POSIX 工具能力，同时不牺牲安全性。
    *   **反应**: 9 条评论，1 个点赞。属于大型增强提案 (EPIC)。
    *   [Issue Link](https://github.com/google-gemini/gemini-cli/issues/19873)

4.  **[P2] Browser Agent 忽略配置覆盖 (#22267)**
    *   **重要性**: 中。Browser Agent 完全忽略 `settings.json` 中的配置覆盖（如 `maxTurns`），导致行为不符合预期。
    *   **反应**: 5 条评论。
    *   [Issue Link](https://github.com/google-gemini/gemini-cli/issues/22267)

5.  **[P2] 模型创建临时脚本的随机性问题 (#23571)**
    *   **重要性**: 中。限制模型执行 Shell 时，它倾向于在随机位置生成多个编辑脚本，导致清理工作区困难。
    *   **反应**: 4 条评论。
    *   [Issue Link](https://github.com/google-gemini/gemini-cli/issues/23571)

6.  **[P2] 防止 Agent 产生破坏性行为 (#22672)**
    *   **重要性**: 中。建议 Agent 在执行 Git 操作或维护数据库时，应停止或劝阻使用 `git reset --force` 等危险命令，优先使用安全替代方案。
    *   **反应**: 4 条评论，1 个点赞。
    *   [Issue Link](https://github.com/google-gemini/gemini-cli/issues/22672)

7.  **[P2] Browser Agent 在 Wayland 下失败 (#21983)**
    *   **重要性**: 中。特定 Linux 桌面环境下的兼容性 Bug。
    *   **反应**: 4 条评论，1 个点赞。
    *   [Issue Link](https://github.com/google-gemini/gemini-cli/issues/21983)

8.  **[P2] AST 感知的文件读取与搜索 (#22745)**
    *   **重要性**: 中高。探索使用 AST 工具（如 tilth 或 glyph）进行文件读取和搜索，以减少 Token 消耗并提高精度。
    *   **反应**: 7 条评论，1 个点赞。属于 Epic 追踪。
    *   [Issue Link](https://github.com/google-gemini/gemini-cli/issues/22745)

9.  **[P2] get-shit-done 输出钩子崩溃 (#22186)**
    *   **重要性**: 中。在输出快结束时导致 gemini-cli 崩溃。
    *   **反应**: 3 条评论。
    *   [Issue Link](https://github.com/google-gemini/gemini-cli/issues/22186)

10. **[P2] 400 Error with > 128 Tools (#24246)**
    *   **重要性**: 中。当可用工具超过 128 个时出现 400 错误。期望 Agent 能更智能地限制工具范围。
    *   **反应**: 3 条评论。
    *   [Issue Link](https://github.com/google-gemini/gemini-cli/issues/24246)

### 4. 重要 PR 进展 (Top 10)
1.  **[P1] Windows 路径大小写不敏感修复 (#30798)**
    *   **内容**: 修复 VSCode IDE Companion 在 Windows 上无法正确匹配文件路径的问题。
    *   [PR Link](https://github.com/google-gemini/gemini-cli/pull/30798)

2.  **[P1] 扫描期间目录消失的警告修复 (#30799)**
    *   **内容**: 修复在文件系统快照扫描期间，当子目录被删除时产生的误报 ENOENT 错误。
    *   [PR Link](https://github.com/google-gemini/gemini-cli/pull/30799)

3.  **[P1] Shell 注释与行延续解析修复 (#30748)**
    *   **内容**: 对齐 `tree-sitter-bash` 的词边界规则，修复 Shell 命令检查对注释和行延续的处理错误。
    *   [PR Link](https://github.com/google-gemini/gemini-cli/pull/30748)

4.  **[P2] 混合模型轮次中的工具调用识别 (#30796)**
    *   **内容**: 修复分类器在处理包含文本和函数调用的混合模型轮次时的逻辑缺陷，防止工具调用丢失。
    *   [PR Link](https://github.com/google-gemini/gemini-cli/pull/30796)

5.  **[P2] 计划路由中不可用模型的跳过 (#30795)**
    *   **内容**: 修复计划路由在自动请求切换模型时未正确检查目标模型可用性的问题。
    *   [PR Link](https://github.com/google-gemini/gemini-cli/pull/30795)

6.  **[P2] Web Fetch 总超时与中断处理 (#30638)**
    *   **内容**: 为 `web_fetch` 添加 120 秒的总超时限制，并在超时或中断时立即停止回退处理。
    *   [PR Link](https://github.com/google-gemini/gemini-cli/pull/30638)

7.  **[P2] MCP 提示发现分页支持 (#30797)**
    *   **内容**: 在 MCP 提示发现逻辑中实现分页支持，确保返回的多页 Prompt 都能被注册。
    *   [PR Link](https://github.com/google-gemini/gemini-cli/pull/30797)

8.  **[P1] 沙箱拒绝启发式中的空值检查修复 (#30512)**
    *   **内容**: 修复 Shell 工具沙箱拒绝启发式中，将 `null` exit code 误判为非零值的 Bug。
    *   [PR Link](https://github.com/google-gemini/gemini-cli/pull/30512)

9.  **[P1] 修复 CI Release Patch 注释权限 (#30503)**
    *   **内容**: 修复 `/patch` 评论触发生产补丁发布流水线时的权限验证失败问题。
    *   [PR Link](https://github.com/google-gemini/gemini-cli/pull/30503)

10. **[P1] 系统设置与策略路径修复 (#30513)**
    *   **内容**: 修复 A2A 服务器设置加载逻辑，确保系统默认值和覆盖值能正确应用。
    *   [PR Link](https://github.com/google-gemini/gemini-cli/pull/30513)

### 5. 功能需求趋势
*   **Agent 行为与可控性**: 社区非常关注 Agent 的自主行为。高频需求包括：**防止破坏性操作**（如强制 Git 重置）、**限制工具范围**（避免 Token 溢出）、以及**增强 Agent 的自意识**（如准确理解自身 CLI 标志和热键）。
*   **Subagent 优化**: Subagent 被视为核心能力，但也是主要痛点。趋势集中在 **Subagent 恢复机制**（解决挂起和状态报告错误）和 **并行协作**（探索共享内存机制）。
*   **AST 感知工具**: 这是一个新兴的技术探索方向。社区正积极研究如何利用 AST（抽象语法树）工具来替代或增强传统的文件读取和搜索，以减少 Token 消耗并提高代码理解的精度。
*   **本地化与背景化**: 增加本地 Subagent 的**后台运行能力**（Ctrl+B）以及通过 `settings.json` 发现和配置 Agent 的功能，旨在提升开发效率。

### 6. 开发者关注点
*   **稳定性**: Generalist agent 挂起和 Subagent 状态报告错误是影响用户体验最严重的问题。
*   **安全性**: 开发者极度重视 Agent 的执行安全性，特别是关于沙箱限制、防止生成随机临时文件以及避免执行危险命令（如 `rm -rf` 或 `git reset --force`）。
*   **配置管理**: `settings.json` 的配置优先级和覆盖机制经常出现配置被忽略的情况，开发者希望更精细地控制 Agent 的行为边界。
*   **性能与 Token**: 随着工具数量增加（>128 tools）导致 API 400 错误，以及大文件读取导致的 Token 泄露，如何优化 Token 使用效率是持续讨论的热点。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报

**日期**: 2026-12-13
**来源**: github.com/github/copilot-cli
**分析师**: AI 开发工具技术分析师

---

## 1. 今日速览
GitHub Copilot CLI 今日发布 `v1.0.126-3` 版本，主要更新了 GPT-6.3 Astra 模型支持及推理摘要配置选项。社区活跃度较高，主要集中在 Linux 系统认证支持、上下文记忆优化以及 MCP (Model Context Protocol) 相关的 OAuth 和权限问题。

---

## 2. 版本发布

### v1.0.126-3 (发布于 2026-12-13)
**新增功能**:
*   **GPT-6.3 Astra 模型支持**: 为拥有访问权限的账户增加了 Astra 模型选择器。
*   **推理摘要配置**: 引入 `reasoningSummary` 设置，允许用户在自动、简洁、详细或无摘要之间进行选择。

**改进项**:
*   **程序化工具调用增强**: 当可用时，工具调用将显示语法高亮的 JavaScript 代码及摘要信息。

---

## 3. 社区热点 Issues (Top 10)

| # | 标题 | 状态 | 关注点 | 社区反应 |
|---|------|------|--------|----------|
| **#2627** | **Feature Request: Configurable system prompt** | 🔥 **Open** | **上下文记忆优化** | 👍 **27** | 用户抱怨系统提示词占用约 20,500 tokens（占 200K 窗口 10%），严重影响长对话上下文利用率，呼吁允许用户自定义精简提示词。 |
| **#2165** | Ubuntu keychain support is broken | 🔥 **Open** | **Linux 认证** | 👍 **24** | Ubuntu 环境下认证机制存在 Bug，文档与实际行为不符，且 `secret-tool` 未安装时会导致安装流程中断。 |
| **#5754** | Assisted Permissions judge sends unsupported minimal reasoning effort | ⚠️ **Open** | **自定义模型权限** | 👍 **0** | 在使用自定义托管模型时，Assisted Permissions 功能因发送了不支持的 `minimal` 推理请求而失败，导致工具请求被拒绝。 |
| **#5753** | Computer Use asks again and again for SDK hosts | ⚠️ **Open** | **计算机使用 (Computer Use)** | 👍 **0** | 基于 Copilot SDK 的应用在使用 Computer Use 时，需要用户在 macOS 对话框中反复授权，体验极差，呼吁支持一次性授权。 |
| **#5750** | 1.0.124: Periodic managedSettings refresh races with sessions | ⚠️ **Open** | **企业策略与会话管理** | 👍 **0** | 长期交互会话中的后台策略刷新机制与子代理会话存在竞态条件，导致策略状态被错误标记为失败并永久锁定。 |
| **#5743** | Entra broker MCP sign-in is not reused by later sessions | ⚠️ **Open** | **MCP OAuth 令牌复用** | 👍 **0** | 远程 MCP 服务器的 Entra 代理登录无法在后续会话中复用，导致每次都需要重新交互，失败报错 "InteractionRequired"。 |
| **#4923** | MCP OAuth: Figma token exchange fails | ✅ **Closed** | **Figma MCP 集成** | 👍 **0** | Figma 远程 MCP 服务器的 OAuth 流程在修复了 #4870 后虽有所进展，但仍出现 "Failed to parse server response" 错误。 |
| **#5744** | Managed policy refresh fails with no policy configured | ✅ **Closed** | **企业策略刷新** | 👍 **0** | 当未配置管理策略时，刷新机制错误地应用空策略并暂停队列，现已修复。 |
| **#5665** | Recurring /every schedule silently misses trigger | ✅ **Closed** | **定时任务调度** | 👍 **0** | macOS 上 `/every` 定时任务在首次触发后，后续触发静默失败，现已修复。 |
| **#4870** | (关联) MCP OAuth: Figma token exchange fatal failure | ✅ **Closed** | **MCP 基础故障** | 👍 **0** | 修复了导致 Figma MCP 服务器连接失败的关键性 `fatal-failure` Bug。 |

---

## 4. 重要 PR 进展
*   **无 PR 更新**: 过去 24 小时内未检测到新的 Pull Request 活动。

---

## 5. 功能需求趋势

从 Issue 数据分析，社区当前关注的核心方向包括：

1.  **Token 优化与上下文管理**:
    *   这是目前最热门的需求（Issue #2627）。随着上下文窗口的增加，系统默认提示词的冗余度成为开发者痛点，用户急需更精细的配置能力来管理 Token 消耗。
2.  **MCP (Model Context Protocol) 的企业级稳定性**:
    *   Issue #5750, #5743, #4923 显示，随着 MCP 协议的普及，企业在跨会话复用 OAuth 令牌、处理策略刷新以及特定第三方集成（如 Figma）时面临较多挑战。
3.  **多平台认证体验**:
    *   Ubuntu 等非主流开发环境的认证支持 (#2165) 以及 macOS SDK 授权的繁琐流程 (#5753) 反映了 Copilot CLI 在跨平台特定场景下的适配仍有提升空间。

---

## 6. 开发者关注点

*   **性能瓶颈**: 开发者普遍担心在长会话中，默认的系统提示词和工具定义会迅速消耗宝贵的上下文窗口（约 29,000 tokens），限制了 AI 的思考空间。
*   **交互摩擦**: Computer Use 功能在 SDK 集成场景下的重复授权问题，严重降低了自动化脚本的执行效率。
*   **企业合规与策略**: 管理员反馈在长时间运行的交互式会话中，策略刷新机制不稳定，可能导致权限策略意外失效。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报
**日期**: 2026-12-13  
**来源**: [anomalyco/opencode](https://github.com/anomalyco/opencode)

---

## 1. 今日速览
过去24小时内，OpenCode 2.5.1 版本出现多处关键 Bug 修复，包括 NVIDIA GLM 模型推理支持、远程服务器断连重试机制以及桌面端性能优化。同时，社区对新版 "Advisor" 工具（会话模型咨询第二模型）和 TUI 界面模型侧边栏功能表现出浓厚兴趣。

---

## 2. 版本发布
**无新版本发布**。当前稳定版本为 **v2.5.1**（Electron 2.5.1）。

---

## 3. 社区热点 Issues

### 🔴 高优先级 Bug
*   **#66110** - v2 新会话有时获取默认模型而非配置模型
    *   **原因**: v2.4.1 中会话初始化逻辑存在缺陷，导致配置的模型被忽略，回退到 `opencode/big-pickle`。
    *   **影响**: 用户无法使用自定义模型，影响核心功能体验。
*   **#56804** - 后台 Shell 进程死亡后 UI 无法清除
    *   **现象**: 进程已终止但状态仍显示为 "running"，"Kill shell" 命令失效。
    *   **影响**: 桌面端会话管理混乱，占用系统资源。
*   **#70506** - Diff 查看器显示错误，行数统计不准
    *   **现象**: 显示的代码片段与实际 git diff 不一致，左右侧面板内容错乱。
    *   **影响**: 代码审查和版本控制体验受损。
*   **#70531** - NVIDIA GLM 模型忽略推理能力配置
    *   **现象**: 虽然模型目录声明了 reasoning efforts，但 UI 仍只显示 `none`/`thinking` 硬编码选项。
    *   **影响**: 无法利用模型的高级推理功能。

### 🟡 体验优化
*   **#70127** - 恢复归档会话时未显示在侧边栏
    *   **需求**: 用户希望重新打开归档对话后能自动恢复到侧边栏列表。
*   **#50585** - Session Tags（标签）功能请求
    *   **需求**: 目前会话仅按项目分组，用户希望能通过标签跨项目组织会话。
*   **#41121** - 安装路径自定义（C盘爆满问题）
    *   **反馈**: 用户强烈要求支持自定义安装路径，避免占用系统盘。
*   **#70490** - Model Picker 无法区分 Go 模型的 Zen 和付费版本
    *   **问题**: TUI 和 Desktop 两个界面下的模型选择器显示名称相同，导致用户误选计费模型。

### 🟢 其他关注
*   **#54985** - DOCX 中文预览乱码（已修复）
*   **#70552** - TUI Model Picker 行为变更引发用户不满
*   **#70488** - Google Interactions 插件连续消息拼接无分隔符

---

## 4. 重要 PR 进展

### 🔧 核心修复
*   **#70532** - fix(core): use catalog reasoning efforts for NVIDIA GLM models
    *   **内容**: 修复 #70531，让 NVIDIA GLM 模型正确读取并应用推理能力配置。
*   **#70551** - fix: back off retries to unreachable servers
    *   **内容**: 修复 #70550，当远程服务器断连时，增加重试退避机制，避免对本地健康服务的影响。
*   **#70553** - fix(cli-rs): skip region-restricted Go models after subscribing
    *   **内容**: 修复订阅 Go 后在 TUI 中仍能选择受限模型的 Bug。
*   **#70564** - fix(core): name the plugin and default export in load errors
    *   **内容**: 改进插件加载失败时的错误提示信息，方便调试。

### ✨ 新功能
*   **#70544** - feat(core): add monitor, shell_output and task ledger tools
    *   **内容**: 引入三个原生工具：`monitor`（后台任务监控）、`shell_output`（Shell 输出捕获）、`task_ledger`（任务账本），补齐工具集短板。
*   **#63637** - feat: add an advisor tool the session model can consult
    *   **内容**: 实现 "Advisor" 工具，允许主模型在会话中咨询第二个模型（如审查员）以获取建议。
*   **#70559** - feat(server): add POST /auth/connect/:code for explicit pairing
    *   **内容**: 新增显式配对令牌兑换接口，支持 Rune Web UI 使用配对码建立连接。

### 🎨 界面与重构
*   **#70557** - feat(site): add legacy Electron (v2.5.1) fallback link
    *   **内容**: 在桌面下载页添加旧版 Electron 构建的回退链接，为 v2.6.0 Rune 升级做准备。
*   **#70556** - refactor(cli-rs): rename opencode-ui crate to opencode-tui-ui
    *   **内容**: 重命名内部 UI crate，理清 TUI 模块结构。
*   **#70558** - feat(update): stage desktop upgrades without delaying engines
    *   **内容**: 准备桌面端升级的分阶段部署流程，避免引擎更新阻塞整体发布。

---

## 5. 功能需求趋势

1.  **多模态与插件生态**
    *   **趋势**: 社区对 **Advisor Tool**（模型咨询）和 **Task Ledger**（任务记录）表现出高需求，表明用户希望 OpenCode 从单纯的聊天工具进化为更复杂的 AI 工作流编排平台。
    *   **插件**: 针对插件加载错误处理和生态文档（如 `opencode-loop-recover`）的补充也在进行中。

2.  **桌面端体验优化**
    *   **趋势**: 侧边栏交互（最大化/还原、归档会话恢复）、Diff 查看器准确性以及安装路径自定义是反馈最集中的桌面端痛点。

3.  **多模型与计费管理**
    *   **趋势**: 随着支持更多提供商（NVIDIA NIM, Google, Near AI），社区开始关注**模型选择器的清晰度**以及**不同计费层级（Zen vs 付费）的区分**。

---

## 6. 开发者关注点

*   **稳定性**: 远程服务断连后的重试机制和会话卡死（busy forever）是高频技术痛点。
*   **性能**: 桌面端切换 Tab 导致渲染阻塞（Renderer freeze）的问题需要优化。
*   **配置与兼容性**: 插件加载的 Schema 错误处理和旧版 Electron 构建的兼容性是维护重点。
*   **开发者体验**: TUI 界面需要更清晰的模型状态展示和更完善的错误日志。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报 (2026-12-13)

**数据来源**: github.com/badlogic/pi-mono  
**分析师**: AI 开发工具技术分析师

---

### 1. 今日速览
过去 24 小时内，Pi 项目**无新版本发布**，但迎来了大量关于 TUI 性能优化和 AI 集成的修复。社区核心关注点集中在**长会话下的渲染卡顿**、**Agent 生命周期管理**以及**多模型兼容性**问题。开发者反馈显示，在高负载场景下（如长对话、大文件编辑），终端界面的响应速度和稳定性是亟待解决的痛点。

---

### 2. 版本发布
> **无新版本发布**

---

### 3. 社区热点 Issues (Top 10)

**1. #4945 [OPEN] openai-codex Connection Reliability Issues**
*   **重要性**: 🔴 P0 级严重性，阻碍核心 AI 交互
*   **摘要**: `openai-codex` / `gpt-5.5` 在交互式 TUI 中经常卡在 "Working..." 状态，无流式输出、无工具调用且无错误提示，仅能通过 `Escape` 恢复。
*   **社区反应**: 88 个评论，35 个点赞，讨论热度极高，涉及流式传输和状态管理的深层问题。

**2. #7730 [CLOSED] High CPU usage on Mac OS with long session**
*   **重要性**: 🔴 性能瓶颈
*   **摘要**: 在 Mac OS 上，长会话导致 Pi 占用 100% CPU（核心饱和），内存占用 600-800MB。作者怀疑与上下文长度或会话持续时间有关。
*   **社区反应**: 32 个评论，已关闭，作者报告已修复。

**3. #9549 [CLOSED] Large transcripts re-render every frame**
*   **重要性**: 🔴 交互体验
*   **摘要**: 长对话记录导致每帧全量重绘，拖慢系统；调整窗口大小时会重新发送整个转录内容，导致单核饱和。
*   **社区反应**: 24 个评论，涉及渲染优化，已被修复。

**4. #6665 [CLOSED] TUI pins a full core while streaming**
*   **重要性**: 🔴 性能瓶颈
*   **摘要**: 长会话中，TUI 在流式输出时锁定 100% 单核。性能开销主要来自 `Intl.Segmenter`（未缓存）和每块 Markdown 重构。
*   **社区反应**: 17 个评论，已关闭，后续有 PR 针对此问题进行优化。

**5. #5886 [OPEN] AgentSession settlement/continuation bugs**
*   **重要性**: 🟠 Agent 逻辑稳定性
*   **摘要**: 元问题，涉及 AgentSession 结束后的延续逻辑，以及助手尾部的生命周期管理。这是一个导致多种 Bug 的根本性修复。
*   **社区反应**: 16 个评论，处于开放状态。

**6. #12076 [OPEN] Compaction: Pi ends a tool loop silently**
*   **重要性**: 🟠 上下文管理
*   **摘要**: 接近上下文窗口限制时，Pi 会陷入压缩尝试的死循环，导致上下文不增长且未压缩。
*   **社区反应**: 6 个评论，需要处理上下文溢出的边界条件。

**7. #12965 [OPEN] google-ai-ultra prompt cache miss rate (~46%)**
*   **重要性**: 🟠 新模型适配
*   **摘要**: 使用 `google-ai-ultra/gemini-4-neon` 时，单账号会话中 Prompt 缓存命中率低（约 46%），影响响应速度。
*   **社区反应**: 8 个评论，关注 Google 模型的特定交互 API 优化。

**8. #12466 [OPEN] openai: ChatGPT sign-in lists unsupported models**
*   **重要性**: 🟠 登录与认证
*   **摘要**: 使用 ChatGPT OAuth 登录时，列出的模型中有 36/47 不支持，且上下文窗口信息错误。
*   **社区反应**: 4 个评论，影响开发者登录体验。

**9. #10380 [OPEN] read: unvalidated limit emits negative offset**
*   **重要性**: 🟠 工具链稳定性
*   **摘要**: `read` 工具未验证 `limit` 参数，导致返回负数或小数偏移量，模型无法从不存在的行继续。
*   **社区反应**: 5 个评论，输入验证问题。

**10. #11692 [CLOSED] OAuth refresh token lost on RPC stop**
*   **重要性**: 🟠 登录持久化
*   **摘要**: 启动时的 RPC 进程停止导致 OAuth 刷新令牌丢失，触发 `invalid_grant` 错误。
*   **社区反应**: 4 个评论，已关闭。

---

### 4. 重要 PR 进展 (Top 10)

**1. #13058 [CLOSED] fix(ai,coding-agent): fix CI after upstream catalog changes**
*   **摘要**: 修复 CI 失败，主要原因是上游模型目录移除了 `gpt-5` 系列模型，导致 `getModel` 查询失败。

**2. #13053 [CLOSED] fix(tui): space out expensive content frames**
*   **摘要**: 优化长会话下的渲染性能。通过将高成本帧的渲染间隔与其实际成本解耦，避免在 16ms 的刷新间隔内进行过于昂贵的计算，从而防止 CPU 饱和。

**3. #13061 [CLOSED] fix(tui): stop Box sampling background on every frame**
*   **摘要**: 修复 TUI 组件 `Box` 每帧重复采样背景函数的问题。背景函数通常读取当前主题，如果每帧都调用，会导致不必要的计算开销。

**4. #13060 [CLOSED] fix(tui): stop unchanged components from costing work**
*   **摘要**: 防止未改变的组件在每一帧浪费计算资源。通过优化 `renderChildLines` 和容器结构，大幅减少长会话中无效的数组拷贝。

**5. #13064 [CLOSED] fix(tui): join nested plain containers once**
*   **摘要**: 优化 TUI 嵌套容器的渲染逻辑，避免在每一帧中对嵌套结构进行多次线数组拼接，提升渲染效率。

**6. #13052 [CLOSED] fix(env): start client's silence check after hello**
*   **摘要**: 修复环境守护进程启动超时问题。之前客户端在收到 `hello` 之前就开始 30 秒静默检查，导致启动慢的守护进程被误判为超时。

**7. #13055 [CLOSED] fix(env): Connection close test passes on Windows**
*   **摘要**: 修复 Windows 平台下环境连接关闭测试失败的问题，确保跨平台环境管理的稳定性。

**8. #13054 [CLOSED] fix(tui): share one cached editor layout**
*   **摘要**: 修复大文本编辑器性能问题。通过共享光标移动和渲染之间的布局缓存，避免重复构建视觉线图，解决长文本输入卡顿。

**9. #13059 [CLOSED] fix(tui): keep at most 1,000 undo steps**
*   **摘要**: 修复编辑器历史记录无限增长导致内存溢出的问题。限制 `UndoStack` 的最大步数为 1000 步，防止长会话中状态克隆堆积。

**10. #13056 [CLOSED] fix(coding-agent): skip Mermaid lex for non-Mermaid text**
*   **摘要**: 优化 Mermaid 渲染器。仅对包含 Mermaid 代码块的文本运行词法分析，避免对纯文本进行不必要的解析。

---

### 5. 功能需求趋势

1.  **长会话性能优化**:
    *   **现象**: 无论是 Issue 还是 PR，大量反馈集中在长对话、大文件编辑时的 CPU 占用高、卡顿、渲染慢。
    *   **趋势**: 社区强烈要求优化渲染管线，减少不必要的 DOM/线数组操作，实现增量渲染或帧率控制。

2.  **Agent 生命周期与状态管理**:
    *   **现象**: 多个 Issue (#5886, #12076, #8111) 涉及 Agent 在会话结束、压缩或重试时的状态保持和错误处理。
    *   **趋势**: 需要更健壮的上下文管理机制，特别是在接近 Token 限制时的处理策略。

3.  **多模型与提供商兼容性**:
    *   **现象**: Google Ultra (#12965)、Mistral (#10609)、Kimi (#8537) 等模型均有反馈。
    *   **趋势**: 随着新模型（如 GPT-6.3 Astra, gemini-4-neon）的接入，社区关注点转向不同提供商特有的 API 行为（如 Cache、Streaming 格式、Tool Call 格式）的兼容性适配。

4.  **IDE/终端集成体验**:
    *   **现象**: 输入法兼容性 (#10529)、SSH 密码提示 (#8417)、快捷键冲突 (#7175)。
    *   **趋势**: 优化 TUI 与原生终端环境的交互细节，提升开发者的操作流畅度。

---

### 6. 开发者关注点

*   **渲染性能是最大痛点**: 开发者频繁报告在处理大上下文时，终端界面卡死或占用极高 CPU。这表明底层渲染引擎（特别是 Markdown 处理和 Segmenter 使用）存在优化空间。
*   **上下文管理逻辑复杂**: Agent 在长对话中容易出现状态不一致、工具调用丢失或死循环，说明内部状态机的设计需要更严格的边界检查。
*   **新模型接入反馈迅速**: 社区对 Google 和 OpenAI 的新模型支持非常积极，但也随之暴露了 API 交互细节（如 Prompt Cache、Image-only 消息格式）的适配问题。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期**: 2026-12-13
**分析员**: AI 开发工具技术分析师

---

## 1. 今日速览

今天社区核心聚焦于 **CI 流水线稳定性** 与 **Managed Agent（托管代理）架构的深度优化**。尽管没有新版本发布，但针对 CI 失败的排查与修复正在加速推进，特别是针对 E2E 测试、TS 文件大小限制以及 Managed Agent 的 ACP 协议对齐工作。同时，社区在会话恢复、性能优化（SQL 成本、CPU 分片）以及 Web Shell 的移动端适配方面也取得了显著进展。

---

## 2. 版本发布

*   **无新版本发布**。

---

## 3. 社区热点 Issues（Top 10）

本日共有 50 个 Issue 更新，其中 7 个为高优先级 Bug。

| # | 标题 | 重要性 | 状态 | 摘要 |
| :--- | :--- | :--- | :--- | :--- |
| **#14724** | Main CI failed: Managed Agent gate — no test identified | **P0 (高危)** | 🔴 Open | **CI 致命故障**。CI 在 Managed Agent 门禁阶段无法识别测试用例，导致主分支构建失败，影响所有后续开发。 |
| **#19676** | Main CI failed: Qwen Code CI — TS file size ratchet (+1) | **P1** | 🟢 Closed | **代码质量门禁**。生产环境 TypeScript 文件体积超过设定阈值，经排查主分支已通过该测试。 |
| **#15712** | E2E Tests failed — keeps PTY bytes and composer drafts | **P1** | 🟢 Closed | **终端交互异常**。E2E 测试失败，涉及 PTY 字节流与 Composer 草稿的所有权管理，已确认被新提交覆盖。 |
| **#17383** | Managed Runtime Broker: session stuck in RECOVERY_BLOCKED | **P2** | 🔴 Open | **会话恢复死锁**。托管运行时创建超时后，会话卡在 `RECOVERY_BLOCKED` 状态且无用户恢复路径，严重影响可用性。 |
| **#16320** | perf(managed-agent): control-plane SQL per resident Session grows | **P2** | 🔴 Open | **数据库性能瓶颈**。随着会话数量和历史记录增长，控制平面 SQL 查询成本呈线性增长，需进行优化。 |
| **#20195** | bug(managed-agent): Session stays DELETING after external Worker timeout | **P2** | 🔴 Open | **资源清理失效**。外部 Worker 供应超时导致会话处于 `DELETING` 状态无法完全删除，造成资源泄漏。 |
| **#20256** | Main CI failed: Build unit-test tree — acp-bridge references undefined sessionStatsCache | **P0 (阻断)** | 🟢 Closed | **构建环境破坏**。#20218 提交引入了未定义变量 `sessionStatsCache`，导致主分支构建完全中断，现已修复。 |
| **#18927** | managed-agent: warm shared external Workspaces with DEVELOPER_CAPABILITY_DIGEST | **P2** | 🟢 Closed | **外部工作区优化**。在启用外部工作区执行时，引入 `DEVELOPER_CAPABILITY_DIGEST` 以预热共享工作区，提升启动速度。 |
| **#19386** | tracking(managed-agent): align Managed Agent /acp protocol with Daemon /acp | **P2** | 🟡 In Progress | **协议一致性**。Managed Agent Server 的 ACP 协议与 Daemon 的 ACP 协议进行对齐，目前处于开发中。 |
| **#18966** | Mobile MCP enables PostHog telemetry when env var is 0 or false | **P2** | 🟢 Closed | **遥测开关误判**。移动端 MCP 在环境变量设为 `0` 或 `false` 时仍启用了 PostHog 遥测，现已修复。 |

---

## 4. 重要 PR 进展（Top 10）

| # | 标题 | 类型 | 状态 | 摘要 |
| :--- | :--- | :--- | :--- | :--- |
| **#20293** | test(core): pin the warm-manager rescan branch of watcher startup | Test | 🔵 Open | **测试稳定性**。修复测试中 Watcher 启动的分支选择问题，防止因分支不一致导致的测试失败。 |
| **#20133** | perf(serve): pre-warm an unbound ACP standby worker | Performance | 🔵 Open | **启动性能优化**。在 Daemon 中预启动未绑定的 ACP Worker，避免冷启动工作区时的进程创建开销。 |
| **#20144** | feat(serve): discover sub-session tools on demand | Feature | 🔵 Open | **工具发现机制**。引入按需发现子会话工具的功能，不再在启动时预加载，优化内存占用。 |
| **#20205** | feat(serve): send to linked sub-sessions from hosts and Web Shell | Feature | 🔵 Open | **多会话通信**。支持从 Host 和 Web Shell 向链接的子会话发送消息，实现更灵活的会话树交互。 |
| **#19974** | feat(web-shell): adaptive table column widths and mobile landscape fullscreen | Feature | 🔵 Open | **UI 交互优化**。Web Shell 表格列宽自适应，并在移动端横屏时自动全屏显示，改善移动端体验。 |
| **#20275** | test(serve): pin FORBIDDEN classification and hoist the batch chunk key | Test | 🔵 Open | **测试覆盖**。补充 `FORBIDDEN` 分类相关的测试用例，并优化批量块键的计算逻辑。 |
| **#20287** | fix(core): restore attribution sidecar precedence and bound helper segments | Fix | 🔵 Open | **数据一致性修复**。恢复归因侧边车的优先级处理，修复在冷恢复路径中的数据边界问题。 |
| **#20285** | refactor(managed-agent): drop the ignored clock argument of findDeliverableOperations | Refactor | 🔵 Open | **代码清理**。移除生命周期存储中未被使用的 `clock` 参数，简化接口设计。 |
| **#20289** | fix(acp): surface a latched flush failure on MessageEmitter dispose | Fix | 🔵 Open | **错误处理增强**。在 `MessageEmitter.dispose()` 时显式报告后台 Flush 失败，避免静默丢弃错误。 |
| **#20217** | perf(core): persist usage summaries and resume verified transcript appends | Performance | 🔵 Open | **持久化优化**。持久化使用摘要并在重启后恢复，仅重放验证过的 JSONL 追加数据，大幅降低 I/O 开销。 |

---

## 5. 功能需求趋势

从今日 Issue 和 PR 的分析来看，Qwen Code 社区的关注点主要集中在以下三个方向：

1.  **Managed Agent 架构演进 (Managed Agent Architecture)**
    *   **ACP 协议对齐**：社区正在推动 Managed Agent 与 Daemon 之间的 ACP (Agent Communication Protocol) 协议完全一致，以统一通信模型。
    *   **会话生命周期管理**：大量 Issue 关注会话的创建、恢复、删除和清理（如 `RECOVERY_BLOCKED` 状态），表明系统正在处理复杂的分布式会话状态。
    *   **资源预热与预绑定**：通过预启动 Worker 和预热工作区来减少冷启动延迟。

2.  **性能与稳定性 (Performance & Stability)**
    *   **数据库与 SQL 成本**：随着会话数增加，SQL 查询成本成为明显的性能瓶颈（#16320），社区正在寻求通过索引优化或查询重写来缓解。
    *   **CI 流水线健壮性**：频繁的 CI 失败提示需要加强测试的稳定性和 Mock 策略，确保主分支构建不阻断开发。

3.  **Web Shell 与交互体验 (Web Shell & UX)**
    *   **移动端适配**：Web Shell 正在积极优化移动端体验，包括全屏表格、自适应列宽和键盘处理。
    *   **工具管理**：从只读列表转向可管理的交互界面，允许用户直接在 Web UI 中启用/禁用 Hooks。

---

## 6. 开发者关注点

*   **痛点：CI 构建失败阻断**。特别是 `Main CI failed: no test identified` 这类错误，让开发者无法合并代码，需要立即修复。
*   **痛点：会话恢复机制不完善**。在系统崩溃或超时后，会话卡在中间状态无法恢复，用户数据面临丢失风险。
*   **痛点：调试困难**。部分 Bug（如日志缺失）导致排查极其困难，社区呼吁在关键路径增加更详细的诊断日志。
*   **需求：降低资源占用**。控制平面的 SQL 开销和主线程 CPU 占用是开发者最关心的性能指标。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

**DeepSeek TUI 社区动态日报 – 2026‑12‑13**  

---

## 1️⃣ 今日速览  
- 多个关键 bug（会话冻结、待办列表失效、后台检查点循环）仍在 **awaiting‑release** 阶段，已触发大量社区讨论。  
- 本日 PR 合并主要聚焦 **会话恢复、工具链可靠性以及路由/预算可视化**，为即将到来的 0.10.6 版奠定基础。  

---

## 2️⃣ 版本发布  
> **暂无新 Release**（过去 24 h 未发布）  

---

## 3️⃣ 社区热点 Issues（挑选 10 条）  

| # | 标题 | 关键点 | 社区反响 | 链接 |
|---|------|--------|----------|------|
| **6184** | Engine silently freezes mid‑run | 运行中引擎卡死、用户消息持久化但无响应；无日志、无崩溃。是 **0.10.6** 关键可靠性缺口。 | 13 条评论，持续追踪；已在 11‑Nov‑2026 通过 “stall guards” 暂时缓解。 | <https://github.com/codewhale-hq/Codewhale/issues/6184> |
| **7203** | `auth chatgpt` token verification failed after browser sign‑in | 0.10.2 Windows 环境下登录成功后，签名校验失败，导致身份丢失。影响跨平台使用。 | 8 条评论，用户报障频繁。 | <https://github.com/codewhale-hq/Codewhale/issues/7203> |
| **7432** | Ambient index “skills” 隐藏，默认值下降 10 倍 | TUI 与 MCP/核心状态交互异常，导致子目录不可见、搜索效率低。 | 5 条评论，涉及 UI/UX 与内部索引机制。 | <https://github.com/codewhale-hq/Codewhale/issues/7432> |
| **6992** | ACP regression: `sandbox_mode/ask` 被忽略 | 0.10.1 引入的安全沙箱选项失效，影响企业合规使用。 | 5 条评论，已在 2‑Nov‑2026 的接受报告中修复，但仍有回归风险。 | <https://github.com/codewhale-hq/Codewhale/issues/6992> |
| **7788** | To‑do list stale for whole run | 长任务期间待办列表不刷新，模型看不到最新任务，导致执行偏差。 | 2 条评论，问题在最新提交中被标记 *awaiting‑release*。 | <https://github.com/codewhale-hq/Codewhale/issues/7788> |
| **7794** | Background Work checkpoint retry loops forever, OOM | Windows 环境下检查点保存失败导致无限重试，26 h 后内存耗尽。 | 2 条评论，已触发紧急修复需求。 | <https://github.com/codewhale-hq/Codewhale/issues/7794> |
| **7770** | `prune_context` 可发现却不可调度 | 工具目录与运行时状态不一致，调用时报 “Tool not available”。 | 2 条评论，涉及工具加载机制统一性。 | <https://github.com/codewhale-hq/Codewhale/issues/7770> |
| **7769** | Session JSON stops advancing on “save skipped” | 长会话中 checkpoint 只能保存一次，后续 JSON 不再递增，虽未丢失数据但调试困难。 | 2 条评论，已列入下一个发布的修复清单。 | <https://github.com/codewhale-hq/Codewhale/issues/7769> |
| **7792** | Skill / plugin suggestions miss `c++`, `.net`、中文关键词（已关闭） | 关键字匹配边界错误导致搜索结果不完整，影响多语言开发者体验。 | 1 条评论，已在 PR #7793 中修复。 | <https://github.com/codewhale-hq/Codewhale/issues/7792> |
| **7791** | Improve web_search recall for CJK queries | 中日韩查询召回率偏低，影响国内用户的搜索质量。 | 1 条评论，已提出具体改进方案。 | <https://github.com/codewhale-hq/Codewhale/issues/7791> |

> **为什么这些 Issue 值得关注**  
- **可靠性 & 稳定性**（6184、7788、7794）直接影响生产环境使用。  
- **安全合规**（6992）是企业级部署的硬性要求。  
- **跨语言/多语言支持**（7791、7792）体现社区对国际化的期待。  
- **工具链一致性**（7770、7769）关系到插件/工具的可用性和调试效率。  

---

## 4️⃣ 重要 PR 进展（挑选 10 条）  

| # | 标题 | 功能/修复要点 | 影响范围 | 链接 |
|---|------|---------------|----------|------|
| **7789** | **feat(tui): rebuild the answer message when a session resumes** | 解决 #7762 中“答案消失”问题，恢复选中答案为可跳转消息并持久化。 | 所有交互会话恢复场景 | <https://github.com/codewhale-hq/Codewhale/pull/7789> |
| **7784** | **feat(engine): add turn‑bound cancellation to the host handle** | 为宿主提供每回合可取消的句柄，防止子代理长时间阻塞。 | 多回合自动化 & 代理工作流 | <https://github.com/codewhale-hq/Codewhale/pull/7784> |
| **7783** | **feat(engine): expose route output budget to hosts** | 主机现在可读取当前路由的 token 上限，便于动态预算管理。 | 高并发/多模型路由 | <https://github.com/codewhale-hq/Codewhale/pull/7783> |
| **7782** | **fix(config): retry a transiently denied private directory open on Windows** | Windows 私有目录访问偶发拒绝时自动重试，提升可靠性。 | Windows 用户 | <https://github.com/codewhale-hq/Codewhale/pull/7782> |
| **7768** | **Preserve the skill catalog across automatic compaction** | 防止自动压缩后技能目录丢失，保持跨 turn 的技能可见性。 | 插件/技能生态 | <https://github.com/codewhale-hq/Codewhale/pull/7768> |
| **7767** | **feat(config): add a per‑route `literal_auto` switch** | 允许在特定 provider 路由上保留模型名称大小写，解决部分模型选择错误。 | 自定义 provider 用户 | <https://github.com/codewhale-hq/Codewhale/pull/7767> |
| **7766** | **feat(app‑server): probe provider model catalogs at startup** | 启动时主动刷新 provider 的模型目录，避免首次调用 “模型未知”。 | 所有部署场景 | <https://github.com/codewhale-hq/Codewhale/pull/7766> |
| **7762** | **feat(tui): rejoin a chosen answer to the transcript as a jumpable message** | 将用户在工具卡片中选择的答案重新写入对话流，提升交互可追溯性。 | TUI 交互体验 | <https://github.com/codewhale-hq/Codewhale/pull/7762> |
| **7793** | **fix(plugins,skill‑install): match keywords that start or end with a non‑word character** | 修复 C++、.net、中文关键词匹配缺失的问题（对应 Issue #7792）。 | 插件/技能搜索 | <https://github.com/codewhale-hq/Codewhale/pull/7793> |
| **7781** | **fix(tools): make the terminal session guidance match the actual protocol** | 更新 terminal 工具文档，使其与 PTY 实际行为保持一致，防止误操作。 | 使用 terminal 工具的用户 | <https://github.com/codewhale-hq/Codewhale/pull/7781> |

> **总体趋势**：本轮 PR 重点在 **会话恢复、工具链一致性、路由预算可视化以及跨平台可靠性**，为即将到来的 0.10.6 版提供稳固底层支撑。

---

## 5️⃣ 功能需求趋势（从 Issues 抽象）  

| 方向 | 主要需求点 |
|------|------------|
| **会话可靠性 & 持久化** | 引擎卡死、检查点循环、JSON 不前进、待办列表失效等；社区迫切需要 **防止长任务失联** 的机制。 |
| **跨平台身份认证** | `auth chatgpt` 在 Windows 上的 token 验证失败，说明 **统一的 OIDC/Token 流** 仍未成熟。 |
| **工具/插件可发现性** | `prune_context`、`read_media` 等工具在 catalog 中不匹配，需求 **工具目录同步、错误提示更明确**。 |
| **多语言/国际化搜索** | CJK 查询召回差、关键词匹配对 `c++`/中文不友好，呼吁 **更完整的 Unicode 边界处理**。 |
| **模型/Provider 扩展** | 多个新 provider（Inference.net、airub、Cysuo、Nodecode、GenMagic）持续加入，说明 **生态兼容性** 是热点。 |
| **预算/资源可视化** | 路由输出预算、工具交付上限曝光需求上升，开发者希望在 UI/日志中看到 **实时 token/带宽消耗**。 |

---

## 6️⃣ 开发者关注点（痛点 & 高频需求）  

1. **卡死与资源泄漏** – 会话冻结、检查点无限重试导致 OOM，是当前最紧急的稳定性瓶颈。  
2. **工具链一致性** – 多处出现 “工具可发现但不可调用” 与文档/实现不符的情况，迫切需要统一的 **工具注册/验证框架**。  
3. **跨平台身份同步** – Windows 环境的身份验证失效暴露出 **平台差异**，建议加强 CI 中的多 OS 验证。  
4. **国际化搜索体验** – CJK 召回和特殊字符关键词匹配不佳，影响国内外开发者使用，需在搜索后端加入 **Unicode 正规化 & 分词**。  
5. **可观测性 & 预算控制** – 开发者希望在会话 UI 中实时看到 **token 使用、预算上限、工具调用次数**，以便调优。  

---  

*以上信息基于截至 2026‑12‑13 的 GitHub 活动，供 DeepSeek TUI 社区成员快速把握当前技术脉搏。*  

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*