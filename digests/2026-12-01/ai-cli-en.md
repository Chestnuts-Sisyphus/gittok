# AI CLI Tools Community Digest 2026-12-01

> Generated: 2026-12-01 09:09 UTC | Tools covered: 9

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



---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

⚠️ Skills summary generation failed.

---

Here is your technical community digest for **Claude Code** covering updates up to December 1, 2026.

---

### 1. Today's Highlights

The **v2.1.333** release introduces repository-wide standardizations for automated code reviews via default-branch `REVIEW.md` support, alongside finer-grained control over multi-agent workflows. Community activity is heavily focused on addressing UI and accessibility regressions—specifically extra interaction steps added to setting model effort levels and missing audio/read-aloud capabilities in the upgraded Projects view. Meanwhile, developers continue to push for better enterprise features like shared session memory and cleaner, non-intrusive agent task completion.

---

### 2. Releases

#### [v2.1.333](https://github.com/anthropics/claude-code/releases/tag/v2.1.333)
* **Root `REVIEW.md` Integration**: The `/code-review` command now reads and follows the root `REVIEW.md` file from your repository's default branch for local reviews.
* **Selective Agent Termination**: Added support for Claude to stop individual running agents within a multi-agent workflow while permitting remaining agents to execute uninterrupted.
* **Gateway Error Handling**: Added detailed Gateway error codes (`error.details.error_code: spend_limit_rea`) for better tracking when usage hit spending limits.

---

### 3. Hot Issues

