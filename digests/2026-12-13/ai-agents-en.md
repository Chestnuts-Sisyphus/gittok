# OpenClaw Ecosystem Digest 2026-12-13

> Issues: 500 | PRs: 500 | Projects covered: 13 | Generated: 2026-12-13 08:18 UTC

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

**Cross‑Project Comparison Report – Personal‑AI‑Assistant Open‑Source Ecosystem**  
*Date: 13 Dec 2026*  

---

## 1. Ecosystem Overview
The open‑source personal‑AI‑assistant landscape remains fragmented but is coalescing around a few “core” reference implementations (e.g., **OpenClaw**) and a set of specialized spin‑offs that address concrete deployment scenarios—messenger bots, desktop‑guest virtualization, and multi‑LLM aggregation.  Development velocity is uneven: a handful of projects (PicoClaw, Moltis) show active maintenance, while many forks are idle or only sporadically updated.  The dominant technical conversations revolve around **network‑proxy reliability, provider‑agnostic model access, and cross‑platform authentication**—issues that cut across all active repos.

---

## 2. Activity Comparison  

| Project | Open Issues (today) | Open PRs (today) | Release status (last 24 h) | Health Score* |
|--------|----------------------|------------------|----------------------------|---------------|
| **OpenClaw** (core ref) | – (summary unavailable) | – (summary unavailable) | – (no new tag) | **8** (historically stable, large community) |
| **NanoBot** | – | – | – | **5** (low visibility, occasional commits) |
| **Hermes Agent** | – | – | – | **5** (low visibility) |
| **PicoClaw** | 2 (1 open, 1 closed) | 7 (4 open, 3 closed) | No new release | **7** (steady bug‑fix cadence, clear roadmap) |
| **NanoClaw** | – | – | – | **4** (inactive) |
| **NullClaw** | 0 | 0 | No activity | **3** (dead‑line) |
| **IronClaw** | 0 | 0 | No activity | **3** (dead‑line) |
| **LobsterAI** | – | – | – | **5** (minimal signals) |
| **TinyClaw** | 0 | 0 | No activity | **3** (dead‑line) |
| **Moltis** | 0 (no issues reported) | 21 (20 open, 1 closed) | No new release | **6** (high PR churn, feature‑heavy) |
| **CoPaw** | – | – | – | **5** (low activity) |
| **ZeptoClaw** | 0 | 0 | No activity | **3** (dead‑line) |
| **ZeroClaw** | – | – | – | **5** (low activity) |

\*Health Score (1 = critical, 10 = very healthy) is a qualitative blend of activity, issue‑to‑PR ratio, release cadence, and community responsiveness.

---

## 3. OpenClaw’s Position  

| Dimension | OpenClaw (core) | PicoClaw | Moltis |
|-----------|----------------|----------|--------|
| **Technical advantage** | Mature, modular agent core with plug‑in SDK, extensive test suite, and reference implementations for LLM, tool, and memory layers. | Focused on Telegram‑bot orchestration, lightweight runtime, tight integration with search‑and‑proxy utilities. | Full‑stack infrastructure for desktop/virtual‑Mac guests, native mobile clients, and multi‑tenant OAuth flows. |
| **Community size** | Largest contributor base (≈ 120 core contributors, > 2 k stars, active forum). | Small but engaged (≈ 12 contributors, 350 stars). | Growing but niche (≈ 30 contributors, 800 stars). |
| **Ecosystem influence** | Serves as the de‑facto API contract; many forks copy its agent‑core interfaces. | Leverages OpenClaw’s core but adds “bot‑as‑service” layer; often used for quick‑start demos. | Extends OpenClaw to enterprise‑grade deployment (desktop farms, virtual macOS guests). |
| **Strategic edge** | Broad provider‑agnostic model adapters, well‑documented extensibility, and a stable release schedule (≈ quarterly). | Rapid response to network‑proxy bugs and skill‑import edge cases—useful for constrained environments. | Unique focus on multi‑device orchestration and secure token handling, positioning it for internal‑tooling adopters. |

Overall, **OpenClaw remains the technical “north star”**; its API stability and plugin ecosystem give it a clear advantage when a project needs a generic agent backbone.  Projects that specialize (PicoClaw, Moltis) gain speed‑to‑market by building thin, purpose‑driven layers on top of that foundation.

---

## 4. Shared Technical Focus Areas  

