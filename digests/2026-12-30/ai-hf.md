# Hugging Face 热门模型日报 2026-12-30

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-30 01:00 UTC

---

作为 AI 模型生态分析师，为您带来 **2026年12月30日** 的 Hugging Face 热门模型日报。

---

# 🤖 Hugging Face 热门模型日报 (2026-12-30)

### 1. 今日速览
今日 Hugging Face 趋势榜呈现出**多模态主导、视频与端侧量化齐头并进**的繁荣生态。Lightricks 推出的 `LTX-2.5` 凭借惊人的 380 万+ 下载量统治视频生成领域，而 Qwen4、Muse-Glimmer 以及 DeepSeek-V4.1 系列的大规模 GGUF 量化版本则在社区掀起狂潮，展现了开源社区强悍的端侧部署落地能力。

---

### 2. 热门模型

#### 🧠 语言模型（LLM、对话模型、指令微调）
* **[zai-org/GLM-5.4](https://huggingface.co/zai-org/GLM-5.4)**
  * 作者: zai-org | 点赞: 1,331 | 下载: 19,682
  * **简评**: 智谱生态的 GLM 最新迭代版本，采用全新的推理循环架构，兼顾强大的对话与推理能力。
* **[FermionResearch/Neutrino-2](https://huggingface.co/FermionResearch/Neutrino-2)**
  * 作者: FermionResearch | 点赞: 1,016 | 下载: 17,366
  * **简评**: 主打循环推理（looped reasoning）的新一代高性能推理模型，在复杂逻辑任务上备受关注。
* **[nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16)**
  * 作者: nvidia | 点赞: 421 | 下载: 10,308
  * **简评**: 英伟达推出的高效轻量级 4B 基础模型，兼顾端侧运行性能与强大的架构优化。

#### 🎨 多模态与生成（图像、视频、音频、文本到X）
* **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**
  * 作者: Qwen | 点赞: 12,310 | 下载: 600,651
  * **简评**: 阿里巴巴通义千问团队的 Qwen4 MoE 旗舰多模态模型，凭借卓越的综合性能统治榜单前列。
* **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**
  * 作者: Lightricks | 点赞: 17,993 | 下载: 3,873,117
  * **简评**: 今日下载量与点赞数双料冠军，新一代视听与图像转视频（I2V/T2V）扩散模型，生态热度极高。
* **[deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)**
  * 作者: deepseek-ai | 点赞: 5,561 | 下载: 256,332
  * **简评**: DeepSeek 闪电版 V4.1 多模态大模型，以极高的性价比和推理速度赢得开发者青睐。
* **[black-forest-labs/flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy)**
  * 作者: black-forest-labs | 点赞: 6,269 | 下载: 1,209,884
  * **简评**: Flux 3 系列针对 ComfyUI 优化的轻量图像生成与编辑版本，图像生成领域的风向标。

#### 🔧 专用模型（代码、数学、医疗、嵌入）
* **[TelegramMessenger/TinyASR](https://huggingface.co/TelegramMessenger/TinyASR)**
  * 作者: TelegramMessenger | 点赞: 1,953 | 下载: 0
  * **简评**: Telegram 官方推出的超轻量自动语音识别（ASR）模型，专为端侧实时语音转写打造。
* **[apple/FLiTo](https://huggingface.co/apple/FLiTo)**
  * 作者: apple | 点赞: 1,222 | 下载: 108,317
  * **简评**: 苹果公司发布的全新 3D 视觉生成与高斯泼溅（Gaussian Splatting）模型，引领图像转 3D 技术潮流。

#### 📦 微调与量化（社区微调、GGUF、AWQ）
* **[unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)**
  * 作者: unsloth | 点赞: 5,225 | 下载: 48,935,010
  * **简评**: Unsloth 针对 Qwen4-35B 推出的极速高效 GGUF 量化版，创造了近 5000 万次的恐怖下载量。
* **[AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF](https://huggingface.co/Muse-Glimmer-1.5-30B-Uncensored-GGUF)**
  * 作者: AtomicChat | 点赞: 1,386 | 下载: 5,233,017
  * **简评**: 社区针对 Muse-Glimmer 模型的去审查（Uncensored）GGUF 版本，满足特定场景的无限制对话需求。

---

### 3. 生态信号

当前开源大模型生态呈现出三大趋势：首先，**Qwen4、Muse-Glimmer 和 DeepSeek-V4** 构成了当前开源多模态与推理模型的核心家族，势头极其强劲；其次，开源与量化生态全面向“端侧（On-device）”倾斜，以 Unsloth 和 ISTA-DASLab 为首的社区通过 GGUF、GSQ-RCO 等先进量化技术，让数十亿乃至百亿参数的大模型得以在消费级硬件上流畅运行；最后，视频生成（如 LTX-2.5）与 3D 视觉（如苹果 FLiTo）正迅速崛起为新的流量高地，多模态应用边界正不断拓宽。

---

### 4. 值得探索

1. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**
   * **理由**: 毋庸置疑的当前视频生成顶流，下载量突破 380 万，极适合用来测试复杂图生视频及视频编辑工作流。
2. **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**
   * **理由**: 阿里最新一代 MoE 多模态架构的代表作，兼顾了极高的智能上限与相对友好的部署体量，是研究多模态架构的首选。
3. **[apple/FLiTo](https://huggingface.co/apple/FLiTo)**
   * **理由**: 苹果在 3D 生成与高斯泼溅领域的最新开源探索，对于从事空间计算、AR/VR 及图像转 3D 的开发者具有极高的研究价值。

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*