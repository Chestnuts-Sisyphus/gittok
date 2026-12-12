# Hugging Face Trending Models Digest 2026-12-12

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-12 10:21 UTC

---

### 1. Today's Highlights

The Hugging Face ecosystem is currently dominated by the massive community and official rollout of the **Qwen4-35B-A3B** architecture, sparking a wave of GGUF quants, abliterated variants, and specialized fine-tunes. Multimodal and generative capabilities also take center stage, led by major drops like Lightricks' **LTX-2.5** for video generation and Ideogram's latest iteration. Meanwhile, specialized niches—ranging from brain-decoding models by Facebook to medical imaging systems from Google—are capturing significant community attention, showcasing the breadth of current open-source machine learning.

---

### 2. Trending Models

#### 🧠 Language Models
* **[Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)**
  * Author: Amazon-FMR | Likes: 3,069 | Downloads: 43,114
  * A conversational text-generation model by Amazon that is trending for its strong open-weight dialogue performance.
* **[Nanbeige/Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B)**
  * Author: Nanbeige | Likes: 1,172 | Downloads: 5,992
  * A compact yet powerful 3B language model attracting interest for lightweight on-device text generation.
* **[openbmb/MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B)**
  * Author: openbmb | Likes: 1,279 | Downloads: 35,308
  * A Mixture-of-Experts (MoE) compact powerhouse offering high-tier performance relative to its active parameter footprint.

#### 🎨 Multimodal & Generation
* **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**
  * Author: Lightricks | Likes: 15,286 | Downloads: 3,148,309
  * A versatile diffusion-based video generation framework capturing immense weekly engagement for text-to-video and video-to-video tasks.
* **[ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev)**
  * Author: ideogram-ai | Likes: 857 | Downloads: 3,749
  * The latest developer release from Ideogram pushing the envelope in advanced image-to-image editing and text-to-image fidelity.
* **[CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)**
  * Author: CohereLabs | Likes: 890 | Downloads: 18,559
  * Cohere's upgraded automatic speech recognition model delivering robust audio-to-text transcription capabilities.
* **[ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash)**
  * Author: ACE-Music | Likes: 294 | Downloads: 35
  * A dedicated music-generation model designed for rapid song creation and audio synthesis.

#### 🔧 Specialized Models
* **[google/medgemma-2-E4B-it](https://huggingface.co/google/medgemma-2-E4B-it)**
  * Author: google | Likes: 763 | Downloads: 11,419
  * An instruction-tuned medical multimodal model from Google built for specialized clinical and healthcare workflows.
* **[facebook/universal-brain-base](https://huggingface.co/facebook/universal-brain-base)**
  * Author: facebook | Likes: 316 | Downloads: 19,657
  * Meta's exploratory brain-decoding foundation model designed to process EEG and fMRI signals.
* **[Cactus-Compute/mirage](https://huggingface.co/Cactus-Compute/mirage)**
  * Author: Cactus-Compute | Likes: 863 | Downloads: 138,258
  * A zero-shot object detection and image-to-text vision model gaining traction for edge-case computer vision tasks.

#### 📦 Fine-tunes & Quantizations
* **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**
  * Author: Qwen | Likes: 8,708 | Downloads: 244,580
  * The baseline MoE image-text-to-text powerhouse serving as the anchor model for this week's ecosystem activity.
* **[unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)**
  * Author: unsloth | Likes: 3,503 | Downloads: 24,144,575
  * Unsloth's heavily downloaded GGUF format quantization of Qwen4, optimized for local consumer hardware deployment.
* **[AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF)**
  * Author: AtomicChat | Likes: 3,148 | Downloads: 7,178,563
  * An uncensored community GGUF variant of Qwen4 tailored for unrestricted conversational use.

---

### 3. Ecosystem Signal

The current Hugging Face trendlines demonstrate the absolute dominance of the **Qwen4-35B-A3B** model family. Nearly half of the trending leaderboard is occupied by either the base Qwen4 release, its official FP8 variant, or community-driven derivations (including Unsloth's massively downloaded GGUF quants, abliterated versions, and custom fine-tunes). This underscores a healthy open-weight ecosystem where base models immediately trigger a massive downstream wave of hardware-optimized formats and safety-stripped variants. 

Concurrently, generative media continues to thrive at scale, evidenced by Lightricks' **LTX-2.5** pulling in tens of millions of download equivalents and high likes for video workflows. Specialized vertical AI—such as Google's healthcare-focused **medgemma-2-E4B-it** and Meta's neuro-tech **universal-brain-base**—signals an ongoing expansion away from general-purpose chatbots into high-value scientific and clinical domains. Open-weight momentum remains exceptionally strong, with community optimization tools (like GGUF and Unsloth) acting as the primary catalysts for local AI adoption.

---

### 4. Worth Exploring

* **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**
  * *Why try it:* It represents the bleeding edge of open-source video generation, offering incredible flexibility across text-to-video, image-to-video, and editing pipelines. Perfect for creators looking to bypass proprietary video APIs.
* **[openbmb/MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B)**
  * *Why study it:* An exceptional study in efficiency. Its Mixture-of-Experts design achieves outsized performance relative to its active parameter count, making it a blueprint for deploying capable models on constrained hardware.

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*