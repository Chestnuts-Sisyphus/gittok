# OpenClaw 生态日报 2026-12-07

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-07 01:36 UTC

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

**NanoBot 项目每日动态（2026‑12‑07）**  

---

## 1. 今日速览  
- 项目在过去 24 小时内保持高活跃度：**2 条新 Issue**、**16 条 PR**（其中 5 条仍在等待合并，11 条已合并/关闭）。  
- 大量 **UI/UX 优化** 与 **性能提升** PR 已落地，说明维护者正聚焦用户体验与响应速度。  
- 仍有 **2 条关键 Bug**（Groq 请求错误、工具提示残留）未得到修复，社区关注度最高。  
- 本日未发布新版本，项目正处于 **合并冲刺** 阶段，预计在下周的发布周期中纳入已合并的功能/性能改进。

---

## 2. 版本发布  
> **（本日无正式 Release）**  

---

## 3. 项目进展（已合并/关闭的关键 PR）  

| PR 编号 | 类型 | 关键改动 | 对项目的价值 | 链接 |
|--------|------|----------|--------------|------|
| **#7017** | **feature** | 合并 **NAN‑625 / NAN‑626**：统一多窗格工作台交互、精简 Top‑Bar 导航、改进信息架构 | 大幅提升 WebUI 的可用性与整体一致性，是本轮 UI 改造的核心 | https://github.com/HKUDS/nanobot/pull/7017 |
| **#7015** | **feature + bug** | 在文档附件卡片中显示真实文件名、禁止非文本 PDF/Office 预览、强化临时聊天安全 | 改进文件交互安全性与可视化，直接回应用户对附件处理的抱怨 | https://github.com/HKUDS/nanobot/pull/7015 |
| **#7014** | **performance** | 通过覆盖索引为 WebUI 会话列表提供只读查询，显著降低 SQLite 读取时延 | 解决 “打开聊天列表卡顿” 的根本原因，提升前端响应速度 | https://github.com/HKUDS/nanobot/pull/7014 |
| **#7012** | **UX fix** | 优化渠道配对弹窗、渠道安装预览以及整体设置向导 | 让新手更易完成渠道绑定，降低入门门槛 | https://github.com/HKUDS/nanobot/pull/7012 |
| **#7011** | **security / UX** | 明确 Composer 工作区权限标签与内联描述 | 防止权限误操作，提高安全感 | https://github.com/HKUDS/nanobot/pull/7011 |
| **#6997** | **performance** | 精简 Chat / Settings / Navigation 渲染路径，削减不必要的 DOM 更新 | 渲染帧率提升 ~15‑20%，移动端流畅度提升 | https://github.com/HKUDS/nanobot/pull/6997 |
| **#7010** | **bug** | 让本地 TUI 正确复用系统已安装的 Bun 运行时 | 解决 “Bun 版本冲突导致启动失败” 的阻塞问题 | https://github.com/HKUDS/nanobot/pull/7010 |
| **#7026** | **docs** | 更新失效的 WeChat 群组邀请图片及文档链接 | 保持社区入口的可达性 | https://github.com/HKUDS/nanobot/pull/7026 |
| **#7020** | **perf (channels)** | 拆分长消息时避免复制未读后缀，降低内存拷贝开销 | 在大模型长输出场景下显著提升带宽利用率 | https://github.com/HKUDS/nanobot/pull/7020 |

> **合计**：上述 10 条 PR（占本日合并/关闭 PR 的 63%）涵盖 UI、性能、文档与安全四大维度，表明 NanoBot 正在向“更快、更稳、更易用”方向快速迭代。

---

## 4. 社区热点  

| 编号 | 类型 | 关注点 | 关键诉求 | 链接 |
|------|------|--------|----------|------|
| **#7019** (Issue) | **bug** | Groq 端点在历史记录包含 `reasoning_content` 时返回错误 | 需要在多模型回退或模型切换场景下保证 Groq 能正常工作 | https://github.com/HKUDS/nanobot/issues/7019 |
| **#7030** (Issue) | **UI bug** | 顶部工具栏的 tooltip 在鼠标快速切换按钮时残留，导致误导 | 期望 tooltip 能即时消失，提升交互细节的可靠性 | https://github.com/HKUDS/nanobot/issues/7030 |
| **#7023** (PR) | **feature** | “从会话中启动并归档已保存的聊天” 功能 | 让用户能够把一次性任务拆分为独立会话并在完成后归档，提升工作流组织能力 | https://github.com/HKUDS/nanobot/pull/7023 |
| **#7025** (PR) | **UI fix** | 移除不可点击设置行的整行 hover / focus 样式 | 防止用户误以为整行可交互，细化 UI 反馈 | https://github.com/HKUDS/nanobot/pull/7025 |

**分析**：  
- **Groq 兼容性**（#7019）是唯一与后端模型交互相关的高危 Bug，涉及跨模型回退，属于 **核心功能**，社区关注度最高（已有 1 条评论，已被标记为 “bug”）。  
- 两个 UI 细节（tooltip 与非交互行 hover）虽然影响不大，却在 **WebUI** 使用频次极高的区域出现，说明 NanoBot 社区对 **细节体验** 的期待越来越高。  
- 功能请求 **#7023**（保存聊天的启动/归档）得到积极的 PR 讨论，表明用户在实际业务中需要更强的会话管理能力。

---

## 5. Bug 与稳定性  

| 严重程度 | Issue | 简述 | 是否已有对应 Fix PR |
|----------|-------|------|-------------------|
| **高** | #7019 | Groq OpenAI‑compatible endpoint 拒绝含 `reasoning_content` 的 assistant 消息，导致回退模型失效 | 暂未有对应 PR，正在跟踪中 |
| **中** | #7030 | 顶部工具栏 tooltip 残留显示 | 暂无对应 PR（可能在后续 UI 修复中合并） |
| **低** | （无） | — | — |

> 其余已关闭的 Bug（如 #7021、#7010 等）均已通过 PR 合并得到修复，未再出现回归。  

---

## 6. 功能请求与路线图信号  

