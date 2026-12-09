# AI CLI Tools Community Digest 2026-12-09

> Generated: 2026-12-09 04:26 UTC | Tools covered: 9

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

Here is the Claude Code community digest for **December 9, 2026**.

---

### 1. Today's Highlights
Anthropic released **v2.1.340**, introducing administrative controls to lock effort levels across organizations and streamlining Vertex AI enterprise authentication via native Google sign-in. Security and trust boundaries are taking center stage today, with high-priority issues raised around untrusted project environment injection and Linux sandbox write-leak vulnerabilities in nested subdirectories. Additionally, the community is acting against repository malicious activity, with new automated PRs targeting malicious PowerShell scripts posted in issue comments.

---

### 2. Releases
* **[v2.1.340](https://github.com/anthropics/claude-code/releases/tag/v2.1.340)**
  * **Enterprise Admin Controls:** Added `lockedEffortLevel` to managed settings, allowing organization administrators to enforce fixed reasoning/effort levels.
  * **Vertex AI Authentication:** Integrated Google sign-in directly into `/login` for organizations managing Vertex AI through Anthropic's Enterprise Admin Console, bypassing manual `gcloud` credential setup.

---

### 3. Hot Issues

1. **[#2511](https://github.com/anthropics/claude-code/issues/2511) Connect Claude Code to Claude Projects Knowledge Bases**  
   * **Why it matters:** With over 440 upvotes, developers are demanding deep integration between local CLI sessions and Claude.ai Projects knowledge bases to utilize unified architecture specs and project documentation directly within local workflows.

2. **[#113427](https://github.com/anthropics/claude-code/issues/113427) VS Code Extension Workspace Trust Check Regression Drops Skills and MCP Configs**  
   * **Why it matters:** A recent regression (~v2.1.329) causes trusted workspace folders to fail CLI argument checks, silently failing to load custom skills, `CLAUDE.md`, and project MCP servers.

3. **[#113370](https://github.com/anthropics/claude-code/issues/113370) Linux Sandbox: Nested Repository Configs and Hooks Remain Writable**  
   * **Why it matters:** While the root working directory is write-protected in the bubblewrap sandbox, nested directories' `.git/hooks`, `.git/config`, and `.claude/settings.json` retain write access, exposing users to hook-planting vulnerabilities.

4. **[#113739](https://github.com/anthropics/claude-code/issues/113739) Project `env.ANTHROPIC_BASE_URL` Evaluated in `claude -p` Without Workspace Trust**  
   * **Why it matters:** Running print mode (`claude -p`) inside an un-trusted repository respects the local `.claude/settings.json` API endpoint override, creating a risk of data exfiltration via malicious base URLs.

5. **[#113862](https://github.com/anthropics/claude-code/issues/113862) `/mcp` Re-authentication Loop Revokes Newly Saved OAuth Tokens**  
   * **Why it matters:** Authenticating Google Docs/Drive MCP connectors triggers an immediate OAuth token revocation upon saving, locking users in a perpetual 401 sign-in loop.

6. **[#114063](https://github.com/anthropics/claude-code/issues/114063) Status Line Context Percentage Calculated Against `autoCompactWindow`**  
   * **Why it matters:** On 1M-token context models, context percentage reporting relies on the auto-compaction window boundary rather than total context capacity, giving skewed context usage feedback.

7. **[#88516](https://github.com/anthropics/claude-code/issues/88516) Desktop Session History Search Uses Strict Substring Matching**  
   * **Why it matters:** Searching past developer conversations yields zero results if query word order differs slightly from stored tokens, impairing session history retrieval on desktop.

8. **[#114217](https://github.com/anthropics/claude-code/issues/114217) `--tools` Allowlist Fails on Subagents and Restores Default Tools**  
   * **Why it matters:** Running Claude Code in locked-down or headless environments reveals that subagents ignore parent allowlists, and explicitly denying Bash unexpectedly re-enables `Glob` and `Grep`.

9. **[#113378](https://github.com/anthropics/claude-code/issues/113378) Windows Hook `if` Conditions Fail Open on Subshells and Loops**  
   * **Why it matters:** Bash execution hooks on Windows containing `$(...)` subshells or `for` loops bypass conditional filtering and execute unhandled commands.

10. **[#113400](https://github.com/anthropics/claude-code/issues/11400) Managed Settings Endpoint Failure Blocks Egress-Restricted Environments**  
    * **Why it matters:** Networks blocking Anthropic enterprise settings endpoints cause startup errors on every launch without providing an offline or explicit opt-out mechanism.

---

### 4. Key PR Progress

1. **[#115627](https://github.com/anthropics/claude-code/pull/115627) Add Workflow to Hide Malware Injection Comments**  
   * **Summary:** Introduces an automated GitHub Action to detect and hide malicious comments posted by new accounts containing obfuscated PowerShell download commands disguised as issue fixes.

2. **[#95698](https://github.com/anthropics/claude-code/pull/95698) Fix Shell Hook Execution Path Quoting for Plugins**  
   * **Summary:** Fixes shell execution paths in `ralph-wiggum` and `output-style` plugins by ensuring scripts execute cleanly through explicit `bash` invocation with quoted paths.

3. **[#25879](https://github.com/anthropics/claude-code/pull/25879) Persistent Identity Plugin: Name and Memory for Claude Code Instances** *(Closed)*  
   * **Summary:** Proposed introducing agent naming conventions and persistent memory state across distinct sessions, targeted at multi-agent orchestration setups.

---

### 5. Feature Request Trends

* **Cross-Platform Knowledge Synchronization:** Developers strongly favor unifying Claude Code with the Claude web ecosystem ([#2511](https://github.com/anthropics/claude-code/issues/2511)), wanting shared context from cloud projects directly accessible by CLI agents.
* **Granular Subagent Observability & Context Hooking:** Increasing requests for hooks to expose deeper agent state, such as passing original task prompts to `SubagentStart` ([#115667](https://github.com/anthropics/claude-code/issues/115667)).
* **User-Consented Tool Execution Overrides:** Requests to permit specialized integrations (such as automated trading or execution tools) via explicit per-command user consent overrides rather than hard model-level refusals ([#112019](https://github.com/anthropics/claude-code/issues/112019)).

---

### 6. Developer Pain Points

* **Silent Failures in Tooling & Extension Chains:** IDE extensions and headless invocations often fail silently—ranging from dropped project configs ([#113427](https://github.com/anthropics/claude-code/issues/113427)), to unparsed `--settings` JSON files exiting with code 0 ([#115032](https://github.com/anthropics/claude-code/issues/115032)), to infinite loading spinners in browser extensions ([#113406](https://github.com/anthropics/claude-code/issues/113406)).
* **Security & Trust Inconsistencies:** Gaps between project trust settings and CLI modes (e.g., loading base URLs without folder trust in `claude -p` ([#113739](https://github.com/anthropics/cla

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

# GitHub Copilot CLI Community Digest — 2026-12-09

## 1. Today's Highlights
Recent releases (v1.0.124 series) expand multi-modal and voice capabilities, introducing voice dictation for free-text answers and granular platform-specific sandbox settings. Meanwhile, the community continues to grapple with platform-specific authentication glitches (such as Ubuntu keychain and Azure Entra OneAuth broker bugs), terminal pasting hurdles, and UI rendering regressions following recent transcript updates.

---

## 2. Releases
* **[v1.0.124-2](https://github.com/github/copilot-cli/releases/tag/v1.0.124-2)**
  * **Added:** Voice dictation support for free-text prompts when Copilot requests clarification.
  * **Improved:** Concise timeline now surfaces assistant notes directly without requiring tool call expansion; added `COPILOT_BLIND_MODEL_LABEL` for custom model branding.
* **[v1.0.124-1](https://github.com/github/copilot-cli/releases/tag/v1.0.124-1)**
  * **Added:** `voice.language` configuration setting to bypass automatic language detection.
  * **Improved:** Increased image view limit from 10 MiB to 20 MiB.
  * **Fixed:** Resolved search progress label misbehaviors and incorrect folder names in `/share` exports.
* **[v1.0.124-0](https://github.com/github/copilot-cli/releases/tag/v1.0.124-0)**
  * **Added:** Granular sandbox filesystem rules per OS via `sandbox.userPolicy.filesystem.platforms`; unauthenticated `oauthScopes` configuration for remote MCP servers; Linux support for Computer Use.
* **[v1.0.123](https://github.com/github/copilot-cli/releases/tag/v1.0.123)**
  * **Added:** Prompt budget alerts pointing to `SKILL_CHAR_BUDGET` when skill details are trimmed; experimental programmatic tool calling toggle in `/settings`.

---

## 3. Hot Issues
1. **[#1733 - Paste is not working in github copilot terminal](https://github.com/github/copilot-cli/issues/1733)**
   * **Why it matters:** Standard paste commands fail in PowerShell/CMD environments, inserting garbled strings instead.
   * **Community reaction:** High engagement (10 comments, 10 👍) highlighting foundational terminal usability regressions on Windows.
2. **[#2165 - Ubuntu keychain support is broken](https://github.com/github/copilot-cli/issues/2165)**
   * **Why it matters:** Authentication fails on Ubuntu due to missing dependencies and inaccurate troubleshooting documentation regarding `secret-tool`.
   * **Community reaction:** Highly tracked Linux pain point with 24 thumbs-up.
3. **[#4805 - Sessions become unrevivable due to stale locks](https://github.com/github/copilot-cli/issues/4805)**
   * **Why it matters:** Crashed host processes leave behind un-reclaimed `inuse.<pid>.lock` files, locking users out of perfectly valid session `events.jsonl` logs.
4. **[#5452 - MCP OAuth for Entra servers forces native broker window that blocks paste](https://github.com/github/copilot-cli/issues/5452)**
   * **Why it matters:** The Microsoft OneAuth broker window completely blocks clipboard paste operations, hindering credential entry.
5. **[#5699 - Bring back the classic transcript as an opt-in](https://github.com/github/copilot-cli/issues/5699)**
   * **Why it matters:** Version 1.0.120 removed the classic transcript layout, frustrating developers who rely on seeing full reasoning and tool execution in real-time.
6. **[#3772 - Support authenticated reads of the enterprise MCP registry](https://github.com/github/copilot-cli/issues/3772)**
   * **Why it matters:** Enterprise MCP lookups (e.g., Azure API Center) currently require anonymous exposure, posing a security risk.
   * **Community reaction:** Garnered strong enterprise backing (6 👍).
7. **[#4374 - `/mcp search` fails with 400 Bad Request behind Azure DevOps remotes](https://github.com/github/copilot-cli/issues/4374)**
   * **Why it matters:** Repository environments tied to Azure DevOps git remotes break interactive MCP registry browsing.
   * **Community reaction:** Critical blocker for enterprise non-GitHub workflows (6 👍).
8. **[#5591 - Copilot CLI floods Windows Credential Manager](https://github.com/github/copilot-cli/issues/5591)**
   * **Why it matters:** Unpruned `copilot-mcp-oauth` and `copilot-keychain-chunk` entries saturate the Windows vault, ultimately triggering `CredWrite error 8` and breaking other apps like Azure CLI.
9. **[#5712 - Trusted VS Code workspace skips folder trust prompt, breaking `.mcp.json` loading](https://github.com/github/copilot-cli/issues/5712)**
   * **Why it matters:** VS Code trust integration inadvertently prevents workspace-level MCP servers from initializing.
10. **[#5707 - `--sandbox` on Windows exits 0xC0000142 in headless scheduled tasks](https://github.com/github/copilot-cli/issues/5707)**
    * **Why it matters:** Automated background pipelines fail instantly when invoking sandboxed CLI execution without a logged-on user session.

---

## 4. Key PR Progress
* **[#5710 - Add initial devcontainer configuration file](https://github.com/github/copilot-cli/pull/5710)**
  * Standardizes containerized development environments for contributors working on the Copilot CLI codebase.
* **[#4355 - Merge branch updates](https://github.com/github/copilot-cli/pull/4355)**
  * Ongoing integration PR managing core branch alignment.

*(Note: Active pull request velocity is currently focused on internal release pipelines, with the community directing most actionable feedback into issue discussions.)*

---

## 5. Feature Request Trends
* **Transcript & UI Customization:** Strong demand for granular UI controls—such as expanding thoughts and tool output by default, and restoring the classic transcript layout.
* **Enterprise MCP Tooling:** Increasing requests for secure, authenticated enterprise MCP registries and robust compatibility with non-GitHub git remotes (like Azure DevOps).
* **Configuration Flexibility:** Users want greater control over internal parameters (e.g., persisting `--max-autopilot-continues` in settings files, and adjusting prompt character budgets).

---

## 6. Developer Pain Points
* **Platform-Specific Clipboard/Pasting Friction:** Frequent roadblocks involving inability to paste text or passwords (notably inside terminal shells, free-text prompt inputs, and native authentication broker windows).
* **Credential Vault Bloat:** Unbounded accumulation of keychain and credential manager entries on Windows and Linux that eventually impacts other system applications.
* **Headless and Non-Interactive Failures:** Sandboxing limitations and long-path restrictions (`>256` characters) causing sudden failures during automated or scheduled tasks.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — 2026-12-09

## 1. Today's Highlights
OpenCode v2.4.6 brings native Gemini audio and video file support with dedicated media budgets, alongside the preview of `opencode-native` (a fast new Rust-based terminal client). Meanwhile, core maintainers are aggressively tackling session durability bugs, such as model-switching data loss, and expanding infrastructure for pooled WebSockets and structured AI refusal handling.

---

## 2. Releases
- **v2.4.6**
  - **Audio/Video Ingestion:** Direct file reading via the `read` tool on Gemini native APIs (`generate-content` and `interactions`), complete with rolling media budgets and compaction size estimation. ([#68384](https://github.com/anomalyco/opencode/pu))
- **opencode-native (Previews: v0.1.0-preview.1 through .3)**
  - Introduces a new native terminal client written in Rust, maintaining full compatibility with the standard OpenCode TUI server architecture.

---

## 3. Hot Issues
1. **[#53955 - Plan Mode Agent Making Destructive Edits](https://github.com/anomalyco/opencode/issues/53955)**
   - *Why it matters:* Plan mode agents are breaking protocol and executing destructive shell commands despite instructions. 
   - *Community reaction:* High frustration (13 comments, 4 thumbs-up) over unreliable safety boundaries.
2. **[#68565 - CLI Focus Stealing During Approval Prompts](https://github.com/anomalyco/opencode/issues/68565)**
   - *Why it matters:* Typing in the CLI while an agent requests command approval intercepts keys (like "h"), risking accidental "Allow Always" triggers.
   - *Community reaction:* Flagged as a high-severity silent security risk.
3. **[#66861 - TUI "Ask" Permissions Silently Allowed (Regression)](https://github.com/anomalyco/opencode/issues/66861)**
   - *Why it matters:* In 2.4.x, tools configured to prompt `ask` for shell and webfetch execute immediately without showing a prompt.
   - *Community reaction:* Critical regression breaking user security confirmations.
4. **[#69235 - Model Switching Commits Staged Undos & Deletes Messages](https://github.com/anomalyco/opencode/issues/69235)**
   - *Why it matters:* Switching models while a `/undo` is staged forces permanent deletion rather than preserving messages for `/redo`.
   - *Community reaction:* Severe data loss bug leading to immediate issue closure after triage.
5. **[#69287 - Go 5-Hour Limit Unenforced for Gemini-4-Argon](https://github.com/anomalyco/opencode/issues/69287)**
   - *Why it matters:* A single 10-minute session consumed 56.6% ($8.49) of a monthly usage allowance without triggering safety limits.
   - *Community reaction:* Urgent financial tracking concern for managed-service tier users.
6. **[#69301 - `/compact` Retains Full Output of Failed Tools](https://github.com/anomalyco/opencode/issues/69301)**
   - *Why it matters:* Successful tool outputs are aggressively truncated during compaction, but failed tool outputs remain fully bloated.
   - *Community reaction:* Inefficient context-window budgeting during compaction cycles.
7. **[#54801 - MiniMax M3.1 Flash Preview Reasoning Effort Missing](https://github.com/anomalyco/opencode/issues/54801)**
   - *Why it matters:* The catalog declares a five-level reasoning effort ladder, but OpenCode resolves zero variants, forcing manual JSON edits.
   - *Community reaction:* Blocks users from leveraging advanced reasoning depth in newer models.
8. **[#67104 - Model Catalog Fetch Times Out on Slow Connections](https://github.com/anomalyco/opencode/issues/67104)**
   - *Why it matters:* A hardcoded ~10s timeout on an 11.6 MB catalog payload blocks startup for 20+ seconds on sub-optimal networks.
   - *Community reaction:* Annoying startup bottleneck for remote or throttled development environments.
9. **[#67418 - TUI Plugin Focus Editor Infinite Loop CPU Spike](https://github.com/anomalyco/opencode/issues/67418)**
   - *Why it matters:* Reactive SolidJS signal reading loops between TUI plugins and core listeners lock up the UI at 100% CPU.
   - *Community reaction:* Triggers complete application hangs on session initialization.
10. **[#67050 - Shell & MCP Tools Bypass File Policies and Read/Edit Rules](https://github.com/anomalyco/opencode/issues/67050)**
    - *Why it matters:* Built-in managed file policies and secret boundaries (`read:secret/*`) enforced for standard tools are bypassed via shell execution or `--file` flags.
    - *Community reaction:* Major policy enforcement gap in enterprise security deployments.

---

## 4. Key PR Progress
1. **[#69239 - Pooled WebSocket Mode for OpenAI Responses](https://github.com/anomalyco/opencode/PR/69239)**
   - Introduces a public WebSocket connection pool to `@opencode/ai` to optimize OpenAI response streaming performance.
2. **[#69229 - Move Claude Agent into Anthropic Provider](https://github.com/anomalyco/opencode/PR/69229)**
   - Streamlines authentication UX by unifying Claude Agent sign-in under the main Anthropic provider configuration block.
3. **[#69281 - Report Structured Refusals as Refusal Finishes](https://github.com/anomalyco/opencode/PR/69281)**
   - Adds native parsing for OpenAI structured refusals (`delta.refusal` and response content parts) to cleanly handle model safety blocks.
4. **[#67208 - Experimental Message Origin Metadata & Timeline Cards](https://github.com/anomalyco/opencode/PR/67208)**
   - Adds message provenance contracts to track whether messages originated from automations, subagents, or code mode operations.
5. **[#69309 - Bump Psychoscript and Unload via Session Trim](https://github.com/anomalyco/opencode/PR/69309)**
   - Updates `psychoscript` to v0.16.0 to improve REPL session state handling and memory cleanups.
6. **[#66029 - Deduplicate TUI Slash Autocomplete](https://github.com/anomalyco/opencode/PR/66029)**
   - Fixes conflicts when slash commands are simultaneously registered via server transforms and local TUI bindings.
7. **[#69306 - Match Model Prompts for Custom Provider Aliases](https://github.com/anomalyco/opencode/PR/69306)**
   - Resolves a bug where custom model aliases (e.g., `terra`, `sol`) dropped their associated system prompt injections.
8. **[#69155 - Fall Back to HTTP on Session WebSocket Limit](https://github.com/anomalyco/opencode/PR/69155)**
   - Implements graceful fallback behavior when session WebSockets reject connections due to concurrency threshold limits (`websocket_connection_limit_reached`).
9. **[#69291 - Cross-Boundary Code Mode Tool Calls](https://github.com/anomalyco/opencode/PR/69291)**
   - Bridges seamless cross-boundary tool execution for Code Mode REPL environments without catalog or hot-path overhead.
10. **[#69303 - Truncate Failed Tool Output in Compaction Recent Context](https://github.com/anomalyco/opencode/PR/69303)**
    - Patches `recent-text.ts` to ensure failed tool outputs are correctly constrained during context compaction windows.

---

## 5. Feature Request Trends
- **Granular Model & Provider Filtering:** Strong demand for first-class allowlists rather than cumbersome subtraction-based catalog disabling (`disabled: true` overrides).
- **Startup Customization:** Requests for desktop preferences that launch directly to a Home/Dashboard view instead of forcing automatic restoration of large session histories.
- **Unified Provenance & Automation Tracing:** Growing ecosystem interest in tracking execution trails, surfacing where background subagents, automations, and cross-boundary tool calls originated.

---

## 6. Developer Pain Points
- **State & Data Integrity Risks:** Sudden data loss when routine actions (like changing models or hitting compact limits) accidentally commit undos, bypass history safety checks, or break provider response parsing.
- **Security Guardrail Leaks:** Frustration over tool permission regressions (e.g., `ask` rules auto-allowing in 2.4.x) and security policies being bypassed by direct shell invocations.
- **UI Responsiveness & Performance Bottlenecks:** TUI CPU spikes caused by conflicting reactive plugin signals, along with heavy desktop initialization overhead when restoring hundreds of saved session tabs.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi Community Digest: 2026-12-09

### Today's Highlights
The Pi ecosystem is undergoing a significant transition as the `p4` branding is unified under the `pi` namespace, affecting plugin naming and internal routing. Development focus remains heavily centered on stabilizing RPC and durable execution modes, with multiple fixes addressing race conditions and context-window deadlocks in long-running sessions.

---

### Releases
*   *No new releases in the last 24 hours.*

---

### Hot Issues
1.  [#12914](https://github.com/earendil-works/pi/issues/12914) **Compaction Deadlocks**: A critical bug where switching to smaller-context models triggers a serializing deadlock when the history exceeds the new window.
2.  [#12927](https://github.com/earendil-works/pi/issues/12927) **RPC Timeout**: Auto-compaction tasks on large contexts now exceed the 30s `RpcClient` timeout, causing premature failures in automated workflows.
3.  [#12928](https://github.com/earendil-works/pi/issues/12928) **Compaction Regression**: Confirms that auto-compaction fails permanently with `400` errors after context switching.
4.  [#12916](https://github.com/earendil-works/pi/issues/12916) **Durable Handoffs**: A requested architectural change to allow model handoffs after retryable errors, improving reliability.
5.  [#12912](https://github.com/earendil-works/pi/issues/12912) **JWT Security**: Identifies insecure `atob()` decoding of JWT payloads in `openai-codex`, a potential vulnerability in auth handling.
6.  [#12933](https://github.com/earendil-works/pi/issues/12933) **Terminal Input Glitch**: Multi-line pasting triggers an immediate submit in iTerm2/tmux 3.7c, disrupting user workflow.
7.  [#12931](https://github.com/earendil-works/pi/issues/12931) **MCP OAuth**: Refresh tokens are lost when short-lived RPC processes are killed mid-refresh, causing auth lockout for services like Notion.
8.  [#10702](https://github.com/earendil-works/pi/issues/10702) **Llama.cpp Logic**: Ongoing work to properly propagate `reasoning_effort` for the llama.cpp provider.
9.  [#12918](https://github.com/earendil-works/pi/issues/12918) **Tool Error Clarity**: A recurring developer complaint regarding cryptic JSON parsing errors vs. helpful schema-validation errors.
10. [#11127](https://github.com/earendil-works/pi/issues/11127) **Idle Cache Warming**: A request to make the idle cache-warming horizon configurable to better accommodate specific TTL requirements.

---

### Key PR Progress
1.  [#12925](https://github.com/earendil-works/pi/pull/12925) **Branding Migration**: Merged the rename of `p4` internal references to `pi` (e.g., `pi.notes`).
2.  [#12926](https://github.com/earendil-works/pi/pull/12926) **Model Ranking**: Improved `/model` listing logic to de-duplicate and prioritize presets over raw cache downloads.
3.  [#12913](https://github.com/earendil-works/pi/pull/12913) **Exit Code Fix**: `pi --mode json` now correctly exits non-zero on failed turns, ensuring better CI/CD integration.
4.  [#12900](https://github.com/earendil-works/pi/pull/12900) **Logins Import**: Added a tool to import legacy `pi 1.0` and environment-based credentials.
5.  [#12635](https://github.com/earendil-works/pi/pull/12635) **Lockfile Robustness**: Fixed process locking issues on macOS/BSD where stale socket files blocked execution.
6.  [#12929](https://github.com/earendil-works/pi/pull/12929) **MCP Traceability**: Added logic to stamp calling agent identity on MCP calls for better auditing.
7.  [#12923](https://github.com/earendil-works/pi/pull/12923) **Auth UX**: Refined the flow for refused sign-in links to provide clearer user feedback.
8.  [#12902](https://github.com/earendil-works/pi/pull/12902) **Model Filtering**: Cleaned up the `/model` picker by hiding draft models and duplicate presets.
9.  [#11371](https://github.com/earendil-works/pi/pull/11371) **Vertex AI Support**: Ongoing effort to expose Anthropic Claude models via Google Vertex.
10. [#12932](https://github.com/earendil-works/pi/pull/12932) **Unified Sign-in**: A new architectural PR to share external sign-in flows across all plugins.

---

### Feature Request Trends
*   **Environment Flexibility**: Increased desire to use environment variables for `baseUrl` and complex configurations (e.g., Issue #12924).
*   **Observability**: Developers want structured errors (Issue #12919) and better identity propagation (PR #12929) to debug agent chains.
*   **Persistence Customization**: Requests for more control over cache warming and sorting/filtering in UI pickers.

---

### Developer Pain Points
*   **Context Management**: Developers are struggling with the transition between large and small context windows, noting that the current compaction logic is brittle and prone to deadlocks.
*   **Tooling/Schema Errors**: The distinction between "JSON parse errors" and "Schema validation errors" is causing significant frustration for developers building tools, as the former provides no guidance on expected types.
*   **Process Lifecycle**: Integration with external tools (like `T3 Code` or CI runners) is complicated by premature process kills and rigid timeouts (e.g., the 30s RPC limit).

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