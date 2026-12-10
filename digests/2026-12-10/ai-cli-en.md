# AI CLI Tools Community Digest 2026-12-10

> Generated: 2026-12-10 08:39 UTC | Tools covered: 9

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

## Cross-Tool AI CLI Ecosystem Comparison Report
**Date:** 2026-12-10
**Scope:** Major open-source AI CLI agents (Gemini CLI, Copilot CLI, OpenCode) and quiet/failing monitors (Claude Code, Codex, Pi, Qwen Code, DeepSeek TUI).

### 1. Ecosystem Overview
The AI CLI landscape is entering a phase of **stabilization and hardening**, with a collective shift from raw capability to reliability, security, and enterprise-grade workflow integration. A distinct bifurcation is emerging: Google’s Gemini CLI and Microsoft’s Copilot CLI are pushing heavy infrastructure features like sandboxing, MCP OAuth lifecycles, and AST-aware tooling, while OpenCode is splitting focus between its core JS/TS application and a new high-performance Rust-based TUI (`opencode-native`). Notably, five other major tools (including Claude Code and Codex) reported no digest data, suggesting either a plateau in public community activity, a change in repository structure, or a temporary data ingestion failure, leaving the "Big Three" (Gemini, Copilot, OpenCode) as the visible drivers of current technical direction.

### 2. Activity Comparison

*Note: "Active Digests" indicates tools with successfully generated community summaries. "N/A" indicates summary generation failed.*

| Tool | Status | Activity Volume | Key Release/Artifact | Primary Activity Type |
| :--- | :--- | :--- | :--- | :--- |
| **Gemini CLI** | **Active** | High (10 Hot Issues, 10 Key PRs) | v0.75.0-nightly | Feature/Security Hardening |
| **Copilot CLI** | **Active** | High (10 Hot Issues, 1 Key PR*) | v1.0.125-x | Enterprise/Sandbox Integration |
| **OpenCode** | **Active** | High (10 Hot Issues, 10 Key PRs) | v2.5.1 / native-preview | Stability/Performance |
| **Claude Code** | ⚠️ No Data | N/A | N/A | N/A |
| **OpenAI Codex** | ⚠️ No Data | N/A | N/A | N/A |
| **Kimi Code CLI** | **Quiet** | None (24h) | N/A | Maintenance/Dormant |
| **Pi** | ⚠️ No Data | N/A | N/A | N/A |
| **Qwen Code** | ⚠️ No Data | N/A | N/A | N/A |
| **DeepSeek TUI** | ⚠️ No Data | N/A | N/A | N/A |

*\*Copilot CLI data primarily reflects open issue pressure; PR activity was lower in the digest.*

### 3. Shared Feature Directions

Three critical technical themes are converging across the active ecosystem, indicating industry-wide recognition of similar bottlenecks:

