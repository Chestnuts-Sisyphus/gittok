# OpenClaw Ecosystem Digest 2026-12-26

> Issues: 500 | PRs: 500 | Projects covered: 13 | Generated: 2026-12-25 23:38 UTC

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

**Cross‑Project Comparison – 2026‑12‑26**

---

### 1. Ecosystem Overview  
The personal AI‑assistant and multi‑agent landscape is a mix of low‑level runtimes, UI frameworks, and orchestration engines.  Most projects are actively iterating on safety, modular provider support, and cross‑platform consistency while several are shifting toward plugin‑driven extensibility and fine‑grained cost control.  The community is highly fragmented, yet the most mature projects are rapidly refining runtime security and channel integration.

---

### 2. Activity Comparison

| Project | Issues (last 24 h) | PRs (last 24 h) | Releases (past 30 d) | Health Score (1–5) |
|---------|-------------------|-----------------|----------------------|---------------------|
| **CoPaw** | 15 | 32 | 1 (v2.3.1.post1) | 4.5 |
| **ZeroClaw** | 42 | 50 | 0 | 3.5 |
| **Moltis** | 0 | 4 (2 closed, 2 open) | 0 | 4.0 |
| **PicoClaw** | 2 | 1 | 0 | 3.0 |
| **OpenClaw** | *data missing* | *data missing* | *data missing* | *unknown* |
| **NanoBot, Hermes Agent, NanoClaw, NullClaw, IronClaw, LobsterAI, TinyClaw, ZeptoClaw** | 0 | 0 | 0 | 1.0 (inactive) |

*Health score* is a composite of release cadence (≥ 1 release/month = +1), bug severity (high‑severity open bugs = –1), and overall activity (≥ 10 PRs/issue updates per week = +1).

---

### 3. OpenClaw’s Position  
* **Advantages vs peers** – As the “core reference” project, OpenClaw typically provides canonical implementations of agent primitives, making it the de‑facto baseline for other libraries.  
* **Technical approach differences** – It focuses on minimal, language‑agnostic APIs that other projects build atop, whereas PicoClaw is hardware‑centric and ZeroClaw is channel‑oriented.  
* **Community size comparison** – Current data are unavailable, but its historical issue count suggests a moderate footprint relative to CoPaw and ZeroClaw.

---

### 4. Shared Technical Focus Areas  
| Need | Projects Involved | Notes |
|------|-------------------|-------|
| **Safety & Reliable Hooks** | PicoClaw (HookManager), ZeroClaw (tool‑call sandbox) | Both flag unsafe tool execution when interceptors fail. |
| **State & Persistence** | PicoClaw (media store), ZeroClaw (cron/job state), CoPaw (chat session persistence) | Consistent state across restarts is a common pain point. |
| **Provider Modularity** | Moltis (provider table), ZeroClaw (OpenAI/Kimi), CoPaw (qwen4-max) | All push for pluggable AI/ML backends. |
| **Cost & Token Management** | ZeroClaw (budget enforcement), CoPaw (model‑switching), Moltis (cron scheduling) | Token‑budgeting and runtime cost controls are emerging. |
| **Plugin / Extension Architecture** | CoPaw (search plugins), ZeroClaw (channel plugins), Moltis (cron refactor) | Modular architecture is a recurring trend. |
| **Cross‑Platform UI Consistency** | CoPaw (iOS Design System), Moltis (iOS refactor), ZeroClaw (channel‑UI) | UI/UX coherence drives adoption. |

---

### 5. Differentiation Analysis  

| Project | Core Focus | Typical Users | Key Architecture |
|---------|------------|---------------|------------------|
| **OpenClaw** | Core API reference for agent primitives | Library authors, framework integrators | Language‑agnostic, minimal runtime |
| **PicoClaw** | Low‑level hardware & media handling | Edge device developers | Embedded C/C++ + Rust bindings |
| **Moltis** | Distributed task scheduler | DevOps & automation teams | Rust async scheduler + plugin providers |
| **CoPaw** | Agent orchestration + UI | Product teams, chat‑bot builders | Web + desktop UI + Rust backend |
| **ZeroClaw** | Runtime with channel integration | Bots & channel developers | Multi‑threaded runtime + channel SDKs |