| 需求 | 来自 Issue / PR | 关联实现进度 | 可能纳入的里程碑 |
|------|----------------|--------------|------------------|
| **多模型回退时的 Groq 兼容** | Issue #7019 | 尚无实现 PR，已标记 `bug`，预计在下周的 **v0.12.0** 前解决（如果模型回退是近期 roadmap） |
| **会话启动 & 归档功能** | PR #7023（未合并） | PR 已打开，优先级为 **p2**，预计在 **下一个功能迭代**（v0.13.0）合并 |
| **Top‑Bar Tooltip 正确消失** | Issue #7030 | UI 细节修复需求，可能在 **#7025**（统一 UI 行 hover）后统一处理 |
| **保存聊天的快捷入口** | PR #7023 | 与 **#7017** 合并的 UI 重构相契合，后续可以在同一发布周期内一起交付 |
| **文档/社区入口更新** | PR #7026 | 已合并，为社区活跃度提供支撑，属于 **维护/文档** 类工作 |

**路线图建议**：  
- **短期（1‑2 周）**：优先解决 #7019（后端兼容）与 #7030（tooltip）两项阻塞用户关键路径的 Bug。  
- **中期（3‑4 周）**：合并 #7023（会话启动/归档）以及相关 UI 微调（#7025、#7024），形成一次“会话管理”功能发布。  
- **长期**：继续围绕 **性能**（#7020、#7014）和 **安全/权限**（#7011）做细化，保持每月一次的稳定版发布节奏。

---

## 7. 用户反馈摘要  

- **模型回退可靠性**：在 Issue #7019 中，用户明确指出在使用 Groq 作为 fallback 时，历史记录中的 `reasoning_content` 导致请求失败，影响业务连续性。  
- **交互细节**：Issue #7030 以及 PR #7025 中的评论透露，用户在高频操作的 Toolbar 中对残留 tooltip 与误导性 hover 效果非常敏感，期待更“干净”的视觉反馈。  
- **文件附件体验**：PR #7015 的合并受到了多位用户的赞扬，尤其是对真实文件名的显示与非文本预览的限制，大幅提升了文档共享的可用性。  
- **性能感知**：合并的 #6997、#7014、#7020 在用户报告中被提及为“聊天列表打开更快”、“长消息不再卡顿”，表明性能优化直接转化为正向使用体验。  

总体来看，**核心功能的可靠性** 与 **细节 UI 的打磨** 是当前用户最关注的两大方向。

---

## 8. 待处理积压  

| 编号 | 类型 | 状态 | 说明 |
|------|------|------|------|
| **#7019** | Bug (Groq) | Open | 高优先级后端兼容问题，未见对应 PR。 |
| **#7030** | UI Bug (tooltip) | Open | UI 细节缺陷，可能在后续统一 UI 修复 PR 中合并。 |
| **#7023** | Feature (saved‑chat start/archival) | Open | 已有 PR，仍在审阅中，需快速通过以满足需求。 |
| **#7025** | UI Fix (settings row hover) | Open | 已提交 PR，等待审查合并。 |
| **#7024** | UI Fix (capsule alignment) | Open | 与 NAN‑639 关联，已提交 PR，待合并。 |
| **#7022** | UI Fix (top‑bar breadcrumb centering) | Open | PR 已提交，审查中。 |

> **建议**：维护者可在本周内优先审阅 #7019 与 #7030，以解除阻塞关键功能；随后集中合并 #7023、#7025、#7024，以完成本轮 UI/UX 改进的闭环。

---

### 结论
NanoBot 今日在 **功能完善**、**性能调优** 与 **文档维护** 上取得显著进展，整体健康度良好。唯一的风险是 **Groq 兼容性 Bug** 尚未得到修复，建议提升审查优先级。若在下周完成上述待处理 PR，项目将进入一个更稳健且具备可观新功能的发布窗口。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目日报（2026‑12‑07）

> **数据来源**：GitHub 仓库 `sipeed/picoclaw`（过去 24 h）  
> **统计**：Issues 5（全部新建/活跃），PR 2（1 合并/关闭，1 待合并），无新 Release。

---

## 1. 今日速览  
- 项目在过去一天内出现 **5 条新 Issue**，全部为活跃讨论，说明社区需求与潜在 bug 正在集中暴露。  
- 只有 **1 条 PR** 处于打开状态，另一条已完成合并（`#2810`），合并工作主要是上游同步，表明核心代码库的 **维护节奏相对平缓**。  
- 关键的社区热点是 **维护者缺失**（Issue #3417），以及 **安全 Guard 与文件路径检查** 的多个 bug 报告，提示项目在 **安全/可靠性** 方面仍有改进空间。  
- 整体活跃度 **中等偏上**（7 条评论最高），但缺少正式的版本发布，项目仍处于 **需求收敛 → 稳定化** 阶段。

---

## 2. 版本发布  
> 本日 **无新 Release**，因此本节略。

---

## 3. 项目进展  

| PR | 状态 | 关键贡献 | 对项目的意义 |
|----|------|----------|--------------|
| **#2810** (已关闭) | 合并 | 将 1,095 条上游 commits 同步至 `main`，并 forward‑port 了 6 条自定义改动 | 为后续功能迭代提供最新代码基线，解决了长期分支漂移的问题。 |
| **#3471** (打开) | 待合并 | 新增 `llmtr` 作为 OpenAI‑compatible 提供商 | 为用户接入 LLMTR 大语言模型打开了渠道，提升了 **多模型生态** 的兼容性。 |

> **进度评估**：合并工作已基本完成，唯一待合并的 PR 仍在审查阶段（暂无评论），说明 **功能迭代速度受限于审查资源**，但核心代码已保持最新。

---

## 4. 社区热点  

| 编号 | 类型 | 标题 | 评论数 | 关键诉求 | 链接 |
|------|------|------|--------|----------|------|
| **#3417** | Issue (OPEN) | **[Notice] Active Fork & Continued Maintenance** | **7** | 社区对原仓库维护停滞不满，提出自行 Fork 并持续维护的方案。 | [GitHub Issue #3417](https://github.com/sipeed/picoclaw/issues/3417) |
| **#3487** | Issue (OPEN) | **WhatsApp Business Cloud API (official Meta) channel** | 0 | 需求官方 WhatsApp Business API 替代当前非官方实现，提升企业级接入可靠性。 | [GitHub Issue #3487](https://github.com/sipeed/picoclaw/issues/3487) |
| **#3480** | Issue (OPEN) | **Guards cover less than the docs suggest** | 1 | 报告安全 Guard 对 MCP 工具、文件编辑等场景的失效，可能导致安全风险。 | [GitHub Issue #3480](https://github.com/sipeed/picoclaw/issues/3480) |

