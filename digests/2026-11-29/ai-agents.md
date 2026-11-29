# OpenClaw 生态日报 2026-11-29

> Issues: 323 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-11-29 00:56 UTC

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

# NanoBot 项目日报（2026‑11‑29）

> **数据来源**：GitHub 仓库 `HKUDS/nanobot`（截至 2026‑11‑29 23:59），统计范围为最近 24 h。  

---

## 1. 今日速览
- **活跃度**：过去 24 h 有 **6 条新/活跃 Issue**（全部打开）和 **2 条 PR** 已合并/关闭，说明社区讨论热度保持在中等偏上。  
- **问题聚焦**：本日主要围绕 **子代理配置、图像上传容错、OpenAI‑兼容工具调用** 三大方向展开。  
- **发布**：暂无新 Release，项目仍在迭代中。  
- **整体健康度**：核心功能（工具发现、技能 CRUD）已通过 PR 合并得到加强，Bug 报告数量上升，需尽快跟进以防止用户体验下降。

---

## 2. 版本发布
*本日无新版本发布，故此版块省略。*

---

## 3. 项目进展
| PR 编号 | 标题 / 关键点 | 类型 | 影响范围 | 关键改动 | 链接 |
|--------|----------------|------|----------|----------|------|
| **#6824** | `feat(mcp): discover tools from a connected server directory` | **功能 / 性能**（P2） | 服务器‑侧工具库 | - 在 `mcp`（Multi‑Channel Provider）启动时自动读取远程目录并生成工具索引<br>- 按需按需请求单个工具定义，显著降低每轮请求的网络/序列化开销<br>- 新增 `discover_tools` RPC 接口 | [PR #6824](https://github.com/HKUDS/nanobot/pull/6824) |
| **#3137** | `feat(skills): Add unified manage_skill tool for skill CRUD operations` | **功能 / 重构** | 本地技能管理 | - 用单一 `manage_skill` 工具取代散落的文件系统操作<br>- 只读内置技能，写入受限于 `workspace/skills` 目录，提升安全性与可审计性<br>- 更新 `SkillsLoader`、文档及示例 | [PR #3137](https://github.com/HKUDS/nanobot/pull/3137) |

**项目向前迈进的意义**  
- **工具发现**：解决了“大规模工具库导致的请求膨胀”问题，为后续 **动态工具加载** 与 **插件化** 奠定基础。  
- **统一技能管理**：降低了用户自定义技能的学习成本，提升了代码可维护性，符合项目“可插拔 AI 代理”愿景。

---

## 4. 社区热点
| 热点 | 类型 | 评论数 | 关注点 | 链接 |
|------|------|-------|--------|------|
| **#1012** – “Add subagent profiles with configurable tools and skills” | Feature / Enhancement | **3** (最高) | 目前子代理全部同质化，缺少业务专属配置（如仅 Web 搜索、仅代码执行）。用户期待通过 **profile** 定义不同模型、工具集、预装技能。 | [Issue #1012](https://github.com/HKUDS/nanobot/issues/1012) |
| **#6805** – “Vision: large inbound images fail silently …” | Bug / Enhancement | 2 | 大尺寸图片上传后服务器返回 502，导致用户看不到错误提示；需求是 **自动降采样**、**配置最大尺寸**、**重试策略**。 | [Issue #6805](https://github.com/HKUDS/nanobot/issues/6805) |
| **#6825** – “Gemini OpenAI‑compat tool‑call failures” | Bug | 1 | Gemini 兼容端在并行 `tool_calls` 时索引缺失导致合并错误，返回 400。涉及 **流式** 与 **并行调用** 的兼容层实现细节。 | [Issue #6825](https://github.com/HKUDS/nanobot/issues/6825) |

**背后诉求**  
- **可定制化**（#1012）是社区对 **多模态子代理** 的核心需求，直接关联到产品化部署的灵活性。  
- **稳健的多媒体处理**（#6805）体现了用户在 **移动端/高分辨率图像** 场景的真实使用痛点。  
- **兼容层可靠性**（#6825）是跨模型（Gemini、Claude）统一 API 的关键，影响到生态系统的可移植性。

---

## 5. Bug 与稳定性
| 严重度 | Issue 编号 | 简要描述 | 当前状态 | 是否已有 Fix PR |
|--------|------------|----------|----------|-----------------|
| **高** | **#6825** – Gemini tool‑call 合并错误 | 并行 `tool_calls` 丢失 `index` → 全部合并到 slot 0，导致 400 错误 | 未关闭，待修复 | ❌（无） |
| **中** | **#6817** – History `cache_control` 丢失（Claude 兼容） | 文本为空的工具调用后，历史缓存断点被删除，导致后续对话上下文错乱 | 未关闭 | ❌ |
| **中** | **#6827** – WebUI/TUI 粘贴文件路径后顺序丢失 | 路径转换为附件后，原文中位置被去掉，导致编辑指令不明确 | 未关闭 | ❌ |
| **低** | **#6805** – 大图片上传 silently fail | 502 后没有错误信息，且图片被保存但未被模型读取 | 未关闭 | ❌ |
| **低** | **#6828** – 环境变量禁用 openclaw 功能 | 需求是通过 env 配置关闭不常用的 markdown 生成特性 | 未关闭 | ❌ |
| **低** | **#1012** – 子代理配置缺失 | 功能请求（非 bug），但对现有统一子代理模型构成限制 | 未关闭 | ❌ |

