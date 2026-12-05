# OpenClaw 生态日报 2026-12-05

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-05 02:09 UTC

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
*日期：2026‑12‑05*  
*数据来源：GitHub（Issues 6 条，Pull Requests 37 条，最近 24 h）*

---

## 1. 今日速览
- 项目活跃度极高：在过去 24 h 内产生 **37 条 PR 变动**（仅 4 条待合并），其中 **33 条已合并/关闭**，显示核心维护者与贡献者正集中冲刺功能完善与性能调优。  
- Issues 侧重于 **功能需求**（3 条打开）与 **关键缺陷**（3 条已关闭），说明社区仍在积极提出新特性并帮助定位回归问题。  
- 没有新 Release 发布，当前代码基于最近的合并提交继续演进。  
- 主要改进围绕 **Web UI 可用性、执行工具安全、MiniMax 模型支持、会话压缩与性能提升**，整体趋势向 **更稳健的生产环境** 迈进。

---

## 2. 版本发布
> **（本日无新 Release）**  
> - 仍在使用上一版（截至 2026‑11‑xx）的代码基线。后续合并的 PR 将在下一次 Tag 中统一发布，建议关注 `vX.Y.Z` 的预览分支。

---

## 3. 项目进展（今日合并/关闭的关键 PR）

| PR # | 类型 | 关键改动 | 影响范围 | 链接 |
|------|------|----------|----------|------|
| **#6989** | 性能提升 | 前端渲染、流式传输、冷启动及网关 API 加速；整体页面响应提升 30‑45%（基准工作负载） | Web UI 与后端网关 | https://github.com/HKUDS/nanobot/pull/6989 |
| **#6988** | 新特性 (WebUI) | 在桌面通知中加入 **“回复预览”** 开关，用户可直接在通知气泡中查看答案开头，降低切回聊天窗口的频率 | 用户交互体验 | https://github.com/HKUDS/nanobot/pull/6988 |
| **#6985** | Bug 修复 (CLI) | `Ctrl+C` 现在只中断当前 classic 会话而不会退出进程，提升远程 SSH 使用的安全性 | CLI 稳定性 | https://github.com/HKUDS/nanobot/pull/6985 |
| **#6984** | UI/UX 改进 | 统一 WebUI 搜索、表单与交互反馈，解决标签丢失、误删等细节问题 | Web UI 稳定性 | https://github.com/HKUDS/nanobot/pull/6984 |
| **#6983** | 功能 (MiniMax) | 将 **MiniMax‑M4**（1M token 上下文）加入内置模型目录，声明图片输入、五种推理模式 | 模型生态 | https://github.com/HKUDS/nanobot/pull/6983 |
| **#6981** | Bug 修复 (Gateway) | 前台网关停止时不再误信号整个进程组，仅针对自身 PID，防止意外中断其他任务 | 进程管理 | https://github.com/HKUDS/nanobot/pull/6981 |
| **#6980‑#6982** 等（共 20 条）| 其他 | 包括技能发现、会话压缩、搜索可访问性、MCP 代理自动切换、桌面 UI 小细节等 | 全局 | 参考 PR 列表 |

> **总体评估**：本轮合并重点在 **用户体验细节** 与 **底层性能**，并完成了对新模型 MiniMax‑M4 的正式接入，说明 NanoBot 正在向 **企业级可靠性** 与 **多模态模型支持** 方向快速推进。

---

## 4. 社区热点（讨论最活跃的 Issues / PR）

| 编号 | 类型 | 关键诉求 | 评论数 | 链接 |
|------|------|----------|--------|------|
| **#6833** (OPEN) | Enhancement / Feature | 为 `providers/images.py` 增加 **图片处理开关、格式选择与缓存**，缓解 CPU 瓶颈 | 4 | https://github.com/HKUDS/nanobot/issues/6833 |
| **#6969** (CLOSED) | Bug | `exec` 工具在参数校验错误后出现 **无限重试循环**，导致资源耗尽 | 3 | https://github.com/HKUDS/nanobot/issues/6969 |
| **#6989** (CLOSED) | Performance | WebUI 渲染与网关 API 大幅加速，受到社区高度关注 | — (PR) | https://github.com/HKUDS/nanobot/pull/6989 |
| **#6992** (OPEN) | Feature / Security | **“Secret Boundary”**：让 Agent 能使用凭证但不能读取原文，涉及安全隔离模型 | 0 | https://github.com/HKUDS/nanobot/issues/6992 |
| **#6802** (OPEN) | Feature | 将 **Lexmount Web Fetch** 作为可选阅读器，拓展 Web 数据抓取能力 | 2 | https://github.com/HKUDS/nanobot/issues/6802 |

**分析**  
- **图片处理** 与 **凭证安全** 成为当前需求焦点，分别对应 **高 CPU 消耗** 与 **安全隔离** 两大痛点。  
- 已关闭的 **exec 参数循环** bug 说明模型与工具交互的鲁棒性仍在持续打磨。  
- 性能 PR（#6989）在社区内部获得广泛点赞，表明对 **响应速度** 的期待已经转化为实际贡献。

---

## 5. Bug 与稳定性

