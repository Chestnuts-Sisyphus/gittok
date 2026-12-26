# OpenClaw 生态日报 2026-12-27

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-26 23:14 UTC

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

# 2026-12-27 开源 AI 智能体生态横向技术分析报告

作为专注于 AI 智能体与开源生态的技术分析师，基于 2026 年 12 月 27 日各项目的开源社区动态，对当前个人 AI 助手与自主智能体开源生态进行横向对比与趋势解构。

---

## 1. 生态全景

2026 年末的个人 AI 助手与自主智能体开源生态正处于**从“单 Agent 对话包装”向“多 Agent 协作系统与生产级基础设施”演进的关键拐点**。头部项目（如 ZeroClaw、CoPaw）在长上下文压缩、多模型 Cache 计费精准化及沙盒安全隔离上展开密集冲刺；中游项目（如 NanoBot、Moltis、LobsterAI）则通过现代前端重构（如迁移至 Svelte 5）、复用成熟底层库及深耕 Git Worktree 等开发者工作流强化体验；部分衍生分支项目（如 NullClaw、TinyClaw）则面临资源向头部集中所导致的活跃度停滞。总体来看，生态正快速淘汰缺乏安全保障与上下文治理能力的早期雏形项目。

---

## 2. 各项目活跃度对比

以下为各开源项目在过去 24 小时内的社区活动与健康度汇总：

| 项目名称 | 活跃 Issues (新增/总) | PR 动态 (新增/合并/开放) | Release | 总体健康度与状态评估 |
| :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** | *(摘要获取失败)* | *(摘要获取失败)* | — | **核心参照系**（生态标杆） |
| **ZeroClaw** | 20 条更新 (关闭 8) | 50 条更新 (大量已处理) | 0 | 🟢 **极高**（v1.0.0 冲刺期，注重企业级安全与计费） |
| **CoPaw** | 12 条活跃 | 11 合并 / 12 待审 | 0 | 🟢 **极高**（高频迭代，聚焦上下文压缩与本地 GPU） |
| **NanoBot** | 5 条新 Issue | 4 合并 / 2 待审 | 0 | 🟡 **良好**（完成 WebUI 架构升级，需优先修复高危 Bug） |
| **NanoClaw** | 1 条新 Issue | 2 合并 / 13 待审 | 0 | 🟡 **良好**（注重多平台适配与时序/时间同步稳定性） |
| **LobsterAI** | 3 条新 Issue | 0 合并 / 1 待审 | 0 | 🟡 **中等**（深耕开发者 Git 工作流，需关注 Windows 崩溃） |
| **Moltis** | 1 条新 Issue | 1 合并 / 3 待审 | 0 | 🟡 **中等**（底层 Rust 代码重构，专注于多模态与 MCP） |
| **PicoClaw** | 1 条活跃 | 1 合并 / 0 待审 | 0 | 🟠 **偏低但有突破**（多 Agent 协作框架入库，需补齐安全 Hook） |
| **IronClaw** | 1 条新 Issue | 0 动态 | 0 | 🔴 **预警**（技术推进停滞，安全漏洞上报渠道缺失） |
| **NullClaw** | 0 | 0 | 0 | ⚪ **沉寂**（过去 24h 无活动） |
| **TinyClaw** | 0 | 0 | 0 | ⚪ **沉寂**（过去 24h 无活动） |
| **ZeptoClaw**| 0 | 0 | 0 | ⚪ **沉寂**（过去 24h 无活动） |

---

## 3. OpenClaw 在生态中的定位

作为生态的核心参照物（Reference Architecture），**OpenClaw** 充当了全生态的技术锚点与协议风向标：

* **技术路线差异**：对比 NanoBot、PicoClaw 等以“轻量级、极简依赖”为卖点的衍生项目，OpenClaw 保持了全功能的重型编排能力，提供完备的拓扑节点管理与工具生态链。
* **生态优势**：生态中多数子项目（如 NanoClaw、ZeroClaw 等名称后缀项目）在架构设计上均不同程度沿用了 OpenClaw 的通信协议或工具调用规范（Tool Call Specs）。
* **社区规模**：OpenClaw 依然占据最大的开发者关注度与上游标准制定权，衍生项目大多为其在轻量化、极高安全隔离或特定场景（如 Edge/Local GPU）下的补位方案。

---

## 4. 共同关注的技术方向

今日各项目涌现的需求高度集中在以下四个核心技术领域：

