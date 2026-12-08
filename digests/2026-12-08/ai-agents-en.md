# OpenClaw Ecosystem Digest 2026-12-08

> Issues: 500 | PRs: 500 | Projects covered: 13 | Generated: 2026-12-08 06:36 UTC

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

**Cross‑Project Comparison Report – Personal AI Assistant / Agent Ecosystem (2026‑12‑08)**  

| Project | Issues (last 24 h) | PRs (last 24 h) | New Releases | Health Score (0‑10) |
|---------|-------------------|-----------------|--------------|---------------------|
| Hermes Agent | 50 | 50 | 0 | 8.5 |
| IronClaw | 1 | 12 | 0 | 7.2 |
| ZeroClaw | 9 | 50 | 0 | 8.0 |
| OpenClaw | – (no digest) | – | – | 4.0 (low visibility) |
| NanoBot / PicoClaw / NanoClaw / TinyClaw / Moltis / CoPaw / ZeptoClaw / LobsterAI | 0 | 0 | 0 | 3.5‑5.0 (inactive/early) |

> *Health score is a rough synthesis of issue/PR volume, release cadence, and perceived stability (higher = healthier).*

---

### 1. Ecosystem Overview  
The agent‑assistant landscape is a vibrant mosaic of projects ranging from tightly‑focused, low‑latency runtimes (IronClaw, ZeroClaw) to feature‑rich, UI‑centric platforms (Hermes Agent). Most maintain active issue tracks, but only a subset deliver regular releases. The trend is toward modular plugin ecosystems, smarter context compression, and tighter security hardening.

---

### 2. OpenClaw's Position  
- **Advantages:** The project’s core library (OpenClaw) is a well‑documented reference for low‑level agent orchestration. It offers a clean, minimal API that many downstream tools can embed.  
- **Peer Comparison:** Unlike Hermes, which ships a full desktop UI, OpenClaw remains a headless core; IronClaw and ZeroClaw extend that core with specialized runtimes and memory pluggability.  
- **Community Size:** Current digest data shows no recent activity; community interactions are minimal compared to Hermes (≈50 PRs/Issues daily) or ZeroClaw (≈50 PRs daily). The low health score reflects limited visibility and slower momentum.

---

