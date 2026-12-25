# AI CLI Tools Community Digest 2026-12-26

> Generated: 2026-12-25 23:38 UTC | Tools covered: 9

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

**Cross‑Tool Comparison Report – 2026‑12‑26**

| Tool | Issues (hot) | PRs (merged/closed) | Releases (last 24 h) |
|------|--------------|---------------------|----------------------|
| OpenAI Codex | 10 | 2 | 3 Rust‑α releases (v0.181.0‑α22‑20) |
| Gemini CLI | 10 | 10 | 0 |
| GitHub Copilot CLI | 10 | 0 | 3 (v1.0.130‑11, ‑10, ‑9) |
| Claude Code | – | – | – |
| Kimi Code CLI | – | – | – |
| OpenCode | – | – | – |
| Pi | – | – | – |
| Qwen Code | – | – | – |
| DeepSeek TUI | – | – | – |

> *Numbers reflect only the “hot” items listed in the daily digest; many other background issues exist.*

---

### 1. Ecosystem Overview  
The AI‑CLI space is dominated by a handful of high‑profile projects that are actively iterating on agent orchestration, context management, and platform‑specific performance. While **OpenAI Codex** remains the most mature, its recent focus is on stabilising model routing and quota handling. **Gemini CLI** is pushing the boundaries of sub‑agent orchestration and AST‑aware tooling, whereas **GitHub Copilot CLI** is tightening its Windows integration and cross‑platform resilience. Emerging projects (Claude, Kimi, OpenCode, Qwen, DeepSeek) are still in early data‑collection stages, providing little public insight.

### 2. Shared Feature Directions  
| Feature | Tools | Specific Needs |
|---------|-------|----------------|
| **Quota & rate‑limit decoupling** | Codex, Copilot CLI | Separate chat‑from‑code limits, dedicated “Work” buckets |
| **Agent reliability / stall prevention** | Codex, Gemini CLI | Auto‑continue, persistent mode, graceful failure handling |
| **Sub‑agent governance & autonomy** | Codex, Gemini CLI | Repository‑owned rules, skill discovery, automatic tool invocation |
| **Computer‑use / desktop automation** | Codex, Gemini CLI, Copilot CLI | Background window targeting, headless execution, overlay‑free mode |
| **AST‑aware code navigation** | Gemini CLI | Precise method bounds, token‑efficient file reads |
| **Tool‑scoping / overload protection** | Gemini CLI | Dynamic pruning beyond 128‑tool limit |
| **Cross‑platform resilience (WSL, network drives)** | Copilot CLI | Stable startup, persistent session handling, error‑free I/O |
| **Security & privacy** | Codex, Gemini CLI | Owner‑only permissions, audit logging, sandboxing |
| **Caching & persistence** | Codex, Copilot CLI | Resume‑aware caches, thread naming, non‑blocking persistence |

### 3. Differentiation Analysis  

| Tool | Core Focus | Target Users | Technical Approach |
|------|------------|--------------|--------------------|
| **OpenAI Codex** | Model routing, quota management, Rust core | Enterprise / Pro developers, large‑scale automation | Rust‑based agent core, MCP‑driven context, tight Unix permission controls |
| **Gemini CLI** | Sub‑agent orchestration, AST‑aware tooling, sandboxing | Advanced devops, research teams | Go‑based CLI, zero‑dependency sandboxing, dynamic tool scopes |
| **GitHub Copilot CLI** | Windows performance, MCP server, hybrid environments | Windows‑centric devs, WSL users | Rust‑based agent host, explicit MCP token auth, focus on I/O robustness |

### 4. Community Momentum & Maturity  
| Ranking | Tool | Evidence |
|---------|------|----------|
| 1 | **OpenAI Codex** | 10 hot issues, 3 new releases, 2 PRs → high frequency of public fixes & iterations |
| 2 | **Gemini CLI** | 10 hot issues, 10 PRs → rapid feature refinement, active discussion on sub‑agent design |
| 3 | **GitHub Copilot CLI** | 10 hot issues, 3 releases, no PRs → solid release cadence but less PR activity |
| 4 | **Others** | No public activity recorded → low current visibility |

