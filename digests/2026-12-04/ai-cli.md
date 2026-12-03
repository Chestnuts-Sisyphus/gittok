# AI CLI 工具社区动态日报 2026-12-04

> 生成时间: 2026-12-03 20:21 UTC | 覆盖工具: 9 个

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

**Claude Code Skills 社区热点报告（截至 2026‑12‑04）**  

---

## 1. 热门 Skills 排行  （评论/关注度最高的 5‑8 条 PR）

| # | Skill（PR） | 功能概述 | 社区讨论热点 | 当前状态 |
|---|-------------|----------|--------------|----------|
| **1742** | **mcp‑builder: 支持 `mcp>=2` 的 `streamable_http_client` 并可自定义 HTTP Header** | 修复了 `mcp` 2.0+ 中模块改名以及自定义 Header 的配置方式，使得 Skills 在新版 MCP 环境下能够正常发起 HTTP 请求。 | - 兼容性回归：旧版 Skill 失效<br>- 安全性：Header 注入风险的防御方式 | **OPEN** |
| **1298** | **skill‑creator: 隔离 trigger 评估，兼容 Windows & 运行时错误** | 改进了 Skill‑creator 中触发器（trigger）评估的隔离机制，解决了 Windows 下 `select()` 失效、子进程竞争导致的误报/漏报，以及运行时异常被误当作非触发的情况。 | - Windows 兼容性<br>- 评估可靠性（误报/漏报）<br>- CI 稳定性 | **OPEN** |
| **1245** | **notion‑spec‑to‑implementation & quantitative‑resume‑auditor** | 将产品/技术规格页面自动转化为 Notion 任务列表，并生成可量化的简历审计报告。实现了规格 → 任务 → 验收标准的全链路拆解。 | - 需求侧：产品经理希望“一键 Specs → 实施计划”<br>- 数据准确性与任务粒度的争议 | **OPEN** |
| **1980** | **webapp‑testing: 移除 `shell=True`，防止命令注入** | 将 `with_server.py` 中的 `subprocess.Popen(..., shell=True)` 改为安全的参数化调用，消除 CWE‑78 命令注入风险。 | - 安全审计合规（CWE‑78）<br>- 代码审查最佳实践讨论 | **OPEN** |
| **1792** | **docx: LibreOffice 超时处理 & 输出校验** | `accept_changes.py` 在 LibreOffice 转换超时或生成的 DOCX 仍含修订标记时返回错误，避免错误的成功标记。 | - 稳定性：超时检测<br>- 质量：确保文档无残留修订 | **OPEN** |
| **1771** | **proofcore‑contract‑auditor（智能合约审计）** | 为 Solidity / Rust 智能合约提供静态分析，并将审计证明锚定到 TON 公链，使用零存储 Merkle 方案。 | - Web3 开发者需求激增<br>- 可信审计链上可验证性 | **OPEN** |
| **1703** | **md2video‑audio** | 将 Markdown 文档直接渲染为带人声配音的 MP4 视频（Marp‑slide → 视频 + TTS）。零成本、无需外部工具。 | - 内容创作自动化<br>- TTS 质量与多语言支持 | **OPEN** |
| **525**  | **pyxel（复古游戏）** | 提供完整的 Pyxel 环境支持：代码编写、无头运行、帧捕获、状态断言，帮助 AI 自动生成并测试 Python 复古游戏。 | - 教育/娱乐场景扩展<br>- 环境依赖与渲染一致性 | **OPEN** |

> **备注**：这些 PR 在 Issue/PR 评论区均出现了大量讨论（≥ 6 条评论），且多数涉及安全、跨平台兼容或全新业务场景，体现了社区的核心关注点。

---

## 2. 社区需求趋势（从 Issues 提炼的热点方向）

| 方向 | 代表 Issue（评论数） | 关键诉求 |
|------|----------------------|----------|
| **安全与信任边界** | #492 – “Community skills distributed under `anthropic/` namespace enable trust boundary abuse”（46 条） | 防止第三方 Skill 冒充官方 Skill；需要命名空间隔离或签名机制。 |
| **组织级 Skill 共享** | #228 – “Enable org‑wide skill sharing in Claude.ai”（17 条） | 支持在企业内部直接共享、发现 Skill，避免手动下载/上传。 |
| **评估与触发可靠性** | #556 – “run_eval.py: claude -p never triggers skills/commands”（13 条）<br>#1352 – “run_eval.py parallel workers produce false‑negative trigger rates”（6 条） | 提升 `run_eval.py` 的触发检测准确性、并发稳定性。 |
| **上下文/记忆压缩** | #1329 – “compact‑memory (symbolic notation for compact agent state)”（10 条） | 为长期运行的 Agent 提供紧凑的记忆表示，降低上下文消耗。 |
| **文档/内容生成质量** | #1487 – “`claude‑api` skill eagerly injects ~156k tokens, exhausting context”（5 条）<br>#514 – “document‑typography skill: typographic quality control”（0 条） | 防止单次工具调用占满上下文；提升生成文档的排版与可读性。 |
| **Skill 生命周期与可视化** | #62 – “All my skills have disappeared and now I get errors”（10 条） | 需要更可靠的 Skill 管理 UI 与同步机制，防止本地 Skill 丢失。 |
| **新业务场景** | #1385 – “Reasoning Quality Gate Pipeline”（8 条）<br>#1771 – “proofcore‑contract‑auditor” (PR) | 质量把关流水线、Web3 合约审计等新兴需求。 |

**总体趋势**：**安全‑信任、组织协作、评估可靠性以及对新业务（Web3、媒体、记忆压缩） 的需求** 正在驱动社区对 Skills 的期待。

---

## 3. 高潜力待合并 Skills（评论活跃、仍为 OPEN）

| PR | 主题 | 关键价值 | 可能落地时间（基于当前活跃度） |
|----|------|----------|--------------------------------|
| **#1742** | MCP‑builder HTTP Header 支持 | 让 Skills 在新版 MCP 环境下无缝调用外部 API，兼容性关键 | 1‑2 周（已在近期更新） |
| **#1298** | skill‑creator trigger 隔离 & Windows 支持 | 提升 Skill 触发评估的准确性，解决跨平台错误 | 2‑3 周（涉及底层改动） |
| **#1980** | webapp‑testing shell‑injection 修复 | 直接消除安全漏洞，所有用户受益 | 1 周（已通过安全审查） |
| **#1792** | docx LibreOffice 超时与校验 | 增强文档处理可靠性，防止误报 | 1‑2 周 |
| **#1703** | md2video‑audio | 开创“一键文档 → 视频”工作流，受内容创作者热捧 | 2‑4 周（需要完善多语言 TTS） |
| **#1771** | proofcore‑contract‑auditor | 为区块链开发者提供链上可验证审计，市场需求大 | 3‑4 周（需安全审计） |
| **#525** | pyxel 游戏开发 Skill | 扩展 Claude Code 到游戏/教育领域，社区好评 | 2‑3 周（依赖外部库兼容） |

> **这些 PR 均已在 Issue/PR 区产生大量技术讨论且作者持续更新，预计在下一个发布周期（Claude Code 2.2.x）前合并的概率最高。**

---

## 4. Skills 生态洞察

> **一句话总结：** 社区当前最集中诉求是 **“提升 Skills 的安全可信、跨平台可靠性，并通过组织共享与新业务（Web3、媒体、记忆压缩）实现更高效的工作流自动化”。**

---

*以上报告基于截至 2026‑12‑04 的公开 PR 与 Issue 数据，供内部产品规划、社区运营与技术优先级决策参考。*  

---

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期**: 2026-12-04  
**数据来源**: github.com/openai/codex

