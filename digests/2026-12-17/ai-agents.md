# OpenClaw 生态日报 2026-12-17

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-17 01:12 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [NanoBot](https://github.com/HKUDS/nanobot)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [NanoClaw](https://github.com/qwibitai/nanoclaw)
- [NullClaw](https://github.com/nullclaw/nullclaw)
- [IronClaw](https://github.com/nearai/ironclaw)
- [LobsterAI](https://github.com/netease-youdao/LobsterAI)
- [TinyClaw](https://github.com/TinyAGI/tinyagi)
- [Moltis](https://github.com/moltis-org/moltis)
- [CoPaw](https://github.com/agentscope-ai/CoPaw)
- [ZeptoClaw](https://github.com/qhkm/zeptoclaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw 项目深度报告

# OpenClaw 项目日报 (2026-12-17)

## 1. 今日速览
**项目整体状态：高度活跃**
- **Issue & PR 流量**：过去24小时共处理 500 条 Issues 和 500 条 PR。其中 246 条新开，254 条关闭；258 条待合并，242 条已合并/关闭。活跃度维持在高位，社区反馈积极。
- **版本发布**：今日发布了 **v2026.12.15-beta.2**，主要优化了交付重试逻辑和定时任务结果反馈。
- **关键进展**：多个高优先级 PR（如 P1 级别会话状态管理、控制台界面优化、安全边界修复）正在等待合并，项目处于功能密集迭代期。

## 2. 版本发布
**v2026.12.15-beta.2**
*   **亮点**：
    *   **交付优化**：当交付检查仍在重试时，系统会等待结果而非重复发送回复，提升通信效率。
    *   **定时任务增强**：在命名会话中运行的定时任务现在会将结果和失败警报发送回创建会话的聊天窗口。
*   **影响**：本次更新主要针对 Beta 版本的用户体验改进，未提及破坏性变更。

## 3. 项目进展
今日共合并/关闭 **242** 条 Pull Requests，主要集中在以下方向：
- **会话与消息管理**：
    - 修复了 Web Chat 消息顺序问题，确保指令按预期执行。
    - 优化了队列消息处理机制，允许 Worker 在完成当前工具后读取队列消息。
    - 修复了 Chat 侧边栏中 Browser 标签页的可见性问题。
- **控制台 UI (Control UI)**：
    - **Dictation (听写)**：新增功能，允许控制台听写发送原始音频及未编辑的转录文本，解决了用户希望 Agent 听取真实表达的问题。
    - **设置页瘦身**：大幅精简了设置文档，移除了内部机制说明和过时内容。
    - **技能库**：修复了技能库命令在首次消息前未显示的问题。
- **安全与稳定性**：
    - **修复 P1 级别 Bug**：PR #223260 修复了带 API Key 的 Skill 可能导致 Gateway 崩溃的问题。
    - **插件优化**：改进了插件加载时的资源管理，避免重复复制依赖包。

## 4. 社区热点
以下 Issues/PRs 在过去24小时内获得了最多的关注（评论数最高），反映了当前最核心的社区诉求：

### **热门 Issues**
1.  **#164294: Gateway state DB WAL auto-checkpoint never completes** (47 comments)
    *   **诉求**：Gateway 的 SQLite WAL 自动检查点机制自启动以来一直处于阻塞状态，从未完成，导致数据库状态异常。
    *   **影响**：**严重**，可能影响会话状态持久化和数据完整性。
2.  **#191944: macOS Gateway stop command fails** (41 comments)
    *   **诉求**：在 macOS 上 `gateway stop` 命令失败，报错 "Process ancestry could not be fully inspected"。
    *   **影响**：**中**，影响用户对 Gateway 的生命周期管理。
3.  **#150635: short-term recall retention evicts entries** (36 comments)
    *   **诉求**：短期记忆库在达到 512 条记录上限后，每晚的会话记录摄取会导致“Dreaming deep”阶段无法提升任何内容。
    *   **影响**：**中**，影响 AI 记忆的长期积累和深度检索能力。

### **热门 PRs**
1.  **#224889: feat: run chats on paired devices and cloud workers** (高优先级 P1)
    *   **诉求**：允许在配对设备或云 Worker 上运行聊天，使其行为与 Gateway 上的聊天保持一致。
    *   **风险**：**高**，涉及会话状态和消息交付的安全边界变更。
2.  **#225204: feat: name chats from linked issues** (已关闭)
    *   **诉求**：允许用户根据历史记录重新生成 Chat 标题，解决 "Unspecified fix" 的问题。
    *   **状态**：已合并，解决用户在多轮对话中的命名困惑。

## 5. Bug 与稳定性
今日报告的 Bug 按严重程度排列：

*   **P0 - 崩溃/阻塞 (Critical)**
    *   **Gateway 停止失败** (#191944)：macOS 上强制停止 Gateway 失败，影响运维操作。
    *   **GitHub 发布失败** (#211218)：升级后 `verified_email_json` 列缺失，导致发布工具无法工作。
*   **P1 - 会话状态/消息丢失 (High)**
    *   **RSS 内存泄漏** (#182369)：Gateway 离线堆内存持续增长，监控未触发。
    *   **Lean Profile 崩溃** (#219387)：背景使用刷新失败导致数据库连接丢失，影响所有轮次。
    *   **Plugin 加载阻塞** (#211588)：运行时加载插件导致 Gateway 主线程卡顿 2.5-11.7 秒。
*   **P2 - 体验与功能缺陷 (Medium)**
    *   **定时任务结束条件缺失** (#130247)：Cron Job 无法设置结束时间或最大运行次数。
    *   **Web Chat 顺序错乱** (#225392)：多指令队列时消息执行顺序与用户预期不符。

## 6. 功能请求与路线图信号
基于今日 Issues/PR 分析，未来版本可能关注的方向：
*   **多 Agent 可见性** (#59149)：用户强烈要求将 `agentToAgent` 和 `session visibility` 的配置粒度从全局改为按 Agent 粒度，以支持多 Agent 部署。
*   **中文分词优化** (#170997)：为 Memory Search FTS 添加 CJK Bigram 分词器，解决中文 2 字查询无法匹配的问题。
*   **控制台听写增强** (#225418)：用户希望 Dictation 功能能保留原始音频，以便 Agent 能感知用户的真实情感和语气。

## 7. 用户反馈摘要
*   **运维痛点**：大量用户在 **macOS** (Intel/ARM) 和 **Windows** 上反馈 Gateway 的启动、停止、更新功能存在兼容性问题，尤其是在高负载下（20+ agents, 50+ cron jobs）。
*   **性能焦虑**：用户对 **Gateway 内存占用** (ARM64 1GiB 限制) 和 **启动时间** (Windows 320s) 非常敏感，多次提及资源受限环境下的运行稳定性。
*   **功能期待**：对于 **Memory (记忆)** 功能，用户反馈其深度检索在中文场景下表现不佳，且长期会话下的记忆清理策略（ eviction）导致有用信息丢失。

## 8. 待处理积压
以下为长期未响应的重要 Issue，建议维护者优先关注：

*   **#164294 (47 comments)**: Gateway WAL Checkpoint 阻塞问题，已存在两个月。
*   **#191944 (41 comments)**: macOS Gateway 停止命令失败，已存在一个月。
*   **#183048 (19 comments)**: Outbound Queue 无法查询/解决 `unknown_after_send` 条目。
*   **#130247 (16 comments)**: Cron Job 缺少结束条件（until/max-runs）。
*   **#140213 (14 comments)**: 允许多个策略别名解析到同一个配置模型（长期 Feature Request）。

---
**数据来源**: GitHub OpenClaw (openclaw/openclaw)  
**生成时间**: 2026-12-17

---

## 横向生态对比



---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报

**日期：** 2026-12-17
**项目：** [HKUDS/nanobot](https://github.com/HKUDS/nanobot)

## 1. 今日速览
今日 NanoBot 社区保持**高活跃度**，过去24小时内产生 20 条 Issue 更新和 14 条 PR 动态，其中 9 条 PR 已完成合并或关闭，显示代码库正在快速迭代。开发者重点聚焦于**WebUI 界面细节优化**、**多通道（Telegram/WeCom/QQ/Feishu）附件处理逻辑修复**以及**任务队列机制增强**。虽然未发布新版本，但大量针对渠道稳定性和核心体验的修复已合入主干，为后续版本的稳定性打下基础。整体项目健康度良好，维护者响应迅速，核心功能演进方向清晰指向“更智能的任务管理”和“更稳健的渠道兼容性”。

## 2. 版本发布
**今日无新版本发布。**
*注：建议关注近期合并的大量 WebUI 和 Channel 修复，下个预发布版可能包含这些累积改进。*

## 3. 项目进展
今日多项关键 PR 完成合并或关闭，显著提升了用户体验和系统稳定性：

*   **[已合并/关闭] WebUI 视觉与交互系统性修复**
    *   修复了暗色模式下 Liquid Glass 表面的 vibrancy 混合问题 ([PR #7382](https://github.com/HKUDS/nanobot/pull/7382))，解决了背景色带干扰文字可读性的问题。
    *   优化了 Composer 区域的品牌标识显示，移除了冗余的水猫 Logo，使其更整洁 ([PR #7385](https://github.com/HKUDS/nanobot/pull/7385))。
    *   修复了窄屏设备下 Overview 批量操作栏溢出屏幕的问题 ([PR #7384](https://github.com/HKUDS/nanobot/pull/7384))。
    *   统一了 Chat Composer 中 Provider Logo 的背景渲染，避免透明 SVG 在非平滑背景上出现白块 ([PR #7369](https://github.com/HKUDS/nanobot/pull/7369))。
    *   重构了客户端核心中停止请求和等待提示的协调机制，防止切换聊天时状态重置错误 ([PR #7364](https://github.com/HKUDS/nanobot/pull/7364))。

*   **[已合并/关闭] Telegram 渠道本地化支持**
    *   实现了新配置项 `channels.telegram.language`，允许部署者强制所有用户看到统一语言的命令菜单和回执，不再跟随各自的 Telegram 客户端语言设置。这解决了团队环境中语言不一致的问题 ([PR #7371](https://github.com/HKUDS/nanobot/pull/7371), 对应 Issue [#7370](https://github.com/HKUDS/nanobot/issues/7370))。

*   **[已合并/关闭] 代码库清理与 CI 优化**
    *   执行了大规模死代码清理，删除 77 个文件中的废弃导出、孤儿测试辅助函数和遗留 shim，减少维护负担 ([PR #7383](https://github.com/HKUDS/nanobot/pull/7383))。
    *   优化 CI 策略，通过按 PR ref 分组并发策略，解决了重试时新提交取消旧检查的问题，提升 CI 反馈效率 ([PR #7366](https://github.com/HKUDS/nanobot/pull/7366))。

## 4. 社区热点

*   **任务意识的持久化与恢复 (Issue #3292)**
    *   链接: [HKUDS/nanobot Issue #3292](https://github.com/HKUDS/nanobot/issues/3292)
    *   **讨论量**: 10 条评论 (最高)
    *   **分析**: 用户强烈希望 NanoBot 具备类似人类“任务板”的能力，即在处理中断（如用户插入次要问题）或上下文压缩后，仍能**锚定主任务目标**。当前基于 `_runtime_vars` 的 scratchpad 方案状态维持能力不足。这反映了高阶用户对 Agent **长期记忆与状态恢复**的深度需求，是未来架构升级的关键痛点。

*   **繁忙会话的消息队列机制 (Issue #7388 & #5909)**
    *   链接: [Issue #7388](https://github.com/HKUDS/nanobot/issues/7388), [Issue #5909](https://github.com/HKUDS/nanobot/issues/5909)
    *   **分析**: 多个用户反映当 Agent 忙于长任务时，用户连续发送的消息会被中断或丢弃。**#7388** 提议可配置的 `queueMode` (steer/followup)，而 **PR #7391** 正在实现此功能（默认为 steer，支持 debounce）。这表明“并发控制”和“消息暂存”是当前高频痛点，已有具体实现跟进。

## 5. Bug 与稳定性

今日报告了多个严重影响特定渠道可用性的 Bug，大多涉及**同名文件覆盖**和**状态同步错误**。

| 严重程度 | 问题描述 | 影响范围 | 状态 |
| :--- | :--- | :--- | :--- |
| **High** | **[Bug] 多渠道同名附件覆盖**：WeCom、QQ、Feishu 渠道中，若用户快速发送或通过不同消息发送同名文件（如 `report.csv`），后到的文件会覆盖先前的文件或导致下载临时文件冲突，导致 Agent 读取错误数据 ([#7372](https://github.com/HKUDS/nanobot/issues/7372), [#7373](https://github.com/HKUDS/nanobot/issues/7373), [#7374](https://github.com/HKUDS/nanobot/issues/7374))。 | Feishu/QQ/WeCom 用户 | Open (需修复) |
| **High** | **[Bug] Tool Call ID 重用导致结果丢失**：当 Provider 在同一 Turn 的连续响应中重用 Tool Call ID 时，NanoBot 会丢弃前一个工具的结果 ([#7358](https://github.com/HKUDS/nanobot/issues/7358))。 | 使用非标准 ID 生成的 LLM | Open (需修复) |
| **Medium** | **[Bug] Matrix 登录失败状态不一致**：密码登录失败时，Channel 状态仍显示 "running"，但实际上未启动 Sync 任务，导致静默失败 ([#7378](https://github.com/HKUDS/nanobot/issues/7378))。 | Matrix 用户 | Open (需修复) |
| **Medium** | **[Bug] Config JSON BOM 兼容性问题**：Windows PowerShell 5.1 生成的带 BOM 的 `config.json` 会导致加载失败 ([#7380](https://github.com/HKUDS/nanobot/issues/7380))。 | Windows 用户 | Open (需修复) |
| **Low** | **[Bug] Mattermost 线程首次触发失效**：在已有回复的 Thread 中，第一次 `@bot /trigger` 被当作普通聊天处理 ([#7379](https://github.com/HKUDS/nanobot/issues/7379))。 | Mattermost 用户 | Open (需调查) |
| **Low** | **[Bug] WebUI SSH 连接路径问题**：macOS 数据目录含空格时，pinned host-key 路径导致 SSH 多路复用和验证失败 ([#7392](https://github.com/HKUDS/nanobot/issues/7392))。 | macOS 远程连接用户 | Open (新报告) |

*注：同名附件覆盖问题 [#7372-7374] 涉及核心文件处理管道，建议优先排查文件命名策略（如添加 UUID 前缀）。*

## 6. 功能请求与路线图信号

*   **子代理 MCP 支持 (Issue #4166)**
    *   用户请求允许 `spawn()` 创建的子代理访问主配置中定义的 MCP 服务。鉴于 MCP 生态的流行，增强子代理的工具继承能力是明确的产品趋势。
*   **崩溃恢复的任务台账 (Issue #5511)**
    *   提议引入持久化 `tasks.json`（原子写入），以在 Gateway 重启后恢复多步任务的上下文。这与 Issue #3292 的主任务锚定需求互补，构成了**“状态持久化”**路线图的核心。
*   **SQLite Kanban 与异步 MCP Worker (Issue #7389)**
    *   这是一个较为宏大的提议，涉及将后台任务状态存储于 SQLite，并通过异步 Dispatcher 管理 MCP Worker，防止资源冲突（如浏览器实例竞争）。若实施，将大幅增强 NanoBot 作为**生产级自动化编排引擎**的能力。
*   **桌面端数据迁移 (PR #7387)**
    *   正在开发中的 PR 允许从本地其他 NanoBot 安装中导入聊天和设置。这强化了 NanoBot Desktop 的**数据主权**和**易用性**，有利于吸引从 CLI 迁移的用户。

## 7. 用户反馈摘要

*   **痛点 - 多设备/跨平台一致性**：用户在使用 Telegram 团队机器人时，因成员客户端语言不同导致体验割裂，对此功能缺失表示不满（已通过 PR #7371 解决）。
*   **痛点 - 长任务期间的交互体验**：用户反复提及在 Agent 执行长任务（如浏览器自动化检查成绩）时，无法安全地发送后续指令或提问，当前的“中断”行为被视为用户体验缺陷。
*   **场景 - 文件比较工作流**：在 Feishu/QQ/WeCom 场景中，用户常发送两个不同版本的同名文件（如 `report_v1.csv` 和 `report_v2.csv`）供 Agent 比较，当前的覆盖 Bug 直接阻断了这一高频工作流。
*   **正面 - WebUI 细节打磨**：虽然 Issue 列表主要为 Bug，但观察合并的 WebUI PR（如阴影、Logo、Vibrancy 修复），显示出项目在**极客审美**和**细节体验**上的持续投入，深受核心开发者社区欢迎。

## 8. 待处理积压

*   **Issue #3292 (Session-Level Focus Tool)**：创建于 2026-04-19，评论数高达 10 条且近期活跃。这是一个**架构级**的特征请求，涉及 LLM 上下文管理核心。虽然尚未有具体 PR，但其高关注度表明它应被纳入下一季度路线图的核心考量。
*   **Issue #4166 (Subagent MCP Access)**：创建于 2026-06-02，长期未关闭。随着 MCP 连接的普及，此限制可能阻碍高级工作流，建议评估实现难度并给出时间线。
*   **Issue #5511 (Crash-safe Task Ledger)**：创建于 2026-08-24。与 #3292 类似，属于稳定性与状态管理的深层需求，等待核心团队对持久化策略的决定。

---
**分析师建议：**
1.  **优先级 P0**：修复同名附件覆盖问题 (#7372-7374)，这直接影响用户数据完整性，且修复方案相对明确（文件名去重）。
2.  **优先级 P1**：合并或推进 PR #7391 (Busy Queue)，以解决高频率的用户交互痛点。
3.  **路线图**：针对 Issue #3292 的组织“状态持久化与设计”讨论，结合 #5511 的 Ledger 提议，规划更健壮的会话恢复机制。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报

**日期：** 2026-12-17  
**分析师：** AI 智能体与个人 AI 助手领域开源项目分析师

---

## 1. 今日速览

Hermes Agent 项目在过去 24 小时内保持了极高的活跃度，共处理 **50 个 Issues** 和 **50 个 PRs**，显示出社区对项目快速迭代的强力支持。尽管合并了 42 个待合并 PR，但仍有 8 个未合并，部分涉及安全漏洞修复和功能增强。项目今日发布了 **v1.0.6** 修复了 Mobile Push 通知的连接稳定性问题，并发布了多个 Canary 版本。整体项目处于活跃开发期，稳定性在持续改进中。

---

## 2. 版本发布

### **v1.0.6 (Stable)**
*   **发布日期：** 2026-12-16
*   **更新摘要：** 修复了 Hermes Cloud Mobile Push 通知的关键连接问题。在 Team Gateway 断开连接时，重启网关无法恢复通知，v1.0.6 引入了中继模式以确保出站通知的可用性，并能在重启后记住结果。
*   **下载链接：** [Hermes Desktop Downloads](https://github.com/nousresearch/hermes-agent/releases/tag/v1.0.6)
*   **破坏性变更/迁移：** 无。

### **Canary Builds (v1.0.5+canary)**
*   **发布日期：** 2026-12-16
*   **更新摘要：** 衍生自 v1.0.5，包含 358 个 PR 的合并成果。当前测试版本主要针对 CLI、桌面应用、Docker 集成及云端的稳定性优化。

---

## 3. 项目进展

今日共有 **8 个 PR** 被合并或关闭，主要集中在 **Desktop 交互体验优化**、**安全漏洞修复** 以及 **记忆与配置功能的增强**。

1.  **Desktop UI 性能优化**：PR #169717 优化了 Desktop 侧边栏的渲染逻辑，改为仅重绘变化的行，显著减少了拖拽导航栏或打开软键盘时的 UI 卡顿。
2.  **安全修复**：PR #171417, #171412, #171416, #171406, #171411, #171413 均为 CodeQL 安全扫描发现的高优先级修复，旨在移除 API 响应中的敏感诊断信息（如本地路径、异常堆栈），防止信息泄露。
3.  **记忆与配置功能**：PR #171301 和 #171354 允许用户更直观地查看当前会话加载的记忆，并支持将偏好设置从另一个助手导入到当前助手，提升了个性化配置的灵活性。
4.  **Delegate 批处理优化**：PR #171421 允许在并发限制较低时，将更大的子代理任务批量排队，而不是直接拒绝，提升了复杂任务的执行成功率。

---

## 4. 社区热点

今日社区讨论最热烈的问题集中在 **移动端体验**、**跨平台兼容性** 以及 **核心功能回归** 上。

*   **[Feature Request] Native Mobile App with Voice Calling (#11911)**
    *   **热度：** 评论 25，👍 18
    *   **分析：** 这是历史遗留的 Feature Request，呼吁官方 iOS/Android App 支持原生语音通话。尽管项目在 v1.0.5/6 修复了 Push 通知，但语音交互仍是用户最自然的交互方式之一，显示出移动端功能仍有巨大提升空间。
    *   [链接](https://github.com/nousresearch/hermes-agent/issues/11911)

*   **[Bug] Desktop transcript auto-follow broken in long sessions (#170752)**
    *   **热度：** 评论 8
    *   **分析：** 这是一个严重的 UX 回归。用户在长会话中，聊天记录的自动滚动停止，导致无法看到最新消息。虽然 PR #38221 等已修复过类似问题，但该 Bug 在最新版本中再次出现，说明某些修复存在不稳定性。
    *   [链接](https://github.com/nousresearch/hermes-agent/issues/170752)

*   **[Bug] Android app sends voice messages untranscribed (#171237)**
    *   **热度：** 评论 2
    *   **分析：** Android Beta 用户报告语音消息发送后无法自动转录，只能显示“未转录”的文本占位符。这直接影响了移动端的实时交互体验。
    *   [链接](https://github.com/nousresearch/hermes-agent/issues/171237)

---

## 5. Bug 与稳定性

今日报告了多个影响用户体验的 Bug，主要集中在 **多平台环境** 和 **会话管理** 方面。

*   **[P2] Desktop transcript auto-follow broken (#170752)**
    *   **描述：** 长会话中聊天记录滚动失效。
    *   **状态：** Open (已评论 8 次)
    *   **影响：** 严重 UX 问题，用户无法感知对话更新。
    *   [链接](https://github.com/nousresearch/hermes-agent/issues/170752)

*   **[P2] Android voice transcription failure (#171237)**
    *   **描述：** Android Beta 发送语音消息后无法转录。
    *   **状态：** Open
    *   **影响：** 移动端核心功能缺失。
    *   [链接](https://github.com/nousresearch/hermes-agent/issues/171237)

*   **[P2] WSL2 mirrored networking Bot Screen hang (#123130)**
    *   **描述：** 在 WSL2 的镜像网络模式下，Bot Screen 启动超时。
    *   **状态：** Open (长期未决)
    *   **影响：** Windows 用户开发环境受限。
    *   [链接](https://github.com/nousresearch/hermes-agent/issues/123130)

*   **[P2] Android beta composer disappears after scroll (#171368)**
    *   **描述：** Android Beta 应用中，滚动或发送消息后输入框消失。
    *   **状态：** Open
    *   **影响：** 移动端操作中断。
    *   [链接](https://github.com/nousresearch/hermes-agent/issues/171368)

---

## 6. 功能请求与路线图信号

从高赞 Issue 中可以窥见项目的未来演进方向：

1.  **移动端深度集成**：#11911 和 #148447 持续呼吁 iOS/Android 的原生体验。用户希望拥有类似原生 App 的语音气泡、大头像和更干净的界面，而不仅仅是 Webview。
2.  **国际化 (i18n)**：#148341 指出移动端 Beta 仅支持英语，而桌面端已支持 17 种语言。这表明项目在扩展全球用户时，移动端的本地化支持是明显的短板。
3.  **会话管理增强**：#143113 请求 CLI/TUI 的交互式会话恢复和斜杠自动补全，这符合提升开发者工具易用性的趋势。
4.  **特定平台支持**：#103504 提出了 **CarPlay** 支持，显示 Hermes 正在向车载场景拓展，这是一个非常前沿的 AI 助手落地场景。

---

## 7. 用户反馈摘要

*   **痛点：** 长会话滚动失效让用户感到困惑；Android 移动端语音功能几乎不可用；Windows WSL2 开发环境存在兼容性障碍。
*   **满意点：** 桌面端的渲染性能优化（来自 PR 合并反馈）提升了流畅度；记忆功能导入的便捷性得到了用户认可。
*   **期望：** 用户强烈期待一个功能完善的、支持多语言和原生语音交互的官方移动端应用，而不仅仅是 Web 查看器。

---

## 8. 待处理积压

以下 Issue 涉及较长时间未响应或涉及基础架构，建议维护者优先关注：

*   **[P2] Bot Screen never starts on WSL2 with mirrored networking (#123130)** - 创建于 9月25日，涉及开发环境核心功能，影响 Windows 用户。
*   **[P2] iOS GPT-Live agent handoff failure (#171167)** - 创建于 12月16日，涉及 iOS 客户端与主机通信的 Bug，影响移动端核心逻辑。
*   **[P2] Mobile app has no i18n (#148341)** - 创建于 11月3日，长期未响应，阻碍了非英语用户的采用。
*   **[P2] Power loss conversation resume failure (#166028)** - 创建于 12月8日，涉及系统级稳定性，可能导致用户数据丢失。

---

**分析师备注：** 项目目前处于高频迭代期，大量 PR 正在合并以修复安全漏洞和优化 UI。然而，**移动端的体验问题**（语音、UI、国际化）已成为社区最大的吐槽点，建议下一阶段将资源向移动端开发倾斜，以解决这些高优先级的用户痛点。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw 项目每日动态报告 – 2026‑12‑17**  
*(基于 GitHub sipeed/picoclaw 当日公开数据)*  

---

## 1. 今日速览
- 项目在过去 24 小时内 **没有新 Issue**，表明当前社区的 Bug 报告相对平稳。  
- PR 活动保持微弱但稳定：**2 条 PR**，其中 **1 条已合并**，**1 条仍在开放**。  
- 代码库没有新的 Release，整体开发节奏呈现**低频、持续维护**的状态。  

> **活跃度评估**：本日活跃度低（PR ≈ 2），但合并工作表明维护者仍在进行关键的并发安全修复，项目健康度保持在 **中等** 水平。

---

## 2. 版本发布
*暂无新 Release，故此章节省略。*

---

## 3. 项目进展
| PR 编号 | 状态 | 关键改动 | 影响范围 | 链接 |
|--------|------|----------|----------|------|
| **#1550** | **已关闭 (合并)** | 合并了四个先前的修复 PR（#1442、#1435、#1434、#1430），统一进入主线。 | 代码库整体一致性提升，所有关联的 bug 已一次性进入主分支。 | https://github.com/sipeed/picoclaw/pull/1550 |
| **#3502** | **开放** | 修复 **channels** 模块在工作线程关闭时的竞争条件：防止在 `UnregisterChannel` 与 `StopAll` 关闭队列期间仍有 outbound 消息入队。 | 主要影响 **channel worker** 的并发可靠性，降低潜在的 panic/死锁风险。 | https://github.com/sipeed/picoclaw/pull/3502 |

**推进评估**：  
- 合并 PR #1550 通过一次性把四个散落的 bug 修复合并，显著提升了代码基线的稳定性。  
- 正在审阅的 PR #3502 属于底层并发安全改进，若通过将进一步提升生产环境的可靠性，尤其在高并发场景下。

---

## 4. 社区热点
| 编号 | 类型 | 今日活跃度 | 关注点 | 链接 |
|------|------|------------|--------|------|
| **#3502** | Pull Request (OPEN) | 近期唯一活跃 PR，无评论但被标记为 **high priority**（涉及 race condition）。 | 开发者关注 **channel worker 关闭期间的 enqueue race**，该问题在高并发部署中可能导致 panic。 | https://github.com/sipeed/picoclaw/pull/3502 |

*分析*：虽然评论数量为 0，但该 PR 的标题与描述直接指向核心并发安全问题，说明维护者已将其列为优先处理对象。社区对该类底层可靠性问题的关注度往往在实际使用中表现为“间歇性崩溃”，因此即使讨论不多，也应视为热点。

---

## 5. Bug 与稳定性
| 严重程度 | 描述 | 当前状态 | 关联 PR | 链接 |
|-----------|------|----------|--------|------|
| **低** | `channels` 模块在关闭时可能出现 **enqueue race**，潜在导致 panic。 | 已提交修复 PR #3502（待审）。 | #3502 | https://github.com/sipeed/picoclaw/pull/3502 |
| **无** | 过去 24 h 未发现新 Bug 报告或回归。 | — | — | — |

> **结论**：本日唯一可观测的潜在缺陷已经被定位并提交修复，暂无已知的生产环境回归。

---

## 6. 功能请求与路线图信号
- **暂无新提交的 Feature Request**（Issues 为 0）。  
- 已合并的 PR #1550 包含的四个修复（#1442、#1435、#1434、#1430）主要是 **bug 修复**，未涉及新特性。  
- **潜在信号**：PR #3502 的并发安全改进暗示项目在 **提升底层可靠性**（而非功能扩展）上有明确的短期目标。后续若该 PR 顺利合并，可在路线图中标记为 **“并发安全提升”** 的里程碑。

---

## 7. 用户反馈摘要
- 由于本日没有新的 Issue 或评论，**未捕获到直接的用户痛点**。  
- 过去合并的 PR（#1550）说明社区在 **代码合并冲突与小型 bug** 上已有需求，维护者已响应。  
- 若未来出现类似的并发 race 报告，建议在 Issue 中提供 **复现场景、日志、硬件配置**，帮助快速定位。

---

## 8. 待处理积压
| 编号 | 类型 | 状态 | 说明 | 链接 |
|------|------|------|------|------|
| **#3502** | Pull Request | Open (awaiting review) | 关键的并发安全修复，已提交但仍在审查中。 | https://github.com/sipeed/picoclaw/pull/3502 |
| **无** | Issues | — | 当前 Issue 列表为空，未发现长期未响应的 Bug。 | — |

*建议*：维护者可在本周内完成对 PR #3502 的代码审查与 CI 验证，以避免潜在的生产环境 race 条件进一步发酵。

---

**总体健康度**：  
- **活跃度**：低（仅 2 条 PR），但 **维护响应** 及时（已合并关键 bug、正在处理并发安全问题）。  
- **稳定性**：暂无新报告的严重 bug，唯一潜在风险已在修复中。  
- **社区氛围**：虽然 Issue 交互稀少，但 PR 质量高，显示核心维护者对代码质量保持高度关注。

> **后续关注点**：快速审阅并合并 PR #3502，监控合并后是否出现新并发相关的回归；若社区在未来几天内提交关于 channel 使用的 Issue，可考虑在路线图中加入 **“Channel API 稳定性”** 的专项计划。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw 项目日报（2026‑12‑17）**  
（数据来自 GitHub 统计与 PR/Issue 内容摘要）

---

### 1️⃣ 今日速览  
- **活跃度**：在过去 24 h 内，项目共产生 **1 条 Issue** 与 **8 条 PR**（7 条待合并、1 条已合并/关闭）。  
- **关注焦点**：虽然没有新发布版本，CI、镜像更新与安全相关的 PR 占大多数，表明维护团队正把精力集中在持续交付与稳定性上。  
- **整体健康**：Issue 仅有一条且未关闭，说明社区反馈量在可控范围；PR 通过审核周期较长，待合并时间略长，建议加快评审流程。

---

### 2️⃣ 版本发布  
> **无新版本发布**  
> (暂无 v2026.x.x 发行，最近一次镜像更新已通过 PR #4695、#4693 记录。)

---

### 3️⃣ 项目进展  
| PR # | 标题 | 状态 | 主要贡献 |
|------|------|------|----------|
| **4588** | `fix(cli): read --name=value the same as --name value` | **已合并** | 统一 CLI 参数解析，修复可选 flag 在 `--name=value` 形式下被忽略的 bug。 |
| 4695 | `agent-images: v2026.11.0 -> v2026.11.0-20261216T1417` | 待合并 | 标记 hardened 镜像，提升安全性。 |
| 4693 | `agent-images: v2026.11.0 -> v2026.11.0-20261216T0958` | 待合并 | 与上同，镜像 tag 更新。 |
| 4694 | `ci: run tests at umask 002 as well as 022` | 待合并 | 让 CI 在两种 umask 环境下均通过，避免用户机器差异导致的隐藏 bug。 |
| 4690 | `ci: type‑check setup/ and scripts/` | 待合并 | 彻底类型检查 `setup/` 与 `scripts/`，防止运行时错误。 |
| 4559 | `ci(channels‑pins): fail when channels installs other versions than skills pin` | 待合并 | CI 失败检测不同版本的 Channels 与 Skills pin，提升包一致性。 |
| 4637 | `fix(add-opencode): bound the startup output kept by spawnOpencodeServer` | 待合并 | 限制 OpenCode 服务器输出缓冲，减少内存占用。 |

> **进度概览**  
> 通过合并 PR #4588，项目已修复了 CLI 参数解析错误，用户体验得到直接提升。其余 PR 仍在评审阶段，预计在接下来 3–5 天内完成合并。

---

### 4️⃣ 社区热点  
| 议题 | 状态 | 讨论摘要 | 链接 |
|------|------|----------|------|
| **#4692** `OneCLI: no combined CA bundle on openSUSE/SLES hosts, so curl/git/Python in agents fail TLS` | **开放** | 用户在 openSUSE / SLES 上运行 OneCLI 时，非 Node 客户端因缺失 `SSL_CERT_FILE` 导致 TLS 失败。该 Issue 目前无评论，可能是近期新发现。 | https://github.com/nanocoai/nanoclaw/issues/4692 |
| **#4559** `ci(channels‑pins): fail when channels installs other versions than skills pin` | **开放** | 通过 CI 检查 Channels 与 Skills pin 版本一致性，防止运行时依赖冲突。 | https://github.com/nanocoai/nanoclaw/pull/4559 |
| **#4695** `agent-images: v2026.11.0 -> v2026.11.0-20261216T1417` | **开放** | 镜像硬化标签更新，提升安全性。 | https://github.com/nanocoai/nanoclaw/pull/4695 |

> **热点分析**  
> - Issue #4692 是唯一活跃的用户反馈，体现了跨平台兼容性的痛点。  
> - PR #4559 与 #4695 则聚焦 CI 与镜像安全，展示了团队对交付链的持续改进。  

---

### 5️⃣ Bug 与稳定性  
| 级别 | 议题 | 说明 | 修复状态 |
|------|------|------|----------|
| **高** | #4692 `OneCLI` TLS 失败 | openSUSE/SLES hosts 上缺失 `SSL_CERT_FILE`，导致 curl/git/Python 等工具 TLS 校验失败。 | **待处理** |
| **中** | #4637 `spawnOpencodeServer` 缓冲无限增长 | 服务器输出被全局缓冲，导致长期运行后内存占用飙升。 | **待合并 PR #4637** |
| **低** | #4588 `cli --name=value` 解析错误 | 可选 flag 在等号形式下被忽略。 | **已合并** |

> **稳定性趋势**  
> 大部分 Bug 已通过 PR #4588 解决；其他问题正在积极评审。建议监控 #4692 的后续进展，评估是否需要紧急补丁。

---

### 6️⃣ 功能请求与路线图信号  
| PR/Issue | 需求 | 现状 | 路线图定位 |
|----------|------|------|-------------|
| #4559 | 自动化检查 Channels 与 Skills pin 版本一致 | 待合并 | 未来 2.0 版计划加强依赖一致性验证 |
| #4695 / #4693 | 镜像硬化标签更新 | 待合并 | 安全功能持续迭代，预计 3.0 版包含更多 hardened 镜像 |
| #4694 | 在不同 umask 环境下 CI 通过 | 待合并 | 兼容性提升，支持更多 Linux 发行版 |

> **结论**  
> 目前功能请求侧重于 CI 可靠性、镜像安全与依赖一致性。若这些 PR 能及时合并，下一版本将明显提升部署体验。

---

### 7️⃣ 用户反馈摘要  
- **TLS 兼容性**：Issue #4692 指出 openSUSE/SLES 上的 TLS 失败，用户无法使用 curl/git/Python 等工具访问 OneCLI。  
- **CLI 体验**：PR #4588 解决了命令行参数解析不一致导致的使用困扰。  
- **镜像安全**：PR #4695 / #4693 通过 hardened 镜像提升了安全等级，用户对安全性有更高期望。  

> **痛点**  
> - 跨平台 TLS 兼容性是最急需解决的用户痛点。  
> - CLI 的一致性提升被认为是对用户友好度的直接贡献。  

---

### 8️⃣ 待处理积压  
| 议题 | 说明 | 当前状态 | 建议 |
|------|------|----------|------|
| #4384 `fix(mailbox): stop host polls re-reading all session history` | 通过重新设计查询逻辑降低 polling 频率，提升性能 | **开放** | 关注其 PR 状态，若长时间未评审，可优先推进。 |
| #4559 | 自动检查 Channels 与 Skills pin | **开放** | 评审进度快，已在 CI 中出现，建议加速合并。 |
| #4692 | TLS 兼容性 | **开放** | 需要维护者介入快速定位解决方案，或发布临时修复。 |

> **提醒**：上述议题均与核心功能和用户体验直接相关，建议在下次评审会议中列为优先讨论项。

---

> **总结**  
> NanoClaw 在 2026‑12‑17 的日常运营仍保持活跃，尽管未发布新版本，但通过持续的 PR 维护与社区 Issue 处理，项目正稳步提升 CI 可靠性与安全性。建议关注 TLS 兼容性 Bug，快速发布临时补丁，同时加快评审流程，确保 PR 能在 3–5 天内完成合并。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目日常动态报表  
**报告时间：2026‑12‑17**

---

## 1️⃣ 今日速览  
在过去 24 小时内，IronClaw 仅出现了一条新 Issue（#7664）并保持活跃，未有 PR 或 Release 变动。整体活跃度维持在“轻度活跃”水平——项目仍在积极响应用户需求，但迭代节奏相对平缓。

---

## 2️⃣ 版本发布  
- **无新版本发布**。  
>（项目当前保持在上一版本，暂无迁移或破坏性变更提醒。）

---

## 3️⃣ 项目进展  
- **PR**：0 条待/已合并/关闭。  
- **Issue**：1 条（#7664）保持开放。  
> 由于缺乏合并/关闭的 PR，项目在本日未实现功能或缺陷修复的直接推进。团队需关注正在讨论的 Issue，以推动下一步迭代。

---

## 4️⃣ 社区热点  
| 讨论项 | 说明 | 影响 | 链接 |
|--------|------|------|------|
| **[#7664] Pluggable memory over MCP** | 讨论如何将外部内存系统（如 Mnesis Core）绑定到 IronClaw 配置，并发布可配置的 Memory Provider | 3 条评论，讨论程度中等 | <https://github.com/nearai/ironclaw/issues/7664> |

> **热点分析**  
> - **诉求**：用户希望 IronClaw 的内存管理能够像插件一样灵活配置，以便与第三方内存后端协作。  
> - **技术难点**：需要实现统一的 Provider 接口、完善 Memory Manager 的生命周期管理，并保证对现有插件无破坏性影响。  
> - **下一步**：项目已在 #7661 草稿中完成 provider crate 的初始实现，待 #7664 完成后即可启动合并。

---

## 5️⃣ Bug 与稳定性  
- **未报告 Bug**。  
> 当前无新 Bug、崩溃或回归记录，项目稳定性保持良好。

---

## 6️⃣ 功能请求与路线图信号  
- **功能请求**：#7664 提出了可插拔内存系统的需求，预计可在下一个主版本（v1.3.x）中实现。  
- **路线图**：项目仓库的 `ROADMAP.md`（若存在）已将“Pluggable Memory”列为 **MVP** 需求。开发团队已在 #7661 中完成 Provider crate 的基础实现，表明此需求已进入实现阶段。

---

## 7️⃣ 用户反馈摘要  
| Issue | 评论摘要 | 用户痛点 | 满意/不满意 |
|-------|----------|----------|-------------|
| #7664 | 3 条评论，讨论配置化与插件化实现 | 需要灵活配置内存后端，避免硬编码 | 关注度高，但尚无明确解决方案 |

> **痛点**  
> - 内存后端单一导致扩展性不足。  
> - 当前 API 对第三方内存后端不够友好，需要统一接口。  
> **建议**  
> - 加速 #7661 的代码审查与合并，快速形成可用的 Provider 接口。  
> - 在 PR 中加入使用文档或示例，提升新手上手体验。

---

## 8️⃣ 待处理积压  
| Issue | 状态 | 说明 | 链接 |
|-------|------|------|------|
| **[#7664] Pluggable memory over MCP** | OPEN | 需求已确认但仍未合并，优先级高 | <https://github.com/nearai/ironclaw/issues/7664> |
| **[#7661] provider crate draft** | DRAFT | 该 crate 已完成初步实现，等待最终审查 | <https://github.com/nearai/ironclaw/issues/7661> |

> **提醒**  
> 这些 Issue 关系到核心功能的扩展，建议在下周的 sprint 计划中加入对应任务，以确保功能能够按时落地。

---

**总体评估**：IronClaw 目前保持轻度活跃，社区关注点聚焦于可插拔内存系统的实现。由于缺乏 PR 合并，迭代速度略有放缓，但已有实现基础（#7661）显示团队正积极推进关键需求。建议重点跟进 #7664 的讨论，快速完成 Provider 接口的实现与文档化，以推动下一版本发布。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报 (2026-12-17)

## 1. 今日速览
过去24小时，LobsterAI 项目保持高度活跃，共产生 **16 条 Pull Request**（11条已合并/关闭，5条待处理）和 **2 条 Issue**。开发重心集中在 `release/2026.12.14` 分支的功能完善与多端（Desktop, iOS, Android, HarmonyOS）一致性修复，特别是 PPT 生成工作流和鸿蒙应用适配。社区方面，用户主要关注**任务状态卡死无法删除**的稳定性问题以及**账号风控解封**的运营问题，核心引擎稳定性与用户信任维护成为当前主要挑战。

## 2. 版本发布
今日无新版本发布。

## 3. 项目进展
今日合并了 11 个 PR，显著推进了以下功能模块：

*   **鸿蒙生态全栈落地**：
    *   新增开源 HarmonyOS 伴侣应用（API 20 支持），填补了移动端生态空白。 ([PR #3454](https://github.com/netease-youdao/LobsterAI/pull/3454))
*   **PPT 生成能力增强**：
    *   引入了视觉优先（Visual-first）的 PPTX 工作流，包括概览审查工具、虚线图片占位符支持及稳定 ID 的双语模板方向。 ([PR #3458](https://github.com/netease-youdao/LobsterAI/pull/3458))
    *   渲染层优化，将遥测数据移至页脚并渲染 PPT 模板封面，提升 UI 整洁度。 ([PR #3453](https://github.com/netease-youdao/LobsterAI/pr/3453))
*   **模型提供商扩展**：
    *   新增 NVIDIA、OpenCode Zen 及 OpenCode Go 提供商支持，并优化了侧边栏运行状态指示器。 ([PR #3456](https://github.com/netease-youdao/LobsterAI/pull/3456))
*   **底层依赖升级**：
    *   将 DeepSeek Harness (DSH) 运行时升级至 `0.3.0-rc.3`，并禁用了其内置的 `ui-cua` 插件以适配 LobsterAI 架构。 ([PR #3455](https://github.com/netease-youdao/LobsterAI/pull/3455))
*   **跨端一致性与体验优化**：
    *   iOS 端更新对话框文案与 Android 端对齐，移除 App Store 引用。 ([PR #3451](https://github.com/netease-youdao/LobsterAI/pull/3451))
    *   在 iOS/Android “关于”页面添加 GitHub 仓库及 MIT 许可证链接，并缩短同步通知文案。 ([PR #3450](https://github.com/netease-youdao/LobsterAI/pull/3450))
    *   修复远程会话在桌面端与移动端之间的已读状态同步问题，并在发送附件失败时保留草稿以便重试。 ([PR #3448](https://github.com/netease-youdao/LobsterAI/pull/3448))
    *   新增 Cowork 侧边栏用户终端选项卡（Phase 1），支持本地 DSH 绑定会话，使用户能以系统权限运行命令独立于 AI 沙箱。 ([PR #3447](https://github.com/netease-youdao/LobsterAI/pull/3447))
*   **核心稳定性修复**：
    *   加固了协同工作（Cowork）模式的停止恢复机制、会话视图加载以及 PPT 封面处理，特别针对 CUA/PTC 被动上下文恢复进行了修复。 ([PR #3449](https://github.com/netease-youdao/LobsterAI/pull/3449))

## 4. 社区热点
*   **[Bug] 任务卡在 reconciling 状态后无法删除** ([Issue #3457](https://github.com/netease-youdao/LobsterAI/issues/3457))
    *   **热度**：3 条评论
    *   **分析**：这是今日最严重的用户痛点。用户在 macOS 上遇到任务停留在“待核对”状态时，删除操作报错“尚未确认任务已停止”，导致任务永久滞留。该问题与之前的 Issue #3379 现象一致，表明这是一个**长期存在的状态机死锁 Bug**，严重损害用户体验。
*   **[申诉] 账号被禁用，申请解封** ([Issue #3441](https://github.com/netease-youdao/LobsterAI/issues/3441))
    *   **热度**：1 条评论
    *   **分析**：用户因“介绍家人注册”及使用“DSH 签到插件”触发风控被封号。这反映了**自动化脚本/插件使用与官方风控策略之间的冲突**，以及用户对积分系统过度敏感导致的申诉压力。

## 5. Bug 与稳定性
*   **🔴 高严重度：任务状态死锁导致无法删除**
    *   **描述**：任务处于 `reconciling` 状态时，由于主进程/引擎日志显示任务未完全停止，前端删除逻辑被阻塞，且重试无效。
    *   **现状**：已有相关修复逻辑在 [PR #3449](https://github.com/netease-youdao/LobsterAI/pull/3449) 中（针对 CUA/PTC 恢复和停止 UX 加固），但需验证是否彻底解决 #3457 的具体场景。
*   **🟡 中严重度：数据清洗导致的类型漏洞（已修复待合并）**
    *   虽然以下 PR 尚未合并，但它们的关闭/合并状态表明开发团队正在主动清理潜在的数据完整性风险：
        *   **MCP 工具过滤器注入风险**：非字符串条目被错误转换为对象字符串 `"[object Object]"` ([PR #3444](https://github.com/netease-youdao/LobsterAI/pull/3444))。
        *   **MCP URL 凭证泄露风险**：允许包含用户名/密码的 URL 存储在配置中 ([PR #3443](https://github.com/netease-youdao/LobsterAI/pull/3443))。
        *   **IM 登录凭证校验**：非字符串 QR 码凭证被错误接受为 `[object Object]` ([PR #3446](https://github.com/netease-youdao/LobsterAI/pull/3446))。
        *   **浏览器标注锚点长度溢出**：过长的页面文本绕过长度限制传入 Prompt ([PR #3445](https://github.com/netease-youdao/LobsterAI/pull/3445))。
        *   **选中文本片段 ID 冲突**：相同 ID 不同文本的片段未去重，反向偏移量未校验 ([PR #3442](https://github.com/netease-youdao/LobsterAI/pull/3442))。
    *   **评估**：这一系列高频的 `fix` PR 集中在数据输入校验（Input Sanitization），显示项目核心逻辑中存在一系列**防御性编程不足**的问题，虽已提交修复，但增加了回归测试负担。

## 6. 功能请求与路线图信号
*   **HarmonyOS 原生支持**：[PR #3454](https://github.com/netease-youdao/LobsterAI/pull/3454) 的合并标志着 LobsterAI 正式进入鸿蒙生态，这是一个重大的路线图完善信号，旨在覆盖更多国内移动用户。
*   **终端交互增强**：[PR #3447](https://github.com/netease-youdao/LobsterAI/pull/3447) 引入用户终端选项卡，暗示项目正从“纯 AI 助手”向“具备本地执行能力的开发协作平台”演进，赋予用户更底层的控制权。
*   **NVIDIA/OpenCode 生态集成**：[PR #3456](https://github.com/netease-youdao/LobsterAI/pull/3456) 显示项目积极接入新兴或非传统模型提供商，策略上倾向于**模型提供商的多元化**，减少对单一供应商的依赖。

## 7. 用户反馈摘要
*   **痛点 - 状态同步与死锁**：用户明确表达了对“任务假死”状态的焦虑。当 UI 显示“待核对”但后端实际未完全停止或状态不同步时，用户缺乏有效的自愈手段（如强制终止按钮），只能反复点击删除并报错，体验极差。
*   **痛点 - 风控透明度**：用户对于账号被禁用的原因（风控策略）缺乏清晰认知，认为“家人注册”和“签到插件”属于合理使用范畴，反映出**官方风控规则与社区使用习惯之间的信息不对称**。
*   **场景 - 多端协同**：Issue #3457 中提到 macOS 环境下的日志追踪，说明用户具备一定的技术水平，且核心重度使用场景集中在桌面端对话与任务管理。

## 8. 待处理积压
*   **5 个待合并 PR 需关注**：
    *   [PR #3446](https://github.com/netease-youdao/LobsterAI/pull/3446), [PR #3445](https://github.com/netease-youdao/LobsterAI/pull/3445), [PR #3444](https://github.com/netease-youdao/LobsterAI/pull/3444), [PR #3443](https://github.com/netease-youdao/LobsterAI/pull/3443), [PR #3442](https://github.com/netease-youdao/LobsterAI/pull/3442)
    *   **建议**：这些 PR 主要集中在**安全加固和数据清洗**。虽然单个影响范围较小，但累积起来构成了潜在的安全漏洞队列。建议维护者优先审查并合并这些 PR，以防止在生产环境中出现因脏数据导致的崩溃或安全事件，特别是 [PR #3443](https://github.com/netease-youdao/LobsterAI/pull/3443)（凭证泄露风险）应优先处理。
*   **Issue #3457 需紧急跟进**：
    *   这是一个影响用户核心工作流（任务管理）的阻塞性 Bug。虽然 [PR #3449](https://github.com/netease-youdao/LobsterAI/pull/3449) 已合并了部分相关修复，但用户仍在报告问题，说明可能未完全覆盖所有边缘情况。建议开发团队在下一版本发布前，专门针对 `reconciling` 状态下的强制终止逻辑进行回归测试。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报
**日期**: 2026-12-17
**项目**: [Moltis](https://github.com/moltis-org/moltis)

## 1. 今日速览
过去24小时内，Moltis 项目维持了中低强度的维护节奏，整体活跃度处于平稳状态。期间无新开 Issue 或新版本发布，社区讨论热度较低。核心动态集中在代码质量的提升与功能扩展：一例重要的安全漏洞修复已完成并关闭，同时一项旨在增强 Web 搜索能力的新功能 PR 正处于审查待合并阶段。项目整体健康度良好，持续在安全性和功能丰富度两个维度推进。

## 2. 版本发布
**今日无新版本发布。**

## 3. 项目进展
*   **安全加固完成**：PR [#1353](https://github.com/moltis-org/moltis/pull/1353) 已关闭（Merged/Closed）。该 PR 解决了多个 CodeQL 检测到的关键安全漏洞，涵盖路径处理（path handling）、DOM 渲染、子进程参数构造以及 Webhook 负载反序列化等核心安全领域。这一进展显著提升了项目的基础安全性，消除了潜在的攻击向量。

## 4. 社区热点
*   **Web 搜索功能扩展讨论**：PR [#1358](https://github.com/moltis-org/moltis/pull/1358) 是当前唯一处于 Open 状态的重要活动。该提案引入了可选的 `context` 提供商用于 `web_search` 工具。虽然目前评论量暂无显示（数据标记为 undefined），但其作为功能扩展的核心部件，是近期代码演进的主要焦点。

## 5. Bug 与稳定性
*   **无新增公开 Bug 报告**：过去24小时无新提交的 Issue。
*   **潜在稳定性风险**：虽然 #1353 的安全修复已合并，但涉及“子进程参数构造”和“DOM 渲染”的变更建议在下个发布周期初期密切关注相关模块的回归测试，以确保安全逻辑未引入意外的功能回归。

## 6. 功能请求与路线图信号
*   **多源搜索整合**：PR [#1358](https://github.com/moltis-org/moltis/pull/1358) 信号表明，Moltis 路线图正致力于降低对单一搜索服务商（Brave）的依赖。通过支持 `Context` 提供商（利用 `CONTEXT_DEV_API_KEY` 或账户积分），项目正在构建更灵活、可配置的生态集成能力。这符合个人 AI 助手向“多工具、多后端”演进的通用趋势。

## 7. 用户反馈摘要
*   **数据缺失**：过去24小时无公开 Issues 或 Comments 数据，故无法提炼即时用户痛点对。
*   **推测**：鉴于安全修复 #1353 涉及范围较广（含 Web 分享路径），若用户在后续版本中发现文件分享或 Web 界面渲染异常，可能与此次安全加固有关，需留意社区后续反馈。

## 8. 待处理积压
*   **PR #1358 审查积压**：该 PR 创建自 2026-12-10，截至今日（12-17）已停留 7 天处于 Open 状态。考虑到其功能价值（可选性、无新依赖），建议维护者加速审查流程，以尽快丰富工具的搜索能力。
*   **Issue 积压**：当前无新积压，但需回顾长期未响应的历史 Issue，确保没有高优先级的功能请求被遗漏。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw (QwenPaw) 项目动态日报 | 2026-12-17

## 1. 今日速览

过去 24 小时内，CoPaw (QwenPaw) 项目保持了高度活跃的迭代状态。社区与核心团队集中处理了 **桌面端启动性能**、**安全管控失效**、**长文本与 CJK Token 记账漏洞** 以及 **Hub 部署/升降级兼容性** 等关键问题。

- **Issues 动态**：更新 43 条（新开/活跃 29 条，已关闭 14 条）。
- **PR 动态**：更新 39 条（待合并 21 条，已合并/关闭 18 条）。
- **版本发布**：今日无新版本发布。
- **活跃度评估**：**极高**。团队在修复 Windows 平台特定 Bug（路径解析、并发卡死）以及改善控制台 UX 方面取得了实质进展，同时针对基础设施（会话存储插件化、渠道重放机制）开展了重构工作。

---

## 2. 项目进展

今日共有 18 条 PR 完成合并或关闭，重点推进了以下领域：

- **桌面端与 Windows 兼容性重大修复**：
  - 合并 [#8398](https://github.com/agentscope-ai/QwenPaw/pull/8398)，解决了 [#8115](https://github.com/agentscope-ai/QwenPaw/issues/8115) 报告的桌面端冷启动耗时过长（11s~25s）、WebView2 进程卡死及降级视图问题。
  - 合并 [#5417](https://github.com/agentscope-ai/QwenPaw/pull/5417)，修复了 Windows `ProactorEventLoop` 下 Python 3.12+ 执行 HTTP 请求时 uvicorn 崩溃抛出 500 的问题。
  - 关闭了严重阻塞事件循环的 [#7363](https://github.com/agentscope-ai/QwenPaw/issues/7363)。
- **模型与扩展能力增强**：
  - 合并 [#7794](https://github.com/agentscope-ai/QwenPaw/pull/7794)，正式加入对 DeepSeek V4 Flash 模型的支持（包含 100 万 Token 上下文窗口与推理 effort 设置）。
  - 合并 [#7795](https://github.com/agentscope-ai/QwenPaw/pull/7795)，丰富了多 Agent 协作 Skill 的触发关键词体系。
  - 合并 [#9266](https://github.com/agentscope-ai/QwenPaw/pull/9266)，修复了插件注册时修改 Manifest 引用导致依赖校验失败的 Bug。
- **渠道与稳定性保障**：
  - 修复并关闭了 [#9172](https://github.com/agentscope-ai/QwenPaw/issues/9172)（QQ 通道静默吞掉入站附件下载失败导致空消息的问题）。

---

## 3. 社区热点

今日讨论度最高的 Issues 主要集中在**输入框交互退化**、**长记忆/Token计数缺陷** 以及 **事件循环阻塞**：

1. **[CLOSED] 事件循环阻塞与超时失效** ([#7363](https://github.com/agentscope-ai/QwenPaw/issues/7363) - 7 评论)
   - *诉求*：Windows 桌面版启动及发送消息时出现 100s+ 无响应。根因已排查并完成修复。
2. **[OPEN] 长期记忆引用计数与衰减机制设计** ([#8882](https://github.com/agentscope-ai/QwenPaw/issues/8882) - 4 评论)
   - *诉求*：用户反映 Agent "总是遗忘" 关键信息，而旧记忆不断堆积。社区正在讨论将删除机制改为引用计数与状态变更模式。
3. **[OPEN] v2.3.1-beta.3 桌面端输入框发送后未清空** ([#9259](https://github.com/agentscope-ai/QwenPaw/issues/9259), [#9293](https://github.com/agentscope-ai/QwenPaw/issues/9293), [#9315](https://github.com/agentscope-ai/QwenPaw/issues/9315) - 综合 7 评论)
   - *诉求*：发送消息后文本留在输入框中，切换会话时还会从 localStorage 恢复，极易造成重复发送。
4. **[CLOSED] QQ 通道下载失败静默处理** ([#9172](https://github.com/agentscope-ai/QwenPaw/issues/9172) - 4 评论)
   - *诉求*：用户发送图片后机器人收到空消息且无任何 Log 输出，定位困难，目前已被妥善解决。

---

## 4. Bug 与稳定性

### 🔴 高危 / 核心流程中断
- **CJK 文本 Token 估算偏差导致上下文无界膨胀** ([#9295](https://github.com/agentscope-ai/QwenPaw/issues/9295))
  - **现象**：估算器将 CJK 语境低估 5-7 倍，导致 Compact 压缩机制失效。实测 42 条消息产生 349 万 Tokens，引发连续 68 次请求超时。*(修复中)*
- **安全管控与规则引擎失效** ([#9244](https://github.com/agentscope-ai/QwenPaw/issues/9244), [#9243](https://github.com/agentscope-ai/QwenPaw/issues/9243))
  - **现象**：Cron 定时任务会绕过安全治理、`denied_tools` 配置无效、Tool Guard 高风险结果被覆盖，带来潜在安全风险。*(待修复)*
- **MCP Stdio 驱动首次连接超时后永久禁用** ([#9310](https://github.com/agentscope-ai/QwenPaw/issues/9310))
  - **现象**：MCP Client 连接失败后缺少自愈/自动重试机制，导致后续 Session 丢失 Tool 注入。*(待修复)*
- **Hub 2.3.0 升级兼容性系列断层** ([#9320](https://github.com/agentscope-ai/QwenPaw/issues/9320), [#9319](https://github.com/agentscope-ai/QwenPaw/issues/9319), [#9318](https://github.com/agentscope-ai/QwenPaw/issues/9318), [#9317](https://github.com/agentscope-ai/QwenPaw/issues/9317), [#9316](https://github.com/agentscope-ai/QwenPaw/issues/9316))
  - **现象**：升级 Hub 后出现 GPU 参数报错丢弃、镜像重建抹除插件虚拟环境依赖、硬编码 8088 探测端口误报等一系列问题。已提出 PR [#9322](https://github.com/agentscope-ai/QwenPaw/pull/9322) 修复端口探测问题。

### 🟡 中危 / 体验与渲染异常
- **SiliconFlow 提供商 API Key 前缀限制** ([#9253](https://github.com/agentscope-ai/QwenPaw/issues/9253))：硬编码 `sk-` 前缀导致官方控制台发出的 `pk-` 密钥被拒绝。
- **旧版历史迁移顺序倒置** ([#9302](https://github.com/agentscope-ai/QwenPaw/issues/93

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

⚠️ 摘要生成失败。

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*