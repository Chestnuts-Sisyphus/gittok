# AI CLI 工具社区动态日报 2026-12-14

> 生成时间: 2026-12-14 08:49 UTC | 覆盖工具: 9 个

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
**日期**: 2026-12-14
**数据来源**: github.com/github/copilot-cli

---

## 1. 今日速览
GitHub Copilot CLI 今日发布了 `v1.0.126-4` 版本，重点优化了浏览器自动化体验及 MCP OAuth 认证流程。社区活跃度较高，新增了 8 个待处理 Issues，主要集中在 Windows 沙箱环境兼容性、AHP 会话共享机制以及权限管理的细节修复上。

---

## 2. 版本发布
### 📦 v1.0.126-4
*   **更新浏览器自动化**: 升级 Browser Use 至 0.4.0，显著提升脚本执行速度，增强导航可靠性，并保留浏览器授权状态。
*   **修复认证问题**: 修复了 Copilot CLI 在无头服务器模式下，共享 `COPILOT_HOME` 的进程能正确复用 MCP OAuth 登录状态的问题。

---

## 3. 社区热点 Issues

1.  **#997 [OPEN] Linux 命令执行语法错误**
    *   **摘要**: 升级后 Copilot 在 Linux 上报错 `Syntax error: ")" unexpected`。
    *   **重要性**: 高。影响 Linux 用户的日常开发工作流，涉及环境兼容性问题。

2.  **#4647 [OPEN] MCP 兼容性问题**
    *   **摘要**: v1.0.81 版本更新后导致 chroma-mcp 服务器无法正常连接。
    *   **重要性**: 中。反映了 MCP 生态扩展时的版本兼容性挑战。

3.  **#5759 [OPEN] GitHub Enterprise Managed User (OIDC) 登录问题**
    *   **摘要**: 在配置 Fabric 能力时，Microsoft 认证窗口报错 `SPN-GITHUB_MANAGED_USER_OIDC`。
    *   **重要性**: 中。涉及企业级身份验证流程，对使用 GitHub Managed User 的用户影响较大。

4.  **#5758 [OPEN] AHP 会话共享冲突**
    *   **摘要**: Windows 上第二个 CLI 进程无法启动 Remote Hosting 或列出会话，因为第一个进程占用了共享目录。
    *   **重要性**: 高。揭示了多进程环境下 AHP（Advanced GitHub Session）的并发控制逻辑缺陷。

5.  **#5756 [OPEN] 权限限制被绕过**
    *   **摘要**: 在某些特定配置下（如 `-p` 参数），`@` 导入指令、Hook 限制和 URL 禁止列表被忽略。
    *   **重要性**: 高。存在潜在的安全风险或逻辑漏洞。

6.  **#5755 [OPEN] Windows 沙箱崩溃**
    *   **摘要**: Windows 11 Build 26300.10248+ 上，沙箱模式下的所有 Shell 命令均因 `CreateProcessSecurityEnvironment failed (0x80070005)` 而失败。
    *   **重要性**: 极高。涉及操作系统新版本兼容性及底层安全机制调用失败。

7.  **#5656 [OPEN] AHP 会话发布元数据冲突**
    *   **摘要**: 当 `workspace.yaml` 中的 `cwd` 与 AHP 目录配置不一致时，`host.publishSession` 报错。
    *   **重要性**: 中。影响远程会话管理的稳定性。

8.  **#5468 [OPEN] 远程控制连接失败**
    *   **摘要**: GitHub Mobile 和网页端无法控制本地 Copilot 会话，报错 `sealed value must bind this connection's challenge`。
    *   **重要性**: 中。影响跨设备协作体验。

9.  **#5715 [OPEN] 功能请求：自定义桌面通知**
    *   **摘要**: 希望允许 Agent 通过桌面应用发送自定义通知，而不仅仅是会话级事件。
    *   **重要性**: 中。提升用户体验的增强需求。

