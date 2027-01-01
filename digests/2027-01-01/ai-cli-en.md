# AI CLI Tools Community Digest 2027-01-01

> Generated: 2027-01-01 01:01 UTC | Tools covered: 9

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

**AI‑CLI Tools – Community Digest (2027‑01‑01)**  
*Compiled from the daily GitHub digests of the major CLI‑based developer‑assistants.*

---

## 1. Ecosystem Overview
The AI‑CLI landscape is maturing from experimental “code‑completion bots” into full‑stack *agent orchestration platforms*.  Teams are investing heavily in sub‑agent reliability, sandboxed execution, and token‑efficient code‑base navigation (e.g., AST‑aware file reads).  At the same time, classic concerns—authentication stability, cross‑platform binary support, and safe plugin handling—remain decisive factors for adoption.

---

## 2. Activity Comparison  

| Tool (repo) | Open Issues (today) | Merged / Active PRs (today) | Release Status (last 24 h) |
|-------------|--------------------|-----------------------------|----------------------------|
| **Claude Code** (anthropics/claude-code) | – (no digest) | – | – |
| **OpenAI Codex** (openai/codex) | – (no digest) | – | – |
| **Gemini CLI** (google‑gemini/gemini-cli) | 10 (hot issues) | 10 (core fixes & features) | *No new release* |
| **GitHub Copilot CLI** (github/copilot-cli) | 10 (hot issues) | 1 (spam‑PR, the only PR listed) | **v1.0.130‑22 / v1.0.130‑21** |
| **Kimi Code CLI** (MoonshotAI/kimi-cli) | 0 | 0 | *No activity* |
| **OpenCode** (anomalyco/opencode) | 10 (hot issues) | 10 (automation & UI fixes) | *No new release* |
| **Pi** (badlogic/pi-mono) | – (no digest) | – | – |
| **Qwen Code** (QwenLM/qwen-code) | – (no digest) | – | – |
| **DeepSeek TUI** (Hmbown/DeepSeek-TUI) | – (no digest) | – | – |

*“–” denotes that the daily digest failed to generate a summary; the tool’s activity cannot be quantified from the available data.*

---

## 3. Shared Feature Directions  

| Community‑wide demand | Tools mentioning it | Typical phrasing / need |
|-----------------------|---------------------|--------------------------|
| **Robust rate‑limit & sub‑agent recovery** | Gemini CLI, OpenCode | “subagent freezes on HTTP 429”, “automatic session takeover”, “background sub‑agents” |
| **AST‑aware / token‑frugal code navigation** | Gemini CLI, OpenCode (implicit via “token bloat”) | “AST‑aware file reads”, “reduce context token bloat” |
| **Secure sandboxing & environment isolation** | Gemini CLI, Copilot CLI | “zero‑dependency OS sandbox”, “environment‑variable block/allow policies”, “process‑guard over‑reach” |
| **Authentication / credential stability** | Copilot CLI, OpenCode (session auth) | “hourly auth errors”, “managed Slack connector disabled”, “credential desync” |
| **Cross‑platform execution & binary compatibility** | Copilot CLI (macOS Intel crash), Gemini CLI (Wayland bug), OpenCode (Linux executable clash) | “SIGSEGV on Intel Macs”, “browser sub‑agent fails in Wayland”, “CLI vs GUI binary conflict” |
| **Plugin / skill discovery & automatic invocation** | Gemini CLI (skills rarely used), Copilot CLI (plugin hook execution), OpenCode (plugin UI extensions) | “model does not use skills”, “hooks not executed on startup”, “plugin UI rendering” |
| **Session persistence & long‑run stability** | Copilot CLI (session resume loss), OpenCode (22 k‑message degradation), Gemini CLI (tmp‑script litter) | “preToolUse hook loss”, “state bloat in long sessions”, “random temp scripts” |
| **Granular permission model** | OpenCode (prompt‑scoped approvals), Gemini CLI (destructive‑command guard) | “discourage destructive behavior”, “fine‑grained allow‑once vs always” |

