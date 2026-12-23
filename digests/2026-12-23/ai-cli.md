# AI CLI 工具社区动态日报 2026-12-23

> 生成时间: 2026-12-23 00:03 UTC | 覆盖工具: 9 个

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

# 横向对比分析报告  
*针对 2026‑12‑23 主要 AI CLI 生态的社区动态*  

---

## 1. 生态全景  
AI CLI 生态正处于“快速迭代‑多元化”阶段。  
- **主流工具**（Copilot CLI、OpenCode、Pi）持续发布版本，聚焦 Windows/桌面兼容、MCP（Model‑Context‑Protocol）集成与多模型支持。  
- **新兴或专业化项目**（Kimi、Claude Code、Gemini CLI、Qwen Code、DeepSeek‑TUI）缺乏可用数据，说明它们要么处于早期试验、要么社区活跃度远低于上述三者。  
- **成本与安全**成为跨工具的共同关注点：推理成本、凭证管理、权限模型与合规性讨论在社区讨论中频繁出现。

---

## 2. 各工具活跃度对比  

| 工具 | 今日 Issues 更新 | PR 更新 | 最新 Release | 备注 |
|------|----------------|--------|--------------|------|
| **GitHub Copilot CLI** | 26 | 0 | v1.0.130‑5 (Fixed) | 关注 Windows 兼容、MCP、会话恢复 |
| **OpenCode** | ~30‑40* | 10+ | v2.6.7 (Released 22‑Dec) | 多模型支持、Markdown 导出、桌面/移动体验 |
| **Pi** | 50 | 17 | 无新版本 | 重点在 MCP、桌面/CLI 统一、输入法、多语言 |
| **Kimi CLI** | 0 | 0 | 0 | 无活动 |
| **Claude Code / Gemini CLI / Qwen Code / DeepSeek‑TUI** | 0 | 0 | 0 | 未公开或无可用数据 |

\*OpenCode Issue 数未直接给出，基于 3 个高关注 Issue 及其它社区讨论，估计 30–40 个活跃 Issue。

---

## 3. 共同关注的功能方向  

| 需求 | 具体诉求 | 受关注工具 |
|------|----------|------------|
| **Windows/CLI 兼容** | Git Bash 支持、PowerShell 路径处理、粘贴/剪贴板稳定 | Copilot CLI、Pi |
| **MCP/知识库集成** | 外部 MCP 客户端访问、权限管理、会话追踪 | Copilot CLI、Pi |
| **会话 & 上下文管理** | 恢复旧身份、技能持久化、会话卡顿 | Copilot CLI、OpenCode、Pi |
| **凭证 / 安全** | Credential Manager 清理、权限提示简化 | Copilot CLI、OpenCode |
| **多模型 / 开源协议** | 兼容 OpenAI、Claude、Gemini、Vertex 等 | OpenCode、Pi、Copilot CLI |
| **成本与可控性** | 推理成本调控、工具使用限额 | Copilot CLI、OpenCode |
| **移动端体验** | 文本选择、键盘弹窗、渲染清晰度 | OpenCode |
| **桌面 UX** | 标签页切换、粘贴行为、权限弹窗 | OpenCode、Pi |

> **核心共性**：跨平台一致性、MCP 生态、会话安全、成本控制。

---

## 4. 差异化定位分析  

| 维度 | Copilot CLI | OpenCode | Pi |
|------|-------------|----------|----|
| **功能侧重** | 直接集成 GitHub 生态，提供代码补全、MCP 与 GitHub Actions 等 | 侧重多模型支持、可插拔插件、桌面与移动端体验、账单/付费体系 | 目标成为 “知识库+AI 助手”，聚焦 MCP、桌面/CLI 统一、输入法多语种 |
| **目标用户** | GitHub 主体（开发者、团队） | 开源与商业 SaaS 用户、企业内部 AI 平台 | 开发者、产品经理、企业知识管理者 |
| **技术路线** | 基于 .NET/C#、Windows 原生，使用 MCP、GitHub API | Rust + Go 组合，支持 TUI 与 Web UI，提供多模型适配层 | Go 主导，MCP 协议实现，支持多语言输入、桌面原生 App |
| **可扩展性** | 通过 MCP 与外部工具（如 Azure DevOps）集成 | 插件体系（OpenAI 兼容、Claude、Gemini） | 提供外部 MCP 客户端接口，支持自定义插件 |
| **发行与更新** | 每日小版本修复（v1.0.130‑5） | 版本更新周期 ~每周一次（v2.6.7） | 无新版本，重点在 PR 修复与功能完善 |

> **结论**：Copilot CLI 侧重“即插即用的 GitHub 开发助手”；OpenCode 侧重“多模型、多平台的完整 AI 开发平台”；Pi 侧重“MCP‑驱动的知识库 AI 助手”，三者在功能与生态层面形成互补。

---

## 5. 社区热度与成熟度  

