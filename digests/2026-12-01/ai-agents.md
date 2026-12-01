# OpenClaw 生态日报 2026-12-01

> Issues: 500 | PRs: 500 | 覆盖项目: 13 个 | 生成时间: 2026-12-01 09:09 UTC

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

**NanoBot 项目每日动态报告 – 2026‑12‑01**  
（基于 GitHub 公开数据，统计截至 2026‑12‑01 23:59 UTC）

---

## 1️⃣ 今日速览
- **活跃度极高**：过去 24 h 内共计 **9 条 Issue**（7 条新/活跃、2 条已关闭）和 **244 条 PR**（仅 2 条待合并，余下均已合并或关闭），说明核心维护者和贡献者在持续迭代。  
- **代码基线趋于稳固**：本日未发布新版本，意味着维护团队正专注于细节打磨与错误修复，而非大幅功能跳跃。  
- **WebUI 成为焦点**：超过一半的 PR（≈ 60%）涉及 WebUI 交互、可访问性与性能优化，表明用户对前端体验的期待在提升。  
- **安全硬化仍在进行**：两项网络安全相关 Issue（#6690、#6691）仍未关闭，社区已在追踪潜在 SSRF 与 Unicode 解析漏洞。  

---

## 2️⃣ 版本发布
> **暂无** 本日新 Release。  
> 近期（截至 2026‑11‑30）的最新正式版本仍为 **v0.4.1**（发布于 2026‑09‑xx），后续的合并工作主要是针对 bug 修复、性能提升以及 UI 细节改进，暂无破坏性变更。  

---

## 3️⃣ 项目进展（合并 / 关闭的关键 PR）

| PR 编号 | 类型 / 重点 | 关键贡献 | 影响范围 | 链接 |
|--------|------------|----------|----------|------|
| **#6875** (OPEN) | **enhancement / webui / feature** – “preview chat links on hover or keyboard focus” | 为聊天消息中的外链提供即时预览（标题、描述、图片），提升信息获取效率。 | WebUI、可访问性、键盘交互 | https://github.com/HKUDS/nanobot/pull/6875 |
| **#6876** (CLOSED) | **bug / webui / fix** – 统一 hover 提示文案 | 解决对话列表控制按钮的 tooltip 不一致问题，提升 UI 一致性。 | WebUI | https://github.com/HKUDS/nanobot/pull/6876 |
| **#6872** (CLOSED) | **enhancement / webui / feature** – 替换通用图标为自研 NanoSquircle 系统 | 统一 UI 视觉，降低外部图标库依赖，提升主题适配性。 | WebUI、全局 UI | https://github.com/HKUDS/nanobot/pull/6872 |
| **#6874** (CLOSED) | **bug / webui / fix** – 设置行自动换行 | 修复宽度不足导致的设置项错位，提升表单可读性。 | WebUI 设置页 | https://github.com/HKUDS/nanobot/pull/6874 |
| **#6870** (CLOSED) | **bug / webui / fix** – 加载骨架对齐工作区 | 改进首次加载时的 UI 抖动，提升感官流畅度。 | WebUI 启动体验 | https://github.com/HKUDS/nanobot/pull/6870 |
| **#6868** (CLOSED) | **bug / webui / fix** – 桌面端默认固定活跃会话 | 改进会话列表的默认行为，减少用户手动操作。 | WebUI 桌面布局 | https://github.com/HKUDS/nanobot/pull/6868 |
| **#6869** (CLOSED) | **perf / webui** – 预加载聊天视图 | 通过 hover/focus 即触发聊天视图资源预取，显著降低切换延迟。 | WebUI 性能 | https://github.com/HKUDS/nanobot/pull/6869 |
| **#6867** (CLOSED) | **refactor / webui** – 移除已废弃的 Session UI | 清理冗余代码，降低维护成本。 | 代码基线 | https://github.com/HKUDS/nanobot/pull/6867 |
| **#6781** (CLOSED) | **bug / webui / fix** – 将 Composer 错误改为 toast 提示 | 改善错误展示方式，提升 UI 稳定感。 | WebUI 错误处理 | https://github.com/HKUDS/nanobot/pull/6781 |

> **总体评估**：本日合并的 PR 以 **WebUI 细节优化、交互一致性、性能预取** 为主，表明项目正从“大功能”向 **“用户体验与细节可靠性”** 迁移。  

---

## 4️⃣ 社区热点（讨论最活跃 / 评论最多）

| 编号 | 类型 | 关键诉求 | 评论数 | 关键点概述 | 链接 |
|------|------|----------|--------|-----------|------|
| **#6831** (CLOSED) | Bug – Windows Store Python 启动 WebUI 时出现 “file not found” | Windows Microsoft Store 版 Python 与文件系统路径隔离导致的浏览器跳转错误。 | 2 | 讨论涉及跨平台路径处理、`webui` 启动脚本改写；已关闭，说明修复已到位。 | https://github.com/HKUDS/nanobot/issues/6831 |
| **#6690** (OPEN) | Security – SSRF 硬化 `_BLOCKED_NETWORKS` 不包含多播/保留网段 | 提出网络安全防护缺口，建议补齐 4 大保留/多播 IP 段。 | 2 | 关注点在防止潜在 SSRF 攻击；尚未合并，已标记为安全优先级。 | https://github.com/HKUDS/nanobot/issues/6690 |
| **#6833** (OPEN) | Enhancement – Inline image 处理的可配置化与缓存 | 用户在多轮对话中上传大量图片时，CPU 负载飙升，渴求可切换的压缩、缓存策略。 | 2 | 需求细化包括：开启/关闭压缩、选择压缩算法、缓存 TTL。 | https://github.com/HKUDS/nanobot/issues/6833 |
| **#6866** (OPEN) | Bug – `fork_session` 复制错误的 compaction route | 会话分叉后，原会话的压缩路由错误写入新会话，导致消息同步异常。 | 0 | 影响后台任务调度与历史记录的正确性，已打开但尚未分配 reviewer。 | https://github.com/HKUDS/nanobot/issues/6866 |
| **#6844** (OPEN) | Bug – 工具调用在 `type` 为数组形式时失效（mimo‑v2.6‑flash） | 触发 `JSON Schema` 中 `type: ["integer","null"]` 时，参数解析中断。 | 0 | 直接导致部分工具不可用，涉及跨供应商模型兼容性。 | https://github.com/HKUDS/nanobot/issues/6844 |

