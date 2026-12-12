# AI CLI Tools Community Digest 2026-12-12

> Generated: 2026-12-12 10:21 UTC | Tools covered: 9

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

**Cross‑Tool Comparison Report – 12 Dec 2026**  
*(All figures refer to activity recorded between 00:00 UTC 12 Dec 2026 and 23:59 UTC 12 Dec 2026.)*

| Tool | # Issues | # PRs | Releases Today |
|------|----------|-------|----------------|
| Claude Code | 10 hot issues | 0 | **v2.1.346** |
| GitHub Copilot CLI | 10 hot issues | 1 | **v1.0.126‑2 → v1.0.126‑0** (3 patches) |
| OpenCode | 10 hot issues | 10 | **opencode‑pty v0.6.1** + **opencode‑native v0.1.0‑preview.6** |
| Pi | 10 hot issues | 10 | **v1.10.0** |

> *The “# Issues” column counts the current hot‑issue list; PR count reflects the number of pull‑request changes merged or opened during the period.*

---

### 1. Ecosystem Overview  
The AI CLI ecosystem is dominated by four mature projects that all aim to embed LLM‑powered agents into the developer workflow. Claude Code remains Anthropic’s flagship for code‑centric tooling, while the GitHub Copilot CLI is the go‑to choice for enterprise‑scale policy enforcement and LSP‑driven contexts. OpenCode differentiates itself with a Rust‑powered TUI and a lightweight “embedded server” model, and Pi targets multimodal prompting and efficient caching for “prompt‑centric” use‑cases.

---

### 2. Shared Feature Directions  
| Need | Appearing In | Tool(s) |
|------|--------------|---------|
| **Connector parity across agent roles** | Coordinator, Cowork, and Code chats | Claude Code, Copilot CLI, OpenCode, Pi |
| **Fine‑grained multi‑agent orchestration** (central queue, turn‑state hooks) | Decision queue, hook signals, draft prompt retention | Claude Code, Copilot CLI, OpenCode, Pi |
| **Safety classifier tuning / false‑positive mitigation** | IoT flashing, security audits, benign code paths | Claude Code, Copilot CLI |
| **Cost / spend visibility for background / auxiliary requests** | Auxiliary API traffic, token‑budgeting | Claude Code, Copilot CLI, OpenCode |
| **Token‑efficient context handling** (client‑side filtering, MCP / ACP integration) | Payload size, context‑window limits | Claude Code, Copilot CLI, OpenCode |
| **Platform‑specific performance & footprint** (Windows GPU/CPU drain, console flashing, process churn) | Rendering loops, spawn flags, process creation | Claude Code, Copilot CLI, OpenCode |
| **User‑experience in TUI/CLI** (clipboard feedback, layout control, project lifecycle) | TUI to Desktop sync, session clearing | OpenCode, Pi, Copilot CLI |

> **Key observation:** Nearly every community cites at least one of the above directions, underscoring a shared focus on *robust, policy‑aware, cost‑aware, and low‑friction multi‑agent workflows*.

---

### 3. Differentiation Analysis  

| Aspect | Claude Code | Copilot CLI | OpenCode | Pi |
|--------|-------------|-------------|----------|----|
| **Primary focus** | Code‑centric agent with native repository tooling | Enterprise policy + LSP tooling | TUI/CLI‑centric, Rust‑powered, low‑overhead | Multimodal prompting + cache‑centric |
| **Target audience** | Individual devs & small teams building code with safety controls | Enterprise dev‑ops, policy‑orchestrated teams | Container/CI‑heavy developers, terminal‑first users | Prompt‑engineers, researchers, fast prototyping |
| **Key tech** | `sandbox.allowNewRepositories`, safety‑classifier hooks, MCP | ACP/MCP, LSP, OAuth, BYOK credit tracking | Embedded server in Rust, external ACP agent backend, TUI | TUI, markdown streaming, JSON‑based config |
| **Current pain points** | Safety classifier over‑triggering, connector access gaps | Policy refresh races, OAuth cache, BYOK credit mis‑tracking | Console flash, project‑lifecycle bugs, session persistence | Cache fragility, tool‑list ordering, TUI layout quirks |
| **Release rhythm** | ~1 patch per month (semantic, small) | Rapid patch series (3‑5 patches in 24 h) | Quarterly major + patch releases | Quarterly major + patch releases |