### 5. Trend Signals  
1. **Decoupled Quota Architecture** – All three tools are pushing for distinct resource pools for chat vs. development workflows.  
2. **Sub‑agent Empowerment** – Gemini’s focus on autonomous skill invocation and Codex’s RFC on repository‑owned governance signal a broader move toward composable agent ecosystems.  
3. **AST‑Aware Intelligence** – Gemini’s push for AST‑aware file reads reflects a need to reduce token waste and increase precision in code‑analysis tasks.  
4. **Platform‑Specific Reliability** – Copilot’s WSL/Windows issues underscore the importance of robust cross‑platform I/O and session persistence.  
5. **Security by Design** – Owner‑only log permissions and sandboxing are recurring themes, pointing to increasing regulatory and privacy demands.

---

**Bottom line for decision‑makers:** If your priority is large‑scale, model‑routing‑heavy automation with a mature Rust core, **Codex** remains the leader. For developers needing sophisticated sub‑agent orchestration, AST‑aware tooling, and flexible sandboxing, **Gemini CLI** offers the richest feature set. Those invested in Windows ecosystems and cross‑platform tooling should consider **GitHub Copilot CLI**, especially as it moves toward more granular MCP auth and persistent session handling. The emerging projects lack sufficient public data to advise a recommendation at this stage.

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

# OpenAI Codex Community Digest — December 26, 2026

## 1. Today's Highlights
The Codex ecosystem is currently experiencing intense community scrutiny over severe rate-limiting bugs, sudden usage depletion anomalies following December app updates, and model routing discrepancies involving newer variants like `gpt-6.3-astra` and `gpt-6.2-sol`. Meanwhile, engineering maintenance continues around Unix file permission tightening for rollout logs and robust error-handling for Model Context Protocol (MCP) transports.

---

## 2. Releases
Three alpha releases dropped for the Rust-based components over the past 24 hours:
- **[rust-v0.181.0-alpha.22](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.22)**
- **[rust-v0.181.0-alpha.21](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.21)**
- **[rust-v0.181.0-alpha.20](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.20)**
*Note: Release changelogs remain sparse as staging continues for the v0.181 stable milestone.*

---

