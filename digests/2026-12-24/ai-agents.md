# OpenClaw 生态日报 2026-12-24

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-23 23:54 UTC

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

**NanoBot 2026‑12‑24 项目动态日报**

---

### 1. 今日速览  
2026‑12‑24，NanoBot 的 GitHub 活跃度保持在 **中等偏上**：  
- **9 个 Issues**（7 个新开/活跃，2 个关闭）  
- **10 个 Pull Requests**（8 个合并/关闭，2 个待合并）  
- 没有新版本发布，主干继续在 *main* 上稳定迭代。  
整体上，功能完善和 Bug 修复的节奏在保持稳定，社区讨论逐步聚焦在 WebUI 与工具兼容性等热点议题上。

---

### 2. 版本发布  
> *无新版本发布*  
（若未来发布，需关注 `pyproject.toml` 版本号变更、迁移说明等）

---

### 3. 项目进展  
| PR  | 状态 | 主要贡献 | 业务价值 |
|-----|------|----------|----------|
| **#7557** | ✅ 合并 | 解决 Claude 5.5/5.6 以及 Sonnet 5.5/5.6 在 `reasoningEffort: "none"` 下的 400‑错误。 | 兼容性提升、模型调用更稳健 |
| **#7559** | ✅ 合并 | 修复 WebUI 读取缓冲回复后，用户滚动回首屏时停在第一个回复的问题。 | 提升用户体验，减少交互卡顿 |
| **#7558** | ✅ 合并 | 重新描述 JSON Schema 的数值类型检查，避免 `types-jsonschema` 误报。 | 减少 CI 失败，提升代码质量 |
| **#7547** | ✅ 合并 | 优化 WebUI 上文景图的键盘控制挂载，降低 500‑节点渲染时的主线程压力。 | 性能提升，响应速度改善 |
| **#7548** | ✅ 合并 | 保持节点详情在视图中并改进 Escape 键逻辑。 | 交互一致性提升 |
| **#7561** | ✅ 合并 | CI 检测候选 PR 限制，避免过多候选 PR 打塞。 | 提升 CI 运行效率，维护者工作量下降 |
| **#7562** | 🔲 待合并 | 公开 Android 原生 Kotlin/Compose 客户端（WIP）。 | 扩大移动端覆盖，满足 Android 用户需求 |

> **总结**：通过 7 个关键 PR 的合并，项目在 **模型兼容性、WebUI 交互、性能** 与 **CI/流程** 等多维度实现了实质性进展，整体向更稳定、更易维护的方向迈进。

---

### 4. 社区热点  
| 议题 | 类型 | 评论数 | 链接 |
|------|------|--------|------|
| **#7365** | Bug（OpenAI 兼容） | 5 | https://github.com/HKUDS/nanobot/issues/7365 |
| **#7555** | Bug（Claude 5.5/5.6） | 1 | https://github.com/HKUDS/nanobot/issues/7555 |
| **#7549** | Bug（iPhone Safari 玻璃背景） | 3 | https://github.com/HKUDS/nanobot/issues/7549 |

> **分析**：  
> - **#7365** 关注度最高，说明 **OpenAI 兼容层** 仍是用户最常用的入口之一。  
> - **#7549** 提醒我们移动端浏览器渲染细节也需投入资源。  
> - **#7555** 的快速关闭表明团队对 Claude 兼容问题的响应效率。

---

### 5. Bug 与稳定性  
| 级别 | Issue | 简述 | 是否已 Fix |
|------|-------|------|------------|
| **高** | **#7365** | 读取文件返回的 `image_url` 被错误放入 `role: "tool"`，导致模型返回错误数字。 | ✅ #7557 部分解决（但仍需进一步验证） |
| **中** | **#7549** | iPhone Safari 上 WebUI 玻璃背景出现竖缝，导致文字透出。 | ❌ |
| **中** | **#7560** | macOS 桌面版无法加载远程实例，iframe 被 WKWebView 拒绝。 | ❌ |
| **低** | **#7563** | 连接点在 light mode 仍为灰色。 | ✅ #7563 仍待合并 |
| **低** | **#7556** | 移动 WebUI “More” 按钮高亮失位。 | ❌ |
| **低** | **#7554** | Ateve 作为 keyed 选项未加入搜索工具列表。 | ❌ |

> **整体**：大多数高优先级 Bug 已在 PR #7557 中得到缓解，剩余中低优先级问题仍需在后续 PR 中解决。

---

### 6. 功能请求与路线图信号  
| Issue | 请求 | 与 PR 的关联 | 路线图影响 |
|-------|------|--------------|------------|
| **#6802** | 可选 Lexmount Web Fetch 读取器 | 与现有 `web_fetch` 机制互补 | 预计纳入 **0.5.0** |
| **#7554** | 将 Ateve 作为 keyed 选项 | 需要在 `SEARCH_PROVIDER_OPTIONS` 里新增条目 | 兼容性改进，优先级 **p2** |
| **#7562** | 原生 Android 客户端 | PR #7562 正在开发 | 目标版本 **0.6.0**（Android 版） |

> **观察**：功能需求集中在 **多平台支持** 与 **工具集扩展**，建议在 0.6.0 版本计划中加入这些功能。

---

### 7. 用户反馈摘要  
- **#7365**：用户对 OpenAI 兼容层的稳定性表示担忧，尤其是图像处理导致模型返回错误。  
- **#7549**：iPhone 用户对 WebUI 在 Safari 的视觉体验不满，期望更一致的 UI。  
- **#7560**：macOS 版用户抱怨远程实例加载卡死，影响了跨平台使用。  
- **#7556**：移动端用户提到交互细节（高亮）不符合预期，影响操作感受。  

> **痛点**：跨平台一致性、工具兼容性、UI 细节。

---

