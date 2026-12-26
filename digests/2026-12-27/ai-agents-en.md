# OpenClaw Ecosystem Digest 2026-12-27

> Issues: 500 | PRs: 500 | Projects covered: 13 | Generated: 2026-12-26 23:14 UTC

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

Here is the cross-project analytical report based on the December 27, 2026 digest data.

---

## 1. Ecosystem Overview
The open-source personal AI assistant and agent ecosystem demonstrates significant divergence in daily developer momentum, spanning hyper-active production platforms to silent, maintenance-focused repositories. Current core engineering efforts are pivoting beyond basic prompt engineering toward enterprise-grade runtime sandboxing, modular memory backends, and precise provider cost tracking. Security governance—specifically around scheduled agent task isolation and private vulnerability disclosure—is emerging as a top operational priority across active runtimes. While several niche projects showed zero 24-hour activity, leading engines are aggressively driving towards major v1.0.0 architecture milestones.

---

## 2. Activity Comparison

| Project | Active Issues | Active PRs | Release Status | Health & Activity Score |
| :--- | :---: | :---: | :--- | :--- |
| **ZeroClaw** | 20 | 50 | No release today | **High** (Rapid core iteration toward v1.0.0) |
| **IronClaw** | 1 | 0 | No release today | **Low** (Stale; pending security governance item) |
| **NullClaw** | 0 | 0 | No release today | **Inactive** (0 activity in 24h) |
| **TinyClaw** | 0 | 0 | No release today | **Inactive** (0 activity in 24h) |
| **ZeptoClaw** | 0 | 0 | No release today | **Inactive** (0 activity in 24h) |
| **OpenClaw** | N/A* | N/A* | N/A* | *Data Unavailable (Summary Failed)* |
| **NanoBot** | N/A* | N/A* | N/A* | *Data Unavailable (Summary Failed)* |
| **Hermes Agent** | N/A* | N/A* | N/A* | *Data Unavailable (Summary Failed)* |
| **PicoClaw** | N/A* | N/A* | N/A* | *Data Unavailable (Summary Failed)* |
| **NanoClaw** | N/A* | N/A* | N/A* | *Data Unavailable (Summary Failed)* |
| **LobsterAI** | N/A* | N/A* | N/A* | *Data Unavailable (Summary Failed)* |
| **Moltis** | N/A* | N/A* | N/A* | *Data Unavailable (Summary Failed)* |
| **CoPaw** | N/A* | N/A* | N/A* | *Data Unavailable (Summary Failed)* |

*\*Note: Telemetry generation failed for these items on the report date.*

---

## 3. OpenClaw's Position
OpenClaw serves as the reference blueprint and naming benchmark across the "Claw" ecosystem variant family (ZeroClaw, IronClaw, PicoClaw, NanoClaw, NullClaw, ZeptoClaw, TinyClaw). 

* **Architectural Baseline**: While derivative frameworks split into ultra-lightweight variants (e.g., NullClaw, ZeptoClaw) or heavy-duty enterprise engines (ZeroClaw), OpenClaw represents the foundational core specification for standard agent execution loops and tool integrations.
* **Peer Dynamics**: ZeroClaw currently leads the ecosystem in raw feature development speed (50 PRs updated, goal supervision architectures, multi-provider fixes), while specialized variants like IronClaw focus on dedicated execution environments (Reborn runtime).
* **Ecosystem Standing**: As the baseline repository, OpenClaw sets the reference design patterns that downstream implementations adapt for embedded, edge, or high-concurrency cloud environments.

---

## 4. Shared Technical Focus Areas

1. **Security Sandboxing & Task Isolation**
   * **Projects Involved**: *ZeroClaw*, *IronClaw*
   * **Emerging Requirement**: Preventing background agent jobs (cron tasks, shell commands) from escalating access to host file paths or exposed API keys. ZeroClaw introduced dedicated sandboxing for scheduled execution (`#13327`), while IronClaw users highlighted security reporting risks in its Reborn runtime environment (`#8184`).

2. **Memory Persistence & Database Decoupling**
   * **Projects Involved**: *ZeroClaw*
   * **Emerging Requirement**: Mitigating backend friction caused by heavy SQL dependencies. Developers are actively seeking lightweight, native vector/key-value storage adapters (e.g., Turso memory backend PR `#12784`) and fixing deep memory provenance/consolidation bugs (`#10755`).

3. **Multi-Channel Context & Cost Enforcement**
   * **Projects Involved**: *ZeroClaw*
   * **Emerging Requirement**: Preventing context bloat over IM platforms (Telegram, WhatsApp, Mattermost) caused by full-history re-prefilling on every turn (`#13549`). Active work centers on preserving explicit turn-context while keeping model provider cost metering (Azure, Bedrock, Copilot) accurate.

---

## 5. Differentiation Analysis

