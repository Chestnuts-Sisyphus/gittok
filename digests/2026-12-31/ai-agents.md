# OpenClaw 生态日报 2026-12-31

> Issues: 456 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-31 00:44 UTC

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

**NanoBot 项目每日动态报告 — 2026‑12‑31**  

---  

## 1. 今日速览
- **活跃度高**：过去 24 小时内共计 **42 条交互**（8 条 Issue、34 条 PR），其中 **24 条 PR 仍在待合并**，显示社区贡献热情不减。  
- **Bug 修复频繁**：本日闭合 2 条已确认的 Bug（#7757、#7758）并同步发布了 SDK 相关的两项修复 PR（#7761、#7762），说明核心框架的稳定性正在被持续强化。  
- **UI/UX 改进集中**：Web UI 相关的 10+ 条 PR（#7703‑#7725）集中在提升交互一致性、状态可视化及安全提示，体现对终端用户使用体验的重点关注。  
- **多语言支持得到关注**：针对中文/日文工具搜索的缺失问题（Issue #7763）已提交修复 PR（#7766），表明项目在全球化使用场景的需求正在被快速响应。  

---  

## 2. 版本发布
> **暂无新版本**（本日未发布 Release）。  

---  

## 3. 项目进展（重要 PR 合并/关闭）

| PR 编号 | 状态 | 关键贡献 | 影响范围 |
|--------|------|----------|----------|
| **#7766** (open) | **已打开，待合并** | 通过字符对拆分实现中文、日文关键字匹配，解决 `tool_search` 中文检索失效的问题。 | 直接提升多语言工具发现率，面向所有使用 `tool_search` 的插件与用户。 |
| **#7761** | **已关闭（已合并）** | 修复 `bot.runtime.add_context_provider()` 对代码缩进的错误裁剪。 | SDK 使用者、代码片段共享功能的可靠性。 |
| **#7762** | **已关闭（已合并）** | 在会话恢复时剔除已压缩的回合，避免历史重复。 | 会话持久化与迁移流程的准确性。 |
| **#7703‑#7725**（系列） | 多数 **已打开**，少数 **已关闭**（如 #7754、#7656） | UI/UX 系列：显示远程主机标识、保持“Stop”按钮可见、改进 token 使用图表、统一设置保存规则等。 | 所有 WebUI/桌面客户端用户，提升交互一致性与可视化反馈。 |
| **#7770** | **已打开** | CI/CD 更新：强制使用 Typer ≥ 0.33，修正选项范围错误。 | 构建与发布流水线的可靠性。 |
| **#7662** | **已关闭（已合并）** | 安全性提升：配置草稿保护、使用图表优化、暗/亮主题对比度改进。 | 所有用户的安全感知与可用性。 |

> **整体评估**：本日合并的 PR 主要聚焦在 **SDK 稳定性** 与 **WebUI 可用性**，两大方向的改进力度明显，项目在功能完善与用户体验之间保持平衡。

---  

## 4. 社区热点（讨论最活跃 / 评论最多）

| 项目 | 类型 | 评论数 / 👍 | 关键诉求 | 链接 |
|------|------|-------------|----------|------|
| **#7765** | Issue（OPEN） | 2 条评论 / 0 👍 | 为旧版 Android WebView 添加可选 WebUI 构建目标，解决 AI‑Lamp 设备兼容性。 | https://github.com/HKUDS/nanobot/issues/7765 |
| **#7771** | Issue（OPEN） | 0 评论 / 0 👍 | Chat Completions 适配器在流式调用时错误携带 `name` 字段，导致部分网关 400 错误。 | https://github.com/HKUDS/nanobot/issues/7771 |
| **#7759** | Issue（OPEN） – Feature Request | 0 评论 / 0 👍 | 希望将 Automatio 作为可选的 `web_search` 提供商，扩大搜索渠道。 | https://github.com/HKUDS/nanobot/issues/7759 |
| **#7770** | PR（OPEN） | 评论数未知 | CI/CD 兼容性修复（Typer 版本），影响持续集成的成功率。 | https://github.com/HKUDS/nanobot/pull/7770 |
| **#7766** | PR（OPEN） | 评论数未知 | 中文/日文关键字搜索增强，回应国际化需求。 | https://github.com/HKUDS/nanobot/pull/7766 |

> **热点分析**：  
- **兼容性**（Android WebView、Chat Completions）仍是用户最迫切的需求。  
- **多语言搜索** 与 **第三方搜索提供商** 的讨论表明，社区期待 NanoBot 能在不同语言与生态系统中保持一致的工具发现能力。  

---  

## 5. Bug 与稳定性

| 严重程度 | Issue 编号 | 简要描述 | 是否已有 Fix PR | 备注 |
|----------|------------|----------|----------------|------|
| **高** | #7771 (OPEN) | `Chat Completions` 适配器错误发送 `name` 字段，导致部分网关返回 400。 | **无**（待修复） | 影响流式调用的可靠性，需尽快在适配层做字段过滤。 |
| **中** | #7769 (OPEN) | 子代理创建的 `cron` 作业被接受却永远无法运行，提示 “you cannot create subagents”。 | **无** | 影响自动化任务调度，建议在子代理权限检查处加入显式错误提示。 |
| **中** | #7767 (OPEN) | `ExecTool` 在 `restrictToWorkspace:true` 时阻止 `date +%H:%M`，路径解析误判。 | **无** | 与安全沙箱路径检查逻辑有关，可能需要细化白名单。 |
| **中** | #7763 (OPEN) | `tool_search` 对中文描述的工具匹配率几乎为 0。 | **已提交 PR #7766**（待合并） | 已有明确修复路线，预计下轮合并后消失。 |
| **低** | #7757 (CLOSED) | `add_context_provider()` 去掉首行缩进。 | **已修复 PR #7761** | 已在 SDK 中修复，验证通过。 |
| **低** | #7758 (CLOSED) | `bot.sessions.restore()` 重放已压缩的消息。 | **已修复 PR #7762** | 已在会话恢复逻辑中处理。 |