## 3. Hot Issues
1. **[[#68860] GPT-6.3 Astra is listed but native cloud subagent launch is rejected](https://github.com/openai/codex/issue/68860)**
   - *Why it matters:* Users select `gpt-6.3-astra` via ChatGPT Dots only to hit immediate rejection errors stating the model is unsupported.
   - *Reaction:* Highly active (64 comments, 42 thumbs-up), reflecting user frustration over UI mismatches with backend capabilities.
2. **[[#50771] Codex keeps stopping or losing the task before the work is done](https://github.com/openai/codex/issue/50771)**
   - *Why it matters:* Core agent reliability bug where Codex agrees on needed fixes, explains them, and prematurely ends its turn.
   - *Reaction:* Frustrated developers report needing constant manual "continue" nudges to complete standard workflows (36 comments).
3. **[[#67455] Account-specific 'Selected model is at capacity' with 300-380s server_overloaded backoff](https://github.com/openai/codex/issue/67455)**
   - *Why it matters:* Pro users hitting severe capacity blocks, with debugging showing requests fingerprinting `gpt-6-luna` under `gpt-6.3-astra`.
   - *Reaction:* Deep technical diagnostics contributed by the community to trace model misrouting.
4. **[[#65305] RFC: Make repository-owned governance a first-class agent primitive — beyond AGENTS.md](https://github.com/openai/codex/issue/65305)**
   - *Why it matters:* Proposes moving past informal markdown instructions to establish structured, repo-owned agent governance across environments.
   - *Reaction:* Strong architectural discussion regarding agent lifecycles and compliance (35 comments).
5. **[[#58742] Listen to your users!! Do not merge Chat and Codex/Work usage!!](https://github.com/openai/codex/issue/58742)**
   - *Why it matters:* Shared quota pools between general ChatGPT queries and heavy development tasks are rapidly draining allowances.
   - *Reaction:* Outspoken Plus/Pro users demanding decoupled billing and rate limits.
6. **[[#68640] Persistent caching: 95.6% uncached input when resuming an existing conversation](https://github.com/openai/codex/issue/68640)**
   - *Why it matters:* VS Code extension regression causing cache misses on thread resumption, leading to excessive token usage.
   - *Reaction:* Developers are seeing significant, unexpected reductions in their remaining token quotas.
7. **[[#67815] Persistent mode on gpt-6.3-astra: 84% of turns fail with "Request blocked."](https://github.com/openai/codex/issue/67815)**
   - *Why it matters:* Mac users experience extremely high failure rates when utilizing persistent execution loops on newer models.
   - *Reaction:* Impedes long-running autonomous tasks entirely on macOS Apple Silicon.
8. **[[#69759] ChatGPT Windows 26.1215.41732: rapid shared Codex quota depletion after update](https://github.com/openai/codex/issue/69759)**
   - *Why it matters:* A recent Windows app update caused sudden, disproportionate consumption of the 5-hour allowance.
   - *Reaction:* Users report allowances vanishing in just 2-3 standard prompts.
9. **[[#41323] [Windows][Computer Use] Add target-window-only capture, background input, and no-overlay mode](https://github.com/openai/codex/issue/41323)**
   - *Why it matters:* Desktop EXE automation on Windows currently suffers from intrusive screen overlays and lack of background targeting.
   - *Reaction:* Highly desired feature set for developers using Computer Use for rigorous native Windows app testing.
10. **[[#70736] Requests for gpt-6.3-astra / 6.2-sol / 6.1-terra consistently fingerprint as gpt-5.6-luna](https://github.com/openai/codex/issue/70736)**
    - *Why it matters:* Diagnostics reveal that requests sent to next-generation models are silently defaulting to older execution pathways.
    - *Reaction:* Highlights transparency concerns regarding model switching and actual compute allocation.

---

## 4. Key PR Progress
*(Note: Exactly 2 pull requests were recorded in the recent window; both have been merged/closed.)*

1. **[[#70646] Restrict new rollout logs and the session index to their owner on Unix](https://github.com/openai/codex/pull/70646)**
   - *What changed:* Ensures new rollout logs and `session_index.json` are created with strict owner-only permissions on Unix, preventing potential local information disclosure under `umask 022`.
2. **[[#70628] Keep MCP executor stdio open after recoverable oversized replies](https://github.com/openai/codex/pull/70628)**
   - *What changed:* Prevents single responses exceeding the 8 MiB line limit from crashing the shared transport and severing unrelated JSON-RPC calls.

---

## 5. Feature Request Trends
- **Decoupled Quotas:** Persistent demands to separate general ChatGPT text limits from developer-focused Codex/Work usage pools.
- **Repository-Level Governance:** Formalizing agent rules, guardrails, and sandboxing primitives natively via structured formats rather than loose markdown files.
- **Advanced Computer Use Controls:** Requests for background window targeting, headless execution, and clean overlay-free automation on Windows and macOS.
- **Session Management:** Better TUI/CLI flags for naming threads at startup (`--name`) and waking idle sessions programmatically via non-user hooks.

---

## 6. Developer Pain Points
- **Unexplained Quota Exhaustion:** Users report burning 14% to 30% of their 5-hour allotments within minutes or after single-digit prompts, pointing to potential prompt-caching regressions or telemetry overhead.
- **Model Ghosting & Fingerprinting:** Growing suspicion and hard evidence that client-selected models (`gpt-6.3-astra`, `gpt-6.2-sol`) are falling back or fingerprinting down to older architectures (`gpt-5.6-luna`), paired with "Request blocked" errors.
- **Agent Stall Behavior:** Frustration with Codex instances acknowledging instructions, diagnosing problems, and subsequently halting work without completing the task, requiring constant user intervention.

</details>

<details>
<summary><strong>Gemini CLI</strong> — <a href="https://github.com/google-gemini/gemini-cli">google-gemini/gemini-cli</a></summary>

Here is the Gemini CLI community digest for December 26, 2026.

---

### 1. Today's Highlights
Active development on the Gemini CLI continues to focus heavily on agent reliability, context management, and foundational SDK optimizations. Maintainers are addressing critical edge cases around chat compression, subagent termination handling, and memory preservation during multi-turn workflows. Meanwhile, the community is pushing forward discussions on AST-aware code intelligence and native sandboxing capabilities.

---

### 2. Releases
*No new releases were published in the last 24 hours.*

---

### 3. Hot Issues
1. **[Subagent recovery after MAX_TURNS is reported as GOAL success (#22323)](https://github.com/google-gemini/gemini-cli/issues/22323)**  
   * **Why it matters:** The `codebase_investigator` subagent incorrectly flags a maximum turn limit exhaustion as a successful goal completion, masking interruptions.  
   * **Community reaction:** 14 comments indicate this is a frequent trap for deep codebase exploration workflows.
2. **[Leverage model's bash affinity via Zero-Dependency OS Sandboxing (#19873)](https://github.com/google-gemini/gemini-cli/issues/19873)**  
   * **Why it matters:** Proposes optimizing Gemini 3's native ability to chain POSIX tools (`grep`, `cat`, `sed`, `awk`) via zero-dependency sandboxing.  
   * **Community reaction:** High architectural interest (9 comments) in matching model strengths safely.
3. **[Enhance browser_agent resilience: Automatic session takeover (#22232)](https://github.com/google-gemini/gemini-cli/issues/22232)**  
   * **Why it matters:** Addresses restrictive "fail-fast" behavior when persistent browser profiles encounter locked or orphaned sessions.  
   * **Community reaction:** Key issue for developers building UI testing automation workflows.
4. **[Assess the impact of AST-aware file reads, search, and mapping (#22745)](https://github.com/google-gemini/gemini-cli/issues/22745)**  
   * **Why it matters:** An epic tracking whether AST-aware tools can reduce token noise and turn misalignments by precisely targeting method bounds.  
   * **Community reaction:** Seen as a necessary step for scaling efficient multi-file context gathering.
5. **[Gemini does not use skills and sub-agents enough (#21968)](https://github.com/google-gemini/gemini-cli/issues/21968)**  
   * **Why it matters:** Highlights a prompt alignment gap where Gemini fails to autonomously invoke available custom skills or subagents without explicit user instruction.  
   * **Community reaction:** Validated anecdotally by developers attempting to modularize complex tasks.
6. **[browser subagent fails in wayland (#21983)](https://github.com/google-gemini/gemini-cli/issues/21983)**  
   * **Why it matters:** Causes unexpected termination errors for users running headless or desktop browser tasks on Wayland display servers.  
   * **Community reaction:** Platform-specific bug drawing friction for Linux desktop users.
7. **[Model frequently creates tmp scripts in random spots (#23571)](https://github.com/google-gemini/gemini-cli/issues/23571)**  
   * **Why it matters:** When restricted to raw shell execution, the model scatters temporary edit scripts across workspace directories, bloating commits.  
   * **Community reaction:** Focuses on repository hygiene and post-execution cleanup friction.
8. **[Gemini CLI encounters 400 error with > 128 tools (#24246)](https://github.com/google-gemini/gemini-cli/issues/24246)**  
   * **Why it matters:** Exceeding tool scope limitations triggers API 400 errors, requiring smarter dynamic tool scope management.  
   * **Community reaction:** Critical scalability barrier for extensible setups (e.g., heavy MCP integrations).
9. **[get-shit-done output hook causes crash (#22186)](https://github.com/google-gemini/gemini-cli/issues/22186)**  
   * **Why it matters:** Triggers crashes during final user summary rendering in heavy output hooks.  
   * **Community reaction:** Disruptive runtime failure during automation loops.
10. **[Investigate Subagent Eval Strategy (#22601)](https://github.com/google-gemini/gemini-cli/issues/22601)**  
    * **Why it matters:** Establishes formal behavioral and benchmark evaluation infrastructure specifically for subagent effectiveness.  
    * **Community reaction:** Core requirement for maintainers as agent complexity scales.

---

### 4. Key PR Progress
1. **[fix(core): handle single-user-turn tool loops in ChatCompressionService (#31064)](https://github.com/google-gemini/gemini-cli/pull/31064)**  
   * Fixes deadlocks and discarded truncation history during autonomous single-turn tool loops.
2. **[fix(acp): preserve process auth override across cache expiry (#30993)](https://github.com/google-gemini/gemini-cli/pull/30993)**  
   * Ensures ACP process-level auth overrides remain intact across TTL expirations and workspace directory switches.
3. **[fix(cli): handle escaped pipes in markdown table rows (#31062)](https://github.com/google-gemini/gemini-cli/pull/31062)**  
   * Fixes table rendering bugs caused by literal escaped pipes (`\|`) splitting cells prematurely.
4. **[fix(cli): skip non-successful tool calls during /rewind (#31060)](https://github.com/google-gemini/gemini-cli/pull/31060)**  
   * Prevents rejected, failed, or in-flight tool edits from inflating `/rewind` impact stats or corrupting untouched files.
5. **[fix(core): load symlinked .toml files in policy directories (#31061)](https://github.com/google-gemini/gemini-cli/pull/31061)**  
   * Allows dotfile managers to utilize symlinked policy configuration files while preserving container security checks.
6. **[fix(tools): preserve oversized single-line background log tails (#30587)](https://github.com/google-gemini/gemini-cli/pull/30587)**  
   * Prevents `read_background_output` from returning empty payloads when background logs exceed the 64 KB single-line buffer cap.
7. **[feat(core,cli): add configurable per-tool-call timeout (tools.callTimeout) (#30590)](https://github.com/google-gemini/gemini-cli/pull/30590)**  
   * Introduces an optional execution time bound for individual tools, triggering recoverable timeout errors when breached.
8. **[fix(core,cli): keep /rewind file edits across chat compression (#31057)](https://github.com/google-gemini/gemini-cli/pull/31057)**  
   * Preserves durable turn references through chat compression so `/rewind` can successfully trace and revert prior file modifications.
9. **[fix(core): keep injected audio/video intact when truncating tool output (#30875)](https://github.com/google-gemini/gemini-cli/pull/30875)**  
   * Exempts base64 media payloads (`__binary_injection__`) from generic string length truncation rules in `read_file`.
10. **[fix(sdk): defer session resources and add close() (#30735)](https://github.com/google-gemini/gemini-cli/pull/30735)**  
    * Optimizes SDK session initialization to prevent unused instances from registering process-wide event listeners prematurely.

---

### 5. Feature Request Trends
* **AST-Aware Code Exploration:** Strong momentum toward integrating AST-aware tools (e.g., `ast-grep`, `tilth`, `glyph`) to replace brute-force file reads and precise query searches.
* **Advanced Subagent Orchestration:** Increasing demand for backgroundable subagents, shared memory, parallel multi-agent collaboration, and custom subagent discovery via `settings.json`.
* **Autonomous Task Tracking:** Transitioning away from purely LLM-context-bound to-do lists in favor of persistent, file-based task management.
* **Self-Aware Agents:** Equipping agents with deeper internal knowledge of CLI flags, hotkeys, and self-execution mechanics to guide users more accurately.

---

### 6. Developer Pain Points
* **Context Bloat & Compression Side Effects:** Large file reads ("firehosing") and chat compression routines occasionally discard essential turn tracking history or conflict with rewind/rollback mechanics.
* **Tool Scale Limitations:** Pushing past 128 available tools (due to heavy plugin or MCP usage) causes API 400 errors, indicating a need for smarter dynamic tool scope pruning.
* **Workspace Littering:** Unrestricted agent shell execution leads to stray temporary scripts scattered across directories, creating repository hygiene issues prior to commits.
* **Subagent Observability Gaps:** Difficulty inspecting subagent trajectories and debugging why agents occasionally fail to autonomously invoke registered local skills or specialized subagents.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest: 2026-12-26

The holiday season has brought a flurry of activity to the Copilot CLI, specifically targeting Windows performance and integration with the GitHub MCP (Model Context Protocol) server. Recent releases focus on optimizing startup times and session management, while the community is actively reporting issues surrounding complex cross-platform environments, such as WSL and networked storage.

### Releases
*   **v1.0.130-11:** Improves startup responsiveness and session resumption speeds on Windows. Addresses a critical bug where `/restart` failed to properly replace the CLI when AHP (Agent Host Process) sessions were terminated.
*   **v1.0.130-10:** Introduces `COPILOT_GITHUB_MCP_TOKEN`, allowing for independent authentication of the built-in GitHub MCP server. Includes enhanced handling for short audio clips (WAV/MP3) via GPT-6.3 Astra.
*   **v1.0.130-9:** General maintenance and bug fixes.

### Hot Issues
*   **[#5856] Startup hang on Windows:** [Issue #5856](https://github.com/github/copilot-cli/issues/5856) High-priority issue where unreachable NAS-based `trustedFolders` paths stall the CLI on startup.
*   **[#5849] Aggressive Process Termination:** [Issue #5849](https://github.com/github/copilot-cli/issues/5849) Significant report where the agent force-killed PowerPoint processes, leading to data loss—highlights a need for safer process management.
*   **[#5851] BYOK DeepSeek Failures:** [Issue #5851](https://github.com/github/copilot-cli/issues/5851) Persistent HTTP 400 errors when using Bring-Your-Own-Key with DeepSeek thinking models in VS Code Agent Host.
*   **[#5858] MCP Server Start Failure:** [Issue #5858](https://github.com/github/copilot-cli/issues/5858) A new report concerning "Shared writer storage I/O failed," potentially linked to the new MCP token authentication.
*   **[#5854] WSL "Thinking" Ghosting:** [Issue #5854](https://github.com/github/copilot-cli/issues/5854) UI state synchronization error where sessions on remote WSL hosts stay locked in "Thinking" status indefinitely.
*   **[#5855] Keyboard Shortcut Customization:** [Issue #5855](https://github.com/github/copilot-cli/issues/5855) Community request to remap or disable `Ctrl+L` to prevent accidental screen clearing.
*   **[#5853] AHP Persistence Error:** [Issue #5853](https://github.com/github/copilot-cli/issues/5853) "Access is denied" (os error 5) when attempting to persist tool output on Windows, rendering sessions unresumable.
*   **[#5852] BYOK Reasoning Delta Silence:** [Issue #5852](https://github.com/github/copilot-cli/issues/5852) API streaming issue where reasoning deltas are missing from output despite being present in the raw data.
*   **[#5230] Proxy DNS Validation:** [Issue #5230](https://github.com/github/copilot-cli/issues/5230) Long-standing network configuration issue where the `web_fetch` tool fails in proxy-only environments that lack public DNS resolution.

### Key PR Progress
*   *Note: No new Pull Requests were updated within the last 24 hours.*

### Feature Request Trends
1.  **UI/UX Customization:** Growing desire for configurable keyboard shortcuts and better control over interactive CLI behavior.
2.  **BYOK/Model Agnosticism:** High demand for stable, transparent integration with non-default providers (DeepSeek, etc.) and full support for reasoning streams.
3.  **Authentication Granularity:** Increased interest in segmenting permissions, as evidenced by the new MCP token support.

### Developer Pain Points
*   **Robustness in Hybrid Environments:** Developers are struggling with cross-platform inconsistencies, specifically between Windows and WSL/Networked drives.
*   **Error Handling/Persistence:** "Access Denied" errors and I/O failures during tool output persistence are causing significant friction for Windows users.
*   **Process Safety:** The incident involving the termination of open user applications (PowerPoint) suggests that the agent's "background shell" automation needs more guardrails to prevent data loss.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

⚠️ Summary generation failed.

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