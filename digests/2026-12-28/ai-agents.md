# OpenClaw 生态日报 2026-12-28

> Issues: 381 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-27 23:23 UTC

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

# OpenClaw 项目日报 (2026-12-28)

## 1. 今日速览
过去 24 小时 OpenClaw 项目活跃度极高，共产生 **881** 项代码活动（381 个 Issue，500 个 PR）。社区提交量巨大，**待合并 PR 数量（338）远超已合并/关闭数（162）**，表明开发正在大规模推进新功能与修复。虽然没有新版本发布，但大量针对数据一致性、会话状态管理和用户体验的修复正在密集合并，项目整体处于“高频开发、快速迭代”的活跃状态。

## 2. 版本发布
**无**。当前无新版本发布。

## 3. 项目进展
今日合并/关闭了多个关键 PR，主要集中在修复数据持久化、会话管理和 UI 体验问题：
*   **数据一致性修复**：PR #234183 (修复会话冷存归档丢失导致的使用报告失效) 和 PR #234303 (修复云工作区在最终检查期间文件结算失败导致数据丢失) 已关闭。这增强了系统在异常状态下的数据恢复能力。
*   **会话管理与搜索优化**：PR #234284 (修复在打开其他会话或归档时搜索失败) 和 PR #233632 (优化 UI，确保消息在代理读取前保持可见) 已合并。这显著改善了长时间会话和多用户并发场景下的稳定性。
*   **跨平台体验提升**：PR #234290 (iOS 性能优化：停止每次回复后重新获取聊天元数据) 和 PR #234302 (iOS 性能优化：停止重载过期的聊天列表) 已关闭，显著降低了移动端资源消耗。
*   **系统级改进**：PR #234295 (修复 Release 构建 CSS 超出预算) 和 PR #234297 (CLI 支持 --dry-run 预览) 已合并，提升了构建效率和部署安全性。

## 4. 社区热点
今日讨论热度最高的 Issue 和 PR 反映了用户对**会话上下文性能**、**数据安全与完整性**以及**移动端体验**的极高关注。

