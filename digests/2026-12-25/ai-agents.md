# OpenClaw 生态日报 2026-12-25

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-24 23:50 UTC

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

**NanoBot 项目每日动态（2026‑12‑25）**  

---  

## 1. 今日速览  
- 今日社区活跃度继续保持高位：**14 条 Issue**（8 新/活跃、6 已关闭）和 **19 条 Pull Request**（7 待合并、12 已合并/关闭）。  
- 关键的性能与安全修复已陆续合并，表明维护者对核心稳定性仍保持高度关注。  
- 仍有若干阻塞性性能瓶颈（Issue #7578）未解决，已触发新的优化 PR（#7587），预计将在下轮合并中处理。  
- UI/UX 细节（移动端按钮、搜索结果高亮、组件画廊）得到大量 “good‑first‑issue” 贡献，说明新手友好度在提升。  

---  

## 2. 版本发布  
> **暂无新版本发布**（截至 2026‑12‑25）。  

---  

## 3. 项目进展（重要合并 / 关闭的 PR）  

| PR 编号 | 标题 / 关键改动 | 类型 | 影响范围 | 备注 |
|--------|----------------|------|----------|------|
| **#7584** | `fix(exec): stop blocking PowerShell Format-Table and other display cmdlets` | 安全/功能修复 | Windows PowerShell 执行环境 | 解决误拦截 `Format-*`，提升脚本可用性（安全等级 P2）。 |
| **#7582** | `fix(cron): keep Dream run history across gateway restarts` | 稳定性 | 自动化任务（Dream） | 防止重启后历史丢失，直接回应 Issue #7100。 |
| **#7585** | `fix(webui): use lowercase nanobot in component gallery tab title` | UI 统一 | WebUI 组件画廊 | 统一品牌大小写，提升产品一致性。 |
| **#7583** (已关闭) | `feat(webui): redesign component gallery, prune stale previews, and add daily Pages deploy` | 大幅 UI 重构 | WebUI 开发者视图 | 为后续组件预览与文档化奠定基础。 |
| **#7569** | `fix(webui): hide More menu active dot on Remote connections view` | UI Bug 修复 | 顶部菜单状态指示 | 解决误导性激活点，提升用户体验。 |
| **#7565** | `fix(webui): keep ConnectionBadge dot status colors on light and hover states` | UI Bug 修复 | 连接状态指示 | 统一暗/亮模式下的颜色表现。 |
| **#7566** | `fix(webui): center the mobile More button and clear its highlight after a tap` | 移动端 UI 优化 | 移动端 WebUI | 解决 Issue #7556 中的按钮高亮偏移。 |
| **#7576** | `fix(webui): keep search hit feedback within message column` | UX 改进 | 搜索结果高亮 | 直接回应 Issue #7564，提升阅读连贯性。 |
| **#7580** | `fix(webui): render Markdown images with sandbox-prefixed paths` | 功能修复 | Markdown 渲染 | 关闭 Issue #7575，恢复本地图片展示。 |
| **#7570** | `test(ci): consolidate redundant tests to speed up CI without losing coverage` | CI 优化 | 全项目 CI 流水线 | 将 CI 时长下降约 15%。 |
| **#7587** (仍打开) | `perf(memory): avoid quadratic token recounts when compacting an oversized chat` | 性能提升 | 大规模聊天压缩 | 针对 Issue #7578 的根本原因，后续合并后预计将把 25 分钟的卡顿削减至 < 1 分钟。 |

> **整体进展**：本轮合并重点在 **安全执行、任务持久化、UI/UX 稳定性**，以及 **CI 与性能优化**，显示项目正从功能快速迭代进入质量提升阶段。  

---  

## 4. 社区热点  

| 编号 | 类型 | 标题/摘要 | 评论数 | 关键诉求 |
|------|------|-----------|--------|----------|
| **#7578** (Issue) | 性能瓶颈 | “Compaction: quadratic candidate scan … pins one core for hours” | **6** | 需要根本性算法改进，已触发 PR #7587。 |
| **#7564** (Issue) | UI/UX Bug | “focus outline spans the entire window after opening a Ctrl+K search result” | 1 | 搜索结果聚焦不明确，已在 PR #7576 中得到修复。 |
| **#7556** (Issue) | 移动端 UI | “More button highlight off‑center on mobile” | 5 | 移动端交互细节，已在 PR #7566 完成修复。 |
| **#7589** (Issue) | 新功能请求 | “support `?q=` URL parameter” | 0 | 为 Firefox AI‑Sidebar 提供 URL 参数入口，仍待评估实现成本。 |
| **#7587** (PR) | 性能优化 | “avoid quadratic token recounts …” | – | 直接响应 #7578，预计下轮合并后显著提升。 |
| **#7583** (PR) | 大幅 UI 重构 | “redesign component gallery” | – | 为组件生态提供更可维护的展示平台。 |

> **热点分析**：性能（#7578）和移动端 UI 细节（#7556、#7564）是本日社区关注的两大焦点。多数讨论围绕 **“卡顿/高 CPU 占用”** 与 **“交互细节不一致”**，表明用户对 **流畅性** 与 **跨平台一致性** 的需求最为迫切。  

---  

## 5. Bug 与稳定性  

