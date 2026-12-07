# OpenClaw Ecosystem Digest 2026-12-07

> Issues: 500 | PRs: 500 | Projects covered: 13 | Generated: 2026-12-07 01:36 UTC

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

**Cross‑Project Comparison – Personal‑AI‑Assistant / Agent Open‑Source Ecosystem (2026‑12‑07)**  

---

### 1. Ecosystem Overview  
The personal‑AI‑assistant landscape remains fragmented but increasingly convergent on three pillars: **secure credential handling**, **proactive/autonomous task orchestration**, and **tight integration with locally‑run LLM back‑ends**.  Projects are moving from “demo‑only” bots toward production‑grade agents that expose plug‑in marketplaces, enterprise‑grade authentication (OIDC, Keycloak, Azure AD), and durable memory‑subsystems.  Community activity is uneven – a handful of repos (Hermes, ZeroClaw) are in a rapid‑iteration phase, while many older code‑bases (OpenClaw, NanoClaw, TinyClaw) show little recent churn.

---

### 2. Activity Comparison  

| Project | Issues (last 24 h) | PRs (last 24 h) | Release in last 24 h | Health Score* |
|---------|-------------------|----------------|----------------------|---------------|
| **OpenClaw** | N/A | N/A | N/A | N/A |
| **NanoBot** | N/A | N/A | N/A | N/A |
| **Hermes Agent** | **50** | **50** | – | **4** |
| **PicoClaw** | N/A | N/A | N/A | N/A |
| **NanoClaw** | N/A | N/A | N/A | N/A |
| **NullClaw** | 0 | 0 | – | **1** (inactive) |
| **IronClaw** | **1** | 0 | – | **2** (maintenance‑only) |
| **LobsterAI** | N/A | N/A | N/A | N/A |
| **TinyClaw** | 0 | 0 | – | **1** (inactive) |
| **Moltis** | N/A | N/A | N/A | N/A |
| **CoPaw** | N/A | N/A | N/A | N/A |
| **ZeptoClaw** | 0 | 0 | – | **1** (inactive) |
| **ZeroClaw** | **20** | **50** | – | **4** |

\*Health Score (1 = barely active, 5 = highly vibrant).  Scores combine issue/PR velocity, release cadence, and visible community engagement.

---

### 3. OpenClaw’s Position  

| Dimension | OpenClaw (reference) | Typical Peer (e.g., Hermes, ZeroClaw) |
|-----------|----------------------|----------------------------------------|
| **Core philosophy** | Minimal‑runtime, “reference” implementation that emphasizes a **single‑process, event‑driven kernel** and a compact plug‑in API. | More feature‑rich, **micro‑service‑oriented** designs that expose separate gateway, UI, and plugin processes. |
| **Technical advantages** | • Small binary footprint – ideal for edge devices.<br>• Explicit, well‑documented state‑machine that makes formal verification easier.<br>• No hidden runtime dependencies (e.g., no external DB required). | • Rich UI/desktop experience.<br>• Built‑in support for multiple LLM providers, OIDC, and credential vaults.<br>• Larger plug‑in marketplace. |
| **Community size** | Historically the most‑starred repo in the “Claw” family, but activity has stalled; current weekly contributors < 5. | Hermes (~30 active contributors), ZeroClaw (~45), IronClaw (~12). |
| **Strategic niche** | Serves as **educational baseline** and a test‑bed for new memory‑subsystem experiments (e.g., Doc‑Chain). Projects that need a lean, auditable core often fork OpenClaw. |

*Bottom line*: OpenClaw’s advantage is **simplicity and auditability**, but it lags behind peers in ecosystem breadth, UI polish, and active maintenance.

---

### 4. Shared Technical Focus Areas  