> **建议**：优先安排 **#6825** 为 **高** 优先级（涉及跨模型兼容），随后处理 **#6817** 与 **#6827**（影响 UI 与对话连贯性）。  

---

## 6. 功能请求与路线图信号
| 编号 | 功能概述 | 与现有 PR/计划的关联 | 可能纳入的里程碑 |
|------|----------|----------------------|-----------------|
| **#1012** | **子代理 profiles**：可为不同业务场景预设模型、工具、技能 | 与 **#6824**（工具发现）形成互补，后者提供工具索引，前者需在子代理层面做映射。 | **v0.7**（计划 Q1 2027） |
| **#6805** | **大图像容错 & 降采样**：配置最大图片尺寸、自动下采样、重试策略 | 与 **#6824** 的“按需加载工具”思路相似——降低网络/算力消耗。 | **v0.7**（同上） |
| **#6828** | **环境变量禁用 openclaw 特性**：关闭不需要的 markdown 生成文件 | 属于 **可配置性** 改进，后端已支持 env 读取，技术实现成本低。 | **v0.6**（预计 2026‑Q4） |
| **#6825** | **Gemini tool‑call 修复**（虽是 bug，也属于功能完整性） | 直接影响 **OpenAI‑compatible** 层的可靠性，需在下一次兼容层迭代中同步修复。 | **v0.6**（2026‑Q4） |

> **路线图提示**：当前社区最强烈的需求是 **子代理的可定制化** 与 **大图片处理**，建议在下个主要版本（预计 2027‑Q1）中将其列为核心特性。

---

## 7. 用户反馈摘要
- **子代理同质化**：用户（#1012 发起者）指出在实际业务场景下需要 **专用的“研究”或“编码”代理**，否则会产生不必要的模型调用费用与上下文噪声。  
- **大图片上传体验**：#6805 报告显示，移动端用户常常发送高分辨率照片，当前系统在 502 后不返回错误提示，导致 **“看不到错误、却没得到回答”** 的困惑。  
- **工具调用兼容性**：#6825 与 #6817 表明，跨模型（Gemini、Claude）兼容层仍有 **索引/缓存** 的细节缺陷，影响了 **多轮工具循环** 的流畅性。  
- **UI 可用性**：#6827 反映出 **粘贴文件路径** 后失去位置信息，导致编辑指令不明确，这在 **代码审阅** 与 **文档编辑** 场景中尤为突出。  
- **可选功能的轻量化**：#6828 需求显示，一部分用户希望关闭生成的 `SOUL.md`、`heartbeat.md` 等文件，以保持工作区的简洁，说明 **项目的可配置性** 仍有提升空间。

总体来看，用户对 **功能可配置性** 与 **错误可感知性** 最为敏感，满意度主要取决于 **稳定的多模态交互** 与 **清晰的错误反馈**。

---

## 8. 待处理积压
| 编号 | 类型 | 创建时间 | 当前状态 | 备注 |
|------|------|----------|----------|------|
| **#1012** | Feature | 2026‑02‑22 | **OPEN** (标记为 `stale`) | 已近 9 个月未有实质性进展，建议指派维护者或将其移入 “规划中”。 |
| **#6825** | Bug | 2026‑11‑28 | OPEN | 高优先级，暂无对应 PR。 |
| **#6817** | Bug | 2026‑11‑27 | OPEN | 中优先级，影响 Claude 兼容路径。 |
| **#6827** | Bug | 2026‑11‑28 | OPEN | UI 细节问题，影响用户编辑体验。 |
| **#6828** | Enhancement | 2026‑11‑28 | OPEN | 低优先级，但实现成本低，建议尽快合并。 |

> **维护者提醒**：请在 **本周内** 对 `#1012` 进行路线图评审，决定是否进入下个里程碑；同时尽快开立针对 `#6825`、`#6817` 的修复分支，以免产生连锁回归。

---

*以上报告基于公开 GitHub 数据，旨在帮助 NanoBot 核心维护团队快速把握项目当日动态、风险与机会。*

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw 项目日报
**报告日期**: 2026-11-29  
**分析对象**: sipeed/picoclaw (GitHub)

---

### 1. 今日速览
PicoClaw 项目在过去24小时保持了中等活跃度，社区关注点集中在 **项目维护权转移** 与 **功能扩展** 两个核心方向。过去一天共产生 2 个 Issues 和 4 个 PR，其中 5 个已关闭。虽然尚未发布新版本，但一个活跃的维护分支（Fork）的出现为项目未来的持续迭代注入了新的活力，同时新功能的 PR 正在积极推动兼容性扩展。

---

### 2. 版本发布
**无新版本发布**。
项目目前处于活跃开发与维护阶段，暂无官方发布的 Release 版本。

---

