# AI CLI 工具社区动态日报 2026-11-30

> 生成时间: 2026-11-30 01:42 UTC | 覆盖工具: 9 个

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

**Claude Code Skills 社区热点报告（截至 2026‑11‑30）**  

---  

## 1. 热门 Skills 排行（评论/关注度最高的 5‑8 条 PR）

| 排名 | PR 编号 & 链接 | 功能概述 | 社区讨论热点 | 当前状态 |
|------|----------------|----------|--------------|----------|
| 1 | **#1245**  [Add notion‑spec‑to‑implementation & quantitative‑resume‑auditor] (https://github.com/anthropics/skills/pull/1245) | 将 Notion 中的产品/技术规格自动拆解为可执行的实现任务，并生成结构化的简历审计报告。 | - 能否直接写入用户 Notion 工作区<br>- 对大规模规格文档的性能表现<br>- 与现有 “document‑skills” 的重复度 | **OPEN** |
| 2 | **#1703** [Add md2video‑audio skill] (https://github.com/anthropics/skills/pull/1703) | 把 Markdown 文档一键编译成带真人语音的 MP4 视频（内部使用 Marp + TTS），零成本生成演示。 | - 生成质量 vs 商业 TTS 服务<br>- 视频渲染时间与资源占用<br>- 是否支持自定义配乐/字幕 | **OPEN** |
| 3 | **#525** [Add pyxel skill for retro game development] (https://github.com/anthropics/skills/pull/525) | 为 Python Pyxel 框架提供完整的游戏创建、调试、帧检视与状态验证流程。 | - 环境依赖（SDL、OpenGL）在容器中的兼容性<br>- 如何在 Claude Code 中可视化帧数据<br>- 教程与示例的完整度 | **OPEN** |
| 4 | **#1771** [proofcore‑contract‑auditor] (https://github.com/anthropics/skills/pull/1771) | 静态审计 Solidity / Rust 智能合约，生成 Merkle‑proof 并锚定到 TON 公链。 | - 支持的编译器版本与依赖管理<br>- 安全审计报告的可信度与可审计性<br>- 与 “claude‑api” 交互的费用控制 | **OPEN** |
| 5 | **#1980** [webapp‑testing: avoid shell=True] (https://github.com/anthropics/skills/pull/1980) | 移除 `with_server.py` 中的 `shell=True`，防止命令注入（CWE‑78）。 | - 是否影响跨平台（Windows）启动脚本的灵活性<br>- 迁移到安全子进程包装的最佳实践 | **OPEN** |
| 6 | **#1792** [fix(docx): report LibreOffice timeout] (https://github.com/anthropics/skills/pull/1792) | 在 DOCX 审批流程中检测 LibreOffice 超时并验证输出，防止误报成功。 | - 超时阈值的可配置性<br>- 对大文件的容错行为 | **OPEN** |
| 7 | **#1734** [Detect orphaned docx comments] (https://github.com/anthropics/skills/pull/1734) | 检测并清除 DOCX 中孤立的评论节点，提升文档质量。 | - 对已有大批文档的批处理效率<br>- 是否提供自动修复选项 | **OPEN** |
| 8 | **#1742** [fix(mcp‑builder): support mcp≥2 streamable_http_client] (https://github.com/anthropics/skills/pull/1742) | 兼容 MCP 2+ 的 `streamable_http_client` 并支持自定义 HTTP 头部。 | - 对旧版 MCP 项目的破坏性影响<br>- 运行时性能对比 | **OPEN** |

> **为什么这些 PR 成为热点？**  
> - **功能创新**（Notion → 实现、Markdown → 视频、Pyxel → 游戏）直接满足用户“从文档/代码到可执行产出”的需求。  
> - **安全/可靠性**（Webapp‑testing、docx、mcp‑builder）在近期的安全审计中被多次提及，社区对潜在风险极其敏感。  
> - **行业垂直化**（Proofcore → 智能合约审计）迎合了区块链开发者的增长需求。  

---

## 2. 社区需求趋势（从 Issues 抽取的热点方向）

| 需求方向 | 代表 Issue（链接） | 关键诉求 |
|----------|-------------------|----------|
| **Skill 安全与信任边界** | #492 [Security: Community skills under `anthropic/` namespace] (https://github.com/anthropics/skills/issues/492) | 防止恶意社区技能冒充官方技能；需要命名空间或签名机制。 |
| **组织级技能共享** | #228 [Enable org‑wide skill sharing in Claude.ai] (https://github.com/anthropics/skills/issues/228) | 提供内部技能库或共享链接，省去手动下载/上传流程。 |
| **评估/触发可靠性** | #556 [run_eval.py: claude -p never triggers] (https://github.com/anthropics/skills/issues/556) | 修复评估脚本的触发率为 0 的根因，提升 CI/QA 效率。 |
| **并行评估错误** | #1352 [run_eval.py parallel workers produce false‑negative trigger rates] (https://github.com/anthropics/skills/issues/1352) | 解决多 worker 时 UUID 对齐错误，保证大规模评估的准确性。 |
| **资源消耗异常** | #1487 [`claude-api` skill injects ~156k tokens] (https://github.com/anthropics/skills/issues/1487) | 限制一次工具调用的 token 注入量，防止上下文窗口被耗尽。 |
| **账户管理功能缺失** | #1143 [Ability to change account email] (https://github.com/anthropics/skills/issues/1143) | 与竞争平台对齐，提供邮箱更改功能，防止工作空间数据锁定。 |
| **文档/示例技能冲突** | #189 [document‑skills & example‑skills install duplicate content] (https://github.com/anthropics/skills/issues/189) | 清理插件重复，避免上下文窗口被冗余技能占用。 |
| **技能描述可用性** | #2064 [theme‑factory description missing usage context] (https://github.com/anthropics/skills/issues/2064) | 改进 front‑matter 中的 “何时使用” 信息，提高可发现性。 |

