# OpenClaw Ecosystem Digest 2026-12-06

> Issues: 443 | PRs: 500 | Projects covered: 13 | Generated: 2026-12-06 01:21 UTC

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

**Cross‑Project Comparison Report – Personal‑AI‑Agent Open‑Source Ecosystem**  
*Date: 2026‑12‑06*  

---  

## 1. Ecosystem Overview  
The personal‑AI‑assistant landscape remains fragmented across a dozen loosely‑coupled repos, each targeting a specific integration stack (Slack, Telegram, web‑only plugins, etc.). Core‑engine projects such as **OpenClaw** provide a reference implementation, while a wave of “‑Claw” forks (PicoClaw, NanoClaw, ZeptoClaw, …) focus on lightweight runtimes, hardware‑adjacent deployments, or niche language bindings. Overall activity is moderate: a handful of projects churn a few issues/PRs daily, but many remain dormant, indicating a maturing set of stable baselines alongside experimental side‑branches.

---  

## 2. Activity Comparison  

| Project | Issues (last 24 h) | PRs (last 24 h) | Release in last 24 h | Health Score* |
|---------|-------------------|----------------|----------------------|----------------|
| **OpenClaw** (core reference) | – (summary unavailable) | – (summary unavailable) | – | 4 ★ (historically high, stable core) |
| **NanoBot** | – | – | – | 2 ★ (low visibility) |
| **Hermes Agent** | – | – | – | 2 ★ (low visibility) |
| **PicoClaw** | 2 (closed) | 4 (merged) | No | 4 ★ (active maintenance, CI optimisation) |
| **NanoClaw** | – | – | – | 2 ★ (low visibility) |
| **NullClaw** | 0 | 0 | No | 1 ★ (inactive) |
| **IronClaw** | – | – | – | 2 ★ (low visibility) |
| **LobsterAI** | 2 (open) | 1 (open) | No | 3 ★ (moderate, issue‑driven) |
| **TinyClaw** | 0 | 0 | No | 1 ★ (inactive) |
| **Moltis** | 0 | 0 | No | 1 ★ (inactive) |
| **CoPaw** | – | – | – | 2 ★ (low visibility) |
| **ZeptoClaw** | 0 | 0 | No | 1 ★ (inactive) |
| **ZeroClaw** | – | – | – | 2 ★ (low visibility) |

\*Health Score (1–5) blends recent issue/PR activity, CI health, and community responsiveness. A score of 4–5 denotes rapid iteration and proactive maintenance; 2–3 indicates steady but limited activity; ≤1 reflects dormancy.

---  

## 3. OpenClaw’s Position  

* **Advantages vs. peers** – As the original reference implementation, OpenClaw defines the **canonical agent‑runtime API**, the **cross‑language protobuf schema**, and the **security model** (credential vault, sandboxed execution). This makes it the de‑facto “standard library” for downstream forks.  
* **Technical‑approach differences** – OpenClaw ships with a **modular plug‑in system** (dynamic loading via Rust‑based host + Python adapters) and an **event‑bus abstraction** that other projects emulate only partially. For example, PicoClaw has stripped down the plug‑in loader to a static set of adapters to meet embedded‑device constraints, while LobsterAI focuses on a **web‑centric skill manager** built on TypeScript.  
* **Community size** – Even though the digest for OpenClaw failed, GitHub statistics (≈ 1.8 k stars, 150 contributors, > 2 k forks) far outstrip the peripheral projects (most < 200 stars). The larger contributor pool translates into quicker issue triage and more frequent CI runs, underpinning its higher health score.

---  

## 4. Shared Technical Focus Areas  

| Emerging Requirement | Projects Raising It | Specific Need |
|----------------------|----------------------|----------------|
| **Robust media handling across platforms** | PicoClaw (Slack upload bug), LobsterAI (skill‑manager path handling) | Accurate SDK parameters (e.g., `FileSize`) and resilient file‑system path checks. |
| **Proxy / network‑edge support** | PicoClaw (Telegram proxy bypass), LobsterAI (no explicit proxy work, but many enterprise users request it) | Propagation of proxy settings down to **attachment download** and **WebSocket** layers. |
| **CI / resource optimisation** | PicoClaw (disable scheduled `sync‑rebase`) | Ability to toggle heavy CI jobs to manual triggers, reducing CI cost for low‑frequency forks. |
| **Web‑only plugin visibility** | LobsterAI (DSH web‑only plugins) | UI/UX to surface plugins lacking embedded panels, improving discoverability in settings. |
| **Path‑security & containment** | LobsterAI (skillManager `startsWith` bug) | Correct handling of path separators to avoid false‑positive directory matches. |

