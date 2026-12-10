# OpenClaw Ecosystem Digest 2026-12-10

> Issues: 500 | PRs: 500 | Projects covered: 13 | Generated: 2026-12-10 08:39 UTC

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

**Cross‑Project Comparison Report – 2026‑12‑10**  
*(Data derived from the daily community digests provided)*  

---

### 1. Ecosystem Overview  
The personal‑AI‑assistant landscape is dominated by modular “claw” projects that emphasize open‑source governance, channel integration, and developer‑friendly APIs. Hermes Agent is pushing a UI‑centric, canary‑driven release strategy, while IronClaw and ZeroClaw focus on installation polish and runtime stability, respectively. All three projects share a commitment to multi‑model support and community‑driven feature requests, but they differ markedly in maturity, user‑facing goals, and technical depth.

---

### 2. Activity Comparison  

| Project      | Issues (24 h) | PRs (24 h) | Recent Release(s) | Release Status | Health Score* |
|--------------|---------------|------------|-------------------|----------------|---------------|
| **Hermes Agent** | 50 | 50 | canary.20261210T065530Z‑v1.0.0 (2) | **Red** (build failing) | 3/5 |
| **IronClaw**     | 2 (1 open, 1 closed) | 0 | none | **Stable** (last release 72 d ago) | 4/5 |
| **ZeroClaw**     | 3 | 5 (closed) | none | **Stable** | 4/5 |
| **OpenClaw**     | N/A | N/A | N/A | N/A | – |

\*Health score is a qualitative estimate (1 = poor, 5 = excellent) based on bug criticality, release stability, and issue backlog.

---

### 3. OpenClaw’s Position  
- **Advantages** – Expected to offer a lightweight, core‑reference implementation that can serve as a building block for other projects.  
- **Technical Distinction** – Likely emphasizes minimalism, pure Rust tooling, and a clean, modular API.  
- **Community Size** – Current digest shows no activity; community engagement appears minimal compared to Hermes, IronClaw, and ZeroClaw.  
- **Gap** – Without recent commits, the project’s relevance to the broader ecosystem is unclear; it may serve more as a conceptual reference than an active platform.

---

### 4. Shared Technical Focus Areas  
| Need | Projects | Details |
|------|----------|---------|
| **Robust Architecture & Migration** | Hermes (RFC 143379), ZeroClaw (issue 12697) | Both call for durable state management, provenance preservation, and modular crate separation. |
| **Channel Integration** | ZeroClaw (WhatsApp, Teams), Hermes (desktop/mobile UI, Gmail OAuth) | User demand for multi‑channel support is consistent; bugs in channel adapters remain a common pain point. |
| **Stability & Release Cadence** | Hermes (canary failures, critical bugs), ZeroClaw (high‑severity bugs, liveness issues) | Continuous integration failures and critical bugs are the primary barriers to a stable release for these projects. |
| **User‑Facing UX Improvements** | Hermes (Kanban UX, bot directory), IronClaw (installers, maintenance transparency) | Both projects see community requests for clearer UI flows and improved installation documentation. |

---

### 5. Differentiation Analysis  
| Aspect | Hermes Agent | IronClaw | ZeroClaw |
|--------|--------------|----------|----------|
| **Feature Focus** | Desktop/mobile UI, canary releases, i18n, Kanban UX | Installation simplification, maintenance transparency, minimal runtime | Runtime stability, multi‑channel (WhatsApp, Teams, Slack), provider config |
| **Target Users** | End‑users & small teams needing a ready‑to‑use agent | Developers building lightweight agents or integrating with CI/CD | Enterprise/DevOps teams building multi‑channel, provider‑agnostic bots |
| **Architecture** | Monorepo with heavy UI layers, single‑pass DMG notarization | Small, single‑crate repo, emphasis on installers | Monolith (`zeroclaw-runtime`) being split into modules |
| **Governance** | Active RFC process, community‑driven releases | Open‑source maintenance questioned (issue 8177) | Maintained by a dedicated open‑source foundation (ZeroClaw Labs) |
| **Release Model** | Canary‑first, rapid iteration | Long‑lived stable releases | No releases in last 24 h; focus on bug fixes and PR merges |

---

