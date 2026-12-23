# Hugging Face 热门模型日报 2026-12-23

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-23 00:03 UTC

---

# Hugging Face 热门模型日报 (2026-12-23)

### 1. 今日速览
今日 Hugging Face 生态呈现明显的“多模态化”与“量化普及”趋势。`Qwen4-35B-A3B` 系列以惊人的下载量统治榜单，证明了高效能 MoE 模型在社区中的统治地位。同时，`LTX-2.5` 等视频生成模型热度持续攀升，显示出视频生成技术正进入大规模社区部署阶段。此外，基于 `GGUF` 的量化版本依然是模型分发的主流方式，极大降低了高性能大模型在消费级设备上的落地门槛。

---

### 2. 热门模型

#### 🧠 语言模型 (LLM)
* **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**
  * 作者: Qwen | 点赞: 11,290 | 下载: 475,674
  * 简评：当前最受瞩目的 MoE 模型，以 Apache-2.0 开源许可提供了顶级的多模态理解与文本生成能力。
* **[mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)**
  * 作者: mistralai | 点赞: 2,390 | 下载: 29,753
  * 简评：Mistral 针对 Nano 计算场景的预览版模型，强调高性能与低延迟。

#### 🎨 多模态与生成
* **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**
  * 作者: Lightricks | 点赞: 16,838 | 下载: 3,546,168
  * 简评：本周最具统治力的视频生成模型，支持图像、视频相互转化，生态接入极其广泛。
* **[black-forest-labs/flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy)**
  * 作者: black-forest-labs | 点赞: 5,569 | 下载: 1,044,155
  * 简评：Flux 3 系列的 ComfyUI 专用版，通过简化的工作流让专业图像生成平民化。

#### 🔧 专用模型
* **[ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash)**
  * 作者: ACE-Music | 点赞: 1,372 | 下载: 13,505
  * 简评：高效的音频生成模型，专注于音乐编曲与歌曲创作，在音乐创作圈广受欢迎。
* **[KingNish/Chotu-TTS-v0.3](https://huggingface.co/KingNish/Chotu-TTS-v0.3)**
  * 作者: KingNish | 点赞: 329 | 下载: 2,167
  * 简评：针对边缘计算优化的轻量级 TTS 模型，采用 ONNX 格式，支持实时语音生成。

#### 📦 微调与量化
* **[AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF)**
  * 作者: AtomicChat | 点赞: 4,727 | 下载: 17,052,958
  * 简评：该模型的下载量极高，证明了社区对于去除限制后的强力底座模型有巨大的偏好。

---

### 3. 生态信号
模型生态正加速向“**轻量级MoE + 全局量化**”转型。以 Qwen4 和 NemoChonk 为代表的 MoE 架构，成功在参数量与推理效率之间找到了平衡点，成为开发者微调的首选。开源社区的“GGUF 化”倾向已成定局，Unsloth、ISTA-DASLab 等组织通过高质量的量化格式（如 GSQ/RCO），实现了模型在消费级 GPU 上的极速部署。此外，Apple 的 `FLiTo` 引入了对 `MLX` 的原生支持，预示着端侧大模型生态正从单一架构向跨平台适配快速迭代。

---

### 4. 值得探索
1. **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**：作为目前基准测试表现极佳的底座，适合作为复杂任务构建的基础，其强大的开源生态支持让后续微调事半功倍。
2. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**：视频生成是目前内容生产领域变现潜力最大的方向，该模型提供了工业级的生成效果，是视觉艺术方向开发者的必选模型。
3. **[Apple/FLiTo](https://huggingface.co/apple/FLiTo)**：如果你关注端侧 3D 与视觉模型落地，FLiTo 是研究 Gaussian Splatting 与 Apple 硬件深度融合的极佳范例。

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*