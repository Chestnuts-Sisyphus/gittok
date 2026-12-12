# OpenClaw 生态日报 2026-12-12

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-12 10:21 UTC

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
*日期：2026‑12‑12*  
*数据来源：GitHub 过去 24 h（Issues 14、PR 30）*  

---

## 1. 今日速览  
- 项目活跃度继续保持高位，过去一天共计 **44 条** Issue/PR 交互，平均每小时 1.8 条。  
- 新增 **10 条** 开启或活跃的 Issue，反映出用户在渠道兼容、内存压缩、语音输出等核心功能上的需求。  
- **26 条** PR 已合并或关闭，重点集中在 **WebUI 细节修复、运行时安全加固、工具链重构**，表明维护者正以“稳健+渐进”策略推进代码质量。  
- 尚未发布新版本，但大量 bug‑fix 与 UI 改进已经落库，为即将到来的 **0.5.1‑rc** 打下基础。  

---

## 2. 版本发布  
> **（本日未发布新版本，略）**  

---

## 3. 项目进展（合并/关闭的关键 PR）  

| PR 编号 | 类型 / 关键点 | 影响范围 | 备注 |
|--------|--------------|----------|------|
| **#7182** | `bug/webui` – 自动保存模型预设编辑确认 | Model Preset UI | 解决 #7180 中“无修改可保存”误提示，提升编辑体验。 |
| **#7166** | `refactor` – `my` 技能改为只读运行时检查 | 核心工具链 | 删除可写 `my`，降低意外状态修改风险。 |
| **#7173** | `feat/providers` – 支持 GPT‑6.3 Astra（OpenAI & Codex） | Provider 接入层 | 拓展最新模型可用性，保持与供应商同步。 |
| **#7135** | `fix(runtime)` – 解决异步取消死锁与资源泄漏 | 运行时调度 | 关键稳定性提升，防止长会话崩溃。 |
| **#7133** | `fix(security)` – 加固 WebUI 鉴权、Origin 检查 | 安全层 | 防御潜在跨站请求伪造与凭证泄露。 |
| **#7168** | `enhancement/webui` – 添加设置搜索图标 & 跳转弹窗 | UI/UX | 大幅降低用户在设置页的查找成本。 |
| **#7171** | `feat(webui)` – 分组 provider 端点、校验 API Key | Provider 配置 | 解决 MiniMax 区域端点误用，引入更安全的 key 检验。 |
| **#7164** | `fix(webui)` – Toast 提升至全局层并保持局部对齐 | UI 交互 | 消息提示不再被面板遮挡，提升可见性。 |
| **#7169** | `fix(webui)` – 重新打开线程后保持最新 Prompt 可见 | 对话流 | 防止滚动位置错误导致用户错过最新提问。 |
| **#7172** | `fix(webui)` – 在窄屏设备上优先显示最近 token 活动 | 移动端 UI | 改善手机端使用体验。 |
| **#7170** | `feat(webui)` – 顶部栏避让原生窗口控件 | 多平台适配 | 兼容不同窗口管理器布局。 |
| **#7167** | `fix(webui)` – 自动化任务撤销窗口过期后真正删除 | 自动化管理 | 防止误操作残留。 |
| **#7126** | `fix(session)` – 未读文件结果不计入重试摘要 | 会话恢复 | 修复因文件读取失败导致的预算超限。 |
| **#7162** | `refactor(agent)` – 合并核心回合边界、精简回调 | 核心代理 | 为后续插件化铺路。 |
| **#7161** | `fix(webui)` – 允许保留无效转录语言编辑状态 | 语言设置 | 防止 UI 卡死。 |
| **#7159** | `fix(webui)` – 打开预设编辑时关闭帮助提示 | 预设编辑 | 减少误触。 |
| **#7176** | `fix(tui)` – 保存自定义 provider 时显式 API 协议 | TUI | 兼容多协议 provider。 |
| **#7174** | `fix(tui)` – 端点选择与未验证 API Key 区分 | TUI | 提升 onboarding 稳定性。 |
| **#7183** (closed) | `test/webui` – 控制指针时间跨主题子菜单 | 测试 | 防止 flaky test。 |

> **合并/关闭总计：** 20 条（含已合并的功能、重构与安全修复），其余 6 条 PR 正在审查或待合并。

---

## 4. 社区热点（评论/点赞最高）  

| 编号 | 类型 | 标题/摘要 | 评论数 / 👍 | 链接 |
|------|------|-----------|------------|------|
| **#4010** | Issue (Open) – **Feature proposal: text‑to‑speech / voice output** | 现有 NanoBot 已能接收语音输入，但缺乏语音输出，导致对话循环不完整。 | 4 评论 / 4 👍 | <https://github.com/HKUDS/nanobot/issues/4010> |
| **#7178** | Issue (Open) – **0.5.0 regression with auto‑compaction** | 0.5.0 版本自动压缩出现硬失败，导致会话无法再归档。 | 3 评论 / 0 👍 | <https://github.com/HKUDS/nanobot/issues/7178> |
| **#7150** | Issue (Open) – **Add DeepInfra as a built‑in provider** | 请求官方内置 DeepInfra（DeepSeek、Qwen 等）以免手动 `custom` 配置。 | 1 评论 / 1 👍 | <https://github.com/HKUDS/nanobot/issues/7150> |
| **#7153** | Issue (Open) – **Scheduled Dream failures appear as successful** | Cron 记录错误为 “ok”，误导运维。 | 1 评论 / 0 👍 | <https://github.com/HKUDS/nanobot/issues/7153> |
| **#7179** | Issue (Open) – **Persistent preset name tooltip & duplicate‑name messaging** | UI tooltip 长时间残留、重复名称提示不友好。 | 1 评论 / 0 👍 | <https://github.com/HKUDS/nanobot/issues/7179> |

**背后诉求**  
- **语音输出**是社区最迫切的功能需求，直接关系到多渠道（Telegram、WhatsApp）完整对话体验。  
- **内存压缩回滚** 与 **Cron 任务可信度** 体现了生产环境的可靠性要求。  
- **Provider 多样化**（DeepInfra）反映出用户希望“一键即用”而非繁琐自定义。  

---

## 5. Bug 与稳定性  

| 严重度 | Issue 编号 | 简要描述 | 是否已有 Fix PR | 关联 PR |
|--------|------------|----------|----------------|--------|
| **高** | **#7178** – Auto‑compaction regression (0.5.0) | 升级后压缩直接抛异常，导致会话永久不可归档。 | 未关闭的 PR（仍待实现） | — |
| **高** | **#7184** – Unified Sessions broken | 统一会话功能被意外移除，用户多会话切换失效。 | 暂无对应 PR | — |
| **中** | **#7177** – Over‑budget compaction raises `ArchiveError` | 超预算压缩导致整个回合中止。 | 与 #7178 同属同一根因，尚未合并 | — |
| **中** | **#7153** – Cron history shows success on failure | 调度任务错误被记录为成功。 | 未见对应 PR | — |
| **中** | **#7185** – Unexpected horizontal strip under deletion toast | UI 视觉瑕疵，影响用户感知。 | 暂无 PR | — |
| **低** | **#7179** – Persistent tooltip & duplicate name notice | UI 细节不佳，干扰操作流。 | 暂无 PR | — |
| **低** | **#7180** (已关闭) – Preset model change not detected | 已在 PR #7182 中修复。 | ✅ | #7182 |
| **低** | **#7181** (已关闭) – Notification banner overlaps toolbar | 已在 UI 调整 PR 中解决。 | ✅ | #7164 |
| **低** | **#7120** (已关闭) – Runtime error after 410 commands | 已在 PR #7126 中修复。 | ✅ | #7126 |