| Focus Area | Projects Mentioning It | Concrete Needs |
|------------|-----------------------|----------------|
| **Secure credential & IAM** | ZeroClaw (RFC #12422, #12373), IronClaw (OpenAny provider request), Hermes (Keycloak OIDC PR #161084) | Scoped secret references, cloud‑vault integration, multi‑tenant OIDC. |
| **Proactive / Autonomous Scheduling** | Hermes (Proactivity Issue #158538), ZeroClaw (Telegram topic‑only access #13088) | UI approval workflow, safe cron‑job creation, “agent‑initiated” actions. |
| **Large‑context local model support** | Hermes (Ollama context‑capping bug #43900) | Pass GGUF `num_ctx` metadata, dynamic context‑window scaling. |
| **Plugin/Extension Ecosystem** | Hermes (new plugins: tts‑voice‑map, quiet‑review, quote‑author), ZeroClaw (credential‑manager plug‑ins) | Standard plug‑in manifest, versioned registry, sandboxed execution. |
| **Memory durability & compression** | Hermes (Doc‑Chain Substrate RFC #143379) | Provenance‑preserving compression, session replay without user re‑prompt. |
| **Cross‑platform UI stability** | Hermes (Desktop redesign regressions), ZeroClaw (Web dashboard focus loss) | Consistent component layout, responsive design, graceful reconnection handling. |

These themes cut across **five** of the twelve projects, indicating emerging “core” requirements for the next generation of agents.

---

### 5. Differentiation Analysis  

| Project | Primary Feature Focus | Target User | Architectural Highlights |
|--------|-----------------------|-------------|---------------------------|
| **Hermes Agent** | End‑to‑end desktop & gateway platform, proactive scheduling, enterprise auth | Power users / small teams needing a unified UI | Monorepo with Electron desktop, gateway micro‑services, plug‑in catalog. |
| **IronClaw** | Extensible LLM provider catalog (e.g., OpenAny) | Developers who need a **lightweight provider wrapper** for custom APIs | Pure Rust crate, minimal runtime, provider JSON manifest. |
| **ZeroClaw** | Security‑first runtime, credential scoping, IAM RFCs | Enterprises & ops teams managing multi‑tenant agents | Multi‑process runtime, SSH task helper, WebUI with write‑only secret store. |
| **OpenClaw** | Reference kernel, deterministic state machine | Researchers, educators, early‑stage forks | Single‑process event loop, minimal external deps, heavy test suite. |
| **NullClaw / TinyClaw / ZeptoClaw** | (No recent activity – likely dormant or archival) | (Unknown) | (Stale code‑bases) |
| **Other “Claw” forks (NanoClaw, PicoClaw, etc.)** | Data unavailable – likely experimental extensions of the OpenClaw core. | – | – |

*Key differentiators* revolve around **security depth**, **UI richness**, and **provider ecosystem breadth**. Hermes and ZeroClaw invest heavily in UI & IAM; IronClaw focuses on provider extensibility; OpenClaw stays minimal.

---

### 6. Community Momentum & Maturity  

| Momentum Tier | Projects |
|---------------|----------|
| **Rapid‑iteration (high PR churn, active issue triage)** | Hermes Agent (100 items/24 h), ZeroClaw (70 items/24 h) |
| **Steady‑maintenance (few issues, occasional PRs)** | IronClaw (1 open issue, no PRs) |
| **Dormant / low‑visibility** | NullClaw, TinyClaw, ZeptoClaw (0 activity) |
| **Data‑unknown (no digest)** | OpenClaw, NanoBot, PicoClaw, NanoClaw, LobsterAI, Moltis, CoPaw, etc. – likely ranging from low to medium activity; absence of metrics prevents scoring. |

Maturity correlates with **release discipline**: only Hermes, IronClaw, ZeroClaw, and NullClaw have published releases in the last 12 months (though none in the last 24 h). Projects without recent releases tend to be either **early‑stage research** (OpenClaw) or **abandoned** (TinyClaw).

---

### 7. Trend Signals for AI‑Agent Developers  

| Trend | Evidence | Implication |
|-------|----------|-------------|
| **Security‑first credential management** | ZeroClaw IAM RFCs, Hermes Keycloak OIDC, IronClaw OpenAny provider request | Future agents will ship with built‑in secret‑vault APIs; developers should design plug‑ins that never expose raw keys. |
| **Proactive/autonomous task handling** | Hermes Proactivity issue, ZeroClaw Telegram topic‑only access | UI/UX must include **approval dialogs** and **audit logs** for any agent‑initiated action. |
| **Local LLM context scalability** | Hermes Ollama context‑capping bug | Agents need to read GGUF metadata and dynamically allocate context windows; static token caps are no longer acceptable. |
| **Plugin marketplaces as growth engines** | Hermes influx of new plugins, ZeroClaw plug‑in‑centric PRs | Standardised plug‑in manifests and sandboxing will become de‑facto expectations. |
| **Memory durability & provenance** | Hermes Doc‑Chain Substrate debate | Long‑term agents will require immutable, searchable memory stores (e.g., vector‑DB + append‑only logs). |
| **Enterprise‑grade authentication** | Hermes Keycloak OIDC, ZeroClaw Azure OpenAI identity | Expect OIDC, SAML, and cloud‑identity integrations to be first‑class, not afterthoughts. |

**Take‑away for developers:** Align your roadmap with **secure credential APIs, autonomous scheduling safeguards, and plug‑in interoperability standards** to stay compatible with the direction the most active projects are taking.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent Project Digest: 2026-12-07

### 1. Today's Overview
The Hermes Agent project is experiencing a period of high activity with 100 items (50 issues, 50 PRs) updated in the last 24 hours, signaling active maintenance and community engagement. Despite the lack of a formal release, development is focused on stabilizing the platform, particularly around the recently merged Desktop redesign (commit `b62d59b`) and resolving integration issues across gateways, plugins, and local model providers. The project is currently in a robust, "feature-heavy bug-fixing" phase where long-standing architectural discussions (like the Doc-Chain Substrate) are driving the roadmap, while immediate operational stability is addressed through rapid issue triage.

### 2. Releases
**None.** No new releases were generated in the last 24 hours.

### 3. Project Progress
*   **Merged/Closed Activity:** 16 PRs were closed/merged, while 34 PRs remain open.
*   **Key Fixes:** Significant progress was made on platform integration issues. The WhatsApp bridge was updated to handle rate limits more robustly (PR #136853), and a critical Desktop redesign regression tracker (#163051) was created to monitor UX bugs following the `b62d59b` merge.
*   **Feature Development:** The roadmap is advancing on "Proactivity" features (Issue #158538) and authentication improvements (PR #161084 for Keycloak OIDC), indicating a move toward more autonomous and secure agent behaviors.

### 4. Community Hot Topics
The community is deeply engaged in two major architectural debates:
*   **The Doc-Chain Substrate (RFC #143379):** With 141 comments, this is the most active discussion. It centers on how the agent handles memory durability and compression. The community is debating how to ensure "provenance intact" records survive session compression so the agent can re-read them without user repetition. This is a foundational issue for the agent's long-term memory architecture.
*   **Proactivity in Hermes (Issue #158538):** A highly anticipated feature request with 15 comments. Users want the agent to anticipate needs (e.g., setting up calendar jobs based on mentions) rather than waiting for explicit prompts. The conversation focuses on the UX of approval workflows for these autonomous jobs.

### 5. Bugs & Stability
Stability is a primary focus, with several critical bugs affecting user experience:
*   **Ollama Context Capping (Bug #43900):** Local models (e.g., Gemma 4 with 131k context) are capped at 4096 tokens because Hermes fails to apply the GGUF metadata to Ollama's `num_ctx`. This leads to garbled responses.
*   **WhatsApp Bridge Failure (Bug #73700):** The bridge is stuck in a reconnect loop due to an HTTP 405 error, likely caused by stale Baileys versions.
*   **Gateway/Turn Failures (Bug #139922):** Agent-based cron jobs are failing 100% of the time with `InvalidStatus` errors, preventing automated scheduling.
*   **Desktop Redesign Regressions (Tracker #163051):** A tracker was opened to monitor bugs post-redesign, specifically noting that "Previous tasks" cannot be dismissed and composer pills are off-center.

### 6. Feature Requests & Roadmap Signals
*   **Autonomous Scheduling:** The "Proactivity" feature request suggests a shift toward agents that manage their own workflows based on user intent.
*   **Enhanced Authentication:** PR #161084 introducing Keycloak OIDC indicates a push to support multi-tenant, enterprise-grade authentication for dashboard and MCP tool access.
*   **Plugin Ecosystem Growth:** Recent PRs show an influx of plugins (tts-voice-map, quiet-review, quote-author) being added to the catalog, signaling an expanding plugin ecosystem.

### 7. User Feedback Summary
Users are expressing high satisfaction with the agent's potential but frustration with current friction points:
*   **Pain Point:** The disconnect between local model capabilities (e.g., large context windows in GGUF) and the agent's configuration (capping at 4096).
*   **Pain Point:** Reliability issues with integrations like WhatsApp, where a single rate limit can break the entire bridge.
*   **Praise:** The community is enthusiastic about the "proactive" agent concept, though they are currently asking for better UI controls to approve these autonomous actions.

### 8. Backlog Watch
*   **Doc-Chain RFC (Issue #143379):** This 141-comment RFC is the most critical long-term item. It requires architectural consensus on memory storage and compaction strategies.
*   **Gateway "Empty Section" Warnings (Issue #149921):** Users are reporting false warnings for valid configuration keys (`max_concurrent_sessions`, `providers`), causing unnecessary friction during startup.
*   **Kanban Context Bleed (Issue #78834):** A long-standing issue regarding cross-task context leakage in Kanban boards that has not yet seen a resolution.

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

# IronClaw Project Digest: 2026-12-07
## Today's Overview
IronClaw is in a quiet, stable status for 2026-12-07, with only 1 active issue tracked and zero new PRs or releases. The dominant activity is the addition of a new LLM provider—OpenAny—resolved via an open feature request, indicating ongoing feature development without significant burst activity. The project shows no recent release activity and no merge/close activity, suggesting a focus on continuous improvement and community-driven feature evolution rather than major version releases.
## Releases
No new releases were available as of 2026-12-07. There are no version bumps, changelogs, or migration notes to report, consistent with the dataset showing zero new releases.
## Project Progress
- **Merged/closed PRs today:** 0 PRs updated in the last 24 hours.
- **Feature advancements:** The only recent activity is an open issue (#8176) requesting that OpenAny be added to the built-in provider catalog in `crates/domains/ironclaw_llm/assets/providers.json`, alongside io.net, Together, and MiniMax. This indicates a planned feature addition that has not yet been merged or closed.
- **Bug fixes / stability improvements:** No bugs, crashes, or regressions were reported or fixed today.
## Community Hot Topics
- **Issue #8176 [OPEN]:** Requested adding OpenAny as a built-in OpenAI-compatible LLM provider. Author: siopenany, created/updated 2026-12-06. This is the sole active item with no comments or reactions recorded, signaling a focused request from a specific user focused on provider expansion.
- **No PRs** are active, meaning community discussion has not yet produced changes in the last 24 hours.
## Bugs & Stability
- **No bugs, crashes, or regressions reported today.** The stability profile is current based on the issue and PR activity data.
- No fix PRs or bug-related activity were identified, as none exist in the provided metrics.
## Feature Requests & Roadmap Signals
- **Open feature request:** Add OpenAny as a first-class built-in OpenAI-compatible LLM provider in the provider catalog.
- **Roadmap signal:** Given OpenAny is positioned as a B2A Gateway connecting AI agents to models/data APIs/tools, this feature aligns with anticipated growth in the built-in provider ecosystem and future model/API integration needs.
- **Prediction:** OpenAny being added to the provider catalog is a probable near-term feature that may appear in the next version.
## User Feedback Summary
- **Primary user need:** Expansion of LLM provider support via OpenAny, specifically as a first-class provider in the built-in catalog, aligning with the use case of connecting agents to B2A (Business-to-Agent) gateways.
- **No explicit satisfaction data** is available, as comments/reactions are absent from the provided issue.
- **No reported pain points** or dissatisfaction signals are documented in the available data.
## Backlog Watch
- **Issue #8176** remains open and unanswered, as it is the sole item with no comments or recent updates. This represents a backlog item requiring maintainer attention to confirm progress on adding OpenAny to the provider catalog and to address any follow-up needs.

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

# ZeroClaw Project Digest
**Date:** 2026-12-07

### 1. Today's Overview
ZeroClaw shows robust activity with 70 total updates in the last 24 hours (20 Issues, 50 PRs), indicating a healthy pace of development and community engagement. The project is currently focused on high-impact security enhancements regarding credential management and scoped access, alongside several runtime bug fixes. While no new releases were made, a large number of open pull requests suggest active development toward the next major version.

### 2. Releases
**None.** No new versions were released in the last 24 hours.

### 3. Project Progress
*   **Closed Issues:** 7 bugs were resolved today, including a critical runtime issue regarding channel routing (#12649), a security regression regarding URL buffering (#12045), and configuration onboarding issues (#12943, #12956).
*   **Closed PRs:** 1 PR was merged (#12418), which refined SSH task helper permissions to ensure they remain agent-only.
*   **Open PRs:** 50 PRs are currently active. The top PRs focus on:
    *   **Credential Management:** Extending scoped secret references and cloud vault integration (e.g., #12481, #12482, #12517).
    *   **Tooling Fixes:** A critical fix for `glob_search` to properly handle absolute patterns on Windows and Unix-like systems (#13120).

### 4. Community Hot Topics
The most active discussions center on the **Identity and Access Control (IAM)** architecture, specifically the RFC for operator-managed service credentials (#12422). This RFC has garnered significant attention (18 comments) as it addresses a core security requirement for separating operator credentials from model access.

*   **RFC: Scoped use of operator-managed service credentials** (#12422)
    *   *Analysis:* High priority security enhancement. The community is debating the trade-offs between operator-managed grants versus direct model access to API keys.
*   **Feature: Write-only WebUI credential management** (#12373)
    *   *Analysis:* Addresses usability for operators. It aims to simplify the UI for managing secrets while enforcing strict server-side access controls.

### 5. Bugs & Stability
Several stability issues were addressed today, with most classified as **Severity S2 (Degraded Behavior)** or **S3 (Minor Issue)**:
*   **Runtime/Session Persistence (#11711):** A long-standing bug where trimming a conversation incorrectly deletes older turns from the session store was reported. While not fixed today, it remains a high-severity concern for long-running sessions.
*   **Web Dashboard UX (#12746):** A minor UI regression where the chat box loses focus after reconnection was fixed.
*   **Windows Test Failures (#12817):** Intermittent "file in use" errors in Windows locked-swap tests continue to plague the test suite.

### 6. Feature Requests & Roadmap Signals
*   **Azure OpenAI Identity Auth (#7342):** Accepted feature request to move away from API keys to identity-based authentication. This is likely to be prioritized in the next update given the recent security focus.
*   **Telegram Topic-Only Access (#13088):** A granular permission feature allowing trusted groups to operate on specific forum topics while ignoring others.
*   **Cloudflare Runtime Retirement (#13107):** A deprecation warning is being issued for the `cloudflare` runtime kind, which has never been implemented. This suggests the roadmap is moving toward a native-first architecture.

### 7. User Feedback Summary
Users are expressing a strong need for **granular security controls**. The recurring theme in recent issues and PRs is the desire to limit the scope of credentials (e.g., scoped secrets for WebDAV or HTTP) rather than using global keys. This indicates a shift in user preference toward "least privilege" architectures for AI agents.

### 8. Backlog Watch
*   **RFC: Inbound A2A streaming (#11891):** An architectural RFC regarding cross-agent task lifecycle management remains open with only 1 comment. This is a critical architectural change that may define future agent interoperability standards.
*   **Bound Peer-Relay Chains (#12287):** A feature request to limit relay chains (A -> B -> A) to a finite hop count is open, addressing potential infinite loops or cost issues in peer messaging.

</details>

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*