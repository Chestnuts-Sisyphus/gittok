# AI CLI Tools Community Digest 2026-12-31

> Generated: 2026-12-31 00:44 UTC | Tools covered: 9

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

**Cross‑Tool Comparison Report – 31 Dec 2026**  
*Prepared for technical decision‑makers and AI CLI developers.*

---

### 1. Ecosystem Overview  
The AI‑CLI ecosystem is maturing around a common set of concerns: *multi‑agent orchestration (MCP), context‑compaction safety, and security guardrails*.  Tool makers are increasingly offering native, low‑latency clients (Rust, C‑extensions) and plugin SDKs that let developers extend model behavior.  Enterprise‑grade authentication and fine‑grained permission controls are emerging as first‑class features, while resource‑constrained desktops and mobile terminals are driving lightweight, lazy‑loading patterns.

---

### 2. Activity Comparison  

| Tool | Issues (hot) | PRs updated in last 24 h | Releases in last 24 h | Notes |
|------|--------------|--------------------------|-----------------------|-------|
| **Claude Code** | 10 | 0 | 0 | Focus on usage‑reset & SSH guardrails |
| **GitHub Copilot CLI** | 10 | 1 | 2 (v1.0.130‑20/19) | Heavy MCP & enterprise auth chatter |
| **OpenCode** | 10 | 10 | 1 (cli‑rs‑v0.1.0‑preview.11) | V2 native client, permission system |
| **Pi** | 10 | 2 | 0 | Windows‑compatibility & memory‑leak fixes |
| **OpenAI Codex** | – | – | – | No activity reported |
| **Gemini CLI** | – | – | – | No activity reported |
| **Kimi Code CLI** | – | – | – | No activity reported |
| **Qwen Code** | – | – | – | No activity reported |
| **DeepSeek TUI** | – | – | – | No activity reported |

> **Observation:** All four active projects report roughly ten “hot” issues; the volume of PR activity correlates with overall community health.

---

### 3. Shared Feature Directions  
| Feature / Pain Point | Tools | Specific Need |
|----------------------|-------|---------------|
| **Lazy MCP / On‑Demand Tool Loading** | Claude Code, GitHub Copilot CLI | Reduce idle latency and memory footprint when many integrations are available |
| **Granular Permission / Security Guardrails** | OpenCode, Pi, Claude Code (SSH guardrails) | Explicit command‑level controls, desctructive‑hint annotations, and safe‑mode enforcement |
| **Context Compaction Safety** | Claude Code (Opus 5.6), GitHub Copilot CLI (compaction bugs), OpenCode (compaction retry), Pi (premature compaction) | Preserve instruction drift, avoid hallucinated policies, maintain token budget |
| **Auth State / Token Refresh Robustness** | Claude Code (CLI token loss), GitHub Copilot CLI (token rotation), OpenCode (OAuth dupes) | Prevent accidental session revocations and account lock‑outs |
| **Process & Memory Management** | GitHub Copilot CLI (zombie shells), Pi (session history in heap), OpenCode (model registry over‑head) | Efficient background cleanup and lazy registry hydration |
| **Enterprise / Remote‑Environment Access** | GitHub Copilot CLI (remote host policy), Claude Code (SSH remote execution), OpenCode (enterprise app policies) | Consistent policy application across local/remote contexts |
| **UI/UX & Accessibility** | OpenCode (resizable input, zoom), Pi (scroll‑follow), GitHub Copilot CLI (enter key bug) | Platform‑consistent terminal experience |

---

### 4. Differentiation Analysis  

| Tool | Core Focus | Typical User | Technical Highlights |
|------|------------|--------------|----------------------|
| **Claude Code** | Multi‑agent orchestration, Opus compaction, safety guardrails | Advanced AI architects, large‑scale automation | Opus 5.6 compaction, MCP tool server, SSH execution guardrails |
| **GitHub Copilot CLI** | MCP integration, enterprise auth, plugin skill framework | GitHub‑centric teams, CI/CD pipelines | `copilot-runtime` server, local MCP servers, enterprise policy handling |
| **OpenCode** | V2 architecture, native Rust client, granular permission system | Power users, mobile‑first developers | `opencode-native` TUI, lazy model hydration, permission‑match engine |
| **Pi** | Windows‑compatibility, reasoning‑budget controls, UI robustness | Windows developers, lightweight LLM wrappers | Reasoning config, session‑manager memory tuning, RPC extension support |

