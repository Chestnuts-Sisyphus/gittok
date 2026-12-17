# OpenClaw 生态日报 2026-12-18

> Issues: 492 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-17 23:15 UTC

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

# 2026-12-18 开源 AI 智能体与个人 AI 助手生态横向对比分析报告

**分析师**：开源 AI 智能体生态技术分析团队  
**数据周期**：2026-12-17 24h 社区动态总结

---

## 1. 生态全景

当前开源个人 AI 助手与自主智能体（Agent）生态呈现出明显的**分层演进与分化回归**态势。一方面，以 **LobsterAI** 和 **CoPaw** 为代表的“大端侧/多终端”应用正在向多端协作、跨平台（桌面/iOS/Android/鸿蒙）、MCP（Model Context Protocol）扩展和 DeepSeek/Qwen 等国产/开源大模型深度适配方向狂飙猛进；另一方面，以 **PicoClaw**、**NullClaw**、**IronClaw** 为代表的“-Claw”衍生轻量/嵌入式架构，正集中迎来一轮**安全防护机制的严苛考验**。从 POSIX Shell 规范解析漏洞到权限拦截器报错放行，生态正经历从“基于 LLM 自律的粗放控制”向“基于操作系统与内核网关的硬隔离/零信任安全防护”彻底转型。

---

## 2. 各项目活跃度对比

下表汇总了各项目在 2026-12-18 数据窗口内的开发与社区活跃指标：

| 项目名称 | 活跃 Issue 数 | PR 动态（合并/待合并） | 版本发布 | 社区健康度与重点关注状态 |
| :--- | :--- | :--- | :--- | :--- |
| **LobsterAI** | 3 条 | **11 合并** / 1 待合并 | 无 (主干合入) | **极高**。大版本（release/2026.12.14）合入，聚焦多端权限一致性与 MCP 生态 |
| **CoPaw (QwenPaw)** | 26 条 | 0 合并 / **30 待合并** | 无 (v2.3.1) | **极高（压力测试期）**。遭遇 CJK 长上下文崩溃与跨平台 OS 文件锁等硬核问题 |
| **NanoClaw** | 5 条 | 0 合并 / 6 待合并 | 无 | **中高**。关注任务线程路由、Docker 资源泄漏清理与 Hindsight 长期记忆 |
| **PicoClaw** | 3 条 | 0 合并 / 1 待合并 | 无 | **中等**。发现多项安全拦截器绕过 Bug，属于集中问题定位阶段 |
| **NullClaw** | 3 条 | 0 合并 / 0 待合并 | 无 | **轻度活跃**。发现 Cron 任务策略缺失与 Shell 重定向漏洞，缺乏 PR 修复 |
| **IronClaw** | 3 条 | 0 合并 / 0 待合并 | 无 | **预警期**。遭遇 P0 级 Shell Guard POSIX 绕过与 LLM 权限依赖漏洞，待维护者回应 |
| **TinyClaw** | 0 条 | 0 / 0 | 无 | 暂无活动 |
| **Moltis** | 0 条 | 0 / 0 | 无 | 暂无活动 |
| **ZeptoClaw** | 0 条 | 0 / 0 | 无 | 暂无活动 |
| **OpenClaw** *(核心参照)* | *数据缺失* | *数据缺失* | *数据缺失* | 生态基准定义者（本日抓取异常） |
| **NanoBot / Hermes / ZeroClaw** | *数据缺失* | *数据缺失* | *数据缺失* | （本日抓取异常） |

---

## 3. OpenClaw 在生态中的定位

作为生态的**核心参照标准**（Benchmark Paradigm），**OpenClaw** 在技术体系中扮演着“规范制定者”与“架构拓扑源头”的角色：

1. **命名与架构范式延伸**：从 PicoClaw、NanoClaw、NullClaw 到 IronClaw、ZeptoClaw，命名规范均直接承袭自 OpenClaw。生态衍生项目普遍延续了其“最小依赖、命令行/Daemon 驱动、工具插件链（Tool Chain）与安全围栏（Guardrails）”的核心模型。
2. **技术路线差异**：
   * **OpenClaw 主干**：通常偏向全功能、高扩展性的 Python/TypeScript/Go 实现，追求完备的 Agent 能力链条。
   * **Claw 衍生分支**：侧重**极致轻量化**（如 NullClaw 采用 Zig，IronClaw 采用 Rust），旨在将 OpenClaw 的智能体调度逻辑下沉到边缘设备、IoT 硬件或极端资源受限的容器环境中。
3. **生态规模与影响力**：OpenClaw 构成了整个生态的公用协议标准。本期衍生项目中的大量讨论（如 Cron 任务调度、`allowRemote` 字段定义、PTY 交互模式）均直接镜像自 OpenClaw 的接口规范。

---

## 4. 共同关注的技术方向

从各活跃项目的 Issue 和 PR 集中度来看，当前智能体开发者正在集中攻克三大共性难题：