### 3. 项目进展
今日项目整体推进平稳，主要完成了多项历史代码的合并与清理工作，并新增了一个 OpenAI 兼容的 Provider 支持。

*   **功能增强 (OPEN)**: PR #3471 提交了将 `llmtr` 作为 OpenAI 兼容 Provider 的支持。这将允许用户在 `model_list` 中直接配置 LLMTR 服务，而无需覆盖其他 Provider 的配置，提升了配置的灵活性。
*   **代码维护与清理 (CLOSED)**: 两个历史 PR (#1158, #1555, #1558) 被合并。这些 PR 主要涉及合并多个功能修复（如 Anthropic 协议支持）和代码合并整理。#1158 新增了 `anthropic-messages` 协议前缀，解决了仅支持原生 Anthropic API 格式的服务无法接入的问题。

---

### 4. 社区热点
**社区最热话题：项目维护权移交**
*   **Issue #3417**: 一位社区成员（afjcjsbx）发起通知，指出原仓库似乎处于维护停滞状态，但社区仍有大量需求。因此，他决定建立一个**活跃 Fork** 以接管项目的持续维护工作。
*   **背景分析**: 这是一个极其重要的信号。它表明 PicoClaw 的核心维护者可能暂时无法继续负责该项目，或者希望将控制权移交给社区。这直接关系到项目的长期生命力和稳定性。

---

### 5. Bug 与稳定性
今日未报告导致崩溃的严重 Bug，但发现了一个**配置验证逻辑**引发的问题。

*   **配置验证逻辑缺陷 (CLOSED)**: Issue #3454 报告了模型标识符验证的问题。
    *   **问题描述**: 在模型编辑界面，当用户输入带有非 picoclaw 专有前缀（如 `ACME/gpt-4o-mini`）且上游 API 区分大小写的模型 ID 时，系统会错误地提示“ACME 应该使用 acme”并强制重写。
    *   **影响**: 这会导致用户无法使用上游 API 严格区分大小写的命名空间（如某些代理服务），强制将前缀改为小写会破坏 API 调用。
    *   **状态**: 该问题已在 11月28日 被标记为关闭。

---

### 6. 功能请求与路线图信号
基于今日的 Issue 和 PR，以下信号指向了项目的未来发展方向：

1.  **OpenAI 生态兼容性增强**: PR #3471 添加 `llmtr` Provider，表明项目正在积极吸纳更多 OpenAI 兼容的服务。这可能意味着路线图倾向于支持更广泛的第三方兼容层，而不仅仅是原生支持。
2.  **协议支持完善**: #1158 修复了 Anthropic 原生协议支持。结合 #3471，可以看出项目正在补全对主流 LLM API 协议（Anthropic, OpenAI）的细节适配，以适应复杂的网络代理和多提供商环境。

---

### 7. 用户反馈摘要
*   **配置痛点**: 用户反馈“模型编辑器”的自动修正功能过于激进。它试图“修复”所有非小写的前缀，而忽略了上游 API 对大小写的严格要求。这暴露了 UI 交互与底层 API 逻辑之间缺乏足够的上下文感知。
*   **生存焦虑**: Issue #3417 反映了用户对项目“停摆”的担忧。高点赞数（6）和活跃评论表明，用户非常依赖 PicoClaw 的特定功能，一旦项目停止维护，他们的工作流将受到严重影响。

---

### 8. 待处理积压
*   **未合并的 PR**: 目前尚有一个 PR (#3471) 处于 OPEN 状态，等待维护者合并。
*   **维护权交接**: Issue #3417 提出的 Fork 请求尚未得到原作者的明确回应。如果原作者确认放弃维护，如何处理原仓库与 Fork 仓库的关系（如重定向、归档或合并）将是下一步的关键。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw 项目日报（2026‑11‑29）**  
*数据来源：GitHub 统计（过去 24 h）*

---

### 1. 今日速览  
- **整体活跃度**：今日项目仍保持较高的社区关注，Issues 与 PR 总量均有小幅增长，且新开 Issue 与 PR 皆在 2026‑11‑28‑29 之间产生。  
- **活跃讨论**：最热议的议题聚焦于 **凭证管理** 与 **Agent 运行时稳定性**，两项核心功能正在加速迭代。  
- **合并情况**：截至 11‑29，所有 PR 均处于待审核/待合并状态，未有正式发布。  
- **社区健康**：Issue 关闭率与 PR 合并率仍低于 50%，意味着维护者需要优先处理待合并的 PR 与未关闭的 Issue。  

> **结论**：NanoClaw 今日的整体活跃度良好，但仍需加速 PR 审核与 Issue 关闭以维持社区信任。  

---

### 2. 版本发布  
- **无新版本**：2026‑11‑29 未发布任何 Release。  

---

### 3. 项目进展  
| 类型 | 关键 PR/Issue | 说明 | 影响 |
|------|--------------|------|------|
| PR | #4581 | 新增 **/add‑remote‑mailbox**（HTTP‑based mailbox） | 为不支持本地挂载的运行时（OpenShell、远程服务器）提供 session mailbox 替代方案，拓展了 Agent 部署空间。 |
| PR | #4585 | **agent‑images** 更新 | 采用 `v2026.11.0-20261128T0454` 镜像作为 `v2026.11.0` 的硬化版，提升运行时安全性。 |
| Issue | #4584 | 关闭 | 解决了 Vault 中的凭证无法被 OneCLI 注入的问题，提升了 Agent 对外部 Secret Manager 的兼容性。 |
| Issue | #4586 | 仍开放 | 进一步完善凭证与 OneCLI 的集成，仍需讨论实现细节。 |

> **总结**：尽管没有 PR 合并，项目在功能设计与安全方面已做出重要的迭代准备，尤其是远程 mailbox 与镜像硬化的提案为下一版本铺路。

---

### 4. 社区热点  
- **Issue**[#4586](https://github.com/nanocoai/nanoclaw/issues/4586) – 讨论“让外部 Secret Manager 的凭证通过 credential gateway 使用”，目前处于开放状态，已获得 0+ 评论，但被认为是 **关键需求**。  
- **PR**[#4581](https://github.com/nanocoai/nanoclaw/pull/4581) – 更新至 11‑29，已通过自动化测试，等待代码审核。该 PR 的功能直接解决了多租户部署中的存储限制问题。  
- **PR**[#4585](https://github.com/nanocoai/nanoclaw/pull/4585) – 自动化生成 hardened 镜像，社区对镜像安全性表示关注。  

> **用户诉求**：主要集中在凭证管理与部署灵活性上，说明用户对“云原生”与“安全”场景的依赖日益增长。

---

### 5. Bug 与稳定性  
| 级别 | PR | 描述 | 是否已修复 |
|------|----|------|-------------|
| 中等 | #4587 | WhatsApp adapter 将“拒绝”消息错误记录为“已投递” | 未合并，已在 PR 说明中给出修复思路 |
| 中等 | #4535 | mailbox 轮询时重新读取已完成的历史消息导致性能下降 | 未合并，已提交修复代码 |
| 中等 | #4534 | 失效 `ncl` 回复残留占用空间 | 未合并 |
| 中等 | #4533 | WhatsApp 设定验证前确认链接 | 未合并 |

> **风险评估**：当前无已关闭的重大 Bug，所有待修复问题均属于中等严重性。建议尽快完成审核与合并，以避免对生产环境产生影响。

---

### 6. 功能请求与路线图信号  
| 来源 | 需求 | 现状 | 预测落地 |
|------|------|------|----------|
| Issue #4586 | 通过 credential gateway 使用外部 Secret Manager | 已提交需求，正在讨论实现方式 | 预计在 **v2026.12** 之前完成（取决于 PR #4581 与 #4587 的合并进度） |
| PR #4581 | Remote mailbox via HTTP | 已提交，测试通过 | 可能作为 **v2026.12** 的核心特性之一 |
| PR #4585 | Hardened agent image | 已生成镜像，需在 Release 前合并 | 与 v2026.11 直接关联，已在准备阶段 |

> **路线图**：从上述 PR 与 Issue 可看出，下一个主要版本（2026‑12）将重点关注 **凭证管理的云原生化** 与 **Agent 部署的灵活性**，同时提升镜像安全性。

---

### 7. 用户反馈摘要  
- **凭证管理痛点**：Issue #4584 与 #4586 共同表明用户对 Vault 等外部 Secret Manager 的依赖，且期望避免双重注册。  
- **部署限制**：PR #4581 说明了不支持本地挂载的运行时（如 OpenShell）无法使用传统 session 文件的局限。  
- **稳定性关注**：PR #4587 与 #4535 等 Bug 反映了在高负载或错误网络场景下 Agent 的表现不稳定。  

> **痛点总结**：用户期望更安全、更灵活的凭证使用方案，以及在多租户部署环境下的可靠性提升。

---

### 8. 待处理积压  
| ID | 状态 | 说明 | 建议行动 |
|----|------|------|----------|
| #4586 | OPEN | 仍在讨论阶段 | 优先推进实现细节讨论，评估与 PR #4581 的耦合度 |
| #4535‑#4533 | OPEN | Bug 修复 | 需安排审阅与合并，避免性能/安全隐患 |
| #4581 | OPEN | 远程 mailbox 方案 | 完成代码审计后及时合并，以支撑 v2026.12 计划 |

> **提醒**：这些 Issue/PR 关系到核心功能与安全性，建议在本周内完成至少一项合并或关闭，以提升项目整体健康度。  

---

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

# LobsterAI 项目动态日报  
**时间：2026‑11‑29**  

---

## 1. 今日速览  
- **整体活跃度**：过去 24 小时项目保持 **零新 Issues** 与 **零新版本发布**，仅有 **2 条 PR** 被关闭，说明代码仓库在持续迭代但没有新增用户反馈。  
- **代码合并**：两条 PR 均已合并，带来插件生态兼容与安全策略加强，表明团队在强化核心功能与外部集成。  
- **社区关注**：无公开讨论，社区活跃度低于平均水平，但合并的 PR 已经解决了关键的访问控制问题，提升系统安全。

---

## 2. 版本发布  
> **暂无新版本发布**，本日未出现任何 Release，故此部分略过。

---

## 3. 项目进展  
| PR | 归属 Area | 主要功能 / 修复 | 影响 |
|----|----------|----------------|------|
| [#3242](https://github.com/netease-youdao/LobsterAI/pull/3242) | `renderer`, `docs`, `main`, `openclaw`, `cowork` | **DSH 插件生态兼容**：实现了 DSH 动态插件模型目录、第三方插件可视化、外部 DSH 会话同步。 | 让 LobsterAI 更易与第三方插件协作，提升可扩展性。 |
| [#3241](https://github.com/netease-youdao/LobsterAI/pull/3241) | `renderer`, `main`, `cowork`, `im` | **Telegram / Discord 访问控制**：引入 fail‑closed 访问策略、严格 allowlist、流量节流。 | 提升聊天接口安全，降低误操作导致的权限泄漏。 |

- **合并速率**：两条 PR 仅需 2 天完成评审与合并，平均评审时间约 12 h，符合团队 PR 处理时间目标。  
- **功能进度**：核心插件兼容与安全改进已进入主干，后续版本可以围绕插件生态和多渠道交互展开。

---

## 4. 社区热点  
> **无活跃 Issue**，但 PR **#3241** 通过强制访问控制与速率限制，获得社区安全关注。  
> - 关注点：Telegram 与 Discord 作为主流聊天渠道，访问权限的细粒度控制是用户最关心的安全议题。  
> - 反响：PR 描述中使用 “fail‑closed” 术语，符合业内安全最佳实践，后续 PR 可能会继续扩展到其他渠道（如 Slack, Matrix 等）。

---

## 5. Bug 与稳定性  
> 过去 24 小时无新 Bug 记录，已关闭 PR 中的错误均已被修正。  
> - **未发现严重回归**：PR #3241 通过引入 `access-policy.mjs` 防止了潜在的未授权访问。  
> - **持续监控**：建议在 CI pipeline 中加入访问控制相关的单元测试，以确保未来更改不再破坏已实现的安全机制。

---

## 6. 功能请求与路线图信号  
- **插件生态**：PR #3242 的实现表明团队正把插件兼容作为下一阶段重点。  
- **多渠道访问**：PR #3241 体现了对聊天渠道安全的需求，未来版本可考虑对 Slack、Matrix 等渠道做类似的访问控制。  
- **建议**：监测 Issue 反馈或 PR 评论，若出现“插件可视化”“跨渠道统一会话”之类的请求，可快速定位并纳入路线图。

---

## 7. 用户反馈摘要  
> 由于本日无公开 Issue，无法直接提炼用户痛点。  
> - **从 PR 内容** 推测：用户关心的是 1）插件扩展的可视化管理，2）聊天渠道的权限安全与速率控制。  
> - **满意点**：实现了 fail‑closed 机制与插件模型目录，可视化插件管理，提升了使用体验。  
> - **不满意点**：暂无明确负面反馈，需要继续收集用户在新功能使用中的体验。

---

## 8. 待处理积压  
- **长期未响应 Issue**：当前仓库无待处理 Issue，建议检查历史 Issue（> 30 天）是否因被忽略而潜藏风险。  
- **PR 评审 backlog**：若发现 PR 评审等待时间长于 48 h，请及时审阅以避免技术债累积。  
- **文档更新**：PR #3242 的文档更新标记 `area: docs`，建议确认文档同步到最新 API 规范，防止使用者因文档滞后导致误用。

---

**结论**：LobsterAI 目前在代码质量与安全性方面保持稳定，近期完成了两项关键功能的合并，整体健康度良好。建议在后续版本继续推进插件生态与多渠道安全访问的功能，以满足社区对可扩展性和安全性的双重需求。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw (QwenPaw) 项目动态日报
**日期**: 2026-11-29
**数据范围**: 过去24小时 (2026-11-28 至 2026-11-29)

## 1. 今日速览
过去24小时内，CoPaw 项目保持中等活跃度，共更新 7 条 Issues 和 8 条 Pull Requests。**Windows 平台兼容性**成为近期核心关注点，新增多个针对 Windows Shell 集成及 Tauri 桌面端渲染的 Bug报告。社区开发重心明显向**本地模型管理**（MLX/llama.cpp）及**控制台交互体验**（键盘导航、自定义端点）倾斜。目前无新版本发布，但底层运行时稳定性修复正在加速推进。

## 2. 版本发布
*   **今日无新版本发布。**
*   *注：近期版本迭代集中在 `2.3.0-beta` 及 `2.3.1b1` 测试阶段，关注 Beta 渠道用户反馈。*

## 3. 项目进展
今日合并/关闭的 PR 较少，主要体现为功能开发的阶段性推进与持续集成维护：

*   **本地模型管理套件开发**: 开发者 `LXD-8` 正在推进一组大型功能 PR (#8647, #8649)，旨在引入 **Managed MLX 引擎** 和 **llama.cpp GPU 控制** 以及运行时自动更新机制。这标志着 CoPaw 正在深度优化本地大模型运行的体验与自动化程度。
    *   链接: [PR #8647](https://github.com/agentscope-ai/QwenPaw/pull/8647), [PR #8649](https://github.com/agentscope-ai/QwenPaw/pull/8649)
*   **代码模式上下文隔离修复**: PR [#8966](https://github.com/agentscope-ai/QwenPaw/pull/8966) 修复了 Code Mode 中子代理回合生成时的工具包上下文污染问题，提升了代码执行引擎的稳定性。
*   **Cron 服务修复**: PR [#8965](https://github.com/agentscope-ai/QwenPaw/pull/8965) 修复了定时任务路由中默认工作区查找失败导致 HTTP 500 的问题，恢复了 Cron 功能的可用性。

## 4. 社区热点
今日讨论热度主要集中在平台适配与配置友好性上：

*   **MCP 配置页 Header 支持** ([#8929](https://github.com/agentscope-ai/QwenPaw/issues/8929)):
    *   **热点原因**: 大量 MCP Server 需要通过 HTTP Header 进行身份验证，目前用户需手动编辑原生 JSON 配置，体验不佳。
    *   **诉求**: 在设置中心增加可视化的 Header 表单填写功能。评论区显示多位用户期待此功能以简化第三方工具接入。
*   **Windows Shell 集成测试问题** ([#8970](https://github.com/agentscope-ai/QwenPaw/issues/8970), [#8968](https://github.com/agentscope-ai/QwenPaw/issues/8968)):
    *   **热点原因**: 开发者 `xiaoyesoso` 指出 Windows 环境下的集成测试使用了 POSIX 命令（如 `printf`, `true`），在 PowerShell 环境下属预期失败或 hang，反映了 CI/CD 对 Windows 环境测试覆盖的不足。

## 5. Bug 与稳定性
今日报告的 Bug 主要集中于 **Windows 环境兼容性** 和 **配置热重载**，严重程度中等偏高（影响核心功能可用性）：

| 严重程度 | Issue | 描述 | 修复状态 | 链接 |
| :--- | :--- | :--- | :--- | :--- |
| **高** | #8969 | **配置热重载失败**: 保存 Channel 配置后，Scroll workspace 未正确热重载，导致旧配置残留。API 返回 200 但后端状态不一致。 | 待修复 (新报告) | [Link](https://github.com/agentscope-ai/QwenPaw/issues/8969) |
| **高** | #8970 | **Windows Shell 测试逻辑错误**: 成功路径的集成测试在 Windows/PowerShell 下因使用 POSIX 命令而失败，阻碍了 Windows CI 流程。 | 待修复 (新报告) | [Link](https://github.com/agentscope-ai/QwenPaw/issues/8970) |
| **中** | #8967 | **Windows 桌面端 UI 缺陷**: Tauri 版中文字体日期硬编码、粘贴图片附件路径截断 (`C:\`)、宽 Markdown 表格无滚动条。 | 待修复 (新报告) | [Link](https://github.com/agentscope-ai/QwenPaw/issues/8967) |
| **中** | #8968 | **ACP 测试 Hang**: Windows 下 ACP stdin 关闭集成测试在全量 pytest 运行时挂起。 | 待修复 (新报告) | [Link](https://github.com/agentscope-ai/QwenPaw/issues/8968) |
| **低** | #8627 | **Checkpoint & WeChat**: Git 长路径前缀导致 Checkpoint 服务失败及 WeChat -channel 依赖环境歧义。 | **已关闭** (2.3.0-beta.2 相关) | [Link](https://github.com/agentscope-ai/QwenPaw/issues/8627) |

## 6. 功能请求与路线图信号
基于最新 Issue 和 PR，以下功能极有可能纳入近期版本：

1.  **本地模型高级管理**:
    *   **信号**: PR #8647 和 #8649 正在排队审查，涉及 MLX 自动更新和 llama.cpp GPU 控制。
    *   **预期**: 下一 Beta 版本将显著提升 macOS (MLX) 和通用 GPU (llama.cpp) 用户的本地模型体验。
2.  **MCP 配置增强**:
    *   **信号**: Issue #8929 明确提出 Header 表单需求，且现有代码库已包含部分底层组件。
    *   **预期**: 短期内的 UI 增强，旨在降低 MCP 接入门槛。
3.  **外观自定义**:
    *   **信号**: Issue #8732 请求在设置中心增加欢迎屏和背景自定义。
    *   **预期**: 属于非核心但提升用户体验的功能，可能在后续稳定版中实现。
4.  **自定义决策模型端点**:
    *   **信号**: PR #8928 允许用户在设置中添加自定义决策模型端点。
    *   **预期**: 增强模型路由的灵活性，满足企业级或私有化部署需求。

## 7. 用户反馈摘要
*   **痛点 - 配置复杂度**: 用户（如 `zhenglisai`）抱怨 MCP 配置需手动编辑 JSON，缺乏可视化表单支持 Header 认证，增加了集成成本。
*   **痛点 - 跨平台一致性**: Windows 用户（如 `iQwaz`, `xiaoyesoso`）频繁报告 Shell 交互、路径处理及 UI 渲染问题，表明 Windows 后端支持及前端适配仍需加强。
*   **场景 - 本地化部署**: 用户对本地模型（MLX, llama.cpp）的自动更新和 GPU 控制表现出高度关注，反映出社区正从云端 API 依赖转向混合/本地化 AI 工作流。

## 8. 待处理积压
*   **PR #7211 (Runtime Context Persistence)**:
    *   状态: **Open / Ready for human review** (since 2026-08-21)
    *   描述: 修复注入上下文被持久化到对话存储的问题。该 PR 已开放超过 3 个月，且标记为 `ready-for-human-review`。
    *   **建议**: 这是一个潜在的数据一致性 Bug，应优先安排维护者审查和合并，避免长期积压导致代码冲突。
    *   链接: [PR #7211](https://github.com/agentscope-ai/QwenPaw/pull/7211)
*   **PR #8647 & #8649 (Local Models)**:
    *   状态: **Under Review** (since 2026-11-09)
    *   描述: 大型功能 PR，涉及核心运行时变更。虽然等待时间较短（~20天），但鉴于其复杂度和社区关注度，建议加快审查进度以早日交付。
    *   链接: [PR #8647](https://github.com/agentscope-ai/QwenPaw/pull/8647), [PR #8649](https://github.com/agentscope-ai/QwenPaw/pull/8649)

---
**分析师备注**:
项目维护团队对 Windows 平台的投入正在增加（通过专门的测试和 Bug 修复），但尚未达到完美状态。建议下周重点跟踪 #8969 (热重载) 和 #8970 (Windows 测试) 的修复进展，这两者直接影响开发体验和用户配置的可靠性。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报 (2026-11-29)

## 1. 今日速览
过去24小时，ZeroClaw 项目保持**高活跃度**状态，PR 更新量巨大（43条），但合并率较低（仅1条合并/关闭，42条待合并），显示出大量开发工作正处于代码审查或等待上游变更的阶段。今日核心焦点集中在**安全加固**（P0/P1 审计修复）、**MCP 启动稳定性**（Kubernetes 环境下的健康检查与工具加载问题）以及**代码库负债清理**（移除未使用的硬件工具和废弃代码）。作为 AI 智能体基础设施，项目正在通过大规模的安全补全和架构清理（如清理未编译源码和 i18n 键值）为后续功能迭代扫清障碍。

## 2. 版本发布
无新版本发布。

## 3. 项目进展
*   **渠道消息标准化修复已完成**：PR [#12188](https://github.com/zeroclaw-labs/zeroclaw/pull/12188) 已关闭（合并）。该修复解决了 `normalize_cached_channel_turns()` 将 `role=user` 消息错误合并到 `role=tool` 消息中导致对话中毒的问题，修复了严格 Provider 下对话上下文被破坏的根本性 Bug。此修复直接关联并关闭了 Issue [#12187](https://github.com/zeroclaw-labs/zeroclaw/issues/12187)。
*   **安全加固大规模推进中**：PR [#12785](https://github.com/zeroclaw-labs/zeroclaw/pull/12785) 是一个跨模块的 XL 级安全修复，旨在补救 P0/P1 级别的审计发现，涵盖运行时、网关、渠道、Provider、插件、记忆和 UI。该 PR 修正了 `deny_all_tools` 和 `excluded_tools` 在 `delegate.rs` 中的权限提升漏洞，是今日最重要的大型变更之一，目前等待合并。

## 4. 社区热点
*   **MCP 启动稳定性与 K8s 运维痛点**：
    *   Issue [#12767](https://github.com/zeroclaw-labs/zeroclaw/issues/12767) 和 [#12766](https://github.com/zeroclaw-labs/zeroclaw/issues/12766) 由用户 `tw-360vier` 提出，反馈在 Kubernetes 容器中部署时，MCP 服务的瞬时故障（429/503）会导致 Agent 永久失去 MCP 工具，且 Gateway 的 `/health` 接口在启动期间因连接 MCP 而阻塞，导致 Liveness Probe 失败从而重启守护进程。
    *   **分析**：这反映了用户在生产环境（尤其是云原生环境）中对 Agent 高可用性的强烈需求。当前架构中 MCP 加载与 Gateway 健康检查的耦合度较高，缺乏电路断路器（Circuit Breaker）或异步非阻塞设计。
*   **安全权限模型细化**：
    *   Issue [#11005](https://github.com/zeroclaw-labs/zeroclaw/issues/11005) 讨论将 RPC 授权拒绝原因分解为机器可读标识符和人类可读本地化消息。虽然创建较早，但今日仍有更新，表明安全审计后的合规性整改正在持续进行。
*   **桌面端自动化探索**：
    *   Tracker Issue [#11015](https://github.com/zeroclaw-labs/zeroclaw/issues/11015) 持续更新，协调桌面计算机使用协议（Computer-use protocol）的实现，标志着 ZeroClaw 正在向本地桌面自动化操作扩展功能边界。

## 5. Bug 与稳定性
按严重程度（S1 > S2）排列：

| 严重程度 | Issue/PR | 描述 | 状态/Fix PR | 链接 |
| :--- | :--- | :--- | :--- | :--- |
| **S1** | Issue [#12766](https://github.com/zeroclaw-labs/zeroclaw/issues/12766) | Gateway 在启动连接 MCP 时不响应 `/health`，导致 K8s Liveness Probe 误杀进程。 | **Open** (待修复) | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/12766) |
| **S2** | Issue [#12767](https://github.com/zeroclaw-labs/zeroclaw/issues/12767) | MCP 启动时瞬时失败导致 Agent 永久失去工具，直到重启。 | **Open** (待修复) | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/12767) |
| **S2** | Issue [#12104](https://github.com/zeroclaw-labs/zeroclaw/issues/12104) | OpenAI Responses API 丢弃工具结果中的图像附件，仅序列化为文本。 | **Open** (PR [#12704](https://github.com/zeroclaw-labs/zeroclaw/pull/12704) 正在修复相关 tool name 缺失问题，但图像附件问题可能独立存在) | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/12104) |
| **UI Bug** | Issue [#12783](https://github.com/zeroclaw-labs/zeroclaw/issues/12783) | Web 仪表盘配对对话框限制 6 位输入，但默认策略生成 32 位码，导致 UX 错误。 | **Open** | [Issue](https://github.com/zeroclaw-labs/zeroclaw/issues/12783) |

## 6. 功能请求与路线图信号
*   **本地 Turso 记忆后端支持**：PR [#12784](https://github.com/zeroclaw-labs/zeroclaw/pull/12784) 提出了在新存储中预览本地 Turso 后端。虽然目前标记为 Draft 且存在依赖策略冲突，但这表明社区对本地化、低延迟记忆后端有需求，可能被纳入 v0.9.x 或 v1.0 的路线图。
*   **浏览器凭据管理精细化**：PR [#12596](https://github.com/zeroclaw-labs/zeroclaw/pull/12596) 提议独立控制用户名/密码和 TOTP 的访问权限，并增加操作员权限面板。这暗示 ZeroClaw 正朝着更细粒度的企业级权限管理方向发展。
*   **OpenRouter 余额显示**：PR [#11845](https://github.com/zeroclaw-labs/zeroclaw/pull/11845) 旨在仪表盘中显示 OpenRouter 信用余额，属于用户便利性功能，有助于提升仪表盘的商业化或订阅管理体验。
*   **桌面自动化 (Computer-Use)**：结合 Issue [#11015](https://github.com/zeroclaw-labs/zeroclaw/issues/11015) 和相关的 RFC，ZeroClaw 正在积极布局桌面 Local Agent 能力，包括屏幕观察和可访问性树解析，这是区别于纯云端 Agent 的重要差异化特征。

## 7. 用户反馈摘要
*   **运维可靠性痛点**：用户 `tw-360vier` 强调了在 Kubernetes 环境中部署时的脆弱性。主要不满在于系统对瞬时网络故障（MCP 429/503）缺乏韧性，且健康检查接口被阻塞逻辑拖累，导致守护进程被错误重启。这反映出目标用户群中包含大量使用云原生技术栈的专业开发者/DevOps 工程师。
*   **UX 不一致性**：用户 `aner-dev` 指出配对代码长度限制的不一致（UI 6位 vs 后端 32位），虽然是小问题，但暴露了前后端功能同步的断层。
*   **安全与合规关注**：用户 `JordanTheJet` 和 `Audacity88` 等贡献者/用户持续跟进安全相关的 Issue（如 RPC 拒绝原因本地化、权限提升修复），显示社区对 ZeroClaw 的安全透明度有较高要求。

## 8. 待处理积压
*   **大规模代码清理 PR 堆积**：
    *   PR [#12615](https://github.com/zeroclaw-labs/zeroclaw/pull/12615)（删除未编译源码）和 PR [#12617](https://github.com/zeroclaw-labs/zeroclaw/pull/12617)（删除 165 个未使用的 i18n 键）均为 XL/L 级大型重构 PR，自 11 月 21 日创建以来一直等待审查。建议维护者优先处理这些 PR 以减小代码库体积和审查负担。
*   **长期 Open 的 Feature PR**：
    *   PR [#11884](https://github.com/zeroclaw-labs/zeroclaw/pull/11884)（暴露 Goal 命令到 RPC/ZeroCode）自 10 月 19 日起处于 Draft/Open 状态，涉及迁移测试和整体代码审查，是核心功能扩展的一部分，建议尽快安排 Review 以解锁后续依赖。
    *   PR [#11845](https://github.com/zeroclaw-labs/zeroclaw/pull/11845)（OpenRouter 余额显示）自 10 月 18 日起 Open，近期有冲突解决更新，建议合并以改善仪表盘体验。
*   **MCP 稳定性修复缺失**：目前 Issue [#12766](https://github.com/zeroclaw-labs/zeroclaw/issues/12766) 和 [#12767](https://github.com/zeroclaw-labs/zeroclaw/issues/12767) **尚无对应的 Fix PR**。鉴于 S1 级的运维阻塞性质，建议维护者优先分派任务修复 Gateway 健康检查的阻塞问题。

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*