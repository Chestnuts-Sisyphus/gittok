# OpenClaw Ecosystem Digest 2026-12-22

> Issues: 500 | PRs: 500 | Projects covered: 13 | Generated: 2026-12-22 01:55 UTC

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

**NanoBot – Project Digest (2026‑12‑22)**  
*Generated from GitHub activity (issues, pull‑requests, releases) for the last 24 h.*

---

## 1. Today’s Overview
- Development velocity is very high: **106 PRs** were touched (2 still open, 104 merged/closed) while **11 issues** were updated (6 open, 5 closed).  
- No new releases were cut, indicating the team is still iterating on the *main* branch rather than publishing a formal version.  
- Activity centers on UI polish (i18n, WebUI ergonomics), stability fixes for channel integrations (Telegram, WeCom), and a substantial refactor of the agent‑tool lifecycle.  
- The signal is a healthy, community‑driven project with many small, focused contributions and rapid bug turnaround.

---

## 2. Releases
*No new releases were published in the last 24 h.*  
(The project continues to accumulate changes on `main`; a future release will need to bundle the recent UI i18n work, the agent‑patch lifecycle overhaul, and the performance‑tuning PRs.)

---

## 3. Project Progress (Merged / Closed PRs)

| PR # | Title / Scope | Labels | Key Outcome |
|------|---------------|--------|-------------|
| **7501** | `feat(agent): complete atomic apply_patch lifecycle and coalesce parallel subagents` | performance, feature, priority:p2 | Introduces a full **apply_patch** state machine, supports replace/add/delete ops, and merges results from parallel sub‑agents – a core reliability improvement for tool usage. |
| **7500** | `feat(i18n): add Swedish, Latvian and Polish to the WebUI and chat commands` | channel, webui, feature, priority:p2 | Ships **three new locales**, auto‑detects browser language, and updates command‑menu translations. (Closes #7497 & #7390). |
| **7499** | `fix(wecom): stop tool hints and progress messages from spinning after replies` | bug, wecom, fix | Stops endless loading animations in WeCom bubbles; adds proper `finish=True` handling for tool hint streams. |
| **7498** | `fix(telegram): keep streamed replies separate across topics` | bug, telegram, fix, priority:p2 | Guarantees independent buffers per Telegram topic, eliminating lost final messages when topics interleave. |
| **7496** | `fix(webui): align turn‑sync TLA+ models and replay ClientRunLedger states` | bug, webui, fix, test, priority:p2 | Synchronises formal TLA+ specifications with the actual WebUI turn‑sync logic, reducing model‑drift bugs. |
| **7495** | `docs: show the Sunset WebUI demo in the README` | documentation, webui, priority:p2 | Updates README with an interactive demo of the new “Sunset” UI, improving onboarding. |
| **7494** | *Closed* – bug in Telegram interleaved replies (see Issue #7494). |
| **7493** | *Closed* – patch for unconfirmed scheduled sends being marked “unknown”. |
| **7492** | *Closed* – design discussion for a tool‑evidence guard on silent scheduled jobs (no code merged yet). |
| **7491** | `perf(webui): reduce shader, streaming markdown, render and reflow overhead` | regression, webui, performance, priority:p2 | Performance pass that cuts GPU/CPU churn while preserving visual fidelity. |
| **7490** | `fix(agent): limit execution guidance to the requested work` | bug, fix, priority:p2 | Prevents over‑eager tool execution (e.g., re‑running experiments when not asked). |
| **7489** | `fix(agent): restore private messaging between parents and background subtasks` | bug, regression, fix | Re‑establishes private message channel for parent‑subtask communication after recent refactor. |
| **7488** | `fix(webui): prevent clipping in collapsed subagent status labels` | bug, webui, fix | UI polish – corrects label line‑height clipping. |
| **7487** | `fix(webui): reserve video space and reuse cached byte ranges` | bug, webui, fix, performance | Improves video replay handling, avoids layout jumps and redundant network fetches. |
| **7486** | `fix(webui): center the chat composer and stabilize drawer & split transitions` | webui, feature, priority:p2 | Enhances composer positioning and transition stability across devices. |
| **7485** | `fix(webui): distinguish hover targets from selection and keyboard focus` | bug, webui, fix | Improves accessibility & visual feedback for hover/focus states. |
| **7484** | `fix(webui): keep workspace backgrounds visible behind sidebars and calendars` | bug, regression, webui, fix | Restores background textures that were hidden by sidebars. |
| **7483** | *Closed* – added Health Vietnam keyless streamableHttp MCP preset (feature). |
| **7482‑…** *(other merged PRs not listed for brevity)* – mainly small UI tweaks and documentation updates. |

**Take‑away:** The bulk of today’s merged work is *quality‑focused*: UI internationalisation, visual polish, and a critical agent‑tool lifecycle overhaul that should reduce tool‑failure noise in production bots.

---

## 4. Community Hot Topics
| Rank | Item | Comments / 👍 | Core Need |
|------|------|---------------|-----------|
| **1** | **PR #7501** – atomic `apply_patch` lifecycle | *undefined* (high‑visibility PR, many reviewers) | Reliable, deterministic patch application for agents; prevents silent failures when tools return unexpected diffs. |
| **2** | **PR #7500** – Swedish, Latvian, Polish i18n | *undefined* (merged, closed) | Global accessibility – users request native language UI to lower entry barrier. |
| **3** | **Issue #7475** – “Telegram: allow choosing a model preset for auto topic titles” | 2 comments | Efficiency: decouple cheap title generation from heavy chat model; reduces token cost and latency. |
| **4** | **Issue #7432** – “Optional Hindsight memory backend” | 2 comments | Extensibility: community wants pluggable memory stores (SQLite, vector DB) beyond the file‑based default. |
| **5** | **Issue #7389** – “SQLite WAL Kanban board, async full‑MCP worker dispatcher, and WebUI tab” | 1 comment | Workflow orchestration – durable background task graph with visual board; hints at a future “Kanban” feature. |

**Analysis:** The most active discussions revolve around *performance & cost optimisation* (model presets for titles), *extensibility* (alternative memory back‑ends), and *globalisation* (i18n). The large PR on the `apply_patch` lifecycle reflects a deeper architectural need for robust tool integration, which likely will be a cornerstone for upcoming releases.

---

## 5. Bugs & Stability
| Severity | Issue / PR | Summary | Fix Status |
|----------|------------|---------|------------|
| **Critical** | **#7494** – Telegram interleaved replies lose first final message | Lost final message when two topics stream simultaneously. | Fixed in PR #7498 (merged). |
| **High** | **#7470** – WeCom tool progress bubbles never stop loading | Loading animation persists after turn finishes. | Fixed in PR #7499 (merged). |
| **High** | **#7489** – Regression: parent‑subtask private messaging broken | Subtasks cannot send previews or skip reports. | Fixed in PR #7489 (merged). |
| **Medium** | **#7493** – Unconfirmed scheduled sends marked “unknown” (patch available) | Scheduler drops messages on any exception, losing payload. | Patch exists; PR not yet merged (still open). |
| **Medium** | **#7492** – Request for tool‑evidence guard on silent scheduled jobs | No code yet; design discussion only. | Open, awaiting maintainer decision. |
| **Low** | UI clipping & focus bugs (PRs #7488, #7473, #7485, #7484) | Minor visual glitches fixed today. | All fixed. |

**Overall stability:** Most reported regressions were addressed within the same day, demonstrating rapid triage. The only lingering blocker is the scheduled‑send handling (Issue #7493), which could affect reliability of background jobs.

---

## 6. Feature Requests & Roadmap Signals
| Request | Description | Likelihood of inclusion in next release |
|---------|-------------|------------------------------------------|
| **#7475** – Model preset for auto‑topic titles (Telegram) | Add a lightweight summarisation model for generating topic titles, separate from the chat model. | **High** – aligns with the recent `apply_patch` refactor and cost‑saving goals; likely to be scoped for the next minor bump. |
| **#7432** – Optional Hindsight memory backend | Plug‑in a vector‑store‑backed memory (Hindsight) instead of the default file system. | **Medium‑High** – the project already supports pluggable memory; a PR may be opened soon. |
| **#7389** – SQLite WAL Kanban board + async MCP dispatcher + WebUI tab | Persistent task board, worker queue, and UI tab for Kanban‑style management. | **Medium** – ambitious; may be split into incremental milestones (e.g., SQLite WAL first). |
| **#7502** – TinyFish web‑search provider | Add `tinyfish` as a `web_search` provider. | **Medium** – similar to recently merged `mst-python` provider (PR #5234); low implementation effort, likely slated for a future patch release. |
| **#7492** – Tool‑evidence guard for silent scheduled jobs | Opt‑in guard that requires explicit evidence before delivering silent status lines. | **Low‑Medium** – requires schema changes; may be deferred until core scheduler stability is solidified. |

---

## 7. User Feedback Summary
- **Pain points:**  
  1. **Cross‑topic message handling** (Telegram) – users experience lost final messages when bots reply to multiple topics concurrently.  
  2. **Unnecessary token usage** for trivial operations (topic title generation).  
  3. **Language barriers** – non‑English speakers request native UI (Swedish, Latvian, Polish).  
  4. **Scheduler robustness** – “unknown” state wipes payloads, causing silent failures in background jobs.

- **Positive signals:**  
  - Rapid bug fixes (most high‑severity bugs resolved within hours).  
  - Appreciation for UI polish and new language support.  
  - Community interest in modular memory and search back‑ends, indicating a desire to tailor NanoBot to varied deployment environments.

- **Overall satisfaction:** Users appear engaged and generally satisfied with the pace of fixes, but they are eager for more *configurable* and *cost‑effective* defaults (e.g., lightweight models for meta‑tasks).

---

## 8. Backlog Watch (Long‑standing items needing attention)

| Issue / PR | Open Since | Reason for Concern |
|------------|------------|--------------------|
| **#7432** – Optional Hindsight memory backend | 2026‑12‑17 | No implementation yet; a major architectural addition that could broaden adoption. |
| **#7493** – Unconfirmed scheduled sends marked “unknown” | 2026‑12‑21 | Patch available but not merged; may cause data loss in production pipelines. |
| **#7492** – Tool‑evidence guard for silent scheduled jobs | 2026‑12‑21 | Design stage only; requires schema changes and could impact many scheduled‑job users. |
| **#7389** – SQLite WAL Kanban board, async MCP dispatcher, WebUI tab | 2026‑12‑16 | Large feature set; still open with only a brief description. Needs scoping and incremental PRs. |
| **#7475** – Telegram model preset for auto topic titles | 2026‑12‑20 | High‑impact request but still open; could be merged soon given current focus on cost optimisation. |

**Recommendation:** Prioritise merging the scheduled‑send fix (Issue #7493) to solidify background job reliability, and allocate a small sprint to prototype the Hindsight memory plugin (Issue #7432) as it aligns with the project’s pluggable‑architecture vision.

--- 

*End of digest.*  



*All links point to the corresponding GitHub items (e.g., `https://github.com/HKUDS/nanobot/issues/7475`).*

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

# NanoClaw Project Digest: 2026-12-22
## Today's Overview
NanoClaw shows a mixed but stabilizing development environment over the past 24 hours, with significant activity concentrated in bug fixes and image/version refresh workflows. There were **8 new issues opened/updated** and **46 PRs tracked** (11 open, 35 closed/merged), indicating active community participation and ongoing maintenance. The project is largely focused on improving agent-runner reliability, provider interaction stability, and operational safeguards, as evidenced by multiple bug reports and targeted fix PRs. Activity is currently driven by ongoing refactoring (e.g., agent image updates), error handling fixes (add-codex, opencode), and robustness improvements for scheduled tasks and conversation lifecycle handling. No new releases were published, suggesting the development cycle is primarily driven by feature/bug-fix PRs rather than version releases.
## Releases
**No new releases were published** as of 2026-12-22. The only visible release activity is via automated image refresh PRs (#4725, #4722, #4611, #4615, #4622, #4624, #4629, #4631, #4634, #4639), which re-publish hardened agent images for the `v2026.11.0` series, with a focus on improving image stability for production.
## Project Progress
- **PRs merged/closed today (24h window):** 46 total tracked PRs, with 35 merged/closed and 11 open. The top activity includes automated image-refresh PRs (#4725, #4722, #4611, #4615, #4622, #4624, #4629, #4631, #4634, #4639) publishing hardened agent images, and targeted bug-fix PRs (#4724 for `update-nanoclaw` skill rework, #4723 for add-codex process cleanup, #4718 for opencode spawn burst handling, #4159/#4568/#4572/#4289/#4263/#4615 area fixes for agent-runner and health-probe safeguards).
- **Closed and relevant fixes since last 24h:**
  - #4725 — Re-issue hardened agent image `v2026.11.0-20261221T1359` (production image refresh).
  - #4724 — Fix `update-nanoclaw` skill to ask only what `prepare` returns.
  - #4723 — Fix flaky add-codex test by closing a race in old login homes.
  - #4718 — Give OpenCode server 45s to start under a spawn burst to prevent failed turns.
  - #4159, #4568, #4572 — agent-runner fixes addressing message threading, no-answer turns, and idle-container message loss.
  - #4289 — Fix keeping context beside a command pending.
  - #4263 — Stop one slow OneCLI health probe from ending every running session.
## Community Hot Topics
- **Issue #4721 [OPEN] [bug] A stored message beside a scheduled task skipped by its script still starts a turn** — authored by glifocat, updated 2026-12-21. High severity as it directly impacts scheduled-task lifecycle and message handling.
- **Issue #4720 [OPEN] [bug] A message sent while the agent is answering is dropped when that answer ends on a safeguard refusal** — authored by glifocat, updated 2026-12-21. Critical to query responsiveness and safeguard integrity.
- **Issue #4719 [OPEN] [bug] A message delivered late with an old platform timestamp still triggers the idle stop of the container about to answer it** — authored by glifocat, updated 2026-12-21. Identified during review of #4572, potential correctness bug.
- **PR #4725 (agent-images) —** Automated hardening of the `v2026.11.0` image series, directly relevant to operational reliability.
- **PR #4724 (update-nanoclaw skill) —** Improves agent interaction by focusing on `prepare`-returned output, addressing user-visible quality issues.

**Underlying needs:** The community is prioritizing fixability for reliability issues (message lifecycle, scheduled tasks, idle/stop behavior) and operational robustness (image hardening, health-probe safeguards). These themes reflect real production pain points around agent turn management and provider interaction failure handling.

## Bugs & Stability
| Issue | Severity/Status | Nature |
|---|---|---|
| #4721 | Open | Stored message beside scheduled task skipped by script still starts a turn |
| #4720 | Open | Message dropped when answer ends on safeguard refusal |
| #4719 | Open | Late-delivered message with old platform timestamp triggers idle stop |
| #4564 | Closed | Chat turn ending with no answer is silent (no reply, no nudge) |
| #4558 | Closed | Message after 30-min idle limit gets no reply and is marked completed |
| #4530 | Closed | Codex connection drop fails reply despite retries |
| #4528 | Closed | Codex sub-agent finishing ends main agent turn early |

**Assessment:** The reported bugs are predominantly **stability and lifecycle reliability issues**, with several being open and active. Several were already addressed via prior PRs (#4568, #4572, #4166, #4165, #4530, #4289, #4159). No new severe crashes were reported today, but the active open issues indicate ongoing risk areas in message handling, scheduled task execution, and container stop behavior. The fix PRs (e.g., #4724, #4723, #4718, #4263) show the project is actively mitigating these reliability concerns.

## Feature Requests & Roadmap Signals
- **Scheduled task robustness:** Issue #4717 (scheduled task runs lost silently when provider fails before agent answers) signals a need for provider-failure handling and traceability for scheduled tasks.
- **Agent turn reliability:** Issues #4720, #4719, #4558, #4564 point to improvements in turn lifecycle, message delivery, and idle/stop logic—feature work likely to be absorbed into future versions.
- **Agent runner improvements:** #4724 (skill rework) and #4159/#4289 indicate ongoing work on context handling and threaded replies after `/clear`.
- **Operational safeguards:** Health-probe termination (#4263), OpenCode startup tuning (#4718), and image hardening (#4725) suggest targeted roadmap items for stability and performance on constrained hosts.

**Predicted next-phase features:** More targeted fixes for scheduled-task failure recovery, improved message delivery under safeguard refusal, and hardened agent image/startup behaviors—likely reflected in the next version release cycle.

## User Feedback Summary
- **Core pain points:** Users report intermittent message loss, turn-ending silence, and stale platform timestamps causing unexpected idle stops, particularly in chat scenarios with stored messages and scheduled tasks.
- **Use cases:** Chat/agent interaction where messages must be preserved across turn boundaries, scheduled tasks needing reliable execution, and scenario where provider failures or early sub-agent activity can disrupt agent replies.
- **Satisfaction signal:** No explicit positive feedback in the data, but the high density of bug reports and linked fix PRs suggests a receptive and prioritize-driven community, with users actively requesting reliability and operational fixes.

## Backlog Watch
1. **Issue #4721** — Stored message beside a scheduled task skipped by script still starts a turn (Open, updated 2026-12-21). Directly involves cross-system message lifecycle integrity and scheduled task execution; needs maintainer attention to ensure robust handling in production.
2. **Issue #4720** — Message dropped when answer ends on safeguard refusal (Open, updated 2026-12-21). Critical for query responsiveness and safety enforcement; high priority given its open status.
3. **Issue #4719** — Late-delivered message with old platform timestamp triggers idle stop (Open, updated 2026-12-21). Security/behavior correctness issue with potential container-stop impact.
4. **PR #4725** — Automated image refresh for `v2026.11.0` may be a recurring maintenance task; any gaps in image-sync practices should be monitored for continuity.

**Overall project health:** NanoClaw demonstrates active, well-supported maintenance with significant PR activity and a strong focus on reliability fixes. Despite the presence of open stability issues, the fix PRs and issue tracking indicate a proactive response, with no new releases currently in flight—health is healthy and trajectory is directionally positive, with priority on addressing the open message-lifecycle and provider-failure reliability gaps.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

⚠️ Summary generation failed.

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

**Moltis Project Digest**  
**Date:** 2026-12-22  

---

### 1. Today's Overview
Moltis saw moderate activity on 2026-12-22, with 1 open issue and 7 pull requests (4 open, 3 closed). The project remains stable with no new releases, but progress is evident in CI optimization, feature imports, and bug fixes. The focus is on enhancing user experience through UI refinements, localization, and tool integration.  

---

### 2. Releases
**None** – No new versions were released in the last 24 hours.  

---

### 3. Project Progress  
- **Closed PRs:**  
  - **#1422 (ci):** Optimized CI build times by caching Clippy and Test builds, reducing beta packaging latency.  
  - **#1416 (feat):** Enabled memberships and ACP coding agents on iOS and Desktop.  
  - **#1419 (fix):** Resolved attachment preview rendering issues in the composer.  

- **Open PRs:**  
  - **#1418 (feat):** Imported assistant conversations and memory from other platforms (Codex, Claude Code, etc.).  
  - **#1417 (fix):** Isolated runtime tool context from tool call events to prevent data leakage.  
  - **#1358 (feat):** Added optional Context web search provider to the web_search tool.  
  - **#1421 (feat):** Added complete Swedish (sv) localization for the web UI and macOS app.  

---

### 4. Community Hot Topics  
- **#1420 (Issue):** [Feature] Session timeline detail — per-category grouping and collapse for chat activity](https://github.com/moltis-org/moltis/issues/1420)  
  - **Status:** Open, 0 comments, 0 reactions.  
  - **Needs:** Users want better organization of chat activity timelines, with collapsible categories.  
- **#1418 (PR):** [feat(import): bring assistant conversations and optional memory into Moltis](https://github.com/moltis-org/moltis/pull/1418)  
  - **Status:** Open, 0 comments, 0 reactions.  
  - **Needs:** Cross-platform conversation import to centralize assistant data.  

---

### 5. Bugs & Stability  
- **#1410 (Issue):** [fix(agents): isolate runtime tool_context from tool call events](https://github.com/moltis-org/moltis/issues/1410)  
  - **Status:** Open, 0 comments, 0 reactions.  
  - **Severity:** Medium – Potential data leakage in tool calls.  
  - **Fix PR:** #1417 (open) isolates runtime tool context to prevent this.  

---

### 6. Feature Requests & Roadmap Signals  
- **#1420:** Timeline grouping/collapse for chat activity – Likely for a future UI overhaul.  
- **#1358:** Context web search integration – Could expand search capabilities in the next version.  
- **#1418:** Cross-platform conversation import – Aligns with Moltis’ goal of unifying assistant data.  

---

### 7. User Feedback Summary  
- **Pain Points:**  
  - Need for better UI organization (session timeline).  
  - Desire for seamless conversation import from other assistants.  
- **Satisfaction:**  
  - Positive feedback on Swedish localization (100% parity achieved).  
  - Appreciation for CI optimizations reducing build times.  

---

### 8. Backlog Watch  
- **#1410 (Issue):** Tool context isolation – Needs attention to prevent regressions.  
- **#1420 (Issue):** Timeline grouping – Low priority but could improve user experience.  

---

**Project Health:** Stable with active development. Key focus areas are UI refinement, cross-platform compatibility, and tool integration. No critical blockers reported.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

**CoPaw Project Digest**
**Date:** 2026-12-22
**Repository:** agentscope-ai/CoPaw

---

### 1. Today's Overview
The project maintains a high level of activity with 30 issues and 50 PRs updated in the last 24 hours, indicating a vibrant community and active development cycle. The community is currently focused on stabilizing the recently released 2.3.1 version, addressing critical stability regressions in remote access and file system permissions, while simultaneously pushing forward architectural improvements in session steering and model provider management. Despite the influx of new features, there are notable stability concerns regarding session context growth and remote connection flows that require immediate attention.

### 2. Releases
**No new releases were detected in the last 24 hours.**
The latest stable version identified in the logs is **2.3.1**, with the community also actively testing the `main` branch.

### 3. Project Progress
- **PRs Merged/Closed:** 21 PRs were updated (merged or closed) in the last 24 hours.
- **Feature Advancement:** Significant progress was made on **Session Steering and Execution Control** (PR #9286), which aims to unify how work is handled across Console, channels, and background tasks. Additionally, a new **Context.dev provider** was added to the `web_search` tool (PR #9409), allowing for agent-specific API keys.
- **Stability Fixes:** Several fixes were merged or updated, including a frontend plugin lifecycle hardening (PR #9397), model catalog refresh (PR #9398), and fixes for MCP stdio retry logic (PR #9360) and file editing cards (PR #9321).

### 4. Community Hot Topics
The most active discussions are driven by critical bugs affecting user deployment and long-standing architectural requests.

*   **Critical Context Overflow (Issue #9295):** A severe bug where the compact trigger undercounts CJK-heavy context, causing prompt tokens to grow unbounded (reaching 3.49M in a 42-msg session) despite model limits. This is a top priority for users running long sessions.
    *   *Link:* [Issue #9295](https://github.com/agentscope-ai/QwenPaw/issues/9295)
*   **Remote Access Failure (Issue #9362 / #9366):** Users are reporting that the "Add to Phone" flow and mobile Web App connections are failing with 503 errors and 403 "Invalid request origin" errors, blocking remote usage.
    *   *Link:* [Issue #9362](https://github.com/agentscope-ai/QwenPaw/issues/9362)
*   **MCP Configuration Errors (Issue #9410):** Users are experiencing 503 errors when creating connections to GitHub via MCP, specifically noting that saved but inactive clients are causing failures.
    *   *Link:* [Issue #9410](https://github.com/agentscope-ai/QwenPaw/issues/9410)
*   **Per-Session Model Selection (Feature Request #9267):** A request for harness agents (Codex) to support session-scoped model selection rather than just agent-scoped configuration.
    *   *Link:* [Issue #9267](https://github.com/agentscope-ai/QwenPaw/issues/9267)

### 5. Bugs & Stability
The stability report highlights several critical regressions and stability issues in the 2.3.1 release:

1.  **Remote Access & WebSocket Failures (High Severity):**
    *   **Issue #9366:** "Add to phone" flow returns 403 "Invalid request origin" in the Platform-embedded Console, causing relay WebSocket loops with 503 errors.
    *   **Issue #9362:** Relay WSS handshake fails with 503 UNAVAILABLE after authentication.
    *   *Status:* PRs exist for frontend plugin lifecycle (#9397) and steering unification (#9286) that may indirectly address stability, but the specific remote access handshake logic needs review.
2.  **Windows File System & Session Creation (High Severity):**
    *   **Issue #9335:** Intermittent `PermissionError(13, 'Access Denied')` when creating sessions on Windows due to concurrent file writes (antivirus/backup tools).
    *   **Issue #9336:** 2.3.1 fails to start workspaces on exFAT drives due to readonly database errors.
3.  **MCP Client Timeout (Medium Severity):**
    *   **Issue #9310:** MCP stdio drivers permanently disable the client on the first connection timeout, lacking auto-retry/self-healing mechanisms.
4.  **Background Task Notifications (Medium Severity):**
    *   **Issue #9412:** Background task notifications can target the wrong session, creating unintended chats.

### 6. Feature Requests & Roadmap Signals
The roadmap is being shaped by performance optimization and extensibility requests:

*   **Skill Catalog Optimization (Feature #9323):** Users request a budget limit, diagnostic tools, and on-demand loading for the `<agent-skills>` directory to reduce the fixed context overhead when many skills are enabled.
*   **Shell Subprocess Context (Feature #9341):** Request to inject per-turn context (agent/session/user) into shell subprocess environments for tools.
*   **Git GC Throttling (Feature #9411):** Request to throttle the automatic `git gc` on shadow repositories to prevent host saturation during large shadow repo operations.
*   **Arabic Localization (Feature #9407):** A community contributor is working on adding Arabic (ar-EG) support across the Console.

### 7. User Feedback Summary
User feedback indicates a shift from "new feature excitement" to "production stability anxiety." While users appreciate the new Context.dev integration and model catalog updates, the deployment experience is suffering from edge-case failures.
*   **Pain Point:** **Long-term Session Management.** Users deploying QwenPaw for production (e.g., 42-msg sessions) are hitting hard token limits because the compact trigger logic is flawed (Issue #9295).
*   **Pain Point:** **Cross-Platform Deployment.** Windows users are struggling with file locking and exFAT drive compatibility, while Mac users face remote access failures.
*   **Satisfaction:** The plugin ecosystem (MCP, Channels) is highly valued but is currently the source of the most frustration due to timeout handling and configuration bugs.

### 8. Backlog Watch
Several critical issues remain open and require maintainer triage:

*   **Issue #9295 (Context Overflow):** This issue is currently the most complex and impactful, involving multi-layered context estimation bugs. It is blocking users from running long sessions.
*   **Issue #9401 (Platform Feedback):** A comprehensive report containing 21 platform issues and 5 documentation questions, requesting triage or splitting into sub-issues.
*   **PR #9286 (Session Steering):** A massive PR (size/XXXL) currently under review that aims to unify session messaging. Its merge will likely resolve several background task and channel coordination issues but requires significant review time.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest
**Date:** 2026-12-22
**Project:** ZeroClaw (github.com/zeroclaw-labs/zeroclaw)

### 1. Today's Overview
The ZeroClaw project maintains a high level of activity with 39 issues and 50 pull requests updated in the last 24 hours, indicating robust community engagement and active development. The project is currently in a stabilization phase, addressing critical security risks, refining memory management, and improving cross-platform compatibility. Activity is balanced between open feature requests and the resolution of high-severity bugs, with a notable focus on memory isolation and security policy enforcement.

### 2. Releases
**No new releases** were published in the last 24 hours.

### 3. Project Progress
The development team has made significant progress in stabilizing the runtime and memory subsystems.
*   **Runtime & Daemon:** Tests were added to ensure config ownership is retained across coordination reloads, and the cron scheduler was refactored to extract scheduling logic and add precondition gates.
*   **Memory & Security:** A large PR was merged to validate memory consolidation output against a schema before storage, preventing data corruption. Additionally, a critical fix was merged to preserve provider total and reasoning token counts in the cost ledger, resolving under-counting issues with models like Gemini.
*   **Channel Improvements:** Fixes were merged to handle Windows file operations correctly and to prevent parallel audit tests from selecting incorrect log events.

### 4. Community Hot Topics
The most active discussions today revolve around **Memory Isolation** and **Security Policy**.
*   **Memory Isolation (Critical):** Issue #9647 is the most commented open item, highlighting a critical S0-severity bug where the knowledge graph lacks per-agent attribution, allowing any agent to read/mutate another's memory. This is a top priority for security.
*   **Memory Management:** Issue #3672, which encourages agent self-modification, is open for file and memory change history, and Issue #13308 reports a data loss risk where `memory clear` deletes entries belonging to other agents.
*   **Agent Loop & Delegation:** Issue #11138 and PR #7821 discuss security policies for bounded delegation, specifically defining tool-level approval requirements for child agents.

### 5. Bugs & Stability
Several high-severity bugs were closed today, alongside new ones:
*   **Closed (S0 - High Risk):**
    *   **Memory Data Loss:** Issue #13308 (Closed) fixed a bug where `memory clear` accidentally deleted another agent's memory with the same key.
    *   **Security Exemption:** Issue #11058 (Closed) fixed a critical sandbox escape where an explicit `allowed_commands` entry exempted a high-risk command from blocking, allowing it to run unprompted.
*   **Closed (S1 - Workflow Blocked):**
    *   **Model Switching:** Issue #13539 (Closed) resolved an agentic delegate bug where it exposed a model switch it could not apply, causing workflow failures.
*   **Open (High Priority):**
    *   **Knowledge Graph:** Issue #9647 remains open as a top priority S0 security risk.
    *   **OpenAI TTS Deprecation:** Issue #13132 warns that the OpenAI TTS provider will fail on Jan 6, 2027 due to the `tts-1` model shutdown.

### 6. Feature Requests & Roadmap Signals
*   **Agent Loop & Delegation:** The roadmap for "Goal Mode" (Issue #10341) is tracking implementation progress, with accepted decisions for V1 and V2.
*   **Cron Jitter:** A request (Issue #10969) to add configurable jitter windows to cron dispatch is accepted, aiming to prevent agents from firing simultaneously.
*   **Azure OpenAI Auth:** Support for identity-based authentication for Azure OpenAI (Issue #7342) was successfully implemented and merged.
*   **WebUI Simplification:** A request for a simplified agent-first WebUI workspace (Issue #13418) suggests a shift towards more user-centric agent management interfaces.

### 7. User Feedback Summary
Users are experiencing friction with **memory isolation** and **cross-channel media handling**.
*   **Memory Confusion:** Users report confusion when `memory clear` affects multiple agents or when memory backends are misconfigured (Issue #11208).
*   **Media Handling:** Users are requesting better handling of media attachments (WhatsApp images, Telegram voice notes) to ensure they are saved and recognized by the agent rather than being lost or truncated.
*   **Dashboard UX:** Users desire a more streamlined "agent-first" dashboard experience to switch agents and resume work without complex navigation.

### 8. Backlog Watch
*   **S0 Memory Security:** Issue #9647 requires immediate attention to implement per-agent attribution in the knowledge graph.
*   **WebUI Navigation:** Issue #13418 is a backlog item that can be addressed independently to improve UX.
*   **Dependency Updates:** PR #13568 is currently open to migrate `rcgen`, a dependency update that is currently blocking resolution.

</details>

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*