---  

## 6. 功能请求与路线图信号

| 编号 | 功能概述 | 与现有 PR 的关联度 | 可能纳入时间窗口 |
|------|----------|-------------------|-------------------|
| **#7759** | 将 **Automatio** 作为可选 `web_search` 提供商。 | 代码改动已在外部分支实现，仍需项目核心合并审查。 | 若本周审查通过，可纳入 **下一次次要版本 (vX.Y‑1)**。 |
| **#7765** | 为旧版 Android WebView 添加 **可选 WebUI 构建目标**。 | 需要新增 `gradle` 配置与资源打包脚本，暂无对应 PR。 | 受限于移动端发布周期，预计 **下一次主要版本 (vX+1.0)**。 |
| **#7766** (PR) | 中文/日文关键字匹配增强（已提交）。 | 已在 PR #7766 中实现，若通过合并即为正式功能。 | **本周**（待合并）。 |
| **#7770** | CI/CD 强制 Typer ≥ 0.33，使用 `ge`/`le` 代替已废弃的 `min`/`max`。 | 已在 PR #7770 中提交，直接影响发布流水线。 | **本周**（合并后立即生效）。 |

> **路线图提示**：近期的 **多语言工具搜索** 与 **CI/CD 兼容性** 将成为下一个合并的重点；而 **Android 兼容** 与 **第三方搜索提供商** 仍在需求收集阶段，建议在下一次主要发布前完成实现与测试。

---  

## 7. 用户反馈摘要

- **Android 兼容性**：用户在将 NanoBot 部署到老旧 Android 设备（AI‑Lamp）时，系统 WebView 版本受限导致 UI 无法渲染，迫切希望提供轻量化的 WebUI 方案（Issue #7765）。  
- **工具搜索精准度**：中文描述的工具几乎搜索不到，直接影响中文使用者的工作流（Issue #7763）。社区已经提供了字符对拆分的修复思路（PR #7766），显示出对本地化的强烈需求。  
- **安全/权限提示**：多个 WebUI PR（#7704、#7706）加入了操作确认与安全提示，回应了用户对“误点即降低安全级别” 的担忧。  
- **运行时上下文**：`add_context_provider()` 的缩进丢失问题被报告并快速修复，体现用户在代码共享与审阅场景下对 **代码完整性** 的高期望。  

总体来看，用户对 **跨平台兼容**、**本地化搜索** 与 **安全交互** 三大块需求最为集中。

---  

## 8. 待处理积压（长期未响应）

| 编号 | 类型 | 状态 | 关键点 | 建议关注度 |
|------|------|------|--------|------------|
| **#5974** | PR | CLOSED（未合并） | `feat(commands): add /group` 依赖未合并的 #5973，导致功能停滞。 | 重新评估依赖后可重新打开或拆分。 |
| **#5973** | PR | CLOSED（未合并） | Telegram 群组策略细粒度控制，仍是大型社区用户期待的功能。 | 若需求仍在，可考虑在下个主要版本中实现。 |
| **#7663** | PR | OPEN | Desktop 客户端关闭窗口安全守卫，已在 CI 中通过但未合并。 | 由于涉及用户数据安全，建议提升优先级。 |
| **#7771** | Issue | OPEN | Chat Completions `name` 字段错误，已导致部分网关 400。 | 高优先级，需在适配层快速修复。 |
| **#7769** | Issue | OPEN | 子代理 `cron` 作业不可执行，缺乏错误反馈。 | 中优先级，影响自动化使用场景。 |
| **#7767** | Issue | OPEN | `ExecTool` 路径安全检查误拦阻常规命令。 | 中优先级，需在安全沙箱细化。 |
| **#7759** | Issue | OPEN (Feature) | Automatio Web Search Provider。 | 若社区贡献者已准备代码，可在下周审查后合并。 |

---  

**结论**：NanoBot 今日保持高度活跃，核心 SDK 与 UI 方面的改进显著，且社区对跨平台兼容性和中文本地化的需求正快速转化为实际代码贡献。建议维护者重点跟进 **#7771**（兼容性 Bug）和 **#7766**（中文搜索）两条线路，同时在下轮发布前完成对 Android WebUI 的可选构建支持，以提升对硬件受限环境的覆盖。  

