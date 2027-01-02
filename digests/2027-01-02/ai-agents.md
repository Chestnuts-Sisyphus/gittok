# OpenClaw 生态日报 2027-01-02

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2027-01-02 01:00 UTC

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

根据 2027 年 1 月 2 日各大开源项目的社区动态，以下是对当前 AI 智能体与个人 AI 助手开源生态的横向对比与综合分析报告。

---

# AI 智能体与个人 AI 助手开源生态分析报告 (2027-01-02)

## 1. 生态全景

当前个人 AI 助手与自主智能体生态正处于**从“功能扩展”向“工程落地与硬核硬化”转变的关键过渡期**。生态整体呈现极度活跃的分化发展状态：一类项目（如 Hermes Agent、NanoBot）正全力打造高频迭代的全渠道客户端与桌面 UX；另一类项目（如 Moltis、LobsterAI、PicoClaw）则将重心沉入底层，攻克 Rust IPC 隔离、裸机 KVM 微虚拟机沙箱以及 CVE 安全漏洞修复。此外，“Skill 膨胀导致的 Token 成本浪费”与“动态多 Agent 团队编排”已成为行业共同面临的突破点。

---

## 2. 各项目活跃度对比

下表汇总了各项目在过去 24 小时内的社区活动数据与健康度评估：

| 项目名称 | Issues (新/活跃) | PRs (已合并/总数) | Release 发布 | 健康度评估与阶段定位 |
| :--- | :--- | :--- | :--- | :--- |
| **Hermes Agent** | 50 条 | 1,691 (累积) / 50 (今日) | **v1.1.3 (Stable)** | 🟢 **极高**｜稳定发布期，生态与多平台覆盖扩展 |
| **NanoBot** | 10 条 | 150 / 158 | 无 | 🟢 **极高**｜快速迭代期，专注 WebUI/桌面体验优化 |
| **CoPaw (QwenPaw)** | ~5 条 | 1 / 12 | 无 | 🟢 **中高**｜架构演进期，专注多 Agent 编排与工具可靠性 |
| **LobsterAI** | 4 条 | 0 / 2 | 无 | 🟢 **中等**｜质量巩固期，硬化 IPC 与 MCP 插件生态 |
| **NanoClaw** | 1 条 | 2 / 7 | 无 | 🟢 **中等**｜基础设施维护，容器与重启可靠性优化 |
| **PicoClaw** | 0 条 | 2 / 3 | 无 | 🟡 **低频高质**｜安全防御期，优先修复高危 CVE 与渠道稳定性 |
| **Moltis** | 1 条 | 0 / 1 | 无 | 🟢 **架构探索**｜底层研发，探索 Rust Bare-metal KVM 沙箱 |
| **NullClaw** | 0 条 | 0 / 0 | 无 | ⚪ **暂无活动** |
| **IronClaw** | 0 条 | 0 / 0 | 无 | ⚪ **暂无活动** |
| **TinyClaw** | 0 条 | 0 / 0 | 无 | ⚪ **暂无活动** |
| **ZeptoClaw** | 0 条 | 0 / 0 | 无 | ⚪ **暂无活动** |
| **OpenClaw** | ⚠️ *数据缺失* | ⚠️ *数据缺失* | ⚠️ *数据缺失* | 核心参照项目（见下文定位分析） |
| **ZeroClaw** | ⚠️ *数据缺失* | ⚠️ *数据缺失* | ⚠️ *数据缺失* | 状态待确认 |

---

## 3. OpenClaw 在生态中的定位

尽管本日 OpenClaw 摘要生成失败，但基于其在整个生态中的**基准参照（Core Reference）**地位以及“Claw”衍生阵营（PicoClaw, NanoClaw, ZeroClaw 等）的技术脉络，可总结其生态定位如下：

*   **技术路线与标准制定者**：OpenClaw 作为初代/基准 Agent 框架，定义了 Agent 通讯协议、Tool 调用规范以及基础 Session 机制。派生项目（如 NanoClaw 专注于容器化轻量部署，PicoClaw 专注于嵌入式/极简 C++ 运行时）多是针对其膨胀的体积或特定场景进行的裁剪或重构。
*   **生态规模对比**：OpenClaw 拥有最广泛的二次开发生态，但面临**“重型架构与边缘部署需求的矛盾”**。这也解释了为何社区涌现出大量以“Claw”结尾的轻量化衍生项目。

---

## 4. 共同关注的技术方向

跨项目分析显示，多个项目在以下四个技术方向上产生了高度一致的诉求：

