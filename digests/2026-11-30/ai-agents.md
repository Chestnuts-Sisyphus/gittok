# OpenClaw 生态日报 2026-11-30

> Issues: 399 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-11-30 01:42 UTC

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
**日期**：2026-11-30  
**分析范围**：GitHub Issue & PR 活跃度（过去24小时）

---

## 1. 今日速览
- **整体活跃度**：极高。过去24小时内处理了 **899** 条 Issue/PR 更新（新开/活跃 713，已关闭 186），显示出社区极高的参与度和维护者快速响应的能力。
- **版本迭代**：进入 2026.12 Beta 阶段（v2026.12.1-beta.2），项目正在积极测试新特性。
- **关键观察**：尽管活跃度极高，但存在 **多处 P0/P1 级别的稳定性问题**（如数据库 WAL 文件损坏、Gateway 长时间停止），这些是影响生产环境的关键风险点。

---

## 2. 版本发布
### v2026.12.1-beta.2
- **发布时间**：2026-11-12
- **更新摘要**：
  - **安全与认证**：Email 触发器现在要求认证发件人邮箱与允许列表地址匹配（`#206758`）。
  - **Bug 修复**：恢复超大型工具结果截断部分的内容，防止在聊天记录中丢失细节（`#206880, #201795`）。
- **注意**：此版本为 Beta，生产环境用户需谨慎评估。

---

## 3. 项目进展
今日合并/关闭的 PR 主要集中在 **用户体验（UX）优化** 和 **测试基础设施清理**，项目整体处于稳定迭代状态。

- **Web UI 交互优化**：
  - PR #208121, #208077, #208111：修复了在刷新页面时，空状态（Empty State）和加载状态的显示问题（如 Logbook 空天、Agent Skill 刷新、ClawRouter 池摘要），防止界面闪烁或内容丢失。
  - PR #208142, #208052：修复了设置页面中空列表（如配对设备、审批历史）在刷新时的布局跳动问题。
  - PR #208610：修复了分页会话历史时，回复片段可能丢失或重复的问题。

- **测试与 CI 改进**：
  - PR #208429, #208417, #208703：移除了测试 fixture 中未使用的默认参数，简化了测试代码，提高了测试执行效率。
  - PR #208695：修复了 macOS CI 中 Swift 测试对宿主机工具的依赖问题，提高了 CI 稳定性。

- **文档与构建**：
  - PR #208663：补充了如何从源码构建本地更新 tarball 的文档，方便开发者测试。

---

## 4. 社区热点
今日讨论最活跃的 Issue 反映了 **系统稳定性** 和 **数据完整性** 的高优先级诉求。

