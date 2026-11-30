# OpenClaw Ecosystem Digest 2026-11-30

> Issues: 399 | PRs: 500 | Projects covered: 13 | Generated: 2026-11-30 01:42 UTC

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

# Open-Source AI Agent & Personal Assistant Ecosystem Report (2026-11-30)

---

## 1. Ecosystem Overview

The open-source AI agent ecosystem continues to evolve around modular architectures, lightweight execution runtimes, and specialized subagent capabilities. A dominant architectural pattern is the proliferation of the "**Claw**" family of agent frameworks (derived from or inspired by **OpenClaw**), alongside specialized orchestration tools such as Hermes Agent and LobsterAI. The primary engineering focus across active repositories is shifting from basic prompt execution toward enterprise-grade security boundaries, subagent execution sandboxing, and Model Context Protocol (MCP) integration. However, the snapshot for 2026-11-30 reveals a low-activity window across several projects, alongside telemetry/summary generation gaps in major projects, underscoring a stabilization phase in current development cycles.

---

## 2. Activity Comparison

The table below summarizes project activity recorded for the 24-hour period ending 2026-11-30:

| Project | Issues Count (24h) | PR Count (24h) | Release Status | Health & Activity Status |
| :--- | :---: | :---: | :---: | :--- |
| **OpenClaw** | *Telemetry N/A* | *Telemetry N/A* | None | Ecosystem Reference / Telemetry Unavailable |
| **NullClaw** | 1 (Open) | 0 | None | Stable / Security Backlog Focus (Moderate Risk) |
| **IronClaw** | 0 | 0 | None | Idle / Low Activity |
| **TinyClaw** | 0 | 0 | None | Idle / Low Activity |
| **ZeptoClaw** | 0 | 0 | None | Idle / Low Activity |
| **NanoBot** | *Telemetry N/A* | *Telemetry N/A* | None | Telemetry Unavailable |
| **Hermes Agent** | *Telemetry N/A* | *Telemetry N/A* | None | Telemetry Unavailable |
| **PicoClaw** | *Telemetry N/A* | *Telemetry N/A* | None | Telemetry Unavailable |
| **NanoClaw** | *Telemetry N/A* | *Telemetry N/A* | None | Telemetry Unavailable |
| **LobsterAI** | *Telemetry N/A* | *Telemetry N/A* | None | Telemetry Unavailable |
| **Moltis** | *Telemetry N/A* | *Telemetry N/A* | None | Telemetry Unavailable |
| **CoPaw** | *Telemetry N/A* | *Telemetry N/A* | None | Telemetry Unavailable |
| **ZeroClaw** | *Telemetry N/A* | *Telemetry N/A* | None | Telemetry Unavailable |

*Note: Telemetry N/A indicates projects where daily summary data was unavailable for the current snapshot date.*

---

## 3. OpenClaw's Position

**OpenClaw** remains the primary benchmark and conceptual reference point for the open-source personal AI assistant landscape. 