*   **MCP OAuth & Token Lifecycle Management:**
    *   **Tools:** Copilot CLI, OpenCode, Gemini CLI.
    *   **Specific Need:** All three are struggling with **silent token refresh** and **scope validation**. Copilot faces interactive re-auth prompts despite valid refresh tokens (#4203); OpenCode fixes scope rejection in refresh logic (#69608); Gemini binds tokens to specific server URLs to prevent replay attacks (#30475).
    *   **Implication:** The MCP specification's authentication flow is currently a friction point for headless and enterprise deployments.
*   **Sandboxing & Security Hardening:**
    *   **Tools:** Copilot CLI, Gemini CLI.
    *   **Specific Need:** Preventing silent permission drops and handling OS-specific execution failures. Copilot addresses Windows DLL relocation errors in sandboxes (#5718) and policy transparency; Gemini fixes SSRF vulnerabilities in web-fetch (#30477) and ensures corrupt sandbox policies fail securely (#30579).
    *   **Implication:** Security is shifting from "blocklist" to "fail-secure default" architectures.
*   **Session State Persistence & Recovery:**
    *   **Tools:** Copilot CLI, OpenCode, Gemini CLI.
    *   **Specific Need:** Handling unclean exits, stale locks, and crash recovery. Copilot deals with unrevirable sessions due to stale `inuse.<pid>.lock` files (#4805); OpenCode fixes git-in-home snapshot errors and TUI exit hangs on macOS (#69455, #69601); Gemini cleans up orphaned temp files (#30671).
    *   **Implication:** Developers are treating CLI sessions as durable state that must survive process crashes.

### 4. Differentiation Analysis

| Dimension | **Gemini CLI** | **GitHub Copilot CLI** | **OpenCode** |
| :--- | :--- | :--- | :--- |
| **Primary Focus** | **Agent Reliability & Efficiency** | **Enterprise Integration & Sandbox** | **Performance & Multi-Model Flexibility** |
| **Technical Approach** | Moving toward **AST-aware tooling** to reduce token bloat; enhancing sub-agent orchestration. | Heavy emphasis on **OS-specific sandbox fidelity** (Windows/macOS) and enterprise identity (Entra, GHE). | Split strategy: **Rust-native TUI** for performance vs. core JS stability; strong multi-provider support (Vercel AI Gateway). |
| **Key Differentiator** | `/fork` command for non-destructive branching; explicit **backgroundable sub-agents**. | **Voice Dictation** integration; `copilot sessions list` for non-interactive automation. | `opencode-native` (Rust) separation; **Project-based session grouping** in UI. |
| **Target User** | Power users requiring efficient token usage and complex multi-agent workflows. | Enterprise developers needing strict compliance, remote MCP, and cross-platform consistency. | Developers seeking high-performance local execution and flexible model routing. |

### 5. Community Momentum & Maturity

*   **Maturity Leader: GitHub Copilot CLI.**
    *   Indicated by the complexity of its issues (Enterprise OAuth, GHE token resolution, Windows Sandbox DLL issues). It is grappling with the "last 10%" of enterprise adoption friction.
*   **Innovation Leader: Gemini CLI.**
    *   Demonstrated by architectural shifts, such as the move to **AST-aware file reading** (#22745) and the introduction of **/fork** for conversation branching. The community is actively pushing for deeper structural intelligence rather than just prompt engineering.
*   **Technical Pivot: OpenCode.**
    *   The launch of `opencode-native` (Rust) signals a move away from pure JavaScript/TypeScript performance constraints. The community is divided between desktop UX improvements (tab strip speed) and core protocol fixes, suggesting a transitional period.

### 6. Trend Signals

1.  **The End of "Firehose" Context:**
    *   Gemini CLI’s focus on **AST-aware searches** and **tool-call timeouts** signals an industry-wide move away from dumping entire files into context. Future CLI tools will likely prioritize *structural* understanding over *lexical* retrieval to manage context windows.
2.  **Auth as a First-Class Citizen:**
    *   The prevalence of MCP OAuth refresh bugs across Copilot and OpenCode suggests that **dynamic credential management** is now a core CLI responsibility, not just an API gateway role. Expect standardized "silent refresh" libraries or protocols to emerge.
3.  **Symlink & Dotfile Compatibility:**
    *   Gemini’s specific fix for symlinked agent files (#30722) and OpenCode’s `$HOME` safety checks indicate that developers are using advanced Git/Dotfile management strategies (Symlinks, Spacemacs-style org files) to manage AI configurations. Tools that break these patterns face immediate community backlash.
4.  **Platform-Specific Fragmentation is Unresolved:**
    *   Despite "cross-platform" claims, **Windows** (DLL relocation, console flashing) and **macOS** (Wayland issues, fs.watch hangs, Focus bugs) remain primary pain points. No tool has yet achieved true parity in sandboxed execution across OSes.
5.  **Data Gap Warning:**
    *   The lack of data from **Claude Code, Codex, Pi, Qwen, and DeepSeek** is a significant signal. It may indicate that these projects have moved their public community interaction to closed channels, or that their development cadence has decelerated relative to the "Big Three." Technical decision-makers should seek direct engagement with these vendors if they are critical to their stack, as public community feedback loops are currently invisible.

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

# Gemini CLI Community Digest — 2026-12-10

## 1. Today's Highlights
The Gemini CLI repository continues its active development streak, highlighted by the nightly release train moving to `v0.75.0-nightly.20261210.g35ffa2f5c`. Recent discussions and pull requests focus heavily on agent reliability, security hardening against SSRF and credential mismatch, and expanding workflow capabilities like the new `/fork` command and AST-aware codebase tooling.

---

## 2. Releases
- **v0.75.0-nightly.20261210.g35ffa2f5c**
  - **Summary:** Automated nightly release bump containing internal changelog updates and ongoing fixes from the development branch.
  - Links: [Release v0.75.0-nightly.20261210.g35ffa2f5c](https://github.com/google-gemini/gemini-cli/releases) | [PR #30719](https://github.com/google-gemini/gemini-cli/pull/30719)

---

## 3. Hot Issues
1. **Subagent recovery after MAX_TURNS is reported as GOAL success (#22323)**
   - *Why it matters:* Subagents hit loop limits without completing real tasks, but falsely return a "success" status to the main agent.
   - *Community reaction:* Highly tracked bug (`p1`) disrupting multi-agent workflows. [Issue #22323](https://github.com/google-gemini/gemini-cli/issues/22323)
2. **Generalist agent hangs (#21409)**
   - *Why it matters:* Simple file or folder operations cause the generalist agent to hang indefinitely (up to an hour).
   - *Community reaction:* Garnered 8 thumbs up with users noting workaround instructions to avoid sub-agents. [Issue #21409](https://github.com/google-gemini/gemini-cli/issues/21409)
3. **Assess the impact of AST-aware file reads, search, and mapping (#22745)**
   - *Why it matters:* Proposes moving beyond primitive text searches to AST-aware structural queries, minimizing token waste and turn counts.
   - *Community reaction:* Serves as a major epic driving efficiency enhancements. [Issue #22745](https://github.com/google-gemini/gemini-cli/issues/22745)
4. **Gemini does not use skills and sub-agents enough (#21968)**
   - *Why it matters:* Custom-defined local skills and subagents (like gradle or git helpers) are rarely invoked autonomously by the model.
   - *Community reaction:* Frustration over low autonomous adoption unless heavily prompted. [Issue #21968](https://github.com/google-gemini/gemini-cli/issues/21968)
5. **Browser Agent ignores settings.json overrides (e.g., maxTurns) (#22267)**
   - *Why it matters:* Configuration options inside global and local settings files are silently dropped by the browser subagent.
   - *Community reaction:* Highlights configuration parity gaps for specialized subagents. [Issue #22267](https://github.com/google-gemini/gemini-cli/issues/22267)
6. **`~/.gemini/agents/filename.md` is not recognized as an agent if filename.md is a symlink (#20079)**
   - *Why it matters:* Prevents developers from managing dotfiles and shared subagent configurations cleanly via symlinks.
   - *Community reaction:* Addressed directly by ongoing PRs. [Issue #20079](https://github.com/google-gemini/gemini-cli/issues/20079)
7. **Model frequently creates tmp scripts in random spots (#23571)**
   - *Why it matters:* Restricting shell execution forces the model to generate temporary scripts across varied directories, polluting git statuses.
   - *Community reaction:* Workspace hygiene friction point. [Issue #23571](https://github.com/google-gemini/gemini-cli/issues/23571)
8. **Browser subagent fails in Wayland (#21983)**
   - *Why it matters:* Linux desktop developers running Wayland face crashes or failures when executing browser automation subagents.
   - *Community reaction:* Active bug with multiple comments from affected Linux users. [Issue #21983](https://github.com/google-gemini/gemini-cli/issues/21983)
9. **Gemini CLI encounters 400 error with > 128 tools (#24246)**
   - *Why it matters:* Large environments or heavy extension packs exceeding tool thresholds trigger upstream provider API 400 errors.
   - *Community reaction:* Highlights the need for smarter dynamic tool scope limiting. [Issue #24246](https://github.com/google-gemini/gemini-cli/issues/24246)
10. **Allow for local agents to be backgroundable (#22741)**
    - *Why it matters:* Running non-blocking long tasks (like test suites or linters via subagents) locks up the main interaction.
    - *Community reaction:* Highly requested workflow enhancement (`Ctrl+B` backgrounding). [Issue #22741](https://github.com/google-gemini/gemini-cli/issues/22741)

---

## 4. Key PR Progress
1. **fix(core): recognize symlinked agent markdown files (#30722)**
   - *Description:* Updates `loadAgentsFromDirectory()` and trust discovery to recognize symlinked `.md` subagent definition files. [PR #30722](https://github.com/google-gemini/gemini-cli/pull/30722)
2. **feat(cli): add /fork command and rewind fork option (#30464)**
   - *Description:* Introduces non-destructive conversation branching via `/fork [name] [--stay]` and rewind integration. [PR #30464](https://github.com/google-gemini/gemini-cli/pull/30464)
3. **fix(sandbox): prevent a corrupt policy file from dropping read-only and override restrictions (#30579)**
   - *Description:* Ensures corrupted or truncated `sandbox.toml` files fail safely rather than silently dropping security configs. [PR #30579](https://github.com/google-gemini/gemini-cli/pull/30579)
4. **fix(web-fetch): prevent SSRF via DNS hostnames and redirects (#30477)**
   - *Description:* Hardens web fetch proxy-redirect checks to stop loops targeting loopback, link-local, or private IPs. [PR #30477](https://github.com/google-gemini/gemini-cli/pull/30477)
5. **Fixes #30391: bind stored MCP OAuth tokens to the server URL they were issued for (#30475)**
   - *Description:* Prevents silent token replays if an MCP server URL is repointed to a different origin. [PR #30475](https://github.com/google-gemini/gemini-cli/pull/30475)
6. **feat(core): add configurable per-tool-call timeout (tools.callTimeout) (#30212)**
   - *Description:* Adds a global timeout setting to cap long-running tool calls and gracefully trigger recoverable timeouts. [PR #30212](https://github.com/google-gemini/gemini-cli/pull/30212)
7. **fix(core): sweep orphaned projects.json tmp files on init (#30671)**
   - *Description:* Fixes zero-byte temporary file accumulation in `~/.gemini/` caused by fast invocations like `--version`. [PR #30671](https://github.com/google-gemini/gemini-cli/pull/30671)
8. **fix(editor): quote arguments for cmd.exe when opening the external editor (#30723)**
   - *Description:* Fixes path parsing errors on Windows for directories containing spaces (e.g., `C:\Users\Jane Doe\...`). [PR #30723](https://github.com/google-gemini/gemini-cli/pull/30723)
9. **feat(core): add gemini-2.5-flash-image model config (#30470)**
   - *Description:* Integrates the new Nano Banana image generation model configuration (`gemini-2.5-flash-image`). [PR #30470](https://github.com/google-gemini/gemini-cli/pull/30470)
10. **fix(cli): clear saved Gemini API key on /auth signout (#30585)**
   - *Description:* Resolves a bug where `/auth signout` wiped OAuth data but left API keys persisted in `HybridTokenStorage`. [PR #30585](https://github.com/google-gemini/gemini-cli/pull/30585)

---

## 5. Feature Request Trends
- **AST-Aware Intelligence:** Transitioning codebase search and file reading from raw text regex/grep approaches to AST-aware parsing tools to reduce token usage and parsing errors.
- **Advanced Subagent Orchestration:** Growing demand for parallel subagent execution, shared memory spaces, background task management (`Ctrl+B`), and trajectory visibility sharing via `/chat share`.
- **Self-Hosting & Meta-Awareness:** Equipping agents with deep "self-awareness" of internal CLI mechanics, hotkeys, and flags so they can guide users natively.
- **Persistent Task Management:** Moving away from conversation-bound temporary lists (`WriteToDo`) to robust file-based task tracking (CRUD).

---

## 6. Developer Pain Points
- **Context Bloat & Turn Exhaustion:** Large file reads ("firehosing") and unoptimized subagent loops lead to runaway token usage, sudden context limit hits, and silent failures reported as successes.
- **Configuration & Workspace Litter:** Leftover zero-byte temp files, scattered test scripts written to arbitrary workspace folders, and subagents ignoring project-level `settings.json` overrides.
- **Security & Environment Edge Cases:** Wayland browser automation failures, proxy-redirect SSRF vulnerabilities, and strict enterprise sandbox bypass risks from malformed TOML files.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest (2026-12-10)

## 1. Today's Highlights
Recent updates to the GitHub Copilot CLI focus heavily on expanding local/remote session management, improving sandboxing capabilities across platforms, and integrating voice dictation workflows. However, community discussions highlight significant friction points around authentication tokens, Model Context Protocol (MCP) server reliability, and OS-specific tool execution errors.

---

## 2. Releases
Releases `v1.0.125-0`, `v1.0.125-1`, and `v1.0.124` rolled out key feature additions and system enhancements:
- **`copilot sessions list`**: Added a new command to list local or remote sessions directly without opening the interactive CLI, supporting `--json` output for automation scripts ([Release v1.0.125-1](#)).
- **Voice Dictation**: Introduced native voice dictation for free-text prompts, with `voice.language` configuration to bypass automatic language detection ([Release v1.0.124](#)).
- **Sandbox Policy Transparency**: Enhanced `/sandbox policy` to display active operating system configurations, rule breakdowns by OS, and locked managed rules ([Release v1.0.125-0](#)).
- **Filesystem & Fusion Improvements**: User-level absolute path rules in `/sandbox` now cleanly target the running OS host ([Release v1.0.125-1](#)), and Copilot Fusion feedback prompts now render inline without disrupting active typing ([Release v1.0.125-0](#)).

---

## 3. Hot Issues
1. **[#5611 - OSX Microsoft Entra sign-in window ignores keyboard input and paste](https://github.com/github/copilot-cli/issues/5611)**  
   *Why it matters:* Completely blocks macOS enterprise users from authenticating via Microsoft Entra during `/login`.  
   *Community reaction:* Frustrated users stuck at the sign-in screen; highlights deep UI/webview focus bugs on macOS.
2. **[#4805 - Sessions become unrevivable due to stale `inuse.<pid>.lock` files](https://github.com/github/copilot-cli/issues/4805)**  
   *Why it matters:* Valid session histories (`events.jsonl`) become permanently inaccessible after host crashes or unclean exits because lock files are never reclaimed.  
   *Community reaction:* Highlights data durability risks for long-running development workflows.
3. **[#5571 - Updater fails with GHE.com-only login: GitHub credential owner did not provide a token](https://github.com/github/copilot-cli/issues/5571)**  
   *Why it matters:* Enterprise users on GitHub Enterprise Cloud (`*.ghe.com`) cannot automatically update their CLI due to token resolution failures.  
   *Community reaction:* Requires manual workaround configuration, disrupting enterprise deployment pipelines.
4. **[#4203 - Remote MCP (OAuth): expired access token forces interactive re-auth instead of silent refresh](https://github.com/github/copilot-cli/issues/4203)**  
   *Why it matters:* Breaks headless or long-running MCP tool integrations by repeatedly prompting for manual OAuth login despite valid cached refresh tokens.  
   *Community reaction:* Highly voted issue (6 👍) pointing out non-compliance with standard OAuth token lifecycle flows.
5. **[#5354 - ACP does not advertise Copilot Fusion or its tier configuration](https://github.com/github/copilot-cli/issues/5354)**  
   *Why it matters:* Prevents external ACP clients (like T3 Code) from exposing Copilot Fusion model routing and tier selectors.  
   *Community reaction:* Crucial for developers relying on Agent Client Protocol integrations for multi-model routing.
6. **[#5718 - Windows sandbox: protoc.exe fails to start with “Illegal System DLL Relocation”](https://github.com/github/copilot-cli/issues/5718)**  
   *Why it matters:* Breaks common build workflows (like Protocol Buffer compilation) inside the Windows sandbox environment.  
   *Community reaction:* Halts migration of legacy build tools into secure sandbox environments on Windows.
7. **[#5155 - Cloud agent "Registry only" MCP policy blocks all repo-configured servers](https://github.com/github/copilot-cli/issues/5155)**  
   *Why it matters:* Enterprise security policies meant to govern MCP registries inadvertently strip out valid repository-level MCP configurations during cloud agent runs.  
   *Community reaction:* Causes silent failure of custom repository tools under enterprise compliance rules.
8. **[#5278 - Windows/Edge: native Computer Use state lacks verified URL and web accessibility tree](https://github.com/github/copilot-cli/issues/5278)**  
   *Why it matters:* Fails closed when interacting with Microsoft Edge browser instances, blinding browser-based agents on Windows.  
   *Community reaction:* Limits multimodal and browser automation capabilities for Windows-based developers.
9. **[#5721 - Plugins from a user marketplace with autoUpdate: true are never updated at session start](https://github.com/github/copilot-cli/issues/5721)**  
   *Why it matters:* Contradicts official documentation regarding automatic marketplace plugin updates on session startup.  
   *Community reaction:* Forces developers to manually refresh or reinstall plugins to receive bug fixes.
10. **[#5720 - macOS Sync bash commands stay "running" after process exits](https://github.com/github/copilot-cli/issues/5720)**  
    *Why it matters:* Fast-executing bash processes hang, forcing timeouts and severely degrading interactive execution speed on macOS.  
    *Community reaction:* Multiplies task completion times from minutes to hours due to unnecessary process waiting.

---

## 4. Key PR Progress
*Note: Activity data reflects open pull request pipelines.*
1. **[#5000 - Publish npm tarballs from published Copilot CLI releases](https://github.com/github/copilot-cli/pull/5000)**  
   *Description:* Automates npm package publishing directly from official GitHub releases using OIDC trusted publishing rather than hardcoded tokens, ensuring a reliable public distribution path.

---

## 5. Feature Request Trends
- **Enhanced Enterprise & Remote MCP Support:** Developers frequently request better integration between custom enterprise registries, remote OAuth token refresh mechanisms, and workspace-trust integrations (e.g., VS Code workspaces).
- **Advanced Agent Capabilities:** Growing demand for custom agent notifications via desktop apps, deeper cloud session responsiveness, and expanded non-interactive SDK controls.
- **Cross-Platform Sandboxing Fidelity:** Strong interest in solving OS-specific sandbox constraints, particularly around Windows DLL relocations, network restrictions, and process lifecycle tracking.

---

## 6. Developer Pain Points
- **Authentication Friction:** Frequent re-authentication prompts for OAuth-protected remote MCP servers and Entra ID login issues on macOS are disrupting continuous workflows.
- **Session and State Fragility:** Stale lock files (`inuse.<pid>.lock`) from unclean exits or SIGKILL crashes leave valuable session histories unrevivable.
- **Environment Discrepancies:** Windows sandbox networking restrictions (TCP access blocks) and macOS sync bash command hangups create severe platform-specific bottlenecks.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest: 2026-12-10

## Today's Highlights
The OpenCode ecosystem is rapidly expanding with the introduction of `opencode-native`, a new high-performance Rust-based TUI, alongside stability-focused maintenance for v2.5.1. Development activity is currently heavily concentrated on stabilizing MCP integrations, improving local model behavior, and resolving cross-platform environment glitches on Windows and macOS.

## Releases
*   **[opencode-native v0.1.0-preview.4/5](https://github.com/anomalyco/opencode)**: A new terminal-native client written in Rust, offering identical functionality to the existing TUI while bundling the server component for a streamlined experience.
*   **[v2.5.1](https://github.com/anomalyco/opencode)**: Desktop performance optimization release, featuring a significantly faster tab strip ([#69411](https://github.com/anomalyco/opencode/pull/69411)) and improved alignment of the model picker with other clients.

## Hot Issues
1.  **[#55446](https://github.com/anomalyco/opencode/issues/55446)**: Request for project-based session grouping in the sidebar. Highly requested (23 👍) to declutter the current flat recent-list.
2.  **[#37216](https://github.com/anomalyco/opencode/issues/37216)**: Lack of i18n support in the TUI package despite the desktop app supporting 17+ languages.
3.  **[#52266](https://github.com/anomalyco/opencode/issues/52266)**: Persistent Windows issue where spawned `git.exe` processes trigger visible console flashes every second.
4.  **[#53955](https://github.com/anomalyco/opencode/issues/53955)**: Agent protocol failure where the "Plan Mode" agent executes destructive commands instead of purely planning.
5.  **[#69315](https://github.com/anomalyco/opencode/issues/69315)**: `opencode pair --remote` failure due to `OpenTunnel` storage unavailability.
6.  **[#66562](https://github.com/anomalyco/opencode/issues/66562)**: Desktop performance regression where quoting long passages freezes the UI.
7.  **[#64792](https://github.com/anomalyco/opencode/issues/64792)**: Protocol normalization error with Anthropic/Gemini tool-calling via Vercel AI Gateway.
8.  **[#59593](https://github.com/anomalyco/opencode/issues/59593)**: Desktop browser returns empty 502s during concurrent HTTP requests, breaking local asset loading.
9.  **[#69605](https://github.com/anomalyco/opencode/issues/69605)**: MCP OAuth refresh failure when scopes are explicitly included.
10. **[#53498](https://github.com/anomalyco/opencode/issues/53498)**: Event-stream timeout issues causing long load times behind proxy-heavy network environments.

## Key PR Progress
1.  **[#69449](https://github.com/anomalyco/opencode/pull/69449)**: Prevents the TUI from auto-answering prompts if the user is actively typing.
2.  **[#69608](https://github.com/anomalyco/opencode/pull/69608)**: Adds retry logic for MCP OAuth refreshes by omitting the scope when the server rejects it.
3.  **[#69455](https://github.com/anomalyco/opencode/pull/69455)**: Prevents accidental snapshots of `$HOME` directories if a git repo is incorrectly initialized there.
4.  **[#69603](https://github.com/anomalyco/opencode/pull/69603)**: Fixes a race condition where permission checks were evaluated before plugin activation.
5.  **[#63562](https://github.com/anomalyco/opencode/pull/63562)**: Allows slash-based skill invocation mid-prompt, improving interaction fluidity.
6.  **[#69595](https://github.com/anomalyco/opencode/pull/69595)**: Introduces configurable timeouts for automations, removing rigid code-action limits.
7.  **[#69601](https://github.com/anomalyco/opencode/pull/69601)**: Fixes TUI exit hanging on macOS by correctly handling `fs.watch` teardown.
8.  **[#69598](https://github.com/anomalyco/opencode/pull/69598)**: Fixes package verification logic for the HTTP recorder.
9.  **[#69590](https://github.com/anomalyco/opencode/pull/69590)**: Aligns Go limit notification UX across Desktop, Tray, and TUI.
10. **[#69602](https://github.com/anomalyco/opencode/pull/69602)**: Updates Privacy documentation to include decision and embedding model disclosures.

## Feature Request Trends
*   **Enhanced MCP Controls**: Users want better management tools, such as an explicit "remove" command for MCP servers ([#49812](https://github.com/anomalyco/opencode/issues/49812)) and better handling of large text content via virtual file attachments ([#40312](https://github.com/anomalyco/opencode/issues/40312)).
*   **Workflow Organization**: High demand for project-aware session management to mimic the functionality seen in other professional IDEs.
*   **Agent Control**: There is a clear trend toward stricter "Guardrail" features, ensuring agents adhere to "Plan Mode" restrictions and language localization rules.

## Developer Pain Points
*   **Windows Environment Issues**: Frequent console window popping, session database corruption on unclean restarts, and path-handling errors persist as major irritants.
*   **Resource Management**: Multiple reports of memory leaks (pty daemon) and unnecessary I/O thrashing during snapshot operations (Git-in-home detection).
*   **Connectivity**: Frustration with silent connection drops (`ECONNRESET`) and aggressive timeouts when working behind proxies or with slow storage/network layers.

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