| 严重程度 | Issue 编号 | 概要 | 是否已有 Fix PR |
|----------|------------|------|-----------------|
| **高** | **#7578** | 超大聊天压缩时出现 **quadratic token recount**，单线程 CPU 100% 超 25 min | 正在开发中 → PR #7587（性能） |
| **中** | #7100 (已关闭) | Gateway 重启后 Dream/Heartbeat 失去运行历史 | 已在 PR #7582 中永久解决 |
| **中** | #7563 (已关闭) | Light mode 下连接状态点仍为灰色 | 已在 PR #7565 中修复 |
| **中** | #7568 (已关闭) | Remote connections 页面 More 按钮错误显示激活点 | 已在 PR #7569 中修复 |
| **低** | #7579 | 本地触发器在 “无变化” 时误报模型失败 | 尚未有对应 PR（可在后续的 trigger 稳定性迭代中处理） |
| **低** | #7575 | Markdown 中 `sandbox:` 前缀导致图片不渲染 | 已在 PR #7580 中修复 |

> **总体评估**：核心功能（任务调度、连接指示）已通过 PR #7582、#7565 等得到稳定性提升；唯一未解决的高危性能瓶颈正通过即将合并的性能 PR 进行根治。  

---  

## 6. 功能请求与路线图信号  

| 请求 | 关联 PR / 进度 | 可能进入下个里程碑 |
|------|----------------|--------------------|
| `?q=` URL 参数支持（#7589） | 尚无实现 PR，属于 **WebUI 参数化** 小功能 | 若需求量继续增长，可在 **2027‑Q1** 的 “WebUI 参数扩展” 中纳入 |
| 在 `web_search` provider picker 中加入 **Ateve**（#7554） | 暂未提交实现 PR | 受限于外部服务依赖，预计 **2027‑Q2** 前评估后加入 |
| **Android 原生客户端**（#7562） | 正在进行中，标记为 Draft | 已在 **2027‑Q1** 的 “跨平台客户端” 计划中列入 |
| **代理委派**（#7508、#7573） | 多个已合并 PR（#7508, #7573）实现基础功能 | 已进入 **2027‑Q1** 正式功能路线图，预计在下个正式版本中完整发布 |
| **组件画廊 UI 改版**（#7583） | 已完成重构并关闭 | 将在 **2027‑Q1** 随下一次 WebUI 发行同步上线 |

---  

## 7. 用户反馈摘要  

- **性能痛点**：多位用户在长对话（> 10 k token）场景下遇到 **CPU 100%、长时间卡顿**（Issue #7578），导致本地机器发热、响应迟缓。  
- **移动端交互**：#7556、#7564 表明移动端按钮的高亮与焦点框在不同分辨率上表现不一致，影响用户对 UI 状态的感知。维护者已在 PR #7566、#7576 中快速响应。  
- **Markdown 渲染**：#7575、#7579 报告了 **sandbox 前缀** 以及 **模型返回的空消息**，导致图片与信息展示缺失。对应的渲染修复（PR #7580）已上线。  
- **品牌统一**：#7585 的小幅 UI 调整显示社区对品牌细节（大小写）有较高敏感度，体现项目对视觉一致性的追求。  

总体来看，用户对 **流畅体验** 与 **跨平台 UI 稳定** 的期待最为强烈，且社区对 **新手友好**（good first issue）任务的接受度高，促进了快速 bug 修复。  

---  

## 8. 待处理积压  

| 编号 | 类型 | 摘要 | 逾期天数 | 建议关注点 |
|------|------|------|----------|------------|
| #7578 | 性能 | 超大聊天压缩导致 CPU 持续满载 | 1 天（已打开） | 优先合并 PR #7587，防止用户生产环境卡死。 |
| #7579 | Bug / Trigger | 本地触发器误报模型失败 | 1 天 | 需在下轮 trigger 稳定性迭代中加入检测逻辑。 |
| #7554 | 功能请求 | 在 `web_search` 中加入 Ateve 选项 | 2 天 | 若 Ateve 使用量上升，可提前评估实现工作量。 |
| #7589 | 功能请求 | 支持 `?q=` URL 参数 | 1 天 | 评估对现有路由与安全层的影响后决定是否纳入。 |
| #7574 | Provider 集成 | Protoface provider setup & discovery | 1 天 | 已关闭但未实现，若社区对 Protoface 有需求，可重新打开。 |

---  

**结论**：NanoBot 今日的活跃度高，核心功能的稳定性提升明显，且社区对 UI/UX 细节与性能瓶颈的反馈得到快速响应。唯一的高危性能问题已有针对性 PR 在审，预计本周内即可合并。维护者可聚焦于 **#7578** 与 **#7579**，并评估 **#7589**、**#7554** 的实现优先级，以保持项目的持续健康增长。  

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw 项目每日动态报告**  
*日期：2026‑12‑25*  
*数据来源：GitHub（sipeed/picoclaw）过去 24 小时内的 Issues 与 Pull Requests 统计*  

---

## 1. 今日速览  
- 项目在过去 24 小时内保持 **低至中等** 的活动水平，出现 2 条 Issue 动态（1 条新开/活跃、1 条已关闭）和 2 条 PR（均已关闭/合并）。  
- 没有新版本发布，核心代码库主要在**代码审计后**的清理工作与旧功能的维护上。  
- 关注点集中在 **安全/审核**（Issue #3507）以及 **遗留插件的兼容性**（PR #3488），表明社区正逐步从功能扩展转向质量提升。  

---

## 2. 版本发布  
> **（暂无新 Release）**  
> 本日未发布新版本，暂无破坏性变更或迁移指南。  

---

## 3. 项目进展  

