# Hugging Face Trending Models Digest 2026-12-08

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-08 06:36 UTC

---

### Today's Highlights

The Hugging Face Hub ecosystem is heavily dominated by the rapid community adoption and fine-tuning wave surrounding **Qwen4-35B-A3B**, with developers releasing a flurry of GGUF quants, abliterated variants, and uncensored models. Meanwhile, generative media and vision-language architectures are making massive waves, led by Lightricks' heavy-hitting video model and domain-specific releases from Google. Community engagement remains robust as developers push Mixture-of-Experts (MoE) architectures down to consumer-friendly quantization formats.

---

### Trending Models

#### 🧠 Language Models
* **[Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)**
  * **Author:** Amazon-FMR | **Likes:** 2,684 | **Downloads:** 27,306
  * *What it is:* A specialized conversational text-generation model from Amazon-FMR, trending for its strong open-weight dialogue performance.
* **[openbmb/MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B)**
  * **Author:** openbmb | **Likes:** 994 | **Downloads:** 16,940
  * *What it is:* An efficient 15B parameter Mixture-of-Experts text generation model delivering compact high-performance compute.
* **[black-forest-labs/flung-8b](https://huggingface.co/black-forest-labs/flung-8b)**
  * **Author:** black-forest-labs | **Likes:** 354 | **Downloads:** 2,217
  * *What it is:* An 8B language-flow model from Black Forest Labs utilizing innovative feature-extraction capabilities.

#### 🎨 Multimodal & Generation
* **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)**
  * **Author:** Lightricks | **Likes:** 14,668 | **Downloads:** 3,164,041
  * *What it is:* A premier video generation and editing powerhouse supporting single-file image-to-video and text-to-video workflows.
* **[baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG)**
  * **Author:** baidu | **Likes:** 2,750 | **Downloads:** 28,491
  * *What it is:* Baidu's feature-extraction model built on DeepSeek-VL-V2 foundations, designed for advanced vector graphic generation tasks.
* **[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)**
  * **Author:** thinkingmachines | **Likes:** 4,612 | **Downloads:** 368,402
  * *What it is:* A conversational image-text-to-text model utilizing looping recurrent depth architectures for enhanced reasoning.
* **[kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0)**
  * **Author:** kandinskylab | **Likes:** 1,240 | **Downloads:** 10,616
  * *What it is:* A powerful diffusers-based super-resolution model by Kandinsky Lab for high-fidelity image enhancement.

#### 🔧 Specialized Models
* **[google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b)**
  * **Author:** google | **Likes:** 720 | **Downloads:** 16,530
  * *What it is:* A specialized Gemma 4-derived text model tailored for biology research and computational life sciences.
* **[google/medgemma-2-E4B-it](https://huggingface.co/google/medgemma-2-E4B-it)**
  * **Author:** google | **Likes:** 437 | **Downloads:** 5,849
  * *What it is:* An any-to-any multimodal medical instruction-tuned model designed for clinical healthcare applications.
* **[mistralai/Mistral-Multimodal-Embed-1B](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B)**
  * **Author:** mistralai | **Likes:** 789 | **Downloads:** 8,338
  * *What it is:* A contrastive feature-extraction embedding model built by Mistral AI for cross-modal video-text and text-to-video retrieval.
* **[ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b)**
  * **Author:** ibm-granite | **Likes:** 792 | **Downloads:** 15,436
  * *What it is:* IBM's document parsing vision-language model optimized for precise structural document understanding.

#### 📦 Fine-tunes & Quantizations
* **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)**
  * **Author:** Qwen | **Likes:** 6,586 | **Downloads:** 133,411
  * *What it is:* The foundational Qwen4 MoE image-text-to-text model driving the week's most viral fine-tuning trend.
* **[unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)**
  * **Author:** unsloth | **Likes:** 2,527 | **Downloads:** 14,430,809
  * *What it is:* Unsloth's ultra-efficient GGUF quantization of Qwen4, which has amassed millions of local runner downloads.
* **[prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF)**
  * **Author:** prism-ml | **Likes:** 1,412 | **Downloads:** 1,205,913
  * *What it is:* An ultra-low-bit 2-bit ternary GGUF quantization pushing extreme efficiency boundaries for local LLM deployment.
* **[AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF)**
  * **Author:** AtomicChat | **Likes:** 1,487 | **Downloads:** 3,389,710
  * *What it is:* A popular uncensored community variant of Qwen4 formatted for local execution via llama.cpp.

---

### Ecosystem Signal

The model ecosystem is currently defined by the complete decentralization and rapid local optimization of open-weight Mixture-of-Experts (MoE) architectures. The release of the **Qwen4-35B-A3B** family has triggered an unprecedented wave of community engagement, with developers deploying GGUF iterations, abliterated weights, and specialized quantization schemes (such as ternary and FP8 variants) within days of the base launch. 

At the same time, specialized domain adaptation is accelerating. Google's expansion into biology and medicine via the *CellGemma* and *MedGemma* series highlights a sustained industry push toward verticalized, high-assurance scientific AI. Simultaneously, heavy generative pipelines like Lightricks' *LTX-2.5* continue to dominate raw download volumes, proving that consumer and enterprise demand for multi-second video generation remains insatiable. The open-weight movement continues to outpace proprietary ecosystems in speed of community adaptation, pushing edge-ready inference formats further into mainstream workflows.

---

### Worth Exploring

1. **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)** — Essential baseline studying for anyone looking to understand the current state-of-the-art in open-weight MoE vision-language architectures.
2. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — A must-try model for developers and creatives pushing the limits of local and single-file video generation pipelines.
3. **[prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF)** — A fascinating technical artifact representing the cutting edge of extreme 2-bit ternary quantization for resource-constrained local hardware.

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*