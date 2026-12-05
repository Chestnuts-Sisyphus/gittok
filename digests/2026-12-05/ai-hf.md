# Hugging Face 热门模型日报 2026-12-05

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-05 02:09 UTC

---

# 📊 Hugging Face 热门模型日报 (2026-12-05)

---

### 1. 💡 今日速览

今日 Hugging Face 榜单展现出极强的**多模态 MoE 化**与**极小化/极小精度化**趋势。以 **Qwen4-35B-A3B** 和 **Inkling-2-Mini** 为代表的新一代混合专家（MoE）视觉语言模型占据榜单核心；同时，**Lightricks/LTX-2.5** 凭借卓越的视频生成能力获得超 1,400 万点赞与百万级下载。此外，Google 正在加速推出医疗与生物领域专用模型（MedGemma、CellGemma），而开源社区对于 2-bit 三元量化（Ternary）和无审查（Uncensored/Abliterated）微调的探索依然十分活跃。

---

### 2. 🔥 热门模型分类精选

#### 🧠 语言模型（LLM、对话模型、指令微调）
*   [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B)
    *   **作者**: Qwen | **点赞**: 20,993 | **下载**: 4,519,554
    *   **一句话说明**: 经典高分多模态/文本基座，拥有极高社区沉淀与庞大下载量。
*   [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)
    *   **作者**: Amazon-FMR | **点赞**: 2,246 | **下载**: 17,772
    *   **一句话说明**: 亚马逊推出的全新对话文本生成模型，兼具推理效率与对话能力。
*   [SulphurAI/Sulphur-3](https://huggingface.co/SulphurAI/Sulphur-3)
    *   **作者**: SulphurAI | **点赞**: 1,443 | **下载**: 1,239,801
    *   **一句话说明**: 基于 MiniMax-H3 架构微调的高性能文本生成模型。
*   [openbmb/MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B)
    *   **作者**: openbmb | **点赞**: 665 | **下载**: 3,773
    *   **一句话说明**: 面向端侧优化的轻量级 MoE 架构文本生成模型，激活参数仅 2.5B。
*   [alesha-pro/Looped-Qwen3.8-Flash-Next](https://huggingface.co/alesha-pro/Looped-Qwen3.8-Flash-Next)
    *   **作者**: alesha-pro | **点赞**: 306 | **下载**: 0
    *   **一句话说明**: 基于循环 Transformer (Looped-Transformer) 结构探索的高速推理实验性模型。

#### 🎨 多模态与生成（图像、视频、音频、文本到X）
*   [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)
    *   **作者**: Lightricks | **点赞**: 14,200 | **下载**: 3,150,884
    *   **一句话说明**: 现象级开视频生成模型，支持图生视频、文生视频及视生视频的全能扩散架构。
*   [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)
    *   **作者**: Qwen | **点赞**: 4,323 | **下载**: 33,535
    *   **一句话说明**: 通义千问新一代视觉语言 MoE 模型（激活 3B），开源即登顶热门榜。
*   [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)
    *   **作者**: thinkingmachines | **点赞**: 3,971 | **下载**: 326,255
    *   **一句话说明**: 基于循环/MoE 机制的高效小尺寸多模态模型，端侧部署新宠。
*   [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG)
    *   **作者**: baidu | **点赞**: 1,817 | **下载**: 23,118
    *   **一句话说明**: 百度推出的视觉理解与无限矢量图形（SVG）生成/特征提取模型。
*   [higurashi-ai/Haru-4B](https://huggingface.co/higurashi-ai/Haru-4B)
    *   **作者**: higurashi-ai | **点赞**: 1,254 | **下载**: 15,446
    *   **一句话说明**: 支持全双工（Full-Duplex）实时语音到语音互动的端到端音频模型。
*   [kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0)
    *   **作者**: kandinskylab | **点赞**: 722 | **下载**: 8,980
    *   **一句话说明**: Kandinsky 团队推出的图像超分辨率（SR）扩散提升模型。

#### 🔧 专用模型（垂直领域、代码、医疗、嵌入、Agent）
*   [facebook/sam-3d-body-dinov3](https://huggingface.co/facebook/sam-3d-body-dinov3)
    *   **作者**: facebook | **点赞**: 2,391 | **下载**: 26,685
    *   **一句话说明**: Meta 结合 DINOv3 的三维人体网格重建与姿态估计模型。
*   [google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b)
    *   **作者**: google | **点赞**: 519 | **下载**: 11,348
    *   **一句话说明**: 针对计算生物学和细胞数据建模的特化 Gemma4 衍生模型。
*   [mistralai/Mistral-Multimodal-Embed-1B](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B)
    *   **作者**: mistralai | **点赞**: 504 | **下载**: 6,338
    *   **一句话说明**: Mistral 首个多模态对比学习嵌入模型，专攻图文/视频检索。
*   [ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b)
    *   **作者**: ibm-granite | **点赞**: 507 | **下载**: 9,540
    *   **一句话说明**: IBM 专为复杂文档解析（Docling）打造的 2B 级视觉语言模型。
*   [google/medgemma-2-26B-A4B-it](https://huggingface.co/google/medgemma-2-26B-A4B-it)
    *   **作者**: google | **点赞**: 277 | **下载**: 2,280
    *   **一句话说明**: 谷歌医疗大模型 MedGemma 2 的 MoE 视觉语言指令微调版。
*   [LumineResearch/Lumine2](https://huggingface.co/LumineResearch/Lumine2)
    *   **作者**: LumineResearch | **点赞**: 370 | **下载**: 2,378
    *   **一句话说明**: 能够直接接收视觉输入并通过键盘鼠标控制游戏/系统的通用 Agent 模型。

#### 📦 微调与量化（社区量化、GGUF、Uncensored）
*   [unsloth/Inkling-2-Mini-GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF)
    *   **作者**: unsloth | **点赞**: 1,920 | **下载**: 5,554,777
    *   **一句话说明**: Unsloth 极速优化版

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*