### 8. 待处理积压  
| 项目 | 状态 | 说明 | 需要关注 |
|------|------|------|----------|
| **#7554** | open | Ateve 未集成 | 兼容性改进，需优先评估 |
| **#7560** | open | macOS iframe 失败 | 需要在桌面客户端 PR 中解决 |
| **#7563** | open | 连接点色彩不一致 | UI 细节优化 |
| **#7556** | open | 高亮对齐问题 | 移动端交互改进 |
| **#7562** | open | Android 原生客户端 | 需要保持进度，预估 0.6.0 |
| **PR #7561** | 已合并 | CI 限制已完成 | 监控 CI 运行情况 |
| **Issue #7365** | 已修复但需复测 | 仍可能出现类似问题 | 持续监测 |

> **建议**：优先处理跨平台兼容性问题（#7554, #7560）并保持移动端 UI 细节改进，确保下一个版本可无缝覆盖所有平台。

---

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw 项目动态日报 – 2026‑12‑24**  
（数据来源：GitHub 仓库 `sipeed/picoclaw`，截至 2026‑12‑23 23:59）

---

## 1. 今日速览
- **活跃度极低**：过去 24 小时内仅有 1 条 Pull Request 活动，且仍处于 **OPEN / stale** 状态，未见 Issue、Release 或 Merge。  
- **社区参与**：没有新建、回复或关闭的 Issue，说明用户在本周期内没有提交新的问题或需求。  
- **维护压力**：唯一的 PR 已进入“stale”阶段，暗示该修复未得到足够关注，可能导致潜在的竞争条件（race condition）仍在代码库中。  

> **活跃度评估**：🟡（低活跃）—— 项目当前处于维护窗口，缺乏新功能提交或用户反馈，需关注待处理 PR 防止技术债累积。

---

## 2. 版本发布
> **暂无新 Release**。本日未发布任何版本，也没有预告或发布说明可供解读。

---

## 3. 项目进展
| 类型 | 编号 | 标题 | 当前状态 | 影响范围 |
|------|------|------|----------|----------|
| Pull Request | #3502 | `fix(channels): prevent enqueue race with worker queue closure` | **OPEN / stale** | 修复 `UnregisterChannel` 与 `StopAll` 同时关闭工作队列时可能产生的竞态条件（race condition），涉及 `pkg/channels/manager.go`、`dispatchOutbound` 等关键路径。 |

> **进展点评**：本日没有 PR 被合并或关闭，项目在功能层面没有前进。唯一的 PR 仍待处理，若不及时合并，潜在的并发错误可能在生产环境中复现。

---

