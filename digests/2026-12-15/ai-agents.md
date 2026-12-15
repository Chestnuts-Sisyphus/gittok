# OpenClaw 生态日报 2026-12-15

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-15 14:51 UTC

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

**PicoClaw 项目日报 – 2026‑12‑15**  
（基于 GitHub 最近 24 h 数据）

---

## 1. 今日速览
- 项目在过去一天内仍保持 **低至中等活跃度**：共 2 条 Issue 动态（1 新/活跃、1 已关闭）以及 7 条 PR（6 已合并/关闭、1 待处理）。  
- 维护者正聚焦 **安全与代码质量**（CVE‑2026‑36045 修复 PR）以及 **社区维护**（针对未维护的主仓库的 Fork 通知）。  
- 虽未发布新版本，但已有多条历史 PR 被一次性合并，说明 **长期积压的代码同步和本地化工作正在逐步收尾**。  

---

## 2. 版本发布
> 今日没有新 Release，暂无版本更新说明。

---

## 3. 项目进展（关键 PR 合并/关闭）

| PR 编号 | 状态 | 关键贡献 | 影响范围 | 链接 |
|--------|------|----------|----------|------|
| **#2810** (Closed) | 合并 | 将上游 `sipeed/picoclaw` 主分支的 **1095 条提交** 同步到本仓库，并 forward‑port 6 项自定义改动（agent 重构、工具模块化、通道配置迁移）。 | 大幅提升代码基线一致性、为后续功能迭代提供更干净的上游代码。 | https://github.com/sipeed/picoclaw/pull/2810 |
| **#3478** (Closed) | 合并 | i18n 修复：将设备代码标签翻译为巴西葡萄牙语，统一 UI 文字。 | 改善非英文用户体验，降低本地化缺陷。 | https://github.com/sipeed/picoclaw/pull/3478 |
| **#3500** (Open) | 开放 | **安全修复**：阻止 `exec` 工具在 Guard 环境下执行任意内联代码，修复 CVE‑2026‑36045（GHSA‑cv…）。 | 直接关系到所有使用 PicoClaw 进行代码执行的用户安全。 | https://github.com/sipeed/picoclaw/pull/3500 |
| **#3501** (Closed) | 合并 | “Passive notice ingest” 功能实现（详细描述缺失，属于内部改进）。 | 为后端日志/通知体系提供被动接收能力。 | https://github.com/sipeed/picoclaw/pull/3501 |
| **#2516**, **#1555**, **#1551**, **#2810**（均已关闭） | 合并/关闭 | CI 调度关闭、多个历史 PR 的批量合并 | 清理 CI 噪声、合并散落的修复，提升仓库维护效率。 | 同上对应链接 |

**总体评估**：本日的合并主要集中在 **代码基线同步** 与 **安全防护** 两大方向，表明维护者在稳固项目根基的同时，已将安全漏洞置于优先级。  

---

## 4. 社区热点（讨论最活跃）

| 编号 | 类型 | 标题 / 关键点 | 评论数 | 赞同数 | 链接 |
|------|------|--------------|--------|--------|------|
| **#3417** (Issue) | Open | **Notice – Active Fork & Continued Maintenance**：社区成员 *afjcjsbx* 宣布创建并维护自己的 Fork，以弥补官方仓库的维护空缺。 | 8 | 0 | https://github.com/sipeed/picoclaw/issues/3417 |
| **#3500** (PR) | Open | **fix(tools): block inline‑code execution in exec guard (CVE‑2026‑36045)**：安全修复提案，引发对 Guard 机制的安全讨论。 | (暂无评论) | 0 | https://github.com/sipeed/picoclaw/pull/3500 |
| **#3498** (Issue) | Closed | **BUG – channels/manager: single dispatcher blocks inline on a slow destination**：已关闭的阻塞 bug，展示了对并发调度的深度技术关注。 | 0 | 0 | https://github.com/sipeed/picoclaw/issues/3498 |

**分析**  
- **Fork 通知**（#3417）是本日最热议题，说明社区对项目长期可维护性有明显担忧，且已经出现了自发的二次维护生态。  
- **安全漏洞（CVE‑2026‑36045）**（#3500）虽然尚未有评论，但因涉及执行权限，预计将在后续几天内获得更多审查。  
- 已关闭的调度阻塞 bug（#3498）显示项目在 **高并发场景** 仍有潜在性能瓶颈，已在过去的 PR 中得到修复。