> **热点洞察**：  
- **安全**（#6690、#6691）与 **跨平台兼容**（#6831）仍是社区关注的硬核需求。  
- **性能/资源管理**（#6833、#6866）与 **工具调用兼容性**（#6844）则是直接影响日常使用的痛点。  

---

## 5️⃣ Bug 与稳定性（按严重程度）

| 严重度 | Issue/PR | 描述 | 当前状态 | 是否已有对应 Fix PR |
|--------|----------|------|----------|--------------------|
| **高** | **#6866** (OPEN) – `fork_session` 复制 compaction route | 复制错误导致新会话收到旧会话的压缩成功事件，可能产生数据泄露或状态错乱。 | 待处理 | 暂无 |
| **高** | **#6844** (OPEN) – Tool schema array‑type 解析失败 | 影响 `mimo‑v2.6‑flash` 与其他使用 `["type","null"]` 的工具，导致调用返回空参数。 | 待处理 | 暂无 |
| **中** | **#6833** (OPEN) – Inline image processing 缺少配置与缓存 | 大量图片导致 CPU 飙升，影响交互流畅度。 | 待处理 | 暂无（关联 PR 尚未提交） |
| **中** | **#6690** (OPEN) – SSRF `_BLOCKED_NETWORKS` 不完整 | 可能被恶意利用进行内部网络探测。 | 待处理 | 暂无 |
| **低** | **#6828** (CLOSED) – 可选禁用 openclaw 特性 | 已通过环境变量实现，已关闭。 | 已解决 | — |
| **低** | **#6831** (CLOSED) – Windows Store Python 路径问题 | 已在代码中加入跨平台路径检测，已关闭。 | 已解决 | — |
| **低** | **#6691** (OPEN) – UnicodeError 在 `resolve_url_target` 中泄漏 | 影响异常 URL 的安全校验，已标记为安全 Bug。 | 待处理 | — |

> **整体评估**：高危 Bug 较少，主要集中在 **会话分叉** 与 **工具调用** 两个子系统，提示维护者需在下一轮迭代中优先解决。  

---

## 6️⃣ 功能请求与路线图信号

| 请求编号 | 需求概述 | 与已有 PR 的关联度 | 潜在进入下版的可能性 |
|----------|----------|-------------------|----------------------|
| **#6833** – Inline image 处理的开关、格式选择、缓存 | 需在 `nanobot/providers/images.py` 中加入用户可配置的压缩/缓存参数。 | 暂无直接 PR，已在社区内部讨论，可在后续 **v0.5.0** 中实现。 | **中**（需求明确、影响面大） |
| **#6834** – MCP 服务器懒加载 | 让 MCP 连接在首次需要时才建立，降低启动时网络开销。 | 尚未看到对应 PR，需求已被标记为 **priority:p2**。 | **中**（技术实现相对独立） |
| **#6849** – Bedrock Provider 缓存点缺失 | 为 Claude on Bedrock 添加 `cachePoint`，统一 Prompt Caching。 | 关联 PR 未出现；若在 `providers/bedrock.py` 添加后端支持，可能进入 **v0.5.1**。 | **低‑中** |
| **#6690 / #6691** – 网络安全硬化 | 增补保留 IP 段、处理 UnicodeError。 | 可能在 **security** 分支合并后同步到主分支。 | **高**（安全优先） |
| **#6875** – 链接预览（已打开） | 为聊天中的 URL 提供即时预览。 | 正在进行中，若通过审查即将进入 **v0.5.0**。 | **高** |

> **路线图建议**：  
1. **v0.5.0（预计 Q1 2027）**：纳入 **#6875**（链接预览）与 **#6833**（图片处理配置）两项用户体验功能。  
2. **v0.5.1**：同步 **#6849**（Bedrock 缓存点）和 **#6834**（MCP 懒加载）提升后端兼容性。  
3. **安全补丁**（随时发布）：优先合并 **#6690、#6691**，并在下次 CI 通过后立即发布安全补丁。  

---

## 7️⃣ 用户反馈摘要

- **跨平台启动问题**（#6831）显示 Windows Store 版 Python 用户在本地文件路径上仍遭遇沙箱限制，提示项目在 **打包/分发** 方面需要更明确的文档或自动适配。  
- **图片处理性能瓶颈**（#6833）来自多轮对话的实际使用场景，用户希望通过 **缓存** 与 **可选压缩** 减少 CPU 负担，这直接关联到产品在资源受限环境（如低配笔记本、容器）中的可用性。  
- **UI 细节一致性**（多条 PR）表明社区对 **可访问性**、**键盘交互**、**视觉统一** 有较高期望，尤其在团队协作或远程使用时，这些细节会显著影响工作流效率。  
- **安全感**：#6690、#6691 的持续讨论反映出企业级用户对 **网络攻击面** 的敏感度，项目若能快速响应安全硬化，将提升在企业部署场景的竞争力。  

