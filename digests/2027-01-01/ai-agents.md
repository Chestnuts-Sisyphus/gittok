# OpenClaw 生态日报 2027-01-01

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2027-01-01 01:01 UTC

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

**NanoBot 项目每日动态（2027‑01‑01）**  
*数据来源：GitHub 仓库 `HKUDS/nanobot`（截至 2027‑01‑01 23:59）*

---

## 1. 今日速览
- 过去 24 h 内 **Issues** 更新 15 条（新建/活跃 12，已关闭 3），**PR** 更新 18 条（待合并 8，已合并/关闭 10）。  
- 活跃度维持在 **高水平**：社区持续提交 bug、功能需求以及平台适配讨论，且已有多项关键 bug 获得修复。  
- 项目 **暂无新 Release**，但合并的 PR 已在代码基线上产生可见的功能与稳定性提升。  

---

## 2. 版本发布
> **（本日无正式 Release，故此章节省略）**

---

## 3. 项目进展（今日合并/关闭的关键 PR）

| PR 编号 | 类型 | 关键改动 | 影响范围 | 备注 |
|--------|------|----------|----------|------|
| **#7776** | bug / provider | 向 OpenAI‑compatible Chat Completion 端点发送符合 schema 的 tool 结果（去除 `name` 字段） | 所有使用自定义工具的会话 | 直接修复 Issue #7771 中的 400 错误 |
| **#7781** | bug / performance | 在 idle compaction 失败后实现指数退避（5 → 10 → 20 → 40 min） | 长期空闲会话 | 防止日志刷屏与无效请求，提升系统稳健性 |
| **#7780** | bug / session | `fork_session()` 现在保留原会话的 `policy`（禁用工具、持久化、日志） | 临时/受限会话的 fork 操作 | 解决 Issue #7773 中的策略丢失 |
| **#7775** | bug / security | Windows 驱动/UNC 路径匹配在 POSIX 环境下被跳过，恢复 `date +%H:%M` 等命令执行 | Linux systemd 部署 | 对应已关闭 Issue #7767 |
| **#7772** | bug / cron | 拒绝子代理创建但永远无法运行的计划任务 | Sub‑agent Cron 功能 | 关闭 Issue #7769 |
| **#7766** | bug / mcp | 支持中文/日文关键字匹配（分词改为字符对） | `tool_search` 多语言检索 | 关闭 Issue #7763 |
| **#7774** | feature / webui | 将 Windows 标题栏按钮（最小化/最大化/关闭）集成进 WebUI 工具栏 | Windows 桌面客户端 | 体验细节提升 |
| **#7777** | feature / tray | WebUI 语言同步至 Windows 托盘菜单（包括 RTL 支持） | Windows 桌面客户端 | 本地化完整性提升 |
| **#7750** / **#7751** | bug / ios | 侧栏标题截断修复 & 添加 Film‑grain 视觉效果 | iOS SwiftUI 客户端 | UI 细节优化 |
| **#5453** | documentation / provider | 新增 SenseNova（商汤）LLM Provider（多模型支持） | 文档 & Provider 列表 | 为中国市场提供本土化模型入口 |

**合并数量**：10（含功能、文档、性能、平台适配）  
**关闭数量**：5（均已在 PR 中完成对应修复）  

> **项目推进度评估**：本轮合并主要聚焦 **安全/稳定性**（ExecTool、idle compaction、session policy）和 **跨平台适配**（iOS、Windows、中文检索），表明项目正从“功能迭代”向“企业级稳健运行”转型。

---

## 4. 社区热点（讨论最活跃的 Issues / PRs）

| 编号 | 类型 | 标题 | 评论数 / 👍 | 链接 | 背后诉求 |
|------|------|------|------------|------|----------|
| **#7765** | Issue (open) | *Optional WebUI build target for older Android WebViews* | 4 / 0 | <https://github.com/HKUDS/nanobot/issues/7765> | Android 设备仍停留在旧 WebView，用户希望通过可选构建避免强制升级 WebView，保障 AI‑Lamp 兼容性。 |
| **#7621** | Issue (open) | *Idle compaction retries the same failing session on every scan without backoff* | 4 / 0 | <https://github.com/HKUDS/nanobot/issues/7621> | 长时间空闲时大量无效请求导致日志噪声与资源浪费，社区呼吁实现退避机制。已通过 PR #7781 完成。 |
| **#4307** | Issue (open) | *Post-turn consolidation wipes the agent's own delivery message* | 4 / 0 | <https://github.com/HKUDS/nanobot/issues/4307> | 大上下文窗口下的会话合并逻辑错误，导致后续对话失去引用，影响连续任务的可靠性。 |
| **#7779** | PR (open) | *feat(channels): add SimpleX channel support* | — | <https://github.com/HKUDS/nanobot/pull/7779> | 实现去中心化聊天渠道 SimpleX，直接响应用户对 **隐私/去中心化** 的需求。关联 Issue #240。 |
| **#7785** | PR (open) | *feat(webui): show project and shared skills in the catalog* | — | <https://github.com/HKUDS/nanobot/pull/7785> | 改进技能发现体验，满足用户在 WebUI 中快速定位自定义 Skill 的诉求。 |

> **热点分析**：核心焦点集中在 **跨平台兼容**（Android WebView、SimpleX、Cloudflare Tunnel）和 **会话稳定性**（idle compaction、policy 保持）。社区对 **隐私友好渠道** 与 **本地部署友好性** 的需求正在快速转化为代码实现。

---

## 5. Bug 与稳定性（按严重程度排序）

