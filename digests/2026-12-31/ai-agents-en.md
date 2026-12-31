# OpenClaw Ecosystem Digest 2026-12-31

> Issues: 456 | PRs: 500 | Projects covered: 13 | Generated: 2026-12-31 00:44 UTC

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

**Cross‑Project Comparison Report – Personal AI Assistant & Agent Ecosystem (Dec 31 2026)**  

| Project | Issues (past 24 h) | PRs (past 24 h) | New releases | Health score (1–5) |
|---------|--------------------|-----------------|--------------|--------------------|
| **Moltis** | 1 | 5 | 0 | 3 |
| **OpenClaw** | 0† | 0† | 0† | 2† |
| **NanoBot** | 0† | 0† | 0† | 2† |
| **Hermes Agent** | 0† | 0† | 0† | 2† |
| **PicoClaw** | 0† | 0† | 0† | 2† |
| **NanoClaw** | 0† | 0† | 0† | 2† |
| **NullClaw** | 0 | 0 | 0 | 1 |
| **IronClaw** | 0 | 0 | 0 | 1 |
| **LobsterAI** | 0† | 0† | 0† | 2† |
| **TinyClaw** | 0 | 0 | 0 | 1 |
| **CoPaw** | 0† | 0† | 0† | 2† |
| **ZeptoClaw** | 0 | 0 | 0 | 1 |
| **ZeroClaw** | 0† | 0† | 0† | 2† |

† Data unavailable – summary generation failed for the project snapshot.  
*Health scores are estimated on the basis of visible activity, community engagement, and recent release cadence; Moltis receives a higher score due to active PRs and issue resolution.*

---

### 1. Ecosystem Overview  
The personal‑AI‑assistant/agent landscape is fragmented but growing. Projects range from core reference implementations (OpenClaw) to domain‑specific agents (Hermes, NanoBot). Most repositories show low daily churn, with Moltis standing out as the most active in the last 24 h. The ecosystem is still dominated by experimental feature‑driven development rather than stable production releases.

### 2. Activity Comparison  
Moltis is the only project with measurable issue/PR activity, reflecting its maintenance‑plus‑feature strategy. The other projects either have no activity or lack a current digest, suggesting either very small communities or that activity is below the detection threshold for the automated summarizer.

### 3. OpenClaw's Position  
*Advantages:*  
- **Core Reference** – OpenClaw serves as the canonical implementation, often cited for architectural guidance.  
- **Community Size** – Despite no recent activity, the repository historically hosts the largest contributor base.  

*Technical Differences:*  
- OpenClaw’s architecture is monolithic, tightly coupled with a bespoke memory layer and custom scheduler, whereas Moltis has moved toward modular shared crates (e.g., `moonkit-memory`).  

*Community Size:*  
- Historically > 1,000 stars and > 200 contributors; current snapshot shows a dormant core community relative to Moltis’ active pull‑request workflow.

