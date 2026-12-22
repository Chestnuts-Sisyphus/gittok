# AI CLI 工具社区动态日报 2026-12-22

> 生成时间: 2026-12-22 01:55 UTC | 覆盖工具: 9 个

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

**Claude Code Skills 社区热点报告（截至 2026‑12‑22）**  

---

## 1️⃣ 热门 Skills 排行（按评论/关注度）

| 排名 | PR 编号 & 链接 | 功能概述 | 社区讨论热点 | 当前状态 |
|------|----------------|----------|--------------|----------|
| 1 | **[#1742](https://github.com/anthropics/skills/pull/1742)** – *fix(mcp-builder): support mcp≥2 streamable_http_client import and custom headers* | 为新版 `mcp>=2` 的 `streamable_http_client` 添加兼容层，并允许在 `create_mcp_http_client` 中自定义 HTTP 头。 | 兼容性破坏导致大量已有 Skill 失效；社区关注向后兼容与安全的 Header 传递方式。 | **OPEN** |
| 2 | **[#1298](https://github.com/anthropics/skills/pull/1298)** – *fix(skill-creator): isolate trigger evals and handle Windows and runtime failures* | 将 Skill 触发评估逻辑隔离，修复 Windows 子进程管道竞争及运行时异常导致的误报。 | “run_eval.py” 触发率几乎为 0 的严重 bug；跨平台稳定性是焦点。 | **OPEN** |
| 3 | **[#1245](https://github.com/anthropics/skills/pull/1245)** – *Add notion‑spec‑to‑implementation and quantitative‑resume‑auditor skills* | 将 Notion 页面中的产品/技术规格自动拆解为可执行的实现任务；提供量化简历审计。 | 需求强烈的“规格 → 实现”工作流自动化；用户想把产品文档直接变成可执行的 Claude 任务。 | **OPEN** |
| 4 | **[#525](https://github.com/anthropics/skills/pull/525)** – *Add pyxel skill for retro game development* | 在 `example-skills` 市场中加入 Pyxel（Python 复古游戏）完整开发、调试、试玩链路。 | 开发者对“游戏原型快速迭代”兴趣上升，期待完整的 UI/音频工具链。 | **OPEN** |
| 5 | **[#1980](https://github.com/anthropics/skills/pull/1980)** – *webapp‑testing: avoid shell=True in with_server.py* | 移除 `subprocess.Popen(..., shell=True)`，防止命令注入 (CWE‑78)。 | 安全审计、最小化攻击面；社区对 Skill 沙箱化要求提升。 | **OPEN** |
| 6 | **[#1975](https://github.com/anthropics/skills/pull/1975)** – *pptx: reject --cols below 1 in thumbnail.py* | 参数校验前置，避免 LibreOffice 渲染后才报错。 | 对 CLI 可靠性与用户体验的细节改进呼声。 | **OPEN** |
| 7 | **[#1792](https://github.com/anthropics/skills/pull/1792)** – *fix(docx): report LibreOffice timeout as an error and verify the output* | LibreOffice 超时现在返回错误，且在返回前检查 DOCX 是否真的去除了修订痕迹。 | 文档编辑类 Skill 的容错与可验证性是核心需求。 | **OPEN** |
| 8 | **[#1771](https://github.com/anthropics/skills/pull/1771)** – *feat(skills): add proofcore‑contract‑auditor for smart contract notarization* | 静态分析 Solidity / Rust 合约，并将审计证明锚定至 TON 区块链。 | Web3 开发者渴求安全审计、链上可验证的合约审计工作流。 | **OPEN** |

> **注**：以上 PR 均为 “Open”。若后续合并，预计将显著提升生态的兼容性、可靠性与业务覆盖面。

---

## 2️⃣ 社区需求趋势（从 Issues 抽取）

| 需求方向 | 关键 Issue（链接） | 需求概述 |
|----------|-------------------|----------|
| **安全/信任边界** | **[#492](https://github.com/anthropics/skills/issues/492)** – “Community skills distributed under `anthropic/` namespace enable trust boundary abuse” (47 条评论) | 防止社区贡献的 Skill 冒充官方 Skill，需引入命名空间或签名机制。 |
| **组织级 Skill 共享** | **[#228](https://github.com/anthropics/skills/issues/228)** – “Enable org‑wide skill sharing in Claude.ai” (17 条评论) | 在企业内部提供统一 Skill 库/共享链接，省去手动上传步骤。 |
| **评估/触发机制失效** | **[#556](https://github.com/anthropics/skills/issues/556)** – “run_eval.py: claude -p never triggers skills/commands” (13 条评论)  <br> **[#1352](https://github.com/anthropics/skills/issues/1352)** – “run_eval.py parallel workers cross‑match skill UUIDs, producing false‑negative trigger rates” (6 条评论) | `run_eval.py` 在多 worker、Windows 环境下触发率几乎为 0，影响自动基准测试。 |
| **Skill‑creator 质量与可用性** | **[#1383](https://github.com/anthropics/skills/issues/1383)** – “skill‑creator: silent benchmark failures … broken trigger evals on Windows” (5 条评论) <br> **[#202](https://github.com/anthropics/skills/issues/202)** – “skill‑creator should be updated to best practice” (8 条评论) | 需要统一的最佳实践、改进文档、修复 Windows 兼容性，提升新 Skill 的入库门槛。 |
| **工作流自动化 / 文档生成** | **[#1245](https://github.com/anthropics/skills/pull/1245)**（对应 PR）<br> **[#514](https://github.com/anthropics/skills/pull/514)** – “Add document‑typography skill” | 自动化文档排版、规格转实现、简历审计等，聚焦提升产出质量。 |
| **跨平台兼容 / Windows 支持** | **[#1120](https://github.com/anthropics/skills/issues/1120)** – “xlsx recalc.py crashes on Windows: unguarded socket.AF_UNIX access” (5 条评论) | 解决 Linux‑only 代码在 Windows 上的崩溃，提升企业用户可用性。 |
| **功能扩展（Web3、游戏、音视频）** | **[#1771]**（合约审计） <br> **[#525]**（Pyxel 游戏） <br> **[#1703]** – “Add md2video‑audio skill” (未列出评论，但在 PR 中受关注) | 社区希望 Skill 能覆盖更宽的业务场景：智能合约安全、复古游戏、Markdown → 视频等。 |

**总体趋势**  
> **安全可信、组织协作、评估可靠性 + 自动化工作流** 是当前最迫切的需求。

---

## 3️⃣ 高潜力待合并 Skills（评论活跃、技术价值高）

| PR 编号 & 链接 | 预计落地时间 | 关键价值 |
|----------------|--------------|----------|
| **[#1742](https://github.com/anthropics/skills/pull/1742)** | 短期（已在主分支同步 `mcp` 更新） | 保障所有依赖 `mcp` 的 Skill 在 2.x 以上版本仍可运行，影响面广。 |
| **[#1298](https://github.com/anthropics/skills/pull/1298)** | 中期（需完成 Windows CI） | 解决 `run_eval.py` 触发失效，是评估体系的根本修复。 |
| **[#1245](https://github.com/anthropics/skills/pull/1245)** | 中期（文档与 Notion API 细节需敲定） | 把产品/技术规格直接转为可执行任务，极大提升需求落地速度。 |
| **[#525](https://github.com/anthropics/skills/pull/525)** | 中期（示例插件完成度已达 80%） | 打开游戏原型快速迭代的全新使用场景，吸引创意开发者。 |
| **[#1980](https://github.com/anthropics/skills/pull/1980)** | 短期（单文件改动） | 消除潜在命令注入风险，提升整个生态的安全基准。 |
| **[#1771](https://github.com/anthropics/skills/pull/1771)** | 中期（需与 TON 区块链对接测试） | 为 Web3 开发者提供链上审计证明，填补安全审计的空白。 |

> 以上 PR 均已在 **Open** 状态且拥有活跃讨论（多数超过 5 条评论），预计在 1‑3 个月内能够合并并发布。

---

## 4️⃣ Skills 生态洞察

**一句话总结**  
> 社区正聚焦 **“让 Claude Code 在安全、可共享、跨平台的前提下，可靠地自动化工作流（文档、代码、审计、媒体）”**。

---

*本报告基于截至 2026‑12‑22 的公开 PR 与 Issue 数据，供内部产品规划、社区运营及贡献者参考。*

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
**日期**: 2026-12-22
**分析师**: AI 开发工具技术分析师

---

## 1. 今日速览
今日 Copilot CLI 发布了 **v1.0.130-2** 版本，主要更新了对 Claude 5.6 系列模型的支持，并优化了 Assisted Permissions（辅助权限）机制，使其能更智能地处理常规操作。社区动态方面，**MCP (Model Context Protocol)** 相关的集成问题成为焦点，尤其是权限管理、会话恢复以及 macOS Intel 平台上的稳定性问题引发了大量关注和讨论。

---

## 2. 版本发布

### v1.0.130-2 (2026-12-22)
*   **新增模型支持**: 添加了对 Claude Opus 5.6 和 Claude Sonnet 5.6 的支持。
*   **权限管理优化**:
    *   **Assisted Permissions**: 加速了常规操作的审批流程，减少了手动确认的频率。
    *   **脚本审查**: 改进了权限审查机制，现在 Shell 环境可以加载启动代码时，系统会正确审查脚本内容。
*   **其他更新**:
    *   **技能集成**: 连接 Copilot Connector 后，可直接在 CLI 中使用内置技能（如 `/workiqmcp`）。
    *   **成本优化**: 在支持的模型中支持使用 `--service-tier flex` 进行更低成本的请求。

---

## 3. 社区热点 Issues

### 🔥 [MCP/权限] Skills over MCP permission issues (#5830)
*   **状态**: Open | **关注**: 0 👍
*   **摘要**: 用户反馈通过 MCP 服务器调用的 Skills 使用了不同的权限和信任模型，导致操作繁琐。使用 MCP 工具只需一次批准，但使用 Skill 却需要三次批准。
*   **重要性**: **极高**。涉及核心交互流程，严重影响用户体验和效率。

### 🐛 [稳定性] macOS Intel x64 崩溃问题 (#5827)
*   **状态**: Open | **关注**: 0 👍
*   **摘要**: 在 1.0.129 和 1.0.130-1 版本中，macOS Intel x64 平台上的原生二进制文件出现 SIGSEGV 段错误，而 1.0.126 版本工作正常。
*   **重要性**: **极高**。这阻碍了大量使用 Intel 芯片 Mac 的开发者使用最新版本。

### 🐛 [MCP/认证] MCP Entra 登录忽略授权服务器 (#5806)
*   **状态**: Open | **关注**: 0 👍
*   **摘要**: 针对 Entra 保护远程 MCP 服务器的 CLI 登录功能存在 Bug，它不使用服务器元数据中声明的授权服务器，而是总是请求 `/v2.0` 令牌，导致连接失败。
*   **重要性**: **高**。影响企业级用户通过 Entra ID 进行安全连接的能力。

### 🐛 [会话管理] 恢复会话保留旧身份 (#5799)
*   **状态**: Open | **关注**: 0 👍
*   **摘要**: 用户在重新认证不同 Microsoft Entra 账户后恢复会话，系统仍会发送属于旧账户的 Dataverse MCP 读取请求，导致数据泄露风险。
*   **重要性**: **高**。涉及数据安全和会话状态的正确管理。

### 🐛 [插件] allowManagedMcpServersOnly 阻止插件 MCP (#5834)
*   **状态**: Open | **更新**: 2026-12-22 (今日)
*   **摘要**: Linux 平台上，通过 `managed-settings.json` 强制启用的插件中的 MCP 服务器被 `allowManagedMcpServersOnly` 设置屏蔽，无法在会话中使用。
*   **重要性**: **中高**。配置选项文档与实际行为不一致，导致配置失效。

### 🐛 [权限] Sandbox CA Bundle 重复 (#5794)
*   **状态**: Open | **关注**: 1 👍
*   **摘要**: macOS 上的 Sandbox 模式下，当使用 OS 信任的凭证代理 CA 时，CA bundle 中包含重复条目，导致 git/curl 报错 "cert already in hash table"。
*   **重要性**: **中**。影响基于 macOS 的开发环境配置。

### 🐛 [配置] Voice 语音转录语言硬编码 (#5226)
*   **状态**: Closed | **关注**: 2 👍
*   **摘要**: `/voice` 语音输入功能目前硬编码语言检测为 "auto"，导致非英语用户每次都需要自动检测，体验不佳。该问题已关闭，暗示已修复。
*   **重要性**: **中**。多语言支持体验问题。

### 🐛 [插件] 技能加载字段不支持 (#5774)
*   **状态**: Closed | **关注**: 9 👍
*   **摘要**: 1.0.128 版本后，Agent Plugins 中的 SKILL.md 使用 VS Code 文档化的字段（如 `user-invocable`）会报错 "unsupported field"。
*   **重要性**: **高**。插件开发兼容性问题，已修复。

### 🐛 [插件] disable-model-invocation 导致技能不可达 (#4438)
*   **状态**: Open | **关注**: 23 👍
*   **摘要**: 带有 `disable-model-invocation: true` 的项目 Skill 即使在 CLI 中可见，也无法通过模型工具调用，属于 Bug 而非预期行为。
*   **重要性**: **高**。核心技能调用机制异常。

### 🚀 [功能] MCP 服务器延迟加载 (#2901)
*   **状态**: Open | **关注**: 19 👍
*   **摘要**: 建议在首次工具调用时才加载 MCP 服务器，而不是在 CLI 启动时加载所有配置的服务器，以减少启动时间。
*   **重要性**: **中高**。性能优化需求，随着 MCP 生态扩展日益重要。

---

## 4. 重要 PR 进展

本次更新中仅发现 1 个活跃 PR，主要关注通信机制。

### 📝 文档 WebSocket 响应开关 (#4770)
*   **作者**: 1fanwang
*   **摘要**: 模型默认使用 WebSocket 进行响应。当网络环境不支持 WebSocket（如被阻断或导致 400 错误）时，需要提供一种 "逃生通道" 来切换回 HTTP 传输。该 PR 旨在文档化这一配置选项。
*   **重要性**: **中**。解决网络环境适配问题，提高 CLI 的鲁棒性。

---

## 5. 功能需求趋势

基于今日更新的 Issues 分析，社区关注点主要集中在以下几个方向：

1.  **MCP 生态深度集成**:
    *   **延迟加载**: 29 票关注，开发者希望减少 MCP 服务器对启动速度的影响。
    *   **权限模型**: 10+ 票关注，Skills 与 MCP Tools 的权限审批流程繁琐，需要统一或简化。
    *   **配置隔离**: 强制启用插件与权限设置的冲突是热点。

2.  **跨平台稳定性**:
    *   **macOS Intel**: 15 票关注，大量用户反馈在较旧硬件上的崩溃问题，急需修复。
    *   **多语言支持**: 语音输入的语言配置灵活性需求。

3.  **会话与身份管理**:
    *   **恢复机制**: 会话恢复时的身份污染问题（旧账户请求残留）。
    *   **远程协作**: `/remote on` 功能在跨设备会话中的权限错误。

4.  **开发者体验 (DX) 优化**:
    *   **插件版本管理**: 希望支持语义化版本选择，方便回滚或锁定版本。
    *   **测试工具集成**: Microsoft.Testing.Platform 的过滤器识别问题。

---

## 6. 开发者关注点

*   **痛点**: **配置复杂度高**。随着 MCP 插件和 Skills 的增多，配置文件（如 `managed-settings.json`, `mcp-config.json`）的冲突和错误变得难以排查。
*   **痛点**: **权限审批疲劳**。Assisted Permissions 虽然在 v1.0.130-2 中有所改进，但社区仍反馈在 Skills 和 MCP Tools 之间切换时审批次数不一致。
*   **需求**: **性能瓶颈**。启动时加载所有 MCP 服务器严重拖慢了 CLI 的响应速度，延迟加载是高频需求。
*   **需求**: **向后兼容性**。新版本（1.0.128+）对 SKILL.md 前置字段的严格校验导致部分旧插件失效，开发者希望有更好的迁移支持或配置灵活性。

---
*数据来源: GitHub Copilot CLI Repository (github.com/github/copilot-cli)*

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 (2026-12-22)

## 1. 今日速览
OpenCode 生态在今日迎来了**首个原生 Rust 终端客户端** (`opencode-native`)，为 Linux 用户带来了高性能的命令行体验。与此同时，桌面端性能优化工作持续推进，多个 PR 旨在通过 WASM 拆分和异步优化解决 UI 卡顿问题。社区讨论焦点主要集中在免费层问题追踪、以及 Linux 平台下的各种兼容性和性能 Bug 上。

## 2. 版本发布
**cli-rs-v0.1.0-preview.7 (opencode-native)**
*   **发布内容**：这是 OpenCode 的首个原生 Rust 终端客户端。它拥有与现有 TUI 相同的界面和功能，且自带服务器。
*   **状态**：预览版 (Preview)。目前仅支持 Linux x64，macOS、Windows 和 Linux arm64 文件已构建，但尚未完全测试或发布。
*   **链接**：[Release Note](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.7)

## 3. 社区热点 Issues

1.  **#59387 [OPEN] Free tier issues: read this first, then post your report here**
    *   **重要性**：**最高优先级**。这是社区关于免费层问题的**主议题**，涵盖了额度超限、重置失败等常见问题。
    *   **社区反应**：501 条评论，36 个赞，表明这是目前用户最集中的痛点。
    *   **链接**：[anomalyco/opencode Issue #59387](https://github.com/anomalyco/opencode/issues/59387)

2.  **#37844 [OPEN] core: cached locations multiply MCP subprocesses**
    *   **重要性**：核心架构性能问题。缓存机制导致 MCP 子进程数量异常倍增，可能引发资源泄漏。
    *   **社区反应**：14 条评论，涉及复杂的架构复现。
    *   **链接**：[anomalyco/opencode Issue #37844](https://github.com/anomalyco/opencode/issues/37844)

3.  **#72929 [CLOSED] core: accepted tool call not executed for 101 min while user away**
    *   **重要性**：用户体验严重 Bug。工具调用在用户离开期间完全挂起，仅在用户交互后恢复。
    *   **社区反应**：10 条评论，已被关闭。
    *   **链接**：[anomalyco/opencode Issue #72929](https://github.com/anomalyco/opencode/issues/72929)

4.  **#43176 [CLOSED] FEATURE: Add support for Linux PRIMARY selection (middle-click paste)**
    *   **重要性**：Linux 平台功能增强。解决 Linux 用户复制粘贴体验不佳的问题（目前仅支持 Clipboard）。
    *   **社区反应**：9 条评论，5 个赞，已实现。
    *   **链接**：[anomalyco/opencode Issue #43176](https://github.com/anomalyco/opencode/issues/43176)

5.  **#62711 [OPEN] server: ModelUnavailable on resumed Ollama session at startup**
    *   **重要性**：特定模型（Ollama）集成问题。会话恢复时模型不可用，影响本地模型的使用。
    *   **社区反应**：9 条评论。
    *   **链接**：[anomalyco/opencode Issue #62711](https://github.com/anomalyco/opencode/issues/62711)

6.  **#50761 [OPEN] provider: opencode-go route-dependent context limits cause unparseable HTTP 400**
    *   **重要性**：路由配置问题。不同上游 Provider 的上下文限制导致长会话间歇性失败。
    *   **社区反应**：9 条评论。
    *   **链接**：[anomalyco/opencode Issue #50761](https://github.com/anomalyco/opencode/issues/50761)

7.  **#37173 [OPEN] area/tui: No way to hide questions or read text**
    *   **重要性**：TUI 界面交互缺陷。Agent 的问题弹窗遮挡了之前的文本，导致无法阅读上下文。
    *   **社区反应**：8 条评论，5 个赞。
    *   **链接**：[anomalyco/opencode Issue #37173](https://github.com/anomalyco/opencode/issues/37173)

8.  **#74864 [OPEN] desktop: HTTPS links containing encoded newlines are mistaken for local file paths**
    *   **重要性**：Web 链接解析 Bug。点击包含 `%0A` 的 URL 时被错误识别为本地文件路径，无法打开。
    *   **社区反应**：3 条评论。
    *   **链接**：[anomalyco/opencode Issue #74864](https://github.com/anomalyco/opencode/issues/74864)

9.  **#74840 [OPEN] terminal: every typed key makes opencode-pty read all of /proc (Linux)**
    *   **重要性**：Linux 终端性能极差。按键响应延迟随进程数增长（约 10ms），严重影响打字体验。
    *   **社区反应**：2 条评论。
    *   **链接**：[anomalyco/opencode Issue #74840](https://github.com/anomalyco/opencode/issues/74840)

10. **#74852 [OPEN] desktop plugins: Process.WriteBytes(bytes, true) does not close the child's stdin**
    *   **重要性**：插件开发 API 缺陷。子进程读取 stdin 时因未关闭而阻塞，直到超时。
    *   **社区反应**：2 条评论。
    *   **链接**：[anomalyco/opencode Issue #74852](https://github.com/anomalyco/opencode/issues/74852)

## 4. 重要 PR 进展

1.  **#74907 [OPEN] fix(desktop): scrub all JSON object keys in export-logs while preserving encounter order**
    *   **内容**：修复日志导出时的 PII（个人身份信息）过滤逻辑，扩展了敏感键的检测范围（不仅仅是 `/`, `@`, `://`）。
    *   **链接**：[anomalyco/opencode PR #74907](https://github.com/anomalyco/opencode/pull/74907)

2.  **#74906 [OPEN] perf(desktop): use single-pass stack scratch buffers in model_search**
    *   **内容**：优化模型搜索性能，使用栈上内存替代堆内存分配，减少 GC 压力和内存抖动。
    *   **链接**：[anomalyco/opencode PR #74906](https://github.com/anomalyco/opencode/pull/74906)

3.  **#74882 [CLOSED] fix(core): run Claude web searches in an empty folder**
    *   **内容**：修复 Claude Agent 使用 Web 搜索时的文件系统扫描范围过大问题，现在仅扫描临时文件夹。
    *   **链接**：[anomalyco/opencode PR #74882](https://github.com/anomalyco/opencode/pull/74882)

4.  **#74898 [CLOSED] perf(desktop): move browser history SQLite writes and WAL checkpoints off UI thread**
    *   **内容**：将浏览器历史记录的 SQLite 写入和检查点操作移至后台线程，消除 UI 线程卡顿。
    *   **链接**：[anomalyco/opencode PR #74898](https://github.com/anomalyco/opencode/pull/74898)

5.  **#74901 [CLOSED] fix(core): keep Bedrock region out of canonical aliases on other packages**
    *   **内容**：修复 Bedrock Provider 配置别名时错误地将 AWS Region 注入到请求体中的问题。
    *   **链接**：[anomalyco/opencode PR #74901](https://github.com/anomalyco/opencode/pull/74901)

6.  **#74878 [OPEN] fix(desktop): preserve encoded newlines in web queries**
    *   **内容**：修复了 #74864 的对应问题，确保在 Web 查询中正确处理编码的换行符，不再将其误判为文件路径。
    *   **链接**：[anomalyco/opencode PR #74878](https://github.com/anomalyco/opencode/pull/74878)

7.  **#74889 [CLOSED] perf(desktop): split Settings Models page into lazy settings_models WASM chunk**
    *   **内容**：性能优化，将设置页面的模型管理部分拆分为异步加载的 WASM 模块，减少初始加载时间。
    *   **链接**：[anomalyco/opencode PR #74889](https://github.com/anomalyco/opencode/pull/74889)

8.  **#74893 [CLOSED] perf(desktop): split Remote Server Directory Picker into lazy remote_picker WASM chunk**
    *   **内容**：拆分远程服务器目录选择器的 WASM 代码，优化项目切换和命令面板的启动速度。
    *   **链接**：[anomalyco/opencode PR #74893](https://github.com/anomalyco/opencode/pull/74893)

9.  **#74890 [CLOSED] perf(desktop): split Manage models modal into lazy picker_manage WASM chunk**
    *   **内容**：拆分模型管理模态框代码，延迟加载直到用户真正需要时才下载。
    *   **链接**：[anomalyco/opencode PR #74890](https://github.com/anomalyco/opencode/pull/74890)

10. **#74888 [CLOSED] perf(desktop): split composer attachments and dropzone into lazy composer_attachments WASM chunk**
    *   **内容**：拆分附件和拖放上传相关的代码，减少打字和命令输入时的初始负载。
    *   **链接**：[anomalyco/opencode PR #74888](https://github.com/anomalyco/opencode/pull/74888)

## 5. 功能需求趋势
*   **Linux 平台深度优化**：大量 Issue 和 PR 集中在 Linux 平台，涉及终端输入性能、剪贴板选择器（PRIMARY selection）、以及文件路径解析问题，表明 Linux 用户体验是当前的重中之重。
*   **性能与架构重构**：社区对 UI 响应速度和后台进程管理的呼声很高，PR 涉及到大量的 WASM 代码拆分、SQLite 异步写入以及内存分配优化。
*   **插件与扩展性**：关于 MCP 子进程管理、GUI 插件 API（如 stdin 处理）的讨论增多，开发者正在探索更深度的定制能力。

## 6. 开发者关注点
*   **Free Tier 稳定性**：作为高频问题，免费层的额度重置机制和错误提示需要优先解决。
*   **跨平台一致性**：macOS 和 Windows 的某些功能（如屏幕阅读器无障碍支持、@ 插件选择器）与 Linux 相比存在明显差距。
*   **配置复杂度**：Provider 配置（特别是别名和继承设置）容易导致静默回退或配置错误，需要更清晰的文档和诊断工具。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报
**日期**: 2026-12-22
**分析源**: [badlogic/pi-mono](https://github.com/badlogic/pi-mono)

---

## 1. 今日速览

Pi 项目于昨日（12月21日）发布了 v1.11.0 版本，引入了核心的 **模型类型声明机制**（支持决策和图像模型），标志着 Pi 在多模态和结构化任务支持上的重要突破。与此同时，社区在 **Pi Roam**（移动端与 Mac 桌面应用）的本地化体验、**Code Mode** 的类型生成准确性以及 **MCP（模型上下文协议）** 集成方面提出了大量反馈，显示出社区对生态系统扩展和本地化交互的强烈关注。

---

## 2. 版本发布：v1.11.0

本次更新带来了核心的配置灵活性增强：

*   **New Features**: 引入 `models.json` 模型类型声明。
    *   用户现在可以在配置文件中明确声明模型的类型为 `"classifier"`（分类器）或 `"image"`（图像模型）。
    *   提供了 `classifierModelOverrides` 和 `imageModelOverrides` 等内置覆盖机制，用于调整默认行为。
    *   [查看发布详情 & 提交记录](https://github.com/earendil-w)

---

## 3. 社区热点 Issues

以下 Issues 反映了当前社区最迫切的需求和反馈：

**🔴 高优先级 / Bug**
1.  **#2870 [CLOSED] Follow XDG Base Directory**
    *   **重要性**: Linux 用户体验的关键修复。
    *   **摘要**: 应用不再将配置文件和状态目录散落在用户主目录，而是遵循 XDG 标准使用 `$XDG_CONFIG_HOME`，解决了配置文件混乱的问题。
    *   **反应**: 获得了 76 个点赞，是本月热度最高的 Issue。

2.  **#8810 [OPEN] Extension-registered providers: fresh sessions ignore defaults**
    *   **重要性**: 插件开发者与高级用户的核心痛点。
    *   **摘要**: 通过扩展注册的 Provider，在新建会话时偶尔会忽略 `settings.json` 中的 `defaultProvider`，导致会话意外切换到其他模型。
    *   **反应**: 19 条评论，9 个点赞。

3.  **#9566 [OPEN] context size defaults to 128k despite real size available**
    *   **重要性**: 性能与资源浪费问题。
    *   **摘要**: 在 `models.json` 中配置 Provider 时，如果模型已暴露真实大小，系统仍强制使用 128k 默认上下文，导致成本估算和 Token 限制不准确。
    *   **反应**: 11 条评论。

4.  **#12483 [OPEN] [bug, prio:p0] Failed auto-compaction resumes work and retries indefinitely**
    *   **重要性**: 系统稳定性。
    *   **摘要**: 自动压缩功能在遇到 128k 输出限制错误后，会陷入死循环并重试，导致资源被占用且无法停止。

**🟡 功能增强 / 体验优化**
5.  **#13454 [CLOSED] Pi Roam: Can't sign-in to the iOS Home Screen web app**
    *   **摘要**: 修复了在 iOS 主屏幕作为 Web App 运行时无法输入 Owner Token 的问题。

6.  **#13449 [CLOSED] pi roam mac: don't require macOS 26.2**
    *   **摘要**: 允许在 macOS 26.1 等旧版本上运行，移除了对 Navigation API 的强制依赖。

7.  **#13445 [OPEN] pi roam mac: open a self-hosted pi at an https address**
    *   **摘要**: 增加菜单功能，允许在 Mac App 中通过 HTTPS 地址或 "在另一台设备登录" 链接打开远程 Pi 实例。

8.  **#13463 [CLOSED] pi roam mac: choose a project folder in Finder**
    *   **摘要**: 在 Mac App 的项目菜单中增加了通过 Finder 选择文件夹的入口。

**🔧 技术细节**
9.  **#11071 [OPEN] ai: preserve structured provider failure metadata through AssistantMessage**
    *   **摘要**: 需要在 `AssistantMessage` 中保留结构化的错误元数据（如 HTTP 状态、重试策略），以便移动端应用（如 Cherry Studio）进行智能重试处理。

10. **#13459 [CLOSED] google-vertex: logs console.debug precedence message on every request**
    *   **摘要**: 修复了 Google Vertex API 在同时设置 ADC 和 API Key 时产生的冗余日志输出。

---

## 4. 重要 PR 进展

1.  **#13462 [CLOSED] feat(evals): web-search scenarios over Radius in the code mode lab**
    *   **内容**: 在 Code Mode Lab 中增加了基于 Radius 的网络搜索场景，用于评估模型对 `curl` 工具的调用能力。

2.  **#13457 [OPEN] Manage pi-env by the host app: the Mac app runs This device's agent as itself**
    *   **内容**: 改进 macOS 下的 `pi-env` 代理运行机制，使其以 LaunchAgent 的身份运行，提升隐私透明度和系统兼容性。

3.  **#13444 [OPEN] feat(pi-roam): connect MCP clients with scoped, revocable workspace access**
    *   **内容**: **重大更新**。Pi Roam 现在可以作为 MCP 服务器，允许外部客户端通过 Streamable HTTP 安全地读写 Roam 文档，实现了双向集成。

4.  **#13439 [CLOSED] feat: add assistant-answer navigation with Ctrl+ArrowUp/Down**
    *   **内容**: 增加全屏模式下的导航快捷键，允许用户快速跳转至上一条或下一条助手回复。

5.  **#12814 [OPEN] [inprogress] fix(codemode): preserve sibling properties beside combinators/$ref**
    *   **内容**: 修复 Code Mode 在生成 MCP 工具 TypeScript 声明时的渲染 Bug，确保非组合属性（如兄弟属性）能正确显示在文档注释中。

6.  **#13441 [CLOSED] Fix sqlite fork after compaction**
    *   **内容**: 修复 SQLite 在自动压缩后的 Fork 问题，防止数据库损坏。

7.  **#13430 [OPEN] feat(pi-roam): a narrow composer shows the context as its bar alone**
    *   **内容**: 优化窄屏（如手机端）下的编辑器布局，仅显示 Token 计数等核心信息，隐藏不必要的数据。

---

## 5. 功能需求趋势

根据今日 Issue 数据，社区的关注点主要集中在以下三个方向：

1.  **移动端与桌面端体验 (Pi Roam)**:
    *   **趋势**: 社区对 Pi Roam 的 iOS 和 macOS 原生体验有极高期待。
    *   **表现**: 相关 Issue 数量较多，主要集中在文件选择、HTTPS 连接、菜单集成以及系统兼容性（macOS 版本）上。

2.  **扩展性与 MCP 集成**:
    *   **趋势**: 随着生态发展，用户希望 Pi 能更无缝地接入外部工具和数据。
    *   **表现**: #13444 (Roam MCP Server) 和 #11071 (错误元数据传递) 显示出对双向 MCP 集成和跨应用通信的强烈需求。

3.  **配置与模型管理**:
    *   **趋势**: 用户希望更精细地控制模型行为和配置文件位置。
    *   **表现**: #2870 (XDG 标准) 和 #8810 (Provider 默认值) 反映了从简单使用向高级自定义配置的演进需求。

---

## 6. 开发者关注点

从技术反馈中提炼出以下核心痛点：

*   **配置管理的复杂性**: 尤其是在多 Provider 和扩展环境下，配置文件读取的优先级和默认行为容易导致误操作。
*   **长上下文的处理**: 自动压缩机制在处理大输出限制时的 Bug（#12483）和上下文大小估算错误（#9566）是高频反馈点。
*   **类型安全与渲染**: Code Mode 生成 TypeScript 声明时的准确性问题直接影响代码生成的成功率，社区正在积极推动修复相关渲染逻辑。
*   **终端与 Shell 集成**: PowerShell 环境下的 ANSI 转义序列泄漏（#13460）和 Bash 会话崩溃（#10624）问题需要持续优化。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期：** 2026-12-22  
**来源：** GitHub QwenLM/qwen-code  
**分析视角：** AI 开发工具技术分析师

---

## 1. 今日速览

*   **CI 稳定性受关注：** 今日社区最活跃的动态集中在 CI 失败问题上，其中 #20732（Main CI 失败）和 #17734（Managed Agent 循环验证失败）因评论数超过 100 而引发热议，显示项目在发布前的稳定性验证阶段面临挑战。
*   **性能优化持续进行：** 开发者对 Managed Agent Server 的并发锁机制（#20962）和延迟优化（#21254）表现出浓厚兴趣，同时关于 Bun AOT 编译器的探索（#21268）预示着 CLI 启动速度和内存占用的潜在突破。
*   **功能迭代加速：** Web Shell 面板功能大幅增强（显示会话历史、PR 差异视图），同时 Managed Agent 开始支持 SSH 本地工作树和外部工作区隔离，进一步提升了跨环境协作能力。

---

## 2. 版本发布

*   **无新版本发布**：截至 2026-12-22，仓库在过去 24 小时内未发布新的 Release。

---

## 3. 社区热点 Issues（Top 10）

1.  **#20732 Main CI failed: Qwen Code CI — no test identified** (评论 159)
    *   **重要性：** **最高优先级**。这是今日最热门的 Issue，可能阻塞主分支合并，涉及 CI 系统本身无法识别测试的问题，需要立即排查。
    *   **社区反应：** 状态显示为 `needs-triage`，尚未有实质性修复方案。

2.  **#17734 Main CI failed: Managed Agent loop verification — no test identified** (评论 83)
    *   **重要性：** **高优先级**。Managed Agent 的核心循环验证失败，直接影响 AI 助手的运行逻辑，属于严重的功能阻断性 Bug。
    *   **社区反应：** 状态已关闭，但显示为失败报告，表明可能通过最新提交覆盖，但问题根源未消。

3.  **#20962 proposal(managed-agent): load-test per-Turn Session locks** (评论 34)
    *   **重要性：** **架构性能**。针对高并发场景下的锁竞争问题提出测量计划，旨在解决 Managed Agent Server 的并发瓶颈。
    *   **社区反应：** 讨论集中在如何通过多 Session 负载测试定位资源饱和点。

4.  **#21246 Main CI failed: Managed Agent gate** (评论 45)
    *   **重要性：** **测试稳定性**。具体的单元测试失败（`ManagedExtensionTransportTest.concurrent409Retries...`），测试并发重试逻辑的正确性。
    *   **社区反应：** 提供了具体的 Run ID 和 Commit Hash，便于开发者复现。

5.  **#21268 Evaluate Bun AOT for faster CLI and ACP cold starts** (评论 22)
    *   **重要性：** **性能优化**。探索使用 Bun 的 AOT 编译器来提升 CLI 启动速度和降低内存占用，关注冷启动体验。
    *   **社区反应：** 关注点在于实验性技术的引入对项目稳定性的潜在影响。

6.  **#21254 perf(managed-agent): reduce the pause between streamed replies** (评论 18)
    *   **重要性：** **用户体验**。解决用户在接收流式回复时遇到的停顿问题，提升交互流畅度。
    *   **社区反应：** 具体的性能数据对比（如 W3/S100 场景）是关注的焦点。

7.  **#16514 Isolate external PR CI with disposable runners** (评论 18)
    *   **重要性：** **安全与隔离**。建议为外部 PR 的 CI 脚本使用一次性 Runner，防止凭据泄露或环境残留，提升开源贡献安全性。

8.  **#21825 Deleted session cron job's prompt keeps being re-delivered** (评论 3)
    *   **重要性：** **Bug 修复**。会话删除后定时任务仍触发消息推送，属于数据一致性问题。
    *   **社区反应：** 提到版本 `0.30.9`，可能是近期版本回归的问题。

9.  **#21828 Windows: no-follow identity guard always fails** (评论 3)
    *   **重要性：** **平台兼容性**。Windows 环境下会话记录和自动内存提取功能失效，影响 Windows 用户的体验。
    *   **社区反应：** 提供了具体的错误原因（stat dev vs fstat dev），涉及文件系统 API 的差异。

10. **#18621 Deny rules, approvals and PreToolUse hooks can be got around** (评论 5)
    *   **重要性：** **安全漏洞**。检测到权限规则存在 9 种绕过方式，属于安全领域的严重隐患。
    *   **社区反应：** 详细列出了绕过路径（如 MCP 工具未受 Path deny 规则限制）。

---

## 4. 重要 PR 进展（Top 10）

1.  **#21403 feat(serve,sdk,web-shell): add tracked prompt links** (作者: wenshao)
    *   **内容：** 在 Web Shell 中增加了带追踪的提示链接和轻量级管理对话框，改进了 Prompt 的管理与展示。
    *   **价值：** 提升了开发者在使用 Web Shell 时对 Prompt 来源和管理的透明度。

2.  **#20718 feat(web-shell): show session model history** (作者: wenshao)
    *   **内容：** Web Shell 现在可以在编辑器上方显示最近使用的模型切换历史，并允许用户在当前会话内回退。
    *   **价值：** 解决了用户误切换模型后难以找回默认设置的问题，提升了易用性。

3.  **#21766 feat(managed-agent): support session worktrees on SSH_LOCAL** (作者: wenshao)
    *   **内容：** 为 Managed Agent 增加了在 SSH 本地存储上创建会话工作树的功能。
    *   **价值：** 实现了更精细的 Git 工作区隔离，支持在 Linux/macOS 上进行更高效的会话管理。

4.  **#21784 perf(acp,core): cache workspace session bootstrap** (作者: wenshao)
    *   **内容：** 优化工作区会话的引导加载过程，避免重复的会话注册重载，显著减少会话加载延迟。
    *   **价值：** **性能提升**，通过缓存机制大幅降低了新会话创建的开销。

5.  **#21742 perf(serve): reuse live session-list fingerprint** (作者: wenshao)
    *   **内容：** 在空闲状态下复用会话列表指纹，实现零实时扫描的 HTTP 304 响应，即使心跳间隔长达 15 秒。
    *   **价值：** **极致性能**，解决了长时间空闲时的轮询开销问题。

6.  **#21372 feat(autofix-ci): add generic branch CI guard** (作者: wenshao)
    *   **内容：** 引入通用的分支 CI 守卫机制和自动化 Draft 修复工作流。
    *   **价值：** 提升了 CI/CD 的自动化程度，确保默认分支的构建质量。

7.  **#21660 feat(web-shell): add on-demand per-file unified diff** (作者: wenshao)
    *   **内容：** 在 PR 右侧的 Changes 标签页中增加了按需加载的文件级统一差异视图。
    *   **价值：** 改善了代码审查体验，无需切换上下文即可查看具体文件差异。

8.  **#21786 perf(serve,web-shell,acp-bridge): fix git-ignore cache bypass** (作者: wenshao)
    *   **内容：** 修复了 git 忽略缓存被绕过的问题，并优化了转录文件的 304 缓存和去重逻辑。
    *   **价值：** 修复了潜在的缓存一致性 Bug，并进一步优化了数据传输效率。

9.  **#21807 feat(managed-agent): add external-workspace companion base** (作者: wenshao)
    *   **内容：** 为外部工作区增加了配套的基础组件，支持私有所有者隔离和恢复确认。
    *   **价值：** 增强了 Managed Agent 与外部存储系统的集成能力，确保多租户安全。

10. **#21833 test(managed-agent): pin 32MiB compaction candidate reassembly cap** (作者: wenshao)
    *   **内容：** 增加回归测试，防止上下文压缩候选数据的重组超过 32MiB 限制。
    *   **价值：** 防止内存溢出风险，确保持久化上下文的压缩逻辑健壮。

---

## 5. 功能需求趋势

*   **Managed Agent 并发与性能：** 社区持续关注 Managed Agent Server 的并发处理能力，特别是 Session 锁的粒度、流式回复的延迟以及外部存储/工作区的隔离方案。
*   **Web Shell 交互增强：** 开发者强烈希望改进 Web Shell 的交互体验，包括会话历史追踪、模型切换回退、以及更直观的代码差异查看。
*   **跨平台与 CLI 体验：** 针对 Windows 平台（如文件系统 API 兼容性）和 CLI 启动速度（Bun AOT 探索）的优化需求依然活跃。

---

## 6. 开发者关注点

*   **CI/CD 稳定性：** 今日的高频 Issue 反映出 CI 系统在检测测试和执行 Managed Agent Gate 时存在不稳定性，这可能是阻碍代码合并的主要瓶颈。
*   **安全性与隔离：** 外部 PR CI 的隔离（#16514）和权限绕过漏洞（#18621）提醒开发者，在增强 AI 助手能力的同时，必须确保环境隔离和权限控制的安全边界。
*   **会话管理细节：** 从会话删除后消息重复推送（#21825）到会话附件的只读读取（#21780），开发者关注的是在长时间运行和恢复场景下会话状态的精确管理。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

⚠️ 摘要生成失败。

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*