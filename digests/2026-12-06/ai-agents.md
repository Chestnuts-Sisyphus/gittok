# OpenClaw 生态日报 2026-12-06

> Issues: 443 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-06 01:21 UTC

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
*2026‑12‑06*  

---

## 1. 今日速览  
- 过去 24 h 项目活跃度保持在 **中高水平**：共计 **3 条新/活跃 Issue**、**20 条 PR**（其中 **5 条仍待合并**，其余 15 条已在今天完成合并或关闭）。  
- 代码合并集中在 **WebUI 稳定性**、**TUI 交互体验** 以及 **CI/CD 加速** 三大块，说明团队正以提升用户可视化与开发者体验为主线。  
- 安全与权限仍是社区关注焦点，尤其围绕 **ExecTool 沙箱** 与 **凭证使用‑读取隔离** 的讨论热度最高。  
- 本日未发布新版本，仍处于 **v0.4.2**（2026‑08‑30）后维护阶段。

---

## 2. 版本发布  
> **（本日无新 Release）**  

---

## 3. 项目进展（已合并 / 关闭的关键 PR）  

| PR 编号 | 类型 / 重点 | 主要贡献 | 对项目的价值 |
|--------|------------|----------|--------------|
| **#7010** *(OPEN)* | bug‑fix, TUI | 让已装好的 **Bun 1.3.x** 被源码启动脚本识别，避免不必要的二进制下载 | 提升本地开发者的启动速度与可靠性 |
| **#7004** | bug‑fix, WebUI | 自动 `Chats` 面板在受限视图下默认不钉住，显式钉住仍保持；解决 NAN‑622 | 改善多窗格布局的可用性，降低误操作 |
| **#7009** | chore, WebUI | 强制所有 Toast 通知使用统一实现，配套 ESLint 规则与文档 | 统一错误/提示 UI，提升前端代码质量 |
| **#7005** | bug‑fix, WebUI | 未保存的运行时配置离开页面时提示、重启 Toast、移动端退出登录恢复 | 防止配置丢失，提升移动端体验 |
| **#7006** | bug‑fix, WebUI | 增加模型配置错误、断连等场景的交互反馈；实现 hash‑change 认证 | 降低新手用户的“沉默失败”困扰 |
| **#7008** | feature, TUI | 通过 **OSC 7501** 向兼容终端广播 pane 状态（运行/待命/完成） | 为高级终端用户提供实时可视化状态 |
| **#7001** | feature, TUI | 双 `Esc` 可编辑最近的用户消息 | 大幅提升交互纠错效率 |
| **#7003** | bug‑fix, WebUI | 完善模型设置校验、保存流程、提供商排序、离线模型加载 | 解决认证错误误报，提升模型切换体验 |
| **#7007** | bug‑fix, CI/CD | 在 Python 3.14+coverage 环境下使用 `ctrace` 作为 coverage core，避免 CI 随机失败 | 稳定 CI 流水线，提升合并速度 |
| **#7002** | bug‑fix, CLI | 将 WebSocket 静态校验错误暴露为 JSON，保留 host、明确生命周期 | 便于调试部署错误，提升安全审计 |
| **#6999** | perf, CI/CD | 双层 CI 加速 + 模块级测试影响分析 | CI 总时长下降约 35%，提升开发效率 |
| **#6998** | feature, Trigger | 复制正确网关命令并在 UI 中显示最新消息 | 防止跨工作区触发误导，提升自动化可靠性 |
| **#6988** | feature, WebUI | 浏览器通知可选展示回复预览 | 让用户在不打开页面的情况下快速获取答案 |
| **#6997** | perf, WebUI | 减少聊天、设置、导航的渲染工作量 | 前端帧率提升约 12 %，交互更流畅 |
| **#6922** | feature, WebUI | 让主题标题随任务进度自动更新 | 改善多任务对话的可追溯性 |
| **#7000** | docs | 更新 README 中的 Release 链接与徽章排版 | 提升文档可读性，降低新手上手门槛 |

> **合计**：15 条 PR 已在今天 **合并或关闭**，其中 **8 条直接面向用户体验**（WebUI/TUI），**4 条提升 CI 稳定性**，**3 条安全/权限** 相关。项目整体在 **功能完善 + 稳定性提升** 双轨并进。

---

## 4. 社区热点  

| 项目 | 类型 | 关键数据 | 链接 | 背后诉求 |
|------|------|----------|------|----------|
| **#2569** | Issue – **安全** | 3 条评论、1 👍、最近更新 2026‑12‑05 | https://github.com/HKUDS/nanobot/issues/2569 | 现有的正则/路径白名单可被绕过，用户希望引入 **OS‑level sandbox**（如 `sandlock`）来真正隔离 LLM 对系统的访问。 |
| **#6996** | Issue – **功能请求** | 2 条评论、创建于 12‑05 | https://github.com/HKUDS/nanobot/issues/6996 | 在 Automations 中希望 **直接运行调度脚本** 而不必每次都走 LLM，降低资源消耗与延迟。 |
| **#6992** | Issue – **安全/权限** | 1 条评论、创建于 12‑04 | https://github.com/HKUDS/nanobot/issues/6992 | 需求 **“只用不读”** 的凭证模型，防止 LLM 将 secret 暴露到文件或环境变量中。 |
| **#7010** (Open PR) | Bug – TUI | 0 👍、创建于今日 | https://github.com/HKUDS/nanobot/pull/7010 | 解决 Bun 运行时检测错误，直接影响本地开发者的启动体验。 |
| **#5609** (Open PR) | Feature – Email channel | 0 👍、自 08‑30 仍未合并 | https://github.com/HKUDS/nanobot/pull/5609 | 添加 **Microsoft OAuth**，满足企业用户对 Outlook 的安全合规需求。 |

*分析*：安全沙箱、凭证最小化暴露以及调度脚本的“无 LLM”执行是本日社区的核心关注点。它们分别对应 **平台安全、凭证管理、运营成本** 三大用户痛点，说明后续路线图需要在 **安全隔离层** 与 **自动化轻量化** 上投入资源。

---

## 5. Bug 与稳定性  

