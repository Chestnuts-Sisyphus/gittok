# AI CLI 工具社区动态日报 2026-12-15

> 生成时间: 2026-12-15 14:51 UTC | 覆盖工具: 9 个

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

**Claude Code Skills 社区热点报告**  
（数据截至 2026‑12‑15）

---  

## 1️⃣ 热门 Skills 排行（评论/关注度最高的 5‑8 条 PR）

| # | Skill（PR） | 功能概述 | 社区讨论热点 | 当前状态 |
|---|------------|----------|--------------|----------|
| **#1742** | **mcp‑builder: 支持 `mcp>=2` 的 `streamable_http_client` 与自定义 Header** | 兼容最新 MCP（>= 2.0.0）并允许通过 `create_mcp_http_client` 配置 HTTP 头部。 | ① 迁移成本是否影响已有 Skill；② 自定义 Header 在安全审计中的风险；③ 是否需要在文档中统一示例。 | **Open** |
| **#1298** | **skill‑creator: 隔离 Trigger 评估 & Windows 兼容性** | 改进 Trigger 评估的可靠性，解决 Windows 子进程管道竞争、运行时失败导致的误报。 | ① Windows 用户的使用障碍；② 评估结果的可复现性；③ 对现有 CI 流水线的影响。 | **Open** |
| **#1245** | **notion‑spec‑to‑implementation & quantitative‑resume‑auditor** | 将 Notion 规格页面自动拆解为实现任务（含验收标准），并提供简历量化审计。 | ① 自动化需求捕获的实际价值；② 与企业内部 Notion 权限模型的兼容性；③ “量化简历”评估指标的客观性。 | **Open** |
| **#525** | **pyxel – 复古游戏开发 Skill** | 在 Claude Code 中提供完整的 Pyxel 开发、调试、试玩环境，支持像素艺术、动画、音效等。 | ① 对教育/创意社区的吸引力；② 运行时依赖（SDL）在不同平台的兼容性；③ 是否需要沙箱安全限制。 | **Open** |
| **#1703** | **md2video‑audio** | 将 Markdown 文档直接渲染为 MP4 视频并配以自然语音旁白（零成本）。 | ① 视频质量与语音合成的可配置性；② 大文档的渲染性能；③ 与现有 `marp` 插件的冲突。 | **Open** |
| **#1771** | **proofcore‑contract‑auditor** | 静态分析 Solidity/Rust 合约，并将审计证明锚定到 TON 公链（零存储 Merkle）。 | ① 合约安全审计的覆盖率；② 区块链交互的费用与隐私；③ 与其他安全工具的集成路线。 | **Open** |
| **#1734** | **Detect orphaned docx comments** | 自动发现并清理 DOCX 文档中孤立（未关联）的批注。 | ① 文档清理工作流的自动化价值；② 与 `docx` 其他工具的兼容性。 | **Open** |
| **#1980** | **webapp‑testing: 去除 `shell=True`** | 替换 `with_server.py` 中的 `subprocess.Popen(..., shell=True)`，消除命令注入风险（CWE‑78）。 | ① 安全审计的紧迫性；② 对已有测试脚本的迁移成本。 | **Open** |

> **说明**：这些 PR 均在 Issues/Discussions 中出现大量评论（≥ 10 条）或被标记为 **“high‑priority / security / workflow‑impact”**，因此被视为社区关注度最高的 Skill。

---  

## 2️⃣ 社区需求趋势（从 Issues 提炼）

| 需求方向 | 关键诉求 | 代表性 Issue（评论数） |
|----------|----------|------------------------|
| **安全与信任边界** | 防止社区 Skill 冒充官方 `anthropic/` 命名空间，降低恶意权限提升风险。 | #492（46 评论） |
| **组织级技能共享** | 在 Claude .ai 中实现组织内部的 Skill 库/共享链接，省去手动上传/下载。 | #228（17 评论） |
| **Skill 触发率与评估可靠性** | `run_eval.py` 多线程时触发率异常低、`claude -p` 完全不触发；需要更可靠的评估工具。 | #556（13 评论） / #1352（6 评论） |
| **跨平台兼容性** | Windows 环境下的 Socket、子进程、文件路径等兼容问题导致 Crash。 | #1120（5 评论） |
| **文档与排版质量** | 自动纠正排版错误（孤行、孤段、编号错位）以及避免重复安装导致的 Skill 冲突。 | #514（文档排版） / #189（重复 Skill） |
| **上下文/令牌消耗** | 某些 Skill（如 `claude-api`）一次调用即注入数十万令牌，耗尽上下文窗口。 | #1487（5 评论） |
| **可视化安全** | `eval‑viewer` 中的 HTML 转义缺陷导致 XSS。 | #1394（4 评论） |
| **账户管理** | 允许用户更改登录邮箱，防止因邮箱失效导致的工作空间丢失。 | #1143（7 评论） |

> **趋势概括**：**安全‑信任、组织协作、跨平台可靠性、以及工具链的评估与资源消耗** 是社区最迫切想要解决的痛点。

---  

## 3️⃣ 高潜力待合并 Skills（评论活跃、尚未合并）

