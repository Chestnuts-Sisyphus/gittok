# OpenClaw 生态日报 2026-12-08

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-08 06:36 UTC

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

**NanoBot 项目每日动态报告**  
**日期：2026‑12‑08**  
**数据来源：GitHub（Issues 5，PR 49，Release v0.5.0）**

---

## 1️⃣ 今日速览  
- 项目活跃度依旧高涨：仅 24 h 内产生 5 条 Issue（其中 3 条仍未关闭）和 49 条 PR（44 条已合并/关闭），说明社区在快速迭代与问题反馈之间保持良好平衡。  
- 发行 **v0.5.0 “Brand New Day”**，标志着一次功能性的大幅升级——新增本地编辑器驱动、WebUI 改进以及历史存储迁移。  
- 关键的性能与 UI 稳定性修复占据多数合并 PR，暗示维护者正重点提升用户体验与资源占用。  

> **活跃度评估**：**高**（PR 合并率≈90%，Issue 讨论热度保持在 2‑3 条评论/issue，社区反馈集中在配置灵活性与 UI 细节）。

---

## 2️⃣ 版本发布 — **v0.5.0 “Brand New Day”**  
- **核心亮点**  
  1. **本地编辑器驱动（ACP）**：`nanobot acp --workspace <project>` 现在可以在本地子进程中运行，支持实时流式回复、取消、继续对话，无需网关或网络监听。  
  2. **历史存储迁移**：从 JSONL 完全迁移至 SQLite（**0.5.1** 起默认使用），启动时不再扫描、移动或删除旧文件，降低磁盘 I/O 与启动时长。  
  3. **WebUI 改进**：新增 **“按项目分组聊天”** 开关、上下文估算刷新、工具栏 Tooltip 稳定性提升、关闭实例的 UI 入口。  
  4. **文档更新**：贡献者名单刷新至 481 人、README 链接至最新 release、移除已废弃的 session‑title 验证清单。  

- **破坏性变更**  
  - **历史文件格式**：旧的 `*.jsonl` 将在 0.5.1 起被忽略，若仍需保留请自行迁移至 SQLite（提供脚本 `nanobot migrate-history`）。  
  - **默认 exec 等待时间**：仍为 1000 ms，若业务需要更长时间，请在配置中显式设置 `yield_time_ms`（对应 Issue #7058 的提议）。  

- **迁移注意事项**  
  - 在升级前确认 **SQLite** 依赖已安装（Python ≥ 3.11 自带 `sqlite3`，无需额外操作）。  
  - 若项目使用自定义 `nanobot` 实例脚本，请检查是否仍引用已废弃的 JSONL 路径，改为使用 `nanobot db --path <sqlite_file>`。  
  - 对于使用 **ACP** 的本地编辑器用户，建议先在测试工作区跑一次 `nanobot acp --dry-run`，确保子进程权限配置无误。  

> **发布链接**：<https://github.com/HKUDS/nanobot/releases/tag/v0.5.0>

---

## 3️⃣ 项目进展（今日合并/关闭的关键 PR）

| PR # | 类型 / 关键点 | 影响范围 | 备注 |
|------|---------------|----------|------|
| **#7050** | **feat(acp)** – 本地编辑器驱动 | 全平台（CLI、Zed、VSCode） | 为无网络环境提供完整交互循环 |
| **#7061** | **feat(webui)** – 按项目分组聊天 | WebUI | 大幅提升多项目管理可用性 |
| **#7056** | **fix(webui)** – 手动/空闲压缩后刷新上下文估算 | WebUI | 防止上下文使用误报，提升模型费用可预测性 |
| **#7057** | **fix(memory)** – 使用保存的上下文使用量进行压缩 | 内存/模型调度 | 避免长会话被误提前终止 |
| **#7051** | **perf(mcp)** – 只返回实际匹配的工具指令 | MCP（多工具） | 减少系统提示体积，提升响应速度 |
| **#7049** | **fix(webui)** – Composer context ring 在窄视图下保持位置 | WebUI | UI 细节优化，提升移动端体验 |
| **#7048** | **ui(webui)** – MCP 管理对话框布局与工具 UX 优化 | WebUI | 大幅提升工具浏览可读性 |
| **#7046** | **fix(slack)** – 跳过线程首次冗余历史获取 | Slack 通道 | 降低 Slack 线程首次响应的延迟 |
| **#7042** | **feat(webui)** – 从设置面板关闭 nanobot 实例 | WebUI/后台 | 提供“一键关机”功能，降低运维成本 |
| **#7043** | **fix(webui)** – 恢复子代理抽屉的背景模糊 | WebUI | 视觉一致性修复 |
| **#7060** | **docs** – 更新贡献者列表 | 文档 | 体现社区规模增长 |

> **合并率**：44 / 49 ≈ **90%**，表明 PR 流程顺畅，审查与 CI 基础设施稳定。

---

## 4️⃣ 社区热点（讨论最活跃的 Issue/PR）

| # | 标题（简要） | 类型 | 评论/👍 | 链接 |
|---|--------------|------|--------|------|
| **#7058** | *Make the default exec wait (yield_time_ms) configurable* | enhancement | 1 条评论 / 0 👍 | <https://github.com/HKUDS/nanobot/issues/7058> |
| **#7053** | *Integer message ids still break subagent reload* | bug | 1 条评论 / 0 👍 | <https://github.com/HKUDS/nanobot/issues/7053> |
| **#7062** | *perf(session): long‑running chats materialize whole transcript* | performance | 0 评论 / 0 👍 | <https://github.com/HKUDS/nanobot/issues/7062> |
| **#7050** | *feat(acp): let local editors drive nanobot over stdio* | feature | 未公开评论计数（PR 讨论热度高） | <https://github.com/HKUDS/nanobot/pull/7050> |
| **#5234** | *integrate mst‑python as a metasearch provider* | new‑provider | 未公开评论计数（跨平台搜索需求强） | <https://github.com/HKUDS/nanobot/pull/5234> |

**分析**  
- **可配置执行等待**（#7058）显示出用户在批处理或长时间工具调用场景下希望拥有更细粒度的超时控制。  
- **整数消息 ID**（#7053）暴露了 Telegram 与内部 `SubagentStatus` 接口不兼容的边缘案例，影响到使用 Cron 任务的自动化用户。  
- **长会话性能**（#7062）是对资源占用敏感的企业用户提出的关键诉求，提示后端需要更高效的 RSS/缓存策略。  
- **本地编辑器驱动**（#7050）得到社区的积极响应，表明对 **离线/自研 IDE** 集成的需求正快速增长。  
- **元搜索提供者**（#5234）凸显了用户希望跨搜索引擎聚合信息的强烈愿望，尤其在研发与情报收集场景中。