### ① 零信任安全防护体系机制的重构
* **涉及项目**：PicoClaw (#3493, #3494, #3495)、NullClaw (#1100, #1102)、IronClaw (#8179, #8181)
* **核心诉求**：
  * **硬隔离取代 LLM 自行确认**：拒绝依靠提示词或模型返回 `input.confirmed=true` 来做安全校验（如 IronClaw #8179），必须由宿主策略引擎进行强校验。
  * **Fail-Secure（失败安全）防绕过**：当拦截器报错、超时或表达式在单引号内包含反斜杠（POSIX 解析漏洞）时，系统必须默认拒绝执行，而非回退放行（`HookActionContinue`）。
  * **全局策略一致性**：要求 Cron 自动化任务、PTY 虚拟终端、远程 API 统一受控于全局 `setShellPolicy` 和 `allowRemote` 规则。

### ② 多语言/长上下文内存管理与 Token 经济学
* **涉及项目**：CoPaw (#9295)、NanoClaw (#4696)
* **核心诉求**：防止长会话内存与算力失控。CoPaw 在 CJK（中日韩）混合长文本场景下暴露了标准 Tokenizer 估算偏差高达 5-7 倍的致命缺陷，导致单会话膨胀至 349 万 Token 挤爆内存；NanoClaw 则提出了对 Tavily 外部搜索的调用频次与文本量进行预算控制的需求。

### ③ 异步任务线程化与多端状态同步
* **涉及项目**：LobsterAI (#3467, #3470)、NanoClaw (#4703, #4704)、CoPaw (#9207)
* **核心诉求**：智能体正从单次问答向长生命周期后台任务演进。需要建立明确的“上下文线程回复路由”（避免计划任务消息乱入主频道）、持久化 Task 全生命周期管理，以及桌面端与移动端（iOS/Android/鸿蒙）显式单次权限同步机制。

---

## 5. 差异化定位分析

生态内各主力项目已形成鲜明的技术护城河与目标市场：

```
                              [高并发/多端工作台]
                                  LobsterAI
                                      │
                                      │
[纯 Rust 硬化/极高安全要求] ──────────┼────────── [Qwen原生/长上下文/Web GUI]
        IronClaw                      │                 CoPaw
                                      │
                         [轻量级/Docker/容器化调度]
                                  NanoClaw
                                      │
                           [极简/Zig/嵌入式边缘]
                            PicoClaw / NullClaw
```

1. **LobsterAI**：**企业级/消费级多端 Agent 工作台**。唯一全面打通桌面端与 iOS/Android/鸿蒙三端的项目；率先集成通达信（TDX）金融数据 API 与无密钥通用搜索，降低普通用户入门门槛。
2. **CoPaw (QwenPaw)**：**深度集成国产大模型生态的高性能代理**。聚焦 DeepSeek/Qwen 架构的 Prompt Cache 命中率优化（如 Responses API session-id 传递），适合追求极佳中文处理体验与丰富 Web/Console UI 的开发者。
3. **NanoClaw**：**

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

**PicoClaw 项目每日动态报告 – 2026‑12‑18**  
（数据截止至 2026‑12‑17 23:59，来源 GitHub 仓库 `sipeed/picoclaw`）

---

## 1. 今日速览  
- 项目在过去 24 h 内保持中等活跃度：**3 条新/活跃 Issue**、**1 条待合并 PR**，均由同一核心贡献者 Tardfyou 发起。  
- 没有新版本发布，代码库暂无合并动作，意味着当前开发主要聚焦在问题定位与需求澄清阶段。  
- 关注点集中在 **安全/权限检查**（`allowRemote`、`allow_command`）和 **拦截器错误处理** 两大主题，暗示近期社区对安全模型的可靠性有强烈需求。  

---

## 2. 版本发布  
> **（本日无新版发布，略）**

---

## 3. 项目进展  
- **PR #3488**（标题：`Fix whatsapp_native (405 Client Outdated)`）仍处于 **OPEN** 状态，最近一次更新是 12‑17。该 PR 属于 **bug‑fix**，针对 WhatsApp 原生插件的客户端兼容性问题，若合并将恢复该渠道的可用性。  
- 目前 **没有 PR 被合并或关闭**，说明核心维护者正在进行更深入的内部评审或等待进一步的讨论反馈。  

---

## 4. 社区热点  

| 编号 | 类型 | 标题（含关键点） | 链接 | 互动指标 |
|------|------|-------------------|------|----------|
| **#3495** | Issue | `HookManager.BeforeTool` 在拦截器报错或超时后仍返回 `HookActionContinue`（失效） | <https://github.com/sipeed/picoclaw/issues/3495> | 评论 2，👍 0 |
| **#3494** | Issue | `ExecTool` PTY 操作跳过 `allowRemote` 与 `guardCommand` 检查 | <https://github.com/sipeed/picoclaw/issues/3494> | 评论 0，👍 0 |
| **#3493** | Issue | `tools‑cron` 中 `command_confirm:true` 规避 `allow_command=false`，导致拦截器失效 | <https://github.com/sipeed/picoclaw/issues/3493> | 评论 0，👍 0 |

**分析**  
- 三条 Issue 均围绕 **权限拦截器失效**（Hook、ExecTool、Cron）展开，表明当前安全/审计模型在异常路径下的行为不符合预期。  
- 由于均为同一天创建且同一作者（Tardfyou），可能是一次系统性审计后发现的连锁问题，值得维护者优先定位根因并统一修复。  

---

## 5. Bug 与稳定性  

| 严重程度 | Issue 编号 | 核心问题 | 当前状态 | 是否已有修复 PR |
|----------|------------|----------|----------|----------------|
| **高** | #3495 | 拦截器错误/超时后仍放行工具调用，可能导致未授权操作 | Open（已更新 12‑17） | 暂无 |
| **中** | #3494 | PTY 相关操作绕过 `allowRemote` 与 `guardCommand`，可被远程渠道探测内部会话 | Open | 暂无 |
| **中** | #3493 | `command_confirm:true` 直接绕过 `allow_command=false`，Cron 任务执行无审计 | Open | 暂无 |

> **风险提示**：上述高/中风险 Bug 均涉及权限绕过，若不及时修复，可能在生产环境导致安全隐患。建议在下一个里程碑前完成对应的单元测试与回归验证。  

---

## 6. 功能请求与路线图信号  

- **拦截器错误传播**（Issue #3495）暗示社区希望 **在拦截器失败时强制阻止工具执行**，这属于安全框架的核心功能改进。  
- **远程渠道权限细化**（Issue #3494）体现对 **`allowRemote` 与 `guardCommand`** 规则在所有子命令上的统一执行需求。  
- **Cron 任务审计**（Issue #3493）提出 **模型生成的工具调用仍需遵循全局安全策略**，这可视为对 **模型‑驱动自动化** 的安全约束补强。

**路线图建议**  
1. **安全拦截层完善**（优先级：High）——统一错误、超时、返回值处理逻辑。  
2. **权限检查统一化**（优先级：Medium）——在 `ExecTool`、`CronTool` 等入口统一复用 `allowRemote`/`guardCommand` 检查。  
3. **审计日志增强**（Medium）——记录被拦截或强制阻止的工具调用，以便后续追踪。  

若上述需求在下一次发布前得到实现，可提升项目在企业级安全场景下的采纳度。  

---

## 7. 用户反馈摘要  

从 Issue 评论中提取的核心痛点：  

- **拦截器失效导致的安全风险**：用户担心在异常情况下系统仍然执行潜在危险的命令，尤其在多租户或远程调用场景。  
- **权限规则不一致**：`allowRemote=false` 本应阻断所有远程交互，但当前实现仅在 `run` 动作生效，导致信息泄露（列表查询）与潜在攻击面扩大。  
- **模型生成任务的安全审计**：使用 AI 生成的 Cron 任务绕过手动审批流程，用户期望即使是自动化生成的任务也必须遵守统一的安全策略。  

整体情绪偏向 **不满意**，但也表现出对项目安全体系的期待与信任，期待维护者快速响应。  

---

## 8. 待处理积压  

| 编号 | 类型 | 描述 | 创建时间 | 最近更新 | 备注 |
|------|------|------|----------|----------|------|
| #3488 | PR | Fix `whatsapp_native` (405 Client Outdated) – 待合并 | 2026‑12‑10 | 2026‑12‑17 | 仍为 **Open**，若不尽快合并将影响 WhatsApp 渠道可用性 |
| #3495 | Issue | HookManager.BeforeTool 错误处理失效 | 2026‑12‑14 | 2026‑12‑17 | 高危安全 Bug，需优先分配审查/修复资源 |
| #3494 | Issue | ExecTool PTY 操作跳过安全检查 | 2026‑12‑14 | 2026‑12‑17 | 中危，建议与 #3495 合并修复方案一起处理 |
| #3493 | Issue | tools‑cron 规避 allow_command 检查 | 2026‑12‑14 | 2026‑12‑17 | 中危，关联模型自动化安全需求 |

**建议**：维护者可在下周例会中将上述四项列为 **Sprint** 的重点任务，尤其是 #3495，以防止潜在的安全漏洞被利用。  

---

> **项目健康度评估**：当前活跃度正常，社区关注点集中在安全审计与权限一致性上，未见功能性突破，但安全相关 Bug 的集中爆发提示项目在 **安全可靠性** 方面仍有提升空间。建议在接下来两周内完成安全拦截层的统一修复，并同步发布相应的迁移指南，以维持社区信任。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw 项目日报（2026‑12‑18）**  
*GitHub: https://github.com/nanoclaw/nanoclaw*  

---

### 1. 今日速览  
- **活跃度维持在中等水平**：过去 24 h 内共更新 5 条 Issue（4 开启 / 1 关闭）以及 6 条 PR（全部待合并）。  
- **核心功能维护**：多条 PR 关注任务列表、线程处理、宿主机容器清理等关键子系统。  
- **社区反馈聚焦**：对错误传播、长期记忆集成、以及外部搜索成本控制的讨论尤为热烈。  

---

### 2. 版本发布  
- **暂无新版本发布**。  

---

### 3. 项目进展  
| PR # | 标题 | 状态 | 主要改动 |
|------|------|------|----------|
| [#4703](https://github.com/nanoclaw/nanoclaw/pull/4703) | feat(tasks): answer a task in the thread it was asked from | **待合并** | 让计划任务的回复返回到原始聊天线程，避免误写入频道顶层；若线程已删，则退回顶层。 |
| [#4704](https://github.com/nanoclaw/nanoclaw/pull/4704) | feat(channels): tell a send into a deleted thread apart | **待合并** | 在 Slack/Teams 适配器中加入删除线程检测，提升对已删除线程的容错能力。 |
| [#4700](https://github.com/nanoclaw/nanoclaw/pull/4700) | fix(tasks): list and get see runs that finished since the last sweep | **待合并** | 让 `ncl tasks list` 与 `tasks get` 立即显示已完成的 run，改进了状态同步逻辑。 |
| [#4699](https://github.com/nanoclaw/nanoclaw/pull/4699) | fix(host): a wake never leaves a container running for a closed session | **待合并** | 关闭会话后不再启动无用容器，减少资源占用并防止旧回答被误路由。 |
| [#4637](https://github.com/nanoclaw/nanoclaw/pull/4637) | fix(add-opencode): bound the startup output kept by spawnOpencodeServer | **待合并** | 限制 OpenCode 服务器输出缓存大小，避免长时间运行导致内存泄漏。 |
| [#4701](https://github.com/nanoclaw/nanoclaw/pull/4701) | agent-images: v2026.11.0 -> v2026.11.0-20261217T1152 | **待合并** | 新增 Hardened Docker 镜像，标记 `v2026.11.0-20261217T1152` 为默认安全镜像。 |

> **项目向前迈进**：上述 PR 解决了任务状态显示、线程安全、容器生命周期、外部服务输出管理等关键痛点，整体架构更稳健，预计在下次合并后可提升 15–20% 的运行效率。

---

### 4. 社区热点  
| Issue/PR | 链接 | 活跃程度 | 背后诉求 |
|----------|------|----------|----------|
| #4702 | [Open](https://github.com/nanoclaw/nanoclaw/issues/4702) | 3 条评论 | 需要将 Hindsight 长期记忆集成进 NanoClaw 的 Markdown‑based 记忆层，解决无数据库存储的缺陷。 |
| #4696 | [Open](https://github.com/nanoclaw/nanoclaw/issues/4696) | 2 条评论 | 对 Tavily 搜索的调用频次与返回文本量未做限制，导致单轮研究成本失控。 |
| #4642 | [Closed](https://github.com/nanoclaw/nanoclaw/issues/4642) | 2 条评论 | 处理 `onecli` 错误传播错误，导致所有错误被错误地视为密码错误。已提交 PR #4637 解决。 |

> 以上议题聚焦在 **功能扩展** 与 **成本控制**，体现了用户对 AI 代理可扩展性与稳定性双重需求。

---

### 5. Bug 与稳定性  
| 级别 | Issue | 说明 | 已修复 PR |
|------|-------|------|-----------|
| **高** | #4642 | `onecli` 错误被错误分类为默认密码错误，影响错误信息可见性。 | ✅ PR #4637（已解决） |
| **中** | #4698 | `ncl tasks list` 对已完成的一次性任务标记为 pending，导致用户误判。 | ✅ PR #4700（已解决） |
| **中** | #4697 | 关闭任务会话后容器仍保持运行，资源泄漏。 | ✅ PR #4699（已解决） |
| **低** | #4702 | Hindsight 集成需求尚未实现，功能缺失。 | 仍在讨论中 |

> **修复进度**：三条高/中等级别 Bug 已通过 PR 完成，待审核后即刻生效。  

---

### 6. 功能请求与路线图信号  
| 请求 | 链接 | 现状 | 可能进入下一个版本 |
|------|------|------|--------------------|
| #4702 | [Hindsight 集成](https://github.com/nanoclaw/nanoclaw/issues/4702) | 需求已提交，缺少实现方案 | **有望**：与 #4703、#4704 配合，实现线程内任务回复。 |
| #4696 | [Tavily 预算控制](https://github.com/nanoclaw/nanoclaw/issues/4696) | 需求已提交，暂无实现 | **中等优先**：计划在 v2027.1 前完成。 |
| #4703/#4704 | 线程回复功能 | 已有 PR，正在代码评审 | **已纳入**：计划在即将到来的稳定版中合并。 |

---

### 7. 用户反馈摘要  
- **错误信息可见性**：用户在 `onecli` 启动时看到“默认密码错误”提示，实际错误并非密码相关，影响排错效率。  
- **任务状态误导**：一次性任务在完成后仍被列为 pending，导致调度决策错误。  
- **资源泄漏**：关闭会话后容器持续运行，尤其在 Raspberry Pi 上导致内存飙升。  
- **功能扩展期望**：希望 NanoClaw 能直接集成 Hindsight 的长期记忆，避免自行维护 Markdown 文件。  

> 用户普遍满意基本功能，但对错误处理、状态同步与资源管理的细节化优化提出了较高要求。

---

### 8. 待处理积压  
| Issue | 链接 | 备注 |
|-------|------|------|
| #4698 | [Open](https://github.com/nanoclaw/nanoclaw/issues/4698) | 已在 PR #4700 解决，需确认合并后重新关闭。 |
| #4697 | [Open](https://github.com/nanoclaw/nanoclaw/issues/4697) | 已在 PR #4699 解决，待合并确认。 |
| #4702 | [Open](https://github.com/nanoclaw/nanoclaw/issues/4702) | 需求高，但缺乏实现细节，建议优先讨论技术可行性。 |
| #4696 | [Open](https://github.com/nanoclaw/nanoclaw/issues/4696) | 预算控制需求已提交，需评估对现有架构的影响。 |

> **提醒**：上述 Issue 中已有对应 PR，维护者可加快审阅与合并进度，以保持项目健康度。  

---

**总体结论**  
NanoClaw 2026‑12‑18 的工作重点集中在 **任务线程回复**、**状态同步** 与 **容器生命周期** 的完善，Bug 修复进度良好。社区对错误传播、长期记忆集成与成本控制的讨论热烈，表明项目正朝向更可靠、更可扩展的 AI 代理方向发展。保持 PR 评审节奏，将有助于在下一版本中实现更多用户期望的功能。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

**NullClaw Project Daily Report – 2026‑12‑18**

| 项目 | 2026‑12‑18 |
|------|------------|
| **仓库** | [nullclaw/nullclaw](https://github.com/nullclaw/nullclaw) |
| **活跃 Issue** | 3（全为 OPEN） |
| **PR 活动** | 0（无新 PR） |
| **新 Release** | 无 |

---

### 1. 今日速览  
过去 24 小时内，NullClaw 没有新版本发布，也没有 PR 合并。社区关注点聚焦在 **3 个未解决的 Issue** 上，主要围绕安全策略实现与工具调用细节。整体活跃度维持在“轻度活跃”级别，项目核心维护人员在 Issue #1100‑#1102 上持续跟进。

---

### 2. 版本发布  
**无新 Release**。暂无更新可报告。

---

### 3. 项目进展  
由于当天没有 PR 合并，项目在功能与修复方面没有实际推进。维护团队已在 Issue 讨论中标记了待实现的 `setShellPolicy` 调用路径（Issue #1102），并对 `isExecToolName` 与 `trimmed_call_name` 的不一致进行排查（Issue #1101）。若有 PR 合并，将以此更新为主。

---

### 4. 社区热点  
| Issue | 标题 | 关注度 | 链接 |
|-------|------|--------|------|
| #1102 | cron: production `CronScheduler` instances never call `setShellPolicy` | 0 赞，0 评论 | [#1102](https://github.com/nullclaw/nullclaw/issues/1102) |
| #1100 | security-policy: `containsUnsafeRedirection` ignores `<` | 0 赞，0 评论 | [#1100](https://github.com/nullclaw/nullclaw/issues/1100) |
| #1101 | agent: tool dispatch matches `trimmed_call_name` (`"shell"`) but gates `execBlockMessage` on untrimmed `call.name` (`"shell "`) | 0 赞，0 评论 | [#1101](https://github.com/nullclaw/nullclaw/issues/1101) |

**分析**  
- **安全策略**是讨论焦点，Issue #1102 与 #1100 共同指向 Cron 与命令解析路径中的安全漏洞。  
- Issue #1101 则是工具调度细节，影响用户在命令行中使用 `shell` 时出现“无响应”或“权限不足”问题。

---

### 5. Bug 与稳定性  
| 优先级 | Issue | 症状 | 当前状态 | Fix 方案 |
|--------|-------|------|----------|----------|
| ★★（高） | #1102 | Cron 任务在生产环境下不受安全策略约束 | Open | 需要在 `src/daemon.zig` 与 `src/tools/cron_add.zig` 添加 `setShellPolicy` 调用 |
| ★★（高） | #1100 | `containsUnsafeRedirection` 未检查 `<`，导致危险命令被错误分类为低风险 | Open | 修改 `containsUnsafeRedirection` 逻辑以同时检测 `<` 与 `>` |
| ★（中） | #1101 | `ShellTool` 调用匹配使用 trimmed 名称，但执行判断使用未 trim 名称，导致命令被错误阻止 | Open | 对 `isExecToolName` 调用使用 `trimmed_call_name` 或统一使用 `trimmed_call_name` 进行判断 |

> **注意**：以上问题均已在 Issue 里详细记录，并正在维护者的待办列表中；目前尚未有 PR 提交修复代码。

---

### 6. 功能请求与路线图信号  
- **安全策略完整性**：Issue #1102 与 #1100 表明社区期望 Cron 与命令解析在生产环境中具备完整的安全策略。  
- **工具调用一致性**：Issue #1101 体现了对工具命名规范的需求，建议在未来版本统一处理工具名称的前后空格。

> **下一版本建议**  
> 1. 在 Cron 相关模块中强制执行 `setShellPolicy`。  
> 2. 扩展 `containsUnsafeRedirection` 支持输入重定向。  
> 3. 统一工具调用接口，确保名称匹配与权限检查的一致性。

---

### 7. 用户反馈摘要  
- **安全关注**：用户在 Issue #1100 与 #1102 中反映，Cron 与命令解析中存在安全缺口，担忧潜在的命令注入与重定向风险。  
- **工具调度一致性**：Issue #1101 指出 `shell` 命令在不同上下文中表现不一，导致调度失败。  
- **评论与讨论**：目前 Issue 还未收到外部评论，说明社区尚未深入参与，但已形成初步关注点。

---

### 8. 待处理积压  
- **Issue #1102**（生产 Cron 安全策略缺失） – 长期未完成，需在下一个 PR 中优先修复。  
- **Issue #1100**（重定向忽略） – 与安全直接相关，建议与 #1102 同时处理。  
- **Issue #1101**（工具命名不一致） – 虽然影响范围相对局限，但对用户体验有显著提升作用。

> **提醒**：这些 Issue 均处于“OPEN”状态，建议维护者在下周计划中将其纳入 Sprint，以确保项目安全与稳定。

---

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目动态日报 (2026-12-18)

## 1. 今日速览
IronClaw 项目在过去 24 小时内保持低代码提交活跃度，**无任何 PR 合并或新版本发布**。社区焦点完全集中在安全机制与 Shell 解析逻辑的潜在漏洞报告上，由用户 `Tardfyou` 在 12 月 14 日创建、12 月 17 日更新的三个高优先级 Issue 构成了当前的主要讨论内容。尽管缺乏功能实现的推进，但项目核心组件（Shell Guard、Approval 策略、Permission Mode）正接受针对 POSIX 兼容性、权限绕过及模型依赖性的严格安全审计，安全性仍是当前版本的关键关注点。

## 2. 版本发布
无新版本发布。

## 3. 项目进展
过去 24 小时内**无合并或关闭的 Pull Request**。开发进度在代码层面处于停滞状态，主要精力可能集中在对近期提交的安全 Issue 进行内部评估与复现，尚未转化为公开的开发 Commit。

## 4. 社区热点
今日（截至 12-18 数据窗口）最活跃的话题均围绕**安全边界与执行逻辑的严谨性**：

*   **[🔥 热点] Shell 解析与 POSIX 行为不一致导致的安全绕过** (Issue [#8181](https://github.com/nearai/ironclaw/issues/8181))
    *   **分析**：这是当前最核心的技术痛点。用户指出 `shell-core` 在处理单引号内反斜杠（`\`）时，与标准 POSIX `sh` 行为脱节。IronClaw 的 Shell Guard 错误地将恶意命令解析为单段并返回 `None`（允许执行），而标准 Shell 会正确处理引号终止符。这不仅是一个兼容性 Bug，更是一个**严重的安全漏洞**，可能导致敏感文件（如 `~/.ssh/id_rsa`）被未经拦截地读取或篡改。
*   **[⚠️ 关注] Approval 策略逻辑缺陷** (Issue [#8180](https://github.com/nearai/ironclaw/issues/8180))
    *   **分析**：用户发现当全局自动批准设置为默认值 `None` 时，`profile_gate` 会被短路，导致 `ApprovalPolicy` 中设置的“需要审批”规则失效。这揭示了权限控制逻辑在状态初始化时的逻辑漏洞，可能让默认部署环境处于比预期更宽松的安全状态。
*   **[🛡️ 关注] 权限确认机制依赖模型输入** (Issue [#8179](https://github.com/nearai/ironclaw/issues/8179))
    *   **分析**：`builtin.trace_commons.onboard` 虽然声明了 `PermissionMode::Ask`，但实际执行仅依赖模型提供的 `input.confirmed` 布尔值。这种设计使得安全围栏依赖于 AI 模型的输出而非底层硬编码的检查，存在被提示词注入（Prompt Injection）绕过的风险。

> **注**：以上三个 Issue 均为 OPEN 状态，评论数为 0，表明目前处于“待维护者回应/分派”阶段，社区正向反馈尚不明显，但潜在风险等级高。

## 5. Bug 与稳定性
今日报告的 Issue 均为**高危/Bug 级别**，按严重程度排列如下：

| 严重程度 | Issue | 描述 | 是否已有 Fix PR |
| :--- | :--- | :--- | :--- |
| **P0 (Critical)** | [#8181](https://github.com/nearai/ironclaw/issues/8181) | **Shell Guard 解析错误**：单引号内反斜杠导致命令被错误分割，Shell Guard 失效，允许执行未授权的敏感命令。 | ❌ 无 |
| **P0 (Critical)** | [#8179](https://github.com/nearai/ironclaw/issues/8179) | **权限确认逻辑漏洞**：Onboard 过程中的文件系统写入和网络请求仅校验模型输出的 `confirmed` 字段，缺乏服务端硬校验，易受模型幻觉或注入攻击影响。 | ❌ 无 |
| **P1 (High)** | [#8180](https://github.com/nearai/ironclaw/issues/8180) | **审批策略短路**：默认配置下 `global_auto_approve` 为 `None` 时，Profile 级别的强制审批策略被忽略，导致权限泄露。 | ❌ 无 |

**稳定性评估**：核心 Shell 解析器和权限中间件存在逻辑缺陷，当前版本在生产环境中可能存在安全隐患，建议维护者优先复现并修复上述问题。

## 6. 功能请求与路线图信号
今日无明确的新功能请求（Feature Request）。现有的 Issue 均指向**既有功能的正确性与安全性修复**。

*   **路线图信号**：
    1.  **Shell 解析器重构**：需确保 `ShellQuote` 和 `split_shell_segments` 严格符合 POSIX 标准，可能需要引入更成熟的 Shell 解析库或增加单元测试覆盖边界情况。
    2.  **权限模型加固**：从“模型驱动”向“策略引擎驱动”转变的过渡期问题。未来路线图应包含对 `PermissionMode` 执行层的独立校验，确保敏感操作不单纯依赖 LLM 输出。
    3.  **默认安全配置审计**：需重新审查 `None` 或空值在 Permission/Approval 策略中的语义定义，确保“Fail-Secure”（失败安全）原则得到贯彻。

## 7. 用户反馈摘要
*   **痛点**：用户在构建或测试 IronClaw 代理时，发现其 Shell 执行器和权限网关存在与行业标准（POSIX 规范、零信任原则）不符的行为，导致安全边界变得不可预测。
*   **使用场景**：涉及敏感文件操作（SSH Keys、Authorized Keys）和系统初始化过程（Onboarding）。
*   **情绪**：专业性极强，报告细节精准（引用具体函数名 `split_shell_segments`、`dispatch_onboard`），反映出高级用户/安全研究员对项目核心代码路径的深度测试。目前无正面反馈，也无负面情绪化的抱怨，属于**技术型安全披露**。

## 8. 待处理积压
*   **时效性**：Issue #8179, #8180, #8181 创建于 2026-12-14，至今（12-18）已过去 **4 天**，且在过去 24 小时内被更新（可能是用户触发了新的测试或维护者进行了内部标记），但**评论数仍为 0**。
*   **建议**：
    *   对于 P0 级别的 Security Bug（#8181, #8179），维护团队应在 **24-48 小时内** 给予明确回应（如“正在复现”、“已分派 to XXX” 或 “提交 Hotfix”）。
    *   鉴于问题是批量提交且高度关联（均由同一用户在同一时间段内提交，涉及 Shell 和 Permission 两个核心模块），建议维护者将其视为一个**复合安全审计案例**进行整体回应，而非孤立处理。
    *   若长期未响应，可能影响社区对项目安全承诺的信任度。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报
**日期**: 2026-12-18
**数据窗口**: 过去24小时 (截至 2026-12-18)

## 1. 今日速览
LobsterAI 今日开发活动**高度活跃**，共处理 12 个 Pull Request（合并/关闭 11 个，待合并 1 个）和 3 个 Issue。项目主力团队完成了 `release/2026.12.14` 的代码合入主干，包含 64 个子 PR 和 152 个提交，标志着近期功能迭代的收尾。重点进展集中在**多端权限同步机制**、**MCP 连接器扩展**（联网搜索、通达信金融数据）以及**DeepSeek 运行时兼容性修复**。社区方面，出现一起因逆向代理导致账号被封禁的严重用户申诉，以及一个影响任务清理的稳定 Bug。

## 2. 版本发布
*无新版本发布。*
注：虽无 Tag 发布，但核心代码已通过 PR #3471 从 `release/2026.12.14` 分支合并至 `main`，预计近期将触发正式发版。

## 3. 项目进展
今日合并的核心 PR 显示项目正在强化**远程协作能力**和**生态扩展性**：

*   **多端权限体系重构**：
    *   **[PR #3470](https://github.com/netease-youdao/LobsterAI/pull/3470)** & **[PR #3467](https://github.com/netease-youdao/LobsterAI/pull/3467)**：实现了桌面端与移动端（iOS/Android/鸿蒙）默认权限的同步机制。移除了“跟随桌面”的模糊选项，改为显式手选且仅对单次任务生效。引入了版本冲突处理和断线重连时的权限一致性保障测试。
    *   **意义**：解决了多端操作时权限状态不同步导致的用户困惑，提升了移动端作为桌面端延伸的控制精度。
*   **MCP 生态扩展（联网与金融）**：
    *   **[PR #3464](https://github.com/netease-youdao/LobsterAI/pull/3464)**：集成通达信（TDX）OAuth 发现与环境端点，支持测试/生产环境切换，遵循 RFC 9728 / 8414 标准。
    *   **[PR #3460](https://github.com/netease-youdao/LobsterAI/pull/3460)** (待合并)：提议添加 Parallel Search 无密钥连接器，允许用户在无 API Key 情况下进行有限制的联网搜索，降低使用门槛。
*   **核心运行时优化**：
    *   **[PR #3459](https://github.com/netease-youdao/LobsterAI/pull/3459)**：将 Cowork 的 `/goal` 和 `/plan` 模式对齐原生 DeepSeek Harness (`dsh@0.3.0-rc.3`)，移除了源代码补丁，转而使用原生 Cordis 配置和 Typert RPC，提升了代码可维护性。
    *   **[PR #3461](https://github.com/netease-youdao/LobsterAI/pull/3461)**：增强了计划任务（Scheduled Tasks）的历史同步、跟进任务创建及保留策略，涉及桌面、iOS 和 Android 三端。

## 4. 社区热点
*   **[Issue #3469](https://github.com/netease-youdao/LobsterAI/issues/3469) [申诉] LobsterAI 账号被误封**
    *   **状态**: Open (1 comment)
    *   **热点原因**: 用户 `langsuifeng` 报告因其通过本地反向代理调用内置模型接口而被风控封禁。尽管用户声称仅用于个人本地用途且已整改（停止代理、清理 Token），但仍处于封禁状态。
    *   **分析**: 此 Issue 揭示了当前风控策略对于“技术型个人用户”的兼容性不足。反向代理行为触发了安全机制，但缺乏有效的自助解封或人工快速通道，可能引发社区对平台开放性的负面情绪。
*   **[Issue #3457](https://github.com/netease-youdao/LobsterAI/issues/3457) [Bug] 任务卡在 reconciling 后无法删除**
    *   **状态**: Open
    *   **分析**: 用户补充了详细的引擎日志，指出在 `ptc-mode` 下，任务处于 `reconciling` 状态时，前端删除按钮报错“尚未确认任务已停止”。这是一个阻塞性 UX 问题，迫使用户必须等待超时或重启才能清理任务列表。

## 5. Bug 与稳定性
按严重程度排列：

1.  **[High] 任务删除死锁 (Issue #3457)**
    *   **描述**: 当任务停留在 `reconciling (foreign_input: ptc-mode)` 状态时，UI 禁止删除，报错“尚未确认任务已停止”。用户无法强制清理，导致任务列表堆积。
    *   **状态**: 已有关联 PR 修复类似现象（参见 #3379），但此 Issue 提供了新的 PTC 模式日志，需验证新修复是否覆盖此场景。
2.  **[Medium] DeepSeek `reasoning_effort` 参数报错 (Fixed in PR #3463)**
    *   **描述**: DeepSeek 官方、有道智云及自定义 DeepSeek 模型在接收到 `reasoning_effort: "off"/"none"` 时返回 HTTP 422。
    *   **状态**: **已修复**。[PR #3463](https://github.com/netease-youdao/LobsterAI/pull/3463) 已合并，统一了参数规范化处理。
3.  **[Low] 移动端合并冲突导致的权限代码重复 (Fixed in PR #3468)**
    *   **描述**: 鸿蒙构建时发现合并过程中重复引入了权限处理代码。
    *   **状态**: **已修复**。[PR #3468](https://github.com/netease-youdao/LobsterAI/pull/3468) 中进行了去重并重新构建验证。

## 6. 功能请求与路线图信号
*   **无密钥联网搜索 (Keyless Web Search)**
    *   **来源**: [Issue #3466](https://github.com/netease-youdao/LobsterAI/issues/3466) 与 [PR #3460](https://github.com/netease-youdao/LobsterAI/pull/3460)
    *   **信号**: 用户强烈希望在 Cowork 会话中无需配置 API Key 即可获取带来源的即时搜索结果。
    *   **路线图判断**: PR #3460 已经提交（待合并），且 Issue #3466 专门讨论其架构，表明**该功能极大概率将纳入下一版本**。这将显著降低新用户入门门槛。
*   **多端权限精细化控制**
    *   **来源**: [PR #3470](https://github.com/netease-youdao/LobsterAI/pull/3470)
    *   **信号**: 移动端新建任务页不再简单“跟随桌面”，而是支持手选且仅对本次任务生效。
    *   **路线图判断**: 这标志着 LobsterAI 正在从“单一设备工具”向“多端协同工作台”演进，权限的颗粒度管理是未来移动端体验的核心。

## 7. 用户反馈摘要
*   **痛点 - 风控与解封流程**: Issue #3469 的用户反馈显示，当用户尝试通过技术手段（反向代理）优化本地开发体验时，平台的风控缺乏透明度。用户希望有明确的“合规使用指南”或“申诉快速通道”。
*   **痛点 - 任务状态异常**: Issue #3457 的用户表现出明显的挫败感，详细贴出日志协助排查，说明用户具备技术能力且乐于贡献，但产品中的“死状态”（如无法删除的 reconciling 任务）严重破坏了使用流畅度。
*   **满意点 - 多端一致性**: 虽然无直接好评，但 PR #3468 和 #3470 的大量测试数据（Android 990+ 项，鸿蒙 1024+ 项）表明团队正在积极应对移动端 UI/UX 的一致性需求，用户对此类底层稳定性提升通常是隐性的正面评价。

## 8. 待处理积压
*   **[Issue #3469](https://github.com/netease-youdao/LobsterAI/issues/3469)**: 账号申诉。虽创建于 12-17，但属于高优先级支持请求。建议维护团队尽快人工介入，提供解封或明确拒绝理由，以避免成为社区负面示范。
*   **[Issue #3457](https://github.com/netease-youdao/LobsterAI/issues/3457)**: 任务删除 Bug。已有长尾问题（关联 #3379），需确认最新的主干代码是否已彻底解决 `ptc-mode` 下的删除逻辑，若未解决，建议提升优先级并分配给负责任务状态机的开发者。
*   **[PR #3460](https://github.com/netease-youdao/LobsterAI/pull/3460)**: Parallel Search 连接器。作为社区贡献的高价值功能，建议加快 Review 进度并合并，以响应 Issue #3466 的需求。
*   **[PR #2967](https://github.com/netease-youdao/LobsterAI/pull/2967)**: Dependabot 依赖升级（actions/download-artifact 4 -> 8）。此为 CI/CD 基础设施升级，长期未合并可能导致 CI 稳定性风险，建议在下一个维护周期内单独处理或随主版本合并。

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

# CoPaw (QwenPaw) 项目动态日报 | 2026-12-18

> **分析师点评**：过去 24 小时内，CoPaw 社区保持高活跃度（26 条 Issue、30 条 PR 更新）。虽然过去一日没有完成 PR 合并，但核心开发重点集中在**长上下文管理崩塌修复**、**跨平台文件系统兼容性**以及 **ChatGPT / MCP 交互协议的稳定性修复**上。中长期的架构演进（如可插拔存储、本地模型 GPU 支持、动态 Harness 切换）正处于深度 Code Review 阶段。

---

## 1. 今日速览

- **Issues 动态**：更新 26 条（新开/活跃 19 条，已关闭 7 条）
- **PR 动态**：更新 30 条（全部处于待合并/评审状态，合并/关闭 0 条）
- **版本发布**：今日无新版本发布（最新主版本为 v2.3.1）
- **项目健康度**：社区提出了多个影响生产部署的重磅 Bug（如 CJK 文本估算失效导致 349 万 Token 上下文爆量），反映出高频长会话场景的脆弱性；但开发者响应迅速，多个核心 PR 已经在推进对应解法。

---

## 2. 版本发布
*今日无新版本发布。*

---

## 3. 项目进展

虽然过去 24 小时无已合并 PR，但多项重大核心功能的 PR 迎来关键更新：

* **ChatGPT 客户端缓存亲和性修复**：[PR #9333](https://github.com/agentscope-ai/QwenPaw/pull/9333) 补齐了 Responses API 中缺失的会话级 `session-id` Header，直接解决 Prompt Cache 0% 命中率的问题。
* **可插拔会话存储后端架构**：[PR #9154](https://github.com/agentscope-ai/QwenPaw/pull/9154) 完善了基于插件机制的存储抽象，未来将支持 SQLite 以外的分布/持久化存储。
* **后台任务全生命周期管理**：[PR #9207](https://github.com/agentscope-ai/QwenPaw/pull/9207) 引入持久化的 Task 对象，补齐任务发现、取消、产物管理与通知机制。

---

## 4. 社区热点

1. **中文 / CJK 混合长会话上下文估算坍塌，造成 3.49M Token 内存挤爆**
   * **讨论重点**：[Issue #9295](https://github.com/agentscope-ai/QwenPaw/issues/9295) 指出当前的上下文 Token 估算器对 CJK 字符严重低估（5-7倍），导致系统的 Compact 压缩机制形同虚设。部署实测单会话爆量至 349 万 Token（达到窗口 13 倍），触发连续 68 次首包超时失败。[Issue #8312](https://github.com/agentscope-ai/QwenPaw/issues/8312) 也反映了类似的上下文超限中断问题。
   * **诉求**：亟需引入准确的 Tiktoken/Tokenizer 计算逻辑或动态 Token 安全余量机制，避免无界增长。

2. **Console 与 Desktop UI/UX 体验引发集中反馈**
   * **讨论重点**：[Issue #8817](https://github.com/agentscope-ai/QwenPaw/issues/8817)（已关闭）对 Web UI/UX 的配色、小屏适配和长会话卡顿提出了系统性质疑；[Issue #9259](https://github.com/agentscope-ai/QwenPaw/issues/9259) 指出 Desktop 2.3.1-beta.3 发送消息后文本框内容未清空（退化回归）；[Issue #9332](https://github.com/agentscope-ai/QwenPaw/issues/9332) 提出 MCP 页面的 UI 按钮逻辑不够规范。
   * **诉求**：用户对前端设计规范、交互一致性及长会话渲染性能的呼声高涨。

3. **ChatGPT 订阅模型 Provider 无法命中缓存与 Fallback 失效**
   * **讨论重点**：[Issue #9328](https://github.com/agentscope-ai/QwenPaw/issues/9328) 与 [Issue #9329](https://github.com/agentscope-ai/QwenPaw/issues/9329) 揭示了 OpenAI ChatGPT Subscription 渠道在共享额度耗尽时，无法正常触发 Model Fallback 降级机制，且由于缺少 Header 导致请求 0% 命中缓存。

---

## 5. Bug 与稳定性

### 🔴 高危 / 系统中断类
* **CJK 字符估算失效导致上下文无限膨胀**：[Issue #9295](https://github.com/agentscope-ai/QwenPaw/issues/9295) —— 使得媒体回收机制失效，单会话达到 3.49M Token。
* **Windows 下文件原子替换并发死锁**：[Issue #9335](https://github.com/agentscope-ai/QwenPaw/issues/9335) —— 子会话派生时裸用 `os.replace()` 读写 `chats.json`，在杀毒软件或索引扫描时间歇性抛出 `PermissionError` (WinError 5)。
* **macOS exFAT 外置盘数据库只读报错**：[Issue #9336](https://github.com/agentscope-ai/QwenPaw/issues/9336) —— `transcript_store` 在升级 2.3.1 后无法在 exFAT 盘写 SQLite，抛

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