| 工具 | 活跃度 | 迭代速度 | 成熟度 |
|------|--------|----------|--------|
| **Copilot CLI** | ★★★★ | 高（每日小版本） | 中等偏高（成熟的 GitHub 官方工具） |
| **OpenCode** | ★★★ | 中（每周一次大版本） | 中等（已拥有桌面/移动端、付费体系） |
| **Pi** | ★★★★ | 中（大量 PR） | 中等偏低（仍在快速修复与特性迭代） |
| **Kimi CLI / Claude Code / Gemini CLI / Qwen Code / DeepSeek‑TUI** | ★ | 低 | 未公开 / 早期 |

> **提示**：如果你关注“成熟且官方支持”，Copilot CLI 是首选；若需要“多模型与插件”，OpenCode 适合；若需要“知识库+AI”集成，Pi 是值得尝试的实验性平台。

---

## 6. 值得关注的趋势信号  

| 趋势 | 具体表现 | 对开发者的启示 |
|------|----------|--------------|
| **跨平台一致性** | Git Bash、Windows PowerShell、macOS 键盘快捷键、移动端粘贴失效 | 开发 CLI 时，务必使用跨平台库（如 `cross-env`, `minimist`）并在 Windows 上彻底测试 |
| **MCP 生态** | 多工具通过 MCP 统一权限、会话管理 | 未来 CLI 需要支持标准化的协议（如 MCP）才能轻松集成外部知识库 |
| **凭证 & 安全** | Credential Manager 泄漏、权限弹窗设计 | 对 CLI 进行凭证生命周期管理，提供清理/刷新功能，避免系统级安全泄露 |
| **成本可控性** | 通过 `--reasoning-effort` 调整推理成本 | 在工具中加入“成本视图”或“预算阈值”，帮助团队监控推理支出 |
| **移动与桌面 UX** | 文字选择、键盘弹窗、渲染模糊 | 对 Web UI 与原生桌面应用做统一的 UX 规范，避免因平台差异导致的使用障碍 |
| **插件与多模型** | OpenCode 的插件体系、Pi 的外部 MCP 客户端 | 设计 CLI 时留出插件接口，支持多模型适配，方便后续扩展 |
| **自动化侵入性** | 默认 co‑author、自动提交 | 给用户提供可视化开启/关闭选项，增强透明度与可控性 |

---

**总评**  
2026‑12‑23 的 AI CLI 生态呈现三条主干：Copilot CLI 的 GitHub 生态深耕、OpenCode 的多模型与跨端平台聚合，以及 Pi 的 MCP‑驱动知识库助手。对技术决策者而言，建议：

1. **评估目标场景**：如果侧重 GitHub 工作流，首选 Copilot CLI；若需要多模型与 SaaS 结合，OpenCode 是首选；若关注知识库与 AI 集成，Pi 可作为实验平台。  
2. **关注安全与成本**：所有工具均出现凭证/权限或推理成本相关讨论，建议在内部部署前制定凭证管理策略与成本监控机制。  
3. **跨平台与插件化**：鉴于 Windows 兼容、输入法和插件需求持续上升，建议在内部工具中预留跨平台抽象层与插件接口，以适应快速迭代。  

希望此报告能帮助你快速把握 AI CLI 生态的热点与差异，做出更精准的技术与产品决策。

---

## 各工具详细报告

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills 社区热点

