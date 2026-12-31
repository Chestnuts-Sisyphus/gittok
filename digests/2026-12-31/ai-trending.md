# AI 开源趋势日报 2026-12-31

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-31 00:44 UTC

---

# 🚀 GitHub AI 开源趋势日报 | 2026-12-31

---

## 1. 今日速览

今日开源社区呈现出**“Agent 技能生态（Agent Skills / MCP）全面爆发”**与**“Agent 专用基础设施快速成熟”**两大核心趋势。基于 Claude Code、Cursor、Codex 等 Coding Agent 的扩展插件与技能库（如 `cursor/plugins`、`mattpocock/skills`）占据了热榜半壁江山。同时，AI 智能体正快速切入网络安全渗透（`Decepticon`、`ARTEX`）、创意游戏生成（`agent-sprite-forge`）和多媒体剪辑等专业垂直领域；针对 Agent 的防关联浏览器和数据抓取基础设施也成为了开发者关注的新热点。

---

## 2. 各维度热门项目

### 🔧 AI 基础工具（框架、SDK、推理引擎、开发工具、CLI）

*   [cursor/plugins](https://github.com/cursor/plugins)
    *   **Stars**: ⭐32,672（今日 +2,574）
    *   **说明**: Cursor 官方推出的插件规范与标准插件库，标志着 IDE 智能体生态正在走向标准化与模块化扩展。
*   [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute)
    *   **Stars**: ⭐98,088（今日 +367）
    *   **说明**: 聚合 500+ 模型提供商（含 78 家免费通道）的统一 OpenAI 兼容 API 路由网关，支持智能降级、Token 压缩与配额管理。
*   [pingdotgg/t3code](https://github.com/pingdotgg/t3code)
    *   **Stars**: ⭐118,467（今日 +1,488）
    *   **说明**: 支持跨设备（电脑/手机）远程控制 Claude Code、Codex 等 AI 编程智能体的跨平台操作界面。
*   [yushui2022/Moltskin-Browser](https://github.com/yushui2022/Moltskin-Browser)
    *   **Stars**: ⭐2,808（今日 +520）
    *   **说明**: 基于 Patch 版 Chromium 的开源防关联指纹浏览器，专门用于为 AI Agent（Claude、Codex、MCP）提供独立的运行环境与代理配置。
*   [pbakaus/impeccable](https://github.com/pbakaus/impeccable)
    *   **Stars**: ⭐134,005（今日 +1,065）
    *   **说明**: 针对 Coding Agent 的设计规范指导工具，帮助 Agent 在生成前端代码时消除“AI 味（AI Slop）”，输出经过高标准审查的 UI/UX。

### 🤖 AI 智能体/工作流（Agent 框架、自动化、多智能体）

*   [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
    *   **Stars**: ⭐278,222（今日 +776）
    *   **说明**: Nous Research 开源的高自由度自主智能体框架，具备随着用户使用体验和经验不断增长的能力。
*   [bytedance/deer-flow](https://github.com/bytedance/deer-flow)
    *   **Stars**: ⭐87,826（今日 +329）
    *   **说明**: 字节跳动开源的长流程 SuperAgent 框架，内置沙盒环境、记忆系统、工具链与子 Agent 协调机制。
*   [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)
    *   **Stars**: ⭐32,092（今日 +2,052）
    *   **说明**: 面向红队网络安全攻防的自主黑客 Agent，能够全自动执行渗透测试任务。
*   [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)
    *   **Stars**: ⭐59,783（今日 +1,678）
    *   **说明**: 支持私有化部署、跨模型的开源自主渗透测试 Agent 系统，提供证据留痕式的攻防报告。
*   [obra/superpowers](https://github.com/obra/superpowers)
    *   **Stars**: ⭐346,127（今日 +541）
    *   **说明**: 一套针对 Agentic 软件工程的技能框架与开发规范，系统化指导 AI Agent 进行高质量软件研发。

### 📦 AI 应用（具体应用产品、垂直场景解决方案）

*   [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)
    *   **Stars**: ⭐14,768（今日 +2,326）
    *   **说明**: 能够将自然语言需求直接转换为 2D 游戏素材（角色、动作、地图）乃至在浏览器中直接可玩的完整小游戏的 Agent 技能工具。
*   [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)
    *   **Stars**: ⭐117,060（今日 +715）
    *   **说明**: HeyGen 开源的 AI 视频编辑框架，允许用户通过 Claude Code 或 Codex 编写 HTML 并直接渲染生成 MP4 视频。
*   [jub0t/Concat](https://github.com/jub0t/Concat)
    *   **Stars**: ⭐30,810（今日 +308）
    *   **说明**: 支持 Model Context Protocol (MCP) 协议的开源 CapCut（剪映）替代方案，可由 AI 智能体直接调用编辑视频。
*   [shinyobjectz/raea](https://github.com/shinyobjectz/raea)
    *   **Stars**: ⭐8,776（今日 +1,489）
    *   **说明**: 基于 Solid 和 Three.js 的“Render Anything Engine”，利用本地 GPU 响应 AI 指令渲染动态图形、3D 和游戏。

### 🧠 大模型/训练（模型权重、训练框架、微调工具）

*   [OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM)
    *   **Stars**: ⭐46,708（今日 +495）
    *   **说明**: 面向多语言语音生成、创意声音设计与高保真声音克隆的 Tokenizer-Free 语音大模型。
*   [togg53192-cmd/jailbreaks](https://github.com/togg53192-cmd/jailbreaks)
    *   **Stars**: ⭐32,953（今日 +1,164）
    *   **说明**: 社区收集的 LLM 越狱（Jailbreak）提示词研究集合，常用于 LLM 对齐安全测试与红队评估。
*   [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)
    *   **Stars**: ⭐110,797
    *   **说明**: 从零开始基于 PyTorch 实现类 ChatGPT 大语言模型的权威开源教学指南。

### 🔍 RAG/知识库（向量数据库、检索增强、知识管理）

*   [infiniflow/ragflow](https://github.com/infiniflow/ragflow)
    *   **Stars**: ⭐97,209（今日 +635）
    *   **说明**: Agent 原生的数据库与 RAG 引擎，演进为涵盖复杂文档理解与上下文基础设施的综合解决方案。
*   [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)
    *   **Stars**: ⭐131,248（今日 +1,318）
    *   **说明**: 赋予 AI Agent 联网能力的 CLI 工具，免 API 费用直连抓取/检索 Twitter、Reddit、YouTube、Bilibili 和小红书等平台数据。
*   [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)
    *   **Stars**: ⭐226,391（今日 +515）
    *   **说明**: 专为 Agent 打造的高效网页数据抓取与知识清洗基础设施，将网页转化为结构化 Context。
*   [opendatalab/MinerU](https://github.com/opendatalab/MinerU)
    *   **Stars**: ⭐89,721（今日 +403）
    *   **说明**: 将复杂的 PDF 和 Office 文档高保真转换为 Agent 易读的 Markdown/JSON 格式的数据提取工具。
*   [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)
    *   **Stars**: ⭐167,178
    *   **说明**: 可将任意代码库、SQL Schema 和文档转化为局部确定性知识图谱的 CLI/Skill 工具，方便 Coding Agent 进行精确架构诊断。

---

## 3. 趋势信号分析

1.  **Agent 生态由“应用构建”转向“技能（Skills）与环境标准化”**：
    从今日榜单来看，开发者关注的焦点正在从单纯的“构建一个 Agent”转向“为现有主导 Agent（如 Claude Code, Cursor, Codex）编写扩展技能”。无论是规范库 `cursor/plugins`，还是具体的工程/营销技能包（`mattpocock/skills`、`marketingskills`），都表明 MCP 与 Agent Skill 正在建立类似 HTTP 或 Npm 的标准协议体系。

2.  **黑客与攻防 Agent 正式进入高热度实用阶段**：
    红队渗透测试 Agent（`Decepticon` 与 `ARTEX`）双双进入今日 Trending 榜前列且日增 Star 均突破 1500+。这表明 AI 智能体在具备了环境交互、工具调用和代码生成能力后，在网络安全这一高度结构化但又需要复杂规划的领域取得了实质性突破。

3.  **Agent 专属基础设施的兴起**：
    传统的抓取与浏览工具并非为 Agent 设计，而今日热榜中的 `Moltskin-Browser`（Agent 专用指纹浏览器）与 `Agent-Reach`（零 API 费

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*