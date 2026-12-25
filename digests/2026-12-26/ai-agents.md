# OpenClaw 生态日报 2026-12-26

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-25 23:38 UTC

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

**PicoClaw 项目日报（2026‑12‑26）**  
（来源：GitHub 2026‑12‑24 ~ 25）  

| 项目 | 说明 |
|------|------|
| 新 Issues | 2（#3495、#3499） |
| 合并 PR | 1（#423） |
| 新发布 | 0 |
| 关键讨论 | #3495、#3499（活跃度最高） |

---

### 1. 今日速览  
过去 24 h 内，PicoClaw 维持中等活跃度：新增 2 个问题、关闭 0 个、合并 1 条 PR。核心功能（多代理协作框架）已在 PR #423 中完成合并，说明项目在向更复杂的多代理场景扩展。整体健康度维持稳定，社区讨论围绕 Hook 与媒体存储的细节实现展开。

### 2. 版本发布  
无新版本发布。项目保持在 `main` 分支，所有更新均已在 PR 中合并。

### 3. 项目进展  
- **PR #423**（作者 Leeaandrob）已合并，新增 **多代理协作框架**：  
  - *Blackboard*：线程安全的共享上下文池。  
  - *Agent handoff & discovery*：支持多代理之间的上下文交互与发现。  
  - *Routing & fallback*：在多代理环境下提供模型回退链。  
  该功能为后续多代理插件与协作场景奠定了基础。  

- 该 PR 关闭后未出现冲突，说明代码与主线保持兼容。

### 4. 社区热点  
| 议题 | 链接 | 主要诉求 |
|------|------|----------|
| **#3495** – HookManager.BeforeTool 失效 | https://github.com/sipeed/picoclaw/issues/3495 | 在拦截器出错或超时时，`BeforeTool` 错误地返回 `HookActionContinue`，导致工具调用仍被执行。需求：让错误/超时能正确触发 `HookActionDenyTool` 或记录错误。 |
| **#3499** – 媒体存储被替换导致文件泄漏 | https://github.com/sipeed/picoclaw/issues/3499 | `gateway.go` 每次重载都会创建新的 `FileMediaStore`，导致正在执行的任务仍持有旧存储，造成引用悬挂与文件残留。需求：保留旧存储直到所有任务完成，或安全清理。 |

两议题均已在 12 月 25 日更新，讨论热度高（分别 3 条与 2 条评论），反映出社区对底层实现细节和稳定性的关注。

### 5. Bug 与稳定性  
| 级别 | 议题 | 状态 | 备注 |
|------|------|------|------|
| **高** | #3495 – HookManager.BeforeTool 失效 | 未修复 | 影响安全拦截与错误恢复，可能导致工具被误调用。 |
| **中** | #3499 – 媒体存储被替换导致文件泄漏 | 未修复 | 影响长时间运行任务的资源清理，可能导致磁盘占满。 |

暂无对应的 fix PR；开发者正在评估解决方案。

### 6. 功能请求与路线图信号  
- **多代理协作**（PR #423）已完成，暗示下一版本可能支持：  
  - 共享上下文与任务分配。  
  - 动态代理注册与发现。  
- **HookManager** 的错误处理（#3495）表明未来可能引入更完善的错误回溯与重试机制。  
- **媒体存储** 的稳定化（#3499）预示着后续会在存储层增加版本管理与回收机制。

### 7. 用户反馈摘要  
- **#3495**：用户反映在复杂链路中拦截器抛错后仍继续执行工具，担心安全与一致性。  
- **#3499**：用户在长时间运行的媒体任务后发现磁盘空间异常占用，询问是否会导致服务崩溃。  

两者均来自实际使用场景，体现了对可靠性与安全性的需求。

### 8. 待处理积压  
- 目前未出现长期无回应的重大议题。  
- 关注**#3495**与**#3499**的后续进展，确保在下一版本前给出正式 fix。  

---

> **提示**：若您在使用 PicoClaw 时遇到类似问题，建议检查 `HookManager` 与 `gateway.go` 的配置，并及时在对应 Issue 中留言。  

**GitHub 链接汇总**  
- PR #423: https://github.com/sipeed/picoclaw/pull/423  
- Issue #3495: https://github.com/sipeed/picoclaw/issues/3495  
- Issue #3499: https://github.com/sipeed/picoclaw/issues/3499  

项目整体健康度维持良好，核心功能迭代与关键稳定性问题并行推进。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

# NanoClaw 项目动态日报（2026‑12‑26）