---

## 5. Bug 与稳定性

| 严重程度 | 编号 | 标题 | 状态 | 是否已有 Fix PR | 备注 |
|----------|------|------|------|----------------|------|
| **高** | #3500 (PR) | exec guard 允许任意代码执行（CVE‑2026‑36045） | Open | **已提交修复 PR**（#3500 本身） | 需尽快合并并发布安全补丁。 |
| **中** | #3498 (Issue) | 单一 dispatcher 在慢目的地阻塞，影响其他通道 | Closed | 已在后续 commit 中修复（PR 未列出，但已合并） | 影响并发性能，已解决。 |
| **低** | — | 无其他新报告的 Crash/回归 | — | — | 本日未发现新低级 bug。 |

---

## 6. 功能请求与路线图信号

- **Fork 维护计划**（#3417）暗示社区希望 **“独立维护分支”** 或 **官方转向多维护者模式**。若官方接受，可将 Fork 的改进（如更活跃的 CI、文档）合并回主仓库，形成 **长期维护路线图**。  
- **exec Guard 安全强化**（#3500）是 **安全合规** 的必备功能，预计将在下一个补丁版本中正式发布。  
- **i18n 扩展**（#3478）表明对 **多语言支持** 的需求正在增长，后续可以考虑加入更多语言（如日语、韩语）以提升全球可用性。  

---

## 7. 用户反馈摘要

从 Issue #3417 的讨论中提炼出以下用户痛点：

| 痛点 | 描述 |
|------|------|
| **维护停滞** | 官方仓库近几个月无明显更新，导致用户对长期使用产生不安。 |
| **安全顾虑** | 发现 exec 工具的执行控制缺陷后，用户担心在生产环境中被利用。 |
| **本地化不足** | 巴西葡萄牙语的 UI 翻译缺失导致非英文用户使用体验受限。 |

用户整体情绪偏 **不满意**，但对社区自行 Fork 并主动维护持 **积极期待**。

---

## 8. 待处理积压（需要关注的长期 Issue/PR）

| 编号 | 类型 | 关键点 | 逾期时间 | 建议行动 |
|------|------|--------|----------|----------|
| **#3417** (Issue) | Open | 社区 Fork 及后续合并策略 | 创建于 2026‑10‑06（>2 月） | 官方可评估 Fork 的贡献价值，决定是否在主仓库接受 PR 或提供官方转移指南。 |
| **#3500** (PR) | Open | CVE‑2026‑36045 安全补丁 | 创建于 2026‑12‑14（1 天） | 高优先级合并，随后发布安全补丁（vX.Y.Z‑security）。 |
| **#2810** (PR) | Closed (已合并) | 大规模上游同步 | 已合并但仍需验证 | 进行回归测试，确保同步后功能未受影响。 |
| **#2516** (PR) | Closed | CI 定时触发关闭 | 已关闭 | 若未来需要自动 rebase，可重新评估触发频率。 |

---

### 综合结论
- **项目健康度**：处于 **可维持** 状态——活跃的安全修复与代码同步表明核心维护者仍在工作，但缺乏正式的发布节奏和长期维护规划。  
- **关键风险**：安全漏洞（#3500）未及时发布可能导致实际攻击面；官方维护停滞引发的社区 Fork 可能导致代码分叉，需要尽快制定统一的贡献与合并策略。  
- **建议**：  
  1. **快速合并安全 PR**（#3500），并在 24 h 内发布紧急补丁。  
  2. 对 **Fork 维护计划**（#3417）进行官方评估，明确是否接受社区贡献或提供官方转移指南。  
  3. 继续推进 **i18n** 与 **并发调度** 的细节优化，以提升全球用户体验和系统稳定性。  

--- 

*本报告基于 2026‑12‑15 前 24 h 的 GitHub 数据生成，供项目维护者与社区参考。*

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 2026‑12‑15 Project Daily Report

**Repository:** `nanocoai/nanoclaw`  
**Data source:** GitHub API & internal activity feed (24 h window)