| 严重程度 | Issue # | 描述 | 当前状态 | 是否已有 Fix PR |
|----------|---------|------|----------|-----------------|
| **高** | #6969 (CLOSED) | `exec` 工具报错后模型陷入同一调用的无限循环 | 已关闭 | ✅（内部已修复） |
| **高** | #6929 (CLOSED) | `usage` 中 `cache_count > prompt_tokens` 抛 `ValueError`，导致已生成答案被丢弃 | 已关闭 | ✅（对应 PR 已合并） |
| **中** | #6833 (OPEN) | 缺少图片处理的用户可配置开关与缓存，导致本地 CPU 高占用 | 未解决 | ⏳（暂无对应 PR） |
| **中** | #6992 (OPEN) | 代理使用凭证时无法实现 “只使用不读取” 的安全模型 | 未解决 | ⏳（暂无对应 PR） |
| **低** | #6971 (CLOSED) | MiniMax‑M4 模型未在目录中注册 | 已关闭 | ✅（PR #6983 已合并） |

> **结论**：本日已关闭的两大高危缺陷表明维护者对 **回归错误** 有快速响应机制。仍然悬而未决的两项中等严重度需求（图片缓存、凭证隔离）正逐步进入讨论阶段，建议在下个迭代周期内制定实现计划。

---

## 6. 功能请求与路线图信号

| 请求 | 关联 PR / 进展 | 潜在纳入版本 | 备注 |
|------|----------------|--------------|------|
| **图片处理开关、格式选择 & 缓存**（#6833） | 暂无对应 PR，已在社区讨论中得到 4 条评论 | **下一次 Minor 迭代**（预计 Q1 2027） | 影响 `providers/images.py`，需要新增配置层与本地磁盘缓存。 |
| **Secret Boundary**（#6992） | 暂无实现 PR | **后期（Beta）** | 与安全模型、凭证管理子系统耦合，需要审计与权限模型改动。 |
| **Lexmount Web Fetch 读取器**（#6802） | 暂无实现 PR | **可选** | 可能在 “Web Fetch 多阅读器” 主题下合并，优先级 P2。 |
| **MiniMax‑M4 支持**（已完成） | PR #6983 已合并 | 已在当前代码基线 | 为模型生态扩容提供示例，后续可继续引入其他大模型。 |
| **WebUI 回复预览**（#6988） | PR 已合并 | 已在本轮代码中 | 增强用户通知体验，已进入正式发布候选。 |

> **路线图建议**：将 **图片缓存** 与 **凭证隔离** 列为 Q1 2027 的关键功能点；同时保持 **WebUI 可访问性** 与 **性能** 的持续迭代，以巩固用户体验。

---

## 7. 用户反馈摘要

- **CPU 负载**：多位用户在使用多图对话时报告本地 CPU 飙升，直接指向 Issue #6833。需求集中在 **可关闭的图片处理** 与 **持久化缓存**。  
- **安全顾虑**：在企业环境下，凭证泄露风险被多次提及（Issue #6992），用户希望 Agent 能“使用”而不“读取”。这体现了对 **最小权限原则** 的强烈需求。  
- **交互细节**：WebUI 的搜索框、会话切换以及通知栏的可读性被反复改进（PR #6984、#6982、#6988），说明 UI 小细节对用户满意度有显著影响。  
- **模型支持**：对 **MiniMax‑M4** 的加入获得正面反馈，尤其是需要大上下文的长文档分析场景，表明模型生态扩展是社区关注的重点。

---

## 8. 待处理积压（长期未响应）

| 编号 | 类型 | 最后更新 | 说明 |
|------|------|----------|------|
| **#6821** (CLOSED) | Enhancement | 2026‑12‑04 | 已关闭但涉及的 **skill 发现** 仍在新 PR 中进一步细化，可关注后续合并情况。 |
| **#6975** (CLOSED) | Bug | 2026‑12‑04 | 处理了桌面窗口的 “Sign out” 隐藏，属于 UI 清理，已解决。 |
| **#6952** (CLOSED) | Bug | 2026‑12‑04 | 会话标题重复显示已修复。 |
| **#6993** (OPEN) | Documentation | 2026‑12‑04 | README 重构请求，虽非代码功能，但对新手上手至关重要，建议在下次 Release 前完成。 |
| **#6983** (CLOSED) | Feature | 2026‑12‑05 | MiniMax‑M4 已合并，后续可关注 **MiniMax‑M5** 或其他大模型的接入。 |

> **行动建议**：  
1. 为 **#6833** 与 **#6992** 指派专人（或邀请社区贡献者）进行需求拆分，形成可交付的 Sprint 任务。  
2. 将 **#6993** 的文档改进列入 Release Checklist，提升项目的 **入门友好度**。  
3. 继续跟进 PR 评审，确保剩余待合并的 4 条 PR 在本周内完成审查或明确拒绝。

---

### 项目健康度结论
- **活跃度**：高（37 条 PR 动作），说明核心团队与外部贡献者保持紧密协作。  
- **质量**：近期大量 **Bug 修复** 与 **性能优化**，回归风险低，整体稳定性在提升。  
- **社区需求**：围绕 **图片处理、凭证安全、WebUI 可用性** 等方向集中，具备明确的产品化路径。  

> **总体建议**：保持当前的高频合并节奏，重点在下一轮迭代中解决图片缓存与凭证隔离两大功能需求，同时继续强化文档与 UI 细节，以提升新用户留存率。  

---  

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw 项目每日动态 – 2026‑12‑05**  

> **数据来源**：GitHub 仓库 `sipeed/picoclaw`（截至 2026‑12‑05 00:00 UTC）  
> **统计范围**：过去 24 小时（2026‑12‑04 00:00 ~ 2026‑12‑05 00:00）

---

