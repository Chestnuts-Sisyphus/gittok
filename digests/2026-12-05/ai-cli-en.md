# AI CLI Tools Community Digest 2026-12-05

> Generated: 2026-12-05 02:09 UTC | Tools covered: 9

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

**AI‑CLI Tools Community Digest – 5 Dec 2026**  
*Compiled from the daily community digests of the major CLI‑based coding assistants.*

---

### 1. Ecosystem Overview
The AI‑developer‑tool landscape is now dominated by a handful of mature, extensible CLIs that blend LLM‑driven coding agents with local tooling (MCP, plugins, sandbox runtimes).  Most projects are in a **stabilisation‑plus‑enterprise‑hardening** phase: they ship frequent minor releases, surface security‑oriented controls (passkeys, sandbox enforcement, policy‑driven token scopes) and push richer terminal UI interactions.  At the same time, cross‑platform reliability (Windows MSIX, WSL, macOS) and multi‑account workflows have become the primary sources of friction for developers.

---

### 2. Activity Comparison (24 h snapshot)

| Tool (repo) | Open Issues (hot) | PRs merged / open* | Release(s) today |
|-------------|-------------------|--------------------|------------------|
| **Claude Code** (anthropics/claude-code) | 10 (incl. passkey, multi‑account, memory‑leak) | 1 (PR #80195) | 1 – v2.1.337 |
| **GitHub Copilot CLI** (github/copilot-cli) | 10 (read‑only /ask, enterprise auth, plugin schema) | 1 (PR #5680) | 2 – v1.0.122, v1.0.121 |
| **OpenCode** (anomalyco/opencode) | 10 (free‑tier limits, TUI composer, tool‑timeout) | 10 (major core & UI fixes) | 1 – v2.4.5 |
| **Pi** (badlogic/pi-mono) | 10 (Windows support, durable‑agent, undici security) | 10 (performance & enterprise settings) | 0 |
| **OpenAI Codex** (openai/codex) | – (no digest) | – | – |
| **Gemini CLI** (google‑gemini/gemini-cli) | – | – | – |
| **Qwen Code** (QwenLM/qwen-code) | – | – | – |
| **DeepSeek TUI** (Hmbown/DeepSeek‑TUI) | – | – | – |

\*PR count reflects the number of **significant** pull‑requests mentioned in the daily digest (merged or open).  

*Tools without a digest are currently showing no public activity in the last 24 h.*

---

### 3. Shared Feature Directions  

| Community‑wide demand | Tools mentioning it | Typical phrasing / need |
|------------------------|---------------------|--------------------------|
| **Password‑less / multi‑account auth** | Claude Code, Copilot CLI | WebAuthn/Passkey sign‑in; seamless switching between personal, work, client accounts without clearing tokens. |
| **Unattended / autonomous agent runs** | Claude Code, Copilot CLI, OpenCode | Auto‑approval of child sessions, out‑of‑band notifications (webhook/voice), “/ask” read‑only mode, reduced UI prompts for long‑running jobs. |
| **Plugin / extension installation inside the terminal** | Claude Code ( `/plugin install` ), Copilot CLI (HTTPS‑ZIP marketplace), OpenCode (TUI composer API) | One‑liner install commands, checksum verification, UI hooks for injecting text. |
| **Enterprise‑grade sandbox & policy controls** | Copilot CLI (mandatory sandbox for allow‑all), OpenCode (permission‑rule rewrites), Pi (managed settings files) | Ability to enforce isolation, configurable policy files, MDM‑style overrides. |
| **Rich TUI / UI interactivity** | Claude Code (clickable markdown paths, scroll panes), OpenCode (prompt‑text insertion, shortcut‑hint toggle), Pi (desktop UI load stability) | Clickable file links, scrollable panes, keyboard shortcut support, UI‑state persistence across restarts. |
| **Observability & telemetry** | Copilot CLI (OTEL exporter sizing), OpenCode (goal‑change events, tool‑call inspection), Claude Code (session‑history persistence) | Exportable metrics, structured logs, per‑turn tracing for debugging multi‑agent orchestration. |

---

### 4. Differentiation Analysis  

| Dimension | Claude Code | GitHub Copilot CLI | OpenCode | Pi |
|-----------|-------------|-------------------|----------|----|
| **Core focus** | Claude‑model agent with deep VS Code integration; UI polish and passkey auth. | Enterprise‑first GitHub‑centric agent; sandbox enforcement, policy‑driven token scopes. | General‑purpose LLM CLI with MCP resiliency; emphasis on TUI plugin extensibility. | Lightweight, cross‑platform runtime (desktop + CLI) with “durable” coding‑agent hosting. |
| **Target users** | Individual developers / small teams using Claude; heavy VS Code users. | Large enterprises / orgs on GitHub, especially those with strict security policies. | Open‑source / community‑driven developers needing custom tooling and low‑cost access. | Teams needing long‑running autonomous agents, Windows‑centric environments, and admin‑controlled settings. |
| **Technical approach** | Native desktop client + VS Code extension; plugin installer built into the CLI; uses Claude’s MCP. | MCP‑based local server discovery, sandbox‑only allow‑all mode, OpenTelemetry for telemetry. | V2 TUI built on a composable UI framework; tool‑call caching and blob‑store for attachments. | “Durable” agent host (pi‑durable) with managed‑settings files; focus on native OS lock primitives. |
| **Unique selling point** | Clickable Markdown paths & scrollable panes; direct Git‑style plugin install syntax. | Mandatory sandbox for unrestricted mode + granular enterprise policy flags. | First‑class TUI composer API for plugins; resilient reconnection to remote MCP servers. | Durable runtime that can survive process restarts; built‑in enterprise configuration overrides. |

---

### 5. Community Momentum & Maturity  

| Tool | Community activity rating* | Maturity signals |
|------|----------------------------|------------------|
| **OpenCode** | ★★★★ (10 hot issues, 10 PRs, release) | Rapid iteration, core stability fixes, expanding plugin API – appears in a growth phase. |
| **Pi** | ★★★★ (10 hot issues, 10 PRs, no release) | High PR velocity despite no new release; focus on bug‑fixes and enterprise config – mature but still polishing. |
| **Claude Code** | ★★★ (10 hot issues, 1 PR, release) | Stable release cadence, but PR throughput low; community concentrated on authentication & platform bugs. |
| **Copilot CLI** | ★★★ (10 hot issues, 1 PR, 2 releases) | Enterprise‑focused releases; low PR churn suggests a more controlled, slower‑moving core. |
| **Codex / Gemini / Qwen / DeepSeek** | ★★ (no public activity) | Either low community visibility or early‑stage projects; not a primary factor for immediate adoption decisions. |

\*Rating is a qualitative blend of issue volume, PR throughput, and release cadence observed for the day.

---

### 6. Trend Signals for Developers  

| Trend | Evidence | Implication |
|-------|----------|-------------|
| **Password‑less, multi‑account workflows are becoming a baseline expectation** | Claude Code passkey issue (250 ↑ up‑votes); Copilot CLI enterprise auth friction. | Teams should plan for unified credential stores (e.g., passkeys, SSO) and tooling that can switch contexts without data loss. |
| **Unattended, long‑running agent automation is rising** | Claude Code child‑session auto‑approval, voice/webhook alerts; Copilot CLI “/ask” read‑only mode; OpenCode “auto‑reconnect” MCP. | Provide APIs for silent child‑session creation, configurable notification channels, and deterministic session termination. |
| **Security‑first sandboxing is a mandatory feature for enterprise adoption** | Copilot CLI sandbox‑enforced allow‑all; OpenCode permission‑rule rewrites; Pi managed settings. | CLIs need first‑class sandbox toggles, policy files that can be centrally provisioned, and audit‑ready telemetry. |
| **Rich terminal UI (clickable links, scrollable panes, shortcut hints) is now expected** | Claude Code clickable Markdown, OpenCode TUI composer, Pi desktop UI stability. | Invest in TUI frameworks that expose UI primitives to plugins; avoid hidden UI state loss on restarts. |
| **Observability & telemetry are moving from “nice‑to‑have” to “required”** | Copilot CLI OpenTelemetry export limits, OpenCode goal‑change events, Claude Code session‑history persistence. | Export structured logs/metrics (OTEL, JSON) by default and allow downstream aggregation for debugging multi‑agent flows. |
| **Cross‑platform reliability (Windows MSIX, WSL, macOS lock handling) remains a critical differentiator** | Claude Code kernel memory‑leak, Pi orphaned processes, Copilot CLI macOS Entra bug. | Prioritise native OS integration testing; provide clear fallback paths for WSL/WSL2 and MSIX packaging. |

---

**Bottom Line for Decision‑Makers**  

- **If your organization needs tight GitHub/enterprise policy enforcement and sandboxed execution**, the **GitHub Copilot CLI** offers the most mature, security‑first feature set, albeit with slower PR turnover.  
- **For teams that value rapid plugin iteration, resilient MCP connections, and a highly extensible TUI**, **OpenCode** is the most actively evolving platform.  
- **When a Claude‑model agent with rich VS Code integration and password‑less auth is required**, **Claude Code** provides the best UX, though you’ll need to watch for Windows‑specific stability fixes.  
- **Projects that run long‑lived autonomous agents across heterogeneous OSes** will find **Pi**’s durable runtime and managed‑settings model attractive, provided you can accommodate its current Windows bug backlog.

Adopting any of these CLIs should be coupled with a **policy‑driven credential strategy**, **observability hooks**, and **sandbox configuration** to align with the clear community direction toward secure, unattended, and UI‑rich AI‑assisted development.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

⚠️ Skills summary generation failed.

---

Here is the **Claude Code Community Digest for December 5, 2026**.

---

### 1. Today's Highlights

The Claude Code ecosystem saw the release of **v2.1.337**, bringing a streamlined CLI plugin installer (`/plugin install`) directly into the terminal along with UI improvements like clickable Markdown file paths and scrollable panes. Community discussion remains heavily centered around **authentication and multi-account workflows**, led by massive interest in WebAuthn/Passkey support and cross-account project switching. Developers also highlighted platform stability issues, including a kernel memory leak on Windows MSIX desktop builds and session persistence bugs in VS Code.

---

### 2. Releases

* **[v2.1.337](https://github.com/anthropics/claude-code/releases/tag/v2.1.337)**
  * **Direct Plugin Installation**: Introduced `/plugin install <git address>` in the terminal, accepting `git@`, `https://`, or `owner/repo` formats.
  * **TUI & UI Enhancements**: Added `overflowY="scroll"` for mod panes, unbound chords in `ui.key`, spinners for active `Progress` components, and interactive, clickable file paths within rendered Markdown.

---

### 3. Hot Issues

1. **[#84862 - Passkey (WebAuthn) sign-in for Claude accounts across every surface](https://github.com/anthropics/claude-code/issues/84862)**
   * **Why it matters**: With over 250 upvotes and 57 comments, developers are pushing for modern, passwordless auth across CLI, Desktop, and browser extensions to streamline multi-device logins and enterprise security compliance.
2. **[#96870 - Windows MSIX Desktop kernel nonpaged pool memory leak via AppData junctions](https://github.com/anthropics/claude-code/issues/96870)**
   * **Why it matters**: A critical Windows system issue where `bindflt.sys` leaks kernel nonpaged memory whenever desktop app sessions access paths through junction points, leading to system degradation over time.
3. **[#54186 - Local session history disappears after VS Code restart on macOS](https://github.com/anthropics/claude-code/issues/54186)**
   * **Why it matters**: Developers using the VS Code extension report losing context across session restarts, forcing them to re-explain project states to Claude Code repeatedly.
4. **[#89785 - Multi-account support and seamless account switching](https://github.com/anthropics/claude-code/issues/89785)**
   * **Why it matters**: Developers managing personal, work, and client accounts need first-class CLI and Desktop switching commands without having to manually purge auth tokens or clear `~/.claude/settings.json`.
5. **[#20536 [CLOSED] - `bypassPermissions` mode not working in VS Code extension](https://github.com/anthropics/claude-code/issues/20536)**
   * **Why it matters**: Fixed issue where security permission bypass settings configured in local `settings.json` were ignored by the VS Code extension runtime host.
6. **[#105099 - Setting for nested child sessions without manual prompt dialogs](https://github.com/anthropics/claude-code/issues/105099)**
   * **Why it matters**: Automated workflow developers want trusted session flags so agents running subagents (`mcp__ccd_session__start_session`) can spin up child workers on automated turns without getting blocked by UI confirm dialogs.
7. **[#113251 - Claude in Chrome OAuth token stuck at `user:inference` scope](https://github.com/anthropics/claude-code/issues/113251)**
   * **Why it matters**: Disconnections in the Chrome MCP server result in broken OAuth token permissions that persist even after performing full re-logins in both CLI and VS Code.
8. **[#91523 - Orphaned `find.exe` processes hogging CPU on Windows Git Bash](https://github.com/anthropics/claude-code/issues/91523)**
   * **Why it matters**: Broad system scans initiated by background subagents fail to terminate underlying native shell processes when the parent task exits, consuming CPU resources.
9. **[#108145 - Custom voice call notifications when sessions complete or block](https://github.com/anthropics/claude-code/issues/108145)**
   * **Why it matters**: As agents take on longer autonomous coding jobs (running for hours), developers want webhooks or voice notifications when permission input is required or tasks complete.
10. **[#103493 - Support Mythos as a native subagent model for security reviews](https://github.com/anthropics/claude-code/issues/103493)**
    * **Why it matters**: Security reviewers want the ability to specify specialized models like Mythos directly inside multi-agent orchestration flows instead of shelling out manual wrapper commands.

---

### 4. Key PR Progress

* **[#80195 - fix: Instantly hitting usage limits with Max subscription](https://github.com/anthropics/claude-code/pull/80195)**
  * **Summary**: An autonomous contribution aimed at resolving false rate-limit triggers for users on the Max subscription tier by addressing accounting errors during high-frequency token usage. *(Note: PR volume in the latest window remains low).*

---

### 5. Feature Request Trends

* **Seamless Multi-Account Workflows**: Strong demand to decouple local sessions and Desktop Projects from fixed single-user OAuth sessions, allowing developers to switch environments without losing state.
* **Unattended Agent Autonomy**: Escalating requests for lower friction in multi-agent runs—ranging from auto-approving trusted child sessions ([#105099](https://github.com/anthropics/claude-code/issues/105099)) to out-of-band notifications (voice/SMS alerts) when tasks pause or complete ([#108145](https://github.com/anthropics/claude-code/issues/108145)).
* **Terminal & UI Interactivity**: Continuous push for richer terminal capabilities, including clickable local file paths, customizable whitespace rendering in diffs, and improved subagent task tracking panel widgets.

---

### 6. Developer Pain Points

* **Windows OS & WSL Specific Bugs**: Windows users face compounding OS integration issues—ranging from kernel nonpaged pool memory leaks ([#96870](https://github.com/anthropics/claude-code/issues/96870)) and orphaned Git Bash child processes ([#91523](https://github.com/anthropics/claude-code/issues/91523)) to WSL clipboard image format mismatches ([#89223](https://github.com/anthropics/claude-code/issues/89223)).
* **Extension Token & Auth State Desync**: Authentication tokens frequently get trapped in improper OAuth scopes (e.g., Chrome extension integration [#113251](https://github.com/anthropics/claude-code/issues/113251)) or fail to clear correctly without performing manual command-line interventions.
* **Session Persistence & Worktree Leakage**: History loss upon editor restarts and background tasks leaking across unrelated open workspace sessions remain primary friction points for developers managing complex codebases.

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

# GitHub Copilot CLI Community Digest — 2026-12-05

## 1. Today's Highlights
Recent updates to the GitHub Copilot CLI (versions `v1.0.122` and `v1.0.121`) introduce critical enterprise controls, including mandatory sandbox enforcement for allow-all mode and optimized local MCP server discovery. Meanwhile, the community is actively tracking foundational architecture requests—such as a dedicated `/ask` read-only mode and solutions for enterprise-managed Windows PowerShell ConstrainedLanguage environments.

---

## 2. Releases

### v1.0.122-1 / v1.0.122-0 / v1.0.121
* **Enterprise & Sandbox Security:** Added support for organizations to permit allow-all mode *only* when accompanied by mandatory sandbox enforcement, while keeping external tool authorizations separate.
* **MCP Improvements:** Updated Browser Use to `0.3.0` (featuring browser profile names in prompts and improved iframe/screenshot handling) and added the `workspaceIndependent: true` MCP config flag for faster local server availability.
* **Terminal & Marketplace:** Introduced a `transparentBackground` setting in `/settings` to preserve terminal transparency with the GitHub theme, alongside HTTPS ZIP marketplace plugin installation with optional SHA-256 verification.
* **Observability:** Added `COPILOT_OTEL_FILE_EXPORTER_MAX_BYTES` to support size-based rollover for local OpenTelemetry exports.

---

## 3. Hot Issues

1. **[/ask mode (#92)](https://github.com/github/copilot-cli/issues/92)**  
   * **Why it matters:** Users want a safe way to query the LLM without triggering file edits or command execution.  
   * **Community reaction:** Highly popular request (10 👍, 9 comments) highlighting the current agent-first friction.
2. **[Google Workspace MCP OAuth fails on accounts.google.com trailing-slash issuer mismatch (#4606)](https://github.com/github/copilot-cli/issues/4606)**  
   * **Why it matters:** Blocks native HTTP MCP authentication for Google Workspace tools due to metadata URI parsing issues.  
   * **Community reaction:** Active troubleshooting around trailing-slash normalizations.
3. **[Agent Plugins 1.0: `.instructions.md` files and `applyTo` frontmatter silently ignored (#5440)](https://github.com/github/copilot-cli/issues/5440)**  
   * **Why it matters:** Plugin developers find their custom agent rules and scoping frontmatter bypassed under the 1.0 schema.  
   * **Community reaction:** Frustration over unexpected packaging regressions.
4. **[Microsoft Entra sign-in window ignores keyboard input/paste on macOS (#5611)](https://github.com/github/copilot-cli/issues/5611)**  
   * **Why it matters:** Renders corporate login flows unusable for Mac enterprise users relying on Entra ID.  
   * **Community reaction:** Critical blocker for enterprise authentication on macOS.
5. **[PowerShell ConstrainedLanguage mode emits spurious errors ($host.SetShouldExit) (#4683)](https://github.com/github/copilot-cli/issues/4683)**  
   * **Why it matters:** AppLocker/WDAC restrictions cause every shell command to print error blocks due to unauthorized .NET method calls.  
   * **Community reaction:** Significant enterprise Windows adoption friction.
6. **[Add ability to unarchive / restore an archived project session (#3518)](https://github.com/github/copilot-cli/issues/3518)**  
   * **Why it matters:** Accidental session archiving permanently strands complex, long-running agent workflows and context checkpoints.  
   * **Community reaction:** Strong community backing (12 👍).
7. **[Periodic MCP reconnect notifications flood conversation history (#4907)](https://github.com/github/copilot-cli/issues/4907)**  
   * **Why it matters:** Long-running idle sessions get polluted by repetitive connection lifecycle logs.  
   * **Community reaction:** Addressed partially by user requests for status notification toggles (#5034).
8. **[Support Shift+Arrow and Ctrl+A text selection in prompt input (#2644)](https://github.com/github/copilot-cli/issues/2644)**  
   * **Why it matters:** The CLI prompt line lacks standard terminal/GUI text editing shortcuts, hampering UX.  
   * **Community reaction:** Consistent demand for polished CLI text manipulation.
9. **[Cloud agent: MCP registry policy fetch fails with 401/403 on GHEC data residency (#4378)](https://github.com/github/copilot-cli/issues/4378)**  
   * **Why it matters:** Silently drops all user-configured MCP servers on GitHub Enterprise Cloud instances with regional data residency.  
   * **Community reaction:** Blocks custom cloud agent extensions in regulated enterprise environments.
10. **[Session wedged after model retirement: model_switch compaction runs on retired model (#5673)](https://github.com/github/copilot-cli/issues/5673)**  
    * **Why it matters:** Upgrading models in old sessions causes compaction routines to target deprecated endpoints, throwing `400 model_not_supported` errors.  
    * **Community reaction:** Results in permanently bricked historical sessions.

---

## 4. Key PR Progress

*Note: With only 1 active Pull Request in the current 24-hour update window, the listed item reflects the available contribution data.*

1. **[build(deps): bump debian from `a72b443` to `8aa5a7b` in /container (#5680)](https://github.com/github/copilot-cli/pull/5680)**  
   * **Description:** Routine security and dependency upkeep by Dependabot for the project's container environment.

---

## 5. Feature Request Trends
* **Granular Session & State Control:** Users want advanced lifecycle management, including session unarchiving (#3518), pause/resume capabilities (#5549), and persisting `/model` or `/mcp` overrides across `/clear` invocations (#5629).
* **Enhanced Observability & Supply Chain Tracking:** Developers are requesting richer OpenTelemetry metrics, such as emitting provenance data (source, path, and SHA-256) for loaded plugins and hooks (#5658) and fixing subagent consumption accounting under root `invoke_agent` metrics (#5650).
* **Non-Disruptive Terminal UI:** High demand for auto-collapsing reasoning blocks (#5531) and suppressing verbose connection state notifications (#5034).

---

## 6. Developer Pain Points
* **Enterprise Environment Constraints:** Strict Windows group policies—specifically PowerShell `ConstrainedLanguage` mode enforcement via AppLocker/WDAC—break standard wrapper execution paths (#4683, #5679).
* **Authentication and Token Hurdles:** macOS input-focus bugs on Microsoft Entra login dialogs (#5611) and Google Workspace OAuth trailing-slash mismatches (#4606) complicate onboarding.
* **Context Bloat and Compaction Failures:** Large tool catalogs and historical context windows trigger aggressive auto-compaction thrashes (#5675) or break outright when models are retired mid-session (#5673).

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-05

Welcome to the OpenCode community digest. This report summarizes recent releases, hot issues, key pull requests, and ongoing developer sentiment based on activity from `anomalyco/opencode`.

---

### 1. Today's Highlights
OpenCode has officially released **v2.4.5**, introducing critical resiliency improvements for Model Context Protocol (MCP) servers to handle dropped connections seamlessly. Meanwhile, core developers are heavily iterating on Code Mode reliability and runtime fixes, alongside major improvements to TUI plugin APIs and blob-store handling for media attachments.

---

### 2. Releases
* **[v2.4.5](https://github.com/anomalyco/opencode)**
  * **MCP Resiliency**: MCP servers that drop connections now keep their tools available locally and automatically attempt reconnection on the next call. New sessions immediately initialize with cached tool lists instead of blocking on server connection handshakes.

---

### 3. Hot Issues
1. **[[zen] Free tier issues: read this first, then post your report here (#59387)](https://github.com/anomalyco/opencode/issues/59387)**
   * *Why it matters:* The central tracking ticket for all free-tier exhaustion and reset bugs (`Free usage limit reached`). With 440 comments, it remains the highest-traffic support bottleneck for the platform.
2. **[Expose the V2 TUI composer to plugins (#51209)](https://github.com/anomalyco/opencode/issues/51209)**
   * *Why it matters:* Plugin authors are eager to match V1 capabilities by programmatically injecting text and manipulating prompt composition in the V2 terminal interface.
3. **[ACP ends registered-command streaming before execution cycles finish (#53914)](https://github.com/anomalyco/opencode/issues/53914)**
   * *Why it matters:* Affects external ACP clients like Zed, cutting off execution cycles prematurely when long-running custom shell or code actions are triggered.
4. **[Reverting a prompt automatically pastes clipboard contents (#68312)](https://github.com/anomalyco/opencode/issues/68312)](https://github.com/anomalyco/opencode/issues/68312)**
   * *Why it matters:* A frustrating UX quirk on Windows where hitting "reverting a prompt" unexpectedly dumps current clipboard artifacts into the active chat session.
5. **[Code Mode: execute and plugin tool calls have no timeout (#54220)](https://github.com/anomalyco/opencode/issues/54220)**
   * *Why it matters:* Unbounded script or plugin execution can freeze sessions indefinitely behind an un-interruptible spinner if a tool hangs.
6. **[Web UI: Pressing Ctrl+<key> with Caps Lock active triggers Ctrl+Shift shortcuts (#68237)](https://github.com/anomalyco/opencode/issues/68237)](https://github.com/anomalyco/opencode/issues/68237)**
   * *Why it matters:* Keyboard shortcut mappings break unexpectedly for Windows and web users typing with Caps Lock enabled, turning mundane formatting actions into global configurations.
7. **[Permission rules match rewritten shell commands after hooks (#35882)](https://github.com/anomalyco/opencode/issues/35882)**
   * *Why it matters:* Security and safety concern regarding whether permission guards validate user-intent or downstream changes made via `tool.execute.before` interceptors.
8. **[One-off prompts take the cache breakpoint and break the cached prefix (#62554)](https://github.com/anomalyco/opencode/issues/62554)](https://github.com/anomalyco/opencode/issues/62554)**
   * *Why it matters:* Internal heartbeat messages, goal reminders, and compaction prompts inadvertently invalidate conversation prefix caching, spiking inference costs.
9. **[Browser tool does not respect remote server's proxy settings (#50476)](https://github.com/anomalyco/opencode/issues/50476)**
   * *Why it matters:* Enterprise and isolated network setups hit connection roadblocks when Desktop connects to a remote `opencode serve` backend that ignores proxy egress rules.
10. **[V2 web app: plugin and MCP tool calls can't be expanded (#55961)](https://github.com/anomalyco/opencode/issues/55961)**
    * *Why it matters:* Limits debugging visibility in the web timeline by collapsing custom tool inputs/outputs into a single non-expandable line.

---

### 4. Key PR Progress
1. **[fix(ai): preserve hosted tool history in Chat replay (#66377)](https://github.com/anomalyco/opencode/pull/66377)** - Ensures Chat Completions properly support historical assistant responses generated via provider-executed tools.
2. **[fix(tui): apply only the newest queued config save (#68405)](https://github.com/anomalyco/opencode/pull/68405)** - Addresses race conditions in rapid TUI configuration updates by dropping superseded disk writes.
3. **[feat(core): add Antigravity ACP turn backend (#68406)](https://github.com/anomalyco/opencode/pull/68406)** - Introduces native support to route interactive session turns through local `agy acp` agent binaries.
4. **[fix(core): replace agent script polling, fix handoff rejection (#68400)](https://github.com/anomalyco/opencode/pull/68400)** - Core improvements by `jlongster` addressing Code Mode restart stability, failed handoffs, and job cancellations.
5. **[feat(core): store pasted attachments in the blob store and give the agent a path (#67909)](https://github.com/anomalyco/opencode/pull/67909)** - Migrates attachments from inline SQLite storage to a robust blob store, giving agents direct file path access.
6. **[feat(plugin): let TUI plugins insert text into the prompt (#68393)](https://github.com/anomalyco/opencode/pull/68393)** - Exposes experimental UI control primitives (`ui.prompt.text()`, `insert()`, `focus()`) for terminal plugins.
7. **[feat(tui): add setting to hide prompt shortcut hints (#68395)](https://github.com/anomalyco/opencode/pull/68395)** - Resolves feature request [#53609](https://github.com/anomalyco/opencode/issues/53609) by letting power users toggle off persistent `tab agents` and `ctrl+p commands` hints.
8. **[fix(cli): report goal changes to ACP clients (#68394)](https://github.com/anomalyco/opencode/pull/68394)** - Connects the internal goal plugin's event dispatcher (`rpc.opencode.goal.changed`) directly to the ACP adapter.
9. **[fix(core): keep Bun.gc out of the workerd bundle (#68399)](https://github.com/anomalyco/opencode/pull/68399)** - Prevents runtime compilation crashes by cleanly guarding Bun-specific garbage collection invocations.
10. **[fix(core): refuse to suspend a Code Mode script holding an unconsumed fetch response (#68386)](https://github.com/anomalyco/opencode/pull/68386)** - Protects long-running Code Mode streaming flows from state-capture bugs mid-fetch.

---

### 5. Feature Request Trends
* **Extensibility & Plugin APIs**: Developers consistently request deeper hooks into the V2 interface (TUI composer bindings, programmatic prompt manipulation, and rich tool-call inspection in web timelines).
* **Robust Resilience**: Higher demand for graceful fallbacks when dealing with flaky external providers, proxy configurations across remote servers, and transient model errors.
* **Context Efficiency**: Strong interest in optimizing token caching by keeping background injections (heartbeats, compaction summaries, and system reminders) from breaking cached conversation prefixes.

---

### 6. Developer Pain Points
* **UI State and Input Quirks**: Minor quality-of-life bugs—such as accidental clipboard pastes during reverts, drag-selection freezes in terminal UIs with mouse capture enabled, and Caps Lock interference with keyboard accelerators—create friction during heavy coding sessions.
* **Tool Timeouts & Hangs**: Lack of hard execution time limits on custom scripts, Code Mode executions, and local plugin tool calls can trap agents in indefinite loading states.
* **Model and Asset Parsing Mismatches**: Edge cases surrounding multimodal handling (such as unsupported AVIF attachments, strict MIME type validation errors on PDF resources, and local thinking models running away during session title generation) continue to cause silent drops or hard crashes.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi Community Digest: 2026-12-05

## Today's Highlights
The Pi ecosystem is currently focused on stabilizing the 1.8.0 release, with significant engineering effort directed toward cross-platform parity—specifically addressing long-standing Windows environment issues. Developer attention has shifted toward refining `pi-durable` reliability and addressing technical debt in the coding-agent’s dependency stack, most notably the urgent `undici` security patching.

## Releases
*None in the last 24 hours.*

## Hot Issues
1. **[#7547] Windows Support:** With 101 comments, this remains the primary community pain point. The team is gathering data on various Windows execution methods to consolidate documentation and core support.
2. **[#10956] `cacheWarming` Silent Failure:** Critical regression where idle warming stops if an extension handles a `turn_end`. High concern for performance-sensitive users.
3. **[#8829] UI Context Prototype Loss:** A technical bug where `wrapUIPromptContext` loses prototype methods when using spread, breaking custom TUI/RPC implementations.
4. **[#10386] Durable Coding-Agent Hosting:** A major feature request to allow `pi-durable` to host coding-agent extensions, seeking better parity for long-running agent sessions.
5. **[#9129] Windows Orphaned Processes:** A persistent resource leak where `bash` command timeouts fail to kill sub-processes, leading to zombie tasks.
6. **[#12713] MCP Server Persistence:** Users are frustrated that disabling an MCP server in `/mcp` is ignored when extensions re-register, particularly with rotating OAuth tokens.
7. **[#12835/#12834] Undici Security Pinning:** Urgent reports regarding `undici` being pinned to a vulnerable version (8.12.4), missing critical security fixes found in 8.14.1.
8. **[#12828] StoreStorage Uniqueness Errors:** A breaking bug on 1.8.0 where `StoreStorage.open` fails due to JSON-quoted name collisions in the underlying SQLite schema.
9. **[#12208] JSON Mode Error Handling:** A discrepancy where `pi --mode json` exits with code 0 on agent error, unlike text mode which correctly returns 1.
10. **[#12816] UI Load Failures (Desktop):** A critical startup regression on the desktop client where users encounter a "Could not load the UI" white screen.

## Key PR Progress
1. **[#12837] Optimization:** Trimming per-turn work that currently grows linearly with session length, crucial for long-running coding agent sessions.
2. **[#12831] Enterprise Management:** Adding support for global/managed settings files, allowing administrators to enforce configuration via MDM or system paths.
3. **[#12825] Onboarding/Recovery:** Implementing the ability to restore a Pi instance from backup during the initial onboarding flow.
4. **[#12635] Stability:** Replacing problematic socket-based locks with kernel-native locks on macOS/BSD to prevent orphan locks after crashes.
5. **[#12822] Bedrock Adapter Fix:** Ensuring `bedrock-converse-stream` correctly rejects invalid `fetch` configurations rather than silently ignoring them.
6. **[#12819] CI/CD Fix:** Resolving `npm run check` failures by correcting `tsconfig` path mapping for MCP schema examples.
7. **[#12818] DX Improvement:** Adding proper warnings when `keybindings.json` contains invalid syntax, preventing silent failures.
8. **[#12817] Lifecycle Fix:** Preventing project-level `autoload: false` configurations from incorrectly overriding global package updates.
9. **[#12814] Schema Rendering:** Fixing `codemode` bugs that caused field descriptions and sibling properties to be hidden during TS declaration generation.
10. **[#12763] Telemetry Accuracy:** Correcting usage reporting to aggregate statistics from tool results, compaction, and cache warming, rather than just assistant messages.

## Feature Request Trends
* **Durable Runtime Control:** Growing demand for more granular control over task lifecycles, specifically "holding" and "releasing" restored work.
* **Extensibility Hooks:** Requests for more injectable hooks (e.g., custom fetch, request transformers, and provider config in-memory) to accommodate proxy environments.
* **Administrative Guardrails:** Increasing interest in system-level configurations to override or standardize user-space Pi settings in enterprise/team environments.

## Developer Pain Points
* **Platform Inconsistency:** Windows developers report significant "friction" regarding process management, zoom behavior, and terminal interaction.
* **Silent Failures:** A recurring theme where configuration errors (JSON syntax in keybindings) or API errors (JSON mode exit codes) fail without providing clear feedback to the user.
* **Dependency Rigidity:** Strict version pinning (e.g., `undici`) is causing conflicts and preventing developers from patching security vulnerabilities or upgrading the stack.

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