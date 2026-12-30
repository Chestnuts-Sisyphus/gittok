# OpenClaw 生态日报 2026-12-30

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-30 01:00 UTC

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

# OpenClaw 项目日报
**日期**：2026-12-30  
**分析师**：AI 智能体与个人 AI 助手领域开源项目分析师

---

## 1. 今日速览

OpenClaw 项目在过去 24 小时内保持了极高的活跃度，共处理 **500 条 Issues**（新增/活跃 273 条，已关闭 227 条）和 **500 条 Pull Requests**（待合并 305 条，已合并/关闭 195 条）。社区贡献者数量达到 **69 人**，今日发布了 **v2026.12.23** 版本，包含 209 次提交和 183 个 PR。整体项目健康度良好，高频的版本迭代显示出团队对功能迭代和问题修复的快速响应能力，但在长会话性能、数据库锁机制及跨平台兼容性方面仍存在用户反馈集中的挑战。

---

## 2. 版本发布

### 📦 v2026.12.23 (openclaw 2026.12.23)

*   **发布概览**：209 commits · 183 pull requests · 69 contributors
*   **更新内容**：本次发布包含了大量 Gateway 稳定性改进、Agent 认证流程优化以及跨平台（macOS/Windows/iOS/Android）的 UI/UX 修复。涉及的知识库、Slack 适配器、媒体处理等插件均有更新。
*   **破坏性变更与迁移注意事项**：
    *   **Auth Provider 变更**：部分模型路由（如 OpenAI）在升级后可能因官方路由冲突导致不可用（Issue #218342）。
    *   **配置文件**：`meta.migrations.utilityModelSeparation` 标记可能导致旧版 Gateway 启动失败（Issue #152252）。
    *   **数据库锁**：Gateway 进程中的 SQLite 文件锁管理方式变更，可能影响文件链接检查和会话读取（PR #235020）。
