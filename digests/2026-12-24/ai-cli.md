# AI CLI 工具社区动态日报 2026-12-24

> 生成时间: 2026-12-23 23:54 UTC | 覆盖工具: 9 个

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

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报

**日期**: 2026-12-24  
**数据范围**: 过去24小时  
**分析师**: AI 开发工具技术分析师

---

## 1. 今日速览

GitHub Copilot CLI 昨日发布 v1.0.130-6 版本，修复多项 Bug。社区活跃度显著，本周共更新 24 个 Issues，主要聚焦于 **MCP (Model Context Protocol)** 技术集成、Windows 平台兼容性、会话管理优化以及权限配置问题。用户反馈集中在远程环境连接、语音模式配置及后台代理稳定性上。

---

## 2. 版本发布

### v1.0.130-6
- **更新内容**: 修复和变更
- **说明**: 本次更新针对平台特定问题进行了优化，具体变更细节需查看官方 Release Notes。

---

## 3. 社区热点 Issues

以下是基于更新频率、热度及影响范围挑选的 10 个关键 Issue：

1.  **[OPEN] #5611: macOS Entra 登录窗口键盘输入被忽略**
    - **重要性**: 🔴 高危 Bug
    - **原因**: 用户在 macOS 上使用 `/login` 登录 Microsoft Entra 时无法输入或粘贴，严重影响组织用户访问。
    - **反应**: 18 条评论，4 个点赞。

2.  **[OPEN] #5846: MCP Skill 在无关工具调用时反复请求批准**
    - **重要性**: 🔴 严重体验问题
    - **原因**: 加载 MCP 技能后，Copilot CLI 对非相关工具操作频繁弹窗询问权限，导致流程阻塞。
    - **反应**: 新 Issue，0 点赞。

3.  **[OPEN] #5838: 多会话共享 COPILOT_HOME 时的配置锁超时**
    - **重要性**: 🔴 Windows 平台稳定性
    - **原因**: 在 Windows 上多个会话并发运行时，后台代理因 config.json 文件锁超时（5秒）而崩溃。
    - **反应**: 新 Issue，0 点赞。

4.  **[OPEN] #5848: 1.0.129 版本远程 HTTP MCP OAuth 登录失败**
    - **重要性**: 🔴 架构集成问题
    - **原因**: v1.0.129 无法读取保存的 OAuth 登录信息，导致非交互模式 (`copilot -p`) 下的远程 MCP 服务器连接失败。
    - **反应**: 新 Issue，0 点赞。

5.  **[OPEN] #5837: `/add-dir` 添加的目录在会话间未持久化**
    - **重要性**: 🟡 功能回归
    - **原因**: 在 v1.0.129 引入的持久化功能中，手动添加的目录在重启会话后未被加载。
    - **反应**: 新 Issue，0 点赞。

6.  **[OPEN] #5841: 语音模式无法加载非 ASCII Windows 路径下的模型配置**
    - **重要性**: 🟡 多语言支持
    - **原因**: 在包含非 ASCII 字符的 Windows 用户配置下，Nemotron 3.5 语音模型启动失败。
    - **反应**: 新 Issue，0 点赞。

7.  **[OPEN] #5283: Copilot Free 账户远程环境托管被策略阻止**
    - **重要性**: 🟡 订阅限制
    - **原因**: 个人 Free 账户启用了本地网络但被远程控制策略阻止，环境启动失败。
    - **反应**: 14 个点赞，7 条评论。

8.  **[OPEN] #5836: v1.0.114+ 会话恢复导致终端无响应**
    - **重要性**: 🟡 性能回归
    - **原因**: 大型会话在 v1.0.114 之后恢复时，终端响应极慢（按键延迟约 1 分钟）。
    - **反应**: 新 Issue，0 点赞。

9.  **[OPEN] #5840: Windows Azure DevOps 远程 MCP 登录问题**
    - **重要性**: 🟡 平台特定
    - **原因**: Windows 上新会话总是弹出浏览器登录窗口，即使保存了登录凭证。
    - **反应**: 新 Issue，0 点赞。