**分析**  
- **维护焦虑**（#3417）是当前最热的话题，说明社区对项目长期可用性有强烈期待。  
- **官方渠道需求**（#3487）反映出用户希望在商业场景（WhatsApp Business）使用更可靠、受支持的接口。  
- **安全 Guard 漏洞**（#3480）引发技术层面的担忧，可能阻碍在安全合规环境中的部署。

---

## 5. Bug 与稳定性  

| 编号 | 严重程度 | 简要描述 | 是否已有 Fix PR | 链接 |
|------|----------|----------|----------------|------|
| **#3480** | 高 | Guard 对 MCP 工具、`edit_file`/`append_file`、exec 引号等失效，导致安全策略被绕过。 | 无（仅 Issue） | [#3480](https://github.com/sipeed/picoclaw/issues/3480) |
| **#3479** | 中 | `restrict_to_workspace: true` 未能阻止通过 symlink、.git 指针等方式访问工作区外文件。 | 无 | [#3479](https://github.com/sipeed/picoclaw/issues/3479) |
| **#3481** | 中 | 需要在 MCP 工具中支持 **exact‑name** 调用，以避免意外触发错误的工具。 | 无 | [#3481](https://github.com/sipeed/picoclaw/issues/3481) |

> **处理建议**：优先安排对 Guard 漏洞（#3480）进行安全审计并发布补丁；随后处理工作区路径检查（#3479）以防止潜在的路径逃逸。  

---

## 6. 功能请求与路线图信号  

| 编号 | 类型 | 需求概述 | 与现有 PR 的关联 | 可能进入下一版本的概率 |
|------|------|----------|-------------------|------------------------|
| **#3487** | Feature | 官方 WhatsApp Business Cloud API 集成 | 与现有 `pkg/channels/whatsapp*` 代码结构相匹配，需新增 OAuth / Webhook 支持。 | 中等（受社区需求驱动） |
| **#3481** | Feature | 允许 **exact‑name** 调用延迟加载的 MCP 工具 | 与工具调用框架改动有关，暂无对应 PR。 | 低‑中（实现成本相对较小） |
| **#3471** (PR) | Feature | 添加 `llmtr` 作为 OpenAI‑compatible 提供商 | 已提交 PR，等待审查。 | 高（已在 PR 阶段） |

> **路线图提示**：在下一次发布（预计 Q1 2027）可重点关注 **官方渠道接入**（WhatsApp Business）和 **多模型提供商**（LLMTR），同时同步发布 **安全 Guard 修复**。

---

## 7. 用户反馈摘要  

- **维护不确定性**：Issue #3417 中多位用户表达对原仓库停更的失望，期待有人继续维护或正式迁移到社区 Fork。  
- **安全顾虑**：#3480、#3479 报告的 Guard 漏洞让使用者担心在生产环境中出现文件泄露或恶意代码执行。  
- **渠道可靠性**：#3487 透露用户在企业级业务（客服、营销）中需要官方 WhatsApp API，以避免非官方桥接的不稳定。  
- **兼容性需求**：#3481 说明用户在资源受限设备上（旧 Android 手机）希望通过 **exact‑name** 方式精确控制工具调用，提升模型推理的可预测性。

总体来看，**用户对项目的安全、稳定和官方渠道支持的期待最为强烈**，而对维护者的可持续性也表现出显著关注。

---

## 8. 待处理积压  

| 编号 | 类型 | 状态 | 逾期天数（自创建） | 关键点 |
|------|------|------|-------------------|--------|
| **#3479** | Bug | OPEN (stale) | 38 天 | 工作区路径检查失效，影响安全合规。 |
| **#3480** | Bug | OPEN (stale) | 38 天 | Guard 失效，涉及多种工具调用。 |
| **#3481** | Feature | OPEN (stale) | 38 天 | exact‑name 调用需求，用户真实使用场景。 |
| **#3487** | Feature | OPEN | 1 天 | 官方 WhatsApp Business API，商业需求强。 |
| **#3471** | PR | OPEN (stale) | 23 天 | LLMTR provider，已提交但缺乏审查。 |
| **#3417** | Notice | OPEN | 62 天 | 社区 Fork 与维护计划，需官方或核心维护者给出官方回应。 |

> **建议**：维护者可在本周内对 **#3417** 给出官方立场（接受 Fork、转移维护权或指派新维护者），并优先审查 **#3471** 与 **#3487**，同步安排 **#3479 / #3480** 的安全修复，以提升项目健康度。

--- 

*本日报基于 GitHub 实时数据生成，供项目维护者、贡献者与社区参考。*

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw 项目动态日报**  
*时间：2026‑12‑07*  

| 统计 | 结果 |
|------|------|
| Issues（24 h） | 2 新/活跃，0 已关闭 |
| Pull‑Requests（24 h） | 1 待合并，0 已合并/关闭 |
| Releases | 0 |

> 数据来源：GitHub API（截至 2026‑12‑07 00:00 UTC）

---

## 1. 今日速览  
NanoClaw 在本日保持 **轻量级活跃**：仅有两条新 Issue 与一条未合并 PR。整体社区参与度低，缺少新的功能或大规模 Bug 修复。项目的代码库状态保持稳定，但没有显著的进展或版本更新。  

> 维护者可关注 **#4640**（Claude 会话恢复）和 **#4642/4641**（错误处理与 .env 读取）这三条最紧迫的线索，以提升用户体验和降低报错率。

---

## 2. 版本发布  
无新版本发布；请关注未来的 **release** 通知，确保在更新前检查破坏性变更与迁移说明。

---

## 3. 项目进展  
- **#4640**（PR）由 **sanketpatel32** 提交，目标是“recover Claude sessions after safeguard refusals”。目前 PR 处于 **OPEN** 状态，尚未合并。此更改可避免因一次 Claude “拒绝”导致后续所有交互失效，提升聊天连续性。  
- **无 PR 合并**：截至 2026‑12‑07，项目没有任何 PR 被合并或关闭，意味着所有功能与 Bug 修复仍在讨论/等待评审阶段。

---

