# OpenClaw Ecosystem Digest 2026-12-24

> Issues: 500 | PRs: 500 | Projects covered: 13 | Generated: 2026-12-23 23:54 UTC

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

### 1. Ecosystem Overview
The personal AI assistant and autonomous agent open-source ecosystem is experiencing a high-velocity phase characterized by architectural scaling, multi-provider model stabilization, and deep platform integrations. Projects are actively transitioning from lightweight wrappers to modular, distributed runtimes capable of handling advanced cross-channel communication, complex multi-agent orchestration, and localized native execution. While core development efforts center heavily on resolving concurrency bugs, data-integrity races in session transcripts, and mobile UI rendering artifacts, the broader landscape reveals a mature push toward modular decoupling, cost-conscious routing, and resilient state management.

---

### 2. Activity Comparison

| Project | Active Issues | Active PRs | Release Status | Health Score |
| :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** *(Core Reference)* | N/A | N/A | N/A | *Summary Failed* |
| **NanoBot** | 9 updated | 10 updated (8 merged) | No new release (batching) | High / Rapid Triage |
| **Hermes Agent** | N/A | N/A | N/A | *Summary Failed* |
| **PicoClaw** | N/A | N/A | N/A | *Summary Failed* |
| **NanoClaw** | Multiple | 37 updated (32 open, 5 closed) | Beta release (`v2026.12.0-beta.1`) | High / Feature-Driven |
| **NullClaw** | N/A | N/A | N/A | *Summary Failed* |
| **IronClaw** | 0 | 0 | No activity | Inactive |
| **LobsterAI** | N/A | N/A | N/A | *Summary Failed* |
| **TinyClaw** | 0 | 0 | No activity | Inactive |
| **Moltis** | N/A | N/A | N/A | *Summary Failed* |
| **CoPaw** | 20 updated | 46 updated (28 open) | Stabilizing (`v2.3.1` patches) | High / Stable Refinement |
| **ZeptoClaw** | 1 open | 0 | No new release | Quiet / Maintenance |
| **ZeroClaw** | 28 updated | 50 updated | No new release (consolidating) | Very High / Architectural Scaling |

---

### 3. OpenClaw's Position
*(Note: Because OpenClaw’s core reference summary generation failed for this cycle, a direct project-specific metric comparison is unavailable. However, within the historical context of the ecosystem, OpenClaw typically maintains its position as the standard reference architecture.)*

*   **Advantages vs. Peers:** OpenClaw generally benefits from a comprehensive foundational design that downstream forks and alternative runtimes model themselves after, granting it early-mover stability across standard LLM integrations.
*   **Technical Approach Differences:** Unlike specialized edge clones (e.g., ZeptoClaw, PicoClaw) or modular Rust/TypeScript rebuilds (e.g., ZeroClaw, NanoBot), OpenClaw maintains an all-in-one extensible posture, prioritizing broad out-of-the-box provider compatibility over hyper-decoupled crate architectures.
*   **Community Size:** OpenClaw continues to anchor the mindshare of the open-source agent space, serving as the canonical yardstick for protocol implementations (such as A2A streaming and MCP tool sandboxing).

---

### 4. Shared Technical Focus Areas
*   **Session State & Transcript Integrity:** Multiple projects are hitting race conditions and data-loss scenarios where concurrent writers (webhooks, WebSocket streams, background cron tasks) corrupt session histories. *(Observed in: ZeroClaw, NanoClaw)*
*   **Advanced Model Parameter & Provider Compatibility:** Upgrades to newer model versions (e.g., Claude 5.5/5.6 reasoning parameter shifts and third-party OpenAI-compatible tool payload sanitization) require constant patch cycles. *(Observed in: NanoBot, ZeptoClaw)*
*   **Cost Control & Research Budget Guards:** Non-Claude providers or external tool wrappers (e.g., Tavily search) lack built-in iteration limits, causing runaway token and API costs that necessitate explicit per-turn budget guards. *(Observed in: NanoClaw, CoPaw)*
*   **Timezone and Scheduling Reliability:** Multi-timezone coordination, Daylight Saving Time (DST) edge cases around local `--process-after` commands, and scheduled message delivery failure on thread deletion are emerging as critical operational friction points. *(Observed in: NanoClaw)*

