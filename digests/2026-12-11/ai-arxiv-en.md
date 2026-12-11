# ArXiv AI Research Digest 2026-12-11

> Source: [ArXiv](https://arxiv.org/) (cs.AI, cs.CL, cs.LG) | 50 papers | Generated: 2026-12-11 09:55 UTC

---

### Today's Highlights

Today's ArXiv submissions highlight a strong industry and academic focus on moving beyond shallow model evaluation toward rigorous reliability, autonomous self-improvement, and grounded reasoning. Researchers are increasingly tackling the complex failure modes of LLMs and multimodal agents—such as the tendency of models to exploit compression artifacts or syntax short-cuts rather than genuine temporal and physical reasoning. Additionally, significant strides are being made in fully open-weight frontier modeling (such as releasing IMO-medalist level models complete with data and training code) and the structural governance of agentic workflows to curb hallucinations in high-stakes environments.

---

### Key Papers

#### 🧠 Large Language Models
* **FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM to Study Emergent Math Reasoning** (http://arxiv.org/abs/2612.17241v1)  
  *Authors: Yi-Chia Chen, Kha Vu Chan, Manh Nguyen et al.*  
  *Introduces a fully open 32B-parameter language model—releasing code, data, and checkpoints—that achieves an International Mathematical Olympiad (IMO) medal equivalent under expert evaluation.*
* **On-Policy Self Distillation As Automatisation: When and Why Thinking Collapses in Reasoning Models** (http://arxiv.org/abs/2612.17319v1)  
  *Authors: Tommaso Green, Ava Batchkala, Henry Conklin et al.*  
  *Investigates how on-policy self-distillation causes reasoning models to automate and occasionally collapse their chain-of-thought pathways.*
* **Weighted Copula-Veto for Robust and Efficient Layer Pruning of Large Language Models** (http://arxiv.org/abs/2612.17189v1)  
  *Authors: Miyeon Kim, Yoonseo Chung, Richeng Xuan et al.*  
  *Proposes a robust layer pruning method using weighted copula-veto to aggregate divergent sensitivity metrics for efficient LLM compression.*

#### 🤖 Agents & Reasoning
* **Typed Plans, Lightweight Judges: Rethinking Representation and Verification in Tool-Calling Agents** (http://arxiv.org/abs/2612.17231v1)  
  *Authors: Akshat Pandey, Aryan Jain, Sarwari Mallela et al.*  
  *Replaces expensive reviewer models with typed structural plans and lightweight verification judges to streamline tool-calling execution.*
* **Intervened partial replay for multi-turn agent trajectory repair** (http://arxiv.org/abs/2612.17271v1)  
  *Authors: Hanav Modasiya, R. Patrick Xian, Ahmed Alaa et al.*  
  *Presents a context-aware intervention framework for repairing failed multi-turn agent trajectories without restarting tasks from scratch.*
* **ASSAY: Testing Harness Edits Where the Agent Fails** (http://arxiv.org/abs/2612.17171v1)  
  *Authors: Yang Meng, Jiachun Li, Qizheng Zhang et al.*  
  *Optimizes automatic harness evolution for LLM agents by specifically targeting and mutating test environments around failed trajectories.*

#### 🔧 Methods & Frameworks
* **Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?** (http://arxiv.org/abs/2612.17333v1)  
  *Authors: Jiacheng Zhu, Yuxiang Wei, Fred Zhang et al.*  
  *Introduces a benchmark framework to measure recursive self-improvement and AI agent capability in training language models from scratch.*
* **Anytime-Valid LLM Evaluation with Cost-Aware Adaptive Generation Depth** (http://arxiv.org/abs/2612.17256v1)  
  *Authors: Tatiana Bielakova.*  
  *Develops a statistically sound, cost-aware evaluation technique that adapts sample generation depth to reduce redundancy across clustered LLM tasks.*
* **Membrane Intelligence | Heart QC and DIWER: Architecture Level Hallucination Control Through Deterministic Governance, Evidence Reasoning, and Auditable Large Language Models** (http://arxiv.org/abs/2612.17197v1)  
  *Authors: Cristian Rodriguez Albagli, Brianna Mitchell, Mugdha Daftardar et al.*  
  *Proposes an architectural governance framework to eliminate hallucinations and enforce deterministic safety bounds in regulated LLM environments.*

#### 📊 Applications & Multimodal
* **Video and World Models Should Understand the Arrow of Time, but Can Secretly Cheat with Compression Artifacts Instead** (http://arxiv.org/abs/2612.17284v1)  
  *Authors: Jessica Bader, Mateusz Pach, Serge Belongie et al.*  
  *Reveals that video and world models solve the "Arrow of Time" test by exploiting asymmetric video codec compression artifacts rather than true physical reasoning.*
* **SoPhy: Physically Plausible Video Generation via Self-Distillation** (http://arxiv.org/abs/2612.17344v1)  
  *Authors: Md Haider Zama, David Romero, Salman Khan et al.*  
  *Leverages self-distillation to teach video diffusion models physically plausible motion and object interaction rules.*
* **DocTwin: A Paired, Factorized Dataset for Generative Document Forgery Detection** (http://arxiv.org/abs/2612.17277v1)  
  *Authors: Qianqi Yan, Richard Y. Chen, Chi Zhang et al.*  
  *Introduces a paired dataset and evaluation paradigm for spotting fine-grained generative text and number edits in digital documents.*

---

### Research Trend Signal

A dominant trend in current AI research is **"Verifiable Robustness over Surface-Level Metrics."** Across multiple domains—ranging from video understanding (where models exploit compression quirks rather than physical laws) to knowledge tracing and LLM layer pruning—the community is discovering that existing systems frequently pass benchmarks via statistical shortcuts or data leakage rather than genuine capability. Concurrently, there is an institutional shift toward *recursive self-improvement* and *full transparency* (exemplified by fully open 32B IMO-level models and agent research testbeds). Researchers are actively moving away from black-box trial-and-error toward structured, deterministic guardrails (such as typed plans and architectural governance) to make AI safe, inspectable, and production-ready for high-stakes enterprise settings.

---

### Worth Deep Reading

1. **[Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?](http://arxiv.org/abs/2612.17333v1)**  
   *Why read it:* As recursive self-improvement transitions from theoretical risk to empirical capability, this paper establishes a much-needed standardized benchmark to rigorously test whether autonomous agents can successfully conceptualize, script, and execute the training of downstream language models.
2. **[Video and World Models Should Understand the Arrow of Time, but Can Secretly Cheat with Compression Artifacts Instead](http://arxiv.org/abs/2612.17284v1)**  
   *Why read it:* This paper delivers a crucial cautionary tale for multimodal and video generation research, demonstrating that models often pass advanced physical-reasoning benchmarks by detecting low-level codec artifacts rather than truly modeling temporal dynamics.

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*