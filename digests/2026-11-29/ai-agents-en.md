# OpenClaw Ecosystem Digest 2026-11-29

> Issues: 323 | PRs: 500 | Projects covered: 13 | Generated: 2026-11-29 00:56 UTC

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

### NanoClaw Project Digest
**Date:** 2026-11-29
**Project:** NanoClaw (nanoclaw.ai / nanocoai/nanoclaw)

#### 1. Today's Overview
NanoClaw shows moderate activity with 2 issues and 6 pull requests updated in the last 24 hours. The project is actively addressing stability and usability concerns, specifically regarding credential management and WhatsApp connectivity. There are no new releases this week, indicating a period of focused code refinement and bug fixing.

#### 2. Releases
**None.** No new releases have been published in the last 24 hours.

#### 3. Project Progress
*   **Closed Issue:** Issue #4584 has been closed, resolving a capability gap regarding HashiCorp Vault credentials.
*   **Active PRs:** Six pull requests are currently open. The team is actively working on stabilizing the agent-runner and core mailboxes (PRs #4535, #4534, #4533) and expanding the session management capabilities (PR #4581).

#### 4. Community Hot Topics
*   **Credential Gateway Integration (Issue #4586):**
    *   **Status:** Open
    *   **Analysis:** This is a critical usability issue for operators using external secret managers like HashiCorp Vault. Currently, secrets must be duplicated in the local credential gateway (OneCLI), creating friction and potential sync errors.
    *   **Link:** [Issue #4586](https://github.com/qwibitai/nanoclaw/issues/4586)
*   **Remote Mailbox Overhaul (PR #4581):**
    *   **Status:** Open
    *   **Analysis:** A significant feature request to allow agents to run in sandboxes or remote environments without requiring a host-mounted session directory. This would enable more secure and flexible runtime deployment.
    *   **Link:** [PR #4581](https://github.com/qwibitai/nanoclaw/pull/4581)

#### 5. Bugs & Stability
*   **WhatsApp Delivery Handling (PR #4587):**
    *   **Severity:** Medium
    *   **Issue:** The WhatsApp adapter was incorrectly marking refused messages as "delivered" (success) rather than errors.
    *   **Status:** Fix is in progress via PR #4587.
    *   **Link:** [PR #4587](https://github.com/qwibitai/nanoclaw/pull/4587)
*   **Mailbox Performance (PRs #4535, #4534):**
    *   **Severity:** Low/Performance
    *   **Issue:** Long-running sessions were experiencing performance degradation due to polling through old history and retaining abandoned replies from timed-out CLI calls.
    *   **Status:** Fixes are pending review for PRs #4535 and #4534.
    *   **Links:** [PR #4535](https://github.com/qwibitai/nanoclaw/pull/4535), [PR #4534](https://github.com/qwibitai/nanoclaw/pull/4534)
*   **WhatsApp Setup Race Condition (PR #4533):**
    *   **Severity:** Medium
    *   **Issue:** The setup process could incorrectly report success before WhatsApp credentials were fully written to disk, leading to broken links.
    *   **Status:** Fix is pending review via PR #4533.
    *   **Link:** [PR #4533](https://github.com/qwibitai/nanoclaw/pull/4533)

#### 6. Feature Requests & Roadmap Signals
*   **Vault Integration:** The closed issue #4584 and open issue #4586 suggest a roadmap direction toward seamless integration with external secret managers, moving away from local credential duplication.
*   **HTTP Mailbox:** PR #4581 introduces a "remote mailbox" feature, indicating a roadmap shift towards supporting agents in isolated environments (like containers or remote servers) via HTTP instead of local filesystem mounting.

#### 7. User Feedback Summary
Users are actively testing the agent-runner in long-running scenarios, specifically highlighting performance bottlenecks with large message histories (42,000+ messages). There is also strong demand for better deployment flexibility, with users expressing the need to run agents in sandboxes or on remote machines without relying on host-mounted volumes.

#### 8. Backlog Watch
*   **Agent Image Refresh:** PR #4585 is a maintenance update listing a new hardened image (`v2026.11.0-20261128T0454`) as the default, ensuring users have the latest security patches while the core code undergoes these bug fixes.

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

No activity in the last 24 hours.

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

# ZeroClaw Project Digest: 2026-11-29
## Today's Overview
ZeroClaw is in an active, high-activity state with substantial recent developer and PR output, as evidenced by 43 PRs updated in the last 24 hours (42 open, 1 merged/closed) and 8 issues active. The ecosystem is concentrated on security remediation, stability fixes, and infrastructure refactoring, with several S1/S2 severity issues driving workflow-blocking work. Release-wise, there are no new releases, so activity is entirely derived from active issue trackers, feature PRs, and bug fixes. Overall health indicates a focused, heavily-engaged but still plagued environment with recurring runtime and API instability problems.
## Releases
**No new releases** were identified. The project's activity is entirely manifesting through open issues, PRs, and bug fixes rather than version bumps, consistent with the "Latest Releases: None" signal.
## Project Progress
- **Merged/closed PRs:** 1 PR was merged/closed recently (PR #12188, `fix(channels): keep a tool-result envelope intact when a follow-up turn follows it`, by SwenChan, closed 2026-11-28).
- **Feature/ fix advances:**
  - **#12785** – `fix(security): remediate P0/P1 audit findings across runtime, gateway, channels, providers, plugins, memory, and UI` (open, multi-domain).
  - **#12704** – `fix(providers): carry the paired tool name on recovered tool results` (open).
  - **#12784** – `feat(memory): preview native local Turso for fresh stores` (draft/design feedback, related to #12709).
  - **#12596** – `feat(browser): scope username/password and TOTP access independently` (open).
  - **#11845** – `feat(dashboard): show OpenRouter credit balance` (open).
  - **#12760** – `refactor(skills): remove the unused directory initializer` (open).
  - **#12755** – `fix(log): compare RFC 3339 timestamp bounds by instant` (open).
  - **#12777** – `chore(deps): update zip to 9.8.2` (open).
  - **#12705** – `fix(ci): stop the parallel runtime gate on Ctrl-C and refuse zero padding` (open).
- **Bug/fix-related activity:** Multiple issues mapped to fixes: #12187 (channel normalization poisoning), #12104 (OpenAI tool-result image attachments), #12767 & #12766 (MCP/health outage regressions), #12783 (PairingDialog digit cap), and #12662/#12663 (Raspberry Pi LED tools removal).
## Community Hot Topics
- **#12187 [CLOSED]** – Channel cached-turn normalization merges a user turn into a role=tool envelope, permanently poisoning the conversation on strict providers. Severity S1, workflow-blocked, last updated 2026-11-28. *Underlying need: robust normalization of cached channel turns to prevent conversation poisoning; linked by fix PR #12188.*
- **#12767 & #12766 [OPEN]** – Transient MCP failures at channel startup and gateway /health missing during MCP connections cause daemon restarts and degraded tool availability. Both flagged S2/S1 and first observed in v0.8.7. *Underlying need: MCP gateway health/liveness and MCP tool listing reliability.*
- **#11005 [OPEN]** – Stable RPC denial reasons and localized selector denials, a broader security/observability task. *Underlying need: reliable, localized RPC authorization and denial messaging.*
- **#12785 [OPEN]** – Broad security audit remediation across runtime, gateway, channels, providers, plugins, memory, and UI. *Underlying need: systemic P0/P1 audit remediation.*
- **#12783 [OPEN]** – PairingDialog still caps at 6 digits while PairingCodePolicy defaults to 32. *Underlying need: align digit limit with gateway behavior for pairing code display.*
- **#12662 / #12663 [OPEN]** – Removal of unreachable Raspberry Pi LED tools (`gpio_rpi_write`, etc.) and unused i18n/dashboard cleanup. *Underlying need: reduce dead hardware/infrastructure and improve build cleanliness.*

## Bugs & Stability
Ranked by severity and impact:

1. **S1 — Channel turn poisoning (Issue #12187)**: `normalize_cached_channel_turns()` merges a `role=user` turn into a `role=tool` envelope, permanently corrupting conversations on strict providers. Fix PR #12188 exists and closed the issue.
2. **S1/S2 — Gateway /health and MCP outage degradation (Issues #12766, #12767)**: Missing health during startup and transient MCP HTTP 429/503/connection refused leave the agent without tools until restart; both block workflow and are regressions on v0.8.7.
3. **S2 — OpenAI tool-result image attachments dropped (Issue #12104)**: Native tool results with declared image attachments are serialized as text-only `function_call_output`.
4. **S1–S2 — RPC denial reasons and localized selector denials (Issue #11005)**: Unstable RPC authorization and localized denial handling under active review/follow-up.
5. **Performance/UX — PairingDialog digit cap (Issue #12783)**: Inconsistent display length between PairingDialog (6-digit) and PairingCodePolicy (32-digit).

**Fixes in progress:** PRs #12188, #12704, #12785, #12755, #12760, #12705, #12663, #12615, #12617, #12637, #12782, #12462, #12777, #12784, #12596, etc. indicate a concentrated fix effort underway across security, stability, and build hygiene.

## Feature Requests & Roadmap Signals
- **Local Turso backend for fresh stores** (PR #12784) — preview native local storage backend; pending design feedback and dependency policy concerns.
- **Browser voice/OIDC for session access** (PR #12459) — enables Browser Voice/Audio in fresh browsers without device pairing; blocked on `features.config`/`features.chat`.
- **Desktop computer-use protocol/spike** (Issue #11015) — track/reference implementation for local desktop applications.
- **Goal commands to RPC/ZeroCode** (PR #11884) — proposal 7/12; migration-test corrections for two assertions.
- **OpenRouter credit balance dashboard** (PR #11845) — expose credit balances via authenticated UI.
- **TOTP/username-scoped browser grants** (PR #12596) — independent grants and operator permissions.
- **RPC Goal command exposure** (PR #12188-adjacent work, #11884) — stakeholder-requested RPC integration.

## User Feedback Summary
- **Conversation poisoning / critical reliability gaps**: Users report that channel cached-turn normalization can permanently poison conversations on strict providers, and MCP/health outages cause agents to lose tools and restart the daemon. This suggests high-tolerance demand for reliable, poison-resistant channel handling and resilient gateway health.
- **Credential and access isolation concerns**: Browser access (username/password, TOTP, voice), OpenRouter credit display, and dashboard OIDC features indicate users seek explicit, granular control over credential scope, provider visibility, and auditability.
- **Infrastructure/cleanliness feedback**: Multiple cleanup requests (unused initializers, dead Raspberry Pi tools, i18n keys, unused dashboard files) signal users value stable builds, minimal dead code, and improved tool surface hygiene.
- **UX consistency issues**: Pairing digit limits appear inconsistent across dialogs and policy; users likely want a single, predictable pairing-code presentation model.

## Backlog Watch
- **S1 security remediation** (`#11005`, `#12785`): Stable RPC denial reasons, localized selector denials, and a broad P0/P1 audit remediation remain open and linked to high-risk areas; requires maintainer attention to close the remaining denial and audit threads.
- **MCP reliability** (`#12767`, `#12766`): Transient MCP failures and missing /health during startup are regressions surfacing in v0.8.7; need quick remediation or added resilience to MCP lifecycle.
- **Runtime build hygiene** (`#12615`, `#12760`): Unreachable source files across crates are an ongoing cost; removing dead initializers and stale dependencies is high-value cleanup.
- **Hardware tool cleanup** (`#12662`, `#12663`): Removing unreachable Raspberry Pi LED tools and expanding i18n/tool cleanup are lengthy but high-value refactors due to time pressure.

---

**Overall assessment:** ZeroClaw is executing a large, multi-faceted activity cycle focused on security hardening, stability bug fixes, and build hygiene, with meaningful PR throughput and several high-severity issues actively being addressed. The fastest path to clear stability risk appears to be resolving the channel-normalization poisoning (#12187) and MCP/gateway health regressions (#12766, #12767), alongside consolidating the broader P0/P1 audit backlog.

</details>

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*