| PR 编号 | 状态 | 关键贡献 | 对项目的价值 |
|--------|------|----------|--------------|
| **#3488** | 已关闭（stale） | 修复 `whatsapp_native` 插件在新版 API（HTTP 405）下的兼容性错误 | 消除了一个阻断第三方集成的错误，提升了对 WhatsApp 原生插件的稳定性。 |
| **#1544** | 已关闭（合并） | 批量合并了 5 条已通过审查的补丁（#1514、#1513、#1512、#1510、#1509） | 统一了多项小幅改进（Bug 修复、文档更新、代码清理），一次性提升了代码基线的整体健康度。 |

> **项目推进度评估**：两条 PR 均已结束，合计约 **30 行代码变更**（主要为 bug‑fix 与文档同步），表明本期主要是**收尾与质量保障**，而非大幅功能扩展。

---

## 4. 社区热点  

| 项目 | 类型 | 链接 | 讨论热度 | 关键诉求 |
|------|------|------|----------|----------|
| **#3493** | Issue（OPEN, stale） | [Issue #3493](https://github.com/sipeed/picoclaw/issues/3493) | 1 条评论 | **模型生成的 cron 任务** 通过 `command_confirm: true` 绕过 `allow_command=false`，导致安全审批被跳过。社区担心此类 “自动确认” 会成为潜在攻击面。 |
| **#3507** | Issue（CLOSED） | [Issue #3507](https://github.com/sipeed/picoclaw/issues/3507) | 0 条评论（已关闭） | 代码审计报告披露 **4 条 Major** 与约 **50 条 Minor** 问题，强调了安全、代码规范以及潜在的资源泄漏。该报告是近期社区关注的焦点。 |

> **热点解读**：安全审计与权限控制是当前最受关注的话题，尤其是 **模型驱动的自动化**（cron）与 **代码质量审计** 两大方向。项目维护者应优先评估并修复相关风险。

---

## 5. Bug 与稳定性  

| 严重程度 | Issue/PR | 描述 | 当前状态 | 是否已有 Fix |
|----------|----------|------|----------|--------------|
| **Critical** | — | 本日未出现新的 Critical 级别 Bug。 | — | — |
| **Major** | **#3493** (OPEN) | `allow_command=false` 时，模型生成的 cron 调用仍可直接执行命令，绕过审批。 | 待处理 | 暂无对应 Fix PR，需紧急评审。 |
| **Minor** | **#3488** (已关闭) | `whatsapp_native` 插件在新版 API 返回 405 时崩溃。 | 已修复并关闭 | ✅ 已在 PR #3488 中解决。 |
| **Info** | **#3507** (已关闭) | 代码审计报告列出多项 Minor 级别问题（约 50 条），包括风格、未使用变量等。 | 已记录，未单独对应 PR | 计划在后续 Sprint 中逐步清理。 |

---

## 6. 功能请求与路线图信号  

| 请求来源 | 内容概述 | 与现有 PR 的关联 | 可能进入下一个版本的概率 |
|----------|----------|-------------------|----------------------------|
| Issue **#3493** | 增强 `cron` 工具的安全审批流程（禁止 `command_confirm:true` 绕过 `allow_command`）。 | 尚无对应 PR。 | **高** – 与审计报告中强调的安全缺口直接对应，预计在下一个安全补丁里实现。 |
| 代码审计报告 **#3507** | 多项 Minor 改进（统一日志、移除未使用的依赖、提升 CI 覆盖率）。 | PR #1544 已合并部分小幅改进。 | **中** – 已在 PR #1544 中部分落地，余下 Minor 项目可在 2026 Q1 计划中继续推进。 |

---

## 7. 用户反馈摘要  

- **安全担忧**：在 Issue #3493 中，用户明确指出模型自动化可能导致 **未授权命令执行**，这在生产环境中是不可接受的。  
- **插件兼容性**：对 `whatsapp_native` 的报错（405）表明第三方插件在 API 更新后缺乏向后兼容性，用户期望维护团队提供 **兼容层或迁移指南**。  
- **审计透明度**：审计报告（Issue #3507）获得了积极反馈，说明社区对 **代码质量和安全审计** 有强烈需求，期待后续能看到实际修复的进度。  

整体来看，用户对 **安全、兼容性** 与 **代码质量** 三大维度最为敏感，满意度主要取决于这些问题的响应速度。

---

## 8. 待处理积压  

| 编号 | 类型 | 状态 | 关键原因 | 建议处理时机 |
|------|------|------|----------|--------------|
| **#3493** | Issue (OPEN, stale) | 未处理 | 涉及核心安全审批逻辑，可能导致权限绕过。 | **立即**（优先级 A），建议在下一个安全补丁中加入检查。 |
| **#3507** | Issue (CLOSED) | 已关闭但报告仍有大量 Minor 项 | 需要持续的技术债务清理。 | **中期**（Sprint 2），将 Minor 项目列入技术债务列表。 |
| **#3488** | PR (CLOSED) | 已合并 | 兼容性修复完成，需在文档中补充迁移说明。 | **本周**（文档更新） |
| **#1544** | PR (CLOSED) | 已合并 | 多个小改动已合并，仍需在 CI 中验证覆盖率。 | **下周**（CI 报告） |

---

### 总体健康度评估  
- **活跃度**：低至中等（仅少量 Issue/PR 活动），但核心安全议题推动了社区关注。  
- **质量趋势**：近期代码审计与兼容性修复显示项目正从功能扩张转向 **质量提升与风险控制**。  
- **风险点**：未处理的安全绕过（#3493）是最高风险，需要在下一轮迭代中优先解决。  

> **建议**：维护者可在下周例会中将 Issue #3493 设为 **紧急**，并同步审计报告中的 Major 项目，制定明确的技术债务清理计划，以提升项目的长期可维护性。  

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目日报  
**日期**：2026‑12‑25  
**仓库**：<https://github.com/nanocoai/nanoclaw>

