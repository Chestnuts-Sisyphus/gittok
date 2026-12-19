# OpenClaw Ecosystem Digest 2026-12-20

> Issues: 394 | PRs: 500 | Projects covered: 13 | Generated: 2026-12-19 22:39 UTC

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

# Hermes Agent Project Digest — December 20, 2026

## 1. Today's Overview
The Hermes Agent repository experienced high activity over the past 24 hours, driven by parallel triage on desktop redesign regressions, session compaction mechanics, and expansion of the plugin catalog. A total of 50 issues and 50 pull requests were updated, alongside the release of canary build `canary.20261219T064340Z-v1.0.7`. Project health remains strong with rapid pull request turnaround on critical bug fixes, though maintainers continue to grapple with state-management edge cases across SQLite WAL configurations, cross-profile gateway routes, and desktop client state synchronization.

---

## 2. Releases
### Canary Release: `canary.20261219T064340Z-v1.0.7`
- **Release Date:** December 19, 2026
- **Details:** Packs pre-release updates for the Hermes Desktop interface, fixing immediate startup configurations and incorporating recent desktop window shell adjustments. 
- **Migration Notes:** No manual breaking changes required, but users running custom local gateways should ensure companion clients match the canary payload version to prevent protocol header mismatches.

---

## 3. Project Progress
Recent PR activity highlights notable improvements in plug-ins, UI polish, and bot session management:
- **Plugin Catalog Expansions:** Community and core integrations were updated, including new entries like `po-translations` ([PR #173372](https://github.com/NousResearch/hermes-agent/pull/173372)), updates to the `Librarian` provider to v2.0.0 ([PR #173143](https://github.com/NousResearch/hermes-agent/pull/173143)), and updates to Giljo HQ and Meeting.ai ([PR #173373](https://github.com/NousResearch/hermes-agent/pull/173373)).
- **Bot Chat Routing Fixes:** Addressed an issue where reset-induced Bot Chat splits caused downstream delivery rejections ([PR #173290](https://github.com/NousResearch/hermes-agent/pull/173290)), ensuring messages seamlessly route to the active session.
- **Environment & Storage Patches:** Fixed SQLite WAL configuration parameters on gVisor/9p mounts ([PR #173374](https://github.com/NousResearch/hermes-agent/pull/173374)) and ensured Webapp tab titles cleanly reflect individual chat titles instead of duplicating the application name ([PR #173370](https://github.com/NousResearch/hermes-agent/pull/173370)).

---

## 4. Community Hot Topics
The most active and discussed items reflect deep architectural pain points:
- **[Issue #163051](https://github.com/NousResearch/hermes-agent/issues/163051) [Tracker: Desktop redesign — bugs, UX problems and regressions]**: Generating 21 comments, this tracker catalogs regressions introduced since the new desktop shell became default, underscoring user friction with UI overhauls.
- **[Issue #148341](https://github.com/NousResearch/hermes-agent/issues/148341) [[Feature]: Mobile app has no i18n]**: Gathering 18 comments, users are actively requesting parity with the desktop/web dashboard's 17-language support for iOS TestFlight and Android mobile builds.
- **[Issue #155151](https://github.com/NousResearch/hermes-agent/issues/155151) [Compaction duplicates transcript rows]**: A critical discussion regarding state transcripts duplicating `message_uid` timestamps during compaction, bloating local SQLite WAL files.

---

## 5. Bugs & Stability
Severity-ranked stability issues reported or patched today:
1. **P2 - [Issue #172230](https://github.com/NousResearch/hermes-agent/issues/172230) / [PR #171916](https://github.com/NousResearch/hermes-agent/pull/171916)**: Long user messages causing ~3-minute hangs awaiting initial tokens, occasionally dropping payloads due to local storage or pending submission bottlenecks.
2. **P2 - [Issue #173345](https://github.com/NousResearch/hermes-agent/issues/173345) / [PR #173346](https://github.com/NousResearch/hermes-agent/pull/173346)**: Container path resolution for managed file downloads (`/api/files/download`) executing within the gateway's own profile scope rather than the session-owning profile. A fix PR is currently under review.
3. **P2 - [Issue #172606](https://github.com/NousResearch/hermes-agent/issues/172606)**: Mobile webapp double-submitting outgoing messages after short pauses, leading to duplicate assistant processing turns.

---

## 6. Feature Requests & Roadmap Signals
- **Configurable Send Behavior & Grace Window:** ([PR #132852](https://github.com/NousResearch/hermes-agent/pull/132852)) Tracks user demand for safer text composition settings, allowing cancellation windows to prevent accidental 'Enter' submissions.
- **Spoken-Reply Length Caps:** ([Issue #169352](https://github.com/NousResearch/hermes-agent/issues/169352)) Users want customizable caps for live voice replies beyond the hardcoded 60-word limit to better support open-ended reasoning tasks.
- **Predicted Next-Version Features:** Expect near-term inclusion of expanded i18n support for mobile wrappers and refined multi-profile gateway socket isolation.

---

## 7. User Feedback Summary
- **Pain Points:** Users interacting with multi-profile setups via the desktop application report intermittent permission denials (`admission_conflict` and `subscription` errors) following gateway reboots. Mobile users note tracking inaccuracies where completed sessions remain marked as active with infinite timers.
- **Satisfaction:** High praise continues for the flexibility of Hermes plugins and the rapid integration of community tools, though reliability expectations on local SQLite store synchronization remain stringent.

---

## 8. Backlog Watch
- **[Issue #111389](https://github.com/NousResearch/hermes-agent/issues/111389) [[Wave] state.db / WAL reliability]**: An open wave tracking state database concurrency and WAL integrity shared across gateway, CLI, cron, and Desktop instances. 
- **[Issue #18465](https://github.com/NousResearch/hermes-agent/issues/18465) [TUI exit summary inconsistency]**: Long-standing bug where pressing Ctrl-C inconsistently prints session resume paths due to session key resolution failures.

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

# NullClaw Project Digest: 2026-12-20
## Today's Overview
NullClaw is maintaining a low-active status as of 2026-12-20, with only 2 open issues and no new releases or pull requests submitted in the past 24 hours. The project is currently focused on addressing user-reported functional issues, with both issues tracked but not yet resolved, indicating moderate dependency on ongoing maintainer attention. Activity levels are significantly limited, suggesting the team is likely engaged in refinement or corrective work rather than feature expansion. Overall, the project shows stable core operation with a clear need for targeted issue resolution.
## Releases
No new releases were launched or updated in the past 24 hours, and there are no release notes, breaking changes, or migration guides available. The project is therefore currently at a release-less state, relying on ongoing issue tracking and maintenance rather than version progress.
## Project Progress
- **Merged/closed PRs today:** 0 (no pull requests were opened, closed, or merged in the 24-hour window).
- **Feature advancement/fixes:** No features were advanced or fixed today based on the provided data. The update log reflects two open issues (#1105 and #1104), which indicate active bug or feature refinement rather than completed progress.
## Community Hot Topics
- **Issue #1105** ([OPEN](https://github.com/nullclaw/nullclaw/issues/1105)): The Excel formula issue where the formula starts using the previous result when filled to the right. **Author:** YaoAnthony, Created/Updated: 2026-12-19. This highlights a functional limitation in formula behavior across a grid, requiring adjustment to reference `$A2` to fix the fill-direction behavior.
- **Issue #1104** ([OPEN](https://github.com/nullclaw/nullclaw/issues/1104)): The festival caption target verification issue where a public caption and internal note disagree on a festival target. **Author:** YaoAnthony, Created/Updated: 2026-12-19. This points to a discrepancy between public messaging and internal verification for festival targets, likely requiring a reconciliation and correction process.
Both hot topics are actively tracked by the same author and remain open, suggesting a focus on resolving user-reported UX and data-completeness problems.
## Bugs & Stability
- **Issues:** Two open bugs/regressions reported in the last 24 hours:
  - **#1105** – Excel formula behavior when filling across/down incorrectly (affected formula reference, likely `A2` vs `$A2`). Severity: Medium (functional).
  - **#1104** – Misalignment between public caption and internal note for festival targets (data verification gap). Severity: Medium (functional/data integrity).
- **Fix PRs:** No bug fixes or PRs are identified in the current data, meaning these issues remain unresolved as of 2026-12-20.
- **Severity ranking:** Both issues are rated Medium due to functional usability and data integrity issues affecting core user workflows.
## Feature Requests & Roadmap Signals
- **Requested use cases:** The user needs a formula capable of filling across and down based on the original date in column A, as well as public caption and internal verification for festival targets.
- **Roadmap signals:** No concrete roadmap entries or feature proposals are visible, but the active issues imply potential future improvements in formula design, cross-grid calculation logic, and transparent target verification for captions. These may be developed in later releases or scheduled maintenance items.
## User Feedback Summary
- **Key pain points:** Users express need for cross-grid formula functionality that correctly references the original date column rather than a relative column (e.g., `A2`), and need for accurate public captions that align with internal verification targets.
- **Use cases:** Users require reliable, fillable Excel formulas for time-based or calendar data and need consistent public-facing information with verified internal status checks for festival targets.
- **Satisfaction/dissatisfaction:** Both users express frustration due to incorrect formula behavior and mismatched public/internal target data, indicating dissatisfaction with current implementation consistency.
## Backlog Watch
- **#1105** – Open Excel formula issue requiring `$A2` reference correction; likely needs a maintainer intervention to resolve before users continue relying on the flawed behavior.
- **#1104** – Open festival caption verification discrepancy requiring reconciliation between public text and internal notes; needs targeted follow-up to ensure data integrity and user confidence.

Both backlog items are authored by the same user and remain unresolved, making them critical for maintaining user trust and functional reliability in the project.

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
**Date:** 2026-12-20  
**Project:** ZeroClaw (github.com/zeroclaw-labs/zeroclaw)

---

## 1. Today's Overview
ZeroClaw is experiencing robust activity with 50 issues and 50 pull requests updated in the last 24 hours, indicating a healthy development pace. The project is currently in a maintenance-heavy phase, addressing critical bugs, security concerns, and architectural refinements across memory backends, shell tools, and channel integrations. The absence of new releases suggests a stabilization period ahead of a major version update, with high-risk fixes in progress for runtime stability and credential security.

## 2. Releases
**No new releases detected in the last 24 hours.** The project is focused on internal stabilization and bug fixing ahead of the upcoming v0.9.1 release, as evidenced by multiple issues and PRs tagged with `release:v0.9.1`.

## 3. Project Progress
*   **Closed Issues:** 34 issues were closed, including a critical fix for the Lucid memory backend (removing legacy dependencies) and a security fix regarding MCP stdio servers inheriting the daemon's environment.
*   **Closed PRs:** 13 PRs were merged, featuring improvements to OpenAI provider compatibility (sending reasoning effort based on turn difficulty) and security policy corrections for PowerShell command parsing.
*   **Active Work:** High-risk, high-priority work is ongoing on SQLite memory backend integrity (preventing silent overwrites) and the native Rust broker parity for SSH task helpers.

## 4. Community Hot Topics
The community is intensely focused on **Security & Identity**, with RFCs (Request for Comments) dominating the top discussions.
*   **#12422 (Open, 27 comments):** RFC for Scoped use of operator-managed outbound credentials. This is the central architectural discussion regarding how agents access services without exposing raw secrets. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12422)
*   **#12373 (Open, 8 comments):** Feature request for a Write-only WebUI credential management system. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12373)
*   **#12690 (Open, 7 comments):** RFC for a Remote Files tool with native host integration and scoped credential grants. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12690)
*   **#5607 (Open, 7 comments):** Feature request for deterministic precondition gates in cron jobs to prevent resource exhaustion or failed tasks. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/5607)

## 5. Bugs & Stability
Several stability-critical bugs are currently marked as `in-progress` or `blocked`:
*   **S1 - Workflow Blocked (Memory):** Issue #11420: SQLite session backend rewrites the `created_at` timestamp on every chat turn, causing message time loss. A fix PR (#13310) has been merged to prevent silent overwrites of superseded memories. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/11420)
*   **S1 - Workflow Blocked (Runtime):** Issue #12143: MCP stdio servers inherit the daemon's full environment, including sensitive provider keys, creating a security leak. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12143)
*   **S2 - Degraded Behavior (Runtime):** Issue #11608: Telegram listener can wedge forever on a blackholed request due to missing HTTP timeouts. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/11608)
*   **S2 - Degraded Behavior (Channel):** Issue #13305: Forgejo Git channel silently drops mentions in PR comments due to a bug in the polling transport. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/13305)

## 6. Feature Requests & Roadmap Signals
*   **Thinking Levels & Evaluation:** The community is pushing for more granular control over model reasoning. PR #13125 and Issue #12054 discuss honoring runtime profile thinking levels for OpenAI, moving away from fixed configurations. [Link](https://github.com/zeroclaw-labs/zeroclaw/pull/13125)
*   **Agent Evaluation:** Issue #7065 requests a dedicated evaluation harness (`zeroclaw eval`) to replay and grade agent behavior deterministically. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/7065)
*   **Cron Architecture:** Issue #10546 proposes extracting the cron scheduler into a dedicated crate to improve modularity and reduce code complexity. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/10546)

## 7. User Feedback Summary
User feedback highlights a growing need for **secure, scoped resource access**. Users are frustrated by the inability to grant agents specific permissions (like file access or remote execution) without exposing the underlying credentials. Additionally, users are reporting degraded behavior in the WebUI and specific channel integrations (Telegram, Lark, Forgejo) where critical features (mentions, bot commands) are failing or dropping data.

## 8. Backlog Watch
*   **Blocked Work:** Issue #12518 regarding the retirement of the Python SSH task helper is currently **blocked**. The maintainer (CastelloBrancoTecnologia) is unable to update the assignee due to GitHub permission restrictions. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/12518)
*   **Long-Standing RFC:** Issue #5607 regarding cron job precondition gates has been in progress since April 2026 but remains active with high risk ratings, suggesting it is a complex architectural undertaking. [Link](https://github.com/zeroclaw-labs/zeroclaw/issues/5607)
*   **Legacy Deprecation:** Issue #9644 regarding the retirement of the Lucid memory backend is closed, but the underlying architectural shift from Lucid to SQLite is actively being enforced in the v0.9.1 roadmap.

</details>

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*