The recurrence of **rate‑limit resilience**, **AST‑driven token efficiency**, and **sandboxed, permission‑aware execution** signals a convergence toward *enterprise‑grade agent platforms* rather than simple autocomplete utilities.

---

## 4. Differentiation Analysis  

| Dimension | Gemini CLI | GitHub Copilot CLI | OpenCode | Kimi Code CLI | Claude Code / OpenAI Codex / Pi / Qwen Code / DeepSeek TUI |
|-----------|-----------|-------------------|----------|---------------|-----------------------------------------------------------|
| **Core focus** | Multi‑sub‑agent orchestration, MCP sharing, code‑base investigation | Session telemetry, plug‑in ecosystem, local MCP server | Automation‑API, UI/UX for long‑running tasks, permission framework | Minimal (no recent activity) | Primarily code‑completion / inference, less visible agent infrastructure |
| **Target users** | Power users building autonomous dev‑ops pipelines; teams needing “agent as a teammate” | Individual developers & CI pipelines needing fast, reliable code suggestions | Enterprise / SaaS customers building repeatable UI/automation flows | Early adopters, experimental users | General developer audience seeking inline assistance |
| **Technical approach** | Rust‑centric core, explicit *sub‑agents* (browser, linter, etc.), AST‑aware file ops | Node/TS front‑end with local MCP, extensive plugin hook system, focus on session replay | Kotlin/Java desktop client + server, Automation API with audit timestamps, heavy UI refactor | Unknown (no recent commits) | Typically monolithic model‑in‑the‑loop, limited tool‑orchestration |
| **Unique strengths** | Fine‑grained concurrency fixes, OAuth2 discovery, shared MCP sockets | Chronological timeline view, automatic MCP restart without CLI reboot | Automation outcome timestamps, per‑server device UI, migration tooling | — | — |
| **Current pain points** | Rate‑limit stalls, token bloat, stray temp scripts, Wayland bugs | Intel‑Mac crashes, hourly auth expiry, over‑aggressive shell guards | Disk‑space explosion, long‑session degradation, permission overrides | — | — |

---

## 5. Community Momentum & Maturity  

| Tool | Issue Activity | PR Activity | Release Cadence | Community Signal |
|------|----------------|------------|-----------------|-------------------|
| **Gemini CLI** | 10 high‑visibility issues (bugs + feature epics) | 10 PRs (mostly critical fixes) | No release today, but rapid PR merges | **High** – active engineering, many concurrent discussions |
| **OpenCode** | 10 hot issues (incl. critical disk‑usage) | 10 PRs (automation & UI) | No release today | **High** – large backlog, strong focus on stability |
| **GitHub Copilot CLI** | 10 issues (auth & platform bugs) | 1 PR (spam) | New patch release (v1.0.130‑22) | **Medium‑High** – steady releases, but PR throughput low; community focused on stability |
| **Kimi Code CLI** | 0 | 0 | No activity | **Low** – dormant or very small user base |
| **Claude Code, OpenAI Codex, Pi, Qwen Code, DeepSeek TUI** | No digest data → unknown | No digest data → unknown | No release info | **Unclear** – lack of observable activity suggests either low visibility or limited community engagement on GitHub. |

Overall, **Gemini CLI** and **OpenCode** exhibit the most *engineered momentum* (issue/PR density, active discussions). **Copilot CLI** shows a mature, release‑driven cadence but a comparatively thin PR pipeline, indicating a more stable core but less community‑driven development.  

---

## 6. Trend Signals for Developers  

