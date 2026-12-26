# AI CLI 工具社区动态日报 2026-12-27

> 生成时间: 2026-12-26 23:14 UTC | 覆盖工具: 9 个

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

# Claude Code Skills 社区热点报告 (2026-12-27)

## 1. 热门 Skills 排行
基于 PR 评论数与社区关注度，以下是当前最活跃的 Skills：

| 排名 | Skill 名称 | 功能概述 | 状态 | 热点讨论 |
|------|-----------|----------|------|----------|
| **1** | **mcp-builder** | MCP (Model Context Protocol) 构建器，支持流式 HTTP 客户端与自定义头部配置 | Open | 修复了 v2.0+ API 兼容性问题 (#1742)，涉及 `streamable_http_client` 重命名及 API 调整 |
| **2** | **skill-creator** | AI 技能创建工具，支持直接执行与路径更新 | Open | 针对并行工作线程的 UUID 匹配 bug (#1352) 及 Windows 运行时兼容性修复 (#1298) |
| **3** | **xlsx** | Excel 文档处理技能，包括公式重算与外部链接风险检测 | Open | 修复工作表级定义名称与别名检测 (#2019)，解决 Windows `AF_UNIX` socket 兼容性 (#1120) |
| **4** | **webapp-testing** | Web 应用测试工具，支持服务端启动与测试 | Open | 修复命令注入风险 (CWE-78)，移除 `shell=True` 以提升安全性 (#1980) |
| **5** | **pdf** | PDF 表单填充与解析技能 | Open | 修复复选框缺失键值处理 (#2119)，修复可填写字段 `/Kids` 子节点丢失问题 (#2212) |
| **6** | **md2video-audio** | Markdown 转 MP4 视频生成工具，支持 AI 语音旁白 | Open | 零成本技能，直接编译 Markdown 为专业级视频，覆盖演示文稿生成场景 |
| **7** | **Pyxel** | 复古游戏开发技能，支持 2D 游戏与像素艺术 | Open | 新增技能，覆盖像素艺术、精灵动画、音效与输入时序调试 |
| **8** | **proofcore-contract-auditor** | 智能合约审计技能，基于零存储 Merkle 协议锚定审计证明 | Open | 面向 Web3 开发者，提供 Solidity/Rust 静态分析与区块链锚定 |

> **注**：部分 PR 显示 "评论: undefined"，实际热度可通过 Issue 反馈与 PR 链接推断。

---

## 2. 社区需求趋势
从 Issues 提炼出的核心需求方向：

1. **安全与信任边界** (Issue #492) - 社区技能以 `anthropic/` 命名空间分发可能造成信任混淆，需引入官方技能验证机制。
2. **组织级技能共享** (Issue #228) - 希望支持企业内直接分享技能，减少手动文件传输与配置步骤。
3. **跨平台兼容性** (Issue #1383, #1120) - skill-creator 在 Windows 环境下的触发率评估 bug，以及 xlsx 在 Windows 下的 `AF_UNIX` socket 访问问题。
4. **技能审计与质量门控** (Issue #1385) - 提议引入 "推理质量门控流水线" (预任务校准→对抗性审查→交付验证) 以提升 Agent 输出质量。
5. **技能重复与冲突** (Issue #189) - document-skills 与 example-skills 插件内容重复，影响上下文窗口效率。

---

## 3. 高潜力待合并 Skills
以下 PR 评论活跃且技术细节完善，可能近期合并：

- **mcp-builder** (#1742, #2211) - 修复了 v2.0+ API 重命名、评估运行报告不完整等关键问题，涉及核心构建工具链。
- **xlsx** (#2019, #2119, #1120) - 多处修复覆盖公式重算、复选框处理、Windows 兼容性，属于高频使用场景。
- **skill-creator** (#1298, #1681) - 解决 Windows 运行时失败与直接执行路径问题，直接影响技能开发体验。
- **webapp-testing** (#1980) - 修复命令注入风险，提升安全性，属于生产环境关键修复。
- **pdf** (#2119, #2212) - 表单字段解析与填充修复，覆盖常见文档处理痛点。

---

## 4. Skills 生态洞察
当前社区在 Skills 层面最集中的诉求是：**提升工具链的稳定性、安全性与跨平台兼容性**，同时关注**企业级共享机制**与**技能审计流程**。新增技能则集中在**垂直领域工具**（如 Web3 审计、游戏开发、视频生成）以扩展 Claude Code 的应用边界。

---
**数据来源**：anthropics/skills (GitHub)  
**报告生成时间**：2026-12-27

---

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

**OpenAI Codex 社区动态日报（2026‑12‑27）**  
*技术开发者速报，聚焦发布、热点议题、PR 进展与趋势洞察。*

---

### 1. 今日速览  
- **发布**：Rust 0.181.0‑alpha.23 版正式上线，继续推行“alpha”路线图。  
- **热点**：Plus 订阅者对 ChatGPT 高速访问的请求激增，导致多起 rate‑limit 报告与模型兼容性问题。  
- **社区**：IDE 与桌面客户端稳定性仍是主导议题，尤其在 macOS 与 Windows 上的“typing lag”和“push‑notification”缺失。

---

### 2. 版本发布  
| 版本 | 关键更新 |
|------|----------|
| **rust‑v0.181.0‑alpha.23** | ① 引入新 `async‑runtime` 适配；<br>② 改进安全补丁（CVE‑2026‑…）<br>③ 对 `codex-cli` 0.179.x 的向后兼容性修复 |

> 详细 Release Notes: <https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.23>

---

### 3. 社区热点 Issues（前 10 名）  
| # | 标题 | 重要性 | 社区反应 |
|---|------|--------|----------|
| **#58530** | [Open] December 2026 usage limits: preserve access to ChatGPT High and Codex/Work on Plus | 高 | 超 270 条评论； 270+ 赞；讨论聚焦 Plus 订阅者权益与速率限制调整。 |
| **#68860** | [Open] Bug, subagent, dots – GPT‑6.3‑Astra 列表错误 | 高 | 68 条评论；开发者报告模型不可用导致流程中断。 |
| **#59301** | [Open] macOS typing lag in dot conversations | 中 | 29 条评论；用户体验影响显著，已成为优先修复项。 |
| **#17574** | [Open] Subagents leak stdio MCP helper trees | 中 | 17 条评论；内存泄漏与性能瓶颈，已在内部跟进。 |
| **#52641** | [Open] Ubuntu pairing instructions missing “Control other devices” | 中 | 16 条评论；跨平台 UI 兼容性问题。 |
| **#67707** | [Open] Regression – Preserve legacy Goal mode for models without Persistent | 中 | 15 条评论；影响 TUI 与 CLI 交互体验。 |
| **#45121** | [Open] Windows computer‑use helper freezes Voidtools Everything | 中 | 15 条评论；与 UI Automation 结果列表有关。 |
| **#69759** | [Open] Windows 26.1215 rapid quota depletion after update | 中 | 10 条评论；Plus 订阅者对额度消耗率的担忧。 |
| **#70851** | [Open] macOS 5‑hour quota spikes in 16‑min turn | 低 | 3 条评论；针对缓存复用率的疑问。 |
| **#70889** | [Open] Codex IDE auto‑review denial and feedback upload | 低 | 2 条评论；IDE 与自动评审流程的稳定性问题。 |

> 详情链接：  
> - #58530: <https://github.com/openai/codex/issues/58530>  
> - #68860: <https://github.com/openai/codex/issues/68860>  
> - #59301: <https://github.com/openai/codex/issues/59301>  
> - #17574: <https://github.com/openai/codex/issues/17574>  
> - #52641: <https://github.com/openai/codex/issues/52641>  
> - #67707: <https://github.com/openai/codex/issues/67707>  
> - #45121: <https://github.com/openai/codex/issues/45121>  
> - #69759: <https://github.com/openai/codex/issues/69759>  
> - #70851: <https://github.com/openai/codex/issues/70851>  
> - #70889: <https://github.com/openai/codex/issues/70889>  

---

### 4. 重要 PR 进展  
> 仅有 3 条 PR 在最近 24 h 内更新，已完成或在审议中。  
| # | 标题 | 主要内容 | 进展 |
|---|------|----------|------|
| **#31045** | Defer MCP auth discovery until startup failure | 推迟可选 HTTP MCP 服务器的 OAuth 发现，提升本地会话启动速度。 | **OPEN**，待社区测试。 |
| **#70850** | Use `ExtensionMetrics` for web search payload size histogram | 记录 WebSearchTool 的返回大小，替换直接依赖 `codex‑otel`。 | **CLOSED**，已合并。 |
| **#70849** | Fix a race in the Sixel preview tests | 同步测试顺序，确保 `thread_title` 与 `image` 正确匹配。 | **CLOSED**，已合并。 |

> 详情链接：  
> - #31045: <https://github.com/openai/codex/pull/31045>  
> - #70850: <https://github.com/openai/codex/pull/70850>  
> - #70849: <https://github.com/openai/codex/pull/70849>  

> **提示**：如果你在本地开发或部署 Codex，建议关注这些 PR 以获得最新的性能提升与功能改进。

---

### 5. 功能需求趋势  
1. **IDE / 编辑器集成**  
   - 需求集中在 VS Code、IntelliJ 等插件的聊天历史管理（#50300）、自动审查（#70889）与播放速率控制（#70970）。  
2. **稳定性与性能**  
   - macOS “typing lag”（#59301）、Windows “quota depletion”（#69759）、Linux “Control‑other‑devices” UI（#52641）等，凸显跨平台兼容性是首要任务。  
3. **模型与子代理支持**  
   - 新模型（GPT‑6.3‑Astra、GPT‑6.2‑Sol XHigh）兼容性、子代理权限管理（#68860、#70943）。  
4. **Rate‑Limit 与订阅体验**  
   - Plus 订阅者对速率与额度的持续关注（#58530、#70851）。  
5. **安全与隐私**  
   - 秘密泄露、自动审查日志（#34233、#63369）成为社区讨论焦点。  

---

### 6. 开发者关注点  
| 痛点 | 说明 | 关联 Issue |
|------|------|------------|
| **性能瓶颈** | macOS typing lag、Windows quota spike | #59301, #69759 |
| **模型兼容性** | 新模型不可用、子代理错误 | #68860, #70851 |
| **跨平台 UI** | 设备授权缺失、Remote 控制失效 | #52641, #56857, #67806 |
| **安全泄漏** | secrets 泄露、自动审查被拒 | #34233, #70889 |
| **订阅体验** | Plus 额度被快速消耗、访问受限 | #58530, #70851 |
| **IDE 体验** | 会话切换、播放速度、自动审查 | #40189, #50300, #70970 |

> 开发者可根据上述痛点优先评估自己项目中的风险点，或在 PR/Issue 中提报相应修复/优化请求。

---

**结语**  
Codex 生态持续活跃，核心团队正在积极回应社区反馈，尤其是针对高频订阅问题和跨平台兼容性。建议关注上述 Issue 与 PR，及时同步新功能与修复进度，以保证项目稳定性与开发效率。祝编码愉快！

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：** 2026-12-27
**分析师：** AI 开发工具技术分析师

---

### 1. 今日速览
过去24小时内，GitHub Copilot CLI 社区活跃度较高，主要集中在 **Windows 平台稳定性** 和 **会话管理** 的 Bug 修复上。社区反馈了在 Windows PowerShell ConstrainedLanguage 模式下的兼容性问题、会话恢复时的 ID 匹配错误以及远程 WSL 会话的状态卡顿问题。同时，社区对成本追踪功能 (`copilot --acp`) 的需求依然强烈，且新增了关于 MCP (Model Context Protocol) 集成启动失败的反馈。

### 2. 版本发布
*   **v1.0.130-12**
    *   **摘要：** 本次发布包含若干修复和变更（具体细节需查看官方 Release Notes）。

### 3. 社区热点 Issues（精选 10）

#### 🔴 稳定性/平台相关 (高优先级)
1.  **#5782 [OPEN] Intel Mac binary fails to start (Thread-local > 4GB)**
    *   **重要性：** **极高**。影响 2019 年及更早款 Intel MacBook 用户，升级到 1.0.128 后无法启动，涉及底层链接器问题。
    *   **社区反应：** 1 个点赞，4 条评论，创建于 12 月 16 日。

2.  **#5856 [OPEN] Startup hangs when trustedFolders contains unreachable path (Windows)**
    *   **重要性：** **高**。Windows 用户配置 NAS 等网络路径时，如果网络断开，Copilot CLI 启动会完全卡死，影响日常开发。
    *   **社区反应：** 2 条评论，更新于 12 月 26 日。

3.  **#5679 [CLOSED] PowerShell ConstrainedLanguage mode (WDAC) compatibility**
    *   **重要性：** **高**。企业级 Windows 环境常见问题，AppLocker/WDAC 强制模式下导致 CLI 命令执行失败。
    *   **社区反应：** 已关闭，1 个点赞。

4.  **#5854 [OPEN] WSL remote session stuck on "Thinking" after turn ends**
    *   **重要性：** **中**。Windows App 中运行 WSL 会话时，UI 状态未正确更新，导致用户困惑。
    *   **社区反应：** 0 点赞，更新于 12 月 25 日。

5.  **#5853 [OPEN] AHP session becomes non-resumable (Access Denied error 5)**
    *   **重要性：** **中**。Windows 环境下会话输出持久化失败，导致会话中断，需要重启。
    *   **社区反应：** 0 点赞，更新于 12 月 25 日。

#### 🟡 功能增强与体验
6.  **#4363 [OPEN] Support session cost and AI-credit usage in copilot --acp**
    *   **重要性：** **高**。开发者急需在会话中查看 token 成本，目前仅有上下文窗口数据。
    *   **社区反应：** 4 个点赞，2 条评论，关注度高。

7.  **#5859 [OPEN] `/diff`: Open current file in external editor**
    *   **重要性：** **中**。提升代码审查体验，允许用户在外部编辑器中微调后快速回到 Diff 模式。
    *   **社区反应：** 0 点赞，功能需求类。

8.  **#5855 [OPEN] Disable or remap Ctrl+L (clear screen) shortcut**
    *   **重要性：** **中**。误触 Ctrl+L 导致屏幕清空且内容丢失，影响交互体验。
    *   **社区反应：** 0 点赞，体验优化类。

#### 🟢 其他
9.  **#5862 [OPEN] Agent stuck in place during Automate flow**
    *   **重要性：** **中**。自动化流程构建时 Agent 行为异常，影响 CI/CD 流水线。
    *   **社区反应：** 0 点赞，多语言反馈。

10. **#5861 [OPEN] The Issues Tab not showing assigned issues**
    *   **重要性：** **低**。UI 显示 Bug，影响任务管理。
    *   **社区反应：** 0 点赞。

### 4. 重要 PR 进展
> **当前无新的 Pull Requests 更新。**

### 5. 功能需求趋势
基于最新 Issues 分析，社区需求主要集中在以下三个方向：
1.  **成本透明化**：#4363 是近期热度最高的 Feature Request，说明开发者对 AI Token 的使用成本和计费模式非常敏感。
2.  **企业级/受限环境支持**：#5679 (ConstrainedLanguage) 和 #5856 (Network path issues) 显示，Copilot CLI 正在渗透到更复杂的企业 IT 基础设施中，兼容性挑战随之而来。
3.  **交互体验优化**：#5859 (External Editor) 和 #5855 (Keybinding) 表明用户希望更精细地控制 CLI 的交互流，减少误操作。

### 6. 开发者关注点
*   **Windows 生态适配**：大量反馈集中在 Windows 平台，包括 WSL 集成、PowerShell 安全模式以及文件路径访问权限问题。
*   **会话状态一致性**：#5735 (ID mismatch) 和 #5854 (Thinking stuck) 揭示了 WebSocket 重连和会话状态机在复杂网络环境下的脆弱性。
*   **跨架构兼容性**：#5782 暴露了 Intel Mac 旧硬件在新型二进制文件上的兼容性缺口。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报

**日期：** 2026-12-27
**来源：** github.com/anomalyco/opencode

---

## 1. 今日速览

OpenCode 社区在 2026 年 12 月 27 日迎来了一个重要的里程碑，发布了基于 Rust 的新终端客户端 `cli-rs-v0.1.0-preview.10`。与此同时，社区活跃度持续高涨，核心功能 `v2` 的迭代仍在稳步推进，围绕 Free Tier 限制的讨论热度居高不下，反映出大量用户正在尝试免费层级的模型服务。

---

## 2. 版本发布

**cli-rs-v0.1.0-preview.10 (opencode-native)**
*   **摘要：** 发布了全新的 Rust 终端客户端 `opencode-native`。该客户端旨在提供与现有 TUI 相同的体验，并内置了服务端，已在 Linux x64、Linux 和 Windows 的 CI 中通过了完整测试套件。
*   **备注：** 这是一个预览版本，官方特别提到目前尚未完成 macOS 和 Windows 的测试。
*   **链接：** [Release cli-rs-v0.1.0-preview.10](https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.10)

---

## 3. 社区热点 Issues

以下是基于评论数和关注度的精选 Issue：

1.  **Free tier issues (Free 层级问题)**
    *   **热度：** 531 评论
    *   **重要性：** 这是 OpenCode Free Tier 的**主入口 Issue**。大量用户反馈 Free 限制达到、重置不生效等问题。社区正在集中在这里寻求解决方案和官方回应。
    *   **链接：** [Issue #59387](https://github.com/anomalyco/opencode/issues/59387)

2.  **Session fails with "Upstream response was not valid JSON"**
    *   **热度：** 16 评论
    *   **重要性：** 涉及 v2 版本核心功能（模型请求）的严重 Bug。在处理模型请求时，上游返回无效 JSON 会导致会话失败，且日志缺失关键信息，难以排查。
    *   **链接：** [Issue #76221](https://github.com/anomalyco/opencode/issues/76221)

3.  **v2: `opencode models --refresh` no longer recognized**
    *   **热度：** 10 评论
    *   **重要性：** CLI 命令变更导致的兼容性问题。v2 版本移除了 `--refresh` 标志，但文档仍在引用，导致用户执行命令时报错。
    *   **链接：** [Issue #53682](https://github.com/anomalyco/opencode/issues/53682)

4.  **v2: `-m` flag removed from root command**
    *   **热度：** 9 评论
    *   **重要性：** v1 到 v2 的 CLI 破坏性变更。用户无法在启动时直接指定模型（如 `opencode -m provider/model`），影响了命令行的便捷性。
    *   **链接：** [Issue #56218](https://github.com/anomalyco/opencode/issues/56218)

5.  **Inter session communication (会话间通信)**
    *   **热度：** 9 评论
    *   **重要性：** 功能需求。用户希望能在一个会话中与另一个会话的 Agent 进行交互，这被视为提升多任务协作效率的重要功能。
    *   **链接：** [Issue #52297](https://github.com/anomalyco/opencode/issues/52297)

6.  **Windows & Ubuntu: impossible to paste API key**
    *   **热度：** 15 评论
    *   **重要性：** 严重的交互体验 Bug。在 `/connect` 后粘贴 API Key 失败，缺乏提示信息，严重影响新用户的使用。
    *   **链接：** [Issue #9922](https://github.com/anomalyco/opencode/issues/9922)

7.  **v2: new session gets wrong default model**
    *   **热度：** 13 评论
    *   **重要性：** 配置不一致 Bug。新会话有时会错误地使用内置的 `big-pickle` 模型，而不是用户配置的模型。
    *   **链接：** [Issue #66110](https://github.com/anomalyco/opencode/issues/66110)

8.  **Media part without inline data permanently fails session**
    *   **热度：** 5 评论
    *   **重要性：** 数据解析 Bug。单条格式错误的媒体内容会导致会话永久崩溃，且仅通过重试无法恢复。
    *   **链接：** [Issue #66522](https://github.com/anomalyco/opencode/issues/66522)

9.  **Desktop: reconnecting hides host Rune tools**
    *   **热度：** 3 评论
    *   **重要性：** 远程连接功能 Bug。重连远程客户端后，无法使用主机上的特定工具，导致协作中断。
    *   **链接：** [Issue #75863](https://github.com/anomalyco/opencode/issues/75863)

10. **Token usage: no stable machine-readable export**
    *   **热度：** 3 评论
    *   **重要性：** 开发者体验（DX）。外部工具和 CI 无法稳定获取 Token 使用数据，迫使开发者逆向工程数据库。
    *   **链接：** [Issue #60278](https://github.com/anomalyco/opencode/issues/60278)

---

## 4. 重要 PR 进展

1.  **fix(codemode): keep properties beside required-only anyOf/oneOf** (#76487)
    *   **内容：** 修复了 Code Mode 中工具签名显示为 `unknown` 的问题。当输入 Schema 包含 `properties` 且结合 `anyOf`/`oneOf` 时，工具参数列表无法正确展示。
    *   **链接：** [PR #76487](https://github.com/anomalyco/opencode/pull/76487)

2.  **fix(cli): round stats numbers up to the next unit** (#76484)
    *   **内容：** 修复统计数据显示问题。修复了在数值接近下一个单位时（如 1000m 显示为 1000k）的显示错误。
    *   **链接：** [PR #76484](https://github.com/anomalyco/opencode/pull/76484)

3.  **fix(core): keep the offset of GMT automation times** (#76482)
    *   **内容：** 修复自动化任务时间偏移 Bug。修复了以 GMT 结尾的一次性自动化任务在读取时被误判为当地时间，导致运行时间偏离的问题。
    *   **链接：** [PR #76482](https://github.com/anomalyco/opencode/pull/76482)

4.  **fix(ai): revert ending Anthropic replies at message_stop** (#76489)
    *   **内容：** AI 模型回复截断修复。回退了导致 Anthropic 模型回复在 `message_stop` 时被截断的代码更改。
    *   **链接：** [PR #76489](https://github.com/anomalyco/opencode/pull/76489)

5.  **fix(codemode): keep properties beside required-only unions** (#76480)
    *   **内容：** 与 #76487 类似，进一步修复 Code Mode 中工具参数 Schema 的解析逻辑。
    *   **链接：** [PR #76480](https://github.com/anomalyco/opencode/pull/76480)

6.  **fix: mask credential values in credential list responses** (#71583)
    *   **内容：** 安全修复。修复了在凭证列表响应中明文返回 API Key 等敏感信息的漏洞。
    *   **链接：** [PR #71583](https://github.com/anomalyco/opencode/pull/71583)

7.  **feat(site): remove the Google AI Ultra banner** (#76478)
    *   **内容：** 网站更新。移除了官网首页的 Google AI Ultra 促销横幅。
    *   **链接：** [PR #76478](https://github.com/anomalyco/opencode/pull/76478)

8.  **fix(core): match globs that start with ./** (#76145)
    *   **内容：** 文件匹配修复。修复了 `grep` 的 include 过滤器无法匹配以 `./` 开头的路径的问题。
    *   **链接：** [PR #76145](https://github.com/anomalyco/opencode/pull/76145)

9.  **fix(core): restore a file that became a directory** (#76193)
    *   **内容：** 文件系统修复。修复了在 Linux 上操作文件时，若步骤中途将文件替换为目录导致文件恢复失败的 Bug。
    *   **链接：** [PR #76193](https://github.com/anomalyco/opencode/pull/76193)

10. **fix(tui): scroll overflowing session tabs in place** (#66660)
    *   **内容：** TUI 交互优化。修复了会话标签栏水平溢出时的滚动体验问题。
    *   **链接：** [PR #66660](https://github.com/anomalyco/opencode/pull/66660)

---

## 5. 功能需求趋势

*   **会话管理与交互增强：**
    *   **Inter-session communication (#52297)：** 社区强烈需求在会话间建立通信机制，以支持更复杂的 Agent 协作场景。
    *   **Session History Index (#75474)：** 需要快速导航到特定问题，提升长会话的检索效率。
*   **多端同步：**
    *   **Mirror conversations across devices (#76451)：** 多设备用户（如双 PC）迫切需要会话列表的实时同步功能。
*   **IDE 与桌面端集成：**
    *   **API Key 粘贴体验 (#9922)：** Windows 和 Ubuntu 下的粘贴问题是阻碍用户快速上手的最大障碍。
    *   **Hide Automations tab (#73201)：** 桌面端界面定制化需求，希望隐藏不必要的标签页。
*   **工具与插件生态：**
    *   **Slash commands in Mini (#76476)：** TUI 插件和 Mini 界面的快捷命令支持。
    *   **Diff-remember (#76393)：** 编辑文件后自动将变更提供给模型，减少重复描述。
*   **数据导出与监控：**
    *   **Token usage export (#60278)：** 面向外部脚本和 CI 的稳定数据导出接口。

---

## 6. 开发者关注点

1.  **v2 迁移痛点：** 许多 Issue 反映 v2 版本在 CLI 参数（如 `-m`）、命令刷新机制（`--refresh`）以及默认模型配置上的行为与 v1 不同，增加了学习成本和调试难度。
2.  **调试信息缺失：** 在遇到 "Upstream response was not valid JSON" 或 Provider 错误时，日志往往不包含 HTTP 状态码和响应体，导致开发者难以定位上游服务问题。
3.  **远程协作稳定性：** WSL、Windows Terminal 以及远程连接场景下的工具调用、剪贴板同步和会话状态保持存在多处 Bug，影响团队协作效率。
4.  **Schema 解析健壮性：** Code Mode 在处理复杂的 JSON Schema（特别是 `anyOf`、`oneOf` 组合）时存在解析漏洞，导致工具签名显示异常或参数丢失。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报
**日期**: 2026-12-27
**来源**: [pi-mono (badlogic)](https://github.com/badlogic/pi-mono)

---

## 1. 今日速览
过去24小时内，Pi 社区活跃度保持高位。**Windows 环境下的 sink-thread 问题**引发了大量讨论，成为目前社区最关注的热点，反映出 Windows 生态支持仍是核心痛点。同时，社区在 **多模态输入支持**（视频/音频）和 **Pi Roam 界面交互优化**（iPad 手写、键盘兼容）方面提出了多项新需求。此外，多个关于 **OpenRouter 和 OpenAI 集成**的 Bug 得到了快速修复，显示出项目维护团队对稳定性的重视。

---

## 2. 版本发布
*无新版本发布。*

---

## 3. 社区热点 Issues (Top 10)

1.  **#7547 [Windows] sink-thread 在 Windows 上的使用方式与问题**
    *   **摘要**: 针对 Windows 用户，讨论如何正确使用 Pi 以及目前遇到的具体问题。
    *   **重要性**: Windows 是最大的开发者平台，该 Issue 涉及核心运行机制，评论数高达 106，是社区讨论最热烈的话题。
    *   [查看详情](https://github.com/earendil-works/pi/issues/7547)

2.  **#7885 [CLOSED] npm search 无法索引新发布的 pi 包**
    *   **摘要**: 新发布的 `pi-affix-prompt` 包在 npm 搜索中不可见，导致无法出现在 `pi.dev` 画廊中。
    *   **重要性**: 影响包管理生态，已关闭，可能已修复。
    *   [查看详情](https://github.com/earendil-works/pi/issues/7885)

3.  **#3200 [OPEN] prompt 命令支持视频/音频内容**
    *   **摘要**: 请求扩展 `prompt` RPC 命令以支持视频和音频，以便与多模态模型（如 GPT-4o）配合使用。
    *   **重要性**: 这是向**多模态 AI** 迈出的关键一步，支持更丰富的输入形式。
    *   [查看详情](https://github.com/earendil-works/pi/issues/3200)

4.  **#10605 [OPEN] ChatGPT/OpenAI OAuth 403 错误**
    *   **摘要**: 用户在尝试登录/登出 OpenAI Plus 时遇到 403 订阅共享错误。
    *   **重要性**: 涉及核心认证流程，影响用户订阅体验。
    *   [查看详情](https://github.com/earendil-works/pi/issues/10605)

5.  **#13485 [OPEN] Pi Roam mcp.json 支持 headers 和固定 OAuth 客户端**
    *   **摘要**: 希望在 Pi Roam 的配置文件中支持更复杂的 MCP 服务器配置，如自定义 headers 和令牌管理。
    *   **重要性**: 提升 Pi Roam 作为工作流中心的可配置性和安全性。
    *   [查看详情](https://github.com/earendil-works/pi/issues/13485)

6.  **#12466 [OPEN] OpenAI 登录列表显示不支持的模型**
    *   **摘要**: OpenAI OAuth 登录时列出的模型与实际 API 支持范围不匹配，导致部分模型请求失败。
    *   **重要性**: 影响 API 调用的准确性和用户体验。
    *   [查看详情](https://github.com/earendil-works/pi/issues/12466)

7.  **#12779 [OPEN] Pi-Durable 认证错误信息误导**
    *   **摘要**: 缺少 API Key 时报错 `Provider is not configured: radius`，容易让用户困惑。
    *   **重要性**: 提升错误提示的清晰度，降低排查难度。
    *   [查看详情](https://github.com/earendil-works/pi/issues/12779)

8.  **#13725 [CLOSED] Pi Roam 独立的个人空间**
    *   **摘要**: 请求在同一个部署中为受邀用户提供独立的个人空间，默认保持对话隐私。
    *   **重要性**: 增强协作场景下的数据隔离能力。
    *   [查看详情](https://github.com/earendil-works/pi/issues/13725)

9.  **#13545 [CLOSED] iPad Roam 画板手势冲突**
    *   **摘要**: 在 iPad 上绘图时，手势被浏览器识别为页面滚动。
    *   **重要性**: 解决移动端核心交互问题，提升 iPad 用户体验。
    *   [查看详情](https://github.com/earendil-works/pi/issues/13545)

10. **#13733 [CLOSED] Anthropic API Key 可访问但未在目录中列出的模型**
    *   **摘要**: 用户拥有 Claude 5.1/5.2 访问权限，但 Pi 目录未更新。
    *   **重要性**: 确保模型目录与用户实际权限同步。
    *   [查看详情](https://github.com/earendil-works/pi/issues/13733)

---

## 4. 重要 PR 进展 (Top 10)

1.  **#13703 [CLOSED] fix(extensions): 修复 emitUserBash 处理逻辑**
    *   **内容**: 修复了扩展程序在覆盖操作后未能继续处理 `user_bash` 事件的问题。
    *   [查看详情](https://github.com/earendil-works/pi/pull/13703)

2.  **#13390 [CLOSED] fix(pi-roam): 修复历史记录浏览器响应失效问题**
    *   **内容**: 修复了在手机端 Coding 会话中，顶部导航栏（菜单、账户、Tab）无响应的 Bug。
    *   [查看详情](https://github.com/earendil-works/pi/pull/13390)

3.  **#12969 [CLOSED] feat(coding-agent): 在系统提示词中命名模型**
    *   **内容**: 在系统提示词中增加 `<model>` 标签，明确指明当前使用的模型（如 Qwen4）。
    *   **重要性**: 有助于模型更好地理解上下文和指令。
    *   [查看详情](https://github.com/earendil-works/pi/pull/12969)

4.  **#13734 [CLOSED] perf: 避免每次调用时复制整个 CodeMode store**
    *   **内容**: 优化 Durable 会话中的性能，避免不必要的内存复制。
    *   **重要性**: 针对长对话场景的性能优化。
    *   [查看详情](https://github.com/earendil-works/pi/pull/13734)

5.  **#13713 [CLOSED] [RFC] Pi Roam 界面重设计**
    *   **内容**: 基于 Apollo 设计系统对 Pi Roam UI 进行了 CSS 适配和重构尝试。
    *   **重要性**: 探索更现代化、更统一的界面设计语言。
    *   [查看详情](https://github.com/earendil-works/pi/pull/13713)

6.  **#13716 [CLOSED] fix(provider): 修复 streamSimple 路由覆盖问题**
    *   **内容**: 修复了扩展注册 `streamSimple` 覆盖时，`provider.stream()` 路由逻辑错误的问题。
    *   [查看详情](https://github.com/earendil-works/pi/pull/13716)

7.  **#13723 [CLOSED] perf: 优化 shell 输出截断时的数组移位操作**
    *   **内容**: 移除了 `truncateTail` 中不必要的 `unshift` 操作，提升性能。
    *   [查看详情](https://github.com/earendil-works/pi/pull/13723)

8.  **#13732 [CLOSED] bug(pi-roam): 修复工作区打开状态误报**
    *   **内容**: 修复了当没有页面查看会话时，`workspace_open` 仍返回 `opened: true` 的问题。
    *   [查看详情](https://github.com/earendil-works/pi/pull/13732)

9.  **#13731 [CLOSED] feat(pi-roam): 为第三方机器提供商提供私有端口预览**
    *   **内容**: 增强 Pi Roam 对第三方机器提供商的端口代理支持。
    *   [查看详情](https://github.com/earendil-works/pi/pull/13731)

10. **#13730 [CLOSED] Proposal: pi-telegram 的 Telegram 桥接监控器**
    *   **内容**: 提议添加外部脚本以监控 `pi-telegram` 连接状态，保持长连接稳定性。
    *   **重要性**: 提升第三方集成（Telegram）的可靠性。
    *   [查看详情](https://github.com/earendil-works/pi/pull/13730)

---

## 5. 功能需求趋势

*   **多模态输入能力**: 社区强烈呼吁支持**视频和音频**内容输入，以满足 GPT-4o 等新一代多模态模型的需求。
*   **Windows 生态适配**: Windows 平台的基础设施（如 sink-thread、终端兼容性）成为持续关注的焦点，反映出跨平台兼容性的挑战。
*   **Pi Roam 交互优化**: 针对移动端（iPad 手写笔、键盘兼容性）和桌面端（菜单响应、工作区状态同步）的体验问题反馈集中。
*   **模型目录动态更新**: 需求集中在让模型目录能实时反映用户实际拥有的 API 权限（如 Anthropic 的 Claude 模型）。

---

## 6. 开发者关注点

*   **认证与权限**: OpenAI OAuth 403 错误、API Key 权限与目录不同步是高频痛点，直接影响用户使用。
*   **性能瓶颈**: 在长对话（Durable）和频繁操作（Shell 输出截断、Store 复制）场景下，内存管理和执行效率受到开发者关注。
*   **配置复杂度**: 希望通过声明式配置（如 `mcp.json`）简化复杂服务的接入流程，减少手动配置错误。
*   **插件系统稳定性**: 扩展程序的信号处理（如 `user_bash` 事件）需要更健壮的机制，防止信号丢失或冲突。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期：** 2026-12-27
**数据来源：** GitHub.com/QwenLM/qwen-code

---

## 1. 今日速览
Qwen Code 今日迎来了 **v0.32.0** 版本的重要发布，核心在于重构了 Serve 组件的 Skills 加载机制，修复了多个关键的 CI 稳定性问题，并优化了桌面端和 Web Shell 的用户体验。尽管发布过程中暴露了部分 CI 故障（如 Managed Agent 环境下的测试失败），但社区提交了大量关于性能优化、会话管理和多智能体功能的改进 PR。

---

## 2. 版本发布
### v0.32.0 (Stable) & Desktop v0.32.0
本次发布是功能的全面升级，重点在于提升系统的稳定性和扩展性：
*   **重大架构变更:** Serve 组件不再在每轮会话中复制 Skills，改为从已安装路径运行，这改善了权限管理、钩子（hooks）支持以及相对导入的兼容性。
*   **桌面端优化:** 修复了凭证集成测试的发布门控，并优化了会话归档性能。
*   **SDK 更新:** TypeScript SDK v0.1.62 随 v0.32.0 发布，捆绑了最新的 CLI。

---

## 3. 社区热点 Issues

1.  **Main CI 失败风暴 (Issues #20732, #20783)**
    *   **重要性：** P0 级别。作为项目核心构建流水线，Main 分支连续出现 CI 失败，直接阻碍代码合并和版本发布。
    *   **详情：** 两个主要测试套件（General 和 E2E）出现“no test identified”错误，且 Managed Agent 循环验证和特定 Java 测试（如并发重试测试）也频频失败。

2.  **桌面端会话加载超时 (Issue #22610)**
    *   **重要性：** P1 级别。影响 macOS 用户的桌面端核心体验。
    *   **详情：** 在 Desktop 0.32.0 中，从非主工作区加载固定会话时出现 504 超时错误，ACP 子进程在 kevent 中空闲，而 CLI serve 模式正常。

3.  **并行子智能体静默失败 (Issue #14410)**
    *   **重要性：** P2 级别。多智能体功能的关键缺陷。
    *   **详情：** 并行启动多个子智能体时，系统没有任何错误提示，也没有返回结果，`list_agents` 显示为空，导致用户无法感知任务状态。

4.  **自动压缩导致首请求 Token 为 1 (Issue #21829)**
    *   **重要性：** P2 级别。影响对话的完整性和连贯性。
    *   **详情：** 自动压缩后的第一条请求 `max_tokens` 被限制为 1，导致回复被截断，体验极差。

5.  **会话间消息无限重发 (Issue #14409)**
    *   **重要性：** P1 级别。严重的资源浪费和用户体验问题。
    *   **详情：** 跨会话消息在模型调用失败后，会无限重试，最高记录到 90 秒内重发 1444 次。

6.  **设置权限规则不生效 (Issue #22665)**
    *   **重要性：** P2 级别。安全与权限控制的核心功能故障。
    *   **详情：** 在会话运行时修改 `settings.json` 中的 `deny` 规则，会话会静默忽略该更改，直到重启应用。

7.  **Web Shell 移动端对话框不可用 (Issue #14184)**
    *   **重要性：** P3 级别。移动端 Web 体验的阻碍。
    *   **详情：** 在手机视口下，添加工作区的对话框因布局问题无法正常选择文件夹。

8.  **Windows 路径泄露漏洞 (Issue #22580)**
    *   **重要性：** 安全/隐私 (P2)。
    *   **详情：** 当 Git 路径包含空格时，Windows 守护进程可能泄露部分主机路径信息给客户端。

9.  **托管代理发布容量拒绝 (Issue #14518)**
    *   **重要性：** P2 级别。多智能体系统负载管理的痛点。
    *   **详情：** 关于工具发布容量拒绝的后续跟进，涉及 `managed_tool_publication_capacity_exhausted` 错误码的处理。

10. **冷启动性能优化请求 (Issue #22491)**
    *   **重要性：** P2 级别。高负载场景下的性能瓶颈。
    *   **详情：** 请求通过绑定 standby ACP、L1 编译扩展索引和单跳引导来优化容器化部署的冷启动时间。

---

## 4. 重要 PR 进展

1.  **feat(serve): defer checkout for eligible default Web Shell worktrees (PR #22465)**
    *   **内容：** 优化 Web Shell 会话的初始化流程，对符合条件的会话延迟 Git worktree 的检出，提升启动速度。
    *   **作者：** wenshao

2.  **feat(core,serve): support write operations and search for Harness transcripts (PR #22604)**
    *   **内容：** 在旧版核心会话服务和本地 HTTP 服务器中，新增 Harness 会话记录的写入操作和全文搜索功能，完善 Web Shell 功能链路。
    *   **作者：** sorrycc

3.  **feat(managed-agent): support Plan mode in Hosted Sessions (PR #22663)**
    *   **内容：** 在配置了 Hooks 或 MCP 的托管会话中启用 Plan 模式，统一控制平面的模式可用性。
    *   **作者：** doudouOUC

4.  **feat(web-shell): filter channel events and suggest next steps (PR #22609)**
    *   **内容：** 增强 Web Shell 的活动日志，按结果类型（成功/失败）筛选，并智能建议后续操作步骤。
    *   **作者：** wenshao

5.  **feat(web-shell): add session result comparisons, SQL preview and analysis history (PR #22660)**
    *   **内容：** 新增会话结果货架，支持结果对比、SQL 预览和分页回放功能。
    *   **作者：** wenshao

6.  **feat(qwen): add workspace and session MCP control ext methods (PR #22622)**
    *   **内容：** 在 QwenAcpServer 中实现 MCP 控制扩展方法，允许在运行时动态管理会话、MCP 服务器和 OAuth 凭证。
    *   **作者：** sorrycc

7.  **feat(core): size the post-compaction output limit from the compacted history (PR #21830)**
    *   **内容：** 修复自动压缩后首请求输出限制计算错误的问题，确保压缩后的历史记录能正确指导后续请求的 Token 限制。
    *   **作者：** zt-chen

8.  **fix(core): reject truncated structured_output arguments (PR #22407)**
    *   **内容：** 修复结构化输出参数截断被误判为有效 JSON 的问题，增加对不完整参数的拒绝逻辑。
    *   **作者：** he-yufeng

9.  **feat(qwen): implement language and workspace directory ACP control methods (PR #22624)**
    *   **内容：** 实现运行时语言切换和动态添加工作区目录的功能，通过 ACP 协议支持。
    *   **作者：** sorrycc

10. **fix(serve): preserve session MCP sender when replacement is refused (PR #21203)**
    *   **内容：** 当 MCP 服务器注册被拒绝时，确保原连接的 `tools/list` 响应不受影响，避免客户端重连。
    *   **作者：** Ricardu255

---

## 5. 功能需求趋势
从 Issues 数据中，我们可以提炼出以下社区关注的核心方向：
1.  **多智能体协作与编排：** 随着项目进入 Multi-Agent 阶段，关于并发启动、工具发布容量管理、计划模式（Plan Mode）以及跨会话消息传递的讨论非常活跃。
2.  **性能与稳定性：** 尽管是稳定版发布，但关于 CI 速度、冷启动延迟（TTFT）、会话压缩机制以及内存管理的优化请求占据了较大比例。
3.  **Web Shell 与移动端体验：** 社区对 Web Shell 的功能丰富度提出了较高要求，特别是在表格分析、结果对比以及移动端适配方面。
4.  **安全与权限：** 动态权限管理、路径脱敏以及拒绝策略的实时生效是高频反馈点。

---

## 6. 开发者关注点
*   **CI/CD 稳定性压力：** Main 分支的 CI 失败率依然较高，特别是 Java 测试套件和 Managed Agent 测试，导致开发者在合并代码时面临阻塞。
*   **断路器机制：** 多个 Issue 涉及系统在遇到错误时的恢复能力，如无限重试、静默失败以及会话崩溃后的恢复。
*   **扩展性架构：** 随着功能增加（如 MCP、Hooks、新格式会话），如何在不破坏向后兼容性的前提下扩展核心服务（Serve/Core）是一个持续的挑战。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

# DeepSeek TUI (Codewhale) 社区动态日报
**日期**: 2026-12-27  
**来源**: GitHub [codewhale-hq/Codewhale](https://github.com/Hmbown/DeepSeek-TUI)

---

## 1. 今日速览
过去24小时，Codewhale 社区聚焦于 **Runtime API 性能优化** 与 **代码架构重构**。开发者在 PR 中修复了 Fleet 监视的性能瓶颈，并大幅精简了庞大的 `runtime_api.rs` 文件（减少约 19,153 行）。同时，针对 MCP 服务器阻塞、工具调用超时及文件搜索效率等 P1 级问题进行了修复。虽然无新版本发布，但 v0.10.6 候选版本的修复进度显著。

---

## 2. 版本发布
**无最新 Releases**。当前处于 v0.10.6 候选版本修复阶段。

---

## 3. 社区热点 Issues
以下 Issues 反映了当前最紧迫的技术挑战与架构调整需求：

**[P1] 性能瓶颈：Fleet 历史记录重复读取 (#7901)**
*   **问题**：每次 Fleet 事件触发时，所有在线查看器都会重新读取整个 `fleet.jsonl` 历史记录，导致数据量越大、查看器越多，性能越差。
*   **影响**：这是桌面端、Web 和移动端回复出现“卡顿”的主要原因之一。
*   **状态**：待修复。

**[P1] MCP 服务器阻塞导致调用停滞 (#7910)**
*   **问题**：当某个 MCP 服务器响应缓慢或断线重连时，会阻塞所有其他 MCP 服务器的调用，导致健康服务也被挂起。
*   **影响**：严重降低多服务协同工作的可靠性。
*   **状态**：已关闭。

**[P1] 终端工具超时判定错误 (#7914)**
*   **问题**：当 Shell 命令（如 `exit 1`）关闭后，工具仍会等待 2 分钟超时才报告“仍在运行”。
*   **影响**：导致后续命令被拒绝，且退出码丢失。
*   **状态**：待修复。

**[P1] 压缩总结被误判为用户输入 (#7956)**
*   **问题**：由于压缩检查点被标记为 `role: User`，模型生成的总结文本与用户实际输入无法区分。
*   **影响**：破坏了对话历史的可信度，模型可能误读上下文。
*   **状态**：待修复。

**[架构重构] Runtime API 文件过大 (#7921, #7922)**
*   **问题**：`runtime_api.rs` 文件高达 19,153 行，Fleet 路由占用了 42% 的代码量，导致并行开发冲突。同时 `manager.rs` 也因接近 23,730 行行数上限而阻碍了几乎所有代码提交。
*   **解决方案**：将 Fleet 路由和 Agent Mail 逻辑拆分到独立文件。
*   **状态**：部分已关闭。

**[P1] 模块化架构：子代理记录存储 (#7924)**
*   **问题**：处理子代理记录的代码位于 27,805 行的巨型文件中，且处于文件大小限制边缘，极易出错且难以审查。
*   **解决方案**：将其提取到独立文件。
*   **状态**：已关闭。

**[UI 交互] 硬件加速/渲染问题 (#7931)**
*   **问题**：终端首页的版本信息被绘制在“暗色方块”上，而非背景上，造成视觉渲染错误。
*   **状态**：已关闭。

**[功能增强] Fleet 审查者单次回复 (#7986)**
*   **需求**：审查者应能针对 Agent Mail 请求回复一次并附带证据，而不需要持续的权限或触发新运行。
*   **状态**：新功能提案。

**[TUI 细节] 子目录不可见与默认值下降 (#7432)**
*   **问题**：Skills 的环境索引脱离父提示，默认值下降 10 倍，且子目录在 TUI 中不可见。
*   **状态**：Bug 报告。

**[安装/沙箱] Windows 平台与 ACP 协议支持 (#7279)**
*   **需求**：需要在 Windows 上支持 Agent Client Protocol (ACP) 的认证流程及剩余控制权。
*   **标签**：`[help wanted, good first issue]`。

---

## 4. 重要 PR 进展
以下是推动项目修复与优化的关键 Pull Requests：

**[Performance] 增量监听 Fleet 日志流 (#7995)**
*   **内容**：修复 #7901。实现了增量 `tail` 状态，使实时事件流仅在追加新行时解析，而非每次都扫描整个文件。
*   **状态**：Open。

**[Performance] 工具调用间跳过工作区快照扫描 (#7987)**
*   **内容**：修复 #7903。避免在同一个模型步骤的多次写入调用之间重复扫描整个工作区，显著提升性能。
*   **状态**：Open。

**[Fix] 网络策略缓存优先级 (#7990)**
*   **内容**：修复网络策略评估逻辑，确保拒绝策略（Deny）优先于缓存的会话批准，防止安全绕过。
*   **状态**：Open。

**[Fix] Telegram 桥接 Markdown 解析 (#7992)**
*   **内容**：修复 Telegram 集成中 `**粗体**` 内部嵌套的代码和链接解析错误（Placeholder 泄漏问题）。
*   **状态**：Open。

**[Fix] 微信二维码渲染 Bug (#7991)**
*   **内容**：修复二维码生成中的“跳过列”错误、掩码评分错误以及渲染翻转问题。
*   **状态**：Open。

**[Fix] 高饱和度颜色 ANSI 16 色溢出 (#7989)**
*   **内容**：修复 `nearest_ansi16` 函数中的 `u8` 溢出问题，防止高亮颜色（如 `#FFDBE8`）在调试构建时崩溃或在发布构建中变色。
*   **状态**：Open。

**[Refactor] Fleet 路由文件拆分 (#7971)**
*   **内容**：将 Fleet 路由逻辑从 19k+ 行的 `runtime_api.rs` 移至 `runtime_api/fleet.rs`，减少代码冲突。
*   **状态**：Closed。

**[Refactor] Agent Mail 模块化 (#7974)**
*   **内容**：将 Agent Mail 和线程更新逻辑从 `manager.rs` 拆分，遵循现有的模块化模式。
*   **状态**：Closed。

**[Performance] 撤销操作减少 Git 进程 (#7985)**
*   **内容**：优化撤销功能，不再为每个文件启动多个 Git 进程（如 `check-ignore`, `hash-object` 等）。
*   **状态**：Closed。

**[Refactor] 快速文件编辑匹配 (#7977)**
*   **内容**：优化失败编辑时的相似性提示，通过字符 Diff 遍历整行改为优化算法，将查找时间从数秒降低。
*   **状态**：Closed。

---

## 5. 功能需求趋势
从 Issue 标签和描述分析，社区关注点集中在：
*   **Runtime API 性能优化**：针对大历史记录和并发修改的冲突解决。
*   **Agent 协议 (ACP) 深度集成**：关注 Windows 平台支持及认证流程。
*   **MCP 生态稳定性**：解决慢服务器阻塞其他服务器调用的问题。
*   **架构维护性**：通过拆分巨型文件（19k+ 行）来提高代码可维护性和开发效率。

---

## 6. 开发者关注点
1.  **文件行数限制危机**：`manager.rs` 和 `runtime_api.rs` 超过 1.9 万行，导致任何微小的修改都可能因行数限制被拒绝，迫使团队进行大规模重构。
2.  **I/O 同步开销**：桌面端和 Web 端的文本流回复存在“块状”现象，根源在于频繁的磁盘同步操作（`write_json_atomic`），而非 TUI 端。
3.  **工具链集成体验**：修复了 Telegram、微信等桥接器的渲染 bug，以及终端工具对 Shell 退出码的正确识别。
4.  **搜索效率**：文件搜索和编辑失败时的错误提示效率低下，需要更快的匹配算法。

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*