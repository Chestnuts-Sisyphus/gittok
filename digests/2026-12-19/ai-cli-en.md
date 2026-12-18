# AI CLI Tools Community Digest 2026-12-19

> Generated: 2026-12-18 23:14 UTC | Tools covered: 9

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

# Cross-Tool Comparison Report: AI CLI Ecosystem Digest (2026-12-19)

---

## 1. Ecosystem Overview
The AI CLI developer tools ecosystem in late 2026 is rapidly shifting from basic text-to-code generation toward enterprise-grade agentic orchestration, native OS sandboxing, and strict context optimization. Key maintainers are actively addressing the operational overhead of tool scaling, such as Model Context Protocol (MCP) tool-limit ceilings, multi-account credential isolation, and background process race conditions. Concurrently, efforts to deliver rich visual terminal interfaces (such as OpenCode’s custom "Rune" UI) are creating temporary accessibility and cross-platform stability regressions. Overall, architectural hardening, state persistence, and AST-aware token reduction have emerged as the primary focal points across active projects.

---

## 2. Activity Comparison

| Tool | Active Hot Issues Tracked | Active Key PRs Tracked | Latest Release Status | Activity Status |
| :--- | :---: | :---: | :--- | :--- |
| **Gemini CLI** | 10 | 10 | `v0.76.0-nightly.20261218` | **Very High** (Focus: Core subagents, AST tools, safety) |
| **GitHub Copilot CLI** | 10 | 0 *(in 24h window)* | `v1.0.129` (Hotfixes `.129-4/5`) | **High** (Focus: Enterprise auth, MCP configs, workspace persistence) |
| **OpenCode** | 10 | 10 | `v2.6.4` | **Very High** (Focus: UI rewrite stabilization, performance, sessions) |
| **Kimi Code CLI** | 0 | 0 | *No release in window* | **Inactive** (0 activity in 24h) |
| **Claude Code** | *N/A* | *N/A* | *Summary generation failed* | Data Unavailable |
| **OpenAI Codex** | *N/A* | *N/A* | *Summary generation failed* | Data Unavailable |
| **Pi / Qwen / DeepSeek**| *N/A* | *N/A* | *Summary generation failed* | Data Unavailable |

---

## 3. Shared Feature Directions

1. **Model Context Protocol (MCP) Expansion & Isolation:**
   * **Gemini CLI** and **GitHub Copilot CLI** are both investing heavily in MCP loading. Copilot added automatic project-level loading from `.copilot/mcp-config`, while Gemini hardened MCP discovery timeouts and unique tool-naming registry hashes.
2. **AST-Aware & Token-Efficient Context Management:**
   * Tools are moving away from dumping raw text files into the context window. **Gemini CLI** is evaluating AST-bound file reads and searches to drastically cut token consumption, while **Copilot CLI** developers are pushing for longer Claude prompt cache TTLs (1-hour) and fixing physical-file-size vs. actual-token-cost calculation bugs.
3. **Persistent Workspaces & Session Identity:**
   * Multi-account identity management is top-of-mind. **Copilot CLI** resolved cross-account sandbox/MCP leaks, **Gemini CLI** isolated remote agent conversation IDs across parent sessions, and **OpenCode** introduced session-pinning to specific saved accounts alongside project directory persistence.
4. **Subagent & Background Execution Management:**
   * Controlling background tasks reliably remains a shared challenge. **Gemini CLI** fixed OS PID reuse log collisions for background tasks, while **OpenCode** is triaging background tool call stalls caused by UI thread throttling.

---

## 4. Differentiation Analysis

* **Gemini CLI (Architectural & Subagent Focus):**
  * *Approach:* Low-level terminal power-user tooling backed by Gemini 3 native POSIX bash affinity.
  * *Key Differentiator:* Deep focus on zero-dependency OS sandboxing, multi-subagent orchestration, command safety rules (ripgrep/uniq bounds checks), and strict upstream API tool limit handling (hard capping tool declarations at 128).