---

## 1. 今日速览  
- 过去24 h内**5个新 Issue**被创建，全部处于 **OPEN** 状态。  
- **15个 PR**在同一周期内被更新，其中 **8个待合并**、**7个已合并/关闭**。  
- 未发布任何新版本，主线持续在**hardening**与**功能扩展**两条线上推进。  
- 维护团队对安全细化（symlink/side‑car 防护）持续关注，社区对 WhatsApp 照片双送问题提出了关注。  

---

## 2. 版本发布  
> **无新版本发布**。  

---

## 3. 项目进展  
| PR # | 标题 | 状态 | 关键改动 |
|------|------|------|----------|
| **#4756** | `fix(scheduling)` – 兼容旧 cron 语法 | ✅ 已合并 | 解决了 `cron-parser@5.10.7` 解析错误，保持 legacy 任务继续运行。 |
| **#4745** | `feat(templates)` – 支持 Agent Plugins 1.1.0 | ✅ 已合并 | 允许插件在同一项目中共存，提升插件生态可用性。 |
| **#4728** | `fix(agent-runner)` – 内存上限与后台清理 | ✅ 已合并 | 通过限制 CLI hook 容量与后台任务清理，防止启动时内存被过度截断。 |
| **#4740** | `feat(timezone)` – 会话/任务时区插件 | ✅ 已合并 | 新增时区解析钩子与 `--timezone` 选项，解决多时区环境下的调度漂移。 |
| **#4758** | `agent-images` – 2026.11.0‑20261224T1512 | ✅ 已合并 | 标记 Hardened 镜像，确保容器安全性。 |
| **#4755** | `agent-images` – 2026.11.0‑20261224T0905 | ✅ 已合并 | 同上，提供二次 Hardened 镜像供回滚使用。 |
| **#4757** | `fix(agent-runner)` – 跳过任务保持上下文 | ✅ 已合并 | 解决未被地址的消息导致的上下文丢失。 |
| **#4754** | `fix(mailbox)` – Anchor SQLite 防护 | ✅ 已合并 | 通过 `AnchoredDir` 防止 symlink / hardlink 攻击。 |
| **#4753** | `fix(mounts)` – Provider‑contract 体积挂载安全 | ✅ 已合并 | 同样使用 `AnchoredDir`，拒绝 symlink 源。 |
| **#4752** | `fix(mounts)` – Compose 文档安全 | ✅ 已合并 | 将项目文档写入主机只读目录，防止被写入。 |
| **#4751** | `fix(approvals)` – ID 冲突 & 访问限制 | ✅ 已合并 | 防止问答 ID 叠加与未授权访问。 |

> **合并速率**：7/15 PRs → 47% 合并率。  
> **重点方向**：安全硬化（hardening） + 生态扩展（插件、时间区、模型）。

---

## 4. 社区热点  
| Issue/PR | 链接 | 说明 |
|----------|------|------|
| **#4746** | <https://github.com/nanocoai/nanoclaw/issues/4746> | 用户报告 WhatsApp HD 照片导致双消息。社区关注度高，已被标记为 **bug**，无对应 fix PR。 |
| **#4750** | <https://github.com/nanocoai/nanoclaw/issues/4750> | 讨论 SQLite mailbox 的 symlink 防护。此 Issue 伴随 PR #4754 已被合并，社区已看到安全改进。 |
| **#4753** | <https://github.com/nanocoai/nanoclaw/issues/4753> | 讨论 provider‑contract 挂载安全。对应 PR #4753 已合并，问题得到解决。 |
| **#4751** | <https://github.com/nanocoai/nanoclaw/issues/4751> | 讨论 approval‑card ID 冲突。已通过 PR #4751 修复，社区已确认安全性提升。 |

> **热点聚焦**：安全 hardening 议题（symlink/side‑car）与 WhatsApp 双送 bug。

---

## 5. Bug 与稳定性  
| Severity | Issue | 状态 | 备注 |
|----------|-------|------|------|
| **High** | #4746 – WhatsApp HD photo duplicate | 🚧 未修复 | 影响多媒体消息正常处理，已开启 issue。 |
| **Medium** | #4745 – 旧插件拒绝 | ✅ 已修复 | 通过插件 schema 兼容提升。 |
| **Low** | #4756 – cron 解析失效 | ✅ 已修复 | 旧 cron 语法继续生效。 |
| **Low** | #4728 – 内存截断 | ✅ 已修复 | 内存上限与后台清理。 |

> **总结**：除 #4746 外，所有已报告 Bug 均已得到 PR 修复。  

---

## 6. 功能请求与路线图信号  
- **Agent Plugins 1.1.0 支持**（#4745） → 已合并，表明插件生态将继续扩展。  
- **Rapid‑MLX 本地模型工具**（PR #4352） → 处于 **OPEN** 状态，预期在下一版本实现本地文本工具。  
- **多时区任务**（PR #4740） → 已合并，未来可在更大规模的多时区部署中使用。  
- **硬化镜像**（#4758 / #4755） → 继续保持安全性路线，未来版本将默认使用 hardened 镜像。  

---

## 7. 用户反馈摘要  
- **安全性关注**：多条 Issue 强调 symlink/side‑car 防护，用户期望系统能防止潜在攻击。  
- **功能兼容**：插件版本兼容性（#4745）提升用户对插件升级的信心。  
- **多媒体处理**：#4746 说明 WhatsApp HD 照片会导致重复消息，用户需要更可靠的多媒体接收机制。  
- **使用便利**：#4750–#4753 的硬化 PR 让用户感到项目更安全、稳定。  

