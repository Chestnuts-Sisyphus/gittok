# AI CLI Tools Community Digest 2026-12-21

> Generated: 2026-12-20 22:57 UTC | Tools covered: 9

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

## Today's Highlights

The community focus has centered on resolving false-positive cybersecurity safety flags (`[cyber]`) in Opus 5.5 and Fable 5.1 that halt authorized embedded and network management tasks. Significant attention was also directed toward desktop automation glitches—including unattended routine permission stalls, credential collisions between Claude Desktop and the CLI on macOS, and subagents ignoring configured lightweight models (`haiku`/`sonnet`) to run on Opus.

---

## Hot Issues

* **[#86153](https://github.com/anthropics/claude-code/issues/86153): Model consistently misusing heredoc syntax**  
  Developers report persistent syntax errors where Claude Code generates malformed bash heredocs across multi-line file writes, breaking script generation workflows.

* **[#102806](https://github.com/anthropics/claude-code/issues/102806): Desktop local MCP servers fail to retry connection**  
  When a local MCP server crashes or fails on startup, the desktop host does not attempt re-initialization, breaking remote control capabilities until a full restart.

* **[#101851](https://github.com/anthropics/claude-code/issues/101851): Scheduled Desktop routines block on permission prompts**  
  Scheduled background runs stall waiting for interactive authorization on tool execution, undermining the purpose of unattended routine automation.

* **[#101990](https://github.com/anthropics/claude-code/issues/101990): Claude Desktop overwrites CLI macOS keychain credentials**  
  The Desktop application's bundled Claude Code binary writes to the shared `Claude Code-credentials` keychain item on wake/launch, repeatedly logging CLI users out.

* **[#100082](https://github.com/anthropics/claude-code/issues/100082): Subagent frontmatter `model` config ignored**  
  Subagents defined with `model: haiku` or `model: sonnet` defaulted back to the parent session's Opus model, resulting in unexpected token usage across large multi-agent runs.

* **[#101416](https://github.com/anthropics/claude-code/issues/101416) & [#98875](https://github.com/anthropics/claude-code/issues/98875): Safety filter false positives (`[cyber]`) halting authorized sessions**  
  Legitimate local dev workflows—such as ADB Android debugging, drone OSD log parsing, and RADIUS network config—trigger the `[cyber]` classifier, initiating silent fallbacks to legacy models or halting sessions entirely.

* **[#101887](https://github.com/anthropics/claude-code/issues/101887): Worktree isolation harness rejecting valid Bash execution**  
  Spawning subagents with `isolation: "worktree"` causes the analyzer to refuse all bash calls on arrival, rendering worktree-isolated seats unusable.

* **[#99267](https://github.com/anthropics/claude-code/issues/99267): Workflow concurrency capping agent counts instead of command weight**  
  The engine caps concurrent subagent processes strictly by count rather than measuring local system resource load, causing heavy CPU bottlenecks when running resource-intensive subagents.

* **[#100090](https://github.com/anthropics/claude-code/issues/100090): Live token counter replaced with simple timer in Desktop UI**  
  Users expressed frustration after a UI change replaced real-time response token counters with an elapsed timer, reducing visibility into ongoing context consumption.

* **[#100162](https://github.com/anthropics/claude-code/issues/100162): AltGr keybinding regression on Windows German layouts**  
  Native Windows users report an inability to type essential code characters (`[`, `]`, `~`) via AltGr modifier combinations in the TUI input area.

---

## Key PR Progress

* **[#95698](https://github.com/anthropics/claude-code/pull/95698): Fix plugin hook execution path quoting**  
  Ensures bundled plugins (including `ralph-wiggum` and `output-style`) invoke `.sh` hooks directly through `bash` with quoted paths, preventing execution failures when plugin root paths contain spaces.

---

## Feature Request Trends

* **Silent Prompt Interception Hooks ([#99417](https://github.com/anthropics/claude-code/issues/99417)):** Allowing `prompt.submit` hooks to consume or discard input programmatically without triggering user-facing "Prompt dropped" UI warnings.
* **Resource-Aware Concurrency Controls ([#99267](https://github.com/anthropics/claude-code/issues/99267)):** Enhancing subagent scheduling algorithms to balance execution by process CPU/memory weight rather than raw instance count.
* **Granular Input Keybindings ([#99095](https://github.com/anthropics/claude-code/issues/99095)):** Adding configurable multiline keybindings (e.g., standardizing `Return` vs `Cmd+Return` behavior across Desktop and TUI interfaces).

---

## Developer Pain Points

* **Over-Aggressive Safety Fallbacks:** False-positive triggers on benign systems development tasks (ADB, local network telemetry, binary log analysis) repeatedly force unwanted model demotions or session halts.
* **Credential & Environment Collisions:** Shared keychain instances between the macOS CLI and Desktop app cause recurring auth logouts for multi-tool developer setups.
* **Unattended Automation Failures:** Automated workflows and scheduled routines frequently stall due to modal confirmation prompts or silent subagent permission failures.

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

# GitHub Copilot CLI Community Digest — 2026-12-21

## 1. Today's Highlights
The GitHub Copilot CLI community is currently focused on diagnosing stability regressions introduced in recent releases—specifically v1.0.128—affecting agent plugin skill frontmatter and background execution threads. Developers are also highlighting critical bottlenecks around autonomous engineering limits, including permission prompt fatigue, sub-agent tool starvation, and session resumption cache behavior.

## 2. Releases
*No new releases in the last 24 hours.*

## 3. Hot Issues
1. **[#5774 - Regression in 1.0.128: Plugin skills fail to load when SKILL.md frontmatter uses VS Code-documented fields](https://github.com/github/copilot-cli/issues/5774)**
   - *Why it matters:* Strict validation rules introduced in v1.0.128 break previously working plugin skills that use standard VS Code-documented frontmatter fields like `user-invocable`.
   - *Community reaction:* Highly active (9 thumbs up, 5 comments), blocking developers relying on agent plugins.
2. **[#4838 - `skill` tool intermittently fails in headless `-p` mode: "No model-invocable skills available"](https://github.com/github/copilot-cli/issues/4838)**
   - *Why it matters:* Headless execution pipelines fail intermittently even when skills are correctly injected into system prompts, breaking automation scripts.
   - *Community reaction:* Frustrating reliability issue for CI/CD and non-interactive workflows.
3. **[#3358 - `/remote` toggle stops working in long-running sessions; off/on cycle does not recover](https://github.com/github/copilot-cli/issues/3358)**
   - *Why it matters:* Breaks mobile/remote monitoring capabilities mid-session, forcing users to abandon long-running engineering contexts.
   - *Community reaction:* Gaining traction (6 thumbs up) due to its disruptive impact on remote workflows.
4. **[#5820 - BYOK thinking-only model: turn started by finished background shell sent with thinking disabled (400)](https://github.com/github/copilot-cli/issues/5820)**
   - *Why it matters:* Integrations with "thinking-only" BYOK models (e.g., Kimi K3.1 Pro) crash with 400 errors when background shell turns automatically strip out required thinking parameters.
   - *Community reaction:* Emerging critical bug for users leveraging custom reasoning models.
5. **[#5818 - Repeated permission interruptions and unsupported subagent model block autonomous engineering](https://github.com/github/copilot-cli/issues/5818)**
   - *Why it matters:* Autonomous engineering ("Autopilot" modes) is heavily throttled by redundant permission checks on individual source edits and subagent limitations.
   - *Community reaction:* Core pain point for developers trying to scale automated coding tasks.
6. **[#5822 - Background sub-agents sometimes get no tools (`availableToolCount: 0`) and answer from prompt alone](https://github.com/github/copilot-cli/issues/5822)**
   - *Why it matters:* Background tasks execute blindly without access to declared custom agent tools, degrading sub-agent utility.
   - *Community reaction:* Newly reported anomaly impacting multi-agent task delegation.
7. **[#5656 - `host.publishSession` fails with metadata conflicts when workspace.yaml cwd diverges from AHP catalog](https://github.com/github/copilot-cli/issues/5656)**
   - *Why it matters:* Remote AHP session publication breaks on Windows environments when working directory hierarchies are misaligned.
   - *Community reaction:* Impacts cross-platform developers using remote features on Windows.
8. **[#5823 - Completion notification from fast async background shell delayed until concurrent async shell finishes](https://github.com/github/copilot-cli/issues/5823)**
   - *Why it matters:* Event loop or notification queueing flaws prevent the session from waking up when quick background tasks finish ahead of longer ones.
   - *Community reaction:* Highlights timing bugs in parallel asynchronous command execution.
9. **[#5817 - Resuming a Copilot CLI session in a new process appears to rewrite conversation into prompt cache](https://github.com/github/copilot-cli/issues/5817)**
   - *Why it matters:* Inefficient prompt caching during session resumption inflates token usage and degrades latency when reloading contexts via `--session-id`.
   - *Community reaction:* Critical concern for optimization and token economics in long-term tasks.
10. **[#5821 - The model returned no content because the response was blocked by content filtering](https://github.com/github/copilot-cli/issues/5821)**
    - *Why it matters:* Consumes significant token quotas (~700 tokens) on blocked requests without yielding recoverable assistant output or alternative pathways.
    - *Community reaction:* Frustration over wasted resource limits due to rigid safety filters.

## 4. Key PR Progress
*No pull requests were updated or merged in the last 24 hours.* (Note: Recent activity focuses primarily on triaging incoming bug reports and edge cases for background workers and plugins).

## 5. Feature Request Trends
* **Autonomous Reliability:** Developers want friction-free "Autopilot" modes with fewer redundant permission prompts and more robust sub-agent tool allocation.
* **BYOK & Reasoning Model Support:** Strong demand for graceful handling of models with enforced reasoning/thinking constraints (e.g., preventing automatic disablers).
* **Headless & Non-Interactive Robustness:** Better predictability and skill resolution when running via `-p` mode or automated scripts.
* **Advanced Session Management:** Improved prompt cache reuse across process restarts and more resilient remote toggle controls.

## 6. Developer Pain Points
* **Strict Validation Breakages:** Upgrades (like v1.0.128) introducing rigid schema checks that inadvertently reject officially documented plugin metadata (`SKILL.md`).
* **Background Task Synchronization:** Race conditions, delayed wakeup signals, and tool starvation in asynchronous background sub-agents and shells.
* **Permission Fatigue:** Excessive interruptions during automated workflows, hindering true hands-off coding loops on Windows/PowerShell environments.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-21

## 1. Today's Highlights
OpenCode v2.6.6 introduces experimental GUI plugin support for Web and remote Desktop servers, allowing isolated plugin loading while preserving host configurations. Meanwhile, core maintainers are focusing on critical performance upgrades, including a Rune workspace pin bump that reduces large document first-paint times by nearly 75ms (-27.7 MiB rest heap), alongside essential stability fixes for MCP authentication and Unix PTY daemon transports.

---

## 2. Releases
### **v2.6.6**
* **GUI plugins on Web and remote servers**: Experimental GUI plugins are now fully operational on OpenCode Web and remote Desktop servers. Plugins run isolated per server, ensuring host server configurations remain untouched. ([#73679](https://github.com/anomalyco/opencode/pull/73679), [#73713](https://github.com/anomalyco/opencode/pull/73713))

---

## 3. Hot Issues
1. **[#53382 - Resizable session content width in Desktop/Web](https://github.com/anomalyco/opencode/issues/53382)**
   * **Why it matters:** Users want full control over content width for wide monitors, building on multiple past implementation attempts.
   * **Reaction:** 22 comments, 10 👍. High demand for custom layout control.
2. **[#44007 - TUI --auto stalls background tabs at permission requests](https://github.com/anomalyco/opencode/issues/44007)**
   * **Why it matters:** The `--auto` flag fails to auto-approve background session requests, halting unattended multi-tab executions until focused manually.
   * **Reaction:** 16 comments, 11 👍. Significantly impacts headless/automated CLI workflows.
3. **[#63920 - Idle sessions gain time_updated after restart and jump to top](https://github.com/anomalyco/opencode/issues/63920)**
   * **Why it matters:** Background service restarts artificially bump old idle sessions to the top of the session list due to modified timestamps.
   * **Reaction:** 15 comments, 1 👍. Frustrates sidebar organization.
4. **[#72109 - Desktop permission prompt hides "Allow once" behind dropdown](https://github.com/anomalyco/opencode/issues/72109)**
   * **Why it matters:** UI UX design choices steer users toward permanent "Always allow" permissions by burying safe one-time options in menus.
   * **Reaction:** 14 comments, 16 👍. Generates strong UX pushback regarding security practices.
5. **[#56032 - Add option to disable session auto-resume on service start](https://github.com/anomalyco/opencode/issues/56032)**
   * **Why it matters:** Background services automatically resume suspended sessions upon restarts, accidentally consuming tokens on unclean stops.
   * **Reaction:** 13 comments, 13 👍. Important cost-control and predictability concern.
6. **[#64869 - Core: edit tool hangs indefinitely on background service](https://github.com/anomalyco/opencode/issues/64869)**
   * **Why it matters:** Long-running background services occasionally cause the `edit` tool to hang indefinitely on isolated paths while `write` works fine.
   * **Reaction:** 12 comments, 0 👍. Blocks core file-editing reliability in daemon mode.
7. **[#72135 - Distinguish active turn from background shell in Recent sidebar](https://github.com/anomalyco/opencode/issues/72135)**
   * **Why it matters:** Users cannot easily tell whether an agent is actively computing a task or simply waiting on a background shell process.
   * **Reaction:** 4 comments, 1 👍. Important visibility gap for multi-step agent flows.
8. **[#69658 - MCP: Local server arguments mangled with embedded quotes on Windows](https://github.com/anomalyco/opencode/issues/69658)**
   * **Why it matters:** Regression in v2.5.1 breaks local MCP servers resolving via `.bat` scripts on Windows environments due to quote parsing issues.
   * **Reaction:** 3 comments, 0 👍. Breaks third-party tool integrations for Windows developers.
9. **[#74149 - opencode-pty: Unix response waits indefinitely for client close](https://github.com/anomalyco/opencode/issues/74149)**
   * **Why it matters:** Unlike Windows (which times out after 2s), Unix transports can hang forever waiting for disconnected clients.
   * **Reaction:** 3 comments, 0 👍. Risk of resource leaks in daemon PTY handling.
10. **[#73980 - OpenAI ChatGPT authorization returns 403 in Desktop 2.6.6 (macOS)](https://github.com/anomalyco/opencode/issues/73980)**
    * **Why it matters:** Sudden authentication failures block users from utilizing their ChatGPT accounts within the macOS desktop app.
    * **Reaction:** 2 comments, 1 👍. Critical blocker for primary model provider connectivity.

---

## 4. Key PR Progress
1. **[#74160 - Make agent, effort, and speed picker drawers scroll](https://github.com/anomalyco/opencode/pull/74160)** — Fixes navigation on narrow viewports and iPhone standalone web apps.
2. **[#73635 - Clarify MCP and artifact publishing permissions](https://github.com/anomalyco/opencode/pull/73635)** — Streamlines tool identification and argument clarity in Rune permission prompts.
3. **[#74153 - Add sign-out and re-authentication controls for MCP](https://github.com/anomalyco/opencode/pull/74153)** — Introduces dedicated `⋯` menus for OAuth-managed MCP servers across desktop, web, and TUI.
4. **[#74158 - Bump rune workspace pin for performance](https://github.com/anomalyco/opencode/pull/74158)** — Updates Rune workspace pin, cutting first frame render times by 16.6% and reducing rest heap usage by 27.7 MiB.
5. **[#74119 - Scroll file tree to paths opened from chat](https://github.com/anomalyco/opencode/pull/74119)** — Ensures that clicking file links in chat automatically focuses and scrolls the file tree to the correct path.
6. **[#74157 - Bound Unix wait for client close on PTY finish](https://github.com/anomalyco/opencode/pull/74157)** — Fixes issue #74149 by introducing appropriate timeout boundaries for Unix PTY transport drops.
7. **[#74135 - Remove the env_secrets experiment](https://github.com/anomalyco/opencode/pull/74135)** — Cleans up experimental codebase by deprecating and removing `env_secrets`.
8. **[#74155 - Consolidate timeline wasm split hosts into TimelineExtrasFeature](https://github.com/anomalyco/opencode/pull/74155)** — Refactors WebAssembly split loaders in the web timeline interface for better maintainability.
9. **[#60907 - Show the reason a permission is requested in TUI](https://github.com/anomalyco/opencode/pull/60907)** — Exposes plugin-provided evaluation metadata messages within TUI permission prompts.
10. **[#74152 - Address Wave 34 desktop restore-wake and notification follow-ups](https://github.com/anomalyco/opencode/pull/74152)** — Polishing PR addressing non-blocking review items across recent desktop interface updates.

---

## 5. Feature Request Trends
* **Custom Session Layouts & Organization:** Growing demand for resizable session widths, persistent sidebar groups that stay visible when empty, and automated repository-to-session associations.
* **Granular Automation & Execution Controls:** Users want finer control over background tasks, including options to disable automatic session resumption upon background service boots, better distinction of active agent turns versus background shells, and global overrides for permission evaluation chains (e.g., making plugin `deny` rules immutable).

---

## 6. Developer Pain Points
* **Windows & Cross-Platform Quirks:** Windows users continue to experience unique edge cases, ranging from D3D12 WARP renderer crashes (`0xC0000005`) to broken `.bat`-based MCP server argument parsing and missing Ollama model auto-discovery.
* **Background Daemon Reliability:** Developers running persistent background services face silent token drains from automatic session resumption after crashes, unexpected session list jumping on restart, and unresponsive Unix PTY transports under heavy local process loads.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi Community Digest: 2026-12-21

### Today's Highlights
Development efforts remain focused on stabilizing core agent operations, specifically addressing memory compaction overhead and persistent data integrity during tool execution. The ecosystem is also undergoing a significant branding shift, with `p4` components being rebranded to `pi` and files migrating to XDG-compliant directory structures.

### Releases
*None*

### Hot Issues
1. **[#7553](https://github.com/earendil-works/pi/issues/7553)**: Users are requesting granular control over "thinking" levels for compaction, as current reasoning-model compaction consumes excessive tokens.
2. **[#12242](https://github.com/earendil-works/pi/issues/12242)**: A critical bug where compaction summaries grow exponentially (up to 164k chars), leading to significant performance degradation.
3. **[#13421](https://github.com/earendil-works/pi/issues/13421)**: Request-size overflow recovery is failing in image-heavy sessions, causing session "bricking" on providers with strict limits.
4. **[#13406](https://github.com/earendil-works/pi/issues/13406)**: A state management bug in `pi-durable` where tool arguments disappear from progress snapshots, leading to UI/execution inconsistencies.
5. **[#13404](https://github.com/earendil-works/pi/issues/13404)**: Developers want better visibility into Code Mode store capacity (`store.remaining()`) to proactively avoid disk-full failures.
6. **[#13419](https://github.com/earendil-works/pi/issues/13419)**: An issue where MCP "connecting" metadata causes prompt-cache invalidation, hurting efficiency on Anthropic models.
7. **[#13416](https://github.com/earendil-works/pi/issues/13416)**: Silent resolution errors in `codemode` when tools return `isError: true`, causing nested errors to be swallowed.
8. **[#13408](https://github.com/earendil-works/pi/issues/13408)**: Disk space exhaustion (`ENOSPC`) can tear session files, leading to the loss of all built-in tools during recovery.
9. **[#13413](https://github.com/earendil-works/pi/issues/13413)**: MCP connection metadata is inadvertently breaking prompt-cache prefixes, causing unnecessary overhead for users with async startup servers.
10. **[#13411](https://github.com/earendil-works/pi/issues/13411)**: A latency regression on WSL where clipboard probes cause a 1+ second UI freeze when pasting plain text.

### Key PR Progress
1. **[#12925](https://github.com/earendil-works/pi/pull/12925)**: Completes the major transition of `p4` naming conventions to `pi` core namespaces.
2. **[#12895](https://github.com/earendil-works/pi/pull/12895)**: Moves configuration and plugin files to XDG-standard directories for better system hygiene.
3. **[#13405](https://github.com/earendil-works/pi/pull/13405)**: Fixes a critical `durable` bug that caused tool argument loss during rapid sequential writes.
4. **[#13314](https://github.com/earendil-works/pi/pull/13314)**: Refines the onboarding experience into a streamlined, single-walkthrough tour.
5. **[#13422](https://github.com/earendil-works/pi/pull/13422)**: Adds `libatomic` bundling for Linux x64/ARM64 installs to solve dependency failures on fresh server images.
6. **[#13378](https://github.com/earendil-works/pi/pull/13378)**: UI fix for `pi-roam` to prevent request cards from jumping/collapsing during read-backs.
7. **[#13391](https://github.com/earendil-works/pi/pull/13391)**: Resolves CSS collision issues where overlay scrollbars obscured UI controls.
8. **[#13412](https://github.com/earendil-works/pi/pull/13412)**: Fixes UI animation synchronization for dashed-line connections after skipping the app intro.
9. **[#13352](https://github.com/earendil-works/pi/pull/13352)**: Prevents premature input registration during the initialization phase of `pi-roam`.
10. **[#13402](https://github.com/earendil-works/pi/pull/13402)**: Improves output transparency by adding completion signals for long-running `read` and `bash` commands.

### Feature Request Trends
*   **Transparency & Control:** Significant demand for more visibility into system state (store capacity, completion status of tools) and better manual control over agent behaviors (thinking levels, transcript history).
*   **Resource Efficiency:** Requests to optimize token usage (compaction tuning) and improve cache retention logic for different providers (Moonshot, OpenAI-compatible).
*   **UX Robustness:** A drive for more graceful failures in edge cases like request-size overflows, disk space exhaustion, and slow network/MCP initializations.

### Developer Pain Points
*   **Prompt Cache Fragility:** Metadata updates (MCP connection notes) are frequently invalidating prompt caches, causing unnecessary cost and latency.
*   **State Persistence Bugs:** Race conditions during high-frequency writes or session compaction are resulting in corrupted session states and lost tool definitions.
*   **Platform-Specific Latency:** Environment-specific regressions (WSL clipboard probing) and dependency issues (missing system libraries) are hindering smooth deployments.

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