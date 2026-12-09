# Hugging Face Trending Models Digest 2026-12-09

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-09 04:26 UTC

---

# Hugging Face Trending Models Digest (as of 2026-12-09)
## Today's Highlights
Hugging Face's trending pool in late December 2026 is dominated by a stark shift toward **high-performance image-text-to-text models** and **massive, high-quality quantization pipelines**, reflecting a demand-driven ecosystem that favors efficient, open-weight alternatives over proprietary bloated models. The **Qwen4-35B-A3B** family—drawing emphasis from its sheer popularity and download volumes—is central to this movement, driven by its strong image-text-to-text pipeline and massive adoption via GGUF distributions (e.g., `unsloth/Qwen4-35B-A3B-GGUF` with 17M+ downloads and ~2.7M weekly likes) that make it far easier for users to experiment with. **Lightricks/LTX-2.5** stands out as a leading image-to-video and text-to-video model with over 14,786 likes and 3.1M downloads, indicating a growing demand for high-quality video generation in the multimodal space. **ThinkingMachines/Inkling-2-Mini** and **baidu/Unlimited-SVG** are notable image-text-to-text leaders, pairing strong conversion of features with substantial download traffic. Separately, specialized **quantization** activity is highly active—thousands of GGUF variants exist across Qwen and other models, underscoring the rise of local, lightweight deployments.
## Trending Models
### 🧠 Language Models
**Qwen/Qwen4-35B-A3B** — *Pipeline: image-text-to-text; 7,065 likes, 155,467 downloads.* A flagship Qwen4 MoE model widely adopted across the ecosystem, designed for high-output text and image understanding, and its strong demand reflects both deployment-driven preference and the widespread use of efficient Qwen variants.
**Amazon-FMR/Ergo** — *Pipeline: text-generation; 2,754 likes, 31,798 downloads.* An open-ended conversational text-generation model focused on natural, contextual dialogue, growing in traction as a practical option for enterprise and research users seeking robust conversational output.
**openbmb/MiniCPM5-15B-A2.5B** — *Pipeline: text-generation; 1,056 likes, 22,164 downloads.* A compact Mixture of Parallelism model tuned for task-specific generation, appreciated for its balance of performance and model size, aligning with the trend toward lightweight, efficient instruction-tuned chat models.
**strata-engine/Qwen4-35B-A3B-Strata** — *Pipeline: text-generation; 629 likes, 1,024,642 downloads.* A highly popular Qwen4 variant specifically optimized for structured text generation and deployed across a large user base, positioning it as a strong, scalable text-generation option with extensive adoption.
### 🎨 Multimodal & Generation
**Lightricks/LTX-2.5** — *Pipeline: image-to-video, text-to-video, video-to-video; 14,786 likes, 3,132,479 downloads.* The standout multimodal generator, combining diffusion-based video editing and text-to-video capabilities with massive traffic, signaling a strong demand for high-quality, scalable video generation across industries.
**Qwen/Qwen4-35B-A3B-FP8** — *Pipeline: image-text-to-text; 728 likes, 118,308 downloads.* An FP8 quantized variant of the flagship Qwen4 model, designed to provide high performance with significantly reduced memory footprint, reflecting the accelerating adoption of quantization as a way to enhance accessibility and throughput.
**baidu/Unlimited-SVG** — *Pipeline: image-text-to-text; 2,844 likes, 30,993 downloads.* A specialized image-text-to-text model by Baidu, blending feature extraction with generative capabilities to address image-to-text and integration use cases, supported by meaningful demand.
**ibm-granite/granite-docling-v2-2b** — *Pipeline: image-text-to-text; 908 likes, 17,648 downloads.* A tailored GLM-based document understanding model, trending as an efficient, specialized solution for document/image analysis within enterprise workflows.
**Kandinsky-ImageSR-2.0** — *Pipeline: image-to-image; 1,257 likes, 11,062 downloads.* A dedicated image super-resolution model leveraging neural approaches, useful for improving image quality and fine-tuning synthetic image generation workflows.

**GensPI/Vidu-S3** — *Pipeline: image-to-video; 327 likes, 0 downloads.* A video-to-video avatar and video-editing model that enters the trending pool for its niche value in AI-driven creative video production, though it currently shows limited user traction.

### 🔧 Specialized Models

**CohereLabs/cohere-transcribe-2.0-nano** — *Pipeline: automatic-speech-recognition; 251 likes, 2,871 downloads.* A lightweight, audio-aware transcription model from Cohere, aimed at speed and efficiency in real-world audio processing, with practical appeal for scalable speech-to-text deployment.

**PaddlePaddle/PaddleOCR-VL-1.8** — *Pipeline: image-text-to-text; 597 likes, 34,199 downloads.* A Chinese-language OCR/visual-language model combining ERNIE4.5 with the PaddlePaddle ecosystem, trending as a robust, widely deployable solution for image-text processing in Chinese markets.

**google/medgemma-2-E4B-it** — *Pipeline: any-to-any; 509 likes, 6,873 downloads.* A general-purpose any-to-any model built on Gemma4, valued for its versatility and efficient any-to-any communication capabilities in multimodal scenarios.

