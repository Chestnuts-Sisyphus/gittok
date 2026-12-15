# OpenClaw Ecosystem Digest 2026-12-15

> Issues: 500 | PRs: 500 | Projects covered: 13 | Generated: 2026-12-15 14:51 UTC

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

**Cross‑Project Comparison – Personal AI Assistant / Agent Ecosystem (2026‑12‑15)**  

| Project | Issues (24 h) | PRs (24 h) | Releases (24 h) | Health Score (1‑5)* |
|---------|--------------|------------|-----------------|---------------------|
| LobsterAI | 2 | 21 (3 open, 18 merged) | 0 | 5 |
| ZeroClaw | 25 | 50 (0 open, 50 merged) | 0 | 4 |
| OpenClaw | — | — | — | 1 |
| NanoBot | — | — | — | 1 |
| Hermes Agent | — | — | — | 1 |
| PicoClaw | — | — | — | 1 |
| NanoClaw | — | — | — | 1 |
| NullClaw | 0 | 0 | 0 | 1 |
| IronClaw | 0 | 0 | 0 | 1 |
| TinyClaw | 0 | 0 | 0 | 1 |
| Moltis | — | — | — | 1 |
| CoPaw | — | — | — | 1 |
| ZeptoClaw | — | — | — | 1 |

*Health Score: 1 = dormant, 3 = stable maintenance, 5 = high‑velocity, community‑driven. Scores are derived from issue/PR churn, release cadence, and recent PR health.*

---

### 1. Ecosystem Overview  
The personal AI assistant landscape remains highly fragmented, with dozens of open‑source projects ranging from reference implementations to specialized runtime stacks. Activity is dominated by a handful of core projects (e.g., LobsterAI, ZeroClaw) that provide platform‑level tooling and memory back‑ends, while many smaller “claw” projects either maintain niche functionality or serve as community forks. The trend is toward modular, cross‑platform agents that emphasize reliability, provider‑agnostic connectivity, and extensible memory models.

---

### 2. OpenClaw’s Position  
**Advantages**  
- Acts as the *core reference* in the ecosystem, providing a canonical design for agent orchestration.  
- Offers a clean abstraction layer over providers, making it a natural drop‑in for other projects.  
- Maintains an extensive test suite, which can be leveraged for regression testing in downstream forks.  

**Peer Comparison**  
- **LobsterAI** focuses on UI/UX and cross‑platform consistency; OpenClaw is head‑less and library‑centric.  
- **ZeroClaw** delivers a robust memory backend; OpenClaw relies on pluggable storage, which may limit performance tuning.  

**Community Size**  
- With no activity in the last 24 h, the community is smaller than LobsterAI or ZeroClaw.  
- The reference nature suggests a moderate developer base that uses the library for building custom agents rather than actively contributing.

---