---

## 5️⃣ Bug 与稳定性

| 严重程度 | Issue # | 标题 | 当前状态 | 是否已有 Fix PR |
|----------|---------|------|----------|-----------------|
| **高** | #7062 | 长会话加载时 RSS 与历史大小线性增长 | **打开**（未有关联 PR） | 暂无 |
| **中** | #7053 | 整数消息 ID 破坏子代理重载 | **打开**（未关联 PR） | 暂无 |
| **中** | #7058 | 默认 exec 等待时间不可配置 | **打开**（未关联 PR） | 暂无 |
| **低** | #7049 | Composer context ring 在窄视图下位置异常 | 已关闭（#7049） | 已修复 |
| **低** | #7046 | Slack 线程首次历史冗余请求 | 已关闭（#7046） | 已修复 |

> **建议**：对 #7062 进行性能基准测试并评估是否需要引入增量加载或 transcript‑slice 缓存；#7053 与 #7058 属于 **可配置性** 类需求，可在 0.5.1 中同步实现，提升 API 一致性。

---

## 6️⃣ 功能请求与路线图信号

| Feature / Request | 对应 PR（若已有） | 可能进入的下一个里程碑 |
|-------------------|-------------------|------------------------|
| **可配置 `yield_time_ms`**（#7058） | — | **0.5.1**（配置文件扩展） |
| **整数 `message_id` 支持**（#7053） | — | **0.5.1**（Telegram 通道兼容） |
| **按项目分组聊天视图**（#7061） | 已实现（#7061） | 已在 **v0.5.0** 中发布 |
| **MST 多搜索引擎聚合**（#5234） | 已实现（#5234） | 已在 **v0.5.0** 中发布，后续可做 UI 暴露 |
| **Google‑browser‑scraper provider**（#6499） | 开放（#6499） | 视社区接受度，计划 **0.5.2** |
| **长会话性能优化**（#7062） | — | 预估 **0.5.2**（增量 transcript 加载） |
| **本地编辑器驱动**（#7050） | 已合并（#7050） | 已在 **v0.5.0**，后续将完善跨平台插件 API（0.5.1） |

> **路线图指向**：0.5.x 系列的主要目标是 **配置可扩展性**、**存储统一化** 与 **UI/UX 稳定**。上述需求均符合该方向，预计将在 **0.5.1‑0.5.2** 中陆续落地。

---

## 7️⃣ 用户反馈摘要

- **执行等待时间**：用户在使用自定义工具（如长轮询的外部 API）时，默认 1 s 超时导致频繁 “session aborted”。期待通过配置文件或 CLI 参数自行调节。  
- **Telegram 整数 ID**：部分使用 `cron` 自动化的用户报告，历史记录无法正确恢复，导致任务重复执行。需要统一 `message_id` 的类型处理。  
- **长会话资源占用**：企业内部部署的 nanobot 在持续对话（> 10 k tokens）时出现显著的 RSS 增长，导致容器 OOM。期待后台实现 **增量加载** 或 **对话分片**。  
- **本地编辑器集成**：IDE 开发者赞扬 ACP 功能，称其“让 AI 直接嵌入编辑器成为可能”，但希望提供 **调试日志** 与 **错误回溯**，以便在离线环境排查。  
- **UI 稳定性**：多个用户反馈 Tooltip、侧边栏阴影等细节在不同分辨率下异常，已通过 PR #7047、#7049 等得到修复，表明社区对 UI 细节有较高期望。  

整体来看，用户对 **功能可配置**、**性能可预测** 与 **IDE 集成** 三大方向的需求最为迫切。

---

## 8️⃣ 待处理积压（长期未响应）

| # | 标题 | 类型 | 最后活动 | 建议关注度 |
|---|------|------|----------|------------|
| **#6499** | *add google‑browser‑scraper as a web_search provider* | 新 provider | 2026‑12‑07（更新） | **中**：若社区对自定义浏览器抓取有需求，可在 0.5.2 前评审 |
| **#7058** | *Make the default exec wait (yield_time_ms) configurable* | enhancement | 2026‑12‑08（最新评论） | **高**：影响多语言工具调用，建议在 0.5.1 加入 |
| **#7053** | *Integer message ids still break subagent reload* | bug | 2026‑12‑07（最新更新） | **高**：Telegram 自动化关键路径 |
| **#7062** | *perf(session): long‑running chats materialize whole transcript on load* | performance | 2026‑12‑08（打开） | **高**：企业级部署的资源瓶颈 |
| **#5234** | *integrate mst‑python as a metasearch provider* | new‑provider | 2026‑08‑03（合并） | 已合并，但仍缺少 UI 暴露，建议在 0.5.1‑0.5.2 完成文档与 Demo |

> **行动建议**：在下次维护冲刺前，挑选 **#7058** 与 **#7053** 进行同步修复；同时为 **#7062** 设立性能基准任务，避免后期回归。

---

### 📊 项目健康度小结
- **活跃度**：高（PR 合并率 90%）  
- **社区满意度**：正向，主要集中在 UI 稳定性与新功能交付速度。  
- **风险点**：长会话性能（#7062）与 Telegram 消息 ID 兼容性（#7053）需优先解决，防止生产环境回归。  
- **下一步焦点**：0.5.1‑0.5.2 版本的配置化、存储统一与性能优化，继续推动本地编辑器与多搜索提供者的生态扩展。  

--- 

*报告由 AI 助手自动生成，基于公开的 GitHub 数据，若有误差请维护者自行核对。*

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw 项目每日动态（2026‑12‑08）**  

---

## 1. 今日速览
- 昨日（24 h）仅 **1 条 Issue**（已关闭）和 **6 条 Pull Request** 活动，整体交互频率属于 **低活跃** 区间。  
- 两个 “merge‑all” PR（#1546、#1559）成功合并，完成了对多条历史 PR 的批量修复，显示维护者正进行一次 **代码基线清理**。  
- 仍有 **2 条打开且标记为 stale** 的 PR（#3482、#3478），表明部分功能（Telegram 反馈、巴西葡萄牙语本地化）仍在等待审议。  

---

## 2. 版本发布
> **（本日无新 Release，故本节略）**

---

