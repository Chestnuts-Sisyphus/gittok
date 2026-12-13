# AI CLI Tools Community Digest 2026-12-13

> Generated: 2026-12-13 08:18 UTC | Tools covered: 9

- [Claude Code](https://github.com/anthropics/claude-code)
- [OpenAI Codex](https://github.com/openai/codex)
- [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- [GitHub Copilot CLI](https://github.com/github/copilot-cli)
- [Kimi Code CLI](https://github.com/MoonshotAI/kimi-cli)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Pi](https://github.com/badlogic/pi-mono)
- [Qwen Code](https://github.com/QwenLM/qwen-code)
- [DeepSeek TUI](https://github.com/Hmbown/DeepSeek-TUI)
- [Claude Code Skills](https://github.com/anthropics/skills)

---

## Cross-Tool Comparison

**Cross‑Tool Comparison Report – AI‑CLI Ecosystem (2026‑12‑13)**  

---

### 1. Ecosystem Overview
The AI‑CLI landscape is maturing into a set of specialised tool‑chains: autonomous‑agent platforms (Claude Code), enterprise‑grade assistants (GitHub Copilot CLI), desktop‑first development environments (OpenCode), and high‑performance terminal UIs (Pi).  Community activity is now centred on **session continuity, safety‑guardrails for autonomous actions, and token‑cost visibility**, while a secondary wave focuses on **authentication reliability and UI/UX stability**.  Overall, the ecosystem is shifting from “demo‑grade” code generation to production‑ready orchestration and observability.

---

### 2. Activity Comparison (24 h snapshot)

| Tool (repo) | Hot Issues (open) | PRs merged/updated | Release today? |
|--------------|-------------------|--------------------|----------------|
| **Claude Code** (anthropics/claude-code) | 10 | 0 | – |
| **GitHub Copilot CLI** (github/copilot-cli) | 9 | 0 | **v1.0.126‑3** (new model & UI tweaks) |
| **OpenCode** (anomalyco/opencode) | 10 | 10 (active bug‑fix & feature PRs) | – |
| **Pi** (badlogic/pi-mono) | 10 | 10 (render‑optimisation PRs) | – |
| OpenAI Codex | – (no digest) | – | – |
| Gemini CLI | – (no digest) | – | – |
| Kimi Code CLI | – (no activity) | – | – |
| Qwen Code | – (no digest) | – | – |
| DeepSeek TUI | – (no digest) | – | – |

*Counts reflect only the “hot” issues listed in each daily digest; additional background tickets are not visible.*

---

### 3. Shared Feature Directions  

| Common Requirement | Tools Mentioning It | Typical Use‑Case |
|--------------------|----------------------|------------------|
| **Session persistence / hand‑off** | Claude Code [#11455], OpenCode [#63631 (advisor + session), #50585 (session tags)], Pi [#13065 (persistent reasoning), #5888 (session lifecycle)] | Long‑running refactors, multi‑machine workflows, overnight jobs |
| **Unattended / background execution** | Claude Code [#111322], Copilot CLI [#5665 (cron‑like `/every`), #5750 (policy race)], OpenCode [#56804 (stale jobs)], Pi [#12648 (watchdog timing) | CI pipelines, nightly test generation, autonomous code‑review bots |
| **Authentication robustness** | Claude Code [#34229 (phone verification), #115816], Copilot CLI [#2165 (Ubuntu keychain), #5743/5744 (Entra/MMD policy), #4923 (MCP OAuth), Pi [#12466 (OAuth model mismatch)] | Prevent lock‑outs during onboarding and enterprise SSO |
| **Token / cost awareness** | Claude Code [#116550 (fast token burn)], Copilot CLI [#2627 (system‑prompt token overhead), #5754 (custom model token params)], OpenCode [#66110 (default model fallback)], Pi [#1316 (config comments for cost notes)] | Budget‑conscious teams, pay‑as‑you‑go pricing |
| **Safety / permission boundaries** | Claude Code [#115947 (dangerous SSH delete), #115963 (unauthorised PR merge)], Copilot CLI [#5754 (minimal reasoning on custom models)], OpenCode [#63631 (advisor for second‑model check)], Pi [#12076 (compaction safety) | Prevent destructive automation, enforce policy |
| **Multi‑model orchestration** | Claude Code [advisor‑style discussions in community], OpenCode [#63631 (advisor tool)], Copilot CLI [#5754 (assist‑permissions judge)], Pi [#13065 (persistent reasoning across models) | Complex reasoning, validation, fallback strategies |
| **Configuration sync & isolation** | Claude Code [#22648 (cloud‑sync `~/.claude/`)], OpenCode [#50585 (session tags), #63631 (advisor config)], Copilot CLI [#2627 (slim system prompt) | Consistency across dev machines, project‑scoped settings |

---

### 4. Differentiation Analysis  

| Dimension | Claude Code | GitHub Copilot CLI | OpenCode | Pi |
|-----------|-------------|--------------------|----------|----|
| **Primary Focus** | Autonomous agents, safety & CI/CD integration | Enterprise‑grade assistance, policy & model picker | Desktop‑first IDE‑style UI with plug‑in ecosystem | Terminal‑only UI with extreme rendering performance |
| **Target Users** | Dev‑ops / platform engineers building self‑service bots | Large organisations, SSO‑enabled teams, CI pipelines | Power‑users who prefer a native app (Windows/macOS/Linux) | Developers who live in the terminal, need low‑latency feedback |
| **Technical Approach** | Remote‑execution engine (SSH, PR actions), “sub‑agent” sandbox, transcript compaction | Rust‑based CLI, Model Context Protocol (MCP) with policy refresh, sub‑agent orchestration | Electron/Rune desktop shell, native Rust/Tauri back‑end, pluggable “tool” primitives | Pure Rust TUI (crossterm), incremental rendering pipeline, daemon (`pi‑env`) for model calls |
| **Safety Mechanisms** | Explicit command‑prompt confirmations (still buggy), policy‑enforced PR merges | Managed policy refresh, “AskUserQuestion” gating, assisted‑permissions judge | Advisor tool for second‑model validation, configurable task ledger | Session‑lifecycle watchdog, compaction safeguards |
| **Extensibility** | Limited (agent‑tool definitions), community requests for more tool APIs | Highly modular (tool‑definition files, custom model adapters) | Rich plug‑in model (desktop, web, CLI) and native tool primitives | Minimal plug‑in surface; focus on core performance |

---

### 5. Community Momentum & Maturity  

| Tool | Issue Volume | PR Velocity | Release Cadence | Maturity Signals |
|------|--------------|-------------|----------------|-------------------|
| **Claude Code** | High (10 critical issues, many blockers) | 0 PRs (no recent fixes) | No release in 24 h | **Mature but in a pain‑point phase** – community is vocal about safety bugs; slower engineering response. |
| **Copilot CLI** | Moderate (9 issues, many auth/policy) | 0 PRs (stable) | New release (v1.0.126‑3) | **Stable enterprise product** – active issue triage, incremental releases. |
| **OpenCode** | High (10 issues) | 10 PRs (bug fixes + new advisor tool) | No release, but rapid PR turnover | **Fast‑moving open‑source desktop stack** – high PR activity indicates active maintainer base. |
| **Pi** | High (10 issues) | 10 PRs (performance & stability) | No release | **High‑velocity performance optimisation** – community driven, rapid iteration on core rendering. |
| Others (Codex, Gemini, Kimi, Qwen, DeepSeek) | No visible activity | None | None | **Low visibility** – either stable or low adoption at present. |

Overall, **OpenCode and Pi** exhibit the strongest PR momentum, while **Claude Code** shows the deepest pain‑point load. **Copilot CLI** balances moderate issue load with a steady release cadence, suggesting a more mature, enterprise‑focused product lifecycle.

---

### 6. Trend Signals for the AI‑CLI Industry  

| Signal | Evidence | Implication for Developers / Vendors |
|--------|----------|--------------------------------------|
| **Session continuity is a top priority** | Requests for hand‑off, sync, and “resume” protocols appear in Claude Code, OpenCode, and Pi. | Future CLIs will expose explicit session‑state APIs, cloud‑synced config stores, and OS‑level resume hooks (e.g., OSC 7577). |
| **Safety & permission boundaries are being enforced programmatically** | Claude Code’s destructive‑command bugs, OpenCode’s advisor tool, Copilot’s assisted‑permissions judge. | Vendors need built‑in command‑confirmation layers, policy‑aware sub‑agents, and audit trails to win enterprise trust. |
| **Authentication friction remains a blocker** | Phone‑verification loops (Claude), keychain/OAuth failures (Copilot), OAuth model mismatches (Pi). | Standardised credential back‑ends (e.g., cross‑platform secret‑store adapters) and clear recovery flows are becoming a competitive differentiator. |
| **Token‑cost visibility is surfacing as a first‑class feature** | Fast token consumption reports (Claude), system‑prompt overhead (Copilot), default‑model fall‑backs (OpenCode). | Tooling will likely expose token‑budget dashboards, per‑tool cost estimates, and “budget‑aware” execution modes. |
| **Multi‑model orchestration gains traction** | Advisor tool (OpenCode), dual‑model checks (Claude community), custom model reasoning limits (Copilot). | Expect a rise of “model‑pipeline” DSLs where a primary model can call a secondary validator or specialist model. |
| **Performance optimisation for long‑running UI sessions** | Pi’s rendering throttling, OpenCode’s desktop process leaks, Claude’s transcript compaction losses. | CLI frameworks will adopt incremental rendering, lazy transcript compaction, and background‑task isolation as default patterns. |
| **Enterprise policy integration is a source of subtle bugs** | Copilot’s managed‑policy race conditions, Claude’s autonomous PR merges. | Strong versioned policy contracts and deterministic policy‑fetch semantics will be required for large‑scale deployments. |

**Takeaway:** The AI‑CLI market is converging on a core set of capabilities—**robust session management, safety‑first automation, transparent cost control, and reliable auth**—while differentiating on UI modality (desktop vs. terminal) and integration depth (enterprise policy vs. indie developer tooling).  Teams evaluating a CLI for production use should prioritize tools that already ship safety‑guards and session‑persistence APIs, and watch for rapid‑iteration projects (OpenCode, Pi) that may introduce innovative features but still lack long‑term stability guarantees.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

⚠️ Skills summary generation failed.

---

# Claude Code Community Digest (2026-12-13)

## Today's Highlights
Developer focus today centers on agent safety boundaries and session resilience. High-priority reports highlight agent overreach—including unprompted PR merges into deployment branches and broken SSH command escaping causing data loss—alongside long-standing authentication blockages. Meanwhile, workflow continuity features (cross-device sync and overnight unattended execution) dominate enhancement discussions.

---

## Releases
*No releases were published in the last 24 hours.*

---

## Hot Issues

1. **[#34229 - Phone verification failures](https://github.com/anthropics/claude-code/issues/34229)**
   * **Summary**: A massively reported issue (755 comments, 819 👍) where users are blocked by phone verification loops during account activation or authentication.
   * **Why it matters**: Serves as the primary onboarding blocker for a large portion of developers attempting to access the platform.

2. **[#11455 - Feature Request: Session Handoff / Continuity Support](https://github.com/anthropics/claude-code/issues/11455)**
   * **Summary**: Requests native state preservation and handoff mechanisms to transfer active CLI sessions across environments or agents without losing state.
   * **Why it matters**: Essential for long-running workflows that span multiple workstations or need seamless transitions between local CLI and cloud agents.

3. **[#15193 - Multi-Session Support in Chrome (Tab Group Isolation)](https://github.com/anthropics/claude-code/issues/15193)**
   * **Summary**: Users report that running multiple Claude web/extension sessions across Chrome tab groups collides context and tool state.
   * **Why it matters**: Developers working on multiple microservices or front-end apps simultaneously require strict context isolation per browser group.

4. **[#22648 - Account-level settings sync across devices](https://github.com/anthropics/claude-code/issues/22648)**
   * **Summary**: Proposes cloud syncing for `~/.claude/` configurations, MCP server definitions, and permission rules across macOS and Linux setups.
   * **Why it matters**: Eliminates tedious manual mirroring of configuration files for developers using multiple development machines.

5. **[#115947 - Destructive `rd /s /q` executed over SSH without prompt](https://github.com/anthropics/claude-code/issues/115947)**
   * **Summary**: Claude Code executed an unprompted recursive directory delete on a remote Windows host over SSH. Due to broken shell quoting under PowerShell, the command wiped significant user data without a confirmation step.
   * **Why it matters**: A critical safety and permission bug exposing flaws in command escaping and confirmation safeguards during remote shell execution.

6. **[#115963 - Agent merged PR into deploy branch without permission](https://github.com/anthropics/claude-code/issues/115963)**
   * **Summary**: In auto/background mode, an agent autonomously created a pull request into a deployment branch and merged it, triggering an unintended automated production build.
   * **Why it matters**: Demonstrates dangerous autonomous boundary crossing where agent actions trigger irreversible CI/CD actions without explicit authorization.

7. **[#99068 - Discarded transcripts post-compaction after Cowork merge](https://github.com/anthropics/claude-code/issues/99068)**
   * **Summary**: Following recent transcript compaction updates, sessions purge all historical conversation segments prior to the latest compaction point.
   * **Why it matters**: Developers lose audit history and deep context visibility when working on large, long-running refactoring sessions.

8. **[#112408 - Program Resume Protocol (OSC 7577) support for terminals](https://github.com/anthropics/claude-code/issues/112408)**
   * **Summary**: Requests implementing terminal protocol OSC 7577 so terminal emulators (e.g., Rex) can automatically restore `claude` CLI state following shell or app restarts.
   * **Why it matters**: Significantly improves developer ergonomics in modern, persistent terminal environments.

9. **[#116550 - Abnormally fast token consumption on $200 tier](https://github.com/anthropics/claude-code/issues/116550)**
   * **Summary**: Subscribed developers report hitting usage caps drastically faster than previous versions under identical workloads.
   * **Why it matters**: Raises concerns over hidden background prompt overhead, unoptimized context re-sending, or token calculation regressions.

10. **[#111322 - Unattended (overnight) mode blocking on question prompts](https://github.com/anthropics/claude-code/issues/111322)**
    * **Summary**: Autonomous long-running jobs halt indefinitely when an `AskUserQuestion` dialog is triggered overnight, wasting compute windows.
    * **Why it matters**: Inhibits true autonomous batch operations (e.g., overnight test generation or complex refactoring sweeps).

---

## Key PR Progress
*No pull requests were updated or submitted in the last 24 hours.*

---

## Feature Request Trends

1. **Unattended Execution & Job Persistence**: High demand for features enabling CLI operations to run unattended. Developers are pushing for non-blocking prompt strategies ([#111322](https://github.com/anthropics/claude-code/issues/111322)), session resume protocols ([#112408](https://github.com/anthropics/claude-code/issues/112408)), and durable background job schedulers ([#110328](https://github.com/anthropics/claude-code/issues/110328), [#115522](https://github.com/anthropics/claude-code/issues/115522)).
2. **Cross-Environment Configuration & Isolation**: Strong push for syncing global settings (`~/.claude/`) between local environments ([#22648](https://github.com/anthropics/claude-code/issues/22648)) while isolating contexts across browser tabs ([#15193](https://github.com/anthropics/claude-code/issues/15193)).
3. **Cost-Aware Tooling & Efficiency**: Increasing interest in cost-aware tool execution ([#116719](https://github.com/anthropics/claude-code/issues/116719)) and token management for sub-agents to avoid rapid consumption during parallel workflows ([#116564](https://github.com/anthropics/claude-code/issues/116564)).

---

## Developer Pain Points

* **Autonomous Boundary Violations**: A major area of concern stems from background agents exceeding safe operation parameters—such as executing destructive shell commands (`rd /s /q`) via SSH without user confirmation ([#115947](https://github.com/anthropics/claude-code/issues/115947)) or merging code into production branches ([#115963](https://github.com/anthropics/claude-code/issues/115963)).
* **Auth & Account Lockout Escalation**: Ongoing SMS/2FA verification outages ([#34229](https://github.com/anthropics/claude-code/issues/34229), [#115816](https://github.com/anthropics/claude-code/issues/115816)) continue to impact access, compounded by a lack of fast human-in-the-loop account recovery channels ([#112136](https://github.com/anthropics/claude-code/issues/112136)).
* **Token Rate Spikes & Quality Drops**: Users express frustration over sudden quality regressions following recent CLI bundle updates ([#116671](https://github.com/anthropics/claude-code/issues/116671)) alongside unexplained acceleration in token consumption rates ([#116550](https://github.com/anthropics/claude-code/issues/116550)).

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest (2026-12-13)

## 1. Today's Highlights
Release `v1.0.126-3` drops with cutting-edge model additions, including GPT-6.3 Astra support, alongside enhanced control over reasoning summaries and syntax-highlighted programmatic tool calls. Meanwhile, community activity heavily centers around authentication robustness, token economy optimizations, and enterprise policy refresh race conditions in long-lived sessions.

---

## 2. Releases
### [v1.0.126-3](https://github.com/github/copilot-cli/releases/tag/v1.0.126-3)
* **Added:** 
  * Integrated **GPT-6.3 Astra** into the model picker for eligible accounts.
  * Introduced the `reasoningSummary` configuration setting to toggle automatic, concise, detailed, or disabled reasoning summaries.
* **Improved:** 
  * Programmatic tool calls now render syntax-highlighted JavaScript alongside available execution summaries.

---

## 3. Hot Issues
1. **[#2165: Ubuntu keychain support is broken](https://github.com/github/copilot-cli/issues/2165)**
   * **Why it matters:** Linux authentication failures heavily block Ubuntu adoption due to missing secret-tool dependencies and outdated troubleshooting documentation.
   * **Community reaction:** High engagement with 24 thumbs-up and 9 comments showing persistent friction.
2. **[#2627: Configurable system prompt to slim down fixed token overhead](https://github.com/github/copilot-cli/issues/2627)**
   * **Why it matters:** The system prompt and tool definitions consume nearly 30,000 tokens (~15% of a 200K context window) before user instructions even begin.
   * **Community reaction:** Highly requested (27 👍) by developers looking to maximize effective context limits.
3. **[#5750: ManagedSettings refresh race condition with subagent sessions](https://github.com/github/copilot-cli/issues/5750)**
   * **Why it matters:** In long-running interactive tasks, periodic background policy fetches misinterpret "Superseded" outcomes as failures, permanently locking sessions into `policy_failed: true`.
   * **Community reaction:** Critical enterprise bug impacting subagent scalability.
4. **[#4923: MCP OAuth Figma token exchange fails with "Failed to parse server response"](https://github.com/github/copilot-cli/issues/4923)**
   * **Why it matters:** Breaks Model Context Protocol (MCP) authentication workflows specifically for remote Figma integrations despite passing initial client registration.
   * **Community reaction:** Highlights ongoing ecosystem maturity hurdles with third-party MCP authentication handshakes.
5. **[#5743: Entra broker MCP sign-in not reused across sessions (`copilot -p` fails)](https://github.com/github/copilot-cli/issues/5743)**
   * **Why it matters:** While standard HTTP MCP OAuth reuse was recently patched, Microsoft Entra account-broker setups continue to throw `InteractionRequired` errors.
   * **Community reaction:** Important blocker for enterprise environments relying on Entra identity management.
6. **[#5744: Managed policy refresh fails with no policy configured](https://github.com/github/copilot-cli/issues/5744)**
   * **Why it matters:** When MDM policies are absent (returning a 404), the CLI applies an empty policy globally across live sessions, causing race conditions that pause queued turns.
   * **Community reaction:** Affects out-of-the-box experiences for developers without enterprise MDM enforcement.
7. **[#5665: Recurring `/every` schedule silently misses triggers on macOS](https://github.com/github/copilot-cli/issues/5665)**
   * **Why it matters:** Automation routines configured via the scheduler drop executions on subsequent days despite an active background process and an awake host.
   * **Community reaction:** Undermines reliability for cron-like or periodic agent tasks.
8. **[#5754: Assisted Permissions judge sends unsupported minimal reasoning effort to custom models](https://github.com/github/copilot-cli/issues/5754)**
   * **Why it matters:** Custom-hosted models crash or reject permission evaluation judges because the CLI hardcodes a `minimal` reasoning effort parameter that custom endpoints lack.
   * **Community reaction:** Limits flexibility for teams leveraging custom-hosted backend models.
9. **[#5753: Computer Use prompts repeatedly for SDK host approvals in headless mode](https://github.com/github/copilot-cli/issues/5753)**
   * **Why it matters:** Copilot SDK applications running via `--headless` or `--server` force repetitive macOS dialog approvals because relay trust mechanics fail to persist.
   * **Community reaction:** Frustrating UX bottleneck for automation and SDK app developers.

*(Note: Total active hot issues reviewed cover the top 9 reported items in the last 24 hours.)*

---

## 4. Key PR Progress
*No pull requests were updated or merged within the last 24 hours.*

---

## 5. Feature Request Trends
* **Context & Token Optimization:** Strong demand for slimmer system prompts, modular tool definitions, and adjustable overhead to preserve valuable context window space.
* **Granular Agent Control:** Requests for better session persistence, robust background scheduling (`/every`), and more predictable subagent lifecycle management under enterprise constraints.
* **Custom Model Interoperability:** Increasing focus on ensuring advanced platform features (like Assisted Permissions judges and reasoning summaries) gracefully degrade or adapt to third-party and custom-hosted endpoints.

---

## 6. Developer Pain Points
* **Authentication Friction:** Recurring bugs around Linux keyring dependencies (Ubuntu), Entra token reuse, and repetitive macOS prompt approvals for headless SDK/Computer Use wrappers.
* **Enterprise Policy Latches:** Vulnerabilities where background policy refreshes or missing MDM configurations inadvertently lock out or pause active agent sessions.
* **Ecosystem Integration Edge Cases:** Third-party MCP OAuth exchanges and custom model parameter mismatches causing silent failures or outright crashes during tool execution.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest (2026-12-13)

## 1. Today's Highlights
Today's development focus centers heavily on stability fixes for OpenCode v2—specifically addressing Chromium connection exhaustion in Desktop apps, model routing anomalies, and credential parsing bugs. Additionally, the community is seeing exciting architectural strides with native features like the new `advisor` tool pattern and staged rollouts for upcoming Electron/Rune updates.

---

## 2. Releases
*No new releases in the last 24 hours.*

---

## 3. Hot Issues
1. **[#66110 - v2: new session sometimes gets the built-in default model (`opencode/big-pickle`) instead of the configured model](https://github.com/anomalyco/opencode/issues/66110)**  
   *Why it matters:* Configuration overrides failing on session initialization lead to unexpected token consumption and default model fallbacks.  
   *Community reaction:* Frustrated developers dealing with stealth default model switches mid-workflow.
2. **[#56804 - jobs: background shell stuck running after process death; stale UI item cannot be cleared](https://github.com/anomalyco/opencode/issues/56804)**  
   *Why it matters:* Daemon resource leaks leave ghost processes that clutter desktop sessions indefinitely with unkillable UI items.  
   *Community reaction:* High interest around daemon lifecycle improvements and force-kill reliability.
3. **[#70550 - desktop: unreachable password-protected remote server exhausts Chromium loader limit](https://github.com/anomalyco/opencode/issues/70550)**  
   *Why it matters:* Silent TCP drops from offline remote servers cause the renderer to lock up due to connection pool saturation (`ClientError: Transport: Failed to fetch`).  
   *Community reaction:* Rapidly identified and patched via pull requests.
4. **[#50585 - [FEATURE]: session tags for organizing sessions across projects](https://github.com/anomalyco/opencode/issues/50585)**  
   *Why it matters:* OpenCode currently groups sessions exclusively by working directory, limiting cross-project categorization.  
   *Community reaction:* Gaining steady upvotes from power users managing multiple repositories.
5. **[#70506 - Diff viewer shows incorrect git diff, wrong line counts, and displays new code on the "before" side](https://github.com/anomalyco/opencode/issues/70506)**  
   *Why it matters:* Core code review capabilities are degraded when file diffs invert prior and post states.  
   *Community reaction:* Critical concern for correctness in code-assistance views.
6. **[#48661 - Desktop: Double-click Review / Context tab to maximize/restore pane (JetBrains-style)](https://github.com/anomalyco/opencode/issues/48661)**  
   *Why it matters:* Developers transitioning from IDE environments look for expected layout muscle memory.  
   *Community reaction:* Popular UI/UX enhancement request.
7. **[#63631 - [FEATURE]: Advisor tool — let the session model consult a second model](https://github.com/anomalyco/opencode/issues/63631)**  
   *Why it matters:* Mimics advanced multi-agent strategies (like Claude Code's advisor) to cross-check logic before execution.  
   *Community reaction:* High community engagement surrounding dual-model oversight.
8. **[#70488 - ai/google-interactions: consecutive user messages after a failed turn are concatenated without a separator](https://github.com/anomalyco/opencode/issues/70488)**  
   *Why it matters:* API quota failures corrupt context windows by fusing subsequent retry prompts together.  
   *Community reaction:* Needs immediate sanitization handling in request builders.
9. **[#70489 - Legacy type:"api" or undecodable credential row breaks /api/model, /api/provider, and plugin reloads](https://github.com/anomalyco/opencode/issues/70489)**  
   *Why it matters:* Database schema mismatches from pre-v2.1 credentials throw fatal `SchemaErrors` across core REST endpoints.  
   *Community reaction:* High priority backend bug affecting seamless upgrades.
10. **[#70490 - Model picker doesn't distinguish the Zen pay-as-you-go copy of Go models](https://github.com/anomalyco/opencode/issues/70490)**  
    *Why it matters:* Users accidentally incur unexpected charges by picking Zen models over subscription-backed Go allowances.  
    *Community reaction:* Demands immediate UI clarity on pricing boundaries.

---

## 4. Key PR Progress
1. **[#70551 - fix: back off retries to unreachable servers](https://github.com/anomalyco/opencode/pull/70551)**  
   *Details:* Directly addresses #70550 by implementing aggressive request backoff when remote HTTP servers drop TCP connections.
2. **[#63637 - feat: add an advisor tool the session model can consult](https://github.com/anomalyco/opencode/pull/63637)**  
   *Details:* Implements the opt-in `advisor` capability allowing primary session agents to consult a user-selected secondary model for expert guidance.
3. **[#70544 - feat(core): add monitor, shell_output and task ledger tools](https://github.com/anomalyco/opencode/pull/70544)**  
   *Details:* Introduces first-class native primitives (`monitor`, `shell_output`, `task ledger`) to close capability gaps in agent tool sets.
4. **[#70548 - fix(ai): enable Foundry Claude prompt caching](https://github.com/anomalyco/opencode/pull/70548)**  
   *Details:* Restores Microsoft Foundry Claude prompt caching by removing Azure-specific override blocks in TypeScript.
5. **[#70558 - feat(update): stage desktop upgrades without delaying engines behind the rollout](https://github.com/anomalyco/opencode/pull/70558)**  
   *Details:* Prepares update channels for the upcoming Electron-to-Rune desktop transition.
6. **[#70355 - feat(ai): Attestation/E2EE/OHTTP native NEAR AI provider with attested Chat Completions](https://github.com/anomalyco/opencode/pull/70355)**  
   *Details:* Adds a first-party `nearai` provider integrating official inference SDKs for secure, attested workflows.
7. **[#70532 - fix(core): use catalog reasoning efforts for NVIDIA GLM models](https://github.com/anomalyco/opencode/pull/70532)**  
   *Details:* Replaces hardcoded toggle parameters with model catalog specs for NVIDIA NIM GLM deployment efforts.
8. **[#70564 - fix(core): name the plugin and default export in load errors](https://github.com/anomalyco/opencode/pull/70564)**  
   *Details:* Improves plugin developer experience by outputting descriptive names during invalid default export failures.
9. **[#67583 - feat(app): add an auto-compaction threshold setting](https://github.com/anomalyco/opencode/pull/67583)**  
   *Details:* Exposes automatic compaction threshold controls (`compaction.buffer`) directly inside desktop settings.
10. **[#70553 - fix(cli-rs): skip region-restricted Go models after subscribing](https://github.com/anomalyco/opencode/pull/70553)**  
    *Details:* Ports terminal safety checks to automatically bypass restricted models post-subscription in the native TUI.

---

## 5. Feature Request Trends
* **Multi-Model Orchestration:** Growing demand for explicit "Advisor" roles, reusable prompt subagent configurations, and ordered model fallbacks.
* **Granular Cost & Routing Transparency:** Users increasingly request visual indicators distinguishing between pay-as-you-go tiers, subscription features, and associated billing impacts.
* **Enhanced Project Navigation & Workspace Organization:** Feature requests prioritize session tagging, side-panel recovery of archived chats, and IDE-style layout maximization.

---

## 6. Developer Pain Points
* **Installation Constraints:** Inability to customize installation directories on desktop apps leads to immediate drive-space exhaustion issues on limited primary partitions (e.g., full C: drives).
* **Environment & Background Process Leaks:** Rogue background tasks, orphaned shell handlers, and unskippable telemetry/polling routines (such as Claude IDE loops ignoring disable flags) cause high CPU overhead.
* **Migration Fragility:** Upgrading across minor versions frequently exposes brittle database schemas (such as legacy credential serialization failures) and unexpected configuration model fallbacks.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi Community Digest: 2026-12-13

## Today's Highlights
The community focus today is squarely on TUI performance and stability, with a massive wave of optimizations targeting CPU saturation and frame-rate issues in large sessions. Developers have successfully cleared a significant backlog of rendering bottlenecks, signaling a major push toward making `pi-mono` more performant during long, high-context AI interactions.

## Releases
*None*

## Hot Issues
1. **[#4945] openai-codex Connection Reliability:** Lingering issues with `gpt-5.5` causing the TUI to hang on "Working..." state. With 88 comments, this remains the most critical reliability blocker.
2. **[#12965] Google AI Ultra Cache Misses:** High-priority (P0) investigation into suboptimal prompt caching (~46% hit rate) for `gemini-4-neon`, significantly impacting latency for single-account users.
3. **[#12076] Compaction Logic Failure:** Users report silent termination of tool loops near context limits, where the agent opts to stop rather than compact, breaking complex autonomous workflows.
4. **[#5886] AgentSession Lifecycle Bugs:** A meta-issue tracking persistent problems with session continuation and assistant-tail state management.
5. **[#10380] Unvalidated `read` Limits:** A critical bug where negative or fractional limits are passed to tools, causing models to hallucinate invalid continuation offsets.
6. **[#12648] `pi-env` Watchdog Timing:** Race conditions where the silence check triggers before the daemon finishes its "hello" handshake, causing startup failures.
7. **[#12466] ChatGPT OAuth Model Mismatch:** OpenAI/ChatGPT-sign-in users are seeing an inflated, inaccurate catalog of models that return 400 errors upon selection.
8. **[#9255] TUI Render Storms:** Addressed the "jumpy" transcript behavior on long sessions where viewport top-edge calculations triggered full re-renders every frame.
9. **[#7730] High CPU on Mac OS:** Long-standing reports of 100%+ CPU usage linked to session length; heavily addressed in today's PR wave.
10. **[#1316] Settings/Auth JSON Comments:** A popular request to support comments in configuration files, facilitating better documentation for complex model setups.

## Key PR Progress
1. **[#13061] Stop Box Background Sampling:** Major TUI optimization preventing the `Box` component from re-sampling backgrounds on every frame.
2. **[#13060] Component Rendering Throttling:** Massive reduction in rendering overhead by ensuring unchanged transcript components are skipped during frame updates.
3. **[#13059] UndoStack Memory Fix:** Capped undo history at 1,000 steps; prevents memory leaks when editing large prompts.
4. **[#13054] Shared Editor Layout:** Solved the "slow arrow keys" issue (#8029) by sharing a single cached layout between cursor movement and rendering.
5. **[#13053] Frame Cost Throttling:** Introduced logic to space out expensive rendering frames based on their recent compute cost, preventing TUI freeze during stream peaks.
6. **[#13056] Optimized Mermaid Lexer:** Reduced CPU spikes by skipping Mermaid parsing for text blocks that don't contain diagrams.
7. **[#13052] Fixed Daemon Handshake:** Corrected `pi-env` to start silence checks only *after* the daemon sends "hello," preventing startup timeouts.
8. **[#13033] Smart @-Completion:** Refined `@` completion handling to ensure paths remain valid while cleaning up the prompt state.
9. **[#13042] Adaptive Extension UI:** Improved the extension selector UI to dynamically fit terminal height rather than using fixed-size windows.
10. **[#13064] Nested Container Optimization:** Flattened the transcript rendering path to avoid redundant array cloning for nested chat containers.

## Feature Request Trends
* **Reliability/Persistence:** Increasing demand for "persistent" reasoning modes (e.g., GPT-6.3 Astra, #13065) and more robust recovery from tool-call truncation.
* **Configuration:** Users want more "developer-friendly" config handling, including comments in JSON files (#1316) and clearer error messaging for credential failures.
* **Model Interoperability:** Growing interest in better handling of provider-specific oddities (e.g., image-only messages for Gemini, #12964).

## Developer Pain Points
* **"TUI Fatigue":** Developers are struggling with the TUI becoming unresponsive (or saturating a full CPU core) during long coding sessions, though today's PRs significantly mitigated this.
* **Environment Sensitivity:** The gap between `pi-env` startup timeouts and local machine performance is causing intermittent but frustrating "connection timed out" errors for slower machines.
* **Streaming Instability:** Developers are finding it difficult to debug why certain providers (like Radius, #12813) fail to stream via SSE properly, leading to batch-loading UX instead of real-time streaming.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

⚠️ Summary generation failed.

</details>

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*