# AI CLI Tools Community Digest 2026-12-29

> Generated: 2026-12-29 02:42 UTC | Tools covered: 9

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

Here is a cross-tool comparison report analyzing the developer ecosystem for AI CLI tools based on the provided December 29, 2026 digest summaries.

---

### 1. Ecosystem Overview
The AI CLI tool ecosystem is undergoing rapid convergence around standardized extension protocols—specifically the Agent Control Protocol (ACP) and Model Context Protocol (MCP)—alongside aggressive integration of autonomous subagents. Core development teams are focusing heavily on runtime sandboxing, persistent background task execution, and security policy hardening. However, rapid feature iteration has introduced significant ecosystem-wide friction, including regressive plugin breakage, token context inefficiencies, platform-specific desktop crashes, and silent model routing fallbacks. *(Note: Summary generation failed for 5 of the 9 tracked tools, so data represents OpenAI Codex, Gemini CLI, and GitHub Copilot CLI).*

---

### 2. Activity Comparison

The table below summarizes the technical activity documented in today's digests:

| Tool | Tracked Hot Issues | Tracked PRs | Today's Releases | Primary Focus / Status |
| :--- | :---: | :---: | :---: | :--- |
| **OpenAI Codex** | 10 | 10 | 2 (`rust-v0.181.0-alpha.34`, `.33`) | Model routing transparency, TUI UX, sandbox network isolation, MCP OAuth. |
| **Gemini CLI** | 10 | 10 | 0 | Runtime hardening (ACP/shell), AST indexing, subagent termination logic. |
| **GitHub Copilot CLI** | 10 | 0 | 2 (`v1.0.130-15`, `.14`) | Patching ACP/WebSocket bugs, plugin regressions, remote turns, editor UX. |
| **Claude Code** | N/A | N/A | N/A | *Summary generation failed* |
| **Kimi Code CLI** | N/A | N/A | N/A | *Summary generation failed* |
| **OpenCode** | N/A | N/A | N/A | *Summary generation failed* |
| **Pi** | N/A | N/A | N/A | *Summary generation failed* |
| **Qwen Code** | N/A | N/A | N/A | *Summary generation failed* |
| **DeepSeek TUI** | N/A | N/A | N/A | *Summary generation failed* |

---

### 3. Shared Feature Directions

Across the active developer communities, three major technical requirements have emerged as shared priorities:

1. **Protocol Integration & Standardization (MCP & ACP):**
   * **OpenAI Codex & Gemini CLI** are both actively implementing and hardening MCP OAuth discovery capabilities (e.g., cross-origin HTTPS endpoints, environment-specific HTTP clients).
   * **GitHub Copilot CLI & Gemini CLI** are deeply investing in ACP (Agent Control Protocol) session stability, focusing on maintaining state consistency (like preserving `approvalMode` across restarts) and enabling inline command output for external ACP clients (such as Zed).

2. **Automated Long-Running Tasks & Unattended Execution:**
   * **OpenAI Codex** users are heavily pushing for auto-resuming CLI sessions when usage limits/quotas reset (`#21073`).
   * **Gemini CLI** is prioritizing persistent task-tracking mechanisms to replace transient, in-context todo lists, along with resilient subagent recovery models (`#22323`, `#22232`).
   * **GitHub Copilot CLI** is addressing remote headless session hangs during AHP (Autopilot) remote turns (`#5865`).

3. **Strict Environment Management & Security Isolation:**
   * All three projects are tightening control over child processes and environment variables. Codex is standardizing Git env variables (`#31069`), Gemini CLI is explicitly stripping execution-affecting `GIT_*` and `SSH_ASKPASS` vars (`#30991`), and Copilot CLI users are demanding centralized global `config.json` definitions for tool permissions (`#179`).

---

### 4. Differentiation Analysis

* **OpenAI Codex (TUI & Model Management Focus):**
  * *Focus:* Deep terminal UI ergonomics (e.g., TUI `Ctrl+O` quick model toggling, `Command+C` layout fixes) paired with strict local execution isolation.
  * *Differentiators:* Heavy reliance on native subagents (e.g., `gpt-6.3-astra`), though currently struggling with quota metering and silent backend model fallbacks to legacy weights (e.g., `gpt-5.6-luna`).