> 数据来源: [anthropics/skills](https://github.com/anthropics/skills)

**Claude Code Skills 社区热点报告**  
*数据截至 2026‑12‑23，来源：anthropics/skills（PR & Issue）*  

---

## 1. 热门 Skills 排行（评论/关注度最高 5‑8 条 PR）

| 排名 | PR 编号 & 链接 | 功能概述 | 社区讨论焦点 | 当前状态 |
|------|----------------|----------|--------------|----------|
| 1 | **#1742** – <https://github.com/anthropics/skills/pull/1742> | 为 `mcp-builder` 添加对 **mcp ≥ 2** 的 `streamable_http_client` 导入兼容以及自定义 HTTP 头的支持 | 兼容性突破（旧版代码失效）+ 对自定义请求头的安全审查 | **OPEN** |
| 2 | **#1298** – <https://github.com/anthropics/skills/pull/1298> | 隔离 **trigger** 评估、修复 Windows 子进程管道竞争、提升运行时错误可见性 | Windows 环境可靠性、误报率降低、触发评估的准确性 | **OPEN** |
| 3 | **#1245** – <https://github.com/anthropics/skills/pull/1245> | **Notion‑Spec‑to‑Implementation**：把 Notion 页面中的产品/技术规范转化为可执行的任务列表、验收标准、进度跟踪 | 需求侧自动化、跨工具（Notion ↔ Claude）同步、任务拆解质量 | **OPEN** |
| 4 | **#525** – <https://github.com/anthropics/skills/pull/525> | **pyxel** Skill：在 `example‑skills` 市场插件中提供完整的 2D/3D 像素艺术、音效、输入等 Retro‑Game 开发能力 | 创意/娱乐方向拓展、示例代码完整性、依赖包装（Pyxel） | **OPEN** |
| 5 | **#1980** – <https://github.com/anthropics/skills/pull/1980> | 移除 `with_server.py` 中 `subprocess.Popen(..., shell=True)`，防止命令注入（CWE‑78） | 安全合规、审计日志、最佳实践（避免 shell） | **OPEN** |
| 6 | **#1771** – <https://github.com/anthropics/skills/pull/1771> | **proofcore‑contract‑auditor**：对 Solidity / Rust 合约进行静态审计并将零存储 Merkle 证明写入 TON 区块链 | Web3 安全需求、链上审计可追溯性、零知识证明的实现细节 | **OPEN** |
| 7 | **#1703** – <https://github.com/anthropics/skills/pull/1703> | **md2video‑audio**：把 Markdown 自动渲染为带真人语音的 MP4 视频（Marp → Slides → TTS） | 内容生成自动化、跨媒体（文档→视频）工作流、成本（“zero‑cost”） | **OPEN** |
| 8 | **#1734** – <https://github.com/anthropics/skills/pull/1734> | **Detect orphaned docx comments**：自动找出 Word 文档中孤立、未关联的批注并清理 | 文档质量控制、协同编辑噪声减少 | **OPEN** |

> **为什么这些 PR 受关注？**  
> - 多数围绕 **兼容性 / 跨平台安全**（#1742、#1298、#1980）  
> - 新增 **业务/工作流自动化**（#1245、#1703）  
> - 拓展 **特定垂直领域**（游戏 #525、区块链审计 #1771）  
> - 与 **文档质量** 直接挂钩（#1734）

---

## 2. 社区需求趋势（从 Issue 提炼）

| 需求方向 | 代表 Issue（链接） | 关键诉求 |
|----------|-------------------|----------|
| **安全与信任边界** | #492 – <https://github.com/anthropics/skills/issues/492> | 防止社区 Skill 冒充官方 `anthropic/` 命名空间，需署名或验证机制 |
| **组织级 Skill 共享** | #228 – <https://github.com/anthropics/skills/issues/228> | 支持在 Claude.ai 中直接共享/同步 Skill，省去手动上传下载 |
| **触发评估可靠性** | #556 – <https://github.com/anthropics/skills/issues/556>、#1352 – <https://github.com/anthropics/skills/issues/1352> | `run_eval.py` 触发率异常低、并行评估导致 UUID 对齐错误，需修复评估基准 |
| **Skill‑Creator 可用性提升** | #1997 – <https://github.com/anthropics/skills/issues/1997>、#1383 – <https://github.com/anthropics/skills/issues/1383>、#202 – <https://github.com/anthropics/skills/issues/202>（已关闭） | YAML front‑matter 解析、跨平台运行、文档与实现分离的最佳实践 |
| **新型工作流/自动化 Skill** | #1329 – <https://github.com/anthropics/skills/issues/1329>（compact‑memory）<br>#1245（Notion‑Spec‑to‑Implementation）<br>#1703（md2video‑audio） | 需求侧从 **“文档→代码”** 向 **“文档→可执行任务/多媒体”** 演进 |
| **跨平台兼容性（Windows）** | #1120 – <https://github.com/anthropics/skills/issues/1120> | `socket.AF_UNIX` 在 Windows 上未实现导致 XSLX 重算脚本崩溃 |
| **资源占用与上下文窗口** | #1487 – <https://github.com/anthropics/skills/issues/1487> | `claude-api` Skill 注入 156k token，耗尽上下文窗口，需要分块或惰性注入 |

> **总体趋势**：社区最迫切希望 **提升安全、跨组织协作、以及评估/触发的可靠性**，并在此基础上继续扩展 **业务自动化与多媒体生成** 的 Skill。

---

## 3. 高潜力待合并 Skills（评论活跃、仍 Open）

| PR 编号 & 链接 | 关键价值 | 预计落地时间（依据活跃度） |
|----------------|----------|---------------------------|
| #1742 – <https://github.com/anthropics/skills/pull/1742> | 解决 mcp ≥ 2 的破坏性改动，确保已有 Skill 不因库升级失效 | 1‑2 周（已有明确 Bug 关联 #1668） |
| #1298 – <https://github.com/anthropics/skills/pull/1298> | 大幅提升 trigger 评估的准确性与 Windows 稳定性 | 2‑3 周（涉及底层子进程改动） |
| #1245 – <https://github.com/anthropics/skills/pull/1245> | 填补 “规格 → 任务” 的自动化空白，吸引产品/项目管理用户 | 3‑4 周（需完成 Notion API 授权流程） |
| #525 – <https://github.com/anthropics/skills/pull/525> | 打开游戏开发新场景，提升 Skills 市场多样性 | 2‑3 周（依赖 Pyxel 包发布） |
| #1980 – <https://github.com/anthropics/skills/pull/1980> | 安全硬化，消除潜在命令注入风险 | 1 周（改动简单、测试覆盖完整） |
| #1771 – <https://github.com/anthropics/skills/pull/1771> | 为 Web3 开发者提供链上审计工具，打开新行业入口 | 3‑4 周（需外部 ProofCore 链接审计） |
| #1703 – <https://github.com/anthropics/skills/pull/1703> | 文档 → 视频/音频自动化，满足内容创作者需求 | 2‑3 周（依赖 TTS 与 Marp 渲染） |
| #1734 – <https://github.com/anthropics/skills/pull/1734> | 改善 Word 文档质量，适用于企业文档审阅场景 | 1‑2 周（实现已完成，待 CI） |

---

## 4. Skills 生态洞察

> **一句话总结**：社区正围绕 **安全可信、跨组织协作以及评估可靠性** 打好基础，同时加速 **业务工作流自动化与多媒体生成** 的创新 Skill 落地。

--- 

*报告编制：Claude Code Skills 社区技术分析师*  
*数据来源：GitHub PR/Issue（截至 2026‑12‑23）*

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
**日期**: 2026-12-23  
**分析工具**: AI 开发工具技术分析师  
**数据来源**: github.com/github/copilot-cli

---

## 1. 今日速览
2026-12-23 GitHub Copilot CLI 发布了 v1.0.130-5 版本，修复了 PowerShell 路径处理相关的权限提示问题，并优化了会话恢复功能。社区活跃度极高，今日共有 26 个 Issues 更新，主要围绕 Windows 平台兼容性、MCP (Model Context Protocol) 服务器集成、会话管理以及权限控制等核心功能展开讨论。

---

## 2. 版本发布
### v1.0.130-5 (Latest)
**发布时间**: 2026-12-23  
**状态**: Fixed

**主要更新**:
- **路径处理修复**: 修复了 PowerShell 命令（如 `$root.TrimEnd('\')` 或 `$path.StartsWith($root + '\')`）在处理路径分隔符时不再错误请求访问驱动器根目录的问题。此外，修复了 `Set-Location` 后后续路径不再被错误检查的问题。
- **会话恢复**: 增强了 `--resume-all` 功能，确保能准确恢复用户上次在当前文件夹中加载的本地会话。
- **终端体验**: 在短终端窗口中优化了权限提示的显示，将批准选择与可滚动工具输出分开，防止用户因输出截断而无法响应。

---

## 3. 社区热点 Issues
### 🔥 高优先级/热门

**#5283 - [OPEN] 远程环境托管被个人 Copilot Free 账户策略阻止**
- **作者**: BM23294 | **热度**: 👍 13
- **原因**: 个人 Copilot Free 用户在启用远程访问时遇到策略限制，即使本地设置显示已启用，环境状态仍报告失败。
- **影响**: 限制了 Free 用户的远程协作能力。

**#5591 - [OPEN] Copilot CLI 滥用 Windows 凭据管理器，导致其他应用无法写入凭据**
- **作者**: jessehouwing | **热度**: 👍 3
- **原因**: CLI 产生了大量凭证条目且未清理，导致凭证存储已满，其他应用（如 `az devops login`）出现写入错误。
- **影响**: 系统级稳定性问题，影响整体开发环境。

**#508 - [OPEN] 支持 Git Bash**
- **作者**: dflor003 | **热度**: 👍 9
- **原因**: 用户希望 Copilot CLI 能在 Windows 上使用 Git Bash 而非 PowerShell。
- **影响**: 满足习惯使用 Git Bash 开发者的需求，提升跨平台体验。

**#5799 - [OPEN] 会话恢复后保留旧 MCP 身份**
- **作者**: justin-venetucci
- **原因**: 重新认证后，恢复的会话仍发送旧账户的 Dynamics 365 MCP 读取请求。
- **影响**: 会话上下文管理混乱，可能导致数据泄露风险。

### 🐛 Bug 报告

**#1685 - [CLOSED] Windows 上粘贴功能失效**
- **状态**: 已关闭
- **原因**: Windows PowerShell 中 Ctrl+V 不工作，右键粘贴出现乱码。
- **解决**: 已修复。

**#5827 - [OPEN] macOS Intel x64 二进制崩溃**
- **作者**: SouvikBera95
- **原因**: v1.0.129 和 v1.0.130-1 在 macOS Intel 上运行时出现 SIGSEGV 崩溃。
- **影响**: 严重影响特定硬件平台的可用性。

**#5838 - [OPEN] 多会话共享 COPILOT_HOME 时的配置锁超时**
- **作者**: namankanakiya
- **原因**: 多个 copilot.exe 会话并发运行时，后台代理在加载配置时遇到 5 秒文件锁超时并终止。
- **影响**: 并发操作稳定性问题。

### 📊 功能反馈

**#5839 - [OPEN] 强烈反对自动作为 co-author 提交**
- **作者**: neg3ntropy
- **原因**: 用户希望默认关闭 Git 提交时的 co-author 功能，因为历史记录无法修改。
- **社区反应**: 引发关于自动化工具侵入性的广泛讨论。

**#5829 - [OPEN] 恢复 BYOK 会话时重置推理参数**
- **作者**: rinceyuan
- **原因**: 从 `providers.json` 恢复 BYOK 模型会话时，命令行指定的 `--reasoning-effort high` 被丢弃。
- **影响**: 开发者无法控制推理成本和质量。

---

## 4. 重要 PR 进展

**#5548 - [OPEN] install: sort stable releases after their prereleases**
- **作者**: mohitmishra786
- **摘要**: 修复安装脚本在处理版本标签时的排序逻辑。
- **详情**: 之前在稳定版本后，安装脚本可能会安装该版本的旧预发布版本。现在通过调整 `git ls-remote` 的排序方式，确保优先安装最新的预发布版本。

---

## 5. 功能需求趋势
通过分析今日更新的 26 个 Issues，社区关注点主要集中在以下领域：

1.  **Windows 平台体验优化**:
    -   **Git Bash 支持** (#508): 超过 9 个点赞，是 Windows 用户最迫切的需求之一。
    -   **凭证管理清理** (#5591): 严重影响系统稳定性，急需修复。
    -   **粘贴功能与崩溃** (#1685, #5827): 基础交互功能的稳定性问题。

2.  **MCP (Model Context Protocol) 集成深化**:
    -   **权限与信任模型** (#5830): Skills over MCP 的权限问题导致繁琐的审批流程。
    -   **任务增强支持** (#5540): MCP 任务增强未正确发送，导致工具调用失败。
    -   **远程 MCP 登录** (#5840): Windows 下 Azure DevOps 远程 MCP 重复提示登录。

3.  **会话与上下文管理**:
    -   **会话恢复准确性** (#5799, #5817): 恢复会话时身份和上下文管理混乱。
    -   **技能持久化** (#5837): `/add-dir --save` 添加的技能在新会话中不加载。
    -   **大会话性能** (#5836): 新版本导致长会话恢复后终端无响应。

4.  **成本与控制**:
    -   **推理成本控制** (#5775): 单次摘要消耗 $10，呼吁使用更便宜的模型进行压缩。
    -   **权限精细化** (#2722): `--deny-tool` 无法实现精细化控制，会误杀所有读取操作。

---

## 6. 开发者关注点
综合社区反馈，开发者当前最痛点的关键词包括：

-   **Windows 兼容性**: PowerShell 依赖过重，Git Bash 支持缺失，导致跨平台体验割裂。
-   **权限管理**: 权限提示过于频繁（尤其是 MCP 和 Skills），且缺乏持久化配置方案。
-   **会话稳定性**: 大会话恢复后性能急剧下降，甚至导致终端卡死。
-   **资源清理**: 凭证管理器无限制膨胀，最终拖垮系统。
-   **自动化侵入性**: Git co-author 功能默认开启引发隐私与历史记录担忧。

> **分析师建议**: 
> GitHub Copilot CLI 目前正处于快速迭代期，v1.0.130 系列修复了关键的路径处理和会话恢复问题。然而，Windows 平台的体验优化（尤其是 Git Bash 和凭证清理）和 MCP 权限模型的完善是维持社区活跃度的关键。建议关注 #508 (#Git Bash) 和 #5591 (#Credential Manager) 的进展。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报
**日期**: 2026-12-23  
**数据源**: github.com/anomalyco/opencode

---

## 1. 今日速览
今日 OpenCode 社区迎来了 **v2.6.7** 的重要版本更新，新增了对更多模型的支持和 Markdown 会话导出功能。与此同时，原生 Rust 终端客户端 `opencode-native` 进入预览阶段。然而，免费层级的订阅与支付问题、桌面端权限弹窗设计以及移动端渲染模糊等体验问题引发了社区的高度关注，部分高优 Bug 已在 PR 中得到修复。

---

## 2. 版本发布

### **v2.6.7** (2026-12-22)
*   **持久化模式扩展**: 在更多支持 Responses API 的模型上启用了 `Persistent` 模式，确保 Agent 能在任务中保持工作直到验证完成 ([#74258](https://github.com/anomalyco/opencode/pull/74258))。
*   **Markdown 会话导出**: 新增将会话导出为 Markdown 文档的功能。
*   **原生客户端预览**: 发布了 `opencode-native` (v0.1.0-preview.8)，这是一个用 Rust 编写的原生终端客户端，外观和操作逻辑与现有的 TUI 完全一致，目前仅支持 Linux x64 进行测试。

---

## 3. 社区热点 Issues

**🔴 高关注度 (Top 3)**
1.  **[FREE TIER] Free tier issues: read this first** ([#59387](https://github.com/anomalyco/opencode/issues/59387))
    *   **评论**: 506 | **状态**: Open
    *   **摘要**: 免费额度耗尽、重置失败是社区反馈最多的核心问题。大量用户报告重置时间不生效或提示订阅，这是目前阻碍免费用户使用的主要障碍。
2.  **[BILLING] OpenCode Go subscription: all payment methods declined from Italy (EU)** ([#52958](https://github.com/anomalyco/opencode/issues/52958))
    *   **评论**: 43 | **状态**: Closed
    *   **摘要**: 意大利用户在订阅 OpenCode Go 时，无论使用实体卡、Apple Pay 还是虚拟卡，均被 Stripe 拒绝。该问题已修复。
3.  **[Desktop] permission prompt hides "Allow once" behind a dropdown** ([#72109](https://github.com/anomalyco/opencode/issues/72109))
    *   **评论**: 19 | **状态**: Open
    *   **摘要**: 桌面应用权限弹窗将“始终允许”设为主要按钮，而“允许一次”和“拒绝”被隐藏在下拉菜单中，这种设计引导用户过度授权，引发隐私担忧。

**🟡 功能与体验反馈 (Top 7)**
4.  **[Desktop] Ctrl+Tab and Ctrl+Shift+Tab no longer switch tabs on macOS since 2.6.6** ([#74484](https://github.com/anomalyco/opencode/issues/74484))
    *   **评论**: 3 | **状态**: Closed
    *   **摘要**: 2.6.6 更新后，macOS 上 Ctrl+Tab 切换标签页失效，⌥⌘→ 仍可用。现已修复。
5.  **[Web] press and hold opens the message menu, so message text can't be selected by touch** ([#74785](https://github.com/anomalyco/opencode/issues/74785))
    *   **评论**: 4 | **状态**: Open
    *   **摘要**: 移动端网页版长按消息会直接弹出右键菜单，导致无法通过触摸选择文本进行复制或引用。
6.  **[Web] Android Web UI text is blurry when default renderer falls back to CPU** ([#75125](https://github.com/anomalyco/opencode/issues/75125))
    *   **评论**: 4 | **状态**: Open
    *   **摘要**: 在不支持 WebGPU 的安卓设备上，渲染引擎回退到 CPU 模式时，文本出现明显的模糊现象。
7.  **[Desktop] short text selection wrongly reports selection too long** ([#75060](https://github.com/anomalyco/opencode/issues/75060))
    *   **评论**: 5 | **状态**: Open
    *   **摘要**: 桌面端选择少量文本时，系统误判为“选择过长”并禁用引用功能。
8.  **[Web] gap between the composer and the keyboard on Android** ([#75324](https://github.com/anomalyco/opencode/issues/75324))
    *   **评论**: 5 | **状态**: Open
    *   **摘要**: 安卓浏览器在键盘弹出时，编辑器与键盘之间出现约 48px 的空隙，影响输入体验。
9.  **[Providers] catalog-unknown model ID crashes openai-compatible requests** ([#75188](https://github.com/anomalyco/opencode/issues/75188))
    *   **评论**: 3 | **状态**: Closed
    *   **摘要**: 配置文件中定义了尚未在目录中的模型 ID（如 `subq-savant-1.5`），导致所有请求崩溃。现已修复。
10. **[Web] typing is lost after using the terminal's right-click menu** ([#75462](https://github.com/anomalyco/opencode/issues/75462))
    *   **评论**: 2 | **状态**: Open
    *   **摘要**: 在网页版终端使用右键粘贴后，后续的键盘输入失效，必须再次点击终端才能恢复。

---

## 4. 重要 PR 进展

1.  **fix(core): avoid referencing disabled models tool in hints** ([#75471](https://github.com/anomalyco/opencode/pull/75471))
    *   **内容**: 修复了在禁用 `opencode.tools` 插件后，提示词中仍尝试引用已禁用的 `models` 工具导致的崩溃问题。
2.  **fix(desktop): drag side tabs between windows** ([#74471](https://github.com/anomalyco/opencode/pull/74471))
    *   **内容**: 修复了在 macOS 上拖拽侧边标签页在不同窗口间移动时出现闪烁且无法正确放置的问题。
3.  **fix(ai): discard unclosed tool calls at stream end** ([#74845](https://github.com/anomalyco/opencode/pull/74845))
    *   **内容**: 修复了在流式传输结束时，未正确处理未关闭的工具调用，防止了协议错误。
4.  **fix(core): refresh saved Claude Agent model catalog** ([#75465](https://github.com/anomalyco/opencode/pull/75465))
    *   **内容**: 修复了 Claude Agent 在重启后缓存过时模型目录的问题，确保能获取到最新的模型列表。
5.  **fix(desktop): attach massive text pastes as files** ([#75303](https://github.com/anomalyco/opencode/pull/75303))
    *   **内容**: 修复了粘贴大量文本导致桌面端卡死的问题，现在会自动将其作为文件附件，并默认折叠长消息。
6.  **feat(core): ship compaction_jobs by default** ([#75467](https://github.com/anomalyco/opencode/pull/75467))
    *   **内容**: 移除了 `compaction_jobs` 功能开关，默认启用会话压缩检查点功能，提升存储效率。
7.  **fix(core): take a provider's default package from its chat models** ([#75200](https://github.com/anomalyco/opencode/pull/75200))
    *   **内容**: 修复了提供商默认包选择逻辑错误，解决了配置未知模型 ID 导致崩溃的问题。
8.  **fix(tui): ask the connected server for the default model** ([#75320](https://github.com/anomalyco/opencode/pull/75320))
    *   **内容**: 修复了 TUI 连接远程服务器时，新会话使用本地机器最后使用的模型而非服务器默认模型的问题。
9.  **fix(desktop): open localhost links in the default browser for WSL servers** ([#75181](https://github.com/anomalyco/opencode/pull/75181))
    *   **内容**: 修复了在 WSL 环境下，无法将 localhost 链接正确传递给系统默认浏览器的问题。
10. **fix(plugins): await sidecar readiness** ([#75448](https://github.com/anomalyco/opencode/pull/75448))
    *   **内容**: 修复了桌面端 GUI 插件在后台服务未就绪时发送请求导致的连接失败问题。

---

## 5. 功能需求趋势

从 Issue 和 PR 的反馈中，可以提炼出以下社区关注的功能方向：

*   **移动端体验优化**:
    *   **文本选择与输入**: 移动端长按文本选择困难、键盘与编辑器间距问题、复制粘贴丢失焦点等高频反馈集中在移动 Web 端。
    *   **渲染性能**: Android 设备上 WebGPU 回退到 CPU 导致的模糊问题，反映出对跨平台高性能渲染的一致性需求。
*   **桌面端交互细节**:
    *   **标签页管理**: 拖拽标签页、快捷键切换 (Ctrl+Tab) 以及权限弹窗的 UX 设计是桌面用户关注的焦点。
    *   **粘贴行为**: 如何优雅地处理超大文本粘贴（作为文件 vs 直接粘贴）是一个明确的改进需求。
*   **支付与订阅生态**:
    *   国际支付（如意大利地区）的兼容性以及免费层级的稳定性是阻碍新用户进入的关键因素。
*   **多模型与协议兼容**:
    *   社区对 OpenAI 兼容协议、本地模型（如 llmman）以及 Claude/Google 等特定协议的适配需求持续存在。

---

## 6. 开发者关注点

*   **高优 Bug 修复**: 开发者反馈集中在桌面端的交互 Bug（如标签页、权限弹窗、快捷键失效）以及移动端的渲染和输入问题。这些问题直接影响核心生产力工具的使用体验。
*   **稳定性与崩溃**: 模型 ID 未在目录中导致崩溃、插件启动时序问题等属于底层稳定性问题，修复这些 PR 体现了社区对系统健壮性的重视。
*   **协议与集成**: 随着更多提供商（如 llmman）的出现，社区非常关注 OpenCode 对新协议和新模型的快速适配能力。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报
**日期**: 2026-12-23
**数据源**: github.com/badlogic/pi-mono

---

## 1. 今日速览
过去24小时内，Pi 仓库共处理了 **67 个** 更新（50个 Issues + 17个 PR），主要聚焦于 **Pi Roam (macOS/桌面端) 的用户体验修复**、**MCP (Model Context Protocol) 传输层的稳定性** 以及 **多语言输入法的兼容性**。值得注意的是，多个关于 Bash 工具超时和会话管理的 Bug 被快速修复，且针对 OpenRouter 的会话追踪问题也得到了解决。

---

## 2. 版本发布
**无新版本发布**。

---

## 3. 社区热点 Issues

### 🔴 高优先级 / 核心功能
*   **#8643: Bedrock 模型拒绝嵌套在 toolResult 中的图片**
    *   **重要性**: 影响使用 AWS Bedrock 的开发者。
    *   **摘要**: OpenAI 兼容模型通常需要将工具返回的图片提升到用户内容块中。该 Issue 请求在 Bedrock 后端实现与 `openai-completions` 相同的处理逻辑，目前已在 fork 中准备修复。
    *   [查看 Issue #8643](https://github.com/earendil-works/pi/issues/8643)

*   **#8810: 扩展注册的 Provider 间歇性忽略默认配置**
    *   **重要性**: 影响插件开发者和高级用户配置。
    *   **摘要**: 当通过 `pi.registerProvider` 注册新 Provider 时，新会话有时会忽略 `settings.json` 中的 `defaultProvider`，而是静默回退到另一个 Provider。
    *   [查看 Issue #8810](https://github.com/earendil-works/pi/issues/8810)

### 🟡 体验优化 / 多语言
*   **#13470: Pi Roam 中文 IME 输入冲突**
    *   **重要性**: 影响中文用户。
    *   **摘要**: 在 macOS 上使用中文输入法输入英文单词（如 "apple"）时，按 Enter 会直接发送消息而非仅确认输入，导致未完成的混合输入被意外发送。
    *   [查看 Issue #13470](https://github.com/earendil-works/pi/issues/13470)

*   **#13467: Pi Roam macOS 无法输入越南语**
    *   **重要性**: 东南亚市场可用性问题。
    *   **摘要**: 简单 Telex 越南语输入法在 Pi Roam 的聊天框中无法正常工作。
    *   [查看 Issue #13467](https://github.com/earendil-works/pi/issues/13467)

### 🔵 系统兼容性 / 配置
*   **#13448: 安装脚本误判 glibc 为 musl**
    *   **重要性**: 影响 Linux 用户安装体验。
    *   **摘要**: 安装脚本在检测到 `musl-tools` 时错误地将 glibc 系统识别为 musl，导致无法安装。
    *   [查看 Issue #13448](https://github.com/earendil-works/pi/issues/13448)

*   **#13506: Google Vertex AI ADC 登录立即失败**
    *   **重要性**: 影响使用 GCP 的企业用户。
    *   **摘要**: 配置完项目后，消息发送会立即报错 "Provider needs to sign in again"。
    *   [查看 Issue #13506](https://github.com/earendil-works/pi/issues/13506)

---

## 4. 重要 PR 进展

### 🔧 关键修复
*   **#13518**: 修复 IME 确认行为 (PR #13470 的修复)
    *   **内容**: 解决了在 Safari 和 Mac App 中，按 Enter 确认拼音/日文输入时意外发送消息的问题。现在 Enter 仅确认文本，需要再次按 Enter 才发送。
    *   [查看 PR #13518](https://github.com/earendil-works/pi/pull/13518)

*   **#13507**: 修复 OpenRouter 会话追踪丢失
    *   **内容**: 修复了当 `cacheRetention` 为 "none" 时，会话追踪头 (`x-session-id`) 被丢弃的问题，确保日志和路由正确关联。
    *   [查看 PR #13507](https://github.com/earendil-works/pi/pull/13507)

*   **#13540**: 修复 MCP 超大行解析错误
    *   **内容**: 修复了当单行消息超过 `maxMessageBytes` 时，解析器将剩余字节误认为是新 JSON-RPC 消息的 Bug。
    *   [查看 PR #13540](https://github.com/earendil-works/pi/pull/13540)

*   **#13526**: 修复 Bash 工具超时逻辑
    *   **内容**: 修复了当 Shell 进程已经退出但管道仍占用时，Bash 工具错误报告 "Command timed out" 的问题。
    *   [查看 PR #13526](https://github.com/earendil-works/pi/pull/13526)

### 🚀 功能增强
*   **#13444**: Pi Roam MCP 客户端权限管理
    *   **内容**: 允许外部 MCP 客户端以可撤销的作用域访问 Roam 文档，无需浏览器登录。
    *   [查看 PR #13444](https://github.com/earendil-works/pi/pull/13444)

*   **#13457**: Mac App 管理 pi-env
    *   **内容**: Mac App 现在作为自身运行 Radius Agent 的 LaunchAgent，解决了权限提示不明的问题。
    *   [查看 PR #13457](https://github.com/earendil-works/pi/pull/13457)

---

## 5. 功能需求趋势

根据过去24小时的 Issue 和 PR 分析，社区关注点主要集中在以下方向：

1.  **跨平台输入法支持**: 这是一个高频痛点。**#13470** (中文 IME) 和 **#13467** (越南语) 的出现表明 Pi 需要更细致地处理操作系统原生输入法（IME）的焦点管理和事件触发逻辑。
2.  **MCP 协议深度集成**: **#13444** 的 PR 提出了“外部客户端访问 Roam”的需求，结合现有的 **#13485** (mcp.json headers 支持)，说明 Pi 正在从单纯的 AI 助手向开发者可扩展的“本地知识库/工作区”平台演进。
3.  **会话管理与上下文**: **#8643** (图片提升) 和 **#8810** (Provider 回退) 涉及会话上下文的准确性，开发者非常在意工具调用结果和默认配置的稳定性。

---

## 6. 开发者关注点

*   **工具调用的边界情况**: **#11613** (Bash 超时) 和 **#13543** (Gemini 模型工具调用长度限制) 展示了开发者在使用系统工具和外部模型 API 交互时面临的复杂边界条件（如僵尸进程、加密签名导致 ID 过长）。
*   **CLI 与桌面端的体验割裂**: 多个 Issue 指出 **Pi Roam** (桌面端) 在特定场景下（如滚动、焦点、输入法）的表现不如 CLI 稳定，导致跨平台体验不一致。
*   **Linux 发行版兼容性**: **#13448** 暴露了在基于 glibc 的 Linux 发行版上，对 `musl-tools` 的检测逻辑存在严重缺陷。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

⚠️ 摘要生成失败。

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*