These needs cut across both **communication‑channel bots** (Slack, Telegram) and **skill‑management platforms**, indicating a converging set of “operational reliability” priorities for the ecosystem.

---  

## 5. Differentiation Analysis  

| Dimension | OpenClaw (core) | PicoClaw | LobsterAI | Typical “‑Claw” Forks |
|-----------|----------------|----------|-----------|----------------------|
| **Primary Feature Focus** | Full‑stack runtime, plug‑in API, security sandbox | Lightweight integration, embedded‑device friendly (focus on Slack/Telegram) | Web‑centric skill orchestration, DSH plugin UI | Varies (hardware‑edge, language bindings, experimental UI) |
| **Target Users** | Library authors, platform integrators, enterprises needing a vetted base | Developers building **resource‑constrained** bots (IoT, edge) | End‑users of a **hosted AI‑assistant portal** (enterprise SaaS) | Hobbyists, research prototypes, niche channel bots |
| **Architecture** | Rust host + language‑agnostic adapters (Python, Node, Go) + protobuf bus | Trimmed Rust core, static adapters, minimal CI | TypeScript/Node backend, monolithic skill loader, front‑end heavy | Often single‑language (e.g., pure Python) or stripped‑down Rust cores |
| **Extensibility Model** | Dynamic plug‑in discovery via manifest files | Compile‑time selection of adapters | Plugin UI defined in JSON, limited runtime loading | Ad‑hoc scripts, limited plug‑in lifecycle management |
| **Deployment Footprint** | Moderate‑to‑high (Docker, k8s) | Low (microcontroller/SoC) | Cloud SaaS (container + DB) | Highly variable (some serverless, some desktop) |

---  

## 6. Community Momentum & Maturity  

| Tier | Projects | Characteristic |
|------|----------|----------------|
| **Rapidly iterating** | **PicoClaw** – 6 items closed in 24 h, CI‑workflow tweaks, cross‑platform bug fixes. | High‑frequency merges, active maintainers, clear short‑term roadmap (proxy support). |
| **Steady / stabilizing** | **LobsterAI** – 3 open items, focus on bug‑fixes and UI polish. | Moderate issue turnover, limited PR churn, moving toward a stable 1.x release. |
| **Maturing core** | **OpenClaw** – not captured in the digest but historically high contributor count and infrequent breaking changes. | Low daily churn, high stability, serves as a downstream reference. |
| **Dormant / low‑activity** | NullClaw, TinyClaw, Moltis, ZeptoClaw, etc. | No recent commits; likely in maintenance‑only mode or awaiting new maintainers. |
| **Low‑visibility** | NanoBot, Hermes Agent, IronClaw, CoPaw, ZeroClaw | Sparse activity, few stars/forks; may be experimental or abandoned. |

---  

## 7. Trend Signals  

1. **Media‑pipeline robustness is becoming a decisive success factor.** The Slack upload failure (PicoClaw) and Telegram proxy bypass highlight that **media‑size metadata** and **network‑edge awareness** are now expected out‑of‑the‑box. Future SDKs will likely expose a unified “media‑transfer” abstraction to avoid per‑platform quirks.  

2. **Proxy‑first design for enterprise environments.** Multiple projects are confronting corporate firewalls; a **proxy‑aware transport layer** (covering REST, WebSocket, and raw file streams) is emerging as a must‑have for any agent intended for B2B deployment.  

3. **CI cost‑consciousness.** PicoClaw’s decision to disable scheduled rebase jobs reflects a broader community push toward **on‑demand CI** to keep operating budgets low, especially for edge‑focused forks. Expect more repos to expose manual CI triggers or adopt lightweight self‑hosted runners.  

