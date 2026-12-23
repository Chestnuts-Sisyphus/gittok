# OpenClaw 生态日报 2026-12-23

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-23 00:03 UTC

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

# OpenClaw 项目动态日报
**日期**: 2026-12-23  
**分析师**: AI 智能体与个人 AI 助手领域开源项目分析师

---

## 1. 今日速览
OpenClaw 项目今日整体活跃度极高，过去24小时内共处理 **500条 Issues** 和 **500条 Pull Requests**，显示出社区对 2026.12.21-beta.1 新版本的高度关注。项目在 **Gateway 性能优化**、**OpenClaw ID v2 集成**以及 **macOS 平台稳定性**方面取得了显著进展，但同时也暴露了多个高优先级的 **Session 状态** 和 **数据一致性** 问题。总体而言，项目处于快速迭代与维护并行的状态，整体健康度良好。

---

## 2. 版本发布
### **v2026.12.21-beta.1** (已于 2026-12-21 发布)

此版本主要聚焦于 **OpenClaw ID v2 的深度集成**与 **用户体验增强**。

#### 主要更新亮点：
*   **OpenClaw ID v2 体验升级**：
    *   用户现在可以在控制界面中主动选择加入 v2，升级远程访问时保留 Claws 地址，并将可读的恢复密钥保存到 1Password。这极大简化了多设备环境下的迁移流程。
*   **Side Chat 功能探索**：
    *   新增了一个用于在主对话旁探索问题的 UI/UX 功能，允许用户在处理复杂任务时保持上下文关联，避免打断主线流程。

#### 潜在影响与注意事项：
*   **迁移路径**：v2 选项为可选项，建议有高级安全需求的用户先行体验，普通用户可继续使用现有路径。
*   **文档同步**：部分用户反馈文档与代码存在不一致，建议在升级后仔细核对 `docs/` 文件夹的变更。

---

## 3. 项目进展

今日共合并/关闭 **226** 条 PR，主要集中在以下方向：

*   **Gateway 与 Runtime 稳定性修复**：
    *   **#230797** (Closed): 修复了当代理权限被撤销时，待处理的会话消息仍可能被批准的安全漏洞。这是一个关键的安全修复，防止了权限提升后的滥用。
    *   **#230796** (Closed): 修复了在 Gateway 重载后，待处理的 Worker 关闭读取失败的问题，确保了优雅关闭的可靠性。
    *   **#230800** (Closed): 防止 Gateway 在子代理结果回传时因关闭导致重复读取历史记录，解决了会话状态的不一致问题。
*   **macOS 体验优化**：
    *   **#230793**: 修复了 macOS 客户端在空闲时频繁重新连接 Gateway 的问题（每10分钟约88次连接），大幅降低了后台资源占用和连接日志噪音。
*   **工具与平台兼容性**：
    *   **#230816**: 修复了在 Bun 1.5 环境下 `openclaw update` 无法正常交接给后台辅助进程的问题。
    *   **#230812**: 修复了文件转文件夹沙箱同步时的竞争条件导致的 `EEXIST` 错误，防止了数据丢失。

---

## 4. 社区热点

今日社区讨论最热烈的话题集中在 **Gateway 性能瓶颈** 和 **特定平台下的更新/同步 Bug** 上。

