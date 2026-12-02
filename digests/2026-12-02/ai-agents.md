# OpenClaw 生态日报 2026-12-02

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-02 15:51 UTC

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



---

## 同赛道项目详细报告

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

**NanoBot 项目日报 – 2026‑12‑02**  
（基于 GitHub 统计：Issues 10 条 / PR 50 条，合并/关闭 44 条，新增版本 0）

---

## 1. 今日速览  
- 项目活跃度保持在 **高** 水平，过去 24 h 中共计 **60 条** 交互（Issues + PR），其中 **44 条** 已合并或关闭，显示维护者的快速响应。  
- **核心代码** 主要聚焦在 WebUI 稳定性、模型提供商兼容性以及内部性能优化；仅有 **3 条新 Issue**（均为功能/增强），表明当前用户大多在使用已有功能。  
- 没有新的 Release，意味着本轮改动仍在 **预发布/内部验证** 阶段，团队正通过 PR 迭代提升可用性。

---

## 2. 版本发布  
> **（本日无正式 Release）**  
> - 所有合并的改动将在下一个 **v0.4.3**（预计 2026‑12‑10）中统一发布，届时会提供 **兼容性迁移指南**（主要涉及 Bedrock Claude 参数变更、WebUI 交互布局调整）。

---

## 3. 项目进展（重要合并/关闭的 PR）  

| PR 编号 | 标题 | 类型 / 影响范围 | 关键改动 | 合并状态 |
|--------|------|----------------|----------|----------|
| **#6921** | fix(webui): keep Mac titlebar actions clickable | WebUI（macOS） | 解决标题栏按钮在全屏窗口失效的交互 bug，恢复原生拖拽与点击功能。 | **打开**（待审） |
| **#6926** | fix(memory): retry failed session compaction on the next user message | 内存/会话管理 | 当压缩摘要失败时保留上一次可用的检查点，并在下条用户消息时自动重试，防止会话丢失。 | **打开**（待审） |
| **#6920** | feat(webui): polish mobile chat layout, composer, topbar, and bottom sheets | WebUI（移动端） | 重新设计移动端聊天视图、输入框、顶部栏及底部抽屉，实现单行 Composer、紧凑元信息条、统一图标风格。 | 已关闭 / 已合并 |
| **#6919** | perf(gateway): release the idle tokenizer and defer interactive CLI imports | 性能/CLI | 延迟加载交互式编辑器，仅在需要时构建本地 tokenizer，显著降低启动时 CPU/内存占用。 | 已关闭 / 已合并 |
| **#6913** | fix(bedrock): send supported sampling and reasoning settings for Claude | Provider（Bedrock） | 去除对已废弃 `temperature` 参数的强制发送，恢复 Claude Opus 4.8 与 Claude 5 系列模型的正常调用。 | 已关闭 / 已合并 |
| **#6904** | fix(bedrock): cache repeated prompt prefixes for supported Claude models | Provider（Bedrock） | 为 Claude 系列引入系统提示、工具边界等缓存点，避免重复计费并提升推理速度。 | 已关闭 / 已合并 |
| **#6884** | fix(providers): retain the history cache marker after a text‑less tool call | Provider（Claude/Tool） | 在工具调用不产生文本时仍保留缓存断点，防止后续请求丢失缓存信息。 | 已关闭 / 已合并 |
| **#6882** | fix(telegram): normalize message IDs before creating tasks | Channel（Telegram） | 将 Telegram 返回的整数消息 ID 统一转为字符串再存储，解决跨重启任务恢复的错误。 | 已关闭 / 已合并 |
| **#6883** | fix(session): route idle compaction notices to the forked topic | 会话/任务分叉 | 修复分叉会话在首次消息前收到的压缩通知仍指向原话题的问题。 | 已关闭 / 已合并 |
| **#6890** | feat(webui): redesign active conversations panel with workspace context | WebUI | 为活动会话面板加入工作区上下文与图标状态，提升多项目管理可视化。 | 已关闭 / 已合并 |
| **#6870** | fix(webui): align loading skeletons with the current workspace | WebUI | 调整加载占位 UI 与工作区宽度对齐，消除视觉抖动。 | 已关闭 / 已合并 |
| **#6869** | perf(webui): preload the chat view on session navigation intent | WebUI | 预加载聊天视图资源，使会话切换几乎无感。 | 已关闭 / 已合并 |
| **#6867** | refactor(webui): remove unused session UI after the sidebar replacement | WebUI | 清理已废弃的侧边栏会话 UI，降低维护成本。 | 已关闭 / 已合并 |
| **#6915** | refactor(tools): retire edit_file in favor of apply_patch | 工具 | 将 `edit_file` 接口淘汰，统一使用 `apply_patch`，简化文件编辑路径。 | 已关闭 / 已合并 |

> **整体评估**：本轮 PR 主要围绕 **WebUI 体验提升**（移动端、Mac 标题栏、加载性能）和 **Provider 兼容性**（Claude Bedrock 参数、缓存机制）展开，兼顾 **内存/会话稳健性**（压缩重试）与 **代码整洁**（废弃功能移除）。已合并的改动直接提升了用户交互流畅度和成本可控性。

---

## 4. 社区热点（评论/关注度最高）  