> **总体评估**：核心功能（内存压缩、统一会话）出现回归，需在下一个补丁（0.5.1）中优先解决；UI 与调度类 bug 已进入修复流水线。

---

## 6. 功能请求与路线图信号  

| 功能请求 | Issue 编号 | 关联实现进度 | 预计进入下版的可能性 |
|----------|------------|--------------|----------------------|
| **语音输出 (TTS)** | #4010 | 暂无实现 PR，需求热度最高（4 👍） | 高 – 预计在 0.5.1‑rc 中加入实验性插件。 |
| **DeepInfra Provider** | #7150 | 未见对应 PR，已在社区列出多家类似 provider | 中 – 可能随 “Provider 扩展” 轮次（0.5.2）实现。 |
| **CLI 图像生成代理** | #7175 | 暂无 PR，涉及 CLI 与 UI 双向适配 | 中‑低 – 需要额外安全审计，预计 0.6.0 前。 |
| **俄语本地化** (已关闭) | #7148 | 已完成并合并 | 已实现，后续可作为多语言模板参考。 |
| **统一会话恢复** | #7184 | 目前无修复 PR，影响深远 | 高 – 必须在 0.5.1‑rc 中恢复。 |
| **自动化任务撤销 UI 改进** | #7167 (已合并) | 已在 PR 中实现 | 已完成。 |

---

## 7. 用户反馈摘要  

- **渠道体验**：用户在 WhatsApp（Issue #117）和自建号码时仍会被系统过滤，期待更灵活的渠道配置。  
- **内存管理**：自动压缩导致的 `ArchiveError`（#7177、#7178）让长会话用户无法继续，对大模型使用场景影响显著。  
- **UI 稳定性**：多条 UI 相关 Issue（#7179、#7185、#7181）显示当前 WebUI 在细节交互上仍有噪声，尤其在窄屏或分屏布局下。  
- **可观测性**：Cron 任务错误被误报为成功（#7153）削弱了运维监控的可信度。  
- **功能需求**：TTS、DeepInfra、CLI 图像生成等需求集中在“闭环交互”和“一键接入”，说明用户正从实验阶段转向生产化使用。

总体上，用户对 **核心功能的可靠性**（会话持久、任务调度）比对 **视觉美化** 更敏感；但在多语言与渠道兼容上仍期待官方直接支持。

---

## 8. 待处理积压（长期未响应）  

| 编号 | 类型 | 创建时间 | 当前状态 | 建议关注点 |
|------|------|----------|----------|------------|
| **#117** | Issue – WhatsApp 自号对话被忽略 | 2026‑02‑04 | Open (stale) | 影响企业用户渠道接入，建议在下个里程碑审查。 |
| **#4010** | Feature – TTS 支持 | 2026‑05‑26 | Open | 高热度，已收到多次点赞，列入 0.5.1‑rc。 |
| **#7150** | Feature – DeepInfra provider | 2026‑12‑11 | Open | 与多模型市场竞争力相关，建议同步 provider 框架统一化。 |
| **#7175** | Feature – CLI image generation | 2026‑12‑12 | Open | 需要跨团队（CLI、WebUI）协作，列入 0.6.0 规划。 |
| **#7184** | Bug – Unified Sessions broken | 2026‑12‑12 | Open | 高优先级回归，建议在 0.5.1‑rc 中恢复。 |
| **#7178** | Bug – Auto‑compaction regression | 2026‑12‑12 | Open | 与 #7177 同根，需同步修复。 |
| **#7163** | PR – Global search in unopened channels | 2026‑12‑11 | Open | 改进搜索可达性，已列入下轮 UI 改进计划。 |

---

**结论**  
NanoBot 正在通过大量小幅 UI/安全修复提升用户体验，同时面临 **内存压缩回归** 与 **统一会话** 两大核心可靠性问题。社区对 **语音输出** 与 **多提供商一键接入** 的需求最为强烈，建议在 0.5.1‑rc 中优先实现 TTS 与会话恢复，以稳固项目健康度并提升用户满意度。  

---  

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw 项目日报 – 2026‑12‑12**  
（基于截至本报告生成时的 GitHub 数据）

---

## 1️⃣ 今日速览
- 项目在过去 24 小时内保持 **中等活跃度**：2 条 Issue（1 关闭、1 新开），9 条 PR（7 已合并/关闭，2 待审）。  
- 关键功能 **多代理协作框架** 与 **Telegram Codex 编排器** 已完成合并，表明核心架构正快速迭代。  
- 社区焦点转向 **AI/ML API 兼容性**（Issue #3484）以及对 **MiniMax‑M4** 的直接 Provider 支持（PR #3485）。  
- 依赖库持续升级（AWS、Azure SDK），提升安全性与兼容性。  

> **活跃度评估**：⚙️ 开发者提交频率稳定，社区讨论集中在功能扩展和性能调优，整体健康。

---

## 2️⃣ 版本发布  
> 本日无新 Release。  

---

## 3️⃣ 项目进展（合并/关闭的关键 PR）

| PR 编号 | 类型 | 关键改动 | 对项目的价值 |
|--------|------|----------|--------------|
| **#423** | Enhancement | 完成 **多代理协作框架 & 共享上下文池**（blackboard、agent handoff、发现工具）。 | 为未来的 **Agent‑Orchestration** 打下基础，提升可扩展性。 |
| **#2379** | Feature | **Telegram Codex Orchestrator**：实现通过 Telegram 与 PicoClaw 交互的编排层。 | 拓宽部署渠道，吸引 Telegram 社区用户。 |
| **#3476** | Bugfix | 将聊天草稿状态抽离至 `ChatComposer`，消除长 Web 聊天时的渲染卡顿。 | 直接解决了 Issue #3475 报告的 **输入卡顿**，提升用户交互体验。 |
| **#1543** / **#1560** | Merge | 批量合并多项小修（Launcher Dockerfile、Cron Service、Steering Spec 等）。 | 代码基线清理，降低技术债务。 |
| **#3474** / **#3473** | Dependencies | 更新 AWS SDK (1.42 → 1.48) 与 Azure SDK (1.22 → 1.24)。 | 安全补丁 & 新特性同步，保持云依赖的最新状态。 |
| **#2379**、**#423**、**#3476** 为本轮 **功能与性能双向推进** 的核心贡献。 |

---

## 4️⃣ 社区热点