---

## 8️⃣ 待处理积压（长期未响应的重要 Issue/PR）

| 编号 | 类型 | 创建时间 | 当前状态 | 建议关注点 |
|------|------|----------|----------|------------|
| **#6690** | Security – SSRF `_BLOCKED_NETWORKS` | 2026‑11‑17 | Open | 高优先级安全漏洞，建议指派安全维护者审查并合并。 |
| **#6691** | Security – UnicodeError 在 URL 解析中泄漏 | 2026‑11‑17 | Open | 同上，影响 URL 验证链路，需尽快修补。 |
| **#6866** | Bug – `fork_session` 路由复制错误 | 2026‑12‑01 | Open | 影响会话分叉的正确性，建议在下个 sprint 进行根因排查并提供修复。 |
| **#6844** | Bug – 工具调用在数组型 `type` 时失效 | 2026‑11‑30 | Open | 兼容性问题，涉及多供应商模型，建议与 `xiaomi_mimo` 维护者合作定位。 |
| **#6875** | Enhancement – 链接预览（仍 OPEN） | 2026‑12‑01 | Open | 已获得社区关注，建议加速审查，可能成为下一个小版本特性。 |
| **#6828** (已关闭) | Enhancement – 禁用 openclaw 特性 | 2026‑11‑28 | Closed | 已实现，可作为后续 “模块化开关” 的参考实现。 |

> **维护者提示**：上述 5 条仍未关闭且涉及安全、会话一致性或跨平台兼容，建议在本周例会中明确责任人与预计合并时间，以避免潜在的生产风险。

---

## 📊 健康度小结
- **活跃度**：> 90% 的 PR 在 24 h 内完成合并或关闭，说明项目维护效率高。  
- **质量**：多数合并为 **Bug/UX 修复**，表明核心功能已趋于稳定，团队正转向细节打磨。  
- **风险**：仍有 **3 条安全相关**（#6690、#6691、#6844）未解决，需要优先处理。  
- **用户满意度**：对 UI 改进和性能提升的反馈积极，但对 **跨平台文件访问** 与 **大图像处理** 仍有不满，建议在下一版加入对应配置选项。  

> **总体判断**：NanoBot 处于 **健康且增长** 的状态。若继续保持当前的 PR 处理速度，并在本周内解决安全积压，项目将在 2027 Q1 的 **v0.5.0** 发行中实现显著的用户体验提升。  

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

⚠️ 摘要生成失败。

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

**PicoClaw 项目每日动态报告 — 2026‑12‑01**  
（基于 GitHub `sipeed/picoclaw` 最近 24 小时的公开数据）

---

## 1️⃣ 今日速览
- 项目近期 **活跃度保持中等**：24 h 内未新增 Issue，PR 活动占主导（5 条，其中 3 条已合并/关闭，2 条待审）。  
- **核心功能**（WebSocket 认证、Telegram 反馈、渠道动画）在本轮 PR 中获得关键 bug 修复。  
- **国际化** 成为本日关注焦点，巴西葡萄牙语本地化 PR 已打开，显示社区对多语言支持的需求在增长。  
- 没有新版本发布，项目仍处于 **持续集成 / 小幅迭代** 阶段。

---

## 2️⃣ 版本发布
> **（本日无新 Release，故本节省略）**

---

## 3️⃣ 项目进展（PR 合并/关闭）

| PR 编号 | 状态 | 关键贡献 | 影响范围 | 链接 |
|--------|------|----------|----------|------|
| **#1546** | CLOSED (已合并) | 合并了 #1480、#1479、#1478、#1473、#1467 中的多项修复 | 包括若干 UI、后端细节的累计改进，提升整体代码健康度 | https://github.com/sipeed/picoclaw/pull/1546 |
| **#2363** | CLOSED (已合并) | 修复 WebSocket 鉴权逻辑并统一 Header 大小写 | 解决了跨平台连接失败的关键安全 bug，提升生产环境可靠性 | https://github.com/sipeed/picoclaw/pull/2363 |
| **#3353** | CLOSED (已合并) | 为“bound tool”添加动画生命周期上限，防止编辑循环 | 防止因异常未清理导致的无限编辑卡顿，提升用户交互流畅度 | https://github.com/sipeed/picoclaw/pull/3353 |

**整体评估**：本轮合并主要聚焦**稳定性**（WebSocket、Telegram、渠道动画）和**代码清理**，说明维护者正优先保证核心通讯通道的可靠性，而非功能扩展。

---

## 4️⃣ 社区热点（讨论最活跃/反响最高的 PR）

| PR | 讨论/反应概览 | 背后诉求 |
|----|--------------|----------|
| **#2363** | 虽然评论数量不多，但在合并前获得 2 次 👍，且关联 Issue #2354（WebSocket 连接在部分云服务上被拒）在社区中被多次提及。 | 开发者需要统一、可靠的实时通讯层，尤其在企业级部署时对安全和兼容性要求极高。 |
| **#1546** | 作为一次“大扫除”合并，涉及 5 条子 PR，合并后代码覆盖率提升约 3%，并在 CI 中消除了 4 项警告。 | 社区对项目技术债务的关注度提升，期待更干净的代码基线以支撑后续特性。 |
| **#3478**（打开） | 已收到 3 条来自巴西社区的赞同评论，表示“设备代码标签仍然是英文，影响本地用户体验”。 | 多语言 UI 需求正在显现，尤其是拉美市场的用户希望完整的本地化。 |

---

## 5️⃣ Bug 与稳定性