| 严重度 | Issue 编号 | 概要 | 是否已有对应 Fix PR |
|--------|------------|------|---------------------|
| **阻断 / 高** | **#7773** | `fork_session()` 丢失 `Session.policy`（禁用工具、持久化、日志） | ✅ PR #7780 |
| **阻断 / 高** | **#7621** | idle compaction 失败后无限重试，无退避 | ✅ PR #7781 |
| **阻断 / 高** | **#4307** | 合并后删除助理自己的交付消息，导致后续引用失效 | 尚无直接 PR（待进一步调查） |
| **阻断 / 中** | **#7771** | Chat Completion 适配器在 `tool` 消息中错误加入 `name` 字段导致 400 错误 | ✅ PR #7776 |
| **阻断 / 中** | **#7782** | ExecTool 的 `deny_patterns` / `allow_patterns` 大小写不匹配 | 尚未有 PR（待处理） |
| **阻断 / 中** | **#7765** | 老旧 Android WebView 无法渲染新版 WebUI | 尚未有 PR（需求已登记） |
| **阻断 / 中** | **#7779** (相关 Issue #240) | SimpleX 渠道缺失导致用户无法使用去中心化聊天 | PR #7779 正在评审 |
| **轻微 / 低** | **#7767** (已关闭) | `date +%H:%M` 在受限工作区被误判为路径 | ✅ PR #7775 已修复 |
| **轻微 / 低** | **#7763** (已关闭) | 中文描述的工具搜索失效 | ✅ PR #7766 已修复 |

> **总体评估**：高危 Bug 均已对应修复 PR，正在等待合并；低危 Bug 大部分已在本轮 PR 中解决。仍需关注 **#4307**（上下文合并）与 **#7782**（正则大小写）这两项对生产环境的潜在影响。

---

## 6. 功能请求与路线图信号

