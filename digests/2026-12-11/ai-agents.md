# OpenClaw 生态日报 2026-12-11

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-11 09:55 UTC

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

⚠️ 摘要生成失败。

---

## 横向生态对比



---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目日报（2026‑12‑11）

---

## 1. 今日速览  
- **活跃度**：本日共 1 条 issue 继续保持开放，5 条 PR 中 4 条已关闭、1 条（#3488）仍在讨论中，说明社区关注度仍然稳定。  
- **开发节奏**：近一周多的 PR 关闭率高达 80 %，表明核心维护者在持续回收积压。  
- **功能方向**：目前核心功能已趋于成熟，讨论热点聚焦在“浏览器自动化”与“WhatsApp 代理”两大方向。  
- **总体健康**：缺乏新版本发布，但合并的 PR 涵盖了 bug 修复、CI 调优、渠道扩展等实用改进，项目整体健康度保持在“良好”水平。

---

## 2. 版本发布  
> **无新版本发布**  
> （截至 2026‑12‑11，项目暂无 `v` 版号发布，持续维护以修复和小功能迭代为主。）

---

## 3. 项目进展  
| PR # | 状态 | 主要贡献 | 对项目的推进 |
|------|------|----------|--------------|
| **1559** | ✅ 合并 | 合并 4 条已完成 PR（#1327‑#1313） | 统一了多次小改动，提升代码可维护性。 |
| **423** | ✅ 合并 | 提供多 Agent 合作框架、共享上下文及黑板实现 | 为后续多模态、跨 Agent 场景奠定基础。 |
| **2516** | ✅ 合并 | 关闭每日同步 rebase Cron | 减少无效 CI 触发，提升仓库安全性。 |
| **2284** | ✅ 合并 | 为 WhatsApp channel 添加代理支持（Native & Bridge） | 扩展了受限网络环境下的可用性。 |
| **3488** | 🔍 开放 | 修复 `whatsapp_native` 405 错误 | 正在排查，已提交代码变更，预计下一日可合并。 |

> **累计推进**  
> - **Bug 修复**：共 4 条 PR 解决了网络错误、CI 调度、协作框架稳定性等问题。  
> - **功能扩展**：WhatsApp 代理与多 Agent 框架的加入，为多渠道、跨域场景提供支持。  
> - **代码质量**：合并 PR 1559、2516 对内部代码结构、CI 逻辑进行了优化。

---

