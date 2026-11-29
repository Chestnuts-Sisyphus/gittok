# AI 开源趋势日报 2026-11-29

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-11-29 00:56 UTC

---

# AI 开源趋势日报（2026-11-29）

---

## 1. 今日速览

今日 AI 开源社区展现出高度一致的演进方向：**AI Agent 正在从“通用的对话助手”快速迈向“模块化、特种化与工程化的基础设施”**。

最突出的动向在于 **Agent Harness（智能体框架/载体）与 Agent Skills（技能包）** 的集中爆发——以 `Claude-BugHunter`（今日飙升 +1367 stars）和 `superpowers` 为代表，开发者们不再满足于单体 Agent，而是通过统一的技能规范（如 MCP 协议）赋予 Agent 攻防红队、代码架构图谱生成、UI/图表设计乃至手机控制等专业能力。此外，旨在降低 Token 消耗、提升工具调用准确率的“上下文图谱与压缩工具”也成为了社区探索的热点。

---

## 2. 各维度热门项目

### 🔧 AI 基础工具与生态扩展（CLI、MCP、技能规范）

- **[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)**
  - **Stars**: ⭐27,347 (今日 +1,367)
  - **简介**: 针对 Claude Code 的网络安全红队攻防与漏洞挖掘技能包，内含 85 项 Skill、16 个斜杠命令及 681 种已知漏洞模式，引领了特种 Agent 技能包的爆发。

- **[google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)**
  - **Stars**: ⭐13,917 (今日 +293)
  - **简介**: Google Labs 推出的标准 Agent Skill 库，适配 Stitch MCP 服务器，可无缝对接 Gemini CLI、Claude Code 及 Cursor 等多种 Coding Agent。