### 1) 多 Agent 协作与上下文/工具继承
* **涉及项目**：PicoClaw (#423)、Moltis (#1427)、CoPaw (#9401)。
* **具体诉求**：引入黑板模型（Blackboard Shared Context）、 Agent Hand-off 与服务发现。同时解决子 Agent (`spawn_agent`) 生成后**MCP (Model Context Protocol) 工具链丢包与上下文断联**的问题。

### 2) 长上下文治理与 Scroll/Memory 压缩折叠
* **涉及项目**：CoPaw (#9502, #9508)、ZeroClaw (#13549, #13612)、NanoClaw (#4665)。
* **具体诉求**：在多轮对话中，用户发送的 Base64 内联媒体/大图会导致 Prompt 瞬间打满；决策模型压缩折叠算法易陷入全选 `keep` 的死循环。社区急需**语义召回（Semantic Recall）**、折叠已完成轮次的 Media 数据以及保护 Prompt Caching 前缀不被污染的机制。

### 3) 运行时沙盒与安全防御纵深
* **涉及项目**：ZeroClaw (#12134)、NanoBot (#7514)、PicoClaw (#3495)、CoPaw (#5843, #9498)、IronClaw (#8184)。
* **具体诉求**：防御从“提示词攻击”延伸至“系统级渗透”。包括补齐 Linux WSL `/mnt` 和 Windows 根目录的沙盒路径越界、拦截 `find ... -delete` 等绕过 `rm` 确认的高危命令、敏感环境变量（API Key）控制台脱敏，以及在 Tool Hook 超时后强制断开（从 `Continue` 改为 `DenyTool`）。

### 4) 本地基础设施与开发者深度工作流集成
* **涉及项目**：LobsterAI (#3595)、CoPaw (#8649)、Moltis (#1327)。
* **具体诉求**：原生集成 **Git Worktree** 实现代码变更与 Agent 会话隔离；在本地端打通 `llama.cpp` GPU 运行时与动态更新；引入 `gemini-3.5-transcribe` 等高性能多模态接口。

---

## 5. 差异化

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

**NanoBot 项目每日动态（2026‑12‑27）**  

---  

### 1. 今日速览  
- 项目在过去 24 小时保持高活跃度，**5 条新 Issue**（均为打开状态）和 **6 条 PR**（其中 2 条仍待合并、4 条已合并/关闭）。  
- 代码基线继续收敛：一次大幅度的 **WebUI 重构**（PR #7607）已完成并合并，随后是 UI 细节优化与可访问性提升。  
- 社区焦点聚集在 **底层可靠性**（空闲会话的重复重试、历史文件损坏）以及 **新模型网关**（DropRouter）两大方向。  

---

### 2. 版本发布  
> **（本日暂无新 Release）**  

---

### 3. 项目进展  

| PR 编号 | 状态 | 关键贡献 | 影响范围 |
|--------|------|----------|----------|
| **#7607** (closed) | 已合并 | 完全重写 Web 客户端，迁移至 **Svelte 5**，删除旧 `webui/` 目录，削减 312 k 行代码 | 前端体积大幅下降，后续功能扩展将在 `app/` 中进行，降低维护成本 |
| **#7615** (closed) | 已合并 | 统一页面边距、调色板、排版，提升 WCAG 对比度 | 可访问性提升，用户体验更一致 |
| **#7613** (closed) | 已合并 | 解决搜索结果跳转后焦点错位的 bug（NAN‑997） | 键盘导航可靠性提升 |
| **#7612** (closed) | 已合并 | 防止未修改设置编辑器的自动保存残留（NAN‑996） | 安全性与配置一致性提升 |
| **#7616** (open) | 待合并 | **WebUI**：在搜索结果跳转时高亮匹配文字（对应 Issue #7581） | UI 可用性改进，已在 PR 中实现核心逻辑 |
| **#7622** (open) | 待合并 | 大规模 **dead‑code 清理**，覆盖 Python、WebUI、TUI、locale | 代码体积进一步收敛，后续维护成本下降 |

> **项目整体进度**：已完成一次关键的前端架构升级，并在 UI 可访问性与交互细节上持续迭代。两条待合并 PR（#7616、#7622）预计在本周内进入审查阶段，进一步提升代码质量与用户体验。

---

### 4. 社区热点  

| 链接 | 类型 | 评论数 / 👍 | 关注点 |
|------|------|-------------|--------|
| **[#7621](https://github.com/HKUDS/nanobot/issues/7621)** | Issue (bug) | 3 条评论 / 0 👍 | “Idle compaction” 在空闲会话中无退避地重复重试，导致日志刷屏。用户担心资源泄漏与日志噪声。 |
| **[#7514](https://github.com/HKUDS/nanobot/issues/7514)** | Issue (security) | 2 条评论 / 0 👍 | `exec_session` 在 `restrictToWorkspace:true` 时仍可执行跨目录 shell 命令，触发安全隐患。 |
| **[#7620](https://github.com/HKUDS/nanobot/issues/7620)** | Issue (enhancement) | 0 评论 / 0 👍 | 请求将 **DropRouter** 设为内置网关，减少自定义 provider 的配置摩擦。 |
| **[#7581](https://github.com/HKUDS/nanobot/issues/7581)** | Issue (enhancement) | 0 评论 / 0 👍 | WebUI 搜索跳转后高亮匹配文字的需求，已被 PR #7616 实现。 |
| **[#7616](https://github.com/HKUDS/nanobot/pull/7616)** | PR (feature) | - | 直接响应 #7581，已在本地验证，无冲突，等待审查。 |

**背后诉求**：  
- **可靠性**：空闲会话的异常重试与历史文件的 UTF‑8 损坏直接影响长期运行的机器人实例。  
- **安全性**：执行环境的路径限制仍有绕过风险，社区期待更严格的 sandbox。  
- **易用性**：DropRouter 这类“一站式”模型网关的内建支持能显著降低新手配置门槛。  

---

### 5. Bug 与稳定性  

| 严重度 | Issue 编号 | 描述 | 当前状态 | 是否已有对应 Fix PR |
|--------|------------|------|----------|--------------------|
| **高** | **#7621** | 空闲会话在每次扫描时重新尝试相同的失败会话，缺少退避机制，导致日志刷屏并可能耗尽资源。 | 开放 | 暂无（预计在后续迭代中加入 back‑off） |
| **高** | **#7618** | `memory/history.jsonl` 中单个非法 UTF‑8 字节导致整个 Dream 历史不可读取且阻塞 `append_history`。 | 开放 | 暂无 |
| **中** | **#7514** | `exec_session` 的 `input` 可写入任意 shell 命令，绕过 `restrictToWorkspace` 的路径限制。 | 开放 | 暂无，安全修复仍在讨论中 |
| **中** | **#7620** (enhancement) | 需求将 DropRouter 纳入内置网关，当前只能通过 custom provider 使用。 | 开放 | 无直接 Fix PR，仍属功能请求 |
| **低** | **#7581** (enhancement) | WebUI 搜索结果跳转后未高亮匹配文字（已在 PR #7616 中实现）。 | 已通过 PR #7616 实现，待合并 |

> **风险提示**：高严重度的两个 Bug（#7621、#7618）目前尚无修复分支，建议维护者在下一个迭代里优先分配资源。  

---

### 6. 功能请求与路线图信号  

| Feature | 来源 Issue | 关联 PR | 可能进入的版本 |
|---------|------------|--------|----------------|
| **DropRouter 内置网关** | #7620 | — | 可能进入 **v0.5.0**（计划中的“多模型网关扩展”里程碑） |
| **搜索跳转高亮** | #7581 | #7616 (已实现) | 将随下一个 UI minor 迭代（预计 2026‑01‑10 前）发布 |
| **执行环境路径限制强化** | #7514 | — | 预计在 **安全性专项 Sprint**（Q1 2027）中实现 |
| **Idle compaction back‑off** | #7621 | — | 需求已在内部技术讨论中列入 **可靠性改进**，目标在 **v0.5.1** 前完成 |
| **历史文件容错** | #7618 | — | 将在 **存储层重构**（计划 Q4 2026）中同步处理 |

---

### 7. 用户反馈摘要  

- **资源噪声**：多位用户在 Issue #7621 中抱怨日志刷屏，指出在生产环境下难以定位真实错误。  
- **安全顾虑**：#7514 的报告者强调，跨工作区的 `exec` 可能被恶意模型利用，呼吁更细粒度的权限控制。  
- **配置便利**：对 DropRouter 的需求来自希望“一键切换”多家模型提供商的团队，认为当前自定义 provider 步骤过于繁琐。  
- **可访问性**：PR #7615 的合并获得积极反馈，尤其是对 WCAG 对比度的提升，部分残障用户表示使用体验明显改善。  

---

### 8. 待处理积压  

| 编号 | 类型 | 关键原因 | 建议处理时机 |
|------|------|----------|--------------|
| **#7392** (旧 bug) | Issue | 已打开超过 2 个月，涉及旧版 `AgentUIBlob` 的残留引用，可能在新前端重构后产生兼容性错误。 | 结合 PR #7622 的 dead‑code 清理一起审查 |
| **#7350** (功能) | Issue | 请求在 TUI 中添加 “快捷键自定义” 支持，社区投票数 > 20。 | 下一次 TUI 迭代（预计 Q1 2027） |
| **#7305** (doc) | Pull Request | 文档未同步到最新的 `app/` 结构，导致新手在部署时出现路径错误。 | 在 PR #7622 合并后同步更新文档 |
| **#7288** (enhancement) | Issue | 建议在 WebUI 中加入 “离线模式” 支持，涉及 Service Worker 迁移。 | 关注后续 **PWA** 讨论（2027‑02） |

> **提醒**：上述积压多数与即将上线的重构和可访问性工作密切相关，建议在下周的维护例会上对其进行优先级评估。

---  

**结论**：NanoBot 项目在代码质量、前端架构与 UI 可访问性方面取得显著进展，但仍需紧急处理两项高危 bug（Idle compaction 与历史文件 UTF‑8 损坏）以及安全审计（exec_session）。社区对新模型网关与执行环境安全的需求强烈，已在路线图中形成明确信号。总体健康度 **良好**，但建议在本周内安排专人跟进高危 bug 的修复。  

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw 项目每日动态（2026‑12‑27）**  

---  

## 1. 今日速览
- 今日仓库仅有 **1 条 Issue 活动**（新建 + 活跃）和 **1 条 Pull Request 合并**，整体交互量保持在低位。  
- 关键的 **HookManager** 行为缺陷仍在社区讨论中，未见立即修复方案。  
- 合并的 **多代理协作框架** PR 为长期 roadmap 打下基础，表明项目正向 “多 Agent” 方向推进。  
- 近 24 h 内无新版本发布，项目处于 **维护/功能探索** 阶段。  

---

## 2. 版本发布
> **（本日无新 Release，省略）**  

---

## 3. 项目进展  

| PR 编号 | 标题 & 类型 | 合并状态 | 关键贡献 | 对项目的价值 |
|--------|------------|----------|----------|--------------|
| **#423** | **[type: enhancement] WIP: feat: base multi‑agent collaboration framework & shared context** | 已关闭（据合并日志可视为已合并） | 引入 **Blackboard**（线程安全共享上下文池）、Agent Hand‑off、Discovery Tools。基于之前的 #213 与 #131 完成跨模型、跨 Agent 的路由与回退机制。 | 为后续 **多 Agent 协作**、工具共享以及上下文持久化提供核心框架，提升系统可扩展性和可组合性。 |

> **项目整体前进度**：此 PR 为功能层面的大幅度扩展，标志着 PicoClaw 正在从单一 Agent 向 **可协作的多 Agent 生态** 转型。尽管仍标记为 WIP，已合并的核心代码已可在内部实验中使用，为后续迭代奠定基础。

---

## 4. 社区热点  

| 链接 | 类型 | 讨论热度 | 关键诉求 |
|------|------|----------|----------|
| **[#3495](https://github.com/sipeed/picoclaw/issues/3495)** | Issue (OPEN) | 4 条评论（截至 12‑26） | 当 `ToolInterceptor` 在 `HookManager.BeforeTool` 抛错或超时，系统仍返回 `HookActionContinue`，导致错误的工具调用继续执行。社区期待 **错误传播** 或 **超时中断** 的行为改为安全的 `HookActionDenyTool`，并希望提供统一的错误处理策略。 |
| **[#423](https://github.com/sipeed/picoclaw/pull/423)** | PR (CLOSED) | 评论数未统计（已合并） | 多 Agent 协作框架的实现细节引起热议，尤其是 **Blackboard** 的并发模型、Agent Hand‑off 的状态迁移以及 **Discovery** 机制的可配置性。多数评论集中在 **API 稳定性** 与 **文档补全** 上。 |

> **分析**：当前社区焦点在两方面：① **底层 Hook 机制的可靠性**（Issue #3495），这关系到工具调用的安全边界；② **多 Agent 协作的架构实现**（PR #423），显示出用户对更复杂、可组合 AI 工作流的强烈需求。

---

## 5. Bug 与稳定性  

| 严重程度 | 编号 & 链接 | 症状概述 | 当前状态 |
|----------|------------|----------|----------|
| **高** | **[#3495](https://github.com/sipeed/picoclaw/issues/3495)** | `HookManager.BeforeTool` 在拦截器错误/超时后仍继续执行工具，可能导致不可预期的副作用或安全风险。 | 未关闭，无对应 Fix PR；已标记为 **待修复**。 |
| 中 | （无） | — | — |
| 低 | （无） | — | — |

> **建议**：优先在下一个里程碑（v0.?.?）中加入 **Hook 错误传播** 选项或默认行为改为 `HookActionDenyTool`，并在文档中明确超时策略。

---

## 6. 功能请求与路线图信号  

| 类型 | 需求来源 | 关联 PR / Issue | 可能纳入的版本 |
|------|----------|------------------|----------------|
| **功能改进** | Issue **#3495**（Hook 错误处理） | 暂无实现 PR | 预计在 **2027 Q1** 的 **v0.?.?** 中实现。 |
| **新特性** | PR **#423**（多 Agent 框架） | 已合并 | 已进入 **实现阶段**，预计在 **2027 Q2** 进行公开发布。 |
| **潜在需求** | 社区对 **Blackboard** 持久化、跨进程共享的讨论（PR #423 评论） | 暂未提交 PR | 可在后续 **v0.?.?** 中加入持久化插件或外部存储适配器。 |

> **路线图信号**：多 Agent 协作是项目的关键增长点，Hook 可靠性是底层支撑，两者将在下一轮迭代中同步推进。

---

## 7. 用户反馈摘要  

- **安全感缺失**：用户在使用自定义 `ToolInterceptor` 时担心错误被“默默忽略”，尤其在生产环境中会导致不可逆的调用。  
- **文档需求**：对新加入的 **Blackboard** 与 **Agent Hand‑off** 的使用方式、线程安全约束以及配置示例缺乏详细说明。  
- **期待示例**：希望看到基于该框架的 **多 Agent 工作流示例**（如聊天机器人 + 数据检索 + 代码执行的链路），帮助快速上手。  

整体来看，用户对 **可靠性** 与 **可组合性** 的期待最为迫切。

---

## 8. 待处理积压  

| 编号 & 链接 | 类型 | 创建时间 | 当前状态 | 备注 |
|-------------|------|----------|----------|------|
| **[#3495](https://github.com/sipeed/picoclaw/issues/3495)** | Bug | 2026‑12‑14 | OPEN | 已有 4 条评论，未分配负责人，建议指派核心维护者并设定里程碑。 |
| **[#???]**（历史未关闭的 Issue/PR，若有） | — | — | — | 由于本报告仅包含最近 24 h 数据，建议维护者在仪表盘中筛选 **30 天以上未更新且未关闭** 的条目进行审视。 |

> **提醒**：若积压 Issue 超过 30 天且缺少响应，可能导致社区活跃度下降，请在本周内完成一次 “triage” 会审。

---

### 总体健康度评估
- **活跃度**：低（每日交互 < 5 条），但关键议题集中，显示核心用户群体高度关注。  
- **技术趋势**：正向 **多 Agent** 与 **安全 Hook** 两大方向演进，具备明确的里程碑指向。  
- **风险**：当前唯一开放的高危 Bug 若不及时解决，可能影响对外发布的可信度。  

**建议**：优先解决 Issue #3495，完成 Hook 错误处理；同步完善多 Agent 框架的文档与示例，以提升新用户的入门体验。  

---  

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw 项目日报 – 2026‑12‑27**

| 日期 | 2026‑12‑27 |
|------|------------|

---

### 1️⃣ 今日速览  
过去 24 h NanoClaw 的活跃度保持在中等水平：**15 个 PR 仍在等待审核（13 个待合并 + 2 已合并/关闭）**，并且 **1 个 Issue 被创建**。整体代码量稳定，社区讨论仍在持续。  
- PR 主要集中在 bug‑fix（如 Signal 与 WhatsApp 适配）、文档更新以及 Docker 镜像维护。  
- 近期没有新版本发布，持续的 PR 评审和 Issue 追踪确保了项目的可持续发展。  

---

### 2️⃣ 版本发布  
无新版本发布。  

---

### 3️⃣ 项目进展  
| PR | 状态 | 关键贡献 | 说明 |
|----|------|----------|------|
| **#2529** | ✅ 已合并 | `fix(signal): deliver inbound attachments to the agent instead of dropping them` | 解决 Signal 适配器在容器中无法读取附件的问题，提升多媒体消息的可靠性。 |
| **#4614** | ✅ 已关闭 | `fix(update): roll back only current cutover snapshots` | 修复更新回滚时误恢复旧快照的 bug，增强系统恢复的安全性。 |

这两项合并显著提升了跨平台兼容性与系统稳定性，为后续的功能扩展奠定了更稳固的基础。  

---

### 4️⃣ 社区热点  
| 项目 | 类型 | 链接 | 评论 | 重点讨论 |
|------|------|------|------|----------|
| **Issue #4665** | 新功能请求 | <https://github.com/nanoclaw/nanoclaw/issues/4665> | 1 | Muskan 提出的“按含义召回”功能，旨在让代理记忆与搜索更语义化。此需求在社区中得到关注，并激发了相关 skill 的讨论。 |
| **PR #4761** | bug‑fix | <https://github.com/nanoclaw/nanoclaw/pull/4761> | 0 | 解决时区输入支持所有 IANA 名称，提升用户体验。 |
| **PR #4768** | bug‑fix | <https://github.com/nanoclaw/nanoclaw/pull/4768> | 0 | 修正消息新鲜度计时错误，防止时钟回拨导致消息停滞。 |

---

### 5️⃣ Bug 与稳定性  
| 关键性 | PR | 说明 | 状态 |
|--------|----|------|------|
| **高** | #4768 | 处理时钟回拨导致的 delivery loop 暂停。 | 已提交，待审核。 |
| **中** | #4544 | Signal 附件在容器中不可读取。 | 已提交，待审核。 |
| **中** | #4767 | `/reject-with-reason` 卡片响应缺失省略号。 | 已提交，待审核。 |
| **低** | #3752 | WhatsApp pending question 仅能回答最近一条。 | 已提交，待审核。 |
| **低** | #4416 | WhatsApp 选项回复被误识别为普通消息。 | 已提交，待审核。 |
| **低** | #4765 | Teams 线程被删除后仍可发送带文件的回复。 | 已提交，待审核。 |
| **低** | #2695 | Signal 附件路径在容器不可访问。 | 已提交，待审核。 |
| **低** | #4483 | `install-node.sh` 对非 Debian 系统支持不足。 | 已提交，待审核。 |

> **整体**：大部分 bug 修复已进入合并待定，系统整体稳定性持续提升。  

---

### 6️⃣ 功能请求与路线图信号  
| 来源 | 需求 | 关联 PR | 评估 |
|------|------|--------|------|
| Issue #4665 | 按含义召回（SuperMemory 语义搜索） | 目前无对应 PR，需进一步讨论 | **高优先级**，可考虑在 2027‑01 版本纳入 |
| PR #4541 | `/add-deja` 会议搜索 skill | 已提交 | **中等**，可作为 2027‑01 选项功能 |
| PR #4761 | 时区输入改进 | 已合并 | **已完成**，提升用户体验 |
| PR #4764 | 时钟回拨不阻塞 delivery | 已提交 | **高优先级**，影响系统可靠性 |

> 综上，语义召回与会议搜索为核心功能点，建议在下个迭代中优先评估实现。  

---

### 7️⃣ 用户反馈摘要  
- **Muskan（SuperMemory）**：强调代理聊天转为可检索事实，需要基于语义的召回机制。  
- **Koshkoshinsk**：对时区输入的友好性有较高要求，已提交 fix。  
- **其他贡献者**：多次反馈 Signal 与 WhatsApp 适配的附件读取与卡片响应细节，均已提交对应修复 PR。  

> **痛点**：多媒体消息读取、时区处理、时间同步。  
> **满意点**：快速提交 bug 修复，文档更新及时。  

---

### 8️⃣ 待处理积压  
| Issue/PR | 说明 | 状态 | 建议行动 |
|----------|------|------|----------|
| **#4665** | 按含义召回需求 | Open | 需要核心团队评估技术可行性与实现路径 |
| **#3752** | WhatsApp pending question 仅答复最新 | Open | 需评估对聊天体验的影响，优先级中 |
| **#2695** | Signal 附件路径容器不可访问 | Open | 需在下次更新中统一处理路径映射 |
| **#4764** | 时钟回拨导致 delivery 暂停 | Open | 需要快速修复以保证系统实时性 |
| **#4483** | 非 Debian 系统 Node 安装支持 | Open | 重要于多平台支持，建议优先完成 |

> **提醒**：上述议题长期未被处理，建议在下周团队会议中设立专项讨论，制定明确的里程碑。  

---

> **结语**  
NanoClaw 近期保持了稳定的开发节奏，核心功能修复与多平台兼容性提升为项目带来更广阔的应用前景。请团队关注上述待处理议题，并持续推动高优先级功能在 2027‑01 版本中的落地。  

---

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目每日动态报告（2026‑12‑27）

| 指标 | 数值 |
|------|------|
| 新增 Issues | 1 |
| 活跃 Issues | 1 |
| 已关闭 Issues | 0 |
| 新增 PRs | 0 |
| 已合并/关闭 PRs | 0 |
| 新版本发布 | 0 |

---

## 1. 今日速览  
- **整体活跃度**：过去24小时内项目仅有一次 Issue 被创建，暂无 PR 或 Release，整体活跃度处于低水平。  
- **关注点**：新开的安全报告 Issue（#8184）引发关注，提示项目在安全漏洞报告流程上存在空白。  
- **维护建议**：建议维护者尽快回覆安全报告，并在仓库中添加 `SECURITY.md` 及私有通道，以提升安全合规性。

> *链接*：[#8184](https://github.com/nearai/ironclaw/issues/8184)

---

## 2. 版本发布  
无新版本发布，故此部分略过。  

---

## 3. 项目进展  
- **PR 活动**：过去24小时内无 PR 创建、合并或关闭。  
- **进展概览**：项目当天没有功能或 bug 修复的合并，整体技术推进停滞。  

---

## 4. 社区热点  
| 话题 | 状态 | 主要诉求 | 链接 |
|------|------|----------|------|
| 安全报告渠道缺失 | 仍然开放 | 需要私有渠道（如 Email、Issue 关闭后）以提交安全漏洞 | [#8184](https://github.com/nearai/ironclaw/issues/8184) |

> 该 Issue 说明项目缺乏安全漏洞报告流程，且已开启超过两周（#6000）未得到回应。  

---

## 5. Bug 与稳定性  
- **报告**：当前无新的 Bug、崩溃或回归问题被提交。  
- **安全**：#8184 涉及安全报告渠道，但并未包含具体漏洞细节，尚未形成可复现的 Bug。  

---

## 6. 功能请求与路线图信号  
- **功能请求**：暂无新功能请求。  
- **路线图**：考虑到 #6000 的长期未解，建议在未来版本中加入 `SECURITY.md` 与私有报告机制，作为优先级功能。  

---

## 7. 用户反馈摘要  
- **痛点**：用户渴求安全漏洞提交渠道，认为缺失此渠道会导致安全风险。  
- **满意度**：未收到正面或负面评论，仅为新 Issue 标题所示的诉求。  

---

## 8. 待处理积压  
| Issue | 说明 | 当前状态 | 提醒 |
|-------|------|----------|------|
| #6000 | “如何提交安全漏洞？”已于 2026‑07 开启 | 仍开放 | 需要优先响应并提供正式渠道 |
| #8184 | 私有安全报告渠道缺失 | 仍开放 | 需在本 Issue 下回复并指明未来改动 |

> **提醒**：维护者应优先处理安全相关事项，提升项目安全合规性与社区信任度。

---

> **结论**：项目在本日的技术推动较为停滞，唯一显著的社区需求是安全漏洞报告渠道。建议尽快落实 `SECURITY.md` 与私有报告机制，以增强安全合规与社区满意度。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报 (2026-12-27)

## 1. 今日速览
过去24小时，LobsterAI 社区保持低频但高质量的活跃状态，共新增 3 个 Issue 和 1 个 PR。项目核心开发重点明显向 **Git 工作流集成**（Worktree 支持）和 **Windows 平台稳定性修复** 倾斜。值得注意的是，Issue #3595 提出的功能需求已在同日发布了对应的 PR #3596，显示出极高的“需求-实现”转化率。由于无正式版发布且合并 PR 为零，项目处于功能迭代与 Bug 修复的并行处理阶段，整体健康度稳定。

## 2. 版本发布
*今日无新版本发布。*

## 3. 项目进展
今日无已合并的 PR。
*   **进行中特性**：作者 **Potterluo** 提交了 [PR #3596](https://github.com/netease-youdao/LobsterAI/pull/3596)，旨在为原生新建会话增加 Git Worktree 选项。该功能通过 `+` 菜单触发，且仅当启用官方 `@deepseek-ai/dsh-experimental-forge-bundle` 插件时可用。这标志着 LobsterAI 正在深入整合开发者工作流，实现会话与代码变更树的强绑定。

## 4. 社区热点
*   **#3595 [Feature] 原生新建会话为 Git 项目创建 worktree** ([View Issue](https://github.com/netease-youdao/LobsterAI/issues/3595))
    *   **热度**：3 条评论（今日新增 Issue 中讨论最活跃）。
    *   **分析**：用户 **Potterluo** 指出当前在原生新建会话时，选择 Git 项目后无法运行在独立的 Worktree 中，尽管 DSH 插件部分加载正常。该 Issue 直接对应今日提交的 PR #3596，反映了核心用户对“代码隔离”与“多功能协同”的强烈需求。
*   **#3594 [Bug] Windows remote service unavailable** ([View Issue](https://github.com/netease-youdao/LobsterAI/issues/3594))
    *   **热度**：1 条评论。
    *   **分析**：Windows x64 用户反馈远程控制功能永久失效，显示“远程服务暂不可用”。这属于关键路径故障，虽评论数少，但严重性高，需优先关注。

## 5. Bug 与稳定性
*   **[HIGH] Windows 远程服务不可用：网络 Worker 内存溢出** ([Issue #3594](https://github.com/netease-youdao/LobsterAI/issues/3594))
    *   **现象**：在 Windows x64 上，手机远程控制功能无法使用，状态显示红色不可用，但 LLM Agent 任务正常。
    *   **根因假设**：报告者指出 `network worker` 子进程在首次心跳时被杀死，原因是其 RSS 内存（~260 MiB）超过了硬编码的 192 MiB 限制。
    *   **修复状态**：**暂无 Fix PR**。此 Bug 阻塞了 Windows 用户的远程协同场景，建议维护者尽快调整内存阈值或优化 Worker 内存使用。

## 6. 功能请求与路线图信号
*   **Git Worktree 原生支持** ([Issue #3595](https://github.com/netease-youdao/LobsterAI/issues/3595) & [PR #3596](https://github.com/netease-youdao/LobsterAI/pull/3596))
    *   **信号**：极高。需求提出后 24 小时内即有 PR 提交，且依赖已存在的 DSH 实验性插件。预计将在下一个功能版本中落地，解决多分支并行开发时的上下文隔离问题。
*   **定时任务配置增强** ([Issue #3592](https://github.com/netease-youdao/LobsterAI/issues/3592))
    *   **信号**：中等。用户希望在新建 Scheduled Task 时能够指定特定的 **Working Folder** 和 **Lead Agent**。当前行为是回退到默认 Agent 的工作目录。这暗示用户倾向于更细粒度的自动化任务管理，是产品化智能体流程的重要补充。

## 7. 用户反馈摘要
*   **痛点**：
    1.  **Windows 平台稳定性**：远程服务因内存限制失效，严重影响跨设备协同体验 (#3594)。
    2.  **工作流灵活性不足**：原生会话接口与插件（DSH Forge Bundle）的工作树功能未打通，导致用户需依赖非原生路径或无法直接在新建会话时隔离代码变更 (#3595)。
    3.  **自动化的颗粒度**：定时任务缺乏独立上下文配置能力，限制了复杂自动化场景的应用 (#3592)。
*   **满意/认可点**：
    *   DSH 插件本身的功能（如 `worktree` 服务、`forge-review` 面板）能够正常加载和部分运行，说明底层插件架构具备良好的扩展性。

## 8. 待处理积压
*   **PR #3596** ([View PR](https://github.com/netease-youdao/LobsterAI/pull/3596))：处于 `OPEN` 状态，待审核。鉴于其关联高优 Issue #3595，建议优先安排 Code Review。
*   **Issue #3594** ([View Issue](https://github.com/netease-youdao/LobsterAI/issues/3594))：关键 Bug，目前仅1条评论，未见维护者响应。需确认是否是环境特异性问题，还是普遍存在的内存泄漏/限制问题。

---
*数据来源：GitHub LobsterAI Repository | 生成时间：2026-12-27*

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报 (2026-12-27)

## 1. 今日速览
过去 24 小时，Moltis 项目保持**低活跃但高价值**的开发节奏。虽然无新版本发布且 Issue 数量极少（仅1条新开 Bug），但核心开发团队（主要为 `clement-songis` 和 `pensо`）推进了 4 个关键 Pull Request。重点进展包括解决 Signal 频道初始化的致命错误、引入 Gemini 语音转录支持以及重构 Cron 调度逻辑以复用 `moonkit-schedule` 库。整体来看，项目正处于功能完善与底层架构优化的并行期，技术债务清理明显。

## 2. 版本发布
**今日无新版本发布。**
*(数据源显示过去24小时 Release 数量为 0)*

## 3. 项目进展
今日合并了 1 个 PR，另有 3 个重要 PR 处于待合并（Open）状态，显示出开发管道中仍有大量已验证的代码等待入库。

*   **[已合并/关闭] #1426: refactor(cron): compute run times with moonkit-schedule `pensо`]**
    *   **链接**: [moltis-org/moltis PR #1426](https://github.com/moltis-org/moltis/pull/1426)
    *   **内容**: 重构了 Cron 作业的时间计算逻辑，弃用 `moltis-cron` 内部维护的副本规则，转而集成 MIT 协议的 `moonkit-schedule` crate。
    *   **意义**: 这是一个重要的**技术债务清理**动作。通过复用 Moonframe 已验证的调度库，减少了自定义调度逻辑的维护成本，提高了 Cron 定时的可靠性和标准一致性。`compute_next_run` 签名保持不变，对上层调用无破坏性影响。

## 4. 社区热点
由于今日评论数均为 0 或 undefined，且无大量社区投票，**无显著的高热度社区讨论热点**。
*注：主要活动集中在核心贡献者的代码提交与审查阶段，属于典型的开发者内部推进模式，而非社区用户驱动的热点爆发期。*

## 5. Bug 与稳定性
今日报告 1 个新的 Bug，1 个针对现有通道稳定性的修复 PR 正在等待合并。

1.  **[Bug] #1427: MCP tools are unavailable to subagents spawned via `spawn_agent` `IlyaBizyaev` [OPEN]**
    *   **链接**: [moltis-org/moltis Issue #1427](https://github.com/moltis-org/moltis/issues/1427)
    *   **严重程度**: **高 (High)**
    *   **描述**: 通过 `spawn_agent` 生成的子代理（Subagents）无法访问 MCP (Model Context Protocol) 工具。这直接限制了多代理协作场景下的功能完整性。
    *   **状态**: **暂无关联 Fix PR**。创建时间仅 1 天，需关注后续开发者响应速度。

2.  **[Bug Fix - Pending] #1329: fix(signal): accept signal-cli's empty health check body `clement-songis` [OPEN]**
    *   **链接**: [moltis-org/moltis PR #1329](https://github.com/moltis-org/moltis/pull/1329)
    *   **严重程度**: **严重 (Critical for Signal Users)**
    *   **描述**: 修复了 `SignalClient::check` 尝试将 `signal-cli` 返回的空 200 OK 响应体解析为 JSON 导致的全面失败问题，致使 Signal 账户无法启动。
    *   **状态**: PR 已存在，**等待合并**。此修复对使用 Signal 作为通道的用户至关重要。

## 6. 功能请求与路线图信号
今日无新增独立的功能请求 Issue，但 3 个 Open PR 清晰揭示了近期的**功能路线图重点**：

*   **多模态输入增强**:
    *   **#1330 feat(discord): ingest inbound document attachments** [OPEN]
        *   **链接**: [PR #1330](https://github.com/moltis-org/moltis/pull/1330)
        *   **信号**: Discord 通道将从仅处理语音/图片扩展至支持 PDF、Office 文档、压缩包等所有附件的并发下载与处理。这标志着 Moltis 在 Discord 生态中的**多模态能力全面化**。
    *   **#1327 feat(voice): add Gemini speech-to-text provider** [OPEN]
        *   **链接**: [PR #1327](https://github.com/moltis-org/moltis/pull/1327)
        *   **信号**: 语音处理能力引入 **Gemini 专用转录模型** (`gemini-3.5-transcribe`)，互补现有的 Google Cloud STT。这降低了使用门槛（仅需 AI Studio Key），并提升了特定场景下的语音识别精度。

**预判**：下一版本发布将极大可能包含 **Discord 文档解析能力** 和 **Gemini 语音提供者** 的正式支持，同时完成 **Cron 调度器的架构统一**。

## 7. 用户反馈摘要
*   **痛点识别**: 仅有的 1 条新 Issue (#1427) 揭示了**多代理（Multi-agent）架构下的工具隔离问题**。用户 `IlyaBizyaev` 指出，当主代理生成子代理时，MCP 工具上下文未能正确传递。这表明随着 Moltis 复杂性增加，**上下文继承（Context Inheritance）** 成为新的稳定性痛点。
*   **使用场景**: 用户明确提到使用了最新版本的 Moltis，且在 Chat Session 中复现问题，说明该 Bug 发生在实际的多轮对话与子任务委派场景中。
*   **正面信号**: 核心贡献者 `clement-songis` 连续提交多个高质量的通道增强 PR（Signal 修复、Gemini STT、Discord 附件），表明团队在**丰富交互通道**方面投入巨大，用户可预期更强大的输入处理能力。

## 8. 待处理积压
虽然今日数据有限，但以下 PR 显示存在**长期开启但未合并**的代码，需维护者关注：

1.  **#1330, #1329, #1327**: 这三个 PR 由 `clement-songis` 创建于 **2026-11-25/26**，距现在已约 **1 个月**。
    *   **风险**: 尽管代码可能已准备好，但长达一个月的 Open 状态（即使近期有更新）暗示合并流程可能存在瓶颈，或需等待特定依赖（如 #1426 的 Cron 重构是否影响了某些通道初始化逻辑？需确认关联性）。
    *   **建议**: 维护者应尽快审查这些高价值通道增强 PR，尤其是 #1329（Signal 修复），以避免用户端长期处于不可用状态。

---
**数据截止日期**: 2026-12-27
**分析师注**: Moltis 目前展现出良好的工程规范（Rust 生态、模块化、代码复用），社区活动虽静默但核心开发效率稳定。重点关注 MCP 工具在子代理中的可用性修复进度。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报（2026-12-27）

## 1. 今日速览
过去 24 小时内，**CoPaw** 项目展现出强劲的开发迭代与架构优化态势。社区重点针对**长上下文/Scroll 内存管理**、**本地大模型（MLX / llama.cpp GPU）支持**以及**安全性与插件系统**进行了深度修复与功能扩充。

- **社区活跃度**：过去 24 小时更新 12 条 Issues（全为新增/活跃状态），处理 23 条 Pull Requests（11 条已合并/关闭，12 条处于待合并/评审状态）。整体开发节奏非常紧凑。
- **核心焦点**：解决大图/Base64 导致的会话上下文膨胀与压缩失效问题、防范 Bash/Skill 注入安全风险、以及推进 Desktop/Console 端的端到端体验优化。

---

## 2. 项目进展

今日共合并/关闭了 11 项重要 PR，主要涵盖安全防护、上下文压缩诊断、本地模型能力扩展及渠道优化：

- **安全防护与敏化修复**：
  - [#9498](https://github.com/agentscope-ai/QwenPaw/pull/9498) (CLOSED)：修复 CLI 脱敏漏洞。`qwenpaw env list` 输出结果现在默认对 API Key 等环境变量进行掩码处理，防止控制台与日志泄露秘钥。
  - [#5843](https://github.com/agentscope-ai/QwenPaw/pull/5843) (CLOSED)：增强 Shell 工具防护网。将 `find ... -delete` 识别为高危 Shell 命令，防止绕过 `rm` 文件删除确认机制。
- **本地模型 (Local Engine) 建设**：
  - [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) (CLOSED)：完成 llama.cpp GPU 控制与 Runtime 自动更新逻辑的基础能力落地，为本地模型全面接入 GPU 加速奠定底层支持。
- **上下文与 Scroll 压缩机制**：
  - [#9502](https://github.com/agentscope-ai/QwenPaw/pull/9502) (CLOSED)：优化 ReMe 决策模型压缩逻辑，将提问逻辑从询问“相关性”调整为询问“可丢弃性”，提升决策压缩率。
  - [#9503](https://github.com/agentscope-ai/QwenPaw/pull/9503) (CLOSED)：向日志和压缩状态中暴露 Compact 触发阈值与估算对比，解决此前压缩“无感知且难以排查”的问题。
  - [#9499](https://github.com/agentscope-ai/QwenPaw/pull/9499) (CLOSED)：针对 Continuation Summary 生成中的瞬时 Provider 报错（如 5xx、限流）增加重试，避免摘要生成静默放弃。
- **渠道与插件系统修复**：
  - [#9504](https://github.com/agentscope-ai/QwenPaw/pull/9504) (CLOSED)：飞书/Lark 渠道增加非流式响应下的 `channel.text_merge.v1` 聚合支持，减少多轮工具调用时的消息轰炸。
  - [#9497](https://github.com/agentscope-ai/QwenPaw/pull/9497) (CLOSED)：插件启动自愈机制。在容器重建或 Runtime 升级后，可自动重试修复丢失的依赖环境。

---

## 3. 社区热点

今日讨论度最高、反馈最为密集的 Issues 主要集中在**长会话性能/上下文压缩**和**多 Agent 架构落地**上：

1. **多 Agent 部署综合反馈大礼包** [#9401](https://github.com/agentscope-ai/QwenPaw/issues/9401)
   - **内容**：用户 `zsea2000` 提交了包含 21 个平台问题与 5 个文档疑问的深度长文反馈，详细指出了内联 Base64 图片无法被 `/compact` 压不动、音频处理卡死、工具结果驱逐策略失效等问题。
   - **分析**：反映出高阶企业级用户在长时间运行多 Agent 协作系统时，对内存占用和 Token 估算精细度有极高要求。
2. **决策模型压缩失效问题** [#9496](https://github.com/agentscope-ai/QwenPaw/issues/9496)
   - **内容**：用户提交测试数据指明：开启 `decision_compact_config` 后，ReMe 提问措辞导致决策模型对冗余历史输出全选 `keep`，导致有效折叠率为 0。
   - **分析**：该 Issue 促成了 PR [#9502](https://github.com/agentscope-ai/QwenPaw/pull/9502) 的快速响应与修复。
3. **MCP 连接 GitHub 仓库 503 报错** [#9410](https://github.com/agentscope-ai/QwenPaw/issues/9410)
   - **内容**：创建 MCP 服务连接 GitHub 时，频繁返回 `503 MCP client 'GitHub' is saved but not active yet`，多名社区用户表示遇到同类阻塞。

---

## 4. Bug 与稳定性

按影响范围与严重程度整理的典型 Bug 列表如下：

### 🔴 高风险 / 架构级缺陷
- **用户内联 Base64 媒体占用大量 Scroll 上下文** [#9508](https://github.com/agentscope-ai/QwenPaw/issues/9508)
  - *现象*：用户发起的 Base64 大图在整个 Turn 被驱逐前常驻内存，常导致长会话卡在 Trigger 阈值边缘。
  - *状态*：已有修复 PR [#9509](https://github.com/agentscope-ai/QwenPaw/pull/9509)（折叠已完成轮次的 User Inline Media）。
- **进程重启导致 CronJob 历史状态丢失** [#9494](https://github.com/agentscope-ai/QwenPaw/issues/9494)
  - *现象*：`CronJobState` 仅保存在内存中，服务重启后所有定时任务的历史状态均重置为“从未运行”。
  - *状态*：待处理。

### 🟡 中风险 / 交互与体验 Bug
- **移动 Web 端 (/m) 登录死循环** [#9506](https://github.com/agentscope-ai/QwenPaw/issues/9506)
  - *现象*：在移动端网页版登录成功后自动弹回“登录云账号”页面，无法正常进入应用。
- **Desktop 2.3.1.post1 向上滚动视口跳变** [#9505](https://github.com/agentscope-ai/QwenPaw/issues/9505)
  - *现象

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 开源项目动态日报 (2026-12-27)

---

### 1. 今日速览

ZeroClaw 社区在过去 24 小时内保持了**极高的开发与维护活跃度**。全天无新版本发布，但共产生 20 条 Issue 更新（关闭 8 条）与 50 条 PR 更新。

今日的核心演进方向主要聚焦于：
1. **多模型 Provider 的 Token 与 Prompt Cache 计费精准修复**（覆盖 Azure OpenAI、Bedrock、Gemini、Moonshot 等）；
2. **Web Dashboard 的交互与缓存缺陷排查**；
3. **沙盒与安全策略的纵深防御**（拓展全局路径黑名单、精细化 Cron 与 Skill 隔离）；
4. **v1.0.0 路线图推进**。

---

### 2. 项目进展

今日共有 8 项重要 Issue 被解决关闭，核心系统在安全性与底层稳定性上取得了明显推进：

* **沙盒安全策略强化**：[#12134](https://github.com/zeroclaw-labs/zeroclaw/issues/12134) 已关闭。修复了默认禁用路径（`forbidden_paths`）未覆盖 Linux 平台 WSL 挂载点（`/mnt`）以及 Windows 系统根目录（`C:\Users` 等）、UNC 路径的问题，补齐了文件工具的跨平台安全兜底。
* **预算与成本控制修复**：[#12477](https://github.com/zeroclaw-labs/zeroclaw/issues/12477) 已关闭。消除了 `cost.enforcement.mode` 配置被忽略的缺陷，防止系统在默认警告模式（`warn`）下误杀超预算轮次。
* **内存与检索优化**：[#13612](https://github.com/zeroclaw-labs/zeroclaw/issues/13612) 已关闭，修复了 SQLite 引擎忽略 `memory_recall` 单次查询 `search_mode` 覆写的问题。同时关闭了 [#12022](https://github.com/zeroclaw-labs/zeroclaw/issues/12022) (外部重排序) 和 [#4668](https://github.com/zeroclaw-labs/zeroclaw/issues/4668) (MariaDB 适配，归档至 Parking Lot)。
* **工具与 WebUI 细节修复**：修复了 `tool_search` 包含停用词导致的得分偏差 ([#13673](https://github.com/zeroclaw-labs/zeroclaw/issues/13673))，以及 Dashboard 历史会话列表中残留空会话的问题 ([#13663](https://github.com/zeroclaw-labs/zeroclaw/issues/13663))。

---

### 3. 社区热点

今日讨论度最高、引发广泛关注的 Issues 及 PRs 如下：

* **[Tracker] v1.0.0 路线图讨论**：[#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) (评论: 9)
  * **诉求分析**：社区正紧密围绕发布 v1.0.0 的目标展开讨论，重新厘清各 Release 的优先级与模块依赖关系，替代早期架构文档中的旧版本规划。
* **高风险内存数据血缘丢失漏洞**：[#10755](https://github.com/zeroclaw-labs/zeroclaw/issues/10755) (评论: 5, 风险: High)
  * **诉求分析**：在 Memory 记忆整合阶段，合并到类型化行（Typed Rows）时未能保留 Preference 的 Provenance（数据来源），可能在多源合并时造成安全与隐私属性混淆。
* **Channel 缓存前缀失效与重复填充**：[#13549](https://github.com/zeroclaw-labs/zeroclaw/issues/13549) (评论: 4)
  * **诉求分析**：Telegram/Mattermost 等 Channel 在每轮对话中重发未持久化的 `[turn-context]` 引导前缀，破坏了 LLM 后端的 Prefix-Cache 匹配机制，增加了 Context 预充成本与延迟。
* **流式客户端 300 秒硬编码超时问题**：[#10884](https://github.com/zeroclaw-labs/zeroclaw/issues/10884) (评论: 4, 优先级: P1)
  * **诉求分析**：OpenAI 兼容及 Codex Provider 的流式 HTTP 客户端将 `read_timeout` 硬编码为 300s，导致首 Token 生成耗时较长（Slow-first-token）的任务被异常打断。

---

### 4. Bug 与稳定性

今日新报告与活跃的 Bug 问题按照严重程度分类如下：

#### 严重 (S1 - 阻碍工作流)
* **WebUI SOP 步骤删除错位**：[#13722](https://github.com/zeroclaw-labs/zeroclaw/issues/13722) - 删除 SOP 中间步骤后再新增步骤，会导致行号冲突且无法保存。

#### 降级 (S2 - 影响核心体验)
* **Telegram 渠道重复消息**：[#9718](https://github.com/zeroclaw-labs/zeroclaw/issues/9718) - 模型同时返回 `tool_call` 和 `content` 时，Telegram 会分发两次消息。 *(P2 / 进行中)*
* **Piper TTS 协议不兼容**：[#13472](https://github.com/zeroclaw-labs/zeroclaw/issues/13472) - Piper 服务无法直接响应其发出的 OpenAI 格式 API 请求。
* **直接消息 (DM) 在 Reply Pacing 开启时被误忽略**：[#13632](https://github.com/zeroclaw-labs/zeroclaw/issues/13632) - 启动速率限制后，Bot 将私信误判为群组消息进行抛弃。
* **WebUI 状态同步缺陷**：[#13683](https://github.com/zeroclaw-labs/zeroclaw/issues/13683) 保存 `chat_template_kwargs` 为字符串而非 JSON 对象；[#13698](https://github.com/zeroclaw

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*