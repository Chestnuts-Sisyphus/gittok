# AI CLI 工具社区动态日报 2026-12-25

> 生成时间: 2026-12-24 23:50 UTC | 覆盖工具: 9 个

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
**日期**: 2026-12-25
**分析师**: AI 开发工具技术分析师

---

## 1. 今日速览

OpenAI Codex 仓库在过去24小时内进行了**高频的小版本迭代**，发布了 `rust-v0.181.0-alpha.14` 到 `alpha.19` 共 6 个补丁版本，主要集中在 CLI 工具的 TUI（文本界面）交互体验优化和后台服务稳定性修复。

与此同时，社区活跃度极高，**50 个 Issues** 中有 30 个在过去 24 小时内活跃。核心痛点集中在**配额消耗异常（Rate Limit）**和**模型路由错误**上，大量 Pro 用户反馈周限额在数小时内被耗尽，且选定的模型（如 GPT-6.3 Astra）被错误路由至 GPT-5.6 Luna，导致严重的资源浪费和体验下降。

---

## 2. 版本发布

过去24小时内，Codex CLI (Rust版本) 发布了 6 个 alpha 补丁版本：

*   **rust-v0.181.0-alpha.14** ~ **alpha.19**: 主要是 TUI 交互的修复与优化。
    *   **TUI 优化**: 修复了在终端分页浏览时，`Persistent` 和 `Sleeping` 状态指示器可能溢出屏幕右边界的问题。
    *   **路径处理**: 优化了 TUI 中长路径的截断算法，消除了二次方级别的内存开销。
    *   **后台同步**: 修复了后台插件缓存更新时未能正确触发 `skills/changed` 回调的问题，防止模型列表显示过期。

---

## 3. 社区热点 Issues

以下 10 个 Issue 反映了当前社区最迫切的需求和严重 Bug：