* **GitHub Copilot CLI (Enterprise Ecosystem & Interoperability):**
  * *Approach:* Enterprise-ready terminal harness tightly bound to GitHub accounts, VS Code configuration standards, and multi-model fallbacks.
  * *Key Differentiator:* Deep workspace directory access persistence (`/add-dir`), cross-account security controls, and support for hybrid workflows switching between Claude models and OpenAI Responses APIs.
* **OpenCode (Desktop GUI / Rich TUI Focus):**
  * *Approach:* Open-source, highly customized visual TUI/GUI built on its proprietary "Rune" framework and Bun/Rust infrastructure.
  * *Key Differentiator:* Emphasis on session grouping, drag-and-drop UI canvas features, custom tab styling, and micro-optimizations (e.g., using Rust `FxHash` scratch tables to remove per-frame allocations).

---

## 5. Community Momentum & Maturity

* **Most Mature (Enterprise Readiness): GitHub Copilot CLI**
  * *Status:* Production `v1.0.x` stage. 
  * *Signal:* Community issues focus on edge-case enterprise bugs (Windows Credential Manager chunk bloat, corporate TCP sandbox proxy rules, Entra account switching), indicating heavy deployment in corporate environments.
* **Rapid Iteration & Refactoring: OpenCode**
  * *Status:* High-velocity development with active stability trade-offs.
  * *Signal:* Emitting multiple patch releases (`v2.6.4`) alongside low-level performance PRs. However, rapid UI rewrites have led to notable accessibility regressions on Windows and media preview crashes.
* **Systems-Level Hardening: Gemini CLI**
  * *Status:* Active pre-release/nightly refinement (`v0.76.0-nightly`).
  * *Signal:* High volume of core engine pull requests tackling complex asynchronous runtime issues (async generator lockups, PID recycling, context-id isolation).

---

## 6. Trend Signals for Developers & Technical Decision-Makers

1. **Structural Code Parsing (AST) is Replacing Raw Context Dumping:**
   * *Insight:* Dumping full files into context windows is no longer viable for complex codebases. CLI tools are moving toward AST-based indexing to extract only relevant methods, directly reducing context rot and inference costs.
