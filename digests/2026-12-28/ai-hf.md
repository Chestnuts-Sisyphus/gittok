# Hugging Face 热门模型日报 2026-12-28

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-27 23:23 UTC

---

## Hugging Face 热门模型日报 (2026-12-28)

### 1. 今日速览
当前 Hugging Face 生态呈现出“超大规模 MoE 模型”与“本地化部署”双驱动的格局，Qwen4-35B-A3B 凭借高效架构在下载量上处于统治地位。视频生成与 3D 生成模型（如 LTX-2.5）成为社区关注的创意焦点。此外，社区对量化格式（GGUF）的依赖进一步加深，高性能模型通过本地化量化版本实现了极高的普及率。

---

### 2. 热门模型

#### 🧠 语言模型
*   [**Qwen/Qwen4-35B-A3B**](https://huggingface.co/Qwen/Qwen4-35B-A3B)
    *   作者：Qwen | 点赞：11,966 | 下载：567,520
    *   **说明**：当前最强劲的 MoE 架构模型，以优秀的推理效率成为开发者首选的基准大模型。
*   [**deepseek-ai/DeepSeek-V4.1-Flash-1214**](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)
    *   作者：deepseek-ai | 点赞：5,310 | 下载：235,891
    *   **说明**：Flash 版本主打低延迟推理，是端侧和实时交互任务的热门候选。

#### 🎨 多模态与生成
*   [**Lightricks/LTX-2.5**](https://huggingface.co/Lightricks/LTX-2.5)
    *   作者：Lightricks | 点赞：17,599 | 下载：3,776,294
    *   **说明**：图像转视频任务的王者，凭借极高的视频质量在社区中引发病毒式传播。
*   [**black-forest-labs/flux-3-image-klein-comfy**](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy)
    *   作者：black-forest-labs | 点赞：6,053 | 下载：1,174,928
    *   **说明**：针对 ComfyUI 优化的最新 Flux 版本，极大地降低了高保真图像生成的门槛。

#### 📦 微调与量化
*   [**unsloth/Qwen4-35B-A3B-GGUF**](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)
    *   作者：unsloth | 点赞：4,936 | 下载：46,486,217
    *   **说明**：利用 Unsloth 技术量化的大模型版本，其下载量证明了本地化运行高性能模型的强烈需求。
*   [**AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF**](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF)
    *   作者：AtomicChat | 点赞：1,242 | 下载：4,688,284
    *   **说明**：去限制化（Uncensored）版本，深受寻求最大化模型交互自由度的极客玩家欢迎。

---

### 3. 生态信号
目前 **Qwen4** 与 **Muse-Glimmer** 系列构成了社区模型权重的核心骨干。值得注意的是，工业界（Nvidia, DeepSeek, Qwen）推出的模型正在迅速通过社区化的量化流水线（如 ISTA-DASLab 的 GSQ-RCO-GGUF）转化为可本地运行的资产。量化已不再仅仅是压缩，而是决定模型“实际可用性”的关键环节。同时，**ComfyUI 生态**与 **Flux/LTX 扩散模型**的强绑定，显示出生成式 AI 正从单纯的 Chatbot 向复杂视觉工作流迁徙。

---

### 4. 值得探索
1.  [**apple/FLiTo**](https://huggingface.co/apple/FLiTo)：苹果推出的图像转 3D 模型，结合 Gaussian Splatting 技术，是探索移动端 3D 生成方向的前沿利器。
2.  [**Zyphra/ZONOS3-Small**](https://huggingface.co/Zyphra/ZONOS3-Small)：作为 Any-to-Any 的小参数量模型，其在音频合成领域的表现极具潜力，适合追求轻量化语音任务的开发者。

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*