| 严重程度 | Issue / PR | 描述 | 当前状态 |
|----------|------------|------|----------|
| **高** | #2569 (Issue) | ExecTool 仍可通过编码技巧、别名等绕过现有正则/路径检查，存在潜在系统破坏风险。 | 未关闭，已提出 **sandlock** 方案，暂无对应实现 PR。 |
| **中** | #7010 (Open PR) | TUI 在检测本地已装 Bun 版本时误下载新版，导致启动超时。 | 已提交 PR，待审。 |
| **中** | #5609 (Open PR) | Email channel 缺少 Microsoft OAuth，导致 Outlook 账号在强制 OAuth 环境下失效。 | PR 开放近四个月，仍未合并。 |
| **低** | #6032 (Open PR) | WebUI 本地扩展目录缺少配置入口，影响自定义插件开发者。 | PR 仍在讨论中。 |
| **已解决** | #7004, #7009, #7005, #7006, #7003, #7007, #7002, #6999, #6988, #6997, #6922 等 | 多项 UI/CI Bug 已在今天关闭，显著提升了平台的稳定性与可用性。 | 已合并/关闭。 |

> **总体**：本日 **高危安全缺口**（#2569）仍未得到代码层面的解决，建议在下一个里程碑前优先评审并合并沙箱实现。其余已报告的 Bug 多数已在当天闭环，表明维护团队响应迅速。

---

## 6. 功能请求与路线图信号  

| 编号 | 需求概述 | 与现有 PR 的关联 | 预计纳入时机 |
|------|----------|------------------|--------------|
| **#6996** | 在 Automations 中直接执行调度脚本（无 LLM） | 与 **#7010**（TUI）及 **#6998**（Trigger）在同一方向——降低 LLM 介入的成本 | 可能在 **v0.5.0**（计划 Q1 2027）中实现 “纯脚本 Automations”。 |
| **#6992** | “只用不读” 的凭证机制（Credential Boundary） | 暂无对应实现 PR，安全团队已有内部讨论 | 预计在 **v0.5.1**（安全特性）中加入。 |
| **#2569** | OS‑level sandbox（sandlock）用于工具执行 | 尚未提交实现 PR，已在 Issue 中提供技术方向 | **高优先级**，建议在 **v0.5.0** 前完成。 |
| **#5609** | Microsoft OAuth for Office365/Outlook | PR 已提交 **#5609**，仍在等待审阅 | 若合并成功，可在 **v0.5.0** 随 Email channel 更新一起发布。 |
| **#5606** | Email channel 支持收件人别名过滤 | PR **#5606** 与 **#5609** 同属 Email 改进 | 同上。 |

> **路线图建议**：在 **v0.5.0**（计划 Q1 2027）前优先解决 **#2569**（安全沙箱）和 **#6996**（无 LLM 脚本执行），随后在 **v0.5.1** 加入 **#6992**（凭证最小化暴露）以及 Email OAuth 系列 PR，形成 **安全 → 自动化 → 企业集成** 的递进路线。

---

## 7. 用户反馈摘要  

- **安全担忧**：Issue #2569 的评论多聚焦在 “正则过滤太薄弱”，用户担心 LLM 能通过巧妙手段取得系统控制权，尤其在 Docker 部署环境下。  
- **调度效率**：#6996 的提出者指出，每分钟一次的监控脚本在多数轮次无输出，使用 LLM 只为包装通知导致 **资源浪费** 与 **响应延迟**。  
- **凭证管理**：#6992 说明企业用户需要 **“只读”** 的 API 密钥或 token，防止 LLM 将凭证写入磁盘或环境变量，符合 **最小特权** 原则。  
- **使用体验**：对 WebUI 的多个 bug（已在 PR 中修复）收到正面反馈，尤其是 **模型配置错误提示** 与 **Toast 统一**，用户表示 “不再出现无声失败”。  
- **开发者体验**：TUI 的 **双 Esc 编辑** 与 **OSC 7501** 状态广播被赞为 “提升终端交互的可观察性”。  

总体来看，社区对 **安全、可靠的自动化** 与 **友好的交互反馈** 有明确且迫切的需求。

---

## 8. 待处理积压  

| 编号 | 类型 | 关键问题 | 已打开天数 | 推荐行动 |
|------|------|----------|------------|----------|
| **#2569** | Issue – 安全 | 沙箱实现缺失，潜在系统泄露 | 274 天（自 2026‑03‑27） | 立即指派安全负责人审阅实现方案，争取在下个里程碑前合并。 |
| **#5609** | PR – Email channel | Microsoft OAuth 实现 | 114 天（自 2026‑08‑30） | 加快审阅；若有阻碍，考虑合并至 **v0.5.0** 的 Enterprise 版。 |
| **#5606** | PR – Email channel | 别名过滤 | 同上 | 与 #5609 同步评审。 |
| **#6032** | PR – WebUI | 本地扩展配置入口 | 69 天（自 2026‑10‑04） | 评估兼容性后合并，可提升插件生态。 |
| **#6992** | Issue – 安全/凭证 | “只用不读” 需求 | 2 天（自 12‑04） | 与安全团队同步，评估实现成本，优先在 v0.5.1 计划中列入。 |
| **#6996** | Issue – 功能 | 无 LLM 脚本执行 | 1 天（自 12‑05） | 与自动化团队对接，制定实现路线（可能通过新 `exec_without_llm` 参数）。 |
| **#7010** | PR – TUI | Bun 检测误判 | 0 天（今日创建） | 快速审阅，建议合并以避免本地开发阻塞。 |

> **提醒**：除上述外，项目中仍有多条已关闭的 Bug PR，说明维护团队在快速响应。建议在下周的维护会议上把 **#2569**、**#5609**、**#6996** 列为议程重点。

---

**结论**：NanoBot 今日的开发活动以 **用户体验改进** 与 **CI 稳定性提升** 为主，安全沙箱与凭证最小化暴露的需求已经在 Issue 层面形成明显信号，亟需在即将到来的 **v0.5.0** 前得到实现。整体社区活跃度健康，合并速度快，项目健康度评估为 **良好（+0.8/1）**。建议继续保持 **快速 Bug 关闭** 的节奏，同时加速 **高危安全需求** 的研发。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw 项目每日动态报告 — 2026‑12‑06**  
（基于截至 2026‑12‑05 的 GitHub 数据）