| 编号 | 类型 | 标题 | 评论数 | 关键诉求 |
|------|------|------|--------|----------|
| **#6805** | Issue (OPEN) | Vision: some inbound images fail silently → provider 502 → silent retry without images | **5** | 用户在 WebUI 上传大尺寸 iPhone 照片时，后端返回 502 并导致图片被静默丢弃，期待自动重试或错误提示。 |
| **#6833** | Issue (OPEN) | Provide toggles, format selection, and caching for inline image processing | **3** | 需求对 **inline image** 的处理提供开关、格式选择以及跨轮次缓存，以降低 CPU 与网络开销。 |
| **#6925** | Issue (OPEN) | Local GPU Detection and Usage | **0**（新建） | 想让 NanoBot 能自动检测本地 GPU 并在支持的模型上使用加速，提升离线推理性能。 |
| **#6921** | PR (OPEN) | fix(webui): keep Mac titlebar actions clickable | **未统计**（但已在社区讨论） | macOS 用户反馈标题栏按钮失效，影响窗口拖拽与最小化/关闭操作。 |
| **#6926** | PR (OPEN) | fix(memory): retry failed session compaction on the next user message | **未统计** | 大会话压缩失败导致历史丢失，社区担忧数据完整性。 |

**分析**：  
- **图片处理**（#6805、#6833）是当前最热的痛点，说明在多模态对话中对图像的鲁棒性仍有显著需求。  
- **平台兼容性**（macOS 标题栏、#6921）体现了跨平台 UI 的细节问题仍在持续收敛。  
- **硬件加速**（#6925）是新一轮需求，暗示用户期望在本地 GPU 环境下获得更高吞吐量。

---

## 5. Bug 与稳定性  

| 严重程度 | Issue 编号 | 标题 | 状态 | 是否已有 Fix PR |
|----------|-----------|------|------|-----------------|
| **Critical** | **#6912** | Bedrock: every request to Claude Opus 4.8 and Claude 5 models fails (temperature) | CLOSED | ✅ PR **#6913** 已合并 |
| **High** | **#6825** | Gemini OpenAI‑compat tool‑call failures (parallel streaming) | CLOSED | ✅ 已在 PR **#6825**（合并）修复 |
| **High** | **#6886** | channels status reports the wrong Enabled value for Feishu instances | CLOSED | ✅ PR **#6886**（已合并） |
| **Medium** | **#6830** | Shell path checks, deny patterns, plugin MCP servers and the SSRF refusal: gaps the docs do not name | CLOSED | ✅ 文档 PR **#6881** 补齐说明 |
| **Medium** | **#6866** | fork_session copies the source topic’s compaction route into the new topic | CLOSED | ✅ PR **#6883** 已修复 |
| **Medium** | **#6879** | Subagent tasks spawned from Telegram fail to reload after a restart: integer `origin_message_id` | CLOSED | ✅ PR **#6882** 已合并 |
| **Low** | **#6805** (仍 OPEN) | Vision: inbound images silently dropped | OPEN | 尚无修复 PR（#6926、#6898 计划复用图像缓存，或将间接缓解） |

> **总体**：大多数已报告的高危 Bug 已在同一天通过 PR 关闭，显示维护者的 **快速定位‑修复** 能力。唯一仍未解决的关键问题是 **#6805**（图片上传 502），建议优先在下一个发布周期提供自动重试或错误可视化。

---

## 6. 功能请求与路线图信号  

| 需求 | 编号 | 影响层面 | 与现有 PR 的关联度 | 可能纳入的下一个版本 |
|------|------|----------|-------------------|----------------------|
| **Inline image 处理开关、格式选择、缓存** | #6833 | 多模态 UI / 性能 | 直接对应 **#6898**（复用已编码图像）以及 **#6926**（压缩重试） | **v0.4.3**（计划加入 UI 开关） |
| **GPU 检测与本地加速** | #6925 | 本地推理性能 | 尚无相关 PR；需底层硬件抽象层改动 | 可能在 **v0.5.0**（大幅性能迭代）中实现 |
| **图片上传失败自动重试 / 错误提示** | #6805 | 多模态交互可靠性 | 与 **#6926**（会话压缩）不直接关联，需新增网络/Provider 错误处理 | 预计 **v0.4.4**（修复 Bedrock/Claude 502） |
| **WebUI Mac 标题栏交互** | #6921 | 跨平台 UI | 已在 **#6921** 中实现，待合并后即发布 | **v0.4.3**（若合并） |
| **Session 分叉压缩路由修正** | #6866（已关闭） | 会话管理 | 已通过 **#6883** 修复 | 已在 **v0.4.3** 中包含 |

> **路线图建议**：  
1. **短期（v0.4.3‑v0.4.4）**：优先完成 **#6805**、**#6833**、**#6921** 的实现，解决多模态可靠性与跨平台 UI。  
2. **中期（v0.5.0）**：加入 **GPU 检测 & 加速**，提供本地硬件利用报告。  
3. **长期**：继续优化 **工具调用缓存**、**会话压缩** 与 **插件安全沙箱**，保持对新模型（Claude 5、Gemini）兼容。

---

## 7. 用户反馈摘要  

- **图像处理**：多位用户在上传高分辨率照片时遭遇 502，导致对话上下文缺失，强烈期待 **重试机制** 与 **错误可视化**（Issue #6805）。  
- **WebUI 使用体验**：macOS 窗口标题栏按钮失效、移动端布局拥挤、加载时 UI 抖动被频繁提及，已在 PR #6920、#6921、#6890 中得到显著改进。  
- **模型兼容性**：Claude Bedrock 的 `temperature` 参数导致请求被拒，用户报告“所有 Claude Opus/5 请求均失败”。修复后用户确认恢复正常（PR #6913）。  
- **会话稳健性**：大容量会话压缩失败导致历史丢失，用户希望系统自动重试并保留上一次 checkpoint（PR #6926）。  
- **安全/文档**：SSR​F 与插件沙箱的误解引发安全担忧，文档 PR #6881 对防护范围作出明确说明，提升了运营者的信任度。

---

## 8. 待处理积压  