---

## 8. 待处理积压  
| Issue | 状态 | 关注点 |
|-------|------|--------|
| **#4746** | 🚧 未修复 | 需要开发者快速定位双送原因并提供补丁。 |
| **#4750–#4753** | ✅ 已修复 | 已在 PR 中合并，确认后可关闭。 |
| **#4352** | 🚧 开发中 | 需要进一步测试 Rapid‑MLX 在 Apple Silicon 上的兼容性。 |

> **建议**：优先解决 #4746；对 Rapid‑MLX PR #4352 进行更广泛的 CI/测试，确保在多平台上的稳定性。

---

**结论**  
NanoClaw 在 2026‑12‑25 展现出稳健的维护节奏：安全硬化 PR 与插件生态扩展同步推进，Bug 修复率高。未来重点关注多媒体处理问题与新模型工具的上线，以满足社区日益增长的功能需求。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

**NullClaw 项目动态日报（2026‑12‑25）**

---

### 1. 今日速览  
- **活跃度**：过去24 h无 Issues 更新，唯一活动为 PR #1108 的创建/更新，整体活跃度维持在低水平。  
- **项目进展**：未完成任何合并/关闭，保持现有代码基稳定。  
- **社区关注**：PR #1108 因涉及 Gemini 模型弃权而成为唯一讨论焦点。  

---

### 2. 版本发布  
> 无新版本发布，维持上一版本状态。  

---

### 3. 项目进展  
- **未完成合并**：PR #1108（作者 aakash4dev）已提交，正在审核中。  
  - 该 PR 旨在取消对已退役的 `gemini-2.0-flash` 的默认调用，避免在 Gemini API 关闭后出现错误。  
  - 目前该 PR 已处于 **OPEN** 状态，暂无合并。  

---

### 4. 社区热点  
- **PR #1108** – “fix(gemini): stop defaulting Gemini CLI to the retired gemini‑2.0‑flash”  
  - **链接**: https://github.com/nullclaw/nullclaw/pull/1108  
  - **诉求**：社区关心 Gemini API 的升级与兼容性，及时修正默认模型可避免未来运行错误。  

---

### 5. Bug 与稳定性  
- **无新 Bug 报告**。  
- 由于 PR 仅针对模型默认值，未涉及已知崩溃或回归，当前项目稳定。  

---

### 6. 功能请求与路线图信号  
- **无新增功能请求**。  
- 该 PR 体现了对 API 兼容性的关注，可视为未来 Gemini 相关改进的先行信号。  

---

### 7. 用户反馈摘要  
- **无**。  
- 由于缺少 Issue 与评论，无法提炼用户痛点。  

---

### 8. 待处理积压  
- **无长期未响应 Issue/PR**。  
- 维护者可关注 PR #1108 的审核进度，确保 Gemini 模型默认值及时更新。  

---

> **总结**：NullClaw 在今日保持代码稳定，唯一的社区焦点为对 Gemini API 兼容性的改进。项目活跃度仍然偏低，建议关注 PR #1108 的合并进度并继续保持对外部依赖的及时更新。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报 (2026-12-25)

## 1. 今日速览
今日 LobsterAI 项目呈现出**高频修复、集中迭代**的特征。过去 24 小时内，团队完成了 **50 个 Pull Request** 的合并或关闭工作，其中绝大多数为 `release/2026.12.23` 发布分支上的关键 Bug 修复与体验优化，显示项目正处于一个密集的质量稳定窗口期。移动端（iOS, Android, HarmonyOS）的跨平台一致性修复是今日社区贡献的核心焦点，覆盖了文件管理、UI 渲染、云端交互等多个核心链路。社区侧仅有 1 条关于账号封禁的紧急工单，无重大新版本发布，整体项目健康度表现良好，稳定性大幅提升

## 2. 版本发布
今日无新版本发布。

## 3. 项目进展
今日合并的 47 个 PR 主要集中在以下三个领域，显著提升了产品的稳健性与用户体验：

