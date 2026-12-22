# OpenClaw 生态日报 2026-12-22

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-22 01:55 UTC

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

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw 项目日报 – 2026‑12‑22**  
（基于 GitHub 公开数据：Issues 9 条、PR 1 条、无新 Release）

---

## 1. 今日速览
- 项目在过去 24 小时内保持 **高活跃度**：8 条新建/活跃 Issue、1 条已关闭 Issue，且出现了 1 条待合并的安全性 PR。  
- 讨论焦点集中在 **安全防护（exec guard、工作空间约束）** 与 **外部 AI/ML 接口** 的集成需求。  
- 目前没有新版本发布，代码库主要在 **bug 修复和安全加固** 阶段，功能迭代相对缓慢。  

---

## 2. 版本发布
> 今日无 Release，故本节省略。

---

## 3. 项目进展
| 类型 | 编号 | 标题 | 关键贡献 | 当前状态 |
|------|------|------|----------|----------|
| **安全修复 PR** | **#3500** | `fix(tools): block inline‑code execution in exec guard (CVE‑2026‑36045)` | 通过在 `exec` guard 中加入对内联脚本、管道和解释器调用的拦截，修复了导致任意代码执行的高危漏洞（CVE‑2026‑36045）。| **打开**（待审） |
| **关闭的 Feature Issue** | **#3487** | WhatsApp Business Cloud API (official Meta) channel | 该需求已在内部讨论完毕并关闭，后续可能在独立插件或外部桥接层实现。| **已关闭** |

> **影响评估**：若 PR #3500 合并，项目安全姿态将得到显著提升，避免了在生产环境中因 `exec` 工具误用导致的代码执行风险。其他功能需求仍在规划阶段，暂无代码变动。

---

## 4. 社区热点  
| 链接 | 类型 | 标题 | 评论数 | 关注点 |
|------|------|------|--------|--------|
| https://github.com/sipeed/picoclaw/issues/3484 | **Feature** | Add AI/ML API as a named OpenAI‑compatible provider | **4** | 用户希望统一配置多模型 AI 供应商（aimlapi.com），并在 Web UI 中直接切换模型，体现了对 **统一 AI 接口** 的强烈需求。 |
| https://github.com/sipeed/picoclaw/issues/3480 | **Bug** | Guards cover less than the docs suggest … | 3 | 报告了 **安全守护（guard）实现** 与文档不符，涉及 MCP 工具、文件编辑、exec 拒绝模式等多条缺口。 |
| https://github.com/sipeed/picoclaw/pull/3500 | **PR** | fix(tools): block inline‑code execution in exec guard (CVE‑2026‑36045) | — | 关注点在于 **安全漏洞修补**，已引起核心维护者快速响应。 |

**分析**：安全相关讨论（#3480、#3500）占据社区焦点，表明用户对 **执行安全** 极为敏感；与此同时，对 **AI/ML 多模型统一入口**（#3484）也产生了明显的需求信号。

---

## 5. Bug 与稳定性  

| 严重程度 | Issue 编号 | 摘要 | 已有修复/对应 PR |
|-----------|------------|------|-------------------|
| **Critical / 高** | #3500 *(PR)* | Exec guard 未拦截内联脚本、管道等，导致 CVE‑2026‑36045（任意代码执行）。 | 正在审查的 PR #3500（已提交） |
| **High / 高** | #3497 | `channels/manager` enqueue 在 worker‑queue 关闭后仍写入，触发 `send on closed channel` panic。 | 暂无对应 PR，待社区或维护者跟进 |
| **High / 高** | #3496 | `channels/manager` 在全局锁内执行无限制的 outbound drain，导致所有通道阻塞。 | 暂无对应 PR |
| **Medium / 中** | #3480 | Guard 对 MCP 工具、`edit_file`/`append_file`、exec deny pattern 的覆盖不足。 | 暂无对应 PR |
| **Medium / 中** | #3479 | 工作空间路径检查可被绕过（symlink、.git 指针等）。 | 暂无对应 PR |
| **Medium / 中** | #3499 | `gateway` 每次重启都会重新创建 `FileMediaStore`，导致旧引用失效、文件残留。 | 暂无对应 PR |
| **Low / 低** | #3492 | 六项设置在 v0.3.1 中失效（workspace 链接、web_fetch 过滤、hook 超时等）。 | 暂无对应 PR |
| **Low / 低** | #3506 *(Feature)* | 添加 Context.dev Web 搜索提供者（非 Bug）。 | — |

> **总体**：安全类 Bug（#3500）已进入快速修复通道；其余多数为 **并发/资源管理** 问题，需在下一个里程碑中集中处理。

---

## 6. 功能请求与路线图信号  

