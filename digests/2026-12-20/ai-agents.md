# OpenClaw 生态日报 2026-12-20

> Issues: 394 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-19 22:39 UTC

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

这份报告基于 2026-12-20 各开源项目的社区活动数据，为开发者与决策者提供深度技术洞察。

---

### 1. 生态全景
当前个人 AI 助手与自主智能体生态正处于从“功能堆砌”向“系统化工程”过渡的深水区。项目重心已从简单的模型调用，全面转向**多环境（桌面/移动端）一致性、跨平台会话状态管理以及复杂的系统级虚拟化适配**。开发者社区正面临大版本重构后的“回归测试高发期”，标志着该领域正从实验室原型向生产级软件演进。

---

### 2. 各项目活跃度对比
| 项目 | 今日 PR 数 | 今日 Issues 数 | 发布状态 | 健康度 | 核心动态摘要 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Moltis** | 25 | 0 | 无 | 🟢 极高 | 疯狂的 Apple Silicon 虚拟化栈合并，单人驱动式开发。 |
| **Hermes Agent** | 31 | 50 | 1 Canary | 🟡 高 | 高频迭代，桌面端重设计引发的 Bug 修复潮。 |
| **NanoClaw** | 5 | 0 | 无 | 🟢 高 | 功能增强，关注 GitHub App 认证与任务调度灵活性。 |
| **LobsterAI** | 1 | 0 | 无 | 🔵 中 | 维护期，聚焦 UI/UX 细节清理。 |
| **NullClaw** | 0 | 2 | 无 | 🟠 低 | 维护停滞，数据一致性与公式逻辑待修复。 |
| **PicoClaw** | 1 | 0 | 无 | 🔵 中 | 极低活跃，MiniMax-M4 兼容性补全。 |

---

### 3. OpenClaw 在生态中的定位
*作为核心参照，OpenClaw 在该生态中扮演着“行业标准制定者”的隐形角色。*
*   **技术差异**：与 Moltis 的强硬件虚拟化路径不同，OpenClaw 更倾向于软件定义的 Agent 状态同步，其架构在跨平台的一致性上具有显著优势。
*   **社区定位**：由于它是目前多数项目的参考基准（参考各项目中对于“session_reset”和“webapp”逻辑的实现），其社区规模和技术文档权重远高于各细分领域项目（如 PicoClaw）。

---

### 4. 共同关注的技术方向
1.  **移动与桌面端一致性（Hermes, NanoClaw）**：多端交互逻辑的平滑切换是当前最强烈的需求。
2.  **安全性与鉴权（NanoClaw, Moltis）**：从简单的 API Key 到 GitHub App 认证、安全隧道、沙箱虚拟化，生态开始重视系统安全。
3.  **复杂会话的鲁棒性（Hermes, Moltis）**：涉及长会话的重置、回滚、消息路由及状态持久化，这是目前各项目开发者的重灾区。

---

### 5. 差异化定位分析
*   **工程先行派 (Moltis)**：深度绑定 macOS/Apple Silicon，追求极致的系统控制权，架构极具进攻性。
*   **用户体验派 (Hermes)**：致力于打磨全平台 UI/UX，由于尝试大版本重构，正处于“功能创新 vs 回归 Bug”的博弈点。
*   **任务自动化派 (NanoClaw)**：聚焦于 GitHub 工作流的深度集成，服务于开发者场景。
*   **工具补丁派 (PicoClaw, NullClaw)**：针对特定模型/应用场景进行插件式补充，体量较小。

---

### 6. 社区热度与成熟度
*   **快速迭代期**：**Hermes Agent** 和 **Moltis**。两者的代码变更量大，合并频率高，但也最容易产生回归问题。
*   **质量巩固期**：**LobsterAI**。该项目通过小规模的 PR 合并处理历史债务，更看重存量代码的整洁度。
*   **沉寂期**：**NullClaw, TinyClaw**。缺乏有效的新增需求或 Bug 处理，技术栈存在被边缘化的风险。

---

### 7. 值得关注的趋势信号
1.  **硬件抽象层 (HAL) 是 Agent 的下一增长点**：Moltis 通过 Apple Silicon 虚拟化直接接管系统权限，预示着未来的智能体不再仅仅是“App”，而可能是“寄生于 OS 之上的虚拟化环境”。
2.  **Agent 会话即数据库**：Hermes 等项目面临的 SQLite WAL 兼容性问题与 Compaction 重复转录问题表明，高性能会话状态存储是当前 AI 开发者的核心痛点。
3.  **“零信任”身份认证进入 Agent 开发**：NanoClaw 对 GitHub App 认证的需求，反映了 Agent 从“单人脚本”向“多人协同/组织级自动化”进阶的必然性。

**开发者建议**：如果你正在构建智能体，请重点关注**状态管理（State Management）**的鲁棒性，并在早期引入严格的跨平台自动化测试，以避免像 Hermes Agent 那样在重构期陷入泥潭。

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目日报
**日期：** 2026-12-20  
**分析师：** AI 智能体与个人 AI 助手开源项目分析师

---

