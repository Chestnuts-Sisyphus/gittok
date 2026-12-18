# AI CLI 工具社区动态日报 2026-12-19

> 生成时间: 2026-12-18 23:14 UTC | 覆盖工具: 9 个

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
**日期**: 2026-12-19  
**分析工具**: AI 开发技术分析师

---

## 1. 今日速览

- **版本更新**: GitHub Copilot CLI 发布了 v1.0.129 及其补丁版本，引入了目录持久化保存功能，并修复了账户切换时的沙盒配置残留问题。
- **社区焦点**: 46 个 Issues 中，**Prompt 缓存优化**和 **ACP (Agent Context Protocol) 模式下的使用体验**成为讨论热点，特别是 Claude 模型的 5 分钟缓存限制和 ACP 的权限记录机制。
- **新特性**: 增强了对 `.copilot/skills/` 目录下项目技能的加载支持，提升了 Agent 插件生态的可用性。

---

## 2. 版本发布

### v1.0.129 (2026-12-18)

**核心更新**:
- **目录访问持久化**: 新增 `/add-dir <dir> --save` 命令，允许用户将文件夹权限保存至会话，通过 `/list-dirs` 查看，使用 `/remove-dir` 回收权限。
- **技能加载增强**: 支持从 `.copilot/skills/` 加载项目技能，并支持从 `.copilot/mcp-config` 加载 MCP 服务器配置。

**补丁版本 (1.0.129-4, -5)**:
- **账户切换修复**: 解决切换账户时沙盒设置和 `--no-sandbox` 警告反映上一账户策略的问题。
- **信任存储清理**: 移除内置 Node.js 信任存储中的 `eMudhra emSign Root CA - G1` 证书。

---

## 3. 社区热点 Issues

以下挑选了 10 个过去 24 小时内评论数较多且重要的 Issues：

1. **#5220: Claude 模型 Prompt 缓存优化** (👍 29)
   - **重要性**: 核心性能问题。Claude 默认 5 分钟缓存 TTL 在交互式使用中会频繁失效，导致重复计算。
   - **社区反应**: 高度关注，建议增加 1 小时缓存选项。

2. **#5283: Free 计划远程环境被阻断** (👍 12)
   - **重要性**: 免费用户无法使用远程功能，阻碍了协作开发。
   - **状态**: Triage 阶段，等待人工介入。

3. **#5774: 1.0.128 版本插件技能加载回归** (👍 8)
   - **重要性**: 兼容性问题。Agent 插件中的 SKILL.md 使用 VS Code 文档字段时加载失败。
   - **状态**: Open，影响插件生态稳定性。

4. **#5473: Windows 凭证管理器条目泄漏** (👍 3)
   - **重要性**: 系统稳定性。`copilot-keychain-chunk` 条目累积耗尽凭据存储，影响全机应用。
   - **状态**: Open，需清理机制。

5. **#5782: Intel Mac 二进制崩溃** (👍 1)
   - **重要性**: 平台兼容性。v1.0.128 在旧款 Intel Mac 上因线程本地变量过大导致崩溃。

6. **#5793: 混合模型下 MCP 工具调用错误** (👍 0)
   - **重要性**: 调试困难。切换到 OpenAI Responses API 时出现 "Missing namespace" 错误。
   - **状态**: Open，影响多模型协作。

7. **#5797: 终端管理个人记忆** (👍 0)
   - **重要性**: 功能需求。用户希望在无 GUI 环境下管理个人记忆。

8. **#5688: Fusion 模式下显示当前模型** (👍 0)
   - **重要性**: 用户体验。Auto 模式下无法得知当前实际使用的模型。

9. **#5799: 重新认证后 MCP 身份残留** (👍 0)
   - **重要性**: 数据安全。会话恢复后仍使用旧账户的 MCP 身份。

10. **#5712: VS Code 工作区信任跳过 MCP 加载** (👍 1)
    - **重要性**: 集成问题。信任工作区后 MCP 服务器仍被跳过。

---

## 4. 重要 PR 进展

> 注：过去 24 小时内无活跃 PR 更新。

---

## 5. 功能需求趋势

从 Issues 分析，社区关注点集中在以下方向：

