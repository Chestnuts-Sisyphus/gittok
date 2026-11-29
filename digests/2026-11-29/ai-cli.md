# AI CLI 工具社区动态日报 2026-11-29

> 生成时间: 2026-11-29 00:56 UTC | 覆盖工具: 9 个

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

## Claude Code Skills 社区热点报告（截至 2026‑11‑29）

### 1️⃣ 热门 Skills 排行（评论/关注度最高的 5‑8 条 PR）

| # | Skill（PR） | 功能概述 | 社区讨论热点 | 当前状态 |
|---|------------|----------|--------------|----------|
| **#1245** | **notion-spec-to‑implementation** | 将产品/技术规格页面自动转化为 Notion 任务、验收标准与进度追踪，帮助 Claude Code 直接生成可落地的实现计划。 | ① 规格解析的准确度与多语言支持；② 与 Notion API 鉴权、速率限制的兼容性；③ 任务拆解粒度的可配置性。 | **OPEN** |
| **#1771** | **proofcore-contract‑auditor** | 为 Web3 开发者提供 Solidity / Rust 合约的自动化静态审计，并将审计证明锚定到 TON 区块链。 | ① 零存储 Merkle 证明的安全模型；② 多语言审计规则的可扩展性；③ 合约大小与链上写入成本。 | **OPEN** |
| **#1703** | **md2video‑audio** | 零成本将 Markdown 文档直接编译为带有人声配音的 MP4 视频（使用 Marp + TTS），适用于培训、演示等场景。 | ① TTS 质量、语言/口音选择；② 视频渲染性能（大文档是否会 OOM）；③ 与现有 `presentation‑factory` 的兼容。 | **OPEN** |
| **#1742** | **mcp‑builder (streamable_http_client) 修复** | 适配 MCP ≥ 2.0 的 `streamable_http_client` 重命名及自定义 HTTP Header 配置，保证 Skill 能在最新 MCP 环境下正常运行。 | ① 向后兼容性测试；② 对自定义 Header 的安全审计（是否泄露凭证）；③ CI 中的跨平台验证。 | **OPEN** |
| **#1298** | **skill‑creator 稳定性提升** | 将 Trigger 评估隔离、修复 Windows 子进程管道竞争、处理运行时异常，提升 Skill‑Creator 在多平台的可靠性。 | ① Windows‑specific bug 复现与根因；② 触发评估的误报/漏报率；③ 对 CI 并发执行的影响。 | **OPEN** |
| **#1980** | **webapp‑testing: 避免 shell=True** | 将 `with_server.py` 中的 `subprocess.Popen(..., shell=True)` 替换为安全的参数列表，消除命令注入风险（CWE‑78）。 | ① 安全审计最佳实践；② 对已有自定义启动脚本的兼容性；③ 对错误信息的可追溯性。 | **OPEN** |
| **#1792** | **docx: LibreOffice 超时检测** | 当 `soffice` 超时或输出仍带修订标记时返回错误，防止错误的“接受修改”结果进入后续流程。 | ① 超时阈值的可调性；② 对不同平台 LibreOffice 行为差异的测试；③ 与 `docx‑review` 系列 Skill 的衔接。 | **OPEN** |
| **#525** | **pyxel‑game 开发** | 为 Python Retro‑Game 开发提供完整的创建、调试、帧检视与状态检查工作流，支持 headless 运行与 CI 测试。 | ① 游戏循环的可观测性（帧截图、状态快照）；② 与 `algorithmic‑art`、`image‑proc` 的资源共享；③ 对 Windows/macOS 的图形依赖处理。 | **OPEN** |

> **注**：所有 PR 当前均为 **OPEN**（未合并），但因评论/关注度高，已形成显著社区讨论。

---

### 2️⃣ 社区需求趋势（从 Issues 中提炼的热点方向）

| 方向 | 关键需求 | 代表 Issue（评论数） |
|------|----------|----------------------|
| **安全与信任** | 防止社区 Skills 冒充官方 `anthropic/` 命名空间，建立命名/签名机制。 | #492（46 条评论） |
| **组织级共享 & 运营效率** | 在 Claude.ai 中实现组织内部的 Skill 共享库、统一链接或目录，省去手动下载/上传。 | #228（17 条评论） |
| **评估与触发可靠性** | `run_eval.py` 多工作线程下触发率几乎为 0，需修复评估管线的并发与匹配逻辑。 | #556（13 条评论）<br>#1352（6 条评论） |
| **内存/上下文压缩** | 提出 **compact‑memory** 记忆压缩符号化表示，降低长会话的上下文消耗。 | #1329（10 条评论） |
| **技能生命周期管理** | 用户上传后 Skill 突然消失、UUID 冲突等问题，需要更稳健的同步/版本控制。 | #62（10 条评论） |
| **质量把关流水线** | 引入“推理质量门”——前置校准、对抗审查、交付验证的多阶段管线。 | #1385（8 条评论） |
| **账号管理** | 允许在平台内更改主邮箱，防止因邮箱失效导致工作空间数据丢失。 | #1143（7 条评论） |
| **工具链上下文占用** | `claude‑api` Skill 一次调用注入 ~156k token，导致上下文溢出，需要惰性注入或分块方案。 | #1487（5 条评论） |

**整体趋势**：**安全可信、组织协作、评估可靠性以及上下文/内存效率** 是社区最迫切的需求。

---

### 3️⃣ 高潜力待合并 Skills（评论活跃、技术价值高，预计近期落地）

| PR | 亮点 | 预计影响 |
|----|------|----------|
| **#1245** – *notion‑spec‑to‑implementation* | 将自然语言规格直接映射为可执行的任务板，填补“需求 → 实现”之间的空白。 | 大幅提升产品策划到代码实现的端到端效率。 |
| **#1771** – *proofcore‑contract‑auditor* | 结合零存储 Merkle 证明，提供链上可验证的合约审计报告。 | 为 Web3 开发者提供安全审计即服务（SaaS）能力。 |
| **#1703** – *md2video‑audio* | 一键把技术文档转成带配音的视频，降低培训成本。 | 为企业内部知识传播提供低门槛媒体生成工具。 |
| **#525** – *pyxel‑game* | 完整的复古游戏开发、调试与 CI 流程包装。 | 吸引游戏教育、创意编程社区使用 Claude Code。 |
| **#1298** – *skill‑creator 稳定性* | 解决 Windows 子进程竞争、触发评估误报，提升 Skill‑Creator 的跨平台可用性。 | 为后续所有新 Skill 的创建提供可靠基础设施。 |
| **#1742** – *mcp‑builder 兼容* | 适配 MCP ≥ 2.0 的 HTTP 客户端改动，确保现有 Skill 在新版 MCP 环境下不失效。 | 维护 Skills 与底层平台的向后兼容性。 |
| **#1980** – *webapp‑testing 安全* | 消除 `shell=True` 带来的命令注入风险。 | 为所有 Web 应用测试 Skill 提供安全基线。 |
| **#1792** – *docx 超时检测* | 加强 LibreOffice 超时与修订标记检查，提升文档处理可靠性。 | 防止错误文档被误认为已完成审阅。 |

> 这些 PR 已形成活跃讨论，且涉及的技术痛点与业务价值均与社区需求高度吻合，预计在短期（1‑2 个月）内会进入合并审查阶段。

---

### 4️⃣ Skills 生态洞察（一句话总结）

> **社区当前最集中的诉求是：提升 Skills 的安全可信与跨组织协作能力，同时通过更可靠的评估与内存压缩机制，扩大自动化工作流（文档、代码、测试、Web3）在实际生产环境中的落地。**

--- 

*以上链接均指向对应的 GitHub PR / Issue，供进一步阅读与参与讨论。*

---

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

# OpenAI Codex 社区动态日报
**日期**: 2026-11-29  
**来源**: github.com/openai/codex  
**分析师**: AI 开发工具技术分析师

---

