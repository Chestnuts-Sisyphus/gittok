# AI CLI Tools Community Digest 2026-11-29

> Generated: 2026-11-29 00:56 UTC | Tools covered: 9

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

Here is the Claude Code community digest for **November 29, 2026**.

---

### 1. Today's Highlights

Community discussion today centered heavily on repository maintenance practices following revelations that over 6,000 reproducible issues were auto-closed by stale bots, prompting swift core team intervention. On the engineering side, severe Windows platform resource leaks (up to 6 GB/day non-paged pool consumption) and Opus 5.5 prompt scope creep are under active scrutiny. High-demand feature requests focused on multi-developer team memory sharing and granular TUI controls for code generation.

---

### 2. Releases
*No releases were published in the last 24 hours.*

---

### 3. Hot Issues

1. **[#87647](https://github.com/anthropics/claude-code/issues/87647): Over 6k issues labeled with "has repro" auto-closed since March 2026**
   * **Why it matters:** Community members discovered that automated bot sweeps aggressively closed verified issues. With 157+ upvotes, this triggered immediate work from maintainers to overhaul stale issue workflows.
2. **[#38536](https://github.com/anthropics/claude-code/issues/38536): Feature Request: Shared Team Memory for Claude Code**
   * **Why it matters:** Proposes a shared repository/team-level memory layer so architectural context, code reviews, and handoffs persist across developer accounts.
3. **[#94478](https://github.com/anthropics/claude-code/issues/94478): Desktop app spawns ~17 git processes per second continuously on Windows**
   * **Why it matters:** Rapid process spawning (`git.exe` + `conhost.exe`) creates severe kernel pool leaks (~6 GB/day), degrading host OS performance.
4. **[#97117](https://github.com/anthropics/claude-code/issues/97117): Opus 5.5: Severe scope creep and task focus regression vs. Opus 4.6**
   * **Why it matters:** Long-running project developers report significant context drift and unrequested codebase refactoring when upgrading sessions to Opus 5.5.
5. **[#102264](https://github.com/anthropics/claude-code/issues/102264): Bring back usage stats panel on Desktop new session screen**
   * **Why it matters:** A heavily upvoted (108 👍) regression report demanding the restoration of real-time usage and token cost panels recently removed from the desktop GUI.
6. **[#95157](https://github.com/anthropics/claude-code/issues/95157): Account-synced plugins cannot be removed on Windows**
   * **Why it matters:** Desktop and cloud-synced plugins continuously reappear post-deletion while remaining invisible to the CLI, causing state sync locks.
7. **[#108975](https://github.com/anthropics/claude-code/issues/108975): Messages sent from iOS app mid-turn do not reach Claude until turn ends**
   * **Why it matters:** Disrupts real-time steerability when interacting with active desktop CLI/desktop sessions via mobile remote control.
8. **[#94198](https://github.com/anthropics/claude-code/issues/94198): CoworkVMService non-paged pool memory leak (`NtFC/ntfs.sys`)**
   * **Why it matters:** Another critical Windows filesystem driver memory leak tied to desktop virtualization services that survives soft system shutdowns.
9. **[#112264](https://github.com/anthropics/claude-code/issues/112264): Code Mode re-mints event nonces with per-process key on session resume**
   * **Why it matters:** Invalidates the prompt cache from the first tool result upon every session resume, drastically increasing token usage and API costs on long sessions.
10. **[#112913](https://github.com/anthropics/claude-code/issues/112913): Feature: Edit proposed content in Write/Edit permission prompt (TUI)**
    * **Why it matters:** Asks for interactive file modification approval where developers can edit Claude’s proposed diff directly in the terminal prior to disk execution.

---

### 4. Key PR Progress

1. **[#112436](https://github.com/anthropics/claude-code/pull/112436): Exclude reproducible and high-impact issues from stale bot**
   * **Details:** Core fix by maintainers preventing automated scripts from closing issues tagged with `has repro`, `reproduced`, `data-loss`, or `high-priority`.
2. **[#112684](https://github.com/anthropics/claude-code/pull/112684): Add notice comments when stale labels are applied**
   * **Details:** Updates the stale sweep script to post transparent notification comments and cap automated label changes to 100 items per execution.
3. **[#86626](https://github.com/anthropics/claude-code/pull/86626): Add native shell completions for Bash, Zsh, and Fish**
   * **Details:** Adds maintained, CLI-synced shell tab-completion scripts under `completions/` including out-of-the-box support for default macOS Bash 3.2.
4. **[#82358](https://github.com/anthropics/claude-code/pull/82358): MCP Guard plugin: Security hardening for MCP configurations**
   * **Details:** Introduces sanitized output handling to prevent confidential Bearer tokens and API keys from leaking into stdout/session transcripts during `claude mcp get`.
5. **[#94847](https://github.com/anthropics/claude-code/pull/94847): Diff pane auto-open logic optimization**
   * **Details:** Prevents empty diff panes from popping open on writes that target untracked, git-ignored, or external worktree paths.
6. **[#83738](https://github.com/anthropics/claude-code/pull/83738): Fix `%h` path expansion bug on Linux symlinks**
   * **Details:** Resolves an issue where `claude install` generated broken symlinks containing raw unexpanded `%h` home directory placeholders.
7. **[#89404](https://github.com/anthropics/claude-code/pull/89404): Prevent `validate-agent.sh` from aborting on initial warning**
   * **Details:** Fixes shell script execution errors caused by arithmetic expansion side effects (`((var++))` returning exit code 1) under `set -e`.
8. **[#95698](https://github.com/anthropics/claude-code/pull/95698): Quote plugin paths and invoke hooks explicitly via Bash**
   * **Details:** Fixes plugin hook execution failures on spaces in file paths by wrapping paths in quotes and explicitly invoking `bash`.
9. **[#87077](https://github.com/anthropics/claude-code/pull/87077): Fix invalid YAML frontmatter in PR review toolkit agents**
   * **Details:** Quotes dialogue strings in agent markdown definitions to prevent YAML parsers from interpreting inline colons as nested mappings.
10. **[#80508](https://github.com/anthropics/claude-code/pull/80508): Paginate API calls in auto-close-duplicates script**
    * **Details:** Replaces default single-page (30 items) queries for comments and reactions in automated triage scripts with full pagination handling.

---

### 5. Feature Request Trends

* **Shared & Team Context:** Strong demand for persistence features that transcend individual user machines, such as centralized team memory ([#38536](https://github.com/anthropics/claude-code/issues/38536)) and cloud-synced project settings.
* **Granular Session Control:** Developers want better session state isolation and management, including inline diff editing before code application ([#112913](https://github.com/anthropics/claude-code/issues/112913)), active process status inside `/resume` selectors ([#112876](https://github.com/anthropics/claude-code/issues/112876)), and decoupled path-to-session indexing ([#112914](https://github.com/anthropics/claude-code/issues/112914)).
* **Developer Experience & UI Transparency:** Requests to restore removed operational metrics—such as real-time token/cost dashboards ([#102264](https://github.com/anthropics/claude-code/issues/102264))—and bring sub-agent workspace management features from Desktop to terminal TUIs ([#112254](https://github.com/anthropics/claude-code/issues/112254)).

---

### 6. Developer Pain Points

* **Over-Aggressive Automated Issue Cleanup:** Community frustration peaked over automated bot routines closing thousands of valid bug reports with active repro steps, driving open-source governance changes.
* **Windows Desktop Host Degradation:** Multi-layered Windows issues—spawning continuous background `git.exe` processes

</details>

<details>
<summary><strong>OpenAI Codex</strong> — <a href="https://github.com/openai/codex">openai/codex</a></summary>

Here is the community digest for **openai/codex** on November 29, 2026.

---

### 1. Today's Highlights
* **Policy & Rate Limit Backlash:** High-volume community concern surrounding the upcoming December 2026 policy change that unifies ChatGPT and Codex usage limits into a single shared token pool.
* **Desktop Client Regressions:** Recent desktop updates (v26.1117.x) across macOS and Windows broke key UI controls, including local vs. cloud run selectors, reasoning effort settings, and local skills integration.
* **Sandbox Hardening:** Merge activity focused on sandbox security patches addressing symlink alias bypasses on Linux and token handle leaks on Windows.

---

### 2. Releases
* *No new releases in the last 24 hours.*

---

### 3. Hot Issues

1. **[#58530](https://github.com/openai/codex/issues/58530) & [#62938](https://github.com/openai/codex/issues/62938): December 2026 Shared Usage Limits**
   * **Why it matters:** OpenAI plans to merge ChatGPT and Codex execution quotas into a single token allowance starting December 2026. Subscribers fear this will drastically reduce developer productivity and increase costs.
   * **Community Reaction:** Massive pushback with nearly 100 net upvotes across both issues, with users demanding clear usage metrics and separate quotas for developer tools.

2. **[#28058](https://github.com/openai/codex/issues/28058): Encrypted MultiAgentV2 Payload Audit Trail Regression**
   * **Why it matters:** Merging encrypted payload support (`#26210`) broke the plain-text audit trail for subagent tasks, hindering debugging and multi-agent tracing in the CLI.

3. **[#61348](https://github.com/openai/codex/issues/61348): Request for Continuous Engineering Workspaces**
   * **Why it matters:** Developers are requesting continuous workspace models over single-use, disposable chat sessions to support long-running, multi-day engineering tasks across ChatGPT, Work, and Codex.

4. **[#62943](https://github.com/openai/codex/issues/62943) & [#63093](https://github.com/openai/codex/issues/63093): Desktop UI Regressions in Nov 21 Update**
   * **Why it matters:** Desktop updates on Windows and macOS removed essential controls, including local vs. cloud execution selectors, permission toggles, and "Max reasoning effort" dropdowns.

5. **[#62967](https://github.com/openai/codex/issues/62967): macOS Work Ignoring Network Access Settings**
   * **Why it matters:** The macOS desktop app forces `CODEX_SANDBOX_NETWORK_DISABLED=1` inside local execution sessions even when users explicitly enable network access in the settings UI.

6. **[#35300](https://github.com/openai/codex/issues/35300) & [#21796](https://github.com/openai/codex/issues/21796): Missing Prompt Caching Controls in CLI & App-Server**
   * **Why it matters:** Codex lacks support for emitting explicit `prompt_cache_breakpoint` markers and stable `prompt_cache_key` parameters on `gpt-5.6-sol`, leading to low prompt-cache reuse rates across orchestration runs.

7. **[#55812](https://github.com/openai/codex/issues/55812) & [#63009](https://github.com/openai/codex/issues/63009): Windows Sandbox Kernel Memory Leaks**
   * **Why it matters:** Long-running Codex processes on Windows leak system resources (Kernel Nonpaged Pool tag `NtFc` and ~3 GB of secondary logon paged pool tokens), forcing frequent system restarts.

8. **[#54490](https://github.com/openai/codex/issues/54490): Extension v1.26 Forces Sidepanel & Breaks Local Control**
   * **Why it matters:** The Chrome/Edge browser extension update auto-loads an embedded web panel (`chatgpt.com`), breaking direct local browser automation and throwing CSP errors in Edge.

9. **[#61773](https://github.com/openai/codex/issues/61773): Thread Wake-Up API for Desktop Subagents**
   * **Why it matters:** External multi-agent orchestrators (e.g., Synloq) cannot programmatically wake up or send inter-agent messages to bound Codex Desktop threads without an authenticated local API.

10. **[#62700](https://github.com/openai/codex/issues/62700) [CLOSED]: Local Skills Missing from Slash Menu**
    * **Why it matters:** A macOS app update (26.1117.31558) caused enabled local skills to disappear from the user input `/` command menu.

---

### 4. Key PR Progress

1. **[#64425](https://github.com/openai/codex/pull/64425) [CLOSED]: Local MCP Guardian Elicitation Fixtures**
   * **What changed:** Ensures Python Model Context Protocol (MCP) fixtures retain access to local environments when test suites run in remote execution environments.

2. **[#64422](https://github.com/openai/codex/pull/64422) [CLOSED]: Bubblewrap Path Validation**
   * **What changed:** Enforces evaluation of candidate Bubblewrap sandbox paths against configured filesystem policies before performing binary probes.

3. **[#64416](https://github.com/openai/codex/pull/64416) [CLOSED]: Windows Sandbox Filesystem Grants Fix**
   * **What changed:** Fixed volume expansion logic in Windows restricted tokens to prevent child directory access grants from overriding explicit workspace deny restrictions.

4. **[#64415](https://github.com/openai/codex/pull/64415) [CLOSED]: Linux Symlink Alias Restriction Fix**
   * **What changed:** Fixed bind-mount ordering in Linux sandboxes so parent path mounts through symlinks do not accidentally uncover child read-only or deny mount masks.

5. **[#64411](https://github.com/openai/codex/pull/64411) [CLOSED]: Responsive Layout in Agent Command Center**
   * **What changed:** Updated header string truncation logic so panel headers adapt gracefully when opened in compact UI views.

---

### 5. Feature Request Trends

* **Persistent Session Architectures:** Strong demand to shift from ephemeral/stateless task sessions to stateful, continuous engineering environments with long-term memory across sessions ([#61348](https://github.com/openai/codex/issues/61348)).
* **Granular Prompt Cache Control:** High interest from developers building custom orchestrators to explicitly define cache keys and cache break positions (`prompt_cache_breakpoint`) to optimize latency and token costs ([#35300](https://github.com/openai/codex/issues/35300), [#21796](https://github.com/openai/codex/issues/21796), [#29377](https://github.com/openai/codex/issues/29377)).
* **Headless & Inter-Agent APIs:** Growth in multi-agent workflows driving requests for local RPCs/APIs to trigger, resume, or communicate with specific Codex desktop sub-threads programmatically ([#61773](https://github.com/openai/codex/issues/61773)).

---

### 6. Developer Pain Points

* **Unexpected UI Stripping:** Rapid app updates frequently remove essential developer tools (sandbox selectors, reasoning effort sliders, local skills) without release notes or deprecation warnings.
* **Windows Host Resource Exhaustion:** Sandbox orchestration logic leaks kernel objects and nonpaged memory over standard workdays, creating stability issues on Windows developer workstations.
* **Enforcement Disconnects:** Desktop application UI toggles (such as enabling network access for local runs) are sometimes ignored by the underlying execution engine CLI/app-server layer.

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

# OpenCode Community Digest (2026-11-29)

## 1. Today's Highlights
The OpenCode community is heavily focused on v2 stability, addressing cross-platform environment issues (like TUI terminal handling on Android/Termux and macOS network privacy restrictions), and optimizing resource usage across remote machines and sandboxes. Core contributors are also rolling out foundational infrastructure changes, including an experimental SQLite-backed blob API and massive performance improvements for remote machine drivers and process run pools.

---

## 2. Releases
*No new releases in the last 24 hours.*

---

## 3. Hot Issues
1. **[#59387 [zen] Free tier issues: read this first, then post your report here](https://github.com/anomalyco/opencode/issues/59387)**
   * *Why it matters:* The central triage hub for users experiencing perpetual free tier limits, usage reset bugs, and legacy desktop client errors. 
   * *Community reaction:* Highly active with 419 comments, indicating widespread frustration with free quota tracking.

2. **#66944 [serve: heap grows ~16 MiB per plugin file reload regardless of plugin cleanup timeout](https://github.com/anomalyco/opencode/issues/66944)**
   * *Why it matters:* Highlights a severe memory leak in OpenCode Desktop's plugin architecture during local development reloads.
   * *Community reaction:* 16 comments discussing potential cleanup handler oversights in the v2 plugin lifecycle.

3. **#58080 [macOS Local Network Privacy blocks the background service from LAN hosts; fix by shipping a signed .app bundle](https://github.com/anomalyco/opencode/issues/58080)**
   * *Why it matters:* macOS 15+ security policies prevent the background service from reaching LAN addresses (`EHOSTUNREACH`), breaking local network workflows.
   * *Community reaction:* Gaining traction as developers look for proper binary signing and entitlement fixes.

4. **#56218 [v2: `opencode -m provider/model` no longer accepted on root command (worked in v1)](https://github.com/anomalyco/opencode/issues/56218)**
   * *Why it matters:* A regression in v2 CLI parsing that breaks existing automation scripts and muscle memory by rejecting model flags on the root command.
   * *Community reaction:* Supported by multiple developers seeking command flag parity with v1.

5. **#51497 [perf(v2): every LLM call re-reads and re-decodes the full session history (O(n) per step, O(n^2) per session)](https://github.com/anomalyco/opencode/issues/51497)**
   * *Why it matters:* Exposes an architectural performance bottleneck where SQLite full-table scans cause quadratic slowdowns as long-running sessions progress.
   * *Community reaction:* Recognized as a critical scalability issue for heavy v2 users.

6. **#63156 [WEB: Unable to focus on any modal in Firefox Zen browser](https://github.com/anomalyco/opencode/issues/63156)**
   * *Why it matters:* Breaks UI interaction in alternative browser environments like the Zen browser, causing modals to vanish on hover.
   * *Community reaction:* Highlights niche browser compatibility challenges in the web client.

7. **#67030 [Bug: OpenCode (Rune)'s `New question UI` has a text input for custom responses but doesn't accept typing](https://github.com/anomalyco/opencode/issues/67030)**
   * *Why it matters:* Renders interactive multi-choice prompts unusable when users attempt to supply custom text answers.
   * *Community reaction:* Forces users to temporarily disable the experimental question UI feature.

8. **#67044 [mcp: 401 hides the server's diagnostic body and refresh-loops forever on a dead OAuth session](https://github.com/anomalyco/opencode/issues/67044)**
   * *Why it matters:* Causes infinite authentication retry loops when remote MCP servers return 401s without proper error propagation.
   * *Community reaction:* Points to brittle OAuth token negotiation flows in the remote MCP client.

9. **#67031 [TUI never re-lays out when the process has no controlling terminal (Android/Termux soft keyboard leaves a stale frame)](https://github.com/anomalyco/opencode/issues/67031)**
   * *Why it matters:* Affects mobile and containerized environments (like Termux) where `tty_nr=0` prevents `SIGWINCH` resize signals from updating the TUI layout.
   * *Community reaction:* Prompted rapid follow-up PRs from contributors to fix terminal sizing.

10. **#64225 [desktop: background service ensure loops with "Server process <pid> is still running" and never recovers](https://github.com/anomalyco/opencode/issues/64225)**
    * *Why it matters:* Leaves the desktop app stuck in an unhealthy startup loop when background daemon management encounters stale process IDs.
    * *Community reaction:* Frustrating blocking bug requiring manual process cleanups.

---

## 4. Key PR Progress
1. **[#67016 feat(core): experimental blob API backed by SQLite](https://github.com/anomalyco/opencode/pull/67016)**
   * *What it does:* Replaces loose temporary files with a structured two-table SQLite-backed blob store supporting metadata edits, uploads, and queries.

2. **#67039 [refactor(core): unify Shell run lifecycles and stream remote output into target Environment](https://github.com/anomalyco/opencode/pull/67039)**
   * *What it does:* Consolidates duplicate `Shell` process maps, implements bounded `O(1)` memory streaming for remote command output, and avoids local disk bottlenecks.

3. **#67035 [feat(core): enable ripgrep grep/glob on paired machines and fix cross-OS path formatting](https://github.com/anomalyco/opencode/pull/67035)**
   * *What it does:* Fixes remote machine execution by allowing paired machines to use their native `rg` binary while properly handling Windows/POSIX cross-OS paths.

4. **#67037 [fix(core): make idle background timers demand-driven so workerd Durable Objects can hibernate](https://github.com/anomalyco/opencode/pull/67037)**
   * *What it does:* Replaces continuous `Effect.sleep` polling loops with demand-driven timers, enabling Cloudflare `workerd` instances to properly hibernate and cut idle CPU usage.

5. **#67047 [fix(cli): use the working directory, not PWD, for run and mini](https://github.com/anomalyco/opencode/pull/67047)**
   * *What it does:* Resolves workspace issues by ensuring CLI commands check the actual process working directory instead of an inherited `PWD` variable.

6. **#67033 [fix(tui): re-apply terminal size when the process has no controlling terminal](https://github.com/anomalyco/opencode/pull/67033)**
   * *What it does:* Directly addresses issue #67031, fixing layout rendering on headless or wrapped process environments like Android Termux.

7. **#67038 [fix(core): discover AGENTS.md through Environment.files on workspaces and paired machines](https://github.com/anomalyco/opencode/pull/67038)**
   * *What it does:* Streamlines instruction discovery across remote workspaces without triggering cold sandbox wakeups.

8. **#66867 [fix(core): say why a refused machine is offline](https://github.com/anomalyco/opencode/pull/66867)**
   * *What it does:* Improves error diagnostics when worker-to-server version mismatches occur, preventing ambiguous "pro is offline" messages.

9. **#66704 [fix(app): recover transient history read failures](https://github.com/anomalyco/opencode/pull/67044)**
   * *What it does:* Adds transport retry logic so chat interfaces automatically recover from transient history read errors once servers reconnect.

10. **#67041 [feat(app): add iOS App Store links and QR code dialog](https://github.com/anomalyco/opencode/pull/67041)**
    * *What it does:* Introduces desktop entry points and scannable QR code modals pointing directly to the OpenCode iOS App Store listing.

---

## 5. Feature Request Trends
* **Advanced Sandboxing & Permissions:** Increased demand for granular execution controls, safer permission mode access, and tighter isolation for agent tool execution (e.g., #48411, #59339).
* **TUI & Layout Customization:** Users are asking for more flexible workspace navigation, including automatic session grouping, nested subagent tabs, and options to hide verbose outputs like compaction summaries (e.g., #61573, #56435).
* **Mobile & Cross-Platform Parity:** Strong momentum around fixing headless environment limits (Termux/Android), making mobile client inputs robust, and polishing desktop-to-server interactions over WSL or remote machines.

---

## 6. Developer Pain Points
* **Session History Scalability:** Quadratic performance degradation (`O(n^2)`) when loading large SQLite-backed session histories during multi-step LLM tasks.
* **Background Service & Daemon Lifecycle:** Frequent headaches involving stale PID loops (`ensure` lockups) and macOS network privacy limits blocking local services from reaching LAN endpoints.
* **Cross-Environment Tooling Discrepancies:** Disconnects between TUI and Desktop behaviors—specifically regarding environment `PATH` resolution for MCP servers (like `npx` or `uv`), shell command execution directories, and missing binary support on remote machines.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi Community Digest — November 29, 2026

## 1. Today's Highlights
The community remains intensely focused on enterprise model scaling bottlenecks, particularly regarding token bloat and cache invalidation bugs in advanced providers like OpenAI Codex and Google Gemini. Key platform improvements include the landing of PR [#12652](https://github.com/earendil-works/pi/pull/12652) integrating the stateless MCP protocol revision (`2026-07-28`), alongside rising concerns over V8 memory footprints and prompt-caching regressions.

---

## 2. Releases
*No new releases in the last 24 hours.*

---

## 3. Hot Issues
1. **[#10618 - GNU screen COLORTERM overrides](https://github.com/earendil-works/pi/issue/10618)**
   * *Why it matters:* GNU screen blindly passes through `COLORTERM=truecolor` while having truecolor disabled by default, causing the TUI to render with zero colors.
   * *Community Reaction:* Frustrates terminal purists and legacy environment users.
2. **[#11383 - Pasted ANSI escapes leave corpses and wedge editor](https://github.com/earendil-works/pi/issue/11383)**
   * *Why it matters:* Pasting terminal output pollutes prompts with literal escape bodies, and unterminated bracketed pastes completely lock the editor (disabling `Ctrl+C`).
   * *Community Reaction:* High severity issue causing workflow interruptions during routine copy-pasting.
3. **[#12444 - openai-codex-responses WebSocket & prefix mismatch](https://github.com/earendil-works/pi/issue/12444)**
   * *Why it matters:* `max_output_tokens` clamping breaks WebSocket continuations on `gpt-6.2-astra`, falling back to resending the full input array and blowing past prompt caches.
   * *Community Reaction:* P0 priority bug severely impacting expensive long-context codex sessions.
4. **[#7772 - Reduce Memory Usage Tracking](https://github.com/earendil-works/pi/issue/7772)**
   * *Why it matters:* Mitsuhiko's tracking issue targets memory bloat drivers including highlight.js, kitty image duplication, and magicast.
   * *Community Reaction:* Widely watched performance optimization effort by core contributors.
5. **[#12547 - Late tool registration breaks prompt caching](https://github.com/earendil-works/pi/issue/12547)**
   * *Why it matters:* `/reload` or session resumes can alter the tool list order, causing Anthropic requests to miss the prompt cache and throw `prefix_binding_mismatch`.
   * *Community Reaction:* Critical P0 issue wasting expensive cache tokens on trivial reloads.
6. **[#12642 - openai-codex-responses historical reasoning item replay](https://github.com/earendil-works/pi/issue/12642)**
   * *Why it matters:* Pi replays every historical reasoning item un-bounded, resulting in multi-megabyte `encrypted_content` bloat in transcripts.
   * *Community Reaction:* Highlights a pressing need for retention bounds on proprietary reasoning models.
7. **[#12637 - google-generative-ai base64url thoughtSignature drop](https://github.com/earendil-works/pi/issue/12637)**
   * *Why it matters:* Strict base64 validation drops URL-safe `thoughtSignature`s on replay, causing Gemini 3+ enterprise proxies to return 400 errors.
   * *Community Reaction:* Blocks enterprise users sitting behind specific Gemini API proxies.
8. **[#12649 - Loaded skills keep whole SKILL.md in memory](https://github.com/earendil-works/pi/issue/12649)**
   * *Why it matters:* V8 sliced string references keep entire raw markdown files alive in memory for the process lifetime when multiple sessions run.
   * *Community Reaction:* Important leak vector for multi-session daemon architectures.
9. **[#12653 - Groq strict mode rejects built-in bash/read schemas](https://github.com/earendil-works/pi/issue/12653)**
   * *Why it matters:* Groq's OpenAI-compatible endpoint rejects built-in tool schemas due to missing optional properties (`timeout`/`offset`) in strict mode.
   * *Community Reaction:* Hinders adoption of alternative high-throughput inference backends.
10. **[#12644 - Durable compaction ignores prompt cache](https://github.com/earendil-works/pi/issue/12644)**
    * *Why it matters:* Chat compaction forces summaries from scratch with `cacheRetention: "none"`, bypassing prompt caching and driving up API costs.
    * *Community Reaction:* Developers want more cost-efficient history compaction strategies.

---

## 4. Key PR Progress
1. **[#12652 - MCP Stateless Protocol 2026-07-28 Integration](https://github.com/earendil-works/pi/pull/12652)**
   * *Description:* Reworked by @dmmulroy, this PR officially brings the stateless MCP protocol revision (`2026-07-28`) to `pi-mcp` while preserving backwards compatibility.
2. **[#12479 - Support stateless MCP protocol (Inprogress/Base)](https://github.com/earendil-works/pi/pull/12479)**
   * *Description:* The foundational effort leading into #12652, addressing HTTP session tracking shifts in the Model Context Protocol.
3. **[#12614 - Google AI plan](https://github.com/earendil-works/pi/pull/12614)**
   * *Description:* Ongoing integration work addressing Google AI provider capabilities and model routing.
4. **[#12635 - Fix process locks on macOS and BSDs](https://github.com/earendil-works/pi/pull/12635)**
   * *Description:* Replaces fragile temporary socket file locks with robust kernel process locks that automatically terminate with their holder.
5. **[#12647 - Update Nix model catalog pin](https://github.com/earendil-works/pi/pull/12647)**
   * *Description:* Maintenance update keeping the Nix package catalog synchronized with the latest upstream model definitions.

---

## 5. Feature Request Trends
* **Granular TUI & Layout Controls:** Users are asking for finer visual customization, such as optional prose-only wrap widths (e.g., matching Claude Code's `maxProseWidth`) while keeping code blocks wide.
* **Extension & SDK Extensibility:** High demand for exposing lower-level hooks, such as public MCP file transfer hooks, custom login provider ID mappings, and host-defined default settings that sit beneath user preferences.
* **Skill Auto-Discovery Adjustments:** Requests to decouple skill scanning from strict `.gitignore` filters when discovering local or MCP-served agent skills.

---

## 6. Developer Pain Points
* **Prompt Cache Degradation:** Unintended tool list re-ordering during session reloads (`/reload`) and lack of caching in compaction routines are causing unexpected cache misses and skyrocketing API expenses.
* **Model-Specific Payload Incompatibilities:** Strict schema validation errors across alternative providers (like Groq) and strict format parsing issues (such as base64url thought signatures for Gemini) continue to plague cross-provider compatibility.
* **Memory and Resource Overhead:** Long-running daemon processes suffer from memory retention bugs, ranging from un-bounded historical reasoning item replaying to retaining full raw markdown files for loaded skills.

</details>

<details>
<summary><strong>Qwen Code</strong> — <a href="https://github.com/QwenLM/qwen-code">QwenLM/qwen-code</a></summary>

# Qwen Code Community Digest | 2026-11-29

## 1. Today's Highlights
The Qwen Code ecosystem has reached a milestone with the **v0.29.0** release, focusing on stability for managed environments. Key improvements include robust failure recovery for hosted Harness turns and enhanced Kubernetes integration, ensuring that agent workflows remain resilient against broker failovers.

## 2. Releases
*   **v0.29.0**: Major update featuring improved action parking across harness replacements and Kubernetes reliability fixes.
*   **v0.29.0-preview.0 & Nightly (20261128)**: Continuous integration builds verifying fixes for managed agent state restoration.
*   **SDK TypeScript v0.1.40**: Synchronized update bundling the 0.29.0 CLI.
*   **Desktop v0.29.0**: UI/UX stability release including refined witness descriptions and documentation updates.

## 3. Hot Issues
1.  [#18342](https://github.com/QwenLM/qwen-code/issues/18342): **Main CI E2E Failure**: High-traffic report regarding recurring CI instability.
2.  [#18252](https://github.com/QwenLM/qwen-code/issues/18252): **Cron Tools Registration**: Bug preventing default tool loading in the CLI.
3.  [#18258](https://github.com/QwenLM/qwen-code/issues/18258): **Managed Agent Gate Crashes**: Critical MySQL fault-gate failures in Java SDK tests.
4.  [#15486](https://github.com/QwenLM/qwen-code/issues/15486): **Token Management**: Compaction logic error causing `max_tokens: 1` limit bug.
5.  [#15686](https://github.com/QwenLM/qwen-code/issues/15686): **Input Stalling**: User feedback on input being queued instead of processed during active goals.
6.  [#18606](https://github.com/QwenLM/qwen-code/issues/18606): **Workspace Provisioning**: Conflict between workspace deletion and initial provisioning flows.
7.  [#18562](https://github.com/QwenLM/qwen-code/issues/18562): **Settings Corruption**: `/advisor` model picker causing null-byte corruption in `settings.json`.
8.  [#18621](https://github.com/QwenLM/qwen-code/issues/18621): **Security Vulnerability**: Nine identified bypasses for MCP deny rules and PreToolUse hooks.
9.  [#18625](https://github.com/QwenLM/qwen-code/issues/18625): **Multi-tenant Data Leak**: Logical error in identity column handling for managed schedules.
10. [#18603](https://github.com/QwenLM/qwen-code/issues/18603): **Disk Exhaustion**: CI runner failure leading to uncleaned docker containers filling host disks.

## 4. Key PR Progress
*   [#15868](https://github.com/QwenLM/qwen-code/pull/15868): Refining probe failure logic to keep non-assertion errors inconclusive.
*   [#14311](https://github.com/QwenLM/qwen-code/pull/14311): Improving SDK robustness by preserving message buffers during process crashes.
*   [#13887](https://github.com/QwenLM/qwen-code/pull/13887): Standardizing provider validation between Java and TypeScript backends.
*   [#16185](https://github.com/QwenLM/qwen-code/pull/16185): UI clarity improvement by naming models in media refusal messages.
*   [#15643](https://github.com/QwenLM/qwen-code/pull/15643): Improving visibility of resolved global config paths in UI dialogs.
*   [#16669](https://github.com/QwenLM/qwen-code/pull/16669): Adding documentation for Windows Terminal output synchronization issues.
*   [#16522](https://github.com/QwenLM/qwen-code/pull/16522): Optimizing memory by skipping auto-extraction when write tools are denied.
*   [#16570](https://github.com/QwenLM/qwen-code/pull/16570): UX fix adding "scroll-to-bottom" controls to Split View panes.
*   [#16661](https://github.com/QwenLM/qwen-code/pull/16661): MCP connection repair logic after aborted tool calls.
*   [#16674](https://github.com/QwenLM/qwen-code/pull/16674): Feature addition: support for `.worktreeinclude` to persist gitignored state in new worktrees.

## 5. Feature Request Trends
*   **Enhanced MCP Controls**: Strong demand for stricter sandboxing and better progress reporting (e.g., float rendering vs. human-readable indicators).
*   **CLI/Managed Integration**: Requests for more granular control over workspace warming and lifecycle management.
*   **Model Compatibility**: Users want better support for newer Gemini and Kimi versions to bypass incorrect default token limits.

## 6. Developer Pain Points
*   **Configuration Fragility**: Frequent reports of `settings.json` corruption and dependency on legacy Node.js versions (e.g., Arch Linux packaging conflicts).
*   **CI Instability**: Frequent E2E test failures and infrastructure issues (disk space on runners) are creating a backlog of triage tasks.
*   **Security/Permissions**: The gap between configured deny rules and actual runtime behavior (especially regarding MCP tools) is a significant point of concern for enterprise users.

</details>

<details>
<summary><strong>DeepSeek TUI</strong> — <a href="https://github.com/Hmbown/DeepSeek-TUI">Hmbown/DeepSeek-TUI</a></summary>

⚠️ Summary generation failed.

</details>

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*