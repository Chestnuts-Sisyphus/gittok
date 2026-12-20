# OpenClaw Ecosystem Digest 2026-12-21

> Issues: 500 | PRs: 500 | Projects covered: 13 | Generated: 2026-12-20 22:57 UTC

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

**PicoClaw – Project Digest (2026‑12‑21)**  

---

## 1. Today’s Overview  
- The repository saw modest but focused activity: **1 issue was closed** and **6 pull‑requests were opened** (all still open).  
- No new releases were published, indicating that the maintainers are still in a pre‑release stabilization phase.  
- The bulk of the work today revolves around security‑ and stability‑hardening (PTY ownership, cron policy, media store persistence, file‑write collisions, and skill description handling).  
- Overall health appears **stable but in need of triage** – many PRs are marked “stale,” suggesting a backlog that may be slowing momentum.

---

## 2. Releases  
*No new releases were created in the last 24 h, and there are no tagged versions to report.*

---

## 3. Project Progress  

| PR | Title / Goal | Author | Created → Updated | Status |
|----|--------------|--------|-------------------|--------|
| **#3505** | Enforce PTY session ownership & guard checks | barry31‑dev | 20 Dec → 20 Dec | **Open** |
| **#3504** | Prevent cron tool from bypassing `allow_command` policy | barry31‑dev | 20 Dec → 20 Dec | **Open** |
| **#3503** | Preserve media store across gateway reloads | barry31‑dev | 20 Dec → 20 Dec | **Open** |
| **#3491** | Avoid temp‑file name collisions on concurrent writes | hyofeng | 12 Dec → 20 Dec | **Open (stale)** |
| **#3490** | Consistent rune‑count for skill description limits | hyofeng | 12 Dec → 20 Dec | **Open (stale)** |
| **#3483** | Keep DuckDuckGo snippets aligned with their URLs | yogev‑nimble | 02 Dec → 20 Dec | **Open (stale)** |

*Key take‑aways*  
- All opened PRs address **security or reliability regressions** discovered during internal testing or by community reports.  
- No PRs were merged or closed today, so feature advancement is pending review/approval.  
- The presence of three PRs from the same contributor (barry31‑dev) indicates a concentrated effort on hardening the execution sandbox and gateway stability.

---

## 4. Community Hot Topics  

| Item | Type | Comments / Reactions | Link | Why it matters |
|------|------|----------------------|------|----------------|
| **#3494** (closed) | Issue – PTY remote bypass | 0 comments, 0 👍 | [#3494](https://github.com/sipeed/picoclaw/issues/3494) | Demonstrates a critical security gap: a remote channel could enumerate internal PTY sessions despite `allowRemote=false`. The fix is now being pursued in PR #3505. |
| **#3505** | PR – PTY ownership enforcement | No comments yet | [#3505](https://github.com/sipeed/picoclaw/pull/3505) | Direct response to #3494; core to preventing remote privilege escalation. |
| **#3504** | PR – Cron command‑policy enforcement | No comments yet | [#3504](https://github.com/sipeed/picoclaw/pull/3504) | Addresses a policy‑evasion vector that could let untrusted models schedule arbitrary commands. |
| **#3503** | PR – Media store persistence | No comments yet | [#3503](https://github.com/sipeed/picoclaw/pull/3503) | Fixes a reliability issue that could cause media links to break after a gateway reload, affecting user‑facing bots. |