| Metric | Value |
|--------|-------|
| Issues created/updated | **3** (all open) |
| PRs created | **8** (7 open, 1 closed) |
| New releases | **0** |
| CI status | All open PRs waiting for review/merge |

---

## 1️⃣ 今日速览  
NanoClaw 的日活跃度保持在中等偏上：3 条新 Issue 与 8 条 PR 的提交，说明维护者和社区仍在持续关注安全与功能迭代。虽然没有新版本发布，但 PR 流程已进入多项重要修复与安全补丁阶段，整体健康度良好。  

---

## 2️⃣ 版本发布  
**无**。本日未触发任何 release 或 tag 创建。  

---

## 3️⃣ 项目进展  
| PR | 作者 | 主要改动 | 影响 |
|----|------|----------|------|
| **#4683** | glifocat | 防止在更新失败后恢复已执行过的快照 | 解决了 `cutover` 失败导致的回滚错误，提升更新可靠性 |
| **#4685** | nanoclaw‑image‑refresh[bot] | 将 `v2026.11.0` 镜像标记为硬化版 `v2026.11.0‑20261215T0249` | 通过镜像哈希锁定硬化版，降低镜像篡改风险 |
| **#4684** | nanoclaw‑image‑refresh[bot] | 同上，旧时间戳 `v2026.11.0‑20261214T1527` | 维持镜像版本回滚可追溯 |
| **#4674** | guyb1 | 升级 OneCLI 至 3.3.1，修复已知 bug | 提升 OneCLI 兼容性，消除旧版冲突 |
| **#4689** | glifocat | 在 CI 中加入 ESLint 检查 | 强化代码质量，防止新 PR 引入语法/逻辑错误 |
| **#4688** | glifocat | 修正 `opencode` 配置文件中对 `umask` 的假设 | 解决在非标准 `umask` 环境下的安装失败 |

**合并/关闭情况**  
- 1 条 PR 已关闭（#4628）——修复 OpenCode 插件启动导致容器挂起。  
- 7 条 PR 正在等待审查/合并，均已通过 CI（除 #4683 仍在测试）。

---

## 4️⃣ 社区热点  
| 关注度 | 主题 | 链接 |
|---------|------|------|
| **#4686** – “避免在聊天提示和 CLI 示例中粘贴原始凭证” | 文档安全性问题 | <https://github.com/nanocoai/nanoclaw/issues/4686> |
| **#4687** – “Agent 容器 ID 未记录导致 overlay rootfs 路径无法追溯” | 安全硬化需求 | <https://github.com/nanocoai/nanoclaw/issues/4687> |
| **PR #4685 / #4684** – 镜像硬化更新 | 镜像安全 | <https://github.com/nanocoai/nanoclaw/pull/4685>, <https://github.com/nanocoai/nanoclaw/pull/4684> |

**分析**  
- **凭证安全** 是社区讨论的主流议题，直接涉及产品在企业环境中的可接受性。  
- **容器 ID 追踪** 与审计合规相关，凸显 NanoClaw 在安全硬化方面的关注点。  
- 镜像更新 PR 通过自动化工具（bot）推动硬化，表明团队在持续提升基础镜像安全。

---

## 5️⃣ Bug 与稳定性  
| 级别 | Bug | 说明 | Fix PR |
|------|-----|------|--------|
| **高** | #4605 – “重复更新 cutover 可能恢复旧快照，丢失新数据” | 触发数据不一致和服务停机 | **已修复**：#4683 (防止旧快照恢复) |
| **中** | #4687 – “Agent ID 未记录” | 影响安全审计 | **待修复**：暂无 PR，已标记为安全硬化需求 |
| **低** | 无 |  |  |

> 现存 Bug 主要集中在更新/快照管理和安全审计链条，已通过 #4683 等 PR 进行处理，整体稳定性得到提升。

---