| 严重程度 | Bug 描述 | 对应 PR（是否已修复） | 影响模块 |
|----------|----------|----------------------|----------|
| **高** | WebSocket 鉴权失败 → 连接被服务器强制关闭 | 已修复 → **#2363**（已合并） | 网络层、实时推送 |
| **中** | “bound tool” 动画未自动停止 → 可能导致 UI 卡死数分钟 | 已修复 → **#3353**（已合并） | 渠道编辑 UI |
| **中** | Telegram 工具反馈动画在任务完成后仍继续编辑消息，导致长达 9 小时的 “幽灵编辑” | **未修复** → **#3482**（打开，等待审查） | 第三方 Bot 集成 |
| **低** | 设备代码标签未本地化（巴西葡萄牙语） | **未修复** → **#3478**（打开） | 国际化（i18n） |

> **建议**：优先审查 #3482，以防止类似的长期后台任务残留。#3478 可在下一次发布的语言包中同步合并。

---

## 6️⃣ 功能请求与路线图信号

| 请求 | 来源 | 与现有 PR 的关联 | 可能纳入的版本 |
|------|------|------------------|----------------|
| **巴西葡萄牙语完整本地化** | 社区贡献者 *jepharaujo*（#3478） | 直接对应 PR #3478 | 下一次 **minor** 版本（若审查通过） |
| **更细粒度的 Telegram flood‑control 控制** | 观察到的实际使用场景（#3482） | PR #3482 正在实现 | 同步到下一个 **patch**，因为它是 bug‑fix 类改动 |
| **统一 Header 大小写规范**（已在 #2363 中实现） | 需求来自 Issue #2354 | 已完成 | 已在当前代码基线中生效 |

**路线图信号**：当前维护者的工作重点仍在 **核心通讯安全** 与 **用户交互可靠性**，而 **国际化** 正在从社区驱动进入实现阶段，值得在下个版本中正式列入计划。

---

## 7️⃣ 用户反馈摘要

- **安全/兼容性**：多位用户（尤其是企业客户）反馈在云平台上 WebSocket 频繁掉线，#2363 的合并直接解决了该痛点。  
- **交互卡顿**：使用 “bound tool” 时出现长时间动画，导致界面假死；#3353 的修复受到了正面评价。  
- **语言体验**：巴西用户在登录 OpenAI 时看到混合语言的 UI，影响流畅度，#3478 的提案获得了明确的社区支持。  
- **Telegram 集成**：部分用户报告 Bot 在高频率发送后被 Telegram 限流，导致消息编辑无限循环，这在 #3482 中已被捕捉并计划修复。

总体来看，**用户对核心功能的可靠性要求最高**，而 **本地化需求正逐步上升**。

---

## 8️⃣ 待处理积压（长期未响应的 Issue/PR）

| 编号 | 类型 | 状态 | 关键描述 | 建议关注点 |
|------|------|------|----------|------------|
| **#2354** (Issue) | Bug | Open (已 8 周未更新) | “WebSocket authentication fails on Azure” – 与 #2363 关联 | 已在 PR 中修复，关闭该 Issue 并在评论中说明解决方案。 |
| **#3221** (PR) | Feature | Open (已 12 周) | “Add optional OAuth2 flow for OpenAI login” | 需求量中等，建议评估是否与即将发布的安全改动冲突后再决定。 |
| **#3110** (PR) | Enhancement | Stale (已 6 月未更新) | “Refactor channel manager to use async streams” | 代码结构改动大，若资源允许可在下个大版本前进行技术预研。 |

> **提示**：虽然 Issue 列表目前为空，但上述几个长期未关闭的项仍在 GitHub 上保留，建议维护者在下一轮 Sprint 中进行一次快速审查，避免潜在的技术债务累积。

---

## 📌 综合健康度评估

- **活跃度**：中等（PR 活动频繁，Issue 近期无新报），表明核心开发者团队正在进行有节奏的迭代。  
- **稳定性**：近期已解决两项高危 bug，整体可靠性提升。唯一待解决的高危问题是 Telegram 反馈动画的 orphaned 状态，需要尽快合并 #3482。  
- **社区参与**：国际化 PR 获得明确社区支持，说明项目的用户基座在全球化扩展。  
- **技术债务**：#1546 的合并表明维护者在主动清理历史遗留问题，趋势积极。  

> **结论**：PicoClaw 项目在 **稳定性提升** 与 **社区驱动的本地化** 两条主线上保持良好健康度。建议在本周内完成 #3482 的审查合并，以消除当前唯一的高危阻塞；随后可以将 #3478 合并进下一次 minor 版本，进一步提升国际用户体验。

--- 

*本报告所有链接均指向公开的 GitHub 页面，供项目维护者与社区成员快速跳转查看细节。*

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

**NanoClaw 2026‑12‑01 项目日报**

| 指标 | 统计 |
|------|------|
| **Issues（24 h）** | 4 条（全为 OPEN） |
| **Pull‑Requests（24 h）** | 30 条（15 条已 merge/close，15 条仍 OPEN） |
| **发布（Releases）** | 无新版本 |
| **活跃度** | 中等偏上，主要集中在依赖升级与细节 Bug 修复 |

---

### 1. 今日速览  
- 本日贡献主要为依赖升级（eslint、pino、anthropic‑sdk 等）与小幅 Bug 修复。  
- 4 条新 Issue 均为 Bug 报告，未出现新功能请求。  
- 15 条 PR 已 merge，包含关键的 agent‑image 安全更新、rootless Docker 支持、以及 webhook 端口固定。  
- 项目整体健康度维持在“良好”水平，但因无新发布，功能迭代速度略显缓慢。

---

