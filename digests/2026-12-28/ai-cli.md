# AI CLI 工具社区动态日报 2026-12-28

> 生成时间: 2026-12-27 23:23 UTC | 覆盖工具: 9 个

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

# Claude Code Skills 社区热点报告

**数据截止时间**: 2026-12-28 | **分析样本**: 50 条 PRs, 50 条 Issues

---

## 1. 热门 Skills 排行（按关注度/评论数排序）

### 🏆 No.1: **mcp-builder** (PR #1742)
- **功能**: MCP (Model Context Protocol) 构建工具，支持 HTTP 客户端流式传输和自定义头配置
- **讨论热点**: 
  - 修复 MCP >= 2.0.0 兼容性问题（`streamable_http_client` 重命名）
  - 解决 Windows 环境下子进程管道竞争和超时问题
  - 防止评估运行期间意外触发非预期工具
- **当前状态**: **OPEN** | 创建于 2026-09-08 | 最后更新 2026-10-08
- **链接**: [anthropics/skills PR #1742](https://github.com/anthropics/skills/pull/1742)

### 🏆 No.2: **webapp-testing** (PR #2045)
- **功能**: Web 应用测试技能，管理开发服务器生命周期
- **讨论热点**: 
  - 修复开发服务器进程泄漏问题（`shell=True` 导致的孤儿进程）
  - 避免 Shell 注入风险（CWE-78）
  - 实现进程组清理机制
- **当前状态**: **OPEN** | 创建于 2026-10-17 | 最后更新 2026-12-27
- **链接**: [anthropics/skills PR #2045](https://github.com/anthropics/skills/pull/2045)

### 🏆 No.3: **Notion Spec to Implementation** (PR #1245)
- **功能**: 将产品/技术规范转化为 Notion 任务的具体实施计划
- **讨论热点**: 
  - 自动分解规范页面为详细任务清单
  - 提供明确的验收标准和进度跟踪
- **当前状态**: **OPEN** | 创建于 2026-06-02 | 最后更新 2026-10-15
- **链接**: [anthropics/skills PR #1245](https://github.com/anthropics/skills/pull/1245)

### 🏆 No.4: **Pyxel** (PR #525)
- **功能**: 复古游戏开发技能，支持 Python Pyxel 框架的 2D 游戏构建/调试/测试
- **讨论热点**: 
  - 像素艺术、动画精灵、瓦片地图、音效和输入时序支持
  - 覆盖 Pyxel Cube 3D 实验功能
- **当前状态**: **OPEN** | 创建于 2026-03-05 | 最后更新 2026-12-13
- **链接**: [anthropics/skills PR #525](https://github.com/anthropics/skills/pull/525)

### 🏆 No.5: **md2video-audio** (PR #1703)
- **功能**: Markdown 转 MP4 视频技能，带拟人化语音旁白
- **讨论热点**: 
  - 零成本技能，通过 Marp 转换 Markdown 为幻灯片
  - 直接生成专业级视频输出
- **当前状态**: **OPEN** | 创建于 2026-09-01 | 最后更新 2026-09-15
- **链接**: [anthropics/skills PR #1703](https://github.com/anthropics/skills/pull/1703)

### 🏆 No.6: **proofcore-contract-auditor** (PR #1771)
- **功能**: 智能合约审计技能，静态分析 Solidity/Rust 并锚定 TON 区块链审计证明
- **讨论热点**: 
  - Web3 开发者专用 Agent 技能
  - 零存储默克尔协议集成
- **当前状态**: **OPEN** | 创建于 2026-09-15 | 最后更新 2026-09-16
- **链接**: [anthropics/skills PR #1771](https://github.com/anthropics/skills/pull/1771)

### 🏆 No.7: **document-typography** (PR #514)
- **功能**: 文档排版质量控制，防止孤儿行、寡妇段和编号错位
- **讨论热点**: 
  - 解决 AI 生成文档的常见排版问题
  - 提升文档专业度
- **当前状态**: **OPEN** | 创建于 2026-03-04 | 最后更新 2026-03-13
- **链接**: [anthropics/skills PR #514](https://github.com/anthropics/skills/pull/514)

---

## 2. 社区需求趋势（从 Issues 提炼）

### 🔥 **安全与信任边界** (Issue #492, 48 评论)
- **核心诉求**: 社区 Skills 分布在 `anthropic/` 命名空间下，可能冒充官方 Skills，导致用户授予错误权限
- **影响**: 信任边界漏洞，用户可能误认为社区 Skills 为官方 Skills

### 🔥 **企业级协作功能** (Issue #228, 17 评论)
- **核心诉求**: 组织内 Skills 直接共享能力
- **现状**: 用户需手动下载 `.skill` 文件并通过聊天软件传输

### 🔥 **技能触发机制** (Issue #556, #1352, 13 评论)
- **核心诉求**: `run_eval.py` 在并行工作模式下触发率接近 0%，导致评估失效
- **影响**: 技能评估机制不可靠，无法验证 Skills 是否按预期工作

### 🔥 **插件重复安装** (Issue #189, 6 评论)
- **核心诉求**: `document-skills` 和 `example-skills` 插件安装相同内容，导致技能重复
- **影响**: 污染 Claude Code 上下文窗口

---

## 3. 高潜力待合并 Skills

以下 Skills 评论活跃且修复关键问题，可能近期合并：

| PR | 功能 | 关键修复 | 状态 |
|---|---|---|---|
| #2045 | webapp-testing | 修复服务器进程泄漏和 Shell 注入风险 | **OPEN** (最后更新 2026-12-27) |
| #2215 | slack-gif-creator | 修复 NumPy 数组转 RGB 崩溃 | **OPEN** (最后更新 2026-12-22) |
| #2214 | web-artifacts-builder | 修复 `react-resizable-panels` 版本冲突 | **OPEN** (最后更新 2026-12-22) |
| #2212 | pdf | 修复 PDF 可填写字段解析遗漏 | **OPEN** (最后更新 2026-12-22) |
| #2211 | mcp-builder | 修复评估运行报告不完整问题 | **OPEN** (最后更新 2026-12-22) |
| #1977 | algorithmic-art | 修复 `wrapAround()` 负数边界处理 | **OPEN** (最后更新 2026-12-24) |
| #1298 | skill-creator | 隔离触发评估并处理 Windows 失败 | **OPEN** (最后更新 2026-09-16) |

---

## 4. Skills 生态洞察

**当前社区最集中的诉求**: **安全信任与稳定性修复**

社区从单纯的 "添加新技能" 转向 **"确保现有生态安全可靠"**：
1. **安全边界**: 防止社区 Skills 冒充官方 Skills（#492）
2. **稳定性**: 修复 Windows 兼容性、进程泄漏、评估失效等核心问题（#2045, #1298, #556）
3. **企业化**: 需要组织级 Skills 共享机制（#228）

**结论**: Skills 生态正从 **"功能扩展"** 阶段进入 **"质量治理"** 阶段。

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
**日期**: 2026-12-28
**数据来源**: github.com/github/copilot-cli

---

## 1. 今日速览
昨日（12月27日）社区活跃度主要集中在 **Windows 平台兼容性** 与 **工作流交互优化** 两个方向。开发者们报告了在 Windows 环境下网络连接被阻断的问题，同时也提出了改进 `/diff` 命令与外部编辑器交互的强烈需求。目前共有 6 个 Issue 获得更新，社区反应较为冷静，尚未出现大规模争议。

## 2. 版本发布
**无新版本发布**。

## 3. 社区热点 Issues (6)

**#5859: `/diff` 命令支持外部编辑器集成**
*   **重要性**: ⭐⭐⭐⭐⭐
*   **摘要**: 开发者希望在 `/diff` 审查模式下，能直接调用外部编辑器打开当前文件进行快速修改，修改后能无缝返回审查流程，避免重复操作。
*   **社区反应**: 0 👍
*   **链接**: [Issue #5859](https://github.com/github/copilot-cli/issues/5859)

**#5580: Windows 沙箱阻断 TCP 连接**
*   **重要性**: ⭐⭐⭐⭐
*   **摘要**: 在 Copilot CLI 1.0.109 版本中，尽管已配置允许列表，Windows 沙箱依然会阻断对内部 Nexus 服务器的直接 TCP 连接，报错 `SocketErrorCode: AccessDenied`。
*   **社区反应**: 0 👍
*   **链接**: [Issue #5580](https://github.com/github/copilot-cli/issues/5580)

**#5737: Windows 长路径名规范化**
*   **重要性**: ⭐⭐⭐⭐
*   **摘要**: Windows 下会话列表和恢复目录中同时显示 `D:\Sources\Repo` 和 `\\?\D:\Sources\Repo` 两种格式，影响搜索和分组显示，希望统一格式。
*   **社区反应**: 0 👍
*   **链接**: [Issue #5737](https://github.com/github/copilot-cli/issues/5737)

**#5863: 桌面应用 MCP 插件加载问题**
*   **重要性**: ⭐⭐⭐
*   **摘要**: 在 GitHub Copilot 桌面应用中，当因闲置被卸载的聊天会话恢复时，本地 stdio MCP 服务器的启动有时会失败，导致工具列表为空。
*   **社区反应**: 0 👍
*   **链接**: [Issue #5863](https://github.com/github/copilot-cli/issues/5863)

**#5861: Issues 标签页显示异常**
*   **重要性**: ⭐⭐⭐
*   **摘要**: 在 CLI 的 Issues 标签页中，用户手动分配给自己的 Issue 无法显示，影响任务追踪效率。
*   **社区反应**: 0 👍
*   **链接**: [Issue #5861](https://github.com/github/copilot-cli/issues/5861)

**#5862: 自动化开发流程稳定性**
*   **重要性**: ⭐⭐
*   **摘要**: 用户反馈在 Automate 中创建流程时，Agent 常常在构建中途停滞，导致任务失败且无返回信息，严重影响了开发体验。
*   **社区反应**: 0 👍
*   **链接**: [Issue #5862](https://github.com/github/copilot-cli/issues/5862)

## 4. 重要 PR 进展
**无新 PR 更新**。

## 5. 功能需求趋势
根据昨日更新的 Issue 分析，社区关注点主要集中在以下领域：
*   **工作流增强**: 对 `/diff` 等核心审查命令的交互细节提出了更细粒度的优化需求（如外部编辑器集成、长路径显示）。
*   **平台稳定性**: Windows 用户的网络连接和路径处理问题依然是高频反馈点。
*   **桌面应用体验**: 针对 Copilot Desktop App 中 MCP 插件的生命周期管理（如闲置卸载后的恢复）存在稳定性顾虑。

## 6. 开发者关注点
*   **Windows 网络隔离**: 在企业级开发环境（如 Nexus 服务器）中，Copilot CLI 的网络访问策略需要更灵活的配置。
*   **审查效率**: 开发者极度依赖 `/diff` 命令进行代码审查，当前流程在需要手动修改代码时较为割裂，急需更顺畅的“审查-编辑-审查”闭环体验。
*   **状态同步**: Issues 和会话管理功能的显示不一致，导致开发者难以准确追踪任务状态。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报
**日期：** 2026-12-28  
**数据来源：** [anomalyco/opencode](https://github.com/anomalyco/opencode)

---

## 1. 今日速览
过去 24 小时内，OpenCode 修复了音频处理中的一个严重 Bug（拒绝空 WAV 文件），并解决了 PTY（伪终端）守护进程、Windows 路径处理及 MCP 服务器连接等一系列稳定性问题。社区持续关注 IDE 集成、跨平台兼容性（特别是 macOS/Linux）以及新模型（如 Gemini）的适配问题，同时 Feature 请求集中在自动化权限管理和多目录项目管理上。

---

## 2. 版本发布
无新版本发布。

---

## 3. 社区热点 Issues (Top 10)

**#37564 - Auto mode LLM model classifier auto-approval for permissions**
*   **重要性：** 高。自动化审批机制是提升 Agent 自主性的关键。
*   **摘要：** 用户请求实现类似其他 Agent 系统的自动权限审批模式，减少人工干预，提升开发效率。
*   **链接：** [Issue #37564](https://github.com/anomalyco/opencode/issues/37564)

**#76652 - acp-proxy failure upstream-reset UND_ERR_SOCKET after idle**
*   **重要性：** 高。影响会话连续性，属于稳定性重大缺陷。
*   **摘要：** OpenChamber 2.12.1 更新后，长时间空闲会导致会话连接中断且重试失败，重启应用可暂时缓解。
*   **链接：** [Issue #76652](https://github.com/anomalyco/opencode/issues/76652)

**#58354 - server: shell tool output containing NUL bytes bricks the session**
*   **重要性：** 高。可能导致会话永久性损坏。
*   **摘要：** 当 Venice AI 提供商返回包含 NUL 字节的输出时，服务器会报错并中断会话，无法正常恢复。
*   **链接：** [Issue #58354](https://github.com/anomalyco/opencode/issues/58354)

**#66771 - shell: permission scanner misses nested-shell quote mangling**
*   **重要性：** 中。Windows 环境下的安全漏洞，可能执行危险命令。
*   **摘要：** Windows 下模型生成的命令（如 `cmd /c "..."`）可能因引号转义解析错误，导致意外的递归删除操作。
*   **链接：** [Issue #66771](https://github.com/anomalyco/opencode/issues/66771)

**#64080 - shell: every tool call stalls ~5s while the PTY daemon fails to reconnect**
*   **重要性：** 中。严重影响用户体验，每次交互都有延迟。
*   **摘要：** PTY 守护进程在 macOS 上频繁连接失败并重试，导致每次 Shell 调用都有约 5 秒的固定延迟。
*   **链接：** [Issue #64080](https://github.com/anomalyco/opencode/issues/64080)

**#54146 - bug(llm): cross-provider tool-call IDs can permanently break sessions**
*   **重要性：** 高。严重的数据完整性问题。
*   **摘要：** 切换模型或会话时，工具调用 ID 可能超过长度限制，导致后续请求全部失败（HTTP 400）。
*   **链接：** [Issue #54146](https://github.com/anomalyco/opencode/issues/54146)

**#66826 - compaction: background summary drops unconsumed tool-result images**
*   **重要性：** 中。导致上下文丢失和重复读取，影响性能。
*   **摘要：** 自动压缩机制在生成摘要时，未正确序列化工具返回的图片数据，导致图片在上下文中消失。
*   **链接：** [Issue #66826](https://github.com/anomalyco/opencode/issues/66826)

**#69738 - chat: assistant messages intermittently drop spaces between words**
*   **重要性：** 中。文本渲染 Bug，影响可读性。
*   **摘要：** 助手回复中的单词可能失去空格连接（如 "Restatingtheclose-outcleanly"），而文件内容显示正常。
*   **链接：** [Issue #69738](https://github.com/anomalyco/opencode/issues/69738)

**#65290 - permissions: external_directory ask rule is loaded but never prompted**
*   **重要性：** 中。权限系统设计缺陷，可能导致数据泄露。
*   **摘要：** 配置了外部目录的 "ask" 规则后，服务器并未真正弹出权限请求，导致外部读取静默通过。
*   **链接：** [Issue #65290](https://github.com/anomalyco/opencode/issues/65290)

**#67295 - HTTPS_PROXY ignored when running under Node.js**
*   **重要性：** 中。网络配置问题，影响代理环境下的可用性。
*   **摘要：** 在嵌入式 Node.js 环境下运行的服务器忽略 `HTTPS_PROXY` 环境变量，而 Bun 二进制则正常工作。
*   **链接：** [Issue #67295](https://github.com/anomalyco/opencode/issues/67295)

---

## 4. 重要 PR 进展 (Top 10)

**#76740 - fix(core): reject WAV files with no audio data in read**
*   **内容：** 修复音频读取 Bug，拒绝纯头文件（44字节）的 WAV 文件，防止 `audio_too_short` 错误。
*   **状态：** Open
*   **链接：** [PR #76740](https://github.com/anomalyco/opencode/pull/76740)

**#66581 - feat(i18n): add Galician translation for V2**
*   **内容：** 完成加里西亚语（Galician）的本地化翻译，扩展了国际化覆盖范围。
*   **状态：** Open
*   **链接：** [PR #66581](https://github.com/anomalyco/opencode/pull/66581)

**#76736 - fix(desktop): keep compact session header fit across plugin slot updates**
*   **内容：** 修复桌面端会话头部在插件更新时的布局错乱问题。
*   **状态：** Closed
*   **链接：** [PR #76736](https://github.com/anomalyco/opencode/pull/76736)

**#76729 - fix(desktop): allow local file previews when HOME is under /usr**
*   **内容：** 修复在 `/usr/home` 或 `/usr/local/home` 等特殊路径下无法预览本地 HTML 文件的问题。
*   **状态：** Closed
*   **链接：** [PR #76729](https://github.com/anomalyco/opencode/pull/76729)

**#76731 - feat(release): add floating v2 docker tag**
*   **内容：** 优化 Docker 发布流程，增加 `latest` 指向 v2 系列的浮动标签，便于版本追踪。
*   **状态：** Open
*   **链接：** [PR #76731](https://github.com/anomalyco/opencode/pull/76731)

**#66842 - fix(mcp): concurrent server adds, ACP elicitations and tool name hints**
*   **内容：** 修复 MCP 服务器并发连接、ACP 诱导和工具名提示中的竞态条件问题。
*   **状态：** Closed
*   **链接：** [PR #66842](https://github.com/anomalyco/opencode/pull/66842)

**#66836 - feat(core): save reusable Code Mode tools with tool.define**
*   **内容：** 引入 `codemode_tools` 标志，允许在 Code Mode 脚本中定义并复用工具。
*   **状态：** Closed
*   **链接：** [PR #66836](https://github.com/anomalyco/opencode/pull/66836)

**#66828 - fix(core): convert callable Effect tool schemas**
*   **内容：** 修复 Effect 工具的 JSON Schema 转换逻辑，确保空输入对象的形状正确。
*   **状态：** Closed
*   **链接：** [PR #66828](https://github.com/anomalyco/opencode/pull/66828)

**#66802 - fix(core): windows paths, shell quoting and pty cleanup**
*   **内容：** 综合修复 Windows 路径处理、Shell 引号转义以及 PTY 终端清理问题。
*   **状态：** Closed
*   **链接：** [PR #66802](https://github.com/anomalyco/opencode/pull/66802)

**#66801 - fix(app): resume a goal with the composer's agent and model**
*   **内容：** 修复桌面端 Composer 中选择 Agent 或模型后，无法正确应用到会话的问题。
*   **状态：** Closed
*   **链接：** [PR #66801](https://github.com/anomalyco/opencode/pull/66801)

---

## 5. 功能需求趋势

1.  **自动化与权限控制**：社区对 "Auto mode" 自动权限审批机制呼声最高，反映了从手动配置向自主 Agent 转型的强烈需求。
2.  **多目录/多项目管理**：Issue #75785 提出支持多目录项目及会话级目录范围，这对微服务架构开发至关重要。
3.  **IDE 集成与跨平台优化**：大量的 Issue 聚焦于 IDE-ACP 的稳定性（如 #66790, #66682），以及对 macOS/Linux 平台特定问题的修复。
4.  **多语言支持**：新增加里西亚语翻译 (#66581) 表明项目正在积极扩展国际化覆盖。

---

## 6. 开发者关注点

*   **稳定性与可靠性**：PTY 守护进程重连、网络代理忽略、会话中断等基础架构问题导致大量用户反馈，被视为最高优先级。
*   **数据完整性**：工具调用 ID 越界 (#54146)、音频空文件处理 (#76738) 等问题可能导致数据丢失或系统崩溃。
*   **Windows 平台体验**：引号转义漏洞 (#66771)、韩文渲染 (#76649) 以及 AppImage 环境变量问题 (#66851) 是 Windows 用户的主要痛点。
*   **性能优化**：Shell 调用延迟 (#64080) 和图片上下文丢失 (#66826) 影响开发效率，社区期待更高效的资源管理。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报
**日期**: 2026-12-28  
**分析对象**: badlogic/pi-mono  
**分析员**: AI 开发工具技术分析师

---

## 1. 今日速览
社区活跃度显著提升，Pi Roam 移动端和 Canvas 组件出现大量反馈，主要涉及 Safari 滚动跳动、PDF 预览白屏、iOS PWA 登录失效及 CJK 文本渲染问题。同时，核心 Agent 会话生命周期、缓存预热机制及 MCP 工具搜索功能收到开发者重点关注，涉及 Agent 会话恢复、Token 管理及多模态输入支持。

---

## 2. 版本发布
**无** (过去24小时内无新 Release)

---

## 3. 社区热点 Issues (Top 10)

1.  **#10956: cacheWarming "idle" 在特定场景下静默失效**
    *   **重要性**: 核心性能优化问题。用户报告在扩展处理 `turn_end` 且上下文包含自定义/压缩消息时，`cacheWarming: "idle"` 配置完全失效，导致缓存决策概率恒定为 1，影响 Token 成本和响应速度。
    *   **状态**: [OPEN] | 👍 10

2.  **#3200: [pkg:agent] prompt RPC 命令支持视频/音频内容**
    *   **重要性**: 多模态能力扩展。目前仅支持图片，用户希望扩展 `prompt` 命令以支持视频和音频，以便 Gemma 4、GPT-4o 等多模态模型能处理更丰富的输入。
    *   **状态**: [OPEN] | 👍 13

3.  **#5886: AgentSession settlement/continuation 生命周期与助手尾部的生命周期 Bug**
    *   **重要性**: Agent 核心逻辑缺陷。Meta Issue，涉及 Agent 会话恢复逻辑与转录记录不匹配时的后处理逻辑，是导致会话卡顿或逻辑错误的根源。
    *   **状态**: [OPEN] | 👍 4

4.  **#13531: Pi Roam 在 Safari/WebKit 中长会话滚动时 transcript 跳动**
    *   **重要性**: 移动端 UI 稳定性。这是移动端高频反馈，影响长对话的阅读体验，属于典型的 WebKit 渲染同步问题。
    *   **状态**: [OPEN] | 👍 3

5.  **#13607: Pi Roam 子 Agent 显示仍在运行但已发送最终答案**
    *   **重要性**: 用户体验。Agent 状态显示与实际执行状态不同步，导致用户无法判断是否需要等待或归档会话。
    *   **状态**: [CLOSED] (已修复)

6.  **#13741: Pi Roam 添加俄语 (ru) 翻译支持**
    *   **重要性**: 国际化需求。社区请求增加俄语翻译，显示 Pi Roam 正在向更广泛的全球用户群体扩展。
    *   **状态**: [CLOSED] (已修复)

7.  **#13757: Pi Roam 思考签名 超过 16 MiB 限制导致 Chat 加载失败**
    *   **重要性**: 长上下文处理。思考签名字段过多导致传输限制，阻断会话加载，需优化数据传输策略。
    *   **状态**: [CLOSED] (已修复)

8.  **#13752: Pi 拒绝在斜杠命令运行期间的缓冲输入**
    *   **重要性**: 交互逻辑。当斜杠命令运行时，系统过于严格地拒绝后续输入，限制了用户的连续交互能力。
    *   **状态**: [CLOSED] (已修复)

9.  **#13739: Pi Roam 加载包含大量归档子 Agent 和图片工具结果的会话非常慢**
    *   **重要性**: 性能优化。随着子 Agent 成本显示功能的加入，长会话的冷启动性能成为瓶颈。
    *   **状态**: [CLOSED] (已修复)

10. **#13758: 会话压缩时冻结过期的 systemMessage 并立即追加重复的系统更新**
    *   **重要性**: 核心会话管理。压缩机制在处理系统消息快照时出现竞态条件，导致消息重复或状态不一致。
    *   **状态**: [CLOSED] (已修复)

---

## 4. 重要 PR 进展 (Top 10)

1.  **#13737: feat(coding-agent): 添加 preserve_session RPC 命令**
    *   **内容**: 新增 RPC 命令 `preserve_session`，允许主机在休眠前通知 Agent 保存会话状态，以支持扩展状态的保持。
    *   **状态**: [CLOSED] | **链接**

2.  **#13747: Use sequential_cutoff for reasoning summaries in both OpenAI providers**
    *   **内容**: 默认为 OpenAI 和 OpenAI Codex 提供商启用 `sequential_cutoff` 推理摘要交付模式，旨在优化 Token 效率。
    *   **状态**: [CLOSED] | **链接**

3.  **#13744: Pi Roam: 为 Radius 链接提供归档后的恢复路径**
    *   **内容**: 修复归档会话的 Radius 书签无法访问的问题，为所有者提供明确的错误提示和恢复机制。
    *   **状态**: [CLOSED] | **链接**

4.  **#13742: pi-roam: Canvas agent 图片和文本框尺寸 mishandle CJK / non-ASCII 文本**
    *   **内容**: 修复 Canvas 组件在渲染中文、非 ASCII 符号时出现描边框框或布局错误的问题。
    *   **状态**: [CLOSED] | **链接**

5.  **#13753: pi-roam: 插件 repo 的 node_modules 破坏内置契约导入**
    *   **内容**: 修复在测试环境中，第三方插件因包含 `node_modules` 导致无法导入 Pi Roam 内置服务契约的问题。
    *   **状态**: [CLOSED] | **链接**

6.  **#13750: Boxier native Mac toolbar controls**
    *   **内容**: 优化 Mac 原生工具栏图标样式，使其更符合应用的“Boxy”（方形/块状）设计语言。
    *   **状态**: [CLOSED] | **链接**

7.  **#13756: Pi Roam: 允许插件替换工具卡片**
    *   **内容**: 扩展 `toolCard` 接口，添加 `replaces` 选项，允许插件覆盖系统默认的工具展示卡片。
    *   **状态**: [CLOSED] | **链接**

8.  **#13755: Preview composer image attachments before sending**
    *   **内容**: 允许用户在发送前点击预览已附加的图片，提升图片编辑体验。
    *   **状态**: [CLOSED] | **链接**

9.  **#13741: Add Russian (ru) translations to Pi Roam**
    *   **内容**: 补充俄语语言包，完善国际化支持。
    *   **状态**: [CLOSED] | **链接**

10. **#13749: Pi Roam: "Answers only" 模式下仍显示实时思考**
    *   **内容**: 修复在“仅答案”详情模式下，运行中的 Agent 仍显示思考内容的 UI 显示逻辑错误。
    *   **状态**: [CLOSED] | **链接**

---

## 5. 功能需求趋势

*   **多模态输入增强**: 社区强烈需求在 `prompt` RPC 中增加对视频和音频的支持，表明现有的图像支持已无法满足复杂任务（如视频分析、语音交互）的需求。
*   **移动端体验优化**: Pi Roam 在 iOS Safari/WebKit 上的表现成为焦点，涉及滚动稳定性、PDF 预览、PWA 登录等具体场景，显示移动端适配是当前优先级。
*   **插件系统扩展**: 插件开发者对自定义工具卡片、内置浏览器控制、工具替换功能有较高需求，说明插件生态正在向更细粒度的 UI 和交互控制发展。
*   **国际化**: 俄语翻译需求的提出，显示出 Pi Roam 正在积极拓展全球市场。

---

## 6. 开发者关注点

*   **Agent 状态同步**: Agent 会话的恢复、子 Agent 的生命周期管理以及会话压缩逻辑是核心痛点，直接影响系统的稳定性。
*   **性能瓶颈**: 长会话的加载速度（尤其是包含大量归档子 Agent 时）和缓存预热机制的准确性是高频反馈的性能问题。
*   **工具与协议兼容性**: MCP 工具的直接暴露命名、JWT 解码的安全性问题、以及非 ASCII 文本的渲染支持，反映出在复杂协议和国际化文本处理上的挑战。
*   **开发环境**: 插件开发者在测试环境和热重载机制上遇到阻碍，如 `node_modules` 冲突导致构建失败，需要更完善的开发工具链支持。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期**: 2026-12-28  
**项目**: [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)  
**分析视角**: AI 开发工具技术分析师

---

## 1. 今日速览
Qwen Code 仓库在过去24小时内发布了 v0.32.0-nightly 版本，主要针对服务端测试和分类逻辑进行了微调。社区活跃度极高，**CI 失败问题**依然占据主要流量，其中两个大型 CI 失败报告获得了超过300次评论。值得注意的是，**Web Shell** 的多任务异步交互、**Memory 管理** 的内存优化以及 **MCP 协议** 的会话恢复是本周开发者的核心关注点。

---

## 2. 版本发布
* **v0.32.0-nightly.20261227.86ebe1c4**
    * **发布时间**: 2026-12-27 (过去24小时)
    * **摘要**: 主要是测试层面的修复，具体包括针对成员发送消息漏斗的分类恢复限制，以及修复了测试中的竞态条件问题。

---

## 3. 社区热点 Issues (Top 10)
社区最关注的问题集中在 **CI 稳定性**、**Web Shell 交互体验**、**Memory 性能优化** 以及 **MCP 协议的健壮性**。

| # | 标题 | 状态 | 重要性分析 |
| :--- | :--- | :--- | :--- |
| [20732](https://github.com/QwenLM/qwen-code/issues/20732) | Main CI failed: Qwen Code CI — no test identified | CLOSED | **高热度**：CI 失败报告，338条评论，是社区最活跃的讨论点。 |
| [20783](https://github.com/QwenLM/qwen-code/issues/20783) | Main CI failed: E2E Tests — no test identified | CLOSED | **高热度**：E2E 测试失败，319条评论，影响端到端自动化流程。 |
| [21246](https://github.com/QwenLM/qwen-code/issues/21246) | Main CI failed: Managed Agent gate — concurrent retries | CLOSED | **高热度**：涉及并发重试逻辑，92条评论，是 Managed Agent 模块的关键缺陷。 |
| [15750](https://github.com/QwenLM/qwen-code/issues/15750) | test(managed-agent): Stage F residual fault-gate cells | OPEN | **长期追踪**：关于 Stage F 故障门控的遗留问题，22条评论，影响多代理系统的稳定性。 |
| [15486](https://github.com/QwenLM/qwen-code/issues/15486) | Automatic compaction: size estimate counts pending tool twice | OPEN | **核心 Bug**：P1 优先级，自动压缩导致 token 计数错误，直接导致请求中断。 |
| [14203](https://github.com/QwenLM/qwen-code/issues/14203) | Request-tail memory catalog forces full re-process | OPEN | **性能瓶颈**：P2 优先级，请求尾部内存目录导致 llama.cpp/Ollama 每步全量重处理。 |
| [22718](https://github.com/QwenLM/qwen-code/issues/22718) | bug(memory): buildLegacyRelevantAutoMemoryPrompt bloat | CLOSED | **内存优化**：description 字段未限制长度，导致提示词膨胀 50k-100k tokens。 |
| [13898](https://github.com/QwenLM/qwen-code/issues/13898) | Web Shell: show live status of background subagents | CLOSED | **交互增强**：用户需求，希望在 Web Shell 中看到后台子代理的实时状态。 |
| [22798](https://github.com/QwenLM/qwen-code/issues/22798) | Auto Mode: Intermittent classifier failures with local models | OPEN | **兼容性问题**：本地 OpenAI 兼容模型在 Auto 模式下分类器偶发失效。 |
| [22754](https://github.com/QwenLM/qwen-code/issues/22754) | fix(mcp): Recover lost HTTP sessions on 404 status | CLOSED | **协议修复**：MCP 服务器重启后 SDK 未正确恢复会话的问题。 |

---

## 4. 重要 PR 进展 (Top 10)
| # | 标题 | 作者 | 状态 | 核心内容 |
| :--- | :--- | :--- | :--- | :--- |
| [22795](https://github.com/QwenLM/qwen-code/pull/22795) | fix(web-shell): wire "Ask for details" into async question cards | yiliang114 | CLOSED | **Web Shell 增强**：为异步问题卡片添加“Ask for details”按钮，提升交互可用性。 |
| [22759](https://github.com/QwenLM/qwen-code/pull/22759) | fix(qwen,web-shell,core): missing-session load and cleanup | sorrycc | OPEN | **会话管理**：修复缺失会话加载、清理已删除会话引用、清理归档侧车文件。 |
| [22757](https://github.com/QwenLM/qwen-code/pull/22757) | fix(qwen): normalize live ACP tool metadata and sync | sorrycc | OPEN | **ACP 集成**：规范化 ACP 工具元数据、会话上下文和模型模式同步，解决 Web Shell 集成缺陷。 |
| [22755](https://github.com/QwenLM/qwen-code/pull/22755) | fix(qwen): fail fast in qwen serve on 0.28 tool names | sorrycc | OPEN | **启动优化**：在 `qwen serve` 启动时检查 0.28 版本的工具名称，快速失败并提供明确错误。 |
| [22717](https://github.com/QwenLM/qwen-code/pull/22717) | feat(managed): Cache verified workspace PR lists | wenshao | OPEN | **缓存优化**：缓存已验证的工作区 PR 列表，避免每次轮询都进行全量扫描。 |
| [22528](https://github.com/QwenLM/qwen-code/pull/22528) | feat(web-shell): create skills, edit files and refresh sources | wenshao | OPEN | **Web Shell 工作流**：在 Web Shell 内直接创建技能、编辑文件并刷新 GitHub 源。 |
| [22465](https://github.com/QwenLM/qwen-code/pull/22465) | feat(serve): defer checkout for eligible worktrees | wenshao | OPEN | **性能优化**：延迟符合条件的 Web Shell 工作树的 checkout 操作，提升启动速度。 |
| [22740](https://github.com/QwenLM/qwen-code/pull/22740) | fix(serve): read configured extra workspace directories | sx4im | OPEN | **文件系统**：让工作区文件路由支持读取配置的额外目录。 |
| [22756](https://github.com/QwenLM/qwen-code/pull/22756) | fix(core): stabilize leftover child SIGTERM test | qwen-code-dev-bot | CLOSED | **测试稳定性**：修复遗留子进程 SIGTERM 测试断言，消除 flaky 测试。 |
| [22747](https://github.com/QwenLM/qwen-code/pull/22747) | deflake: foreground Shell local result capture | qwen-code-dev-bot | CLOSED | **测试稳定性**：修复前台 Shell 本地结果捕获的测试竞态问题。 |

---

## 5. 功能需求趋势
从 Issue 和 PR 的分析来看，Qwen Code 社区的开发重点呈现以下趋势：

1.  **Web Shell 交互体验升级**：社区对 Web Shell 的关注极高，需求集中在异步任务的 UI 反馈（如后台状态显示、详情按钮）以及更流畅的工作流（技能编辑、文件刷新）。
2.  **Memory 管理的性能优化**：随着上下文窗口的增大，`Auto Memory Catalog` 的效率成为瓶颈。社区正在寻找减少重复重处理和限制提示词膨胀的方案。
3.  **MCP 协议的健壮性增强**：随着 MCP 服务器在本地环境（如 Unsloth Studio）的普及，解决会话丢失和 404 状态下的恢复机制变得至关重要。
4.  **跨平台与本地模型支持**：针对 Windows 路径处理和本地 OpenAI 兼容模型的兼容性问题修复频繁出现，表明产品正在向更广泛的本地部署场景渗透。

---

## 6. 开发者关注点
*   **CI 稳定性是最大痛点**：连续两天的 CI 失败报告占据了 Issue 的前两名，且评论数巨大，说明当前的自动化测试基础设施（特别是 E2E 和 Managed Agent gate）存在不稳定性，阻碍了开发效率。
*   **Token 管理与内存泄露**：`15486` 和 `22718` 提出的 bug 直接关联到系统资源消耗，开发者急需解决工具结果计数错误和描述字段无限制增长导致的 prompt 爆炸问题。
*   **配置迁移与兼容性**：`22755` 和 `22580` 等问题反映出用户在升级配置或跨平台使用时遇到的摩擦，快速失败和清晰的错误提示是当前急需的改进点。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

⚠️ 摘要生成失败。

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*