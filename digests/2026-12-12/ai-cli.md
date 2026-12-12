# AI CLI 工具社区动态日报 2026-12-12

> 生成时间: 2026-12-12 10:21 UTC | 覆盖工具: 9 个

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

⚠️ Skills 摘要生成失败。

---

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI 社区动态日报
**日期：** 2026-12-12  
**数据来源：** [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)

---

### 1. 今日速览
今日社区活跃度较高，发布了 **v0.75.0-nightly.20261212** 版本，重点修复了流式传输中的错误处理和符号链接识别问题。在 Issues 方面，**子代理恢复机制**和**通用代理卡顿**等核心稳定性问题引发关注，尤其是关于 AST（抽象语法树）感知工具集成的讨论热度上升。此外，安全性和工具管理（如 MCP）相关的修复也在 PR 中密集推进。

---

### 2. 版本发布
**v0.75.0-nightly.20261212.g2ecf9dce4**
*   **修复核心流式传输逻辑**：解决了 `InvalidStream` 和 `hook-terminated` 轮次可能穿透到后续检查的问题。
*   **改进文件识别能力**：现在能够正确识别指向代理 markdown 文件的符号链接。

---

### 3. 社区热点 Issues
1.  **#22323 - Subagent 在 MAX_TURNS 后恢复机制异常**
    *   **重要性**：P1 级 Bug，影响子代理在达到最大轮次后的状态报告，导致错误地将中断标记为成功。
2.  **#21409 - Generalist Agent 永久卡死**
    *   **重要性**：P1 级 Bug，用户反馈通用代理在处理简单任务（如创建文件夹）时经常无限期挂起。
3.  **#19873 - 利用模型的 Bash 原生能力**
    *   **重要性**：P2 级增强建议，探讨如何在不牺牲安全性的前提下，利用 Zero-Dependency OS Sandboxing 发挥模型对 POSIX 工具链的天然亲和力。
4.  **#22745 - AST 感知文件读取与映射**
    *   **重要性**：社区正在评估引入 AST 工具（如 `glyph` 或 `tilth`）来替代传统的文本搜索，旨在减少 Token 消耗并提高代码理解精度。
5.  **#22232 - 浏览器代理会话接管与锁恢复**
    *   **重要性**：P2 级增强，旨在解决 `persistent` 模式下浏览器会话锁定导致的“快速失败”问题，提升自动化体验。
6.  **#22267 - Browser Agent 忽略配置覆盖**
    *   **重要性**：P2 级 Bug，`settings.json` 中的配置（如 `maxTurns`）无法被浏览器代理正确读取和应用。
7.  **#23571 - 模型生成随机位置临时脚本**
    *   **重要性**：P2 级 Bug，模型在受限执行模式下倾向于在随机目录生成大量临时脚本，导致清理困难。
8.  **#24246 - 工具数量超过 128 时的 400 错误**
    *   **重要性**：P2 级 Bug，当可用工具超过 128 个时，CLI 遇到 400 错误，期望系统能更智能地限制工具范围。
9.  **#22741 - 本地子代理后台化支持**
    *   **重要性**：P3 级特性，允许用户将构建、Linting 等非阻塞任务放入后台，以提升 CLI 响应速度。
10. **#30781 - Headless 模式下内存溢出**
    *   **重要性**：新提交，当 `chats` 目录文件过多（如 1 万+）时，Headless 启动会因 JavaScript 堆内存溢出而崩溃。

---

### 4. 重要 PR 进展
1.  **#30780 [CLOSED] - 修复环境变量注入**
    *   将 `GOOGLE_GENAI_API_VERSION` 正确传递到沙箱容器中，修复了相关环境变量缺失的问题。
2.  **#30754 - 修复 FIFO 文件读取阻塞**
    *   在 `read_file` 中使用非阻塞模式打开文件，防止没有写入者的 FIFO 导致整个异步线程池卡死。
3.  **#30777 - 复杂度评分路由配置化**
    *   允许用户通过 `modelConfigs.numericalRouting` 将简单请求路由到 Flash 模型，将复杂任务留给 Pro 模型。
4.  **#30738 - 加强命令安全验证**
    *   实现了严格的 BSD/macOS 和 GNU `base64` 参数验证，防止路径遍历攻击和危险命令执行。
5.  **#30775 [CLOSED] - MCP 工具发现超时限制**
    *   将 MCP RPC 发现超时固定为 30 秒，防止默认的 10 分钟超时阻塞用户交互。
6.  **#30772 - 优化工作区扫描警告**
    *   仅在根目录扫描时报告 `ENOENT` 错误，忽略 transient 子目录（如锁文件）的消失，减少噪音。
7.  **#30773 [CLOSED] - 阻止敏感 GIT 环境变量执行**
    *   在项目 `.env` 和安全检查中拦截执行敏感的 `GIT_*` 环境变量（如 `GIT_SSH`），防止供应链攻击。