| 编号 | 类型 | 标题 | 创建日期 | 当前状态 | 建议关注点 |
|------|------|------|----------|----------|------------|
| **#6805** | Issue (OPEN) | Vision: some inbound images fail silently → provider 502 → silent retry without images | 2026‑11‑25 | OPEN | 最高优先级：添加错误提示或自动重试逻辑。 |
| **#6833** | Issue (OPEN) | Provide toggles, format selection, and caching for inline image processing | 2026‑11‑29 | OPEN | 与 PR #6898、#6926 对齐，计划在下一版本实现 UI 配置。 |
| **#6925** | Issue (OPEN) | Local GPU Detection and Usage | 2026‑12‑02 | OPEN | 需要底层硬件抽象层改动，建议纳入 v0.5.0 里程碑。 |
| **#6921** | PR (OPEN) | fix(webui): keep Mac titlebar actions clickable | 2026‑12‑02 | OPEN | 若审查通过，可同步到 v0.4.3。 |
| **#6926** | PR (OPEN) | fix(memory): retry failed session compaction on the next user message | 2026‑12‑02 | OPEN | 与会话可靠性密切相关，建议加速审查。 |
| **#6922** | PR (OPEN) | feat(webui): keep topic titles in step with the current task | 2026‑12‑02 | OPEN | 进一步提升 UI/UX，可在 v0.4.3 中同步发布。 |

> **提醒**：上述开放项中，**#6805** 与 **#6833** 是社区最迫切的需求，建议维护者在下一个发布窗口前完成对应实现，以保持社区活跃度和满意度。

---

### 结论  
NanoBot 今日展现出 **高效的迭代速度** 与 **问题快速闭环** 能力，核心功能（WebUI、Provider 兼容、会话管理）已进入稳定阶段。唯一需要重点关注的是 **多模态图像上传的可靠性** 与 **GPU 加速需求**，这两块若能在近期完成，将进一步提升项目的 **可用性** 与 **竞争力**。持续关注未关闭的热点 Issue 与 PR，确保在 **v0.4.3** 前完成关键修复与功能开关实现。  

---  

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw 项目日报 – 2026‑12‑02**  
（基于 GitHub 公开数据生成，时间范围截至 2026‑12‑02 23:59 UTC）

---  

## 1️⃣ 今日速览
- 项目在过去 24 小时保持 **中等活跃度**：2 条新/活跃 Issue、6 条 PR（其中 5 条已合并/关闭、1 条待审）。  
- 没有新版本发布，核心功能仍在 **Bug 修复** 与 **细节优化** 阶段。  
- 社区焦点集中在 **QQ 通道的认证回归**（Issue #3472）以及 **WebSocket 认证规范化**（PR #2363）。  
- 代码合并工作主要是 **批量合并历史修复 PR**（#1555、#1558、#1559），显示维护者在清理技术债务。  

> **活跃度评估**：🔶 中等 – 有持续的 Issue 与 PR 流动，且关键 bug 正在快速跟进；但缺少新功能的正式合并，说明本轮开发重点仍在稳固现有渠道实现。

---  

## 2️⃣ 版本发布
> **本日无新 Release**，因此本节省略。  

---  

## 3️⃣ 项目进展（合并 / 关闭的关键 PR）

| PR # | 状态 | 主要贡献 | 链接 |
|------|------|----------|------|
| **#2363** | ✅ Closed | 修复 WebSocket 鉴权错误、统一 Header 大小写；涉及 **channel** 子系统的关键安全路径。AI 生成代码经人工审校，提升了代码一致性。 | <https://github.com/sipeed/picoclaw/pull/2363> |
| **#1349** | ✅ Closed | 为 QQ 通道新增 **多种附件（emoji、语音、图片、视频、文件）** 的解析与回复能力；显著提升交互丰富度。 | <https://github.com/sipeed/picoclaw/pull/1349> |
| **#1555**、**#1558**、**#1559** | ✅ Closed（批量合并） | 将一系列历史修复 PR（#1390、#1389、#1383、#1381、#1344、#1342、#1341、#1331、#1327、#1319、#1318、#1313）统一合并到主线，清理技术债务并防止回归。 | <https://github.com/sipeed/picoclaw/pull/1555>  <br> <https://github.com/sipeed/picoclaw/pull/1558>  <br> <https://github.com/sipeed/picoclaw/pull/1559> |
| **#3483** | 🟡 Open (待审) | 修正 DuckDuckGo 搜索结果中 **snippet 与 URL 对齐** 的问题，防止信息错位展示。属于 UI/UX 细节改进，已通过 CI，等待维护者审阅。 | <https://github.com/sipeed/picoclaw/pull/3483> |

**整体推进**：本轮合并主要提升 **渠道安全**（WebSocket 认证）和 **QQ 附件支持**，并完成一次大规模的历史修复清理，项目代码基线更为稳固。  

---  

## 4️⃣ 社区热点（讨论最活跃的 Issue / PR）

| 编号 | 类型 | 关键指标 | 关键诉求 | 链接 |
|------|------|----------|----------|------|
| **#3472** (Issue) | Open / **stale** | 4 条评论，最近更新 2026‑12‑01 | **QQ 通道启动失败**（错误 11241），根因是 `resty` 依赖升级导致 `botgo` 认证 Header 格式不兼容。用户需要恢复兼容或等待上游库回滚。 | <https://github.com/sipeed/picoclaw/issues/3472> |
| **#2363** (PR) | Closed | 关联 Issue #2354，AI 代码生成标记 | 解决 WebSocket 认证失效，统一 Header 大小写，直接回应 #3472 中的回归问题。 | <https://github.com/sipeed/picoclaw/pull/2363> |
| **#3484** (Issue) | Open / Feature | 0 评论（刚创建） | 请求 **AI/ML API** 作为 OpenAI‑compatible 提供者，方便用户接入第三方模型聚合服务。 | <https://github.com/sipeed/picoclaw/issues/3484> |
| **#3483** (PR) | Open | 0 评论（新建） | UI 细节修复，防止搜索结果展示错位，体现社区对使用体验的细致关注。 | <https://github.com/sipeed/picoclaw/pull/3483> |