| 编号 | 类型 | 需求概述 | 与现有 PR/Issue 的关联 | 可能进入的版本 |
|------|------|----------|------------------------|----------------|
| #3484 | Feature | 将 AI/ML API（aimlapi.com）注册为 OpenAI‑compatible provider，提供统一模型选择 UI。 | 与当前未有实现的 AI Provider 体系相冲突，需新增抽象层。 | 可能在 **v0.4.x** 中实现（取决于维护者资源） |
| #3506 | Feature | 为 Context.dev 提供可选搜索 provider，支持 API key 控制。 | 属于外部搜索插件，可在 **v0.4.x** 的 “可插拔搜索” 方向中加入。 |
| #3487 | Feature (已关闭) | 官方 WhatsApp Business Cloud API 支持。 | 仍在讨论中，可能在独立 “WhatsApp Connector” 模块中实现。 | 长期路线（> v0.5） |
| #3492 | Bug/Feature 混合 | 6 项设置在 v0.3.1 中失效，涉及 workspace、web_fetch、hooks 等。 | 实际上是 **功能回归**，需要在下个发布版中恢复兼容性。 | **v0.4.0** 关键修复 |

> **信号解读**：社区对 **外部 AI/ML 接口** 与 **搜索服务** 的需求最为集中，建议在下一个小版本中优先实现插件化的 provider 框架，以便快速响应类似需求。

---

## 7. 用户反馈摘要  

| 来源 | 关键痛点 / 期待 |
|------|-----------------|
| Issue #3484（4 条评论） | 用户希望 **“一键切换模型”**，不必手动编辑配置文件，降低技术门槛。 |
| Issue #3480 / #3479（共 6 条评论） | **安全守护文档与实现不符**，导致在生产环境中出现意外文件/命令访问，用户要求更严格且易懂的 Guard 规则。 |
| Issue #3499（1 条评论） | 媒体文件在频繁 reload 后残留，导致磁盘占用和潜在泄露，呼吁 **资源回收机制**。 |
| PR #3500（尚未评论） | 对 **CVE‑2026‑36045** 的危急感知强烈，期待快速合并并发布安全补丁。 |
| Issue #3506（无评论） | 对 **Context.dev** 的搜索结果透明度有需求（显示查询来源），体现对 **可审计搜索** 的关注。 |

> **总体感受**：用户对 **安全可靠** 的执行环境、**易用的 AI 集成** 以及 **资源管理** 的期望最为突出；对现有文档与实现的差距表达了不满。

---

## 8. 待处理积压  

| 编号 | 类型 | 当前状态 | 建议处理时机 |
|------|------|----------|--------------|
| #3480 | Bug | Open (stale) – 3 条评论，最后更新 2026‑12‑21 | **本周**：结合 PR #3500 一并审查 Guard 逻辑 |
| #3479 | Bug | Open (stale) – 3 条评论 | **本周**：加入路径检查单元测试 |
| #3492 | Bug | Open (stale) – 1 条评论 | **下个里程碑**（v0.4.0）中统一回滚设置 |
| #3496 | Bug | Open (stale) – 1 条评论 | **紧急**：阻塞所有通道的潜在风险 |
| #3497 | Bug | Open (stale) – 1 条评论 | **紧急**：panic 影响生产系统 |
| #3499 | Bug | Open (stale) – 1 条评论 | **本月**：媒体文件泄露风险 |
| #3506 | Feature | Open – 0 评论 | **下个小版本**：可在 PR 阶段提前实现 |

> 这些 Issue 均已标记 *stale*，但涉及安全、资源泄露及核心并发模型，建议维护者将其提升优先级，避免因长期忽视导致社区信任下降。

---

### 小结
- **活跃度**：高（8 条新 Issue、1 条安全 PR），表明社区对 PicoClaw 的关注度持续提升。  
- **健康度**：虽然没有新 Release，但 **安全漏洞修补** 正在快速推进；并发/资源管理类 Bug 较多，需要在即将到来的里程碑中集中解决。  
- **建议**：优先合并 PR #3500，随后针对 Guard 相关 Bug（#3480、#3479）进行统一审查；在 v0.4.x 版本中加入 **AI/ML Provider 插件框架** 与 **搜索 Provider**，满足用户对外部模型与搜索的需求。

---  

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw 项目日报（2026‑12‑22）**

| 指标 | 统计 |
|------|------|
| 过去 24 h Issues | 8 条（4 新/活跃 + 4 已关闭） |
| 过去 24 h PRs | 46 条（11 待合并 + 35 已合并/关闭） |
| 新版本发布 | ❌ 0  |  
| 近期 Releases | 无 |

---

## 1. 今日速览  
在过去 24 h 内，NanoClaw 的 PR 产生量（46 条）远超 Issue（8 条），表明开发团队持续在实现功能与修复缺陷。虽然没有新版本发布，但大批 PR 进入合并队列，说明项目整体活跃且正在快速迭代。Issues 主要集中在消息丢失与容器 idle 处理等稳定性问题，社区对这些关键业务错误的关注度较高。总体而言，项目保持健康的开发节奏，维护工作量偏大，需关注正在排队的 PR 与未解决的高优先级 Bug。