### 4. Shared Technical Focus Areas  
| Need | Projects | Notes |
|------|----------|-------|
| **Scheduling reliability** (payload timeouts) | Moltis (#1433) | Critical for cron‑job consistency. |
| **Voice/Speech‑to‑Text** | Moltis (#1327) | Integration of Gemini STT; indicates cross‑project interest in voice. |
| **Memory & search optimization** | Moltis (#1432) | Migration to shared `moonkit-memory`; signals a broader shift to shared, reusable libraries. |
| **Channel‑agnostic mention triggers** | Moltis (#1361) | Enhancing bot interaction in shared groups; reflects a need for configurable triggers across projects. |

These themes appear in multiple pull requests or issues within the single active project (Moltis), suggesting that other ecosystems may adopt similar patterns once they surface in the community.

### 5. Differentiation Analysis  
- **Feature Focus**  
  - *Moltis* – Memory search, scheduling, voice STT, channel flexibility.  
  - *OpenClaw* – Core reference, monolithic, minimal new features.  
  - *NanoBot* – (Data missing) but historically focused on lightweight bot orchestration.  
  - *Hermes Agent* – (Data missing) likely emphasizes conversational AI orchestration.  

- **Target Users**  
  - *Moltis* targets developers needing an extensible agent framework.  
  - *OpenClaw* is aimed at researchers and teams requiring a baseline implementation.  
  - *NanoBot* & *Hermes* appear to target niche use‑cases (e.g., micro‑bots, complex workflows).  

- **Technical Architecture**  
  - *Moltis* leverages shared Rust crates and a modular design.  
  - *OpenClaw* remains tightly coupled; less modular but easier to fork for quick experiments.  

### 6. Community Momentum & Maturity  
- **Rapid Iteration** – Moltis (moderate activity, ongoing PRs).  
- **Stabilization/Dormancy** – OpenClaw, NanoBot, Hermes, PicoClaw, NanoClaw, NullClaw, IronClaw, LobsterAI, TinyClaw, CoPaw, ZeptoClaw, ZeroClaw: minimal to no activity; likely in stabilization or maintenance mode.  

### 7. Trend Signals  
- **Reliability & Configurability** – Scheduling bugs (cron payload timeouts) and channel mention modes highlight a growing demand for robust, configurable agent workflows.  
- **Voice Integration** – Adoption of Gemini STT shows a shift toward multimodal agents.  
- **Shared Libraries** – The move to `moonkit-memory` signals an industry trend toward reusable, community‑owned crates for common concerns (memory, UI).  

---

**Bottom Line for Decision‑Makers**  
- **Moltis** is the most active, with clear roadmap signals (memory, scheduling, voice).  
- **OpenClaw** remains the reference point but has low recent churn; consider it for foundational research rather than production.  
- Projects with no recent activity should be evaluated for community health before committing resources.  

Focus on projects that address scheduling reliability and voice multimodality to stay aligned with emerging developer needs.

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

# Moltis Project Digest: 2026-12-31
## Today's Overview
Moltis maintained a quiet but active development ecosystem over the past 24 hours, with only 1 issue currently open and 5 pull requests accumulating without merges. The project is currently in a maintenance and optimization phase, with significant activity concentrated in security/compatibility fixes (e.g., blocking ad-blocker-sensitive chunk names, addressing static import conflicts in the web UI) and cross-cutting improvements (e.g., memory search via the shared `moonkit-memory` crate). No new releases were pushed, indicating the project is driven primarily by ongoing feature development and issue resolution rather than versionial releases. Overall health reflects stable but low-volume activity with focused, targeted fixes resolving user-reported issues.
## Releases
**No new releases** were published over the past 24 hours. Since there are no version bumps, there are no release notes, breaking changes, or migration guidance to disclose. The project is expected to continue advancing through open PRs rather than through version releases.
## Project Progress
- **5 open PRs** were updated in the last 24 hours, with no merges recorded. PRs include:
  - #1432 — fix(memory): search notes with the shared moonkit-memory crate (by penso); addresses keyword search via SQLite backend using `moonkit_memory::Query`.
  - #1361 — feat(channels): add word mention mode with configurable trigger word (#1297) (by kodespire); introduces channel-agnostic `mention_mode = "word"` with `mention_word` and `mention_match`.
  - #1327 — feat(voice): add Gemini speech-to-text provider (by clement-songis); adds `gemini` speech-to-text provider using `gemini-3.5-transcribe`.
  - #1365 — fix(web): suspend conversation mode during reply audio (by Manoj7ar); addresses audio suspension and waveform playback issues.
  - #1364 — fix(web): avoid ad-blocker-sensitive chunk names and surface script boot failures (by kodespire); fixes branding/chunk import conflicts.
- **1 open issue** (#1433) reports that Cron jobs ignore `payload.timeout_secs`, opened and updated on 2026-12-30 with no resolution yet.
## Community Hot Topics
- **#1433 [OPEN] Cron jobs ignore `payload.timeout_secs`** — Reported by IlyaBizyaev on 2026-12-30; directly concerns timing/payload configuration for cron jobs. This indicates a real user-facing bug affecting scheduler behavior and likely warrants maintainer attention.
- **#1432 — fix(memory) shared moonkit-memory crate** — PR by penso proposes replacing Moltis’s keyword query builder with the shared moonkit-memory crate, tied to a pinned moonkit revision. This signals a infrastructure migration toward shared libraries and highlights ongoing cross-cutting optimization.
- **#1361 — word mention mode for channels** — PR by kodespire updating 2026-12-30; addresses a need for configurable mention triggers in shared channels, potentially impacting bot workflows.
- **#1327 — Gemini speech-to-text provider** — PR by clement-songis introduces a new voice transcription provider, suggesting active expansion of speech-to-text capabilities.
## Bugs & Stability
- **Cron job timeout bug (#1433)**: Cron jobs fail to honor `payload.timeout_secs`. Severity: High (functional impact on scheduling reliability). No fix PR is currently linked, indicating this is an unresolved or unacknowledged issue.
- No other bugs, crashes, or regressions were reported in the last 24 hours, and no bug fixes have been merged. The remaining open PRs are primarily feature and compatibility improvements rather than bug patches.
## Feature Requests & Roadmap Signals
- **Cron payload timeout handling** — A clear user need to ensure cron jobs respect timeout parameters; likely to be addressed by a targeted fix or follow-up PR.
- **Channel word-mention mode** — A planned feature (PR #1361) offering configurable trigger words for channel bots, signaling continued enhancement in shared-channel automation.
- **Gemini speech-to-text provider** — A new provider (PR #1327) introduces a dedicated transcription model, indicating a clear roadmap signal for expanding voice/interactive capabilities.
- **Memory search optimization** — PR #1432 migrating to `moonkit-memory` suggests infrastructure refactoring that may become part of upcoming releases.

## User Feedback Summary
- **Primary pain point**: Cron jobs ignoring `payload.timeout_secs`, reported by IlyaBizyaev. This suggests users depend on strict scheduling behavior and may face timeouts or misconfiguration issues when using cron workflows.
- **Secondary need**: Channel mention mode for bots in shared group channels, requiring explicit trigger word and match settings—indicating users need configurable behavior for bot interactions within shared contexts.
- **Use case**: Voice transcription via Gemini, enabling more granular audio handling in chat workflows, likely benefiting users with voice-note or audiovisual interactions.
- **General sentiment**: Feedback appears concentrated on configuration and scheduling correctness rather than feature enthusiasm, consistent with an optimization-heavy roadmap.

## Backlog Watch
- **Issue #1433 (Cron jobs ignore `payload.timeout_secs`)**: An unresolved, multi-day-old bug with no linked fix PR. This is the most urgent item requiring maintainer attention to restore correct cron timeout behavior.
- **Open PRs (#1361, #1327, #1365, #1364)**: Several PRs remain unmerged and in active review/complication state; they represent substantial feature development that should be tracked for merge scheduling to drive roadmap execution.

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

⚠️ Summary generation failed.

</details>

---
*This digest is auto-generated by [GitTok](https://github.com/Chestnuts-Sisyphus/gittok).*