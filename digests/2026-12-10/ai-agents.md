# OpenClaw 生态日报 2026-12-10

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-10 08:39 UTC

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

**NanoBot 项目每日动态报告（2026‑12‑10）**  
*数据来源：GitHub 仓库 HKUDS/nanobot（截至 2026‑12‑10 23:59）*

---

## 1. 今日速览
- 过去 24 小时内 **Issues** 产生 8 条（新建/活跃 7，已关闭 1），**PR** 产生 13 条（待合并 6，已合并/关闭 7），社区讨论热度保持在近期高位。  
- 重点聚焦在 **会话隔离**（#7084）和 **MCP OAuth** 相关的 token/refresh 错误（#7103‑#7105），显示出对安全/多租户可靠性的强烈需求。  
- 代码层面，UI/UX 的细节打磨（Reasoning Shell、Pin Topic、项目文件夹视觉提示）仍是主要合并点，说明项目正进入“体验成熟期”。  
- 没有新版本发布，当前主线仍是 **v0.5.0**（自 2026‑11‑xx 发布），但已有多项兼容性修复在 PR 中待审。  

---

## 2. 版本发布
> **（本日无正式 Release）**  
> 近期唯一的正式版本仍为 **v0.5.0**。开发者应关注即将合并的 PR，尤其是 `fix(mcp)`、`refactor(channels)` 等后端改动，以便在下个 Minor 版本中做好迁移准备。

---

## 3. 项目进展（已合并/关闭的关键 PR）

| PR 编号 | 标题 / 关键改动 | 类型 | 影响范围 | 合并状态 |
|--------|----------------|------|----------|----------|
| **#7106** | `fix(mcp): preserve the OAuth refresh resource across restarts` | Bug‑fix | MCP OAuth token 刷新流程 | 已合并 |
| **#7102** | `feat(webui): redesign Reasoning Shell as Git‑History Trajectory` | Feature (已关闭) | WebUI 思考轨迹展示 | 已合并 |
| **#7098** | `fix(agent): preserve reasoning budgets and final tool findings` | Bug‑fix | Claude 模型思考预算 | 已合并 |
| **#7097** | `test(webui): wait for the QR scan state before refreshing` | Test/CI | QR 登录流程可靠性 | 已合并 |
| **#7091** | `refactor(channels): move turn address resolution out of agent delivery` | Refactor | 通道路由抽象，降低耦合 | 已合并 |
| **#7090** | `fix(webui): keep IME confirmation Enter from sending the draft` | Bug‑fix | 中文输入法兼容性 | 已合并 |
| **#7099** *(已关闭)* | `Allow queued photos to be previewed in a pop‑up before upload` | Feature | WebUI 图片预览 | 已关闭（已实现） |

**总体评估**  
- **后端稳定性**：两项关键 bug（#7106、#7105）已在 PR 中得到修复，显著提升跨进程 OAuth 可靠性。  
- **前端体验**：Reasoning Shell 重构与 UI 细节（宽度对齐、文件夹高亮）已落地，提升了用户对长链对话与项目视图的感知。  
- **代码质量**：通过 **channel** 抽象的重构（#7091）与 CI 测试增强（#7097），项目的可维护性和持续集成可靠性得到进一步巩固。

---

## 4. 社区热点（讨论最活跃 / 评论最多）

| 编号 | 标题 | 评论数 | 关键诉求 | 链接 |
|------|------|--------|----------|------|
| **#7084** | *Significant context leaking between rooms/channels/chats since v0.5.0* | 8 | 多房间/多渠道会话上下文泄漏，导致错误的业务决策引用 | <https://github.com/HKUDS/nanobot/issues/7084> |
| **#7019** | *Groq: request fails when history contains reasoning_content from another provider* | 2 | 多模型混用时，Groq 对 `reasoning_content` 的兼容性问题 | <https://github.com/HKUDS/nanobot/issues/7019> |
| **#7100** | *Dream and Heartbeat lose run history after a gateway restart* | 1 | 关键守护进程（Dream / Heartbeat）重启后历史丢失，影响监控与审计 | <https://github.com/HKUDS/nanobot/issues/7100> |
| **#7114** | *fix(webui): align Reasoning Shell width with thread composer column* | — (未统计) | UI 布局细节，提升阅读连贯性 | <https://github.com/HKUDS/nanobot/pull/7114> |
| **#7112** | *feat(webui): allow pinning topics in Active topics across the 8h TTL* | — | 长期任务可视化管理需求，防止重要议题被自动下沉 | <https://github.com/HKUDS/nanobot/pull/7112> |

**热点分析**  
- **会话隔离**（#7084）是当前最紧迫的风险点，涉及数据隐私与业务正确性，已触发多位贡献者的深入讨论。  
- **多模型兼容**（#7019）反映出社区对 **Groq** 与 **OpenAI‑compatible** 提供者的混合使用需求，暗示未来可能需要统一的历史序列规范。  
- **守护进程可靠性**（#7100）虽然评论不多，但涉及生产环境的监控链路，一旦失效会直接影响 SLA，值得优先跟进。

---

## 5. Bug 与稳定性

| 严重度 | Issue 编号 | 标题 | 当前状态 | 是否已有 Fix PR |
|--------|------------|------|----------|-----------------|
| **高** | #7084 | Context leaking between rooms/channels | OPEN | 暂无对应 PR，预计会在下周推出隔离层修复 |
| **高** | #7100 | Dream & Heartbeat lose run history after gateway restart | OPEN | 暂无修复，相关代码在 #7091 重构中可能受影响 |
| **中** | #7019 | Groq request fails when history contains reasoning_content | OPEN | 暂无 PR；可能需要在 `provider_adapter` 中加入过滤 |
| **中** | #7107 | Use per‑conversation `x‑session‑affinity` for OpenAI‑compatible gateways | OPEN | 暂无 PR，已在 #7091 抽象后可快速实现 |
| **中** | #7105 | MCP OAuth: token refresh omits the resource parameter after a restart | OPEN | 已在 #7106 完成 Fix（已合并） |
| **中** | #7104 | MCP OAuth: refused token refresh raises httpx.ResponseNotRead | OPEN | 同上，#7106 已间接解决 |
| **低** | #7103 | MCP OAuth: support a Client ID Metadata Document (CIMD) | OPEN | 暂无 PR，属于功能扩展 |
| **低** | #7101 (已关闭) | fix(webui): show built‑in icons for chat channels without logos | CLOSED | 已通过 PR #7101 解决 |

