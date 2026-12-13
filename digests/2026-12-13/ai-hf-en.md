# Hugging Face Trending Models Digest 2026-12-13

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-13 08:18 UTC

---

# Hugging Face Trending Models Digest
**Date:** 2026-12-13

## 1. Today's Highlights

The ecosystem is dominated by the massive release and rapid community adoption of **Qwen4-35B-A3B**, a hybrid Mixture-of-Experts (MoE) model that supports both text and image inputs, sparking an immediate wave of quantizations and fine-tunes. Concurrently, **Lightricks/LTX-2.5** has captured the video generation space with over 15,000 likes, signaling a strong shift toward high-fidelity, open-weight video models. In the audio sector, **CohereLabs** has reaffirmed its presence with the release of **cohere-transcribe-2.0**, while **ACE-Music** introduces new frontiers in generative music. The sheer volume of GGUF variants for Qwen4 within 24 hours highlights the community's urgent demand for local, efficient deployment of next-generation MoE architectures.

## 2. Trending Models

### 🧠 Language Models (LLMs, chat models, instruction-tuned)
*   **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**
    *   **Author:** Qwen | **Likes:** 9,008 | **Downloads:** 269,386
    *   **Description:** A cutting-edge 35B MoE model (with 3B active params) supporting image-text-to-text, serving as the foundational release driving today's trends.
*   **[Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)**
    *   **Author:** Amazon-FMR | **Likes:** 3,093 | **Downloads:** 48,112
    *   **Description:** A conversational text-generation model gaining traction for its specialized reasoning or domain-specific capabilities.
*   **[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)**
    *   **Author:** thinkingmachines | **Likes:** 4,319 | **Downloads:** 451,582
    *   **Description:** A compact, high-performance image-text-to-text model likely optimized for edge deployment or specific conversational agents.