**google/cellgemma-e4b** — *Pipeline: text-generation; 753 likes, 18,170 downloads.* A Gemma4 text-generation model focused on biology-related text tasks, supporting research and professional use cases with strong community engagement.

### 📦 Fine-tunes & Quantizations

**unsloth/Qwen4-35B-A3B-GGUF** — *Pipeline: image-text-to-text; 2,745 likes, 17,046,819 downloads.* The most populous Qwen4 MoE distribution on Hugging Face, combining quantized training with a GGUF pipeline that lowers the barrier to experimentation, making it a key driver of ecosystem adoption.

**ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF** — *Pipeline: image-text-to-text; 1,085 likes, 951,905 downloads.* A specialized GSQ/RCO-quantized Qwen4 variant with high volume, reflecting demand for mixed-precision, high-throughput image-text deployment tailored to specific task needs.

**AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF** — *Pipeline: image-text-to-text; 1,733 likes, 4,287,411 downloads.* A community-created uncensored Qwen4 GGUF offering, notable for its broad use and appeal to users seeking robust, uncensored multimodal capabilities.

**SC117/Qwen4-35B-A3B-abliterated-Strata** — *Pipeline: image-text-to-text; 344 likes, 331,329 downloads.* A highly optimized, abliterated Qwen4 variant targeting structured strata-driven text generation, with strong deal volume signaling optimized, production-ready deployment.

**SC117/Qwen4-35B-A3B-abliterated-UD-GGUF** — *Pipeline: image-text-to-text; 480 likes, 2,251,329 downloads.* Another Abliterated Qwen4 GGUF variant with exceptionally high download volume, demonstrating how quantization/ablation efforts are driving rapid adoption across diverse use cases.

**prism-ml/Ternary-Bonsai-2.5-27B-GGUF** — *Pipeline: text-generation; 1,447 likes, 1,237,445 downloads.* A highly optimized 2-bit ternary GGUF variant for large-scale text generation, integrating efficient quantization with strong utility, reflecting sustained demand for compact, powerful LLM deployments.

**obliteratus/Qwen4-35B-A3B-OBLITERATED** — *Pipeline: image-text-to-text; 526 likes, 147,799 downloads.* A distinct variant of the Qwen4 MoE family engineered for specific requirements, showcasing how community-built variants can capture niche and production-oriented demand.

## Ecosystem Signal

The current Hugging Face trending ecosystem is defined by **momentum in open-weight, high-performance Qwen4 and Gemma4-family models**, supported by a potent convergence of **quantization and efficient local deployment**—GGUF distributions dominate not only likes but also download volumes, confirming that users are prioritizing lightweight, modular, and accessible LLMs. The **Qwen4-35B-A3B family** is the clearest hub of ecosystem momentum, as its open-weight variants (including FP8, uncensored, and abliterated) are transforming from marginal popularity into major distribution drivers, while **quantization-focused releases** from across the stack—especially GGUF and mixed-precision variants—are underpinning a wave of lower-overhead, high-performance deployments. Multimodal demand is similarly accelerating, with both video generation (LTX-2.5 and Vidu-S3) and image-text-to-text systems moving at near-record throughput, suggesting that the ecosystem is shifting toward production-ready, broadly applicable multimodal solutions. The coexistence of **proprietary large-model work** (Amazon-FMR/Ergo, Google's medgemma and cellgemma, Lightricks/TERMS) alongside **community-weight, high-throughput quantizations** reflects a bifurcated but complementary trajectory: open-weight models serve as the foundation for scalable adoption, while quantization and specialized fine-tunes provide targeted efficiency gains for demanding use cases. Overall, the trend signals a shift toward **infrastructure-agnostic, low-friction model access**, driven by both engagement metrics and real-world download volumes, with quantization and community-specific abliteration serving as critical enablers of adoption velocity.

## Worth Exploring

1. **unsloth/Qwen4-35B-A3B-GGUF** — **Why:** With over 17 million downloads and strong weekly likes, this is the single most valuable entry point for exploring efficient Qwen4 MoE usage. Its GGUF pipeline lowers barriers to experimentation and aligns directly with the ecosystem's shifting emphasis on lightweight, modular deployments, making it an excellent starting point for evaluation, benchmarking, or production-ready testing.

2. **Lightricks/LTX-2.5** — **Why:** With 14,786 likes and over 3.1 million downloads, LTX-2.5 represents the most significant multimodal video-generation model in the pool. Its capability set (image-to-video, text-to-video, video-to-video) directly addresses a growing industry need for scalable video generation, and its scale makes it a compelling choice for research, product, and creative workflows.

3. **Qwen/Qwen4-35B-A3B-FP8** — **Why:** As an FP8-quantized variant of the flagship Qwen4, this model demonstrates how quantization is being integrated directly into mainstream multimodal workloads to improve throughput and memory efficiency. Its large download volume (118,308) combined with high performance makes it an excellent reference for comparing quantization impact on task performance and efficiency, and it represents a high-value case study for the ecosystem's quantization trends.

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*