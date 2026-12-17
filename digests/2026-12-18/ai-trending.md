# AI 开源趋势日报 2026-12-18

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-12-17 23:15 UTC

---

# AI 开源趋势日报（2026-12-18）

---

## 1. 今日速览

今日 GitHub AI 开源社区呈现出明显的**“从 Prompt 到 Agentic Engineering（智能体工程化）”**的范式转移：
1. **Agent Skills & Best Practices 迎来全面爆发**：以 [mattpocock/skills](https://github.com/mattpocock/skills) 和 [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) 为代表的项目高居热榜前列，社区正在从纯文本 Prompt 转向为 Claude Code、Codex 等 Coding Agent 编写标准化的工程 Skill 与运行规约。
2. **AI 媒体创作转向“代码即视频（Code-to-Video）”**：HeyGen 开源的 [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)（今日增标 1600+）掀起高潮，通过将 HTML/TS 渲染与大模型编排结合，实现高质量代码驱动视频生成。
3. **安全渗透 Agent 崛起**：红队自主渗透 Agent [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) 爆发，表明通用 Agent 正在垂直安全领域展现出高强度的自主执行能力。
4. **国产算力加速接入**：[vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend) 持续活跃，为华为昇腾生态提供原生的 vLLM 高性能推理插件支持。

---

## 2. 各维度热门项目

### 🔧 AI 基础工具（框架、推理引擎、开发工具）
* [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes)
  **Stars**: ⭐109,612 (+1633 today)
  **一句话说明**: HeyGen 开源的 AI 视频编辑器，支持配合 Claude Code 或 Codex，通过编写 HTML/代码直接生成和渲染 MP4 视频，打通了 Agent 到视频制作的管线。
* [yetone/magpie](https://github.com/yetone/magpie)
  **Stars**: ⭐49,882 (+407 today)
  **一句话说明**: 一款 AI 模型订阅池化与无缝路由工具。可自动聚合 Claude、ChatGPT、Copilot、Kimi 等多平台付费配额，在任意 Agent（如 Claude Code/Codex）额度耗尽时自动切换。
* [vllm-project/vllm-ascend](https://github.com/vllm-project/vllm-ascend)
  **Stars**: ⭐3,449 (+157 today)
  **一句话说明**: vLLM 官方社区维护的华为昇腾（Ascend）硬件加速插件，是国产 NPU 上部署大模型高性能推理的核心基础设施。
* [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model)
  **Stars**: ⭐99,335
  **一句话说明**: 为开发环境提供 DeepSeek V4.1 Flash、Kimi K3 等前沿大模型免登录、免 API Key 免费调用的接入插件。

### 🤖 AI 智能体/工作流（Agent 框架、自动化、多智能体）
* [mattpocock/skills](https://github.com/mattpocock/skills)
  **Stars**: ⭐350,799 (+1341 today)
  **一句话说明**: 面向真实工程场景的 AI Agent 技能库（Skills），提炼自顶级开发者的 `.agents` 目录，直接赋予 Coding Agent 生产级开发规范。
* [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)
  **Stars**: ⭐72,453 (+1270 today)
  **一句话说明**: 详尽的 Agentic Engineering 最佳实践总结，指引开发者如何将简单的 Vibe Coding 升级为确定性高、协同顺畅的 Claude Code 自动化工程体系。
* [obra/superpowers](https://github.com/obra/superpowers)
  **Stars**: ⭐339,762 (+576 today)
  **一句话说明**: 极其火热的 Agentic 技能框架与软件开发方法论，旨在为智能体构建可复用、可验证的“超能力”模块。
* [truefoundry/trueforge](https://github.com/truefoundry/trueforge)
  **Stars**: ⭐7,232 (+263 today)
  **一句话说明**: 开源 Agent 运行时 Harness，用于解决 LLM 转化为稳定生产级 Agent 过程中的上下文、工具调用与沙盒执行问题。
* [n8n-io/n8n](https://github.com/n8n-io/n8n)
  **Stars**: ⭐214,477
  **一句话说明**: 支持自部署的原生 AI 工作流自动化平台，通过可视化拖拽与自定义代码结合，快速搭建多 Agent 业务协同管线。

### 📦 AI 应用（垂直场景解决方案）
* [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon)
  **Stars**: ⭐19,119 (+1432 today)
  **一句话说明**: 专为红队（Red Team）设计的自主网络安全渗透测试 Agent，能够自动执行复杂的网络侦察、漏洞探测与利用。
* [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic)
  **Stars**: ⭐2,982 (+670 today)
  **一句话说明**: 由 Coding Agent 驱动的电影级宣发视频与动态设计生成工具，实现“代码即设计”。
* [commaai/openpilot](https://github.com/commaai/openpilot)
  **Stars**: ⭐65,283 (+264 today)
  **一句话说明**: 开源端到端自动驾驶与机器人操作系统，已成功升级全球 300 多款车型的辅助驾驶能力。
* [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents)
  **Stars**: ⭐126,592
  **一句话说明**: 面向金融量化与市场研究的多智能体协作系统，模拟交易员、风险控制员与分析师的多角色决策。

### 🧠 大模型/训练（模型微调与底层机制）
* [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)
  **Stars**: ⭐110,126
  **一句话说明**: 深入大模型底层细节的必读项目，使用 PyTorch 从零手写并训练类 ChatGPT 的大语言模型。
* [huggingface/transformers](https://github.com/huggingface/transformers)
  **Stars**: ⭐169,973
  **一句话说明**: 业界标杆级 Transformer 模型定义与加载框架，涵盖文本、视觉、语音及多模态推理与训练。

### 🔍 RAG/知识库（检索增强与结构化知识）
* [Graphify-Labs/graphify](https://github.com/Graphify-Labs/

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*