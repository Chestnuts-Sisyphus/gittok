# Hugging Face 热门模型日报 2026-12-13

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-13 08:18 UTC

---

# 2026-12-13 Hugging Face 热门模型日报

## 📅 今日速览

Lightricks 发布的 **LTX-2.5** 以超 1.5 万点赞占据榜首，标志着视频生成领域进入高性能开源新时代。阿里通义的 **Qwen4-35B-A3B** 成为本周绝对核心，不仅原版模型热度极高，更衍生出大量社区量化（GGUF）和微调版本，显示出极强的生态活力。此外，多模态能力成为新宠，从图像编辑到实时音频处理，模型边界正在快速扩展。

---

## 🔥 热门模型

### 🧠 语言模型（LLM、对话模型、指令微调）

*   **Qwen/Qwen4-35B-A3B**
    *   链接: [https://huggingface.co/Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)
    *   作者: Qwen | 🤍 9,008 | ⬇️ 269,386
    *   说明: 本周最强基座模型，采用 MoE 架构（激活参数仅 3B），在保持低推理成本的同时提供强大的多模态理解能力，是社区二次开发的基石。
*   **thinkingmachines/Inkling-2-Mini**
    *   链接: [https://huggingface.co/thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)
    *   作者: thinkingmachines | 🤍 4,319 | ⬇️ 451,582
    *   说明: 专注于对话场景的轻量级多模态模型，凭借优秀的交互体验和较小的体积， rapidly 积累了高人气。
*   **Amazon-FMR/Ergo**
    *   链接: [https://huggingface.co/Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)
    *   作者: Amazon-FMR | 🤍 3,093 | ⬇️ 48,112
    *   说明: 亚马逊推出的新一代对话模型，旨在提供更自然、低延迟的交互体验，适合构建实时聊天机器人应用。
*   **Nanbeige/Nanbeige4.3-3B**
    *   链接: [https://huggingface.co/Nanbeige/Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B)
    *   作者: Nanbeige | 🤍 1,213 | ⬇️ 8,899
    *   说明: 面向端侧设备的小参数 LLM，主打高效推理，适合在资源受限设备上部署通用文本生成任务。

### 🎨 多模态与生成（图像、视频、音频、文本到X）

*   **Lightricks/LTX-2.5**
    *   链接: [https://huggingface.co/Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)
    *   作者: Lightricks | 🤍 15,383 | ⬇️ 3,191,351
    *   说明: 本周现象级视频生成模型，支持图生视频、文生视频及视频编辑，以极高的生成质量和速度吸引了海量下载。
*   **ideogram-ai/Ideogram-4.6-dev** & **ideogram-ai/Ideogram-4.6-dev-Comfy**
    *   链接: [https://huggingface.co/ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) | [ComfyUI 版本](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy)
    *   作者: ideogram-ai | 🤍 928 / 743 | ⬇️ 5,285 / 226,219
    *   说明: 专业的图像编辑与生成模型，特别擅长文字渲染和图像修改，ComfyUI 版本的高下载量表明创作者社区对其工作流整合的高度需求。
*   **CohereLabs/cohere-transcribe-2.0**
    *   链接: [https://huggingface.co/CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)
    *   作者: CohereLabs | 🤍 917 | ⬇️ 23,495
    *   说明: 高性能自动语音识别（ASR）模型，支持多语言，在准确率和速度上表现优异，是构建语音助手的关键组件。
*   **ACE-Music/ACE-Music-V1-Flash**
    *   链接: [https://huggingface.co/ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash)
    *   作者: ACE-Music | 🤍 478 | ⬇️ 1,251
    *   说明: 文本生成音乐模型，能够根据提示词创作完整的歌曲结构，无需额外干预，展示了 AI 音乐创作的可行性。
*   **facebook/universal-brain-base**
    *   链接: [https://huggingface.co/facebook/universal-brain-base](https://huggingface.co/facebook/universal-brain-base)
    *   作者: facebook | 🤍 337 | ⬇️ 27,627
    *   说明: 脑机接口前沿模型，基于 EEG 和 fMRI 数据进行解码，预示了 AI 从处理数字信号向处理生物信号延伸的趋势。

### 🔧 专用模型（代码、数学、医疗、嵌入）

*   **baidu/Unlimited-SVG**
    *   链接: [https://huggingface.co/baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG)
    *   作者: baidu | 🤍 3,203 | ⬇️ 38,963
    *   说明: 基于 DeepSeek-VL 架构优化的 SVG 生成与理解模型，能够处理无限精度的矢量图形，在 UI 设计和图标生成领域具有独特价值。
*   **Cactus-Compute/mirage**
    *   链接: [https://huggingface.co/Cactus-Compute/mirage](https://huggingface.co/Cactus-Compute/mirage)
    *   作者: Cactus-Compute | 🤍 878 | ⬇️ 142,651
    *   说明: 零样本对象检测模型，专注于细粒度视觉识别，适合在缺乏标注数据的新场景中快速部署图像分析任务。
*   **facebook/grog3d**
    *   链接: [https://huggingface.co/facebook/grog3d](https://huggingface.co/facebook/grog3d)
    *   作者: facebook | 🤍 247 | ⬇️ 475
    *   说明: 稀疏视图 3D 场景重建模型，能够从少量图像中重构出完整的 3D 环境，对 AR/VR 内容生产具有重要意义。

### 📦 微调与量化（社区微调、GGUF、AWQ）

*   **unsloth/Qwen4-35B-A3B-GGUF**
    *   链接: [https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)
    *   作者: unsloth | 🤍 3,627 | ⬇️ 26,277,564
    *   说明: Qwen4 最流行的量化版本之一，由知名量化团队 unsloth 制作，拥有极高的下载量，证明了对高性能低显存推理的巨大需求。
*   **AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF**
    *   链接: [https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF)
    *   作者: AtomicChat | 🤍 3,306 | ⬇️ 8,804,525
    *   说明: 去审查（Uncensored）微调版本，旨在移除安全限制，满足特定创作者对自由生成内容的需求，下载量巨大。
*   **ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF**
    *   链接: [https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)
    *   作者: ISTA-DASLab | 🤍 1,966 | ⬇️ 3,618,347
    *   说明: 采用 GSQ 和 RCO 混合精度量化技术，在极低比特数下保持较高精度，代表了前沿量化算法的工程化落地。
*   **SC117/Qwen4-35B-A3B-abliterated-UD-GGUF**
    *   链接: [https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF)
    *   作者: SC117 | 🤍 1,029 | ⬇️ 4,930,537
    *   说明: 另一种去审查微调变体，通过“abliterated”技术移除对齐层，进一步验证了社区对无限制模型变体的强烈兴趣。

---

## 📊 生态信号

**Qwen4 家族** 是本周绝对的流量中心，其 MoE 架构（35B 总参/3B 激活）完美平衡了性能与效率，引发了从官方到社区（unsloth, AtomicChat 等）的广泛量化和微调热潮，下载量呈指数级增长。视频生成领域 **Lightricks LTX-2.5** 的爆发表明，开源视频模型已追赶商业闭源产品，且社区更倾向于使用单一文件/ComfyUI 集成方案。在量化技术方面，混合精度（GSQ/RCO）和去审查（Uncensored/Abliterated）成为两大热门方向，反映出用户对**极致本地部署性能**和**内容生成自由度**的双重追求。

---

## 💡 值得探索

1.  **Lightricks/LTX-2.5**
    *   **理由**: 视频生成领域的标杆。如果你从事创意内容制作或 AIGC 应用开发，这是目前开源生态中必须测试的工具，其下载量和点赞数都印证了其工业级可用性。
2.  **unsloth/Qwen4-35B-A3B-GGUF**
    *   **理由**: 本地部署的首选。对于希望在消费级显卡（如 24GB VRAM）上运行高性能多模态模型的用户，这个量化版本提供了最佳的性价比和稳定性。
3.  **baidu/Unlimited-SVG**
    *   **理由**: 垂直领域的创新。SVG 生成在 UI 设计和网页开发中有极高实用价值，该模型基于强大的视觉语言架构，能够生成可编辑的矢量图，有助于解决 AI 生图难以直接用于专业设计流程的痛点。

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*