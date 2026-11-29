# Hugging Face 热门模型日报 2026-11-29

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-11-29 00:56 UTC

---

# 📊 Hugging Face 热门模型日报 (2026-11-29)

---

### 1. 今日速览

今日 Hugging Face 榜单呈现出**多模态小型化**与**极限量化突破**两大核心趋势。**Qwen3.8-27B** 与新晋轻量级视觉语言模型 **Inkling-2-Mini** 统治了社区榜单，衍生出大量本地化 GGUF 与 Uncensored 微调版本。同时，Meta 发布的 **SAM 3** 及 3D 人体重建模型再次推高了计算机视觉的边界，而**三元（2-bit）极限量化**技术的实用化（如 Ternary-Bonsai）正大幅降低大模型边缘侧部署的门槛。

---

### 2. 热门模型分类整理

#### 🧠 语言模型（LLM、对话模型、指令微调）

*   **[Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B)**
    *   **作者**: Qwen | **点赞**: 21,997 | **下载**: 5,595,700
    *   **一句话说明**: 阿里通义千问最新代际 27B 强力多模态语言模型，登顶本周人气与下载双料榜首。
*   **[baidu/ERNIE-5.5-Flash-Preview](https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview)**
    *   **作者**: baidu | **点赞**: 431 | **下载**: 3,585
    *   **一句话说明**: 百度文心 5.5 Flash 预览版，采用 MoE 架构，主打高推理吞吐与低延迟。
*   **[ai-sage/GigaChat4-708B-A41B](https://huggingface.co/ai-sage/GigaChat4-708B-A41B)**
    *   **作者**: ai-sage | **点赞**: 146 | **下载**: 644
    *   **一句话说明**: 708B 总参数（41B 激活）的超大规模开源 MoE 模型，提供原生 FP8 权重。
*   **[SulphurAI/Sulphur-3](https://huggingface.co/SulphurAI/Sulphur-3)**
    *   **作者**: SulphurAI | **点赞**: 1,453 | **下载**: 759,937
    *   **一句话说明**: 基于 MiniMax-H3 底座微调的高性能文本模型，社区关注度极高。
*   **[inclusionAI/Ling-3.2-air](https://huggingface.co/inclusionAI/Ling-3.2-air)**
    *   **作者**: inclusionAI | **点赞**: 330 | **下载**: 2,797
    *   **一句话说明**: 包含 AI 推出的轻量级百灵 MoE 视觉语言基础模型，采用 MIT 开源协议。
*   **[KRAFTON/Raon-1-mini](https://huggingface.co/KRAFTON/Raon-1-mini)**
    *   **作者**: KRAFTON | **点赞**: 229 | **下载**: 1,951
    *   **一句话说明**: 韩国游戏巨头 KRAFTON 推出的端侧轻量化语言模型，针对特定任务进行极致优化。

#### 🎨 多模态与生成（图像、视频、音频、视觉）

*   **[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)**
    *   **作者**: thinkingmachines | **点赞**: 6,611 | **下载**: 177,012
    *   **一句话说明**: 新一代小型视觉语言模型（VLM）标杆，具备高效循环推理架构。
*   **[facebook/sam3](https://huggingface.co/facebook/sam3)**
    *   **作者**: facebook | **点赞**: 8,451 | **下载**: 1,710,912
    *   **一句话说明**: Meta 发布的 Segment Anything 3 代，支持视频与图像的高精万物分割与特征提取。
*   **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**
    *   **作者**: Lightricks | **点赞**: 13,854 | **下载**: 3,088,512
    *   **一句话说明**: 热门开源视频生成模型 LTX 升级版，支持文生视频、图生视频及视视频同构生成。
*   **[black-forest-labs/flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy)**
    *   **作者**: black-forest-labs | **点赞**: 4,846 | **下载**: 830,099
    *   **一句话说明**: Flux 3 系列单文件图像生成模型，专为 ComfyUI 流程与快速图像编辑深度优化。
*   **[facebook/sam-3d-body-dinov3](https://huggingface.co/facebook/sam-3d-body-dinov3)**
    *   **作者**: facebook | **点赞**: 2,231 | **下载**: 22,313
    *   **一句话说明**: 结合 DINOv3 的 3D 人体姿态估计与网格重建模型，攻克复杂人体遮挡难题。
*   **[apple/DepthPro2](https://huggingface.co/apple/DepthPro2)**
    *   **作者**: apple | **点赞**: 1,392 | **下载**: 0
    *   **一句话说明**: 苹果推出的 DepthPro 第二代，专注单目图像与视频的高精度绝对深度（Metric Depth）估计。
*   **[sand-ai/MAGI-2-preview](https://huggingface.co/sand-ai/MAGI-2-preview)**
    *   **作者**: sand-ai | **点赞**: 418 | **下载**: 0
    *   **一句话说明**: 支持音视频同步生成的全新多模态生成模型，实现“图/文 -> 声影兼备”生成。
*   **[nvidia/Nemotron-Labs-Image-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B)**
    *   **作者**: nvidia | **点赞**: 390 | **下载**: 2,042
    *   **一句话说明**: 英伟达实验室出品的 30B 图像生成模型，采用先进的 Nemotron 混合架构。
*   **[Lakonik/pi-H3](https://huggingface.co/Lakonik/pi-H3)**
    *   **作者**: Lakonik | **点赞**: 394 | **下载**: 110,842
    *   **一句话说明**: 基于 Flow-Matching 与蒸馏技术的音视频联合生成模型，兼顾质量与推理速度。
*   **[kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0)**
    *   **作者**: kandinskylab | **点赞**: 286 | **下载**: 974
    *

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*