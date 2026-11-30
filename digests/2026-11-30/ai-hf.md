# Hugging Face 热门模型日报 2026-11-30

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-11-30 01:42 UTC

---

# Hugging Face 热门模型日报 (2026-11-30)

### 1. 今日速览
当前 Hugging Face 生态呈现“轻量化与多模态”双轮驱动趋势，`Inkling-2-Mini` 及其变体构成了本周最活跃的生态矩阵。`Qwen3.8-27B` 凭借极高的社区认可度成为本周大模型领域的绝对顶流。此外，视频生成模型 `LTX-2.5` 和 Meta 的 `SAM3` 展示了计算机视觉在生成与分割任务上的强劲性能，反映出开发者对高性能视觉处理工具的迫切需求。

---

### 2. 热门模型

#### 🧠 语言模型
*   **[Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B)** | 作者：Qwen | 点赞：22,075 | 下载：5,507,087
    *   *说明：* 本周榜首，Qwen系列的最新强力迭代，以极强的泛化能力和多模态理解力统治了开源社区。
*   **[deepseek-ai/DeepSeek-V4.1-Flash-1017](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017)** | 作者：deepseek-ai | 点赞：6,926 | 下载：553,656
    *   *说明：* DeepSeek 的最新 Flash 版本，主打极速推理，是目前最受关注的轻量级生产力 LLM。
*   **[SulphurAI/Sulphur-3](https://huggingface.co/SulphurAI/Sulphur-3)** | 作者：SulphurAI | 点赞：1,520 | 下载：888,085
    *   *说明：* 基于 MiniMax-H3 的精调版本，展示了社区对新型闭源底座的高效重组能力。

#### 🎨 多模态与生成
*   **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** | 作者：Lightricks | 点赞：13,979 | 下载：3,063,511
    *   *说明：* 本周视觉模型巅峰，其出色的图生视频与视频增强能力，成为创作者的首选工具。
*   **[facebook/sam3](https://huggingface.co/facebook/sam3)** | 作者：facebook | 点赞：8,524 | 下载：1,675,720
    *   *说明：* Meta 发布的最新分割大模型，在视频 mask 生成任务上表现出卓越的精确度和速度。
*   **[black-forest-labs/flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy)** | 作者：black-forest-labs | 点赞：4,920 | 下载：827,872
    *   *说明：* Flux 3 的 ComfyUI 专用版，极大地降低了高质量图像生成的工作流门槛。

#### 🔧 专用模型
*   **[apple/DepthPro2](https://huggingface.co/apple/DepthPro2)** | 作者：apple | 点赞：1,428 | 下载：0
    *   *说明：* Apple 发布的最新深度估计模型，支持度量深度与视频深度，工业级精度表现。
*   **[inworld/voice-isolator](https://huggingface.co/voice-isolator)** | 作者：inworld | 点赞：1,087 | 下载：25,148
    *   *说明：* 专注于音频增强与人声分离，是目前 AI Agent 生态中不可或缺的音频预处理组件。

#### 📦 微调与量化
*   **[unsloth/Inkling-2-Mini-GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF)** | 作者：unsloth | 点赞：1,754 | 下载：3,926,671
    *   *说明：* 社区对 Inkling-2-Mini 进行的高效量化版本，下载量极高，是本地运行小型多模态模型的典范。
*   **[DavidAU/Qwen3.8-27B-TURBO-Fable-Cold-Fusion...](https://huggingface.co/DavidAU/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF)** | 作者：DavidAU | 点赞：4,545 | 下载：1,976,924
    *   *说明：* 典型的社区“缝合怪”式微调，体现了开源爱好者对去审查（Uncensored）和多功能合并的极端偏好。

---

### 3. 生态信号
本周模型生态出现明显的**“底座极简化与微调复杂化”**趋势。以 `Inkling-2-Mini` 和 `Qwen3.8-27B` 为代表的模型，通过 Unsloth 等高效微调工具，迅速衍生出大量 GGUF 定制版本。开源社区已不再满足于原始权重，而是倾向于通过深度合并（Merge）和量化（Quantization）将模型性能“榨干”。此外，Meta 的 `SAM3` 和 Apple 的 `DepthPro2` 证明，即使是大厂也在持续输出极高质量的视觉领域专用模型，与通用大模型形成了差异化竞争。

---

### 4. 值得探索
1.  **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**：视频生成领域的当前基准，极其适合进行 AI 视频创作者的流程测试。
2.  **[facebook/sam3](https://huggingface.co/facebook/sam3)**：如果你在处理视频分割或视觉分析任务，SAM3 是目前工业界与学术界的必选项，性能提升非常显著。
3.  **[unsloth/Inkling-2-Mini-GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF)**：这是目前本地化部署小模型的最佳模板，适合测试边缘设备的多模态处理极限。

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*