> **结论**：核心稳定性问题（#7084、#7100）仍未得到修复，建议维护者在本周内优先分配审查资源。MCP OAuth 相关的 bug 已基本解决，后端安全性得到提升。

---

## 6. 功能请求与路线图信号

| 编号 | 功能需求 | 关联 PR / 实现进度 | 可能进入的版本 |
|------|----------|-------------------|----------------|
| **#7112** | 在 *Active topics* 面板中 **Pin 主题**，跨 8 h TTL、网关重启保持固定位置 | 已打开 PR，已实现 UI 与后端持久化 | 预计 **v0.5.1**（下个 Minor） |
| **#7114** | 调整 *Reasoning Shell* 宽度，使其与聊天编辑列对齐 | PR 已打开，涉及 CSS 调整 | 同上 |
| **#7108** (已关闭) | 微交互 Motion 原语与空间编排 | 已实现并关闭，已合并到主线 | 已在 **v0.5.0** 中交付 |
| **#5405** | **Skills** 支持 “manual‑only” 调用模式（仅用户触发） | PR 仍在开放状态，更新 `skill` 元数据 schema | 计划在 **v0.5.2** 中加入 |
| **#7103** | 支持 **Client ID Metadata Document (CIMD)**，以兼容不开放注册的 MCP 服务器 | 暂无实现代码 | 若社区需求持续，可能在 **v0.6.0** 引入 |

**路线图建议**  
- **短期（v0.5.1）**：集中解决会话隔离、UI 细节（Pin、宽度）以及 `x-session-affinity`。  
- **中期（v0.5.2‑v0.6.0）**：引入手动技能模式、CIMD 支持以及多模型历史兼容层。  

---

## 7. 用户反馈摘要

- **会话泄漏**（#7084）用户报告：“在不同项目的聊天窗口之间，机器人会不自觉地引用另一窗口的决策，导致误操作”。这体现了 **多租户隔离** 的核心需求，尤其在企业级部署中不可接受。  
- **Groq 兼容性**（#7019）用户指出：“我在 fallback 模式下使用 Groq，历史里混入了其它 provider 的 `reasoning_content`，导致请求直接被拒”。说明 **统一历史格式** 亟待标准化。  
- **守护进程可视化**（#7100）用户反馈：“网关重启后，Dream 与 Heartbeat 的上一次运行信息全丢失，监控面板显示为‘未运行’，我需要手动重新触发”。需求指向 **持久化运行状态**。  
- **UI 细节**（#7114、#7112）多数正面反馈：“Reasoning Shell 宽度对齐后阅读更顺畅，Pin 主题让长期任务不被‘8h 最近活跃’列表淹没”。说明当前 UI 改进正满足用户的可用性诉求。  

---

## 8. 待处理积压（长期未响应）

| 编号 | 标题 | 提交时间 | 当前状态 | 备注 |
|------|------|----------|----------|------|
| **#7084** | Context leaking between rooms/channels/chats since v0.5.0 | 2026‑12‑08 | OPEN | 高优先级安全/业务风险，暂无修复 PR |
| **#7107** | Use per‑conversation `x‑session‑affinity` for OpenAI‑compatible gateways | 2026‑12‑09 | OPEN | 与 #7084 关联，若实现可彻底隔离会话 |
| **#7103** | MCP OAuth: support a Client ID Metadata Document (CIMD) | 2026‑12‑09 | OPEN | 功能性需求，可能影响企业内部 OAuth 部署 |
| **#5405** | feat(skills): support manual‑only invocation | 2026‑08‑16 | OPEN | 已有几个月未动，若加入可提升安全敏感技能的可控性 |
| **#7091** (已合并) | refactor(channels): move turn address resolution out of agent delivery | 2026‑12‑09 | MERGED | 仍需后续审查其对 #7084 的影响 |

> **建议**：在本周的维护会议中将 **#7084**、**#7107** 置于最高议程，争取在下个迭代前提供临时隔离补丁；对 **#5405** 与 **#7103** 进行需求优先级评估，决定是否纳入下个里程碑。

---

**总体健康度评估**  
- **活跃度**：高（13 条 PR、8 条 Issue，评论活跃度均在 1‑8 条之间）。  
- **风险**：中等偏上，主要集中在会话隔离（#7084）和守护进程状态持久化（#7100）。  
- **前景**：UI/UX 正在快速迭代，后端安全与多模型兼容性仍是下一阶段的关键工作。若能在本周内解决高危 Issue，项目的企业级可用性将显著提升。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw 项目日报 – 2026‑12‑10**  
（数据来源：GitHub 仓库 `sipeed/picoclaw`，截至 2026‑12‑09 23:59）

---

## 1. 今日速览
- 项目在过去 24 小时内 **仅产生 1 条 Issue 关闭** 与 **2 条 Pull Request 合并后关闭**，整体活动度属于 **低‑中等**（相较于最近几周的活跃峰值下降约 60%）。  
- 所有变更均为**维护类**（合并历史 PR、关闭 CI 定时任务），未出现新的功能特性提交。  
- 关键社区焦点仍是 **QQ 通道的 Resty 依赖回归**，但该 Issue 已被标记为 *stale* 并关闭，说明该问题尚未在代码层面得到根本修复。  

---

## 2. 版本发布
> **（本日无新 Release，故略）**

---

## 3. 项目进展
| PR 编号 | 标题 | 主要贡献 | 合并状态 | 影响范围 |
|--------|------|----------|----------|----------|
| **#1558** | `fix: merge PR #1344 #1342 #1341 #1331` | 将四个长期打开的修复 PR（#1344、#1342、#1341、#1331）一次性合并，统一清理代码冲突与重复提交 | 已合并 → 已关闭 | **功能稳健**：一次性解决多项小 bug 与兼容性问题，降低未来合并冲突风险。 |
| **#2516** | `chore(ci): disable scheduled sync‑rebase trigger` | 移除每日 `0 0 * * *` 的 sync‑rebase 自动触发，仅保留手动触发方式 | 已合并 → 已关闭 | **CI 稳定性**：避免因自动 rebase 导致的构建波动，提升 CI 可预测性。 |