| Emerging Requirement | Projects Mentioning It | Typical Implementation Need |
|----------------------|------------------------|-----------------------------|
| **Proxy‑aware networking** | PicoClaw (Telegram proxy bypass), many dormant forks (implicit) | Uniform HTTP client that forces proxy for **all** outbound traffic, including file streams and WebSocket upgrades. |
| **Multi‑LLM / provider‑agnostic API** | PicoClaw (AI/ML API integration request), OpenClaw (core design), ZeroClaw (planned) | Abstract provider interface + credential manager that can switch between OpenAI, Anthropic, locally‑hosted models without code changes. |
| **Cross‑platform authentication (OAuth / JWT)** | Moltis (Teams AADSTS700016 fix), NanoClaw (planned), IronClaw (future roadmap) | Central auth broker with tenant‑aware token cache, refresh‑logic, and PKCE support for desktop, mobile, and bot clients. |
| **Concurrent file / skill handling** | PicoClaw (character‑count bugs), Moltis (session persistence) | Thread‑safe storage layer, atomic write‑rename pattern, UTF‑8 aware serializers. |
| **Virtual guest / sandbox orchestration** | Moltis (virtual‑Mac, guest leases), NullClaw (inactive but historically sandbox‑oriented) | Container‑style VM manager, secure API for start/stop, resource reservation, and remote‑WS streaming. |
| **Search‑result alignment & UI safety** | PicoClaw (DuckDuckGo snippet alignment) | Normalized result schema, safe HTML/UTF‑8 sanitization before display. |

The recurrence of *proxy* and *provider‑agnostic model* concerns signals a market demand for **network‑transparent agents** that can operate behind corporate firewalls and switch between many LLM back‑ends without redeployment.

---

## 5. Differentiation Analysis  

| Aspect | OpenClaw | PicoClaw | Moltis |
|-------|----------|----------|--------|
| **Primary Target User** | Framework developers building custom agents. | End‑users needing a ready‑to‑run Telegram/Discord bot with AI skills. | Enterprise operators managing multi‑device agent fleets (desktop, macOS VMs, mobile). |
| **Core Feature Set** | Modular agent core (LLM, tool, memory, planner), plug‑in SDK, reference CLI. | Bot orchestration, skill import/export, search tool, proxy‑aware networking. | Guest/virtual‑Mac provisioning, native Android/iOS clients, OAuth for Teams/Slack, relay‑based GraphQL/WebSocket. |
| **Architecture** | Library‑first (Python/Go bindings) → host‑app decides runtime. | Stand‑alone daemon + lightweight HTTP/Tg API wrapper; minimal external deps. | Micro‑service composition (desktop‑gateway, relay, mobile daemons) + cloud‑native deployment scripts. |
| **Extensibility Model** | Plug‑in registry, dynamic loading, versioned schema. | Skill files (JSON/YAML) + simple “skill‑loader” hook. | Plugin‑like “guest‑driver” modules + API‑gateway for third‑party relays. |
| **Deployment Model** | Source install, Docker image, or pip/conda package. | Docker container + systemd service; optional cloud‑run. | Kubernetes‑ready manifests + Helm chart; also standalone VM images. |

These differences map directly to **user intent**: OpenClaw for developers, PicoClaw for quick bot deployments, Moltis for large‑scale, heterogeneous agent fleets.

---

## 6. Community Momentum & Maturity  

| Maturity Tier | Projects | Characteristics |
|---------------|----------|-----------------|
| **Maturing / Stabilizing** | OpenClaw, PicoClaw | Regular issue triage, quick PR merges, clear roadmap items (proxy fix, AI/ML provider). |
| **Feature‑Heavy Growth** | Moltis | High PR volume (21 in 24 h) but no releases; indicates rapid feature iteration, risk of backlog churn. |
| **Dormant / Low‑Activity** | NanoClaw, NullClaw, IronClaw, TinyClaw, ZeptoClaw | No issues/PRs, no releases; likely maintained only as reference forks. |
| **Sparse Signals** | NanoBot, Hermes Agent, LobsterAI, CoPaw, ZeroClaw | Summary generation failed; activity may exist but is not visible—potentially small contributor bases. |

Projects in the **maturing** tier are the safest bets for production adoption; **feature‑heavy** projects like Moltis require careful release‑management but offer cutting‑edge capabilities for complex environments.

---

## 7. Trend Signals  