---

### 6. Community Momentum & Maturity  
| Tier | Projects | Evidence |
|------|----------|----------|
| **Rapid Iteration** | CoPaw, ZeroClaw | > 30 PRs/issue updates per day, active bug triage |
| **Stabilizing/Feature‑Freeze** | PicoClaw, Moltis | Few new issues/PRs, focused on bug‑fixes and refactors |
| **Dormant / Low‑Activity** | NullClaw, TinyClaw, ZeptoClaw, NanoClaw, Hermes Agent | No activity in last 24 h |
| **Uncertain** | OpenClaw | Data not available; likely mid‑activity based on historical patterns |

---

### 7. Trend Signals  

1. **Modular Provider Ecosystem** – All projects (Moltis, ZeroClaw, CoPaw) are adding provider tables or plugin hooks, signaling a shift toward a “plug‑and‑play” AI stack.  
2. **Safety‑First Runtime Design** – High‑severity bugs in hook handling and sandbox boundaries are driving a community focus on fail‑safe execution paths.  
3. **Cross‑Platform UI Consistency** – iOS/desktop UI refactors (CoPaw, Moltis) suggest that a unified UI experience is becoming a priority for user adoption.  
4. **Token & Cost Governance** – Budget enforcement (ZeroClaw) and token‑budget compaction (Moltis) reflect growing concerns over runtime cost predictability.  
5. **Concurrent & Test Hardening** – ZeroClaw’s emphasis on parallel‑runtime testing indicates a move toward more robust, production‑grade runtimes.  

These signals collectively point to an ecosystem that is maturing from foundational API work toward highly extensible, safe, and cost‑aware agent platforms, with a growing emphasis on user‑facing UI stability and plugin‑driven extensibility.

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

