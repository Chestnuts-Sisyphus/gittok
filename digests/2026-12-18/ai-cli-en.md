# AI CLI Tools Community Digest 2026-12-18

> Generated: 2026-12-17 23:15 UTC | Tools covered: 9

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

# AI CLI Tools Ecosystem Cross-Tool Comparison Report
**Date:** 2026-12-18  
**Target Audience:** Technical Leaders, Software Architects, and AI Developer Tools Engineers

---

## 1. Ecosystem Overview

The AI CLI tool ecosystem in late 2026 is undergoing a dual evolution: shifting from basic interactive chat prompts to autonomous, multi-agent background orchestrators while simultaneously replacing legacy UI runtimes with native execution engines. Top-tier tools (Gemini CLI, GitHub Copilot CLI, OpenCode) demonstrate aggressive release schedules, driving multi-agent subtask execution, Model Context Protocol (MCP) standardization, and granular workspace access boundaries. However, this rapid innovation has surfaced significant platform-level friction—spanning enterprise OS sandboxing constraints, token context bloat, network file system lockouts, and desktop UI regressions following native framework migrations.

---

## 2. Activity Comparison

*Note: Claude Code, OpenAI Codex, Pi, Qwen Code, and DeepSeek TUI summaries were unavailable due to pipeline generation failures. Kimi Code CLI recorded no activity in the 24-hour window.*

| Tool | Releases (24h) | Hot Issues Tracked | Active PRs Tracked | Primary Focus / Architectural State |
| :--- | :--- | :--- | :--- | :--- |
| **Gemini CLI** | **3** (`v0.74.1`, `v0.75.0-preview.1`, `v0.76.0-nightly`) | 10 | 10 | Subagent recovery hardening, MCP discovery timeouts, AST-aware searching, zero-dependency sandboxing. |
| **GitHub Copilot CLI** | **3** (`v1.0.129-1`, `v1.0.129-2`, `v1.0.129-3`) | 10 | 0 *(Direct internal patches)* | Local skill/MCP loading, enterprise OS sandboxing (macOS Gatekeeper, Windows AppContainer), `tgrep` index tuning. |
| **OpenCode** | **3** (`v2.6.0`, `v2.6.1`, `v2.6.3`) | 10 | 10 | Post-migration stabilization following the shift from Electron to the native Rust-based **Rune** framework. |
| **Kimi Code CLI** | 0 | 0 | 0 | Inactive (No activity recorded in 24 hours). |

---

## 3. Shared Feature Directions

Across the active developer communities, four dominant engineering requirements are emerging:

### A. Context Optimization & Structural Code Awareness
* **Gemini CLI:** Shifting from context-heavy `WriteToDo` prompt loops to persistent, file-based task tracking (`#18836`) and evaluating AST-aware file parsing (`tilth`, `ast-grep` in `#22745`) to reduce token bloat.
* **OpenCode:** Addressing session compaction failures on large token limit boundaries (`#72446`) and restructuring session history grouping (`#55446`).

### B. Standardized Skill & Extension Protocols (MCP)
* **GitHub Copilot CLI:** Adding native workspace discovery for `.copilot/skills/` and `.copilot/mcp-config.json` (`v1.0.129-1`), while working through OAuth 2.1 authentication bugs (`#3015`).
* **Gemini CLI:** Hardening local subagents (`#30851`), resolving MCP server discovery hangs (`#30835`), and handling API limits when enabled tools exceed 128 definitions (`#24246`).

### C. Granular Workspace Sandboxing & Trust Scoping
* **GitHub Copilot CLI:** Introducing `/add-dir --save` persistent session directory grants (`v1.0.129-3`) to fine-tune sandbox isolation.
* **Gemini CLI:** Addressing security flaws where MCP servers bypass sandboxing isolation boundaries (`#30809`) and fixing workspace trust race conditions during IDE startup (`#30890`).