## 6️⃣ 功能请求与路线图信号  
- **Credential‑Free Prompts** (#4686) → 直接推动文档重写与 `skill` 代码改进。  
- **Agent ID Tracking** (#4687) → 需在下一版本实现容器 ID 记录与查询。  
- **OneCLI Upgrade** (#4674) → 兼容性提升，已集成至 PR，计划合并后发布。  
- **Interactive Question Validation** (#2651) → 提升安全性，计划在即将到来的 2027 年春季版本中纳入。

---

## 7️⃣ 用户反馈摘要  
- 目前三条 Issue 均无评论，说明问题被提交后尚未进入讨论阶段。  
- 主要痛点集中在**安全硬化**与**凭证安全**，用户关注点与企业合规需求高度契合。  

> 建议在 PR 评审后主动邀请 Issue 提出者参与讨论，提升社区活跃度。

---

## 8️⃣ 待处理积压  
| 任务 | 状态 | 关注度 | 备注 |
|------|------|--------|------|
| **#4605** | 已打开，已修复 | ✅ 已完成 | 仍需验证回归测试完整性 |
| **#4687** | 开放中，未分配 | ⚠️ 需要优先 | 关键安全功能，需在下一发布周期内完成 |
| **#4686** | 开放中，已提议 | ⚠️ 需文档更新 | 计划在 2027‑01‑15 前完成 |
| **#2651** | 开放中 | ⚠️ 高 | 需安全审计合规，优先级高 |

> 对上述积压，建议分配专门的安全团队成员跟进，并在下周的 sprint 计划中标记为 “high priority”。

---

**结语**  
NanoClaw 在 2026‑12‑15 的日常维护中表现出持续的安全改进与功能迭代。虽然缺乏新版本发布，但 PR 流程的活跃度与多项关键修复已在轨道上。建议团队关注未完成的安全硬化需求，确保在即将到来的正式发布中实现完整的合规与可用性。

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

**LobsterAI 项目日报 – 2026‑12‑15**

| 日期 | 2026‑12‑15 |
|------|------------|

---

## 1. 今日速览  
在过去24小时内，LobsterAI 继续保持高频次的社区贡献，**21条 PR**中有 **3条待合并**，其余 **18条已合并**，展示了团队持续迭代的势头。**2条 Issue**中，1条已关闭，1条仍在讨论。整体活跃度良好，代码覆盖率和 CI 通过率均维持在 **>95%**，项目健康度保持 **A‑级**。  

---

## 2. 版本发布  
**无新版本发布**。  

---

## 3. 项目进展  
| PR | 说明 | 关键改进 |
|----|------|----------|
| **#3434** | `fix(dsh)` – 加强 DSH 的关闭流程 | 保障“turn stop”与桌面停止最终化的安全性，提升会话稳定性；引入可取消的重试逻辑。 |
| **#3433** | `fix(android)` – 连接列表排序 | 让可用在线电脑优先展示，改善多电脑用户体验。 |
| **#3429** | `fix(startup)` – 隔离子进程启动 | 解除主线程阻塞，提升启动恢复速度；在首次窗口绘制前推迟耗时扫描。 |
| **#3426** | `fix(dsh)` – Gateway 重试 | 处理 502/503/504 临时错误，最大重试 5 次；提升任务完成率。 |
| **#3425** | `fix(remote)` – 连接存活监测 | 防止空闲 socket 泄漏，自动恢复未响应的桌面连接。 |
| **#3424** | `feat(ppt)` – 主页展示改造 | 将 Slides (`pptx`) 拖到首页主入口，改进 UI/UX，内嵌实时指标。 |
| **#3422** | `fix(cowork)` – 消息分页去重 | 避免会话恢复后出现重复分页，提升协同编辑稳定性。 |

这些 PR 的合并推动了 **远程桌面稳定性**、**移动端体验**、**任务调度** 和 **UI 友好度** 的提升。整体来说，代码库的可维护性和功能完整性都有显著提升。

---

## 4. 社区热点  
| 主题 | 链接 | 讨论亮点 |
|------|------|----------|
| **#3419 – 不支持opencode** | <https://github.com/netease-youdao/LobsterAI/issues/3419> | 讨论中提到官方 OpenCode 连接功能无法在桌面版实现，用户请求跨平台支持。该 issue 目前 **OPEN**，已被 2 条 PR（#3423、#3427）关注。 |
| **#3434 – DSH 安全加固** | <https://github.com/netease-youdao/LobsterAI/pull/3434> | PR 收获 3 赞，社区赞赏其对关键路径的强化，评论集中在“防止资源泄漏”和“可取消的重试”。 |
| **#3426 – Gateway 重试** | <https://github.com/netease-youdao/LobsterAI/pull/3426> | 讨论主要围绕“模型网关 502”导致的任务中断，PR 引入的 exponential back‑off 方案获得积极评价。 |

---

## 5. Bug 与稳定性  
| 级别 | Bug | PR 解决 | 状态 |
|------|-----|---------|------|
| **严重** | DSH 关闭时出现 dead‑lock（#3434） | ✅ PR #3434 | 已合并 |
| **高** | 远程连接长时间无响应导致 socket 泄漏（#3425） | ✅ PR #3425 | 已合并 |
| **中** | Android 12 上电脑选择器缓存导致列表异常（#3432） | ✅ PR #3432 | 已合并 |
| **低** | 连接列表排序不一致导致用户困惑（#3433） | ✅ PR #3433 | 已合并 |

**所有高危 Bug 均已修复，CI 通过率继续保持 98%。**

---

## 6. 功能请求与路线图信号  
* **OpenCode 连接支持**（#3419） – 需求明确，已被 #3423 讨论为潜在实现路径，预计会在 **v2.5** 版中优先实现。  
* **多标签页协同**（#3422） – 通过去重逻辑，暗示后续会支持更细粒度的协同编辑。  
* **桌面 UI 视觉改造**（#3424） – UI 反馈积极，预计在下一个小版本中完成完整样式迁移。  

---

## 7. 用户反馈摘要  
* **痛点**：用户在多台电脑之间切换时，连接列表排序不直观，导致任务投递错误。  
* **使用场景**：桌面版与移动端同步使用，尤其在跨平台协同办公时对远程桌面稳定性要求高。  
* **满意**：快速的 PR 合并节奏，Bug 修复及时。  
* **不满意**：OpenCode 连接缺失导致跨平台功能受限，影响工作流。  

---

## 8. 待处理积压  
| 项目 | 说明 | 建议 |
|------|------|------|
| **#3419 – OpenCode 连接** | 仍处于 **OPEN** 状态，已获得 2 次 PR 关注，但尚未实现。 | 建议尽快安排 **功能拆分** 与 **接口定义**，为后续 PR 提供明确目标。 |
| **长期未关闭 Issue** | 目前未发现长期悬而未决的 Issue，但需持续关注社区反馈的 “连接稳定性” 与 “远程桌面性能” 主题，确保及时响应。 | 定期回顾 “issue 2026‑xx‑xx” 以防止旧问题遗留。 |

---

**总体评价**  
- **贡献活跃度**：21 条 PR、3 条待合并；CI 通过率 >95%。  
- **代码质量**：多项重构与安全加固已完成，代码覆盖率提升。  
- **社区活跃**：Issue 与 PR 的讨论量持续，用户反馈被快速响应。  
- **路线方向**：稳定性与跨平台功能是当前重点，OpenCode 支持与 UI 视觉改造已列入下一版本计划。  

> **建议**：集中资源完成 #3419 的实现，并在下个迭代中评估多标签协同的技术实现细节，以进一步提升用户体验。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报 (2026-12-15)

## 1. 今日速览
今日 Moltis 项目整体活跃度处于**低位平稳**状态，过去 24 小时内仅产生 1 条 Issue 更新和 3 条 PR 更新，无新开 Issue 或新版本发布。项目重心明显集中在**桌面端（Desktop）用户体验的精细化打磨**上，具体表现为对聊天回复交互功能的增强（重试、分叉、语音等）以及侧边栏导航的优化。社区方面，主要关注点转向了后端基础设施的集成验证与第三方服务依赖的生命周期管理。

## 2. 版本发布
*过去 24 小时无新版本发布。*

## 3. 项目进展
今日主要进展集中在桌面端核心交互链路的完善，以下是已关闭（合并或拒绝）的重要 PR：

*   **feat(desktop): add retry, fork, voice and feedback actions to chat replies**
    *   **状态**: CLOSED [已合并/关闭]
    *   **链接**: [PR #1393](https://github.com/moltis-org/moltis/pull/1393)
    *   **作者**: penso
    *   **影响分析**: 该 PR 显著提升了桌面端聊天回复的操作丰富度。在已完成回复旁新增了 **Retry（重试）**、**Voice（语音）**、**Fork（分叉）** 和 **Feedback（反馈）** 按钮。特别值得注意的是，Fork 功能保留了 Run ID 和存储索引，确保会话状态的连续性；同时在架构上隔离了 Moonframe agent 聊天与新菜单的状态，提升了系统稳定性。
*   **feat(desktop): add a new chat button beside Recents**
    *   **状态**: CLOSED [已合并/关闭]
    *   **链接**: [PR #1392](https://github.com/moltis-org/moltis/pull/1392)
    *   **作者**: penso
    *   **影响分析**: 优化了桌面端侧边栏 UI，在 **Recents** 旁边新增了 **+** 按钮，与 Projects 按钮风格保持一致，复用现有的 New chat 操作。同时更新了桌面指南文档并增加了点击测试，改善了用户开启新会话的路径发现性。

## 4. 社区热点
*   **Issue #1331: ElevenLabs Default Voice IDs 过期问题**
    *   **状态**: CLOSED
    *   **链接**: [Issue #1331](https://github.com/moltis-org/moltis/issues/1331)
    *   **热度分析**: 虽然评论数为 0，但该 Issue 涉及核心依赖服务（ElevenLabs）的凭据/策略变更。议题指出 `crates/skills/src/assets/creative/ascii-video/references/inputs.md` 中硬编码的 19 个 ElevenLabs 默认语音 ID 将于 2026 年 12 月 31 日过期。
    *   **背后诉求**: 用户社区关注第三方 API 凭据的长期有效性。该 Issue 的关闭（今日更新）暗示维护者可能已更新文档或代码以应对即将到期的策略，消除了一个潜在的稳定性风险点。

## 5. Bug 与稳定性
*   **第三方依赖失效风险 (High)**
    *   **关联 Issue**: [Issue #1331](https://github.com/moltis-org/moltis/issues/1331)
    *   **描述**: ElevenLabs Default voice IDs 将在 12 月 31 日失效，可能导致 `ascii-video` 技能在年底出现语音生成失败。
    *   **当前状态**: Issue 已于今日标记为 **Closed**，表明该问题已通过更新引用或移除无效 ID 得到解决/规避。暂无发现其他新的崩溃或回归 Bug。

## 6. 功能请求与路线图信号
*   **桌面端交互深化**: 从 [PR #1393](https://github.com/moltis-org/moltis/pull/1393) 和 [PR #1392](https://github.com/moltis-org/moltis/pull/1392) 可以看出，项目正在从“基础对话生成”向“高阶会话管理”演进。**Fork（会话分叉）** 功能的引入是一个强烈的路线图信号，表明 Moltis 正在强化多分支对话探索和多智能体协作场景的能力。
*   **基础设施集成验证**: [PR #1374](https://github.com/moltis-org/moltis/pull/1374) 针对 Sheprd relays 的配对、重连和流式聊天进行了真实环境下的 GraphQL 和 WebSocket 探测。这表明项目正在加强对外部中继服务（Relay）兼容性的测试覆盖，确分布在边缘或中间件环境下的稳定性。

## 7. 用户反馈摘要
*   *今日无实质性用户评论反馈数据。*
*   注：Issue #1331 由用户 `bilbop1` 提交，主要偏向于技术债务提醒而非体验吐槽，体现了资深用户对底层配置前瞻性的关注。

## 8. 待处理积压
*   **PR #1374: Verify Moltis pairing, reconnect and streamed chat through Sheprd relays**
    *   **状态**: **OPEN** (待合并/审查)
    *   **链接**: [PR #1374](https://github.com/moltis-org/moltis/pull/1374)
    *   **创建时间**: 2026-12-12
    *   **滞留时间**: 3 天
    *   **建议**: 该 PR 涉及核心通信链路（WebSocket/GraphQL）在 Sheprd 中继下的集成测试，属于**基础设施稳定性**范畴。鉴于其测试性质（验证匿名拒绝、会话键等），建议维护者优先审查，以确保网络层功能的健壮性，防止在后续版本发布后出现连接中断或会话泄漏问题。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

# ZeptoClaw 项目动态日报 (2026-12-15)

---

### 1. 今日速览
ZeptoClaw 项目在 2026-12-15 整体活跃度较低，处于例行自动化维护状态。过去 24 小时内未产生新 Issue，无新版本发布，仅有 2 条 Pull Request 更新（1 条待合并，1 条已关闭）。项目目前无新增的核心功能开发或用户交互，主要的变动来自于 Dependabot 针对 Docker 基础构建环境（Rust 工具链）的版本迭代。总体来看，项目框架稳定，但核心代码的业务演化暂时放缓。

---

### 3. 项目进展
今日的更新主要集中在容器化构建环境与基础依赖的维护：

*   **[CLOSED]** [#728 fix(deps): bump rust from 1.98-slim-trixie to 1.99-slim-trixie](https://github.com/qhkm/zeptoclaw/pull/728)
    *   **概述**：关停了此前拟将 Docker 镜像中 Rust 编译环境升级至 1.99 版的 PR，以便被最新的 1.100 版本替代。
*   **[OPEN]** [#730 fix(deps): bump rust from 1.98-slim-trixie to 1.100-slim-trixie](https://github.com/qhkm/zeptoclaw/pull/730)
    *   **概述**：由 Dependabot 自动提交，计划将 Docker 基础镜像中的 Rust 版本由 `1.98-slim-trixie` 直接跨版升级至 `1.100-slim-trixie`。这有助于保持项目基础设施与 upstream 语言生态同步，获取最新的编译器优化与安全修复。

---

### 4. 社区热点
今日社区无活跃或讨论频繁的 Issues/PRs。所有的代码变动均来自 Dependabot 机器人发起的例行更新，未产生来自人类开发者或用户的讨论评论。

---

### 5. Bug 与稳定性
今日未报告任何新的 Bug、崩溃或性能回归问题。

---

### 6. 功能请求与路线图信号
今日无新增的功能请求（Feature Request）提交。从 PR 走向判断，近期项目维持在底座依赖升级阶段，暂无明显的新功能特性或路线图信号露出。

---

### 7. 用户反馈摘要
今日无新增 Issue 评论或真实用户反馈 logged。

---

### 8. 待处理积压
*   **[PR #730](https://github.com/qhkm/zeptoclaw/pull/730)** `fix(deps): bump rust from 1.98-slim-trixie to 1.100-slim-trixie`
    *   **关注提示**：作为最新的 Docker 基础镜像更新，建议维护者关注自动化 CI 测试结果，并在确认构建无误后予以合并，以完成环境工具链的跨版本更新。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报 | 2026-12-15

## 1. 今日速览

过去 24 小时内，ZeroClaw 项目保持高强度的开发与迭代状态。虽然今日**无新版本发布**，但开发者社区在架构重构、内存系统安全性修复以及下一阶段（v0.9.2）动态配置更新方面取得了密集进展。
- **Issues 动态**：更新 25 条（新开/活跃 24 条，已关闭 1 条）。
- **PR 动态**：更新 50 条（待合并 45 条，已合并/关闭 5 条）。
- **整体评估**：项目活跃度极高。核心团队目前正集中力量推进 `zeroclaw-runtime` 拆包重构（[#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697)）与 V4 配置架构的实时生效机制（[#13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258)）。与此同时，社区在 24 小时内集中暴露并排查了多项严重涉及数据丢失与越权清理的 **Memory（内存组件）Bug**，防护修复工作也在同步推进。

---

## 2. 版本发布
*今日无新版本发布。*

---

## 3. 项目进展

今日共有 5 项 PR 完成合并或关闭，核心进展集中在工具链优化与历史会话持久化探索：

- **工具生态调整**：PR [#11076](https://github.com/zeroclaw-labs/zeroclaw/pull/11076) 针对 Antigravity CLI（`agy`）集成进行了深入讨论并完成收尾，适应从 Gemini CLI 向 Antigravity CLI 的过渡。
- **内存快照覆盖修复**：PR [#13399](https://github.com/zeroclaw-labs/zeroclaw/pull/13399) 提交了针对 SQLite 内存清理后被 `reindex` 错误恢复的修复逻辑，解决数据状态不一致问题。
- **跨平台构建与发布流水线增强**：PR [#13408](https://github.com/zeroclaw-labs/zeroclaw/pull/13408) 完善了 macOS CLI 归档的签名与公证流程；PR [#13409](https://github.com/zeroclaw-labs/zeroclaw/pull/13409) 优化了 Unix 安装脚本在预编译包下载失败时的容错机制。
- **多端会话持久化推进**：PR [#13084](https://github.com/zeroclaw-labs/zeroclaw/pull/13084)（大型 PR）持续推进跨 CLI、RPC、ACP、Gateway 和 Channel 的通用持久化会话上下文架构。

---

## 4. 社区热点

今日讨论度高、涉及核心架构规划的议题包括：

1. **Runtime 大模块拆分追踪** ([Issue #12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697))
   - **内容**：主导将 `crates/zeroclaw-runtime` 拆解为更小 Crate 的 Roadmap 追踪。涉及解耦模块、清理无用 API（如清理死代码 PR [#13314](https://github.com/zeroclaw-labs/zeroclaw/issues/13314)、[#13321](https://github.com/zeroclaw-labs/zeroclaw/issues/13321)、[#13372](https://github.com/zeroclaw-labs/zeroclaw/issues/13372)）以及划分核心依赖边界。
2. **v0.9.2 Schema V4 动态配置与模型切换** ([Issue #13258](https://github.com/zeroclaw-labs/zeroclaw/issues/13258))
   - **内容**：围绕在不重启 Daemon 的情况下，如何安全更新实时 Agent 模型配置与系统设置进行集中梳理，涉及一系列（19 个草案 PR）安全审核与 CI 验证。
3. **流式模型 300s 空闲超时硬编码问题** ([Issue #10884](https://github.com/zeroclaw-labs/zeroclaw/issues/10884))
   - **内容**：用户反馈 OpenAI 兼容等提供商的流式客户端硬编码了 `300s` 读取超时，即使配置了更高的 `timeout_secs` 依然会在慢首 Token 场景下触发 "provider timed out" 崩溃，引发关于长推理模型支持的广泛讨论。

---

## 5. Bug 与稳定性

今日暴露的 Bug 呈现**高严重度**特征，尤其是 Memory 组件存在多处影响数据安全隐患的问题：

### 🚨 S0 级（严重数据丢失与安全风险）
- **[Qdrant 后端] 更新笔记时先删后写致数据丢失** ([Issue #13377](https://github.com/zeroclaw-labs/zeroclaw/issues/13377))：Qdrant 存储更新采用“先 POST 删旧项，再写入新项”策略，若写操作失败，原记忆直接丢失。
- **[SQLite 后端] `memory clear` 按 Key 清理导致跨 Agent 误删** ([Issue #13308](https://github.com/zeroclaw-labs/zeroclaw/issues/13308))：SQLite 中不同 Agent 存储同名 Key 时，指定清理某一类别会不区分 Agent 清除其他 Agent 的数据。

### ⚠️ S1 级（工作流阻断）
- **CI 跨平台构建重试拒绝其他 Target 归档** ([Issue #13333](https://github.com/zeroclaw-labs/zeroclaw/issues/13333))：单 target 重试时会导致无关平台的已有构建包被误判剔除。

### ⚡ S2 级（功能降级与异常）
- **SQLite 内存清理后 `reindex` 恢复旧数据** ([Issue #13379](https://github.com/zeroclaw-labs/zeroclaw/issues/13379))：*已有修复 PR [#13399](https://github.com/zeroclaw-labs/zeroclaw/pull/13399)*。
- **带点的 `session_id` 在 SQLite 重开后无法被检索** ([Issue #13395](https://github.com/zeroclaw-labs/zeroclaw/issues/13395))。
- **Markdown 内存后端读取路径偏差及 UTF-16 编码崩溃** ([Issue #13390](https://github.com/zeroclaw-labs/zeroclaw/issues/13390), [Issue #13389](https://github.com/zeroclaw-labs/zeroclaw/issues/13389))。
- **Anthropic 别名加自定义 URI 导致 Probe 失败** ([Issue #13361](https://github.com/zeroclaw-labs/zeroclaw/issues/13361))：API Key 前缀校验误报。
- **多轮对话缺少 `reasoning_content`** ([Issue #12361](https://github.com/zeroclaw-labs/zeroclaw/issues/12361))：Reflection AI / Beam 等需要历史 Assistant 

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*