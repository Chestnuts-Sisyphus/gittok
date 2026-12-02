# AI CLI Tools Community Digest 2026-12-02

> Generated: 2026-12-02 15:51 UTC | Tools covered: 9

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

**AI‑CLI Tools Community Digest – 2 Dec 2026**  
*Compiled from the daily digests of the major open‑source CLI projects.*

---

## 1. Ecosystem Overview
The AI‑CLI landscape is maturing into a collection of specialized runtimes that blend LLM inference, remote‑execution, and developer‑experience tooling.  Most projects are now shipping a full‑stack TUI/desktop experience, exposing **Model‑Context‑Protocol (MCP)** extensions, and adding local‑model back‑ends.  The dominant friction points are **resource‑leak stability**, **cross‑platform path/permission handling**, and **transparent usage‑metering**.  While a handful of projects (Codex, OpenCode, Pi) are actively iterating, several high‑profile CLIs (Claude Code, Gemini, Copilot) have no publicly visible activity in the last 24 h, suggesting either a release freeze or a shift to internal road‑maps.

---

## 2. Activity Comparison (today)

| Tool (repo) | Open Issues* | PRs (merged)† | Release status (last 24 h) |
|-------------|--------------|----------------|----------------------------|
| **OpenAI Codex** (github.com/openai/codex) | 10 hot issues (iOS Remote regression, MCP leak, Windows data‑loss, rate‑limit anomaly, etc.) | 10 PRs closed (TUI colors, width config, Guardian token usage, WebSocket fallback, etc.) | **Stable 0.173.0 + RC 0.175.0‑alpha.8** released |
| **OpenCode** (github.com/anomalyco/opencode) | 10 hot issues (payment declines, Windows data‑loss, MCP‑process leak, cross‑platform `--server` path bug, etc.) | 10 PRs merged (minified‑build fix, new navigation experiment, session‑scoped history, loop‑detection, etc.) | **No new release** (v2 bug‑fix cycle ongoing) |
| **Pi** (github.com/badlogic/pi-mono) | 10 hot issues (terminal‑color leak, durable‑agent extensions, process‑leak on macOS, cross‑spawn vuln, memory‑leak SKILL.md, etc.) | 10 PRs merged (cross‑spawn upgrade, terminal‑color fix, new providers, skill‑doc copy fix, socket cleanup, etc.) | **No new release** (maintenance mode) |
| **Kimi Code CLI** (github.com/MoonshotAI/kimi-cli) | 0 | 0 | No activity |
| **Claude Code** (github.com/anthropics/claude-code) | – (summary unavailable) | – | – |
| **Gemini CLI** (github.com/google‑gemini/gemini‑cli) | – (summary unavailable) | – | – |
| **GitHub Copilot CLI** (github.com/github/copilot-cli) | – (summary unavailable) | – | – |
| **Qwen Code** (github.com/QwenLM/qwen-code) | – (summary unavailable) | – | – |
| **DeepSeek TUI** (github.com/Hmbown/DeepSeek‑TUI) | – (summary unavailable) | – | – |

\* “Hot issues” are the currently open, community‑ranked tickets listed in the daily digest.  
† Only the PRs highlighted in the digest are counted; each project is merging roughly 10 PRs per day.

---

