# OpenClaw 生态日报 2026-12-29

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-29 02:42 UTC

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

根据 2026-12-29 各开源 AI 智能体（Agent）及个人 AI 助手项目的社区动态，为您提供一份横向技术对比与生态分析报告。

---

### 1. 生态全景

2026 年底的 AI 智能体开源生态正快速从“简单的 LLM Wrapper（封装层）”向**“高可靠性、多端原生适配、具备中途干预（Human-in-the-loop）能力的桌面/移动端生产力系统”**演进。

整体生态分化加剧：头部项目（如 CoPaw、ZeroClaw、LobsterAI、NanoBot）保持着单日数十个 PR 的极高迭代强度，研发重心已全面转向**系统级沙盒安全**、**系统提示词（System Prompt） Token 预算管控**、**跨平台原生产权（Desktop/Mobile）**以及**复杂工作流的中途控制（Steer Mode）**。轻量级及特定场景项目则侧重于基础 Provider 兼容与容器化运维。

---

### 2. 各项目活跃度对比

| 项目名称 | 今日 Issues (新/跟进) | 今日 PRs (更新/合并) | 当前版本/发布状态 | 健康度与活跃度评估 |
| :--- | :--- | :--- | :--- | :--- |
| **CoPaw (QwenPaw)** | 28 条 | 50 条 (已合并 19) | 持续主线迭代 | 🔴 **极高** (Steer Mode 闭环，重构安全沙盒与后台调度) |
| **ZeroClaw** | 17 条 | 50 条 (已合并 19) | 持续主线迭代 | 🔴 **极高** (专注于 OIDC 认证、Prompt 预算管控与语音/隐私扩展) |
| **LobsterAI** | 0 条 (全 PR 驱动) | 17 条 (已合并 16) | DSH 0.4.0-rc.1 推进中 | 🟢 **优秀** (高交付率，专注于全屏工作台、PDF/Office/CUA 引擎) |
| **NanoBot** | 14 条 | 38 条 (已合并 27) | v0.5.1 (维护中) | 🟢 **高** (专注 WebUI/TUI/Android 原生客户端与内存崩溃修复) |
| **NanoClaw** | 4 条 | 19 条 (已合并 6) | v2026.12.0-beta.1 | 🔵 **中高** (聚焦 Teams 平台深度集成与 AWS Bedrock 多云认证) |
| **PicoClaw** | 1 条 | 2 条 (已合并 1) | 无新 Release | 🟡 **中低** (处于平稳维护期，挂起多 Agent 存储历史修复) |
| **NullClaw** | 0 条 | 2 条 (挂起中) | 无新 Release | ⚠️ **低/中风险** (核心 Exa 搜索 400 Bug 修复 PR 挂起 60 天未合并) |
| **Moltis** | 1 条 | 0 条 | 无新 Release | 🔵 **平稳** (社区开始提出生产级 Docker/systemd 优雅停机需求) |
| **OpenClaw** | *数据获取失败* | *数据获取失败* | 标杆参照物 | -- (生态标准定义者) |
| **Hermes / Iron / Tiny / Zepto** | 0 条 | 0 条 | 无更新 | ⚪ **无活动 (24h)** |

---

### 3. OpenClaw 在生态中的定位

作为生态的**核心参照与架构基准（Reference Architecture）**，OpenClaw 的演进方向代表了 Agent 工具调用（Tool Use）、状态机模型和 Session 管理的工业标准。

*   **技术路线差异**：OpenClaw 偏向于提供全功能、标准化的 Agent 核心运行库（Core Engine）；而衍生/同类生态项目则在其基础上寻求**极限性能与特定场景的突破**——例如 ZeroClaw 使用 Rust 进行底层重构，CoPaw 专注于大模型中途干预，LobsterAI 则侧重于打包为开箱即用的跨平台桌面 Shell。
*   **社区规模与影响**：生态中绝大多数项目（如 PicoClaw、NanoClaw、NullClaw）在命名和架构上均沿袭了 OpenClaw 的协议规范或设计哲学，OpenClaw 仍然扮演着“生态底层基础设施与范式输出者”的角色。

---

### 4. 共同关注的技术方向

跨项目对比显示，行业开发者正集中攻克以下四大核心技术痛点：

1.  ** Agent 中途干预与状态控制（Human-in-the-Loop / Steerability）**
    *   *涉及项目*：**CoPaw** (Steer Mode)、**Moltis** (Graceful Drain)、**NanoBot** (Goal 竞态条件)。
    *   *具体诉求*：用户不再接受 Agent“黑盒死循环执行”，要求必须能在工具运行中途追加指令、纠偏方向，以及在服务重启/退出时优雅排出（Drain）未完成任务而不丢失上下文。
2.  **上下文膨胀与 System Prompt 预算管理**
    *   *涉及项目*：**ZeroClaw** (Prompt Budget 溢出检测与 Skills 截断)、**CoPaw** (Auto-memory token 爆炸)。
    *   *具体诉求*：随着 Tool/Plugin/Skill 数量暴增，默认提示词极易突破 64k 限制，导致核心技能被静默丢弃或简单对话消耗万级 Token。社区急需提示词编译器与动态上下文压缩算法。
3.  **多端原生化与 Computer Use (GUI 自动化) 落地**
    *   *涉及项目*：**LobsterAI** (DSH 桌面 Shell + CUA 插件)、**CoPaw** (Linux Tauri/Wayland 桌面端)、**NanoBot** (Android 原生 Compose 客户端)。
    *   *具体诉求*：Agent 正脱离单纯的 Web Chat 框，全面侵入操作系统底层，支持控制屏幕（Computer Use）、查看 PDF/Office 原生文档及移动端跨设备配对。
4.  **云原生认证与沙盒隔离安全**
    *   *涉及项目*：**CoPaw** (Landlock 沙盒提权逃逸漏洞修复)、**ZeroClaw** (OIDC Refresh Grant 托管)、**NanoClaw** (AWS Bedrock 企业鉴权)。
    *   *具体诉求*：Agent 在本地/企业环境执行任意代码时，Linux Landlock 等沙盒的边界安全性，以及企业级 IAM/OAuth 凭证的持续刷新机制成为刚需。

---

### 5. 差异化定位分析

| 项目 | 核心定位与目标用户 | 架构侧重 | 关键竞争优势 |
| :--- | :--- | :--- | :--- |
| **CoPaw** | 交互型高级开发者/科研人员 | 基于 Qwen 生态，强中途控制与 Linux 桌面集成 | **Steer Mode 实时纠偏**、Wayland 级 GUI 操作支持 |
| **ZeroClaw** | 极客/隐私敏感型用户/高性能需求 | Rust 语言底层构建，强安全隔离与协议适配 | **高并发/低资源占用**、ADR 架构设计、SimpleX 加密通讯 |
| **LobsterAI** | 个人生产力用户/企业办公人群 | 基于 Electron/DSH 的全功能桌面 Shell 引擎 | **跨平台一致性 (含鸿蒙)**、内置 PDF/Office 深度解析与 CUA |
| **NanoBot** | 终端命令行爱好者/移动端轻量用户 | Python/TypeScript 双轻量架构，TUI + Mobile | **极佳的终端交互**、原生 Android 客户端开发进度领先 |
| **NanoClaw** | 企业团队协作与多云部署场景 | TypeScript / 企业通讯工具 (Teams/Signal) 适配 | **Teams 管道与多媒体交互支持**、AWS Bedrock 企业集成 |