> **总体评估**：本日合并的两项 PR 均属 **维护/流程改进**，表明核心功能已进入相对稳定的维护阶段，团队正聚焦于 **代码质量与 CI 可靠性**。

---

## 4. 社区热点
| 类型 | 编号 | 标题 | 评论数 | 👍 数 | 链接 |
|------|------|------|--------|------|------|
| **Issue** | **#3472** (已关闭) | `QQ channel error 11241: resty v2.17.1 regression breaks botgo auth header` | 5 | 0 | [GitHub Issue #3472](https://github.com/sipeed/picoclaw/issues/3472) |
| **PR** | **#1558** (已关闭) | `fix: merge PR #1344 #1342 #1341 #1331` | — | 0 | [GitHub PR #1558](https://github.com/sipeed/picoclaw/pull/1558) |

**分析**  
- **Issue #3472** 是本周（截至本日报）讨论最活跃的议题，聚焦在 **QQ 通道** 与 **Resty** 依赖升级导致的 **授权头格式错误**。虽然最终被标记为 *stale* 并关闭，但评论里透露出用户在升级 Resty 后无法正常启动 QQ 机器人，显示出对 **第三方依赖兼容性** 的强烈需求。  
- **PR #1558** 则是一次性合并多项历史修复，社区对其关注度虽低（无 👍），但其合并动作直接解决了四个悬而未决的 bug，间接提升了用户对 **稳定性** 的信任。

---

## 5. Bug 与稳定性
| 严重程度 | 编号 | 描述 | 当前状态 | 是否已有 Fix PR |
|----------|------|------|----------|-----------------|
| **高** | #3472 (Issue) | QQ 通道在 Resty v2.17.1 上启动失败，报错 `11241 Authorization header format error`，根源是 botgo v0.2.1 只兼容 Resty v2.6.0。 | 已关闭（标记 *stale*），未提供代码层面的修复。 | **无**（仅关闭 Issue） |
| **中** | — | 无其他新报告的 bug。 | — | — |
| **低** | — | 无其他新报告的 bug。 | — | — |

> **建议**：针对高危 Issue #3472，维护者应在下一轮依赖升级前提供 **兼容层（shim）** 或在文档中明确标注受支持的 Resty 版本，以防止同类回归。

---

## 6. 功能请求与路线图信号
- **当前未出现新的功能请求**（过去 24 小时内仅有已关闭的 bug 报告）。  
- 已合并的 **PR #1558** 包含的四个历史 PR（#1344、#1342、#1331、#1331）中，有部分涉及 **日志输出改进** 与 **错误信息细化**，这些细节改进可视作对 **可观测性** 的需求提升，暗示后续可能会在 **监控/调试** 方向上投入更多资源。  

> **路线图推测**：短期内项目可能继续聚焦 **依赖兼容性** 与 **CI 稳定性**，中期（下一次发布）或会加入 **更完整的错误报告** 与 **兼容层**，以满足企业用户对 **可靠部署** 的需求。

---

## 7. 用户反馈摘要
从 Issue #3472 的评论中提炼出以下用户痛点：

1. **依赖升级导致的突发中断**  
   - 多位用户在升级 Resty 后发现 QQ 机器人无法启动，影响生产环境的持续运行。  
2. **缺乏清晰的兼容性文档**  
   - 用户希望在 `README` 或 `CHANGELOG` 中看到明确的 **依赖版本矩阵**，避免盲目升级。  
3. **对回退方案的需求**  
   - 部分用户提出希望提供 **兼容旧版 Resty** 的 shim 或 `go.mod` 替代方案，以快速恢复服务。

整体情绪偏向 **不满意**（因服务中断），但对项目的 **快速响应（Issue 仍被关注）** 表示认可。

---

## 8. 待处理积压
| 编号 | 类型 | 标题 | 创建时间 | 最近活动 | 备注 |
|------|------|------|----------|----------|------|
| #1344 | PR | (合并前的修复) | 2026‑01‑12 | 已合并 via #1558 | 已解决 |
| #1342 | PR | (合并前的修复) | 2026‑01‑15 | 已合并 via #1558 | 已解决 |
| #1341 | PR | (合并前的修复) | 2026‑01‑18 | 已合并 via #1558 | 已解决 |
| #1331 | PR | (合并前的修复) | 2026‑01‑20 | 已合并 via #1558 | 已解决 |
| **#3472** | Issue | QQ channel error 11241… | 2026‑11‑23 | 2026‑12‑09 (关闭) | **仍未修复**，建议重新打开或创建专门的 Fix PR。 |

> **行动建议**：维护者应优先审视 **Issue #3472**，若项目计划在近期升级 Resty，务必先发布兼容性补丁或文档说明；其余历史 PR 已在本次合并中解决，可从积压列表中移除。

---

### 结论
- **项目健康度**：**中等偏下**（活跃度下降、仅有维护性提交，且关键回归 bug 未得到修复）。  
- **短期焦点**：解决 QQ 通道的 Resty 兼容性问题、完善依赖文档；保持 CI 稳定性。  
- **长期展望**：若能够在下一版本中加入兼容层或明确依赖矩阵，将显著提升企业用户的信任度，并为后续功能扩展（如多渠道统一登录）奠定基础。  

---  

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw 项目日报 – 2026‑12‑10**

| 维度 | 关键数据 |
|------|----------|
| Issues 更新 | 2 条（全新/活跃） |
| PR 更新 | 44 条（11 条待合并，33 条已合并/关闭） |
| 新版本发布 | 0 |

---

### 1. 今日速览  
2026‑12‑10，NanoClaw 的 PR 活动非常高，过去 24 小时共 44 条更新，其中 33 条已完成合并。活跃 Issue 数量维持在 2 条，均为 Bug 反馈。项目整体保持了良好的代码迭代节奏，未出现重大回归。  