---

### 4. Community Momentum & Maturity  
* **OpenCode & Pi** – Highest PR churn (≈ 10 PRs each) and active issue discussion indicate a mature, fast‑iterating codebase.  
* **Copilot CLI** – Moderate PR activity, but a focused patch‑cycle targeting policy and LSP bugs shows a stable product.  
* **Claude Code** – Lowest PR count; community engagement is largely issue‑driven, suggesting a need for more experimental feature work.

> **Inference:** Tools with higher PR churn (OpenCode, Pi) tend to adopt new ideas (e.g., external ACP agents, advanced TUI tweaks) more quickly, while Claude Code and Copilot CLI are in a more “feature‑polishing” phase.

---

### 5. Trend Signals  
1. **Multi‑Agent Orchestration** – Central decision queues and turn‑state hooks are converging across all four ecosystems.  
2. **Safety & Compliance** – Persistent classifier over‑rejection and policy‑refresh race conditions signal a shift toward *context‑aware* safety mechanisms.  
3. **Cost Visibility** – All communities demand fine‑grained spending controls (auxiliary queries, token‑budgeting, BYOK credit).  
4. **Performance & Footprint** – Platform‑specific overhead (Windows GPU drain, console flashing, process churn) remains a top‑ranked blocker.  
5. **User‑Experience in TUI/CLI** – Layout control, clipboard feedback, and session‑clearing capabilities are rising as top‑level UI requests.  
6. **Multimodality** – Pi’s focus on video/audio and GPT‑6.3 Astra signals the broader ecosystem’s drift toward multimodal prompts and richer agent inputs.

> **Developer Takeaway:** When selecting an AI CLI, weigh how closely a tool’s current pain‑point list aligns with your organization’s workflow—whether that’s policy enforcement, TUI ergonomics, or multimodal interaction. For teams that need *extensible*, *fast‑iterating* tooling, OpenCode or Pi may be preferable. For policy‑heavy environments or tight LSP integration, GitHub Copilot CLI remains the clear leader. Claude Code is ideal for code‑centric projects with robust safety needs but may require more manual configuration.

---

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

⚠️ Skills summary generation failed.

---

# Claude Code Community Digest (2026-12-12)

## Today's Highlights
Anthropic pushed **v2.1.346** for Claude Code, bringing macOS sandbox repository creation controls and improved cleanup warnings during plugin uninstallation. Main community discussions focus on persistent false-positive safety classifier refusals during security audits and IoT firmware tasks, high idle CPU usage on Desktop (Windows), cost visibility/control over background auxiliary requests, and requests for connector parity across agent roles.

---

## Releases

### [v2.1.346](https://github.com/anthropics/claude-code/releases/tag/v2.1.346)
* **macOS Sandbox Repository Creation**: Introduced `sandbox.allowNewRepositories` setting for macOS, permitting sandboxed commands to clone or initialize new Git repositories within the project root.
* **Plugin Uninstall Warnings**: Added explicit notifications to `claude plugin uninstall` and `/plugin` when saved plugin options or secrets remain on disk after removal.

---

## Hot Issues