> **分析**：当前社区焦点仍在 **渠道可靠性**（QQ、WebSocket）上，尤其是依赖升级导致的回归。与此同时，有少量对 **AI/ML 接入** 的前瞻需求出现，表明用户正尝试将 PicoClaw 用于更广泛的 LLM 场景。

---  

## 5️⃣ Bug 与稳定性

| 严重程度 | Issue/PR | 描述 | 处理进度 |
|----------|----------|------|----------|
| **高** | #3472 (Issue) | QQ 通道因 `resty` v2.17.1 与 `botgo` v0.2.1 不兼容导致 “Authorization header format error”。 | 尚未有官方 fix PR，已在 PR #2363 中提供的 Header 标准化可能间接缓解。 |
| **中** | #2363 (PR) | WebSocket 鉴权 Header 大小写不统一导致部分渠道连接失败。已合并，修复已生效。 | ✅ 已合并 |
| **低** | #3483 (PR) | DuckDuckGo 搜索结果 snippet 与 URL 对齐错误，影响 UI 展示。 | ⏳ 待审，已通过 CI，预计下一个 Release 包含。 |
| **低** | 过去合并的批量 PR（#1555、#1558、#1559） | 包含多个历史 bug 修复，已统一合并，提升整体稳定性。 | ✅ 已合并 |

---  

## 6️⃣ 功能请求与路线图信号

| 编号 | 类型 | 需求概述 | 与现有 PR 的关联 | 可能纳入时间窗口 |
|------|------|----------|-------------------|-------------------|
| #3484 (Issue) | Feature | 添加 **AI/ML API** 作为 OpenAI‑compatible 提供者，允许用户在 Web UI 中直接配置第三方模型。 | 暂无对应 PR；需求涉及新插件层的抽象。 | 若社区需求持续增长，可在 **2027 Q1** 的功能迭代中考虑。 |
| #1349 (PR) | Enhancement | QQ 通道增强：支持更多附件（emoji、语音、图片、视频、文件）解析与发送。 | 已合并，已在主线。 | 已实现，预计随下个 Release（2026‑12‑xx）发布。 |
| #3483 (PR) | Fix / UI | DuckDuckGo snippet 对齐修复，提升搜索结果可读性。 | 已提交，待审。 | 预计在 **2026‑12‑中**的下一个小版本中合并。 |

> **路线图建议**：优先解决 **#3472**（依赖回归）并提供兼容层；随后在 **2026‑12‑中**发布包含 **#3483** 的 UI 改进；在 **2027 Q1** 开始评估 **#3484** 的实现工作量。

---  

## 7️⃣ 用户反馈摘要

- **认证回归**：多位用户（Issue #3472）报告 QQ 机器人无法启动，错误日志显示 “Authorization header format error”。根本原因是 `resty` 大幅升级破坏了旧版 Header 生成逻辑。用户急需 **兼容补丁** 或 **依赖回退** 指南。  
- **功能期望**：在 #3484 中，用户希望 PicoClaw 能像 OpenAI 官方一样直接对接 **AI/ML 聚合平台**，减少自行编写桥接代码的成本。  
- **使用体验**：对 DuckDuckGo 搜索结果展示的细节（#3483）提出改进建议，说明用户在实际对话中会使用搜索插件，期望结果信息完整、排版一致。  
- **满意点**：#1349 中对 QQ 附件的支持已在内部测试中获得正面反馈，提升了机器人对多媒体消息的交互能力。

---  

## 8️⃣ 待处理积压（长期未响应的关键 Issue / PR）

| 编号 | 类型 | 创建时间 | 当前状态 | 建议关注点 |
|------|------|----------|----------|------------|
| #2354 (Issue) | Bug (channel) | 2026‑03‑xx | 已在 PR #2363 中引用，但本身仍保持 **Open** 状态 | 确认是否完全解决，必要时关闭或标记为已解决。 |
| #3311 (Issue) | Feature | 2026‑09‑15 | Open, 0 评论 | 请求对 **Telegram** 渠道的多语言翻译插件，若社区需求提升可列入下季度计划。 |
| #3220 (PR) | Enhancement | 2026‑08‑02 | Open, 未审 | 提议在配置文件中加入 **全局速率限制** 参数，帮助防止 API 滥用。 |

> **提醒**：这些积压项已超过两个月未获得显著进展，建议维护者在下次 Sprint 规划时进行优先级评估，以避免技术债务累积。

---  

### 📌 小结
- **健康度**：项目保持 **良好**（活跃的 Issue/PR 流、及时的安全/兼容性修复），但 **缺少新功能的正式合并**，短期内可通过发布小版本（含 UI 修复）来保持用户活跃度。  
- **关键动作**：尽快发布针对 Issue #3472 的兼容补丁或依赖回滚指南；推动 PR #3483 进入合并；评估并计划实现 #3484 的 AI/ML 接入方案。  

*本报告仅基于公开的 GitHub 数据，未包含内部讨论或私有分支的进展。*  

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw 项目日报（2026‑12‑02）**  
项目主页：<https://github.com/nanoclaw/nanoclaw>  

---

