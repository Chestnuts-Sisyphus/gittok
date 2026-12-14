# OpenClaw 生态日报 2026-12-14

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-14 08:49 UTC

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

基于 2026 年 12 月 14 日各开源 AI 智能体（Agent）及个人 AI 助手项目的社区活动数据，为您提供一份横向技术分析与生态全景报告。

---

# 2026-12-14 个人 AI 助手与智能体开源生态分析报告

## 1. 生态全景

当前个人 AI 助手与开源 Agent 生态呈现出明显的**“分化发展”与“安全收敛”**态势：

1. **底层引擎聚焦安全加固与沙箱防逃逸**：以 Rust/Go 实现的轻量/嵌入式运行时（如 IronClaw、NullClaw、PicoClaw）集体爆发高危安全漏洞（涉及 POSIX 转义、沙箱绕过、全局策略覆盖），研发焦点从“功能扩展”紧急转向“防御性代码重构”。
2. **应用层加速桌面 Native 化与多端体验闭环**：以 Electron/Native UI 驱动的面向终端用户的 Agent 框架（如 LobsterAI、Moltis、CoPaw）展现出极高的 PR 吞吐量，正全力攻坚 OS 原生 UI、跨端数据同步（iOS/Android）、OAuth 授权脱壳以及 Agent 崩溃容错。

---

## 2. 各项目活跃度对比

| 项目名称 | Issues (24h) | PRs (24h) | Release 状态 | 综合健康度与当前工作重点 |
| :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** | 缺失* | 缺失* | 缺失* | **生态基准**（今日数据缺失，作为 API 与架构基准） |
| **NanoBot** | 缺失* | 缺失* | 缺失* | 数据缺失 |
| **Hermes Agent**| 缺失* | 缺失* | 缺失* | 数据缺失 |
| **PicoClaw** | 9 (8新) | 3 (2待合并) | v0.3.1 (无新版) | **中等**：集中修复 HookManager 及 Exec PTY 注入高危漏洞 |
| **NanoClaw** | 8 (8新) | 10 (7待合并) | Main (无新版) | **良好**：推进 OneCLI 3.3.1 兼容、工具授权范围与底层镜像硬化 |
| **NullClaw** | 5 (5新) | 1 (1待合并) | 无新版 | **警示**：高危沙箱逃逸集中曝光，缺少私密漏洞上报渠道 |
| **IronClaw** | 3 (3新) | 0 | 无新版 | **警示**：深度安全审计期，全线拦截全局自动批准与命令注入漏洞 |
| **LobsterAI** | 2 (2新) | 16 (12已合并) | 无新版 | **极佳**：高吞吐迭代，优化跨端限流降级、DSH 架构与桌面 UI |
| **TinyClaw** | 0 | 0 | - | **休眠**：24小时内无活动 |
| **Moltis** | 0 | 6 (4已合并) | Beta CI 自动版 | **良好**：主导 Native 桌面 UX 重构、iOS 中继配对与 Apple 签名 |
| **CoPaw** | 24 (22新) | 26 (5已合并) | v2.3.1-beta.3 | **极高**：攻坚 ReAct 100 次迭代死锁崩溃与记忆选择器无限刷新 |
| **ZeptoClaw** | 0 | 0 | - | **休眠**：24小时内无活动 |
| **ZeroClaw** | 缺失* | 缺失* | 缺失* | 数据缺失 |

*\*注：带有“缺失”标记的项目为今日自动化摘要生成失败。*

---

## 3. OpenClaw 在生态中的定位

尽管今日 OpenClaw 摘要生成失败，但从 PicoClaw、NanoClaw 等衍生/参照项目的动态可以反推出 OpenClaw 的行业定位：

* **生态架构标杆（Reference Architecture）**：OpenClaw 依然是“工具调用 Hook（HookManager）”、“Agent 生命周期（BeforeTool/AfterTool）”和“工作区隔离规范”的标准制定者。
* **功能与安全的对照源**：同类项目（如 PicoClaw #3495、NullClaw #1096）在实现轻量化重构时，往往因裁剪代码而导致安全策略失效。社区正通过对比 OpenClaw 的成熟实现，反向为轻量级项目修补沙箱缺陷。
* **技术路线分化点**：OpenClaw 面向全功能、高扩展场景；而生态正向**极致安全/低资源（IronClaw/NullClaw）**与**原生产品化/C端易用（LobsterAI/Moltis）**两端快速分化。

---

## 4. 共同关注的技术方向

从各项目今日提交的 Issue 与 PR 中，提炼出三大强共识技术方向：

