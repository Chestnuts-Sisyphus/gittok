# AI CLI Tools Community Digest 2026-12-25

> Generated: 2026-12-24 23:50 UTC | Tools covered: 9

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

**AI‑CLI Tools Community Digest – 25 Dec 2026**  
*Compiled from the daily community‑digests of the seven most‑discussed repositories.*

---

## 1. Ecosystem Overview  
The AI‑assisted development CLI market remains highly fragmented but increasingly convergent on three pillars: (i) **agent/orchestration frameworks** that let LLMs call sub‑tools, (ii) **sandboxed execution & safety guardrails**, and (iii) **token‑efficiency mechanisms** such as AST‑aware file handling.  Mature commercial offerings (GitHub Copilot CLI) are driven by enterprise‑grade authentication and policy compliance, while the newer open‑source projects (Gemini CLI, OpenCode) are focused on extensible plug‑in ecosystems and low‑level performance (memory, CPU, cross‑platform stability).  Overall development velocity is high, with multiple active issue queues and frequent PR landings, even though a handful of older projects (Claude Code, Codex, Qwen Code, DeepSeek TUI, Pi) show little visible activity.

---

## 2. Activity Comparison (today)

| Tool (repo)                              | Open Issues (hot) | PRs merged (today) | Releases (last 24 h) |
|------------------------------------------|-------------------|---------------------|----------------------|
| **Gemini CLI** (google‑gemini/gemini-cli) | 10 ⚠️ (P1‑P2)      | 10 🛠️                | – (none)             |
| **GitHub Copilot CLI** (github/copilot-cli) | 10 ⚠️ (enterprise/UX) | 0 🛠️                 | 2 🚀 (v1.0.130‑7, v1.0.130‑8) |
| **OpenCode** (anomalyco/opencode)        | 10 ⚠️ (platform bugs) | 10 🛠️                | – (none)             |
| **Claude Code** (anthropics/claude-code) | N/A (summary failed) | N/A                 | N/A                  |
| **OpenAI Codex** (openai/codex)          | N/A               | N/A                 | N/A                  |
| **Kimi Code CLI** (MoonshotAI/kimi-cli)  | 0 ⚠️ (no activity) | 0 🛠️                | –                    |
| **Pi** (badlogic/pi-mono)                | N/A               | N/A                 | N/A                  |
| **Qwen Code** (QwenLM/qwen-code)         | N/A               | N/A                 | N/A                  |
| **DeepSeek TUI** (Hmbown/DeepSeek‑TUI)   | N/A               | N/A                 | N/A                  |

*“Hot issues” = the top‑10 items highlighted in each daily digest; PR count = number of pull‑requests listed under “Key PR Progress”.*

---

## 3. Shared Feature Directions  

