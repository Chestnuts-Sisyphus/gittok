# ArXiv AI 研究日报 2026-12-05

> 数据来源: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 共 50 篇论文 | 生成时间: 2026-12-05 02:09 UTC

---

以下是为您整理的 **2026年12月5日 ArXiv AI 研究日报**：

---

### 💡 今日速览

今日 ArXiv 论文呈现三大核心趋势：**具身与智能体（Agent）正在深入几何感知与系统自我演进**，Agentic 范式被成功应用至 3D 结构重建与机器人联合设计；**生成式世界模型与推理效率大幅突破**，不仅出现了不到 50 GPU 小时即可从头训练的自回归视频世界模型，还通过投机解码与注意力机制重构提升大模型推理速度；**模型可解释性与安全对齐迎来深刻反思**，研究者系统梳理了线性表示假设，并揭示了文本水印技术对大模型幻觉/不确定性检测的副作用。

---

### 📌 重点论文

#### 🧠 大语言模型（架构、训练、对齐与评估）

* **Linear? Representation? Hypothesis?**
  * **链接**: http://arxiv.org/abs/2612.06321v1
  * **作者**: B. Heinzerling, K. Inui
  * **一句话说明**: 建立了系统化框架将线性表示假设（LRH）整理为 7 大类，澄清了模型内部表征线性特性的经验性断言，对大模型可解释性研究提供了理论基石。
* **Not Every Token Deserves Softmax**
  * **链接**: http://arxiv.org/abs/2612.06276v1
  * **作者**: A. Bick, A. Afzal, R. Waleffe et al.
  * **一句话说明**: 提出结合 Softmax 与线性注意力机制的动态混合方案，在不牺牲性能的前提下突破长上下文的内存瓶颈。
* **Take It with a Grain of Salt: When Watermarking Undermines Uncertainty Quantification for LLMs**
  * **链接**: http://arxiv.org/abs/2612.06243v1
  * **作者**: M. S. Chauhan, D. Bouchard
  * **一句话说明**: 揭示了文本水印技术会系统性破坏大模型的不确定性量化（UQ）与幻觉检测能力，提醒安全监管政策需权衡合规与模型可靠性。

#### 🤖 智能体与推理（规划、工具使用、自改进）

* **Agentic Geometric Perception**
  * **链接**: http://arxiv.org/abs/2612.06322v1
  * **作者**: S. Cho, C. H. Song, A. Badki et al.
  * **一句话说明**: 将 Agentic 动态工具组合范式引入 3D 几何感知（如 3D 重建与运动恢复），打破了传统的固定处理管线。
* **FireAnt: Efficient on-device agentic phone control**
  * **链接**: http://arxiv.org/abs/2612.06285v1
  * **作者**: A. Jalalirad, T. Orekondy, A. Torres-Camps et al.
  * **一句话说明**: 专注于端侧设备自动化控制，提出了高算力效率的智能体架构，摆脱了对高昂视觉大模型的过分依赖。
* **Waiting for Gödel: Do Self-Improving Agents Improve at Improving?**
  * **链接**: http://arxiv.org/abs/2612.06167v1
  * **作者**: A. Surina, T. Foster, L. Kirsch et al.
  * **一句话说明**: 深入探究递归自我提升（RSI）智能体的反馈机制，定量分析智能体在“自我迭代”能力上的增长曲线与理论瓶颈。

#### 🔧 方法与框架（高效生成、投机解码、Scaling Laws）

* **Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours**
  * **链接**: http://arxiv.org/abs/2612.06312v1
  * **作者**: J. Xiong, Y. Shen, I. Lourentzou
  * **一句话说明**: 提出仅需不到 50 GPU 小时即可从头训练高质量自回归视频扩散世界模型的方法，极大地降低了计算密集型世界模型的研发门槛。
*

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*