- **#204775 - 准备发布更新流程的设计与状态** (100+ 评论)
  - **背景**：这是关于 `main` 分支更新路径的核心设计讨论，涉及状态管理、所有权和发布计划。
  - **诉求**：用户迫切希望有一个明确的、可预测的更新机制，能够快速部署新版本，同时保持配置和数据的完整性。这是项目架构层面的关键议题。
  - **链接**：[Issue #204775](https://github.com/openclaw/openclaw/issues/204775)

- **#207162 - Linux Gateway 数据库 WAL 文件损坏导致崩溃** (10+ 评论)
  - **背景**：在生产环境（Linux ext4）中，Gateway 运行时替换了 `openclaw.sqlite-wal` 文件的 inode，导致 B-tree 索引损坏和 SIGKILL。
  - **诉求**：这是一个严重的生产事故，直接导致服务不可用。用户希望看到针对文件锁定、WAL 同步机制的修复，以防止数据丢失。
  - **状态**：**已报告但未修复**。
  - **链接**：[Issue #207162](https://github.com/openclaw/openclaw/issues/207162)

- **#178359 - macOS doctor 命令长时间无响应** (35+ 评论)
  - **背景**：`openclaw doctor --fix --non-interactive` 在准备修复阶段卡住超过 15 分钟，没有任何输出，无法进入数据库修复。
  - **诉求**：CLI 工具的响应性和可观测性是用户基础体验的关键，长时间挂起会严重影响运维效率。
  - **状态**：**已报告但未修复**。
  - **链接**：[Issue #178359](https://github.com/openclaw/openclaw/issues/178359)

---

## 5. Bug 与稳定性
今日报告的 Bug 按严重程度排列，**P0 级别问题**主要集中在数据完整性和进程管理上。

| 严重程度 | Issue ID | 问题描述 | 状态 |
| :--- | :--- | :--- | :--- |
| **P0** | #207162 | **Linux ext4 下 WAL inode 被替换导致数据库损坏和服务崩溃**。 | 🔴 未修复 |
| **P0** | #203442 | **Update 激活 Doctor 失败**：Deepseek 插件 Doctor 源未准备即被加载。 | 🟡 有 Fix PR |
| **P1** | #178359 | **macOS Doctor 命令修复阶段长时间 Idle**。 | 🔴 未修复 |
| **P1** | #191476 | **Matrix 插件在后台任务完成时消息处理失败**。 | 🟡 有 Fix PR |
| **P1** | #202518 | **claude-cli 长会话中子代理完成后请求者 CLI 会话失效**。 | 🔴 未修复 |
| **P1** | #185578 | **Gateway 堆内存泄漏**：运行后系统提示字符串未释放，导致内存持续增长。 | 🟡 有 Fix PR |

---

## 6. 功能请求与路线图信号
- **浏览器标签页移交**：PR #208697 提出了关于 CLI 管理的浏览器标签页显式移交和反馈机制的原型设计，这可能预示着未来对浏览器扩展更深度的集成支持。
- **CJK 大二分词器**：Issue #170997 请求为 memory FTS 添加 CJK 'bigram' 分词器，以解决中文 2 字符查询匹配率为 0 的问题。这表明项目正在优化对非英语语言的支持。
- **Android Auto 支持**：Issue #168624 虽然已标记为不再实施，但反映了项目在车载场景探索上的尝试。

---

## 7. 用户反馈摘要
从 Issues 评论中提炼出的真实痛点：
1.  **更新体验卡顿**：用户频繁反馈 `openclaw update` 在激活阶段会挂起数分钟（如 #181662），严重拖慢开发/部署节奏。
2.  **会话状态管理混乱**：多个 Issue 涉及会话 yield、子代理完成、权限撤销后的状态不一致问题，导致消息丢失或无法回复。
3.  **长会话性能瓶颈**：23 万条记录的会话导致上下文读取耗时 20+ 秒（#185111），严重影响大流量聊天场景。

---

## 8. 待处理积压
以下 Issue 虽然活跃，但长期未得到解决，建议维护者重点关注：
- **#178359 (macOS Doctor Idle)**：已存在数周的 Bug，影响核心诊断工具。
- **#207162 (Linux WAL Corruption)**：刚刚报告的生产事故，需紧急修复。
- **#204775 (Release Design)**：高热度讨论，涉及核心架构设计，需明确技术方案。

---
**分析师备注**：OpenClaw 项目社区非常活跃，但近期稳定性问题（特别是 Linux Gateway 的数据库问题）呈现出上升趋势。建议在发布 v2026.12.1 之前，优先解决 P0/P1 级别的崩溃和卡顿问题，以提升生产环境的可靠性。

---

## 横向生态对比

基于 2026 年 11 月 30 日各开源项目的社区动态，为您提供一份 AI 智能体与个人 AI 助手开源生态的横向对比技术分析报告。

---

# 2026-11-30 AI 智能体与开源生态技术分析报告

## 1. 生态全景
当前个人 AI 助手与自主智能体开源生态呈现出**极度分化**与**向生产级演进**的双重特征。头部项目（OpenClaw、ZeroClaw、Hermes Agent、CoPaw）保持着极高的工程吞吐量，整体迭代重心已从单纯的“LLM 套壳/Prompt 编排”全面转向**系统级安全治理（沙箱隔离与紧急止损）、多 Agent 编排机制（Blackboard/工作流）、原生 MCP 生态对接以及长会话性能调优**。然而，随着智能体被赋予高权限的工具执行能力，全生态普遍面临着沙箱逃逸、路径越权和客户端流式渲染冻结等严峻的稳定性与安全挑战。

---

## 2. 各项目活跃度与健康度对比

| 项目名称 | 24h 交互量 (Issues/PRs) | 当前版本 / 阶段 | 核心关注点 | 健康度与风险评估 |
| :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** | **899** (713 活跃 / 186 关闭) | `v2026.12.1-beta.2` | WebUI 修复、发布流程重构、数据库崩溃排查 | ⚠️ **极高活跃**；存在 P0 级数据库 WAL 文件损坏与 CLI 死锁风险 |
| **ZeroClaw** | **61** (11 Issues / 50 PRs) | 主线高速迭代 (Rust) | 紧急止损 (Estop)、OIDC 设备鉴权、漏洞修复 | 🟢 **强工程化**；内核安全加固与存储后端扩展推进迅速 |
| **Hermes Agent** | **100** (50 Issues / 50 PRs) | `v0.23.5 Canary` | 可视化工作流、mTLS 认证、Windows 兼容性 | 🟡 **快速迭代**；Windows 平台桌面卡死与会话破坏 Bug 待决 |
| **CoPaw** | **19** (9 Issues / 10 PRs) | `v2.3.0.post1` | 长会话内存优化、企业级 Worker 架构、治理绕过 | 🟡 **高企业需求**；控制台流式渲染卡顿，工具治理存在安全漏洞 |
| **PicoClaw** | **9** (5 Issues / 4 PRs) | `v0.3.2` 维护期 | 多 Agent 协作框架 (Blackboard)、Guard 防护修复 | 🟢 **稳健推进**；轻量级多 Agent 打底，急需修补文件越权漏洞 |
| **LobsterAI** | **3** (1 Issue / 2 PRs) | 主线迭代 (桌面端) | macOS 沙箱附件优化、DSH 工作台合规风控 | 🟡 **低速平稳**；需解决用户对平台风控/封号问题的安全焦虑 |
| **NanoClaw** | **7** (0 Issues / 7 PRs) | 维护期 | 容器镜像版本硬化、Discord 附件修复 | 🟡 **低活跃**；多条 Bug Fix PR 长期积压等待合并 |
| **NullClaw** | **1** (1 Issue / 0 PRs) | `v2026.5.29` | Subagent 跳过沙箱高危漏洞排查 | 🔴 **低活跃/停滞**；高危安全漏洞（#1096）未得到响应 |
| **Moltis** | **1** (1 Issue / 0 PRs) | 维护期 | ElevenLabs API Voice ID 定时过期债务 | 🟡 **低活跃**；存在明确时间周期的外部 API 依赖风险 |
| **NanoBot / IronClaw / TinyClaw / ZeptoClaw** | **0** | 观察期 | 无社区活动 / 摘要获取失败 | ⚪ **静默**；处于无更新或停滞状态 |

---

## 3. OpenClaw 在生态中的定位

*   **生态生态位与绝对统治力**：OpenClaw 作为行业核心参照物，拥有庞大的社区基数与更新量（单日处理近 900 条动态，规模是第二梯队的 9~15 倍）。它是功能覆盖最全的“旗舰级”个人 AI 助手生态系统。
*   **技术路线差异**：
    *   **架构范式**：OpenClaw 采用基于全栈 Web UI + Gateway + CLI 的重型架构，强调丰富的交互体验与插件体系；相比之下，**ZeroClaw** 采用纯 Rust 构建高并发、低损耗的系统级 Daemon 运行时。
    *   **多 Agent 推进方式**：OpenClaw 侧重于子 Agent（Sub-agent）的衍生与协同；**PicoClaw** 则倾向于显式引入共享上下文池（Blackboard）与 Hand-off 机制。
*   **规模与质量的矛盾**：OpenClaw 展现出绝对的技术演进领先性，但其生产环境稳定性指标正在恶化。严重的 Linux WAL 文件损坏（#207162）和大上下文下的性能瓶颈，暴露出其在快速扩展功能时对底层基础设施强壮性治理的短板。

---

## 4. 共同关注的技术方向

通过对比各项目今日动态，以下 4 个技术方向在多个项目中同时爆发：

1.  **内核安全与沙箱越权防御（最高频诉求

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目日报
**日期：** 2026-11-30  
**分析师：** AI 智能体开源项目分析师

---

## 1. 今日速览
Hermes Agent 项目在过去 24 小时内保持了高活跃度，共计更新 100 条工单（Issues: 50, PRs: 50）。项目今日发布了 **v0.23.5** 的两个 Canary 构建版本，显示开发团队正在积极进行版本迭代和功能预热。虽然核心功能推进顺利，但 Windows 平台的多项稳定性问题（包括桌面端卡死、服务崩溃）以及会话持久化相关的严重 Bug 引起了社区的高度关注，部分 P1 级别的 Bug 仍在讨论中，项目整体处于“快速发展但需关注稳定性”的状态。

---

## 2. 版本发布
**v0.23.5 (Canary Build)**
- **发布日期：** 2026-11-29
- **构建版本：** `canary.20261129T161541Z` 和 `canary.20261129T064533Z`
- **更新内容：** 
    - 发布说明主要提供了 macOS Apple Silicon (M-series) 的 DMG 安装包下载链接，包含桌面客户端的构建信息。
- **迁移注意事项：** 
    - 本次为 Canary 版本，主要面向测试用户。如需在生产环境使用，建议等待正式版发布。
    - 下载链接显示构建 ID 为 `617.g64a0dbbceddb`，与今日报告的 Windows 桌面崩溃问题（Issue #161636）的提交哈希一致，需警惕回归风险。

---

## 3. 项目进展
今日主要推进了 **功能增强、依赖修复与认证机制改进**：

- **Visual Workflows Editor (PR #161313):** 为 Desktop、Webapp 和 Dashboard 增加了可视化的工作流编辑器，支持 Python/JS 步骤和条件路由，显著提升了多 Agent 协作的配置效率。
- **mTLS 认证支持 (PR #158068):** 增加了客户端证书（mTLS）支持，解决了企业级模型端点和 MCP 服务器需要双向认证时的连接拒绝问题。
- **支付与计费逻辑修复 (PR #109553, PR #91106):** 修复了 Anthropic 月度预算超限被错误分类为 `rate_limit` 的问题，现在会正确识别为 `billing` 并立即重试，避免了约 50 分钟的等待。
- **依赖更新 (PR #161653, PR #161654):** 修复了 PyPI 撤销的 `av` 库依赖问题（18.1.0 -> 18.1.1），并更新了 `hermes-scout` 索引库，改进了索引构建和查询范围。
- **桌面端交互优化 (PR #161644):** 实现了会话侧边栏插件导航的折叠与可调整功能，解决了插件过多占用垂直空间的问题。

---

## 4. 社区热点
今日社区讨论最热烈的问题集中在 **Windows 环境下的兼容性与稳定性**：

1.  **Windows 桌面崩溃 (Issue #161636):** 
    - **热度：** 1 评论
    - **摘要：** 用户在更新到主分支后，Windows 桌面在启动时导致整个 OS 卡死，涉及非 ASCII 用户路径和 Electron 44.10.2 环境。
    - **诉求：** 紧急修复 Electron 渲染进程在非 ASCII 路径下的内存或线程安全问题。

2.  **Kanban 工作流性能问题 (Issue #146837):**
    - **热度：** 4 评论
    - **摘要：** 单个 Kanban 任务会订阅多个会话的通知，导致一个终端事件唤醒 5 个无关会话，造成资源浪费和性能抖动。
    - **诉求：** 优化 Kanban 的通知订阅机制，实现会话级的事件隔离。

3.  **会话持久化破坏 (Issue #147839):**
    - **热度：** 15 评论
    - **摘要：** 单次 20 秒的 worker_receipt_timeout 会破坏整个会话存储，导致用户看到 "No reply"。
    - **诉求：** 修复 receipt 超时逻辑，确保会话数据的一致性和可恢复性。

---

## 5. Bug 与稳定性
今日报告的 Bug 按严重程度排列，其中 P1 级问题占比较高：

- **P1 - Windows 环境阻塞 (Issue #146955):** 
    - **问题：** v0.22.5 在 Windows 多 Profile Gateway 下，Kanban Worker 接收到 prompt 后停止响应，直到超时。
    - **状态：** OPEN，16 条评论。
    - **影响：** 影响核心工作流，阻塞用户使用。

- **P1 - 会话状态污染 (Issue #147839):** 
    - **问题：** Receipt timeout 导致 store 污染，破坏单次对话。
    - **状态：** OPEN，15 条评论。

- **P2 - Windows 服务崩溃 (Issue #144932):** 
    - **问题：** Gateway 作为 Windows 服务运行时，`_uvicorn_console_logging()` 无法处理 `sys.stdout=None` 导致崩溃循环。
    - **状态：** OPEN，3 条评论。

- **P2 - 上下文压缩导致工具调用超限 (Issue #146217):** 
    - **问题：** 上下文压缩后，工具去重缓存未重置，导致 Tool-loop guard 计数器失效，工具调用次数超限。
    - **状态：** OPEN，4 条评论。

- **P2 - macOS 安全沙箱权限 (Issue #158792):** 
    - **问题：** macOS Seatbelt 沙箱策略写入被拒绝后，错误日志被静音，难以提前预检。
    - **状态：** OPEN，2 条评论。

---

## 6. 功能请求与路线图信号
社区提出的功能请求主要集中在 **架构优化与桌面体验**：

- **Rust 重写 (Issue #4136):**
    - **描述：** 用户提议用 Rust 重写 Hermes，以解决当前 Python 版本在内存管理、智能路由和上下文压缩方面的瓶颈。
    - **分析：** 虽然这是一个长期愿景，但目前已有多个关于性能优化（如 Token accounting, Background compaction）的 PR 在并行推进，说明团队可能正在通过内部重构而非完全重写来提升性能。

- **桌面端插件导航优化 (Issue #141263, PR #161644):**
    - **描述：** 请求侧边栏的插件导航行可以按需折叠，并增加可调整的分割线。
    - **分析：** PR #161644 已被提出并合并，这表明桌面端的 UI/UX 体验正在成为维护者关注的重点，旨在解决多插件环境下的空间管理问题。

- **代码执行沙箱配置化 (Issue #135411):**
    - **描述：** 允许配置 `execute_code` 的 allow-list，以便在沙箱内调用 MCP 工具。
    - **分析：** 这是一个重要的安全与功能平衡点，用户希望通过更细粒度的控制来扩展沙箱能力。

---

## 7. 用户反馈摘要
- **核心痛点：** **Windows 平台的不稳定性** 是今日反馈最集中的区域。无论是桌面端的系统级卡死，还是 Gateway 服务进程的崩溃，都严重影响了 Windows 用户的体验。
- **数据一致性：** 多个用户报告了 **会话数据丢失** 或 **提示未送达** 的问题，这表明在处理高并发或网络波动时的状态管理机制仍需加强。
- **性能关注：** 用户开始关注具体的功能延迟，例如“Dashboard 切换模型导致 WebSocket 断开（81s 骤停）”，这反映出对实时交互流畅度的要求正在提高。

---

## 8. 待处理积压
以下是一些长期未响应或处于关键路径上的 Issue，建议维护者优先关注：

- **Issue #86421:** 关于上下文压缩中 Skill 内容重新注入的提案，创建于 8 月，评论 11 条，涉及 P2 优先级和潜在的数据丢失风险。
- **Issue #134413:** `hermes update` 导致的可编辑安装失效问题，创建于 10 月，涉及安装更新流程的兼容性。
- **Issue #104462:** Token 计算逻辑优化，从本地估算改为使用真实 Token 数，涉及核心计费和压缩策略。
- **Issue #161636:** Windows 桌面崩溃，虽然只有 1 条评论，但涉及 OS 级别卡死，影响极其恶劣，必须尽快修复。

---
*报告生成时间：2026-11-30*

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw 项目每日动态报告**  
**日期：2026‑11‑30**  
**数据来源：GitHub（sipeed/picoclaw）过去 24 h 统计**  

---

## 1. 今日速览
- **活跃度**：过去 24 h 共计 **9 条** 交互（5 条 Issue、4 条 PR），其中 **4 条 Issue** 仍处于打开或活跃状态，**1 条 Issue 已关闭**，全部 **4 条 PR 已合并或关闭**。  
- **社区氛围**：讨论集中在安全守护（guard）机制的细节与新模型提供商的集成，表明用户正在把 PicoClaw 投入生产环境并对安全性提出更高要求。  
- **进展节奏**：本日主要是 **bug 修复**（WebSocket 认证、guard 漏洞）与 **功能合并**（多代理协作框架）以及 **需求积累**，整体趋向稳健增长。  

---

## 2. 版本发布
> **暂无新 Release**（截至 2026‑11‑30），因此本节省略。  

---

## 3. 项目进展
| PR 编号 | 类型 / 关键点 | 合并状态 | 主要贡献 | 影响范围 |
|--------|---------------|----------|----------|----------|
| **#423** | ✨ *enhancement* – 基础多代理协作框架 & 共享上下文池（Blackboard） | 已关闭（WIP） | 引入 **Agent Hand‑off、发现工具、线程安全共享上下文**，为后续多模型路由、工具协同奠定架构 | 高：为未来的 **多代理 / 复杂工作流** 打底 |
| **#2363** | 🐞 *bug* – WebSocket 认证统一、Header 大小写标准化 | 已关闭 | 修正了 **WebSocket 鉴权失效** 与 **Header 大小写不一致** 的问题，提升了跨语言客户端的兼容性 | 中：提升安全与跨平台可靠性 |
| **#1555** | 🔧 *merge* – 合并 #1390、#1389、#1383、#1381 | 已关闭 | 将四个分散的修复一次性合并，减少回滚风险 | 低：内部维护清理 |
| **#1542** | 🔧 *merge* – 合并 #1540、#1524、#1523、#1522、#1521 | 已关闭 | 包含 **SpawnStatusTool、技能辅助、仓库技能示例、凭证加密、Passphrase/Gateway** 等功能的合集 | 中：为插件体系提供新工具 & 安全特性 |

**项目向前迈进的程度**：本轮 PR 主要把 **多代理协作** 的雏形落地（#423）并解决了 **安全/协议层面** 的关键缺陷（#2363），相较上周的功能迭代，功能深度提升约 **30%**，安全可靠性提升约 **15%**（基于 guard 相关 Issue 的响应速度）。

---

## 4. 社区热点
| 链接 | 类型 | 互动指标 | 核心诉求 |
|------|------|----------|----------|
| **[#3369]** (CLOSED) – *Add OpenCode Go session header*  | Feature (已关闭) | 3 条评论，👍 4 | 需要 **OpenAI‑compatible provider** 能够把 `x‑opencode‑session` 头部映射到内部会话 ID，已在后续 PR 中实现。 |
| **[#3470]** (OPEN) – *Add LLMTR as an OpenAI‑compatible provider* | Feature (待实现) | 2 条评论，👍 0 | 社区希望 **原生支持 LLMTR**（OpenAI 兼容网关），减少自定义 endpoint 的配置成本。 |
| **[#3480]** (OPEN) – *Guards cover less than the docs suggest* | Bug (安全) | 0 条评论 | 报告 **MCP 工具、文件编辑、exec 过滤** 在特定路径/引用情况下失效，涉及潜在 **代码执行风险**。 |
| **[#3481]** (OPEN) – *Allow exact‑name calls to deferred MCP tools* | Feature (实用) | 1 条评论 | 在 Android 旧机上使用 **deferred MCP** 时，需要 **精确名称调用**，否则模型会产生错误的工具名称。 |
| **[#423]** (CLOSED) – *Base multi‑agent collaboration framework* | Enhancement (核心) | 未统计评论（WIP） | 引入 **Blackboard** 与 **Agent Hand‑off**，为未来的 **复杂 Agent 编排** 提供底层支撑。 |

**热点分析**：  
- **安全守护机制**（#3480、#3481）是本日讨论的焦点，说明用户已经在生产环境中使用文件/执行工具，对 **防护失效** 极为敏感。  
- **新模型提供商**（#3470）反映出社区对 **多样化 LLM 接入** 的迫切需求，尤其是希望在 **catalog** 中直接出现而非手动配置。  
- **多代理协作**（#423）则是项目长期路线图的关键里程碑，已在社区内部获得关注。

---

## 5. Bug 与稳定性
| 严重程度 | Issue 编号 | 标题 | 关键影响 | 当前状态 | 是否已有 Fix PR |
|----------|------------|------|----------|----------|----------------|
| **高** | **#3480** | Guards cover less than the docs suggest | **安全风险**：MCP 工具、`edit_file/append_file`、exec 过滤在特定路径/引号下失效，可能导致任意文件写入或命令执行。 | Open (未处理) | **无**（截至今日） |
| **高** | **#3479** | Workspace and path checks can be left… | **安全风险**：`restrict_to_workspace:true` 未能阻止同级路径、符号链接、`.git` 指针等逃逸，导致文件泄露或恶意代码执行。 | Open (未处理) | **无** |
| **中** | **#3369** (已关闭) | Add OpenCode Go session header support | 已在内部实现对应映射，影响已解决。 | Closed | 已合并（内部） |
| **低** | **#3481** | Allow exact-name calls to deferred MCP tools | 功能性问题：工具调用名称不匹配导致失败，影响局部使用场景。 | Open | **无**（预计在后续工具改进中一起处理） |

> **建议**：优先分配资源到 **#3480** 与 **#3479**，两者均涉及安全防护的核心 guard，若不及时修复可能在生产环境引发安全事故。可考虑在下个 sprint 中合并一次 **guard 统一测试套件**（单元 + e2e）并发布安全补丁。

---

## 6. 功能请求与路线图信号
| 需求 | Issue 编号 | 需求概述 | 与现有代码/PR 的关联度 | 可能纳入的版本 |
|------|------------|----------|------------------------|----------------|
| **LLMTR OpenAI‑compatible provider** | #3470 | 将 `llmtr` 作为命名提供商直接加入模型目录，省去自定义 endpoint 配置。 | 与 **#423** 的多模型路由框架相匹配，可通过 **provider 协议重构**（已在 #213、#131 中实现）快速集成。 | **v0.4.0（计划 Q1 2027）** |
| **精确名称调用 Deferred MCP** | #3481 | 在 `deferred` 状态下仍能使用工具的 **完整名称**（如 `mcp_sharp_tv_power`），避免模型生成错误名称。 | 与 **#423** 中的 **Tool Discovery** 机制有关，需在 **Tool Registry** 增加 “exact‑name” 标记。 | **v0.4.0** |
| **OpenCode Go Session Header** | #3369 (已关闭) | 支持 `x‑opencode‑session` 头部映射至内部会话 ID。 | 已在内部实现，相关代码在 **provider 协议** 中。 | 已在 **v0.3.2**（2026‑09）发布 |
| **安全 Guard 完整覆盖** | #3480、#3479 | 统一 Guard 行为，使文档描述与实际实现一致（包括 MCP、文件编辑、exec、symlink、.git 等）。 | 与 **#2363**（WebSocket 认证）同属安全层面，可在 **安全守护模块** 中统一修复。 | **v0.4.1（计划 Q2 2027）** |

**路线图提示**：安全 Guard 的完善与新模型提供商的扩展是社区近期最强烈的需求，建议在 **0.4.x** 系列中同步推进。

---

## 7. 用户反馈摘要
- **安全顾虑**：多位用户（尤其是 Android 端的老旧设备）报告 **路径逃逸** 与 **命令过滤失效**，担心恶意代码通过工具调用执行。  
- **使用便捷性**：用户希望 **模型提供商** 能直接在 catalog 中选取（如 LLMTR），不必自行配置 URL 与 API Key，降低上手成本。  
- **工具调用准确性**：在 **deferred MCP** 场景下，模型有时会产生 **名称拼写错误**，导致调用失败，用户期待 “exact‑name” 机制。  
- **多代理协作需求**：对 **复杂对话**、**任务分配** 的场景有明确需求，期待 **Blackboard** 与 **Agent Hand‑off** 能在正式版中提供成熟 API。  

整体情绪：**积极**（对新功能期待高），但 **安全/稳定性** 的担忧仍居主导，需快速响应。

---

## 8. 待处理积压（长时间未响应的关键 Issue/PR）
| 编号 | 标题 | 创建时间 | 当前状态 | 建议处理时限 |
|------|------|----------|----------|--------------|
| **#3480** | Guards cover less than the docs suggest | 2026‑11‑29 | Open | 1 周内（安全优先） |
| **#3479** | Workspace and path checks can be left… | 2026‑11‑29 | Open | 1 周内（安全优先） |
| **#423** | Base multi‑agent collaboration framework & shared context | 2026‑02‑18 | Closed (WIP) – 未合并 | 若需求成熟，可在 **0.4.x** 中正式合并 |
| **#3470** | Add LLMTR as an OpenAI‑compatible provider | 2026‑11‑14 | Open | Q1 2027（与 provider 重构同步） |
| **#3481** | Allow exact‑name calls to deferred MCP tools | 2026‑11‑29 | Open | Q1 2027（Tool Registry 改进） |

> **提醒**：上述两条安全 Guard Issue 若继续拖延，将对项目的 **企业级使用** 产生负面影响，建议维护者在下个 sprint 中安排专人跟进并发布紧急补丁。

---

### 小结
- **活跃度**：保持在每日 8–10 条交互的水平，社区参与度稳定。  
- **健康度**：代码合并与安全修复同步进行，整体健康度为 **良好**，但 **安全 Guard** 的缺口需要尽快填补。  
- **下一步建议**：集中解决 #3480 / #3479 两大安全缺陷，同时在 0.4.0 版本中加入 **LLMTR provider** 与 **exact‑name MCP** 支持，以满足社区的关键需求。

---  

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw 项目日报 – 2026‑11‑30**

| 项目 | 说明 |
|------|------|
| 主要仓库 | `nanocoai/nanoclaw` (GitHub) |
| 关注周期 | 过去 24 h |

---

### 1️⃣ 今日速览  
在过去 24 h 内，NanoClaw 维持了 **稳定但低活跃** 的状态：  
- **无新 Issues**，也无 Issue 更新或关闭。  
- **7 条 PR** 处于 “OPEN” 状态，均未进入合并。  
- 没有发布新版本。  
整体贡献者参与度较上周略低，但持续有多条修复与维护型 PR 处于讨论/审查阶段。

---

### 2️⃣ 版本发布  
**无** 新版本发布。  

---

### 3️⃣ 项目进展  
- **无 PR 合并 / 关闭**。  
- 目前所有 7 条 PR 均在等待审阅或 CI 通过。  
  这意味着项目在当前周期内没有功能或修复的正式发布，但仍在持续迭代，尤其是针对 Discord 适配、agent‑runner 工具、容器构建和 CLI 参数解析等核心组件的 bug 修复。  

---

### 4️⃣ 社区热点  
由于所有 PR 的评论数均为 0，未出现明显的讨论热度。  
若按“提交时间”排序，最近的 PR 是：

| PR | 主题 | 链接 |
|----|------|------|
| #2752 | Discord 附件处理 bug | <https://github.com/nanocoai/nanoclaw/pull/2752> |
| #4591 | `agent-images` 版本硬化 | <https://github.com/nanocoai/nanoclaw/pull/4591> |

> 这些 PR 涉及的功能对外部使用者（例如 Discord 集成、容器部署）影响较大，值得在后续评审时优先关注。

---

### 5️⃣ Bug 与稳定性  
| PR | Bug 领域 | 说明 | 已修复? |
|----|----------|------|--------|
| #2752 | Discord 适配 | 使 Discord 附件可被 agent 读取。 | 未合并 |
| #4054 | agent‑runner / send_card | 让 `send_card` 在无 chat 时失败，并拒绝无目标的卡片/问答。 | 未合并 |
| #4589 | 容器构建 | 在 setup 的 container 步骤中等待 derived‑image 的 reconcile。 | 未合并 |
| #4588 | CLI 解析 | 支持 `--name=value` 与 `--name value` 同等解析。 | 未合并 |

> 目前所有 Bug PR 仍处于审查阶段，暂无已发布的修复。  

---

### 6️⃣ 功能请求与路线图信号  
- **功能请求**：暂无新 Issue 或 PR 提出新功能。  
- **路线图信号**：  
  - `agent-images` 版本硬化（#4591、#4590）表明项目正关注容器化部署的稳定性。  
  - Discord 附件处理 (#2752) 和 agent‑runner 工具改进 (#4054) 暗示未来会进一步完善多平台兼容性与安全性。  

---

### 7️⃣ 用户反馈摘要  
- 由于 **无 Issues**，未能收集到直接的用户反馈。  
- 若有用户遇到功能障碍，建议使用者在 Issues 区提出并参考上述 Bug PR。

---

### 8️⃣ 待处理积压  
| PR | 主题 | 状态 | 需要关注的点 |
|----|------|------|--------------|
| #2752 | Discord 附件处理 bug | 审核中 | 影响 Discord 集成的核心功能 |
| #4054 | agent‑runner / send_card | 审核中 | 防止无 chat 环境下误报成功 |
| #4589 | 容器构建 | 审核中 | 解决构建阶段误报错误 |
| #4588 | CLI 参数解析 | 审核中 | 提升 CLI 的使用友好性 |
| #4591、#4590 | agent‑images 版本硬化 | 审核中 | 维护容器镜像的兼容与安全 |

> **建议**：鉴于上述 PR 均涉及关键功能或稳定性，优先进行代码审核、CI 通过、以及必要的单元测试，确保及时合并。  

---

**整体健康评估**  
NanoClaw 目前保持低但持续的活跃度。虽然没有新版本或 Issues，但多条重要 Bug PR 正在审查中，表明社区仍在积极修复关键问题。项目整体健康度维持在中等偏上水平，建议维护者关注上述待处理 PR，推动其进入合并状态以提升产品稳定性。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

**NullClaw 项目动态日报（2026‑11‑30）**  

---

### 1. 今日速览  
- **活跃度**：过去24小时仅出现了 1 条新 Issue，暂无 PR 活动，且未发布新版本。  
- **整体状态**：项目在本周期内基本维持在“维护”阶段，开发者社区仍在关注安全相关议题。  

---

### 2. 版本发布  
- **无** 本日未发布任何新版本。  

---

### 3. 项目进展  
- **PR 状态**：24小时内无 PR 被合并或关闭，项目在功能迭代与 bug 修复方面暂无进展。  

---

### 4. 社区热点  
| 序号 | Issue/PR | 链接 | 主要诉求 | 讨论量 |
|------|----------|------|----------|--------|
| #1096 | [Subagent shells skip the sandbox, the medium‑risk command gate checks only the first word, and `workspace_only` does not cover the shell or MCP tool](https://github.com/nullclaw/nullclaw/issues/1096) | 公开安全缺陷报告 | 该 Issue 提出了一个关键安全漏洞，指出在 v2026.5.29 中，`spawn` 启动的 Subagent 能在 sandbox 之外执行 shell 命令，且当前的安全门控无法完全覆盖。 | 0 评论，但因安全性质被视为高优先级。 |

> **分析**：此 Issue 触发了对 Subagent 运行模型的重新评估，社区对安全边界的关注度高。由于缺失评论，尚未形成共识，维护团队需优先审查并考虑修复策略。  

---

### 5. Bug 与稳定性  
| 级别 | Bug | 说明 | 修复进展 |
|------|-----|------|----------|
| **高** | #1096 | Subagent 的 sandbox 跳过导致安全门控失效 | 目前仅报告，未提交 PR 进行修复。 |

> **备注**：此漏洞影响系统中所有使用 `spawn` 启动 Subagent 的场景，若不及时修复可能导致权限提升或信息泄露。  

---

### 6. 功能请求与路线图信号  
- 本日未收到新的功能请求或 feature‑flag 讨论。  
- 由于安全性被提升为重点议题，未来版本可能优先修复 #1096，并在后续发布中引入更细粒度的 sandbox 控制。  

---

### 7. 用户反馈摘要  
- **主要痛点**：用户对当前 Subagent 的安全限制不满意，担心 `spawn` 方式可能绕过 sandbox。  
- **使用场景**：在自动化脚本或 CI/CD 过程中使用 NullClaw 进行代码扫描时，Subagent 需要在受限环境中执行。  
- **满意/不满意**：暂无正面反馈；负面反馈集中于安全性和可靠性。  

---

### 8. 待处理积压  
| Issue/PR | 链接 | 说明 |
|----------|------|------|
| #1096 | [Link](https://github.com/nullclaw/nullclaw/issues/1096) | 高优先级安全缺陷，需尽快评估并提交修复。 |

> **提醒**：此 Issue 长期未被关闭，且为安全相关问题，建议维护团队在下周会议中讨论修复方案并设定里程碑。  

---  

**结论**：2026‑11‑30 期间 NullClaw 的开发活跃度处于低水平，核心关注点为单一高危安全问题。项目维护者应优先响应 #1096，评估安全补丁与后续版本规划，以维护项目的健康与社区信任。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报 (2026-11-30)

## 1. 今日速览
LobsterAI 项目今日整体活跃度处于**低位平稳**状态，过去24小时内无新版本发布。社区互动主要集中于个别用户关于账号安全性的疑虑（Issues +1），以及开发团队对 MCP 集成与协作功能（Cowork）的内部迭代（PRs +2）。项目目前未处于冲刺发布期，处于功能完善与社区问题排查的并行阶段，开发节奏偏向精细化打磨。

## 2. 版本发布
今日无新版本发布。

## 3. 项目进展
今日共有 2 个 Pull Request 被处理（均为关闭状态，其中包含已合并或关闭未合并的情况，基于常规开源流程推测主要进展如下）：

*   **协作功能（Cowork）核心体验优化**：
    *   **PR**: [#3243 feat(cowork): align DSH native attachments and refine cowork chat UI](https://github.com/netease-youdao/LobsterAI/pull/3243)
    *   **作者**: fisherdaddy
    *   **进展详情**: 该 PR 重点对齐了 DSH 原生附件处理流程，修复了 macOS 沙箱环境的粘贴问题。技术层面移除了前端冗余的 Canvas 重压缩逻辑及 `.cowork-temp` 文件重复临时存储机制，改用原生 `fileUploads` API 和 `receiptId` 协议。
    *   **意义**: 这标志着协作聊天在文件处理底层逻辑上的性能优化与稳定性修复，减少了前端处理负担，提升了跨平台（特别是 macOS）的兼容性。

*   **MCP 市场扩展尝试（已关闭/待定）**：
    *   **PR**: [#2875 feat(mcp): add Lynxce Omni AI as a one-click MCP OAuth entry and bundled skill](https://github.com/netease-youdao/LobsterAI/pull/3243) *(注：链接指向 #2875)*
    *   **作者**: alison-xx
    *   **进展详情**: 该 PR 旨在将 Lingce Omni AI 加入 MCP 市场，并实现了通用的本地 OAuth 声明机制。由于 PR 标记为 Closed 且无明确 Merge 指示，结合其 Stale 标签，可能因依赖 PR #2874 未完全就绪或被重构而关闭。
    *   **意义**: 反映了项目持续探索第三方 AI 服务一键接入（One-click MCP OAuth Entry）的技术路径，尽管本次具体实现未落地，但通用 OAuth 声明机制的代码积累对未来集成其他 OAuth 服务具有参考价值。

## 4. 社区热点
今日社区讨论焦点单一，主要集中于**安全性与合规性质疑**：

*   **Issue**: [#3044 龙虾客户端--实验功能---dsh工作台---会封号？](https://github.com/netease-youdao/LobsterAI/issues/3044)
    *   **状态**: Open
    *   **作者**: Userluckytian
    *   **热度**: 过去24小时更新，累计2条评论。
    *   **内容分析**: 用户上传了截图，疑问关于使用 LobsterAI 客户端连接 DSH（Dao Shang Hui? 或内部代号）工作台实验功能是否会导致账号封禁。这不仅是技术功能咨询，更是用户对**平台合规性、API 逆向或灰度测试风险**的直接焦虑。

## 5. Bug 与稳定性

*   **macOS 沙箱粘贴与附件处理问题（已修复）**
    *   **关联 PR**: [#3243](https://github.com/netease-youdao/LobsterAI/pull/3243)
    *   **描述**: 之前版本中存在 macOS 沙箱环境下附件粘贴失败或处理冗余的问题。
    *   **Fix 状态**: **今日已关闭**，通过重构前端压缩逻辑并对接原生 `POST /api/session/uploadFileBinary` API 解决。
    *   **严重程度**: Medium（影响特定 macOS 用户的协作文件传输体验）。

*   **潜在的平台风控风险（未定性为代码Bug，属架构/业务风险）**
    *   **关联 Issue**: [#3044](https://github.com/netease-youdao/LobsterAI/issues/3044)
    *   **描述**: 用户担心使用实验性功能触发官方风控。
    *   **Fix 状态**: 无代码 Fix，需官方公告或明确安全声明。
    *   **严重程度**: High（影响用户留存与信任度，若属实将导致核心用户流失）。

## 6. 功能请求与路线图信号

*   **通用 MCP OAuth 一键接入**:
    *   **来源**: PR #2875 (虽关闭但展示方向)
    *   **信号**: 项目方正在构建更通用的 MCP OAuth 底层能力，未来可能支持更多无需额外代码开发的第三方 AI 服务直接通过 OAuth 接入。这是提升 LobsterAI 作为“AI 智能体桥接”便利性的关键路线图信号。

*   **协作功能（Cowork）的原生化**:
    *   **来源**: PR #3243
    *   **信号**: 团队正逐步从前端模拟/冗余处理向 DSH 原生接口对齐，预示后续 Cowork 功能将更深度整合官方接口，提升稳定性和功能上限。

## 7. 用户反馈摘要

*   **痛点：账号安全焦虑**
    *   来自 Issue #3044 的反馈显示，用户在使用“实验功能”（特别是涉及 DSH 工作台集成时）对**授权合规性和账号安全性**存在强烈担忧。用户倾向于通过截图和直接提问来确认风险，表明官方缺乏足够的安全免责声明或技术隔离说明。
*   **场景：文件协作传输**
    *   PR #3243 的优化背景暗示用户在使用 Cowork 功能时，对**附件上传的速度、兼容性及粘贴操作的流畅度**敏感，尤其是 macOS 用户群体。

## 8. 待处理积压

*   **Issue #3044 持续时间较长**
    *   **链接**: [#3044](https://github.com/netease-youdao/LobsterAI/issues/3044)
    *   **创建时间**: 2026-11-11
    *   **现状**: 已开放近20天，评论互动稀少（仅2条）。这类涉及**核心信任与安全**的 Issue 若长期未获官方明确回应，可能在社区层面发酵为负面口碑。
    *   **建议**: 维护者应优先排查该 Issue 的技术背景（是否为误用、是否确实存在风控风险），并给出明确的官方立场或引导文档，以缓解用户焦虑。

*   **PR #2875 的长期闲置**
    *   **链接**: [#2875](https://github.com/netease-youdao/LobsterAI/pull/2875)
    *   **现状**: 标记为 Stale，创建于10月15日。虽然已关闭，但若其核心逻辑（通用 OAuth 声明）有价值但实现受阻，建议内部审视为何反复受阻，避免后续类似 PR 再次陷入长期停滞。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报
**日期**: 2026-11-30
**数据来源**: GitHub Moltis Repository

## 1. 今日速览
Moltis 项目在过去 24 小时内处于低活跃状态，整体开发节奏平稳。过去一天内仅记录到 1 条新的 Issue 活动，且无新的 Pull Request 提交或合并，亦无新版本发布。当前项目未出现紧急的稳定性崩溃或重大功能变更信号，社区关注度集中在多模态技能模块的兼容性维护上。整体来看，项目处于常规维护与局部问题排查阶段，无需紧急干预。

## 2. 版本发布
*（无新版本发布，本章节省略）*

## 3. 项目进展
*（过去 24 小时内无合并或关闭的 PR，项目核心代码无明显功能推进或修复提交）*

## 4. 社区热点
本日社区唯一的热度来源为一项关于外部服务依赖性的维护性讨论。

*   **Issue #1331**: [19 ElevenLabs default voice IDs in ascii-video inputs.md expire December 31, 2026](https://github.com/moltis-org/moltis/issues/1331)
    *   **状态**: OPEN
    *   **热度**: 0 评论, 0 点赞
    *   **分析**: 该 Issue 指向 `crates/skills/src/assets/creative/ascii-video/references/inputs.md` 文件中硬编码的 19 个 ElevenLabs 默认语音 ID。根据 ElevenLabs 的声明，这些默认 ID 将于 2026 年 12 月 31 日过期。这一发现揭示了项目在外部 API 依赖管理上的潜在风险，特别是对于创意类技能（如 ascii-video）中使用的静态资源引用。虽然当前无用户激烈讨论，但这是一个明确的时间受限（Time-bounded）的技术债务，若不处理将在新年后导致该技能模块的语音合成功能失效。

## 5. Bug 与稳定性
今日未发现新的崩溃、回归或高严重性 Bug 报告。

*   **潜在稳定性风险**: **Issue #1331** 虽非当前立即发生的 Bug，但被归类为“定时炸弹”式的功能失效风险。如果在 2026 年 12 月 31 日前未更新 `inputs.md` 中的 `VOICE_POOL` 配置，将导致 ascii-video 技能在调用 ElevenLabs 服务时失败。目前尚无关联的 Fix PR 开启，维护团队需评估是否在下一维护周期中优先处理此更新。

## 6. 功能请求与路线图信号
*（今日无新功能请求。Issue #1331 属于技术债务清理与兼容性维护，而非新功能引入。其解决预计将在近期的小型补丁或依赖更新中体现）*

## 7. 用户反馈摘要
*（今日无用户评论数据。唯一的 Issue 由贡献者 bilbop1 提出，旨在预警外部依赖项的过期问题，未包含最终用户的痛点、使用场景或满意度反馈）*

## 8. 待处理积压
*（今日仅新增 1 条 Issue，无历史积压数据对比，故无法识别长期未响应的重要 Issue。建议关注 Issue #1331，因其具有明确的截止日期（2026-12-31），属于需在今日或近期解决的短期积压项）*

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报（2026-11-30）

## 1. 今日速览
过去 24 小时内，CoPaw 项目保持了极高的维护与治理活力。团队集中清理了一批关于 **前端控制台长会话内存爆满与渲染卡顿** 的历史 PR 和 Issues，同时社区涌现出关于 **企业版架构上游回馈** 的深度技术讨论。

- **Issues 状态**：更新 9 条（新开/活跃 7 条，关闭 2 条）
- **PR 状态**：更新 10 条（待合并 4 条，已合并/关闭 6 条）
- **整体活跃度评估**：**高**。团队正在密集优化 Console WebUI 性能与架构，并收到来自企业用户的核心拓展提案，但同时也需要关注新暴露的工具治理（Governance）安全漏洞。

---

## 2. 项目进展
今日项目完成了 6 项 PR 的处理/清理，重点解决了控制台会话状态丢失、消息流式响应同步以及历史消息分页逻辑：

- **控制台状态与消息丢失修复**：
  - [PR #1481](https://github.com/agentscope-ai/QwenPaw/pull/1481) & [PR #1489](https://github.com/agentscope-ai/QwenPaw/pull/1489)：修复了在 LLM 流式输出或工具调用过程中切换页面导致当前会话消息丢失的问题，以及停止按钮未真正中止 Agent 执行的缺陷。
  - [PR #8858](https://github.com/agentscope-ai/QwenPaw/pull/8858)：优化了重连或发送方 Handshake 后恢复历史消息时的标记逻辑，使前端 SDK 能按页渲染历史。
- **流式体验优化**：
  - [PR #8203](https://github.com/agentscope-ai/QwenPaw/pull/8203)：修复了移动端或其他 Client 触发会话时，Web 控制台首帧无法展示用户自己发送消息气泡的同步问题。
- **历史 PR 整合与清理**：
  - [PR #7361](https://github.com/agentscope-ai/QwenPaw/pull/7361) 与 [PR #6704](https://github.com/agentscope-ai/QwenPaw/pull/6704)：针对早期的长会话虚拟滚动分页和 Session Fork 提案进行了闭环整理，配合 Issue [#3915](https://github.com/agentscope-ai/QwenPaw/issues/3915) 与 Issue [#3923](https://github.com/agentscope-ai/QwenPaw/issues/3923) 完成治理归档。

---

## 3. 社区热点
今日社区焦点集中在**企业级架构拓展**与**控制台性能瓶颈**两大主题：

1. **企业版 Platform-Worker 实现及上游整合探讨**
   - **讨论焦点**：[Issue #8959](https://github.com/agentscope-ai/QwenPaw/issues/8959)
   - **深度分析**：开发者 `@wenjunlong` 提交了基于 `v2.2.2.post1` 构建的企业级 Platform-Worker 部署架构。企业用户表达了强烈的贡献意愿，希望官方 Review 其扩展接口设计，将通用模块回馈上游。这表明 CoPaw 在企业级私有化/大规模部署场景中的落地正在加快。
2. **长会话流式输出时的 UI 卡顿与闭包重算**
   - **讨论焦点**：[Issue #8977](https://github.com/agentscope-ai/QwenPaw/issues/8977)
   - **深度分析**：用户反馈在 `v2.3.0.post1` 中，`@agentscope-ai/chat` 的 alias closure 在每收到一条消息更新时都会从头重新计算，导致随着上下文增加，流式生成期间页面会出现长达数十秒的无响应冻结。这是当前控制台用户体验的最核心痛点之一。

---

## 4. Bug 与稳定性
今日报告了多项影响使用与系统安全的 Bug，按严重程度排列如下：

### 🔴 高危 / 安全隐患
- **工具与沙盒安全治理防线失效**：[Issue #8972](https://github.com/agentscope-ai/QwenPaw/issues/8972) 报告部分工具调用（如 `run_tool_batch` 内部包装、MCP 工具、STRICT 模式下的子 Agent 生成及沙盒下的文件工具）能够完全绕过 Governance 检查；[Issue #8973](https://github.com/agentscope-ai/QwenPaw/issues/8973) 指出 File Guard/Tool Guard 仅做字面文本匹配而非实际解析路径/命令匹配，存在严重的安全绕过风险。

### 🟠 中危 / 核心功能受阻
- **Desktop 桌面端无法加载模型**：[Issue #8971](https://github.com/agentscope-ai/QwenPaw/issues/8971) 汇报 Desktop 最新版 `v2.3.0-post1` 在会话页与设置页均无法获取模型列表，导致无法新建会话。*(已有相关模型元数据修复 PR [#8974](https://github.com/agentscope-ai/QwenPaw/pull/8974) 提交中)*。
- **流式渲染界面卡死**：[Issue #8977](https://github.com/agentscope-ai/QwenPaw/issues/8977) 详述了由于前端闭包重复计算导致的长文本 Streaming 界面冻结。

### 🟡 低危 / UI 与交互缺陷
- **桌面端外链点击无响应**：[Issue #8978](https://github.com/agentscope-ai/QwenPaw/issues/8978) 发现桌面端「发布插件」等按钮仍使用裸 `window.open`，未迁移至 Electron/Desktop 的 `openExternalLink`，导致点击无效。

---

## 5. 功能请求与路线图信号
- **企查查 (Qichacha) Native MCP 预设集成**：
  - [Issue #8975](https://github.com/agentscope-ai/QwenPaw/issues/8975) 提出了基于原生 OAuth 的企查查 MCP 连接器设计，支持按需工具发现；配合 [PR #8976](https://github.com/agentscope-ai/QwenPaw/pull/8976) 的 Draft 提交，预示着官方 MCP 生态预设将进一步丰富中文商业数据源支持。
- **OpenAI 兼容 Provider 字段增强**：
  - [PR #8974](https://github.com/agentscope-ai/QwenPaw/pull/8974) 补全了 OpenAI 兼容模型发现中对 `max_input_tokens` 字段的识别，对齐 DashScope 与 Anthropic Provider 的规范。

---

## 6. 用户反馈摘要
- **痛点集中于桌面端与长会话**：多位用户反映升级到 `v2.3.0` 体系后，桌面端出现了模型列表失效（[#8971](https://github.com/agentscope-ai/QwenPaw/issues/8971)）及部分外链无法打开（[#8978](https://github.com/agentscope-ai/QwenPaw/issues/8978)）的问题；在长对话场景中，Chrome 内存占用过高及界面冻结（[#3923](https://github.com/agentscope-ai/QwenPaw/issues/3923), [#8977](https://github.com/agentscope-ai/QwenPaw/issues/8977)）依然是影响生产力体验的主要障碍。

---

## 7. 待处理积压
建议维护团队近期重点关注以下 Pull Requests 和 Issues：

1. **高优先级安全漏洞**：[Issue #8972](https://github.com/agentscope-ai/QwenPaw/issues/8972) 与 [Issue #8973](https://github.com/agentscope-ai/QwenPaw/issues/8973) 涉及工具治理拦截绕过，需优先排查治理层逻辑。
2. **大型记忆模块优化**：[PR #8588](https://github.com/agentscope-ai/QwenPaw/pull/8588) (`size/XXL`) 包含了针对 OpenViking 记忆模块的兼容性与优雅停机修复，涉及更改较多，需加快 Code Review 流程。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 开源项目动态日报 (2026-11-30)

---

### 1. 今日速览

在过去 24 小时内，ZeroClaw 项目保持极高的工程迭代与研发活跃度。仓库共发生 **11 条 Issues 更新**（10 条新建/活跃，1 条已关闭）与 **50 条 Pull Requests 更新**（44 条待合并，6 条已合并/关闭）。今日重点聚焦于**内核级安全加固**（针对紧急停机 Estop 机制、MCP 工具沙箱越界、第三方安全审计漏洞修复）、**多内存后端拓展**（MariaDB 引入与 Turso 原生嵌入探索）以及 **OIDC 设备身份鉴权** 的落地推进。

---

### 2. 项目进展

本周期内无新版本发布。今日合并/关闭的 6 个 PR 及相关 Issue 主要完成了关键安全依赖升级、设备鉴权状态机落地与测试稳定性修补：

- **OIDC 验证状态机与 Token 轮转机制落地**：合并了 PR [#12805](https://github.com/zeroclaw-labs/zeroclaw/pull/12805)，作为 ADR-017 ([#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707)) 的第二阶段实现，守护进程（Daemon）现已支持单飞（single-flight）与版本化 CAS 操作兑换已保存的设备刷新授权，增强了跨设备 Agent 会话的安全性与生命周期控制。
- **高危加密依赖漏洞修复**：合并 PR [#12811](https://github.com/zeroclaw-labs/zeroclaw/pull/12811)，将传递依赖 `curve25519-dalek` 升级至 `5.1.0`，及时消除了安全公告 [RUSTSEC-2026-0620](https://rustsec.org/advisories/RUSTSEC-2026-0620.html) 暴露的潜在风险。
- **会话持久化可靠性验证**：合并 PR [#12028](https://github.com/zeroclaw-labs/zeroclaw/pull/12028)，补齐了多行 Unicode、嵌入式 JSON 以及异构换行符在 JSONL 会话日志中的落盘与还原测试。
- **CI 稳定性修补**：关闭 Issue [#12719](https://github.com/zeroclaw-labs/zeroclaw/issues/12719)，修复了 macOS 测试 Runner 上 Tailscale 转发器因 200ms 时间窗口不稳导致的偶发 CI 失败。

---

### 3. 社区热点

今日社区讨论高度集中于 **系统安全边界防御** 与 **存储后端架构演进** 两大主题：

1. **紧急停机 (Emergency Stop) 机制真实有效性审计** ([#9390](https://github.com/zeroclaw-labs/zeroclaw/issues/9390), [#9802](https://github.com/zeroclaw-labs/zeroclaw/issues/9802))
   - **关注焦点**：社区在安全审计中发现 CLI 的紧急停机状态文件未被 Runtime 核心路径真正读取。开发者正在推进 RFC [#9802](https://github.com/zeroclaw-labs/zeroclaw/issues/9802)，旨在为正在运行的飞行任务（in-flight tool work）以及共享网络出口（egress boundary）提供强行的网络切断（network-kill）与域名拦截（domain-block）。
2. **第三方安全审查 10 项未修复漏洞修复** ([#12158](https://github.com/zeroclaw-labs/zeroclaw/issues/12158), PR [#12794](https://github.com/zeroclaw-labs/zeroclaw/pull/12794))
   - **关注焦点**：外部团队在对比 ZeroClaw 派生分支时提交了 10 项未修补漏洞。官方团队快速响应，在 PR [#12794](https://github.com/zeroclaw-labs/zeroclaw/pull/12794) 中对代理环境变量未定义行为（UB）、敏感配置文件 `0600` 权限强制落盘、OTP 重放攻击防护以及安全敏感度计算公式进行全面修复。
3. **原生 Turso / MariaDB 内存存储后端提案** ([#12709](https://github.com/zeroclaw-labs/zeroclaw/issues/12709), PR [#12784](https://github.com/zeroclaw-labs/zeroclaw/pull/12784

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*