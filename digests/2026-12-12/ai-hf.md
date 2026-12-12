# Hugging Face 热门模型日报 2026-12-12

> 数据来源: [Hugging Face Hub](https://huggingface.co/) | 共 30 个模型 | 生成时间: 2026-12-12 10:21 UTC

---

# 📈 Hugging Face 热门模型日报 (2026-12-12)

---

### 1. 今日速览
2026年12月中旬，Hugging Face 生态迎来井喷式爆发，以 **Qwen/Qwen4-35B-A3B** 为代表的全新 Qwen4 MoE 架构模型统治了整个热门榜，引发了社区疯狂的衍生量化与去审查（Uncensored/Abliterated）热潮。与此同时，多模态与视频生成领域重磅频出，Lightricks 的 **LTX-2.5** 斩获超 1.5 万高赞，成为近期声量最高的视觉生成利器。从端侧量化、多模态演进到垂直医疗、脑机接口探索，开源社区展现出极强的创新活力。

---

### 2. 热门模型

#### 🧠 语言模型（LLM、对话模型、指令微调）
* **[Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)**
  * 作者: Amazon-FMR | 点赞: 3,069 | 下载: 43,114
  * **一句话说明**：亚马逊推出的全新对话式文本生成模型，凭借强大的综合长文本与上下文处理能力空降趋势榜。
* **[Nanbeige/Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B)**
  * 作者: Nanbeige | 点赞: 1,172 | 下载: 5,992
  * **一句话说明**：南方某知名实验室/机构推出的轻量化 3B 语言模型，在小参数端展现了卓越的文本生成性能。
* **[openbmb/MiniCPM5-15B-A2.5B](https://github.com/openbmb/MiniCPM5-15B-A2.5B)**（注：取自HF链接）
  * 作者: openbmb | 点赞: 1,279 | 下载: 35,308
  * **一句话说明**：OpenBMB 推出的高效 MoE 架构大模型（15B激活2.5B），兼顾高性能与极致的推理效率。

#### 🎨 多模态与生成（图像、视频、音频、文本到X）
* **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**
  * 作者: Lightricks | 点赞: 15,286 | 下载: 3,148,309
  * **一句话说明**：本周全网最亮眼的视频/图像多模态生成模型，以压倒性的点赞数登顶，标志着开源视频生成技术迈入新高度。
* **[ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev)**
  * 作者: ideogram-ai | 点赞: 857 | 下载: 3,749
  * **一句话说明**：顶尖图像生成与编辑模型 Ideogram 的 4.6 开发者版本，在文字排版和图像重绘上具备顶尖实力。
* **[CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)**
  * 作者: CohereLabs | 点赞: 890 | 下载: 18,559
  * **一句话说明**：Cohere 发布的全新语音转文本（ASR）模型，提供极高精度的多语言音频识别能力。
* **[google/medgemma-2-E4B-it](https://huggingface.co/google/medgemma-2-E4B-it)**
  * 作者: google | 点赞: 763 | 下载: 11,419
  * **一句话说明**：Google 推出的医疗垂直领域多模态任何到任何（any-to-any）模型，是医疗 AI 研究的重要里程碑。

#### 🔧 专用模型（代码、数学、医疗、嵌入）
* **[baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG)**
  * 作者: baidu | 点赞: 3,180 | 下载: 36,815
  * **一句话说明**：百度推出的基于 DeepSeek VL v2 架构的专业视觉文本特征提取模型，专注于 SVG 图像及矢量图解析。
* **[google/magenta-realtime-3](https://huggingface.co/google/magenta-realtime-3)**
  * 作者: google | 点赞: 387 | 下载: 10,158
  * **一句话说明**：Google Magenta 团队推出的实时音频到音频流式处理模型，针对低延迟音频交互进行了极致优化。
* **[facebook/universal-brain-base](https://huggingface.co/facebook/universal-brain-base)**
  * 作者: facebook | 点赞: 316 | 下载: 19,657
  * **一句话说明**：Meta (Facebook) 探索前沿脑机接口与神经解码的开源底座，支持处理 EEG 和 fMRI 脑电信号。

#### 📦 微调与量化（社区微调、GGUF、AWQ）
* **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**
  * 作者: Qwen | 点赞: 8,708 | 下载: 244,580
  * **一句话说明**：阿里通义实验室发布的 **Qwen4-35B-A3B** 基础模型，凭借突破性的 MoE 架构和图像-文本多模态能力引发全网狂欢。
* **[unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)**
  * 作者: unsloth | 点赞: 3,503 | 下载: 24,144,575
  * **一句话说明**：Unsloth 针对 Qwen4 推出的极致优化 GGUF 量化版本，下载量突破 2400 万，是本地部署首选。
* **[AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF)**
  * 作者: AtomicChat | 点赞: 3,148 | 下载: 7,178,563
  * **一句话说明**：Qwen4-35B 的热门去审查（Uncensored）本地量化版本，满足开发者对全功能、无限制对话的强烈需求。

---

### 3. 生态信号
本周生态呈现出“**一超多强、全面 MoE 化**”的鲜明格局。Qwen4 系列（特别是 35B-A3B 架构）凭借卓越的图文多模态和稀疏 MoE 性能，成为了绝对的生态核心，带动了从 Unsloth、ISTA-DASLab 到 AtomicChat 的一整条高效微调与 GGUF 量化产业链。与此同时，开源视频生成（如 LTX-2.5）和前沿跨界探索（如 Meta 的脑电解码、Google 的医疗与实时音频）表明，开源社区正快速向超拟真多模态与垂直深度领域挺进。

---

### 4. 值得探索
1. **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**：体验阿里最新一代 MoE 架构在图文理解和复杂推理上的跨代性能飞跃。
2. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**：目前开源界首屈一指的视觉生成大模型，适合影视创作、视频编辑及扩散模型研究者深度上手。
3. **[facebook/universal-brain-base](https://huggingface.co/facebook/universal-brain-base)**：极具前瞻性的脑机接口底座模型，非常适合探索 AI 与神经科学交叉领域的开发者和研究员。

---
*本日报由 [GitTok](https://github.com/Chestnuts-Sisyphus/gittok) 自动生成。*