**整体趋势**：  
- **安全 & 可信**（命名空间、token 泄漏、评估可靠性）是最迫切的痛点。  
- **协作 & 共享**（组织级共享、重复内容清理）受到企业用户强烈需求。  
- **自动化工作流**（文档转实现、代码审计、视频生成）仍是增长驱动力。

---

## 3. 高潜力待合并 Skills（评论活跃、技术价值大，且仍是 OPEN）

| PR 编号 & 链接 | 关键亮点 | 预计落地时间（社区预期） |
|----------------|----------|------------------------|
| **#1298** [fix(skill‑creator): isolate trigger evals & handle Windows] (https://github.com/anthropics/skills/pull/1298) | 解决触发评估的误报、Windows 子进程兼容性问题；直接提升 `skill‑creator` 稳定性。 | 1‑2 周（已进入 review） |
| **#1681** [fix(skill‑creator): support direct execution of package_skill.py] (https://github.com/anthropics/skills/pull/1681) | 允许独立运行 `package_skill.py`，简化本地打包调试流程。 | 1 周（文档更新同步进行） |
| **#1997** [fix(skill‑creator): parse YAML frontmatter scalars correctly] (https://github.com/anthropics/skills/pull/1997) | 修复 YAML 解析导致的元数据丢失，直接影响所有基于 front‑matter 的技能。 | 1 周 |
| **#1976** [webapp‑testing: report textarea & select correctly] (https://github.com/anthropics/skills/pull/1976) | 改进 UI 元素发现的准确性，避免误报。 | 3‑5 天 |
| **#1975** [pptx: reject --cols below 1 in thumbnail.py] (https://github.com/anthropics/skills/pull/1975) | 参数校验前置，提升用户体验并避免 LibreOffice 报错。 | 2 天 |
| **#2019** [fix(xlsx): resolve worksheet‑scoped defined names] (https://github.com/anthropics/skills/pull/2019) | 解决跨工作表引用漏检的 bug，对企业数据处理影响大。 | 1‑2 周 |
| **#1742** [fix(mcp‑builder): support mcp≥2] (https://github.com/anthropics/skills/pull/1742) | 兼容最新 MCP 2.x，确保新用户可以无缝迁移。 | 1‑2 周 |

> **为什么这些 PR 被视为高潜力？**  
> - 直接关联 **Skill‑Creator**（所有技能的核心模板）或 **基础库**（xlsx、pptx、webapp‑testing），一旦合并即能惠及数百个下游技能。  
> - 大部分已进入审查阶段，社区评论活跃且多为 **“快合并吧”** 类型的赞同。  

---

## 4. Skills 生态洞察（一句话总结）

> **当前社区最集中的诉求是：提升 Skills 的安全可靠性与协作共享，同时加速“文档‑> 可执行产出”类自动化工作流的落地。**  

---  

*报告编制：Claude Code Skills 社区技术分析师（2026‑11‑30）*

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
**日期**: 2026-11-30

## 1. 今日速览
过去24小时 Copilot CLI 社区聚焦于 **MCP (Model Context Protocol) 稳定性**与**认证链路修复**。大量长期存在的 MCP 连接超时、OAuth 令牌刷新失败及上下文窗口溢出问题在社区推动下获得标记为“已关闭”（通常是因长期未响应更多反馈或重构解决），表明团队正在集中清理技术债务。同时，Windows 和 macOS 平台上的特定环境适配问题（如密钥链权限、终端渲染）仍是高频痛点。

## 2. 版本发布
*无新版本发布*

## 3. 社区热点 Issues
以下精选 10 个高关注度或影响面较大的 Issue，反映当前核心痛点：