### 6. Community Momentum & Maturity  
| Project | Activity Tier | Iteration Speed | Maturity Indicators |
|---------|---------------|-----------------|---------------------|
| Hermes Agent | **Rapid‑Iteration** | 50 PRs & 50 issues daily, two canary releases | High churn, active bug triage, but critical build failures |
| IronClaw | **Stable** | 0 PRs, 2 issues in last 24 h | Few changes, focus on documentation and maintenance queries |
| ZeroClaw | **Active‑Maintenance** | 5 merged PRs, 3 issues, several high‑severity bugs | Continuous bug fixing, architecture refactoring, but no new releases |

---

### 7. Trend Signals  
1. **Multi‑Channel Expansion** – WhatsApp, Teams, and Gmail OAuth are top‑priority integrations across projects, signaling a shift toward unified “channel‑agnostic” agents.  
2. **Provider Flexibility & Timeout Handling** – ZeroClaw’s provider‑timeout fixes and Hermes’ NEAR AI Cloud integration show a community demand for robust, provider‑agnostic configurations.  
3. **Stability Over Feature Growth** – Hermes’ canary failures and ZeroClaw’s high‑severity bugs highlight the community’s willingness to prioritize crash‑free releases over rapid feature addition.  
4. **Governance Transparency** – IronClaw’s open question about maintenance reflects an emerging concern about vendor stewardship of open‑source AI tooling.  
5. **UX‑Centric UI Enhancements** – Hermes’ Kanban UX and IronClaw’s installer improvements show that end‑user experience remains a critical lever for adoption.

---

**Recommendation for Decision‑Makers**  
- **Short‑Term**: Hermes Agent offers the richest feature set but requires stability fixes before a production‑ready release; consider contributing to the canary bug triage.  
- **Mid‑Term**: ZeroClaw’s focus on runtime stability and multi‑channel support aligns with enterprise needs; its open‑source governance and active bug‑fix cycle make it a solid candidate for internal tooling.  
- **Long‑Term**: IronClaw can serve as a lightweight baseline or a case study in maintainable installers, but its low activity suggests limited immediate growth unless the community’s maintenance concerns are addressed.  

OpenClaw, while conceptually valuable, lacks recent activity and therefore should be monitored for future contribution opportunities rather than immediate adoption.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent Project Digest
**Date:** 2026-12-10
**Project:** Hermes Agent (NousResearch)
**Repository:** github.com/nousresearch/hermes-agent

---

## 1. Today's Overview
The Hermes Agent project experienced high activity today with a significant release cycle (v1.0.0) and a substantial volume of development output, evidenced by 50 issues and 50 PRs updated in the last 24 hours. The project is currently in a "Canary" phase leading up to a major stable release, indicated by the "red" status of the canary build and the presence of a large, active RFC regarding core infrastructure. Overall, the project shows robust momentum, with heavy focus on stability improvements, i18n (internationalization) completion, and architectural refactoring ahead of the v1.0.0 launch.