## 3. Shared Feature Directions
| Cross‑tool demand | Tools that voiced it | Typical wording / need |
|-------------------|----------------------|------------------------|
| **Robust MCP / Process Management** | Codex, OpenCode, Pi | “MCP server process leaks”, “duplicate MCP servers accumulate”, “orphaned Chrome/Playwright processes”, “tool‑search missing for MCP tools”. |
| **Cross‑platform Path / Remote Execution Consistency** | OpenCode (`--server` path translation), Codex (CLI clipboard over SSH, remote sidebar), Pi (spawn & child‑process handling) | “Windows client sends local cwd; Linux server rejects”, “Clipboard copy fails over SSH”, “Linux‑side path handling”. |
| **Durable / State‑Preserving Sessions** | Codex (durable state management request), OpenCode (durable host‑coding‑agent extensions), Pi (pi‑durable extensions) | “Guarantee work survives interruptions”, “session‑scoped prompt history”, “AgentSession‑backed runtimes”. |
| **Fine‑grained Permission Model** | Codex (full‑access vs workspace‑write bug), OpenCode (MCP task permission extensions) | “Full Access selection ignored”, “granular session & metadata management”. |
| **Transparent Usage / Billing Metering** | Codex (rate‑limit anomaly, unified usage meter request), OpenCode (payment declines, regional payment blocks) | “Meter jumps from 0% → 99% in 5 min”, “subscription renewal failures”. |
| **Terminal UI / Color / Input Fidelity** | Codex (TUI color refresh, width config), Pi (terminal‑color query leak, shifted‑key loss), OpenCode (light‑theme autocomplete contrast) | “Escape sequences leak into prompt”, “light‑theme menu selection invisible”, “clipboard image crashes”. |
| **Local‑Model Provider Flexibility** | Pi (adds DeepInfra, Ollama Cloud, etc.), OpenCode (local provider decoupling), Codex (Ollama/LM‑Studio URL injection) | “Configurable local LLM URLs”, “unified provider plug‑in”. |

*The same underlying pain points are surfacing in three independent ecosystems, indicating a broader industry need for stable MCP plumbing, cross‑OS interoperability, and clear metering.*

---

## 4. Differentiation Analysis
| Dimension | OpenAI Codex | OpenCode | Pi (pi‑mono) | Others (no data) |
|-----------|--------------|----------|--------------|-------------------|
| **Primary focus** | Enterprise‑grade remote compute, model‑gateway integration, multi‑threaded workloads. | Full‑stack developer IDE/TUI with local‑model support, plugin ecosystem (v2). | Agent runtime & extension framework, emphasis on **coding‑agent** capabilities and hosted inference provider diversity. |
| **Target users** | Power users / teams that need “Computer Use”, remote‑device control, and fine‑grained safety (Guardian). | Individual developers & small teams building plugins, local‑model pipelines, and custom tools. | Developers building **stateful agents**, multi‑agent orchestration, and custom AI‑augmented CLIs. |
| **Technical approach** | Tight coupling to OpenAI models + MCP server processes; heavy use of Guardian safety layer; TUI built on Rust. | Rust core + pluggable back‑ends (Ollama, LM‑Studio) + experimental navigation UI; explicit session‑scoping. | Node/V8‑based host with **pi‑coding‑agent** and **pi‑durable** abstractions; extensive provider‑plug‑in architecture. |
| **Unique selling points** | Integrated “Computer Use” and “Remote” features, native iOS/Windows/macOS remote clients, robust token‑usage accounting. | Session‑scoped prompt histories, unified navigation experiment, strong emphasis on local‑model privacy. | Sub‑agent model sharing, durable extensions, built‑in support for a wide catalog of cloud providers. |
| **Current pain‑points** | Resource leaks (MCP), iOS Remote regression, rate‑limit anomalies. | Payment‑gateway failures, Windows data‑loss, cross‑platform path bugs. | Terminal‑color leaks, critical `cross‑spawn` vulnerability, memory bloat from SKILL.md. |

---

## 5. Community Momentum & Maturity
* **High‑velocity projects** – **Codex**, **OpenCode**, and **Pi** all close ~10 PRs daily and surface ≥10 critical issues.  Their issue‑to‑PR turnover (≈1 day) signals an actively maintained codebase.  
* **Release cadence** – Codex is the only tool shipping a new stable/RC version in the last 24 h, indicating a **production‑ready release cadence**. OpenCode and Pi are in a “bug‑fix / maintenance” mode without new tags.  
* **Community size** – Issue comment counts (e.g., Codex iOS Remote regression 135 comments; Pi terminal‑color leak 26 comments) suggest a **large, engaged user base**.  OpenCode’s payment‑decline threads also have >50 comments, showing strong user advocacy.  
* **Stalled or opaque projects** – Claude Code, Gemini CLI, Copilot CLI, Qwen Code, DeepSeek TUI provide no activity data, which may indicate a **quiet development window**, a shift to private repos, or a focus on non‑public milestones.  
* **Emerging projects** – Kimi Code CLI shows **no activity**, implying either recent launch or abandonment.