8.  **#30771 [CLOSED] - 修复混合模型轮次的识别**
    *   修正了 `isFunctionCall` 逻辑，现在能正确识别包含 `functionCall` 的混合内容轮次。
9.  **#30768 - 压缩服务降级处理**
    *   当上下文压缩或验证失败时，不再直接中断整个对话轮次，而是优雅降级。
10. **#30765 - 修复登出逻辑**
    *   确保 `/auth signout` 命令同时清除本地缓存的 API Key 和 OAuth 凭证。

---

### 5. 功能需求趋势
*   **代码库理解与 Token 优化**：社区高度关注如何利用 AST（抽象语法树）工具来减少 Token 消耗，提升代码搜索和读取的精确度。
*   **子代理管理与性能**：关于子代理的后台化、并行协作以及评估策略的讨论增多，旨在提升多任务处理效率。
*   **安全与隔离增强**：从 Bash 命令的沙箱化执行到敏感环境变量的拦截，安全性是当前开发的重心。
*   **工具生态集成**：MCP (Model Context Protocol) 的超时控制和工具发现机制正在被重点完善。

---

### 6. 开发者关注点
*   **稳定性痛点**：通用代理卡死、子代理恢复状态错误是开发者反馈最集中的两类 P1 级问题。
*   **配置管理**：`settings.json` 配置被忽略的问题频繁出现，说明配置系统的健壮性仍需加强。
*   **Headless 运维**：在大量运行场景下，内存管理和会话清理成为了新的瓶颈。
*   **模型路由策略**：开发者期望更细粒度的模型路由控制，以平衡成本和性能。

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI 社区动态日报
**日期**: 2026-12-12  
**分析师**: AI 技术分析师

---

## 1. 今日速览

GitHub Copilot CLI 今日发布 v1.0.126 系列版本，重点修复了沙盒环境下的配置隔离问题、MCP OAuth 连接失败提示以及会话恢复能力。与此同时，社区活跃度持续走高，围绕 **Docker/容器化会话管理**、**MCP 认证优化** 以及 **沙盒安全机制** 的讨论热度显著上升，反映出开发者在企业级部署和多环境协作场景下的深度需求。

---

## 2. 版本发布

### **v1.0.126-2** (2026-12-12)
- **修复**：在禁用 `--yolo` 时，确保即使发生受管设置刷新失败，自动工具批准机制依然保持。
- **修复**：在重放带有长参数名的工具搜索时，修复对话压缩失败的问题。
- **修复**：在粘贴文件路径后立即按退格键时，修复输入行为异常。

### **v1.0.126-1** (2026-12-12)
- **修复**：在添加远程 MCP 服务器时，显示服务器提供的连接失败解释。
- **修复**：减少从睡眠或短暂网络中断恢复后的下一个提示延迟。
- **修复**：从大型市场安装或更新插件不再导致安装中断。

### **v1.0.126-0** (2026-12-12)
- **改进**：沙盒错误现在解释如何从被拒绝路径中恢复未设置或空变量，并展示如何在编辑被拒绝路径时转义字面量 `$` 为 `$$`。
- **改进**：沙盒 Shell 现在在所有平台上始终隔离 `GH_CONFIG_DIR`（修复了 Windows 上使用 `sandbox.au` 时的 `gh --version` 问题）。

---

## 3. 社区热点 Issues