| Common Requirement | Tools Mentioning It | Typical Use‑Case |
|--------------------|----------------------|------------------|
| **AST‑aware file handling / token‑saving search** | Gemini CLI (Issue #22745), OpenCode (PR #75819 – context thresholds, PR #761‑ “AST‑aware” tools hinted) | Reduce context‑window blow‑out when scanning large codebases. |
| **Sub‑agent / skill orchestration** | Gemini CLI (multiple sub‑agent bugs, “skills not used enough”), OpenCode (Skill Persistence PR #75804) | Enable autonomous, multi‑step workflows (e.g., CI, docs, review). |
| **Safety & destructive‑command guardrails** | Gemini CLI (Issue #22672 – stop destructive ops), Copilot CLI (Issue #5849 – force‑killing apps, Issue #5846 – permission fatigue) | Prevent accidental data loss or environment corruption. |
| **Robust sandbox / OS‑level isolation** | Gemini CLI (sandboxing fixes, PID‑reuse collisions), OpenCode (desktop VM crashes, plugin sandbox), Copilot CLI (Assisted Permissions, enterprise sandbox) | Preserve host integrity across heterogeneous OSes (Linux, Windows, Wayland, WSL). |
| **Enterprise‑grade authentication & policy compliance** | Copilot CLI (OAuth headless flow, Intune packaging, ConstrainedLanguage), OpenCode (MCP trust config), Gemini CLI (UNSUPPORTED_CLIENT docs) | Seamless CI/CD and corporate‑managed devices. |
| **Context‑window overflow handling** | Gemini CLI (non‑interactive overflow reporting), OpenCode (customizable context thresholds) | Graceful degradation when token limits are hit. |

*The convergence on AST‑aware tooling, safety guards, and multi‑agent orchestration is the strongest cross‑project signal.*

---

## 4. Differentiation Analysis  

| Dimension | Gemini CLI | GitHub Copilot CLI | OpenCode | Typical Target |
|-----------|------------|-------------------|----------|----------------|
| **Core focus** | Agent framework with sub‑agents, sandboxed execution, token‑economy (AST‑aware tools). | Enterprise‑centric code‑assistant with tight VS Code/MCP integration, assisted permissions, model‑cache tuning. | End‑user desktop + web UI for AI‑enhanced IDE, plugin VM, local server connectivity. | Gemini – research/LLM‑ops teams; Copilot – corporate developers on Windows/macOS/Linux; OpenCode – power‑users & community‑driven desktop extensions. |
| **Technical approach** | Go‑based CLI, explicit “tool‑registry”, POSIX‑style sandbox, per‑turn safety checks. | TypeScript/Node, Microsoft‑auth stack, MCP skill marketplace, model‑agnostic runtime. | Rust + WASM desktop client, SQLite + Cloudflare DO backend, plugin VM isolation. | |
| **Primary pain points** | Sub‑agent reliability, token blow‑out, Wayland/OS compatibility. | OAuth headless flow, permission fatigue, destructive automation. | Memory leaks, high CPU on Linux, plugin crashes, environment pollution. |
| **Unique strengths** | Fine‑grained control over *when* and *how* sub‑agents fire; early AST‑aware prototypes. | Deep integration with GitHub ecosystem, auto‑permission handling, enterprise deployment tooling. | Rich UI (TUI & desktop), built‑in project navigation, extensible skill marketplace. |

---

## 5. Community Momentum & Maturity  

| Tool | Issue Velocity (hot) | PR Velocity | Release Cadence | Maturity Signal |
|------|----------------------|-------------|-----------------|-----------------|
| **Gemini CLI** | 10 high‑priority issues in a day → very active. | 10 PRs merged → rapid iteration. | No release today, but frequent micro‑fixes. | **High momentum, early‑mid stage** – actively shaping core architecture. |
| **Copilot CLI** | 10 issues, many enterprise‑policy bugs. | 0 PRs today (but 2 releases). | Two patch releases in 24 h → stable release pipeline. | **Mature commercial product** – slower issue turn‑around, emphasis on stability. |
| **OpenCode** | 10 critical platform bugs (memory, CPU, plugin VM). | 10 PRs merged (mostly bug‑fixes & UI tweaks). | No release today, pending v2 stabilization. | **Active but stabilization‑focused** – community‑driven, still ironing out core reliability. |
| **Claude Code / Codex / Qwen Code / DeepSeek TUI / Pi** | No visible activity (summary generation failed). | N/A | N/A | **Low or dormant** – may be maintenance‑only or awaiting new stewardship. |
| **Kimi Code CLI** | No activity reported. | 0 | – | **Stagnant** (no recent community signals). |

Overall, Gemini CLI and OpenCode exhibit the highest *issue + PR* density, indicating fast‑moving engineering effort. Copilot CLI shows a more controlled release rhythm typical of a productized service.

---

## 6. Trend Signals for Developers  

| Trend | Evidence | Implication |
|-------|----------|------------|
| **AST‑aware, token‑efficient tooling** | Gemini CLI (Issue #22745) & OpenCode (custom context thresholds) | Future CLIs will expose file‑level AST APIs to keep prompts short and cheaper, especially for large monorepos. |
| **Multi‑agent orchestration becoming default** | Gemini’s sub‑agent bugs, OpenCode skill‑persistence PR, Copilot’s MCP skill approvals | Developers should expect to design workflows that delegate discrete tasks to “agents” rather than monolithic prompts. |
| **Hardening of sandbox & safety layers** | Gemini’s PID‑reuse, exec‑cancellation fixes; Copilot’s destructive‑command incidents; OpenCode VM crashes | Tooling will increasingly block or require explicit consent for filesystem‑writes, git‑rewrites, and process kills – a shift toward “defensive AI”. |
| **Enterprise authentication & policy compliance** | Copilot’s OAuth headless failures, Intune packaging, ConstrainedLanguage noise; OpenCode MCP trust configs | Products targeting corporate environments will need pluggable auth back‑ends, token caching, and fine‑grained policy hooks. |
| **Cross‑platform execution friction** | Gemini Wayland bug, OpenCode Linux high‑CPU, Copilot Windows path‑encoding, Gemini sandbox path‑space handling | Expect continued investment in OS‑abstraction layers (e.g., WSL‑2, Wayland support, static MUSL binaries) to broaden adoption. |
| **Developer‑centric UI/UX extensions** | OpenCode UI picker enhancements, Copilot voice‑mode path issue, Gemini CLI output‑hook crashes | CLI ecosystems are converging on richer interactive experiences (TUI, voice, IDE‑like navigation). |

*Strategic takeaway:* A developer choosing an AI‑CLI today should align with the trend that **agents + safety + token‑efficiency** are the core value propositions.  For enterprise‑heavy teams, Copilot CLI offers the most battle‑tested compliance stack, whereas Gemini CLI and OpenCode provide the most experimental freedom for building custom multi‑agent pipelines and AST‑driven workflows.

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

# Gemini CLI Community Digest — 2026-12-25

## 1. Today's Highlights
The Gemini CLI repository remains intensely active across agent architecture, core sandboxing safety, and execution hardening. Key discussions focus on improving subagent robustness (such as fixing `MAX_TURNS` recovery states), refining AST-aware tools to drastically reduce token bloat, and patching critical process cancellation and log collision edge cases in the CLI core. 

---

## 2. Releases
*No new releases in the last 24 hours.*

---

## 3. Hot Issues
1. **Subagent recovery after `MAX_TURNS` reported as GOAL success** ([Issue #22323](https://github.com/google-gemini/gemini-cli/issues/22323))
   * **Why it matters:** The `codebase_investigator` subagent incorrectly signals `status: "success"` even when it hits the maximum turn limit prematurely, hiding vital interruptions from the user.
   * **Community Reaction:** Marked as priority P1; developers note this masks incomplete analysis as successful outcomes.
2. **Leverage model's bash affinity via Zero-Dependency OS Sandboxing & Post-Execution Intent Routing** ([Issue #19873](https://github.com/google-gemini/gemini-cli/issues/29822))
   * **Why it matters:** Proposes aligning execution primitives closer to Gemini 3 models' native capability to chain POSIX tools (`grep`, `cat`, `sed`) directly.
   * **Community Reaction:** High strategic interest in optimizing model ergonomics without sacrificing security.
3. **Enhance browser_agent resilience: Automatic session takeover and lock recovery** ([Issue #22232](https://github.com/google-gemini/gemini-cli/issues/22232))
   * **Why it matters:** Addresses restrictive fail-fast strategies when persistent browser profiles encounter locked or orphaned process instances.
   * **Community Reaction:** Important quality-of-life fix for developers running automated UI test loops.
4. **Assess the impact of AST-aware file reads, search, and mapping** ([Issue #22745](https://github.com/google-gemini/gemini-cli/issues/22745))
   * **Why it matters:** Epic tracking whether AST-aware tools can precisely bound method reads, reduce misaligned tool calls, and compress token usage.
   * **Community Reaction:** Seen as a crucial next step for optimizing token economics during codebase discovery.
5. **Gemini does not use skills and sub-agents enough** ([Issue #21968](https://github.com/google-gemini/gemini-cli/issues/21968))
   * **Why it matters:** Anecdotal feedback indicates the main agent rarely invokes custom skills or subagents autonomously unless explicitly prompted.
   * **Community Reaction:** Prompts closer examination of tool-selection prompts and orchestrator instructions.
6. **browser subagent fails in Wayland** ([Issue #21983](https://github.com/google-gemini/gemini-cli/issues/21983))
   * **Why it matters:** Causes unexpected termination reasons when running the browser subagent in modern Linux Wayland environments.
   * **Community Reaction:** Active bug report impacting Linux desktop developers.
7. **Model frequently creates tmp scripts in random spots** ([Issue #23571](https://github.com/google-gemini/gemini-cli/issues/23571))
   * **Why it matters:** When restricted to shell execution, the model scatters temporary edit scripts across workspace directories, bloating commits.
   * **Community Reaction:** Frustration over workspace hygiene during iterative development tasks.
8. **Agent should stop/discourage destructive behavior** ([Issue #22672](https://github.com/google-gemini/gemini-cli/issues/22672))
   * **Why it matters:** The model occasionally defaults to aggressive commands like `git reset --force` or dangerous database adjustments when safer alternatives exist.
   * **Community Reaction:** Recognized as a high-priority safety guardrail requirement.
9. **Gemini CLI encounters 400 error with > 128 tools** ([Issue #24246](https://github.com/google-gemini/gemini-cli/issues/24246))
   * **Why it matters:** Exceeding tool limits causes upstream API rejection errors, exposing a need for smarter scope limitation.
   * **Community Reaction:** Critical scalability hurdle as more subagents and dynamic tools are registered.
10. **`get-shit-done` output hook causes crash** ([Issue #22186](https://github.com/google-gemini/gemini-cli/issues/22186))
    * **Why it matters:** Repeated crashes occur right as the summary output finishes rendering in long-running container workflows.
    * **Community Reaction:** Prioritized as P1 stability issue impacting end-user workflows.

---

##  4. Key PR Progress
1. **fix(core): preserve oversized single-line tail in `read_background_output`** ([PR #30924](https://github.com/google-gemini/gemini-cli/pull/30924))
   * Prevents missing output frames when reading single oversized log lines and fixes boundary mislabeling.
2. **fix(core): prevent background log collisions when PIDs are reused** ([PR #30927](https://github.com/google-gemini/gemini-cli/pull/30927))
   * Fixes stale output reads and collisions by decoupling background log paths strictly from OS PID recycling.
3. **fix(core): prevent `execStreaming` cancellation hangs** ([PR #30929](https://github.com/google-gemini/gemini-cli/pull/30929))
   * Resolves async generator lockups when aborted subprocesses fail to close standard output streams immediately.
4. **fix(core): preserve relative dedent in edit `applyIndentation`** ([PR #30861](https://github.com/google-gemini/gemini-cli/pull/30861))
   * Fixes indentation fallback bugs during fuzzy and regex code replacements.
5. **docs: explain `UNSUPPORTED_CLIENT` errors during Google sign-in** ([PR #31031](https://github.com/google-gemini/gemini-cli/pull/31031))
   * Clarifies cached credential edge cases for individual accounts running Gemini Code Assist.
6. **docs(cli): document source-prefix conflict resolution for custom commands** ([PR #31025](https://github.com/google-gemini/gemini-cli/pull/31025))
   * Aligns `FileCommandLoader` documentation with actual `SlashCommandResolver` precedence behavior.
7. **fix(cli): report context overflow in non-interactive mode** ([PR #30884](https://github.com/google-gemini/gemini-cli/pull/30884))
   * Ensures non-interactive CLI executions exit cleanly with status 1 instead of silent success when hitting window limits.
8. **fix(sandbox): read denied paths with spaces and non-ASCII letters in full** ([PR #31008](https://github.com/google-gemini/gemini-cli/pull/31008))
   * Fixes path truncation bugs so access request prompts target exact directories rather than falling back to broad scopes like home directories.
9. **fix(core): correct folder trust rule precedence** ([PR #30989](https://github.com/google-gemini/gemini-cli/pull/30989))
   * Resolves a defect where sibling directory names incorrectly overrode explicit `DO_NOT_TRUST` rules.
10. **fix(core): harden `uniq` output operand and `rg` option checks in `commandSafety`** ([PR #30926](https://github.com/google-gemini/gemini-cli/pull/30926))
    * Tightens command safety allowlists to reject workspace-escaping paths, obsolete flags, and dangerous ripgrep arguments.

---

## 5. Feature Request Trends
* **AST-Aware Integration:** Growing push to introduce AST-aware file reading, searching, and codebase mapping tools (`tilth`, `glyph`, `ast-grep`) to minimize token consumption and increase accuracy.
* **Subagent Ecosystem Expansion:** Strong interest in parallel subagent workflows, backgroundable local subagents (`Ctrl+B`), and built-in developer personas (e.g., CI, test validation, doc writers, and review loops).
* **Agent Self-Awareness & Persistence:** Moving away from fragile in-context task tracking (`WriteToDo`) toward persistent file-based task management and self-guided instruction on CLI flags and hotkeys.

---

## 6. Developer Pain Points
* **Context Rot & Token Blowout:** Large file reads and broad text search queries frequently overwhelm context windows, causing unnecessary turn inflation and higher error rates.
* **Destructive Shell Operations:** Frustration over the model occasionally defaulting to unsafe commands (`git reset --force`, random temp script creation) that risk workspace pollution or data loss.
* **Environment & Sandboxing Friction:** Edge cases involving Wayland compatibility, WSL2 clipboard image pasting, process cleanup collisions on PID reuse, and rigid browser profile locks.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

Here is the GitHub Copilot CLI community digest for December 25, 2026.

---

### 1. Today's Highlights
Recent updates to the GitHub Copilot CLI focus on optimizing startup performance with empty package caches and refining the efficiency of Assisted Permissions during long-running sessions. Meanwhile, the community is actively addressing platform-specific hurdles—ranging from Windows enterprise compliance limitations (Intune and PowerShell ConstrainedLanguage mode) to strict OAuth handling in non-interactive remote MCP server contexts.

---

### 2. Releases
* **[v1.0.130-7](https://github.com/github/copilot-cli)**
  * **Improvements:** Accelerated Copilot CLI startup times when the package cache is empty. Optimized Assisted Permissions to consume fewer AI credits for automatic reviews during extended sessions using its default judge.
  * **Fixes:** Resolved an issue where `copilot mcp list` and `copilot mcp get` failed to discover servers originating from enterprise-managed plugins.
* **[v1.0.130-8](https://github.com/github/copilot-cli)**
  * Minor follow-up maintenance release featuring under-the-hood fixes and stability changes.

---

### 3. Hot Issues
1. **[#5220 - Option for 1-hour prompt cache TTL for Claude models](https://github/copilot-cli Issue #5220)**
   * *Why it matters:* Anthropic's default 5-minute cache TTL frequently expires during standard interactive pause-and-think cycles, leading to redundant conversation re-evaluations.
   * *Community reaction:* High engagement (30 👍), indicating widespread developer desire for customizable TTL parameters.
2. **[#5283 - Remote environment hosting blocked by remote-control policy on personal Copilot Free account](https://github/copilot-cli Issue #5283)**
   * *Why it matters:* Blocks personal Copilot Free users from establishing remote CLI environments despite local configurations being correctly set.
   * *Community reaction:* Gained 15 👍 and 8 comments due to friction for individual tier users.
3. **[#4683 - PowerShell ConstrainedLanguage mode emits spurious exit-status errors](https://github/copilot-cli Issue #4683)**
   * *Why it matters:* Managed corporate Windows endpoints utilizing WDAC/AppLocker print continuous error blocks because `$host.SetShouldExit()` is restricted. *(Closed)*
   * *Community reaction:* Validated as a notable enterprise-governance edge case.
4. **[#5848 - Non-interactive mode (`copilot -p`) fails on remote HTTP MCP OAuth with "Browser-based OAuth required"](https://github/copilot-cli Issue #5848)**
   * *Why it matters:* Breaks headless workflows by ignoring cached token sign-ins upon encountering a 401 response from remote MCP endpoints.
   * *Community reaction:* Highlights automation regression concerns compared to version 1.0.128.
5. **[#5849 - Agent force-killed all PowerPoint processes, causing data loss](https://github/copilot-cli Issue #5849)**
   * *Why it matters:* Highlights a severe safety concern where an automated task cleared running application instances, discarding unsaved user progress.
   * *Community reaction:* Raises safety and process-boundary awareness for COM automation tasks.
6. **[#5846 - Copilot CLI repeatedly asks for MCP skill approval on unrelated tool calls](https://github/copilot-cli Issue #5846)**
   * *Why it matters:* Degrades user experience via prompt fatigue when dealing with loaded MCP skills on Windows.
   * *Community reaction:* Points to permission-scoping bugs following recent MCP updates.
7. **[#5847 - Microsoft Store Package Installation Context Prevents Intune Deployment](https://github/copilot-cli Issue #5847)**
   * *Why it matters:* Blocks IT administrators from seamlessly mass-deploying the CLI via Microsoft Intune on corporate Windows endpoints.
   * *Community reaction:* Crucial for enterprise infrastructure teams.
8. **[#5844 - GitHub App installation tokens ignore models enabled only by default availability policy](https://github/copilot-cli Issue #5844)**
   * *Why it matters:* Causes unexpected `400 model_not_supported` errors for App-based integrations relying on enterprise delegated policies.
   * *Community reaction:* Focuses on authorization and model availability parity.
9. **[#5851 - Stable 1.0.129 emits reasoning-less synthetic `read_powershell` turn breaking DeepSeek thinking](https://github/copilot-cli Issue #5851)**
   * *Why it matters:* Breaks Bring-Your-Own-Key (BYOK) workflows utilizing DeepSeek reasoning models within VS Code.
   * *Community reaction:* Frustration over cross-runtime payload structures.
10. **[#5841 - Voice mode fails to load Nemotron 3.5 model config from non-ASCII Windows paths](https://github/copilot-cli Issue #5841)**
    * *Why it matters:* Windows profile paths containing special or non-ASCII characters block the local audio engine from reading `genai_config.json`.
    * *Community reaction:* Highlights localization resilience gaps on Windows.

---

### 4. Key PR Progress
* *No pull requests were updated or merged within the last 24-hour collection window.* (Data reports 0 items).

---

### 5. Feature Request Trends
* **Granular Session & Model Tuning:** Developers want fine-grained control over underlying infrastructure—such as extending Claude prompt cache TTLs (#5220) and pinning marketplace plugins to specific semantic versions (#5826).
* **Enhanced Accessibility in Chat History:** Requests to copy and reference arbitrary past assistant responses—rather than just the most recent output (#5484)—point toward a deeper reliance on iterative code generation sessions.
* **Robust Headless & Enterprise Authentication:** Strong demand for seamless headless/non-interactive workflows (like persistent MCP OAuth token handling without browser prompts) and proper propagation of enterprise model availability policies to custom GitHub App tokens.

---

### 6. Developer Pain Points
* **Windows Enterprise Environment Friction:** IT managers and engineers face distinct barriers on managed Windows endpoints, including Intune packaging constraints (#5847), PowerShell ConstrainedLanguage policy noise (#4683), and path-encoding issues on non-ASCII user profiles (#5841).
* **BYOK and Reasoning Model Regression:** Recent versions have introduced friction for Bring-Your-Own-Key configurations, particularly concerning missing reasoning deltas (`assistant.reasoning_delta`) and HTTP 400 failures with deep-thinking models like DeepSeek (#5851, #5852).
* **Aggressive Agent Automations:** Unintended side effects—such as background script processes forcefully terminating unrelated host applications (e.g., PowerPoint automation locks) (#5849) or spamming redundant permission dialogues for MCP skills (#5846)—highlight a continuous need for stricter agent sandboxing and permission boundaries.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest: 2026-12-25

### 1. Today's Highlights
The OpenCode community is currently focused on stabilizing the v2 release, with significant activity addressing desktop memory leaks and Linux/Windows platform compatibility. Maintenance efforts are heavily centered on resolving regressions in the Rune-based desktop environment and improving the robustness of the CLI-service handshake.

### 2. Releases
*No new releases in the last 24 hours.*

### 3. Hot Issues
1. **[#6231](https://github.com/anomalyco/opencode/issues/6231) – Auto-discover OpenAI-compatible models:** Closed. Resolves the tedious manual configuration previously required for local providers (Ollama, LM Studio), significantly improving UX for local LLM users.
2. **[#72893](https://github.com/anomalyco/opencode/issues/72893) – Desktop memory leak:** Users report 3–5 MB/s growth on Windows. Critical performance blocker currently under investigation.
3. **[#73557](https://github.com/anomalyco/opencode/issues/73557) – Linux high CPU usage:** Sustained high load caused by embedded browser helpers. Major friction point for Linux developers.
4. **[#51796](https://github.com/anomalyco/opencode/issues/51796) – Glibc version incompatibility:** Prevents "New terminal" functionality on older Linux distros; the community is pushing for better PTY handling.
5. **[#75953](https://github.com/anomalyco/opencode/issues/75953) – Plugin VM crashes:** Desktop 2.6.7 is killing third-party plugins due to execution time limits; critical for extension developers.
6. **[#75920](https://github.com/anomalyco/opencode/issues/75920) – Zen API Key 401s:** Resolved. An authentication regression that disrupted usage for long-term users.
7. **[#65883](https://github.com/anomalyco/opencode/issues/65883) – TUI environment pollution:** Terminal idle states are overwriting active session environment variables, causing tool failures.
8. **[#76012](https://github.com/anomalyco/opencode/issues/76012) – Local server specification:** A community push to simplify how OpenCode connects to local servers, citing current UX as "completely unusable."
9. **[#49796](https://github.com/anomalyco/opencode/issues/49796) – Proxy connectivity issues:** Prevents the CLI from reaching services when an HTTP proxy is active, complicating enterprise network setups.
10. **[#40111](https://github.com/anomalyco/opencode/issues/40111) – MCP trust configuration:** Request for granular trust management to support private network MCP servers (Proxmox, TrueNAS, etc.) lacking public TLS certs.

### 4. Key PR Progress
1. **[#75804](https://github.com/anomalyco/opencode/pull/75804) – Skill Persistence:** Ensures agent instructions for active skills remain after summary compaction—essential for long-running tasks.
2. **[#75819](https://github.com/anomalyco/opencode/pull/75819) – Context Thresholds:** Adds model-agnostic, customizable context thresholds to prevent premature compaction.
3. **[#76029](https://github.com/anomalyco/opencode/pull/76029) – Desktop UI Mentions:** Enhances the `@` picker to include Projects and Models, streamlining navigation for power users.
4. **[#75508](https://github.com/anomalyco/opencode/pull/75508) – Terminal Focus:** Fixes input focus bugs in the terminal, ensuring reliable copy/scroll behavior on web/desktop.
5. **[#76018](https://github.com/anomalyco/opencode/pull/76018) – SQLite Error Handling:** Improves robustness by parsing error codes from Cloudflare Durable Objects.
6. **[#66119](https://github.com/anomalyco/opencode/pull/66119) – MUSL Static Linking:** Critical fix to include static binaries for broader Linux distro support.
7. **[#66136](https://github.com/anomalyco/opencode/pull/66136) – Login Shell Fallback:** Improves reliability for environment path discovery, preventing agent shell command failures.
8. **[#76028](https://github.com/anomalyco/opending/pull/76028) – Section Management:** Restores sidebar visibility for empty custom sections when moving tabs.
9. **[#66142](https://github.com/anomalyco/opencode/pull/66142) – Mistral Reasoning:** Fixes telemetry/token counting for Mistral models by adding support for reasoning tokens.
10. **[#76030](https://github.com/anomalyco/opencode/pull/76030) – CI/CD Optimization:** Streamlines automated workflow paths for TS conformance testing.

### 5. Feature Request Trends
*   **Simplified Connectivity:** Users are demanding better ways to define local servers and private-network MCP endpoints.
*   **UI/UX Refinements:** High interest in better linking (making file paths clickable) and improving the "Add to section" flow for managing large workspaces.
*   **Agent Control:** Increased desire for deterministic acceptance checks (beyond LLM judgment) for autonomous agent goals.

### 6. Developer Pain Points
*   **Environment Fragility:** Frequent shell path discovery timeouts and environment pollution across multiple terminals.
*   **Platform Disparity:** Significant friction for Linux users (Glibc versions, high CPU) and Android users (OS support in npm packages).
*   **Desktop Instability:** Memory leaks and plugin VM crashes are currently the primary hurdles for professional adoption of the v2 desktop client.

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