1.  **长时运行进程认证失效**
    *   **描述**: 长期运行的 CLI 进程中，本地 Auth Token 停止刷新导致所有提示词失败，`/login` 无法恢复，仅重启有效。
    *   **重要性**: 直接影响用户工作流连续性，涉及核心认证生命周期管理。
    *   **状态**: CLOSED [more-info-needed] (因缺乏复现步骤或新代码已修复)
    *   **链接**: [Issue #4929](https://github.com/github/copilot-cli/issues/4929)

2.  **企业级 MCP 认证与策略冲突**
    *   **描述**: 在 VS Code 集成场景中，自动刷新的企业托管设置（managed-settings）导致 IDE 贡献的 MCP 服务器重载失败，进而禁用 `/allow-all` 权限。
    *   **重要性**: 阻塞企业级部署场景，涉及权限策略同步机制。
    *   **状态**: CLOSED [more-info-needed]
    *   **链接**: [Issue #4847](https://github.com/github/copilot-cli/issues/4847)

3.  **中文本地化需求 (Top 👍)**
    *   **描述**: 请求为独立桌面应用及终端集成部分添加简体中文 (zh-CN) 界面支持。
    *   **社区反应**: 获得 12 个 👍，社区呼声极高，反映国际化缺口。
    *   **状态**: OPEN
    *   **链接**: [Issue #4407](https://github.com/github/copilot-cli/issues/4407)

4.  **MCP OAuth 回调端口不匹配**
    *   **描述**: 连接 Atlassian MCP 时，OAuth 回调 URL 使用随机端口，而注册的是固定端口 33418，导致认证始终失败。
    *   **重要性**: 阻碍主流第三方服务（Atlassian）的连接，影响生态兼容性。
    *   **状态**: CLOSED [more-info-needed]
    *   **链接**: [Issue #4795](https://github.com/github/copilot-cli/issues/4795)

5.  **System/Tools 膨胀导致上下文溢出**
    *   **描述**: 配置多个 MCP 服务器和插件后，System/Tools 部分消耗 73% 的 200k 上下文窗口，导致新会话第一条消息即触发自动压缩（auto-compaction），严重影响体验。
    *   **重要性**: 核心性能问题，多工具用户强制切换至低效模式。
    *   **状态**: CLOSED [more-info-needed]
    *   **链接**: [Issue #3539](https://github.com/github/copilot-cli/issues/3539)

6.  **Entera ID MCP 并发签名冲突**
    *   **描述**: 在 macOS 上，多个受 Entra 保护的远程 MCP 服务器在启动时因并发登录请求被拒绝（"sign-in is already in progress"），且被拒绝的缓存令牌无法恢复。
    *   **重要性**: 微软企业内部用户高频遭遇，影响 Azure DevOps 等服务集成。
    *   **状态**: CLOSED [more-info-needed]
    *   **链接**: [Issue #5250](https://github.com/github/copilot-cli/issues/5250)

7.  **Windows 剪贴板复制静默失败**
    *   **描述**: 在 Windows 上复制 Agent 输出时不报错，但粘贴内容仍为旧内容，回归至 1.0.48 版本前正常。
    *   **重要性**: 基础交互功能受损，影响日常使用便利性。
    *   **状态**: CLOSED [more-info-needed]
    *   **链接**: [Issue #3622](https://github.com/github/copilot-cli/issues/3622)

8.  **MCP 启动阶段服务器丢失**
    *   **描述**: 约 18 个配置的 MCP 服务器中仅 3 个成功连接，且后续重载操作会销毁活跃句柄（destroy live handles），导致工具中途消失。
    *   **重要性**: 稳定性核心问题，大规模 MCP 使用场景下几乎不可用。
    *   **状态**: CLOSED [more-info-needed]
    *   **链接**: [Issue #4598](https://github.com/github/copilot-cli/issues/4598)

9.  **ACP 模式下 MCP 启动阻塞**
    *   **描述**: 在 ACP 模式下，单个无响应 MCP 服务器会导致 `session/new` 阻塞长达 192 秒（3次超时），缺乏有界的启动预算机制。
    *   **重要性**: 非交互式/自动化场景下的严重延迟问题。
    *   **状态**: CLOSED [more-info-needed]
    *   **链接**: [Issue #4678](https://github.com/github/copilot-cli/issues/4678)

10. **图像工具输出缺失像素数据**
    *   **描述**: `view` 和 `browser_take_screenshot` 工具仅返回文件路径或成功消息，未将图像像素数据传递给模型，模型无法“看到”图像。
    *   **重要性**: 多模态能力的关键缺陷，限制了视觉任务的处理能力。
    *   **状态**: CLOSED [more-info-needed]
    *   **链接**: [Issue #5405](https://github.com/github/copilot-cli/issues/5405)

## 4. 重要 PR 进展
*过去24小时内无 Pull Request 更新数据*

## 5. 功能需求趋势
基于 Issues 标签和内容分析，当前社区关注重点呈现以下趋势：

*   **MCP 协议深度集成与稳定性**: 绝大多数 Issue (area:mcp) 集中在 MCP 服务器的连接保持、OAuth 协议细节（scope, grant_types, issuer path）、并发处理及错误恢复。社区正推动 CLI 从“能连”向“稳连”和“标准化兼容”演进。
*   **企业级策略同步**: 频繁出现 `area:enterprise` 标签，展示托管设置（managed-settings）与本地配置的同步冲突。开发者急需更健壮的权限继承和策略刷新机制，特别是跨平台（IDE + CLI）场景。
*   **国际化与可访问性**: 中文本地化（#4407）的高赞表明亚太市场用户正在增加，UI 语言的扩展成为显性需求。
*   **多模态工具链完善**: 图像识别、截图等工具未能有效传递数据给 LLM，反映出开发者对“开箱即用”的多模态工作流期待。

## 6. 开发者关注点 (痛点总结)

1.  **认证状态易丢失，恢复机制脆**: “Auth token stops refreshing”、“OAuth fails repeatedly” 是高频词。开发者痛点在于长会话（>1-2h）后认证状态静默失效，且缺乏便捷的进程内重认证手段（`/login` 常失效）。
2.  **MCP 上下文开销不可控**: 随着 MCP 服务器数量增加，System Prompt 膨胀导致上下文窗口迅速耗尽，触发不可控的自动压缩，降低回答质量。用户希望有更精细的上下文分配策略或懒加载机制。
3.  **跨平台体验一致性差**:
    *   **Linux**: 低版本 glibc 兼容性差 (Ubuntu 20.04)。
    *   **macOS**: 密钥链权限弹窗频繁，Entra 并发登录限制。
    *   **Windows**: 终端渲染、剪贴板操作、stdio MCP 崩溃导致的冻结问题。
4.  **缺乏 MCP 启动超时管控**: 单个 MCP 服务器的挂起会阻塞整个会话启动，缺乏默认隔离机制或可配置的超时中断，影响自动化管道鲁棒性。

---
*数据来源: github.com/github/copilot-cli | 统计时间: 2026-11-30*

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报
**日期：** 2026-11-30  
**来源：** [github.com/anomalyco/opencode](https://github.com/anomalyco/opencode)

---

## 1. 今日速览
OpenCode v2.4.3 发布，引入桌面端自动化管理功能。社区活跃度保持高位，今日新增 50 个 Issue 和 50 个 PR，主要聚焦于 Free Tier 免费额度管理、桌面端多进程异常、MCP 协议兼容性及多平台特定 bug 修复。

## 2. 版本发布
### **v2.4.3** (2026-11-30)
**核心亮点：桌面端自动化管理**
- 新增桌面端“自动化”面板，支持从侧边栏或首页查看服务器上的定时及事件驱动自动化任务。
- 可查看每个会话唤醒的自动化，并支持暂停、恢复或删除操作。
- [查看发布详情](https://github.com/anomalyco/opencode/releases/tag/v2.4.3)

## 3. 社区热点 Issues (Top 10)

1. **[zen] Free tier issues: read this first, then post your report here** (#59387)
   - **重要性：** ⭐⭐⭐⭐⭐
   - **摘要：** 免费额度问题汇总帖，涉及额度超限、重置失败等高频报错，是免费用户最关注的入口。
   - **社区反应：** 425+ 评论，32+ 👍，热度极高。

2. **[reproduced] server: V1 sessions created after migration.v1-v2 completes are never imported** (#50130)
   - **重要性：** ⭐⭐⭐⭐
   - **摘要：** V1 到 V2 迁移后，新创建的 V1 会话无法被导入，导致历史数据丢失。
   - **社区反应：** 11 评论，3 👍。

3. **[OPEN] WEB: Unable to focus on any modal in Firefox Zen browser** (#63156)
   - **重要性：** ⭐⭐⭐
   - **摘要：** Firefox Zen 浏览器中，模态框无法聚焦，鼠标悬停即消失。
   - **社区反应：** 7 评论，5 👍。

4. **[CLOSED] Authorization dialog becomes impossible to approve when command is too long** (#49644)
   - **重要性：** ⭐⭐⭐
   - **摘要：** 长命令授权对话框溢出屏幕，导致无法点击“批准”按钮。
   - **状态：** 已关闭。

5. **[reproduced] Step-capped agents fail with an assistant prefill 400** (#56250)
   - **重要性：** ⭐⭐⭐
   - **摘要：** 配置了步数限制的代理在特定模型（如 GitLab Duo）下发送预填充提示时失败。
   - **社区反应：** 6 评论，2 👍。

6. **[CLOSED] iOS receives generic push notifications. Secure notification pairing never completes.** (#61549)
   - **重要性：** ⭐⭐⭐
   - **摘要：** iOS 推送通知标题内容为通用文本，且安全配对流程无法完成。
   - **状态：** 已关闭。

7. **[OPEN] desktop: Sessions sidebar omits sessions that the server lists** (#67178)
   - **重要性：** ⭐⭐⭐
   - **摘要：** 桌面端会话侧边栏显示不全，部分远程会话或 iOS 会话无法直接在侧边栏看到。
   - **社区反应：** 3 评论。

8. **[reproduced] MCP connections keep contacting an endpoint during Retry-After** (#52854)
   - **重要性：** ⭐⭐⭐
   - **摘要：** MCP 连接在收到 `Retry-After` 头后仍立即重试，未遵守冷却时间。
   - **社区反应：** 3 评论。

9. **[OPEN] xcode: mcpbridge requires unavailable device-interaction skill** (#67046)
   - **重要性：** ⭐⭐
   - **摘要：** Apple Xcode 的 mcpbridge 需要一个 OpenCode 无法加载的 `device-interaction` 技能，阻碍自动化验证。
   - **社区反应：** 2 评论。

10. **[OPEN] [reproduced] Forward slash is being added on root resource URIs with oauth challenge** (#58956)
    - **重要性：** ⭐⭐
    - **摘要：** OAuth 挑战时，根资源 URI 被错误地添加了尾部斜杠。
    - **社区反应：** 2 评论。

## 4. 重要 PR 进展 (Top 10)

1. **[contributor] fix(core): fix home_memory deadlock, watermark retry, session bloat, and truncation** (#67230)
   - **摘要：** 修复 `HomeMemoryPlugin` 中的死锁、提示词失败导致天数丢失、会话无限增长及消息截断问题。
   - **类型：** 核心修复。

2. **[contributor] test(core): fix Windows host path and shell assumptions in core tests** (#67231)
   - **摘要：** 修复 Windows 环境下的路径和 shell 假设，解决剩余的单元测试失败。
   - **类型：** 测试修复。

3. **[contributor] fix(core): let frozen-context disposals join the open state batch** (#67225)
   - **摘要：** 修复 Promise 插件清理时，上下文冻结状态的处理逻辑，防止资源泄漏。
   - **类型：** 核心修复。

4. **[contributor] fix(core): normalize tool errors replaced by execute.after hooks** (#67223)
   - **摘要：** 修复 `tool.execute.after` 挂钩中替换错误对象导致的类型转换问题。
   - **类型：** 核心修复。

5. **[contributor] feat(app): decision inbox section in the Inbox sidebar** (#67228)
   - **摘要：** 在实验性收件箱侧边栏中添加“决策收件箱”，为代理决策提供排队机制。
   - **类型：** 新功能。

6. **[contributor] fix(core): serialize whole-file writes with edits** (#67091)
   - **摘要：** 修复整文件写入与编辑同时进行时的预览数据陈旧问题。
   - **类型：** 修复。

7. **[contributor] fix(core): tighten sandbox confinement and machine path isolation** (#67211)
   - **摘要：** 加强工作区沙盒限制，防止沙盒路径逃逸到宿主机，并隔离跨机器路径。
   - **类型：** 安全修复。

8. **[contributor] feat(codemode): raise and configure agent() and llm() script limits** (#67221)
   - **摘要：** 提升代码模式中 `agent()` 和 `llm()` 脚本的默认限制，并允许通过配置覆盖。
   - **类型：** 功能增强。

9. **[contributor] fix(codemode): keep agent() children quiet in subagent reports and compaction** (#67226)
   - **摘要：** 修复子代理报告中 `agent()` 子进程冗余唤醒的问题。
   - **类型：** 修复。

10. **[contributor] refactor(core): share kv scan, lease, and console request helpers** (#67217)
    - **摘要：** 重构代码，消除数据库扫描、租约和请求辅助函数的重复实现。
    - **类型：** 重构。

## 5. 功能需求趋势
- **桌面端增强：** 社区对桌面端自动化（Automations）功能的反馈积极，需求集中在会话管理、任务监控及操作控制。
- **免费层体验：** 大量 Issue 聚焦于 Free Tier 的额度限制与重置机制，用户对免费服务的稳定性有较高期待。
- **跨平台兼容性：** 针对 macOS、Linux、iOS 及 Firefox Zen 等特定环境的 UI 和功能适配问题持续出现。
- **MCP 协议集成：** 对 Model Context Protocol（MCP）的连接稳定性、错误处理及工具调用反馈的请求增多。

## 6. 开发者关注点
- **多进程异常：** Windows 桌面端启动时产生大量 `conhost.exe` 后台进程，影响系统资源。
- **数据迁移与持久化：** V1 到 V2 的会话迁移存在遗漏问题，用户担心历史数据丢失。
- **终端与搜索：** Web 端终端复制后文本未取消选中、文件源码视图的搜索功能存在边界问题。
- **安全与权限：** 沙盒逃逸风险、OAuth 认证路径错误、授权对话框溢出等安全问题需持续关注。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报 (2026-11-30)

## 1. 今日速览
过去24小时内，Pi 社区活跃度较高，共有 **7 个 PR** 和 **25 个 Issue** 更新。社区主要关注 **AI 模型适配**（DeepSeek、Google AI、Bedrock）、**终端 UI 体验优化**（光标粘贴、窗口缩放）以及 **扩展系统稳定性**（MCP 工具兼容性、权限控制）。部分关键 Bug（如 macOS 睡眠导致的请求挂起、OpenBSD 兼容性）已获修复。

## 2. 版本发布
**无新版本发布**。

## 3. 社区热点 Issues

**1) #11071 [ai] Preserve structured provider failure metadata**
*   **重要性**: AI 调试与错误处理的核心增强。Cherry Studio Mobile 需要这些元数据来准确判断错误类型和重试策略。
*   **状态**: 开放中，9 条评论。
*   **链接**: [Issue #11071](https://github.com/badlogic/pi-mono/issues/11071)

**2) #11383 [tui] Pasted ANSI leaves escape-sequence corpses**
*   **重要性**: 终端复制粘贴体验的重大缺陷。未处理的 ANSI 转义序列会导致光标卡死或文本残留，严重影响 TUI 交互。
*   **状态**: 开放中，7 条评论。
*   **链接**: [Issue #11383](https://github.com/badlogic/pi-mono/issues/11383)

**3) #12672 [macOS] Requests hang after sleep**
*   **重要性**: macOS 平台稳定性问题。睡眠后 HTTP 请求挂起数小时，导致缓存失效和重试失败，影响长任务连续性。
*   **状态**: 已关闭。
*   **链接**: [Issue #12672](https://github.com/badlogic/pi-mono/issues/12672)

**4) #12181 [durable] Host restart leaves progress delta**
*   **重要性**: Durable Object 长期稳定性问题。重启后残留的进度差值可能导致 LiveDoc 永久损坏，破坏数据一致性。
*   **状态**: 开放中。
*   **链接**: [Issue #12181](https://github.com/badlogic/pi-mono/issues/12181)

**5) #12573 [bedrock] "Too many tokens" throttle not retried**
*   **重要性**: Amazon Bedrock 适配问题。由于缺少自动重试机制，高频使用时会被限流阻断，影响 Agent 执行流。
*   **状态**: 开放中。
*   **链接**: [Issue #12573](https://github.com/badlogic/pi-mono/issues/12573)

**6) #12670 [tui] Doesn't relayout on window resize**
*   **重要性**: 终端窗口自适应缺陷。调整窗口大小时内容被裁剪而非重排，破坏了 TUI 的多面板布局体验。
*   **状态**: 已关闭。
*   **链接**: [Issue #12670](https://github.com/badlogic/pi-mono/issues/12670)

**7) #12669 [extension] Add file/network isolation controls**
*   **重要性**: 扩展安全性与隔离性增强。允许用户限制扩展工具的文件访问、网络请求和变量注入，防止恶意扩展越权。
*   **状态**: 已关闭。
*   **链接**: [Issue #12669](https://github.com/badlogic/pi-mono/issues/12669)

**8) #12667 [auth] Model not found with env vars**
*   **重要性**: 认证与配置兼容性 Bug。从环境变量或 models.json 加载 Key 时认证失败，阻碍自动化脚本运行。
*   **状态**: 已关闭。
*   **链接**: [Issue #12667](https://github.com/badlogic/pi-mono/issues/12667)

**9) #12663 [tui] Quoted list items color mismatch**
*   **重要性**: UI 渲染细节问题。引用列表项的第一行颜色异常，影响代码展示的可读性。
*   **状态**: 开放中。
*   **链接**: [Issue #12663](https://github.com/badlogic/pi-mono/issues/12663)

**10) #12656 [extension] trigger-compact.ts aborts active run**
*   **重要性**: 扩展 API 文档与行为不一致。`compact()` 方法会中止当前 Agent 运行，但文档未明确说明，可能导致意外行为。
*   **状态**: 已关闭。
*   **链接**: [Issue #12656](https://github.com/badlogic/pi-mono/issues/12656)

## 4. 重要 PR 进展

**1) #12673 [codemode] Scripts shadow tools/console**
*   **内容**: 修复 Codemode 脚本中 `tools` 和 `console` 全局变量定义的语法错误，允许脚本局部覆盖这些参数。
*   **状态**: 已关闭。
*   **链接**: [PR #12673](https://github.com/badlogic/pi-mono/pull/12673)

**2) #12662 [coding-agent] Keep transcript tool order**
*   **内容**: 修复插件延迟注册工具时导致转录内容工具列表顺序错乱的问题，确保系统提示词一致性。
*   **状态**: 已关闭。
*   **链接**: [PR #12662](https://github.com/badlogic/pi-mono/pull/12662)

**3) #12657 [google-ai] Add Google AI Pro support**
*   **内容**: 扩展 Google AI 登录支持，从 Ultra 计划扩展到 Pro 和 Ultra 两种计划，适配更广泛的用户群体。
*   **状态**: 已关闭。
*   **链接**: [PR #12657](https://github.com/badlogic/pi-mono/pull/12657)

**4) #12659 [codemode] Guard non-array promptGuidelines**
*   **内容**: 修复 MCP 服务器提供的非数组 `promptGuidelines` 导致的崩溃问题，增加类型检查。
*   **状态**: 已关闭。
*   **链接**: [PR #12659](https://github.com/badlogic/pi-mono/pull/12659)

**5) #12574 [ai] Retry Bedrock token throttling**
*   **内容**: 实现 Bedrock "Too many tokens" 限流的自动重试机制，与 "Too many requests" 限流保持一致的处理策略。
*   **状态**: 已关闭。
*   **链接**: [PR #12574](https://github.com/badlogic/pi-mono/pull/12574)

**6) #12668 [tui] Fast-path horizontal split rendering**
*   **内容**: 优化 TUI 组件的 `paintBox` 和 `sliceWithWidth`，通过 15 行代码的快速路径提升水平分屏渲染速度约 5 倍。
*   **状态**: 已关闭。
*   **链接**: [PR #12668](https://github.com/badlogic/pi-mono/pull/12668)

**7) #12614 [google-ai] Google AI plan**
*   **内容**: 开放 Google AI Provider 的计划支持，目前处于开放状态，待后续跟进。
*   **状态**: 开放中。
*   **链接**: [PR #12614](https://github.com/badlogic/pi-mono/pull/12614)

## 5. 功能需求趋势

1.  **多模型生态扩展**：社区对 **DeepSeek Flash**（支持动态系统消息）、**Google AI**（Pro/Ultra 计划）以及 **Amazon Bedrock**（限流重试）的支持呼声较高，显示出对多云、多厂商模型集成的强烈需求。
2.  **终端交互体验**：大量 Issue 聚焦于 **TUI 渲染性能**（窗口缩放、光标粘贴、ANSI 处理）和 **输入稳定性**，说明开发者对 CLI 工具的交互流畅度有极高要求。
3.  **扩展安全与隔离**：新增的文件/网络隔离控制需求表明，社区正在从“功能丰富”转向“安全可控”，特别是针对 Gondolin 等扩展的权限管理。
4.  **AI 状态管理**：关于 `AssistantMessage` 元数据保留、会话树导航时的状态同步等需求，反映出 AI 代理在复杂多会话场景下的状态一致性挑战。

## 6. 开发者关注点

*   **稳定性**：macOS 睡眠挂起、OpenBSD 兼容性、Host 重启导致的数据损坏是影响生产环境使用的核心痛点。
*   **兼容性**：MCP 工具返回的非标准数据结构、不同终端对 ANSI 逃逸序列的处理差异，导致开发者在集成扩展时遇到频繁报错。
*   **性能**：长会话下的 Token 估算不准确导致压缩失败（#12572），以及 TUI 渲染在大屏下的性能瓶颈（#12668）。
*   **文档与 API**：`compact()` 等关键方法的副作用未被文档化，以及脚本中全局变量覆盖的语法限制，增加了开发者的心智负担。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期：** 2026-11-30  
**数据来源：** github.com/QwenLM/qwen-code

---

## 1. 今日速览
Qwen Code 生态系统今日迎来了 **v0.29.1** 及桌面端 v0.29.1 的正式发布，重点优化了托管 Harness 的资源调度机制与中文本地化设计。与此同时，社区在 **MCP (Model Context Protocol)** 安全性、外部工作区管理以及 CI 流水线稳定性方面反馈活跃，特别是关于权限绕过漏洞的修复进展受到高度关注。

---

## 2. 版本发布
### v0.29.1 (Stable) & Desktop v0.29.1
*   **托管 Harness 调度优化：** Harness 现在可以通过轮询而非轮询放置来认领已发布的会话，并默认关闭此功能（需手动开启）以提高稳定性。
*   **设计与文档：** 完成了设计文档中关于对抗性验证和防御性防护门的标记，并优化了中文（zh-CN）用词，提升本地化体验。
*   **SDK 更新：** TypeScript SDK 同步更新至 v0.1.41，捆绑了 CLI v0.29.1。

---

## 3. 社区热点 Issues (Top 10)

1.  **[P1 Bug] AUTO 模式下 MCP 信任绕过 LLM 分类器**
    *   **摘要：** 在 AUTO 模式下，服务器级别的信任机制绕过了 LLM 分类器，导致新添加的工具在无需审查的情况下执行。
    *   **重要性：** **严重安全漏洞**。破坏了“修复后不再重放”的核心安全原则，可能允许未经授权的工具执行。
    *   [查看 Issue #17854](https://github.com/QwenLM/qwen-code/issues/17854)

2.  **[P1 Bug] 外部工作区第一文件操作挂起并丢失 Harness 附件**
    *   **摘要：** 在外部工作区创建的第一个文件会话中，写入操作会挂起，且原始 Harness 附件会丢失。
    *   **重要性：** 影响核心会话管理功能，可能导致用户数据丢失或任务中断。
    *   [查看 Issue #18631](https://github.com/QwenLM/qwen-code/issues/18631)

3.  **[P1 Bug] 外部工作区引导期间 Worker 认领被拒绝**
    *   **摘要：** 在外部工作区引导阶段，Worker 在进行原生绑定前两次被拒绝管理认领。
    *   **重要性：** 导致新会话无法正常初始化，属于 P1 级别的 Provisioning 失败。
    *   [查看 Issue #18648](https://github.com/QwenLM/qwen-code/issues/18648)

4.  **[P1 Bug] 多字节身份的计划列表返回了其他工作区的计划**
    *   **摘要：** 在处理多字节身份时，计划列表查询逻辑错误地返回了其他工作区的内容。
    *   **重要性：** 数据隔离问题，可能导致用户看到不该看到的数据。
    *   [查看 Issue #18625](https://github.com/QwenLM/qwen-code/issues/18625)

5.  **[P1 Bug] 外部工作区删除无法完成首次 Provisioning**
    *   **摘要：** 当外部工作区的首次 Runtime Provisioning 未完成时，删除操作无法正常 settle。
    *   **重要性：** 影响资源清理流程，可能导致资源泄漏。
    *   [查看 Issue #18606](https://github.com/QwenLM/qwen-code/issues/18606)

6.  **[P1 Bug] 两个打包的 /loop E2E 测试在干净的主分支上失败**
    *   **摘要：** Cron 工具未被调用或未运行模型轮次，导致测试套件失败。
    *   **重要性：** 影响自动化测试的稳定性，可能掩盖回归缺陷。
    *   [查看 Issue #18665](https://github.com/QwenLM/qwen-code/issues/18665)

7.  **[CI 稳定性] 主 CI 失败：托管代理门控测试 (MySQL)**
    *   **摘要：** 多个测试套件（E2E、SDK Java）在 MySQL 8.4 环境下失败，涉及进程崩溃检测逻辑。
    *   **重要性：** CI 流水线频繁失败影响开发效率，特别是涉及多语言 SDK 的回归。
    *   [查看 Issue #18258](https://github.com/QwenLM/qwen-code/issues/18258)

8.  **[功能需求] 为 32K 上下文预算的模型提供自定义提供商指导**
    *   **摘要：** 请求文档化如何减少自定义 OpenAI 兼容提供商的初始工具负载，或提供明确的预检消息。
    *   **重要性：** 关系到长上下文场景下的工具链配置，属于 P2 级别但用户呼声高。
    *   [查看 Issue #12886](https://github.com/QwenLM/qwen-code/issues/12886)

9.  **[UI 体验] /advisor 模型选择器损坏 settings.json**
    *   **摘要：** 在 0.28.7 版本中，模型选择器在 settings.json 中写入乱码（null 字符 + URL），导致初始化失败。
    *   **重要性：** 影响用户配置持久化，属于 P3 级别但属于高频交互痛点。
    *   [查看 Issue #18562](https://github.com/QwenLM/qwen-code/issues/18562)

10. **[安全] MCP App 工具在重连时绕过执行器边界调用守卫**
    *   **摘要：** MCP App 工具路径在重连时未能执行“修复后不再重放”的授权不变式。
    *   **重要性：** 涉及会话恢复时的安全校验，属于架构层面的潜在风险。
    *   [查看 Issue #18667](https://github.com/QwenLM/qwen-code/issues/18667)

---

## 4. 重要 PR 进展 (Top 10)

1.  **[Refactor] 重构 Managed Loop 路由，使用数据声明替代源码**
    *   **内容：** 将 `ManagedLoopSkill` 中的 `PROFILE_KEYS` 声明化，用映射表替代 `if-else` 链，提升可维护性。
    *   [查看 PR #18701](https://github.com/QwenLM/qwen-code/pull/18701)

2.  **[Fix] 修复子代理工作区清理删除 gitignore 的交付物**
    *   **内容：** 在清理子代理工作区前检查忽略的报告，防止成功运行后输出文件被误删。
    *   [查看 PR #18652](https://github.com/QwenLM/qwen-code/pull/18652)

3.  **[Security/Verify] 添加验证协议和机械阻塞审查门**
    *   **内容：** 增强验证流程的盲点检测，确保沙盒验证通过后，人工审查能复现已知缺陷。
    *   [查看 PR #18609](https://github.com/QwenLM/qwen-code/pull/18609)

4.  **[Feature] 支持单存储多版本工作区扩展**
    *   **内容：** 允许不同工作区安装同一扩展的不同版本，同时复用全局用户本地存储。
    *   [查看 PR #18526](https://github.com/QwenLM/qwen-code/pull/18526)

5.  **[Fix] 交付团队报告给 Leader**
    *   **内容：** 修复本地 ACP 托管会话中，队友报告无法正确传达到 Leader 的问题。
    *   [查看 PR #18604](https://github.com/QwenLM/qwen-code/pull/18604)

6.  **[Fix] 为 Gemini 2.5 设置 64K 输出限制**
    *   **内容：** 修正模型输出上限配置，确保 Gemini 2.5 Pro/Flash 等版本获得正确的 Token 限制。
    *   [查看 PR #18630](https://github.com/QwenLM/qwen-code/pull/18630)

7.  **[Feature] Web Shell 优化背景轮次显示**
    *   **内容：** 折叠连续的背景任务轮次，改善长序列任务的识别度和细节检查体验。
    *   [查看 PR #18664](https://github.com/QwenLM/qwen-code/pull/18664)

8.  **[Fix] 修复 /advisor 模型选择器损坏配置的问题**
    *   **内容：** 修复导致 `settings.json` 中 `advisorModel` 字段被污染的 Bug。
    *   [查看 PR #18652](https://github.com/QwenLM/qwen-code/pull/18652)

9.  **[Verify] 停止在没有检查工件的情况下声明“无报告”**
    *   **内容：** 修正 CI 验证逻辑，不再仅凭任务结论推断报告存在，而是直接检查工件。
    *   [查看 PR #18699](https://github.com/QwenLM/qwen-code/pull/18699)

10. **[Feature] Web Shell iOS 浏览器边界与本地配方**
    *   **内容：** 在验证流程中明确 WebKit 边界，增加本地验证配方，确保测试覆盖真实 iOS 环境。
    *   [查看 PR #18698](https://github.com/QwenLM/qwen-code/pull/18698)

---

## 5. 功能需求趋势

*   **MCP (Model Context Protocol) 安全与集成：** 这是目前最集中的讨论点。社区高度关注 MCP 工具的权限控制、OAuth 登录流程以及重连时的安全守卫，显示出开发者对 AI Agent 安全边界的强烈关注。
*   **外部工作区与多租户管理：** 多个 Issue 聚焦于外部提供者（External Workspace）的初始化、资源清理和身份隔离，反映了多租户架构在实际部署中的复杂性。
*   **Web Shell 交互体验：** 开发者对 Web Shell 的 UI 交互提出了具体需求，包括触摸友好设计、会话历史搜索以及状态感知的交互，显示出对非终端环境体验的重视。

---

## 6. 开发者关注点

*   **CI/CD 稳定性：** 多个高优先级的 CI 失败（尤其是涉及 MySQL 和 E2E 测试）阻塞了开发流程，社区迫切需要提升测试环境的稳定性。
*   **配置持久化与错误恢复：** 关于 `settings.json` 损坏以及会话恢复（Rewind）的 Bug 反馈较多，开发者希望工具在异常状态下能更好地保存状态或提供恢复机制。
*   **模型配置灵活性：** 开发者希望减少硬编码的模型参数（如 temperature），并需要针对不同上下文预算（32K）的清晰配置指南。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

⚠️ 摘要生成失败。

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*