## 1. 今日速览  
- **活跃度**：过去 24 h 内有 1 条新 Issue，**11 条 PR**处于待审状态；未完成合并或关闭，整体活跃度为中等。  
- **社区参与**：暂无评论或点赞，社区反馈量相对较低。  
- **风险提示**：正在讨论的硬件安全/验证问题（Issue #4759）尚未解决，建议优先关注。  

## 2. 版本发布  
- **无新发布**。目前仓库中没有新 Release，所有改动均处于 PR 阶段。

## 3. 项目进展  
- **合并/关闭 PR**：本日暂无 PR 被合并或关闭。  
- **重要 PR 说明**：虽然没有合并，但有 **6 条 bug‑fix PR**（#4763、#4762、#4227、#3703、#4544、#4760）已完成审阅，已准备提交合并。  
- **推进方向**：  
  - **渠道适配**：#4763 修复启动时若适配器异常导致的“悬空运行”；#3703 避免因断开连接而消耗重试次数。  
  - **健康检查**：#4762 增加 `/webhook/health`，可监控队列长度与连接状态。  
  - **安全**：#4759 与 #4760 关注 apt/npm 包名的正则校验与 Docker 构建隔离。  
  - **功能增强**：#4544 让 Signal 代理能读取内联附件；#4761 统一时区命名。  