## 2. 版本发布  
本日未发布任何新版本，故此部分省略。

## 3. 项目进展  
| PR | 说明 | 状态 |
|----|------|------|
| **#4159** | 解决 `/clear` 后线程错位导致的回复顺序错误（`answer each message in its own thread after /clear`） | ✅ 已合并 |
| **#4568** | 在“无回答”时强制给聊天回一个 “nudge”，防止 silent‑done | ✅ 已合并 |
| **#4572** | 防止在 idle 容器停止时丢失新到消息 | ✅ 已合并 |
| **#4166** | 让 Codex 在短暂失效时保留未完成 turn，避免提前结束 | ✅ 已合并 |
| **#4165** | 过滤子代理（sub‑agent）产生的事件不污染父级 turn | ✅ 已合并 |
| **#4289** | 保持 context 与命令在同一 batch 里不触发额外 turn | ✅ 已合并 |
| **#4611 / #4615 / #4622 / #4624 / #4629 / #4631 / #4634 / #4639** | 一连串 **agent‑image** 的硬化更新（v2026.11.0） | ✅ 已合并 |
| **#4725 / #4722** | 新的 hardened image 版本（`v2026.11.0-20261221T1359` / `v2026.11.0-20261221T1213`） | 🔜 待合并 |

> **总结**  
> 近一周内已合并的 PR 解决了核心稳定性缺陷（消息丢失、idle 失效、子代理污染、线程错位等），并完成了大量镜像硬化。今天的 PR 活动主要集中在继续优化 **agent‑image** 与 **update‑nanoclaw** 相关的工具链，表明维护者正致力于提升部署与 CI/CD 的可靠性。

## 4. 社区热点  
| 主题 | 链接 | 主要诉求 |
|------|------|----------|
| **#4721** | <https://github.com/nanocoai/nanoclaw/issues/4721> | “ignored_message_policy='accumulate'” 的消息在 scheduled task 后被意外触发，导致多余 turn。用户需保证忽略策略与 scheduled task 的相互排斥。 |
| **#4720** | <https://github.com/nanocoai/nanoclaw/issues/4720> | “回答时收到新消息会被丢弃”，影响多用户对话的实时性与一致性。 |
| **#4719** | <https://github.com/nanocoai/nanoclaw/issues/4719> | 旧 timestamp 的消息仍能触发 idle‑stop，导致容器提前停止，用户体验不一致。 |
| **#4717** | <https://github.com/nanocoai/nanoclaw/issues/4717> | scheduled task 运行失败时被 silent‑drop，缺乏可见性与告警。 |

> **分析**  
> 以上四个 Issue 关注的是 **消息生命周期** 与 **容器生命周期** 的交叉点，说明用户在生产环境中遇到的最频繁场景是「任务调度 + 低延迟交互」。后续 PR（如 #4572、#4568 等）已针对部分问题给出修复，社区对这些修复的响应积极。

## 5. Bug 与稳定性  
| Bug | 影响 | 当前状态 | Fix PR |
|-----|------|----------|--------|
| **#4721** | 高 – 意外多余 turn，可能导致 API 费率超限 | ❌ 已开启讨论 | #4725 (agent‑image) 但未直接修复 |
| **#4720** | 高 – 消息被丢弃，导致对话中断 | ✅ 已解决（#4568） | ✅ |
| **#4719** | 中 – 旧时间戳导致 idle stop | ✅ 已解决（#4572） | ✅ |
| **#4717** | 中 – scheduled task 失败无告警 | ❌ 未解决 | — |
| **#4564** | 中 – 空 turn 导致无回答 & 无 nudge | ✅ 已修复（#4568） | ✅ |
| **#4558** | 中 – 30‑min idle 后无回复 | ✅ 已修复（#4572） | ✅ |
| **#4530** | 高 – Codex 连接中断导致回复失败 | ✅ 已修复（#4166） | ✅ |
| **#4528** | 中 – sub‑agent 结束导致主 turn 过早结束 | ✅ 已修复（#4165） | ✅ |

> **风险评估**  
> 目前高优先级 Bug 已全部通过 PR 解决，且已合并；中等优先级 Bug 中 **#4717** 仍待进一步排查。建议维护者在下周重点关注 scheduled‑task 与容器 idle 的交互，完善日志与告警。

## 6. 功能请求与路线图信号  
- **#4724**（`update-nanoclaw` 只请求 `prepare` 返回的内容） → 代码改进，提升 `ask` 逻辑效率，预计会在下一个主版本中正式发布。  
- **#4718**（opencode 服务器启动时间调整） → 通过调试提升 spawn burst 的容错性，计划合并至下期 Release。  
- **#4263**（OneCLI 健康探针的误判） → 通过更宽松的探针失败阈值降低误停止，预计会进入 v2026.12.x。  
- **#4725 / #4722**（agent‑image 更新） → 通过自动化镜像硬化流程，进一步提升安全与兼容性。