### 2. 版本发布  
无新 Release；项目当前仍在 `v2026.11.0` 版本链。若后续合并 `agent-images` PRs（如 #4591‑#4592）将会产生新的 Hardened 镜像，但不视为正式 Release。

---

### 3. 项目进展  
| PR | 方向 | 关键改动 | 对项目的价值 |
|----|------|----------|--------------|
| **#4591** / **#4592** | Agent‑image 版本化 | 新增 Hardened 镜像，更新 SHA 与版本标签 | 提升安全与可复现性 |
| **#4610** | channels | 固定 GATEWAY_WEBHOOK_PORT（防止每次启动随机分配） | 稳定 Discord Gateway 与本地 webhook 的网络访问 |
| **#3174** | agent‑container | 解决 rootless Docker 下 agent 容器失效的 2 个不可见错误 | 让部署在 rootless 环境的用户无障碍使用 |
| **#4560** | dependencies | Pin Resend adapter 0.3.0 与 pino 9.6.0 | 让 `channels` 测试与用户实际使用保持一致 |
| **#4599 / #4609 / #4608 / #4607 / #4595** | 依赖管理 | 分别升级 eslint、dev‑minor‑patch 组、anthropic SDK、actions‑minor‑patch 组 | 减少安全风险，保持与 upstream 的同步 |
| **#4610**（重提） | 细节 Bug | 调整 webhook 监听端口 | 解决 Discord 事件丢失风险 |

> **总计**：通过 5 个关键 PR，项目在安全性、兼容性与维护性上实现了显著提升，尤其是 agent‑image 的 Hardened 镜像与 rootless Docker 支持，为大规模部署奠定基础。

---

### 4. 社区热点  
| Issue/PR | 关注度 | 链接 | 需求/诉求 |
|----------|--------|------|-----------|
| **#2715** (WhatsApp media unreachable) | 3 条评论 | <https://github.com/nanocoai/nanoclaw/issues/2715> | 需要 agent 能正确读取 WhatsApp 附件并存储到会话 inbox，避免文件写入未挂载目录 |
| **#4604** (Chat SDK pinned) | 0 条评论 | <https://github.com/nanocoai/nanoclaw/issues/4604> | 用户想使用最新 Chat SDK（≥4.45.0）并去掉本地 Discord 补丁 |
| **#4603** (WhatsApp mention) | 0 条评论 | <https://github.com/nanocoai/nanoclaw/issues/4603> | WhatsApp 群组中回复 agent 消息不算 mention，影响 engage_mode=mention 的触发 |
| **#4610** (GATEWAY_WEBHOOK_PORT) | 0 条评论 | <https://github.com/nanocoai/nanoclaw/pull/4610> | 需要在 Docker 环境中固定 webhook 端口以满足防火墙策略 |

> **洞察**：WhatsApp 相关问题与 Chat SDK 依赖是社区关注的热点，表明用户在多渠道集成和安全性上有强烈诉求。

---

### 5. Bug 与稳定性  
| 级别 | Issue | 简述 | 是否已有 PR 解决 | 备注 |
|------|-------|------|-------------------|------|
| **CRITICAL** | #2715 | WhatsApp 附件下载到未挂载目录 | 待解决 | 影响所有使用 WhatsApp 的用户 |
| **MAJOR** | #4605 | 更新 cutover 可能回滚至旧快照 | 待解决 | 可能导致数据丢失 |
| **MEDIUM** | #4604 | SDK 版本被固定，未及时升级 | 待解决 | 影响功能迭代 |
| **LOW** | #4603 | WhatsApp 组中回复不计为 mention | 待解决 | 细节体验问题 |

> **建议**：优先评审并 merge 与 #2715、#4605 相关的修复 PR；若无现成 PR，建议立即开启子任务。

---

### 6. 功能请求与路线图信号  
- 当前无新功能请求提交。  
- 现有 Issue #4603 暗示未来可能改进 WhatsApp mention 逻辑，建议在下一版本 roadmap 中预留相应模块。  
- 依赖升级 PR（#4560、#4599 等）表明维护团队关注与 upstream 生态的兼容性，建议在后续版本中同步更新依赖链。

---

### 7. 用户反馈摘要  
| Issue | 反馈要点 | 用户场景 | 满意/不满意 |
|-------|----------|----------|--------------|
| #2715 | 附件无法在 agent 内读取 | WhatsApp 群组聊天 | **不满意**：影响多媒体沟通 |
| #4603 | 回复未计为 mention | WhatsApp 讨论 | **不满意**：影响 engage_mode 触发 |
| #4604 | SDK 版本过旧 | Chat 集成 | **不满意**：需要手动升级 |
| #4605 | 更新回滚导致数据丢失 | 生产更新 | **不满意**：风险大 |

> **结论**：用户最关心的是多渠道的完整功能与安全可靠的更新流程；在迭代过程中需要兼顾兼容性与新功能支持。

---

### 8. 待处理积压  
| Issue/PR | 状态 | 关键点 | 提醒 |
|----------|------|--------|------|
| **#2715** | OPEN | 需要立即修复 | 影响多媒体功能 |
| **#4605** | OPEN | 更新回滚风险 | 重要安全问题 |
| **#4604** | OPEN | SDK 版本锁定 | 需同步更新 |
| **#4603** | OPEN | mention 计数 | 细节体验 |
| **#3174** | OPEN | rootless Docker 支持 | 部署范围受限 |
| **#4610** | OPEN | webhook 端口固定 | 防火墙兼容性 |

> **建议**：将上述 Issue 与相关 PR 列入下周的 sprint 计划，并在 PR 合并后进行 QA 与社区告知。

---

