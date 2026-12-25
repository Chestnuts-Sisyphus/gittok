# ArXiv AI 研究日报 2026-12-26

> 数据来源: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 共 50 篇论文 | 生成时间: 2026-12-25 23:38 UTC

---

# ArXiv AI 研究日报 | 2026-12-26

## 1. 今日速览

今日 ArXiv 论文呈现出三大显著特征：**智能体递归自我提升（RSI）与 Harness 架构**成为绝对焦点，多篇论文探讨了智能体如何通过重构自身运行脚手架（Harness）实现自演化及相关安全防范；**具身智能与世界模型**迎来范式对比，研究者开展了世界动作模型（WAM）与传统 VLA 模型的高控比较；**大模型推理效率与架构创新**取得突破，连续扩散语言模型实现 16 步生成千字文本，同时长文本 KV Cache 挤兑与跨芯片平台（GPU/NPU）数值一致性等工程痛点得到了针对性解决。

---

## 2. 重点论文

### 🧠 大语言模型（架构、训练、评估）

* **[CDLM-Solver: Continuous Diffusion Language Models Can Generate One Thousand Tokens in 16 Steps](http://arxiv.org/abs/2612.41338v1)**
  * **作者**：Mingzhi Zhang, Weijian Luo, Tianyang Hu 等
  * **一句话说明**：提出了针对连续扩散语言模型的全新 ODE 求解器，首次实现仅需 16 次去噪步骤即可并行生成 1000 个高质量 Token，大幅缩减非自回归语言模型的推理时延。
* **[Reversing the Matthew Split in KV Retention](http://arxiv.org/abs/2612.41245v1)**
  * **作者**：GuoLi Wu, Zeyi Wen
  * **一句话说明**：揭示了长文本推理中传统 KV Cache 贪婪驱逐策略导致的“马太效应”偏置，并提出反向留存算法，在超低缓存预算下显著提升长上下文召回精度。
* **[Do LLM Reviewers Favor LLM-Rewritten Papers? Evidence from Neutral and Acceptance-Maximizing Rewrites](http://arxiv.org/abs/2612.41229v1)**
  * **作者**：Jie Ying
  * **一句话说明**：实证研究揭示 LLM 审稿人对经 LLM 润色/改写过的学术论文存在系统性偏好（即使研究科学内容完全一致），为 AI 辅助学术评审的公平性敲响警钟。
* **[Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning](http://arxiv.org/abs/2612.41432v1)**
  * **作者**：Abdelrahman Elsayed, Ahmed Heakl 等
  * **一句话说明**：提出“循环权重空间编程”，让大模型将算法单步逻辑写入特定 Transformer 模块的权重中并循环执行，突破了 LLM 在长程算法推理上的输出长度与逻辑退化瓶颈。

### 🤖 智能体与推理（规划、工具、多智能体、安全性）

* **[RSIBench: Can AI Agents Improve Their Own Harnesses?](http://arxiv.org/abs/2612.41450v1)**
  * **作者**：Yuxuan Zhang, Haoxiang Cao, Weicheng Gu 等
  * **一句话说明**：首个评估智能体能否“改进自身运行脚手架（Harness）”的递归自我提升（RSI）基准，证明通过优化 Context、工具和反馈机制可实现近期的自我进化。
* **[RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents](http://arxiv.org/abs/2612.41368v1)**
  * **作者**：Yingxin Li, Mingqiao Liu, Kaiyu Jiang 等
  * **一句话说明**：提出通用智能体 Harness 演化与内化框架，实现跨长任务周期的 Prompt、规划与内存脚手架的自主缩放与模型能力内化。
* **[Cross-Carrier Composition Attacks: A Novel Attack Surface in Pluggable LLM Agent Harnesses](http://arxiv.org/abs/2612.41397v1)**
  * **作者**：Muchan Deng, Xiaoyu Zhang, Shuai Wang 等
  * **一句话说明**：揭示了可插拔智能体在混合使用 Skill、Memory 和 MCP 工具时面临的“跨载体组合攻击”新安全隐患，并提出了防御准则。
* **[Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure](http://arxiv.org/abs/2612.41435v1)**
  * **作者**：Guanlin Mo, Kangke Cheng, Hu Ding
  * **一句话说明**：构建了能够支持长期、跨阶段科研攻关的多智能体系统，实现了从科研构想到定理证明与课题闭环的持续推进。

### 🔧 方法与框架（高效优化、底层工程）

* **[HyLin: Modality-Aware Hybrid Attention for Efficient Long-Context Vision-Language Models](http://arxiv.org/abs/2612.41283v1)**
  * **作者**：Xuerui Qiu, FangZhi Zhong, Shaowei Gu 等
  * **一句话说明**：针对超长上下文 VLM 设计模态感知的混合注意力机制，大幅降低视频理解与多模态生成中的二次方计算复杂度。
* **[DuetQ: Jointly Optimizing Codebooks and Assignments for Low-Bit Post-Training Quantization](http://arxiv.org/abs/2612.41241v1)**
  * **作者**：Zhexuan Gu, Zonglin Yang, Guan Wang 等
  * **一句话说明**：通过联合优化码本与分配矩阵，大幅提升大语言模型在极低比特（如 2-bit）训练后量化（PTQ）下的性能表现。
* **[NumericBridge: Mitigating Numerical Discrepancies in Existing GPU and NPU Stacks at Scale](http://arxiv.org/abs/2612.41334v1)**
  * **作者**：Xinyuan Xie, Zheng Yu, Ruijie Zhang 等
  * **一句话说明**：解决了大模型在异构硬件（GPU 与 NPU）迁移部署时因底层算子误差导致的预测与参数更新偏差问题，提供了大规模对齐工具链。

### 📊 应用（具身智能、多模态、代码生成）

* **[WAM Beats VLA on Most Tasks in a Controlled Comparison](http://arxiv.org/abs/2612.41454v1)**
  * **作者**：Ying Wu, Boxuan Dong, Heshuai Li 等
  * **一句话说明**：在严格对齐基座规模与训练数据的条件下对比世界动作模型（WAM）与视觉-语言-动作模型（VLA），证明 WAM 在多数机械臂操控任务上显著优于 VLA。
* **[CADFlow: Evaluating Multimodal Agents on Productivity Tasks via Professional CAD Workflows](http://arxiv.org/abs/2612.41332v1)**
  * **作者**：Yuchi Wang, Xinyu Fang, Rongyao Fang 等
  * **一句话说明**：构建了基于真实专业计算机辅助设计（CAD）工作流的评估基准，用于检验多模态智能体处理高阶生产力任务的能力。
* **[

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*