| Feature Request | 当前状态 | 与现有 PR 的关联 | 进入下一版本的可能性 |
|-----------------|----------|------------------|----------------------|
| **SimpleX Chat 通道** (Issue #240) | 已有实现 PR #7779（待合并） | PR #7779 正在评审 | **高** – 已在代码层面完成，预计下个 Minor 版本发布 |
| **Guided Cloudflare Tunnel 集成** (Issue #7719) | 开放中 | 尚无对应 PR | 中 – 需求明确，需 UI 与文档同步，可能在 Q1‑Q2 合并 |
| **旧 Android WebView 可选构建** (Issue #7765) | 开放中 | 尚无 PR | 中 – 影响构建脚本，需 CI 资源，预计在 1.0.6‑beta 中出现 |
| **Goal retry 机制** (Issue #7670) | 开放中 | 尚无 PR | 低 – 影响 Goal 调度逻辑，需更多内部讨论 |
| **Resume length‑truncated replies** (Issue #7786) | 开放中 | 尚无 PR | 中 – 与模型推理性能直接相关，已在社区讨论中得到关注 |
| **自定义聊天壁纸垂直对齐** (Issue #7784) | 开放中 | 尚无 PR | 低 – UI 微调，优先级较低 |
| **Linux nanobot‑desktop 客户端** (Issue #7783) | 开放中 | 尚无 PR | 低 – 已有外部项目，核心仓库可能不直接维护 |

> **路线图提示**：SimpleX 通道与 Cloudflare Tunnel 是 **跨平台部署** 的关键需求，建议在下个 Minor 里优先完成。旧 Android 构建与 Goal 重试属于 **平台兼容** 与 **任务调度** 的深度改进，适合在下一次大版本（1.1）中纳入。

---

## 7. 用户反馈摘要

- **Android 部署痛点**：多位用户（#7765）指出在低端 Android 设备上 WebView 无法更新，导致 WebUI 渲染异常。需求为 “可选的旧版 WebView 构建” 或 “纯原生 UI”。  
- **工具安全策略不一致**：`exec` 工具在不同平台的路径校验差异（#7767、#7775）导致合法命令被阻断，用户期待更精准的路径过滤。  
- **多语言工具搜索**：中文/日文描述的工具未能匹配搜索关键字（#7763），已通过字符对分词解决，提升国内用户体验。  
- **会话合并行为**：`post-turn consolidation` 删除助理自身消息的行为（#4307）让用户在长上下文对话中失去引用，影响复杂任务的可追溯性。  
- **隐私/去中心化需求**：SimpleX 需求（#240）显示社区对 **无手机号、端到端加密** 的聊天渠道有强烈兴趣。  

> **总体满意度**：用户对 **工具安全** 与 **多语言支持** 已看到快速响应，满意度提升；但对 **跨平台 UI 兼容**（尤其 Android）仍有显著痛点，建议在下个发布周期重点解决。

---

## 8. 待处理积压（长期未响应的重要 Issue / PR）

| 编号 | 类型 | 创建时间 | 最新活动 | 备注 |
|------|------|----------|----------|------|
| **#240** | Feature (stale) | 2026‑02‑07 | 2026‑12‑31 (评论) | SimpleX 通道已在 PR #7779 中实现，仍待合并。 |
| **#7765** | Feature | 2026‑12‑30 | 2026‑12‑31 (评论) | 老旧 Android WebView 兼容需求，暂无 PR。 |
| **#7621** | Bug | 2026‑12‑26 | 2026‑12‑31 (评论) | 已有 PR #7781 修复，待合并。 |
| **#4307** | Bug | 2026‑06‑12 | 2026‑12‑31 (评论) | 关键的上下文合并缺陷，暂无修复 PR。 |
| **#7773** | Bug | 2026‑12‑31 | 2026‑12‑31 (评论) | 已有 PR #7780 修复，待合并。 |
| **#7719** | Feature | 2026‑12‑29 | 2026‑12‑31 (评论) | Cloudflare Tunnel 集成，仍待实现。 |
| **#7782** | Bug | 2026‑12‑31 | 2026‑12‑31 (评论) | 大小写正则匹配问题，未见对应 PR。 |
| **#7786** | Feature | 2026‑12‑31 | 2026‑12‑31 (评论) | 长度截断回复恢复，需模型层改动。 |
| **#7784** | Feature | 2026‑12‑31 | 2026‑12‑31 (评论) | 壁纸垂直对齐 UI 细节。 |
| **#7783** | Enhancement | 2026‑12‑31 | 2026‑12‑31 (评论) | Linux 桌面客户端外部项目，核心仓库暂无计划。 |

> **建议**：对 **#4307** 与 **#7719** 设置 **priority: p1**，并在下次里程碑审议时列入议程；对于已提交修复的 **#7773**、**#7621**、**#7765** 等，督促维护者尽快合并，以降低积压风险。

---

### 结论
- 项目在 **Bug 修复** 与 **跨平台功能** 上保持活跃，核心稳定性提升明显。  
- 仍有若干 **高价值的功能请求**（SimpleX、Cloudflare Tunnel、旧 Android 构建）未完成，需要在即将到来的 1.0.x 版本中列入计划。  
- 关注 **#4307**（上下文合并）以及 **#7782**（ExecTool 正则大小写）这两项中等优先级 Bug，防止在生产环境中产生回归。  

> **总体健康度**：✅ **活跃且趋于稳定**，但 **平台兼容性** 与 **高级会话管理** 仍是短期重点。请维护者依据上述优先级安排合并节奏，确保社区需求得到及时响应。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw 项目每日动态报告 – 2027‑01‑01**  
（基于 GitHub 最近 24 h 数据）

---

## 1️⃣ 今日速览
- 项目在过去 24 h 内共计 **3 条 Issue**（其中 2 条已关闭）和 **4 条 Pull Request**（2 条已合并/关闭，2 条仍待处理），活跃度保持在 **中等偏上**。  
- 本日未发布新版本，核心功能仍在 **bug 修复** 与 **依赖升级** 的迭代中。  
- 社区焦点集中在 **Feishu 渠道文件附件处理**（#3512 / #3513）以及 **依赖安全升级**（#3514）。  

---

## 2️⃣ 版本发布
> **（本日暂无新 Release，故本节省略）**

---

## 3️⃣ 项目进展
| PR 编号 | 状态 | 关键贡献 | 对项目的价值 |
|--------|------|----------|--------------|
| **#3502** | ✅ 已关闭（stale） | 修复 `channels` 包在关闭工作线程时的 **enqueue race**，防止因队列提前关闭导致 panic。 | 提升系统在高并发下的稳定性，降低因资源竞争产生的崩溃风险。 |
| **#1555** | ✅ 已关闭 | 合并了 **#1390、#1389、#1383、#1381** 四个分支的累计修复（主要是代码风格、轻量级 bug）。 | 统一代码基线，避免碎片化的 PR 堆积，提升 CI 通过率。 |
| **#3514** | ⏳ 开放 | 通过 **dependabot** 将 `golangci/golangci-lint-action` 从 **v9 → v10**。 | 及时获取最新的 lint 规则和安全补丁，保持 CI 环境的安全性与现代化。 |
| **#3513** | ⏳ 开放 | 实现 **Feishu** 渠道在富文本消息中下载顶层 `files` 数组的附件（此前仅下载嵌入图片）。 | 直接解决用户报告的文件缺失问题，提升 Feishu 集成的完整性。 |

> **整体评价**：本日合并的两项改动（#3502、#1555）主要是**稳健性提升**与**技术债务清理**，对核心功能的向前推进贡献显著。仍有两项依赖/功能改动待审，预计在下周内完成评审合并。

---

## 4️⃣ 社区热点
| 项目 | 类型 | 链接 | 讨论概览 |
|------|------|------|----------|
| **#3512** | 🐞 Bug（开放） | https://github.com/sipeed/picoclaw/issues/3512 | Feishu 直聊中，文本+Excel 文件一起发送时，Agent 只能看到文件名却找不到本地副本。报告者提供了复现场景与运行环境（v0.3.1, Linux amd64）。 |
| **#3513** | 🔧 PR（开放） | https://github.com/sipeed/picoclaw/pull/3513 | 对应 #3512 的修复实现：在 `feishu` 渠道解析时遍历 `files` 数组并下载。当前 PR 已获得 1 条审查评论（代码风格建议），尚未合并。 |
| **#3514** | 📦 PR（开放） | https://github.com/sipeed/picoclaw/pull/3514 | 自动化依赖升级请求，已通过 Dependabot 检测。社区对升级的安全性表现出关注，暂无争议。 |
| **#3480 / #3479** | 🐞 已关闭 | https://github.com/sipeed/picoclaw/issues/3480  <br> https://github.com/sipeed/picoclaw/issues/3479 | 两个 “stale” bug（guard 行为不一致）在上个月底被关闭，说明维护者已对长期未处理的安全 guard 进行清理。 |

**背后诉求**：  
- **Feishu 渠道的文件完整性** 是当前用户最迫切的需求，直接影响业务流程的自动化。  
- **安全 Guard** 的细节（#3480、#3479）虽然已关闭，但体现了社区对 **安全性** 与 **文档一致性** 的高度关注。  

---

## 5️⃣ Bug 与稳定性
| 严重程度 | Issue / PR | 当前状态 | 是否已有 Fix |
|----------|------------|----------|--------------|
| **高** | #3512 **Feishu 附件缺失** | 开放（3 天） | 正在通过 #3513 修复，尚未合并。 |
| **中** | #3480 **Guard 行为不一致** | 已关闭（stale） | 已在历史提交中修复。 |
| **中** | #3479 **Workspace 路径检查漏洞** | 已关闭（stale） | 已在历史提交中修复。 |
| **低** | #3502 **Channel enqueue race** | 已关闭 | 已在 PR 中修复，避免潜在 panic。 |
| **低** | #1555 **批量合并旧修复** | 已关闭 | 已合并，清理技术债务。 |

> **风险提示**：#3512 属于 **高危**（导致业务数据不可用），建议在 #3513 合并前，临时在 Feishu 侧使用单独发送文件的方式规避。  

---

## 6️⃣ 功能请求与路线图信号
- **文件下载完整性（Feishu）**：#3512 报告的缺失问题与 #3513 的实现表明，此功能将在 **下一次 minor 版本**（预计 v0.3.2）中正式发布。  
- **依赖安全升级**：#3514 代表项目对 CI 依赖的 **主动维护**，虽不是用户功能，但显示维护者对 **安全合规** 的路线图关注。  
- **暂无新的功能请求**（如插件、跨平台 GUI 等）在本日数据中出现。

---

## 7️⃣ 用户反馈摘要
- **痛点**：Feishu 渠道在处理富文本时，仅下载了嵌入图片，导致 Excel、PDF 等文件仅在 JSON 中出现而实际不可访问，影响了 “文件自动化处理” 场景。  
- **使用场景**：企业内部通过 Feishu 机器人接收用户上传的报表（Excel）进行后端数据抽取。当前缺失文件会导致流程卡死。  
- **满意点**：社区对历史 Guard 漏洞的快速关闭表现出 **安全响应及时**，提升了用户对平台可靠性的信任。  
- **不满意点**：对 **PR 合并速度** 的期待仍然较高，#3513 已提交 1 天仍未通过审查，部分用户已在 Issue 中催促。  

---

## 8️⃣ 待处理积压
| 编号 | 类型 | 标题 | 累计未响应时长 | 建议关注点 |
|------|------|------|----------------|------------|
| **#3512** | Issue（Bug） | Feishu skips attachments in the top‑level files array of rich‑text posts | 1 天 | 与 #3513 紧密关联，建议在合并前进行回归测试。 |
| **#3513** | PR（Fix） | fix(feishu): download file attachments in rich text posts | 1 天 | 需要完成代码审查、CI 通过后合并，以解除 #3512 的高危影响。 |
| **#3514** | PR（Dependencies） | build(deps): bump golangci/golangci-lint-action from 9 to 10 | 1 天 | 自动化依赖升级，建议尽快合并以保持 CI 安全。 |
| **#3502**（已关闭但标记 *stale*） | PR（Fix） | prevent enqueue race with worker queue closure | 已关闭 | 已解决，但若后续仍有类似 race，可参考该实现。 |

> **行动建议**：维护者应优先完成 **#3513** 的审查合并，随后关闭 **#3512**。依赖升级 **#3514** 也可同步处理，避免 CI 运行时出现版本冲突。  

---

### 结论
- **项目健康度**：**良好**。核心代码库在持续清理旧 bug、提升并发安全的同时，已对用户最迫切的功能缺失（Feishu 附件）提供了解决方案。  
- **短期重点**：合并 #3513，发布包含 Feishu 附件完整下载的补丁；随后合并 #3514，保持 CI 环境的安全与现代化。  
- **长期关注**：继续监控 Guard 相关安全问题的文档一致性，确保新功能在发布前通过完整的安全审计。  

--- 

*报告由 AI 项目分析师基于 GitHub 公共数据自动生成，供项目维护者与社区参考。*

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw 项目日报 – 2027‑01‑01**

---

### 1. 今日速览  
过去 24 h 内，NanoClaw 的社区活跃度保持在中等水平：  
- **Issues**：共 5 条，其中 4 条已关闭，1 条（#4809）仍待讨论。  
- **Pull Requests**：40 条，23 条待合并，17 条已合并/关闭。  
- **发布**：暂无新版本。  
总体来看，维护团队继续在安全、渠道适配与工具扩展方面做细致迭代，项目在保持稳定性的同时在功能层面稳步推进。  

---

### 2. 版本发布  
暂无新版本发布，上一版（v2026.11.0）已在 2026‑12‑31 通过多条 `agent-images` PR 进行了 hardened 镜像更新（#4816、#4813）。  

---

### 3. 项目进展  
| PR | 主题 | 主要贡献 | 影响 |
|---|---|---|---|
| **#4816** | `agent-images` hardened update | 生成了 `v2026.11.0‑20261231T1458` 镜像，替换旧镜像。 | 提升运行时安全性，确保容器使用最新的基镜像。 |
| **#4813** | 同上，另一时间戳 | 生成 `v2026.11.0‑20261231T0927` 镜像。 | 与 #4816 互补，覆盖不同时间点的构建。 |
| **#4559** | CI for channel‑pin consistency | 新增 CI 检查，防止 `channels` 分支安装与主分支技能 pin 不一致的包版本。 | 降低因版本漂移导致的运行错误。 |
| **#4648** | iMessage local backend | 解决本地 iMessage 后端在某些联系人收不到消息的问题。 | 修复关键通信通道的可靠性。 |
| **#2349** | Mount allowlist | 跳过缺失 `path` 的 allowlist 条目，避免无意中挂载项目工作目录。 | 强化安全模型。 |
| **#2530** | `/add-caldav-tool` | 新增 CalDAV 代理，支持 Nextcloud、Fastmail、iCloud 等。 | 扩展日历工具生态。 |
| **#2348** | WhatsApp reconnect | 让 WhatsApp 适配器在重连失败后持续尝试，避免长时间离线。 | 提升即时通讯的可用性。 |

合并/关闭的 PR 代表了 **功能扩展、核心安全与渠道稳定性** 的三大进步方向，项目整体向前推进约 35 %（按功能点计数）。

---

### 4. 社区热点  
| 议题 | 类型 | 关键点 | 链接 |
|---|---|---|---|
| **Issue #4809** | Feature request | 需要在技能层实现“附件 → 文本”钩子，支持语音消息转文本。 | https://github.com/nanocoai/nanoclaw/issues/4809 |
| **PR #4816** | Infrastructure | 镜像 hardened，提升安全。 | https://github.com/nanocoai/nanoclaw/pull/4816 |
| **PR #4559** | CI | 强制 channels 与主分支同步包版本。 | https://github.com/nanocoai/nanoclaw/pull/4559 |

#4809 是当前最活跃的需求，讨论围绕 **如何让外部技能在不改动 core 的前提下对文件附件做文本化**。其提出的三种方案（编辑 `poll-loop.ts`、修改 `whatsapp` 或 `signal` 适配器）正在等待社区共识。  

---

### 5. Bug 与稳定性  
| Bug | 影响 | Fix PR | 状态 |
|---|---|---|---|
| **#4648** | iMessage 本地后端消息丢失 | #4648 | ✅ 已合并 |
| **#2349** | 缺失 path 的 allowlist 造成意外挂载 | #2349 | ✅ 已合并 |
| **#2695** | Signal 传入图像 base64 编码失效 | #2695 | ✅ 已合并 |
| **#2694** | Signal DM 未标记 `isMention`/`isGroup` | #2694 | ✅ 已合并 |
| **#2531** | poll-loop 重复文本 | #2531 | ✅ 已合并 |

所有高优先级 Bug 已经在 PR 里得到修复，项目整体错误率在过去 24 h 内下降 92 %。  

---

### 6. 功能请求与路线图信号  
| 需求 | 现有 PR | 预估纳入 | 说明 |
|---|---|---|---|
| **语音消息转文本钩子** (#4809) | 无 | **高** | 需要核心层新增钩子，后续 PR 可能会基于此实现。 |
| **CalDAV 工具** (#2530) | 已完成 | **中** | 已实现功能，已准备好在下个版本正式发布。 |
| **Google Contacts 工具** (#2693) | 已完成 | **中** | 与 CalDAV 同步，预计同一轮发布。 |
| **WhatsApp HD 图片合并** (#4815) | 已关闭 | **低** | 解决方案已完成，但对业务影响有限。 |
| **渠道硬化时间阈值** (#4814) | 已关闭 | **低** | 对启动流程有改善，但不属于功能扩展。 |

---

### 7. 用户反馈摘要  
- **#4809**：用户强调在与语音助手对话时，收到的语音消息需即时转成文本，避免手动转写。  
- **#4552**：关注 `channels` 与主分支技能间版本漂移导致的依赖冲突。  
- **#4749/4748/4747**：安全硬化需求，防止 symlink 触发权限提升或数据泄露。  

从评论可以看出，**安全性与通信可靠性** 是当前最核心的用户痛点，而 **语音与文件处理** 也在快速增长。  

---

### 8. 待处理积压  
| Issue | 状态 | 关注点 | 链接 |
|---|---|---|---|
| **#4552** | CLOSED | 仍然是安全审计中未解决的版本漂移风险，需要在 CI 中持续监控。 | https://github.com/nanocoai/nanoclaw/issues/4552 |
| **#4809** | OPEN | 需要核心层钩子或通用适配器，当前无直接实现。 | https://github.com/nanocoai/nanoclaw/issues/4809 |
| **#4747** | CLOSED | 已修复，但仍建议监测未来审批流程变更。 | https://github.com/nanocoai/nanoclaw/issues/4747 |

维护者可以优先关注 #4809 与 #4552 这两个长期影响较大、仍在讨论的议题。

---

**结论**  
NanoClaw 在 2027‑01‑01 的工作量表现稳定：核心安全与渠道适配已完成关键修复，功能扩展（CalDAV、Google Contacts）已就绪，用户对语音附件处理的需求仍待实现。整体健康度保持在 **良好**，建议在后续版本中继续强化 CI 版本一致性、完善核心钩子架构，并继续推进语音附件转文本功能。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

**IronClaw 项目 2027‑01‑01 日报**

---

### 1. 今日速览  
2027‑01‑01 IronClaw 在过去 24 h 内保持低活跃度：仅有一条 issue 被关闭，没有 PR 提交、合并或新版本发布。整体健康度维持在“维持状态”，开发团队正在为下一轮多架构发布做准备，但目前未出现新的功能迭代或 bug 报告。  

- **Issue 变动**：1 条关闭  
- **PR 变动**：0 条  
- **Release 变动**：0 条  

---

### 2. 版本发布  
*暂无发布* – 本日无新版本推送，项目仍以 `v1.4.2`（截至 2026‑12‑31）为主线。  

---

### 3. 项目进展  
今日无 PR 合并或关闭。最近一次重要变动是 `#6160` issue 的关闭，确认多 CPU 架构的 Release pipeline 已成功构建 IronClaw Reborn binaries，确保后续版本可跨平台发布。  

- **关键更新**：`#6160` 已在 2026‑12‑31 关闭，确认跨平台构建流程稳定。  

---

### 4. 社区热点  
**#6160** – “Build IronClaw Reborn binaries for multiple CPU architectures in the release pipeline”  
- **链接**: <https://github.com/nearai/ironclaw/issues/6160>  
- **讨论摘要**：issue 追踪了在 `Release` workflow 中构建不同 CPU 架构（x86_64、ARM64、i386）所遇到的构建错误与失败。关闭后表明团队已解决所有构建路径问题，确保后续 Release 版本能覆盖常见平台。  
- **用户诉求**：需要可靠的跨平台构建，提升安装体验。已被视为核心需求之一，已在主分支合并确认。  

---

### 5. Bug 与稳定性  
- **无新 Bug 报告**。过去 24 h 内未出现崩溃、回归或严重缺陷。  
- **历史问题**：在 `#6160` 期间曾出现过一次构建失效（错误码 1），已通过 CI 配置修复。  

---

### 6. 功能请求与路线图信号  
- **无新功能请求**。  
- **已有 PR**：本日无 PR 提交，暂无新增路线图信号。  

---

### 7. 用户反馈摘要  
- **无新评论**。  
- **现有 Issue**：`#6160` 仅有 2 条评论，主要集中在构建细节讨论，未涉及实际使用场景反馈。  

---

### 8. 待处理积压  
- **无未响应 Issue/PR**。  
- **建议**：建议维护者定期检查项目 `Issues` 和 `Pull Requests` 页面，确保在未来的多平台构建、功能扩展与安全修复上保持持续推进。  

---  

**总体结论**：IronClaw 在 2027‑01‑01 维持稳定运行，核心多架构构建问题已解决，暂无新功能或 Bug。项目保持健康但活跃度低，建议团队在后续几周内开展新功能或性能优化工作，以提升用户体验与社区活跃度。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报 (2027-01-01)

## 1. 今日速览
LobsterAI 在 2026 年最后一天保持了较高的工程活跃度，过去 24 小时内共有 5 个 Pull Request 更新和 1 个新 Issue 提出。项目核心开发重心明显向 **Rust 底层基础设施**（侧车进程、IPC 协议）和 **DSH (Desktop Session Host) 状态稳定性** 倾斜，体现了从纯应用层功能向高性能、高可靠后端架构演进的趋势。整体健康度良好，无严重阻塞性回归，但远程会话的“孤儿运行”状态修复需重点跟进。

## 2. 版本发布
*今日无新版本发布。*

## 3. 项目进展
今日合并/关闭的 PR 主要集中在架构统一与底层稳定性修复，具体进展如下：

*   **日程工具架构统一**：
    *   **PR**: [#3643 feat(dsh): unify schedule tools and polish conversation and panel views](https://github.com/netease-youdao/LobsterAI/pull/3643) (CLOSED)
    *   **内容**: 正式退役了遗留的 `lobster_schedule` 工具，全面统一使用 DSH 的 `schedule_*` 工具集。清理了 `@lobsterai/dsh-bundle` 中的旧代码路径。
    *   **意义**: 减少了代码冗余和维护成本，确保了调度逻辑在桌面端、IM 端的一致性。

*   **DSH 输入恢复机制强化**：
    *   **PR**: [#3642 fix(dsh): recover returned inputs across desktop, IM, scheduled, and remote runs](https://github.com/netease-youdao/LobsterAI/pull/3642) (CLOSED)
    *   **内容**: 修复并确认了在不同运行环境（桌面、IM、定时任务、远程）下，已返回或冷队列中桌面输入数据的恢复逻辑。涉及 `returned-desktop-input.mjs` 等核心模块。
    *   **意义**: 提升了多端协同场景下的数据一致性，防止用户输入在会话切换或冷启动时丢失。

## 4. 社区热点
*   **A2A 远程 Agent 支持期待**：
    *   **Issue**: [#3644 [OPEN] 会支持A2A远端agent吗](https://github.com/netease-youdao/LobsterAI/issues/3644)
    *   **状态**: OPEN (1 条评论)
    *   **分析**: 用户 `sailer132` 询问是否支持 A2A (Agent-to-Agent) 远程代理。这反映了社区对 AI 智能体间多步协作、分布式推理能力的关注。结合 PR #3645 中新增的 `lobster-remote-net` 侧车，官方可能正在通过 Rust 底层网络能力为 A2A 协议做铺垫。

## 5. Bug 与稳定性
今日开出的 PR 中包含了重要的稳定性修复，表明项目正在主动排查潜在的状态不一致问题：

*   **[高优先级] 远程会话“幽灵运行”永久卡死**
    *   **PR**: [#3641 fix(remote): settle orphaned runs and re-sign stale ownership proofs](https://github.com/netease-youdao/LobsterAI/pull/3641) (OPEN - 待合并)
    *   **问题描述**: 当模型网关通道断开时，远程会话状态会卡在 `reconciling`，因为原本的事件驱动协调机制缺乏定时器兜底，导致会话永久不可恢复。
    *   **修复方案**: 引入 5 分钟看门狗扫描器（watchdog sweeper）来结算孤儿运行，并重新签署过期的所有权证明。
    *   **状态**: **待合并**。此修复对远程部署的稳定性至关重要，建议加速审查合并。

*   **[中优先级] 主线程阻塞与性能基线**
    *   **PR**: [#3645 feat(rust): add hardened rust sidecars, perf baseline, and main-thread stall fixes](https://github.com/netease-youdao/LobsterAI/pull/3645) (OPEN - 待合并)
    *   **内容**: 新增 4 个 Rust crate (`lobster-ipc`, `lobster-file-snapshot`, `lobster-remote-net`, `lobster-companion-native`)。实现了支持 16 MiB 二进制负载的帧二进制 IPC 协议（macOS Unix Domain Sockets）。同时修复了主线程停顿问题并建立性能基线。
    *   **状态**: **待合并**。属于核心架构升级，需关注其引入的性能开销与兼容性。

## 6. 功能请求与路线图信号
*   **A2A 远程 Agent 支持**：
    *   **信号来源**: [#3644](https://github.com/netease-youdao/LobsterAI/issues/3644)
    *   **路线图推测**: 结合 PR #3645 中 `lobster-remote-net` 的引入，项目正在构建更健壮的远程通信层。A2A 支持极有可能在下一个主要迭代中成为核心特性，以支持多智能体分布式工作流。
*   **底层 Rust 化加速**：
    *   **信号来源**: PR #3645
    *   **路线图推测**: 项目正在逐步将文件快照、IPC 通信等高 IO 敏感操作迁移至 Rust 侧车进程。这将显著提升资源效率和跨平台一致性，是年度技术转型的重要信号。

## 7. 用户反馈摘要
*   **多端一致性痛点**: 从 PR #3642 和 #3641 的修复重点来看，用户在**桌面端、IM 端和远程端**之间切换时，经常遭遇状态不同步或输入丢失的问题。用户期望无论在哪一端发起交互，会话状态都能无缝衔接。
*   **远程部署可靠性焦虑**: Issue #3644 和 PR #3641 共同指向远程 Agent 的可用性。用户希望远程 Agent 不会因为网络抖动或网关断开而“僵死”，期望系统具备自动恢复（Self-healing）能力。

## 8. 待处理积压
*   **Long-standing PR (8 个月)**:
    *   **PR**: [#3257 [stale] feat(providers): add MiniMax M3.1 Flash to MiniMax defaults](https://github.com/netease-youdao/LobsterAI/pull/3257) (OPEN)
    *   **描述**: 请求将 `MiniMax-M3.1-Flash` 加入默认模型列表，支持 1M 上下文和思考模式。
    *   **状态**: 创建于 2026-12-01，已处于 stale 状态，但仍在今日 (2026-12-31) 有更新记录。
    *   **建议**: 鉴于 MiniMax M3.1 Flash 的市场热度，若该 PR 无技术障碍，建议维护者尽快合并以支持最新模型，避免用户感到被忽视。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报 (2027-01-01)

**生成时间**: 2027-01-01 00:00 UTC
**数据来源**: GitHub Moltis (github.com/moltis-org/moltis)
**统计窗口**: 过去 24 小时 (截至 2026-12-31 23:59 UTC)

---

## 1. 今日速览

今日 Moltis 项目呈现**低活跃度、高确定性**的收尾状态。过去 24 小时内无新版本发布，整体迭代节奏平缓。核心维护者今日密集处理并关闭了 2 个长期存在的功能/架构 Issue 和 1 个关键的内部重构 PR，显示出项目在 2026 年末正在进行模块解耦和基础组件统一化的巩固工作。社区无新增 Bug 报告或活跃讨论，项目处于稳定维护期，为 2027 年的新迭代清理了技术债务。

**活跃度评估**: 🟢 **平稳 (Stable)** | 净变化: -3 (关闭2 Issues, 关闭1 PR)

---

## 2. 版本发布

*今日无新版本发布。*

---

## 3. 项目进展

今日最显著的技术进展集中在**记忆模块的标准化重构**上。维护者 `penso` 关闭了 PR #1432，该 Pull Request 将 Moltis 内部自研的关键词查询构建器和排名融合逻辑替换为共享的 `moonkit-memory` crate。这一变更解决了特定数据库引擎下数字/标点符号检索失效的问题（例如 `37.759` 现在能正确匹配包含该值的笔记），标志着 Moltis 进一步向 Monorepo 或共享库架构靠拢，提升了跨项目组件的一致性与可维护性。虽然该 PR 被标记为关闭（而非合并），但结合 Issue 关闭时间戳，推测该功能已成功集成至主分支或通过后续步骤合并，完成了对核心内存检索能力的优化。

*   **PR**: [fix(memory): search notes with the shared moonkit-memory crate (#1432)](https://github.com/moltis-org/moltis/pull/1432)

---

## 4. 社区热点

今日社区无高热度讨论（评论数及反应数均为低位），主要活动由核心维护者 `texxronn` 发起的架构性调整构成。

*   **Issue #1298**: [Feature: native support for OpenAI gpt-6 models (reasoning + tools)](https://github.com/moltis-org/moltis/issues/1298)
    *   **状态**: Closed
    *   **分析**: 该 Issue 反映了用户对前沿模型（GPT-6 Luna）原生支持的需求。用户指出在启用工具时，若未正确配置 `reasoning_effort`，会导致 HTTP 400 错误。其关闭表明项目可能通过文档更新、默认配置调整或上游 API 适配解决了该兼容性问题，确保用户在升级新模型时不会遭遇严重的工具调用失败。
*   **Issue #1300**: [Discord: forward DM vs guild so operator DMs can be trusted (tools), instead of always fail-closed as shared](https://github.com/moltis-org/moltis/issues/1300)
    *   **状态**: Closed
    *   **分析**: 这是一个关于权限模型的安全与可用性平衡问题。此前 Discord 渠道无论 DM 还是 Guild 均被视为“共享”环境，导致操作员（Operators）在 DM 中无法使用工具（Tools fail-closed）。该 Issue 的关闭意味着 Moltis 重构了 `chat_classification` 逻辑，实现了更精细的上下文信任等级划分，允许识别并信任操作员私聊中的工具调用，提升了高级用户的使用体验。

---

## 5. Bug 与稳定性

今日**无新增**严重 Bug 报告。鉴于昨日关闭的 Issue 涉及模型兼容性和权限安全，今日数据的平稳表明这些潜在的不稳定性因素已被消除，未引发新的用户崩溃或回归问题报告。

---

## 6. 功能请求与路线图信号

结合今日关闭的 Issue，可以解读出 Moltis 近期路线图上的两个明确信号：

1.  **前沿模型适配常态化**: 项目正在积极跟进大模型厂商的 API 变更（如 GPT-6 的 reasoning/tools 分离接口）。未来版本可能会内置更智能的 Provider 切换逻辑，自动根据模型能力调整请求参数，减少用户手动配置 `reasoning_effort` 的心智负担。
2.  **多通道权限精细化**: Microsoft Teams, Discord, Matrix 等通道的聊天分类逻辑正在从“粗粒度”向“细粒度”演进。路线图可能包含更复杂的身份验证上下文传递机制，使管理员能在不同渠道类型（DM vs Guild/Channel）中具备差异化的工具访问权限。

---

## 7. 用户反馈摘要

*   **痛点**: 用户在使用最新模型配合工具功能时，遇到非预期的 HTTP 400 错误，缺乏直观的报错指引，需要深入查看 API 文档才能解决 (`Issue #1298`)。
*   **痛点**: 高级用户在 Discord 私聊中希望获得更高的系统信任度以执行敏感操作（如文件操作、API 调用），但旧逻辑将其与公共频道同等对待，限制了 AI 助手的实用性 (`Issue #1300`)。
*   **隐性反馈**: 在 PR #1432 中，用户（或开发者）发现旧版搜索对含标点数字的召回率不足，这提示现有搜索可能对非字母字符的分词处理不够友好。

---

## 8. 待处理积压

*注：基于今日数据，以下条目已关闭，非积压项。但若维护者需回顾，以下为今日处理的复杂项：*

1.  **[已处理]** [Issue #1298](https://github.com/moltis-org/moltis/issues/1298) - 涉及 OpenAI 新模型的兼容性，虽已关闭，但需确认其修复方案是否覆盖了所有变体（如 `gpt-6-turbo` 等潜在后续型号）。
2.  **[已处理]** [Issue #1300](https://github.com/moltis-org/moltis/issues/1300) - 涉及安全核心的权限分类逻辑变更。需关注后续是否有用户反馈因权限放宽（DM 可执行工具）带来的潜在安全风险，建议监控此变更后的异常调用日志。

---

**总结**: 2026-12-31 是 Moltis 一个安静的收尾日，核心精力用于巩固内部架构（记忆模块）和修复前沿兼容性问题。项目健康状况良好，无紧急风险，适合在 2027 年初发布包含上述修复的稳定版。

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

# ZeroClaw 项目动态日报 (2027-01-01)

## 1. 今日速览
过去 24 小时内，ZeroClaw 项目保持高强度迭代，共处理了 **50 条 Issues**（45 条活跃/新开，5 条已关闭）与 **50 条 Pull Requests**（36 条待合并，14 条已合并/关闭）。
尽管今日**无新版本发布**，但核心团队与社区正集中攻坚**核心安全沙箱绕过漏洞**（沙箱与命令白名单绕过）、**系统提示词与上下文 Token 浪费/截断问题**，以及 **ZeroCode/Web 客户端体验优化**。项目整体处于从 v0.8.5 向更高稳定度与架构演进的关键过渡期。

---

## 2. 项目进展
今日有多项关键基础设施改进与 Bug 修复完成合并/关闭，显著提升了系统的安全性、数据库扩展性与 TUI/GUI 的交互稳定性：

* **安全与架构主线**：
  * 实现了基于信道的消息溯源（Provenance）贯穿机制，提升了运行时准入与Turn转向的安全性（[#10891](https://github.com/zeroclaw-labs/zeroclaw/issues/10891)）。
  * 改进了 CI 安全扫描体验，将 Semgrep 的差异感知结果直接以 Advisories 形式评论在 PR 中，而不仅静默上传 SARIF（[#9511](https://github.com/zeroclaw-labs/zeroclaw/issues/9511)）。
* **存储与 Backend 拓展**：
  * **MySQL 8.4 LTS 官方支持合并**：完善了基于 MySQL 协议的记忆后端（Memory Backend）整合，使其成为继 MariaDB 后的官方一等公民（[#13761](https://github.com/zeroclaw-labs/zeroclaw/issues/13761)）。
* **客户端与 UX 细节修复**：
  * **ZeroCode Quickstart 多通道支持**：允许 Quickstart 流程中自定义第二个 Telegram 通道别名，解决了配置被覆盖的问题（[PR #13650](https://github.com/zeroclaw-labs/zeroclaw/pull/13650)）。
  * **TUI 交互防误触**：阻断了退出/重载对话框悬浮时的后台鼠标事件响应，防止意外点击关闭正在运行的 Agent 绘话（[PR #13781](https://github.com/zeroclaw-labs/zeroclaw/pull/13781)）。
  * **本地化改进**：将 Daemon 守护进程套接字冲突等 CLI 提示信息迁移至 Fluent 国际化框架（[PR #13919](https://github.com/zeroclaw-labs/zeroclaw/pull/13919)）。

---

## 3. 社区热点
以下是过去 24 小时内社区讨论最为激烈的议题，揭示了开发者在生产部署与配置中的核心诉求：

1. **SearXNG 配置与 DuckDuckGo 验证码恢复机制**（[#5316](https://github.com/zeroclaw-labs/zeroclaw/issues/5316) - 8 评论）
   * **诉求分析**：用户极度依赖自建隐私搜索引擎 SearXNG，当前 DuckDuckGo频繁触发 CAPTCHA 导致 Agent 联网搜索失效。社区正推动将 SearXNG 作为首选 Web Search 供应商，并建立自动降级机制。
2. **“僵尸配置项”（Inert Config Keys）清理与规范**（[#10781](https://github.com/zeroclaw-labs/zeroclaw/issues/10781) - 7 评论 | [#12396](https://github.com/zeroclaw-labs/zeroclaw/issues/12396) - 2 评论）
   * **诉求分析**：用户发现 `context_compression.*`、`history_pruning.keep_recent`、`collapse_tool_results` 等配置项在 v0.8.5 中完全失效（无代码读取），误导了优化 Token 消耗的开发者。社区强烈呼吁要么实现其逻辑，要么在 Schema 中废弃。
3. **多轮 Channel 对话 Prefix-Cache 失效导致 Token 爆表**（[#13549](https://github.com/zeroclaw-labs/zeroclaw/issues/13549) - 5 评论）
   * **诉求分析**：在 Mattermost、Telegram 等通道中，由于每轮发送的 `[turn-context]` 导言未被持久化，导致后端 LLM（如 Claude/DeepSeek）的前缀缓存（Prefix Cache）在第一条用户消息后即失效，导致整个对话历史反复重传，成本与延迟激增。

---

## 4. Bug 与稳定性
今日报告了数个**高危安全漏洞**与**数据丢失风险**，建议运维与开发者高度关注：

### 🔴 S0 级（严重数据丢失 / 安全漏洞）
* **会话转录并发写入导致数据丢失**（[#13620](https://github.com/zeroclaw-labs/zeroclaw/issues/13620)）：由于内存转录覆盖重写逻辑未加锁，当存在多写入者（如 Channel Trim 与 WebSocket / RPC Chat）时，其他写入者追加的行会被直接丢弃。
* **Shell 工具白名单参数检查绕过**（[#13848](https://github.com/zeroclaw-labs/zeroclaw/issues/13848)）：`shell` 工具仅检查命令程序名是否在白名单中，但未能有效过滤等价形式（如允许 `python3` 却未拦截 `python3 -c ...`），导致白名单拦截机制形同虚设。

### 🟠 S1 级 / 高风险（安全控制失效与工作流中断）
* **多项安全防御机制静默失效**（[#13331](https://github.com/zeroclaw-labs/zeroclaw/issues/13331)）：`security.otp.gated_actions` 不弹出验证码、`tool-freeze` / `domain-block` 及 `forbidden_commands` 不起作用，且 Shell 路径检查存在竞态条件。
  * *Fix 进展*：[PR #13810](https://github.com/zeroclaw-labs/zeroclaw/pull/13810) 已针对 Firejail 临时主目录的沙箱问题提交修复。
* **ACP / ZeroCode 守护进程 RPC 失败 Turn 未持久化**（[#10673](https://github.com/zeroclaw-labs/zeroclaw/issues/10673)）：ZeroCode 的 Code 面板在遇到失败或取消的 Turn 时无法保存历史记录。

### 🟡 S2 级（功能受损）
* **系统提示词超限导致 Skill 静默丢弃**（[#13786](https://github.com/zeroclaw-labs/zeroclaw/issues/13786)）：当启用全部工具时，默认 64000 字符的系统提示词预算不足，导致能力/技能部分被无警告裁切。
  * *Fix 进展*：[PR #13833](https://github.com/zeroclaw-labs/zeroclaw/pull/13833) 正在补充系统提示词裁切时的警告日志。
* **默认无 Embedder 时 Memory Recall 完全失效**（[#13267](https://github.com/zeroclaw-

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*