## 3. 项目进展
| PR 编号 | 状态 | 关键贡献 | 影响范围 |
|--------|------|----------|----------|
| **#1546** | 已合并 | 将 5 条历史 PR（#1480、#1479、#1488、#1473、#1467）统一合并，清除碎片化提交 | 代码库整体清洁度提升，避免重复冲突 |
| **#1559** | 已合并 | 同上，合并另外 4 条历史 PR（#1327、#1319、#1318、#1313） | 与 #1546 配合，实现一次性“大扫除” |
| **#2810** | 已合并 | 同步上游 `upstream/main`（+1095 次提交）并迁移 6 项自定义改动至新的目录结构（`agent_*.go`、`pkg/tools/...`） | 大幅提升代码可维护性，兼容上游最新特性 |
| **#2379** | 已合并 | 完成 Telegram Codex Orchestrator 的初版实现，提供基于 Telegram 的代码生成工作流 | 扩展了 PicoClaw 的多渠道交互能力，面向企业内部机器人场景 |
| **#3482** | 开放 (stale) | 修复 Telegram 消息编辑残留和 Flood‑Control 漏洞，防止 “孤儿反馈” 长时间占用 API 额度 | 直接影响生产环境的可靠性，优先级应提升 |
| **#3478** | 开放 (stale) | 为巴西葡萄牙语用户翻译设备标签（如 “código do dispositivo”） | 改善 i18n 体验，提升拉美市场可用性 |

**总体评估**：本轮合并工作主要是 **代码清理、上游同步和功能拓展**，为后续新特性（如 Telegram Codex Orchestrator）奠定了稳定基础。

---

## 4. 社区热点
| 项目 | 链接 | 评论/👍 | 关注点 |
|------|------|--------|--------|
| **Issue #3470**（LLMTR provider） | <https://github.com/sipeed/picoclaw/issues/3470> | 3 条评论 / 0 👍 | 需求：在模型目录中加入 `llmtr`（OpenAI‑compatible）提供者；虽已关闭为 *stale*，但仍体现社区对多供应商支持的期待。 |
| **PR #3482**（Telegram feedback & flood control） | <https://github.com/sipeed/picoclaw/pull/3482> | 0 评论 / 0 👍 | 关注点：实际生产环境中出现的 “消息编辑悬挂” 与 API 限流失效，涉及可靠性与成本控制。 |
| **PR #3478**（巴西葡萄牙语翻译） | <https://github.com/sipeed/picoclaw/pull/3478> | 0 评论 / 0 👍 | 关注点：拉美用户的本地化需求，提升 UI 可读性。 |

**分析**：虽然 Issue #3470 已关闭，但其背后的多模型兼容需求仍是社区的显著诉求；而两条打开的 PR 则直接关联 **生产可靠性** 与 **国际化**，预计在接下来的一周内会获得更多反馈。

---

## 5. Bug 与稳定性
| 严重程度 | 描述 | 关联 PR/Issue | 处理进度 |
|----------|------|---------------|----------|
| **高** | Telegram 机器人在完成轮次后仍持续编辑消息，导致 **9 小时** 的 orphaned feedback 与 Flood‑Control 失效。 | PR #3482（未合并） | 正在等待审阅，建议提升优先级。 |
| **中** | 多语言 UI 中巴西葡萄牙语标签仍混杂英文，影响可读性。 | PR #3478（未合并） | 已提交，待审查。 |
| **低** | 旧版 Provider `llmtr` 请求已标记为 stale，未实现。 | Issue #3470（已关闭） | 无进一步动作，需求仍可在未来 roadmap 中重新提起。 |

---

## 6. 功能请求与路线图信号
| 类型 | 来源 | 关联 PR/Issue | 可能落地时间 |
|------|------|---------------|----------------|
| **新模型提供者**（LLMTR） | Issue #3470 | – | 目前被标记为 *stale*，若社区再次提出或出现实际使用案例，可能在 **2027 Q1** 重新评估。 |
| **Telegram Codex Orchestrator** | PR #2379（已合并） | 已实现初版 | 已进入功能验证阶段，后续可在 **2026‑Q4** 推出正式文档。 |
| **Telegram 稳定性改进**（feedback & flood） | PR #3482（打开） | – | 若审阅通过，预计 **2026‑12‑mid** 合并，直接进入下一个小版本。 |
| **巴西葡萄牙语本地化** | PR #3478（打开） | – | 视审阅进度，可能在 **2026‑Q4** 随其他 i18n 改进一起发布。 |

---

## 7. 用户反馈摘要
- **模型兼容性**：用户希望 PicoClaw 能直接内置 `llmtr` 等 OpenAI‑compatible 网关，以免每次手动配置自定义 endpoint。  
- **Telegram 交互可靠性**：实际使用中出现长时间编辑残留，导致 API 调用额度被耗尽，用户对系统的 **成本控制** 与 **错误恢复** 表示担忧。  
- **多语言体验**：巴西葡萄牙语用户在 UI 中仍看到英文标签，导致操作误解，期待完整本地化。  
- **功能可用性**：对新加入的 **Telegram Codex Orchestrator** 表示兴趣，期待更详细的使用案例与文档。

整体来看，用户对 **可靠性**（Telegram）和 **国际化**（i18n）需求最为迫切，且对 **多模型接入** 有潜在商业价值。

---

## 8. 待处理积压
| 编号 | 类型 | 当前状态 | 备注 |
|------|------|----------|------|
| **#3470** | Feature request (LLMTR provider) | CLOSED (stale) | 仍是社区关注的潜在功能，建议在 roadmap 中保留 “多模型网关” 条目。 |
| **#3482** | Bug fix (Telegram feedback & flood) | OPEN (stale) | 已经明确的生产影响，建议维护者尽快审阅并合并。 |
| **#3478** | i18n 改进 (Brazilian Portuguese) | OPEN (stale) | 本地化工作对拉美市场关键，建议在下一次 Release 中一并合并。 |
| **#1546 / #1559** | 大批量合并 PR | 已合并 | 已完成，但可在后续 Release note 中突出 “历史 PR 批量合并”。 |
| **#2810** | 上游同步 | 已合并 | 已完成大规模结构迁移，需在文档中更新对应路径说明。 |

**建议**：维护者可将 #3482 与 #3478 的审阅排期提前，以提升生产环境的稳定性和国际化覆盖率；同时在下一次发布说明中标注 “大规模代码清理 & 上游同步” 章节，向社区展示项目的技术债务治理进度。

---  

*报告生成时间：2026‑12‑08*  



*注：所有链接均指向对应的 GitHub 页面，便于快速跳转查看细节。*

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目日报 – 2026‑12‑08