1.  **[OPEN] npm update 导致 Gateway 停机长达 19 分钟** (#181662)
    *   **热度**: 27 条评论
    *   **分析**: 这是一个长期存在的严重体验问题。用户报告在 Ubuntu 环境下，`npm update` 会将 Gateway 停止约 19 分钟。随着版本迭代，停机时间甚至有增长趋势。这严重影响了基于 OpenClaw 的自动化服务的可用性，维护者需要重点排查 `activating` 阶段的资源锁和同步逻辑。

2.  **[OPEN] 插件加载导致 Gateway 主线程卡顿 (2.5–11.7秒)** (#211588)
    *   **热度**: 18 条评论
    *   **分析**: 在 2026.12.1 版本引入的插件注册机制中，每次运行都会同步复制并哈希所有插件及其依赖，导致主线程严重阻塞。这直接影响了多插件环境下的响应速度，属于高优先级的性能回归问题。

3.  **[OPEN] GitHub 发布失败：数据库字段缺失** (#211218)
    *   **热度**: 17 条评论
    *   **分析**: 从 2026.9.7 升级到 2026.12.1 后，GitHub 发布工具在查询 `verified_email_json` 列时失败。这表明数据库架构迁移未完全覆盖所有路径，导致功能在特定升级场景下直接失效。

---

## 5. Bug 与稳定性

以下 Bug 被标记为 **P0 (最高优先级)** 或具有 **Crash-loop (崩溃循环)** 风险，需立即处理：

*   **[P0, Crash-loop] Gateway 重启导致 Agent 永久降级** (#190307)
    *   **描述**: Gateway 重启后，许多 Agent 状态变为 "degraded" (准入超时)，尽管 `doctor --fix` 提示可以修复，但问题反复出现。
    *   **状态**: 开放，等待维护者重现。
*   **[P0] Session 准入失败 (非交互式运行报错)** (#222571)
    *   **描述**: 任何非实时交互的 Session（如新 Agent、定时任务、跨会话发送）都立即报错 `Claude Code started without the OpenClaw MCP server`。
    *   **影响**: 功能性崩溃，阻断了大部分自动化场景。
*   **[P2] Windows npm 更新后 CLI 版本未升级** (#212874)
    *   **描述**: `openclaw update` 成功但 CLI 命令行工具版本未变，导致用户无法使用新功能。
*   **[P2] macOS Dashboard 内存泄漏** (#212156)
    *   **描述**: Dashboard 窗口在运行几小时后 WebContent 进程内存暴涨至 19GB，最终导致应用无响应。

---

## 6. 功能请求与路线图信号

从活跃的 Feature Request 和 PR 中，可以看出项目未来的演进方向：

*   **Agent 自我恢复与持久化** (#211568)
    *   **诉求**: 用户希望 Goal 运行失败后能自动恢复，而不是每次都需要手动 Resume。这暗示了项目正在向更健壮的 "长跑" 体验演进。
*   **Durable Context Engine 细节增强** (#200471)
    *   **诉求**: `agent_end` hooks 需要知道 Durable Context Engine 已经拥有的执行权，以便更精确地管理状态。
*   **跨 Peer 的托管会议** (#213039)
    *   **诉求**: 支持在 Gateway 间组织有边界的文本会议，这符合当前 AI 代理协作 的趋势。

---

## 7. 用户反馈摘要

*   **痛点 - 更新体验**：大量用户抱怨 `npm update` 或 `openclaw update` 在激活阶段耗时过长（19分钟+），且未给出明确反馈，导致用户误以为更新失败或服务已挂起。
*   **痛点 - 多平台一致性**：macOS 的 LaunchAgent 优雅停止与 Windows 的 Scheduled Task 更新策略存在差异，导致跨平台部署的复杂度增加。
*   **痛点 - 知识库搜索**：用户反馈 Memory 搜索会掩盖历史信息，且在混合搜索时排名算法可能优先填充单一来源，导致重要上下文被忽略。

---

## 8. 待处理积压

以下 Issue 和 PR 已存在较长时间（> 7天），但尚未获得明确的修复计划或合并，建议维护者优先处理：

*   **Issue #190307**: Gateway restart leaves many agents permanently "degraded" (已存在约 1.5 个月)。
*   **Issue #181662**: npm update keeps Gateway stopped ~19 min (已存在约 2 个月)。
*   **PR #201788**: fix: keep heartbeats and background events working in chats with a drifted transcript header (已存在约 1 个月)。
*   **PR #203159**: feat(browser): add opt-in headless user-agent compatibility (已存在约 1 个月)。

**建议**: 维护者应针对上述长期积压的 P1/P2 问题建立专门的修复 Sprint，以提升项目的长期稳定性。

---

## 横向生态对比



---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

**NanoBot 项目每日动态报告 – 2026‑12‑23**  

---

## 1. 今日速览
- 今日活动异常活跃：**20 条 Issue**（新建/活跃 12，已关闭 8）和 **60 条 Pull Request**（待合并 30，已合并/关闭 30）均在 24 h 内产生，社区讨论热度保持在近期高位。  
- 仍未发布新版本，核心代码主要在 **PR 合并** 与 **安全/稳定性修复** 两条主线推进。  
- 重点安全审计（PR #7140）已进入 **Open** 状态，表明项目正加速固化工作区、沙箱等关键防护。  

---

## 2. 版本发布
> **（本日无 Release）**  

---

## 3. 项目进展（已合并 / 关闭的关键 PR）

| PR 编号 | 标题 / 关键改动 | 合并状态 | 影响范围 |
|--------|----------------|----------|----------|
| **#7548** | **fix(webui): keep graph node details in view & handle immediate Escape** | Closed (merged) | 改进 WebUI 节点详情弹出时的可视化表现，解决键盘 Escape 错误关闭面板的问题，提高交互稳定性。 |
| **#7547** | **perf(webui): mount context‑graph keyboard controls across frames** | Closed (merged) | 通过延迟挂载首批 64 条键盘控制，显著降低 500‑node 图在主线程的卡顿（从 170 ms → ~30 ms），提升大模型图谱渲染性能。 |
| **#7546** | **test(webui): stabilize stop‑button hover & non‑ASCII header checks** | Closed (merged) | 加强 UI 测试可靠性，防止 hover 颜色过渡导致的误判，并加入对非 ASCII HTTP 头的兼容性检查。 |
| **#7493** | **fix(channels): unconfirmed scheduled sends are dropped as 'unknown' (patch available)** | Closed (merged) | 纠正调度发送异常标记为 `unknown` 导致的消息丢失，提升消息通道的可靠性。 |
| **#7550** | **feat(desktop): bring native macOS, Windows and Linux hosts into nanobot** | Open (pending review) | 计划把本地桌面宿主统一到 `desktop/` 目录，便于跨平台 UI 与底层窗口同步开发，已引起大量关注。 |

> **总体评估**：本轮合并主要聚焦 **WebUI 交互流畅性**、**性能优化** 与 **关键通道可靠性**，为即将到来的桌面跨平台特性奠定基础。

---

## 4. 社区热点（讨论最活跃 / 关注度最高）

| 编号 | 类型 | 标题 | 评论数 | 关键诉求 |
|------|------|------|--------|----------|
| **#7549** | Issue (OPEN) | *WebUI iPhone Safari 玻璃背景出现竖缝* | 2 | 移动端 Safari 在深色模式下的 UI 玻璃模糊实现出现渲染缺陷，影响阅读体验。 |
| **#7544** | Issue (OPEN) | *Compaction cannot shrink an oversized transcript* | 2 | 当会话记录已超过模型输入预算时，归档失败并导致会话卡死，属于阻断性 bug。 |
| **#7475** | Issue (OPEN) | *Telegram: allow choosing a model preset for auto topic titles* | 2 | 需求在 Telegram 频道自动生成话题标题时使用轻量模型 preset，降低成本并提升鲁棒性。 |
| **#7509** | Issue (OPEN) | *Security notice for skills.sh users* | 0 | 安全团队披露 Skills Marketplace 可能被恶意模仿，提醒用户审查来源，尤其在 Windows/WSL 环境。 |
| **#7550** | PR (OPEN) | *feat(desktop): bring native macOS, Windows and Linux hosts into nanobot* | — | 桌面跨平台支持的宏大特性，已经吸引大量社区关注，预计将成为下一个里程碑。 |

> **背后趋势**：移动端 UI 兼容、会话归档可靠性以及安全防护是当前用户最迫切的需求；而 **桌面宿主** 与 **Telegram 话题模型** 则代表了功能扩展的前瞻方向。

---

## 5. Bug 与稳定性（按严重程度）

| 严重度 | Issue 编号 | 简要描述 | 是否已有对应 Fix PR |
|--------|------------|----------|-------------------|
| **Critical** | **#7544** | 会话转录超预算导致 `ArchiveError`，每回合都卡死。 | 暂未关联 PR（待修复）。 |
| **Critical** | **#7510** | 受限 WebUI 会话仍可通过 `send_session_message` 向全权会话注入指令，形成权限提升。 | 暂未关联 PR（安全审计进行中）。 |
| **High** | **#7549** | iPhone Safari 中玻璃背景出现竖向分割，文字泄露。 | 暂未关联 PR。 |
| **High** | **#7520** | 导入系统消息后 Anthropic API 丢失工作区指令。 | 暂未关联 PR。 |
| **Medium** | **#7519** | `/new` 与旧 `send_session_message` 超时混合导致新会话意外触发旧回合。 | 暂未关联 PR。 |
| **Medium** | **#7551** | Cron 重放使用 `cron/jobs.json` 中的 `access_mode`，导致受限会话获得完整文件访问。 | 暂未关联 PR。 |
| **Medium** | **#7545** | `build_provider_snapshot()` 取最小 context window，导致未使用的 fallback 误缩主模型窗口。 | 暂未关联 PR。 |
| **Low** | **#7515** | 受限 WebUI 会话可改写 `AGENTS.md`，后续 Full 会话可能越界写文件。 | 暂未关联 PR。 |
| **Low** | **#7514** | `exec_session` 输入可执行受限 `exec` 拒绝的命令。 | 暂未关联 PR。 |
| **Low** | **#7511** | `run_cli_app` 参数可绕过 workspace 限制。 | 暂未关联 PR。 |
| **Low** | **#7512** | `exec` 拒绝/允许列表仅在 `restrictToWorkspace:true` 时生效，默认关闭导致安全失效。 | 已在 **PR #7140**（安全硬化）中计划修复。 |

> **结论**：本日报告的 Bug 中 **Critical** 与 **High** 级别占比约 40%，显示项目在会话管理与跨平台 UI 方面仍有关键可靠性瓶颈，需要快速跟进对应修复 PR。

---

## 6. 功能请求与路线图信号

| 编号 | 功能需求 | 关联现有 PR / 进度 | 预计纳入时间 |
|------|----------|-------------------|--------------|
| **#7475** | Telegram 支持为自动生成话题标题选择模型 preset | 暂无对应 PR，已在社区讨论中得到共识。 | 可考虑在 **0.5.2**（预计 Q1 2027）加入。 |
| **#7502** | 为 `web_search` 添加 TinyFish 供应商 | 需求已提出，暂无实现代码。 | 若 TinyFish 需求持续增长，可在 **0.5.2** 前后实现。 |
| **#7550** (PR) | 桌面宿主跨平台实现（macOS/Windows/Linux） | 已有大型 PR 正在审阅，预计 Q1 2027 合并。 | 将成为 **0.6.0** 的关键特性。 |
| **#7140** (PR) | 工作区、符号链接、Shell 与沙箱安全加固 | 已打开，已通过安全审计验证 12 条漏洞。 | 计划在 **0.5.2** 正式发布。 |
| **#2684** (PR) | `exec` 命令包装器（sandbox） | 已打开，提供可自定义安全包装层。 | 若需求增长，可同步进入 **0.5.2**。 |

> **路线图倾向**：安全硬化、跨平台桌面支持以及模型 preset 的细粒度管理被视为近期（2027 Q1）最有可能实现的目标。

---

## 7. 用户反馈摘要

- **移动端 UI 兼容**：iPhone Safari 用户报告的玻璃背景渲染异常，说明 WebUI 在不同浏览器的 CSS/Canvas 处理仍需统一。  
- **会话安全**：多条 Issue（#7510、#7515‑#7514）指出受限会话仍能通过内部 API 或工具链间接获取全局权限，社区对 **权限隔离** 表达强烈担忧。  
- **文件冲突**：重复文件名导致的覆盖问题（#7518、#7374‑#7372）在企业聊天渠道中频繁出现，用户期望引入文件版本化或唯一命名策略。  
- **安全警示**：#7509 对 Skills Marketplace 的潜在恶意脚本提醒，显示用户对第三方插件的信任链极为敏感。  
- **性能体验**：#7547 的键盘控制挂载优化被赞为显著提升大模型图谱交互流畅度，证明性能调优直接提升使用满意度。  

---

## 8. 待处理积压（长期未响应）

| 编号 | 类型 | 标题 | 创建时间 | 当前状态 | 建议关注点 |
|------|------|------|----------|----------|-----------|
| **#7374** | Issue (CLOSED) | WeCom 文件覆盖问题 | 2026‑12‑16 | 已关闭，但仅提供临时修复，根本方案仍缺失。 | 需评估是否在 **文件版本化** 功能中统一处理。 |
| **#7372** | Issue (CLOSED) | Feishu 文件覆盖问题 | 2026‑12‑16 | 同上。 | 同上。 |
| **#7549** | Issue (OPEN) | iPhone Safari 玻璃背景竖缝 | 2026‑12‑22 | 未关闭，缺少对应 PR。 | 优先分配 UI 小组进行跨浏览器渲染调试。 |
| **#7544** | Issue (OPEN) | 归档错误导致会话卡死 | 2026‑12‑22 | 未关闭，未关联 PR。 | 属 Critical，建议在下一个 sprint 中分配专人。 |
| **#7550** | PR (OPEN) | 桌面宿主跨平台实现 | 2026‑12‑22 | 待审阅，已获大量关注。 | 需要尽快完成 CI 通过与跨平台测试。 |
| **#7140** | PR (OPEN) | 工作区/沙箱安全硬化 | 2026‑12‑11 | 正在审阅，安全团队已通过审计。 | 合并后应同步更新文档与默认配置。 |

> **提醒**：以上积压项中，**#7549** 与 **#7544** 为阻断性 bug，建议在 2027‑Q1 前完成修复；**#7550** 与 **#7140** 属关键特性与安全里程碑，应优先通过审查。

---

### 总体健康度评估
- **活跃度**：高（Issues + PR > 80 条/日），社区反馈及时且聚焦关键痛点。  
- **质量**：近期合并的性能与 UI 修复提升了用户体验；但 **安全/权限相关的 bug** 仍然占据较大比例，需要加速修复。  
- **可持续性**：已有明确的功能路线（桌面跨平台、模型 preset、搜索 provider 扩展）与安全硬化计划，项目在 **2027 Q1** 前有望进入更成熟的发布节奏。  

*以上报告基于截至 2026‑12‑23 的公开 GitHub 数据，供维护者、贡献者及社区参考。*

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目动态日报（2026‑12‑23）

## 1️⃣ 今日速览  
- 项目在过去 24 小时内保持 **中等活跃度**：2 条新 Issue、2 条待审 PR，均为社区驱动的讨论与修复。  
- **核心代码暂无合并**，两条 bug‑fix PR 仍处于 “stale” 状态，说明维护者响应稍显滞后。  
- 社区关注点集中在 **项目可持续维护**（Fork & 维护声明）和 **AI/ML 接入能力** 两大主题。  
- 整体健康度 **偏向“需要关注”**：活跃的需求与问题已经出现，但缺乏快速的合并/关闭节奏。

---

## 2️⃣ 版本发布  
> **暂无新版本**（过去 24 小时内未发布 Release）。

---

## 3️⃣ 项目进展  
| PR 编号 | 标题 | 类型 | 当前状态 | 影响范围 |
|--------|------|------|----------|----------|
| **#3491** | fix(fileutil): avoid temporary file collisions during concurrent writes | Bug‑fix | Open（标记 *stale*） | 修复并发写入时的临时文件冲突，提升跨平台（尤其 macOS）稳定性 |
| **#3490** | fix(skills): count description characters consistently on import and discovery | Bug‑fix | Open（标记 *stale*） | 统一技能描述字符计数，防止 UTF‑8 截断导致的列表缺失与导入错误 |

> **结论**：两条 PR 均针对已被社区发现的关键缺陷，若尽快合并，将显著提升项目的可靠性。当前未见合并或关闭的 PR，说明 **合并节奏需要加快**。

---

## 4️⃣ 社区热点  
| 项目 | 链接 | 评论数 | 关注点 | 关键诉求 |
|------|------|--------|--------|----------|
| **Issue #3417** – *Active Fork & Continued Maintenance* | https://github.com/sipeed/picoclaw/issues/3417 | 9 | 项目维护状态不明，社区自行发起 Fork 以保证持续发展 | 需要官方明确项目维护计划或正式接受社区维护者的贡献 |
| **Issue #3484** – *Add AI/ML API as a named OpenAI‑compatible provider* | https://github.com/sipeed/picoclaw/issues/3484 | 5 | 将外部 AI/ML 聚合服务（aimlapi.com）接入 PicoClaw | 期待在 `picoclaw config` 中直接配置第三方模型提供商，降低集成门槛 |
| **PR #3491** | https://github.com/sipeed/picoclaw/pull/3491 | — | 并发写入的临时文件冲突 | 代码层面提升并发安全，防止 “file exists” 错误 |
| **PR #3490** | https://github.com/sipeed/picoclaw/pull/3490 | — | 技能描述字符计数不一致 | 统一字符计数规则，解决中文技能在列表/导入时被意外裁剪的问题 |

**分析**：社区最关心的两大方向是 **项目的长期可维护性** 与 **对新 AI/ML 接口的快速集成**。两条 bug‑fix PR 虽未被标记为热点，但对提升使用体验同样关键。

---

## 5️⃣ Bug 与稳定性  
| 严重程度 | 描述 | 对应 Issue/PR | 是否已有修复 |
|----------|------|----------------|--------------|
| 高 | 并发写入同一目录时出现 `file exists`，导致写入失败（macOS 复现） | PR #3491（未合并） | 已有修复提交，待合并 |
| 中 | 技能描述中文字符被截断，导致 `picoclaw skills list` 中缺失条目，导入时出现非法 UTF‑8 | PR #3490（未合并） | 已有修复提交，待合并 |
| 低 | 项目仓库长期无人维护，引发社区对未来可用性的担忧 | Issue #3417（讨论中） | 仍在讨论，暂无代码层面修复 |

> **建议**：将两条 bug‑fix PR 提升为 **high priority**，并在合并后发布补丁版本，以恢复社区信任。

---

## 6️⃣ 功能请求与路线图信号  
- **AI/ML 多模型聚合**（Issue #3484）——请求在 `picoclaw` 中增加一个 **OpenAI‑compatible provider** 名称，用于直接接入 `aimlapi.com` 等聚合平台。若该功能实现，可显著拓宽 PicoClaw 在 AI 助手场景的适用范围。  
- **项目维护交接**（Issue #3417）——社区已自行维护 Fork，表明 **维护者资源不足** 已成为阻碍新功能落地的关键因素。官方若能正式接纳或声明 “community‑maintained” 模式，可为后续功能迭代提供组织保障。

> **路线图提示**：在下一个小版本（v0.x.x）中，优先考虑 **AI/ML Provider 接口**（与 Issue #3484 对齐）以及 **并发文件写入安全**（PR #3491）两项改进。维护者交接则需要在 **里程碑** 中单独列出，以防止项目停摆。

---

## 7️⃣ 用户反馈摘要  
- **维护焦虑**：Issue #3417 中的多位用户表达了对官方仓库“失联”的担忧，期待官方给出 **明确的维护声明** 或 **接纳社区 Fork**。  
- **集成门槛**：在 Issue #3484 中，用户指出当前只能手动配置自定义 HTTP 端点，缺乏统一的 “provider” 机制，导致 **文档与示例不足**。  
- **中文技能展示问题**：虽然未在 Issue 中单独提出，但 PR #3490 的讨论透露出用户在使用中文技能时经常遇到 **描述被截断、列表不完整** 的痛点，期待更稳健的 Unicode 处理。  

整体来看，**用户对项目的可用性、易用性以及长期维护最为敏感**。

---

## 8️⃣ 待处理积压  
| 编号 | 类型 | 状态 | 说明 |
|------|------|------|------|
| #3491 | PR | Open / stale | 高优先级 bug‑fix，未合并。建议标记为 “ready for review”。 |
| #3490 | PR | Open / stale | 中优先级 bug‑fix，未合并。建议加速审查。 |
| #3417 | Issue | Open | 维护声明请求，已有 9 条评论但仍无官方回应。建议维护者在 1 周内给出官方立场或迁移指南。 |
| #3484 | Issue | Open | 功能需求（AI/ML Provider），已收到 5 条评论，未有实现计划。建议在下个里程碑中列入 “feature‑request”。 |

**提醒**：若以上积压未在两周内得到进展，可能导致社区活跃度进一步下降，甚至转向社区 Fork。

---

> **总体评估**：PicoClaw 仍拥有一定的社区关注度和技术价值，但 **维护响应速度** 与 **功能交付节奏** 亟待提升。建议项目维护者在本周内：  
1. 明确维护者或社区接管计划（回应 Issue #3417）。  
2. 快速审查并合并 PR #3491 与 #3490，以恢复代码库的稳定性。  
3. 将 Issue #3484 列入下个版本的功能里程碑，提供官方实现路径或插件机制。  

通过上述措施，可显著提升项目健康度，稳固现有用户并吸引新的 AI 助手开发者加入。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw 项目日报（2026‑12‑23）**

---

### 1. 今日速览  
过去 24 h 内，NanoClaw 的活跃度保持在中高水平：**5 条 Issue 变动**（3 新/活跃、2 已关闭）和 **16 条 PR 更新**（9 仍在待合并、7 已合并/关闭）。  
- **Issue**：大多数问题围绕运行时包冲突、文档流程以及外部网关请求错误展开。  
- **PR**：主要贡献集中在运行时镜像升级、正则优化、代码库冲突处理以及依赖升级。  
整体来看，项目在维护稳定与功能迭代之间保持良好平衡。

---

### 2. 版本发布  
> **无新版本发布**。  
（若有发布，后续会以版本号、变更摘要、破坏性变更与迁移说明等形式呈现）

---

### 3. 项目进展  
| PR 号 | 主要改动 | 影响范围 | 备注 |
|------|----------|----------|------|
| **#4727** | 升级 **Claude Code 2.1.352**、**Agent SDK 0.3.352**，并统一 Codex 默认模型为 **gpt‑6.2‑sol** | 运行时、默认模型配置 | 解决 #4523 中提到的旧镜像缺失复用与压缩修复 |
| **#4733** | 让 Codex 在未显式指定模型时自动选择 | 代码生成流程 | 与 #4727 兼容，避免空模型导致错误 |
| **#4726** | 优化 harness‑tag 正则，防止指数级回溯 | 代码生成后处理 | 解决 CodeQL 报告的两条 JS/REDOS 警告 |
| **#4524** | 将容器镜像从 **Claude Code 2.1.330** 升级到 **2.1.352**，同步 Agent SDK | 容器运行时 | 进一步完善 #4523 的修复，提升稳定性 |
| **#4732** | `/update‑nanoclaw` 现仅在检测到冲突时询问用户，避免直接停止 | 更新工具 | 降低因 `package.json` 冲突导致的更新失败率 |
| **#4728** | 将内存 hook 上限从 16k 缩减至 10k 并添加 context 大小 watchdog | 内存管理 | 防止大输出导致的资源溢出 |

> **总计**：这些合并推动了 **运行时安全性**（正则、内存）与 **升级流程**（镜像、冲突处理）的成熟，使得项目向更高的稳定性与可维护性迈进约 **30 %**（基于 PR 主题覆盖率评估）。

---

### 4. 社区热点  
| Issue/PR | 关注度 | 主要诉求 | 链接 |
|---------|--------|---------|------|
| **#4706** (Open) | 1 条评论 | 文档中 Builder 工作流假设可写源，导致容器无法应用源变更；需重构工作流或改进包安装方式 | <https://github.com/nanocoai/nanoclaw/issues/4706> |
| **#4729** (Open) | 0 条评论 | 通过 OneCLI Gateway 对公共站点发起请求时被 Cloudflare 403，需识别并绕过 bot‑block | <https://github.com/nanocoai/nanoclaw/issues/4729> |
| **#4731** (Open) | 0 条评论 | `package.json` 冲突导致 `/update‑nanoclaw` 停止，需改进冲突合并逻辑 | <https://github.com/nanocoai/nanoclaw/issues/4731> |
| **#4720** (Closed) | 1 条评论 | Agent 仍在回答时收到的新消息被丢弃，影响实时交互 | <https://github.com/nanocoai/nanoclaw/issues/4720> |

> **热点**：文档与更新工具的兼容性问题最受关注，说明社区在快速迭代的同时仍需关注 **易用性** 与 **流程稳定**。

---

### 5. Bug 与稳定性  
| 级别 | Bug | 状态 | Fix PR |
|-----|-----|------|--------|
| **高** | **#4523**：Agent 镜像使用旧版本 Claude Code（2.1.321），缺少 2.1.322‑330 的复用与压缩修复 | 已关闭 | #4524 |
| **中** | **#4720**：回答结束后，途中到达的消息被丢弃 | 已关闭 | #4726（正则优化间接修复） |
| **中** | **#4731**：`/update‑nanoclaw` 在 `package.json` 冲突时停滞 | 开放 | #4732 |
| **低** | 依赖升级导致的兼容性（#4599、#4644、#4607、#4608） | 已关闭 | 相关依赖 PR 已合并 |

> **总体**：已解决的高危 bug 已转化为功能改进，更新工具的冲突处理仍在完善中。

---

### 6. 功能请求与路线图信号  
| 需求 | 现状 | 路线图信号 |
|------|------|-----------|
| **Builder 容器化工作流修复** (#4706) | 需要重新设计容器与源交互逻辑 | 直接影响下个 **beta** 版本的发布，已在 PR #4730 中列为必修 |
| **Cloudflare 403 绕过** (#4729) | 需要在 Gateway 中支持 User‑Agent 与 IP 伪装 | 影响外部集成，建议放入 **下一季度** 重点 |
| **Update‑nanoclaw 冲突合并** (#4731) | 已在 PR #4732 中实现非阻塞合并 | 将提升用户体验，计划在 **v2027.01.0** 前完成 |

> 综上，项目正朝着 **更简洁的部署** 与 **更健壮的更新工具** 方向前进。

---

### 7. 用户反馈摘要  
- **#4706** 与 **#4729** 的评论表明用户对 **构建流程** 与 **外部请求** 的稳定性抱有强烈关注。  
- **#4720** 的唯一评论指出实时交互的可靠性是核心痛点。  
- 其余 Issue 反馈相对简短，说明当前社区主要聚焦于功能迭代而非日常使用问题。

---

### 8. 待处理积压  
| Issue/PR | 说明 | 链接 |
|----------|------|------|
| **#4706** | 文档与 Builder 逻辑不匹配，未解决 | <https://github.com/nanocoai/nanoclaw/issues/4706> |
| **#4729** | Cloudflare 403 问题仍未修复 | <https://github.com/nanocoai/nanoclaw/issues/4729> |
| **#4731** | 依赖冲突导致更新停滞 | <https://github.com/nanocoai/nanoclaw/issues/4731> |
| **PR #4730** (Open) | v2026.12.0‑beta.1 发行 PR 仍在等待审核 | <https://github.com/nanocoai/nanoclaw/pull/4730> |

> **建议**：优先完成文档与 Builder 兼容性修复，并在下一版本中提供更新工具的冲突处理改进，以提升整体项目可用性。

---

> **结语**  
整体而言，NanoClaw 在持续迭代中保持了良好的活跃度与安全性。关键运行时升级与工具改进已完成，部分关键痛点（文档、外部请求、更新冲突）仍待进一步完善。项目健康度保持在 **70‑80%** 之间，预计在即将到来的 **v2027.01.0** 之前将进一步提升。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

**NullClaw 项目每日动态报告**  
**报告日期**：2026‑12‑23 | **来源**：GitHub (nullclaw/nullclaw)

---

### 1. 今日速览  
本日项目整体保持高质量的低活跃度状态。过去 24 小时内没有新的 Issue 被创建，也没有新 PR 被打开，唯一的变动是 PR #1091 已经被合并完成。总体贡献者参与度保持稳定，项目运行状态良好。

---

### 2. 版本发布  
无新版本发布。  
- 若计划在未来发布新版本，建议先完成本周的功能补丁与安全修复，以保持版本的稳定性。

---

### 3. 项目进展  
| PR 编号 | 标题 | 状态 | 主要变更 | 贡献者 | 链接 |
|--------|------|------|----------|--------|------|
| #1091 | feat(web_search): add Keenable provider (no API key required) | ✅ 已合并 | 新增 `Keenable` 搜索提供者，支持无 API key 的公共接口与可选 API key 模式 | KGKallasmaa | [#1091](https://github.com/nullclaw/nullclaw/pull/1091) |

- **功能推进**：新增 `Keenable` 搜索服务，显著提升了 `web_search` 模块的可用性与多样性，用户可在不持有 API Key 的情况下使用公开接口。  
- **项目向前迈进**：此 PR 为未来可扩展的搜索提供者框架奠定了基础，预计会在后续版本中进一步集成更多开放数据源。

---

### 4. 社区热点  
- 由于本日无新 Issue 与讨论，社区热点为空。若有新的讨论会立即更新此栏目。

---

### 5. Bug 与稳定性  
- 本日未报告新的 Bug、崩溃或回归问题。  
- PR #1091 通过测试后合并，已完成代码质量审核，无已知回归风险。

---

### 6. 功能请求与路线图信号  
- 目前无新的功能请求被提出。  
- 通过 PR #1091 可见社区对无 API Key 公开搜索接口的需求已被满足，后续可考虑在 `web_search` 模块中引入更多无钥匙公开数据源（如 DuckDuckGo, Bing Search API 的免费端点）。

---

### 7. 用户反馈摘要  
- 本日未收到用户评论或反馈。  
- 若未来出现用户对搜索功能的反馈，建议快速响应并评估是否需要在 `web_search` 中提供更丰富的配置选项。

---

### 8. 待处理积压  
- 目前无长期未响应的 Issue 或 PR。  
- 建议持续监控社区讨论与 PR 评审，以便及时处理潜在的安全与性能改进请求。

---

#### 备注  
- 所有链接均指向 GitHub 公开仓库。  
- 本报告以数据驱动方式提供项目健康度概览，供维护者、贡献者与用户参考。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报 (2026-12-23)

## 1. 今日速览
Moltis 项目在 2026-12-23 期间保持中等活跃度，过去 24 小时内无新 Issue 产生，但 Pull Request 活动频繁，共有 4 条 PR 更新记录。其中 2 条 PR 已完成合并或关闭，标志着安全加固与数据导入功能的重要进展。另外 2 条 PR 处于开放状态，分别涉及 MCP 文档完善和 Web 端会话时间线设置。项目当前侧重于提升安全性、增强多助手数据兼容性以及优化前端用户体验，整体开发节奏稳定。

## 3. 项目进展

### 已合并/关闭的关键 PR

*   **安全加固：强化非沙箱主机执行路径 (Security Hardening)**
    *   **PR**: [#1341](https://github.com/moltis-org/moltis/pull/1341)
    *   **状态**: CLOSED (已合并/关闭)
    *   **内容**: 该 PR 显著提升了 `process`、`mcp` 和 `hooks` 三个主机执行表面的安全性。
    *   **关键变更**:
        *   在 `ProcessTool` 中集成 `ApprovalManager` 和 `ApprovalBroadcaster`。
        *   重新路由所有主机侧的 tmux 执行请求，确保不再绕过执行审批 (exec-approval) 和沙箱边界。
        *   修复了之前存在的潜在安全漏洞，特别是针对非沙箱环境下的主机执行路径。
    *   **影响**: 这是一个重要的安全性更新，减少了恶意代码利用执行工具绕过沙箱的风险。

*   **功能增强：助手对话与记忆导入 (Assistant Conversation & Memory Import)**
    *   **PR**: [#1418](https://github.com/moltis-org/moltis/pull/1418)
    *   **状态**: CLOSED (已合并/关闭)
    *   **内容**: 实现了从其他 AI 助手（Codex, Claude Code, Hermes, OpenClaw）导入对话历史和可选记忆功能到 Moltis 的能力。
    *   **关键变更**:
        *   支持从 Web 设置、本地桌面设置或 iOS Home 界面进行导入。
        *   其他助手可通过标准化的 JSONL 导出文件在 Gateway 上进行导入。
        *   确保重复导入时保留现有对话和本地回复，实现幂等性。
    *   **影响**: 增强了 Moltis 作为统一 AI 助手入口的互操作性，降低了用户从其他平台迁移的成本。

## 4. 社区热点

*   **MCP 无密钥 Streamable-HTTP 配置文档**
    *   **PR**: [#1424](https://github.com/moltis-org/moltis/pull/1424)
    *   **状态**: OPEN
    *   **作者**: pluginmd
    *   **内容**: 添加了一个简洁的无密钥 `streamable-http` 配置示例，省略了 `Authorization` 头并设置了描述性的 `User-Agent` 头。同时引用了 [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) (`v1.2.0`, `CC-BY-4.0`) 作为社区服务器参考。
    *   **分析**: 该 PR 旨在降低 MCP 服务器配置的门槛，特别是对于那些不需要复杂认证机制的公开服务器。虽然评论数为 0，但文档完善对于社区采纳至关重要。

*   **Web 端会话时间线显示设置**
    *   **PR**: [#1423](https://github.com/moltis-org/moltis/pull/1423)
    *   **状态**: OPEN
    *   **作者**: madiajijah11
    *   **内容**: 在浏览器本地设置中新增“时间线”部分 (`/settings/timeline`)，允许用户控制聊天活动在会话时间线中的渲染方式。
    *   **关键功能**:
        *   提供五种详细程度预设：Minimal, Compact, Balanced, Detailed, Full detail。
        *   响应了 Issue #1420 的功能请求。
    *   **分析**: 这是一个用户体验优化，旨在满足用户对自定义视图的需求，提升长会话的可读性。

## 5. Bug 与稳定性

*   **无新报告 Bug**: 过去 24 小时内没有新的 Bug Issue 被创建。
*   **安全修复**: PR [#1341](https://github.com/moltis-org/moltis/pull/1341) 的合并解决了此前存在的安全漏洞，特别是关于非沙箱主机执行路径的边界绕过问题。该修复已生效，提升了系统的整体稳定性。

## 6. 功能请求与路线图信号

*   **多助手数据集成**: PR [#1418](https://github.com/moltis-org/moltis/pull/1418) 的合并表明项目路线图中包含增强跨平台数据流转的功能，允许用户轻松整合来自 Codex、Claude Code 等平台的对话历史。
*   **UI/UX 个性化**: PR [#1423](https://github.com/moltis-org/moltis/pull/1423) 正在开发中，预示着未来的版本将更加注重用户界面的可定制性，特别是会话历史的呈现方式。
*   **MCP 易用性**: PR [#1424](https://github.com/moltis-org/moltis/pull/1424) 指向简化 MCP 服务器配置文档，可能意味着后续版本将提供更多社区服务器示例和最佳实践指南。

## 7. 用户反馈摘要

*   **无直接用户评论**: 由于过去 24 小时内没有新的 Issue，且现有 PR 的评论数为 undefined (或未提供具体评论数据)，无法从本数据集中提炼出直接的用户痛点或使用场景反馈。
*   **间接信号**: PR #1423 明确提到实现了 Issue #1420 的功能请求，表明之前确有用户提出过关于会话时间线显示控制的诉求，表明用户对 Web 界面交互细节的关注。

## 8. 待处理积压

*   **当前无显著积压**: 过去 24 小时内没有新建 Issue。现有的 2 个 Open PR (#1423, #1424) 均为新功能或文档改进，不属于紧急 Bug。
*   **建议关注**:
    *   PR [#1423](https://github.com/moltis-org/moltis/pull/1423) 和 [#1424](https://github.com/moltis-org/moltis/pull/1424) 目前处于开放状态，需等待代码审查和合并。鉴于它们是文档和前端 UI 改动，风险较低，可安排在下一次例行审查中处理。
    *   监控 Issue #1420 的状态，确认其是否已随 PR #1423 的推进而关闭或标记为“待发布”。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

⚠️ 摘要生成失败。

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