- **[colbymchenry/codegraph](https://github.com/colbymchenry/codegraph)**
  - **Stars**: ⭐79,075 (今日 +170)
  - **简介**: 为 Claude Code、Cursor、OpenCode 等 Agent 打造的预索引代码知识图谱工具，能通过本地 AST 解析减少 100% 不必要的工具调用与 Token 浪费。

- **[JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)**
  - **Stars**: ⭐123,538
  - **简介**: 针对 Coding Agent 的本地代理与 Token 极致压缩工具，“精简提炼 Agent 输出”，显著缩减大模型上下文开销。

---

### 🤖 AI 智能体与工作流（Agent Harness、自动化）

- **[obra/superpowers](https://github.com/obra/superpowers)**
  - **Stars**: ⭐329,151 (今日 +819)
  - **简介**: 当前社区极具影响力的 Agent 技能与软件开发方法论框架，致力于建立可复用的 Agentic 工作流规范。

- **[affaan-m/ECC](https://github.com/affaan-m/ECC)**
  - **Stars**: ⭐312,506 (今日 +700)
  - **简介**: Agent Harness 性能优化系统，针对 Claude Code、Codex、OpenCode 等平台提供技能、本能（Instincts）、记忆与安全管理。

- **[HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)**
  - **Stars**: ⭐67,560 (今日 +561)
  - **简介**: 香港大学数据科学实验室开源项目，旨在将任何传统软件转化为“Agent 原生”可调用的 CLI 接口。

- **[anomalyco/opencode](https://github.com/anomalyco/opencode)**
  - **Stars**: ⭐229,814 (今日 +250)
  - **简介**: 高度自由且开源的全功能 Coding Agent 终端工具，正在成为商业化 Coding 工具（如 Cursor）的主要开源替代品。

- **[phone-harness/phone-harness](https://github.com/phone-harness/phone-harness)**
  - **Stars**: ⭐6,343 (今日 +211)
  - **简介**: 让 Agent 接管并自动化控制移动智能手机的轻量级 Harness 框架。

---

### 📦 AI 应用与场景化解决方案

- **[zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)**
  - **Stars**: ⭐18,142 (今日 +513)
  - **简介**: 本地优先的开源 AI 视频剪辑工具与 MCP 服务，将长播客/访谈一键自动提取高光切片并生成多平台文案与字幕。

- **[cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design)**
  - **Stars**: ⭐74,947 (今日 +495)
  - **简介**: 专为 AI Coding Agent 设计的出版级矢量图表设计系统，包含 52 种图表类型，摆脱粗糙的 Mermaid 图表生成。

- **[mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)**
  - **Stars**: ⭐76,876 (今日 +513)
  - **简介**: Agent 专属的全网信息深度研究 Skill，可跨 Reddit、X、YouTube、HN 及 Polymarket 进行多源信息综合归纳。

- **[Tracer-Cloud/opensre](https://github.com/Tracer-Cloud/opensre)**
  - **Stars**: ⭐16,424 (今日 +272)
  - **简介**: 专注于 CI/CD 流程稳定性与故障自动排查恢复的开源 SRE Agent。

---

### 🧠 大模型训练与微调

- **[jingyaogong/minimind](https://github.com/jingyaogong/minimind)**
  - **Stars**: ⭐72,575 (今日 +395)
  - **简介**: 极低门槛的大模型教学项目，支持开发者在 2 小时内从零开始训练出一个 64M 参数的极简 LLM，适合快速理解模型底层。

- **[p-e-w/heretic](https://github.com/p-e-w/heretic)**
  - **Stars**: ⭐43,740 (今日 +207)
  - **简介**: 机制独特的“无训练”语言模型输出修正工具，可通过干预 Logit 消除模型的安全审查过度、谄媚性（Sycophancy）及废话（Slop）。

---

### 🔍 RAG、知识库与数据基础设施

- **[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)**
  - **Stars**: ⭐212,327 (今日 +717)
  - **简介**: 专门为 AI Agent 打造的网页检索与数据抓取 API，单接口集成 550+ 数据源，构建 Agent 外部知识基础设施。

- **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)**
  - **Stars**: ⭐154,629
  - **简介**: 将代码库、文档、SQL Schema 及 PDF 转化为可查询知识图谱的 Agent 插件，极大提升复杂项目下的 RAG 检索精准度。

- **[microsoft/markitdown](https://github.com/microsoft/markitdown)**
  - **Stars**: ⭐198,874 (今日 +133)
  - **简介**: 微软开源的高效文档转 Markdown 工具，是 RAG 数据预处理链条中的标准数据转换组件。

---

## 3. 趋势信号分析

1. **从“Agent 框架”全面转向“Agent Harness 与 Skill 标准”**
   社区讨论的技术重心已从“如何写一个简单的 ReAct Agent”转移到“如何为现有头部 Agent（如 Claude Code, Cursor, OpenCode）编写可移植的 **Skill / Tool**”。以 `google-labs-code/stitch-skills` 和 `obra/superpowers` 为代表的项目正推动 Agent 技能规范的标准化（如 MCP 增强版）。

2. **代码级上下文（Context）优化与“ Token 降本增效”成为刚需**
   随着 Agent 工具调用频次增加，上下文爆满和 Token 费用高企成为痛点。今日榜单中 `colbymchenry/codegraph`、`JuliusBrussee/caveman` 以及 `Graphify` 的高热度表明：通过本地确定性 AST 解析、图谱索引及 Proxy 代理过滤无用信息，是当前解决大模型上下文滥用的主要技术路线。

3. **垂直领域特种 Agent 呈现出极强的爆发力**
   `Claude-BugHunter` 单日大涨超 1300 stars，证明了**安全红队攻防**这一垂直领域对 AI Agent 的强烈诉求。通用 LLM 正在通过特种知识库/提示词组合快速转化为具备实战能力的专用安全工具。

---

## 4. 社区关注热点

- 🛡️ **[Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)**：网络安全从业者与 Agent 开发者必看，展示了如何将数百种实战漏洞模式提炼为 Agent 可调用的规范化技能。
- ⚙️ **[HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)**：关注工具调用的开发者值得研究，它探讨了如何将任意复杂 GUI/桌面软件封装为适合 Agent 操控的命令行接口。
- 📉 **[colbymchenry/codegraph](https://github.com/colbymchenry/codegraph)** 与 **[caveman](https://github.com/JuliusBrussee/caveman)**：Coding Agent 深度用户建议关注，能显著降低 Cursor/Claude Code 的 Token 账单并提高推理效率。
- 🎬 **[zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)**：多媒体 AI 应用的标杆，结合了 MCP 服务与本地大模型，为长视频切片与短视频自动化创作提供了完备的自建方案。

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*