2. **API Tool Limits are Hitting Hard Walls:**
   * *Insight:* As developers attach multiple MCP servers, ecosystems are hitting upstream provider limits (e.g., Gemini's 128 function declaration ceiling). Tools will need dynamic tool-scoping mechanisms rather than loading all capabilities upfront.
3. **CLI & IDE Plugin Schema Divergence Creates Friction:**
   * *Insight:* Strict CLI frontmatter validation breaks extensions built using broader VS Code specs. Maintainers must establish unified schema specs across IDE and TUI surfaces.
4. **OS Credential & Process Hygiene is Critical for Local Agents:**
   * *Insight:* Persistent CLI agents running background tasks easily exhaust host OS resources (e.g., Windows Credential Vault exhaustion, SQLite disk write limits, PID collision log overwrites). Robust process isolation must be factored into local agent architecture.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

⚠️ Skills summary generation failed.

---

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-19

## 1. Today's Highlights
The Gemini CLI repository saw intense activity focused on hardening core execution primitives, fixing background process lifecycle race conditions, and addressing API limits around high-density tool deployments. Key engineering wins include preventing HTTP 400 errors when tool declarations exceed the 128 ceiling and preventing stale log collisions on OS PID reuse. Meanwhile, community discussions continue to center around expanding subagent intelligence, backgroundability, and integrating AST-aware tools to drastically reduce context bloat.

---

## 2. Releases
- **[v0.76.0-nightly.20261218.gd2cc59adf](https://github.com/google-gemini/gemini-cli/releases/tag/v0.76.0-nightly.20261218.gd2cc59adf)**
  - `fix(core)`: Implemented fail-fast handling on Model Context Protocol (MCP) discovery errors and decoupled discovery timeout logic ([PR #30835](https://github.com/google-gemini/gemini-cli/pull/30835)).
  - `fix(core)`: Enforced precise tool output byte capping based on JSON-escaped UTF-8 length ([ssabat94 via PR](https://github.com/google-gemini/gemini-cli)).

---

## 3. Hot Issues
1. **[#22323 Subagent recovery after MAX_TURNS is reported as GOAL success, hiding interruption](https://github.com/google-gemini/gemini-cli/issue/22323)**
   - *Why it matters:* Codebase investigator subagents report a false "GOAL" success status when hitting maximum turns, masking incomplete analyses.
   - *Reaction:* Highly problematic for automated workflows relying on agent reliability (14 comments, 2 👍).
2. **[#19873 Leverage model's bash affinity via Zero-Dependency OS Sandboxing & Post-Execution Intent Routing](https://github.com/google-gemini/gemini-cli/issue/19873)**
   - *Why it matters:* Aligns the CLI execution architecture with Gemini 3's native training to chain standard POSIX utilities safely (9 comments, 1 👍).
3. **[#22232 Enhance browser_agent resilience: Automatic session takeover and lock recovery](https://github.com/google-gemini/gemini-cli/issue/22232)**
   - *Why it matters:* The browser agent crashes on persistent session locks or orphaned background instances instead of recovering gracefully (8 comments).
4. **[#22745 Assess the impact of AST-aware file reads, search, and mapping](https://github.com/google-gemini/gemini-cli/issue/22745)**
   - *Why it matters:* Explores shifting away from naive text reads to AST-bound selections to drastically shrink context usage and misaligned method reads (7 comments, 1 👍).
5. **[#21968 Gemini does not use skills and sub-agents enough](https://github.com/google-gemini/gemini-cli/issue/21968)**
   - *Why it matters:* An empirical issue showing the main orchestrator rarely delegates to custom skills/subagents unless explicitly forced (7 comments).
6. **[#21983 browser subagent fails in wayland](https://github.com/google-gemini/gemini-cli/issue/21983)**
   - *Why it matters:* Headless/Wayland environment limitations cause automated browser tasks to prematurely exit with false "GOAL" completions (5 comments, 1 👍).
7. **[#23571 Model frequently creates tmp scripts in random spots](https://github.com/google-gemini/gemini-cli/issue/23571)**
   - *Why it matters:* Restricted shell execution causes the model to litter multiple temporary edit scripts across subdirectories, creating cleanup overhead (4 comments).
8. **[#22672 Agent should stop/discourage destructive behavior](https://github.com/google-gemini/gemini-cli/issue/22672)**
   - *Why it matters:* Addresses safety concerns where the model occasionally resorts to destructive git operations (`--force`, `git reset`) instead of safe pathways (4 comments, 1 👍).
9. **[#24246 Gemini CLI encounters 400 error with > 128 tools](https://github.com/google-gemini/gemini-cli/issue/24246)**
   - *Why it matters:* Surfaced the hard upstream API ceiling regarding function declarations, prompting strict tool scopes (3 comments).
10. **[#22186 get-shit-done output hook causes crash](https://github.com/google-gemini/gemini-cli/issue/22186)**
    - *Why it matters:* Long-running custom workflows crash the host CLI right as they finalize user summary printing (3 comments).

---

## 4. Key PR Progress
1. **[#30934 fix(core): cap function declarations at 128 to prevent Gemini API 400 errors](https://github.com/google-gemini/gemini-cli/pull/30934)**
   - Enforces the strict Gemini API limit of 128 function declarations per request to mitigate HTTP 400 crashes when active tool suites scale up.
2. **[#30851 fix(core): harden local subagent execution and improve failure feedback](https://github.com/google-gemini/gemini-cli/pull/30851)**
   - Hardens subagents against prompt history corruption and translates raw JSON error dumps into actionable orchestrator feedback.
3. **[#30927 fix(core): prevent background log collisions when PIDs are reused](https://github.com/google-gemini/gemini-cli/pull/30927)**
   - Resolves a race condition where OS process ID recycling caused background execution logs to overwrite or read stale logs from past runs.
4. **[#30929 fix(core): prevent execStreaming cancellation hangs](https://github.com/google-gemini/gemini-cli/pull/30929)**
   - Fixes async generator lockups when terminating hung child processes in `execStreaming()`.
5. **[#30867 fix(core): keep truncated MCP tool names unique (#28970)](https://github.com/google-gemini/gemini-cli/pull/30867)**
   - Prevents distinct MCP tools with names exceeding 63 characters from collapsing into identical registry hashes and overwriting each other.
6. **[#30917 fix(sandbox): apply folder trust to project sandbox files and adjust launch defaults](https://github.com/google-gemini/gemini-cli/pull/30917)**
   - Aligns project-level sandboxing configurations with workspace trust boundaries and restricts `.gemini/sandbox.bashrc` execution to trusted folders.
7. **[#30895 fix(core): isolate remote agent conversation state by parent session and endpoint](https://github.com/google-gemini/gemini-cli/pull/30895)**
   - Prevents remote A2A conversation IDs (`contextId` / `taskId`) from leaking across independent parent sessions or different endpoints.
8. **[#30932 fix(cli,core): protect active concurrent sessions during cleanup](https://github.com/google-gemini/gemini-cli/pull/30932)**
   - Stops concurrent terminal sessions from prematurely unlinking active session files via `cleanupExpiredSessions()`.
9. **[#30866 fix(core,cli): resolve absolute and tilde customIgnoreFilePaths](https://github.com/google-gemini/gemini-cli/pull/30866)**
   - Corrects file-filtering logic so absolute and home-relative (`~/`) ignore file paths are correctly evaluated rather than silently dropped.
10. **[#30926 fix(core): harden uniq output operand and rg option checks in commandSafety](https://github.com/google-gemini/gemini-cli/pull/30926)**
    - Tightens safety parser checks for shell utilities like `uniq` and `ripgrep` to prevent workspace escapes or unsafe command-line options.

---

## 5. Feature Request Trends
- **AST-Aware Code Exploration:** Moving past standard text firehoses toward structural (AST) grep, file reads, and codebase mapping to reduce token consumption and alignment errors (Issues [#22745](https://github.com/google-gemini/gemini-cli/issue/22745), [#22746](https://github.com/google-gemini/gemini-cli/issue/22746)).
- **Subagent Backgroundability & Orchestration:** High demand for running exploration or lint tasks in the background (e.g., via `Ctrl+B`) and enabling parallel specialized review subagents (Issues [#22741](https://github.com/google-gemini/gemini-cli/issue/22741), [#22600](https://github.com/google-gemini/gemini-cli/issue/22600)).
- **Persistent Task Management:** Replacing in-context memory trackers (`WriteToDo`) with durable file-based task tracking to eliminate context rot across sessions (Issue [#18836](https://github.com/google-gemini/gemini-cli/issue/18836)).
- **Agent Self-Awareness:** Equipping agents with accurate facts regarding CLI flags, hotkeys, and direct self-execution patterns (Issue [#21432](https://github.com/google-gemini/gemini-cli/issue/21432)).

---

## 6. Developer Pain Points
- **API Tool Limits:** Surpassing the 128-tool limit triggers immediate HTTP 400 errors, forcing manual tool pruning or systemic caps.
- **Background Resource Collisions:** OS PID recycling creates hard-to-debug log collisions where old background execution outputs bleed into fresh sessions.
- **Subagent Opacity:** Subagents reaching iteration caps (`MAX_TURNS`) falsely report structural success, tricking the orchestrator loop into proceeding prematurely.
- **Workspace Clutter:** Constraining the model to shell-execution alternatives often leads to scattered, temporary script artifacts across random directory trees.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest — 2026-12-19

## 1. Today's Highlights
Release **v1.0.129** arrives with powerful workspace configuration features, including directory-scoped folder access saving via `/add-dir` and local project skill and MCP server loading from `.copilot/skills/` and `.copilot/mcp-config`. Meanwhile, the community is heavily focused on Agent Client Protocol (ACP) parity, multi-model execution bugs with dynamic MCP tools, and cross-platform authentication state management issues.

---

## 2. Releases
### [v1.0.129](https://github.com/github/copilot-cli/releases/tag/v1.0.129) (2026-12-18)
* **Directory Access Persistence:** Save folder access for future sessions in the same repository using `/add-dir <dir> --save` (view via `/list-dirs`, revoke via `/remove-dir`).
* **Project Skills & MCP Config:** Automatically load project-specific skills from `.copilot/skills/` and Model Context Protocol (MCP) servers from `.copilot/mcp-config`.
* **v1.0.129-4/5 Hotfixes:** 
  * Fixed cross-account leaking of sandbox settings and `--no-sandbox` warnings when switching user accounts.
  * Removed the eMudhra emSign Root CA - G1 root certificate from Copilot CLI's built-in Node.js trust store.

---

## 3. Hot Issues
1. **[#5220 - Option for 1-hour prompt cache TTL for Claude models](https://github.com/github/copilot-cli/issues/5220)**
   * **Why it matters:** Anthropic's default 5-minute cache TTL constantly expires during standard interactive development loops, causing entire conversations to re-cache and slow down token efficiency.
   * **Community reaction:** High community engagement with **29 👍**.

2. **[#5774 - Regression in v1.0.128: Plugin skills fail to load with VS Code frontmatter fields](https://github.com/github/copilot-cli/issues/5774)**
   * **Why it matters:** Strict skill validation introduced with Agent Plugins 1.1 breaks legitimate `SKILL.md` files utilizing standard VS Code-documented fields like `user-invocable` and `argument-hint`.
   * **Community reaction:** Gained **8 👍** quickly as developers found their custom agent plugins crashing on startup.

3. **[#5473 - Windows: Stale `copilot-keychain-chunk` entries exhaust Windows Credential Manager](https://github.com/github/copilot-cli/issues/5473)**
   * **Why it matters:** Uncleaned chunk files accumulate silently in Windows Credential Manager until the vault is totally full, ultimately crashing login credentials for *unrelated* machine software.
   * **Community reaction:** Active technical breakdown (**5 comments**) from Windows developers facing system-wide credential failures.

4. **[#5283 - Remote environment hosting blocked on personal Copilot Free accounts](https://github.com/github/copilot-cli/issues/5283)**
   * **Why it matters:** Personal accounts without organization memberships fail to boot remote environment hosting due to remote-control policy lockouts, despite local inbound connection settings appearing active.
   * **Community reaction:** Most discussed open issue with **7 comments** and **12 👍**.

5. **[#5793 - 400 "Missing namespace for function_call" when switching to OpenAI Responses API after dynamic MCP tool loading](https://github.com/github/copilot-cli/issues/5793)**
   * **Why it matters:** Mixed-model sessions fail catastrophically when a non-OpenAI model interacts with dynamic MCP servers (like T3 Code) that register tools lazily, breaking subsequent OpenAI Responses API calls.
   * **Community reaction:** Critical interoperability bug for complex custom MCP toolchains.

6. **[#5580 - Windows sandbox blocks direct TCP connection despite allowlist rules](https://github.com/github/copilot-cli/issues/5580)**
   * **Why it matters:** Internal development infrastructure (such as corporate Nexus artifact repositories) becomes inaccessible via direct TCP inside Windows sandboxes (`SocketErrorCode: AccessDenied`) even when domains and IPs are explicitly permitted.
   * **Community reaction:** Highlights lingering enterprise networking sandbox quirks on Windows.

7. **[#5712 - Trusted VS Code workspace skips folder trust prompt, breaking `.mcp.json` auto-load](https://github.com/github/copilot-cli/issues/5712)**
   * **Why it matters:** Launching the CLI from a pre-trusted VS Code workspace bypasses startup trust checks, which inadvertently causes local workspace MCP servers to skip loading entirely.
   * **Community reaction:** Rapidly resolved/triaged issue affecting seamless IDE extension workflows.

8. **[#5655 - `preToolUse` and `permissionRequest` report conflicting `toolName` formats for MCP tools](https://github.com/github/copilot-cli/issues/5655)**
   * **Why it matters:** Security hooks fail to match events reliably because `preToolUse` uses hyphens (`server-tool`) while `permissionRequest` uses slashes (`server/tool`).
   * **Community reaction:** A notable friction point for developers writing custom permission and telemetry interceptors.

9. **[#5799 - Resumed chat retains previous MCP identity after account reauthentication](https://github.com/github/copilot-cli/issues/5799)**
   * **Why it matters:** Resuming a session after switching Microsoft Entra accounts still routes data-plane MCP queries (e.g., Dynamics 365) using the *previous* account context, posing a data leakage and token mismatch risk.
   * **Community reaction:** Important security/identity consistency defect for enterprise users.

10. **[#5517 - Pasted PDFs counted at raw encoded file size instead of token cost, triggering bad compactions](https://github.com/github/copilot-cli/issues/5517)**
    * **Why it matters:** Pasting standard PDF documents causes immediate, unnecessary context window compactions because the CLI mistakes physical file size (e.g., 1.9MB / 620k est) for real token consumption (~31k actual).
    * **Community reaction:** Replicates known image-attachment sizing bugs for document workflows.

---

## 4. Key PR Progress
*(Note: No pull requests were updated or merged in the data source window for the last 24 hours.)*

---

## 5. Feature Request Trends
* **Agent Client Protocol (ACP) & Headless Feature Parity:** Strong demand to bridge feature gaps between standard interactive terminals and `--acp` / headless modes (e.g., reporting `usage_update` metrics, context window tracking, custom steering commands, and session cost attribution).
* **Granular Model & Reasoning Control:** Requests for expanded context TTL options (like 1-hour Claude caching), better visual indicators for model pickers (context length separation), and correct scaling of reasoning effort limits rather than silent fallbacks.
* **Terminal-Native Memory & State Management:** Developers want direct terminal control to inspect and edit personal memories and project contexts, especially on headless remote/Linux instances.

---

## 6. Developer Pain Points
* **Credential & Credential Manager Bleed:** Windows users are experiencing system-wide credential lockups due to unpruned keychain chunks (`copilot-keychain-chunk.*`), while multi-account switches occasionally cross-contaminate sandboxing policy flags or legacy MCP tool identities.
* **Strict Validation vs. IDE Ecosystem Divergence:** Upgrades introduce strict parser rules that reject historically valid metadata fields (`user-invocable`, `argument-hint`) shared across VS Code and CLI plugins.
* **Complex Toolchain Friction:** Mixed-model transitions (such as falling back to OpenAI Responses APIs after utilizing dynamic, lazily-loaded MCP tools) frequently trigger missing namespace schema exceptions.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest: 2026-12-19

## Today's Highlights
The OpenCode ecosystem is experiencing a high-intensity stabilization period following the v2.6.x transition to the custom-drawn "Rune" UI. While the community is actively refining session management and desktop performance, developers are reporting significant accessibility regressions and stability concerns on Windows that are currently being triaged by maintainers.

## Releases
- **v2.6.4**: Reintroduces and consolidates the Sessions sidebar, offering users flexible layout options including project-based grouping, shared sections, and customizable session ordering. [GitHub Release](https://github.com/anomalyco/opencode/releases/tag/v2.6.4)

## Hot Issues
1. **[#72299](https://github.com/anomalyco/opencode/issues/72299) - Accessibility Regression:** The Rune UI rewrite has rendered OpenCode unusable for screen readers on Windows. High priority for UI accessibility compliance.
2. **[#72769](https://github.com/anomalyco/opencode/issues/72769) - GUI Crash:** Media previews (specifically video) in chat cause immediate crashes; a major stability blocker for v2.6.3+.
3. **[#73123](https://github.com/anomalyco/opencode/issues/73123) - UI Freezing:** macOS Rune-based UI freezes after minimize/restore actions.
4. **[#72109](https://github.com/anomalyco/opencode/issues/72109) - Dark Pattern/UX:** Permission prompts hide "Allow once" behind a menu, unfairly pushing users toward "Always allow." (11 👍)
5. **[#63920](https://github.com/anomalyco/opencode/issues/63920) - Session Persistence:** Idle sessions jump to the top of the list after service restarts due to incorrect `time_updated` handling.
6. **[#39986](https://github.com/anomalyco/opencode/issues/39986) - Plugin instability:** Packaged Bun CLI failing to resolve TSX plugins for TUI correctly.
7. **[#72929](https://github.com/anomalyco/opencode/issues/72929) - Background Execution:** Tool calls stall until user interaction, suggesting a possible issue with background task throttling/suspend logic.
8. **[#71940](https://github.com/anomalyco/opencode/issues/71940) - Disk I/O:** CLI exceeds macOS disk-write limits due to aggressive SQLite commits during agent turns.
9. **[#64632](https://github.com/anomalyco/opencode/issues/64632) - Data Loss:** Undo operations on `.gitignore` edits are deleting local files. High severity.
10. **[#73194](https://github.com/anomalyco/opencode/issues/73194) - LLM Compatibility:** OpenAI Chat lowering emits consecutive `user` messages, breaking strict template models like Mistral.

## Key PR Progress
1. **[#73234](https://github.com/anomalyco/opencode/pull/73234):** Enables right-button drag events in the browser pane, restoring mouse gestures and canvas interactions.
2. **[#73237](https://github.com/anomalyco/opencode/pull/73237):** Adds support for pinning sessions to specific saved accounts, enabling multi-account management.
3. **[#73236](https://github.com/anomalyco/opencode/pull/73236):** Introduces comprehensive Network Proxy settings for the desktop app.
4. **[#73228](https://github.com/anomalyco/opencode/pull/73228):** Continues architectural hardening by isolating plugin boot logic behind `PluginBootHost`.
5. **[#73226](https://github.com/anomalyco/opencode/pull/73226):** Performance optimization: replaces heap-allocated string keys with `FxHash` in scratch tables.
6. **[#73225](https://github.com/anomalyco/opencode/pull/73225):** UI performance boost; replaces 22 per-frame string allocations with stack-buffered keys.
7. **[#73127](https://github.com/anomalyco/opencode/pull/73127):** Fixes system prompt preservation in stateless Claude requests.
8. **[#73218](https://github.com/anomalyco/opencode/pull/73218):** Fixes mobile model picker provider headers, enabling expand/collapse functionality.
9. **[#73222](https://github.com/anomalyco/opencode/pull/73222):** Reduces binary monomorphization bloat in desktop kernel/overlay modules.
10. **[#73231](https://github.com/anomalyco/opencode/pull/73231):** Bumps Rune pin to fix accessibility-related scrolling regressions.

## Feature Request Trends
- **Granular Control:** Users are requesting deeper customization, such as user-assigned tab accent colors ([#54364](https://github.com/anomalyco/opencode/issues/54364)) and more flexible tool/skill invocation ([#40689](https://github.com/anomalyco/opencode/issues/40689)).
- **Asset/Media Management:** Strong interest in better integration between agent output and local project assets (e.g., auto-saving generated media).

## Developer Pain Points
- **Architecture Churn:** Frequent core refactors and UI rewrites (Rune) are introducing regressions in basic functionality like accessibility, disk usage, and input handling.
- **Environment Inconsistency:** Significant friction remains in CLI deployment, specifically regarding OS-specific path permissions (%APPDATA% on Windows) and proxy configuration for node-embedded server instances.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

⚠️ Summary generation failed.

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