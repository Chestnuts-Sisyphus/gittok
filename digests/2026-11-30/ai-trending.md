# AI 开源趋势日报 2026-11-30

> 数据来源: GitHub Trending + GitHub Search API | 生成时间: 2026-11-30 01:42 UTC

---

# AI 开源趋势日报（2026-11-30）

---

## 1. 今日速览

今日 GitHub AI 开源社区表现出对 **Agent Skill（智能体技能生态）与 Coding Agent 扩展链** 的爆发式关注。基于 MCP（Model Context Protocol）与 Agent Skills 开放标准的生态扩展正在加速，围绕 Claude Code、Cursor、OpenCode 等编码智能体的专项技能库（如安全渗透、图表生成、全网检索）大量涌现。同时，将传统 CLI 和系统控制接口改造为 **Agent-Native 原生接口**（如 CLI-Anything、phone-harness）以及无须训练的模型行为实时拦截/调优工具正成为新的技术热点。

---

## 2. 各维度热门项目

### 🔧 AI 基础工具
* **[affaan-m/ECC](https://github.com/affaan-m/ECC)** `JavaScript`
  ⭐313,030 (+547 today) 🍴45,966
  *一句话说明*：面向 Claude Code、Cursor、Codex 等 Agent 的性能与 Harness 优化系统，整合技能、记忆与安全机制。
* **[google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)** `TypeScript`
  ⭐14,322 (+332 today) 🍴1,759
  *一句话说明*：Google Labs 发布的 Agent Skill 标准库，兼容 Stitch MCP 服务器与各大编码智能体。
* **[JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)** `Go`
  ⭐123,722 🍴--
  *一句话说明*：专为 Coding Agent 设计的本地代理与 Skill 方案，通过精简上下文极大幅度降低 Token 消耗。
* **[openvinotoolkit/openvino](https://github.com/openvinotoolkit/openvino)** `C++`
  ⭐13,168 (+101 today) 🍴3,927
  *一句话说明*：Intel 开源的高性能 AI 推理与部署优化工具包，持续拓展边缘及异构算力支持。

### 🤖 AI 智能体/工作流
* **[obra/superpowers](https://github.com/obra/superpowers)** `Shell`
  ⭐329,921 (+826 today) 🍴29,395
  *一句话说明*：一套注重实践的 Agentic 技能框架与软件开发工程方法论。
* **[elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)** `Python`
  ⭐28,646 (+1221 today) 🍴2,960
  *一句话说明*：专注于 Claude Code 的红队安全技能包，内置 85 项技能与 681 种已知漏洞攻击/检测模式。
* **[HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything)** `Python`
  ⭐68,209 (+622 today) 🍴6,336
  *一句话说明*：港大团队开源项目，旨在将所有传统软件命令行化并重构为 Agent-Native 原生接口。
* **[DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)** `JavaScript`
  ⭐201,490 (+638 today) 🍴11,482
  *一句话说明*：极简主义 Coding Agent 协同工具，模拟经验丰富的架构师思维，优先生成最精简高效的代码。
* **[mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)** `Python`
  ⭐77,510 (+552 today) 🍴6,962
  *一句话说明*：跨平台（Reddit、X、YouTube、HN 等）自动搜索并综合归纳近 30 天技术趋势的 Agent 技能。
* **[phone-harness/phone-harness](https://github.com/phone-harness/phone-harness)** `Python`
  ⭐6,451 (+140 today) 🍴681
  *一句话说明*：让 AI Agent 能够安全接管与自动化操作移动端手机设备的执行框架。

### 📦 AI 应用
* **[zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)** `Python`
  ⭐18,677 (+557 today) 🍴2,685
  *一句话说明*：本地优先的开源 AI 短视频剪辑桌面工具及 MCP 服务，支持长视频自动切片、封面与文案生成。
* **[harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo)** `Python`
  ⭐146,583 🍴--
  *一句话说明*：基于大模型与自动化工作流，输入主题/关键词即可一键生成高清短视频的自媒体工具。
* **[TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents)** `TypeScript`
  ⭐124,138 🍴--
  *一句话说明*：面向金融量化与市场研究的多 Agent 协同交易与决策分析框架。

### 🧠 大模型/训练
* **[jingyaogong/minimind](https://github.com/jingyaogong/minimind)** `Python`
  ⭐73,008 (+353 today) 🍴9,634
  *一句话说明*：轻量级大模型极简教学与训练框架，支持在普通硬件上 2 小时从零训练 64M 参数 LLM。
* **[p-e-w/heretic](https://github.com/p-e-w/heretic)** `Python`
  ⭐43,937 (+265 today) 🍴6,203
  *一句话说明*：无需重新训练/微调的语言模型实时控制工具，可去除审查限制、减少废话套话及过度谄媚倾向。

### 🔍 RAG/知识库
* **[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl)** `TypeScript`
  ⭐212,995 (+655 today) 🍴11,314
  *一句话说明*：专为 Agent 打造的网络数据抓取与知识基础设施，一站式接入 550+ 数据源 API。
* **[Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify)** `Python`
  ⭐155,019 🍴--
  *一句话说明*：可直接

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*