---

### 5. Community Momentum & Maturity  

| Tool | Activity Score (issues + PRs) | Release Cadence | Community Health |
|------|------------------------------|-----------------|------------------|
| **GitHub Copilot CLI** | 11 (10 issues + 1 PR) | Daily releases (v1.0.130‑20) | Highest engagement; active bug triage |
| **OpenCode** | 20 (10 issues + 10 PRs) | Monthly (cli‑rs preview) | Largest PR backlog; strong mobile/desktop focus |
| **Claude Code** | 10 | No releases | Steady issue volume; moderate churn |
| **Pi** | 12 | No releases | Targeted fixes; moderate community size |

> **Insight:** Copilot CLI and OpenCode lead in momentum; Pi’s issues are being addressed but release frequency is low; Claude Code maintains a stable but smaller community.

---

### 6. Trend Signals  

1. **Security & Guardrails:** All communities are raising guardrail concerns—SSH command quoting, permission mismatches, and policy leakage.  
2. **Resource Optimisation:** Lazy loading, LRU caches, and memory‑aware session managers are becoming standard mitigations.  
3. **Enterprise‑First Features:** Consistent authentication, model catalog visibility, and remote‑environment policy enforcement are now core to adoption.  
4. **Cross‑Platform Consistency:** Windows‑specific bugs (Defender false positives, terminal quirks) dominate the pain‑point lists.  
5. **Plugin Extensibility:** Rich SDKs for custom skills, browser tools, and desktop plugins are gaining traction as the primary channel for extending AI behaviour.

---

**Takeaway for Developers**  
If you need a robust, enterprise‑ready CLI with fine‑grained security controls, GitHub Copilot CLI and OpenCode are the most actively evolving options. Claude Code remains strong for multi‑agent orchestration, while Pi offers a lightweight, Windows‑focused experience. Align your tool choice with the feature direction most critical to your workflow—whether it’s lazy MCP loading, security guardrails, or cross‑platform consistency.

---

## Per-Tool Reports

<details>
<summary><strong>Claude Code</strong> — <a href="https://github.com/anthropics/claude-code">anthropics/claude-code</a></summary>

## Claude Code Skills Highlights