## 4. 社区热点  
| 讨论 | 说明 | 链接 |
|------|------|------|
| **#4642** | 关键 bug：`onecli` 在首次启动时将所有错误错误地归类为默认密码错误，导致 API 失真。 | <https://github.com/nanocoai/nanoclaw/issues/4642> |
| **#4641** | 功能请求：在首次设置期间从 `.env` 读取配置并预填对话框，降低用户重复输入成本。 | <https://github.com/nanocoai/nanoclaw/issues/4641> |
| **#4640** | PR 讨论：恢复 Claude 会话，防止安全防护拒绝“污染”后续对话。 | <https://github.com/nanocoai/nanoclaw/pull/4640> |

> 以上三条议题是本日最活跃且讨论最深入的线索，反映了用户对错误处理精确性和环境配置自动化的迫切需求。

---

## 5. Bug 与稳定性  
| 级别 | 说明 | 状态 | 关联 PR |
|------|------|------|---------|
| **中等** | `onecli` 错误归类为默认密码错误（#4642） | 未修复 | – |
| **低** | `.env` 文件在首次启动期间未被读取（#4641） | 未修复 | – |

> 目前尚未出现新的崩溃或回归。所有 Bug 仍待维护者进一步确认与修复。

---

## 6. 功能请求与路线图信号  
1. **`.env` 自动读取**（#4641） – 直接影响用户体验，建议在下一版本（如 0.7.0）中实现环境变量预填功能。  
2. **错误信息细粒度化**（#4642） – 对错误分类进行精细化处理，建议作为 0.7.0 的 Bug 修复。  
3. **Claude 会话恢复**（#4640） – 提升聊天稳定性，属于关键功能，若合并后将直接进入下一版本。  

> 以上请求均已进入讨论阶段，若能在本月内合并将显著提升项目质量。

---

## 7. 用户反馈摘要  
- **痛点**：用户在首次运行时需要频繁手动输入配置，且错误信息不够精确。  
- **使用场景**：多位用户在使用 `onecli` 时遇到“默认密码错误”提示，实际错误与密码无关。  
- **满意/不满意**：目前项目仍保持基本功能，但缺乏自动化与精准错误反馈，导致用户对稳定性的担忧。

---

## 8. 待处理积压  
| 主题 | 说明 | 重要度 | 链接 |
|------|------|--------|------|
| **#4642** | 关键错误处理 Bug | 高 | <https://github.com/nanocoai/nanoclaw/issues/4642> |
| **#4641** | 环境配置自动化需求 | 中 | <https://github.com/nanocoai/nanoclaw/issues/4641> |
| **#4640** | Claude 会话恢复 PR | 高 | <https://github.com/nanocoai/nanoclaw/pull/4640> |

> 这三条线索为长期维护者的重点关注对象。建议安排评审、分配 PR 或者优先处理以防止项目进一步停滞。

---

**结论**  
NanoClaw 本日维持基本稳定，但缺乏新功能或 Bug 修复的推动。项目健康度维持在 **低活跃** 水平。维护者需要加快评审与合并进度，尤其是处理错误信息和环境配置自动化等用户痛点，以提升整体使用体验并防止用户流失。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

**IronClaw 项目动态日报 – 2026‑12‑07**

---