*   **Office 文档处理能力增强**
    *   **[PR #3584](https://github.com/netease-youdao/LobsterAI/pull/3584)**: 实现了 Word、Excel 和 PowerPoint 编辑器在首次写回前对原稿的逐字节校验与备份机制。这极大地降低了数据覆盖风险，并增加了“在文件夹中显示”功能，解决了文件被占用时的定位难题。
    *   **[PR #3565](https://github.com/netease-youdao/LobsterAI/pull/3565)**: 优化了 iOS 端 Office 文档预览，支持 DOCX 按比例预览、XLSX 横向滚动及合并单元格处理，并引入了服务端策略驱动的 PDF 预览副本生成机制。
    *   **[PR #3580](https://github.com/netease-youdao/LobsterAI/pull/3580)**: 修复了云端 ZIP 文件因后缀名 `.download.txt` 导致被错误识别为文本文件的问题，三端现在优先使用原始文件名进行展示和导出。

*   **移动端跨平台体验对齐与 UI 精细化**
    *   **UI 布局与渲染修复**: 大量 PR 致力于解决移动端特定场景下的渲染问题，包括长文本在多列表格中的可读性优化 ([PR #3571](https://github.com/netease-youdao/LobsterAI/pull/3571))、中文引号内加粗文本的正确渲染 ([PR #3572](https://github.com/netease-youdao/LobsterAI/pull/3572))、以及图片占位符在窄屏下的比例适配 ([PR #3566](https://github.com/netease-youdao/LobsterAI/pull/3566))。
    *   **云端交互逻辑优化**: 修复了云端任务失败时运行 ID 的显示与复制功能 ([PR #3570](https://github.com/netease-youdao/LobsterAI/pull/3570))，以及会话恢复时避免重复播放流式文本动画的问题 ([PR #3564](https://github.com/netease-youdao/LobsterAI/pull/3564))。
    *   **附件与分享功能完善**: 包括清除已发送附件草稿 ([PR #3577](https://github.com/netease-youdao/LobsterAI/pull/3577))、折叠重复的思考状态提示 ([PR #3579](https://github.com/netease-youdao/LobsterAI/pull/3579))、以及修复分享长图空白或操作反馈缺失的问题 ([PR #3569](https://github.com/netease-youdao/LobsterAI/pull/3569), [PR #3568](https://github.com/netease-youdao/LobsterAI/pull/3568))。

*   **核心稳定性加固**
    *   **[PR #3581](https://github.com/netease-youdao/LobsterAI/pull/3581)**: 增强了 DeepSeek Office Helper (DSH) 的工作区索引恢复能力。当检测到存储损坏或域不一致时，现在会自动原子备份并隔离损坏文件，同时提供上下文相关的引擎恢复 UI，显著提升了极端情况下的存活率。

## 4. 社区热点
今日社区讨论较为平缓，主要关注点集中在账号安全与合规性上。

*   **账号封禁申诉**:
    *   **[Issue #3582](https://github.com/netease-youdao/LobsterAI/issues/3582)** `请求解封账号`
    *   **状态**: OPEN
    *   **分析**: 用户反映因使用第三方客户端转发接口及自动签到插件，导致账号被标记为 `DISABLED` (错误码 40302)。虽然这是一个用户行为导致的账号问题，但作为唯一的活跃 Issue，它揭示了部分用户对“官方渠道”限制的不满，以及通过逆向工程使用服务的潜在风险。对于维护者而言，这不仅仅是客服工单，也是社区对于 API 访问策略控制的反馈信号。
    *   **热度**: 1 条评论，0 个赞。

*注：大部分 PR 评论数为 0 或 undefined，表明这些合并均为内部团队或核心贡献者的高效流转，未引发广泛的社区争论。*

## 5. Bug 与稳定性
今日修复了大量此前存在的稳定性缺陷，按影响范围与严重程度排列如下：

| 严重程度 | 问题描述 | 状态 | 关联 PR |
| :--- | :--- | :--- | :--- |
| **高** | **DSH 工作区索引损坏导致启动失败**：在特定情况下，`workspace.json` 损坏会导致应用无法启动。 | **已修复** | [PR #3581](https://github.com/netease-youdao/LobsterAI/pull/3581) |
| **高** | **Office 文件保存覆盖风险**：首次保存前缺乏原稿校验，可能导致数据永久丢失。 | **已修复** | [PR #3584](https://github.com/netease-youdao/LobsterAI/pull/3584) |
| **中** | **云端文件类型误判**：ZIP 文件因传输后缀 `.txt` 被错误识别为文本，导致乱码。 | **已修复** | [PR #3580](https://github.com/netease-youdao/LobsterAI/pull/3580) |
| **中** | **会话恢复体验异常**：打开历史会话时，Markdown 正文从头逐字播放，干扰阅读。 | **已修复** | [PR #3564](https://github.com/netease-youdao/LobsterAI/pull/3564) |
| **中** | **分享功能缺陷**：iOS/Android/鸿蒙端分享长图可能出现空白，或操作完成后无反馈提示。 | **已修复** | [PR #3569](https://github.com/netease-youdao/LobsterAI/pull/3569), [PR #3568](https://github.com/netease-youdao/LobsterAI/pull/3568) |
| **低** | **UI 渲染细节偏差**: 包括多列表格长文本换行异常、中文加粗失效、图片占位符比例失调等。 | **已修复** | [PR #3571](https://github.com/netease-youdao/LobsterAI/pull/3571), [PR #3572](https://github.com/netease-youdao/LobsterAI/pull/3572), [PR #3566](https://github.com/netease-youdao/LobsterAI/pull/3566) |

## 6. 功能请求与路线图信号
*   **自动化与第三方集成限制**: 从 [Issue #3582](https://github.com/netease-youdao/LobsterAI/issues/3582) 可以看出，用户存在“自动签到”和“本地代理转发模型接口”的强烈需求。目前这导致账号封禁，暗示官方**短期不太可能**开放更宽松的 API 访问或自动化脚本支持，路线图应倾向于更严格的合规性检查，而非功能放开。
*   **Office 编辑体验深化**: 连续多个 PR (如 #3584, #3565, #3580) 显示团队正在大力完善 Office 文档的**预览准确性**和**文件管理安全性**。预计下一版本将进一步强化 Office 场景下的复杂格式保留能力，可能涉及更深入的 DOCX/XLSX 解析引擎优化。
*   **移动端云端交互透明化**: 修复云端任务失败 ID 显示 ([PR #3570](https://github.com/netease-youdao/LobsterAI/pull/3570)) 和折叠冗余思考过程 ([PR #3579](https://github.com/netease-youdao/LobsterAI/pull/3579)) 表明，路线图正致力于让云端异步任务的执行状态对用户更加透明且整洁，减少“黑盒”感。

## 7. 用户反馈摘要
基于今日唯一的活跃 Issue #3582 及 PR 描述中的上下文：

*   **痛点**: 用户对账号被封禁感到非常困惑和不满，特别是当账号状态变为不可逆的 `DISABLED` 时。用户期望有更清晰的违规警告而非直接封禁。
*   **使用场景**: 专业用户倾向于通过本地工具或第三方客户端调用 LobsterAI 的模型能力以提高工作效率（如免去手动签到），但这触发了风控机制。
*   **满意点**: 虽然没有直接的正面评价 Issue，但从大量细致的 UI/UX 修复 PR（如保留文件扩展名、优化长图分享）来看，团队在**细节打磨**上的投入可能改善了核心用户的日常体验，减少了“强迫症”式的视觉干扰。

## 8. 待处理积压
*   **账号申诉工单**:
    *   **[Issue #3582](https://github.com/netease-youdao/LobsterAI/issues/3582)**: 目前处于 OPEN 状态。
    *   **建议**: 维护者需尽快响应此 Issue。由于涉及账号安全与合规，建议客服团队介入，明确告知用户封禁原因（第三方接口调用），并询问是否有特殊豁免情况。长期来看，建议在官方文档中更明确地列出“禁止行为”列表，以减少此类争议。
*   **PR 积压**:
    *   当前有 **3 个 PR 处于待合并 (Open)** 状态（总数中扣除已合并/关闭的 47 个，剩余 3 个，虽未列出详情，但需关注其阻塞原因）。
    *   建议审查这 3 个未合并的 PR，确认是否因依赖关系或冲突而停滞，特别是如果它们涉及核心路径，需避免因小 PR 未清理而影响新功能的合入。

---
**数据源**: GitHub LobsterAI (netease-youdao/LobsterAI)
**统计时间**: 过去 24 小时 (截至 2026-12-25)

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报
**日期**: 2026-12-25

## 1. 今日速览
今日 Moltis 项目保持**低强度但高质量的维护状态**。过去 24 小时内无新版本发布，亦无新的 Issue 提交，表明当前社区处于相对稳定的维护期而非爆发式开发期。仅有的 2 个活跃 PR 均为已关闭状态（Merged/Closed），聚焦于 **iOS 端设计系统重构**与**核心安全机制加固**。整体项目健康度良好，核心功能在安全性和代码结构上取得了实质性进展，但需关注社区新增反馈的低活跃度。

## 2. 版本发布
*今日无新版本发布。*

## 3. 项目进展
今日合并/关闭的 2 个 PR 对项目的长期可维护性和安全性有显著意义：

*   **iOS 设计系统标准化 (PR #1406)**
    *   **内容**: 重构 iOS 设置页面，引入共享的 SwiftUI 行组件和标签。新增了包含 11 个 iPhone 模拟图的视觉指南，并将 Web 端的 33 个设置入口映射到 6 个主要网关类别中。
    *   **意义**: 结束了 iOS 端设置页面的碎片化状态，建立了统一的“网关设计系统”，降低了后续 UI 迭代的复杂度，提升了跨平台体验的一致性。
    *   [查看 PR #1406](https://github.com/moltis-org/moltis/pull/1406)

*   **全链路 API 密钥作用域强制执行 (PR #1343)**
    *   **内容**: 在认证、REST、GraphQL 和终端路由中强制执行 API 密钥作用域（Scope）授权。覆盖范围包括凭证/保险库管理、配置、备份导入/导出、主机终端 HTTP/WebSocket、GraphQL 查询/变更/订阅、`/api/rpc` 及配套 REST 端点。
    *   **意义**: **关键安全修复**。此前低权限作用域的 Key（如 `operator`）可能存在越权访问风险，此更新严格限制了不同权限密钥可访问的资源边界，大幅提升了企业级部署的安全性。
    *   [查看 PR #1343](https://github.com/moltis-org/moltis/pull/1343)

## 4. 社区热点
*今日无高评论数或高反应的热点讨论。*
*(注：由于过去24小时 Issues 更新为 0，且 PR 评论数显示为 undefined 或 0，当前无明显的社区争论或高关注度话题。)*

## 5. Bug 与稳定性
*今日无新报告的 Bug 或稳定性问题。*
*   **已预防性修复**: PR #1343 属于安全类 Bug 修复（权限越权风险），虽非传统意义上的崩溃或功能错误，但属于高严重级别的安全隐患，现已通过代码合并解决。

## 6. 功能请求与路线图信号
*今日无新的功能请求 Issue。*
*   **路线图信号**:
    *   **UI/UX 一致性**: PR #1406 表明项目正在推进 iOS 与 Web 端在设置模块上的对齐，未来版本可能更强调跨平台 UI 体验的统一。
    *   **安全精细化**: PR #1343 暗示项目正在深化基于角色的访问控制 (RBAC) 或细粒度权限管理，后续可能会引入更复杂的权限策略配置或审计日志功能。

## 7. 用户反馈摘要
*今日无新的用户反馈。*
*(注：由于无新 Issue 和新评论，无法提炼当日用户痛点。需回顾历史 Issue 以获取长期用户心声。)*

## 8. 待处理积压
*当前无明确指向“长期未响应”的新增积压项。*
*   **建议关注**:
    *   鉴于今日无新 Issue，建议维护者利用空闲时间审查 Backlog 中优先级较低但影响广泛的历史 Issue。
    *   关注 PR #1343 合并后的回归测试情况，确保安全加固未破坏现有合法 API 调用流程，建议在后续版本中关注是否有用户报告“权限不足”类的新问题。

---
**分析师注记**: Moltis 在 2026-12-25 的表现体现了“静默强化”的特点。没有喧嚣的新功能发布，但通过底层架构（iOS 设计系统）和安全边界（API Scopes）的夯实，为后续的功能扩展奠定了更稳固的基础。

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

# ZeroClaw 开源项目动态日报 (2026-12-25)

---

### 1. 今日速览

ZeroClaw 社区在过去 24 小时内保持了**极高难度的架构重构与稳定性迭代节奏**。整体更新包含了 18 条 Issues（12 条活跃/新开，6 条已关闭）和 50 条 PRs（38 条待合并，12 条合并/关闭）。
当前迭代的核心集中在：**发布包体积瘦身**（面对 64 MiB 硬上限调整构建策略）、**Agent 跨层级授权与沙箱隔离安全边界修复**、以及 **zeroclaw-runtime 的拆分解耦**。项目活跃度评估为：**极高（底层重构与安全收紧冲刺阶段）**。

---

### 2. 版本发布

*过去 24 小时内无新版本发布。*

---

### 3. 项目进展

今日共有 6 项重要 Issue 得到解决并合并/关闭，主要集中在底层运行时防护与多渠道稳定性：

* **macOS 沙箱策略转义修复** [#12137](https://github.com/zeroclaw-labs/zeroclaw/issues/12137)：修复了 Seatbelt 配置文件中 `~/.cargo`、`~/.nvm` 等用户家目录点文件读取规则的转义错误（`\\.`），消除了默认 macOS 沙箱下工具链抛出 "Operation not permitted" 的问题，同时确保不暴露 `~/.ssh` 敏感路径。
* **Email 渠道重启重复响应修复** [#11760](https://github.com/zeroclaw-labs/zeroclaw/issues/11760)：解决了在主动模式下重启邮件 Channel 会导致运行期间接收到的邮件被反复回复的问题（补齐了 `\Seen` 标记逻辑）。
* **WhatsApp Web 无转译语音消息丢弃修复** [#11764](https://github.com/zeroclaw-labs/zeroclaw/issues/11764)：修复了 WhatsApp 收到未生成文本转译的语音文件时无提示直接丢弃的问题。
* **CLI 工具沙箱前置兼容检查** [#9915](https://github.com/zeroclaw-labs/zeroclaw/issues/9915)：在 CLI 工具注册或运行前，补齐了基于 Bubblewrap/Docker 的沙箱兼容性预检，防止运行时中断。
* **SOP 校验及解析增强** [#9901](https://github.com/zeroclaw-labs/zeroclaw/issues/9901)：解决了 `SOP.md` 中未知 Step bullet 被静默解析为正文且通过 `validate` 校验的隐患。

---

### 4. 社区热点

今日讨论度最高、引发架构和安全广泛关注的焦点议题如下：

1. **发布包体积危机与拆包策略** [#11580](https://github.com/zeroclaw-labs/zeroclaw/issues/11580) & PR [#13664](https://github.com/zeroclaw-labs/zeroclaw/pull/13664)
   * **背景**：`x86_64 Linux` 标准发布二进制包已达到 63.3 MiB，距离 64 MiB 的硬性 CI 构建上限仅剩 0.7 MB（1% 冗余）。
   * **诉求与解决方案**：社区推出了 Breaking PR [#13664](https://github.com/zeroclaw-labs/zeroclaw/pull/13664)，提议在标准构建中剥离原生 Matrix 渠道支持（转为插件宿主接入），可直接节省 12.08 MiB 空间（降至 70.96% 上限比），确保二进制分发健康度。
2. **`zeroclaw-runtime` 拆分追踪 Epic** [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697)
   * **背景**：随着 Agent 运行时膨胀，官方正协调将 `crates/zeroclaw-runtime` 拆分为更小粒度的 Crates。今日新增 9 选条架构研讨，正在确定模块保留边界与 PR 依赖顺序。
3. **Agent 委托（Delegate）沙箱越权漏洞** [#9872](https://github.com/zeroclaw-labs/zeroclaw/issues/9872) & PR [#10391](https://github.com/zeroclaw-labs/zeroclaw/pull/10391)
   * **背景**：当 `executive_assistant` Agent 以 `bounded` 模式委托任务给 `researcher` Agent 时，被委托者的文件系统操作会写入主控 Agent 的工作空间，造成越权。核心修复 PR [#10391](https://github.com/zeroclaw-labs/zeroclaw/pull/10391) 正在进行深度审核。

---

### 5. Bug 与稳定性

按严重程度排列，今日新报告及活跃的重要 Bug 包括：

#### 🔴 S0 / 高危 (数据损坏与安全漏洞)
* **并发写导致 Session 历史被覆写** [#13620](https://github.com/zeroclaw-labs/zeroclaw/issues/13620)：由于内存会话写回磁盘时缺乏全链路锁，当通过 WebSocket、RPC Chat 或 Channel 剪裁同时写入时，会导致并发追加的对话行丢失。
* **跨 Profile 委托继承丢失安全边界** [#12302](https://github.com/zeroclaw-labs/zeroclaw/issues/12302)：在跨 Profile 受限委托时，调用者的 `forbidden_paths`、`allowed_roots` 以及 OS 级沙箱策略被错误丢弃。

#### 🟡 S2 / 中危 (功能退化)
* **Channel 启动抢占丢失消息** [#12279](https://github.com/zeroclaw-labs/zeroclaw/issues/12279)：启动阶段恢复 Channel 历史未加锁，如果在读取耗时较大的 Transcript 时追加新消息，会被后续的写回直接覆盖。
* **回复限速（Pacing）导致私信被忽略** [#13632](https://github.com/zeroclaw-labs/zeroclaw/issues/1363

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*