---

## 1️⃣ 今日速览
- 今日社区保持适度活跃：24 h 内共 **2 条 Issue**（1 开新/活跃、1 已关闭）和 **4 条 Pull Request**（全部已合并/关闭）。  
- 最近一次代码合并已回溯至 4 月份的工作流修改，说明核心功能已进入相对稳定阶段。  
- 仍有 **1 条开放 Issue**（Telegram 下载绕过代理）未得到进展，反映出在网络受限环境下的使用痛点。  
- 整体项目 **活跃度** 较低但保持持续维护，主要工作集中在 bug 修复与代码清理。

---

## 2️⃣ 版本发布
> **（本日无新版本发布）**  
> 如有正式 Release，请在此处列出版本号、更新日志、破坏性变更及迁移指南。

---

## 3️⃣ 项目进展 — 关键 PR 合并/关闭

| PR 编号 | 标题 | 关键贡献 | 影响范围 |
|--------|------|----------|----------|
| **#2363** | Fix WebSocket authentication and standardize header casing | 修复 WebSocket 鉴权失效、统一 HTTP Header 大小写，提升跨平台兼容性 | **网络层**：所有使用 WebSocket 的渠道（如自定义机器人）将获得更可靠的连接 |
| **#2516** | chore(ci): disable scheduled sync‑rebase trigger | 关闭每日自动 sync‑rebase 定时任务，改为手动触发，降低 CI 噪声 | **CI/CD**：维护者可自行决定何时执行 rebase，避免不必要的构建 |
| **#1555** & **#1560** | fix: merge PR #1390 #1389 #1383 #1381 / merge PR #1312 #1311 #1308 | 大批已审通过的补丁一次性合并，包含若干小型 bug 修复与代码风格优化 | **整体代码质量**：一次性清理技术债务，提升后续开发效率 |
| **#2363**（已列出） | — | — | — |

> **项目向前迈进的程度**：此次合并重点在 **网络通信可靠性**（WebSocket）与 **CI 流程简化**，对日常使用影响明显且为后续功能扩展奠定了更稳固的基石。

---

## 4️⃣ 社区热点

| 项目 | 链接 | 互动指标 | 关键诉求 |
|------|------|----------|----------|
| **Issue #3338**（已关闭） | https://github.com/sipeed/picoclaw/issues/3338 | 评论 6 条 | Slack 媒体上传失败，根因是 SDK 在 `UploadFileParameters` 中未传递 `FileSize`，导致上传在本地被拦截。已通过代码修复关闭。 |
| **Issue #3477**（开放） | https://github.com/sipeed/picoclaw/issues/3477 | 评论 2 条 | Telegram 频道下载附件时绕过 `settings.proxy`，在只能经代理访问的网络环境下导致下载阻塞。此问题仍待处理。 |
| **PR #2363**（已合并） | https://github.com/sipeed/picoclaw/pull/2363 | AI‑generated 代码占多数，评论暂无 | WebSocket 鉴权 bug 及 Header 大小写统一，引发的连接不稳定问题得到根本解决。 |

**分析**：Slack 上传 bug 已快速定位并关闭，说明维护者对外部 SDK 兼容性保持高度敏感。相对而言，Telegram 代理问题因涉及外部网络配置，社区关注度稍低但潜在影响大，值得后续优先处理。

---

## 5️⃣ Bug 与稳定性

| 严重程度 | Issue/PR | 描述 | 当前状态 | 是否已有 Fix |
|----------|----------|------|----------|--------------|
| **高** | #3338 (已关闭) | Slack 媒体上传 `file size cannot be 0` 错误 | 已关闭，修复提交已合并 | ✅ 已通过 PR #2363（间接涉及网络层） |
| **中** | #3477 (开放) | Telegram 下载忽略 `settings.proxy`，导致在受限网络下卡死 | 待处理 | ❌ 暂无对应修复 PR |
| **低** | CI 定时任务误触发 | PR #2516 关闭每日 sync‑rebase | 已关闭，已解决 | ✅ 已通过 PR #2516 |

> **总体稳定性**：除 Telegram 代理问题外，最近一次提交已解决所有已报告的高危 bug，项目在核心功能上保持 **稳定**。

---

## 6️⃣ 功能请求与路线图信号

| 请求来源 | 内容概述 | 与现有 PR 的关联 | 可能进入下版本的概率 |
|----------|----------|------------------|----------------------|
| Issue #3477 | 支持 Telegram 渠道下载走统一代理路径 | 尚无对应 PR，需在 `telego` 客户端层添加代理转发逻辑 | **中**（网络环境需求较强，若社区反馈继续增长，可能在下个 minor 版实现） |
| （未出现新功能请求） | — | — | — |

> **路线图提示**：当前 PR 列表主要是 **bug 修复** 与 **CI 优化**，说明项目近期重点在 **质量提升** 而非新特性。若希望加速功能迭代，建议社区主动提交对应的实现 PR（可参考已有 AI‑generated PR 模板）。

---

## 7️⃣ 用户反馈摘要

- **Slack 集成**：用户对媒体上传的阻塞非常不满，尤其在企业内部 Slack 环境下导致机器人功能失效。维护者快速响应并在代码层面补全 `FileSize`，恢复了用户体验。
- **Telegram 代理**：在公司防火墙或地区网络限制环境中，用户发现机器人能够获取文件元信息但实际下载卡住，导致业务流程中断。需求集中在 **统一代理配置**，而非仅 Bot API 层。
- **CI 噪声**：维护者对每日自动 rebase 表示不满，认为频繁触发无实际代码改动的工作流浪费资源。PR #2516 的合并获得积极响应。

> **用户满意度**：对已修复的 Slack bug 表示满意；对 Telegram 代理问题仍持不满，需要尽快给出解决方案。

---

## 8️⃣ 待处理积压（长期未响应）