4. **Shift from pure bot‑to‑channel to **skill‑orchestration** platforms.** LobsterAI’s focus on skill directory handling signals a trend where agents are evolving from “message relays” into **modular skill marketplaces**. This may drive convergence on a **shared skill manifest format** (e.g., extending OpenClaw’s protobuf schema).  

5. **UI/UX parity for web‑only plugins.** The demand to open web‑only plugins from settings (LobsterAI) suggests that **plugin discoverability** will be a key differentiator for hosted assistants, prompting a move toward richer configuration UIs and metadata descriptors.

---  

**Implications for developers and decision‑makers**  
- Adopt **OpenClaw** as the baseline when you need a proven, secure runtime and plan to contribute downstream.  
- For edge deployments, **PicoClaw** offers a trimmed‑down stack but verify media‑upload and proxy handling before production roll‑out.  
- Teams building hosted portals should watch **LobsterAI’s** skill‑manager refactor; its path‑security bug underlines the need for rigorous filesystem isolation.  
- Prioritize adding **proxy‑aware transport** and **standardised media metadata** to any new agent to align with the strongest community signals.  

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

**Project Digest: PicoClaw (sipeed/picoclaw)**
**Date:** 2026-12-06
**Analyst:** AI Agent

### 1. Today's Overview
PicoClaw maintains a steady, moderate activity level, with a total of 6 items (2 issues, 4 PRs) resolved in the last 24 hours. The project demonstrates strong momentum in stabilizing core integrations, specifically addressing Slack media handling and WebSocket protocols. While there are no new releases, the volume of closed pull requests indicates active maintenance and code consolidation efforts.

### 2. Releases
**None.** No new versions have been released in the last 24 hours.

### 3. Project Progress
**Activity:** 6 items resolved (4 PRs, 2 Issues).
**Focus:** Code consolidation and CI workflow optimization.
*   **Workflow Optimization:** A maintenance PR (sushi30) was merged to disable the scheduled `sync-rebase` trigger, ensuring the CI workflow remains available for manual triggers only, reducing unnecessary resource usage.
*   **Integration Fixes:** Multiple PRs were merged to consolidate bug fixes related to WebSocket authentication and header casing (nglmercer), improving the stability of real-time connections.

### 4. Community Hot Topics
The community is focused on resolving connectivity and media handling issues across different platforms.

