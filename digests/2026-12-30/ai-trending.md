# AI 开源趋势日报 2026-12-30

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-30 01:00 UTC

---

# AI 开源趋势日报（2026-12-30）

---

## 1. 今日速览

今日 GitHub AI 开源榜单呈现出**“Agent Harness 生态化”**与**“AI 网络安全渗透自动化”**两大爆发趋势：
1. 以 **Claude Code** 和 **Codex** 为核心的 Agent Harness 工具链（控制端、Skill 插件、防关联浏览器及性能优化器）全线爆发，开发者正在快速搭建围绕编码 Agent 的基础设施。
2. **AI 网络攻防与红队渗透 Agent**（如 `Decepticon`、`ARTEX` 及 Cloudflare 的安全审计 Skill）今日获得极高星数增长，AI 在安全领域的自主执行能力正走向实用化。
3. 文档解析与全网感知工具（`Agent-Reach`、`MinerU`）持续火热，AI Agent 获取外部环境数据与非结构化知识的门槛被大幅降低。

---

## 2. 各维度热门项目

### 🔧 AI 基础工具
* [affaan-m/ECC](https://github.com/affaan-m/ECC)
  * **Stars**: 331,748 (今日 +774)
  * **一句话说明**: 专为 Claude Code、Codex、Cursor 等编写的 Agent Harness 性能优化与能力增强系统，涵盖记忆、安全约束及 Harness 研发实践。
* [pingdotgg/t3code](https://github.com/pingdotgg/t3code)
  * **Stars**: 117,142 (今日 +1526)
  * **一句话说明**: 跨平台的 Agent 统一控制客户端，支持从任意电脑或手机远端操控 Claude Code 和 Codex。
* [tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi)
  * **Stars**: 70,483 (今日 +393)
  * **一句话说明**: 聚合 87 个免费 LLM 提供商、超过 1,300 个免费模型端点的统一 OpenAI 兼容 API 智能路由与故障转移代理。
* [yushui2022/Moltskin-Browser](https://github.com/yushui2022/Moltskin-Browser)
  * **Stars**: 2,151 (今日 +480)
  * **一句话说明**: 基于修改版 Chromium 构建的开源反关联指纹浏览器，专门为 AI Agent（Claude, GPT, MCP）提供隔离运行环境与代理支持。
* [pbakaus/impeccable](https://github.com/pbakaus/impeccable)
  * **Stars**: 133,023 (今日 +561)
  * **一句话说明**: 针对编码 Agent 的 UI/设计约束引擎，通过代码审查与规范审查防止大模型生成低质“AI Slop”代码。

### 🤖 AI 智能体/工作流
* [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
  * **Stars**: 277,517 (今日 +390)
  * **一句话说明**: NousResearch 出品的具备自我成长能力的多功能 AI Agent 核心框架。
* [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)
  * **Stars**: 130,266 (今日 +1676)
  * **一句话说明**: 为 AI Agent 赋予全网信息抓取能力的 CLI 工具，免 API 费用直连阅读 Twitter、Reddit、YouTube、B站及小红书。
* [bytedance/deer-flow](https://github.com/bytedance/deer-flow)
  * **Stars**: 87,474 (今日 +401)
  * **一句话说明**: 字节跳动开源的长流程 SuperAgent 框架，内置代码沙盒、长期记忆、工具链与子 Agent 协调网关。
* [mattpocock/skills](https://github.com/mattpocock/skills)
  * **Stars**: 360,813 (今日 +1134)
  * **一句话说明**: 知名开发者 Matt Pocock 开源的生产级 Agent Skill 集合，直接适配 Claude Code 及通用编码 Agent。
* [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill)
  * **Stars**: 91,151 (今日 +293)
  * **一句话说明**: Cloudflare 官方开源的多阶段安全审计 Skill，让 Coding Agent 具备独立验证与生成机器可读安全漏洞报告的能力。

### 📦 AI 应用
* [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)
  * **Stars**: 30,409 (今日 +2508)
  * **一句话说明**: 专为红队测试设计的自主网络攻防与渗透测试 AI Agent，今日新增 Stars 榜首。
* [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX)
  * **Stars**: 58,251 (今日 +1666)
  * **一句话说明**: 支持私有化部署、模型无关的自主渗透测试系统，提供完整证据链审计日志。
* [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)
  * **Stars**: 116,370 (今日 +722)
  * **一句话说明**: HeyGen 开源的 AI 视频编辑器，支持通过 Claude Code/Codex 撰写 HTML 并渲染 MP4 视频。
* [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)
  * **Stars**: 13,039 (今日 +2086)
  * **一句话说明**: 将自然语言转化为 2D 游戏像素美术、角色动作、地图乃至浏览器直接可玩完整游戏的 Agent Skill 体系。
* [thisnick/agent-wechat](https://github.com/thisnick/agent-wechat)
  * **Stars**: 5,139 (今日 +1877)
  * **一句话说明**: 开放式的微信替代客户端，深度集成 AI Agent 接入支持（OpenClaw 协议）。

### 🧠 大模型/训练
* [OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM)
  * **Stars**: 46,173 (今日 +864)
  * **一句话说明**: OpenBMB 开源的 VoxCPM2，基于 Tokenizer-Free 架构的高保真多语言语音生成与声音克隆大模型。
* [kingcharleslzy-ai/dsh-purge](https://github.com/kingcharleslzy-ai/dsh-purge)
  * **Stars**: 23,068 (今日 +331)
  * **一句话说明**: DeepSeek Harness (DSH) 社区维护版，提供提示词管理、宿主兼容诊断及状态回滚备份。
* [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)
  * **Stars**: 110,747
  * **一句话说明**: 从零开始基于 PyTorch 手写搭建类 ChatGPT 大语言模型的经典教学与实现库。

### 🔍 RAG/知识库
* [opendatalab/MinerU](https://github.com/opendatalab/MinerU)
  * **Stars**: 89,041 (今日 +1025)
  * **一句话说明**: 将复杂 PDF 和 Office 文档高精度转化为 Agentic 工作流所需 Markdown/JSON 的抽取工具。
* [infiniflow/ragflow](https://github.com/infiniflow/ragflow)
  * **Stars**: 96,675 (今日 +280)
  * **一句话说明**: 从经典 RAG 检索增强引擎演化为 Agent 原生上下文基础设施的开源数据库。
* [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)
  * **Stars**: 166,513
  * **一句话说明**: 将任意代码库、文档及 SQL 格式转化为可查询知识图谱的 Agent Skill（适配 Claude Code / Cursor）。

---

## 3. 趋势信号分析

1. **Agent 衍生生态（Skills & Harness）全面崛起**：
   社区从单纯关注“Agent 框架”转向关注“如何强化 Agent 宿主环境”。以 `ECC`（Agent Harness 优化）、`t3code`（远程

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*