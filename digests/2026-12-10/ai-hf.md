# Hugging Face 热门模型日报 2026-12-10

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-10 08:39 UTC

---

# 📊 Hugging Face 热门模型日报 (2026-12-10)

## 1. 今日速览
2026年12月10日的 Hugging Face 趋势榜由 **Qwen4 系列（特别是 Qwen4-35B-A3B）** 的全面爆发主导，从官方底座、多形态量化（GGUF/FP8）到社区去和谐（Uncensored/Abliterated）版本呈现出裂变式霸榜。与此同时，多模态与视频生成领域持续突破，Lightricks 的 **LTX-2.5** 斩获全场最高点赞数，显示出开源社区在视频生成与 MoE 架构（如 Qwen4、MiniCPM5）上的极高热度。医疗与专业领域的微调模型（如 Google 的 MedGemma 系列）也迎来了密集的版本更新。

---

## 2. 热门模型

### 🧠 语言模型（LLM、对话模型、指令微调）
- **[Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)**
  - 作者: Amazon-FMR | 点赞: 2,906 | 下载: 35,188
  - **说明**: 亚马逊推出的全新对话模型，凭借出色的文本生成与对话能力在榜单中名列前茅。
- **[openbmb/MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B)**
  - 作者: openbmb | 点赞: 1,192 | 下载: 28,078
  - **说明**: 面壁智能的 MiniCPM 系列迎来 5 代 MoE 架构升级，以小体积带来强悍性能。
- **[Nanbeige/Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B)**
  - 作者: Nanbeige | 点赞: 515 | 下载: 8
  - **说明**: 南碚科技推出的轻量级 3B 语言模型，面向高效端侧文本生成。