1. **[OPEN] Docker/容器化会话状态持久化** (#3021)
   - **摘要**：在 Docker 或 CI 环境中，`~/.copilot/session-state/` 是临时的，导致 `/session restore` 失效。
   - **重要性**：直接阻碍 CI/CD 流水线中 Copilot CLI 的自动化使用，是容器化部署的核心痛点。

2. **[OPEN] Windows 平台 tgrep 进程管理异常** (#5734)
   - **摘要**：启用 tgrep 时，CLI 每分钟 spawns/exits 约 30 个进程，导致 CreateProcessW 竞争 OS push lock，阻塞 3-5s。
   - **重要性**：影响 Windows 开发者的日常体验，高并发场景下性能瓶颈明显。

3. **[OPEN] Entra Broker MCP 登录状态无法复用** (#5743)
   - **摘要**：MCP 服务器的 Entra 登录在会话间不持久化，导致后续 `copilot -p` 失败。
   - **重要性**：MCP 生态扩展的关键阻碍，影响用户在多会话场景下的无感认证体验。

4. **[CLOSED] MCP OAuth Token 缓存键重复问题** (#4695)
   - **摘要**：HTTP 类型 MCP 服务器的 Token 缓存键计算不稳定，导致重复认证。
   - **重要性**：已修复，解决了通用 HTTP MCP 服务的认证疲劳问题。

5. **[OPEN] 沙盒环境配置隔离问题** (#5750)
   - **摘要**：在长会话中，周期性的受管设置刷新与子会话产生竞态条件，错误地将策略失败状态锁死。
   - **重要性**：涉及企业级策略管理，影响多代理协作的稳定性。

6. **[CLOSED] 无策略配置下的政策刷新失败** (#5752)
   - **摘要**：当服务器返回 404（无策略）时，CLI 仍错误地将其视为失败并暂停队列。
   - **重要性**：已修复，解决了空策略场景下的误报问题。

7. **[OPEN] Custom BYOK 模型提供者被忽略** (#5371)
   - **摘要**：通过环境变量配置的自定义模型提供者在 `--host-environment` 和 `--server` 模式下不生效。
   - **重要性**：限制了自定义模型（BYOK）在企业或私有化部署中的灵活性。

8. **[OPEN] 收录推理摘要缺失** (#5742)
   - **摘要**：在 Windows 上，交互式时间轴中缺失推理摘要的显示。
   - **重要性**：影响开发者对 AI 思维过程的透明度和信任度。

9. **[OPEN] HTTP 422 安全误报** (#5747)
   - **摘要**：普通编码过程中反复触发 "422 Cybersecurity risk" 误报，打断开发流。
   - **重要性**：安全误报严重影响生产力，社区反馈强烈。

10. **[OPEN] /compact 提示缓存丢失** (#5751)
    - **摘要**：`/compact` 命令改变了系统提示词和 `tool_choice`，导致无法复用缓存，产生额外费用。
    - **重要性**：影响成本控制和对话上下文管理的效率。

---

## 4. 重要 PR 进展

1. **[OPEN] fix(install): preserve existing binary when installation fails** (#5684)
   - **内容**：在安装失败时，将二进制文件替换操作改为先暂存到临时目录，确保替换前原文件是完整可用的。
   - **意义**：防止因网络或解压中断导致 CLI 二进制文件损坏，提升安装过程的健壮性。

---

## 5. 功能需求趋势

- **容器化与 CI/CD 支持**：#3021 的高热度表明开发者迫切需要支持 Docker 和 DevContainers 的会话持久化方案。
- **MCP 认证与权限优化**：OAuth Token 复用、Entra 登录持久化以及权限模式自动失效问题持续引发讨论，显示 MCP 生态的成熟度依赖认证体验。
- **性能与资源管理**：Windows 平台的进程管理问题 (#5734) 和缓存效率问题 (#5751) 反映了对高并发和资源开销的关注。
- **企业级策略一致性**：受管设置刷新、组织自定义指令加载 (#5745) 以及沙盒隔离 (#5750) 显示企业用户对策略管理和合规性的高要求。

---

## 6. 开发者关注点

- **环境兼容性**：Windows 下的性能瓶颈和 macOS 下的会话调度问题需要优先解决。
- **模型与成本控制**：BYOK 配置的全面支持、缓存复用以及 422 安全误报的过滤是高频痛点。
- **多环境协作**：远程会话中的文件附件支持 (#5117) 和跨会话状态保持是提升远程开发体验的关键。
- **安全与隔离**：沙盒环境的变量转义、配置隔离以及共享内存访问控制 (#5739) 是企业安全部署的基石。

---

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode 社区动态日报
**日期**: 2026-12-12  
**来源**: [anomalyco/opencode](https://github.com/anomalyco/opencode)

---

## 1. 今日速览
OpenCode 社区今日迎来重磅更新，发布了基于 Rust 的新终端客户端 `opencode-native` (Preview 6)，并升级了 `process-daemon` 到 v0.6.1。同时，针对 Windows 平台控制台窗口闪烁、会话数据持久化及移动端网络接口获取失败等高频痛点进行了修复。开发者在 Issue 中持续关注会话管理、桌面端交互体验及插件兼容性等核心功能的改进。

---

## 2. 版本发布

### **process-daemon v0.6.1**
- **发布内容**: 更新 `opencode-pty` 至 0.6.1 (Protocol 9)。
- **详情**: 发布到 npm 包 `@opencode/pty@0.6.1`，用于提升进程管理和伪终端协议的稳定性。

### **opencode-native 0.1.0-preview.6**
- **发布内容**: 发布 Rust 编写的新终端客户端预览版。
- **详情**: 这是一个全新的终端客户端，外观和行为与现有的 TUI 客户端一致，并复用同一服务器。目前已在 Linux x64 上运行测试，支持 macOS、Windows 和 Linux arm64 平台。
- **注意**: 此为预览版本，部分功能可能尚未完全稳定。

---

## 3. 社区热点 Issues

1.  **[OPEN] Windows: every spawned console process flashes a black window**
    - **热度**: 28 评论, 15 👍
    - **重要性**: 高频 Bug，影响 Windows 用户体验。
    - **描述**: 在 Windows 上，每次启动控制台进程都会分配一个可见的黑色控制台窗口，导致 `git.exe` 每秒闪烁一次。原因是启动时未传递 `CREATE_NO_WINDOW` 标志。

2.  **[CLOSED] [FEATURE]: Add ability to delete projects in OpenCode Desktop**
    - **热度**: 24 评论, 29 👍
    - **重要性**: 功能缺失，影响桌面应用管理。
    - **描述**: 用户反馈桌面应用目前无法删除项目，只能创建、列出和更新，建议增加删除功能。

3.  **[OPEN] [bug, core, 2.0] V2: preserve permission and question waits across server restart**
    - **热度**: 12 评论, 2 👍
    - **重要性**: 核心稳定性问题。
    - **描述**: V2 版本中的权限请求和问题表单是进程本地的，服务器重启会丢失请求和挂起的继续执行，导致会话中断。

4.  **[OPEN] [reproduced] TUI: "Copied to clipboard" toast shown even when nothing was copied**
    - **热度**: 10 评论, 1 👍
    - **重要性**: 交互逻辑错误。
    - **描述**: 即使没有成功复制内容，TUI 也会显示“已复制到剪贴板”的提示，这通常是因为 OSC 52 协议被错误地判定为成功。

5.  **[OPEN] [reproduced] server: shell tool output containing NUL bytes bricks the session**
    - **热度**: 8 评论, 0 👍
    - **重要性**: 输入验证与异常处理。
    - **描述**: 服务器在处理包含空字节 (NUL) 的 shell 工具输出时会报错 "Invalid request parameters"，导致整个会话卡死。

6.  **[OPEN] [reproduced] Failed to drain Session: one malformed tool result wedges the whole session**
    - **热度**: 8 评论, 0 👍
    - **重要性**: 会话恢复机制缺陷。
    - **描述**: 一个格式错误的工具结果会导致整个会话“卡死”，无法处理后续提示，需要手动重置。

7.  **[OPEN] [reproduced] tui: attached image hangs session in "thinking" forever**
    - **热度**: 2 评论, 0 👍
    - **重要性**: 多模态交互 Bug。
    - **描述**: 使用特定模型 (nvidia/z-ai/glm-5.3-flash) 发送带图片的消息时，会话会无限期卡在“思考”状态。

8.  **[OPEN] [FEATURE]: transcript outline and jump to the start of any message in long sessions**
    - **热度**: 4 评论, 0 👍
    - **重要性**: 长会话导航需求。
    - **描述**: 在长会话中，用户希望有一个大纲视图或快速跳转功能，以便快速定位到特定消息，而不是通过翻页手动扫描。

9.  **[OPEN] [type/feature, area/tui, version/v2, platform/windows] [FEATURE]: transcript outline and jump to the start of any message**
    - **热度**: 4 评论, 0 👍
    - **重要性**: 用户体验优化。
    - **描述**: 同上，针对长会话管理的功能增强。

10. **[OPEN] [type/feature, area/desktop, version/v2, platform/macos] [FEATURE]: Desktop: copy-on-select like the TUI**
    - **热度**: 2 评论, 0 👍
    - **重要性**: 桌面端与 TUI 体验一致性。
    - **描述**: 桌面应用目前的文本选择不会自动复制到剪贴板，而 TUI 支持。用户希望桌面端也能实现“选中即复制”的功能。

---

## 4. 重要 PR 进展

1.  **[CLOSED] feat(gui-plugins): improve large markdown file preview and line-link navigation**
    - **内容**: 优化大 Markdown 文件的预览效果和行内链接导航能力。
    - **链接**: [#70362](https://github.com/anomalyco/opencode/pull/70362)

2.  **[OPEN] fix(core): settle tool calls whose result metadata contains undefined**
    - **内容**: 修复工具调用结果元数据中包含 `undefined` 字段导致的异常，规范化插件元数据发布。
    - **链接**: [#70267](https://github.com/anomalyco/opencode/pull/70267)

3.  **[CLOSED] fix(server): fall back to loopback when network interface enumeration fails**
    - **内容**: 修复服务器在获取网络接口失败时的回退机制，解决 Android/Termux 环境下的 500 错误。
    - **链接**: [#69965](https://github.com/anomalyco/opencode/pull/69965)

4.  **[CLOSED] fix(app): keep the customized sidebar's scroll position when closing a tab**
    - **内容**: 修复自定义侧边栏关闭标签页时滚动条重置到顶部的 Bug。
    - **链接**: [#69924](https://github.com/anomalyco/opencode/pull/69924)

5.  **[CLOSED] fix(app): show the environment hint only for env-connected providers**
    - **内容**: 修复设置面板中环境变量提示显示错误的问题，确保仅对通过环境变量连接的 Provider 显示。
    - **链接**: [#69952](https://github.com/anomalyco/opencode/pull/69952)

6.  **[CLOSED] test(app): wait for documents and panel focus in flaky review e2e tests**
    - **内容**: 修复端到端测试中的不稳定问题，增加等待文档加载和面板聚焦的逻辑。
    - **链接**: [#70329](https://github.com/anomalyco/opencode/pull/70329)

7.  **[OPEN] feat(core): support external ACP agents as turn backends, starting with Antigravity**
    - **内容**: 新增对外部 ACP (Agent Communication Protocol) 代理的支持，使其可以作为会话的后端处理引擎。
    - **链接**: [#68406](https://github.com/anomalyco/opencode/pull/68406)

8.  **[OPEN] fix(core): write new PowerShell scripts with a UTF-8 BOM**
    - **内容**: 修复 PowerShell 脚本在写入非 ASCII 字符时乱码的问题，确保脚本以 UTF-8 BOM 格式保存。
    - **链接**: [#69027](https://github.com/anomalyco/opencode/pull/69027)

9.  **[CLOSED] docs(console): deprecate Seaglass Alpha Free**
    - **内容**: 从控制台模型列表中移除已弃用的 Seaglass Alpha Free 模型。
    - **链接**: [#70368](https://github.com/anomalyco/opencode/pull/70368)

10. **[OPEN] docs(ecosystem): add PocketClaw to ecosystem projects**
    - **内容**: 在生态系统项目文档中新增 PocketClaw，这是一个连接 OpenCode Go 订阅的 iPhone/Mac 应用。
    - **链接**: [#70370](https://github.com/anomalyco/opencode/pull/70370)

---

## 5. 功能需求趋势

1.  **会话管理与持久化**:
    - 社区高度关注如何在服务器重启后保留会话状态（权限请求、问题表单、上下文），这是 V2 版本稳定性的关键。

2.  **长会话交互体验**:
    - **需求**: 长会话的导航和概览功能。用户希望在长对话中快速跳转或查看大纲，而不仅仅是无尽的滚动。

3.  **桌面端与 TUI 体验统一**:
    - **需求**: 桌面应用的文本选择交互（Copy-on-select）与 TUI 保持一致，以及侧边栏滚动位置的保持。

4.  **多模态与模型兼容性**:
    - **需求**: 提升对复杂模型（如带图片输入）的支持，以及修复特定模型（如 vLLM, Gemini）的特定 API 兼容性问题。

5.  **网络与平台兼容性**:
    - **需求**: 解决 Android/Linux 等非标准环境下的网络接口获取失败问题。

---

## 6. 开发者关注点

1.  **稳定性与异常恢复**:
    - 开发者最痛恨的是“卡死”会话。任何导致会话无法继续的错误（如 NUL 字节、格式错误的工具结果）都会导致严重的工作流中断。

2.  **配置持久化**:
    - `process-daemon` 的更新和 ACP 代理支持表明，后端服务的健壮性和扩展性是开发者关注的重点。

3.  **测试与 CI**:
    - 多个 PR 专注于修复 E2E 测试和 CI 构建中的不稳定问题（如 Windows 上的 CRLF 换行符问题），反映出项目在自动化测试覆盖和跨平台构建上的持续优化。

4.  **插件生态**:
    - 社区对插件接口的完善（如导出 Session Context 类型）表现出浓厚兴趣，这有助于开发者构建更复杂的集成工具。

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code 社区动态日报
**日期**: 2026-12-12
**来源**: github.com/QwenLM/qwen-code

---

## 1. 今日速览
Qwen Code 今日发布了 **v0.29.10** 版本，重点优化了 Web Shell 的 PR 列表展示和 Managed Agent 的 Action Parking 功能。同时，社区活跃度较高，主要集中在 CI 流水线稳定性（如 Managed Agent gate 失败）、Session 管理（会话移交、挂起机制）以及 Web Shell 的移动端适配和性能优化上。

---

## 2. 版本发布
### **v0.29.10** (2026-12-12)
*   **Web Shell 改进**: 现在按活跃 PR 优先排序，并在摘要徽章中突出显示最新的活跃 PR。
*   **Managed Agent**: 完成了 Action Parking §7 的上线，并修复了相关的测试队列问题 (`test(managed-agent): queue a message before checking the claim's Turn plan`)。
*   **SDK 更新**: TypeScript SDK (v0.1.51) 和 CLI 版本 (v0.29.10) 已捆绑发布。

---

## 3. 社区热点 Issues (Top 10)

| # | 标题 | 类型 | 状态 | 关键点 |
|---|------|------|------|--------|
| **#14724** | **Main CI failed: Managed Agent gate — no test identified** | Bug | 🔴 Open | **高危**。CI 持续失败，评论数高达 692，是当前最紧急的问题，影响主分支构建。 |
| **#18258** | **Main CI failed: HostedMonitorRunFaultGatesIT** | Bug | 🟡 Closed | 之前关闭，但再次出现 256 条评论的失败记录，涉及 MySQL 8.4 环境下的进程崩溃测试。 |
| **#14796** | **Main CI failed: Qwen Code CI — no test identified** | Bug | 🔴 Open | CI 在测试结果报告前即失败，显示依赖安装步骤在 macOS/Node 22.x 上出现问题。 |
| **#15712** | **E2E Tests failed** | Bug | 🟡 Closed | TUI 前端测试失败，涉及 PTY 字节和 composer 草稿的输入所有者问题。 |
| **#20106** | **Qwen Code CI failed** | Bug | 🔴 Open | 测试涉及 `extension-command approval waits in tool.blocked_on_user`。 |
| **#17383** | **Managed Runtime Broker: session stuck in RECOVERY_BLOCKED** | Bug | 🔴 Open | Managed Agent 在会话创建超时时进入恢复阻塞状态，缺乏用户恢复路径。 |
| **#20115** | **One oversized image makes the 400-media retry drop every image** | Bug | 🔴 Open | **视觉模型支持**。单张大图导致所有图片被丢弃，报错为“模型不支持图像输入”。 |
| **#13617** | **Session handover command: transfer a bound Session's recorded owner** | Feature | 🔴 Open | **核心架构**。追踪会话所有者在不同 Actor 之间的转移功能，属于 P2 优先级。 |
| **#19476** | **tracking(serve): move qwen serve into its own package** | Refactor | 🔴 Open | **代码重构**。将 `qwen serve` 从 CLI 包剥离，提升代码解耦度。 |
| **#18408** | **Nightly CodeQL scan did not finish** | Bug | 🔴 Open | 每日安全扫描未完成，导致安全标签页未更新。 |

---

## 4. 重要 PR 进展 (Top 10)

| # | 标题 | 作者 | 类型 | 摘要 |
|---|------|------|------|------|
| **#20113** | **refactor(serve): move live-session-source to the serve package** | qqqys | Refactor | 将区分会话来源的模块移动到 serve 包，保持向后兼容。 |
| **#20053** | **perf(managed-agent): insert a journal commit's resource refs in one statement** | doudouOUC | Performance | **性能优化**。将原本逐条插入资源引用改为单条多行语句，提升写入效率。 |
| **#20047** | **perf(managed-agent): answer empty user-message claims without a transaction** | doudouOUC | Performance | **性能优化**。对空消息使用无锁读取替代事务，减少控制平面开销。 |
| **#20100** | **feat(serve): raise the default per-workspace session cap to 128** | wenshao | Feature | 提升单工作区并发会话限制从 32 到 128，增强高并发支持。 |
| **#19964** | **feat(daemon): hooks management API, hot-reload broadcast** | wenshao | Feature | Web Shell 现在支持钩子管理的 UI 和热重载广播，增强开发者体验。 |
| **#20095** | **feat(web-shell): show PR watch status in session badges** | wenshao | Feature | 在 Web Shell 会话徽章中显示 PR 监听状态，增强代码审查可见性。 |
| **#20118** | **fix(core): release the invocation superseded by a PermissionRequest replacement** | four1er | Fix | **修复内存泄漏/资源管理**。修复权限请求 Hook 替换输入时未释放旧 Invocation 的问题。 |
| **#20123** | **fix(sdk): preserve surrogate pairs at transcript text limits** | Barzabel | Fix | **多语言/UTF-8**。修复转录文本在截断时破坏 Emoji (Surrogate Pair) 的问题。 |
| **#20067** | **feat(managed-agent): add RocketMQ EventTransport client config** | doudouOUC | Feature | 为 Managed Agent 添加 RocketMQ 事件传输配置，支持 Kubernetes 部署。 |
| **#20107** | **test(web-shell): isolate mobile emoji caret checks** | wenshao | Test | 修复移动端 Emoji 光标定位与斜杠编辑冲突的问题。 |

---

## 5. 功能需求趋势

1.  **会话管理与生命周期**
    *   **热点**: 社区高度关注 Session 的所有权转移、挂起机制以及会话恢复路径 (#13617, #17383)。
    *   **趋势**: 从单纯的会话创建转向更复杂的分布式会话管理（Actor 间移交、恢复阻塞状态）。

2.  **性能与稳定性**
    *   **热点**: Managed Agent 的资源引用插入性能 (#20053)、空消息 claim 的无锁读取 (#20047)。
    *   **趋势**: 重点关注数据库事务开销和资源管理的优化，以支持更高并发。

3.  **IDE 与 Web Shell 体验**
    *   **热点**: Web Shell 的移动端适配 (#12130)、PR 监听状态展示 (#20095)、Hook 管理 UI (#19964)。
    *   **趋势**: 工具正在从桌面端向移动端延伸，并强化代码审查集成功能。

4.  **模型与多模态支持**
    *   **热点**: 修复大图导致所有图像输入失败的问题 (#20115)。
    *   **趋势**: 持续完善多模态（视觉）输入的容错处理能力。

---

## 6. 开发者关注点

*   **CI 流水线稳定性**: 多个 Issue 标记为 `[autofix/skip]` 或 `[autofix/in-progress]`，说明开发者正在积极尝试自动修复 CI 失败，但核心的 Managed Agent Gate 仍需人工介入。
*   **代码重构与解耦**: `qwen serve` 拆包 (#19476) 和模块移动 (#20113) 表明项目正在经历架构层面的调整，以减少循环依赖。
*   **Hook 系统完善**: Hooks 相关的 Bug 和新功能（持久化、热重载）更新频繁，显示 Hook 机制是开发者定制化工作流的核心。
*   **多语言支持**: 针对 Python SDK (#18889) 和跨语言会话支持（Surrogate Pair 修复）的讨论，显示出对国际化支持的关注。

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

**DeepSeek TUI 社区动态日报（2026‑12‑12）**  

---

## 1️⃣ 今日速览
- **两大关键 Bug 仍未关闭**：`prune_context` 工具不可调度（#7770）以及会话 JSON 在“save skipped”后永久停滞（#7769），均已标记 *awaiting‑release*，社区讨论热度最高。  
- **安全审计告警**：自动安全扫描因缺失 `GITHUB_CODEWHALE_SECURITY_PAT` 而无法读取 GitHub 警报（#7787），提醒维护者尽快补齐凭证。  
- **PR 活动密集**：24 条 PR 在过去 24 小时内有更新，重点集中在工具行为修正、配置完善以及跨平台兼容性提升。

> **没有新发布版本**（最近一次发布仍为 v0.10.5，已在 PR #7751 中记录）。

---

## 2️⃣ 版本发布  
*（本日无新 Release）*  

---

## 3️⃣ 社区热点 Issues（全部 3 条，已按关注度排序）  

| 编号 | 标题 & 链接 | 关键点 | 社区响应 |
|------|------------|--------|----------|
| **#7770** | **bug(tools): `prune_context` 可被发现却不可调度**  <br>【<https://github.com/codewhale-hq/Codewhale/issues/7770>】 | `prune_context` 在工具目录中出现，但调用时总报 “Tool not available”。导致模型在需要裁剪上下文时卡死。 | 作者 *thejayjetson* 发起，已有 2 条评论，期待在下一个 minor 里修复；被标记 *agent‑ready → awaiting‑release*。 |
| **#7769** | **bug(tui): 会话 JSON 在 “save skipped” 后永久不前进**  <br>【<https://github.com/codewhale-hq/Codewhale/issues/7769>】 | 长会话中 `terminal session save skipped; checkpoint retained` 频繁触发，导致 JSON 进度停滞，虽检查点仍保存但后续增量丢失。 | 同样由 *thejayjetson* 提出，2 条评论，影响交互式会话持久化，已列入下轮发布的紧急修复。 |
| **#7787** | **security sweep 2026‑12‑12**  <br>【<https://github.com/codewhale-hq/Codewhale/issues/7787>】 | Nightly 安全扫描无法读取 GitHub 安全警报，因缺少 `GITHUB_CODEWHALE_SECURITY_PAT` 并且默认凭证权限不足。 | 由自动化 bot *devin‑ai‑integration* 创建，暂无人工评论，属于运维类需求，建议立即补齐 PAT 并授予 `security_events` 权限。 |

> **备注**：仓库在最近 24 h 仅有上述 3 条 Issue，已全部列出。若后续出现新 Issue，请关注 Issues 列表的动态更新。

---

## 4️⃣ 重要 PR 进展（挑选 10 条最具影响力的 PR）  

| 编号 | 标题 & 链接 | 主要改动 |
|------|------------|----------|
| **#7776** | **fix(config): 移除不存在的 `api.deepseeki.com` 兼容主机**  <br>【<https://github.com/codewhale-hq/Codewhale/pull/7776>】 | 删除对已停用域名的特殊处理，简化配置、避免误导。 |
| **#7775** | **fix(config): 在 WHATWG 边界结束 base‑URL authority**  <br>【<https://github.com/codewhale-hq/Codewhale/pull/7775>】 | 修正 URL 解析在 `?`、`#` 前错误截断的问题，提高 HTTP 请求的可靠性。 |
| **#7778** | **fix(tools): 停止在工具输出中引用已废弃的 File 工具**  <br>【<https://github.com/codewhale-hq/Codewhale/pull/7778>】 | 移除模型提示中对已下线 `File` 工具的引用，防止误调用。 |
| **#7779** | **fix(tools): 在工具描述中公开交付与列举配额**  <br>【<https://github.com/codewhale-hq/Codewhale/pull/7779>】 | 在 `read_media` 等工具文档中加入 5 MiB 传输上限和 256 KiB 交付预算提示，提升模型决策透明度。 |
| **#7780** | **fix(tools): 按原因拆分 shell cwd 拒绝建议**  <br>【<https://github.com/codewhale-hq/Codewhale/pull/7780>】 | 针对不存在的工作目录与权限受限的两种情形给出精准错误提示，改善用户调试体验。 |
| **#7781** | **fix(tools): 让终端会话指引与实际协议保持一致**  <br>【<https://github.com/codewhale-hq/Codewhale/pull/7781>】 | 同步文档与实现，防止模型因错误指令卡住会话。 |
| **#7782** | **fix(config): Windows 上对私有目录的瞬时拒绝进行重试**  <br>【<https://github.com/codewhale-hq/Codewhale/pull/7782>】 | 增加对 Windows 权限波动的容错，提升跨平台可靠性。 |
| **#7783** | **feat(engine): 将路由输出预算暴露给宿主**  <br>【<https://github.com/codewhale-hq/Codewhale/pull/7783>】 | 让嵌入式宿主能够获取并匹配路由的 `max_tokens` 上限，避免 token 漏洞。 |
| **#7784** | **feat(engine): 为宿主句柄加入回合级别的取消功能**  <br>【<https://github.com/codewhale-hq/Codewhale/pull/7784>】 | 新增 `cancel_turn` 接口，支持在多回合交互中即时中止子任务。 |
| **#7785** | **fix(session): 在验证目标前不提前创建导出目录**  <br>【<https://github.com/codewhale-hq/Codewhale/pull/7785>】 | 防止导出失败时残留空目录，保持会话存储的整洁。 |

> 以上 PR 均已在 **过去 24 h** 有更新（创建或最新提交），其中 **#7776、#7775、#7778、#7780、#7781、#7782** 已合并并在主分支生效；其余多为 **OPEN**，正等待审查或 CI 通过。

---

## 5️⃣ 功能需求趋势  

从当前 Issues（仅 3 条）以及大量 PR 的改动方向，可以提炼出以下社区关注的关键需求：

| 趋势 | 具体表现 |
|------|----------|
| **工具可用性与错误信息透明化** | `prune_context` 不可调用（#7770）以及多条 PR（#7778、#7779、#7781）聚焦于工具文档、错误提示与配额公开。 |
| **会话持久化与可靠性** | 会话 JSON 卡死（#7769）与会话导出目录创建（#7785）显示对长期交互和数据导出的可靠性需求。 |
| **跨平台兼容性** | Windows 权限重试（#7782）以及 URL 解析细节（#7775）体现对多系统一致行为的关注。 |
| **安全与运维** | 自动安全扫描凭证缺失（#7787）突显对 CI/CD 安全机制的需求。 |
| **可配置性 & 路由灵活性** | PR #7776、#7777、#7776（literal_auto）等展示对配置细粒度控制的需求。 |

---

## 6️⃣ 开发者关注点（痛点 & 高频需求）  

1. **工具调用失败缺乏可操作建议**  
   - `prune_context` 与 `File` 等工具在 UI/文档中仍出现，但实际不可用，导致模型循环错误。需要统一工具注册、发现与执行链路。  

2. **会话状态同步不完整**  
   - “save skipped” 导致 JSON 停滞，影响后续增量保存；会话导出前的目录创建导致脏数据。开发者希望会话持久化具备原子性和回滚机制。  

3. **错误信息与配额不透明**  
   - 多个 PR 说明当前工具提示未披露传输/交付配额，模型可能因预算超限而被迫重试。需求是把配额信息直接写入工具描述。  

4. **跨平台文件系统/路径权限问题**  
   - Windows 下目录打开被瞬时拒绝，需要自动重试；URL 解析在不同平台的细节差异导致请求错误。开发者期待统一的底层抽象层。  

5. **安全凭证管理不完善**  
   - 自动安全审计因缺失 PAT 而失效，提示项目在 CI 期间的凭证管理仍有缺口。  

6. **宿主（embedding）交互控制不足**  
   - 新增的 “turn‑bound cancellation” 与 “route output budget” 需求表明，嵌入式使用者希望对多回合会话拥有更细粒度的控制与监控。  

> **建议**：优先在下一个 minor 版本中解决 `prune_context` 与会话 JSON 卡死两大阻断性 Bug；同步更新工具文档以公开配额；并在 CI 中补齐安全 PAT，防止审计失效。  

---  

*本日报由 DeepSeek‑TUI 社区数据自动生成，供技术研发与产品策划参考。*  

</details>

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*