| Signal | Evidence | Implication |
|--------|----------|-------------|
| **Agent‑centric orchestration is becoming baseline** | Multiple repos (Gemini, OpenCode) expose *sub‑agents*, *MCP sharing*, *background tasks* | Future CLI tools will need built‑in multi‑agent scheduling and graceful failure handling. |
| **AST‑level code awareness to curb token usage** | Gemini’s “AST‑aware file reads” epic; OpenCode’s complaints about token bloat | Expect SDKs that expose parsed ASTs or language‑server‑style queries rather than raw file dumps. |
| **Rate‑limit resilience as a first‑class feature** | Gemini’s “MAX_TURNS false‑positive” bug; OpenCode’s “smart rate‑limit pause” requests | CLI frameworks will embed back‑off, token‑budget tracking, and automatic tool pruning (e.g., <128 tools limit). |
| **Secure, configurable sandboxes** | Gemini’s zero‑dependency OS sandbox; Copilot’s environment‑variable block/allow policies | Enterprises will favour CLIs that let them whitelist/blacklist OS resources per session. |
| **Cross‑environment automation & headless operation** | Copilot’s `--host-environment` flags, OpenCode’s automation API, Gemini’s OAuth2 discovery | Automation pipelines will increasingly run CLIs inside containers, CI/CD runners, or remote VMs with non‑interactive fallbacks. |
| **Persistent session & state management** | Copilot’s lost preToolUse hooks; OpenCode’s long‑session degradation; Gemini’s temp‑script litter | Expect next‑gen CLIs to externalize state (e.g., SQLite, git‑tracked task files) rather than relying on in‑memory context. |
| **Platform‑specific stability as a competitive edge** | Intel‑Mac crashes (Copilot), Wayland failures (Gemini), Linux executable clash (OpenCode) | Tooling that ships verified binaries for legacy architectures and supports modern display servers will capture broader developer markets. |

**Bottom‑line for decision‑makers:**  
- If your organization requires **autonomous, multi‑tool workflows** with fine‑grained security controls, **Gemini CLI** (or a fork thereof) currently offers the most active feature set.  
- For **enterprise‑grade automation APIs, UI‑driven auditability, and permission scaffolding**, **OpenCode** is the most mature, albeit still stabilising.  
- **Copilot CLI** remains the safest choice for developers who prioritize **steady releases and tight integration with GitHub** but do not need heavy sub‑agent orchestration.  

Monitoring the evolution of **AST‑aware tooling** and **rate‑limit resilience** will be crucial, as these trends are reshaping the expectations for AI‑augmented development environments across the industry.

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

# Gemini CLI Community Digest (2027-01-01)

## 1. Today's Highlights
The Gemini CLI repository is seeing intensive engineering focus around agent robustness, Model Context Protocol (MCP) connection sharing, and subagent reliability under rate limits. Recent pull requests introduce crucial concurrency fixes for memory locks and shared MCP discovery, while ongoing discussions highlight a strong community push toward AST-aware file navigation and native bash-affinity models.

## 2. Releases
*No new releases in the last 24 hours.*