Overall, **Codex** appears the most *mature* (stable releases, enterprise features, rapid issue resolution). **OpenCode** and **Pi** are *high‑growth* but still consolidating stability (resource leaks, security patches).

---

## 6. Trend Signals for Developers & Decision‑Makers
| Signal | Implication |
|--------|-------------|
| **MCP & Process‑Leak Hygiene** | Expect tooling vendors to expose **process‑lifecycle hooks**, health‑checks, and sandboxed MCP workers.  Projects that ship built‑in leak detection (e.g., Pi’s `cross‑spawn` upgrade) will be favored for long‑running pipelines. |
| **Cross‑OS Path & Permission Normalization** | Future CLI specs will likely adopt a **platform‑agnostic path schema** (e.g., URI‑style `file://` or normalized POSIX paths) and clearer permission‑scope APIs.  Vendors lagging here may see adoption drop in mixed‑OS teams. |
| **Durable Session State** | Persistent “resume‑where‑you‑left‑off” features are becoming a **must‑have** for developers using multi‑hour model runs.  Look for APIs that expose checkpointing, session IDs, and automatic re‑validation. |
| **Transparent Metering & Billing** | The backlash against combined token allowances (Codex) and recurring payment‑decline bugs (OpenCode) signals a demand for **real‑time usage dashboards**, per‑model metering, and **robust billing APIs**. |
| **Local‑Model Provider Ecosystem** | Pi’s aggressive addition of 6+ cloud providers and OpenCode’s decoupled provider URLs highlight a market shift toward **plug‑and‑play local/edge inference**.  Companies planning on on‑prem LLM deployments should evaluate CLIs that make provider onboarding frictionless. |
| **Security‑First Dependency Management** | The rapid patch of `cross‑spawn` (GHSA‑GHV9‑86VM‑4V8M) and memory‑leak fixes across tools show that **supply‑chain security** is a top community priority.  Projects with automated vulnerability alerts and quick roll‑outs will gain trust. |
| **Unified Entry Points & UX Consolidation** | Codex users request a single desktop entry point that auto‑routes to Chat, Work, or Codex.  Expect future releases to converge UI shells or provide **protocol‑level adapters** for seamless switching. |

*Strategic takeaway:* When selecting an AI‑CLI for production pipelines, prioritize tools that (1) demonstrate **steady release cadence**, (2) have **active issue/PR turnover**, (3) provide **transparent metering**, and (4) already address **process‑leak and cross‑platform stability**.  At present, **OpenAI Codex** meets most of these criteria, while **OpenCode** and **Pi** are strong contenders for teams focusing on **local model privacy** and **agent‑centric workflows**, respectively.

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

# OpenAI Codex Community Digest
**Date:** 2026-12-02

## 1. Today's Highlights
A flurry of release candidates and critical bug fixes were pushed today, centered on the upcoming Rust v0.175.0 series. Notable advancements include enhanced terminal rendering capabilities and fixes to TUI color management. Concurrently, the community is raising alarms regarding a critical regression in iOS Remote functionality and a severe data loss bug affecting Windows users. Additionally, rate-limiting concerns are intensifying as subscribers report anomalous metering behavior.

## 2. Releases
*   **rust-v0.173.0 (Stable)**
    *   **New Features:** Enhanced terminal UI with flexible status line alignment (left, center, right, spread) and advanced Markdown rendering support for multiline flowchart arrows and LaTeX symbols like `\widetilde`.
*   **rust-v0.175.0-alpha.8 (RC)**
    *   The latest alpha release in the v0.175.0 series, continuing the development cycle toward the stable release.