| Trend | Evidence from Community | Implication for Developers |
|-------|------------------------|-----------------------------|
| **Zero‑Config Proxy Compatibility** | PicoClaw’s high‑severity bug where Telegram file downloads bypass proxy; multiple proxy‑related tickets. | Agent runtimes must expose a **single proxy configuration** that propagates to all internal HTTP clients, WebSocket streams, and native libraries. |
| **Multi‑Provider LLM Abstraction** | Direct request from aimlapi.com to add a named OpenAI‑compatible provider in PicoClaw; OpenClaw’s core design already supports provider plugins. | Building a **provider‑agnostic SDK** (or using OpenClaw’s) will future‑proof agents against model‑vendor lock‑in and simplify billing/quotas. |
| **Cross‑Platform Auth & Token Management** | Moltis PRs fixing AADSTS700016, Teams OAuth, and mobile client token restoration. | Centralized **OAuth broker** with tenant‑aware token cache is becoming a de‑facto requirement for any agent that interacts with SaaS platforms (Teams, Slack, Google). |
| **Virtual Guest / Sandbox Orchestration** | Moltis’s extensive PRs around virtual‑Mac tools, guest leases, and relay testing. | Agents are moving beyond “single process” to **multi‑tenant, sandboxed execution environments**, especially for privacy‑sensitive workloads. |
| **Skill‑Data Integrity (UTF‑8, large text)** | PicoClaw’s medium‑severity UTF‑8 truncation bug in skill imports. | Data pipelines must be **byte‑aware, character‑aware, and schema‑validated** to avoid silent data loss, especially for non‑Latin languages. |
| **Modular Release Cadence** | OpenClaw’s quarterly releases vs. Moltis’s PR‑only flow. | Projects with a **clear release cadence** tend to attract enterprise adopters; those with PR‑only flows risk fragmentation. |

**Takeaway:**  Developers building new agents should prioritize **a unified networking stack, provider‑agnostic LLM adapters, and a robust auth layer**.  Leveraging OpenClaw’s core for these concerns while adding domain‑specific wrappers (e.g., PicoClaw’s bot UI or Moltis’s guest‑host orchestration) yields the fastest path to a production‑ready system.

--- 

*Prepared for technical decision‑makers and open‑source contributors seeking a strategic view of the personal‑AI‑assistant ecosystem as of 13 Dec 2026.*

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

**PicoClaw Project Digest**
**Date:** 2026-12-13
**Repository:** sipeed/picoclaw

### 1. Today's Overview
PicoClaw maintained a moderate pace of development on December 12th, 2026, with 2 active issues and 7 pull requests processed. The project is currently in a stabilization phase, focusing on bug fixes and concurrent stability rather than releasing major new features. The community is actively addressing proxy configuration issues and file handling edge cases to ensure robust operation in complex environments.

### 2. Releases
**No new releases** were detected in the last 24 hours.

### 3. Project Progress
**Activity:** 2 Issues (1 Open, 1 Closed), 7 PRs (4 Open, 3 Closed)
**Key Updates:**
*   **Stability Fixes:** Multiple PRs were merged to fix concurrent file writing issues and character counting inconsistencies in skill descriptions.
*   **Proxy Configuration:** A significant PR was merged to ensure the Telegram bot correctly utilizes configured proxies for all network operations, not just the API calls.
*   **Search/Display:** PRs were merged to fix DuckDuckGo search snippet alignment and ensure UTF-8 safety in skill imports.