```
+-----------------------------------------------------------------------------------+
|                                 ZeroClaw                                          |
|  - Target Users: Enterprise & Multi-channel deployment engineers                 |
|  - Feature Focus: Goal supervision, memory reranking, multi-LLM cost limits       |
|  - Architecture: Modular provider layer, WebUI dashboard, cron sandbox            |
+-----------------------------------------------------------------------------------+
                                         |
                                         v
+-----------------------------------------------------------------------------------+
|                                 IronClaw                                          |
|  - Target Users: System-level agent developers / Reborn runtime users             |
|  - Feature Focus: Security posture, custom runtime execution                      |
|  - Architecture: Lightweight runtime core                                         |
+-----------------------------------------------------------------------------------+
                                         |
                                         v
+-----------------------------------------------------------------------------------+
|                   Minimalist Variants (NullClaw, ZeptoClaw, TinyClaw)             |
|  - Target Users: Edge, embedded, or specialized minimal-footprint deployments     |
|  - Feature Focus: Minimal dependency footprint                                    |
|  - Architecture: Stripped-down execution kernels                                  |
+-----------------------------------------------------------------------------------+
```

---

## 6. Community Momentum & Maturity

* **High Momentum / Rapid Iteration Tier**: **ZeroClaw**
  * *Signal*: 50 updated PRs, 20 active issues, active v1.0.0 roadmap tracking (`#12712`), high velocity across provider bug fixes, UI caching, and core architecture proposals (`#11882`).
* **Low Activity / Maintenance Tier**: **IronClaw**
  * *Signal*: Single open security issue (`#8184`), 0 PR activity over 24 hours; indicates low churn or pending maintainer review cycle.
* **Silent Tier**: **NullClaw**, **TinyClaw**, **ZeptoClaw**
  * *Signal*: Zero issue/PR changes in the last 24 hours, characteristic of mature stable states or low daily contributor activity.

---

## 7. Trend Signals for AI Agent Developers

1. **Production-Ready Vulnerability Governance**: As personal AI agents gain write permissions and access to user channels, maintainers must establish standard vulnerability reporting channels (`SECURITY.md`, private security advisories). Lack of private reporting avenues (as noted in IronClaw `#8184`) is becoming an immediate trust barrier for adoption.
2. **First-Class Memory Reranking & Local Storage**: Standalone RAG pipelines are giving way to integrated, native memory layers with candidate reranking (`#12022`) and low-overhead local storage drivers (Turso, SQLite alternative integrations).
3. **Strict Execution Epochs & Deferred Control**: Large architectural moves like ZeroClaw’s Goal Supervision (`#11882`) signal a move toward structured execution epochs with human-in-the-loop approval scopes for autonomous agents.
4. **Context-Window Optimization for IM Gateways**: Multi-channel messaging integration (WhatsApp, Telegram) requires explicit session turn-state caching to prevent token wastage caused by redundant chat history re-hydration.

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

⚠️ Summary generation failed.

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

