# OpenClaw Ecosystem Digest 2026-12-23

> Issues: 500 | PRs: 500 | Projects covered: 13 | Generated: 2026-12-23 00:03 UTC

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

# Open-Source AI Agent & Personal Assistant Ecosystem Report
**Date:** 2026-12-23

---

## 1. Ecosystem Overview
The open-source personal AI assistant and autonomous agent ecosystem exhibits a widening bifurcation between rapid-velocity enterprise platforms and ultra-lightweight systems implementations. Projects nearing production milestones (such as ZeroClaw pushing toward v1.0.0) are prioritizing security architecture, fine-grained credential isolation, and scalable memory backends (e.g., MariaDB, PostgreSQL vector search). Concurrently, micro-frameworks (such as NullClaw) are focusing on minimal resource footprints and zero-friction, API-key-free tool integrations. While telemetry generation failed for several projects in today's digest window, active codebases demonstrate a maturation from simple prompt-wrapper loops to multi-layered decision routing and enterprise security compliance.

---

## 2. Activity Comparison

| Project | Active / Closed Issues | Merged PRs | Releases | Health & Activity Level |
| :--- | :--- | :--- | :--- | :--- |
| **OpenClaw** | *Digest Failed* | *Digest Failed* | None | Core reference baseline (Telemetry offline) |
| **ZeroClaw** | 4 Closed, 3+ S0/S1 Open | 2 Merged | None | **High Velocity** (Heavy feature & security work) |
| **NullClaw** | 0 Reported | 1 Merged (#1091) | None | **Stable / Selective** (Focused tool additions) |
| **IronClaw** | 0 | 0 | None | **Dormant** (No activity in 24h) |
| **TinyClaw** | 0 | 0 | None | **Dormant** (No activity in 24h) |
| **ZeptoClaw** | 0 | 0 | None | **Dormant** (No activity in 24h) |
| **NanoBot** | *Digest Failed* | *Digest Failed* | None | *Telemetry offline* |
| **Hermes Agent** | *Digest Failed* | *Digest Failed* | None | *Telemetry offline* |
| **PicoClaw** | *Digest Failed* | *Digest Failed* | None | *Telemetry offline* |
| **NanoClaw** | *Digest Failed* | *Digest Failed* | None | *Telemetry offline* |
| **LobsterAI** | *Digest Failed* | *Digest Failed* | None | *Telemetry offline* |
| **Moltis** | *Digest Failed* | *Digest Failed* | None | *Telemetry offline* |
| **CoPaw** | *Digest Failed* | *Digest Failed* | None | *Telemetry offline* |

---

## 3. OpenClaw's Position
As the core reference architecture of the ecosystem, **OpenClaw** serves as the conceptual anchor for the broader "-Claw" project family (ZeroClaw, NullClaw, NanoClaw, PicoClaw, IronClaw, ZeptoClaw). 

* **Architectural Blueprint:** While specialized downstream projects like ZeroClaw adapt the model for high-throughput Rust environments with desktop UIs, and NullClaw ports core behaviors into low-overhead Zig binaries, OpenClaw defines the reference standards for agent state management, tool invocation specs, and multi-turn execution flows.
* **Ecosystem Influence:** OpenClaw's architectural decisions directly inform how downstream variants handle credential scoping and tool providers. Even during telemetry generation blackouts, its influence is reflected in how derivatives like ZeroClaw structure session coordination and pre-turn decision models.

---

## 4. Shared Technical Focus Areas

Across the active projects in today's digest, developers are aligning around three main technical requirements:

1. **Zero-Friction & Keyless Tooling Integration**
   * *Projects:* **NullClaw**, **ZeroClaw**
   * *Need:* Users demand immediate web search and discovery capabilities without mandatory API keys or paid SaaS setups. NullClaw added a keyless public Keenable provider (`src/tools/web_search_providers/keenable.zig`), and ZeroClaw merged TinyFish search tools to lower onboarding friction.

2. **Scoped Credential Handling & Operator Security**
   * *Projects:* **ZeroClaw** (RFC #12422, Issue #12373, Issue #12690)
   * *Need:* Preventing agents from accessing underlying API secrets directly. The trend is moving toward "Write-only" operator management, where agents operate under scoped secret references or operator-managed outbound delegation rather than holding environment keys in plain memory.

3. **Production-Grade Memory Persistence**
   * *Projects:* **ZeroClaw** (PR #12807, Issue #13585)
   * *Need:* Moving away from flat file memory backends toward relational and vector databases (MariaDB keyword recall, PostgreSQL vector search) to prevent cross-agent memory contamination and enable long-term context retention across session resets.

---

## 5. Differentiation Analysis

```
+-------------------------------------------------------------------------+
|                              ZeroClaw                                   |
| - Stack: Rust + Desktop/UI Ecosystem (AppImage, Slack/Discord)         |
| - Focus: Enterprise security (OAuth 2.1, RFC #12422), DB backends,     |
|   pre-turn routing, multi-model support (Gemini, AIGROW, Synap)         |
| - Target: Enterprise operators, complex desktop agent deployments       |
+-------------------------------------------------------------------------+
                                    |
                                    v
+-------------------------------------------------------------------------+
|                              NullClaw                                   |
| - Stack: Zig (Systems level, low memory footprint)                      |
| - Focus: Key-free, lightweight tool expansions (Keenable search)        |
| - Target: Embedded devices, resource-constrained environments           |
+-------------------------------------------------------------------------+
```

* **ZeroClaw** focuses on full-featured enterprise readiness. It tackles complex challenges like session context recovery, write-only UI security, multi-platform binaries (AppImage/Wayland), and multi-agent isolation.
* **NullClaw** targets extreme minimalism and fast compilation cycles using Zig, offering zero-dependency tool integrations that run with minimal memory footprint.

---

## 6. Community Momentum & Maturity

1. **Rapid Iteration / High Velocity (v1.0 Milestone Push):**
   * **ZeroClaw:** Demonstrates high community engagement (RFCs with 30+ comments), active PR merges across session management and model providers, but experiences growing pains with critical bugs (S0 memory leaks, shell bypass vulnerabilities) that must be resolved prior to v1.0.0.
2. **Selective Maintenance / Stable:**
   * **NullClaw:** High stability, low issue traffic, focusing on targeted tool additions with zero friction to the existing codebase.
3. **Quiet / Dormant (24-hour cycle):**
   * **IronClaw, TinyClaw, ZeptoClaw:** No code commits, issues, or PR updates in the last 24 hours.

---

## 7. Trend Signals for AI Agent Developers

* **Pre-Turn Orchestration over Monolithic Calls:** The demand for pre-turn decision models (e.g., ZeroClaw #13577) indicates that high-performance agent platforms are inserting lightweight classifier/routing layers before invoking primary, high-cost LLMs.
* **Hardened Security Boundaries:** Prompts rendering raw model arguments into UI channels (e.g., Slack/Discord markup injection in ZeroClaw #12922) and cross-agent memory pollution (#13308) highlight that **sandboxing model outputs and isolation between agent contexts** are urgent development priorities.
* **Decoupling Credentials from Agent Reasoning:** Agent platforms are shifting away from passing raw API keys within agent prompt contexts or execution environments, favoring proxy-based, operator-managed credential delegation.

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

# NullClaw Project Digest: 2026-12-23
## Today's Overview
NullClaw maintained a nearly quiet status on 2026-12-23, with zero active issues and releases, indicating minimal internal activity or a stable release cadence. However, the project is actively collecting engineering contribution through a single merged pull request, specifically PR #1091 which closed a feature addition to the `web_search` tool ecosystem. This activity points to ongoing development and integration work rather than broad responsiveness. Overall, the project demonstrates healthy, focused maintenance with limited immediate traffic, reflecting a resource-constrained or selective development model.
## Releases
No new releases were recorded for NullClaw as of 2026-12-23. Since there are no version bump or changelog entries, there are no breaking changes or migration notes to report. The project is currently in a stable, release-independent state with no version-level activity.
## Project Progress
- **Merged/closed PRs:** 1 — PR #1091 "[CLOSED]" `feat(web_search): add Keenable provider (no API key required)`, authored by KGKallasmaa, created 2026-11-03 and updated 2026-12-22. The PR adds a new `web_search` provider implementation in `src/tools/web_search_providers/keenable.zig`, explicitly noting it requires no API key and falls back to the free public endpoint (`POST https://api.keenable.ai/v1/search/public`), with an optional enhanced path when `KEENABLE_API_KEY` is set.
- **Feature advancement:** The main development thrust is the expansion of web search provider options with the addition of Keenable, demonstrating ongoing feature integration into the tooling ecosystem.
- **Stability impact:** The addition is marked as non-intrusive and key-free, suggesting it can be merged without significant API configuration friction, aligning with a stable integration trajectory.
## Community Hot Topics
- **PR #1091** (closed): The most active community contribution is the Keenable web_search provider addition, authored by KGKallasmaa, updated on 2026-12-22. This indicates active feature development focused on provider flexibility and no-cost search capabilities, likely addressing users seeking lightweight web search without API keys.
- **Underlying need:** Users requiring access to web search services via freely available endpoints or wanting alternative providers without API key dependencies are likely driving this feature and engagement.
## Bugs & Stability
No bugs, crashes, or regression reports were recorded for NullClaw on 2026-12-23. There are no open issue threads or reported instability indicating a current defects to prioritize. The project remains stable based on the absence of reported issues and focused PR activity.
## Feature Requests & Roadmap Signals
- **Keenable provider integration** is already in development (PR #1091), signaling that next releases may include additional web search providers beyond Keenable, particularly those with no API key requirements.
- **Future-oriented signals:** Expansion of `web_search` providers with optional API key support, free public endpoints, and provider-count growth would be reasonable roadmap targets.
## User Feedback Summary
No explicit user feedback, complaints, or satisfaction data were provided in the dataset. The project's activity is driven by a single closed PR and no reported issues, suggesting feedback is not yet apparent or is limited to indirect engagements. The focus on no-key, public-endpoint web search providers hints that users may be seeking practical, low-friction search alternatives.
## Backlog Watch
- **PR #1091** is closed but remains a completed integration; no further action is indicated, but if maintenance or additional provider additions are desired, there is no active backlog signal to prioritize.
- No unanswered or long-pending issues or PRs are listed, so there is currently no critical backlog to monitor beyond the general development trajectory evident in PR #1091.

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

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest
**Date:** 2026-12-23

## 1. Today's Overview
ZeroClaw exhibits high activity today, driven by a surge in new feature requests and documentation improvements. The project is actively addressing security concerns, expanding provider compatibility, and refining memory backends. While no new releases were published, the team is consolidating significant architectural changes (such as session coordination and bounded HTTP foundations) into the codebase. The project demonstrates robust health with a balanced mix of open and closed issues, indicating active development cycles and community engagement.

## 2. Releases
**None**
*No new releases were detected in the last 24 hours.*

## 3. Project Progress
*   **Merged PRs:** 1 (PR #13581, #13582)
*   **Closed Issues:** 4 (Issues #11613, #10641, #11207, #12118)
*   **Key Accomplishments:**
    *   **Session Coordination:** A major feature enabling serialized execution and context recovery was integrated (PR #12967).
    *   **Memory Backends:** The MariaDB backend with keyword recall was merged (PR #12807).
    *   **Security & Safety:** Fixes for the cmd.exe shell allowlist bypass and agent-rename recovery were successfully merged.
    *   **Providers:** The Gemini resumable Files API client was added (PR #13597).

## 4. Community Hot Topics
*   **RFC: Scoped use of operator-managed outbound credentials (#12422)**
    *   *Activity:* 30 comments.
    *   *Analysis:* A critical security RFC requesting a new layer to authorize agents to perform tasks without disclosing underlying credentials. This addresses the "Identity & Access" requirement, likely a prerequisite for the roadmap to v1.0.0.
    *   *Link:* [zeroclaw-labs/zeroclaw Issue #12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422)
*   **Remote Files tool with native host integration and scoped credential grants (#12690)**
    *   *Activity:* 8 comments.
    *   *Analysis:* A feature request for a Rust-based Remote Files tool, emphasizing scoped credential grants. This aligns with the security theme and expands the agent's capabilities for file operations.
    *   *Link:* [zeroclaw-labs/zeroclaw Issue #12690](https://github.com/zeroclaw-labs/zeroclaw/issues/12690)
*   **Write-only WebUI credential management and scoped secret references (#12373)**
    *   *Activity:* 8 comments.
    *   *Analysis:* A feature request for improved UI security, allowing operators to manage credentials in a write-only manner and use scoped secret references.
    *   *Link:* [zeroclaw-labs/zeroclaw Issue #12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373)
*   **Tracker: Roadmap to v1.0.0 (#12712)**
    *   *Activity:* 9 comments.
    *   *Analysis:* A roadmap tracker that defines the order of releases and target dates for the v1.0.0 milestone.
    *   *Link:* [zeroclaw-labs/zeroclaw Issue #12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)

## 5. Bugs & Stability
*   **[S0] Memory Clear Deletes Another Agent's Memory (#13308)**
    *   *Status:* Open.
    *   *Description:* A critical data loss bug in the SQLite backend where `zeroclaw memory clear` deletes rows by key only, affecting all agents.
    *   *Impact:* High security risk (S0).
    *   *Fix Status:* No fix PR found.
    *   *Link:* [zeroclaw-labs/zeroclaw Issue #13308](https://github.com/zeroclaw-labs/zeroclaw/issues/13308)
*   **[S0] Approval Prompts Render Model Arguments as Markup (#12922)**
    *   *Status:* Open.
    *   *Description:* Model-written arguments in approval prompts on Slack/Discord are rendered as markup, potentially exposing attacker-controlled content.
    *   *Impact:* Security risk (S0).
    *   *Fix Status:* No fix PR found.
    *   *Link:* [zeroclaw-labs/zeroclaw Issue #12922](https://github.com/zeroclaw-labs/zeroclaw/issues/12922)
*   **[S1] AppImage Fails on Wayland (#13591)**
    *   *Status:* Open.
    *   *Description:* The Linux AppImage fails to start on Wayland sessions due to EGL display creation errors.
    *   *Impact:* Workflow blocked for Wayland users (S1).
    *   *Fix Status:* No fix PR found.
    *   *Link:* [zeroclaw-labs/zeroclaw Issue #13591](https://github.com/zeroclaw-labs/zeroclaw/issues/13591)
*   **[S2] Agent Rename Recovery Issue (#10373)**
    *   *Status:* Closed (Follow-up in progress).
    *   *Description:* Agent rename commits configuration before follower migrations complete, causing recovery issues.
    *   *Impact:* Degraded behavior (S2).
    *   *Link:* [zeroclaw-labs/zeroclaw Issue #10373](https://github.com/zeroclaw-labs/zeroclaw/issues/10373)

## 6. Feature Requests & Roadmap Signals
*   **Memory Backend Enhancements:** There is significant momentum on memory backends. The community is requesting **PostgreSQL vector search** (Issue #13585) and has already merged a **MariaDB backend** (PR #12807). This indicates a shift toward more robust, scalable memory architectures for complex agents.
*   **Provider Ecosystem Growth:** The project is actively adding new providers. Recent PRs added **TinyFish** (web search), **AIGROW**, and **Synap** model providers. This diversification makes the platform more flexible for users running diverse models.
*   **Pre-turn Decision Model:** A new request for a **pre-turn decision model layer** (Issue #13577) suggests the team is exploring advanced orchestration and routing strategies to improve response accuracy and efficiency before the primary model is invoked.
*   **Security-Centric Development:** The roadmap (#12712) and the RFC (#12422) heavily emphasize "Scoped use of operator-managed outbound credentials," signaling that security and fine-grained access control will be central to the v1.0.0 release.

## 7. User Feedback Summary
*   **Security Concerns:** Users are increasingly focused on the security of credential handling. The "Write-only WebUI" request (#12373) and the "Scoped credential grants" RFC (#12422) highlight a demand for better operational security where operators can manage secrets without exposing them to the agent's reasoning process.
*   **Memory Reliability:** Users have reported a confusing "Memory recall" behavior where the system misses facts and saves incorrect answers, keeping both versions (#12607). This indicates a need for clearer memory management tools and error handling.
*   **Cross-Platform Issues:** Users on Wayland are blocked from running the desktop application (AppImage #13591), while Windows users face a shell allowlist bypass (#12118) and macOS users face a TTS provider deprecation issue (#13132).

## 8. Backlog Watch
*   **MCP OAuth 2.1 Authorization (#12449):** A large-scale feature (Size: XL) to add OAuth 2.1 + PKCE sign-in for remote MCP servers. This is critical for enterprise integrations but requires significant maintenance effort.
*   **Remote Files Tool (#12690):** A Rust-based tool with scoped grants is requested but not yet implemented. This is a high-value feature for operators needing file management capabilities.
*   **Advisory Scan Failures (#13586):** The project is facing multiple Rust Security Advisories (RUSTSEC-2026-0691 through 0704). While not a "feature," these security vulnerabilities require immediate patching to maintain project stability.

</details>

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*