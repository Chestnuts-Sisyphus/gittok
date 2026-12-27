# AI CLI Tools Community Digest 2026-12-28

> Generated: 2026-12-27 23:23 UTC | Tools covered: 9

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

# AI CLI Developer Tools Ecosystem Report (December 28, 2026)

## 1. Ecosystem Overview
The AI CLI landscape in late 2026 is transitioning rapidly from basic prompt-response terminals to autonomous, long-running agentic environments and Model Context Protocol (MCP) orchestrators. Engineering effort is heavily focused on underlying platform stability: mitigating OS-level sandbox constraints (such as PTY restrictions on macOS and strict TCP socket rules on Windows), improving long-session state preservation, and optimizing context window compaction. Commercial offerings are prioritizing usage transparency and remote/mobile agent management, while open-source projects are aggressively iterating on local model compatibility, auto-approval workflows, and plugin extensibility.

---

## 2. Activity Comparison

| Tool Name | Hot Issues Tracked | Key PRs Tracked | 24h Release | Primary Focus & Status |
| :--- | :---: | :---: | :---: | :--- |
| **Claude Code** | 10 | 1 | None | **Active:** Usage tracking UI, computer-use collisions, remote control timeouts. |
| **GitHub Copilot CLI** | 6 | 0 | None | **Moderate:** Windows network sandboxing, path canonicalization, idle MCP state drops. |
| **OpenCode** | 10 | 10 | None | **High:** High PR velocity; focused on PTY daemons, compaction bugs, auto-approvals. |
| **Pi (pi-mono)** | 10 | 1 | None | **Moderate-High:** Pi Roam mobile/PWA sync, state preservation RPCs, plugin lifecycles. |
| **Kimi Code CLI** | 0 | 0 | None | **Inactive:** No community telemetry in the last 24 hours. |
| **OpenAI Codex** | *N/A* | *N/A* | *N/A* | **No Data:** Summary generation failed. |
| **Gemini CLI** | *N/A* | *N/A* | *N/A* | **No Data:** Summary generation failed. |
| **Qwen Code** | *N/A* | *N/A* | *N/A* | **No Data:** Summary generation failed. |
| **DeepSeek TUI** | *N/A* | *N/A* | *N/A* | **No Data:** Summary generation failed. |

---

## 3. Shared Feature Directions

Across active communities, four major developer requirements have emerged as operational priorities:

1. **Autonomous Action Approvals ("Auto Mode"):** Developers are seeking to reduce prompt friction for agentic tooling. OpenCode (`#37564`) is actively designing LLM classifier-based auto-approvals, while Copilot CLI (`#5862`) is addressing execution halts in long automation loops.
2. **Model Context Protocol (MCP) Lifecycle Management:** MCP is central to CLI integrations, but maintaining persistent server connections remains fragile. Copilot CLI (`#5863`) reports missing local `stdio` processes when waking idle chats, while Pi (`#11921`, `#13719`) is working through discovery failures and hot-reload infinite loops.
3. **Resilient Long-Session Compaction:** Compacting context without losing critical session state is a universal bottleneck. OpenCode (`#66826`, `#69634`) is resolving issue patterns where compaction drops images or livelocks local LLM context windows. Pi (`#13757`) is tackling session crashes driven by payload wire-size limits (e.g., 16 MiB limit bounds on thinking signatures).
4. **OS Platform Canonicalization & Ergonomics:** Normalizing complex environment traits—such as extended Windows paths (`\\?\` in Copilot CLI `#5737` and OpenCode `#66802`) and headless PTY allocations (Claude Code `#111852`, OpenCode `#64080`)—is necessary for reliable cross-platform script execution.

---

## 4. Differentiation Analysis

* **Claude Code (Anthropic):** Focuses heavily on multi-agent execution, desktop UI/computer-use integrations, and remote session monitoring (e.g., iOS push notifications, remote control threads). Its community priorities center on operational costs, fine-grained TUI density controls, and complex desktop sandboxing.
* **GitHub Copilot CLI (GitHub/Microsoft):** Tailored for enterprise developers bound to Windows environments and GitHub infrastructure. Its technical work focuses on adhering to enterprise security constraints (resolving strict firewall/TCP sandbox errors like `10013`) and integrating tightly with native GitHub concepts like the Issues tab and external editor review workflows (`/diff`).
* **OpenCode:** Positioned as an open, highly modular runtime supporting local LLMs (via `llama.cpp`) alongside multi-provider cloud options. It exhibits the highest technical velocity in raw shell engineering—solving Node/Bun proxy variations, PTY process locking, and custom script tool definitions (`tool.define`).
* **Pi / Pi Roam:** Focuses on a decoupled, client-server/PWA architecture designed for multi-device setups and home-lab deployments. Its community prioritizes state persistence RPCs (`preserve_session`), rich multimodal interactions (video/audio RPC requests), and deep UI extension hooks.

---

## 5. Community Momentum & Maturity

* **Highest Engineering Velocity:** **OpenCode** leads in active codebase updates (10 major PRs in 24 hours addressing platform edge cases, internationalization, and performance fixes) and high community engagement (74+ upvotes on key feature requests).
* **Highest Usage Friction & Enterprise Pain:** **Claude Code** and **GitHub Copilot CLI** show high engagement driven by real-world usage friction. Claude Code users are dealing with billing/quota UI bugs and remote dropouts, while Copilot CLI users face persistent Windows sandbox blockades.
* **Architectural Evolution:** **Pi** demonstrates a maturing ecosystem focused on stabilizing its extension framework and RPC wire protocols to support background sub-agents without memory bloat.

---

## 6. Trend Signals for Technical Decision-Makers

1. **MCP Is the De Facto Standard, But Lifecycle Reliability Is Lagging:** While MCP adoption is widespread across tools, background process supervision—specifically waking idle servers, handling environment variables, and zero-downtime hot-reloading—is currently a primary failure mode.
2. **OS Sandboxes Are Aggressively Rejecting Agentic Shell Behaviors:** Out-of-the-box desktop sandboxes (macOS system calls, Windows network socket filters) frequently classify sub-agent operations (PTY spawns, internal server access) as malicious. Engineering teams must budget time for low-level OS configuration.
3. **Local LLM Context Management Requires Dedicated Guardrails:** Compaction routines designed for massive cloud context windows break when applied to smaller local model contexts (`llama.cpp`). Projects supporting hybrid/local deployments must implement context-aware compression fallbacks.
4. **Developer Visibility Drives Trust:** Opaque cost reporting, silent idle disconnects, and unhandled context truncation degrade user trust rapidly. Interfaces providing explicit tool execution summaries, visible quota timers, and external editor escape-hatches are seeing superior community satisfaction.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

⚠️ Skills summary generation failed.

---

Here is the **Claude Code Community Digest** for **December 28, 2026**.

---

### Today's Highlights
Community activity over the past 24 hours focused heavily on usage tracking visibility, remote control stability, and OS-level sandbox constraints. A major surge in discussion occurred around missing usage reset indicators, while developers running agentic workloads hit roadblocks with computer-use keypress collisions on macOS and pseudo-terminal (PTY) restrictions in sandboxed environments.

---

### Releases
*No new releases published in the last 24 hours.*

---

### Hot Issues

1. **[#120099] [BUG] Usage resets disappeared**
   * **Area:** `cost`, `platform:macos` | **Status:** OPEN | **Comments:** 48 | **👍:** 15
   * **Why it matters:** Users report that usage limit reset indicators have completely vanished from the client UI. Developers rely on this data to budget multi-agent sessions, leading to elevated community frustration.
   * [View Issue](https://github.com/anthropics/claude-code/issues/120099)

2. **[#110094] [BUG] Projects: thread replies and coordinator posts never push to the iOS app**
   * **Area:** `cowork`, `platform:ios` | **Status:** OPEN | **Comments:** 11 | **👍:** 10
   * **Why it matters:** Push notifications fail to trigger on iOS when a coordinator agent posts updates or replies in a Claude Code Project. This breaks out-of-band monitoring for long-running remote agent tasks.
   * [View Issue](https://github.com/anthropics/claude-code/issues/110094)

3. **[#120967] [BUG] Computer use (macOS): `Escape` sent by `computer_batch` triggers emergency stop**
   * **Area:** `tools`, `area:desktop`, `platform:macos` | **Status:** OPEN | **Comments:** 2
   * **Why it matters:** When Claude attempts to press `Escape` via automated macOS UI interaction (`computer_batch`), the client intercepts it as a user-initiated emergency break, abruptly ending the session.
   * [View Issue](https://github.com/anthropics/claude-code/issues/120967)

4. **[#104361] [BUG] Desktop Remote Control: 4h idle timeout causes silent disconnects**
   * **Area:** `desktop`, `platform:macos` | **Status:** OPEN | **Comments:** 4 | **👍:** 2
   * **Why it matters:** Remote sessions shut down hard after 4 hours of inactivity without configurable limits. Clients report "host is offline" even when active, with reconnection taking several minutes.
   * [View Issue](https://github.com/anthropics/claude-code/issues/104361)

5. **[#111238] [BUG] VS Code 2.1.328: Long pasted `/compact` commands turn into attachments**
   * **Area:** `vscode`, `regression`, `api:bedrock` | **Status:** OPEN | **Comments:** 4
   * **Why it matters:** A regression introduced in VS Code extension version 2.1.328 converts large text prompts following `/compact` into raw attachments rather than executing the compaction command.
   * [View Issue](https://github.com/anthropics/claude-code/issues/111238)

6. **[#111852] Missing capability: no sandbox setting to allow pseudo-terminals (PTY)**
   * **Area:** `sandbox`, `platform:macos` | **Status:** CLOSED | **Comments:** 3 | **👍:** 2
   * **Why it matters:** The macOS sandbox fails with `operation not permitted` when a sub-agent CLI attempts to create a PTY. This prevents headless developer tooling from executing interactively inside sandboxes.
   * [View Issue](https://github.com/anthropics/claude-code/issues/111852)

7. **[#112059] [BUG] Projects coordinator cannot start a second Remote Control thread on same folder**
   * **Area:** `platform:windows` | **Status:** CLOSED | **Comments:** 2 | **👍:** 1
   * **Why it matters:** When launching parallel local execution threads on the same target directory, the coordinator attaches to the existing thread instead of spawning a new instance.
   * [View Issue](https://github.com/anthropics/claude-code/issues/112059)

8. **[#112054] [BUG] Desktop forked sessions do not receive fork context briefings**
   * **Area:** `core`, `area:desktop`, `platform:windows` | **Status:** CLOSED | **Comments:** 2
   * **Why it matters:** Forking a session in the desktop app fails to pass the CLI's `fork_briefing` downstream, leading to context loss where the agent is unaware it was derived from an existing run.
   * [View Issue](https://github.com/anthropics/claude-code/issues/112054)

9. **[#112044] [BUG] OPUS 5.5 falsely safeguards legitimate biological research**
   * **Area:** `model`, `regression` | **Status:** CLOSED | **Comments:** 2 | **👍:** 1
   * **Why it matters:** Overly strict refusal guardrails in the Opus 5.5 model update blocked legitimate academic and computational biology prompts within Claude Code workflows.
   * [View Issue](https://github.com/anthropics/claude-code/issues/112044)

10. **[#112038] `ui.render`: let a plugin set only the summary line of a `ToolGroup`**
    * **Area:** `tui`, `plugins` | **Status:** CLOSED | **Comments:** 2
    * **Why it matters:** Plugin authors running nested coding agents requested API hooks to customize TUI summary lines (e.g., "Ran 3 commands") without having to take over rendering the entire tool group component.
    * [View Issue](https://github.com/anthropics/claude-code/issues/112038)

---

### Key PR Progress

1. **[#86626] feat: add shell completions (bash, zsh, fish) that stay in sync with installed CLI**
   * **Author:** 5hal1n | **Status:** CLOSED
   * **Summary:** Adds dedicated, zero-dependency shell completion scripts (`completions/claude.bash`, `_claude`, `claude.fish`) supporting legacy systems (including stock macOS Bash 3.2).
   * [View Pull Request](https://github.com/anthropics/claude-code/pull/86626)

---

### Feature Request Trends

* **Custom Workspace & Project Layouts:** Requests persist for persistent multi-directory support per desktop project ([#102552](https://github.com/anthropics/claude-code/issues/102552)) and improved tab management inside IDE panels like VS Code ([#99355](https://github.com/anthropics/claude-code/issues/99355)).
* **TUI & Display Density Controls:** Developers want cleaner transcripts, including options to collapse Claude's reasoning outputs ([#112069](https://github.com/anthropics/claude-code/issues/112069)), typographic hierarchy adjustments ([#112061](https://github.com/anthropics/claude-code/issues/112061)), and point-by-point TUI replies ([#112066](https://github.com/anthropics/claude-code/issues/112066)).
* **Desktop Extension & Mod Hooks:** Growing developer interest in building desktop mods, specifically requesting UI hooks to dock telemetry panels alongside Environment/Context tabs ([#112060](https://github.com/anthropics/claude-code/issues/112060)) and automated model badges ([#112073](https://github.com/anthropics/claude-code/issues/112073)).

---

### Developer Pain Points

* **Cost Attribution & Unexplained Usage:** Opaque usage breakdowns ("Other" vs CLI metrics) and UI glitches hiding token reset timers lead to distrust around billing and quota management.
* **Rigid OS Sandbox Isolation:** Strict sandbox defaults (e.g., blocking `/tmp` writes on macOS or PTY allocations) break common shell patterns like heredocs and headless sub-agent execution.
* **Remote Control Disconnections:** Unannounced timeouts (e.g., hard 4-hour idle drops) disrupt background agent workflows and cause sync drops between desktop hosts and remote/mobile clients.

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

# GitHub Copilot CLI Community Digest (2026-12-28)

## 1. Today's Highlights
The GitHub Copilot CLI community is currently focused on Windows environment stability, specifically addressing networking sandbox boundaries and extended-path normalization for session management. Additionally, recent reports highlight integration friction with Model Context Protocol (MCP) servers upon idle-unloaded chat resumption and workflow progression issues within the desktop app.

---

## 2. Releases
*No new releases in the last 24 hours.*

---

## 3. Hot Issues
1. **[#5580 Windows sandbox blocks direct TCP connection despite hostname and IP allowlist](https://github.com/github/copilot-cli/issues/5580)**  
   * **Why it matters:** Affects Windows users (v1.0.109) trying to connect to internal enterprise servers (like Nexus) behind strict firewall or socket rules (`SocketErrorCode: AccessDenied`, Windows error 10013).  
   * **Community reaction:** Active discussion (6 comments) regarding strict network sandbox enforcement on Windows.
2. **[#5737 Normalize Windows extended-length paths (`\\?\` prefix) in session working directory and sessions list](https://github.com/github/copilot-cli/issues/5737)**  
   * **Why it matters:** Windows extended-length path prefixes fragment the UI, causing the same folder to appear in two distinct forms across the Sessions tab and `/resume` picker.  
   * **Community reaction:** Focuses on improving path readability, folder search relevance, and grouping.
3. **[#5863 Copilot app: plugin's stdio MCP server is sometimes not started when an idle-unloaded chat resumes](https://github.com/github/copilot-cli/issues/5863)**  
   * **Why it matters:** When idle-unloaded chats resume in the desktop app, hooks run normally, but local `stdio` MCP server processes fail to spawn, resulting in empty tool lists.  
   * **Community reaction:** Fresh triage-level bug report impacting persistent multi-turn chat reliability with local MCP plugins.
4. **[#5862 Agent não sai do lugar com o desenvolvimento](https://github.com/github/copilot-cli/issues/5862)**  
   * **Why it matters:** Users experience execution halts mid-flow when attempting complex automation sequences, leading to frustrating workflow stalls and credit consumption concerns.  
   * **Community reaction:** Highlights robustness bottlenecks during long-running agentic loops.
5. **[#5861 The Issues Tab](https://github.com/github/copilot-cli/issues/5861)**  
   * **Why it matters:** Open issues assigned to the user within v1.0.129 fail to surface correctly under the CLI's native Issues tab, breaking project tracking context.  
   * **Community reaction:** Points out a visibility gap between GitHub remote assignments and the local CLI interface.
6. **[#5859 `/diff`: open the current file in an external editor and return to the review](https://github.com/github/copilot-cli/issues/5859)**  
   * **Why it matters:** Developers reviewing agent edits via `/diff` lack a seamless mechanism to hop out to an external editor for quick manual fixes and return back without resetting context.  
   * **Community reaction:** A practical ergonomics request to streamline code review loops.

---

## 4. Key PR Progress
*No pull requests were updated or opened in the last 24 hours.*

---

## 5. Feature Request Trends
* **Workflow Continuity & External Tooling:** Developers want smoother transitions between CLI-native views (like `/diff` or issue management) and external environments or editors without losing current operational context.
* **Session Management Cleanliness:** A strong push for better path canonicalization, normalization, and deduplication across Windows and Unix filesystems.
* **Persistent Integration Reliability:** Better lifecycle management for background extensions and MCP servers, specifically preventing dropped states when chats are unloaded due to idleness.

---

## 6. Developer Pain Points
* **Windows-Specific Edge Cases:** Sandbox network denials (`AccessDenied` errors despite explicit allowlists) and extended-length path formatting (`\\?\` prefixes) continue to disproportionately impact Windows developers.
* **State Resumption Fragility:** Intermittent failures when waking up idle sessions—such as missing MCP server backing processes or unrendered assigned issues—disrupt continuous developer workflows.
* **Agent Stalls:** Long-running agent flows failing silently mid-construction without returning actionable errors, undermining user trust and consuming compute credits.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-28

## 1. Today's Highlights
The OpenCode community is heavily focused on multi-platform stability, handling edge cases in LLM provider round-trips, and improving the responsiveness of both the TUI and Desktop interfaces. While no new releases dropped in the last 24 hours, active discussions on GitHub highlight ongoing efforts to fix PTY daemons, refine local server watchdog policies, and handle provider-specific protocol limitations smoothly.

---

## 2. Releases
*No new releases in the last 24 hours.*

---

## 3. Hot Issues
1. **[#37564: "Auto mode" LLM model classifier auto-approval for permissions](https://github.com/anomalyco/opencode/issues/37564)**  
   *Why it matters:* Proposes implementing automated approval workflows via an LLM model classifier to streamline agentic permissions.  
   *Community Reaction:* Highly popular with 74 thumbs up and 14 comments, showing strong demand for frictionless autonomous execution.
2. **[#58354: Shell tool output containing NUL bytes bricks the session](https://github.com/anomalyco/opencode/issues/58354)**  
   *Why it matters:* Venice AI (and other OpenAI-compatible providers) reject requests containing NUL bytes with a 400 error, instantly bricking sessions.  
   *Community Reaction:* Crucial bug report pointing out input sanitization gaps for shell outputs.
3. **[#64080: PTY daemon fails to reconnect, causing ~5s delays per tool call](https://github.com/anomalyco/opencode/issues/64080)**  
   *Why it matters:* Persistent-PTY handshake failures cause every single shell command to hang for ~5 seconds before timing out and falling back.  
   *Community Reaction:* Performance bottleneck impacting developer experience on macOS and Linux.
4. **[#54146: Cross-provider tool-call IDs exceed length limits and break sessions](https://github.com/anomalyco/opencode/issues/54146)**  
   *Why it matters:* Switching models or providers can inject invalid history lengths that trigger persistent HTTP 400 errors, bricking long sessions.  
   *Community Reaction:* High severity issue impacting long-running tasks.
5. **[#66826: Compaction drops unconsumed tool-result images](https://github.com/anomalyco/opencode/issues/66826)**  
   *Why it matters:* Auto-compaction serialization converts recent context to plain text, dropping images and causing repeated reads.  
   *Community Reaction:* Undermines memory efficiency during auto-compaction.
6. **[#67295: HTTPS_PROXY ignored when running under Node.js](https://github.com/anomalyco/opencode/issues/67295)**  
   *Why it matters:* Embedded or Node.js server runtimes ignore proxy environment variables that the standalone Bun binary respects.  
   *Community Reaction:* Enterprise/restricted network roadblock for Node deployments.
7. **[#76138: Watchdog silently kills stalled local servers after 3×2s timeouts](https://github.com/anomalyco/opencode/issues/76138)**  
   *Why it matters:* Desktop health watchdogs can prematurely kill heavily loaded local servers, discarding PTY handoffs and unbinding sessions.  
   *Community Reaction:* Source of unexpected drops during heavy agent tasks.
8. **[#69634: Compaction livelocks session with "Nothing to compact yet"](https://github.com/anomalyco/opencode/issues/69634)**  
   *Why it matters:* Small local-model windows close to the compaction buffer trigger hard aborts, locking the conversation loop.  
   *Community Reaction:* Critical for users running local models via llama.cpp.
9. **[#64317: Closing worktree sessions leaves orphaned Pty shells locking Windows directories](https://github.com/anomalyco/opencode/issues/64317)**  
   *Why it matters:* Orphaned background shells prevent directory cleanup and deletion on Windows environments.  
   *Community Reaction:* Frustrating filesystem lock bug for Windows users.
10. **[#67418: TUI plugin focused_editor listener hangs TUI at 100% CPU](https://github.com/anomalyco/opencode/issues/67418)**  
    *Why it matters:* Reactive signal loops between plugin listeners trigger infinite compute loops and memory growth.  
    *Community Reaction:* High-priority crash/freeze report for TUI plugin developers.

---

## 4. Key PR Progress
1. **[#76740: reject WAV files with no audio data in read](https://github.com/anomalyco/opencode/pull/76740)**  
   *Description:* Fixes local validation for the `read` tool, catching empty/header-only WAV files before they reach OpenAI.
2. **[#76736: keep compact session header fit across plugin slot updates](https://github.com/anomalyco/opencode/pull/76736)**  
   *Description:* Prevents desktop session headers from jumping or resetting when a plugin updates a `session.header` slot in place.
3. **[#76729: allow local file previews when HOME is under /usr](https://github.com/anomalyco/opencode/pull/76729)**  
   *Description:* Adjusts local preview safety rules to support environments where `$HOME` paths live under `/usr/` (e.g., BSD-style setups).
4. **[#76731: add floating v2 docker tag](https://github.com/anomalyco/opencode/pull/76731)**  
   *Description:* Adds a stable, floating docker tag to track the v2 release pipeline automatically.
5. **[#76730: untrack focus and blur calls inside reactive effects](https://github.com/anomalyco/opencode/pull/76730)**  
   *Description:* Fixes issue #67418 by ensuring `CliRenderer.changeFocus()` avoids runaway reactive loops in Solid signals.
6. **[#66581: add Galician translation for V2](https://github.com/anomalyco/opencode/pull/66581)**  
   *Description:* Expands OpenCode's localization footprint by adding full Galician (`gl`) support across V2.
7. **[#66842: concurrent server adds, ACP elicitations and tool name hints](https://github.com/anomalyco/opencode/pull/66842)**  
   *Description:* Combines multiple fixes for ACP protocol integration, ensuring proper concurrent MCP server bootstrapping.
8. **[#66836: save reusable Code Mode tools with tool.define](https://github.com/anomalyco/opencode/pull/66836)**  
   *Description:* Introduces a `codemode_tools` flag allowing Code Mode scripts to register and invoke reusable custom tools locally.
9. **[#66802: windows paths, shell quoting and pty cleanup](https://github.com/anomalyco/opencode/pull/66802)**  
   *Description:* Comprehensive cleanup addressing Windows path resolutions, shell command quoting, and orphaned PTY session terminations.
10. **[#66801: resume a goal with the composer's agent and model](https://github.com/anomalyco/opencode/pull/66801)**  
    *Description:* Ensures that staging an agent or model in the desktop composer correctly propagates when resuming sessions.

---

## 5. Feature Request Trends
* **Autonomous Permission Workflows:** Users want intelligent auto-approval classifiers ("Auto mode") to bypass repetitive permission prompts for trusted agentic actions.
* **Multi-Directory Project Support:** Greater requests to handle complex microservice layouts with per-session directory scoping across the TUI and Desktop app.
* **Local Model Compatibility:** Better guardrails, buffer handling, and graceful fallbacks for smaller context windows common in local inference engines (e.g., llama.cpp).

---

## 6. Developer Pain Points
* **Environment-Specific Shell & Path Issues:** Windows users continue to encounter path locks from orphaned PTY daemons, quote-mangling bugs in nested shells (`cmd /c`), and encoding discrepancies (`Windows-1252` vs `UTF-8`).
* **Session-Bricking Protocol Errors:** Cross-provider tool-call ID length mismatches and unexpected binary payloads (like NUL bytes or empty audio formats) can permanently corrupt session state history.
* **Network & Proxy Discrepancies:** Inconsistent behavior between the standalone Bun binary and Node.js-embedded runtimes regarding proxy rules (`HTTPS_PROXY`).

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi Community Digest: 2026-12-28

## 1. Today's Highlights
The community focus today is heavily concentrated on stabilizing the **Pi Roam** ecosystem, with a surge in plugin developer activity and refinements to session management. A significant amount of technical debt regarding agent lifecycles, caching mechanisms, and UI responsiveness is being actively addressed, alongside a push for more flexible plugin integration patterns.

## 2. Releases
*No new releases in the last 24 hours.*

## 3. Hot Issues
*   **[#10956] cacheWarming "idle" Failure:** A critical issue where `cacheWarming: "idle"` fails to trigger when extensions handle `turn_end`, causing sessions to prematurely mark as inactive. (25 comments, 10 👍) [Link](https://github.com/earendil-works/pi/issues/10956)
*   **[#3200] Multimodal Prompting:** Request to extend the `prompt` RPC command to support video and audio, allowing for richer model interaction beyond simple images. (20 comments, 13 👍) [Link](https://github.com/earendil-works/pi/issues/3200)
*   **[#5886] AgentSession Lifecycle Bugs:** A meta-issue tracking recurring failures in post-run logic where session settlement and continuation states become desynced. (17 comments, 4 👍) [Link](https://github.com/earendil-works/pi/issues/5886)
*   **[#13531] Safari/WebKit Scroll Jumps:** A UX issue causing the transcript to jump during scrolling in long sessions, severely impacting readability on macOS. [Link](https://github.com/earendil-works/pi/issues/13531)
*   **[#11921] MCP Tool Discovery:** Users report that direct MCP tools are not being named in the system prompt, causing the `tool-search` function to fail. [Link](https://github.com/earendil-works/pi/issues/11921)
*   **[#13757] Thinking Signature Wire Limits:** A major crash scenario where excessive `thinkingSignature` fields exceed the 16 MiB wire limit, preventing session loading. [Link](https://github.com/earendil-works/pi/issues/13757)
*   **[#13752] Input Buffering Conflict:** Conflict between slash commands and buffered inputs where the agent rejects new messages while processing. [Link](https://github.com/earendil-works/pi/issues/13752)
*   **[#13677] PWA Auth Issues:** Users are reporting that the Pi Roam iOS PWA loses sign-in state and QR scanning redirects to Safari, hindering mobile usage. [Link](https://github.com/earendil-works/pi/issues/13677)
*   **[#13719] Plugin Hot-Reload Hangs:** A CPU-intensive infinite loop triggered when hot-reloading plugins that use `McpSignInSources`. [Link](https://github.com/earendil-works/pi/issues/13719)
*   **[#13742] Canvas CJK Rendering:** Agent-side issues where non-ASCII/CJK characters are rendered as empty outlined boxes in PNG exports. [Link](https://github.com/earendil-works/pi/issues/13742)

## 4. Key PR Progress
*   **[#13737] `preserve_session` RPC:** Adds a crucial command for hosts to signal session hibernation, ensuring extensions can maintain state during idle periods. [Link](https://github.com/earendil-works/pi/pull/13737)
*(Note: Only one PR was updated in the last 24h.)*

## 5. Feature Request Trends
*   **Deep Plugin Integration:** High demand for native sidebar groups, customizable tool-card replacement logic, and more efficient plugin build reuse across restarts.
*   **Local/Home-lab UX:** Requests for running Pi Roam on plain-HTTP addresses for private networks and improved recovery paths for archived sessions.
*   **Global Accessibility:** Active community-led efforts to expand localization (e.g., Russian language support).

## 6. Developer Pain Points
*   **Dependency/Build Friction:** Frequent "plugin root" errors when importing built-in contracts and missing documentation in NPM packages are slowing down developers building custom plugins.
*   **Session Bloat:** Developers are struggling with performance degradation in long sessions, specifically regarding archived subagents and large image-heavy tool results.
*   **System Message Stability:** The compaction mechanism is causing freezes by snapshotting stale messages, creating race conditions during mid-conversation updates.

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