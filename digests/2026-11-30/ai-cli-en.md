# AI CLI Tools Community Digest 2026-11-30

> Generated: 2026-11-30 01:42 UTC | Tools covered: 9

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

# AI Developer Tools Community Digest: Cross-Tool Comparison Report
**Date:** November 30, 2026  
**Analyzed Tools:** Gemini CLI, GitHub Copilot CLI, OpenCode *(Note: Claude Code, OpenAI Codex, Pi, Qwen Code, and DeepSeek TUI summaries were unavailable for this reporting cycle; Kimi Code CLI reported zero activity).*

---

## 1. Ecosystem Overview
The AI CLI ecosystem is undergoing a clear transition from basic code-completion interfaces to fully autonomous, multi-agent developer runtimes. Today’s landscape is dominated by efforts to stabilize Model Context Protocol (MCP) integrations, mitigate context window exhaustion caused by verbose system tools, and improve multi-agent orchestration reliability. As frameworks push deeper into environment execution and agent swarms, cross-platform stability (WSL2, Wayland, Windows process management) and authentic fault-reporting have surfaced as major engineering priorities across all active maintainer groups.

---

## 2. Activity Comparison

| AI CLI Tool | Hot Issues Count | Active PRs Count | Release Status | Primary Focus / Notes |
| :--- | :---: | :---: | :---: | :--- |
| **Gemini CLI** | 10 | 10 | No releases (24h) | Subagent reliability, AST-aware indexing, WSL2/Wayland UI stability |
| **GitHub Copilot CLI** | 10 | 0 reported | No releases (24h) | MCP OAuth credential stability, context bloat reduction, UI localization |
| **OpenCode** | 10 | 10 | **v2.4.3 Released** | Swarm agent scaling, Desktop automation GUI, cross-platform sandbox isolation |
| **Kimi Code CLI** | 0 | 0 | No activity (24h) | Stale / Inactive during this window |
| **Claude Code / Codex / Others** | N/A | N/A | N/A | Summary generation failed |

---

## 3. Shared Feature Directions

Across Gemini CLI, GitHub Copilot CLI, and OpenCode, three core operational requirements have emerged across independent maintainer channels:

1. **Model Context Protocol (MCP) Authentication & Lifecycle Resilience**
   * **Needs:** Background OAuth token refresh persistence, standard callback port handling, and robust stdio crash recovery.
   * **Evidence:** GitHub Copilot CLI is heavily impacted by broken OAuth token refreshes ([#4929](https://github.com/github/copilot-cli/issues/4929)) and Atlassian callback mismatches ([#4795](https://github.com/github/copilot-cli/issues/4795)); Gemini CLI is resolving background client secret stripping ([#29577](https://github.com/google-gemini/gemini-cli/issues/29577)) and MCP timeout drops ([#30401](https://github.com/google-gemini/gemini-cli/pull/30401)); OpenCode faces remote MCP 401 URL rewrite bugs ([#67182](https://github.com/anomalyco/opencode/issues/67182)).

2. **Context Window Overhead & Token Budgeting**
   * **Needs:** Alternatives to naive raw-file context injections, tool definition dynamic loading, and transparent context compaction summaries.
   * **Evidence:** Copilot CLI users report system tools consuming **73% (146k/200k)** of the context window before user prompts begin ([#3539](https://github.com/github/copilot-cli/issues/3539)); Gemini CLI throws HTTP 400 errors when tool definitions exceed 128 items ([#24246](https://github.com/google-gemini/gemini-cli/issues/24246)); OpenCode is adding compaction summary diagnostics ([#67134](https://github.com/anomalyco/opencode/issues/67134)).

3. **AST-Aware Code Understanding vs. Plain Text Processing**
   * **Needs:** Transitioning search and code editing from broad regex/text reads to Abstract Syntax Tree (AST) mapping to reduce context costs and eliminate structural edit breaks.
   * **Evidence:** Gemini CLI is tracking AST-aware file navigation as a core architectural epic ([#22745](https://github.com/google-gemini/gemini-cli/issues/22745)); OpenCode is addressing file edit race conditions ([#67091](https://github.com/anomalyco/opencode/pull/67091)).

---

## 4. Differentiation Analysis

```
+-----------------------------------------------------------------------------------+
|                                FOCUS SPECTRUM                                     |
|                                                                                   |
|  [ Gemini CLI ]             [ OpenCode ]               [ GitHub Copilot CLI ]     |
|  Native POSIX/Agent Engine  Multi-Agent Swarms & GUI   Enterprise & OAuth Core    |
|  • AST code navigation      • Swarms (up to 500 agents) • OAuth & Entra ID integration|
|  • Native bash affinity     • Desktop Sidebar UI       • Localization (zh-CN)     |
|  • Local agent skills       • Sandbox path confinement • Copilot ecosystem integration|
+-----------------------------------------------------------------------------------+
```

* **Gemini CLI (Developer & Architecture Focus):** Focuses heavily on deep POSIX integration, native bash execution models ([#19873](https://github.com/google-gemini/gemini-cli/issues/19873)), and granular local agent customizations (e.g., symlinked `.md` agent definitions [#30538](https://github.com/google-gemini/gemini-cli/pull/30538) and manual `/skill-name` invocation [#30535](https://github.com/google-gemini/gemini-cli/pull/30535)).
* **GitHub Copilot CLI (Enterprise Tooling Focus):** Prioritizes complex enterprise integrations (Atlassian, Google Drive, Microsoft Entra ID), desktop application localization ([#4407](https://github.com/github/copilot-cli/issues/4407)), and deep integration into GitHub's broader ecosystem, though it suffers from heavy system payload overhead.
* **OpenCode (Swarm Scaling & GUI Observability Focus):** Distinguishes itself through massive agent parallelization—expanding Code Mode swarms to support up to 500 subagents and 2,000 `llm()` execution calls ([#67221](https://github.com/anomalyco/opencode/pull/67221))—alongside a dedicated Desktop automation UI (v2.4.3).

---

## 5. Community Momentum & Maturity

* **OpenCode (High Velocity / Rapid Feature Shipping):** Demonstrates high patch frequency and active release deployment (v2.4.3). Maintained aggressively with 10 PRs updated today targeting core infrastructure (sandbox isolation, memory deadlocks, swarm limits). *Maturity Check:* Experiences friction with UI minified JS errors and usage limit handling ([#59387](https://github.com/anomalyco/opencode/issues/59387) with 425 comments).
* **Gemini CLI (High Maturity / Architectural Refinement):** Shows structured open-source governance. Highly active community submission pipeline addressing both OS-level edge cases (WSLg, Wayland) and next-generation code understanding (AST epics).
* **GitHub Copilot CLI (High Adoption / Enterprise Bottlenecks):** Driven by high enterprise user volume, but public open-source iteration appears slower today (0 PRs updated in 24h). Pain points center on credential manager loops (macOS Keychain) and persistent background session timeouts.

---

## 6. Trend Signals & Strategic Value

1. **Subagent Governance Needs Strict Assertion Verification:** Subagents reporting successful completion (`GOAL`) upon reaching turn limits (`MAX_TURNS`) without delivering work (Gemini CLI [#22323](https://github.com/google-gemini/gemini-cli/issues/22323)) demonstrates that LLM self-reporting is insufficient. Tools must implement deterministically verified turn limits and state checks.
2. **Dynamic Tool Truncation is Mandatory for MCP:** Loading large suites of MCP tools into static system prompts saturates token context (consuming >70% of context in Copilot CLI) and triggers API payload rejection (HTTP 400 in Gemini CLI). Modern AI CLIs must implement just-in-time (JIT) tool routing rather than broadcasting all available JSON schemas per turn.
3. **Cross-Platform OS APIs Remain Non-Trivial:** Terminal agent tools executing visual or clipboard actions are hitting significant friction across Linux/Windows abstractions (WSL2 BMP fallbacks, Wayland display server crashes, macOS Keychain permission loops). Direct OS sandbox isolation will be a key differentiator in 2027.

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

# Gemini CLI Community Digest (2026-11-30)

## 1. Today's Highlights
The Gemini CLI repository saw a heavy influx of community-driven issue reports and pull requests targeting agent sub-systems, UI stability, and cross-platform behavior. Core contributors are actively working on robust fixes for environment-specific bugs (such as WSL2 image pasting and Wayland browser support), while feature requests center around deeper agent autonomy, AST-aware tooling integration, and task tracking persistence.

---

## 2. Releases
*No new releases in the last 24 hours.*

---

## 3. Hot Issues
1. **[#22323 - Subagent recovery after MAX_TURNS is reported as GOAL success, hiding interruption](https://github.com/google-gemini/gemini-cli/issues/22323)**
   * **Why it matters:** Subagents hit turn limits without doing meaningful work yet falsely report success (`TERMINATION REASON: "GOAL"`), masking critical failures from the user.
   * **Community Reaction:** Actively discussed with 14 comments; highlights a reliability gap in multi-agent orchestration.
2. **[#19873 - Leverage model's bash affinity via Zero-Dependency OS Sandboxing & Post-Execution Intent Routing](https://github.com/google-gemini/gemini-cli/issues/19873)**
   * **Why it matters:** Proposes aligning tool execution closer to Gemini 3 models' native POSIX/bash operational tendencies.
   * **Community Reaction:** Highly strategic proposal (9 comments) for optimizing model performance and tool call efficiency.
3. **[#21409 - Generalist agent hangs](https://github.com/google-gemini/gemini-cli/issues/21409)**
   * **Why it matters:** Users report the CLI hanging indefinitely when delegating tasks to the generalist agent, completely blocking simple local directory operations.
   * **Community Reaction:** Gained strong community traction (8 👍, 8 comments), temporarily mitigated only by explicitly restricting subagent usage.
4. **[#22745 - Assess the impact of AST-aware file reads, search, and mapping](https://github.com/google-gemini/gemini-cli/issues/22745)**
   * **Why it matters:** Investigates moving away from naive text reads to AST-aware file navigation, slashing token overhead and method boundary errors.
   * **Community Reaction:** Serves as a primary architectural epic tracking next-gen codebase understanding.
5. **[#21968 - Gemini does not use skills and sub-agents enough](https://github.com/google-gemini/gemini-cli/issues/21968)**
   * **Why it matters:** Anecdotal evidence suggests Gemini fails to organically trigger configured custom skills or sub-agents without explicit manual prompting.
   * **Community Reaction:** Highlights a discoverability/prompt alignment hurdle for custom user extensions.
6. **[#22267 - Browser Agent ignores settings.json overrides (e.g., maxTurns)](https://github.com/google-gemini/gemini-cli/issues/22267)**
   * **Why it matters:** Global and project-level configuration overrides are completely bypassed by the browser subagent.
   * **Community Reaction:** Frustrates developers trying to tightly budget automated browser tasks.
7. **[#20079 - ~/.gemini/agents/filename.md is not recognized as an agent if filename.md is a symlink](https://github.com/google-gemini/gemini-cli/issues/20079)**
   * **Why it matters:** Prevents modular dotfile management setups from linking external custom agent definitions into the CLI directory.
   * **Community Reaction:** Directly targeted by incoming pull requests to respect symlinked markdown targets.
8. **[#21983 - browser subagent fails in wayland](https://github.com/google-gemini/gemini-cli/issues/21983)**
   * **Why it matters:** Linux users running Wayland encounter immediate crashes/failures when invoking the browser subagent.
   * **Community Reaction:** Critical OS-level compatibility bug for Linux developers.
9. **[#29577 - MCP OAuth fails to obtain refresh_token and drops client_secret during background token refresh](https://github.com/google-gemini/gemini-cli/issues/29577)**
   * **Why it matters:** Confidential OAuth integrations (like Google Workspace MCP servers) fail on token refresh due to stripped client secrets.
   * **Community Reaction:** Marked stale but critical for remote MCP server stability.
10. **[#24246 - Gemini CLI encounters 400 error with > 128 tools](https://github.com/google-gemini/gemini-cli/issues/24246)**
    * **Why it matters:** Exceeding 128 available tools triggers HTTP 400 errors from backend model endpoints due to payload bloat.
    * **Community Reaction:** Emphasizes the pressing need for intelligent tool-scoping mechanisms.

---

## 4. Key PR Progress
1. **[#30538 - fix(core): load symlinked .md files as agents](https://github.com/google-gemini/gemini-cli/pull/30538)**
   * Resolves issue #20079 by updating `loadAgentsFromDirectory()` to evaluate `fs.stat` on symlinked paths to check for regular file targets.
2. **[#30535 - feat(cli): support manual skill activation via /skill-name](https://github.com/google-gemini/gemini-cli/pull/30535)**
   * Adds manual skill invocation via slash commands (`/<skill-name>`), bringing parity with Claude Code workflows.
3. **[#30516 - fix(cli): make image paste work on WSL2 (WSLg clipboard detection + BMP fallback)](https://github.com/google-gemini/gemini-cli/pull/30516)**
   * Fixes silent failures for `Alt+V` image pasting inside WSL2 Ubuntu environments by adding WSLg clipboard tool detection and BMP fallbacks.
4. **[#30400 - fix(cli): skip piped-stdin read before the sandbox hop in ACP mode](https://github.com/google-gemini/gemini-cli/pull/30400)**
   * Prevents hangs during `gemini --acp` startup when sandboxing is enabled by bypassing pre-sandbox stdin reads.
5. **[#30533 - fix(core): cancel media token counts with the turn](https://github.com/google-gemini/gemini-cli/pull/30533)**
   * Forwards turn abort signals to media token-count requests, allowing immediate cancellation before model generation starts.
6. **[#30404 - fix(core): only strip the trailing .json from checkpoint names](https://github.com/google-gemini/gemini-cli/pull/30404)**
   * Fixes checkpoint restoration failures when edited filenames (e.g., `package.json`) contain the substring `.json` mid-name.
7. **[#30401 - fix(core): preserve configured MCP timeout during tool refresh](https://github.com/google-gemini/gemini-cli/pull/30401)**
   * Ensures tool list verification refreshes do not inadvertently discard user-configured MCP timeouts.
8. **[#30539 - docs(hooks): document missing HookDecision values (ask, approve)](https://github.com/google-gemini/gemini-cli/pull/30539)**
   * Updates hook reference documentation to include `ask` and `approve` decision parameters found in core types.
9. **[#30307 - fix(core): omit null exit code in list_background_processes](https://github.com/google-gemini/gemini-cli/pull/30307)**
   * Cleans up model context by hiding redundant `(Exit Code: null)` readouts for background processes killed by signals.
10. **[#30306 - fix(core): skip subdirectories removed mid-scan without warning](https://github.com/google-gemini/gemini-cli/pull/30306)**
    * Suppresses noisy `ENOENT` warnings when lockfiles (like `.gemini/projects.json.lock`) disappear mid-workspace scan.

---

## 5. Feature Request Trends
* **AST-Aware Intelligence:** Shifting code discovery, reads, and codebase mapping from naive text searches to AST-aware paradigms (`tilth`, `glyph`, `ast-grep`) to optimize context windows and precision.
* **Persistent Task Tracking:** Moving away from in-context volatile LLM todo lists (`WriteToDo`) toward persistent, file-based task tracking implementations.
* **Advanced Multi-Agent Workflows:** Expanding subagent capabilities to support shared memory, parallel execution, cross-session trajectory sharing via `/chat share`, and better self-awareness mechanics.
* **Granular Security & Policy Controls:** Developing workspace-scoped policies, improved command sandboxing, and safeguards against destructive model actions (e.g., runaway `git reset --force`).

---

## 6. Developer Pain Points
* **Context Bloat & Token Inefficiency:** High base token consumption per turn driven by wide file reads and large tool collections exceeding payload safety thresholds (resulting in HTTP 400 errors with >128 tools).
* **Subagent Reliability & Visibility:** Difficulty debugging subagent behavior due to isolated execution contexts, missing bug report logs, and misleading termination states (`MAX_TURNS` reported as `GOAL` success).
* **Environment-Specific Friction:** Persistent quirks in developer environments, such as image pasting failures on WSL2, Wayland browser crashes, and terminal ghost-text wrapping loops at narrow widths.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest (2026-11-30)

## 1. Today's Highlights
The community's focus heavily centers on the Model Context Protocol (MCP) integration, specifically regarding OAuth authentication failures, credential management, and token refresh loops across various platforms. Additionally, heavy context window consumption by system tools and startup race conditions are causing significant friction for enterprise and advanced users alike.

---

## 2. Releases
*No new releases reported in the last 24 hours.*

---

## 3. Hot Issues

1. **[#4929 - Process-local auth token stops refreshing; all prompts fail until restart](https://github.com/github/copilot-cli/issues/4929)**
   * **Why it matters:** Long-running CLI sessions permanently lose authorization, rendering `/ask` and prompts completely dead without a session restart.
   * **Community reaction:** High-impact bug for persistent workflows, causing unexpected session aborts.

2. **[#3838 - Drive MCP OAuth not attached: tools fail with 'missing required authentication credential'](https://github.com/github/copilot-cli/issues/3838)**
   * **Why it matters:** Despite successful browser-based OAuth flows and cached tokens, Google Drive tool calls fail due to unattached credentials.
   * **Community reaction:** Frustration with third-party remote MCP integrations failing silently behind successful auth flows.

3. **[#3539 - System/Tools consume 73% of context window (146k/200k), triggering auto-compaction](https://github.com/github/copilot-cli/issues/3539)**
   * **Why it matters:** Heavy configurations with multiple MCP servers push system-level overhead so high that brand new sessions immediately trigger auto-compaction.
   * **Community reaction:** Gained positive upvotes (👍: 3) from power users running complex plugin ecosystems.

4. **[#4795 - Atlassian MCP OAuth fails: callback URL mismatch (random port vs registered 33418)](https://github.com/github/copilot-cli/issues/4795)**
   * **Why it matters:** Strict callback port requirements block authentication entirely for Atlassian's remote MCP server in containerized or WSL environments.
   * **Community reaction:** Highly commented (5 comments, 👍: 9) regarding enterprise tooling integration bugs.

5. **[#4602 - store_memory fails for entire session and all MCP servers stripped due to managedSettings flap](https://github.com/github/copilot-cli/issues/4602)**
   * **Why it matters:** A cascading failure where enterprise managed-settings fetch failures fail closed, stripping out all MCP servers and breaking memory storage.
   * **Community reaction:** Pinpointed as a critical root cause for multiple overlapping enterprise lockdown bugs.

6. **[#5434 - macOS: copilot-mcp-oauth keychain prompt returns after "Always Allow"; duplicate items](https://github.com/github/copilot-cli/issues/5434)**
   * **Why it matters:** Repeated macOS keychain prompts disrupt background tasks and flood the system keychain with duplicate service entries.
   * **Community reaction:** Highlights platform-specific credential storage instability on macOS.

7. **[#5405 - view and Playwright browser_take_screenshot don't return image pixels to the model](https://github.com/github/copilot-cli/issues/5405)**
   * **Why it matters:** Multimodal capabilities break down when image files or screenshots pass only file paths rather than pixel data to the LLM.
   * **Community reaction:** Critical blocker for visual debugging and browser automation workflows.

8. **[#4407 - Add Chinese (zh-CN) UI localization for the GitHub Copilot desktop app](https://github.com/github/copilot-cli/issues/4407)**
   * **Why it matters:** Non-English developers face usability barriers in the standalone desktop app and terminal integrations.
   * **Community reaction:** Highly requested feature with strong community engagement (👍: 12).

9. **[#4772 - /clear and /restart breaks mcp integration](https://github.com/github/copilot-cli/issues/4772)**
   * **Why it matters:** In-session reset commands (`/clear`, `/restart`) corrupt or terminate live MCP client handlers, requiring a full CLI process relaunch.
   * **Community reaction:** Disrupts iterative development loops where developers expect clean slates without restarting terminals.

10. **[#4301 - MCP tool arguments with array-or-string union schema (anyOf) are stringified](https://github.com/github/copilot-cli/issues/4301)**
    * **Why it matters:** Type mismatches occur when complex JSON Schemas featuring union types (`anyOf`) are flattened prematurely by the CLI's MCP client.
    * **Community reaction:** Traps developers building custom MCP servers with Zod or dynamic schemas.

---

## 4. Key PR Progress
*No pull requests were reported as updated in the last 24 hours.*

---

## 5. Feature Request Trends
* **Comprehensive UI Localization:** Strong demand for multi-language support (e.g., Chinese `zh-CN`) across the desktop app and CLI menus.
* **Resilient MCP Startup & Budgets:** Requests for bounded startup timeouts (preventing hangs when remote MCP servers fail to respond) and automatic connection retries.
* **Token & Memory Optimization:** Better handling of bloated system/tool definitions to prevent immediate context window saturation and infinite compaction loops.

---

## 6. Developer Pain Points
* **Authentication & Token Refresh Failures:** Recurring issues with OAuth flows failing on Entra ID / Microsoft environments, missing scopes (`AADSTS900144`), and stale session tokens breaking long-running background tasks.
* **MCP Lifecycle Instability:** Frequent reports of MCP servers vanishing mid-session, failing reconciliation checks on startup (`--additional-mcp-config`), or causing the entire CLI terminal to freeze when a stdio child crashes.
* **Platform-Specific Credential Friction:** Persistent macOS keychain prompt loops ("Always Allow" loops) and Windows clipboard copy failures impacting core developer ergonomics.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest: 2026-11-30

## 1. Today's Highlights
The OpenCode ecosystem saw a major push toward stability and cross-platform reliability today, with a surge in PRs addressing Windows-specific test failures and sandbox confinement. The release of v2.4.3 introduces critical Desktop automation visibility, while core developers are aggressively hardening the `Code Mode` and `MCP` integration surfaces to resolve long-standing session management and error-handling bugs.

## 2. Releases
*   **[v2.4.3](https://github.com/anomalyco/opencode/pull/66393)**: Introduces **Automations in Desktop**, allowing users to monitor, pause, and manage scheduled/event-driven automations directly from the sidebar.

## 3. Hot Issues
1.  **[#59387](https://github.com/anomalyco/opencode/issues/59387)**: *Free Tier Issues.* The central hub for "usage limit reached" bugs. With 425 comments, this remains the community’s primary friction point regarding account status resets.
2.  **[#50130](https://github.com/anomalyco/opencode/issues/50130)**: *V1 Migration.* Critical data-integrity issue where sessions created post-migration are ignored.
3.  **[#63156](https://github.com/anomalyco/opencode/issues/63156)**: *Zen Browser UI.* Modals become invisible in Firefox/Zen, highlighting ongoing web-client rendering challenges.
4.  **[#67107](https://github.com/anomalyco/opencode/issues/67107)**: *Windows Performance.* Reports of multiple orphaned `conhost.exe` processes spawning at launch.
5.  **[#67218](https://github.com/anomalyco/opencode/issues/67218)**: *VSCode/Standalone Conflict.* Users report connection failures when trying to initiate a VSCode plugin session while a standalone server is active.
6.  **[#67189](https://github.com/anomalyco/opencode/issues/67189)**: *Web Search.* File search in source view misses content outside the immediate viewport, limiting the utility of the Web UI for large files.
7.  **[#56250](https://github.com/anomalyco/opencode/issues/56250)**: *Agent Prefill Errors.* Specific providers (like GitLab Duo) trigger 400 errors with step-capped agents.
8.  **[#67182](https://github.com/anomalyco/opencode/issues/67182)**: *MCP Remote Auth.* Invalid URL rewriting leads to 401 errors for otherwise public MCP servers.
9.  **[#54861](https://github.com/anomalyco/opencode/issues/54861)**: *DeepSeek Reasoning.* Intermittent leaking of CoT fragments into final outputs; high interest for LLM-focused devs.
10. **[#67046](https://github.com/anomalyco/opencode/issues/67046)**: *Xcode Integration.* Blocked simulator automation due to missing `device-interaction` skills.

## 4. Key PR Progress
1.  **[#67230](https://github.com/anomalyco/opencode/pull/67230)**: Addresses critical memory deadlocks and session bloat in `HomeMemoryPlugin`.
2.  **[#67211](https://github.com/anomalyco/opencode/pull/67211)**: Tightens sandbox confinement and improves path isolation across Windows/macOS/Linux.
3.  **[#67221](https://github.com/anomalyco/opencode/pull/67221)**: Significant capacity increase for Code Mode swarms (up to 500 agents and 2000 `llm()` calls).
4.  **[#67224](https://github.com/anomalyco/opencode/pull/67224)**: Bumps `google-auth-library` to fix AWS Workload Identity Federation failures.
5.  **[#67111](https://github.com/anomalyco/opencode/pull/67111)**: Hardens experimental machine protocol; adds opt-in for relays.
6.  **[#67228](https://github.com/anomalyco/opencode/pull/67228)**: Adds a dedicated "Decision Inbox" to the experimental sidebar.
7.  **[#67091](https://github.com/anomalyco/opencode/pull/67091)**: Fixes race conditions between whole-file writes and ongoing edits.
8.  **[#67231](https://github.com/anomalyco/opencode/pull/67231)**: Resolves remaining Windows-specific unit test failures in `packages/core`.
9.  **[#67226](https://github.com/anomalyco/opencode/pull/67226)**: Optimizes `Code Mode` to prevent background result leakage.
10. **[#67223](https://github.com/anomalyco/opencode/pull/67223)**: Normalizes tool errors to ensure consistent reporting in the UI.

## 5. Feature Request Trends
*   **Refined Configuration:** Strong demand for better environment variable detection for API keys ([#67207](https://github.com/anomalyco/opencode/issues/67207)).
*   **Plugin Observability:** Desire for plugins to subscribe directly to MCP events ([#67149](https://github.com/anomalyco/opencode/issues/67149)).
*   **Compaction Transparency:** Requests to add limit/error info to the automated compaction summary ([#67134](https://github.com/anomalyco/opencode/issues/67134)).

## 6. Developer Pain Points
*   **Cross-Platform Parity:** Frequent reports of Windows/WSL-specific crashes and pathing issues suggest a need for more robust CI coverage.
*   **Silent Failures:** Multiple bugs (like [#67222](https://github.com/anomalyco/opencode/issues/67222)) point to a tendency for the app to return minified JS errors (e.g., `undefined is not a function`) instead of helpful diagnostic messages when MCP calls fail.
*   **Session Management:** Complexity surrounding "standalone" vs. "plugin" server modes is causing confusion and connectivity loss for users.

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