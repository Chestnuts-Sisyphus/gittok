# AI 开源趋势日报 2026-12-09

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-09 04:26 UTC

---

# AI 开源趋势日报 (2026-12-09)

---

## 1. 今日速览

今日 GitHub AI 领域呈现出极为显著的**“Agent Skill（智能体技能扩展）与 Harness（调优环境）爆发”**趋势。以 Claude Code、Cursor、Codex 等终端 Agent 为核心的配套生态正在加速成熟：`icm-architect`、`ECC`、`archify` 等 Agent 技能与调优工具今日单日 Star 均突破千级。在推理层，跨 GPU/RAM/SSD 的异构硬件分层推理引擎 `magnitude` 以及针对 NVIDIA Blackwell 芯片专属优化的本地 C++ 推理引擎 `basalt` 表现亮眼，标志着端侧与最新硬件性能榨取的双向突破。

---

## 2. 各维度热门项目

### 🔧 AI 基础工具
*推理引擎、开发基建、CLI、Agent 基础设施*

- [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude)
  ⭐ 13,396（今日 +1,409）
  **一句话说明**：跨 GPU、内存与 SSD 分级分配模型的开源推理引擎，让普通 PC/Mac (Apple Silicon/NVIDIA/AMD/Intel) 均能流畅运行大型模型。
- [affaan-m/ECC](https://github.com/affaan-m/ECC)
  ⭐ 319,651（今日 +1,192）
  **一句话说明**：专门面向 Claude Code、Codex、Cursor 等工具的 Agent Harness 性能优化与安全/记忆管理系统。
- [jesdga95/basalt](https://github.com/jesdga95/basalt)
  ⭐ 4,680（今日 +618）
  **一句话说明**：专为 NVIDIA Blackwell 架构进行底层调优的高性能 C++ 本地 LLM 推理引擎。
- [jackwener/OpenCLI](https://github.com/jackwener/OpenCLI)
  ⭐ 32,858（今日 +575）
  **一句话说明**：将任意网站转为 CLI 工具，并为 AI Agent（MCP / Cursor 等）提供浏览器自动化与登录态复用支持。
- [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)
  ⭐ 62,341（今日 +398）
  **一句话说明**：Chrome 官方推出的 DevTools MCP 协议组件，直接为编码 Agent 接入网页调试与分析能力。
- [trycua/cua](https://github.com/trycua/cua)
  ⭐ 35,161（今日 +235）
  **一句话说明**：大规模 Computer Use 2.0 基础基建，提供开源驱动、跨操作系统沙箱及 AI 交互评估基准。

### 🤖 AI 智能体/工作流
*Agent 框架、自动化、Agent 技能与生态*

- [RinDig/icm-architect](https://github.com/RinDig/icm-architect)
  ⭐ 10,157（今日 +1,709）
  **一句话说明**：将任意业务逻辑或既有目录架构自动重构设计为标准 ICM 智能体工作区架构的 Agent Skill。
- [tt-a1i/archify](https://github.com/tt-a1i/archify)
  ⭐ 106,401（今日 +1,148）
  **一句话说明**：面向 Claude Code / Cursor 等的 Agent Skill，可将代码库或想法一键生成交互式架构图与 PR 讲解视频。
- [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)
  ⭐ 118,816（今日 +748）
  **一句话说明**：零 API 费用赋能 AI Agent 检索与阅读全网主流社交媒体（Twitter、B站、小红书、Reddit 等）数据的 CLI 工具。
- [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)
  ⭐ 9,292（今日 +714）
  **一句话说明**：专注于网络安全红队演练的自主渗透测试与对抗 AI Agent。
- [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills)
  ⭐ 51,172（今日 +136）
  **一句话说明**：集成 3,000+ 可复用 Agent 技能的标准仓库，支持 CLI、MCP 和多 Agent 终端插件联动。

### 📦 AI 应用
*垂直场景解决方案、智能终端与工具*

- [thesysdev/openui](https://github.com/thesysdev/openui)
  ⭐ 21,689（今日 +1,187）
  **一句话说明**：生成式 UI（Generative UI）的开放标准框架，致力于统一 AI 实时界面渲染协议。
- [alibaba/open-code-review](https://github.com/alibaba/open-code-review)
  ⭐ 58,976（今日 +278）
  **一句话说明**：阿里开源的混合架构代码审查系统，结合确定性静态 Pipeline 与 LLM Agent 进行精确行级 Code Review。
- [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis)
  ⭐ 76,927（今日 +249）
  **一句话说明**：LLM 驱动的多市场股票智能分析系统，支持多源行情整合、自动决策看板与零成本定时推送。

### 🧠 大模型/训练
*训练框架、微调工具、模型运行与全栈部署*

- [unslothai/unsloth](https://github.com/unslothai/unsloth)
  ⭐ 82,595（今日 +465）
  **一句话说明**：轻量级 LLM 与扩散模型本地训练/推理工具，已全面支持 Qwen4、DeepSeek-V4.1、Gemma 4 等新模型微调。
- [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)
  ⭐ 109,736
  **一句话说明**：使用 PyTorch 从零逐步实现类 ChatGPT 语言模型的权威教学与实现仓库。

### 🔍 RAG/知识库
*图检索、向量知识库与代码库结构化*

- [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)
  ⭐ 158,719
  **一句话说明**：将代码库、AST、SQL 架构及文档一键转化为 Agent 可查询知识图谱的底层 RAG 增强 Skill。
- [langgenius/dify](https://github.com/langgenius/dify)
  ⭐ 162,696
  **一句话说明**：支持丰富模型与 RAG 检索管线编排的生产级 Agentic 工作流开发平台。

---

## 3. 趋势信号分析

1. **Coding Agent 从“基础框架竞争”转向“Skill/Harness 插件生态爆发”**：
   今日热榜中，针对 Claude Code、Cursor、Codex、Gemini CLI 等 Agent 终端的拓展 Skill 占据极高比例（如 `icm-architect`、`archify`、`ECC`、`agentic-awesome-skills`）。开发者正致力于为 Agent 补充“看懂架构图”、“精准提取代码上下文”、“多平台数据抓取”等定制技能。
2. **硬件降本与新计算架构并行**：
   一方面

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*