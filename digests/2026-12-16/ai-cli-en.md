# AI CLI Tools Community Digest 2026-12-16

> Generated: 2026-12-16 09:01 UTC | Tools covered: 9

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

Here is the Claude Code Community Digest for **December 16, 2026**.

---

### 1. Today's Highlights
Claude Code released **v2.1.348**, bringing structured file attachments to hook handlers and improving terminal text manipulation shortcuts. Community discussion today is heavily focused on mid-December usage limit recalculations—where developers are reporting drastically accelerated 5-hour quota depletion—and strong demand for a "20x power user tier" on Team plans.

---

### 2. Releases
* **[v2.1.348](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)**
  * **Hook Attachments:** `UserPromptSubmit` hooks now expose an `attachments` array containing file paths for attached images and documents.
  * **TUI Shortcuts:** Added `Shift+Left` on empty prompts to initiate text selection and `Ctrl+]` to open links/enter fullscreen mode.

---

### 3. Hot Issues

1. **[#47509](https://github.com/anthropics/claude-code/issues/47509): Request for Team Plan "Max 20x" Power User Tier** (+211 👍, 81 comments)
   * Tech leads and CTOs running continuous agentic workflows report that the top Team plan tier (6.25x Pro usage) is insufficient, urging Anthropic to port individual **Max 20x** tiers to organization accounts.

2. **[#42700](https://github.com/anthropics/claude-code/issues/42700): TTS Readback & Voice Mode for Remote Control** (+95 👍, 53 comments)
   * High community interest in adding native Text-to-Speech (TTS) response readback and voice input mode to Remote Control sessions to enable hands-free context monitoring.

3. **[#116200](https://github.com/anthropics/claude-code/issues/116200) & [#110773](https://github.com/anthropics/claude-code/issues/110773): Accelerated 5-Hour Usage Limit Depletion** (15+ comments across reports)
   * Developers report reaching usage limits up to 28% faster since Dec 10–13 updates. Local transcripts show raw token counts haven't increased, pointing to potential server-side rate-limit calculation changes for parallel agents and subagents.

4. **[#22931](https://github.com/anthropics/claude-code/issues/22931): Archived Claude Cowork Chats Missing on macOS** (+39 👍, 44 comments)
   * Ongoing data visibility bug where archiving Cowork chats removes them completely from the interface without a retrieval location.

5. **[#41456](https://github.com/anthropics/claude-code/issues/41456): Status Bar Request for Desktop App** (+80 👍, 23 comments)
   * Desktop users are asking for a persistent bottom status bar matching the CLI experience to display real-time context usage, current model, and active git branch.

6. **[#88502](https://github.com/anthropics/claude-code/issues/88502): Multi-Language Spellchecker for Desktop** (+22 👍, 24 comments)
   * Developers working in non-English environments are pushing for concurrent multi-dictionary support instead of relying on manual configuration workarounds in `%APPDATA%\Claude`.

7. **[#116860](https://github.com/anthropics/claude-code/issues/116860): Missing Usage Ring on Windows Desktop** (+14 👍, 14 comments)
   * A recent web update caused the 5-hour and weekly usage ring indicators next to the model selector to disappear for Windows desktop users.

8. **[#76022](https://github.com/anthropics/claude-code/issues/76022): Fullscreen TUI Hyperlinks Opening Twice** (+16 👍, 13 comments)
   * A reproduced bug in the Linux TUI renderer where clicking terminal OSC-8 links opens duplicate browser tabs when running in `/tui fullscreen`.

9. **[#103864](https://github.com/anthropics/claude-code/issues/103864): "Require Trusted Devices" Silently Blocking Subagent Execution** (+6 👍, 12 comments)
   * Enabling trusted device restrictions blocks agent API commands (`create_session`, `send_message`) with no fallback prompt for human authorization on the host device.

10. **[#113407](https://github.com/anthropics/claude-code/issues/113407): Idle Compaction Skipped When "Ahead of Pace"** (+1 👍, 4 comments)
    * Detailed investigation revealing that automatic context compaction skips idle sessions if cumulative account usage is high, forcing expensive 400k+ token cache rewrites upon resuming.

---

### 4. Key PR Progress

* **[#27717](https://github.com/anthropics/claude-code/pull/27717) [CLOSED]: Plugin Frontmatter Documentation Sync**
  * Updated the official skill reference documentation to add missing frontmatter metadata fields (`name`, `user-invocable`, `context`, `agent`, `hooks`).

---

### 5. Feature Request Trends

* **Granular Enterprise Tiering & Auth:** Strong push for higher usage allocations per seat (20x limits) and seamless support for concurrent personal/work account logins ([#117216](https://github.com/anthropics/claude-code/issues/117216)).
* **Multi-Session Lifecycle Management:** Demands for "Living Plan" artifacts ([#115511](https://github.com/anthropics/claude-code/issues/115511)) that persist decision logs and progress across multi-agent sessions, along with automated prompt table-of-contents generation ([#111392](https://github.com/anthropics/claude-code/issues/111392)).
* **Multimodal Accessibility:** Growing interest in voice controls, screen-reader optimizations, and custom light/dark theme auto-switching ([#93034](https://github.com/anthropics/claude-code/issues/93034)).

---

### 6. Developer Pain Points

* **Unexpected Rate-Limit Scaling:** The primary developer frustration today stems from opaque usage cap updates. Teams running multi-agent orchestrations are suddenly hitting 5-hour rate limits mid-day without increases in workload volume.
* **CLI Account State Desynchronization:** Executing `/login` in one active terminal session changes the reported user email across other open sessions without updating their underlying token quotas ([#98437](https://github.com/anthropics/claude-code/issues/98437)), leading to auth confusion.
* **Desktop App UI Regressions:** Disappearing quota indicators ([#116860](https://github.com/anthropics/claude-code/issues/116860)) and missing context cards ([#116970](https://github.com/anthropics/claude-code/issues/116970)) following recent web UI pushes.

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

# GitHub Copilot CLI Community Digest — 2026-12-16

## 1. Today's Highlights
The latest `v1.0.128` release train introduces Agent Plugins 1.1 support (portable hooks, skills, and MCP profiles), multimodal audio attachments for GPT-6.3 Astra, and key reliability fixes for model deprecations. Meanwhile, the community is actively tracking critical Windows Credential Manager leaks caused by runaway MCP OAuth caching, alongside ongoing Microsoft Entra authentication blocks on macOS and Windows.

---

## 2. Releases
*   **[v1.0.128-2](https://github.com/github/copilot-cli)**
    *   **Added:** Agent Plugins 1.1 support (portable hooks, skills, MCP profiles, and extensions); ability to attach WAV, MP3, M4A, WebM, and Ogg recordings to prompts when using GPT-6.3 Astra.
    *   **Improved:** Device policy updates to enter the alternate screen smoothly after settings load.
*   **[v1.0.128-1](https://github.com/github/copilot-cli)**
    *   **Fixed:** Automatic model fallback to an available Copilot model when the active one is retired/disabled; synchronization to wait for active `!` shell commands to finish before processing background task completions; prevention of redundant approval prompts in Assisted Permissions.
*   **[v1.0.128-0](https://github.com/github/copilot-cli)**
    *   **Added:** Organizational support for configuring new CLI sessions to prefer a user's saved model over the default.
    *   **Improved:** Faster PowerShell startup on Windows and removal of debugger attachment support over default named pipes in PowerShell 7.6+.
*   **[v1.0.127](https://github.com/github/copilot-cli)** (2026-12-15)
    *   Fixed inflated context usage estimates following tool searches for MCP tools, preserved workspace client IDs on `--host-environment` restarts, and enabled SourceLink .NET builds inside sandboxed shells.

---

## 3. Hot Issues
1.  **[#5591 & #5473 - Windows Credential Manager Exhaustion via MCP OAuth Chunks](https://github.com/github/copilot-cli/issues/5591)**
    *   **Why it matters:** `copilot-mcp-oauth` and `copilot-keychain-chunk` entries accumulate indefinitely without cleanup, eventually crashing the Windows Credential Vault and breaking unrelated tools (like Azure DevOps login).
    *   **Community Reaction:** High alarm as system-wide credential storage gets blocked for all applications.
2.  **[#5771 - Windows Entra Login Fails with AADSTS65002](https://github.com/github/copilot-cli/issues/5771)**
    *   **Why it matters:** Windows Web Account Manager requests a Microsoft Graph token using the CLI ID, causing Entra to reject authentication for Microsoft 365 Copilot model access.
3.  **[#5611 - macOS Microsoft Entra Sign-In Window Ignores Input](https://github.com/github/copilot-cli/issues/5611)**
    *   **Why it matters:** Choosing enterprise organization login prompts an un-interactive web view where typing and `Cmd+V` fail entirely.
    *   **Community Reaction:** 16 comments and 4 thumbs up from corporate users locked out of SSO environments.
4.  **[#5766 - New Sessions Fall Back to Retired "gpt-5.5"](https://github.com/github/copilot-cli/issues/5766)**
    *   **Why it matters:** Auto/Fusion configurations on free accounts reference a model deprecated since October 2026, causing immediate first-prompt failures.
5.  **[#5767 - DeepSeek Flash v4.1 Thinking Mode API Error (400)](https://github.com/github/copilot-cli/issues/5767)**
    *   **Why it matters:** The CLI fails to correctly pass back `content[].thinking` blocks when interacting with the DeepSeek Flash v4.1 API in thinking mode.
6.  **[#5765 - WebMCP Ignored in Favor of UI Clicking](https://github.com/github/copilot-cli/issues/5765)**
    *   **Why it matters:** When paired with browser MCP servers (e.g., Chrome DevTools), the agent clicks through web UIs instead of detecting and invoking available WebMCP tools.
7.  **[#5768 - Output Language Fails to Respect Korean Preference](https://github.com/github/copilot-cli/issues/5768)**
    *   **Why it matters:** Persistent language configuration instructions are inconsistently applied, forcing assistant responses to revert to English mid-session.
8.  **[#3410 - Integrated Terminal Focus Stealing](https://github.com/github/copilot-cli/issues/3410)**
    *   **Why it matters:** Focus unexpectedly jumps from the VS Code terminal into an actively edited markdown file, resulting in stray prompts typed directly into source documents.
9.  **[#5770 - GitHub Mobile Queues CLI Prompts Without Steering](https://github.com/github/copilot-cli/issues/5770)**
    *   **Why it matters:** Remote chats viewed via GitHub Mobile display a stale feed where chat steering capabilities are disabled.
10. **[#4792 - Steering Collides with In-Flight Skill-Context Turns](https://github.com/github/copilot-cli/issues/4792)**
    *   **Why it matters:** Mid-flight steering instructions can inherit identical `turn_index` values as background skill-context turns, overwriting persisted user messages in the session store.

---

## 4. Key PR Progress
*None* (No pull requests updated in the last 24 hours in the dataset).

---

## 5. Feature Request Trends
*   **WebMCP Integration:** Developers want native preference for web-based MCP utilities over brittle UI-scraping/clicking scripts in browser automation contexts.
*   **Robust Enterprise Authentication:** Strong demand for seamless SSO, Entra ID, and Graph token broker integration that works reliably across macOS and Windows without credential view freezes.
*   **Persistent Language & Model Preferences:** Clear desire for configuration settings to reliably lock output languages and enforce user-preferred models instead of defaulting to deprecated variants.

---

## 6. Developer Pain Points
*   **Credential Vault Bloat:** Uncleaned OAuth keychain chunks on Windows filling up the Credential Manager and crashing local system toolchains.
*   **Authentication Lockout:** Broken input fields in enterprise SSO login windows on multiple desktop platforms.
*   **Terminal Disruption:** Loss of terminal context and cursor jumping into active editor buffers during active code-generation sessions.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-16

## 1. Today's Highlights
Today's development cycle centers heavily on fixing edge cases within the `packages/core` AI SDK error handling layer and ironing out desktop performance and platform-specific bugs on Windows and macOS. Major activity includes patches for deterministic error propagation (preventing incorrect retries), security fixes for compaction checkpoints escaping XML tags, and ongoing hardening of the Rune/OpenCode Desktop client via prompt and asset bundling updates.

---

## 2. Releases
*No new releases published in the last 24 hours.*

---

## 3. Hot Issues

1. **[#55378 [OPEN] Assistant turn that ends with reasoning only (no text, no tool call, finish "stop") is settled silently and the agent stops](https://github.com/anomalyco/opencode/issues/55378)**
   * *Why it matters:* Models ending turns with reasoning traces but no explicit output text or tool calls trigger silent chat termination, leaving developers stranded.
   * *Community reaction:* Highly tracked carryover from v1/v2 architecture transitions (20 comments, 4 thumbs-up).

2. **[#8689 [OPEN] [FEATURE]: ability to revert/fork from the ai message, not only from the user's](https://github.com/anomalyco/opencode/issues/8689)**
   * *Why it matters:* Developers are constrained by the linear requirement of branching exclusively from user prompts rather than intermediate assistant outputs.
   * *Community reaction:* One of the most wanted quality-of-life additions (29 thumbs-up, 17 comments).

3. **[#56288 [OPEN] permissions: external_directory ask is skipped for shell](https://github.com/anomalyco/opencode/issues/56288)**
   * *Why it matters:* A security lapse where file-system boundaries enforced by `external_directory` rules are completely ignored when command execution flows through the `shell` tool.
   * *Community reaction:* Flagged with `severity:high` (8 comments, 4 thumbs-up).

4. **[#62857 [OPEN] [FEATURE]: desktop: option to show message send timestamps in the session transcript](https://github.com/anomalyco/opencode/issues/62857)**
   * *Why it matters:* Auditing long-running sessions lacks temporal clarity because timestamps are hidden in the desktop user interface.
   * *Community reaction:* Steady interest from Windows and cross-platform desktop users (8 comments, 5 thumbs-up).

5. **[#71549 [CLOSED] desktop: OpenCode Dev dev-1467 feels laggy on Windows compared with Rune dev-611](https://github.com/anomalyco/opencode/issues/71549)**
   * *Why it matters:* Performance regressions in recent dev channels on Windows significantly impact scrolling and session switching.
   * *Community reaction:* Prompts rapid response and subsequent Rune pin bumps to address layout loop regressions (6 comments).

6. **[#71600 [OPEN] Diff sometimes has no color syntax](https://github.com/anomalyco/opencode/issues/71600)**
   * *Why it matters:* The review tab git diff view fails syntax highlighting, making complex code reviews difficult.
   * *Community reaction:* Developers are asking for parity with VS Code's diff engine (5 comments).

7. **[#71591 [OPEN] The provider response ended with an unknown finish reason](https://github.com/anomalyco/opencode/issues/71591)**
   * *Why it matters:* Breaks workflows using OpenCode Go with DeepSeek V4.1 Flash variants.
   * *Community reaction:* Urgent user reports indicating recent upstream/catalog finish code parsing issues (5 comments).

8. **[#71585 [OPEN] Azure provider: gpt-6.3-astra fails with tools + reasoning_effort](https://github.com/anomalyco/opencode/issues/71585)**
   * *Why it matters:* Custom-added Azure AI Foundry models utilizing reasoning effort alongside function tools crash the chat loop via `chat/completions`.
   * *Community reaction:* Highlights incompatibilities between modern reasoning models and older Azure endpoint abstractions (4 comments).

9. **[#71603 [OPEN] desktop: Chinese punctuation immediately after Latin letters renders as a missing-glyph box](https://github.com/anomalyco/opencode/issues/71603)**
   * *Why it matters:* Font-fallback or glyph rendering bugs on Windows break mixed-language text composition in the desktop app.
   * *Community reaction:* Quickly categorized for font fallback adjustments (3 comments).

10. **[#71618 [OPEN] Compaction checkpoints do not escape closing </summary> / </recent-context> / </conversation-checkpoint> tags](https://github.com/anomalyco/opencode/issues/71618)**
    * *Why it matters:* Prompt injection or unescaped model outputs inside context compaction can corrupt session parsing checkpoints by breaking XML wrappers.
    * *Community reaction:* Promptly matched with automated core patching PRs (2 comments).

---

## 4. Key PR Progress

1. **[#71630 fix(core): fail deterministic AI SDK errors without retrying](https://github.com/anomalyco/opencode/pull/71630)**
   * *Description:* Translates non-recoverable `@ai-sdk/provider` errors (like `UnsupportedFunctionalityError`) directly into failures rather than recursively treating them as transient network failures.

2. **[#71628 feat(cli): build the headless CLI from source with Thorn](https://github.com/anomalyco/opencode/pull/71628)**
   * *Description:* Introduces a root `thorn.js` to build the headless CLI cleanly from source utilizing Bun 1.4.4, bundled models, and ripgrep.

3. **[#71579 feat(desktop): generate automatic What's New highlights on dev releases](https://github.com/anomalyco/opencode/pull/71579)**
   * *Description:* Automates "What's New" release highlights for frequent 6-hour OpenCode Dev channel builds.

4. **[#71620 fix(core): escape closing tags in compaction checkpoints](https://github.com/anomalyco/opencode/pull/71620)**
    * *Description:* Closes #71618 by making checkpoint wrapper tags (`</summary>`, `</recent-context>`, etc.) case-insensitively escaped within context summaries.

5. **[#71623 feat(core): support separate sign-ins for named LiteLLM gateways](https://github.com/anomalyco/opencode/pull/71623)**
    * *Description:* Adds design support for distinct provider authentication profiles when `experimental.litellm_gateways` is turned on.

6. **[#68154 feat(core): run shell commands in an experimental MXC sandbox](https://github.com/anomalyco/opencode/pull/68154)**
    * *Description:* Advances experimental container/sandbox security isolation for shell tools and `!` command executions.

7. **[#71257 fix(desktop): preserve timeline scroll position across cold session opens](https://github.com/anomalyco/opencode/pull/71257)**
    * *Description:* Resolves #71254, ensuring subagent navigation or cold session transitions maintain the user's scroll position instead of violently snapping to the bottom.

8. **[#71616 fix(desktop): install clipboard and passkey bridges after conditional features](https://github.com/anomalyco/opencode/pull/71616)**
    * *Description:* Fixes Wayland/X11 clipboard access and passkey issues on Linux/macOS desktop clients.

9. **[#67106 fix: derive script paths with fileURLToPath](https://github.com/anomalyco/opencode/pull/67106)**
    * *Description:* Fixes Windows path corruption (`/E:/...`) arising from improper `import.meta.url` string parsing inside CLI-RS scripts.

10. **[#71617 fix(core): lift Node fetch's five-minute undici timeouts on provider requests](https://github.com/anomalyco/opencode/pull/71617)**
    * *Description:* Resolves #71171 by overriding Node's default undici 5-minute timeout on heavy streaming or reasoning generation requests to model providers.

---

## 5. Feature Request Trends
* **Granular Session/Message Control:** Users consistently request more flexibility in modifying message trees—such as branching/forking directly from assistant turns instead of solely user prompts.
* **Cost and Token Transparency:** High demand for persistent sidebar token/cost meters, explicit pricing columns in model pickers, and a dedicated `/usage` (or `/cost`) command.
* **Customization and Configuration of Built-in Plugins:** Growing calls to make internal defaults configurable (e.g., the 30-minute idle watch dog for `/goal` or layout preferences like inline footers versus chevron menus).
* **Desktop App Parity:** Requests for robust context-row menus, granular window management, timestamp visibility, and enhanced code review diff styling matching standard IDE features.

---

## 6. Developer Pain Points
* **Reasoning-Only Turn Deadlocks:** Models outputting heavy internal reasoning structures without final textual content or tool calls frequently deadlock OpenCode agent loops.
* **Undici and Node Fetch Timeouts:** Long-running reasoning or deep-thinking model requests hitting rigid hardcoded 5-minute timeout walls in Node environments.
* **Desktop Performance and Layout Loops:** Frequent regression issues on Windows regarding UI lag, rendering layout loops on custom slot measurements (`session.header`), and missing glyph rendering for mixed Latin-Chinese punctuation.
* **Security & Sandboxing Gaps:** Rules configured for file tools (`external_directory`) silently bypassing shell execution paths, creating unintended privilege escalations for local agents.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi Community Digest: 2026-12-16

### Today's Highlights
Development activity today focused heavily on stabilizing the P4 "Markdown Documents" integration and improving Windows-specific terminal reliability. Several core performance fixes for context window management and MCP (Model Context Protocol) schema validation were also pushed to production-readiness.

---

### Releases
*   **None.** (No new version releases in the last 24 hours).

---

### Hot Issues
1.  **[#9656] Mouse wheel scrolls prompt history in Zellij (Win)**: Users report scroll-jacking on Windows when using the Zellij multiplexer. 16 comments suggest this is a terminal-nesting interaction issue. [Link](https://github.com/earendil-works/pi/issues/9656)
2.  **[#9129] Orphaned bash processes on Windows**: Timeout signals (`SIGTERM`) aren't propagating correctly to sub-processes in Git for Windows. [Link](https://github.com/earendil-works/pi/issues/9129)
3.  **[#13236] MCP stdio parse error**: Oversized lines trigger double-parsing errors when chunked. [Link](https://github.com/earendil-works/pi/issues/13236)
4.  **[#13235] MCP input schema validation bug**: Non-object root types in MCP declarations break request processing. [Link](https://github.com/earendil-works/pi/issues/13235)
5.  **[#13232] Multiplexed MCP tools visibility**: Tools using discriminator enums vanish from view when namespaces hit the character budget. [Link](https://github.com/earendil-works/pi/issues/13232)
6.  **[#13230] Keystroke latency at context limits**: TUI performance degrades as the retained context window approaches its ceiling, even with auto-compaction. [Link](https://github.com/earendil-works/pi/issues/13230)
7.  **[#13219] Gateway 429 silent failure**: Retry logic fails to parse specific embedded delay messages, leading to empty turns. [Link](https://github.com/earendil-works/pi/issues/13219)
8.  **[#13215] Stream idle timeout**: Added to ensure unresponsive OpenAI-compatible streams force a fresh connection. [Link](https://github.com/earendil-works/pi/issues/13215)
9.  **[#13211] Durable state leakage**: Read-only `inspect()` modes are incorrectly trying to sync state with the writer. [Link](https://github.com/earendil-works/pi/issues/13211)
10. **[#13192] Async factory `/new` latency**: Users are seeing unexpected blocking behavior during model discovery. [Link](https://github.com/earendil-works/pi/issues/13192)

---

### Key PR Progress
1.  **[#13234] ACPv2 Agent Virtual Models**: Exposes request-scoped streaming and idle boundary commits to extensions. [Link](https://github.com/earendil-works/pi/pull/13234)
2.  **[#13225] Windows ConPTY integration**: A critical move to replace the aging `conhost.exe` for better terminal support on Windows. [Link](https://github.com/earendil-works/pi/pull/13225)
3.  **[#13226] Radius Identity Sharing**: Allows Pi owners to grant roles to verified Radius users. [Link](https://github.com/earendil-works/pi/pull/13226)
4.  **[#13205] Config path standardization**: Moves Pi configuration on Windows to `~\.config\pi` for parity with macOS. [Link](https://github.com/earendil-works/pi/pull/13205)
5.  **[#13199] P4 Document Editing**: Implements versioned editing for Markdown documents within the agent workflow. [Link](https://github.com/earendil-works/pi/pull/13199)
6.  **[#13196] Document Tools**: Enables AI-driven document creation and mentions within sessions. [Link](https://github.com/earendil-works/pi/pull/13196)
7.  **[#13195] Home screen restyling**: Modernizes the P4 Home interface with compact, bordered UI components. [Link](https://github.com/earendil-works/pi/pull/13195)
8.  **[#13222] Cloudflare Clef 2 Support**: Adds the latest decision model from Cloudflare to Workers AI. [Link](https://github.com/earendil-works/pi/pull/13222)
9.  **[#13200] Document Base Awareness**: Ensures agent edits account for existing file content to prevent race conditions. [Link](https://github.com/earendil-works/pi/pull/13200)
10. **[#13203] Http response cancellation**: Fixes a memory leak where unread responses were held in memory on older Node environments. [Link](https://github.com/earendil-works/pi/pull/13203)

---

### Feature Request Trends
*   **Extension Rendering**: Developers want deeper hooks into message rendering (gutter headers, custom frames) rather than just Markdown transformation.
*   **Provider Expansion**: Constant requests for built-in providers (e.g., Hopscotch, Cloudflare Workers AI updates) to reduce `models.json` manual overhead.
*   **Resiliency**: Improved handling of 429 rate-limiting and stream connection timeouts across third-party model providers.

---

### Developer Pain Points
*   **Cross-Platform Parity**: The Windows experience remains a significant friction point regarding terminal multiplexing and process management.
*   **Debugging Metadata**: "Silent failures" (e.g., ignored `modelOverrides` or silent 429 crashes) are frustrating developers who have no clear signal on *why* their configurations aren't working.
*   **UI/TUI Sync**: State management issues between the transcript and active input fields during window resizing or long-lived sessions.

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