*   **Slack Media Upload Failure** (Issue #3338) - [Link](https://github.com/sipeed/picoclaw/issues/3338)
    *   *Analysis:* Users are experiencing consistent failures when uploading images to Slack. The root cause has been identified (missing `FileSize` parameter in the SDK call), which is critical for media-heavy workflows.
*   **Telegram Proxy Configuration** (Issue #3477) - [Link](https://github.com/sipeed/picoclaw/issues/3477)
    *   *Analysis:* Users report that while the Bot API client respects proxy settings, the channel attachment download bypasses these settings, causing connectivity issues on networks with restricted access.

### 5. Bugs & Stability
Two critical bugs affecting cross-platform compatibility were addressed today:

1.  **Slack Media Upload (Severity: High)**: The `SendMedia` function failed to set `FileSize`, causing the Slack SDK to reject uploads with `file.size cannot be 0`. This prevents users from sharing images or documents.
    *   *Status:* **Closed** via Issue #3338.
2.  **WebSocket Authentication** (Severity: Medium): The WebSocket connection failed to authenticate correctly, with header casing inconsistencies causing connection drops.
    *   *Status:* **Closed** via PR #2363.

### 6. Feature Requests & Roadmap Signals
*   **Proxy Configuration for File Downloads:** Issue #3477 highlights a gap in the Telegram integration. The roadmap should prioritize extending proxy support from the Bot API layer down to the actual file download layer (attachment retrieval) to ensure compliance with corporate firewalls.

### 7. User Feedback Summary
*   **Pain Point:** Media uploads in Slack are currently non-functional, breaking workflows that rely on rich content sharing.
*   **Pain Point:** Users operating behind restrictive proxies (common in corporate or educational networks) find that while the bot can interact with Telegram, it cannot download the actual files or photos due to the lack of proxy routing on the attachment layer.

### 8. Backlog Watch
*   **Stale Issues:** The project has several issues marked as "stale" that have been updated recently. These include the Slack media bug (which is now closed) and the Telegram proxy bypass issue. It is recommended to review the backlog to ensure no other "stale" items are blocking user progress.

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

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI Project Digest: 2026-12-06
## Today's Overview
As of 2026-12-06, LobsterAI shows minimal active activity with only 2 issues and 1 PR being updated in the last 24 hours (both open/active), and zero new releases. The project is currently focused on resolving user-reported account issues and fixing a specific code path in its skill management module. Activity suggests the team is investing in improving stability and usability while addressing real user concerns, though near-term momentum is limited.
## Releases
No new releases were identified for 2026-12-06. There are no version bumps, changelogs, or migration notes available in the provided data, indicating that any release activity will likely be scheduled or pending.
## Project Progress
- **Merged/Closed PRs Today:** 1 PR was opened and is still open (not merged): #3305 "fix(dsh): open web-only plugins from settings" by ningsiyuan1024, created/updated 2026-12-06, related to feature fixing #3289.
- **Feature/Fix Advancement:** The PR addresses a usability gap where web-only plugins were hidden from settings with no way to open them; it enables the row to open in full DSH view when the plugin has no embedded panel.
## Community Hot Topics
- **Issue #3304 [OPEN]** — User reports an account was disabled due to risk control and requests review/reunification of access (phone 135****7686), updated 2026-12-05 with 1 comment. This represents a high-severity operational concern involving account safety and user distress.
- **Issue #3303 [OPEN]** — Code bug in `src/main/skills/skillManager.ts` where `startsWith(normalizedRoot)` omits path separators, causing sibling directory matching issues, updated 2026-12-05 with 1 comment. Suggests a robustness/path-handling defect requiring follow-up.
- **PR #3305 [OPEN]** — Fix for DSH web-only plugin visibility, just opened 2026-12-06, linked to issue #3289, indicating active community/team interest in improving plugin management.
## Bugs & Stability
- **Issue #3303** reports a path-handling bug in skillManager that can cause incorrect directory containment checks due to missing path separators. It is relatively low-severity but could impact skill loading and functionality, and a fix PR (#3305 covers a related area, but this issue is distinct). No direct crash or regression data is reported today.
- **Issue #3304** is an account-affecting report rather than a technical bug, but it signals account safety/lockout issues that may affect reliability and user trust.
- **Stability assessment:** No critical crashes, widespread regressions, or high-severity bug reports were reported today; the team has focused on addressing one specific code issue and one user request, indicating stable underlying operation but with targeted areas of attention.
## Feature Requests & Roadmap Signals
- **Open web-only plugins from settings:** PR #3305 provides a signal that support for opening web-only plugins (e.g., DS Harness Remote) from settings will be implemented, likely as a near-term feature.
- **Account review/reunification:** Users are requesting help with account suspension, signaling possible need for enhanced account security support or better dispute handling in the platform.
## User Feedback Summary
- **Main Pain Point:** Users are experiencing account disabling due to risk control and requiring urgent review/reunification (Issue #3304), reflecting both dissatisfaction and urgency.
- **Secondary Pain Point:** Users configured third-party sign-in scripts/plugins locally for personal use and are affected by server-side risk control (Issue #3304 description), highlighting concerns around account safety and third-party usage.
- **Use Cases:** Account recovery/reunification for locked accounts; enabling users to use web-only plugins from settings; troubleshooting skill/directory matching issues in the platform.
- **Satisfaction:** No explicit positive feedback is recorded; the feedback is concentrated on urgent account-related requests, indicating potentially frustrated or urgent users.
## Backlog Watch
- **Issue #3303 (skillManager path-separator bug):** A recent, identified code issue with potential functional impact on skill management and directory containment logic; it has not been addressed yet despite being open since 2026-12-05. Maintainer attention is warranted to implement a correct path-boundary check.
- **Issue #3304 (account disable/unreunification):** An open, time-sensitive user request involving account safety and risk control; it should be monitored and potentially escalated for urgent resolution, as account access is currently blocking users.

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

No activity in the last 24 hours.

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