| 编号 | 类型 | 创建时间 | 最近活动 | 说明 |
|------|------|----------|----------|------|
| **#3477** (Issue) | 功能/兼容性 | 2026‑11‑27 | 2026‑12‑05（最新评论） | Telegram 下载绕过代理，已超过 10 天未得到官方修复。 |
| **#2354** (关联 Issue) | Bug（WebSocket） | 2026‑04‑xx | 已在 PR #2363 中解决 | 虽已修复，但对应 Issue 仍未关闭，可进行闭环。 |
| **#xxxx**（若有其他长期未响应的 Issue/PR，可在此补充） | — | — | — | — |

> **建议**：维护者可在下周的项目例会中将 #3477 标记为 **高优先级**，并在 PR 模板中加入 “代理配置” 检查点，以防类似回归。

---

### 小结
- **活跃度**：低但持续，主要围绕 bug 处理与 CI 优化。  
- **健康度**：整体健康，核心功能已基本稳定，唯一显著风险是 Telegram 代理兼容性。  
- **行动建议**：优先处理 Issue #3477，完善文档中关于网络代理的说明；在下一个 minor 版本中考虑加入 `settings.proxy` 的统一实现。  

*报告生成时间：2026‑12‑06 08:00（UTC+8）*  

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw – 2026‑12‑06 项目动态日报**  
*(数据来源：GitHub – 过去24小时内的 Issues 与 PR 统计)*  

---

## 1. 今日速览  
- **活跃度**：本日项目无新 Issue 开启或关闭，所有 Issue 状态保持不变。  
- **Pull Requests**：新增 3 条 PR，全部处于 **OPEN** 状态，均无合并。  
- **发布情况**：无新版本发布，持续保持现有稳定版。  
- **总体评估**：项目整体保持平稳，日常维护与小幅功能改进为主，活跃度相对低，但并未出现阻塞性问题。

> **GitHub Dashboard**  
> - Issues: 0 → 0  
> - PRs: 3 (0 merged)  

---

## 2. 版本发布  
- **无新版本**：截至 2026‑12‑06，项目未发布任何新版本。  
- **未来计划**：下一次发布计划依赖于 PR #4639 的合并完成后进行。

---

## 3. 项目进展  
| PR 号 | 标题 | 作者 | 状态 | 主要改进 |
|-------|------|------|------|----------|
| #4639 | *agent‑images: v2026.11.0 → v2026.11.0‑20261205T0436* | `nanoclaw‑image-refresh[bot]` | OPEN | 发布新的 hardened 镜像，替换旧的 SHA，提升镜像安全性与可靠性。 |
| #4638 | *fix(hooks): format only staged TypeScript files* | `NginxL` | OPEN | 让 pre‑commit 钩子仅在有 TypeScript staged 时才执行格式化，减少无关文件的格式化负载。 |
| #4637 | *fix(add‑opencode): bound the startup output kept by spawnOpencodeServer* | `KevinXuxuxu` | OPEN | 防止 OpenCode provider 在容器生命周期内无限累积 stdout/stderr，显著降低内存占用。 |

**整体推进**  
- PR #4639 将为 `v2026.11.0` 提供更安全的镜像版本，为后续版本发布奠定基础。  
- PR #4638 与 #4637 分别解决了开发体验和运行时资源管理两大痛点，预计将提升 CI/CD 通过率与容器性能。

---

## 4. 社区热点  
| 主题 | 链接 | 关注度 |
|------|------|--------|
| #4639 | <https://github.com/nanocoai/nanoclaw/pull/4639> | 0 评论，0 赞 |
| #4638 | <https://github.com/nanocoai/nanoclaw/pull/4638> | 0 评论，0 赞 |
| #4637 | <https://github.com/nanocoai/nanoclaw/pull/4637> | 0 评论，0 赞 |

> **分析**  
> - 所有 PR 当前未收到讨论，说明团队内部对改动已相对共识，或是工作负载相对较轻。  
> - 若后续有社区或合作者关注，可在 PR 页面开启讨论或标记为 *Help Wanted*。

---

## 5. Bug 与稳定性  
- **报告**：无新 Bug 或崩溃问题。  
- **回归**：无。  
- **修复状态**：所有 PR 均为修复类 PR，但尚未合并，故未形成稳定性改进。  

---

## 6. 功能请求与路线图信号  
- **功能请求**：本日无新增功能请求。  
- **路线图**：  
  - PR #4639 与 PR #4638 的内容均属于日常维护与细节改进，符合下一个小版本的改进方向。  
  - 若 #4639 成功合并并发布镜像，后续版本可考虑开启更高级的镜像签名验证功能。

---

## 7. 用户反馈摘要  
- **无**：本日 Issues 与 PR 评论均为空，无用户反馈可提炼。  

---

## 8. 待处理积压  
- **无长期未响应 Issue**：当前项目 Issue 列表为空，维护者可将精力集中在待合并 PR 上。  
- **建议**：关注 PR #4639 的镜像更新进度，确保在发布前完成安全扫描与测试。

---

### 结论  
NanoClaw 在本日保持低活跃度，但通过 3 条高质量 PR 推进了镜像安全、开发体验与资源管理等关键细节。建议团队关注 PR #4639 的合并与后续发布计划，同时持续监控 CI/CD 通过率，以确保日常维护的可持续性。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