## 1. 今日速览
- 项目保持 **中等活跃度**：2 条新 Issue、7 条 PR（其中 3 条仍待合并）。  
- 近期 **合并工作继续进行**，主要集中在清理历史 PR、修复细节以及为新模型提供支持。  
- 社区关注点聚焦在 **Web 端交互卡顿** 与 **多模型接入** 两大方向，显示出对性能和可扩展性的双重需求。  
- 没有新版本发布，整体代码基线保持稳定，CI 工作流未出现异常。

---

## 2. 版本发布
> **（本日无新 Release，故省略）**

---

## 3. 项目进展  

| PR 编号 | 状态 | 关键贡献 | 影响范围 |
|--------|------|----------|----------|
| **#1559** (closed) | 合并 | 将 #1327、#1319、#1318、#1313 中的 bug 修复一次性合并 | 代码库整洁度提升，避免未来重复合并冲突 |
| **#1560** (closed) | 合并 | 同上，合并 #1312、#1311、#1308 的修复 | 同上 |
| **#2516** (closed) | 合并 | 移除 CI 中每日自动 `sync‑rebase` 触发，改为手动触发 | 降低 CI 资源占用，提升可控性 |
| **#1551** (closed) | 合并 | 合并 #1428、#1422、#1417 的修复 | 继续清理历史技术债务 |
| **#3476** (open) | 待审 | **Web**：将聊天草稿状态抽离到 `ChatComposer`，防止每次输入触发整页重新渲染 | 直接针对 **#3475** 报告的卡顿问题，若合并将显著提升交互流畅度 |
| **#3483** (open) | 待审 | 保持 DuckDuckGo 搜索结果的 snippet 与对应结果一一对应，防止错位显示 | 改善搜索结果呈现的可读性 |
| **#3485** (open) | 待审 | 为 **MiniMax‑M4** 添加直接提供者支持，包括 `thinking_level` 传递与返回结果处理 | 扩展模型生态，满足用户对新模型的需求 |

> **总体评估**：本轮合并主要是 **技术债务清理**（批量合并历史 PR）和 **CI 调整**，为后续功能迭代提供更干净的代码基线。三条打开的功能/修复 PR 已与用户痛点高度对齐，预计在下周内进入合并评审阶段。

---

## 4. 社区热点  

| 标题 | 链接 | 类型 | 互动度（评论 / 👍） | 关键诉求 |
|------|------|------|-------------------|----------|
| **Significant lag/stuttering when typing in web‑based chat interfaces** | <https://github.com/sipeed/picoclaw/issues/3475> | Bug | 2 / 0 | 交互卡顿导致用户体验下降，尤其在长对话或高并发推理时 |
| **Add AI/ML API as a named OpenAI‑compatible provider** | <https://github.com/sipeed/picoclaw/issues/3484> | Feature | 1 / 0 | 希望直接使用第三方 AI 聚合平台的密钥，统一配置模型入口 |
| **fix(web): isolate chat draft updates from message rendering** | <https://github.com/sipeed/picoclaw/pull/3476> | PR (fix) | 0 / 0 | 针对 #3475 的技术方案，尝试在前端层面拆分渲染路径 |
| **feat: support MiniMax‑M4 in the direct provider** | <https://github.com/sipeed/picoclaw/pull/3485> | PR (feat) | 0 / 0 | 为新兴 MiniMax‑M4 模型提供原生支持，满足用户对更高算力模型的需求 |

> **分析**：  
- **性能问题**（#3475）是本日最高关注点，已催生对应的修复 PR（#3476），表明社区对 Web UI 流畅度的期待非常明确。  
- **模型生态**（#3484、#3485）同样活跃，用户希望 PicoClaw 能够“一站式”接入更多商用模型和聚合 API。  

---

## 5. Bug 与稳定性  

| 严重程度 | Issue 编号 | 标题 | 当前状态 | 是否已有对应 Fix PR |
|----------|------------|------|----------|----------------------|
| **高** | #3475 | Significant lag/stuttering when typing in web‑based chat interfaces | **Open**（标记 *stale*） | 正在审查的 Fix PR #3476（已提交） |
| **中** | — | — | — | — |
| **低** | — | — | — | — |

> **结论**：唯一高危 Bug 已在社区内部得到快速响应，相关修复已提交但尚未合并，建议维护者优先评审 #3476，以免影响更多用户。

---

## 6. 功能请求与路线图信号  

| Feature 请求 | Issue/PR | 关联实现 | 预计纳入时间 |
|--------------|----------|----------|--------------|
| **AI/ML API 兼容 OpenAI 接口** | #3484 (Feature) | 暂无对应 PR，需新增 Provider 实现 | 若在下一个 minor 版本（预计 2026‑12‑中旬）加入，需先完成接口抽象层设计 |
| **MiniMax‑M4 支持** | PR #3485 (feat) | 已有实现代码，等待审查合并 | 预计在 **2026‑12‑下旬**的下一个 minor 发行版中发布 |
| **DuckDuckGo snippet 对齐** | PR #3483 (fix) | 已提交，等待审查 | 同上，属于小幅 UI 改进，可随即合并 |

> **路线图信号**：当前 PR 进度显示项目正向 **模型兼容性**（MiniMax‑M4）和 **搜索结果呈现** 两条细分路线前进，且已有用户需求（AI/ML API）在 issue 阶段等待实现，建议在下一次发布计划中预留对应的 Provider 接口扩展时间。

---

## 7. 用户反馈摘要  

- **卡顿体验**（#3475）  
  - 用户在 Chrome（Web）环境下进行长对话时，输入草稿每次更新都会导致历史消息重新渲染，出现明显卡顿。  
  - 期待前端只在必要时重新绘制，保持输入流畅。  

