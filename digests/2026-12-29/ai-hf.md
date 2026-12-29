# Hugging Face 热门模型日报 2026-12-29

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-29 02:42 UTC

---

### 🌟 Hugging Face 热门模型日报（2026-12-29）

#### 1. 今日速览
2026年12月底的 Hugging Face 趋势榜展现出强劲的多模态与大模型生态活力。视频生成模型 [Lightricks/LTX-2.5](#11-lightricksltx-25) 凭借超高热度和百万级下载量霸榜；Meta 的新一代多模态系列模型及社区衍生出的 GGUF 量化版本（如 Unsloth 优化的 [Qwen4-35B-A3B-GGUF](#15-unslothqwen4-35b-a3b-gguf)）表现抢眼。同时，大语言模型与多模态架构的融合、端侧量化（GGUF）生态的繁荣，以及突破性的视频/3D生成技术共同构成了当前的生态热点。

---

#### 2. 热门模型

##### 🧠 语言模型（LLM、对话模型、指令微调）
*   **[zai-org/GLM-5.4](https://huggingface.co/zai-org/GLM-5.4)**
    *   作者: zai-org | 点赞: 1,227 | 下载: 16,497
    *   **一句话说明**: GLM 系列的新迭代版本，主打优秀的中文与通用对话能力，在 transformers 生态中备受关注。
*   **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**
    *   作者: Qwen | 点赞: 12,165 | 下载: 582,664
    *   **一句话说明**: Qwen4 系列的 35B MoE 多模态架构主力模型，以极高的社区热度和庞大下载量领跑开源 LLM 阵营。
*   **[nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16)**
    *   作者: nvidia | 点赞: 371 | 下载: 8,549
    *   **一句话说明**: 英伟达推出的高效 4B 基础语言模型，兼顾性能与轻量化部署需求。

##### 🎨 多模态与生成（图像、视频、音频、文本到X）
*   **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**
    *   作者: Lightricks | 点赞: 17,802 | 下载: 3,805,272
    *   **一句话说明**: 现象级图生视频/文生视频大模型，凭借卓越的生成质量和数百万下载量统治本周榜单。
*   **[meta-models/Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)**
    *   作者: meta-models | 点赞: 2,297 | 下载: 90,848
    *   **一句话说明**: Meta 最新推出的 30B 级高性能图文多模态模型，引发了广泛的社区衍生微调与量化热潮。
*   **[deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)**
    *   作者: deepseek-ai | 点赞: 5,447 | 下载: 246,100
    *   **一句话说明**: DeepSeek-V4.1 的闪电版多模态模型，延续了其高性价比和强大的推理生成能力。
*   **[apple/FLiTo](https://huggingface.co/apple/FLiTo)**
    *   作者: apple | 点赞: 1,168 | 下载: 105,671
    *   **一句话说明**: 苹果出品的图像到 3D（Gaussian Splatting）生成模型，为 3D 视觉和 MLX 生态带来重要突破。
*   **[black-forest-labs/flux-3-image-klein-comfy](https://huggingface.co/flux-3-image-klein-comfy)**
    *   作者: black-forest-labs | 点赞: 6,165 | 下载: 1,201,732
    *   **一句话说明**: FLUX 系列针对 ComfyUI 深度优化的最新图像生成与编辑模型，深受开源创作者喜爱。
*   **[facebook/sam3](https://huggingface.co/facebook/sam3)**
    *   作者: facebook | 点赞: 9,721 | 下载: 913,408
    *   **一句话说明**: Meta 标志性分割模型 Segment Anything 的第三代版本，视频掩码生成性能实现质的飞跃。

##### 🔧 专用模型（代码、数学、医疗、嵌入）
*   **[TelegramMessenger/TinyASR](https://huggingface.co/TelegramMessenger/TinyASR)**
    *   作者: TelegramMessenger | 点赞: 1,150 | 下载: 0
    *   **一句话说明**: 专为高效语音识别打造的极简 ASR 模型，在即时通讯音频处理场景备受期待。
*   **[neuphonic/neutts-mini-1](https://huggingface.co/neuphonic/neutts-mini-1)**
    *   作者: neuphonic | 点赞: 580 | 下载: 11,747
    *   **一句话说明**: 支持多语言和端侧声音克隆的轻量级 TTS（文本转语音）模型。

##### 📦 微调与量化（社区微调、GGUF、AWQ）
*   **[unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)**
    *   作者: unsloth | 点赞: 5,073 | 下载: 47,589,146
    *   **一句话说明**: Unsloth 高效优化的 Qwen4-35B GGUF 版本，创下了惊人的千万级下载量，是本地消费级显卡运行大模型首选。
*   **[AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF](https://huggingface.co/Muse-Glimmer-1.5-30B-Uncensored-GGUF)**
    *   作者: AtomicChat | 点赞: 1,324 | 下载: 4,997,045
    *   **一句话说明**: 社区针对 Muse-Glimmer 推出的无审核（Uncensored）量化版本，满足多样化本地对话需求。

---

#### 3. 生态信号
本周生态呈现三大趋势：首先，**多模态大模型（Image-Text-to-Text）**与 **AI 视频生成**（如 LTX-2.5）正成为绝对的主流驱动力；其次，开源阵营（如 Qwen、DeepSeek、Meta 衍生生态）在架构创新和轻量化方面持续领跑，闭源大厂（如苹果、英伟达）则聚焦于特色垂直领域（如 3D 视觉与端侧轻量化）。最后，以 Unsloth 和 GGUF 为代表的**本地化量化生态**极为繁荣，模型下载量主要由高效量化版本贡献，标志着端侧 AI 部署已成刚需。

---

#### 4. 值得探索
1.  **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**：当前最强悍的开源视频生成方案之一，适合深入探索 AI 影视与视频特效生成技术的开发者。
2.  **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)** 及 **[unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)**：体验最新 MoE 架构在复杂推理与多模态任务上的强悍表现，极佳的本地部署与微调标杆。
3.  **[apple/FLiTo](https://huggingface.co/apple/FLiTo)**：苹果在 3D 视觉领域的最新开源成果，适合探索图像转 3D 及 Gaussian Splatting 前沿应用的学者与工程师。

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*