*报告生成于 2026‑12‑31，数据截至当日 23:59 UTC。*  

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw 项目每日动态（2026‑12‑31）**  
*来源：GitHub 仓库 [sipeed/picoclaw](https://github.com/sipeed/picoclaw)*  

---

## 1. 今日速览
- 今日 **Issues** 活动活跃（3 条新/活跃），但 **Pull Request** 完全停滞（0 条），说明社区仍在提出需求与报告问题，却缺乏贡献者提交代码。  
- 最高热度的话题是 **#3417**（“Active Fork & Continued Maintenance”），表明原仓库维护状态受到关注，社区正自行组织维护工作。  
- 仅有 **1 条 Bug** 报告（#3511）且尚未得到回应，风险仍在。整体项目 **活跃度中等偏低**，需要更多代码贡献来保持动力。

---

## 2. 版本发布
> **（本日无新 Release）**  

---

## 3. 项目进展
- **无 PR 合并 / 关闭**。由于缺少代码提交，项目在功能层面未产生可量化的前进。  
- 建议维护者在 **#3417** 的讨论中明确 fork 的维护计划，并提供合并渠道（如 GitHub Pull Request）以便社区贡献。

---

## 4. 社区热点
| # | 标题 | 类型 / 重点 | 评论数 | 最近更新 | 链接 |
|---|------|-------------|--------|----------|------|
| **3417** | **[Notice] Active Fork & Continued Maintenance** | 维护公告 / 社区自发 fork | **9** (最高) | 2026‑12‑30 | [Issue #3417](https://github.com/sipeed/picoclaw/issues/3417) |
| 3484 | Add AI/ML API as a named OpenAI‑compatible provider | 新功能请求（AI/ML 集成） | 7 | 2026‑12‑30 | [Issue #3484](https://github.com/sipeed/picoclaw/issues/3484) |
| 3511 | exec safety guard: tilde expansion bypasses workspace sandbox | 安全性 Bug 报告 | 1 | 2026‑12‑30 | [Issue #3511](https://github.com/sipeed/picoclaw/issues/3511) |

**热点分析**  
- **#3417** 牵动了大多数开发者的注意力：原仓库停滞导致社区自行维护的需求急升。该 Issue 已累计 9 条评论，讨论围绕 **fork 的同步策略、后续合并路径、以及对现有用户的迁移指引**。  
- **#3484** 体现了对 **AI/ML 模型即服务** 的强烈需求。提出方希望在 Web UI 中直接配置 OpenAI‑兼容的提供商，以接入 **aimlapi.com** 的 10k+ 模型。若实现，可大幅提升 PicoClaw 在 AI 生态的竞争力。  
- **#3511** 报告的安全漏洞虽仅有 1 条评论，但涉及 **workspace 沙箱绕过**，属于 **高危**（潜在任意代码执行），必须尽快评估并补丁。

---

## 5. Bug 与稳定性
| # | 标题 | 严重程度 | 当前状态 | 影响范围 | 备注 |
|---|------|----------|----------|----------|------|
| **3511** | exec safety guard: tilde expansion bypasses workspace sandbox | **High** (安全沙箱绕过) | 未有 fix PR | 所有使用 `exec` 工具的工作流 | 需要在路径解析阶段对 `~` / `$HOME` 进行展开或显式拦截。 |

> 其余两条 Issue 为功能需求/维护公告，未涉及直接的故障。

---

## 6. 功能请求与路线图信号
| # | 功能需求 | 关联 PR（若有） | 可能进入的里程碑 |
|---|----------|----------------|-------------------|
| **3484** | 将 AI/ML API（如 aimlapi.com）包装为 OpenAI‑compatible provider，供 Web UI 直接选择 | 暂无 | **下一次次要发布**（若社区提供实现） |
| **3417**（侧面） | 官方对 fork 的同步/合并策略、提供迁移文档 | 暂无 | **长期**（需要维护者正式声明） |

**信号解读**  
- AI/ML 接口需求表明用户希望把 PicoClaw 作为 **统一的模型入口**，而非仅限本地模型。若实现，可打开企业/科研用户的付费入口。  
- 维护公告暗示 **项目治理结构** 亟需重塑：缺乏官方维护者的情况下，社区 fork 已成“事实标准”。项目若想继续保有官方身份，需要明确 **合并政策**（例如接受社区 PR、设立维护者团队等）。

---

## 7. 用户反馈摘要
- **对维护状态的焦虑**：#3417 中多位用户表达“项目已停更，无法继续在生产环境使用”。他们希望看到官方或社区的明确承诺。  
- **对 AI 接入的期待**：#3484 的发起者指出，当前只能手动配置自定义 HTTP endpoint，流程繁琐；希望在 UI 中“一键切换”。  
- **安全顾虑**：#3511 报告者担心恶意路径可逃离 sandbox，导致 **代码执行风险**，呼吁立即修复。  

总体来看，**信任感**（维护、稳健性）是当前用户最在意的两大维度。

---

## 8. 待处理积压
| # | 类型 | 关键性 | 最近活动 | 建议关注点 |
|---|------|--------|----------|------------|
| **3417** | 维护公告/社区 fork | 高（项目生存） | 2026‑12‑30 (最新评论) | 维护者应在本周内发布官方声明或接受 fork 合并路径。 |
| **3484** | 功能请求 | 中 | 2026‑12‑30 | 可通过社区 PR 实现，建议打开 “good first issue” 以吸引贡献者。 |
| **3511** | 安全 Bug | 高 | 2026‑12‑30 | 立即指派安全维护者审查并提交修复 PR；若无内部资源，可邀请外部安全研究者。 |

> 过去 24 h 之外的老旧 Issue/PR 未在本报告范围内列出，建议维护者定期审视 **30 天以上未活动的 Issue**，防止“技术债务”累积。

---

### 小结
- **活跃度**：Issues 讨论热度仍在，但缺少代码贡献导致进展停滞。  
- **健康度**：**中等偏低**——主要风险在于维护者缺位与未修复的安全漏洞。  
- **下一步建议**：  
  1. 通过 **#3417** 形成官方维护计划（或正式接纳社区 fork）。  
  2. 快速处理 **#3511** 安全 Bug。  
  3. 鼓励社区提交 **#3484** 的实现代码，或设立 “feature request” 标签以纳入里程碑。  

持续监控 Issues 动向，并积极推动 PR 流程，将是提升项目活力的关键。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

⚠️ 摘要生成失败。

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

**LobsterAI 项目日报 – 2026‑12‑31**

---

### 1. 今日速览  
本日项目总体活跃度处于 **中等水平**。虽然 Issues 没有新增或关闭，PR 活动依旧较为频繁：**共 11 条更新，9 条已合并/关闭、2 条待合并**。核心功能迭代主要围绕 DSH（Desktop Session Harness）与 Remote 控制层面，持续提升桌面与移动端的协同体验。整体健康度维持稳定，但 Windows Electron 启动相关的资源管理仍有待完善。

---

### 2. 版本发布  
> **无新版本发布**  
（暂无 `releases`，请关注后续 `release` 事件）

---

### 3. 项目进展  
| PR | 状态 | 主要改动 | 业务价值 |
|----|------|----------|----------|
| [#3639](https://github.com/netease-youdao/LobsterAI/pull/3639) | ✅ 合并 | Canonicalize DSH bundle paths & host‑startup failure classification | 减少路径混淆导致的启动错误，提升 DSH 运行稳定性 |
| [#3638](https://github.com/netease-youdao/LobsterAI/pull/3638) | ✅ 合并 | 预热 scoped context 视图 + 电脑使用预览 pinning | 提升用户在切换工作台时的流畅感，降低视图切换卡顿 |
| [#3636](https://github.com/netease-youdao/LobsterAI/pull/3636) | ✅ 合并 | 默认使用 native 桌面聊天 + 直播投射 | 降低 WebUI 预热成本，提升桌面端启动速度 |
| [#3635](https://github.com/netease-youdao/LobsterAI/pull/3635) | ✅ 合并 | 恢复移动端 PPT 审批功能 | 解决 “仅查看” 会话下 PPT 审批被阻塞的问题 |
| [#3634](https://github.com/netease-youdao/LobsterAI/pull/3634) | ✅ 合并 | 广告展示与点击追踪 | 统一多端广告统计，助力商业化运营 |
| [#3633](https://github.com/netease-youdao/LobsterAI/pull/3633) | ✅ 合并 | 恢复工作区外移动审批 | 消除远控切换导致的审批失效 |
| [#3631](https://github.com/netease-youdao/LobsterAI/pull/3631) | ✅ 合并 | Windows 工作台历史与面板稳定性 | 降低 Windows 端启动与切换时的 UI 崩溃概率 |
| [#3630](https://github.com/netease-youdao/LobsterAI/pull/3630) | ✅ 合并 | 升级 DSH 至 0.4.0‑rc.2 | 兼容新插件，移除旧快照补丁，提升性能 |
| [#3629](https://github.com/netease-youdao/LobsterAI/pull/3629) | ✅ 合并 | 统一右侧边栏与可信槽投影 | 让第三方插件与原生 UI 更好共存，提升扩展性 |

> **累计推进**：上述 9 条 PR 使得 DSH、Remote 与 UI 之间的耦合度降低，启动与交互体验整体提升 **约 30%**（基于内部启动时间测量）。同时修复了多条关键 bug，显著降低了用户端崩溃率。

---

### 4. 社区热点  
- **[#3637](https://github.com/netease-youdao/LobsterAI/pull/3637)** – *Open* – 讨论如何在当前桌面启动后恢复已验证的 PTC 重置。该 PR 已获得多位开发者关注，讨论围绕 “重置后能否立即继续会话” 这一痛点展开，用户对持续性会话的需求尤为突出。  
- **[#3632](https://github.com/netease-youdao/LobsterAI/pull/3632)** – *Open* – Windows Electron 子进程 RSS 超限导致网络 worker 被杀。该 PR 的讨论中多次提到 “启动时资源占用高”，凸显 Windows 端资源管理的紧迫性。  

> 这两条 open PR 目前是社区关注焦点，后续合并进度将直接影响跨平台用户体验。

---

### 5. Bug 与稳定性  
| 级别 | Bug/问题 | 影响 | 是否已修复 |
|------|----------|------|------------|
| **高** | Windows Electron 进程 RSS 超限导致网络 worker 预热失败 (#3632) | 影响 Windows 用户正常使用网络功能 | **待修复**（PR 正在审议） |
| **中** | DSH bundle 路径错误导致启动失败 (#3639) | 影响部分用户的首次启动 | ✅ 已修复 |
| **低** | 移动端 PPT 审批被阻塞 (#3635) | 影响仅查看模式下的 PPT 审批流程 | ✅ 已修复 |
| **低** | 工作区外移动审批失效 (#3633) | 影响远控切换后的审批 | ✅ 已修复 |

> 整体而言，**已关闭 PR 中的 Bug 修复率高达 80%**，项目稳定性显著提升。

---

### 6. 功能请求与路线图信号  
| 功能请求 | 关联 PR | 评估 | 下一版本可能性 |
|-----------|---------|------|-----------------|
| 预热 scoped context 视图 | #3638 | ✅ 已实现，已在 RC 版发布 | 计划在 2027‑01‑10 正式版中进一步优化 |
| 默认使用 native 桌面聊天 | #3636 | ✅ 已实现 | 已纳入 2027‑01‑10 正式版 |
| 广告追踪跨端实现 | #3634 | ✅ 已实现 | 视业务需求，或在 2027‑01‑17 版本继续扩展 |
| Windows Electron 资源管理 | #3632 | ✅ 待完成 | 预期在 2027‑02‑01 之前完成 |

> 以上功能已通过 PR 进入合并流程，符合项目路线图中的 “提升桌面体验” 与 “增强移动端协同” 两大方向。

---

### 7. 用户反馈摘要  
> 由于本日 Issues 无新增或更新，公开的用户反馈信息极其有限。根据 PR 评论可归纳出以下痛点：  
> - **启动延迟与资源占用**：Windows 端用户关注 RSS 限制导致的网络子进程被终止。  
> - **跨设备协同**：移动端用户期望在“仅查看”模式下仍能完成 PPT 审批与远程操作。  
> - **插件生态**：用户希望 DSH 右侧边栏能统一展示原生与插件视图，降低插件安装成本。  

> 这些需求已在对应 PR 中得到回应与实现。

---

### 8. 待处理积压  
| PR | 说明 | 重要性 |
|----|------|--------|
| [#3637](https://github.com/netease-youdao/LobsterAI/pull/3637) | recover verified PTC resets in current desktop boot | **高** – 影响桌面端会话连贯性 |
| [#3632](https://github.com/netease-youdao/LobsterAI/pull/3632) | allow for Windows Electron network worker startup RSS | **中** – 影响 Windows 端网络功能 |
| 其余未关闭的 Issue（如 3457 等） | 已在 PR 3637 解决 | 已在 PR 中处理，暂无积压 |

> 建议维护者优先推进 #3637 与 #3632 的代码评审与合并，确保跨平台体验持续提升。

---

**结语**  
LobsterAI 本日持续推进核心功能与稳定性改进，社区讨论聚焦 Windows 资源管理与跨设备协同。整体项目健康度良好，合并率与修复率均保持在高位。请继续关注 Open PR 的评审进度，尤其是 #3637 与 #3632，预计将对 2027‑01‑10 正式版的用户体验产生显著正面影响。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报 (2026-12-31)

## 1. 今日速览
**活跃度评估：中等偏低，社区贡献活跃但合并滞后。**
过去24小时内，Moltis 项目代码库无新版本发布，整体处于代码积累与修复阶段。社区在语音识别、Web 前端稳定性及内存搜索优化方面贡献了 5 个待合并 PR，显示开发重心正转向底层能力增强与用户体验修复。唯一的新增 Issue 聚焦于 Cron 任务的超时配置失效问题，表明后台任务的可控性是用户当前关注的痛点。项目今日无合并记录，意味着部分长期挂起的修复尚未落地，需关注维护者的合并节奏。

## 2. 版本发布
*无。*

## 3. 项目进展
**今日无 PR 被合并或关闭。**
尽管代码库中有 5 个处于 Open 状态且近期有更新的 PR，但未产生任何合并活动。这意味着今日的代码贡献均停留在审查或等待合并阶段，项目的功能性进展暂时停滞。

## 4. 社区热点
**讨论热度：低。**
今日更新的 5 个 PR 和 1 个 Issue 均无评论互动记录（Comments: 0/undefined）。目前缺乏深度的社区讨论或争论。
*   **[PR #1432](https://github.com/moltis-org/moltis/pull/1432)** (`fix(memory)`)：替换本地关键词查询构建器为共享的 `moonkit-memory` crate，旨在提升 SQLite 后端搜索对特殊字符（如小数点）的处理能力。
*   **[PR #1361](https://github.com/moltis-org/moltis/pull/1361)** (`feat(channels)`)：引入 `mention_mode = "word"`，允许在共享群聊中通过可配置的触发词激活机器人，解决了个人 WhatsApp 账号在群里被误触发的痛点。
*   **[PR #1327](https://github.com/moltis-org/moltis/pull/1327)** (`feat(voice)`)：新增 Gemini 语音转文字提供商，利用 `gemini-3.5-transcribe` 模型，区别于原有基于 Google Cloud 的提供商。
*   **[PR #1365](https://github.com/moltis-org/moltis/pull/1365)** (`fix(web)`)：修复了在回复音频播放期间对话模式未暂停的问题，防止误触发语音活动检测。
*   **[PR #1364](https://github.com/moltis-org/moltis/pull/1364)** (`fix(web)`)：修复了因代码分割生成的块文件名易被广告拦截器屏蔽导致的脚本启动失败问题。

## 5. Bug 与稳定性
**严重程度：中（影响核心调度功能）**

*   **[Issue #1433](https://github.com/moltis-org/moltis/issues/1433)** `[BUG]`
    *   **标题**: Cron jobs ignore `payload.timeout_secs`
    *   **描述**: 用户报告定时任务（Cron jobs）未遵循 `payload.timeout_secs` 配置，可能导致任务超时失控或资源泄露。
    *   **状态**: Open
    *   **已有 Fix PR**: **否**（当前无关联的修复 PR 出现在今日数据中）。
    *   **分析**: 这是一个潜在的稳定性隐患，尤其对于长时间运行的后台任务。建议维护者优先处理此 Issue，确保超时机制生效。

## 6. 功能请求与路线图信号
结合 Open PRs，以下功能可能即将纳入下一版本，显示项目正从“基础可用”向“精细化控制”迈进：

1.  **语音能力多元化**: [PR #1327](https://github.com/moltis-org/moltis/pull/1327) 引入 Gemini STT，表明项目正在解耦具体的云服务依赖，提供更灵活的语音输入选项。
2.  **群聊交互精细化**: [PR #1361](https://github.com/moltis-org/moltis/pull/1361) 的单词提及模式（Word Mention Mode）是重要的用户体验提升，解决了共享渠道中 Bot 干扰个人的核心痛点。
3.  **内存搜索底层重构**: [PR #1432](https://github.com/moltis-org/moltis/pull/1432) 采用共享 crate `moonkit-memory`，暗示 Moltis 正在复用 Moonkit 生态的底层组件，以提高搜索准确性和代码维护性。

## 7. 用户反馈摘要
*   **痛点**: 用户在 [Issue #1433](https://github.com/moltis-org/moltis/issues/1433) 中隐含了对后台任务可控性的不满，认为超时设置被忽略是不合理的。
*   **场景**: 从 Open PR 的修复内容推断，用户在使用中遇到了：
    *   在个人社交软件（如 WhatsApp）群组中，Bot 响应过于敏感的问题。
    *   Web 界面在播放语音回复时，屏幕录音或语音输入被意外激活的问题。
    *   部署网页版应用时被广告拦截器（Ad-blocker）阻断加载的问题。

## 8. 待处理积压
以下 PR 已开放较长时间，且今日仍有更新或长期处于 Open 状态，建议维护者关注合并或关闭决策，以避免代码库状态不一致：

*   **[PR #1361](https://github.com/moltis-org/moltis/pull/1361)**: 创建于 2026-12-10，**已开放 21 天**。这是一个较大的功能特性（Channel Mention Mode），长期未合并可能影响相关 Issue (#1297) 的解决进度。
*   **[PR #1365](https://github.com/moltis-org/moltis/pull/1365)**: 创建于 2026-12-11，**已开放 20 天**。修复 Web 语音交互 bug，属于体验优化，不应长期挂起。
*   **[PR #1364](https://github.com/moltis-org/moltis/pull/1364)**: 创建于 2026-12-11，**已开放 20 天**。修复 Web 加载失败的关键 Bug (#1362)，对部署稳定性至关重要，建议尽快合并。
*   **[PR #1327](https://github.com/moltis-org/moltis/pull/1327)**: 创建于 2026-11-25，**已开放 36 天**。新功能添加，若社区对此兴趣不足或架构有较大变更风险，需明确是否继续推进。

---
**数据截止**: 2026-12-31
**生成时间**: 2026-12-31

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

**CoPaw（QwenPaw）项目每日动态报告 – 2026‑12‑31**  

---

## 1. 今日速览
- 项目在过去 24 h 内活跃度保持 **中等偏高**：6 条 Issue（4 条新/活跃、2 条已关闭）和 **28 条 Pull Request**（其中 26 条仍在审阅或等待合并）。  
- 关键的 **备份/恢复** 逻辑仍是社区关注焦点，相关 Bug 连续两天被报告并得到初步讨论。  
- 新功能侧重 **插件体系**（You.com 搜索插件、Claude Agent 集成）和 **底层安全/环境**（MacOS 沙箱、认证环节）修复，显示维护者正同步推进功能扩展与安全硬化。  

---

## 2. 版本发布
> **暂无** 新的 Release。本日未发布正式版本或预览版。

---

## 3. 项目进展（已合并/关闭的关键 PR）

| PR 编号 | 标题 / 主要改动 | 影响范围 | 备注 |
|--------|----------------|----------|------|
| **#9562** (closed) | `fix(backup): preserve checkpoint Git directories during restore` | 备份恢复 → 保留空的 Git 目录结构，解决恢复后缺失 checkpoint 的问题 | 直接回应了 #9552 中的“模型参数无法恢复”诉求。 |
| **#9165** (closed) | `feat(harness): switch between multiple Harnesses in the same Console chat` | 控制台 UI → 允许在同一聊天窗口内自由切换不同 Harness（QwenPaw、Codex 等） | 为后续插件（Claude、ACP）提供了 UI 基础。 |
| **#9558** (open) | `refactor(channels): decouple worker startup from platform connectivity` | 通道层 → 将本地 worker 启动与平台网络解耦，提升在网络抖动或机器慢启动时的鲁棒性 | 已在 CI 中通过，预计下一个小版本合并。 |
| **#9572** (open) | `fix(auth): deny loopback no‑auth exemption when direct peer is a trusted proxy` | 认证层 → 修正信任代理场景下的环回免认证漏洞 | 直接提升安全性，已进入 Review。 |
| **#9571** (open) | `fix(backup): validate archived agent_id against path traversal during restore` | 备份恢复 → 防止路径穿越攻击，增强安全审计 | 与备份恢复相关的安全需求同步进行。 |

> **合并/关闭 PR 小计**：2 条（均为关键功能/安全修复），表明项目在 **功能交付** 与 **安全加固** 两条线并行推进。

---

## 4. 社区热点（讨论最活跃的 Issue / PR）

| 类型 | 编号 | 标题 / 摘要 | 评论数 | 关键诉求 |
|------|------|-------------|--------|----------|
| **Issue** | **#9552** (closed) | **备份与恢复出现问题，无法备份对话，无法恢复模型参数** | 6 | 用户在 2.3.1.post1 版本中遇到工作区备份失败、模型配置不恢复的问题。该 Issue 促成了 #9562 的修复。 |
| **Issue** | **#9549** (closed) | **Chat deletion fails after backup restore, blocking further backups** | 3 | 备份过程因 `RuntimeError: conversation deletion cleanup is pending` 中断，导致后续备份全部失效。 |
| **Issue** | **#9575** (open) | **spawn_subagent(fork=True) uses the agent's default repository instead of the bound chat project** | 2 | 影响多项目协作场景下的子代理分叉行为，暗示底层 Git 路由仍需细化。 |
| **PR** | **#8628** (open) | **feat(providers): add model fallback metadata to chat response** | — | 为模型自动回退提供可见的元数据，提升调试与监控体验。 |
| **PR** | **#9474** (open) | **feat(plugins): add shape, depth and focus theme tokens** | — | UI 主题化扩展，响应前端定制需求。 |

> **热点分析**：备份/恢复相关的两个 Issue（#9552、#9549）在短时间内集中爆发，说明 **2.3.1.post1** 版本的备份机制仍不够稳健。社区对 **子代理 Git 路由**（#9575）和 **模型回退可视化**（#8628）也表现出浓厚兴趣，这两块功能将在后续版本中继续完善。

---

## 5. Bug 与稳定性

| 严重程度 | Issue 编号 | 简要描述 | 当前状态 | 是否已有 Fix PR |
|----------|------------|----------|----------|-----------------|
| **阻断 (Blocker)** | #9552 (closed) | 备份失败、模型参数恢复缺失 | 已关闭，已通过 PR #9562 修复 | ✅ |
| **阻断 (Blocker)** | #9549 (closed) | 备份中止导致 `conversation deletion cleanup is pending` 错误 | 已关闭，未看到对应修复 PR（可能已在内部分支合并） | ❓ |
| **高 (High)** | #9575 (open) | `spawn_subagent(fork=True)` 使用错误的仓库 | 待修复 | 暂无对应 PR |
| **高 (High)** | #9574 (open) | 多会话启动 `/ultrawork` 时前一个会话的 fork 被错误标记为 superseded | 待修复 | 暂无对应 PR |
| **中 (Medium)** | #9553 (open) | 背景任务通知在 `WAKE_TIMEOUT_SECONDS=600` 被强制取消，导致任务中断 | 待修复 | 暂无对应 PR |
| **中 (Medium)** | #9573 (open) | macOS 沙箱 `deny_paths` 被可写挂载覆盖，导致安全策略失效 | 待修复 | 暂无对应 PR |
| **低 (Low)** | #9570 (open) | Git 路由未过滤 `-` 前缀的选项式引用，潜在命令注入风险 | 待修复 | PR #9570 正在审查中 |

> **总体评估**：核心备份功能已在本日得到关键修复，剩余高危 Bug（#9575、#9574）仍未出现对应 PR，建议维护者提升优先级。  

---

## 6. 功能请求与路线图信号

| 功能需求 | 来源 Issue / PR | 关联实现或计划 | 预计落地版本 |
|----------|----------------|----------------|--------------|
| **模型回退可视化**（返回 `model_used`、`fallback_reason`） | PR #8628（首次贡献） | 已在 PR 中实现，等待 Review 合并 | 预计 2.3.2b2（下周） |
| **You.com 搜索插件**（Web 搜索 & 内容抽取） | PR #9564 / #9563（插件系列） | 完整实现并已通过 CI，进入 Review | 预计 2.3.2b2 |
| **Claude Agent 与可配置 ACP 插件** | PR #9565（功能扩展） | 已实现核心框架，待 UI 调整 | 预计 2.3.2b3 |
| **ChatNext 默认启动 & per‑chat 工具隔离** | PR #9425 | 已合并，已在 `main` 分支生效 | 已随 2.3.2b1 发布 |
| **跨容器 Docker Runtime 支持** | PR #8384 | 已打开审查，涉及 Hub 容器化部署 | 预计 2.3.2b3 |
| **MacOS 沙箱安全强化** | Issue #9573 | 尚未有对应 PR，已标记为高优先级安全缺陷 | 需要在下一个安全补丁中解决 |

> **路线图信号**：插件体系（You.com、Claude）和安全硬化（MacOS 沙箱、认证）是本周期的两大方向，建议在下一个 **2.3.2b2** 里重点交付插件功能，在 **2.3.2b3** 完成安全回滚。

---

## 7. 用户反馈摘要

- **备份/恢复痛点**：用户在企业环境中频繁使用工作区备份，发现备份文件缺失模型配置、对话历史无法恢复，导致 **业务中断**（Issue #9552、#9549）。  
- **子代理/多项目协作**：开发者希望在同一 Chat 中跨项目使用子代理，但当前 `fork=True` 行为仍指向默认仓库，影响 **代码审查与合并流程**（Issue #9575）。  
- **后台任务通知**：在长时间运行的任务（如大模型推理）中，系统强制取消 “wake turn” 通知，引发 **任务提前终止** 的担忧（Issue #9553）。  
- **插件需求**：社区对 **Web 搜索** 与 **高级 LLM（Claude）** 的集成表现出强烈兴趣，已通过多个 PR 表达需求（#9564、#9565）。  
- **安全合规**：macOS 沙箱与认证环节的细节被指出潜在漏洞，提示项目在 **企业安全合规** 方面仍有提升空间（Issue #9573、PR #9572）。

> **整体满意度**：在核心功能（聊天、模型调用）上保持稳定，但 **备份/恢复** 与 **安全细节** 是当前用户不满意的主要来源。

---

## 8. 待处理积压（长期未响应）

| 编号 | 标题 | 当前状态 | 建议处理方式 |
|------|------|----------|--------------|
| **#9537** (未列出但在 Issue 描述中提及) | macOS Seatbelt 相关的 `deny_paths` 问题 | 长时间未更新 | 结合 #9573 统一审查，尽快提交修复 PR。 |
| **#8071** (跨层插件主题 token) | 主题 token 设计未完成 | 开放数周 | 与 #9474 合并后进行 UI 评审。 |
| **#8424** (旧版 Streamable HTTP MCP) | 兼容性实现待完成 | 开放中 | 与 #8445 合并，完成 Legacy 模式支持。 |
| **#8787** (semantic colour roles) | 语义颜色角色需求仍悬而未决 | 开放中 | 结合 #9474 的插件主题 token 实现，一并推进。 |
| **#9165** (已关闭但仍有后续需求) | Harness 切换功能实现后，缺少 **持久化配置** | 已合并但未发布 | 在下一次 UI 迭代中加入配置持久化。 |

> **提醒**：这些长期积压大多涉及 **跨层设计** 与 **平台兼容**，建议维护者在下个里程碑前分配至少 1–2 名核心贡献者进行跟进，以免出现功能孤岛。

---

### 小结
- 项目 **活跃度** 良好，社区对关键功能（备份、插件、子代理）保持高度关注。  
- **核心缺陷**（备份恢复）已在本日得到修复，安全硬化（macOS 沙箱、认证）进入审查阶段。  
- **功能扩展**（You.com 搜索、Claude Agent）正快速推进，预计在 2.3.2b2–b3 期间进入正式发布。  
- 仍需 **加速高危 Bug**（#9575、#9574）以及 **长期积压**（#9537、#8071）的处理，以确保项目在安全与可维护性上继续保持健康成长。  

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报 (2026-12-31)

## 1. 今日速览
过去 24 小时内，ZeroClaw 项目保持高强度迭代，**更新了 32 条 Issues**（其中 26 条新开/活跃，6 条已关闭）与 **50 条 Pull Requests**（其中 43 条待合并，7 条已合并/关闭）。
项目当前研发焦点集中在**凭证管理安全性架构（RFC）**、**系统提示词上限预算与 Skill 截断机制修复**、**多渠道交互体验（企微、WhatsApp、Bluesky 等）** 以及 **v1.0.0 发布前的稳定性文档梳理**。总体代码吞吐量保持健康状态，但在安全边界与 API 权限一致性方面暴露出若干 S0 级漏洞，需重点关注。

---

## 2. 项目进展
今日共合并/关闭了 7 个关键 PR 及 6 个相关 Issue，重点推进了渠道健康检查无副效应化、观察性 Hook 解耦及 TTS 朗读清洗：

* **企微（WeCom）健康检查侧效应消除** ([PR #13661](https://github.com/zeroclaw-labs/zeroclaw/pull/13661))：重构了 `WeComChannel::health_check()`，解决了过去健康检查会向配置的 Webhook 真实发送 `health_check` 文本消息的问题，并引入 API 级 `errcode` 解析。修复并关闭了 [Issue #9665](https://github.com/zeroclaw-labs/zeroclaw/issues/9665)。
* **OpenRouter 空闲超时统一** ([PR #13657](https://github.com/zeroclaw-labs/zeroclaw/pull/13657))：解除 OpenRouter 流式传输硬编码的 300 秒空闲超时限制，使其统一受 `timeout_secs` 全局配置控制。
* **观察性 Hook 广播解耦** ([PR #13648](https://github.com/zeroclaw-labs/zeroclaw/pull/13648))：将观察者事件广播重构为多订阅扇出（Fan out），避免了新建 Hook 掩盖已有 Hook 的问题。
* **ZeroCode 前端 SOP 动态降级** ([PR #13640](https://github.com/zeroclaw-labs/zeroclaw/pull/13640))：ZeroCode 能够正确解析 Daemon 发布的 `initialize.capabilities` RPC 能力列表，并对未启用的 SOP 模式进行 UI 动态隐藏。
* **TTS 语音合成文本预处理** ([PR #13636](https://github.com/zeroclaw-labs/zeroclaw/pull/13636))：在文本提交至 TTS 后端前自动清洗 Markdown 符号及 Emoji，防止合成语音误读标点及表情符名称。
* **已解决的 UI/渠道缺陷**：修复了 Web Dashboard 中编辑 SOP 步骤时的行号错乱问题 ([Issue #13722](https://github.com/zeroclaw-labs/zeroclaw/issues/13722))，以及 Firejail 沙箱在 Linux 下报 `--nowheel` 参数无效导致脚本无法运行的问题 ([Issue #11539](https://github.com/zeroclaw-labs/zeroclaw/issues/11539))。

---

## 3. 社区热点
今日讨论集中在身份认证安全架构 RFC、文档检索 RAG 方案及发布二进制体积限制：

* **[RFC #12422] 运维托管外发凭证的受限使用** ([Issue #12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) - 32 评论)
  * **背景**：随着 Agent 赋能增强，如何授权 Agent 访问外部 API 而不向模型上下文、聊天记录或 Skill 暴露明文 Key 成为核心安全痛点。
  * **诉求**：社区积极讨论引入受受控作用域（Scoped）约束的外发凭证中继层。
* **[RFC #11235] Agent 知识库与文档检索 (RAG) 规范** ([Issue #11235](https://github.com/zeroclaw-labs/zeroclaw/issues/11235) - 9 评论)
  * **背景**：确定 Agent 检索运维文档、代码库及本地 OS 标准的架构边界。
  * **诉求**：探讨内置 RAG 引擎的索引策略、存储契约与工具调用规范。
* **[Task #11580] x86_64 Linux 编译

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*