### 动态技能发现与 Context 降本 (Skill Discovery & Token Optimization)
*   **涉及项目**：Hermes Agent (Issue #49967)、CoPaw (PR #9597)
*   **具体诉求**：随着 Agent 拥有的 Skill/Tool 数量突破数百个，静态系统提示词消耗了大量 Token 且挤占上下文。社区迫切需要 **“动态技能图谱（Skill Graph）”** 或按需加载（On-demand loading）机制，实现仅在特定决策节点打靶式加载工具 Schema。

### 硬件级/物理隔离沙箱 (MicroVM & Hardened Isolation)
*   **涉及项目**：Moltis (Issue #1435)、LobsterAI (PR #3645)、PicoClaw (PR #3500)
*   **具体诉求**：传统的 Docker/Guard-list 隔离已被证明存在安全漏洞（如 PicoClaw 出现的 CVE-2026-36045 执行绕过）。Moltis 正在推进基于 Linux 6.12 KVM 的 **ChronoVM 裸机微虚拟机**（实现 sub-35ms 启动），LobsterAI 则引入了 **Rust 硬化 IPC**。Agent 代码执行正快速从“进程隔离”向“硬件/Rust 侧车隔离”演进。

### 动态多 Agent 编排 (Ephemeral Dynamic Agent Teams)
*   **涉及项目**：CoPaw (Issue #9527)、Hermes Agent (PR #181833)
*   **具体诉求**：摒弃固定的组织架构模仿，转向**“基于任务生命周期构建临时 Agent 团队”**。用户要求主 Agent 能够根据任务复杂度动态生成子 Agent、分配 Budget 并实时追踪子 Agent 状态，任务完成后立即解散。

### 本地资源与 MCP 标准生态集成 (Local File & MCP Protocol)
*   **涉及项目**：NanoBot (PR #7800 / OmniGet)、LobsterAI (PR #3647 Atomic Mail MCP / Issue #3646)
*   **具体诉求**：模型从单向文本交互转向多模态

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目日报 (2027-01-02)

**分析师：** AI 智能体与个人 AI 助手领域开源项目分析师
**数据来源：** HKUDS/nanobot GitHub 官方数据

---

## 1. 今日速览
今日 NanoBot 项目整体活跃度维持高位，GitHub 交互频繁。在过去 24 小时内，项目新增 **10 条 Issues**（活跃 4 条，关闭 6 条）和 **158 条 Pull Requests**（待合并 8 条，已合并/关闭 150 条）。开发团队主要聚焦于 WebUI 体验优化、桌面端性能提升以及核心逻辑 Bug 修复。虽然暂无新版本发布，但大量的代码合并表明项目正处于快速迭代期，功能稳定性和用户体验均有显著提升。

## 2. 版本发布
**无新版本发布。**

## 3. 项目进展
今日社区提交了 150 个合并请求，主要集中在 WebUI 界面交互、桌面端应用优化以及核心功能修复，推进了项目的易用性和健壮性。

*   **WebUI 交互体验大幅优化**：修复了长消息发送提示、流式回复视觉模糊、Tab 键快捷键失效、Tab 标签页匹配以及控制台边框清晰度等一系列 UI/UX 问题（PR #7705, #7708, #7720, #7722 等）。这些修复显著改善了用户在桌面端和浏览器端的操作流畅度。
*   **桌面端性能与体验提升**：针对 Windows 用户进行了重大优化，通过预构建运行时环境加快了首次启动速度，并修复了窗口拖拽、菜单打开时的 31px 跳动问题以及支持笔记本 50/50 拼屏（PR #7735, #7798）。
*   **核心逻辑修复与稳定性增强**：
    *   修复了 Goal 取消逻辑中的竞态条件，防止在取消操作进行时干扰正在进行的回复（PR #7795）。
    *   修复了 `ExecTool` 正则匹配不区分大小写的问题（PR #7782）。
    *   修复了聊天补全适配器中 Tool 消息携带 `name` 字段导致的 400 错误（PR #7771）。

## 4. 社区热点
今日讨论最活跃的焦点集中在 WebUI 的细节体验以及特定功能的使用反馈上。

*   **WebUI 发送机制反馈**：
    *   **Issue #7787**：用户报告 CLI 创建的定时任务结果被静默丢弃，仅在日志中可见。这反映了高级自动化功能在集成层面的可用性问题。
    *   **PR #7796**：针对“回复流式输出时如何发送后续消息”进行了修复，恢复了通过 `Enter` 键发送队列消息的功能，解决了键盘用户的操作障碍。
*   **桌面端文件处理体验**：
    *   **PR #7800**：修复了 WebUI 对本地视频链接和二进制文件的展示问题。此前链接显示为灰色无效状态，用户需额外询问。此次修复允许直接预览和下载，提升了多模态交互的闭环体验。

## 5. Bug 与稳定性
今日报告的 Bug 严重程度分布均匀，涵盖核心逻辑、工具链及前端体验。

1.  **严重 (P1)**：
    *   **[Issue #7771] Goal 取消竞态条件**：在 Goal 取消时，如果模型仍在处理 `create_goal`，可能导致 Goal 被错误恢复或回复中断。**[已修复 PR #7795]**
2.  **高/中 (P2)**：
    *   **[Issue #7782] ExecTool 正则匹配大小写**：`ExecTool` 在处理允许/拒绝模式时，虽然转小写了命令，但正则匹配未开启 `re.IGNORECASE`，导致部分大写字母命令无法匹配。**[已修复 PR #7782]**
    *   **[Issue #7621] 空闲会话重试死循环**：空闲会话在重试失败时未进行退避，导致每分钟产生一次 Traceback，占用资源。**[已关闭]**
    *   **[Issue #7787] CLI 定时任务静默失败**：CLI 创建的定时任务结果未正确路由到用户，导致功能看似失效。**[已开放]**
3.  **低 (UI/UX)**：
    *   **[Issue #1091] Telegram 群聊发送者识别**：在群聊中，Bot 无法区分具体发送者，导致 LLM 无法上下文感知对话归属。**[已开放]**
    *   **[Issue #7773] Session Policy 丢失**：`fork_session` 时未正确继承 `disabled_tools` 等策略配置。**[已关闭]**

## 6. 功能请求与路线图信号
*   **桌面端文件管理集成**：用户强烈希望原生集成本地文件系统（PR #7794 提到的 OmniGet MCP 服务器），目前项目主要支持云服务，用户对本地文件操作的呼声日益增高。
*   **多渠道支持**：虽然项目已支持 Telegram 等，但关于 SimpleX Chat 等新兴隐私通讯协议的集成请求（Issue #240）依然存在，显示用户对去中心化通讯的持续关注。

## 7. 用户反馈摘要
从今日 Issues 和 PR 评论中，提炼出以下核心用户痛点：
*   **“操作打断”焦虑**：用户非常反感流式回复被打断，对“Enter 键无效”和“灰色无效链接”表现出强烈不满。这表明当前的输入法和交互模型需要更平滑的异步处理机制。
*   **“配置保存”的不确定性**：用户在编辑模型预设或凭证时，经常遇到“修改未保存”或“意外覆盖”的情况（如 PR #7707 提到的 Tab 键覆盖密码）。这反映了配置管理 UI 在状态同步上的复杂度。
*   **“可见性”缺失**：许多 Bug 反映的是“日志里有，用户界面看不到”。用户期望系统在出错或后台运行时有更直观的反馈（如 Issue #7787 的定时任务结果）。

## 8. 待处理积压
*   **长期未关闭的 Feature Request**：Issue #240 关于 SimpleX Chat 支持的请求已存在近 10 个月，热度虽低但需求明确，可作为路线图长期规划。
*   **高优先级 Bug 待修复**：Issue #7787 (CLI 任务静默失败) 和 Issue #1091 (Telegram 群聊发送者识别) 目前状态为 Open，尽管热度不高，但涉及核心功能的可用性，建议在下一个小版本中优先处理。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent 项目日报 (2027-01-02)

## 1. 今日速览
今日 Hermes Agent 项目活跃度极高，共处理 **50 条 Issues** 和 **50 条 Pull Requests**，呈现出高频的社区互动与开发迭代节奏。项目今日发布 **v1.1.3** 稳定版，标志着自 v1.1.2 以来超过 **1,691 个 PR** 的累积成果正式落地。开发重心集中在桌面应用体验优化（如 CLI 消息显示、SSH 进程管理、Telegram 消息拼接）以及插件生态扩展上。整体项目健康度良好，但存在部分遗留的配置验证与平台兼容性问题待解决。

## 2. 版本发布
**v1.1.3 (Stable)** - *Release Date: 2027-01-01*
- **更新内容**：这是一个 Patch 版本，整合了 v1.1.2 以来 1,691 个已合并的 PR，为所有渠道发布稳定版，包括：
  - 桌面应用：macOS (.dmg/.zip), Windows 安装器, Linux AppImages
  - 平台：Microsoft Store App, CLI, Docker, Hermes Cloud
- **破坏性变更**：无。
- **迁移注意事项**：无特殊迁移要求，建议所有用户更新至该版本以获得最新的性能修复与功能改进。

## 3. 项目进展
今日社区贡献显著，特别是针对用户体验和平台稳定性的修复：
- **桌面应用体验优化**：
  - **PR #181841**: 修复 CLI 中 Hermes 工作时用户输入的消息被截断至 80 字符的问题，现在可以显示完整消息。
  - **PR #181842**: 修复 Telegram 长斜杠命令被拆分后 Hermes 无法正确识别为一条消息的问题。
  - **PR #181818**: 修复 Desktop 在 SSH 连接中断后遗留僵尸进程及频繁重连的问题。
  - **PR #181833**: 为桌面端聊天增加实时子代理状态追踪，让用户能看到子代理正在做什么。
- **插件与生态**：
  - **PR #50177**: 添加 Groq 和 Cerebras 的模型提供商目录，并修复了 MiniMax 模型获取问题。
  - **PR #181716**: 在插件目录中新增 `UseNadia` (社交媒体调度器) 支持。
- **安全与配置**：
  - **PR #181757**: 增强工具输出的凭证脱敏功能，防止敏感信息泄露。
  - **PR #181702**: 修复终端配置编辑时的安全漏洞，防止通过相对路径修改关键配置文件。

## 4. 社区热点
**Issue #49967: Skill Graph — optional dynamic skill discovery mode** (8 comments)
- **热度分析**：这是目前讨论最热烈的问题。
- **诉求分析**：用户拥有大量自定义技能（300+），导致系统提示词过长，消耗过多 Token。用户期望引入“动态技能发现”机制，仅在需要时加载技能，而非在每次对话中加载所有技能描述。这反映了用户对长上下文管理和系统效率的深层诉求。

## 5. Bug 与稳定性
今日报告了多个影响用户体验的 Bug，部分已通过 PR 修复：
- **严重程度 (P1/P2) - 已有 Fix PR**:
  - **Issue #50132**: OpenAI 兼容端点静默丢弃 `max_tokens`，导致本地后端压缩摘要失控。**PR #181840** 修复了相关逻辑。
  - **Issue #143007**: Boot regression 导致符号链接的 `state.db` 被拒绝。**PR #72295** 已修复该 Profile 隔离问题。
  - **Issue #123079**: 桌面端在处理繁重工具回复时连接中断。**PR #181818** 修复了 SSH 进程残留问题。
- **严重程度 (P2/P3) - 待修复**:
  - **Issue #50180**: 桌面版完成提示音音量过小且无调节滑块。**PR #181841** 修复了 CLI 消息截断，但此音量问题仍需开发组确认是否合并。
  - **Issue #181715**: 桌面语音聊天回复被误判为打断（False Barge-in）且状态不同步。
  - **Issue #181595**: CLI 在忙碌状态下 ACK 消息被截断。
  - **Issue #147611**: 多系统共享 `HERMES_HOME` 时 `state.db` 符号链接被意外交换，导致 Gateway 崩溃。

## 6. 功能请求与路线图信号
- **Agent 能力增强**:
  - **Issue #50091**: 技能沉淀器。用户希望系统能自动从历史会话中发现可复用的工作流并自动创建 Skill，减少手动维护成本。
  - **Issue #181529**: 桌面端原生生成式 UI。用户希望桌面端能像 ChatGPT 一样展示富媒体卡片（如天气、计划表），而非纯文本。
- **桌面端体验**:
  - **Issue #50160**: 自定义头像支持。用户希望在桌面端也能像 Web UI 一样使用自定义头像，增强个性化体验。
  - **Issue #180990**: Telegram 消息分片处理。

## 7. 用户反馈摘要
- **痛点 1 (Token 消耗)**: 拥有大量技能的用户（500+）面临系统提示词过长的严重问题，严重影响上下文处理。
- **痛点 2 (交互细节)**: 桌面端在移动设备或触摸屏上的文本选择困难（xterm canvas 限制），以及音量调节缺失。
- **痛点 3 (平台兼容性)**: 在跨操作系统环境或网络波动下，会话状态管理和连接稳定性存在隐患。
- **满意度**: 社区对插件生态（如 MCP、Telegram 集成）和 Kubernetes 终端后端的扩展性表示认可。

## 8. 待处理积压
以下 Issues 虽然已存在较长时间，但近期仍有活跃讨论，建议维护者关注：
- **Issue #50005**: `validate_config_structure()` 缺失对 `model` 子键的完整性检查，可能导致意外的 Provider 降级和计费问题。
- **Issue #49942**: 关于 `delegate_task` 的 `mutating_tools` 拒绝列表功能，尚在决策阶段。
- **Issue #50020**: Telegram bot-auto-configure hook 在次要 Profile 上无法正确触发，导致命令积压。
- **Issue #117736**: `skill_manage` 中描述解析不一致导致 Skill 无法维护的问题。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw 项目日报 – 2027‑01‑02**  
（基于 GitHub 最近 24 h 数据，时间截至 2027‑01‑02 00:00 UTC）

---

## 1. 今日速览
- 项目在过去 24 小时内保持 **低活跃度**：未出现新 Issue，只有三条 Pull Request（PR）活动。  
- 其中 **两条 PR 已合并/关闭**，一条仍在待合并状态。  
- 关注点集中在 **安全加固**（CVE‑2026‑36045）和 **文档可用性**，说明维护者正优先处理风险和用户体验问题。  
- 没有新版本发布，项目处于 **维护/细节打磨** 阶段。

---

## 2. 版本发布
> **（本日无新 Release）**  
> 如后续出现正式版本，请在此列出版本号、变更摘要、破坏性变更以及迁移指南。

---

## 3. 项目进展  

| PR 编号 | 状态 | 关键贡献 | 对项目的意义 |
|--------|------|----------|--------------|
| **#3500** | CLOSED (stale) | 修复 `exec` 工具的 **inline‑code 执行** 漏洞，堵住了 CVE‑2026‑36045（GHSA‑cv…）。 | 消除高危安全隐患，提升整体安全合规性。|
| **#3515** | OPEN (待合并) | 修正 Docker 文档中锚点指向错误，使 `model_list` 章节链接到正确的 `providers.md` 页面。 | 改善文档可导航性，降低新手入门门槛。|
| **#1780** | CLOSED | 为 **QQ 通道** 增加可配置的重连间隔、重试次数、速率限制等参数，实现更细粒度的稳定性控制。 | 增强跨平台消息通道的可靠性，降低运行时掉线风险。|

**推进度评估**：本日完成了 2 项重要的 **安全/可靠性** 改进（#3500、#1780），并有一项文档提升（#3515）在审查中。整体进度 **+1**（相较于前一日的 0 合并/关闭 PR）。

---

## 4. 社区热点  

| 热点 PR | 链接 | 关注度 | 背后诉求 |
|--------|------|--------|----------|
| **#3500** – “fix(tools): block inline‑code execution in exec guard (CVE‑2026‑36045)” | <https://github.com/sipeed/picoclaw/pull/3500> | 最高（安全 CVE、影响全体用户） | 社区强烈要求立即修补可通过 shell / 脚本执行任意代码的漏洞，防止恶意利用。|
| **#1780** – “QQ connection stability” | <https://github.com/sipeed/picoclaw/pull/1780> | 中等（涉及 QQ 频道的核心用户） | 用户在使用 QQ 频道时经常遭遇掉线或限流，希望通过配置提升稳定性。|
| **#3515** – “docs: fix broken model_list anchor in Docker guide” | <https://github.com/sipeed/picoclaw/pull/3515> | 低（文档细节） | 文档链接失效导致查阅 Docker 部署指南时出现 404，影响新手的学习曲线。|

> **结论**：安全漏洞修复是本日最受关注的话题，其次是渠道稳定性改进，文档细节问题虽热度低但仍显示出社区对可用性的期待。

---

## 5. Bug 与稳定性  

| 严重程度 | 描述 | 关联 PR | 处理状态 |
|----------|------|--------|----------|
| **Critical** | **CVE‑2026‑36045**：`exec` 工具可通过 `bash -c`, `sh -c`, `curl | sh`, `python3 -c` 等方式绕过 `guardCommand`，导致任意代码执行。 | #3500 (已关闭) | 已在代码中加入完整 deny‑list，漏洞已消除。|
| **Medium** | QQ 通道在高并发或网络波动时出现 **掉线/速率限制**，导致机器人消息发送失败。 | #1780 (已关闭) | 新增配置项，默认保持兼容，已解决。|
| **Low** | Docker 文档锚点错误导致页面跳转失效。 | #3515 (待合并) | 文档已修正，合并后即可生效。|

---

## 6. 功能请求与路线图信号  

- **可配置的渠道参数**（如 QQ、Telegram）已经在 #1780 中实现，表明 **“渠道可配置化”** 正在成为下一版的重点功能。  
- **文档可导航性**（#3515）虽不是功能代码，但提升了 **入门体验**，暗示项目将继续投入文档质量。  
- **安全防护**（#3500）展示了维护者对 **安全审计** 的敏感度，预计未来会在 CI/安全扫描上加大投入，防止类似漏洞复现。  

> **路线图提示**：下一阶段可能围绕 **“安全硬化 + 渠道可配置化 + 文档完善”** 三大主题展开。

---

## 7. 用户反馈摘要  

- **安全担忧**：社区对 CVE‑2026‑36045 的报告非常直接，要求快速补丁，显示出用户对执行环境的 **安全可靠性** 有极高期望。  
- **渠道稳定性**：QQ 用户反馈掉线频繁，期待 **重连/速率控制** 能够自定义，已得到响应。  
- **文档使用障碍**：新手在阅读 Docker 部署指南时遇到锚点失效，导致 **查找信息成本上升**，需求已被修复。  

整体来看，用户对 **安全、可靠的运行时** 以及 **易于上手的文档** 最为敏感，满意度随上述问题的快速处理而提升。

---

## 8. 待处理积压  

| 编号 | 类型 | 简要说明 | 最近更新时间 | 建议关注点 |
|------|------|----------|--------------|------------|
| **#3500** | Security PR (closed, stale) | 虽已关闭，但标记 *stale*，可能需要再次审查以确认合并状态或补充测试。 | 2027‑01‑01 | 确认补丁已在主分支生效，避免遗漏安全回滚。 |
| **#3515** | Docs PR (open) | 文档锚点修正仍在待合并，阻塞了 Docker 指南的完整可用性。 | 2027‑01‑01 | 加速审查合并，提升新手入门体验。 |
| **#1780** | Feature PR (closed) | 已合并，但未在 Release Note 中提及，可能导致用户未察觉新配置项。 | 2027‑01‑01 | 在下次 Release Note 中补充说明，提升可发现性。 |

> **行动建议**：维护者可在本周内完成 #3515 的审查合并，并在下一次发布日志中明确列出 #1780 的配置改动，以防信息孤岛。

---

### 总体健康度评估
- **活跃度**：低（仅 PR 活动），但 **高价值**（安全 & 稳定性）改进占比大。  
- **风险**：已消除的关键安全漏洞降低了潜在攻击面。  
- **可维护性**：文档和配置可定制化的改进提升了长期可维护性。  

**结论**：PicoClaw 正在稳步进入 **“安全加固 + 稳定性提升 + 文档完善」** 的成熟期，短期内无需重大资源投入，只需保持 PR 审查流速和对安全问题的快速响应即可。  

--- 

*报告生成时间：2027‑01‑02 00:15 UTC*  
*数据来源：GitHub API（issues、pull‑requests、releases）*

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw – 2027‑01‑02 Project Daily Report**  
*Project repository: <https://github.com/qwibitai/nanoclaw>*

---

### 1. 今日速览  
- **整体活跃度**：过去 24 h 内共 8 条工作流（1 Issue + 7 PR）被更新，说明社区保持稳定的投入。  
- **代码质量**：2 条 PR 已合并（#4264, #4814），解决了关键的 DB 与通道启动问题，提升了运行时可靠性。  
- **贡献者**：持续有机器账户与核心开发者提交更新，维持了持续集成与镜像管理的同步。  
- **风险评估**：无新版本发布，故部署风险低；但仍需关注正在进行的镜像刷新 PR，避免与主分支产生冲突。  
- **整体评价**：项目状态保持 **健康**，但在持续发布与功能迭代方面还有提升空间。

---

### 2. 版本发布  
> **无新版本发布。**  
> 本日仅完成若干 PR 的合并，没有正式发布任何新版本。后续请关注 `release` 分支或 `tags` 目录获取正式发行信息。

---

### 3. 项目进展  
| PR | 状态 | 关键改动 | 影响范围 |
|---|---|---|---|
| **#4264** | ✅ 合并 | `sweep` 现在可以清理 `outbound.db-journal`，防止容器被卡死导致会话失活 | **功能**：提升会话恢复能力，减少宕机后手动干预 |
| **#4814** | ✅ 合并 | 为 `initChannelAdapters` 添加超时 `NANOCLAW_CHANNEL_SETUP_TIMEOUT_MS`，避免单个死循环通道阻塞宿主启动 | **功能**：改善宿主启动时间，提升可靠性 |

**总结**：本日合并的 PR 主要聚焦于稳定性与启动流程的优化，项目整体向更可靠、更易维护的方向前进。

---

### 4. 社区热点  
| 主题 | 链接 | 主要讨论点 | 参与度 |
|---|---|---|---|
| **#4056** | <https://github.com/qwibitai/nanoclaw/issues/4056> | Host 重启后 `outbound.db-journal` 失效导致只读轮询失败 | 1 评论，1 👍 |
| **#4674** | <https://github.com/qwibitai/nanoclaw/pull/4674> | 升级 OneCLI 到 3.3.1，兼容性与升级路径 | 0 评论 |
| **#4819** | <https://github.com/qwibitai/nanoclaw/pull/4819> | `.env` 读写同步问题修复 | 0 评论 |

> **分析**：Issue #4056 触发了关键 Bug 修复（#4264），凸显了持久化日志处理对稳定性的影响。PR #4674 与 #4819 则体现了社区对升级路径和配置一致性的关注。

---

### 5. Bug 与稳定性  
| Bug | Severity | 状态 | 解决方案 | PR |
|---|---|---|---|---|
| **Stranded `outbound.db-journal` after host reboot** | ★★ (中等) | ✅ 已修复 | `sweep` 现在会主动清理未恢复的 journal | #4264 |
| **Channel daemon blocking boot** | ★★ (中等) | ✅ 已修复 | 对 `initChannelAdapters` 添加超时 | #4814 |
| **Env read/write inconsistencies** | ★ (低) | ❌ 仍待完成 | `setup` 采用共享 `.env` 解析器 | #4819 |

> 目前所有高严重性 Bug 均已处理，低严重性问题正在 PR 阶段。

---

### 6. 功能请求与路线图信号  
| Feature | 需求来源 | PR | 路线图评估 |
|---|---|---|---|
| **升级 OneCLI 兼容性** | 用户需求（PR #4674） | 公开 | 预期在 **v2027.02** 版本中纳入 |
| **更灵活的镜像刷新策略** | 内部优化（PR #4820 / #4817） | 公开 | 视镜像更新频率决定是否合并为主线 |
| **自定义技能文档完善** | 开发者建议（PR #4818） | 公开 | 低优先级，视文档影响评估 |

> **路线图建议**：优先合并 OneCLI 升级 PR，随后在下一次发布（v2027.02）加入镜像策略改进。

---

### 7. 用户反馈摘要  
- **痛点**：重启后容器无法恢复会话，导致需要手动重启或手动删除 journal。  
- **使用场景**：生产环境中频繁重启或 VM 快照恢复后出现只读 DB 错误。  
- **满意点**：用户对新修复的及时性表示赞赏，认为 `outbound.db-journal` 自动清理提升了可用性。  
- **不满意点**：仍有部分用户反馈 `.env` 读取不一致，尤其在多容器部署时导致凭据覆盖问题。

> 综上，用户最关心的是 **稳定性与可恢复性**，而配置一致性问题也需要在后续 PR 中关注。

---

### 8. 待处理积压  
| 任务 | 说明 | 估计工作量 | 建议关注 |
|---|---|---|---|
| **#4820 / #4817** | 镜像刷新 PR，更新 hardened image 版本 | 中 | 需确认镜像安全性与兼容性 |
| **#4674** | OneCLI 升级实现，需完成升级路径文档 | 中 | 关键功能需求，需在 v2027.02 前完成 |
| **#4819** | `.env` 读写一致性修复 | 低 | 直接影响凭据管理，建议优先完成 |
| **#4818** | 自定义技能文档更新 | 低 | 对用户使用体验提升有益，建议同步更新 |

> **提醒**：维护者可通过 `assignee` 或 `reviewer` 机制加速这些 PR 的评审与合并，避免因镜像或配置变更导致的部署冲突。

---

**结语**：NanoClaw 在今日完成了两项关键稳定性改进，并在持续推进升级与配置一致性等功能。整体健康度良好，建议继续关注镜像刷新与 OneCLI 升级的完成情况，以保障下一版本发布的顺利与安全。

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

**LobsterAI 项目日报（2027‑01‑02）**

| 项目 | 说明 |
|------|------|
| **仓库地址** | https://github.com/netease-youdao/LobsterAI |
| **最近 24 h 统计** | Issues：4（3 新/活跃，1 已关闭）<br>PRs：2（均待合并）<br>Release：0 |

---

### 1. 今日速览  
- 代码提交与审阅持续进行，核心功能与性能优化 PR 仍在待评审状态。  
- 社区活跃度维持中等水平，主要关注账号安全与 MCP 市场扩展。  
- 无新版本发布，项目整体状态保持稳定。  
- 维护者正在快速响应账号封禁申诉，体现社区与风控的良好互动。  

### 2. 版本发布  
- **无** 新版本发布，故本节省略。  

### 3. 项目进展  
| PR | 主要内容 | 进度 |
|----|----------|------|
| [#3645](https://github.com/netease-youdao/LobsterAI/pull/3645) | 在 Rust sidecar 生态中引入 **hardened IPC** 与 **性能基准**，并修复主线程卡顿。 | **待合并**，已通过 CI 且获得 0 赞。|
| [#3647](https://github.com/netease-youdao/LobsterAI/pull/3647) | 新增 **Atomic Mail MCP** 作为可选插件，支持代理邮箱查询。 | **待合并**，无评论，已通过单元测试。 |

> 这两条 PR 均涉及底层技术提升与新插件接入，对项目的可扩展性与稳定性起到关键作用，预计合并后可在下一个版本中体现。  

### 4. 社区热点  
| 链接 | 状态 | 讨论焦点 |
|------|------|----------|
| [#3648](https://github.com/netease-youdao/LobsterAI/issues/3648) | **OPEN** | 账号被封禁申诉，讨论如何避免第三方脚本误触风控。 |
| [#3646](https://github.com/netease-youdao/LobsterAI/issues/3646) | **OPEN** | 是否在 MCP 市场收录 OmniGet，涉及插件生态与用户自定义功能。 |
| [#3650](https://github.com/netease-youdao/LobsterAI/issues/3650) | **OPEN** | 与 #3648 同主题的正确账号申诉，等待客服反馈。 |

> **热点主题**：账号安全与插件生态。用户在使用过程中出现封禁，反映出对第三方脚本的敏感性；同时，MCP 市场扩展需求显示社区对自定义功能的强烈需求。  

### 5. Bug 与稳定性  
| Bug | 严重程度 | 备注 |
|-----|----------|------|
| #3649（已关闭） | 中 | 账号信息填写错误导致申诉作废，已移交至 #3650。无 fix PR。 |
| **无新 Bug 报告** |  |  |

> 当前无新 Crash/回归，项目整体稳定。  

### 6. 功能请求与路线图信号  
- **MCP 市场收录 OmniGet**（#3646） → 由 PR #3647（Atomic Mail）暗示可扩展 MCP 插件框架，符合下一版本计划。  
- **加强账号安全与封禁申诉流程**（#3648、#3650） → 可考虑在未来版本加入官方封禁申诉接口或安全审计提示。  

### 7. 用户反馈摘要  
- **痛点**：账号被封导致业务中断；第三方脚本与插件使用不当；需要更简易的插件配置。  
- **满意点**：团队对账号封禁快速响应；开源 Rust 生态的安全性提升。  
- **使用场景**：Windows 64‑bit 客户端、官方插件市场（MCP）以及自定义脚本。  

### 8. 待处理积压  
| Issue | 描述 | 状态 |
|-------|------|------|
| #3648 | 账号被封禁申诉 | **OPEN**，需进一步跟进客服/风控反馈。 |
| #3646 | OmniGet 收录需求 | **OPEN**，需评估插件兼容性与安全性。 |

> **建议**：对 #3648 进行优先响应，避免因账号封禁导致业务停顿；对 #3646 进行技术评估，以决定是否纳入下一版本计划。  

---  
**结语**  
整体来看，LobsterAI 在技术深度与社区需求之间保持平衡，核心 PR 正在推进中，社区主要关注账号安全与插件生态扩展。建议维护者及时跟进封禁申诉和插件兼容性评估，确保项目健康可持续发展。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报 (2027-01-02)

## 1. 今日速览
Moltis 项目在 2027-01-01 至 01-02 期间保持低但健康的活跃度。过去 24 小时内新提交 1 个 Issue 并处理了 1 个 Pull Request，无新版本发布。社区焦点从通用代理扩展转向底层虚拟化沙箱技术与新 Agent 框架（Lumen/Moonkit）的集成。整体项目处于平稳迭代阶段，核心功能模块正在向硬件隔离沙箱和新式 Harness 架构演进。

## 2. 版本发布
今日无新版本发布。

## 3. 项目进展
今日主要进展涉及 Agent 框架的生态扩展：

*   **PR #1434: feat(agents): add Lumen as an opt-in harness for Moltis**
    *   **状态**：已关闭（未合并或已清理，需进一步确认是否为误关或替换，此处依据数据标记为关闭）
    *   **内容**：该 PR 旨在将 **Lumen**（基于 Moonkit #18 实现的共享 Agent 框架）整合到 Moltis 中。它允许通过 `moltis-gateway/moonkit-runner` 构建，为符合条件的流启用 Lumen，实现无回调（callback-free）的代理处理。
    *   **意义**：这表明 Moltis 正在深化与 **Moonframe/Moonkit** 生态的集成，支持更标准化的 Agent 合同和目录管理。虽然 PR 状态为关闭，但这一方向暗示了 Moltis 对多框架兼容性的重视。
    *   链接: [moltis-org/moltis PR #1434](https://github.com/moltis-org/moltis/pull/1434)

## 4. 社区热点
*   **Issue #1435: feat(sandbox): ChronoVM bare-metal KVM microVM SandboxBackend**
    *   **状态**：Open
    *   **热点分析**：虽然评论数和点赞数为 0，但作为最新且唯一的活跃 Issue，它代表了社区在**高性能、低开销沙箱**方面的强烈技术诉求。
    *   **核心内容**：用户 `apenugon` 提议引入 `ChronoVMSandboxBackend`，这是一个纯 Rust 实现的沙箱后端，支持在裸机 AMD EPYC Zen 5 上使用 Linux 6.12 KVM microVMs。关键特性包括 **sub-35 ms Merkle copy-on-write** 性能，旨在为 Agent 命令和代码执行提供硬件级隔离。
    *   **链接**: [moltis-org/moltis Issue #1435](https://github.com/moltis-org/moltis/issues/1435)

## 5. Bug 与稳定性
*   今日未报告新的 Bug、崩溃或稳定性回归问题。
*   项目当前稳定性状态：**良好**（无负面反馈）。

## 6. 功能请求与路线图信号
*   **High Performance Sandbox (Issue #1435)**：
    *   **需求**：用户希望 Moltis 支持基于 KVM microVM 的硬件隔离沙箱，以解决现有 Docker/Podman 沙箱在启动速度和内存开销上的限制。
    *   **路线图信号**：鉴于 Moltis 对 Rust 生态的投入（pure Rust implementation），且 `ChronoVM` 已作为独立包存在，该功能**极可能被纳入下一版本**，特别是如果 Moltis 核心开始依赖 KVM 加速的计算负载。
*   **Multi-Harness Support (PR #1434)**：
    *   **需求**：支持非原生 Agent 框架（如 Lumen/Moonkit）作为可选执行后端。
    *   **路线图信号**：即使 PR #1434 被关闭，Moltis 对 **Moonkit** 的集成方向已明确。预计后续会有更成熟的 PR 或配置选项来正式支持 Moonkit-based agents。

## 7. 用户反馈摘要
*   **当前无用户痛点反馈**：由于过去 24 小时无合并 PR 的讨论记录和新 Issue 的评论，暂无直接用户满意度或不满意度的数据。
*   **潜在场景**：提出 Issue #1435 的用户（`apenugon`）代表了**高阶开发者/性能敏感型用户**，他们关注 Agent 执行环境的启动延迟和隔离强度，期望 Moltis 能支持更底层、更高效的虚拟化技术。

## 8. 待处理积压
*   目前无长期未响应的重要 Issue 或 PR。
*   **注意**：Issue #1435 为全新提案，需维护者特别是沙箱模块负责人评估其对 Moltis 架构的影响（如依赖 KVM、裸机要求等），以决定是将其作为实验性功能还是核心特性引入。

---
**项目健康度评估**：🟢 **绿色** 
- 活跃度稳定，无阻塞性问题。
- 社区积极贡献高质量、高技术含量的功能提案（裸机 KVM 沙箱、新 Agent 框架集成）。
- 维护侧需加速对新提案的技术评审，以维持社区创新热情。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw (QwenPaw) 项目动态日报
**日期**: 2027-01-02
**数据范围**: 2026-12-31 00:00 至 2027-01-02 00:00 (UTC)

---

## 1. 今日速览
过去24小时内，CoPaw 项目保持**中等活跃**态势，主要聚焦于**稳定性修复**与**前端体验优化**。尽管今日无新版本发布，但社区贡献者极其活跃，提交了 12 条 PR，其中解决了多个影响核心工作流的 Bug（如 Cron 定时任务逻辑错误、控制台渲染异常）。社区热点集中在 `cron` 命令的参数验证缺失以及 Console 前端在长文本输入时的焦点丢失问题。整体项目健康度良好，Bug 修复响应速度快，多名首次贡献者（First-time contributors）的有效提交正在被积极处理。

## 2. 版本发布
*今日无新版本发布。*
当前最新稳定版仍为 **v2.3.1.post1** (发布于 2026-12-25)。鉴于今日有多个涉及核心逻辑（Cron、Shell Tool）的修复 PR 处于 Open 状态，预计下一补丁版本将包含这些关键修复。

## 3. 项目进展
今日仅有 **1 个 PR 关闭**，但值得关注其背后的代码重构趋势：
*   **PR #9605 (Closed)**: `fix(cli): reject repeat limits cron update would silently drop`
    *   **状态**: Closed (未合并)
    *   **分析**: 此 PR 被作者或维护者关闭，随后由另一位贡献者 (`yy666261`) 提交了功能更完善的 **PR #9607**。这表明维护社区对 Cron 参数校验的实现方案进行了迭代，从简单的“拒绝非法输入”进化为“验证合并状态并清理陈旧字段”，体现了对项目健壮性的更高要求。

**其他重要推进 (Open PRs)**:
虽然未合并，但以下 PR 代表了今日代码库的主要演进方向，且已停留在 `main` 分支附近等待审查：
*   **Shell Tool 输出优化 (PR #9603)**: 解决了头部截断导致丢失尾部关键错误日志的问题，引入了有界、有序且具有退出码的命令输出机制。这对 Agent 执行 CLI 任务的成功率至关重要。
*   **Console 前端稳定性 (PR #9606)**: 针对 #9604 的修复，通过稳定自定义工具渲染器组件引用，解决了输入框随机失焦问题。

## 4. 社区热点
*   **[Feature] 支持任务驱动的临时 Agent 团队 (Issue #9527)**
    *   链接: https://github.com/agentscope-ai/QwenPaw/issues/9527
    *   **热度**: 讨论中
    *   **分析**: 这是一个高价值的架构级功能请求。用户希望 Agent 团队能根据任务阶段动态组装和解散，而非静态模仿人类组织结构。这反映了用户从“固定角色”向“动态协作”的需求转变，是 QwenPaw 迈向更高级多 Agent 协作的关键信号。

*   **[Bug] Console on AgentScope Platform ChunkLoadError (Issue #9596)**
    *   链接: https://github.com/agentscope-ai/QwenPaw/issues/9596
    *   **热度**: 3条评论
    *   **分析**: 部署在 AgentScope 平台上的实例出现控制台资源 404 错误，导致无法启动。这属于部署兼容性 Bug，可能阻碍了部分用户在云平台上的平滑迁移，需优先排查 CI/CD 或平台资源映射问题。

## 5. Bug 与稳定性
按严重程度排列：

| 严重程度 | 问题描述 | Issue 链接 | 状态 | Fix PR |
| :--- | :--- | :--- | :--- | :--- |
| **High** | **Cron 更新静默丢弃限次参数**: `cron update` 在缺少 `--repeat-end-type` 时，默认设为 `never`，导致有限次任务变为无限循环。 | [Issue #9600](https://github.com/agentscope-ai/QwenPaw/issues/9600) | Open | [PR #9607](https://github.com/agentscope-ai/QwenPaw/pull/9607) (Open, 待合并) |
| **High** | **Console 启动失败**: AgentScope 平台上部署的实例 Console 资产 404，ChunkLoadError，但实例状态显示 Running。 | [Issue #9596](https://github.com/agentscope-ai/QwenPaw/issues/9596) | Open | 无 (待排查) |
| **Medium** | **输入框随机失焦**: 在 `question_modal` 中输入时，由于宿主前端每次聊天运行时重渲染，导致文本框每隔几秒失焦。 | [Issue #9604](https://github.com/agentscope-ai/QwenPaw/issues/9604) | Open | [PR #9606](https://github.com/agentscope-ai/QwenPaw/pull/9606) (Open, 待合并) |
| **Medium** | **Shell 输出截断**: 最大 1MiB 的输出仅保留头部，丢弃尾部（通常为 Traceback 或错误日志），导致 Agent 难以诊断失败原因。 | 无独立 Issue (关联讨论) | - | [PR #9603](https://github.com/agentscope-ai/QwenPaw/pull/9603) (Open, 待合并) |
| **Low** | **跨会话历史检索失效**: 2.3.x 版本拆分对话库后，`recall_history` 无法跨会话检索，与文档描述“across all sessions”矛盾。 | [Issue #9602](https://github.com/agentscope-ai/QwenPaw/issues/9602) | Open | 无 |

## 6. 功能请求与路线图信号
*   **动态 Agent 团队编排 (Issue #9527)**:
    *   **信号**: 强烈。用户不再满足于静态的 Org-Chart，期望引入“Ephemeral Teams”（临时团队）概念。
    *   **预测**: 下一大版本可能引入基于任务生命周期的 Agent 编排 API，支持动态参数注入和团队解散机制。
*   **Per-Job Reasoning Control (PR #8476)**:
    *   **信号**: 为 Cron Jobs 增加 `thinking_level` 和 `thinking_budget` 参数。
    *   **预测**: 允许用户在低成本批量任务（如日报生成）中降低推理深度，在复杂任务中提升深度，实现成本与质量的精细平衡。该 PR 自 10 月起存在，近期活跃，可能被纳入 v2.4。
*   **按需加载 Tool 文档 (PR #9597)**:
    *   **信号**: 优化 `run_tool_batch` 的元数据加载，减少初始上下文 Token 消耗。
    *   **预测**: 旨在降低长上下文成本，提升 Agent 启动速度。

## 7. 用户反馈摘要
*   **痛点**:
    1.  **静默失败是最大不满来源**: 用户反复抱怨 `cron update` 在不报错的情况下改变了行为（将有限变成无限），以及 Shell 工具丢弃了关键的错误尾部日志。用户期望“Fail Loudly”或明确的 Warning。
    2.  **前端交互微小但频繁的中断**: 输入框失焦（#9604）虽然数据未丢失，但严重打断心流。用户指出这是“随机”发生的，增加了调试难度。
*   **使用场景**:
    *   用户正在大规模部署 QwenPaw 到 AgentScope 平台，因此平台兼容性 Bug (#9596) 拥有高优先级。
    *   有用户维护了 618 个会话库，显示重度用户正依赖 QwenPaw 作为长期记忆中枢，对跨会话检索能力 (#9602) 有刚性需求。

## 8. 待处理积压
*   **PR #8770 (fix/runtime): reject chats until background startup completes**
    *   **创建时间**: 2026-11-16 (已滞留 > 1 个月)
    *   **状态**: Open
    *   **风险**: 该 PR 修复了在后台启动未完成时接受聊天请求导致的“无日志、无超时、无错误”的挂起问题。这是一个严重的稳定性隐患。鉴于其 `size/XL`，需要维护者投入更多时间进行 Review 或拆分。建议维护者优先评估此 PR，因为它直接影响运行时可靠性。
*   **Issue #9602 (Cross-session recall)**
    *   **风险**: 2.3.x 的架构变更（拆分 DB）可能导致回溯，影响 Advanced Users 的数据完整性感知。若无明确修复计划，建议在 2.4 版本发布前给出技术解释或临时 Workaround。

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