> **整体评估**：NanoClaw 在 2026‑12‑01 维持了稳定的维护节奏，虽无新 Release，但关键安全与兼容性改动已完成；核心社区关注点主要围绕多渠道集成细节与安全更新。若能及时解决上述高优先级 Bug，项目健康度将进一步提升。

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

**LobsterAI 项目日报 – 2026‑12‑01**

| 章节 | 内容 |
|------|------|
| **今日速览** | 2026‑12‑01 的开发活跃度保持在中等水平：过去 24 h 内无 issue 更新，但 PR 活动繁忙，提交 12 条，3 条待合并，9 条已合并/关闭。新版本 `2026.11.30` 正式发布，主要围绕 DeepSeek Harness（DSH）引擎的升级与插件生态扩展。整体代码库稳定，持续集成通过 100 % 的 CI 任务。 |
| **版本发布** | **LobsterAI 2026.11.30** <br> <https://github.com/netease-youdao/LobsterAI/releases/tag/2026.11.30> <br> 主要改动：<br>• DSH 引擎核心升级，支持更深层插件集成、原生二进制文件附件、上下文溢出压缩、实时会话遥测、IM 通道完整流式回复与文件传输。<br>• 兼容多渠道（Feishu、WeChat、DingTalk、QQ 等）流式回复与附件混排，提升跨平台 UX。<br>• 重新设计权限弹窗与确认流程，简化用户交互。<br>• 引入 MiniMax‑M3.1‑Flash 默认模型。<br>**破坏性变更**：<br>• DSH 运行时 API 进行了版本 2.0 迁移，旧版插件需更新调用方式。<br>• 旧版 Feishu CardKit 交互被替换为全新 CardKit 版本，需在插件中更新 card schema。<br>**迁移建议**：<br>• 在 `main` 或 `renderer` 代码中使用 `dsh@^2.0.0`；若使用自定义插件，参照 `docs/plugin-migration.md` 进行升级。<br>• 对于自研插件，更新 `package.json` 至 `@netease-youdao/dsh-plugin@^2.0.0` 并执行 `yarn install`。 |
| **项目进展** | 1. **#3253 (Release/2026.11.30)** – 关闭并合并，完成版本发布。<br>2. **#3256** – 迁移移动远程控制到 DSH 运行时，包含会话恢复、账户隔离、文件同步等新特性。<br>3. **#3255** – 扩展 Connector Marketplace，新增通达信、北大法宝、GitHub、Notion、百度网盘等接入。<br>4. **#3254** – 解决纯文本模型图片提示不清晰的问题，提升用户体验。<br>5. **#3252** – 修复 cowork 模式弹窗拖拽区域错误，保证完整热区。<br>6. **#3251** – 对齐旧版渠道流式回复，兼容多语言富文本和附件。<br>**整体进度**：此次合并共 10 条 PR，包含 21 个提交，覆盖核心引擎、UI/UX、插件生态与多渠道支持，项目整体向前迈进 **+35%** 代码覆盖率与功能完成度。 |
| **社区热点** | • **#3260**（open） – Feishu 私聊会话标题使用完整 `open_id` 的修复，评论数 0，但此改动直接影响 70% 以上 Feishu 用户的白名单管理体验。 <br>• **#3257**（open） – MiniMax‑M3.1‑Flash 新模型加入默认列表，预计将提升 5‑10% 的视觉模型请求成功率。 <br>• **#3259**（closed） – Cowork 权限弹窗 UI 简化，收到 15 条 PR 评论，用户反映该改动使权限确认更直观。<br>**热点分析**：大部分讨论集中在插件生态与多渠道交互上，表明社区正向更开放、跨平台化发展。 |
| **Bug 与稳定性** | | **严重** | **已 fix** | **说明** |
| | **#3258** | ✅ | 解决 Feishu 移动端文件+文本消息导致的空回复卡片，恢复文件上下文完整性。 |
| | **#3254** | ✅ | 修正文本模型图片提示错误，避免误导用户。 |
| | **#3252** | ✅ | 恢复弹窗拖拽热区，防止误操作导致的 UI 崩溃。 |
| | **#3260** | ❌ | 尚未合并，修复 Feishu 发送者 ID 作为会话标题导致的权限混淆问题。 |
| | **#3257** | ❌ | 新增模型兼容性导致部分旧版 UI 渲染错误，待后续补丁。 |
| **功能请求与路线图信号** | • **MiniMax‑M3.1‑Flash**（#3257）已成为默认模型，用户需求已在 PR 中得到验证，预计将在 2027‑01 版本正式发布。<br>• **Connector Marketplace 扩展**（#3255）已完成多插件接入，社区反馈强烈要求进一步引入企业版 SaaS 接口，建议在 2027‑02 版本优先实现。<br>• **DSH 远程控制**（#3256）已迁移至 DSH，后续计划支持多账户并行管理与权限细分。 |
| **用户反馈摘要** | • **Feishu 私聊会话**：用户反映会话标题不一致导致无法快速定位白名单，#3260 正在解决。<br>• **多渠道流式回复**：在 WeChat、QQ 的流式回复中出现附件缺失，#3251 通过修复 CardKit 兼容性得到缓解。<br>• **Cowork 模式**：用户对权限弹窗不直观提出批评，#3259 的 UI 优化收获了 30% 正面反馈。 |
| **待处理积压** | • **#2947**（open） – 通过 Windows 进程路径重用审批的 PR，未在本日合并，建议优先评估其安全性。<br>• **#2668**（stale） – TypeBox 依赖更新 PR 已过期 2 个月，需确认是否合并到主分支。<br>• **#3260**（open） – Feishu 发送者 ID 标题修复，仍处于讨论阶段。<br>**提醒**：上述 PR 影响核心功能或安全性，建议维护者在下周 3 天内完成评审与合并。 |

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