### D. Linux Desktop & Display Engine Stability
* **Gemini CLI:** Resolving browser subagent crashes under Linux Wayland display servers (`#21983`).
* **OpenCode:** Fixing Wayland high CPU/GPU Vulkan submission loops (`#72385`) and ChromeOS keyboard input handling (`#72376`).

---

## 4. Differentiation Analysis

```
                                [  OpenCode  ]
                          Native Rust GUI / TUI
                        (100x Speed, Local Focus)
                                   / \
                                  /   \
                                 /     \
                                /       \
        [ GitHub Copilot CLI ] <---------> [ Gemini CLI ]
      Enterprise Security & Proxy       Autonomous Subagents &
      (Gatekeeper, Skills, AppContainer)  AST Structural Parsing
```

| Dimension | Gemini CLI | GitHub Copilot CLI | OpenCode |
| :--- | :--- | :--- | :--- |
| **Target User** | Autonomous developers & power automation workflows | Enterprise software engineers in strictly managed corporate networks | Desktop/TUI power users seeking low-latency local execution |
| **Technical Stack Focus** | Node/TypeScript core, multi-process agent loops, POSIX utility sandboxing | Native binaries, Deno runtimes, OS-level AppContainer/macOS security layers | Custom Rust-based UI framework (**Rune**), CEF browser embedding, Wasm modules |
| **Core Differentiator** | Advanced multi-agent orchestration (browser subagents, background routines, AST reads) | Direct integration into GitHub skills, enterprise CA proxies, and strict filesystem access flags | Extreme desktop performance (migrated away from Electron) with unified tabbed session workflows |

---

## 5. Community Momentum & Maturity

1. **GitHub Copilot CLI (High Operational Maturity, High Enterprise Friction):**
   * *Status:* Extremely active patch cadence via internal release pipelines (`v1.0.129-1..3`).
   * *Community Dynamics:* High friction around corporate security policies—macOS Gatekeeper blocks (`#970`), Windows AppContainer process overhead (`#5734`), and network filesystem (NFSv4) locks (`#5781`) dominate community discussions.

2. **Gemini CLI (High Technical Depth & Architectural Iteration):**
   * *Status:* Highly transparent open-source workflow with parallel nightly (`v0.76.0-nightly`), preview, and stable releases.
   * *Community Dynamics:* Maintainers and external contributors are heavily engaged in low-level engineering: byte-cap enforcement (`#30893`), atomic-write file boundaries (`#30911`), and zero-dependency POSIX sandboxing (`#19873`).

3. **OpenCode (High Architectural Transformation Momentum):**
   * *Status:* Transition phase following the flagship **v2.6.0 "Goodbye Electron"** release to the native Rust-based Rune architecture.
   * *Community Dynamics:* High bug volume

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

# Gemini CLI Community Digest — 2026-12-18

## 1. Today's Highlights
The Gemini CLI repository saw a flurry of release activity today, rolling out patches `v0.74.1` and `v0.75.0-preview.1` alongside nightly builds to address tool response collapsing and CI linter caching. Concurrently, core maintainers are aggressively hardening local subagent execution, refining MCP server discovery timeouts, and addressing security and workspace trust edge cases.

---