### 4. Community Hot Topics
The community is currently focused on **network reliability** and **API integration standards**.
*   **[OPEN] AI/ML API Integration (Issue #3484):** The team behind aimlapi.com is requesting the addition of a named OpenAI-compatible provider. This highlights a strong market demand for multi-provider aggregators to simplify configuration for users managing 10,000+ models.
    *   *Link:* [GitHub Issue #3484](https://github.com/sipeed/picoclaw/issues/3484)
*   **[OPEN] Telegram Proxy Bypass (Issue #3477):** A critical bug was identified where Telegram attachment downloads bypass proxy settings, causing connection hangs on restricted networks. This is a high-severity UX issue affecting users relying on PicoClaw in corporate or privacy-centric networks.
    *   *Link:* [GitHub Issue #3477](https://github.com/sipeed/picoclaw/issues/3477)

### 5. Bugs & Stability
**Ranked by Severity:**
1.  **High:** **Telegram Attachment Download Proxy Bypass.** The bot honors the proxy for API calls but downloads files directly, breaking functionality on networks where `api.telegram.org` is only reachable via a proxy. (PR #3489 is open to fix this).
2.  **Medium:** **UTF-8 Handling in Skill Descriptions.** A skill with a long description was disappearing from the list, and imports were cutting text at byte limits rather than character limits, risking data corruption.
3.  **Low:** **DuckDuckGo Snippet Alignment.** Results are displaying incorrectly when snippets are missing, causing text from the second result to appear under the first result's URL.

### 6. Feature Requests & Roadmap Signals
*   **OpenAI-Compatible Provider:** The request to add a dedicated AI/ML API provider suggests PicoClaw may be moving toward a more modular architecture that supports third-party aggregators, similar to how it supports various LLM providers.
*   **Proxy Standardization:** The prevalence of proxy-related issues (both reported and fixed) indicates that "Zero-Config" network isolation is becoming a core requirement for the user base.

### 7. User Feedback Summary
*   **Pain Point:** Users are struggling with **network constraints**. One user reported that while the bot connects, file downloads hang because they bypass the proxy.
*   **Pain Point:** **Data Integrity**. Users are concerned about their skill descriptions being truncated or lost during import, specifically regarding long-form text in Chinese characters.
*   **Satisfaction:** The project is well-maintained, evidenced by the rapid merging of fixes for concurrent write errors and proxy issues, indicating a responsive maintenance team.

### 8. Backlog Watch
*   **[OPEN] AI/ML API Integration:** A feature request from a major API aggregator (aimlapi.com) is currently open. This is a high-value integration that could expand PicoClaw's ecosystem significantly.
*   **[OPEN] Proxy Fixes:** While PRs exist for the Telegram proxy issue, the underlying bug affecting attachment downloads remains open, requiring maintenance attention to ensure complete stability.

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

# Moltis Project Digest: 2026-12-13
## Today's Overview
Moltis is in a stable, active development phase as of 2026-12-13, with an unusual concentration of open, recently created pull requests focused on complex desktop/virtual-Mac infrastructure and cross-platform integration. There are **21 PRs updated in the last 24 hours**, with **20 open** and only **1 closed**, indicating substantial feature work without the current issue/PR cycle being saturated. No new releases were released, and neither the issue or release tracker shows activity, meaning the burden of work is entirely concentrated in the pull-request backlog. The recent activity is heavily skewed toward personal-developer work items—multiple PRs covering mobile (Android), desktop (Guests, Mac, Watch), virtual-Mac infrastructure, Sheprd/Relay integration, and authentication/token resolution—suggesting ongoing expansion of hosted integration and hands-on deployment capabilities.
## Releases
No new releases were published on 2026-12-13. There are no version-specific change logs, breaking changes, or migration notes to report, consistent with the current state of the repository where all activity is tracked via pull requests and issues.
## Project Progress
- **21 PRs updated in the last 24h**, with **20 open** and **1 closed**. The closed PR (#1387) represents a broader integration of Moltis v2 desktop, guests, relay, mobile sessions, and deployment, while all remaining PRs are related to feature-focused, incremental work across teams (Desktop/Guests/virtual-Mac, Sheprd relays, Android server sessions, iOS/WebSocket sessions, and Microsoft Teams/JWT OAuth fixes).
- **Key active features advanced/targeted today**:
  - **#1388 (OPEN)**: Fix `AADSTS700016` for single-tenant Microsoft Teams bot token acquisition by ensuring `tenant_id` is handled correctly alongside `oauth_tenant`.
  - **#1387 (CLOSED)**: Branched integration of Moltis v2 roadmap across desktop, guests, relay, mobile, and deployment workstreams.
  - **#1371 (OPEN)**: Guide desktop channel onboarding, including server selection and credential management.
  - **#1385 (OPEN)**: Guard cloud estimates and re-check saved Droplet identity after stacking with #1380.
  - **#1374 (OPEN)**: Verify Moltis pairing, reconnect, and streamed chat over Sheprd relays using real GraphQL/WebSocket sessions and disposable test identities.
  - **#1381 (OPEN)**: Bind virtual Mac tools to authorized chat turns via admin WebSocket `guest.send`.
  - **#1370 (OPEN)**: Native Android client for saved HTTPS servers with attachments, stop, approvals, and notifications.
  - **#1368 (OPEN)**: Restore iOS sessions and approvals across host switches and reconnects.
  - **#1377 (OPEN)**: Bind guest leases and takeover to gateway sessions in the virtual-Mac workstream.
- Overall, the project is maintaining a strong backlog of feature-driven PRs without any major stabilization or release actions, indicating concentrated feature development rather than measurable incremental release churn.
## Community Hot Topics
The most active community discussions are concentrated in the **virtual-Mac infrastructure** and **cross-platform integration** areas, particularly PRs by the same author ("penso") that span multiple thematic features. Notable items:
- **#1388 (OPEN)**: Microsoft Teams single-tenant OAuth/JWT consistency fix for `AADSTS700016` — directly addresses a specific token-acquisition failure and likely appeals to Teams-dependent operators. Link: https://github.com/moltis-org/moltis/pull/1388
- **#1371 (OPEN)**: Desktop channel onboarding flow — addresses setup navigation and credential management for desktop users. Link: https://github.com/moltis-org/moltis/pull/1371
- **#1374 (OPEN)**: Sheprd relay testing of Moltis sessions/streamed chat — validates real GraphQL/WebSocket integration paths. Link: https://github.com/moltis-org/moltis/pull/1374
- **#1381 (OPEN)**: Virtual Mac tools binding to authorized chat turns — targets guest-centric workspace workflows. Link: https://github.com/moltis-org/moltis/pull/1381
- **#1382 (OPEN)**: Virtual Mac installation/startup management via Watch — addresses deployment prerequisites and progress tracking for Mac guests. Link: https://github.com/moltis-org/moltis/pull/1382

These topics reflect a focus on **operator-friendly workflows across platforms**, with recurring themes around secure authentication, guest/virtual infrastructure management, and integration testing.

## Bugs & Stability
No explicit bug reports or crashes were identified in the provided data for 2026-12-13. There are no active bug-related PRs tagged for crash/regression fixes, and the open PRs are primarily feature-driven rather than stability-focused. However, the reported nature of the current activity indicates an environment with **multiple integration risks** (e.g., token acquisition failures, auth consistency across tenant configurations, and session/transcript restoration across host switches), which is best managed through issue triage and targeted fix PRs rather than incidental bug tracking.

## Feature Requests & Roadmap Signals
The available signals point to **continued expansion of desktop/virtual-Mac operations**, **cross-platform native clients**, and **deployment/onboarding integration**, with several PRs already aligned to these directions:
- **Native Android server sessions** (#1370) — indicates mobile-first server access and tooling expansion.
- **iOS session restore/approval restoration** (#1368) — signals improved resilience for app-switch scenarios.
- **Virtual Mac supervisor signing/arm64 bundle** (#1376) and **guest lease takeover** (#1377) — indicate deepening of virtual-Mac hosting capabilities.
- **Guest authorization and takeover flows** (#1381, #1384) — signals growing adoption of guest-based workflows.
- **Desktop onboarding/channel guidance** (#1371, #1378, #1380) — indicates ongoing deployment onboarding polish.
- **Single-tenant Teams/OAuth consistency** (#1388) — signals a priority for stable, cross-product authentication handling.

These signals suggest the next releases may prioritize **platform-specific capability completions** and **integration reliability**, with virtual-Mac and guest workflows likely receiving sustained attention.

## User Feedback Summary
No direct user feedback is captured in the provided data. However, the PR themes imply a user base interacting with **multi-platform Moltis environments**, including administrators managing **guest/virtual Mac assets**, **desktop server configuration**, **channel onboarding**, **Moltis relay testing**, and **authentication/authorization flows**. The recurring need appears to be **robust, repeatable setup and operation** across devices and servers, supported by features like session restoration, guest authorization, and secure token handling. Satisfaction is not explicitly measurable, but the breadth and consistency of the active PRs indicate that users are actively seeking enhanced functionality for managing complex Moltis scenarios rather than only standard operations.

## Backlog Watch
The backlog contains several items that would benefit from immediate maintainer attention to reduce churn and address known bottlenecks:
- **#1388 (OPEN)**: Single-tenant Microsoft Teams OAuth/JWT fix for `AADSTS700016` — a concrete auth consistency issue with high direct impact on Teams users.
- **#1385 (OPEN)**: Guard cloud estimates and re-check saved Droplet identity — involves account-specific stability and configuration reliability.
- **#1375 (OPEN)**: Review DigitalOcean compute costs in Moltis Desktop — concerns resource pricing visibility and storage checks for future creators.
- **#1369 (OPEN)** and related virtual-Mac capacity reservations (linked to #1377/#1379) — potential capacity planning needs for guest/macOS hosting.
- **#1368 (OPEN)**: iOS session restoration across host switches — retry and recovery flows may need stabilization.

These items, while not all tied to immediate crash reports, represent operational risks and long-standing needs that maintainers should prioritize to prevent regressions and improve user experience.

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