- **[black-forest-labs/flung-8b](https://huggingface.co/black-forest-labs/flung-8b)**
  - 作者: black-forest-labs | 点赞: 515 | 下载: 3,656
  - **说明**: 图像生成大厂 Black Forest Labs 跨界推出的 8B 语言模型，引入全新的 language-flow 特性。

### 🎨 多模态与生成（图像、视频、音频、文本到X）
- **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**
  - 作者: Qwen | 点赞: 7,651 | 下载: 185,717
  - **说明**: 阿里巴巴通义千问新一代 Qwen4 MoE 旗舰多模态底座，开箱即霸榜。
- **[baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG)**
  - 作者: baidu | 点赞: 3,015 | 下载: 33,180
  - **说明**: 百度基于 DeepSeek-VL-V2 架构打造的图像-文本特征提取及 SVG 生成模型。
- **[CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)**
  - 作者: CohereLabs | 点赞: 712 | 下载: 10,709
  - **说明**: Cohere 推出的全新语音识别（ASR）2.0 模型，音频转录精度显著提升。
- **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**
  - 作者: Lightricks | 点赞: 15,016 | 下载: 3,158,044
  - **说明**: 本期全场点赞王，支持图生视频、文生视频的顶尖开源视频生成模型。
- **[ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev)**
  - 作者: ideogram-ai | 点赞: 398 | 下载: 106
  - **说明**: 图像生成与编辑领域的标杆 Ideogram 4.6 开发者预览版。
- **[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)**
  - 作者: thinkingmachines | 点赞: 4,204 | 下载: 399,778
  - **说明**: 采用循环架构（Loop）的创新型多模态对话模型，社区讨论热烈。
- **[GensPI/Vidu-S3](https://huggingface.co/GensPI/Vidu-S3)**
  - 作者: GensPI | 点赞: 488 | 下载: 0
  - **说明**: 聚焦于数字人与视频编辑的 S3 级别视频生成模型。
- **[CohereLabs/cohere-transcribe-2.0-nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano)**
  - 作者: CohereLabs | 点赞: 381 | 下载: 8,873
  - **说明**: Cohere 语音识别 2.0 的轻量化 Nano 版本，适应边缘端部署。
- **[kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0)**
  - 作者: kandinskylab | 点赞: 1,378 | 下载: 11,756
  - **说明**: Kandinsky 实验室推出的超分辨率（Super-Resolution）图像增强模型。

### 🔧 专用模型（代码、数学、医疗、嵌入）
- **[google/medgemma-2-26B-A4B-it](https://huggingface.co/google/medgemma-2-26B-A4B-it)**
  - 作者: google | 点赞: 772 | 下载: 9,070
  - **说明**: 谷歌专为医疗领域打造的 Gemma 4 架构指令微调多模态模型。
- **[google/medgemma-2-E4B-it](https://huggingface.co/google/medgemma-2-E4B-it)**
  - 作者: google | 点赞: 655 | 下载: 8,424
  - **说明**: MedGemma 系列的 Any-to-Any 全模态医疗专用衍生版本。
- **[LumineResearch/Lumine2](https://huggingface.co/LumineResearch/Lumine2)**
  - 作者: LumineResearch | 点赞: 767 | 下载: 7,469
  - **说明**: 面向游戏场景与通用键鼠操作的智能体（Game/Generalist Agent）模型。
- **[ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b)**
  - 作者: ibm-granite | 点赞: 1,051 | 下载: 20,747
  - **说明**: IBM Granite 团队推出的文档解析与图文提取（Docling）2.0 专用小模型。
- **[google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b)**
  - 作者: google | 点赞: 854 | 下载: 20,024
  - **说明**: 谷歌面向生物学（Biology）领域的专精 Gemma 4 文本生成模型。
- **[Cactus-Compute/mirage](https://huggingface.co/Cactus-Compute/mirage)**
  - 作者: Cactus-Compute | 点赞: 770 | 下载: 128,759
  - **说明**: 聚焦于零样本目标检测（Zero-shot Object Detection）的多模态视觉模型。

### 📦 微调与量化（社区微调、GGUF、AWQ）
- **[unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)**
  - 作者: unsloth | 点赞: 3,086 | 下载: 19,657,794
  - **说明**: Unsloth 推出的 Qwen4 高效 GGUF 量化版本，下载量接近 2000 万，本地部署首选。
- **[AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF)**
  - 作者: AtomicChat | 点赞: 2,174 | 下载: 5,282,855
  - **说明**: 针对 Qwen4 推出的去和谐（Uncensored）GGUF 本地量化版本。
- **[ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)**
  - 作者: ISTA-DASLab | 点赞: 1,348 | 下载: 1,597,387
  - **说明**: 采用高级混合精度量化（GSQ-RCO）算法的 Qwen4 优化 GGUF 模型。
- **[Qwen/Qwen4-35B-A3B-FP8](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8)**
  - 作者: Qwen | 点赞: 861 | 下载: 141,511
  - **说明**: Qwen 官方发布的 FP8 生产级量化底座，兼顾显存优化与推理精度。
- **[strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata)**
  - 作者: strata-engine | 点赞: 786 | 下载: 1,178,393
  - **说明**: 社区针对 Qwen4 推出的高性能 Strata 运行时量化版本。
- **[orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF)**
  - 作者: orcarouter | 点赞: 1,244 | 下载: 298,712
  - **说明**: 通过“消融（Abliterated）”技术去除安全限制的 Qwen4 社区本地模型。
- **[sliderforthewin/Looped-Qwen4-35B-A3B](https://huggingface.co/sliderforthewin/Looped-Qwen4-35B-A3B)**
  - 作者: sliderforthewin | 点赞: 465 | 下载: 0
  - **说明**: 引入循环深度（Recurrent-Depth）结构的实验性 Qwen4 变体。
- **[SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF)**
  - 作者: SC117 | 点赞: 684 | 下载: 2,935,089
  - **说明**: 另一个高下载量的去和谐版 Qwen4 GGUF 量化模型。
- **[jesdga/Qwen4-35B-A3B-Basalt](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt)**
  - 作者: jesdga | 点赞: 538 | Dataset: 2,638,902
  - **说明**: 基于 Qwen4 的 Basalt 社区微调版本。
- **[OpenUncensored/Qwen4-35B-A3B-Uncensored](https://huggingface.co/OpenUncensored/Qwen4-35B-A3B-Uncensored)**
  - 作者: OpenUncensored | 点赞: 681 | 下载: 9,613
  - **说明**: 基础权重级别的 Qwen4 去和谐指令微调版。
- **[OBLITERATUS/Qwen4-35B-A3B-OBLITERATED](https://huggingface.co/OBLITERATUS/Qwen4-35B-A3B-OBLITERATED)**
  - 作者: OBLITERATUS | 点赞: 670 | 下载: 214,930
  - **说明**: OBLITERATUS 团队出品的去限制化 Qwen4 Safetensors 版本。

---

## 3. 生态信号
- **模型家族主导性**：**Qwen4** 展现出了类似当年 Llama 3 级别的生态统治力。围绕 Qwen4-35B-A3B 衍生出了从官方 FP8 到社区 GGUF、Uncensored、Abliterated 的完整生态链。
- **开源权重持续繁荣**：在视频（LTX-2.5）、多模态（MiniCPM5、Qwen4）以及垂直领域（MedGemma、CellGemma）上，开源社区的迭代速度和下载热度全面压制闭源 API 替代品。
- **本地化与量化活跃**：Unsloth 及各大 GGUF 开发者极大地拉低了 35B 级别 MoE 模型在消费级硬件上的运行门槛，本地部署成为绝对主流。

---

## 4. 值得探索
1. **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**：了解新一代开源 MoE 架构天花板的首选底座，适合进行下游微调或直接体验全能多模态能力。
2. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**：目前开源界最强视频生成模型之一，适合多媒体开发者及创意工作者探索本地高质量视频合成。
3. **[google/medgemma-2-26B-A4B-it](https://huggingface.co/google/medgemma-2-26B-A4B-it)**：探索大模型在医疗专业场景垂直微调与多模态诊断潜力的绝佳研究对象。

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*