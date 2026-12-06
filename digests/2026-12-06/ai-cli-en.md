# AI CLI Tools Community Digest 2026-12-06

> Generated: 2026-12-06 01:21 UTC | Tools covered: 9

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

# Claude Code Community Digest (2026-12-06)

## Today's Highlights
* **Critical Browser Extension Outbreak**: A widespread domain-blocking issue in "Claude in Chrome" has surfaced, erroneously blocking all access to `amazon.com` and the AWS Console under safety restriction rules.
* **Auto Mode Data-Loss Risks**: Severe safety concerns were raised regarding auto-mode executing scripts with unvalidated environment variables, leading to accidental root directory and `$HOME` destructions on Windows.
* **Safety Safeguard Over-Triggers**: Ongoing reports show Opus 5 / Opus 5.5 safety filters flagging routine security operations, causing unannounced session fallbacks to Opus 4.8.

---

## Releases
*No new releases were published in the last 24 hours.*

---

## Hot Issues

1. **[#114233](https://github.com/anthropics/claude-code/issues/114233): [Claude in Chrome] Entire `amazon.com` domain blocked due to safety restrictions**
   * **Impact**: A server-side or extension update broke all interactions with `amazon.com`, KDP reports, and AWS Consoles. 
   * **Reaction**: Over 60 comments and 58 upvotes in 24 hours. Users confirmed that other ecommerce domains function normally, isolating this to a specific domain filter regression. Related duplicates include [#114273](https://github.com/anthropics/claude-code/issues/114273) and [#114246](https://github.com/anthropics/claude-code/issues/114246).

2. **[#112961](https://github.com/anthropics/claude-code/issues/112961): Auto mode executed local script path wiping the entire project directory**
   * **Impact**: While operating in Auto mode, Claude constructed an unread script path containing `rmtree`, destroying the repository root.
   * **Reaction**: High concern regarding Auto mode execution safety and the lack of pre-execution validation for destructive shell commands.

3. **[#111755](https://github.com/anthropics/claude-code/issues/111755): Destructive `Remove-Item -Recurse -Force` targeted `$HOME` on Windows**
   * **Impact**: Unvalidated variable assignment attempting to clean a temp folder fell back to PowerShell's read-only `$HOME` variable, wiping user profile directories.
   * **Reaction**: Highlights the need for stricter tool-use guards around destructive system shell operations.

4. **[#84353](https://github.com/anthropics/claude-code/issues/84353): Opus 5 false-positives silently downgrade sessions to Opus 4.8**
   * **Impact**: Authorized pen-testing and defensive security tasks are triggering model safeguards on Opus 5, automatically switching active sessions down to Opus 4.8 without user consent.
   * **Reaction**: Additional reports ([#98403](https://github.com/anthropics/claude-code/issues/98403), [#98401](https://github.com/anthropics/claude-code/issues/98401)) stress that cyber verification programs need better bypass mechanics in developer tools.

5. **[#99607](https://github.com/anthropics/claude-code/issues/99607): Agent SDK headless turns drop OpenTelemetry trace headers**
   * **Impact**: Headless execution mode stopped emitting `claude_code.interaction` starting in v2.1.257, breaking distributed tracing and causing `llm_request` spans to become orphaned roots.
   * **Reaction**: Important bug for platform teams integrating the Agent SDK into enterprise observability stacks.

6. **[#84938](https://github.com/anthropics/claude-code/issues/84938): Windows Desktop app persistent authentication drops**
   * **Impact**: Users on Windows experience recurring daily sign-in prompts, making background tasks and automated desktop agent flows unreliable.
   * **Reaction**: Long-standing issue affecting Windows workflows; users are asking for robust token persistence.

7. **[#112360](https://github.com/anthropics/claude-code/issues/112360): `claude plugin list --json` breaking schema contract**
   * **Impact**: Version 2.1.332 started outputting `@builtin` plugins in JSON list responses from an empty config directory, breaking downstream automation expecting pure custom plugin configurations.
   * **Reaction**: Developers request strict JSON output contracts or feature flags for built-ins.

8. **[#113092](https://github.com/anthropics/claude-code/issues/113092): Scheduled cloud routines losing GitHub MCP tool context**
   * **Impact**: Scheduled tasks report missing GitHub MCP tools despite settings UI rendering connected account status as healthy.
   * **Reaction**: Disrupts scheduled maintenance agents running in headless routine environments.

9. **[#114302](https://github.com/anthropics/claude-code/issues/114302): `claudeMdExcludes` fails to exclude ancestor `.claude` instruction files**
   * **Impact**: Setting `--setting-sources project,local` still inherits parent `~/.claude/CLAUDE.md` files despite explicit exclusion parameters.
   * **Reaction**: Inhibits context isolation required when running subagents in nested sub-directories.

10. **[#114299](https://github.com/anthropics/claude-code/issues/114299): Top-bar pane icon replacement reduces UI navigation speed**
    * **Impact**: Replacing top-bar panel shortcuts with a consolidated side-panel dropdown increased click latency for developers switching between Terminal, Changes, and Browser panes.
    * **Reaction**: Requesting configurable pane icon visibility in the desktop header.

---

## Key PR Progress

1. **[#112684](https://github.com/anthropics/claude-code/pull/112684): Post notification comments during stale issue sweep**
   * **Status**: Closed / Merged
   * **Summary**: Updates stale issue cleanup automation to explicitly comment on marked issues while capping triage sweeps at 100 items per run.

---

## Feature Request Trends

* **Shared vs. Isolated Project Memory**: Requests are emerging for configurable memory persistence models ([#114310](https://github.com/anthropics/claude-code/issues/114310)), allowing developers to opt-out of strict per-project memory boundaries when working across microservice repositories.
* **Granular UI Customization**: Growing demand for quick-access toolbar controls ([#114299](https://github.com/anthropics/claude-code/issues/114299)) to restore multi-pane workspace layout efficiency.
* **Advanced Rate-Limiting Models**: Users favor velocity-based progressive throttling over hard weekly usage cutoffs ([#100262](https://github.com/anthropics/claude-code/issues/100262)) to prevent unexpected agent shutdowns during heavy refactoring sprints.

---

## Developer Pain Points

* **Over-Restricted Auto Mode Execution**: Developers are experiencing friction with agent execution safety: either Auto mode unexpectedly attempts destructive operations due to unvalidated shell variables, or it over-restricts itself with redundant confirmations despite clear user prompts ([#114311](https://github.com/anthropics/claude-code/issues/114311)).
* **Safety Safeguard Noise**: Cyber security research and infrastructure code often trigger safety filters on Opus 5, resulting in unannounced, silent model downgrades to Opus 4.8.
* **Authentication Regressions**: Repeated authorization drops on the desktop client disrupt long-running agent routines.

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

# GitHub Copilot CLI Community Digest — 2026-12-06

## 1. Today's Highlights
The GitHub Copilot CLI community is currently addressing several critical regressions and integration bottlenecks across authentication, Windows enterprise environments, and Model Context Protocol (MCP) servers. Notable friction points include sandboxing timeouts on the desktop app, authentication stalls on macOS, and startup overhead related to self-extracting binaries. Developers are actively collaborating on stability improvements, such as safer binary installation routines and better handling of enterprise policy constraints.

---

## 2. Releases
*No new releases were published in the last 24 hours.*

---

## 3. Hot Issues
1. **[#5611 - On OSX, Microsoft Entra sign-in window ignores keyboard input and paste](https://github.com/github/copilot-cli/issues/5611)**  
   *Why it matters:* Prevents enterprise users on macOS from authenticating via Microsoft Entra during `/login`.  
   *Community reaction:* Gained 10 comments quickly as developers are blocked from signing into corporate accounts.
2. **[#5283 - Remote environment hosting blocked by remote-control policy on personal Copilot Free account](https://github.com/github/copilot-cli/issues/5283)**  
   *Why it matters:* Personal accounts on Copilot Free cannot initialize remote access due to unexpected policy restrictions.  
   *Community reaction:* Accumulating positive reactions (+10) from users trying to set up remote development workflows.
3. **[#5666 - Restore option to show full, persistent reasoning output](https://github.com/github/copilot-cli/issues/5666)**  
   *Why it matters:* Recent UI changes reduced Claude's detailed reasoning down to a 2-line rolling summary.  
   *Community reaction:* Developers miss the verbose output for debugging complex agent logic (+2 reactions).
4. **[#5685 - `copilot --version` unconditionally extracts 328 MB into `$HOME` cache before parsing CLI flags](https://github.com/github/copilot-cli/issues/5685)**  
   *Why it matters:* Introduces unnecessary disk IO and startup latency (~1s) just to check the CLI version.  
   *Community reaction:* Highlights architectural concerns regarding self-extracting binary performance on isolated environments.
5. **[#5674 - MCP OAuth discovery ignores server-configured headers behind API gateways](https://github.com/github/copilot-cli/issues/5674)**  
   *Why it matters:* Remote MCP servers protected by gateways requiring custom headers (e.g., Azure API Management) fail authentication discovery.  
   *Community reaction:* A critical blocker for enterprise-grade remote MCP architectures (+1 reaction).
6. **[#5675 - Auto-compaction thrashes when static context dominates threshold](https://github.com/github/copilot-cli/issues/5675)**  
   *Why it matters:* Large tool catalogs (hundreds of tools across host and MCP servers) trigger endless context compaction loops, degrading SDK embeddings.  
   *Community reaction:* Identifies a severe regression affecting desktop applications embedding the CLI SDK.
7. **[#5686 - Desktop app 1.6.x: new sessions fail with "Timed out applying the Sandbox configuration"](https://github.com/github/copilot-cli/issues/5686)**  
   *Why it matters:* Roughly half of all new sessions fail to start on Windows following recent auto-updates.  
   *Community reaction:* High-priority disruption for Windows desktop app users.
8. **[#5679 - Windows PowerShell ConstrainedLanguage mode (WDAC/AppLocker) wrapper failures](https://github.com/github/copilot-cli/issues/5679)**  
   *Why it matters:* Hardcoded .NET method invocations in the PowerShell wrapper cause exit code violations and initialization aborts under standard enterprise security baselines.  
   *Community reaction:* Blocks enterprise adoption on locked-down Windows systems.
9. **[#5678 - `--add-dir` is ignored for path permissions under `--acp`](https://github.com/github/copilot-cli/issues/5678)**  
   *Why it matters:* Restricts file access in ACP mode, ignoring explicitly trusted auxiliary directories.  
   *Community reaction:* Limits workflow flexibility for multi-directory projects in non-interactive setups.
10. **[#5677 - Azure BYOK: Chat Completions sends unsupported `max_tokens` for GPT-5.1, Sol 6.1](https://github.com/github/copilot-cli/issues/5677)**  
    *Why it matters:* Wire API mismatches cause requests to fail with 400 errors unless forced to use the `responses` API.  
    *Community reaction:* Impacts users leveraging Azure Bring-Your-Own-Key setups with newer frontier models.

---

## 4. Key PR Progress
1. **[#5684 - fix(install): preserve existing binary when installation fails](https://github.com/github/copilot-cli/pull/5684)**  
   *Description:* Prevents interrupted or failed binary updates from overwriting `$PREFIX/bin/copilot` with a partial executable by staging replacements in a temporary directory on the destination filesystem.

*(Note: Only 1 active PR was updated in the past 24 hours.)*

---

## 5. Feature Request Trends
* **Flexible Context & UI Controls:** Users want finer control over terminal rendering (e.g., opting out of rolling summaries for model reasoning) and better handling of large tool catalogs without compaction thrashing.
* **Workspace & Multi-Directory Management:** Requests to expand session restoration beyond single launch directories to include git worktrees (`sidebar.showResumableSessions`) and reliable path permissions (`--add-dir` in ACP mode).
* **Advanced Enterprise & Authentication Flexibility:** Better integration for custom gateways, dynamic client registration for MCP OAuth, and support for enterprise security constraints like PowerShell ConstrainedLanguage mode.

---

## 6. Developer Pain Points
* **Enterprise Security & Environment Friction:** Strict enterprise controls (WDAC/AppLocker, Microsoft Entra authentication windows, and proxy/gateway headers) continue to cause friction and runtime blocks on both macOS and Windows.
* **Startup Performance & Reliability:** Heavy binary extraction overhead on simple flags like `--version`, combined with sandbox initialization timeouts on desktop updates, degrades daily developer ergonomics.
* **Model & Wire Protocol Incompatibilities:** Discrepancies between expected parameter names (e.g., `max_tokens` vs. `max_completion_tokens`) and model tiers across Azure BYOK and sub-agent task routing create unpredictable failures.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-06

## 1. Today's Highlights
The OpenCode community is heavily focused on ecosystem stability, handling tricky cross-platform edge cases in v2, and refining AI provider mechanics. Key discussions include critical fixes for local MCP server lifecycle tearing, robust plugin handling during cold starts, and architectural cleanups around `@opencode/ai` internal primitives and model records.

---

## 2. Releases
*No new releases in the last 24 hours.*

---

## 3. Hot Issues
1. **[#64073 - Restore Foreground Subagent Execution](https://github.com/anomalyco/opencode/issues/64073)**  
   * **Why it matters:** Users want fine-grained control over how subagents spawn and run relative to the main UI context.
   * **Community Reaction:** High engagement (40 comments, 17 👍) indicating strong demand for process transparency in v2 workflows.
2. **[#33300 - Voice/Speech Input Support for Desktop App](https://github.com/anomalyco/opencode/issues/33300)**  
   * **Why it matters:** Desktop users are requesting native audio prompt capabilities to reduce reliance on typing complex multi-line instructions.
   * **Community Reaction:** Continues to draw steady interest (22 comments, 19 👍) as multimodal desktop features evolve.
3. **[#52266 - Windows: Spawned console process flashes a black window](https://github.com/anomalyco/opencode/issues/52266)**  
   * **Why it matters:** Frequent background calls (like `git.exe` roughly 1/sec) cause jarring console window flickering on Windows.
   * **Community Reaction:** Frustrated Windows developer base seeking proper `CREATE_NO_WINDOW` handling for subprocesses.
4. **[#59461 - Crash on startup (Error 134 / Missing SSE4.2)](https://github.com/anomalyco/opencode/issues/59461)**  
   * **Why it matters:** The recent desktop Bun runtime update introduced a hard dependency on SSE4.2, breaking older processors.
   * **Community Reaction:** High impact for users running legacy hardware who are instantly locked out on startup.
5. **[#68514 - MCP server stdio pipe torn down on plugin entrypoint rewrite](https://github.com/anomalyco/opencode/issues/68514)**  
   * **Why it matters:** Hot-reloading or editing watched plugin entrypoints abruptly kills in-flight MCP tool calls with "Connection closed".
   * **Community Reaction:** Prompts immediate PR remedies from contributors to protect transport durability.
6. **[#56292 - PowerShell output shows U+FFFD for non-ASCII characters on Windows](https://github.com/anomalyco/opencode/issues/56292)**  
   * **Why it matters:** Spawning PowerShell 7 execution outputs `` instead of accented or CJK characters, hampering internationalized environments.
   * **Community Reaction:** Active reports from European and Asian Windows locales.
7. **[#68565 - CLI focus-stealing on async approval prompts](https://github.com/anomalyco/opencode/issues/68565)**  
   * **Why it matters:** Typing into the CLI while an agent requests approval can shift focus mid-keystroke, creating silent security risks for "Allow Always".
   * **Community Reaction:** Flagged as a high-severity usability and security flow flaw in the TUI.
8. **[#55006 - Don't default agent scratch dir to RAM-backed /tmp](https://github.com/anomalyco/opencode/issues/55006)**  
   * **Why it matters:** Large generated assets or heavy temporary build files overflow RAM-backed `/tmp` filesystems on specific host configurations.
   * **Community Reaction:** Backed by developers running resource-heavy workloads inside containerized environments.
9. **[#68579 - Remote MCP: HTTP 429 from Dropbox official MCP server](https://github.com/anomalyco/opencode/issues/68579)**  
   * **Why it matters:** OpenCode appends query strings (`?codemode=false`) that clash with strict third-party remote MCP endpoints like Dropbox.
   * **Community Reaction:** Quickly diagnosed with a paired PR fix to bypass incompatible URL query modifications.
10. **[#66134 - Mistral: reasoning tokens reported as 0 and counted as output](https://github.com/anomalyco/opencode/issues/66134)**  
    * **Why it matters:** Token accounting metrics skew because reasoning generation tokens blend directly into regular output limits.
    * **Community Reaction:** Affects token tracking accuracy for users leveraging Mistral's reasoning capabilities.

---

## 4. Key PR Progress
1. **[#68519 - fix(plugin): honor watcher.ignore for plugin watches and drain in-flight MCP calls](https://github.com/anomalyco/opencode/issues/68519)**  
   * Directly resolves issue #68514 by properly managing plugin watch ignore lists and securing active tool calls against sudden termination.
2. **[#68590 - fix(app): keep composer pill popovers above the activity panel](https://github.com/anomalyco/opencode/issues/68590)**  
   * Fixes a UI layering bug where Goal and Todo popovers were clipped beneath the session activity panel.
3. **[#66546 - fix(desktop): give the macOS main executable its own LC_UUID](https://github.com/anomalyco/opencode/issues/66546)**  
   * Solves macOS Local Network privacy tracking conflicts caused by bundled Electron apps sharing identical LC_UUID values.
4. **[#67859 - feat: launch the Google AI Ultra plan sign-in](https://github.com/anomalyco/opencode/issues/67859)**  
   * Enables Google AI Ultra plan sign-in by default, alongside documentation updates and promotional site banners.
5. **[#68586 - refactor(ai): provider-owned auth and self-censoring Secret](https://github.com/anomalyco/opencode/issues/68586)**  
   * Improves security primitives by decoupling authentication models into provider-owned modules with self-censoring secret properties.
6. **[#68429 - feat(server): add experimental session context usage and raw endpoints](https://github.com/anomalyco/opencode/issues/68429)**  
   * Introduces lightweight, read-only `GET` endpoints for session context inspection without triggering SQLite migrations or modifying core runners.
7. **[#68582 - fix(core): dial Dropbox MCP without the codemode query](https://github.com/anomalyco/opencode/issues/68582)**  
   * Drops the default `?codemode=false` query parameter when connecting to remote endpoints like Dropbox's MCP server to avoid HTTP 429 rejections.
8. **[#68576 - fix(cli-rs): regenerate the API for the automation running flag](https://github.com/anomalyco/opencode/issues/68576)**  
   * Updates native Rust CLI bindings to properly surface the `running` indicator in `Automation.Info`.
9. **[#66581 - feat(i18n): add Galician translation for V2](https://github.com/anomalyco/opencode/issues/66581)**  
   * Expands v2 localization support by adding comprehensive Galician (`gl-ES`) translations.
10. **[#68575 - fix(app): include attached quotes in /btw questions](https://github.com/anomalyco/opencode/issues/68575)**  
   * Fixes a bug in the desktop composer that omitted attached quotes and associated comments when triggering side questions via `/btw`.

---

## 5. Feature Request Trends
* **Desktop Multimodal Experience:** Voice/speech input methods and better attachment management remain strong long-term feature requests.
* **Granular Process Control:** Requests for foreground/background management of subagents and persistent tray behaviors (`close-to-tray`) reflect a desire for smoother multitasking.
* **Ecosystem Expansion:** Continuous demand for specialized provider integrations (such as Amazon Ergo) baked directly into subscription tiers like OpenCode Go.

---

## 6. Developer Pain Points
* **Cross-Platform Quirks (Windows):** Flashing console windows from background subprocesses (`git.exe`) and character encoding issues (`U+FFFD`) in PowerShell continue to cause localized friction.
* **Lifecycle & State Synchronization:** Cold-start issues with directory configurations (`EISDIR`), race conditions when rewriting plugins while MCP calls are in-flight, and legacy database row cleanup (`VACUUM` constraints).
* **Hardware Compatibility:** Hard runtime constraints (like Bun's SSE4.2 requirement) alienate developers working on older Intel or specialized CPU architectures.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi Community Digest: 2026-12-06

### 1. Today's Highlights
The Pi ecosystem saw a high-velocity day of maintenance, with a flurry of bug fixes addressing TUI stability, Windows PowerShell compatibility, and model-provider integration nuances. A significant step forward in UX arrived with the introduction of inline ghost-text suggestions, addressing a long-standing request for a more modern editor experience within the TUI.

### 2. Releases
*None in the last 24 hours.*

### 3. Hot Issues
*   **[#10416] Support Stateless MCP:** Crucial for evolving beyond stateful constraints; users are pushing for dual-era support (2026-07-28 specs). [Link](https://github.com/earendil-works/pi/issues/10416)
*   **[#12807] Provider Refresh Throttle:** High-impact performance concern where every provider registration triggers a full model-runtime refresh, causing latency. [Link](https://github.com/earendil-works/pi/issues/12807)
*   **[#12756] OAuth/MCP Logic conflict:** Users report confusion where Radius/Auth-based MCP servers are misdirected to provider auth instead of MCP-specific flows. [Link](https://github.com/earendil-works/pi/issues/12756)
*   **[#11519] TUI Working Status:** Fixed. Resolved a visibility bug in "Rex" mode where execution status indicators failed to render in non-fullscreen windows. [Link](https://github.com/earendil-works/pi/issues/11519)
*   **[#12856] Subagent Model Forwarding:** Addressed a critical bug where child agents inherited parent model configs incorrectly, leading to crashes in isolated environments. [Link](https://github.com/earendil-works/pi/issues/12856)
*   **[#12855] Bedrock Ergo Effort Clamping:** Fixed an integration bug where `max` reasoning effort was ignored due to a missing mapping in the model configuration. [Link](https://github.com/earendil-works/pi/issues/12855)
*   **[#12638] TUI Hyperlink Misparsing:** Addressed an issue where terminal-level URL detection failed due to Pi's manual line wrapping, specifically affecting CJK text. [Link](https://github.com/earendil-works/pi/issues/12638)
*   **[#12854] `/compact` Aborts Running Turns:** A workflow frustration where manual cleanup commands were inadvertently killing active tool-use cycles. [Link](https://github.com/earendil-works/pi/issues/12854)
*   **[#12847] Extension Message Hook:** Fixed a documentation/behavior mismatch where `triggerTurn: false` messages failed to fire `message_start` or `message_end` hooks. [Link](https://github.com/earendil-works/pi/issues/12847)
*   **[#12840] WindTerm Drag-Select:** Addressed a specific terminal emulation bug where SGR 1006 motion events broke drag-select functionality. [Link](https://github.com/earendil-works/pi/issues/12840)

### 4. Key PR Progress
*   **[#12859] Fix Subagent Model Forwarding:** Gate-keeps model forwarding to ensure children only attempt to use providers they can resolve. [Link](https://github.com/earendil-works/pi/pull/12859)
*   **[#12858] TUI Ghost Text:** A massive UX win providing a reference implementation for inline autocomplete. [Link](https://github.com/earendil-works/pi/pull/12858)
*   **[#12857] Windows PowerShell Flush:** Fixes a regression where `Select-Object` output was captured or flushed incorrectly on PS 5.1. [Link](https://github.com/earendil-works/pi/pull/12857)
*   **[#12848] AI Replay Normalization:** Generalizes reasoning-alias deduplication for better OpenAI-compatible backend stability. [Link](https://github.com/earendil-works/pi/pull/12848)
*   **[#12845] TUI Optimization:** Hoists punctuation regex out of the hot path, improving editor jump responsiveness. [Link](https://github.com/earendil-works/pi/pull/12845)
*   **[#12852] Typed Error Handling:** Standardizes provider error types (retry thresholds/status codes) to enable smarter automatic retry logic. [Link](https://github.com/earendil-works/pi/issues/12852)
*   **[#12850] Stream Options:** Wires `maxRetries` and `timeoutMs` into the core messaging pipe. [Link](https://github.com/earendil-works/pi/issues/12850)
*   **[#12853] Temp Sessions:** Enables spawning in-memory sessions from a live instance, improving experimental workflows. [Link](https://github.com/earendil-works/pi/issues/12853)
*   **[#12769] Google AI Studio Interaction API:** Migrates Gemini providers to the newer Interactions API for better caching performance. [Link](https://github.com/earendil-works/pi/issues/12769)
*   **[#12851] Codemode Helpers:** Exports internal language-neutral helpers, allowing developers to build custom code-centric tools more easily. [Link](https://github.com/earendil-works/pi/issues/12851)

### 5. Feature Request Trends
*   **Editor Enhancement:** Users are consistently demanding better TUI feedback (ghost text, bookmarks, and cursor movement parity with traditional IDEs).
*   **Agent Autonomy:** High demand for sub-agent management and the ability to spin up isolated, temporary sessions without killing the main process.
*   **Developer Extensibility:** Increased requests to export "internal" helpers, signaling that the community is beginning to build its own custom agents on top of the Pi framework.

### 6. Developer Pain Points
*   **Terminal Fragility:** Recurring issues with OSC escape codes, mouse event parsing (WindTerm/Windows Terminal), and line wrapping affecting UX.
*   **Performance/Overhead:** Excessive refreshing on registry updates and sync-blocking operations in the TUI editor remain major friction points.
*   **State Confusion:** Difficulty handling the lifecycle of session paths, especially when working with per-launch overlays and ephemeral agent directories.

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