* **Gemini CLI (Architecture & AST Exploration Focus):**
  * *Focus:* Structural codebase comprehension and execution security.
  * *Differentiators:* Moving toward AST-aware tools (`ast-grep`, `tilth`, `glyph`) for code exploration to eliminate token bloat, alongside zero-dependency OS sandboxing and native POSIX/Bash affinity tuning.
* **GitHub Copilot CLI (IDE Ecosystem & Remote Integration Focus):**
  * *Focus:* Deep integration across external clients, plugins, and remote environments.
  * *Differentiators:* Strong emphasis on ACP-driven client workflows (Zed integration), Agent Plugins, and enterprise-focused MCP tools like WorkIQ, though currently burdened by minor-version release regressions.

---

### 5. Community Momentum & Maturity

* **OpenAI Codex:** *High Velocity / High Volume.* Features rapid release iteration (`rust-v0.181.0-alpha.34`) and massive community engagement on issues (e.g., 98 👍 on session auto-resume). However, it exhibits maturity friction regarding unmanaged resource leaks (accumulating stdio MCP trees) and aggressive sandbox overrides.
* **Gemini CLI:** *High Architectural Maturity / Core Stabilization.* Demonstrates rigorous backend maintenance with 10 active PRs addressing low-level shell quoting, login wrappers, and gitignore globs. It exhibits high focus on code quality, though subagent handling (`MAX_TURNS` edge cases) remains a key bottleneck.
* **GitHub Copilot CLI:** *Fast-Patch Mode / High Maintenance Friction.* Releasing multiple patch updates (`v1.0.130-14`, `v1.0.130-15`) within 24 hours to address stability issues (dyld errors on Intel Macs, plugin loading failures, hanging remote turns). Community sentiment reflects frustration over configuration opacity and regressive breakage across minor builds.

---

### 6. Trend Signals

1. **Context Efficiency Over "Raw Token Dumping":** Communities are expressing fatigue over context bloat. Gemini’s pivot toward AST-aware file reads and Copilot’s issues with `/compact` causing prompt-cache misses highlight that managing token usage and prompt-cache retention is now a primary developer cost metric.
2. **Transparent Model Routing as a Core Requirement:** Users react strongly when underlying models are swapped or throttled silently (e.g., Codex fallback from Astra to Luna). Clear in-product telemetry indicating exact model execution parameters is becoming essential for developer trust.
3. **Sandbox Hardening vs. Developer Ergonomics:** Aggressive security heuristics (false-positive cybersecurity flags, disabled network access in local work modes, Wayland crashes) are creating significant friction, demonstrating that sandbox isolation mechanisms must become more developer-aware.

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

# OpenAI Codex Community Digest (2026-12-29)

## 1. Today's Highlights
The Codex developer ecosystem is currently grappling with rolling alpha releases (`rust-v0.181.0-alpha.3X`), alongside widespread user reports of model routing inconsistencies where advanced configurations (such as GPT-6.3 Astra) unexpectedly fall back to older checkpoints (like GPT-5.6 Luna). Additionally, platform-specific friction around desktop window controls, sandbox network restrictions, and rate-limit metering are dominating active community discussions.

---

## 2. Releases
- **rust-v0.181.0-alpha.34**: [Release 0.181.0-alpha.34](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.34)
- **rust-v0.181.0-alpha.33**: [Release 0.181.0-alpha.33](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.33)

---

## 3. Hot Issues