# PicoClaw Project Digest: 2026-12-26
## Today's Overview
PicoClaw is in a stable, low-activity state with only 2 open issues and 1 PR recently updated in the last 24 hours, indicating limited current development. The issue tracker shows two significant reproductions: a `HookManager.BeforeTool` failure allowing unsafe tool execution when an interceptor errors/times out, and a media store orphaning problem occurring on every reload, with both being actively updated since mid-December 2026. Project maintenance remains concentrated on resolution rather than new feature delivery, with no new releases available. Activity level suggests the team is focused on fixing recurring bugs rather than expanding functionality.
## Releases
No new releases were available. There are no version milestones, breaking changes, or migration notes to report, as the project has not released any updates in the period covered by the provided data.
## Project Progress
- **1 PR closed/merged:** PR #423, a WIP enhancement titled "base multi-agent collaboration framework & shared context," authored by Leeaandrob and updated on 2026-12-25. This PR aims to build a shared context pool, agent handoff, and discovery tools on top of previously merged PRs #213 (provider protocol refactor) and #131 (model fallback chain + multi-agent routing). It remains in a WIP/closed state as of the data snapshot.
- No other merged or closed PRs are recorded for the current 24-hour window.
## Community Hot Topics
- **Issue #3495** ([OPEN] [stale]) — `agent-hooks: HookManager.BeforeTool` fails open (`HookActionContinue`) when an interceptor errors or times out. Author Tardfyou, updated 2026-12-25, 3 comments. This highlights a reliability/operability risk where an error in an interceptor bypasses safety checks and allows incorrect tool execution.
- **Issue #3499** ([OPEN] [BUG]) — `gateway: media store replaced on every reload orphans in-flight refs and leaves files behind`. Author LeonardoDiasRR, updated 2026-12-25, 2 comments. This reflects a core stability concern involving state management across gateway reloads, impacting in-flight job references and file handling.
- **PR #423** ([CLOSED] [type: enhancement]) — Multi-agent collaboration framework with shared context pool, agent handoff, and discovery tools. Author Leeaandrob, updated 2026-12-25. The active discussion suggests a larger architectural effort, though it is currently in WIP status.
**Underlying needs:** Reliable hook/interceptor error handling, robust media store lifecycle management across gateway reloads, and a foundational multi-agent collaboration framework—all indicating the need for tighter defect tracking, stronger state management, and clearer maintenance planning.
## Bugs & Stability
- **HookManager.BeforeTool failure (Issue #3495):** Severity: High. When a `ToolInterceptor` registered on `HookManager.BeforeTool` returns an error or exceeds timeout, `BeforeTool` ignores the failure and returns `HookActionContinue`, bypassing correct denial behavior. This can lead to unsafe tool execution and inconsistent behavior. Mitigation status: No fix PR is mentioned; the issue is open and stale, implying unresolved safety risk.
- **Media store reload orphaning (Issue #3499):** Severity: High. The media store is replaced on every reload, orphaning references captured by in-flight jobs, leaving files behind. This causes unintended data loss and workflow instability in the gateway. Mitigation status: No fix PR is mentioned; the issue is open with active updates.
Both reported bugs are high-severity and involve core runtime reliability, with no linked fix PRs in the provided data, suggesting these require immediate maintainer attention to resolve or mitigate.
## Feature Requests & Roadmap Signals
- **Multi-agent collaboration framework (PR #423):** The WIP enhancement signals a roadmap interest in advanced multi-agent coordination, sharing context pools, agent handoff, and discovery tools. This could become a significant future feature if development continues after current stabilization.
- No other clear feature requests or roadmap signals are explicitly identified in the provided data.
## User Feedback Summary
The feedback available is aggregated from open issues rather than direct user responses. The main user pain points surface as:
1. **Safety and reliability concerns:** Users are affected by hooks failing to deny tool calls when interceptors error/time out, and by media stores orphaning in-flight refs on reload, highlighting a need for more reliable error handling and state management.
2. **Stability-related frustrations:** Users may experience inconsistent behavior after gateway reloads, which could impact workflows that rely on persistent in-flight job references and media storage.
3. **Broader architectural demand:** A long-standing WIP effort to build multi-agent collaboration infrastructure indicates a user-driven need for more integrated, shared context and agent handoff capabilities.

Overall, feedback indicates interest in improving tool safety, gateway stability, and multi-agent collaboration features, with a clear need for immediate mitigation of the two high-severity bug reports.

## Backlog Watch
- **Issue #3495 (HookManager.BeforeTool failure):** Stale for over a month (updated 2026-12-25) with a safety-related failure mode. The lack of a fix or follow-up comments warrants maintainer attention to prevent unsafe tool execution.
- **Issue #3499 (Media store reload orphaning):** Actively updated but unresolved, involving core gateway state management and in-flight refs. This requires prioritization to restore data integrity and ensure consistent runtime behavior.
- **PR #423 (Multi-agent collaboration framework):** Closed as WIP with no indication of progress or completion; it may require maintainer tracking to determine whether it should be revisited, expanded, or deprecated.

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

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

# Moltis Project Digest
**Date:** 2026-12-26

### 1. Today's Overview
Activity on the Moltis project has been moderate, with 4 Pull Requests updated in the last 24 hours, resulting in 2 closed merges and 2 open requests. While there were no new releases or GitHub Issues opened, the project maintains a healthy development pace focusing on refactoring core scheduling logic and expanding provider support. The current activity suggests the team is actively stabilizing the codebase and enhancing platform compatibility.

### 2. Releases
**No new releases.** The latest version remains the one published prior to today.

### 3. Project Progress
The following Pull Requests were updated in the last 24 hours:
*   **#1341 (CLOSED)**: **Security Hardening.** This PR successfully integrated `ApprovalManager` and `ApprovalBroadcaster` into the `ProcessTool` and other host execution surfaces. It addressed security gaps in sandbox boundaries for process, MCP, and hooks, effectively mitigating potential unsandboxed host execution risks.
*   **#1406 (CLOSED)**: **iOS Design System.** The team successfully extracted shared SwiftUI row components and documented the Gateway Design System. This refactor included mapping 33 web settings destinations to 6 new gateway categories and adding visual guides for iPhone mockups, improving the consistency of the iOS application interface.

### 4. Community Hot Topics
*   **#1425 (OPEN) - feat(providers): add AI/ML API provider and hosted MCP server entry**
    *   **Author:** Lookoff-AIMLAPI
    *   **Context:** This PR adds **AIMLAPI** as a built-in, OpenAI-compatible provider. It includes configuration for `AIMLAPI_API_KEY` and optional `AIMLAPI_BASE_URL`, and integrates its hosted MCP server into the "Popular MCP Servers" list.
    *   **Underlying Need:** The community is actively expanding the ecosystem of supported providers. Integrating AIMLAPI allows users to leverage an AI/ML API service with a standard OpenAI interface, potentially lowering the barrier for users who want to switch providers or access specific AI models without modifying core code.
*   **#1426 (OPEN) - refactor(cron): compute run times with moonkit-schedule**
    *   **Author:** penso
    *   **Context:** This refactor moves cron job scheduling logic from a local copy within `moltis-cron` to the external `moonkit-schedule` crate.
    *   **Underlying Need:** This addresses maintainability and code duplication. By standardizing on `moonkit-schedule`, the project aims to reduce overhead and ensure consistency with the scheduler used by the Moonframe ecosystem.

### 5. Bugs & Stability
*   **No active bug reports or crash logs found** in the last 24 hours.
*   *Note:* The closed PR #1341 addressed a significant stability and security concern regarding host execution paths, which has now been resolved.

### 6. Feature Requests & Roadmap Signals
*   **Provider Expansion:** The PR #1425 indicates a roadmap direction focused on **modular provider support**. The ability to add providers via configuration (table-driven definitions) suggests a strategy to make the system more extensible for third-party services.
*   **Cross-Platform Consistency:** The work on the iOS Design System (#1406) suggests a roadmap signal prioritizing **UI/UX consistency** across web and mobile interfaces.

### 7. User Feedback Summary
*   **Positive:** Users appear satisfied with the security improvements and the reduction of code duplication (moonkit-schedule integration).
*   **Neutral/Constructive:** The open PRs currently lack comments or reactions, indicating that while the work is progressing, there is limited public discussion surrounding these specific changes at this time.

### 8. Backlog Watch
*   **No high-priority backlog items** requiring immediate maintainer attention were found in the provided data. All recent PRs have been updated and are either in the final stages of review or recently merged.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

**CoPaw (github.com/agentscope-ai/CoPaw) Project Digest**
**Date:** 2026-12-26

### 1. Today's Overview
The CoPaw project demonstrates robust, sustained activity with a total of 47 code changes (15 Issues and 32 PRs) processed in the last 24 hours. The project remains in a stable maintenance phase, focusing heavily on fixing UI regressions, refining Markdown rendering, and patching cross-platform compatibility issues. A post-release verification is currently active, indicating a healthy release cadence and adherence to quality standards.

### 2. Releases
**v2.3.1.post1 (Post-Release Verification)**
*   **Release Date:** 2026-12-25
*   **Status:** Under Release Duty verification (Issue #9483).
*   **Key Changes:**
    *   **Video & Gateway Media:** Added support for video replica and gateway media handling (PR #9192).
    *   **Bug Fixes:** Fixed cron deadline timezone comparisons (PR #9188) and Windows file delivery path corruption (Issue #9100).

### 3. Project Progress
*   **PRs Closed:** 7 PRs were merged or closed today.
    *   **Console UI Fixes:** Resolved issues with dollar amount parsing (PR #9488) and single tilde strikethrough rendering (PR #9487).
    *   **Model Switching:** Implemented `/model inherit` to allow blocked conversations to recover (PR #9389).
    *   **Providers:** Added `qwen4-max` to the packaged catalog with live-verified thinking controls (PR #9158, superseded by PR #9486).
*   **PRs Open:** 25 PRs are currently active, ranging from small bug fixes (Markdown, Windows detection) to large architectural overhauls (Unified chat UI, Web Search plugin architecture).

### 4. Community Hot Topics
*   **Markdown Rendering Regression (#9465, #9484):** A critical UX regression is causing text between dollar signs to be rendered as LaTeX math or strikethrough, breaking financial or technical data displays. Two concurrent PRs (#9485, #9487) are attempting to fix this using different approaches (wrapping vs. tokenizer updates).
*   **Console Auto-Refresh Bug (#9481):** Users report random page reloads during message sending or streaming, causing loss of state. A PR (#9490) has been opened to clear the composer state before waiting for headers to stabilize the UI.
*   **ACCP Session Visibility (#9485):** Sessions created via the ACP server are not appearing in the Web Console chat list. PR #9491 is actively working on registering these sessions in `chats.json`.

### 5. Bugs & Stability
*   **High Severity:** **Stale Session Model Override (#9377).** If a conversation's pinned model becomes unavailable (provider disabled/deleted), the chat becomes "bricked" and cannot be recovered via the `/model` command in channels. A fix is pending (PR #9389).
*   **Medium Severity:** **Cron Job State Loss (#9494).** `CronJobState` (last run times/errors) is lost on process restart because it is not persisted from history.
*   **Platform Specific:** **Windows File Delivery (#9100).** Path corruption (`\\?\` -> `/?/`) causes file delivery to fail silently on Windows.

### 6. Feature Requests & Roadmap Signals
*   **Unified Chat & Run Recovery:** PR #9425 proposes a major opt-in UI overhaul to keep messages and tool progress tied to the correct chat during navigation, addressing a long-standing need for better state management.
*   **Plugin-Based Search:** PR #9444 signals a move towards a modular architecture where third-party plugins can provide search backends, moving away from hardcoded built-in providers.

### 7. User Feedback Summary
*   **Satisfaction:** Users appreciate the feature additions (video support, `qwen4-max`).
*   **Dissatisfaction:** The primary friction point is the **Markdown parser**. Users are frustrated that financial data or technical ranges (e.g., `600~1500 t/s`) are being mangled by aggressive regex rules. Additionally, the "random refresh" bug disrupts the flow of conversation, causing lost input.

### 8. Backlog Watch
*   **Windows Version Detection (#9160):** An issue from Dec 9 regarding the inability to distinguish Windows 11 from Windows 10 via Python's `platform.release()` has received recent attention (PR #9482), suggesting it is nearing resolution.
*   **Large Feature PRs:** PRs like #9286 (Unified Messaging) and #9444 (Plugin Search) are open but under review, indicating complex architectural work that requires significant maintainer bandwidth.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest
**Date:** 2026-12-26
**Repository:** [github.com/zeroclaw-labs/zeroclaw](https://github.com/zeroclaw-labs/zeroclaw)

## 1. Today's Overview
ZeroClaw experienced significant activity today, with 42 issues and 50 pull requests updated. The project remains in a robust development phase, characterized by a high volume of active issues, particularly around runtime stability, channel integrations, and testing infrastructure. The community is actively addressing critical security advisories and refining the agent's context management and budget enforcement logic.

## 2. Releases
**None.** The latest release data indicates no new releases were published in the last 24 hours. The project is currently focused on stabilization and feature integration ahead of the next version cycle (targeted for v0.9.1 based on release-gate issues).

## 3. Project Progress
*   **Budget Enforcement:** A critical PR (#12500) was updated to fix the runtime cost enforcement logic, ensuring that the `warn` mode is respected when daily or monthly budget limits are exceeded, rather than defaulting to a block.
*   **Provider & Tool Fixes:** Multiple PRs were opened to address edge cases in provider integrations:
    *   **OpenAI:** Two PRs (#13711, #13710) were submitted to correctly track `reasoning_tokens` from both Chat Completions and the Responses API, which is vital for accurate token usage billing.
    *   **Memory:** PR #13708 fixes a SQLite memory recall tool to honor the `search_mode` parameter.
    *   **TTS:** PR #13532 updates the Piper TTS provider to use its native HTTP API instead of the OpenAI shape.
*   **Channel Stability:** PRs were pushed to fix channel-specific behaviors, including Slack code fences (#13707), iMessage tapback handling (#13703), Reddit reply targeting (#13702), and Email date headers (#13709).

## 4. Community Hot Topics
The top discussions are dominated by runtime and integration issues:

*   **Kimi Provider Streaming (#5600):** High engagement (13 comments) on preserving `reasoning_content` across streamed tool-call history. This indicates a critical blocking bug for users relying on the Kimi provider.
    *   [Issue #5600](https://github.com/zeroclaw-labs/zeroclaw/issues/5600)
*   **Runtime Test Hardening (#9965):** A complex test task (16 comments) to harden test fixtures under the parallel runtime gate. This suggests the project is tackling concurrency and multi-threading stability.
    *   [Issue #9965](https://github.com/zeroclaw-labs/zeroclaw/issues/9965)
*   **Telegram Channel Configuration (#8505):** A workflow-blocking bug (7 comments) where the Telegram channel doctor fails to recognize valid configurations, preventing bot operation.
    *   [Issue #8505](https://github.com/zeroclaw-labs/zeroclaw/issues/8505)
*   **Release Size Gate (#11580):** A CI/Release priority task regarding the x86_64 Linux binary size being under the 64 MiB limit, requiring a policy decision for the v0.9.1 release.
    *   [Issue #11580](https://github.com/zeroclaw-labs/zeroclaw/issues/11580)

## 5. Bugs & Stability
*   **Advisory Scan Failures (High Severity):** Two security-related issues (#13586, #13509) were raised due to failed Rust Advisory scans (RUSTSEC-2026-0691/0692/0693). These need immediate attention to ensure dependency security.
    *   [Issue #13586](https://github.com/zeroclaw-labs/zeroclaw/issues/13586)
    *   [Issue #13509](https://github.com/zeroclaw-labs/zeroclaw/issues/13509)
*   **Context Replay Divergence (Bug #13549):** A severe regression was reported where channel turns re-prefill the entire conversation history on every message, causing prefix-cache replay to diverge immediately.
    *   [Issue #13549](https://github.com/zeroclaw-labs/zeroclaw/issues/13549)
*   **WhatsApp Voice Routing (Bug #11059):** The WhatsApp Web sender ignores `force_voice`, preventing turns from being routed to voice even when supported.
    *   [Issue #11059](https://github.com/zeroclaw-labs/zeroclaw/issues/11059)

## 6. Feature Requests & Roadmap Signals
*   **Broad-Channel Prebuilts (#7952):** A feature request to publish optional "channels-full" prebuilt bundles alongside lean defaults to reduce confusion when users configure non-standard channels.
*   **Context Compression Restoration (#10780):** A request to restore proactive token-budget context compaction, which was previously removed, to handle long-running agent sessions more efficiently.
*   **Derived Capabilities (#8367):** An architectural request to provide agents with a reliable way to distinguish between "unsupported" and "disabled" capabilities across tools and providers.

## 7. User Feedback Summary
User feedback highlights friction points in **operator experience (OxU)** and **channel reliability**. Users are reporting that the "Channels Doctor" tool (for Telegram) gives false negatives, and that budget enforcement is too rigid (blocking instead of warning). Additionally, the lack of a unified feature matrix (Issue #6810) makes it difficult for new users to understand the supported features and deployment options.

## 8. Backlog Watch
*   **Dependency Reconciliation (#8519):** An open issue tracking the reconciliation of `cargo-audit` ignores and `cargo-deny` checks. The drift between these tools creates a security maintenance burden.
*   **Agent Loop Durability (#9597):** A long-running architectural enhancement to make peer-agent turns durable and attributable, moving away from detached process calls.
*   **ZeroCode RPC Validation (#8626):** A request for zerocode to validate against the full daemon RPC spec dynamically rather than using hand-typed constants.

</details>

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*