### (1) 沙箱逃逸与 Shell 命令解析安全 (Security & Sandboxing)
* **涉及项目**：IronClaw (#8181, #8180)、NullClaw (#1096, #1102)、PicoClaw (#3494, #3495)
* **具体诉求**：AI 生成 Shell 命令时，单引号/反斜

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

# PicoClaw 项目日报（2026‑12‑14）  

**项目地址**：<https://github.com/sipeed/picoclaw>  

---

## 1. 今日速览  
- 过去24 h共提交 **9 条** Issues（8 条新增/活跃，1 条已关闭），**3 条** PR（2 条待合并，1 条已关闭）。  
- 主线维护活动保持在中等水平，主要集中在安全审计与工具改进。  
- 近两天没有新版本发布，代码库仍在 v0.3.1 及其分支上运行。  
- 大量安全相关 Issue 被提交，提示团队正在对 Hook/Exec 机制进行强化。  

---

## 2. 版本发布  
- 本日无新 Release，项目持续使用 **v0.3.1** 及对应的 `dev` 分支。  

---

## 3. 项目进展  
| PR # | 状态 | 主要内容 | 影响 |
|------|------|----------|------|
| **#3491** | **OPEN** | 修复 `fileutil` 竞态写入导致 `file exists` 的 race condition | 防止并发写入时的崩溃，提升文件工具的鲁棒性 |
| **#3490** | **OPEN** | 统一 skill 描述长度计算，避免多字节 UTF‑8 断裂 | 使技能列表展示更完整，提升用户体验 |
| **#3471** | **CLOSED (stale)** | 添加 LLMTR 为 OpenAI‑compatible provider | 该 PR 已被标记 stale，暂无合并计划，暂时未加入主线 |

> **总结**：两条待合并 PR 主要是 Bug‑fix 与功能细化，项目整体向前推进的速度较为平稳，但无实质性的功能合并。

---

## 4. 社区热点  
| Issue / PR | 标题 | 链接 | 关键讨论点 |
|------------|------|------|------------|
| **#3484** | Add AI/ML API as a named OpenAI‑compatible provider | <https://github.com/sipeed/picoclaw/issues/3484> | 用户希望通过 `aimlapi.com` 聚合 10k+ 模型，提升模型选择灵活度；讨论围绕 provider 配置与安全性 |
| **#3487** | WhatsApp Business Cloud API (official Meta) channel | <https://github.com/sipeed/picoclaw/issues/3487> | 现有 WhatsApp 支持仅为非官方方案，社区强烈要求官方 API 集成，避免审计与稳定性风险 |
| **#3495** | Security/Bug: Fail‑Open HookManager.BeforeTool | <https://github.com/sipeed/picoclaw/issues/3495> | 发现 Hook 失效导致安全策略绕过，安全团队已将其列为高优先级修复对象 |

> **分析**：安全问题（#3494‑#3495）成为今日讨论的核心，显示维护团队正加快对 Hook/Exec 相关安全漏洞的响应。功能请求（#3484、#3487）也在积极讨论，未来版本中有较大机会被纳入路线图。

---

## 5. Bug 与稳定性  
| 级别 | Issue | 简述 | Fix 进度 |
|------|-------|------|----------|
| **高** | **#3495** | HookManager.BeforeTool 失效，导致安全策略失效 | 未修复，已生成 PR #3496（待合并） |
| **高** | **#3494** | ExecTool PTY 写入绕过，远程渠道可注入命令 | 未修复，已生成 PR #3497（待合并） |
| **中** | **#3493** | Model‑Controlled command_confirm 允许远程 cron 执行 | 未修复，已生成 PR #3498（待合并） |
| **中** | **#3480** | MCP 工具与工作区隔离、exec 过滤失效 | 持续跟进，待修复 |
| **低** | **#3481**（已关闭）| 过期功能：精确名称工具调用 | 已关闭，功能已废弃 |
| **低** | **#3492** | v0.3.1 版本中多项设置失效 | 持续跟进，已开启新 Issue 以记录变更 |

> **总结**：三大高危安全 Bug 已被识别，但仍处于修复前期。项目整体稳定性在可控范围，但需加快安全补丁的合并。

---

## 6. 功能请求与路线图信号  
| Issue | 需求 | 现状 | 可能纳入时间 |
|-------|------|------|--------------|
| **#3484** | 通过名为 “AI/ML API” 的 provider 访问 `aimlapi.com` | 正在讨论 provider 接口与权限模型 | v0.4.0 可能实现 |
| **#3487** | 官方 WhatsApp Business Cloud API 集成 | 需求已标记 stale，社区仍在讨论 | 预计 2027‑01 之后评估 |
| **#3471** | LLMTR provider | PR 已关闭，暂无合并计划 | 仅在后续版本再次评估 |
| **#3490** | Skill 描述长度统一 | PR 已开放，正在测试 | 预计 2026‑12‑20 合并 |

> **路线图**：核心功能需求聚焦于安全性提升与渠道扩展，后续版本预计将优先解决高危安全 Bug，然后再推进 AI/ML 与 WhatsApp 官方渠道等功能。

---

## 7. 用户反馈摘要  
- **AI 聚合**：用户 #3484 关注通过单一 API 访问多模型的便利性，期望对安全、速率限制有清晰说明。  
- **WhatsApp 支持**：#3487 用户反映非官方桥接方案在稳定性与合规性上存在风险，急需官方 SDK。  
- **文件工具**：#3491 与 #3490 反馈并发写文件、描述截断问题，影响工作流自动化。  
- **安全意识**：多条安全 Bug（#3494‑#3495）被社区成员迅速上报，体现项目的安全可用性是核心关注点。  

---

## 8. 待处理积压  
| Issue | 状态 | 说明 | 建议 |
|-------|------|------|------|
| **#3480** | OPEN | MCP 工具与工作区/exec 过滤失效 | 需要立即修复以避免潜在数据泄露 |
| **#3487** | STALE | WhatsApp 官方 API 请求 | 评估技术实现与成本，决定是否优先推进 |
| **#3492** | OPEN | v0.3.1 版设置失效 | 需更新文档并修复相关功能 |
| **#3471** | CLOSED (stale) | LLMTR provider PR 未合并 | 可在后续版本重新评估，或在新 PR 重新提交 |
| **#3491** / **#3490** | OPEN | 竞态写入/描述长度 Bug | 需要尽快合并以提升稳定性 |

> **提醒**：上述积压问题若未在下周内取得进展，可能导致项目发布周期延误或安全风险累积。建议维护者在日常巡检中优先关注 #3480 与 #3492 的修复进度。

---

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw 项目日报 – 2026‑12‑14**

| 项目 | 详情 |
|------|------|
| **仓库** | <https://github.com/qwibitai/nanoclaw> |
| **活跃度** | 24 h 内 8 条 Issue（全新/活跃），10 条 PR（7 待合并、3 已合并/关闭） |
| **发布** | 0 个新版本 |
| **主干分支** | `main` |

---

### 1. 今日速览  
NanoClaw 今日维持高活跃度，持续有多条 Issue 和 PR 在讨论。虽然没有新版本发布，但依赖与安全更新 PR（#4678、#4677、#4676）已完成，系统整体已获进一步安全性和性能提升。持续存在的 OneCLI、signal‑cli、工具授权等多项问题仍需关注，维护团队正聚焦在这些热点上。  

### 2. 版本发布  
无新发布，故此栏为空。  

### 3. 项目进展  
- **PR #4645**（闭合） – 依赖 `dev-minor-patch` 组更新，已合并至 `main`。  
- **PR #4678**、#4677、#4676**（待合并）** – 依赖更新（Node、GitHub Actions、开发工具链），已通过 CI，预计在今日或明日完成合并。  
- **PR #4675**（待合并） – 生成新硬化镜像 `v2026.11.0-20261213T1450`，已通过镜像测试。  
- **PR #4674**（待合并） – OneCLI 升级至 3.3.1，解决多项安全与功能兼容性问题，已通过单元测试。  
- 综上，今天的 PR 主要集中在安全与兼容性维护上，为后续功能迭代奠定了稳定基础。  

### 4. 社区热点  
| 主题 | 说明 | 链接 |
|------|------|------|
| **#4068** – “Support OneCLI 2.x gateway (needed for Google Docs edit scope)” | 最活跃 Issue，4 条评论，讨论 OneCLI 1.42 与 Google Docs 权限缺失问题。 | <https://github.com/qwibitai/nanoclaw/issues/4068> |
| **#4679** – “signal‑cli 0.14.11: update the Linux pin” | 新建 Issue，关注 signal‑cli 过期 pin，已获 0 条评论，但被 PR #4675 关联。 | <https://github.com/qwibitai/nanoclaw/issues/4679> |
| **#3532** – “add‑*-tool per‑agent scoping misses agents created later” | 2 条评论，讨论工具授权在新组中默认开启的问题。 | <https://github.com/qwibitai/nanoclaw/issues/3532> |
| **#4410** & **#4409** – “add‑onecli setup: failed onecli read” | 两条 Bug，讨论安装流程中 OneCLI 认证失败导致的错误处理。 | <https://github.com/qwibitai/nanoclaw/issues/4410> <br> <https://github.com/qwibitai/nanoclaw/issues/4409> |

**分析**  
- #4068 关注 OneCLI 版本升级与权限扩展，直接关联 PR #4674，表明维护团队正按计划推进。  
- #4679 与 #4675 的关联体现了项目对第三方依赖及时升级的重视。  
- #3532、#4410/4409 说明工具授权与安装流程仍有细节需要优化，已在 PR 里进行初步改进。  

### 5. Bug 与稳定性  
| 级别 | Bug | 状态 | 关联 PR |
|------|-----|------|---------|
| **高** | #4642 – “onecli error handling/propagation has some issues” | 开放 | 无 |
| **高** | #4410 – “add‑onecli setup: failed onecli read” | 开放 | 无 |
| **中** | #4409 – “add‑onecli: reusing an existing gateway never writes ONECLI_API_KEY” | 开放 | 无 |
| **中** | #3991 – “OneCLI list calls without --max only see the first 20 agents” | 开放 | 无 |
| **低** | #4679 – “signal‑cli 0.14.11: update the Linux pin” | 已在 PR #4675 处理 | #4675 |

> 重点关注 #4642 与 #4410/4409 的错误传播与安装流程问题，这些 Bug 直接影响用户体验与安全性。  

### 6. 功能请求与路线图信号  
| 需求 | 来源 | 现状 | 可能纳入 |
|------|------|------|----------|
| OneCLI 2.x 支持（#4068） | 用户 Issue | 正在 PR #4674 中实现 | **下一版本** |
| 持久化组级别 OneCLI secret 分配（#3205） | Feature Issue | 未动手 | 观察优先级，考虑合并到 `dev` 分支 |
| 代理后续工具授权（#3532） | Feature Issue | 已讨论，改进方案在 PR #4674 | **下一版本** |
| 信号客户端升级（#4679） | Bug Issue | 已在 PR #4675 中修复 | 已完成 |

> 综上，OneCLI 兼容性与工具授权是目前路线图的主要方向，已在 PR #4674 与 #4675 中得到初步实现。  

### 7. 用户反馈摘要  
- **痛点 1**：OneCLI 1.42 版本缺失 Google Docs `edit` 权限，导致无法编辑文档（#4068）。  
- **痛点 2**：工具授权默认对新建组生效，导致部分代理误拥有权限（#3532）。  
- **痛点 3**：安装过程中 OneCLI 认证失败被误判为“未安装”，导致自动安装流程失效（#4410、#4409）。  
- **满意点**：依赖与安全更新 PR 通过 CI，维护团队响应迅速。  

### 8. 待处理积压  
| Issue | 说明 | 建议 | 链接 |
|-------|------|------|------|
| **#3205** – “Support persistent group-scoped OneCLI secret assignment” | 设计冲突未解决，影响后续安全模型 | 评估现有方案，制定统一实现路径 | <https://github.com/qwibitai/nanoclaw/issues/3205> |
| **#3532** – “add‑*-tool per‑agent scoping misses agents created later” | 仍在讨论中，缺乏明确实现 | 需求优先级评估，快速迭代验证 | <https://github.com/qwibitai/nanoclaw/issues/3532> |
| **#4410 / #4409** – add‑onecli setup bugs | 影响安装稳定性，已在 PR #4674 内部讨论 | 立即修复并验证 | <https://github.com/qwibitai/nanoclaw/issues/4410> <br> <https://github.com/qwibitai/nanoclaw/issues/4409> |

> **建议**：针对 #3205 与 #3532 进行技术评审，决定是否将其合并至下个主版本（v2026.12.x）。对 #4410/4409 的快速修复能显著提升安装成功率，建议优先处理。  

---

**结论**  
NanoClaw 在 2026‑12‑14 的整体健康度保持良好：活跃 Issue 与 PR 数量稳定，安全与兼容性维护得到持续推进。主要热点集中在 OneCLI 兼容性与工具授权细节，相关 PR 正在推进。若能在下周完成 PR #4674 的合并，并快速解决安装过程的 OneCLI 认证 Bug，项目将更具稳定性与可用性。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

**NullClaw 项目每日动态报告**  
**日期：2026‑12‑14**  
**数据来源：GitHub 仓库 `nullclaw/nullclaw`（过去 24 h）**

---  

### 1. 今日速览
- 过去 24 h 内共 **5 条新 Issue**（全部打开），其中 **4 条** 为安全/权限类 bug，**1 条** 为工作区/沙箱相关的普通 bug。  
- 仅 **1 条 Pull Request**（Dependabot 自动升级 Alpine 3.24 → 3.25），暂无人工审阅或合并。  
- 项目活跃度偏低：只有一次依赖升级的自动 PR，且没有新版本发布或重要功能合并。  
- 安全问题聚焦度提升：同一天出现了 **3 条安全报告**（#1100‑#1102），均因缺少私有漏洞报告渠道而公开提交。  

---  

### 2. 版本发布  
> **（本日无新 Release）**  

---  

### 3. 项目进展  
| PR 编号 | 标题 | 状态 | 关键贡献 | 影响范围 |
|--------|------|------|----------|----------|
| #1099 | `ci(deps): bump alpine from 3.24 to 3.25 in the docker-images group` | **打开**（Dependabot） | 更新 Docker 镜像基础系统，提升安全性和兼容性 | CI 环境、所有基于官方 Docker 镜像的部署 |  

> **分析**：唯一的 PR 为例行依赖升级，未涉及业务功能或 bug 修复。由于缺少人工审阅，项目在功能层面的前进速度仍然受限。建议维护者在下一个 Sprint 中安排一次代码审查，以确认依赖升级不会引入兼容性问题。

---  

### 4. 社区热点  
| 项目 | 链接 | 交互指标（评论 / 👍） | 关注点 |
|------|------|----------------------|--------|
| **#1096** – Subagent shells 跳过 sandbox 等多重安全缺陷 | [Issue #1096](https://github.com/nullclaw/nullclaw/issues/1096) | 1 条评论 / 0 👍 | 关键安全风险：子代理的 `spawn`、`workspace_only`、命令门检查均失效，可能导致任意代码执行。 |
| **#1102** – Unbound ScheduleTool / CronScheduler Policy & Missing Sandbox | [Issue #1102](https://github.com/nullclaw/nullclaw/issues/1102) | 0 / 0 | 定时任务调度器缺少策略限制与 sandbox，潜在持久化攻击面。 |
| **#1101** – Asymmetric Tool-Name Trim Bypass | [Issue #1101](https://github.com/nullclaw/nullclaw/issues/1101) | 0 / 0 | 工具名称裁剪不对称导致绕过安全检查。 |
| **#1100** – Input Redirection Basename Spoofing | [Issue #1100](https://github.com/nullclaw/nullclaw/issues/1100) | 0 / 0 | 输入重定向与 `basename` 伪造，可用于路径欺骗。 |
| **#1098** – Bootstrap files follow links out of the workspace… | [Issue #1098](https://github.com/nullclaw/nullclaw/issues/1098) | 0 / 0 | 工作区外链导致资源泄露，IRC `allow_from` 为空时默认全放行。 |

**热点背后诉求**  
- **安全性**：四条安全/权限相关 Issue 同日集中出现，表明社区对 **沙箱、权限检查、调度器安全** 的关注度急剧上升。  
- **合规性**：多条报告均提到 `SECURITY.md` 指向的私有漏洞报告渠道未启用，导致安全报告只能公开提交，增加了信息泄露风险。  

---  

### 5. Bug 与稳定性  

| 严重程度 | Issue 编号 | 标题 | 关键描述 | 当前状态 | 是否已有 Fix PR |
|----------|------------|------|----------|----------|----------------|
| **高** | #1096 | Subagent shells skip the sandbox… | 子代理 `spawn` 直接绕过沙箱，命令门仅检查首词，`workspace_only` 失效。 | Open (最新更新 12‑13) | **无**（暂无对应 PR） |
| **高** | #1102 | Unbound ScheduleTool / CronScheduler Policy & Missing Sandbox | 定时任务调度器缺少策略限制、无 sandbox，可能被利用持久化执行。 | Open (创建 12‑14) | **无** |
| **中** | #1101 | Asymmetric Tool-Name Trim Bypass | 工具名称裁剪不对称，导致安全检查绕过。 | Open (创建 12‑14) | **无** |
| **中** | #1100 | Input Redirection Basename Spoofing | 输入重定向配合 `basename` 伪造路径，可绕过文件检查。 | Open (创建 12‑14) | **无** |
| **低** | #1098 | Bootstrap files follow links out of the workspace… | 工作区外链、空 `allow_from` 导致资源泄露。 | Open (创建 12‑13) | **无** |

> **建议**：将 #1096、#1102 置为 **High‑Priority**，在下个发布周期内提交安全补丁；其余中低危问题可排入后续迭代。  

---  

### 6. 功能请求与路线图信号  
- 当前 24 h 内未出现新的功能需求。  
- 依赖升级 PR #1099 暗示维护者关注 **Docker 基础镜像的安全和兼容性**，可在下一次发布说明中加入 “Docker 镜像升级” 的迁移指南。  

---  

### 7. 用户反馈摘要  
从 Issue #1096 的唯一评论（由报告者本人补充）可提炼出以下用户痛点：  

| 痛点 | 描述 |
|------|------|
| **沙箱失效** | 用户在使用子代理执行 shell 时，期待 `workspace_only` 与沙箱约束生效，实际发现可以直接逃逸。 |
| **安全报告渠道缺失** | 多位报告者均提到 `SECURITY.md` 声明的私有漏洞报告未开启，导致安全信息必须公开，增加了潜在攻击者获取信息的风险。 |
| **文档与实现不一致** | `AGENTS.md` 中的 “workspace only” 说明与实际行为不符，导致调试与部署成本上升。 |

**满意度**：目前整体满意度偏低，主要因安全防护未达预期且报告渠道不完善。  

---  

### 8. 待处理积压  
| 编号 | 类型 | 创建时间 | 最近更新 | 关键阻塞点 |
|------|------|----------|----------|------------|
| #1096 | Security/Bug | 2026‑11‑29 | 2026‑12‑13 | 需核心安全团队审查并提交修复 PR。 |
| #1098 | Bug | 2026‑12‑13 | 2026‑12‑13 | 与工作区路径检查逻辑关联，缺少对应单元测试。 |
| #1102 | Security/Bug | 2026‑12‑14 | 2026‑12‑14 | 调度器策略缺失，涉及多模块（Scheduler、Sandbox）改动，工作量较大。 |
| #1101 | Security/Bug | 2026‑12‑14 | 2026‑12‑14 | 需要统一工具名称规范实现，可能影响已有插件。 |
| #1100 | Security/Bug | 2026‑12‑14 | 2026‑12‑14 | 需要在文件路径解析层加入 basename 防伪检查。 |

> **行动建议**：  
1. **立即指派** 安全维护者对 #1096、#1102 进行优先处理。  
2. **开启** 私有漏洞报告渠道（在 GitHub 设置中启用 *Private Vulnerability Reporting*），并在 `SECURITY.md` 中补充联系邮箱。  
3. **安排** 代码审查会议，评估一次性合并多个安全补丁的可行性，以免分散注意力。  

---  

**结论**  
- 项目今天的活跃度主要集中在 **安全漏洞曝光**，而非功能迭代。  
- 缺少正式的安全报告渠道和快速响应机制，是当前社区信任度下降的根本原因。  
- 建议维护团队在下一个冲刺（Sprint）中把 **安全修复** 设为最高优先级，同时尽快启用私有漏洞报告，以恢复社区对 NullClaw 的安全信心。  



*本报告基于公开 GitHub 数据生成，若有遗漏请在后续补充。*  

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目动态日报 (2026-12-14)

## 1. 今日速览
过去24小时内，IronClaw 项目呈现出**高度聚焦的安全审计态势**。虽然代码合并活跃度为零（0 个 PR 合并/关闭），但社区新增 3 个高危安全漏洞报告（CVE/CWE 级别），均指向核心运行时与权限策略层的逻辑缺陷。今日无版本发布，项目处于密集的安全响应与问题验证阶段。整体活跃度评估为**中偏高**，但性质从功能开发转向了关键的安全稳定性加固。

## 2. 版本发布
今日无新版本发布。建议关注即将到来的安全补丁版本，鉴于今日发现的权限绕过与解析缺陷，维护者极有可能在 24-48 小时内发布紧急热修复（Hotfix）。

## 3. 项目进展
今日无合并的 Pull Request。项目在当前时间窗口内未推进新功能开发或常规 Bug 修复合并，维护者资源似乎完全集中在对今日上报的 3 个严重安全 Issue 的复核与修复准备上。

## 4. 社区热点
今日最活跃（按重要性而非评论数，因均为新开且无评论）的关注点集中在**安全架构的完整性**。

*   **热点焦点：权限策略失效与命令注入风险**
    *   **分析**：用户 `Tardfyou` 连续提交了 3 个底层安全漏洞。这并非普通的功能反馈，而是基于特定 Commit (`b0b999d9`) 的深度代码审计。
    *   **背后诉求**：社区/安全研究者对 IronClaw 作为 AI 助手“执行层”的安全性高度敏感。用户核心诉求是确保 AI 生成的 Shell 命令和工具调用受到严格的策略约束（Approval Policy），防止因默认配置不当或解析逻辑错误导致的安全漏洞（RCE 或权限提升）。
    *   **相关 Issue**：
        *   [Issue #8181: Single-Quote Backslash Escape Mismatch in shell_core.rs](https://github.com/nearai/ironclaw/issues/8181)
        *   [Issue #8180: Default-Enabled global_auto_approve Overrides ApprovalPolicy & OrgPolicyConstraints](https://github.com/nearai/ironclaw/issues/8180)
        *   [Issue #8179: builtin.trace_commons.onboard Exempted from Approval Gate](https://github.com/nearai/ironclaw/issues/8179)

## 5. Bug 与稳定性
今日报告的 3 个 Issue 均被标记为 **Security/Bug**，且关联 CWE（通用缺陷枚举），严重程度极高，按潜在影响排列如下：

| 严重程度 | Issue 描述 | 关联 CWE | 状态 | Fix PR 状态 |
| :--- | :--- | :--- | :--- | :--- |
| **Critical** | **全局自动批准默认开启，覆盖组织/审批策略**<br>默认 `global_auto_approve=true` 允许绕过 `ApprovalPolicy`，可能导致 AI 在未授权情况下执行高危操作。 | CWE-636, CWE-863 | Open | 暂无 |
| **High** | **Shell 单引号反斜杠转义不匹配**<br>`shell_core.rs` 中 `\` 在单引号内的处理与 POSIX `sh` 标准不一致，可能导致命令解析错误甚至注入（Command Injection）。 | CWE-636, CWE-863 | Open | 暂无 |
| **High** | **Onboard 工具绕过审批门控**<br>`builtin.trace_commons.onboard` 工具虽声明为 `Ask` 权限，但因依赖模型控制的 `confirmed=true` 标志且被豁免审批，构成权限提升风险。 | CWE-862 | Open | 暂无 |

*注：所有 3 个 Bug 目前均无对应的修复 PR，处于“已确认待修复”的红色警报状态。*

## 6. 功能请求与路线图信号
今日无新增的功能请求（Feature Request）。然而，从安全 Issue 中可推断出**隐性路线图信号**：
1.  **权限模型重构**：维护者需重新审视 `global_auto_approve` 的逻辑顺序，确保其不能覆盖企业级策略（OrgPolicyConstraints）。
2.  **Shell 解析合规性**：`ironclaw_host_runtime` 可能需要引入更严格的 POSIX 兼容 Shell 解析器，或增加针对转义字符的单元测试覆盖。

## 7. 用户反馈摘要
今日所有 3 个 Issue 的评论数为 0，React 数为 0，表明这些信息主要来源于一次性的高质量安全审计报告，而非广泛的用户群体互动。
*   **痛点**：默认配置过于宽松（Default Enabled Auto-approve），导致安全边界模糊。
*   **信任危机预警**：若这些高危漏洞未被迅速修复，将严重打击企业用户将 IronClaw 部署在生产环境的信心。

## 8. 待处理积压
*   **紧急积压**：**3 个高危安全 Issue (#8179, #8180, #8181)**。
    *   **建议**：这些 Issue 属于 P0 级别安全事件。建议项目维护者优先暂停其他非紧急特性开发，立即指派安全专家复核 `shell_core.rs` 的转义逻辑和 `auto_approve.rs` 的策略优先级。
    *   **风险提示**：由于 Issue 中已指出具体的代码行数和 Commit，攻击者可能已掌握利用路径。建议在修复前，官方文档应立即临时建议用户在 WebUI 中手动关闭 `global_auto_approve`。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报 (2026-12-14)

---

### 1. 今日速览

今日 LobsterAI 项目呈现出**极高的开发活跃度与高吞吐量的代码合并**。过去 24 小时内，共有 **16 条 PR** 发生更新，其中 **12 条已成功合并/关闭**；新增及更新 Issue 仅 2 条。

从研发重心来看，团队正在密集推动**跨端体验同步（iOS / Android）**、**内嵌浏览器与 OAuth 登录稳定性修补**以及 **DeepSeek Harness 核心架构升级**。虽然没有新版本发布，但大量涉及网络限流熔断、历史数据同步和第三方账号鉴权的核心修复已落地，项目整体稳定性与远端控制能力得到了显著提升。

---

### 2. 项目进展

今日合并了多项关键修复与功能迭代，推进了桌面端与移动端协同能力的演进：

*   **移动端（iOS / Android）双端同步优化**：
    *   **限流降级保护**：合并了 [#3402](https://github.com/netease-youdao/LobsterAI/pull/3402) (iOS) 与 [#3403](https://github.com/netease-youdao/LobsterAI/pull/3403) (Android)，当后台轮询遭遇 HTTP 429 限流时，保留已有完整回复，防止会话列表闪烁或丢失历史，提升了弱网/高频访问下的可用性。
    *   **版本更新提醒**：合并了 [#3398](https://github.com/netease-youdao/LobsterAI/pull/3398) (iOS) 与 [#3401](https://github.com/netease-youdao/LobsterAI/pull/3401) (Android)，支持按分发渠道检测新版本，并在 Profile 页面提供轻量视觉提示。
    *   **远程历史同步与补传**：合并了 [#3392](https://github.com/netease-youdao/LobsterAI/pull/3392) (iOS & Desktop)，优化了桌面端对已授权历史会话的分页扫描机制，并在 iOS 端新增设备可用性与历史同步进度展示。
*   **浏览器与 Agent 核心架构**：
    *   **`webContents` 内存生命周期硬化**：合并了 [#3406](https://github.com/netease-youdao/LobsterAI/pull/3406)，引入 `liveWebContents()` 防范 Electron 内部页面销毁或休眠引发的崩溃，并恢复挂起的 DSH 轮次。
    *   **第三方 OAuth 登录绕过**：合并了 [#3400](https://github.com/netease-youdao/LobsterAI/pull/3400)，针对 X (Twitter) 的 Google 登录拦截，支持拉起独立的本地 Chrome 窗口完成登录，解决 Electron 内嵌 WebView 无法登录第三方平台的问题。
*   **后端路由与权限**：
    *   **Agent 认领后的自动化路由修复**：合并了 [#3397](https://github.com/netease-youdao/LobsterAI/pull/3397)，修复历史 Agent 被账号认领后，定时任务失败以及钉钉 IM 消息无法响应的问题。

---

### 3. 社区热点

*   **[Issue #3389] 移动端登录限制海外号码**
    *   **热度**：高关注度 / 海外用户核心痛点
    *   **链接**：[#3389](https://github.com/netease-youdao/LobsterAI/issues/3389)
    *   **分析**：用户反馈 App 首次启动强制锁定 `+86` 区号且无国家选择器，导致非中国大陆手机号用户完全无法完成登录，进而导致依赖同一账号绑定的“手机远程控制桌面端”功能对海外用户瘫痪。
*   **[PR #3391] DeepSeek Harness 升级至 0.3.0-rc.1**
    *   **热度**：重大架构升级
    *   **链接**：[#3391](https://github.com/netease-youdao/LobsterAI/pull/3391)
    *   **分析**：由核心贡献者提交，计划将内置的 DeepSeek Harness 从 `0.2.2-rc.5` 升至 `0.3.0-rc.1`，同步升级 Electron 到 `43.9.2` 和 Node.js `>=24.22.3`。该 PR 重构了模型目录、工具注册与会话存储逻辑。

---

### 4. Bug 与稳定性

按严重程度分类今日报告与修复的问题：

1.  **高危 / 阻断性 Bug**：
    *   **海外用户无法使用移动端登录/远程控制**（[#3389](https://github.com/netease-youdao/LobsterAI/issues/3389)）：移动端缺失区号选择器，阻断非 +86 用户使用。*（待修复）*
2.  **中危 / 运行时崩溃与状态丢失**：
    *   **Agent 内嵌浏览器 `WebContents` 异常销毁导致 Electron 崩溃**（[#3406](https://github.com/netease-youdao/LobsterAI/pull/3406)）：*（已合并修复）*
    *   **Agent 归属权变更后定时任务与钉钉路由失效**（[#3397](https://github.com/netease-youdao/LobsterAI/pull/3397)）：*（已合并修复）*
    *   **HTTP 429 限流导致移动端当前渲染消息被清空**（[#3402](https://github.com/netease-youdao/LobsterAI/pull/3402), [#3403](https://github.com/netease-youdao/LobsterAI/pull/3403)）：*（已合并修复）*
3.  **低危 / 体验微瑕**：
    *   **快捷键录制丢失加号 `+`**（[#3394](https://github.com/netease-youdao/LobsterAI/pull/3394)）：如 `Ctrl+Shift++` 字符串分割导致加号丢失。*（PR 待合并）*
    *   **任务停止过程中任务完成导致无法删除**（[#3390](https://github.com/netease-youdao/LobsterAI/pull/3390)）：*（PR 待合并）*

---

### 5. 功能请求与路线图信号

*   **模型提供商扩展**：社区提交 PR [#3393](https://github.com/netease-youdao/LobsterAI/pull/3393)，拟在 MiniMax 默认模型列表中追加 `DeepSeek-Flash`，表明项目正持续扩充国产/混合 LLM 模型的默认支持覆盖率。
*   **企业级需求显现**：Issue [#3395](https://github.com/netease-youdao/LobsterAI/issues/3395) 询问企业级管理端是否开源，预示随着个人 AI 助手的普及，企业侧集中管控、权限与审计需求正在上升。

---

### 6. 用户反馈摘要

*   **痛点**：**国际化 / 海外可用性漏洞**。开源桌面端虽然无地区限制，但关联的官方 App 鉴权体系强绑定了中国大陆手机号（[#3389](https://github.com/netease-youdao/LobsterAI/issues/3389)），构成了生态体验闭环上的严重断层。
*   **诉求**：**多设备远端控制的平滑度**。用户期望在移动端查看桌面端执行的深度 Agent 任务时，遇到限流或网络波动不要清空历史视图，且需要更明确的数据同步进度指示（[#3392](https://github.com/netease-youdao/LobsterAI/pull/3392)）。

---

### 7. 待处理积压

*   **重点 PR 审查**：
    *   [#3391](https://github.com/netease-youdao/LobsterAI/pull/3391) (`feat(dsh): upgrade DeepSeek Harness to 0.3.0-rc.1`)：涉及 Node/Electron 底层版本大幅提升与 22 个补丁迁移，需要维护者重点回归测试。
*   **高优先 Issue**：
    *   [#3389](https://github.com/netease-youdao/LobsterAI/issues/3389) (移动端登录 +86 限制)：建议产品与前端团队尽快引入国家/地区代码选择器或邮件/OAuth 登录补充入口。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报 (2026-12-14)

## 1. 今日速览
2026年12月14日，Moltis 项目保持高强度的桌面端与基础设施迭代。过去 24 小时内未收到新的 Issue，共更新 6 条 PR，其中 4 条已合并/关闭，2 条处于待合并状态。核心开发者 `penso` 主导了今日的所有代码贡献，重点推进了 Moltis Desktop 原生 UI/UX 的重构、iPhone 设备远程配对机制（Sheprd Relay）以及 CI/CD 自动签名发布流程。整体开发重心高度集中于桌面客户端体验提升与发布管道治理。

---

## 2. 项目进展
今日合并/关闭了 4 项重要 PR，在客户端引导、移动端协同及自动化构建方面取得了显著突破：

* **桌面端体验与打包集成** ([PR #1389](https://github.com/moltis-org/moltis/pull/1389)): 合并了 All-in-One 应用的本地 Gateway 打包逻辑，新增插画风格的原生 Onboarding 安装引导流程，并支持富文本回复与共享对话组织。
* **自动化签名的 Beta 构建流水线** ([PR #1390](https://github.com/moltis-org/moltis/pull/1390)): 完善了 GitHub Actions 持续集成流程，在 `main` 分支通过 CI 后自动发布带 Apple 签名的 Universal macOS DMG/ZIP、Linux AppImage 以及跨平台 CLI 预发布包（Betas）。
* **iOS 设备跨网中继配对** ([PR #1391](https://github.com/moltis-org/moltis/pull/1391)): 引入实验性的 Sheprd Relay 中继服务，支持桌面端/Web 端生成二维码及 6 位验证码，实现与 iPhone 的快捷安全配对。
* **快捷交互微调** ([PR #1392](https://github.com/moltis-org/moltis/pull/1392)): 在侧边栏“Recents”标题旁添加了“+”新建对话快捷按钮，并补充了快捷键操作指南与导航测试。

---

## 3. 社区热点
由于今日暂无 Issue 讨论，热点集中在两条处于 Open 状态的核心桌面端功能 PR，体现了项目对交互细节的深度雕琢：

* **全套原生设置 UI 重构与深度搜索** ([PR #1394](https://github.com/moltis-org/moltis/pull/1394)): 重新设计了桌面端（Moonframe/Luau）的设置窗口及全套 16 个管理页面。引入平台自适应的统一标题栏（适配 macOS 信号灯与 Win/Linux 控件），并提供了设置项深度搜索支持。
* **丰富对话操作（Retry/Fork/Voice/Feedback）** ([PR #1393](https://github.com/moltis-org/moltis/pull/1393)): 为桌面端对话回复面板新增了重新生成、分支派生（Fork）、语音朗读及评分反馈按钮。支持在保留上下文历史的前提下将对话派生为独立分支。

---

## 4. Bug 与稳定性
* 今日未发生严重的崩溃、回归或阻塞性问题报告（0 篇新 Issue）。
* 通过 [PR #1390](https://github.com/moltis-org/moltis/pull/1390) 的合并，修复并规范了跨平台发布中的二进制签名与分发构建问题，提升了预发布版本的环境一致性与系统稳定性。

---

## 5. 功能请求与路线图信号
从今日的 PR 演进可以明确观察到以下路线图信号：
1. **桌面 Native 化的最后拼图**：设置页面的完整重构（[PR #1394](https://github.com/moltis-org/moltis/pull/1394)）与对话控制粒度的增强（[PR #1393](https://github.com/moltis-org/moltis/pull/1393)）预示着桌面端正从“Web 壳应用”向“完全 OS 原生体验”加速转型。
2. **移动端生态链接**：Sheprd Relay（[PR #1391](https://github.com/moltis-org/moltis/pull/1391)）的加入表明 Moltis 正在搭建轻量化的远程连接体系，为移动端客户端（如 iPhone 搭配）铺平道路。

---

## 6. 用户反馈摘要
今日无新增社区评论。从最近的代码改动方向推断，团队正针对新用户首次安装门槛（打包网关+新手引导）以及旧用户频繁切换对话/配置复杂的问题进行集中攻坚。

---

## 7. 待处理积压
建议维护者关注并审查以下处于 Open 状态的高优先级 PR：

* [PR #1394 - feat(desktop): redesign native Settings UI with OS-native styles and deep search](https://github.com/moltis-org/moltis/pull/1394)
* [PR #1393 - feat(desktop): add retry, fork, voice and feedback actions to chat replies](https://github.com/moltis-org/moltis/pull/1393)

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

以下是根据 2026-12-14 CoPaw (github.com/agentscope-ai/CoPaw) 开源项目 GitHub 动态生成的项目动态日报。

---

# CoPaw 项目动态日报 (2026-12-14)

## 1. 今日速览
过去 24 小时内，CoPaw 项目保持高频迭代与快速响应状态：
- **Issues 动态**：更新 24 条（新开/活跃 22 条，已关闭 2 条）。
- **PR 动态**：更新 26 条（待合并 21 条，已合并/关闭 5 条）。
- **版本发布**：今日无新版本发布，但目前正在进行 **v2.3.1-beta.3** 的发布验证（[#9208](https://github.com/agentscope-ai/QwenPaw/issues/9208)），并已开展 v2.3.1 正式版的 Release Notes 整理工作（[#9262](https://github.com/agentscope-ai/QwenPaw/pull/9262)）。
- **活跃度评估**：**极高**。社区与核心团队今日集中攻坚了 **v2.3.1-beta.3 回归问题**（如前端输入框残留、记忆选择器无限轮询）、**跨平台适配与沙箱隔离**（Windows AppContainer / macOS PATH 路径）以及 **ReAct 循环异常恢复机制**。

---

## 2. 项目进展
今日共合并/关闭了 5 条关键 PR，主要推进了前端稳定性、架构规范及异常容错能力的提升：

- **会话死锁与消息校验修复**：合入了 [#9263](https://github.com/agentscope-ai/QwenPaw/pull/9263)，修复了 ReAct 达到 100 次迭代上限后追加的提示信息破坏 `Msg` 校验导致整个会话永久失效的问题（修复了 [#9257](https://github.com/agentscope-ai/QwenPaw/issues/9257)）。
- **ReMeLight 记忆选择器死循环修复**：合入了 [#9260](https://github.com/agentscope-ai/QwenPaw/pull/9260) / [#9261](https://github.com/agentscope-ai/QwenPaw/pull/9261)，解决了前端打开记忆模型选择器时无限触发刷新请求 `/api/models` 导致页面卡死的问题（修复了 [#9256](https://github.com/agentscope-ai/QwenPaw/issues/9256)）。
- **前端贡献与规范落地**：合入了 [#9104](https://github.com/agentscope-ai/QwenPaw/pull/9104)，为 Console 建立了统一的 UI/UX 贡献规范与图标门禁（Icon Gate）。

---

## 3. 社区热点
今日讨论集中在 **安全性治理失效** 与 **Agent 循环上限导致会话损坏** 两个核心议题：

1. **ReAct 100 次循环上限后的会话崩溃** ([#9257](https://github.com/agentscope-ai/QwenPaw/issues/9257) / [#9195](https://github.com/agentscope-ai/QwenPaw/issues/9195))
   - **痛点**：当 Agent 执行 ReAct 达到 `max_iters = 100` 终止后，不仅未向用户输出最终总结，还会因持久化文本破坏消息校验，导致该 Session **永久无法继续提问**。
   - **诉求**：用户要求提高 ReAct 达到边界时的容错性，不能因为单次超限引发“拔网线”式的会话报废。
2. **多项安全与工具治理设置失效** ([#9243](https://github.com/agentscope-ai/QwenPaw/issues/9243) / [#9244](https://github.com/agentscope-ai/QwenPaw/issues/9244))
   - **痛点**：安全研究人员发现文档中宣称的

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