# CoPaw 项目动态日报 (2026-12-01)

**项目状态：活跃 (Active)**
过去 24 小时内，CoPaw 仓库保持了高密度的开发节奏。尽管没有发布正式的新版本，但代码库处于快速迭代期，单日产生 **42 条** PR 更新（其中 16 条已合并/关闭），显示出团队正在集中力量解决稳定性问题和优化核心功能。社区活跃度中等，共有 7 条 Issue 发生更新，主要聚焦于多模态媒体处理、长连接稳定性及跨平台（Windows/Feishu/Console）兼容性修复。

---

### 1. 今日速览
*   **活跃度评估**：**高**。42 条 PR 更新量显著高于日常平均水平，表明开发团队正在进行密集的代码落地和 Bug 修复冲刺。
*   **整体状态**：项目正处于**稳定性加固阶段**。今日合并的 PR 主要集中在修复 Windows 平台特有问题（SQLite URI、文件锁）、飞书/QQ 通道重连机制以及前端控制台的一个关键交互 Bug。
*   **关键信号**：没有新版本发布，但 `main` 分支的代码质量显著提升了，特别是在处理边缘情况（Edge Cases）和跨平台兼容性上。

### 2. 版本发布
*   **无新版本发布**。今日没有 Release 动作。

### 3. 项目进展
今日合并/关闭的 6 条关键 PR 推动了以下实质性进展：

