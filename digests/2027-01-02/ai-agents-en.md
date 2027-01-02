# OpenClaw Ecosystem Digest 2027-01-02

> Issues: 500 | PRs: 500 | Projects covered: 13 | Generated: 2027-01-02 01:00 UTC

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

**PicoClaw Project Digest – 2027‑01‑02**

---

### 1. Today's Overview  
On January 2 2027 the PicoClaw repository saw modest activity: **no new issues** were opened or updated, and **three pull‑requests** had activity (one merge, one closure, one new open). No new releases were published. Overall the project remains healthy, with the core security fix from PR #3500 being merged, and documentation being tidied in PR #3515.

---

### 2. Releases  
*No new releases were created this day.*

---

### 3. Project Progress  
| PR | Status | Summary | Link |
|----|--------|---------|------|
| #3500 | **Closed** | Security patch for CVE‑2026‑36045 – blocks inline‑code execution in the `exec` tool guard. | [#3500](https://github.com/sipeed/picoclaw/pull/3500) |
| #1780 | **Closed** | Added configuration knobs for QQ channel stability (reconnect interval, retry count, rate limits). | [#1780](https://github.com/sipeed/picoclaw/pull/1780) |
| #3515 | **Open** | Fixed a broken anchor in the Docker guide. | [#3515](https://github.com/sipeed/picoclaw/pull/3515) |

*Key take‑aways:*  
- Security is a priority – the CVE fix was merged before the end of the day.  
- Stability improvements for third‑party channels are now user‑configurable.  
- Documentation hygiene continues to be addressed.

---

### 4. Community Hot Topics  
The most visible conversation today is the security discussion around **CVE‑2026‑36045**.  
- **PR #3500** opened 14 Dec 2026, updated 1 Jan 2027, and closed the same day with zero reactions, indicating a fast, low‑comment turnaround.  
- No other issues or PRs received comments or reactions, showing a quiet day but also a focused focus on critical fixes.

---

### 5. Bugs & Stability  
| Bug | Severity | Status | Link |
|-----|----------|--------|------|
| CVE‑2026‑36045 – insecure `exec` guard allowing shell execution | High | Fixed (PR #3500 merged) | [#3500](https://github.com/sipeed/picoclaw/pull/3500) |

No crashes, regressions, or low‑severity bugs were reported or fixed today.

---

### 6. Feature Requests & Roadmap Signals  
- **QQ channel stability knobs** (#1780) suggest an emerging need for robust connectivity in chat‑based interfaces.  
- The open **documentation anchor fix** (#3515) reflects a user need for accurate guides, which could imply future improvements to the docs workflow.  
- No new feature‑request issues were opened today, but the stability config is likely to surface in the next release.

---

### 7. User Feedback Summary  
With no new issues opened, user feedback for this period is limited. The closed PRs indicate that contributors and users value:
- **Security hardening** (e.g., preventing shell injection).  
- **Configuration flexibility** for channel stability.  

---

### 8. Backlog Watch  
- **No long‑unanswered issues** are present.  
- The only active PR (#3515) is a small documentation fix and should resolve quickly.

---

**Overall health assessment:** PicoClaw remains on a stable trajectory, with focused security and configuration updates, minimal new work, and a quiet but productive day.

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

# Moltis Project Digest: 2027-01-02
## Today's Overview
Moltis maintains a lean and active development trajectory as of 2027-01-02, with only 1 open issue and 1 merged pull request documented in the last 24 hours. The primary activity centers on a new feature proposal for a **ChronoVM bare-metal KVM microVM SandboxBackend**, implemented in Rust with rustls-tls, targeting hardware-isolated Linux KVM execution on bare-metal AMD EPYC Zen 5 servers. Another major advancement was the addition of **Lumen** as an opt-in agent harness for Moltis, built on top of Moonkit's shared contracts and helpers. Activity levels indicate stabilization with minimal immediate change volume, suggesting the team is refining core infrastructure and addressing targeted enhancements rather than broad releases.
## Releases
No new releases were released on 2027-01-02. Since there are no version changes, there are no migration notes, breaking changes, or release-related details to report.
## Project Progress
- **Merged/closed PRs today:** 1 — PR #1434, "[CLOSED] feat(agents): add Lumen as an opt-in harness for Moltis", authored by penso, created 2027-01-01, focused on adopting Lumen as a shared agent harness for Moltis via `moltis-gateway/moonkit-runner` to opt into Lumen for eligible streams and callback-free workflow integration.
- **Feature advanced/fixed:** The open issue #1435 highlights the introduction of the ChronoVM bare-metal KVM microVM SandboxBackend as a pure-Rust solution for executing Moltis agent commands and code execution inside hardware-isolated Linux 6.12 KVM microVMs on bare-metal AMD EPYC Zen 5, with a performance target of sub-35 ms Merkle copy-on-...
## Community Hot Topics
- **Issue #1435** ([OPEN]): "feat(sandbox): ChronoVM bare-metal KVM microVM SandboxBackend (pure Rust, rustls-tls)" by apenugon, created/updated 2027-01-01. This is the sole active item, representing a significant community interest in adding hardened, hardware-isolated sandbox execution for Moltis.
- **PR #1434** ([CLOSED]): "feat(agents): add Lumen as an opt-in harness for Moltis" by penso. This represents a community-driven integration of a shared agent harness into Moltis, likely aligning with existing Moonkit infrastructure.
## Bugs & Stability
No bugs, crashes, or regressions were reported or fixed today. The dataset indicates minimal troubleshooting activity, with the project’s focus instead on new feature development rather than incident response.
## Feature Requests & Roadmap Signals
- **Hardware-isolated sandbox execution for Moltis:** The proposal for ChronoVM bare-metal KVM microVM SandboxBackend signals an anticipated future feature to provide secure, hardware-bounded code execution environments for Moltis workflows, possibly driven by performance and reliability needs on AMD EPYC Zen 5 hardware.
- **Lumen opt-in harness:** The promotion of Lumen as an opt-in agent harness indicates a roadmap signal for enabling agent workflows on Moltis through Moonkit’s model contracts, catalog, and setup helpers, likely to reduce operational complexity for eligible streams.
- **KVM microVM sandboxing:** Contention for bare-metal KVM microVM infrastructure and sub-35 ms Merkle copy-on-... execution targets suggests potential future support for high-performance, low-latency sandboxing across hardware-isolated platforms.
## User Feedback Summary
- **Key use case:** Adopting secure, hardware-isolated sandboxing for Moltis agent commands and code execution on bare-metal AMD EPYC systems, especially for performance-sensitive execution scenarios.
- **Key use case:** Integrating Lumen as an opt-in agent harness to streamline Moltis workflows using Moonkit’s shared contracts, catalog, and setup helpers.
- **Dissatisfaction signal:** The current momentum indicates a relatively calm development state, with only minor feature and infrastructure activity, suggesting users are satisfied with current stability and are focused on addressing targeted roadmap needs rather than acute issues.
## Backlog Watch
- **Issue #1435 (Open):** ChronoVM bare-metal KVM microVM SandboxBackend remains unresolved and requires maintainer attention to finalize or prioritize implementation, particularly given its strong proposal and potential impact on sandbox reliability and performance.
- **PR #1434 (Closed):** Lumen harness integration was closed, but if it does not fully fulfill expected opt-in workflows, it may require maintainer review or follow-up to ensure complete adoption across eligible streams.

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

⚠️ Summary generation failed.

</details>

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*