| PR | 关键功能 | 主要讨论点 | 合并可行性 |
|----|----------|------------|------------|
| **#1742** | MCP 2+ 兼容 + 自定义 Header | 迁移指南、权限检查 | 已通过 CI，待维护者审阅 |
| **#1298** | Trigger 评估隔离 & Windows 修复 | Windows 支持、误报降低 | 已提交测试，预计下轮合并 |
| **#1245** | Notion → Implementation + Resume Auditor | 企业需求、数据隐私 | 文档完善，等待安全审查 |
| **#525** | Pyxel 复古游戏开发 | 依赖沙箱、跨平台渲染 | 社区演示视频已发布，积极响应 |
| **#1703** | Markdown → 视频 + 语音 | 渲染性能、音频质量 | 已通过单元测试，等待文档更新 |
| **#1771** | Proofcore 合约审计 | 区块链费用、审计可信度 | 代码审计通过，待发布 |
| **#1980** | Webapp‑testing `shell=False` | 安全漏洞修复、回归测试 | 已合并到 `dev` 分支，准备 PR 合并 |
| **#1792** | DOCX LibreOffice 超时错误 | 错误捕获、输出校验 | 已经修复，等待 CI 通过 |

> 这些 PR 均 **Open**，且在 Issues/PR 评论中表现出高度关注（> 5 条），技术实现已经基本完成，预计在未来 1‑2 个月内可合并。

---  

## 4️⃣ Skills 生态洞察

**一句话总结**：社区当前最集中诉求是 **提升 Skills 的安全可信度与跨平台稳定性，同时加速组织内部的 Skill 共享与自动化工作流**。  

---  

*报告撰写者：Claude Code Skills 生态技术分析师*  
*数据来源：anthropics/skills 仓库 PR 与 Issue（截至 2026‑12‑15）*  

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
**日期**: 2026-12-15  
**分析师**: AI 开发工具技术分析师

---

## 1. 今日速览
今日 GitHub Copilot CLI 发布了 **v1.0.127** 及其两个预发布版本 (1.0.127-1, 1.0.127-2)，主要修复了上下文使用估算、MCP 工具加载及会话管理问题。社区活跃度高，发布了 24 个新 Issue，主要集中在 **MCP (Model Context Protocol) 工具集成、OAuth 认证流程优化、以及 macOS 环境下的认证问题**，反映了开发者对多模型支持和跨平台稳定性的强烈需求。

---

## 2. 版本发布：v1.0.127 (2026-12-15)
本次更新聚焦于 **MCP 工具上下文管理** 和 **会话稳定性** 的修复：
*   **核心修复**:
    *   修复了 GPT 主机工具搜索加载 MCP 工具后上下文使用估算过高的问题。
    *   修复了在组织 MCP 策略刷新期间，子代理运行时排队提示卡住的问题。
    *   修复了在手动权限模式下，ACP 会话在运行只读 shell 命令前未正确询问的问题。
*   **功能改进**:
    *   **环境重启优化**: 重启 `copilot --host-environment` 时，保持连接客户端添加的项目在相同工作区 ID 下可用。
    *   **时区规则**: 更新了计划运行和配额重置时间的时区规则，适用于时区偏移发生变化的区域。
    *   **模型支持**: 为有权限的账户添加了 **GPT-6.3 Astra** 到模型选择器。
    *   **配置选项**: 新增 `reasoningSummary` 设置，允许选择自动、简洁、详细或不显示推理摘要。
    *   **Headless 模式**: 改进了无头服务器模式下 MCP OAuth 登录的会话复用。
*   **兼容性修复**: .NET 构建在沙箱 shell 命令中支持 SourceLink。

---

## 3. 社区热点 Issues (Top 10)

**#5611 [OPEN] - macOS Entra 登录窗口无法输入 (4 👍)**
*   **重要性**: **高**，影响核心登录体验。
*   **摘要**: 在 macOS 上使用 Microsoft Entra 登录时，登录窗口无法接收键盘输入或粘贴内容。尽管光标显示，但用户无法输入邮箱或选择组织，导致无法完成身份验证。

**#5766 [OPEN] - 新会话首次提示失败：回退到已弃用的 GPT-5.5 (0 👍)**
*   **重要性**: **高**，影响 Copilot Free 用户体验。
*   **摘要**: 新会话的第一个提示总是失败，报错 "Model \"gpt-5.5\" is not available"。系统错误地回退到了已于 2026 年 10 月弃用的 GPT-5.5 模型，而非自动切换到可用的模型。

**#5765 [OPEN] - Copilot CLI 忽略 WebMCP 工具，仅执行点击操作 (0 👍)**
*   **重要性**: **中**，功能逻辑问题。
*   **摘要**: 当通过浏览器 MCP 服务器（如 Chrome DevTools）处理页面时，CLI 应优先调用 WebMCP 工具，仅在无 WebMCP 工具时才回退到点击操作。当前实现直接跳过 WebMCP 工具，效率低下。

**#5763 [OPEN] - 隔离托管 Copilot CLI Worker 的控制平面认证支持 (0 👍)**
*   **重要性**: **中**，企业级部署需求。
*   **摘要**: 开发者询问是否有受支持的方式，让受信任的 Runner 控制平面在保持 PAT 和 GitHub 身份流量隔离的情况下，认证无头 Copilot CLI 会话。

**#5762 [OPEN] - 扩展指令文件后的重复加载问题 (0 👍)**
*   **重要性**: **中**，上下文管理逻辑。
*   **摘要**: 当 `CLAUDE.md` 导入 `AGENTS.md` 时，Copilot CLI 会加载并展开两次该文件，导致上下文冗余。