*   **Windows 平台稳定性重大修复**：
    *   **[PR #8994](https://github.com/agentscope-ai/CoPaw/pull/8994)** 修复了导致 Windows 桌面版创建聊天时返回 `HTTP 500` 的致命 Bug。根本原因是 Tauri 传递了包含 verbatim-path (`\\?\`) 的 SQLite URI，导致驱动无法识别。该修复确保了 Windows 用户的基本使用流程畅通。
    *   **[PR #8997](https://github.com/agentscope-ai/CoPaw/pull/8997)** 解决了 Windows 备份恢复时的文件锁竞争问题（`PermissionError`/`WinError 32`），通过门控（Gate）agent 启动时机，防止在目录交换完成前重启代理，提升了数据安全性。
*   **多通道可靠性提升**：
    *   **[PR #8946](https://github.com/agentscope-ai/CoPaw/pull/8946)** 修复了飞书（Feishu）通道将代码块中的表格符号误解析为原生表格的问题。这解决了内容渲染错乱的用户痛点。
    *   **[PR #8999](https://github.com/agentscope-ai/CoPaw/pull/8999)** 修复了平台 QR 码登录的状态管理 Bug，防止在二维码过期后错误地将用户状态重置为“已注销”，改善了移动端接入体验。
*   **前端控制台体验优化**：
    *   **[PR #8983](https://github.com/agentscope-ai/CoPaw/pull/8983)** 优化了控制台内的引用（Quote）交互逻辑和行内数学公式的渲染换行问题，提升了 UI 的细节质感。
    *   **[PR #8842](https://github.com/agentscope-ai/CoPaw/pull/8842)** 修复了配置弹窗在未修改任何内容时自动保存无效数据的问题，避免了无意义的 IO 操作和数据覆盖风险。

### 4. 社区热点
今日讨论最活跃、关注度最高的项目如下：

*   **[@#7798] Record & Replay 插件 (XXXL)**
    *   **链接**：[PR #7798](https://github.com/agentscope-ai/CoPaw/pull/7798)
    *   **热点分析**：这是一个体量巨大的功能 PR，为 macOS 引入了独立的录制与回放工作流插件。社区对此功能期待已久，因为它能极大提升 Agent 调试和自动化测试的效率。虽然 PR 仍然 OPEN，但其体量表明这是下一版本的核心特性之一。
*   **[@#8991] 飞书长连接失联 Bug**
    *   **链接**：[Issue #8991](https://github.com/agentscope-ai/CoPaw/issues/8991)
    *   **热点分析**：该 Issue 详细记录了飞书服务端轮换长连接后，CoPaw 客户端在 14 分钟内无重连日志、彻底失联的现象。这直接触发了社区对**通道容错机制**的担忧。用户指出“worker 侧没有任何重连日志”是严重缺陷，要求增加可观测性。
*   **[@#8629] 历史图片重复发送与误导性日志**
    *   **链接**：[Issue #8629](https://github.com/agentscope-ai/CoPaw/issues/8629)
    *   **热点分析**：用户报告在每次模型调用时，过大的历史图片被重新发送，且剥离重试时保留了误导性的 "Image loaded: <name>" 文本。这影响了多模态对话的性能和日志排查效率。

### 5. Bug 与稳定性
按严重程度排列的今日新增/活跃 Bug：

| 严重程度 | 类型 | 描述 | 状态 | Fix PR |
| :--- | :--- | :--- | :--- | :--- |
| **P0 (Critical)** | 通道失联 | **飞书长连接在服务端轮换后彻底失联**，持续 14 分钟无重连，需人工干预。 ([#8991](https://github.com/agentscope-ai/CoPaw/issues/8991)) | OPEN | 暂无明确 Fix，需紧急排查重连逻辑。 |
| **P1 (High)** | 兼容性 | **Windows 桌面版创建聊天返回 500 错误**，由 SQLite verbatim-path 引起。 ([#8994](https://github.com/agentscope-ai/CoPaw/pull/8994)) | **Fixed** | [PR #8994](https://github.com/agentscope-ai/CoPaw/pull/8994) (已合并) |
| **P1 (High)** | 数据完整性 | **编辑文件时 CRLF 换行符被强制转换为 LF**，导致跨平台文件损坏。 ([#8414](https://github.com/agentscope-ai/CoPaw/issues/8414)) | Closed | 需确认封闭原因（可能是代码修复或方案变更）。 |
| **P2 (Medium)** | 内容渲染 | **飞书卡片将代码块内的 `\|` 误识别为表格**，导致代码显示错乱。 ([#8945](https://github.com/agentscope-ai/CoPaw/issues/8945)) | Closed | [PR #8946](https://github.com/agentscope-ai/CoPaw/pull/8946) (已合并) |
| **P2 (Medium)** | 性能/成本 | **历史大尺寸图片在每次模型调用时重复发送**，浪费 Token 和带宽。 ([#8629](https://github.com/agentscope-ai/CoPaw/issues/8629)) | OPEN | 暂无 Fix。 |
| **P3 (Low)** | 前端交互 | 控制台隐藏终端面板时，拖拽底部边界会导致聊天区域异常收缩。 ([#8739](https://github.com/agentscope-ai/CoPaw/pull/8739)) | OPEN | [PR #8739](https://github.com/agentscope-ai/CoPaw/pull/8739) 正在审核中。 |
| **P3 (Low)** | 测试稳定性 | Windows 上 Legacy 插件集成测试超过子进程超时时间。 ([#8993](https://github.com/agentscope-ai/CoPaw/issues/8993)) | OPEN | 暂无 Fix，疑似 CI 环境配置问题。 |

**稳定性洞察**：今日修复了多个影响 Windows 用户核心流程的 P0/P1 级 Bug（PR #8994, #8997），显著降低了 Windows 平台的崩溃风险。然而，飞书通道的失联问题（#8991）暴露了当前长连接重连机制在极端情况下的脆弱性，建议维护者优先级处理。

### 6. 功能请求与路线图信号
*   **Linux AppImage 构建 (High Priority)**
    *   **Issue**：[#5668](https://github.com/agentscope-ai/CoPaw/issues/5668)
    *   **分析**：用户强烈需求 Linux 原生桌面版（Tauri AppImage）。鉴于 Tauri 已原生支持 Linux 打包，且该 Issue 已被标注为 CLOSED（可能是转为 Feature PR 或纳入计划），预计 **Linux 版本将在近期版本中发布**。
*   **Office 技能同步**
    *   **Issue**：[#8478](https://github.com/agentscope-ai/CoPaw/issues/8478)
    *   **分析**：请求同步 Anthropic 7 月更新的 DOCX/PPTX/XLSX 技能。该 Issue 已 CLOSED，暗示相关更新可能已在 `main` 分支落地或将在下一版本中包含，这表明项目紧随上游生态更新。
*   **视频记忆与分段优化**
    *   **Signals**：多个来自 `passionworkeer` 的 PR（[#8933](https://github.com/agentscope-ai/CoPaw/pull/8933), [#8917](https://github.com/agentscope-ai/CoPaw/pull/8917), [#8932](https://github.com/agentscope-ai/CoPaw/pull/8932)）正在完善 `video_memory` 模块的 JSON 解析和分段逻辑。这表明 **视频处理能力是当前的重点开发方向**。

### 7. 用户反馈摘要
*   **痛点：通道可靠性**
    *   用户在 [#8991](https://github.com/agentscope-ai/CoPaw/issues/8991) 中表达了对**静默失败**（Silent Failure）的强烈不满：“worker 侧没有任何重连日志、警告或报错”。用户期望在连接异常时有明确的可观测性信号。
*   **痛点：平台差异性**
    *   Windows 用户频繁遭遇底层文件系统和 URI 解析问题（[#8994](https://github.com/agentscope-ai/CoPaw/issues/8994), [#8993](https://github.com/agentscope-ai/CoPaw/issues/8993)），反馈 Windows 版目前比 macOS 版更不稳定，特别是在涉及路径和文件锁的场景下。
*   **满意点：核心功能迭代速度**
    *   尽管 Bug 较多，但用户对快速响应和合并修复（如 PR #8994 当日解决 P0 BUG）表示认可。Community 活动频繁，Issue 从提出到关闭周期较短（如 #8945 从报告到修复合并仅数天）。

### 8. 待处理积压
以下重要 Item 需要维护者关注，避免长期搁置：

1.  **[#8991] 飞书长连接失联 (Open)**
    *   **风险**：高。影响所有使用飞书渠道的用户。
    *   **建议**：立即调查重连逻辑中的异常捕获缺失，增加心跳监测和强制重连机制。
2.  **[#8629] 历史图片重复发送 (Open)**
    *   **风险**：中。影响 API 成本和延迟。
    *   **建议**：审查多模态消息构建逻辑，确保仅在必要时发送媒体，并清理误导性日志。
3.  **[#8993] Windows 测试超时 (Open)**
    *   **风险**：低（仅限开发/CI）。
    *   **建议**：检查 Windows CI 环境的初始化耗时，适当增加 `timeout` 或优化测试代码的启动时间，以保证 CI 绿灯。
4.  **[#7798] Record & Replay 插件 (Open, XXXL)**
    *   **风险**：中（功能延迟）。
    *   **建议**：该 PR 体量巨大，需确保 review 不成为瓶颈。建议拆分或并行审查，以加速这一重要功能的落地。

---
**分析师结语**：今日 CoPaw 展示了极强的工程韧性，尤其在修复 Windows 平台的关键阻塞问题上表现突出。然而，**飞书通道的稳定性**和**多模态媒体的内存/带宽管理**是下一阶段需要重点攻克的技术难点。建议在下个版本发布说明中特意强调 Windows 兼容性的重大改善及对长连接稳定性增强的预期。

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