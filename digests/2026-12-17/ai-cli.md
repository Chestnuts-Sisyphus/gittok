# AI CLI 工具社区动态日报 2026-12-17

> 生成时间: 2026-12-17 01:12 UTC | 覆盖工具: 9 个

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenAI Codex](https://github.com/openai/codex)
- [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- [GitHub Copilot CLI](https://github.com/github/copilot-cli)
- [Kimi Code CLI](https://github.com/MoonshotAI/kimi-cli)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Pi](https://github.com/badlogic/pi-mono)
- [Qwen Code](https://github.com/QwenLM/qwen-code)
- [DeepSeek TUI](https://github.com/Hmbown/DeepSeek-TUI)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## 横向对比



---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

**Claude Code Skills Community Hot‑Spot Report**  
*Data cutoff 2026‑12‑17 – GitHub anthropics/skills*

| # | Skill (PR) | 功能简介 | 社区热议点 | 当前状态 |
|---|------------|----------|-----------|----------|
| **1** | #1742 `mcp-builder` | 兼容 `mcp>=2` 的 HTTP Client 生成器；支持自定义 Header 与流式调用 | 兼容性修复、`streamable_http_client` 重命名导致的兼容性问题 | **Open** |
| **2** | #1245 `notion‑spec‑to‑implementation` + `quantitative‑resume‑auditor` | 将 Notion 规格自动拆解为可执行任务；评估简历的定量指标 | 需求量大、实用性高（产品/技术规范→任务） | **Open** |
| **3** | #1771 `proofcore‑contract‑auditor` | 静态分析 Solidity / Rust 合约；在 TON 上锚定零存储 Merkle 证明 | Web3 开发者社区活跃、对安全审计工具需求高 | **Open** |
| **4** | #1703 `md2video‑audio` | 通过 Marp → MP4 + 语音合成生成专业视频 | 视觉化内容快速迭代、教育/培训需求旺盛 | **Open** |
| **5** | #525 `pyxel` | 用 Python Pyxel 开发、调试、测试复古 2D 游戏 | 低代码游戏原型、教育项目 | **Open** |
| **6** | #1980 `webapp‑testing` | 解决 `with_server.py` 的 `shell=True` 注入风险 | 安全审计、持续集成安全需求 | **Open** |
| **7** | #1792 `docx` | 报告 LibreOffice 超时、验证输出无修订痕迹 | 文档处理工具链可靠性 | **Open** |
| **8** | #1730 `academy‑guide` | 替换已失效的文档链接 | 文档维护与链接可用性 | **Open** |

> **Top‑8 Skills** (by discussion volume & practical impact)  
> All 8 PRs are still open and actively discussed—suggesting imminent merges.

---

### 1. 热门 Skills 排行  
| Rank | Skill | 主要功能 | 讨论热点 | 状态 |
|------|-------|----------|----------|------|
| 1 | #1245 | Notion 规格 → 任务 + 简历量化 | 需求“从产品描述直接落地” → 任务生成 | Open |
| 2 | #1771 | Solidity/Rust 合约审计 + TON Merkle | Web3 安全 + 区块链交互 | Open |
| 3 | #1703 | Markdown → 视频 + 语音合成 | 低门槛视频制作 | Open |
| 4 | #525 | Pyxel 游戏开发 | 复古游戏原型 | Open |
| 5 | #1742 | MCP 兼容性修复 | 生态互操作性 | Open |
| 6 | #1980 | Shell 注入修复 | 安全最佳实践 | Open |
| 7 | #1792 | DOCX 处理优化 | 文档完整性 | Open |
| 8 | #1730 | 文档链接更新 | 维护可用性 | Open |

> **注**：PRs 目前均为 `open`，讨论频繁且更新活跃，预期在下月内完成合并。

---

### 2. 社区需求趋势  
从 Issues（前 15 条）可归纳出 5 大需求方向：

| 方向 | 关键需求 | 代表 Issue |
|------|----------|-----------|
| **A. 安全与信任** | 防止社区技能被误认为官方、避免注入/ XSS | #492、#1394 |
| **B. 组织协同** | 内部共享技能库、一次性安装 | #228 |
| **C. 触发可靠性** | 评估工具的触发率、并行工作导致错误 | #556、#1352 |
| **D. 文档 & 代码质量** | 自动化文档生成、修订检查、语法审计 | #1792、#1487、#189 |
| **E. 自动化与集成** | 流程自动化、CI/CD、测试生成 | #1976、#1975、#2019 |

> **趋势总结**：社区最期待的技能方向是“**自动化工作流与安全可靠的触发机制**”，即把“**代码/文档生成 + 触发精确性 + 安全审核**”整合在同一工具链中。

---

### 3. 高潜力待合并 Skills  
| PR | 说明 | 为什么值得关注 |
|----|------|----------------|
| #1245 | Notion 规格 → 任务 + 简历量化 | 需求量大，使用场景广 |
| #1771 | ProofCore 合约审计 | Web3 生态热度高，安全需求迫切 |
| #1703 | md2video‑audio | 低代码视频/培训内容受众广 |
| #525 | Pyxel | 开源游戏原型社区活跃 |
| #1742 | MCP 兼容性 | 生态互操作性基础设施 |
| #1980 | webapp‑testing 安全 | 触发器安全是持续集成必备 |

> 以上 PR 均在 **active review** 阶段，评论热度高，社区对其完成度与功能期待值很高。

---

### 4. Skills 生态洞察  
> **社区最集中诉求**：**“让技能更安全、更易触发、更能在组织内部共享，且能自动化从需求到代码/文档的整个工作流。”**

> 关键词：安全、触发率、组织协同、自动化、文档/代码质量。  

---

#### 参考链接

- PRs:  
  - #1742: <https://github.com/anthropics/skills/pull/1742>  
  - #1245: <https://github.com/anthropics/skills/pull/1245>  
  - #1771: <https://github.com/anthropics/skills/pull/1771>  
  - #1703: <https://github.com/anthropics/skills/pull/1703>  
  - #525: <https://github.com/anthropics/skills/pull/525>  
  - #1980: <https://github.com/anthropics/skills/pull/1980>  

- Issues:  
  - #492: <https://github.com/anthropics/skills/issues/492>  
  - #228: <https://github.com/anthropics/skills/issues/228>  
  - #556: <https://github.com/anthropics/skills/issues/556>  
  - #1385: <https://github.com/anthropics/skills/issues/1385>  
  - #1143: <https://github.com/anthropics/skills/issues/1143>  
  - #1352: <https://github.com/anthropics/skills/issues/1352>  
  - #189: <https://github.com/anthropics/skills/issues/189>  
  - #1487: <https://github.com/anthropics/skills/issues/1487>  
  - #1120: <https://github.com/anthropics/skills/issues/1120>  
  - #1394: <https://github.com/anthropics/skills/issues/1394>  

> 本报告基于当前 PR 与 Issue 的讨论量与内容聚合，供 Claude Code 社区决策与优先级规划之用。

---

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报

**日期**: 2026-12-17  
**分析师**: AI 开发工具技术分析师

---

## 1. 今日速览

GitHub Copilot CLI 发布了 **v1.0.129** 版本，重点修复了 Windows AppContainer 中的权限错误，并增强了 MCP (Model Context Protocol) 沙箱环境下的计算机使用模式控制。社区活跃度持续高涨，过去24小时内共有 37 个 Issues 更新，主要围绕 **Windows 平台兼容性**、**MCP 沙箱机制** 以及 **新模型 (GPT-6.3 Astra)** 的音频附件支持。

---

## 2. 版本发布

### **v1.0.129** (2026-12-16 发布)

**新增功能:**
*   **技能与 MCP 配置加载**：现在支持从 `.copilot/skills/` 加载项目技能，并从 `.copilot/mcp-config.json` 加载 MCP 服务器，增强了对受信任工作区的支持。

**修复问题:**
*   **Windows 权限修复**：修复了当 Copilot CLI 在 Windows AppContainer 中启动 PowerShell 或 Git 时出现的 "Access is denied" 错误。
*   **建议恢复命令**：修复了建议的恢复命令未正确反映权限状态的问题。

### **v1.0.128-2** (2026-12-16 发布)

**新增功能:**
*   **Agent Plugins 1.1 支持**：引入了可移植的钩子和技能，以及 MCP 配置文件和扩展。
*   **多媒体附件支持**：在使用 GPT-6.3 Astra 模型时，支持附加 WAV、MP3、M4A、WebM 和 Ogg 格式的音频文件到提示词中。

**改进项:**
*   **设备策略体验**：优化了在设备策略下 Copilot CLI 加载设置后的切换体验。

---

## 3. 社区热点 Issues (Top 10)

以下是过去24小时内评论数最高或状态最关键的前 10 个 Issues：

**1. #5611: OSX 上 Microsoft Entra 登录窗口无法输入 (17 comments)**
*   **重要性**: 🔴 严重 - 影响核心登录流程
*   **详情**: 在 macOS 上使用 `/login` 选择组织时，Entra 登录窗口虽然显示光标，但键盘输入和粘贴均失效，导致用户无法完成登录。
*   **链接**: [Issue #5611](https://github.com/github/copilot-cli/issues/5611)

**2. #5591: Windows 凭据管理器崩溃 (5 comments)**
*   **重要性**: 🔴 严重 - 阻塞系统其他应用
*   **详情**: Copilot CLI 在 Windows 上疯狂写入 `copilot-mcp-oauth` 和 `copilot-keychain-chunk` 凭据，导致 Windows 凭据管理器满载，其他应用（如 `az devops login`）无法写入凭据。
*   **链接**: [Issue #5591](https://github.com/github/copilot-cli/issues/5591)

**3. #5774: 1.0.128 版本回归：Plugin skills 加载失败 (1 comment, 2 👍)**
*   **重要性**: 🟡 功能回归 - 影响插件生态
*   **详情**: 升级到 1.0.128 后，Agent Plugins 中的技能在加载时因为 `SKILL.md` 前言使用了 VS Code 文档中定义的字段（如 `user-invocable`）而报错。
*   **链接**: [Issue #5774](https://github.com/github/copilot-cli/issues/5774)

**4. #5788: 原生视频输入与理解支持 (0 comments, 新 issue)**
*   **重要性**: 🟢 新功能提案
*   **详情**: 建议扩展 GPT-6.3 Astra 的能力，支持通过 `--attachment` 附加 MP4 文件，实现同步音频视频的联合理解。
*   **链接**: [Issue #5788](https://github.com/github/copilot-cli/issues/5788)

**5. #5771: Windows Entra 登录 AADSTS65002 错误 (2 comments)**
*   **重要性**: 🟡 平台兼容性
*   **详情**: 在 Windows 上使用 Copilot CLI 1.0.127 时，Entra ID 登录失败，报错要求 Microsoft Graph Token，且被 Entra 拒绝。
*   **链接**: [Issue #5771](https://github.com/github/copilot-cli/issues/5771)

**6. #5783: Assisted Permissions 在 Autopilot 模式下拒绝已批准操作 (0 comments)**
*   **重要性**: 🟡 交互逻辑 Bug
*   **详情**: 在 autopilot 模式下，即使之前在聊天中批准过，Assisted Permissions 依然会拦截已批准的操作，且无法再次批准。
*   **链接**: [Issue #5783](https://github.com/github/copilot-cli/issues/5783)

**7. #5782: Intel Mac 二进制启动失败 (0 comments)**
*   **重要性**: 🟡 旧硬件兼容性
*   **详情**: 升级到 1.0.128 后，Intel Mac 用户报错 `unsupported thread-local, larger than 4GB`，导致无法启动。
*   **链接**: [Issue #5782](https://github.com/github/copilot-cli/issues/5782)

**8. #5778: 实时显示完整推理过程 (0 comments)**
*   **重要性**: 🟢 UI/UX 改进
*   **详情**: 用户希望推理过程在流式输出时能占据全宽显示，而不是像现在这样每次只滚动 4 行，导致其他内容被挤出视野。
*   **链接**: [Issue #5778](https://github.com/github/copilot-cli/issues/5778)

**9. #5785: 管理员设置的提示过于频繁 (0 comments)**
*   **重要性**: 🟢 用户体验优化
*   **详情**: 每次新会话都显示 "由于管理员设置使用 Copilot Fusion 模型" 的提示过于冗余，建议允许用户关闭此提示。
*   **链接**: [Issue #5785](https://github.com/github/copilot-cli/issues/5785)

**10. #5781: Linux NFSv4 下 MCP 配置读取失败 (0 comments)**
*   **重要性**: 🟡 跨平台存储兼容性
*   **详情**: 在 NFSv4 网络文件系统上，MCP 配置的读写操作因 flock 锁机制失败，导致 1.0.128 版本无法正常工作。
*   **链接**: [Issue #5781](https://github.com/github/copilot-cli/issues/5781)

---

## 4. 重要 PR 进展

*过去24小时内无新的 Pull Requests 更新。*

---

## 5. 功能需求趋势

从 Issues 数据分析，社区关注点主要集中在以下三个方向：

1.  **MCP (Model Context Protocol) 生态与沙箱**:
    *   社区对 MCP 的集成度要求极高，不仅关注连接稳定性（如 #5366, #5591），还关注沙箱环境下的安全隔离与权限控制（如 #5777, #5776）。
    *   **趋势**: MCP 正在从“可选插件”向“核心架构”演进，社区急需更稳定的本地服务器检测机制（#2107）和更好的错误反馈（#568）。

2.  **Windows 平台适配性**:
    *   Windows 相关 Issues 占比显著，主要集中在 AppContainer 权限、凭据管理器泄漏、以及进程管理（如 tgrep 进程风暴 #5734）。
    *   **趋势**: 随着 Copilot CLI 在企业环境 Windows 机器上的普及，对沙箱机制（AppContainer）、权限管理和 Windows 特定 API（如 Roslyn LSP）的兼容性成为了瓶颈。

3.  **新模型 (GPT-6.3 Astra) 能力扩展**:
    *   1.0.128 引入了 Astra 模型，社区立即反馈了功能缺口，特别是**多媒体支持**（#5788 提议视频输入，#4735 提议音频/推理折叠显示）。
    *   **趋势**: 模型能力的提升需要 CLI 工具层快速跟进，从单纯的文本交互转向多模态理解。

---

## 6. 开发者关注点

*   **性能与资源管理**: `tgrep` 在 Windows 上的进程创建风暴（#5734）和凭据管理器的无限增长（#5591）是高频痛点，严重影响开发效率。
*   **跨平台一致性**: Intel Mac 用户在 1.0.128 升级后的崩溃问题，以及 Linux NFS 环境下的配置锁问题，暴露了底层库在不同操作系统文件系统和环境下的脆弱性。
*   **多模态交互**: 开发者期待更丰富的输入方式，包括视频理解（#5788）和更直观的推理过程可视化（#5778）。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报
**日期：** 2026-12-17  
**数据来源：** [anomalyco/opencode](https://github.com/anomalyco/opencode)

---

## 1. 今日速览
- **多服务器隔离修复爆发：** 今日 PR 活跃度极高，主要聚焦于修复多服务器环境下数据泄漏问题，涵盖会话、通知、文件树等核心模块。
- **桌面端稳定性提升：** 针对 Windows 和 Linux 平台的崩溃、渲染问题及后台进程管理进行了大量底层优化。
- **MCP 与 Free Tier 热点：** Model Context Protocol (MCP) 相关的认证与参数丢失问题引发大量讨论，同时 Free Tier 限制问题持续占据 Issue 评论区榜首。

---

## 2. 版本发布
无。

---

## 3. 社区热点 Issues

### 🔥 热门 Free Tier 争议
**#59387 Free tier issues: read this first** (478 👍)
- **重要性：** 排行第一的 Issue，直接涉及大量免费用户的日常使用体验。
- **摘要：** 用户反馈免费额度超限提示、重置时间不生效、桌面版报错等问题。
- **状态：** 开放中。

### 🛠️ 核心功能缺失
**#64073 [FEATURE]: Restore Foreground Subagent Execution** (50 👍)
- **重要性：** v2 版本核心能力恢复，涉及多智能体并发执行。
- **摘要：** 请求恢复前台子代理执行功能，此前可能因架构调整被移除或受限。
- **状态：** 开放中。

### 📁 体验优化
**#55446 desktop/web: group sidebar sessions by project** (31 👍)
- **重要性：** 用户界面 (UI) 体验核心改进，提升多项目管理效率。
- **摘要：** 请求侧边栏按项目分组显示会话，类似 Codex 的视图。
- **状态：** 开放中。

### 🐛 严重 Bug 反馈
**#52941 desktop: file tree and preview pane show stale file contents** (20 👍)
- **重要性：** 编辑器核心同步问题，导致用户看到过时代码。
- **摘要：** Agent 编辑文件后，文件树和预览面板不更新，关闭重开仍显示旧内容。
- **状态：** 开放中。

**#70853 shell: a command moved to the background...** (4 👍)
- **重要性：** 后台命令管理机制缺陷，导致资源浪费。
- **摘要：** 超时命令被移至后台后，每 15 秒重新运行一次，消耗大量 CPU。
- **状态：** 开放中。

---

## 4. 重要 PR 进展

### 🔧 服务器隔离与稳定性 (Hona)
**#71911 fix(desktop,restore): server-scope offline copies**
- **内容：** 修复跨服务器会话时，离线转录副本和预览状态混淆的问题。
- **状态：** 开放。

**#71915 fix(desktop,subagents): server-scope shells**
- **内容：** 后台 Shell、跟随器、活动气泡现在仅作用于其所属服务器，防止状态泄漏。
- **状态：** 开放。

**#71907 fix(desktop): isolate queue drafts, undo**
- **内容：** 队列草稿、删除项撤销、引用评论及 UTF-8 光标偏移不再跨服务器泄漏。
- **状态：** 开放。

### 🚀 MCP 与会话管理
**#71903 fix(mcp): avoid refreshing OAuth tokens**
- **内容：** 修复会话销毁时 OAuth 刷新令牌可能丢失的问题，关闭 #71902。
- **状态：** 开放。

**#71919 feat(session): persist snoozedUntil**
- **内容：** 新增会话“暂停”功能的持久化支持，允许用户推迟会话。
- **状态：** 开放。

**#71920 feat(desktop): add session snoozing to Desktop Inbox**
- **内容：** 在桌面端收件箱侧边栏集成会话暂停功能。
- **状态：** 开放。

### 🐛 修复与重构
**#71912 feat(core): compact on model switches**
- **内容：** 增加模型切换时的上下文压缩功能，优化长对话性能。
- **状态：** 开放。

**#71906 fix(desktop): guard files UTF-8 links**
- **内容：** 修复桌面端文件面板在处理非 ASCII 字符（如日文、中文）时可能崩溃的问题。
- **状态：** 开放。

---

## 5. 功能需求趋势

1.  **多项目管理与视图优化** (Issue #55446)
    - 社区强烈希望桌面端和 Web 端支持按项目分组会话，以提升在复杂项目中的导航效率。

2.  **子代理与并发执行** (Issue #64073)
    - v2 版本下，前台子代理执行的稳定性与恢复是开发者关注的重点，涉及多 Agent 协作能力。

3.  **会话生命周期管理** (Issue #67642)
    - `/goal` 命令目前仅支持单目标，社区请求支持多目标队列，以便在单会话中规划多个任务。

4.  **移动端体验改进** (Issues #71892, #71893)
    - Android 平台的 RTL 文本渲染、光标定位问题阻碍了移动端的高效编辑。

5.  **模型与上下文管理** (Issue #63099)
    - 性能优化需求集中在减少不必要的正则编译和上下文溢出处理上。

---

## 6. 开发者关注点

- **数据隔离与并发安全：** 多服务器环境下的数据竞争、状态泄漏是当前开发中的最大痛点。Hona 发起的一系列 PR 旨在通过严格的 ServerKey 作用域隔离来解决此问题。
- **平台兼容性：** Linux 和 Windows 平台的特定 Bug（如崩溃、渲染、命令后台重跑）修复是桌面端开发的重心。
- **MCP 协议集成：** 随着 Model Context Protocol 的普及，OAuth 认证流程中的 Token 生命周期管理和参数传递可靠性成为关键议题。
- **Free Tier 体验：** 免费用户的额度管理、重置逻辑和错误提示直接影响社区留存率，是产品维护的高优先级事项。

---

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报 (2026-12-17)

**数据来源**: github.com/badlogic/pi-mono

---

### 1. 今日速览
今日社区活跃度极高，共处理了 **18 个 Pull Requests** 和 **30 个 Issues**。核心亮点包括：Windows 平台终端支持取得重大突破（PR #13225, #13261），Canvas 协作白板功能完成 5/5 的开发（PR #13249-13254），以及针对 Docker 容器化部署的多个关键修复。同时，针对 Google AI 决策模型、GitHub Copilot 成本计算等新特性的支持请求也在持续推进。

---

### 2. 版本发布
*   **无新版本发布**（当前为活跃开发阶段）

---

### 3. 社区热点 Issues (Top 10)

1.  **#7547 [Windows] sink-thread How do you use Pi on windows?**
    *   **重要性**: Windows 生态支持的关键讨论。该 Issue 询问如何在 Windows 上正确使用 Pi，指出当前存在多种运行方式，社区需要明确开发优先级。
    *   **反应**: 获得了 104 条评论，热度极高，是 Windows 用户最关注的问题。

2.  **#8643 Bedrock: OpenAI models reject images nested in toolResult.content**
    *   **重要性**: 多模态功能 Bug。修复后端将图片工具结果提升为用户内容块时，OpenAI 模型报错的问题。
    *   **反应**: 获得 19 条评论，12 个点赞，涉及复杂的后端适配逻辑。

3.  **#8810 [bug] Extension-registered providers: fresh sessions ignore defaults**
    *   **重要性**: 扩展插件稳定性问题。扩展注册的 Provider 在新会话中默认模型不生效，导致会话静默切换到其他模型。
    *   **反应**: 获得社区关注，且已对应修复 PR #13263。

4.  **#7010 Normalize optional object tool schemas for OpenAI-compatible providers**
    *   **重要性**: API 适配层优化。OpenAI 兼容提供商的 JSON Schema 标准化问题，影响工具调用的稳定性。
    *   **反应**: 获得开发者关注，涉及类型系统的底层改造。

5.  **#12779 [bug, durable] Pi-Durable returns misleading error when authentication is missing**
    *   **重要性**: 长久化会话的错误提示体验。当缺少 API Key 时，错误信息误导用户以为是 Provider 配置问题。
    *   **反应**: 3 条评论，用户反馈该 Bug 影响调试效率。

6.  **#12924 [inprogress] Support environment variables in baseUrl (in models.json)**
    *   **重要性**: 环境管理便利性。允许在 `models.json` 中使用环境变量引用 `baseUrl`，解决多环境配置痛点。
    *   **反应**: 1 条评论，处于进行中状态。

7.  **#13255 [bug, untriaged] Fullscreen mode loses scroll position when the terminal is resized**
    *   **重要性**: TUI 交互体验。全屏模式下调整终端窗口大小会导致阅读位置丢失，影响长对话阅读体验。
    *   **反应**: 1 条评论，属于 TUI 层面的交互 Bug。

8.  **#13258 [OPEN] pi-durable: support durable extension work at run boundaries**
    *   **重要性**: Durable 扩展生命周期。希望在运行开始或结束（包括失败/停止）时，Durable 扩展都能执行工作。
    *   **反应**: 0 评论，新提出的需求，涉及扩展架构的边界控制。

9.  **#13233 [CLOSED] fdclone on Debian/Ubuntu hijacks the TTY**
    *   **重要性**: 命令行工具冲突。Debian/Ubuntu 系统上 `fd` 命令冲突导致 TUI 无法启动。
    *   **反应**: 1 条评论，属于环境兼容性问题。

10. **#13262 [CLOSED] p4 doesn't start in linux sandboxed environment (bubblewrap)**
    *   **重要性**: 容器化部署。在 bubblewrap 沙箱环境中，因 `/etc/pi` 目录权限问题导致启动失败。
    *   **反应**: 1 条评论，解决了容器化场景下的权限问题。

---

### 4. 重要 PR 进展 (Top 10)

1.  **#13225 [CLOSED] feat(env,p4): terminals and kept terminals on Windows through ConPTY**
    *   **内容**: 通过 ConPTY 和捆绑的 Console Host 解决了 Windows 平台终端缺失的问题，这是 Windows 支持的里程碑。
    *   **状态**: 已合并。

2.  **#13261 [CLOSED] fix(env,p4): Windows terminals review follow-ups**
    *   **内容**: PR #13225 的跟进，通过多模型代码审查优化了 Windows 终端实现的对称性和代码结构。
    *   **状态**: 已合并。

3.  **#13249 - #13254 [CLOSED] feat(p4): Canvas 3/5 - 5/5 (The Board View & Tools)**
    *   **内容**: **Canvas 协作白板功能系列 PR**。完成了白板视图、实时协作（跟随视图）、撤销/重做、工具卡片等所有 5 个模块的开发。
    *   **状态**: 已合并。

4.  **#13260 [CLOSED] fix(durable): a stopped message with no text... is not the answer**
    *   **内容**: 修复了 Durable 在生成空文本且无工具调用时，错误地将空消息提交为答案的 Bug。
    *   **状态**: 已合并 (Issue #13259 的修复)。

5.  **#13234 [CLOSED] feat(coding-agent): run ACPv2 agents as selectable virtual models**
    *   **内容**: 允许将 ACPv2 代理作为可选择的虚拟模型暴露给扩展，支持请求范围流式传输和空闲边界提交。
    *   **状态**: 已合并。

6.  **#13248 [CLOSED] Handle "cost" attribute of GH Copilot API responses**
    *   **内容**: 修复了 GitHub Copilot API 返回的 `cost` 属性被忽略的问题，支持显示 AIC 使用量。
    *   **状态**: 已合并。

7.  **#13246 [CLOSED] [untriaged] pi update --extensions asks the registry for @latest...**
    *   **内容**: 修复了 `pi update --extensions` 在处理本地 `file:` 依赖时，错误地向 npm registry 请求 `@latest` 导致 404 的问题。
    *   **状态**: 已合并。

8.  **#13244 [CLOSED] Let Pi keep its runtime files out of the agent directory**
    *   **内容**: 引入 `PI_STATE_DIR` 环境变量，允许 Pi 将运行时文件（如 `models-store.json`）存储在非 Agent 目录中。
    *   **状态**: 已合并。

9.  **#13237 [CLOSED] feat(p4): notes removed, taken over by Markdown documents**
    *   **内容**: 废弃旧的 Notes 插件，将其功能整合到 Markdown 文档系统中。
    *   **状态**: 已合并。

10. **#13231 [CLOSED] Support image detail for OpenAI completions and responses**
    *   **内容**: 允许在发送图片给 OpenAI 模型时，指定 `image_url.detail` 参数（low/high/original/auto）。
    *   **状态**: 已合并。

---

### 5. 功能需求趋势

*   **协作与可视化**: **Canvas 协作白板** 是目前最显眼的功能趋势，社区在密集地讨论和开发多人实时绘图和文档查看功能。
*   **Windows 生态支持**: Windows 平台的终端支持和 TUI 体验成为高优先级需求，多个 Issue 和 PR 集中解决 ConPTY、TTY 捕获和沙箱兼容性问题。
*   **容器化与部署**: 社区对容器化部署（Docker/Bubblewrap）的稳定性关注增加，涉及权限管理、环境变量隔离等底层配置。
*   **多模态与模型适配**: 社区持续关注新模型的支持（如 Google Decision API、Fireworks Anthropic Messages）以及图片、工具调用的标准化。

---

### 6. 开发者关注点

*   **稳定性与错误提示**: 开发者非常在意 "Silent Failures"（静默失败）和误导性的错误信息（如 #12779），希望看到更清晰的调试信息。
*   **性能优化**: **Keystroke latency grows with retained context size** (Issue #13230) 提示了在长会话下 TUI 的性能瓶颈，特别是保留上下文过大时的输入延迟。
*   **扩展架构**: 扩展的 Provider 注册、生命周期管理（如 Durable 的 run boundaries）以及 MCP 工具的枚举类型支持是架构层面的关注点。
*   **本地化开发体验**: 如何在本地开发环境、沙箱环境以及 Windows 环境下保持一致的体验是高频痛点。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期：** 2026-12-17  
**数据来源：** GitHub [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)

---

## 1. 今日速览
今日社区动态聚焦于 **CI/CD 稳定性** 和 **Web Shell 交互体验优化**。尽管核心版本未更新，但针对托管代理性能优化、会话管理延迟降低以及 Web Shell 面板搜索与过滤功能的 Feature Request 引发了大量关注。同时，多个关于 CI 失败和磁盘泄漏的严重 Bug 正在修复中。

---

## 2. 版本发布
**无新版本发布。**

---

## 3. 社区热点 Issues
**1. #14724 Main CI 失败：Managed Agent gate — 无测试识别（评论数：792）**
*   **重要性：** 🔴 **严重**。这是目前讨论度最高的问题，严重阻塞主分支的 CI 流水线。由于无法识别测试，导致构建失败，影响所有后续开发。
*   **状态：** 开放
*   **链接：** [QwenLM/qwen-code Issue #14724](https://github.com/QwenLM/qwen-code/issues/14724)

**2. #18603 ECS Runner 磁盘泄漏问题（评论数：7）**
*   **重要性：** 🔴 **严重**。影响服务器基础设施稳定性。报告指出 `hz7-hz11` 缺少清理服务，导致容器堆积，曾导致根目录磁盘 100% 满（114G），威胁系统可用性。
*   **状态：** 开放
*   **链接：** [QwenLM/qwen-code Issue #18603](https://github.com/QwenLM/qwen-code/issues/18603)

**3. #20215 性能优化：减少 Java ↔ Hosted Harness 通道的 SQL 成本（评论数：13）**
*   **重要性：** 🟡 **重要**。针对托管代理的性能优化提案，旨在减少每轮对话中的数据库交换开销，提升高频对话场景下的吞吐量。
*   **状态：** 已关闭
*   **链接：** [QwenLM/qwen-code Issue #20215](https://github.com/QwenLM/qwen-code/issues/20215)

**4. #14918 Web Shell 失败请求显示异常（评论数：9）**
*   **重要性：** 🟡 **重要**。UI Bug。托管代理请求失败时，在 Web Shell 顶部显示原始错误文本，缺乏上下文和请求 ID，严重影响用户体验。
*   **状态：** 已关闭
*   **链接：** [QwenLM/qwen-code Issue #14918](https://github.com/QwenLM/qwen-code/issues/14918)

**5. #14215 自托管模型上下文不可变性（评论数：8）**
*   **重要性：** 🟡 **重要**。针对低速度自托管环境的性能优化提案，建议通过上下文不可变性来减少 Prompt 处理开销，提升模型响应速度。
*   **状态：** 开放
*   **链接：** [QwenLM/qwen-code Issue #14215](https://github.com/QwenLM/qwen-code/issues/14215)

**6. #16184 自动记忆目录修剪策略（评论数：5）**
*   **重要性：** 🟡 **中**。针对用户反馈的 "Always-on-context > 10K" 警告及实际操作痛点的产品级改进建议，旨在解决记忆库管理混乱的问题。
*   **状态：** 开放
*   **链接：** [QwenLM/qwen-code Issue #16184](https://github.com/QwenLM/qwen-code/issues/16184)

**7. #19444 减少 Daemon 会话创建延迟（评论数：6）**
*   **重要性：** 🟡 **重要**。性能瓶颈优化。报告指出创建新会话耗时 4.3-6.2 秒，正在尝试通过减少 ACP 初始化和冷启动开销来改善。
*   **状态：** 开放
*   **链接：** [QwenLM/qwen-code Issue #19444](https://github.com/QwenLM/qwen-code/issues/19444)

**8. #19587 LSP 扩展服务未在启动时发现（评论数：3）**
*   **重要性：** 🟡 **中**。扩展开发 Bug。启用了 LSP 但扩展声明的服务器未被自动发现，导致功能失效。
*   **状态：** 开放
*   **链接：** [QwenLM/qwen-code Issue #19587](https://github.com/QwenLM/qwen-code/issues/19587)

**9. #20564 CI 安全：将生产构建与签名凭证分离（评论数：3）**
*   **重要性：** 🟢 **改进**。提升发布流程的安全性，通过分离构建、验证、签名和发布环节，增强云 IAM 角色和密钥的安全性。
*   **状态：** 开放
*   **链接：** [QwenLM/qwen-code Issue #20564](https://github.com/QwenLM/qwen-code/issues/20564)

**10. #15140 工作流子代理轨迹视图显示错误（评论数：4）**
*   **重要性：** 🟢 **体验**。UI 信息展示问题。在轨迹视图中，子代理请求显示 "Parent call not located"，缺乏层级结构，影响调试。
*   **状态：** 开放
*   **链接：** [QwenLM/qwen-code Issue #15140](https://github.com/QwenLM/qwen-code/issues/15140)

---

## 4. 重要 PR 进展
**1. #20937 perf(daemon): 减少重复会话读取与 ACP 负载**
*   **内容：** 优化 daemon 性能，减少重复的会话列表读取和 Git 探测，共享验证上下文，并优化扫描线程使用。
*   **状态：** 开放
*   **链接：** [QwenLM/qwen-code PR #20937](https://github.com/QwenLM/qwen-code/pull/20937)

**2. #20947 feat(serve): 引入纯 PR 监听状态机**
*   **内容：** 新增 I/O 无关的 PR 监听状态机，旨在减少 GitHub API 配额消耗，并准确生成低噪声的信号。
*   **状态：** 开放
*   **链接：** [QwenLM/qwen-code PR #20947](https://github.com/QwenLM/qwen-code/pull/20947)

**3. #20980 feat(web-shell): 整合侧边栏会话活动指示器**
*   **内容：** 改进桌面和触控端的侧边栏显示，统一会话活动指示器，移除冗余的 Spinner，提升视觉整洁度。
*   **状态：** 开放
*   **链接：** [QwenLM/qwen-code PR #20980](https://github.com/QwenLM/qwen-code/pull/20980)

**4. #20957 feat(serve): 加强 PR Watch 机制与所有权追踪**
*   **内容：** 修复 PR 监听依赖，引入明确的会话所有权记录，并在重启后保持，确保 PR 状态追踪的准确性。
*   **状态：** 开放
*   **链接：** [QwenLM/qwen-code PR #20957](https://github.com/QwenLM/qwen-code/pull/20957)

**5. #20935 fix(web-shell): 关闭 Fork 到 Managed 的审查后续工作**
*   **内容：** 修复 PR #20612 合并后的遗留审查问题，调整转录提取器的对齐方式和元数据窗口限制。
*   **状态：** 开放
*   **链接：** [QwenLM/qwen-code PR #20935](https://github.com/QwenLM/qwen-code/pull/20935)

**6. #16799 feat(cli): OpenTUI 选择剪贴板与右键粘贴**
*   **内容：** 为 OpenTUI 渲染器添加剪贴板交互支持，支持文本选择复制、右键粘贴，提升终端操作体验。
*   **状态：** 开放
*   **链接：** [QwenLM/qwen-code PR #16799](https://github.com/QwenLM/qwen-code/pull/16799)

**7. #20974 fix(extensions): 修复多版本存储的 CLI 与本地化问题**
*   **内容：** 完成 #18526 的遗留修复，包括 CLI 边缘情况、更新检查、测试加固以及设计文档更新。
*   **状态：** 开放
*   **链接：** [QwenLM/qwen-code PR #20974](https://github.com/QwenLM/qwen-code/pull/20974)

**8. #20948 fix(web-shell): 调整桌面模型选择器尺寸**
*   **内容：** 修复桌面端模型选择器尺寸不合适的问题，使其内容自适应，提升布局稳定性。
*   **状态：** 开放
*   **链接：** [QwenLM/qwen-code PR #20948](https://github.com/QwenLM/qwen-code/pull/20948)

**9. #20984 feat(web-shell): 预览后续提示并避免隐藏完成项**
*   **内容：** 改进交互逻辑，允许用户预览后续提示，防止在用户未察觉的情况下自动发送命令。
*   **状态：** 开放
*   **链接：** [QwenLM/qwen-code PR #20984](https://github.com/QwenLM/qwen-code/pull/20984)

**10. #20963 feat(serve,web-shell): 展示 ACP 隔离区与多工作区诊断**
*   **内容：** 在 Web Shell 和 Daemon 中增加只读诊断视图，支持查看隔离区、分片挂载状态和多工作区信息。
*   **状态：** 开放
*   **链接：** [QwenLM/qwen-code PR #20963](https://github.com/QwenLM/qwen-code/pull/20963)

---

## 5. 功能需求趋势
从 Issues 和 PR 分析来看，社区最关注的功能方向集中在以下三点：
1.  **托管代理性能优化**：包括减少 SQL 通道开销、降低会话创建延迟、优化内存使用和锁竞争（如 #20215, #20962）。
2.  **Web Shell 交互体验升级**：新增搜索、过滤、排序、分页功能（#17772, #18302），并改进会话列表的可读性和管理能力。
3.  **CI/CD 稳定性与安全**：修复核心 CI 失败、解决磁盘泄漏、将发布流程与生产凭证隔离（#14724, #18603, #20564）。

---

## 6. 开发者关注点
1.  **CI 流水线阻塞**：#14724 的高讨论量表明开发者对阻碍主分支合并的 CI 故障极为敏感，急需修复以恢复开发节奏。
2.  **基础设施稳定性**：ECS Runner 的磁盘清理问题提醒开发者，随着容器化程度加深，资源泄漏监控至关重要。
3.  **桌面端体验**：大量的 Web Shell PR（如 #20980, #20984）表明开发者非常重视在非交互式或移动设备上的终端体验，特别是在会话管理和命令预览方面。
4.  **扩展生态**：LSP 服务发现和扩展多版本存储的问题，显示出开发者对工具链生态的深度集成需求。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

**DeepSeek TUI 社区动态日报 – 2026‑12‑17**  

---

## 1️⃣ 今日速览  
- Windows 环境下的 **`git status` 并发爆炸**（300+ 子进程）得到首个修复 PR（#7814），并在同一天同步提交多项性能与安全清理。  
- 多个与 **CJK（中日韩）检索**、**工具链稳定性**、以及 **中文文档本地化** 相关的 Issue 与 PR 正在活跃讨论，体现社区对多语言与跨平台体验的强烈需求。

---

## 2️⃣ 版本发布  
> 本日暂无新 Release。

---

## 3️⃣ 社区热点 Issues（全部 7 条均值得关注）  

| 编号 | 标题 / 关键点 | 重要性 | 社区反馈 | 链接 |
|------|--------------|--------|----------|------|
| #7791 | **Improve web_search recall for CJK queries** – 脚本折叠、查询变体、CJK‑aware 路由 | 语言检索核心，直接影响中文/日文/韩文用户体验 | 发起人 SparkofSpike 已提供详细复现，已有 3 条评论讨论实现思路 | <https://github.com/codewhale-hq/Codewhale/issues/7791> |
| #7808 | **Preview which messages /purge will remove** – 交互式预览删除范围 | 提升安全感与可操作性，避免误删历史 | 讨论集中在 UI 交互细节，已有 2 条评论 | <https://github.com/codewhale-hq/Codewhale/issues/7808> |
| #7809 | **300+ concurrent git.exe child processes saturate CPU on Windows** – CPU 失控 | 直接导致 Windows 用户桌面卡死，影响广泛 | 仅 1 条评论但已触发紧急 PR #7814 | <https://github.com/codewhale-hq/Codewhale/issues/7809> |
| #7813 | **bug(tui): tool failure and activity rows are clipped** – 行截断不换行 | UI 可读性问题，尤其在长错误信息场景下 | 尚无评论，已标记为 bug | <https://github.com/codewhale-hq/Codewhale/issues/7813> |
| #7812 | **v0.10.5 answers a single request multiple times** – 重复回答 & 计划重推 | 影响对话连贯性和资源消耗，属于核心模型行为 | 发起人已确认复现，暂无讨论 | <https://github.com/codewhale-hq/Codewhale/issues/7812> |
| #7811 | **security sweep 2026‑12‑16** – Nightly 安全检查 | 展示项目安全治理状态，提示凭证缺失 | 自动 bot 报告，无人工评论 | <https://github.com/codewhale-hq/Codewhale/issues/7811> |
| #7810 | **bug(tools): prune_context can invalidate cached prefix** – 缓存失效风险 | 影响长会话的上下文保持，可能导致错误答案 | 发起人已说明风险，暂无进一步反馈 | <https://github.com/codewhale-hq/Codewhale/issues/7810> |

> **为什么重要**：这些 Issue 覆盖了 **多语言检索、跨平台性能、交互安全、模型行为** 四大核心方向，几乎涉及所有活跃用户的痛点。

---

## 4️⃣ 重要 PR 进展（挑选 10 条最具影响力）  

| 编号 | 标题 / 关键改动 | 影响范围 | 状态 | 链接 |
|------|----------------|----------|------|------|
| #7814 | **fix(engine): keep git status probes single‑flight** | 解决 Issue #7809 中 300+ `git.exe` 子进程并发问题 | Open | <https://github.com/codewhale-hq/Codewhale/pull/7814> |
| #7687 | **feat(providers): add GenMagic OpenAI‑compatible provider** | 新增 `genmagic` 供给者，扩展模型生态 | Open | <https://github.com/codewhale-hq/Codewhale/pull/7687> |
| #7764 | **feat(session): conversation‑scoped session roles** | 会话层面的角色注入，提升多角色协作体验 | Open | <https://github.com/codewhale-hq/Codewhale/pull/7764> |
| #7804 | **Windows fixes for 0.10.5** – 插件快照只读、PowerShell PATH、Python 检查器 | 关键 Windows 兼容性补丁，提升 0.10.5 稳定性 | Closed | <https://github.com/codewhale-hq/Codewhale/pull/7804> |
| #7801 | **fix(runtime): enforce blocking tool hooks for ACP turns** | 强化工具调用安全，阻止破坏性文件改动 | Closed | <https://github.com/codewhale-hq/Codewhale/pull/7801> |
| #7800 | **docs(zh_hans): update 19 desktop‑app pages** | 完善中文文档，提升本地化用户体验 | Closed | <https://github.com/codewhale-hq/Codewhale/pull/7800> |
| #7799 | **fix(engine): preserve parent tool controls in child sessions** | 子会话继承父会话工具权限，避免意外权限丢失 | Closed | <https://github.com/codewhale-hq/Codewhale/pull/7799> |
| #7797 | **fix(engine): avoid self‑referential tool suggestions** | 防止工具自我推荐导致的死循环 | Closed | <https://github.com/codewhale-hq/Codewhale/pull/7797> |
| #7805 | **fix(tui): distinguish skills history from catalog previews** | UI 区分历史技能与可用技能目录，提升诊断可读性 | Closed | <https://github.com/codewhale-hq/Codewhale/pull/7805> |
| #7683 | **chore(deps): bump Codewhale to latest commit** | 依赖升级，安全性与兼容性提升 | Closed | <https://github.com/codewhale-hq/Codewhale/pull/7683> |

> **核心价值**：上述 PR 包括 **性能修复、跨平台兼容、功能增强、文档本地化**，直接响应了当日 Issue 关注点。

---

## 5️⃣ 功能需求趋势  

| 方向 | 关键需求 | 代表 Issue / PR |
|------|----------|----------------|
| **多语言检索 & 本地化** | 提升 CJK 检索召回、完善中文文档 | #7791、#7800 |
| **跨平台性能** | Windows 下 `git status` 并发控制、插件快照只读等 | #7809、#7814、#7804 |
| **对话安全与可控** | `/purge` 预览、`prune_context` 安全、工具调用拦截 | #7808、#7810、#7801 |
| **UI/UX 稳定性** | 行截断换行、技能历史展示、工具建议过滤 | #7813、#7815（PR #7805） |
| **模型行为一致性** | 防止重复回答、计划重推、工具链错误处理 | #7812、#7813、#7797 |

> **趋势概述**：社区正从单纯的功能实现转向 **多语言支持、跨平台可靠性、对话安全** 三大块的深度优化。

---

## 6️⃣ 开发者关注点（痛点 & 高频需求）  

1. **Windows 兼容性** – 300+ `git.exe` 进程导致的 CPU 飙升是最紧迫的性能瓶颈，已触发紧急修复。  
2. **CJK 检索召回** – 中文/日文/韩文用户感受到的搜索弱势，期待后端路由与查询变体的改进。  
3. **工具链安全** – `prune_context`、`tool_call_before` 等钩子在实际对话中可能破坏上下文，需要显式的 opt‑out 与安全检查。  
4. **交互可视化** – 删除操作的预览、错误信息的完整展示（换行）被认为是提升用户信任度的关键 UI 改进。  
5. **文档本地化** – 19 页中文文档更新显示了对本地化文档的迫切需求，后续仍需持续同步。  

**建议**：在下一个里程碑中优先合并 **#7814**（Windows 性能）与 **#7791**（CJK 检索）两项关键 PR，同时完善 **#7808** 的 UI 预览功能，以快速提升核心用户体验。

---  

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*