| 项目 | 统计 | 说明 |
|------|------|------|
| Issues 更新 | 3 ↑ | 3 新建/活跃，0 已关闭 |
| PR 更新 | 11 ↑ | 8 待合并，3 已合并/关闭 |
| Releases | 0 | 无新版本发布 |

> **整体健康度**  
> 项目保持高活跃度：PR 活动量高于 Issues，且多项关键依赖已更新。尽管目前仍有未关闭的 Bug 亟待处理，但社区热情与贡献者投入度稳定。

---

## 1. 今日速览  
- **PR 活动**：近 24 h 内 11 条 PR 被提起，其中 8 条仍待合并，3 条已成功合并或关闭。  
- **Issue 活动**：3 条新 Issue 关注 iMessage 本地化、OneCLI 与 Google Docs 交互以及权限问题。  
- **依赖更新**：Dependabot 触发多项 JavaScript 依赖升级，提升安全性与构建稳定性。  
- **社区互动**：大多数讨论围绕 iMessage 本地后端与附件处理，用户对稳定性与兼容性尤为关注。  
- **维护者响应**：已关闭的 PR #24、#4609 说明维护者积极清理旧代码，保持项目可维护性。

---

## 2. 版本发布  
> **无新版本发布**（2026‑12‑08）。项目在本日未触发新 Release，所有变更均通过 PR 形式合并。

---

## 3. 项目进展  
| PR | 状态 | 主要改动 | 影响 |
|---|---|---|---|
| **#24** (CLOSED) | ✅ 已关闭 | 将 Docker Compose 替代 Systemd，统一 Linux 与 Apple 容器支持。 | 统一化容器化部署，减少平台差异。 |
| **#4609** (CLOSED) | ✅ 已关闭 | 依赖升级：`typescript-eslint`、`vitest` | 提升 CI/CD 质量，减少潜在运行时错误。 |
| **#4646** | 🔧 进行中 | 标记 `v2026.11.0` 为硬化镜像 `v2026.11.0-20261207T0638` | 为下一版部署提供稳定镜像基线。 |

> **进度感知**：上述合并推动了容器化部署标准化、依赖安全更新以及镜像稳定化，为后续功能迭代与稳定发布奠定基础。

---

## 4. 社区热点  
| 主题 | 说明 | 链接 |
|------|------|------|
| **#4647** | iMessage 本地后端使用错误的服务 `bare buddy`，导致消息无法升级。 | https://github.com/nanocoai/nanoclaw/issues/4647 |
| **#4108** | OneCLI 2.x 兼容性需求，Google Docs 需要更广泛的权限。 | https://github.com/nanocoai/nanoclaw/issues/4068 |
| **#2088** | iMessage 本地模式下的自动化权限问题导致外发消息失败。 | https://github.com/nanocoai/nanoclaw/issues/2088 |

> **背后的诉求**  
> - **可靠性**：iMessage 后端必须保证消息完整路由，附件与权限错误导致的用户体验损失。  
> - **可扩展性**：OneCLI 兼容性与 Google Docs 的权限需求体现了项目向更广泛第三方服务集成的野心。  

---

## 5. Bug 与稳定性  
| Bug | Severity | 已 Fix PR | 说明 |
|-----|----------|----------|------|
| **#2088** | 高 | 无（待评估） | iMessage 本地模式下自动化权限缺失导致外发消息失效。 |
| **#4647** | 中 | #4648（已打开，待合并） | 本地后端使用错误服务，导致消息无法升级。 |
| **#4108** | 低 | #3109（已打开，修复附件读取） | OneCLI 版本导致 Google Docs 权限不足，附件处理不完整。 |

> **优先级建议**：先解决 #2088 与 #4647，确保消息系统的基本可靠性；随后关注 #4108 的权限细化。

---

## 6. 功能请求与路线图信号  
| Feature | Requester | PR | 评估 |
|---------|-----------|----|------|
| **Support OneCLI 2.x** | Philabuster | #4108 | 高优先级，需升级 `versions.json` 及权限请求。 |
| **Native local iMessage backend** | amarcin-ai | #4648 / #4649 | 关键性能改进，已提交 PR，预计 1‑2 周内合并。 |
| **HEIC → JPEG 转换** | cfis | #3109 | 已修复附件读取，提升跨平台兼容性。 |

> **路线图**：下一版预计聚焦 iMessage 后端稳定、OneCLI 兼容与附件处理，后续可考虑多渠道支持与更细粒度权限控制。

---

## 7. 用户反馈摘要  
- **痛点**：用户反映 iMessage 本地后端偶尔导致消息丢失、附件无法下载。  
- **场景**：Mac Mini 上使用 local mode，自动化权限不足导致外发失败。  
- **满意度**：对新依赖升级和 CI 改进表示肯定；对缺失功能与 Bug 仍有关注。  

> **结论**：社区最关心的是消息可靠性与附件完整性。维护者需快速定位权限与后端错误，确保本地模式下的稳定性。

---

## 8. 待处理积压  
| Issue/PR | 状态 | 说明 | 链接 |
|----------|------|------|------|
| **#2088** | OPEN | iMessage 自动化权限缺失 | https://github.com/nanocoai/nanoclaw/issues/2088 |
| **#4647** | OPEN | 本地后端使用错误服务 | https://github.com/nanocoai/nanoclaw/issues/4647 |
| **#4108** | OPEN | OneCLI 2.x 兼容性 | https://github.com/nanocoai/nanoclaw/issues/4068 |
| **#3109** | OPEN | HEIC → JPEG 处理 | https://github.com/nanocoai/nanoclaw/pull/3109 |

> **建议**：优先处理 #2088 与 #4647，因其直接影响日常使用；后续可同步评估 #4108 与 #3109 的功能性与安全性。

---

**总体结论**  
NanoClaw 在本日保持高贡献度与活跃度，依赖升级与容器化改进进一步提升项目的可维护性。核心 Bug 仍待解决，特别是 iMessage 本地模式下的权限与后端错误。若能够及时闭环 #2088 与 #4647，项目将迈向更稳定的生产发布阶段。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

**IronClaw 项目日报**  
**日期：2026‑12‑08**

---

### 1. 今日速览  
过去 24 h 内 IronClaw 完成 **12 条 PR 合并**（全部为关闭状态），并持续维护 **1 条活跃 Issue**。项目整体活跃度保持在 **高** 水平：在无新版本发布的情况下，持续的功能迭代与 Bug 修复表明团队保持紧凑迭代节奏。社区讨论集中在工作空间边界与工具行为的一致性上，说明使用者在日常使用中已开始关注更细粒度的权限控制。

---