- **模型接入便利性**（#3484）  
  - 来自 **aimlapi.com** 团队的反馈，指出当前只能通过手动配置 OpenAI‑compatible provider，缺少统一的 “AI/ML API” 名称入口。  
  - 需要在 UI 中直接选择该 provider 并填入 API Key，降低门槛。  

- **搜索结果可读性**（#3483）  
  - 使用 DuckDuckGo 时，若首条结果缺少 snippet，后续结果的 snippet 会错位显示在前一条 URL 下，导致信息混淆。  
  - 希望保持每条结果的标题、URL、snippet 一一对应。  

> **总体感受**：用户对 **交互流畅度** 与 **多模型接入** 的需求最为迫切，且对细节 UI（搜索 snippet）也有较高期待。项目在及时响应（提交对应 PR）方面表现积极。

---

## 8. 待处理积压  

| 编号 | 类型 | 标题 | 创建时间 | 最近活动 | 备注 |
|------|------|------|----------|----------|------|
| #3475 | Issue (Bug) | Significant lag/stuttering when typing in web‑based chat interfaces | 2026‑11‑27 | 2026‑12‑04 (评论) | 已有对应修复 PR #3476，仍未合并，需尽快评审 |
| #3476 | PR (Fix) | fix(web): isolate chat draft updates from message rendering | 2026‑11‑27 | 2026‑12‑04 | 与 #3475 紧密关联，优先级高 |
| #3484 | Issue (Feature) | Add AI/ML API as a named OpenAI‑compatible provider | 2026‑12‑02 | 2026‑12‑04 (评论) | 尚无实现 PR，建议在下个里程碑前立项 |
| #3483 | PR (Fix) | fix(web): keep DuckDuckGo snippets with their results | 2026‑12‑02 | 2026‑12‑04 | UI 小幅改进，等待审查 |
| #3485 | PR (Feat) | feat: support MiniMax‑M4 in the direct provider | 2026‑12‑04 | 2026‑12‑04 | 已完成实现，建议本周内完成审查合并 |

> **建议**：维护者可在本周的例会中重点讨论 #3475/#3476 的合并进度，以及 #3484 的实现方案，以确保关键用户痛点得到快速迭代。

---

**结论**：PicoClaw 近期保持稳健的开发节奏，社区活跃度适中，核心功能（模型调用、Web UI）正受到细致的优化。唯一的高危性能 Bug 已有对应修复代码，只待合并；同时，多模型接入的需求正在酝酿中，预计将在下一次 minor 版本中逐步落地。整体项目健康度为 **良好**，建议继续关注性能 Bug 的合并进度以及新 Provider 的实现计划。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw 项目每日动态报（2026‑12‑05）**

---

### 1. 今日速览  
- 在过去 24 h 内，项目活跃度保持中等：4 条 Issue 更新（3 新增、1 关闭），3 条 PR 处于待评审状态，尚无合并。  
- 主要讨论聚焦于 Telegram UI 与内存管理两大方向，维护者未有明确答复。  
- 由于缺乏版本发布，项目整体保持现状，暂无重大功能或安全更新。  
- 维护工作主要集中在容器镜像更新与功能扩展上，且无关闭新 PR，说明代码库相对稳定。

---

### 2. 版本发布  
- **无** 新版本发布；当前仓库最新 tag 与 release 均未变动。

---

### 3. 项目进展  
- 过去 24 h 内尚未出现 PR 合并或关闭；3 条 PR（#4442、#4634、#4631）仍处于“OPEN”状态。  
- 这些 PR 主要为：  
  - **#4442**（feat(skills)：add /add‑antigravity）：新增 Antigravity CLI 与 Gemini 集成，提供跨‑平台运行能力。  
  - **#4634** 与 **#4631**（agent‑images）：更新 hardened 镜像，提升容器安全性。  
- 由于没有新的 PR 合并，项目功能与性能改进的推进速度保持在“计划级别”，无可观测的里程碑突破。

---