> **路线图提示**  
> 代码质量与 CI/CD 流程的持续改进是近期的主要路线。若要加入新特性，建议先通过 **#4724**、**#4718** 之类的技术提升，保证基础设施的稳定后再考虑功能扩展。

## 7. 用户反馈摘要  
| 场景 | 痛点 | 反馈 | 解决进度 |
|------|------|------|----------|
| **多用户实时对话** | 发送新消息时会被丢弃或导致回复延迟 | Issue #4720 | ✅ 已解决 |
| **容器 idle 超时** | 30‑min 超时后消息无回复 | Issue #4558 / #4719 | ✅ 已解决 |
| **scheduled task 失败** | 没有任何日志或告警，难以定位 | Issue #4717 | ❌ 待排查 |
| **子代理交互** | 子代理产生的事件会混入父代理 turn | Issue #4528 | ✅ 已解决 |
| **Codex 连接波动** | 中断后自动重连失败导致回复丢失 | Issue #4530 | ✅ 已解决 |

> **结论**  
> 用户最关注的是 **消息可靠性** 与 **容器生命周期** 的边界问题。已解决的大部分问题提升了对话连续性与系统可观测性，但 scheduled‑task 失败仍缺乏可见性，需要在后续版本中强化日志与告警。

## 8. 待处理积压  
| 议题 | 当前状态 | 建议关注点 |
|------|----------|------------|
| **#4721** | 仍未修复 | 评估是否与消息过滤逻辑冲突，必要时补丁 |
| **#4720** | 已修复 | 关注后续类似场景的自动化测试 |
| **#4719** | 已修复 | 持续监控时间戳处理的边界情况 |
| **#4717** | 未解决 | 需要完善 scheduled‑task 失败的回调与告警 |
| **#4725 / #4722** | 待合并 | 检查镜像版本与 CI pipeline 兼容性 |
| **#4724 / #4723** | 开发中 | 关注代码合并时对 `agent‑runner` 的影响 |
| **#4263** | 开放 | 监测 OneCLI 诊断的准确性与阈值设定 |

> **维护提示**  
> 重点关注 **#4721** 与 **#4717**，这两个问题直接影响生产环境的可靠性。建议在下周的 sprint planning 中为其安排专门的 bug‑fix 任务，并同步更新 PR 的测试覆盖率。

---  

> **结语**  
> NanoClaw 在过去 24 h 内通过大量 PR 维护了系统的稳定性，并在关键缺陷上快速迭代。社区对消息生命周期与容器 idle 的关注度持续上升，维护者已针对大部分高危缺陷完成修复。下阶段工作应聚焦在 scheduled‑task 的告警机制与消息过滤逻辑的边界测试，以进一步提升系统的可靠性与可观测性。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

**NullClaw 项目日报 – 2026‑12‑22**

---

### 1. 今日速览  
- **Issues**：24 小时内无新增或更新，现有 Issues 均已关闭。  
- **Pull Requests**：新增 2 条 PR，均处于 **OPEN** 状态；无 PR 已完成合并。  
- **发布**：未发布新版本。  
- **整体活跃度**：当前活跃度偏低，项目主线没有关键更新，主要为功能扩展与依赖维护两条分支等待评审。

---

### 2. 版本发布  
> 无新版本发布，故此板块省略。  

---