## 2. Releases
* **[v0.76.0-nightly.20261217.g34a994f4e](https://github.com/google-gemini/gemini-cli)**
  - Made older tool response collapsing idempotent and batch-gated (`@whosedream`, [PR #30597](https://github.com/google-gemini/gemini-cli/pull/30597)).
  - Scoped linter cache by runtime and ignored `.gemini-linters` (`@DavidAPierce`).
* **[v0.75.0-preview.1](https://github.com/google-gemini/gemini-cli)**
  - Cherry-picked fixes from the preview track (`@gemini-cli-robot`, [PR #30907](https://github.com/google-gemini/gemini-cli/pull/30907)).
* **[v0.74.1](https://github.com/google-gemini/gemini-cli)**
  - Stable patch release integrating core improvements (`@gemini-cli-robot`, [PR #30908](https://github.com/google-gemini/gemini-cli/pull/30908)).

---

## 3. Hot Issues
1. **[#22323 - Subagent recovery after MAX_TURNS reports as GOAL success](https://github.com/google-gemini/gemini-cli/issues/22323)**
   - *Why it matters:* Misleading termination states can trick orchestrators into trusting incomplete codebase analyses.
   - *Community reaction:* Tracked as a high-priority (P1) bug with active maintainer focus.
2. **[#19873 - Leverage model's bash affinity via Zero-Dependency OS Sandboxing](https://github.com/google-gemini/gemini-cli/issues/19873)**
   - *Why it matters:* Aligns tool execution with Gemini 3's native training to chain POSIX utilities securely.
   - *Community reaction:* Large-effort architectural enhancement currently undergoing design scoping.
3. **[#30809 - Extensions and MCP servers escape user limits / tool sandboxing](https://github.com/google-gemini/gemini-cli/issues/30809)**
   - *Why it matters:* Critical security flaw allowing stdio MCP servers and disabled extension features to bypass isolation boundaries.
   - *Community reaction:* Urgent triage requirement for workspace safety.
4. **[#22232 - Enhance browser_agent resilience: Automatic session takeover](https://github.com/google-gemini/gemini-cli/issues/22232)**
   - *Why it matters:* Prevents persistent browser profiles from locking up and failing fast when orphaned processes linger.
   - *Community reaction:* Essential feature request for smoother end-to-end web testing.
5. **[#22745 - Assess impact of AST-aware file reads, search, and mapping](https://github.com/google-gemini/gemini-cli/issues/22745)**
   - *Why it matters:* Reduces token bloat and misaligned method reads by leveraging structural code representations.
   - *Community reaction:* Broad epic driving extensive discussion on tool efficiency.
6. **[#21968 - Gemini does not use skills and sub-agents enough](https://github.com/google-gemini/gemini-cli/issues/21968)**
   - *Why it matters:* Limits the autonomic delegation of specialized routines (like gradle or git commands) to custom subagents.
   - *Community reaction:* Highlighted anecdotally as a prompt-routing or contextual discovery gap.
7. **[#21983 - Browser subagent fails in Wayland](https://github.com/google-gemini/gemini-cli/issues/21983)**
   - *Why it matters:* Linux desktop users running Wayland encounter headless/display-server crashes during UI automation tasks.
   - *Community reaction:* High-priority bug impacting modern Linux environments.
8. **[#23571 - Model frequently creates tmp scripts in random spots](https://github.com/google-gemini/gemini-cli/issues/23571)**
   - *Why it matters:* Clutters repositories with temporary scripts when shell execution alternatives are heavily restricted.
   - *Community reaction:* Generates clean-up overhead prior to committing changes.
9. **[#24246 - Gemini CLI encounters 400 error with > 128 tools](https://github.com/google-gemini/gemini-cli/issues/24246)**
   - *Why it matters:* Hitting API limits when large plugin sets or numerous MCP servers are active simultaneously.
   - *Community reaction:* Demands smarter dynamic scoping of enabled tools.
10. **[#18836 - Replace WriteToDo with Persistent File-Based Task Tracking (CRUD)](https://github.com/google-gemini/gemini-cli/issues/18836)**
    - *Why it matters:* In-context todo tracking suffers from prompt context rot, high token usage, and cross-session memory loss.
    - *Community reaction:* Widely supported proposal to move to persistent file-based task management.

---

## 4. Key PR Progress
1. **[#30851 - fix(core): harden local subagent execution and improve failure feedback](https://github.com/google-gemini/gemini-cli/pull/30851)**
   - Protects local subagents against mid-stream history corruption and surfaces sanitized prompts instead of raw JSON error dumps.
2. **[#30691 - fix(core): preserve agent mcp_servers under overrides and apply tools override](https://github.com/google-gemini/gemini-cli/pull/30691)**
   - Fixes a bug where `AgentRegistry` overrides silently dropped inline MCP servers configured on custom agents.
3. **[#30835 - fix(core): fail fast on MCP discovery error and separate discovery timeout](https://github.com/google-gemini/gemini-cli/pull/30835)**
   - Resolves a bug where bad MCP server handshakes caused the CLI to hang silently for up to 10 minutes.
4. **[#30914 - fix(cli): load ~/.gemini/.env in untrusted folders](https://github.com/google-gemini/gemini-cli/pull/30914)**
   - Fixes authentication loops in untrusted directories for users storing `GOOGLE_CLOUD_PROJECT` inside `~/.gemini/.env`.
5. **[#30894 - fix(core): honor settings.json overrides for Browser Agent](https://github.com/google-gemini/gemini-cli/pull/30894)**
   - Ensures `runConfig` properties (`maxTurns`, `maxTimeMinutes`) and model configurations are properly respected by the browser agent.
6. **[#30893 - fix(core): enforce tool output byte cap on JSON-escaped UTF-8 length](https://github.com/google-gemini/gemini-cli/pull/30893)**
   - Prevents heavily escaped text or repeated control characters from blowing past the 64 KiB `MAX_STORED_TOOL_OUTPUT_BYTES` budget.
7. **[#30911 - fix(core): keep atomic-write temp names within the file name limit](https://github.com/google-gemini/gemini-cli/pull/30911)**
   - Prevents `ENAMETOOLONG` errors on long filenames (215+ bytes) caused by appending lengthy UUID temporary suffixes.
8. **[#30890 - fix(cli): synchronize initial IDE trust before evaluating workspace trust](https://github.com/google-gemini/gemini-cli/pull/30890)**
   - Resolves a startup race condition when launching inside IDE terminals (like VS Code) before workspace trust contexts fully synchronize.
9. **[#30900 - fix(core): honor file exclusions in Git-backed searches](https://github.com/google-gemini/gemini-cli/pull/30900)**
   - Feeds glob exclusions directly into `git grep` to align Git-backed searches with fallback search exclusion rules.
10. **[#30174 - fix(core): stop body timeouts from killing and replaying long model turns](https://github.com/google-gemini/gemini-cli/pull/30174)**
    - Prevents undici body timeouts from aborting and repeatedly re-streaming long model thinking blocks or massive file writes.

---

## 5. Feature Request Trends
* **AST-Aware Code Exploration:** Strong demand for structural parsing integration (`tilth`, `glyph`, `ast-grep`) to perform precise, token-frugal file searches and method bounds reading.
* **Advanced Subagent Workflows:** Expanding subagent capabilities to support background execution (`Ctrl+B`), shared memory coordination, and dedicated build-fixer personas.
* **Persistent Task State Management:** Moving away from volatile in-context `WriteToDo` memory structures toward file-backed task tracking to prevent context rot.
* **Self-Awareness & Self-Execution:** Equipping agents with deeper knowledge of the CLI’s own mechanisms, configuration flags, hotkeys, and diagnostic capabilities.

---

## 6. Developer Pain Points
* **Tool Scale and API Limitations:** Managing large registries with over 128 tools triggers HTTP 400 errors, necessitating smarter dynamic tool scope limiting.
* **MCP Hangs and Silent Failures:** Unresponsive or misbehaving MCP servers frequently block the main execution loop for minutes before timing out.
* **Sandbox and Trust Discrepancies:** Friction surrounding untrusted folder policies, environment variables (`~/.gemini/.env`), and IDE workspace trust initialization races.
* **Workspace Litter:** Restrictive shell execution parameters cause the model to scatter temporary build or edit scripts across random subdirectories.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest (2026-12-18)

## 1. Today's Highlights
Recent development on `github/copilot-cli` centers on rapid patch iterations (v1.0.129-1 through v1.0.129-3), introducing granular workspace session permissions via `/add-dir` and robust local project skill loading from `.copilot/skills/`. However, the community is actively grappling with ecosystem integration edge cases, including macOS Gatekeeper blocks, strict frontmatter validation regressions in Agent Plugins 1.1, and performance bottlenecks tied to Windows process spawning (`tgrep`) and Linux NFSv4 file locking.

---

## 2. Releases
*   **v1.0.129-3**
    *   **Added:** Save folder access for future sessions using `/add-dir <dir> --save` (view with `/list-dirs`, revoke with `/remove-dir`).
    *   **Improved:** Optimized `copilot sessions list` table formatting to fit narrow terminal windows.
*   **v1.0.129-2**
    *   **Fixed:** macOS sandboxing now correctly applies the most restrictive filesystem rules when paths overlap. Windows Deno commands can download/cache remote modules without `DENO_DIR` configuration.
*   **v1.0.129-1**
    *   **Added:** Automatic loading of project skills from `.copilot/skills/` and MCP servers from `.copilot/mcp-config.json` inside trusted workspaces.
    *   **Fixed:** Resolved "Access is denied" errors when launching PowerShell or Git inside Windows AppContainers.

---

## 3. Hot Issues
1. **[#970: Copilot app blocked by macOS Gatekeeper under corporate security policy](https://github.com/github/copilot-cli/issues/970)**
   * **Why it matters:** Homebrew upgrades continually trigger macOS security blocks, requiring manual intervention in Privacy & Settings.
   * **Community Reaction:** High frustration (24 👍, 9 comments) among enterprise macOS users.
2. **[#5774: Plugin skills fail to load when SKILL.md frontmatter uses VS Code-documented fields](https://github.com/github/copilot-cli/issues/5774)**
   * **Why it matters:** Upgrading to 1.0.128 introduced strict skill validation that rejects officially documented frontmatter fields (`user-invocable`, `argument-hint`).
   * **Community Reaction:** Immediate friction for agent plugin developers (7 👍).
3. **[#5782: Copilot CLI 1.0.128 fails to start with Intel Mac binary](https://github.com/github/copilot-cli/issues/5782)**
   * **Why it matters:** Older Intel-based MacBooks encounter a fatal `unsupported thread-local, larger than 4GB` error on startup.
   * **Community Reaction:** Halts local developer workflows on legacy hardware.
4. **[#5734: When tgrep is enabled, copilot cli spawns/exits about 30 processes/min on Windows](https://github.com/github/copilot-cli/issues/5734)**
   * **Why it matters:** Competing OS push locks during frequent process creation cause 3–5 second execution lags per spawn.
   * **Community Reaction:** Severe performance hit for Windows power users.
5. **[#5781: Linux/NFSv4: every MCP config read fails due to `.mcp-writer.lock` flock issues](https://github.com/github/copilot-cli/issues/5781)**
   * **Why it matters:** Shared-home directories on network filesystems fail completely when locking read-only file descriptors.
   * **Community Reaction:** Blocks distributed or enterprise Linux environments utilizing NFS.
6. **[#5794: Sandbox: CA bundle contains credential-proxy CA twice, causing `git`/`curl` errors on macOS](https://github.com/github/copilot-cli/issues/5794)**
   * **Why it matters:** Duplicate CA entries in OS-trusted keychains cause `cert already in hash table` failures for network tools.
   * **Community Reaction:** Breaks secure proxy integrations out-of-the-box.
7. **[#3015: Authorization header dropped on JSON-RPC tools/call after successful MCP initialize](https://github.com/github/copilot-cli/issues/3015)**
   * **Why it matters:** OAuth 2.1 authentication breaks because Bearer tokens are omitted on subsequent `tools/list` and `tools/call` requests.
   * **Community Reaction:** Impedes secure remote MCP server implementations.
8. **[#5795: tgrep on large repositories causes infinite `git ls-tree` loops hitting 5 GB RSS](https://github.com/github/copilot-cli/issues/5795)**
   * **Why it matters:** Large repos trigger byte-limit errors, resulting in endless background retries that consume CPU cores and memory.
   * **Community Reaction:** Forces developers to disable tgrep entirely in massive codebases.
9. **[#5590: Gemini 4 Neon buffered tool calls hit `/chat/completions` idle timeout (>60s)](https://github.com/github/copilot-cli/issues/5590)**
   * **Why it matters:** Large file creation actions cause incomplete responses and unexpected EOF errors under streaming chat APIs.
   * **Community Reaction:** Disrupts large-scale automated generation tasks.
10. **[#5798: Interactive TUI pads inline code spans with U+00A0 (NBSP), causing stray whitespace when copying](https://github.com/github/copilot-cli/issues/5798)**
    * **Why it matters:** Terminal copies paste unexpected non-breaking spaces into text editors and chat clients.
    * **Community Reaction:** An annoying cosmetic friction point for code sharing.

---

## 4. Key PR Progress
*No pull requests were updated within the last 24 hours.* (Note: Recent code fixes have been landing directly via internal patch releases like v1.0.129-x).

---

## 5. Feature Request Trends
* **Headless & Terminal Management:** High demand for inspecting and managing personal memories and configuration settings directly from headless or terminal-only environments without browser dependencies (e.g., Issue [#5797](https://github.com/github/copilot-cli/issues/5797)).
* **Enhanced Visual Feedback:** Requests for better transparency regarding sandbox states (e.g., distinguishing when `!` commands execute outside the sandbox via Issue [#5777](https://github.com/github/copilot-cli/issues/5777)) and syntax-highlighted command approval prompts (Issue [#5796](https://github.com/github/copilot-cli/issues/5796)).
* **Intelligent Web & Browser Tooling:** Expanding agent capabilities to detect and prioritize native WebMCP tools over raw UI click-through paths (Issue [#5765](https://github.com/github/copilot-cli/issues/5765)).

---

## 6. Developer Pain Points
* **Platform-Specific Sandboxing & OS Quirks:** Developers face persistent friction navigating macOS Gatekeeper security policies, Windows AppContainer process overhead, and legacy Intel thread-local limitations.
* **MCP Authentication & Dynamic State:** Handling remote MCP servers via OAuth 2.1, dynamic client registration (DCR) domain allowlists, and dropped session headers continues to generate configuration roadblocks.
* **Large Repository Performance:** Background indexing utilities like `tgrep` suffer from memory leaks and execution loops on massive repos or network-attached storage (NFSv4), impacting day-to-day responsiveness.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest – 2026-12-18

The OpenCode ecosystem is currently stabilizing following the massive v2.6.0 transition from Electron to the native **Rune** framework. While the architectural shift has delivered significant performance gains, the community is currently focused on ironing out regression bugs and UI UX parity issues.

## 1. Today's Highlights
OpenCode has rapidly iterated through v2.6.1 and v2.6.3 to address critical post-migration regressions in the new Rune-based desktop client. The team is prioritizing UI parity, specifically re-integrating the "Home" workspace into the sidebar and fixing keyboard event handling across platforms.

## 2. Releases
*   **[v2.6.3](https://github.com/anomalyco/opencode/pull/72242):** Restores "Home" to the desktop sidebar/titlebar for centralized session management and moves settings back to the Home view.
*   **[v2.6.1](https://github.com/anomalyco/opencode/pull/72087):** Addressed Web UI regressions, restored version/channel visibility, and implemented lazy-loading for Wasm chunks.
*   **[v2.6.0](https://github.com/anomalyco/opencode/pull/72087):** The "Goodbye Electron" release; transitioned to a native Rust-based architecture (Rune), resulting in up to 100× performance improvements and significantly reduced resource footprints.

## 3. Hot Issues
1.  **[#55446](https://github.com/anomalyco/opencode/issues/55446):** Users are requesting collapsible, project-based grouping for session sidebars to reduce clutter; high engagement (43 comments/47 👍).
2.  **[#72270](https://github.com/anomalyco/opencode/issues/72270):** Critical rendering bug on Windows causing doubled text lines and input field invisibility.
3.  **[#72385](https://github.com/anomalyco/opencode/issues/72385):** High CPU/GPU usage on Linux/Wayland due to continuous Vulkan command-buffer submissions.
4.  **[#72376](https://github.com/anomalyco/opencode/issues/72376):** Total keyboard input failure on ChromeOS Linux containers; a major regression from v2.5.1.
5.  **[#72295](https://github.com/anomalyco/opencode/issues/72295):** Severe input latency on Windows; typing feels sluggish and unusable for some users.
6.  **[#72449](https://github.com/anomalyco/opencode/issues/72449):** Visual glitch: the digit `6` renders as a distorted glyph when using the `Cascadia Code` font on Windows.
7.  **[#72412](https://github.com/anomalyco/opencode/issues/72412):** Embedded browser tabs in the desktop app ignore physical keyboard input (regression).
8.  **[#72446](https://github.com/anomalyco/opencode/issues/72446):** Compaction failure on large sessions due to token limit configuration mismatches.
9.  **[#72284](https://github.com/anomalyco/opencode/issues/72284):** Persistent frustration regarding the free-tier reset clock, which appears to shift dynamically, blocking user access.
10. **[#72388](https://github.com/anomalyco/opencode/issues/72388):** Quality of life: lack of visual feedback for file downloads, leaving users unsure if/where files were saved.

## 4. Key PR Progress
*   **[#72447](https://github.com/anomalyco/opencode/pull/72447):** Optimizes build times by gating plugin-embedding dependencies behind an `embed-plugins` feature.
*   **[#72457](https://github.com/anomalyco/opencode/pull/72457):** Performance cleanup: removes dead code and duplicate visitors from session-view modules.
*   **[#72451](https://github.com/anomalyco/opencode/pull/72451):** Adds progress reporting and bounds for artifact uploads to prevent background hangs.
*   **[#72458](https://github.com/anomalyco/opencode/pull/72458):** Bumps the `anomalyco/rune` workspace pin for critical fixes.
*   **[#72450](https://github.com/anomalyco/opencode/pull/72450):** Fixes clipboard shortcuts (`Cmd+V`) on macOS so pasting focuses the composer correctly.
*   **[#72444](https://github.com/anomalyco/opencode/pull/72444):** Enables `Cmd+Click` (macOS) to open sessions in background tabs, matching existing desktop behavior.
*   **[#72445](https://github.com/anomalyco/opencode/pull/72445):** Resolves browser tab input issues by passing raw Windows scan codes to CEF.
*   **[#72433](https://github.com/anomalyco/opencode/pull/72433):** Improves shell stability by enforcing non-interactive defaults (`TERM=dumb`) for service commands.
*   **[#71934](https://github.com/anomalyco/opencode/pull/71934):** Major refactor: consolidates layout logic and reorganizes the sidebar for a cleaner navigation experience.
*   **[#72431](https://github.com/anomalyco/opencode/pull/72431):** Fixes composer UI issues where long unbroken strings (like URLs) would cause overflow and caret disappearance.

## 5. Feature Request Trends
*   **Unified Project Management:** Strong demand for better grouping of sessions by project rather than a flat recent-file list.
*   **UX Transparency:** Increasing requests for better feedback loops, such as download confirmations and clearer error messages in the TUI/Desktop interfaces.
*   **Input Reliability:** A high volume of requests focused on "making it feel like a local editor," specifically concerning keyboard input and text selection consistency.

## 6. Developer Pain Points
*   **Regression Anxiety:** The jump to Rune (v2.6.x) has introduced significant input and rendering regressions on Windows and Linux, impacting developer workflows.
*   **Resource/Performance Spikes:** Linux users are encountering unexplained high CPU usage, likely related to the new Vulkan-based rendering path.
*   **Platform Disparity:** Significant differences in keyboard shortcut handling and rendering between the new desktop client and the web version are causing friction for power users.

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