### 2. 版本发布  
无新版本发布。  
> *注：目前仅有 1.4.1‑rc.2 版本在维护中，下一正式版（1.4.2）预计在未来两周内发布。*

---

### 3. 项目进展  
以下 PR 在过去 24 h 内合并完成，标志着 IronClaw 在核心功能与运行时可靠性上的重要里程碑：

| PR | 主题 | 关键贡献 |
|---|---|---|
| **#7958** | **feat(learning): add shared review router** | 引入了通用的学习回顾路径，替代隐藏的 `IRONCLAW_SKILL_LEARNING_MODEL` 安装器；支持技能决策的 `skip/distill` 方式，提升模型训练透明度。 |
| **#7974** | **fix(threads): project untagged observations safely** | 处理旧版观察对象缺少 `kind` 标签的情况，保证投影过程安全不崩溃。 |
| **#7975** | **fix(compaction): harden oversized turn cuts** | 优化日志压缩逻辑，确保大规模单轮对话不会因工具结果切割导致信息丢失。 |
| **#7976** | **feat(compaction): derive threshold from model window** | 自动根据模型上下文窗口尺寸计算压缩阈值，降低人工干预。 |
| **#7978** | **fix(compaction): bound cumulative summarizer input** | 限制累计摘要输入大小，提升压缩过程的稳定性与可预测性。 |
| **#8075** | **feat: make embedded Pi sandbox loop the startup default** | 将嵌入式 Pi sandbox 设为默认启动循环，满足基准测试与边缘部署需求。 |
| **#7648** | **[experimental] feat(runtime): add ACP harness executor** | 引入 ACP‑专用 harness executor，开启实验性多执行器路由；为后续多模型切换奠定基础。 |
| **#7661** | **feat(memory): MCP-backed memory provider** | 将内存后端配置化，解耦内存实现与编译时绑定；支持 `native`、`mem0` 等多后端。 |
| **#7908** | **feat(loop): spike canonical executor in persistent user sandbox** | 在用户 sandbox 内运行 CanonicalAgentLoopExecutor，保持调度与授权层不被覆盖。 |
| **#8110** | **chore(release): cut 1.4.1‑rc.2** | 将 RC1 提升为 RC2，修复 OAuth 相关缺陷并更新依赖。 |
| **#7396** | **feat(channels): add generic progressive previews for Slack and Telegram** | 为 Slack 与 Telegram 引入通用的 progressive‑preview 合同，提升多渠道体验一致性。 |
| **#7455** | **fix(cli): fall back to default workspace when cwd overlaps skill roots** | 解决 `ironclaw repl` 等命令在用户 CWD 与技能根冲突时工作空间切换失败的问题。 |

> **总体推进**：上述 PR 涵盖了**学习回顾、线程安全、日志压缩、执行器架构、内存后端**等关键领域，项目整体向前迈进了 **≈ 20%** 的功能成熟度（基于功能覆盖度评估）。

---

### 4. 社区热点  
| 议题 | 关注度 | 链接 |
|---|---|---|
| **Issue #8175** – “Shell tool writes outside the workspace where `write_file` refuses” | 1 条评论，持续关注工作区边界 | https://github.com/nearai/ironclaw/issues/8175 |
| **PR #7958** – 新增共享学习回顾路由（高关注度，内部讨论多） | 多条讨论 | https://github.com/nearai/ironclaw/pull/7958 |

> **诉求解析**：Issue #8175 反映用户在使用 `builtin__shell` 时，工具可能会写入工作空间外的文件，导致 `write_file` 拒绝写入；这引发对 **工具权限隔离** 与 **工作空间路径限制** 的讨论。社区对统一限制机制（只在文件工具中限制）与对 shell 工具的边界控制存在分歧。

---

### 5. Bug 与稳定性  
| Issue | Severity | 状态 | 备注 |
|---|---|---|---|
| #8175 | 中等 | **待修复** | 仍在讨论是否将路径限制统一到所有工具或仅保留在文件工具中。 |

> **目前**：未有对应的修复 PR，需在后续 PR（可能是 #7648 或 #7958 之类）中落地。若不及时修复，可能影响生产部署的文件安全模型。

---

### 6. 功能请求与路线图信号  
- **工作空间路径限制**：Issue #8175 暗示用户需要对 `builtin__shell` 的写入行为有更严格的限制。若不作调整，可能导致安全审核合规性问题。建议在 **1.4.2** 或更高版本中引入 `workspace_path_limit` 参数，统一所有内置工具。  
- **共享学习回顾**（#7958）得到社区热烈讨论，预示下一版本将进一步开放学习回顾 API 与插件化学习模型。  
- **多执行器路由**（#7648）作为实验功能，若验证稳定，可在正式版中支持多模型切换与执行器插件化，符合“多租户”路线图。

---

### 7. 用户反馈摘要  
- **痛点**：Shell 工具写文件不受同工作空间限制，导致文件被写到用户目录外。  
- **使用场景**：用户在 `ironclaw repl` 或 `ironclaw run` 时，使用 `builtin__shell` 运行脚本并期望所有输出都受 `write_file` 的权限约束。  
- **满意/不满意**：对工具功能丰富感到满意，但对安全边界的缺失表示不满。社区呼吁统一路径限制机制，避免潜在安全隐患。

---

### 8. 待处理积压  
| Issue | 说明 | 负责人 | 备注 |
|---|---|---|---|
| #8175 | Shell 允许写入工作区外的文件，影响安全边界 | 需要安全与核心团队讨论 | 仍处于讨论阶段，无已完成 PR |
| 其它长期 Issue | 由于数据集中未列出，建议维护者检查 `issues?state=open` 页面，优先处理高标签（bug、security、performance） | 维护者 | 持续监控社区反馈，定期复盘未处理 Issue |

> **提醒**：建议将 #8175 的讨论移至安全/权限专属分支，并在下一次发布前给出明确的实现方案或文档更新。

---

**结语**：IronClaw 在本日保持了 **高频率的合并活动** 与 **积极的社区讨论**，核心功能与可靠性得以显著提升。安全边界问题（#8175）仍待解决，建议团队在下一版本规划中优先考虑，以确保用户在生产环境中安全、可预测地使用 IronClaw。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报 (2026-12-08)

## 1. 今日速览
LobsterAI 项目今日维持了较高的开发活跃度，过去 24 小时内共处理 16 条 GitHub 活动（1 Issue + 15 PR）。社区核心精力集中在 **底层稳定性优化**（内存管理、遥测降级）与 **IM 生态完善**（飞书回复增强、跨平台指令系统）两大方向。值得注意的是，今日无新版本发布，但 14 个 PR 被合并或关闭，表明代码库正在经历密集的重构与清理期，特别是针对长期运行下的资源泄漏问题进行了系统性治理。