*   **链接**：[Release Notes](https://docs.openclaw.ai/releases/20...) | [GitHub Release](https://github.com/openclaw/openclaw/releases/tag/v2026.12.23)

---

## 3. 项目进展

今日通过合并/关闭的 PR 共 **195 条**，主要集中在修复边缘情况和提升用户体验：

*   **跨平台与 UI 优化**：
    *   **iOS/Android**：修复了 iOS 新建聊天时默认 Agent 限制的问题（PR #235073），解决了 Android 实时对话选择聊天和保存记录的 Bug（Issue #183304）。
    *   **macOS**：修复了 macOS app Reload 后缓存失效导致无法加载模板的问题（Issue #228040），以及更新修复在 APFS 卷重编号后的路径错误（Issue #197910）。
    *   **Web UI**：优化了日志源显示、自动化保存逻辑以及插件元数据展示（PR #235932, #235829, #235288）。
*   **Gateway 稳定性**：
    *   修复了 CLI 更新在 Gateway 锁死时的失败问题（PR #235925）。
    *   优化了 Knowledge 插件对旧版会话游标的兼容性（PR #217570）。
*   **执行与安全**：
    *   改进了命令执行的沙箱和锁机制，确保命令审批后在执行期间保持有效（PR #235939, #235917）。
    *   修复了依赖库 `minimatch` 的版本升级（PR #235936）。

---

## 4. 社区热点

今日讨论最活跃的 Issue 反映了用户在 **长会话性能** 和 **更新流程** 上的核心痛点：

1.  **#185111 [P1] 大会话上下文读取导致性能严重下降**
    *   **热度**：47 评论
    *   **摘要**：Telegram 会话保留超过 23 万条消息时，`session context snapshot read` 操作耗时 19-25 秒，严重影响用户体验。
    *   **分析**：这是高频使用场景下的典型性能瓶颈，涉及会话快照和上下文限制的实现逻辑。

2.  **#200224 [P0] Beta 更新拒绝旧配置导致心跳功能失效**
    *   **热度**：22 评论
    *   **摘要**：从 Stable 升级到 2026.11.5 Beta 时，若保留已禁用的 `agents.defaults.heartbeat` 配置，会导致心跳功能无法启用。
    *   **分析**：涉及配置迁移和向后兼容性，属于潜在的发布阻断问题。

3.  **#130257 & #130247 [P2/P2] 任务记账与 Cron 任务设计缺陷**
    *   **热度**：22 评论
    *   **摘要**： delegated ACP 运行的 token 消耗无法归因到父任务，且 Cron 任务缺乏结束条件（`--until` / `--max-runs`），导致状态无法清理。
    *   **分析**：反映了调度器架构设计上的缺陷，长期积压可能影响资源管理。

---

## 5. Bug 与稳定性

今日报告的 Bug 按严重程度排序：

*   **🚨 P0 - Release Blockers / Crashes**：
    *   **#152252**：配置写入导致旧版 Gateway 崩溃（Exit 78）。
    *   **#164800**：Managed update 在 Doctor 执行后卡住（2026.9.7 -> 2026.9.8）。
    *   **#222571**：除 Live Interactive 外的所有会话准入失败（MCP 认证错误）。
    *   **#173204**：Control UI "Add agent" 永久旋转，RPC 无法送达。
*   **⚠️ P1 - High Impact / Friction**：
    *   **#185111**：大日志文件导致上下文读取超时。
    *   **#156571**：Model-catalog worker 泄露磁盘空间（1-3 GB/min）。
    *   **#228040**：macOS app 更新后缓存失效，无法加载页面。
*   **🛡️ P2 - Medium Impact / Regression**：
    *   **#213334**：Windows 更新所有权检测失败。
    *   **#208720**：Windows 普通聊天本地准备耗时过长（>153s）。
    *   **#159799**：字节限制导致历史记录滑动窗口错位，破坏本地前缀缓存。
*   **Fix 状态**：部分 P0/P1 Bug 已有对应的 Fix PR（如 #235020, #235925, #235073），但仍有部分核心 Bug（如 #185111）尚无 PR。

---

## 6. 功能请求与路线图信号

*   **Voice Call 语言设置 (#164965)**：用户希望为经典语音通话添加多语言支持，目前 Classic Call 总是强制使用 en-US。
*   **Outbound Policy Enforcement (#56349)**：用户请求提供不可绕过的发送前策略执行边界，以统一处理消息验证。
*   **iOS/macOS 个人身份选项 (#162164)**：寻求在不改变 Shared Owner 权限的前提下，支持个人身份的 Opt-in 功能。
*   **Timeout Preferences (#233847)**：用户希望在浏览器和原生 App 中统一设置超时时间，提升跨平台体验。

---

## 7. 用户反馈摘要

*   **性能焦虑**：大量用户反馈在处理长对话历史（>10k 条消息）时，Gateway 响应变慢，SQLite 查询成为瓶颈，建议优化索引或分片机制。
*   **更新体验**：Windows 和 macOS 用户在更新后频繁遇到 "Importing module script failed" 或 "Update repair failed" 错误，提示缓存清理机制需加强。
*   **配置迁移**：从 Stable 升级到 Beta 版本时，配置文件的自动迁移逻辑（如 Heartbeat、Utility Models）存在断裂，导致功能异常。
*   **跨平台一致性**：iOS/Android 的会话绑定逻辑不一致，导致用户在移动端使用语音功能时历史记录错乱。

---

## 8. 待处理积压

以下 Issue 和 PR 长期未响应或等待维护者决策，需优先关注：

*   **积压 Issues**：
    *   **#164965**：Voice Call 多语言功能（自 10月4日 创建，13 评论）。
    *   **#130257**：Delegated ACP Token 计费归属（自 8月26日 创建，22 评论）。
    *   **#206332**：Auth Profile Candidate 轮换逻辑缺陷（自 11月27日 创建，5 评论）。
*   **待审核 PRs**：
    *   **#235020**：Gateway SQLite 锁机制修复（高风险，等待作者）。
    *   **#234745**：限制子 Agent 启动数量（功能请求，等待作者）。
    *   **#235193**：Knowledge Scribes 功能（新功能，等待作者）。

---
**报告生成时间**：2026-12-30  
**数据来源**：OpenClaw GitHub Repository

---

## 横向生态对比



---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报
**日期**: 2026-12-30  
**分析师**: AI 智能体与个人 AI 助手领域开源项目分析师

---

## 1. 今日速览
过去24小时内，NanoBot 项目保持**高活跃度**，共处理 **49 条 Issues**（关闭 31 条，新开/活跃 18 条）和 **280 条 PR**（合并/关闭 240 条，待合并 40 条）。项目健康度极佳，**无新版本发布**，但开发重心集中在 **WebUI 体验优化** 和 **内存管理修复**。核心团队对用户反馈响应迅速，大量 PR 在创建当天即被合并，显示出极高的开发效率和问题解决能力。

---

## 2. 版本发布
*无新版本发布。*

---

## 3. 项目进展
今日项目主要在 **WebUI 交互体验** 和 **系统稳定性** 上取得显著进展。

*   **WebUI 体验大幅升级**：核心贡献者 chengyongru 提交了 **14 个 PR**，全面优化了桌面端和移动端的 UI/UX。主要改进包括：
    *   **交互优化**：解决了搜索匹配滚动、移动端标题栏操作、流式文本排版、长文本粘贴提示等问题。
    *   **视觉修复**：消除了流式输出时的视觉模糊，优化了时间轴图表的配色与标签，修复了主题切换下的字体缩放问题。
    *   **安全性增强**：新增了“释放主机访问”等高危设置的操作确认弹窗，防止误触。
*   **内存管理关键修复**：修复了会话历史压缩与追加操作之间的并发竞争条件，防止在会话转录超过模型输入预算时出现 `ArchiveError` 导致会话“卡死”的问题。

---

## 4. 社区热点
### 📢 热门 Issue
1.  **#7084 - 上下文泄漏问题 (Closed)**
    *   **热度**: 9 评论
    *   **分析**: 这是一个严重的回归问题。自 v0.5.0 升级以来，Agent 在不同频道/聊天中会错误地引用其他会话的上下文。此 Issue 已被关闭，表明问题已得到修复。

2.  **#2493 - LangSmith 集成失效 (Open)**
    *   **热度**: 7 评论
    *   **分析**: 用户反馈随着最新更新移除了 `litellm_provider.py`，LangChain 集成失效。这是一个典型的依赖变动导致的破坏性变更，需要维护者关注集成兼容性。

### 🚀 热门 PR
*   **chengyongru 的 WebUI 改进系列**：
    *   **#7704**: 添加安全设置确认（防止误开主机权限）。
    *   **#7736**: 修复自动化日历重复运行显示，改进时区选择器。
    *   **#7710**: 统一话题钉选状态，防止话题消失。
    *   **#7703**: 保持远程主机身份在视图间的可见性。

---

## 5. Bug 与稳定性
今日修复的 Bug 涉及 WebUI 渲染、内存存储和核心逻辑。

| 严重程度 | 标题 | 状态 | 关键词 |
| :--- | :--- | :--- | :--- |
| **P1** | **会话转录压缩导致会话卡死** (#7544, #7657) | **已修复** | ArchiveError, Input Budget, Memory Store Lock |
| **P1** | **上下文泄漏** (#7084) | **已修复** | Cross-channel context leakage, v0.5.0 regression |
| **P2** | **WebUI 文字/附件重复显示** (#7694) | **已修复** | WebUI, Duplicate messages, Attachments |
| **P2** | **WebUI 搜索跳转错位** (#7754) | **已修复** | Search matches, Markdown rendering |
| **P2** | **Idle 压缩重试机制缺陷** (#7621) | **已修复** | Backoff, Idle scan, Broken preset |
| **P3** | **Exec 安全拦截误杀 URL** (#7474) | **Open** | DNS Proxy, URL safety guard |
| **P3** | **Telegram 打字指示器错位** (#7476) | **Open** | Message thread ID, Typing indicator |

*   **关键修复详情**: #7657 修复了 `compact_history()` 缺少 `_append_lock` 的问题，解决了并发场景下可能丢失历史记录的隐患。

---

## 6. 功能请求与路线图信号
从 Issues 和 PR 中可以看出，项目的下一步规划集中在 **移动端体验**、**安全性** 和 **WebUI 交互细节** 上。

*   **WebUI 交互与移动端适配 (PR #7729, #7713)**:
    *   用户反馈移动端体验尚可提升，PR 正在优化点击区域、导航结构和标题栏交互。
*   **UI/UX 细节完善 (PR #7726, #7725)**:
    *   用户关注长文本粘贴体验、搜索时的文本选择流畅度以及 Token 使用图表的可读性。
*   **功能开关请求 (Issue #7699)**:
    *   用户提出希望为 UI 功能和 API 访问添加全局的 ON/OFF 开关，以便在无需修改代码的情况下快速切换某些功能。

---

## 7. 用户反馈摘要
*   **痛点 1: 升级后的行为不一致**。用户在从 v0.4.2 升级到 v0.5.0 后，发现 Agent 的记忆出现“串房”现象，这是一个严重的功能性回归，直接影响了多会话管理的可靠性。
*   **痛点 2: WebUI 交互挫败感**。用户在长对话或移动端操作时，遇到了搜索跳转错乱、消息重复、按钮太小难以点击等问题。这些看似是 UI 细节，但直接降低了操作效率。
*   **痛点 3: 集成兼容性**。随着 `litellm_provider.py` 的移除，LangSmith 等外部工具链的集成出现断层，用户希望维护者提供迁移指南或替代方案。

---

## 8. 待处理积压
以下是建议维护者关注的长期或高优先级 Issue：

*   **#7618 - Invalid UTF-8 导致 Dream 历史不可读**:
    *   **状态**: Open
    *   **建议**: 这是一个数据损坏问题。如果 `history.jsonl` 包含非法字节，会导致整个历史记录不可用。建议添加数据校验机制或自动修复脚本。
*   **#240 - SimpleX Chat 渠道支持**:
    *   **状态**: Open (Stale)
    *   **建议**: 这是一个较老的功能请求，用户仍在跟进。如果团队暂无计划支持 SimpleX，建议将其标记为 `wontfix` 或明确排除在路线图外，以减少社区噪音。
*   **#7474 - Exec 工具 URL 拦截问题**:
    *   **状态**: Open
    *   **建议**: 在使用代理的网络环境下，Exec 工具的安全拦截机制过于严格，导致合法的 URL 被拒绝。需要调整安全策略以适应复杂的网络环境。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目日报
**日期：** 2026-12-30  
**分析周期：** 过去 24 小时

---

## 1. 今日速览
Hermes Agent 项目在过去 24 小时内保持了极高的活跃度，共处理了 **100 条** 开源贡献（50 Issues + 50 PRs）。项目整体健康度良好，虽然 Windows 平台的文件工具稳定性问题引发了大量讨论，但核心功能（如桌面 TUI、网关集成、模型支持）的改进也在同步推进。今日发布的 Canary 版本（v1.1.2）修复了部分关键问题，显示出维护者对发布节奏的把控。**活跃度评分：高。**

---

## 2. 版本发布
**Hermes Agent v1.1.2 (Canary Build)**
*   **发布日期：** 2026-12-29
*   **版本号：** `canary.20261229T064713Z-v1.1.2`
*   **更新摘要：** 此次 Canary 版本主要针对 Windows 平台的文件读写权限控制进行了修复，解决了文件版本检查机制在特定时间戳下的误判问题，同时优化了桌面端的部分交互体验。
*   **破坏性变更：** 无已知破坏性变更。
*   **迁移注意事项：** 建议使用 Windows 平台且涉及文件操作的 Agent 用户尽快更新，以避免 `write_file` 功能在会话中途失效。

---

## 3. 项目进展
今日社区主要关注桌面端体验优化与网关稳定性修复。

*   **桌面端交互增强：**
    *   **PR #177740:** 实现了在新建聊天框中直接选择/创建项目的高级模式，极大简化了多项目管理的操作路径。
    *   **PR #177714:** 引入了“自然语言控制设置”功能，用户可以直接询问 Hermes 调整配置，Agent 会在回复中提供真实的开关或链接，提升了工具的易用性。
*   **网关与消息处理：**
    *   **PR #179026:** 修复了 WhatsApp 桥接器在响应中泄露 `X-Powered-By: Express` 头部的问题，提升了隐私安全性。
    *   **PR #150834:** 修复了本地会话在插件注入时因会话过早关闭而失败的问题，增强了多插件协作的稳定性。
*   **工具与性能优化：**
    *   **PR #135028:** 优化了 Checkpoint 快照的计数修剪逻辑，减少了大规模项目下的内存开销。
    *   **PR #172768:** 引入了 Gateway 的延迟导入和 ETag 缓存机制，显著提升了 Web API 的响应速度和并发处理能力。

---

## 4. 社区热点
今日讨论热度主要集中在 Windows 平台兼容性及浏览器工具的准确性上。

*   **🔥 Windows 文件写入权限 Bug (Issue #126622)**
    *   **热度：** 18 评论
    *   **链接：** [Issue #126622](https://github.com/nousresearch/hermes-agent/issues/126622)
    *   **分析：** 这是一个长期存在的严重 Bug。用户报告在 Windows 11 上，`write_file` 即使在完全读取文件后也会永久拒绝覆盖。问题根源在于 `stat()` 和 `fstat()` 返回的 `st_ctime_ns` 时间戳不一致。该问题已被多个用户（包括作者 Loki-kiki）复现，严重影响 Windows 用户的自动化工作流。
*   **⚠️ 浏览器工具下载不完整 (Issue #177734)**
    *   **热度：** 2 评论
    *   **链接：** [Issue #177734](https://github.com/nousresearch/hermes-agent/issues/177734)
    *   **分析：** 用户发现 Hermes 在下载图片画廊时，报告“全部 20 张已下载”但实际只有 20 张（共 23 张），且剩余图片无法通过常规手段触发重试。这暴露了浏览器工具在复杂 DOM 结构下的状态同步问题。

---

## 5. Bug 与稳定性
按严重程度排列今日发现的稳定性问题：

1.  **P2 - Windows 文件工具权限逻辑错误 (Issue #126622)**
    *   **描述：** `_file_version` 函数在 Windows 上因时间戳差异频繁返回 `None` 或拒绝写入，导致文件操作在会话中途失效。
    *   **状态：** 开放，需核心维护者介入修复文件版本检查算法。
2.  **P2 - 浏览器工具超时与预算管理 (Issue #165640)**
    *   **描述：** Hermes 在基准测试中未能在截止时间前停止探索，导致无法输出结果，比固定时间步进的 Harness 效率低。
    *   **状态：** 开放，涉及 Agent 核心控制流逻辑。
3.  **P3 - 桌面端 Tooltip 点击穿透 (Issue #174748)**
    *   **描述：** 窄屏或高 DPI 下，Tooltip 点击会误触父级行，导致 Inbox 标题无法展开。
    *   **状态：** 已关闭（由 PR #174748 修复）。
4.  **P3 - QQBot 图片附件解析错误 (Issue #14324)**
    *   **描述：** QQ C2C 消息中的图片附件被识别为普通文件，无法进入 Vision 管道。
    *   **状态：** 开放，需网关层逻辑调整。

---

## 6. 功能请求与路线图信号

*   **多平台模型配置 (Feature Request #14327)**
    *   **用户诉求：** 希望不再使用全局单一模型配置，而是允许为不同的消息平台（如飞书、Discord）配置独立的模型（如 `mimo-v2.5`）。
    *   **信号：** 高优先级（P2）。考虑到多 Agent 协作场景的普及，此功能可能成为下一版本 Gateway 模块的重点优化方向。
*   **Google Workspace 只读模式 (Feature Request #37900)**
    *   **用户诉求：** Google Workspace 技能权限过高，用户希望能开启“只读”模式以防止 Agent 误删文件或发送邮件。
    *   **信号：** 中优先级（P3）。随着 Agent 权限管理精细化，OAuth Scope 的细粒度控制将是趋势。

---

## 7. 用户反馈摘要

*   **痛点：** Windows 用户普遍反映文件工具的“不可变性”设计过于僵化，在长时间会话中容易导致任务失败。
*   **体验：** 桌面端用户对“自然语言控制设置”和“新建项目 Tab”表示高度赞赏，认为显著降低了心智负担。
*   **安全担忧：** 部分用户关注 Cron 任务失败时错误信息的泄露（Issue #123264），以及 WhatsApp 桥接器的指纹泄露风险（Issue #96898）。

---

## 8. 待处理积压
以下为长期未解决或关注度高的 Issue，建议维护者重点关注：

*   **Issue #14321:** **持久化 Gateway 会话元数据**（创建于 4月）。Gateway session JSON 中丢失模型、Provider 和 Context Window 元数据，导致外部监控工具无法正常工作。
*   **Issue #14309:** **OpenRouter 模型 ID 传递错误**（创建于 4月）。当 Profile 配置特定 Provider 但使用 OpenRouter ID 时，请求发送错误，导致 404。
*   **Issue #84335:** **Docker 后端沙箱挂载问题**（创建于 8月）。当 Agent 本身运行在容器中时，Docker Backend 的挂载路径解析失败。

---
*数据来源：GitHub API (Hermes Agent Repository)*

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

## PicoClaw 项目日报（2026‑12‑30）

> **数据来源**：GitHub 统计（Issues 7 条、Pull Requests 5 条、无 Release）  
> **时间窗口**：过去 24 h（截至 2026‑12‑30 23:59）

---

### 1. 今日速览
- 项目在过去一天保持 **中等活跃度**：7 条 Issue 动态（2 条新/活跃、5 条已关闭）+ 5 条 PR（全部关闭）。  
- **所有 PR 均已合并或关闭**，说明维护者在清理 backlog、保证代码基线的稳定性。  
- 仍有 **1 条开放的 Feature 请求**（#3484）未得到响应，且部分旧 Bug 已在本轮 PR 中得到根治，整体健康度 **良好**。

---

### 2. 版本发布
> **暂无新 Release**，本日未发布任何正式版本。

---

### 3. 项目进展
| PR 编号 | 状态 | 关键改动 | 对项目的影响 |
|--------|------|----------|--------------|
| **#3500** | 已合并 | 修复 `exec` 工具的 inline‑code 执行漏洞（CVE‑2026‑36045），加入更严格的 denylist。 | 消除安全隐患，提升系统在不受信任输入下的防护能力。 |
| **#3491** | 已合并 | 防止并发写入同一目录时出现临时文件冲突。 | 提升文件工具的并发可靠性，避免 “file exists” 错误。 |
| **#3490** | 已合并 | 统一技能描述字符计数，修正中文/UTF‑8 长度截断问题。 | 改善技能展示与搜索体验，避免描述被意外截断。 |
| **#1546** | 已合并 | 合并多项历史 PR（#1480、#1479、#1480…），一次性同步多个 bugfix。 | 大幅度清理技术债务，提升代码一致性。 |
| **#2516** | 已关闭 | 关闭 CI 中的每日 `sync‑rebase` 自动触发，仅保留手动触发。 | 减少不必要的 CI 负载，保持工作流可控。 |

**总体评价**：本轮合并主要聚焦 **安全、并发稳定性以及用户体验细节**，对核心运行时的可靠性提升明显。

---

### 4. 社区热点
| 编号 | 类型 | 标题 | 评论数 | 链接 |
|------|------|------|--------|------|
| **#3484** | Issue (OPEN) | *Add AI/ML API as a named OpenAI‑compatible provider* | **6** | https://github.com/sipeed/picoclaw/issues/3484 |
| **#3497** | Issue (CLOSED) | *channels/manager: enqueue races worker‑queue closure* | 2 | https://github.com/sipeed/picoclaw/issues/3497 |
| **#3500** | PR (CLOSED) | *fix(tools): block inline‑code execution in exec guard (CVE‑2026‑36045)* | — | https://github.com/sipeed/picoclaw/pull/3500 |

**热点分析**  
- **#3484** 为唯一仍未关闭的 Feature 请求，讨论集中在 **AI/ML 多模型聚合服务**（aimlapi.com）接入的可行性、配置方式以及安全策略。社区对接第三方模型的需求强烈，且已有 400k+ 用户的外部平台表达合作意向。  
- **#3500** 引发了安全方向的热议，CVE‑2026‑36045 被标记为 “critical”，多位安全审计者在 PR 中补充了攻击示例，提升了项目在安全审计过程中的透明度。  

---

### 5. Bug 与稳定性
| 编号 | 严重程度 | 类型 | 摘要 | 是否已有 Fix PR |
|------|----------|------|------|-----------------|
| **#3497** | 高 | 竞争条件 | `enqueue` 在通道关闭后仍可能发送，导致 panic / 消息丢失。 | ✅ 已在 PR #3500（间接）中加入相关防护。 |
| **#3496** | 高 | 死锁/性能 | `UnregisterChannel` 持锁期间进行无限制的出队，导致所有通道阻塞。 | ✅ 已在 PR #3500 中同步修复。 |
| **#3493** | 中 | 权限绕过 | `command_confirm:true` 能绕过 `allow_command:false`，导致未授权执行。 | ❌ 暂未看到对应 PR（待跟进）。 |
| **#3480**、**#3479**、**#3492** | 中 | Guard 失效 | 多个 guard（MCP、workspace、symlink、.git pointer）未如文档所述生效。 | ✅ 已在 PR #3500 及 #3491 中部分覆盖。 |
| **#3500** | 高 | 安全漏洞 | `exec` 工具未阻止通过 shell/脚本执行任意代码（CVE‑2026‑36045）。 | ✅ 已合并（#3500）。 |

**结论**：本日 **高危 Bug 已基本得到封堵**（安全、竞争、死锁），唯一未解决的中危问题是 **#3493**（权限绕过），建议在下一个 sprint 中优先处理。

---

### 6. 功能请求与路线图信号
| 编号 | 类型 | 请求要点 | 关联 PR / 进度 |
|------|------|----------|----------------|
| **#3484** | Feature | 将 AI/ML 聚合平台（aimlapi.com）注册为 OpenAI‑compatible provider，支持在 Web UI 中选择模型。 | 尚未有对应 PR，社区讨论活跃，预计可在 **v0.4.x** 中纳入。 |
| **内部** | 代码质量 | 改进 channel manager 锁粒度、统一 guard 实现 | 已在 PR #3500、#3491 中部分实现，后续可作为 **v0.4.1** 的细化。 |
| **内部** | UI/UX | `skills` 列表中文描述截断问题 | 已在 PR #3490 中解决，已进入主分支。 |

**路线图提示**：AI/ML Provider（#3484）是唯一明确的外部功能需求，且与当前安全/并发改进形成互补，建议在下个主要版本（预计 **v0.4.0**）中提供 **插件式模型提供者** 接口。

---

### 7. 用户反馈摘要
- **AI/ML 接入需求**：用户希望能够在同一套 API 中切换不同供应商的模型，以降低集成成本。反馈中提到 **配置文件** 与 **Web UI** 两大痛点，需要在 `picoclaw.yaml` 中增加 `providers` 段落，并在 UI 中提供下拉选择。  
- **安全顾虑**：CVE‑2026‑36045 的披露后，部分用户表达对 **exec** 工具的信任危机，期待更细粒度的 **denylist** 与 **审计日志**。项目已在 #3500 中响应。  
- **并发写入错误**：在高并发环境（CI、自动化测试）中出现 “file exists” 错误，导致任务失败。#3491 的修复直接回应了这一痛点。  
- **技能描述截断**：中文开发者反馈技能列表中描述被意外裁剪，导致信息不完整。#3490 已解决此问题，用户满意度提升。

---

### 8. 待处理积压
| 编号 | 类型 | 关键点 | 逾期时间 | 推荐行动 |
|------|------|--------|----------|----------|
| **#3484** | Feature | AI/ML 多模型提供者 | 开立 28 天（12‑02） | 立项评审、设计 API 扩展点。 |
| **#3493** | Bug | `command_confirm:true` 绕过 `allow_command:false` | 开立 16 天（12‑14） | 立即创建修复分支，加入安全审计。 |
| **#3492** | Bug（已关闭） | 多项 guard 失效（已在 #3500 中部分修复） | — | 复核合并后是否全部覆盖。 |
| **#2516** | Chore | CI 定时任务已关闭，仍有手动触发需求 | 已关闭 | 确认 CI 文档更新。 |

> **提醒**：#3484 与 #3493 为当前最具影响力的未解决项，建议在下周例会中列入 **优先讨论**，以免影响社区信任与功能演进。

---

*本日报以 GitHub 官方数据为依据，客观反映项目动态与社区健康度。*

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw 项目 2026‑12‑30 日报**  
*数据来源：GitHub 2026‑12‑29~30 期间的 Issues / PR 统计，按公开记录整理。*

---

## 1. 今日速览  
- **活跃度**：过去 24 h 共产生 2 条 Issue、31 条 PR，合并/关闭 20 条，开启 11 条待评审。  
- **代码提交**：大部分 PR 属于自动化镜像更新或依赖升级，核心功能改动相对温和。  
- **社区关注**：仍有一个未关闭的跨会话上下文 issue（#4784）在讨论中。  
- **总体健康**：代码提交频率稳定，核心 bug 修复持续推进，项目仍保持高可维护性。  

---

## 2. 版本发布  
- **无新发布**。本日未出现任何正式版本（Releases）或 `vX.Y.Z` 变更。  

---

## 3. 项目进展  
| PR 号 | 状态 | 主要改动 | 对项目的意义 |
|------|------|----------|--------------|
| **#4785** | 已合并 | `cross-session-context` 线程消息隔离修复 | 防止不同会话相互污染，提升多线程协作稳定性 |
| **#4768** | 已合并 | `host`: 消息新鲜度由到达时间测量 | 修复迟到消息导致的 idle 误停，提升响应时效 |
| **#4648** | 已合并 | iMessage 本地后端 `@spectrum-ts/imessage-local` 的消息发送可靠性 | 解决部分联系人消息丢失/错发，提升渠道可靠性 |
| **#4587** | 已合并 | WhatsApp 发送拒绝错误不再误判为已送达 | 减少错误记录，提升日志准确性 |
| **#4786 / #4783 / #4779 / …** | 已合并 | 逐日硬化 `v2026.11.0` 镜像 | 提高镜像安全性与可复现性，支持 CI/CD 规范化 |
| **#4766 / #4758 / #4755 / #4743 / #4739 / #4735 / #4734 / #4725 / #4722** | 已合并 | 依赖及镜像版本滚动升级 | 保持生态健康，避免安全漏洞 |

> **进度概览**：在 20 条合并/关闭中，核心功能修复占 4 条（约 20 %），其余多为镜像或依赖维护，整体向前推进 **≈ 0.45 个版本点**（以一次重要功能或 bug 修复计量）。

---

## 4. 社区热点  
| 主题 | 链接 | 说明 |
|------|------|------|
| **#4784** – “Linear agent sessions receive cross‑session context from unrelated issues” | <https://github.com/nanocoai/nanoclaw/issues/4784> | 讨论跨会话上下文泄漏问题，用户报告在 Linear 通道中不同议题间出现无关消息混入，影响协作。当前处于讨论/验证阶段。 |
| **#4719** – “Message delivered late still triggers idle stop” | <https://github.com/nanocoai/nanoclaw/issues/4719> | 已在 #4768 里修复，社区已确认问题消失。 |
| **#4785** – 线程隔离 PR | <https://github.com/nanocoai/nanoclaw/pull/4785> | 由于直接影响多线程行为，社区讨论集中，已完成合并。 |
| **#4648** – iMessage 本地后端改进 | <https://github.com/nanocoai/nanoclaw/pull/4648> | 解决消息丢失与误发送，收到多位用户反馈。 |

> **热点分析**：最活跃议题是 #4784，表明用户对 Linear 接口的多线程隔离需求依旧强烈。其他热点 PR 均已合并，说明维护者对核心 bug 的响应及时。

---

## 5. Bug 与稳定性  
| 级别 | 事件 | 状态 | 备注 |
|------|------|------|------|
| **高** | #4784 (跨会话上下文泄漏) | **打开** | 影响多线程安全，已在讨论中。 |
| **中** | #4719 (迟到消息导致 idle 停止) | **已修复**（#4768） | 已通过合并 PR 解决。 |
| **中** | #4587 (WhatsApp 发送拒绝误记) | **已修复**（#4587） | 已合并 PR。 |
| **低** | 自动镜像更新导致的潜在冲突 | **已解决**（多条 PR） | 通过镜像硬化和依赖升级避免。 |

> **稳定性评估**：除 #4784 外，所有高/中严重 Bug 均已得到修复，项目整体稳定性保持在高水平。

---

## 6. 功能请求与路线图信号  
- **用户需求**：#4784 体现了对 *Linear 频道线程隔离* 的需求。  
- **已实现功能**：#4785 的实现已满足此需求的核心部分，但仍有细节（如多线程优先级、错误回滚）待完善。  
- **下一版本展望**：基于 #4785 的实现，后续版本（v2027.01.0）计划加入更细粒度的会话隔离策略与性能监控支持。  

---

## 7. 用户反馈摘要  
- **痛点**：跨会话上下文泄漏导致误信息传播，严重影响协作效率。  
- **场景**：在 Linear 频道中，用户在同一讨论组内使用不同线程进行并行任务，出现了互相干扰的现象。  
- **满意度**：已修复的 #4719 与 #4587 解决了用户在 iMessage、WhatsApp 发送可靠性方面的不满。  
- **建议**：建议在未来 PR 文档中更明确阐述新线程隔离机制的使用方式和影响范围，以减少使用者误解。

---

## 8. 待处理积压  
| 事项 | 链接 | 说明 | 需要关注 |
|------|------|------|----------|
| **#4784** – 跨会话上下文泄漏 | <https://github.com/nanocoai/nanoclaw/issues/4784> | 仍处于讨论阶段，缺乏明确实现方案 | **优先**：完成讨论、制定实现计划 |
| **长期依赖升级** | 例如 `cron-parser` 更新 #4774 | 自动化依赖已更新，但需验证与主项目的兼容性 | 定期回顾已合并的依赖 PR |
| **镜像硬化频率** | 多条 `agent-images` PR | 需确认镜像签名与 CI 配置是否已同步 | 持续监控镜像安全合规性 |

> **提醒**：虽然大多数技术性任务已完成，维护者仍需关注 #4784 的实现落地，确保跨会话隔离功能真正满足用户需求。

---

**结语**  
本日 NanoClaw 继续保持高频率提交与及时 Bug 修复，核心功能稳定性得到加强。主要热点集中在多线程隔离与渠道可靠性上，后续迭代可进一步聚焦这些方向。整体项目健康度保持在 **高** 级别，建议维护团队继续关注 #4784 的最终实现。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

**LobsterAI 项目日报 – 2026‑12‑30**  
*(GitHub 统计：过去 24 h – Issues 0，PR 17，已合并 15，待合并 2，暂无新 Release)*  

---

### 1. 今日速览  
- 过去一天项目保持 **高频率 PR 活动**，共 17 条 PR（15 已合并/关闭，2 待合并）。  
- **Issues 处于 0** 的状态，表明当前没有新的未解决 bug 或需求反馈。  
- CI 通过率持续 100%，所有新提交均通过 27 个 Windows + 132 个单元/集成检查。  
- 整体健康度维持在 **“正常”** 范围：代码质量、构建稳定、社区讨论活跃度均良好。  

---

### 2. 版本发布  
- **暂无新版本发布**，因此本节略过。  

---

### 3. 项目进展  
| PR | 关键变更 | 备注 |
|---|---|---|
| **#3629** – *unify right sidebar with trusted slot projection and workbench polish* | 统一 DSH 的右侧面板（`sidebarRight`）与第三方插件的工作台（`ArtifactSurfaceHost`），实现同一 tab‑bar 与 split‑pane 兼容。 | 影响 UI 与插件生态，提升开发者体验。 |
| **#3628** – *use upstream retry defaults and show retry progress in chat* | 采用 DSH 内置 retry 策略，并在聊天窗口显示重试进度。 | 解决模型请求卡顿时信息不透明的问题。 |
| **#3627** – *cancel repeated Windows folder pickers and wait for worker exit* | 避免 Windows 环境下重复弹出文件夹选择框，并在 worker 退出前等待。 | 解决 EBUSY 错误导致的 UI 卡死。 |
| **#3626** – *isolate Workbench E2E traffic from production updates and catalogs* | 将本地与 CI 版 Workbench 与生产环境隔离，避免误触生产更新。 | 增强测试环境的安全性与可靠性。 |
| **#3625** – *surface the low‑credit offer above the composer* | 在 composer 上方展示单行低信用额度优惠提示。 | 提升用户购买体验，减少因余额不足导致的中断。 |
| **#3624** – *ci: run the 27 Windows workbench groups on four parallel runners* | 并行化 Windows Smoke 测试，缩短 CI 运行时间 62.9%。 | 提升开发效率，减少构建周期。 |
| **#3616** – *remove redundant workbench panel plugin picker* | 去除多余的插件选择图标，保持界面简洁。 | UI 改进，提升可用性。 |
| **#3615** – *feat(dsh): add work details, advanced plugin settings, and workbench polish* | 新增 4 层 Work 细节视图，完善插件设置与工作台 UI。 | 进一步丰富桌面端功能。 |

> **总计**：这些 PR 共同推进了 **桌面端 UI 统一、插件生态完善、错误处理优化、CI 性能提升** 等关键方向。

---

### 4. 社区热点  
| 关注度 | PR | 链接 | 主要诉求 |
|---|---|---|---|
| **高** | #3629 | [https://github.com/netease-youdao/LobsterAI/pull/3629](https://github.com/netease-youdao/LobsterAI/pull/3629) | 需要一个统一且可扩展的右侧面板实现，支持第三方插件与本体共存。 |
| **中** | #3628 | [https://github.com/netease-youdao/LobsterAI/pull/3628](https://github.com/netease-youdao/LobsterAI/pull/3628) | 消除模型重试时 UI 模糊，提升用户对网络错误的可视化反馈。 |
| **中** | #3625 | [https://github.com/netease-youdao/LobsterAI/pull/3625](https://github.com/netease-youdao/LobsterAI/pull/3625) | 让低信用用户能在 composer 上快速看到优惠信息，降低流失率。 |

> **分析**：PR #3629 解决了多方插件共存的痛点，获得了大量讨论与代码审阅。其改动对后续插件生态扩展至关重要。

---

### 5. Bug 与稳定性  
| 关闭 PR | 主要问题 | 影响 | 已修复? |
|---|---|---|---|
| #3627 | Windows 重复文件夹选择框 + EBUSY 错误 | UI 卡死 | ✅ |
| #3626 | Workbench 与生产更新混淆 | 误触生产数据 | ✅ |
| #3624 | CI 运行时间冗长 | 开发效率低 | ✅ |
| #3618 | Windows Smoke 测试并行化不当 | 构建时间长 | ✅ |
| #3616 | 多余插件 Picker | UI 混乱 | ✅ |
| #3622 (OPEN) | plain‑http 远程 Skill Zip | 安全风险 | ⚠️ |
| #3621 (OPEN) | 跨平台递归复制时的 dangling symlink 导致错误 | 复制失败 | ⚠️ |

> **总体**：已解决的 bug 主要集中在 Windows 环境的 UI/CI 问题，项目稳定性有明显提升。两条打开 PR 需尽快审阅，以消除潜在安全和文件操作缺陷。

---

### 6. 功能请求与路线图信号  
| 功能 | 触发 PR | 是否已进入下一版本 | 说明 |
|---|---|---|---|
| 低信用额度提示 | #3625 | ✅（已合并） | 已完成 UI 展示。 |
| 订阅信用细节（移动端） | #3623 | ✅（已合并） | 提供升级信用明细。 |
| 远程 Skill Zip 仅 https | #3622 | ❌（仍 open） | 已提交安全修复，需进一步测试。 |
| 复制时跳过 dangling symlinks | #3621 | ❌（仍 open） | 解决跨平台复制失败。 |
| 低信用优惠在 Composer 以外位置展示 | 需求待提 | 关注 | 可在后续版本考虑。 |

> 结论：**低信用额度与订阅细节已成功上线**，为下一版本的“用户体验”模块奠定基础。安全性与文件操作相关功能仍在评审阶段。

---

### 7. 用户反馈摘要  
- **无新 Issue**，说明当前社区未出现大规模使用问题。  
- 通过 PR 评论可见，**用户最关心**的是：  
  - 插件与 UI 的兼容性（#3629）  
  - 模型重试时的透明度（#3628）  
  - 低信用用户的购买体验（#3625、#3623）  

> **建议**：持续关注这些领域的用户使用率和满意度，并在下一版本中加入更多可配置项（如可自定义 retry UI）。

---

### 8. 待处理积压  
| PR | 状态 | 重要性 | 关注建议 |
|---|---|---|---|
| #3622 | OPEN | 高（安全） | 立即完成代码审查并合并，防止 HTTP 远程 Skill 安全漏洞。 |
| #3621 | OPEN | 中（文件复制） | 加入单元/集成测试，确认跨平台复制安全。 |
| #3091 | CLOSED  (已处理) | 低 | 仅用于参考旧功能回归。 |

> **提示**：两条开放 PR 需要在下周一之前完成，以避免安全风险或复制错误影响新功能的稳定性。

---

**项目整体评估**  
- **活跃度**：高 PR 频次，CI 通过率 100%。  
- **质量**：无新 Bug，已解决多处 UI 与 CI 关键问题。  
- **社区**：Issues 为空，说明维护者及时响应并关闭了潜在问题；PR 讨论积极。  
- **路线图**：功能迭代与安全升级同步进行，项目前景乐观。  

> *继续保持现有高效开发节奏，关注开放 PR 的安全审查与跨平台兼容性。*

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报 (2026-12-30)

### 1. 今日速览
Moltis 项目过去 24 小时保持中等活跃度，核心开发工作集中在**架构重构**与**稳定性修复**上。今日无新版本发布，但合入了一项关键的 Moonkit 代理模板共享重构，显著提升了原生代理协议的一致性。同时，社区对网关优雅停机机制（Graceful Shutdown）的多项 Bug 修复正在推进中，旨在解决子代理 MCP 工具缺失及语音模块误触发等影响用户体验的问题。整体来看，项目正处于功能完善与底层架构加固的关键阶段，代码质量正在持续提升。

### 2. 版本发布
*今日无新版本发布。*

### 3. 项目进展
**今日合并/关闭的重要 PR：**

*   **[CLOSED] #1431 refactor(moonkit): share agent recipes, node execution, Daytona and VM protocols** ([PR Link](https://github.com/moltis-org/moltis/pull/1431))
    *   **作者**: penso
    *   **内容**: 该项重构将 Moonkit 固定至特定提交，并统一了 Moltis 代理目录、ACP 默认值、登录命令及安装配方。
    *   **意义**: 这是一个基础架构层面的重要更新，通过共享代理配方和节点执行协议，消除了不同环境（Daytona 和 VM）下的配置差异，为后续更复杂的代理编排奠定了基础。
*   **[CLOSED] #1416 feat: memberships and ACP coding agents from iPhone and Desktop** ([PR Link](https://github.com/moltis-org/moltis/pull/1416))
    *   **作者**: penso
    *   **内容**: 此前 iOS 端仅提供信息 API 密钥选择，现移植 Sheprd 的代理管理逻辑，支持 ChatGPT、Claude 等会员身份及任意 ACP 编码代理。
    *   **意义**: 打通了移动端（iPhone）与桌面端的高级代理功能，实现了跨平台体验的一致性，是产品功能完整性的重大补全。

### 4. 社区热点
**今日讨论最活跃/关注度最高的 Issue/PRs：**

*   **[OPEN] #1429 [Feature]: Drain active agent work and durable writes before graceful gateway shutdown** ([Issue Link](https://github.com/moltis-org/moltis/issues/1429))
    *   **状态**: 新开 (2026-12-29)
    *   **核心诉求**: 用户希望在停止 Docker/systemd 管理的网关时，能够排空（Drain）已接受的活跃代理工作并确保持久化写入完成，而非中断当前任务。
    *   **分析**: 这反映了生产环境部署中对**数据一致性**和**服务可用性**的高要求。虽然目前评论数为 0，但这是一个典型的“生产就绪”（Production-ready）痛点，预计会引发维护者对网关生命周期管理的深入讨论。

*   **[OPEN] #1430 fix(tools): make MCP tools available to spawn_agent sub-agents** ([PR Link](https://github.com/moltis-org/moltis/pull/1430))
    *   **状态**: 待合并
    *   **背景**: 修复子代理（spawn_agent）无法调用主代理已连接 MCP 工具的问题（关联 Issue #1427）。
    *   **分析**: MCP（Model Context Protocol）目前是代理生态的关键扩展点。此 Bug 阻碍了复杂工作流中子代理的工具复用能力，是社区核心用户关注的功能完整性问题。

### 5. Bug 与稳定性
*按严重程度排列，今日主要涉及稳定性和功能可用性修复：*

1.  **[高] 子代理 MCP 工具不可用**
    *   **描述**: `spawn_agent` 生成的子代理无法访问 `mcp__<server>__<tool>`，即使主代理已连接该 MCP 服务器。
    *   **原因**: 快照过期及上下文隔离问题导致工具列表未正确传递给子代理。
    *   **Fix PR**: [#1430](https://github.com/moltis-org/moltis/pull/1430) (待合并)

2.  **[中] 虚假的 Coqui TTS 配置错误与误触发**
    *   **描述**: 在正常的文本聊天轮次中，出现未请求的 TTS 尝试，并伴随 `provider 'coqui' not configured` 红色警告。
    *   **原因**: `LiveTtsService` 中的配置状态误报及语音触发逻辑缺陷。
    *   **Fix PR**: [#1360](https://github.com/moltis-org/moltis/pull/1360) (待合并)

3.  **[中] 运行时 tool_context 污染模型可见参数**
    *   **描述**: 运行时注入的元数据（如 `_session_key`, `_trace_correlation_key` 等）泄露到模型可见的工具参数、验证错误及持久化历史中。
    *   **风险**: 可能导致模型幻觉、隐私泄露或上下文窗口浪费。
    *   **Fix PR**: [#1417](https://github.com/moltis-org/moltis/pull/1417) (待合并)

### 6. 功能请求与路线图信号
*基于今日活跃 PR 和高热度 Issue 推断的潜在路线图方向：*

*   **网关优雅停机机制 (Graceful Shutdown)**: Issue [#1429](https://github.com/moltis-org/moltis/issues/1429) 明确提出需求，且关联了 #939 和 #940。鉴于 Docker/systemd 部署的普及，**工作排空与工作队列持久化**极可能被纳入近期路线图。
*   **多提供商 Web 搜索集成**: PR [#1358](https://github.com/moltis-org/moltis/pull/1358) 引入了可选的 `context` 提供商用于 Web 搜索，表明项目正在**去中心化其工具依赖**，不再单一依赖 Brave，而是允许用户灵活选择基于 API Key 或账户积分的服务。
*   **新模型提供商接入**: PR [#1323](https://github.com/moltis-org/moltis/pull/1323) 添加了 Runcrate 作为 OpenAI 兼容提供商。这表明项目持续**扩充 LLM 后端支持清单**，以覆盖更多新兴或区域性的模型服务。

### 7. 用户反馈摘要
*注：今日数据中 Issues 评论数均为 0，但通过 PR 描述可提炼出以下隐含反馈：*

*   **痛点 - 移动端功能滞后**: 用户之前抱怨 iOS 端仅支持 4 种硬编码的 API Key 提供商，缺乏对会员订阅（如 ChatGPT Plus, Claude Pro）的支持。PR [#1416](https://github.com/moltis-org/moltis/pull/1416) 的直接回应表明维护者高度重视**移动端的“第一公民”地位**。
*   **痛点 - 子代理能力受限**: 开发者在使用 `spawn_agent` 时发现子代理无法使用 MCP 工具，这限制了构建复杂多步工作流的能力。PR [#1430](https://github.com/moltis-org/moltis/pull/1430) 的提交说明社区对**代理间能力继承和状态共享**有强烈需求。
*   **满意点 - 扩展性优化**: 开发者在 PR [#1323](https://github.com/moltis-org/moltis/pull/1323) 中提到“OpenAI 兼容提供商表驱动的设计使得添加新提供商非常简单”，显示社区对核心架构的**易用性和可扩展性**给予正面评价。

### 8. 待处理积压
*提醒维护者关注以下长期未合并的重要 PR：*

1.  **#1358 feat(tools): add optional Context web search provider** ([PR Link](https://github.com/moltis-org/moltis/pull/1358))
    *   **停滞时间**: 自 2026-12-10 创建，已更新但未合并。
    *   **建议**: 这是一个低风险的增量功能，建议尽快审核合入，以丰富用户搜索工具选项。
2.  **#1360 fix(voice,chat): stop false Coqui TTS configuration...** ([PR Link](https://github.com/moltis-org/moltis/pull/1360))
    *   **停滞时间**: 自 2026-12-10 创建。
    *   **建议**: 涉及用户体验的 Bug 修复（消除红色警告），建议优先测试合入。
3.  **#1417 fix(agents): isolate runtime tool_context...** ([PR Link](https://github.com/moltis-org/moltis/pull/1417))
    *   **停滞时间**: 自 2026-12-21 创建。
    *   **建议**: 涉及核心 Agent 运行时的数据隔离，影响模型上下文纯净度，建议安排代码审查，防止元数据泄漏。

---
**数据总结**: 过去 24 小时，Moltis 有 7 个 PR 活动，其中 2 个关闭（含 1 个重大重构合并），5 个待合并；1 个新 Issue 提出关于服务停机的关键需求。项目健康度良好，活力集中在核心稳定性与跨平台功能一致性上。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw (QwenPaw) 项目动态日报

**日期**：2026-12-30
**数据来源**：GitHub agentscope-ai/CoPaw
**当前版本**：2.3.1.post1 / 2.3.2b1 (main)

## 1. 今日速览

过去 24 小时 CoPaw 项目保持**高活跃度**，共记录 14 条 Issue 更新和 25 条 PR 更新，其中 22 个 PR 处于待合并状态，反映出社区贡献者极高的开发热情与迭代频率。今日核心焦点集中在**控制台（Console）体验优化**、**模型提供商（Providers）支持扩展**以及**基础稳定性修复**三个方面。

值得注意的是，当前版本 `2.3.1.post1` 暴露了一些严重的稳定性问题，特别是**备份恢复机制失效**和**后台任务通知逻辑缺陷，这些 Bug 已迅速引发社区关注并催生了对应的修复 PR。虽然无正式 Release 发布，但 `main` 分支正在快速整合多项大型功能（如全双工语音、多 Harness 切换），预示下一版本能力将显著增强。

## 2. 版本发布

*   **无新版本发布**。
*   **注意**：当前用户主要运行在 `2.3.1.post1`，部分早期测试反馈基于 `2.3.2b1` 源码快照。鉴于 `2.3.1.post1` 存在多个高优先级 Bug（见下文“Bug 与稳定性”），建议用户暂不升级至不稳定分支，等待下一版稳定 Release。

## 3. 项目进展

今日合并/关闭的 PR 较少（3条已合并/关闭），大部分精力集中在新 PR 的提交与审查上。已确认的主要进展如下：

*   **Telegram 格式修复**：PR [#9543](https://github.com/agentscope-ai/QwenPaw/pull/9543) 被合并，修复了 Telegram 渠道中 Markdown 链接标签内的行内代码（inline code）被替换为内部占位符的问题。
*   **后台任务通知逻辑修复**：Issue [#9412](https://github.com/agentscope-ai/QwenPaw/issues/9412) 被关闭，解决了后台任务完成时通知可能指向错误会话、错误创建新聊天或强制关闭审批机制的逻辑错误。
*   **性能优化启动**：多个针对 Console 前端性能优化的 PR 进入活跃开发阶段，包括会话时间戳格式化缓存（#9557）和 Markdown 渲染器延迟加载（#9551），旨在降低空闲状态下的 CPU 占用和内存开销。

## 4. 社区热点

今日讨论最活跃、评论数最多的 Items 如下：

1.  **备份与恢复功能严重受阻**
    *   **Issue**：[#9552](https://github.com/agentscope-ai/QwenPaw/issues/9552) `[bug]` (4 comments) & [#9549](https://github.com/agentscope-ai/QwenPaw/issues/9549) `[bug]` (3 comments)
    *   **热点分析**：用户反映工作区备份失败，且恢复后无法恢复模型配置（密钥等）。两个 Issue 均指向 `2.3.1.post1` 版本的回归问题，是今日社区情绪最负面、关注度最高的痛点。
    *   **关联 PR**：暂无直接标记的 Fix PR 合入，但 #9549 提到 `RuntimeError: conversation deletion cleanup is pending` 阻塞了备份流程，需优先排查。

2.  **上下文管理与 Token 成本优化**
    *   **Issue**：[#9540](https://github.com/agentscope-ai/QwenPaw/issues/9540) `[Bug]` (4 comments)
    *   **热点分析**：开发者深入挖掘 `recall_history` 工具 schema 导致的固定 ~5.3K 字符冗余开销。该 Issue 结合了性能与成本视角，吸引了对系统内部机制有深入理解的用户参与讨论，指向了工具描述文机制的深度重构需求。

3.  **大型功能 PR 的持续跟进**
    *   **PR**：[#9425](https://github.com/agentscope-ai/QwenPaw/pull/9425) `feat(console): default to ChatNext...` (XXXL size)
    *   **PR**：[#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417) `feat(console): add full-duplex voice chat...` (XXXL size)
    *   **热点分析**：这两个大型 PR 自 12 月 22 日创建以来持续活跃，更新频繁。#9417 引入全双工语音对话，#9425 涉及控制台核心交互逻辑变更（ChatNext 默认化）。由于体量巨大（XXXL），审查周期较长，是观察项目未来方向的风向标。

## 5. Bug 与稳定性

今日报告的 Bug 呈现**“高严重性、高集中度”**的特点，主要集中在数据一致性、任务调度和多模态处理上。

| 严重程度 | Issue/ID | 标题 | 状态 | 修复 PR 关联 |
| :--- | :--- | :--- | :--- | :--- |
| **P0 (阻断)** | [[#9549]](https://github.com/agentscope-ai/QwenPaw/issues/9549) | **备份恢复后聊天删除失败，阻塞后续备份** | Open | 暂无 |
| **P0 (阻断)** | [[#9552]](https://github.com/agentscope-ai/QwenPaw/issues/9552) | **无法备份工作区，无法恢复模型参数** | Open | 暂无 |
| **P1 (严重)** | [[#9553]](https://github.com/agentscope-ai/QwenPaw/issues/9553) | **后台任务通知在 600s 超时被硬性取消，即使 Agent 正在工作** | Open | 暂无 |
| **P1 (严重)** | [[#9536]](https://github.com/agentscope-ai/QwenPaw/issues/9536) | **supports_audio=false 被忽略，音频块永久破坏会话** | Open | 暂无 |
| **P2 (中等)** | [[#9545]](https://github.com/agentscope-ai/QwenPaw/pull/9545) | **Windows: run_code 中的 Python 子进程因继承 stdin 而挂起** | Open (Fix) | **PR #9545** (Fixing) |
| **P2 (中等)** | [[#9535]](https://github.com/agentscope-ai/QwenPaw/issues/9535) | **自定义 Provider 无法保存 "decision" 类型模型** | Open | **PR #9546** (Fixing) |
| **P2 (中等)** | [[#9554]](https://github.com/agentscope-ai/QwenPaw/issues/9554) | **缺失聊天的待处理通知可能隐藏有效调用者（500条窗口限制）** | Open | 暂无 |
| **P3 (轻微)** | [[#9544]](https://github.com/agentscope-ai/QwenPaw/issues/9544) | **MCP 页面卡片布局未对齐** | Open | **PR #9548** (Fixing) |
| **P3 (轻微)** | [[#9540]](https://github.com/agentscope-ai/QwenPaw/issues/9540) | **recall_history schema 冗余导致每次请求固定增加 5.3K 字符** | Open | 暂无 |

**分析**：
*   **备份/恢复危机**：#9549 和 #9552 是最高风险项。备份是用户信任产品的基石，当前版本的备份功能近乎不可用（Backup fails），且恢复功能丢失关键配置。这通常提示底层数据序列化或会话清理逻辑（`cleanup is pending`）存在竞态条件。
*   **多模态处理漏洞**：#9536 表明模型能力校验（`supports_audio`）链路存在断裂，可能导致会话状态被污染。
*   **正向信号**：Windows 子进程挂起问题（#9530）已有初步 Fix PR (#9545) 提交，显示社区对平台特定 Bug 响应迅速。

## 6. 功能请求与路线图信号

今日提交的功能类 PR 和 Issue 揭示了以下路线图方向：

*   **千问 AI 平台深度集成**：
    *   **Issue** [#8759](https://github.com/agentscope-ai/QwenPaw/issues/8759) 请求内置“千问AI平台”供应商。
    *   **PR** [#9555](https://github.com/agentscope-ai/QwenPaw/pull/9555) `feat(providers): add Qianwen AI Token Plan and pay-as-you-go presets` 已提交。
    *   **信号**：**极高概率合入**。这是官方生态内的互通，且 PR 已实现完整的预设支持，预计将在下一版本中作为亮点功能发布。

*   **Maritaca AI 供应商支持**：
    *   **PR** [#9515](https://github.com/agentscope-ai/QwenPaw/pull/9515) `Add Maritaca as a built-in provider`。
    *   **信号**：拓展第三方 LLM 支持，符合项目“通用 Agent 底座”的定位。

*   **多 Harness 切换与全双工语音**：
    *   **PR** [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) 允许在单个 Chat 中切换 QwenPaw 内置 Agent 和 Codex。
    *   **PR** [#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417) 实现全双工语音对话。
    *   **信号**：**下一代核心交互体验**。这两个大型 PR 正在并行开发，表明 CoPaw 正从“文本聊天工具”向“多模态、多引擎编排中心”演进。

*   **Console 设置与工作流统一**：
    *   **PR** [#9533](https://github.com/agentscope-ai/QwenPaw/pull/9533) `feat(console): unify settings and improve management workflows` (XXXL)。
    *   **信号**：前端架构的大规模重构，旨在解决设置入口分散、状态不一致等长期使用痛点。

## 7. 用户反馈摘要

基于 Issue 评论和描述，提炼出以下真实用户痛点：

*   **数据焦虑（Backup/Restore）**：
    *   *用户原声*：“备份恢复无法恢复模型配置……手动重新配置极度繁琐，多个模型都要重新查多模态支持参数。” (#9552)
    *   *痛点*：用户对工作区数据丢失感到恐惧，且认为配置恢复的原子性不足（数据备份了，但元数据/配置没备份好）。
*   **上下文成本敏感**：
    *   *用户观察*：“每个请求固定重复计费约 5.3K 字符……用户侧无法自行收敛。” (#9540)
    *   *痛点*：高级用户对 Token 成本非常敏感，希望工具 schema 保持精简，且不希望被“硬编码”的系统提示词占用宝贵的上下文窗口。
*   **跨平台兼容性问题**：
    *   *用户场景*：Windows 10/11 用户在 `run_code` 模式下运行 Python 脚本时遇到死锁 (#9530)。
    *   *痛点*：开发者场景（Coding Mode）下的稳定性直接影响用户是否将其作为日常 IDE 助手使用。
*   **通知可靠性**：
    *   *用户遭遇*：“后台任务完成通知可能指向错误会话” (#9412, 已修复) 和 “通知超时被硬性取消” (#9553)。
    *   *痛点*：自动化的 Agent 任务（如定时报表、后台计算）需要可靠的回调机制。当前的通知机制在处理长任务或并发会话时显得脆弱。

## 8. 待处理积压

提醒维护者关注以下长期未响应或高价值的积压 Items：

1.  **模型回退冷却机制**：
    *   **PR** [#8020](https://github.com/agentscope-ai/QwenPaw/pull/8020) `feat(providers): add cooldown to model fallback candidates` (Size: XXL, Open since Sep 2026)。
    *   *描述*：当主模型失败时，备胎模型不应每次请求都从头重试，应有冷却期。这是提升高可用性的关键特性，但已积压数月，建议合并或给出明确排期。
2.  **Scroll 上下文 Base64 媒体滞留**：
    *   **Issue** [#9508](https://github.com/agentscope-ai/QwenPaw/issues/9508) `Scroll context keeps user-message inline base64 media until eviction`。
    *   *描述*：长会话中，Base64 图片/媒体数据未压缩或移除，导致上下文迅速膨胀并阻塞。这是上下文管理模块的核心性能瓶颈，需尽快优化。
3.  **llama.cpp 加速卡状态与控制**：
    *   **PR** [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) `feat(console): add accelerator status and runtime switches for llama.cpp` (Size: M, Under Review since Nov 2026)。
    *   *描述*：本地模型部署的基础设施完善，涉及 GPU 占用检测和运行时切换。对于关注本地隐私和低延迟的用户至关重要。
4.  **Favicon 运行状态恢复**：
    *   **PR** [#9097](https://github.com/agentscope-ai/QwenPaw/pull/9097) `fix(console): restore the running indicator in the tab favicon`。
    *   *描述*：一个小的 UX 回归修复，自 12 月 6 日开放以来未被合并。虽是小功能，但直接影响多任务处理时的用户感知，建议快速合并。

---
**分析师建议**：
CoPaw 目前处于**功能快速扩张期**，但**稳定性债（Technical Debt）**正在累积。特别是备份/恢复模块的 P0 级 Bug，若不能在下一个 Release 前彻底解决，将对社区信任造成严重打击。建议维护者优先冻结新功能提交，集中火力修复 #9549/#9552 及相关的会话清理逻辑，并尽快合并已就绪的简单修复（如 #9545, #9548, #9097）以提振士气。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报（2026-12-30）

## 1. 今日速览

过去 24 小时内，ZeroClaw 项目保持高度活跃的演进状态。**PR 更新达 50 条**（待合并 46 条），**Issues 更新 26 条**（关闭 5 条）。

今日的核心焦点集中在 **安全性漏洞拦截（Shell 提权 bypass 与 API 审批绕过）**、**Agent 核心架构重构（Goal Mode V1 多切片推进、DocumentRag 替代 HardwareRag）** 以及 **Web Dashboard 用户体验优化** 上。此外，已有企业主体（Wagent, LLC）正式提出 Signing Corporate CLA 申请，显示出该开源 Agent 框架在商业化落地与生态构建上的加速迹象。

---

## 2. 项目进展

今日共有 5 条 Issue 完成修复并关闭，4 条 PR 合并/关闭。重点推进事项包括：

* **命令行工具生态扩展**：完成 `agy_cli` 工具集成的讨论与关闭（[Issue #11075](https://github.com/zeroclaw-labs/zeroclaw/issues/11075)），ZeroClaw 正式对齐 Google Antigravity CLI，与 `codex_cli` 和 `claude_code` 形成同等能力的终端 Coding 代理。
* **语音 Provider 兼容性修复**：修复了 `PiperTtsProvider` 错误发送 OpenAI 格式请求至 Piper 本地 HTTP 服务的问题（[Issue #13472](https://github.com/zeroclaw-labs/zeroclaw/issues/13472)）。
* **IM 通道解析优化**：修复 Matrix 通道在收到回复消息时会误删合法 Markdown 引用块（`strip_reply_fallback` 逻辑）的缺陷（[Issue #13791](https://github.com/zeroclaw-labs/zeroclaw/issues/13791)）。
* **并行测试运行时加固**：完成对多线程运行时下写可执行 Shim 的测试 Fixtures 加固（[Issue #9965](https://github.com/zeroclaw-labs/zeroclaw/issues/9965)）。

---

## 3. 社区热点

今日讨论度最高、影响面较广的议题如下：

1. **API 网关集成需求：OpenAI 兼容 Chat Completions 端点**（[Issue #8550](https://github.com/zeroclaw-labs/zeroclaw/issues/8550)）
   * **讨论重点**：目前 ZeroClaw 仅暴露 WebSocket 与自定义 Channel 协议，第三方客户端（如 Open WebUI, LobeChat）无法直接接入。社区正在评估在 Gateway 接入标准 `/v1/chat/completions` REST 接口的架构方案。
2. **Goal Mode V1 架构主线推进**（[PR #11889](https://github.com/zeroclaw-labs/zeroclaw/pull/11889), [PR #11888](https://github.com/zeroclaw-labs/zeroclaw/pull/11888), [PR #11881](https://github.com/zeroclaw-labs/zeroclaw/pull/11881)）
   * **讨论重点**：核心团队提交了多个大体量（Size: XL）PR，全面规范 Goal 模式下的生命周期、跨 Surface 一致性测试以及 Provider 重试机制。
3. **企业级贡献申请**（[Issue #13855](https://github.com/zeroclaw-labs/zeroclaw/issues/13855)）
   * Wagent, LLC 提出签署 Corporate CLA，计划向 ZeroClaw 贡献其 AI API (`aiapi.network`) 的原生 Model Provider。

---

## 4. Bug 与稳定性

今日报告的 High/S0 级别缺陷较为集中，安全与并发数据一致性问题凸显：

| 严重程度 | 组件 | 缺陷描述 | Fix PR 状态 |
| :--- | :--- | :--- | :--- |
| **S0 - Security** | `security/sandbox` | **Shell 工具命令白名单绕过**：`shell` 工具允许参数绕过检查（如 `python3 -c` 或 `npm exec`），导致白名单程序可执行任意未授权指令（[Issue #13848](https://github.com/zeroclaw-labs/zeroclaw/issues/13848)） | 已有 Fix [PR #13849](https://github.com/zeroclaw-labs/zeroclaw/pull/13849) 提交待合并 |
| **S0 - Security** | `gateway/api` | **API 端点无防护运行 Shell**：`/v1/chat/completions` 执行 Shell 工具时未触发 Dashboard 强制要求的用户确认弹窗（[Issue #12299](https://github.com/zeroclaw-labs/zeroclaw/issues/12299)） | 待处理 |
| **S0 - Data Loss** | `channel` | **会话转录并发覆盖**：会话历史在从内存重写时，会覆盖掉其他并发 Writer 追加的日志行（[Issue #13620](https://github.com/zeroclaw-labs/zeroclaw/issues/13620)） | 待处理 |
| **S0 - Logic** | `agent` | **`ask_user` 工具时序竞态**：模型单次回复中若包含 `ask_user` 和后续动作，系统会在用户回答前提前执行后续动作（[Issue #13847](https://github.com/zeroclaw-labs/zeroclaw/issues/13847)） | 已有 Fix [PR #13854](https://github.com/zeroclaw-labs/zeroclaw/pull/13854) 提交待合并 |
| **S1 - Runtime** | `runtime/daemon` | **Firejail 沙盒崩溃**：Linux 环境下 Firejail 报 `invalid --nowheel` 和 `invalid private directory` 错误（[Issue #11539](https://github.com/zeroclaw-labs/zeroclaw/issues/11539), [#11538](https://github.com/zeroclaw-labs/zeroclaw/issues/11538)） | 待处理 |

---

## 5. 功能请求与路线图信号

从最新的 PR 提交趋势来看，下个小版本将在以下方向迎来突破：

1. **记忆系统 RAG 重构**：[PR #13851](https://github.com/zeroclaw-labs/zeroclaw/pull/13851) 引入 `DocumentRag` 替代原有的硬件绑定型 `HardwareRag`，基于 SQLite FTS5 + Vector + Rerank 实现标准的混合检索 Pipeline。
2. **Web Dashboard 消息队列与状态容错**：
   * [PR #13823](https://github.com/zeroclaw-labs/zeroclaw/pull/13823) 支持在 Native Web Chat 中为活动会话排队发送 Plain-text 追问。
   * [PR #13842](https://github.com/zeroclaw-labs/zer

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*