**#5761 [OPEN] - 远程控制因 Token 刷新失败导致断开 (0 👍)**
*   **重要性**: **高**，会话持久性问题。
*   **摘要**: 远程控制（Web/Mobile）每小时 token 刷新时，若身份检查失败（401），Host 会直接关闭远程连接且不尝试重连，导致长时间会话中断。

**#5473 [OPEN] - Windows 凭据管理器凭据泄漏 (3 👍)**
*   **重要性**: **高**，隐私与安全风险。
*   **摘要**: `copilot-keychain-chunk.*` 凭据条目在 Windows Credential Manager 中持续累积，直到耗尽凭据存储空间，导致机器上所有应用的登录功能失效。

**#5559 [OPEN] - macOS TLS 1.3 回归问题 (2 👍)**
*   **重要性**: **中**，网络连接稳定性。
*   **摘要**: 从 1.0.93-0 预发布版本开始，MacOS 上的 TLS 1.3 连接中断，影响了通过 MCP Server 与 Jenkins 等服务的连接。

**#5767 [OPEN] - DeepSeek Flash 模型 API 400 错误 (0 👍)**
*   **重要性**: **中**，第三方模型兼容性。
*   **摘要**: 使用 DeepSeek Flash v4.1 模型时，API 返回 400 错误，提示必须返回 `content[].thinking` 字段给 API。

**#5478 [OPEN] - Cortex XDR 杀死 Copilot CLI 进程 (1 👍)**
*   **重要性**: **低**，特定环境兼容性。
*   **摘要**: 在配置了 Cortex XDR 的 Windows 环境下，Copilot CLI 执行 git 命令时被检测为父进程欺骗（parent_process_spoofing）而被杀毒软件终止。

---

## 4. 重要 PR 进展
*注：过去 24 小时内无新的 Pull Request 更新。*

---

## 5. 功能需求趋势

基于 24 个新 Issue 的分析，当前社区关注的三大趋势如下：

1.  **MCP (Model Context Protocol) 生态完善**:
    *   **OAuth 流程**: MCP 服务器配置了动态客户端注册和特定的 Header 验证时，OAuth 发现流程失败（Issue #5674, #5676, #4906）。
    *   **工具发现与调用**: MCP 工具加载时的 "Found 0 tools" 误导性问题，以及 `preToolUse` 和 `permissionRequest` 事件中 toolName 格式不一致的问题（Issue #4773, #5655）。
    *   **WebMCP 支持**: 社区希望 CLI 能智能区分 WebMCP 工具和 UI 点击操作，提高浏览器自动化效率（Issue #5765）。

2.  **跨平台认证与身份管理**:
    *   **macOS Entra**: 键盘输入和粘贴功能失效是 macOS 用户的长期痛点（Issue #5611）。
    *   **Token 管理**: 远程控制连接在 Token 刷新后的 401 错误处理机制需要改进（Issue #5761）。
    *   **凭据清理**: Windows 平台上凭证管理的泄漏和清理机制亟待修复（Issue #5473）。

3.  **高级模型配置与会话管理**:
    *   **推理摘要**: 用户希望自定义推理摘要的详细程度（Issue #1.0.127）。
    *   **会话历史**: 希望限制历史记录导航范围到当前会话，避免干扰（Issue #5576）。
    *   **归档功能**: 希望增加聊天归档后的恢复功能（Issue #5482）。

---

## 6. 开发者关注点
*   **性能与稳定性**: `.NET builds with SourceLink` 在沙箱环境中的兼容性修复，以及 `.NET` 构建相关的沙箱 Shell 命令问题。
*   **权限模型**: 在手动权限模式下，如何正确处理只读命令的权限请求（Issue #1.0.127）。
*   **远程控制**: 多进程环境下的共享 Catalog 冲突问题（Issue #5758）。

---