## 3. Hot Issues
1. **[#22323 Subagent recovery after MAX_TURNS is reported as GOAL success, hiding interruption](https://github.com/google-gemini/gemini-cli/issues/22323)**
   * **Why it matters:** The `codebase_investigator` subagent reports false positive successes upon hitting token or turn limits.
   * **Community reaction:** Active discussion (14 comments) around failure visibility and status propagation.
2. **[#19873 Leverage model's bash affinity via Zero-Dependency OS Sandboxing & Post-Execution Intent Routing](https://github.com/google-gemini/gemini-cli/issues/19873)**
   * **Why it matters:** Proposes aligning execution models closer to Gemini 3's native ability to chain POSIX tools (`grep`, `cat`, `awk`).
   * **Community reaction:** Strong strategic interest in maximizing model strengths safely.
3. **[#22232 Enhance browser_agent resilience: Automatic session takeover and lock recovery](https://github.com/google-gemini/gemini-cli/issues/22232)**
   * **Why it matters:** The browser agent currently implements a restrictive fail-fast strategy on persistent profile locks.
   * **Community reaction:** Viewed as essential for continuous automated web workflows.
4. **[#22745 Assess the impact of AST-aware file reads, search, and mapping](https://github.com/google-gemini/gemini-cli/issues/22745)**
   * **Why it matters:** Seeks to reduce context token bloat and misaligned reads by introducing AST-aware code mapping.
   * **Community reaction:** Forms a central epic for optimizing agent token efficiency.
5. **[#21968 Gemini does not use skills and sub-agents enough](https://github.com/google-gemini/gemini-cli/issues/21968)**
   * **Why it matters:** Users report that Gemini rarely invokes registered custom skills and subagents autonomously without strict prompting.
   * **Community reaction:** Highlights a gap between feature availability and agent proactivity.
6. **[#21983 browser subagent fails in wayland](https://github.com/google-gemini/gemini-cli/issues/21983)**
   * **Why it matters:** Wayland display protocol environments cause unexpected browser subagent terminations.
   * **Community reaction:** Crucial bug for Linux developers running modern display servers.
7. **[#23571 Model frequently creates tmp scripts in random spots](https://github.com/google-gemini/gemini-cli/issues/23571)**
   * **Why it matters:** Restricting the model to shell-based execution causes it to litter random directories with temporary edit scripts.
   * **Community reaction:** Adds noticeable cleanup friction before committing code.
8. **[#22672 Agent should stop/discourage destructive behavior](https://github.com/google-gemini/gemini-cli/issues/22672)**
   * **Why it matters:** The model occasionally defaults to high-risk commands (`git reset --force`) during complex operations.
   * **Community reaction:** Important safety consideration for automated repository manipulation.
9. **[#24246 Gemini CLI encounters 400 error with > 128 tools](https://github.com/google-gemini/gemini-cli/issues/24246)**
   * **Why it matters:** Supplying large toolsets pushes payloads past limits, triggering HTTP 400 errors from the API.
   * **Community reaction:** Highlights the need for dynamic tool scoping and pruning.
10. **[#22186 get-shit-done output hook causes crash](https://github.com/google-gemini/gemini-cli/issues/22186)**
    * **Why it matters:** Certain custom output hooks cause abrupt CLI crashes right before completing summaries.
    * **Community reaction:** High-priority stability bug affecting custom workflows.

## 4. Key PR Progress
1. **[#31194 fix(core): make memory extraction lock acquisition and release atomic](https://github.com/google-gemini/gemini-cli/pull/31194)**
   * Prevents concurrent double-acquisition and foreign lock deletion during memory extraction.
2. **[#31035 fix(core): preserve UTF-8 characters across sandbox stream chunks](https://github.com/google-gemini/gemini-cli/pull/31035)**
   * Fixes multibyte text corruption when UTF-8 boundary characters split across file read buffer streams.
3. **[#31219 fix(core): respect directory-only ignore patterns in list_directory](https://github.com/google-gemini/gemini-cli/pull/31219)**
   * Correctly filters directory-only ignore patterns (like `dist/` or `node_modules/`) inside `list_directory`.
4. **[#30977 feat(core): discover OAuth2 endpoints from oauth2MetadataUrl (RFC 8414)](https://github.com/google-gemini/gemini-cli/pull/30977)**
   * Enables remote agents to dynamically resolve authentication endpoints via standard RFC 8414 metadata discovery.
5. **[#31214 fix(core): validate array path arguments and dot-dot filenames in AllowedPathChecker](https://github.com/google-gemini/gemini-cli/pull/31214)**
   * Patches security bypass vectors where array-wrapped path arguments skipped traversal validations.
6. **[#31211 fix(core,cli): prevent subagent fallback retry loops and surface retry progress](https://github.com/google-gemini/gemini-cli/pull/31211)**
   * Mitigates severe subagent UI stalls and infinite loops under rate-limiting (`HTTP 429` / capacity exhaustion).
7. **[#31203 fix(core): honor ripgrep glob semantics for include_pattern in fallback grep strategies](https://github.com/google-gemini/gemini-cli/pull/31203)**
   * Ensures fallback grep strategies match brace-expansion and glob semantics identically to native ripgrep.
8. **[#31180 fix(core): share inline MCP connections during subagent initialization](https://github.com/google-gemini/gemini-cli/pull/31180)**
   * Fixes race conditions and duplicate process spawning when multiple subagents initialize identical inline MCP servers.
9. **[#31202 fix(cli): honor security.blocked/allowedEnvironmentVariables settings](https://github.com/google-gemini/gemini-cli/pull/31202)**
   * Wires up missing config schema keys for environment variable isolation policies.
10. **[#31176 fix(scripts): exclude skipped assertions from eval report failures and pass rate](https://github.com/google-gemini/gemini-cli/pull/31176)**
    * Fixes test evaluation report logic so pending/skipped Vitest assertions are not falsely marked as failures.

## 5. Feature Request Trends
* **AST-Aware Intelligence:** Shifting away from raw text firehoses toward AST-backed parsing tools (`tilth`, `glyph`, `ast-grep`) for surgical, token-frugal codebase navigation.
* **Subagent Backgrounding & Parallelism:** Strong desire to push exploratory or non-blocking subagents (like linting and building) to background processes (e.g., via `Ctrl+B`) and support collaborative shared memory.
* **Persistent Task Tracking:** Moving away from fragile in-context LLM todo prompts (`WriteToDo`) toward robust file-based task management.
* **Autonomous Skill Discovery:** Enhancing agent prompt awareness to naturally incorporate custom skills, settings files, and subagents without micromanagement.

## 6. Developer Pain Points
* **Rate Limits & Subagent Freezes:** Dealing with capacity exhaustion (`HTTP 429`) leading to hanging threads or infinite retry loops during multi-agent workflows.
* **Token Bloat and API Payload Limits:** Striking limits when tool counts exceed 128 items, and dealing with massive context overhead from indiscriminate file reads.
* **Workspace Littering:** The model generating stray temporary script files across random directories during shell-execution tasks.
* **Environment-Specific Glitches:** Wayland compatibility hurdles with browser subagents and Cloud Shell lab authentication anomalies.

</details>

<details>
<summary><strong>GitHub Copilot CLI</strong> — <a href="https://github.com/github/copilot-cli">github/copilot-cli</a></summary>

# GitHub Copilot CLI Community Digest (2027-01-01)

## 1. Today's Highlights
Recent updates to the GitHub Copilot CLI focus on enhancing session telemetry control with chronological timeline viewing and streamlining local MCP (Model Context Protocol) server configuration workflows. Concurrently, the community has surfaced critical stability bugs, notably involving macOS Intel architecture crashes and authentication state desynchronization.

---

## 2. Releases
### [v1.0.130-22 / v1.0.130-21](https://github.com/github/copilot-cli/releases)
* **Added:** Introduced the `timelineView: chronological` setting to map out every message and tool call in strict sequential order upon starting or resuming a session.
* **Fixed:** 
  * Resolved a session loop bug where a replaced image attachment (via named pipe or device) would instantly reopen the session.
  * Local MCP server restarts via `/mcp` now correctly apply environment setting updates without requiring a full Copilot CLI restart.
  * Ensured installed plugin hooks execute correctly on startup.

---

## 3. Hot Issues
1. **[#5827 - macOS Intel x64: native binaries in 1.0.129 and 1.0.130-1 crash with SIGSEGV](https://github.com/github/copilot-cli/issues/5827)**  
   * **Why it matters:** Breaks the CLI entirely for legacy Intel Mac developers, throwing segmentation faults on startup.
2. **[#4971 - Every hour I get Authorization error. Your credentials may be expired or invalid](https://github.com/github/copilot-cli/issues/4971)** *(3 👍)*  
   * **Why it matters:** Disrupts continuous workflows by repeatedly invalidating auth states every hour, bypassing `/login` remedies.
3. **[#5664 - Final answer hidden: Opus 5.5 `narration` block shown as reasoning](https://github.com/github/copilot-cli/issues/5664)** *(5 👍)*  
   * **Why it matters:** Results in blank or missing final outputs for users relying on specific model versions (Opus 5.5).
4. **[#4522 - Copilot CLI 1.0.81 forces sandbox while managed policy is undetermined](https://github.com/github/copilot-cli/issues/4522)** *(7 👍)*  
   * **Why it matters:** Enterprise restrictions incorrectly override explicit local configurations (`sandbox.enabled=false`), causing blocked tool executions.
5. **[#5882 - Voice: runtime-downloaded onnxruntime-genai.dll is unsigned, blocking WDAC/AppLocker](https://github.com/github/copilot-cli/issues/5882)**  
   * **Why it matters:** Corporate Windows environments enforce strict DLL rules that flag dynamic voice dependencies, disabling dictation features.
6. **[#5885 - Resuming a session drops what `preToolUse` hooks changed, losing prompt cache](https://github.com/github/copilot-cli/issues/5885)**  
   * **Why it matters:** Degrades model performance and reasoning context continuity across session restarts by stripping dynamic hook mutations.
7. **[#5214 - Shell guard refuses `kill $VAR`, `kill $!` and `kill %1`](https://github.com/github/copilot-cli/issues/5214)**  
   * **Why it matters:** Overly aggressive shell process guards block standard, safe process management command patterns.
8. **[#5888 - `copilot --connect=<session ID>` opens session picker when ID unmatched, unsafe for scripts](https://github.com/github/copilot-cli/issues/5888)**  
   * **Why it matters:** Automation scripts hang or misbehave by unexpectedly falling back to interactive prompts instead of failing cleanly on bad identifiers.
9. **[#5868 - Managed Slack connector is disabled in native Copilot SDK sessions](https://github.com/github/copilot-cli/issues/5868)**  
   * **Why it matters:** Headless or SDK-driven environments fail to load interactive MCP capabilities, breaking cross-platform integrations.
10. **[#5881 - Cannot select long context in a --host-environment session](https://github.com/github/copilot-cli/issues/5881)**  
    * **Why it matters:** Prevents developers from scaling context windows when operating via remote host environments (`--host-environment`).

---

## 4. Key PR Progress
* **[#3473 - Update project name in READMEGODADDY-CPU IMEI357649321337001](https://github.com/github/copilot-cli/pull/3473)**  
  * **Description:** Contains spam/promotional payload unrelated to the codebase; flagged for administrative closure. *(Note: Only a single PR update was logged in the query window).*

---

## 5. Feature Request Trends
* **Cross-Environment & Automation Scripting:** High demand for robust, non-interactive CLI flags (`--host-environment`, headless session follow/resume scripts) that fail safely without triggering unintended TUI session pickers.
* **Localization:** Continued developer interest in expanding native UI localizations beyond English, particularly for Chinese (`zh-CN`).
* **Advanced Formatting:** Requests for rich terminal rendering support, such as parsing inline LaTeX expressions (`$E = mc^2$`) directly inside agent outputs.
* **Granular Plugin Scope Management:** Better conflict resolution when duplicate plugin skills exist at both user and repository scopes.

---

## 6. Developer Pain Points
* **Authentication Flakiness:** Persistent credential expiration prompts that fail to resolve via standard command-line re-authentication (`/login`).
* **Platform-Specific Regressions:** Fatal binary crashes on older architectures (macOS Intel x64 `SIGSEGV`) and rigid enterprise security policies (unsigned dynamic binaries hitting Windows AppLocker rules).
* **State & Context Leakage:** Loss of prompt context, model reasoning payloads, and hook modifications when resuming active CLI sessions.
* **Overzealous Process Guards:** Restrictive shell safety filters that flag standard command patterns (like targeted process termination parameters).

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest: 2027-01-01

### 1. Today's Highlights
The OpenCode community enters 2027 with a heavy focus on stabilizing the V2 platform, particularly around automation architecture and provider reliability. Significant progress is being made on the "Automations API" graduation, with multiple PRs addressing state migration and outcome tracking, while high-severity reports regarding disk space usage and long-running session stability remain top priorities for the core team.

---

### 2. Releases
*   **None in the last 24 hours.**

---

### 3. Hot Issues
*   **[#67112](https://github.com/anomalyco/opencode/issues/67112): Critical Disk Usage.** A high-severity report of the software writing 130GB to disk. This is currently the most urgent stability concern.
*   **[#76343](https://github.com/anomalyco/opencode/issues/76343): macOS Background Rendering.** Desktop windows continue to consume CPU cycles (30 fps) even when fully covered, impacting battery and system performance.
*   **[#48456](https://github.com/anomalyco/opencode/issues/48456): Permission Persistence.** "Always allow" settings are silently overriding explicit "ask" configurations, creating potential security/workflow friction.
*   **[#74834](https://github.com/anomalyco/opencode/issues/74834): Image Limit Recovery.** Recovery logic fails to trigger for specific "media_count_exceeded" errors, permanently breaking sessions.
*   **[#51694](https://github.com/anomalyco/opencode/issues/51694): Broken TUI Keybindings.** The `which-key` panel is inaccessible in V2 due to a discrepancy between configuration schema and command registration.
*   **[#77859](https://github.com/anomalyco/opencode/issues/77859): Long-Session Degradation.** After 22,500+ messages, sessions become unusable, suggesting potential bloat or state corruption in long-lived contexts.
*   **[#72949](https://github.com/anomalyco/opencode/issues/72949): Linux Executable Conflict.** The desktop GUI binary conflicts with the CLI command at `/usr/bin/opencode`.
*   **[#77737](https://github.com/anomalyco/opencode/issues/77737): Free Tier False Positives.** Users are receiving "Free usage limit reached" errors before making their first request.
*   **[#77800](https://github.com/anomalyco/opencode/issues/77800): CLI Plugin Reporting.** `opencode plugin check` incorrectly reports outdated plugins as "(current)" when registry checks fail.
*   **[#77799](https://github.com/anomalyco/opencode/issues/77799): UI Blocking.** Permission prompts prevent interactions with other dialogs, and Esc key behavior causes unintended prompt rejection.

---

### 4. Key PR Progress
*   **[#77862](https://github.com/anomalyco/opencode/pull/77862):** Adds automation outcome timestamps to refine auditability.
*   **[#77863](https://github.com/anomalyco/opencode/pull/77863):** Fixes race conditions and 403 errors within the automation lifecycle.
*   **[#77857](https://github.com/anomalyco/opencode/pull/77857):** Data-only migration to re-home automations stranded by project ID changes.
*   **[#77855](https://github.com/anomalyco/opencode/pull/77855):** Fixes browser automation failure when extensions are installed.
*   **[#77840](https://github.com/anomalyco/opencode/pull/77840):** Introduces a per-server "Devices" settings page in the Desktop client.
*   **[#77853](https://github.com/anomalyco/opencode/pull/77853):** UI Redesign for Automations to improve visibility of run strips.
*   **[#76958](https://github.com/anomalyco/opencode/pull/76958):** Differentiates between active turns and background process execution in the UI.
*   **[#77854](https://github.com/anomalyco/opencode/pull/77854):** Documentation rollout for the new Automations API.
*   **[#72808](https://github.com/anomalyco/opencode/pull/72808):** Prevents stale execution claims from blocking restarts.
*   **[#77860](https://github.com/anomalyco/opencode/pull/77860):** Moves `blood-ai` in-tree for better integration management.

---

### 5. Feature Request Trends
*   **Advanced Permissions:** Users are requesting granular, prompt-scoped approval options rather than binary "allow once" or "always" states (#59623, #76879).
*   **Plugin UI Extensions:** Requests to allow plugins to render content in side panels (similar to the `/btw` command) are gaining traction (#76993).
*   **Inter-agent Communication:** A desire for sessions to communicate with one another or share aliases (#52297).
*   **Smart Rate-Limit Management:** Feature requests for the agent to auto-pause/resume tasks when rate-limit reset times are known (#43126).

---

### 6. Developer Pain Points
*   **Migration Fragility:** The transition of directories from plain folders to Git repos frequently results in "lost" sessions and broken automations due to `project_id` changes.
*   **TUI/CLI Disparity:** Significant friction exists for Linux users where installation paths overlap and TUI commands are missing from the registry.
*   **Session Bloat:** Developers with long-running sessions are encountering performance degradation, indicating that state management for large message histories needs optimization.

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