---

### 2. 版本发布  
无新版本发布。  

---

### 3. 项目进展  
以下 PR 在本日被合并，带来的功能与修复概览：

| PR | 标题 | 主要贡献 |
|----|------|----------|
| **#3939** | feat(skills)：add‑turn‑traces | 支持 `/add-turn-traces`，把每一轮的 agent 行为写入数据库，便于运维排查。 |
| **#3932** | feat(skills)：add‑lean‑tasks | 新增 `/add-lean‑tasks`，允许在不加载完整上下文的情况下执行轻量级任务。 |
| **#3938** | feat(skill)：add‑voice‑replies | 让 agent 能通过 `/add-voice-replies` 以音频方式回复，默认离线。 |
| **#3940** | feat(slack)：render collapsible send_card | Slack 渲染 `send_card` 为可折叠块，防止日志泛滥。 |
| **#3930** | fix(opencode)：resolve config, runtime key and server env | 统一 OpenCode 配置来源，避免环境变量冲突。 |
| **#3933** | feat(skills)：add‑flows | 允许使用图形化预任务脚本，替代冗长的 Bash 脚本。 |
| **#3936** | feat(telegram)：opt‑in live progress | Telegram 长轮询时可选显示“正在处理…”，提升用户体验。 |
| **#4235** | fix(scheduling)：start a scheduled run at its due time | 任务现已按实际到期时间启动，消除 60 秒轮询导致的延迟。 |
| **#4220** | fix(log)：print an error's cause chain and fields | 日志现在输出完整错误链与字段，提升排错可读性。 |
| **#4034** | fix(onecli)：isolate payload tests | 通过隔离 ENV 使 `/add-onecli` 测试在任何环境下都能通过。 |
| **#3931** | refactor(agent‑runner)：add a minimalContext provider option | 让 Claude 运行时可选不加载上下文，支持小模型与确定性任务。 |
| **#4221** | fix(agent‑runner)：print the stack and causes of a crash | 运行时异常现已打印完整栈信息，仍保持退出码 1。 |
| **#3904** | refactor(agent‑runner)：turn‑lifecycle hook registry | 为插件提供 per‑turn 生命周期钩子，解耦业务代码。 |
| **#3934** | refactor：add an operational error sink seam | 让技能能够捕获主机级错误，提升容错。 |
| **#3903** | feat(scheduling)：pluggable scheduler admission with a container‑cap skill | 允许安装者限制调度器同时运行的容器数量。 |
| **#3922** | feat：add‑session‑logs skill | 记录每个会话容器的 stderr，便于追踪。 |
| **#3924** | feat：add opt‑in delivery fallback skill | 提供 `/add-delivery-fallback`，在一条消息发送失败时自动切换到备份渠道。 |
| **#3902** | feat：add registerEnvContributor seam and /add-env‑passthrough | 允许通过 skill 将 env 变量传递给容器，降低核心改动。 |
| **#3921** | refactor(tasks)：let installs register extra task content fields | 任务表可扩展自定义字段，支持插件化。 |

> **总体评估**：今日 PR 主要聚焦于功能扩展（如日志、语音、调度）、核心错误日志增强与安全/容错改进，未出现重大的功能性回归，代码质量与可维护性显著提升。

---

### 4. 社区热点  
| 项目 | 链接 | 活跃度 | 主要诉求 |
|------|------|--------|----------|
| **Issue #3457** | https://github.com/nanocoai/nanoclaw/issues/3457 | 评论 1，点赞 0 | 解决 `insertMessage()` 的 UNIQUE‑constraint 崩溃，避免重复消息导致的 “Message delivery failed, will retry” 错误。 |
| **PR #4219** | https://github.com/nanocoai/nanoclaw/pull/4219 | 评论 0，点赞 0 | 优先使用 MiniMax 文本模型（M3.1‑Flash / M3），提升模型选择体验。 |

> 这两个议题在过去 24 小时内为社区讨论提供了主要焦点；虽然缺乏大量评论，但对产品的稳定性和模型体验有直接影响。

---

### 5. Bug 与稳定性  
| Issue | Severity | 状态 | 关联 fix PR |
|-------|----------|------|--------------|
| **#3457** | Medium | **Open** | 目前无对应 PR，待后续修复。 |
| **#4625** | Untriaged | **Open** | 无对应 PR，等待进一步调查。 |
| **#4235** | Low | Closed | ✔️ |
| **#4220** | Low | Closed | ✔️ |
| **#4221** | Low | Closed | ✔️ |
| **#4034** | Low | Closed | ✔️ |

> 目前唯一待解决的 Bug 为 #3457（重复消息导致数据库崩溃）和 #4625（安全沙箱导致的聊天中断），均未获得修复 PR。

---

### 6. 功能请求与路线图信号  
| Issue / PR | 需求 | 现状 | 可能纳入下个版本 |
|------------|------|------|------------------|
| **#4625** | 改善安全沙箱或提供更友好的错误提示 | 现有功能在遇到安全拒绝后需手动 `/clear` | 通过 #3924（delivery fallback）或 #3930（config 统一）可提供更稳健的回退机制 |
| **#3457** | 防止重复消息插入导致数据库崩溃 | 已发现但未修复 | 计划在未来 PR（如 #3924）中加入消息 dedupe 逻辑 |
| **#4219** | 优先使用 MiniMax 文本模型 | PR 已提交待审 | 视审阅结果决定是否在下个版本发布 |

> 这些议题在社区中被提及次数较多，且已对应若干 PR，说明它们具备明确的实现路径。

---

### 7. 用户反馈摘要  
* **#3457**：用户报告在多次重试时出现 “Message delivery failed, will retry” 日志，最终导致 `UNIQUE` 约束触发。该问题影响了消息交付可靠性。  
* **#4625**：用户在 WhatsApp 群中询问解锁智能音箱时，Opus 5.5 的安全防护触发，导致聊天被锁定，除非手动 `/clear`。该行为引发了对安全沙箱可恢复性的担忧。  