# IronClaw Project Digest: 2026-12-27
## Today's Overview
IronClaw's project activity is markedly quiet over the past 24 hours, with only **1 open issue** and **0 new pull requests**, indicating no recent development or merge activity. The sole activity is a pending security report from user 90ICEDA (Issue #8184), filed on 2026-12-26 regarding the missing SECURITY.md, disabled private vulnerability reporting, and unresolved issue #6000 on how to report. Overall, the project is in a stable, low-activity state with no major milestones advancing or resolved today.
## Releases
No new releases were identified for 2026-12-27; there are **no version changes, breaking changes, or migration notes** to document.
## Project Progress
- **Merged/closed PRs today: 0**. No pull requests were updated or merged in the past 24 hours.
- **Feature advancement/fixes today: none** — the only activity is the submission of an open issue requesting a security reporting mechanism, which has not been addressed via any linked PR.
## Community Hot Topics
- **Issue #8184 [OPEN] Private channel needed to report a security issue (1.4.1)** — Author: 90ICEDA, Created/Updated: 2026-12-26. This is the only active item, representing a recurring need for security reporting over releases and a lack of private channel support. URL: https://github.com/nearai/ironclaw/issues/8184. The underlying need is clear: maintainer-controlled disclosure of security vulnerabilities and improvements to reporting workflows.
## Bugs & Stability
- **No bugs, crashes, or regressions reported today** in the dataset.
- No fix PRs are linked to any reported issue, and no stabilization or resolution action is recorded for Issue #8184.
## Feature Requests & Roadmap Signals
- **Private security reporting and secure issue submission** is the dominant signal. User 90ICEDA explicitly requests enabling private channel reporting for the Reborn runtime due to missing SECURITY.md and disabled vulnerability reporting. This suggests a likely next-variant feature: secure, private reporting infrastructure for vulnerabilities, likely addressed in the next release cycle.
## User Feedback Summary
- **Primary pain point**: Users seeking to report security issues in the Reborn runtime lack a private channel and are relying on public/open reporting paths, which is identified as unhelpful.
- **Use case**: Operators and reviewers need a reliable mechanism to escalate security concerns, ideally within the maintenance/release process.
- **Satisfaction/dissatisfaction**: Mixed; users are reporting the gap directly (Issue #8184), indicating dissatisfaction with current reporting coverage.
## Backlog Watch
- **Issue #8184** — A security issue reporting gap in version 1.4.1 that remains open and unaddressed. It directly impacts security posture and user trust, and it has been stale since 2026-12-26. Maintainer attention is recommended to enable private reporting and resolve issue #6000 (references to how to report) to mitigate the risk.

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

⚠️ Summary generation failed.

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

**Project Digest: ZeroClaw (github.com/zeroclaw-labs/zeroclaw)**
**Date:** 2026-12-27

### 1. Today's Overview
ZeroClaw maintains a robust development cadence with 20 active issues and 50 pull requests updated in the last 24 hours. The project is currently focused on stabilizing the runtime environment, specifically addressing security sandboxing for cron jobs and improving provider compatibility across major AI models (Bedrock, Azure OpenAI, Copilot). While no new releases were issued, the high volume of open PRs indicates active development towards a v1.0.0 roadmap milestone.

### 2. Releases
*   **None.** No new releases were published in the last 24 hours.

### 3. Project Progress
*   **Runtime & Security:** Significant progress was made on confining shell and cron jobs. PR #13327 introduces strict sandboxing for scheduled tasks, preventing them from accessing provider keys or arbitrary filesystem paths—a high-risk security enhancement.
*   **Provider Fixes:** Multiple PRs were merged to correct token counting and cache handling for Bedrock, Azure OpenAI, and Gemini, ensuring accurate cost tracking and billing for users.
*   **Web Dashboard:** UX improvements were made to the session management and tool catalog caching to prevent stale data and blank session accumulation.

### 4. Community Hot Topics
*   **Roadmap to v1.0.0 (#12712):** The primary tracker for the project's future. With 9 comments and 1 reaction, this is the central discussion point for version planning and architectural intent.
    *   *Link:* [Issue #12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)
*   **Memory Provenance Bug (#10755):** A high-risk bug regarding memory consolidation logic has garnered attention, indicating a need for deeper investigation into memory data integrity.
    *   *Link:* [Issue #10755](https://github.com/zeroclaw-labs/zeroclaw/issues/10755)
*   **Goal Supervision Architecture (#11882):** A massive, size:XL PR proposing a new supervision layer for execution epochs and deferred controls.
    *   *Link:* [PR #11882](https://github.com/zeroclaw-labs/zeroclaw/pull/11882)

### 5. Bugs & Stability
*   **S1 - Workflow Blocked:**
    *   **WhatsApp Document Attachments (#13738):** Inbound non-image documents are not persisted to the workspace, causing the model to miss file references.
        *   *Link:* [Issue #13738](https://github.com/zeroclaw-labs/zeroclaw/issues/13738)
    *   **SOP Editing Bug (#13722):** The WebUI allows editing the wrong row when deleting a middle step in a SOP, blocking workflow completion.
        *   *Link:* [Issue #13722](https://github.com/zeroclaw-labs/zeroclaw/issues/13722)
*   **S2 - Degraded Behavior:**
    *   **Channel Re-prefill (#13549):** Mattermost/Telegram sessions re-prefill the entire history on every message due to unpersisted turn-context data.
        *   *Link:* [Issue #13549](https://github.com/zeroclaw-labs/zeroclaw/issues/13549)
    *   **Direct Message Ignoring (#13632):** When reply pacing is enabled, the bot ignores direct messages, treating them like group chats.
        *   *Link:* [Issue #13632](https://github.com/zeroclaw-labs/zeroclaw/issues/13632)
*   **S3 - Minor Issue:**
    *   **Bedrock Image Marker (#13728):** Unclosed `[IMAGE:` markers cause text repetition in Bedrock requests.
        *   *Link:* [Issue #13728](https://github.com/zeroclaw-labs/zeroclaw/issues/13728)

### 6. Feature Requests & Roadmap Signals
*   **Turso Memory Backend:** PR #12784 proposes adding a native local Turso backend for fresh stores. This addresses the dependency policy issues with SQLite and PostgreSQL, potentially offering a lightweight alternative for production deployments.
    *   *Link:* [PR #12784](https://github.com/zeroclaw-labs/zeroclaw/pull/12784)
*   **External Memory Rerank:** Feature request #12022 for an opt-in external rerank stage over memory candidates is currently in progress, suggesting advanced memory retrieval capabilities are on the roadmap.

### 7. User Feedback Summary
Users are heavily focused on **operational stability** across different channels (WhatsApp, Telegram, DingTalk) and **cost enforcement**. Recent feedback highlights a disconnect in configuration parsing (e.g., `cost.enforcement.mode` being ignored) and data persistence failures (SOPs, memory, and document attachments). The community is also actively testing the new Goal supervision architecture and WebUI improvements, providing detailed feedback on UX flaws like the SOP editor and dashboard caching.

### 8. Backlog Watch
*   **Memory Consolidation (#10755):** A high-risk bug from September regarding memory preference provenance is still open. It requires careful handling to prevent data loss during consolidation.
*   **MariaDB Memory Support (#4668):** A feature request from March requesting MariaDB support is still pending. This is a gap for users locked into MariaDB ecosystems.
*   **Session Execution Scopes (#13083):** A large, size:XL feature PR from December regarding execution scopes and approval replies has no comments yet, suggesting it may need author attention to progress.

</details>

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*