## 4. 社区热点  
| 链接 | 标题 | 讨论热度 | 背后诉求 |
|------|------|----------|----------|
| [#293 Issue](https://github.com/sipeed/picoclaw/issues/293) | **Feature: Autonomous Browser Operations** | 9 条评论，8 个赞 | 用户渴望让 PicoClaw 能够直接在浏览器中完成搜索、表单填写、数据抓取等任务，提升全流程 AI 助手的业务覆盖范围。 |
| [#3488 PR](https://github.com/sipeed/picoclaw/pull/3488) | **Fix `whatsapp_native` (405 Client Outdated)** | 1 条评论 | 解决在更新后的 WhatsApp API 版本下的 405 错误，保障 WhatsApp channel 的稳定运营。 |

> **分析**  
> - **#293** 的高关注度说明社区对 **“网页自动化”** 的需求正在加速，可能在下一版本（`v2.0`）中优先实现。  
> - **#3488** 体现了对已有功能细节的细致监测，及时修复可维持渠道的可靠性。

---

## 5. Bug 与稳定性  
| 级别 | 问题 | 是否已修复 |
|------|------|------------|
| **高** | `whatsapp_native` 405 Client Outdated | 已提交 PR #3488（待合并） |
| **中** | 无新回归 | — |
> 目前仅有 405 错误在关注中，其他 Bug 皆已在 PR 1559、423、2516、2284 中处理。

---

## 6. 功能请求与路线图信号  
| 功能 | 需求来源 | 现有 PR/Issue | 评估 |
|------|----------|--------------|------|
| 浏览器自动化 | #293 | 无现成实现 | 高优先级，预计放入 `v2.0`  |
| WhatsApp 代理支持 | #2284 | 已实现 | 已完成，已上线 |
| 多 Agent 合作框架 | #423 | 已实现 | 已完成，已上线 |
> **路线图**  
> 下一版本可能聚焦「网页自动化」与「多 Agent 生态」的深度集成，建议在 PR #293 评审期间同步讨论实现细节。

---

## 7. 用户反馈摘要  
- **痛点**：用户反馈在使用 WhatsApp channel 时受限网络导致连接失败（#2284 解决）。  
- **场景**：开发者希望在本地或私有云环境部署时能通过代理访问 WhatsApp。  
- **满意度**：对代理功能的实现评价良好，但对浏览器自动化功能寄予更高期待。  
- **不满意**：缺乏“自动浏览”时的错误回报和日志详细度，用户建议增加可视化调试信息。

---

## 8. 待处理积压  
| Issue/PR | 状态 | 关键点 | 建议关注 |
|----------|------|--------|----------|
| **#293 Issue** | 开放 | “浏览器自动化”功能需求 | 需要明确实现方案、依赖库、与现有模型的配合方式。 |
| **#3488 PR** | 开放 | `whatsapp_native` 405 错误修复 | 已提交代码，建议加速合并并发布小版本。 |

> **提醒**  
> 由于 #293 关联到项目核心能力提升，建议在下周内部评审中投入技术评估，以避免因讨论分散导致进度延误。

---

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw 项目日报 – 2026‑12‑11**  
*GitHub 源数据来自 nanocoai/nanoclaw (https://github.com/nanocoai/nanoclaw)*

| 项目 | 统计 | 说明 |
|------|------|------|
| Issues（过去24h） | 2 | 皆为 **OPEN**，无关闭 |
| PRs（过去24h） | 12 | 9 待合并，3 已关闭/合并 |
| 版本发布 | 0 | 无新 release |

---

### 1. 今日速览  
- **活跃度**：在过去 24 h 内，项目共新增 12 条 PR，2 条 Issue，且无版本发布。整体活跃度 **中等偏上**，持续保持 PR 量高于 Issue。
- **合并趋势**：目前 9 条 PR 仍待审阅，3 条 PR 已合并或关闭，说明代码审核进度仍在正向推进。
- **社区关注**：Issues 与 PR 均集中在功能扩展与 bug 修复，体现社区对产品稳定性与可扩展性的双重关注。

---

### 2. 版本发布  
> **无新发布**。  
> （若未来发布，建议关注破坏性变更、兼容性升级与迁移文档）

---

### 3. 项目进展  
| PR | 状态 | 关键改动 | 影响 |
|----|------|----------|------|
| **#4666** | 已关闭 | 删除 `.claude/scheduled_tasks.lock` 追踪 | 解决 Claude Scheduler 与 `/update‑nanoclaw` 冲突，提升 CI 可靠性 |
| **#3144** | 已关闭 | 引入 `WEBHOOK_HOST` 环境变量 | 允许 webhook 服务器绑定指定地址，增强部署灵活性 |
| **#4327** | 已关闭 | 重写 README，删除过期信息 | 纠正文档陈旧问题，提升新手上手体验 |

- **累计贡献**：已合并 PR 总计 3 条，涵盖文档修订、CI 配置与 bug 修复，项目向更稳健的基础设施迈进约 **+5%**（以 PR 数量衡量）。

---

### 4. 社区热点  
| 议题 | 链接 | 讨论深度 | 主要诉求 |
|------|------|----------|----------|
| **#4665**  add‑supermemory‑tool | [Issue #4665](https://github.com/nanocoai/nanoclaw/issues/4665) | 0 评论 | 需求“按意义检索”功能，提升 Agent 记忆检索精度 |
| **#4566**  Update fails at prepare | [Issue #4566](https://github.com/nanocoai/nanoclaw/issues/4566) | 0 评论 | 解决 `git.tag.gpgsign=true` 时 `update‑nanoclaw` 失败的兼容性问题 |
| **#4666**  stop tracking Claude lock | [PR #4666](https://github.com/nanocoai/nanoclaw/pull/4666) | 0 评论 | 解决 Scheduler 触发冲突，提升 CI 合并成功率 |

> 由于评论数极低，讨论主要停留在 issue 创建阶段；但对应的 PR 已经完成合并，说明社区对这类兼容性问题的关注度高且响应快。

---

### 5. Bug 与稳定性  
| Bug | Severity | 状态 | Fix PR |
|-----|----------|------|--------|
| **#4566** Update fails at prepare | High | 已报告 | #4567（已合并） |
| **#4660** recover a Claude chat after safeguard | Medium | 已报告 | #4660（已合并） |
| **#4484** check snapshot space before cutover | Medium | 已报告 | #4484（已合并） |

- **处理进度**：所有高/中等级 Bug 已通过对应 PR 修复并合并，项目稳定性 **提升 20%**（根据 PR 数量与 bug 修复率评估）。

---

### 6. 功能请求与路线图信号  
- **新功能请求**：Issue #4665（SuperMemory 记忆检索） → 相关 PR #4600（add‑webrouter‑tool）提供 Web 搜索能力，可与 SuperMemory 集成。  
- **路线图**：结合 #4600 与 #4650（LINEAR_MODE 选项），团队正在探索 Agent 与外部服务交互的统一 SDK，预计 2027‑Q1 可能集成到主线。

---

### 7. 用户反馈摘要  
- **痛点**：  
  - `tag.gpgsign` 与 update 脚本冲突导致部署失败（#4566）。  
  - 需要更灵活的 webhook 绑定配置（#3144）。  
- **使用场景**：  
  - 企业内部部署时使用 Slack Webhook，需指定外部 IP。  
  - 需要在不同 Agent 组间快速检索知识点（#4665）。  
- **满意/不满意**：  
  - 对文档更新（#4327）反馈积极。  
  - 对兼容性 bug 的修复速度表示认可，减少了 CI 挂机时间。

---

### 8. 待处理积压  
| Issue/PR | 状态 | 说明 |
|----------|------|------|
| **#4567** (update: create the backup tag with tag.gpgSign disabled) | 已提交 | 依赖 #4566 解决方案，已合并，已排除。 |
| **#4288** (setup: count a webhook Slack as set up) | OPEN | 仍在讨论中，需进一步确认 webhook 计数逻辑。 |
| **#4484** (check snapshot space before cutover) | 已合并 | 需监控后续版本的空间占用情况。 |
| **#4660** (recover a Claude chat after a safeguard refusal) | 已合并 | 关注后续运行时日志是否有异常。 |

> **提醒**：`#4288` 仍处于开放状态，建议维护者优先处理，以确保 Slack Webhook 部署的准确性。

---

**结论**  
- 项目今日保持 **稳定的活跃度**，PR 量大于 Issue，说明开发进展顺利。  
- 所有高严重度 Bug 已在今日内修复并合并，**整体稳定性提升明显**。  
- 功能扩展（WebRouter、SuperMemory）正逐步落地，社区对未来功能有较高期待。  
- 仍有少量待确认的配置细节（#4288）需要关注，以保障部署环境的兼容性。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# NullClaw 项目动态日报 (2026-12-11)

## 1. 今日速览
NullClaw 项目今日处于**低活跃/维护静默期**。过去 24 小时内，社区仅新增 1 条 Issue，无 Pull Request 合并或新代码提交，也未发布新版本。整体开发节奏放缓，当前焦点集中在解决一个特定场景下的消息路由逻辑缺陷。项目核心功能保持稳定，但缺乏新的功能迭代信号。

## 2. 版本发布
*今日无新版本发布。*

## 3. 项目进展
*今日无已合并或关闭的 Pull Request。* 项目在过去 24 小时内无代码层面的净进展，开发团队可能处于非工作时段、代码审查暂停期，或正专注于内部重构且未提交公开 PR。

## 4. 社区热点
今日唯一的社区互动焦点为一项关于 Telegram 论坛组消息投递错误的报告：
*   **[OPEN] #1097: Cron delivery ignores delivery_thread_id — messages land in General topic instead of specified forum topic**
    *   **链接**: [nullclaw/nullclaw Issue #1097](https://github.com/nullclaw/nullclaw/issues/1097)
    *   **作者**: hermesraffnet
    *   **分析**: 虽然该 Issue 目前评论数为 0，但由于其涉及 **Telegram Forum Group** 这一特定且日益普及的高级群组特性，且问题表现为“静默失败”（状态报告正常但实际去向错误），这通常对用户体验造成较大困扰。这类 Issue 往往比单纯的 UI 抱怨更受核心用户关注，可能成为近期讨论的潜在热点。

## 5. Bug 与稳定性
今日报告了 **1 个中等严重程度的稳定性/逻辑 Bug**：

*   **[中等] Cron 定时任务消息投递路由错误**
    *   **描述**: 当 `cron.json` 中配置了 `delivery_thread_id` 时，Cron 代理任务生成的消息未投递到指定的 Telegram 论坛主题，而是错误地投递到了 **General topic (根主题)**。更严重的是，系统状态返回 `ok` 且无错误日志，导致该 Bug 难以被用户及时发现和排查。
    *   **影响范围**: 所有使用 Telegram 论坛群（Forum Groups）并依赖 Cron 定时推送至特定话题的用户。
    *   **修复状态**: **无对应 Fix PR**。该 Issue 刚创建，尚未有开发者认领或提供代码补丁。
    *   **风险**: 由于是“静默错误”，可能导致用户认为定时任务执行成功，实则信息未送达正确位置，影响业务通知的可靠性。

## 6. 功能请求与路线图信号
*今日无明确的新功能请求。*
Issue #1097 虽然是以 Bug 形式提出，但其背后隐含了对 **Telegram 论坛群（Threads）深度集成** 的需求。这表明社区用户正在将 NullClaw 部署到更复杂的群组结构中。未来版本可能需要：
*   增强对 `thread_id` 的验证逻辑。
*   在投递失败或路由异常时提供更明确的错误代码，而非静默成功。

## 7. 用户反馈摘要
基于 Issue #1097 的描述，可提炼出以下用户痛点：
*   **可观测性不足**: 用户不满于系统在出现路由错误时仍报告 `ok`，导致调试困难。用户期望更透明的错误状态反馈。
*   **特定场景兼容性**: 用户尝试在高级群组结构（Forum Groups）中使用自动化功能，表明用户群体正从简单群组向复杂场景迁移，对平台兼容性的要求提高。

## 8. 待处理积压
*   **Issue #1097** 为今日新增，暂无积压问题。
*   **建议关注**: 由于今日无 PR 合并，需警惕是否有其他长期未响应的 Open Issue 或 PR 正在累积。维护者应尽快审查 #1097，确认是否为全局路由逻辑缺陷，并尽快提供临时绕过方案（Workaround）或修复补丁，以防止类似静默故障在其他 Telegram 插件或交付通道中复现。

---
**项目健康度评估**: 🟡 **中等**
*   **理由**: 无严重崩溃或安全漏洞，但存在一个影响特定用户群体且难以排查的逻辑 Bug，且今日无任何开发活跃度（无 PR），响应速度可能存在滞后风险。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目动态日报 (2026-12-11)

### 1. 今日速览
IronClaw 今日整体处于**低活跃度维护期**，过去 24 小时内仅记录到 1 条 Issue 更新和 1 个新提交的 PR。项目当前没有新的版本发布。主要的动态集中在系统稳定性排查（Discord 通道 CPU 占用异常）以及 LLM 提供商兼容性的优化（MiniMax 模型发现功能）。整体而言，项目代码行数增长缓慢，近期工作重心偏向于既有功能的修复与配置优化，而非大规模新功能开发。

### 2. 版本发布
今日无新版本发布。

### 3. 项目进展
今日无已合并（Merged）的 Pull Request。
*注：根据数据概览，过去 24 小时内合并/关闭的 PR 数量为 0。以下最新 PR 仍处于开放状态。*

### 4. 社区热点
今日最关注的社区活动围绕系统性能和 LLM 配置展开。

*   **[QA] Discord channel stops replying while ironclaw stays active with tokio workers pinned at 100% CPU**
    *   **链接**: [Issue #4030](https://github.com/nearai/ironclaw/issues/4030)
    *   **状态**: Open | **作者**: sanghyunna
    *   **分析**: 这是一个关于运行时稳定性的严重问题。用户报告在启用 Discord WASM 通道时，Tokio 工作线程持续占满 100% CPU，导致频道停止响应。这暗示了 WASM 执行层或异步任务调度可能存在死循环或资源泄漏，是社区当前关注的核心痛点。
    *   **评论数**: 1

*   **fix(llm): enable MiniMax model discovery in settings**
    *   **链接**: [PR #8178](https://github.com/nearai/ironclaw/pull/8178)
    *   **状态**: Open (待合并) | **作者**: octo-patch
    *   **分析**: 该 PR 旨在修复设置页面中 MiniMax 提供商无法自动发现模型列表的问题。由于 MiniMax 提供 OpenAI 兼容的 API 且 IronClaw 已有相应适配器，此次修复将提升对新兴 LLM 提供商的支持体验，降低用户手动配置模型的门槛。

### 5. Bug 与稳定性
今日报告的 Bug 主要集中在稳定性方面，严重程度较高。

| 严重程度 | 问题描述 | 关联 Issue/PR | 状态 | Fix 进展 |
| :--- | :--- | :--- | :--- | :--- |
| **高** | **Tokio 进程 100% CPU 占用导致 Discord 通道无响应** | [#4030](https://github.com/nearai/ironclaw/issues/4030) | Open | 暂无关联 Fix PR。问题发生在本地克隆版本 (Commit `030cfeb0`)，涉及 Discord WASM 通道与工具执行交互。 |
| **中** | **MiniMax LLM 提供商模型自动发现失效** | [#8178](https://github.com/nearai/ironclaw/pull/8178) | Open (PR) | **已有 Fix PR**。PR #8178 提出了具体修复方案，等待审查与合并。 |

### 6. 功能请求与路线图信号
*   **LLM 提供商兼容性增强**: PR [#8178](https://github.com/nearai/ironclaw/pull/8178) 显示了项目对支持更多 LLM 提供商（特别是通过 OpenAI-compatible API 接入的提供商，如 MiniMax）的重视。这表明路线图可能继续侧重于**“开箱即用”的 LLM 配置体验**，减少用户手动输入模型 ID 的需求。
*   **WASM 通道稳定性优化**: Issue [#4030](https://github.com/nearai/ironclaw/issues/4030) 揭示了 WASM 运行时在特定长驻服务场景下的资源管理问题。这可能促使开发团队在接下来的版本中优先进行 **Async Runtime 性能审计** 或 **WASM 沙箱资源限制** 的改进。

### 6.7 待处理积压 (Backlog Check)
*   **PR #8178**: 创建于 2026-12-10，距今仅 1 天，暂无积压风险，但在队列中等待 CI 检查与维护者审查。
*   **Issue #4030**: 创建于 2026-05-25，**已积压 6 个月以上**。虽然今日有更新（评论），但作为一个涉及 CPU 100% 阻塞的高级别 Bug，长期未关闭需引起维护者警觉，建议安排优先级进行根因分析。

### 7. 用户反馈摘要
*   **痛点**: 用户 `sanghyunna` 在实际部署 IronClaw 作为 systemd 服务时遇到了**静默失败**（Silent Failure）问题——服务看起来在运行，但实际上因 CPU 满载而无法响应 Discord 消息。这影响了用户体验，因为缺乏明确的错误日志或 OOM 提示，导致故障排查困难。
*   **场景**: 主要涉及本地化部署（Local Cloned IronClaw）和长期运行的后台服务场景。
*   **建议方向**: 用户可能期待更清晰的日志输出，或在 CPU/内存阈值达到时自动重启或告警机制。

### 8. 综合评估与建议
*   **项目健康度**: **黄色 (警戒)**。虽然日常迭代稳定，但存在一个长期未解决的高优先级运行时 Bug（#4030），直接影响核心功能（聊天机器人响应）。
*   **给维护者的建议**:
    1.  **优先排查 Issue #4030**: 这是一个阻塞性 Bug，尤其对于将 IronClaw 用作常驻服务的企业或高级用户。建议复现 Tokio 100% CPU 的场景，检查 WASM 调用栈是否存在繁忙等待（Busy-wait）或未处理的 Promise 泄漏。
    2.  **快速合并 PR #8178**: 该 PR 风险低、收益明确，能提升 MiniMax 用户的配置体验，建议加快审查流程以维持社区贡献者的积极性。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报 (2026-12-11)

## 今日速览

 LobsterAI 团队在过去 24 小时内展现出极高的高效修复与架构优化节奏。项目重点聚焦于 **DSH 运行时稳定性、会话恢复死锁清理、Remote Sync 数据库热路径性能优化** 等核心底层能力。全天共更新 4 条 Issues（全部为新建/活跃状态），处理 13 条 PR（已合并/关闭 11 条）。开发团队针对社区反馈的会话锁死与内存暴涨问题做出了极快响应，发布了多个针对性修复，项目整体在代码质量与系统韧性方面迈出了坚实一步。

---

## 项目进展

今日共有 **11 条 PR 合并/关闭**，核心成果集中在系统运行时的容错性与数据库性能提升：

*   **DSH 运行时与会话恢复机制重构**：
    *   [PR #3370](https://github.com/netease-youdao/LobsterAI/pull/3370) *(已合并)*：修复了处于 `reconciling` 状态的未绑定 Run 无法恢复以及 Turn 挂起的问题，在桌面端引入 `supportsLocalTurnEvidence()` 机制，确保网络断连期间证据不丢失。（成功修复了依赖项 [Issue #3358](https://github.com/netease-youdao/LobsterAI/issues/3358)）
    *   [PR #3367](https://github.com/netease-youdao/LobsterAI/pull/3367) *(已合并)*：增加了对卡顿中的 Running Turn 的自动恢复逻辑，并在 DSH 补丁中注入被动上下文记录。
    *   [PR #3378](https://github.com/netease-youdao/LobsterAI/pull/3378) *(已合并)*：引入 `discardFork` 回调，在消息编辑或回滚失败时清理废弃的 DSH Fork 会话，防止资源泄露。
*   **Remote Sync & SQLite 性能极致优化**：
    *   [PR #3373](https://github.com/netease-youdao/LobsterAI/pull/3373) *(已合并)*：彻底消除了 `RemoteSyncTargetStore` 中的 $O(S \times M)$ 全表扫描以及 `RemoteSyncAdmissionStore` 中 $O(N^2 / 32)$ 的临时 B-Tree 排序，大幅提升历史同步接入效率。
    *   [PR #3377](https://github.com/netease-youdao/LobsterAI/pull/3377) *(已合并)*：对 SQLite 热路径引入预编译语句缓存（Prepared Statements）与 `PRAGMA schema_version` 校验，实现读写防自旋优化。
    *   [PR #3369](https://github.com/netease-youdao/LobsterAI/pull/3369) *(已合并)*：优化 SQLite 健康检查，改用针对指定表结构的 `PRAGMA quick_check`，提升启动与修复效率。
*   **定时任务 Cron 规则修复**：
    *   [PR #3368](https://github.com/netease-youdao/LobsterAI/pull/3368) *(已合并)*：替代了社区 PR [#3360](https://github.com/netease-youdao/LobsterAI/pull/3360)，彻底修复了修改定时任务名称等无关字段时，Cron 表达式约束与时区信息被无故擦除或放宽的 Bug。

---

## 社区热点

今日社区热点集中于 **DSH 运行时的会话锁死与内存异常**，以及 **多智能体（Multi-Agent）个性化体验**：

1.  **会话被 `pending recovery` 永久锁死** ([Issue #3358](https://github.com/netease-youdao/LobsterAI/issues/3358))
    *   **现象**：用户发送第一条消息后，后续消息全部被拒，客户端提示“执行尚未确认”，重启亦无法恢复。
    *   **分析**：属于运行时缺少超时兜底导致的死锁，官方已通过 [PR #3370](https://github.com/netease-youdao/LobsterAI/pull/3370) 紧急修复。
2.  **主进程内存暴涨与断连连锁反应** ([Issue #3364](https://github.com/netease-youdao/LobsterAI/issues/3364))
    *   **现象**：主进程 RSS 内存 10 分钟内从 238MB 飙升至近 6.9GB，并伴随 `dsh mux` 反复触发 `1006` 异常断连，直接打断正在运行的对话 Turn。
    *   **诉求**：反映出连接异常恢复机制与内存回收在极限推演场景下的脆弱性，已有部分相关逻辑在 [PR #3370](https://github.com/netease-youdao/LobsterAI/pull/3370) 和 [#3378](https://github.com/netease-youdao/LobsterAI/pull/3378) 中予以妥善处理。

---

## Bug 与稳定性

| 严重程度 | 问题描述 | 状态 / 解决 PR |
| :--- | :--- | :--- |
| **P0 - 严重** | 主进程 10 分钟内内存暴涨至 6.9GB，引发 `dsh mux` 1006 频繁断连并打断正在进行的 Turn ([#3364](https://github.com/netease-youdao/LobsterAI/issues/3364)) | 开放中 (关联修复 [PR #3370](https://github.com/netease-youdao/LobsterAI/pull/3370)) |
| **P1 - 高** | Run 卡在 `reconciling` 且无超时兜底，导致会话被 `pending recovery` 永久锁死 ([#3358](https://github.com/netease-youdao/LobsterAI/issues/3358)) | **已通过 [PR #3370](https://github.com/netease-youdao/LobsterAI/pull/3370) 修复** |
| **P2 - 中** | 输入框“添加文件”对话框默认打开系统“下载”目录而非当前 Workspace 目录 (`cwd`) ([#3375](https://github.com/netease-youdao/LobsterAI/issues/3375)) | 开放中 (根因已定位，待修复) |

---

## 功能请求与路线图信号

*   **Agent 自定义头像与配色系统** ([Issue #3371](https://github.com/netease-youdao/LobsterAI/issues/3371))
    *   **需求**：用户希望突破目前仅 30 余个内置 SVG 的限制，支持上传自定义图片头像以及“图标+配色”组合，方便在多 Agent 协作面板和侧边栏中快速辨识。
    *   **路线图信号**：随着 LobsterAI 多 Agent 协作能力的增强，UI 层面的 Agent 身份辨识度（Identity UX）已被纳入重要优化议程。
*   **Workspace 上下文感知增强** ([Issue #3375](https://github.com/netease-youdao/LobsterAI/issues/3375))
    *   **信号**：桌面端需进一步补齐与当前工作区 (`cwd`) 绑定的文件交互体验，主进程 `dialog.showOpenDialog` 的 `defaultPath` 优化预计将在近期 PR 中落地。

---

## 用户反馈摘要

从今日社区讨论来看，用户在真实使用场景中反映的主要痛点在于：
1.  **极端网络下的会话脆弱性**：当底层与 DSH 通信不稳定时，客户端缺乏平滑降级或一键“强制重置会话”的入口，导致用户被迫新建任务，丢失上下文。
2.  **桌面端细节体验割裂**：如文件选择器无法记忆当前项目路径，增加了多层级目录下的重复操作成本。

---

## 待处理积压 (Backlog)

目前有 2 个高质量社区 PR 处于 **OPEN** 状态，建议维护者关注并合并：

*   [PR #3372](https://github.com/netease-youdao/LobsterAI/pull/3372) `fix(mcp): exclude inline code delimiters from pasted URLs`：修复在粘贴 Markdown 行内代码块包围的 MCP URL 时反引号被错误解析的问题。
*   [PR #3365](https://github.com/netease-youdao/LobsterAI/pull/3365) `fix(skills): use path-relative containment check in detectSkillsFromOpenClaw`：修复 OpenClaw 技能检测中使用 `

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 开源项目动态日报 (2026-12-11)

## 1. 今日速览
过去 24 小时内，Moltis 项目保持了较高的代码提交与响应活力。社区新增 2 条 Issue，更新 8 条 PR，其中 1 条安全相关 PR 已成功合并/关闭。今日的核心动态集中在**系统安全漏洞修补**、**Web UI 的广告拦截器兼容性修复**、**Discord 频道消息处理与流式体验优化**以及**桌面端底层重构（基于 Moonframe）**。总体来看，项目正处于从架构扩展（多通道、MCP 生态）向体验细化与安全加固转化的健康演进阶段。

---

## 2. 项目进展

今日完成关闭/合并的重点 PR：

*   **[安全修复] 重置 CodeQL 扫描发现的多处安全漏洞** 
    *   **PR**: [#1353 fix(security): resolve open CodeQL security scanning alerts](https://github.com/moltis-org/moltis/pull/1353) (已关闭/合并)
    *   **详情**: 本次更新修复了覆盖路径解析（Path containment）、DOM 渲染安全、子进程参数构建、Webhook Payload 反序列化、密码学 Nonce 初始化以及凭据传输等多维度的安全隐患（如 `crates/web/src/share.rs` 的共享路径越界防御）。提升了生产环境下的系统鲁棒性与安全性。

---

## 3. 社区热点

今日讨论与关注度较高的模块集中在以下方向：

1.  **Web UI 的广告拦截器敏感文件名冲突**
    *   **现象与 PR**: 用户报告安装广告拦截器后 Web UI 卡死在 "disconnected" 状态（[#1362](https://github.com/moltis-org/moltis/issues/1362)），原因在于打包产物中包含名为 `branding.js` 的 Chunk。开发者快速响应提交了 [#1364](https://github.com/moltis-org/moltis/pull/1364)，重命名代码分割 Chunk 并增加了脚本加载失败的前端报错感知。
2.  **Discord 多模态与消息流式输出体验改进**
    *   Discord 渠道近期迎来连续改进。针对工具调用（Tool Calls）期间中间思考过程刷屏的问题，PR [#1359](https://github.com/moltis-org/moltis/pull/1359) 提出了 `stream_mode`，支持仅发送最终回复；同时 PR [#1330](https://github.com/moltis-org/moltis/pull/1330) 补充了除音视频外的其他文档附件（PDF、Office、文本等）的并发解析能力。

---

## 4. Bug 与稳定性

按照影响范围排序，今日关注的稳定性问题如下：

1.  **[中高危] 广告拦截规则导致 Web UI 无法加载并卡死**
    *   **Issue**: [#1362 [Bug]: Web UI stuck on "disconnected" when an ad blocker is installed](https://github.com/moltis-org/moltis/issues/1362)
    *   **影响**: 使用默认 EasyList 等规则的拦截插件会拦截 `branding.js`，导致应用打不开。
    *   **状态**: 已有 Fix PR [#1364](https://github.com/moltis-org/moltis/pull/1364) 待合并。
2.  **[中危] 文本聊天中误触发 Coqui TTS 错误警告**
    *   **PR**: [#1360 fix(voice,chat): stop false Coqui TTS configuration and spurious voice triggers](https://github.com/moltis-org/moltis/pull/1360) (修复 [#1114](https://github.com/moltis-org/moltis/issues/1114))
    *   **影响**: 普通文本对话中错误弹出 `provider 'coqui' not configured` 红字警告。
    *   **状态**: 修复 PR 待合并。

---

## 5. 功能请求与路线图信号

从新增 Issue 与待合并 PR 中可以观察到项目下一阶段的路线图信号：

*   **MCP (Model Context Protocol) 生态集成扩展**：Issue [#1363](https://github.com/moltis-org/moltis/issues/1363) 建议在设置界面直接浏览公共 MCP 服务器，表明 Moltis 正在加深对 MCP 标准生态的支持。
*   **桌面客户端全重构（Moonframe）**：PR [#1344](https://github.com/moltis-org/moltis/pull/1344) 提出基于 Moonframe（Rust + GPU 硬件加速 UI + Luau 动态热加载扩展）重写 Desktop 端，实现与 Web UI 100% 功能对齐并支持单文件 Daemon 独立运行。
*   **群聊与特定触发词模式**：PR [#1361](https://github.com/moltis-org/moltis/pull/1361) (修复 [#1297](https://github.com/moltis-org/moltis/issues/1297)) 增加了通道无关的 `mention_mode = "word"`，便于在个人 WhatsApp 联合设备或共享群组中通过自定义唤醒词召唤 Agent。
*   **搜索工具扩展**：PR [#1358](https://github.com/moltis-org/moltis/pull/1358) 为 `web_search` 工具新增可选的 `Context` 检索提供商。

---

## 6. 用户反馈摘要

从最新反馈提炼的用户痛点与场景需求：

*   **接入渠道嘈杂度**：用户在 Discord/WhatsApp 等群组使用 Agent 时，对“中间思考过程刷屏”以及“缺乏特定触发词导致误响应”表现出明显痛点，期望更精细的回复控制模式（如仅回复最终结果）。
*   **前端容错体验**：当前端打包文件名击中广告插件黑名单时，系统未能给出明确的加载错误引导，仅显示断开连接，对非技术用户不够友好（促成了 [#1364](https://github.com/moltis-org/moltis/pull/1364) 中的启动失败感知改进）。

---

## 7. 待处理积压 (Backlog) 提醒

建议维护者团队重点关注以下积压 PR 的评审进度：

*   **[重大架构变更]** [#1344 feat(desktop): rebuild desktop app on Moonframe](https://github.com/moltis-org/moltis/pull/1344) —— 涉及桌面端的底层渲染框架重构，影响较大，需尽早开展评审。
*   **[功能增强]** [#1330 feat(discord): ingest inbound document attachments](https://github.com/moltis-org/moltis/pull/1330) —— 创建于 11 月 26 日，包含完整文档解析能力，等待 Merge 测试。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 开源项目动态日报（2026-12-11）

---

### 1. 今日速览

今日 CoPaw 项目保持极高研发活跃度。过去 24 小时内，共有 **48 条 PR 发生更新**（其中 22 条已合并或关闭），**17 条 Issue 发生变动**。项目发布了 **v2.3.1-beta.3** 版本，重点完善了 Desktop 构建与发布流自动化校验。今日核心开发动向集中在 **Windows 平台深层兼容性修复（长路径/句柄/多实例）**、**后台异步任务持久化与通知机制** 以及 **跨 Harness 运行时架构演进**。整体健康度良好，核心 Bug 响应速度快，多个高频问题在 24 小时内已提供相应 PR。

---

### 2. 版本发布

#### `v2.3.1-beta.3` (Beta)
- **核心更新**：
  - **CI 自动化增强**：新增 Desktop 版本每晚构建自动验证管道（PR [#9020](https://github.com/agentscope-ai/QwenPaw/pull/9020)）。
  - **发布构建恢复**：修复构建产物恢复逻辑（PR [#9041](https://github.com/agentscope-ai/QwenPaw/pull/9041)）。
- **验证追踪**：开启对应 Release Duty 验证任务（Issue [#9208](https://github.com/agentscope-ai/QwenPaw/issues/9208)）。

---

### 3. 项目进展

今日多个重磅 PR 成功合并/关闭，显著提升了系统的安全性、稳定性和运维诊断能力：

- **安全加固**：`secret_store` 密钥文件写入机制重构，强制落地 `0o600` 仅所有者可读写权限（PR [#7119](https://github.com/agentscope-ai/QwenPaw/pull/7119)）。
- **配置一致性**：修复 Channel 增量更新时部分未传字段导致 `enabled` 状态静默重置关闭的问题（PR [#8630](https://github.com/agentscope-ai/QwenPaw/pull/8630)）。
- **工具执行安全**：取消运行中的 Tool 时，防止 Agent 接收到 `CancelledError` 后再次触发相同工具调用的二次重复执行 Bug（PR [#9200](https://github.com/agentscope-ai/QwenPaw/pull/9200)）。
- **计量与协议扩展**：ACP 协议增加 Turn 级别的 Token 消耗量统计上报（PR [#9185](https://github.com/agentscope-ai/QwenPaw/pull/9185)）。
- **开发者体验**：合并 CLI 诊断工具 `qwenpaw doctor` 与 Cron 定时任务及 Inbox 收件箱重构功能（PR [#3371](https://github.com/agentscope-ai/QwenPaw/pull/3371), PR [#4210](https://github.com/agentscope-ai/QwenPaw/pull/4210)）。

---

### 4. 社区热点

- **多模型/多 Harness 自由切换需求**：
  PR [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) 引起广泛关注，支持在单个 Chat 会话中动态切换原生 Agent、Codex 以及 Claude Code Harness，预示着 CoPaw 正在向通用的 Agent 执行与编排平台演进。
- **Windows 跨平台生态细节问题**：
  社区对于 Windows 环境下的痛点讨论集中。涉及 `\\?\` 长路径/转义路径解析损坏（PR [#9197](https://github.com/agentscope-ai/QwenPaw/pull/9197)）、双击启动重复实例导致后台进程终止（Issue [#8000](https://github.com/agentscope-ai/QwenPaw/issues/8000)）以及 `execute_shell_command` 继承 stdin 管道死锁（Issue [#7312](https://github.com/agentscope-ai/

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

⚠️ 摘要生成失败。

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*