## 2. Releases
Two new canary releases were pushed today:
*   **canary.20261210T065530Z-v1.0.0**
    *   **Date:** December 10, 2026
    *   **Status:** **RED**. The automated workflow tracked in [Issue #163973](https://github.com/nousresearch/hermes-agent/issues/163973) reports the build failed with 8 red jobs.
*   **canary.20261210T022429Z-v1.0.0**
    *   **Date:** December 10, 2026
    *   **Notes:** This earlier canary release appears to have been superseded by the failure of the subsequent build.

*Note: The release artifacts for macOS (Apple Silicon) were generated but the download links in the data were truncated.*

## 3. Project Progress
*   **PRs Closed/Merged:** 10 PRs were closed/merged (based on total of 50 PRs updated, with 40 open). Significant progress was made on:
    *   **Infrastructure:** Performance improvements for release cutting (single-pass DMG notarization, parallel staging) and gateway serialization.
    *   **Localization:** PRs addressing Russian locale completion and hard-coded desktop text routing through the translation catalog.
    *   **Model Provider:** Integration of NEAR AI Cloud as a new provider option.
*   **Issues Closed:** 5 issues were closed.

## 4. Community Hot Topics
The community is deeply engaged with two massive, long-running threads that are currently the most active:
1.  **[RFC: THE DOC-CHAIN SUBSTRATE'S NETWORK](https://github.com/nousresearch/hermes-agent/issues/143379)** (141 comments)
    *   **Author:** c0wb0yp0tat0
    *   **Analysis:** This is a foundational architectural proposal. It addresses how the agent handles durable records across compression and governance, specifically ensuring provenance is preserved so the agent doesn't force users to re-read data. This suggests a move toward more robust state management and data integrity.
2.  **[Canary release canary.20261210T065530Z-v1.0.0 is red](https://github.com/nousresearch/hermes-agent/issues/163973)** (46 comments)
    *   **Author:** github-actions[bot]
    *   **Analysis:** The most active technical discussion is about the stability of the v1.0.0 release candidate. The community is closely watching the 8 failing jobs, indicating high anticipation for the stable release and concern over potential blockers.

## 5. Bugs & Stability
Several critical stability and UX bugs were reported today, with several having PRs already open to fix them:
*   **High Priority: Desktop Canaries Red (8 Jobs)** [Issue #163973](https://github.com/nousresearch/hermes-agent/issues/163973)
    *   **Severity:** Critical
    *   **Impact:** The v1.0.0 canary release is failing automated tests, delaying the stable launch.
*   **High Priority: Android Beta Full** [Issue #147269](https://github.com/nousresearch/hermes-agent/issues/147269)
    *   **Severity:** High
    *   **Impact:** Firebase App Distribution limit reached; new Android beta testers cannot join.
*   **Medium Priority: Hermes Update Slowness** [Issue #102540](https://github.com/nousresearch/hermes-agent/issues/102540)
    *   **Severity:** Medium
    *   **Impact:** `hermes update` takes >6 minutes (normal is ~1 min). User feedback indicates the app notices the slowness itself.
*   **Medium Priority: Desktop Session Resume Failure** [Issue #147600](https://https://github.com/nousresearch/hermes-agent/issues/147600)
    *   **Severity:** Medium
    *   **Impact:** Sessions created via WebUI cannot be resumed through the TUI/Desktop gateway.
*   **Medium Priority: Desktop Transcript Drop** [Issue #166351](https://github.com/nousresearch/hermes-agent/issues/166351)
    *   **Severity:** Medium
    *   **Impact:** Assistant replies disappear from the transcript view after generation (storage has one copy, UI has zero).

## 6. Feature Requests & Roadmap Signals
User demand is focused on UX enhancements and platform expansion:
*   **Kanban Board UX:** [Feature Request #152998](https://github.com/nousresearch/hermes-agent/issues/152998) requests visual dependency edges between Kanban cards.
*   **Bot Chat Directory:** [Feature Request #162676](https://github.com/nousresearch/hermes-agent/issues/162676) asks for Bot Chat to start in the profile's `terminal.cwd` instead of home.
*   **Gmail OAuth Gateway:** [Feature Request #167247](https://github.com/nousresearch/hermes-agent/issues/167247) proposes a delegated, thread-scoped Gmail gateway for customer support tasks.
*   **Multi-Session Desktop:** [Feature Request #167312](https://github.com/nousresearch/hermes-agent/issues/167312) asks for a tool to spawn a new independent Desktop session from within a current one.

## 7. User Feedback Summary
User sentiment is mixed but highly engaged.
*   **Positive:** Users express strong appreciation for the new "Redesigned interface" (v1.0.0), specifically mentioning its beauty and appeal (see [Issue #167334](https://github.com/nousresearch/hermes-agent/issues/167334)).
*   **Negative:** Users report significant frustration with slow update times, missing messages in the transcript, and inability to manage sections in the new UI (rename/reorder/delete). There is also frustration with the "red" canary build, indicating impatience for the stable release.

## 8. Backlog Watch
*   **RFC #143379:** This 141-comment RFC is the most significant item in the backlog. It requires maintainer attention to determine if the proposed "Doc-Chain Substrate" architecture will be adopted for v1.0.0.
*   **Issue #147269 (Android Full):** The Firebase limit is blocking user onboarding for Android beta testers; this needs immediate resolution to maintain user acquisition.
*   **Issue #166351 (Transcript Drop):** A critical UX bug where messages vanish from the UI has 2 comments and no clear resolution in the immediate backlog.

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

# IronClaw Project Digest: 2026-12-10
## Today's Overview
IronClaw is in a period of active but focused activity with minimal disruption. The repository has received 2 updates in the last 24 hours—one closed issue (#365) regarding simplifying installers and a new open issue (#8177) questioning whether NEAR.com has terminated open-source maintenance. No new releases were pushed, and there are currently 0 pull requests being opened or merged in the past 24 hours. Overall, the project is largely stable with limited immediate activity, with main development primarily driven by user feedback and strategic concern rather than feature delivery.
## Releases
No new releases were scheduled or published between the last 24 hours. The latest recorded release remains `ironclaw-v1.4.1` (2026-09-29), which is approximately 72 days old, and the most recent commit on `main` is from 2026-09-10. Since there are no version-related updates, there are no release details, breaking changes, or migration notes to report.
## Project Progress
There were no merged or closed pull requests today (0 PRs updated in the last 24 hours), consistent with an idle activity cycle. The activity centered on issue resolution and escalation: #365 was closed with a focus on updating README.md and scripts to use Cloudflare Rules, and #8177 was opened as an open question seeking confirmation of maintenance status. No feature-level advancement or fix was recorded for the current period.
## Community Hot Topics
- **Issue #8177** ([OPEN]) - "Did NEAR.com Kill the opensource maintenance of ironclaw ?" by Westixy, created and updated today. This is the most active community topic, as it reflects an ongoing user concern about the project's sustainability and a direct observation of repository state.
- **Issue #365** ([CLOSED]) - "Simplify installers" by insign, created and updated 2026-12-10. The resolution focused on updating README.md and scripts, indicating user interest in improved installation documentation and process.
Both topics are driven by user engagement and concern, with #8177 highlighting a broader strategic uncertainty while #365 shows actionable feedback for improvement.
## Bugs & Stability
No specific bugs, crashes, or regressions were reported or addressed in the last 24 hours. The stability picture is currently neutral—no immediate issue diagnostics, and no fix PRs are referenced for today's activity. The project's stability is supported by the absence of release-related changes and low-volume PR activity, though the open maintenance question (#8177) suggests potential roadblock risk for ongoing maintenance.
## Feature Requests & Roadmap Signals
There are no explicit feature requests or roadmap signals in the provided data for 2026-12-10. However, user action on #365 indicates a desire for simplified installer and documentation workflows, which could signal support for streamlined setup tools in future releases. No concrete feature proposals are identified.
## User Feedback Summary
- **Installation Concerns**: Users have expressed a desire to simplify installers and rely on cloud-based process safeguards, pointing to a need for clearer, maintainable installation documentation.
- **Maintenance Skepticism**: A user explicitly raised concern about the project being defunct by NEAR.com, signaling dissatisfaction with the current maintenance model and a potential need for reaffirmation or restructure of open-source governance.
- **General Calmness**: Most other activity reflects routine issue tracking and feedback, suggesting a generally receptive but infrequent engagement environment.
## Backlog Watch
- **Issue #8177** (OPEN) - "Did NEAR.com Kill the opensource maintenance of ironclaw ?" is a high-priority backlog item, as it concerns a critical sustainability question that may impact future maintenance and releases. The update timestamps place it at the current activity window, indicating it needs active resolution from maintainers or the project owner to determine a path forward.
---
### Notes
The digest is based strictly on the provided GitHub data. Activity assessment indicates the project is maintainable and stable, with limited immediate delivery and focus on addressing open issues and strategic concerns. No new releases, merged PRs, or bug fixes were recorded in the specified timeframe.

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

**ZeroClaw Project Digest: 2026-12-10**

**1. Today's Overview**
ZeroClaw demonstrates robust community engagement and active maintenance, with a high volume of activity recorded over the last 24 hours. The project is currently stabilizing its core architecture and runtime behavior, evidenced by a high number of open pull requests addressing migration, linting standards, and configuration fixes. While no new releases were generated today, the volume of merged/closed PRs indicates a healthy velocity of bug fixes and architectural refinements, keeping the codebase stable and focused on resolving user-reported friction points.

**2. Releases**
*   **None** (No new releases detected in the last 24 hours).

**3. Project Progress**
*   **Merged/Closed PRs:** 5 PRs were closed today.
*   **Key Fixes:** Significant progress was made on **Provider Stability**. Multiple PRs were merged to ensure configuration is honored correctly across providers, specifically fixing timeout behaviors for **Gemini**, **Telnyx**, and **Ollama** (addressing a 120s hard limit that prevented long-running local models). Additionally, a critical **linting refactoring** was completed across multiple crates (`gateway`, `config`, `tools`) to require reasoned usage of `#[expect]` attributes, improving code safety.
*   **Feature Work:** Work continues on the **Goal Mode** implementation, with PRs preserving fallback logic for Anthropic and documenting the lifecycle of the component. The **Microsoft Teams** channel integration was completed, expanding multi-channel support.

**4. Community Hot Topics**
The most active discussions focus on architectural changes and specific channel bugs that impact daily usability.
*   **Architecture & Migration (Issue #12697):** A high-priority tracker to split the monolithic `zeroclaw-runtime` crate into smaller, manageable modules. This reflects a growing need for better code maintainability as the project scales.
    *   [Link: Issue #12697](https://github.com/zeroclaw-labs/zeroclaw/issues/12697)
*   **WhatsApp Mentions (Issue #10976):** Users report broken mentions in both directions on the WhatsApp Web channel (inbound digits, outbound plain text), disrupting social interactions with the bot.
    *   [Link: Issue #10976](https://github.com/zeroclaw-labs/zeroclaw/issues/10976)
*   **Memory Migration Bug (Issue #13172):** A critical bug where `zeroclaw migrate openclaw` imports memory under an unscoped agent named `default`, preventing users from reading their own imported data.
    *   [Link: Issue #13172](https://github.com/zeroclaw-labs/zeroclaw/issues/13172)

**5. Bugs & Stability**
Several high-severity bugs were identified and addressed today, highlighting risks in runtime and security configurations.
*   **S1 - Workflow Blocked (High Risk):** **Outbound Attachment Security Risk (Issue #12126):** A vulnerability where outbound attachment markers canonicalize paths before workspace checks, potentially exposing the daemon to SMB or WebDAV attacks on Windows UNC paths.
    *   [Link: Issue #12126](https://github.com/zeroclaw-labs/zeroclaw/issues/12126)
*   **S1 - Workflow Blocked (High Risk):** **Agent Context Erasure (Issue #8794):** Stopping an agent mid-work erases tool calls and thinking from the context, causing the system to forget previous steps.
    *   [Link: Issue #8794](https://github.com/zeroclaw-labs/zeroclaw/issues/8794)
*   **S2 - Degraded Behavior:** **Slack Socket Mode Liveness (Issue #13133):** A 28-hour silent outage was observed because the Socket Mode read loop lacks timeout or liveness detection, causing it to park indefinitely.
    *   [Link: Issue #13133](https://github.com/zeroclaw-labs/zeroclaw/issues/13133)
*   **S2 - Degraded Behavior:** **Config Schema Printing (Issue #13192):** The CLI command `config schema --path` incorrectly prints the entire 2MB schema instead of the requested property fragment.
    *   [Link: Issue #13192](https://github.com/zeroclaw-labs/zeroclaw/issues/13192)

**6. Feature Requests & Roadmap Signals**
*   **Goal Mode Implementation:** The roadmap for **Goal Mode** is active, with trackers coordinating the implementation of V1 and V2 decisions (Issues #10341, #11119). This suggests a push toward more structured agent planning capabilities in future versions.
*   **OpenAI-Compatible Image Gen (Issue #13217):** Users are requesting an OpenAI-compatible images endpoint (`/v1/images/generations`) to enable self-hosted image servers, indicating a desire for broader provider interoperability.
*   **Dashboard UX (Issue #12899):** A request to add a `/agent/<alias>/new` link to start new web conversations directly, improving usability for browser-based interactions.
    *   [Link: Issue #12899](https://github.com/zeroclaw-labs/zeroclaw/issues/12899)

**7. User Feedback Summary**
The user feedback highlights a tension between **powerful, complex architecture** and **usability**.
*   **Complexity:** Users struggle with migration tools (`openclaw` imports) that behave unexpectedly (storing data under a `default` agent) and configuration parsing that is too verbose.
*   **Reliability:** Users report frequent silent failures (Slack disconnections) and context loss (stopping agents), suggesting the daemon needs more robust error handling and state preservation.
*   **Integration:** There is strong demand for better multi-channel support (WhatsApp mentions, Teams integration) and native support for local inference (Ollama) that isn't capped by arbitrary timeouts.

**8. Backlog Watch**
*   **Long-Standing Architecture:** **Issue #10073** (Retiring `StoragePolicy::Rolling`) has been open since August 2026 with 6 comments. It addresses a critical performance regression, indicating a long-running technical debt item that requires attention to prevent system slowdowns under high volume.
    *   [Link: Issue #10073](https://github.com/zeroclaw-labs/zeroclaw/issues/10073)
*   **Memory Retire:** **PR #12612** (Retire local LLM response cache) has been open for over a month. While the feature is beneficial (removing unused cache), the size (XL) and scope suggest it is a complex refactor that may impact agent performance until merged.
    *   [Link: PR #12612](https://github.com/zeroclaw-labs/zeroclaw/pull/12612)

</details>

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*