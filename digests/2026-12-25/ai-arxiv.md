# ArXiv AI 研究日报 2026-12-25

> 数据来源: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 共 50 篇论文 | 生成时间: 2026-12-24 23:50 UTC

---

# ArXiv AI 研究日报 | 2026-12-25

---

## 1. 今日速览

今日 ArXiv 共收录 50 篇 AI 相关研究。**前沿趋势集中在“长时序自治 Agent”、“循环架构 LLM（Looped LLMs）”以及“AI 在复杂物理与科学领域的突破”**。
研究者们正在打破单纯增加 Prompt 长度和参数量度的迷思：一方面，复杂 Agent 开始攻克长达数小时的真实网页重构与物理世界操作；另一方面，循环 Transformer 架构（Looped Models）通过显式迭代隐状态，在更小参数下展现出极强的推理能力。此外，AI Agent 在量子化学（FeMoCo 结合能上界刷新）和人形机器人运动追踪（15 分钟极速训练）上展现了令人瞩目的实效。

---

## 2. 重点论文

### 🧠 大语言模型（架构、训练、对齐、评估）

1. **Marlin: Recurrent KV Memory for Looped Language Models**
   - **链接**: http://arxiv.org/abs/2612.39723v1
   - **作者**: Konstantinos Sarantinos, Gregory Sarantinos
   - **一句话说明**: 提出了 Marlin 循环 KV 记忆机制，解决了循环语言模型在无需 CoT（思维链）时多跳推理准确率坍塌的问题，大幅提升了参数复用模型的推理上限。
2. **Polyphase Looped Language Models**
   - **链接**: http://arxiv.org/abs/2612.39608v1
   - **作者**: Zekun Wang et al.
   - **一句话说明**: 引入多相循环机制（Polyphase Loop），将 Transformer 循环块作为显式隐变量推理步骤，在不增加参数量的前提下显著提升了模型对复杂上下文的理解与解码表现。
3. **Accuracy Is Stable, Answers Are Not: Characterizing and Harnessing LLM Answer (In)stability**
   - **链接**: http://arxiv.org/abs/2612.39664v1
   - **作者**: Leon Swazinna et al.
   - **一句话说明**: 揭示了 LLM 在非贪婪解码下“整体准确率稳定但单题答案剧烈波动”的现象，并提出了利用这种不稳定性来提升决策可靠性的新方法。
4. **Asynchronous RL Done Right: Balance the Nodes Before Bounding Staleness**
   - **链接**: http://arxiv.org/abs/2612.39594v1
   - **作者**: Kazuki Fujii et al.
   - **一句话说明**: 深入分析了大模型异步强化学习（Async RL）中分布式 GPU 节点的负载均衡与梯度陈旧度（Staleness）对训练稳定性的影响，提出了更优的节点调度策略。

### 🤖 智能体与推理（规划、工具使用、多智能体、思维链）

5. **WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?**
   - **链接**: http://arxiv.org/abs/2612.39766v1
   - **作者**: Yuxuan Zhang et al.
   - **一句话说明**: 构建了包含 70 个全栈网站的测试集，评估 Agent 在长达 16 小时的真实浏览器交互下独立复制并重构全栈网站的能力。
6. **ResearchTree: Measuring the Research Horizon of Language Models**
   - **链接**: http://arxiv.org/abs/2612.39702v1
   - **作者**: Zechen Zhang et al.
   - **一句话说明**: 提出 ResearchTree 评估框架，将顶级学术论文拆解为自洽的问题树，量化评估大模型独立重建整篇科研论文的能力与“研究地平线”。
7. **The Harness: One Agent Harness for Anything that Acts**
   - **链接**: http://arxiv.org/abs/2612.39739v1
   - **作者**: Sihan Xu et al.
   - **一句话说明**: 设计了一套统一的 Agent 驾驭框架（Harness），融合了高精度的微调动作模型与通用大基础模型，兼顾了端到端操作的速度与泛化能力。
8. **Agent-Venus: Advancing the Capability-Safety Frontier in Efficient Agentic Intelligence**
   - **链接**: http://arxiv.org/abs/2612.39625v1
   - **作者**: Venus Team et al.
   - **一句话说明**: 针对紧凑型 Agent 容易出现“过于拒绝（Over-refusal）”或“安全妥协”的问题，提出了平衡执行能力与安全对齐的新范式。

### 🔧 方法与框架（新技术、基准测试、效率优化）