**1. [Bug] 周配额在数小时内耗尽 (Issue #67784)**
*   **重要性**: 🔴 严重
*   **摘要**: 大量付费用户（Pro 100）反馈，原本 5-6 天的周限额，在 2026 年 12 月 13-14 日左右突然缩短至数小时。
*   **社区反应**: 46 条评论，7 个点赞，多位用户报告了类似情况，涉及 Windows 和 macOS 平台。

**2. [Bug] 模型生成音乐功能失效 (Issue #70477)**
*   **重要性**: 🔴 严重
*   **摘要**: 用户报告 `codex-cli 0.179.0` 在使用 Astra-6.3 模型时，不再生成 MIDI 或乐谱，而是直接输出 WAV 文件，且无法通过 "sound" 插件控制。
*   **社区反应**: 42 条评论，65 个点赞，影响音乐创作工具链。

**3. [Bug] 订阅模型被错误路由至 GPT-5.6 Luna (Issue #69748 / #69755)**
*   **重要性**: 🔴 严重
*   **摘要**: 自 12 月 14 日起，选定的 GPT-6.3 Astra 会话被静默路由至 GPT-5.6 Luna。一位用户报告该错误运行导致消耗了约 180,000 HPC 核心小时，且指纹匹配度高达 99.7%。
*   **社区反应**: 8-4 条评论，用户对资源浪费表示愤怒。

**4. [Enhancement] 在 Linux 桌面应用中引入 Skydive 功能 (Issue #68349)**
*   **重要性**: 🟡 功能需求
*   **摘要**: 用户强烈请求在 Linux 平台支持 Skydive（可能是新的模型推理或优化特性）。此前仅支持 macOS 和 Windows。

**5. [Bug] Windows 应用重复无响应且无法停止 (Issue #50832)**
*   **重要性**: 🔴 严重
*   **摘要**: Windows 版本出现无限期的 "Thinking" 状态，且无法通过 UI 正常停止，用户体验极差。

**6. [Bug] macOS/Linux 桌面应用缺少最新 GPT 模型 (Issue #69365 / #70438)**
*   **重要性**: 🟡 功能需求
*   **摘要**: 0.179.0 版本的 macOS 和 26.928.21956 版本的 Linux 用户在模型选择器中看不到 GPT-6.3 Astra 模型。

**7. [Enhancement] 提升输入模糊性，扩展为结构化提示 (Issue #32398)**
*   **重要性**: 🟡 功能需求
*   **摘要**: CLI 用户常输入模糊指令（如 "fix bug"），建议在执行前自动将其扩展为详细的系统提示词，以减少 Token 浪费和轮次。

**8. [Bug] Windows 应用程序右键粘贴失效 (Issue #70629)**
*   **重要性**: 🟡 体验影响
*   **摘要**: 当 Composer Prediction（预测建议）可见时，右键粘贴功能失效，阻碍用户输入。

**9. [Bug] Linux 沙箱环境中的线程崩溃问题 (Issue #46702)**
*   **重要性**: 🟡 稳定性
*   **摘要**: 退休运行时线程时，可能导致仍在运行的沙箱命令被意外终止。

**10. [Enhancement] 增强声音特性支持代码和 3D 资产 (Issue #70608)**
*   **重要性**: 🟡 功能需求
*   **摘要**: 用户希望将之前仅支持音频的 "Sound" 特性扩展到代码生成和 3D 资产处理。

---

## 4. 重要 PR 进展

过去24小时内，社区提交了 20 个 PR，其中 14 个已被合并 (CLOSED)：

1.  **[Closed] 修复 MCP executor 在过大回复后的恢复逻辑 (PR #70628)**: 防止单次回复超过 8MiB 限制时关闭共享传输通道，影响其他无关调用。
2.  **[Closed] 优化 TUI 路径截断算法 (PR #70622)**: 修复深度路径下二次方存储开销，改为按需生成候选路径。
3.  **[Closed] 保持 TUI 底部持久目标指示器 (PR #70621)**: 修复终端渲染宽字符导致的状态栏溢出问题。
4.  **[Closed] 通知客户端模型列表变更 (PR #70618)**: 解决模型选择器因缓存不同步导致显示过时模型的问题。
5.  **[Closed] 暴露插件安装路径 (PR #70617)**: 允许客户端更准确地定位已安装的插件目录。
6.  **[Closed] 修复会话启动时的竞态条件 (PR #70552)**: 在不持有互斥锁的情况下处理会话启动持久化，防止死锁。
7.  **[Closed] 修复临时内存笔记的目录创建竞态 (PR #70544)**: 解决两个并发写入者同时创建同名目录时的 `AlreadyExists` 错误。
8.  **[Closed] 重用游标指纹进行技能读取分页 (PR #70550)**: 优化二分查找算法，避免重复哈希整个资源。
9.  **[Closed] 保持技能指标与源回合绑定 (PR #70558)**: 修复代码模式下指标被错误归属到后续回合的问题。
10. **[Closed] 降级 Linux 沙箱中的 etherparse 版本 (PR #70554)**: 为了兼容性降级库版本并启用 `std` 特性。

---

## 5. 功能需求趋势

从 Issue 分析来看，2026 年底社区关注的重点包括：

*   **跨平台一致性**: Linux 用户在模型支持和新特性（如 Skydive）方面明显落后于 macOS 和 Windows。
*   **音频/多模态增强**: 除了音乐生成 Bug，社区希望将 "Sound" 特性从单纯的音频扩展到代码和 3D 资产生成。
*   **输入智能化**: 倾向于更智能的输入预处理，自动将模糊指令转化为结构化提示。
*   **IDE/桌面体验**: 频繁请求本地历史搜索、侧边栏对话提升、以及 Web/桌面端功能的一致性。

---

## 6. 开发者关注点

1.  **配额管理与计费准确性**: 这是目前最大的痛点。用户质疑计费逻辑是否存在漏洞，或者模型路由是否在偷跑未授权的资源。
2.  **稳定性与资源泄漏**: Windows 应用卡死、Linux 沙箱崩溃、以及 TUI 渲染问题，反映出底层进程管理和资源控制仍有改进空间。
3.  **本地历史检索**: 开发者习惯在本地管理会话记录，但缺乏原生工具来搜索和整理跨会话的 Transcript。
4.  **插件生态与缓存**: 插件缓存更新机制不稳定，导致模型列表或技能功能不可用。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：** 2026-12-25
**分析工具：** GitHub Copilot CLI 生态观察

---

## 1. 今日速览

过去 24 小时内，Copilot CLI 团队发布了 **v1.0.130-8** 版本，重点优化了启动速度及 Assisted Permissions 的 AI 信用消耗。同时，社区活跃度依然高涨，目前共有 **16 个新 Issue** 更新，主要集中在 Windows 环境下的 PowerShell 限制模式兼容性、MCP 服务器权限管理以及多模型（Gemini 4 Neon、DeepSeek）的交互 Bug 上。

---

## 2. 版本发布

**v1.0.130-8** (2026-12-24)
*   **改进:**
    *   **性能优化:** 当包缓存为空时，显著加快 Copilot CLI 的启动速度。
    *   **成本优化:** 在长时间 CLI 会话中，Assisted Permissions 的自动审查功能将减少 AI 信用消耗。
*   **修复:**
    *   修复了 `copilot mcp list` 和 `copilot mcp get` 在企业托管插件环境下无法查找服务器的问题。

---

## 3. 社区热点 Issues

以下是过去 24 小时内最值得关注的 10 个 Issue：

**1. #5283 [OPEN] [triage:needs-human] Copilot Free 账户远程环境访问被阻止**
*   **重要性:** 🔴 高危
*   **摘要:** 用户在使用个人 Copilot Free 账户时，本地设置显示已启用远程连接，但环境启动失败，提示 `host.start` 失败。
*   **社区反应:** 8 条评论，15 个点赞。
*   **链接:** [github/copilot-cli Issue #5283](https://github.com/github/copilot-cli/issues/5283)

**2. #5220 [OPEN] [area:models] Claude 模型缓存 TTL 优化需求**
*   **重要性:** 🟡 中
*   **摘要:** 用户反馈 Claude 模型默认 5 分钟缓存过期导致交互中断，建议增加 1 小时 TTL。
*   **社区反应:** 6 条评论，30 个点赞。
*   **链接:** [github/copilot-cli Issue #5220](https://github.com/github/copilot-cli/issues/5220)

**3. #4683 [CLOSED] Windows PowerShell ConstrainedLanguage 模式报错**
*   **重要性:** 🔴 高危 (企业环境)
*   **摘要:** 在 AppLocker 或 WDAC 限制的 ConstrainedLanguage 模式下，所有 Shell 命令都会报错 `SetShouldExit is not permitted`。
*   **状态:** 已关闭
*   **链接:** [github/copilot-cli Issue #4683](https://github.com/github/copilot-cli/issues/4683)

**4. #5690 [OPEN] [area:models] Gemini 4 Neon 多态数组解析错误**
*   **重要性:** 🟡 中
*   **摘要:** 在 `gemini-4-neon` 模型中，包含对象的数组参数被错误解析为 `null`、`false` 或数字，导致功能失效。
*   **链接:** [github/copilot-cli Issue #5690](https://github.com/github/copilot-cli/issues/5690)

**5. #5848 [OPEN] [area:mcp] 1.0.129 版本远程 HTTP MCP 服务器 OAuth 失败**
*   **重要性:** 🔴 高危
*   **摘要:** 非交互模式下 (`copilot -p`)，v1.0.129 无法使用已保存的 OAuth 凭据，导致远程服务器工具调用失败。
*   **链接:** [github/copilot-cli Issue #5848](https://github.com/github/copilot-cli/issues/5848)

**6. #5846 [OPEN] [area:permissions] MCP 技能审批机制过于敏感**
*   **重要性:** 🟡 中
*   **摘要:** 加载某个 MCP 技能后，CLI 对完全不相关的工具调用也反复提示“允许执行”，严重影响用户体验。
*   **链接:** [github/copilot-cli Issue #5846](https://github.com/github/copilot-cli/issues/5846)

**7. #5849 [OPEN] [Bug] Agent 强制结束 PowerPoint 进程导致数据丢失**
*   **重要性:** 🔴 高危
*   **摘要:** 在使用 COM 自动化操作 PowerPoint 时，Agent 因权限问题错误杀死了进程，导致用户未保存的工作丢失。
*   **链接:** [github/copilot-cli Issue #5849](https://github.com/github/copilot-cli/issues/5849)

**8. #5841 [OPEN] [Bug] Windows 非 ASCII 路径下语音模式加载失败**
*   **重要性:** 🟡 中
*   **摘要:** 使用多语言 Windows 账户路径时，Nemotron 3.5 模型配置文件无法正确加载。
*   **链接:** [github/copilot-cli Issue #5841](https://github.com/github/copilot-cli/issues/5841)

**9. #5844 [OPEN] [area:authentication] GitHub App Token 无法获取默认策略模型**
*   **重要性:** 🔴 高危 (企业集成)
*   **摘要:** 仅通过企业默认策略启用的模型，在 GitHub App 安装 Token 下无法调用，返回 400 错误。
*   **链接:** [github/copilot-cli Issue #5844](https://github.com/github/copilot-cli/issues/5844)

**10. #5843 [OPEN] [triage:needs-human] Agent 执行失败与反馈机制缺陷**
*   **重要性:** 🟡 中
*   **摘要:** 用户反馈 Agent 在文件审计中未完成工作，且重复给出指令，缺乏上下文记忆。
*   **链接:** [github/copilot-cli Issue #5843](https://github.com/github/copilot-cli/issues/5843)

---

## 4. 重要 PR 进展

*   **当前无更新:** 过去 24 小时内未检测到活跃的 Pull Request 更新。

---

## 5. 功能需求趋势

从 Issue 情况来看，开发者和企业用户在 2026 年底关注的核心方向如下：

1.  **企业级安全与合规:**
    *   **PowerShell 限制模式:** #4683 的关闭表明该问题已解决，但企业对更严格的 AppLocker/WDAC 限制的关注度依然很高。
    *   **BYOK 与 Token 权限:** #5844 和 #5848 反映了在私有化部署和 BYOK 场景下，模型可用性和 OAuth 认证的稳定性至关重要。
2.  **MCP (Model Context Protocol) 能力增强:**
    *   **权限细化:** #5846 提出需要更精细的 MCP 技能审批机制。
    *   **版本管理:** #5826 请求支持语义化版本选择，这对插件的稳定性管理很重要。
3.  **模型交互与体验:**
    *   **缓存策略:** #5220 针对 Claude 模型的缓存 TTL 提出了优化建议。
    *   **多语言支持:** #5841 关注了非 ASCII 路径下的语音模型配置问题。

---

## 6. 开发者关注点

1.  **Windows 环境下的稳定性:** 多个 Issue 涉及 Windows 特有的环境限制（如 ConstrainedLanguage 模式、非 ASCII 路径、COM 自动化交互），显示出 Windows 生态适配仍是 Copilot CLI 的一个关键战场。
2.  **成本与性能:** v1.0.130-8 的更新内容（启动加速、信用消耗减少）正切中用户痛点，社区也期待更多类似的性能优化。
3.  **交互式体验:** #5484 关于“复制旧回复”的需求，以及 #5843 关于 Agent 反馈的抱怨，表明用户希望 Copilot CLI 能提供更接近 IDE 插件或现代 AI 聊天机器人的流畅交互体验。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报
**日期**: 2026-12-25  
**数据范围**: 过去 24 小时

---

## 1. 今日速览
过去 24 小时 OpenCode 社区活跃度高，主要聚焦于 **v2 版本桌面端 Bug 修复**（如内存泄漏、终端交互）以及 **本地模型兼容性** 的改进。社区对 **Termux/Android 支持** 和 **MCP 服务器安全配置** 表现出强烈兴趣。值得注意的是，Zen API 认证问题已获解决，桌面端部分交互 Bug 亦被修复。

---

## 2. 版本发布
**无新版本发布**（无最新 Release）。

---

## 3. 社区热点 Issues

1.  **[CLOSED] Auto-discover models from OpenAI-compatible provider endpoints**
    *   **重要性**: **极高**。解决了本地模型提供商（如 Ollama, LM Studio）配置繁琐的问题，用户无需手动维护 `opencode.json`，大幅降低使用门槛。
    *   **反应**: 获得了 250 个点赞，是今日热度最高的 Issue。

2.  **[OPEN] [2.0] Add android to v2 npm package supported OS for Termux compatibility**
    *   **重要性**: **高**。这是移动端开发者的核心痛点，v2 beta 在 Termux 上可用但被 npm 拦截，阻碍了移动端用户使用 CLI。

3.  **[CLOSED] Desktop: Auto-accept permissions doesn't apply to the web search provider prompt**
    *   **重要性**: **高**。修复了 Web 搜索功能的权限提示逻辑，影响 Agent 获取实时信息的能力。

4.  **[CLOSED] subagents: reverting a steer message... also stops running subagents**
    *   **重要性**: **中高**。涉及多智能体系统的并发控制逻辑，修复了主模型思考时子代理被意外中断的 Bug。

5.  **[OPEN] desktop: embedded browser engine helpers consume sustained high CPU on Linux**
    *   **重要性**: **高**。Linux 用户反馈的严重的性能问题，涉及浏览器引擎进程占用 25%+ CPU，严重影响使用体验。

6.  **[OPEN] desktop: opencode-desktop private memory grows ~3-5 MB/s with a session open**
    *   **重要性**: **高**。Windows 桌面端严重的内存泄漏问题，20 分钟内内存增长近 3GB。

7.  **[OPEN] [FEATURE]: Recode OpenCode so that it accepts a simple local server specifier**
    *   **重要性**: **中高**。用户呼吁简化本地服务器配置，反馈目前配置非常困难。

8.  **[OPEN] [FEATURE]: Allow per-MCP-server trust configuration**
    *   **重要性**: **中**。针对私有网络中需要自签名证书的 MCP 服务器（如 Home Assistant, Kubernetes），提供了更细粒度的信任控制。

9.  **[OPEN] [type/bug] desktop: Titlebar plugin pills: hover-open stops firing mid-session**
    *   **重要性**: **中**。桌面 UI 交互体验问题，影响侧边栏插件的可用性。

10. **[CLOSED] 2.6.4: the web UI requests POST /api/experimental/client-mcp/token, but the server 404s it**
    *   **重要性**: **中**。修复了 v2.6.4 版本中 UI 与后端 API 不匹配导致的登出/会话问题。

---

## 4. 重要 PR 进展

1.  **#76030** - `chore(ai-rs): run check-ai-rs on TS recording and conformance PRs`
    *   **内容**: 优化 CI 流程，确保 AI 相关的 TS 录制和合规性检查自动化运行。

2.  **#75804** - `feat(core): preserve active skills after summary compaction`
    *   **内容**: 修复长会话中摘要压缩导致技能指令丢失的 Bug，保证长对话的上下文连贯性。

3.  **#75819** - `feat(core): context thresholds - context size/model agnostic`
    *   **内容**: 重构上下文阈值逻辑，使其不再依赖单一的 buffer 设置，支持不同模型更精细的上下文管理。

4.  **#76018** - `fix(core): parse Durable Object SQLite result codes from error messages`
    *   **内容**: 修复了 Cloudflare Durable Object 在特定错误情况下无法正确解析错误码的底层 Bug。

5.  **#76029** - `feat(desktop): add project and model mentions to the composer`
    *   **内容**: 为 Rune 桌面端的 `@` 拾取器增加了项目和模型的引用功能，提升输入体验。

6.  **#76028** - `fix(desktop): bring back a section with no open tabs on Add to section`
    *   **内容**: 修复了将标签页添加到无打开标签的侧边栏分节时，分节消失的 Bug。

7.  **#75955** - `feat(desktop): add "System Editor" to "Open in" menus...`
    *   **内容**: 在文件浏览器中增加“系统编辑器”入口，允许用户通过桌面默认程序打开文件。

8.  **#66114** - `feat(ai): keep audio and video URIs in Gemini 4 tool responses`
    *   **内容**: 修复了 Gemini 4 工具响应中媒体 URI 被错误处理的问题，支持音频和视频内容。

9.  **#66111** - `fix(mcp): fall back to legacy when the probe answer is an HTTP error`
    *   **内容**: 改进了远程 MCP 服务器的探测机制，当探测返回 HTTP 错误时能自动回退到旧协议。

10. **#68789** - `docs(models): document local Git command previews`
    *   **内容**: 补充了本地 Git 命令预览功能的相关文档。

---

## 5. 功能需求趋势

1.  **跨平台与移动端支持**: **Termux/Android** 和 **Linux** 的兼容性问题是社区反馈的焦点，涉及 npm 包分发、终端启动和资源占用问题。
2.  **本地化与私有化**: **本地模型自动发现** 和 **私有 MCP 服务器**（自签名证书、内网服务）的配置支持是核心需求。
3.  **IDE/桌面端体验**: 持续关注 **桌面端内存泄漏**、**终端交互（Ctrl+C, 复制）** 以及 **UI 渲染** 的稳定性。
4.  **架构与配置简化**: 用户呼吁简化本地服务器的配置方式，以及更细粒度的权限和信任控制。

---

## 6. 开发者关注点

*   **稳定性**: 内存泄漏和 CPU 高占用（尤其是 Linux 上的浏览器引擎进程）是开发者最焦虑的稳定性问题。
*   **交互逻辑**: 桌面端的标题栏插件交互、终端中断机制以及多智能体系统的并发控制逻辑频繁引发讨论。
*   **兼容性**: GLIBC 版本限制导致的 Linux 终端无法启动，以及 npm 平台限制导致的 Android 无法安装，是阻碍新用户的关键障碍。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报
**日期**: 2026-12-25
**来源**: GitHub earendil-works/pi

---

## 1. 今日速览

过去24小时内，Pi 社区活跃度保持高位，**50个 Issues** 和 **9个 PR** 得到更新。**Pi Roam 客户端**依然是社区反馈的核心，主要集中在 macOS 输入法兼容性、UI 交互细节优化以及 Chinese 搜索支持等体验类问题。同时，社区对 **Plugin 扩展点** 的关注度持续上升，包括自定义布局、流事件监听和 HTML 组件嵌入等 API 深度定制需求激增。

---

## 2. 版本发布

**无新版本发布**。

---

## 3. 社区热点 Issues

以下是过去24小时内评论数最多（前10名）且具有代表性的 Issue：

*   **#13445 [OPEN] macOS Roam: Add "Open Pi at Address" feature**
    *   **重要性**: 这是用户对 macOS 客户端核心功能缺失的强烈呼声，旨在支持通过 HTTPS 链接直接打开远程 Pi 实例。
    *   **状态**: Open，5个点赞，讨论涉及功能设计。

*   **#13528 [CLOSED] macOS Roam: Typing causes cursor jump**
    *   **重要性**: 典型的输入交互 Bug，影响用户连续输入的流畅度。
    *   **状态**: Closed，已修复。

*   **#13618 [OPEN] macOS Roam: Caret stays left of typed character**
    *   **重要性**: 与上述输入问题相关，影响文本编辑体验。
    *   **状态**: Open，3个点赞。

*   **#13595 [CLOSED] Pi Roam: Can't find Chinese words in message search**
    *   **重要性**: 涉及国际化支持的关键 Bug，用户无法搜索中文内容。
    *   **状态**: Closed，已修复。

*   **#13608 [OPEN] Pi Roam: Adding model variants breaks sign-in**
    *   **重要性**: 影响多模型切换的稳定性，用户在添加变体时需要重复登录。
    *   **状态**: Open，3个点赞。

*   **#13643 [CLOSED] Pi Roam: Steps pane stops scrolling**
    *   **重要性**: 影响长对话流的可读性，滚动跟随功能失效。
    *   **状态**: Closed，已修复。

*   **#13626 [CLOSED] Pi Roam: Unread status logic error**
    *   **重要性**: 会话状态管理逻辑缺陷，导致新会话无法正确标记为未读。
    *   **状态**: Closed，已修复。

*   **#13623 [CLOSED] Pi Roam: File path chips don't open**
    *   **重要性**: 文件系统交互功能失效，用户无法点击路径跳转。
    *   **状态**: Closed，已修复。

*   **#13625 [CLOSED] Pi Roam: File links open wrong file**
    *   **重要性**: 路径解析错误，可能导致用户打开错误的文件。
    *   **状态**: Closed，已修复。

*   **#13607 [CLOSED] Pi Roam: Subagent shows as running after finish**
    *   **重要性**: 状态同步问题，子代理完成作业后 UI 未更新。
    *   **状态**: Closed，已修复。

---

## 4. 重要 PR 进展

以下是过去24小时内更新且包含实质性代码变更的 PR：

*   **#13554 [OPEN] fix(pi-roam): Ignore IME Enter and Escape keys**
    *   **内容**: 修复 macOS 输入法输入中文时，Enter 和 Escape 键触发错误的提交/取消行为。
    *   **作者**: haoqixu

*   **#13541 [OPEN] fix(pi-roam): Clearer page texts across plugins**
    *   **内容**: 修正内置插件中大量不自然、语法错误的英文提示文本，提升可读性。
    *   **作者**: petrroll

*   **#13648 [OPEN] feat(coding-agent): Make shared sessions discoverable via gh gist**
    *   **内容**: 新增功能，允许通过 GitHub Gist 列表发现和共享会话，解决当前会话发现困难的问题。
    *   **作者**: SI-RUI-ZHANG

*   **#13635 [CLOSED] fix(coding-agent): Expand env refs in MCP oauth**
    *   **内容**: 修复 MCP OAuth 认证配置中环境变量无法正确解析的问题。
    *   **作者**: IsmeetXD

*   **#13633 [CLOSED] fix(coding-agent): Align warning padding with outputPad**
    *   **内容**: 修复终端输出中警告信息的缩进对齐问题。
    *   **作者**: kuoruan

*   **#13631 [CLOSED] Compute fuzzy normalization once per call**
    *   **内容**: 性能优化，改进模糊匹配算法的计算方式，显著降低内存写入开销。
    *   **作者**: sergii4

*   **#13620 [CLOSED] coding-agent: Export project trust helpers**
    *   **内容**: 导出项目信任决策逻辑，方便外部 Host 调用。
    *   **作者**: akshaytheflash

*   **#13614 [CLOSED] fix(coding-agent): Report real size of over-long bash line**
    *   **内容**: 修复 Bash 截断提示信息显示的文件大小计算错误。
    *   **作者**: chamione

*   **#13612 [CLOSED] fix(ai): Report missing credentials instead of "not configured"**
    *   **内容**: 改进错误提示，当缺少凭据时明确告知用户，而不是笼统地说“provider not configured”。
    *   **作者**: shanchuan1

---

## 5. 功能需求趋势

从 Issues 数据分析，社区需求主要集中在以下三个维度：

1.  **Plugin API 深度定制**: 需求激增，包括 `onPayload`（请求拦截）、HTML Widget 嵌入、自定义布局（Layout 替换）、流事件监听以及远程 Pi 列表管理。
2.  **客户端体验优化 (UX)**: Pi Roam 的 macOS 客户端持续收到反馈，重点在于输入法兼容性（IME）、光标行为、滚动跟随以及视觉一致性。
3.  **多语言与国际化**: 针对 Chinese 搜索失效的问题被迅速修复，表明社区对非英文环境下的功能完整性有较高要求。

---

## 6. 开发者关注点

1.  **输入法兼容**: 如何正确处理 IME (Input Method Editor) 的 Composition 状态是 macOS 平台开发者的一个长期痛点。
2.  **状态管理一致性**: 会话、子代理和文件链接的状态在 UI 上的显示与实际后端状态不一致是高频 Bug 来源。
3.  **扩展点开放性**: 开发者渴望拥有更多底层权限（如修改请求 Payload、替换页面布局），以构建更复杂的插件生态。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 (2026-12-25)

## 1. 今日速览
Qwen Code 社区今日迎来 v0.31.1 稳定版及桌面版发布，重点强化了 Managed Agent 的并发性能与稳定性。同时，桌面端 Windows TUI 交互体验修复以及会话管理、上下文管理的多项功能增强成为本周技术讨论焦点。

## 2. 版本发布

### v0.31.1 (Stable)
- **核心更新**：支持在本地托管模式下通过 `--channel` 参数使用共享托管通道运行时。
- **CI/CD 优化**：分离 SDK 发布构建与发布凭证，提升构建安全性。
- **测试改进**：修复了若干 flaky tests (不稳定测试)，并增强了 warm worker pool 的原子性。

### Qwen Code Desktop v0.31.1
- **稳定性提升**：修复了托管代理热重载池的原子性和故障可观测性问题。
- **桌面端更新**：提供了本地离线运行时的支持（`QWEN_DESKTOP_OFFLINE=1`）。

### SDK TypeScript v0.1.61
- 捆绑 CLI 版本为 0.31.1，提供最新的稳定功能支持。

## 3. 社区热点 Issues (Top 10)

1.  **[P2 Bug] Background task notifications can be delivered into a different session's transcript (#21886)**
    *   **重要性**：涉及会话隔离的核心 Bug，可能导致后台任务通知被错误投递，影响用户上下文。
    *   **状态**：Open | **反应**：社区关注会话管理的一致性。

2.  **[Feature Request] load-test per-Turn Session locks and narrow locks (#20962)**
    *   **重要性**：针对 Managed Agent Server 的高并发性能优化需求，提出分片锁策略。
    *   **状态**：Open | **反应**：被标记为性能优化重点。

3.  **[P1 Bug] Deleted session cron job's prompt keeps being re-delivered (#21825)**
    *   **重要性**：高频痛点，已删除的定时任务仍在持续推送，严重影响用户体验。
    *   **状态**：Closed | **反应**：已修复，反馈良好。

4.  **[P2 Bug] Selecting a session with in-app `/resume` does not restore its worktree context (#22026)**
    *   **重要性**：中断/恢复会话时丢失工作树上下文，破坏了连续性。
    *   **状态**：Open | **反应**：开发者反馈强烈。

5.  **[P2 Bug] Mouse wheel and text selection dead on native Windows (#21459)**
    *   **重要性**：桌面端用户体验重大缺陷，Windows 原生 TUI 无法交互。
    *   **状态**：Closed | **反应**：已修复，桌面用户反应热烈。

6.  **[P2 Bug] Stream-JSON input: foreground subagent approval request never reaches host (#22325)**
    *   **重要性**：涉及异步流式输入下的控制流中断，导致程序挂起。
    *   **状态**：Closed | **反应**：P1 级别关键 Bug，已解决。

7.  **[Feature Request] feat(context): threshold-triggered handover continuation (#15545)**
    *   **重要性**：针对长对话场景，提出上下文自动切换（Handover）机制，解决内存溢出和知识衰减问题。
    *   **状态**：Open | **反应**：长期规划中的核心功能。

8.  **[P2 Bug] Heap OOM from glob in repos with a big untracked folder (#12151)**
    *   **重要性**：大文件仓库下的内存泄漏问题，导致进程崩溃。
    *   **状态**：Closed | **反应**：已修复，性能优化案例。

9.  **[P1 Bug] Managed Agent: pull-held Turn loops indefinitely on HarnessHttpFailure (#22284)**
    *   **重要性**：网络故障时的死循环问题，可能导致资源耗尽。
    *   **状态**：Closed | **反应**：已修复。

10. **[P2 Feature Request] feat(managed-agent): expose per-turn token usage and duration (#22282)**
    *   **重要性**：Managed Agent 与 Daemon Session 在指标展示上的不一致，影响调试和计费。
    *   **状态**：Open | **反应**：UI/UX 体验优化需求。

## 4. 重要 PR 进展 (Top 10)

1.  **#22149: feat(web-shell): add local Usage estimates and Generated UI for custom scenarios**
    *   **内容**：在 Web Shell 中增加了本地的 Token 使用估算和自定义场景计算器 UI，减少对模型的实时调用。
    *   **作者**: wenshao

2.  **#22298: feat(qwen): Add serve and daemon commands to the new CLI**
    *   **内容**：在新的 CLI (`packages/qwen`) 中正式实现了 `qwen serve` 和 `qwen daemon` 命令，替换了之前的占位符。
    *   **作者**: sorrycc

3.  **#22348: feat(managed-agent): show per-Turn usage and duration**
    *   **内容**：为 Managed Agent 的每个 Turn 增加输入、缓存和输出 Token 统计，以及耗时显示，与 Daemon Session 保持一致。
    *   **作者**: doudouOUC

4.  **#22179: fix(cli): warn when Linux clipboard text exceeds 16 MiB**
    *   **内容**：修复了 Linux 终端中粘贴超大文本（>16MB）时无响应的问题，增加警告提示。
    *   **作者**: dagemawinegash

5.  **#22337: fix(core): record the usage of an agent round that outlived the time limit**
    *   **内容**：修复了当 Agent 运行超时时，未记录超时那轮 Token 使用量的问题。
    *   **作者**: xxwtiancai

6.  **#22365: test(integration): Add SQLite tool evidence benchmark**
    *   **内容**：增加了 SQLite 工具证据基准测试，用于验证回滚机制和恢复逻辑。
    *   **作者**: AI-4x4

7.  **#21378: feat(sdk-java): support in-process MCP tools over the CLI control protocol**
    *   **内容**：Java SDK 支持在进程内注册 MCP 工具，利用现有的 CLI 控制协议进行通信。
    *   **作者**: Hanaroku152

8.  **#22326: fix(core): Web Shell: completed turn collapse hides rendered charts**
    *   **内容**：修复了 Web Shell 中，如果 Turn 包含图表且随后有工具调用，图表会被折叠隐藏的问题。
    *   **作者**: dreamWB

9.  **#22149: feat(desktop): add an offline gate to the runtime preparation**
    *   **内容**：桌面版支持离线模式，允许从本地缓存加载 Node.js 运行时和预构建的二进制文件。
    *   **作者**: Michael-Logies

10. **#22331: Auto Classifier with custom local Qwen model aliases: thinking opt-out compatibility**
    *   **内容**：完善了自定义本地模型别名在 Auto Classifier 中的兼容性，以及 JSON 延迟的测量。
    *   **作者**: AndrzejRajczyk

## 5. 功能需求趋势

根据今日 Issues 和 PR 分析，社区关注点主要集中在以下几个方向：

1.  **Managed Agent 性能与并发 (Performance & Concurrency)**
    *   **趋势**：随着功能复杂度提升，多会话锁竞争和资源池管理成为瓶颈。
    *   **需求**：精细化锁粒度、Session 级别的负载均衡、以及更完善的死锁/超时保护机制（如 Issue #20962, #22284）。

2.  **会话管理与上下文恢复 (Session Management & Resilience)**
    *   **趋势**：长周期运行的稳定性至关重要。
    *   **需求**：上下文自动切换/交接、断点续接、以及跨会话/工作树的上下文保持（如 Issue #15545, #22026）。

3.  **桌面端与 TUI 体验 (Desktop & Interactive Experience)**
    *   **趋势**：Windows 原生支持是社区反馈最集中的体验优化点。
    *   **需求**：修复鼠标交互、剪贴板限制、以及 Web Shell 的图表渲染细节。

4.  **成本控制与使用透明度 (Cost Control & Transparency)**
    *   **趋势**：用户对 Token 消耗和运行时长的监控需求日益增长。
    *   **需求**：实时 Token 统计、本地估算 UI、以及计费数据的精确展示（如 PR #22149, #22348）。

## 6. 开发者关注点

1.  **CI/CD 稳定性**：Main CI 失败率依然较高，主要集中在 `Managed Agent gate` 和 `E2E Tests`，且存在大量 Flaky Tests。社区呼吁更稳定的自动化测试流程。
2.  **多语言/多平台适配**：Linux 和 Windows 平台的特定 Bug（如剪贴板、鼠标事件、Unicode 路径处理）是高频反馈点。
3.  **SDK 生态集成**：Java SDK 对 MCP (Model Context Protocol) 的支持，以及在进程内工具注册的能力，显示出向更广泛生态集成的趋势。
4.  **离线与本地化支持**：为了应对网络不稳定环境，桌面端的离线运行时支持是重要的基础设施改进。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

**DeepSeek TUI 社区动态日报 – 2026‑12‑25**  

---  

### 1️⃣ 今日速览  
- 过去 24 小时内 **无新 Release**，但社区活跃度高，19 条 PR 中有多项关键性能与可靠性修复陆续合并。  
- 重点聚焦在 **MCP 服务器可靠性**、**TUI 渲染性能** 与 **跨平台桥接（WeCom、Feishu、Dingtalk、Weixin）** 的硬化上，相关 Issue 与 PR 的讨论热度最高。  

---  

### 2️⃣ 版本发布  
> 本日暂无新版发布。  

---  

### 3️⃣ 社区热点 Issues（挑选 10 条）  

| # | 标题 / 关键标签 | 重要理由 | 社区反馈（评论/👍） | 链接 |
|---|----------------|----------|-------------------|------|
| 7917 | **MCP 服务器同名覆盖导致配置丢失**（bug, priority:p1） | 同名服务器被“静默”覆盖，导致环境变量、工具过滤器等配置失效，直接影响生产环境的可用性。 | 4 条评论 / 0 👍 | <https://github.com/codewhale-hq/Codewhale/issues/7917> |
| 7954 | **live context 百分比导致模型提前结束**（bug, model） | 进度条误导导致模型在未完成上下文时被强制截断，影响生成质量。 | 3 条评论 / 0 👍 | <https://github.com/codewhale-hq/Codewhale/issues/7954> |
| 7910 | **单个慢速 MCP 阻塞其它调用**（agent‑ready, priority:p2） | 单个 MCP 超时会让所有子代理及 `/mcp` 视图卡住，最大延迟 30 s，严重破坏并发使用体验。 | 1 条评论 / 0 👍 | <https://github.com/codewhale-hq/Codewhale/issues/7910> |
| 7905 | **大仓库搜索慢、超时丢失结果**（agent‑ready, priority:p1） | 对大型代码库的路径遍历和文件名搜索效率低，30 s 超时直接抛弃所有匹配，影响日常代码检索。 | 1 条评论 / 0 👍 | <https://github.com/codewhale-hq/Codewhale/issues/7905> |
| 7916 | **迁移运行时 Store 后自动化失活**（bug, reliability, priority:p2） | 运行时 Store 被替换后，已 adopt 的自动化调度不再触发且无法删除，导致任务丢失。 | 1 条评论 / 0 👍 | <https://github.com/codewhale-hq/Codewhale/issues/7916> |
| 7962 | **让 Decision Model 成为 Auto‑Review 守护**（feature request） | 提议把决策模型嵌入 Auto‑Review 流程，以统一风险评估与审查决策，提升安全合规性。 | 0 评论 / 0 👍 | <https://github.com/codewhale-hq/Codewhale/issues/7962> |
| 7961 | **ACP 配置只暴露活跃 Provider 的模型**（config, provider） | 自定义模型（如 llama‑swap）在标准 `configOptions` 中不可见，阻碍多模型管理。 | 0 评论 / 0 👍 | <https://github.com/codewhale-hq/Codewhale/issues/7961> |
| 7958 | **每次新会话出现 delegated store admission 失败**（bug, needs‑triage） | DACL 检查导致 OAuth 文件权限错误，所有新会话都会报错，影响跨用户使用场景。 | 0 评论 / 0 👍 | <https://github.com/codewhale-hq/Codewhale/issues/7958> |
| 7956 | **Compaction checkpoint 被当作用户消息**（bug, compaction） | 检查点摘要与真实用户输入同构，导致后续对话上下文混淆，影响模型推理的准确性。 | 0 评论 / 0 👍 | <https://github.com/codewhale-hq/Codewhale/issues/7956> |
| 7909 | **启动慢的 MCP 服务器每回合重启导致永不连接**（bug, priority:p1） | 服务器启动 >5 s 时被不断重启，导致工具链永远不可用，严重破坏交互流。 | 0 评论 / 0 👍 | <https://github.com/codewhale-hq/Codewhale/issues/7909> |

> **挑选原则**：围绕 **可靠性（MCP、运行时 Store）**、**性能（搜索、渲染）**、**模型行为** 与 **新功能需求** 四大热点，兼顾评论活跃度与业务影响度。  

---  

### 4️⃣ 重要 PR 进展（挑选 10 条）  

| # | 标题 / 关键标签 | 功能/修复概述 | 影响范围 | 链接 |
|---|----------------|--------------|----------|------|
| 7965 | **fix(wecom-bridge): gate unsupported msgtypes & 409 conflicts** | 对 WeCom 消息类型进行白名单过滤，防止不支持的 `msgtype` 进入；完善 409 冲突处理。 | WeCom 集成可靠性提升 | <https://github.com/codewhale-hq/Codewhale/pull/7965> |
| 7964 | **fix(feishu-bridge): gate non‑text replies & 409 conflicts** | 类似 WeCom，过滤 Feishu 非文本回复，增强 `/compact` 前置检查与冲突恢复。 | Feishu 集成硬化 | <https://github.com/codewhale-hq/Codewhale/pull/7964> |
| 7960 | **fix: share one diagnostics wait across all files edited by a tool call** | 将多文件编辑后的诊断等待合并为一次，避免因语言服务器逐文件轮询导致的 50 s 延迟。 | 编辑/工具链性能 | <https://github.com/codewhale-hq/Codewhale/pull/7960> |
| 7957 | **perf(tui-kit): wrap printable ASCII by slices** | 改进代码块换行逻辑，仅按字节切片而非 grapheme，显著提升宽度变化时的渲染速度。 | TUI 渲染流畅度 | <https://github.com/codewhale-hq/Codewhale/pull/7957> |
| 7955 | **fix(telegram-bridge): preserve terminal turn text & guard 409** | 保留终端输出的完整文本，防止 409 冲突导致信息丢失；增强 `/compact` 安全检查。 | Telegram 集成可靠性 | <https://github.com/codewhale-hq/Codewhale/pull/7955> |
| 7951 | **fix(dingtalk-bridge): guard idle /answer & preserve terminal status** | 防止在无活跃线程时误调用 `/answer`，并保留终端回合状态，提升钉钉交互的容错性。 | Dingtalk 集成稳健性 | <https://github.com/codewhale-hq/Codewhale/pull/7951> |
| 7963 | **fix(engine): return grep_files matches before timeout** | 为 `grep_files` 引入提前 5 s 的内部截止点，超时前返回已找到的匹配，避免全部丢失。 | 搜索功能可用性 | <https://github.com/codewhale-hq/Codewhale/pull/7963> |
| 7531 | **feat(engine): local multi‑whale runtime & Whale cards** | 支持本地多 specialist‑whale 实例并提供 UI 卡片展示，解除主进程对 credit 与阻塞调用的限制。 | 引擎扩展性 & 本地部署 | <https://github.com/codewhale-hq/Codewhale/pull/7531> |
| 7947 | **perf(tui): cache syntax highlighting & incremental transcript flattening** | 为 TUI 代码块引入 LRU 高亮缓存、增量展开 transcript，显著降低宽度变化时的重绘成本。 | TUI 性能大幅提升 | <https://github.com/codewhale-hq/Codewhale/pull/7947> |
| 7959 | **fix(compaction): checkpoint summary now marks authorship** | 在压缩检查点消息体中加入机器生成标记，防止与真实用户消息混淆。 | 对话上下文清晰度 | <https://github.com/codewhale-hq/Codewhale/pull/7959> |

> **挑选原则**：优先展示 **跨平台桥接硬化**、**TUI 渲染与编辑性能**、**搜索/诊断可靠性**、以及 **引擎多模型运行时** 等对用户日常使用影响最大的改动。  

---  

### 5️⃣ 功能需求趋势  

| 趋势 | 具体表现 | 说明 |
|------|----------|------|
| **MCP / 多模型可靠性** | 多条 Issue（7917、7910、7909、7916）聚焦服务器启动、配置覆盖、慢服务器阻塞等问题。 | 开发者在实际部署中频繁遇到 MCP 失效，亟需更健壮的连接与超时策略。 |
| **搜索与代码检索性能** | Issues 7905、7956、7958、7954 以及 PR 7963、7957、7947 等均围绕搜索、grep、代码高亮的响应时间。 | 大型 monorepo 与交互式 TUI 对实时搜索、语法高亮要求极高。 |
| **跨平台聊天桥接硬化** | 多个 PR（7965、7964、7955、7951、7952、7946 等）针对 WeCom、Feishu、Dingtalk、Weixin、Telegram 的消息过滤、冲突恢复、状态保持进行修复。 | 社区在企业环境中使用多种企业 IM，统一的可靠桥接是使用门槛。 |
| **模型决策与安全审查** | Issue 7962（Auto‑Review 决策模型）以及 compaction 相关的 Issue/PR 表明对 **模型生成内容的可追溯性与风险控制** 有强烈需求。 |
| **本地多‑Whale 运行时** | PR 7531 引入本地多 specialist‑whale，暗示社区希望在本地资源受限的环境下仍能使用多模型。 | 对离线/私有部署场景的关注度提升。 |

---  

### 6️⃣ 开发者关注点 & 痛点  

1. **MCP 服务器超时与配置丢失** – 同名覆盖、慢启动、单点卡顿导致整体系统不可用。  
2. **搜索/编辑的响应延迟** – 大仓库路径遍历、grep 超时、代码高亮重新渲染等导致交互卡顿。  
3. **跨平台桥接的容错不足** – 409 冲突、非文本消息、DACL 检查等问题在企业 IM 中频繁出现。  
4. **模型生成内容的可辨识性** – Compaction checkpoint 与用户消息混淆，影响审计与后处理。  
5. **本地部署与多模型管理** – 需要在离线或受限网络环境下灵活切换多个 specialist‑whale，避免信用/阻塞限制。  

**建议方向**：  
- 为 MCP 增加 **连接超时与回退策略**、**配置冲突检测**。  
- 引入 **增量搜索缓存** 与 **高亮 LRU**，降低宽度变化的渲染成本。  
- 在所有桥接实现中统一 **消息类型白名单 + 409 冲突幂等处理**。  
- 为 **机器生成的系统消息** 加入明确的元数据标记（如 `<!-- codewhale.compaction-checkpoint.v1 -->`），便于后端审计。  
- 完善 **本地 multi‑whale runtime** 的 UI 管理与资源监控，提供易用的切换入口。  

---  

> **结语**：过去一天，DeepSeek TUI 社区围绕 **可靠性、性能** 与 **跨平台兼容** 进行了一系列实质性改进。若您在使用过程中遇到上述痛点，欢迎直接在对应 Issue 中补充复现信息或在 PR 中提出改进建议，帮助项目快速迭代。  

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*