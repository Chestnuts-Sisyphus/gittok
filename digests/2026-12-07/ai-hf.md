# Hugging Face 热门模型日报 2026-12-07

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-07 01:36 UTC

---

# Hugging Face 热门模型日报 (2026-12-07)

---

### 1. 今日速览

今日 Hugging Face 趋势榜呈现出**新一代 MoE 架构全面主导**与**极度专业化多模态应用**爆发的特征。通义千问全新的 **Qwen4-35B-A3B**（35B总参数/3B激活）迅速接管社区，衍生出大量 GGUF 量化版及去审查（Abliterated）微调变体。同时，以 **LTX-2.5** 为代表的开源视频生成模型以及 **Ternary-Bonsai**（2-bit/三元量化）等前沿压缩技术备受追捧。谷歌与百度则分别在生物/医疗（CellGemma / MedGemma）和矢量图形生成（Unlimited-SVG）等垂直领域持续发力。

---

### 2. 热门模型

#### 🧠 语言模型（LLM、对话模型、指令微调）
*   [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B)
    *   **作者**: Qwen | **点赞**: 21,082 | **下载**: 4,305,162
    *   **一句话说明**: 通义千问上一代高赞高下载的经典 27B 多模态/语言大模型，至今仍是社区工业级调优的基石。
*   [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)
    *   **作者**: Amazon-FMR | **点赞**: 2,490 | **下载**: 22,534
    *   **一句话说明**: 亚马逊最新开源的高效对话语言模型，展现出极佳的自然语言理解与交互能力。
*   [openbmb/MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B)
    *   **作者**: openbmb | **点赞**: 873 | **下载**: 11,332
    *   **一句话说明**: 面向端侧推理的轻量级 MoE 架构模型，15B 总参数下仅激活 2.5B，极具性价比。
*   [black-forest-labs/flung-8b](https://huggingface.co/black-forest-labs/flung-8b)
    *   **作者**: black-forest-labs | **点赞**: 265 | **下载**: 1,456
    *   **一句话说明**: BFL 团队探索 Language-Flow 机制的 8B 语言/特征提取模型，备受前沿研究者关注。

#### 🎨 多模态与生成（图像、视频、音频、文本到X）
*   [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)
    *   **作者**: Qwen | **点赞**: 5,859 | **下载**: 102,783
    *   **一句话说明**: 阿里最新的多模态 MoE 旗舰，激活仅 3B 却拥有顶尖的图文理解与推理性能，发布即登顶榜首。
*   [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)
    *   **作者**: Lightricks | **点赞**: 14,476 | **下载**: 3,151,674
    *   **一句话说明**: 当前开源视频生成（T2V/I2V）领域的绝对霸主，拥有惊人的生成质量与极高的下载量。
*   [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)
    *   **作者**: thinkingmachines | **点赞**: 4,026 | **下载**: 350,195
    *   **一句话说明**: 引入循环架构（Loop）的多模态轻量模型，在交互式理解与对话体验上表现优异。
*   [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG)
    *   **作者**: baidu | **点赞**: 2,493 | **下载**: 25,432
    *   **一句话说明**: 百度基于 DeepSeek-VL-v2 深度定制的矢量图（SVG）代码生成与视觉处理模型。
*   [kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0)
    *   **作者**: kandinskylab | **点赞**: 1,145 | **下载**: 10,023
    *   **一句话说明**: Kandinsky 团队打造的开源图像超分辨率（Super-Resolution）修复扩散模型。

#### 🔧 专用模型（代码、数学、医疗

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*