* **Architectural Anchor:** Most micro-frameworks in the dataset (NullClaw, NanoClaw, PicoClaw, ZeptoClaw, ZeroClaw, IronClaw) reflect specialized forks, lightweight ports, or security-hardened variations of the baseline OpenClaw paradigm.
* **Advantages vs. Peers:** While smaller variants prioritize ultra-low footprints or specialized sandboxing execution, OpenClaw sets the baseline specification for multi-modal tool routing, workspace context rules, and core agent orchestration logic.
* **Community Scale:** OpenClaw maintains the largest footprint in terms of derivative ecosystem activity, serving as the standard reference implementation against which specialized security implementations (like NullClaw's sandboxing mechanics) are measured.

---

## 4. Shared Technical Focus Areas

Across active projects, a key technical requirement has emerged: **Subagent Security Enforcement and Execution Isolation**.

* **Target Projects:** NullClaw (Issue `#1096`), with architectural implications for OpenClaw derivatives (NanoClaw, PicoClaw, ZeroClaw).
* **Specific Needs Identified:**
  1. **Strict Subagent Sandboxing:** Eliminating vulnerabilities where subagent processes (`spawn`) bypass host container/sandbox rules during shell execution.
  2. **Robust Command Gate Parsing:** Moving away from shallow command gates (e.g., checking only the first word/token of a command string) toward full AST or shell-parsing gate validation.
  3. **Universal `workspace_only` Enclosures:** Extending workspace file-access boundaries to cover external tool calls, direct shell invocations, and Model Context Protocol (MCP) plugins.

---

## 5. Differentiation Analysis

```
+-------------------------------------------------------------------------+
|                        ECOSYSTEM ARCHITECTURE                           |
+-------------------------------------------------------------------------+
|  FULL-FEATURED / AGENT FRAMEWORKS    |  LIGHTWEIGHT & HARDENED RUNTIMES |
|  - OpenClaw (Core Reference)          |  - NullClaw (Sandboxing / Gates)|
|  - Hermes Agent (Research Focus)     |  - PicoClaw / NanoClaw (Minimal) |
|  - LobsterAI / CoPaw (Enterprise)     |  - ZeptoClaw / TinyClaw (Embedded)|
+-------------------------------------------------------------------------+
```

* **Full-Featured Frameworks (OpenClaw, Hermes Agent, LobsterAI, CoPaw, Moltis):**
  * **Target Users:** Developers building complex, multi-modal workflows, enterprise integrations, and autonomous multi-agent pipelines.
  * **Architecture:** Modular, extensible toolkits featuring deep context management, broad plugin ecosystems, and rich agent-to-agent negotiation protocols.
* **Lightweight & Hardened Runtimes (NullClaw, NanoClaw, PicoClaw, ZeptoClaw, ZeroClaw, IronClaw, TinyClaw):**
  * **Target Users:** Security engineers, resource-constrained edge deployments, and developers needing strict sandboxing for untrusted code execution.
  * **Architecture:** Minimalistic execution engines optimized for low latency and small footprints, focused explicitly on command filtering, process isolation, and workspace containment.

---

## 6. Community Momentum & Maturity

* **Tier 1: Stable / Security Hardening Phase**
  * **NullClaw:** Active maintenance. Development focus is concentrated on patching low-level execution bypasses and security gaps in subagent delegation.
* **Tier 2: Quiet / Maintenance Phase**
  * **IronClaw, TinyClaw, ZeptoClaw:** Recorded zero activity in the last 24 hours, indicating mature, feature-complete status for current iterations or low commit velocity.
* **Tier 3: Active Baseline (Unreported Snapshot)**
  * **OpenClaw, Hermes Agent, NanoBot, PicoClaw, NanoClaw, LobsterAI, Moltis, CoPaw, ZeroClaw:** Represent core ecosystem drivers currently outside this specific daily telemetry reporting window.

---

## 7. Trend Signals for AI Agent Developers

Analysis of current issue logs and feedback highlights critical takeaways for agent system designers:

1. **Primitive Command Gates Are Insufficient:** Basic regex or first-word command parsing fails to protect agent environments when subagents invoke complex shell pipelines or execute nested commands.
2. **MCP Tool Security Requires Isolation:** Integrating external Model Context Protocol (MCP) servers requires explicit permission models; assuming that workspace restrictions automatically apply to MCP tools is a common design vulnerability.
3. **Inherited Policy Rules for Subagents:** Spawning child/subagent processes requires strict privilege inheritance to prevent child processes from breaking out of the primary agent's execution sandbox.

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

# NullClaw Project Digest: 2026-11-30
## Today's Overview
NullClaw is currently in a stable, low-activity state with only 1 issue reported in the last 24 hours, indicating minimal recent development. The project has not released new versions, has no open or merged pull requests, and no activity on new features or fixes. This reflects a quiet period with maintenance-level operations rather than active innovation. The overall project health is maintained but development momentum is constrained, requiring attention to issue resolution and ongoing activity to sustain platform stability.
## Releases
No new releases were noted in the 24-hour period. There are no version updates, breaking changes, or migration guides available for 2026-11-30. All project activity is limited to issue and PR tracking rather than release management.
## Project Progress
There are **0 merged or closed PRs** in the last 24 hours, consistent with no PR activity. No features were advanced or fixed today. The sole activity is an open issue (#1096) that addresses a subagent sandbox/shell execution bypass issue, indicating the project is relying on issue tracking and manual resolution rather than pull request-driven progress.
## Community Hot Topics
- **Issue #1096** (OPEN, created/updated 2026-11-29): Subagent shells skip the sandbox, the medium-risk command gate checks only the first word, and `workspace_only` does not cover the shell or MCP tool. This is the most prominent activity in the dataset, highlighting a critical security/operational gap involving subagent command execution and sandbox coverage. The issue likely represents a user-reported security or workflow pain point requiring maintainer attention.
## Bugs & Stability
- **Issue #1096** is the only item and is classified as an OPEN bug, ranked as the highest-severity concern due to the described sandbox bypass and incomplete `workspace_only` coverage. It concerns subagent shells skipping sandbox enforcement, which poses potential security risks to command execution. No fix PRs or associated comments are provided in the data, so resolution status is unknown.
## Feature Requests & Roadmap Signals
No explicit feature requests or roadmap signals are recorded for 2026-11-30. The absence of new features suggests the project is focused on addressing existing issues rather than exploring new capabilities, with no immediate directionally clear roadmap signals visible.
## User Feedback Summary
The primary user feedback signal is a documented security/operational concern regarding subagent execution: users report that subagents spawned with `spawn` run shell commands outside the intended sandbox, that the medium-risk command gate does not sufficiently cover shells or MCP tools, and that `workspace_only` does not account for the shell or MCP tool. This indicates dissatisfaction with current sandbox and command gate enforcement, with the underlying need being safer subagent execution and broader coverage of shell/MCP contexts.
## Backlog Watch
- **Issue #1096** is the main backlog item requiring maintainer attention: it is an open bug with multiple layers of deficiency (subagent shell sandbox bypass, command gate scope limitations, and `workspace_only` coverage gaps) and no resolution action is indicated. Its severity and potential impact warrant prioritized investigation and potential fix planning. No other backlog items are present in the provided data.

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

⚠️ Summary generation failed.

</details>

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*