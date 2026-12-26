# Hugging Face 热门模型日报 2026-12-27

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-26 23:14 UTC

---

### 📅 Hugging Face 热门模型日报 (2026-12-27)

#### 1. 今日速览
今日 Hugging Face 社区被 **Qwen4** 与 **Muse-Glimmer** 系列的 GGUF 量化版本霸榜，展现了本地化部署对高性能多模态模型的热切需求。除了文本与多模态模型，生成式视频（LTX-2.5）和 3D 生成（FLiTo）在创作者群体中极具号召力。社区目前高度依赖 `ISTA-DASLab` 等机构提供的 GSQ/RCO 高效量化方案，显示出模型轻量化与极致推理性能已成为开源生态的主旋律。

---

#### 2. 热门模型

**🧠 语言模型 (LLM)**
*   **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)** | 作者: Qwen | 点赞: 11,827 | 下载: 552,260
    *   *说明：Qwen4 新一代 MoE 模型，凭借极高的推理效率和出色的多模态能力，稳居榜单前列。*
*   **[mistralai/NemoChonk-Flash-422B-A24B-Preview](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview)** | 作者: mistralai | 点赞: 1,015 | 下载: 11,550
    *   *说明：Mistral 推出的超大规模 MoE 模型预览版，代表了当前开源模型向超参数演进的顶尖水平。*

**🎨 多模态与生成**
*   **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** | 作者: Lightricks | 点赞: 17,412 | 下载: 3,760,844
    *   *说明：本次榜单点赞王，强大的视频生成模型，在图像到视频转换领域表现卓越。*
*   **[black-forest-labs/flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy)** | 作者: black-forest-labs | 点赞: 5,936 | 下载: 1,170,000
    *   *说明：Flux 3 系列针对 ComfyUI 优化的版本，是当前高端图像生成与编辑的首选。*
*   **[apple/FLiTo](https://huggingface.co/apple/FLiTo)** | 作者: apple | 点赞: 1,057 | 下载: 97,569
    *   *说明：苹果推出的图像转 3D 方案，集成了高斯溅射技术，展示了其在轻量化生成领域的深厚功力。*

**📦 微调与量化 (GGUF/社区版)**
*   **[AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF)** | 作者: AtomicChat | 点赞: 5,043 | 下载: 19,472,717
    *   *说明：Qwen4 模型的去限制版 GGUF，下载量惊人，反映了社区对于模型“自由化”与易用性的极高需求。*
*   **[ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)** | 作者: ISTA-DASLab | 点赞: 2,824 | 下载: 7,453,998
    *   *说明：利用 GSQ 与 RCO 先进量化技术的 GGUF 封装，为高性能模型在消费级硬件运行提供了最优解。*

---

#### 3. 生态信号
*   **架构趋势**：MoE (Mixture of Experts) 已成大模型的标准架构，如 Qwen4-A3B 和 NemoChonk-A24B，在保证性能的同时通过稀疏激活平衡了推理成本。
*   **量化成为刚需**：GGUF 格式已不仅是可选方案，而是模型“落地”的必然通道。ISTA-DASLab 的 GSQ/RCO 量化策略标志着社区正从单纯的“压缩”走向“精度与速度的平衡艺术”。
*   **闭源与开源博弈**：尽管如 DeepSeek 和 Qwen 保持着极高的开源频率，但诸如 `NemoChonk` 系列仍保持较强的闭源预览特质，试图通过生态差异化竞争。

---

#### 4. 值得探索
1.  **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**：如果你在寻找视频生成领域的“ChatGPT 时刻”，这个模型是目前效果最惊艳的选择。
2.  **[ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)**：非常适合个人开发者尝试在本地 GPU 环境中运行 35B 参数规模的模型，它是性能与显存占用比的标杆。

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*