---

## 1. 今日速览
过去24小时内，OpenAI Codex 仓库发布了 **10 个 Rust 版本快照**（`v0.175.0-alpha.16` 至 `v0.175.0-alpha.25`），主要集中在 CLI 的测试代码重构和配置管理优化。社区反馈的热点问题集中在 **Windows 平台沙箱与权限管理**（如 `networkAccess` 配置失效、应用崩溃）以及 **ChatGPT Web/桌面端连接不稳定**。开发者对 **安全策略限制**（如 Cybersecurity Policy 阻断）的抱怨显著增加，同时关于 **TUI（终端界面）交互体验** 的改进请求也保持活跃。

---

## 2. 版本发布
### Rust CLI Alpha 快照更新
OpenAI 发布了连续 10 个 Rust 版本快照，主要集中在测试基础设施和配置层的优化，而非功能性的重大更新。核心改动包括：
*   **测试代码重构**: 大量 PR（如 #65544, #65540, #65533）旨在简化测试 fixtures，减少重复代码，提升 CI/CD 效率。
*   **配置管理优化**: 修复了配置加载、参数解析和权限配置的边界情况（如 #65562, #65554）。
*   **Guardian 机制改进**: 优化了 Guardian（审核代理）的通道描述处理，防止因描述过长或重复导致路由失败（如 #65520, #65527）。
*   **MCP 配置简化**: 共享测试 fixtures，改善 Model Context Protocol 的配置测试体验（如 #65555）。

---

## 3. 社区热点 Issues

### 🔴 高频 Bug 报告 (Windows & 安全策略)
1.  **#50182**: Codex Cloud 无法发现当前环境 (42 👍)
    *   **重要性**: 影响云端协作的核心功能，用户反馈 Token 刷新成功但无法识别环境。
2.  **#53278**: Windows 沙箱设置 `networkAccess=false` 强制生效 (36 👍)
    *   **重要性**: 影响所有 Windows 用户的网络连接权限，导致无法访问外部 API。
3.  **#62722**: Windows 快速重启报错 "Connection for host ID local not found" (35 👍)
    *   **重要性**: 影响桌面应用的用户体验，导致会话状态丢失。
4.  **#33685**: ChatGPT Web 每周限制像旧版 5 小时限制一样快速耗尽 (32 👍)
    *   **重要性**: 涉及 API 限流策略变更，直接影响高阶订阅用户的日常使用。
5.  **#58184**: 安全策略拦截导致 "This content can’t be shown" (11 👍)
    *   **重要性**: 涉及网络安全请求的权限门槛，用户需申请特定权限（Daybreak）才能访问。

### 🟡 体验与兼容性问题
6.  **#63226**: ChatGPT Web 出现 "A temporary limit is preventing this chat from loading" 错误 (16 👍)
    *   **重要性**: 阻塞所有现有会话的加载，属于大规模服务端故障。
7.  **#59941**: Windows 更新后本地命令执行失败 (14 👍)
    *   **重要性**: 严重阻碍本地工具调用能力，涉及系统级安全环境初始化错误。
8.  **#64084**: Windows 桌面更新导致审批选择器丢失 (9 👍)
    *   **重要性**: 影响用户对 AI 操作权限的控制，属于回归性问题。
9.  **#64953**: Desktop 忽略 AGENTS.md 启动指令 (8 👍)
    *   **重要性**: 影响开发者自定义 Agent 行为的能力。
10. **#64163**: macOS 权限下拉菜单消失，无法选择全选 (2 👍)
    *   **重要性**: 影响权限配置的可用性。

---

## 4. 重要 PR 进展

本次更新的 PR 数量较多，**10 个 PR 均已关闭 (CLOSED)**，显示出 OpenAI 在 24 小时内集中修复了测试基础设施和配置逻辑。

1.  **#65564**: **允许按模型覆盖 Code Mode 工具目录格式**
    *   **内容**: 修复了运行时配置统一性问题，现在特定模型可以拥有独立的工具格式定义。
2.  **#65563**: **限制 `--approve-for-me` 仅在初始会话生效**
    *   **内容**: 修复了权限预设可能影响后续会话或强制启动嵌入式服务器的 Bug。
3.  **#65560**: **触发 Direct Apps 工具启动时发射里程碑事件**
    *   **内容**: 改进监控和调试能力，确保工具调用的生命周期事件能被正确捕获。
4.  **#65551**: **保持托管多代理技能指导与自定义模式提示**
    *   **内容**: 修复了覆盖自定义模式时丢失技能文档阅读指令的问题。
5.  **#65518**: **在 TypeScript 失败测试中等待 CLI 退出**
    *   **内容**: 修复测试清理阶段的竞态条件，防止临时目录被过早删除。
6.  **#65517**: **按行为组织 `codex-config` 测试模块**
    *   **内容**: 代码重构，将配置测试按逻辑（解析、约束、合并）分组，提高可维护性。
7.  **#65531**: **在审阅者压缩中跳过 Guardian 历史检查点**
    *   **内容**: 优化数据持久化逻辑，避免对 Guardian 进行冗余的检查点保存。
8.  **#65520**: **截断过大的 Guardian 通道描述**
    *   **内容**: 修复因描述超过 512 字节导致路由拒绝的 Bug。
9.  **#65555**: **使用共享 fixtures 简化 MCP 配置测试**
    *   **内容**: 提升测试覆盖率，确保配置重载后所有字段正确更新。
10. **#65554**: **合并网络权限配置测试**
    *   **内容**: 复用测试数据，减少代码重复，确保代理配置逻辑的一致性。

---

## 5. 功能需求趋势

从 Issue 数据中可以提炼出以下社区关注方向：

*   **网络与连接稳定性**: 关于 "Temporary limit" 错误、Cloud 环境发现失败、以及 TLS 连接问题的反馈最为集中，表明用户对网络层的健壮性有较高期待。
*   **权限与沙箱控制**: Windows 平台上的权限配置（`networkAccess`, `permission_profile`）是最大的痛点，特别是沙箱环境对本地工具（如 Obsidian CLI, PowerShell）的拦截。
*   **安全策略透明度**: 用户对 "Daybreak" 权限、Cybersecurity Policy 阻断以及安全检查的触发机制感到困惑，急需更清晰的文档和配置选项。
*   **跨平台一致性**: Windows 和 macOS 的体验差异明显，尤其是桌面应用的更新回归和 UI 元素（如下拉菜单、审批选择器）的消失。

---

## 6. 开发者关注点