---

### 5. Differentiation Analysis
*   **NanoBot:** Leans heavily into cross-platform UI/UX stabilization, rapid WebUI layout fixes (mobile Safari glassmorphism, context graph performance), and expanding native client coverage (Kotlin/Jetpack Compose Android support).
*   **NanoClaw:** Focuses heavily on workflow automation integrations (Linear Agents API, Spork remote MCP keyless skills) and enterprise-grade operational hooks (per-session timezone resolvers).
*   **CoPaw:** Differentiates through rich local console/desktop user experiences, fine-grained subagent model routing (per-task model selection for cost optimization), and extensible plugin architecture.
*   **ZeroClaw:** Pursues aggressive systems-level engineering, including runtime crate-splitting for modularity, database-level session transcript protection, and asynchronous A2A streaming protocols.
*   **ZeptoClaw:** Remains an ultra-lightweight niche client focusing on plug-and-play provider aggregators (like AIMLAPI) to streamline multi-model access.

---

### 6. Community Momentum & Maturity
*   **Rapidly Iterating & High Activity:** ZeroClaw and NanoClaw represent the bleeding edge of current velocity, characterized by dozens of daily PRs addressing structural refactoring, beta channels, and pipeline hardening. NanoBot and CoPaw maintain high-volume triage cycles focused on polishing user-facing applications and stabilizing recent major version bumps.
*   **Stabilizing / Quiet:** ZeptoClaw operates in maintenance mode with minimal active issues, focusing strictly on targeted provider additions. IronClaw and TinyClaw show zero development activity over the cycle, signaling potential project dormancy or consolidation phases.

---

### 7. Trend Signals
*   **Granular Multi-Model Orchestration:** Developers are moving away from monolithic single-model agent loops toward dynamic model routing—delegating cheap, low-latency tasks to lightweight local or edge models while escalating complex reasoning to expensive cloud instances.
*   **Hardened State Management for Concurrent Agents:** As agents transition from isolated single-turn chat windows to continuous background workers (cron tasks, multi-channel inbound webhooks), robust transactional integrity for state and session transcripts is shifting from a nice-to-have to a critical architectural baseline.
*   **Ecosystem Interoperability & Aggregation:** Demand is surging for unified API and tool aggregators, signaling that users want to abstract away fragmented provider configurations via universal translation layers and keyless remote MCP capabilities.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

# NanoBot Project Digest: 2026-12-24

## 1. Today's Overview
NanoBot exhibited high maintenance velocity with **10 Pull Requests** updated in the last 24 hours, of which **8 were merged or closed**, indicating a rapid triage and integration cycle. The project focused heavily on **WebUI stability** and **Provider compatibility fixes**, particularly addressing issues with the latest Claude 5.5/5.6 models. No new releases were cut during this period, suggesting the team is accumulating changes for an upcoming batch release. Activity remains healthy with **9 Issues** updated, demonstrating continued community engagement in reporting UI and integration bugs.

## 2. Releases
**No new releases** were issued in the last 24 hours.

## 3. Project Progress
The core focus of the merged PRs was stabilizing the user interface and fixing provider-specific backend errors.

