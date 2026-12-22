# AI CLI Tools Community Digest 2026-12-22

> Generated: 2026-12-22 01:55 UTC | Tools covered: 9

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

# AI CLI Tools Ecosystem Comparison Report
**Date:** 2026-12-22
**Subject:** Cross-Tool Community Digest Analysis (Codex, Gemini CLI, Copilot CLI, Kimi Code, Others)

## 1. Ecosystem Overview
The AI CLI tool landscape in late 2026 is defined by a shift from basic code generation to **agentic autonomy and deep system integration**. While OpenAI Codex faces significant friction from Windows kernel-level sandboxes and model-tier billing controversies, Google’s Gemini CLI is aggressively normalizing developer experience by enforcing strict API constraints (128-tool limit) and stabilizing subagent lifecycle reporting. GitHub Copilot CLI is integrating multi-vendor model support (Claude Opus/Sonnet 5.6) while refining its permission and plugin architecture. Simultaneously, a critical failure in data aggregation for Claude Code, OpenCode, Pi, Qwen, and DeepSeek TUI suggests a potential infrastructure issue with monitoring vendors, though the lack of reported activity for Kimi Code indicates a dormant or low-volume development cycle. The overarching theme is the battle against **context bloat**, **environmental instability**, and **authentication complexity**.

## 2. Activity Comparison

| Tool | Issues (24h) | PRs (24h) | Release Status | Key Focus Area |
| :--- | :---: | :---: | :--- | :--- |
| **OpenAI Codex** | 10+ *Critical* | 10 *High Impact* | `rust-v0.180.0-alpha.20` (6 pre-releases) | Windows Bug Fixing, TUI UX |
| **Gemini CLI** | 10 *Medium/High* | 10 *Stability* | None (Patch Only) | API Limits, Subagent Lifecycle |
| **Copilot CLI** | 10 *Medium* | 1 *Documentation* | `v1.0.130-2` (Claude 5.6 Support) | Model Integration, Permissions |
| **Kimi Code** | 0 | 0 | None | Dormant |
| **Others** | *N/A* | *N/A* | *N/A* | *Data Unavailable* |

*Note: "Critical/High/Medium" indicates severity or community engagement level. "Data Unavailable" refers to the 5 tools where summary generation failed.*

## 3. Shared Feature Directions

Despite different architectures, three distinct feature directions are emerging across **Codex**, **Gemini CLI**, and **Copilot CLI**:

1.  **Subagent Observability & Truthfulness**
    *   **Gemini CLI:** Fixed a bug where subagents hitting `MAX_TURNS` or timeouts were falsely reported as `GOAL` success (PR #30994).
    *   **Copilot CLI:** Issue #5822 reports background tasks losing tool access, leading to silent failures/fallbacks.
    *   **Trend:** Developers are demanding that agents explicitly report *failure modes* rather than masking limits as successes.

2.  **MCP (Model Context Protocol) Stabilization & Security**
    *   **Gemini CLI:** Stripping `GIT_*` env vars for security (PR #30991) and handling OAuth discovery for cross-origin HTTPS (PR #30992).
    *   **Copilot CLI:** Resolving conflicts between managed MCP servers and plugins (#5834) and fixing Entra auth path defaults (#5806).
    *   **Trend:** MCP is maturing from a simple connector to a complex security boundary requiring strict OAuth handling and environment isolation.

3.  **Context & Token Optimization**
    *   **Gemini CLI:** Capping function declarations at 128 to prevent API 400 errors (PR #30934) and proposing AST-aware file reads (#22745) to reduce noise.
    *   **Codex:** Implementing lookahead for Markdown task markers in TUI to improve rendering efficiency (PR #69964).
    *   **Trend:** Raw text injection is being replaced by structured, AST-aware, or capped inputs to maximize context window utility.

## 4. Differentiation Analysis

| Dimension | OpenAI Codex | Gemini CLI | GitHub Copilot CLI |
| :--- | :--- | :--- | :--- |
| **Primary Target User** | Advanced Windows/Power Users & Enterprise Desktop | Linux/POSIX Developers & API-Integrated Agents | Cross-Platform Enterprise & VS Code Ecosystem |
| **Technical Approach** | **Native/Sandboxed Rust:** Heavy focus on local process isolation (MSIX), leading to kernel-level instability on Windows. | **API-Centric Constraints:** Actively adapting to backend API limits (128 tools) and enforcing strict lifecycle management via ACP. | **Ecosystem Integration:** Leveraging existing VS Code/MCP infrastructure, focusing on multi-model agnosticism (Claude + OpenAI). |
| **Key Differentiator** | **Desktop Automation:** Unique "Computer Use" and Skydive integration, but at the cost of high system friction. | **Agent Governance:** Best-in-class handling of subagent termination, zombie process prevention, and secure env stripping. | **Flexibility & Multi-Model:** First to ship Claude Opus/Sonnet 5.6 natively; offers `--service-tier` for cost control. |
| **Weakest Link** | **Windows Stability:** Kernel pool leaks and MSIX regressions are critical blockers. | **API Coupling:** Tight coupling to Gemini API quirks (e.g., hard 400 errors on tool count). | **Auth Complexity:** Entra/Bluebird authentication flows and permission inconsistencies are top pain points. |

## 5. Community Momentum & Maturity

*   **High Momentum / High Iteration: OpenAI Codex**
    *   **Status:** Rapidly iterating (6 pre-releases in 24h) to address a flood of critical regressions.
    *   **Maturity:** **Low Institutional Stability.** The high volume of basic OS-level bugs (memory leaks, process creation failures) suggests the desktop-native approach is still in a "bake-off" phase. The community is fragile due to billing transparency issues.
*   **High Momentum / High Stability: Gemini CLI**
    *   **Status:** Stable release cadence; focused on precise bug fixes rather than feature bloat.
    *   **Maturity:** **High.** The team is proactively addressing "silent failures" (subagent reporting) and security leaks (zombie processes). This signals a tool moving from "hacker tool" to "production standard."
*   **Medium Momentum / Platform Integration: GitHub Copilot CLI**
    *   **Status:** Slower PR velocity but significant feature jumps (new model support).
    *   **Maturity:** **Medium-High.** Relying on the GitHub/Git ecosystem, it faces less "low-level" OS friction but more "high-level" platform complexity (auth, plugin management).
*   **Dormant: Kimi Code**
    *   **Status:** No activity. May indicate a strategic pause, resource reallocation, or niche market positioning that doesn't generate public community heat.

## 6. Trend Signals for Developers

1.  **"The 128-Tool Wall" is Real:**
    *   Gemini’s hard cap on function declarations (128) is becoming an industry standard constraint. Developers building MCP servers or plugins must design for **dynamic tool scoping** and **lazy loading** (a top request in Copilot CLI #2901). If your tool requires >128 simultaneous tools, you are building for a market that is actively working around this limit.

2.  **Windows is the New Frontier (and Bottleneck):**
    *   Codex’s struggles highlight that **native desktop AI agents are significantly harder to stabilize than web-based or pure-terminal ones**. Kernel pool leaks and MSIX sandboxing are critical risk factors for desktop-installable AI tools. For developers, pure POSIX/Terminal tools (like Gemini) currently offer a more stable cross-platform experience.

3.  **Agent Truthfulness is a Feature:**
    *   The shift from "make it work" to "make it honest" is evident. Tools that silently fail (Codex’s model downgrade, Gemini’s previous `GOAL` bug on timeout) are facing backlash. **Explicit error reporting** and **transparent quota tracking** are becoming competitive differentiators.

4.  **Multi-Model Agnosticism is Advancing:**
    *   Copilot CLI’s support for Claude 5.6 alongside OpenAI models signals that **CLI tools are becoming model-agnostic hubs**. Developers should not lock their MCP/Plugin architectures to a single provider’s proprietary extensions.

5.  **Security is Moving to the Edge:**
    *   With agents gaining shell access, environment hygiene is critical. Gemini’s stripping of `GIT_*` variables and Codex’s focus on OAuth session cleanup indicate that **local environment sanitization** is now a core security requirement, not just an afterthought.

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

# OpenAI Codex Community Digest — December 22, 2026

## 1. Today's Highlights
The Codex repository is seeing a heavy influx of bug reports around Windows MSIX sandbox regressions, memory leaks (`NtFC` nonpaged pool exhaustion), and model-tier behavior issues. Concurrently, the core engineering team (`copyberry[bot]`) has been aggressively merging TUI sidebar improvements, robust thread history index recovery fixes, and plugin/auth management updates across a flurry of recent pull requests.

---

## 2. Releases
Six new pre-release versions for the Rust-based components were dropped in the last 24 hours, focusing on minor iterative stabilization:
- **`rust-v0.180.0-alpha.20`** / **`rust-v0.180.0-alpha.19`** / **`rust-v0.180.0-alpha.18`** / **`rust-v0.180.0-alpha.16`** / **`rust-v0.180.0-alpha.15`** / **`rust-v0.180.0-alpha.14`**

---

## 3. Hot Issues
1. **[#69290](https://github.com/openai/codex/issues/69290)** - **[Windows] Skydive fails to open with “Unexpected Skydive process” when Store package is on a secondary drive**
   - *Why it matters:* Windows users running apps from non-primary drives are completely blocked from using the Skydive interface from the ChatGPT desktop sidebar.
   - *Community reaction:* Highly active (57 comments, 24 👍), reflecting widespread secondary-drive setups on modern gaming/dev rigs.

2. **[#68860](https://github.com/openai/codex/issues/68860)** - **[Dots] GPT-6.3 Astra is listed but native cloud subagent launch is rejected**
   - *Why it matters:* UI metadata allows users to select cutting-edge models for subagents, but backend validation immediately errors out.
   - *Community reaction:* Frustrated developers feeling baited by unsupported model selections (56 comments, 31 👍).

3. **[#69384](https://github.com/openai/codex/issues/69384)** - **Elevated sandbox regression: `CreateProcessWithLogonW failed: 3`**
   - *Why it matters:* Breaks workflow for Windows users leveraging command-runner paths under `WindowsApps` via MSIX 26.1215.4371.0 / cli 0.179.0-alpha.5.1.
   - *Community reaction:* Significant concern over regression from previous working versions (35 comments).

4. **[#16374](https://github.com/openai/codex/issues/16374)** - **Codex desktop app intermittently freezes Windows shell/UI; Settings stops freeze**
   - *Why it matters:* Long-standing performance bottleneck impacting Windows shell responsiveness entirely.
   - *Community reaction:* Persistent issue accumulating 34 comments over its lifecycle.

5. **[#69123](https://github.com/openai/codex/issues/69123)** - **[BLATANT SCAM] 5x Codex silently downgrades `gpt-6.3-astra` & `gpt-6.2-astra` to `gpt-5.6-luna`**
   - *Why it matters:* Users paying for high-tier subscriptions report heavy plan throttling and silent model downgrades while still getting charged full quotas.
   - *Community reaction:* Extremely vocal backlash (38 👍, 17 comments) regarding billing transparency.

6. **[#58704](https://github.com/openai/codex/issues/58704)** - **[Linux desktop voice] PipeWire master gain becomes zero**
   - *Why it matters:* Breaks audio playback in Linux environments due to buggy channel/master gain synchronization.
   - *Community reaction:* Annoying voice regression for Linux desktop users (20 comments).

7. **[#45388](https://github.com/openai/codex/issues/45388)** - **[Windows][Computer Use] Input into elevated apps blocked despite admin launch**
   - *Why it matters:* Computer Use helpers run at medium integrity despite `--do-not-de-elevate`, blocking automation against admin-level apps.
   - *Community reaction:* Blocks advanced desktop automation use-cases.

8. **[#38332](https://github.com/openai/codex/issues/38332)** - **Unexpected weekly usage reset overwrites active Codex window**
   - *Why it matters:* Confuses rate-limiting tracking and disrupts active workflows unexpectedly.
   - *Community reaction:* Frustrated users tracking usage quotas closely.

9. **[#67604](https://github.com/openai/codex/issues/67604)** - **[Windows] MXC CreateProcessSecurityEnvironment 0x8007000F blocks desktop & browser automation**
   - *Why it matters:* Completely halts local command execution and browser automation on affected Windows environments.
   - *Community reaction:* Halts testing pipelines for local browser debugging.

10. **[#56160](https://github.com/openai/codex/issues/56160)** - **Windows MSIX desktop app leaks kernel nonpaged pool (`NtFC`) — 32GB RAM exhausted**
    - *Why it matters:* Causes severe operating system instability and complete lockups via rapid memory leaking (150–212 MB/min).
    - *Community reaction:* Critical infrastructure bug with multiple duplicate/related reports (e.g., #58641, #65876).

---

## 4. Key PR Progress
1. **[PR #69973](https://github.com/openai/codex/pull/69973)** - **Reload DiscoveryV2 after explicit plugin refreshes:** Fixes stale inventories by invalidating the cache when background plugins are reconciled.
2. **[PR #69968](https://github.com/openai/codex/pull/69968)** - **Rebuild corrupt thread history indexes from saved rollouts:** Prevents SQLite header corruption from completely locking out paginated thread resumes.
3. **[PR #69964](https://github.com/openai/codex/pull/69964)** - **Use lookahead to recover Markdown task markers in the TUI:** Fixes rendering discrepancies where `pulldown-cmark` omits task marker events for empty items.
4. **[PR #69961](https://github.com/openai/codex/pull/69961)** - **Explain why an older local daemon may show fewer models in the TUI:** Improves UX transparency by displaying server and CLI version mismatches directly in the model picker.
5. **[PR #69954](https://github.com/openai/codex/pull/69954)** - **Clear selected provider’s Gateway OAuth session on account logout:** Secures logouts by ensuring leftover credentials and active WebSockets cannot outlive primary sessions.
6. **[PR #69937](https://github.com/openai/codex/pull/69937)** - **Add opt-in cloud plugin reconciliation to executor discovery:** Solves persistent missing plugin states across projects on remote execution environments.
7. **[PR #69936](https://github.com/openai/codex/pull/69936)** - **Let local TUI chats mention and read connected Cloud tasks:** Allows cross-context referencing without forcing users to switch active Cloud sessions.
8. **[PR #69934](https://github.com/openai/codex/pull/69934)** - **Add `--auth-credentials-store` to server startup options:** Gives operators explicit control over where primary account credentials are saved (`file`, `keyring`, `ephemeral`).
9. **[PR #69926](https://github.com/openai/codex/pull/69926)** - **Let users browse local folders in the TUI sidebar:** Enhances the terminal interface with native directory and file navigation directly from the sidebar.
10. **[PR #69916](https://github.com/openai/codex/pull/69916)** - **Default to `standard` when model catalog rules out Daybreak:** Gracefully handles fallback access rules for models lacking Daybreak support.

---

## 5. Feature Request Trends
- **Advanced Desktop Integration & Delegation:** Strong interest in allowing Codex to natively delegate UI tasks to supplementary tools like Skydive or expanding Computer Use permissions across more desktop applications (e.g., WeChat, complex Electron forms).
- **TUI & Composer Usability:** Requests for quick-action buttons/shortcuts to regenerate suggested next prompts, deep-link support to Markdown headings, and richer folder browsing capabilities inside the terminal UI.
- **Granular Authentication & State Control:** Better customization over credential storage (`--auth-credentials-store`) and robust session state recovery tools (`migrate-rollouts`).

---

## 6. Developer Pain Points
- **Windows Kernel & Sandbox Instability:** The most severe developer friction centers around the Windows MSIX build causing severe kernel nonpaged pool leaks (`NtFC`), driving systems to completely freeze and exhaust RAM within hours.
- **Model Downgrading & Quota Frustration:** Developers report jarring silent model downgrades from high-end tiers (`gpt-6.3-astra`) to lower tiers while still experiencing full quota usage drains.
- **Elevated Privilege & Path Bugs:** Running Codex/ChatGPT desktop with administrative privileges continues to suffer from sandbox limitations, failing process security environment setups, and token retention bugs on Windows.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

# Gemini CLI Community Digest — 2026-12-22

## 1. Today's Highlights
The Gemini CLI repository saw intense activity around core stability, subagent behavior, and Model Context Protocol (MCP) integrations. Key developments include patches to cap function declarations at 128 to prevent API 400 errors, fixes for subagent termination status reporting, and improvements to ACP (Agent Client Protocol) lifecycle management.

---

## 2. Releases
*No new releases in the last 24 hours.*

---

## 3. Hot Issues
1. **[#26116: gemini stuck in thinking loop for hours](https://github.com/google-gemini/gemini-cli/issues/26116)**
   * **Why it matters:** Users report tasks taking hours or the CLI remaining stuck in a continuous thinking loop even after completing execution.
   * **Community reaction:** High frustration with 16 comments and 5 👍, heavily impacting usability in recent versions.
2. **[#22323: Subagent recovery after MAX_TURNS is reported as GOAL success](https://github.com/google-gemini/gemini-cli/issues/22323)**
   * **Why it matters:** Masks agent failures by falsely reporting interrupted or maxed-out subagent tasks as successful completions.
   * **Community reaction:** Maintained internally with 14 comments regarding execution visibility.
3. **[#19873: Leverage model's bash affinity via Zero-Dependency OS Sandboxing](https://github.com/google-gemini/gemini-cli/issues/19873)**
   * **Why it matters:** Proposes optimizing execution by allowing Gemini 3 models to natively chain POSIX tools (`grep`, `cat`, `sed`, `awk`) securely.
   * **Community reaction:** Seen as a major paradigm shift for native shell affinity (9 comments).
4. **[#22232: Enhance browser_agent resilience: Automatic session takeover](https://github.com/google-gemini/gemini-cli/issues/22232)**
   * **Why it matters:** Addresses "fail-fast" behavior when encountering locked persistent browser profiles or orphaned processes.
   * **Community reaction:** Important for developers relying heavily on automated web testing workflows.
5. **[#22745: Assess the impact of AST-aware file reads, search, and mapping](https://github.com/google-gemini/gemini-cli/issues/22745)**
   * **Why it matters:** Epic tracking the inclusion of AST-aware tools to reduce token noise and accurately target method bounds.
   * **Community reaction:** Gaining attention as a primary solution for context window optimization.
6. **[#21968: Gemini does not use skills and sub-agents enough](https://github.com/google-gemini/gemini-cli/issues/21968)**
   * **Why it matters:** Highlights autonomous trigger issues where custom skills or sub-agents must be explicitly invoked by the user.
   * **Community reaction:** Frequently cited limitation in agent autonomy (7 comments).
7. **[#21983: browser subagent fails in wayland](https://github.com/google-gemini/gemini-cli/issues/21983)**
   * **Why it matters:** Linux Wayland display server compatibility issue causing the browser subagent to fail out-of-the-box.
   * **Community reaction:** Key blocker for Linux developers running desktop automation.
8. **[#24246: Gemini CLI encounters 400 error with > 128 tools](https://github.com/google-gemini/gemini-cli/issues/24246)**
   * **Why it matters:** Exceeding 128 tool configurations triggers a hard HTTP 400 Bad Request limitation from the Gemini API.
   * **Community reaction:** Prompted architectural discussions around dynamic tool scoping.
9. **[#30816: Closing stdio (EOF) leaks gemini and stdio MCP child processes](https://github.com/google-gemini/gemini-cli/issues/30816)**
   * **Why it matters:** ACP clients closing pipes without explicit session closures cause zombie processes to hang indefinitely.
   * **Community reaction:** Critical lifecycle bug for IDE integrations.
10. **[#30834: /rewind can't revert a write_file on a CRLF file](https://github.com/google-gemini/gemini-cli/issues/30834)**
    * **Why it matters:** Smart revert fails on Windows-style line endings, leaving unwanted file modifications on disk.
    * **Community reaction:** Important quality-of-life issue for multi-platform teams.

---

## 4. Key PR Progress
1. **[#30934: fix(core): cap function declarations at 128 to prevent Gemini API 400 errors](https://github.com/google-gemini/gemini-cli/pull/30934)** — Enforces an internal ceiling of 128 function declarations to prevent backend API failures.
2. **[#30994: fix(core): preserve interruption terminate_reason after subagent recovery](https://github.com/google-gemini/gemini-cli/pull/30994)** — Ensures subagent grace turns correctly record `MAX_TURNS` or `TIMEOUT` instead of falsely reporting `GOAL`.
3. **[#30996: fix(core): check exitCode !== null in shell heuristic sandbox denial](https://github.com/google-gemini/gemini-cli/pull/30996)** — Fixes a type evaluation bug (`null !== undefined`) that caused running background processes to misfire sandbox denial heuristics.
4. **[#30818: fix(acp): dispose the agent when the stdio connection closes on EOF](https://github.com/google-gemini/gemini-cli/pull/30818)** — Resolves zombie process leaks by calling `agent.dispose()` when ACP stdio terminates unexpectedly.
5. **[#30839: fix(core): record the written line endings in write_file's result](https://github.com/google-gemini/gemini-cli/pull/30839)** — Fixes `/rewind` failures on CRLF files by tracking underlying line endings during file writes.
6. **[#30817: fix(acp): load the workspace settings when a session is loaded](https://github.com/google-gemini/gemini-cli/pull/30817)** — Ensures `.gemini/settings.json` is properly honored even if an IDE launches `gemini --acp` from a neutral home directory.
7. **[#30813: fix(sdk): scan past a filename prefix match in resumeSession](https://github.com/google-gemini/gemini-cli/pull/30813)** — Fixes session resume errors caused by partial ID prefix collisions in the chat logs directory.
8. **[#30991: fix(core,cli): strip execution-affecting GIT_* env vars](https://github.com/google-gemini/gemini-cli/pull/30991)** — Hardens security by stripping config-injecting and protocol-relaxing `GIT_*` variables from internal git operations and local `.env` files.
9. **[#30992: fix(core): allow cross-origin HTTPS endpoints in MCP OAuth discovery](https://github.com/google-gemini/gemini-cli/pull/30992)** — Relaxes strict origin requirements to support distinct HTTPS origins for authorization, token, and registration endpoints.
10. **[#30833: fix(core): keep login-shell wrapper when executing shell tool commands](https://github.com/google-gemini/gemini-cli/pull/30833)** — Restores login shell configuration sourcing (`nvm`, `rbenv`, `Homebrew` PATH setups) for shell tool executions.

---

## 5. Feature Request Trends
* **AST-Aware Codebase Exploration:** High demand for AST-aware tools (similar to tools like `tilth` or `glyph`) to replace brute-force file reads and reduce token bloat.
* **Persistent & Advanced Task Tracking:** Moving away from ephemeral in-context `WriteToDo` memory structures toward robust, file-based, or multi-workspace persistent tracking.
* **Enhanced Subagent Interoperability & Governance:** Better monitoring, trajectory sharing via `/chat share`, shared memory, and parallel subagent coordination.
* **Self-Aware Agents:** Equipping the CLI agent with precise internal knowledge of its own hotkeys, CLI flags, and operational mechanics to guide users accurately.

---

## 6. Developer Pain Points
* **API Constraints & Tool Limits:** Hitting hard API restrictions, such as the 128-tool declaration threshold throwing `400 Bad Request` errors.
* **Subagent Observability Flaws:** Subagents hitting `MAX_TURNS` or timing out, yet misleadingly reporting success states (`GOAL`), making debugging difficult.
* **Context Bloat & Token Waste:** Unstructured large-file reads or unnecessary script generation across directories inflating context windows and cluttering workspaces.
* **Environment & Lifecycle Leaks:** Zombie process generation during abrupt ACP pipe closures (EOF) and path resolution edge cases when running tools across mixed line-ending environments (CRLF) or neutral startup directories.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest: 2026-12-22

## 1. Today's Highlights
The Copilot CLI continues to evolve rapidly with the integration of Claude Opus 5.6 and Sonnet 5.6, alongside significant optimizations for "Assisted Permissions" to reduce friction during routine tasks. Development focus is currently shifting toward stabilizing the agent plugin ecosystem and refining MCP (Model Context Protocol) interactions to address recent regression reports and credential-handling complexities.

## 2. Releases
*   **v1.0.130-2**: Added support for **Claude Opus 5.6 and Claude Sonnet 5.6**. Improved Assisted Permissions logic for faster approvals and better script content scanning.
*   **v1.0.130-1**: Maintenance release focused on miscellaneous fixes.
*   **v1.0.130-0**: Introduced direct usage of bundled skills (e.g., `/workiqmcp`) and a new `--service-tier flex` flag for cost-effective prompt mode execution with configurable timeouts.

## 3. Hot Issues
1.  [#5827](https://github.com/github/copilot-cli/issues/5827) **Critical: macOS Intel SIGSEGV**: Native binaries in recent versions (1.129+) are crashing on Intel Macs; high impact for legacy workstation users.
2.  [#4438](https://github.com/github/copilot-cli/issues/4438) **Agent Skill Reachability**: `disable-model-invocation: true` incorrectly makes skills entirely unreachable via CLI, despite being listed. (23 👍)
3.  [#2901](https://github.com/github/copilot-cli/issues/2901) **MCP Lazy-loading**: Currently, all configured MCP servers connect at startup; developers want lazy-loading to optimize session latency. (19 👍)
4.  [#5774](https://github.com/github/copilot-cli/issues/5774) **Plugin Regression**: Strict validation in 1.0.128 broke plugins using standard VS Code documentation fields in `SKILL.md`. (9 👍)
5.  [#5794](https://github.com/github/copilot-cli/issues/5794) **Sandbox Networking**: CA bundle duplication causes `git`/`curl` failures on macOS when the credential-proxy CA is OS-trusted.
6.  [#5806](https://github.com/github/copilot-cli/issues/5806) **Entra Auth Path**: MCP connections are ignoring advertised auth servers, defaulting to the wrong Entra path.
7.  [#5834](https://github.com/github/copilot-cli/issues/5834) **Managed MCP Block**: Conflict between `allowManagedMcpServersOnly` and forced-enabled plugins on Linux.
8.  [#5830](https://github.com/github/copilot-cli/issues/5830) **Skill vs. MCP Permissions**: Frustration over inconsistent trust models where Skills require more approvals than MCP tools for identical tasks.
9.  [#5829](https://github.com/github/copilot-cli/issues/5829) **BYOK Reasoning Reset**: Resuming a session wipes out `--reasoning-effort` configurations for Bring-Your-Own-Key models.
10. [#5822](https://github.com/github/copilot-cli/issues/5822) **Sub-agent Tool Stripping**: Background tasks sometimes lose access to their declared tools, falling back to basic prompt responses.

## 4. Key PR Progress
*   [#4770](https://github.com/github/copilot-cli/pull/4770): Documenting the opt-out mechanism for WebSocket responses to aid users behind restrictive network proxies.

## 5. Feature Request Trends
*   **Version Control for Plugins**: Developers are requesting semantic versioning/pinning for marketplace plugins to ensure environment consistency [#5826](https://github.com/github/copilot-cli/issues/5826).
*   **Cross-Device Observability**: A push for exposing session device identity in REST APIs to better track workflows across local and remote machines [#5825](https://github.com/github/copilot-cli/issues/5825).
*   **Configurable Voice**: Moving away from hard-coded auto-language detection in `/voice` to support non-English users [#5226](https://github.com/github/copilot-cli/issues/5226).

## 6. Developer Pain Points
*   **Authentication/Trust Complexity**: High volume of issues related to MCP authentication flows (Entra, Bluebird) and "cumbersome" permission prompts.
*   **Performance overhead**: Startup times and shell responsiveness (background async commands) are becoming a bottleneck as MCP/Agent complexity grows.
*   **Environment Stability**: Regressions in binary compatibility (macOS/Intel) and inconsistent handling of configuration files (e.g., duplicate instruction files via `@` imports) are disrupting developer workflows.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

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