1. **[#95354] [Session hangs mid-turn after PreToolUse hook on Windows](https://github.com/anthropics/claude-code/issues/95354)**  
   *32 comments | Area: Hooks, Platform: Windows/VS Code*  
   A critical bug where sessions freeze indefinitely mid-turn following a `PreToolUse` hook execution without dispatching the requested tool call.

2. **[#27899] [`2>&1` redirection flagged as arbitrary file overwrite](https://github.com/anthropics/claude-code/issues/27899)**  
   *25 comments | Area: Permissions*  
   Standard bash stream redirection (`2>&1`) triggers false-positive security blocks, claiming the tool is trying to overwrite arbitrary system files.

3. **[#102095] [Desktop App: Effort level selection requires 3 clicks instead of 1](https://github.com/anthropics/claude-code/issues/102095)**  
   *14 comments, 13 👍 | Area: UI, Desktop*  
   UI regression report highlighting increased click depth for switching model effort levels (Model -> Effort -> Selection), impacting developers who frequently switch contexts.

4. **[#105621] [Usage limits draining significantly faster on Max desktop plans](https://github.com/anthropics/claude-code/issues/105621)**  
   *14 comments | Area: Cost, Desktop*  
   Users on Windows desktop report unexplained acceleration in API/usage limit consumption despite unchanged developer workflows.

5. **[#112120] [Capture out-of-scope findings as follow-ups without interrupting flow](https://github.com/anthropics/claude-code/issues/112120)**  
   *7 comments, 11 👍 | Area: TUI*  
   Requests that Claude stop asking mid-task ("should I also fix...?") and instead log out-of-scope issues directly to a structured follow-up list while finishing the primary objective.

6. **[#113150] [Security Bug: "Yes, and don't ask again" writes raw credentials to permissions.allow](https://github.com/anthropics/claude-code/issues/113150)**  
   *1 comment | Area: Security, Permissions*  
   Telemetry analysis reveals that blanket permission approvals write commands containing plaintext secret strings and tokens directly to `permissions.allow`.

7. **[#111973] [Shared team memory and cross-session department configuration](https://github.com/anthropics/claude-code/issues/111973)**  
   *6 comments | Area: Memory*  
   Proposes moving beyond per-user auto-memory to support shared team memory and workspace configurations across sessions in an organization.

8. **[#112308] [Read-aloud missing from upgraded Projects format](https://github.com/anthropics/claude-code/issues/112308)**  
   *1 comment | Area: Accessibility*  
   Part of a wave of reports (#111462, #112929, #112267) highlighting an accessibility regression where Project thread upgrades removed text-to-speech audio controls.

9. **[#111832] [Plugin `$.store` API touches/rewrites storage file on read calls](https://github.com/anthropics/claude-code/issues/111832)**  
   *2 comments | Area: Plugins, Performance*  
   Unnecessary disk I/O occurs on plugin storage reads (`get`, `keys`), mutating file `mtime` and needlessly triggering `FileChanged` watchers.

10. **[#113245] [VS Code Extension host unresponsiveness in long sessions](https://github.com/anthropics/claude-code/issues/113245)**  
    *1 comment | Area: VS Code Extension, Reliability*  
    Long-running sessions trigger repeated "Claude Code stopped responding in this tab" errors, causing unsubmitted messages and recent context to be lost.

---

### 4. Key PR Progress

*(Note: Total active PRs updated in the last 24h: 3)*

1. **[PR #112684] [Comment on issues when the sweep marks them stale](https://github.com/anthropics/claude-code/pull/112684)** `CLOSED`  
   Updates the stale bot workflow to leave an explicit comment on an issue when applying the `stale` label, with a capped rate limit of 100 issues per run.
2. **[PR #82981] [Claude/automatizar inventario insumos w4n98s](https://github.com/anthropics/claude-code/pull/82981)** `OPEN`  
   Automated workflow PR update for inventory tracking scripts.
3. **[PR #58673] [s](https://github.com/anthropics/claude-code/pull/58673)** `OPEN`  
   Work-in-progress placeholder branch submission.

---

### 5. Feature Request Trends

* **Audio & Accessibility Parity**: A high volume of feedback emphasizes keeping accessibility features (Read-Aloud, Voice Mode) synced across core Claude Chat, Claude Code CLI, and the newly updated Projects interface.
* **Non-Blocking Task Execution**: Developers want autonomous agents to focus on the immediate prompt, logging auxiliary findings asynchronously instead of interrupting execution loops with confirmation prompts.
* **Shared Enterprise Context**: Transitioning auto-memory and local configurations from local `.claude/` files to department-wide cloud/team stores.

---

### 6. Developer Pain Points

* **Permission Parser Vulnerabilities & Clutter**: Bash parsing issues remain a concern—ranging from standard stream redirections (`2>&1`) triggering execution blocks to permission rules permanently storing sensitive API keys in cleartext (`permissions.allow`).
* **UI Workflow Friction**: Increased click counts for critical features like model/effort switching on the Desktop client create unnecessary overhead for high-frequency workflows.
* **Platform Instability on Windows**: Persistent session freezes during hook execution (`PreToolUse`) and high extension-host crash rates during extended coding sessions in VS Code.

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

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-01

## 1. Today's Highlights
The OpenCode community is heavily focused on resolving critical platform integration snags (such as Windows console flashing and MCP server duplication) alongside performance optimizations for v2. Multiple pull requests target resource consumption, including a major overhaul to lazy-load `models.dev` data and improvements to Ollama context handling. Meanwhile, free-tier limitations and desktop-specific rendering bugs continue to drive heavy discussion and issue creation.

---

## 2. Releases
*No new releases in the last 24 hours.*

---

## 3. Hot Issues
1. **[#59387: [zen] Free tier issues: read this first, then post your report here](https://github.com/anomalyco/opencode/issues/59387)**
   * **Why it matters:** The central hub for free tier limit errors (e.g., reset failures, sudden usage blocks). It has gathered massive community engagement.
   * **Community reaction:** 429 comments and counting, highlighting severe friction with quota resets on free accounts.

2. **[#62529: ChatGPT subscription-sharing limit error despite available plan allowance — OpenCode 2.2.5](https://github.com/anomalyco/opencode/issues/62529)**
   * **Why it matters:** Users are locked out with subscription-sharing errors despite ample remaining usage on their official ChatGPT accounts.
   * **Community reaction:** Frustration over false-positive rate-limiting affecting paid subscribers.

3. **[#52965: Duplicate MCP servers accumulate under one opencode process (5× mcp-reva, ~6GB RAM)](https://github.com/anomalyco/opencode/issues/52965)**
   * **Why it matters:** Orphaned or non-reaped Model Context Protocol (MCP) child processes silently consume gigabytes of RAM.
   * **Community reaction:** Recognized as a severe resource leak on Windows setups running multiple tool servers.

4. **[#52266: Windows: every spawned console process flashes a black window (git.exe ~1/sec on v2.0.20)](https://github.com/anomalyco/opencode/issues/52266)**
   * **Why it matters:** Background processes like `git.exe` repeatedly allocate visible console windows on Windows, creating a jarring flashing effect.
   * **Community reaction:** A long-standing annoyance affecting developer UX on Win32 systems.

5. **[#66110: v2: new session sometimes gets the built-in default model (opencode/big-pickle) instead of the configured model](https://github.com/anomalyco/opencode/issues/66110)**
   * **Why it matters:** Misroutes user sessions to the fallback model (`big-pickle`) while selectively honoring configured models for specific subtasks like title generation.
   * **Community reaction:** Disrupts customized workflows and provider routing.

6. **[#65887: opencode run hangs when stdin is an open pipe, even with a message argument](https://github.com/anomalyco/opencode/issues/65887)**
   * **Why it matters:** Headless or scripted CLI execution stalls indefinitely when piped into stdin.
   * **Community reaction:** Breaks automated pipeline integrations.

7. **[#59644: a tool result with a binary part (application/octet-stream) still breaks every later request in the session](https://github.com/anomalyco/opencode/issues/59644)**
   * **Why it matters:** Unhandled MIME types without direct modalities cause downstream OpenAI-Chat API rejections and poison the entire session history.
   * **Community reaction:** Considered a critical resilience bug for multimodal agent interactions.

8. **[#64154: tui: mouse wheel always scrolls the composer; transcript never scrolls (pointer position ignored)](https://github.com/anomalyco/opencode/issues/64154)**
   * **Why it matters:** TUI navigation is crippled when mouse capture is active, rendering the chat transcript unscrollable via wheel events.
   * **Community reaction:** Impairs accessibility for terminal users relying on mouse workflows.

9. **[#67471: OpenAI Chat: a tool call after finish_reason fails the whole step and drops earlier complete tool calls](https://github.com/anomalyco/opencode/issues/67471)**
   * **Why it matters:** Parallel tool execution fails catastrophically if an OpenAI-compatible provider streams data past the `finish_reason` chunk.
   * **Community reaction:** Highlights fragility when dealing with third-party OpenAI-compatible endpoints.

10. **[#61237: tui: "What's new" advertises desktop-only shortcuts that do nothing in the TUI](https://github.com/anomalyco/opencode/issues/61237)**
    * **Why it matters:** The TUI changelog dialog promotes hotkeys (like `Ctrl+Alt+O`) that are exclusive to the desktop application.
    * **Community reaction:** Minor UX confusion for terminal purists.

---

## 4. Key PR Progress
1. **[#67446: feat(core): lazy models.dev hydration, sparse live refresh, and per-provider cache](https://github.com/anomalyco/opencode/pull/67446)**
   * **What it does:** Replaces the heavy monolithic 5.6MB boot cache of all 329 `models.dev` providers with a sparse index and per-provider shards, drastically improving startup speeds.

2. **[#67482: fix(core): use the Modelfile num_ctx as the Ollama context limit](https://github.com/anomalyco/opencode/pull/67482)**
   * **What it does:** Corrects Ollama discovery to read runtime context limitations from `num_ctx` in the Modelfile rather than defaulting to the GGUF's inflated trained maximum.

3. **[#67476: fix(win32): inherit hidden console so grandchildren stop flashing windows](https://github.com/anomalyco/opencode/pull/67476)**
   * **What it does:** Mitigates the Win32 console flashing bug (#52266) by properly concealing grandchild console processes (`python.exe`, `node.exe`, etc.).

4. **[#67156: fix(ai): drop NUL bytes before a provider request](https://github.com/anomalyco/opencode/pull/67156)**
   * **What it does:** Strips accidental NUL bytes injected from raw shell outputs, preventing upstream AI providers from rejecting subsequent session requests.

5. **[#67462: fix(core): start persistent terminal shells as login shells](https://github.com/anomalyco/opencode/pull/67462)**
   * **What it does:** Ensures `PersistentPty.create` passes proper login arguments (`-l`), aligning persistent terminal behavior with standard shells.

6. **[#63062: fix(opencode): keep snapshot cleanup from failing and leaking packs](https://github.com/anomalyco/opencode/pull/63062)**
   * **What it does:** Addresses persistent git garbage collection failures that left orphaned `tmp_pack_*` files filling up disk space.

7. **[#61328: feat(opencode): restore doom loop detection as internal plugin for v2](https://github.com/anomalyco/opencode/pull/61328)**
   * **What it does:** Brings back the missing automatic doom-loop detection mechanism for v2 agent workflows as an internal plugin.

8. **[#67420: fix(cli): correctly identify localhost loopback URLs](https://github.com/anomalyco/opencode/pull/67420)**
   * **What it does:** Fixes loopback detection logic to properly account for hostnames ending with a trailing DNS dot (`localhost.`).

9. **[#64886: fix(core): accept Entra's {tenantid} issuer template in MCP OAuth discovery](https://github.com/anomalyco/opencode/pull/64886)**
   * **What it does:** Enables seamless Microsoft Entra multi-tenant authentication (`common`, `organizations`) for enterprise MCP servers.

10. **[#67339: fix(app): clear stale free-limit reset after successful OpenCode step](https://github.com/anomalyco/opencode/pull/67339)**
    * **What it does:** Clears stuck free-tier lockout timers once a successful execution step completes, resolving persistent false locks.

---

## 5. Feature Request Trends
* **Advanced Sandboxing & Execution Controls:** Strong demand for granular execution permissions, tighter sandboxing, and simpler permission mode toggles (#48411, #28191).
* **Multimedia & Asset Handling:** Users want native attachment stores where agent tools can directly read PDFs or web UI uploads rather than relying solely on model-level perception (#46173).
* **Alternative Provider Runtimes:** Requests for direct built-in support for specialized runtimes like Google’s Antigravity ACP runtime (#65419).
* **Multimodal Desktop Capabilities:** Integration features such as native voice/speech input support directly inside the Desktop application (#33300).

---

## 6. Developer Pain Points
* **Windows Platform Polish:** Spawning background CLI tools continues to cause desktop/console flicker and process leaks (`mcp-reva`, git processes) that inflate memory footprints to multiple gigabytes (#52965, #52266).
* **Free-Tier and Quota State Management:** Friction regarding false usage walls, unresetting message caps, and lack of clarity on account tier allowances (#59387).
* **Session Poisoning via Edge-Case Inputs:** Binary streams containing unexpected MIME types or raw NUL bytes corrupt session history and break all subsequent AI requests without graceful recovery (#59644, #67156).
* **TUI Usability Quirks:** Mouse focus, scroll behavior issues, and desktop-centric UI shortcuts showing up in terminal modes cause navigation dead ends (#64154, #61237).

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi Community Digest — 2026-12-01

## 1. Today's Highlights
The Pi ecosystem is seeing strong developer activity focused on reliability, cross-platform stability—particularly around Windows Git Bash and terminal stream handling—and improved third-party provider integrations (OpenCode Go, OpenAI, and Bedrock). A flurry of recent patches targets race conditions during multi-prompt handling, context compaction edge cases, and CLI autocomplete quirks.

---

## 2. Releases
*No new releases in the last 24 hours.*

---

## 3. Hot Issues
1. **[#11071 - ai: preserve structured provider failure metadata through AssistantMessage](https://github.com/earendil-works/pi/issues/11071)**
   * **Why it matters:** Proposes a typed contract for HTTP status, error codes, and retryability on terminal error events.
   * **Community reaction:** Driven by client integrations (like Cherry Studio Mobile) needing programmatic retry metadata.

2. **[#12367 - OpenAI drops reasoning items (prefix_mismatch)](https://github.com/earendil-works/pi/issues/12367)**
   * **Why it matters:** Upgrading to Pi 1.6.0 surfaced runtime errors where OpenAI drops reasoning items with `prefix_mismatch`.
   * **Community reaction:** Frustration with reasoning consistency; actively tracked via session logs.

3. **[#11114 - codemode `only`: deactivating a hidden direct tool re-declares it](https://github.com/earendil-works/pi/issues/11114)**
   * **Why it matters:** Causes prompt-cache misses by inadvertently re-declaring hidden direct tools in the initial tool list.
   * **Community reaction:** Developers optimizing context token efficiency are closely watching this optimization bug.

4. **[#12340 - Windows Git Bash silently truncates long RPC bash commands](https://github.com/earendil-works/pi/issues/12340)**
   * **Why it matters:** Git Bash / Cygwin runtimes truncate quoted arguments past ~8,186 characters, returning an exit code of `0` without executing trailing text.
   * **Community reaction:** Major headache for Windows-based developers running complex agentic workflows.

5. **[#12158 - Move machine-written state out of settings.json into a state file](https://github.com/earendil-works/pi/issues/12158)**
   * **Why it matters:** Requests splitting runtime tracking IDs, device IDs, and changelog versions into a dedicated `state.json`.
   * **Community reaction:** Highly favored to prevent version control pollution of user settings.

6. **[#12317 - Windows: single EIO/EPIPE on stdin/stdout kills the agent](https://github.com/earendil-works/pi/issues/12317)**
   * **Why it matters:** Transient terminal disruptions (ConPTY flakiness, sleep/wake cycles) trigger `emergencyTerminalExit()`, killing active turns.
   * **Community reaction:** Welcomed push toward resilience over brittle exit handling.

7. **[#12510 - codemode: parse errors report only `codemode.js:line:col`](https://github.com/earendil-works/pi/issues/12510)**
   * **Why it matters:** QuickJS parse errors lack source excerpts, forcing LLMs to guess fixes blindly on syntax errors.
   * **Community reaction:** Highlights a friction point in codemode auto-correction loops.

8. **[#12573 - Bedrock "Too many tokens" throttle is not auto-retried](https://github.com/earendil-works/pi/issues/12573)**
   * **Why it matters:** Bedrock per-minute token throttles (HTTP 429 `ThrottlingException`) fail out instead of backing off like request throttles.
   * **Community reaction:** Pinpointed as a gap in robust enterprise AWS Bedrock execution.

9. **[#12186 - Two prompts that reach an idle session together both start a run](https://github.com/earendil-works/pi/issues/12186)**
   * **Why it matters:** A concurrency regression where simultaneous `prompt()` calls on idle sessions both execute, throwing errors.
   * **Community reaction:** Addressed quickly via queueing mechanics in recent PRs.

10. **[#12625 - opencode-go returns its 48 MiB body cap as HTTP 400](https://github.com/earendil-works/pi/issues/12625)**
    * **Why it matters:** Exceeding OpenCode Go's body cap throws an unhandled HTTP 400 instead of triggering session compaction.
    * **Community reaction:** Leaves sessions permanently bricked until manually cleared; patch efforts are underway.

---

## 4. Key PR Progress
1. **[#12720 - fix(tui): terminate fd options with -- before @ file autocomplete queries](https://github.com/earendil-works/pi/pull/12720)**
   * Fixes parsing issues when `@` autocomplete queries begin with leading hyphens (e.g., `@-test`).

2. **[#12706 - feat(mcp,coding-agent): publish a JSON schema for mcp.json](https://github.com/earendil-works/pi/pull/12706)**
   * Publishes an official JSON schema at `https://pi.dev/schemas/mcp.schema.json` to streamline MCP configuration.

3. **[#12574 - fix(ai): retry Bedrock "Too many tokens" throttling](https://github.com/earendil-works/pi/pull/12574)**
   * Extends automated retry logic to handle AWS Bedrock token-based throttling exceptions seamlessly.

4. **[#11878 - fix: allow local tools and console declarations in codemode](https://github.com/earendil-works/pi/pull/11878)**
   * Removes conflicting parameter redefinitions, allowing scripts to declare local `tools` and `console` variables.

5. **[#12708 - fix(coding-agent): queue a prompt into a run another prompt started meanwhile](https://github.com/earendil-works/pi/pull/12708)**
   * Resolves concurrency regressions where concurrent prompts rejected with `Agent is already processing a prompt`.

6. **[#12707 - fix(env): pass Windows bash commands to the daemon's shell in an environment variable](https://github.com/earendil-works/pi/pull/12707)**
   * Bypasses Cygwin/Git Bash command-line length limits (8,186 chars) by passing long scripts via environment variables.

7. **[#12701 - fix(coding-agent): clean up and explain the exit when the terminal is lost](https://github.com/earendil-works/pi/pull/12701)**
   * Replaces ungraceful `process.exit(129)` calls on terminal loss with proper session saves and cleanup hooks.

8. **[#9902 - fix(coding-agent): preserve thinking levels across model switches](https://github.com/earendil-works/pi/pull/9902)**
   * Ensures manual thinking configurations persist across model switches rather than resetting to global defaults.

9. **[#12577 - fix(coding-agent): summarize the selected prompt when navigating the tree](https://github.com/earendil-works/pi/pull/12577)**
   * Fixes context accumulation bugs when navigating historical conversation trees via `/tree`.

10. **[#12677 - fix(tui): prefilled input fields put the cursor after the text](https://github.com/earendil-works/pi/pull/12677)**
    * Corrects cursor positioning bugs in prefilled TUI inputs (such as `/model` selectors).

---

## 5. Feature Request Trends
* **Sandbox & Isolation Environments:** Increasing demand for deep OS-level sandboxing (e.g., OpenShell integration on Windows).
* **Granular Error Metadata & Retries:** Developers want standardized, typed error contracts across all LLM providers to programmatically control exponential backoffs and token limits.
* **Configuration Schema Validation:** Strong push toward publishing JSON schemas for all configuration artifacts (`mcp.json`, settings, keybindings).
* **Provider Catalog Syncing:** Better mechanisms to dynamically sync and refresh upstream third-party model catalogs (OpenCode Go, GitHub Copilot) without lagging behind or locking out features.

---

## 6. Developer Pain Points
* **Windows Terminal & Shell Quirks:** Git Bash string length truncation (Cygwin argument limits) and fragile `EIO`/`EPIPE` terminal handling continue to disproportionately plague Windows users.
* **Model Proxy & Provider Edge Cases:** Third-party proxies stripping thinking blocks, dropping reasoning items (`prefix_mismatch`), or returning unexpected HTTP 400s for large payloads often break active agent sessions.
* **State Management Clutter:** Runtime flags and tracking IDs polluting user `settings.json` files instead of residing in a decoupled state store.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest | 2026-12-01

### 1. Today's Highlights
Development today was dominated by stability work for the Managed Agent and Web Shell infrastructure, alongside critical CI/CD hardening efforts. Key initiatives include implementing robust lifecycle management for automation turns and expanding workspace portability for session management. The community is actively addressing CI flakiness and migration paths from v0.28, ensuring a smoother transition to the new Harness-based architecture.

### 2. Releases
*   **[v0.29.1-nightly.20261201](https://github.com/QwenLM/qwen-code/releases/tag/v0.29.1-nightly.20261201.1948bd1f):** Includes a vital fix for legacy transcript renderer fetches, routing requests through a proxy and verified cache to resolve registry connectivity issues.

### 3. Hot Issues
1.  **[#18342](https://github.com/QwenLM/qwen-code/issues/18342):** Ongoing E2E test failures; high activity (146 comments) suggests systemic issues with CI scheduling and test identification.
2.  **[#18258](https://github.com/QwenLM/qwen-code/issues/18258):** Critical failure in `Managed Agent gate` involving MySQL fault gates; indicates fragility in persistence layers.
3.  **[#18252](https://github.com/QwenLM/qwen-code/issues/18252):** CI failure related to cron tool registration; blocking deployment validation.
4.  **[#18264](https://github.com/QwenLM/qwen-code/issues/18264):** CI infrastructure instability; appears to be a broader issue with test execution reporting.
5.  **[#18514](https://github.com/QwenLM/qwen-code/issues/18514):** Proposal to enable pull scheduling for Hosted Harness; significant for scaling agent work allocation.
6.  **[#14019](https://github.com/QwenLM/qwen-code/issues/14019):** Experimental intelligent UI for Web Shell; a major UX goal for stateful, non-static interactions.
7.  **[#384](https://github.com/QwenLM/qwen-code/issues/384):** Persistent naming conflict error with `[search]` tool; a long-standing issue for custom MCP tool integration.
8.  **[#18397](https://github.com/QwenLM/qwen-code/issues/18397):** Failure in dependency CVE audits; poses a potential security visibility risk.
9.  **[#18717](https://github.com/QwenLM/qwen-code/issues/18717):** Authentication hurdle connecting to local OpenAI-compatible endpoints; blocks local-first LLM workflows.
10. **[#18769](https://github.com/QwenLM/qwen-code/issues/18769):** TUI rendering bug in v0.29.x causing duplicate tool-call lines; impacts terminal-based user experience.

### 4. Key PR Progress
1.  **[#18834](https://github.com/QwenLM/qwen-code/pull/18834):** Adds safety guards to refuse Session closure during active automation model turns.
2.  **[#18835](https://github.com/QwenLM/qwen-code/pull/18835):** Enables moving sessions between workspaces directly via the Web Shell menu.
3.  **[#18730](https://github.com/QwenLM/qwen-code/pull/18730):** Optimizes subagent performance by defaulting to the event-bus kernel.
4.  **[#18762](https://github.com/QwenLM/qwen-code/pull/18762):** Provides automatic, idempotent migration of v0.28 settings to the new Harness format.
5.  **[#18811](https://github.com/QwenLM/qwen-code/pull/18811):** Implements flag translation for CLI users (e.g., `-y` to `--yolo`) to maintain v0.28 compatibility.
6.  **[#18827](https://github.com/QwenLM/qwen-code/pull/18827):** Extends daemon API to allow workspace selection and fine-grained reasoning control.
7.  **[#18702](https://github.com/QwenLM/qwen-code/pull/18702):** Enables immediate execution of `/pr` commands, bypassing current prompt queues.
8.  **[#18697](https://github.com/QwenLM/qwen-code/pull/18697):** Resolves critical macOS Apple Silicon microVM compatibility issues.
9.  **[#18757](https://github.com/QwenLM/qwen-code/pull/18757):** Introduces a revamped "Usage & Time" dashboard in Web Shell.
10. **[#18818](https://github.com/QwenLM/qwen-code/pull/18818):** Adds `exec` form support for command hooks to avoid shell interpretation of arguments.

### 5. Feature Request Trends
*   **Workflow Portability:** Users want smoother transitions of sessions between workspaces and simplified migrations from older versions.
*   **Advanced Agent Collaboration:** High demand for multi-agent setups, including cross-session subagent execution and shared event-bus kernels.
*   **Customization & Tooling:** Strong interest in expanding MCP tool compatibility and enabling custom provider presets (e.g., OCI Generative AI).

### 6. Developer Pain Points
*   **CI Reliability:** High frequency of flaky tests and infrastructure-related CI failures is the primary blocker for current development velocity.
*   **Breaking Changes:** The transition from v0.28 to the Harness architecture has introduced friction in CLI flag usage and settings preservation.
*   **Security/Auth:** Difficulties with local LLM connections and fragmented CVE audit results are causing operational friction.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

⚠️ Summary generation failed.

</details>

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*