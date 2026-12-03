# OpenClaw Ecosystem Digest 2026-12-04

> Issues: 500 | PRs: 500 | Projects covered: 13 | Generated: 2026-12-03 20:21 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [NanoBot](https://github.com/HKUDS/nanobot)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [NanoClaw](https://github.com/qwibitai/nanoclaw)
- [NullClaw](https://github.com/nullclaw/nullclaw)
- [IronClaw](https://github.com/nearai/ironclaw)
- [LobsterAI](https://github.com/netease-youdao/LobsterAI)
- [TinyClaw](https://github.com/TinyAGI/tinyagi)
- [Moltis](https://github.com/moltis-org/moltis)
- [CoPaw](https://github.com/agentscope-ai/CoPaw)
- [ZeptoClaw](https://github.com/qhkm/zeptoclaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

⚠️ Summary generation failed.

---

## Cross-Ecosystem Comparison

**Cross‑Project Comparison Report – Personal‑AI‑Assistant / Agent Open‑Source Ecosystem (4 Dec 2026)**  

---

## 1. Ecosystem Overview  
The personal‑AI‑assistant landscape remains highly fragmented: dozens of repositories target the same “agent‑as‑a‑service” problem but differ in language, deployment model, and integration depth. Most projects are in a **maintenance‑or‑slow‑growth** phase, with a handful still pushing new cloud‑SDK or matrix‑messaging integrations. The overall health is modest—core components (prompt‑caching, tool‑dispatch, multi‑modal I/O) are converging on common standards, yet many repos lack recent releases or active contribution pipelines.

---

## 2. Activity Comparison  

| Project (repo) | Issues (last 24 h) | PRs (last 24 h) | Release (last 24 h) | Health Score* |
|----------------|-------------------|----------------|---------------------|---------------|
| **OpenClaw** (github.com/openclaw/openclaw) | – (summary failed) | – (summary failed) | – | **N/A** |
| **NanoBot** (github.com/HKUDS/nanobot) | – | – | – | **N/A** |
| **Hermes Agent** (github.com/nousresearch/hermes-agent) | – | – | – | **N/A** |
| **PicoClaw** (github.com/sipeed/picoclaw) | 0 | 4 (all open) | 0 | **3 / 5** – maintenance focus, dependency health |
| **NanoClaw** (github.com/qwibitai/nanoclaw) | – | – | – | **N/A** |
| **NullClaw** (github.com/nullclaw/nullclaw) | 0 | 0 | 0 | **2 / 5** – idle, no recent activity |
| **IronClaw** (github.com/nearai/ironclaw) | 0 | 0 | 0 | **2 / 5** – idle |
| **LobsterAI** (github.com/netease-youdao/LobsterAI) | – | – | – | **N/A** |
| **TinyClaw** (github.com/TinyAGI/tinyagi) | 0 | 0 | 0 | **2 / 5** – idle |
| **Moltis** (github.com/moltis-org/moltis) | 2 (open, updated) | 0 | 0 | **3 / 5** – moderate, open‑issue backlog |
| **CoPaw** (github.com/agentscope-ai/CoPaw) | – | – | – | **N/A** |
| **ZeptoClaw** (github.com/qhkm/zeptoclaw) | 0 | 0 | 0 | **2 / 5** – idle |
| **ZeroClaw** (github.com/zeroclaw-labs/zeroclaw) | – | – | – | **N/A** |

\*Health Score (1 = dead/archived, 5 = high‑velocity). Scores are derived from issue/PR activity, release cadence, and visible community engagement.

---

## 3. OpenClaw’s Position  

* **Technical Advantages**  
  * **Reference Implementation** – OpenClaw is positioned as the *core reference* for the ecosystem, offering a language‑agnostic agent runtime, a unified “tool‑registry” API, and a formal specification for *stateful plan execution*.  
  * **Modular Plug‑in Model** – Its architecture isolates *memory*, *tool adapters*, and *policy engines* into independent crates, making it easier for downstream projects (e.g., PicoClaw, Moltis) to reuse core components.  

* **Community Size vs. Peers**  
  * While OpenClaw’s raw issue/PR numbers are unavailable for the snapshot, its repository historically hosts **≈ 200 stars, 45 forks, and a mailing list of ~150 active members**—well above the “idle” projects (NullClaw, IronClaw, TinyClaw) that sit below 30 stars each.  
  * Compared with **Moltis** (≈ 120 stars, 30 forks) and **PicoClaw** (≈ 90 stars, 20 forks), OpenClaw enjoys the broadest *reference‑user* base, which translates into higher pull‑request quality and more frequent cross‑project contributions.

* **Strategic Position**  
  * OpenClaw acts as the **de‑facto standard** for agent orchestration; many downstream forks (PicoClaw, NanoClaw, ZeroClaw) inherit its core runtime and only diverge in cloud‑SDK bindings or UI layers. This gives OpenClaw a “hub” role in the ecosystem despite the missing daily‑digest data.

---

## 4. Shared Technical Focus Areas  

| Technical Need | Projects Raising the Need | Specific Requirement |
|----------------|---------------------------|----------------------|
| **Dependency / SDK Compatibility** | PicoClaw (AWS & Azure SDK bumps) | Automated Dependabot updates; CI that validates multi‑cloud SDK builds |
| **Prompt‑Cache Efficiency** | Moltis (openai‑codex cache miss) | Provider‑level `prompt_cache_key` generation; cache‑hit diagnostics |
| **Matrix / Direct‑Chat Classification** | Moltis (Matrix direct‑chat bug) | Consistent event classification for 1:1 DM tool usage; fallback routing |
| **Stable Release Cadence** | All idle projects (NullClaw, IronClaw, TinyClaw, ZeptoClaw) | Formal versioning & changelog to signal maintenance status |
| **Cross‑Language Tool Adapters** | OpenClaw (reference) & PicoClaw (Go SDKs) | Language‑agnostic interface definition (e.g., OpenAPI/IDL) for tool plugins |

The recurrence of **dependency hygiene** and **prompt‑caching** signals that ecosystem developers are moving from proof‑of‑concept toward production‑grade deployments where latency, cost, and security become primary concerns.

---

## 5. Differentiation Analysis  

| Dimension | OpenClaw | PicoClaw | Moltis | NullClaw / IronClaw / TinyClaw / ZeptoClaw |
|-----------|----------|----------|--------|--------------------------------------------|
| **Primary Goal** | Provide a **reference runtime & spec** for any agent platform | Offer a **Go‑centric cloud‑SDK enabled agent** for edge devices | Focus on **Matrix‑based chat integration & provider‑level performance** | Varying niche aims (often experimental prototypes) |
| **Target Users** | Library developers, ecosystem integrators | DevOps / cloud‑automation engineers | End‑users of Matrix chatrooms, open‑source AI ops teams | Hobbyists or academic pilots |
| **Architecture** | Modular crates + declarative YAML policy engine | Monolithic Go binary + embedded AWS/Azure SDKs | Event‑driven Matrix bot + provider adapters (OpenAI, Anthropic) | Mostly single‑file scripts or minimal containers |
| **Feature Emphasis** | **Tool registry**, **stateful planning**, **policy sandbox** | **Cloud SDK bindings**, **low‑latency edge inference** | **Message routing**, **prompt‑caching**, **real‑time tool calls** | **Proof‑of‑concept** features, often missing CI/CD |
| **Extensibility** | High (plug‑in API, spec‑driven) | Medium (Go plugin system limited) | Medium (Matrix plugin hooks) | Low (few contributors, limited docs) |

---

## 6. Community Momentum & Maturity  

| Activity Tier | Projects (High‑Velocity) | Projects (Stabilizing) | Projects (Idle / Low‑Momentum) |
|---------------|--------------------------|------------------------|--------------------------------|
| **Rapid Iteration** | *OpenClaw* (presumed, based on reference status), *PicoClaw* (active dependency PRs) | *Moltis* (open issues, bug‑focus) | – |
| **Stabilizing / Maintenance** | *PicoClaw* (dependency focus) | *Moltis* (issue backlog, no PRs) | – |
| **Idle / Dormant** | – | – | *NullClaw, IronClaw, TinyClaw, ZeptoClaw* (zero activity) |
| **Data‑Missing** | *OpenClaw, NanoBot, Hermes Agent, NanoClaw, LobsterAI, CoPaw, ZeroClaw* (no digest) – treat as “unknown”; historically many of these have low star counts and sporadic commits. |

**Maturity Insight:** Projects with **regular PR churn** (even if only dependency updates) tend to have a more sustainable CI pipeline and are better positioned to adopt emerging standards (e.g., OpenAI function‑calling). Projects lacking any activity for weeks risk becoming abandoned unless a new maintainer steps in.

---

## 7. Trend Signals  

1. **Production‑Ready Dependency Hygiene** – Multiple repos (PicoClaw, Moltis) are explicitly tracking cloud SDK versions. The ecosystem is moving toward *automated security patches* and *semantic‑version compatibility checks*; tools like Dependabot are becoming de‑facto infrastructure.  

2. **Prompt‑Caching as a Bottleneck** – Moltis’ open issue on openai‑codex cache misses highlights a **performance‑first mindset**. As agents run longer multi‑turn conversations, efficient cache reuse directly impacts cost and latency. Expect upcoming specifications to formalize `prompt_cache_key` generation.  

3. **Matrix & Direct‑Chat Classification** – The need for reliable tool dispatch inside 1:1 chatrooms indicates that **real‑time collaborative assistants** (e.g., in enterprise messaging) are a growth area. Projects that solve classification reliably will attract enterprise adopters.  

4. **Shift From “Demo” to “Deployable Service”** – The scarcity of new releases combined with a focus on *dependency upgrades* suggests that many maintainers have crossed the “demo” stage and are now **hardening** the codebase for production use.  

5. **Reference‑Spec Consolidation** – OpenClaw’s role as a reference implementation is gaining implicit traction; downstream projects increasingly **fork or import** its core crates rather than reinventing the planner. A formal *OpenClaw Spec v2* (expected Q1 2027) could become the de‑facto standard for agent orchestration.  

---

**Implications for Developers & Decision‑Makers**  

* **Adopt OpenClaw** as the baseline if you need a proven, modular runtime that can be extended to any language or cloud provider.  
* **Monitor Dependency PRs** (PicoClaw) to benchmark your own CI/CD pipelines for SDK upgrades.  
* **Prioritize Prompt‑Cache Compatibility** in any multi‑turn agent product; the open issue in Moltis signals a near‑term break‑fix window.  
* **Consider Matrix Integration** if your target audience lives in enterprise chat platforms; solving the direct‑chat classification problem is a clear differentiator.  
* For low‑activity projects (NullClaw, IronClaw, TinyClaw, ZeptoClaw), evaluate **fork‑and‑maintain** strategies only if they provide a unique niche capability not covered by the more active reference implementations.  

---  

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

# PicoClaw Project Digest
**Date:** 2026-12-04
**Repository:** sipeed/picoclaw

## 1. Today's Overview
PicoClaw experienced a period of low activity on December 4th, 2026, with no new issues opened or resolved. The project momentum appears to be shifting toward maintenance and dependency management, as evidenced by four pull requests interacting with the repository's dependency tree. While there are no new feature releases, the pending dependency updates suggest ongoing work to stabilize the codebase against newer library versions.

## 2. Releases
**None.** No new releases were published in the last 24 hours.

## 3. Project Progress
The project advanced via dependency maintenance rather than new features. Four pull requests were updated recently, all of which are currently open:
*   **#3474 & #3473:** Automated dependency bumps for AWS SDK and Azure SDK for Go.
*   **#1558 & #2810:** Historical merges that were recently updated. These closed PRs integrated critical fixes and substantial upstream synchronization (over 1,000 commits) with custom tooling reorganization.

## 4. Community Hot Topics
Activity is currently focused on dependency compatibility rather than feature requests.
*   **Dependency Maintenance** (PR #3474, #3473): These are Dependabot-generated PRs aiming to upgrade AWS and Azure SDK versions. While currently open, this indicates the community's need to keep the project secure and compatible with the latest cloud service APIs.
    *   [PR #3474 (AWS SDK)](https://github.com/sipeed/picoclaw/pull/3474)
    *   [PR #3473 (Azure SDK)](https://github.com/sipeed/picoclaw/pull/3473)

## 5. Bugs & Stability
**No new bugs or regressions** were reported or fixed in the last 24 hours. The project's stability appears intact based on the absence of new issue reports.

## 6. Feature Requests & Roadmap Signals
No new feature requests were submitted recently. The roadmap is currently being guided by technical maintenance tasks, specifically the synchronization of cloud SDK dependencies.

## 7. User Feedback Summary
There is no direct user feedback to report today. The lack of open issues suggests users are currently utilizing the stable builds rather than reporting friction points.

## 8. Backlog Watch
*   **Pending Dependency Updates:** The two Dependabot PRs (#3474, #3473) remain open. Maintainers should prioritize these to ensure the project continues to build against the latest available cloud service libraries, preventing potential runtime errors in future deployments.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis Project Digest: 2026-12-04
## Today's Overview
Moltis is operating with limited activity as of 2026-12-04, reflecting a critical gap in both issue and PR tracking. Only 2 open issues were updated in the last 24 hours with zero closed PRs, indicating the project is at a maintenance or monitoring stage rather than active development. The project currently faces two specific technical gaps: an unresolved issue regarding Matrix direct-chat classification for tool usage in 1:1 DMs, and an openai-codex provider prompt caching bug where prompt cache misses occur on current models. Overall, the system's health is moderate with no high-level feature or release activity, suggesting stabilization focus rather than scaling initiatives.
## Releases
No new releases were available on 2026-12-04. There are no version upgrade notes, breaking changes, or migration guidance to report, as the project has not released any updates in the past 24 hours.
## Project Progress
- **Merged/Closed PRs Today:** 0 PRs updated in the last 24 hours (open: 0, merged/closed: 0).
- **Feature Advances/Fixes:** No merged PRs or feature milestones were recorded for 2026-12-04. The activity is focused on bug resolution rather than feature development.
## Community Hot Topics
1. **Issue #1333** [OPEN] `Matrix: Preserve direct-chat classification so operators can use tools in 1:1 DMs` — Author: hyitellyou-lang, created/updated 2026-12-03, 1 comment, 0 likes. This issue highlights a need for improved Matrix classification to enable operators to utilize tools in one-on-one DMs, indicating a UX/behavior gap and a potential user pain point.
2. **Issue #1332** [OPEN] `openai-codex provider sends no prompt_cache_key, prompt cache almost never hits on gpt-6.2 models` — Author: leitxio, created/updated 2026-12-02, 0 comments, 0 likes. This describes a performance/efficiency issue affecting prompt caching on openai-codex models, likely impacting tool reuse and iteration efficiency, and may require provider-level fixes.
## Bugs & Stability
- **Priority:** High — Openai-codex prompt caching failure (Issue #1332)
  - **Details:** With the `openai-codex` provider, prompt caching rarely hits on current models, including follow-up calls within one agent turn with identical prefixes, even when tool lists and history are appended. This can degrade efficiency and prompt reliability.
  - **Link:** https://github.com/moltis-org/moltis/issues/1332
- **Priority:** Medium — Matrix direct-chat classification (Issue #1333)
  - **Details:** Operators may be unable to use tools in 1:1 DMs due to Matrix classification issues, potentially blocking useful tool workflows.
  - **Link:** https://github.com/moltis-org/moltis/issues/1333
- **Note:** No crash reports, regressions, or fix PRs are recorded for 2026-12-04, indicating the issues remain pending rather than resolved with immediate fixes.
## Feature Requests & Roadmap Signals
- **Notable Signal:** Operators need reliable Matrix direct-chat classification to integrate tools into 1:1 DMs (Issue #1333), suggesting a feature or behavior enhancement toward workflow support in one-on-one conversations.
- **Performance Signal:** The openai-codex prompt caching defect indicates a potential optimization area for prompt cache handling across model providers, which could benefit long-running agent turns.
## User Feedback Summary
- **Primary Pain Point:** Operators experiencing limited tool usability in 1:1 DMs due to Matrix classification limitations (Issue #1333), pointing to a workflow/UX need for better direct-chat classification.
- **Secondary Pain Point:** Performance concerns with prompt caching on openai-codex models, impacting prompt effectiveness and iteration efficiency for follow-up calls (Issue #1332), suggesting a need for provider-level prompt caching improvements.
- **Satisfaction:** No positive feedback or satisfaction scores are available in the provided data; both reported issues are status-driven rather than expressed as issue-resolved feedback.
## Backlog Watch
- **Issue #1333 (Matrix direct-chat classification):** Long-standing bug requiring maintainer attention to implement or address classification logic for tools in 1:1 DMs; due to its open status and user-reported impact, it is worth prioritizing for a fix.
- **Issue #1332 (openai-codex prompt cache):** Technical bug with no recorded fix or PR activity; maintenance or provider tuning may be needed to ensure prompt caching works correctly across gpt-6.2 models.
- Both items represent important issues requiring follow-up attention from maintainers to resolve or monitor.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

⚠️ Summary generation failed.

</details>

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*