### 1️⃣ 今日速览  
- 仅有 **1 条** 公开 Issue（#8176）在本日创建/更新。  
- PR 活动为 0（无提交、合并或关闭）。  
- 未发布新版本。  
- 整体活跃度相对低，但项目仍在持续维护。  
- 链接：[`github.com/nearai/ironclaw`](https://github.com/nearai/ironclaw)

---

### 2️⃣ 版本发布  
- 本日未发布任何新版本，故此部分略去。  

---

### 3️⃣ 项目进展  
- 本日无 PR 合并/关闭，项目在功能或 Bug 修复方面未有实质进展。  
- 维护工作主要集中在 Issue 处理与社区反馈。  

---

### 4️⃣ 社区热点  
- **Issue #8176**（[链接](https://github.com/nearai/ironclaw/issues/8176)）  
  - **标题**：feat: add OpenAny as a built‑in OpenAI‑compatible LLM provider  
  - **作者**：siopenany，创建时间 2026‑12‑06。  
  - **诉求**：将 OpenAny（B2A Gateway）纳入官方提供者目录，以支持一键调用多种模型、数据 API 与工具。  
  - **讨论情况**：目前暂无评论，但其被标记为 “OPEN”，说明社区已开始关注此功能。  

---

### 5️⃣ Bug 与稳定性  
- 未在本日内报告任何 Bug、崩溃或回归。  
- 维护团队可关注历史 Issue 中的长期遗留问题。  

---

### 6️⃣ 功能请求与路线图信号  
- **OpenAny 集成**：此功能请求表明社区对 B2A 网关的需求正在增长，若后续 PR 对该需求提供实现，极可能成为下一版本的核心功能。  
- 未来版本建议优先评估此功能的实现成本与社区需求度，以决定是否纳入路线图。  

---

### 7️⃣ 用户反馈摘要  
- 仅有 Issue #8176 的单条反馈，体现：
  - 用户希望将 OpenAny 视为首席 LLM 提供者，说明现有提供者列表缺乏多样性。  
  - 对一键化模型与工具接入的需求强烈，暗示项目在兼容性与集成方面还有提升空间。  

---

### 8️⃣ 待处理积压  
- 目前本日数据仅展示一条新 Issue，未发现长期未响应的 Issue 或 PR。  
- 维护者可通过 `issues/closed` 与 `issues/labels` 进一步检查历史遗留问题。  
- 建议定期审查 `backlog` 目录或未分配标签的 Issue，确保高优先级任务不被遗漏。  

---

**结语**  
- IronClaw 在本日保持低但持续的活跃度。  
- OpenAny 功能请求是当前社区关注的焦点，值得在后续版本中优先评估。  
- 建议保持对 Issue #8176 的关注，并及时评估实现路径，以提升项目生态与用户满意度。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报 (2026-12-07)

## 1. 今日速览
LobsterAI 项目今日整体活跃度处于**低位**，过去 24 小时内仅产生 1 条 Issue 更新和 1 条 PR 更新，无新版本发布。
当前的核心焦点集中在**桌面端会话稳定性**问题的排查与修复上，特别是由于插件机制导致的回合归属失败问题。
开发团队正在处理一个高优先级的阻断性 Bug（#3306），并已提交对应的修复 PR（#3307），项目处于“问题暴露-即时修复”的正常维护节奏中。
虽无大规模社区互动，但针对性问题的快速响应（Bug 与 Fix 同日出现）表明维护者对核心链路稳定性保持高度关注。

## 2. 版本发布
*无新版本发布。*

## 3. 项目进展
今日无已合并或关闭的 PR。
有一个待合并的 PR **#3307 [`fix(dsh): settle desktop turns that contain plugin-injected context`]** 正在进行审核中。该 PR 旨在解决插件注入上下文导致的会话状态混乱问题，是今日项目推进的核心技术动作，预计合并后将显著改善桌面端的连续对话体验。
- 链接: [PR #3307](https://github.com/netease-youdao/LobsterAI/pull/3307)

## 4. 社区热点
今日社区总体沉默，无高热度讨论。
唯一的活跃条目为 **Issue #3306** 和对应的 **PR #3307**，均由内部测试团队 (`dcn-autotest-team`) 发起，属于**内部QA/开发闭环**流程，未涉及外部用户的大规模讨论或舆论热度。
- Issue 链接: [Issue #3306](https://github.com/netease-youdao/LobsterAI/issues/3306)
- PR 链接: [PR #3307](https://github.com/netease-youdao/LobsterAI/pull/3307)

## 5. Bug 与稳定性
今日报告了 1 个严重稳定性 Bug，且已有对应 Fix 在途：

*   **[Critical] 桌面端会话每条只能发送一次消息，Run 卡在 reconciling** 
    *   **状态**: Open
    *   **严重程度**: 高 (阻断核心功能)
    *   **现象**: 桌面端连续对话时，第一条消息执行正常，但第二条发送失败，提示“任务执行或模型设置尚未确认”。主进程日志显示 `Blocked by pending recovery`，状态为 `reconciling`。
    *   **根因分析**: 插件（Cordis）注入的上下文行被 `inspectRemoteTurn()` 错误地归类为 `foreignInput`，导致回合状态未能正确从 `reconciling` 结算为 `completed`。
    *   **Fix 状态**: **是，已有 PR #3307 正在修复此问题。**
    *   链接: [Issue #3306](https://github.com/netease-youdao/LobsterAI/issues/3306)

## 6. 功能请求与路线图信号
今日无明确的新功能请求（Feature Request）。
现有的 PR #3307 表明，**“插件上下文与核心会话状态机的兼容性及稳定性”** 是当前路线图中的隐性优先项。随着插件生态的引入，会话底层的状态同步逻辑正成为架构瓶颈，预计后续版本将持续聚焦于加固桌面端多轮对话的可靠性。

## 7. 用户反馈摘要
今日无外部用户评论。
唯一有价值的信息来自内部团队报告，揭示了一个典型的用户痛点场景：**用户在桌面端进行多轮连续对话时，若涉及插件召回（Recall）上下文，极易出现“卡死”或“无法继续发送”的情况。** 这解释了为何部分用户可能反馈“软件每隔一条消息就需要重启或新建任务”，确认这是系统性 Bug 而非个案。

## 8. 待处理积压
*基于单条数据无法评估长期积压情况，但需注意：*
当前 PR #3307 处于 Open 状态。鉴于该 Bug 严重阻碍桌面端核心体验，建议维护者**优先审核并合并**此 PR，或尽快发布 Hotfix 版本，以减少潜在外部用户遭遇该阻断性问题的概率。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报 (2026-12-07)

## 1. 今日速览
**活跃度评估：极高（安全加固与核心功能修复密集期）**
过去24小时内，Moltis 项目展现出极高的开发活跃度，共新增 **10** 个待合并 PR 和 **4** 个活跃 Issue，无新版本发布。今日核心主题围绕**安全边界深化**（API Key 作用域、SSRF攻防、无沙盒执行加固）和**核心能力修复**（TLS/WebSocket 兼容性、MCP协议版本协商、GPT-6.2 提示缓存）展开。值得注意的是，今日提交的 PR 数量是 Issue 数量的2.5倍，且大部分 PR 均对应近期报告的具体 Bug，表明维护团队正在快速响应社区反馈，处于高强度的“修复冲刺”阶段。

## 2. 版本发布
无

## 3. 项目进展
由于今日暂无 PR 被合并，以下列出具体的**关键进展（Pending PRs）**，这些 PR 代表了项目即将落地的重大变更：

*   **安全架构全面加固**：由作者 `penso` 提交的一系列 PR 构成了今日最显著的进展。
    *   **[PR #1343](https://github.com/moltis-org/moltis/pull/1343)** 将 API Key 的作用域（Scope）强制执行扩展到 Auth、REST、GraphQL 及终端路由，确保低权限密钥（如 `operator.read`）无法越权。
    *   **[PR #1341](https://github.com/moltis-org/moltis/pull/1341)** 针对 `process`、`mcp` 和 `hooks` 三个绕过沙盒的主机执行路径进行了加固，引入 `ApprovalManager` 进行审批门控。
    *   **[PR #1342](https://github.com/moltis-org/moltis/pull/1342)** 强化了 SSRF 防护（含 IPv6 过渡地址验证）、受限主机沙盒及 SVG 媒体处理安全。
    *   **[PR #1335](https://github.com/moltis-org/moltis/pull/1335)** 修复了 `ExecTool` 中通过 shell 链式命令绕过白名单的检查逻辑漏洞。
*   **企业级集成与协议标准化**：
    *   **[PR #1337](https://github.com/moltis-org/moltis/pull/1337)** 实现了 MCP 协议版本的动态协商（支持 `2025-11-25` 及向下兼容），解决了此前因硬编码旧版本导致无法连接现代 MCP 服务器（如 Basecamp）的问题。
    *   **[PR #1336](https://github.com/moltis-org/moltis/pull/1336)** 正式启用 GPT-6.2 模型的 Prompt Caching 功能，并原生支持 OpenAI GPT-6，显著降低长上下文成本。
*   **通信通道策略修正**：
    *   **[PR #1340](https://github.com/moltis-org/moltis/pull/1340)** 修正了 Channel-bound 会话的消息投递逻辑，确保 Web/Cron/Webhook 等非网关发起的轮次不会绕过聊天访问策略直接推送到频道，同时保留了 Matrix 1:1 DM 的分类。

## 4. 社区热点
今日最活跃且讨论度较高的议题集中在连接稳定性与模型使用体验上：

*   **[Issue #245: TLS ALPN 导致 WebSocket 无法升级](https://github.com/moltis-org/moltis/issues/245)**
    *   **状态**：Open | **评论**：2 | **链接**：[Issue #245](https://github.com/moltis-org/moltis/issues/245)
    *   **分析**：这是今日活跃度最高的 Issue。用户 `P2Chill` 指出由于 TLS 配置中 `h2` 优先于 `http/1.1`，导致新浏览器连接时 WebSocket 升级请求返回 405 错误。这是一个影响所有启用 TLS 的部署环境的**阻断性问题**。虽然已有对应 PR (#1334) 提出修复，但用户在 Issue 中的反馈表明该问题在频繁刷新页面场景下极易触发，严重影响实时交互体验。
*   **[Issue #1332: OpenAI-Codex 提供商 Prompt Cache 命中率极低](https://github.com/moltis-org/moltis/issues/1332)**
    *   **状态**：Open | **评论**：1 | **链接**：[Issue #1332](https://github.com/moltis-org/moltis/issues/1332)
    *   **分析**：用户 `leidxio` 报告在 GPT-6.2 模型下，即使前缀完全相同，Prompt Cache 也几乎不命中。这直接关系到昂贵模型 API 的成本控制。该 Issue 迅速关联到了今日提交的 PR #1336，显示出社区对性能优化和高成本模型支持的高度关注。

## 5. Bug 与稳定性
今日暴露出的 Bug 主要集中在**安全边界绕过**和**网络协议兼容性**两个高危领域：

| 严重程度 | 描述 | 负责人/状态 | 对应修复 PR | 链接 |
| :--- | :--- | :--- | :--- | :--- |
| **严重 (Critical)** | **API Key 作用域未全局强制执行**：低权限密钥可能在 GraphQL 或 REST 端点越权访问。 | `penso` (PR Open) | [PR #1343](https://github.com/moltis-org/moltis/pull/1343) | [PR #1343](https://github.com/moltis-org/moltis/pull/1343) |
| **严重 (Critical)** | **无沙盒主机执行路径绕过**：`process`、`mcp`、`hooks` 工具可绕过 exec-approval 机制。 | `penso` (PR Open) | [PR #1341](https://github.com/moltis-org/moltis/pull/1341) | [PR #1341](https://github.com/moltis-org/moltis/pull/1341) |
| **高 (High)** | **TLS/WebSocket 兼容性故障**：ALPN 协议协商错误导致新连接 WS 升级失败 (405)。 | `penso` (PR Open) | [PR #1334](https://github.com/moltis-org/moltis/pull/1334) | [Issue #245](https://github.com/moltis-org/moltis/issues/245) |
| **高 (High)** | **MCP 协议版本不兼容**：硬编码旧版 MCP 协议导致现代服务器（如 Basecamp）拒绝握手。 | `penso` (PR Open) | [PR #1337](https://github.com/moltis-org/moltis/pull/1337) | [Issue #1326](https://github.com/moltis-org/moltis/issues/1326) |
| **中 (Medium)** | **Channel 访问策略绕过**：非网关轮次投递到 Channel 时忽略了用户的 Chat Access Policy。 | `penso` (PR Open) | [PR #1340](https://github.com/moltis-org/moltis/pull/1340) | [Issue #1303](https://github.com/moltis-org/moltis/issues/1303) |
| **低 (Low)** | **依赖项安全漏洞**：Wasmtime 及 Rust/npm 依赖存在已知安全警报。 | `penso` (PR Open) | [PR #1338](https://github.com/moltis-org/moltis/pull/1338) | - |

## 6. 功能请求与路线图信号
基于今日新增 PR 和 Issue，以下功能/改进极有可能在下一个小版本（Patch/Minor Release）中落地：

1.  **原生 GPT-6.x 支持**：[PR #1336](https://github.com/moltis-org/moltis/pull/1336) 不仅修复了 Cache 问题，还明确提及“native OpenAI GPT-6 support”。这表明 Moltis 正在紧密跟进 OpenAI 最新的模型系列，确保第一时间提供最佳支持。
2.  **严格的多租户/权限隔离**：[PR #1340](https://github.com/moltis-org/moltis/pull/1340) 和 **[PR #1343](https://github.com/moltis-org/moltis/pull/1343)** 的信号表明，项目路线图中“安全与合规”被提升到了极高优先级。未来版本将致力于消除不同 Session/Channel 间的策略泄漏，以及细粒度的 API Key 控制。
3.  **MCP 生态全面兼容**：[PR #1337](https://github.com/moltis-org/moltis/pull/1337) 引入的版本协商机制意味着 Moltis 不再局限于特定的 MCP 实现版本，而是试图成为“万能 MCP 客户端”，这将扩大其可集成的第三方工具范围。

## 7. 用户反馈摘要
从今日 Issue 的评论和描述中提炼的用户痛点：

*   **痛点一：实时连接的不稳定性 (TLS/WS)**
    *   *用户原意*：“Existing tabs survive... but page refresh breaks it.” (Issue #245)
    *   *解读*：用户对 WebSocket 连接的持续性要求很高，尤其是刷新页面或开启新标签页时的重新握手成功率。当前的实现会导致“时好时坏”的体验，严重影响生产环境信任度。
*   **痛点二：高阶模型的隐性成本**
    *   *用户原意*： “Prompt caching almost never hits... identical prefix.” (Issue #1332)
    *   *解读*：使用 GPT-6.2 等大模型的用户对 Token 成本非常敏感。由于缺乏有效的 Cache Key 传递，用户每次请求都像是在支付全价，这导致了强烈的抱怨。
*   **痛点三：企业/团队使用的策略复杂性**
    *   *用户原意*： “delivered to the channel, bypassing the account's chat access policy.” (Issue #1303)
    *   *解读*：在使用 Channel（如 Matrix/Discord）进行多角色协作时，用户发现基于角色的访问控制（RBAC）存在逻辑漏洞，非预期接收到了本应被拦截的消息，存在数据泄露风险。

## 8. 待处理积压
虽然今日活跃度极高，但以下几点需要维护者持续关注，防止在大量 PR 合并后出现回归或遗漏：

1.  **安全 PR 的回归测试**：今日提交的 5+ 个安全相关 PR（#1335, #1338, #1340, #1341, #1342, #1343）涉及核心认证和执行路径。**风险**：如此大规模的安全加固极易引入功能回归（例如：正常的执行被误判为危险从而被拦截）。建议在合并前特别审查 `ExecTool` 和 `ProcessTool` 的正常用例测试覆盖率。
2.  **Issue #245 的彻底性**：虽然 [PR #1334](https://github.com/moltis-org/moltis/pull/1334) 限制了 ALPN 为 HTTP/1.1 以修复 WS，但这意味着 **放弃了 HTTP/2 的性能优势**（多路复用）。需确认这在 Moltis 的典型负载下是否可接受，或者是否有更优雅的“双栈”支持方案。如果长期不支持 H2，可能需要更新文档告知用户性能预期。
3.  **依赖升级的影响面**：[PR #1338](https://github.com/moltis-org/moltis/pull/1338) 升级了 Wasmtime。Wasm 运行时是许多隔离功能的基础，大版本跳跃（36.0.9 -> 36.0.24）需确保现有的 Wasm 插件/工具兼容性未受影响。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw (QwenPaw) 项目动态日报 | 2026-12-07

## 1. 今日速览

今日 CoPaw 项目社区呈现**高开发活跃度、零合并/零发布**的状态。过去 24 小时内，共有 **13 条 Issue 更新**和 **20 条 Pull Request 更新**，但**未合并任何 PR**，也**无新版本发布**。

项目的核心关注点集中在 **Windows 平台适配**（文件路径损坏、编码乱码）、**QQ 渠道插件稳定性**、**数据库迁移严重膨胀 Bug**，以及 **Console WebUI 的加载性能与渲染优化**。需要注意的是，由于 CI 工作流出现系统性故障，目前 PR 的自动化测试和合并流程受到了客观阻碍。

---

## 2. 项目进展

今日虽然没有 PR 正式合并（Merged），但开发者提交并更新了一批高质量的修复与功能 PR，重点解决历史遗留 Bug 和体验问题：

*   **配置热重载修复**：PR [#9094](https://github.com/agentscope-ai/CoPaw/pull/9094) 解决了嵌入配置保存后热重载失败（HTTP 200 但实际未生效）的问题，修补了 Issue [#8969](https://github.com/agentscope-ai/CoPaw/issues/8969)。
*   **Console 性能与加载加速**：PR [#9081](https://github.com/agentscope-ai/CoPaw/pull/9081) / [#9083](https://github.com/agentscope-ai/CoPaw/pull/9083) 扩展了中间件压缩逻辑，对前端 JS/CSS 静态资源开启 Gzip 压缩，大幅降低首屏体积（原 bundle 约 2MB）。
*   **UI 状态与细化体验修复**：PR [#9097](https://github.com/agentscope-ai/CoPaw/pull/9097) 恢复了标签页 Favicon 的运行/未读状态指示点（修复 [#9096](https://github.com/agentscope-ai/CoPaw/issues/9096)）；PR [#9092](https://github.com/agentscope-ai/CoPaw/pull/9092) 优化了工具卡片标题栏高度抖动问题。
*   **浏览器与环境兼容性**：PR [#9091](https://github.com/agentscope-ai/CoPaw/pull/9091) 修复了 Linux 桌面下 URL Handler（如 `kfmclient`）被误识别为 Chromium 导致的 Playwright 启动失败；PR [#9088](https://github.com/agentscope-ai/CoPaw/pull/9088) 修正了 Wait Handler 中显式 `timeout=0` 被误替换为 30 秒默认值的问题。

---

## 3. 社区热点

今日讨论度最高、暴露影响面最大的议题如下：

1.  **数据库迁移严重膨胀（30倍体积）**：[Issue #9061](https://github.com/agentscope-ai/CoPaw/issues/9061) 报告在升级至 `2.3.1-beta.2` 后，长轮询实例的 SQLite 存储从原本的 203 MB 暴涨至 **6.0 GB**（单个对话 DB 达 5.7 GB）。这表明新的 per-chat transcript 迁移逻辑存在数据重复写入或转录膨胀逻辑，严重威胁长生命周期实例的存储空间。
2.  **CI 自动化构建全线瘫痪**：[Issue #9095](https://github.com/agentscope-ai/CoPaw/issues/9095) 指出自 12月2日 起，所有 `pull_request_target` 工作流均以 `startup_failure` 且 0 jobs 失败，导致 GitHub Actions 检查无法通过，直接阻碍了 PR 的审核与合并流程。
3.  **Windows + 渠道（Channel）集成的多重痛点**：Windows 用户集中的反馈触发了多个严重体验 Bug，包括文件路径解析错误导致服务崩溃、QQ 模块静默丢弃群消息等。

---

## 4. Bug 与稳定性

按严重程度排查今日新增/活跃的 Bug：

### 🔴 严重 (Critical)
*   [#9061](https://github.com/agentscope-ai/CoPaw/issues/9061) **[2.3.1b2] Transcript 存储膨胀 ~30倍**：203MB 数据库升级后暴涨至 6GB。*(暂无 Fix PR)*
*   [#9095](https://github.com/agentscope-ai/CoPaw/issues/9095) **CI `pull_request_target` 工作流启动失败**：阻塞所有 PR 分支保护检查。*(暂无 Fix PR)*
*   [#9098](https://github.com/agentscope-ai/CoPaw/issues/9098) **渠道发送失败直接取消整个 Agent Turn**：当底层消息发送失败（如网络中断），生成的回答全部丢失。*(暂无 Fix PR)*

### 🟡 中高 (High / OS Specific)
*   [#9100](https://github.com/agentscope-ai/CoPaw/issues/9100) **Windows 环境下 `send_file_to_user` 路径损坏**：`\\?\` 前缀被转义成 `/?/` 且传递了暂存目录而非文件。*(暂无 Fix PR)*
*   [#9101](https://github.com/agentscope-ai/CoPaw/issues/9101) **QQ 渠道在 `require_mention=true` 时静默丢弃群消息**。*(暂无 Fix PR)*
*   [#9077](https://github.com/agentscope-ai/CoPaw/issues/9077) **`agent2api` 提供商 Token 字段为 null 时抛出 ValidationError**。*(暂无 Fix PR)*
*   [#8969](https://github.com/agentscope-ai/CoPaw/issues/8969) **保存 Channel 配置后无法热重载 Scroll workspace**。**[已有 Fix PR #9094]**

### 🟢 普通 (Medium / UI)
*   [#9102](https://github.com/agentscope-ai/CoPaw/issues/9102) **Windows 下 `runner_process` 插件无日志且 stderr 非 ASCII 乱码**。*(暂无 Fix PR)*
*   [#9103](https://github.com/agentscope-ai/CoPaw/issues/9103) **Console 页面宽 Markdown 表格裁剪/截断非表格正文**。*(暂无 Fix PR)*
*   [#9096](https://github.com/agentscope-ai/CoPaw/issues/9096) **浏览器 Tab Favicon 的运行状态指示器倒退缺失**。**[已有 Fix PR #9097]**

---

## 5. 功能请求与路线图信号

从 Issue 和 PR 中可观察到的下一阶段演进信号：

*   **欢迎页与品牌个性化定制**：PR [#9082](https://github.com/agentscope-ai/CoPaw/pull/9082) 增加了设置中心里的第一个欢迎外观设置页，允许用户

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报（2026-12-07）

## 1. 今日速览
过去 24 小时内，ZeroClaw 项目保持极高的工程活跃度。在无新版本发布的情况下，社区集中进行了底层架构治理与安全性重构。数据统计显示，过去 24 小时共更新 **20 条 Issues**（其中 7 条已解决关闭）以及 **50 条 Pull Requests**（33 条待合并，17 条合并/关闭）。

今日的核心焦点集中在 **凭据安全与 Vault 集中化管理**（RFC [#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) 及其衍生 PR 链）、**运行时与会话裁剪的数据安全性修正** 以及 **工具层路径校验漏洞的快速响应**。整体项目健康度良好，重构与 Bug 修复推进稳健。

---

## 3. 项目进展
今日项目团队完成了多项关键修复与边界异常清理，提升了系统鲁棒性和配置兼容性：

- **内存与网络安全防护**：关闭了 [#12045](https://github.com/zeroclaw-labs/zeroclaw/issues/12045)，修复了在抓取用户/模型控制的 URL（如微信、多模态远程图片等）时，在应用大小限制前将整包响应体一次性缓冲至内存的缺陷，避免了潜在的 OOM 风险。
- **SOP 状态机健壮性**：关闭了 [#10316](https://github.com/zeroclaw-labs/zeroclaw/issues/10316)，解决了当步数预算耗尽时，系统可能会将运维人员已接受的“取消（Cancelled）”状态错误重写为“失败（Failed）”的问题。
- **技能与配置鲁棒性**：
  - 关闭了 [#12956](https://github.com/zeroclaw-labs/zeroclaw/issues/12956)，修复了技能创建中断后留下的空目录会导致该技能名称被永久锁定的缺陷。
  - 关闭了 [#12943](https://github.com/zeroclaw-labs/zeroclaw/issues/12943)，修复了无 `schema_version` 的配置文件在 V2→V3 自动升级迁移时将空通道配置误解析为损坏默认别名的问题。
  - 关闭了 [#12649](https://github.com/zeroclaw-labs/zeroclaw/issues/12649)，解决了当未配置对应通道时，通道路由工具仍被注册并触发审批拦截的异常。

---

## 4. 社区热点
今日讨论最热烈的议题主要聚焦于系统安全架构与底层基础设施的演进：

1. **[RFC] 运维托管服务凭据的隔离使用与透明隔离** ([#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422)) - **评论数: 18**
   - **核心讨论**：运维人员希望授权 Agent 执行对特定服务的操作，但绝不能将底层 Auth Token / 凭据泄露给 LLM 上下文、Prompt 或技能文本。社区正围绕凭据代理、作用域授权（Scoped Grants）及 WebUI 写入专用的方案展开深入讨论。
2. **WebUI 写入专用凭据管理与域控密钥引用** ([#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373)) - **评论数: 6**
   - **核心讨论**：作为 RFC [#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) 的落地前端，讨论了在 WebUI 中实现“Write-only”凭据注入与基于工具权限服务器端强制校验的依赖关系。
3. **会话裁剪导致持久化数据永久丢失** ([#11711](https://github.com/zeroclaw-labs/zeroclaw/issues/11711)) - **评论数: 5**
   - **核心讨论**：当 Gateway 会话超出上下文预算时，`session_sqlite.rs` 的历史裁剪会直接在数据库重写并永久删除旧 Turn，社区讨论是否应将其改为逻辑隐藏或独立归档，避免审计轨迹中断。

---

## 5. Bug 与稳定性
今日新增及活跃的严重 Bug 主要涉及工具防护绕过与底层存储逻辑：

- 🔴 **[S2 - 降级] `glob_search` 路径隔离绕过漏洞** ([#13116](https://github.com/zeroclaw-labs/zeroclaw/issues/13116))
  - **描述**：`glob_search` 工具仅通过检测首字符是否为 `/` 或 `\` 来判断绝对路径。导致波浪号扩展（`~/...`）以及 Windows 盘符路径（如 `C:\...`）可以绕过根目录允许清单审查。
  - **修复状态**：已有修复 PR [#13120](https://github.com/zeroclaw-labs/zeroclaw/pull/13120) 正在提交审查。
- 🟠 **[S2 - 降级] 工具参数 Schema 清理破坏逻辑约束** ([#13094](https://github.com/zeroclaw-labs/zeroclaw/issues/13094))
  - **描述**：Provider 在清洗工具参数 Schema 时，若简化存在 `anyOf` 或 `oneOf`，会误杀同级的其他约束条件（如 `type` 约束）。
  - **修复状态**：待领取/处理中。
- 🟠 **[S2 - 降级] 会话历史裁剪丢弃持久化数据** ([#11711](https://github.com/zeroclaw-labs/zeroclaw/issues/11711))
  - **描述**：SQLite 存储层在上下文超出 Budget 时直接执行了物理删除。
  - **修复状态**：待架构设计确定。
- 🟡 **[S3 - 不稳定测试] Windows CI 下的文件锁竞争崩溃** ([#12817](https://github.com/zeroclaw-labs/zeroclaw/issues/12817))
  - **描述**：Windows 环境下的更新测试频繁触发 `OS error 32`（文件共享冲突）。

---

## 6. 功能请求与路线图信号
从今日的 Issue 与 PR 动态可以观察到以下清晰的架构演进信号：

1. **凭据安全与 Vault 体系全面融合**：
   - 开发者 `CastelloBrancoTecnologia` 提交了大量相关 PR，包括 OpenBao 集中凭

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*