*   **CLI 测试基础设施**: 大量 PR 旨在解决测试中的重复代码和竞态条件，这表明项目正致力于提高代码质量和 CI 稳定性。
*   **配置管理的复杂性**: 随着功能增多，配置文件的层级（如多模型覆盖、权限 Profile、Agent 配置）变得复杂，开发者需要更清晰的文档和调试工具。
*   **TUI 交互体验**: 虽然核心功能在优化，但关于 TUI（终端界面）的 UI 交互问题（如 Markdown 图片查看、控制台污染）依然存在，说明 UI/UX 团队仍有改进空间。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报
**日期**: 2026-12-04  
**来源**: [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

---

## 1. 今日速览
Gemini CLI 发布了 **v0.73.0-nightly.20261203** 版本，修复了 Web 搜索工具超时导致 Agent 卡死的关键 Bug。与此同时，社区活跃度持续高涨，Agent（子代理）系统依然是核心讨论焦点，涉及性能优化、沙箱安全及 AST（抽象语法树）感知能力等高阶功能需求。

---

## 2. 版本发布
**v0.73.0-nightly.20261203.gd2d10b90a**
*   **修复内容**: 修复了 `google_web_search` 工具在请求超时或服务器返回可重试错误时，Agent 会无限期等待或卡死的问题。通过添加时间限制并在中止时停止重试，提升了 Agent 的健壮性。
*   **贡献者**: 新贡献者 `@sanvisasanapuri` 首次提交。

---

## 3. 社区热点 Issues (Top 10)

1.  **[P1] Subagent 在达到 MAX_TURNS 后恢复机制异常**
    *   **摘要**: `codebase_investigator` 子代理在达到最大轮次限制后，错误地报告状态为 "GOAL success"，掩盖了中断事实。
    *   **重要性**: P1 级别，影响代码调查功能的准确性。
    *   **链接**: [#22323](https://github.com/google-gemini/gemini-cli/issues/22323)

2.  **[P1] Generalist Agent 持续挂起**
    *   **摘要**: Agent 在执行文件夹创建等简单操作时会永久挂起，即使禁用子代理可缓解该问题。
    *   **重要性**: 严重影响用户体验，导致工具不可用。
    *   **链接**: [#21409](https://github.com/google-gemini/gemini-cli/issues/21409)

3.  **[P2] 利用模型的原生 Bash 能力进行无依赖沙箱执行**
    *   **摘要**: 建议利用 Gemini 3 模型对 POSIX 工具的熟悉度，在不牺牲安全性的前提下提升代码库操作效率。
    *   **重要性**: 涉及架构层面的能力增强，提升 Agent 操控系统的能力。
    *   **链接**: [#19873](https://github.com/google-gemini/gemini-cli/issues/19873)

4.  **[P2] Browser Agent 忽略 settings.json 配置覆盖**
    *   **摘要**: 浏览器代理完全忽略全局或项目级别的 `settings.json` 中的 `maxTurns` 等配置。
    *   **重要性**: 配置管理问题，影响用户对代理行为的控制。
    *   **链接**: [#22267](https://github.com/google-gemini/gemini-cli/issues/22267)

5.  **[P2] AST 感知文件读取与搜索**
    *   **摘要**: 探讨使用 AST 工具（如 `tilth` 或 `glyph`）进行更精确的代码读取，减少 Token 消耗和误读。
    *   **重要性**: 性能与精度优化，解决大文件上下文管理痛点。
    *   **链接**: [#22745](https://github.com/google-gemini/gemini-cli/issues/22745)

6.  **[P2] Gemini CLI 在工具数超过 128 个时遇到 400 错误**
    *   **摘要**: 当可用工具过多时，API 返回 400 错误。建议 Agent 更智能地限制工具范围。
    *   **重要性**: 伴随功能扩展（如 MCP 服务器）必然出现的性能瓶颈。
    *   **链接**: [#24246](https://github.com/google-gemini/gemini-cli/issues/24246)

7.  **[P2] Agent 应停止或劝阻破坏性行为**
    *   **摘要**: 模型在执行 Git 操作或数据库维护时，偶尔会使用 `git reset --force` 等危险命令，需增加安全护栏。
    *   **重要性**: 安全性关注，防止 Agent 误操作导致数据丢失。
    *   **链接**: [#22672](https://github.com/google-gemini/gemini-cli/issues/22672)

8.  **[P2] Agent 不够主动使用 Skills 和 Sub-agents**
    *   **摘要**: 模型在执行相关任务时缺乏自主调用自定义 Skills（如 Gradle, Git）的意愿。
    *   **重要性**: 体验优化，降低用户手动干预频率。
    *   **链接**: [#21968](https://github.com/google-gemini/gemini-cli/issues/21968)

9.  **[P2] Browser Agent 在 Wayland 环境下失败**
    *   **摘要**: 浏览器子代理在 Wayland 显示服务器上无法正常工作。
    *   **重要性**: 跨平台兼容性问题。
    *   **链接**: [#21983](https://github.com/google-gemini/gemini-cli/issues/21983)

10. **[P2] Agent 在创建 Vite 应用时卡在交互提示**
    *   **摘要**: Agent 在自动生成项目时无法处理交互式命令行提示。
    *   **重要性**: 自动化工作流中的常见中断点。
    *   **链接**: [#22465](https://github.com/google-gemini/gemini-cli/issues/22465)

---

## 4. 重要 PR 进展 (Top 10)

1.  **[Fix] 为 Web 搜索添加时间限制并停止中止重试** (#30415)
    *   **内容**: 修复了导致 Agent 长时间挂起的 Web Search 工具超时问题。
    *   **状态**: Closed (已合并)

2.  **[Docs] 文档化委托给外部 CLI Agent** (#30603)
    *   **内容**: 补充了 `!{...}` 语法调用外部终端代理的文档，解释了交互标志和 stdout 溢出等机制。
    *   **状态**: Open

3.  **[Refactor] 使用多阶段 Node 22 运行时构建 Docker** (#30601)
    *   **内容**: 优化 Docker 构建，将 CLI 打包为自包含的二进制文件，减少 `node_modules` 体积。
    *   **状态**: Open

4.  **[Fix] 修复 MCP 工具批准与工具定义的绑定** (#30478)
    *   **内容**: 修复了 MCP 服务器重新注册工具后，旧的批准记忆被错误应用的问题，防止安全漏洞。
    *   **状态**: Open

5.  **[Fix] 修复 SSRF 防护中 DNS 主机名和重定向问题** (#30477)
    *   **内容**: 防止 Web Fetch 工具通过 DNS 重定向或代理劫持攻击，防止服务器端请求伪造 (SSRF)。
    *   **状态**: Open

6.  **[Fix] 修复媒体 Token 计数在用户取消时未取消的问题** (#30533)
    *   **内容**: 在用户取消回合时，正确取消媒体 Token 计数的 HTTP 请求，防止后台资源浪费。
    *   **状态**: Open

7.  **[Fix] 修复 read_many_files 跳过二进制资产的问题** (#30468)
    *   **内容**: 修复了当指定 `--include-directories` 时，对图片、PDF 等二进制资产读取失败的问题。
    *   **状态**: Open

8.  **[Fix] 使旧工具响应折叠操作幂等并批量门控** (#30597)
    *   **内容**: 优化内存压力下的历史压缩逻辑，使其幂等化，避免在长会话中丢失缓存。
    *   **状态**: Open

9.  **[Fix] 修复 MCP 诊断中的底层错误传播** (#30527)
    *   **内容**: 在非交互模式下正确报告错误，不再错误建议运行交互式 `/mcp list`。
    *   **状态**: Open

10. **[Fix] 修复 OAuth Token 与服务器 URL 的绑定** (#30475)
    *   **内容**: 确保存储的 OAuth Token 仅在匹配的 MCP 服务器 URL 下使用，防止 Token 泄露。
    *   **状态**: Open

---

## 5. 功能需求趋势
1.  **Agent 系统稳定性与控制**: 无论是 Web 搜索挂起还是交互式提示卡死，社区对 Agent 的稳定性（P1 级 Bug）表现出了极大的关注。
2.  **安全与合规**: SSRF 防护、OAuth Token 绑定、破坏性行为劝阻等安全相关的 PR 和 Issue 占据了很大比例。
3.  **性能优化与上下文管理**: AST 感知工具、Token 消耗控制、媒体请求取消是提升效率的关键方向。
4.  **MCP (Model Context Protocol) 集成**: 随着 MCP 工具数量的增加，如何管理工具列表（如限制范围）、绑定批准和诊断错误成为新热点。

---

## 6. 开发者关注点
*   **工具滥用与清理**: 模型频繁生成散落在各处的临时脚本，导致清理困难，社区呼吁更严格的目录管理和清理机制。
*   **配置管理的透明度**: Browser Agent 忽略配置、MCP Token 绑定失效等问题，反映了配置与执行层解耦带来的复杂性。
*   **长会话体验**: 在长时间对话中，如何保持上下文缓存（Prompt Caching）不丢失、避免 Token 无限膨胀是核心痛点。
*   **跨平台兼容性**: Wayland 环境下的浏览器代理支持、不同操作系统的交互式提示处理。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期**: 2026-12-04  
**来源**: github.com/github/copilot-cli

---

## 1. 今日速览

GitHub Copilot CLI 发布了 **v1.0.120** 版本，重点增强了扩展加载机制（支持 `--extension-preload` 标志）并优化了无障碍体验（如盲测模式支持）。社区活跃度较高，当前有 50 个 Issue 正在处理中，主要聚焦于 **MCP（Model Context Protocol） OAuth 令牌管理**、**会话恢复** 以及 **桌面端集成** 的稳定性问题。

---

## 2. 版本发布：v1.0.120 (2026-12-03)

**主要更新**:
- **扩展增强**: 新增 `--extension-preload` 可重复标志，允许在本地 CLI 会话启动前加载受信任的 Node.js 模块。
- **盲测模式**: 引入 `--blind` 标志配合 `--model` 使用，可在盲测评估过程中隐藏终端中选定的模型信息。
- **权限管理**: 现在支持一次性批准用户安装的扩展，适用于所有仓库或特定文件夹。
- **交互优化**: 在 `/settings` 中按 `Esc` 键会等待待处理的编辑完成后再关闭对话框。
- **Bug 修复**: 修复了 MCP 插件重载时与目录切换重叠导致的重复警告，以及 Windows 环境下沙箱命令的问题。

**发布版本**: v1.0.120, v1.0.120-2, v1.0.120-1, v1.0.120-0

---

## 3. 社区热点 Issues

以下为过去 24 小时内评论数最多且状态活跃的 10 个 Issue：

**1. [CLOSED] Sessions become unrevivable: a stale `inuse.<pid>.lock` from a crashed host is never reclaimed**
- **作者**: daveroama | **评论**: 6
- **摘要**: 某些会话无法恢复，即使 `events.jsonl` 数据完好。原因是崩溃的主机留下了无法回收的 `inuse.<pid>.lock` 文件，导致会话被阻塞。
- **重要性**: 影响会话持久化机制，可能导致用户工作丢失。

**2. [OPEN] MCP OAuth tokens for HTTP servers not reliably reused across sessions**
- **作者**: DaveHolden2025 | **评论**: 6
- **摘要**: 对于使用 OAuth 的 HTTP MCP 服务器，缓存键重复导致 token 未能复用，迫使用户频繁重新认证。
- **重要性**: 影响远程 MCP 服务的稳定性和使用体验。

**3. [CLOSED] v1.0.115 remote CLI session switch hangs with reported memory leak**
- **作者**: haroldrandom | **评论**: 5
- **摘要**: 从本地 CLI 切换到远程 CLI 会话时出现内存泄漏和日志风暴，导致本地机器卡死。
- **重要性**: 严重影响远程协作功能的可用性。

**4. [OPEN] Remote MCP (OAuth): connection is closed at access-token expiry**
- **作者**: jesse-connop | **评论**: 2
- **摘要**: OAuth 保护的 MCP 服务器在访问令牌过期后连接断开，模型提示服务器离线，用户体验差。
- **重要性**: 关键功能可用性问题。

**5. [OPEN] Feature Request: Local auto-memory (agent-initiated, no remote storage)**
- **作者**: loganrosen | **评论**: 3
- **摘要**: 企业用户因安全顾虑禁用远程存储，导致 CLI 无法积累知识。
- **重要性**: 满足企业级安全合规需求。

**6. [OPEN] Voice: make the transcription language configurable**
- **作者**: yaccob | **评论**: 2
- **摘要**: 语音转写当前硬编码为自动检测，对非英语用户造成困扰。
- **重要性**: 提升多语言用户体验。

**7. [OPEN] Copilot CLI 1.0.117 omits edit from the model tool catalog in non-interactive mode**
- **作者**: pflandry | **评论**: 1
- **摘要**: 在非交互模式下，即使显式包含 `edit` 工具，模型请求序列也不包含该工具，导致无法修改临时文件。
- **重要性**: 限制自动化脚本的能力。

**8. [OPEN] Feature: Emit a dedicated event when user switches to a custom agent**
- **作者**: Arithmomaniac | **评论**: 1
- **摘要**: 用户通过 `/agent` 切换自定义代理时，缺乏专门的信号事件，难以进行插件开发。
- **重要性**: 生态扩展性需求。

**9. [OPEN] Hooks: include the tool call id in preToolUse, postToolUse**
- **作者**: LoopGlitch26 | **评论**: 1
- **摘要**: Hook 输入缺少工具调用 ID，导致难以追踪具体的工具调用上下文。
- **重要性**: 插件开发中的追踪需求。

**10. [OPEN] [Windows] --sandbox gives powershell an open stdin pipe**
- **作者**: BATTERIA | **评论**: 0
- **摘要**: Windows 环境下启用沙箱模式时，`rg` 命令会无限期阻塞。
- **重要性**: 平台兼容性问题。

---

## 4. 重要 PR 进展

*注：过去24小时内无 Pull Requests 更新。*

---

## 5. 功能需求趋势

从当前 Issue 和 Discussion 中，社区关注的功能方向主要集中在：

1.  **MCP 协议增强与 OAuth 管理**:
    *   社区迫切需要更稳定的远程 MCP 连接和令牌缓存机制，特别是 OAuth 令牌的跨会话复用。
    *   对 Google Workspace 等 OAuth 提供商的支持正在改进中。

2.  **会话管理与数据安全**:
    *   会话恢复机制（防止崩溃导致数据丢失）是核心痛点。
    *   企业用户强烈要求支持 **本地离线记忆**，以避免将敏感数据上传到远程服务器。

3.  **桌面端体验优化**:
    *   社区反馈大量请求，强调 **Copilot Desktop App** 是不可或缺的体验，并呼吁加强对 macOS 和 Windows 的原生支持。

4.  **可视化与交互**:
    *   希望改进推理过程（Reasoning）的显示方式，如支持全量持久化输出或自动折叠。
    *   语音输入的语言配置需求上升。

---

## 6. 开发者关注点

*   **稳定性**: 远程会话切换时的内存泄漏和会话“僵尸锁”问题最为严重，阻碍了自动化工作流的可靠性。
*   **配置灵活性**: 非交互模式下的工具限制（如 `edit` 工具缺失）限制了 CLI 的自动化潜力。
*   **插件生态**: 开发者希望获取更多事件信号（如 Agent 切换、工具调用 ID），以便开发更复杂的插件和监控工具。
*   **性能瓶颈**: 长会话中推理输出占用屏幕空间导致无法看到答案，是高频反馈的功能优化点。

---

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报
**日期：** 2026-12-04  
**分析对象：** [anomalyco/opencode](https://github.com/anomalyco/opencode)

---

## 1. 今日速览
OpenCode 社区在 v2.4.4 版本发布后活跃度显著提升。社区主要聚焦于 v2.4.4 带来的新特性（如 HTTP Hooks 自定义响应）的稳定性，同时针对 **Windows 平台**的 UI 体验（控制台黑框闪烁、权限弹窗遮挡）、**TUI 终端**的渲染性能以及 **Code Mode** 的可靠性修复展开了密集讨论。此外，针对 DeepSeek 等开源模型在 v2 中的“思考块”处理逻辑也引发了技术关注。

---

## 2. 版本发布：v2.4.4
本次更新重点增强了插件系统的灵活性与 HTTP 交互能力。

*   **自定义 HTTP 响应支持**：插件通过 `session.http.request` Hook 现在可以直接设置 `event.response` 来拦截或模拟模型请求，极大简化了网关、Mock 服务及请求拦截的开发。
*   **稳定性修复**：修复了 Ubuntu 26.04 启动崩溃（SIGILL）、AMD Token Lab API Key 错误以及 Code Mode 在重启后恢复快照等关键 Bug。

---

## 3. 社区热点 Issues (Top 10)

| # | 标题 | 状态 | 重要性/关注点 |
| :--- | :--- | :--- | :--- |
| **#55446** | [Desktop/Web] Group sidebar sessions by project | 🔴 Open | **UI 体验核心需求**。用户强烈希望实现类似 Codex 的“项目视图”分组，目前侧边栏为扁平列表，影响多项目管理的效率。获赞 16。 |
| **#52266** | [Windows] Console window flashes black on spawn | 🔴 Open | **高频 Windows Bug**。Git 等进程每秒闪烁黑窗口，严重影响桌面端体验，多次被重报。获赞 8。 |
| **#58781** | [Desktop] Free Usage Exceeded on all free models | 🔴 Open | **付费订阅痛点**。1.19.4 版本所有免费模型突然报错，阻碍了免费用户的正常使用。获赞 10。 |
| **#43039** | [2.0] Add no password flag for "opencode2 serve" | 🔴 Open | **服务端配置**。V2 默认开启鉴权，用户缺乏跳过鉴权的选项，可能影响本地开发/内网部署的便利性。获赞 43（高热度）。 |
| **#27689** | [FEATURE] Drag-and-drop for Office files | 🔴 Open | **文件交互增强**。支持拖拽 .docx/.xlsx 到聊天窗口，提升非代码文件的交互体验。获赞 0（新功能）。 |
| **#59664** | [TUI] False "Copied to clipboard" toast | 🔴 Open | **Linux/TUI 体验**。在 VTE/容器环境下，OSC52 未实现导致误报复制成功，困扰 Linux 用户。获赞 0。 |
| **#66577** | [MCP] Slow-starting local server handshake fails | 🔴 Open | **MCP 协议兼容性**。v2.4.0 引入的自动协议探测导致慢启动服务握手失败，破坏了本地 MCP 工具连接。获赞 0。 |
| **#68019** | [macOS] Duplicate subscription entries | 🔴 Open | **订阅管理 Bug**。Go 订阅在添加 Workspace 时出现重复条目，UI 显示混乱。获赞 0。 |
| **#68060** | [v2] Drops unsigned thinking blocks | 🔴 Open | **模型兼容性**。v2 对 Anthropic 兼容的开源模型（如 DeepSeek）丢弃了空的签名思考块，导致模型逻辑丢失。获赞 0。 |
| **#68013** | [Linux] WarpTerminal TERM_PROGRAM breaks shell | 🔴 Open | **终端环境兼容**。在 Warp 等终端中继承环境变量导致提示符渲染异常。获赞 0。 |

---

## 4. 重要 PR 进展 (Top 10)

| # | 标题 | 状态 | 内容摘要 |
| :--- | :--- | :--- | :--- |
| **#68062** | fix(schema): accept compatibility.requireSignature | 🔴 Open | **修复思考块丢失**。修复 v2 对 DeepSeek 等模型空签名思考块的处理逻辑，确保模型推理内容不丢失。 |
| **#68061** | feat(tui): syntax highlighting commands in permission prompts | 🔴 Open | **TUI 体验优化**。在 TUI 权限请求中为 Shell 命令添加语法高亮，提升可读性（关联 Issue #54700）。 |
| **#68047** | feat(app): turn on the New question UI in every build | 🔴 Open | **UI 变更**。将“新问题 UI”设为默认开启，替代原有的传统问答模式。 |
| **#63542** | fix(desktop): recover the SSH service when its port is taken | 🔴 Open | **SSH 连接恢复**。解决 SSH 端口被占用时连接失败的问题，提升断线重连的健壮性。 |
| **#67070** | fix(core): stop a machine process whose output can't be resumed | 🔴 Open | **进程管理**。修复机器进程断线后输出无法恢复时的僵尸进程问题，防止资源泄漏。 |
| **#68000** | fix(codemode): record interrupted sub-calls separately | 🔴 Open | **Code Mode 健壮性**。改进 Code Mode 中子调用的错误记录机制，使其与普通错误区分开，便于调试。 |
| **#68054** | fix(app): keep saving persisted stores edited inside a transition | 🔴 Open | **数据持久化**。修复在状态过渡中编辑持久化存储时的保存丢失问题，关联 Tab 编辑功能。 |
| **#67482** | fix(core): use the Modelfile num_ctx as the Ollama context limit | 🔴 Open | **Ollama 支持**。修复 Ollama 上下文长度限制读取错误，确保使用 Modelfile 中的 `num_ctx` 设置。 |
| **#68053** | fix(core): don't resend an MCP tool call cut off by a reconnect | 🔴 Open | **MCP 重连逻辑**。防止在 MCP 会话过期重连时，重复发送正在进行的工具调用请求。 |
| **#68042** | fix(core): keep a shell's output until its call reads it | 🔴 Open | **Shell 输出缓冲**。修复 Shell 输出被过早清理导致工具读取不到完整数据的问题。 |

---

## 5. 功能需求趋势

1.  **项目视图与分组管理**：用户强烈要求在桌面和 Web 端实现“项目视图”，按项目分组会话和会话列表，以应对日益复杂的工作流。
2.  **TUI 渲染性能与体验**：社区对 TUI 的渲染边界、语法高亮以及长思考块的折叠/展开体验有较高要求，希望避免长文本填满整个屏幕。
3.  **多模型与开源模型兼容**：随着 DeepSeek、GLM 等开源模型的流行，社区关注 OpenCode v2 在处理非 Anthropic 协议模型（特别是思考块 Thinking Blocks）时的兼容性和稳定性。
4.  **桌面端环境兼容性**：针对 Windows (控制台闪烁)、macOS (UI 模糊)、Linux (终端环境变量) 的环境适配问题反馈集中。

---

## 6. 开发者关注点

*   **Windows 平台稳定性**：控制台窗口频繁闪烁是 Windows 用户反馈最集中的痛点，直接影响使用舒适度。
*   **Code Mode (代码模式) 的可靠性**：随着 Code Mode 成为核心功能，开发者关注其在服务重启、进程中断和输出读取时的数据完整性和恢复能力。
*   **权限请求 UX (UX)**：当命令过长时，权限弹窗无法滚动、内容被遮挡的问题严重阻碍了长链命令的执行，急需改进交互设计。
*   **MCP (Model Context Protocol) 连接管理**：本地 MCP 服务的自动探测协议、重连机制以及工具调用的幂等性是开发者和高级用户关注的重点。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报
**日期**: 2026-12-04  
**数据源**: github.com/badlogic/pi-mono  
**分析师**: AI 开发工具技术分析师

---

## 1. 今日速览
Pi 1.8.0 版本今日发布，主要聚焦于 **MCP 协议的 2026-07-28 无状态修订支持**，解决了部分服务器初始化问题。社区活跃度较高，今日共有 41 个 Issue 更新，重点集中在 Agent 长会话上下文管理、TUI 界面交互优化以及多模型兼容性修复上。

---

## 2. 版本发布
**v1.8.0 (2026-12-04)**

*   **核心更新**:
    *   **MCP 协议升级**: 支持 `2026-07-28` 协议版本的无状态模式，兼容拒绝 `initialize` 的服务器，或通过显式配置强制使用该协议。
    *   **配置优化**: 修复了 `mcp.json` schema URL 返回 404 的文档问题（Issue #12800 已关闭）。
*   **影响**: 优化了与符合新协议标准的 MCP 服务器的交互体验。

---

## 3. 社区热点 Issues (Top 10)

1.  **[ai] preserve structured provider failure metadata through AssistantMessage** [#11071](https://github.com/earendil-works/pi/issues/11071)
    *   **重要性**: 高。开发者需要更精确的错误诊断信息来处理终端错误事件。
    *   **原因**: Cherry Studio Mobile 需要这些元数据来辅助重试逻辑，目前缺乏统一的类型化契约。

2.  **[bug] Too many input images stop the agent task** [#10162](https://github.com/earendil-works/pi/issues/10162)
    *   **重要性**: 高。阻碍了 Pi 作为长期运行 Agent（如 PR 陪跑、QA 测试）的稳定性。
    *   **原因**: 长会话中图像输入过多时，Agent 任务会被意外终止。

3.  **[bug] OpenAI drops reasoning items (prefix_mismatch)** [#12367](https://github.com/earendil-works/pi/issues/12367)
    *   **重要性**: 高。影响推理模型（Reasoning Models）的功能完整性。
    *   **反馈**: 更新至 1.6.0 后偶发出现，导致推理内容丢失。

4.  **[bug] Fullscreen TUI: middle-click is swallowed** [#10640](https://github.com/earendil-works/pi/issues/10640)
    *   **重要性**: 中。影响 TUI 用户的操作习惯和体验。
    *   **原因**: 新版鼠标事件处理逻辑导致中键点击失效，Composer 粘贴功能受影响。

5.  **[bug] deepseek-v4.1-flash thinking loops** [#12794](https://github.com/earendil-works/pi/issues/12794)
    *   **重要性**: 高。涉及特定模型在高并发/长会话下的稳定性。
    *   **现象**: 升级至 1.5.0 后，`deepseek-v4.1-flash` 在 `thinking=high` 模式下出现死循环，单块思考内容达 20 万字符。

6.  **[bug] searchTools() returns full tool descriptions — 36KB per call** [#12165](https://github.com/earendil-works/pi/issues/12165)
    *   **重要性**: 中。上下文窗口利用率问题。
    *   **数据**: 搜索工具调用 73 次，消耗了会话总上下文的 25%，严重挤占模型输入空间。

7.  **[bug] Windows Git Bash: bash tool turns \\ into \** [#12709](https://github.com/earendil-works/pi/issues/12709)
    *   **重要性**: 中。跨平台兼容性问题，影响 Windows 用户。
    *   **现象**: 在 Git Bash 环境下，路径转义字符处理错误导致正则和文件操作失败。

8.  **[bug] Pi read tool has issue reading images on Desktop (macOS)** [#12696](https://github.com/earendil-works/pi/issues/12696)
    *   **重要性**: 中。桌面端截图阅读功能异常。
    *   **原因**: 系统权限检查 (`fs.access()`) 在某些环境下过于严格，导致合法截图被误拦截。

9.  **[bug] openai-codex model catalog omits contextWindow** [#12804](https://github.com/earendil-works/pi/issues/12804)
    *   **重要性**: 中。模型配置准确性问题。
    *   **现象**: Codex 模型的上下文窗口显示错误（272K/500K），导致用户无法准确选择模型。

10. **[bug] Invalid JSON in keybindings.json silently fails** [#12739](https://github.com/earendil-works/pi/issues/12739)
    *   **重要性**: 低但影响体验。配置文件解析容错性差。
    *   **现象**: JSON 语法错误（如尾随逗号）导致按键绑定完全失效，且无报错提示。

---

## 4. 重要 PR 进展 (Top 10)

1.  **[fix] keep /mcp session changes when an extension re-registers its MCP server** [#12798](https://github.com/earendil-works/pi/pull/12798)
    *   **内容**: 修复了扩展重新注册 MCP 服务器时，用户在 `/mcp` 中设置的 "Disable" 或暴露状态丢失的问题。

2.  **[fix] register editor and footer before first paint** [#12796](https://github.com/earendil-works/pi/pull/12796)
    *   **内容**: 解决扩展在 `session_start` 时替换编辑器或页脚，导致首次渲染显示默认组件的问题。

3.  **[feat] add DeepInfra, Nebius, Ollama Cloud, Scaleway, SiliconFlow, and StepFun providers** [#11370](https://github.com/earendil-works/pi/pull/11370)
    *   **内容**: 新增多个云推理提供商支持，扩展了模型生态。

4.  **[fix] kill whole process trees of bash commands on Windows** [#11854](https://github.com/earendil-works/pi/pull/11854)
    *   **内容**: 修复 Windows 下执行 `bash` 和 PowerShell 命令时，子进程无法被完全清理的内存泄漏问题。

5.  **[docs] add reference artifacts** [#12768](https://github.com/earendil-works/pi/pull/12768)
    *   **内容**: 补充 P4 页面 API、接口规范及各类组件的参考文档。

6.  **[feat] Google AI Ultra plan** [#12614](https://github.com/earendil-works/pi/pull/12614)
    *   **内容**: 新增 Google AI Ultra 计划支持（状态：Open）。

7.  **[feat] Orchestrator state** [#12795](https://github.com/earendil-works/pi/pull/12795)
    *   **内容**: 增加编排器状态管理功能（状态：Open）。

---

## 5. 功能需求趋势
*   **Agent 上下文优化**: 开发者强烈关注长会话下的上下文管理，包括 **图像输入限制**、**搜索工具的上下文开销** 以及 **自动压缩策略** 的准确性。
*   **MCP 扩展生态**: 随着 MCP 协议的普及，社区对 **扩展的生命周期管理**（如重新注册时的状态保留）以及 **更深的 TUI 扩展性** 产生了浓厚兴趣。
*   **跨平台兼容性**: Windows (Git Bash) 和 macOS (Rex) 环境下的路径处理和权限问题成为高频反馈点。

---

## 6. 开发者关注点
*   **推理模型稳定性**: OpenAI 和 DeepSeek 的推理模型在流式传输和长思考循环中存在兼容性隐患。
*   **错误诊断**: 目前 Provider 错误信息的结构化程度不足，缺乏统一的类型化契约，增加了上层应用处理的难度。
*   **配置容错**: 配置文件解析（如 JSON、Git 忽略规则）缺乏友好的错误提示，导致调试成本增加。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报 (2026-12-04)

## 1. 今日速览
今日发布 **v0.29.3** 版本，重点优化了 Web Shell 的交互体验，包括状态行预估提示、可点击停止按钮及多语言本地化支持。同时，TypeScript SDK 发布至 v0.1.44，捆绑了 CLI v0.29.3。社区活跃度高，CI 流程持续运行，大量 Issue 和 PR 涉及 Managed Agent、Session 管理及 Web Shell 体验优化。

## 2. 版本发布

### v0.29.3
- **主要更新**：Web Shell 体验全面升级。增加了状态行的预估时间提示、可点击的停止按钮，以及更清晰的 `Esc` 取消提示，所有四种语言均支持本地化运行时间显示。
- **SDK 同步**：`sdk-typescript-v0.1.44` 发布，捆绑了 CLI `v0.29.3`，已同步至 npm。

### v0.29.2-nightly
- **更新内容**：修复了 CI 流程中的取消逻辑（`cancel with force-cancel`），并完成了 Managed Agent 相关的测试流程。

## 3. 社区热点 Issues

1.  **[OPEN] Main CI failed: Managed Agent gate — HostedMonitorRunFaultGatesIT...** ([#18258](https://github.com/QwenLM/qwen-code/pull/18703))
    *   **重要性**：**最高优先级**。这是当前评论数最多的 Bug，涉及 CI 流程中的主机监控故障门禁测试，影响 SDK Java (full) 在 MySQL 8.4 环境下的稳定性。
2.  **[OPEN] Main CI failed: E2E Tests — cli/cron-tools.test.ts...** ([#18252](https://github.com/QwenLM/qwen-code/pull/18703))
    *   **重要性**：高。E2E 测试失败，影响默认 Cron 工具的注册流程，属于功能完整性问题。
3.  **[CLOSED] Main CI failed: Qwen Code CI — no test identified** ([#18264](https://github.com/QwenLM/qwen-code/pull/18703))
    *   **重要性**：中。CI 跑批失败，但报告显示主分支已通过，可能是误报。
4.  **[OPEN] External Workspace first file turns stall and lose the original Harness attachment** ([#18631](https://github.com/QwenLM/qwen-code/pull/18703))
    *   **重要性**：高。涉及外部工作空间会话的文件写入卡顿和附件丢失，影响多会话协作稳定性。
5.  **[OPEN] bug(serve): v0.28.7 worktree retention freezes event loop for 6-8 min** ([#18489](https://github.com/QwenLM/qwen-code/pull/18703))
    *   **重要性**：高。性能瓶颈，升级后导致服务端事件循环冻结 6-8 分钟，严重影响可用性。
6.  **[OPEN] load admission: Android 上 os.cpus() 返回 0 导致 ratio=Infinity** ([#18465](https://github.com/QwenLM/qwen-code/pull/18703))
    *   **重要性**：中。Android 环境下的兼容性问题，导致新会话被永久拒绝。
7.  **[OPEN] bug(core): FileChangedWatcher permanently misses a file written into a freshly created subdirectory** ([#16708](https://github.com/QwenLM/qwen-code/pull/18703))
    *   **重要性**：中。文件监听机制在子目录创建时的 Bug，可能导致文件变更无法被捕获。
8.  **[OPEN] Managed Agent rejects workspace files with an embedded external runtime client** ([#18460](https://github.com/QwenLM/qwen-code/pull/18703))
    *   **重要性**：中。关于嵌入式运行时客户端的验证问题，可能影响扩展生态。
9.  **[OPEN] feat(managed-agent): allow pinned AgentDefinition revisions in external Workspace sessions** ([#18416](https://github.com/QwenLM/qwen-code/pull/18703))
    *   **重要性**：中。功能增强，允许在会话中固定 AgentDefinition 版本，增强版本控制能力。
10. **[OPEN] Main CI failed: EventTransportMultiNodeGate...** ([#19040](https://github.com/QwenLM/qwen-code/pull/18703))
    *   **重要性**：中。多节点事件传输测试失败，影响高可用性场景。

## 4. 重要 PR 进展

1.  **[OPEN] feat(web-shell): add direct remote session access and read-only Host view** ([#19119](https://github.com/QwenLM/qwen-code/pull/18703))
    *   **内容**：实现远程会话的直接浏览器访问，以及只读查看内部 Host 会话的功能。
2.  **[OPEN] fix: unblock main's unit lanes (duplicate Hosted shard entry...)** ([#19128](https://github.com/QwenLM/qwen-code/pull/18703))
    *   **内容**：修复导致所有 PR 单元测试 lane 红灯的问题（数据重复和过时的 Code Mode 测试）。
3.  **[OPEN] feat(serve,web-shell): add direct remote session access and read-only Host view** ([#19119](https://github.com/QwenLM/qwen-code/pull/18703))
    *   **内容**：Phase 1 实现，允许普通远程子会话直接通过浏览器访问，并在侧边栏查看隐藏的 Host 会话。
4.  **[OPEN] fix(core): skip incomplete worktree snapshot pairs in unkeyed recovery** ([#18570](https://github.com/QwenLM/qwen-code/pull/18703))
    *   **内容**：修复工作树快照对齐问题，跳过不完整的快照对，提高恢复路径的健壮性。
5.  **[OPEN] fix(managed-agent): let a draining placement wait instead of a hard 409** ([#19124](https://github.com/QwenLM/qwen-code/pull/18703))
    *   **内容**：优化会话关闭时的状态处理，允许 draining 状态下的 Placement 等待，而非直接拒绝。
6.  **[OPEN] fix(core): recognize extension Mod metadata in hook validation** ([#18572](https://github.com/QwenLM/qwen-code/pull/18703))
    *   **内容**：修复扩展 hook 验证中对 Mod 元数据的识别，解决“不支持的 hook”警告问题。
7.  **[OPEN] perf(build): adopt TypeScript 7.0.2 native compiler via dual-track alias** ([#19101](https://github.com/QwenLM/qwen-code/pull/18703))
    *   **内容**：性能优化，引入 TypeScript 7.0.2 原生编译器作为默认，保留 5.8.3 用于工具链兼容。
8.  **[OPEN] ci: add PR cancel-in-progress and narrow specialized workflow paths** ([#19091](https://github.com/QwenLM/qwen-code/pull/18703))
    *   **内容**：CI 流程优化，为特定工作流添加 PR 取消功能，并收紧路径过滤，避免无效跑批。
9.  **[OPEN] feat(core): add DeepInfra provider preset, service_tier support...** ([#18082](https://github.com/QwenLM/qwen-code/pull/18703))
    *   **内容**：新增 DeepInfra 作为内置第三方提供商，支持 `service_tier` 路由和交互式模型选择面板。
10. **[OPEN] test(web-shell): cover artifact library refresh and cancellation** ([#17838](https://github.com/QwenLM/qwen-code/pull/18703))
    *   **内容**：增强 Web Shell 测试覆盖率，覆盖工件库刷新和取消操作的场景。

## 5. 功能需求趋势

1.  **远程会话与可视化增强**：社区对直接访问远程会话、查看只读 Host 会话（Side Panel）有强烈需求，旨在提升交互透明度。
2.  **多环境兼容性**：针对 Android (Termux) 和特定 Linux 配置的性能与兼容性问题反馈增多，要求更好的跨平台适配。
3.  **版本控制与隔离**：`pinned AgentDefinition revisions` 和 `external runtime client` 的支持成为重点，强调沙箱安全与版本可控。
4.  **本地化与用户体验**：持续推动 Web Shell 的多语言支持和 UI 细节优化（如预估时间、取消提示）。

## 6. 开发者关注点

*   **CI 稳定性**：目前 CI 流程中存在多个阻塞性问题（Managed Agent gate 和 E2E Tests 失败），严重阻碍开发流程。
*   **性能瓶颈**：`worktree retention` 导致的事件循环冻结问题已引起广泛注意，特别是在处理大量文件快照时。
*   **文件监听可靠性**：`FileChangedWatcher` 在特定场景下的漏监问题需要尽快修复，以确保文件操作的实时性。
*   **工具链升级**：开发者正在积极跟进 TypeScript 编译器的升级（TS 7.0.2），以提升构建和开发效率。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

**DeepSeek TUI 社区动态日报 – 2026‑12‑04**  
（来源：GitHub 仓库 `Hmbown/DeepSeek‑TUI`）

---

## 1️⃣ 今日速览  
- 社区正聚焦 **0.10.5 关键里程碑**：多项关于 Fleet、Agent、Skill 精简与运行时诊断的需求在 Issue 中快速迭代。  
- 多项 **安全与兼容性** 检查（Windows、Linux、HarmonyOS）在本日提交，体现项目对跨平台稳定性的持续关注。  
- 文档与依赖同步也在进行：最新的键位映射说明与 CI 依赖升级已提交 PR。

---

## 2️⃣ 版本发布  
> 本日暂无新 Release（过去 24 h 内无发布）。

---

## 3️⃣ 社区热点 Issues（精选 10 条）

| # | 标题 / 关键点 | 重要原因 | 社区热度（评论/👍） | 链接 |
|---|--------------|----------|-------------------|------|
| 6011 | **Token/成本诊断** – 在 TUI 中实现 per‑component、per‑model、缓存命中率等细粒度统计 | 直接解决 “会话成本黑箱” 的痛点，帮助运维与成本控制 | 17 评论 / 0 👍 | <https://github.com/codewhale-hq/Codewhale/issues/6011> |
| 5915 | **Fleet 模型持久化** – 让工作者视图可保存角色并始终显示 operator model 列表 | 提升大规模 Fleet 编排的可观测性与可管理性 | 5 评论 / 0 👍 | <https://github.com/codewhale-hq/Codewhale/issues/5915> |
| 7668 | **打开 /fleet、/agents、/whales** – 支持任务、已保存配置与子代理实时查看 | 为 0.10.5 引入完整的 Fleet/Agent 工作流，是功能完整性的关键 | 1 评论 / 0 👍 | <https://github.com/codewhale-hq/Codewhale/issues/7668> |
| 7486 | **简化 0.10.5** – 移除冗余实现、统一路径 | 项目进入“削枝”阶段，代码体积与维护成本将大幅下降 | 1 评论 / 0 👍 | <https://github.com/codewhale-hq/Codewhale/issues/7486> |
| 7237 | **统一 Web 渲染** – 让 `codewhale web` 只使用共享 React UI，淘汰独立 runtime_web | 防止 UI 跨平台分裂，降低后续 UI/插件兼容成本 | 1 评论 / 0 👍 | <https://github.com/codewhale-hq/Codewhale/issues/7237> |
| 7673 | **HarmonyOS 持久化 Store** – 子代理状态在 hmdfs 上被拒绝 | 首次在 HarmonyOS 上出现的兼容性缺陷，涉及跨平台持久化机制 | 0 评论 / 0 👍 | <https://github.com/codewhale-hq/Codewhale/issues/7673> |
| 7672 | **Fleet 读取错误** – “Selected Fleet is missing or unreadable” 报错 | 影响 Windows 桌面用户的启动体验，属于高频可复现错误 | 0 评论 / 0 👍 | <https://github.com/codewhale-hq/Codewhale/issues/7672> |
| 7671 | **OpenCode Go 模型端点** – 通过原生调度解析已认证模型的 chat 与 tool 能力 | 直接关联 0.10.5 引擎对外部模型的兼容性，是扩展生态的关键 | 0 评论 / 0 👍 | <https://github.com/codewhale-hq/Codewhale/issues/7671> |
| 7660 | **工具参数保真** – 在 schema 正规化时保留参数名与字面值 | 影响自定义工具的可用性，避免因名字冲突导致功能失效 | 0 评论 / 0 👍 | <https://github.com/codewhale-hq/Codewhale/issues/7660> |
| 7654 | **工具阶段超时误杀** – 1800 s watchdog 在 `request_user_input` 阶段误杀未响应的回合 | 直接导致用户交互被截断，影响交互流畅度与可靠性 | 0 评论 / 0 👍 | <https://github.com/codewhale-hq/Codewhale/issues/7654> |

> **挑选标准**：① 影响范围广（核心功能或跨平台）；② 与即将发布的 0.10.5 里程碑紧密相关；③ 社区讨论活跃或已产生明确需求。

---

## 4️⃣ 重要 PR 进展（全部 3 条）

| # | 标题 / 关键改动 | 影响范围 | 链接 |
|---|----------------|----------|------|
| 7674 | **键位文档修正** – 说明 `tui.toml` 已折叠进 `settings.toml`，去除已失效的 `TuiPrefs` 说明 | 文档准确性提升，防止新手误解配置路径 | <https://github.com/codewhale-hq/Codewhale/pull/7674> |
| 7566 | **依赖升级** – CI 中 `codewhale-hq/Codewhale` 从 commit `836ba65` 升级到 `4ba9a879` | 保持 CI 环境与主仓库同步，避免因旧依赖导致的构建失败 | <https://github.com/codewhale-hq/Codewhale/pull/7566> |
| 7655 | **本地化文档** – 为 Rapid‑MLX（Apple Silicon）新增 OpenAI‑兼容路由说明（中英双语） | 扩展本地模型支持文档，帮助用户快速上手新硬件加速后端 | <https://github.com/codewhale-hq/Codewhale/pull/7655> |

> **说明**：当前 PR 数量较少，均为文档或依赖层面的改动，说明核心功能的代码改动主要集中在 Issue 讨论阶段，尚未提交 PR。

---

## 5️⃣ 功能需求趋势（从 23 条 Issue 抽象）

| 关注方向 | 具体需求示例 | 背后动机 |
|----------|-------------|----------|
| **细粒度成本/上下文可视化** | Token、缓存命中率、工具调用错误模式的统计（#6011） | 运营与研发需要精准的成本控制与调优依据 |
| **Fleet/Agent 编排深化** | 持久化角色、实时任务视图、成员消息板（#5915、#7668、#7669） | 大模型集群化使用场景逐渐增多，需要更强的协作与监控能力 |
| **Skill 系统瘦身 & 动态加载** | 精简默认 skill 包、支持 Codex‑parity 动态加载（#7670） | 提升启动速度与运行时内存占用，同时保持功能丰富度 |
| **跨平台兼容性** | Windows/ Linux/ HarmonyOS 持久化、安装错误处理（#7673、#7672、#7667） | 项目定位多平台终端，必须保证一致的用户体验 |
| **运行时诊断 & 稳定性** | 工具阶段超时、编辑撤销、导入报告准确性（#7654、#7664、#7662） | 防止因 watchdog、编辑撤销等细节导致的会话中断 |
| **文档与本地化** | 键位映射说明、Rapid‑MLX 本地模型文档（#7674、#7655） | 降低新手上手门槛，扩大非英文社区使用率 |

---

## 6️⃣ 开发者关注点（痛点 & 高频需求）

1. **会话成本不透明** – 需要持久化、可查询的 token 与费用报表（#6011）。  
2. **Fleet/Agent 管理复杂** – 保存角色、查看任务进度、共享消息板等功能缺失导致操作繁琐（#5915、#7668）。  
3. **跨平台持久化可靠性** – Windows 与 HarmonyOS 上的持久化错误频现，影响生产环境使用（#7673、#7672）。  
4. **工具调用超时误杀** – 现有 watchdog 机制在用户交互阶段容易误终止，破坏对话连贯性（#7654）。  
5. **Skill 包体积与加载速度** – 默认 skill 集合过大导致启动慢，期待更轻量的系统（#7670、#7486）。  
6. **文档与配置不一致** – 键位绑定与 `tui.toml` 的实际行为不符，导致用户配置失效（#7674）。  

> **建议**：在即将到来的 0.10.5 正式版中，优先交付 **成本可视化** 与 **Fleet 编排** 两大功能；同步完善 **跨平台持久化** 与 **工具阶段超时** 的防护逻辑，以提升整体可靠性。  

--- 

> 本日报仅基于过去 24 小时内的 Issue/PR 活动生成，后续如有新 Release 或重要合并，请关注项目的官方 Release 页面或订阅仓库动态。祝开发愉快！

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*