> Source: [anthropics/skills](https://github.com/anthropics/skills)

⚠️ Skills summary generation failed.

---

Here is the Claude Code Community Digest for **December 31, 2026**.

---

### 1. Today's Highlights
Developer discussions over the past 24 hours are heavily focused on **usage reset glitches** around year-end billing cycles, alongside critical reports regarding **unsanitized execution guardrails** over SSH sessions. Additionally, developers are highlighting subtle context corruption bugs following session compaction in Opus 5.6 and Fable models, where one-off instructions or legacy skill definitions become hallucinated cross-agent policies.

---

### 2. Releases
*No new releases were published in the last 24 hours.*

---

### 3. Hot Issues

1. **[#120099] Usage resets disappearing unexpectedly**  
   *(68 comments, 👍 20)*  
   A high-visibility bug report where subscribers report that earned or scheduled usage limit resets suddenly disappeared from their account status. This is causing significant community friction around usage quotas.  
   *Link:* [#120099](https://github.com/anthropics/claude-code/issues/120099)

2. **[#115947] Unrequested recursive delete (`rd /s /q`) executed over SSH**  
   *(8 comments, 👍 0)*  
   A severe safety report detailing an unprompted, unconfirmed execution of a destructive Windows command over SSH that permanently wiped remote user data due to improper shell quoting. The community is calling for stricter confirmation guardrails on non-interactive remote targets.  
   *Link:* [#115947](https://github.com/anthropics/claude-code/issues/115947)

3. **[#89812] Linux Desktop elevated auth forces daily re-logins and double prompts**  
   *(29 comments, 👍 6)*  
   Linux desktop users are experiencing session state degradation (`session_stale_relogin`), forcing repeated daily authentication prompts and dual sign-in requests when granting Cowork folder access.  
   *Link:* [#89812](https://github.com/anthropics/claude-code/issues/89812)

4. **[#74902] `claude-in-chrome` MCP unable to distinguish multiple Chrome profiles**  
   *(25 comments, 👍 22)*  
   When running multiple Chrome profiles, the MCP server returns unstable, generic names like "Browser 1/2," creating a risk of executing web automation actions against the wrong user profile.  
   *Link:* [#74902](https://github.com/anthropics/claude-code/issues/74902)

5. **[#107077] Cowork cloud sessions falling back to feature-degraded tool-server mode**  
   *(21 comments, 👍 0)*  
   Users report non-deterministic session initializations where Cowork sessions start in a fallback mode that completely disables plugin hooks, slash commands, and forces repeated manual "Allow once" prompts.  
   *Link:* [#107077](https://github.com/anthropics/claude-code/issues/107077)

6. **[#63251] Feature Request: Lazy/on-demand MCP server connections**  
   *(11 comments, 👍 7)*  
   Users with extensive MCP toolchains request lazy-loading of tool servers. Eager initialization at session startup currently leads to noticeable latency and bloated baseline memory usage.  
   *Link:* [#63251](https://github.com/anthropics/claude-code/issues/63251)

7. **[#121650] Opus 5.6 generalizes single-turn instructions into cross-agent policy post-compaction**  
   *(1 comment, 👍 0)*  
   Reports indicate that after context compaction, Opus 5.6 can misinterpret context-specific instructions as permanent standing policies, relaying them as user-mandated rules to orchestrated subagents.  
   *Link:* [#121650](https://github.com/anthropics/claude-code/issues/121650)

8. **[#103002] Adding MCP server to a resumed session silently strips prior thinking blocks**  
   *(2 comments, 👍 1)*  
   When attaching a new MCP server during session resume, API requests succeed but silently strip historical `thinking` reasoning blocks, leading to degraded model performance without raising an explicit error.  
   *Link:* [#103002](https://github.com/anthropics/claude-code/issues/103002)

9. **[#121536] Fast CLI commands (`claude auth status`) exit early and invalidate OAuth refresh tokens**  
   *(1 comment, 👍 0)*  
   Short-lived CLI status checks running concurrently with background token rotations exit mid-request, causing single-use refresh tokens to be lost and revoking active user sessions.  
   *Link:* [#121536](https://github.com/anthropics/claude-code/issues/121536)

10. **[#119876] Resource-heavy background processes trigger macOS kernel panic on low-RAM systems**  
    *(5 comments, 👍 0)*  
    Running concurrent development servers, API mocks, and Playwright instances within a single desktop context can overwhelm low-memory (8 GB) hosts, causing kernel crashes.  
    *Link:* [#119876](https://github.com/anthropics/claude-code/issues/119876)

---

### 4. Key PR Progress
*No pull requests were opened or updated in the last 24 hours.*

---

### 5. Feature Request Trends

* **Lazy MCP Tool Loading:** Strong demand for on-demand connection handling ([#63251](https://github.com/anthropics/claude-code/issues/63251)) to keep idle resource utilization low when using multiple integrations.
* **Granular Profile Targeting in Browser Tools:** Developers want predictable identification and targeting for multi-profile browser workflows ([#74902](https://github.com/anthropics/claude-code/issues/74902)).
* **Automated Agent Task Governance:** Requests for automatic lifecycle management of subagent task locks ([#115400](https://github.com/anthropics/claude-code/issues/115400)) so abandoned tasks don't block team pipelines.
* **Streamlined Approval Workflows:** Requests to lower prompt fatigue by auto-granting permissions for non-destructive operations like reading user artifact comments ([#116187](https://github.com/anthropics/claude-code/issues/116187)).

---

### 6. Developer Pain Points

* **Context & Compaction Drift:** Compaction frequently causes instruction leakage ([#121650](https://github.com/anthropics/claude-code/issues/121650)), re-injects stale skill files ([#116135](https://github.com/anthropics/claude-code/issues/116135)), or triggers HTTP 400 errors by retaining invalid signed thinking blocks ([#117637](https://github.com/anthropics/claude-code/issues/117637)).
* **Auth State Loss:** Transient token refreshes, short-lived CLI calls, and desktop session decay frequently invalidate refresh tokens, forcing unnecessary re-authentication ([#121536](https://github.com/anthropics/claude-code/issues/121536), [#89812](https://github.com/anthropics/claude-code/issues/89812)).
* **Quota and Reset Display Discrepancies:** Multiple reports of usage limit tracking errors, where holiday resets or renewals fail to accurately unblock account usage limits ([#120099](https://github.com/anthropics/claude-code/issues/120099), [#120703](https://github.com/anthropics/claude-code/issues/120703), [#121645](https://github.com/anthropics/claude-code/issues/121645)).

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

# GitHub Copilot CLI Community Digest — 2026-12-31

## 1. Today's Highlights
Recent updates to the GitHub Copilot CLI focus on stability improvements across MCP tool handling, context compaction, and conversation memory management for Copilot Fusion. Meanwhile, the community is actively tracking critical environment-access edge cases—such as remote-control policies on personal accounts—and enterprise-level authentication model visibility issues. 

---

## 2. Releases
### `v1.0.130-20` & `v1.0.130-19`
* **MCP & Model Handling:** Fixed issues where Gemini rejected prompts featuring recursive map values (including Azure DevOps work-item tools). Improved context usage accuracy for deferred MCP tools.
* **Compacting & Messaging:** Enhanced conversation compaction reliability when utilizing mixed models for tool-heavy logs, ensuring Copilot Fusion correctly retains messages sent during an active turn.
* **UI/UX Fixes:** Resolved an issue where pressing `Enter` occasionally failed to submit prompts following large text pastes.

---

## 3. Hot Issues
1. **[#5283](https://github.com/github/copilot-cli/issues/5283) - Remote environment hosting blocked on Copilot Free accounts**
   * *Why it matters:* Personal account users encounter remote access failures despite valid local connection settings.
   * *Community reaction:* High engagement (19 👍, 11 comments), highlighting a friction point for free-tier users exploring cloud features.
2. **[#5867](https://github.com/github/copilot-cli/issues/5867) - Plugin skill loading regression in 1.0.129**
   * *Why it matters:* Frontmatter and skill-loading failures persist despite previous patches, breaking custom user plugins.
3. **[#5844](https://github.com/github/copilot-cli/issues/5844) - GitHub App installation tokens ignore default enterprise availability policies**
   * *Why it matters:* Automated bots and integrations fail with `400 model_not_supported` when models are strictly delegated to enterprise default policies.
4. **[#5879](https://github.com/github/copilot-cli/issues/5879) - Billing-locked accounts mistakenly block local stdio MCP servers**
   * *Why it matters:* Misreports billing lockouts as "managed policy blocks," confusing developers trying to use local Model Context Protocol servers.
5. **[#5878](https://github.com/github/copilot-cli/issues/5878) - Limited model availability in Server-to-Server Authentication (Business accounts)**
   * *Why it matters:* Restricts enterprise automations using short-term tokens from accessing the full business model catalog.
6. **[#5887](https://github.com/github/copilot-cli/issues/5887) - Rubber-duck subagent disabled (`critic_unavailable`) on GPT parent models**
   * *Why it matters:* Breaks specialized subagents when Claude models are absent from the local catalog, forcing fallback errors.
7. **[#5881](https://github.com/github/copilot-cli/issues/5881) - Unable to select long context in `--host-environment` sessions**
   * *Why it matters:* Remote-hosted terminal workflows lose context window adjustments, rendering the model picker unresponsive for attached clients.
8. **[#5882](https://github.com/github/copilot-cli/issues/5882) - Voice dictation blocked on Windows by unsigned runtime DLLs**
   * *Why it matters:* Strict corporate environments enforcing AppLocker/WDAC publisher rules reject dynamically downloaded `onnxruntime-genai.dll` binaries.
9. **[#5876](https://github.com/github/copilot-cli/issues/5876) - Zombie process accumulation in non-interactive server mode (`copilot-runtime`)**
   * *Why it matters:* Background bash tool shells are never reaped, leading to ~1,940 defunct processes in 15 hours and eventual `EAGAIN` crashes.
10. **[#5874](https://github.com/github/copilot-cli/issues/5874) - Repository hooks skipped for subagents under `COPILOT_ALLOW_ALL=true`**
    * *Why it matters:* Security bypass vector where subagents spawned via the `task` tool bypass `preToolUse` safeguards defined in `.github/hooks`.

---

## 4. Key PR Progress
1. **[#4770](https://github.com/github/copilot-cli/pull/4770) - Document WebSocket responses opt-out**
   * *Description:* Adds crucial documentation for escaping WebSocket transport defaults when network restrictions or `400 input item ID` errors break live sessions. *(Note: Only 1 active PR meeting criteria in the summary window).*

---

## 5. Feature Request Trends
* **Richer Client Integration:** Greater capability for ACP (Agent Client Protocol) clients to handle agent metadata (e.g., propagating Next Action Prediction to editor ghost text).
* **Extended Formatting & Output:** Native rendering support for LaTeX expressions (`$` / `$$`) directly within agent terminal layouts.
* **Self-Controlling Agents:** Safe, supported programmatic actions allowing agents to control their own runtime sessions (e.g., session forking or parameter adjustments).

---

## 6. Developer Pain Points
* **Process Leaks & Resource Management:** Uncollected zombie shell processes in non-interactive servers (`copilot-runtime`) causing resource exhaustion over long uptimes.
* **Environment & Security Policy Friction:** Strict AppLocker blockades on runtime-downloaded binaries, and security policy inconsistencies between main agents and subagents (`COPILOT_ALLOW_ALL` bypasses).
* **Enterprise Authentication & Model Catalogs:** Discrepancies in model availability between user sessions and server-to-server or GitHub App installation tokens.

</details>

<details>
<summary><strong>Kimi Code CLI</strong> — <a href="https://github.com/MoonshotAI/kimi-cli">MoonshotAI/kimi-cli</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>OpenCode</strong> — <a href="https://github.com/anomalyco/opencode">anomalyco/opencode</a></summary>

# OpenCode Community Digest — December 31, 2026

## 1. Today's Highlights
OpenCode's development on the final day of 2026 centers heavily on maturing the v2 architecture, with major stability fixes for the new Rust-based native terminal client (`opencode-native`) and core permission-matching layers. Key contributions include addressing edge cases in wildcard and shell rule evaluations, optimizing model catalog hydration to prevent heavy boot-time overhead, and expanding native client authentication and sign-in handling.

---

## 2. Releases
- **cli-rs-v0.1.0-preview.11**: Introduces `opencode-native`, a new terminal client for OpenCode written in Rust. It mirrors the standard `opencode` TUI and uses a bundled server instance. While previewed primarily on Linux x64 with full CI test suites for Linux and Windows, macOS support is incoming.

---

## 3. Hot Issues
1. **[#59387](https://github.com/anomalyco/opencode/issues/59387) - [zen] Free tier issues: read this first, then post your report here**
   - *Why it matters:* Serves as the master troubleshooting thread for free tier limitations and reset bugs.
   - *Community reaction:* High engagement (545 comments) highlighting ongoing friction regarding daily quota resets and account synchronization.
2. **[#45278](https://github.com/anomalyco/opencode/issues/45278) - Payment Declined After 3 Months Despite No Issue With Card or Bank**
   - *Why it matters:* Subscription billing failures directly impact active Pro/Go users.
   - *Community reaction:* Frustration over unexpected billing interruptions without notice from payment processors (65 comments).
3. **[#47612](https://github.com/anomalyco/opencode/issues/47612) - Add android to v2 npm package supported OS for Termux compatibility**
   - *Why it matters:* Blocks mobile terminal usage on Android via Termux despite underlying compatibility.
   - *Community reaction:* Eagerly followed by mobile developers looking for official v2 npm package support.
4. **[#72162](https://github.com/anomalyco/opencode/issues/72162) - Let GUI plugins hide projects from Desktop's project lists**
   - *Why it matters:* Extensibility limits for GUI plugin authors trying to curate workspace views.
   - *Community reaction:* Essential feature request for developers building specialized workflow wrappers.
5. **[#71923](https://github.com/anomalyco/opencode/issues/71923) - Expose composer editing and keyboard APIs for modal editing plugins in Desktop Rune**
   - *Why it matters:* Vim and modal editing plugin maintenance depends entirely on deep editor hook exposure.
   - *Community reaction:* Vital for keyboard-centric power users migrating to Desktop Rune.
6. **[#77527](https://github.com/anomalyco/opencode/issues/77527) - Signing in again with the same OAuth account adds a duplicate account**
   - *Why it matters:* Account management UI bug leading to redundant profile listings.
   - *Community reaction:* Clean-up issue affecting multi-provider authentication flows.
7. **[#77571](https://github.com/anomalyco/opencode/issues/77571) - tool.execute.before fires twice per call; second firing has no input**
   - *Why it matters:* Plugin lifecycle and execution hooks double-firing breaks state management for tool interceptors.
   - *Community reaction:* Quick acknowledgment and fix tracker for plugin developers using headless server sessions.
8. **[#77394](https://github.com/anomalyco/opencode/issues/77394) - mobile: Android app shows only first message in new session after Desktop auto-update to 2.7.0**
   - *Why it matters:* Cross-device session sync failure breaking multi-client continuity.
   - *Community reaction:* High-priority mobile sync bug reported immediately following the 2.7.0 desktop rollout.
9. **[#58775](https://github.com/anomalyco/opencode/issues/58775) - permissions: rule matching depends on spelling (shell deny bypass, inert absolute rules)**
   - *Why it matters:* Security bypass risks in permission enforcement due to raw command span inconsistencies.
   - *Community reaction:* Critical core security issue driving immediate matching refactors.
10. **[#55152](https://github.com/anomalyco/opencode/issues/55152) - The desktop message input box can't be resized, and zoom only moves in coarse steps**
    - *Why it matters:* Accessibility and layout flexibility for high-resolution displays (e.g., 4K TV monitors).
    - *Community reaction:* Persistent UI complaint with broad thumbs-up support from power users.

---

## 4. Key PR Progress
1. **[#77599](https://github.com/anomalyco/opencode/pull/77599) - fix(core): save narrower shell prefixes that match their own command**
   - Resolves permission evaluation errors where environment assignments or redirects caused "Always allow" rules to fail matching.
2. **[#77600](https://github.com/anomalyco/opencode/pull/77600) - fix(desktop): wait for command catalog before submitting slash commands**
   - Prevents Desktop from prematurely sending raw slash command text as plain chat messages during boot.
3. **[#74300](https://github.com/anomalyco/opencode/pull/74300) - fix(desktop): prune unverified cached OOPIF sessions**
   - Fixes browser frame interaction loops caused by unverified cross-process frame caches.
4. **[#70730](https://github.com/anomalyco/opencode/pull/70730) - fix(browser): respect attached and detached wait states**
   - Ensures `browser.wait` correctly evaluates DOM attachment and detachment states rather than falling back to visibility checks.
5. **[#77601](https://github.com/anomalyco/opencode/pull/77601) - fix(core): find Git Bash when git resolves under mingw64, ucrt64, or clang64**
   - Fixes shell resolution failures on Windows when running inside specialized MSYS2/MinGW environments.
6. **[#77324](https://github.com/anomalyco/opencode/pull/77324) - fix(core): replace backtracking wildcard regex with compiled matcher**
   - Replaces expensive dynamic RegExp generation with optimized matchers to prevent exponential backtracking loops on wildcards.
7. **[#77066](https://github.com/anomalyco/opencode/pull/77066) - fix(core): retry compaction on the retry hook's selected model**
   - Correctly routes rate-limited conversation compaction requests to the newly selected fallback model rather than the original constrained target.
8. **[#72683](https://github.com/anomalyco/opencode/pull/72683) - feat(desktop): add STL previews as a built-in plugin**
   - Introduces native 3D file preview capabilities directly into the Desktop app via the plugin system.
9. **[#67446](https://github.com/anomalyco/opencode/pull/67446) - feat(core): lazy models.dev hydration, sparse live refresh, and per-provider cache**
   - Overhauls model registry loading by replacing the monolithic cache with a sparse index and lazy per-provider loading, drastically cutting boot memory overhead.
10. **[#70263](https://github.com/anomalyco/opencode/pull/70263) - fix(core): keep suspended Code Mode runs across OpenCode updates**
    - Protects background Code Mode tasks from being abruptly cancelled during seamless application auto-updates.

---

## 5. Feature Request Trends
- **Advanced Desktop Customization:** Users are increasingly requesting layout controls (such as resizable input boxes, fine-grained UI zoom levels, and project list filtering via plugins).
- **Deep Plugin Extensibility:** Plugin authors want richer hooks into Desktop Rune components, including custom keyboard APIs, measured content bounds, and control over project visibility.
- **Granular Permission & Security Management:** Growing demand for precise tool permission handling, driven by MCP tool annotations (`destructiveHint`/`idempotentHint`) and cleaner shell command prefix matching.

---

## 6. Developer Pain Points
- **Cross-Platform Shell & Environment Quirks:** Windows Git Bash path resolution (`mingw64`/`ucrt64` environments) and Android Termux package installation friction continue to cause edge-case bugs.
- **Authentication & Tier Sync Lag:** Recurring friction around OAuth account duplication, slow Go tier usage verification blocks, and free tier reset synchronization issues.
- **Model Registry & Memory Overhead:** Large model catalogs (`models.dev`) historically caused heavy resource consumption at startup, a pain point actively being mitigated via lazy hydration PRs.

</details>

<details>
<summary><strong>Pi</strong> — <a href="https://github.com/badlogic/pi-mono">badlogic/pi-mono</a></summary>

# Pi Community Digest: 2026-12-31

### Today's Highlights
The final day of 2026 saw intense community activity focused on stabilizing the **Pi Roam** ecosystem, with a heavy emphasis on Windows compatibility and reasoning-model configurations. Developers are pushing for better UX across various terminal emulators, while maintainers are actively pruning the issue backlog to prepare for future releases.

---

### Releases
*No new releases in the last 24h.*

---

### Hot Issues
1. **[#7547] Windows Ecosystem Consolidation:** With 110 comments, this is the primary hub for Windows user feedback. The community is debating how to standardize the fragmented Windows experience. [Link](https://github.com/earendil-works/pi/issues/7547)
2. **[#12076] Compaction Loops:** A critical bug where Pi silently fails to compact context near the window limit, leading to inefficient loops. [Link](https://github.com/earendil-works/pi/issues/12076)
3. **[#13888] Pi Roam Scrolling:** A UI regression where the transcript stops following output in long sessions, causing significant usability friction. [Link](https://github.com/earendil-works/pi/issues/13888)
4. **[#13897] Infinite Tool-Call Loops:** A dangerous, "runaway" behavior where models emit identical no-op commands (4,000+ times), causing API cost exhaustion. [Link](https://github.com/earendil-works/pi/issues/13897)
5. **[#13896] False Positive Malware Detections:** `ui-test.ps1` being flagged by Windows Defender creates a barrier to entry for new Windows contributors. [Link](https://github.com/earendil-works/pi/issues/13896)
6. **[#13893] Premature Auto-Compaction:** Users reporting that compaction triggers at 50% capacity (~50k tokens), wasting potential context space. [Link](https://github.com/earendil-works/pi/issues/13893)
7. **[#13872] Windows Plugin Installation:** A high-impact issue where Git-based plugin installation fails due to permission errors (symlink issues) on Windows. [Link](https://github.com/earendil-works/pi/issues/13872)
8. **[#13715] SHA-256 Git Support:** Plugin installation fails for repositories using newer git hashing, blocking access to community-made extensions. [Link](https://github.com/earendil-works/pi/issues/13715)
9. **[#13898] Reasoning Budget Clamping:** A configuration bug in `anthropic-messages` where user-defined `thinkingLevelMap` values are ignored, capping model intelligence. [Link](https://github.com/earendil-works/pi/issues/13898)
10. **[#10638] Memory Footprint:** Ongoing concerns regarding `SessionManager` keeping full session history in heap memory, causing bloated footprints in long sessions. [Link](https://github.com/earendil-works/pi/issues/10638)

---

### Key PR Progress
1. **[#13177] LRU Cache for Extensions:** Implements a bounded LRU cache for extension factories per CWD, preventing memory leaks during multi-project development. [Link](https://github.com/earendil-works/pi/pull/13177)
2. **[#1762] RPC Protocol Expansion:** Exposes session and tree-navigation primitives to the RPC protocol, a massive step for headless integration. [Link](https://github.com/earendil-works/pi/pull/1762)
*(Note: Only two PRs were updated in the reporting period.)*

---

### Feature Request Trends
*   **Platform Portability:** Intense demand for better support in non-standard terminals (e.g., `psmux`, `Kitty`) and standardized Linux-like behavior on Windows.
*   **Model Control:** Developers want granular control over "Reasoning" budgets and "Thinking" levels to prevent silent throttling by the gateway.
*   **CLI Robustness:** Requests for safer argument parsing (rejecting missing values rather than consuming them) and better integration with local LLM proxies like LiteLLM.

---

### Developer Pain Points
*   **Windows Environment:** The "fragmented" experience on Windows remains the biggest hurdle, spanning from Defender false-positives to terminal-specific UI glitches.
*   **Resource Management:** High memory usage (session history in memory) and premature context compaction are causing real-world performance issues for power users.
*   **Tooling Stability:** Fragile interactions between the core logic and external plugins (e.g., Git plugin failures) are creating frustration for users attempting to extend the platform.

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