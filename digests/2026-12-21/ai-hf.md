# Hugging Face 热门模型日报 2026-12-21

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-20 22:57 UTC

---

# Hugging Face 热门模型日报 (2026-12-21)

### 1. 今日速览
今日 Hugging Face 生态呈现明显的“多模态化”与“高效部署”趋势，`Qwen4` 和 `DeepSeek-V4.1` 系列凭借强大的多模态能力占据榜单高地。`Lightricks/LTX-2.5` 在视频生成领域引发巨大关注，下载量激增。社区依然是推动模型普及的核心，GGUF 量化版本在下载量上以绝对优势领先，表明开发者对本地化运行和高性能推理的需求正处于高峰。

---

### 2. 热门模型

#### 🧠 语言模型（LLM、对话模型）
*   **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**
    *   作者：Qwen | 点赞：10,911 | 下载：439,362
    *   说明：Qwen4 系列的主力模型，以极高的性价比和多模态理解能力成为本周焦点。
*   **[mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)**
    *   作者：mistralai | 点赞：1,971 | 下载：20,465
    *   说明：Mistral 推出的预览版架构模型，探索了 MoE（混合专家模型）在移动端与高效边缘计算的平衡点。
*   **[nvidia/Nemotron-Labs-Cascade-3-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B)**
    *   作者：nvidia | 点赞：413 | 下载：4,868
    *   说明：NVIDIA 针对复杂推理场景优化的模型，体现了硬件厂商对特定架构的深度定制。

#### 🎨 多模态与生成
*   **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**
    *   作者：Lightricks | 点赞：16,510 | 下载：3,420,061
    *   说明：视频生成的领跑者，支持图像到视频、文本到视频等多种模式，是本周的热度冠军。
*   **[ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy)**
    *   作者：ideogram-ai | 点赞：1,436 | 下载：492,524
    *   说明：Ideogram 在图像生成领域持续发力，与 ComfyUI 的深度整合使其在创作者生态中极为流行。
*   **[ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash)**
    *   作者：ACE-Music | 点赞：1,266 | 下载：11,706
    *   说明：专注于音频与歌曲生成的轻量化模型，标志着音乐生成任务正向实时推理迈进。

#### 🔧 专用模型
*   **[SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B)**
    *   作者：SteelmanLabs | 点赞：694 | 下载：5,021
    *   说明：针对机器人控制与 GUI 代理任务开发的超轻量化模型，展示了 VLA（视觉-语言-动作）架构的前景。

#### 📦 微调与量化
*   **[unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)**
    *   作者：unsloth | 点赞：4,454 | 下载：38,873,202
    *   说明：下载量惊人的量化模型，Unsloth 的优化使得大型模型在本地设备上具备了极佳的运行速度。
*   **[AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF)**
    *   作者：AtomicChat | 点赞：4,488 | 下载：15,903,735
    *   说明：社区对“去审查版”模型拥有强劲需求，主要用于特定研究或自由对话场景。

---

### 3. 生态信号
当前模型生态呈现“大厂发布权重，社区负责优化”的协同闭环。**Qwen** 和 **DeepSeek** 家族凭借卓越的基座能力，已成为社区二次创作（尤其是 Uncensored 版和 GGUF 量化）的首选对象。**MoE 架构** 已成为标配，用于实现性能与资源占用的动态平衡。值得注意的是，视频生成与机器人控制（GUI 代理）任务的活跃度正显著提升，意味着 AI 的应用正在从“文本问答”转向“物理世界操作”和“复杂多媒体创作”。

---

### 4. 值得探索
1.  **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**：如果你对视频创作感兴趣，这是目前公认最强且可用的图像转视频开源方案，适合生产力工作流。
2.  **[SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B)**：如果你关注 AI Agent（智能体），该模型展示了如何通过极小的参数量实现电脑桌面自动化的潜力，是轻量级模型应用的典范。

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*