### 1. 今日速览  
- **活跃度**：过去 24 h 内 5 条 Issue 与 11 条 PR，均为新开/更新，未出现关闭或合并，说明社区关注度高但交付节奏略慢。  
- **工作流**：主分支 `main` 仅有一次 PR 合并（#4078），其余 10 条 PR 正在待评审/待合并状态。  
- **稳定性**：出现 5 条新 bug（#4620、#4617、#4616、#4074、#1669），其中 3 条已配齐对应 fix PR（#4621、#4619、#4618）。  

整体来看，NanoClaw 在功能迭代与稳定性修复之间保持平衡，但近期缺乏正式发布，导致社区对新特性的验证仍处在测试阶段。

---

### 2. 版本发布  
- **无新版本发布**。  
  - 维护者可关注 `main` 的变更日志与 `CHANGELOG.md` 以了解即将到来的 v2026.11.1 计划内容。

---

### 3. 项目进展  
| PR 号 | 状态 | 关键改动 | 备注 |
|------|------|-----------|------|
| **#4078** | ✅ 合并 | 处理 Slack 消息上下文中 `sender_workspace` 与 `bot_workspace` 的丢失 | 解决跨团队协作时识别权限差异的痛点，提升消息解析完整性。 |
| **#4621** | 🔧 处理中 | `setup` 中 UTF‑8 字符跨块输出导致的状态字段失真修复 | 直接对应 #4620，已在 PR 内标记 `Closes #4620`。 |
| **#4619** | 🔧 处理中 | Mattermost discovery 测试在负载下的卡顿问题修复 | 通过调节本地 `mmctl` 启动时间，保证测试稳定。 |
| **#4618** | 🔧 处理中 | release 目标检查对用户 `git config` 依赖的排除 | 使 CI/CD 流程不受开发者本地设置干扰，提升可靠性。 |

> 通过这几条 PR 的合并/修复，项目在**跨平台消息上下文处理**、**UTF‑8 输出完整性** 与 **CI 稳定性** 上获得了显著提升。

---

### 4. 社区热点  
| 讨论 | 类型 | 评论数 | 主要诉求 | 链接 |
|------|------|--------|----------|------|
| **#1669** | 安全疑问 | 2 | 关注 Anthropic 对 OAuth 反向代理的限制，担心 Credential Proxy 可能触发反欺诈检测 | <https://github.com/nanoclaw/nanoclaw/issues/1669> |
| **#4074** | 功能测试 | 1 | `group-skills` 测试因文件模式 644 与系统 umask 002 冲突导致失败 | <https://github.com/nanoclaw/nanoclaw/issues/4074> |
| **#4620** | 编码 bug | 0 | `setup` 子进程在 UTF‑8 字符跨块输出时，状态字段被破坏 | <https://github.com/nanoclaw/nanoclaw/issues/4620> |

> #1669 是讨论最活跃的 Issue，表明安全与合规是社区关注的热点；其他 Issue 由于缺乏反馈，当前影响相对有限。

---

### 5. Bug 与稳定性  
| 级别 | Issue | 描述 | fix PR |
|------|------|------|--------|
| **高** | #4620 | `setup` 子进程输出 UTF‑8 字符跨块导致 `status` 字段乱码 | PR #4621 |
| **中** | #4617 | Mattermost discovery 测试在高负载下偶发 `config_access: "unavailable"` | PR #4619 |
| **中** | #4616 | 当全局 git `fetch.prune=true` 时，`release.test.ts` 失败 | PR #4618 |
| **低** | #4074 | `group-skills.test.ts` 受 umask 影响的文件模式硬编码 | 需进一步修复 |
| **低** | #1669 | 安全性风险评估（未确定） | 待评估 |

> 已对 3 条 Bug 做出对应修复，剩余 2 条需进一步跟进。

---

### 6. 功能请求与路线图信号  
| PR | 功能 | 评估 | 备注 |
|----|------|------|------|
| #4600 | **keyless WebRouter**  | 兼容性良好，已通过 CI，等待社区评审 | 预计落入 v2026.12.1 |
| #4468 | **iMessage summaries** | 依赖 macOS 本地 API，需在 CI 上支持 macOS | 计划在 v2026.12.1 前完成 |
| #4055 | **channel re‑arm on network failure** | 解决网络波动导致 channel 持久丢失 | 已完成 PR，等待合并 |

> 以上 3 条 PR 代表了社区最关注的新特性，已通过测试并进入合并流程。

---

### 7. 用户反馈摘要  
- **安全与合规**：#1669 中用户担心 OAuth 代理会导致 Anthropic 账号被封，期望官方给出明确的使用指南。  
- **跨平台兼容**：#4074 与 #4620 说明了在不同 OS 与 Node 版本下，文件权限和字符编码的差异对测试造成影响。  
- **性能与稳定**：#4617 与 #4616 描述了在高负载或特殊 Git 配置环境下，自动化测试失效，提示 CI 环境需要更健壮。  

> 反馈集中在“安全合规”“跨平台兼容”和“CI 稳定性”三大维度，建议后续在文档与测试覆盖中重点加强。

---

### 8. 待处理积压  
| 重要 Issue | 状态 | 影响 | 需要关注 |
|------------|------|------|----------|
| #1669 | OPEN | 影响合规性 & 安全 | 需要官方安全评估或文档澄清 |
| #4074 | OPEN | 影响 `group-skills` 测试通过率 | 需修复 umask 相关硬编码 |
| #4620 | OPEN | 影响 `setup` 日志完整性 | PR #4621 正在处理 |
| #4617 | OPEN | 影响 Mattermost 集成测试 | PR #4619 正在处理 |
| #4616 | OPEN | 影响 release 脚本在特定 Git 环境下的可靠性 | PR #4618 正在处理 |