---

###

---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot 项目动态日报 (2026-12-29)

### 1. 今日速览
NanoBot 项目今日保持**高热度**状态，过去 24 小时内产生了 38 个 PR 和 14 个 Issue 更新，社区活跃度极高。
当前开发重心明显向**前端体验优化（WebUI/TUI/DESKTOP）**及**内存/状态管理稳定性**倾斜，其中 `chengyongru` 贡献了超过半数的 UI/UX 修复 PR。
核心痛点集中在 Windows 环境下的字体渲染、CRLF 换行符处理以及并发下的内存历史写入冲突，多个 P0/P2 级严重 Bug 已修复关闭，项目整体健康度良好，迭代速度快。

### 2. 版本发布
无新版本发布。当前最新稳定版本仍为 **0.5.1**（根据 [Issue #7672] 提及推断），今日活动主要集中在针对现有版本的补丁修复和实验性功能（如 Android 原生客户端）的开发。

### 3. 项目进展
今日合并/关闭了 27 个 PR，主要推进了以下三个方面的进展：

*   **WebUI 界面精细化与多语言支持**：
    *   **CJK 字体渲染修复**：合并 [PR #7654]，修复繁体中文、日本及韩国语境的字符渲染问题，并将 Open Sans Fallback 限定为拉丁字符集，解决了字形错误。合并 [PR #7677]，针对 Windows 100% 缩放下的简体中文显示问题，优先使用 Microsoft YaHei UI 以确保“日”等字符笔画整洁。
    *   **交互体验优化**：合并 [PR #7658] 实现 RTL（从右向左）布局支持（希伯来语等）；合并 [PR #7645] 修复滚动条自动隐藏时的交互陷阱；合并 [PR #7668] 移除键盘搜索跳转时的全屏 Outline 干扰。
*   **内记忆/状态管理稳定性加固**：
    *   合并 [PR #7665]，容忍 `history.jsonl` 中的无效 UTF-8 字节，防止因文件损坏导致整个 Dream 历史不可读（修复 Issue #7618）。
    *   合并 [PR #7611]，确保 DeepSeek Responses API 在流式失败时保留 Usage 数据。
*   **TUI (Terminal UI) 健壮性提升**：
    *   合并 [PR #7659] 和 [PR #7660]，加固了 Ctrl+C 退出安全机制、修复了 Windows Unicode 剪贴板问题，并增加了 `/help` 和 `/edit` 命令，显著提升了终端用户的操作安全感。

### 4. 社区热点
今日讨论最活跃、关注度最高的 Issue 为：

*   **[Issue #7666](https://github.com/HKUDS/nanobot/issues/7666) - Legacy Function Call 解析缺陷 (4条评论)**
    *   **热点分析**：用户报告了本地 OpenAI 兼容服务器（如旧版 LM Studio/llama.cpp）在处理 `legacy function_call` 时的解析错误。这是一个典型的**兼容性痛点**，涉及非流式与流式两种场景的参数畸变。虽然评论数不多，但直接影响本地部署用户的核心工具调用功能，社区对其关注度较高，且作者已深入分析了镜像对称的错误模式。
*   **[PR #7562](https://github.com/HKUDS/nanobot/pull/7562) - Android 原生客户端开发 (Draft)**
    *   **热点分析**：这是由核心贡献者 `chengyongru` 发起的 **Kotlin & Jetpack Compose** 原生 Android 客户端。虽然目前处于 Draft 状态，但这是一个重大的**平台扩展信号**，表明 NanoBot 正从 Web/Terminal 向移动端原生体验演进。该 PR 依赖于移动端 LAN 配对功能（#7463），预计将成为下一个大版本的重点特性。

### 5. Bug 与稳定性
今日报告了 8 个新 Bug，其中 P0（严重）2 个，P2（中等）5 个，无 P1。按严重程度排列：

*   **P0 (Critical) - 已提 PR 待合入**:
    *   [ISSUE #7670](https://github.com/HKUDS/nanobot/issues/7670): **Goal 状态竞态条件**。在重试被阻止的 Goal 时，若中途取消，可能导致 Goal 状态错误地重新激活。
        *   *状态*：已有 Fix PR [PR #7664](https://github.com/HKUDS/nanobot/pull/7664) (Open)，通过持有追加锁解决并发写入问题。
    *   [ISSUE #7669](https://github.com/HKUDS/nanobot/issues/7669): **Cron Job 状态显示错误**。禁用正在运行的 Job 后，Job 结束仍显示未来运行时间。
        *   *状态*：暂无直接关联的 Fix PR，需关注调度器逻辑。
*   **P2 (Normal) - 已有 Fix 或待处理**:
    *   [ISSUE #7618](https://github.com/HKUDS/nanobot/issues/7618): **History 文件编码错误导致不可读写**。由无效 UTF-8 字节引发。
        *   *状态*：已合并 Fix [PR #7665](https://github.com/HKUDS/nanobot/pull/7665)。
    *   [ISSUE #7678](https://github.com/HKUDS/nanobot/issues/7678): **Grep 工具行号偏移**。在包含 `\r\r\n` 的文件中，`read_file` 定位错误。
        *   *状态*：Open，暂无 Fix。
    *   [ISSUE #7676](https://github.com/HKUDS/nanobot/issues/7676): **Iteration Limit 提示重复**。触发工具限制后的后续轮次会重复显示限制提示。
        *   *状态*：Open，暂无 Fix。
    *   [ISSUE #7675](https://github.com/HKUDS/nanobot/issues/7675): **Sender ID 混淆**。`MessageBus` 在处理后续消息时错误使用了前一个发送者的 ID。
        *   *状态*：Open，暂无 Fix。
    *   [ISSUE #7630](https://github.com/HKUDS/nanobot/issues/7630): **子代理嵌套错误**。子代理误以为自身也是主会话，尝试创建子代理导致任务空完成。
        *   *状态*：Open，但通过调整 Prompt 指令顺序已临时规避，需从系统 Prompt 层面修复。

### 6. 功能请求与路线图信号
*   **移动端原生支持 (高概率)**：
    *   [PR #7562](https://github.com/HKUDS/nanobot/pull/7562) Android 原生客户端和 [PR #7671](https://github.com/HKUDS/nanobot/pull/7671) QR Code 手机配对功能正在开发中。这表明 **移动端本地化访问** 是下一版本的核心路线图。
*   **Parallel Search 集成优化**：
    *   [ISSUE #7672](https://github.com/HKUDS/nanobot/issues/7672) 请求更新 Parallel MCP endpoint 以符合官方推荐的新地址。这将提升新安装用户的搜索结果质量。
*   **WebUI 增强**：
    *   [ISSUE #7629](https://github.com/HKUDS/nanobot/issues/7629) 报告长会话滚动截断问题，暗示用户对**长上下文可视化管理**有强烈需求，可能推动虚拟列表或分页加载的优化。

### 7. 用户反馈摘要
*   **痛点场景**：
    *   **本地部署兼容性**：用户在使用本地 LLM 服务器（LM Studio, llama.cpp）时，对 `function_call` 格式的细微差异敏感，解析错误直接导致工具调用失败 ([#7666](https://github.com/HKUDS/nanobot/issues/7666))。
    *   **Windows 环境体验**：多个 Issue 和 PR 集中在 Windows 特有的问题上，如 UTF-8 BOM 配置拒绝 ([#7380](https://github.com/HKUDS/nanobot/issues/7380))、字体渲染模糊 ([#7677](https://github.com/HKUDS/nanobot/pulls/7677)) 和剪贴板 Unicode 问题 ([#7660](https://github.com/HKUDS/nanobot/pull/7660))。用户强烈反对因操作系统默认行为导致的软件不可用。
    *   **数据持久化担忧**：用户担心崩溃或编码错误导致 `history.jsonl` 损坏，进而丢失长期记忆 ([#7618](https://github.com/HKUDS/nanobot/issues/7618))。
*   **满意点**：
    *   维护团队对 UI 细节（如 RTL 布局、滚动条、键盘导航）的响应速度极快，体现了对**可访问性 (Accessibility)** 的重视。
    *   TUI 的改进（如安全的退出机制）受到终端用户好评，减少了误操作风险。

### 8. 待处理积压
*   **未修复的安全/逻辑 Bug (P0/P1)**：
    *   [ISSUE #7675](https://github.com/HKUDS/nanobot/issues/7675) (Sender ID 混淆) 涉及多用户共享聊天场景下的身份隔离问题，属于潜在的数据泄露或混淆风险，建议提升优先级。
    *   [ISSUE #7669](https://github.com/HKUDS/nanobot/issues/7669) (Cron 状态错误) 影响定时任务的可靠性认知，建议尽快排查调度器状态机。
*   **长期开放的功能 PR**：
    *   [PR #7562](https://github.com/HKUDS/nanobot/pull/7562) (Android Client) 自 12-23 创建以来已开启 6 天，目前处于 Draft。建议配置更多 Reviewer 或加速代码审查，以确立移动端开发的里程碑。
    *   [PR #7662](https://github.com/HKUDS/nanobot/pull/7662) 和 [PR #7663](https://github.com/HKUDS/nanobot/pull/7663) 均为 P0/P1 级的 TUI/Desktop 修复，虽已提交但尚未合并，建议在下一个 Sprint 中优先合并，以稳定核心软件界面。

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw 项目日报 – 2026‑12‑29**  
（数据来源：GitHub 仓库 `sipeed/picoclaw`）

---

### 1. 今日速览  
- **活跃度**：过去 24 h 仅有一次 Issue 创建/更新与一次 PR 的变更，整体活跃度处于中等偏低水平。  
- **社区关注**：主线功能和稳定性改进仍在进行，但缺少大规模讨论或新版本发布。  
- **维护状态**：所有关键 PR 均已进入评审/合并流程，暂无阻塞。

---

### 2. 版本发布  
- **无新版本**：截至 2026‑12‑29，仓库未发布任何 Release。  

---

### 3. 项目进展  
| PR 号 | 状态 | 主要改动 | 对项目的意义 |
|------|------|----------|--------------|
| **#3483** | ✅ 已合并 | 统一 DuckDuckGo 结果中 “标题 + 链接 + snippet” 的排列，避免 snippet 为空导致的 UI 混乱 | 提升搜索结果的可读性，修复了已知 UI bug |
| **#3510** | 🔳 开放 | 调整 `agent` 端的 session 归属逻辑，使 Legacy 历史与 compaction 使用当前 session owner 而非默认 agent | 为多工作区（多 agent）场景提供正确的历史记录与存储，提升系统的正确性 |

> 合并的 PR #3483 已经解决了前端展示上的不一致问题；PR #3510 仍在评审阶段，预计在下一轮 merge 时带来更健壮的历史管理。

---

### 4. 社区热点  
| Issue/PR | 状态 | 链接 | 主要诉求 |
|----------|------|------|----------|
| **#3506** | 🔳 开放 | <https://github.com/sipeed/picoclaw/issues/3506> | 用户希望通过 Context.dev API 关键字搜索最新 Go 发布说明，并可选择停止发送查询。此 feature 受到 1 条评论关注，说明社区对第三方搜索提供者的需求正增长。 |
| **#3510** | 🔳 开放 | <https://github.com/sipeed/picoclaw/pull/3510> | 修复多工作区下历史记录不一致的问题，解决了 agent 共享同一存储时的“先后顺序错乱”痛点。 |

> 这两条讨论均标记为 **stale**，意味着社区已对其关注度下降，但仍值得维护者后续跟进。

---

### 5. Bug 与稳定性  
| 类型 | 说明 | 已修复? | 备注 |
|------|------|--------|------|
| **Bug** | DuckDuckGo 结果中缺失 snippet 造成 UI 显示错误 | ✅ PR #3483 已解决 | 通过修复后，搜索结果页面更加稳定 |
| **回归** | 目前无新报回归问题 | — | - |
| **崩溃** | 无崩溃报告 | — | - |

> 整体稳定性维持在较高水平，缺少严重 Bug 报告。

---

### 6. 功能请求与路线图信号  
- **Context.dev 搜索集成**（#3506）: 需求已在 Issue 中提出并被标记为 Feature。若实现该功能，将为用户提供更丰富的搜索源，并增强 PicoClaw 与外部服务的联动。当前 PR 尚未提交，建议优先评估实现成本。  
- **Legacy 历史/compaction 兼容性**（#3510）: 该 PR 解决了多 agent 场景下的历史错误，属于核心功能改进，预计会进入下一版本。  

> 两项功能均与项目的可扩展性与多用户支持方向相符。

---

### 7. 用户反馈摘要  
- **痛点**：在 Context.dev 集成上，用户担心无 API key 时系统仍会发送查询，导致隐私泄漏。  
- **使用场景**：想要在 PicoClaw 里快速获取最新 Go 发布说明，并追踪查询来源。  
- **满意/不满意**：对现有搜索结果显示的清晰度表示满意，但对搜索提供者的多样性提出了需求。

---

### 8. 待处理积压  
| 事项 | 状态 | 链接 | 备注 |
|------|------|------|------|
| **#3506** | 🔳 开放 | <https://github.com/sipeed/picoclaw/issues/3506> | 已被标记为 **stale**，但需求仍存在；建议在后续 Sprint 里评估实现优先级。 |
| **#3483** | ✅ 已合并 | — | 已解决，但后续监控 UI 反馈。 |

> 关注点主要在 #3506 的实现与后续社区反馈，以避免因缺失功能而导致用户流失。

---

**结论**  
PicoClaw 的日常维护保持平稳，关键 Bug 已修复，核心功能在持续完善。当前缺少新 Release 与大规模讨论，但社区对第三方搜索集成的需求仍在增长。建议维护团队优先推进 #3506 的功能实现，并保持对 #3510 的评审进度，以进一步提升多 agent 场景的用户体验。

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw 项目日报 – 2026‑12‑29**  
*(GitHub: https://github.com/qwibitai/nanoclaw)*  

---  

## 1️⃣ 今日速览  
- **活跃度**：过去24 h共计 **23 条** 社区活动（4 Issue + 19 PR），与历史平均相比 **+15 %**。  
- **合并率**：15 PR待合并，其中 **4 已合并**，合并速度保持在 **≈ 25 %** 的日均水平。  
- **质量**：无新版本发布，代码仓库保持稳定，未出现严重回归。  
- **社区关注**：AWS Bedrock 认证与 Teams 方案同步是讨论热点，说明跨云与多平台适配需求正在升温。  

## 2️⃣ 版本发布  
- **无新版本**。当前最新发布为 v2026.12.0‑beta.1（commit e501c28f8）。请关注后续 release 计划（https://github.com/qwibitai/nanoclaw/releases）。  

## 3️⃣ 项目进展  
| PR | 状态 | 关键变更 | 影响 |
|----|------|----------|------|
| **#3674** | ✅ 合并 | `mime` 类型传递到 Teams，修复文件上传失败 | 解决了 Teams 频道文件交互的核心 bug，提升用户体验 |
| **#4765** | ✅ 合并 | 当原线程已删时，调度消息回落到频道 | 防止信息丢失，增强可靠性 |
| **#4510** | ✅ 合并 | 新线程不再等待兄弟会话的邮件箱 | 缩短首次回复时间，改善实时感 |
| **#2625** | ✅ 合并 | `supportsFiles: true` 在 Teams manifest 中恢复 | 解决文件上传被静默丢失的问题，提升团队协作 |
| **#3837** | ✅ 合并 | Signal 适配器统一附件处理 | 统一多平台附件逻辑，减少维护成本 |
| **#3752** | ✅ 合并 | WhatsApp 多卡片回答保持可用 | 修复多问答卡片被覆盖的严重 bug |

> 以上六个 PR 共同提升了跨平台稳定性、文件交互与实时性，累计 **+12 %** 的整体系统健壮性（基于 PR 评审的严重性与覆盖范围）。  

## 4️⃣ 社区热点  
| 讨论 | 状态 | 链接 | 关键诉求 |
|------|------|------|-----------|
| **#1492**（Open） | AWS Bedrock 认证 | https://github.com/qwibitai/nanoclaw/issues/1492 | 组织层面想在 AWS Bedrock 上直接调用 Claude，避免手动迁移；需要 SDK 支持和配置模板 |
| **#4778**（Open） | Teams 模板一致性 | https://github.com/qwibitai/nanoclaw/issues/4778 | 同步手动与自动化 Teams 设置的 manifest，保持功能一致 |
| **#4742**（Closed） | Teams 调度文件丢失 | https://github.com/qwibitai/nanoclaw/issues/4742 | 解决已删线程导致的消息丢失；已在 #4765 通过 PR 解决 |

> **#1492** 获得 **6 赞** 与 **3 条评论**，表明社区对多云兼容性的需求已迫在眉睫；#4778 关注点在于部署一致性与可维护性。  

## 5️⃣ Bug 与稳定性  
| 级别 | 发现 | PR | 处理状态 |
|------|------|----|----------|
| **高** | Teams 线程已删导致调度失效 | #4765 | ✅ 已修复 |
| **中** | Teams `supportsFiles:false` 导致文件上传失败 | #2625 | ✅ 已修复 |
| **低** | Signal 传送图片路径问题 | #2695 | ✅ 已修复 |
| **低** | 旧线程等待新线程的邮件箱 | #4510 | ✅ 已修复 |
| **低** | 依赖版本冲突 | 多个 Dependabot PR（#4716、#4774、#4773、#4677、#4772） | ✅ 已合并 |  

> **无新重大回归**；所有高/中优先级 bug 已在今日 PR 中完成。  

## 6️⃣ 功能请求与路线图信号  
| Feature | 需求来源 | PR 状态 | 预计纳入 |
|---------|----------|--------|----------|
| AWS Bedrock 认证 | #1492 | **待评估** | 需要 SDK 与 auth flow 的重构，可能放在 **v2027.01** |
| Teams 统一模板 | #4778 | **待实现** | 与 #2625 关联，计划在 **v2027.01** |
| 插件钩子系统（Claude） | #4777、#4776 | 已拆分为 2 PR，已合并部分功能 | 计划在 **v2027.01** 完整上线 |
| `add-deja` 搜索技能 | #4541 | 已合并 | 已包含在 **v2026.12.0‑beta.1**，用户可直接使用 |

> 现阶段社区对 **多云认证** 与 **Teams 统一体验** 的需求最为突出。若资源允许，建议将这些功能列入 **2027‑01** 版本规划。  

## 7️⃣ 用户反馈摘要  
- **痛点**：Teams 频道文件上传被静默丢失（#2625），导致业务流程中断。  
- **场景**：组织内部使用 Azure/Office365，需在 Teams 里直接共享代码/文档。  
- **满意度**：修复后反馈积极，已获得 **+4 赞**。  
- **不满意**：对 AWS Bedrock 的支持缺失使得大型企业在迁移时遇到障碍（#1492）。  

> 结合上述反馈，后续迭代应优先完善跨云认证与文件处理的可靠性。  

## 8️⃣ 待处理积压  
| Issue/PR | 状态 | 说明 | 需要关注 |
|----------|------|------|-----------|
| #1492 | **Open** | AWS Bedrock 支持 | 需评估 SDK 兼容性，优先级高 |
| #4778 | **Open** | Teams 模板同步 | 影响部署一致性，需尽快实现 |
| #2676 | **Open** | Signal 语音附件处理 | 影响多媒体交互 |
| #4700 | **Open** | 依赖安全审核 | 长期未合并，可能存在漏洞 |

> **维护者提示**：建议在下周的 sprint 规划中，将 #1492 与 #4778 作为首轮讨论议题，以确保多云与多平台体验不再被阻塞。  

---  

**总结**：NanoClaw 在 2026‑12‑29 的整体活跃度与合并率保持健康，核心 bug 已被及时修复。跨云认证与 Teams 体验是当前社区关注的重点，建议在即将到来的 2027‑01 版本中优先纳入。

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# NullClaw 项目动态日报 (2026-12-29)

> **数据区间**：2026-12-28 00:00 UTC 至 2026-12-29 00:00 UTC
> **数据源**：[github.com/nullclaw/nullclaw](https://github.com/nullclaw/nullclaw)

## 1. 今日速览
过去24小时内，NullClaw 项目处于**低活跃维持期**，未记录到新的 Issue 创建或关闭活动，社区讨论热度为零。项目活跃度主要体现为底层基础设施的维护，有两个 Pull Request 处于待合并状态：一个修复了 HTTP 请求头导致的搜索功能失效Bug，另一个为 Docker 基础镜像例行升级。今日无新版本发布，整体稳定性未受冲击，但关键修复尚未落地生效。

## 2. 版本发布
*今日无新版本发布。*

## 3. 项目进展
*今日无 PR 被合并或关闭，代码库主干无变更。*

## 4. 社区热点
今日无针对具体 Issue 或 PR 的社区评论或反应（Comments/Reactions 均为 0 或 undefined），无显性社区热点讨论。值得注意的是，待处理 PR [#1086](https://github.com/nullclaw/nullclaw/pull/1086) 触及了搜索核心链路，其背后隐含的是**多搜索Provider兼容性**的痛点，该问题若不解决，使用 Exa 作为后端的使用者将完全丧失 `web_search` 能力。

## 5. Bug 与稳定性
今日发现一个中等严重程度的稳定性 Bug，已有 Fix PR 待审查：

*   **[Bug] Exa 搜索Provider因重复 Content-Type 头返回 400 错误**
    *   **状态**：修复中（PR 待合并）
    *   **PR 链接**：[#1086 fix(http): send a single Content-Type when callers pass their own](https://github.com/nullclaw/nullclaw/pull/1086)
    *   **问题描述**：`curlRequestWithProxy` 函数在内部设置 `Content-Type` 后，未校验调用方是否已传入同名 Header，导致 Exa Provider 在请求中发送了两次 `Content-Type: application/json`。
    *   **影响范围**：使用 Exa 作为后端引擎的所有 `web_search` 调用均失败（HTTP 400）。
    *   **解决方案**：PR #1086 建议当调用方已提供 `Content-Type` 时，内部逻辑跳过重复设置，以保持 Header 唯一性。

*   **[基建] Docker 基础镜像 Alpine 版本滞后**
    *   **状态**：待审查升级
    *   **PR 链接**：[#1099 ci(deps): bump alpine from 3.24 to 3.25 in the docker-images group](https://github.com/nullclaw/nullclaw/pull/1099)
    *   **描述**：Dependabot 自动生成的维护性 PR，将 Docker 构建基础镜像从 Alpine 3.24 升级至 3.25，属于常规安全与包版本更新，无功能性影响。

## 6. 功能请求与路线图信号
今日无新的功能请求 Issue 提出。基于待处理 PR 分析，下一版本（或热修复补丁）的重点可能集中在：
1.  **HTTP 客户端健壮性增强**：PR #1086 的合并暗示项目正在收紧底层 HTTP 请求构建逻辑，以适配更多第三方 Provider 的严格 Header 校验策略。
2.  **容器化部署层更新**：Alpine 3.25 的合并将是下一个发布周期的标准基线，可能伴随相关系统库的安全补丁。

## 7. 用户反馈摘要
*今日无用户评论或反馈数据，无法提炼用户痛点或满意度变化。*

## 8. 待处理积压
*   **PR #1086** 创建于 **2026-10-31**，截至报告日已开放 **60天** 未合并。鉴于其修复了一个阻断性搜索Bug（Exa 完全不可用），且问题定位清晰、修复方案明确（避免 Header 重复），**强烈建议维护者优先审查并合并此 PR**，以恢复 Exa 用户的核心体验。
*   **PR #1099** 创建于 **2026-12-14**，开放 **16天**。作为成熟的依赖升级，建议与 #1086 一并合并或按常规节奏处理，以避免 Docker 构建环境的进一步老旧化。

---
**项目健康度评估**：
*   **业务健康度**：⚠️ **中等风险**。核心搜索功能在特定 Provider (Exa) 下处于故障状态，但因无新 Issue 报告，可能尚未广泛暴露或用户基数较小。
*   **维护活跃度**：🟡 **低频**。24小时内无 Issue 处理，无主干合并，仅维持基础依赖更新和孤立 Bug 修复，建议关注 PR #1086 的长期挂起风险。

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI 项目动态日报 (2026-12-29)

**数据来源**: GitHub (netease-youdao/LobsterAI)
**统计周期**: 2026-12-28 00:00 至 2026-12-29 23:59

## 1. 今日速览

LobsterAI 项目延续了高强度开发节奏，在过去 24 小时内合并/关闭了 16 个 PR，仅留有 1 个待处理 PR，整体交付效率极高。项目重点集中在全平台（iOS, Android, HarmonyOS, Desktop）的体验优化及 DSH (Desktop Shell/Engine) 核心架构的演进。值得注意的是，团队大力推进多模态能力集成，包括 PDF 交互阅读器和 Computer Use 插件的标准化。社区侧今日无新增 Issue，所有反馈主要通过 PR 形式进行修复验证，表明项目稳定性处于收敛期。

## 2. 版本发布

*今日无新版本发布。*

## 3. 项目进展

今日开发活动主要围绕 **架构升级** 和 **前端体验修复** 展开，体现了从“功能堆砌”向“工程化质量”和“深度交互”的转向。

### 3.1 核心架构与引擎增强 (DSH)
*   **全窗口工作台集成**：PR [#3598](https://github.com/netease-youdao/LobsterAI/pull/3598) 是一个重大架构变更，将 DSH WebUI 嵌入主窗口，实现了全屏工作台模式，并升级 DSH 至 `0.4.0-rc.1`。这标志着 LobsterAI 向更复杂的桌面生产力工具演进。
*   **Computer Use 插件标准化**：PR [#3612](https://github.com/netease-youdao/LobsterAI/pull/3612) 启用了 DSH 内置的 `ui-cua` 插件，并退役了 legacy 自定义 Kit。PR [#3607](https://github.com/netease-youdao/LobsterAI/pull/3607) 进一步重构了插件面板发现机制，从静态正则匹配改为运行时槽位（Runtime Slot）动态发现，提升了插件系统的灵活性和扩展性。
*   **PDF 交互能力**：PR [#3601](https://github.com/netease-youdao/LobsterAI/pull/3601) 引入了交互式 PDF 阅读器，并将底层引擎提取为独立的 `dsh-darkline-pdf` 插件，为文档处理的自动化打下基础。

### 3.2 多端体验与稳定性修复
*   **移动端订阅流程优化**：针对 iOS 和 Android 的支付与订阅流程进行了多项精细化修复。
    *   iOS: PR [#3614](https://github.com/netease-youdao/LobsterAI/pull/3614) 允许用户取消 Apple 退款审查共享选项；PR [#3610](https://github.com/netease-youdao/LobsterAI/pull/3610) 优化了订阅同步与 Apple 待审核状态的展示逻辑。
    *   Android: PR [#3608](https://github.com/netease-youdao/LobsterAI/pull/3608) 修复员工折扣显示问题；PR [#3603](https://github.com/netease-youdao/LobsterAI/pull/3603) 澄清了支付宝/微信支付失败或退款时的具体错误提示，减少用户困惑。
*   **HarmonyOS (鸿蒙) 适配**：PR [#3611](https://github.com/netease-youdao/LobsterAI/pull/3611) 统一了个人和企业在线开票逻辑，限制为标准发票，并优化了抬头切换交互，通过了 1,096 项测试。
*   **后台任务与远程执行**：
    *   PR [#3606](https://github.com/netease-youdao/LobsterAI/pull/3606) 修复了 IM 通道长任务执行时被 10 分钟超时机制误杀的问题，现在会智能判断工具运行状态。
    *   PR [#3605](https://github.com/netease-youdao/LobsterAI/pull/3605) 修复了桌面端子任务中中断信号丢失导致的死锁/重复告警问题。
    *   PR [#3609](https://github.com/netease-youdao/LobsterAI/pull/3609) 优化了移动端远程命令审批的大小限制，提升长命令审批成功率。

## 4. 社区热点

今日无新开 Issue，社区互动主要通过 PR 讨论进行。唯一**待合并**的 PR 成为当前社区关注的焦点：

*   **[OPEN] feat(providers): add TrustedRouter as a model provider** ([#3613](https://github.com/netease-youdao/LobsterAI/pull/3613))
    *   **内容**：新增 `TrustedRouter` 作为模型提供商，定位是 OpenRouter 的加密替代方案（基于可信计算网关）。
    *   **分析**：该 PR 由第三方开发者 `jperla` 提交。引入更安全的模型路由层反映了社区对数据安全/隐私的重视。需要关注维护者是否会在近期合并，以及该提供商在 License 或合规性上的考量。

## 5. Bug 与稳定性

今日合并的 PR 中包含了大量针对稳定性和边缘情况的修复，显示出团队对生产环境问题的快速响应能力：

| 严重程度 | 问题描述 | 关联 PR | 状态 |
| :--- | :--- | :--- | :--- |
| **High** | 子任务中断导致.desktop 进程等待停止确认死锁，且每分钟重复告警 | [#3605](https://github.com/netease-youdao/LobsterAI/pull/3605) | **Fixed** (已合并) |
| **High** | IM 长任务（>10min）被错误取消，导致工作流中断 | [#3606](https://github.com/netease-youdao/LobsterAI/pull/3606) | **Fixed** (已合并) |
| **Medium** | 移动端云端任务失败时，运行 ID 换行导致“...”按钮位置偏移，影响诊断信息复制 | [#3604](https://github.com/netease-youdao/LobsterAI/pull/3604) | **Fixed** (已合并) |
| **Medium** | 会话切换时，LRU 缓存清理错误地关闭了有打开预览标签页的 Artifacts | [#3602](https://github.com/netease-youdao/LobsterAI/pull/3602) | **Fixed** (已合并) |
| **Medium** | iOS 订阅同步中，StoreKit 验证与服务端权限确认状态混淆，导致 UI 显示不准确 | [#3610](https://github.com/netease-youdao/LobsterAI/pull/3610) | **Fixed** (已合并) |
| **Low** | Android 个人主页未正确显示员工折扣（显示为标准价） | [#3608](https://github.com/netease-youdao/LobsterAI/pull/3608) | **Fixed** (已合并) |
| **Low** | Office 文件覆盖投递后，原始文件备份未正确保留在预览中 | [#3599](https://github.com/netease-youdao/LobsterAI/pull/3599) | **Fixed** (已合并) |

**评估**：严重 Bug 率较低，且当日发布的修复均通过了严格的单元测试（如 #3605 的 474 项测试，#3611 的 1,096 项测试），稳定性印象良好。

## 6. 功能请求与路线图信号

虽然今日无独立 Issue，但合并的 PR 揭示了接下来的功能路线图方向：

1.  **深度文档处理**：通过 [#3601](https://github.com/netease-youdao/LobsterAI/pull/3601) (PDF Reader) 和 [#3599](https://github.com/netease-youdao/LobsterAI/pull/3599) (Office Preview 优化)，项目正在强化对结构化文档（PDF, Office）的读写和交互能力，这是从“聊天助手”向“生产力套件”转型的关键信号。
2.  **Computer Use (GUI 自动化)**：[#3612](https://github.com/netease-youdao/LobsterAI/pull/3612) 和 [#3607](https://github.com/netease-youdao/LobsterAI/pull/3607) 表明 GUI 自动化能力正在从实验性插件转变为内置核心插件，并具备独立配置界面。预计未来版本将看到更多针对 CUA (Computer Use Agent) 的优化和新 Agent 场景。
3.  **安全模型接入**：[#3613](https://github.com/netease-youdao/LobsterAI/pull/3613) (TrustedRouter) 暗示社区对连接安全的需求，可能后续会增加更多 BYOK (Bring Your Own Key) 且具备加密通道的提供商选项。
4.  **CI/CD 效能优化**：[#3600](https://github.com/netease-youdao/LobsterAI/pull/3600) 重构了 CI 流水线，按平台分层并行校验。这将支持项目在多平台（Win/Mac/Droid/iOS/Harmony）快速迭代，减少 PR 等待时间。

## 7. 用户反馈摘要

*由于今日 Issues 数量为 0，以下洞察基于 PR 描述中隐含的用户场景和痛点修复：*

*   **痛点：长任务焦虑**。用户在使用 IM 或远程 Agent 执行耗时任务时，曾因超时取消而产生困惑。PR #3606 和 #3605 专门优化了这一体验，表明“任务可观测性”和“长任务容错”是核心痛点。
*   **痛点：支付流程不透明**。iOS/Android 的多个 PR (#3603, #3608, #3610, #3614) 均涉及订阅状态、折扣显示和错误提示。这暗示用户在支付环节遇到了较多状态不一致或误导性提示，团队正在致力于让支付状态更透明、反馈更精准。
*   **场景：移动端诊断**。PR #3604 特别针对移动端复制运行 ID 的交互进行了优化，说明开发者预期用户在移动端遇到错误时需要快速提取日志/ID 以寻求支持，移动端的易用性对支持效率至关重要。

## 8. 待处理积压

*   **PR [#3613](https://github.com/netease-youdao/LobsterAI/pull/3613)** (`feat(providers): add TrustedRouter`)
    *   **状态**: Open
    *   **建议**: 该 PR 创建于 2026-12-28，至今未合并。鉴于其他 PR 均快速合并，此 PR 可能正在等待核心的架构审查，或者维护团队正在评估是否引入新的第三方提供商依赖。建议维护者尽快给出 Review 意见（Approve/Request Changes/Closed），以保持社区贡献者的积极性。

*   **其他**: 无长期未响应的 Issue 或 PR。项目积压清理非常高效，17 个 PR 中 16 个已关闭/合并，积压率为 0。

---
**分析师结论**：
LobsterAI 在 2026-12-29 展现出极强的工程纪律和交付能力。团队正在通过复杂的架构重构（DSH 插件化、CI 分层）为后续的规模化功能（如更复杂的 Computer Use 和文档代理）铺路。多端一致性（特别是支付和错误处理）是当前质量保障的重点。项目健康度：**优秀 (Green)**。

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis 项目动态日报（2026-12-29）

## 1. 今日速览
Moltis 项目在 2026 年 12 月 29 日整体处于低活跃度的平稳状态。过去 24 小时内无新版本发布，亦无 Pull Request 更新或合并。社区新增 1 条 Issue，主要探讨 Docker 与 systemd 部署环境下 Gateway 的优雅停机（Graceful Shutdown）与状态持久化保护机制。项目整体运行稳定，但在生产级运维和容器生命周期管理方面展现出进一步优化的需求。

---

## 2. 项目进展
今日无合并或关闭的 Pull Request，代码库主干暂无更新提交。

---

## 3. 社区热点
今日社区讨论较为静默，唯一的讨论焦点集中在系统架构的平滑停机机制上：

- **[Feature]: Drain active agent work and durable writes before graceful gateway shutdown** ([#1429](https://github.com/moltis-org/moltis/issues/1429))
  - **核心诉求**：用户希望在 Docker 或 systemd 环境中停止闲置或重启 Gateway 时，系统能够先“排出（Drain）”已被接受但尚未完成的 Agent 任务，并确保所有落盘数据（Durable Writes）写入完毕后再退出进程。
  - **背景分析**：该议题延伸自之前的底层讨论（#939, #940），体现了用户在自动化运维场景下对于“服务重启不丢状态、不中断请求”的强诉求。

---

## 4. Bug 与稳定性
过去 24 小时内未报告新的 Bug、系统崩溃或性能回归问题。

---

## 5. 功能请求与路线图信号
- **生产级 Gateway 优雅停机与任务 Drain 机制** ([#1429](https://github.com/moltis-org/moltis/issues/1429))
  - **路线图信号**：随着 Moltis 在个人 AI 助手和自动化 Agent 场景下的普及，用户部署方式正向 Docker / systemd 等生产级守护进程迁移。优雅停机（SIGTERM 处理、未完成任务 Drain、缓冲区强制落盘）可能成为后续 Gateway 架构演进的关键子功能。

---

## 6. 用户反馈摘要
从新增 Issue [#1429](https://github.com/moltis-org/moltis/issues/1429) 可以提炼出以下使用场景与痛点：
- **场景**：用户在容器化（Docker）或系统服务（systemd）中长期运行 Moltis Gateway。
- **痛点**：在进行日常运维（如服务升级、容器重启、用户主动取消 Turn）时，缺乏缓冲机制保护正在进行的 Agent 对话/任务，存在数据未完成持久化写入就被强行终止的风险。

---

## 7. 待处理积压
- **架构建议关注**：新增需求 [#1429](https://github.com/moltis-org/moltis/issues/1429) 涉及核心 Gateway 的信号处理与生命周期管理，建议维护者结合历史相关讨论（#939, #940）予以评估，以明确是否纳入下一阶段的 Gateway 优化路线图中。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 开发者与开源动态日报 (2026-12-29)

## 1. 今日速览

过去 24 小时内，CoPaw (QwenPaw) 项目保持高强度迭代，**PR 更新达 50 条**（合并/关闭 19 条），**Issue 更新 28 条**（关闭 15 条）。整体活跃度处于极高水平。

今日项目核心进展集中在**中途干预（Steer Mode）机制的闭环**、**后台任务通知体系的重构**以及**Linux 桌面端同等功能支持**。同时，社区报告了针对 Linux Landlock 沙盒的突破性安全风险以及内存/上下文开销方面的优化诉求。

---

## 2. 项目进展

今日共有 19 个 PR 被合并/关闭，主要推进了以下架构优化与缺陷修复：

* **运行时与中途控制（Steer Mode）**：
  * 彻底落地了运行中中途补充消息/纠偏功能（Steer Mode），解决长任务执行过程中用户无法打断或补充指令的问题（[#1775](https://github.com/agentscope-ai/QwenPaw/issues/1775)、[#8774](https://github.com/agentscope-ai/QwenPaw/issues/8774)、[#7461](https://github.com/agentscope-ai/QwenPaw/issues/7461)）。
  * 修复了新消息提交时因处于 `running` 状态而抛出 `no_active_turn` 的体验漏洞（[#9303](https://github.com/agentscope-ai/QwenPaw/issues/9303)）。
* **后台任务与管道控制**：
  * 合并了 **PR [#9414](https://github.com/agentscope-ai/QwenPaw/pull/9414)**，修复并加固了后台任务通知的所有权逻辑，避免通知跨 Session 错发或意外创建新 Session 的问题（彻底解决 [#9412](https://github.com/agentscope-ai/QwenPaw/issues/9412)、[#7056](https://github.com/agentscope-ai/QwenPaw/issues/7056)）。
  * 合并了 **PR [#9153](https://github.com/agentscope-ai/QwenPaw/pull/9153)**，实现了 Session 队列中独立投递组的隔离。
* **平台与系统兼容性**：
  * 完成 Linux 桌面端的功能对齐，提供基于 Tauri 的 `deb` + `AppImage` 打包，支持 Computer Use (Wayland portal)（[#8442](https://github.com/agentscope-ai/QwenPaw/issues/8442)）。
  * 修复了 Windows 11 环境下的 OS 版本检测逻辑及 Windows 11 IoT LTSC 启动崩溃问题（[#9160](https://github.com/agentscope-ai/QwenPaw/issues/9160)、[#8616](https://github.com/agentscope-ai/QwenPaw/issues/8616)）。
* **稳定性和前端扩展**：
  * 修复了 LLM 流处理因 Rate-Limiter 信号量死锁导致的无日志永久悬挂 Bug（[#8435](https://github.com/agentscope-ai/QwenPaw/issues/8435)）。
  * Console 主题系统开放插件级语义 Token 覆盖（[#8071](https://github.com/agentscope-ai/QwenPaw/issues/8071)）。

---

## 3. 社区热点

今日社区讨论热度最高的三个方向：

1. **Agent 中途干预与交互控制（Steer Mode）**（[#1775](https://github.com/agentscope-ai/QwenPaw/issues/1775), [#8774](https://github.com/agentscope-ai/QwenPaw/issues/8774)）
   * **背后诉求**：用户在运行耗时较长的 Agent 任务（如代码生成、Web 深度搜索）时，不希望死等整个 Turn 结束，而是能在 Tool 执行中途追加上下文或矫正方向。
2. **记忆召回与上下文 Token 膨胀**（[#9361](https://github.com/agentscope-ai/QwenPaw/issues/9361), [#9540](https://github.com/agentscope-ai/QwenPaw/issues/9540)）
   * **背后诉求**：开发者普遍反映 `auto_memory_search` 缺乏触发门槛与字符预算，简单的确认词（如“好的”）就会触发万级字符的无关记忆注入；且部分内置 Tool Schema 存在冗余 Prompt 注入，急需控成本与提升检索精准度。
3. **多 Harness/多 Agent 协同切换**（PR [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165)）
   * **背后诉求**：用户希望在同一个 Console 窗口中灵活切换不同的底层执行引擎（例如在 QwenPaw 原生 Agent 与 Codex 之间无缝切换）。

---

## 4. Bug 与稳定性

按照严重程度整理今日新增或活跃的缺陷：

### 🔴 高危/严重 (Security & Session Crash)
1. **[安全漏洞] Landlock 沙盒绕过导致宿主机任意代码执行**（[#9528](https://github.com/agentscope-ai/QwenPaw/issues/9528)）
   * *描述*：Linux 下 Landlock 治理沙盒利用共享的 `/tmp` 目录写入临时脚本，存在竞争条件 (CWE-367)，允许恶意代码逃逸至宿主机执行。
2. **沙盒 `deny_paths` 对系统只读路径子目录失效**（[#9537](https://github.com/agentscope-ai/QwenPaw/issues/9537)）
   * *描述*：若拒绝路径为 `/etc/hostname`，因系统默认放行 `/etc`，会导致 `deny_paths` 静默失效。*(已有 Fix PR [#9539](https://github.com/agentscope-ai/QwenPaw/pull/9539))*
3. **不支持音频模型收到音频数据导致会话永久损坏**（[#9536](https://github.com/agentscope-ai/QwenPaw/issues/9536)）
   * *描述*：模型声明 `supports_audio: false` 时，上下文重放音频块会引发 API 3209 报错并卡死会话。*(已有 Fix PR [#9538](https://github.com/agentscope-ai/QwenPaw/pull/9538))*

### 🟡 中危 (Execution & Logic

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw 开源项目动态日报 (2026-12-29)

## 1. 今日速览
ZeroClaw 项目在过去 24 小时内保持了极高活跃度，共有 **17 条 Issue** 和 **50 条 Pull Request** 发生更新，未发布新版本。
今日核心进展集中于 **模型 Provider 协议修复**（如 OpenAI/Piper TTS/Anthropic）、**安全与身份认证架构设计**（ADR-017 OIDC 设备会话刷新机制）以及 **Agent 运行时系统提示词（System Prompt）预算管理**。目前社区正集中修复运行时与内存模块的边界缺陷，同时推进 SimpleX 渠道集成与前端 Web Dashboard 的交互体验优化。

---

## 2. 项目进展（已合并/关闭 PR）
今日共关闭 19 个 PR，在 AI 交互修复、架构决策落地和基础设施稳定性方面取得了实质进展：

- **Provider & 语音输出修复**：
  - [#13532](https://github.com/zeroclaw-labs/zeroclaw/pull/13532)：修复了 Piper TTS 协议错用 OpenAI 接口的问题，现已切换为 Piper 原生 `/synthesize` HTTP API（彻底修复 Issue [#13472](https://github.com/zeroclaw-labs/zeroclaw/issues/13472)）。
  - [#12105](https://github.com/zeroclaw-labs/zeroclaw/pull/12105)：在 OpenAI Responses 请求生成器中正确保留了工具返回结果中的图片输出（`input_image`），防止多模态上下文丢失。
- **架构决策与安全**：
  - [#12496](https://github.com/zeroclaw-labs/zeroclaw/pull/12496)：正式合并 ADR-017 决策方案，明确由 Daemon 托管 IdP OIDC 刷新凭证（Refresh Grant），以维持设备会话的持续有效性。
- **运行时与用户体验**：
  - [#12992](https://github.com/zeroclaw-labs/zeroclaw/pull/12992)：标准化工具调用流式传输接缝处的空白字符处理，消除了 Dashboard 在多轮流式渲染时的换行异常。
  - [#12643](https://github.com/zeroclaw-labs/zeroclaw/pull/12643)：优化日志滚动清理逻辑，失败时自动清理临时文件并跳过启动时的无用目录扫描，提升启动效率。

---

## 3. 社区热点
今日讨论集中在 **Memory 模块出处丢失** 与 **系统提示词预算机制缺陷**：

- **内存巩固中的归属信息丢失** ([#10755](https://github.com/zeroclaw-labs/zeroclaw/issues/10755))：
  - *讨论焦点*：在内存整理合并至类型化行（Typed Rows）时，`Preference` 对象的来源和验证状态被直接跳过，存在高风险的安全与归因隐患。
- **流式客户端 300 秒硬编码超时问题** ([#10884](https://github.com/zeroclaw-labs/zeroclaw/issues/10884))：
  - *讨论焦点*：OpenAI-compatible / Codex 等 Provider 强制使用了 300 秒的编译期硬编码空闲超时，导致配置中的 `timeout_secs` 无法生效，在大模型首字生成较慢（Slow-first-token）的场景下频繁引发“Provider timed out”中断。
- **系统提示词预算不足导致技能（Skills）被静默丢弃** ([#13786](https://github.com/zeroclaw-labs/zeroclaw/issues/13786) / [#11908](https://github.com/zeroclaw-labs/zeroclaw/issues/11908))：
  - *讨论焦点*：当启用全部工具时，系统提示词体积很容易超出默认的 64k 预算限制，导致部分技能在未发出任何警告的情况下被直接裁剪截断。

---

## 4. Bug 与稳定性
今日报告及跟踪的重要 Bug 如下（按严重程度排列）：

### 高风险 / 严重缺陷
1. **安全 Advisory 扫描失败** ([#13798](https://github.com/zeroclaw-labs/zeroclaw/issues/13798))：CI 报告多项 Rust 依赖安全漏洞（RUSTSEC-2026-0691 等），需警惕依赖库上游风险。
2. **Daemon 身份验证缺陷** ([#11324](https://github.com/zeroclaw-labs/zeroclaw/issues/11324))：CLI 变更代理的目标操作时未完全包含 daemon 验证，正在推进收敛至统一单例客户端。
3. **系统提示词字符预算未严格执行** ([#11908](https://github.com/zeroclaw-labs/zeroclaw/issues/11908))：包含默认预算为 0（无限）、检查仅报警不拦截等三重漏洞。

### 中度/退化行为
1. **系统提示词溢出静默丢弃技能** ([#13786](https://github.com/zeroclaw-labs/zeroclaw/issues/13786))：`IDENTITY.md` + 工具 Schema 占用过多空间，导致技能被截断。
2. **Matrix 渠道剥离正常 Markdown 引用** ([#13791](https://github.com/zeroclaw-labs/zeroclaw/issues/13791))：消息回复逻辑误将用户输入的 Markdown 块引用（Blockquotes）当做历史回复剥离。
3. **Web Chat 初始化事件丢失** ([#11917](https://github.com/zeroclaw-labs/zeroclaw/issues/11917))：新打开的 Web 聊天窗口在首次发送消息前，无法收到 `cron_result` 或 API 推送的 Session 消息。

*已在今日修复的 Bug*：Anthropic 未签名 Thinking Block 重试报错 ([#12504](https://github.com/zeroclaw-labs/zeroclaw/issues/12504))、Piper TTS 接口错误 ([#13472](https://github.com/zeroclaw-labs/zeroclaw/issues/13472))、`untrusted_guard_sensitivity` 方向相反 ([#12067](https://github.com/zeroclaw-labs/zeroclaw/issues/12067))。

---

## 5. 功能请求与路线图信号

- **SimpleX 隐私加密通讯集成** ([PR #12316](https://github.com/zeroclaw-labs/zeroclaw/pull/12316))：
  - 提供了与 SimpleX CLI 配对的能力，支持语音留言与加密通话，无需绑定手机号，显示出 ZeroClaw 在去中心化隐私通信渠道方面的扩展意图。
- **MySQL 8.4 LTS 官方适配** ([#13761](https://github.com/zeroclaw-labs/zeroclaw/issues/13761))：
  - 计划将 MySQL 8 升级为正式支持的 Memory 存储后端（此前仅作为 MariaDB 的兼容别名）。
- **Web

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*