10. **[OPEN] #5443: 释放非活跃会话的 Git Worktree 以减少磁盘占用**
    - **重要性**: 🟡 资源管理
    - **原因**: 建议优化会话管理，释放不再使用的 Git Worktree，避免磁盘空间被占满。
    - **反应**: 1 个点赞，1 条评论。

---

## 4. 重要 PR 进展

> **注**: 数据显示过去 24 小时内无新 Pull Request 更新。

---

## 5. 功能需求趋势

从 Issue 分析来看，社区当前关注点集中在以下几个技术方向：

*   **MCP (Model Context Protocol) 深度集成与权限模型**:
    *   新 Issue 数量高，涉及 MCP 服务器认证、权限审批流程繁琐、远程 MCP 服务器配置等。社区正在探索如何更安全、便捷地使用外部工具与 Copilot CLI 交互。
*   **Windows 平台体验优化**:
    *   大量反馈集中在 Windows 环境下的网络策略、沙箱限制、Intune 部署问题以及文件锁竞争。这是企业级部署的主要障碍。
*   **会话管理与资源效率**:
    *   关于 Worktree 内存泄漏（磁盘占用大）和会话恢复延迟的反馈较多，表明开发者对长期运行会话的性能和稳定性有较高要求。
*   **多语言与跨平台兼容性**:
    *   针对非 ASCII 路径和不同操作系统的适配问题（如 macOS 键盘输入、Windows 登录弹窗）是高频痛点。

---

## 6. 开发者关注点

1.  **配置持久化与状态管理**: 开发者希望 `/add-dir` 等配置在重启后能保持，且多会话并发时不应互相阻塞（如 config.json 锁问题）。
2.  **交互体验**: 登录流程的顺畅性（尤其是 macOS 和 Windows）以及 MCP 工具调用的审批频率直接影响生产力。
3.  **模型与权限**: 确保安装 Token 能正确获取特定模型权限，以及远程环境功能在 Free 计划下的可用性。
4.  **语音模式稳定性**: 针对特定模型配置在特定操作系统环境下的启动失败问题亟待解决。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报
**日期**: 2026-12-24
**数据来源**: github.com/anomalyco/opencode

---

## 1. 今日速览
OpenCode 生态迎来了 Rust 原生客户端 `cli-rs` 的首个预览版，标志着项目在性能和跨平台能力上的重要进展。同时，核心团队在自动缓存预热、会话恢复和免费额度管理方面进行了多项关键修复，显著提升了桌面端和 Web 端的稳定性与用户体验。

## 2. 版本发布
**cli-rs-v0.1.0-preview.9 (opencode-native 0.1.0-preview.9)**
*   **简介**: 一个全新的 Rust 编写的 OpenCode 终端客户端。
*   **特性**: 外观和操作类似于 TUI，复用内置服务器。已通过 Linux x64 及 CI 中的 Windows/ Linux 测试，支持 macOS。
*   **状态**: 预览版。

## 3. 社区热点 Issues