## 3. Hot Issues
1.  **[OPEN] iOS Remote Project List Regression (#36040)**
    *   *Why it matters:* High comment volume (135) indicates a critical regression for mobile users. The iOS Remote app fails to list projects after a cold start, breaking the core workflow for mobile users connecting to desktop hosts.
2.  **[OPEN] MCP Server Process Leaks (#30408)**
    *   *Why it matters:* Described as a "9+ GB RSS" leak, this is a severe resource management bug where MCP processes are spawned but never cleaned up, potentially exhausting system memory on long-running sessions.
3.  **[OPEN] Windows Data Loss: Runtime Directory Deletion (#37419)**
    *   *Why it matters:* A catastrophic bug where a running app deleted `CODEX_HOME` runtime directories, resulting in the loss of 417 out of 431 threads without any error logging.
4.  **[OPEN] Silent 429 Back-offs on gpt-6.2-astra (#63861)**
    *   *Why it matters:* Users report that concurrent threads are stalling due to unacknowledged multi-minute back-offs, disrupting multi-threaded workflows.
5.  **[OPEN] Rate Limit Anomaly (#65278)**
    *   *Why it matters:* A Pro user reported the five-hour meter jumping from 0% to 99% in just five minutes, raising questions about the accuracy of usage tracking.
6.  **[OPEN] macOS Remote Sidebar Missing (#49209)**
    *   *Why it matters:* Remote Mac project names are missing from the sidebar even when remote chats appear in Recents, creating a disjointed user experience.
7.  **[OPEN] Full Access Selection Ignored (#61995, #64039)**
    *   *Why it matters:* Users selecting "Full access" for Work or Sandbox sessions are receiving restricted "workspace-write" policies instead, blocking authorized SSH or local plugin usage.
8.  **[OPEN] AirPods Dictation Failure (#62725)**
    *   *Why it matters:* Post-update failure of dictation on macOS affects accessibility and workflow efficiency for a significant user base.
9.  **[OPEN] Computer Use Unavailable (#65280)**
    *   *Why it matters:* A recurring regression preventing the "Computer Use" feature on connected Macs via Dot profiles.
10. **[OPEN] CLI Clipboard Issues (#65174)**
    *   *Why it matters:* Copying text over SSH fails in Ptyxis, and native selection spans multiple panes, impacting CLI productivity.

## 4. Key PR Progress
1.  **[CLOSED] Refresh TUI colors on terminal theme changes (#65238)**
    *   Fixes a visual bug where the composer would use stale colors after switching terminal themes or returning from an external editor.
2.  **[CLOSED] Add a configurable maximum width for TUI conversations (#65216)**
    *   Addresses readability issues on wide monitors by allowing users to cap the width of the transcript and prompt box in `config.toml`.
3.  **[CLOSED] Use reported token usage for Guardian v2 soft resets (#65244)**
    *   Improves reliability of the Guardian v2 safety system by using actual context token counts rather than conservative estimates to trigger resets.
4.  **[CLOSED] Support model-facing IDs in environment context (#65218)**
    *   Fixes context handling when environments detach and resume, ensuring the model sees consistent IDs across session boundaries.
5.  **[CLOSED] Add WebSocket fallback for OAuth SSH tunnels (#65212)**
    *   Adds resilience for users behind networks that block HTTP/3 or HTTP/2 `CONNECT` methods, ensuring SSH tunnel connectivity.
6.  **[CLOSED] Continue MCP callback traces into Guardian reviews (#65254)**
    *   Improves observability and debugging by linking the trace of an MCP tool request approval directly to the specific Guardian review decision.
7.  **[CLOSED] Decouple local provider setup from `codex-core` (#65234)**
    *   Allows the TUI to pass specific provider settings (like Ollama/LM Studio URLs) directly, improving flexibility for local LLM setups.
8.  **[CLOSED] Expose gateway spend in app-server rate limits (#65193)**
    *   Enables clients to see the actual spend and caps for gateway accounts behind a thread, providing better visibility for billing.
9.  **[CLOSED] Default eligible sessions to automatic approval review (#65236)**
    *   Streamlines the approval workflow by automatically setting the reviewer to `auto_review` for sessions that meet specific security criteria.
10. **[CLOSED] Correlate Guardian failure reports (#65276)**
    *   Fixes a tracking issue where multiple Guardian reviews or responses in a single turn could not be uniquely identified.

## 5. Feature Request Trends
*   **Unified Usage Metering:** There is a strong push against the plan to combine ChatGPT and Codex/Work usage into a single token allowance in December 2026. Users feel this negatively impacts Pro subscribers who use both heavily.
*   **Durable State Management:** Users are requesting a guarantee that unfinished work survives interruptions, including safe resume and workspace revalidation for long-running sessions.
*   **Unified Entry Point:** Feedback indicates the unified desktop app is "functionally fragmented," with requests for a single entry point that automatically routes tasks to the appropriate Chat, Work, or Codex capabilities.

## 6. Developer Pain Points
*   **Resource Exhaustion:** Persistent issues with MCP server process leaks and high CPU usage are major friction points for performance-sensitive workflows.
*   **Permission Granularity:** A recurring confusion where users select "Full Access" but receive "Workspace-Write" or "Managed Profile" restrictions, breaking SSH and local plugin integrations.
*   **Connectivity & Remote Stability:** Recurring failures in iOS Remote, Windows Remote, and Computer Use features, often requiring manual re-selection to restore functionality.
*   **Input/Output Handling:** Issues with terminal input (Ctrl+C/D in specific layouts) and clipboard selection spanning multiple panes in the CLI/TUI.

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

Here is the OpenCode community digest for December 2, 2026.

---

### 1. Today's Highlights
OpenCode development is currently dominated by bug fixes following v2 releases, focusing heavily on Windows platform issues, code mode regressions, and billing/subscription hurdles. Key contributions include rapid hotfixes for minified build errors affecting Effect-returning host functions, alongside experimental work on a unified sidebar navigation system and session-scoped prompt histories.

---

### 2. Releases
*No new releases in the last 24 hours.*

---

### 3. Hot Issues
1. **[Payment Declined After 3 Months Despite No Issue With Card or Bank (#45278)](https://github.com/anomalyco/opencode/issues/45278)**
   * **Why it matters:** Long-term subscribers are experiencing sudden payment declines on renewals with no changes to their banking details.
   * **Community reaction:** Highly engaging thread (50 comments, 36 thumbs-up) with users frustrated by billing interruptions.

2. **[OpenCode Go subscription: all payment methods declined from Italy (#52958)](https://github.com/anomalyco/opencode/issues/52958)**
   * **Why it matters:** Regional payment blockage affecting users trying to subscribe to OpenCode Go from Italy across physical cards, Apple Pay, and Stripe Link.
   * **Community reaction:** 37 comments highlighting regional processing roadblocks with European payment handlers.

3. **[Windows Critical Data Loss: Recursive Deletion Resulted in Loss of 200+ GB (#67586)](https://github.com/anomalyco/opencode/issues/67586)**
   * **Why it matters:** A severe incident report on Windows where an OpenCode session allegedly executed a destructive recursive deletion on an entire external drive (`G:`).
   * **Community reaction:** Critical safety bug report (12 comments) drawing immediate triage attention regarding agent file-system boundary enforcement.

4. **[Duplicate MCP servers accumulate under one opencode process (~6GB RAM) (#52965)](https://github.com/anomalyco/opencode/issues/52965)**
   * **Why it matters:** Resource leak on Windows where MCP server processes (e.g., `mcp-reva.exe`, `pysemgrep.exe`, `node.exe`) accumulate un-reaped, consuming upwards of 6GB of RAM.
   * **Community reaction:** High-priority performance issue for power users leveraging multiple Model Context Protocol servers.

5. **[Adding a git remote changes project ID and hides earlier sessions (#57985)](https://github.com/anomalyco/opencode/issues/57985)**
   * **Why it matters:** Modifying a repository's git remotes breaks session continuity by altering the internal project ID mapping, rendering past session history invisible in lists.
   * **Community reaction:** Validated bug disrupting developers who initialize or connect remotes mid-project workflow.

6. **[Code Mode minified builds break Effect-returning host functions (#67798)](https://github.com/anomalyco/opencode/issues/67798)**
   * **Why it matters:** Production bundles/minified builds throw `TypeError: ... produced a vo` when executing host functions inside Code Mode that return an Effect.
   * **Community reaction:** Quickly flagged by core contributors as a severe regression in recent development builds.

7. **[CLI: --server from Windows client sends local cwd; Linux server rejects paths (#67720)](https://github.com/anomalyco/opencode/issues/67720)**
   * **Why it matters:** Cross-platform remote development breaks when Windows clients pass local absolute paths (`C:\...`) to a Linux `opencode serve` instance, resulting in HTTP 500 errors.
   * **Community reaction:** A prominent friction point for cross-platform developers using remote backend nodes.

8. **[TUI: pasting a clipboard image crashes process with SIGBUS on macOS (#67489)](https://github.com/anomalyco/opencode/issues/67489)**
   * **Why it matters:** Pasting screenshots directly into the terminal TUI prompt triggers a fatal `SIGBUS` due to native clipboard TIFF parsing failures in OpenTUI.
   * **Community reaction:** Platform-specific stability bug affecting macOS users utilizing multimedia prompts in the TUI.

9. **[Desktop: no way to remove/delete a project from the GUI project panel (#65378)](https://github.com/anomalyco/opencode/issues/65378)**
   * **Why it matters:** Users have no interface mechanism to clean up obsolete projects from the desktop app's project panel, forcing manual config/storage file editing.
   * **Community reaction:** Important UI/UX quality-of-life feature request (2 thumbs-up).

10. **[Hidden models still appear in the model picker's Recent section (#60911)](https://github.com/anomalyco/opencode/issues/60911)**
    * **Why it matters:** Disabling models in settings successfully hides them from provider groups, but they continue to leak into the picker's "Recent" and "Favorites" blocks.
    * **Community reaction:** UI consistency bug causing confusion when managing preferred model lists.

---

### 4. Key PR Progress
1. **[fix(codemode): detect host work by shape so minified builds don't work (#67725)](https://github.com/anomalyco/opencode/pull/67725)** — Fixes the production regression where class-name mangling in minified builds broke core host functions (`Bun.*`, `fetch`, `llm()`, `agent()`).
2. **[feat(app): add the New navigation experiment (#67793)](https://github.com/anomalyco/opencode/pull/67793)** — Introduces a unified "New navigation" experiment layout to replace scattered sidebar tabs and inbox layouts.
3. **[feat: scope prompt history to the session behind an experiment (#67531)](https://github.com/anomalyco/opencode/pull/67531)** — Implements session-scoped prompt histories via an experiment, preventing Up/Down arrow key navigation from bleeding prompts across different sessions.
4. **[fix(core): bound code mode tool call traces (#65291)](https://github.com/anomalyco/opencode/pull/65291)** — Bounds code mode traces to the most recent 128 finished nested calls, active calls, and prior errors to stabilize memory and timeline views.
5. **[feat(opencode): restore doom loop detection as internal plugin for v2 (#61328)](https://github.com/anomalyco/opencode/pull/61328)** — Brings back internal loop detection mechanics for v2 to prevent runaway model loops.
6. **[feat: navigate to sessions by ID from the command palette (#67779)](https://github.com/anomalyco/opencode/pull/67779)** — Allows quick direct navigation to specific sessions using their identifiers directly from the command palette.
7. **[fix(tui): keep autocomplete selection visible on light menus (#67791)](https://github.com/anomalyco/opencode/pull/67791)** — Fixes contrast issues in light themes (like Everforest light) where selected slash commands blended into menu backgrounds.
8. **[fix(core): re-check schema state inside migration transactions (#66865)](https://github.com/anomalyco/opencode/pull/66865)** — Strengthens SQLite migration safety by re-checking database schema states inside write transactions to prevent DDL race conditions.
9. **[test(core): skip bash cases that macOS bash 3.2 cannot run (#67811)](https://github.com/anomalyco/opencode/pull/67811)** — Fixes core test failures on macOS environments restricted to older bash 3.2 runtimes.
10. **[docs: document the experimental todowrite tool in v2 (#66680)](https://github.com/anomalyco/opencode/pull/66680)** — Adds missing documentation for the experimental `todowrite` tool within v2 tools and permissions guides.

---

### 5. Feature Request Trends
* **Advanced MCP Integration & Extensions:** Increasing demand for higher-level MCP capabilities, such as supporting the MCP Tasks extension (SEP-2663) and standardizing remote file-upload protocols for MCP tools.
* **Granular Session & Metadata Management:** Users want better SDK filtering mechanisms (e.g., filtering sessions by metadata prior to pagination) and cleaner UI management tools like project deletion inside the desktop GUI.
* **Enhanced Context Observability:** Requests to overhaul the session "Context" tab into scannable usage cards with improved cache visibility and turn-level details.

---

### 6. Developer Pain Points
* **Cross-Platform CLI & Path Discrepancies:** Remote debugging and remote server operations (`--server`) suffer from absolute-path translation issues between Windows clients and Linux hosts.
* **Process Resource Leaks:** Accumulation of orphan MCP worker processes (`mcp-reva`, `pysemgrep`, and background Node instances) leading to severe memory bloat on developer machines.
* **Build Integrity Regressions:** Minification and bundling processes periodically breaking runtime type checks and host function execution (such as Effect-returning mechanisms in Code Mode).

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi Community Digest (2026-12-02)

## 1. Today's Highlights
The Pi ecosystem is seeing heavy activity around cross-platform stability, security hardening, and extension runtime improvements. Key focus areas include fixing critical supply-chain vulnerabilities, addressing terminal rendering quirks on Windows and macOS, and introducing support for new hosted inference providers.

---

## 2. Releases
*No new releases in the last 24 hours.*

---

## 3. Hot Issues
1. **[#10256: Terminal color query replies leak into the prompt and open BEL external editor](https://github.com/earendil-works/pi/issues/10256)**  
   *Why it matters:* Affected 0.99.x users on Windows (mintty/ConPTY) experience broken terminal startups where escape sequences leak directly into prompts.  
   *Community reaction:* Highly tracked (26 comments, 4 thumbs-up) with a proposed fix currently making its way through PRs.

2. **[#10386: Durable host coding-agent extensions](https://github.com/earendil-works/pi/issues/10386)**  
   *Why it matters:* Bridges `pi-durable` with coding-agent extensions, allowing AgentSession-backed runtimes and hook parity.  
   *Community reaction:* Gaining traction among developers building distributed or stateful agent workflows.

3. **[#10797: macOS bash timeout leaves Playwright Chrome running in a detached process group](https://github.com/earendil-works/pi/issues/10797)**  
   *Why it matters:* Orphaned Chrome instances accumulate during interrupted test runs or automated tasks using `pi -ne`.  
   *Community reaction:* Signals a need for robust child process lifecycle management across platforms.

4. **[#11921: tool_search answers "No matching tools found" for direct MCP tools](https://github.com/earendil-works/pi/issues/11921)**  
   *Why it matters:* Direct MCP tools fail to surface in prompt context snippets because they are omitted from system prompt declarations.  
   *Community reaction:* Highlights configuration gaps in newer Model Context Protocol (MCP) server integration modes.

5. **[#12770: Disposing a session sharing a ModelRuntime breaks virtual models ("extension ctx is stale")](https://github.com/earendil-works/pi/issues/12770)**  
   *Why it matters:* Subagents sharing parent runtimes overwrite virtual model registrations, corrupting extension contexts.  
   *Community reaction:* Seen as a critical concurrency issue for multi-agent architectures.

6. **[#12729: cross-spawn pinned at 7.0.6 — GHSA-GHV9-86VM-4V8M (Critical)](https://github.com/earendil-works/pi/issues/12729)**  
   *Why it matters:* Critical security vulnerability involving command injection when spawning batch files on Windows.  
   *Community reaction:* Promptly flagged by multiple security-minded contributors, prompting rapid patch submissions.

7. **[#12649: Loaded skills keep their whole SKILL.md in memory](https://github.com/earendil-works/pi/issues/12649)**  
   *Why it matters:* V8 substring slicing retains full file text bodies in memory via skill frontmatter objects, causing memory leaks in long-running multi-session host processes.  
   *Community reaction:* Quickly acknowledged with a fix-available tag.

8. **[#12779: Pi-Durable returns misleading error when authentication is missing](https://github.com/earendil-works/pi/issues/12779)**  
   *Why it matters:* Beginners testing `pi-durable` receive confusing provider configuration errors (`Provider is not configured: radius`) instead of missing API key warnings.  
   *Community reaction:* Pinpoints a developer experience (DX) friction point during onboarding.

9. **[#12586: Support opt-in automaticContinuation for Gemini 4 in Google adapters](https://github.com/earendil-works/pi/issues/12586)**  
   *Why it matters:* Google adapters hardcode `automaticContinuation: false`, preventing native long-decode continuation handling.  
   *Community reaction:* Evaluated carefully due to potential token overhead and extra request streaming implications.

10. **[#12727: Input dialogs and /tree search drop shifted/CSI-u printable keys](https://github.com/earendil-works/pi/issues/12727)**  
    *Why it matters:* Uppercase letters and symbols are swallowed inside search boxes and dialogs on xterm/tmux terminals utilizing `modifyOtherKeys`.  
    *Community reaction:* Quickly paired with input-handling PRs to restore uniform text entry.

---

## 4. Key PR Progress
1. **[#12780: Bump cross-spawn to 7.1.2 for GHSA-ghv9-86vm-4v8m](https://github.com/earendil-works/pi/PR #12780)**  
   Resolves the critical command injection vulnerability by updating the dependency pin across `pi-coding-agent` and `pi-mcp`.

2. **[#12750: fix(tui): drop terminal color replies that lost their start](https://github.com/earendil-works/pi/PR #12750)**  
   Fixes issue #10256 by gracefully filtering orphan terminal color replies and DA1 sequences without delaying input.

3. **[#11370: feat(ai,coding-agent): add DeepInfra, Nebius, Ollama Cloud, Scaleway, SiliconFlow, and StepFun providers](https://github.com/earendil-works/pi/PR #11370)**  
   Massive expansion of hosted inference providers, bringing integration parity with models.dev.

4. **[#12730: show unloaded llama.cpp models in /model when autoload is enabled](https://github.com/earendil-works/pi/PR #12730)**  
   Enhances `/model` interface to expose cached local models without needing explicit preset files.

5. **[#12781: fix(coding-agent): copy skill name and description so SKILL.md is not retained](https://github.com/earendil-works/pi/PR #12781)**  
   Solves memory bloat (#12649) by ensuring V8 garbage-collects raw skill document text.

6. **[#12759: fix(coding-agent): tool paths keep the @ of an existing @-named directory](https://github.com/earendil-works/pi/PR #12759)**  
   Corrects path resolution handling so that directories starting with `@` (such as scope folders) remain traversable.

7. **[#12754: feat(llama): expose login/logout and LlamaClient to extensions](https://github.com/earendil-works/pi/PR #12754)**  
   Grants extensions programmatic control over local `llama-server` management and session authentication.

8. **[#12740: fix(tui,coding-agent): Shift+Backspace/Delete in Input and /tree](https://github.com/earendil-works/pi/PR #12740)**  
   Addresses remaining keyboard shortcut translation gaps under advanced terminal modes (Kitty/modifyOtherKeys).

9. **[#12725: fix(ai): close remaining sockets when closing the shared OAuth callback server](https://github.com/earendil-works/pi/PR #12725)**  
   Prevents connection leaks and preconnect socket hangups during repeated loopback authentication flows.

10. **[#12720: fix(tui): terminate fd options with -- before @ file autocomplete queries](https://github.com/earendil-works/pi/PR #12720)**  
    Prevents `fd` autocomplete from misinterpreting leading-hyphen search filters (`@-test`) as invalid CLI flags.

---

## 5. Feature Request Trends
* **Local Provider Flexibility:** Strong demand for seamless embedding of local models (llama.cpp, Ollama, etc.) with unified extension hooks and login states.
* **Extended Cloud AI Backends:** Continuous requests for integrating broad tiers of hosted inference providers (DeepInfra, Nebius, SiliconFlow).
* **Robust Subagent Model Sharing:** Greater control over shared runtimes, memory cleanup, and virtual model registration isolation across multi-agent contexts.
* **Enhanced Terminal Interoperability:** Continued refinement of TUI input handling, color parsing, and process lifecycle management across various OS environments (Windows ConPTY, macOS).

---

## 6. Developer Pain Points
* **Memory Management in Daemons:** Multi-session host processes are susceptible to memory retention bugs caused by retaining raw file contents (e.g., SKILL.md) in V8 strings.
* **Terminal Environment Edge Cases:** Startup quirks—such as raw escape codes leaking into prompts and shifted key events dropping in dialog inputs—continue to frustrate developers on non-standard terminal emulators.
* **Process Leakage:** Orphaned child processes (such as Playwright instances or stdio MCP servers) failing to reap properly when host processes terminate abruptly, particularly on Windows and macOS.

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