**链接**: [GitHub Copilot CLI Repository](https://github.com/github/copilot-cli)

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报
**日期**: 2026-12-15
**来源**: [anomalyco/opencode](https://github.com/anomalyco/opencode)

---

## 1. 今日速览
社区活跃度极高，今日新增 50 个 Issues 和 50 个 PR，主要集中在 **v2.5.1 版本的稳定性修复** 与 **TUI 交互体验优化**。核心团队（Hona, bitmaybewise, simonklee 等）密集修复了切换 Agent 模型、鼠标事件性能、Android 终端兼容性及桌面端项目列表同步等关键 Bug，显示出对 v2 稳定性的强力推进。

## 2. 版本发布
无最新 Release（过去24小时）。

## 3. 社区热点 Issues（Top 10）

### 🔥 #64073 - 恢复前台子代理执行
*   **作者**: wangzheruoyun | **热度**: 43 评论
*   **重要性**: ⭐⭐⭐⭐⭐
*   **摘要**: 请求恢复 v1 中支持的前台子代理执行功能。这是一个核心架构特性的回退请求，社区反应强烈（26个点赞），说明用户对多层级 Agent 交互有强烈需求。
*   [链接](https://github.com/anomalyco/opencode/issues/64073)

### 🐛 #71313 - EffectFlock 锁定机制导致认证失败
*   **作者**: Quatters | **热度**: 2 评论
*   **重要性**: ⭐⭐⭐⭐
*   **摘要**: macOS 用户在特定操作后遭遇 `LockTimeoutError`，导致 OAuth 刷新失败。这暴露了多线程/锁机制在并发场景下的潜在竞态问题。
*   [链接](https://github.com/anomalyco/opencode/issues/71313)

### 🐛 #71307 - 删除会话后 Tab 栏残留
*   **作者**: AlexFoks2103 | **热度**: 3 评论
*   **重要性**: ⭐⭐⭐⭐
*   **摘要**: 桌面端应用中，删除会话后对应的 Tab 永久残留为 "Unknown Session"，且每次启动都会重复请求 API 导致 404。这是典型的前端状态管理问题。
*   [链接](https://github.com/anomalyco/opencode/issues/71307)

### 🐛 #71113 - Android 配对失败
*   **作者**: Chooyesh | **热度**: 7 评论
*   **重要性**: ⭐⭐⭐⭐
*   **摘要**: Android 端通过 OpenTunnel 中继配对时出现 `SSLHandshakeException`，而 iOS 端正常。这涉及跨平台网络层和证书校验的差异。
*   [链接](https://github.com/anomalyco/opencode/issues/71113)

### 🐛 #69700 - Windows 登录 ChatGPT 403 错误
*   **作者**: eeeeeeertg | **热度**: 7 评论
*   **重要性**: ⭐⭐⭐⭐
*   **摘要**: v2.5.1 在 Windows 上使用 "Sign in with ChatGPT" 时返回 403。这可能是由于新版 Windows 安全策略或 OpenAI API 接口变更导致的认证问题。
*   [链接](https://github.com/anomalyco/opencode/issues/69700)

### 🐛 #71323 - 桌面端终端鼠标处理性能问题
*   **作者**: paperbenni | **热度**: 1 评论
*   **重要性**: ⭐⭐⭐
*   **摘要**: 在桌面端集成 lazygit 等工具时，鼠标悬停高亮导致极低延迟。这是 TUI 渲染引擎与底层输入事件处理的性能瓶颈。
*   [链接](https://github.com/anomalyco/opencode/issues/71323)

### 🐛 #62127 - TUI 切换 Agent 导致历史消息变色
*   **作者**: djasdh | **热度**: 4 评论
*   **重要性**: ⭐⭐⭐
*   **摘要**: v2 中切换 Agent 会错误地重绘用户历史消息颜色，破坏了信息的时间线视觉一致性。
*   [链接](https://github.com/anomalyco/opencode/issues/62127)

### 🐛 #71343 - 项目列表 stale 读取导致 UI 异常
*   **作者**: ap-riksa-pradipta | **热度**: 1 评论
*   **重要性**: ⭐⭐⭐
*   **摘要**: 桌面端 `/api/project` 接口返回过时数据，导致新项目不被识别且旧选中项无法清除。这是服务端与客户端状态同步的问题。
*   [链接](https://github.com/anomalyco/opencode/issues/71343)

### 🐛 #71327 - TUI 中手动输入 @skill-id 无效
*   **作者**: joelmoss | **热度**: 2 评论
*   **重要性**: ⭐⭐⭐
*   **摘要**: 文档说明可以通过 `@skill-id` 加载技能，但实际在 TUI 中输入无法生效，只有通过弹窗选择才有效。这是 UX 与实现的脱节。
*   [链接](https://github.com/anomalyco/opencode/issues/71327)

### 🐛 #71281 - 免费额度 Bug
*   **作者**: Zachman3 | **热度**: 6 评论
*   **重要性**: ⭐⭐⭐
*   **摘要**: 用户报告免费额度限制的计算逻辑存在重复或错误的提示，影响用户体验。
*   [链接](https://github.com/anomalyco/opencode/issues/71281)

---

## 4. 重要 PR 进展（Top 10）

### ✅ #71348 - 修复 TUI 切换 Agent 后消息变色
*   **作者**: djasdh
*   **内容**: 使用 `agent-switched` 事件重新计算并应用用户消息颜色，确保颜色与发送时的 Agent 状态一致。
*   [链接](https://github.com/anomalyco/opencode/pull/71348)

### ✅ #71339 - 修复 TUI 切换 Agent 后模型丢失
*   **作者**: bitmaybewise
*   **内容**: 修复当切换到未在当前会话中使用过的 Agent 时，模型被错误重置为上次在其他会话使用的模型的问题。
*   [链接](https://github.com/anomalyco/opencode/pull/71339)

### ✅ #71341 - 修复桌面端终端鼠标事件性能
*   **作者**: Hona
*   **内容**: 合并并加速鼠标移动事件的处理，解决了在桌面端集成 TUI 工具（如 lazygit）时出现的卡顿问题。
*   [链接](https://github.com/anomalyco/opencode/pull/71341)

### ✅ #71344 - 忽略过时的项目列表回复
*   **作者**: ap-riksa-pradipta
*   **内容**: 为项目列表请求添加 epoch 标记，修复了服务端返回旧数据导致桌面端 UI 错乱的问题。
*   [链接](https://github.com/anomalyco/opencode/pull/71344)

### ✅ #71331 - 修复 TUI 手动输入技能引用
*   **作者**: opencodejr[bot]
*   **内容**: 修复了在 TUI 中输入 `@skill-id` 无法触发技能加载的问题，现在支持直接解析和加载。
*   [链接](https://github.com/anomalyco/opencode/pull/71331)

### ✅ #71333 - 修复 TUI 中 URL 截断丢失 Host
*   **作者**: gsimone
*   **内容**: 优化 URL 链接的显示逻辑，优先截断路径而非域名，保证长链接可读性。
*   [链接](https://github.com/anomalyco/opencode/pull/71333)

### ✅ #71338 - 表面 XAI 视频生成进度
*   **作者**: xjdr-noumena
*   **内容**: 增强了视频生成任务的 UI 反馈，显示队列位置和等待时间，并支持取消正在运行的任务。
*   [链接](https://github.com/anomalyco/opencode/pull/71338)

### ✅ #71326 - 修复桌面端 Review 面板中的文件提及
*   **作者**: gsimone
*   **内容**: 移除了 Review 面板的渲染限制，确保文件提及功能在所有布局下正常工作。
*   [链接](https://github.com/anomalyco/opencode/pull/71326)

### ✅ #71284 - CLI 命令模式与网关模型加载
*   **作者**: simonklee
*   **内容**: 将桌面端的 `!` 命令门禁和网关模型加载逻辑移植到 CLI 版本，提升了命令行工具的功能对等性。
*   [链接](https://github.com/anomalyco/opencode/pull/71284)

### ✅ #71321 - 修复 Live Delivery 中的合成提示丢失
*   **作者**: MathieuNls
*   **内容**: 修复了实时/定时合成提示在会话重启前消失的 Bug，增强了会话状态的持久化逻辑。
*   [链接](https://github.com/anomalyco/opencode/pull/71321)

---

## 5. 功能需求趋势
1.  **多 Agent 交互与模型管理**: 社区对 Agent 切换时的上下文保持（模型、颜色、历史）有极高要求，这是目前 v2 体验的核心痛点。
2.  **跨平台兼容性**: Android (Termux) 和 Windows 的特定 Bug 反馈较多，表明开发重心正在从纯 Linux/macOS 向更广泛的移动和桌面环境扩展。
3.  **IDE/桌面端集成深度**: 社区关注点集中在桌面应用的性能（鼠标事件）、会话管理（Tab 残留）以及与外部工具（如 lazygit）的无缝集成。

## 6. 开发者关注点
*   **状态同步**: 前端与后端 API 之间的状态同步（如项目列表、会话 ID）是高频问题，开发者需要确保 `generation` 或 `epoch` 字段的正确传递。
*   **类型安全与错误处理**: TypeScript 插件和原生插件在处理 API 错误时存在 `UnexpectedStatus` 异常，需要更健壮的错误边界处理。
*   **资源管理**: 无论是桌面端还是移动端，内存泄漏（如文件变更面板停止更新）和锁竞争（EffectFlock）都是影响长期稳定性的关键因素。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报 (2026-12-15)

**数据来源**: github.com/badlogic/pi-mono  
**分析师**: AI 开发工具技术观察员

---

## 1. 今日速览

今日 Pi 仓库活跃度极高，共处理 **46 个 Issues** 和 **26 个 PRs**。最显著的动态是 **Windows 配置文件路径重写**（Phase 2）和 **Markdown 文档功能** 的全面集成。同时，社区对 **Windows + Zellij 环境下的滚动行为** 和 **Agent 任务中断** 的反馈最为强烈，反映出用户在复杂终端环境下的实际使用痛点。

---

## 2. 版本发布

**无最新 Release**（过去24小时无新版本发布）

---

## 3. 社区热点 Issues

### 🔴 高关注度（高评论/活跃讨论）

1. **[OPEN] Mouse wheel scrolls prompt history instead of transcript in fullscreen on Windows + Zellij**
   - **重要性**: 影响在 Zellij 等终端复用器中全屏使用 Pi 的用户体验。
   - **摘要**: 在 Windows + Zellij 环境下，全屏模式鼠标滚轮无法正确滚动对话记录，而是滚动编辑器历史。直接终端工作正常，Linux + tmux 也正常。
   - **链接**: [Issue #9656](https://github.com/earendil-works/pi/issues/9656)

2. **[OPEN] Extension-registered providers: fresh sessions intermittently ignore defaultProvider**
   - **重要性**: 影响使用扩展注册自定义模型的用户，可能导致默认模型配置失效。
   - **摘要**: 通过扩展注册的 provider，在全新会话中偶尔会忽略 `settings.json` 中的 `defaultProvider`，静默切换到其他 provider。
   - **链接**: [Issue #8810](https://github.com/earendil-works/pi/issues/8810)

3. **[OPEN] Too many input images stop the agent task**
   - **重要性**: 限制 Pi Agent 处理复杂多模态任务的能力。
   - **摘要**: 当输入图片数量过多时，Agent 任务会停止。这是针对长周期任务（如 PR 质检）的关键稳定性问题。
   - **链接**: [Issue #10162](https://github.com/earendil-works/pi/issues/10162)

4. **[OPEN] On Windows, bash timeout kill leaves pipeline processes orphaned**
   - **重要性**: Windows 环境下的进程管理安全漏洞。
   - **摘要**: Git Bash 超时命令不会正确杀死管道中的所有进程，导致孤儿进程残留。
   - **链接**: [Issue #9129](https://github.com/earendil-works/pi/issues/9129)

5. **[OPEN] coding-agent: final-settlement hook receives no cancellation signal**
   - **重要性**: 影响扩展开发者的 Hook 机制设计。
   - **摘要**: 在 `agent_end` 中存在 `ctx.signal`，但在 `agent_before_settle` 中未定义，导致 Hook 无法响应 `session.abort()`。
   - **链接**: [Issue #10928](https://github.com/earendil-works/pi/issues/10928)

### 🟡 其他重要反馈

6. **[CLOSED] pi-durable: add a beforeRequest hook to CompactionTask**
   - **进展**: 新增了 `CompactionTask` 的 `beforeRequest` Hook，解决了后台压缩与生成任务重叠时的追踪需求。
   - **链接**: [Issue #13187](https://github.com/earendil-works/pi/issues/13187)

7. **[CLOSED] pi-tui: macOS: concurrent getFilePaths() calls can crash Node in NSPasteboard**
   - **进展**: 修复了 macOS 粘贴功能频繁崩溃的问题，涉及 `NSPasteboard` 的并发调用。
   - **链接**: [Issue #13180](https://github.com/earendil-works/pi/issues/13180)

8. **[CLOSED] Ctrl+V clipboard paste inserts multi-line text literally instead of a paste marker**
   - **进展**: 修复了 Ctrl+V 粘贴多行文本时的显示问题，应显示粘贴标记而非原始文本。
   - **链接**: [Issue #13181](https://github.com/earendil-works/pi/issues/13181)

9. **[CLOSED] pi-ai: OpenAI Responses drops structured API error codes on failed requests**
   - **进展**: OpenAI SDK 维护者反馈并修复了该问题，确保错误码能正确传递。
   - **链接**: [Issue #13178](https://github.com/earendil-works/pi/issues/13178)

10. **[CLOSED] Allow stdio MCP servers to disconnect after a period of inactivity**
    - **进展**: 修复了长时间运行时 MCP 服务器占用过多内存的问题，允许在无活动时断开连接。
    - **链接**: [Issue #13194](https://github.com/earendil-works/pi/issues/13194)

---

## 4. 重要 PR 进展

1. **[CLOSED] feat(p4): agents' files in ~/.config/pi on every machine; Windows config in ~\.config\pi**
   - **内容**: Windows 配置路径重写 Phase 2，统一配置管理。
   - **链接**: [PR #13205](https://github.com/earendil-works/pi/pull/13205)

2. **[CLOSED] feat(p4): documents: comments on the page, and their row in the transcript (ERNDL-1858)**
   - **内容**: Markdown 文档功能的增强，支持页面注释并在对话记录中显示。
   - **链接**: [PR #13201](https://github.com/earendil-works/pi/pull/13201)

3. **[CLOSED] feat(p4): Home screen restyling (ERNDL-1862)**
   - **内容**: P4 界面重设计，更加紧凑和美观。
   - **链接**: [PR #13195](https://github.com/earendil-works/pi/pull/13195)

4. **[CLOSED] feat(p4): documents: the view, its versions and edit mode (ERNDL-1857)**
   - **内容**: 文档查看器和编辑模式实现。
   - **链接**: [PR #13199](https://github.com/earendil-works/pi/pull/13199)

5. **[CLOSED] feat(p4): documents: the agents' tools and a document's mention (ERNDL-1856)**
   - **内容**: Agent 工具对文档的引用能力。
   - **链接**: [PR #13196](https://github.com/earendil-works/pi/pull/13196)

6. **[CLOSED] feat(p4): documents: the document kind, its store and its send (ERNDL-1855)**
   - **内容**: 文档核心数据结构和发送逻辑。
   - **链接**: [PR #13191](https://github.com/earendil-works/pi/pull/13191)

7. **[CLOSED] feat(p4): a restore brings the old vault key back with a recovery key (ERNDL-1812)**
   - **内容**: 增强恢复功能，支持恢复旧密钥。
   - **链接**: [PR #13136](https://github.com/earendil-works/pi/pull/13136)

8. **[CLOSED] feat(p4): a restore carries what the first start set up over to the restored Pi (ERNDL-1703)**
   - **内容**: 恢复功能改进，保留首次启动时的设置。
   - **链接**: [PR #13135](https://github.com/earendil-works/pi/pull/13135)

9. **[CLOSED] feat(p4): html-pages: pages in the transcript (ERNDL-1817)**
   - **内容**: HTML 页面在对话记录中的展示。
   - **链接**: [PR #13155](https://github.com/earendil-works/pi/pull/13155)

10. **[CLOSED] fix(coding-agent): cache extension factories per cwd with a bounded LRU**
    - **内容**: 优化扩展加载器的缓存策略，支持多工作区。
    - **链接**: [PR #13177](https://github.com/earendil-works/pi/pull/13177)

---

## 5. 功能需求趋势

1. **多模态能力增强**: 社区频繁反馈图片输入数量限制问题，显示对 Agent 处理复杂视觉任务的需求增加。
2. **终端环境适配**: Windows + Zellij 和 macOS 粘贴功能的 Bug 反馈集中，表明 Pi 在复杂终端环境下的兼容性是关注重点。
3. **文档集成**: 多个 PR 和 Issue 提及 Markdown 文档功能，显示 Pi 正在向更强的文档编辑与协作工具演进。
4. **扩展系统稳定性**: Provider 注册失效、Hook 信号缺失等问题，反映了扩展开发者在处理复杂状态时的需求。

---

## 6. 开发者关注点

- **Windows 进程管理**: `taskkill` 在处理 Git Bash 管道进程时的孤儿进程问题需优先解决。
- **多模态上下文限制**: Agent 任务在输入图片过多时中断，影响长周期任务执行。
- **配置管理迁移**: Windows 配置路径从 `~/.config/pi/pis` 到 `~/.config/pi/server` 的迁移需平滑过渡。
- **扩展开发体验**: 提供更清晰的 Hook 信号传递和取消机制，降低扩展开发的复杂度。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期**: 2026-12-15  
**数据来源**: GitHub.com/QwenLM/qwen-code

---

## 1. 今日速览

*   **v0.30.2 版本发布**：包含高对比度“Care Mode”预设及目标验证器反馈保留机制优化，同时修复了托管代理审批模式的跨会话一致性。
*   **CI 稳定性挑战**：今日共有 4 个 CI 失败报告（特别是托管代理门禁测试），涉及测试识别、内存管理及自动化工具工作流配置的安全隔离。
*   **功能增强**：Web Shell 引入模型切换重试、上下文压缩检测及会话存档功能，同时支持 MCP 服务器连接状态改进与本地化 UI 支持。

---

## 2. 版本发布

### v0.30.2 (2026-12-15)
*   **新增**: Care Mode 预设，提供高对比度色彩以提升视觉体验。
*   **修复**: 优化目标验证器反馈机制，确保被拒绝的补全内容保留其拒绝原因。
*   **更新**: SDK TypeScript 版本升级至 v0.1.53，捆绑 CLI 版本 0.30.1。

---

## 3. 社区热点 Issues (Top 10)

| ID | 标题 | 重要性/影响 | 状态 |
| :--- | :--- | :--- | :--- |
| [#14724](https://github.com/QwenLM/qwen-code/issues/14724) | **Main CI failed: Managed Agent gate — no test identified** | **最高优先级**。CI 失败导致自动化构建阻塞，影响代码合并流程。 | OPEN |
| [#15173](https://github.com/QwenLM/qwen-code/issues/15173) | **E2E Tests run failed** | 影响端到端测试稳定性，特别是在 Linux 环境下的沙箱测试。 | CLOSED |
| [#20613](https://github.com/QwenLM/qwen-code/issues/20613) | **Main CI failed: recovers through a work-poll outage** | 涉及托管会话恢复机制，影响服务的容错能力。 | CLOSED |
| [#16346](https://github.com/QwenLM/qwen-code/issues/16346) | **Managed Agent gate failed: ClassSizeRatchetTest** | 影响托管代理的性能与代码结构约束，属于 P2 级别关键 Bug。 | CLOSED |
| [#20068](https://github.com/QwenLM/qwen-code/issues/20068) | **Proposal: Hosted Session restore from a checkpoint** | **重要功能提案**。设计从检查点恢复会话的功能，提升会话持久化能力。 | OPEN |
| [#20782](https://github.com/QwenLM/qwen-code/issues/20782) | **Main CI failed: Model nav badge counts** | 影响 Web Shell 的 UI 组件测试，属于功能性 Bug。 | CLOSED |
| [#2128](https://github.com/QwenLM/qwen-code/issues/2128) | **Memory grows unboundedly during long sessions** | **P1 级别严重 Bug**。长时间运行导致内存泄漏，影响用户体验。 | CLOSED |
| [#20766](https://github.com/QwenLM/qwen-code/issues/20766) | **Release Failed for v0.30.2** | 发布流程本身出现问题，阻碍版本发布。 | CLOSED |
| [#18984](https://github.com/QwenLM/qwen-code/issues/18984) | **Windows Deferred standalone update hangs** | Windows 平台更新机制存在死锁风险，影响 Windows 用户安装体验。 | OPEN |
| [#17832](https://github.com/QwenLM/qwen-code/issues/17832) | **MCP server still connecting reported as failed** | 影响 MCP (Model Context Protocol) 服务器集成，导致工具延迟加载。 | OPEN |

---

## 4. 重要 PR 进展 (Top 10)

| PR ID | 标题 | 关键内容 |
| :--- | :--- | :--- |
| [#20796](https://github.com/QwenLM/qwen-code/pull/20796) | **chore(release): v0.30.2** | 自动化发布 PR，同步版本号与 CHANGELOG。 |
| [#20691](https://github.com/QwenLM/qwen-code/pull/20691) | **feat(managed-agent): integrate external workspaces** | 将托管代理的外部工作区授权、托管执行及交付物集成到主分支。 |
| [#20714](https://github.com/QwenLM/qwen-code/pull/20714) | **feat(web-shell): keep model picks local** | Web Shell 模型选择器仅在当前会话内生效，避免全局干扰。 |
| [#20788](https://github.com/QwenLM/qwen-code/pull/20788) | **feat(web-shell): add compression diff inspector** | 新增上下文压缩差异检查器，帮助用户理解 Token 消耗。 |
| [#19964](https://github.com/QwenLM/qwen-code/pull/19964) | **feat(daemon): hooks management API** | 完善工作区钩子管理 API，支持热重载广播及 Web Shell UI 管理。 |
| [#20797](https://github.com/QwenLM/qwen-code/pull/20797) | **refactor(settings): move trust precedence** | 重构信任优先级逻辑至 Settings 包，优化路径信任规则匹配。 |
| [#20787](https://github.com/QwenLM/qwen-code/pull/20787) | **feat(web-shell): add layered context composition** | Web Shell 侧边栏新增上下文分层与搜索功能 (P1)。 |
| [#20662](https://github.com/QwenLM/qwen-code/pull/20662) | **feat(serve,acp): allow per-session opt-out of memory** | 支持会话级别关闭自动内存读写，避免影响其他会话。 |
| [#20774](https://github.com/QwenLM/qwen-code/pull/20774) | **fix(core): send startup context after compaction** | 修复自动压缩后丢失初始化上下文（如工具列表、环境信息）的问题。 |
| [#20396](https://github.com/QwenLM/qwen-code/pull/20396) | **fix(mcp): expand env vars after approval** | 修复 MCP 环境变量在批准后未正确展开的问题。 |

---

## 5. 功能需求趋势

1.  **会话管理与持久化**:
    *   **热点**: 会话恢复、检查点机制、归档功能 (#20641, #20068)。
    *   **需求**: 防止长会话内存泄漏 (#2128)、支持断点续传。
2.  **Web Shell 体验优化**:
    *   **热点**: 模型切换、上下文压缩可视化、审批模式管理 (#20713, #20788, #20763)。
    *   **需求**: 更直观的 Token 使用监控与手动干预工具。
3.  **安全与隔离**:
    *   **热点**: CI/CD 凭证隔离 (#19346, #20563, #20562)、MCP 信任边界 (#20413)。
    *   **需求**: 减少自动化工具对上游模型的直接访问风险。
4.  **IDE 集成与国际化**:
    *   **热点**: VS Code Companion UI 本地化 (#13967)。
    *   **需求**: 支持多语言环境下的工具提示与通知显示。

---

## 6. 开发者关注点

*   **CI/CD 稳定性**: 社区普遍关注自动化测试的稳定性，特别是托管代理门禁和 E2E 测试的失败，这直接影响开发效率。
*   **性能瓶颈**: 长会话下的内存无限增长是一个长期存在的痛点 (#2128)，尽管已关闭，但依然是开发者对“长时间运行”的顾虑。
*   **平台兼容性**: Windows 平台的更新死锁问题 (#18984) 影响特定用户群体的使用体验，需要跨平台测试的加强。
*   **复杂功能设计**: 社区对复杂功能（如会话检查点恢复、MCP 服务器动态连接）的设计提案给予了较多关注，表明社区希望看到更稳健的架构演进。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

**DeepSeek TUI 社区动态日报（2026‑12‑15）**  

---

### 1️⃣ 今日速览
- 今日社区唯一更新为 **Issue #7807**，由自动化安全机器人提交的例行安全扫描报告。  
- 扫描过程中发现 **GitHub Alert API** 不可读，导致本次报告未能确认零安全警报，提示需要补充安全令牌 `GITHUB_CODEWHALE_SECURITY_PAT`。  

---

### 2️⃣ 版本发布
> 本日暂无新 Release。  

---

### 3️⃣ 社区热点 Issues（本日仅 1 条）  

| # | 标题 / 摘要 | 重要性说明 | 当前状态 | 链接 |
|---|------------|------------|----------|------|
| 7807 | **security sweep 2026-12-15**（安全例行扫描） | 自动化安全扫描是保障 DeepSeek TUI 供应链安全的关键环节。本次报告暴露了 **GitHub Alert API** 权限缺失，若不及时补全，将导致后续安全审计失效。 | **Open**（已提交，待处理） | <https://github.com/codewhale-hq/Codewhale/issues/7807> |

> **备注**：由于仅有 1 条 Issue，暂无法列出 10 条热点。后续若有更多 Issue，日报将按热度、影响范围、社区讨论量等维度进行筛选。

---

### 4️⃣ 重要 PR 进展  
> 过去 24 小时内未有 Pull Request 更新。  

---

### 5️⃣ 功能需求趋势  
从唯一的 Issue 可提炼出以下趋势：

| 趋势 | 说明 |
|------|------|
| **安全凭证管理** | 需要在 CI/CD 流水线中安全、统一地提供 `GITHUB_CODEWHALE_SECURITY_PAT` 等敏感令牌，防止安全扫描失效。 |
| **监控与告警可视化** | 自动化安全机器人应在报告中提供更友好的可视化摘要，帮助维护者快速定位缺失的配置。 |

---

### 6️⃣ 开发者关注点  
- **凭证缺失导致安全检查失效**：开发者迫切希望 CI 环境能够自动注入或校验所需的安全令牌，避免因手工遗漏产生风险。  
- **安全报告的可读性**：当前报告以 Markdown 表格呈现，信息密度大且缺少高亮，开发者希望提供更直观的 UI（如颜色标记、错误级别图标）以便快速判断。  

---

> **建议**  
1. 在项目的 GitHub Actions 或其他 CI 平台上配置 **Repository‑level Secrets**，并在工作流中显式校验 `GITHUB_CODEWHALE_SECURITY_PAT` 是否可用。  
2. 为安全机器人输出添加 **颜色化日志** 或 **GitHub Checks**，让审计结果在 Pull Request 页面直接可见。  

---  

*本日报依据公开的 GitHub 数据生成，若社区后续出现新的 Issue/PR，请关注后续更新。*

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*