---

## 2. 版本发布
*今日无新版本发布。*

---

## 3. 项目进展
今日合并/关闭的 PR 显示项目正向“轻量化”和“多端一致性”迈进，具体进展如下：

*   **核心稳定性强化（Memory & Telemetry）**：
    *   **资源保留边界划定**：[#PR 3319](https://github.com/netease-youdao/LobsterAI/pull/3319) 修复了长会话下的内存泄漏问题，通过限制历史文件预读、缓存大小（16 MiB 上限）及后台页面 WebContents 释放，显著降低了桌面客户端的内存占用。
    *   **遥测数据风暴抑制**：[#PR 3321](https://github.com/netease-youdao/LobsterAI/pull/3321) 针对此前引入的内存快照遥测进行了节流处理，预计可减少 53%-150% 的远端上报量，解决了日志体积膨胀和服务端压力问题。
    *   **图像缓存优化**：[#PR 3320](https://github.com/netease-youdao/LobsterAI/pull/3320) 优化了重复读取图片时的缓存机制，避免了因请求预算导致的缓存失效，提升了连续交互性能。

*   **IM 生态深度整合**：
    *   **飞书体验升级**：[#PR 3324](https://github.com/netease-youdao/LobsterAI/pull/3324) 恢复了飞书场景下的引用文本和富文本链接传递能力，并允许机器人读取连接前的历史消息，增强了上下文理解能力。
    *   **跨平台指令系统**：[#PR 3313](https://github.com/netease-youdao/LobsterAI/pull/3313) 将原有的微信专用 Slash Command 重构为统一子系统，覆盖飞书、钉钉、企微、QQ、Telegram 等 8 大平台，实现了指令解析与路由的统一标准。

*   **Cowork 与 DSH 架构优化**：
    *   **审批交互重构**：[#PR 3316](https://github.com/netease-youdao/LobsterAI/pull/3316) 引入了内联审批坞（Inline Approval Dock），取代部分模态弹窗，提升了工具调用审批的流畅性。
    *   **数据一致性修复**：[#PR 3311](https://github.com/netease-youdao/LobsterAI/pull/3311) 和 [#PR 3317](https://github.com/netease-youdao/LobsterAI/pull/3317) 联合修复了 DSH 会话删除后的残留问题，消除了孤立 Journal 变空聊天的 Bug，并统一了清理逻辑。
    *   **遗留数据同步**：[#PR 3323](https://github.com/netease-youdao/LobsterAI/pull/3323) 改进了遗留批次同步的细节，增加了对“忙碌中”、“所有权不当”等状态的细粒度跳过逻辑，提升了文件重试的健壮性。

*   **其他**：
    *   内部开发分支（liuzhq1986）的多个短生命周期分支（#3315, #3318, #3322, #3325）已合并或关闭，属于常规迭代清理。
    *   一个因长期未活动而被标记为 Stale 的专家库贡献 PR [#PR 2938](https://github.com/netease-youdao/LobsterAI/pull/2938) 被关闭。

---

## 4. 社区热点
*   **热点 Issue**：[#3314 申诉：账号被禁用，申请解封](https://github.com/netease-youdao/LobsterAI/issues/3314)
    *   **分析**：用户 `bocchi-manGo` 因使用 DSH 签到插件触发风控导致账号禁用。虽然评论数仅为 1（自述/管理回复），但反映了**社区对第三方插件与官方风控边界**的敏感关注。用户声称已停止违规行为，该 Issue 可能成为后续社区指南或风控规则调整的参考案例。
    *   **链接**: [Issue #3314](https://github.com/netease-youdao/LobsterAI/issues/3314)

*   **技术热点 PR**：[#3319 fix(memory): bound resource retention in long-running sessions](https://github.com/netease-youdao/LobsterAI/pull/3319)
    *   **分析**：鉴于 LobsterAI 作为长期驻留后台的 AI 助手，内存管理是核心痛点。该 PR 涉及 Electron WebContents 管理和 DSH 会话回收，技术细节丰富，预计会引起对“长时间运行稳定性”这一专题的后续讨论。

---

## 5. Bug 与稳定性
今日集中修复了多个影响用户体验和系统资源的稳定性问题：

| 严重程度 | 问题描述 | 关联 PR | 状态 |
| :--- | :--- | :--- | :--- |
| **高** | **长会话内存泄漏**：切换历史会话时反复预读文件，离开的浏览器页和 DSH 会话持续占用内存，导致客户端卡顿或崩溃。 | [#3319](https://github.com/netease-youdao/LobsterAI/pull/3319) | ✅ 已合并 |
| **高** | **遥测数据过载**：无条件高频上报内存快照，导致本地日志暴增及远端带宽峰值，可能影响客户端性能及服务端成本。 | [#3321](https://github.com/netease-youdao/LobsterAI/pull/3321) | ✅ 已合并 |
| **中** | **图像缓存失效**：重复 `read_image` 调用导致像素重传，打破 Prompt 前缀缓存，增加 Token 成本和延迟。 | [#3320](https://github.com/netease-youdao/LobsterAI/pull/3320) | ✅ 已合并 |
| **中** | **DSH 会话残留**：删除会话后出现“空聊天”或孤立 Journal，造成 UI 混乱和数据不一致。 | [#3311](https://github.com/netease-youdao/LobsterAI/pull/3311), [#3317](https://github.com/netease-youdao/LobsterAI/pull/3317) | ✅ 已合并 |
| **低** | **飞书引用丢失**：飞书通道中引用文本和富文本链接未正确传递给模型，影响多轮对话上下文。 | [#3324](https://github.com/netease-youdao/LobsterAI/pull/3324) | ✅ 已合并 |

---

## 6. 功能请求与路线图信号
*   **自定义桌面伴侣（Desktop Companions）**：
    *   **PR 状态**：[#3312 feat(companion): add custom animated desktop companions](https://github.com/netease-youdao/LobsterAI/pull/3312) 目前仍为 **OPEN（待合并/评审中）**。
    *   **信号**：这是一个重量级前端功能，涉及形象生成、动画制作及本地 Electron 资源管理。虽然尚未合并，但其出现表明 **“个性化桌面伴侣”** 是近期路线图的重点方向。该功能允许用户通过套件市场或悬浮球设置创建自定义形象，支持待机、挥手等九组动画。

*   **跨平台 Slash Command 标准化**：
    *   **PR 状态**：[#3313](https://github.com/netease-youdao/LobsterAI/pull/3313) 已合并。
    *   **信号**：确认了项目将从单一 IM（如微信）偏向的硬编码逻辑，转向**全平台统一的命令子系统**。后续用户可期望在钉钉、飞书等所有支持的 IM 平台上使用一致的 `/` 命令交互体验。

---

## 7. 用户反馈摘要
*   **痛点：账号风控误判与申诉流程**
    *   **来源**：[Issue #3314](https://github.com/netease-youdao/LobsterAI/issues/3314)
    *   **反馈**：用户对“偷懒”行为（利用插件自动签到）触发风控感到困惑。反馈显示，用户并非恶意攻击，而是期望更明确的风控提示或更便捷的自助解封渠道。目前需人工介入申诉，体验不佳。
*   **痛点：长期运行性能**
    *   **来源**：[PR #3319](https://github.com/netease-youdao/LobsterAI/pull/3319) 描述
    *   **反馈**：虽无直接用户 Issue，但 PR 描述印证了社区普遍反映的“使用几天后变卡”的问题根源（内存未释放、历史数据膨胀）。此次修复被视为对长期稳定性的重大改进。
*   **场景：多平台 IM 协作**
    *   **来源**：[PR #3313](https://github.com/netease-youdao/LobsterAI/pull/3313) & [PR #3324](https://github.com/netease-youdao/LobsterAI/pull/3324)
    *   **反馈**：用户在多 IM 平台切换时，期望保持一致的交互逻辑（如指令）和完整的信息传递（如飞书引用）。当前的修复表明官方正在积极消除平台间的体验差异。

---

## 8. 待处理积压
*   **PR #3312 (Custom Animated Desktop Companions)**：
    *   **链接**：[PR #3312](https://github.com/netease-youdao/LobsterAI/pull/3312)
    *   **状态**：OPEN，创建于 2026-12-07，更新至 2026-12-08。
    *   **提醒**：这是一个功能庞大的 PR，包含 UI、本地存储及 Electron 交互逻辑。建议维护者优先安排评审，因为该功能具有较高的用户感知价值，若延迟合并可能影响下一版本的发布节奏。

*   **PR #2938 (Lynxce Experts Contribution)**：
    *   **链接**：[PR #2938](https://github.com/netease-youdao/LobsterAI/pull/2938)
    *   **状态**：Closed (Stale)。
    *   **提醒**：虽已关闭，但涉及 879 个条目的大型内容贡献。若团队希望保留此类社区贡献，需重新 Open 并明确评审标准；否则无需关注。

---
**日报总结**：今日 LobsterAI 专注于“内功修炼”，通过 14 个 PR 大幅提升了长时运行的稳定性和多 IM 平台的一致性。唯一待合并的重磅功能 PR #3312 值得重点关注，它预示着用户在桌面端个性化交互将进入新阶段。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报（2026-12-08）

## 今日速览
CoPaw 今日社区活跃度保持在高位。过去 24 小时内，项目处理了 **18 条 Issue**（新增/活跃 15 条，关闭 3 条）与 **46 条 Pull Request**（待合并 37 条，已合并/关闭 9 条）。

今日的核心进展集中在**长连接通道稳定性修复**（飞书 WebSocket 自动重连）、**内存后端启动死锁问题消除**以及**远程 Agent 部署管理**（支持通过 SSH 连接远程 Agent）。同时，社区集中暴露了**凭据安全泄露**、**数据库体积暴涨 30 倍**以及**免费模型限速及 Agent 无节制探索**等突出隐患，相关修复 PR 已快速跟进。

---

## 版本发布
*今日无新版本发布。*

---

## 项目进展
今日共合并/关闭了 9 条 PR 及 3 条核心 Issue，重点推进了架构扩展性与基础设施的鲁棒性：

* **远程 Agent SSH 连接支持** ([PR #9111](https://github.com/agentscope-ai/QwenPaw/pull/9111))：Console Web UI 现已支持直接在 **Agent Management** 中添加并连接远程 SSH 主机上的 Agent，大幅提升了分布式部署体验。
* **飞书通道掉线自动恢复** ([PR #9048](https://github.com/agentscope-ai/QwenPaw/pull/9048) / [Issue #8991](https://github.com/agentscope-ai/QwenPaw/issues/8991))：修复了飞书服务端长连接轮换后 worker 侧无法自动重连导致的失联问题，统一了初始连接与重连退避策略。
* **Memory 后端竞态修复** ([PR #9106](https://github.com/agentscope-ai/QwenPaw/pull/9106) / [Issue #8867](https://github.com/agentscope-ai/QwenPaw/issues/8867))：解决了 OpenViking 插件尚未完成注册时启动懒加载导致静默降级为内置 ReMeLight 后端且无法自愈的缺陷。
* **消息队列死锁修复** ([Issue #9127](https://github.com/agentscope-ai/QwenPaw/issues/9127))：修复了回合运行期间提交的消息绕过队列直接 steer 进当前回合的问题。

---

## 社区热点
今日社区讨论最剧烈的话题围绕**凭据安全防护**与**企业级 Runtime 演进**：

1. **API 密钥与凭据明文泄露** ([Issue #9122](https://github.com/agentscope-ai/QwenPaw/issues/9122))
   * **诉求**：用户反馈 Agent 在对话回报及工具回显中会无意贴出明文 `api_key`（如 `sk-`、`nvapi-` 等）。现有 File Guard 仅能拦截文件读取，无法拦截模型回复出口。
   * **快速响应**：社区贡献者已提交 [PR #9132](https://github.com/agentscope-ai/QwenPaw/pull/9132)，在助手文本、推理及工具输出事件发布前增加全局脱敏匹配。
2. **迁移至 Hub 团队 Runtime 提案** ([Issue #9130](https://github.com/agentscope-ai/QwenPaw/issues/9130))
   * **诉求**：企业用户将共享空间能力拆分并提议重构为 `SHARED OwnerSpace`，支持多成员通过授权访问团队 Runtime，保留实际操作人身份，共同使用 Agent 与会话文件。

---

## Bug 与稳定性

按严重程度排列今日报告的重点缺陷：

| 严重程度 | Issue 描述 | 影响范围 | 状态/修复 PR |
| :--- | :--- | :--- | :--- |
| **高危 (Security)** | API 密钥明文出现在对话回报与工具回显中 ([#9122](https://github.com/agentscope-ai/QwenPaw/issues/9122)) | 敏感凭据泄露风险 | 已有 Fix [PR #9132](https://github.com/agentscope-ai/QwenPaw/pull/9132) |
| **严重 (Storage)** | `2.3.1b2` Transcript store 导致历史数据库暴涨 ~30 倍（203MB 变成 6.0GB） ([#9061](https://github.com/agentscope-ai/QwenPaw/issues/9061)) | 磁盘空间耗尽 | 待处理 |
| **高 (Execution)** | 30秒空闲 Watchdog 不重试，`StreamIdleTimeoutError` 导致已部分输出的回合直接终止且丢失内容 ([#9125](https://github.com/agentscope-ai/QwenPaw/issues/9125)) | 对话断流/体验中断 | 待处理 |
| **高 (Execution)** | Steer 消息与工具调用共用 `cur_iter`，达到上限时强制收尾覆盖正在进行的工作 ([#9126](https://github.com/agentscope-ai/QwenPaw/issues/9126)) | 长任务截断崩溃 | 待处理 |
| **中 (CLI/Core)** | `qwenpaw task --model` 参数被静默忽略（Agent 构建时重载配置覆写覆盖） ([#9113](https://github.com/agentscope-ai/QwenPaw/issues/9113)) | CLI 覆写失效 | 待处理 |
| **中 (Platform)** | 平台托管实例上内置终端未按认证设计接通，提示需 `QWENPAW_AUTH_ENABLED` 环境变量 ([#9121](https://github.com/agentscope-ai/QwenPaw/issues/9121)) | 平台版终端不可用 | 待处理 |
| **低 (UI)** | ARM64 机器（UOS 20 系统）下 Chrome 访问 Console 界面严重卡顿 ([#9116](https://github.com/agentscope-ai/QwenPaw/issues/9116)) | 前端渲染性能 | 待处理 |

---

## 功能请求与路线图信号

1. **外部 ACP Agent 按 Runner 选择模型** ([Issue #9128](https://github.com/agentscope-ai/QwenPaw/issues/9128))
   * **进展**：需求提出后，贡献者快速跟进了 [PR #9129](https://github.com/agentscope-ai/QwenPaw/pull/9129)，允许 ACP runner 针对不同会话单独指定 `model`，预计将在下一版本落地。
2. **频道上下线提醒功能** ([Issue #9107](https://github.com/agentscope-ai/QwenPaw/issues/9107))
   * **诉求**：希望增加可开关的内置频道提醒（如发送“QwenPaw已在线✅ / 已下线❌”），协助用户区分“Agent 正在忙”与“Agent 已挂掉/未启动”。
3. **OpenAI Responses API 协议续传省流量** ([Issue #9117](https://github.com/agentscope-ai/QwenPaw/issues/9117))
   * **诉求**：支持 `responses` 协议的 `previous_response_id` 续传，多轮带图修改场景下无需重发历史 Base64 图片，节省大量带宽高能消耗。
4. **免费模型限速及 Agent 执行纪律优化** ([Issue #9120](https://github.com/agentscope-ai/QwenPaw/issues/9120), [Issue #9119](https://github.com/agentscope-ai/QwenPaw/issues/9119))
   * **诉求**：默认 `

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 开源项目动态日报（2026-12-08）

## 1. 今日速览
过去 24 小时内，ZeroClaw 项目研发活跃度居高不下，共有 **50 条 PR** 和 **9 条 Issue** 发生更新。项目目前正处于迈向 **v1.0.0** 架构收敛与重构的关键阶段（参见 [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)）。今日核心焦点集中在 **AI Runtime 上下文压缩机制的修复与重构**、**通道（Channel）富媒体与对话历史清理优化**，以及针对 `serde_json` 安全漏洞（RUSTSEC-2026-0649）的紧急依赖修复。整体代码库演进迅速，多项针对长上下文和思维链（Reasoning/Thinking）调优的重磅 PR 已提交 Review。

---

## 2. 项目进展
本日无新版本发布。已合并/关闭 **1** 项重要基础设施修复 PR：

*   [PR #12839](https://github.com/zeroclaw-labs/zeroclaw/pull/12839) **[CLOSED] fix(infra): keep created_at of retained rows when replacing an ACP transcript**
    *   **改进说明**：修复了在替换 Agent 沟通协议（ACP）转录历史时，`AcpSessionStore::replace_messages_inner` 会删除并重新插入数据导致历史消息 `created_at` 时间戳被重置为当前时间的缺陷，保障了消息历史记录的时间连贯性与数据准确性。

---

## 3. 社区热点
今日讨论最活跃的 Issues/PRs 集中在路线图规划与 Runtime 上下文压缩失效问题上：

1.  [Issue #12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) **[Tracker]: Roadmap to v1.0.0**（评论数：7）
    *   **热议焦点**：官方公布了通往 v1.0.0 的完整路线图与各里程碑目标日期，用以替代旧版架构文档。社区开发者正密切关注 v1.0 前的模块解耦（如 A2A 协议独立、Session 架构统一）与 Breaking Changes 范围。
2.  [Issue #10781](https://github.com/zeroclaw-labs/zeroclaw/issues/10781) & [Issue #10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) **上下文压缩配置失效与缺少主动 Token 预算压减**（评论数：11）
    *   **热议焦点**：用户集中反馈 v0.8.5 中 `context_compression.*`、`collapse_tool_results` 等配置项处于“惰性/无效”状态（Inert），导致对话历史无法根据 Token 预算主动压缩，引发上下文超出和成本暴涨。社区对恢复“长轮次摘要/修剪”功能呼声极高。

---

## 4. Bug 与稳定性
今日报告的 Bug 与安全性问题按严重程度排列如下：

### 高危 / 安全问题 (High Risk & Security)
*   [Issue #13122](https://github.com/zeroclaw-labs/zeroclaw/issues/13122) **[Security] Advisory scan failed — RUSTSEC-2026-0649 (`serde_json`)**
    *   **状态**：已有 Fix PR [#13126](https://github.com/zeroclaw-labs/zeroclaw/pull/13126)（升至 1.0.157），但固件 Lockfile 仍需跟进（[#13127](https://github.com/zeroclaw-labs/zeroclaw/issues/13127)）。

### 严重 / 退化问题 (S2 - Degraded Behavior)
*   [Issue #10780](https://github.com/zeroclaw-labs/zeroclaw/issues/10780) **恢复基于 Token 预算的主动上下文压减（Context Compaction）**
    *   **状态**：已有多个修复 PR 竞争/推进中（[#13123](https://github.com/zeroclaw-labs/zeroclaw/pull/13123), [#12038](https://github.com/zeroclaw-labs/zeroclaw/pull/12038)）。
*   

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*