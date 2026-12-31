# AI CLI 工具社区动态日报 2026-12-31

> 生成时间: 2026-12-31 00:44 UTC | 覆盖工具: 9 个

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
**日期：** 2026-12-31  
**来源：** [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

---

## 1. 今日速览
2026年12月31日，Gemini CLI 发布了 **v0.76.0-nightly** 版本，重点修复了本地子代理执行稳定性及初始化信任同步问题。社区活跃度极高，过去24小时新增 **96** 个开源贡献（46 PRs + 50 Issues），主要集中在**子代理可靠性**、**安全沙箱加固**以及**AST（抽象语法树）感知工具**的探索上，显示出社区对提升 Agent 智能体复杂任务处理能力的强烈关注。

---

## 2. 版本发布
**v0.76.0-nightly.20261230.g4b0312ccb**
*   **核心修复：** 修复了本地子代理在执行过程中的失败反馈机制，增强了容错性。
*   **信任同步：** 修复了初始 IDE 信任同步问题，防止因信任状态不一致导致的安全评估错误。
*   **版本号管理：** 自动化版本号更新，确保 nightly 构建的时间戳准确性。

---

## 3. 社区热点 Issues (Top 10)

1.  **#22323 - Subagent 恢复逻辑缺陷 (P1)**
    *   **重要性：** 高优先级 Bug。`codebase_investigator` 子代理在达到最大轮次限制时，错误地报告为 `GOAL success`，导致中断信息被隐藏，影响任务追踪准确性。
    *   **链接：** [Issue #22323](https://github.com/google-gemini/gemini-cli/issues/22323)

2.  **#19873 - 利用 Bash 原生能力与零依赖沙箱 (P2)**
    *   **重要性：** 重大架构探索。旨在利用模型对 POSIX 工具的亲和力，在不牺牲安全性的前提下，通过零依赖沙箱提升代码库探索效率。
    *   **链接：** [Issue #19873](https://github.com/google-gemini/gemini-cli/issues/19873)

3.  **#22232 - 浏览器代理会话恢复 (P3)**
    *   **重要性：** 用户体验增强。解决浏览器代理在持久化模式下遇到锁定会话时的“失败即退出”策略，增加自动会话接管和锁定恢复功能。
    *   **链接：** [Issue #22232](https://github.com/google-gemini/gemini-cli/issues/22232)

4.  **#22745 & #22746 - AST 感知代码映射 (P2/P3)**
    *   **重要性：** 技术趋势。探索使用 AST 工具（如 Glyph/Tilth）进行更精准的文件读取和代码库映射，旨在减少 Token 消耗并提高代码理解精度。
    *   **链接：** [Issue #22745](https://github.com/google-gemini/gemini-cli/issues/22745)

5.  **#21968 - 子代理技能使用不足 (P2)**
    *   **重要性：** 能力评估。反馈模型倾向于直接行动而非调用自定义 Skills 和 Sub-agents，建议优化 Agent 的工具调用策略。
    *   **链接：** [Issue #21968](https://github.com/google-gemini/gemini-cli/issues/21968)

6.  **#22672 - 代理防破坏行为 (P2)**
    *   **重要性：** 安全性。建议在执行 Git 操作或数据库维护时，强制代理优先选择安全路径，避免误用 `--force` 等破坏性命令。
    *   **链接：** [Issue #22672](https://github.com/google-gemini/gemini-cli/issues/22672)

7.  **#24246 - 工具数量限制 Bug (P2)**
    *   **重要性：** 系统稳定性。当可用工具超过 128 个时，CLI 会遇到 400 错误，建议增加智能限制工具范围的逻辑。
    *   **链接：** [Issue #24246](https://github.com/google-gemini/gemini-cli/issues/24246)

8.  **#22465 - 交互式提示卡死 (P2)**
    *   **重要性：** 功能缺陷。在创建 Vite 应用时，代理在交互式提示处卡死，需要调整提示策略或增加行为评估。
    *   **链接：** [Issue #22465](https://github.com/google-gemini/gemini-cli/issues/22465)

9.  **#22186 - Output Hook 崩溃 (P1)**
    *   **重要性：** 运行时崩溃。`get-shit-done` 输出钩子在打印摘要时导致程序崩溃，影响构建流程。
    *   **链接：** [Issue #22186](https://github.com/google-gemini/gemini-cli/issues/22186)

10. **#23571 - 临时脚本随机生成 (P2)**
    *   **重要性：** 工作区管理。模型倾向于在随机位置生成临时脚本，增加了清理工作区的难度，建议限制脚本生成路径。
    *   **链接：** [Issue #23571](https://github.com/google-gemini/gemini-cli/issues/23571)

---

## 4. 重要 PR 进展 (Top 10)

1.  **#31198 - 修复 Shell 模式 Tab 焦点与思考指示器**
    *   **内容：** 修复了在 Shell 模式下按下 Tab 键时 150ms 超时导致的意外失焦问题，并抑制了不必要的 "Thinking..." 提示，提升 CLI 交互流畅度。
    *   **链接：** [PR #31198](https://github.com/google-gemini/gemini-cli/pull/31198)

2.  **#31116 - 修复 YOLO 模式下的 Shell 解析失败策略**
    *   **内容：** 修复了当 Shell 命令解析失败时，策略引擎静默将显式的 `ASK_USER` 升级为 `ALLOW` 的问题，防止意外执行危险命令。
    *   **链接：** [PR #31116](https://github.com/google-gemini/gemini-cli/pull/31116)

3.  **#30934 - 限制函数声明数量防止 API 400 错误**
    *   **内容：** 强制限制函数声明数量在 128 以内，解决当可用工具超过限制时 Gemini API 返回 `INVALID_ARGUMENT` 的问题。
    *   **链接：** [PR #30934](https://github.com/google-gemini/gemini-cli/pull/30934)

4.  **#31194 - 修复内存提取锁的并发获取与释放**
    *   **内容：** 解决了 `memoryService.ts` 中并发会话可能导致双重获取锁或删除外来的锁的问题，增强了内存操作的原子性。
    *   **链接：** [PR #31194](https://github.com/google-gemini/gemini-cli/pull/31194)

5.  **#31118 - 防止粘贴文本触发敏感文件上传 (P1)**
    *   **内容：** 防止从终端粘贴的文本（如 Shell 提示符或 SSH Key 输出）自动触发 `@path` 文件上传，保护敏感本地文件安全。
    *   **链接：** [PR #31118](https://github.com/google-gemini/gemini-cli/pull/31118)

6.  **#31126 - 增强 Shell 策略检查的语法支持**
    *   **内容：** 扩展了对 ANSI-C 引用、换行符、Heredoc 等复杂 Bash 语法的支持，使 Shell 命令的安全检查更加健壮。
    *   **链接：** [PR #31126](https://github.com/google-gemini/gemini-cli/pull/31126)

7.  **#31195 - 修复子代理 MCP 注册表的清理**
    *   **内容：** 确保子代理执行完毕后正确清理其注册的 MCP（Model Context Protocol）注册表，避免资源泄漏。
    *   **链接：** [PR #31195](https://github.com/google-gemini/gemini-cli/pull/31195)

8.  **#31153 - 修剪 Web Fetch URL 尾部标点**
    *   **内容：** 修复了 `web_fetch` 工具在处理包含标点符号或括号的 URL 时可能解析错误的问题。
    *   **链接：** [PR #31153](https://github.com/google-gemini/gemini-cli/pull/31153)

9.  **#31158 - 对齐 Shell 历史导航与视觉边界**
    *   **内容：** 改进了 Shell 模式下箭头键的历史导航逻辑，使其在多行文本和视觉行边界上的表现更加一致。
    *   **链接：** [PR #31158](https://github.com/google-gemini/gemini-cli/pull/31158)

10. **#31197 - 修复终端设置时的 Keybindings 覆盖**
    *   **内容：** 修复了 `/terminal-setup` 命令在无法读取现有 `keybindings.json` 时，错误覆盖用户配置的问题。
    *   **链接：** [PR #31197](https://github.com/google-gemini/gemini-cli/pull/31197)

---

## 5. 功能需求趋势

*   **子代理智能化与可靠性**：社区大量反馈集中在子代理（Subagent）的**自恢复能力**、**技能调用频率**以及**生命周期管理**（如后台运行、会话恢复）。开发者希望 Agent 能更智能地处理复杂任务而非直接执行。
*   **安全性与沙箱优化**：随着工具数量的增加，**工具数量限制**、**Shell 命令的安全策略**（防止破坏性操作）以及**敏感文件上传防护**成为高频需求。
*   **高级代码理解技术**：引入 **AST（抽象语法树）** 感知工具的趋势明显。社区希望利用更底层的代码结构分析来减少 Token 消耗，提高代码搜索和文件读取的精度。

---

## 6. 开发者关注点

1.  **上下文管理与 Token 优化**：开发者对 `Tactful Extraction`（战术提取）和 AST 工具表现出浓厚兴趣，旨在解决上下文膨胀和 Token 消耗过快的问题。
2.  **交互体验与崩溃修复**：Shell 模式的交互流畅度、输出钩子的稳定性以及各种 UI 崩溃（如 WSL2 图片粘贴、交互式提示卡死）是主要的抱怨点。
3.  **环境兼容性**：WSL2 环境下的兼容性问题（如剪贴板、图片粘贴）依然存在，需要持续关注跨平台支持。
4.  **权限控制细节**：特别是在 YOLO 模式下，如何精确控制 Shell 命令的解析和执行权限，防止误操作，是核心的安全痛点。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# AI CLI 工具社区动态日报：GitHub Copilot CLI

**生成时间**: 2026-12-31 00:00 UTC  
**工具**: GitHub Copilot CLI (`github/github/copilot-cli`)  
**数据覆盖**: 2026-12-30 00:00 ~ 2026-12-31 00:00

---

## 1. 今日速览

GitHub Copilot CLI 发布了 **v1.0.130-20** 版本，重点修复了 Gemini MCP 工具在处理递归映射值时的提示词拒绝问题，以及防止重复图像拒绝错误。社区方面，MCP (Model Context Protocol) 相关的集成问题、模型可用性策略以及权限控制成为本周最热门的讨论话题，尤其是关于免费账户远程环境访问被阻止和计费锁定账户影响本地 MCP 服务器的问题引发了广泛关注。

---

## 2. 版本发布

### v1.0.130-20 (过去24小时更新)

**修复内容:**
- **Gemini & MCP 兼容性**: 修复了当启用 MCP 工具定义递归映射值（包括 Azure DevOps 工具）时，Gemini 会拒绝提示词的问题。
- **上下文显示修复**: 防止 `/context` 命令和页脚在首次请求前过度夸大延迟 MCP 工具的上下文使用情况。
- **图像处理**: 修复了在 Copilot Fusion 中重复出现图像拒绝错误的问题。
- **会话压缩优化**: 改进了不同模型对重工具对话进行压缩时的可靠性。

**影响**: 此次更新显著提升了在复杂工作流中使用 MCP 工具时的稳定性，特别是针对 Azure DevOps 集成场景。

---

## 3. 社区热点 Issues

以下是过去24小时内更新且关注度较高的 Issue：

**1. [OPEN] 远程环境访问被阻止 (Issue #5283)**
- **作者**: BM23294 | **更新**: 2026-12-30 | **评论**: 11 | **点赞**: 19
- **摘要**: 在个人 Copilot Free 账户且无组织成员资格的情况下，启用 Copilot CLI 远程访问失败，尽管本地设置显示已启用。错误信息为 `Request host.start failed`。
- **重要性**: 涉及企业级部署的核心功能，影响 Free 用户的远程协作体验。

**2. [OPEN] 计费锁定账户误报 MCP 被阻止 (Issue #5879)**
- **作者**: InsightStudio-2026 | **更新**: 2026-12-30
- **摘要**: 当账户处于计费锁定状态 (`is_mcp_enabled=false`) 时，代理运行时阻止所有本地 stdio MCP 服务器，并将错误误报为“被托管策略阻止”。
- **重要性**: 错误提示不清晰，导致用户无法区分是权限问题还是计费问题。

**3. [OPEN] Skills 加载回归 (Issue #5867)**
- **作者**: shariqislam786 | **更新**: 2026-12-30
- **摘要**: 在 1.0.127 正常工作的 Skills 在 1.0.129 重新加载失败，尽管 1.0.128 修复了部分加载错误。
- **重要性**: 前端 YAML 配置加载逻辑存在不稳定性，影响插件生态维护。

**4. [OPEN] GitHub App 安装令牌模型权限问题 (Issue #5844)**
- **作者**: mehulparmariitr | **更新**: 2026-12-30
- **摘要**: 使用 `organization_copilot_requests: read` 权限的 GitHub App 令牌无法访问仅通过企业默认策略启用的模型。
- **重要性**: 涉及多租户环境下的权限粒度，影响开发者工具的集成。

**5. [CLOSED] 异步后台 shell 完成通知延迟 (Issue #5823)**
- **作者**: Jopie64 | **更新**: 2026-12-30
- **摘要**: 两个并发的异步 shell 命令中，较短的命令完成时会话未唤醒，直到较长的命令完成。
- **重要性**: 影响多任务处理时的用户体验。

**6. [OPEN] 长上下文选择功能缺失 (Issue #5881)**
- **作者**: adityatrivedi | **更新**: 2026-12-30
- **摘要**: 在 `--host-environment` 会话中，客户端无法选择长上下文模型，`/model` 选择器无效。
- **重要性**: 远程托管场景下的关键功能缺失。

**7. [OPEN] Runtime 进程僵尸问题 (Issue #5876)**
- **作者**: rolfbjarne | **更新**: 2026-12-30
- **摘要**: Runtime 进程在 15 小时内产生了约 1,940 个僵尸 shell 进程，导致后续 fork 失败。
- **重要性**: 长时间运行会导致系统资源耗尽和稳定性下降。

**8. [OPEN] 子代理无法执行自身 CLI 动作 (Issue #5886)**
- **作者**: vayshya | **更新**: 2026-12-30
- **摘要**: 子代理无法可靠地执行控制自身会话的 CLI 命令（如 fork 会话）。
- **重要性**: 限制了代理的自治能力和复杂任务的执行。

**9. [OPEN] 模型价格与预算超限 (Issue #5873)**
- **作者**: cchen7 | **更新**: 2026-12-30
- **摘要**: 在 Fusion High 级联中，Luna 评测模型在推理阶段耗尽了 4,096 token 预算，导致输出无效。
- **重要性**: 反映了高级推理模式下的成本控制和性能平衡问题。

**10. [OPEN] 非交互式环境下的 ACP 预测 (Issue #5875)**
- **作者**: torerik81 | **更新**: 2026-12-30
- **摘要**: ACP (Advanced Completion Protocol) 客户端从未收到 Next Action Prediction 的回复。
- **重要性**: 影响编辑器等外部应用与 Copilot 的深度集成。

---

## 4. 重要 PR 进展

**1. [OPEN] 文档 WebSocket 响应开关选项 (PR #4770)**
- **作者**: 1fanwang | **更新**: 2026-12-30
- **摘要**: 为 WebSocket 响应端点添加了文档说明。当网络环境不支持 WebSocket 或连接失败时，用户需要一个“逃生舱”选项来降级使用 HTTP 传输。
- **重要性**: 解决了特定网络环境下的连接失败问题，提升了工具的健壮性。

---

## 5. 功能需求趋势

从 Issues 分析，社区关注点主要集中在以下方向：

1. **MCP (Model Context Protocol) 生态**: 
   - 大量 Issue 关注 MCP 工具的加载、权限和错误处理。
   - 社区对 MCP 的标准化集成抱有高期待。

2. **远程托管与会话管理**:
   - `--host-environment` 的功能完善（长上下文选择、子代理控制）。
   - 远程会话的连接超时和沙箱稳定性问题。

3. **权限与计费策略**:
   - GitHub App 安装令牌的模型权限粒度。
   - Free 账户与计费锁定账户的误报问题。

4. **高级推理与成本控制**:
   - Fusion High 模式下的 token 预算管理。
   - 复杂推理过程的输出稳定性。

5. **多任务处理体验**:
   - 异步 shell 的通知机制。
   - 僵尸进程的回收机制。

---

## 6. 开发者关注点

1. **稳定性**: Runtime 进程的僵尸问题和异步通知延迟是高频痛点，直接影响生产环境使用。
2. **易用性**: 错误提示模糊（如计费锁定与权限错误混淆），导致用户排查困难。
3. **集成能力**: MCP 工具的加载和配置、子代理的自主能力限制了其在企业级场景的应用。
4. **网络兼容性**: WebSocket 连接失败时的降级策略仍需完善。

---

**数据来源**: [GitHub Copilot CLI Repository](https://github.com/github/copilot-cli)  
**链接**: [查看所有 Issues](https://github.com/github/copilot-cli/issues) | [查看所有 PR](https://github.com/github/copilot-cli/pulls)

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

**OpenCode 社区动态日报**
**日期：** 2026-12-31
**分析周期：** 过去 24 小时

---

### 1. 今日速览
社区今日聚焦于 **OpenCode 2.7** 版本后的兼容性问题修复与 **Rust CLI** 的早期预览发布。核心开发者团队集中修复了权限匹配、Git Bash 路径识别、浏览器会话管理等底层稳定性问题。同时，原生 Rust 客户端 `opencode-native` 的发布标志着项目在跨平台终端体验上的新尝试。

### 2. 版本发布
*   **cli-rs-v0.1.0-preview.11** (`opencode-native` 0.1.0-preview.11)
    *   **更新内容：** 发布了全新的 Rust 终端客户端 `opencode-native`。它外观和功能与现有的 TUI 客户端一致，并使用同一套内置服务器。
    *   **状态：** 预览版。已在 Linux x64 上通过完整测试套件，并覆盖了 Linux 和 Windows 的 CI 环境。目前 macOS 的支持情况在发布说明中显示不完整，需等待后续更新。
    *   [GitHub Release 链接](https://github.com/anomalyco/opencode/releases)

### 3. 社区热点 Issues
*   **#59387 [OPEN] Free tier issues** (545 👍)
    *   **重要性：** **高。** 这是关于免费额度问题的主 Issue，涉及订阅重置失败、额度超限等核心体验问题。
    *   **社区反应：** 讨论热度极高（545条评论），反映出大量用户受困于免费层级的计费与重置机制。
    *   [Issue 链接](https://github.com/anomalyco/opencode/issues/59387)
*   **#45278 [OPEN] Payment Declined** (65 👍)
    *   **重要性：** **高。** 用户报告即使卡片和银行没有问题，支付订阅时也会被无故拒绝，涉及财务信任问题。
    *   [Issue 链接](https://github.com/anomalyco/opencode/issues/45278)
*   **#77394 [OPEN] Android app display bug** (5 👍)
    *   **重要性：** **中。** 升级到 2.7.0 后，Android 端新会话只显示第一条消息，后续回复丢失，影响移动端核心功能。
    *   [Issue 链接](https://github.com/anomalyco/opencode/issues/77394)
*   **#77527 [OPEN] OAuth duplicate account** (6 👍)
    *   **重要性：** **中。** Desktop 应用中，使用 OAuth 登录同一账号时会重复添加账户条目，导致账户管理混乱。
    *   [Issue 链接](https://github.com/anomalyco/opencode/issues/77527)
*   **#77571 [CLOSED] tool.execute.before fires twice** (6 👍)
    *   **重要性：** **中。** 插件 Hook `tool.execute.before` 在某些情况下触发两次且行为异常，影响插件开发者逻辑。
    *   [Issue 链接](https://github.com/anomalyco/opencode/issues/77571)
*   **#71760 [OPEN] apiKey intermittently empty** (5 👍)
    *   **重要性：** **中。** 自定义 OpenAI 兼容 Provider 的配置 `apiKey` 有时无法正确解析，导致请求无授权头。
    *   [Issue 链接](https://github.com/anomalyco/opencode/issues/71760)
*   **#77504 [OPEN] Frontmatter parsing bug** (3 👍)
    *   **重要性：** **中。** 当 Frontmatter 值以带引号的单词开头时，Skills/Agents/Commands 无法加载。
    *   [Issue 链接](https://github.com/anomalyco/opencode/issues/77504)
*   **#77586 [OPEN] Free limit on new account** (3 👍)
    *   **重要性：** **中。** 新注册用户即提示免费额度超限，疑似初始化逻辑错误。
    *   [Issue 链接](https://github.com/anomalyco/opencode/issues/77586)
*   **#77572 [OPEN] Mermaid diagrams flicker** (4 👍)
    *   **重要性：** **低。** Web UI 调整侧边栏大小时，Mermaid 图表会闪烁重绘，影响视觉体验。
    *   [Issue 链接](https://github.com/anomalyco/opencode/issues/77572)
*   **#77519 [CLOSED] ERR_TUNNEL_CONNECTION_FAILED** (2 👍)
    *   **重要性：** **低。** `opencode pair --remote` 连接远程服务器时，Desktop 浏览器连接失败。
    *   [Issue 链接](https://github.com/anomalyco/opencode/issues/77519)

### 4. 重要 PR 进展
*   **#77599 [OPEN] fix(core): save narrower shell prefixes** (作者: rekram1-node)
    *   **内容：** 修复权限规则匹配问题，确保精确的命令前缀能正确覆盖通配符匹配。
    *   **关联：** Closes #64627, #61441。
    *   [PR 链接](https://github.com/anomalyco/opencode/pull/77599)
*   **#77600 [CLOSED] fix(desktop): wait for command catalog** (作者: Hona)
    *   **内容：** 修复 Desktop 端输入斜杠命令时，服务器命令列表未加载完成就发送原始文本的问题。
    *   [PR 链接](https://github.com/anomalyco/opencode/pull/77600)
*   **#77601 [OPEN] fix(core): find Git Bash under mingw64** (作者: Aksh9203)
    *   **内容：** 修复 `ShellSelect.gitbash()` 在 Git Bash 环境下（PATH 中 mingw64 优先）无法正确识别 Git Bash 的问题。
    *   [PR 链接](https://github.com/anomalyco/opencode/pull/77601)
*   **#77324 [OPEN] fix(core): replace backtracking wildcard regex** (作者: rekram1-node)
    *   **内容：** 优化 `Wildcard.match` 实现，将正则回溯改为编译匹配器，避免复杂模式下的性能回退。
    *   [PR 链接](https://github.com/anomalyco/opencode/pull/77324)
*   **#77597 [OPEN] fix(core): match shell deny rules** (作者: rekram1-node)
    *   **内容：** 修复 Shell 拒绝规则和询问规则对命令拼写敏感的问题，提升权限控制准确性。
    *   [PR 链接](https://github.com/anomalyco/opencode/pull/77597)
*   **#77066 [OPEN] fix(core): retry compaction on selected model** (作者: AreebMianoor)
    *   **内容：** 修复会话重试 Hook 切换模型后，压缩操作仍发送给旧模型的问题，确保一致性。
    *   [PR 链接](https://github.com/anomalyco/opencode/pull/77066)
*   **#77594 [OPEN] fix(cli-rs): bound account label lookup** (作者: simonklee)
    *   **内容：** 修复 Rust CLI 在登录后，账户标签查询可能无限阻塞的问题。
    *   [PR 链接](https://github.com/anomalyco/opencode/pull/77594)
*   **#77593 [OPEN] fix(cli-rs): offer model selection on Go active** (作者: simonklee)
    *   **内容：** 优化 Go 模式下的用户体验，当没有合适模型时正确提示并引导选择。
    *   [PR 链接](https://github.com/anomalyco/opencode/pull/77593)
*   **#77595 [OPEN] fix(cli-rs): finish sign-in without waiting limits** (作者: simonklee)
    *   **内容：** 修复 CLI 登录流程中，因同步额度信息过慢而导致的死锁或延迟问题。
    *   [PR 链接](https://github.com/anomalyco/opencode/pull/77595)
*   **#72683 [OPEN] feat(desktop): add STL previews** (作者: lsanwick)
    *   **内容：** 将 STL 预览功能作为内置插件实现，替代之前的宿主端方案。
    *   [PR 链接](https://github.com/anomalyco/opencode/pull/72683)

### 5. 功能需求趋势
*   **移动端体验优化：** 多个 Issue 关注 Android 端的显示bug（如消息丢失、渲染问题）以及桌面端输入框的缩放与调整大小功能，反映出移动用户和 4K 高分屏用户的体验需求。
*   **插件 API 增强：** 社区强烈要求增强插件 API 的可用性，例如：让 GUI 插件能够控制项目列表的显示、暴露更多键盘和编辑 API、以及获取 UI 节点的测量边界。
*   **权限系统精细化：** 关于 Shell 权限规则匹配、命令前缀保存、以及 MCP 工具破坏性操作的确认提示，显示出用户对安全性和精细控制权的关注。

### 6. 开发者关注点
*   **稳定性与兼容性：** 2.7.0 版本发布后，出现了一系列兼容性 Bug（Android 显示、OAuth 重复、远程连接失败），开发团队正在集中精力通过 PR 进行修复。
*   **性能与资源管理：** 开发者反馈了正则匹配的性能回退、会话压缩模型的切换逻辑以及浏览器会话缓存清理的问题，这表明底层引擎的健壮性是开发维护的重点。
*   **配置与认证：** 支付失败、免费额度重置异常以及 API Key 配置间歇性失效，是阻碍用户付费和使用的核心痛点。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报
**日期：** 2026-12-31  
**来源：** github.com/badlogic/pi-mono  
**分析师：** AI 开发工具技术分析师

---

## 1. 今日速览
今日社区活跃度极高，**Windows 平台兼容性与 Pi Roam 体验**成为核心关注点。大量用户反馈了 Pi Roam 在 Windows 下的插件安装失败、设置页面溢出、以及 macOS PDF 预览异常等问题。同时，社区对 **DeepSeek 模型的推理能力（Thinking）支持**进行了深入讨论，并修复了若干关键 Bug，如上下文压缩过早触发、终端滚动失效及工具调用循环等。

---

## 2. 版本发布
*无新版本发布。*

---

## 3. 社区热点 Issues (Top 10)

### 1. [Windows] sink-thread 使用指南与兼容性挑战 (#7547)
*   **热度：** 110 👍 (最高)
*   **状态：** OPEN
*   **摘要：** 这是本周最热门的 Issue。用户询问在 Windows 上使用 Pi 的最佳方式及遇到的问题。作者指出 Pi 在 Windows 上的运行方式多种多样，导致难以确定核心开发精力应集中在原生体验、文档完善还是外部集成上。
*   **重要性：** 反映了 Pi 在 Windows 生态下的落地痛点，是跨平台适配的关键。

### 2. [Bug] 上下文压缩在接近限制时静默失败 (#12076)
*   **状态：** OPEN
*   **摘要：** 当上下文接近窗口限制时，Pi 进入压缩循环，但并未实际执行压缩，导致工具调用中断。
*   **重要性：** 核心功能缺陷，直接影响长对话场景下的可用性。

### 3. [Pi Roam] macOS PDF 预览显示空白 (#13466)
*   **状态：** CLOSED
*   **摘要：** Pi Roam Mac 版在文件中打开 PDF 时，预览面板全白，但文件元数据显示正常。在独立 WebView 中可正常显示。
*   **重要性：** 影响多任务处理体验，已修复。

### 4. [Pi Roam] Windows 插件安装失败 (EPERM Symlink) (#13872)
*   **状态：** CLOSED
*   **摘要：** 在 Windows 上安装 Git 源插件时，报错 `EPERM symlink in discoverOneRepository`，需要使用 Junction 而非 Symlink。
*   **重要性：** 严重的 Windows 原生体验阻碍，已修复。

### 5. [Pi Roam] Git 插件对 SHA-256 仓库支持失败 (#13715)
*   **状态：** CLOSED
*   **摘要：** 无法安装使用 SHA-256 算法的 Git 仓库插件。
*   **重要性：** 安全性相关的功能缺失，已修复。

### 6. [Bug] 终端滚动在 Windows psmux 下失效 (#13891)
*   **状态：** CLOSED
*   **摘要：** 在 Windows 的 psmux（类似 tmux）环境中，鼠标滚轮无法滚动全屏记录，而是进入复制模式。
*   **重要性：** 多终端环境下的兼容性关键修复。

### 7. [Feature] 支持 Reverse Proxy 下的 URL 前缀 (#13859)
*   **状态：** CLOSED
*   **摘要：** 希望支持在 Nginx 等反向代理后通过 `/pi/` 路径访问 Pi Roam，包括 WebSocket 升级。
*   **重要性：** 便于私有化部署和路由管理，已修复。

### 8. [Bug] 长度截断导致思考模式无限循环 (#13860)
*   **状态：** CLOSED
*   **摘要：** 当模型仅输出思考内容（thinking-only）达到长度限制时，系统未能正确跳过该消息，导致后续提示词重复处理。
*   **重要性：** 深度推理模型（Reasoning Model）的稳定性问题。

### 9. [Bug] 插件安装指令 `-h` 冲突导致保存失败 (#13889)
*   **状态：** CLOSED
*   **摘要：** `pi mcp add` 命令在解析服务器命令包含 `-h` 时错误地打印帮助并退出，未保存服务器配置。
*   **重要性：** CLI 工具逻辑漏洞。

### 10. [Bug] 早期自动压缩触发 (#13893)
*   **状态：** CLOSED
*   **摘要：** 在 98,304 token 的上下文窗口下，自动压缩在约 50K token 时就开始触发（约 51%），导致过早截断。
*   **重要性：** 资源管理策略错误，已修复。

---

## 4. 重要 PR 进展 (Top 10)

### 1. RPC 协议扩展：会话与树状结构浏览 (#1762)
*   **作者：** dnouri
*   **状态：** CLOSED (Reopened)
*   **摘要：** 扩展 RPC 协议以支持会话发现和树状导航（Session/Tree browsing/editing），弥补了当前协议在结构化导航方面的空白。
*   **重要性：** 为外部工具（如 IDE、编辑器）深度集成 Pi 提供了底层协议支持。

### 2. Coding Agent：优化扩展工厂缓存策略 (#13177)
*   **作者：** xuqianhui1001
*   **状态：** CLOSED
*   **摘要：** 修复了扩展加载器在多 CWD 环境下缓存失效的问题，使用有界 LRU 缓存。
*   **重要性：** 提升多项目开发时的扩展加载性能和稳定性。

---

## 5. 功能需求趋势

1.  **Windows 原生体验优化**：社区对 Windows 下的插件系统、终端模拟（Winc/psmux）、以及设置界面溢出问题反馈集中，表明原生应用体验仍是首要痛点。
2.  **DeepSeek 推理能力集成**：多起 Issue 涉及 `thinkingLevelMap`、`anthropic-messages` 路由及推理预算（reasoning budget）的静默截断，显示社区正在积极测试 DeepSeek 等推理模型。
3.  **私有化部署与代理支持**：Reverse Proxy 路径前缀支持已获修复，反映出用户倾向于在自建网关或私有网络中部署 Pi。
4.  **终端与 IDE 交互增强**：包括 OSC 8 超链接支持、stdin 交互能力等，旨在提升在本地终端环境中的沉浸感。

---

## 6. 开发者关注点

*   **跨平台兼容性**：Windows 下的符号链接限制、PowerShell 脚本被杀毒软件误报（如 `ui-test.ps1`）是运维和开发环境搭建的常见阻碍。
*   **长上下文稳定性**：如何正确处理接近 Token 限制时的压缩逻辑以及思考模式的截断机制，是保持长会话流畅性的关键。
*   **性能与资源管理**：Session 文件加载导致的内存占用过高（127MB 会话导致 490MB 堆内存）需要优化数据结构。
*   **工具调用健壮性**：防止模型因错误策略（如无限发送 `bash: true`）导致 API 限流（429）或服务崩溃。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

⚠️ 摘要生成失败。

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*