| 编号 | 类型 | 标题 | 评论数 | 👍 | 链接 |
|------|------|------|--------|----|------|
| **#3484** | Issue (Feature) | *Add AI/ML API as a named OpenAI‑compatible provider* | 2 | 0 | <https://github.com/sipeed/picoclaw/issues/3484> |
| **#3485** | PR (Feature) | *feat: support MiniMax‑M4 in the direct provider* | 0 | 0 | <https://github.com/sipeed/picoclaw/pull/3485> |
| **#3483** | PR (Bugfix) | *fix(web): keep DuckDuckGo snippets with their results* | 0 | 0 | <https://github.com/sipeed/picoclaw/pull/3483> |

**分析**  
- **#3484** 受到了外部 AI Aggregator（aimlapi.com）的关注，说明社区对 **统一 OpenAI‑兼容入口** 的需求在增长。  
- **#3485** 为 MiniMax‑M4 增加原生支持，响应了近期 MiniMax 系列模型的流行，可能成为后续 **模型生态** 的重要组成。  
- **#3483** 关注 DuckDuckGo 搜索结果的展示细节，体现了用户对 **Web‑搜索插件** 稳定性的敏感度。  

---

## 5️⃣ Bug 与稳定性

| 严重程度 | Issue/PR | 描述 | 状态 | 是否已有 Fix |
|----------|----------|------|------|--------------|
| **高** | #3475 (已关闭) | Web‑Chat 输入卡顿 / 画面卡顿 | 关闭 | ✅ 通过 PR #3476 解决 |
| **中** | #3483 (打开) | DuckDuckGo 结果片段错位，导致信息错乱 | 打开 | ⏳ 尚无修复 PR（已提出） |
| **低** | — | 依赖库升级导致的编译警告（已在 PR #3474/#3473 中处理） | 已关闭 | ✅ |

> **总体**：关键性能 Bug 已被快速定位并修复，剩余中等风险的 UI 细节仍在待处理状态。

---

## 6️⃣ 功能请求与路线图信号

| 编号 | 请求概述 | 与现有 PR 的关联度 | 可能进入的里程碑 |
|------|----------|-------------------|------------------|
| **#3484** | 将 *AI/ML API* 纳入 OpenAI‑compatible provider 列表 | 与 **#3485**（MiniMax‑M4 支持）同属“多模型提供者”方向 | **下一次 Minor Release**（预计 Q1 2027） |
| **#3485** | 直接 Provider 中加入 MiniMax‑M4 预设模型 | 独立实现，已提交 PR | **当前 Sprint**（已在 Review 阶段） |
| **#3483** | 保持 DuckDuckGo 片段与结果对应 | 与搜索插件相关的 Bug 修复 | **后续 Patch**（待审） |

**路线图建议**  
- **短期（1‑2 周）**：完成 PR #3485 的审查并合并，随后在文档中加入 MiniMax‑M4 示例。  
- **中期（1 个月）**：评估并实现 #3484 中的 provider 注册机制，考虑在 **v0.4** 中提供统一的 `providers.yaml` 配置。  
- **长期（3‑6 个月）**：在多代理框架（#423）上继续扩展 **模型路由** 与 **工具调用** 能力，实现“一键切换”不同 AI Provider。

---

## 7️⃣ 用户反馈摘要（来自 Issue #3475 评论）

- **痛点**：在 Chrome 浏览器中使用 Web‑Chat 时，随着对话长度增长，输入框出现明显卡顿，影响实时交互。  
- **使用场景**：用户在 **长对话、工具输出频繁** 的情境下（如代码审查、调试）最易受影响。  
- **满意点**：项目团队响应迅速，24 h 内提交并合并了针对渲染逻辑的优化（PR #3476），显示出 **高效的维护节奏**。  
- **改进建议**：用户期待在 **设置面板** 中可手动开启/关闭实时渲染，以在低配置机器上进一步提升流畅度。

---

## 8️⃣ 待处理积压

| 编号 | 类型 | 当前状态 | 备注 |
|------|------|----------|------|
| **#3483** | PR (Bugfix) | Open / Stale | 已收到社区反馈，建议尽快合并以避免搜索结果错位。 |
| **#3484** | Issue (Feature) | Open / Stale | 需求来自外部企业用户，具备较高的商业价值。 |
| **#3485** | PR (Feature) | Open / Stale | 实现 MiniMax‑M4 支持，已通过 CI，等待最终审查。 |
| **#2379** | PR (Feature) | Closed (but未在 Release 中标记) | 需要在文档和示例中补充 Telegram 编排的使用说明。 |
| **#423** | PR (Enhancement) | Closed (WIP) | 虽已合并，但仍处于 **“实验性”** 状态，后续需要完整的单元/集成测试。 |

> **建议**：维护者可在本周内安排一次 **“Stale Issues/PRs 清理”** 会议，重点审议 #3483 与 #3484，确保关键功能与 bug 不被长期搁置。

---

### 结语
今日的提交与合并显示 **PicoClaw 正在从基础设施（依赖升级、性能修复）向功能扩展（多代理协作、外部 Provider 接入）双向推进**。社区对新模型支持和统一 API 的需求明显上升，建议在下一次版本规划中将这些需求列为重点，以保持项目的创新活力与用户黏性。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw 项目日报 – 2026‑12‑12**  
（来源：NanoClaw GitHub – 过去 24 小时）

| 统计 | 说明 |
|------|------|
| Issues | 5 条（2 open，3 closed） |
| PRs | 12 条（7 open，5 merged/closed） |
| Releases | 0 条 |

---

### 1. 今日速览  
NanoClaw 维持了稳健的日常迭代节奏。过去 24 小时共产生 5 条 Issues（2 新、3 关闭）与 12 条 PR（5 合并、7 待审）。核心功能与安全层面均有进度，尤其是对代理支持与 Codex 版本的更新。整体活跃度保持在中等偏上水平，且社区反馈已被快速响应。

---

### 2. 版本发布  
**无** 新版本发布。  
（暂无版本变更，项目仍以 v2026.11.0 为主线。）

---

### 3. 项目进展  
| PR | 状态 | 关键变更 | 业务价值 |
|----|------|----------|----------|
| **#4670** | ✅ 合并 | Pin Codex 0.177.1 以兼容 GPT‑6.3 Astra | 保障 ChatGPT 登录群组能够使用新模型；减少因版本不符导致的登录错误。 |
| **#4567** | ✅ 合并 | 禁用 `tag.gpgSign` 生成备份标签 | 避免在开启 `git tag.gpgsign` 时更新流程失败，提升 CI/CD 的鲁棒性。 |
| **#4288** | ✅ 合并 | 在 Slack Webhook 模式下计数 webhook 成功 | 修复误判 Slack 连接成功的问题，提升监控与告警准确率。 |
| **#4618** | ✅ 合并 | 使 release‑target‑check 与 git 配置隔离 | 消除因 `fetch.prune=true` 引发的测试失败，提升 CI 可靠性。 |
| **#4091** | ✅ 合并 | 固定测试文件模式以避免 umask 影响 | 解决 `/update‑nanoclaw` 在 `umask=002` 的主机上验证失败的回归。 |