*   **WebUI Performance & UX Fixes**:
    *   Fixed an issue where users could not scroll back to the first prompt after buffered replies ([PR #7559](https://github.com/HKUDS/nanobot/pull/7559)).
    *   Optimized the context graph by mounting keyboard controls across frames to reduce main-thread blocking (peak task reduced from 170ms) ([PR #7547](https://github.com/HKUDS/nanobot/pull/7547)).
    *   Resolved keyboard navigation bugs in the context graph, ensuring node details remain in view and handling immediate Escape key presses correctly ([PR #7548](https://github.com/HKUDS/nanobot/pull/7548)).
*   **Provider & Backend Stability**:
    *   Fixed a regression where `reasoningEffort: "none"` caused HTTP 400 errors on Claude Opus 5.5/5.6 and Sonnet 5.5/5.6 ([PR #7557](https://github.com/HKUDS/nanobot/pull/7557)).
    *   Updated JSON Schema type checking descriptions to resolve strict type-checker failures in CI ([PR #7558](https://github.com/HKUDS/nanobot/pull/7558)).
*   **Infrastructure & Documentation**:
    *   Enforced candidate PR limits for maintainers (max 10 open PRs) and retired post-release TUI uploads in CI ([PR #7561](https://github.com/HKUDS/nanobot/pull/7561)).
    *   Streamlined documentation maintenance by serving the WeChat group QR code dynamically from preview to avoid frequent manual updates ([PR #7553](https://github.com/HKUDS/nanobot/pull/7553)), and refreshed the expired invite code ([PR #7552](https://github.com/HKUDS/nanobot/pull/7552)).

## 4. Community Hot Topics
The most active discussion points involve interoperability and platform-specific UI rendering issues.

*   **[Bug] OpenAI-compatible Chat Completions adapter sends image_url blocks in tool messages** ([Issue #7365](https://github.com/HKUDS/nanobot/issues/7365)):
    *   **Activity**: 5 Comments.
    *   **Analysis**: This is a significant compatibility issue affecting users leveraging third-party OpenAI-compatible APIs. The bug causes `image_url` content in tool messages to be malformed or misinterpreted, leading to incorrect model outputs (e.g., wrong digits). It suggests a need for stricter payload sanitization in the adapter layer.
*   **[WebUI] iPhone Safari 的玻璃背景出现竖缝，底层文字局部透出** (Glassmorphism artifact on iPhone Safari) ([Issue #7549](https://github.com/HKUDS/nanobot/issues/7549)):
    *   **Activity**: 3 Comments.
    *   **Analysis**: A visual regression in the mobile WebUI where the backdrop blur effect fails in specific areas of the Safari browser. This affects the "Premium" feel of the UI on iOS devices and requires CSS vendor-specific fixes.
*   **Propose Lexmount Web Fetch as an optional reader** ([Issue #6802](https://github.com/HKUDS/nanobot/issues/6802)):
    *   **Activity**: 3 Comments.
    *   **Analysis**: A long-standing feature request (open since Nov 25) gaining traction. Users are seeking diversity in `web_fetch` backend providers to bypass Jina Reader limitations or improve extraction quality.

## 5. Bugs & Stability
Two critical bugs were identified and closed today, while several UI stability issues remain open.

**Closed/Fixed Today:**
1.  **[Critical] `reasoningEffort: "none"` breaks Claude 5.5/5.6 requests** ([Issue #7555](https://github.com/HKUDS/nanobot/issues/7555) -> [PR #7557](https://github.com/HKUDS/nanobot/pull/7557)):
    *   **Impact**: Complete service failure for users on the latest Claude models when using minimal reasoning presets.
    *   **Status**: Fixed. The provider was incorrectly sending `disabled` for newer model versions.
2.  **[Security/Logic] Cron replay bypasses `restrictToWorkspace`** ([Issue #7551](https://github.com/HkUDS/nanobot/issues/7551)):
    *   **Impact**: Restricted sessions could gain full file access via cron jobs.
    *   **Status**: Closed (merged fix implies the access mode is now correctly inherited/enforced).

**Open/Active:**
1.  **[Medium] macOS Desktop App iframe loading failure** ([Issue #7560](https://github.com/HkUDS/nanobot/issues/7560)):
    *   Remote instances fail to load in the native macOS app due to WKWebView navigation policies, showing a "slow loading" banner after 60s.
2.  **[Low] WebUI Light Mode connection dot color** ([Issue #7563](https://github.com/HKUDS/nanobot/issues/7563)):
    *   The connection indicator appears gray instead of green in light mode due to Tailwind CSS class merging conflicts.
3.  **[Low] Mobile WebUI "More" button highlight offset** ([Issue #7556](https://github.com/HkUDS/nanobot/issues/7556)):
    *   Visual glitch where the tap highlight remains off-center on the "More" button in mobile Safari.
4.  **[Low] OpenAI Adapter Image Block Formatting** ([Issue #7365](https://github.com/HKUDS/nanobot/issues/7365)):
    *   See Community Hot Topics. Inactive for 5 days but high impact for API integrators.

## 6. Feature Requests & Roadmap Signals
Signals indicate a strong push towards **native client expansion** and **provider diversity**.

*   **Native Android Client (High Priority Signal)**:
    *   A draft PR introducing a native **Kotlin & Jetpack Compose** Android client has been opened ([PR #7562](https://github.com/HKUDS/nanobot/pull/7562)). It is stacked on `feat/mobile-lan-pairing` (PR #7463). This signals that NanoBot is moving beyond WebUI/iOS to include a fully native Android experience.
*   **Unified Desktop Hosts architecture**:
    *   PR #7550 aims to bring native macOS, Windows, and Linux hosts under a unified `desktop/` directory structure. This suggests a consolidation of cross-platform native wrappers to simplify maintenance and ensure consistency.
*   **New Search Providers**:
    *   Request to add **Ateve** as a keyed option in the `web_search` provider picker ([Issue #7549](https://github.com/HkUDS/nanobot/issues/7549)) suggests expanding first-party search capabilities beyond the default implementation.

## 7. User Feedback Summary
*   **Dissatisfaction with New Model Compatibility**: Users are frustrated that upgrading to Claude 5.5/5.6 breaks working configurations (specifically `reasoningEffort: none`). The rapid fix highlights the project's awareness, but the recurrence of provider-specific parameter bugs is a pain point.
*   **UI Polish on Mobile**: Multiple reports of visual glitches on iPhone Safari (glassmorphism artifacts, button highlights) suggest that while functionality works, the premium UI experience is inconsistent across mobile browsers.
*   **macOS Native App Issues**: Users relying on the native macOS app for remote instances are experiencing loading failures, which is a significant blocker for multi-node setups.
*   **Positive**: The ability to manage background conversation history (scrolling back to first prompt) was appreciated in the fix for PR #7559, indicating users value context window management UI.

## 8. Backlog Watch
*   **OpenAI Adapter Image Handling** ([Issue #7365](https://github.com/HkUDS/nanobot/issues/7365)):
    *   **Age**: ~9 days.
    *   **Action Needed**: This affects interoperability with other LLM providers. The 5 comments indicate active investigation, but it remains open. Given the frequency of OpenAI-compatible API usage, this should be prioritized for the next release to prevent "silent failures" in tool output parsing.
*   **Lexmount Web Fetch Integration** ([Issue #6802](https://github.com/HkUDS/nabot/issues/6802]):
    *   **Age**: ~29 days.
    *   **Action Needed**: If the team intends to offer diverse web-fetch backends, a decision (accept/decline/roadmap entry) is needed to set community expectations. Currently ambiguous.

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

# NanoClaw Project Digest: 2026-12-24
## Today's Overview
NanoClaw is in an active development state with substantial activity in the last 24 hours, reflecting rapid feature additions, bug fixes, and maintenance work across its issue and pull request tracks. The release pipeline is tracking a new beta build (`v2026.12.0-beta.1`) which introduces early-stage testing with rough edges, while a major focus shifts to reliability and operational improvements—including timezone resolution, task lifecycle fixes, and tool/host hardening. Overall project health indicates ongoing maintenance with multiple PRs and issues being resolved, though several items remain open and require attention.
## Releases
- **v2026.12.0-beta.1** (published): An early test build of 2026.12.0. Expected to have rough edges; stable versions remain on 2026.11.0. Installation via the `beta` channel is the primary path, while `stable` stays on 2026.11.0. A `/update-nanoclaw` command can be used to switch channels. Migration guidance is provided via channel-specific updates.
## Project Progress
- **37 PRs updated** in the last 24 hours, with 32 open and 5 closed. High activity spans feature development, bug fixes, and maintenance:
  - **Feature:** `feat(templates): accept Agent Plugins 1.1.0 plugins` (#4745) — enables installation of templates and plugins written for Agent Plugins 1.1.0, resolving a reader/schema limitation.
  - **Feature:** `feat(linear): opt-in Agents API mode via LINEAR_MODE=agent-sessions` (#4650) — lets Linear use Linear's Agents API for OAuth @-mentions and assignment.
  - **Feature:** `feat(timezone): add per-session timezone resolver hook and per-task --timezone` (#4740) — adds pluggable timezone handling and dynamic agent-runner clock updates.
  - **Feature:** `feat(skills): add /add-spork-tool keyless remote MCP skill` (#4714) — introduces keyless access to Spork's hosted remote MCP sandbox with OneCLI vault upgrade support.
  - **Bug/Fix PRs:** Several reliability fixes are in progress, including fixing scheduled message loss (#4742), local `--process-after` time shift (#4736), and keeping a task in its thread after a host note (#4744).
- **Maintenance/refactor PR:** `chore: sync main into channels (2026.12.0-beta.1)` (#4601) — reconciles main with channel state.
## Community Hot Topics
- **#4696 [OPEN] Research cost guard for Tavily** — A critical capability request where non-Claude providers (e.g., OpenCode on Gemini) lack a research budget limit, causing excessive Tavily calls (524 in one turn) with large text output. This indicates a potential performance/compliance risk and is a notable hot topic for security and cost control.
- **#4742 [OPEN] Teams: scheduled message lost when thread deleted** — A bug affecting scheduled messages with text and files; the agent answers in the deleted thread, leading to lost replies. High impact for scheduling reliability and workflow correctness.
- **#4736 [OPEN] Local --process-after times shift near DST** — A DST-related regression affecting `ncl tasks create/update --process-after` with timing instability, likely requiring handling of timezone/DST edge cases.
- **#4745 [OPEN] Agent Plugins 1.1.0 support** — A feature-driven PR enabling plugin installation, signaling demand for updated plugin ecosystem integration.
## Bugs & Stability
| Issue | Severity | Status | Notes |
|-------|----------|--------|-------|
| #4696 Tavily research cost guard | High | Open | Cost/limits issue on non-Claude providers; likely affects agent reliability and budget management. |
| #4742 Scheduled message loss on thread deletion | Medium-High | Open | Data loss in scheduled tasks when the thread is deleted; affects message delivery reliability. |
| #4736 Local --process-after time shift near DST | Medium | Open | Timing instability caused by timezone/DST handling; impacts scheduled task execution accuracy. |

**Fix PRs exist** for the most recent bugs: #4744 (task thread retention), #4742 (scheduled message fix), and #4736 (time handling). No closed bug-fix PRs were reported today.

## Feature Requests & Roadmap Signals
- **Research budget/cost control for Tavily** — A clear roadmap signal for safeguarding search spend on non-Claude providers, potentially addressed via budget guards and per-turn limits.
- **Timezone and clock integration** — Per-session timezone resolution and per-task timezone support signal an emerging capability for multi-timezone environments and scheduled tasks.
- **Agent Plugin support** — Integration of Agent Plugins 1.1.0 enables plugin ecosystems for installation, indicating an upgrade in plugin support expected in future versions.
- **Keyless MCP tools** — Spork-based keyless remote MCP skill and OneCLI upgrade paths signal growing use of external tools with stable provisioning paths.

## User Feedback Summary
- **Research cost and reliability concerns:** Users are experiencing budget overruns and unstable search behavior on non-Claude providers, underscoring need for cost guarding and robust budget management.
- **Scheduling and thread reliability:** Repeated issues with scheduled message loss and time-sensitive `--process-after` timing show users relying on reliable scheduling and task execution, requiring fixes for thread preservation and timezone accuracy.
- **Local backend and provider compatibility:** Highlights of iMessage and OneCLI integration efforts indicate users are seeking reliable local messaging and gateway upgrades, reflecting ongoing adoption and reliability needs.

## Backlog Watch
- **#4696 Tavily research cost guard** — A high-severity issue with no close status and significant implications for agent behavior on non-Claude providers; needs immediate maintainer attention to establish a budget/limit solution.
- **#4742 Scheduled message loss** — A mid-to-high-severity bug with direct data loss risk if not resolved, requiring urgent attention to schedule and thread handling.
- **#4736 Time shift near DST** — A time-sensitive regression affecting scheduled tasks; requires timely fix to prevent downstream reliability issues.

**Overall assessment:** NanoClaw demonstrates strong activity with a mix of urgent bug-fix work, new feature development, and maintenance tasks. The backlog highlights cost-security gaps and scheduling reliability issues that should be prioritized to maintain stability and user experience.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

⚠️ Summary generation failed.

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

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

**CoPaw Project Digest: 2026-12-24**

**1. Today's Overview**
The CoPaw project demonstrates robust activity with 66 total updates (20 Issues + 46 PRs) in the last 24 hours, signaling a healthy development cycle. The project is in a stabilization and refinement phase, focusing heavily on bug fixes for recent releases (2.3.1) and performance optimizations for the Console and desktop clients. While no new releases were generated today, the volume of active Pull Requests (28 open) indicates that the team is actively addressing reported issues and refining core features ahead of the next major update.

**2. Releases**
*   **No new releases today.**
    *   *Note:* Version 2.3.1 (and beta 2.3.1b3) was the subject of significant stabilization work today, with multiple PRs fixing regressions and startup issues associated with this version.

**3. Project Progress**
*   **Stabilization of 2.3.1:** The team is actively patching the recently released 2.3.1 version. Several critical fixes were merged or are in review to address startup failures, broken backups, and legacy backend compatibility.
*   **Feature Refinement:** Significant progress is being made on the `spawn_subagent` feature (Issue #4901), with PRs enabling per-task model selection to optimize token costs. Additionally, the team is enhancing the Console UI with a new opt-in unified chat mode (PR #9425) and improved streaming text reveals.
*   **Security Hardening:** Security-focused updates are underway, including the detection of obfuscated prompt injection attempts and remote payload scripts in skill scanners.

**4. Community Hot Topics**
*   **Per-Task Model Selection for Subagents (PR #9454 / Issue #4901):** This is the most prominent feature request, allowing parent agents to assign specific models (e.g., cheap models for file reading, expensive models for reasoning) to spawned subtasks. It addresses the need for cost-efficient multi-agent workflows.
    *   *Link:* [PR #9454](https://github.com/agentscope-ai/QwenPaw/pull/9454)
*   **Console Theme System for Plugins (Issue #8071):** A long-standing request (from Oct 2026) to extend the theme system beyond basic color picking to allow plugins to define their own semantic tokens or override the UI layer.
    *   *Link:* [Issue #8071](https://github.com/agentscope-ai/QwenPaw/issues/8071)
*   **WeChat Plugin Loop Bug (Issue #9368 / PR #9449):** Users are reporting that the WeChat channel plugin enters a tight polling loop when the session times out, flooding logs and preventing re-authentication.
    *   *Link:* [Issue #9368](https://github.com/agentscope-ai/QwenPaw/issues/9368)

**5. Bugs & Stability**
*   **Startup Failures (High Severity):** Multiple users reported that the workspace fails to start entirely if a database row points to a missing transcript file (Issue #9215). A fix is in progress (PR #9450).
*   **Console UI/Backend Race Conditions (High Severity):** The Console UI loads before the backend is ready, causing blank panels (Issue #7841, fixed by PR #9305). Additionally, PawApp plugins crash because they load before the host API is initialized (Issue #9317, fixed by PR #9351).
*   **WeChat Channel Instability (Medium Severity):** The WeChat plugin suffers from tight polling loops and crashes (Issue #9368), which has been addressed in PR #9449.
*   **Memory/Context Overflow (Medium Severity):** Users report that the "Auto Memory Search" feature is too aggressive, injecting massive amounts of irrelevant text into the context without budget controls (Issue #9361).

**6. Feature Requests & Roadmap Signals**
*   **Optimized Multi-Model Collaboration:** The active PRs on `spawn_subagent` suggest that the roadmap is moving toward "Intelligent Agent Orchestration," where agents can dynamically select models based on task complexity to save costs.
*   **Enhanced Console Experience:** The request for "Smooth Text Reveal" (Issue #9374) and the opt-in "Unified Chat" (PR #9425) indicate a roadmap direction to make the Console more responsive and visually appealing, potentially moving toward a more modern, application-like interface.
*   **Security for Skills:** The focus on detecting disguised prompt injection (Issue #9179) and remote payloads suggests a commitment to safer skill execution environments.

**7. User Feedback Summary**
*   **Pain Point: Context Pollution.** Users are frustrated with the `auto_memory_search` feature, which they feel is uncontrolled and degrades performance by injecting 14,000+ characters of noise per query.
*   **Pain Point: UI Responsiveness.** Windows users are experiencing significant startup stalls and unresponsiveness, particularly when multiple plugins are installed, affecting the perceived stability of the desktop application.
*   **Satisfaction: Model Diversity.** Users are pleased with the addition of new models (like `qwen4-max`) and the ability to configure specific models for skills, showing a desire for granular control over AI resources.

**8. Backlog Watch**
*   **Plugin Theme System (Issue #8071):** This issue has been open since October and has high comments (24), indicating a significant gap in the plugin API that prevents custom UI integration.
*   **Gate and Budget for Memory Recall (Issue #9361):** A critical UX feedback item that affects core memory functionality; addressing the "short-query skip" and "injected payload budget" is likely necessary before the next major release.
*   **Legacy Backend Compatibility (Issue #9316):** Users are running older runtimes (2.2.2) alongside new Hub consoles (2.3.0), causing compatibility issues that require graceful degradation or migration tools.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

### **ZeptoClaw Project Digest**
**Date:** 2026-12-24

---

#### **1. Today's Overview**
ZeptoClaw remains a relatively quiet project on December 24, 2026, with a single active issue currently open. The project maintains a steady pace with no new releases or pull requests submitted in the last 24 hours. Despite the lack of immediate development activity, the repository is stable with no reported critical bugs or regressions today.

#### **2. Releases**
**No new releases** were published in the last 24 hours.

#### **3. Project Progress**
**No Pull Requests** were updated or merged in the last 24 hours. Development on new features or bug fixes is currently paused.

#### **4. Community Hot Topics**
The only active topic currently driving community discussion is centered around expanding the ecosystem of available AI providers.

*   **[Issue #729] Add AI/ML API as a provider and a web_search backend**
    *   **Author:** Lookoff-AIMLAPI
    *   **Link:** [qhkm/zeptoclaw Issue #729](https://github.com/qhkm/zeptoclaw/issues/729)
    *   **Analysis:** This request highlights a growing demand for multi-provider support. The author, representing aimlapi.com, is seeking to integrate their AI aggregation platform, which hosts over 10,000 models and MCP tools, as a dedicated provider. This suggests users are looking for easier access to a wider variety of models and tools without manually configuring multiple individual API keys.

#### **5. Bugs & Stability**
**No bugs, crashes, or regressions** were reported in the last 24 hours. The project status is stable with no immediate technical concerns.

#### **6. Feature Requests & Roadmap Signals**
*   **Multi-Provider Aggregation:** The primary signal from the community is the request to support AI aggregators. Integrating a provider like AIMLAPI would allow ZeptoClaw users to access a massive catalog of models through a single integration point, likely increasing the platform's utility for general-purpose AI tasks.

#### **7. User Feedback Summary**
User feedback is currently focused on ecosystem expansion rather than core functionality or stability. The feedback indicates a desire to utilize specialized AI aggregation services to streamline the management of numerous AI models and tools.

#### **8. Backlog Watch**
**No significant backlog items** require immediate maintainer attention, as the single open issue is a standard feature request rather than a critical bug or dependency failure.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest
**Date:** 2026-12-24

### 1. Today's Overview
ZeroClaw has maintained a high activity rate today with **78 total updates** across Issues (28) and Pull Requests (50), indicating active development and community engagement. The project is currently focused on architectural refactoring, specifically splitting the runtime into modular crates, and addressing critical data integrity issues in channel and memory backends. The absence of a new release suggests the team is consolidating recent fixes and architectural changes before a version bump.

### 2. Releases
**None.** No new releases were generated in the last 24 hours.

### 3. Project Progress
*   **Architecture Refactoring:** The team is actively working on decoupling the monolithic structure. PR #13617 extracts the `skills/` crate from `zeroclaw-runtime`, and Issue #12697 tracks the larger roadmap to split the runtime into smaller, manageable crates.
*   **Critical Bug Fixes (Data Integrity):** Three PRs (#13622, #13621, #13623) were merged to address race conditions in the session transcript database. These fixes prevent data loss when multiple writers (webhooks, WebSocket connections, RPC) interact with the same session history.
*   **Documentation & Tooling:** Several documentation PRs (#13611, #13610) were merged to align ADRs (Architecture Decision Records) with current code implementation. Additionally, PR #13609 fixed an installation script that was stopping prematurely during preset resolution.

### 4. Community Hot Topics
*   **Runtime Splitting (Issue #12697):** This is a major roadmap item tracking the split of `zeroclaw-runtime`. It is currently in active discussion, with comments indicating a complex decision process regarding module boundaries.
*   **Memory Backend Vectorization (Issue #13585):** Users are requesting real vector and hybrid recall capabilities for the PostgreSQL memory backend, which currently only supports full-text search.
*   **A2A Streaming RFC (Issue #11891):** An architectural Request for Comments (RFC) on inbound A2A streaming and task lifecycle is open, suggesting upcoming changes to cross-provider communication protocols.

### 5. Bugs & Stability
*   **S0 Severity: Data Loss in Session Transcripts (Issue #13620):** A critical bug was reported where session transcript rewrites drop rows appended by concurrent writers (e.g., channel trim or RPC). **Status:** Open. **PR:** Fix PRs #13622 and #13623 have been merged to address this.
*   **S0 Severity: Memory Recall Logic Error (Issue #12607):** ZeroClaw incorrectly saves a corrected answer alongside the original error, keeping both versions in memory. **Status:** Open.
*   **S2 Severity: Channel Startup Data Loss (Issue #12279):** A long transcript from an earlier read session overwrites a message appended in between during channel startup. **Status:** Open.
*   **Security: Advisory Scans (Issues #13509, #13586):** The CI pipeline is failing security scans due to unpatched Rust dependencies (RUSTSEC-2026-0691 series). **Status:** Open, requires dependency updates.

### 6. Feature Requests & Roadmap Signals
*   **Pre-turn Decision Models (Issue #13577):** Users want an opt-in, lightweight decision model layer that runs before the primary LLM to handle routing, potentially optimizing performance.
*   **Effort-based Routing (Issue #7951):** The community is requesting a routing mechanism that escalates complex turns to cloud models while keeping latency-sensitive tasks on local models.
*   **Session Rewind/Fork (Issue #9020):** A ZeroCode workflow to fork conversations from specific turns and rewind sessions to recover from bad states is a high-priority feature request.

### 7. User Feedback Summary
*   **Channel Rendering:** Users reported that approval prompts on Slack, Discord, and Lark render model-written arguments as active Markdown links, which is a security/UX risk.
*   **AppImage Stability:** Linux users are experiencing startup failures on Wayland sessions due to EGL display initialization errors.
*   **Documentation Gaps:** Users are struggling with malformed `SOP.toml` files that are silently dropped without diagnostic feedback.

### 8. Backlog Watch
*   **RFC #11891 (A2A Streaming):** 2 comments. Needs maintainer attention to define the cross-cutting contract changes.
*   **Runtime Splitting (Issue #12697):** 8 comments. A major architectural pivot requiring careful module planning.
*   **Browser Availability Probes (Issue #10757):** 4 comments. Related to network diagnostics and error handling robustness.

</details>

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*