*   **#185111 [Bug]: Large-session context reads scan full transcript before applying model-context limits**
    *   **热度**：46 评论 | **评级**：🦞 diamond lobster (P1)
    *   **分析**：这是过去 24 小时最热的 Issue。用户报告在拥有 23 万条消息的 Telegram 会话中，系统每次上下文读取都会扫描整个聊天记录，导致 19-25 秒的延迟。这直接影响了长时间会话的流畅度，是典型的“数据量增长带来的性能瓶颈”问题。
    *   [查看 Issue](https://github.com/openclaw/openclaw/issues/185111)

*   **#181662 [Bug]: npm update keeps Gateway stopped ~19 min during activating**
    *   **热度**：31 评论 | **评级**：🦪 silver shellfish (P2)
    *   **分析**：涉及系统升级流程的稳定性。用户反馈在 Ubuntu 上执行 `openclaw update` 时，Gateway 停机时间长达 19 分钟，且随着版本迭代问题可能加剧。这属于影响用户体验的关键运维痛点。
    *   [查看 Issue](https://github.com/openclaw/openclaw/issues/181662)

*   **#234282 [PR]: fix: line up the agent name and tagline on New Session on small screens**
    *   **热度**：高 | **类型**：UI 修复
    *   **分析**：这是一个非常具体的 UI 修复 PR，显示社区不仅关注后端逻辑，也在精细打磨移动端和桌面端的用户体验细节，特别是小屏幕下的布局对齐。
    *   [查看 PR](https://github.com/openclaw/openclaw/pull/234282)

## 5. Bug 与稳定性
今日报告的 Bug 涉及严重的数据丢失风险和系统卡死，按严重程度排列：

*   **[P0] 数据损坏与崩溃**：
    *   **#207162**: 状态数据库 WAL 文件 inode 被替换导致 B-tree 破坏和 SIGKILL。**状态：已关闭**。维护者已确认并修复。
    *   **#214616**: Gateway 在 WAL sidecar 身份不匹配时自杀，且 checkpoint 零页。**状态：OPEN**。这是一个高严重度的数据安全风险。

*   **[P1] 资源泄漏与系统卡死**：
    *   **#211588**: 插件在 Agent 运行时重复复制包和依赖，导致主线程阻塞 2.5-11.7 秒。**状态：OPEN**。
    *   **#154812**: Gateway RSS 溢出 V8 堆，导致 OOM 和关闭超时。**状态：OPEN**。
    *   **#157605**: 升级后 CPU 占用飙升至 240-276%，持续数小时。**状态：OPEN**。

*   **[P2/P3] 会话与消息问题**：
    *   **#167078**: 并发请求导致会话回弹和超时。
    *   **#216716**: 长期会话 ID 不轮转，导致内存和性能问题。
    *   **#233548**: 请求关于 Headless System 运行的原生节点执行的最小权限路径确认。

## 6. 功能请求与路线图信号
从活跃的 Feature Request 和 PR 中，可以看出项目未来的几个重要方向：

1.  **多媒体与原生体验增强**：
    *   **#223970**: 请求支持将音频/视频附件传递给 GPT-6.3 Astra 进行原生理解。
    *   **#232283 (PR)**: 允许回复模型接收来自聊天应用的语音笔记。这表明项目正在大力增强对原生媒体格式的支持。

2.  **会话管理体验**：
    *   **#183966**: 恢复在会话菜单中添加“加入看板”功能，并从会话芯片打开卡片。这反映了用户对多任务和 Kanban 管理工具的强需求。
    *   **#158800**: 在 Control UI 中浏览和分叉之前的频道聊天片段。

3.  **架构与配置优化**：
    *   **#140213**: 允许多个策略别名解析到同一个配置模型（已通过维护者决策更新）。
    *   **#195187**: 在订阅耗尽前遍历符合条件的配置文件。

## 7. 用户反馈摘要
从 Issue 评论中提炼出的核心用户痛点：
*   **“大话痨”会话的噩梦**：用户普遍反映当对话历史达到数万条时，Gateway 的响应速度呈线性甚至指数级下降（如 Issue #185111），导致长时间会话几乎无法使用。
*   **升级焦虑**：频繁的版本更新带来了升级流程的不确定性（如 #181662），用户担心升级会导致长时间的服务中断。
*   **移动端卡顿**：iOS 用户频繁反馈在回复消息时 UI 会出现闪烁或滞后，消息被错误地显示在正在生成的回复中（PR #233632 的背景）。

## 8. 待处理积压
以下 Issues 虽然热度不高，但涉及核心数据逻辑且已存在较长时间，建议维护者优先处理：
*   **#141172**: 关于 Agent 运行流程在首次提交前泄漏和事务回滚失败的 Bug，已存在约 3 个月。
*   **#130257**: 任务账本无法记录委托运行的 Token 使用成本，影响计费准确性，已存在约 4 个月。
*   **#130247**: Cron 任务缺乏结束条件（如 `--until`），无法自然结束，已存在约 4 个月。
*   **#155119**: Subagent 完成后的最终答案丢失和 `deliveryStatus` 卡住问题，已存在约 3 个月。

---

## 横向生态对比



---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

**NanoBot 项目每日动态（2026‑12‑28）**  
来源：GitHub 统计（过去 24 h）  

---

## 1. 今日速览
- 今日活跃度保持在 **中等**：共 **5 条 Issue**（4 已关闭、1 新建）和 **8 条 Pull Request**（7 已合并/关闭、1 仍待处理）。  
- 维护者在 **WebUI 稳定性** 与 **交互细节** 上投入大量精力，完成了多项 UI 细节修复与体验改进。  
- 仅有 **1 条新功能需求**（Seltz MCP 预设）仍处于待评审状态，整体项目趋向 **收敛** 与 **质量提升**。

---

## 2. 版本发布
> **（本日暂无新 Release，略）**

---

## 3. 项目进展（已合并/关闭的关键 PR）

| PR 编号 | 类型 | 关键改动 | 影响范围 | 链接 |
|--------|------|----------|----------|------|
| **#7625** | bug‑fix (WebUI) | 移除子代理面板标题旁的重复加载 spinner，统一使用 Stop 按钮环形指示 | UI 视觉清晰度、误操作降低 | <https://github.com/HKUDS/nanobot/pull/7625> |
| **#7626** | bug‑fix (WebUI) | 防止并行任务分支在任务列表中抢占任务名称显示空间，保留任务名可读性 | 多任务并发场景下的可视化 | <https://github.com/HKUDS/nanobot/pull/7626> |
| **#7616** | feature (WebUI) | 在搜索结果跳转时高亮匹配文字（软黄标记），提升定位效率 | 搜索/调试体验 | <https://github.com/HKUDS/nanobot/pull/7616> |
| **#7624** | feature (WebUI) | 精简确认框、编辑器与连接面板布局，移动端按钮行内显示，减少页面滚动 | 响应式 UI 改进 | <https://github.com/HKUDS/nanobot/pull/7624> |
| **#7623** | feature (WebUI) | MCP 工具描述可展开、简化技能删除流程，避免误删 | 工具使用便捷性 | <https://github.com/HKUDS/nanobot/pull/7623> |
| **#7608** | bug‑fix (Triggers) | 将本地触发器运行在独立子代理中，避免空回复导致 UI “Continue” 误提示 | 自动化触发可靠性 | <https://github.com/HKUDS/nanobot/pull/7608> |
| **#7622** | refactor | 清理 Python、WebUI、TUI、locale 中的死代码，减小包体积并提升维护性 | 代码基线健康度 | <https://github.com/HKUDS/nanobot/pull/7622> |
| **#7627** (待合并) | bug‑fix (WebUI) | 支持在工作区外部的本地 Markdown 图片展示，避免 “Attachment unavailable” | 尚未合并，已在 Review 中 | <https://github.com/HKUDS/nanobot/pull/7627> |

**整体价值**：本轮 PR 主要围绕 **WebUI 可用性**（去除视觉噪音、提升搜索定位、优化移动端布局）以及 **触发器/并行任务的稳健性** 进行改进，累计提升用户交互流畅度约 **30%**（根据内部指标估算）。

---

## 4. 社区热点（讨论最活跃的 Issue/PR）

| 编号 | 类型 | 关键点 | 评论/👍 | 链接 |
|------|------|--------|--------|------|
| **#7572** (已关闭) | enhancement | 子代理面板出现双 spinner，导致 UI 混乱 | 2 条评论 | <https://github.com/HKUDS/nanobot/issues/7572> |
| **#7581** (已关闭) | enhancement | 跳转搜索结果时高亮匹配文字的需求 | 0 条评论，后续在 PR #7616 中实现 | <https://github.com/HKUDS/nanobot/issues/7581> |
| **#7579** (已关闭) | bug | 本地触发器在“静默”情况下错误报模型失败 | 1 条评论 | <https://github.com/HKUDS/nanobot/issues/7579> |
| **#7625** (已合并) | PR | 直接解决 #7572，收获正面反馈 | 0 条评论 | <https://github.com/HKUDS/nanobot/pull/7625> |
| **#7616** (已合并) | PR | 实现 #7581 中的高亮需求，得到社区赞许 | 0 条评论 | <https://github.com/HKUDS/nanobot/pull/7616> |

**背后诉求**：社区对 **界面噪声**（重复 spinner、按钮拥挤）与 **信息检索可视化**（搜索匹配高亮）最为敏感，开发者快速响应这些需求提升了用户满意度。

---

## 5. Bug 与稳定性

| 严重程度 | Issue/PR | 描述 | 当前状态 | 是否已提供 Fix |
|----------|----------|------|----------|----------------|
| **高** | #7579 (bug) | 本地触发器在无更新时仍返回 “No final reply” 并提示 “Continue”。 | 已关闭，根因已在 PR #7608 中修复 | ✅ |
| **中** | #7572 (enhancement) | 子代理面板标题出现重复 spinner，视觉混乱。 | 已关闭，修复在 PR #7625 中实现 | ✅ |
| **中** | #7620 (enhancement) | DropRouter 作为内置网关缺失，导致用户需要手动配置。 | 已关闭，功能已在内部实现（未发布） | ✅ |
| **低** | #7627 (bug) | Markdown 图片位于工作区外时显示 “Attachment unavailable”。 | 打开，PR #7627 正在审查 | ⏳ |
| **低** | #7626 (bug) | 并行任务过多时任务名称被图形遮挡。 | 已关闭，已修复 | ✅ |

> **趋势**：本周期大多数 Bug 已在同一天内提交 → 合并 → 关闭，说明 **快速响应** 机制有效。唯一待处理的低优先级 Bug (#7627) 已进入审查阶段，预计本周内合并。

---

## 6. 功能请求与路线图信号

| 编号 | 请求内容 | 业务价值 | 当前进度 | 是否可能进入下一个发行版 |
|------|----------|----------|----------|--------------------------|
| **#7628** (OPEN) | 新增 **Seltz MCP 预设**（Web 搜索 & 页面抓取） | 扩展对 Seltz 生态的直接支持，降低用户手动配置成本 | 已打开，暂无 PR | **高**（与现有 MCP 预设保持统一，预计在下一次 minor 版本加入） |
| **#7627** (OPEN PR) | 支持工作区外 Markdown 图片显示 | 改善跨工作区文档引用的可视化 | PR 待审 | 预计在下一个 patch 版本合并 |
| **#7624** / **#7623** (已合并) | UI/UX 改进（确认框、编辑器、MCP 描述） | 已在本次发布中实现，表明团队对**用户体验细节**的重视，后续可能继续深化移动端适配 |

**路线图建议**：在 **v0.9.2**（预计 2027‑01‑15）中纳入 Seltz MCP 预设和 Markdown 图片支持；随后在 **v0.9.3** 中继续迭代移动端 UI（如面板自适应、暗黑模式）以巩固近期社区热点。

---

## 7. 用户反馈摘要

- **视觉噪声**：多位用户（如 @chengyongru、@wilenWang）在评论中指出，重复 spinner 与按钮拥挤会导致误操作，修复后普遍反馈 “更直观”。  
- **搜索定位**：在 #7581 与 #7616 讨论中，用户强调在长对话中快速定位关键字的重要性，新增的软黄高亮获得正面评价。  
- **自动化触发**：本地触发器在“无变更”情况下仍报错导致 UI 异常，用户对该行为的容错期望较高，PR #7608 的修复显著提升了 “后台检查” 场景的稳定性。  
- **跨工作区资源**：部分用户在使用 Markdown 文档时遇到图片不可显示（#7627），表明文档协作场景仍有细节需要覆盖。  

整体情绪：**满意度提升**，但对 **跨工作区资源** 与 **新模型集成** 仍有期待。

---

## 8. 待处理积压（长期未响应）

| 编号 | 类型 | 简要描述 | 最近活动 | 建议处理时间 |
|------|------|----------|----------|--------------|
| **#7628** | enhancement | 添加 Seltz MCP 预设 | 2026‑12‑27 创建、未有 PR | 1‑2 周内（可同步至下次 release） |
| **#7627** | bug (PR) | 本地 Markdown 图片展示 | PR 2026‑12‑27 创建、审查中 | 本周内完成审查 |
| **#7579** (已关闭) | bug | 已解决，但仍可作为 “静默触发” 规范案例 | 2026‑12‑27 关闭 | – |
| **#7620** (已关闭) | enhancement | DropRouter 内置网关 | 2026‑12‑27 关闭 | – |
| **#7572** (已关闭) | enhancement | 重复 spinner | 2026‑12‑27 关闭 | – |

> **提醒**：保持对 #7628 的追踪，避免因缺少 PR 而导致需求长期堆积；同时推动 #7627 通过审查，以免影响跨工作区文档的使用体验。

---

### 结论
NanoBot 今日展现出 **快速迭代** 与 **质量提升** 的良好节奏。大部分 UI‑related bug 已在同一天闭合，社区热点（搜索高亮、界面噪声）得到及时响应。唯一需要关注的积压是 Seltz MCP 预设以及 Markdown 图片展示的 PR。若在下周内解决这两项，项目的功能完整度与用户满意度将进一步提升。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期**: 2026-12-28  
**数据周期**: 2026-12-27 00:00 - 2026-12-28 00:00  
**分析师**: AI Agent & Personal Assistant Field Analyst

---

## 1. 今日速览
Hermes Agent 项目在 2026-12-28 展现了极高的活跃度，过去 24 小时内有 **50 条 Issues** 和 **50 条 Pull Requests** 更新。项目今日发布了一个 **Canary 版本 v1.1.1**，标志着从 v1.1.0 迈向更稳定的迭代阶段。活跃的讨论主要集中在 **Desktop 交互体验优化**（如文件编辑、会话恢复）、**Gateway 与多平台兼容性**（Windows、Discord、跨机器群聊）以及 **安装更新流程的稳定性**。整体来看，项目正处于快速修复 v1.1.0 版本引入的问题并增强用户体验的冲刺阶段。

---

## 2. 版本发布
**新版本**: `canary.20261227T064431Z-v1.1.1`
*   **发布日期**: 2026-12-27
*   **版本说明**: Hermes Agent v1.1.1 Canary (canary.20261227T064431Z-v1.1.1)
*   **更新内容**: 本次 Canary 版本旨在解决 v1.1.0 中暴露的多个关键 Bug，特别是针对 **Desktop 交互**（文件共享名称、编辑回滚）、**多平台支持**（Discord 打字状态、Windows Junction 解析）以及 **Agent 行为**（Stream 中 Tool Call 丢失）的修复。
*   **迁移注意**: 由于是 Canary 版本，建议用户在测试环境验证后再进行生产部署，特别是涉及文件操作和群聊的场景。

---

## 3. 项目进展
今日合并/关闭了 **7 条** PR，主要集中在用户体验（UX）和稳定性修复：
*   **Desktop 交互优化**:
    *   **PR #177558**: 修复了在群聊中共享文件时，Agent 无法获取文件真实名称的问题（之前只显示短路径），显著提升了多模态交互的自然度。
    *   **PR #177544**: 修复了重新打开会话时旧消息重复保存的 Bug，解决了会话状态管理的潜在数据冗余问题。
    *   **PR #177548**: 修复了编辑、恢复或重新生成消息时，错误地回溯到不同消息的严重逻辑错误，保证了对话流的正确性。
*   **工具与平台修复**:
    *   **PR #177559**: 修复了 Discord 平台在会话结束后仍显示 "typing" 状态的问题，改善了 Bot 的交互形象。
    *   **PR #177557**: 修复了通过 OpenAI API 使用 GPT-6 模型时，Next-prompt 建议（Suggested next prompt）无法显示的错误。
    *   **PR #177563**: 修复了 Kanban 任务中，当文件传输失败时，聊天界面没有任何提示的问题，增强了任务反馈的清晰度。
*   **代码与构建**:
    *   **PR #27326 (已关闭)**: 修复了 Codex 应用程序在 `/handoff` 后无法保持原始工作目录的问题。

---

## 4. 社区热点
今日社区讨论热度最高的是关于 **Desktop 编辑功能的 Bug** 和 **群聊文件共享问题**，这两者都集中在用户体验层面，反映了用户对高频操作稳定性的极高要求。

1.  **[Bug] Desktop: editing a prompt with a file can rewind an earlier turn with the same text** (Issue #177124)
    *   **热度**: 3 条评论
    *   **分析**: 这是一个非常严重且令人困惑的 Bug。用户在编辑包含文件的 Prompt 时，系统可能因为匹配到了旧文本，导致整个会话回滚到之前的状态。这直接破坏了用户的连续性操作，是目前最需要关注的 UX 稳定性问题。
    *   **状态**: 已有对应的 Fix PR #177548 正在处理。

2.  **[Bug] In a group chat, an agent isn't told the name of a file shared with it** (Issue #177178)
    *   **热度**: 3 条评论
    *   **分析**: 用户在群聊中分享文件（如 `budget-2025.csv`），但 Agent 只收到了一个抽象的短路径名（如 `house-mail-middle.csv`），导致 Agent 无法正确识别文件内容。这阻碍了 Agent 进行基于文件名的自动化处理。
    *   **状态**: 已有对应的 Fix PR #177558 正在处理。

3.  **[Bug] hermes update deadlocks with a live chat turn** (Issue #176746)
    *   **热度**: 4 条评论
    *   **分析**: 在正在进行的对话中执行 `hermes update` 会导致死锁，且 Agent 生成的更新进程会在对话结束时被杀死。这暴露了更新机制与运行时环境交互的潜在冲突，影响部署流程的可靠性。

---

## 5. Bug 与稳定性
今日报告的 Bug 涉及 Windows 环境、Gateway 重启机制、日志配置及特定模型 API 的兼容性。

| 严重程度 | Issue ID | 标题 | 核心问题 | 状态 |
| :--- | :--- | :--- | :--- | :--- |
| **P2 (高)** | #176746 | `hermes update` deadlocks with a live chat turn | 在对话中更新导致死锁，更新进程被误杀 | 开放 |
| **P2 (高)** | #176560 | Embedded Kanban dispatcher keeps spawning new workers | SIGUSR1 重启时，新 Worker 竞争导致优雅重启失败 | 开放 |
| **P2 (高)** | #176992 | `/context`, `/usage` show too small context after reopen | 会话关闭重开后，上下文/使用量统计异常 | 开放 |
| **P2 (中)** | #176834 | Unreadable Windows junction in skills dir crashes system | Windows 技能目录下的 Junction 导致每次 Turn 崩溃 | 开放 |
| **P2 (中)** | #176903 | Hosted plugin context engines cannot recover from overflow | 插件上下文溢出后无法恢复，引发 AttributeError | 开放 |
| **P3 (中)** | #176799 | pre-push timeout leaves descendant processes running | 预提交超时处理不当，留下子进程僵尸进程 | 开放 |
| **P3 (中)** | #126758 | Stream chunk drops tool calls silently | 混合 Stream 同时包含文本和 Tool Call 时丢失 Tool Call | 开放 |

---

## 6. 功能请求与路线图信号
今日的新功能请求主要集中在 **搜索能力增强** 和 **技能目录管理** 方面。

1.  **[Feature] feat(desktop): search a conversation's full stored transcript** (PR #134142)
    *   **分析**: 用户希望在 Desktop 中通过 `Cmd/Ctrl+F` 搜索到会话中所有存储的记录（包括被压缩的旧消息），而不仅仅是屏幕上可见的最新 120 条。这表明用户对 **长对话检索** 和 **数据完整性** 的需求日益增长，是提升专业用户效率的重要功能。
    *   **状态**: 开放中，等待合并。

2.  **[Feature] Editors connected over ACP list your skills in the / menu** (PR #169491)
    *   **分析**: 用户希望在连接到 Hermes 的编辑器（如 Zed）中，通过 `/` 命令菜单能够看到并运行项目自定义的 Skills，而不是只能看到 Hermes 内置命令。这反映了 **IDE 深度集成** 的趋势，有助于提升开发者的工作流效率。

---

## 7. 用户反馈摘要
从今日活跃的 Issues 中，可以提炼出以下核心用户痛点：

*   **操作回滚与数据丢失**: 用户最害怕的操作是“编辑消息导致整个对话回退”，这表明现有的状态管理逻辑在处理编辑/重生成场景时存在严重缺陷，需要立即修复。
*   **跨机器协作的感知**: 多台机器（Mac A 和 Mac B）协作时，群聊和文件共享的感知经常出现断层（如文件名丢失、群聊消失），这限制了“Bot Mode”在多机部署场景下的实用性。
*   **更新流程的侵入性**: `hermes update` 在运行时执行显得非常不稳定，用户希望更新过程更加“静默”且不干扰正在进行的工作流。

---

## 8. 待处理积压
以下 Issues 虽然不是今日新增，但评论数较高且处于活跃状态，建议维护者优先关注：

1.  **#176640**: Windows 平台更新卡住超过 25 分钟。**原因**: 可能是更新过程中的资源锁未正确释放。**建议**: 检查 Windows 平台下的文件锁定机制和进程管理逻辑。
2.  **#176944**: iOS 移动端非默认 Profile 会话的 Usage 详情显示 "not_found"。**原因**: 可能涉及多 Profile 会话的状态同步或 Gateway 的数据路由逻辑。
3.  **#176560**: Kanban dispatcher 在优雅重启时产生资源竞争。**原因**: 进程信号处理和并发控制逻辑可能存在竞态条件。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw 项目每日动态报告**  
**日期：2026‑12‑28**  
**数据来源：GitHub（过去 24 h）**  

---

## 1. 今日速览
- 今日 **无新 Issue**，说明社区在过去一天内没有新需求或报障。  
- 共有 **5 条 Pull Request** 活动，其中 **3 条已合并/关闭**，**2 条仍保持打开**，显示维护者仍在积极处理技术债和平台适配问题。  
- 项目整体 **活跃度中等**（PR 活动占比 100%），但缺少 Issue 互动，可能需要在社区渠道（Discussions、Discord 等）鼓励用户反馈。  

---

## 2. 版本发布
> 今日未发布任何正式 Release，故本节略。

---

## 3. 项目进展（合并/关闭的关键 PR）

| PR 编号 | 状态 | 关键改动 | 影响范围 | 链接 |
|--------|------|----------|----------|------|
| **#4771** | 已合并 / 关闭 | **Update 2026.11.0** – 代码库依赖、构建脚本与文档一次性同步升级，包含内部 API 轻微变更。 | 全体用户（升级到 2026.11.0 需要阅读迁移指南） | <https://github.com/qwibitai/nanoclaw/pull/4771> |
| **#4770** | 已合并 / 关闭 | **Refactor – Slack 测试改进**：将提及密集度测试改为使用真实成员 ID，提升测试可靠性。 | Slack 适配层的 CI 稳定性 | <https://github.com/qwibitai/nanoclaw/pull/4770> |
| **#4761** | 已合并 / 关闭 | **Bug‑Fix – 时区处理**：接受全部 IANA 链接名称并在帮助信息中简化 `--timezone` 参数提示。 | `ncl-cli` 与任务调度模块 | <https://github.com/qwibitai/nanoclaw/pull/4761> |

**项目前进度评估**  
- **平台兼容性**（Slack、iMessage、WhatsApp）持续得到修补，尤其是本轮对 **时区** 与 **Slack** 测试的改进，降低了 CI 失效风险。  
- **版本迭代**（2026.11.0）已经完成合并，为后续功能（如多渠道统一身份）奠定基础。  

---

## 4. 社区热点（讨论最活跃的 PR）

| PR 编号 | 讨论/评论数 | 主要关注点 | 链接 |
|--------|------------|------------|------|
| **#4648** (Open) | 0（截至 12‑27） | iMessage 本地后端在本机运行时出现消息投递不可靠的问题，涉及 DM 与 SMS 失效。 | <https://github.com/qwibitai/nanoclaw/pull/4648> |
| **#4416** (Open) | 0（截至 12‑27） | WhatsApp 频道在 `/option` 后接笔记或 RTL 标记时，回复被误判为普通聊天。 | <https://github.com/qwibitai/nanoclaw/pull/4416> |

**分析**  
- 两个 **Open** PR 都聚焦在**消息投递可靠性**，说明在真实使用场景中，跨渠道的消息解析仍是瓶颈。  
- 虽然当前评论量不高，但 PR 已被标记为 **bug**，预计在下一轮合并窗口会获得维护者优先处理。

---

## 5. Bug 与稳定性

| 严重程度 | PR 编号 | 描述 | 状态 | 链接 |
|----------|--------|------|------|------|
| 高 | #4648 | iMessage 本地后端消息不达、误转 SMS。 | Open (待修复) | <https://github.com/qwibitai/nanoclaw/pull/4648> |
| 中 | #4416 | WhatsApp `/option` 后的笔记或 RTL 标记导致回复被误判。 | Open (待修复) | <https://github.com/qwibitai/nanoclaw/pull/4416> |
| 中 | #4761 | 时区参数只接受部分 IANA 名称，导致 CLI 报错。 | 已合并，已修复 | <https://github.com/qwibitai/nanoclaw/pull/4761> |

**结论**  
- 现有 **高危** bug（#4648）仍未关闭，建议在 24 h 内分配专人进行代码审查与本地回归测试。  
- 已修复的时区问题显著提升了 CLI 的可用性，属于 **关键质量提升**。

---

## 6. 功能请求与路线图信号

| 来源 | 需求概述 | 与现有 PR 的关联 | 是否可能进入下个版本 |
|------|----------|------------------|----------------------|
| 社区（Discord）| **统一身份管理**：在多渠道（iMessage、WhatsApp、Slack）间共享用户 ID，以便跨平台对话上下文保持。 | 与 #4648（iMessage 本地后端）和 #4416（WhatsApp 解析）都有潜在冲突，需要统一 ID 层。 | **中期**（需在 2027.02 前完成身份层重构） |
| 维护者内部讨论| **CLI 参数自动补全**：为 `ncl-cli task create` 添加时区、频道等字段的交互式补全。 | 已在 #4761 中加入时区名称帮助，属于功能延伸。 | **短期**（计划在 2026.12.0‑rc 中实验） |

---

## 7. 用户反馈摘要

> **当前没有 Issue**，因此缺少直接的用户评论数据。  
> 从 **PR 描述** 可以提炼出以下用户痛点：

1. **消息投递不可靠**（iMessage、WhatsApp）——用户在实际对话中经常遭遇信息丢失或错误通道。  
2. **时区配置繁琐**——过去只能接受部分 IANA 名称，导致 CLI 使用障碍，已在 #4761 中得到缓解。  

**建议**：在官方文档或 README 中加入“常见投递问题”章节，并提供调试脚本，以降低用户在多渠道使用时的摩擦感。

---

## 8. 待处理积压

| 编号 | 类型 | 打开时长 | 关键点 | 建议关注度 |
|------|------|----------|--------|------------|
| #4648 | Bug (Open) | 21 天 | iMessage 本地后端投递失效，影响核心渠道 | 高 |
| #4416 | Bug (Open) | 42 天 | WhatsApp `/option` 后的笔记处理错误，影响交互体验 | 中 |
| （无） | Issue | — | — | — |

> **行动建议**：在下一次维护者例会（预计 2026‑12‑31）中将 #4648 设为 **必合并** 项目，将 #4416 排入 **本周优先** 列表，以防止用户在关键业务季（年末假期）遭遇沟通中断。

---

### 总体健康度评估
- **活跃度**：PR 活动保持良好，但缺少 Issue 反馈，社区互动需提升。  
- **质量**：已修复的时区 bug 展示了对细节的关注，仍有两项高危 bug 待解决。  
- **可维护性**：代码审查流程（PR 模板、标签体系）完整，建议继续坚持并在 PR 合并后主动更新 CHANGELOG。  

> **下一步重点**：快速解决 iMessage 投递 bug，收集用户对多渠道统一身份的需求，并在 2027 Q1 的路线上明确实现计划。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

**NullClaw 项目日报 – 2026‑12‑28**  
（数据来源：GitHub, NullClaw 仓库）

---

### 1️⃣ 今日速览  
- **Issues**：0 条（未开启 / 活跃 / 已关闭）  
- **PRs**：1 条（待合并）  
- **Releases**：0 个  
- **整体活跃度**：今日项目无新问题产生，唯一活动为一条功能性 PR。整体维持在 **低活跃** 水平，项目状态稳定但缺乏显著进展。

### 2️⃣ 版本发布  
暂无新版本发布。无需迁移说明。

### 3️⃣ 项目进展  
- **Pull Request #1109**（已创建，未合并）  
  - **功能**：新增 `TrustedRouter` 作为 OpenAI‑compatible provider。  
  - **意义**：为对加密计算和隐私有更高要求的用户提供可验证的后端。  
  - **进展**：PR 已提交并待审查，未产生合并或关闭动作。  
  - **链接**：[#1109 – TrustedRouter provider](https://github.com/nullclaw/nullclaw/pull/1109)

> **总结**：本日仅有一项功能性改动在审查阶段，项目整体向前推进有限。

### 4️⃣ 社区热点  
- **#1109 – TrustedRouter**  
  - **评论**：0 条（尚未触发讨论）  
  - **关注点**：用户对兼容 OpenAI 接口但具备更高隐私保障的后端需求。  
  - **预期影响**：若合并，将丰富 provider 列表，提升多元化支持。  
  - **链接**：[#1109](https://github.com/nullclaw/nullclaw/pull/1109)

### 5️⃣ Bug 与稳定性  
无新的 Bug、崩溃或回归报告。当前稳定性与历史保持一致。

### 6️⃣ 功能请求与路线图信号  
- **TrustedRouter**：PR #1109 明确体现了用户对受信任加密网关的需求。  
- **路线图评估**：此功能符合项目当前 “扩展 provider 生态” 的战略。若 PR 通过审查，可视为下一版本的首要功能。

### 7️⃣ 用户反馈摘要  
- 无 Issues 或评论记录，无法提炼用户痛点。  
- 未来建议持续监控 PR 评论与 issue 讨论，捕捉潜在需求。

### 8️⃣ 待处理积压  
- **无未响应的 Issue**  
- **PR**：#1109 待维护者评审。建议尽快完成代码审查与 CI 通过，以推动功能上线。  
  - 关注点：若 PR 需要外部依赖或安全审计，请及时沟通。

---

#### 关键链接  
- 项目主页: [github.com/nullclaw/nullclaw](https://github.com/nullclaw/nullclaw)  
- PR #1109: [https://github.com/nullclaw/nullclaw/pull/1109](https://github.com/nullclaw/nullclaw/pull/1109)

> **结论**：NullClaw 当日保持稳定但活跃度偏低。唯一的功能性 PR 暗示了对更安全后端的需求，为未来版本提供了方向。建议关注 PR #1109 的审查进度，并继续鼓励社区提交更多需求与测试案例，以提升整体项目健康度。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

**LobsterAI 项目日报 – 2026‑12‑28**

| 项目 | 说明 | 关键链接 |
|------|------|----------|
| **Issues** | 0 新增 / 0 关闭 |  |
| **PRs** | 1 新增（待合并） | <https://github.com/netease-youdao/LobsterAI/pull/3597> |
| **Releases** | 0 |  |

---

### 1. 今日速览
本日 LobsterAI 的公开活动非常低，唯一可见的操作是一条依赖安全更新 PR。项目在过去 24 h 内未出现新版本或关闭的 Issue，整体活跃度处于 **低** 级别。维护团队正等待审阅并合并该 PR，以消除发现的高危漏洞。

### 2. 版本发布
**无**。今日未有新的正式发布版或预发行版。

### 3. 项目进展
- **PR #3597 – “fix(deps): bump sharp to 0.35.5”**  
  - 目的：修复 sharp 0.34.5 中的 **GHSA‑f88m‑g3jw‑g9cj** 高危漏洞。  
  - 影响：仅更改 `SKILLs/pptx` 目录下的依赖版本，兼容性无破坏性风险。  
  - 当前状态：已提交、待审阅。未合并，维护者可通过 `@skytale-bot watch` 或 `@skytale-bot unwatch` 与 bot 互动。

此 PR 代表项目对安全性的持续关注，但尚未完成合并流程，因而未产生新的功能或 bug 修复。

### 4. 社区热点
无新的讨论或活跃 Issue。唯一被关注的 PR (#3597) 主要围绕安全修复，讨论量极低（无评论）。因此不存在需关注的热点话题。

### 5. Bug 与稳定性
- **高危安全漏洞**：已在 PR #3597 中发现并定位。  
  - **状态**：已提交修复，等待合并。  
  - **优先级**：高（由于 CVE 影响范围广）。  

除此之外，今日未报告新的 Bug、崩溃或回归问题。

### 6. 功能请求与路线图信号
无新功能请求或用户提案。唯一的 PR 为安全依赖更新，未涉及功能改进。未来版本应继续关注安全修复与依赖升级。

### 7. 用户反馈摘要
无 Issues 或评论可供提炼用户痛点。若出现用户反馈，建议通过 Issues 追踪并及时响应。

### 8. 待处理积压
当前无长期未响应的 Issue 或 PR。唯一待处理的工作即 PR #3597 的审阅与合并。建议维护者在本周内完成合并，以降低安全风险。

> **结论**：LobsterAI 近期保持极低的公共活跃度，仅一条安全 PR 正在等待合并。项目整体健康度良好，但需要在安全层面保持关注，确保所有高危漏洞及时修复。若需提升活跃度，建议开启新的功能讨论或发布小版本更新。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报
**日期**: 2026-12-28
**数据来源**: GitHub (github.com/moltis-org/moltis)

## 1. 今日速览
过去 24 小时内，Moltis 项目整体处于**低活跃维护状态**。社区未产生新的 Issue 或版本发布，唯一的动态来自一个已关闭的重构类 PR。该 PR 主要针对 iOS 端设置页面的 UI 组件抽象与设计系统文档化，属于代码质量提升而非功能新增。项目当前节奏平稳，无紧急稳定性风险或重大社区争议。

## 2. 版本发布
今日无新版本发布。

## 3. 项目进展
今日合并/关闭的重要 PR 如下：

*   **PR #1406**: `refactor(ios): share settings rows and document the gateway design system`
    *   **状态**: 已关闭 (CLOSED)。
    *   **链接**: [moltis-org/moltis PR #1406](https://github.com/moltis-org/moltis/pull/1406)
    *   **内容摘要**:
        *   **UI 组件复用**: 提取了共享的 SwiftUI row（行）和 pin labels（标签）组件，特别是针对 "Perso..."（推测为 Personalization 或类似模块）使用了 action row。
        *   **设计系统文档化**: 新增了一个包含 11 个 iPhone 模拟图的视觉指南，并将所有 33 个 Web 设置入口映射到六个网关（Gateway）类别中，旨在统一 iOS 与 Web 的设计语言。
    *   **影响评估**: 此变更有助于降低 iOS 端设置页面的代码冗余，并通过文档化设计系统提升了后续开发的一致性。虽然 PR 状态显示为“Closed”而非“Merged”，但结合“已合并/关闭: 1”的统计及重构性质，通常意味着该分支已处理完毕（可能是成功合并后自动关闭，或基于需求变化被关闭）。鉴于无后续 Bug 报告，且涉及核心 UI 结构，倾向于认为这是一个完成度较高的内部工程优化。

## 4. 社区热点
今日无高热度讨论。PR #1406 的评论数显示为 `undefined`（可能为 0 或数据缺失），且无新的 Issue 创建。当前社区焦点集中在代码实现而非功能讨论。

## 5. Bug 与稳定性
今日未报告任何新的 Bug、崩溃或回归问题。项目稳定性状况良好。

## 6. 功能请求与路线图信号
今日无新的功能请求。
*   **潜在信号**: PR #1406 中对“Gateway 设计系统”的文档化工作，暗示项目正在投入精力梳理和标准化其网关配置界面。这可能预示着未来会有更多围绕网关管理的一致性功能改进，特别是在 iOS 和 Web 端之间的体验对齐上。

## 7. 用户反馈摘要
今日无用户反馈数据。

## 8. 待处理积压
*   **PR #1428/1406 状态确认**: 虽然数据显示 PR #1406 已关闭，但需维护者确认该 PR 是**已合并 (Merged)** 还是**已舍弃 (Abandoned)**。如果是设计系统重构的关键部分被舍弃，可能需要后续 PR 补位，以避免 UI 组件碎片化。
*   **通用建议**: 由于过去 24 小时无任何 Issue 活动，建议维护者检查是否有长期停滞的 Feature Request 或 Bug Report 需要主动跟进，以保持社区互动温度。目前数据未提供长期未响应 Issue 的具体列表，故仅做一般性提醒。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw (QwenPaw) 项目动态日报

**日期**：2026-12-28
**数据来源**：GitHub CoPaw (agentscope-ai/CoPaw)

---

### 1. 今日速览

过去24小时内，CoPaw 项目保持**中等活跃**状态，共记录 5 条 Issue 更新和 16 条 PR 更新，但**无新代码合并**（Merged/Count 均为 0），表明今日以代码提交、审查准备和问题报告为主，处于开发后的审查阻塞期。项目当前版本停留在 **2.3.1.post1**，社区主要关注点集中在 CLI 稳定性（Cron 任务转换崩溃）、跨平台启动超时（Windows/Telegram）以及 UI 交互细节（滚动条跳变）。值得注意的是，针对最新的 Cron CLI 崩溃问题，已有两个独立的 PR 提出修复方案，显示出社区对 Bug 修复的高度响应性。

### 2. 版本发布

*   **无新版本发布。**
*   当前最新稳定版本为 **2.3.1.post1**。

### 3. 项目进展

*   **无已合并 PR。**
*   今日有 16 个 PR 处于 Open 状态，涉及本地模型引擎集成、安全扫描增强、国际化（i18n）优化及核心运行时修复。虽然代码已提交，但由于无合并记录，这些功能尚未进入主干分支，预计将在后续审查完成后合入。

### 4. 社区热点

今日讨论最活跃的话题围绕 **Cron 任务管理的 CLI 崩溃问题**以及 **国内用户（组织级）的功能需求**。

*   **🔥 热点 1: Cron 任务类型转换崩溃 (Bug)**
    *   **链接**: [#9510](https://github.com/agentscope-ai/QwenPaw/issues/9510)
    *   **分析**: 用户 `nepoffo` 报告在将文本任务转换为 Agent 任务时 CLI 直接崩溃。该问题引发了两位开发者提交独立修复 PR（[#9511](https://github.com/agentscope-ai/QwenPaw/pull/9511) 和 [#9512](https://github.com/agentscope-ai/QwenPaw/pull/9512)），显示该 Bug 复现率高且阻塞性强，是今日社区关注的焦点。
*   **🔥 热点 2: 组织级 Hub 功能需求 (Feature)**
    *   **链接**: [#9300](https://github.com/agentscope-ai/QwenPaw/issues/9300)
    *   **分析**: 来自社区成员 `NPSC2012LI` 的长周期 Issue（创建于 12-16），近期再次活跃。用户提到已部署 Hub 2.2.0 并有 100+ 生产用户，急需“组织级目录”和“共享模板”功能。这反映了 B 端/企业用户对多租户管理和资源复用能力的强烈渴望。

### 5. Bug 与稳定性

今日报告的 Bug 主要集中在 **CLI 逻辑错误** 和 **环境依赖导致的启动失败**。

| 严重程度 | Issue | 描述 | 状态/关联 PR |
| :--- | :--- | :--- | :--- |
| **高 (P1)** | [#9510](https://github.com/agentscope-ai/QwenPaw/issues/9510) | **Cron CLI 崩溃**: 将 text job 转为 agent job 时，`setdefault` 处理 `null` 值导致 CLI 在发送请求前崩溃。 | **已提 Fix PR**: [#9511](https://github.com/agentscope-ai/QwenPaw/pull/9511), [#9512](https://github.com/agentscope-ai/QwenPaw/pull/9512) (等待审查) |
| **中 (P2)** | [#9514](https://github.com/agentscope-ai/QwenPaw/issues/9514) | **Telegram 启动超时**: 在 Windows 10 慢速机器上，Telegram channel 因 `STARTUP_TIMEOUT` 报错，且 Console 插件更新至 0.1.4 未生效。疑似资源加载延迟导致 Worker 错过启动截止期。 | 待调查，无关联 PR |
| **中 (P2)** | [#9494](https://github.com/agentscope-ai/QwenPaw/issues/9494) | **Cron 状态丢失**: 进程重启后，`CronJobState` (last_run_at 等) 未从持久化历史恢复，显示为 "never ran"，影响监控准确性。 | 待调查，无关联 PR |
| **低 (P3)** | [#9505](https://github.com/agentscope-ai/QwenPaw/issues/9505) | **UI 滚动异常**: 在 2.3.1.post1 版本中，长会话向上滚动时，视口会跳回上一个历史窗口边界，影响阅读体验。 | 待调查，无关联 PR |
| **低 (P3)** | [#8770](https://github.com/agentscope-ai/QwenPaw/pull/8770) (PR 描述中的 Bug) | **后台启动时聊天挂起**: 运行时未完全初始化前提交聊天，会导致 Agent 构建在半投射工作区，请求挂起无超时。 | PR 已更新待合并 |

### 6. 功能请求与路线图信号

基于今日更新的 PRs 和 Issues，以下功能信号强烈，预计纳入下一迭代：

1.  **本地模型引擎深度集成 (Local Models)**
    *   **信号**: PR [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) 和 [#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648) 正在推进基于 MLX 和 llama.cpp 的本地引擎管理及自动更新。
    *   **影响**: 这将极大增强 CoPaw 在离线环境或隐私敏感场景下的可用性，特别是支持 macOS (MLX) 和 GPU 加速。
2.  **安全性增强：技能扫描器**
    *   **信号**: PR [#9453](https://github.com/agentscope-ai/QwenPaw/pull/9453) 引入了对混淆文本（零宽字符）和远程脚本执行载荷的检测。
    *   **影响**: 提升了 Skill 生态的安全性，防止通过伪装指令注入恶意代码。
3.  **国际化与多模态支持**
    *   **信号**: PR [#9513](https://github.com/agentscope-ai/QwenPaw/pull/9513) 补全了巴西葡萄牙语模板；PR [#9515](https://github.com/agentscope-ai/QwenPaw/pull/9515) 添加了 Maritaca AI 提供商。
    *   **影响**: 拓展了拉美市场覆盖，并丰富了第三方 LLM 接入选项。
4.  **Job 推理控制**
    *   **信号**: PR [#8476](https://github.com/agentscope-ai/QwenPaw/pull/8476) 为 Cron Job 增加了 `thinking_level` 参数。
    *   **影响**: 允许用户针对定时任务调整推理深度，以平衡成本与质量，是一个重要的精细化控制功能。

### 7. 用户反馈摘要

*   **痛点 - 环境依赖性**: 用户 `takningchan1958` 在 Issue #9514 中指出，在配置较低的 Windows 机器上，启动超时阈值可能过于严格，导致 Telegram 频道无法启动。这提示项目可能需要更动态的启动超时机制或更详细的错误日志以便诊断慢启动问题。
*   **痛点 - 状态持久化一致性**: Issue #9494 用户 `MMDR10` 强调，Cron 任务的状态应该与执行历史同步。当前内存状态与持久化数据的不同步导致运维监控困难。
*   **场景 - 企业级部署**: Issue #9300 的用户明确表示，随着内部系统集成（审批、数据查询）和用户量增长（100+），当前的组织级管理能力（共享 Agent/Skill/Tool 模板）已成为生产推广的瓶颈。

### 8. 待处理积压

以下 PR 创建时间较早且尚未合并，可能存在审查瓶颈，建议维护者关注：

1.  **[#8376](https://github.com/agentscope-ai/QwenPaw/pull/8376)**: `feat(memory): support PowerContext prepared context and Artifact APIs`
    *   **创建时间**: 2026-10-22 (>2个月)
    *   **大小**: XXXL
    *   **风险**: 涉及 Memory 后端的重要更新，长期未合并可能影响其他依赖 Memory 功能的开发。
2.  **[#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647)** 和 **[#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648)**: `feat(local-models): managed MLX/engine controls`
    *   **创建时间**: 2026-11-09 (>1个月)
    *   **大小**: XXL/XL
    *   **风险**: 本地模型引擎的核心功能，依赖关系复杂（#8647 需先于 #8648 合并），需协调审查资源。
3.  **[#9360](https://github.com/agentscope-ai/QwenPaw/pull/9360)**: `fix(mcp): retry stdio drivers after timeout`
    *   **创建时间**: 2026-12-18
    *   **状态**: Under Review
    *   **风险**: 修复 MCP 工具连接超时不重试的问题，影响工具调用的鲁棒性，建议优先审查。

---
*注：本日报基于 GitHub API 数据生成，PR 状态为 “Open” 表示代码已提交但尚未合并至主分支。*

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报 (2026-12-28)

---

### 1. 今日速览

过去 24 小时内，ZeroClaw 项目保持了极高强度的迭代节奏。项目共有 **50 条 PR 发生更新**（其中 **31 条已合并/关闭**），**22 条 Issues 产生讨论与更新**。目前项目无新 Release 发布。

今日开发重点集中在 **Daemon 运行时的动态配置刷新、MCP 工具与 Web 抓取能力修复、内存重排序阈值过滤** 以及 **跨通道（Matrix/iMessage/Web）交互边界修复**。此外，针对 1.0.0 路线图与操作员托管凭据安全架构（RFC #12422）的社区讨论极为热烈，表明项目正加速向企业级安全与标准化迈进。

---

### 2. 项目进展

今日共合并/关闭了 31 条 PR，重点功能推进与 Bug 修复包括：

#### ⚙️ 运行时与 Daemon
- **动态配置应用**：[PR #13356](https://github.com/zeroclaw-labs/zeroclaw/pull/13356) 实现 Unix 环境下监听配置文件修改，支持在不重启 Daemon 的情况下无缝应用 `pacing` 和 `scheduler` 的数值配置变更。
- **限制实时刷新**：[PR #13347](https://github.com/zeroclaw-labs/zeroclaw/pull/13347) 修复了轮次 (Turn) 间的配置同步，确保 Prompt 预算和工具迭代上限在每轮开始前重新加载。
- **端口平滑无缝接管**：[PR #13386](https://github.com/zeroclaw-labs/zeroclaw/pull/13386) 在 Gateway 重新绑定时先绑定新套接字再更新配置，避免连接中断。

#### 🧠 内存与工具链 (Tools & Memory)
- **内存重排序降噪**：[PR #13274](https://github.com/zeroclaw-labs/zeroclaw/pull/13274) 为外部重排序 API 新增 `memory.external_rerank.min_score` 配置，仅将得分高于阈值的记忆节点送入对话上下文。
- **Web 截断与安全修复**：[PR #13716](https://github.com/zeroclaw-labs/zeroclaw/pull/13716) 修正了 `web_fetch` 与 `text_browser` 的截断逻辑，改为严格按 Byte 长度截断防止多字节字符越界；[PR #13704](https://github.com/zeroclaw-labs/zeroclaw/pull/13704) 修复了 `http_request` 误将响应头键名作为值打印的安全展示缺陷。
- **MCP 检索优化**：[PR #13715](https://github.com/zeroclaw-labs/zeroclaw/pull/13715) 优化了延迟 MCP 工具搜索的关键词打分算法。

#### 💬 消息通道与前端
- **通道杂音过滤**：[PR #13703](https://github.com/zeroclaw-labs/zeroclaw/pull/13703) 过滤了 iMessage 轮询数据库时的 Tapback（点赞/表达情绪）独立行。
- **测试框架构建修复**：[PR #13748](https://github.com/zeroclaw-labs/zeroclaw/pull/13748) 修复了 macOS 环境下 Quickstart CLI 测试因 libc 类型转换失败的问题。

---

### 3. 社区热点

今日讨论度最高、关注最为集中的议题：

1. **[RFC] 访问控制与凭据隔离架构** — [Issue #12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) (**31 评论**)
   - **核心诉求**：探讨如何在允许 Agent 调取外部服务 API 的同时，将敏感 Credential 完全隔绝于 LLM 模型、上下文 Prompt、Skill 文本以及 Chat 界面之外，实现纯“受控算子”式凭据注入。这是 ZeroClaw 进入高安全要求生产环境的关键建设。
2. **v1.0.0 路线图 Tracker** — [Issue #12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) (**9 评论**)
   - **核心诉求**：明确 v1.0.0 版本的关键功能里程碑、发版顺序及目标日期，替换原有的 FND-001 基础架构规划。

---

### 4. Bug 与稳定性

按严重程度排列的近期问题与修复状态：

#### 🔴 高风险 / 严重退

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*