**合并量**：5 条  
**功能与修复**：涵盖安全硬化、依赖升级、Slack/WhatsApp 适配、Git 配置兼容等多方面，整体推动了核心稳定性与可扩展性。

---

### 4. 社区热点  
| 议题 | 状态 | 讨论链接 |
|------|------|----------|
| **#4671 – Hardening / proxy configuration** | Open | https://github.com/nanocoai/nanoclaw/issues/4671 |
| **#4668 – Per‑group image build ignores host proxy** | Open | https://github.com/nanocoai/nanoclaw/issues/4668 |
| **#4669 – Fix: per‑group image build forwards proxy** | Open | https://github.com/nanocoai/nanoclaw/pull/4669 |
| **#4670 – Codex pin** | Closed | https://github.com/nanocoai/nanoclaw/pull/4670 |

**分析**  
- **#4671 / #4668** 讨论聚焦于在仅能通过代理访问外网的环境中，如何确保 per‑group 镜像构建能够正常拉取依赖。两项议题均已得到 PR #4669 的技术解决方案，但仍处于待评审状态。  
- **#4670** 通过 Pin Codex 版本，解决了 ChatGPT 登录后因 Codex 版本不符导致的模型访问失败，受到社区广泛关注。

---

### 5. Bug 与稳定性  
| 级别 | Bug | 状态 | Fix PR |
|------|-----|------|--------|
| **高** | #4074 – group‑skills 测试文件模式硬编码导致 umask 问题 | ✅ 已修复 | #4091 |
| **中** | #4616 – release.test.ts 在 `fetch.prune=true` 下失败 | ✅ 已修复 | #4618 |
| **中** | #4566 – 更新失败于 `git tag.gpgsign=true` | ✅ 已修复 | #4567 |
| **中** | #4668 – per‑group image build 忽略 host proxy | Open | #4669 |
| **低** | #4671 – Hardening / proxy 配置 | Open | #4669 (相关) |

**概览**  
- 过去 24 小时共修复 3 条 Bug，且所有已关闭 Bug 均已提交对应 PR。  
- 仍待解决的代理相关 Bug 已在 PR #4669 解决路径上，预计将在下次审核后合并。

---

### 6. 功能请求与路线图信号  
| 需求 | PR | 路线图影响 |
|------|----|------------|
| **Proton Mail adapter via Bridge** | #4218 / #3726 | 直接实现 Proton Mail 作为本地 IMAP/SMTP 通道；已完成技能与适配器分离，可在下一版本 `v2026.12.0` 作为正式功能发布。 |
| **Claude safeguard‑refusal recovery** | #4660 | 提升 Claude Chat 的健壮性；计划在 `v2026.12.0` 版本中加入。 |
| **Agent‑runner crash recovery** | #4484 | 预防更新过程中磁盘空间不足导致服务停止；已在 PR 中实现检查，建议纳入下一个发布。 |

**评估**  
- **Proton Mail** 需求已进入主线（#4218）并通过审核，预计在即将来临的 `v2026.12.0` 中上线。  
- **Claude** 与 **Agent‑runner** 的改进仍在讨论中，已提交 PR 但需进一步测试后才能合并。

---

### 7. 用户反馈摘要  
- **Slack Webhook 计数**：#4288 反馈 Webhook 模式下 Slack 状态误判导致监控报警失效。  
- **Git 配置导致测试失败**：#4616 说明全球 `fetch.prune=true` 会影响 `git fetch` 的结果，导致 release 流程异常。  
- **umask 影响**：#4074 与 #4091 讨论了在不同文件权限下 `/update‑nanoclaw` 的验证失败，用户在低权限系统上使用时遇到问题。  
- **代理环境**：#4668 与 #4671 的讨论显示，许多用户在受限网络环境（如企业内部）使用 NanoClaw，代理支持成为关键需求。  

> **用户痛点**：代理兼容性、CI 环境稳定性、Slack 与 WhatsApp 通道的正确状态报告。  
> **满意点**：快速响应与及时修复，尤其是 Git 与 umask 相关的 bug 修复。

---

### 8. 待处理积压  
| 项目 | 状态 | 关注点 |
|------|------|--------|
| **#4671 – Hardening / proxy** | Open | 需要 PR #4669 的审查与合并，影响代理配置的使用体验。 |
| **#4668 – Proxy ignored** | Open | 与 #4671 相关，若未解决将继续阻碍在代理环境下的 per‑group 镜像构建。 |
| **#4484 – Snapshot space check** | Open | 影响更新过程的安全性，建议在下一次 release 前完成。 |
| **#4660 – Claude chat recovery** | Open | 提升 Claude Chat 的可用性，对关键用户场景重要。 |

> **建议**：对上述 Issue 进行优先级排序，尤其是代理相关议题，建议在 `v2026.12.0` 之前完成合并，以保障在企业网络环境中的可用性。

---

**结语**  
NanoClaw 今日在安全、依赖升级、错误修复与功能扩展方面均有可观进展。持续的 Issue 讨论和 PR 评审表明社区活跃度保持稳定，项目整体健康度良好。请维护团队关注待处理的代理与更新相关议题，确保即将发布的 `v2026.12.0` 能够兼顾功能与稳定性。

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

**LobsterAI 项目动态日报**  
*时间：2026‑12‑12* | *来源：GitHub（netease‑youdao/LobsterAI）*

---

### 1. 今日速览  
- 过去 24 小时内无 Issues 产生，表明社区日常反馈相对平稳。  
- 同期共完成 6 条 PR 的合并/关闭，保持了项目持续迭代。  
- 同日发布了两次正式版本（12.11 与 12.9），说明发布节奏保持在每两周一次。  
- 主要关注点在于 App 更新 UX、云同步功能以及远程交互的恢复机制，整体活跃度维持在中等偏上。  

### 2. 版本发布  
| 版本 | 日期 | 主要变更 | 破坏性变更 | 迁移/注意事项 |
|------|------|----------|------------|----------------|
| **LobsterAI 2026.12.11** | 2026‑12‑11 | - 重构 App 更新弹窗与启动后「What's New」体验。<br>- 默认开启 Custom Agent 云同步。<br>- 远程同步热点路径加速。<br>- 交互恢复（turn/session）更强。<br>- iOS/Android v1.0.2 同步。 | 无 | 无 |
| **LobsterAI 2026.12.9** | 2026‑12‑09 | - 推出原生 iOS/Android 伴随 App。<br>- 统一跨 8 个消息平台的 IM slash 命令。<br>- 内嵌 Cowork 审批 dock。<br>- 统一子代理委托。<br>- 大幅提升云同步与压缩效率。 | 无 | 需要在项目配置中开启 `enableNativeApp` 以启用原生 App 模式。 |

> **发布说明链接**  
> - 12.11: https://github.com/netease-youdao/LobsterAI/releases/tag/2026.12.11  
> - 12.9: https://github.com/netease-youdao/LobsterAI/releases/tag/2026.12.9  