1.  **[FEATURE] 支持加密货币支付**
    *   **重要性**: 满足去中心化支付需求，拓宽订阅模式。
    *   **反馈**: 43 个点赞，讨论热烈。
    *   [链接](https://github.com/anomalyco/opencode/issues/23153)

2.  **[BUG] MCP 客户端无超时导致会话挂死**
    *   **重要性**: 影响工具调用的可靠性，服务器重启或网络波动会导致后台任务无限等待。
    *   **反馈**: 11 个点赞，已被标记为 High Severity。
    *   [链接](https://github.com/anomalyco/opencode/issues/75500)

3.  **[BUG] Windows 桌面端 CPU 持续 100%**
    *   **重要性**: 严重的资源泄漏问题，影响用户体验和系统性能。
    *   **反馈**: 9 个点赞，涉及权限请求后的工作目录移除场景。
    *   [链接](https://github.com/anomalyco/opencode/issues/56945)

4.  **[BUG] 免费额度耗尽后 UI 破坏**
    *   **重要性**: 严重影响对话流，免费额度用尽时用户输入消失且消息错乱。
    *   **反馈**: 5 个点赞，涉及 Web 和 Desktop 端。
    *   [链接](https://github.com/anomalyco/opencode/issues/75727)

5.  **[BUG] iOS 应用在后台删除会话未同步**
    *   **重要性**: 多设备协同问题，跨设备操作会导致数据不一致。
    *   **反馈**: 3 个点赞。
    *   [链接](https://github.com/anomalyco/opencode/issues/75387)

6.  **[BUG] 模型输出数字格式损坏**
    *   **重要性**: 影响代码生成的准确性，数字显示包含空格或连字符。
    *   **反馈**: 12 个点赞，跨多个模型和主机复现。
    *   [链接](https://github.com/anomalyco/opencode/issues/75696)

7.  **[FEATURE] 模型分层与降级机制**
    *   **重要性**: 提升系统鲁棒性，允许根据任务类型选择不同性价比的模型。
    *   **反馈**: 5 个点赞，包含智能、廉价、快速等层级概念。
    *   [链接](https://github.com/anomalyco/opencode/issues/64070)

8.  **[FEATURE] 暴露 LSP 运行时给插件**
    *   **重要性**: 增强 IDE 集成能力，允许插件直接获取诊断和符号信息。
    *   **反馈**: 5 个点赞。
    *   [链接](https://github.com/anomalyco/opencode/issues/51416)

9.  **[BUG] Web 端 Vimium 滚动失效**
    *   **重要性**: 影响键盘流用户，在 Firefox 环境下无法使用快捷键浏览对话。
    *   **反馈**: 2 个点赞，为回归问题。
    *   [链接](https://github.com/anomalyco/opencode/issues/74339)

10. **[BUG] 模型输出中包含 "media:" URI**
    *   **重要性**: API 文档描述不匹配，返回了实验性 URI 格式导致解析错误。
    *   **反馈**: 3 个点赞。
    *   [链接](https://github.com/anomalyco/opencode/issues/64246)

## 4. 重要 PR 进展

1.  **[CLOSED] fix(core): ship codemode shell timeout without cap**
    *   **内容**: 移除了 `codemode_shell_timeout` 功能开关，统一了 Code Mode 的 shell 超时行为，移除了无限制的限制。
    *   [链接](https://github.com/anomalyco/opencode/pull/75726)

2.  **[CLOSED] feat(core): ship subagent_join by default**
    *   **内容**: 将 `subagent_join` 功能设为默认开启，使子代理的结算、重启恢复和等待成为标准流程。
    *   [链接](https://github.com/anomalyco/opencode/pull/75744)

3.  **[OPEN] fix(desktop): skip tab hover previews while window is unfocused**
    *   **内容**: 修复了窗口失去焦点时仍触发标签页悬停预览的问题，优化了性能。
    *   [链接](https://github.com/anomalyco/opencode/pull/75750)

4.  **[CLOSED] feat(desktop): group Recent by project**
    *   **内容**: 在最近文件菜单中启用项目分组功能，改善用户导航体验。
    *   [链接](https://github.com/anomalyco/opencode/pull/72957)

5.  **[OPEN] fix(core): only auto-warm models with explicit prompt caching**
    *   **内容**: 优化自动缓存预热逻辑，仅对明确标记了缓存 TTL 的模型进行预热，避免不必要的资源消耗。
    *   [链接](https://github.com/anomalyco/opencode/pull/75749)

6.  **[OPEN] fix(cli-rs): lift slot claim root layout in JS compat layer**
    *   **内容**: 修复 Rust 客户端在 JS 插件环境下的布局渲染问题，确保 `flexGrow` 和宽度属性正确生效。
    *   [链接](https://github.com/anomalyco/opencode/pull/75752)

7.  **[OPEN] feat(desktop): settings button in side and nav bars**
    *   **内容**: 在桌面应用侧边栏、导航列表和标题栏中添加设置按钮，提升访问便捷性。
    *   [链接](https://github.com/anomalyco/opencode/pull/75735)

8.  **[OPEN] fix(ai): preserve Mistral-family tool call IDs without prefix collisions**
    *   **内容**: 修复 Mistral 系列模型工具调用 ID 截断导致的 ID 冲突问题，确保并行调用正常工作。
    *   [链接](https://github.com/anomalyco/opencode/pull/73030)

9.  **[OPEN] feat(server): local account endpoints and middleware**
    *   **内容**: 为本地服务引入身份验证中间件，支持共享密码或本地会话令牌登录。
    *   [链接](https://github.com/anomalyco/opencode/pull/65872)

10. **[OPEN] feat(core): mine recurring workflows into skill candidates**
    *   **内容**: 优化代理工作流，自动从重复的多步骤过程中提取“技能”候选，提升自动化效率。
    *   [链接](https://github.com/anomalyco/opencode/pull/75745)

## 5. 功能需求趋势

*   **支付与订阅**: 社区开始探索 **加密货币支付** 等新型订阅方式。
*   **模型分级与降级**: 用户强烈要求 **模型分层** (Smart/Cheap/Fast) 以及针对瞬态错误的 **可配置降级机制**。
*   **IDE 与工具集成**: 插件生态需求集中在 **LSP 暴露** 和 **Diff 视图交互** 上。
*   **多端同步**: **iOS 后台会话同步** 和 **跨设备订阅去重** 是高频痛点。

## 6. 开发者关注点

*   **稳定性修复**: 开发者反馈集中在 **免费额度管理**、**后台任务超时**、**内存泄漏** (CPU 100%) 以及 **UI 渲染崩溃** 上。
*   **性能优化**: 提升了 **缓存预热** 的精确度，并优化了 **Web 端滚动** 和 **桌面端预览** 性能。
*   **架构演进**: 正在逐步移除旧功能开关，将 **Subagent Join** 和 **Shell Timeout** 等功能设为默认，简化架构。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报
**日期**: 2026-12-24  
**数据来源**: [badlogic/pi-mono](https://github.com/badlogic/pi-mono)  
**分析师**: AI 开发工具技术分析师

---

## 1. 今日速览

今日 Pi 社区活跃度极高，共处理 **31 个** 新增/更新的 Issues，其中 **12 个** 已被关闭。社区焦点集中在 **Pi Roam** 的移动端体验优化（iOS 输入法兼容性、滚动问题）以及 **Windows 平台** 的 sink-thread 稳定性讨论。开发团队同步推进了超时配置化和 Markdown 渲染修复，体现了对开发效率和用户体验的双重重视。

---

## 2. 版本发布

**无新版本发布**（过去24小时无 Releases）。

---

## 3. 社区热点 Issues

以下是今日最受关注且讨论度最高的 10 个 Issue：

**1. [OPEN] #7547 Windows 用户如何使用 Pi？存在哪些问题？** ⭐ 105
*   **重要性**: 核心平台兼容性讨论。Windows 开发者基数庞大，但 Pi 在 Windows 上的运行方式过于碎片化，导致文档维护和核心功能投入难以聚焦。
*   **社区反应**: 高热度讨论，涉及 sink-thread、多终端复用器等底层架构问题。

**2. [OPEN] #10956 cacheWarming "idle" 在特定上下文下静默停止** ⭐ 24
*   **重要性**: 性能优化关键问题。当扩展处理 `turn_end` 且上下文包含自定义或压缩消息时，缓存预热机制失效，直接影响大模型推理成本和速度。

**3. [OPEN] #9656 Windows + Zellij 全屏模式下滚轮误操作** ⭐ 17
*   **重要性**: 终端环境交互体验。在 Zellij (如 Alacritty) 中，鼠标滚轮行为与原生终端不一致，容易导致用户误操作历史记录而非对话内容。

**4. [CLOSED] #13454 Pi Roam iOS 主屏 Web App 无法登录** ⭐ 5
*   **重要性**: 移动端核心功能阻断。iOS 主屏应用缺少输入 Owner Token 的入口，严重影响离线/轻量级使用场景。

**5. [CLOSED] #13204 添加 glm-5.4 和 deepseek-v4.1-flash-1214 模型支持** ⭐ 4
*   **重要性**: 新模型生态接入。社区希望接入 DeepSeek 等高性价比模型，以降低用户使用成本。

**6. [CLOSED] #13600 Pi Roam 输入时对话回滚** ⭐ 3
*   **重要性**: 移动端交互 Bug。输入提示词时对话自动回滚，导致用户丢失正在输入的内容，严重影响移动端打字体验。

**7. [CLOSED] #13504 macOS Pi Roam npm 插件安装失败** ⭐ 3
*   **重要性**: 插件系统兼容性。打包的 Node 环境未包含 npm，导致依赖管理失败，限制了插件生态的扩展。

**8. [CLOSED] #13570 Markdown 链接在 1.11.0 中不可点击** ⭐ 2
*   **重要性**: 核心渲染回归。从 1.10.0 升级后，Obsidian/Cursor 等编辑器内的 Markdown 超链接失效，属于严重体验降级。

**9. [CLOSED] #13534 Roam 绑定地址被硬编码为 127.0.0.1** ⭐ 2
*   **重要性**: Docker/网络部署限制。无法绑定到 0.0.0.0 限制了在容器化环境中的部署。

**10. [CLOSED] #11925 新增保留模型和思考级别的 /clear 指令** ⭐ 3
*   **重要性**: 用户体验增强。允许用户清理上下文但不重置模型配置，满足精细化控制需求。

---

## 4. 重要 PR 进展

以下是推进项目进展的关键 Pull Requests：

**1. [CLOSED] #13603 feat(timeouts): 可配置的硬编码超时** ⭐ 0
*   **内容**: 将启动和请求超时从硬编码改为可配置，解决 `!op read` 等慢速凭证命令导致的进程超时问题。
*   **意义**: 提升了多进程环境下的稳定性。

**2. [CLOSED] #13582 fix(pi-roam): 适配 Reduced Motion 模式** ⭐ 0
*   **内容**: 修复了在系统开启“减少动态效果”时，助手文本流式输出被遮挡的问题。
*   **意义**: 改善了移动端无障碍体验。

**3. [CLOSED] #13559 fix(pi-roam): 输入法组合键处理修复** ⭐ 0
*   **内容**: 修复了在中文输入法组合状态下误触发发送/停止键的问题。
*   **意义**: 解决了移动端输入体验的核心痛点。

**4. [CLOSED] #13580 fix(pi-roam): 更新 Markdown 渲染库** ⭐ 0
*   **内容**: 修复了中文粗体/斜体显示异常的问题。
*   **意义**: 恢复了文档渲染的准确性。

**5. [CLOSED] #13566 feat(pi-roam): Radius 和 OpenRouter 优先排序** ⭐ 0
*   **内容**: 在添加模型对话框中，将 Radius 和 OpenRouter 排在列表前面。
*   **意义**: 提升了常用模型提供商的访问效率。

**6. [CLOSED] #13430 feat(pi-roam): 窄屏显示优化** ⭐ 0
*   **内容**: 在窄屏（手机/窄窗口）下，隐藏上下文信息，仅保留 Token 计数器。
*   **意义**: 突出了移动端的阅读体验。

**7. [CLOSED] #13457 feat(Mac): pi-env 作为宿主应用管理** ⭐ 0
*   **内容**: 修复了 macOS 上 Radius agent 以自身身份运行导致的隐私权限困惑问题。
*   **意义**: 改善了隐私提示的可读性。

**8. [CLOSED] #13590 chore: 升级 elanor-react** ⭐ 0
*   **内容**: 依赖更新，包含 Reduced Motion 修复的补丁。
*   **意义**: 维持了依赖库的安全性。

**9. [OPEN] #13554 fix(pi-roam): 忽略跨字段的 IME Enter/Escape** ⭐ 0
*   **内容**: 进一步完善输入法兼容逻辑，防止在多输入框场景下误触。
*   **意义**: 防止回归，巩固移动端输入体验。

---

## 5. 功能需求趋势

从今日的 Issues 和 PR 中，社区需求呈现以下趋势：

1.  **移动端体验精细化**: 针对手机和平板（特别是 iOS 环境）的输入法兼容、滚动稳定性、窄屏布局优化需求激增。
2.  **部署与网络灵活性**: 针对容器化部署（Docker）、跨域绑定（0.0.0.0）的需求在后台开发中频繁出现。
3.  **模型生态扩展**: 社区持续要求接入 DeepSeek、GLM 等新兴高性价比模型，以及对模型排序的自定义需求。

---

## 6. 开发者关注点

开发者反馈主要集中在以下痛点：

*   **Windows 平台定位模糊**: Windows 用户（尤其是使用 Zellij/Alacritty 等现代终端的用户）面临 sink-thread 和滚轮操作的双重困扰，社区呼吁明确 Windows 的支持策略。
*   **输入法交互**: 移动端和桌面端的输入法组合键处理（IME）是高频 Bug 来源，需要底层输入事件处理逻辑的完善。
*   **性能与成本**: 缓存预热机制在特定上下文下的失效，直接关联到推理成本和响应速度，是技术深度问题。
*   **插件与扩展**: npm 安装失败、硬编码配置限制了插件开发的灵活性。

---

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 (2026-12-24)

## 1. 今日速览
今日 **Qwen Code 社区保持高活跃度**，主要聚焦于 **CI 稳定性治理** 和 **Managed Agent（托管代理）性能优化**。尽管没有新的 Release，但社区正在密集解决 CI 失败问题，并针对托管代理服务器进行并发锁机制和数据库成本的深度优化。同时，Web Shell UI 的交互体验和背景任务管理也在持续改进中。

## 2. 版本发布
**无新版本发布。** 仓库目前处于活跃开发阶段，近期主要在 `main` 分支进行功能迭代和 Bug 修复。

## 3. 社区热点 Issues (Top 10)

1.  **#20732: Main CI failed - Qwen Code CI**
    *   **重要性**: 🔴 严重阻塞。作为最核心的 CI 阻塞点，涉及“未识别测试”的失败，严重阻碍了代码合并。
    *   **反应**: 226 条评论，热度极高。

2.  **#20783: Main CI failed - E2E Tests**
    *   **重要性**: 🔴 严重阻塞。端到端测试失败，影响开发者对系统整体功能的信心。
    *   **反应**: 139 条评论。

3.  **#21246: Main CI failed - Managed Agent gate**
    *   **重要性**: 🟠 核心功能测试失败。涉及 `concurrent409RetriesBothSucceedWithoutClobberingNewerConfirmedEpoch` 测试，直接影响托管代理的并发稳定性。
    *   **反应**: 87 条评论。

4.  **#21166: Main CI failed - Managed Agent gate**
    *   **重要性**: 🟠 核心功能测试失败。涉及 `internalTeamLeadPinsPrivatePolicy` 测试，反映权限与策略隔离机制存在潜在问题。
    *   **反应**: 61 条评论。

5.  **#20962: proposal(managed-agent): load-test per-Turn Session locks**
    *   **重要性**: 🟡 性能优化。针对托管代理服务器在高并发下的 Session 锁竞争进行负载测试和优化。
    *   **反应**: 60 条评论。

6.  **#21906: proposal(managed-agent): schedule Hosted Turns fairly**
    *   **重要性**: 🟡 性能优化。解决突发流量下不同租户间的公平调度问题，防止大租户压垮小租户。
    *   **反应**: 11 条评论。

7.  **#21907: proposal(managed-agent): reduce journal transaction costs**
    *   **重要性**: 🟡 成本控制。旨在降低单次托管回合的数据库事务和流式传输成本。
    *   **反应**: 6 条评论。

8.  **#19476: tracking(serve): move qwen serve into its own package**
    *   **重要性**: 🟡 架构重构。将 `qwen serve` 从 CLI 包中剥离，提升代码模块化程度和可维护性。
    *   **反应**: 13 条评论。

9.  **#22101: Main CI failed - src/config/config.video.test.ts**
    *   **重要性**: 🟠 功能回归。视频生成配置注册逻辑存在缺陷。
    *   **反应**: 18 条评论。

10. **#11847: Session recap is always generated in English**
    *   **重要性**: 🟢 体验优化。会话摘要（Away Recap）无法匹配对话语言，影响多语言用户的体验。
    *   **反应**: 7 条评论。

## 4. 重要 PR 进展 (Top 10)

1.  **#22181: fix(core): avoid false context overflow during DeepSeek Messages compression**
    *   **内容**: 修复 DeepSeek 消息压缩时的误报上下文溢出问题。
    *   **链接**: [PR #22181](https://github.com/QwenLM/qwen-code/pull/22181)

2.  **#22166: fix: Raise npm package unpacked-size budget to 164 MiB**
    *   **内容**: 修复 CI 失败，提高桌面运行时包的解压大小预算，解决打包体积限制问题。
    *   **链接**: [PR #22166](https://github.com/QwenLM/qwen-code/pull/22166)

3.  **#22148: feat(web-shell): find sessions with background work**
    *   **内容**: 在 Web Shell 中区分后台任务与前台回合，允许用户单独停止后台任务，提升交互体验。
    *   **链接**: [PR #22148](https://github.com/QwenLM/qwen-code/pull/22148)

4.  **#21900: feat(web-shell): add snooze reminders and undo toast**
    *   **内容**: 为事件收件箱添加“稍后提醒”和“撤销”功能，改善任务管理体验。
    *   **链接**: [PR #21900](https://github.com/QwenLM/qwen-code/pull/21900)

5.  **#21962: feat(serve,web-shell): add Web Shell one-click update**
    *   **内容**: 为本地托管代理添加 Web Shell 一键更新功能，简化部署流程。
    *   **链接**: [PR #21962](https://github.com/QwenLM/qwen-code/pull/21962)

6.  **#22020: perf(serve): drop Express from managed worker**
    *   **内容**: 重构托管代理运行时，移除 Express 框架，改用原生 Node HTTP，大幅减少内存占用和启动开销。
    *   **链接**: [PR #22020](https://github.com/QwenLM/qwen-code/pull/22020)

7.  **#21975: feat(inbox): add diagnose_pr_readonly playbook**
    *   **内容**: 添加针对只读 PR 的诊断工具和生产环境只读分发机制，提升问题排查效率。
    *   **链接**: [PR #21975](https://github.com/QwenLM/qwen-code/pull/21975)

8.  **#22155: feat(web-shell): add table selections to chat**
    *   **内容**: 改进表格数据处理，允许在聊天中精准选择表格行，明确预览限制。
    *   **链接**: [PR #22155](https://github.com/QwenLM/qwen-code/pull/22155)

9.  **#22070: fix(core): keep the teammate turn marker in exports**
    *   **内容**: 修复会话导出时遗漏队友回合标记的问题，确保会话历史完整性。
    *   **链接**: [PR #22070](https://github.com/QwenLM/qwen-code/pull/22070)

10. **#21946: feat(serve,sdk,web-shell): improve PR conflict detection**
    *   **内容**: 全面改进 PR 冲突检测、预检、预压缩和提示词对齐能力，减少合并冲突。
    *   **链接**: [PR #21946](https://github.com/QwenLM/qwen-code/pull/21946)

## 5. 功能需求趋势

*   **托管代理性能与架构**: 这是社区最关注的领域。大量 Issue 和 PR 集中在 `managed-agent-server` 上，包括 Session 锁优化、数据库事务成本降低、CPU 资源缩减以及从 Express 框架的迁移。这表明项目正在向更轻量、更高效的架构演进。
*   **Web Shell 交互体验**: UI 改进需求旺盛，包括背景任务管理、事件收件箱增强、表格操作优化以及 Web Shell 的更新机制。
*   **Core 稳定性**: CI 失败主要集中在 `core` 包的配置和测试上，开发者急需解决这些阻碍开发的阻塞点。

## 6. 开发者关注点

*   **CI 稳定性**: 开发者对频繁的 CI 失败感到困扰，尤其是 E2E 测试和配置测试的失败。
*   **多语言支持**: 用户反馈 Session Recap 等功能默认使用英语，无法跟随用户语言，希望增加本地化支持。
*   **错误处理与重试**: 部分非交互模式下遇到了上游模型 API 的非重试错误（如 Malformed Qwen4 tool call），导致非交互运行中断。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

⚠️ 摘要生成失败。

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*