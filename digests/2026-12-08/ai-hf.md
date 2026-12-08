# Hugging Face 热门模型日报 2026-12-08

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-08 06:36 UTC

---

这是一份为您生成的 2026-12-08 Hugging Face 热门模型生态分析日报。

---

# 📊 Hugging Face 热门模型日报 (2026-12-08)

### 1. 今日速览
今日 Hugging Face 趋势榜由多模态视频生成与全新一代大语言模型双核驱动。Lightricks 推出的 `LTX-2.5` 以压倒性的点赞数统治多模态赛道，展现了社区对高质量视频生成的强烈需求。与此同时，阿里巴巴的 `Qwen4-35B-A3B` 系列及其衍生微调、量化版本在榜单中呈屠榜之势，成为当前开源社区最火热的基础架构。此外，垂直领域的专用多模态模型（如医疗、文档处理）与高效量化版本（GGUF/Ternary）保持着极高的活跃度。

---

### 2. 热门模型

#### 🧠 语言模型（LLM、对话模型、指令微调）
* **[Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)**
  * 作者: Amazon-FMR | 点赞: 2,684 | 下载: 27,306
  * **简评**: 亚马逊推出的全新对话式大语言模型，凭借强大的通用文本生成与流畅的交互能力在榜单前列占有一席之地。
* **[prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF)**
  * 作者: prism-ml | 点赞: 1,412 | 下载: 1,205,913
  * **简评**: 采用极限 2-bit 三进制量化技术的 27B 模型，在消费级硬件上实现了极高的运行效率和惊人的下载量。
* **[openbmb/MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B)**
  * 作者: openbmb | 点赞: 994 | 下载: 16,940
  * **简评**: 面面俱到的端侧 MoE 架构模型，兼顾了极佳的性能与轻量化特性，延续了 MiniCPM 系列在终端部署上的高人气。
* **[black-forest-labs/flung-8b](https://huggingface.co/black-forest-labs/flung-8b)**
  * 作者: black-forest-labs | 点赞: 354 | 下载: 2,217
  * **简评**: 图像生成大厂 Black Forest Labs 跨界推出的 8B 语言流（Language-Flow）模型，备受研究界关注。

#### 🎨 多模态与生成（图像、视频、音频、文本到X）
* **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**
  * 作者: Lightricks | 点赞: 14,668 | 下载: 3,164,041
  * **简评**: 今日全场人气之王，顶级的开源视频生成与编辑模型（支持图生视频、文生视频），引发了社区的创作狂潮。
* **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**
  * 作者: Qwen | 点赞: 6,586 | 下载: 133,411
  * **简评**: 阿里 Qwen 团队新一代 MoE 架构的多模态（image-text-to-text）旗舰模型，开箱即用的强大性能使其成为今日生态绝对的核心。
* **[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)**
  * 作者: thinkingmachines | 点赞: 4,612 | 下载: 368,402
  * **简评**: 采用全新 loop 机制的高效多模态对话模型，凭借出色的交互表现迅速斩获大量点赞。
* **[kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0)**
  * 作者: kandinskylab | 点赞: 1,240 | 下载: 10,616
  * **简评**: Kandinsky 家族的超分辨率（Super-Resolution）图像增强模型，为视觉工作流提供了高质量的画质修复能力。
* **[baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG)**
  * 作者: baidu | 点赞: 2,750 | 下载: 28,491
  * **简评**: 百度推出的可生成无限细节 SVG 图像的多模态模型，填补了矢量图形生成领域的空白。
* **[CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)**
  * 作者: CohereLabs | 点赞: 289 | 下载: 10
  * **简评**: Cohere 进军语音识别（ASR）领域的最新 2.0 版本，标志着其多模态版图进一步向音频扩展。

#### 🔧 专用模型（代码、数学、医疗、嵌入）
* **[google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b)**
  * 作者: google | 点赞: 720 | 下载: 16,530
  * **简评**: Google 基于 Gemma 4 架构打造的生物学垂直领域专用模型，专注于生命科学文本生成。
* **[google/medgemma-2-E4B-it](https://huggingface.co/google/medgemma-2-E4B-it)**
  * 作者: google | 点赞: 437 | 下载: 5,849
  * **简评**: Google 医疗大模型 MedGemma 的升级版，深度融合多模态与医学知识推理，推动医疗 AI 落地。
* **[ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b)**
  * 作者: ibm-granite | 点赞: 792 | 下载: 15,436
  * **简评**: IBM 针对文档解析（Docling）优化的轻量级多模态模型，能够高效处理复杂版面和表格。
* **[mistralai/Mistral-Multimodal-Embed-1B](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B)**
  * 作者: mistralai | 点赞: 789 | 下载: 8,338
  * **简评**: Mistral 推出的 1B 多模态嵌入模型，专门用于视频-文本和文本-视频的高效检索任务。
* **[PaddlePaddle/PaddleOCR-VL-1.8](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8)**
  * 作者: PaddlePaddle | 点赞: 571 | 下载: 29,840
  * **简评**: 百度飞桨生态的 OCR 视觉语言大模型 1.8 版本，继续巩固其在中文及复杂场景文字识别的领先地位。

#### 📦 微调与量化（社区微调、GGUF、AWQ）
* **[unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)**
  * 作者: unsloth | 点赞: 2,527 | 下载: 14,430,809
  * **简评**: 凭借 Unsloth 极速优化的 GGUF 版本，下载量突破 1400 万次，是本地运行 Qwen4 的绝对首选。
* **[AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF)**
  * 作者: AtomicChat | 点赞: 1,487 | 下载: 3,389,710
  * **简评**: 社区对 Qwen4-35B 的无删减（Uncensored）本地化量化版本，满足了极客群体深度定制的需求。
* **[Qwen/Qwen4-35B-A3B-FP8](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8)**
  * 作者: Qwen | 点赞: 678 | 下载: 91,155
  * **简评**: 官方出品的 FP8 原生量化版本，在几乎不损失精度的情况下大幅降低了企业级部署的显存门槛。

---

### 3. 生态信号
当前 Hugging Face 生态呈现出 **“Qwen4 架构统治基础模型，多模态生成引领应用爆发”** 的双轨格局。以 `Qwen4-35B-A3B` 为核心，衍生出了 GGUF、FP8、Abliterated（去安全限制）、Looped 等全方位的微调与量化生态，展示了开源社区惊人的二次创作能力。同时，闭源巨头（如 Google 的 MedGemma/Cellgemma、Mistral 的 Embed）与开源势力的竞争日趋白热化，垂直领域（医疗、生物、文档）的多模态专用模型正在加速走向实用化。

---

### 4. 值得探索
1. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**：当前最值得尝试的开源视频生成模型，画质与运动连贯性表现极佳，适合多媒体创作者和开发者探索视频 AI 工作流。
2. **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**：新一代 MoE 多模态架构的标杆，配合 `unsloth` 的 GGUF 版本可在本地硬件上带来极其惊艳的推理体验。
3. **[google/medgemma-2-E4B-it](https://huggingface.co/google/medgemma-2-E4B-it)**：如果您对垂直领域（医疗 AI、图文混合推理）感兴趣，这是一个绝佳的研究和微调标的。

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*