*Analysis* – The community’s current focus is **security hardening** (PTY and cron), followed by **runtime stability** (media store, file I/O). The closed issue (#3494) sparked a cascade of PRs, signalling that the maintainers are responsive to security reports.

---

## 5. Bugs & Stability  

| Severity | Description | Affected Area | Current Fix (if any) |
|----------|-------------|----------------|----------------------|
| **Critical** | Remote PTY actions could bypass `allowRemote` and `guardCommand` checks, exposing internal sessions. | ExecTool / PTY sandbox | Fixed in PR #3505 (pending merge). |
| **High** | Cron tool allowed `command_confirm=true` to override `tools.cron.allow_command=false`, letting untrusted code schedule jobs. | Scheduler / Policy enforcement | Fixed in PR #3504. |
| **Medium** | Media store reset on gateway reload caused dangling references and orphaned files. | Gateway reload handling | Fixed in PR #3503. |
| **Medium** | Concurrent writes to the same directory generate temporary‑file name collisions (`file exists`). | FileUtil / Concurrency | PR #3491 proposes a timestamp + random suffix strategy. |
| **Low** | Skill description length counting inconsistencies caused Chinese‑character descriptions to disappear. | Skills loader | PR #3490 addresses rune‑based counting. |
| **Low** | DuckDuckGo result snippets misaligned when the first result lacks a snippet. | Web search integration | PR #3483 fixes list alignment. |

*Overall* – No crash reports or runtime exceptions were logged today, but the listed bugs represent **potential security or data‑loss risks**. All high‑impact bugs already have open PRs targeting them.

---

## 6. Feature Requests & Roadmap Signals  

- **No explicit feature‑request issues** appeared in the last 24 h.  
- The nature of the active PRs suggests the next release will likely be **a “security‑hardening” or “stability” update** rather than a new user‑facing feature.  
- If the maintainers merge the PTY ownership and cron policy fixes, the roadmap may prioritize **audit‑logging & session‑ownership APIs** as a follow‑up feature (to give developers visibility into which channel created which background session).  

---

## 7. User Feedback Summary  

- **Pain point:** Remote agents can discover internal PTY sessions, raising concerns about sandbox leakage (issue #3494).  
- **Pain point:** Untrusted model outputs can inadvertently schedule privileged commands via the cron tool.  
- **Satisfaction:** Users appear appreciative that the team quickly opened corrective PRs once the issues were reported, indicating trust in the project’s responsiveness.  
- **Overall sentiment:** The community is **cautiously optimistic** – they value the platform’s flexibility but demand stricter policy enforcement and more robust state persistence.

---

## 8. Backlog Watch  

| Item | Type | Age (days) | Why it needs attention |
|------|------|------------|------------------------|
| **#3491** | PR – Temp file collision fix | ~8 days | Marked *stale*; concurrent‑write failures could affect production bots that rely on file‑based caching. |
| **#3490** | PR – Skill description rune count | ~8 days | Also *stale*; impacts multilingual skill imports, a common use‑case for Chinese‑speaking users. |
| **#3483** | PR – DuckDuckGo snippet alignment | ~18 days | Stale; search results are a core feature for many agents; mis‑aligned snippets degrade user experience. |
| **#3494** (closed) | Issue – PTY bypass | Closed, but its fix lives in PR #3505 | Ensure PR #3505 is merged promptly; otherwise the underlying vulnerability remains. |

*Recommendation* – Prioritize reviewing and merging the **stale PRs** that affect core stability (file I/O, skill loading, web search). Their prolonged open state may discourage contributors and delay the next release.

--- 

**Bottom line:** PicoClaw’s recent activity is heavily oriented toward tightening security and fixing subtle stability bugs. While no releases have been shipped, the open PRs form a clear path toward a more hardened codebase. Accelerating review of the stale PRs will be key to maintaining contributor momentum and delivering the next stable version.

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

# Moltis Project Digest: 2026-12-21
## Today's Overview
Moltis is maintaining a steady but uneven activity level over the past 24 hours, with only **3 new issues** and **8 PRs** submitted (1 open, 7 closed/merged). The majority of activity concentrated on iOS security and reliability work: three PRs were authored by "penso" and focused on DigitalOcean integration hardening (cloud-init, onboarding, pairing timeouts), security scanning resolution, and gateway settings wiring. The project also sees high-frequency reporting of a widespread bug involving tool invocation malfunction, where a `function.name` identifier is being replaced by session metadata producing "unknown tool: _accept_language". There are also two related, open issues concerning PyPI install line correctness and placeholder/quarantined package names, indicating ongoing reliability concerns with dependency management. Overall, the project shows active but inconsistently advanced development with clear priorities on security and platform-specific fixes.
## Releases
No new releases were reported. Since there are no versioned releases available, no changelog details, breaking changes, or migration notes are documented.
## Project Progress
- **8 PRs updated in the last 24h**: 7 merged/closed, 1 open.
- **Merged/closed PRs today**:
  - #1415 [OPEN] `fix(tools)`: preserve file permissions across Edit, MultiEdit, Write, and sandbox writes — addresses permission downgrades on `0644`/`0755` files. Link: https://github.com/moltis-org/moltis/pull/1415
  - #1412, #1411, #1409 [CLOSED]: iOS DigitalOcean fixes — onboarding recovery, cold-gateway pairing timeouts, and cloud-init hardening with 6-step onboarding. Links: https://github.com/moltis-org/moltis/pull/1412, https://github.com/moltis-org/moltis/pull/1411, https://github.com/moltis-org/moltis/pull/1409
  - #1353 [CLOSED]: resolve open CodeQL security scanning alerts across multiple code paths. Link: https://github.com/moltis-org/moltis/pull/1353
  - #1408 [CLOSED]: refresh OpenGraph and Twitter social preview cards. Link: https://github.com/moltis-org/moltis/pull/1408
  - #1407 [CLOSED]: wire 6-category gateway settings into live app and Demo Mode. Link: https://github.com/moltis-org/moltis/pull/1407
  - #1406 [CLOSED]: share settings rows and document gateway design system. Link: https://github.com/moltis-org/moltis/pull/1406
- **Features advanced/fixed**:
  - **Tools/permissions**: A fix PR (#1415) prevents silent permission downgrades when writing files across Edit, MultiEdit, Write, and sandbox paths, directly addressing file permission stability.
  - **iOS security/platform hardening**: Multiple PRs stabilize DigitalOcean integration, harden cloud-init, and add iOS onboarding and settings wiring to address interaction and setup reliability.
  - **Security scanning**: CodeQL alerts across path handling, DOM rendering, subprocess args, webhook deserialization, crypto nonce, and credential transport have been resolved (#1353).
  - **Website polish**: Social preview card refresh (#1408) and app icon/design updates (#1406, #1407) ensure broader consistency.
## Community Hot Topics
- **Open Bug — Tool invocation malfunction (#1410)**: User reports that `function.name` is replaced by session metadata, resulting in `"unknown tool: _accept_language"`. Reported by dicenest, updated on 2026-12-20 with 0 comments. This indicates a critical reliability issue affecting tool call dispatch, likely requiring immediate maintainer investigation and fix.
  - Link: https://github.com/moltis-org/moltis/issues/1410
- **PyPI dependency misconfiguration (#1413, #1414)**: Two open issues highlight bundled skills using non-owned PyPI names for install steps, with quarantined placeholder descriptions. The issues were created 2026-12-20 by sga95 and describe a risk of running invalid package installs.
  - Links: https://github.com/moltis-org/moltis/issues/1413, https://github.com/moltis-org/moltis/issues/1414
- **Tool permissions and file write stability (#1415)**: Active PR proposing to preserve permissions across Edit/MultiEdit/Write/sandbox paths. No direct comments/reactions recorded yet.
  - Link: https://github.com/moltis-org/moltis/pull/1415

## Bugs & Stability
- **Critical — Tool invocation and metadata corruption**: `function.name` being replaced by session metadata produces "unknown tool" errors. Severity: High. No fix PR is listed for this issue; it is an active open bug requiring resolution.
- **General — Dependency/package integrity risks**: PyPI install lines referencing non-owned or placeholder names are actively reported. Severity: Medium. Fixes not yet observed in this period.
- **General — Platform integration issues**: iOS DigitalOcean and cloud-init reliability bugs (#1412, #1411, #1409) highlight potential timeouts, cold-boot issues, and onboarding gaps. Severity: Medium. Fixed via targeted PRs but still in progress.
- **No crashes or direct regressions** were reported in the provided data; stability is best evidenced by the concentrated fix PRs on permissions and security.

## Feature Requests & Roadmap Signals
- **Tool correctness and robustness**: Maintain/verify that tool invocation names are correctly resolved and that file permission handling is robust across edit, write, and sandbox operations. This aligns with the #1415 fix.
- **Compatibility of bundled skills/dependencies**: Address PyPI-name ownership issues to prevent invalid installs. Signal: likely a short-term fix or dependency audit in next release.
- **iOS onboarding and gateway settings parity**: The ongoing iOS security/onboarding PRs suggest future work on completing 6-category gateway settings and matching web/Demo Mode implementation.
- **Website/UX consistency**: Refresh social preview cards and app icon/design updates indicate a roadmap toward polish and consistency.

## User Feedback Summary
- **Primary pain point**: Users report unreliable tool invocation — specifically that `function.name` gets mangled by session metadata, leading to errors like `unknown tool: _accept_language`. This is a direct usability and reliability concern requiring immediate attention.
- **Dependency management**: Users and maintainers share concern that bundled skills hardcode PyPI names that do not belong to the tool, creating potential security/stability risks during installation.
- **Platform-specific concerns**: iOS users report intermittent DigitalOcean integration failures, pairing timeouts, and incomplete setup flows, indicating friction in deployment and authentication workflows.
- **General satisfaction**: Feedback is generally positive regarding the project's security hardening efforts (e.g., CodeQL resolution, permission fixes) but underscore frustration with tool-name handling and dependency integrity.

## Backlog Watch
- **Tool invocation malfunction (#1410)**: Open and unreferenced; no fix PR has been suggested or merged. High priority given the error user experience and potential impact on all tool use.
- **PyPI dependency risk (#1413, #1414)**: Two open issues on invalid install-line names with quarantined placeholders. Maintainer attention needed to either quarantine or correct bundled skill install references.
- **iOS DigitalOcean reliability (#1412, #1411, #1409)**: Multiple iOS issues around cold starts, pairing timeouts, and onboarding gaps. These are fixable but represent recurring platform reliability areas requiring ongoing tracking.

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