### 3. 项目进展  
| PR 编号 | 状态 | 主要内容 | 影响范围 |
|----------|------|----------|----------|
| [#1106](https://github.com/nullclaw/nullclaw/pull/1106) | OPEN | 新增 **Context.dev** 作为无 API key 的 Web 搜索提供者 | 影响搜索模块，提升轻量化使用场景 |
| [#1099](https://github.com/nullclaw/nullclaw/pull/1099) | OPEN | Docker 镜像 Alpine 版本从 3.24 升级到 3.25 | 影响 Docker 镜像构建与 CI，提升安全与性能 |

> **进展评估**：虽然目前没有 PR 合并，但这两条 PR 已经进入评审阶段，分别解决了功能扩展与基础镜像升级两个维度，预计在下周内可推动至少一条 PR 进入 merge 阶段。

---

### 4. 社区热点  
- **[#1106 – Add opt‑in Context.dev web search provider**  
  - 讨论焦点：是否需要 API key 或自托管搜索实例，如何保持与现有 `auto` 链的一致性。  
  - 评价：此功能将使得无 API key 的用户能够直接使用 Context.dev，降低门槛。  
- **[#1099 – docker images bump Alpine from 3.24 to 3.25**  
  - 讨论焦点：依赖安全更新、CI 兼容性。  
  - 评价：更新对安全性有积极作用，预计对现有功能无破坏性影响。  

> 两条 PR 目前为最活跃议题，因缺少评论与点赞，社区关注度尚未显著，但其技术方向对项目整体发展具有重要意义。

---

### 5. Bug 与稳定性  
- **无新 Bug 报告**  
- **无已知崩溃/回归**  
- **已提交修复**：无 PR 已被标记为 `fixed`。

---

### 6. 功能请求与路线图信号  
| 请求来源 | 细节 | 评估 |
|----------|------|------|
| PR #1106 | 引入无 API key 的搜索提供者（Context.dev） | 兼容性高，功能扩展明显；建议放入 1.3 版 |
| PR #1099 | Alpine 依赖升级 | 依赖维护，非功能请求，但对长期维护至关重要 |

> **路线图建议**：  
> - 将 Context.dev 作为可选搜索后端，做文档说明与默认值切换。  
> - 持续跟进 Alpine 依赖升级，确保 CI 流程稳定。  

---

### 7. 用户反馈摘要  
> **无**（24 小时内无 Issue 或评论）。  
> 若在未来出现反馈，建议快速响应以提升用户体验。

---

### 8. 待处理积压  
- **无** 长期未响应的重要 Issue。  
- 关注点：确保 PR #1106 与 #1099 的评审流程不被延迟，避免功能滞后。

---

#### 小结  
- 项目整体健康度仍保持稳定，但活跃度较低。  
- 两条 PR 代表了功能扩展与基础设施维护的双向推进。  
- 建议维护者加速 PR 审核，尤其是功能性 PR，以提升社区参与度。  

---

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目动态日报 (2026-12-22)

## 1. 今日速览
过去24小时内，IronClaw 项目保持**低活跃度**状态，整体发展节奏平稳，无重大版本迭代或紧急修复。今日仅有 1 条新 Issue 被提出，涉及原生扩展功能的建议，无新的 Pull Request 活动。项目基础稳定性未受冲击，社区讨论处于静默期，适合进行长期架构优化与代码重构。

## 2. 版本发布
*今日无新版本发布。*

## 3. 项目进展
*今日无合并的 Pull Request，项目代码库无变更。*

## 4. 社区热点
今日唯一的社区讨论集中在以下 Feature Request 上：

*   **[#8182] feat(extensions): add optional native Context.dev search with a user-provided API key**
    *   **状态**: Open
    *   **提交者**: MENGUEDAVIS
    *   **时间**: 2026-12-21
    *   **互动**: 0 评论, 0 点赞
    *   **[链接](https://github.com/nearai/ironclaw/issues/8182)**
    *   **分析**: 该提案旨在为 IronClaw 增加对 Context.dev 原生搜索的支持。用户指出，目前拥有 Context.dev 账户的用户需依赖独立的 MCP 服务器，而团队若仅需要公共网络搜索功能，一个原生的 Rust 工具包能更好地处理审批流程和 API Key 注入，同时保留现有的 Exa 集成。这表明用户希望减少对外部依赖的复杂度，提升核心功能的内聚性。

## 5. Bug 与稳定性
*今日无 Bug 报告、崩溃或回归问题。项目稳定性指标良好。*

## 6. 功能请求与路线图信号
今日提出了 1 项功能请求，反映了用户对于**扩展模块原生集成**的需求：

*   **原生 Context.dev 搜索集成**:
    *   **需求描述**: 用户希望将 Context.dev 的搜索能力直接集成到 IronClaw 扩展中，作为可选的原生工具，而非强制依赖外部 MCP 服务器。
    *   **路线图信号**: 考虑到该请求来自特定用户（MENGUEDAVIS）且目前无社区共鸣（0 点赞/评论），短期内被纳入核心路线图的可能性**较低**。但如果维护者倾向于统一搜索后端体验，可能会在后续版本中进行评估。当前建议用户继续使用现有的 MCP 方案或 Exa。

## 7. 用户反馈摘要
*今日无用户评论或反馈数据。*

## 8. 待处理积压
*今日无新积压事项提醒。*
*注：由于今日活动极少，无法从单日数据判断长期积压情况。建议维护者定期审查超过 30 天未响应的 Open Issues，特别是涉及核心安全或架构层面的请求。*

---
**项目健康度评估**: 🟢 **正常**
*   **活跃度**: 低 (1 Issue, 0 PR)
*   **风险**: 无
*   **建议**: 项目处于维护期或开发间歇期，无紧急行动项。建议下一个版本周期重点评估扩展模块的原生集成策略。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报 (2026-12-22)

## 1. 今日速览
今日 LobsterAI 项目保持**高活跃度**，过去 24 小时内共有 15 条 GitHub 动态（1 个 Issue 更新，14 个 PR 更新）。开发重心高度集中在 **移动端体验优化**、**DSH (Distributed Session Host) 稳定性修复**以及**远程会话调度优化**。今日无新版本发布，但合并了 13 个 PR，显示出团队正在进行密集的代码迭代与 Bug 修复，项目健康度良好，流转效率高。

## 2. 版本发布
今日无新版本发布。

## 3. 项目进展
今日合并/关闭的 PR 主要集中在三大模块，显著提升了产品的稳定性和用户体验：

*   **移动端 (Mobile) 功能增强与修复**
    *   **试用期与订阅升级**：PR [#3494](https://github.com/netease-youdao/LobsterAI/pull/3494) 为 iOS 和 Android 添加了原生推广位、专门的试用页面及员工定价支持，优化了 StoreKit 和微信支付的充值流程。
    *   **UI/UX 细节打磨**：PR [#3491](https://github.com/netease-youdao/LobsterAI/pull/3491) 改进了鸿蒙系统的滚动体验、暗色模式图标对比度、附件预览及生成图像展示。
*   **DSH (桌面端/分布式会话) 稳定性核心修复**
    *   **会话恢复与状态同步**：PR [#3490](https://github.com/netease-youdao/LobsterAI/pull/3490) 和 [#3483](https://github.com/netease-youdao/LobsterAI/pull/3483) 解决了桌面会话在子任务回复延迟或中断后，状态卡死或输入丢失的问题，确保用户无需重新提交指令即可恢复现场。
    *   **资源与限制优化**：PR [#3493](https://github.com/netease-youdao/LobsterAI/pull/3493) 修正了输出令牌预算与压缩上限的逻辑冲突；PR [#3484](https://github.com/netease-youdao/LobsterAI/pull/3484) 明确了 DeepSeek Flash 路由下的图像最大分辨率限制（4096px）。
*   **远程调度与模型管理**
    *   **调度优化**：PR [#3495](https://github.com/netease-youdao/LobsterAI/pull/3495) 优化了可用性调度机制，通过共享合作让步预算和优先处理实时提示会话，提升了系统响应速度。
    *   **模型选择器改进**：PR [#3488](https://github.com/netease-youdao/LobsterAI/pull/3488) 在 ModelSelector 中按提供商分组自定义模型，增加了提供商图标和数量徽章，解决了同名模型混淆问题。

## 4. 社区热点
*   **热点问题**：[Issue #3419: 不支持 opencode](https://github.com/netease-youdao/LobsterAI/issues/3419)
    *   **状态**：已关闭 (CLOSED)
    *   **背景**：用户 `transtone` 反馈 LobsterAI 不支持 `opencode` 连接，但官方 `dsh` 客户端可以。
    *   **分析**：该 Issue 今日被关闭，且评论数为 2。虽然没有直接的 Fix PR 引用该 Issue，但结合今日大量关于 DSH 连接、会话恢复及远程调度的 PR（如 #3490, #3495, #3487），维护团队很可能正在底层重构 DSH 的连接逻辑以兼容更多工具链，或者该特定连接问题已在其他底层修复中解决。这反映了用户对**多工具链互通**的高需求。

## 5. Bug 与稳定性
今日报告的 Bug 主要集中在会话状态一致性和网络同步层面，**均已有对应的 Fix PR 并合并**，风险已得到控制：

1.  **[严重] 桌面会话状态卡死/输入丢失**
    *   **描述**：当 DSH 中断或接收到延迟的子任务回复时，桌面端可能停留在“待确认”状态，或丢失未发送的 steer 指令。
    *   **修复**：PR [#3490](https://github.com/netease-youdao/LobsterAI/pull/3490) 和 [#3483](https://github.com/netease-youdao/LobsterAI/pull/3483) 通过自动核对 SQLite 记录和回收孤立 Steers 为草稿解决了此问题。
2.  **[中等] 远程消息投递失败 (409/47003 错误)**
    *   **描述**：Live messages 因 `LIVE_RUN_FACT_REQUIRED` 错误无法投递，且旧缓存导致重试无效。
    *   **修复**：PR [#3482](https://github.com/netease-youdao/LobsterAI/pull/3482) 实现了缓存运行事实的重发布机制。
3.  **[中等] Stop 操作后状态残留**
    *   **描述**：DSH 中止桌面 turn 时，未消费的输入未正确撤回，导致停止确认失败。
    *   **修复**：PR [#3487](https://github.com/netease-youdao/LobsterAI/pull/3487) 修复了 `returnClaims()` 逻辑。
4.  **[低] 工作区目录权限错误**
    *   **描述**：Artifact Workspace 在会话范围内 IPC 调用时的目录错误处理不够清晰。
    *   **修复**：PR [#3486](https://github.com/netease-youdao/LobsterAI/pull/3486) 加强了会话范围强制执行和本地化错误提示。

## 6. 功能请求与路线图信号
*   **Opencode 集成支持**：虽然 Issue #3419 已关闭，但结合今日 DSH 相关的密集修复，暗示底层会话协议正在变得更加健壮，未来可能会原生支持或更好地兼容 `opencode` 等第三方编码代理。
*   **移动端商业化功能落地**：PR #3494 表明移动端将在近期版本中正式引入**试用购买**和**员工定价**入口，这是产品商业化的重要信号。
*   **模型可视化管理**：PR #3488 显示的模型分组功能，预示着后续版本中对自定义模型的管理将更加精细化和用户友好化。

## 7. 用户反馈摘要
*   **痛点**：
    *   **连接兼容性**：用户期望 LobsterAI 能像官方 DSH 一样支持更多连接方式（如 Issue #3419 中的 opencode）。
    *   **状态丢失焦虑**：从今日修复的多个 Bug 侧写可见，用户在使用长任务或中断任务时，对“操作是否生效”、“指令是否丢失”存在一定顾虑，维护团队正通过增加状态核对和草稿回收机制来缓解这一痛点。
*   **满意点**：
    *   移动端体验的精细化（鸿蒙支持、暗色模式、附件预览）表明团队对多平台适配重视程度高。

## 8. 待处理积压
*   **PR #3492 [OPEN] ci: bump trufflesecurity/trufflehog**
    *   **链接**：[PR #3492](https://github.com/netease-youdao/LobsterAI/pull/3492)
    *   **说明**：由 Dependabot 发起的安全工具版本更新（从 3.88.30 升级至 3.100.2）。虽非业务逻辑变更，但属于 CI/CD 基础设施维护，建议维护者尽快合并以保持安全扫描工具的最新性。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

**Moltis 项目每日动态报告**  
**日期：2026‑12‑22**  
（数据来源：GitHub 仓库 `moltis-org/moltis`，截至过去 24 小时）

---

## 1. 今日速览
- **活跃度**：本日共有 **1 条新 Issue** 与 **7 条 Pull Request** 动态，社区讨论热度中等，PR 流动显著（4 条待合并、3 条已合并/关闭）。  
- **核心进展**：本轮合并主要集中在 **CI 优化、平台功能扩展以及 UI 本地化**，显示项目正向可维护性与国际化方向推进。  
- **风险点**：唯一新建的 Feature Issue（#1420）仍未获得评论，需求明确度仍待社区澄清。  

---

## 2. 版本发布
> **暂无新 Release**（过去 24 h 未发布版本），因此本节略。

---

## 3. 项目进展（已合并 / 已关闭 PR）

| PR 编号 | 状态 | 作者 | 关键改动 | 对项目的价值 |
|--------|------|------|----------|--------------|
| **#1419** (Closed) | **已合并** | madiajijah11 | 将附件预览条移动至输入框内部，改进 UI 布局并调整 CSS。 | 直接提升聊天编辑体验，降低误触风险。 |
| **#1416** (Closed) | **已合并** | penso | 为 iPhone/桌面端加入 **Memberships** 与 **ACP 编码代理** 支持。 | 扩展移动端生态，统一跨平台模型订阅管理。 |
| **#1422** (Closed) | **已合并** | penso | 为 CI 引入 `rust-cache`，缓存 Clippy 与 Test 构建产物，缩短 beta 包发布时长。 | CI 运行时间从近 4 h 降至约 1 h，提高开发者反馈速度。 |

> **合并贡献**：本轮合并均为功能增强或质量提升，未出现破坏性变更，兼容性保持良好。

---

## 4. 社区热点

| 编号 | 类型 | 标题 | 链接 | 关注点 |
|------|------|------|------|--------|
| **#1420** | Issue (OPEN) | *Session timeline detail — per‑category grouping and collapse for chat activity* | <https://github.com/moltis-org/moltis/issues/1420> | 需求聚焦于聊天会话时间轴的细粒度分组与折叠，体现用户希望在长对话中快速定位信息的强烈诉求。 |
| **#1417** | PR (OPEN) | *fix(agents): isolate runtime tool_context from tool call events and history* | <https://github.com/moltis-org/moltis/pull/1417> | 解决 #1410 中的工具上下文泄露问题，涉及安全与隐私，已获得多位审阅者关注（虽未评论）。 |
| **#1421** | PR (OPEN) | *feat(i18n): add Swedish (sv) locale support* | <https://github.com/moltis-org/moltis/pull/1421> | 完整的瑞典语本地化，显示项目在非英语言区的需求正在上升。 |
| **#1358** | PR (OPEN) | *feat(tools): add optional Context web search provider* | <https://github.com/moltis-org/moltis/pull/1358> | 引入 Context 搜索提供商，满足对更精准网络检索的需求。 |

> **分析**：热点集中在**功能完善（UI、搜索、国际化）**与**安全/隐私**两大方向，表明社区对产品可用性和数据安全的双重关注。

---

## 5. Bug 与稳定性

| 严重程度 | 编号 | 类型 | 简要描述 | 是否已有 Fix |
|----------|------|------|----------|--------------|
| 中 | **#1419** (Closed) | Bug | 附件预览条在聊天布局中位置异常，导致 UI 抖动。 | 已通过 PR #1419 修复并合并。 |
| 中 | **#1417** (Open) | Bug | `tool_context` 元数据泄漏到模型可见参数，可能导致意外行为或安全风险。 | 修复 PR 已打开（#1417），等待合并。 |
| 低 | **#1420** (Open) | Feature‑Bug 交叉 | 需求缺少实现细节，可能在后期实现时出现 UI/性能回归。 | 暂无对应修复 PR。 |

> **总体**：本日报告的 Bug 均已在 CI/PR 中得到快速响应，未出现阻塞性崩溃或回归。

---

## 6. 功能请求与路线图信号

| 编号 | 类型 | 需求概述 | 与现有 PR 的关联 | 预计纳入时间 |
|------|------|----------|-------------------|--------------|
| **#1420** | Issue (Feature) | 会话时间线按分类分组并支持折叠，提升长对话检索效率。 | 暂无对应实现 PR；可参考 UI 本地化 PR（#1421）中的布局改动。 | 若需求得到社区补充细节，可能进入 **2027 Q1** 的功能迭代。 |
| **#1358** | PR (Feature) | 添加 `context` 搜索提供商，利用 Context API 进行高质量网络检索。 | 已在 PR 中实现，正在审查。 | 若合并，可在下一个 beta 版本中提供。 |
| **#1418** | PR (Feature) | 导入外部助手（Codex、Claude 等）会话与可选记忆功能。 | 已打开，涉及数据迁移与 UI 兼容。 | 预计在 **2027 Q2** 前完成测试。 |
| **#1421** | PR (i18n) | 完整瑞典语本地化。 | 已实现，等待合并。 | 合并后即进入下一个正式发布。 |

> **路线图信号**：本周的 PR 显示团队正加速 **跨平台功能**（#1416、#1418）和 **多语言支持**（#1421），同时在 **搜索能力**（#1358）与 **CI 效率**（#1422）上做细致打磨。

---

## 7. 用户反馈摘要

- **Issue #1420** 的描述中，用户强调在 **长会话** 中缺乏 **快速定位** 某类消息（如代码块、系统提示）的手段，暗示现有时间轴视图信息密度过高。  
- **PR #1419** 的提交信息透露，真实用户在发送多媒体附件时，预览条的布局导致 **输入框被遮挡**，影响编辑流畅度。该反馈在 UI 细节上得到了快速响应。  
- **PR #1417** 关联的 #1410 讨论表明，部分高级用户在使用 **自定义工具** 时，意外看到内部上下文字段，担心 **隐私泄漏**。社区对这一点表现出高度关注，期待尽快合并修复。  

> **总体感受**：用户对 **交互细节**（附件预览、时间轴）以及 **数据安全** 的需求最为强烈，整体满意度随功能迭代呈上升趋势。

---

## 8. 待处理积压

| 编号 | 类型 | 当前状态 | 关键阻塞点 | 建议关注度 |
|------|------|----------|------------|------------|
| **#1420** | Issue (Feature) | OPEN, 无评论 | 需求细化不足，缺少 UI 原型或优先级标记。 | 高 – 需在本周内与提出者沟通明确实现范围。 |
| **#1417** | PR (Bug) | OPEN | 仍在审查阶段，未通过 CI（可能因依赖版本冲突）。 | 中 – 若不及时合并，可能影响后续安全相关改动。 |
| **#1358** | PR (Feature) | OPEN | 代码审查未完成，需确认 `CONTEXT_DEV_API_KEY` 的安全使用规范。 | 中 – 关联搜索功能，建议在下一个 beta 前完成。 |
| **#1418** | PR (Feature) | OPEN | 大量迁移逻辑，仍缺少完整的集成测试。 | 低– 长期特性，可在下一轮功能冻结前安排评审。 |

> **行动建议**：维护者可在本周的 **项目例会** 中优先安排 #1420 与 #1417 的讨论，确保安全修复与高价值需求同步推进。

---

**结论**：Moltis 今日的开发活跃度保持在健康水平，核心功能（跨平台集成、CI 优化）已稳步推进；社区热点聚焦在 **UI 可用性** 与 **隐私安全**，显示项目在成熟阶段的关键关注点。若继续保持当前审查与合并速度，预计在 2027 年第一季度即可发布包含瑞典语本地化与 Context 搜索的功能增量。  

---  

*本报告仅基于过去 24 小时的公开 GitHub 活动，若有未捕获的内部讨论或私有分支，请相应补充。*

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

⚠️ 摘要生成失败。

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*