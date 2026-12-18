# OpenClaw Ecosystem Digest 2026-12-19

> Issues: 460 | PRs: 500 | Projects covered: 13 | Generated: 2026-12-18 23:14 UTC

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

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

# NullClaw Project Digest: 2026-12-19
## Today's Overview
NullClaw is in a predominantly idle state as of 2026-12-19, with **0 newly reported issues**, **0 new releases**, and only **1 open pull request** being actively accumulated in the last 24 hours. The project's activity is concentrated in development-side maintenance rather than feature delivery, with no active bug reports or stability issues circulating. Overall, the project shows healthy institutional baseline with minimal immediate action required, relying on ongoing PR cycles to drive development.
## Releases
No new releases were available for 2026-12-19. Since there are no recent version updates, there are no release notes, breaking changes, or migration guidance to document.
## Project Progress
- **1 open pull request** was updated in the last 24 hours: **#1103 [OPEN] feat(web_search): add X-Pplx-Integration header to Perplexity requests** by author qirh, created/updated on 2026-12-18. This PR adds `X-Pplx-Integration: nullclaw` header to Perplexity Search API requests in `src/tools/web_search_providers/perplexity.zig`, mirroring the attribution header strategy used by `src/providers/openrouter.zig`.
No merged or closed PRs occurred today, indicating active development without major merge activity.
## Community Hot Topics
- **#1103 [OPEN] feat(web_search): add X-Pplx-Integration header to Perplexity requests** (PR by qirh, created 2026-12-18) — The most active item, as it represents a focused feature request tied to Perplexity integration and attribution header implementation. The underlying need is consistent attribution across web search providers to improve visibility and data accuracy in the agent ecosystem.
No open issues with high comment counts or meaningful community engagement were reported, so community interest appears driven mainly by the single PR above.
## Bugs & Stability
No bugs, crashes, or regression reports were recorded for 2026-12-19. There are no documented severity-ranked issues or fix PRs to report, consistent with a quiet, stable development state.
## Feature Requests & Roadmap Signals
- **X-Pplx-Integration header for Perplexity requests**: The ongoing PR (#1103) signals a clear feature direction for improving cross-provider attribution in web search. This suggests it may be incorporated into the next release or be addressed directly by the maintainer, as it follows an established pattern in OpenRouter provider headers.
- **Perplexity integration hardening**: The request to mirror attribution headers across providers implies a broader improvement in web search provider consistency, possibly useful for debugging and ensuring data integrity.
## User Feedback Summary
No direct user feedback, pain points, or satisfaction reports were available in the provided data. The project's current state indicates a lean focus on backend integrations and API alignment rather than user-reported issues or feedback channels.
## Backlog Watch
- **#1103 [OPEN] feat(web_search): add X-Pplx-Integration header to Perplexity requests** — An open feature PR with no immediate activity signal, though it has been actively updated since creation on 2026-12-18. Given its focus on API header consistency across providers, it may require maintainer attention to integrate it into the feature set or resolve any follow-up complications.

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

# ZeroClaw Project Digest: 2026-12-19

### 1. Today's Overview
ZeroClaw maintains a high level of open-source activity, with 61 repository updates recorded in the last 24 hours. The project is currently in a feature-heavy development phase, focusing on security hardening, multi-channel integration (specifically Telegram and SimpleX), and advanced memory management. While no new releases were issued, the volume of open Pull Requests (49) indicates active feature implementation, with 4 bugs closed and 1 PR merged, showing a healthy balance between innovation and stability maintenance.

### 2. Releases
**None.** No new releases were generated in the last 24 hours.

### 3. Project Progress
*   **Merged Activity:** 1 Pull Request was merged/closed today (#13489), fixing a stale path-link check issue in the Zerocode TUI that was causing unnecessary redraws.
*   **Bug Fixes:** 4 critical bugs were resolved, including memory store quota overflow logic (#13412), parallel worker timeout handling (#13324), and a WebUI Live Logs rendering bug (#12958).
*   **Code Hygiene:** 1 dead code function was removed (`load_skills_with_open_skills_settings` in the runtime crate) to reduce technical debt (#13314).

### 4. Community Hot Topics
*   **WebUI Credential Management:** Issue #12373 is the most discussed feature request (8 comments), focusing on "write-only" WebUI credential management and scoped secret references. This indicates a strong community push for enhanced security controls within the interface.
*   **Runtime Architecture Refactoring:** Issue #12697 is tracking the splitting of the `zeroclaw-runtime` crate. With 7 comments, users are debating the modularization strategy and which modules should remain centralized versus distributed.
*   **Telegram Voice Synthesis:** PR #12276 (12+ comments) is implementing real-time voice reply synthesis for Telegram, allowing the agent to generate audio during text generation rather than waiting for the full response.
*   **Hindsight Memory System:** PR #13369 introduces a "Hindsight" memory backend with scheduled retention, suggesting a move toward more robust long-term memory and reflection capabilities.

### 5. Bugs & Stability
*   **S2 - Degraded Behavior:**
    *   **#13486:** **zerocode TUI CPU Spin.** After extended sessions, the TUI enters a high-CPU loop due to "zc-path-exists" thread churn (path-link probing). *Status: Open.*
    *   **#13324:** **Worker Timeout Leak.** Parallel delegate workers continue running after channel turn timeouts because the cancellation token is not being fired correctly. *Status: Open.*
    *   **#13412:** **Memory Quota Race Condition.** Concurrent writes can exceed `max_entries_per_category` because the quota check and write are not atomic. *Status: Open.*
*   **S3 - Minor Issue:**
    *   **#12958:** **Empty Live Logs.** On initial page load failure, the Live Logs dashboard remains empty until a manual refresh. *Status: Closed.*

### 6. Feature Requests & Roadmap Signals
*   **Security & Access Control:** Multiple issues (#12373, #12494, #12707) are converging on a "Zero Trust" identity model. This includes daemon-held OIDC refresh grants and isolated development builds, suggesting a roadmap shift toward stricter agent isolation and security.
*   **Multi-Channel Expansion:** PRs for SimpleX messaging (#12316) and enhanced Telegram features (#12276, #12913) are high-priority, indicating the project is aggressively expanding beyond core channels to support niche communication protocols.
*   **Agent Orchestration:** PR #12258 introduces a tool for inter-agent session prompting, suggesting a move toward more complex agent-to-agent workflows and nested execution contexts.

### 7. User Feedback Summary
User feedback highlights a tension between **feature density** and **performance**. While users are enthusiastic about complex integrations like voice synthesis and remote file operations (WebDAV), they are reporting significant performance degradation in the Zerocode TUI during long-running sessions. The community is also heavily focused on **security granularity**, requesting more granular control over how credentials are handled across different tools and channels.

### 8. Backlog Watch
*   **#12697 (Runtime Split):** A large architectural tracker with 7 comments requiring a decision on how to modularize the Rust runtime.
*   **#12275 (MCP Configuration):** A high-risk, XL-sized PR (8 comments) exposing local MCP configuration controls, currently pending review.
*   **#12494 (Isolated Build Runner):** An RFC regarding security for agents executing untrusted code, currently open for discussion.

</details>

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*