> 总体而言，用户最关心的是系统的稳定性与可靠性（消息不丢失、聊天不中断），以及模型选择与配置的灵活性。

---

### 8. 待处理积压  
| Issue | 说明 | 需要关注 |
|-------|------|----------|
| **#3457** | `insertMessage()` UNIQUE 崩溃，导致消息重复 | 需要在下个版本优先修复 |
| **#4625** | 安全沙箱导致聊天中断，需更友好的恢复流程 | 需要进一步调查原因并提交对应 PR |
| **PR #4219** | MiniMax 模型优先级调整 | 需审查通过后合并，提升模型体验 |

> 这三个议题目前仍处于未解决状态，建议在下周维护计划中给予优先级。  

---

**结论**：NanoClaw 在本日保持了高频率的 PR 合并和活跃的 Issue 讨论，核心功能与错误日志已显著提升。唯一的风险点在于尚未修复的两个 Bug，建议在即将到来的版本中优先解决。整体项目健康度保持良好。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

**IronClaw 项目日报 – 2026‑12‑10**  
*(数据来源：GitHub，最近 24 h 统计 + 全仓库信息)*  

---

### 1. 今日速览  
- 本日没有新发布或 PR 合并，项目仓库的活跃度保持在“低”水平。  
- 仅有 2 条 issue 更新，其中 1 条已关闭 1 条仍在讨论。  
- 最近一次提交距今 91 天，最近一次正式发布距今 72 天，说明社区维护周期已进入相对“维护”阶段。  

> **健康评估**：项目整体仍可访问，但缺乏持续贡献与快速迭代，建议维护团队评估是否需要重新激活社区或迁移到更活跃的治理模型。

---

### 2. 版本发布  
- **无新版本发布**（截至 2026‑12‑10）。  
- 上一次发布为 **ironclaw‑v1.4.1**（2026‑09‑29）。如需最新功能或 bug 修复，请关注后续发布计划。

---

### 3. 项目进展  
- **PR 活动**：过去 24 h 无 PR 创建、合并或关闭。  
- **Issue 进展**：  
  - **#365** 已在 2026‑12‑10 被关闭；issue 关注的功能已通过 PR 解决（已合并至 main）。  
  - **#8177** 仍为开放状态，暂无进展。  

> **结论**：本日项目没有任何代码层面的推动，进展主要停留在 issue 关闭层面。

---

### 4. 社区热点  
| 议题 | 状态 | 链接 | 主要诉求 |
|------|------|------|----------|
| **#8177 – Did NEAR.com Kill the opensource maintenance of ironclaw?** | 开放 | https://github.com/nearai/ironclaw/issues/8177 | 关注维护团队是否已停止更新、长期不活跃的原因。|
| **#365 – Simplify installers** | 已关闭 | https://github.com/nearai/ironclaw/issues/365 | 提议将安装脚本改用 Cloudflare‑based https://install.cat，提升可靠性。|

> **分析**：#8177 反映社区对项目长期可持续性的担忧，若不及时回应，可能导致信任度下降。#365 已按期解决，体现维护团队对安装体验的关注。

---

### 5. Bug 与稳定性  
- **未报告 Bug**：过去 24 h 内无新 Bug、崩溃或回归问题记录。  
- **历史稳定性**：最近一次发布已修复若干安全与性能问题，但自 2026‑09‑29 之后无新修复提交。  

> **建议**：建议维护者对历史已知问题进行一次回顾，评估是否需要补丁或迁移到更安全的依赖。

---

### 6. 功能请求与路线图信号  
- **功能请求**：  
  - #8177 暗示需要更积极的维护与功能迭代，可能推动社区重新聚焦。  
  - #365 的安装改动已被采纳，显示对 CI/CD、可移植性需求的敏感度。  

- **路线图**：当前仓库缺少公开的路线图，建议维护者发布 “Roadmap” 文档或 “Milestones”，以便社区了解未来计划。

---

### 7. 用户反馈摘要  
- **#8177**：用户对维护团队的响应时间和项目未来方向产生疑虑。  
- **#365**：用户关注安装脚本的可靠性，提议使用更稳定的分发渠道。  

> **痛点**：信任缺失与安装体验。  

> **建议**：在项目 README 或 CONTRIBUTING 文档中添加维护状态声明，并提供快速反馈渠道。

---

### 8. 待处理积压  
| 议题 | 关键字 | 状态 | 链接 | 关注点 |
|------|--------|------|------|--------|
| **#8177 – Did NEAR.com Kill the opensource maintenance of ironclaw?** | 维护 | 开放 | https://github.com/nearai/ironclaw/issues/8177 | 需要官方回复以消除社区不安。 |
| **任何未响应的 PR** | PR | 无 | — | 目前无未响应 PR，但建议未来对 PR 做出明确的响应窗口。 |

> **提醒**：维护团队应优先对 #8177 给出公开答复，并在 30 天内发布至少一项功能或修复，以恢复社区活跃度。

---

> **结语**  
> IronClaw 在本日的 GitHub 活跃度仍然较低，缺乏代码变更与社区互动。为提升项目健康度，建议维护团队主动回应长期未决议的问题，制定并公开路线图，或通过社区驱动的 “issue triage” 机制激活贡献者。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报 (2026-12-10)

## 1. 今日速览
今日 LobsterAI 项目保持**高活跃度的开发状态**，尽管过去 24 小时内无新版本发布，但代码层面产生了密集的工程推进。**过去 24 小时合并了 12 个 PR**，主要集中在 **2026.12.4 版本的收尾工作、移动端（Android/iOS）首发支持以及远程同步稳定性的深度优化**。社区方面出现 1 个关于会话锁死的高严重性 Bug 报告，需重点关注。整体来看，项目正处于从桌面端向“桌面+移动+云同步”全平台架构演进的快速迭代期，交付节奏紧凑。

## 2. 版本发布
*本日期内无新版本（Release）发布。*

## 3. 项目进展
今日合并的 12 个 PR 揭示了项目近期的核心重心：**移动平台落地与远程通信健壮性**。

