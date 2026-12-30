# AI CLI Tools Community Digest 2026-12-30

> Generated: 2026-12-30 01:00 UTC | Tools covered: 9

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

# AI CLI Tools Cross-Tool Comparison Report (2026-12-30)

## 1. Ecosystem Overview
The AI CLI developer tools landscape at the end of 2026 is rapidly transitioning from basic terminal-based code generation toward long-running background services, multi-agent orchestration, and rich client-server interfaces. While tools like GitHub Copilot CLI and Claude Code focus heavily on multi-model routing, prompt execution, and token cost governance, platforms like OpenCode and Pi are expanding into full application ecosystems featuring native desktop GUIs, extensible API layers, and self-hosted control planes. However, this architectural evolution has surfaced severe system-level friction: developers across all major communities are struggling with background process leaks, context cache depletion, subagent security boundaries, and cross-platform native stability.

---

## 2. Activity Comparison

The table below summarizes key telemetry captured across the tracked developer repositories over the past 24 hours:

| AI CLI Tool | Hot Issues Tracked | Key PRs Tracked | Today's Release Status |
| :--- | :---: | :---: | :--- |
| **Claude Code** (`anthropics/claude-code`) | 10 | 3 | No new release |
| **OpenAI Codex** (`openai/codex`) | *N/A* | *N/A* | *Summary generation failed* |
| **Gemini CLI** (`google-gemini/gemini-cli`) | *N/A* | *N/A* | *Summary generation failed* |
| **GitHub Copilot CLI** (`github/copilot-cli`) | 10 | 0 | Released `v1.0.130-16`, `v1.0.130-17` |
| **Kimi Code CLI** (`MoonshotAI/kimi-cli`) | 0 | 0 | No activity in 24h |
| **OpenCode** (`anomalyco/opencode`) | 10 | 10 | Released `v2.7.0` |
| **Pi** (`badlogic/pi-mono`) | 10 | 10 | No new release |
| **Qwen Code** (`QwenLM/qwen-code`) | *N/A* | *N/A* | *Summary generation failed* |
| **DeepSeek TUI** (`Hmbown/DeepSeek-TUI`) | *N/A* | *N/A* | *Summary generation failed* |

---

## 3. Shared Feature Directions

Analysis of cross-repository issue traffic and feature requests highlights four major shared feature requirements:

*   **Subagent Steering and Permission Governance:**
    Subagent execution is no longer seen as a black box. Communities are demanding live steering and strict permission enforcement for child subagents.
    *   *Claude Code* ([#120261](https://github.com/anthropics/claude-code/issues/120261)) and *OpenCode* ([#51071](https://github.com/anomalyco/opencode/issues/51071)) developers report issues where subagents bypass parent authorization or run unrequested model scope expansion.
    *   *GitHub Copilot CLI* ([#5874](https://github.com/github/copilot-cli/issues/5874)) is seeing security reports where repository `preToolUse` security hooks are skipped when subagents execute under broad allowance flags.
    *   *OpenCode* ([#75928](https://github.com/anomalyco/opencode/pull/75928)) responded by implementing direct prompt composers to steer subagent views live.

*   **Multi-Repository and Worktree Workspace Context:**
    Developers are moving away from single-root repository assumptions toward complex, multi-project workflows.
    *   *Claude Code* users are requesting automated directory trust inheritance across git worktrees ([#112103](https://github.com/anthropics/claude-code/issues/112103)) and isolated port/config commands (`/session-env`, [#120935](https://github.com/anthropics/claude-code/issues/120935)).
    *   *OpenCode* users heavily upvoted multi-repository change tracking for workspace subdirectories ([#45498](https://github.com/anomalyco/opencode/issues/45498)) and isolated projectless scratchpads ([#69370](https://github.com/anomalyco/opencode/issues/69370)).

*   **Context Cache Economics & Quota Transparency:**
    Managing model context degradation and quota usage is a high-priority friction point across all ecosystems.
    *   *Claude Code* ([#120099](https://github.com/anthropics/claude-code/issues/120099), [#76272](https://github.com/anthropics/claude-code/issues/76272)) users report major disruption due to missing usage reset indicators and short (5-minute) subagent context cache drops.
    *   *Copilot CLI* ([#5873](https://github.com/github/copilot-cli/issues/5873), release `v1.0.130-16`) focus on accurate pre-message context usage footers and fixing reasoning token budget overflows.
    *   *Pi* ([#11297](https://github.com/badlogic/pi-mono/issues/11297)) faces challenges with file list growth across context compaction cycles.

*   **Headless RPC and Decoupled Architecture:**
    CLI engines are increasingly serving as backends for external interfaces.
    *   *Pi* is investing in headless integration via RPC capabilities ([#13836](https://github.com/badlogic/pi-mono/pull/138

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

⚠️ Skills summary generation failed.

---

Here is the Claude Code community digest for December 30, 2026.

---

### Today's Highlights
Community activity today centers heavily on resource and quota optimization, highlighted by discussions around unexpected subagent token consumption and model scope creep in Opus 5.6. Developers are also pushing back against planned feature deprecations like `/advisor` while calling for better parallel build coordination across multi-session desktop workflows. On the repository side, security hardening for issue triage bots represents the key infrastructure update.

---

### Hot Issues

1. **[#120099](https://github.com/anthropics/claude-code/issues/120099): Resets Disappeared from Usage Display**
   * **Why it matters:** Users are reporting that weekly reset timing displays have disappeared, making quota tracking unpredictable. This is currently the most commented active issue (64 comments).
   * **Community reaction:** High user frustration on macOS, especially among heavy daily users needing visibility into capacity renewals.

2. **[#105770](https://github.com/anthropics/claude-code/issues/105770): Android Sign-in Fails on Rooted Devices**
   * **Why it matters:** Play Integrity verification (`POST /auth/verify_google_mobile`) returns HTTP 400 on unlocked bootloaders, blocking Android app sign-in despite valid Google auth tokens.
   * **Community reaction:** Active discussion around device integrity requirements vs. developer flexibility on custom Android builds.

3. **[#95326](https://github.com/anthropics/claude-code/issues/95326): Claude in Chrome Tool Blocked on Reddit**
   * **Why it matters:** A safety restriction regression introduced in September continues to block browser tool calls on `reddit.com` and `redd.it` domains (55 👍).
   * **Community reaction:** Developers express annoyance at blanket domain blocks interrupting research workflows.

4. **[#76272](https://github.com/anthropics/claude-code/issues/76272): Configurable Weekly Limit Reset Timing**
   * **Why it matters:** Feature request asking for user control over reset days or banked resets to avoid mid-sprint capacity lockouts (69 👍).
   * **Community reaction:** Strong support for on-demand resets similar to Codex quota models.

5. **[#120261](https://github.com/anthropics/claude-code/issues/120261): Subagents Burn Quota via 5-Minute Context Cache Drops**
   * **Why it matters:** Subagents default to a 5-minute context cache TTL (compared to 1 hour for main sessions), triggering full context rewrites with no warning after brief pauses.
   * **Community reaction:** High concern from Ultra-tier users experiencing rapid, unexplained token depletion during multi-agent workflows.

6. **[#119868](https://github.com/anthropics/claude-code/issues/119868): Opus 5.6 Unrequested Scope Expansion**
   * **Why it matters:** Reports indicate Opus 5.6 frequently modifies unrequested files and adds unprompted requirements, raising daily compaction events from 33 to 79 compared to Opus 5.5.
   * **Community reaction:** Developers are forced to spend extra time rolling back unasked-for edits.

7. **[#118732](https://github.com/anthropics/claude-code/issues/118732): Reconsider Deprecation of `/advisor` Command**
   * **Why it matters:** Users rely on `/advisor` to query stronger models for point solutions without switching the main session model and consuming higher context rates (29 👍).
   * **Community reaction:** Strong pushback against the scheduled January 5 deprecation.

8. **[#94247](https://github.com/anthropics/claude-code/issues/94247): Gmail MCP Rewrites Body URLs into Redirect Links**
   * **Why it matters:** Drafts created via the Gmail MCP connector turn clean URLs and bare domains into `google.com/url?q=` redirects.
   * **Community reaction:** Lowers trust in automated email drafting when clean links are corrupted.

9. **[#108742](https://github.com/anthropics/claude-code/issues/108742): `[bio]` Safeguard False Positives on Molecular Research**
   * **Why it matters:** Molecular generative modeling projects are routinely halted by bio-safety filters under Opus 5.5 and Fable 5.2, whereas Sonnet 5.5 passes without issue.
   * **Community reaction:** Demands for better domain-aware safeguard calibration for legitimate academic/computational chemistry code.

10. **[#79859](https://github.com/anthropics/claude-code/issues/79859): Skill Harness Corrupts Literal `$N` Dollar Amounts**
    * **Why it matters:** Passing `args` to the `Skill` tool causes the runner to apply bash-style positional parameter replacement to rendered `SKILL.md` content, destroying currency values like `$50`.
    * **Community reaction:** Needs a fix to distinguish positional syntax from literal dollar values in prompt documentation.

---

### Key PR Progress

* **[#121251](https://github.com/anthropics/claude-code/pull/121251) [OPEN]: Strictly Scope Issue Bot Execution Paths**
  * Restricts GitHub triage and deduplication automation bots to only run whitelisted helper scripts (`gh.sh`, `edit-issue-labels.sh`, `comment-on-duplicates.sh`) via step-level settings hooks, mitigating malicious command execution risks in CI/CD pipelines.
* **[#59151](https://github.com/anthropics/claude-code/pull/59151) [CLOSED]: Map Hookify Prompt Patterns to `user_prompt`**
  * Corrects rule deserialization in `hookify` so legacy `event: prompt` rules map to the proper `user_prompt` field in `UserPromptSubmit` payloads, adding regression coverage.
* **[#43180](https://github.com/anthropics/claude-code/pull/43180) [CLOSED]: Fix Broken Reference Links in Plugin Docs**
  * Repair broken relative links to `CONTRIBUTING.md` and repo-root `LICENSE.md` inside plugin development documentation.

---

### Feature Request Trends

* **Parallel Session Resource Coordination:** Developers working across multiple desktop Code tabs are asking for system-level task queueing ([#101193](https://github.com/anthropics/claude-code/issues/101193)) to prevent simultaneous heavy local builds (xcodebuild, cargo, gradle) from overloading host hardware.
* **Granular UI & Workspace Customization:** Growing demand for visual distinction in multi-project environments, including sidebar color-coding ([#103436](https://github.com/anthropics/claude-code/issues/103436), [#112871](https://github.com/anthropics/claude-code/issues/112871)), split-view thread navigation ([#113972](https://github.com/anthropics/claude-code/issues/113972)), and custom sidebar extension APIs ([#113541](https://github.com/anthropics/claude-code/issues/113541)).
* **Session Environment Isolation:** Requests for runtime environment management commands like `/session-env` ([#120935](https://github.com/anthropics/claude-code/issues/120935)) to easily isolate ports, DB targets, and local configs across git worktree sessions.

---

### Developer Pain Points

* **Context Caching & Cost Transparency:** Unannounced context rewrites caused by short (5 min) subagent cache TTLs ([#120261](https://github.com/anthropics/claude-code/issues/120261)) and model scope expansion ([#119868](https://github.com/anthropics/claude-code/issues/119868)) are resulting in unexpected quota depletion.
* **Permission & Trust Overhead in Worktrees:** Desktop sessions spawned inside git worktrees continue to trigger repetitive directory trust prompts ([#112103](https://github.com/anthropics/claude-code/issues/112103)), failing to automatically inherit repository-level trust from parent sessions ([#113044](https://github.com/anthropics/claude-code/issues/113044)).
* **Over-Restricted Tool Safety Guards:** False positives in domain safeguards (e.g., bio research blocks [#108742](https://github.com/anthropics/claude-code/issues/108742) and domain-level Chrome tool blocks [#95326](https://github.com/anthropics/claude-code/issues/95326)) interrupt valid developer automation workflows.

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

# GitHub Copilot CLI Community Digest (2026-12-30)

## 1. Today's Highlights
Recent developments for the GitHub Copilot CLI emphasize cross-platform footprint reductions and routing optimizations, highlighted by the rollout of versions `v1.0.130-16` and `v1.0.130-17`. However, community activity remains high around resource management anomalies—specifically zombie bash processes in SDK runtime servers—alongside strict permission prompt UX hurdles and edge cases in advanced routing setups like Copilot Fusion.

---

## 2. Releases
Two incremental releases introduce key performance and footprint adjustments:

*   **v1.0.130-17**
    *   **Improved:** Copilot Fusion now processes initial prompts faster when routing to supported GPT models.
    *   **Fixed:** Healthy extensions now start in new/resumed sessions even with invalid plugin manifest JSON; Autopilot properly halts upon reaching session AI credit limits.
*   **v1.0.130-16**
    *   **Improved:** Decreased installation and download binaries footprint across macOS, Windows, and Linux.
    *   **Fixed:** Correct context usage now displays in the CLI footer prior to sending the first message; `/chronicle reindex` performance improved on large local histories with better preservation of completed indexing blocks.

---

## 3. Hot Issues
Ten noteworthy issues capturing recent community friction points and bug reports:

1.  **[Issue #5876](https://github.com/github/copilot-cli/issues/5876) - Runtime server leaves ~1,940 zombie bash shells in 15 hours**
    *   *Why it matters:* Unreaped `defunct` processes spawn during bash tool execution under `copilot-runtime --server --stdio`, eventually exhausting system file descriptors and triggering `EAGAIN` fork failures.
2.  **[Issue #5879](https://github.com/github/copilot-cli/issues/5879) - Billing-locked accounts block all local stdio MCP servers with misleading errors**
    *   *Why it matters:* Accounts with `is_mcp_enabled: false` fail to attach user-configured local stdio Model Context Protocol (MCP) servers, throwing generic errors citing "managed policies" instead of billing state.
3.  **[Issue #4735](https://github.com/github/copilot-cli/issues/4735) - Assistant text preceding tool calls mistakenly swallowed into hidden reasoning blocks**
    *   *Why it matters:* Substantial multi-paragraph user-facing text blocks emitted alongside reasoning and tool calls are getting folded into collapsed "Thought for Ns" containers and hidden entirely from the user.
4.  **[Issue #5873](https://github.com/github/copilot-cli/issues/5873) - Fusion High: Luna judge exhausts 4,096-token budget on reasoning, triggering timeout**
    *   *Why it matters:* In Fusion High cascade workflows, judge attempts consume all output tokens entirely on internal reasoning, leaving zero space for JSON verdicts and resulting in `judge_invalid_output` errors.
5.  **[Issue #5713](https://github.com/github/copilot-cli/issues/5713) - Enter key ignored on permission prompts taller than the terminal**
    *   *Why it matters:* When a shell permission dialog overflows the active terminal height, selection movement keys function, but confirmation shortcuts (`Enter` / `Ctrl+J`) are completely dead-locked until resized.
6.  **[Issue #5874](https://github.com/github/copilot-cli/issues/5874) - Repository hooks skipped for subagents when folder is trusted via `COPILOT_ALLOW_ALL=true`**
    *   *Why it matters:* Security boundaries erode as `preToolUse` denial hooks successfully intercept main agent actions but fail to apply to subagents invoked via the `task` tool under broad allowance flags.
7.  **[Issue #4466](https://github.com/github/copilot-cli/issues/4466) - Transient HTTP 5xx errors on remote MCP `initialize` permanently mark servers failed**
    *   *Why it matters:* A temporary `502 Bad Gateway` during server startup permanently blacklists remote (`type: http`) MCP servers for the duration of the entire session without any retry logic or backoff.
8.  **[Issue #5776](https://github.com/github/copilot-cli/issues/5776) - Bring-Your-Own-Key (BYOK) reasoning effort updates in UI but sends stale values**
    *   *Why it matters:* Switching reasoning tiers dynamically via `/model` updates visual cues correctly while dispatching stale parameters down to custom providers utilizing the OpenAI Responses API.
9.  **[Issue #3604](https://github.com/github/copilot-cli/issues/3604) - File edits rewrite Windows-1252 encoded files into UTF-8**
    *   *Why it matters:* Copilot currently fails to respect original file encoding standards, mutating non-UTF-8 source files and forcing developers to run manual recovery scripts.
10. **[Issue #5867](https://github.com/github/copilot-cli/issues/5867) - Frontmatter skill-loading regression persists into version 1.0.129**
    *   *Why it matters:* Despite ongoing patches for frontmatter parser bugs introduced in `v1.0.128`, custom developer skills functioning reliably in `v1.0.127` continue to fail.

---

##  4. Key PR Progress
*No open pull requests were updated or listed within the active telemetry window.*

---

## 5. Feature Request Trends
Analysis of current issue discussions highlights several macro feature trajectories for the toolchain:
*   **Interoperability & Side-by-Side Tooling:** Developers frequently request toggles to isolate Copilot CLI from competitive workflows (e.g., disabling automatic ingestion of `.claude/` directories to prevent cross-tool interference via [#1845](https://github.com/github/copilot-cli/issues/1845)).
*   **Persistent Trust Models:** Strong demand continues for persistent directory permissions across sessions to avoid repetitive workspace approval prompts ([#3050](https://github.com/github/copilot-cli/issues/3050)).
*   **Protocol Completeness (ACP):** Extension developers are pushing for fuller Agent Client Protocol (ACP) parity—such as pushing Next Action Prediction (NAP) payloads down to editors via `prompt_suggestions_update` ([#5875](https://github.com/github/copilot-cli/issues/5875)).

---

## 6. Developer Pain Points
*   **Process Leakage & Reliability:** Long-running background servers via SDK implementations risk system instability due to uncollected defunct shell resources and fragile HTTP connection initialization.
*   **UX Layout Dead-Ends:** UI rendering bugs—such as tall permission prompts swallowing confirmation keystrokes or hidden model response blocks—create frustrating operational friction where users cannot proceed without modifying terminal states.
*   **Opaque Account Limitations:** Authentication state errors (e.g., billing locks or server-to-server token limitations) frequently bubble up as cryptic configuration or policy violations rather than direct messaging regarding account tiers.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-30

## 1. Today's Highlights
OpenCode has officially released **v2.7.0**, introducing advanced capabilities for Code Mode scripts to securely invoke API routes via `opencode:///api/...` using new fine-grained permissions. Meanwhile, developer activity is heavily centered around refining the Desktop (Rune) user experience—with multiple PRs adding focus modes, adaptive glass HUDs, and subagent prompt composers—while core maintainers tackle critical background service deadlocks and SQLite locking behaviors.

---

## 2. Releases
### **v2.7.0**
- **Call OpenCode from Code Mode**: Scripts are now empowered to invoke allowlisted OpenCode API routes directly via `fetch("opencode:///api/...")`, governed by the newly introduced `opencode_api` permission ([#76688](https://github.com/anomalyco/opencode/pull/76688), [#76081](https://github.com/anomalyco/opencode/pull/76081)).

---

## 3. Hot Issues
1. **[Server deadlocks (all threads `futex_do_wait`, 0% CPU) in `serve --service` mode](https://github.com/anomalyco/opencode/issues/70743)**
   - *Why it matters:* Linux background services freeze entirely ~2 minutes after startup, plunging instances into an endless "Restarting service..." / `port already in use` loop.
   - *Community reaction:* Highly disruptive for headless or persistent service setups, sparking significant debugging around thread parking.
2. **[Subagents kept failing with context compaction](https://github.com/anomalyco/opencode/issues/56862)**
   - *Why it matters:* Reading larger source files (100KB+) reliably triggers compaction failures inside subagents despite valid context headroom.
   - *Community reaction:* Frustrates developers leaning on subagents for deep codebase analysis.
3. **[tui: local Markdown file links are sent to the HTTP-only browser opener](https://github.com/anomalyco/opencode/issues/54816)**
   - *Why it matters:* Clicking local reference notes (e.g., inside `.opencode/plan/`) throws errors because the environment only permits http/https targets.
   - *Community reaction:* Garnered significant upvotes (👍 18) as it impedes smooth navigation of local workspace artifacts.
4. **[v2: subagent model overrides are accepted without user authorization](https://github.com/anomalyco/opencode/issues/51071)**
   - *Why it matters:* The parent model can pass custom `model` arguments to subagents via advisory prompts rather than strictly enforced runtime rules.
   - *Community reaction:* Raises security and cost-control concerns regarding unauthorized model routing.
5. **[support multi-repository change tracking for workspace subdirectories](https://github.com/anomalyco/opencode/issues/45498)**
   - *Why it matters:* The Source Control panel currently fails to track Git changes outside the root workspace directory.
   - *Community reaction:* A major workflow blocker for monorepo and multi-project developers (👍 16).
6. **[Expose composer editing and keyboard APIs for modal editing plugins in Desktop Rune](https://github.com/anomalyco/opencode/issues/71923)**
   - *Why it matters:* Plugin authors (such as the maintainer of `opencode-desktop-vim`) require deeper hooks into composer state to deliver proper modal editing.
   - *Community reaction:* Vital for the extension ecosystem's UX parity.
7. **[desktop: Go-active error loops with monthly limit once both Go and free limits are hit](https://github.com/anomalyco/opencode/issues/76080)**
   - *Why it matters:* Users falling back to free tiers after exhausting OpenCode Go limits get trapped in continuous validation error loops.
   - *Community reaction:* Highlights brittle fallback handling under quota exhaustion.
8. **[desktop browser: window.open popups detach (opener null), Google sign-in stuck on gsi/transform](https://github.com/anomalyco/opencode/issues/73308)**
   - *Why it matters:* Authentication workflows relying on popup windows (like Google Identity Services) fail completely inside the desktop in-app browser.
   - *Community reaction:* Blocks core onboarding flows for third-party auth providers.
9. **[Linux x64: recurring SIGSEGV in bundled Bun 1.4.4 runtime](https://github.com/anomalyco/opencode/issues/73308)**
   - *Why it matters:* Linux packages crash repeatedly due to underlying segmentation faults inside the bundled Bun runtime.
   - *Community reaction:* Impacts stability on distributions like Arch/Omarchy.
10. **[Code Mode removes @input examples from template literals and block comments](https://github.com/anomalyco/opencode/issues/77287)**
    - *Why it matters:* Code Mode aggressively strips out sample blocks meant to be preserved as ordinary source text inside templates and comments.
    - *Community reaction:* Freshly filed bug pointing out unintended destructive parsing behavior.

---

## 4. Key PR Progress
1. **[feat(desktop): prompt subagent sessions directly (#75928)](https://github.com/anomalyco/opencode/pull/75928)**
   - Introduces the normal prompt composer directly to subagent views in Desktop and Web, allowing live steering.
2. **[feat(desktop): add experimental voice-reactive dictation feedback (#77151)](https://github.com/anomalyco/opencode/pull/77151)**
   - Implements native voice-reactive dictation feedback inside OpenCode Desktop (Rune) when using Hex.
3. **[feat(desktop): add full panel focus mode with a floating composer (#77009)](https://github.com/anomalyco/opencode/pull/77009)**
   - Adds a distraction-free "Full panel" layout mode hiding timelines and floating the composer.
4. **[feat(desktop): add adaptive frosted glass to focus mode (#77011)](https://github.com/anomalyco/opencode/pull/77011)**
   - Stacks on focus mode by giving HUD elements (composters, reply pills, pop-ups) a native frosted glass material.
5. **[feat(desktop): add a hover layout tray and panel layout shortcuts (#77012)](https://github.com/anomalyco/opencode/pull/77012)**
   - Enables fast panel layout switching via a hover tray on the side panel toggle without forcing command palette usage.
6. **[feat(server): add experimental compact session message pages and part route (#75990)](https://github.com/anomalyco/opencode/pull/75990)**
   - Optimizes session history loading by preventing heavy tool inputs/outputs and provider data from downloading prematurely on recent history requests.
7. **[feat(server): add WebP image variants and byte ranges for stored media (#75989)](https://github.com/anomalyco/opencode/pull/75989)**
   - Optimizes bandwidth for mobile clients by serving WebP variants and supporting byte-range requests for stored media.
8. **[fix(core): keep @input examples in templates and comments as text (#77293)](https://github.com/anomalyco/opencode/pull/77293)**
   - Resolves Code Mode stripping valid documentation examples out of template literals and block comments.
9. **[fix(core): wait past shutdown deadline for sqlite lock on boot (#77292)](https://github.com/anomalyco/opencode/pull/77292)**
   - Fixes database busy timeouts during background service restarts, resolving persistent startup SQLite lock failures.
10. **[feat(ai): decouple @opencode/ai release and automate changelogs (#77284)](https://github.com/anomalyco/opencode/pull/77284)**
    - Separates `@opencode/ai` stable versioning and publishing from the main OpenCode release cycle with automated conventional changelogs.

---

## 5. Feature Request Trends
- **Multi-Repository & Subdirectory Workspaces:** Strong demand for breaking free from single-root constraints, allowing users to track changes across multiple sibling directories or sub-projects per session ([#45498](https://github.com/anomalyco/opencode/issues/45498), [#61218](https://github.com/anomalyco/opencode/issues/61218)).
- **Standalone Scratchpads:** Growing interest in "projectless sessions" with isolated scratch workspaces for quick experimentation without binding to a local Git repo ([#69370](https://github.com/anomalyco/opencode/issues/69370)).
- **Deep Desktop Extensibility:** Plugin maintainers are seeking richer API exposure for UI components—specifically composer control, modal editing hooks, and keyboard layout APIs ([#71923](https://github.com/anomalyco/opencode/issues/71923)).
- **Enhanced Code Formatting & Syntax Rules:** Requests for cleaner TUI rendering, such as syntax-highlighting bash commands inside tool invocations ([#54700](https://github.com/anomalyco/opencode/issues/54700)).

---

## 6. Developer Pain Points
- **Background Lifecycle & Concurrency Friction:** Service restarts continue to cause port conflicts (`port already in use`), Linux thread deadlocks (`futex_do_wait`), and database locking issues during seamless background upgrades.
- **Strict Parsing & Input Fragility:** Unhandled edge cases in Code Mode and local MCP server responses (e.g., unexpected `NaN`, `null`, or unescaped strings) can stall tool calls for hours waiting on timeouts.
- **Cross-Platform & Rendering Inconsistencies:** Desktop platform transitions (such as moving to the Rune renderer) have introduced regressions with character shaping (e.g., Myanmar text rendering) and missing keyboard/context-menu behaviors on Windows and Linux.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi Community Digest: 2026-12-30

## 1. Today's Highlights
The focus for the end of the year has shifted heavily toward stabilizing the **Pi Roam (macOS)** experience and refining cross-platform compatibility, particularly for Windows power users. Community efforts are currently concentrated on fixing plugin management issues and improving agent context handling to ensure more reliable automation flows.

## 2. Releases
*   *No new releases in the last 24 hours.*

## 3. Hot Issues
1.  **[#7547] Windows Support:** High community engagement (108 comments) regarding the fragmentation of Pi’s Windows experience. Developers are debating how to standardize the installation and execution paths.
2.  **[#10956] Cache Warming Failure:** A critical issue where `cacheWarming: "idle"` stops silently when extensions intervene; users are reporting degraded performance in long-lived sessions.
3.  **[#11071] Provider Error Metadata:** A request for a unified contract for HTTP/provider failures, aimed at improving retriability for mobile clients like Cherry Studio.
4.  **[#9129] Orphaned Processes on Windows:** A bug causing bash timeouts to leave processes running, impacting resource management on Windows systems.
5.  **[#11297] Compaction List Growth:** Memory and performance concern where file lists (`read-files`, `modified-files`) grow boundlessly across compaction cycles.
6.  **[#13445] Pi Roam: Open at Address:** High interest (8 👍) in allowing Pi Roam to connect to self-hosted instances via HTTPS addresses, a key step for multi-device workflows.
7.  **[#10844] streamProxy Error Handling:** Reports that `streamProxy` mislabels "done" messages as "errors" if a network reset occurs after the terminal frame.
8.  **[#13504] Pi Roam: npm Availability:** A bug in the macOS build where the bundled runtime lacks `npm`, preventing plugin installations.
9.  **[#13727] Full-content Search:** A request to expand `/tree` search to inspect the full body of messages rather than truncating at 200 characters.
10. **[#13852] MSYS/UCRT64 Recognition:** A fresh bug report advocating for native recognition of the UCRT64 environment as a valid POSIX environment on Windows.

## 4. Key PR Progress
1.  **[#13850] Coding Rail Extension Point:** Introduces `CodingRailRowExtensions`, allowing plugins to inject UI elements into the Coding app’s sidebar rail.
2.  **[#13814] Extension Prompt Context:** Allows extension commands to identify their invocation source, essential for differentiating between manual TUI usage and automated API injections.
3.  **[#13847] Roam: Terminal Launch:** Added capability for plugins to trigger a native terminal at a specific session/folder (merged).
4.  **[#13846] Roam: Secret-based Auth:** Added support for seeding owner passwords via Kubernetes secrets (merged).
5.  **[#13842] Message Dispatch Reporting:** Enhanced `send` feedback to distinguish between starting a new session, steering a run, or queuing (merged).
6.  **[#13837] Roam: Privacy/Agent Access:** Fixed a regression where removing agent access in private sessions prevented re-adding it (merged).
7.  **[#13836] RPC Reload/Discovery:** Added an RPC `reload` command and capability discovery for headless integration (merged).
8.  **[#13832] Agent Proxy Fix:** Improved `streamProxy` to accept inconsistent SSE data formatting (e.g., `data:{}` vs `data: {}`) (merged).
9.  **[#13831] Session Isolation:** Fixed a bug where buffered prompts leaked into unintended sessions after a `/new` command (merged).
10. **[#13816] MCP UTF-8 Handling:** Fixed character splitting issues in the MCP stderr reader to improve stability with non-ASCII output (merged).

## 5. Feature Request Trends
*   **Decoupled Management:** Increasing demand for "Pi Roam" to act as a more robust, self-hosted management layer for agents, specifically targeting multi-device synchronization and secure secret management.
*   **Headless Integration:** Strong push to make Pi accessible via standard RPC patterns, allowing it to function reliably as a backend for third-party editors or CLI tools.
*   **Semantic Search:** Users are increasingly dissatisfied with truncated search results, asking for full-text search capabilities across message histories.

## 6. Developer Pain Points
*   **Windows "Environment Tax":** Developers on Windows are struggling with pathing, process management, and shell environment compatibility (MSYS2 vs. standard shells).
*   **Silent Failures:** Multiple reports (e.g., #10956, #10844) highlight that when Pi encounters an internal state error, it often fails silently rather than surfacing a clear diagnostic, leading to wasted debugging time.
*   **Bundled Runtime Limitations:** The convenience of a bundled macOS app is currently offset by missing toolchains (npm) and memory leaks within the bundled Node runtime.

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