### 4. 社区热点  
| 议题 | 状态 | 链接 | 关键诉求 |
|------|------|------|-----------|
| **Telegram menus** (#4635) | OPEN | [#4635](https://github.com/nanocoai/nanoclaw/issues/4635) | 需求在 Telegram 上实现多页、切换、按钮交互，以提升用户与 Agent 的交互体验。 |
| **内存泄漏 / 大容器** (#4633) | OPEN | [#4633](https://github.com/nanocoai/nanoclaw/issues/4633) | 生产环境中 OpenCode 容器无限制增长导致主机卡死，需要实现内存上限与自动复位。 |
| **QwenCloud 选配** (#4632) | OPEN | [#4632](https://github.com/nanocoai/nanoclaw/issues/4632) | 请求将 QwenCloud 集成为可选 provider，以支持更多模型。 |

- #4635 与 #4633 讨论热度最高，均涉及核心交互与稳定性改进。

---

### 5. Bug 与稳定性  
| 级别 | 议题 | 说明 | Fix PR |
|------|------|------|--------|
| **高** | **OpenCode 容器内存泄漏** (#4633) | 在 v2.4.0（58f9b5c8）中 `CONTAINER_MEMORY_LIMIT` 未设置默认值，导致容器可达 7 GB 并冻结主机。 | ❌ 仍待修复 |
| **中** | **Telegram 菜单功能缺失** (#4635) | 当前缺乏多页、切换与按钮交互的实现，限制了 Agent 在 Telegram 上的交互。 | ❌ 仍待实现 |

> 目前唯一已确认的 Bug 是 #4633，尚无合并的修复 PR；#4635 主要是功能缺口，后续需结合 PR #4442 或新 PR 进行实现。

---

### 6. 功能请求与路线图信号  
| 需求 | 现有 PR | 评估 | 预计纳入 |
|------|--------|------|----------|
| **Telegram 菜单** (#4635) | 无 | 需要 UI 层改造，预计在 v2.5 之前完成。 | 中 |
| **QwenCloud Provider** (#4632) | 无 | 需要对接 Qwen API 与 credential 机制，预计在 v2.5 后加入。 | 低 |
| **/add‑antigravity Skill** (#4442) | ✅ PR 4442 | 已实现新 skill，已在 PR 处于待评审阶段，预计在 v2.5 之前 merge。 | 高 |

- **优先级**：#4442 最高，因为已完成实现；#4635 与 #4632 需要进一步讨论与技术评估。

---

### 7. 用户反馈摘要  
- 由于 Issue 目前无评论，用户反馈仅来自 Issue 摘要。  
  - **#4635**：用户关注 Telegram 交互体验。  
  - **#4633**：用户担心容器崩溃导致服务中断。  
  - **#4632**：用户期望通过 QwenCloud 获得更高性能或更低成本的模型。  
- 综上，用户最关注的是 **交互体验** 与 **稳定性**，对 **性能与成本** 也有一定需求。

---

### 8. 待处理积压  
| 议题 | 说明 | 建议行动 |
|------|------|----------|
| **#4632 QwenCloud 集成** | 自 2026‑08‑12 起未获维护者响应。 | 维护者可在 issue 中标注“需要评估”或“已准备好 PR”，鼓励贡献者提交实现方案。 |
| **#4635 Telegram 菜单** | 仍待实现，缺少具体技术方案。 | 建议制定技术实现规范或提交草案 PR，以便快速推进。 |
| **#4633 内存泄漏** | 关键稳定性问题，未有修复 PR。 | 推荐优先解决，或在 PR 里提供临时解决方案（如手动设置内存上限）。 |

> 以上议题均为长期未响应的关键需求，建议项目维护者将其纳入本周或下周的工作计划。

---

> **整体健康度**：项目活跃度适中，核心功能更新与 bug 修复并行。缺乏版本发布与 PR 合并使得进度缓慢，但社区讨论仍在持续，且已出现新功能实现（/add‑antigravity）与镜像安全更新（#4634、#4631）。建议优先处理高严重度 Bug (#4633) 并加速功能实现 (#4442、#4635) 以提升用户体验。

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

**LobsterAI 项目日报 – 2026‑12‑05**

| 区域 | 主要信息 |
|------|----------|
| 主要仓库 | https://github.com/netease-youdao/LobsterAI |
| 统计窗口 | 过去 24 h |

---

## 1. 今日速览  
- **活跃度**：Issues 仅新增 1 条且未关闭，PR 产生 12 条并全部合并/关闭，说明开发周期稳定。  
- **功能推进**：完成了手机远程控制、云同步以及连接器市场的核心功能，为跨平台体验奠定基础。  
- **社区互动**：唯一开放 Issue（账号禁用申诉）已被快速关注，但暂无进一步进展。  
- **整体评估**：项目保持高效交付节奏，且近期发布的版本在功能层面做了显著提升，健康度良好。

---

## 2. 版本发布  
### 2026.12.3 – “LobsterAI 2026.12.3”
- **新功能**  
  - **Mobile Remote Control**：在 DSH 运行时实现手机端与桌面端一致的远程控制体验。  
  - **Connector Marketplace**：首次正式发布市场模块，可通过插件扩展功能。  
  - **Cloud Sync**：重构同步流程，取消了原本的账户拖拽式交互。  
- **破坏性变更**  
  - `ENABLE_MOBILE_REMOTE_AND_CLOUD_SYNC` 旗标已开启，默认启用手机同步。老项目若未开启需手动切换。  
  - 移除旧 `RemoteControlPopover` 组件，改为统一的 `RemoteDeviceSettings`。  
- **迁移注意**  
  - 对于已有 `RemoteControlPopover` 依赖的自定义插件，需更新为新 API。  
  - `RemoteCloudSyncConfirmCard` 现在需要 `RemoteCloudSyncFlow` 入口，旧入口将失效。  
- **链接**：<https://github.com/netease-youdao/LobsterAI/releases/tag/2026.12.3>

---

## 3. 项目进展  
| PR | 说明 | 影响 |
|----|------|------|
| #3302 | 修复远程传输失败报告，统一错误消息 | 提升错误可读性，降低开发者排查成本 |
| #3301 | 日志化安全检查失败 | 更好追踪安全事件，便于运维 |
| #3300 | 恢复 DSH IM 与工具遥测 | 修复数据统计中断，保证运营指标完整 |
| #3299 | 恢复文件工人并收集已生成图像 | 防止图像遗失，提升稳定性 |
| #3298 | 修复云同步冲突导致的历史丢失 | 解决多设备冲突场景 |
| #3297 | 运行证据前强制检查 | 提升远程会话安全性 |
| #3296 | 自然完成后发送排队追问 | 消除“REMOTE_SESSION_BUSY”误报 |
| #3295 | 新增手机远程功能（Feature） | 关键功能实现 |
| #3293 | 保留迁移后压缩上下文 | 减少不必要的多部总结 |
| #3294 | 在飞书回复中显示自定义耗时 | 提升用户体验 |
| #3292 | 启用手机云同步并优化 Markdown 渲染 | 兼顾移动端同步与渲染优化 |
| #3291 | 修复在桌面停止后排队输入 | 解决停机后输入卡住问题 |

> **总计**：12 条 PR 全部合并，涵盖安全、遥测、同步、UI 等多维度改进，项目功能与稳定性双向提升。

---

## 4. 社区热点  
| 议题 | 链接 | 关注点 | 分析 |
|------|------|--------|------|
| **#3290 账号被禁用申诉** | <https://github.com/netease-youdao/LobsterAI/issues/3290> | 用户投诉账号被误禁 | 这是单一且新开的 Issue，尚未进入讨论。鉴于涉及账号安全，建议尽快开启讨论或创建专门的安全议题。 |
| **PR #3302**（错误报告统一） | <https://github.com/netease-youdao/LobsterAI/pull/3302> | 反馈错误信息不友好 | 该 PR 讨论较多，说明社区对错误可读性的需求强烈。 |
| **PR #3292**（手机云同步） | <https://github.com/netease-youdao/LobsterAI/pull/3292> | 移动端同步体验 | 通过评论可以看到开发者在细化 UI 细节，显示社区对移动体验的关注。 |

> **结论**：功能实现类 PR 受关注度高，账号安全问题则在早期阶段，需关注。

---

## 5. Bug 与稳定性  
| Bug / Issue | 级别 | Fix PR | 状态 |
|-------------|------|--------|------|
| 账号禁用申诉（#3290） | 中 | 未修复 | 仍待讨论 |
| `REMOTE_SESSION_BUSY` 误报（#3296） | 高 | PR #3296 已合并 | 已解决 |
| 云同步冲突导致历史丢失（#3298） | 高 | PR #3298 已合并 | 已解决 |
| 运行证据缺失导致控制检查失败（#3297） | 中 | PR #3297 已合并 | 已解决 |
| 迁移后上下文被错误压缩（#3293） | 低 | PR #3293 已合并 | 已解决 |

> **优先级**：已修复的高危 Bug 已经在本日合并；账号禁用问题仍需进一步调查。

---

## 6. 功能请求与路线图信号  
- **手机远程控制**（#3295, #3292）已完成并推向主干，显著提升移动端可用性，预计会在下一版本（2026.12.5）继续优化连接体验。  
- **Connector Marketplace** 的实现为插件化生态铺路，后续可接入多种工具，社区已表达对插件兼容性的需求。  
- **云同步优化**（#3292）为多设备同步提供更可靠的基础，未来计划支持冲突合并与历史恢复。  

> **建议**：在路线图中优先列出“插件化支持”和“冲突合并算法”，以满足社区对多设备协同的期待。

---

## 7. 用户反馈摘要  
- **痛点**：账号被误禁导致使用中断（#3290）。  
- **场景**：移动端用户希望与桌面同步，减少设备切换成本。  
- **满意度**：对新发布的移动远程控制与云同步功能表达积极，但对错误信息缺乏友好性抱怨。  
- **建议**：改进错误提示、提供更直观的账号状态查询。

> 这些反馈凸显用户对跨设备协同与透明错误处理的高度关注。

---

## 8. 待处理积压  
| Issue / PR | 说明 | 建议 |
|------------|------|------|
| **#3290** | 账号禁用申诉 | 开启讨论或创建安全议题，快速回应用户 |
| **PR #3295**（手机远程） | 虽已合并，但插件化接口尚未完善 | 进一步细化插件文档，邀请第三方开发者测试 |
| **PR #3291** | 任务停止后排队输入修复已通过测试 | 需要在多平台（Linux、macOS）上再验证一次，确保跨平台兼容 |

> **提醒**：这些项目若长期未回应，可能导致用户流失或社区热度下降。建议在下周一的团队会议中列为重点议题。

---

### 结语  
本日 LobsterAI 展现了 **高效的开发节奏** 与 **功能层面的实质性进步**。通过多项关键 PR 的合并，项目已实现跨设备远程控制、插件市场以及更稳定的云同步。社区关注点主要集中在功能体验与账号安全，未来维护者需在安全审计与插件生态两方面加大投入，保持项目的健康发展。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报 (2026-12-05)

## 1. 今日速览
过去24小时，Moltis 项目整体处于**低活跃**状态。项目无新版本发布，无 Pull Request 合并或关闭，仅在 Issue 侧有轻微互动。主要动态集中在一个关于 OpenAI Codex Provider 性能优化（Prompt Cache）的 Open Issue 上，该问题虽创建于几天前，但在今日更新了评论，表明维护者或社区正在关注这一潜在的性能瓶颈。总体而言，项目当前缺乏显著的功能迭代或代码变更，处于平稳维护期。

## 2. 版本发布
*今日无新版本发布。*

## 3. 项目进展
*今日无 Pull Request 合并或关闭记录，项目代码库在24小时内无实质变更。*

## 4. 社区热点
今日讨论的唯一热点集中在一个技术向的 Bug 报告上，反映了用户对**成本优化**和**响应延迟**的关注。

*   **#1332 [Bug]: openai-codex provider sends no prompt_cache_key, prompt cache almost never hits on gpt-6.2 models**
    *   **链接**: [moltis-org/moltis Issue #1332](https://github.com/moltis-org/moltis/issues/1332)
    *   **状态**: Open
    *   **作者**: leitxio
    *   **分析**: 该 Issue 指出在使用 `openai-codex` provider 时，即使是在同一 Agent 轮次中、前缀完全相同（指令、工具列表排序一致、历史仅追加）的连续调用，Prompt Cache 也几乎从未命中。这直接导致 API 调用成本增加和潜在的首字延迟（TTFT）升高。虽然评论数仅为 1，但涉及核心 Provider 的性能机制，属于高价值技术讨论。

## 5. Bug 与稳定性
今日报告了 1 个 Open Bug，主要影响特定 Provider 下的性能表现，而非功能性崩溃。

*   **[中等严重度] OpenAI Codex Provider Prompt Cache 失效**
    *   **链接**: [Issue #1332](https://github.com/moltis-org/moltis/issues/1332)
    *   **描述**: 在 `gpt-6.2` 模型下，`openai-codex` provider 未发送 `prompt_cache_key`，导致缓存命中率极低。
    *   **影响**: 增加用户 Token 消耗成本，可能引起多轮对话中推理速度变慢。
    *   **Fix 状态**: **尚无关联的 Fix PR**。目前仅处于问题确认与讨论阶段。

## 6. 功能请求与路线图信号
*今日无新的功能请求（Feature Request）提交。*
*   **潜在路线图信号**: 鉴于 Issue #1332 明确指出了 `prompt_cache_key` 的缺失，这暗示后续版本可能会包含对 OpenAI Codex Provider 底层 API 参数处理的优化，以支持更高效的上下文缓存机制。

## 7. 用户反馈摘要
基于 Issue #1332 的描述与初步评论，提炼出以下用户痛点：
*   **痛点**: 用户发现尽管遵循了最佳实践（保持前缀一致、工具列表排序稳定），但在多轮 Agent 交互中，API 费用并未因 Prompt Caching 而显著降低。
*   **使用场景**: 高频次的 Agent 内部迭代调用（例如：思考 -> 调用工具 -> 接收结果 -> 再次思考），其中前缀部分长达数千 Token。
*   **不满**: 对比其他 Provider 或预期行为，`openai-codex` 的缓存机制似乎未正确传递关键元数据，导致优化失效。

## 8. 待处理积压
*   **Issue #1332** 创建于 2026-12-02，截至当前（2026-12-05）已 **3 天** 处于 Open 状态且无代码修复。虽然今日有更新，但鉴于其影响的是成本核心指标，建议维护者优先评估并分配资源进行修复，或提供临时 Workaround。
*   其余积压项在本24小时窗口内无新动态，建议查看长期未响应的低优先级 Issue 清单以进行定期清理。

---
**分析师注**：当前 Moltis 社区焦点已从广度（新功能）转向深度（性能与成本优化）。维护团队应关注 Provider 层面的底层 API 兼容性，特别是针对带缓存机制的模型。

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

# ZeroClaw 开源项目动态日报 (2026-12-05)

## 1. 今日速览
今日 ZeroClaw 社区开发极其活跃，重点集中在 **核心架构重构（Session Hub 与 Runtime 拆分）**、**安全机制升级（紧急停止 Estop 与凭据隔离 RFC）** 以及 **依赖项漏洞紧急修复**。
- **数据总览**：过去 24 小时更新 Issue **20** 条（闭合 1 条），更新 PR **50** 条（合并/关闭 3 条）。本日无新版本发布。
- **活跃度评估**：**极高**。核心贡献者向主干提交了一系列大型重构 PR（如系统级 Session 执行流传递与模块拆分），并快速回应了针对 `wasmtime` 依赖项的 17 个新安全漏洞（RUSTSEC）。

---

## 2. 版本发布
> 本日无新 Release 发布。

---

## 3. 项目进展
本日共有 3 个 PR/Issue 完成闭合与合并，主要涉及配置展示修复与 CI 流程标准化：

- **记忆后端状态显示修复**：闭合了 [#12802](https://github.com/zeroclaw-labs/zeroclaw/issues/12802)，修复了当全局配置使用 PostgreSQL 后端时，`GET /api/status` 与 Dashboard 仍错误汇报 `sqlite` 的指示偏差问题。
- **CI 测试标准化合并**：已合并 [#12688](https://github.com/zeroclaw-labs/zeroclaw/pull/12688)，统一了跨全平台（Linux/macOS/Windows）CI 构建流水线中 `nextest` 测试工具的版本安装规范。

---

## 4. 社区热点
以下是过去 24 小时内讨论最为热烈的议题与 RFC 规划：

1. **凭据安全隔离 RFC** —— [#12422 RFC: Scoped use of operator-managed service credentials](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) (17 条评论)
   - **诉求分析**：运维/开发者希望授权 Agent 调用外部 API/服务，但**绝不允许底层 Key/Token 泄露给模型上下文、Chat 历史或通用工具**。社区正在针对基于策略的“只写式”凭据引用与作用域映射展开深度安全模型讨论。
2. **多 Channel 模式下 Skill 学习循环失效** —— [#11332 [Bug]: Skill review and skill creation never run for channel...](https://github.com/zeroclaw-labs/zeroclaw/issues/11332) (8 条评论)
   - **诉求分析**：用户发现在 Web UI、Matrix 或 Webhook 等非 CLI 环境下，已开启的 `skill_improvement` 和 `skill_creation` 自动学习回路完全被跳过，严重阻碍了 Agent 的自主进化能力。
3. **zeroclaw-runtime 模块化拆分 Tracker** —— [#12697 [Tracker]: Split zeroclaw-runtime into smaller crates](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) (4 条评论)
   - **诉求分析**：为了降低系统耦合度，社区正推动将庞大的 `zeroclaw-runtime` 拆分为更小的 Rust crate，PR [#13031](https://github.com/zeroclaw-labs/zeroclaw/pull/13031) 已率先完成解耦 `external_content` 与 `sop` 类型的改动。

---

## 5. Bug 与稳定性
今日报告及跟进的 Bug 梳理如下（按严重程度排列）：

| 严重等级 | Issue/PR 编号 | 问题描述 | 状态 / 修复 PR |
| :--- | :--- | :--- | :--- |
| **P1 - 极高** | [#9421](https://github.com/zeroclaw-labs/zeroclaw/issues/9421) | 模型未返回有效最终答案时，Runtime/Delegation 错误将其汇报为成功（Success） | Open / 解决中 |
| **P2 - 中高** | [#11332](https://github.com/zeroclaw-labs/zeroclaw/issues/11332) | Web UI/Gateway/Channel 触发的对话无法激活 Skill review 和 Skill creation | Open |
| **P2 - 中高** | [#12619](https://github.com/zeroclaw-labs/zeroclaw/issues/12619) | Gateway 写入 session 状态失败后，状态死锁在 `running`，通过 Stop 命令无法清除 | Open |
| **P2 - 中高** | [#12944](https://github.com/zeroclaw-labs/zeroclaw/issues/12944) | 配置从 V3 迁移到 V4 时同时保留 `channels` 与 `channels_config`，导致配置无法加载 | Open |
| **P3 - 轻微** | [#12956](https://github.com/zeroclaw-labs/zeroclaw/issues/12956) | Skill 创建中途中断留下的空目录，会导致该 Skill 名称永久无法再次创建 | Open |
| **P3 - 轻微** | [#12958](https://github.com/zeroclaw-labs/zeroclaw/issues/12958) | Dashboard Live Logs 首次加载失败后页面停滞，必须手动刷新 | Open |
| **P3 - 轻微** | [#12746](https://github.com/zeroclaw-labs/zeroclaw/issues/12746) | WebUI 重新连接后，当前回合结束时聊天框丢失焦点 | Open |
| **已解决** | [#12802](https://github.com/zeroclaw-labs/zeroclaw/issues/12802) | Memory 存储后端状态显示失真（PostgreSQL 误报为 SQLite） | **CLOSED** |

---

## 6. 功能请求与路线图信号

### 关键 PR 与新特性前瞻：
1. **紧急停止 (Emergency Stop) 机制落地 (打破性变更预告)**：
   - PR [#12797](https://github.com/zeroclaw-labs/zeroclaw/pull/12797) & [#12977](https://github.com/zeroclaw-labs/zeroclaw/pull/12977)：落地了针对 Daemon 进程的硬核 Estop 强制接管机制，支持单次 OTP 恢复，并在 Cron、SOP 及 Tool 调度中加入逻辑闸门。
2. **依赖项紧急安全补丁**：
   - PR [#13066](https://github.com/zeroclaw-labs/zeroclaw/pull/13066)：由于 2026-12-04 暴露了 17 个针对 `wasmtime` 的 RUSTSEC 安全漏洞（包含 CVE 评分 9.8 的高危漏洞），团队紧急提交 PR 将 `wasmtime` 升级至 `48.0.11`。
3. **生态与工具扩展**：
   - **Perplexity 搜索扩展**：PR [#13061](https://github.com/zeroclaw-labs/zeroclaw/pull/13061) 提交了对 Perplexity 原生 API 作为可选内置 Web 搜索 Provider 的支持。
   - **Desktop Computer Use 工具链**：PR [#12776](https://github.com/zeroclaw-labs/zeroclaw/pull/12776) 与 [#13010](https://github.com/zeroclaw-labs/zeroclaw/pull/13010) 正在构建基于安全确认原语的 macOS 桌面自动化工具 (`computer_use`)。
   - **Wazuh SIEM 调查工具**：Issue [#12447](https://github.com/zeroclaw-labs/zeroclaw/issues/12447) 规划引入与 Wazuh 安全平台集成的只读安全调查工具。

---

## 7. 用户反馈摘要
通过对最新 Issues 及讨论区的梳理，当前开发者与运维者的核心痛点如下：
- **SOP 恢复后的权限丢失问题** ([#11677](https://github.com/zeroclaw-labs/zeroclaw/issues/11677))：当一个包含严格 Tool 限制的 SOP 流程因等待外部人工审批而挂起并随后恢复时，系统缺乏明确的规则来继承或记录原始 Turn 的 Tool 权限。
- **MCP (Model Context Protocol) 的上下文安全隐患** ([PR #12950](https://github.com/zeroclaw-labs/zeroclaw/pull/12950))：用户表达了对不可信第三方 MCP 服务器描述注入攻击的担忧，官方目前正在 PR 中增加敏感词清洗与控制字符过滤机制。
- **Session 管理与 TUI/UI 可见性** ([#10285](https://github.com/zeroclaw-labs/zeroclaw/issues/10285), [#12968](https://github.com/zeroclaw-labs/zeroclaw/issues/12968))：用户在处理多 Session 时难以辨别会话内容，强烈建议在 Session Picker 中支持重命名及显示 AI 自动生成的短 Topic 摘要。

---

## 8. 待处理积压 (Backlog Focus)

- **XMPP 原生依赖冲突阻塞** —— [#12319 Track bounded duplicate-crate allowances introduced by native XMPP](https://github.com/zeroclaw-labs/zeroclaw/issues/12319)
  - **风险说明**：PR [#11847](https://github.com/zeroclaw-labs/zeroclaw/pull/11847) 引入

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*