1. **性能优化**:
   - **Prompt 缓存**: 5 分钟 TTL 过短，急需支持自定义 TTL (如 1 小时)。
   - **上下文估算**: PDF 等文件被按编码大小计算，导致不必要的压缩。

2. **ACP 模式增强**:
   - **权限透明度**: ACP 模式下的权限拒绝被静默记录，用户无法追溯。
   - **成本与上下文**: ACP 客户端需要显示 Token 使用量和成本。

3. **跨平台兼容性**:
   - **Windows**: 凭证管理器泄漏、沙盒网络限制、终端粘贴问题。
   - **macOS**: Intel 架构支持。

4. **插件与 MCP 生态**:
   - **技能加载**: Agent 插件兼容性。
   - **工具调用**: MCP 工具名称格式不一致 (`server-tool` vs `server/tool`)。

---

## 6. 开发者关注点

- **账户切换**: 沙盒配置和信任存储未正确重置，影响多账户工作流。
- **模型路由**: ACP 模式下 `fusionTier=high` 被忽略，仍使用标准路由。
- **交互体验**: Fusion 模式无模型指示器，权限审批流程重复且不透明。
- **集成痛点**: VS Code 工作区信任与 MCP 加载机制冲突。

---

**数据来源**: [GitHub Copilot CLI Repository](https://github.com/github/copilot-cli)

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 (2026-12-19)

## 1. 今日速览
OpenCode 社区今日发布了 **v2.6.4** 版本，核心亮点是恢复了久违的 Sessions 侧边栏，并提供了更灵活的标签管理方式。与此同时，开发者们正积极针对 2.6 版本引入的 Rune UI（自定义绘图界面）回归问题进行修复，特别是针对 macOS 上的窗口冻结、Windows 上的屏幕阅读器兼容性以及移动端的交互体验进行了密集的反馈和修复。

## 2. 版本发布
**v2.6.4** (已发布)
- **Sessions 侧边栏回归与整合**：用户现在可以自由选择将会话以顶部 Tabs 或侧边栏形式展示，支持自定义排序、项目分组以及共享区块。
- **UI 优化**：包含对浏览器的滚动性能、移动端模型选择器的折叠/展开交互等细节的修复。

## 3. 社区热点 Issues

1.  **#72299 - Windows 屏幕阅读器兼容性严重回归 (评论: 15)**
    - **重要性**：影响残障人士使用，属于严重的可访问性回归。
    - **详情**：2.6 版本引入的 Rune UI 取代了原 DOM UI 后，导致 NVDA 在 Windows 上无法正常读取回复或使用浏览模式，桌面应用变得无法使用。

2.  **#63920 - 会话列表排序逻辑异常 (评论: 14)**
    - **重要性**：影响日常使用体验，会话列表错乱。
    - **详情**：服务重启后，闲置会话会错误地获得新的 `time_updated` 时间戳并跳至列表顶部，导致用户无法快速找到活跃会话。

3.  **#72857 - v2.6.4 导航反馈 Bug (评论: 12)**
    - **重要性**：新版本发布初期发现的关键 UI Bug。
    - **详情**：侧边栏的项目排序不与主页同步；草稿铅笔图标未右对齐，显示错位。

4.  **#40689 - Prompt 中间支持技能调用补全 (评论: 10)**
    - **重要性**：高频功能需求，提升 AI 辅助编程效率。
    - **详情**：目前技能调用和 Tab 补全仅支持在 Prompt 开头，用户希望能在输入过程中随时触发技能补全。

5.  **#41746 - v2 卸载重装后启动卡死 (评论: 10)**
    - **重要性**：安装升级流程存在严重问题。
    - **详情**：使用特定 next 版本重装后，应用在 "Starting background server..." 阶段挂起，直接运行 CLI 服务则正常。

6.  **#72109 - 权限弹窗引导用户授予永久权限 (评论: 7)**
    - **重要性**：隐私与 UX 设计问题。
    - **详情**：权限弹窗将 "Always allow" 设为主按钮，将 "Allow once" 隐藏在下拉菜单，可能误导用户放弃一次性授权。

7.  **#72769 - 2.6.3 版本导致媒体预览崩溃 (评论: 6)**
    - **重要性**：功能性 Bug，影响多媒体交互。
    - **详情**：Agent 在聊天中展示视频时会导致 GUI 崩溃，必须强制结束任务才能恢复。

8.  **#72929 - Agent 工具调用在用户离线时延迟执行 (评论: 5)**
    - **重要性**：核心执行逻辑稳定性问题。
    - **详情**：当用户离开机器时，Agent 的工具调用被挂起数分钟，用户回来后突然执行，体验割裂。

9.  **#67295 - HTTPS_PROXY 环境变量在 Node.js 下被忽略 (评论: 4)**
    - **重要性**：网络代理配置失效。
    - **详情**：嵌入式 Node.js 服务运行时忽略 `HTTPS_PROXY`，导致无法通过代理访问 Provider，而独立的 Bun 二进制文件则正常。

10. **#73216 - Firefox 下 Web UI 滚动速度异常 (评论: 3)**
    - **重要性**：跨浏览器兼容性。
    - **详情**：在 Firefox (Wayland) 下，鼠标滚轮滚动距离是正常页面的两倍。

## 4. 重要 PR 进展

1.  **#73234 - 修复浏览器面板右键拖拽事件**
    - **内容**：解决了之前右键拖拽不触发 `mousedown/move` 的问题，现在能正确支持网页手势和 Canvas 交互。

2.  **#73239 - 修复 Linux Secret Service D-Bus 接口**
    - **内容**：针对 Linux 平台修复了密钥服务的接口名称和大小写折叠问题，提升跨平台稳定性。

3.  **#73237 - 新功能：支持同一 Provider 的多账户并发**
    - **内容**：允许两个不同的聊天同时使用同一 Provider 的两个不同保存账户（例如同时使用两个 Anthropic Key），提升并发能力。

4.  **#73236 - 新功能：添加代理设置**
    - **内容**：在设置中新增网络选项，支持为应用请求和子进程配置独立代理和绕过列表。

5.  **#73127 - 修复无状态 Claude Agent 请求中系统提示词丢失**
    - **内容**：修复了在特定模式下系统提示词未能正确保留的问题，属于核心逻辑修复。

6.  **#73165 & #73164 - 新功能：Session Execution Tear 模型**
    - **内容**：增加了会话执行层面的数据模型支持，扩展了 `simple.tear` 和 `detailed.tear` 模型，可能是为了增强会话状态管理和回滚能力。

7.  **#73218 - 修复移动端模型选择器无法折叠**
    - **内容**：修复了移动端底部抽屉中 Provider 列表无法通过点击 Header 折叠的问题。

8.  **#73229 - 性能优化：消除 El TimelineHost 辅助函数**
    - **内容**：通过内联辅助函数减少运行时开销，优化了时间轴、脚本通知、预览等模块的渲染性能。

9.  **#73226 - 性能优化：使用 FxHash 优化内存回收**
    - **内容**：在插件 UI 键和内部哈希表中使用 FxHash 替代默认算法，减少字符串分配并提升内存回收速度。

10. **#73215 & #73231 - 依赖更新：Rune UI 引擎升级**
    - **内容**：将 Rune 引擎版本从 `d9265a31` 升级至 `e3e36f92`，引入了 Android Adreno SPIR-V 优化及 CSS 行高缩放修复。

## 5. 功能需求趋势
- **UI/UX 定制化**：社区对 Sessions 侧边栏、自定义 Tab 颜色、代理设置等个性化功能有强烈需求。
- **可访问性 (a11y)**：随着 2.6 版本引入新 UI，无障碍访问（Screen Reader 支持）成为急需解决的痛点。
- **并发与网络**：多账户并发请求、代理配置支持、HTTPS_PROXY 环境变量兼容性是高频讨论点。
- **移动端体验**：移动端模型选择器交互、滚动速度适配等针对小屏设备的优化需求显著。

## 6. 开发者关注点
- **Rune UI 的稳定性**：大量 Issue 反映 2.6 版本引入的自定义渲染层导致崩溃、冻结或可访问性问题，开发者正在密集修复。
- **跨平台兼容性**：Windows (NVDA)、macOS (窗口冻结、磁盘写入限制)、Linux (D-Bus、滚动) 上的差异化 Bug 是主要负担。
- **Agent 执行逻辑**：工具调用的延迟执行、会话状态管理（Undo/Redo、Archived）的准确性是底层逻辑的焦点。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报
**日期**: 2026-12-19
**来源**: github.com/badlogic/pi-mono

---

## 1. 今日速览
过去24小时内，Pi 仓库共更新 **28 个 Issues** 和 **18 个 Pull Requests**。社区活跃度极高，主要集中在 **Windows 环境下的系统级集成问题**（如 `pi-env` 服务、终端兼容性）、**Pi Roam 的 UI 交互优化**（首屏引导、工作区可视化）以及 **AI 模型兼容性**（DeepSeek、Gemini、ModelScope）的修复。开发团队在处理大量并发反馈的同时，持续推进了新功能开发。

---

## 2. 版本发布
**无新 Release**。

---

## 3. 社区热点 Issues

**1. [BUG] 硬件光标在鼠标选择时错位** (#10862)
- **重要性**: 基础渲染功能缺陷，影响终端编辑体验。
- **摘要**: 在启用 `showHardwareCursor: true` 时，当鼠标选择激活，终端光标会跳到错误的列。
- **状态**: 已关闭。

**2. [BUG] Compaction 总结在每次更新后无限制增长** (#12242)
- **重要性**: 影响长会话的性能和 Token 消耗。
- **摘要**: 在长时间会话中，compaction summary 的字符数从 17k 飙升至 164k，第九次更新耗时 588 秒。
- **状态**: 开放中。

**3. [BUG] OpenAI Responses 模型导致 Codemode 非单调语法错误** (#13309)
- **重要性**: 严重影响核心编码功能的稳定性。
- **摘要**: 在 GPT-6.3 Astra 等模型上，Codemode 经常因 "grammar tool input for property 'code' changed non-monotonically" 而中断。
- **状态**: 已关闭。

**4. [BUG] `grep` 不遵守 `.gitignore` 而 `find` 却遵守** (#13271)
- **重要性**: 工具行为不一致可能导致文件扫描结果混淆。
- **摘要**: 在非 Git 仓库目录中，`grep` 搜索了被忽略的文件，而 `find` 则隐藏了它们，违背了两者描述的一致性。
- **状态**: 已关闭。

**5. [BUG] Fullscreen 模式下调整终端宽度的滚动位置丢失** (#13255)
- **摘要**: 全屏模式下阅读消息时，调整宽度会导致消息滚动位置不可预测地跳动。
- **状态**: 已关闭。

**6. [BUG] p4 Machines SSH 配置加载失败** (#13321)
- **摘要**: 在 SSH 主机上工作时，Pi Roam 反复报错 "chord: this context carries no worker host"。
- **状态**: 已关闭。

**7. [BUG] DeepSeek 达到请求限制时 `pi -p` 退出码错误** (#13319)
- **摘要**: 当模型返回 HTTP 200 但因 Token 限制停止时，程序应正常退出，但实际输出了 0 字节。
- **状态**: 已关闭。

**8. [BUG] Windows 下 `pi-env` 状态读取语言不兼容** (#13328)
- **摘要**: Windows 服务状态检查依赖于英语 "Running" 文本，在德语等系统下会误判为停止。
- **状态**: 开放中。

**9. [BUG] 终端 HTTP 错误被 OpenAI Codex SSE 传输错误地重试** (#13312)
- **摘要**: 400/401/404 等客户端错误不应被重试逻辑捕获，导致不必要的延迟。
- **状态**: 开放中。

**10. [BUG] Autocomplete 显示完整的包源地址而非描述** (#13316)
- **摘要**: 命令补全功能中，包源路径遮挡了工具描述，影响可读性。
- **状态**: 已关闭。

---

## 4. 重要 PR 进展

**1. [UI/UX] 优化新手引导体验** (#13314)
- **内容**: 将 "Show me around" 重新设计为单步向导，支持 Back/Next 导航，并在结束时引导用户分享设备。
- **状态**: 已关闭。

**2. [UI/UX] 首页增加 "New project" 命令** (#13330)
- **内容**: 在 Cmd+K 命令菜单中添加 `pi.coding.new-project`，补全了 Rail 和开始屏幕的功能。
- **状态**: 已关闭。

**3. [视觉] 工作区标记改为 3D 立方体动画** (#13320)
- **内容**: 将原有的 Braille Comet 替换为由 T/L 型积木组成的 3x3x3 立方体，提供更直观的视觉反馈。
- **状态**: 开放中。

**4. [系统] Windows 平台 Node.js 版本锁定** (#13325, #13324)
- **内容**: 统一锁定 Node v26.13.1 版本，修复 Windows x64 和 arm64 架构下的版本不一致问题。
- **状态**: 已关闭。

**5. [系统] This device 命令通过 pi-env 守护进程运行** (#13301)
- **内容**: 修复 Windows 下进程树无法被 `taskkill` 正确清理的问题，提升跨平台命令执行稳定性。
- **状态**: 已关闭。

**6. [系统] MCP stdio 服务器通过 pi-env 守护进程启动** (#13329)
- **内容**: 改进 Windows 平台 stdio 服务器生命周期管理，防止僵尸进程残留。
- **状态**: 开放中。

**7. [系统] Windows 文件夹列表处理 EPERM 错误** (#13326)
- **摘要**: 修复在 Windows 上列出包含 `DumpStack.log.tmp` 等特殊文件的目录时崩溃的问题。
- **状态**: 开放中。

**8. [系统] 终端配置：区分命令 Shell 和终端 Shell** (#13323)
- **内容**: 解决 agents' `bash` tool 和终端硬编码 Shell 不一致的问题，支持针对不同场景配置不同的 Shell。
- **状态**: 开放中。

**9. [系统] 修复全屏模式下滚动位置保持** (#13299)
- **内容**: 修复 `ScrollView` 在宽度变化时重新换行导致的滚动位置错乱。
- **状态**: 已关闭。

**10. [功能] 支持通过 `settings.json` 延迟第三方工具** (#13313)
- **内容**: 允许用户在不修改包源代码的情况下，通过配置文件将工具曝光设置为 "deferred"。
- **状态**: 已关闭。

---

## 5. 功能需求趋势
1.  **跨平台系统集成优化**: 开发者大量反馈 Windows 环境（`pi-env`、MCP stdio、This device）的兼容性问题，社区对稳定性和进程管理的关注度极高。
2.  **交互体验 (UX) 细节打磨**: Pi Roam 的 UI 反馈（立方体动画、全屏滚动、命令菜单）是当前 PR 的主要方向，社区追求更流畅的 TUI 体验。
3.  **模型生态扩展**: 对 DeepSeek、Gemini Helium 等新模型的支持以及对 OpenAI 兼容层的错误处理优化是高频需求。

---

## 6. 开发者关注点
1.  **Windows 适配**: `pi-env` 服务状态读取、文件系统权限、Node 版本锁定是 Windows 用户的痛点。
2.  **编码工具稳定性**: `grep`/`find` 行为不一致、Codemode 语法错误、光标渲染问题直接影响生产力。
3.  **配置灵活性**: 希望通过配置文件而非源码修改来控制工具曝光和终端 Shell 设置，以适应不同的开发环境。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期**: 2026-12-19  
**数据来源**: [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)  
**分析周期**: 过去 24 小时

---

## 1. 今日速览
过去 24 小时内，Qwen Code 仓库出现 **50 个新 Issues** 和 **50 个活跃 PR**。社区主要聚焦于 **CI 流水线稳定性优化**（如解决 CI 失败和测试抖动问题）以及 **性能调优**（包括 Managed Agent 启动速度、ACP 响应延迟和内存占用）。此外，**OAuth 会话撤销** 和 **日志查看器** 等新功能正在积极开发中。

---

## 2. 版本发布
无新版本发布。

---

## 3. 社区热点 Issues
以下为过去 24 小时内评论数最高的 10 个 Issue，反映了当前社区最关注的技术瓶颈和需求：

| # | 标题 | 作者 | 状态 | 重要性分析 |
| :--- | :--- | :--- | :--- | :--- |
| #19676 | Main CI failed: TS file size ratchet test | qwen-code-dev-bot | 🔴 Open | **CI 稳定性**：核心测试失败，影响主分支构建，需尽快修复。 |
| #20732 | Main CI failed: no test identified | qwen-code-dev-bot | 🔴 Open | **CI 稳定性**：测试识别机制失效，导致构建阻塞。 |
| #17045 | Land 1.0 Preview loop kernel on main | qqqys | 🟡 In Progress | **架构演进**：1.0 版本核心事件驱动内核迁移，涉及重大重构。 |
| #21250 | Managed Agent gate: MySQL locking test failure | qwen-code-dev-bot | 🔴 Open | **数据持久化**：MySQL 并发读写锁测试失败，影响 Managed Agent 稳定性。 |
| #10908 | CI test time bound by module import cost | yiliang114 | 🔴 Open | **性能瓶颈**：测试耗时过长，主要受模块导入成本影响，需优化构建流程。 |
| #19476 | Move qwen serve into its own package | qqqys | 🟡 In Progress | **代码重构**：将 serve 模块独立，减少依赖复杂度，提升可维护性。 |
| #21254 | Reduce pause between streamed replies | doudouOUC | 🔴 Open | **用户体验**：Managed Agent 流式响应间隔过长，需优化延迟。 |
| #21268 | Evaluate Bun AOT for faster startup | yiliang114 | 🔴 Open | **技术选型**：探索 Bun AOT 编译以优化 CLI 和 ACP 冷启动性能。 |
| #19577 | Support tools.executionSandbox in qwen serve | pajitosingh | 🔴 Open | **功能增强**：IDE 集成中支持工具执行沙箱，解决终端与工具隔离问题。 |
| #21297 | Unchanged-read dedup stubs ranged re-reads | timwalls | 🔴 Open | **文件操作**：重复读取未变文件的优化存在 Bug，影响非思考模型的效率。 |

---

## 4. 重要 PR 进展
以下为过去 24 小时内活跃的 10 个关键 PR，涵盖功能开发、性能优化和 bug 修复：

| # | 标题 | 作者 | 类型 | 核心内容 |
| :--- | :--- | :--- | :--- | :--- |
| #21000 | Disconnect WS/SSE on OAuth revocation | wenshao | ✨ Feature | OAuth 会话撤销时主动断开 WebSocket 和 SSE 流，防止资源泄露。 |
| #21238 | Surface fast-model health warning | wenshao | ✨ Feature | 在 Web Shell 中展示模型健康警告和标题错误，提升可观测性。 |
| #21300 | Persist per-request model telemetry | wenshao | ✨ Feature | 实现 Managed Agent 请求级遥测，补全 Web Shell 使用轨迹面板。 |
| #21206 | Add bounded daemon log viewer | wenshao | ✨ Feature | 在 Web Shell 诊断视图中新增只读的守护进程日志查看器。 |
| #21207 | Surface ACP tree memory pressure | wenshao | ✨ Feature | 在 Web Shell 中展示 ACP 树内存压力、性能快照和运行时停止信号。 |
| #21234 | Auto-bind session PRs for fork worktree | wenshao | 🐛 Fix | 自动绑定 fork 工作树 PR 与会话 PR，解决 PR 识别混乱问题。 |
| #21155 | Share bounded auto-memory scan cache | wenshao | ⚡ Perf | 共享自动内存扫描缓存，限制扫描并发，提升跨会话提示词延迟。 |
| #21158 | Remove sync git spawn on hot path | wenshao | ⚡ Perf | 移除 ACP 热路径中的同步 Git 调用和冗余字符串化，降低延迟。 |
| #21293 | Speed up local Managed Agent startup | wenshao | ⚡ Perf | 优化本地 Managed Agent 启动和关闭流程，减少控制平面开销。 |
| #21219 | Scale autofix-pr watches incrementally | wenshao | ⚡ Perf | 按增量工作树变化扩展 autofix-pr 监听，支持热/冷分层和弱 ETag。 |

---

## 5. 功能需求趋势
从 Issues 和 PR 中提炼出社区关注的核心功能方向：

1. **CI/CD 稳定性**：高频出现 CI 失败和测试抖动问题，社区呼吁优化测试流程和构建机制。
2. **性能优化**：
   - **启动速度**：Managed Agent、ACP 和 CLI 的冷启动与恢复速度是焦点。
   - **延迟降低**：流式响应间隔、ACP 热路径同步开销需进一步压缩。
   - **内存管理**：ACP 树内存压力、日志缓存和索引持久化是优化重点。
3. **架构与重构**：
   - 模块独立化（如 `qwen serve` 独立包）。
   - 1.0 版本核心内核迁移。
4. **IDE 集成增强**：工具沙箱支持、ACF 表单交互、Web Shell 诊断功能。

---

## 6. 开发者关注点
1. **测试环境**：模块导入成本过高导致 CI 耗时过长，需引入懒加载或缓存机制。
2. **并发与锁**：MySQL 并发读写锁测试失败，需优化数据库事务隔离级别。
3. **功能缺失**：
   - Python SDK 缺少进程内 MCP 服务器支持。
   - 未变文件读取的优化存在缺陷。
4. **开发者体验**：
   - 需要更直观的模型健康监控和日志查看工具。
   - OAuth 会话撤销流程需更清晰的错误处理。

---
**数据统计**：50 个新 Issues，50 个活跃 PR，无新版本发布。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI (Codewhale) 社区动态日报
**日期：** 2026-12-19  
**分析对象：** github.com/Hmbown/DeepSeek-TUI (实际仓库为 Codewhale)

---

### 1. 今日速览
过去24小时内，项目**无新版本发布**。社区活跃度主要集中在**功能增强**与**安全维护**。核心亮点包括为 CJK（中日韩）查询优化 Web 搜索召回率，以及完善云工作区移交时的会话密钥管理机制。同时，项目进行了一系列依赖项的自动更新，并修复了 TUI 界面在窄终端下的显示截断问题。

### 2. 版本发布
*无新版本发布。*

---

### 3. 社区热点 Issues (Top 10)

本次共更新 5 个 Issues，主要围绕**中文搜索优化**和**Bug 修复**。

1.  **#7791 - [OPEN] Improve web_search recall for CJK queries**
    *   **重要性：** 高。针对中日韩（CJK）用户的核心痛点，解决搜索召回率低的问题。
    *   **摘要：** 提出通过脚本折叠、查询变体和 CJK 感知的后端路由来提升中文搜索体验。

2.  **#7827 - [OPEN] [bug] Reply says a session is deliberately not in the file, but the saved file contains it**
    *   **重要性：** 中。涉及会话文件保存逻辑的 Bug，可能影响数据持久化的一致性。
    *   **摘要：** 代理反馈说某个会话被故意移除，但保存的文件中却包含该会话，引发了逻辑矛盾。

3.  **#7822 - [OPEN] [bug] The example command in the usage notes does not work**
    *   **重要性：** 中。文档与实际功能不符，可能降低新用户的使用体验。
    *   **摘要：** 使用说明中的示例命令无法运行，但代理却声称该命令已执行成功。

4.  **#7821 - [OPEN] [bug] Review assignment uses reviewers with listed conflicts**
    *   **重要性：** 中。影响代码评审流程的准确性，可能导致冲突评审人被错误分配。
    *   **摘要：** 在分配评审人时，系统使用了存在利益冲突的评审者，并回复说所有槽位已填满。

5.  **#7823 - [OPEN] security sweep 2026-12-18**
    *   **重要性：** 高。自动化安全扫描发现权限配置问题。
    *   **摘要：** CodeQL 检测到 HTTP 403 错误，提示 `GITHUB_CODEWHALE_SECURITY_PAT` 未配置，导致无法读取安全警报。

---

### 4. 重要 PR 进展 (Top 10)

本次共更新 14 个 PR，其中 2 个已关闭，主要涉及**多语言搜索支持**、**云工作区安全**、**TUI UI 修复**及**依赖更新**。

1.  **#7833 - [OPEN] feat(web_search): add a keyless Baidu HTML hop for Chinese queries**
    *   **内容：** 在 DuckDuckGo 和 Bing 的搜索抓取回退链中增加了无密钥的 Baidu HTML SERP 支持。
    *   **亮点：** 针对 35 个真实 CJK 查询测试，Baidu 在前 5 名结果中能覆盖 73.9% 的查询关键词，显著提升中文搜索能力。

2.  **#7819 - [CLOSED] feat(account): add CLI cloud workspace handoffs**
    *   **内容：** 为 CLI 用户添加与桌面版相同的云工作区移交流程。
    *   **亮点：** 实现了 `codewhale account handoff` 命令，支持环境发现、启动、状态查询、日志跟随和恢复重连功能。

3.  **#7826 - [CLOSED] Add Engine session-key revision and revocation for cloud handoffs**
    *   **内容：** 为云工作区移交添加会话密钥的修订和撤销功能。
    *   **亮点：** 实现了 `PUT /v1/providers/{id}/key` 接口，支持会话范围的密钥更新，增强了云端会话的安全性。

4.  **#7825 - [CLOSED] Add shared Engine voice profile...**
    *   **内容：** 在 Engine 中添加共享的语音配置，支持 `codewhale voice setup` 和 TUI "Read this message" 功能。
    *   **亮点：** 统一了 CLI/TUI 和 App 的语音合成（TTS）与语音识别（ASR）配置，无需为每个工具单独配置。

5.  **#7824 - [OPEN] fix(engine): bound blocking Responses calls across SSE keepalives**
    *   **内容：** 修复 SSE（Server-Sent Events）心跳包导致的阻塞调用超时问题。
    *   **亮点：** 解决了网关仅发送心跳包时，引擎无限期等待摘要消息导致阻塞的隐患。

6.  **#7820 - [OPEN] fix(tui): wrap activity rows instead of clipping them**
    *   **内容：** 修复 TUI 界面在窄终端下转录行被截断的问题。
    *   **亮点：** 现在活动摘要行会自动换行而不是显示 `...`，确保在窄终端中也能完整阅读信息。

7.  **#7687 - [OPEN] [area:localization, lang:zh] feat(providers): add GenMagic OpenAI-compatible provider**
    *   **内容：** 添加 GenMagic 作为内置的 OpenAI 兼容提供商。
    *   **亮点：** 遵循标准描述符模式，支持默认覆盖、黄金测试和文档，增强了本地化提供商的支持。

8.  **#7531 - [OPEN] [enhancement] feat(engine): local multi-whale runtime and Whale cards**
    *   **内容：** 引入本地多 Whale 运行时和 Whale 卡片功能。
    *   **亮点：** 每个 Whale 独立运行在本地目录，解决了主分支的信用和阻塞调用检查问题。

9.  **#7830 - [OPEN] chore(deps): bump ansi-to-tui from 8.0.1 to 9.0.0**
    *   **内容：** 依赖更新，将 `ansi-to-tui` 升级至 9.0.0 版本。
    *   **亮点：** 修复了渲染相关的潜在 Bug，提升终端渲染性能。

10. **#7828 - [OPEN] chore(deps): bump clap from 4.6.7 to 4.6.10**
    *   **内容：** 依赖更新，将 `clap` 命令行参数解析库升级至 4.6.10。
    *   **亮点：** 包含性能优化和 Bug 修复。

---

### 5. 功能需求趋势
从 Issues 和 PR 的分析来看，社区关注的重点方向包括：
*   **多语言搜索优化：** 针对 CJK（中文、日文、韩文）环境的搜索召回率提升是当前最活跃的功能开发方向。
*   **云端协作与安全：** 云工作区移交的会话密钥管理、修订与撤销机制正在完善，旨在提高云端会话的安全性。
*   **TUI 体验打磨：** 修复窄终端下的文本截断问题，提升终端用户界面的可读性。

### 6. 开发者关注点
*   **依赖管理：** 大量 PR 依赖于 Dependabot 进行 Rust 生态的依赖项（如 `clap`, `tracing`, `windows-sys`）更新，开发者对自动化依赖维护表示满意。
*   **Bug 修复反馈：** 多个 Bug 报告集中在文档与实际行为不符、会话文件逻辑冲突以及评审人分配规则上，说明社区在深入测试代码生成与审查功能。

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*