> 建议维护者优先关注安全合规（#1669）和 CI 可靠性（#4616），后者对持续交付链条影响较大。

---

**结语**  
NanoClaw 目前处于活跃迭代期，社区参与度高且 Bug 修复及时。建议继续加速关键 PR 合并，完善安全与文档，尤其是关于 OAuth 代理与 Anthropic 合规性的说明，以提升用户对平台安全性的信任。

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

**LobsterAI 项目日报**  
*2026‑12‑02*

---

### 1. 今日速览  
过去 24 h 内 **无新 Issue** 产生或被关闭，**8 条 PR** 全部已关闭（合并）。  
项目整体活动平稳，开发周期较短，PR 通过 CI 通过后迅速合并。  
由于无新发布，现有版本持续稳定运行，维护成本保持在可控范围。

---

### 2. 版本发布  
本日无正式新版本发布。PR #3267 标记为 “Release/2026.12.2” 但未生成正式 Release，后续需确认是否已推送至 `dist/` 并发布至 GitHub Release 页面。

---

### 3. 项目进展  
| PR | 作用 | 关键改动 | 备注 |
|----|------|----------|------|
| **#3274** | Windows 连接器控制台抑制 | 在 Windows dispatcher 注入 `console‑suppression helper`，隐藏 npx/CLI 窗口 | 解决 Windows 用户在授权时出现闪屏 |
| **#3270** | 防止 Windows 连接器多次弹出 CMD | 同样通过隐藏控制台与暂停后台检查 | 与 #3274 互补，提升授权流程顺畅度 |
| **#3272** | 云同步入口整合 | 将所有 CloudSync 入口移动至 `Settings → Data & Privacy`，删除侧边栏/hover 卡片 | 统一用户体验，降低 UI 冗余 |
| **#3268** | 移动端远程控制支付媒体确认 | 支持在手机远程控制界面完成付费图文生成确认 | 新增业务功能，提升运营效率 |
| **#3269** | DSH 远程连接支持 | 细化 DSH 连接流程，修复若干连接错误 | 为后续多平台支持奠定基础 |
| **#3271 / #3273** | 远程 App 相关功能 | 为 `liuzhq` 贡献的远程 app 功能进行合并 | 代码清理与功能拆分 |
| **#3267** | 2026.12.2 Release 预发布 | 预留 Release 记录，待正式发布 | 需确认发布流程完成 |

> 合并率 100 % → PR 通过 CI 并快速合并，表明团队协作效率良好。

---

### 4. 社区热点  
- **#3272**（云同步入口合并）获得最多 PR 描述，表明社区对统一设置面板有强烈需求。  
- **#3268**（移动端支付确认）涉及业务流程改动，关注度相对较高。  
- 由于所有 PR 在同一日关闭，讨论量较低，社区热度整体平稳。

---

### 5. Bug 与稳定性  
| PR | Bug | 修复 | 影响 | 备注 |
|----|-----|------|------|------|
| **#3274** | Windows 连接器临时控制台 | 通过 `console‑suppression helper` 隐藏 | 中等（影响用户体验） | 已合并 |
| **#3270** | Windows 连接器多次弹窗 | 同上 | 中等 | 已合并 |
| **#3268** | 移动端确认流程不完整 | 新增确认接口与 UI | 低（仅影响付费流程） | 已合并 |

无未关闭的 Bug PR；现有修复已进入主线，项目稳定性继续提升。

---

### 6. 功能请求与路线图信号  
| 请求 | 相关 PR | 评估 |
|------|---------|------|
| 统一云同步入口 | #3272 | 低成本合并，已纳入 2026.12.2 |
| 移动端付费媒体确认 | #3268 | 业务价值高，已合并 |
| 远程 App 支持 | #3271/#3273 | 代码已整合，待功能完善 |
| DSH 远程连接 | #3269 | 基础功能已完善，后续可扩展至多平台 |

> 以上功能均已通过 PR 合并，预计 2026.12.3 版本将正式发布。

---

### 7. 用户反馈摘要  
- **Issue** 数据不足，社区主要通过 PR 提交改动。  
- PR #3272 的说明显示用户期望统一的“隐私与同步”设置入口，避免在多处寻找同步选项。  
- PR #3268 表明用户对移动端确认流程的需求，尤其是对付费图文生成的即时批准。

---

### 8. 待处理积压  
- 当前无长期未响应的 Issue。  
- 若出现新的 Issue 或 PR，请及时关注并评估其优先级。  

---

> **结论**：LobsterAI 在本日保持了良好的维护节奏，所有 PR 顺利合并，核心功能与 Bug 修复均已纳入主线。项目整体健康度保持在高水平，未来可关注移动端功能的进一步迭代与多平台扩展。  

**GitHub 链接**  
- PR #3274: https://github.com/netease-youdao/LobsterAI/pull/3274  
- PR #3273: https://github.com/netease-youdao/LobsterAI/pull/3273  
- PR #3272: https://github.com/netease-youdao/LobsterAI/pull/3272  
- PR #3271: https://github.com/netease-youdao/LobsterAI/pull/3271  
- PR #3270: https://github.com/netease-youdao/LobsterAI/pull/3270  
- PR #3269: https://github.com/netease-youdao/LobsterAI/pull/3269  
- PR #3268: https://github.com/netease-youdao/LobsterAI/pull/3268  
- PR #3267: https://github.com/netease-youdao/LobsterAI/pull/3267  

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

过去24小时无活动。

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw 项目动态日报 (2026-12-02)

**项目名称**: CoPaw (GitHub: agentscope-ai/CoPaw, 别名 QwenPaw)
**报告日期**: 2026-12-02
**数据来源**: GitHub Issues & Pull Requests