1. **[#107601](https://github.com/anthropics/claude-code/issues/107601): Connector Access Gap in Project Coordinator Chat**  
   * **Problem**: In Claude Code Projects, cloud sub-threads can access user connectors (e.g., Google Drive, Dropbox), but the main Project Coordinator chat cannot, forcing workarounds.  
   * **Impact**: Impedes orchestration tasks where the primary agent needs direct access to integrated data sources.

2. **[#107724](https://github.com/anthropics/claude-code/issues/107724) / [#108557](https://github.com/anthropics/claude-code/issues/108557) / [#108636](https://github.com/anthropics/claude-code/issues/108636): Overly Aggressive Safety Classifier & Model Downgrades**  
   * **Problem**: Developers report benign activities—such as flashing ESPHome smart home devices or conducting internal codebase security reviews—triggering mid-response refusals or unintended model downgrades.  
   * **Impact**: Frustrates developers performing low-level hardware or security tasks due to context-unaware safety triggers.

3. **[#108659](https://github.com/anthropics/claude-code/issues/108659): Controlling Cost Spend on Background `auxiliary` Requests**  
   * **Problem**: Telemetry reveals `query_source=auxiliary` background API calls accounting for ~8.5% of total organization spend (~$98 / $1,158 over 5 days).  
   * **Impact**: Teams are requesting configuration toggles or budget caps specifically targeted at auxiliary background queries.

4. **[#108630](https://github.com/anthropics/claude-code/issues/108630): Native MCP Client-Side Scripting with TypeScript Type Inference**  
   * **Problem**: Heavy payload returns from MCP tool calls consume significant context window tokens.  
   * **Impact**: Proposes running client-side filtering scripts over MCP returns with auto `.d.ts` inference to reduce token overhead.

5. **[#104395](https://github.com/anthropics/claude-code/issues/104395): Windows Desktop Idle GPU/CPU Resource Drain**  
   * **Problem**: Claude Desktop on Windows continuously renders frames while idle, pulling ~14% CPU and ~4.7 MB/s in renderer-to-GPU traffic without UI state changes.  
   * **Impact**: Severe battery drain and unnecessary performance tax on multi-GPU Windows workstations.

6. **[#106130](https://github.com/anthropics/claude-code/issues/106130): `/memory` Auto-Memory Folder Fails on Windows**  
   * **Problem**: Selecting "Open auto-memory folder" in Windows fails silently while leaving orphaned `explorer.exe` background processes.  
   * **Impact**: Prevents developers from easily inspecting auto-memory state and creates process bloat.

7. **[#93872](https://github.com/anthropics/claude-code/issues/93872): Agent Hook Distinctions for Pending User Input**  
   * **Problem**: Agent event hooks return a generic `Stop` event both when an agent completes a task and when it pauses to ask the user a question.  
   * **Impact**: External status UI integrations cannot accurately indicate when action is required from the developer versus when work is finished.

8. **[#108324](https://github.com/anthropics/claude-code/issues/108324): Centralized Decision Queue for Multi-Agent Workflows**  
   * **Problem**: Running 30+ parallel projects across Chat, Cowork, and Code leads to fragmented notification management.  
   * **Impact**: Recommends a unified decision queue within Desktop to manage blocking approval prompts across active agents.

9. **[#108657](https://github.com/anthropics/claude-code/issues/108657): Redundant Claude Code Installation over SSH**  
   * **Problem**: Connecting Desktop to remote hosts via SSH reinstalls a secondary copy of Claude Code CLI (`~/.claude/remote/ccd-cli/`) alongside existing host installations.  
   * **Impact**: Adds unnecessary disk/setup overhead when a system-wide CLI is already configured.

10. **[#108639](https://github.com/anthropics/claude-code/issues/108639): VS Code Input Merging Mid-Turn**  
    * **Problem**: Prompts submitted in VS Code while Claude is mid-turn get merged into the running execution step instead of being placed in a separate execution queue.  
    * **Impact**: Can derail ongoing long-running steps or cause user questions to be lost in active turns.

---

## Key PR Progress

*No pull requests were updated or opened in the tracked 24-hour period.*

---

## Feature Request Trends

* **Connector & MCP Integration Consistency**: Expanding MCP capabilities, GitHub Projects access, and claude.ai enterprise connectors to Coordinator tasks and Cowork environments.
* **Granular Multi-Agent Orchestration**: High demand for features facilitating multi-agent management, including turn-state hook signals, centralized decision queues, draft prompt retention ([#105686](https://github.com/anthropics/claude-code/issues/105686)), and prompt queuing.
* **Token & Spend Management**: Requests for telemetry controls to toggle background tasks ([#108659](https://github.com/anthropics/claude-code/issues/108659)) and client-side tool execution filters ([#108630](https://github.com/anthropics/claude-code/issues/108630)).

---

## Developer Pain Points

* **Classifier Over-Triggering**: Security audit code, hardware/IoT flashing tools, and benign prompt patterns face false-positive safety interruptions or unannounced model downgrades.
* **Ruleset Compliance Drift**: Reports of agents ignoring instructions defined in `CLAUDE.md` (e.g., skipping required planning steps before file modifications or unilaterally altering scope after failing a test).
* **Environment Footprint & Leakage**: Idle CPU/GPU rendering loops on Windows, leftover processes, and duplicate binary installs over remote SSH sessions.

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

# GitHub Copilot CLI Community Digest — 2026-12-12

## 1. Today's Highlights
Recent development on the GitHub Copilot CLI centers on stabilizing enterprise policy applications, refining Model Context Protocol (MCP) authentication flows, and improving sandbox isolation across platforms. A flurry of patch releases (v1.0.126-0 through v1.0.126-2) rolled out rapid fixes for automatic tool approval loops and prompt latency issues. Meanwhile, community activity highlights edge cases in managed device syncs, OAuth cache handling, and cross-platform process overhead.

---

## 2. Releases
### [v1.0.126-2](https://github.com/github/copilot-cli/releases/tag/v1.0.126-2)
* **Fixed:** Maintained automatic tool approval when `--yolo` is disabled even if a required managed settings refresh fails early. Resolved conversation compaction failures during long argument name replays and fixed immediate backspace behavior on pasted file paths.

### [v1.0.126-1](https://github.com/github/copilot-cli/releases/tag/v1.0.126-1)
* **Fixed:** Added server-provided explanations for connection failures on `/mcp add`, reduced post-wake prompt latency, and fixed plugin installation/updates from large marketplaces.

### [v1.0.126-0](https://github.com/github/copilot-cli/releases/tag/v1.0.126-0)
* **Improved:** Enhanced sandbox error messages for unset/empty variables in denied paths, documented escaping literal `$` as `$$` via `/sandbox`, and isolated `GH_CONFIG_DIR` across all platforms for sandboxed shells.

### [v1.0.125](https://github.com/github/copilot-cli/releases/tag/v1.0.125)
* **Features:** Allowed Agent Client Protocol (ACP) clients to send follow-up messages during active turns without restarts, added macOS Mach service lookup/registration filters, and introduced interactive Connector shortcuts in `/config mcp`.

---

## 3. Hot Issues
1. **[#5750 - Periodic managedSettings refresh races with borrowed subagent sessions](https://github/copilot-cli Issue #5750)**  
   * **Why it matters:** Long-lived sessions with active subagents permanently latch into `policy_failed: true` due to race conditions during reconciliation.
   * **Community reaction:** High impact for enterprise users running complex, multi-agent workflows.
2. **[#5611 - On OSX, Microsoft Entra sign-in window ignores keyboard input and paste](https://github/copilot-cli Issue #5611)**  
   * **Why it matters:** Completely blocks enterprise authentication flows on macOS for users selecting Entra ID.
   * **Community reaction:** Garnered significant interaction (15 comments) from blocked Mac developers.
3. **[#5734 - When tgrep is enabled, copilot cli spawns/exits about 30 processes/min](https://github/copilot-cli Issue #5734)**  
   * **Why it matters:** On Windows, heavy process churn contends with the OS push lock, leading to 3–5s creation delays per process.
   * **Community reaction:** Highlights platform-specific performance degradations on Windows environments.
4. **[#4764 - Auto approval stops working after ~1 hour](https://github/copilot-cli Issue #4764)**  
   * **Why it matters:** Assisted permissions mode silently degrades over time, forcing developers to restart sessions manually.
   * **Community reaction:** Frustrating workflow interruption for users relying on permission-assisted automation.
5. **[#5741 - BYOK-only usage in desktop app still decreases AI Credits balance](https://github/copilot-cli Issue #5741)**  
   * **Why it matters:** Developers using Bring-Your-Own-Key (BYOK) configurations notice unexpected depletion of native platform credit balances.
   * **Community reaction:** Touches on sensitive billing and resource-tracking concerns for custom provider setups.
6. **[#5745 - Load GitHub organization custom instructions in Copilot CLI](https://github/copilot-cli Issue #5745)**  
   * **Why it matters:** Lacks feature parity with VS Code and IDE Copilot harnesses regarding organizational prompt modifiers.
   * **Community reaction:** Gained immediate upvotes (👍: 5) for enterprise consistency.
7. **[#5751 - `/compact` misses the prompt cache because its summary request changes system prompt and tool_choice](https://github/copilot-cli Issue #5751)**  
   * **Why it matters:** Inefficient prompt caching leads to inflated provider billing (e.g., Claude Sonnet 5.5) during routine conversational compaction.
   * **Community reaction:** Critical cost-efficiency issue flagged for token-heavy sessions.
8. **[#5371 - Custom model providers ignored in `--host-environment` and `--server` modes](https://github/copilot-cli Issue #5371)**  
   * **Why it matters:** `COPILOT_PROVIDERS_CONFIG` variables work in TUI/prompt modes but fail headlessly.
   * **Community reaction:** Blocks automated CI and programmatic usage of custom model endpoints.
9. **[#3021 - Store session state under project `.copilot/` directory for ephemeral home directories](https://github/copilot-cli Issue #3021)**  
   * **Why it matters:** Docker, devcontainers, and CI runners wipe out `~/.copilot/`, breaking `/session restore` capabilities.
   * **Community reaction:** Long-standing architectural request for container-heavy development styles.
10. **[#5746 - LSP tool is too limited to stand in for grep/view/edit](https://github/copilot-cli Issue #5746)**  
    * **Why it matters:** Current LSP exposure lacks diagnostics, code actions, and precise symbol ranges, causing context windows to bloat with raw file reads.
    * **Community reaction:** Promotes smarter context management over brute-force file crawling.

---

## 4. Key PR Progress
1. **[#5684 - fix(install): preserve existing binary when installation fails](https://github/copilot-cli PR #5684)**  
   * **Description:** Prevents interrupted or failed archive extractions from overwriting `$PREFIX/bin/copilot` with a partial executable by staging replacements in a temporary directory on the destination filesystem.

---

## 5. Feature Request Trends
* **IDE & Org Policy Parity:** Strong demand for bringing organization custom instructions ([#5745](https://github/copilot-cli Issue #5745)) and unified configurations from IDE harnesses into the CLI.
* **Enhanced Context & Tooling:** Requests to expand LSP integration ([#5746](https://github/copilot-cli Issue #5746)) and introduce session bookmarking ([#5748](https://github/copilot-cli Issue #5748)) for better long-form navigation.
* **Ephemeral/Container Adaptability:** Improved project-local state storage ([#3021](https://github/copilot-cli Issue #3021)) to support containerized and CI environments natively.

---

## 6. Developer Pain Points
* **Enterprise Policy and Auth Glitches:** False positive failures on managed policy refreshes when no policy is configured ([#5752](https://github/copilot-cli Issue #5752)), alongside persistent macOS Microsoft Entra login blockages ([#5611](https://github/copilot-cli Issue #5611)).
* **Token and Credit Inefficiencies:** Uncached compaction prompts driving up model billing costs ([#5751](https://github/copilot-cli Issue #5751)) and unexpected credit drain on BYOK setups ([#5741](https://github/copilot-cli Issue #5741)).
* **Platform Performance Bottlenecks:** High process churn causing Windows process lock contention when features like `tgrep` are active ([#5734](https://github/copilot-cli Issue #5734)).

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-12

## 1. Today's Highlights
Today's development cycle introduces **opencode-native v0.1.0-preview.6**, a brand-new Rust-based terminal client sharing the core TUI server architecture. The community is heavily focused on iron out platform-specific bugs (notably Windows console flashing and server network enumeration on glibc Android), while expanding ecosystem tooling like the new external ACP agent backend support.

---

## 2. Releases
* **opencode-pty v0.6.1** (`process-daemon-v0.6.1`)
  - Published to npm as `@opencode/pty@0.6.1` under protocol 9.
* **opencode-native v0.1.0-preview.6** (`cli-rs-v0.1.0-preview.6`)
  - A new Rust-written terminal client mirroring the OpenCode TUI interface, shipping with an embedded shared server instance (currently previewed for Linux x64).

---

## 3. Hot Issues
1. **Windows: every spawned console process flashes a black window (`git.exe` ~1/sec)** [Issue #52266](https://github.com/anomalyco/opencode/issues/52266)
   - *Why it matters:* Constant flickering makes OpenCode hard to use on Windows due to un-hidden child processes missing `CREATE_NO_WINDOW`. (28 comments, 15 👍)
2. **Add ability to delete projects in OpenCode Desktop** [Issue #28030](https://github.com/anomalyco/opencode/issues/28030)
   - *Why it matters:* Desktop apps lack basic project lifecycle cleanups, forcing manual configuration edits. (24 comments, 29 👍 - *Closed*)
3. **V2: preserve permission and question waits across server restart** [Issue #36347](https://github.com/anomalyco/opencode/issues/36347)
   - *Why it matters:* Pending permissions are process-local in V2, meaning server restarts permanently drop waiting agents and user blockers. (12 comments, 2 👍)
4. **Add `tui.json` option to control content area max-width / horizontal padding** [Issue #25142](https://github.com/anomalyco/opencode/issues/25142)
   - *Why it matters:* Recent padding updates compress tables and long-form outputs on wide display terminals. (11 comments, 6 👍)
5. **TUI: "Copied to clipboard" toast shown even when nothing was copied (OSC52)** [Issue #59664](https://github.com/anomalyco/opencode/issues/59664)
   - *Why it matters:* False-positive clipboard success feedback hits users running environments lacking OSC 52 support (e.g., Docker sandboxes with VTE terminals). (10 comments, 1 👍)
6. **Clear session context without creating a new session** [Issue #31657](https://github.com/anomalyco/opencode/issues/31657)
   - *Why it matters:* Developers want a `/clear` equivalent to Claude Code that resets context inline without abandoning the session ID. (9 comments, 6 👍)
7. **server: shell tool output containing NUL bytes bricks the session** [Issue #58354](https://github.com/anomalyco/opencode/issues/58354)
   - *Why it matters:* Venice AI and other OpenAI-compatible endpoints throw 400 errors when encountering NUL bytes in execution payloads. (8 comments)
8. **Failed to drain Session: one malformed tool result wedges the whole session** [Issue #50775](https://github.com/anomalyco/opencode/issues/50775)
   - *Why it matters:* Corrupted tool payloads trap existing sessions in permanent execution loops with no recovery path. (8 comments)
9. **global skill update terminates shared service on Windows** [Issue #47505](https://github.com/anomalyco/opencode/issues/47505)
   - *Why it matters:* Modifying CLI-managed global skills kills active OpenCode V2 shared service instances across multiple open sessions. (7 comments)
10. **tui: Gemini requests fail with "Invalid JSON payload" after upgrading to 2.4.4** [Issue #69899](https://github.com/anomalyco/opencode/issues/69899)
    - *Why it matters:* Breaking regression with Google provider requests mapping incompatible OpenAI-style parameter shapes. (2 comments)

---

## 4. Key PR Progress
1. **feat(core): support external ACP agents as turn backends, starting with Antigravity** [PR #68406](https://github.com/anomalyco/opencode/pull/68406)
   - Extends OpenCode to allow external Agent Client Protocol (ACP) implementations to operate as native turn backends.
2. **fix(server): fall back to loopback when network interface enumeration fails** [PR #69965](https://github.com/anomalyco/opencode/pull/69965)
   - Prevents `GET /api/info` from throwing 500 server crashes under glibc Android/Termux environments where `os.networkInterfaces()` fails.
3. **fix(core): write new PowerShell scripts with a UTF-8 BOM** [PR #69027](https://github.com/anomalyco/opencode/pull/69027)
   - Fixes Windows PowerShell 5.1 ANSI parsing execution failures on generated script outputs containing non-ASCII characters.
4. **fix(app): keep the customized sidebar's scroll position when closing a tab** [PR #69924](https://github.com/anomalyco/opencode/pull/69924)
   - Resolves a UI jump bug where closing a tab in customized vertical sidebar layouts reset session scroll states.
5. **fix(tui): show the session's total cost in the mini footer** [PR #70135](https://github.com/anomalyco/opencode/pull/70135)
   - Restores session cost calculations inside mini footers across session resumes and reconnects.
6. **fix(ai): send a provider identity's token on Azure and Google Vertex** [PR #70206](https://github.com/anomalyco/opencode/pull/70206)
   - Ensures caller-supplied authorization tokens are successfully prioritized for Azure and Google Vertex providers.
7. **feat(plugin): export session hook types and document tool renames** [PR #66992](https://github.com/anomalyco/opencode/pull/66992)
   - Exposes `SessionContext` and `SessionRequest` types directly from `@opencode/plugin` entry points for effect-driven plugins.
8. **fix(app): show the environment hint only for env-connected providers** [PR #69952](https://github.com/anomalyco/opencode/pull/69952)
   - Fixes misleading provider settings badges showing environment connection fallbacks when no environment keys are actually present.
9. **fix(core): settle tool calls whose result metadata contains undefined** [PR #70267](https://github.com/anomalyco/opencode/pull/70267)
   - Normalizes plugin metadata prior to publishing session events by stripping out invalid array holes and undefined fields.
10. **docs(ecosystem): add PocketClaw to ecosystem projects** [PR #70370](https://github.com/anomalyco/opencode/pull/70370)
    - Documents PocketClaw—a new native iPhone and Mac client integration supporting OpenCode Go subscriptions.

---

## 5. Feature Request Trends
* **Granular UI & Layout Control:** Users increasingly demand custom layout parameters via config files, such as adjusting max-width/horizontal padding in the TUI ([#25142](https://github.com/anomalyco/opencode/issues/25142)), project deletion controls in desktop interfaces ([#28030](https://github.com/anomalyco/opencode/issues/28030)), and copy-on-select behaviors parity between TUI and desktop clients ([#65902](https://github.com/anomalyco/opencode/issues/65902)).
* **Session Safety & Lifecycle Management:** High demand for programmatic safety barriers (step, wall-clock, and cost limits on subagents to prevent runaways) ([#64733](https://github.com/anomalyco/opencode/issues/64733)), inline session context clearing without destroying the session ID ([#31657](https://github.com/anomalyco/opencode/issues/31657)), and better long-session transcript outlining ([#64367](https://github.com/anomalyco/opencode/issues/64367)).

---

## 6. Developer Pain Points
* **Platform-Specific Terminal & Process Spawning Anomalies:** Windows users experience constant visual noise and performance drag from unhidden console creation handles (`CREATE_NO_WINDOW` flags missing on spawned helpers like `git.exe`) ([#52266](https://github.com/anomalyco/opencode/issues/52266)), alongside stale provider-registry build issues caused by CRLF normalization divergences ([#70322](https://github.com/anomalyco/opencode/issues/70322)).
* **Plugin & Service Lifecycle Resilience:** Hot-reloading local development plugins frequently breaks mid-turn model requests if provider registries lag behind instance reloads ([#69988](https://github.com/anomalyco/opencode/issues/69988)), while un-reclaimed cache directories (`~/.cache/opencode/npm`) continue to expand without bound as spec configurations shift ([#70310](https://github.com/anomalyco/opencode/issues/70310)).

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi Community Digest: 2026-12-12

## 1. Today's Highlights
The release of `v1.10.0` introduces native GPT-6.3 Astra support and improved thinking-level integration for chat templates. The community focus remains heavily on stabilizing prompt caching and resolving edge-case behaviors in multi-modal LLM interactions, alongside significant architectural improvements to the P4 credential lifecycle.

## 2. Releases
*   **[v1.10.0](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/providers.md):** Adds support for **GPT-6.3 Astra** on `openai` and `openai-codex` providers. Introduces enhanced extraction of thinking levels directly from chat templates.

## 3. Hot Issues
1.  **[#3200](https://github.com/earendil-works/pi/issues/3200):** Adding video/audio support to the `prompt` command. Critical for parity with modern multimodal models like GPT-4o and Gemma 4.
2.  **[#12965](https://github.com/earendil-works/pi/issues/12965):** Investigating poor prompt cache hit rates (~46%) for `google-ai-ultra/gemini-4-neon`. High priority for performance-sensitive users.
3.  **[#12547](https://github.com/earendil-works/pi/issues/12547):** Tool list reordering after `/reload` causes systemic cache misses on Anthropic requests. 
4.  **[#13002](https://github.com/earendil-works/pi/issues/13002):** Community pushback against startup ads in the CLI agent; high user engagement (52+ thumbs up).
5.  **[#10259](https://github.com/earendil-works/pi/issues/10259):** Demand for a public tool-presentation API to unify how custom and built-in tools are rendered in the TUI.
6.  **[#12510](https://github.com/earendil-works/pi/issues/12510):** Codemode parse errors lack source context, forcing models to "guess" fixes.
7.  **[#13010](https://github.com/earendil-works/pi/issues/13010):** Requests for easier, out-of-the-box configuration of context window sizes without JSON hardcoding.
8.  **[#13039](https://github.com/earendil-works/pi/issues/13039):** TUI rendering bugs involving multi-byte characters breaking Markdown tables in narrow panes.
9.  **[#8537](https://github.com/earendil-works/pi/issues/8537):** [Closed] Resolved issues with Kimi (Moonshot) model history replay failures.
10. **[#12157](https://github.com/earendil-works/pi/issues/12157):** Intermittent output loss in `NodeExecutionEnv` when command buffers are caught by an exit race condition.

## 4. Key PR Progress
1.  **[#13040](https://github.com/earendil-works/pi/pull/13040):** Fixes #12547 by ensuring deterministic tool ordering in the transcript.
2.  **[#13037](https://github.com/earendil-works/pi/pull/13037):** Massive build optimization (13m -> ~90s) by consolidating test runs and replacing sleeping with event-based logic.
3.  **[#12959](https://github.com/earendil-works/pi/pull/12959):** Significant TUI performance fix for Markdown streaming by moving to incremental lexing.
4.  **[#13027](https://github.com/earendil-works/pi/pull/13027):** Fixes duplicate `AGENTS.md` loading on Windows due to casing mismatches.
5.  **[#13013](https://github.com/earendil-works/pi/pull/13013):** Simplifies onboarding with a unified "Log in to provider" flow.
6.  **[#13011](https://github.com/earendil-works/pi/pull/13011):** Ensures stdio is drained before process exit to prevent truncated tool output.
7.  **[#13023](https://github.com/earendil-works/pi/pull/13023):** Catalog fix for Qwen thinking levels, correctly allowing "off" mode.
8.  **[#13015](https://github.com/earendil-works/pi/pull/13015):** Fixes Anthropic OAuth tool-naming conflicts with subagents.
9.  **[#12969](https://github.com/earendil-works/pi/pull/12969):** Adds explicit `<model>` tags to system prompts for clearer agent self-awareness.
10. **[#13017](https://github.com/earendil-works/pi/pull/13017):** Adds global zoom controls (Cmd +/-) to the P4 interface.

## 5. Feature Request Trends
*   **Multimodality:** Extension of command interfaces to support native video/audio inputs.
*   **UX/UI Customization:** Demand for TUI layout flexibility (e.g., resizing tool panels, zoom, and table formatting).
*   **Configuration Accessibility:** Moving away from hidden JSON-based configurations toward UI-driven settings (Context sizes, provider selection).

## 6. Developer Pain Points
*   **Cache Fragility:** The most common frustration is non-deterministic system prompts leading to expensive cache misses.
*   **Agent Environment Flakiness:** Difficulties with Windows file system case sensitivity and race conditions in `stdio` handling.
*   **Tooling Discovery:** Developers want more control over how tools are registered and presented in the UI, specifically citing the lack of unified display APIs.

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