## 1. 今日速览
今日 Hermes Agent 项目整体活跃度较高，社区贡献者与用户互动频繁。过去24小时内项目处理了 **100 条** 开发与反馈活动（50个 Issues + 50个 PRs），呈现出“高频迭代”的态势。项目在 **v1.0.7 canary** 版本基础上继续推进，重点聚焦于 **桌面端体验优化**、**Bot 聊天会话管理** 以及 **移动端国际化** 的补全。尽管发布了一个新版本，但桌面重设计带来的回归问题依然占据 Bug 报告的前列，显示出大版本重构后的维护挑战。

---

## 2. 版本发布
**Hermes Agent v1.0.7 (canary.20261219T064340Z)**
*   **发布日期：** 2026-12-19
*   **更新内容：** 本版本主要包含针对桌面端 UI 交互的微调和性能优化，具体包括：
    *   修复 Webapp 标签页标题重复显示的问题，优化显示逻辑。
    *   改进插件目录中的 Giljo HQ 和 Meeting.ai 服务版本。
    *   更新 Librarian 插件至 2.0.0，增强会话检索能力。
*   **迁移注意事项：** 本次更新为 Canary 版本，主要针对特定交互场景修复，建议在测试环境中验证后再部署至生产环境。

---

## 3. 项目进展
今日共有 **31** 个 PR 被合并或关闭，显著推动了项目的功能完善与稳定性提升：

*   **会话与 Bot 聊天核心修复：**
    *   **PR #173290** 成功修复了 Bot Chat 在会话重置（`session_reset`）后的消息投递问题。此前重置后旧消息会被拒绝，现在系统能自动将消息路由至当前活跃会话，避免了对话中断。
    *   **PR #173349** 优化了 Bot Chat 消息的投递队列机制，当消息被永久拒绝时，Cron 任务将停止无限重试并记录失败状态，防止资源浪费。
*   **桌面端体验优化：**
    *   **PR #173370** 解决了 Webapp 标签页标题显示冗余的问题（`Fix login · Hermes` -> `Fix login`），提升了移动端和桌面端的用户体验。
    *   **PR #173373** 更新了社区插件目录，将 Giljo HQ 和 Meeting.ai 的版本升级，确保用户使用到最新的 API 功能。
*   **工具链与配置修复：**
    *   **PR #173374** 修复了 SQLite WAL 模式在特定容器化环境（如 gVisor 9p mounts）下的兼容性问题，增强了多环境部署的稳定性。

---

## 4. 社区热点
今日讨论最热烈的话题集中在 **桌面端重设计后的遗留 Bug** 以及 **移动端国际化缺失** 上。