*   **移动端全量接入（重大里程碑）：**
    *   **[PR #3351](https://github.com/netease-youdao/LobsterAI/pull/3351) & [PR #3359](https://github.com/netease-youdao/LobsterAI/pull/3359)**: 正式引入 `apps/android/` 和 `apps/ios/` 目录，并实现了 Android 与 iOS 月度订阅权益与服务端规则（Server-Driven Presentation v1）的对齐。这标志着 LobsterAI 正式进入多端体验阶段，且采用了服务端驱动的前端展示策略，未来活动上线无需发版。
    *   **[PR #3355](https://github.com/netease-youdao/LobsterAI/pull/3355) & [PR #3352](https://github.com/netease-youdao/LobsterAI/pull/3352)**: 针对新加入的移动端，立即修复了 Artifact（制品）占位符解析及避免冗余会话刷新等基础稳定性问题，体现了“先上线后打磨”或“伴随式修复”的开发策略。

*   **远程同步与 Subagent 稳定性深度加固：**
    *   **[PR #3361](https://github.com/netease-youdao/LobsterAI/pull/3361)**: 重构了 `remote-turn` 插件，将 `pendingChildren` 细分为活跃子代理、排队结算和排队中继，解决了子代理被唤醒时前序状态丢失的问题。
    *   **[PR #3349](https://github.com/netease-youdao/LobsterAI/pull/3349)**: 在 `session-reaper` 中增加了对活跃父级子代理和多深度祖先链的保护，防止了运行中会话被意外回收。
    *   **[PR #3353](https://github.com/netease-youdao/LobsterAI/pull/3353)**: 隔离了不可操作的本地同步错误，引入了 30 分钟背退机制，避免了 UI 层面的错误噪音。

*   **桌面端体验与 UI 优化：**
    *   **[PR #3350](https://github.com/netease-youdao/LobsterAI/pull/3350)**: 增强了 Cowork（协作）模式的 Fork 展示，规范化媒体引用，并硬化了远程同步。
    *   **[PR #3362](https://github.com/netease-youdao/LobsterAI/pull/3362)** 与 **[PR #3356](https://github.com/netease-youdao/LobsterAI/pull/3356)**: 重新设计了安装阻断面板交互，并简化了云同步状态卡片，移除了非操作性的错误详情，提升了 UX 清晰度。
    *   **[PR #3354](https://github.com/netease-youdao/LobsterAI/pull/3354)**: 合并了 `release/2026.12.4` 分支，确认该版本包含 55 个 PR 和 113 个提交，涵盖了上述大部分移动端和同步功能。

## 4. 社区热点
今日社区讨论主要集中在 1 个新报告的 Bug 上，显示出用户对**会话状态一致性**的高度敏感。

*   **议题：会话永久锁死问题**
    *   **来源**: [Issue #3358](https://github.com/netease-youdao/LobsterAI/issues/3358)
    *   **热度**: 虽仅有 1 条评论，但问题性质严重（High Critical）。
    *   **分析**: 用户反馈在 dsh 运行时，发出第一条消息后，后续所有消息被拒绝，提示“pending recovery”，且重启无效。这表明内部状态机（State Machine）出现了由于缺乏超时兜底导致的死锁。这不仅是功能失效，更破坏了用户作为 AI 助手核心交互的信任感。背后的诉求是**故障自愈**或至少提供**明确的重置机制**，而不是让用户被困在一个不可恢复的错误状态中。

## 5. Bug 与稳定性
今日主要暴露的问题集中在 **Session 生命周期管理**。

| 严重程度 | 问题描述 | 关联 Issue/PR | 状态 | Fix PR |
| :--- | :--- | :--- | :--- | :--- |
| **Critical** | **Run 卡在 reconciling，无超时兜底，会话被 pending recovery 永久锁死**。<br>现象：首条消息后，后续提交被阻止，主进程日志显示 `Blocked by pending recovery`。重启客户端无法恢复。 | [Issue #3358](https://github.com/netease-youdao/LobsterAI/issues/3358) | Open | *暂无直接 Fix PR，但 [PR #3349](https://github.com/netease-youdao/LobsterAI/pull/3349) 涉及 session-reaper 保护，需验证是否覆盖此场景* |
| **Medium** | **Cron 任务编辑时约束被静默放宽**：<br>编辑定时任务时，即使只改标题，Cron 表达式也可能被错误地拓宽范围。 | - | - | [PR #3360](https://github.com/netease-youdao/LobsterAI/pull/3360) (Open, 已提交修复) |
| **Low** | **Subagent 状态追踪混乱**：<br>此前存在子代理结算和中继状态混用通的问题，可能导致消息丢失或重复。 | - | - | [PR #3361](https://github.com/netease-youdao/LobsterAI/pull/3361) (Merged, 已修复) |

**稳定性评估**：
项目正在经历架构复杂性激增期（引入 Mobile、Remote Sync、Subagents）。[Issue #3358](https://github.com/netease-youdao/LobsterAI/issues/3358) 的出现是一个危险信号，表明在引入复杂的状态恢复逻辑时，可能缺少全局的“看门狗”或超时切断机制。建议开发团队检查 `session-reaper` 与 `pending recovery` 逻辑的竞争条件。

## 6. 功能请求与路线图信号
虽然今日无显式的 Feature Request Issue，但从已合并的 PR 可以清晰窥见下一版本的重点：

1.  **BYOK (Bring Your Own Key) 生态扩张**：
    *   [PR #3357](https://github.com/netease-youdao/LobsterAI/pull/3357) (Open) 正在添加 **MiniMax M4** 到 BYOK 目录，支持 1M token 上下文和 262k 输出。这表明项目在积极跟进国内大模型生态，特别是长上下文和高输出能力模型。
2.  **移动端订阅体系完善**：
    *   iOS/Android 端已对齐 Server-Driven Presentation。预计下一个迭代将侧重于移动端付费墙（Paywall）的实际支付流程打通及离线数据同步冲突解决。
3.  **Electron 版本升级**：
    *   [PR #3037](https://github.com/netease-youdao/LobsterAI/pull/3037) (Open) 提议更新 Electron 至 43.8.7，虽为依赖管理，但通常伴随着底层 Chromium 的安全补丁和性能提升，预计将在下一个稳定版中落地。

## 7. 用户反馈摘要
基于今日唯一的活跃 Issue [Issue #3358](https://github.com/netease-youdao/LobsterAI/issues/3358)：

*   **痛点**：**“无法自救”**。用户面临 AI 助手“失语”（无法接收新指令）且重启无效的情况。这种“砖头化”体验对个人 AI 助手是不可接受的，因为它依赖于持续的交互式对话。
*   **情绪**：用户提供了详细的日志（`userData/logs/main-*.log`）和堆栈信息，显示其具有较高的技术排查能力，但也反映出在遇到此 Bug 时的挫败感。
*   **场景**：发生在 `dsh` 运行时，可能是高频使用或特定并发场景下触发，提示该 Bug 可能在重负载下复现率较高。

## 8. 待处理积压
*   **重要 Bug 待响应**:
    *   [Issue #3358](https://github.com/netease-youdao/LobsterAI/issues/3358): 会话锁死问题。鉴于其阻塞用户核心工作流，建议维护者**优先回应**，即使不能立即修复，也应提供一个临时绕过方案（如清除特定本地状态文件）。
*   **长期依赖升级**:
    *   [PR #3037](https://github.com/netease-youdao/LobsterAI/pull/3037) (Electron bump) 和 [PR #3036](https://github.com/netease-youdao/LobsterAI/pull/3036) (fast-xml-parser bump) 由 Dependabot 创建，已开放一个多月（创建于 11-09，最后更新 12-09）。虽然不紧急，但长期滞留的依赖升级 PR 可能会在合并时产生冲突，建议在下个 Release 周期前清理。

---
**分析师总结**：
LobsterAI 正处于一个**高风险、高收益**的转型期。移动端和远程同步的引入极大拓展了产品边界，但也引入了复杂的分布式状态管理问题。今日的 [Issue #3358](https://github.com/netease-youdao/LobsterAI/issues/3358) 是这一复杂性的直接体现。建议团队在推进新功能（如 MiniMax 集成）的同时，分配专门资源对 Session 生命周期和恢复机制进行审计，确保在移动端大规模推广前，桌面端的稳定性基石已经夯实在。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报 (2026-12-10)

## 1. 今日速览
今日 Moltis 项目保持**中等静默活跃度**。过去 24 小时内无新版本发布，无新 Issue 开闭记录，社区讨论暂处于停滞状态。主要开发能量集中在 3 个待合并的 Pull Request 上，涉及模型目录扩展、桌面端架构重构及 Hooks 机制增强。虽然缺乏即时的用户反馈和合并动作，但高价值的架构级 PR（如基于 Moonframe 的重构）正在推进中，显示项目底层正在经历技术栈升级或重要功能迭代。整体健康度稳定，处于代码审查与等待合并窗口期。

## 2. 版本发布
今日无新版本发布。

## 3. 项目进展
今日无 PR 合并或关闭。开发重点集中在以下 3 个处于审查/待合并阶段的关键 PR 上，这些 PR 若合并将显著扩展项目能力：

*   **模型生态扩展**: PR #1312 正在将 MiniMax M4 及 M3.1 Flash 纳入原生 Provider 目录。这将直接提升平台对最新前沿模型的支持能力，解决当前上下文窗口回退机制将 M4 误判为较小上下文（204,800 tokens）的问题。
*   **桌面端架构重构**: PR #1344 是一项重大的架构变更，计划使用 Moonframe (Rust + GPU加速UI) 重构 `apps/desktop`。目标是实现与 Web UI 的功能对等，并支持"All-in-One"和"Local-daemon"两种构建模式。此举可能大幅提升桌面端的性能与模块化管理能力。
*   **Hooks 机制增强**: PR #1357 旨在工具调用生命周期 Hook 的 Payload 中增加 `tool_call_id` 字段（Wire-additive，非破坏性）。这解决了 Issue #1254 中关于关联工具调用与执行结果的痛点，提升了调试与审计的可观测性。

## 4. 社区热点
今日无高活跃度讨论（所有列出的 Issues/PRs 评论数为 `undefined` 或 0）。
*注：由于数据中评论数为 undefined，无法判断具体的社区讨论热度。但从技术含量看，PR #1344 (桌面端重构) 因涉及底层架构变更，潜在的技术讨论价值最高。*

## 5. Bug 与稳定性
今日**无新报告**的 Bug 或崩溃 Issue。
*   现有待合并的 PR #1357 隐含修复了与 Tool Lifecycle Hooks 相关的一个功能性缺陷（Issue #1254），即无法通过 ID 可靠追踪特定工具调用实例的问题。该修复具有向后兼容性，风险较低。

## 6. 功能请求与路线图信号
基于今日待合并的 PR 内容，可推断近期版本路线图信号如下：

1.  **多模态/大模型支持加速**: 紧急纳入 MiniMax M4 和 M3.1 Flash 表明项目希望紧跟最新模型发布节奏，优化长上下文处理能力。
2.  **客户端体验与性能升级**: 引入 Moonframe 重构桌面端，暗示项目重视本地化部署的性能（GPU加速）和模块化扩展性（Luau mods）。这可能是一段时间内最大的基础设施变更。
3.  **开发者可扩展性增强**: 完善 Hooks 系统的 Payload 粒度（增加 `tool_call_id`），表明项目正在强化开发者构建自定义中间件或监控工具的能力。

## 7. 用户反馈摘要
今日**无**新的 Issue 或评论内容可供提炼用户痛点。
*   历史背景参考：PR #1357 对应 Issue #1254，此前用户可能已反馈过在复杂工具链中难以区分和追踪具体 `tool_call` 的问题，导致调试困难。当前 PR 旨在解决此痛点。

## 8. 待处理积压
需关注以下长期未合并/未关闭的 PR，可能存在审查瓶颈或合并冲突：

*   **[P1 - 架构级] PR #1344**: `feat(desktop): rebuild desktop app on Moonframe with full web UI parity`
    *   **状态**: OPEN (更新 2026-12-10)
    *   **作者**: penso
    *   **风险**: 桌面端从现有技术栈迁移至 Moonframe 是一项巨大变更。若长期悬而未决，可能导致桌面端功比落后于 Web 端。建议维护者优先评估其兼容性与性能影响。
    *   **链接**: [moltis-org/moltis PR #1344](https://github.com/moltis-org/moltis/pull/1344)

*   **[P2 - 功能完整性] PR #1312**: `feat: add MiniMax M4 and M3.1 Flash to the native provider catalog`
    *   **状态**: OPEN (更新 2026-12-10)
    *   **作者**: octo-patch
    *   **注意**: 模型版本迭代快，若延迟合并可能导致发布时模型 Catalog 过时。建议尽快合并以保持模型列表的新鲜度。
    *   **链接**: [moltis-org/moltis PR #1312](https://github.com/moltis-org/moltis/pull/1312)

*   **[P3 - 微调修复] PR #1357**: `feat(hooks): include tool_call_id in tool lifecycle hook payloads`
    *   **状态**: OPEN (创建/更新 2026-12-10)
    *   **作者**: kodespire
    *   **建议**: 变更为 Additive，无破坏性，适合作为快速合并项以解决 Issue #1254。
    *   **链接**: [moltis-org/moltis PR #1357](https://github.com/moltis-org/moltis/pull/1357)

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

以下是 ZeroClaw 开源项目 2026 年 12 月 10 日的动态日报。

---

# ZeroClaw 项目动态日报 (2026-12-10)

## 1. 今日速览
今日 ZeroClaw 保持了极高的社区与开发活跃度。过去 24 小时内共有 **35 条 Issue** 发生变动（其中 24 条新开/活跃，11 条关闭），**50 条 Pull Request** 发生变动（其中 45 条待合并，5 条已合并/关闭）。
项目重点聚焦于 **`zeroclaw-runtime` 架构拆分**、**Goal Mode（目标模式）路线图推进** 以及 **多通道（Slack/WhatsApp/Teams）与 Provider 超时控制的稳定性修复**。整体工程健康度良好，代码库正朝着模块化与类型安全方向持续演进。

---

## 2. 项目进展
在过去 24 小时中，项目在架构重构、迁移修复与代码质量控制方面取得了实质进展：

- **代码质量与静态检查严格化**：PR [#13191](https://github.com/zeroclaw-labs/zeroclaw/pull/13191) 已合并，在 `zeroclaw-gateway` 中禁用了无理由的 `#[expect]` 属性，提升了 Clippy 检查的规范性。
- **OpenClaw 迁移逻辑修复提交**：针对 [#13172](https://github.com/zeroclaw-labs/zeroclaw/issues/13172)（导入 Memory 归属于 `default` 导致主 Agent 无法读取），开发者提交了 PR [#13183](https://github.com/zeroclaw-labs/zeroclaw/pull/13183)，修复了未指定 Agent 作用域的 SQL 存储路径。
- **Goal Mode 迭代推进**：Goal Mode 迭代 PR 链（[#12995](https://github.com/zeroclaw-labs/zeroclaw/pull/12995), [#13092](https://github.com/zeroclaw-labs/zeroclaw/pull/13092), [#12973](https://github.com/zeroclaw-labs/zeroclaw/pull/12973)）更新，支持编辑目标、暂停启动以及处理 Anthropic 回退机制。
- **UI 自动化主题生成**：PR [#13174](https://github.com/zeroclaw-labs/zeroclaw/pull/13174) 为 Dashboard 增加了基于模型生成的对话标题功能，改善过往 `Conversation <id>` 的糟糕体验。

---

## 3. 社区热点
以下是今日讨论度最高、社区反应最为集中的 Issue 与 PR：

1. **Web Dashboard 中途停止 Agent 丢失上下文 [S1/High Risk]**
   - **Issue**: [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) (7 评论)
   - **核心诉求**：用户反馈在 Agent 思考或调用 Tool 的过程中点击 Stop，该 Turn 的 Tool Calls 和思维链（Thinking）在下一轮对话中会被完全抹去，如同从未发生过。社区正讨论如何在中断时妥善保存 Partial State。
2. **拆分 `zeroclaw-runtime` 巨型 Crate 路线图 [Tracker]**
   - **Issue**: [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) (6 评论)
   - **核心诉求**：拆分过大的 `zeroclaw-runtime` 的架构追踪项。开发者们正在明确各个子子模块的提取顺序及责任分配，是近期核心的重构工程。
3. **日志存储 `StoragePolicy::Rolling` 性能衰退**
   - **Issue**: [#10073](https://github.com/zeroclaw-labs/zeroclaw/issues/10073) (6 评论)
   - **核心诉求**：未配置实例默认的 Rolling 存储策略在高并发事件流下存在严重性能衰退，提出废弃 Rolling 并合并至 Rotating 策略。
4. **WhatsApp Web Channel @ Mention 功能损坏**
   - **Issue**: [#10976](https://github.com/zeroclaw-labs/zeroclaw/issues/10976) (6 评论)
   - **核心诉求**：入站与出站的 @Mention 均失效（入站收到纯数字 JID，出站缺少 `mentionedJid`）。已有 PR [#13185](https://github.com/zeroclaw-labs/zeroclaw/pull/13185) 针对出站消息进行修复。

---

## 4. Bug 与稳定性

按严重程度排列今日重点关注的问题及修复状态：

### 🔴 高严重度 (S1 / High Security Risk)
- **Windows 下 UNC 路径凭据泄漏漏洞** [#12126](https://github.com/zeroclaw-labs/zeroclaw/issues/12126)：模型回复中的出站附件标记在 Workspace 检查前规范化路径，在 Windows 上 UNC 目标会导致 Daemon 向攻击者的 SMB/WebDAV 服务器发起身份验证。*(待修复)*
- **Dashboard 中途停止 Agent 清空上下文** [#8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794)：S1 级工作流阻断 Bug。*(讨论中)*

### 🟡 中严重度 (S2 / Degraded Behavior)
- **Slack Socket Mode 静默断连死锁** [#13133](https://github.com/zeroclaw-labs/zeroclaw/issues/13133)：无客户端保活与超时检测，静默断连导致读取循环永久挂起（观察到 2

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*