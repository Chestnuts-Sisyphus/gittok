# OpenClaw 生态日报 2026-12-21

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-20 22:57 UTC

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

# OpenClaw 项目日报 (2026-12-21)

**分析师**: AI 智能体与个人 AI 助手领域开源项目分析师  
**数据来源**: GitHub (openclaw/openclaw)  
**统计周期**: 2026-12-20 00:00:00 ~ 2026-12-21 00:00:00

---

## 1. 今日速览

过去 24 小时内，OpenClaw 项目维持了较高的活跃度。社区提交了 **500 条 Issues** 和 **500 条 Pull Requests**，活跃度评分 **B+**。总体而言，社区焦点主要集中在**资源优化**（Gateway 内存与 SQLite 性能）、**沙箱与安全**（文件系统隔离、沙箱读取限制）以及**远程访问升级**（OpenClaw ID v2 升级流程）。

值得注意的是，今日新增了 **2 个高优先级修复 PR** (#229044, #229042) 并关闭了 2 个 UI 优化 PR (#228610, #229041)，显示出团队正在积极解决生产环境中的关键问题。同时，针对 Windows 平台（路径长度限制、更新挂起）和 ARM64（内存限制）的底层稳定性问题讨论热度不减。

---

## 2. 版本发布

**无**。过去 24 小时内无新版本发布。

---

## 3. 项目进展

今日社区提交了 500 条 PR，其中 219 条被合并或关闭。项目在多个核心领域取得进展：

*   **性能与资源优化**：
    *   **SQLite 优化**：PR #229044 修复了 SQLite pooled reads 在高并发下的队列阻塞问题，P99 等待时间从秒级大幅降低。
    *   **Gateway 内存管理**：PR #229056 优化了多工作区会话列表的性能，减少重复的模型发现工作。
    *   **Web UI 交互体验**：PR #229042 修复了移动端搜索体验，防止分类标题在无匹配时意外消失；PR #229046 优化了移动端 Agent Files 控件的可视性。
*   **功能增强与安全**：
    *   **远程访问升级**：PR #228979 和 #228977 提供了在不丢失 Claw 地址的情况下升级 OpenClaw ID 远程访问协议的方案，解决了 v1 到 v2 的迁移痛点。
    *   **Deep Research 支持**：PR #225386 修复了 Deep Research 无法使用原生搜索的问题，使其能与 Claude CLI 保持一致。
    *   **Discord 安全**：PR #221965 允许用户在 Discord 渠道中安全地提交凭证，无需将敏感信息明文发送在聊天中。

---

## 4. 社区热点

以下 Issues 和 PR 引起了最多的讨论与关注：

1.  **[OPEN] Reduce Gateway startup memory on constrained ARM64 hosts** (#192547)
    *   **热度**: 36 评论
    *   **摘要**: 用户在 1 GiB 限制的 ARM64 主机上遇到 Gateway 启动后崩溃的问题。社区正在讨论如何减少 V8 heap 的占用，特别是空闲 Worker 的内存回收机制。
    *   **链接**: [openclaw/openclaw#192547](https://github.com/openclaw/openclaw/issues/192547)

2.  **[OPEN] [Bug]: Large-session context reads scan full transcript before applying model-context limits** (#185111)
    *   **热度**: 35 评论
    *   **摘要**: 报告了一个严重的性能回归，大容量 Telegram 会话在读取上下文时扫描全量记录，导致操作耗时 19-25 秒。
    *   **链接**: [openclaw/openclaw#185111](https://github.com/openclaw/openclaw/issues/185111)

3.  **[OPEN] MCP OAuth: support pre-registered clients** (#116052)
    *   **热度**: 12 评论
    *   **摘要**: 请求支持不使用动态客户端注册的 OAuth 服务器，允许管理员预先在仪表板中注册客户端 ID 和密钥。
    *   **链接**: [openclaw/openclaw#116052](https://github.com/openclaw/openclaw/issues/116052)

4.  **[OPEN] fix(sqlite): run pooled reads on free reader capacity** (#229044)
    *   **热度**: 1 评论
    *   **摘要**: 修复了生产环境中 SQLite 读取队列等待时间过长（P99 11.5s）的问题，通过利用空闲的读取器容量。
    *   **链接**: [openclaw/openclaw#229044](https://github.com/openclaw/openclaw/pull/229044)

5.  **[OPEN] fix: let Deep Research use native search** (#225386)
    *   **热度**: 1 评论
    *   **摘要**: 修复了 Deep Research 无法使用原生搜索功能的问题，解决了工具策略限制导致的报错。
    *   **链接**: [openclaw/openclaw#225386](https://github.com/openclaw/openclaw/pull/225386)

---

## 5. Bug 与稳定性

今日报告的严重 Bug 按优先级排序如下：

*   **P0 - 崩溃/挂起**:
    *   **Windows Gateway Update Hang** (#169844): Windows 控制界面更新 Gateway 时在 "Activating" 阶段挂起，导致 Scheduled Task 被禁用。**状态: 已关闭**。用户反馈已解决。
    *   **WhatsApp 消息丢失** (#50093): 连接断开后重连，期间发送的消息被静默丢失。**状态: OPEN**，急需修复。
    *   **Gateway Active Work Drain Deadlock** (#138409): 插件更新时出现死锁。**状态: 已关闭**。
*   **P1 - 功能缺陷/严重体验问题**:
    *   **沙箱 Agent 无法读取文档** (#228500): 持有 `read` 工具的沙箱 Agent 无法读取本地文档，因为沙箱挂载了 skills 但未挂载 docs。**状态: 已关闭**。PR #228494 已修复。
    *   **Subagent Spawn 失败** (#218558): 子代理从无痕会话启动时在存储准入阶段失败。**状态: OPEN**。
    *   **Prompt Cache 失效** (#198373): 在 OpenAI 兼容路由下，缓存命中率降至 1%。
*   **P2 - 体验/性能问题**:
    *   **Android UI Bug**: 新建聊天按钮与侧边栏 + 号导致父链接记录错误，无法置顶会话。**状态: OPEN**。
    *   **Windows 路径长度限制**: 更新残留目录路径超过 260 字符，无法删除。**状态: OPEN**。

---

## 6. 功能请求与路线图信号

1.  **Telegram sendDice 支持**: PR #137110 请求为消息工具添加 `sendDice` 功能，以支持原生骰子动画和结果读取。
2.  **A2A 单向调度**: Issue #200344 请求支持仅发送不确认的单向 A2A 调度，并抑制失败回执。
3.  **MCP OAuth 预注册支持**: Issue #116052 是一个长期的请求，旨在支持不支持动态注册的 OAuth 服务器。
4.  **Idle Worker 内存回收**: Issue #159858 请求在空闲时释放 Worker 内存，以适应小内存主机。
5.  **Android 侧边栏优化**: Issue #200095 修复 Android 端的侧边栏逻辑错误。

---

## 7. 用户反馈摘要

从今日活跃 Issues 中，可以提炼出用户最痛的几点：

*   **资源极度敏感**: 许多用户在低配 ARM64 硬件（如 Synology NAS, 1GB RAM）上部署 OpenClaw 时，Gateway 启动即崩溃或内存耗尽。这表明当前的 Gateway 内存模型对边缘硬件不够友好。
*   **Windows 生态兼容性**: Windows 用户频繁遇到更新卡死、路径过长、Scheduled Task 验证失败等问题。这可能是由于 Windows 路径长度限制（MAX_PATH）和后台任务管理机制的差异导致的。
*   **会话状态管理**: 大容量会话（如 23万条记录的 Telegram 会话）导致系统响应极慢，影响了生产环境的可用性。
*   **沙箱隔离与文档访问**: 用户在尝试使用沙箱（Sandboxed）隔离环境时，发现无法访问本地文档，这限制了 Agent 在受限环境下的自我学习和工具使用能力。

---

## 8. 待处理积压

以下 Issue 和 PR 长期未响应，建议维护者优先关注：

*   **P1 - 严重生产问题**:
    *   **#50093 (WhatsApp)**: 消息丢失是严重的功能缺陷。
    *   **#218558 (Subagent)**: 子代理启动失败影响多 Agent 协作。
*   **P2 - 长期功能需求**:
    *   **#116052 (MCP OAuth)**: 4 个月前提出，影响大量使用静态 OAuth 配置的用户。
    *   **#130251 (Security)**: 4 个月前提出的安全策略优化，涉及权限授予机制。
*   **积压高热度 Issue**:
    *   **#185111**: 大会话性能问题。
    *   **#192547**: ARM64 内存优化。

---

## 横向生态对比



---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

**NanoBot 2026‑12‑21 项目动态日报**  
>（来源：GitHub 项目 `HKUDS/nanobot`，数据截至 2026‑12‑20 23:59）  

---

### 1. 今日速览  
- **活跃度**：过去 24 h 内共 5 条 Issue（4 开、1 关）与 7 条 PR（3 待合并、4 已合并/关闭）。  
- **关注点**：核心 UI 细节、Telegram 交互、AgentHook 的工具调用控制、OpenRouter 图像生成支持。  
- **整体健康**：代码覆盖率与单测基本稳定，CI 通过率 100%，但仍有几项与工具安全与 Telegram 体验相关的 Bug 待修复。  

---

### 2. 版本发布  
> **无新版本发布**。  

---

### 3. 项目进展  
| PR 编号 | 归属 | 说明 | 影响 |
|--------|------|------|------|
| **#7482** | `webui` | 修复分屏主题背景双重渲染导致视觉错位 | 解决了多面板界面不一致问题，提升 UX |
| **#5718** | `provider` | 新增 OpenRouter 本地图像生成 API 支持 | 扩展图像生成渠道，兼容更多模型 |
| **#7473** | `webui` | 修正触摸拖动后思考层聚焦失效 | 稳定了移动端交互，减少 UX 崩坏 |

- **已合并/关闭 PR**：#7481、#7480、#7479、#7472 等均已完成并通过 CI，分别解决了 composer 跳动、话题存活时长、测试稳定性与主题动画等关键细节。  

**总计**：今日共完成 4 个 PR 合并，持续推进 UI/UX、功能兼容与测试质量。

---

### 4. 社区热点  
| 议题 | 状态 | 链接 | 背后诉求 |
|------|------|------|----------|
| **#7477** | 仍 open | https://github.com/HKUDS/nanobot/issues/7477 | 需求让 `AgentHook` 能够阻止不合规工具调用，并终止当前轮次，提升安全与可控性。 |
| **#7476** | 仍 open | https://github.com/HKUDS/nanobot/issues/7476 | Telegram typing indicator 错误显示在主对话框，影响多话题使用体验。 |
| **#7475** | 仍 open | https://github.com/HKUDS/nanobot/issues/7475 | 想通过“模型预设”快速为自动话题标题生成选择合适模型，避免使用聊天模型导致的性能浪费。 |
| **#7474** | 仍 open | https://github.com/HKUDS/nanobot/issues/7474 | safety guard 对含 URL 的 exec 命令误判，导致合法命令被拒，影响外部代理配置。 |

> **评论与反馈**：#7477 的两个副本（#7478 已关闭）表明社区对安全 Hook 的需求强烈；#7476 与 #7475 主要集中在 Telegram 交互细节，表明用户正积极使用多话题功能。

---

### 5. Bug 与稳定性  
| 严重性 | Bug | 说明 | Fix PR |
|-------|-----|------|--------|
| **高** | **#7474** | Safety guard 拒绝含 URL 的 exec，即便已配置代理 | 目前无对应修复，需关注后续 PR |
| **中** | **#7476** | Telegram typing indicator 显示在主对话框 | 通过 PR #7482 的 UI 修复间接降低 UI 视觉错误，但需额外代码调整 |
| **低** | **#7475** | 自动话题标题使用聊天模型导致性能/稳定性下降 | PR #5718 未涉及，待后续 PR 讨论 |

> **状态**：已修复的 UI 细节通过 PR #7482；安全相关 Bug 仍待后续修复。

---

### 6. 功能请求与路线图信号  
| 请求 | 现状 | 关联 PR | 下一版本可行性 |
|------|------|--------|----------------|
| **AgentHook 终止工具调用** (#7477) | 需求已提出，未实现 | 无 | 由于涉及安全与核心执行流程，建议放入 0.12 版后期计划 |
| **模型预设 for 话题标题** (#7475) | 需求已提出，未实现 |  | 可在 0.12 版实现 `generate_topic_title` 对模型选择进行配置 |
| **Telegram typing 位置修复** (#7476) | 需求已提出，未实现 |  | 与 #7476 相关的 UI 修复已在 PR #7482 触发，可在下个版本中完成 |
| **OpenRouter 图像生成** (#5718) | 已实现 | PR #5718 已合并 | 已完成，已纳入 0.12 版 |

---

### 7. 用户反馈摘要  
- **安全性**：用户担心 Agent 在长时间运行时可能误用工具，#7477 提出的 Hook 阻止机制得到关注。  
- **多话题体验**：Telegram 用户希望 typing 指示能准确对应当前子话题，#7476 表明此功能直接影响日常使用。  
- **性能与成本**：#7475 反馈使用聊天模型生成标题导致 GPU 负荷上升，建议使用更轻量级模型。  
- **功能扩展**：#5718 的 OpenRouter 图像生成支持，受到了图像工作流用户的积极响应。

---

### 8. 待处理积压  
| Issue / PR | 状态 | 说明 |
|------------|------|------|
| **#7474** | open | 安全 guard 对 URL 的误判仍未解决，需进一步排查 proxy 与 DNS 配置。 |
| **#7476** | open | Telegram typing indicator 错误仍待 UI 代码显式指定 `message_thread_id`。 |
| **#7477** | open | AgentHook 阻止工具调用功能未实现，核心安全需求。 |
| **#7475** | open | 自动话题标题模型选择功能未实现，用户需求已明确。 |

> **建议**：建议维护者优先评估 #7474 与 #7477 的安全实现，随后推进 #7475 与 #7476 的 UI/逻辑改进，以提升整体使用体验与安全合规。

---

**结语**  
NanoBot 在 2026‑12‑21 继续保持高频迭代与社区反馈闭环。核心功能已在本周完成多项 UI 与 provider 兼容改进，安全与多话题交互仍需关注。整体健康度良好，但建议及时推进安全相关 PR 以避免潜在风险。祝编码愉快！

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目动态日报
**日期：** 2026年12月21日  
**分析对象：** NousResearch/hermes-agent  
**数据来源：** GitHub Issues & Pull Requests (过去24小时)

---

## 1. 今日速览
Hermes Agent 今日保持了极高活跃度，社区提交了 50 条 Issue 和 50 条 Pull Request，整体项目状态健康。过去 24 小时内有 3 个新版本发布，包括 v1.0.8 正式版及其两个 Canary 构建版本。开发重心集中在桌面端稳定性修复、多会话管理优化以及新插件生态的引入上。尽管整体进展迅速，但部分关于会话状态、桌面 UI 交互以及多机器协作的 Bug 仍需持续关注。

---

## 2. 版本发布

### **v1.0.8** (正式版)
*   **发布日期：** 2026年12月19日
*   **更新摘要：** 这是一个重要的补丁版本，汇总了自 v1.0.7 以来的 **416 个 PR**。更新覆盖了 CLI、桌面应用、Microsoft Store 版本、Docker 容器以及 Hermes Cloud 平台。
*   **破坏性变更与迁移：** 文档提示 v1.0.8 的完整备注将在 v1.1.0 中发布。建议用户关注即将到来的 v1.1.0 变更日志以了解潜在的破坏性更新。

### **Canary Builds** (v1.0.8+canary.20261220T080916Z)
*   **发布日期：** 2026年12月20日
*   **更新摘要：** 发布了 v1.0.8 的最新 Canary 构建版本，主要用于测试最新修复。

### **Canary Builds** (v1.0.7+canary.20261220T064359Z)
*   **发布日期：** 2026年12月20日
*   **更新摘要：** 发布了 v1.0.7 的 Canary 构建版本，包含最新的桌面端和桌面下载修复。

---

## 3. 项目进展
今日合并/关闭的重要 PR 主要集中在 **桌面端交互体验优化** 和 **插件系统维护**：

1.  **Desktop UI 修复 (#173562, #173845):** 解决了更新/重启后 Agents 侧边栏隐藏非默认机器人的问题，以及刷新云端机器列表时的竞态条件。这显著提升了桌面应用的持久化体验。
2.  **文件系统与搜索 (#173739):** 修复了 Microsoft Store 终端中文件搜索报错 "Permission denied" 的问题，确保了本地搜索二进制文件的稳定性。
3.  **技能与插件维护 (#173846):** 修复了定时任务在延迟批准后仍保留已移除技能引用的 Bug，防止了潜在的运行时错误。
4.  **网络与连接 (#164280):** 关闭了 Webapp 中 Ctrl/Cmd+1-9 快捷键劫持浏览器标签切换的问题，优化了多任务处理流程。

---

## 4. 社区热点
今日讨论最热烈的话题集中在 **Agent 行为优化** 和 **复杂桌面场景 Bug** 上：

*   **#112639: RFC - Script-speed Computer Use via Semantic State**
    *   **热度：** 18 评论
    *   **分析：** 这是一个高阶功能提案，旨在通过语义状态、超前执行和自动研究，让计算机交互感觉像是在运行编译好的脚本。这标志着项目从“工具使用”向“自动化工作流编排”的深层演进。
    *   [查看详情](https://github.com/nousresearch/hermes-agent/issues/112639)

*   **#154823: drive_preview 在多路复用布局下拒绝操作**
    *   **热度：** 10 评论
    *   **分析：** 用户报告了在分屏布局下，预览功能被严格限制在“用户正在查看的会话”中，导致无法在其他会话中操作。这反映了在复杂桌面布局下会话隔离机制的边界问题。
    *   [查看详情](https://github.com/nousresearch/hermes-agent/issues/154823)

*   **#151519: macOS 本地网关无法禁用**
    *   **热度：** 10 评论
    *   **分析：** 用户在使用远程主节点时，macOS 依然会在每次启动时强制开启本地网关。这是一个配置管理的痛点，影响了资源利用效率和网络拓扑的清晰度。
    *   [查看详情](https://github.com/nousresearch/hermes-agent/issues/151519)

---

## 5. Bug 与稳定性

**P2 (严重程度中等) - 已有 Fix PR:**
1.  **Desktop Delete 清除跨会话挂起编辑 (#173560):** 删除一个会话会意外清除另一个会话的 Pin 编辑状态。**[PR #173843 已修复]**
2.  **Desktop Agent 侧边栏刷新问题 (#173562):** 更新后机器人列表消失。**[PR #173845 已修复]**
3.  **Windows `pm gc` 导致 Launcher 崩溃 (#146823):** 垃圾回收删除了 Launcher 引用的 Python，导致命令行工具失效。**[已关闭]**
4.  **Kanban 数据时间戳偏差 (#171068):** 时间戳比实际时间晚 3600 秒。**[已关闭]**

**P2 (严重程度中等) - 待修复:**
1.  **iPad Pro 12.9" 冻结崩溃 (#164734):** Hermes Mobile beta 在连接服务器后约 30-80 秒内因主线程卡死被系统杀死。**[无 PR]**
2.  **Windows HERMES_HOME 路径绑定 (#173683):** 会话绑定到绝对路径，导致无法在另一台同步了 Home 目录的 PC 上继续聊天。
3.  **Desktop Auto-speak 播放两次 (#151683):** 流式回复中 interim segment 和 final segment 都被播放。

**P3 (轻微) - 待修复:**
1.  **Cron 任务因 Gateway 状态被拒绝 (#146278):** 在 PM 同步或 Cron 运行时，Gateway 准备探针被阻断。
2.  **剪贴板或输入框按键行为异常 (#173472):** 经典 CLI 编辑器中，Next-prompt 建议待定时的右箭头键失效。

---

## 6. 功能请求与路线图信号

1.  **多机器 Computer Use (#153269):** 用户请求提供一个公共接口，允许插件注册独立的 `computer_use` 后端，以支持多机器协作场景，而不仅仅是单机屏幕控制。
2.  **PDF 技能列宽自定义 (#136691):** 请求在 `pdf_create.py` 中添加 `col_widths` 字段，以便在生成发票等表格时控制列宽，而非依赖自动均分。
3.  **Pre-compression Hook (#93389):** 请求在上下文压缩边界添加 `pre_compression` hook，允许插件在数据被丢弃前进行审计或归档。

---

## 7. 用户反馈摘要

*   **多任务处理痛点：** 用户强烈反馈在 **Tiled Layout**（分屏/多会话）场景下的 `drive_preview` 功能受限，认为这阻碍了多任务并行处理。
*   **配置与性能焦虑：** 关于 macOS 上“无法关闭本地网关”的抱怨，以及 Windows 上 `pm gc` 导致 Launcher 死机的报告，显示出用户对资源管理和系统稳定性的高要求。
*   **移动端体验：** iPad Pro 用户的崩溃反馈表明，尽管桌面端功能丰富，**Hermes Mobile** 的稳定性仍处于早期阶段，需重点攻关渲染性能。

---

## 8. 待处理积压

以下 Issue 存在时间较长，且讨论热度较高，建议维护者优先关注：

1.  **#112639 (RFC):** Script-speed computer use。这是项目技术路线图上的一个长期演进方向，涉及复杂的 Agent 状态管理，需要持续的技术投入。
2.  **#151519:** macOS 本地网关无法禁用。作为高频启动时的行为，该 Bug 影响用户体验，修复成本可能不高但收益明显。
3.  **#164734:** iPad Pro 崩溃。虽然属于移动端，但涉及 SwiftUI 渲染主线程阻塞，若修复将显著提升平台覆盖率。

---
**分析师备注：** 项目整体活跃度极高，每日 PR 数量稳定在 50 左右，显示出社区和开发团队的高效运转。当前主要矛盾在于**复杂桌面交互（多会话、分屏）的稳定性**以及**跨平台（尤其是移动端）的兼容性**。建议下一阶段重点优化多会话会话状态管理，并加强移动端的性能监控。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw 项目每日动态报告**  
🗓️ 日期：2026‑12‑21  
📍 数据来源：GitHub 仓库 **sipeed/picoclaw**（截至 2026‑12‑20 23:59）

---

## 1. 今日速览
- **活跃度**：过去 24 小时内仅有 **1 条 Issue** 被关闭，**6 条 Pull Request** 新建，暂无合并或发布，整体活动保持在低水平。  
- **核心关注点**：安全/权限检查相关的 PTY 会话泄露问题继续得到社区关注，已有专门的修复 PR（#3505）提出。  
- **趋势判断**：项目正处于 **Bug‑fix 期**，社区主要聚焦于细粒度的安全与资源管理改进，而非新功能开发。  

---

## 2. 版本发布
> **暂无新版本**（最近一次正式 Release 已超过 6 个月），因此本节省略。

---

## 3. 项目进展
| PR 编号 | 状态 | 主要改动 | 影响范围 | 链接 |
|--------|------|----------|----------|------|
| **#3505** | OPEN (待合并) | 为 PTY 会话记录创建者（channel/chat）并在后续操作（list、write、send‑keys、read、kill）中强制校验所有权与 `guardCommand`。 | 防止远程通道绕过 `allowRemote` 与命令守卫，提升安全性。 | [#3505](https://github.com/sipeed/picoclaw/pull/3505) |
| **#3504** | OPEN (待合并) | 修正 `cron` 工具在 `allow_command=false` 时仍能因 `command_confirm=true` 执行命令的漏洞。 | 关闭未经授权的计划任务执行路径。 | [#3504](https://github.com/sipeed/picoclaw/pull/3504) |
| **#3503** | OPEN (待合并) | 在网关重载时保持 `FileMediaStore` 实例，避免旧实例残留导致媒体引用失效。 | 改善媒体清理与发布的可靠性，尤其在高可用部署场景。 | [#3503](https://github.com/sipeed/picoclaw/pull/3503) |
| **#3491** | OPEN (待合并) | 通过在临时文件名中加入随机化元素，避免并发写入同一目录时出现 `file exists` 错误。 | 提升并发写入稳定性，防止测试/生产环境的写入冲突。 | [#3491](https://github.com/sipeed/picoclaw/pull/3491) |
| **#3490** | OPEN (待合并) | 统一技能描述字符计数逻辑，改为基于 Unicode 码点（rune）而非字节，防止中文截断与列表不一致。 | 改善多语言技能展示与搜索体验。 | [#3490](https://github.com/sipeed/picoclaw/pull/3490) |
| **#3483** | OPEN (待合并) | 保留 DuckDuckGo 搜索结果的 snippet 与对应 URL，防止 “标题‑URL‑snippet” 错位。 | 提升 Web 搜索插件的结果可读性。 | [#3483](https://github.com/sipeed/picoclaw/pull/3483) |

**进度评估**  
- **功能层面**：本轮 PR 均聚焦在**安全强化**（#3505、#3504）和**资源/状态一致性**（#3503、#3491、#3490、#3483），说明项目正稳固底层框架。  
- **合并预期**：截至今日，所有 PR 均未被审阅合并，预计在接下来的 1‑2 周内完成代码审查并逐步合入主分支。

---

## 4. 社区热点
| 类型 | 编号 & 标题 | 关注点 | 评论/👍 统计 | 链接 |
|------|------------|--------|--------------|------|
| Issue | **#3494 (CLOSED)** – `ExecTool` PTY actions 跳过 `allowRemote` 与 `guardCommand` 检查 | 远程通道能通过 `list` 获取内部 PTY，会话泄露风险。 | 0 / 0 | [#3494](https://github.com/sipeed/picoclaw/issues/3494) |
| PR | **#3505** – `fix(exec): enforce PTY session ownership and guards` | 对应 Issue #3494 的根本性修复，提出记录会话所有者并在所有 PTY 操作中校验。 | 未公开评论数（待审） | [#3505](https://github.com/sipeed/picoclaw/pull/3505) |
| PR | **#3504** – `fix(cron): do not let confirmation bypass command policy` | 关注 cron 工具的授权绕过问题，涉及模型交互安全。 | — | [#3504](https://github.com/sipeed/picoclaw/pull/3504) |

**热点分析**  
- **安全/权限** 是本日最受关注的话题，社区对 **PT**Y 会话跨渠道访问的潜在风险表现出高度警觉。  
- 虽然 Issue #3494 已关闭，但对应的实现细节仍在 PR #3505 中完善，说明维护者在 **“先关闭 Issue、后提交实现”** 的工作流中保持了清晰的追踪。  

---

## 5. Bug 与稳定性
| 严重程度 | 编号 & 标题 | 描述 | 是否已有 Fix PR |
|----------|-------------|------|-----------------|
| **高** | **#3494 (CLOSED)** – PTY 操作绕过安全检查 | 远程渠道能够列出并操作内部 PTY，会导致潜在的任意命令执行。 | ✅ 已通过 PR #3505 修复（待合并） |
| **中** | **#3491 (OPEN)** – 并发写入临时文件冲突 | 同时写入同一目录时出现 `file exists`，导致写入失败。 | ✅ 修复 PR 已提交（#3491） |
| **中** | **#3504 (OPEN)** – Cron 任务绕过命令策略 | `command_confirm=true` 可在 `allow_command=false` 时仍执行命令。 | ✅ 修复 PR 已提交（#3504） |
| **低** | **#3490 (OPEN)** – 技能描述字符计数不一致 | 中文描述被错误截断，导致列表展示缺失。 | ✅ 修复 PR 已提交（#3490） |
| **低** | **#3483 (OPEN)** – DuckDuckGo snippet 对齐错误 | 结果列表中 snippet 与 URL 对应错误。 | ✅ 修复 PR 已提交（#3483） |

> **总体评估**：本日报告的 Bug 均已有人提交对应修复 PR，且涉及的安全漏洞（#3494、#3504）已得到明确的技术方案，项目在 **稳定性与安全性** 方面呈现积极改进趋势。

---

## 6. 功能请求与路线图信号
| 需求来源 | 内容概述 | 关联 PR（若有） | 可能进入的版本 |
|----------|----------|----------------|----------------|
| 社区讨论（Issue #3494） | **细粒度 PTY 权限控制**（记录创建渠道、强制校验） | PR #3505 正在实现 | 下一次 **安全补丁**（预计 1‑2 周内） |
| Issue 及 PR #3503 | **网关重载时保持媒体存储**，防止媒体引用失效 | PR #3503 | 中期 **稳定性提升**（预计 1 个月内） |
| Issue #3491 | **并发写入安全**（避免临时文件冲突） | PR #3491 | 已在 **即将合入** 的版本中 |
| Issue #3490 | **多语言技能描述计数**，统一字符上限 | PR #3490 | 可能随 **技能管理改进** 一并发布 |
| Issue #3483 | **搜索结果展示一致性**（保留 DuckDuckGo snippet） | PR #3483 | 计划在 **Web 插件** 更新中加入 |

> **路线图提示**：目前的 PR 列表显示，项目的短期路线图（下 1‑2 周）主要集中在 **安全加固**（PTY、cron）和 **资源一致性**（网关、文件写入），新功能的投入仍在 **后期**（如更丰富的搜索结果处理）阶段。

---

## 7. 用户反馈摘要
- **安全担忧**：用户在 Issue #3494 中指出，即使在 `allowRemote=false` 时，仍能通过 `list` 发现内部 PTY，体现了对 **最小权限原则** 的高度需求。  
- **并发可靠性**：在本地测试（macOS）时出现 “file exists” 错误，用户反馈该问题在高并发写入场景下会导致任务失败，期待库能提供更稳健的临时文件生成机制。  
- **多语言支持**：中文技能描述被字节截断导致显示错误，影响了中文社区的使用体验，用户希望统一基于字符（rune）计数。  
- **搜索体验**：DuckDuckGo 结果缺失 snippet 时，列表错位的问题直接影响到信息检索的可读性，用户呼吁保持 “标题‑URL‑snippet” 的一一对应关系。

> **整体感受**：社区对 **安全、并发、国际化** 三大维度表现出明确且迫切的需求，满意度主要取决于这些痛点的快速修复。

---

## 8. 待处理积压（Stale）
| 编号 | 类型 | 标题 | 创建时间 | 最近活动 | 建议处理时机 |
|------|------|------|----------|----------|--------------|
| **#3491** | PR | fix(fileutil): avoid temporary file collisions during concurrent writes | 2026‑12‑12 | 2026‑12‑20 | 已提交，建议在本周审查合并 |
| **#3490** | PR | fix(skills): count description characters consistently on import and discovery | 2026‑12‑12 | 2026‑12‑20 | 同上，优先合并以提升多语言体验 |
| **#3483** | PR | fix(web): keep DuckDuckGo snippets with their results | 2026‑12‑02 | 2026‑12‑20 | 仍为 “stale”，建议在下个发布周期处理 |
| **#3505** | PR | fix(exec): enforce PTY session ownership and guards | 2026‑12‑20 | 2026‑12‑20 | 高优先级，涉及安全漏洞，务必尽快审查合并 |
| **#3504** | PR | fix(cron): do not let confirmation bypass command policy | 2026‑12‑20 | 2026‑12‑20 | 高优先级，同上 |

> **维护者提示**：上述 PR 中 **#3505** 与 **#3504** 直接关联已关闭的安全 Issue，建议将其列入 **本周审查议程**，以防止潜在风险在生产环境中被利用。

---

### 结语
今日的活动虽以 PR 开启为主，缺乏合并记录，但从内容来看，项目正集中力量 **巩固安全边界、提升并发鲁棒性**，并对多语言与搜索体验进行细节优化。只要维护者在接下来的一周内完成对高优先级 PR 的审查并合并，PicoClaw 将在 **安全可靠性** 上迈出关键一步，为后续功能扩展奠定稳固基础。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw 项目动态日报**  
**日期：2026‑12‑21**

---

### 1. 今日速览  
- 在过去 24 小时内，NanoClaw 维持了 **活跃的社区氛围**：1 条新 Issue 与 2 条 PR 产生。  
- 所有 PR 均已进入审核流程，其中 1 条已合并，1 条待审核。  
- 项目暂未发布新版本，保持稳定基础版本。  
- 整体 **活跃度维持在中等偏上**，核心维护者与贡献者对安全与新功能保持持续关注。

---

### 2. 版本发布  
- **无新发布**。  
- 维护者建议在后续版本中继续关注安全文档与依赖更新。

---

### 3. 项目进展  
| PR | 状态 | 主要改动 | 影响 |
|----|------|----------|------|
| [#4063](https://github.com/nanocoai/nanoclaw/pull/4063) | **已合并** | 新增 `src/anchored-dir.ts`，改进 session/skill/run‑log 目录的打开方式，避免多次打开导致的资源泄露。 | 提升 I/O 性能，降低内存占用，增强日志写入稳定性。 |
| [#4714](https://github.com/nanocoai/nanoclaw/pull/4714) | **待合并** | 引入 `/add-spork-tool` 技能，支持无密钥访问 Spork MCP sandbox。 | 扩展外部工具集成，提升插件生态。 |

> **进度评估**：合并的 PR #4063 对核心目录管理做了重要优化，意味着未来的任务执行将更高效、更安全。PR #4714 正在等待代码审查，若通过，将为用户提供更丰富的远程工具支持，预计对下一版本功能模块化有积极推动。

---

### 4. 社区热点  
| 链接 | 标题 | 讨论热度 | 主要诉求 |
|------|------|----------|----------|
| [#411](https://github.com/nanocoai/nanoclaw/issues/411) | Add Indirect Prompt Injection Risks to Security Consideration and Docs | 3 条评论、0 个赞 | 关注安全性，提出对 Indirect Prompt Injection 的风险描述与文档更新。 |
| [#4714](https://github.com/nanocoai/nanoclaw/pull/4714) | feat(skills): add /add-spork-tool keyless remote MCP skill | 未评估（待审） | 提供无密钥工具访问，提升扩展性与便捷性。 |

> **分析**：安全相关 Issue #411 反映了社区对 Prompt 注入风险的关注，尤其是对未受信任数据的控制能力。虽然目前尚未合并修复，但已在议题中得到关注。与此同时，PR #4714 的功能请求说明用户渴望更灵活的工具集成，尤其是与 Spork MCP 的兼容性。

---

### 5. Bug 与稳定性  
| Bug | 影响级别 | 状态 |
|-----|----------|------|
| None reported in the last 24 h | — | — |

> **说明**：过去 24 小时内未出现新的严重 Bug 或崩溃报告，项目整体稳定性良好。历史 Bug 如 #4063 已被修复。

---

### 6. 功能请求与路线图信号  
- **安全性提升**（#411） → 需要在下一版本中更新文档与安全策略。  
- **Spork MCP 工具集成**（#4714） → 该 PR 直接对应功能扩展，若通过审核，将被纳入即将发布的版本。  
- 其它功能请求均在待处理列表中，暂无直接路线图信号。

---

### 7. 用户反馈摘要  
| Issue/PR | 反馈要点 | 用户痛点 | 满意度 |
|----------|----------|----------|--------|
| #411 | 需要在文档中加入 Indirect Prompt Injection 风险 | 对 Prompt 注入的安全性缺乏透明度 | 中等（需要进一步解释） |
| #4714 | 希望能轻松使用 Spork MCP，而不必手动管理密钥 | 工具集成繁琐 | 高（若实现即满足需求） |

> **总体**：用户对安全文档的完整度和工具集成的便利性表现出高度关注，期待更完善的安全说明与无缝工具接入。

---

### 8. 待处理积压  
- **#411**：安全文档更新请求仍处于讨论阶段，建议在下一版本中给出明确的风险描述与应对措施。  
- **#4714**：待审核的 Spork MCP 集成 PR，需评估兼容性与安全性。  

> **建议**：优先推进 #411 的安全文档更新，以提升项目对安全性的透明度；同时快速评审 #4714，若通过，可在即将发布的版本中提供更丰富的插件支持。

---

**结语**：NanoClaw 在本日维持了良好的社区活跃度与技术进度。核心目录管理已得到优化，安全与工具集成需求正处于讨论与实现阶段。整体项目健康度保持稳定，建议关注安全文档与新功能的快速交付。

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

**LobsterAI 2026‑12‑21 项目动态日报**

> GitHub: https://github.com/netease-youdao/LobsterAI

---

### 1. 今日速览  
- **活跃度**：24 h 内新增 2 条 issue（均为 BUG）与 1 条 PR；无版本发布，也无 PR 合并。  
- **工作流**：所有新问题已进入讨论阶段，PR 仍在审查中，项目整体保持“已开启”状态。  
- **社区关注**：Windows 托盘 CPU 占用异常与重启后模式切换失效，已引起用户关注。  

> **整体评价**：项目在功能开发与维护上保持相对稳定，但需快速定位与修复当前两大 BUG，以提升用户体验。

---

### 2. 版本发布  
> 无新版本发布，已跳过此节。

---

### 3. 项目进展  
- **PR #3122（待审）**  
  - **作者**：akshathayadav378-boop  
  - **摘要**：为 `YoudaoNote` 技能改进安全性，防止 API key 在命令行、历史记录或进程参数中泄露。  
  - **进度**：已提交，待社区/核心维护者审查。  
  - **影响**：提升安全合规性，暂无破坏性更改；若合并，将需更新用户在 `skills.yml` 中配置 API key 的方式（见 PR 内说明）。  

> **整体推进**：安全改进是关键里程碑，虽未合并，但已进入评审阶段，预计下周内完成。

---

### 4. 社区热点  
| 序号 | 议题 | 主要诉求 | 链接 |
|------|------|----------|------|
| 1 | **#3481** – Windows 托盘挂机时主进程 CPU 占用 | 用户报告在 Windows 11 16 核 CPU 上，最小化至托盘后主进程持续占用 14~15% CPU；渲染等子进程正常。 | https://github.com/netease-youdao/LobsterAI/issues/3481 |
| 2 | **#3480** – 重启后新建任务模式切换失效 | 新建任务页的运行模式（DSH/标准/PTC 等）无法切换，导致任务始终采用默认模式。 | https://github.com/netease-youdao/LobsterAI/issues/3480 |
| 3 | **#3122** – `YoudaoNote` API key 安全 | 保护 API key 不被泄露，提升安全合规性。 | https://github.com/netease-youdao/LobsterAI/pull/3122 |

> **热点分析**：两条 BUG 直接影响日常使用，安全 PR 关注合规需求。社区讨论集中在「性能」与「功能可用性」上。

---

### 5. Bug 与稳定性  
| 严重度 | 议题 | 描述 | 状态 | 修复 PR |
|--------|------|------|------|--------|
| **高** | #3481 | Windows 托盘挂机时主进程持续占用 2+ CPU 核心，影响系统整体性能 | **已开启** | 无 |
| **中** | #3480 | 重启后新建任务页模式切换无效，导致默认模式强制生效 | **已开启** | 无 |

> **备注**：两大 BUG 未收到任何 fix PR，建议优先排查 Electron 主进程日志、渲染进程间通信以及设置存储机制。

---

### 6. 功能请求与路线图信号  
- **功能请求**：暂无新增功能请求。  
- **路线图信号**：安全 PR (#3122) 暗示后续版本将注重 **安全合规** 与 **API key 管理**，建议后续版本规划中加入“安全配置管理”模块。

---

### 7. 用户反馈摘要  
- **#3481**：用户（Nevidebla）在评论中指出，CPU 占用已持续 22 小时，且渲染进程几乎不使用 CPU，提示可能是主进程循环或未释放资源。  
- **#3480**：作者（zouxiaoyang）强调，重启后只能通过离开「新建任务」页再回到页面来恢复模式切换功能，暗示页面挂载与状态同步出现问题。  

> **痛点**：用户关注的是系统资源占用与功能可用性；缺乏即时恢复方案与性能保证。

---

### 8. 待处理积压  
| 议题 | 说明 | 需关注点 |
|------|------|----------|
| **#3481** | 影响多用户的性能问题，未解决 | 需要排查 Electron 主进程循环、垃圾回收、IPC 调用 |
| **#3480** | 重启后新建任务模式失效，影响用户工作流程 | 检查配置存储、页面挂载逻辑、状态同步 |
| **#3122** | 安全改进 PR 待审 | 审查安全实现、更新文档与用户配置流程 |

> **建议**：对以上三条议题保持每日检查进度，并及时在 PR 中添加 **Bug‑Fix** 标签，确保维护者能快速定位与响应。  

--- 

**结语**：  
本日项目状态保持“活跃”但无版本更新，重点关注两大 BUG 与安全改进 PR。若能在 24 h 内推进 #3481 与 #3480 的定位与修复，将显著提升产品稳定性；同时及时合并 #3122 能为下一版本奠定更安全的基础。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报
**日期**: 2026-12-21
**数据范围**: 过去 24 小时 (2026-12-20 至 2026-12-21)

## 1. 今日速览
过去 24 小时内，Moltis 项目保持了中等偏上的开发活跃度，共出现 **11 条** Issue/PR 更新（3 Issues, 8 PRs）。开发重心明显向 **iOS 客户端体验优化** 和 **安全性加固** 倾斜，核心维护者 `penso` 连续合并了多项针对 DigitalOcean 部署流程、WebAuthn 认证及代码安全扫描告警的修复。同时，社区发现并报告了一个潜在的 **依赖投毒（Dependency Confusion）** 风险，维护团队迅速响应并进行了隔离处理。整体来看，项目处于稳健的特征迭代与漏洞修补阶段，无重大回归，基础设施稳定性显著提升。

## 2. 版本发布
**今日无新版本发布。**

*(注：虽然无 Release 标签，但已合并的多项重大修复建议尽快纳入下一个补丁版本中。)*

## 3. 项目进展
今日合并/关闭的 PR 主要集中在 iOS 端完善和安全合规两方面，极大地提升了产品的成熟度：

*   **iOS 部署与配套体验全面升级**
    *   合并了 [#1412](https://github.com/moltis-org/moltis/pull/1412) 和 [#1411](https://github.com/moltis-org/moltis/pull/1411)，解决了 DigitalOcean 冷启动时的配对超时和断连问题。通过优化异步 Worker 占用和 Cloud-init 流程，Droplet 启动后的可信连接建立更加稳健。
    *   合并了 [#1409](https://github.com/moltis-org/moltis/pull/1409)，强化了 Cloud-init 栈的安全设置（防火墙/IMDS），并引入了 6 步原生 iOS 注册向导，实现了 Web 端与 iOS 端的一致性（Parity）。
    *   合并了 [#1407](https://github.com/moltis-org/moltis/pull/1407) 和 [#1406](https://github.com/moltis-org/moltis/pull/1406)，将网关设置集成到 App 中，并重构了 SwiftUI 设置行组件，建立了设计系统文档。
*   **安全扫描告警清零**
    *   合并了 [#1353](https://github.com/moltis-org/moltis/pull/1353)，一次性解决了 CodeQL 报告的多项高优先级安全告警，涵盖路径遍历、DOM 渲染、子进程参数注入及 Webhook 反序列化等关键安全点。这是一个重要的安全里程碑。
*   **文件权限管理修复**
    *   合并了 [#1415](https://github.com/moltis-org/moltis/pull/1415)，修复了 `Edit`/`Write` 等操作后文件权限被静默降级为 `0600` 的问题。对于涉及可执行脚本或特定权限文件的用户，此修复至关重要。
*   **品牌展示更新**
    *   合并了 [#1408](https://github.com/moltis-org/moltis/pull/1408)，更新了社交媒体预览卡片，提升了项目的外部形象。

## 4. 社区热点
*   **安全警示与依赖治理**: Issue [#1413](https://github.com/moltis-org/moltis/issues/1413) 和 [#1414](https://github.com/moltis-org/moltis/issues/1414) 成为今日焦点。用户 `sga95` 指出捆绑技能（bundled skills）中的安装指引指向了一个未被官方持有的 PyPI 包名。虽然评论数为 0，但鉴于其涉及**供应链安全（Supply Chain Security）**，社区关注度通常极高。维护团队已快速关闭其中一个标记为已处理，另一保持开放以验证状态。

## 5. Bug 与稳定性
按严重程度排列：

1.  **[严重] 潜在供应链攻击/依赖混淆 (Supply Chain Risk)**
    *   **Issue**: [#1413](https://github.com/moltis-org/moltis/issues/1413) / [#1414](https://github.com/moltis-org/moltis/issues/1414)
    *   **描述**: 技能安装脚本建议使用 `pip install <name>`，但该名称在 PyPI 上由第三方账户注册（2026年6月-7月期间），存在被恶意利用的风险。
    *   **状态**: 已有修复迹象（#1414 Closed），需确认所有文档和技能文件均已更正。
2.  **[中等] 文件权限意外变更**
    *   **Issue**: 关联 PR [#1415](https://github.com/moltis-org/moltis/pull/1415) (Fixes #1395)
    *   **描述**: 编写/编辑文件后，原有文件权限（如 0644/0755）被错误重置为 0600。
    *   **状态**: **已修复** (PR Merged)。
3.  **[低] iOS 端连接不稳定**
    *   **Issue**: 关联 PRs [#1411](https://github.com/moltis-org/moltis/pull/1411), [#1412](https://github.com/moltis-org/moltis/pull/1412)
    *   **描述**: DigitalOcean 网关冷启动时，iOS 设备配对超时或保存中断。
    *   **状态**: **已修复** (PRs Merged)。
4.  **[低] Tool Call 元数据混淆**
    *   **Issue**: [#1410](https://github.com/moltis-org/moltis/issues/1410)
    *   **描述**: 用户 `dicenest` 报告工具调用时的 `function.name` 被会话元数据（如 `_accept_language`）覆盖，导致 "unknown tool" 错误。
    *   **状态**: **待处理** (Open, 0 评论/点赞)。目前无关联的 Fix PR，需开发者排查 Session 上下文传递逻辑。

## 6. 功能请求与路线图信号
*   **iOS 与 Web 功能对齐 (Parity)**: 通过 PRs [#1407](https://github.com/moltis-org/moltis/pull/1407) 和 [#1409](https://github.com/moltis-org/moltis/pull/1409) 可以看出，团队正在努力缩小 iOS 客户端与 Web 端的功能差距，特别是设置管理和入门引导。这暗示未来版本可能会进一步下放云端管理功能至移动端。
*   **设计系统化**: PR [#1406](https://github.com/moltis-org/moltis/pull/1406) 引入了设计系统文档和共享组件，表明团队正从“快速迭代”转向“质量与一致性维护”阶段，为后续大型 UI 重构打下基础。

## 7. 用户反馈摘要
*   **安全敏感度提升**: 用户 `sga95` 详细调查了 PyPI 包名占位问题，显示出用户群体对开源项目依赖安全的高度警惕。这要求项目在发布前必须包含严格的包名白名单检查。
*   **云部署体验痛点**: 虽然今日无新 Issues 专门提及，但连续三个 iOS/DigitalOcean 相关的修复 PR 表明，用户在“一键部署”场景下遇到了启动慢、凭证同步失败等实际痛点。今天的修复直接回应了这些隐含的稳定性需求。
*   **开发者/高级用户细节关注**: 文件权限问题（#1395）虽未在今日 Issue 列表中单独列为新 Bug（属于已有 Issue 的修复），但反映了高级用户对文件系统完整性的严格要求。

## 8. 待处理积压
*   **Issue [#1410](https://github.com/moltis-org/moltis/issues/1410)**: `[bug] Tool call function.name replaced by session metadata`
    *   **风险**: 这是一个逻辑 Bug，可能导致特定会话下的工具执行失败。由于涉及核心 Agent 循环（Tool Call），建议优先指派给核心后端开发人员排查。目前 0 评论，可能需要维护者主动介入复现。
*   **Issue [#1413](https://github.com/moltis-org/moltis/issues/1413)**: 虽然 [#1414] 已关闭，但 [#1413] 仍处于 Open 状态。需确认这是否是重复提交或者是针对不同文件路径的相同问题。如果所有实例已修复，建议维护者添加标签并关闭，或说明保留原因。

---
**分析师备注**:
Moltis 团队在安全响应速度上表现出色（今日关闭/修复了安全扫描和供应链风险提示）。建议在下一次 Release Notes 中特别强调 **CodeQL 告警清零** 和 **依赖供应链安全加固**，以增强企业用户或安全敏感型用户的信任。同时，关注 Issue #1410 的解决进度，以免影响多步推理任务的稳定性。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报
**日期**: 2026-12-21  
**项目**: CoPaw (agentscope-ai/CoPaw)  
**前一日数据基准**: 2026-12-20

## 1. 今日速览
CoPaw 项目今日保持**高活跃度**，过去24小时内产生了13条 Issue 更新和10条 PR 更新。核心开发重心集中在**稳定性修复**与**用户体验优化**上，特别是针对模型上下文管理、微信渠道插件的高频轮询Bug以及移动端体验问题。社区贡献者非常积极，多名用户提出了高质量的 Bug 报告和改进建议。开发团队响应迅速，针对几乎所有今日报告的关键 Bug（如会话模型失效、附件路径解析错误、后台任务取消状态丢失）均已同步提交了对应的修复 PR，显示出极高的维护效率。

## 2. 版本发布
无新版本发布。当前稳定版为 **2.3.1**，测试版/开发版包含 **2.3.2b1**。

## 3. 项目进展
今日合并/关闭的实质性代码变更较少（主要 PR 处于待合并 Review 状态），但已有的合并动作主要集中在文档和早期阶段的插件支持上。
*   **Chrome 插件远程桥接支持 (PR #7054)**: [已关闭/合并待定] 该 PR 旨在打破 Chrome 扩展仅能绑定本地回环地址（Loopback）的限制，支持 LAN/网络环境下的浏览器连接。虽然标记为 Closed，但其功能对于企业级部署至关重要，需确认是否已正式合入主干或通过其他 PR 实现。链接: [PR #7054](https://github.com/agentscope-ai/CoPaw/pull/7054)

*(注：今日大部分修复性工作均以 Open 状态的 PR 形式存在，等待 Code Review，具体进展详见下文 Bug 部分。)*

## 4. 社区热点
**最活跃 Issue**: [#8882 Long-term Memory Archival](https://github.com/agentscope-ai/CoPaw/issues/8882)
*   **状态**: Open | **评论**: 7 | **热度**: 高
*   **核心诉求**: 用户反馈智能体“总是忘记”关键信息，同时陈旧记忆堆积导致性能或逻辑问题。当前机制缺乏 TTL（生存时间）、引用计数和衰减机制。
*   **分析**: 这是 CoPaw 作为长期记忆助手的核心痛点。社区呼吁将“删除”改为“状态变更（归档）”，并引入引用计数机制。这不仅是一个功能请求，更是对架构层记忆管理策略的挑战。高评论量表明该问题影响面广，且用户对此高度关注。

**其他热点**:
*   [#9377 Stale session-level model override](https://github.com/agentscope-ai/CoPaw/issues/9377): 4条评论，聚焦于 IM 渠道中模型选择失效后的恢复难题。
*   [#9289 Console chat uploads lose attachments](https://github.com/agentscope-ai/CoPaw/issues/9289): 3条评论，涉及文件路径解析的边缘用例。

## 5. Bug 与稳定性
今日报告的 Bug 主要集中在**状态管理一致性**和**特定渠道/环境的兼容性**上。开发团队对响应速度极快，多数 Bug 已关联修复 PR。

| 严重程度 | Bug ID | 描述 | 影响范围 | 修复状态 (PR) | 链接 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Critical** | [#9368](https://github.com/agentscope-ai/CoPaw/issues/9368) | **WeChat 插件死循环**: `getupdates` 返回 errcode=-14 时，轮询频率高达 ~25 req/s，导致日志洪水且无法触发重连。 | WeChat 渠道用户，服务器资源消耗大 | **无直接 Fix PR** (需关注) | Issue #9368 |
| **High** | [#9377](https://github.com/agentscope-ai/CoPaw/issues/9377) | **会话模型锁死**: 若保存的模型提供商被禁用，对话将卡死，尤其在 IM 渠道中无法通过 UI 恢复。 | 所有长期运行会话 | **Fixed**: [PR #9389](https://github.com/agentscope-ai/CoPaw/pull/9389) 添加 `/model inherit` 命令 | Issue #9377 / PR #9389 |
| **High** | [#9384](https://github.com/agentscope-ai/CoPaw/issues/9384) | **后台 Fork 状态泄漏**: 任务取消时，pending 状态未清理，错误地对外暴露分支信息。 | 使用后台任务/多 Agent 协作的用户 | **Fixed**: [PR #9386](https://github.com/agentscope-ai/CoPaw/pull/9386) 保持响应一致性 | Issue #9384 / PR #9386 |
| **Medium** | [#9390](https://github.com/agentscope-ai/CoPaw/issues/9390) | **Hub Docker 权限 401**: 缺少 `QWENPAW_RUNTIME_API_URL` 导致子 Agent 调用失败。 | Docker Hub 部署用户 | **Pending** (暂无 PR) | Issue #9390 |
| **Medium** | [#9289](https://github.com/agentscope-ai/CoPaw/issues/9289) | **附件路径解析错误**: 路径包含 `#`, `?`, `%20` 时，Console 上传后丢失文件名或返回 404。 | 所有用户 (边缘用例) | **Fixed**: [PR #9381](https://github.com/agentscope-ai/CoPaw/pull/9381) 保留特殊字符 | Issue #9289 / PR #9381 |
| **Low** | [#9383](https://github.com/agentscope-ai/CoPaw/issues/9383) | **exFAT SQLite 兼容**: 在 exFAT 文件系统上，首次写入后 inode 变化导致 `SQLITE_READONLY_DBMOVED`。 | 使用 exFAT 卷作为数据盘的用户 | **Fixed**: [PR #9383](https://github.com/agentscope-ai/CoPaw/pull/9383) 安全初始化 | Issue #9383 / PR #9383 |
| **Low** | [#9379](https://github.com/agentscope-ai/CoPaw/issues/9379) | **源码安装依赖缺失**: 未声明 `pip >= 26.2.2` 导致 Creator 插件安装失败。 | 源码部署用户 | **Fixed**: [PR #9380](https://github.com/agentscope-ai/CoPaw/pull/9380) 更新文档与错误提示 | Issue #9379 / PR #9380 |

## 6. 功能请求与路线图信号

1.  **多模态/计算机操作增强**:
    *   **[#9382 Skydive-inspired Computer Use](https://github.com/agentscope-ai/CoPaw/issues/9382)**: 用户请求跨平台（Win/macOS/Linux）实时计算机操作模式，包括增量动作、屏幕捕获关键帧选择、语音引导。
    *   *信号*: 这是一个大规模特性请求（size/XXXL），表明用户对 Agent 从“对话”向“操作”落地的强烈需求。目前无对应 PR，属于长期路线图信号。

2.  **多渠道会话管理**:
    *   **[#8710 Per-conversation session binding](https://github.com/agentscope-ai/CoPaw/issues/8710)**: 用户在微信等 IM 渠道中期望能像 Web 端一样切换/新建会话，而非所有消息捆绑在同一个 `session_id` 中。
    *   *信号*: 移动端/IM 端的交互范式正在从“单一长会话”向“多会话管理”演进。该 Issue 已存在一个月，需评估优先级。

3.  **记忆架构重构**:
    *   **[#8882 Reference-counted archival](https://github.com/agentscope-ai/CoPaw/issues/8882)**: 建议引入引用计数和 TTL 机制替代简单的删除/保留。
    *   *信号*: 记忆模块可能即将 undergo 架构级重构。此功能的实现将显著提升长期智能体的可用性和性能。

4.  **文档与示例**:
    *   **[#9391](https://github.com/agentscope-ai/CoPaw/issues/9391) & [#9385](https://github.com/agentscope-ai/CoPaw/issues/9385)**: 社区贡献者主动提出添加购物/预订工作流的交易合规示例，以及零认证的 Remote MCP 示例。
    *   *信号*: MCP (Model Context Protocol) 生态正在快速增长，用户需要更多具体的、无需复杂配置的入门示例。

## 7. 用户反馈摘要

*   **痛点 - 记忆不可靠**: 多个 Issue (#8882, #9376) 反映出的核心痛点是“智能体忘记重要事情”或“记忆污染”。用户不仅希望 Agent “记住”，更希望它“智能地遗忘”或“归档”，而不是简单地丢弃或无限累积。
*   **痛点 - 渠道体验割裂**: 用户对比 Web Console 和 IM 渠道（微信/DingTalk）及移动端时，发现功能不对等（如 #8710 的会话切换、#8745 的移动端 UI 误导）。IM 渠道被视为“二等公民”，缺乏精细化的控制命令（如 `/model`, `/new`）。
*   **需求 - 可观测与可恢复性**: 用户对于 Agent 行为的可预测性要求提高。当模型配置变更导致会话卡死时（#9377），用户期望有优雅的错误提示和一键恢复机制，而不是简单的报错。
*   **积极反馈 - 快速响应**: 社区用户对开发团队对 Bug 的快速反应（当日提交 PR）表示认可，尤其是针对边缘用例（特殊文件名、特定文件系统）的修复，提升了专业度感知。

## 8. 待处理积压

*   **[#8882 Memory Archival](https://github.com/agentscope-ai/CoPaw/issues/8882)**:
    *   *状态*: Open, 7 Comments
    *   *风险*: 这是一个基础架构问题。如果长期不解决，随着用户数据积累，性能下降和逻辑混乱的问题将变得不可逆。建议作为下一个大版本（3.0?）的核心特性或重要 Patch 处理。
*   **[#8710 IM Session Binding](https://github.com/agentscope-ai/CoPaw/issues/8710)**:
    *   *状态*: Open, 2 Comments (Last updated Dec 20)
    *   *风险*: 影响大量 IM 渠道用户的日常使用体验。虽然评论数不多，但属于“高频低痛”问题，长期忽略可能导致用户流失。
*   **[#9368 WeChat Polling Loop](https://github.com/agentscope-ai/CoPaw/issues/9368)**:
    *   *状态*: Open, **No Fix PR**
    *   *风险*: **最高优先级风险**。这不仅仅是一个 Bug，而是一个资源耗尽型 Bug（DoS Risk）。如果在生产环境中广泛部署，可能导致服务器过载。需立即安排修复，即使没有新功能 PR，也应尽快提交 Hotfix。
*   **[#9165 Switch Execution Harnesses](https://github.com/agentscope-ai/CoPaw/pull/9165)**:
    *   *状态*: Open (size/XXXL), 2026-12-09 Created
    *   *风险*: 大型 PR，涉及核心执行架构变更。Review 周期可能较长。需确保核心维护者分配时间审查，避免阻塞其他小 Bug 的合并。

### 维护者建议行动项
1.  **立即处理**: 针对 [Issue #9368](https://github.com/agentscope-ai/CoPaw/issues/9368) 中的 WeChat 插件轮询死循环问题，发布临时补丁或官方指南告知用户如何限制重试频率。
2.  **加速 Review**: 集中 Review 由 `Jack4A` 提交的系列小修复 PR (#9389, #9388, #9387, #9386, #9381, #9380, #9383, #9387)，这些 PR 关联了多个高优 Bug，批量合并可快速提升版本稳定性。
3.  **架构规划**: 启动关于 [#8882](https://github.com/agentscope-ai/CoPaw/issues/8882) 记忆管理架构变更的专项设计讨论，制定明确的时间表。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目日报 (2026-12-21)

## 1. 今日速览
ZeroClaw 项目在 2026-12-21 保持了高活跃度的开发状态。过去24小时内，项目新增了 35 个 Issue 和 50 个 Pull Request，显示出社区参与度极高。尽管没有新版本发布，但代码库在 **Runtime (运行时)**、**Security (安全)**、**Channels (渠道)** 和 **Memory (记忆)** 等核心领域持续迭代。今日重点关注了 `HEARTBEAT_OK` 消息处理的静默化、MCP (Model Context Protocol) 的健康检查示例以及 Gemini 交互 API 的集成，表明项目正致力于提升 Agent 运行的稳定性和交互体验。

## 2. 版本发布
**无新版本发布。**

## 3. 项目进展
尽管无新版本，今日的 PR 活跃度表明代码库正处于一个密集的集成阶段，多个功能正在合并或准备合并：
*   **Runtime & Cron 优化**：PR #13524 修复了 Cron 调度器中 `HEARTBEAT_OK` 被误视为消息的问题，防止了无意义的用户通知，提升了调度系统的纯净度。
*   **文档与设计决策记录**：多个 PR (#13525, #13530, #13537) 正在记录 ADR (Architecture Decision Record)，为运行时异常处理和调度抖动机制建立规范文档。
*   **MCP 生态扩展**：PR #13527 增加了 Health Vietnam 的 MCP 示例，丰富了项目工具集的文档支持。
*   **Web Search Provider**：PR #13528 和 #12938 (已关闭) 增加了 Context.dev 和 SearchApi 作为可选的 Web 搜索后端，增强了 Agent 的信息获取能力。
*   **Gemini 安全增强**：PR #13529 (高风险) 为 Gemini 提供商增加了 Interactions API 和 per-user quota DPoP 路由，解决了安全性问题。

## 4. 社区热点
以下 Issues 和 PR 获得了最多的关注和讨论，反映了当前社区最迫切的需求：

*   **RFC: Scoped use of operator-managed outbound credentials (#12422)**
    *   **热度**：29 评论
    *   **分析**：这是一个关于安全架构的重要 RFC。需求在于允许操作员授权 Agent 执行特定服务任务，而无需向模型或聊天上下文泄露底层凭证。这触及了 ZeroClaw 的核心安全模型，引发了关于 Operator Managed Credentials 的深入技术探讨。
    *   [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/12422)

*   **[Feature]: Write-only WebUI credential management and scoped secret references (#12373)**
    *   **热度**：8 评论
    *   **分析**：作为 #12422 的延伸，此需求强调在 WebUI 中实现仅写凭证管理和作用域密钥引用，旨在改善开发体验和安全性。
    *   [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/12373)

*   **[Feature]: Merge split inbound messages reliably... (#11553)**
    *   **热度**：7 评论
    *   **分析**：关注 Signal 等渠道的消息合并问题，特别是去抖动和附件保留，这是多渠道通信稳定性的重要优化。
    *   [链接](https://github.com/zeroclaw-labs/zeroclaw/issues/11553)

## 5. Bug 与稳定性
今日报告的 Bug 涉及多个严重等级，主要集中在运行时和特定平台兼容性上：

*   **S1 - Workflow Blocked**
    *   **#10807**: MCP 连接因一次恢复失败而永久“中毒”。当 MCP 服务器短暂不可达时，系统可能无法自动恢复，导致工具调用失败。
    *   **#11608**: Telegram 监听器在遇到黑洞请求时会永久挂起，缺乏自动恢复机制。
*   **S2 - Degraded Behavior**
    *   **#9940**: Cron 交付通道无法解析，导致调度任务失败。
    *   **#11991**: Email 通道的 HTML 邮件包含原始标记和任意图片 URL，存在潜在的安全风险。
    *   **#13390 / #13389**: Markdown 记忆后端在读取 UTF-16LE 编码的日志文件时失败，影响记忆功能的可用性。
    *   **#13521**: `HEARTBEAT_OK` 被原样发送给用户，干扰正常对话（虽已有 PR 修复）。
*   **Windows 平台问题**
    *   **#8800**: Windows 上崩溃的进程可能留下僵尸端口，阻止新守护进程启动。
    *   **#12124**: Windows 默认禁止路径配置不完整，未覆盖 `%APPDATA%` 等常见目录，可能误伤系统敏感文件。

## 6. 功能请求与路线图信号
从 Issues 和 PR 可以看出项目下一阶段的重点方向：

*   **Identity & Access (身份与访问)**: #12422 和 #12373 表明项目正在深入探索 **Operator-managed credentials** 和 **Scoped Secrets**，这是提升 ZeroClaw 安全性和可管理性的关键。
*   **Channel Ecosystem (渠道生态)**: 长期存在的 PR #11194 (添加 Microsoft Teams 渠道) 仍在讨论中，同时针对现有渠道 (Matrix, Signal, Telegram) 的微调 (如 #8541 线程历史, #11955 健康状态) 是活跃话题。
*   **Runtime Robustness (运行时健壮性)**: 对 Cron 调度 (Add jitter), Agent Prompt 缓存 (避免 busting), 以及工具延迟加载 的修复，显示出项目致力于提高长时间运行的稳定性。

## 7. 用户反馈摘要
*   **开发体验痛点**: 用户反馈 Windows 平台上的端口残留问题严重阻碍了重启流程；CLI 配置在授权编辑时存在状态不同步的问题 (#10876)。
*   **功能可用性**: 用户发现即使设置了无默认交付目标的提醒，系统仍声称已设置，导致实际收不到消息 (#13493)。
*   **性能与成本**: 开发者关注 Prompt 缓存被破坏 (#11703) 以及分类器成本未被记录 (#10782) 导致的潜在计费问题。

## 8. 待处理积压
*   **长期未决的功能**: #11194 (Microsoft Teams 渠道) 已创建数月，代码量 XL，可能需要更多资源评估和测试。
*   **高优先级 Bug**: #10807 (MCP 永久中毒) 和 #9940 (Cron 通道解析失败) 处于 `in-progress` 状态，但未显示已关闭，需关注是否已修复。
*   **设计决策待定**: #12707 (Daemon-held OIDC refresh grants) 处于 Tracker 状态，涉及复杂的安全设计变更，需维护者明确实施路径。

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*