1. **[#68860 - GPT-6.3 Astra subagent launch error](https://github.com/openai/codex/issues/68860)**
   - *Why it matters:* ChatGPT Dot lists `gpt-6.3-astra` as a valid selectable model for native subagents, but execution immediately errors out stating the model is unsupported under a ChatGPT account.
   - *Community reaction:* High engagement (69 comments, 44 👍), highlighting user confusion over mismatched UI selectors and backend model support.

2. **[#30043 - macOS GUI apps launched from sandbox abort with SIGABRT](https://github.com/openai/codex/issues/30043)**
   - *Why it matters:* Applications like Google Chrome and LibreOffice crash instantly at `_RegisterApplication` when spawned from a Codex sandboxed shell.
   - *Community reaction:* Continues to draw attention (43 comments) from developers testing heavy desktop integrations within local sandboxes.

3. **[#62967 - Local Work forces CODEX_SANDBOX_NETWORK_DISABLED=1](https://github.com/openai/codex/issues/62967)**
   - *Why it matters:* Codex Desktop ignores user-enabled network access configurations in local Work mode, breaking workflows requiring external packages or APIs.
   - *Community reaction:* Frustrated developers (37 comments) note that network safety overrides prevent local compilation pipelines from functioning correctly.

4. **[#67539 - Massive false-positive cybersecurity flags in CLI/App](https://github.com/openai/codex/issues/67539)**
   - *Why it matters:* Standard development scripts and command sequences trigger aggressive safety blocks on ArchLinux and other distributions.
   - *Community reaction:* 34 comments pointing out productivity bottlenecks caused by overly conservative heuristic checks.

5. **[#21073 - Auto-resume CLI session when usage limit resets](https://github.com/openai/codex/issues/21073)**
   - *Why it matters:* Hitting rate limits mid-task wastes scheduled time (e.g., overnight execution) when quota timers expire.
   - *Community reaction:* Highly requested enhancement (98 👍, 27 comments) aimed at improving long-running automation ergonomics.

6. **[#68770 - Shared usage limits downgrade ChatGPT Plus experience](https://github.com/openai/codex/issues/68770)**
   - *Why it matters:* Users report that combined quota metering between general chat and Codex tools depletes allowances faster than previous standalone tiers.
   - *Community reaction:* Active debate (23 comments, 8 👍) regarding subscription value and quota segregation.

7. **[#17574 - Subagents leak stdio MCP helper trees in Codex App](https://github.com/openai/codex/issues/17574)**
   - *Why it matters:* Background Model Context Protocol (MCP) helpers like `xcodebuildmcp` and `chrome-devtools-mcp` accumulate indefinitely, consuming system resources.
   - *Community reaction:* Lingering resource-leak bug (18 comments) affecting long-running desktop sessions.

8. **[#70509 - Custom sidebar section expansion fails on Windows Desktop](https://github.com/openai/codex/issues/70509)**
   - *Why it matters:* Clicking custom sidebar group headers results in a `"Failed to update section"` error (`分区更新未成功`), locking users out of organized projects.
   - *Community reaction:* 14 comments tracking a cross-platform regression also affecting macOS users.

9. **[#71233 - GPT-6.3 Astra responses served by GPT-5.6 Luna](https://github.com/openai/codex/issues/71233)**
   - *Why it matters:* Users notice visible degradation in reasoning and capabilities, suspecting silent fallback routing to older model weights.
   - *Community reaction:* Highly vocal user base expressing frustration over perceived model downgrades under premium subscriptions.

10. **[#71401 - CLI 0.180.0 rate limit consumption regression](https://github.com/openai/codex/issues/71401)**
    - *Why it matters:* Rapid quota depletion (consuming 62% of a 5-hour quota in 28 minutes) points toward a potential prompt-cache invalidation bug in recent CLI iterations.
    - *Community reaction:* Urgent developer reports (5 comments) regarding unexpected cost and rate-limit exhaustion.

---

## 4. Key PR Progress

1. **[#71421 - Support base-layout `Command+C` for TUI selection copy](https://github.com/openai/codex/pull/71421)**
   - Fixes copy shortcuts on non-Latin keyboard layouts where terminal emulators return non-ASCII characters for `Command+C`.
2. **[#31254 - Mention alternative installer options after rate limits](https://github.com/openai/codex/pull/31254)**
   - Directs users encountering standalone installer GitHub rate limits toward appropriate fallback installation options.
3. **[#31911 - Propagate turn metadata to standalone web search](https://github.com/openai/codex/pull/31911)**
   - Attaches Responses API metadata to extension tool calls and forwards it via `x-codex-turn-metadata` headers.
4. **[#31069 - Bind Git configuration environment for patch operations](https://github.com/openai/codex/pull/31069)**
   - Standardizes Git environment variables (`GIT_CONFIG_GLOBAL`, `GIT_CONFIG_SYSTEM`, etc.) to prevent configuration drift across child processes.
5. **[#31305 - Let thread stores own derived metadata](https://github.com/openai/codex/pull/31305)**
   - Decouples `LiveThread` from history forwarding by shifting append-derived metadata handling into `LocalThreadStore`.
6. **[#31516 - Return standalone web search previews to clients](https://github.com/openai/codex/pull/31516)**
   - Parses URLs, titles, and snippets from `/alpha/search` outputs, adding deduplicated previews to client-facing items.
7. **[#71323 - Preserve cursor position when a late `/rename` suggestion arrives](https://github.com/openai/codex/pull/71323)**
   - Ensures asynchronous thread name suggestions do not disrupt active user text input.
8. **[#25026 - Route MCP OAuth through selected environments](https://github.com/openai/codex/pull/25026)**
   - Enables MCP streamable HTTP OAuth discovery, token exchange, and refresh via environment-specific HTTP clients.
9. **[#12780 - Quick model toggle with Ctrl+O in TUI](https://github.com/openai/codex/pull/12780)**
   - Implements a low-friction "last-used model" toggle shortcut to easily alternate between fast and deep reasoning models.
10. **[#22531 - Support OAuth client metadata URLs for MCP login](https://github.com/openai/codex/pull/22531)**
    - Adds `clientMetadataUrlBase` support to app-server MCP OAuth login parameters and updates TypeScript schemas.

---

## 5. Feature Request Trends
- **Automated Workflow Resumption:** Strong demand for agents to automatically resume tasks once usage quotas or rate limits reset, removing the need for manual overnight monitoring.
- **Model Transparency & Control:** Users increasingly request clearer in-product diagnostics indicating which model/version is actively serving requests, coupled with faster shortcut toggles (e.g., TUI `Ctrl+O`) to manage cost and performance trade-offs.
- **Granular Sandbox & Environment Settings:** Requests for finer control over sandbox network isolation, explicit MCP helper process lifecycle management, and separated quota allowances between general chat interfaces and developer tools.

---

## 6. Developer Pain Points
- **Unexpected Model Fallbacks:** Frustration when selected cutting-edge models (like Astra) appear to be substituted by legacy checkpoints (like Luna), leading to perceived degradations in output quality.
- **Aggressive Quota Depletion:** Rapid consumption rates and shared token limits under ChatGPT Plus/Pro subscriptions are catching developers off guard during intensive coding sessions.
- **Resource Leaks and Sandbox Friction:** Background MCP helper processes accumulating unmanaged stdio trees, combined with overly strict security/sandbox filters blocking routine GUI tool launches and network requests.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest (2026-12-29)

## 1. Today's Highlights
The Gemini CLI repository saw a heavy day of maintenance and community discussions centered around agent robustness, sandboxing security, and ACP (Agent Control Protocol) session stability. Core contributors are actively addressing low-level execution gaps—such as fixing ANSI-C shell quoting and handling unexpected EOF closures in ACP mode—while long-term initiatives focus heavily on scaling subagent workflows and AST-aware codebase mapping.

## 2. Releases
*No new releases in the last 24 hours.*

## 3. Hot Issues
1. **[#22323 - Subagent recovery after MAX_TURNS is reported as GOAL success](https://github.com/google-gemini/gemini-cli/issues/22323)**
   * **Why it matters:** `codebase_investigator` falsely reports success when it hits token/turn limits without analyzing, misleading users.
   * **Community reaction:** P1 priority with 14 comments; highlights a major flaw in subagent termination logic.
2. **[#19873 - Leverage model's bash affinity via Zero-Dependency OS Sandboxing](https://github.com/google-gemini/gemini-cli/issues/19873)**
   * **Why it matters:** Proposes aligning execution more closely with Gemini 3's native bash tool affinity.
   * **Community reaction:** Large effort task tracking core runtime optimizations for tool-use ergonomics.
3. **[#22232 - Enhance browser_agent resilience: Automatic session takeover](https://github.com/google-gemini/gemini-cli/issues/22232)**
   * **Why it matters:** The browser agent currently implements a harsh "fail-fast" strategy on locked profiles.
   * **Community reaction:** Essential for stabilizing multi-instance or persistent browser agent tasks.
4. **[#22745 - Assess the impact of AST-aware file reads, search, and mapping](https://github.com/google-gemini/gemini-cli/issues/22745)**
   * **Why it matters:** Tracks the integration of AST-aware tools to drastically reduce token bloat and misaligned reads.
   * **Community reaction:** Seen as a high-leverage architectural improvement for large codebases.
5. **[#21968 - Gemini does not use skills and sub-agents enough](https://github.com/google-gemini/gemini-cli/issues/21968)**
   * **Why it matters:** Users note the model rarely invokes custom skills autonomously without explicit prompting.
   * **Community reaction:** Reflects prompt-tuning gaps regarding autonomous multi-agent routing.
6. **[#21983 - browser subagent fails in wayland](https://github.com/google-gemini/gemini-cli/issues/21983)**
   * **Why it matters:** Linux Wayland environment incompatibilities crash browser automation.
   * **Community reaction:** Important platform-specific bug blocking desktop Linux users.
7. **[#23571 - Model frequently creates tmp scripts in random spots](https://github.com/google-gemini/gemini-cli/issues/23571)**
   * **Why it matters:** Workspace cleanliness is degraded when restricted shell models litter temporary edit files across directories.
   * **Community reaction:** Frustrates developers trying to maintain clean git diffs.
8. **[#30242 - read_many_files skips explicitly requested binary assets](https://github.com/google-gemini/gemini-cli/issues/30242)**
   * **Why it matters:** Regression from `#30211` prevents multi-file readers from processing binary assets in secondary workspaces.
   * **Community reaction:** Active bug impacting multimodal asset verification.
9. **[#24246 - Gemini CLI encounters 400 error with > 128 tools](https://github.com/google-gemini/gemini-cli/issues/24246)**
   * **Why it matters:** API requests fail when total available tools exceed the current threshold.
   * **Community reaction:** Critical scaling bottleneck as custom subagents and plugins grow.
10. **[#22186 - get-shit-done output hook causes crash](https://github.com/google-gemini/gemini-cli/issues/22186)**
    * **Why it matters:** Hard crash at the completion stage of output summaries.
    * **Community reaction:** P1 priority bug disrupting long-running orchestration pipelines.

## 4. Key PR Progress
1. **[#31030 - fix(core): report the Gemini CLI version as telemetry service.version](https://github.com/google-gemini/gemini-cli/pull/31030)**
   * Corrects telemetry logs from exporting Node.js runtime versions instead of the actual CLI version.
2. **[#31126 - fix(core): handle ANSI-C quoting and parsed substitutions in shell policy checks](https://github.com/google-gemini/gemini-cli/pull/31126)**
   * Hardens security policy checks by correctly parsing Bash ANSI-C quoted strings (`$'...'`).
3. **[#30819 - fix(core,cli): persist and restore ACP approvalMode across session/load](https://github.com/google-gemini/gemini-cli/pull/30819)**
   * Prevents sessions from silently reverting from plan mode back to yolo mode following adapter restarts.
4. **[#30839 - fix(core): record the written line endings in write_file's result](https://github.com/google-gemini/gemini-cli/pull/30839)**
   * Fixes smart revert (`/rewind`) failures on CRLF files by accurately tracking written line endings.
5. **[#30833 - fix(core): keep login-shell wrapper when executing shell tool commands](https://github.com/google-gemini/gemini-cli/pull/30833)**
   * Ensures environment managers like `nvm`, `rbenv`, and `pyenv` remain accessible inside login shells.
6. **[#30996 - fix(core): check exitCode !== null in shell heuristic sandbox denial](https://github.com/google-gemini/gemini-cli/pull/30996)**
   * Fixes a sandbox bug where type mismatches (`null` vs `undefined`) caused active background tasks to trigger false denials.
7. **[#30993 - fix(acp): preserve process auth override across cache expiry](https://github.com/google-gemini/gemini-cli/pull/30993)**
   * Preserves ACP authentication overrides across settings cache expirations and workspace changes.
8. **[#30985 - fix(core): honor intermediate gitignore negations under dir globs](https://github.com/google-gemini/gemini-cli/pull/30985)**
   * Ensures directory walks preserve files re-included via nested `.gitignore` rules.
9. **[#30992 - fix(core): allow cross-origin HTTPS endpoints in MCP OAuth discovery](https://github.com/google-gemini/gemini-cli/pull/30992)**
   * Enables distinct HTTPS origins for authorization, token, and registration endpoints during MCP OAuth discovery.
10. **[#30991 - fix(core,cli): strip execution-affecting GIT_* env vars](https://github.com/google-gemini/gemini-cli/pull/30991)**
    * Security fix to block workspace `.env` files from injecting malicious `GIT_*` or `SSH_ASKPASS` environment variables.

## 5. Feature Request Trends
* **AST-Aware Code Exploration:** Strong momentum toward adopting AST-based indexing and search tools (e.g., `tilth`, `glyph`, `ast-grep`) to optimize context windows and reduce token waste.
* **Subagent Orchestration & Parallelism:** Developers are asking for advanced subagent features, including background execution (`Ctrl+B`), shared memory models, and dedicated review loops.
* **Persistent Task Tracking:** Moving away from in-context context-rotting todo lists (`WriteToDo`) toward robust file-based tracking.
* **Self-Awareness & Agent Guidance:** Enhancing agent prompts so the CLI understands its own flags, hotkeys, and diagnostic mechanics natively.

## 6. Developer Pain Points
* **Token Overhead & Firehose Reads:** Large file reads continue to flood context windows, inflating token costs per turn.
* **Subagent Reliability:** Difficulty tracking subagent termination states reliably when turning limits are reached, alongside occasional failures in skill activation.
* **Environment & Shell Discrepancies:** Edge cases with POSIX/Wayland environments, login shells, and cleanup overhead caused by transient temporary scripts generated by models.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest: 2026-12-29

## Today's Highlights
The Copilot CLI team has been busy stabilizing the recent Agent Plugin and ACP (AI Coding Protocol) updates, pushing two patch releases (1.0.130-14/15) to address WebSocket connectivity and UI integration issues. Despite these fixes, the community is reporting a cluster of regressions regarding plugin loading, headless session consistency, and model availability in the latest builds.

## Releases
*   **[v1.0.130-15](https://github.com/github/copilot-cli/releases):** Stabilizes WebSocket-enabled models by fixing a 400 error triggered when the server fails to recognize previous responses.
*   **[v1.0.130-14](https://github.com/github/copilot-cli/releases):** Adds support for inline shell command output in Zed and compatible ACP clients; improves UX by allowing users to edit unanswered prompts by pressing `Esc` twice.

## Hot Issues
1.  **[#5782](https://github/copilot-cli/issues/5782):** Critical startup failure on Intel Macs (dyld error) post-1.0.128. Affects older hardware architecture compatibility.
2.  **[#5867](https://github/copilot-cli/issues/5867):** Ongoing regression in Agent Plugin loading. Despite fixes in 1.0.129, users report that plugins previously functional in 1.0.127 remain broken.
3.  **[#5865](https://github/copilot-cli/issues/5865):** AHP (Autopilot) remote turns hanging indefinitely. A significant blocker for developers relying on remote-driven headless sessions.
4.  **[#5863](https://github/copilot-cli/issues/5863):** stdio MCP servers failing to restart when resuming idle chat sessions, leading to missing tools in the UI.
5.  **[#5283](https://github/copilot-cli/issues/5283):** Remote hosting blocked for Copilot Free users. A high-traction issue (16 👍) affecting personal account productivity.
6.  **[#5869](https://github/copilot-cli/issues/5869):** Model selection invisibility in ACP sessions. Users are currently locked into "Default" models in some environments.
7.  **[#5868](https://github/copilot-cli/issues/5868):** Slack connector failing to load in native SDK sessions, impacting integrated workflows.
8.  **[#5751](https://github/copilot-cli/issues/5751):** Efficiency issue with `/compact`; the command forces a cache miss, leading to unnecessary token billing for Claude Sonnet 5.5 users.
9.  **[#5871](https://github/copilot-cli/issues/5871):** Model catalog discrepancies causing the UI to default to "High" reasoning effort when switching between unlisted models.
10. **[#5872](https://github/copilot-cli/issues/5872):** False success reporting when disabling account-provided WorkIQ MCP servers, causing confusion regarding workspace configuration.

## Key PR Progress
*   *Note: No new PRs were updated or opened in the last 24 hours. The focus remains heavily on issue triage and patch releases for the 1.0.12x branch.*

## Feature Request Trends
*   **Global Configuration parity:** There is a strong push (Issue [#179](https://github/copilot-cli/issues/179)) to allow global `config.json` definitions for allowed tools, aligning the CLI with patterns established by Claude Code.
*   **Environment Stability:** Users are increasingly prioritizing "invisible" background processes, specifically wanting consistent MCP plugin recovery and reliable remote session handling.

## Developer Pain Points
*   **Regressive Instability:** Developers are expressing frustration that core features (plugin loading) continue to oscillate between working and broken across minor releases.
*   **Configuration Opacity:** There is a growing disconnect between the UI feedback (success messages) and the actual state of the local configuration (e.g., WorkIQ disablement failures).
*   **Tooling Bloat:** High sensitivity to token consumption patterns, specifically with the `/compact` command failing to leverage prompt caching, adding direct financial costs to the developer.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

⚠️ Summary generation failed.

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