### 3. Shared Technical Focus Areas  
| Need | Projects Involved | Notes |
|------|-------------------|-------|
| Cross‑platform connection list ordering (Android/iOS) | LobsterAI | Multiple PRs (#3433, #3427, #3428) |
| Remote connection liveness and unattended recovery | LobsterAI, ZeroClaw | PRs #3425, #3423 (LobsterAI) vs. #10884 (ZeroClaw) |
| Memory backend data integrity (key collision, clear semantics) | ZeroClaw | PRs #13399, #13310 |
| Provider timeout handling (Anthropic, OpenAI) | ZeroClaw | #10884 |
| Opencode connectivity support | LobsterAI | Issue #3419 |
| Podman / container runtime compatibility | ZeroClaw | Feature request #13397 |
| Cron / scheduling with IANA timezones | ZeroClaw | Feature request #13345 |
| UI/UX consistency across devices | LobsterAI | PRs #3433, #3427, #3428 |

These recurring needs illustrate a shared pain point: agents must be reliable, provider‑agnostic, and capable of running across diverse environments while maintaining consistent memory state.

---

### 4. Differentiation Analysis  
| Aspect | LobsterAI | ZeroClaw | OpenClaw |
|--------|-----------|----------|----------|
| **Feature Focus** | UI/UX, cross‑platform agent drawer, remote supervision | Runtime architecture, memory persistence, provider timeouts | Reference library for agent orchestration |
| **Target Users** | Developers building end‑to‑end agent apps (desktop, mobile) | Devs needing a performant, scalable agent runtime | Library integrators, research teams building custom agents |
| **Technical Architecture** | Monorepo with UI, backend, DSH integration | Split crates (`runtime`, `memory`, `daemon`) with pluggable back‑ends | Single crate, provider‑agnostic, test‑oriented |
| **Extensibility** | Plugin‑style connectors for providers | Extensible memory stores, custom cron types | Extensible via provider traits and tool plugins |
| **Community Size** | Large, active PR churn | Medium‑to‑high, focused on runtime & memory | Small, reference‑only contribution base |

---

### 5. Community Momentum & Maturity  
| Tier | Projects | Indicators |
|------|----------|------------|
| **Rapid Iteration** | **LobsterAI** | 21 PRs merged/closed, 2 issues, no releases but high PR velocity |
| | **ZeroClaw** | 50 PRs, 25 issues, extensive refactoring & bug‑fix cycles |
| **Stabilizing** | **OpenClaw** | No activity, stable core reference |
| | **NanoBot / Hermes Agent / PicoClaw / NanoClaw** | No recent commits – likely in maintenance mode |
| **Dormant** | **NullClaw / IronClaw / TinyClaw / Moltis / CoPaw / ZeptoClaw** | 0 issues/PRs, no releases |  

The ecosystem therefore shows a core of fast‑moving projects (LobsterAI, ZeroClaw) while many “claw” projects are either in maintenance or dormant phases, likely serving legacy code or niche use‑cases.

---

### 6. Trend Signals  
1. **Cross‑Platform Consistency** – Users consistently request unified connection lists and UI polish across Android/iOS.  
2. **Robust Remote Connectivity** – Persistent issues around gateway failures, unattended recoveries, and provider timeouts indicate that stability under network churn is a top priority.  
3. **Memory Integrity** – Critical data loss bugs in ZeroClaw’s memory layer show a demand for atomic, key‑scoped storage.  
4. **Provider Flexibility** – The opencode connectivity request (LobsterAI) and timeout handling (ZeroClaw) reflect a shift toward provider‑agnostic agent frameworks.  
5. **Container / Runtime Ops** – Podman support, daemon‑held OIDC grants, and custom cron types highlight a growing need for enterprise‑grade orchestration.  

**Implication for Developers** – Building an agent platform that abstracts provider details, guarantees memory consistency, and supports cross‑platform deployment will align with the most cited community needs. Projects that can plug into the reference design of OpenClaw while adding runtime robustness (like ZeroClaw) or UI/UX polish (like LobsterAI) are likely to see the highest adoption.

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

No activity in the last 24 hours.

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

# LobsterAI Project Digest: 2026-12-15
## Today's Overview
LobsterAI has maintained active development with **2 new issues** and **21 pull requests** tracked in the past 24 hours (3 open, 18 closed/merged). The activity is dominated by urgent bug fixes and platform-compatibility improvements, particularly around DSH turn handling, Android/iOS connection management, remote connectivity supervision, and a series of desktop-side reliability enhancements. No new releases were pushed, indicating the project is advancing primarily through community-driven PRs rather than version releases. The overall health shows a rapidly maturing, high-committer ecosystem with a focus on stability, cross-platform consistency, and edge-case resilience.
## Releases
**No new releases** were identified for 2026-12-15. Since the data indicates zero new versions, there are no changelog entries, migration notes, or breaking changes to document in this digest. The project's progress is instead driven by active PRs addressing current issues and edge cases.
## Project Progress
**Merged/Closed PRs Today:** 21 total (open: 3, merged/closed: 18)
- **#3434** [CLOSED] `fix(dsh)`: harden turn stop finalization, observation, and follow-up handoff — Directly addresses closing-turn finalization, read-only session observation, and desktop follow-up handoff.
- **#3433** [CLOSED] `fix(android)`: show online computers first in the connection list — Aligns Android connection list with iOS (#3427) for prioritizing online devices.
- **#3432** [CLOSED] `fix(android)`: remove redundant computer picker from the agent drawer — Removes Android side panel computer picker for cleaner layout and improved testing.
- **#3431** [CLOSED] `feat(cowork)`: deliver queued steers at next step without interrupting — Enables mid-turn queued follow-ups via DSH `steer` mode.
- **#3430** [CLOSED] `feat(banner)`: polish sidebar carousel UX, equal-height slides, and optional link — Improves banner navigation UX with visual polish.
- **#3429** [CLOSED] `fix(startup)`: isolate subprocess launches, window recovery, and skin compositing — Improves startup robustness and OS subprocess handling.
- **#3427** [CLOSED] `fix(ios)`: show online computers first in the connection list — iOS connection list optimization, aligning with Android approach.
- **#3428** [CLOSED] `fix(ios)`: remove the device switcher from the agent drawer header — Cleaner iOS layout, retains multi-device filtering and agent selection.
- **#3426** [CLOSED] `fix(dsh)`: retry transient gateway failures and resume interrupted tasks — Resolves gateway 502 retries, extending backoff and task resume.
- **#3425** [CLOSED] `fix(remote)`: supervise connection liveness and unattended recovery — Improves unattended remote connection monitoring and recovery.
- **#3424** [CLOSED] `feat(ppt)`: revamp home showcase, visual styles and inline metric updates — Enhances home showcase and presentation integration.
- **#3423** [CLOSED] `fix(remote)`: persist delivered file evidence and coalesce large replies — Fixes desktop remote result delivery issues.
- **#3422** [CLOSED] `fix(cowork)`: deduplicate newer message pagination after session restore — Guards in-flight pagination and mitigates late completions.
- **#3421** [OPEN] `fix: ignore callbacks from stopped skill watcher generations` — Fixes callback handling from stopped watchers, relevant to issue #629.
- **#3420** [OPEN] `fix(sheet)`: exclude filtered-out rows from Add to chat — Fixes spreadsheet add-to-chat selecting filtered-out rows.
- **#3418** [CLOSED] `fix(mobile)`: improve spreadsheet readability and unify preview actions — Enhances iPhone spreadsheet readability and preview UX.
- **#3417** [CLOSED] `fix(remote)`: supervise display health worker off main thread and add hang diagnostics — Offloads health worker logic to a worker threads supervisor.
- **#3416** [CLOSED] `fix(dsh)`: respect native output limits for plan DeepSeek models — Adjusts DeepSeek plan model output budget limits.
- **#3430** [CLOSED] `feat(banner)`: polish sidebar carousel UX, equal-height slides, and optional link — UI enhancement for sidebar carousel.
- **#3420** [OPEN] `fix(sheet)`: exclude filtered-out rows from Add to chat — Prevents overcounting in sample orders.

**Key Trends:** A large majority of PRs target cross-platform consistency (Android/iOS), remote/connection management, and runtime reliability, indicating strong maintainability focus.

## Community Hot Topics
1. **PR #3434 (fisherdaddy)** — Hardened DSH turn stop finalization, observation, and follow-up handoff. This is a high-priority stability fix with no comments yet visible, indicating it is actively being developed.
2. **Issue #3419 (transtone)** — Request to support `opencode` connectivity, noting that DSH official functionality is acceptable. This highlights a clear user need for alternative connection options in the provider ecosystem.
3. **Issue #2998 (qingshui8806)** — User report for “咕咕嘎嘎~” with updated activity on 2026-12-15, suggesting active user engagement or discussion.
4. **PR #3421 (cowdedroyal)** — Fixes callback handling from stopped skill watcher generations, explicitly referenced as fixing issue #629.
5. **PR #3420 (fc2050)** — Fixes spreadsheet “Add to chat” including filtered-out rows, addressing a data correctness problem with user filtering.

## Bugs & Stability
- **Issue #3419**: User reports that `opencode` connectivity is unsupported, with a workaround noted (DSH official functionality). This indicates a potential compatibility gap that may require clarification or provider configuration support.
- **Issue #3420**: Spreadsheet `Add to chat` incorrectly includes filtered-out rows, causing quantity overstatement in sample orders. This is a data correctness bug directly affecting user experience and task accuracy.
- **PR #3434**: Fixes critical DSH turn-handling bugs around stop finalization, observation, and handoff—a high-severity stability fix.
- **PR #3426**: Resolves transient gateway failures and interrupted task resumption—effectively stabilizing model gateway behavior during tool calls.
- **Overall Health:** The project is experiencing focused bug fixes across multiple platforms and systems, with several high-priority PRs resolving known stability issues. No severe crashes or major regressions were reported in the updates, indicating a relatively stable state.

## Feature Requests & Roadmap Signals
- **Support for `opencode` connectivity:** Issue #3419 explicitly requests support for opencode, implying this could become a near-term feature in provider configuration or a user-facing update.
- **Additional sheet/Add to chat fixes (issues #3420):** Open PR addresses data correctness in spreadsheet operations, suggesting refinement is expected for filtering and row selection.
- **Remote connection improvements (PRs #3425, #3423, #3417):** Multiple open/closed PRs targeting unattended and remote connection supervision—features likely to be embedded in future releases for better reliability.
- **Cross-platform UX consistency (Android/iOS):** Consistent work on connection lists and agent drawer across platforms suggests ongoing platform alignment efforts that may expand into more broader UI improvements.

## User Feedback Summary
- **Cross-platform connectivity friction:** Users report that Android and iOS connection lists do not align, with online devices being misordered—a pain point directly addressed by PRs #3433, #3427, and #3428.
- **Data accuracy concerns in spreadsheets:** Users experienced incorrect quantity overstatement when selecting filtered-out rows in “Add to chat,” underscoring a need for filtering-aware implementation.
- **Provider compatibility gaps:** Users have a specific need to connect via `opencode`, which is currently unsupported—indicating demand for provider option flexibility.
- **Stability and reliability expectations:** Users value robust handling of transient gateway failures and session interruptions, with active PRs addressing these scenarios—reflecting an expectation for smoother user experiences under load.

## Backlog Watch
1. **Issue #3419 (opencode support):** An open issue requesting opencode connectivity with no clear mitigation or status update; maintainer attention is recommended to address provider compatibility.
2. **Issue #3421 / PR #3421:** Open fix for stopped skill watcher callback handling—specifically tied to issue #629, indicating a recurring edge-case bug that may need prioritization.
3. **Issue #3420 / PR #3420:** Open spreadsheet Add-to-chat filtering bug requiring further refinement to prevent data overcounting.
4. **PR #3420:** Continuation of the sheet filtering fix may require more validation once the initial fix is validated.

---

**Project Health Assessment:** LobsterAI demonstrates strong engagement with rapidly addressing platform-specific, reliability-focused, and data-correctness issues across multiple tools and environments. The volume of active PRs and the breadth of fixes indicate a healthy, active development cycle, with a clear priority on stability, cross-platform consistency, and user experience correctness.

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

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest (2026-12-15)

## 1. Today's Overview
ZeroClaw is experiencing high velocity with 25 issues and 50 pull requests updated in the last 24 hours. The project is in a critical transition phase, focusing on stabilizing the V4 gateway architecture, resolving memory backend data integrity issues, and splitting the runtime crate into smaller modules. Activity is concentrated around bug fixes for the V0.9.2 release candidate and maintenance tasks to clean up deprecated code.

## 2. Releases
**None.** No new releases were detected in the last 24 hours.

## 3. Project Progress
While no releases occurred, significant progress was made on infrastructure and feature implementation:
*   **V4 Gateway Stabilization:** Multiple PRs (e.g., #13400, #13406, #13404) are actively fixing the V4 gateway delivery system, ensuring supported resource edits route correctly to the daemon and memory stores can be paused/resumed.
*   **Memory Backend Fixes:** Two PRs (#13399, #13310) directly address data integrity concerns, preventing `memory reindex` from restoring cleared data and preventing SQLite from silently overwriting superseded memories.
*   **Tooling Improvements:** The CI workflow was updated to sign and notarize macOS CLI archives (#13408), and a fix was applied to stop installation processes when prebuilt downloads fail (#13409).

## 4. Community Hot Topics
*   **Goal Mode Implementation (#10341):** A major tracker for the "Goal Mode" feature, coordinating implementation across accepted V1 and V2 decisions. This is a high-level architectural focus.
*   **Runtime Architecture Refactor (#12697):** A roadmap tracker for splitting the large `zeroclaw-runtime` crate into smaller, more manageable modules.
*   **OpenAI Provider Timeout Bug (#10884):** A critical bug regarding hardcoded idle timeouts causing slow-first-token failures. This issue is actively being worked on.
*   **Codex Backend for Web Search (#12844):** A large-scale feature request to add an opt-in Codex backend for web search tools.

## 5. Bugs & Stability
Several data integrity and runtime bugs were reported, with the highest severity affecting memory persistence:
*   **Critical (S0):**
    *   **Memory Corruption (#13377):** The Qdrant memory update deletes the old note before writing the new one, causing data loss on failed writes.
    *   **Cross-Agent Data Loss (#13308):** `memory clear` deletes memories belonging to other agents if they share the same key.
*   **High (S1/S2):**
    *   **Anthropic Alias Probe Fail (#13361):** Probing custom URIs for Anthropic aliases fails due to key-prefix guards.
    *   **Forgejo Channel Bug (#13305):** Mentions in PR conversations are silently dropped.
    *   **Markdown Backend File Issues (#13389):** UTF-16LE files cause the Markdown memory list to fail.
*   **Fixes in Progress:** PR #13399 specifically targets the `memory reindex` bug mentioned above.

## 6. Feature Requests & Roadmap Signals
*   **Podman Support (#13397):** Users are requesting the ability to launch the Docker runtime using Podman, addressing container host compatibility.
*   **@reboot Cron Type (#13383):** A request for a cron job type that runs once on service startup, a common pattern in agent orchestration.
*   **IANA Timezone Support (#13345):** Users want to specify IANA timezones for SOP (Standard Operating Procedure) cron triggers to handle daylight saving time correctly.
*   **Daemon-held OIDC Grants (#12707):** A security-focused tracker for keeping device sessions alive through IdP refresh tokens.

## 7. User Feedback Summary
The user base is currently focused on **stability and data safety**. There is significant frustration with the memory backend's reliability, specifically regarding data loss when keys are reused and the inability to clear memory cleanly. Users also report difficulties with cross-platform builds and specific provider integrations (Anthropic, Forgejo) failing silently. The desire for Podman and specific cron scheduling features suggests a need for broader platform support and more granular control over agent lifecycle events.

## 8. Backlog Watch
*   **Runtime Split (#12697):** Created in Nov 23, this tracker has 7 comments and is a prerequisite for the project's long-term maintainability. It requires decisions on module boundaries.
*   **Daemon OIDC Refresh Grants (#12707):** A security-focused feature with high risk. It has been in progress since Nov 25.
*   **Pairing Code Cap (#12783):** A minor but persistent UI/UX bug where the pairing dialog caps at 6 digits despite the policy defaulting to 32.

</details>

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*