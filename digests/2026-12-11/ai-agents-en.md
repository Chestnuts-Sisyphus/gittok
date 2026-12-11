# OpenClaw Ecosystem Digest 2026-12-11

> Issues: 500 | PRs: 500 | Projects covered: 13 | Generated: 2026-12-11 09:55 UTC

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

# NanoBot Project Digest: 2026-12-11
## Today's Overview
NanoBot is in a high-volume activity phase as of 2026-12-11, with **51 new issues** arriving (2 open, 49 closed) and **231 PRs** tracking updates (10 open, 221 merged/closed). The repository shows significant engineering activity focused on API stability, agent loop optimization, WebUI improvements, and multi-agent infrastructure. Activity is driven by active fix PRs addressing concurrency, session locks, memory consolidation, and provider-specific failure handling. No new releases were published, indicating the project is advancing through code rather than releases.
## Releases
No new releases were released as of 2026-12-11 (confirmed by the data: "Latest Releases: None").
## Project Progress
- **Merged/Closed PRs Today:** 221 PRs were merged/closed, and 231 PRs were updated in the last 24 hours with 10 currently open.
- **Key Fixes/Enhancements Cancelled Today:**
  - **fix(api): release session locks after requests finish** (#6463) — Resolves unbounded lock retention in OpenAI-compatible APIs.
  - **fix(api): release completed session locks** (#6439) — Fixes session registry size growth from incomplete locks.
  - **fix(agent): recheck idle eligibility after the session-lock wait** (#6424) — Prevents queued archives from summarizing running sessions.
  - **fix(agent): keep idle scans away from in-flight direct turns** (#6405) — Fixes idle-scan false positives during direct turns.
  - **fix(agent): budget oversized tool-result delta after compaction** (#6404) — Prevents large `read_file` rounds from aborting turns.
- **WebUI / Multi-Purpose:** PRs include single-object attachment handoff/seal/recall (#7145), directory row alignment fixes (#7146), and configurable local extension surface (#6032).
- **MCP / Provider:** MCP Apps hosting opt-in support (#6363) and structured decision client (#5825).
## Community Hot Topics
1. **Token consumption and model efficiency** — Issue #5266 (Log token consumption, 16 comments, updated today) highlights excessive token burn and request tracing, indicating a major demand for observability.
2. **Sub-agent visibility and execution tracing** — Issue #1955 (11 comments, updated today) requests visibility of sub-agent execution processes, a key need for transparency in multi-agent workflows.
3. **Matrix channel support issues** — Issue #1300 (10 comments) and #2641 (4 comments) document Matrix E2EE support gaps and verification requests, showing ongoing channel-side compatibility work.
4. **Ollama/local model instability** — Issues #2293 (7 comments) and #2829 (3 comments) cover silent model failures with Ollama and tool-calling formatting breakage, pointing to reliability concerns for local provider deployments.
## Bugs & Stability
- **Session lock exhaustion / concurrency issues:** Several API-level fix PRs (#6463, #6439, #6424, #6405, #6404) address session-lock and idle-scan problems, indicating a persistent concurrency bottleneck in request handling.
- **Agent workflow bugs:** Issues #1459 (codex-5.3-codex laziness), #2829 (Ollama tool calling broken), #2061 (file copy fails in workspace), #5674 (NVIDIA NIM timeout stalling agents) represent recurring agent-level failures.
- **WebUI-specific bugs:** #6718 (WebUI title generation fails with Kimi K3.1 Pro, 96-token budget exhaustion), #7121 (overlapping file browser row highlights), #5771 (session list requires two taps on mobile) show UI/performance friction.
- **Security concerns:** #4796 (restrict_to_workspace defaults to False, full filesystem exposure) and #4782 (no API rate limiting) are active security/access-control issues warranting maintainer attention.
## Feature Requests & Roadmap Signals
- **Voice/text-to-speech output:** Issue #4010 requests native voice output support (agent replies are currently text-only), signaling a clear roadmap direction for multimodal output.
- **Token observability & cost tracking:** Requests to log token consumption and identify producing calls (#5266) align with a growing need for cost visibility and performance tuning.
- **Simplified subagent configuration:** Issue #2599 requests official examples/usage for subagent configuration, suggesting a need for documented agent-tooling infrastructure.
- **Desktop shell for WebUI:** Issue #7125 proposes an open-source desktop shell for the WebUI, indicating a planned standalone productivity tool.
- **Multi-turn skill content support:** Issue #3846 proposes enhancing skill handling in multi-turn conversations, addressing context retention for persistent skills.

## User Feedback Summary
- **Primary pain point:** Excessive token consumption causing unmanageable overhead, with users seeking traceability and cost visibility (#5266).
- **Workflow transparency needs:** Users want direct access to sub-agent execution processes (including tool calls) to understand multi-agent workflows (#1955).
- **Deployment reliability:** Users report silent model failures with local Ollama/Qwen models, requiring config fixes and tooling improvements (#2293, #1407, #2829).
- **UI interaction friction:** Mobile-specific issues (two-tap session opening, overlapping highlights) and provider-specific bug reports highlight usability and stability challenges.
- **General dissatisfaction:** Several issues indicate friction with file operations, WebUI performance, and provider-specific failure handling, pointing to broad areas for polish and reliability.

## Backlog Watch
1. **API rate limiting and resource management:** #4782 (no rate limiting on `/v1/chat/completions`) and #4796 (default filesystem exposure) are security-critical and require immediate maintainer attention.
2. **Sub-agent config documentation:** #2599 (official subagent config examples) has been open since March 2026 with no recent resolution signal.
3. **Session-lock and idle-scan bugs:** The cluster of fix PRs (#6404–#6463) represents stale concurrency issues likely still open, needing continued maintenance to prevent regressions.
4. **Voice output and observability:** #4010 (voice/TTS support) and #5266 (token observability) are feature requests with clear roadmap potential but no progress indicators in the current data.
5. **Local model reliability:** A wave of Ollama/Qwen/VLLM issue reports (#2293, #2829, #1407, #1068) suggests ongoing work on local provider integration reliability.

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

### **NullClaw Project Digest**  
**Date:** 2026-12-11  

---

#### **1. Today's Overview**  
NullClaw saw minimal activity today, with only one open issue reported regarding a cron delivery bug. No new releases or pull requests were merged or closed. The project remains stable but has no recent development momentum.  

---

#### **2. Releases**  
**None.** No new versions were released in the last 24 hours.  

---

#### **3. Project Progress**  
- **PRs:** 0 merged/closed today.  
- **Features:** No advancements or fixes were implemented.  

---

#### **4. Community Hot Topics**  
**#1097 — Cron delivery ignores `delivery_thread_id`**  
- **Link:** [nullclaw/nullclaw#1097](https://github.com/nullclaw/nullclaw/issues/1097)  
- **Status:** Open, 0 comments, 0 reactions.  
- **Analysis:** Users report that cron jobs targeting specific Telegram forum topics fail to land there, instead routing to the General topic. This is a silent failure, as the cron run reports `ok`.  

---

#### **5. Bugs & Stability**  
**#1097 — Cron topic misrouting**  
- **Severity:** Medium (affects scheduled message delivery reliability).  
- **Impact:** Messages may be delivered to the wrong Telegram topic, disrupting scheduled announcements or alerts.  
- **Fix Status:** No fix PRs exist yet.  

---

#### **6. Feature Requests & Roadmap Signals**  
**None.** No new feature requests were submitted today.  

---

#### **7. User Feedback Summary**  
- **Pain Points:** Users rely on cron jobs for scheduled Telegram forum messaging, but the current misrouting behavior undermines reliability.  
- **Satisfaction:** No negative feedback was reported today.  

---

#### **8. Backlog Watch**  
**#1097** (if unresolved for >7 days, this could become a priority).  
- **Link:** [nullclaw/nullclaw#1097](https://github.com/nullclaw/nullclaw/issues/1097)  

---  
**Project Health:** Stable but stagnant. Maintainers should prioritize addressing the cron topic routing issue.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

**IronClaw Project Digest**
**Date:** 2026-12-11
**Repository:** nearai/ironclaw

### 1. Today's Overview
The IronClaw project experienced low but active engagement on 2026-12-11, characterized by a single open pull request addressing model configuration and one active issue regarding resource management. The project maintains a steady pace of development with no new releases, indicating a focus on refinement and stability rather than major version rollouts. Overall project health remains positive, with activity concentrated on specific feature integrations and troubleshooting resource utilization.

### 2. Releases
**None**
*No new versions were released in the last 24 hours.*

### 3. Project Progress
**Merged/Closed PRs:** 0
**Open PRs:** 1
*   **PR #8178:** A pull request was opened to enable **MiniMax model discovery** in the application settings. This feature allows users to dynamically fetch and select models from the MiniMax provider, which serves an OpenAI-compatible list, enhancing the flexibility of the LLM integration.

### 4. Community Hot Topics
*   **Issue #4030: Discord Channel Response Failure**
    *   **Status:** Open
    *   **Details:** Users report that the Discord WASM channel stops responding while IronClaw remains active, specifically when Tokio workers are pinned at 100% CPU usage. This indicates a potential deadlock or resource starvation scenario affecting the real-time communication channel.
    *   **Link:** [nearai/ironclaw Issue #4030](https://github.com/nearai/ironclaw/issues/4030)

*   **PR #8178: MiniMax Model Discovery**
    *   **Status:** Open
    *   **Details:** Focuses on enabling the "Fetch models" functionality for the MiniMax provider, suggesting an improvement to the settings UI and backend compatibility.
    *   **Link:** [nearai/ironclaw PR #8178](https://github.com/nearai/ironclaw/pull/8178)

### 5. Bugs & Stability
*   **High Severity:** **Discord Channel Hang (Issue #4030)**
    *   **Description:** The Discord integration fails to reply to messages when system resources (CPU) are saturated by Tokio workers. This disrupts the agent's ability to communicate via Discord.
    *   **Analysis:** This suggests a synchronization issue where the Discord worker thread may be blocking or starving due to high concurrency in the Tokio runtime.
    *   **Fix Status:** No fix PR exists yet.

### 6. Feature Requests & Roadmap Signals
*   **MiniMax Integration:** The community is actively pushing for better support for third-party providers like MiniMax. The implementation of model discovery in PR #8178 signals a roadmap direction to support diverse, OpenAI-compatible providers more natively.
*   **Resource Management:** The Discord hang issue implies a roadmap need for better priority handling or worker isolation within the Tokio runtime to prevent communication channels from being blocked by heavy computational tasks.

### 7. User Feedback Summary
*   **Pain Point:** Users running IronClaw as a systemd service are experiencing stability issues where the Discord channel becomes unresponsive under load.
*   **Satisfaction:** Mixed; while the MiniMax integration is a positive step toward provider diversity, the stability of real-time channels during high CPU load remains a significant concern for users relying on these tools.

### 8. Backlog Watch
*   **Issue #4030:** This is the only active issue in the backlog. It requires immediate attention to ensure the Discord agent remains responsive during high-load scenarios. The maintainer should investigate the Tokio worker blocking behavior.

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

**LobsterAI Project Digest**
**Date:** 2026-12-11

### 1. Today's Overview
LobsterAI demonstrates active maintenance with 17 updates across Issues and Pull Requests in the last 24 hours. The project is in a stabilization phase, focusing heavily on resolving memory leaks, connection stability, and UI workflow bugs. While no new releases were generated today, the volume of merged PRs suggests the team is consolidating fixes into upcoming versions to address critical stability concerns raised by users.

### 2. Releases
*   **No new releases found.**

### 3. Project Progress
*   **Merged PRs:** 11 PRs were merged or closed today, primarily focusing on **remote sync optimization**, **memory management**, and **runtime stability**.
*   **Key Fixes:**
    *   **Remote Sync & Performance:** PR #3373 optimized admission performance and eliminated expensive full-table scans in SQLite stores. PR #3377 optimized hot paths for remote sync.
    *   **Runtime Stability:** PR #3370 specifically addressed Issue #3358, implementing logic to recover unbound reconciling runs and replay stalled turns during transient disconnects.
    *   **Task Management:** PRs #3368 and #3360 fixed bugs in scheduled tasks where editing could inadvertently broaden Cron schedules or drop timezones.
    *   **MCP & Skills:** PR #3372 fixed a bug where pasted URLs included closing backticks. PR #3365 corrected a path resolution logic error in skill detection.

### 4. Community Hot Topics
*   **Critical Bug: Session Lock/Stuck Recovery (#3358)**
    *   *Status:* Open
    *   *Analysis:* Users report that sessions can become permanently locked in a "pending recovery" state after a runtime error, preventing all subsequent message submissions. This is a high-severity workflow blocker.
    *   *Link:* [netease-youdao/LobsterAI Issue #3358](https://github.com/netease-youdao/LobsterAI/issues/3358)
*   **Feature Request: Agent Customization (#3371)**
    *   *Status:* Open
    *   *Analysis:* Users are requesting the ability to upload custom avatars for Agents, moving beyond the limited set of built-in SVG icons.
    *   *Link:* [netease-youdao/LobsterAI Issue #3371](https://github.com/netease-youdao/LobsterAI/issues/3371)

### 5. Bugs & Stability
*   **Memory Leak & Connection Instability (#3364):** Users reported a critical memory spike where the main process grew from ~238MB to nearly 8GB in 10 minutes, accompanied by repeated `closeCode=1006` disconnections from the DSH mux. **Fix PR #3370** was merged today to address the recovery logic for stuck turns.
*   **File Dialog Path Issue (#3375):** The "Add File" dialog defaults to the system Downloads folder instead of the current workspace directory, causing poor UX for project-based workflows.
*   **MCP URL Parsing Bug (#3372):** Pasted MCP URLs wrapped in Markdown code delimiters are incorrectly parsed, including the closing backtick in the URL string.

### 6. Feature Requests & Roadmap Signals
*   **Agent Identity:** The request for **custom Agent avatars** (upload image + color) suggests a push for better visual distinction in multi-agent interfaces. This is likely a candidate for the next UI-focused release.
*   **Workflow Efficiency:** The file dialog issue (#3375) highlights a need for better context awareness in file handling.

### 7. User Feedback Summary
*   **Pain Point:** Users are experiencing severe friction when sessions fail. The combination of "pending recovery" lockups and sudden turn interruptions creates a "doom loop" where a single error can make a session unusable until the app is restarted.
*   **Pain Point:** Workflow efficiency is impacted by the file picker defaulting to Downloads, forcing manual navigation to project directories.
*   **Feedback Tone:** Frustrated regarding stability (memory/crashes) but constructive regarding feature requests (avatars).

### 8. Backlog Watch
*   **Issue #3364 (Memory Leak):** While a fix was merged, the root cause analysis regarding `dsh mux` disconnections needs verification in production to ensure the 8GB spike does not recur.
*   **Issue #3358 (Session Lock):** This is the most critical open issue affecting user trust. Although PR #3370 addressed recovery, the underlying "reconciling" state logic needs monitoring to prevent future lockups.

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

### **Moltis Project Digest**
**Date:** 2026-12-11
**Source:** GitHub Repository (moltis-org/moltis)

---

### 1. Today's Overview
The Moltis project is currently experiencing a high volume of development activity, with **8 Pull Requests** updated in the last 24 hours and **2 active issues**. The focus of the recent work is primarily on **desktop application parity**, **UI stability** (specifically regarding ad-blocker compatibility), and **integration enhancements** for Discord and Web Search tools. The project appears to be in a robust state of active maintenance, with a high ratio of feature implementation to bug fixing.

### 2. Releases
**No new releases** were published in the last 24 hours.

### 3. Project Progress
*   **PRs Updated:** 8 (7 Open, 1 Closed)
*   **Closed PRs:** 1
    *   **Security:** `PR #1353` was merged to resolve open CodeQL security scanning alerts. This addresses vulnerabilities in path handling, DOM rendering, and webhook payload deserialization.

### 4. Community Hot Topics
The most significant technical advancement is the **Desktop App Parity** initiative.
*   **[PR #1344](https://github.com/moltis-org/moltis/pull/1344)**: "feat(desktop): rebuild desktop app on Moonframe with full web UI parity"
    *   *Analysis:* This is a major architectural update. Rebuilding the desktop app on Moonframe (Rust + GPU-accelerated UI) suggests a move towards better performance and visual fidelity. The ability to manage a local daemon and bundle everything in a single codebase implies a simplification of the deployment workflow.

### 5. Bugs & Stability
*   **Ad-Blocker Compatibility (High Severity):**
    *   **[Issue #1362](https://github.com/moltis-org/moltis/issues/1362)**: Users report the Web UI gets stuck on "disconnected" because ad-blockers block the `branding.js` script chunk.
    *   **[PR #1364](https://github.com/moltis-org/moltis/pull/1364)** (Author: kodespire): This PR directly addresses the root cause by avoiding ad-blocker-sensitive chunk names and improving script boot failure handling. This fix is critical for user retention, as ad-blockers are ubiquitous.

### 6. Feature Requests & Roadmap Signals
*   **Discord Integration:**
    *   **[PR #1330](https://github.com/moltis-org/moltis/pull/1330)**: Ingestion of inbound document attachments (PDFs, Office files, archives) in Discord. Previously, only voice notes and images were handled; this extends multimodal capabilities.
    *   **[PR #1359](https://github.com/moltis-org/moltis/pull/1359)**: "Stream mode" for Discord to send only the final reply. This addresses the UX problem where intermediate "thinking" text appears in the chat before the answer, which can be noisy.
*   **Web Search Tool:**
    *   **[PR #1358](https://github.com/moltis-org/moltis/pull/1358)**: Adds an optional Context web search provider. This diversifies the search capabilities beyond the default Brave search.

### 7. User Feedback Summary
*   **UI Usability:** There is clear friction regarding the Web UI's robustness against browser extensions. Users with ad-blockers cannot access the interface, indicating a need for more resilient client-side script loading.
*   **Chat UX:** Discord users are experiencing "noisy" conversations due to streaming intermediate text. The request for a "stream_mode" indicates a demand for cleaner, final-only message delivery.

### 8. Backlog Watch
*   **Feature Request:** **[Issue #1363](https://github.com/moltis-org/moltis/issues/1363)**: "Browse public MCP servers from Settings." This is a new feature request likely related to the growing ecosystem of Model Context Protocol (MCP) servers. It is currently open with no comments, suggesting it may need community validation or initial design work.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

**ZeptoClaw – Project Digest (2026‑12‑11)**  

---

### 1. Today’s Overview
- ZeptoClaw saw **minimal activity** in the last 24 hours: one newly opened issue and no pull‑request updates or releases.  
- The repository remains **quiet**, indicating either a period of stability or a lull in maintainer‑driven development.  
- The sole activity is a **feature‑request** that proposes adding a new AI/ML provider (aimlapi.com) and a corresponding `web_search` backend, hinting at user interest in broader model integration.

---

### 2. Releases
*No new releases were published in the last 24 hours.*

---

### 3. Project Progress
- **Merged / Closed PRs:** 0  
  No code changes were landed today, so no new features, bug fixes, or refactors were introduced.

---

### 4. Community Hot Topics  
| # | Title | Type | Author | Created / Updated | Comments / 👍 | Link |
|---|-------|------|--------|-------------------|----------------|------|
| **729** | *Add AI/ML API as a provider and a web_search backend* | Feature request | Lookoff‑AIMLAPI | 2026‑12‑10 / 2026‑12‑10 | 0 / 0 | https://github.com/qhkm/zeptoclaw/issues/729 |

**Analysis**  
- The issue proposes a **named provider** for the “AI/ML API” (aimlapi.com) that aggregates >10 k models and tools, plus a `web_search` backend for research‑oriented queries.  
- The request reflects a **strategic need**: ZeptoClaw users want a plug‑and‑play gateway to large model marketplaces without writing custom adapters.  
- No community discussion has started yet (zero comments), so the maintainer’s response will be critical to gauge interest and prioritize implementation.

---

### 5. Bugs & Stability  
- **No bug reports, crashes, or regressions** were logged today.  
- Consequently, there are no associated fix PRs to track.

---

### 6. Feature Requests & Roadmap Signals  
| Request | Summary | Potential Roadmap Impact |
|---------|---------|--------------------------|
| **#729 – AI/ML API provider & web_search backend** | Integrate aimlapi.com as a first‑class provider and expose a `web_search` backend for automated research. | If accepted, this could become a **major feature** in the next minor release, expanding ZeptoClaw’s provider ecosystem and appealing to users who need multi‑model access and web‑retrieval capabilities. |

Given the size of aimlapi’s user base (400 k+), the maintainer may treat this request as **high‑priority** for the upcoming release cycle, especially if other contributors show interest.

---

### 7. User Feedback Summary  
- **Pain Point:** Users (or prospective users) lack a **standardized integration** for large AI model aggregators, forcing them to implement custom wrappers.  
- **Desired Use‑Case:** A seamless “one‑API‑to‑many‑models” approach for chat, code generation, and web‑research tasks within ZeptoClaw’s workflow.  
- **Sentiment:** The issue is freshly opened with no reactions yet, indicating **neutral to tentative** community sentiment pending maintainer feedback.

---

### 8. Backlog Watch  
- **Current backlog visibility:** The provided snapshot contains only the new issue; older open issues or PRs are not listed, implying either an empty backlog or that existing items are older than the 24‑hour window.  
- **Recommendation:** Review the full issue and PR list on GitHub to identify any **stale, high‑priority items** (e.g., long‑standing feature requests, security tickets) that may need maintainer attention before the next development sprint.  

*Link to full issue tracker:* https://github.com/qhkm/zeptoclaw/issues  

---

**Overall Health Assessment:**  
ZeptoClaw is in a **quiet state** with no releases or code changes today. The only signal of future activity is a **single, potentially high‑impact feature request** that could broaden the project's utility. Monitoring maintainer response to Issue #729 will be key to understanding the upcoming development direction.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

⚠️ Summary generation failed.

</details>

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*