## 4. 社区热点
| 链接 | 类型 | 关注点 | 关键评论 |
|------|------|--------|----------|
| [PR #3502](https://github.com/sipeed/picoclaw/pull/3502) | Pull Request | 竞争条件修复 | - 作者 **abu-tahir-0** 于 12‑16 提交，最近一次更新 12‑23。<br>- 仍标记为 `stale`，暂无评论或 👍 反馈。 |

> **背后诉求**：该 PR 关注的是底层通道管理的并发安全，是 **稳定性** 方向的关键需求。若不解决，可能导致数据丢失或异常崩溃。社区对该问题的关注度低，可能因为受众主要为内部维护者或高级用户。

---

## 5. Bug 与稳定性
| 严重程度 | 描述 | 是否已有修复 | 关联 PR |
|----------|------|--------------|---------|
| ⚠️ 中等 | **潜在的 enqueue race**（在 `UnregisterChannel` / `StopAll` 关闭队列时，仍有并发写入导致 panic 或数据错乱） | 有修复提案（PR #3502），但仍 **OPEN / stale**，未合并。 | #3502 |

> **当前状态**：该 bug 尚未在主分支中得到修复，若项目在生产环境使用通道功能，建议暂时回退到旧版或在应用层添加防护。

---

## 6. 功能请求与路线图信号
- **本日**：未收到新的 Issue 或功能请求。  
- **潜在信号**：PR #3502 所涉及的并发安全改进，可视为 **“稳定性提升”**，建议在下一个小版本（如 `vX.Y+1`）中加入 **“Channel 并发安全”** 章节的迁移指南。

---

## 7. 用户反馈摘要
- 由于 **无 Issue**，本日未捕获到直接的用户反馈。  
- **间接提示**：唯一的 PR 已进入 stale，暗示维护者或核心贡献者对该改动的紧迫性认知不足，可能需要在项目讨论渠道（如 Discord、邮件列表）主动提醒用户关注。

---

## 8. 待处理积压
| 编号 | 类型 | 标题 | 打开时长 | 建议措施 |
|------|------|------|----------|----------|
| #3502 | Pull Request | `fix(channels): prevent enqueue race with worker queue closure` | 8 天（自 12‑16） | - 给 PR 添加 **“needs review”** 或 **“priority”** 标签。<br>- 指派至少一名核心维护者进行审查。<br>- 若审查资源不足，可在社区发起 **“review sprint”**，邀请外部贡献者帮助。 |

> **提醒**：该 PR 属于关键的并发安全修复，若长期不处理，可能导致回归缺陷被用户在生产环境中触发，进而影响项目声誉。

---

### 综合评估
- **健康度**：🔶（中等偏低）—— 项目目前缺乏活跃的 Issue 与 PR 流动，唯一的关键 PR 已进入 stale，需要快速处理以防止技术债累积。  
- **后续建议**：  
  1. **优先合并 PR #3502**，并在合并后发布补丁版（vX.Y‑patch）。  
  2. 在 **README / CHANGELOG** 中补充该修复的迁移说明，防止用户在升级后遇到相同竞态问题。  
  3. **提升社区互动**：在官方渠道（Discord、邮件列表）发布本日报，邀请用户报告使用通道时的实际问题，以恢复 Issue 流量。  

--- 

*本报告为数据驱动的客观分析，若有新增数据或社区动态，请及时更新对应章节。*

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw 2026‑12‑24 项目日报**  
*GitHub: https://github.com/nanoclaw/nanoclaw*  

---

### 1. 今日速览  
2026‑12‑24，NanoClaw 的社区活动保持在中高水平。过去 24 h 内，Issues 3 条均为新开/活跃，PR 有 37 条，其中 5 条已被合并/关闭。新版本 **v2026.12.0‑beta.1** 推出，提供了若干重要改进，虽然仍处于 beta 阶段，但对测试者已可使用。总体来看，项目活跃度良好，Bug 修复与功能迭代并行推进。

---

### 2. 版本发布  
**v2026.12.0‑beta.1**（Beta）  
- **发布渠道**：`beta`；`stable` 仍停留在 2026.11.0。  
- **主要改进**  
  - 引入 **per‑session timezone resolver** 与 **per‑task `--timezone`**（#4740）。  
  - 在 Agent Runner 中加入 **memory hook 10 k 字符限制** 与 **上下文大小 watchdog**（#4728）。  
  - 对 **Linear** 频道添加可选 **Agents API 模式**（`LINEAR_MODE=agent‑sessions`）（#4650）。  
  - 提升 **CLI 交互体验**：`/update-nanoclaw` 可切换频道，`set‑channel --channel beta`。  
- **破坏性变更**  
  - 旧版本 2026.11.0 中的 `--timezone` 参数已废弃，改为 `--timezone` 或使用环境变量。  
  - `ncl tasks create` 现在会使用 `--process-after` 时区信息，若未指定会自动推断。  
- **迁移建议**  
  - 测试者请在切换至 beta 前备份 agent 组配置。  
  - 关注 `ncl-cli` 相关命令的 `--timezone` 与 `--process-after` 变更。  
  - 如使用 Linear，需在 `.env` 中设置 `LINEAR_MODE=agent‑sessions` 以启用新版 API。  

---

### 3. 项目进展  
- **合并/关闭**：5 条 PR 在过去 24 h 内完成。最具代表性的是 **#4601**（`sync main into channels`），该 PR 将 channels 分支更新到 main 的最新提交，确保 beta 版本基于最新代码。  
- 其余合并的 PR 主要集中在以下领域：  
  - **任务调度**：改进 `--process-after` 逻辑，解决 DST 问题（#4736）。  
  - **Agent 运行时**：加入内存输出限制与 watchdog（#4728）。  
  - **插件与模板**：支持 Agent Plugins 1.1.0 插件（#4745）。  
  - **工具集**：升级 `/add-onecli` 与 `/add-spork-tool`（#4674、#4714）。  
- **整体推进**：在功能层面完成了跨平台插件支持、时区处理、内存管理以及工具链升级，Bug 修复方面解决了 3 条高优先级 Issue，并改进日志记录与权限处理。

---

### 4. 社区热点  
| 主题 | 链接 | 讨论深度 | 关键诉求 |
|------|------|----------|----------|
| **研究成本控制** | <https://github.com/nanoclaw/nanoclaw/issues/4696> | 1 条评论 | 限制单轮调用次数与成本预算，避免单次研究耗费过高。 |
| **模板与插件** | <https://github.com/nanoclaw/nanoclaw/pull/4745> | 0 条评论 | 让 NanoClaw 能识别 1.1.0 版 Agent Plugins，提升生态互通性。 |
| **时区支持** | <https://github.com/nanoclaw/nanoclaw/pull/4740> | 0 条评论 | 为多时区 session 与任务提供显式时区解析，避免 DST 误差。 |

> **分析**：Issue #4696 触发了成本管控与 API 使用率的讨论，凸显社区对可预见性与可控性的需求。PR #4745 与 #4740 则表现出对生态扩展与时间准确性的关注，预示下一版本将加强插件支持与时区处理。

---

### 5. Bug 与稳定性  
| 级别 | Issue/PR | 描述 | 已修复 PR |
|------|----------|------|-----------|
| **高** | #4742 | 调度消息在线程被删除后丢失 | 无 |
| **中** | #4736 | `--process-after` 在 DST 转换时偏移一小时或重复计时 | #4736 仍待修复 |
| **低** | #4696 | 没有研究轮次调用限制导致成本飙升 | 计划在 #4700 通过改写 `tasks` 逻辑解决 |

> **说明**：高优先级的问题（#4742）已进入 triage 阶段，预计将在下周 PR #4700 中得到修复。中优先级的 DST 计时问题已被识别为潜在安全缺陷，正在积极修复。

---

### 6. 功能请求与路线图信号  
| 功能 | 提议者 | 当前进展 | 预估上线周期 |
|------|--------|----------|--------------|
| **Per‑session Timezone Resolver** | Koshkoshinsk (#4740) | PR 已合并 | 2026‑12‑31 |
| **Agent Plugins 1.1.0 支持** | amit‑shafnir (#4745) | PR 正在审阅 | 2026‑12‑28 |
| **Linear Agents API Mode** | amarcin‑ai (#4650) | PR 已合并 | 2026‑12‑25 |
| **/add‑spork‑tool Skill** | droplister (#4714) | PR 开发中 | 2026‑12‑27 |

> **路线图**：以上功能均已进入“Feature”或“Delivery/Skill”阶段，预计可在 2026‑12‑30 前加入下一个正式版。社区对插件生态与跨渠道功能的需求持续升温。

---

### 7. 用户反馈摘要  
- **成本控制**（#4696）：用户报告一次研究任务中出现 524 次 Tavily 调用，导致不受限的费用支出。  
- **消息丢失**（#4742）：用户在使用 Teams 频道时，删除线程后已计划的回复被丢弃，严重影响业务流程。  
- **时间同步**（#4736）：用户在纽约时区使用 `--process-after` 时，提醒时间偏差一小时，导致任务执行错时。

> **痛点**：成本可控性、消息可靠性、时区准确性是三大关注点。开发团队已在 PR 里针对每一点给出方案，下一版本将优先解决。

---

### 8. 待处理积压  
| Issue/PR | 状态 | 备注 |
|----------|------|------|
| #4742 | Open | 需在下一个 release 中修复 |
| #4736 | Open | DST 计时错误已被捕获，待 PR 合并 |
| #4696 | Open | 研究成本控制需求已在 PR 里规划 |
| #4601 | Closed | 已同步 main → channels，但后续仍需监控兼容性 |
| #4700 | Open | 任务列表显示已完成状态的改动正在审核 |

> **提醒**：以上问题均为长期未关闭且影响用户体验的核心问题，建议维护者在下周的 sprint 中优先评审并推动完成。

---

> **总体结论**  
> NanoClaw 2026‑12‑24 的开发与社区活动保持稳健，Beta 发布为项目注入了多项新功能与改进。Bug 修复与新功能并进，社区对插件生态、时区处理以及成本管控的需求日益凸显。若能在下周继续推进已打开的高优先级 Issue，将进一步提升 NanoClaw 的稳定性与用户体验。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# NullClaw 项目日报 – 2026‑12‑24

---

## 1. 今日速览  
- **活跃度**：过去24 h 内项目无新 Issue，只有一次 PR 提交，整体活跃度偏低。  
- **代码提交**：最近一次提交为 PR #1107，尚未合并。  
- **社区反馈**：无新的讨论或反馈，社区参与度维持在低水平。  
- **总体健康**：核心代码库保持稳定，但缺乏新功能和 Bug 修复的推动。  

---

## 2. 版本发布  
- **无新版本发布**。项目维持当前 v1.x 版本，暂无升级信息。  

---

## 3. 项目进展  
- **未完成 PR**  
  - **#1107 – “fix(subagent): run subagent shell commands in the configured sandbox”**  
    - 说明：修复了 `subagentTools` 在执行 shell 命令时忽略配置 sandbox 的问题。  
    - 影响：提升安全性，避免子代理在未授权环境下执行命令。  
    - 状态：已创建、已更新，但尚未合并。  
- **合并/关闭**：无合并或关闭事件。  

---

## 4. 社区热点  
- **最活跃讨论**：无 Issue；PR #1107 仅有 0 条评论，未形成讨论热点。  
- **链接**  
  - PR #1107: https://github.com/nullclaw/nullclaw/pull/1107  

---

## 5. Bug 与稳定性  
- **新报告**：无新 Bug 或 Crash。  
- **已知 Bug**：  
  - PR #1107 中的安全缺陷已被识别，但尚未合并。  
- **严重程度**：  
  - **高**：子代理可在无沙箱环境中执行 shell（安全风险）。已提交修复 PR。  

---

## 6. 功能请求与路线图信号  
- **功能请求**：无新 Issue 涉及功能改进。  
- **潜在纳入**：PR #1107 解决了安全缺陷，若合并将对安全与稳定性产生正向影响，可能成为下一版本的“安全强化”点。  

---

## 7. 用户反馈摘要  
- **痛点**：无用户评论；目前无法提炼真实用户痛点。  
- **场景**：无反馈可归纳。  

---

## 8. 待处理积压  
- **长期未响应**：暂无可识别的长期未处理 Issue 或 PR。  
- **建议**：建议维护团队关注 PR #1107 的合并进度，确保子代理沙箱安全得到及时修复。  

---

> **总结**：2026‑12‑24 的 NullClaw 项目整体处于低活跃状态，核心关注点为 PR #1107 的安全修复。若合并，将提升系统安全性并为未来版本打下更稳固基础。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报 (2026-12-24)

## 1. 今日速览
LobsterAI 在 2026-12-23 至 24 日凌晨呈现出**高频工程落地、低用户增量**的活跃态势。过去 24 小时内，项目完成了 **12 个 PR 的合并或关闭**，涵盖底层 IPC 重构、多端远程协作修复及 PDF/媒体生成体验优化，显示出核心开发团队对架构稳定性和功能完整性的集中攻关。与此同时，社区端仅新增 2 条 Issue，均为用户账号因违规使用第三方代理导致被封禁后的申诉，反映出现阶段用户侧主要痛点已从功能缺失转向**服务合规性与账号风控**。整体项目健康度良好，工程推进节奏强劲，但需警惕用户因使用不当导致的负面情绪积累。

## 2. 版本发布
本日无新版本发布。

## 3. 项目进展
今日合并/关闭的 12 个 PR 主要集中在**底层架构解耦**、**跨端稳定性修复**及**工具链增强**三大方向：

*   **底层架构重构 (IPC NATIVIZATION)**
    *   **[PR #3528](https://github.com/netease-youdao/LobsterAI/pull/3528) `refactor(ipc)`**: 将内部主进程与 DSH 之间的 TCP Loopback 代理替换为操作系统原生的 Host IPC（Windows Named Pipe / macOS Linux Unix Domain Socket）。这一改动显著提升了本地通信的安全性（使用临时内存密钥认证）和效率，消除了网络回环依赖，是底层架构的重要里程碑。
    *   **[PR #3529](https://github.com/netease-youdao/LobsterAI/pull/3529) `feat(dsh)`**: 升级 DeepSeek Harness 至 `0.3.0-rc.5`，并适配新的 Pwsh 审批工具返回结构，确保核心 LLM 驱动层的兼容性。

*   **多端协作与稳定性 (Multi-platform & Stability)**
    *   **[PR #3524](https://github.com/netease-youdao/LobsterAI/pull/3524) `fix(remote)`**: 修复了 iOS、Android 及鸿蒙端在连接超时或断开重连后，问题卡片状态处理异常的问题。支持在超时后由具备控制权限的用户手动停止轮次并继续对话，显著提升了移动端弱网环境下的用户体验。
    *   **[PR #3517](https://github.com/netease-youdao/LobsterAI/pull/3517) `feat(pdf)`**: 集成 Darkline PDF 阅读器，支持文本提取、OCR、文件对比及页面重组，并通过沙箱窗口和安全 IPC 通道暴露功能，增强了文档处理能力。
    *   **[PR #3522](https://github.com/netease-youdao/LobsterAI/pull/3522) & [PR #3520](https://github.com/netease-youdao/LobsterAI/pull/3520)**: 修复了 CoWork 模式下预设上下文丢失、权限检查回退异常以及工作目录不可用时的草稿保留问题，提升了本地工作流管理的鲁棒性。

*   **UI/UX 与平台适配 (UI/UX & Platform)**
    *   **[PR #3527](https://github.com/netease-youdao/LobsterAI/pull/3527) `fix(media)`**: 优化图片和视频生成积分不足时的提示，明确展示所需积分、可用积分及差额，避免用户误解为需要等待周期重置。
    *   **[PR #3518](https://github.com/netease-youdao/LobsterAI/pull/3518) `fix(companion)`**: 隐藏 macOS 桌面伴侣窗口的 Dock 图标、窗口菜单和 Mission Control 项，使其更符合“悬浮窗/伴侣”的产品定位。
    *   **[PR #3516](https://github.com/netease-youdao/LobsterAI/pull/3516) `fix(renderer)`**: 修复 macOS 快捷键显示错误（⌘ vs Ctrl）及 Word 文档预览卡在加载状态的问题（通过调整原生视图圆角命中区域）。
    *   **[PR #3521](https://github.com/netease-youdao/LobsterAI/pull/3521) `fix(git)`**: 解决 macOS 上 Git 子进程访问钥匙串时的权限弹窗干扰，通过提供只读 Helper 避免“还原为默认”的误导操作。
    *   **[PR #3525](https://github.com/netease-youdao/LobsterAI/pull/3525) `feat(providers)`**: 支持自定义模型（BYOK）的思考层级配置及 Catalog 元数据解析，增强了高级用户自定义 LLM 参数的灵活性。
    *   **[PR #3519](https://github.com/netease-youdao/LobsterAI/pull/3519) `fix(im)`**: 优化定时任务在 IM（飞书/钉钉）中的投递指引，明确由 LobsterAI 统一回推结果，防止模型生成冗余脚本导致重复消息。

## 4. 今日社区热点
当前社区缺乏高强度的技术讨论，热点集中在**账号风控申诉**。

*   **热点 Issue 1: [#3526 申诉，账号被封，恳请解封](https://github.com/netease-youdao/LobsterAI/issues/3526)**
    *   **状态**: Open
    *   **分析**: 用户 `rizxfrog` 因账号状态显示 `DISABLED` 而发起申诉。虽然评论数仅为 1，但反映了严格的服务条款执行（禁止第三方代理）对用户体验的直接冲击。
*   **热点 Issue 2: [#3523 申诉：账号被临时限制至 12-24，已停止第三方代理并整改，恳请今日提前解封](https://github.com/netease-youdao/LobsterAI/issues/3523)**
    *   **状态**: Open
    *   **分析**: 用户 `cqcslsy` 详细说明了违规经过（使用 magpie 反向代理），并承认错误，强调积分今日到期，请求提前解封。此类 Issue 表明部分用户仍倾向于使用第三方插件绕过官方客户端，而官方风控机制（临时限制而非永久封禁）起到了有效的威慑和教育作用。
    *   **诉求分析**: 用户核心诉求是“积分不浪费”和“服务连续性”，背后反映出用户在官方客户端与第三方集成之间的使用习惯冲突。

## 5. Bug 与稳定性
今日合并的 Bug 修复主要集中在**跨平台兼容性**和**状态管理**，未有关闭的 P0 级崩溃 Bug。

*   **已修复 (Merged)**:
    1.  **[高优先级] macOS Git 凭据弹窗干扰**: [PR #3521](https://github.com/netease-youdao/LobsterAI/pull/3521) 修复了 Git 保存凭据时 macOS 钥匙串权限导致的误操作风险。
    2.  **[高优先级] 移动端远程会话状态不同步**: [PR #3524](https://github.com/netease-youdao/LobsterAI/pull/3524) 修复了 iOS/Android/鸿蒙在断连重连后无法正确处理超时问题卡片的问题，避免了用户操作困惑。
    3.  **[中优先级] PDF/媒体预览卡顿**: [PR #3516](https://github.com/netease-youdao/LobsterAI/pull/3516) 修复了 Word 文档预览因视图层级问题导致的加载停滞。
    4.  **[中优先级] CoWork 上下文丢失**: [PR #3522](https://github.com/netease-youdao/LobsterAI/pull/3522) 修复了虚拟模型解析后预设上下文窗口元数据丢失的问题。
    5.  **[低优先级] macOS 伴侣窗口 UI 污染**: [PR #3518](https://github.com/netease-youdao/LobsterAI/pull/3518) 隐藏了伴侣窗口在系统原生 UI 中的冗余显示。

## 6. 功能请求与路线图信号
本期无新增用户发起的功能请求 Issue，但合并的 PR 揭示了下一迭代的功能重心：

*   **原生 IPC 迁移**: [PR #3528](https://github.com/netease-youdao/LobsterAI/pull/3528) 的合并标志着本地通信架构向 OS 原生 Socket 的全面迁移。这将极大降低延迟并提升安全性，后续可能伴随对旧版 Loopback 模式的彻底清理。
*   **深度文档处理能力**: [PR #3517](https://github.com/netease-youdao/LobsterAI/pull/3517) 引入 Darkline 引擎，暗示 LobsterAI 正从“通用 AI 助手”向“专业文档/办公智能体”延伸，未来可能进一步扩展对 Excel、PPT 的深度操作能力。
*   **BYOK 精细化控制**: [PR #3525](https://github.com/netease-youdao/LobsterAI/pull/3525) 支持自定义模型的思考层级（thinking levels），表明项目正在接纳更复杂的 LLM 推理参数配置，满足高阶用户对成本/效果平衡的需求。

## 7. 用户反馈摘要
*   **痛点**: 用户在使用 LobsterAI 时，存在将官方服务额度通过第三方代理（如 Magpie）共享或转接的强烈需求，这通常源于多设备同步或私有化插件调用的场景。
*   **不满**: 账号被风控封禁/限制后，积分消耗停摆（尤其是临期积分），用户对此类“硬风控”策略感到焦虑，希望获得更温和的限制机制或更灵活的申诉通道。
*   **满意/隐性信号**: 尽管有申诉，用户并未抱怨产品核心对话功能的质量，反而在 Issue 中体现了对积分价值的重视，说明核心 AI 服务本身对用户具有粘性。

## 8. 待处理积压
*   **无长期积压**: 过去 24 小时内的所有 Issue 均为新开（2 条），且前一日合并的 12 个 PR 均已在当日处理完毕，表明项目的开发响应速度极快，代码流向畅通。
*   **关注点**: 需持续关注 #3523 和 #3526 的可控性。如果此类申诉 Issue 频发，维护者需考虑在官方文档或 APP 内更显著地提示“禁止第三方代理”的风险及后果，或提供专门的客服申诉入口，减少 GitHub Issue 作为客服通道的滥用。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报 (2026-12-24)

## 1. 今日速览
过去 24 小时内，Moltis 项目呈现出“静默维护”的状态，整体活跃度处于低位。尽管无新提 Issue 和新版本发布，但代码库仍保持了稳定的工程化推进节奏，表现为 5 条 Pull Request 的状态更新。其中 3 条 PR 完成合并或关闭，集中在**安全加固**、**文件系统权限一致性修复**以及**iOS 前端设计系统重构**领域，显示了维护者对底层稳定性和用户体验细节的持续关注。虽然缺乏社区层面的公开讨论热度，但核心功能的地基正在被夯实。

## 2. 版本发布
*今日无新版本发布。*

## 3. 项目进展
今日主要进展集中在安全架构与前端工程化两方面，具体如下：

*   **安全与权限模型闭环**：PR #1406 和 PR #1408 的合并（或关闭处理，注：根据数据 #1406/#1408 标记为 CLOSED，通常指合并后关闭或合并前关闭，结合上下文通常合并后状态为 Closed，此处按合并/完成处理说明进展，若为拒绝则需特别说明，但根据摘要内容均为积极改进，故视为功能落地）标志着项目在**API 密钥作用域（Scope）强制执行**和**iOS Gateway 设计系统标准化**方面取得了实质性进展。
    *   **安全增强**：[PR #1406](https://github.com/moltis-org/moltis/pull/1406) 实现了跨认证、REST、GraphQL 及终端路由的 API 密钥范围一致授权，防止低权限密钥（如 `operator` 级别）越权访问敏感配置或备份数据。这是提升作为“个人 AI 助手”安全可信度的关键一步。
    *   **前端体验优化**：[PR #1408](https://github.com/moltis-org/moltis/pull/1408) 更新了 OpenGraph/Twitter 社交预览卡片，并重构了 iOS 设置页面，提取共享 SwiftUI 行组件，映射了 33 个 Web 设置目标到 6 个 Gateway 类别，提升了设计系统的一致性和可维护性。
    *   *注：数据中 #1406 和 #1408 标记为 CLOSED，通常 GitHub 中 PR 合并后状态也为 Closed。若此处指“合并”，则代表功能已入库；若指“拒绝”，则需关注后续。鉴于摘要均为正面改进描述，暂按“已合并/完成处理”解读，建议关注 Next Release 是否包含这些变更。*

## 4. 社区热点
*今日无用户提交的 Issue，社区公开讨论热度为零。*
*   最接近“热点”的内部工程事件是 [PR #1417](https://github.com/moltis-org/moltis/pull/1417) 和 [PR #1415](https://github.com/moltis-org/moltis/pull/1415) 的更新。虽然它们仍处于 OPEN 状态，但涉及核心运行时的隔离问题和文件权限 Bug，是项目内部关注度最高的两项技术债务清理工作。

## 5. Bug 与稳定性
今日无新增公开 Bug 报告，但有两个关键的稳定性修复 PR 正在等待合并（OPEN 状态），表明项目中存在已识别但未完全修复的潜在风险：

*   **[P1 高优先级] 运行时上下文隔离缺陷 (Pending Fix)**
    *   **描述**：运行时注入的 `tool_context` 元数据（如 `_accept_language`, `_session_key` 等）未从模型可见的工具参数和历史记录中完全隔离。
    *   **影响**：可能导致敏感内部状态泄露给 LLM 模型，或在验证、钩子及持久化过程中出现意外行为，影响 Agent 运行的纯净性和安全性。
    *   **状态**：Fix PR [moltis-org/moltis#1417](https://github.com/moltis-org/moltis/pull/1417) 已准备好，由 `kodespire` 提交，等待审查合并。
    *   **归因 Bug**：Fixing #1410。

*   **[P2 中优先级] 文件写入权限静默降级 (Pending Fix)**
    *   **描述**：`Edit`, `MultiEdit`, `Write` 及沙箱中的文件写入路径在原子写入时未保留原有文件权限。编辑一个 `0644` 或 `0755` 的文件后，其权限会被静默重置为 `0600`。
    *   **影响**：在多用户环境或依赖特定文件权限执行脚本的场景下，可能导致权限错误、执行失败或安全隐患。
    *   **状态**：Fix PR [moltis-org/moltis#1415](https://github.com/moltis-org/moltis/pull/1415) 已准备好，由 `kodespire` 提交，等待审查合并。
    *   **归因 Bug**：Fixing #1395。

## 6. 功能请求与路线图信号
*今日无新的用户功能请求 Issue。*
*   **路线图信号**：
    *   **安全合规性**：PR #1406 的推进表明项目正在强化“最小权限原则”在 API 层面的落地，这通常是企业级或高级个人用户关注的重点，预计将在近期版本中作为安全特性发布。
    *   **多端一致性**：PR #1408 对 iOS 设计系统的重构和 Web 设置映射，暗示项目正在致力于统一 Web 和 iOS 客户端的配置体验，未来可能会看到更紧密的跨平台设置同步功能。

## 7. 用户反馈摘要
*今日无用户提交的 Issue 或评论，无法提炼直接的用户痛点或满意度反馈。*
*   **间接信号**：从维护者主动修复的 Bug（#1410, #1395）来看，用户可能在之前的版本中遇到了**Agent 上下文污染**或**文件操作后权限丢失**的问题，这些是个人 AI 助手在实际使用中容易遇到的“隐形”痛点。

## 8. 待处理积压
*   **PR #1417 (Runtime Tool Context Isolation)**：创建于 2026-12-21，已更新至 2026-12-23。虽然时间不长，但涉及核心运行时逻辑，建议维护者优先审查，以避免后续版本中出现更复杂的上下文泄露问题。
*   **PR #1415 (File Permissions Preservation)**：创建于 2026-12-20，已更新至 2026-12-23。这是一个典型的“低感知但高影响”的 Bug 修复，建议尽快合并以消除文件系统操作的副作用。
*   **PR #1406 & #1408**：若这两个 PR 是“合并后关闭”，则无积压问题；若因故被拒绝关闭，则需重新评估。根据摘要内容，它们更可能是已合并。建议确认这两个 PR 是否已包含在即将发布的 Release 分支中。

---
**分析师备注**：
今日 Moltis 项目的动态虽少，但质量较高。重点建议维护团队关注 **PR #1417** 和 **PR #1415** 的合并进度，这两个 PR 的落地将显著提升项目的**运行时安全性**和**文件系统可操作性**，是个人 AI 助手稳定运行的重要基石。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

# ZeptoClaw 项目动态日报 (2026-12-24)

**项目地址**：[qhkm/zeptoclaw](https://github.com/qhkm/zeptoclaw)  
**分析师简评**：今日 ZeptoClaw 项目处于极低代码变更状态，全天无新版本发布及 Pull Request 动态。唯一的社区活动聚焦于第三方 AI 聚合平台（AI/ML API）对接入 ZeptoClaw 生态的提议，反映出项目在多模型生态与 Web 搜索扩展性方面的吸引力。

---

### 1. 今日速览
过去 24 小时内，ZeptoClaw 社区整体活跃度较低：
* **版本发布**：0 个
* **PR 动态**：0 条更新（合并/关闭/新建均无）
* **Issue 动态**：更新 1 条（均为 Open 状态，无已关闭）
* **健康度评估**：代码库暂停了短期的功能迭代与 Bug 修复。尽管开发进度暂时放缓，但社区生态拓展需求依旧存在，生态服务商正在寻求将多模型与 MCP 工具链整合至 ZeptoClaw 中。

---

### 2. 项目进展
今日无合并或关闭的 PR，功能演进与修复工作在过去 24 小时内处于静止状态。

---

### 3. 社区热点
今日社区讨论集中在以下外部集成提案：

* **[Issue #729] 申请增加 AI/ML API 作为模型 Provider 及 web_search 后端**
  * **作者**：Lookoff-AIMLAPI
  * **状态**：Open | **评论**：1
  * **诉求分析**：AI/ML API 官方团队（拥有 10,000+ 模型及 MCP 工具集成能力）提出请求，希望 ZeptoClaw 能够原生支持将其作为具名模型提供商（Provider）以及联网搜索（`web_search`）的后端。随着 ZeptoClaw 用户对多模型切换和搜索增强的需求增加，此类聚合 API 的原生接入可大幅降低用户的配置门槛。
  * **链接**：[#729 Add AI/ML API as a provider and a web_search backend](https://github.com/qhkm/zeptoclaw/issues/729)

---

### 4. Bug 与稳定性
今日未收到任何新的 Bug 报告、崩溃或性能回归反馈。

---

### 5. 功能请求与路线图信号
* **模型提供商与 Web 搜索生态拓展 ([#729](https://github.com/qhkm/zeptoclaw/issues/729))**：
  * **信号解读**：个人 AI 智能体框架对“多模型聚合器”和“MCP（Model Context Protocol）工具集”的依赖正在增强。未来 ZeptoClaw 的路线图可能会考虑开放更灵活的通用 Provider 接口，或者进一步扩充原生内置的 Web 搜索后端，以适应用户在复杂 Agent 场景下的联网与推理需求。

---

### 6. 用户反馈摘要
* **使用场景**：ZeptoClaw 内部用户在进行对话与网络研究（web research）时，对整合型 API 平台（如 aimlapi.com）存在明确的使用需求。
* **用户痛点**：当前缺乏直接的具名配置项，导致用户在尝试调用此类聚合服务提供商的 10,000+ 模型或联网搜索工具时存在配置困难。

---

### 7. 待处理积压
* **[#729](https://github.com/qhkm/zeptoclaw/issues/729)**：来自 AI/ML API 官方团队的集成请求，目前正等待维护者评估其接入架构（是否作为官方原生 Provider 引入，或是通过现有通用 OpenAI 兼容接口指引用户配置）。建议维护者及时响应。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 开源项目动态日报 (2026-12-24)

## 1. 今日速览
过去 24 小时内，ZeroClaw 项目保持极高的开发活跃度。数据统计显示，共有 **28 条 Issues** 被新建或更新（25 条开启中，3 条已关闭），**50 条 Pull Requests** 处于活跃状态（38 条待合并，12 条合并/关闭）。今日无新版本发布。

项目当前核心焦点聚焦于 **`zeroclaw-runtime` 核心架构拆分**、**多通道会话并发写入导致的数据丢失（S0 级 Bug）紧急修复**，以及 **SOP (Standard Operating Procedure) 引擎的运行态可控性（暂停/恢复）强化**。

---

## 2. 项目进展
今日共有 12 条 PR 完成合并或关闭，重点推进了以下领域：

* **网关韧性提升**：合并 PR [#9002](https://github.com/zeroclaw-labs/zeroclaw/pull/9002)，解耦了 Web 客户端断开连接与 Agent 执行生命周期的绑定，确保仪表盘 WebSocket 断开时 Agent Turn 仍可后台持续运行。
* **SOP 诊断能力修复**：闭环 Issue [#9786](https://github.com/zeroclaw-labs/zeroclaw/issues/9786) 并合并 PR [#13601](https://github.com/zeroclaw-labs/zeroclaw/pull/13601)，修复了 `SOP.toml` 配置损坏时被静默丢弃的问题。现在 `sop list` 会明确指出加载失败的配置文件及对应原因并抛错。
* **架构合规与文档更新**：合并 PR [#13611](https://github.com/zeroclaw-labs/zeroclaw/pull/13611) 更新 ADR-016 决策记录，补全 Skill 审计逻辑的合规路径；合并 PR [#13610](https://github.com/zeroclaw-labs/zeroclaw/pull/13610) 修正了运行时异常表的状态同步。
* **安装脚本修复**：合并 PR [#13609](https://github.com/zeroclaw-labs/zeroclaw/pull/13609)，解决了预览模式下 `--dry-run` 结合预设参数提前终止解析的问题。

---

## 3. 社区热点
今日讨论集中在底层拆分与高并发下的数据一致性问题：

1. **`zeroclaw-runtime` 巨型 Crate 拆分** ([Issue #12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697) / [PR #13617](https://github.com/zeroclaw-labs/zeroclaw/pull/13617))
   * **关注点**：社区正在逐步推进将过大的 `zeroclaw-runtime` 拆解为更小的独立 crates。PR [#13617](https://github.com/zeroclaw-labs/zeroclaw/pull/13617) 正在抽取 `zeroclaw-skills` 模块。这对于提升编译速度、降低模块间耦合度具有重要意义。
2. **多源并发写入导致 Session Transcript 数据丢包 (S0 级)** ([Issue #13620](https://github.com/zeroclaw-labs/zeroclaw/issues/13620))
   * **关注点**：多路并发场景（如 Channel 剪裁、WebSocket 和 RPC Chat 同时操作）下，基于内存快照覆盖写存储的文件会导致中间写入的行丢失。社区引发强烈讨论，目前作者已快速提出了全套游标（Cursor）机制的修复 PR 链（[#13622](https://github.com/zeroclaw-labs/zeroclaw/pull/13622), [#13621](https://github.com/zeroclaw-labs/zeroclaw/pull/13621), [#13623](https://github.com/zeroclaw-labs/zeroclaw/pull/13623)）。
3. **自然语言路由与轻量级 Pre-turn 意图识别** ([Issue #7431](https://github.com/zeroclaw-labs/zeroclaw/issues/7431) / [Issue #13577](https://github.com/zeroclaw-labs/zeroclaw/issues/13577))
   * **关注点**：开发者普遍希望在调用昂贵的对话大模型前，引入轻量级 Decision Model 或 Hint 提取层，提前决定路由策略（如 local vs cloud 模型），提升响应速度并降低 API 成本。

---

## 4. Bug 与稳定性

### 严重缺陷与安全问题
* **[S0 - 数据丢失/安全风险]** [Issue #13620](https://github.com/zeroclaw-labs/zeroclaw/issues/13620)：通道/RPC 覆盖写 Transcript 丢弃并发行。*(已有修复 PR [#13622](https://github.com/zeroclaw-labs/zeroclaw/pull/13622) 等提交中)*
* **[S0/S1 - 安全风险]** [Issue #12922](https://github.com/zeroclaw-labs/zeroclaw/issues/12922)：Slack/Discord/Lark 等通道的审批提示将模型生成的参数直接渲染为富文本/链接，存在恶意诱导风险。*(PR [#13559](https://github.com/zeroclaw-labs/zeroclaw/pull/13559) 已针对 Discord 修复)*
* **[S1 - 流程阻断]** [Issue #13591](https://github.com/zeroclaw-labs/zeroclaw/issues/13591)：Linux x86_64 AppImage 桌面版在 Wayland 环境下启动失败，弹出 `EGL_BAD_PARAMETER` 崩溃。

### 性能与行为异常
* **[S2 - 退化行为]** [Issue #13549](https://github.com/zeroclaw-labs/zeroclaw/issues/13549)：通道 Turn 的 `[turn-context]` 未被持久化，导致后端无法利用前缀缓存 (Prefix-cache)，每一条消息都会重新 Prefill 全量历史。
* **[S2 - 退化行为]** [Issue #10617](https://github.com/zeroclaw-labs/zeroclaw/issues/10617)：Claude Fable 5.1 上配置 `thinking.display = "updates"` 会触发 API 400 错误，需要收窄枚举类型。
* **[S2 - 功能失效]** [Issue #13612](https://github.com/zeroclaw-labs/zeroclaw/issues/13612)：SQLite Backend 下 `memory_recall` 忽略了请求单次指定的 `search_mode` 覆盖项。
* **[安全漏洞预警]** [

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*