## 4. 社区热点  
| 类型 | 主题 | 链接 | 关键诉求 |
|------|------|------|-----------|
| Issue | [#4759](https://github.com/nanocoai/nanoclaw/issues/4759) | “Validate apt/npm package names in config add-package and isolate per-group docker build context” | 对配置层包名校验不严，担忧安全漏洞与构建污染。 |
| PR | [#4763](https://github.com/nanocoai/nanoclaw/pull/4763) | “Fail startup when a configured channel adapter cannot start” | 确保服务在启动失败时自动重启，防止孤立的错误导致服务漂浮。 |
| PR | [#4762](https://github.com/nanocoai/nanoclaw/pull/4762) | “/webhook/health reports delivery backlog and channel connections” | 提供健康检查 API，满足运维监控需求。 |

> **分析**：Issue #4759 与 PR #4763、#4762 是当日最活跃的议题，均围绕安全与可靠性展开，说明社区正在把关注点从功能扩展转向基础设施稳健性。

## 5. Bug 与稳定性  
| 严重程度 | Bug / PR | 描述 | 已修复 |
|-----------|----------|------|--------|
| 中 | [#4759](https://github.com/nanocoai/nanoclaw/issues/4759) | config add-package 允许任意 apt/npm 包名，缺少正则校验 | 通过 PR #4760 解决（待合并） |
| 中 | [#4227](https://github.com/nanocoai/nanoclaw/pull/4227) | 速率限制导致消息丢失 | 已提交修复，等待合并 |
| 中 | [#3703](https://github.com/nanocoai/nanoclaw/pull/3703) | 断开连接的适配器仍被尝试重发，浪费重试次数 | 已提交修复 |
| 中 | [#4544](https://github.com/nanocoai/nanoclaw/pull/4544) | Signal 代理无法读取附件 | 已提交修复 |
| 低 | [#4761](https://github.com/nanocoai/nanoclaw/pull/4761) | 时区命名不一致导致任务创建错误 | 已提交修复 |

> **备注**：所有列出的 Bug 都已提交对应 PR，建议尽快合并以提升整体稳定性。

## 6. 功能请求与路线图信号  
- **功能请求**：无新用户功能需求出现。  
- **路线图**：  
  - **健康监控**：PR #4762 表明运维团队需要更丰富的监控指标，可能在下一版本引入 `/webhook/health` API。  
  - **安全强化**：PR #4760 与 #4759 的配套改动，显示安全团队正推动更严格的包名校验，建议将此功能提升到 1.x 主线。  

## 7. 用户反馈摘要  
- **Issue #4759** 的评论（0）显示用户关注安全问题，特别是 apt/npm 包名的合法性。  
- 目前没有用户对功能使用场景进行详细反馈，社区讨论主要集中在技术实现细节。  

## 8. 待处理积压  
| 任务 | 描述 | 状态 | 链接 |
|------|------|------|------|
| **Issue #4759** | 需要在 config add-package 加入正则校验，防止恶意包名注入 | 未解决 | [#4759](https://github.com/nanocoai/nanoclaw/issues/4759) |
| **PR #4760** | 与 Issue #4759 相关的实现，已完成但待合并 | 待合并 | [#4760](https://github.com/nanocoai/nanoclaw/pull/4760) |
| **PR #4763** | 适配器启动失败导致的错误处理 | 待合并 | [#4763](https://github.com/nanocoai/nanoclaw/pull/4763) |
| **PR #4762** | Webhook 健康检查接口 | 待合并 | [#4762](https://github.com/nanocoai/nanoclaw/pull/4762) |

> **建议**：建议维护者优先完成与安全与可靠性相关的 PR，尤其是 Issue #4759，以降低潜在安全风险并提升系统可用性。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

# IronClaw 项目动态日报 (2026-12-26)

## 1. 今日速览
IronClaw 项目在过去 24 小时内保持低频活跃的维护状态，社区互动主要集中在对上游 API 限制的策略应对上。今日无新合并代码或版本发布，项目处于功能稳定期。唯一活跃动态为一个高优先级兼容性 Issue，揭示了 Anthropic 对 OAuth 令牌访问权限的策略收紧。整体项目健康度良好，无紧急崩溃或回归报告，但需密切关注第三方 API 变更带来的潜在阻断风险。

## 2. 版本发布
无

## 3. 项目进展
过去 24 小时内无合并或关闭的 Pull Request，代码库未发生变动。项目团队当前可能处于功能开发间隙或对上游（Anthropic）API 变更的评估阶段。无新功能开发或紧急修复的明确推进信号。

## 4. 社区热点
社区焦点高度集中于一则关于 **Anthropic OAuth 访问控制变更** 的紧急兼容性问题上。

*   **热点 Issue**: [#8183 anthropic_oauth: all subscription requests now 429 — Anthropic gates OAuth tokens behind the Agent SDK marker system block](https://github.com/nearai/ironclaw/issues/8183)
    *   **状态**: Open
    *   **提出者**: `digit1024`
    *   **核心内容**: 用户报告自 2026-12-23 起，使用 Claude Pro/Max OAuth 令牌进行的所有订阅请求均返回虚假的 `429` 错误。根本原因是 Anthropic 将 OAuth 令牌访问限制在 "Agent SDK marker system block" 之后，要求请求中的首个 `system` 块必须包含该标记。
    *   **诉求分析**: 用户急需维护者更新请求构建逻辑，在消息头中预置正确的 system marker block，以恢复通过 OAuth 免付费使用 IronClaw 的服务。此问题直接影响付费订阅用户的正常使用，属于高紧急度事件。

## 5. Bug 与稳定性
今日报告了一个影响服务可用性的高严重级别 Bug，直接关联上游 API 策略变动。

*   **[严重] OAuth 订阅请求被拦截 (HTTP 429)**
    *   **关联 Issue**: [#8183](https://github.com/nearai/ironclaw/issues/8183)
    *   **现象**: 所有基于 Anthropic OAuth 令牌的 API 请求失败，返回 `429 Too Many Requests`。
    *   **根因**: Anthropic 服务端策略更新，强制要求请求包含特定的 Agent SDK 标识符，否则拒绝服务。
    *   **修复状态**: **待修复 (Fix Pending)**。目前尚无对应的 PR 提交。Issue 中提到了明确的修复方向（prepend marker block），实现复杂度低，但需维护者确认并快速合并。
    *   **影响范围**: 所有使用 Anthropic OAuth 登录的 IronClaw 用户。

## 6. 功能请求与路线图信号
今日无新的独立功能请求。现有热点 #8183 虽为 Bug 报告，但也侧面反映了用户期望 IronClaw 能够**自适应上游 API 安全协议变更**的隐含需求。建议维护者将此作为“云代理服务”的核心能力之一，即建立更鲁棒的请求预处理器，以应对类似 Anthropic 的标记系统（Marker System）变化。短期路线图应优先安排 #8183 的修复。

## 7. 用户反馈摘要
基于今日唯一活跃 Issue 的标题和摘要，用户反馈主要集中在**服务中断的焦虑**和**对快速响应的期待**。
*   **痛点**: 付费订阅用户（Pro/Max）突然无法使用服务，且错误代码 `429` 具有误导性（实际并非流量限制，而是鉴权/格式问题），增加了用户排查难度。
*   **场景**: 用户在日常工作中依赖 IronClaw 调用 Claude 模型，API 策略的静默变更直接打断了工作流。
*   **建议**: 维护者需在 Issue 中尽快回复修复 ETA，并在修复确认后显著标记，以安抚社区情绪。

## 8. 待处理积压
今日数据中未显示其他长期未响应的积压 Issue 或 PR。当前唯一的高优先级待办事项即为 **#8183**。鉴于该问题自 12-23 开始生效，至 12-26 已过去 3-4 天，且直接影响订阅用户，**建议维护者在 24-48 小时内提供修复补丁或临时 workaround**，以避免用户流失。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报
**日期**: 2026-12-26  
**数据源**: GitHub (netease-youdao/LobsterAI)

## 1. 今日速览
LobsterAI 今日保持高度的工程活跃度，过去24小时内合并了8个Pull Request，尽管没有新开合Issue长期滞留，但代码迭代节奏显著加速。核心工作集中在**多端一致性体验优化**（iOS/Android/鸿蒙/桌面端）、**长会话稳定性修复**以及**订阅商业化功能对齐**。特别是在解决多Agent协作下的状态歧义和上下文窗口管理问题上取得了关键进展。整体项目健康度良好，处于高密度迭代与稳定修复并行的阶段。

## 2. 版本发布
今日无正式版本的 Release 发布。

## 3. 项目进展
今日合并的8个PR覆盖了核心架构、前端体验及后端逻辑，主要推进如下：

*   **多端体验与功能对齐**:
    *   **[PR #3590](https://github.com/netease-youdao/LobsterAI/pull/3590)**: 实现了鸿蒙端与Android端在订阅优惠、结账复查等功能上的对齐，增强了跨平台商业能力。
    *   **[PR #3588](https://github.com/netease-youdao/LobsterAI/pull/3588)**: 移动端新增支持查看桌面端/云端任务的Token分项、积分及缓存节省详情，提升了透明度和用户控制权。
    *   **[PR #3593](https://github.com/netease-youdao/LobsterAI/pull/3593)**: 将 `release/2026.12.23` 分支合并至 `main`，包含56个提交，涉及DeepSeek Harness升级（0.3.0-rc.5）、Electron原生宿主IPC迁移以及启动/取消流程优化。

*   **核心稳定性与Bug修复**:
    *   **[PR #3591](https://github.com/netease-youdao/LobsterAI/pull/3591)**: **关键修复**。解决了子Agent唤醒已空闲同级Agent后，导致主任务状态变为 `ambiguous_children` 且用户无法继续输入的严重阻塞问题。通过复用SQLite记录并标记为 `interrupted`，恢复了用户的交互能力。
    *   **[PR #3586](https://github.com/netease-youdao/LobsterAI/pull/3586)**: 修复了长会话在切换小窗口模型时，因工具结果被裁剪导致的历史计数虚高和翻页性能下降问题。
    *   **[PR #3587](https://github.com/netease-youdao/LobsterAI/pull/3587)**: 优化了COWork模式下消息队列的处理，支持在任务进行中确认停止后无缝发送新消息，避免了媒体任务结束前的冲突。
    *   **[PR #3589](https://github.com/netease-youdao/LobsterAI/pull/3589)**: 多端协同优化，修复了会话回前台时阅读位置丢失及图片预览重复加载问题，并引入了限流重试机制。
    *   **[PR #3585](https://github.com/netease-youdao/LobsterAI/pull/3585)**: UI微调，移除了生成菜单中易造成误解的状态点，优化视觉清晰度。

## 4. 社区热点
今日社区讨论主要集中在功能建议上，无高热度争议性讨论。

*   **[Issue #3592](https://github.com/netease-youdao/LobsterAI/issues/3592)**: **"设置定时任务的工作目录"**
    *   **状态**: Open
    *   **热度**: 1条评论
    *   **诉求分析**: 用户 `mr-cloud` 反馈在 macOS 2026.12.22 版本中，创建定时任务时无法指定独立的工作目录，导致运行时回退到 Agent 默认目录。这反映了高级用户对**任务隔离性**和**精细化环境配置**的强烈需求。虽然评论数少，但涉及核心工作流（Scheduled Tasks），维护者需尽快评估优先级。

## 5. Bug 与稳定性
今日合并的PR显示维护团队正在积极清理技术债和界面逻辑缺陷，主要集中在以下方面：

1.  **多Agent状态机死锁/歧义 (已修复)**:
    *   **问题**: [PR #3591](https://github.com/netease-youdao/LobsterAI/pull/3591) 显示，当Agent间存在交互时序问题时，系统会将原任务标记为歧义状态，导致用户输入被拦截。
    *   **影响**: 高。直接阻断用户继续操作。
    *   **修复**: 引入空闲核验机制，标记中断状态并放行后续输入。

2.  **长会话上下文管理缺陷 (已修复)**:
    *   **问题**: [PR #3586](https://github.com/netease-youdao/LobsterAI/pull/3586) 指出，在上下文窗口较小的模型下，工具的大输出被裁剪后，前端错误地将其识别为新消息，导致UI闪烁和统计错误。
    *   **影响**: 中。影响长周期任务的可视化和性能。
    *   **修复**: 跳过替换事件，兼容旧版数据，优化分页位置记录。

3.  **跨端状态同步不一致 (已修复)**:
    *   **问题**: [PR #3589](https://github.com/netease-youdao/LobsterAI/pull/3589) 修复了移动端回前台时无法恢复阅读位置和图片预览的问题。
    *   **修复**: 重新校验权限，限制并发请求，增加重试逻辑。

## 6. 功能请求与路线图信号
*   **定时任务目录隔离**:
    *   **来源**: [Issue #3592](https://github.com/netease-youdao/LobsterAI/issues/3592)
    *   **路线图信号**: **高概率纳入近期版本**。鉴于 LobsterAI 强调“Personal AI Assistant”的本地化属性，允许用户为定时任务指定不同的 Python/Node 环境或数据目录是构建企业级或高级个人自动化场景的关键缺失环节。结合今日 [PR #3593](https://github.com/netease-youdao/LobsterAI/pull/3593) 中对 Native Host IPC 的升级，底层能力已支持更细粒度的文件操作控制，实现此需求的成本较低。

*   **Token/成本透明化**:
    *   **来源**: [PR #3588](https://github.com/netease-youdao/LobsterAI/pull/3588)
    *   **路线图信号**: 展示 Token 细节和缓存节省表明项目正在向**“可解释性AI助理”**演进，不仅关注任务执行，还关注资源消耗的可视化，这可能暗示未来会有更多关于用量控制或成本优化的功能。

## 7. 用户反馈摘要
由于今日仅有一条 Open Issue，且无大量用户评论爆发，反馈主要集中在单一痛点：
*   **痛点**: 针对定时任务（Scheduled Tasks），用户期望拥有与交互式会话同等的环境配置能力（如工作目录、环境变量等）。当前的“兜底到 Agent working folder”策略过于粗糙，限制了自动化脚本的灵活性。
*   **场景**: macOS 用户在使用版本 2026.12.22 时，自动化任务可能因路径冲突或依赖库位置不同而失败，因为无法像手动运行那样指定特定项目路径。

## 8. 待处理积压
*   **当前积压**: 今日数据窗口内无长期未响应的重大 Issue 或 PR。所有8个PR均已关闭（合并），唯一的 Open Issue (#3592) 处于新建状态（2026-12-25创建）。
*   **建议**: 关注 [Issue #3592](https://github.com/netease-youdao/LobsterAI/issues/3592) 的后续发展。若未来3天内无维护者回复或标签分配，建议社区用户补充更多技术细节（如期望的目录结构示例），以推动排期。此外，鉴于 [PR #3593](https://github.com/netease-youdao/LobsterAI/pull/3593) 涉及 massive merge (56 commits)，建议QA团队重点回归测试定时任务与多Agent协作模块。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

以下是为您生成的 **Moltis** 开源项目 2026-12-26 动态日报：

---

# Moltis 项目动态日报 (2026-12-26)

## 1. 今日速览
过去 24 小时内，Moltis 项目整体呈现**中等偏活跃的开发状态**。虽然今日无新 Issue 提交与版本发布，但代码库经历了重要巩固与扩展：核心维护者完成了一项涉及宿主执行安全的高危防护修补，并优化了 iOS 客户端的设计系统架构；同时，社区发起了关于第三方 AI Provider（AI/ML API）及 MCP 服务集成的功能拓展。整体代码演进聚焦于**安全加固**与**生态适配**。

---

## 2. 项目进展
今日共完成/关闭了 2 项重要 Pull Request，显著提升了系统的安全防护能力与移动端的 UI 一致性：

* **安全加固：修补宿主未沙盒化执行路径** 
  * [PR #1341](https://github.com/moltis-org/moltis/pull/1341) `fix(security): harden unsandboxed host execution paths in process, mcp, and hooks` **[已关闭/合并]**
  * **影响评估**：加固了此前绕过审批与沙盒边界的三处宿主执行表面（`process` 工具、`mcp` 以及 `hooks`）。引入了 `ApprovalManager` 与 `ApprovalBroadcaster` 对宿主侧进程进行统一审批门控，消除了潜在的安全提权或未经授权的宿主指令执行风险。

* **iOS 客户端重构与网关设计系统文档化**
  * [PR #1406](https://github.com/moltis-org/moltis/pull/1406) `refactor(ios): share settings rows and document the gateway design system` **[已关闭/合并]**
  * **影响评估**：提取并复用了 iOS 端的 SwiftUI 设置行与 Label 组件。新增了包含 11 个 iPhone 原型图的设计系统视觉指南，并将 33 个 Web 端设置页面清晰归类映射至 6 大 Gateway 类别，大幅提升了多端体验的一致性与可维护性。

---

## 3. 社区热点
由于过去 24 小时内无新增 Issue 讨论，热点集中在新的生态集成 PR 上：

* **拓展生态能力：集成 AI/ML API 与托管 MCP 服务**
  * [PR #1425](https://github.com/moltis-org/moltis/pull/1425) `feat(providers): add AI/ML API provider and hosted MCP server entry`
  * **分析**：来自第三方贡献者（`Lookoff-AIMLAPI`）的 PR，旨在将 AI/ML API 作为内置的 OpenAI 兼容 Provider 引入，同时在 Popular MCP Servers 中添加其托管的 MCP 服务。这反映出生态服务商正在主动接入 Moltis，以扩充智能体可用的模型服务与上下文扩展工具。

---

## 4. Bug 与稳定性
今日无新增 Bug 反馈 Issue，但包含一项已修复的重要安全隐患：

* **[高危安全漏洞] 宿主未沙盒化执行越权 (Unsandboxed Host Execution Bypass)**
  * **状态**：已有 Fix PR 并已合并（[PR #1341](https://github.com/moltis-org/moltis/pull/1341)）。
  * **说明**：修复了 `process` 工具及相关 hooks 绕过沙盒与审批机制的问题，确保所有宿主侧操作均受 `ApprovalManager` 监管。

---

## 5. 功能请求与路线图信号
从最新的待合并 PR 中，可以看出项目在架构重构与生态拓展上的路线图趋势：

1. **定时任务架构统一 (Cron Refactor)**
   * [PR #1426](https://github.com/moltis-org/moltis/pull/1426) `refactor(cron): compute run times with moonkit-schedule` **[待合并]**
   * **信号**：正在将 `moltis-cron` 内部的调度计算逻辑替换为轻量级 MIT 库 `moonkit-schedule`，以减少重复逻辑，提高 Cron 规则计算的稳定性。
2. **AI Provider 与 MCP 工具链持续扩充**
   * [PR #1425](https://github.com/moltis-org/moltis/pull/1425) **[待合并]**
   * **信号**：开箱即用的 Model Provider 与 MCP (Model Context Protocol) 选型正在进一步丰富，未来版本将提供更广的模型兼容性。

---

## 6. 用户反馈摘要
过去 24 小时内无新增 Issue 讨论或用户评论，核心开发聚焦于内部加固与代码重构。

---

## 7. 待处理积压 (需关注 PR)
建议维护者重点关注并审查以下 2 项待合并的开放 PR：

* [PR #1425](https://github.com/moltis-org/moltis/pull/1425)：新增 `AI/ML API` 供应商及其 MCP Server 入口（需验证配置及 API 兼容性）。
* [PR #1426](https://github.com/moltis-org/moltis/pull/1426)：重构 Cron 运行时间计算逻辑（需确保边缘调度逻辑的正确回归测试）。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

以下是根据 GitHub 实时数据为您整理的 **CoPaw (QwenPaw) 项目动态日报（2026-12-26）**。

---

# CoPaw 项目动态日报（2026-12-26）

## 1. 今日速览
过去 24 小时内，CoPaw 项目展现出极高的研发与迭代活跃度。项目组完成了补丁版本 `v2.3.1.post1` 的发布，同时处理了 15 条 Issue（新开/活跃 10 条，关闭 5 条）和 32 条 PR（待合并 25 条，已合并/关闭 7 条）。今日核心聚焦于 **Console Web UI 渲染与交互体验修复**、**Windows 平台兼容性修复**、**多模型/渠道切换容错机制** 以及 **ACP 服务会话持久化**。项目整体在稳定性和底层控制架构（如多 Agent 切换、插件化搜索、统一消息队列）上迈出了显著步伐。

---

## 2. 版本发布
### 最新版本：`v2.3.1.post1`
- **主要更新**：
  - **Creator 组件升级至 2.1.0**：引入了视频复刻（video replica）与网关媒体（gateway media）支持 ([#9192](https://github.com/agentscope-ai/QwenPaw/pull/9192))。
  - **定时任务修复**：修复了 `crons` 在跨时区场景下对比重复截止时间的问题 ([#9188](https://github.com/agentscope-ai/QwenPaw/pull/9188), [#9245](https://github.com/agentscope-ai/QwenPaw/pull/9245))。
- **发布验收**：已触发自动验收任务跟踪 ([#9483](https://github.com/agentscope-ai/QwenPaw/issues/9483))，在 4 小时内验证各平台安装稳定性。

---

## 3. 项目进展
今日共有 7 个 PR 完成合并/关闭，重点解决了多项阻碍日常使用的严重体验 Bug：
- **Console 文本渲染修复**：解决了对话中多个美元符号（如 `$5 a month, or $50 a year`）被错误解析为 KaTeX 数学公式导致文字被吞的问题 ([#9484](https://github.com/agentscope-ai/QwenPaw/issues/9484)，由 [#9488](https://github.com/agentscope-ai/QwenPaw/pull/9488) / [#9487](https://github.com/agentscope-ai/QwenPaw/pull/9487) 修复并关闭)。
- **Windows 文件传输修复**：修复了 Windows 下 `send_file_to_user` 因长路径前缀 `\\?\` 被转义破坏导致传输失败的 Bug ([#9100](https://github.com/agentscope-ai/QwenPaw/issues/9100))。
- **模型 Context 映射补全**：补充了官方内置 Provider 缺失的 `glm-5.3/5.4` 上下文长度映射，避免回落至 128k 默认值 ([#8891](https://github.com/agentscope-ai/QwenPaw/issues/8891))。
- **前端状态刷新稳定**：修复了 Console 在消息流式输出过程中页面随机刷新 ([#9481](https://github.com/agentscope-ai/QwenPaw/issues/9481)) 以及任务执行不持续显示最新状态 ([#8949](https://github.com/agentscope-ai/QwenPaw/issues/8949)) 的回归问题。

---

## 4. 社区热点
今日讨论最热烈、反映诉求最强烈的领域主要集中在 **“会话级模型失效后的自救机制”** 和 **“Web Console 的细节交互体验”**：

1. **钉住模型失效导致会话“报废” ([#9377](https://github.com/agentscope-ai/QwenPaw/issues/9377) & [#8725](https://github.com/agentscope-ai/QwenPaw/issues/8725))**
   - **痛点分析**：当用户或 Console 为某会话“钉住”了特定的模型，若该 Provider 随后被禁用/删除，或在飞书/钉钉渠道中模型故障，用户使用 `/model` 命令无法解绑或切换会话级模型，导致整条会话彻底死锁无法继续使用。
   - **推进进展**：社区已提交 PR [#8939](https://github.com/agentscope-ai/QwenPaw/pull/8939)（将 `/model` 作用域限定至当前会话）与 PR [#9389](https://github.com/agentscope-ai/QwenPaw/pull/9389)（增加 `/model inherit` 命令恢复继承默认设置）。

2. **输入框延迟清空引发误操作 ([#9489](https://github.com/agentscope-ai/QwenPaw/issues/9489))**
   - **痛点分析**：发送消息后，Console 输入框需等待 0.5~1 秒才会清空，期间用户再次点击发送按钮会意外触发“停止（Stop）”操作。
   - **推进进展**：开发团队已提交 PR

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 项目动态日报 (2026-12-26)

## 1. 今日速览

ZeroClaw 社区在过去 24 小时内保持了极高的讨论与代码提交热度，共更新 **42 条 Issue** 和 **50 条 Pull Request**。由于恰逢西方圣诞假期，今日代码合并与版本发布节奏有所放缓（合并 1 项 PR，关闭 3 项 Issue，发布 0 个新版本）。

今日核心研讨与推进方向集中在：**多模型推理 Token 追踪（OpenAI/Kimi 兼容）**、**长会话上下文压缩与前缀缓存优化**、**Shell 子进程内存沙盒限制** 以及 **Goal V1 / 多 Agent 间通信架构**。项目整体处于从单体 Agent 向多 Agent 协同与高可靠基础设施演进的关键迭代期。

---

## 2. 版本发布

今日无新版本发布。当前最新开发主线仍朝着 **v0.9.1 / v0.9.2** 目标演进。

---

## 3. 项目进展

今日虽合并/关闭动作较少，但若干重磅架构级 PR 取得了实质性进展，大量针对细节体验与 Provider 缺陷的 Fix PR 已提交并等待合并：

*   **全通道持久化会话激活 [#13084](https://github.com/zeroclaw-labs/zeroclaw/pull/13084)**：实现了跨 CLI、RPC、ACP、Gateway 和 Channel 统一的持久化历史会话宿主，将模型输出、推理过程、工具调用与审批历史收拢到统一事件链中。
*   **Goal V1 目标监督与执行周期 [#11881](https://github.com/zeroclaw-labs/zeroclaw/pull/11881), [#11882](https://github.com/zeroclaw-labs/zeroclaw/pull/11882)**：推进行为级代理（Goal V1）的第 4 与第 5 部分提案，建立了对异步延迟控制与监督周期的生命周期管理。
*   **OpenAI Reasoning Tokens 丢失修复 [#13710](https://github.com/zeroclaw-labs/zeroclaw/pull/13710), [#13711](https://github.com/zeroclaw-labs/zeroclaw/pull/13711)**：修复了 Chat Completions 与 Responses API 在解析用量时丢失 `reasoning_tokens` 的问题，确保思考型模型（如 o3/o1）计费与 Token 统计精准。
*   **工作区配置热加载 [#13705](https://github.com/zeroclaw-labs/zeroclaw/pull/13705)**：修复了 Channel 通道在收到 `/new` 指令时未重新加载 `MEMORY.md`、`SOUL.md` 等工作区文件的问题，提升 Prompt 调整的迭代效率。
*   **SQLite 内存检索模式修复 [#13708](https://github.com/zeroclaw-labs/zeroclaw/pull/13708)**：修复 `memory_recall` 声明了 `search_mode` 却在 SQLite 实现中被无视的问题 (Fixes [#13612](https://github.com/zeroclaw-labs/zeroclaw/issues/13612))。

---

## 4. 社区热点

以下为过去 24 小时内社区讨论最为激烈的 Issue 与 PR：

1.  **[#9965](https://github.com/zeroclaw-labs/zeroclaw/issues/9965) [Task]: Harden runtime-written executable test fixtures under parallel runtime gate** (16 评论)
    *   **问题焦点**：多线程并行测试门控下，运行时写入的可执行 Shim 导致测试不稳定崩溃。维护者正在重构测试夹具以彻底根治 Flaky Test。
2.  **[#5600](https://github.com/zeroclaw-labs/zeroclaw/issues/5600) [Bug]: Preserve Kimi Code `reasoning_content` across streamed tool-call history** (13 评论)
    *   **诉求分析**：在开启 Thinking 的 Kimi Code / Moonshot 模型下，流式工具调用历史丢失 `reasoning_content` 导致 API 抛出 400 Bad Request，阻塞了 Kimi 用户的 Agent 工作流。
3.  **[#7952](https://github.com/zeroclaw-labs/zeroclaw/issues/7952) [Feature]: Publish optional broad-channel prebuilts alongside lean defaults** (9 评论)
    *   **架构争论**：关于全功能预编译包（`channels-full`）与轻量瘦身包（Lean defaults）的分发策略讨论，旨在兼顾精简安装体积与多 Channel 支持。
4.  **[#11580](https://github.com/zeroclaw-labs/zeroclaw/issues/11580) [Task]: x86_64 Linux release binary size cap headroom** (8 评论)
    *   **工程瓶颈**：x86_64 Linux 编译产物已达 63.3 MB，距离 64 MiB 的 CI 门控强限制仅剩约 0.7 MB（1%）。团队正在商讨提高上线阈值或对编译依赖项进行切分。

---

## 5. Bug 与稳定性

### S1 阻塞级缺陷 (Workflow Blocked)
*   **[#5600](https://github.com/zeroclaw-labs/zeroclaw/issues/5600) (Kimi 供应商)**：流式工具调用丢失思考内容导致 API 400 报错。
*   **[#8505](https://github.com/zeroclaw-labs/zeroclaw/issues/8505) (Telegram 通道)**：首次安装与 `zeroclaw channels doctor` 无法正确配置 Telegram 通道，Bot 无法响应。
*   **[#10673](https://github.com/zeroclaw-labs/zeroclaw/issues/10673) & [#10659](https://github.com/zeroclaw-labs/zeroclaw/issues/10659) (ACP/ZeroCode UI)**：预算超限或 Turn 失败后，守护进程 RPC 未持久化该 Turn 状态，导致 UI 端会话恢复后丢失可视进度。

### S2 降级级缺陷 (Degraded Behavior)
*   **[#13549](https://github.com/zeroclaw-labs/zer

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*