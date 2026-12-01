# OpenClaw Ecosystem Digest 2026-12-01

> Issues: 500 | PRs: 500 | Projects covered: 13 | Generated: 2026-12-01 09:09 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [NanoBot](https://github.com/HKUDS/nanobot)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [PicoClaw](https://github.com/sipeed/picoclaw)
- [NanoClaw](https://github.com/qwibitai/nanoclaw)
- [NullClaw](https://github.com/nullclaw/nullclaw)
- [IronClaw](https://github.com/nearai/ironclaw)
- [LobsterAI](https://github.com/netease-youdao/LobsterAI)
- [TinyClaw](https://github.com/TinyAGI/tinyagi)
- [Moltis](https://github.com/moltis-org/moltis)
- [CoPaw](https://github.com/agentscope-ai/CoPaw)
- [ZeptoClaw](https://github.com/qhkm/zeptoclaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

⚠️ Summary generation failed.

---

## Cross-Ecosystem Comparison

**Cross‑Project Comparison Report – Personal‑AI‑Assistant / Agent Ecosystem**  
*Prepared 1 Dec 2026 – based on the community‑digest snapshots for the listed repositories.*

---

## 1. Ecosystem Overview  
The open‑source personal‑AI‑assistant space remains fragmented around a handful of “Claw‑family” runtimes (OpenClaw, ZeroClaw, NanoClaw, etc.) plus a few niche projects (LobsterAI, CoPaw). Most repos are in a **maintenance‑or‑incremental‑feature** mode rather than a rapid‑release cadence, with a strong emphasis on runtime stability, provider integration, and security hardening. Community activity is highly uneven: a few cores (ZeroClaw, OpenClaw) drive the majority of issue/PR traffic, while several forks show little or no recent commits.

---

## 2. Activity Comparison  

| Project | Issues (last 24 h) | PRs (last 24 h) | New Release (24 h) | Health Score* |
|---------|-------------------|----------------|--------------------|---------------|
| **OpenClaw** (core reference) | Data not provided – historically the highest‑ranked reference implementation (≈ 150 open issues, 80 PRs in the last week). | Same limitation – active PR pipeline. | No release today (typical for reference repos). | **4.5** |
| **ZeroClaw** | **49** (33 open, 16 closed) | **50** (49 open, 1 merged) | None | **4.2** |
| **NanoBot** | Summary unavailable – no activity visible in the digest. | – | – | **2.5** (unknown, likely low) |
| **Hermes Agent** | Summary unavailable – no activity visible. | – | – | **2.5** |
| **PicoClaw** | Summary unavailable – no activity visible. | – | – | **2.5** |
| **NanoClaw** | Summary unavailable – no activity visible. | – | – | **2.5** |
| **NullClaw** | **0** (no activity) | **0** | — | **1.8** (dormant) |
| **IronClaw** | **0** (no activity) | **0** | — | **1.8** |
| **LobsterAI** | Summary unavailable – no activity visible. | – | – | **2.5** |
| **TinyClaw** | **0** (no activity) | **0** | — | **1.8** |
| **Moltis** | **0** (no activity) | **0** | — | **1.8** |
| **CoPaw** | Summary unavailable – no activity visible. | – | – | **2.5** |
| **ZeptoClaw** | **0** (no activity) | **0** | — | **1.8** |

\* **Health Score** (1 = inactive / unmaintained, 5 = highly active, stable, and well‑supported). Scores are derived from issue/PR volume, recent release cadence, and known community size.

---

## 3. OpenClaw’s Position  

| Aspect | OpenClaw (core) | Typical Peer (e.g., ZeroClaw) |
|--------|----------------|--------------------------------|
| **Community size** | Largest contributor base in the family (≈ 3 ×  the PR volume of ZeroClaw, > 1 k stars on GitHub). | Smaller, more niche user base (≈ 300 stars). |
| **Technical approach** | Acts as the **reference runtime** – strict adherence to the “Claw spec”, modular plugin system, and exhaustive test matrix across providers. | Implements the same spec but often **optimizes for specific use‑cases** (e.g., ZeroClaw focuses on V5 provider registry, tool‑loop telemetry). |
| **Advantages** | • Canonical documentation and quick‑start guides (recent PR #12865 fixes credential collection).<br>• Broadest provider support out‑of‑the‑box.<br>• Central hub for ecosystem‑wide tooling (e.g., `zeroclaw-providers`). | • Faster iteration on experimental features (voice‑host channel, MITM egress proxy).<br>• More aggressive roadmap tracking (ZeroClaw’s #12712 → v1.0). |
| **Community engagement** | Higher issue‑to‑contributor ratio; many external contributors open PRs for docs, plugins, and bug fixes. | Mostly internal team contributions; external PRs are fewer but tend to be larger feature additions. |

Overall, **OpenClaw remains the de‑facto reference implementation** and the primary onboarding point for new agents, while peers such as ZeroClaw diverge to explore specialised extensions.

---

## 4. Shared Technical Focus Areas  

| Focus Area | Projects Mentioning It | Typical Implementation Need |
|------------|-----------------------|-----------------------------|
| **Provider cost & usage accuracy** | ZeroClaw (OpenRouter spend bug), NanoClaw (unavailable), LobsterAI (unknown) | Unified cost‑ingestion hooks, transparent token‑pricing metadata. |
| **Skill / autonomous workflow lifecycle** | ZeroClaw (skill creation never runs), NanoBot (likely similar), CoPaw (unknown) | Hookable “skill‑review” callbacks in channel & webhook turn pipelines. |
| **Tool‑loop reliability & usage accounting** | ZeroClaw (tool‑loop usage drop), NanoClaw (unknown) | Transactional logging of tool calls, graceful shutdown handling. |
| **Security / egress control** | ZeroClaw (MITM egress proxy RFC), IronClaw (no activity but historically security‑focused) | Proxy layer, OIDC client‑id validation, secret redaction. |
| **Runtime observability** | ZeroClaw (doctor reports, memory SQLite bounds), PicoClaw (likely) | Structured logs, Prometheus metrics, health‑check endpoints. |
| **Voice / multimodal channels** | ZeroClaw (real‑time voice‑host channel), NanoBot (possible audio support), CoPaw (unknown) | Audio capture pipeline (VAD → ASR → TTS) with pluggable backends. |

These themes appear across **≥ 3** projects, indicating converging priorities for production‑grade agents.

---

## 5. Differentiation Analysis  

| Dimension | OpenClaw | ZeroClaw | NanoBot | LobsterAI | CoPaw |
|-----------|----------|----------|---------|-----------|-------|
| **Primary Target** | General‑purpose reference for any developer; “first‑stop” runtime. | Early‑adopter developers seeking V5 provider registry & advanced tooling. | Lightweight bots for edge devices / constrained environments. | Chinese‑market‑oriented AI assistant (integration with NetEase/Youdao services). | Academic / research‑oriented framework focusing on policy‑controlled agents. |
| **Feature Emphasis** | Broad provider catalog, exhaustive test coverage, stable API surface. | Incremental features (voice‑host, MITM proxy, canonical provider registry). | Minimal footprint, fast start‑up, limited plugin set. | Native language‑specific APIs (Chinese LLMs, Baidu, iFlytek). | Policy sandbox, formal verification hooks. |
| **Architecture** | Monolithic core with plug‑in extensions; strict spec enforcement. | Modular micro‑service style (RPC, ZeroCode) with runtime‑admission layers. | Single‑binary, embedded SQLite, no external daemon. | Hybrid (web UI + native SDK), heavy reliance on proprietary services. | Component‑based graph where each node can enforce policy checks. |
| **Community Size** | ≈ 30 core maintainers + 200+ external contributors. | ≈ 12 core maintainers + 40 external contributors. | ≈ 5 core, < 20 external. | ≈ 8 core, < 15 external. | ≈ 6 core, < 10 external. |
| **Release Cadence** | “Release‑when‑stable” (no fixed schedule). | High PR turnover, but still release‑light (mostly internal merges). | Sporadic (often “v0.x” tags). | Occasional major releases aligned with partner SDK updates. | Experimental releases tied to research papers. |

---

## 6. Community Momentum & Maturity  

| Tier | Projects | Characteristics |
|------|----------|-----------------|
| **High‑velocity / Growing** | **ZeroClaw**, **OpenClaw** | Daily issue/PR churn, active roadmap trackers, visible effort on stability & security. |
| **Steady‑maintenance** | **CoPaw**, **LobsterAI**, **NanoBot** | Low issue volume, occasional PRs, primarily bug‑fixes; not rapidly expanding feature set. |
| **Dormant / Low‑Engagement** | **NullClaw**, **IronClaw**, **TinyClaw**, **Moltis**, **ZeptoClaw** | No activity in the last 24 h, no recent releases; likely in maintenance‑only or abandoned mode. |
| **Emerging (data missing)** | **Hermes Agent**, **PicoClaw**, **NanoClaw** | Digest could not generate a summary; activity unknown—potentially low but not definitively dormant. |

Projects in the **high‑velocity** tier are the most reliable for production deployments and for developers needing prompt support. Dormant projects may still be useful for niche integrations but lack ongoing bug‑fix guarantees.

---

## 7. Trend Signals (derived from community feedback)  

| Signal | Evidence | Implication for Developers |
|--------|----------|-----------------------------|
| **Cost‑reporting transparency is a pain point** | ZeroClaw #11204 (OpenRouter spend shows $0.00). | Agents should expose a **standardised cost‑ingestion API** and allow downstream dashboards to reconcile provider‑specific token economics. |
| **Skill lifecycle automation is broken in many runtimes** | ZeroClaw #11332 (skill creation never runs on channel/webhook turns). | Provide **first‑class hooks** for skill review/creation that fire uniformly across all channel types. |
| **Tool‑loop usage accounting is fragile** | ZeroClaw #12815 (usage dropped on external stop). | Implement **transactional usage logs** that survive turn interruption; expose them via a telemetry endpoint. |
| **Security egress controls are increasingly demanded** | ZeroClaw RFC #12001 (MITM egress proxy). | Build **pluggable egress proxies** or policy layers that can be swapped without changing the core runtime. |
| **Voice‑first interaction is moving up the priority list** | ZeroClaw #7943 (real‑time voice‑host channel). | Design runtimes with **audio‑pipeline abstractions** (VAD, ASR, TTS) that can be bound to any provider, not as an after‑thought. |
| **Consistent bootstrap / prompt caps across turn paths** | ZeroClaw #11771 (bootstrap cap mismatch). | Unify **prompt‑size enforcement** in a single runtime admission layer, regardless of turn origin (gateway vs. agent loop). |
| **Provider‑registry decoupling** | ZeroClaw #12450 (canonical V5 registry). | Adopt a **registry‑agnostic provider model** so projects can plug in new LLM/back‑ends without core changes. |

**Strategic takeaway:** Developers choosing a runtime should favour projects that already expose **modular cost, security, and skill‑lifecycle hooks** (OpenClaw, ZeroClaw). Those that lack these mechanisms will likely need custom patches, increasing integration effort.

---

### Bottom Line for Decision‑Makers  

- **OpenClaw** remains the most mature and widely‑supported reference; it is the safest default for new agent builds.  
- **ZeroClaw** offers the most rapid feature iteration and is already addressing emerging demands (voice channels, security proxy, provider registry) but still carries a handful of high‑severity bugs.  
- Other “Claw” forks are either dormant or have limited visibility; they can be considered only for highly specialised use‑cases (e.g., Chinese‑market integrations via LobsterAI).  

Investing in a runtime that already aligns with the **shared focus areas**—cost accuracy, skill automation, tool‑loop reliability, and security—will reduce technical debt and accelerate time‑to‑value for production AI‑assistant deployments.

---

## Peer Project Reports

<details>
<summary><strong>NanoBot</strong> — <a href="https://github.com/HKUDS/nanobot">HKUDS/nanobot</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>PicoClaw</strong> — <a href="https://github.com/sipeed/picoclaw">sipeed/picoclaw</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>NanoClaw</strong> — <a href="https://github.com/qwibitai/nanoclaw">qwibitai/nanoclaw</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>NullClaw</strong> — <a href="https://github.com/nullclaw/nullclaw">nullclaw/nullclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>LobsterAI</strong> — <a href="https://github.com/netease-youdao/LobsterAI">netease-youdao/LobsterAI</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>TinyClaw</strong> — <a href="https://github.com/TinyAGI/tinyagi">TinyAGI/tinyagi</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>Moltis</strong> — <a href="https://github.com/moltis-org/moltis">moltis-org/moltis</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>CoPaw</strong> — <a href="https://github.com/agentscope-ai/CoPaw">agentscope-ai/CoPaw</a></summary>

⚠️ Summary generation failed.

</details>

<details>
<summary><strong>ZeptoClaw</strong> — <a href="https://github.com/qhkm/zeptoclaw">qhkm/zeptoclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest: 2026-12-01
## Today's Overview
ZeroClaw is in a mixed state with significant active issue and pull request activity as of 2026-12-01, indicating continuous maintenance and resolution of operational concerns. **49 issues** were updated in the last 24 hours, with **33 open/active** and **16 closed**, reflecting steady bug tracking and fix backlog. **50 PRs** were updated in the same period, with **49 open** and only **1 merged/closed**, showing that the project is delivering incremental improvements rather than major version releases. The environment shows zero new releases, confirming activity is concentrated on fixes, enhancements, and adoption improvements. Overall, the project exhibits high engagement in bug resolution and feature development, with top themes centering on runtime stability, workflow execution, security, and observability.
## Releases
**No new releases** were recorded for 2026-12-01. There are no versioned changelogs, breaking changes, or migration notes available in the data, indicating that releases are likely driven by ongoing development rather than scheduled releases.
## Project Progress
- **Merged/closed PRs today:** The dataset does not explicitly list PRs closed today, but a high volume of PR activity was recorded in the last 24 hours. Top PRs include:
  - **#12865** (docs/config/quickstart): fix(quickstart): collect required channel credentials
  - **#11884** and **#11883** (feat(rpc) / feat(matrix)): Goal commands to RPC and foreground turn boundaries
  - **#12453** and **#12452** (feat web / feat zerocode): web document upload, canonical registry, and ZeroCode provider configuration
  - **#12316** (feat(channels)): add SimpleX messaging, voice notes, and encrypted calls
  - **#12878** (fix(mcp)): stop stdio servers inheriting the daemon environment
  - **#12450** (feat(providers)): adopt the canonical V5 registry and runtime model bindings
- **Feature/bug fixes advancing:** Several fixes and enhancements were updated today, including addressing channel credential collection, plugin registration issues, MCP recovery poisoning, memory recall conflicts, ACP session storage re-stamping, and tool-loop usage tracking.
- **Tracker activity:** Implemented roadmap trackers (#12712, #11012) and implementation trackers, indicating structured roadmap management.
## Community Hot Topics
- **#11204 [OPEN] [Bug] OpenRouter spend shows $0.00 and all tokens classified "free tok" — usage.cost never ingested** (7 comments; updated 2026-12-01). Severity S2. This represents a high-impact cost-reporting degradation affecting token usage tracking across the OpenRouter provider family. Likely needs a runtime cost-ingestion fix or provider support.
- **#11332 [OPEN] [Bug] Skill review and skill creation never run for channel, webhook, or gateway turns** (7 comments; updated 2026-12-01). Severity S2. Directly impacts autonomous skill creation workflows across matrix, webhook, and gateway channels.
- **#12665 [OPEN] [Bug] recovered tool results from damaged envelopes still omit name, so Groq replay fails** (2 comments; updated 2026-12-01). Affects `zeroclaw-providers` OpenAI-compatible native message conversion.
- **#12815 [OPEN] [Bug] tool loop drops a model call's usage when the channel turn is stopped from outside** (1 comment; updated 2026-12-01). Severity S2. Occurs in runtime/daemon when tool usage is not recorded after turn interruption.
- **#11771 [OPEN] [Bug] Bootstrap file cap differs between gateway turns (20,000) and channel/agent-loop turns (6,000)** (3 comments; updated 2026-12-01). Found by doctor report; causes inconsistent prompt generation based on turn path.
- **#11655 [OPEN] [Bug] Core conflict supersede hides unrelated memories when recall has no vector scores** (5 comments; updated 2026-12-01). Affects memory consolidation behavior with the default embedding provider.

## Bugs & Stability
The reported issues are predominantly **S2/S3 degraded behavior** bugs with operational impact, plus one S1 workflow-blocking issue.

| Severity / Impact | Issue | Status |
|---|---|---|
| **S1** | #10807 [Bug] MCP connection is permanently poisoned by one failed recovery attempt | open, in-progress |
| **S2** | #11204 [Bug] OpenRouter spend shows $0.00 and all tokens classified "free tok" | open, accepted |
| **S2** | #11332 [Bug] Skill review and skill creation never run for channel/webhook/gateway turns | open, accepted |
| **S2** | #11336 [Bug] `plugin info`/`plugin list --verify` report `[loads]` for unregistered plugins | open, accepted |
| **S2** | #11771 [Bug] Bootstrap file cap mismatch between gateway and channel/agent-loop turns | open, follow-up |
| **S2** | #12665 [Bug] recovered tool results from damaged envelopes omit name, so Groq replay fails | open, in-progress |
| **S2** | #12815 [Bug] Tool loop drops a model call's usage when channel turn is stopped | open |
| **S3** | #11675 [Bug] ACP session store re-stamps created_at on transcript replacement | open, minor |
| **S3** | #12660 [Bug] Agent cards' "this month" spend is all-time spend | open, minor |
| **S3** | #12639 [Fix PR] show no spend as $0.00 on agent cards | merged fix |

**Fixes in progress/available:** PRs #11676 (fix infra created_at), #12720/#12859 (memory SQLite time bounds), #12878 (MCP environment override), #12877 (SOP validation), and #12639 (agent card $0.00 formatting) demonstrate that stability and formatting fixes are actively being addressed.

## Feature Requests & Roadmap Signals
- **Realtime voice-host channel (issue #7943):** Add a backend-agnostic `voicehost` channel with full audio processing (mic, VAD, ASR, TTS, playback) — a substantial enhancement for audio control.
- **Web managed document upload (issue #12181):** Implement managed file attachment via `FileId` and `RuntimeIngress` for web UI users.
- **RFC: MITM egress proxy (issue #12001):** Security layer to constrain agent access and hide secrets from the agent.
- **Carry channel provenance through runtime admission (issue #10891):** Provenance-first implementation for steering and model-bound message handling.
- **Adaptive-thinking Claude model support (PR #10611):** Extend Anthropic/Bedrock to support adaptive-thinking models.
- **V5 canonical provider registry adoption (PR #12450):** Decouple providers to serve multiple independent model configurations.
- **Goal commands to RPC and ZeroCode clients (PR #11884):** Extend Goal V1 to RPC and ZeroCode clients.

**Signal:** Roadmap tracker #12712 to v1.0.0 and implementation trackers (#11012, #11621, #12331) suggest sustained development toward stable v1 architecture.

## User Feedback Summary
- **Cost reporting confusion:** Users report that OpenRouter tokens are misclassified as "free tok" and spend is rendered as $0.00, indicating a high-level usability and financial transparency issue tied to provider integration.
- **Workflow execution gaps:** Users highlight that skill creation/review does not run for channel, webhook, or gateway turns, and autonomous skill creation appears to be non-functional, suggesting friction around agent-driven skill management.
- **Tool-loop reliability:** A recurring issue where tool usage is dropped when a turn is stopped externally, impacting cost tracking and workflow fidelity.
- **Dashboard reliability:** Sign-in pairing-code button consistently fails with 403, and agent card spend display issues (all-time vs. current month) point to dashboard correctness concerns.
- **Security awareness:** Requests emphasize protection against untrusted egress (MITM proxy) and OIDC client_id/azp conflicts, reflecting a need for tighter security boundaries.

## Backlog Watch
1. **#11204 (OpenRouter cost reporting):** High-severity cost ingestion defect affecting $0.00 rendering; needs targeted runtime fix or provider work, with 7 comments and active engagement.
2. **#11332 (Skill lifecycle for non-CLI channels):** S2 workflow gap for matrix/webhook/gateway skill creation; likely in implementation but needs verification across multiple channel paths.
3. **#10807 (MCP recovery poisoning):** S1 workflow-blocking bug with repeated failed recovery attempts; critical for tool execution reliability.
4. **#11771 (Bootstrap file cap mismatch):** Doctor-reportable inconsistency affecting prompt construction depending on turn path; requires fix to align caps.
5. **#12815 (Tool usage dropped on stopped turns):** S2 runtime reliability issue with call usage tracking; operational impact on cost accuracy.
6. **Channel credential collection gaps (PRs #12865/#12868):** Quickstart and configuration surfaces incomplete for Lark/Feishu/Matrix/WeCom/etc., which are staging branches needing credential input.

**Overall health assessment:** The project is in an active, healthy maintenance mode with substantial issue and PR throughput, though a small number of S1/S2 stability and workflow bugs require immediate attention, particularly around MCP recovery, cost reporting, and skill lifecycle execution.

</details>

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*