---

## 1. 今日速览

过去24小时，CoPaw 项目保持高度活跃，共处理 **16 条 Issues** 和 **36 条 PRs**。社区活跃度显著，开发者密集提交了针对 **UI/UX 优化**、**插件系统稳定性** 及 **多模态媒体处理** 的修复与增强。

当前开发重心明显向 **企业级功能**（如国内模型接入、Hub 管理功能）和 **前端体验打磨**（Android 兼容、表格渲染、代码高亮）倾斜。尽管有一个大规模的重构 PR 处于 XXL 规模审查中，但小至中型的 Bug 修复（尤其是针对飞书、Web UI 和 MCP 调用的修复）正在迅速推进，显示出维护团队对快速响应社区反馈的重视。

---

## 2. 版本发布

**今日无新版本发布。**

---

## 3. 项目进展

今日共有 **4 个 PR** 被合并或关闭，主要涉及安全修复、核心逻辑加固及 CI/CD 流程完善：

*   **安全与输入验证加固**:
    *   `[CLOSED/Merged]` **[PR #7937](https://github.com/agentscope-ai/CoPaw/pull/7937)**: 修复了工作区 ZIP 上传验证中的路径穿越风险。原逻辑使用 `startswith` 进行前缀匹配，存在同名校验绕过风险（如 `/workspace` 可绕过 `/workspace-evil` 的检查），已改为更严格的路径解析逻辑。这是一个重要的安全修复。
*   **UI 体验即时修复**:
    *   `[CLOSED/Merged]` **[PR #9017](https://github.com/agentscope-ai/CoPaw/issues/9017)** 及 **[Issue #9014](https://github.com/agentscope-ai/CoPaw/issues/9014)** 的相关修复: 针对 Web UI 中会话区域重叠和长文本/表格显示遮挡的问题进行了紧急修复。虽然 Issue 显示为 Closed，但对应的具体 UI 调整 PR 可能已合入 main 分支或即将发布补丁。

> **注**: 其余 32 个待合并 PR 涵盖了大量的功能增强和 Bug 修复，表明主分支正在快速迭代，但仍待最终合并审查。

---

## 4. 社区热点

以下 Issue 和 PR 拥有最高的讨论热度或社区关注度：

1.  **[Issue #8954](https://github.com/agentscope-ai/CoPaw/issues/8954)**: `[Bug] Spawning a subagent from a Code Mode session leaks the parent's _execution_toolkit`
    *   **热度**: 8 条评论
    *   **分析**: 这是一个严重的架构级 Bug。在 Code Mode 中生成子 Agent 时，ContextVar 泄漏导致子 Agent 无法正确初始化工具集。这阻碍了复杂多 Agent 协作场景的使用，是核心功能链路的阻断性问题，社区关注度高。
2.  **[Issue #8959](https://github.com/agentscope-ai/CoPaw/issues/8959)**: `[Question] 企业版 Platform-Worker 实现及上游整合建议`
    *   **热度**: 4 条评论
    *   **分析**: 来自企业用户的深度技术评审请求。用户基于 v2.2.2 开发了一套完整的企业版实现（含 Platform-Worker），希望讨论哪些模块应贡献回上游，哪些应作为扩展。这反映了**企业用户正在成为 CoPaw 的重要驱动力**，并可能带来大规模的功能回捐。
3.  **[Issue #8902](https://github.com/agentscope-ai/CoPaw/issues/9002)**: `[Bug] decision-model slot accepts any provider in UI... but resolve_decision_model() hard-whitelists`
    *   **关联 PR**: [PR #9021](https://github.com/agentscope-ai/CoPaw/pull/9021) (已提交 Fix)
    *   **分析**: 用户的 UI 操作与后端逻辑不一致（UI 允许选择任意 Provider，但后端硬编码仅允许特定 Provider）。这暴露了配置管理的一致性问题，修复 PR 已提交，预计将合并。

---

## 5. Bug 与稳定性

今日报告的 Bug 主要集中在 **插件系统隔离性**、**UI 渲染** 和 **多模态上下文管理** 方面。

| 严重程度 | Issue ID | 描述 | 状态/Fix |
| :--- | :--- | :--- | :--- |
| **高** | [#8954](https://github.com/agentscope-ai/CoPaw/issues/8954) | **Code Mode 子 Agent 工具泄漏**：子 Agent 继承父级 `_execution_toolkit` 导致 `run_code` 失败。阻碍多 Agent 编程工作流。 | 🔴 开放中 (Open) |
| **中** | [#9005](https://github.com/agentscope-ai/CoPaw/issues/9005) | **插件热重载失效**：插件重载后，当前 Turn 内的所有工具调用失败（报错 `generation ... no longer active`），下一 Turn 才恢复。影响用户体验流畅度。 | 🔴 开放中 (Open) |
| **中** | [#8802](https://github.com/agentscope-ai/CoPaw/issues/8802) | **MCP 连续调用引发上下文超限**：同一轮中连续调用 MCP 工具（如20次）导致 `MODEL_CONTEXT_LENGTH_EXCEEDED`，任务中断。补充了 #8312 的场景。 | 🔴 开放中 (Open) |
| **低** | [#9015](https://github.com/agentscope-ai/CoPaw/issues/9015) | **Browser 等待时间覆盖**：`timeout=0`（无限等待）被错误地替换为默认 30 秒。导致长期运行的浏览器任务被意外终止。 | 🟡 开放中 (Open) |
| **低** | [#9026](https://github.com/agentscope-ai/CoPaw/issues/9026) | **备份失败**：若技能文件修改时间早于 1980 年，ZIP 备份会因时间戳限制抛出 `ValueError`。需处理旧文件系统时间戳。 | 🟡 开放中 (Open) |
| **低** | [#9024](https://github.com/agentscope-ai/CoPaw/issues/9024) | **旧时间戳兼容性**：旧版本 `chats.json` 中的无偏移量时间戳（offset-naive）与新版本偏移量时间戳比较时触发 `TypeError`。 | 🟡 开放中 (Open) |

**稳定性评估**: 核心推理路径稳定，但**插件系统**和**多模态资源管理**（Media/Browser）存在较多边界条件 Bug。Code Mode 的子 Agent 问题可能成为阻碍开发者采用的关键痛点。

---

## 6. 功能请求与路线图信号

通过观察新提交的 PR 和 Feature Request，可以推断下一版本的潜在方向：

1.  **深度本地化与国产模型支持**:
    *   **[Issue #9019](https://github.com/agentscope-ai/CoPaw/issues/9019)** & **[PR #9021](https://github.com/agentscope-ai/CoPaw/pull/9021)**: 明确接入阿里通义千问（Aliyun Token Plan）及国产决策模型 `zleap`。
    *   **[PR #9009](https://github.com/agentscope-ai/CoPaw/pull/9009)**: 中文 Agent 的受保护执行契约（Protected Execution Contract）本地化。
    *   **信号**: 项目正大力加强**中国市场**的适配能力，降低国内用户的使用门槛。
2.  **Console 前端体验升级**:
    *   **[PR #9010](https://github.com/agentscope-ai/CoPaw/pull/9010)**: 文件预览器支持代码高亮（Monaco Editor 集成）。
    *   **[PR #9008](https://github.com/agentscope-ai/CoPaw/pull/9008)**: 记忆调度增加“每小时”预设。
    *   **[PR #9011](https://github.com/agentscope-ai/CoPaw/pull/9011)**: 修复 Android 输入法回车键行为。
    *   **信号**: 前端将从“可用”向“好用”过渡，特别是移动端兼容性和文件处理体验。
3.  **复杂的本地引擎管理**:
    *   **[PR #8648](https://github.com/agentscope-ai/CoPaw/pull/8648)** (XXL): 添加本地引擎（llama.cpp/MLX）、GPU 检测和自动更新控制。
    *   **[PR #8935](https://github.com/agentscope-ai/CoPaw/pull/8935)**: 支持接管已运行的 `llama-server` 进程。
    *   **信号**: CoPaw 正在从纯云端 API 调用向**本地混合推理**架构演进，提供完整的本地大模型部署管理能力。
4.  **企业级 Hub 功能**:
    *   **[PR #9012](https://github.com/agentscope-ai/CoPaw/pull/9012)**: Hub 管理员可为成员账号添加私有备注（部门、用途等）。
    *   **信号**: 多租户/企业管理功能正在加强，服务于企业版需求。

---

## 7. 用户反馈摘要

*   **UI/UX 痛点 (严重)**:
    *   **[Issue #8817](https://github.com/agentscope-ai/CoPaw/issues/8817)**: 用户严厉批评 Web UI“风格不一”、“配色奇怪”、“小屏适配差”、“组件重叠”及“性能卡顿（长会话切换无响应）”。用户形容为“灾难级别”。**建议**: 下一版本应将 UI 重构列为高优先级。
*   **配置一致性困惑**:
    *   模型配置页面中，记忆向量、重排模型等默认选择逻辑不透明，导致用户需要为每个 Agent 单独配置，增加了使用复杂度。
*   **企业集成需求**:
    *   **[Issue #8959](https://github.com/agentscope-ai/CoPaw/issues/8959)**: 企业用户希望看到更标准化的扩展接口，以便将内部开发的 Platform-Worker 等模块贡献回上游，减少重复造轮子。
*   **部署便利性**:
    *   **[Issue #9013](https://github.com/agentscope-ai/CoPaw/issues/9013)**: 第三方平台 Zenavo 请求将其列为官方部署选项，表明社区对**一键部署**方案的需求。

---

## 8. 待处理积压

以下 Issue/PR 存在时间长或未获及时响应，需维护者关注：

1.  **[PR #8501](https://github.com/agentscope-ai/CoPaw/pull/8501)** (Size: S, 持续 1 个月+):
    *   **内容**: CLI `env list` 和 `env set` 默认掩码环境变量值（防止 API Key 泄露）。
    *   **风险**: 安全相关的小修复拖延较久，建议尽快合并以消除 CLI 使用中的数据泄露风险。
2.  **[PR #8445](https://github.com/agentscope-ai/CoPaw/pull/8445)** (Size: S, 持续 1 个月+):
    *   **内容**: MCP 客户端在遭遇 HTTP 404 / JSON-RPC -32601 时回退到 legacy protocol。
    *   **风险**: 影响 MCP 工具发现的兼容性，阻碍部分旧版 MCP 服务器接入。
3.  **[Issue #8817](https://github.com/agentscope-ai/CoPaw/issues/8817)** (UI/UX 专项优化):
    *   **状态**: 虽然有多条小修 PR（如 #9023 表格修复），但核心的“风格统一”和“性能优化”尚无大型重构 PR 提交。鉴于用户反馈强烈，建议制定专门的 UI 重构里程碑。

---

### 总结建议

CoPaw 项目处于**功能快速扩张期**，社区贡献活跃。当前最紧迫的任务是修复 **#8954 (Code Mode 子 Agent 泄漏)** 这一核心路径 Bug，并尽快合并 **#8501 (CLI 安全掩码)**。同时，管理层应重视 **UI/UX 重构** (Issue #8817)，以回应社区对界面质量的强烈不满，并考虑与 #8959 提出的企业版方案进行协同集成。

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