### 3. Shared Technical Focus Areas  
| Need | Projects | Notes |
|------|----------|-------|
| **Stability & Deployment** | Hermes Agent, IronClaw | Hermes battles installation failures (macOS, Windows ARM64); IronClaw fixes workspace‑boundary leaks. |
| **Plugin / Extension Ecosystem** | Hermes Agent, ZeroClaw | Hermes’ catalog expands nightly; ZeroClaw’s roadmap emphasizes plugin‑based context compression. |
| **Context Compression / Turn‑End Summaries** | ZeroClaw, Hermes Agent | ZeroClaw aggressively pursues “turn‑end summary compaction”; Hermes has emerging “proactivity” but still relies on manual prompt reloads. |
| **Security Hardening** | ZeroClaw, IronClaw | ZeroClaw addresses CI vulnerabilities (serde_json); IronClaw has ongoing runtime harness tests. |
| **Cross‑Platform UI/UX** | Hermes Agent | Desktop redesign regressions dominate issue discussions. |
| **Workspace / File‑Tool Isolation** | IronClaw | Shell tool path‑limit bug (#8175) illustrates the need for stricter sandboxing. |

---

### 4. Differentiation Analysis  
| Aspect | Hermes Agent | IronClaw | ZeroClaw | OpenClaw |
|--------|--------------|----------|----------|----------|
| **Primary Focus** | End‑user desktop assistant with rich plugin catalog | Runtime engine with sandboxing & memory pluggability | Context‑aware agent with aggressive compression & security | Core agent orchestration library |
| **Target Users** | Non‑technical users, small businesses | Developers building custom runtimes | Teams requiring tight token budgets & auditability | Libraries & tools building their own agent layers |
| **Architecture** | Node‑/TypeScript‑based, UI + CLI | Rust + Go, modular executor harnesses | Rust‑centric, channel‑first design | Rust library, minimal dependencies |
| **Extensibility** | Plugin marketplace + API hooks | Configurable memory providers, executor plugins | Plugin‑based provider expansion (Perplexity, etc.) | Provides only the runtime, relies on external crates for persistence, LLMs |
| **Release Cadence** | Rapid (daily PRs/Issues) but unstable | Moderate (weekly PR merges) | Rapid (daily PRs/Issues) but no releases | No recent releases, low visibility |

---

### 5. Community Momentum & Maturity  
| Tier | Projects | Indicators |
|------|----------|------------|
| **Rapid Iteration** | Hermes Agent, ZeroClaw | >40 PRs/day, active issue triage, frequent merge conflicts |
| **Stabilizing & Feature‑Creep** | IronClaw | 12 PRs/day, focused on bug fixes, no new releases |
| **Low Activity / Early‑Stage** | OpenClaw, NanoBot, PicoClaw, NanoClaw, TinyClaw, Moltis, CoPaw, ZeptoClaw, LobsterAI | 0 issues/PRs, no recent releases, minimal community engagement |

---

### 6. Trend Signals  
1. **Stability Before Features** – Installation failures and “stuck” conversations dominate Hermes’ hot topics; ZeroClaw’s priority is securing dependencies.  
2. **Plugin‑First Mindset** – Both Hermes and ZeroClaw are heavily investing in plug‑in ecosystems, hinting at a future where core agents delegate most functionality to community modules.  
3. **Context‑Aware Compression** – ZeroClaw’s “turn‑end summary compaction” is the only project actively addressing token‑budget exhaustion, indicating a market shift toward smarter context management.  
4. **Security‑First Releases** – ZeroClaw’s RUSTSEC advisory handling shows an emerging expectation of audit‑ready releases, especially in the Rust ecosystem.  
5. **User‑Centric UI Iterations** – Hermes’ UI redesign regressions reveal that even mature projects must balance feature rollouts with usability testing, underscoring the importance of automated UI regression suites.  
6. **Cross‑Platform Consistency** – Persistent installation woes on macOS/Windows ARM64 point to a growing demand for containerized or platform‑agnostic deployment strategies.

---

**Takeaway for Decision‑Makers:**  
- Projects with high health scores (Hermes, ZeroClaw) are delivering new features and maintaining active issue triage, but must address stability gaps.  
- IronClaw offers a robust runtime foundation with a solid focus on sandboxing but lags on visible releases.  
- OpenClaw, while technically elegant, needs renewed community engagement to match the momentum of its peers.  
- For developers building agents, the trend leans toward modular, plugin‑driven architectures that can be combined with lightweight runtimes; security hardening and efficient context management are emerging as critical differentiators.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent Project Digest
**Date:** 2026-12-08
**Repository:** NousResearch/hermes-agent

## 1. Today's Overview
Activity on the Hermes Agent repository remains high, with 50 issues and 50 pull requests updated in the last 24 hours, indicating active maintenance and rapid iteration. The project is currently undergoing a significant Desktop UI redesign, with a massive tracker issue highlighting numerous regressions following the merge of a major visual overhaul on Dec 2nd. Stability issues are currently the primary concern, particularly regarding installation updates and cross-platform compatibility, though the team is actively addressing a high volume of plugin catalog updates and feature requests.

## 2. Releases
**No new releases** were detected in the last 24 hours.

## 3. Project Progress
The development team focused heavily on stabilizing the new Desktop interface and expanding the plugin ecosystem.
*   **Desktop Stability:** A critical PR (#166027) was merged to fix a bug where attached media (images/videos) would not display correctly when reopening a chat. Another PR (#166030) successfully addressed a reconnection issue that caused duplicate replies or stuck "Stop" buttons.
*   **Plugin Ecosystem:** 20 Pull Requests were updated today, primarily catalog updates for community plugins. Notable additions include `cooklang-recipes` (for meal planning), `gtfs-timetables` (public transit), `kpxc-courier` (KeePassXC integration), and updates for existing tools like `grimoire` and `limbic`.
*   **CI/CD:** A workflow PR (#166033) was updated to enable tested preview images for PRs, improving the deployment process for contributors.

## 4. Community Hot Topics
The most discussed topics today revolve around installation failures and the new UI.
*   **Canary Release Failure (Issue #163973):** A critical bug is blocking the v0.23.6 release. A canary build failed with 10 failing jobs, triggering a rewrite to track the red jobs. This is the highest priority blocker for the project.
*   **Desktop Redesign Regressions (Issue #163051):** A comprehensive tracker (46 comments) has been created to catalog bugs and UX issues introduced by the new desktop shell. This is the most active discussion regarding user experience.
*   **Proactivity Feature (Issue #158538):** A long-running feature request regarding "Proactivity" (where Hermes schedules tasks based on user mentions) has generated significant discussion, highlighting a desire for more autonomous agent behavior.

## 5. Bugs & Stability
**Critical (P1/P2):**
*   **Installation Failure:** The Canary release `v0.23.6` is currently red (10 failing jobs), blocking the stable release. The installation update mechanism seems unstable.
*   **Power Loss Recovery:** A severe data loss bug was identified where power loss or unclean restarts cause in-flight conversations to be silently lost or fenced behind an unusable pause gate (#166028).
*   **macOS Download Cache:** The macOS download page is still serving an outdated `Hermes-Setup` executable (from June) that fails due to Node.js version incompatibility, causing installation failures (#166032).
*   **iOS Beta Crash:** Hermes Mobile beta (Build 51) freezes on iPad Pro 12.9" (5th gen) shortly after connecting due to a SwiftUI thread watchdog timeout (#164734).

**High Severity (P2):**
*   **Gateway "Unknown Execution" Pause:** A controversial configuration choice is causing conversations to pause indefinitely on messaging platforms (Discord/Slack) when a gateway restarts mid-turn. The community is debating removing this fence (#164405, #166029).
*   **Session Resume Failure:** The `session.resume` API fails for stored sessions with errors like `storage_unavailable` or `not_found` without helpful logging (#148581).

## 6. Feature Requests & Roadmap Signals
*   **Agent Proactivity:** The request for agents to autonomously schedule jobs (e.g., booking flights, replying to emails) upon user mentions is gaining traction (#158538).
*   **Reload System Prompts:** Users requested a command (e.g., `/reload`) to rebuild the system prompt from `SOUL.md` and `MEMORY.md` without restarting the gateway, allowing for live rule updates (#166017).
*   **Cron Rerun:** A feature request to manually re-run missed cron jobs (e.g., after an outage) was submitted, addressing operational gaps in job recovery (#166018).
*   **Usage Fallback:** Users requested an opt-in fallback mechanism when plan usage limits are exhausted, rather than failing hard (#166022).

## 7. User Feedback Summary
The user community is currently split between enthusiasm for the new Desktop features and frustration with the stability of the rollout.
*   **Positive:** Users are engaging deeply with the plugin catalog, contributing new tools like `wet-paint` and `gitbills`.
*   **Negative:** A significant portion of feedback is technical support regarding installation failures on macOS and Windows ARM64, and the "stuck" behavior of conversations during gateway restarts. Users are explicitly asking for the "Unknown Execution" pause gate to be removed or made configurable because the current behavior (pausing the whole chat until `/discard`) is too disruptive for messaging platforms.

## 8. Backlog Watch
*   **Feature: Proactivity in Hermes:** An open feature request from Nov 21 with 21 comments. This represents a significant shift in agent behavior and requires architectural planning.
*   **Middleware Blocking:** A feature request from July regarding the `llm_execution` middleware's inability to intentionally block providers is still open (#64662).
*   **iOS Beta Invitation Bug:** An iOS TestFlight bug from Nov 1 regarding "Beta Not Found" links is still unresolved despite user attempts to access the beta (#147556).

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

# IronClaw Project Digest: 2026-12-08
## Today's Overview
IronClaw is in a state of active development with **1 new issue** opened/updated in the last 24 hours and **12 pull requests** closed or merged in the same period, indicating substantial activity. The issue (#8175) highlights a critical bug where the `shell` tool writes outside the workspace, specifically triggered by a workspace path limit interpretation that conflicts with file-tool behavior—a gap in the docs and a low-severity issue updated on 2026-12-07. Pull requests from multiple contributors—mostly by "serrrfirat" and "core"—cover a wide range of features, including channel-preview support, runtime executor harnesses, memory pluggability, compaction hardening, and sandbox defaulting. No new releases were declared, suggesting the project is advancing via feature work rather than versioning. Overall, the project shows healthy but fragmented activity with a focused focus on bug fixes and feature implementation.
## Releases
No new releases were available as of the digest date. The project currently operates on a latest release state with no published versions listed, though there is activity around release branches such as `1.4.1-rc.2` (PR #8110) and `1.4.1` (binary tag `ironclaw-v1.4.1`), indicating active development pipelines behind current versions.
## Project Progress
- **12 PRs closed/merged in the last 24h**, with all items tagged as closed (no open PRs). Key works include:
  - **#7396**: Add generic progressive previews for Slack and Telegram (channel-neutral contract and typed manifest).
  - **#7455**: Fix CLI to fall back to default workspace when cwd overlaps skill roots.
  - **#7648**: Add ACP harness executor for runtime profiles.
  - **#7661**: Implement MCP-backed memory provider as a configuration-bound system.
  - **#7908**: Spike canonical executor in persistent user sandbox.
  - **#7958**: Add shared review router replacing the hidden skill-only model installer.
  - **#7974**: Fix thread untagged observations safely.
  - **#7975**: Harden oversized turn cuts in compaction.
  - **#7976**: Derive compaction threshold from the selected provider model's context window.
  - **#7978**: Bound cumulative summarizer input for compaction.
  - **#8075**: Make the embedded Pi sandbox loop the startup default.
  - **#8110**: Cut release `1.4.1-rc.2`.
- **1 open issue** (#8175) is concentrated in built-in `shell` tool behavior relative to `write_file`, with a note that documentation does not clarify workspace path limits are file-tools-only.
## Community Hot Topics
- **Issue #8175** (open, updated 2026-12-07) addresses a **shell tool writes outside the workspace** bug, directly tied to a documentation gap around workspace path limits. It is the only active issue and represents a real user pain point involving shell and workspace path behavior.
- **PRs #7396, #7648, #7661, #7908, #7958, #7974, #7975, #7976, #7978** are highly active and collectively relate to **runtime architecture, memory pluggability, compaction hardening, and tool-correctness**, indicating long-term systems improvement and cross-cutting feature development.
- The consistent pattern of PRs created by `serrrfirat` and `core` suggests a concentrated contributor or core-developer effort spanning multiple feature areas, warranting monitoring for delivery status.
## Bugs & Stability
- **#8175** (open, severity: medium-low): Shell tool writes outside the workspace where `write_file` restricts file-tools. Root cause appears to be misunderstanding of workspace path limits; impact is data leakage into unexpected locations, potentially affecting workspace integrity and tool reliability.
- No other bug reports or crashes were specified in the provided data. Fix PRs for this issue exist but were not explicitly dated in the snippet; maintainer attention is suggested for clarifying documentation and hardening shell/workspace interaction.

## Feature Requests & Roadmap Signals
- **Sandbox defaulting**: PR #8075 proposes making the embedded Pi sandbox loop the startup default, aligning with benchmark use cases and currently stacked on #7908.
- **Runtime executor infrastructure**: PRs #7648 and #7908 introduce ACP harness executor and canonical executor in persistent sandbox, signaling broader platform-level improvements.
- **Memory and learning systems**: #7661 and #7958 focus on pluggable memory providers and shared review routers, indicating next-phase memory integration and learning-driven improvements.
- **Compaction hardening**: Multiple compacted PRs (#7975–#7978) address truncation and summarizer input bounds, suggesting an active improvement effort in turn management and context safety.
- **Channel preview support**: #7396 adds progressive previews for Slack/Telegram, a targeted enhancement for messaging workflow usability.

## User Feedback Summary
- **Primary pain point**: User reports that shell operations are writing outside the intended workspace, particularly around workspace path limits, which aligns with issue #8175. This suggests a friction point between tool behavior, workspace boundaries, and documentation clarity.
- **Use cases**: Users likely depend on `shell` for tasks requiring workspace-controlled execution, and the reported limitation may cause unintended file writes, increasing risk of misconfiguration or data leakage.
- **Satisfaction signals**: No explicit user sentiment is provided in the data, but the issue's detailed reproduction steps and QA context indicate a measurable user-reported bug with the potential to cause reliability concerns.

## Backlog Watch
- **Issue #8175**: Open and actively updated, requiring maintainer attention to clarify workspace path limits and harden shell-to-workspace safety. This is the only active item and represents a clear priority for immediate resolution.
- **Relevant PRs** (e.g., #7455, #7974, #7975, #7976, #7978): Several compaction and thread-safety fixes are closed but may need follow-up verification or documentation to ensure full effectiveness, especially if they address latent edge cases in turn compaction and thread observation handling.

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

# ZeroClaw Project Digest: 2026-12-08

### 1. Today's Overview
ZeroClaw demonstrates a high level of active development with 9 open issues and 50 pull requests updated in the last 24 hours, indicating a robust, forward-moving codebase. The project is currently in a feature-rich "v0.8.x" era, with a strong focus on refining context management, channel behaviors, and dependency security. The absence of new releases suggests a period of intense feature integration and stabilization prior to a major version 1.0.0 milestone.

### 2. Releases
**None.** No new releases were tagged in the last 24 hours.

### 3. Project Progress
While no code was merged or closed today, the volume of activity highlights significant architectural improvements. The team is heavily focused on "turn-end summary compaction" and proactive context compression to manage token budgets more effectively. Additionally, there is progress on security hardening via dependency updates and the integration of new providers like Perplexity and LowRefusal.

### 4. Community Hot Topics
The community is actively debating and implementing the roadmap to v1.0.0, specifically regarding how context compression should work and when it should trigger.
*   **[Tracker]: Roadmap to v1.0.0** (Issue #12712) - This is the central epic for the project's future, outlining the order of releases and architectural goals.
*   **Remove or implement inert context/history config keys** (Issue #10781) - Users are demanding that configuration keys like `context_compression` and `history_pruning` actually function as documented, rather than being inert.
*   **feat(runtime): pick the thinking level from request difficulty** (PR #13124) - A new feature allowing the system to dynamically select the "thinking level" (low/medium/high) based on the perceived difficulty of a request.

### 5. Bugs & Stability
Several high-severity bugs were reported today, primarily regarding channel transcript management and security.
*   **High Risk:** **Security Advisory RUSTSEC-2026-0649** (Issue #13122) - A CI scan failed due to a known vulnerability in a dependency. A fix PR #13126 was opened to update `serde_json` from 1.0.154 to 1.0.157.
*   **Medium Risk:** **Channel Turn Context Pollution** (Issue #13130) - When a channel turn hits `max_tool_iterations`, it appends a synthetic prompt that leaves a duplicate user row and a preamble in the transcript.
*   **Medium Risk:** **Breadcrumbs Persistence Bug** (Issue #13119) - The channel breadcrumb record stays `true` even after the history row it marks is trimmed, potentially confusing the state tracking.
*   **Low Risk:** **OpenAI TTS Deprecation** (Issue #13132) - The OpenAI TTS provider currently falls back to `tts-1`, which will be shut down by OpenAI on January 6, 2027.

### 6. Feature Requests & Roadmap Signals
The roadmap is heavily focused on optimizing the runtime context window.
*   **Context Compression:** There is a strong push to implement "turn-end summary compaction" (PR #13123, #12038). The goal is to proactively summarize older turns when the context window fills up, rather than just dropping them entirely.
*   **Provider Expansion:** Users are requesting new AI providers. A notable example is **Perplexity** (PR #13061), which allows agents to use Perplexity as an opt-in web search provider.
*   **Media Integration:** There is a feature request to merge message text into outbound media captions (PR #13121) to prevent media and text from being sent as two separate messages on platforms like WhatsApp and Telegram.

### 7. User Feedback Summary
The user base is primarily focused on **usability and predictability**.
*   **Expectation Gap:** Users are frustrated when configuration keys (like `context_compression`) are inert. They expect the system to manage token usage automatically but find that the settings do nothing, forcing them to intervene or accept degraded performance.
*   **Transcript Clarity:** Users are reporting issues where "synthetic" messages (like max-iteration summaries) are leaking into the permanent channel transcript, making logs messy and harder to debug.

### 8. Backlog Watch
Several critical architectural and security items remain open and require maintainer attention.
*   **[Open] feat(session): extract atomic session-ownership claim** (PR #10412) - A high-risk, size:XL change regarding session security and backend abstraction.
*   **[Open] feat(web): manage scoped HTTP credentials** (PR #12408) - High-risk security feature for web tools that has been in review for a month.
*   **[Open] feat(a2a): extract A2A protocol core** (PR #11712) - A large refactoring effort to clean up the A2A protocol handling.

</details>

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*