*   **[BILGEM-AI/Bilge-9B-base](https://huggingface.co/BILGEM-AI/Bilge-9B-base)**
    *   **Author:** BILGEM-AI | **Likes:** 315 | **Downloads:** 2,076
    *   **Description:** A 9B parameter base model focusing on Turkish language capabilities, indicating continued niche localization efforts.

### 🎨 Multimodal & Generation (image, video, audio, text-to-X)
*   **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**
    *   **Author:** Lightricks | **Likes:** 15,383 | **Downloads:** 3,191,351
    *   **Description:** The top trending model for image-to-video and text-to-video generation, offering high-quality open-weight video synthesis.
*   **[ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev)**
    *   **Author:** ideogram-ai | **Likes:** 928 | **Downloads:** 5,285
    *   **Description:** An advanced image-to-image editing model, part of the Ideogram 4.6 suite, focusing on precise visual manipulation.
*   **[CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)**
    *   **Author:** CohereLabs | **Likes:** 917 | **Downloads:** 23,495
    *   **Description:** A state-of-the-art automatic speech recognition (ASR) model, released with a "nano" sibling for edge cases.
*   **[ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash)**
    *   **Author:** ACE-Music | **Likes:** 478 | **Downloads:** 1,251
    *   **Description:** A text-to-audio model specialized for full song generation, representing the rising trend in open-weight music synthesis.
*   **[baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG)**
    *   **Author:** baidu | **Likes:** 3,203 | **Downloads:** 38,963
    *   **Description:** A multimodal model leveraging DeepSeek-VL architecture for feature extraction and potentially vector graphics understanding.
*   **[LumineResearch/Lumine2](https://huggingface.co/LumineResearch/Lumine2)**
    *   **Author:** LumineResearch | **Likes:** 889 | **Downloads:** 11,206
    *   **Description:** A generalist agent model with specific capabilities for game interaction via keyboard and mouse, bridging LLMs and GUI agents.

### 🔧 Specialized Models (code, math, medical, embeddings)
*   **[facebook/universal-brain-base](https://huggingface.co/facebook/universal-brain-base)**
    *   **Author:** facebook | **Likes:** 337 | **Downloads:** 27,627
    *   **Description:** A novel brain-decoding model designed to interpret EEG and fMRI data, pushing the boundaries of AI-bio integration.
*   **[Cactus-Compute/mirage](https://huggingface.co/Cactus-Compute/mirage)**
    *   **Author:** Cactus-Compute | **Likes:** 878 | **Downloads:** 142,651
    *   **Description:** A zero-shot object detection model that also handles image-to-text tasks, offering a versatile vision-language tool.
*   **[SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B)**
    *   **Author:** SteelmanLabs | **Likes:** 215 | **Downloads:** 624
    *   **Description:** A tiny 0.8B Vision-Language-Action (VLA) model specialized for robotics and browser/GUI agent tasks.
*   **[weightspacelabs/theta-3B](https://huggingface.co/weightspacelabs/theta-3B)**
    *   **Author:** weightspacelabs | **Likes:** 386 | **Downloads:** 2,468
    *   **Description:** A foundation model focused on embeddings, likely designed for high-dimensional vector search and retrieval tasks.

### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)
*   **[unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)**
    *   **Author:** unsloth | **Likes:** 3,627 | **Downloads:** 26,277,564
    *   **Description:** The most downloaded quantized version of Qwen4, enabling local inference on consumer hardware.
*   **[AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF)**
    *   **Author:** AtomicChat | **Likes:** 3,306 | **Downloads:** 8,804,525
    *   **Description:** A popular uncensored ablation of Qwen4, catering to users seeking less restrictive conversational outputs.
*   **[ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)**
    *   **Author:** ISTA-DASLab | **Likes:** 1,966 | **Downloads:** 3,618,347
    *   **Description:** A research-grade quantization using GSQ and RCO techniques, optimizing for mixed-precision efficiency.
*   **[SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF)**
    *   **Author:** SC117 | **Likes:** 1,029 | **Downloads:** 4,930,537
    *   **Description:** Another variant of abliterated Qwen4, reflecting the high demand for "uncashed" MoE models in local deployments.
*   **[jesdga/Qwen4-35B-A3B-Basalt](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt)**
    *   **Author:** jesdga | **Likes:** 713 | **Downloads:** 3,620,596
    *   **Description:** A specific fine-tune of the Qwen4 base model, likely optimized for a particular stylistic or functional niche.

## 3. Ecosystem Signal

The Hugging Face ecosystem is currently experiencing a "Qwen4 Tsunami." The release of **Qwen4-35B-A3B** has triggered an immediate, massive cycle of community quantization and fine-tuning, evidenced by over 26 million downloads for the unsloth GGUF variant alone. This highlights a critical shift: the community is aggressively seeking to make large MoE architectures accessible via llama.cpp and similar local inference engines. 

Beyond text, there is a strong surge in **multimodal video generation**, with **Lightricks/LTX-2.5** dominating trends with significant download volume, suggesting that open-weight video models are maturing into production-ready tools. Simultaneously, the "uncensored" or "abliterated" niche is persisting, with multiple top-tier Qwen4 variants explicitly targeting this demographic. 

In terms of ownership, while proprietary labs (Meta, Google, Amazon, Baidu) continue to release foundational weights, the most *trafficked* models are open-weights or community-derived. The presence of specialized robotics (Dexter) and brain-decoding (Universal Brain) models indicates that LLMs are increasingly acting as central controllers for broader AI agents, moving beyond pure text generation into physical and biological interfaces. The rapid availability of ASR (Cohere) and Music (ACE) models also suggests a push toward complete, end-to-end multimodal pipelines being available in open source.

## 4. Worth Exploring

1.  **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**
    *   **Reasoning:** With 15,000 likes and massive download numbers, this is the current benchmark for open-weight video generation. It is essential for anyone building video-centric applications who wants to avoid expensive proprietary APIs.
2.  **[Cactus-Compute/mirage](https://huggingface.co/Cactus-Compute/mirage)**
    *   **Reasoning:** This model bridges zero-shot object detection with image-to-text tasks. Its high download count relative to its lower like count suggests it is a practical, "plug-and-play" utility for developers integrating computer vision into RAG or search pipelines without complex fine-tuning.
3.  **[unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)**
    *   **Reasoning:** For developers wanting to test the latest state-of-the-art MoE LLM capabilities locally, this is the definitive entry point. It offers the best balance of performance and compatibility for running a 35B-parameter model on consumer hardware.

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*