### 3. 项目进展  
| PR | 状态 | 关键改动 | 业务价值 |
|---|---|---|---|
| **#3385** | 合并 | 将 `release/2026.12.10` 合并入主分支；包含 18 PR 与 63 次提交。 | 统一发布流程，减少手动操作。 |
| **#3384** | 合并 | 重新设计 App 更新对话框，添加启动后「What's New」滚动日志。 | 改善用户安装体验，降低升级阻塞。 |
| **#3383** | 合并 | 将 Custom Agent 配置同步独立出来，默认开启云同步。 | 提升多设备协作一致性。 |
| **#3380** | 合并 | 将安装阶段 UI 与实时进度同步，新增 `AppUpdateInstallStage`。 | 增强更新透明度与错误定位。 |
| **#3381** | 合并 | 增加远程 Turn 恢复诊断与恢复提示。 | 降低因网络波动导致的交互中断。 |
| **#3382** | **待修复** | 修复 Cowork 搜索时 ASCII 片段被错误截断的问题。 | 提升搜索准确性与可用性。 |

> **PR 链接**  
> - #3385: https://github.com/netease-youdao/LobsterAI/pull/3385  
> - #3384: https://github.com/netease-youdao/LobsterAI/pull/3384  
> - #3383: https://github.com/netease-youdao/LobsterAI/pull/3383  
> - #3380: https://github.com/netease-youdao/LobsterAI/pull/3380  
> - #3381: https://github.com/netease-youdao/LobsterAI/pull/3381  
> - #3382: https://github.com/netease-youdao/LobsterAI/pull/3382  

**整体推进量**：完成 5 条合并 + 1 条修复，累计 **63 次提交**，覆盖了 UI、云同步、远程交互与错误处理等核心模块，项目迭代速率保持稳定。

### 4. 社区热点  
- **#3382（修复搜索问题）** 是唯一待处理 PR，已在讨论区获得 3 级关注。  
- 由于无 Issues，社区活跃度主要集中在 PR 讨论。  
- 关注点：Cowork 搜索的 Unicode 兼容性，体现了用户对多语言支持的需求。  

> **热点链接**  
> - #3382: https://github.com/netease-youdao/LobsterAI/pull/3382  

### 5. Bug 与稳定性  
| Bug | 说明 | 严重程度 | Fix PR |
|-----|------|----------|--------|
| 搜索 ASCII 片段被截断 | 由于 Unicode `İ` 导致 SQLite `LIKE` 结果不完整 | 中 | #3382 |
| 无 | 无其他 Bug 报告 | — | — |

> **Bug 链接**  
> - #3382: https://github.com/netease-youdao/LobsterAI/pull/3382  

### 6. 功能请求与路线图信号  
- **Custom Agent 云同步**（#3383）已正式加入主线，表明云协作是未来重点。  
- **原生 App 支持**（#12.9 里）与 **IM slash 命令** 统一，预示后续会进一步扩展跨平台交互。  
- **远程 Turn 恢复诊断**（#3381）暗示后续版本将加大对网络异常恢复的关注。  

### 7. 用户反馈摘要  
- 目前无新 Issue，社区反馈主要通过 PR 讨论体现，主要痛点为 **更新体验** 与 **云同步一致性**。  

### 8. 待处理积压  
| 议题 | 当前状态 | 建议行动 |
|------|----------|----------|
| **#3382** | 已提交、待修复 | 关注代码审查进度，尽快提交修正后合并。 |
| **旧 PR/Issue** | 无 | 维持监控，确保无遗留安全/兼容性问题。 |

> **积压链接**  
> - #3382: https://github.com/netease-youdao/LobsterAI/pull/3382  

---