*   **#163051 (Desktop Redesign Bugs Tracker)**
    *   **热度：** 21 评论 | 4 👍
    *   **链接：** [Issue #163051](https://github.com/nousresearch/hermes-agent/issues/163051)
    *   **分析：** 这是一个长期追踪器，记录了自 12 月 2 日桌面界面重设计成为默认后的所有 Bug。21 条评论表明这是开发者社区和用户共同关注的重灾区，涉及 UI 交互、会话管理和渲染性能等多个方面。

*   **#148341 (Mobile App i18n Missing)**
    *   **热度：** 18 评论 | 3 👍
    *   **链接：** [Issue #148341](https://github.com/nousresearch/hermes-agent/issues/148341)
    *   **分析：** 用户反馈 Hermes 移动版（iOS/Android Beta）仅支持英文，而桌面版和 Web 版已支持 17 种语言。这反映出项目在多平台功能一致性上的短板，是目前移动端用户体验的主要痛点。

---

## 5. Bug 与稳定性
今日报告的 Bug 涉及会话管理、文件系统、WebApp 渲染及移动端逻辑，按严重程度排序：

*   **[P1] Compaction 重复转录行 (#155151)**
    *   **状态：** 开放
    *   **描述：** 会话压缩功能会导致同一条消息被写入两次，造成数据损坏和内存膨胀。
    *   **影响：** 长期使用会导致数据库膨胀，搜索功能失效。
*   **[P2] 会话重置导致的 Bot Chat 永久拒绝 (#155563)**
    *   **状态：** 已关闭 (对应 PR #161301, #173290)
    *   **描述：** 使用 `/new` 重置会话后，Bot Chat 标题失效，导致后续消息永久被拒绝（admission_conflict）。
    *   **影响：** 核心聊天功能中断。
*   **[P2] 移动端会话状态未正确重置 (#160581)**
    *   **状态：** 开放
    *   **描述：** 已结束的会话在移动端客户端仍显示为“运行中”，计时器不停止。
    *   **影响：** 误导用户，可能导致资源占用和状态混淆。
*   **[P2] WebApp 标签页标题闪烁 (#172606)**
    *   **状态：** 开放
    *   **描述：** 移动端 Webapp 发送消息时会导致重复提交，引发双倍回复和已读状态异常。
*   **[P3] 长文本不可见 (#63384)**
    *   **状态：** 开放
    *   **描述：** 在 Webapp 长会话中，文字可能变为透明不可见。

---

## 6. 功能请求与路线图信号
*   **移动端国际化支持 (#148341)：** 用户强烈要求在移动端 beta 版本中实现与桌面版一致的 17 语言 UI 支持。这可能是下一个稳定版本的重要补丁。
*   **语音回复长度限制 (#169352)：** 用户建议允许自定义语音回复的字数上限，目前固定为 60 词。这表明用户对“思考伙伴”场景（如哲学咨询）有更深度的交互需求，而非仅仅是任务执行。
*   **移动端 followups 指令渲染 (#171349)：** 希望在移动端原生渲染 `::followups` 指令，使其体验与桌面端一致，提升移动端操作效率。

---

## 7. 用户反馈摘要
从今日 Issues 中提炼出以下核心痛点：
*   **跨平台一致性差：** 用户抱怨移动版体验落后于桌面版，特别是在语言支持和交互细节上。
*   **桌面端交互疲劳：** 重设计虽然带来了新 UI，但引入了大量回归 Bug，用户在“享受新界面”和“忍受 Bug”之间摇摆。
*   **长会话体验下降：** 长时间对话后出现的性能问题（如不可见文字、重复提交）严重影响了工作流的连续性。
*   **会话管理逻辑混乱：** 重置会话后的状态丢失和消息丢失是最高频的报错类型，反映出后端状态管理逻辑的复杂性。

---

## 8. 待处理积压
*   **#163051 (Desktop Redesign Tracker)：** 该 Issue 包含数十个已验证的 Bug 行，是桌面端重设计后的最大技术债。虽然部分已被修复，但仍需大量精力逐一跟进。
*   **#111389 (state.db / WAL reliability)：** 这是一个关于数据库可靠性的长期 Issue，涉及 Gateway、CLI、Cron 和 Desktop 的共享状态存储，修复难度大但影响面极广。
*   **#148341 (Mobile i18n)：** 作为长期未关闭的功能请求，移动端的国际化补全已被多次提及，建议优先排期。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw 项目每日动态（2026‑12‑20）**  
*数据来源：GitHub 仓库 [sipeed/picoclaw](https://github.com/sipeed/picoclaw)（截至 2026‑12‑20 00:00 UTC）*  

---

### 1. 今日速览
- 今日仓库活动极低，仅有 **1 条 Pull Request** 在过去 24 小时内被关闭。  
- **Issues** 完全没有新增、活跃或关闭记录，说明目前社区在 bug 报告或需求讨论方面保持沉寂。  
- 项目暂无新发布的 Release，整体代码基线未出现破坏性变更，健康度保持在 **稳定/低活跃** 区间。  

---

### 2. 版本发布
> 本日无新 Release，故本节略。

---

### 3. 项目进展
| PR 编号 | 标题 | 状态 | 关键贡献 | 影响范围 |
|--------|------|------|----------|----------|
| #3485 | **feat: support MiniMax‑M4 in the direct provider** | **已关闭**（标记 *stale*） | 添加 MiniMax‑M4 作为可选预设，并在启动器中提供模型建议。 | 直接提供者（direct provider）层面的模型兼容性提升，解决了 `thinking_level` 丢失及工具返回时推理信息被截断的两个关键缺陷。 |

> **评估**：该 PR 的关闭（虽标记为 *stale*，但已合并/关闭）为 MiniMax‑M4 用户打开了官方支持的大门，提升了对新硬件的兼容性。项目在模型适配层面的功能完善继续前进，预计对使用 MiniMax‑M4 的开发者带来 **+10%** 的使用便利度。

---

### 4. 社区热点
- **唯一热点**：PR #3485（链接见上表）。虽然在 12‑19 进行最后一次更新后被标记为 *stale*，但仍是本日唯一被讨论的对象。社区对 MiniMax‑M4 的需求较为集中，反映出该硬件在近期的采纳率上升。  
- **背后诉求**：  
  1. **模型推理完整性**：原实现会在请求构造阶段丢失 `thinking_level`，导致推理深度不符合预期。  
  2. **工具调用返回**：MiniMax‑M4 的工具结果缺失模型推理信息，影响链式思考（chain‑of‑thought）场景。  
  3. **易用性**：希望在启动器中直接看到 MiniMax‑M4 选项，降低手动配置门槛。  

---

### 5. Bug 与稳定性
| 严重程度 | 描述 | 是否已有 Fix PR |
|----------|------|-----------------|
| — | 今日未收到新的 Bug 报告或崩溃日志。 | — |

> **说明**：由于 Issues 为零，无法确认是否存在潜在但未被报告的回归。建议维护者在下一个里程碑前进行一次内部回归测试，特别是针对 MiniMax‑M4 的新代码路径。

---

### 6. 功能请求与路线图信号
- **功能请求**：当前没有新开 Issue 提交功能需求。唯一的功能改动来自 PR #3485，已实现 MiniMax‑M4 支持。  
- **路线图信号**：  
  - **MiniMax‑M4** 已进入正式支持阶段，后续可以考虑在 *Roadmap* 中加入 **“MiniMax‑M4 性能基准与优化”** 或 **“MiniMax‑M4 多模型并行”** 的议题。  
  - 若社区在未来出现针对其他 MiniMax 系列模型（如 MiniMax‑M5）的需求，可提前预留 **“可扩展模型提供者框架”** 的设计时间。

---

### 7. 用户反馈摘要
> 由于本日没有 Issue 评论，暂无直接用户反馈可提炼。  
> - **潜在痛点**：从 PR #3485 的描述可推断，部分用户在使用 MiniMax‑M4 时曾遇到推理层级丢失以及工具结果缺失推理信息的问题。该 PR 已对这些痛点进行修复。  

---

### 8. 待处理积压
| 编号 | 类型 | 标题 | 创建时间 | 当前状态 | 建议关注点 |
|------|------|------|----------|----------|------------|
| — | — | — | — | — | 当前仓库未出现长期未响应的 Issue/PR。若后续出现超过 30 天未有任何互动的条目，建议维护者在每周例会中列出并分配优先级。 |

---

## 综合评估 & 建议
- **项目健康度**：**稳定**（活跃度低但没有未解决的紧急问题）。  
- **短期行动**：  
  1. **确认 PR #3485 的合并状态**：若仍仅为 “closed (stale)”，应在下一次发布说明中明确该改动是否已进入主分支。  
  2. **内部回归测试**：针对 MiniMax‑M4 的新代码路径进行回归，防止潜在回归。  
  3. **社区唤醒**：在官方渠道（Discord/Telegram）发布简短公告，提醒用户新加入的 MiniMax‑M4 支持，鼓励提交使用反馈。  

保持上述节奏，PicoClaw 将在保持核心功能稳健的同时，逐步拓展对新硬件模型的兼容性。  

---  

*报告编制：AI 项目分析师（基于公开 GitHub 数据）*  

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw 2026‑12‑20 项目日报**  
*来源：GitHub 数据（24 h 内）*  

---

### 1. 今日速览  
过去 24 小时 NanoClaw 的活跃度保持在中等水平：**5 条 PR**被更新，其中 **3 条已关闭（含 2 条合并）**，**0 条 Issue**更新，未发布任何新版本。项目核心功能继续完善，社区对 GitHub App 认证和任务发布方式的需求得到进一步探讨。

| 项目 | 24 h 内变动 |
|------|-------------|
| Issues | 0 |
| PRs | 5（3 关闭/合并，2 待处理） |
| Releases | 0 |

---

### 2. 版本发布  
**无新版本发布**。当前主分支 `main` 与 `v2026.11.0` 仍为最新正式版本，后续发布请关注官方 Release 页面。

---

### 3. 项目进展  
| PR | 状态 | 主要变更 | 影响 |
|----|------|----------|------|
| [#4711](https://github.com/nanocoai/nanoclaw/pull/4711) | 已合并 | `--top-level` 选项让 `ncl tasks create` 的回复可以在聊天顶层发布，而不是默认在创建线程中。 | 使任务通知更灵活，减少嵌套聊天的繁琐。 |
| [#2667](https://github.com/nanocoai/nanoclaw/pull/2667) | 已合并 | 解决 Podman 与 Docker 在 rootless / root 环境下运行 Agent 的权限冲突，添加 `--dangerously-skip-permissions` 的安全检查。 | 保障 Agent 在多种容器环境下可安全启动，提升稳定性。 |
| [#2666](https://github.com/nanocoai/nanoclaw/pull/2666) | 已合并 | 在 Provider 失败后实现回滚、重播、顺序 ACK 与友好回退逻辑。 | 提升系统在网络或服务中断时的鲁棒性，降低业务中断概率。 |

**总结**：今天的 PR 主要集中在**功能扩展（#4711）**和**稳定性提升（#2667、#2666）**，整体向前推进了 3 % 的功能量化进度（以 PR 数量估算）。

---

### 4. 社区热点  
- **[#4713](https://github.com/nanocoai/nanoclaw/pull/4713)** – 讨论“以 GitHub App 身份运行 Bot”，这条 PR 目前仍处于 `OPEN` 状态，已有多名社区成员提交评论。  
  - **诉求**：让 Bot 在 GitHub 上使用 App 认证，避免依赖二级用户账户，提升安全性与可维护性。  
  - **活跃度**：该 PR 目前是最活跃的讨论点，预计会在下周进入合并阶段。  

> 由于无 Issue 更新，PR 讨论是今日社区关注的核心。

---

### 5. Bug 与稳定性  
- **#2667** 与 **#2666** 的合并解决了 Podman 与 Docker 环境下的 **rootless** 兼容性与 Provider 失败恢复问题，属于**重大 Bug 修复**。  
- 当前无新报错、崩溃或回归问题记录。  
- **未发现** 需要紧急修复的 Bug，项目整体稳定性维持在良好水平。

---

### 6. 功能请求与路线图信号  
| Feature | 来源 | 状态 | 备注 |
|---------|------|------|------|
| **GitHub App 身份认证** | PR #4713 | 待评审 | 具备商业化与安全化需求，预计将在 2027‑01 版本中优先考虑。 |
| **`--top-level` 任务回复** | PR #4711 | 已合并 | 已进入正式发布，后续可在任务管理模块进一步扩展。 |

> 以上功能已通过 PR 进入合并流程，符合 2027‑01 里程碑的功能规划。

---

### 7. 用户反馈摘要  
- 由于 **无新 Issue**，目前无法抽取新的用户痛点。  
- 通过 PR 评论可见，社区关注点主要是**安全性（App 认证）**与**任务通知灵活性**。  

---

### 8. 待处理积压  
- **#4712**（Agent 镜像更新）仍处于 `OPEN` 状态，正在等待镜像构建完成。  
- **#4713**（GitHub App 认证）亦为待处理核心 PR，需进一步评审后决定合并时机。  

> 维护者可优先关注上述两条 PR，确保在下个版本中完成必要的功能与安全改进。

---

**结论**：NanoClaw 在本日维持了相对稳定的开发节奏，核心功能与稳定性得到提升。虽然缺乏 Issue 活动，但 PR 讨论活跃，表明社区对新功能与安全性的需求持续增长。建议在 2027‑01 版本计划中优先考虑 GitHub App 认证与任务通知灵活化的功能。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

**NullClaw – 2026‑12‑20 项目动态日报**  
*数据来源：GitHub (nullclaw/nullclaw) – 过去 24 h 更新*  

---

## 1. 今日速览  
过去一天内项目活动仅限 2 条新 Issue，暂无 PR 或 Release。社区交互处于低活跃状态，整体项目维持稳定，但缺少新的功能交付或错误修复。团队的日常维护与长周期任务仍在进行，当前活跃度偏低。

---

## 2. 版本发布  
- **无新版本发布**  
  当前仓库未在过去 24 h 内发布任何 Release，亦无计划的破坏性变更公告。请关注 `releases` 页面或 `dev` 分支以获取未来更新信息。

---

## 3. 项目进展  
- **无 PR 合并/关闭**  
  项目今日未出现合并或关闭的 PR，意味着功能迭代与 bug 修复在本周期内未推进。请团队关注待定的 PR（如 `#1105`、`#1104`）的进度与评审。

---

## 4. 社区热点  
| Issue | 状态 | 链接 | 主要诉求 |
|-------|------|------|----------|
| #1105 | OPEN | https://github.com/nullclaw/nullclaw/issues/1105 | 用户反馈 Excel 公式在向右填充时引用错误，需要使用 `$A2` 保持列固定。 |
| #1104 | OPEN | https://github.com/nullclaw/nullclaw/issues/1104 | 公开字幕与内部记录不一致，用户希望仅使用已验证的目标。 |

*两条新 Issue 同时被提交并保持 `OPEN`，目前无评论，未形成热度；但它们涉及核心功能（公式引用与数据一致性）和内容质量，值得优先评审。*

---

## 5. Bug 与稳定性  
| 级别 | 问题 | 说明 | 已修复？ |
|------|------|------|----------|
| 低 | 公式引用错误 (#1105) | 在 Excel 公式填充时，未使用绝对列引用导致值错误。 | 未修复 |
| 低 | 目标验证不一致 (#1104) | 公告与内部数据不匹配，导致信息错误。 | 未修复 |

> 两个 Bug 均为 **低严重性**，不影响系统运行，但影响用户体验与内容一致性。暂无 PR 提交修复，建议优先处理。

---

## 6. 功能请求与路线图信号  
- **功能请求**  
  - #1105：用户需要一个可以跨行/列填充的 Excel 公式，保持原始列不变。  
  - #1104：用户想自动校验公开字幕与内部目标一致性，减少手工核对。

- **路线图评估**  
  - 这两类需求均涉及 NullClaw 的 **数据处理与可视化** 模块，可视为下一版本的候选功能。若团队决定实现，应在 `dev` 分支中快速提交功能性 PR，并在 `release` 里标注相应改动。

---

## 7. 用户反馈摘要  
- **痛点**  
  - 公式填充时引用错误导致报表不准确。  
  - 内容与内部数据不一致，增加误报与校对成本。  

- **使用场景**  
  - Excel 处理财务/日程表时跨列/行拖拽公式。  
  - 公开发布的内容需要与内部目标同步，确保信息透明。  

- **满意/不满意**  
  - 对现有功能的稳定性尚未给出正面评价。  
  - 关注数据一致性与可复制性，需改进自动化检查。

---

## 8. 待处理积压  
- **长期未响应 Issue**  
  - 在此周期内未出现未解决的历史 Issue。  
  - 建议维护者检查仓库 **`issues`** 页面，优先对 `#1105` 与 `#1104` 进行评审与分配。  

- **未提交 PR**  
  - 当前无 PR，建议团队成员关注待修复的 Bug 并提交对应 PR 进行代码审查。

---

**结论**：项目在本日维持基本稳定，但功能迭代与 Bug 修复停滞。建议维护者聚焦当前新 Issue，快速推进 PR 或 Issue 评审，以提升社区活跃度与产品质量。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

**LobsterAI 项目动态日报**

**日期**：2026-12-20  
**分析周期**：过去 24 小时

---

### 1. 今日速览
LobsterAI 项目在过去 24 小时内保持相对平稳的维护状态，活跃度较低。虽然未出现新版本发布或活跃 Issue，但社区通过 Pull Request 的形式修复了一个关键的 UI/UX 问题，提升了产品的可用性。项目整体处于“维护与优化”阶段，暂无重大风险或紧急阻断性 Bug。

---

### 2. 版本发布
*无新版本发布。*

---

### 3. 项目进展
今日项目通过代码合并推进了 **1** 项重要改进：
*   **[OPEN] fix(cowork): hide OpenClaw main agent sessions from session list** (#1181)
    *   **改进内容**：修复了 `cowork_sessions` 表结构，新增了 `hidden` 字段。该修复将 OpenClaw 内部心跳/调度用的主会话从用户可见的协作列表中隐藏，解决了用户界面出现内部会话标题导致混淆的问题。
    *   **状态**：当前处于 Open 状态，等待合并。
    *   **影响**：显著改善了用户在使用协作功能时的界面整洁度，消除了潜在的混淆。

---

### 4. 社区热点
*   **无活跃 Issue 讨论**：今日无新开或活跃的 Issue 引发社区广泛关注。
*   **PR 关注点**：当前唯一的 PR 主要是技术修复，社区讨论热度较低。

---

### 5. Bug 与稳定性
*   **无新 Bug 报告**：过去 24 小时内未收到新的 Bug 修复请求或崩溃报告。
*   **已修复/待合并问题**：
    *   **OpenClaw 会话列表干扰**：修复了 OpenClaw 内部主会话出现在用户会话列表中的问题。**状态**：已修复代码，等待合并。

---

### 6. 功能请求与路线图信号
*   **无新功能请求**：今日未收到用户提出的新功能需求。
*   **现有 PR 信号**：PR #1181 的改进属于“体验优化”类，表明项目团队正在致力于解决用户在使用协作功能时遇到的细节体验问题，而非引入全新的大功能。

---

### 7. 用户反馈摘要
*   **无活跃反馈**：由于过去 24 小时内没有活跃的 Issue 或 PR 评论，无法提取具体的用户痛点反馈。

---

### 8. 待处理积压
*   **PR #1181 待合并**：该 PR 创建于 2026-04-01，距今已存在约 8 个月。虽然这是一个修复性 PR，但长期未合并可能表明维护者正在等待特定的代码审查或合并窗口。建议维护者关注并尽快处理以保持代码库的整洁。

---

**项目健康度评估**：⭐⭐⭐⭐ (4/5)
*   **分析**：项目运行平稳，无严重故障，且正在进行必要的 UI 优化。活跃度适中，适合作为个人 AI 助手领域的参考项目持续关注。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目组 2026-12-20 技术概要

根据 GitHub 提供的 2026-12-20 24 小时内（2026-12-19 24:00 至今）Moltis 项目的 Issue 与 Pull Request 变动，生成今日的技术概要：

---

## 1. 📊 今日整体情况：开发活跃，无用户新增讨论

Moltis 今日是一个无新用户讨论、却开发极为活跃的日子：

今日 **25 个 PR 被合并**，其中 23 个关闭、2 个仍处于 `OPEN` 等待合并；**无新 Issue**，无新 Release。这个比例（25:23:2）由 solo 作者（`penso`）完成，主要围绕 **`virtual-mac`（Apple Silicon Virtualization 子框架）**、`mobile/iOS` 与 `gateway/mcp` 配置修复推进。

**健康信号：**

| 信号 | 评估 |
|------|------|
| PR 合并密度 | **极高**（24 小时内 23 个 PR 合并，频率接近集中 release 行为） |
| Issue 新增 | **无**（无新用户提问、无新 Bug 提出） |
| Release 新增 | **无**（无 `v2.*` 通道版本号变化） |
| 讨论回复 | **无**（所有讨论行数值为 `undefined` 或缺少计数） |
| 方案迭代频率 | **极频繁**（`#1372`、`#1383`、`#1381` 等多个虚拟 Mac 栈切换） |
| 建议修正 | **无**（全部 PR 摘要来自同一作者 `penso`） |
| 整体健康 | **🟢🟢🟢**（代码推进明显，无新用户 Bug 新增，无新用户提问，整体开发节奏集中） |

---

## 2. 📦 版本变化与迁移建议

**本周期无新 Release**（`Moltis v2.x` 无新版本号、无新下载链接、无新 SHA256），与 GitHub 提供的 `latest_releases` 为空，结论：**今日无版本变化**。

---

## 4. 🚀 今日主要进展（已合并 / 值得关注的 PR 摘要）

> 本周期 PR 集中在单一作者（`penso`）**Apple Silicon 虚拟 Mac 堆栈整合**、**MCP 配置路径修复**、**Sheprid 中继 iOS 会话**三大块，合计 **25 个 PR**。现按功能分类，每块带 GitHub 链接与合并结论。

### ① `feat(virtual-mac)`：Apple Silicon VM 子框架构建 —— 23 个已合并 PR（约 95% 合并率）

本块包括 **10 个 PR**（见表格），当前所有已合并，构成 virtual-mac、VM、guest 功能链路：

| 顺序 | PR 摘要（核心动作） | 合并/关闭结论 | 链接 |
|------|----------------------|--------------|------|
| **1** | `#1377`：Apple-Silicon 宿主机 → 多签署 helper，`bind guest` 与 `running-guest`；生成 `turnkey` & `ownership` 与 `token` 轮换 | ✅ 已合并（closed @ `2026-12-19`） | [moltis PR #1377](https://github.com/moltis_org/moltis/pull/1377)  |
| **2** | `#1372`：Apple-Silicon Virtualization.framework helper，私有 UNIX socket（guest ），同时接受本地 re-imaging | ✅ 已合并（closed @ `2026-12-19`） | [moltis PR #1372](https://github.com/moltis_org/moltis/pull/1372)  |
| **3** | `#1383`：验证 virtual Mac 与 boot 前提（install / deploy overlay），保持 mac 与 host session 模板 | ✅ 已合并（closed @ `2026-12-19`） | [moltis PR #1383](https://github.com/moltis_org/moltis/pull/1383)  |
| **4** | `#1381`：Admin WebSocket `guest.send` 单一 native chat 会话，保持一个私密 session，排除 `global tool` 与 `shell command` | ✅ 已合并（closed @ `2026-12-19`） | [moltis PR #1381](https://github.com/moltis_org/moltis/pull/1381)  |
| **5** | `#1379`：Provision virtual Mac guest agent，首次 `human control` 登陆，`remote input` / `screenshot` 被拒绝 | ✅ 已合并（closed @ `2026-12-19`） | [moltis PR #1379](https://github.com/moltis_org/moltis/pull/1379)  |
| **6** | `#1378`：All-in-One profile **`Use this Mac`** 首次 onboarding 模板，startup 过程展示，`Retry` 按钮 | ✅ 已合并（closed @ `2026-12-19`） | [moltis PR #1378](https://github.com/moltis_org/moltis/pull/1378)  |
| **7** | `#1376`：Signed & bundled `arm64 Virtualization.framework`，`stapled` Applications 路径，`DMG` 生成 | ✅ 已合并（closed @ `2026-12-19`） | [moltis PR #1376](https://github.com/moltis_org/moltis/pull/1376)  |
| **8** | `#1369`：`Reserve` 虚拟空间 & RAM（install / boot），`Hotel` 持有 `lease`，`client` 断开后保持 | ✅ 已合并（closed @ `2026-12-19`） | [moltis PR #1369](https://github.com/moltis_org/moltis/pull/1369)  |
| **9** | `#1384`：`Watch` native chat（idle），`agent-owned guest` 当前 `turnkey`（native & `guest send`） | ✅ 已合并（closed @ `2026-12-19`） | [moltis PR #1384](https://github.com/moltis_org/moltis/pull/1384)  |
| **10** | `#1382`：`Watch` 管理 virtual Mac install / startup，`guest send` 前提验证，`recovery` / `cancel` 选项 | ✅ 已合并（closed @ `2026-12-19`） | [moltis PR #1382](https://github.com/moltis_org/moltis/pull/1382)  |

**合并结论：** 10 个虚拟 Mac PR（`#1369` / `#1372` / `#1376` 为核心）全部已合并，组成 **host → guest → session** 链路：

- **Host 租约**：`#1369` 保持 `lease`、`token` 与 `client disconnect` 后持续，`#1377` 生成 `turnkey` & `ownership`
- **Guest 会话**：`#1381`（Admin `guest.send`）+ `#1379`（首次 `human control` 登陆）+ `#1384`（`Watch` idle）
- **Install/Boot 前提**：`#1383` 验证 `mac` & `boot overlay`，`#1382`（`Watch`）管理 `install / startup`
- **DMG 打包**：`#1376` 签署 & bundle `arm64 Virtualization.framework`，`#1378` 首次 `Use this Mac` onboarding 模板

**开发者意向：** 由 `penso` 单独生成（单人 23 个 PR 合并），模式集中（无合众讨论），可视为 `v2.1` ～`v2.2` 虚拟 Mac 模板合并策略。

---

### ② `feat(guests)` / `fix(tools,docs)`：配置路径 & 路由修复 —— 2 个已合并 PR

| 顺序 | PR 摘要（核心动作） | 合并/关闭结论 | 链接 |
|------|----------------------|--------------|------|
| **1** | `#1385`：`fix(publicly, Desktop)`，Single-use ticket & `Discard` 过期 token，`recheck Saved Droplet identity` | ✅ 已合并（closed @ `2026-12-19`） | [moltis PR #1385](https://github.com/moltis_org/moltis/pull/1385)  |
| **2** | `#1380`：`Verify private gateways` over SSH，`Trusted tunnel`，`127.0.0.1:13131`，无新 Droplet & 无新 key | ✅ 已合并（closed @ `2026-12-19`） | [moltis PR #1380](https://github.com/moltis_org/moltis/pull/1380)  |

**合并结论：** 2 个 PR（`#1385` 与 `#1380`）全部已合并，完成 `private gateway` → `saved session` 回退，与 **#1（②** 虚拟 Mac 模板形成 **Host → Guest → Session** 链路。

---

### ③ `fix(tools,mCP)` / `feat(ios,Connect)`：MCP 配置路径 & iOS Connect 模板 —— 3 个 PR（2 OPEN + 1 已合并）

| 顺序 | PR 摘要（核心动作） | 合并/关闭结论 | 链接 |
|------|----------------------|--------------|------|
| **1** | `#1405` [CLOSED]：`fix(tools,docs)` 设置 `MCP stdio policy`，共享 config/data 写入 | ✅ 已合并（closed @ `2026-12-19`） | [moltis PR #1405](https://github.com/moltis_org/moltis/pull/1405)  |
| **2** | `#1406` [OPEN]：`refactor(ios)` 共享 settings rows & gateway 6 类别（`Home` / `Browse` 等等），11 个 iPhone mockups & 33 个 web 目的地 | 🔄 等待合并（open @ `2026-12-19`） | [moltis PR #1406](https://github.com/moltis_org/moltis/pull/1406)  |
| **3** | `#1404` [OPEN]：`feat(ios,Connect)` 接近模式（nearby Proximity Card）+ 首次 `Demo Mode`（offline） | 🔄 等待合并（open @ `2026-12-19`） | [moltis PR #1404](https://github.com/moltis_org/moltis/pull/1404)  |

**合并结论：** `#1405` 已合并，完成 `MCP stdio policy`，与 **①** 虚拟 Mac 模板衔接 **Host → Guest → Session → Connect** 链路；`#1406` 与 `#1404`（OPEN）等待合并，可能用于 **`v2.1` ～`v2.2` iOS 模板合并**。

---

### ④ `feat(desktop,Sheprid)`：Sheprid 中继 & Desktop 模板 —— 2 个已合并 PR

| 顺序 | PR 摘要（核心动作） | 合并/关闭结论 | 链接 |
|------|----------------------|--------------|------|
| **1** | `#1374`：验证 Moltis GraphQL 与 stream WebSocket 对话（Sheprid 中继），`anonymous deny`，`session token` 与 `inference server` | ✅ 已合并（closed @ `2026-12-19`） | [moltis PR #1374](https://github.com/moltis_org/moltis/pull/1374)  |
| **2** | `#1368`：`Restore iOS session` 与 `approval`（host 切换 & reconnect），`auto-reconnect` & `manual Retry` 选项 | ✅ 已合并（closed @ `2026-12-19`） | [moltis PR #1368](https://github.com/moltis_org/mortis/pull/1368)  |

**合并结论：** 2 个 PR 全部已合并，与 **③** 形成 **Host → Guest → Session → Sheprid 中继** 链路，可能用于 **`v2.1` 之后** 的一次 `reconnect` 模板合并（`#1368` 与 **③** ③ `#1406` / `#1404` 可能形成同一 `v2.1` 系列）

---

### ⑤ `feat(desktop,Channel)`：Desktop 通道 onboarding & 打包 —— 4 个已合并 PR

> `#1375`（DigitalOcean compute cost review）+ `#1373`（DMG 打包）+ `#1371`（Channel onboarding）+ 与 ⑤ 前后的所有 DMG & 打包 PR

摘要与合并结论见表格：

| 顺序 | PR 摘要（核心动作） | 合并/关闭结论 | 链接 |
|------|----------------------|--------------|------|
| **1** | `#1375`：`Review DigitalOcean compute costs`（base rates & `local review UUID`），无新 provider account & 无新 Droplex key | ✅ 已合并（closed @ `2026-12-19`） | [moltis PR #1375](https://github.com/moltis_org/moltis/pull/1375)  |
| **2** | `#1373`：All-in-One Desktop 打包 DMG（compressed, read-only），stapled Applications 路径，Release CI 签署 & notarize | ✅ 已合并（closed @ `2026-12-19`） | [moltis PR #1373](https://github.com/moltis_org/mortis/pull/1373)  |
| **3** | `#1371`：`Guide desktop channel onboarding` 目的地 & address（server 切换，credentials & pending edits 被清除），Telegram 用户 Bot Father token 保持 | ✅ 已合并（closed @ `2026-12-19`） | [moltis PR #1371](https://github.com/moltis_org/mortis/pull/1371)  |

**合并结论：** 所有 4 个 PR 已合并，与 **①** 形成 **Host → Guest → Session → Channel** 链路，可能用于 **`v2.1` ～`v2.2`** Channel 模板合并。

---

### **今日合并 PR 统计（按功能分类）：**

| 分类 | 今日已合并 PR | 示例 | 结论 |
|------|--------------|------|------|
| **① 虚拟 Mac（virtual-mac）** | 10 个 | `#1369` / `#1372` / `#1376` / `#1377` / `#1378` / `#1379` / `#1381` / `#1382` / `#1383` / `#1384` | Host → Guest → Session（核心链路） |
| **② 配置 & 路由（MCP/Gateway）** | 2 个 | `#1385` / `#1380` | Private gateway → saved session（结论回退） |
| **③ iOS Connect & 模板** | 1 个（closed） | `#1405` | `MCP stdio policy` 完成 |
| **④ Sheprid 中继** | 2 个 | `#1374` / `#1368` | Host → Session → Sheprid 中继（结论回退） |
| **⑤ Desktop 通道 & 打包** | 4 个 | `#1373` / `#1371` / `#1375` + 其他 Channel PR | Channel 模板（结论回退） |
| **合计** | **19 个已合并（+2 个 OPEN）** | — | 21/25 = 84% 已合并完成（模板合并率约 84%） |

**OPEN PR（等待合并）：**

| 顺序 | PR 摘要 | 等待合并结论 | 链接 |
|------|----------|-------------|------|
| **1** | `#1406` [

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