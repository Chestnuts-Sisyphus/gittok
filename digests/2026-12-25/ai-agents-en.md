# OpenClaw Ecosystem Digest 2026-12-25

> Issues: 500 | PRs: 500 | Projects covered: 13 | Generated: 2026-12-24 23:50 UTC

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

# Hermes Agent Project Digest
**Date:** December 25, 2026
**Repository:** [NousResearch/hermes-agent](https://github.com/nousresearch/hermes-agent)

## 1. Today's Overview
Hermes Agent experienced a high-velocity release cycle today with the patch release v1.1.1, addressing critical mobile sign-in issues and rolling out 45 merged pull requests across desktop and gateway channels. The project remains highly active, with 50 open issues and 43 open pull requests currently pending review. While the release stabilizes the v1.1.x series, the development team is actively addressing a mix of desktop UI regressions, gateway session management bugs, and tooling performance issues, indicating a mature project in a phase of refinement and polish.

## 2. Releases
**v1.1.1 (Patch Release) — Released December 24, 2026**
This patch release focuses on fixing the Hermes Mobile app's ability to sign in against the v1.1.0 gateway and rolling up 45 merged PRs.
*   **Changes:** Includes updates for desktop applications (macOS, Windows, Linux), Microsoft Store canary, and mobile integrations.
*   **Migration Notes:** Users should update their Hermes Mobile apps to ensure compatibility with the v1.1.0 gateway. Desktop users are encouraged to update to the new installers/distributions included in this patch.

**Canary Builds**
Three canary builds were published (v1.1.1, v1.1.0) to support continuous integration and testing pipelines.

## 3. Project Progress
*   **Pull Requests:** 43 Open, 7 Merged/Closed.
*   **Activity Highlights:**
    *   **Desktop UX:** Significant work on keyboard shortcuts and layout stability. PR #176087 enables searching for any action in the Ctrl+K palette, and PR #176076 fixes scrolling jumps in long chats on mobile browsers.
    *   **Gateway Performance:** PR #176083 introduces CPU optimization for idle gateway states, caching probes to reduce wake cycles.
    *   **Plugin Ecosystem:** PR #176082 updates the `agent-galaxy` plugin to v0.1.3, and PR #176077 pins the "Advanced Compression" plugin to v0.1.5 to prevent chat failures in v1.1.0.
    *   **Computer Use:** PR #176035 introduces a new capability to capture app windows on locked remote macOS machines via SSH.

## 4. Community Hot Topics
The community is actively discussing critical bugs that impact session management and file handling.
*   **Gateway Profile Isolation:** Issue #161409 (4 comments) reports that the Gateway sometimes creates Docker sandboxes from the wrong terminal volumes or another profile's configuration when hosting multiple profiles.
*   **Session State Persistence:** Issue #161134 (4 comments) highlights a bug where the Desktop app incorrectly drops the active todo list when delegated subagents are still running.
*   **Database Performance:** Issue #175447 (4 comments) details a blocking issue where the first start after upgrading to v1.0.8 blocks all state.db writers for minutes while rebuilding a message index on large databases.

## 5. Bugs & Stability
*   **High Severity:**
    *   **Session/State Loss:** Issue #161134 (Desktop) – Active todo lists disappear at turn end even when children are running.
    *   **Profile Isolation:** Issue #161409 (Gateway) – Docker volumes are incorrectly shared or empty across profiles.
    *   **Database Locking:** Issue #175447 (Gateway) – Heavy index building holds writer mutexes, blocking the entire system on startup.
*   **Medium Severity:**
    *   **Sign-In Failure:** Issue #147500 (Mobile) – "UPDATE AVAILABLE" and "Manual restart required" badges do not clear on self-hosted hosts.
    *   **Tool Logic:** Issue #77216 (Kanban) – `kanban_attach` lacks a local-path option, risking truncation for large files.
    *   **Transport Failures:** Issue #160390 (Desktop) – Electron install has no retry logic; transient network hiccups permanently pin the client in "update finishing" state.

## 6. Feature Requests & Roadmap Signals
*   **Desktop Keyboard Accessibility:** Issue #174635 requests making all keybind actions searchable in the Ctrl+K palette (Fix merged in PR #176087).
*   **Computer Use Capabilities:** The request for read-only remote Mac screenshots (PR #176035) expands the scope of the Computer Use tool for system administration tasks.
*   **Routine Orchestration:** Issue #176075 proposes allowing routines to start based on the completion or failure of other routines, enabling more complex multi-step workflows.

## 7. User Feedback Summary
User feedback indicates a strong focus on **stability and polish** for the Desktop app and **reliability** of the Gateway.
*   **Desktop:** Users are frustrated by layout shifts (Mermaid diagrams, long chats) and missing actions in the command palette. They also report that "Fork this session" functionality is broken.
*   **Gateway/Backend:** Users running large databases or multiple profiles are experiencing blocking locks and session isolation issues. Users are also concerned about the reliability of background processes and terminal context.
*   **Mobile:** Users are confused by persistent update/refresh badges that do not clear even when the system is fully updated.

## 8. Backlog Watch
Several long-standing issues are currently open with multiple comments, suggesting they are blockers for some workflows:
*   **MCP Server Parking:** Issue #161114 (Nov 28) – A parked stdio MCP server never re-reads config changes, requiring a process restart to fix.
*   **Desktop SSH Optimization:** Issue #162845 (Dec 2) – Desktop SSH inventory opens redundant logins despite having a live multiplexed master connection.
*   **Voice Toggle:** Issue #161255 (Nov 28) – `voice.toggle off` never closes the microphone stream on Windows, keeping Python processes active.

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

# NullClaw Project Digest: 2026-12-25
## Today's Overview
NullClaw is in a quiet, activity-consistent state as of 2026-12-25, with zero new issues opened or closed and zero new releases. Activity is concentrated entirely in pull requests, specifically one open PR addressing a critical compatibility issue involving the Gemini CLI provider. The project has not demonstrated significant milestones, indicating stable maintenance with focused resolution of specific operational gaps rather than broad feature delivery.
## Releases
No new releases were published or released on 2026-12-25, as confirmed by the data overview (0 new releases). There are no detailed change logs, breaking changes, or migration notes available for this date.
## Project Progress
- **1 PR updated** in the last 24 hours: PR #1108 ([OPEN](https://github.com/nullclaw/nullclaw/pull/1108)) — *fix(gemini): stop defaulting Gemini CLI to the retired gemini-2.0-flash*. This PR addresses a recent issue where `gemini-2.0-flash` was shut down on the Gemini API on June 1, 2026, and `gemini-3.6-flash` is the listed replacement. The fix targets the defaulting behavior used by onboarding and fallback logic, indicating a targeted compatibility fix rather than a broad feature advancement.
## Community Hot Topics
- **PR #1108 (OPEN)**: The most active community activity is the Gemini CLI provider fix. It directly addresses a user-visible compatibility and reliability problem—relying on a retired model—and is the sole item in the 24-hour update window. The underlying need is maintaining stable provider defaults while adopting the successor model, which likely reflects operational urgency or ongoing adoption issues with the old Gemini CLI configuration.
## Bugs & Stability
- **No critical bugs, crashes, or regressions reported today** per the issue counts and data overview. However, the same class of issue—misconfigured or retired model defaults—is the focus of the active PR, indicating it is an operational stability concern rather than a reported bug. No severity ranking is required given zero reported incidents.
## Feature Requests & Roadmap Signals
- **Gemini provider model alignment** is the primary signal. The active PR signals that developers need proactive configuration of default models to avoid stale, shut-down provider offerings. Predictions suggest this work may resolve into updated default model selection or configuration guidance for the Gemini CLI in upcoming versions.
- No explicit feature requests or roadmap items are indicated in the provided data.
## User Feedback Summary
- **Primary pain point**: Users experience dependency on non-working or retired Gemini models due to outdated defaults in the onboarding/fallback configuration. The feedback pattern appears centered on provider compatibility, model availability, and reliability rather than feature requests.
- **Use case**: Users likely rely on default onboarding and fallback paths for Gemini CLI, and need the project to align defaults with the currently supported replacement model (`gemini-3.6-flash`).
- **Satisfaction/Dis satisfaction**: No direct feedback counts are provided, but the ongoing PR indicates a legitimate but currently unresolved operational friction point that may reflect user-reported inconvenience from stale model defaults.
## Backlog Watch
- **PR #1108 (OPEN)** is the clear backlog item requiring maintainer attention: it is an active, not yet merged fix for a critical compatibility issue involving retired Gemini CLI model defaults. If unresolved, it may delay stabilization of the Gemini integration and should be monitored for resolution.
- No other long-unanswered Issues or PRs are identified in the provided data.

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
**Date:** 2026-12-25
**Project:** zeroclaw-labs/zeroclaw
**Status:** Active Development

### 1. Today's Overview
The ZeroClaw project is currently in a high-activity state, driven by the preparation for the upcoming v0.9.2 release. With 50 pull requests updated in the last 24 hours and 18 issues closed, the development velocity is robust. The team is actively addressing critical security bugs, refining the runtime architecture, and preparing for the migration to version 0.9.2. Despite a lack of new releases today, the volume of work indicates a strong push toward stabilizing the next major milestone.

### 2. Releases
**None** (New releases: 0)

### 3. Project Progress
Today saw significant progress on the path to **v0.9.2**, specifically regarding model switching and web search capabilities.
*   **Feature Implementation:** A feature request to allow switching agent models dynamically within a session (v0.9.2) is moving forward via PR #13258. Additionally, the integration of **Exa** as a web search provider (PR #13608, #13558) is in progress.
*   **Runtime & Gateway Fixes:** Multiple PRs focused on fixing the gateway's fallback mechanisms and handling Anthropic API errors (PR #12478, #13625) are being refined to improve reliability.
*   **Security & Tooling:** Several critical bug fixes were merged or updated, including sanitizing untrusted intents (PR #13613) and fixing command-line tool arguments for Git and HTTP requests (PR #13680, #13679).

### 4. Community Hot Topics
The community is currently focused on runtime architecture and web interface improvements:
*   **Runtime Split:** Issue #12697 is the most discussed topic, coordinating the massive effort to split the monolithic `zeroclaw-runtime` crate into smaller, manageable modules. This is a foundational architectural change.
*   **Web Interface UX:** Users are actively requesting and reviewing features for the dashboard, specifically the "Jump to Latest" button (PR #13303) and fixing relative link navigation (PR #13322).
*   **Search Provider:** The addition of Exa as a search provider (PR #13608) is generating discussion as it addresses a gap in the current 17-provider list.

### 5. Bugs & Stability
Several high-severity bugs were addressed or are being resolved today:
*   **Critical (S0):** Issue #13620 identified a data loss scenario in channel transcript rewriting where concurrent writes could overwrite rows. PR #13613 includes a fix for sanitizing untrusted intents to prevent injection attacks.
*   **Security (S0/S1):** Issue #12302 and #9872 address security risks in cross-profile delegation and bounded delegate targets, which were fixed in PR #10391. Additionally, a macOS Seatbelt profile escaping issue (Issue #12137) was resolved.
*   **Channel Issues:** Issues #12279 and #11764 regarding WhatsApp Web and Email channel startup behavior have been closed after fixes were implemented.

### 6. Feature Requests & Roadmap Signals
*   **Model Switching:** The roadmap for v0.9.2 includes dynamic model switching within a session (Issue #13258), allowing agents to change models mid-conversation without restarting the daemon.
*   **Search Expansion:** The addition of Exa as a search provider (PR #13608) is a clear signal that the project is expanding its agent capabilities to support more specialized search APIs.
*   **Architecture Refactoring:** The split of `zeroclaw-runtime` into smaller crates (Issue #12697) suggests a move towards better modularity and dependency management, likely to improve compilation times and code maintainability.

### 7. User Feedback Summary
*   **User Satisfaction:** The high volume of merged PRs indicates a responsive development team. Users are particularly appreciative of the UI fixes, such as the jump-to-latest button and relative file link navigation.
*   **Pain Points:** Users are flagging strict binary size constraints (Issue #11580) and complex channel startup behaviors (WhatsApp/Email) as friction points. The complexity of the bounded delegation feature (Issue #9872) also suggests a steep learning curve for security configurations.

### 8. Backlog Watch
*   **Runtime Refactoring:** Issue #12697 is a long-running epic requiring significant architectural work. While active, it requires constant coordination to ensure the split doesn't break existing functionality.
*   **Release Size Gate:** Issue #11580 remains open with high priority. The project is under a strict 64 MiB binary size limit for Linux releases, and the team must decide whether to raise this limit to accommodate new features.
*   **Security Review Follow-ups:** Several high-risk, long-running issues and PRs related to security policies and sandboxing (e.g., Issues #12302, #12137) are currently in "needs-maintainer-review" or "in-progress" status, indicating they are critical but require careful handling.

</details>

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*