**结语**：本日 LobsterAI 维持了稳定的发布节奏与持续的功能改进，尤其在用户体验与多设备同步方面做出了实质性提升。建议关注待处理的搜索 bug，并在后续版本中继续强化云同步与网络恢复机制。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报
**日期**: 2026-12-12
**来源**: [GitHub moltis-org/moltis](https://github.com/moltis-org/moltis)

---

## 1. 今日速览

Moltis 今日展现出极高的开发活跃度，**22 条 Pull Request 全部由核心维护者 `penso` 提交**，显示项目正处于密集的功能迭代与架构重构期。今日无新的 Issue 产生，社区争议或用户反馈暂时处于静默状态，重点完全集中在代码层面的功能落地。

开发重心明显向 **v2 路线图** 倾斜，特别是围绕 **虚拟 Mac (Virtual Mac)** 基础设施、多平台客户端（Android/iOS/Desktop）的会话管理以及远程 SSH 网关能力进行了大规模堆叠式开发（Stacked PRs）。项目整体呈现出“快速造桥、铺路”的特征，大量基础能力正在为后续的稳定版发布做预备。

---

## 2. 版本发布

今日无新版本发布（Releases: 0）。
当前仓库主要处于功能分支合并与测试阶段，尚未触发自动或手动发布流程。

---

## 3. 项目进展

今日**已合并/关闭 2 条 PR**（具体编号未在详情列表展示，但根据上下文推断为前期基础依赖），为后续功能铺平道路。
虽然大部分重磅 PR 仍处于 OPEN 状态等待合并，但通过代码结构可以看出项目正在完成以下关键模块的闭环：

*   **虚拟 Mac 核心引擎构建**：建立了从底层监督者（Supervisor）到上层 UI 控制的完整链路。
    *   实现了基于 Apple Virtualization.framework 的独立 helper 进程，负责 VM 生命周期管理，确保与主桌面进程隔离。
    *   引入了资源预留机制（RAM/Disk/Slots），防止因资源不足导致的会话崩溃。
*   **多端会话一致性**：
    *   **Android**：新增本地 HTTPS 服务器支持，实现了 Keystore 保护的凭证管理和 WebSocket 流式对话。
    *   **iOS**：增强了服务器切换时的会话恢复能力，确保跨主机切换时历史和审批状态的持久化。
    *   **Desktop (Mac)**：重塑了 "All-in-One" 配置体验，引入了 DMG 打包签名流程，并建立了通过 SSH 连接内部持久网关的能力。
*   **安全与隔离增强**：
    *   在 `#1381` 和 `#1384` 中引入 `guest.send` 指令，限制虚拟 Mac 工具仅在特定授权聊天轮次中激活，加强了沙箱隔离策略。

**评价**：项目今日在“虚拟 Mac”这一核心差异化功能上取得了实质性突破，从概念验证走向可工程化的落地阶段。

---

## 4. 社区热点

*注：今日所有展示的 20 条 PR 评论数均标记为 `undefined` 或 0，且无 Issue 更新。因此，社区热点并非来自外部用户的讨论，而是来自**核心开发者 `penso` 的高密度垂直开发**。*

**热点流向分析**：
所有 22 条 PR 中，有 **19 条** 贡献者为 `penso`。这表明今日的项目动态完全由核心维护者驱动，具有以下特征：

1.  **虚拟 Mac (Virtual Mac) 集群**：
    *   涉及 PR: `#1372` (监督者), `#1377` (租约绑定), `#1379` (Agent 配置), `#1382` (Watch 管理), `#1384` (授权单轮)。
    *   **信号**：这是一个典型的 “Stacked PR” 策略，即底层 PR 合并后才能安全合并上层 PR。这表明虚拟 Mac 功能将作为 v2 的核心特性打包发布。
2.  **移动端与会话恢复**：
    *   涉及 PR: `#1370` (Android 原生会话), `#1368` (iOS 漫游恢复)。
    *   **信号**：项目正试图解决移动端弱网环境或网络切换时的会话丢失痛点，提升用户体验的连续性。

**分析**：由于缺乏外部互动数据，无法判断用户对今日变更的具体反应，但核心团队的快速迭代显示出极强的交付意愿。

---

## 5. Bug 与稳定性

今日**未新增**用户报告的 Bug Issue。
然而，从代码变更内容中可以识别出团队正在**预先修复**的潜在稳定性风险：

*   **资源耗尽风险**：
    *   PR `#1369` 和 `#1383` 明确增加了“在安装或启动前预留主机内存、磁盘空间和 Mac 槽位”的逻辑。
    *   *推断*：此前可能存在因并发启动多个虚拟 Mac 导致宿主系统 OOM 或磁盘写满的问题，今日代码已加入防御性 lease (租约) 机制。
*   **会话状态丢失**：
    *   PR `#1368` (iOS) 和 `#1370` (Android) 强调了“Reconnect”和“Restore”逻辑。
    *   *推断*：移动端在网络抖动或应用切换时，WebSocket 断开曾导致会话上下文或待审批条目丢失，今日修复了状态持久化问题。
*   **未预期的垃圾数据**：
    *   `#1374` 提到了 sheprd relays 的验证，可能修复了通过中继通信时的身份验证或流式传输截断问题。

**结论**：今日无公开 Bug 报告，但代码层面大量涉及“状态恢复”、“资源预检”和“权限隔离”，暗示项目处于修复早期架构缺陷的关键期。

---

## 6. 功能请求与路线图信号

今日虽然无新 Issue 请求，但 PR 内容直接揭示了 **Moltis v2** 的明确路线图：

1.  **虚拟 Mac 桌面环境**：
    *   根据 `#1366` (Document the Moltis v2 roadmap)，项目正式确认支持在 Mac 上运行最多 2 个 macOS 客人（Guests）和有限的 Linux guests。
    *   `#1373` 确认了 All-in-One macOS 应用将以 DMG 格式分发，并包含签名和公证，预示 v2 将提供独立安装包，而不仅仅是依赖现有 macOS 环境。
2.  **远程控制与 SSH 网关**：
    *   `#1367` 和 `#1380` 展示了通过 SSH 隧道运行持久 Moltis 网关的能力，允许用户将计算负载卸载到云服务器（如 DigitalOcean，见 `#1375`），并在本地 Desktop 监控。
3.  **Web 搜索增强**：
    *   `#1358` 引入了可选的 `Context` web search provider，暗示 v2 将提供更多第三方搜索后端支持，不再局限于默认的 Brave。

**预测**：下一版本（v2 Alpha/Beta）极有可能包含 **虚拟 Mac 管理界面** 和 **完善的多端同步会话** 功能。

---

## 7. 用户反馈摘要

*今日无 Issue 评论数据，无法提炼真实用户痛点。*

**替代视角：开发者隐含的用户痛点**
通过 PR 描述反推用户关切：
*   **Android/iOS 用户**：希望在切换服务器或网络不稳定时，**不丢失当前聊天历史和待处理审批**（Ref: #1368, #1370）。
*   **Desktop 用户**：希望有一个**自助式的、清晰的虚拟 Mac 安装和启动向导**，并能看到具体的进度和错误恢复选项，而不是黑盒失败（Ref: #1378, #1382）。
*   **安全敏感用户**：关注凭证存储的安全性（Android Keystore）以及虚拟环境的隔离性（Ref: #1370, #1381）。

---

## 8. 待处理积压

*   **主要积压**：今日新增的 **20 条 OPEN PR** 均依赖于彼此形成堆叠链。
    *   例如：`#1372` (Supervisor) 是 `#1377` (Leases) 的基础，而 `#1377` 又是 `#1379` (Agent) 和 `#1381` (Tools) 的基础。
    *   **风险**：如果最底层的 `#1372` 或 `#1369` 在代码审查中发现严重设计缺陷，将阻塞整个虚拟 Mac 功能线的合入。
*   **旧 PR 跟进**：PR `#1358` (Context web search) 创建于 2026-12-10，截至今日仍未合并，评论数为 0。需确认是否因缺少 CI 构建或审查者空缺而停滞。

**建议**：
1.  维护团队需优先解析**虚拟 Mac 堆叠链**中最底层的 PR（`#1372`, `#1369`），以解锁上层功能。
2.  关注 `#1366` (Roadmap Doc) 的合并，确保开发方向与文档预期一致，避免后续功能返工。
3.  检查 `#1358` 是否需要社区反馈或额外测试才能合并。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报 (2026-12-12)

## 1. 今日速览
过去 24 小时内，CoPaw 项目保持**中等偏高活跃度**，共产生 13 条 Issue 更新和 8 条 PR 更新，但**无代码合并或新版本发布**，所有 PR 均处于评审或待合并状态。今日社区焦点集中在**核心稳定性修复**（如 WebSocket 升级错误、SQLite 孤儿行导致启动失败）以及**开发者体验优化**（如 macOS 本地 Whisper 支持、并行 Agent 调用文档）。值得注意的是，多位贡献者（如 `yaozy2020`）密集提交了针对 `main` 分支特定 commit 的 Bug 报告，表明当前开发构建版本存在若干边缘场景下的功能回归，急需社区关注以保障下一 Beta 版本的稳定性。

## 2. 版本发布
**无新版本发布。**
注：Issue [#9208](https://github.com/agentscope-ai/QwenPaw/issues/9208) 提到了 `v2.3.1-beta.3` 的安装验证任务，表明该 Beta 版本可能已在近期发布或处于发布流程收尾阶段，但今日无新的 Release 标签更新。

## 3. 项目进展
今日**无 PR 合并**。现有的 8 个 Open PR 均为待处理状态，项目主要处于“代码已提交、等待评审/自动化测试通过”的停滞或评审期。

**重点在途 PR 分析：**
*   **[feat] 运行时基础路径部署支持** ([#8719](https://github.com/agentscope-ai/QwenPaw/pull/8719)): 这是一个标记为 `size/XXXL` 的大型功能 PR，旨在解决反向代理环境下 Console 前端资源路径错误问题。该功能若能合并，将显著提升 CoPaw 在企业级网关部署场景下的兼容性。
*   **[feat] 可插拔会话存储** ([#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154)): 同样为 `size/XXL` 级 PR，引入了通过插件系统自定义 Session 存储后端的能力（默认仍为 SQLite）。这为未来支持分布式存储或云端同步奠定了架构基础。
*   **[docs] 并行前台委派指南** ([#9213](https://github.com/agentscope-ai/QwenPaw/pull/9213)): 首次贡献者合并的文档改进，指导模型在独立任务中并行调用多个 Agent，提升了多 Agent 协作的效率上限。

## 4. 社区热点
今日讨论最活跃且反映实际使用痛点的内容主要集中在 **多 Agent 并行性** 和 **MCP 交互体验**：

*   **[enhancement] Multiple Chat Agents** ([#9134](https://github.com/agentscope-ai/QwenPaw/issues/9134))
    *   **状态**: Open, 3 comments
    *   **热点分析**: 用户 `wheza99` 提出希望 Agent 能在单次请求中**并行**调用 `chat_agents` 工具，而非串行等待。这与 PR [#9213] 的文档引导相呼应，显示出高阶用户对**低延迟多 Agent 编排**的强烈需求。
    *   **诉求**: 提升复杂任务的处理速度和响应实时性。

*   **[enhancement] MCP Tools & Permissions UX** ([#9191](https://github.com/agentscope-ai/QwenPaw/issues/9191))
    *   **状态**: Open, 2 comments
    *   **热点分析**: 用户抱怨前端 UI 在切换 MCP 工具权限（Ask/Allow/Deny）时面板会自动关闭，导致批量修改权限极其低效。
    *   **诉求**: 优化前端交互逻辑，支持批量操作，降低管理成本。

## 5. Bug 与稳定性
今日报告了多个高严重性 Bug，部分已有对应的 Fix PR，部分仍开放。按影响程度排序如下：

| 严重性 | Issue/PR | 描述 | 状态 | 关联 Fix |
| :--- | :--- | :--- | :--- | :--- |
| **Critical** | [#9215](https://github.com/agentscope-ai/QwenPaw/issues/9215) | **Workspace 启动失败**：`transcript_catalog.db` 中存在指向缺失文件的孤儿行，导致整个工作区无法启动，所有请求返回 500。 | OPEN | 暂无 |
| **High** | [#9219](https://github.com/agentscope-ai/QwenPaw/issues/9219) | **SDK WebSocket 500 错误**：当 Worker 和 Uvicorn 同时提供 `Date` 头时，WebSocket 升级失败。 | OPEN | 暂无 |
| **High** | [#9216](https://github.com/agentscope-ai/QwenPaw/issues/9216) | **出站路由错误降级**：`OUTBOUND_TARGET_UNKNOWN` 被 RPC 层错误地转化为 `INTERNAL_ERROR`，导致永久失败的消息被不断重试，且无法重放。 | OPEN | 是 ([#9217](https://github.com/agentscope-ai/QwenPaw/pull/9217)) |
| **Medium** | [#9218](https://github.com/agentscope-ai/QwenPaw/issues/9218) | **Standalone Agent URL 构建失败**：当 host 记录为 `::1` (IPv6) 时，工具构建无效 API URL 导致连接失败。 | OPEN | 暂无 |
| **Medium** | [#9220](https://github.com/agentscope-ai/QwenPaw/issues/9220) | **端口 0 启动问题**：使用 `--port 0` 时，Relay 目标和 channel ingress 未正确继承 Uvicorn 绑定的实际端口。 | OPEN | 暂无 |
| **Medium** | [#8875](https://github.com/agentscope-ai/QwenPaw/issues/8875) | **MCP streamable_http 错误掩盖**：服务器 4xx 错误被掩盖为 "not connected"，导致会话抖动。 | CLOSED | 已关闭 |
| **Low** | [#6831](https://github.com/agentscope-ai/QwenPaw/issues/6831) | **macOS Local Whisper**: 后端 PATH 缺失 `/opt/homebrew/bin`，导致 Homebrew 安装的 ffmpeg 无法被识别。 | OPEN | 是 ([#9212](https://github.com/agentscope-ai/QwenPaw/pull/9212)) |
| **Low** | [#9209](https://github.com/agentscope-ai/QwenPaw/issues/9209) | **STRATA 上下文溢出分类错误**：特定的 400 错误未被识别为 context overflow，导致 Scroll recovery 机制未触发。 | OPEN | 是 ([#9210](https://github.com/agentscope-ai/QwenPaw/pull/9210)) |

**稳定性评估**：核心数据完整性问题（#9215）和底层网络协议问题（#9219, #9220）可能对生产环境造成严重影响，建议社区优先处理。

## 6. 功能请求与路线图信号
根据今日 Issues 和 PR，以下功能可能纳入近期路线图：

1.  **并行 Agent 编排支持**：Issue [#9134] 明确提出并行调用需求，且 PR [#9213] 已在文档层面引导此行为。未来版本可能会在 Agent 框架或 Tool 定义层面正式支持 Promise 式并行执行。
2.  **灵活的前端部署能力**：PR [#8719] (XXXL size) 正在推进，表明官方高度重视在子路径（Sub-path）下的部署需求，这将使 CoPaw 更容易集成到现有的内部平台中。
3.  **MCP 管理体验优化**：Issue [#9191] 指出的权限管理 UI 痛点，预计将在后续的 Console 前端迭代中修复，以适配更复杂的 MCP 工具链管理场景。

## 7. 用户反馈摘要
*   **痛点**：
    *   **部署复杂性**：用户在 macOS 本地部署时遭遇 PATH 环境问题 (#6831)，在反向代理部署时遭遇路径问题 (#8719 相关)，表明开箱即用的本地/边缘部署体验仍有改进空间。
    *   **错误提示不直观**：MCP 连接错误掩盖 (#8875) 和出站路由错误降级 (#9216) 均导致用户难以快速定位问题根源，增加了调试成本。
*   **场景**：
    *   高级用户正在深入探索多 Agent 协作场景，并对单次请求内的并发性能敏感 (#9134)。
    *   开发者倾向于使用 `standalone` 或 `SDK` 模式进行集成，这两个模块近期 Bug 密集，说明集成路径正在被广泛使用。
*   **正面反馈**：
    *   虽然 Bug 较多，但社区响应迅速，多数 Bug 提交者在当日或次日即提交了详细的复现步骤和关联的 Fix PR，展现了良好的社区协作精神。

## 8. 待处理积压
需维护者重点关注以下长期停滞或高复杂度任务：

*   **[Under Review, size/XXXL] Runtime base-path deployment** ([#8719](https://github.com/agentscope-ai/QwenPaw/pull/8719)):
    *   **风险**: 该 PR 体量巨大且已停滞超过一个月（创建于 11-13）。由于涉及前端资源加载和后端 API 路由的核心逻辑，评审和测试负担重。若长期不合并，将阻碍企业用户在非根路径域名下部署 CoPaw。
*   **[Under Review, size/XXL] Pluggable session storage** ([#9154](https://github.com/agentscope-ai/QwenPaw/pull/9154)):
    *   **风险**: 架构级变更，若不及时评审，可能阻塞其他依赖存储层的后续功能开发。

**建议**：鉴于今日无合并且存在多个 Critical/High Bug，建议项目维护者在下个周期优先介入 #9215 (DB 孤儿行) 和 #9219 (WS Date 头) 的调查，并在适当时候推动大型 PR 的最终评审，以打破当前的代码合并停滞状态。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报（2026-12-12）

## 1. 今日速览
ZeroClaw 今日整体保持高强度的迭代与重构节奏。过去 24 小时内，社区共处理 **28 条 Issue**（新开/活跃 23 条，已关闭 5 条）以及 **50 条 Pull Request**（待合并 44 条，已合并/关闭 6 条）。
今日的核心焦点集中在 **V5 配置架构重构与多模型注册表（Provider Registry）的推进**（支持运行时不重启切换 Agent 模型）、**持久化内存（Memory Subsystem）的修复与可观测性改进**，以及 **守护进程级 OIDC 认证安全增强**。项目整体健康度良好，重构 PR 正在有序分层推进。

---

## 2. 版本发布
*今日无新版本发布。*

---

## 3. 项目进展

今日多个关键 Bug 和 ZeroCode 配置体验优化合并落地，同时大型重构 PR 链取得突破：

- **SOP 隐式失效严重 Bug 修复**：[#9779](https://github.com/zeroclaw-labs/zeroclaw/issues/9779) 已关闭。之前当用户使用文档默认的 `sops_dir` 时，守护进程启动路径会静默跳过 SOP 加载，导致 Cron 和 Channel 引擎在无报错、无日志的情况下无法加载 SOP。
- **ZeroCode 交互与配置体验优化**：
  - [#11487](https://github.com/zeroclaw-labs/zeroclaw/issues/11487) 已关闭：在 ZeroCode 配置界面中为高风险的删除（Delete）和重置（Reset）操作增加了二次确认弹窗。
  - [#11489](https://github.com/zeroclaw-labs/zeroclaw/issues/11489) 已关闭：提升了 ZeroCode 中 Config 字段的展示可读性，完整保留配置路径、单位、默认值及完整描述。
- **工具与 CLI 修复**：
  - [#13116](https://github.com/zeroclaw-labs/zeroclaw/issues/13116) 已关闭：修复了 `glob_search` 工具在处理 Windows 盘符（如 `C:\`）和 `~/` 路径时误判绝对路径门禁的漏洞。
  - [#13244](https://github.com/zeroclaw-labs/zeroclaw/issues/13244) 已关闭：修复了 `install.sh --dry-run` 在预设选项下无法拦截未知 `--features` 参数的问题。
- **V5 配置与多模型注册表巨型重构链**：
  - [#13283](https://github.com/zeroclaw-labs/zeroclaw/pull/13283)、[#12448](https://github.com/zeroclaw-labs/zeroclaw/pull/12448) 及包含 [#12450](https://github.com/zeroclaw-labs/zeroclaw/pull/12450)-[#12457](https://github.com/zeroclaw-labs/zeroclaw/pull/12457) 的系列 PR 栈已进入最终评审阶段。该变更将配置从 V4 迁移至 V5，解耦连接与模型定义，实现单个 Agent 在不重启 Daemon 的情况下无缝切换模型。

---

## 4. 社区热点

今日讨论最活跃的话题围绕 **内存系统在默认配置下的缺陷** 以及 ** Agent 模型的动态热切换**：

1. **默认无 Embedding 模式下的内存失效争议** ([Issue #13267](https://github.com/zeroclaw-labs/zeroclaw/issues/13267))
   - **痛点分析**：当系统处于默认配置 `embedding_provider = "none"`（仅基于关键字召回）时，记忆整合引擎（Consolidation）写入的 `daily_...` 和 `core_...` 记忆在后续对话 Turn 中完全无法被注入上下文。用户反馈这导致 Agent“失忆”，看似保存了记忆却永远读取不到。
   - **推进**：开发者正在提议 [#13268](https://github.com/zeroclaw-labs/zeroclaw/issues/13268) 和 [#13269](https://github.com/zeroclaw-labs/zeroclaw/issues/13269) 以提供更细粒度的控制和日志可观测性。

2. **v0.10 不重启 Daemon 动态修改 Agent 模型** ([Issue #13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258) / [PR #13282](https://github.com/zeroclaw-labs/zeroclaw/pull/13282) / [PR #13261](https://github.com/zeroclaw-labs/zeroclaw/pull/13261))
   - **诉求**：运维人员希望在某个 Agent 执行任务期间，动态将其从云端大模型切换至本地模型，同时不影响其他正在排队或执行工具的 Agent。

3. **SimpleX 隐私通道及加密语音/通话集成** ([PR #12316](https://github.com/zeroclaw-labs/zeroclaw/pull/12316))
   - **诉求**：社区提交了对去中心化、高度隐私保护的 SimpleX 协议的完整支持，包括语音留言转录与加密语音呼叫的接入。

---

## 5. Bug 与稳定性

按严重程度排列：

1. **[S1 - 工作流阻塞] Web Dashboard 中途打断 Agent 丢失上下文**
   - **现象**：当 Agent 正在思考或调用工具时，用户在 WebUI 中点击 Stop 停止 Agent，会导致该轮 Turn 的工具调用和思考过程完全从上下文记录中抹除，下一条消息发出时如同前一步从未发生。
   - **状态**：OPEN | 链接: [Issue #8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794) | 暂无明确 Fix PR，风险极高。

2. **[S2 - 功能降级] 无 Embedder 时每轮对话内存注入失效**
   - **现象**：默认纯文本/关键字模式下，已整合的核心/日常记忆不会被重新注入上下文。
   - **状态**：OPEN | 链接: [Issue #13267](https://github.com/zeroclaw-labs/zeroclaw/issues/13267) | 关联讨论 PR [#13276](https://github.com/zeroclaw-labs/zeroclaw/pull/13276)。

3. **[S3 - 认证失效] OpenAI Codex 设备码登录返回 404**
   - **现象**：执行 `zeroclaw auth login --model-provider openai-codex --device-code` 报 404，原因是使用了旧版/已废弃的 OpenAI 端点。
   - **状态**：OPEN | 链接: [Issue #10828](https://github.com/zeroclaw-labs/zeroclaw/issues/10828)。

4. **[S3 - 状态异常] 重置 Session 时未决的标题生成请求导致旧标题覆盖新 Session**
   - **现象**：在 Dashboard Turn 触发标题异步生成时重置 Session，异步返回的旧标题仍会被写回已清空的 Session 元数据中。
   - **状态**：OPEN | 链接: [Issue #13246](https://github.com/zeroclaw-labs/zeroclaw/issues/13246)。

---

## 6. 功能请求与路线图信号

- **v1.0.0 路线图** ([Tracker #12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712))：官方持续更新通往 v1.0.0 正式版的演进计划，重点包含安全边界、通道能力完善及模型注册表升级。
- **本地宿主隔离与远程文件工具 (RFC)** ([RFC #12690](https://github.com/zeroclaw-labs/zeroclaw/issues/12690) / [RFC #12494](https://github.com/zeroclaw-labs

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*