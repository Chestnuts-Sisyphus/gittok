# OpenClaw Ecosystem Digest 2026-12-29

> Issues: 500 | PRs: 500 | Projects covered: 13 | Generated: 2026-12-29 02:42 UTC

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

# PicoClaw Project Digest: 2026-12-29
## Today's Overview
PicoClaw is in a relatively static but active state as of 2026-12-29, with only 1 issue being updated in the last 24 hours (an open, stale feature request for Context.dev web search provider), and 2 PRs with activity concentrated in the final days. The project has not released new versions, indicating sustained maintenance rather than rapid development. Activity is being concentrated in a couple of substantive fix PRs targeting web search snippet handling and agent history/compaction logic, suggesting ongoing reliability and multi-agent operational improvements. Overall health reflects a balanced but behind-the-current pace of development, with some issues requiring maintainer attention.
## Releases
No new releases were announced or disclosed in the provided data, so there are no version-specific changes, breaking changes, or migration notes to detail.
## Project Progress
- **Merged/closed PRs today:** 1 open PR (#3510, "fix(agent): use the session owner for legacy history and compaction") and 1 closed PR (#3483, "fix(web): keep DuckDuckGo snippets with their results"). Both were updated through 2026-12-28, indicating sustained work in the last 24 hours.
- **Feature advanced/fixed:** The DuckDuckGo snippet preservation fix addresses a edge case where result titles/URLs may lack snippets and links/snippets are collected separately, improving result integrity. The agent history/compaction fix addresses multi-agent session ownership and legacy context handling, improving reliability for multi-workspace setups.
## Community Hot Topics
- **Issue #3506** [OPEN] [stale] Feature: Add an optional Context.dev web search provider — Author: MENGUEDAVIS, Created: 2026-12-21, Updated: 2026-12-28. This is the only active item, focusing on adding a contextual web search provider to PicoClaw, likely driven by users with Context.dev API keys needing link retrieval and service querying, or opt-out behavior. It is flagged stale and has limited engagement (👍: 0), signaling attention and potential follow-up.
- **PR #3510** [OPEN] fix(agent): use the session owner for legacy history and compaction — Author: elven-cris, Created: 2026-12-28. Targets multi-agent session isolation and legacy context management, reflecting a need for cleaner context and history handling across separate workspaces.
## Bugs & Stability
- No specific bug reports or crashes were reported in the provided data for 2026-12-29. However, two fixes are in progress: #3483 addresses a web snippet collection inconsistency (potential data integrity issue), and #3510 targets agent history/compaction reliability. These fix PRs suggest the project is treating these as known stability concerns and addressing them proactively.
## Feature Requests & Roadmap Signals
- **Context.dev web search provider** (Issue #3506) is the clearest roadmap signal: it is a feature request with a clear use case (link retrieval and service querying via Context.dev) that is marked stale but still being worked on. This may appear as a feature in a future release or be addressed alongside the existing fix PRs.
- **Agent session ownership for legacy history/compaction** (PR #3510) signals a roadmap interest in improving multi-agent reliability and session management, which is likely to inform future enhancements.
## User Feedback Summary
- Primary pain point: Users with Context.dev API keys want PicoClaw to expose search results (links and service queries), with an explicit preference for stopping when the key is removed. This indicates a need for flexible, opt-in web search capability and clear user expectations around API usage.
- Secondary need: Users facing multi-agent workflow issues report session ownership and legacy context handling problems, implying dissatisfaction with inconsistent session stores and context management in shared or separate workspaces.
## Backlog Watch
- **Issue #3506** (Context.dev web search provider) is an open, stale feature request with limited interaction and no recent updates beyond a maintenance refresh. It is a high-value but currently unactioned request that should be prioritized for maintainer attention to drive feature delivery.
- **PR #3510** (session owner for legacy history/compaction) is an open fix PR with no associated comments and is therefore appropriately placed in the backlog for maintainer review to ensure it progresses toward closure.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

⚠️ Summary generation failed.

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

### Moltis Project Digest: 2026-12-29

**1. Today's Overview**
Moltis has shown minimal activity today, with a total of one issue update and zero pull requests or releases recorded. The project is currently in a maintenance or low-activity phase, with the single update being a new feature request focused on graceful shutdown mechanisms. Overall project health appears stable but static, with no urgent development cycles occurring.

**2. Releases**
*   **No new releases** were detected in the last 24 hours.

**3. Project Progress**
*   **Pull Requests:** Zero pull requests were opened or merged.
*   **Development:** No features were advanced or bugs were fixed via code today.

**4. Community Hot Topics**
*   **#1429: Graceful Gateway Shutdown** (Moltis-org/moltis Issue #1429)
    *   **Summary:** User leni8ec is requesting a mechanism to drain active agent work and durable writes before shutting down the gateway gracefully, specifically for Docker or systemd environments.
    *   **Analysis:** This is a critical infrastructure concern regarding service lifecycle management. The user needs to ensure that work currently being processed by agents is not lost or interrupted when the service is stopped, which is essential for high-availability and production reliability.

**5. Bugs & Stability**
*   **No critical bugs or crashes** were reported in the last 24 hours.

**6. Feature Requests & Roadmap Signals**
*   **Graceful Shutdown:** The request for "draining" active work highlights a need for better process control signals (SIGTERM/SIGINT handling) within the gateway containerization layers. This feature is likely to be prioritized in future versions to support production deployments using orchestration tools like Kubernetes or Docker Compose.

**7. User Feedback Summary**
*   **User Pain Point:** Users require robust shutdown handling that preserves data integrity during service termination. The current state of stopping the gateway appears to risk data loss or incomplete agent turns, which is a primary friction point for users managing stateful AI workflows.

**8. Backlog Watch**
*   **Long-standing Infrastructure Issues:** The single active issue (#1429) suggests that the backlog may be focused on operational stability rather than new feature development. No other significant backlog items require immediate maintainer attention based on today's data.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

# CoPaw Project Digest: 2026-12-29

## 1. Today's Overview
Activity on the CoPaw repository remained robust with 78 total updates (28 Issues, 50 PRs) in the last 24 hours. The project is currently in a stable maintenance and feature development phase (no new releases). Recent work has focused on sandbox security hardening, Scroll context management improvements, and desktop application UX enhancements. The community is actively addressing stability issues in the 2.3.1 series, particularly around audio handling, sandbox enforcement, and background task notifications.

## 2. Releases
**None.** The project is operating on version 2.3.1 (with post-releases and betas in active development).

## 3. Project Progress
*   **Bug Fixes (Merged/Closed):** Several critical stability fixes were merged today. The team addressed the `deny_paths` enforcement issue in the Landlock sandbox (PR #9539), ensuring system read-only paths are respected. Audio handling was corrected to properly reject `input_audio` when `supports_audio=false` (PR #9538). Background task notification ownership was hardened to prevent sessions from being incorrectly targeted (PR #9414). Additionally, the CLI was fixed to bootstrap a missing `pip` in `uv` environments (PR #9430).
*   **Feature Development (Open PRs):** Significant work continues on the Scroll context system, including checkpointing long-running tool chains (PR #9338) and explaining compaction decisions (PR #9421). The Console settings management is being unified for better workflows (PR #9533), and a dedicated model for automatic chat titles is being added (PR #9358). A large-scale feature for switching between QwenPaw and Codex in a single chat (PR #9165) is under review.

## 4. Community Hot Topics
The most active discussion concerns **Plugin-facing Theme Extension Points** (Issue #8071, 27 comments). Users want deeper customization for plugins beyond just `colorPrimary`, specifically requesting a semantic token override layer. This highlights a need for a more flexible theming API to support advanced plugin UIs.
*   **Issue:** [Feature]: Plugin-facing theme extension point (semantic token override layer)
    *   [agentscope-ai/QwenPaw Issue #8071](https://github.com/agentscope-ai/QwenPaw/issues/8071)
*   **PR:** [feat(console): unify settings and improve management workflows](https://github.com/agentscope-ai/QwenPaw/pull/9533) - Large scale UI refactor to fix scattered settings and installation bugs.

## 5. Bugs & Stability
*   **High Severity: Sandbox Escape (Linux).** A critical security issue was reported where the Landlock sandbox enforcement script written to `/tmp` can be exploited to execute unconfined host code (CWE-367). This affects users running the governance sandbox on Linux. A fix is currently open (PR #9539 is addressing the path enforcement, but the exploit vector needs review).
*   **High Severity: Audio Handling Crash.** The model flag `supports_audio=false` is being ignored, causing a permanent session break when audio blocks are replayed. A fix is open (PR #9538).
*   **Medium Severity: Desktop Plugin Loading.** QwenPaw Desktop may miss frontend plugins if they load after the initial startup scan (Issue #9464).
*   **Medium Severity: Session Model Override.** A saved model selection can become invalid (if the provider is disabled), effectively "bricking" the conversation and forcing a model re-selection (Issue #9377).
*   **Low Severity: OS Detection.** Windows version detection logic was failing on specific builds, causing startup errors (Issue #9160 - Fixed).

## 6. Feature Requests & Roadmap Signals
*   **Memory & Context Optimization:** Users are actively requesting controls for the automatic memory recall system (#9361). The current implementation injects too much context without budget limits or length thresholds. This suggests the roadmap is moving toward fine-grained control over RAG/Recall budgets.
*   **Tooling & Integration:** There is strong demand for a "Steer Mode" (similar to Codex) to inject information mid-execution to correct agent behavior (#1775).
*   **Desktop Parity:** The request for Linux desktop feature parity (AppImage/Deb + Computer Use via Wayland) remains a high-priority enhancement (#8442).

## 7. User Feedback Summary
Users are generally satisfied with the project's capability but are frustrated by stability regressions in recent versions (2.3.1). Specific pain points include:
*   **Context Pollution:** Unbounded `recall_history` tools are inflating context window usage and costs by ~5.3KB per request (Issue #9540).
*   **Crash Recovery:** Users experience data loss due to lack of real-time auto-save mechanisms during unexpected process termination (Issue #6542).
*   **Slow Network Stability:** Console pages fail to load due to massive all-in-one responses exceeding frontend timeouts (Issue #6635).

## 8. Backlog Watch
*   **Longstanding Feature Request:** "Steer mode" to correct agent behavior mid-execution has been open since March 2026 (#1775) with 5 comments.
*   **Missing Linux Desktop:** The request for Linux Desktop feature parity (Computer Use, Deb/AppImage) has been open since October 2026 (#8442) with 2 comments.
*   **Plugin Theming:** The advanced plugin theming API request has been open since October 2026 (#8071) with 27 comments, indicating high demand but complex implementation.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

### **ZeroClaw Project Digest (2026-12-29)**

#### **1. Today's Overview**
ZeroClaw maintains a high level of active development today, driven by a robust pipeline of 50 Pull Requests (31 open, 19 merged) and 17 Issues (13 open, 4 closed). The project is focused on stabilizing the runtime environment, improving memory handling, and refining security/identity protocols. While no new major releases were tagged today, the volume of merged fixes and configuration updates suggests a steady path toward the next version (likely v0.9.x based on previous ADR merges). Overall, the project is in a healthy, active state with a strong focus on "plumbing" improvements and security hardening.

#### **2. Releases**
**No new releases** were published in the last 24 hours.

#### **3. Project Progress**
*   **Merged PRs (19):** Significant progress was made on fixing configuration migration issues, specifically regarding Feishu/Lark integration. PRs #13532 and #12643 were merged, resolving TTS provider bugs and log trimming failures. Additionally, PR #12670 corrected documentation regarding workspace access permissions.
*   **Open PRs (31):** A large volume of work is currently pending, focusing on:
    *   **Web Interface:** Enhancing the dashboard chat experience (queueing follow-ups, showing cache reasoning).
    *   **Runtime Security:** Implementing daemon-held OIDC refresh grants (PR #12496) and verifying daemon identity in CLI calls.
    *   **New Integrations:** Adding SimpleX messaging support (PR #12316).
    *   **Agent Scope Management:** Composing execution scopes for better approval handling (PR #13083).

#### **4. Community Hot Topics**
The most discussed topics today revolve around **Identity/Security** and **Memory/Configuration**.
*   **Daemon Identity & Security (PR #12496):** This high-risk, high-priority PR (#12496) is a major architectural change allowing the daemon to hold OIDC refresh grants for device sessions, improving session continuity. It is currently merged but heavily discussed.
    *   *Link:* [zeroclaw-labs/zeroclaw PR #12496](https://github.com/zeroclaw-labs/zeroclaw/pull/12496)
*   **Memory Consistency (Issue #10755):** A critical bug regarding memory consolidation is causing agents to lose preference provenance when merging typed rows. This is a high-risk issue affecting the core memory agent logic.
    *   *Link:* [zeroclaw-labs/zeroclaw Issue #10755](https://github.com/zeroclaw-labs/zeroclaw/issues/10755)
*   **Web Chat & Cron (Issue #11917):** Users report that web chats are silent regarding cron results and pushed session messages until the first reply is sent, disrupting real-time monitoring workflows.
    *   *Link:* [zeroclaw-labs/zeroclaw Issue #11917](https://github.com/zeroclaw-labs/zeroclaw/issues/11917)

#### **5. Bugs & Stability**
Several bugs were reported today, with a focus on **system prompt limits** and **provider timeouts**.
*   **S2 - System Prompt Budget Exceeded (Issue #13786):** Users report that enabling all tools causes the default 64k system prompt budget to be exceeded, resulting in silent skill drops. This is a widespread usability issue.
    *   *Link:* [zeroclaw-labs/zeroclaw Issue #13786](https://github.com/zeroclaw-labs/zeroclaw/issues/13786)
*   **S2 - Provider Timeout (Issue #10884):** Streaming clients for OpenAI-compatible providers hard-code a 300s idle timeout that cannot be overridden via config, causing slow-first-token requests to fail.
    *   *Link:* [zeroclaw-labs/zeroclaw Issue #10884](https://github.com/zeroclaw-labs/zeroclaw/issues/10884)
*   **S2 - Memory Recall Inconsistency (Issue #12607):** The memory subsystem saves the wrong answer and retains both versions after correction, creating data corruption.
    *   *Link:* [zeroclaw-labs/zeroclaw Issue #12607](https://github.com/zeroclaw-labs/zeroclaw/issues/12607)

#### **6. Feature Requests & Roadmap Signals**
*   **MySQL 8.0 Support:** Users are requesting official support for MySQL 8.4 LTS as a memory backend, moving beyond the current best-effort MariaDB alias.
    *   *Link:* [zeroclaw-labs/zeroclaw Issue #13761](https://github.com/zeroclaw-labs/zeroclaw/issues/13761)
*   **Dashboard Notifications:** Users want unbound `cron_result` events to be shown as a single dashboard notification rather than spamming the chat with assistant replies.
    *   *Link:* [zeroclaw-labs/zeroclaw Issue #13794](https://github.com/zeroclaw-labs/zeroclaw/issues/13794)

#### **7. User Feedback Summary**
Users are actively testing the **daemon-held OIDC refresh** feature (linked to PR #12496) and reporting friction points with **memory consolidation**. There is noticeable frustration regarding the **system prompt budget** (Issue #13786), as agents are losing capabilities (skills dropped) silently when they exceed the default limit, which is too low for full-tool configurations. Users also emphasize the importance of **real-time web dashboard feedback** (Issue #11917), noting that the lack of immediate cron/session updates hinders operational oversight.

#### **8. Backlog Watch**
*   **Issue #11324:** "Verify daemon's identity in call_local" is marked as **blocked** and high-risk. It involves a complex architectural change to secure CLI interactions.
    *   *Link:* [zeroclaw-labs/zeroclaw Issue #11324](https://github.com/zeroclaw-labs/zeroclaw/issues/11324)
*   **Issue #12707:** A tracker for "Daemon-held OIDC refresh grants" is in progress but requires further implementation work.
    *   *Link:* [zeroclaw-labs/zeroclaw Issue #12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707)

</details>

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*