9. **Characterizing and Optimizing LLM Serving on Chiplet GPUs**
   - **链接**: http://arxiv.org/abs/2612.39729v1
   - **作者**: Chihan Cui, Yang Zhou, Ming Liu
   - **一句话说明**: 首次针对 Chiplet（小芯片架构）GPU 的物理分布式算力与内存特性，系统优化了 LLM 的 Serving 推理服务性能。
10. **DESA: Delivered-Energy Spectral Allocation for Merging Reinforced Experts**
    - **链接**: http://arxiv.org/abs/2612.39741v1
    - **作者**: Hongbo Zhao et al.
    - **一句话说明**: 提出 DESA 频谱分配算法，专门解决经强化学习（RL）微调后的多个专家模型在无训练合并（Model Merging）时的性能衰退问题。
11. **Trajectory-Adaptive Stopping Rules for Muon and its Variants**
    - **链接**: http://arxiv.org/abs/2612.39558v1
    - **作者**: Liviu Aolaritei et al.
    - **一句话说明**: 为目前大模型训练中备受关注的新型优化器 Muon 提供了轨迹自适应的早停规则与理论 收敛保证。

### 📊 应用（垂直领域、多模态、代码生成）

12. **New Record Variational Energy Certificate for FeMoCo via an AI-Discovered Orbital Basis**
    - **链接**: http://arxiv.org/abs/2612.39749v1
    - **作者**: Shang Li et al.
    - **一句话说明**: 部署 AI Agent 团队成功发现了固氮酶铁钼辅因子（FeMoCo）的新轨道基底，刷新了该复杂分子基态能量上限的理论纪录。
13. **MimicNow: Full-Coverage, Large-Scale Motion Tracking in Minutes via World-Model Curricula**
    - **链接**: http://arxiv.org/abs/2612.39768v1
    - **作者**: Yen-Jen Wang et al.
    - **一句话说明**: 提出了 MimicNow 人形机器人运动追踪框架，仅需单张消费级 GPU 训练 15 分钟即可实现全量 12.9 万个动作剪辑的零失败追踪。
14. **EditRL: Adapting Coding Agents to Proprietary Code with Static Analysis and Execution Feedback**
    - **链接**: http://arxiv.org/abs/2612.39703v1
    - **作者**: Vijayaraghavan Murali et al.
    - **一句话说明**: 结合静态代码分析与执行反馈的强化学习（RL），大幅提升了代码 Agent 在企业私有代码库和罕见编程语言上的适应能力。

---

## 3. 研究趋势信号

1. **循环 Transformer 架构（Looped LLM）正在成为极致推理效率的研究热点**：通过在隐空间反复循环执行同一 Transformer 块（如 Marlin、Polyphase），模型能够以极小的参数体积模拟高深度的推理过程，试图突破标准 Self-Attention 的纵向参数膨胀问题。
2. **Agent 评估范式从“短任务 Prompt”迈向“长时序真实探索（Long-horizon Execution）”**：例如 WebsiteBench（16 小时网页重构）、ResearchTree（论文级问题树分解）以及 Session Master Kit（长寿命自治循环），表明社区正全面聚焦于 Agent 在长时间、多步骤环境中的上下文漂移与记忆维持问题。
3. **AI 在硬核科学与物理控制领域的“落地实效化”**：AI 不再仅用于数据拟合，而是直接作为“科研助手”突破物理化学边界（如 FeMoCo 变分能量证书突破），或者在机器人控制中实现数量级的效率提升（如 MimicNow 将运动追踪训练从数十 GPU 小时缩短至 15 分钟）。

---

## 4. 值得精读

1. **New Record Variational Energy Certificate for FeMoCo via an AI-Discovered Orbital Basis**
   - **理由**: 这展示了 AI Agent 参与顶级硬科学研究的真正潜力。FeMoCo 是量子化学中极其著名的“硬骨头”，AI 通过自主探索响应压缩与轨道基底选择，刷新了科学界保持多年的变分能量上界，是 AI for Science 的标志性成果。
2. **WebsiteBench: Can AI Agents Rebuild Websites Through Browser Exploration?**
   - **理由**: 当前很多 Agent 评估仍局限于简单 API 调用或合成了的指令，WebsiteBench 迫使 Agent 在长达 16 小时的窗口内通过浏览器探索并独立还原全栈网站，极大地拉近了基准测试与真实软件工程/Web 操作之间的距离。
3. **Marlin: Recurrent KV Memory for Looped Language Models**
   - **理由**: 循环 Transformer 虽概念优雅，但长期受到“多跳推理能力极

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*