## 1. 今日速览
社区对即将到来的 **2026年12月共享配额限制** 表达了强烈不满，主要涉及 Plus 订阅用户对 Codex/Work 访问权的保留问题。同时，Windows 平台上的沙箱内存泄漏和桌面端多处 UI 回归（如权限选择器消失、本地技能不可见）引发了大量用户投诉。开发团队在过去24小时内主要修复了 Windows 沙箱权限限制、Linux 符号链接绑定限制以及 Agent Command Center 布局适配等底层问题。

---

## 2. 版本发布
**无新版本发布**。

---

## 3. 社区热点 Issues（Top 10）

**1. #58530 [OPEN] December 2026 usage limits: preserve access to ChatGPT High and Codex/Work on Plus**
*   **重要性**: ⭐⭐⭐⭐⭐ (90 👍)
*   **摘要**: 用户强烈抗议 OpenAI 计划在 12 月将 ChatGPT 和 Codex 合并为单一代币配额。Plus 订阅者担心这会削弱他们为 Codex/Work 支付的高额费用价值。
*   **反应**: 获得高支持度，反映出订阅用户对成本上升的焦虑。
*   [链接](https://github.com/openai/codex/issues/58530)

**2. #28058 [OPEN] Regression: encrypted MultiAgentV2 messages remove readable task audit trail**
*   **重要性**: ⭐⭐⭐⭐⭐ (142 👍)
*   **摘要**: 在 0.137.0 版本引入的多代理加密功能回归，导致审计日志不可读，严重影响多代理系统的可调试性。
*   **反应**: 代码审查者指出这是 6 月份的变更引入的严重问题，需要立即修复。
*   [链接](https://github.com/openai/codex/issues/28058)

**3. #62943 [OPEN] [Windows][ChatGPT Work] Nov 21 update regression: new conversations lose permission selectors**
*   **重要性**: ⭐⭐⭐⭐ (21 👍)
*   **摘要**: Windows 用户在 Nov 21 更新后发现，新建 Work 会话时，权限和执行位置选择器消失，且“最大推理努力”设置也不见了。
*   **反应**: 用户抱怨这是“糟糕的体验”，且助手无法提供解决方案。
*   [链接](https://github.com/openai/codex/issues/62943)

**4. #61348 [OPEN] Feature request: make ChatGPT + Work + Codex a continuous engineering workspace**
*   **重要性**: ⭐⭐⭐⭐ (47 评论)
*   **摘要**: 用户希望 Codex 能从“一次性任务”工具转变为支持连续上下文和记忆的“持续工程工作区”。
*   **反应**: 这是一个长期愿景，社区普遍认为当前的会话管理限制了其作为开发工作台的价值。
*   [链接](https://github.com/openai/codex/issues/61348)

**5. #62967 [OPEN] macOS Desktop: Local Work ignores network access settings**
*   **重要性**: ⭐⭐⭐ (7 👍)
*   **摘要**: macOS 桌面版 ChatGPT Work 忽略了已启用的网络访问设置，强制设置 `CODEX_SANDBOX_NETWORK_DISABLED=1`。
*   **反应**: 用户无法在本地工作区使用联网功能，导致功能失效。
*   [链接](https://github.com/openai/codex/issues/62967)

**6. #62700 [CLOSED] macOS desktop regression: enabled local skills disappear from the slash menu**
*   **重要性**: ⭐⭐⭐ (17 👍)
*   **摘要**: 在 26.1117.31558 版本中，用户配置的本地技能在斜杠菜单中消失。
*   **反应**: 该问题已于近日关闭，确认是回归 Bug。
*   [链接](https://github.com/openai/codex/issues/62700)

**7. #37380 [CLOSED] 0.147.0 regression: Azure Responses rejects empty functions namespace description**
*   **重要性**: ⭐⭐ (43 👍)
*   **摘要**: Azure 自定义模型提供商在 0.147.0 版本中拒绝空的 functions 命名空间描述，导致调用失败。
*   **反应**: 已被标记为关闭，表明该问题已在后续版本中修复。
*   [链接](https://github.com/openai/codex/issues/37380)

**8. #63093 [OPEN] [macOS] Local/cloud run selector missing when starting a new chat**
*   **重要性**: ⭐⭐ (9 👍)
*   **摘要**: 在新创建的 Work 聊天中，原本的“本地/云端”运行位置选择器消失，用户无法控制执行环境。
*   **反应**: 用户认为这是严重的功能缺失，影响工作流。
*   [链接](https://github.com/openai/codex/issues/63093)

**9. #55812 [OPEN] Severe Kernel Nonpaged Pool Memory Leak (Tag: NtFc)**
*   **重要性**: ⭐⭐ (0 👍)
*   **摘要**: Codex Desktop 在运行一段时间后会导致 Windows 内核非分页池内存严重泄漏（约 3GB）。
*   **反应**: 虽然点赞数低，但属于严重的系统稳定性问题，影响范围广。
*   [链接](https://github.com/openai/codex/issues/55812)

**10. #63009 [OPEN] Windows sandbox leaks kernel token objects**
*   **重要性**: ⭐ (3 评论)
*   **摘要**: Windows 沙箱在运行一天后会导致内核令牌对象泄漏，占用大量 Paged Pool 内存。
*   **反应**: 与上述内存泄漏问题可能相关，涉及底层沙箱机制。
*   [链接](https://github.com/openai/codex/issues/63009)

---

## 4. 重要 PR 进展（Top 10）

**1. #64415 [CLOSED] Preserve Linux sandbox restrictions across writable symlink aliases**
*   **内容**: 修复了 Linux 沙箱中符号链接别名导致的权限限制失效问题。当涉及可写符号链接时，确保父目录的拒绝掩码和只读挂载仍然生效。
*   [链接](https://github.com/openai/codex/pull/64415)

**2. #64416 [CLOSED] Honor declared filesystem permissions in Windows sandboxes**
*   **内容**: 修复了 Windows 沙箱中文件系统策略声明被忽略的问题。特别是在 MXC 卷扩展和受限令牌后端兼容性检查中，确保目录别名不被错误覆盖。
*   [链接](https://github.com/openai/codex/pull/64416)

**3. #64422 [CLOSED] Require a resolved filesystem policy before probing Bubblewrap**
*   **内容**: 修复了在应用沙箱元数据保护之前，Bubblewrap 可执行文件探测可能绕过文件系统策略的安全漏洞。
*   [链接](https://github.com/openai/codex/pull/64422)

**4. #64425 [CLOSED] Keep MCP guardian elicitation fixtures local in remote tests**
*   **内容**: 改进测试基础设施，确保在远程测试环境中，Python MCP 固件仍能访问本地环境。
*   [链接](https://github.com/openai/codex/pull/64425)

**5. #64411 [CLOSED] Fit the Agent Command Center grouping header to the panel**
*   **内容**: UI 优化，修复了 Agent Command Center 分组标题在窄面板中裁剪的问题。通过缩短标签名或仅显示分组名来适应布局。
*   [链接](https://github.com/openai/codex/pull/64411)

**6. #21796 [OPEN] App-server sessions need stable prompt-cache key support for identical startup context**
*   **内容**: 请求为 App-server 会话提供稳定的 `prompt_cache_key` 支持。目前独立会话使用 Thread ID 作为 Key，导致缓存无法跨会话复用。
*   [链接](https://github.com/openai/codex/pull/21796)

**7. #35300 [OPEN] GPT-5.6 prompt caching: Codex cannot emit prompt_cache_breakpoint**
*   **内容**: 报告 GPT-5.6 模型不支持 `prompt_cache_breakpoint` 语法，导致无法在启动前缀中设置缓存断点。
*   [链接](https://github.com/openai/codex/pull/35300)

**8. #59114 [OPEN] Windows Computer Use fails after recent update**
*   **内容**: Windows Computer Use 插件在更新后无法连接原生管道，可能是系统兼容性问题。
*   [链接](https://github.com/openai/codex/pull/59114)

**9. #29377 [OPEN] Expose prompt_cache_key for independent codex exec sessions**
*   **内容**: 请求 CLI 独立执行会话能够暴露 `prompt_cache_key`，以便在多个会话间共享启动上下文缓存。
*   [链接](https://github.com/openai/codex/pull/29377)

**10. #54490 [OPEN] Chrome/Edge extension v1.26 breaks local browser-control mode**
*   **内容**: 扩展 v1.26 强制加载 `chatgpt.com` iframe，移除了之前的本地浏览器控制模式，并导致 CSP frame-ancestors 缺失。
*   [链接](https://github.com/openai/codex/pull/54490)

---

## 5. 功能需求趋势

1.  **多 Agent 与会话持久化**: 社区高度关注 MultiAgentV2 的审计日志可读性（#28058）以及如何将 Codex 打造为连续工程工作区（#61348），反映出从单次任务向长期协作的转型需求。
2.  **沙箱安全与性能**: Windows 沙箱的内存泄漏（#55812, #63009）和权限绕过问题（PR #64416）是焦点，同时社区在 Linux 环境下对符号链接权限限制的讨论（PR #64415）也显示了沙箱底层机制的复杂性。
3.  **跨平台 UI 一致性**: macOS 和 Windows 用户均报告了 UI 控件消失（如权限选择器、技能菜单、运行位置选择器）的回归问题，表明在快速迭代中保持 UI 逻辑的稳定性是挑战。
4.  **模型与缓存优化**: 针对 GPT-5.6 的 Prompt Caching 断点支持（#35300, #29377）以及 Azure 环境下的模型兼容性问题（#37380）是开发者和企业用户关注的技术细节。

---

## 6. 开发者关注点

*   **成本控制与配额管理**: 订阅用户对即将到来的 ChatGPT/Codex 合并配额表示强烈担忧，担心现有 Plus 权益被稀释。
*   **调试与可观测性**: 加密功能导致审计日志丢失（#28058），严重阻碍了开发者在多代理环境中的问题排查。
*   **环境配置复杂性**: Azure 自定义模型提供商的配置错误（#22205）以及 CLI 与 App Server 之间的会话缓存键不一致问题，增加了使用门槛。
*   **桌面端稳定性**: Windows 内核内存泄漏和 macOS 闪退（#63582）问题严重影响了用户的日常使用体验。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报
**日期**: 2026-11-29  
**来源**: google-gemini/gemini-cli  
**分析师**: AI 开发工具技术分析师

---

## 1. 今日速览
今日社区无新版本发布。活跃的开发焦点集中在 **Agent（代理）系统的稳定性与功能增强** 上，特别是子代理（subagent）的挂起、资源管理（如 `maxTurns` 限制）以及沙盒环境的安全性问题。同时，社区对 **AST（抽象语法树）感知工具** 的探索热度上升，旨在提升代码库分析的精确度与效率。

## 2. 版本发布
*   **无新版本发布**（截至 2026-11-29）

## 3. 社区热点 Issues（精选 10）

*   **#22323: Subagent 达到最大轮次后仍报告成功，隐藏中断错误** (14 👍)
    *   **重要性**: P1 级 Bug。`codebase_investigator` 子代理在未完成分析前因达到 `MAX_TURNS` 限制而中断，但错误地报告为 `GOAL` 成功，导致用户无法察觉实际故障。
    *   **反应**: 维护者已标记为 `need-retesting`，属于核心工作流阻断问题。
    *   [查看详情](https://github.com/google-gemini/gemini-cli/issues/22323)

*   **#21409: Generalist Agent 永久挂起** (8 👍)
    *   **重要性**: P1 级 Bug。Gemini CLI 在调用通用代理时经常卡死，简单的文件夹创建操作也会导致无限等待，严重影响可用性。
    *   **反应**: 用户反馈尝试过等待一小时，建议通过提示词抑制子代理调用可暂时缓解。
    *   [查看详情](https://github.com/google-gemini/gemini-cli/issues/21409)

*   **#19873: 利用 Zero-Dependency OS Sandboxing 增强 Bash 亲和性** (1 👍)
    *   **重要性**: P2 功能增强。提案建议通过无依赖的沙盒技术，让模型更安全地使用原生 POSIX 工具，提升代码探索能力。
    *   **反应**: 讨论热度较高，涉及安全性与用户体验的平衡。
    *   [查看详情](https://github.com/google-gemini/gemini-cli/issues/19873)

*   **#21968: Gemini 未充分利用 Skills 和 Sub-agents** (0 👍)
    *   **重要性**: P2 体验优化。模型在处理相关任务时缺乏自主调用自定义技能（如 Gradle、Git）的能力，需用户手动干预。
    *   **反应**: 认为是体验问题，非严重 Bug，但影响自动化效率。
    *   [查看详情](https://github.com/google-gemini/gemini-cli/issues/21968)

*   **#22267: Browser Agent 忽略 settings.json 配置覆盖** (0 👍)
    *   **重要性**: P2 配置 Bug。浏览器代理无法正确读取全局或项目的 `settings.json` 中的 `maxTurns` 等设置，导致行为不可控。
    *   **反应**: 具体影响会话管理和资源消耗。
    *   [查看详情](https://github.com/google-gemini/gemini-cli/issues/22267)

*   **#24246: 工具数量超过 128 个时遭遇 400 错误** (0 👍)
    *   **重要性**: P2 性能与扩展性。当可用工具超过特定阈值时，API 调用失败，建议 Agent 能够智能限制工具范围。
    *   **反应**: 关系到大型代码库或复杂插件环境下的可用性。
    *   [查看详情](https://github.com/google-gemini/gemini-cli/issues/24246)

*   **#22672: Agent 应停止/劝阻破坏性行为** (1 👍)
    *   **重要性**: P2 安全性。在复杂 Git 操作中，模型偶尔会使用 `git reset --force` 等危险命令，缺乏自我保护机制。
    *   **反应**: 关注 AI 代理的安全性边界。
    *   [查看详情](https://github.com/google-gemini/gemini-cli/issues/22672)

*   **#22465: 创建 Vite App 时在交互式提示处卡死** (0 👍)
    *   **重要性**: P2 交互 Bug。代理在创建应用时无法正确处理终端交互输入，导致流程中断。
    *   **反应**: 需要调整提示词或行为评估以修复。
    *   [查看详情](https://github.com/google-gemini/gemini-cli/issues/22465)

*   **#30517: Headless MCP 诊断隐藏底层错误** (0 👍)
    *   **重要性**: P3 调试体验。在无头模式下，MCP 错误诊断建议了无法执行的交互命令，误导用户排查。
    *   **反应**: 影响开发者调试效率。
    *   [查看详情](https://github.com/google-gemini/gemini-cli/issues/30517)

*   **#22745: 评估 AST 感知文件读取、搜索和映射的影响** (1 👍)
    *   **重要性**: P2 架构探索。社区开始关注利用 AST 工具（如 `tilth` 或 `glyph`）进行更精确的代码库映射，以减少 Token 消耗和噪音。
    *   **反应**: 这是一个 Epic，涉及未来代码库分析工具链的重构。
    *   [查看详情](https://github.com/google-gemini/gemini-cli/issues/22745)

## 4. 重要 PR 进展（精选 10）

*   **#30516: 修复 WSL2 环境下的图片粘贴功能** (0 👍)
    *   **内容**: 修复了在 WSL2 Ubuntu 中使用 `Alt+V` 粘贴图片时静默失败的问题。解决了 WSLg 环境下 `XDG_SESSION_TYPE` 检测失效的问题。
    *   **影响**: 改善了跨平台（特别是 Windows WSL 用户）的剪贴板体验。
    *   [查看详情](https://github.com/google-gemini/gemini-cli/pull/30516)

*   **#30513: 修正系统设置和策略路径加载** (0 👍)
    *   **内容**: 修复了 A2A 服务器设置加载问题，确保系统默认值、用户设置和工作区设置能正确合并，并保留工具限制。
    *   **影响**: 防止配置覆盖导致的权限或功能异常。
    *   [查看详情](https://github.com/google-gemini/gemini-cli/pull/30513)

*   **#30512: 修正 Shell 沙盒拒绝启发式中的 ExitCode 检查** (0 👍)
    *   **内容**: 修复了将 `null` exitCode 视为非零错误的问题。这导致被信号终止的进程总是被错误地判定为沙盒违规。
    *   **影响**: 提高了进程终止状态判断的准确性，减少误报。
    *   [查看详情](https://github.com/google-gemini/gemini-cli/pull/30512)

*   **#30509: 将 403 CONSUMER_INVALID 错误转换为可操作的提示** (0 👍)
    *   **内容**: 当使用无效的 Google Cloud 项目时，将晦涩的 `403 PERMISSION_DENIED` 错误转换为“缺少项目”的具体提示。
    *   **影响**: 显著改善用户在配置错误时的错误体验。
    *   [查看详情](https://github.com/google-gemini/gemini-cli/pull/30509)

*   **#30507: 说明被中断的工具调用可能已生效** (0 👍)
    *   **内容**: 在 Headless 模式下，当 SIGINT 中止 MCP 工具时，更新结果说明，告知用户操作可能已生效，而不仅仅是被取消。
    *   **影响**: 提升了用户对异步工具执行状态的感知。
    *   [查看详情](https://github.com/google-gemini/gemini-cli/pull/30507)

*   **#30268: 尊重 YOLO 模式下的构建文件检查** (已合并)
    *   **内容**: 修复了在 `--approval-mode=yolo` 模式下，构建文件保护机制仍会弹出确认框的问题，确保自主运行不被打断。
    *   **影响**: 优化了自动化构建流程的流畅度。
    *   [查看详情](https://github.com/google-gemini/gemini-cli/pull/30268)

*   **#30277: 改善沙盒权限拒绝检测** (已合并)
    *   **内容**: 统一了容器化和受限环境下的权限错误处理逻辑，解决了 POSIX 沙盒检测遗漏的问题。
    *   **影响**: 增强了跨平台沙盒环境的安全性。
    *   [查看详情](https://github.com/google-gemini/gemini-cli/pull/30277)

*   **#30279: 保留函数调用名称以防止 400 INVALID_ARGUMENT** (已合并)
    *   **内容**: 修复了模型生成的函数调用名包含前后空格时，导致 API 返回 400 错误的问题。
    *   **影响**: 修复了模型与工具调用的兼容性问题。
    *   [查看详情](https://github.com/google-gemini/gemini-cli/pull/30279)

*   **#30281: 支持 Node 26 的 Fetch 超时配置** (已合并)
    *   **内容**: 升级核心库以支持 Node 26 的原生 Fetch API，并修复了超时配置的兼容性问题。
    *   **影响**: 适配了最新的 Node.js 版本。
    *   [查看详情](https://github.com/google-gemini/gemini-cli/pull/30281)

*   **#30267: 检测本地 Git Clone 安装** (已合并)
    *   **内容**: 修复了从源码目录运行 CLI 时误触发后台 `npm install -g` 的问题。
    *   **影响**: 防止了不必要的后台网络请求和资源占用。
    *   [查看详情](https://github.com/google-gemini/gemini-cli/pull/30267)

## 5. 功能需求趋势
*   **AST 感知工具链探索**: 社区正在从单纯的文本搜索转向基于 AST（抽象语法树）的精确代码分析（如 `glyph`, `tilth`），旨在通过结构化理解减少 Token 消耗并提高分析精度。
*   **Agent 自主性与安全**: 开发者高度关注 Agent 在使用危险命令（如 `git reset`）、处理交互式提示以及工具调用超时时的自主判断能力。
*   **配置管理精细化**: 对 `settings.json` 的配置优先级、跨工作区策略管理以及沙盒权限检测的准确性提出了更高要求。
*   **多代理协作**: 关于共享内存、并行子代理协作以及轨迹可见性的讨论增多，预示着未来架构将向更复杂的协作模式演进。

## 6. 开发者关注点
*   **稳定性**: `Generalist Agent` 的挂起问题和 `Subagent` 的状态报告错误是目前最严重的阻碍性 Bug。
*   **资源消耗**: 工具调用数量上限（128/400）和 Token 消耗是处理大型项目时的主要瓶颈。
*   **跨平台兼容性**: WSL2 环境下的剪贴板、Wayland 下的浏览器代理以及 Node 26 的支持是近期高频的修复需求。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期：** 2026-11-29  
**数据范围：** 过去 24 小时更新

---

## 1. 今日速览

GitHub Copilot CLI 发布了 **v1.0.118-2** 版本，主要修复了在 `Ctrl+R` 搜索匹配后，使用上下键导航历史记录时会出现意外应用隐藏建议的问题，优化了交互体验。社区活跃度较高，过去 24 小时内有 27 个 Issue 更新，主要集中在权限持久化、会话管理、终端渲染优化以及 macOS Entra ID 登录体验的改进。

---

## 2. 版本发布

**v1.0.118-2**
*   **修复内容：** 修复了在 `Ctrl+R` 搜索匹配后，使用上下键导航提示历史记录时，会意外应用隐藏建议的问题。

---

## 3. 社区热点 Issues

### 🔥 高关注度与需求强烈
1.  **[Issue #2284] 持久化 `/add-dir` 允许目录配置**
    *   **重要性：** 核心功能请求。用户希望将 `/add-dir` 添加的目录权限保存到配置文件中，以便在会话重启后自动应用，无需重复授权。
    *   **反应：** 获得 21 个点赞，讨论 4 条。
    *   [查看详情](https://github.com/github/copilot-cli/issues/2284)

2.  **[Issue #5589] CLI 忽略提交指令与规则检查**
    *   **重要性：** 交互逻辑缺陷。尽管用户明确拒绝并要求检查规则，Copilot 仍会重复尝试添加 `Co-authored-by` 标记，影响开发流。
    *   **反应：** 被标记为 Bug，开发者反馈强烈。
    *   [查看详情](https://github.com/github/copilot-cli/issues/5589)

3.  **[Issue #5600] macOS Entra Broker 登录无法缓存**
    *   **重要性：** 用户体验痛点。每次会话都需要重新选择账户，且 MSAL 键链保存失败，严重影响远程 Azure DevOps MCP 的使用效率。
    *   **反应：** 紧急程度高，影响跨平台协作。
    *   [查看详情](https://github.com/github/copilot-cli/issues/5600)

### 🐛 稳定性修复与体验优化
4.  **[Issue #5609] Windows Toast 通知无法聚焦会话**
    *   **重要性：** 平台特定 Bug。点击“打开”按钮仅打开空白终端，导致无法立即继续工作。
    *   **反应：** 1 个评论，版本受影响为 1.0.117。
    *   [查看详情](https://github.com/github/copilot-cli/issues/5609)

5.  **[Issue #5601] Sandbox 绕过提示异常**
    *   **重要性：** 权限模型 Bug。在已授予显式读写权限的目录下，编辑技能仍触发沙箱绕过提示，逻辑不一致。
    *   **反应：** 1 个点赞。
    *   [查看详情](https://github.com/github/copilot-cli/issues/5601)

6.  **[Issue #5604] ACP 模式忽略 `fusionTier=high`**
    *   **重要性：** 模型路由 Bug。使用 `--acp` 模式时，即便设置了高融合等级，仍走标准路由而非 HydraFusion 路由。
    *   **反应：** 0 点赞，功能期望明确。
    *   [查看详情](https://github.com/github/copilot-cli/issues/5604)

7.  **[Issue #5607] 推理模型上下文估算错误**
    *   **重要性：** 性能问题。推理模型的旧 token 未被正确清理，导致上下文窗口过早被填满并频繁压缩。
    *   **反应：** 影响长对话场景下的性能。
    *   [查看详情](https://github.com/github/copilot-cli/issues/5607)

8.  **[Issue #5606] PR 会话中用户扩展无法启动**
    *   **重要性：** 插件兼容性。链接了 Pull Request 的会话无法加载用户扩展的工具和钩子，限制了功能扩展。
    *   **反应：** 0 点赞。
    *   [查看详情](https://github.com/github/copilot-cli/issues/5606)

9.  **[Issue #5603] Windows 浏览器激活路径编码问题**
    *   **重要性：** 平台兼容性。Windows 控制台代码页 850 下，包含 Unicode 字符的配置文件路径导致激活失败。
    *   **反应：** 0 点赞。
    *   [查看详情](https://github.com/github/copilot-cli/issues/5603)

10. **[Issue #4995] 改进对话回溯高亮与折叠**
    *   **重要性：** 终端渲染优化。长对话难以查找历史记录，请求支持高亮特定回合并折叠中间内容。
    *   **反应：** 2 个点赞。
    *   [查看详情](https://github.com/github/copilot-cli/issues/4995)

---

## 4. 重要 PR 进展

*   **当前无新的 Pull Requests 更新**（过去 24 小时内）。
    *   *注：开发活动主要集中在对 Issues 的讨论和修复，尚未提交新的代码合并请求。*

---

## 5. 功能需求趋势

从今日更新的 Issues 中，可以观察到以下几个社区关注的功能方向：

1.  **会话与配置持久化 (Session Persistence & Config):**
    *   社区强烈要求将工作目录、`/add-dir` 权限列表以及会话配置持久化到本地配置文件，以减少重复配置和权限确认的开销（如 Issue #2284, #1740）。
2.  **交互体验与渲染优化 (UX & Terminal Rendering):**
    *   用户希望改善长对话的阅读体验，包括高亮关键回合、支持折叠历史记录（Issue #4995），以及修复 macOS Entra 登录和 Windows Toast 通知的交互障碍。
3.  **权限模型与安全边界 (Permissions & Sandbox):**
    *   关于权限提示的频率和准确性存在争议，特别是 Sandbox 模式下的绕过提示逻辑（Issue #5601）以及 ACP 模式下的内容过滤反馈机制（Issue #5602）。
4.  **模型路由与性能 (Model Routing & Performance):**
    *   开发者关注特定参数（如 `fusionTier`）在 ACP 模式下的生效情况，以及推理模型在处理长上下文时的 Token 清理效率（Issue #5604, #5607）。

---

## 6. 开发者关注点

*   **痛点 1: Windows 环境:** Unicode 路径处理、代理下载失败、Toast 通知无响应等问题在 Windows 平台反馈较多。
*   **痛点 2: 长对话管理:** 终端滚动条过长，难以快速定位历史上下文，需要更智能的渲染策略。
*   **痛点 3: MCP 与 ACP 集成:** 远程 MCP 服务器配置繁琐（需重复登录），且 ACP 模式下的路由行为与预期不符。
*   **痛点 4: 上下文管理:** 推理模型在处理大量工具调用时，历史 Token 未被及时清理导致上下文窗口浪费。

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报 (2026-11-29)

## 1. 今日速览
OpenCode 社区今日活跃度较高，主要集中在 **v2 版本的 Bug 修复** 和 **桌面端/移动端体验优化**。今日有 30 个 Issues 和 20 个 PR 更新。社区最为关注的是 **macOS 本地网络隐私权限**、**移动端输入体验** 以及 **v2 命令行参数兼容性** 问题。与此同时，核心团队正在积极推进 `workerd` 容器化改进和 MCP 协议的稳定性修复。

## 2. 版本发布
无新版本发布。

## 3. 社区热点 Issues

**#59387 Free tier usage issues (419 comments)**
*   **重要性**: 高。这是 OpenCode 免费层使用者的核心痛点，涉及 API 调用限制、计费重置机制以及桌面客户端兼容性问题。
*   **摘要**: 讨论了 "Free usage exceeded" 错误、每日免费额度重置失败以及 OpenCode Desktop 版本兼容性问题。

**#66944 Linux 插件热重载导致内存泄漏 (16 comments)**
*   **重要性**: 中。影响 Linux 用户的资源管理，可能导致服务变慢或崩溃。
*   **摘要**: 报告在 v2 版本中，每次重新加载本地插件文件都会导致服务器堆内存增长约 16 MiB，即使设置了清理超时。

**#48411 更好的执行权限和沙箱机制 (16 comments)**
*   **重要性**: 高。涉及 AI 执行代码的安全性，是开发者最关心的基础安全问题。
*   **摘要**: 请求改进当前的执行控制，使权限模式更易于访问，并增强沙箱隔离能力。

**#58080 macOS 本地网络隐私阻止后台服务 (10 comments)**
*   **重要性**: 极高。这是 macOS 15+ 用户面临的最大阻碍，导致无法连接局域网。
*   **摘要**: OpenCode 后台服务无法建立局域网 TCP 连接，报错 `EHOSTUNREACH`。修复方案建议打包签名 `.app`。

**#56218 v2 命令行参数 `-m` 不再被接受 (7 comments)**
*   **重要性**: 高。破坏性变更，影响习惯使用 v1 快速启动命令的用户。
*   **摘要**: 在 v2 中，`opencode -m provider/model` 报错 "Unrecognized flag"，导致无法通过命令行快速指定模型。

**#56386 `opencode run` 解析工作目录错误 (6 comments)**
*   **重要性**: 中。影响通过 systemd 或子进程调用的场景，可能导致工作目录混乱。
*   **摘要**: `opencode run` 优先使用 `$PWD` 环境变量而非进程的实际当前目录，导致路径解析错误。

**#63156 Firefox Zen 浏览器无法聚焦模态框 (6 comments)**
*   **重要性**: 中。Web 客户端在特定浏览器上的兼容性问题。
*   **摘要**: 在 Zen 浏览器中悬停模态框会导致组件消失，右键菜单可以唤起，但严重影响用户体验。

**#67030 OpenCode Desktop 新问题 UI 无法输入 (4 comments)**
*   **重要性**: 中。桌面端交互 Bug。
*   **摘要**: 在多选答案 UI 中，自定义回答文本框无法接受键盘输入，用户被迫禁用该功能。

**#66993 移动端 `/goal` 命令粘贴文本返回 500 (4 comments)**
*   **重要性**: 中。移动端功能缺陷。
*   **摘要**: 在 iOS 移动端连接 Windows 服务器时，粘贴目标文本会触发通用 HTTP 500 错误。

**#67045 TUI 垂直标签栏悬停卡片渲染层级错误 (2 comments)**
*   **重要性**: 低。UI 渲染细节问题。
*   **摘要**: 在窄标签栏模式下，悬停显示的标题卡片会渲染在会话列的后面，遮挡内容。

## 4. 重要 PR 进展

**#67047 fix(cli): use the working directory, not PWD (New)**
*   **内容**: 修复了 `opencode run` 和 `opencode mini` 命令错误地使用 `$PWD` 环境变量而非进程实际工作目录的问题。
*   **链接**: [GitHub PR #67047](https://github.com/anomalyco/opencode/pull/67047)

**#67016 feat(core): experimental blob API backed by SQLite (New)**
*   **内容**: 引入基于 SQLite 的实验性 Blob API，用于上传、列出和编辑会话相关的视频和文件，替代旧的基于文件存储方案。
*   **链接**: [GitHub PR #67016](https://github.com/anomalyco/opencode/pull/67016)

**#67039 refactor(core): unify Shell run lifecycles (New)**
*   **内容**: 重构 Shell 运行时生命周期，统一 `Spawned` 映射，优化跨机器 `outputPath` 处理，并修复 `workerd` 容器内存溢出问题。
*   **链接**: [GitHub PR #67039](https://github.com/anomalyco/opencode/pull/67039)

**#67033 fix(tui): re-apply terminal size when no controlling terminal (New)**
*   **内容**: 修复在 Android/Termux 或 `setsid` 启动场景下（无控制终端），终端窗口大小调整失效的问题。
*   **链接**: [GitHub PR #67033](https://github.com/anomalyco/opencode/pull/67033)

**#67037 fix(core): make idle background timers demand-driven (New)**
*   **内容**: 将后台定时器改为按需驱动，当空闲时暂停计时器，允许 Cloudflare `workerd` Durable Objects 进入休眠，降低 CPU 消耗。
*   **链接**: [GitHub PR #67037](https://github.com/anomalyco/opencode/pull/67037)

**#66892 refactor(core): keep a machine link as one state (New)**
*   **内容**: 重构机器 API 数据模型，将机器链接状态合并为单一状态，由纯步骤更改，旨在简化版本不匹配时的错误处理。
*   **链接**: [GitHub PR #66892](https://github.com/anomalyco/opencode/pull/66892)

**#67038 fix(core): discover AGENTS.md through Environment.files (New)**
*   **内容**: 修复 `AGENTS.md` 指令发现机制，使其能够正确处理 `wrk_...` 工作空间和配对机器环境，避免因冷启动沙箱失败。
*   **链接**: [GitHub PR #67038](https://github.com/anomalyco/opencode/pull/67038)

**#67035 feat(core): enable ripgrep grep/glob on paired machines (New)**
*   **内容**: 启用在配对机器上使用本地 `rg` (ripgrep) 进行搜索和文件通配符匹配，并修复跨操作系统路径格式问题。
*   **链接**: [GitHub PR #67035](https://github.com/anomalyco/opencode/pull/67035)

**#66486 fix(terminal): honor cursor shape escapes (Closed)**
*   **内容**: 修复终端光标形状问题，确保 Neovim 等终端模拟器在正常模式下请求的块状光标正确显示。
*   **链接**: [GitHub PR #66486](https://github.com/anomalyco/opencode/pull/66486)

**#66992 feat(plugin): export session hook types and document tool renames (New)**
*   **内容**: 为插件系统导出 `SessionContext` 和 `SessionRequest` 类型，并更新工具重命名的文档。
*   **链接**: [GitHub PR #66992](https://github.com/anomalyco/opencode/pull/66992)

## 5. 功能需求趋势

*   **安全性与沙箱**: `#48411` 提出了对更严格的执行权限和沙箱机制的需求，这是 AI 编码助手的核心安全基础。
*   **跨平台与兼容性**: 社区反馈集中在 macOS 15+ 隐私权限、Linux 插件内存管理以及 Web 客户端在特定浏览器（如 Zen）中的兼容性。
*   **命令行交互**: `#56218` 和 `#56386` 反映了开发者对 v2 版本 CLI 行为变更的不适应，以及对路径解析机制的稳定性要求。
*   **移动端体验**: `#66993` 和 `#67030` 指出了移动端在粘贴文本和自定义输入框上的功能缺失，移动化体验仍是待完善点。

## 6. 开发者关注点

*   **资源管理**: Linux 用户报告的插件热重载内存泄漏（`#66944`）是高频痛点，直接影响服务稳定性。
*   **系统集成**: 在 WSL、Systemd 或 Android 环境下启动 TUI 和后台服务时的路径解析、终端控制权问题频繁出现。
*   **错误反馈**: 开发者希望获得更详细的错误信息（如 `#66867` PR 中提到的 "why a refused machine is offline"），以便快速定位 Worker 版本不匹配等问题。
*   **配置灵活性**: 用户希望能通过配置禁用烦人的弹窗（如 `#67001`），并拥有更精细的模型选择和权限控制入口。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi 社区动态日报
**日期**: 2026-11-29  
**来源**: [pi-mono](https://github.com/badlogic/pi-mono)

---

## 1. 今日速览
尽管今日无新版本发布，但社区活跃度极高。核心团队修复了 **MCP (Model Context Protocol) 无状态协议 (2026-07-28)** 的集成，并解决了多个高优先级 Bug（如 OpenAI Codex 响应截断、Groq 模型兼容性）。同时，开发者社区对 **内存优化** 和 **TUI 交互体验**（如 ANSI 转义序列处理）提出了大量反馈。

---

## 2. 版本发布
**无** (无新版本发布)

---

## 3. 社区热点 Issues

1.  **[p0] OpenAI Codex: max_output_tokens 截断导致 WebSocket 断连**
    *   **链接**: [Issue #12444](https://github.com/earendil-works/pi/issues/12444)
    *   **重要性**: 🔴 **P0 级严重故障**。在处理长上下文（272k 上下文窗口）时，Token 截断逻辑破坏了 WebSocket 连续性，导致会话异常中断，严重影响使用体验。

2.  **[CLOSED] GNU Screen: TUI 颜色丢失**
    *   **链接**: [Issue #10618](https://github.com/earendil-works/pi/issues/10618)
    *   **重要性**: ⚠️ **TUI 交互兼容性**。该 Issue 已关闭，修复了在 GNU Screen 环境下，继承的 `COLORTERM` 覆盖了 Screen 自身颜色保护机制，导致终端界面失去 24-bit 颜色支持的问题。

3.  **[bug] 粘贴 ANSI 代码导致编辑器卡死**
    *   **链接**: [Issue #11383](https://github.com/earendil-works/pi/issues/11383)
    *   **重要性**: ⚠️ **编辑器稳定性**。粘贴包含 ANSI 转义序列的文本会污染 Prompt，且未终止的括号粘贴模式会锁死编辑器的输入响应（Ctrl+C 无效），属于典型的交互 Bug。

4.  **[prio:p0] 代码模式调用参数验证失败**
    *   **链接**: [Issue #12150](https://github.com/earendil-works/pi/issues/12150)
    *   **重要性**: 🔴 **核心逻辑缺陷**。模型错误地发出了空参数的 `codemode` 调用，虽然 Pi 内部进行了拦截，但这暴露了模型行为与工具规范之间的潜在不一致性。

5.  **[CLOSED] Pinned Node.js 版本在 NixOS 上引发冲突**
    *   **链接**: [Issue #12627](https://github.com/earendil-works/pi/issues/12627)
    *   **重要性**: ⚠️ **环境兼容性**。项目锁定的 Node 版本过旧，导致依赖较新 Node 版本（如 22+）的插件在 NixOS 环境下无法运行。

6.  **[OPEN] 减少内存占用**
    *   **链接**: [Issue #7772](https://github.com/earendil-works/pi/issues/7772)
    *   **重要性**: 📈 **性能优化**。这是一个长期的性能追踪 Issue。社区关注点集中在 `highlight.js` 延迟加载、图片内存去重以及 `jiti/magicast` 的内存消耗上。

7.  **[CLOSED] Groq 模型在 Strict 模式下拒绝内置工具 Schema**
    *   **链接**: [Issue #12653](https://github.com/earendil-works/pi/issues/12653)
    *   **重要性**: 🔴 **模型兼容性**。Groq 的 `gpt-oss-120b` 模型对内置的 `bash` 和 `read` 工具的 Schema 验证过于严格，导致后续请求全部失败。

8.  **[CLOSED] Pinned Node.js 版本引发 NixOS 问题**
    *   **链接**: [Issue #12627](https://github.com/earendil-works/pi/issues/12627)
    *   **重要性**: ⚠️ **环境兼容性**。项目锁定的 Node 版本过旧，导致依赖较新 Node 版本（如 22+）的插件在 NixOS 环境下无法运行。

9.  **[OPEN] 输出预算管理：中转压缩后未重新检查**
    *   **链接**: [Issue #12482](https://github.com/earendil-works/pi/issues/12482)
    *   **重要性**: 📈 **长上下文处理**。在压缩工具输出后，系统未重新评估输出预算。如果压缩后空间不足，系统应主动减少保留内容或终止会话，而不是盲目发送导致 Token 超限。

10. **[OPEN] 延迟注册工具导致 Prompt Cache 失效**
    *   **链接**: [Issue #12547](https://github.com/earendil-works/pi/issues/12547)
    *   **重要性**: 📉 **性能优化**。`/reload` 或 `resume` 操作改变了系统 Prompt 中工具列表的顺序，导致 Anthropic 的 Prompt Cache 无法被复用，进而丢失思考块。

---

## 4. 重要 PR 进展

1.  **[CLOSED] feat(mcp,coding-agent): 支持 MCP 2026-07-28 无状态协议**
    *   **链接**: [PR #12479](https://github.com/earendil-works/pi/pull/12479)
    *   **内容**: 引入 MCP 协议的最新修订版。该版本移除了 `initialize` 握手（改为 `server/discover`），使连接更轻量，解决了旧版本在 HTTP 连接中保持会话的繁琐问题。

2.  **[CLOSED] chore: update Nix model catalog pin**
    *   **链接**: [PR #12647](https://github.com/earendil-works/pi/pull/12647)
    *   **内容**: 更新 Nix 环境下的模型目录 Pin，确保环境一致性。

3.  **[CLOSED] fix(chord,p3): 修复 macOS 和 BSD 上的进程锁残留**
    *   **链接**: [PR #12635](https://github.com/earendil-works/pi/pull/12635)
    *   **内容**: 修复了在 macOS 和 BSD 系统上，Chord 进程锁文件在持有者被信号杀死后未被清理的问题。这解决了 P3 等服务在系统重启或异常退出后的死锁问题。

4.  **[OPEN] Google AI plan**
    *   **链接**: [PR #12614](https://github.com/earendil-works/pi/pull/12614)
    *   **内容**: 关于 Google AI 计划的 PR（状态为 Open，内容摘要为空，可能为讨论或规划中）。

5.  **[CLOSED] Mcp 2026 07 28**
    *   **链接**: [PR #12652](https://github.com/earendil-works/pi/pull/12652)
    *   **内容**: 对 #12479 的重构版本，正式将 MCP 2026-07-28 协议集成到 pi-mcp 和扩展中，并修复了早期版本可能破坏部分旧服务的问题。

---

## 5. 功能需求趋势

*   **长上下文与 Prompt Cache 优化**: 社区非常关注如何高效利用 Prompt Cache（如 Issue #12547），防止因工具顺序变化导致缓存失效，以及如何优化输出预算管理（Issue #12482）。
*   **协议兼容性与扩展性**: 大量 Issue 聚焦于 MCP 协议的升级（Issue #12642, #12644）以及扩展 API 的完善（如允许扩展记录使用数据 Issue #12654）。
*   **内存与性能**: 长期存在的 Issue #7772 显示，开发者对内存占用敏感，特别是在运行多个会话时。

---

## 6. 开发者关注点

*   **终端环境兼容性**: 无论是 GNU Screen (Issue #10618) 还是 NixOS (Issue #12627)，开发者都在反馈环境配置带来的兼容性问题。
*   **模型 Schema 验证**: Groq 模型对 Strict 模式的拒绝（Issue #12653）和 Codex 的参数错误（Issue #12150）表明，AI Agent 与不同模型后端的 Schema 交互是当前的难点。
*   **技能系统**: 出现了多个关于技能加载、记忆（Issue #12649）和发现机制（Issue #12646）的 Bug 报告，显示技能系统正在成为社区使用的重要功能。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期**: 2026-11-29  
**来源**: [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code)

---

## 1. 今日速览
*   **v0.29.0 正式发布**：本次更新重点强化了 Harness 故障恢复机制，支持 Broker 故障转移后恢复中断的 Turns，并修复了 Kubernetes 环境下的多成员配置问题。
*   **CI 流水线持续承压**：E2E 测试和 Managed Agent 测试出现多次失败（#18342, #18252），同时服务器磁盘空间告急（#18603），反映出系统在高并发下的稳定性挑战。
*   **模型输出限制 Bug**：多个热门模型（如 Gemini 2.5、Kimi K3）的输出 Token 限制被错误识别，导致功能受限。

---

## 2. 版本发布
### v0.29.0
**主要更新**：
*   **故障恢复增强**：Hosted Harness 现在能在 Broker 故障转移后恢复中断的 Turns，确保原始 Turn 在验证结果和检查点后继续执行。
*   **Kubernetes 优化**：启用了双成员配置支持，提升集群部署的灵活性。
*   **Bug 修复**：修复了 Action 停车（Parking）在 Harness 替换时的丢失问题，以及桌面版两个钉钉见证描述的错别字。

---

## 3. 社区热点 Issues (Top 10)

| Issue | 标题 | 重要性/描述 | 反应 |
| :--- | :--- | :--- | :--- |
| [#18342](https://github.com/QwenLM/qwen-code/issues/18342) | **E2E Tests failed (78 comments)** | 主 CI 失败，未识别到测试用例。这是目前最严重的阻塞问题，可能影响新代码合并。 | 高关注度，大量自动化报错 |
| [#18252](https://github.com/QwenLM/qwen-code/issues/18252) | **E2E Tests: cron tools (60 comments)** | 定时任务注册测试持续失败，影响开发者的工具链体验。 | 反复出现，社区讨论较多 |
| [#15486](https://github.com/QwenLM/qwen-code/issues/15486) | **Token count double counting (11 comments)** | 自动压缩后，待处理工具结果被重复计算，导致请求被强制截断。 | 核心功能 Bug，影响对话质量 |
| [#15686](https://github.com/QwenLM/qwen-code/issues/15686) | **Active Goal blocks user input (8 comments)** | 在 Goal 运行时，普通用户输入会被阻塞，直到 Goal 状态改变。 | 交互体验痛点 |
| [#18606](https://github.com/QwenLM/qwen-code/issues/18606) | **External Workspace deletion deadlock (4 comments)** | 外部工作区删除时，若首次 Provisioning 未完成，会导致死锁。 | 高优先级 P1，涉及资源管理 |
| [#18625](https://github.com/QwenLM/qwen-code/issues/18625) | **Managed schedule multibyte bug (3 comments)** | 多字节身份环境下，计划列表返回了错误的 Workspace 数据。 | 数据一致性 Bug |
| [#18629](https://github.com/QwenLM/qwen-code/issues/18629) | **Gemini 2.5 output capped at 8K (3 comments)** | Gemini 2.5 Pro/Flash 支持 64K 输出，但配置表未更新导致限制在 8K。 | 模型支持 Bug |
| [#18627](https://github.com/QwenLM/qwen-code/issues/18627) | **Kimi K3 bare names limit (3 comments)** | K3 模型名称缺少前缀时，输出限制被错误设为 32K 而非 128K。 | 模型支持 Bug |
| [#18621](https://github.com/QwenLM/qwen-code/issues/18621) | **Deny rules bypass in 9 ways (3 comments)** | 权限规则和钩子被 MCP 路径绕过，存在严重安全隐患。 | 安全性严重问题 |
| [#18603](https://github.com/QwenLM/qwen-code/issues/18603) | **CI Runner disk full (3 comments)** | ECS Runner 磁盘 100% 满，容器泄漏导致服务不可用。 | 基础设施稳定性问题 |

---

## 4. 重要 PR 进展 (Top 10)

| PR | 标题 | 内容简述 | 状态 |
| :--- | :--- | :--- | :--- |
| [#18455](https://github.com/QwenLM/qwen-code/pull/18455) | **Harness failover recovery** | 实现了 Broker 故障转移后的 Turn 恢复机制，验证结果后继续执行。 | 已合并 (Highlight) |
| [#18453](https://github.com/QwenLM/qwen-code/pull/18453) | **Restore Action parking** | 修复 Harness 替换时 Action 停车状态丢失的问题。 | 已合并 |
| [#18471](https://github.com/QwenLM/qwen-code/pull/18471) | **SDK Release Failed** | 修复 SDK v0.1.37 的发布流程失败问题。 | 已关闭 |
| [#18592](https://github.com/QwenLM/qwen-code/pull/18592) | **Work pull candidate head-of-line** | 解决工作拉取候选头的阻塞问题、轮询器停滞以及无池启用问题。 | 已合并 (Follow-up) |
| [#18046](https://github.com/QwenLM/qwen-code/pull/18046) | **Fix DingTalk witness** | 修正了桌面版中两个 DingTalk 见证描述的拼写错误。 | 已合并 |
| [#18600](https://github.com/QwenLM/qwen-code/pull/18600) | **Warm external Workspace** | 支持在创建 Harness Session 之前预热现有的外部 Workspace。 | 已关闭 (Ready for Human) |
| [#18524](https://github.com/QwenLM/qwen-code/pull/18524) | **Update Developer Guide** | 更新开发文档，移除手动发布说明，修正依赖安装方式。 | 已关闭 |
| [#16522](https://github.com/QwenLM/qwen-code/pull/16522) | **Skip memory extraction** | 优化内存提取逻辑，当所有写入工具被拒绝时直接跳过提取。 | 进行中 |
| [#16674](https://github.com/QwenLM/qwen-code/pull/16674) | **Copy .worktreeinclude** | 新增 `.worktreeinclude` 支持，将特定路径同步到所有 Git Worktree。 | 进行中 |
| [#16661](https://github.com/QwenLM/qwen-code/pull/16661) | **Repair aborted MCP** | 修复中止 MCP 调用导致的连接断开问题，确保资源正确回收。 | 进行中 |

---

## 5. 功能需求趋势
根据 Issue 分析，社区需求主要集中在以下三个方向：
1.  **模型支持与配置完善**：
    *   社区频繁反馈第三方模型（如 Gemini 2.5, Kimi K3）的上下文窗口和输出 Token 限制在配置表中未正确识别，导致功能降级。这表明社区对支持更多开源和私有模型的需求迫切。
2.  **高级交互与权限管理**：
    *   **权限绕过**：发现了 MCP 工具调用可被 9 种方式绕过安全规则，这引发了关于安全审计的强烈关注。
    *   **交互阻塞**：Active Goal 阻塞用户输入以及 Vim 模式下的快捷键冲突，反映了开发者对终端/IDE 集成体验的精细化管理需求。
3.  **资源管理与稳定性**：
    *   关于 Workspace 预热、外部删除死锁以及 CI Runner 磁盘溢出的问题，显示了在复杂分布式环境下的资源调度和持久化挑战。

---

## 6. 开发者关注点
*   **稳定性与 CI**：E2E 测试的反复失败和 Runner 资源耗尽是当前最大的痛点，严重阻碍了开发效率。
*   **Token 估算准确性**：自动压缩导致的 Token 重复计数问题直接影响了对话的连贯性和成本控制。
*   **安全合规**：权限系统的漏洞修复和 MCP 协议的安全加固是当前最敏感的议题。
*   **跨平台兼容性**：Linux 打包依赖（Node 版本冲突）和终端渲染兼容性也是开发者经常反馈的点。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

**DeepSeek‑TUI 社区动态日报**  
**日期：2026‑11‑29**  
（数据来源：GitHub 仓库 *Hmbown/DeepSeek‑TUI*，截至 2026‑11‑29 00:00 UTC）

---

## 1️⃣ 今日速览
- 过去 24 小时内 **暂无新版本发布**，也没有 Issue 活动。  
- 唯一更新的是一条 **PR #7574**，为目录（catalog）新增 Zhipu GLM‑5.4 模型，并修复了中国区路由不可见的缺陷，体现了社区对国产大模型的强烈需求。

---

## 2️⃣ 版本发布
> **（本日无新 Release）**  

---

## 3️⃣ 社区热点 Issues  
> **过去 24 小时内未出现 Issue 更新**，因此暂无热点可报告。  
> 如需关注历史高频 Issue，可自行在 GitHub 的 *Issues* 页面按「Most commented」或「Recently updated」筛选。

---

## 4️⃣ 重要 PR 进展  

| # | 标题 | 类型 | 主要内容 | 影响范围 | 链接 |
|---|------|------|----------|----------|------|
| **7574** | `feat(catalog): add Zhipu GLM‑5.4 and fix the Z.ai China Coding Plan route` | enhancement / area:core | - 将 Zhipu **GLM‑5.4**（支持视觉输入的 Loop Transformer）加入模型目录。<br>- 修复中国区 *Coding Plan* 路由无法获取该模型的两个缺陷。 | ✅ 解决国内用户在 Codewhale 中找不到最新国产模型的问题<br>✅ 为后续国产模型集成奠定统一目录结构 | https://github.com/Hmbown/DeepSeek-TUI/pull/7574 |

*当前仅有上述 PR 在过去 24 小时内有活动，后续如有更多 PR 将及时补充。*

---

## 5️⃣ 功能需求趋势  

| 趋势方向 | 说明 | 背景来源 |
|----------|------|----------|
| **国产大模型支持** | 社区期待在目录中快速看到最新的国内模型（如 Zhipu、Spark、Moonshot 等），并能通过统一的路由访问。 | PR #7574 中明确提出 “add Zhipu GLM‑5.4”。 |
| **多模态输入** | 新模型（GLM‑5.4）引入视觉输入，暗示用户对 **图像+文本** 联合推理的需求上升。 | 同上，模型特性。 |
| **路由/Endpoint 稳定性** | 对中国区 Coding Plan 路由的不可见问题进行修复，表明 **网络/区域路由** 的可靠性是使用痛点。 | PR #7574 中的缺陷修复。 |
| **目录统一与可检索性** | 添加模型后，需要目录搜索、过滤、标签化等功能，以便快速定位目标模型。 | PR 关注 “catalog”。 |
| **IDE/编辑器插件**（潜在） | 虽未在 24 h 内出现 Issue，但历来 DeepSeek‑TUI 的核心用户多为开发者，IDE 集成仍是长期需求。 | 通过观察仓库历史讨论得出（未列入本日报）。 |

---

## 6️⃣ 开发者关注点  

| 痛点 / 高频需求 | 具体表现 | 对策建议 |
|------------------|----------|----------|
| **模型缺失或不可见** | 新模型发布后，目录未及时同步，导致用户在 Codewhale 等平台搜索不到。 | 建立 **模型发布钩子**（Webhook）或 **自动同步脚本**，确保模型元数据实时更新。 |
| **区域路由不通** | 中国区用户访问 *Coding Plan* 接口时返回 404，影响国内部署体验。 | 在路由层加入 **区域探测 + 自动回退** 机制，并在 CI 中加入区域连通性检测。 |
| **多模态支持缺乏** | 视觉输入模型出现后，TUI 前端仍只能展示文本输出。 | 拓展 **TUI 渲染层**，支持图片/ASCII‑art 预览或打开外部浏览器查看。 |
| **目录搜索/过滤不便** | 随着模型数量增长，手动滚动目录耗时。 | 引入 **模糊搜索 + 标签过滤**，并在 UI 中加入快捷键（`/`）呼出搜索框。 |
| **文档/示例不足** | 新模型的调用示例缺失，导致开发者自行摸索。 | 在 `docs/` 目录增加 **模型使用指南**，并在 PR 合并前要求提供最小可运行示例。 |

---

**结语**  
今天的核心动向是 **Zhipu GLM‑5.4** 的加入以及对中国区路由的修复，进一步凸显社区对国产大模型和区域可用性的关注。建议项目维护者在后续迭代中：

1. **强化模型目录的自动化更新**，防止信息滞后。  
2. **完善区域路由监控**，提升国内用户的使用可靠性。  
3. **快速交付多模态展示能力**，配合新模型特性。

如需了解更详细的 PR/Issue 细节，欢迎直接访问对应的 GitHub 链接。祝开发顺利！

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*