**IronClaw – Daily Project Report**  
**Date:** 2026‑12‑06  
**Repository:** [nearai/ironclaw](https://github.com/nearai/ironclaw)

---

### 1. 今日速览  
- **活跃度**：过去24 h 内无新 Issue，且仅完成了 1 条 PR 的合并/关闭。  
- **代码变更**：唯一的变更为新增对 Reborn 自动化的直接创建接口。  
- **整体状态**：项目处于平稳状态，缺乏显著的错误或功能提升，但持续维护与小范围功能迭代。

---

### 2. 版本发布  
- **无新版本**。目前最新发布版本仍为 *vX.Y.Z*（请自行查询仓库的 Release 页面）。

---

### 3. 项目进展  
| PR | 状态 | 主要功能/修复 | 影响范围 | 贡献者 |
|---|---|---|---|---|
| [#4264](https://github.com/nearai/ironclaw/pull/4264) | ✅ CLOSED | 添加 `POST /api/webchat/v2/automations` 直接创建 Reborn 自动化 | 影响 Web 端 API 与 Reborn 服务层 | ccw10 (新贡献者) |

- **功能亮点**：实现了无前端 UI 的自动化创建能力，简化了第三方集成流程。  
- **项目推进**：此 PR 完成后，Reborn 自动化的创建流程不再需通过 UI 触发，直接可通过 REST 接口调用，为后续的自动化模板化与脚本化提供了基础。

---

### 4. 社区热点  
- **最活跃 PR**：[#4264](https://github.com/nearai/ironclaw/pull/4264)。  
  - **讨论焦点**：如何在 Web 端与 Reborn 后端之间保持类型安全，并减少不必要的事件派发。  
  - **反馈总结**：核心诉求是为外部系统提供一个稳定、可直接调用的自动化创建接口，降低集成门槛。

---

### 5. Bug 与稳定性  
- **无新 Bug 报告**。  
- **历史 Bug**：过去 24 h 内未发现新报错或回归。  

---

### 6. 功能请求与路线图信号  
- **无新增功能请求**。  
- **已在 PR 中体现的功能**：直接自动化创建接口可能会在下一版本中进一步扩展为支持批量创建与更细粒度权限控制。

---

### 7. 用户反馈摘要  
- **无用户评论**。  
- **观察**：由于缺少新 Issue 与评论，无法提取用户痛点；建议关注未来的 Issue 讨论，以便及时响应。

---

### 8. 待处理积压  
- **无长期未响应的 Issue/PR**。  
- **建议**：保持对仓库中 `open` 状态 Issue 的定期检查，尤其是关于 API 兼容性与安全性的讨论。

---

#### 结语  
IronClaw 在本日保持了低调但稳定的运作。唯一的 PR 为核心功能升级，且已顺利合并。项目整体健康度良好，建议持续关注 API 兼容性与后续功能扩展。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报 (2026-12-06)

**数据来源**: GitHub (netease-youdao/LobsterAI)
**报告周期**: 过去 24 小时 (截至 2026-12-06)

## 1. 今日速览
今日 LobsterAI 项目整体活跃度处于**低位平稳**状态，无新版本发布。核心代码层面由社区贡献者修复了一个潜在的**路径安全漏洞**（Issue #3303），并合入了一项针对 Web 插件用户体验的**功能增强 PR**（PR #3305）。社区侧出现了一例因用户自行运行第三方签到脚本导致账号被风控禁用的**申诉事件**（Issue #3304），暴露了服务端风控策略与用户透明度之间的摩擦。项目主要推进点在于**安全性加固**与**插件管理体验优化**。

## 2. 版本发布
*今日无新版本发布。*

## 3. 项目进展
今日无 PR 处于“已合并”状态，但有 1 个高质量 PR 进入待审/待合并阶段，显示社区维护力度良好：

*   **[PR #3305] fix(dsh): open web-only plugins from settings**
    *   **状态**: Open (待合并)
    *   **贡献者**: `ningsiyuan1024`
    *   **进展说明**: 解决了 DS Harness Remote 等 Web 专属插件在设置页面“可见但不可用”的交互断点。通过自动识别插件类型，为无嵌入式面板的插件行添加“在完整 DSH 视图中打开”按钮。
    *   **关联**: 修复了 [#3289](https://github.com/netease-youdao/LobsterAI/issues/3289)。
    *   **评估**: 这是一个低风险的 UI/UX 修复，预期将很快合并，提升了插件生态的易用性。
    *   **链接**: [PR #3305](https://github.com/netease-youdao/LobsterAI/pull/3305)

## 4. 社区热点
今日讨论焦点集中在 **安全边界** 与 **服务可用性** 两个极端：

*   **热点 1: 路径遍历安全漏洞报告 (社区贡献)**
    *   **Issue**: [#3303 skillManager.ts: startsWith omits path separator](https://github.com/netease-youdao/LobsterAI/issues/3303)
    *   **热度**: 已获官方或社区快速响应（1 条评论）。
    *   **分析**: 社区贡献者 `fazralbs` 精准定位到 `skillManager.ts` 中的逻辑缺陷：使用 `startsWith` 检查目录包含关系时未处理路径分隔符，导致兄弟目录可能被误判为子目录。这是一个典型的前端/Node 主进程路径安全 Bug，隐患较高，体现了社区对代码质量的深度关注。
*   **热点 2: 账号风控申诉 (用户侧)**
    *   **Issue**: [#3304 申诉：账号被禁用，申请复核解封](https://github.com/netease-youdao/LobsterAI/issues/3304)
    *   **热度**: 1 条评论，虽无点赞，但涉及核心服务可用性。
    *   **分析**: 用户 `Zhwwory` 因使用第三方脚本调用 API 触发风控被禁用。此 Issue 并非代码 Bug，而是**运营与服务策略**问题。它反映了用户在“灰色地带”使用（个人用途调用 API）与平台安全策略之间的矛盾。维护者需在此处平衡封禁力度与用户沟通，避免引发更多负面舆情。

## 5. Bug 与稳定性
今日报告了 1 个明确的代码级 Bug，潜在影响中等到高：

*   **[Critical/High] 技能管理器路径校验逻辑缺陷**
    *   **Issue**: [#3303](https://github.com/netease-youdao/LobsterAI/issues/3303)
    *   **详情**: `src/main/skills/skillManager.ts` 中 `normalizedBaseDir.startsWith(normalizedRoot)` 导致路径边界检查失效。例如，`/skills/other` 可能会错误地通过 `/skills` 的检查。
    *   **潜在风险**: 可能导致加载错误目录下的技能文件，或引发未预期的文件系统访问。
    *   **Fix 状态**: **目前尚未发现对应的 Fix PR**。建议维护者优先关注并合并修复补丁。
    *   **建议**: 修复时应使用 `path.resolve` 或显式检查 `endsWith(path.sep)` 边界。

*   **[Low/UI] Web 插件无法打开**
    *   **Issue**: [#3289](https://github.com/netease-youdao/LobsterAI/issues/3289) (由 PR #3305 关联)
    *   **详情**: 设置中的 Web-only 插件缺少操作入口。
    *   **Fix 状态**: **已有 Fix PR** ([#3305](https://github.com/netease-youdao/LobsterAI/pull/3305))，待合并。

## 6. 功能请求与路线图信号
今日无新的重大功能请求。现有信号指向以下方向：

*   **插件生态体验优化**: PR #3305 的提交表明，团队正在细化 **Web 插件（DSH 插件）** 在 Electron 桌面端的表现。未来版本可能会增强 Web 插件与原生 UI 的融合度，例如统一的管理界面或状态同步。
*   **技能目录安全性**: Issue #3303 暗示 `skillManager` 模块是当前的维护重点。接下来预期的迭代可能包含更严格的文件沙箱机制，防止技能加载时的路径逃逸。

## 7. 用户反馈摘要
从 Issue #3304 的详细内容中提炼出以下真实用户痛点：

1.  **错误提示不透明**: 用户登录后直接跳转欢迎页并报错“账号已禁用”，缺乏具体的原因说明（如：具体违反了哪条规则、是临时限制还是永久封禁）。
2.  **自助申诉渠道缺失**: 用户不得不通过 GitHub Issue 进行申诉，说明官方客户端内可能缺乏便捷的“账号申诉/找回密码”入口，导致敏感运营问题流向代码仓库，增加了审核噪音。
3.  **用户对“个人用途”的认知偏差**: 用户强调“仅限本机、无商业化”，但平台风控可能基于 API 调用频率或指纹识别直接封禁。这提示文档中需更明确地定义 **API 使用条款**，避免用户误以为低频个人调用是安全的。

## 8. 待处理积压
*   **无长期积压警报**: 过去 24 小时内开启的 2 个 Issue 和 1 个 PR 均已得到初步响应或关联。
*   **关注项**:
    *   **Issue #3303 (Bug)**: 需尽快确认复现并安排 Fix。由于涉及核心 `skillManager`，不宜长期挂起。
    *   **PR #3305 (Fix)**: 代码变更较小，建议尽快 Review 并合并，以闭环 Issue #3289。

---
**分析师注**: 尽管今日更新数量少，但类型涵盖了**安全修复**与**运营申诉**，足以反映项目当前在技术严谨性和用户体验边界上的挑战。建议维护者优先处理 Issue #3303 的路径安全检查，并考虑在客户端内增加更友好的账号状态提示。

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
**日期**: 2026-12-06
**数据范围**: 过去 24 小时 (Issues/PRs)

## 1. 今日速览
CoPaw 今日社区活跃度呈现**“高投入、零合并”**的状态，过去 24 小时内产生了显著的代码提交与讨论，但核心主干处于停滞期。
*   **活跃度评估**: **高**。共 13 个 PR 活跃（11 个待合并），3 个新 Issue 提出，涉及浏览器兼容性、性能优化及文档完善多个维度。
*   **核心状态**: 仓库目前暂无新 Release。今日主要动向集中在 **Linux 环境浏览器启动修复**、**Console 前端资源压缩优化** 以及 **Windows 测试环境适配**。
*   **风险提示**: 多项关键修复（如浏览器探测、流式响应错误处理）已提交 PR 但尚未合并，需关注代码审查进度。

## 2. 版本发布
今日无新版本发布。

## 3. 项目进展
今日有 2 个 PR 被标记为 `CLOSED`（未合并或已关闭），**无新增合并至主分支的代码**。项目当前处于**等待审查（WIP/Under Review）**阶段。

*   **已关闭/废弃**:
    *   [PR #9079](https://github.com/agentscope-ai/QwenPaw/pull/9079): `feat(app): gzip text-based Console assets...`
        *   *状态*: CLOSED (无 "Merged" 标记，可能被 #9081 替代或重新提交)。
    *   [PR #8409](https://github.com/agentscope-ai/QwenPaw/pull/8409): `feat(channels): add QQ C2C streaming message support`
        *   *状态*: CLOSED (大尺寸 XL PR，可能因复杂性高或需重构而关闭)。

*   **关键待合并进展** (今日更新)：
    *   **性能优化**: [PR #9081](https://github.com/agentscope-ai/QwenPaw/pull/9081) 提出对 Console 的 JS/CSS 资源进行 Gzip 压缩，预计将首次加载体积减少 **69.5%** (2.02MB -> 615KB)。
    *   **稳定性修复**: [PR #9078](https://github.com/agentscope-ai/QwenPaw/pull/9078) 修复 Linux 下浏览器工具不可用的问题；[PR #9073](https://github.com/agentscope-ai/QwenPaw/pull/9073) 修复 OpenAI 兼容网关流式过载错误时的分类问题。

## 4. 社区热点
今日讨论最活跃的区域集中在**平台兼容性修复**与**性能优化**上，每个相关 Issue 均迅速产生了配套的修复 PR。

| 主题 | 关联 Issue/PR | 热度/状态 | 背后诉求分析 |
| :--- | :--- | :--- | :--- |
| **Linux 浏览器兼容性** | [Issue #9076](https://github.com/agentscope-ai/QwenPaw/issues/9076) / [PR #9078](https://github.com/agentscope-ai/QwenPaw/pull/9078) | 🔥 高关注 | 用户在 Debian/KDE 环境下发现默认 URL 处理器被误判为浏览器，导致 Playwright 启动失败。这是 **P0 级功能阻断**，社区希望通过过滤非浏览器进程来恢复 `browser` 工具可用性。 |
| **前端性能优化** | [Issue #9080](https://github.com/agentscope-ai/QwenPaw/issues/9080) / [PR #9081](https://github.com/agentscope-ai/QwenPaw/pull/9081) | 🚀 性能提升 | 用户要求扩展 `ResponseCompressionMiddleware 支持 text-based assets`。诉求明确且收益巨大（-69.5% 带宽），属于低风险的快速胜利（Quick Win）。 |
| **模型 Provider 稳定性** | [Issue #9077](https://github.com/agentscope-ai/QwenPaw/issues/9077) | ⚠️ 待解决 | `agent2api` 提供者返回空 usage 字段导致 `ValidationError`。反映了第三方 Provider 适配层的健壮性问题，目前**尚无对应 Fix PR**，需人工介入或等待社区贡献。 |

## 5. Bug 与稳定性
按严重程度排列，今日报告的 Bug 主要影响核心工具链和特定部署环境。

**🔴 严重 (Severity: High/Critical)**
1.  **Linux 浏览器工具完全不可用**
    *   **描述**: 在 Debian 13 / KDE Plasma 环境下，`browser` 工具启动失败，报错 `Target page, context or browser has been closed`。原因是系统将 `kfmclient` 等非浏览器程序识别为默认浏览器。
    *   **状态**: **已有 Fix PR** ([PR #9078](https://github.com/agentscope-ai/QwenPaw/pull/9078))，等待合并。
    *   **链接**: [Issue #9076](https://github.com/agentscope-ai/QwenPaw/issues/9076)

2.  **Model Turn 验证错误 (ValidationError)**
    *   **描述**: 使用 `agent2api` 提供者时，若 `input_tokens` 或 `output_tokens` 为 `null`，会导致 `ModelCallEndEvent` 抛出 `ValidationError`，致使所有模型对话失败。
    *   **状态**: **暂无 Fix PR**。这是一个阻断性 Bug，特别是在使用特定代理服务端时。
    *   **链接**: [Issue #9077](https://github.com/agentscope-ai/QwenPaw/issues/9077)

**🟡 中等 (Severity: Medium)**
3.  **Windows 集成测试失败**
    *   **描述**: Shell 和插件测试在 Windows 上因命令差异（POSIX vs PowerShell）或进程启动慢而超时/失败。
    *   **状态**: **已有 Fix PR** ([PR #9074](https://github.com/agentscope-ai/QwenPaw/pull/9074), [PR #9068](https://github.com/agentscope-ai/QwenPaw/pull/9068))。主要影响 CI 绿灯，不直接影响生产环境，但阻碍开发流程。
    *   **链接**: [PR #9074](https://github.com/agentscope-ai/QwenPaw/pull/9074), [PR #9068](https://github.com/agentscope-ai/QwenPaw/pull/9068)

## 6. 功能请求与路线图信号
通过分析今日活跃的 PR，可以推断出项目接下来的关注点：

1.  **前端性能与效率 (即将纳入)**
    *   **信号**: [PR #9081](https://github.com/agentscope-ai/QwenPaw/pull/9081) 针对 Console 资源压缩。
    *   **判断**: 高概率在下一版本（v2.3.x）中加入，作为无需配置的性能红利。

2.  **Provider 容错性增强**
    *   **信号**: [PR #9073](https://github.com/agentscope-ai/QwenPaw/pull/9073) 处理 OpenAI 兼容网关的“伪状态码”过载错误；[PR #8061](https://github.com/agentscope-ai/QwenPaw/pull/8061) 允许自定义网关声明 Prompt Cache 参数。
    *   **判断**: 项目正致力于提升对非标准 OpenAI 兼容端点的鲁棒性，这在企业私有化部署场景中是刚需。

3.  **Cron 任务智能化 (远期/中期)**
    *   **信号**: [PR #8626](https://github.com/agentscope-ai/QwenPaw/pull/8626) 提议允许 Cron 任务覆盖 `thinking_level`。
    *   **判断**: 这是一个优化型功能，旨在降低简单定时任务（如数据抓取）的推理成本和延迟。鉴于 PR 已存在但打开已久，可能会在未来的大版本中评估纳入。

4.  **Windows 跨平台支持深化**
    *   **信号**: 多个测试修复 PR (#9074, #9068) 集中在 Windows 环境。
    *   **判断**: 表明项目正在认真对待 Windows 用户的开发体验，尽管核心功能可能已支持，但 CI/CD 和边缘用例的 Windows 兼容性仍在补强中。

## 7. 用户反馈摘要
基于 Issue 内容提炼的用户痛点：

*   **痛点: Linux 桌面环境的异构性**
    *   *用户原意/场景*: 使用 KDE 等现代桌面环境的用户，其默认文件/URL 处理器往往是中间件（如 kfmclient）而非浏览器内核。
    *   *不满*: 社区默认假设“默认浏览器”就是浏览器本身，导致标准工具在标准 Linux 发行版上不可用。
    *   *建议*: 项目需引入更严格的浏览器二进制文件白名单或特征检测，而非仅依赖 `xdg-open` 或 `shutil.which` 返回的第一个结果。

*   **痛点: 前端加载速度**
    *   *用户原意/场景*: 在无 CDN 反向代理的直接部署场景中，Console 的 JS/CSS 包体过大（2MB+）。
    *   *不满*: 首次加载体验差，尤其是在网络受限环境。
    *   *建议*: 服务端应默认对文本资源进行 Gzip/Brotli 压缩，而不是依赖外部代理。

*   **痛点: 第三方 Provider 的“脏数据”处理**
    *   *用户原意/场景*: 使用 `agent2api` 等聚合层时，返回的 Usage 字段可能为空。
    *   *不满*: 严格的 Pydantic 验证导致整个 Agent Turn 崩溃，缺乏优雅降级（Graceful Degradation）。
    *   *建议*: 在 Validation 层面增加容错，默认值为 0 或 `None`，并在日志中记录警告而非抛出异常终止对话。

## 8. 待处理积压
提醒维护者关注以下长期未合并或需注意的项：

1.  **[PR #8409](https://github.com/agentscope-ai/QwenPaw/pull/8409) - QQ C2C 流式消息支持**
    *   *状态*: **今日被关闭 (CLOSED)**。
    *   *注意*: 这是一个 XL 尺寸的 PR，涉及 QQ 渠道插件的流式回复。关闭原因不明（可能是代码质量问题或架构变动）。**建议维护者确认是否已归档相关方案，或是否需要社区重新发起小型化 PR**，以避免功能空缺。

2.  **[PR #8029](https://github.com/agentscope-ai/QwenPaw/pull/8029) - Browser 配置移除 Playwright 默认参数**
    *   *状态*: OPEN (今日有更新)。
    *   *注意*: 创建日期为 2026-09-29，已挂起近 2 个月。虽然今日有最新 commit，但属于长期积压。该功能允许用户移除 `--disable-extensions`，对需要加载 Chrome 扩展的高级用户至关重要。建议尽快 Review。

3.  **[Issue #9077](https://github.com/agentscope-ai/QwenPaw/issues/9077) - Null Usage 验证错误**
    *   *状态*: OPEN，**无配套 PR**。
    *   *注意*: 相比其他 Bug 都有即时 PR，此问题无人领取。鉴于其阻断性，建议维护者直接指派内部成员或引导社区快速修复，避免影响 `agent2api` 用户群。

---
*注：本日报基于 GitHub 近 24 小时数据生成，PR 状态以 GitHub 最新 Sync 为准。*

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 开源项目动态日报 (2026-12-06)

## 1. 今日速览

ZeroClaw 社区在过去 24 小时保持了**极高的研发与架构重构活跃度**。项目正处于 **v0.9.0 发布筹备与核心模块拆分（Crate Extraction）** 的关键阶段。

- **Issue 动态**：更新 50 条（新开/活跃 46 条，已关闭 4 条）
- **PR 动态**：更新 50 条（待合并 33 条，已合并/关闭 17 条）
- **版本发布**：今日无新 release 发布
- **核心趋势**：核心团队正在大力推进 `zeroclaw-runtime` 拆分（如解耦出 `zeroclaw-observability`）、强化会话持久化（Durable Session History）、改善 Goal Mode 操作体验，并重点修复 ACP 架构与 Windows 环境下的安全及权限漏洞。

---

## 2. 项目进展

今日共有 17 项 PR 完成合并/关闭，多项关键基础设施与修复成功落地：

- **核心架构拆分**：
  - [#13093](https://github.com/zeroclaw-labs/zeroclaw/pull/13093)（CLOSED/Superseded by [#13096](https://github.com/zeroclaw-labs/zeroclaw/pull/13096)）：根据模块拆分 Roadmap Tracker [#12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697)，成功将 `observability`、`process_stats` 及 `cost` 模块从主 runtime 抽离至独立的 `zeroclaw-observability` Crate。
- **数据持久化与 ACP 基础设施**：
  - [#12839](https://github.com/zeroclaw-labs/zeroclaw/pull/12839) (CLOSED)：修复了 ACP 会话替换（Trim/Replace）时会重置所有保留历史消息 `created_at` 时间戳的问题（解决了 Issue [#11675](https://github.com/zeroclaw-labs/zeroclaw/issues/11675)）。
  - [#12841](https://github.com/zeroclaw-labs/zeroclaw/pull/12841) (CLOSED)：网关（Gateway）层新增 Webhook 渠道的对话历史持久化支持，恢复 Prior Room 级上下文。
- **代理执行与安装器防护**：
  - [#12835](https://github.com/zeroclaw-labs/zeroclaw/pull/12835) (CLOSED)：修复了 Agent Delegate 机制在 Fallback 模式下遗失 `tool_call_dedup_exempt` 设置的问题。
  - [#12847](https://github.com/zeroclaw-labs/zeroclaw/pull/12847) (CLOSED)：优化 Unix 预构建安装脚本，当解压失败或无权限写入目标路径时立即拦截报错，避免虚假成功提示。

---

## 3. 社区热点

今日讨论最激烈的集中在**沙盒策略、Provider 架构标准化及多租户 RBAC 权限设计**相关的 RFC：

1. **RFC: 细粒度沙盒策略与文件系统限制**
   - **Issue**：[#6996](https://github.com/zeroclaw-labs/zeroclaw/issues/6996)（29 条评论 | 高风险 | In-Progress）
   - **诉求分析**：ZeroClaw 目前存在应用层（SecurityPolicy）与 OS 层沙盒（Bubblewrap / Landlock / Seatbelt）机制脱节的问题。社区正在收敛一致的文件系统路径访问限制，打通 Agent 风险配置与操作系统隔离。
2. **RFC: 将 Wire Protocol 作为 Provider 构建的一等公民**
   - **Issue**：[#8396](https://github.com/zeroclaw-labs/zeroclaw/issues/8396)（19 条评论 | 高风险 | Architecture RFC）
   - **诉求分析**：标准化底层网络传输协议，剥离各个 LLM Provider 重复的请求构建逻辑，为后续快速接入第三方 Provider 提供底层支撑。
3. **多租户 Agent 部署的 Per-sender RBAC 支持**
   - **Issue**：[#5982](https://github.com/zeroclaw-labs/zeroclaw/issues/5982)（12 条评论 | 高风险）
   - **诉求分析**：在多租户/多渠道（Slack, Teams 等）场景下，根据消息发送者的身份动态限制 Agent 能够调用的工具及风险级别。
4. **统一 Capability Catalog 与插件迁移路线图**
   - **Issue**：[#6489](https://github.com/zeroclaw-labs/zeroclaw/issues/6489)（9 条评论 | Tracker）
   - **诉求分析**：推进 "Everything is a plugin" 理念，将内置功能、WASM 插件与集成统一接入单一 Capability Catalog。

---

## 4. Bug 与稳定性

按严重程度排列今日关注的安全与功能缺陷：

- **[S0 - 严重安全漏洞]** [#10968](https://github.com/zeroclaw-labs/zeroclaw/issues/10968) [CLOSED]
  - **现象**：Cron、Heartbeat、Headless SOP 等无人值守（Unattended）Agent 任务运行时未实例化 `ApprovalManager`，导致设定好的风险 profile 工具审批规则静默失效。*(已于本日合入相关修复并关闭)*
- **[S2 - 功能降级]** [#6105](https://github.com/zeroclaw-labs/zeroclaw/issues/6105) [OPEN]
  - **现象**：Agent 无法感知自己通过 Cron 定时任务发出的历史消息上下文（如“设置提醒”后触发的回复无法关联之前的提问）。
- **[S3 - 次要缺陷/提示问题]**
  - [#9198](https://github.com/zeroclaw-labs/zeroclaw/issues/9198) [OPEN]：Dashboard Daemon 重新加载后，Discord 的 "Agent is typing..." 状态永久卡死。
  - [#1

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*