10. **#5058 [CLOSED] Datadog MCP OAuth 失败**
    *   **摘要**: Datadog 服务的 Token 交换失败（`invalid_grant`）。
    *   **重要性**: 低（已关闭）。属于已解决的特定服务集成问题。

---

## 4. 重要 PR 进展
*当前 24 小时内无新的 Pull Requests 更新。*

---

## 5. 功能需求趋势

*   **多进程与并发控制**: Issue #5758 和 #5656 集中反映了用户在 Windows 上使用多实例或远程会话时的并发管理痛点。
*   **权限与安全边界**: Issue #5756 提出了关于 `@` 导入限制和 Hook 机制在特定参数下失效的担忧，社区高度关注权限管控的严谨性。
*   **跨平台兼容性**: Linux (#997) 和 Windows (#5755) 的环境问题频发，显示出新操作系统版本更新后 Copilot CLI 需要尽快适配。
*   **MCP 生态集成**: 兼容性问题 (#4647) 和 OAuth 认证问题 (#5058) 表明，随着 MCP 生态的繁荣，SDK 的健壮性和集成能力成为关注焦点。

---

## 6. 开发者关注点

1.  **Windows Build 26300+ 兼容性**: 开发者反馈在最新的 Windows 11 版本中，沙箱功能完全失效，阻碍了自动化脚本的执行。
2.  **认证流程稳定性**: 无论是 MCP 服务器的 OAuth Token 交换，还是 Enterprise Managed User 的 OIDC 登录，认证环节仍是报错的重灾区。
3.  **会话管理复杂性**: 远程控制（AHP）在不同进程间的状态同步和目录所有权管理显得较为脆弱，容易出现冲突。
4.  **配置文件与目录一致性**: `workspace.yaml` 与实际工作目录（cwd）不一致导致的元数据冲突，给配置管理带来了额外负担。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

# Kimi Code CLI 社区动态日报

**日期**: 2026-12-14  
**仓库**: MoonshotAI/kimi-cli  
**分析师**: AI 开发工具技术分析师

---

## 1. 今日速览

*   **维护工作聚焦**: 过去24小时内，项目维护者集中精力解决跨平台兼容性问题，特别是针对 Windows 环境下的测试用例稳定性。
*   **跨平台兼容性修复**: 修复了测试套件中因 Windows 系统换行符处理差异导致的问题，确保 CLI 工具在不同操作系统上的一致性表现。
*   **无新版本发布**: 仓库保持稳定迭代状态，暂无新版本发布，社区反馈集中在现有功能的完善与 Bug 修复。

---

## 2. 版本发布

> **无新版本发布**

---

## 3. 社区热点 Issues

> **说明**: 过去24小时内未检测到活跃的 Issue 更新，社区暂无待解决的重大功能需求或 Bug 反馈。

---

## 4. 重要 PR 进展

### #2558: fix(tests): improve Windows cross-platform test compatibility
*   **作者**: panandicoding
*   **状态**: **CLOSED** (已合并)
*   **重要性**: ⭐⭐⭐⭐⭐
*   **摘要**: 修复了测试套件中两个关键的 Windows 跨平台兼容性问题。
    1.  **换行符处理**: 在 `test_background_tools.py` 中，`Path.write_text()` 默认行为在 Windows 会将 `\n` 转换为 `\r\n`，这可能导致测试逻辑判断失败。修复方案是在写入文本时显式指定 `newline=""`。
    2.  **路径分隔符**: 修复了 Windows 系统路径分隔符与 Unix 路径不兼容的问题，确保测试环境在 Windows 上也能正常运行。
*   **影响**: 提升了 CI/CD 流程在 Windows 环境下的稳定性，降低了开发者本地运行测试的门槛。

**[查看 PR 详情](https://github.com/MoonshotAI/kimi-cli/pull/2558)**

---

## 5. 功能需求趋势

> **说明**: 由于过去24小时内 Issue 更新为 0，无法从 Issue 中提取具体的功能需求趋势。当前的社区活跃度主要体现为代码层面的维护工作。

---

## 6. 开发者关注点

*   **跨平台测试稳定性**: 开发者非常关注 CLI 工具在 Windows 和 Unix-like 系统之间的兼容性。Windows 的换行符和路径处理机制（如 `\r\n` vs `\n`，`/` vs `\`）是高频的“坑”点，确保测试代码不依赖特定平台的默认行为至关重要。
*   **测试覆盖率与可维护性**: 社区（维护者）倾向于维护小而精的 PR（<100行），强调在提交修复前应先确认是否已有相关 Issue，以保持代码库的整洁和可维护性。

**[查看完整 PR 列表](https://github.com/MoonshotAI/kimi-cli/pulls)**

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报
**日期：** 2026-12-14  
**来源：** github.com/anomalyco/opencode

---

## 1. 今日速览
今日社区活跃度较高，主要集中在 **v2 版本的 Bug 修复** 和 **插件系统稳定性** 的改进上。开发团队在 24 小时内合并了 14 个 PR，解决了 TUI 会话状态共享、Markdown 主题渲染以及原生插件 API 丢失 ID 等关键问题。同时，关于 **Zen 模型计费** 和 **Nix 构建环境** 的讨论仍在持续，显示出社区对项目工程化质量和模型计费透明的强烈关注。

---

## 2. 版本发布
*无新版本发布。*

---

## 3. 社区热点 Issues (Top 10)

1.  **[支付问题] 支付被拒绝：订阅续费失败** (#45278)
    *   **重要性：** 核心用户体验
    *   **摘要：** 用户反映现有卡在订阅续费时突然被拒绝，尽管银行确认卡正常且过去 3 个月使用良好。
    *   **社区反应：** 获得极高关注度 (53+ 评论)，急需技术团队排查网关或风控逻辑。

2.  **[TUI Bug] TUI 会话标签页在本地和远程服务器间共享** (#47998)
    *   **重要性：** 核心功能缺陷
    *   **摘要：** v2 TUI 在切换服务器时错误地恢复了旧服务器的标签页，导致上下文混乱。
    *   **社区反应：** 已有 PR (#70890) 修复该问题，获 6 个点赞。

3.  **[Web/Markdown] Markdown 输出忽略主题颜色配置** (#61221)
    *   **重要性：** UI/UX 视觉体验
    *   **摘要：** Web 端的 Markdown 渲染为单色，而 TUI 正确应用了主题色，导致视觉不一致。

4.  **[插件系统] Native 插件无法获取 SessionID** (#70860, #70883)
    *   **重要性：** 插件开发稳定性
    *   **摘要：** 在 `opencode-native` 中注册的 TypeScript TUI 插件，其面板输入 `PanelInput.sessionID` 为空，导致插件无法正确关联会话。

5.  **[Web/Markdown] 跨会话文件变更泄漏** (#41399)
    *   **重要性：** 数据准确性
    *   **摘要：** 在同一目录运行两个会话时，其中一个会话的 "Files Changed" 面板会错误显示另一个会话的修改记录。

6.  **[文档] v2 文档严重滞后于 v1** (#50683)
    *   **重要性：** 用户上手门槛
    *   **摘要：** 社区抱怨 v2 文档信息缺失、过时且导航体验极差，呼吁维护团队更新文档。

7.  **[计费/功能] Zen 模型禁用开关未生效** (#41697)
    *   **重要性：** 企业级功能逻辑
    *   **摘要：** 用户配置了禁用 Zen 模型，但 Codex 仍自动调用并产生计费，Gateway 未强制执行策略。

8.  **[CLI] v2 根命令不再支持 `-m` 模型参数** (#56218)
    *   **重要性：** 命令行兼容性
    *   **摘要：** v1 中常用的 `opencode -m <model>` 启动方式在 v2 根命令中被拒绝，需要切换到子命令。

9.  **[移动端] iOS 语音转写语言识别错误** (#56973)
    *   **重要性：** 移动端体验
    *   **摘要：** iOS 上语音转写俄语时出现拉丁转写错误，且缺少语言选择设置。

10. **[构建系统] Nix 构建环境验证不完整** (#52863)
    *   **重要性：** 开发者工具链
    *   **摘要：** `nix-eval` 仅验证路径而不实际构建，可能导致有缺陷的 Nix 衍生物在合并前被忽略。

---

## 4. 重要 PR 进展 (Top 10)

1.  **[Bug Fix] TUI：按服务器隔离标签页和终端选择** (#70890)
    *   **修复：** 修复了服务器间标签页和布局相互干扰的问题，确保每个服务器独立恢复状态。

2.  **[New Feature] 支持 GitHub Copilot 决策模型** (#70873)
    *   **功能：** 原生集成 GitHub Copilot 的决策模型，利用现有认证机制。

3.  **[Bug Fix] 会话统计 Token 计数钳制** (#70887)
    *   **修复：** 修复了会话统计中可能出现负数 Token 计数的问题，确保数据准确性。

4.  **[Bug Fix] 保留跨终端的暂存提示** (#70886)
    *   **修复：** 修复了在多个终端间切换时，误删除其他终端已输入草稿的问题。

5.  **[Bug Fix] 修复 CLI 插件版本配置** (#70872)
    *   **修复：** 修正了添加新版本插件时导致旧版本未被替换而加载重复版本的问题。

6.  **[Bug Fix] 恢复本地写入前的会话序号** (#70879)
    *   **修复：** 防止新消息重用已被占用的序列号，修复了本地会话发布时的数据竞争。

7.  **[Bug Fix] MCP Web 搜索完整解析 SSE 事件** (#70869)
    *   **修复：** 修复了 Exa 提供商在 SSE 字段无空格时返回空结果的问题。

8.  **[Bug Fix] 保留远程图片** (#70868)
    *   **修复：** 修复了内联字节预算修剪时错误移除 URL 图片的问题。

9.  **[Bug Fix] 修复 ripgrep 返回的 Unix 文件名中的反斜杠** (#70867)
    *   **修复：** 修复了搜索工具将 Unix 路径分隔符误认为反斜杠导致文件名解析错误的问题。

10. **[Refactor] 移除桌面端 oxc 构建依赖** (#70881)
    *   **优化：** 移除了不必要的构建依赖，优化了构建速度。

---

## 5. 功能需求趋势

从 Issues 数据分析，社区对以下方向关注度最高：
*   **跨环境一致性：** TUI、Web 桌面端在渲染、会话管理和文件变更检测上的行为差异是主要抱怨点。
*   **插件系统：** `opencode-native` 插件开发环境不稳定，特别是关于 `sessionID` 和 UI 事件（如滚动、面板）的 API 缺陷反馈集中。
*   **企业级功能：** 关于 MCP (Model Context Protocol) 的安全策略配置、Zen 模型的细粒度计费控制呼声强烈。
*   **移动端体验：** iOS 语音输入和特定平台下的功能可用性仍需提升。

---

## 6. 开发者关注点

*   **稳定性与 Bug 修复：** 今日大量 PR 旨在修复 v2 版本引入的稳定性问题，包括 Token 计数、SSE 解析和文件搜索逻辑。
*   **构建与依赖管理：** 针对 Nix 构建流程和 Bun/Turbo 并行构建导致的内存溢出 (OOM) 问题有具体的技术反馈。
*   **文档维护：** 文档滞后于代码开发是阻碍用户反馈和问题解决的一大障碍，社区呼吁维护 v1 文档或同步更新 v2。
*   **CLI 兼容性：** v2 对命令行接口进行了重构，破坏了 v1 的部分使用习惯，需要开发者注意 CLI 子命令的变化。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

你好！我是专注于 AI 开发工具的技术分析师。基于 2026-12-14 的 GitHub 数据，为你生成以下 Pi 社区动态日报。

---

# Pi 社区动态日报 (2026-12-14)

## 1. 今日速览
**OpenAI Codex 连接稳定性成为最大痛点**，导致交互界面卡死的高优先级问题（#4945）获得 88 个评论，社区对此反应强烈。与此同时，Windows 平台的多项核心体验优化（如 SSH 密码提示、Shell 查找性能、Key Vault 支持）在过去 24 小时内密集修复并合并，显著改善了桌面端的可用性。

## 2. 版本发布
**无**。当前版本处于活跃开发阶段，无新 Release 发布。

## 3. 社区热点 Issues

1.  **#4945 [OPEN] OpenAI Codex 连接可靠性问题**
    *   **重要性**: ⭐⭐⭐⭐⭐ (P0 级)
    *   **摘要**: `openai-codex` / `gpt-5.5` 经常导致交互式 TUI 界面卡在 "Working..." 状态，无流式输出或工具调用，仅能通过按 ESC 恢复。
    *   **社区反应**: 获得极高关注度（88 评论，35 赞），是过去 24 小时讨论最热烈的问题。

2.  **#12965 [OPEN] Google AI Ultra 提示缓存命中率低**
    *   **重要性**: ⭐⭐⭐⭐ (性能优化)
    *   **摘要**: 在单账号会话中，`google-interactions` API 的提示缓存命中率异常低（约 46%），严重影响响应速度。

3.  **#10162 [OPEN] 过多输入图像导致代理任务停止**
    *   **重要性**: ⭐⭐⭐⭐ (功能限制)
    *   **摘要**: Pi 代理在处理大量图像输入时，任务会意外中断，破坏了其作为长期 babysitter 的可靠性。

4.  **#12471 [OPEN] Pi Durable 批处理工具调用指导**
    *   **重要性**: ⭐⭐⭐ (架构优化)
    *   **摘要**: 建议修改 `CodingTools` 的系统提示，鼓励模型在输入已知且无依赖时批量执行独立工具调用。

5.  **#11692 [CLOSED] OAuth 刷新令牌丢失**
    *   **重要性**: ⭐⭐⭐⭐ (认证稳定性)
    *   **摘要**: 启动目录刷新期间 RPC 进程停止导致 `invalid_grant` 错误。此问题已通过 PR #13088 修复。

6.  **#12428 [OPEN] MCP OAuth 刷新失败重试机制缺陷**
    *   **重要性**: ⭐⭐⭐ (MCP 集成)
    *   **摘要**: 当 MCP 服务器的 Token 刷新失败时，系统会在每次工具调用时重复重试，造成资源浪费。

7.  **#12987 [CLOSED] Google Neon 恶性响应未重试**
    *   **重要性**: ⭐⭐⭐ (模型兼容性)
    *   **摘要**: 使用 Google 子账号时收到格式错误的响应，系统未触发重试机制。已修复。

8.  **#13116 [CLOSED] Codex 模型输出 Token 截断**
    *   **重要性**: ⭐⭐⭐ (核心功能)
    *   **摘要**: 从其他模型切换到 Codex 后，输出 Token 被限制为 16，导致长参数工具调用中断。已修复。

9.  **#13108 [CLOSED] Codemode 恶意 MCP 服务器调用**
    *   **重要性**: ⭐⭐⭐ (安全)
    *   **摘要**: 在 d3a56cf94 提交后，Codemode 可能错误地调用不同的 MCP 服务器，且无任何提示。

10. **#13119 [CLOSED] 添加 iFlytek Spark MaaS 支持**
    *   **重要性**: ⭐⭐ (新模型)
    *   **摘要**: 新增对 iFlytek `spark-x2.6` 和 `spark-x2.6-4b` 模型的内置支持。

## 4. 重要 PR 进展

1.  **#13123 [OPEN] 修复聊天输出在设置更改时消失**
    *   **内容**: 优化 `/settings` 中的 "Show link URLs" 和 "Notices" 功能，确保在重建聊天历史时保留当前的流式输出和工具运行状态。
    *   **链接**: [PR #13123](https://github.com/earendil-works/pi/pull/13123)

2.  **#13075 [CLOSED] Pi 首次启动动画优化**
    *   **内容**: 在首次启动时展示 Pi Roam 介绍动画，提升用户引导体验。

3.  **#12978 [CLOSED] TUI 流式渲染性能大幅提升**
    *   **内容**: 优化 Markdown 流式渲染，仅重新解析新增的顶级块，缓存已解析的 Token。将 100KB 消息的解析成本从 ~8ms 降至 ~0.7ms。

4.  **#13110 [OPEN] Windows 进程管理修复**
    *   **内容**: 修复 `pi-env` 守护进程在 Windows 上对 `exec` 命令的终止逻辑，确保正确处理进程树，避免遗漏子进程。

5.  **#13107 [CLOSED] Rust 工具链版本升级**
    *   **内容**: 将 `pi-env` 守护进程的 Rust 工具链从 1.96.0 升级至 1.100.1，解决 Windows 环境下的兼容性问题。

6.  **#13103 [CLOSED] Windows Shell 查找性能优化**
    *   **内容**: 修复 `powershell` 和 `bash` 工具每次命令前重复查找 Shell 的问题（耗时 100-150ms），提升执行效率。

7.  **#13106 [CLOSED] MCP OAuth 速率限制重试优化**
    *   **内容**: 修复当 OAuth Token 端点返回 HTTP 429 (Rate Limit) 时，每次工具调用都会触发两次刷新的问题，正确处理 `Retry-After` 头。

8.  **#13102 [CLOSED] 禁用 PowerShell 7 遥测**
    *   **内容**: 设置 `POWERSHELL_TELEMETRY_OPTOUT=1`，跳过 PowerShell 7 启动时的遥测数据收集，减少约 330ms 的启动开销。

9.  **#13088 [CLOSED] OAuth 刷新令牌与会话替换修复**
    *   **内容**: 修复了在 `/login` 后 `/new` 切换会话时，OAuth 刷新请求被误判为超时或触发虚假登录超时的问题。

10. **#13086 [CLOSED] Windows Key Vault 支持**
    *   **内容**: 修复了内置 Key Vault 在 Windows 上因 POSIX 权限检查失败而无法存储密钥的问题，支持本地文件存储。

## 5. 功能需求趋势

*   **多模态与长上下文稳定性**: 社区对多图输入处理和跨模型（如 DeepSeek 转 Codex）切换时的上下文管理表现出明显焦虑。
*   **MCP (Model Context Protocol) 生态成熟**: 修复了 Token 刷新失败、恶意服务器调用识别、以及导出内部 API 等底层架构问题，表明 MCP 正在成为核心基础设施。
*   **Windows 平台深度适配**: "Native Windows Experience" 成为近期开发重心，包括文件系统拼写、命名管道通信、Key Vault 和 PowerShell 集成。

## 6. 开发者关注点

*   **资源管理**: 关注内存占用（Context compaction 导致的内存峰值）和 Token 使用效率（缓存命中率）。
*   **交互体验 (UX)**: TUI 在设置更改时的闪烁、SSH 密码提示覆盖界面、以及终端关闭时的残留警告。
*   **调试与可观测性**: 期望增加对工具调用的输出文件清理控制，以及更清晰的错误日志（如 "truncateHead" 的元数据错误）。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

**DeepSeek TUI 社区动态日报 — 2026‑12‑14**  

---

## 1️⃣ 今日速览  
- 本日社区焦点集中在 **Google AI Ultra（Connect with Gemini）** 的完整落地：从 OAuth PKCE + DPoP 认证实现，到 UI/UX、计费隔离以及 Provider‑level 支持，多个相关 Issue 已在今天闭合。  
- 同时出现 **工具调度层面的关键缺陷**（`prune_context` 与自引用工具建议），以及 **安全扫荡**（Nightly security sweep）提示凭证配置异常，提醒运维团队尽快检查 CI Secrets。  

---

## 2️⃣ 版本发布  
> **暂无** 最近 24 小时内的正式 Release。  

---

## 3️⃣ 社区热点 Issues（共 8 条，全部列出）  

| # | 标题 / 关键点 | 重要性 | 社区反馈 | 链接 |
|---|----------------|--------|----------|------|
| **7770** | `prune_context` 可被发现但永不可调度 – loader 与 runner 状态不一致 | 高：影响所有依赖上下文裁剪的 agent，导致模型频繁报错 | 作者已在 Issue 中提供复现日志，已有 3 条评论讨论实现路径 | <https://github.com/codewhale-hq/Codewhale/issues/7770> |
| **7790** | 持久化工具调用身份 & 请求，以便 Replay 正确读取 | 高：Replay 功能是调试/审计的核心，缺失持久化会导致结果不一致 | 仅 1 条评论，但已引起对 `tool_call_before` Hook 行为的关注 | <https://github.com/codewhale-hq/Codewhale/issues/7790> |
| **7798** | Nightly security sweep 2026‑12‑14 – 缺失 `GITHUB_CODEWHALE_SECURITY_PAT` | 中：提醒 CI Secrets 配置错误，潜在安全风险 | Bot 自动生成，无人工评论，属于运维提示 | <https://github.com/codewhale-hq/Codewhale/issues/7798> |
| **7750** | **已关闭** – 支持 Google AI Ultra 通过 Connect with Gemini（计费‑quota） | 高：为 Ultra 计划用户提供原生访问，是本轮功能集的核心 | 关闭后已合入主分支，标记 “tracking” 便于后续追踪 | <https://github.com/codewhale-hq/Codewhale/issues/7750> |
| **7749** | **已关闭** – 在 CLI/TUI 中加入 Google AI Ultra 登录 UI、付费条款及断连流程 | 高：直接面向终端用户的体验改进 | 已完成文档与代码实现，社区暂无争议 | <https://github.com/codewhale-hq/Codewhale/issues/7749> |
| **7748** | **已关闭** – 为 Gemini Interactions API `perUserQuota` 添加 transport 与计费防护 | 中：技术实现细节，保证 Ultra 计划计费安全 | 合入后已通过 CI，未见回退 | <https://github.com/codewhale-hq/Codewhale/issues/7748> |
| **7747** | **已关闭** – 实现 Google AI Ultra PKCE + RFC 9449 ES256 DPoP OAuth 流 | 高：OAuth 安全升级的关键里程碑 | 代码审查通过，后续将用于 UI 认证 | <https://github.com/codewhale-hq/Codewhale/issues/7747> |
| **7795** | **已打开** – Disabled tools、blocking hooks、shell flag、ACP 在子‑agent 中失效 | 中：影响插件化与自定义工具链的可靠性 | 目前仅有创建者描述问题，尚未收到进一步讨论 | <https://github.com/codewhale-hq/Codewhale/issues/7795> |

> **趋势提示**：当前社区最关注的仍是 **Google AI Ultra（Connect with Gemini）** 的全链路接入与安全性，以及 **工具调度/恢复机制**（`prune_context`、自引用建议、Hook 持久化）的稳固。

---

## 4️⃣ 重要 PR 进展（10 条）  

| # | PR 标题 / 关键改动 | 类型 | 影响范围 | 链接 |
|---|-------------------|------|----------|------|
| **7796** | `ci: restore the required Windows test check name` | CI 修复 | Windows CI 流水线恢复，防止 protect‑main 规则误报 | <https://github.com/codewhale-hq/Codewhale/pull/7796> |
| **7797** | `fix(engine): avoid self‑referential tool suggestions` | 功能修复 | 防止被阻断的工具被再次建议，提升模型调度鲁棒性 | <https://github.com/codewhale-hq/Codewhale/pull/7797> |
| **7761** | `feat(providers): add Cysuo as a bundled provider` (zh) | 新增 Provider | 引入 Baidu AI Cloud 的 Cysuo 市场，拓宽中文模型生态 | <https://github.com/codewhale-hq/Codewhale/pull/7761> |
| **7684** | `build(deps): bump the windows group …` (dependabot) | 依赖升级 | Windows‑sys 与 windows crate 升级至 0.101.0，提升兼容性 | <https://github.com/codewhale-hq/Codewhale/pull/7684> |
| **7773** | `chore(deps): bump dtolnay/rust-toolchain …` | 依赖升级 | Rust 编译链升级至 1.120.0，获取最新语言特性和安全修复 | <https://github.com/codewhale-hq/Codewhale/pull/7773> |
| **7683** | `chore(deps): bump codewhale-hq/Codewhale …` | 依赖升级 | 主仓库子模块更新至最新提交，保持同步 | <https://github.com/codewhale-hq/Codewhale/pull/7683> |
| **7774** | `chore(deps): bump actions/checkout …` (已关闭) | 依赖升级 | GitHub Actions checkout 更新至 7.0.1，修复已知 bug | <https://github.com/codewhale-hq/Codewhale/pull/7774> |
| **7686** | `chore(deps): bump regex …` (已关闭) | 依赖升级 | 正则库升级至 1.13.2，包含若干 bug 修复 | <https://github.com/codewhale-hq/Codewhale/pull/7686> |
| **7772** | `chore(deps): bump actions/setup-node …` (已关闭) | 依赖升级 | Node 环境升级至 7.2.0，提升 CI 稳定性 | <https://github.com/codewhale-hq/Codewhale/pull/7772> |
| **7764** | `feat(session): conversation‑scoped session roles` | 新特性 | 引入会话角色（如 “code reviewer”），提升多角色协作的可控性 | <https://github.com/codewhale-hq/Codewhale/pull/7764> |

> **总体评估**：本周 PR 以 **依赖升级** 与 **安全/CI 稳定性** 为主；两项功能性 PR（#7797、#7764）直接关联到今日热点 Issue，预示着调度层面与会话管理的持续改进。

---

## 5️⃣ 功能需求趋势  

| 关注方向 | 具体需求表现 | 说明 |
|----------|--------------|------|
| **Google AI Ultra / Connect with Gemini** | 完整 OAuth PKCE + DPoP 认证、计费隔离、UI 登录/断连、Quota 传输 | 多个 Issue（#7750‑#7747）集中在同一计划的全链路实现，显示社区对 Ultra 计划的强烈需求。 |
| **工具调度与恢复** | `prune_context` 可调用性、工具持久化、避免自引用建议 | Issue #7770、#7790、#7795 以及 PR #7797 直指模型对工具调用的鲁棒性不足。 |
| **本地化/多语言模型** | 引入 Cysuo（中文模型市场） | PR #7761 表明中文生态模型需求正在上升。 |
| **会话角色与权限** | 会话级别的角色注入（如 “code reviewer”） | PR #7764 为协作型使用场景提供细粒度身份控制。 |
| **CI/依赖安全** | Windows 测试检查、依赖版本同步、Nightly security sweep | 多个 Dependabot PR 与安全扫荡 Issue 体现社区对持续交付安全的关注。 |

---

## 6️⃣ 开发者关注点（痛点 & 高频需求）  

1. **工具调用一致性** – `prune_context` 与自引用工具建议导致模型频繁报错，迫切需要统一的调度策略和错误信息。  
2. **Replay / 调试可追溯性** – 缺失工具调用的持久化信息，使得回放（Replay）结果与真实运行不一致，影响调试效率。  
3. **OAuth 安全细节** – 对 Ultra 计划的 PKCE + DPoP 实现提出高安全要求，社区期望官方提供成熟、文档完整的实现模板。  
4. **多语言模型支持** – 中文模型（Cysuo）加入需求突出，说明国内用户对本地化模型的使用频率提升。  
5. **CI 凭证与安全** – Nightly security sweep 报告缺失安全 Token，提示 CI 环境凭证管理仍是隐蔽风险点。  

**建议**：在下一个迭代里优先合并 `prune_context` 调度修复、工具持久化 Hook，以及完善 Google AI Ultra OAuth 流程的文档与示例；同步发布对应的安全凭证检查脚本，降低 CI 环境的误配置风险。  

--- 

*本日报由 DeepSeek TUI 社区数据自动抽取并人工筛选编写，供开发者快速把握社区最新动向。*

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*