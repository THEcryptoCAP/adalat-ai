# adalat-ai
# Adalat AI — Associate, CTO’s Office — 3‑Day Interview Guide

> **For:** IIT‑Delhi finalist · MERN shipper · GitHub [`THEcryptoCAP`](https://github.com/THEcryptoCAP) · crypto repos are OK if you frame them as adversarial/engineering discipline  
> **Role:** Hybrid **engineer‑operator** next to CTO — dashboards, trackers, onboarding ops, CTO knowledge base — *not* a pure ML role  
> **Updated:** May 2026 — includes Kerala mandate + national eCourts AI narrative  

**How to use this file:** skim §1 → execute the **72‑hour plan** → drill §9–§10 aloud. Memorize §3 one‑pager + §6 diagrams until you can whiteboard them in 120 seconds.

---

## Table of contents

1. [TL;DR — how you win](#1-tldr--how-you-win)
2. [72‑hour sprint (hour‑by‑hour)](#2-72-hour-sprint-hour-by-hour)
3. [Role & JD cheat sheet](#3-role--jd-cheat-sheet)
4. [Company one‑pager](#4-company-one-pager)
5. [India justice‑tech landscape (2025–2026)](#5-india-justice-tech-landscape-20252026)
6. [Product modules + plausible architecture](#6-product-modules--plausible-architecture)
7. [Open‑source map (what to name‑drop safely)](#7-open-source-map-what-to-name-drop-safely)
8. [How YOU should answer “crypto → legal‑tech?”](#8-how-you-should-answer-crypto--legal-tech)
9. [Mock interview bank — question + model answer](#9-mock-interview-bank--question--model-answer)
10. [Behavioral pack (STAR stubs you can personalize)](#10-behavioral-pack-star-stubs-you-can-personalize)
11. [Take‑home predictor + grading rubric](#11-take-home-predictor--grading-rubric)
12. [Application checklist (artifact > keywords)](#12-application-checklist-artifact--keywords)
13. [Sources](#13-sources)

---

## 1. TL;DR — how you win

| They hire for | Proof you bring | Honest gap to close fast |
|---|---|---|
| Ships **real internal tools** (not vibe demos) | HansHills website, PolyNews, repo depth | Polish 1 dashboard repo: tests + CI + deploy |
| **Python + spreadsheets + Airtable** fluency | Learn in 72h — doable | Tiny Airtable → pandas → email script committed to GitHub |
| **AI dev tooling literacy** Cursor/Claude | Use it to *build this week’s artifact* | Record 45s screen cap of your workflow |
| **Bridge tech ↔ partnerships** | TRYST + PE stakeholder exposure | Prep 2 stories with *names redacted*, metrics |
| Writes clearly | Briefs emails in prep | Rewrite CV: kill buzzwords, add tools/outcomes |

**Non‑negotiable thesis for every interview:**

> “I’m not applying to bench ML — I’m applying to multiply the CTO’s leverage: dashboards, ingestion, hiring ops, and turning messy partner truth into dependable systems.”

---

## 2. 72‑hour sprint (hour‑by‑hour)

### Day 1 — Understand + credibility artifact (8–10 h)

| Time | Focus | Output |
|---|---|---|
| 0–1 h | Read this doc + JD on [careers page](https://www.adalat.ai/careers/associate-cto-office) | Highlight 5 verbs you’ll repeat in interviews |
| 1–3 h | Skim §4–§7; draw §6 diagrams on paper twice | Rough diagram without looking |
| 3–6 h | **Build:** Airtable (or mocked CSV “courts”) → Python script pulls rows, flags `Age_in_stage_days > 30`, writes `stuck.csv` | GitHub repo with README |
| 6–8 h | **Build:** Minimal Streamlit/Next dashboard on that data OR email digest via SMTP/SendGrid | Public URL or screenshot |
| 8–9 h | Write 180‑word “why Adalat” + watch [Fast Forward pitch](https://youtu.be/M4AjYtfxoJU?si=Gji9kVBmK4oRHkHn&t=84) | Paragraph committed to memo |

### Day 2 — AI + tech depth without overclaiming (8–10 h)

| Time | Focus | Output |
|---|---|---|
| 0–2 h | Read Kerala policy talking points §5 — memorize 4 bullets | Able to cite without notes |
| 2–5 h | **Mini ML artifact (pick one):** (a) `faster-whisper` baseline on Indian audio clip + WER note, OR (b) chunk + embed 20 Supreme Court texts + naive RAG in notebook | Repo folder `/experiments` |
| 5–7 h | Mock: §9 Questions **Q1–Q15** aloud, record ugly audio, re‑do | Cleaner second take |
| 7–9 h | System design drill: transcribe‑at‑scale + internal CRM §9 Q‑design‑1–2 | One page handwritten notes |

### Day 3 — Behavioral + rehearsal + submission (8–10 h)

| Time | Focus | Output |
|---|---|---|
| 0–3 h | §10 STAR stories finalized (3 anchors) | Doc you can skim pre‑call |
| 3–5 h | §9 remainder + curveballs aloud | Timing 90s max per answer |
| 5–6 h | **Polish repo:** tests (even 3), lint, GH Action, pinned repos | Employer‑safe top 6 pins |
| 6–7 h | Compose Airtable application + referral DM template | Saved drafts |
| 7–10 h | **Full mock:** 75 min blocked with friend recording | Critique notes |

---

## 3. Role & JD cheat sheet

**Elevator (~20 s):**

> “You need someone who speaks both spreadsheet and codebase — ships onboarding dashboards, stitches Airtable/Slack/Linear, reads diffs Cursor wrote but doesn’t blindly merge, and briefs execs cleanly. That’s exactly what I want to specialize in beside a CTO.”

**Decoded responsibilities → what to say:**

| JD line | Interview translation |
|---|---|
| “Scripts that pull Slack, Gmail, **Granola**, Linear…” | Treat meeting + messaging + issue trackers as **first-class ingestion** into briefs/trackers—you’re not spreadsheet-only ops |
| Real tools vs vibe code | Tests, CI, logging, rollback story |
| Understand transcription/deployments/model training | You’ll *learn* prod; curiosity > mastery day 1 |
| Partnerships data infra | CRM‑for‑courts mental model |
| HR ops / onboarding | Lightweight ATS + rituals |
| Bridge tech ↔ partnerships | Ticket synthesis + SLA language |
| CTO knowledge base | Decision logs OKRs-style |

**Skills they list:** Python **or** TS/Go • AI coding tools • Excel/Airtable • ambiguity.

---

## 4. Company one‑pager

**One sentence:**

> Built‑in‑India justice stack (~9 states / large courtroom footprint per their copy) spanning **streaming Indic transcription**, **case‑flow dashboards**, **OCR/legal doc structuring**, **WhatsApp‑style citizen surfaces**, **summarisation** — **non‑profit**, remote, mission‑heavy team.

**Memorizable proof points:**

- Public materials claim **coverage across 9 Indian states**, **~⅕ of subordinate judiciary** — use their wording, not hearsay precision.
- Kerala is the anchor story: HC‑driven rollout of **witness deposition transcription** workflow with governance guardrails (**policy on AI tools in district judiciary**).

**CEO / CTO angle (credibility lines only):**

- CEO **Utkarsh Saxena**: law + policy pedigree; courtroom stakeholder fluency matters more than trivia.
- CTO **Arghya Bhattacharya**: multilingual NLP researcher profile; cares about **low‑resource languages**, **privacy/sovereignty**, disciplined execution.

---

## 5. India justice‑tech landscape (2025–2026)

Use this section to sound “current,” not encyclopedic:

| Layer | What it is | Why interviewers nod |
|---|---|---|
| **NJDG** | Pendency/decision dashboards | Operational reality of courts |
| **eCourts CIS / dashboards** | Core case MIS | Where integrations land |
| **ICJS “one data once”** narrative | Criminal justice interoperability | Prosecution‑police‑court linkage |
| **Phase III modernization** | National digital push + pilots | Govt tailwind parallel to nonprofits |
| **Supreme Court / eCommittee pilots** | **LegRAA** (research assist), **Digital Courts**, **voice ASR‑SHRUTI**, **PANINI** translation mentions in press narratives | Shows you read beyond one vendor |
| **State HC policy** | Kerala explicit AI transcription policy — human verification, uploads to CMS, nodal officers | Regulated deployment > “YOLO GPT” |

**Safe legal procedure hooks (spoken lightly):**

- **Witness recording / Section 164** CrPC analogue under new codes is still conversational currency — judges care about authenticity + signature + sealed record metaphors **even if statute numbers drift** → emphasize **verification workflow**, not acronym bingo.

---

## 6. Product modules + plausible architecture

Public modules ([products](https://www.adalat.ai/products)): **Live transcription**, **case flow**, **OCR/automation**, **litigant chatbots**, **judicial summarization**.

### Diagram A — Macro system

```mermaid
flowchart TB
  subgraph edge["Court edge"]
    MIC[Bench audio]
    CL[Clerk UI / editor]
  end
  
  subgraph core["Gov-grade core (conceptual)"]
    ASR[Streaming ASR + VAD]
    DIAR[Diarisation]
    TR[Audit-logged transcript store]
    PG[(PostgreSQL / case DB)]
    OBJ[(Object store: audio, scans)]
    OCR[Printed doc OCR pipeline]
    RAG[Summaries / retrieval]
    BOT[Litigant channel e.g. WhatsApp]
  end
  
  MIC --> ASR --> DIAR --> TR
  CL --> TR
  TR --> PG
  OBJ --> OCR --> PG
  PG --> RAG
  PG --> BOT
```

### Diagram B — CTO office internal stack (YOUR lane)

```mermaid
flowchart LR
  AT[Airtable / trackers]
  SL[Slack / email]
  LN[Linear / issues]
  PY[Python jobs]
  DB[(SQLite / DuckDB mart)]
  DASH[Streamlit / Next dashboard]
  
  AT --> PY
  SL --> PY
  LN --> PY
  PY --> DB --> DASH
```

### Diagram C — “Onboarding funnel” ontology

```mermaid
flowchart LR
  L[Lead HC / policy window] --> M[MoU / approval]
  M --> H[Hardware + network audit]
  H --> P[Pilot courtroom]
  P --> TR[Trainer + clerk enablement]
  TR --> GA[County / state scale]
```

---

## 7. Open‑source map (what to name‑drop safely)

| Need | OSS / pattern |
|---|---|
| Streaming ASR | Whisper family, Faster‑Whisper, NVIDIA NeMo, Indic‑aware community forks |
| VAD | Silero, WebRTC VAD-class approaches |
| Diarisation | pyannote.audio (license awareness) |
| OCR Indic | PaddleOCR ecosystem, classical Tesseract stacks |
| RAG pattern | Chunk by legal headings, multilingual embeddings eg `bge-m3` class models |
| Privacy posture | Discuss **VPC / on‑prem / air‑gapped** inference without naming exact Adalat setup |

Avoid claiming “they use library X”; say **“Likely architectures include…”**.

---

## 8. How you should answer “crypto → legal‑tech?”

**Model 45‑second pivot:**

> “Most of my public repos stress adversarial correctness — invariant checks on money‑moving contracts. Courts are heavier on **integrity under audit**, long retention, stakeholder trust — same hygiene, different KPI. I’m done optimizing for speculative velocity; I want systems where the failure mode hurts real people visibly — backlog, detention, stalled witnesses — where better ops is measurable weekly.”

Add one **concrete Solidity→systems bridge**: deterministic testing, multisig approvals ↔ multi‑eyes on transcripts.

---

## 9. Mock interview bank — question + model answer

Practice **speaking**, not scrolling. Targets: **≤90 s**.

### A. Fit & motivation

**Q: Why CTO’s Office, not vanilla SWE or ML?**  
**A:** Breadth deliberate — dashboards and partner truth sit on the leverage surface; want architecture/hiring/context early; happiest shipping internal glue that frees senior IC time.

**Q: Non‑profit compensation — certainty?**  
**A:** Chosen learning over marginal salary; quantify trade only if prompted; cite ownership + courtroom adjacency payoff.

**Q: What skepticism should we have about AI in trials?**  
**A:** Two axes — **technical** (WER under stress accents) vs **socio‑technical** (power asymmetry litigants, verification fatigue). Institutional fix = **workflow + escalation + human checkpoints**, never auto‑finalize.

### B. CTO‑office mechanics

**Q: Design onboarding tracker MVP in 48h.**  
**A:** Entities (`court`, `stage`, `blocker_owner`, SLA clock), ingestion from Airtable API, anomaly job >30 idle days, Slack digest webhook, immutable changelog table.

**Q: CTO asks for “truth” while partnerships inflates statuses.**  
**A:** Separate **signals** vs **claims** — deployment telemetry timestamps + audio hour counts vs subjective “live”; escalate mismatch in weekly diff report not ad‑hoc shame.

### C. Coding / data shaped

**Q: Python pull Airtable stuck rows → CSV mail — failure modes?**  
**A:** Pagination, retries with backoff, idempotency tokens, MIME attachment size, secrets via env vars, dry‑run flag, log scrubbing **PII**.

**Q: Realtime dashboard hint without WebSockets overdose?**  
**A:** SSE acceptable for inward fanout moderate rate; Postgres `LISTEN` or Redis bridges; degrade to 30‑s polling for rural latency.

### D. ML literacy (stay honest)

**Q: Whisper weakness in chaotic Indian courtroom?**  
**A:** Reverberant room, simultaneous speakers, code‑switch Hindi/English, rare proper nouns, cheap mics → pair **hardware + placement**, domain LoRA/low‑rank adaptation *if labelled*, lexical biasing tricks, diarisation before attribution.

**Q: Explain RAG for statute‑heavy summaries.**  
**A:** Respect legal granular chunk boundaries; retrieve + **force‑cite paragraphs** in generation template; evaluator checks citation presence; forbid silent merging across jurisdictions.

**Q: SFT vs RLHF one‑liner tie to courtroom language quality.**  
**A:** Behavior cloning learns average phrasing; preference optimization aligns with domain expert pairwise rankings.

### E. Privacy / deployment

**Q: Exec wants ChatGPT summaries on live audio transcripts.**  
**A:** Pause — classify sensitivity; segregate infra; propose redacted excerpts or anonymized scaffolding; escalate policy not patch emotionally.

### F. System design (talk track)

**Q‑design‑1: 4000 courtroom audio → sub‑few‑second captions budget mentally elastic.**  
**A:** Admit unknown absolute latency target — peel into **capacity planning**: duty cycle per court, pooling GPUs, jitter buffers, degraded mode textual partials + catch‑up bursts, graceful offline edge queue.

**Q‑design‑2: Court onboarding CRM + regional variance.**  
**A:** Modular stage machine + feature flags per state policy pack; SLA heatmap dashboard; playbook attachments per escalation.

### G. Scenario / crisis (“case” drills)

**Q: CJ email: transcript dangerously wrong terminology — 24h.**  
**A:** Incident folder: artifact audio hash, reproducible snippet, localize model vs UI vs glossary gap, provisional manual glossary hotfix pathway, CTO comms owning timeline, retrospective **why monitoring missed**.

**Q: Two mutually exclusive HC feature demands.**  
**A:** JTBD clustering; score effort × litigant impact × unblock count; staged dual flag experiment; diplomatic roadmap transparency.

### H. Collaboration & values

**Q: Hiring loop bottleneck — recruiters blame eng slowness.**  
**A:** Instrument timestamps per stage SLA, remove duplicate screenings, templated packets, CTO‑visible bottleneck chart replaces rhetoric.

### I. More fit / mission drills

| Question | Speak-track answer (≤60s spine) |
|---|---|
| Why India courts vs global legal SaaS? | Scale of pendency, multilingual surface, infra constraints → problem selects for people who relish messy deployment + policy co-evolution—not just crisp PLG SaaS. |
| Sell me Adalat in one WhatsApp bubble to an engineer friend | “Operational AI that sits where orders are dictated—recording + navigation—so clerical latency stops stealing judge minutes.” |
| What metric would YOU track weekly above vanity? | **Verified transcript turnaround**, **witness‑statement throughput per judge‑day**, **rework rate**, **hardware offline minutes**—paired not single headline. |
| Biggest misconception about courtroom ASR? | That WER alone maps to UX—confidence UI, glossary control, ergonomic pause/replay matter as much as model leaderboard score. |

### J. CTO office / ops depth

| Question | Answer gist |
|---|---|
| How do weekly partner reviews look in your tooling? | One canonical sheet + diff since last Tuesday: arrivals, regressions (`stage` backward moves), SLA breaches—no narrative without numbers. |
| Linear vs Sheets vs Airtable—when which? | Airtable = human-entered relational truth MVP; escalate to Postgres when concurrency + auditing hurt; Linear = engineer queue not partner CRM. |
| Automate onboarding emails without spamming judiciary? | Throttled templates, personalization tokens, stakeholder approval queue, unsub + audit snippet for Govt email sensitivity. |

### K. Coding & data hygiene (rapid)

| Question | Answer gist |
|---|---|
| De‑duplicate court rows across two exports? | Normalized keys `(state, cnr_or_local_id)`, fuzzy name match only secondary with human queue—never silently merge judges’ courts. |
| Idempotent ingestion job pattern? | Hash row payload + store `last_processed_etag`; wrap writes transactionally; job checkpoint table. |
| Handle Airtable rate limits politely? | Exponential backoff, batch pages, jitter, cache warm snapshot if read-heavy dashboard. |

### L. Frontend / realtime

| Question | Answer gist |
|---|---|
| Hot React dashboard state pattern? | Server component where possible OR React Query keyed by `court_id`; optimistic UI discouraged for legal metrics—prefer stale-safe skeletons + explicit refresh. |
| Auth for internal dashboards? | SSO if available otherwise magic link VPN-scoped stub; segregate staging data—never demos on real judiciary identifiers. |

### M. ML / eval extension

| Question | Answer gist |
|---|---|
| Active learning cheap version? | Export low-confidence spans + typo clusters weekly for clerk correction → targeted lexicon—not full retrain every sprint. |
| Hallucinated summary catastrophic in court context? | Never auto-file; citations mandatory; abstain string; escalate to template summary if retrieval confidence dips. |

### N. Crisis & prioritization pack

| Question | Answer gist |
|---|---|
| GPU budget cut 40% tomorrow | Prioritize pooled inference + longer batch windows + selective live coverage for high-liability benches; quantify latency trade table. |
| Engineer ships fast with zero tests repeatedly | Automated gate (CI mandatory) + mentorship pairing before blame; escalate if risk acceptance bypasses CTO—document rationale. |

### O. Weird / pressure

| Question | Answer gist |
|---|---|
| Are you exploiting “AI hype”? | Adoption metrics & verification discipline are anti-hype—they force humility; hype hides in slides not field logs. |
| Tell me something true you rewired your mind about | Pick real—e.g., “pure feature velocity < sustainable incident rate tradeoff”—brief story. |

### P. Prompting / AI-assisted dev (JD explicit)

**Q:** Walk me Cursor→PR for ingestion script safely.  
**A:** Freeze requirements bullet list → scaffold tests first → iterative patches review line-by-line → run locally + sample fixture → atomic commits → lint hook.

---

### Appendix: Questions **you** should ask interviewers

Pick **6** tuned to panel composition—rotate.

1. Which adoption metric jumped unexpectedly after Kerala rollout—good or bad?  
2. How do clerks escalate transcript errors fastest today—tooling gap?  
3. What internal dashboard does CTO open every Monday presently—would you unify?  
4. Where does source-of-truth for partner pipeline live—pain points syncing Airtable↔engineering telemetry?  
5. What hiring stage loses candidates—desired instrumentation?  
6. What doc standard for architecture decisions—notion template? ADRs?  

---

### Diagram D — Behavioral STAR flow

```mermaid
flowchart TD
  S[Situation: context + stakes] --> T[Task: your bounded responsibility]
  T --> A[Action: verbs + tooling + tradeoff]
  A --> R[Result: metric + retrospective]
```

### Diagram E — Interview time budget (illustrative)

```mermaid
pie title 60-minute archetype (percents illustrative)
 "Fit & stories" : 25
 "Artifact / codebase" : 25
 "Case & design mini" : 25
 "Your questions" : 15
 "Buffer / follow-ups" : 10
```

---

## 10. Behavioral pack (STAR stubs you can personalize)

Adapt with **specific numbers/tools** — never abstract heroism.

### Story frame template

```
S/T: Context + stakes (1 sentence)
A: Decision + tooling (3 verbs)
R: Metric or qualitative proof + retrospective
```

**Anchor A — Shipped stakeholder‑visible web (HansHills analogue)** — ownership, stakeholder demo, iterative fixes.  
**Anchor B — Aggregated heterogeneous APIs under schedule (PolyNews analogue)** — schema discipline, backoff, UX tradeoff.  
**Anchor C — Cross‑functional logistics (fest coordination analogue)** — conflict example + outcome.  
**Anchor D — Picked correctness path under time pressure — audit / testing anecdote.**

### Micro‑failure prompt (shows maturity)

> “Missed timezone on deploy → partial outage banner — added staging checklist + Slack bot reminder.”  
Even if hypothetical, grounded beats boast.

### Rapid behavioral drills (answer in ≤75s each)

| Prompt | Spine (personalize!) |
|---|---|
| Proudest ship | Artifact + stakeholder + hardest tradeoff + metric |
| Conflict | Principled disagreement; escalated early; jointly chosen experiment |
| Missed deadline | Root cause—not excuse; comms cadence changed thereafter |
| Data cleanup saved hours | Detection rule + automation + screenshot before/after |
| Ethical ambiguity | Narrow example; paused; asked sponsor; documented |
| Influence without authority | Wrote concise brief; convened huddle; decision moved |
| “Over-engineered?” story | Admit; learned rule “ship thin slice metrics first” |
| Remote ambiguity | Asked written spec; clarified success criteria proactively |
| “No” to scope | Deferred shiny ML; chose operational dashboard—why |
| User angry | Listening loop; reproducible artifact; SLA on fix |
| Mentor / feedback | Implemented review comment pattern in later PRs |

---

## 11. Take‑home predictor + grading rubric

Likely archetype (**speculative yet aligned with JD text**):

> **Ingest onboarding CSV/Airtable** → flag stalled deals → small dashboard → scheduled email digest + README stating assumptions.

Self‑score before submission:

| Criterion | Max | You |
|---|---|---|
| Runs locally in <15 min README | 2 | |
| Tests / type checks | 2 | |
| Error handling retries | 1 | |
| Clean env/secrets hygiene | 1 | |
| Idempotent cron job | 1 | |
| Clear domain model naming | 1 | |
| 3–min Loom walkthrough | 2 | |

**If time‑boxed:** drop ML flourish; nail robustness.

---

## 12. Application checklist (artifact > keywords)

- [ ] **Pinned repos:** internal‑tool flavor first; bury toy airdrops.  
- [ ] **Deployed demo URL** OR crisp screenshots in README.  
- [ ] CV bullets: verbs + measurable outcome + libraries.  
- [ ] Mention **Cursor/Claude** only if reproducible snippet exists.  
- [ ] Apply via official **[Airtable form](https://airtable.com/appjplHs375nPVQCG/pag5fpjwKSb85MyqB/form)** from careers page — don’t freestyle only email.  
- [ ] Warm intro: short ask + one proof link — not life story.

**Referral ping shell (rewrite in your tone):**

> “Hi `<Name>` — I’m Avinash, IIT Delhi (’26 grad). Built a tiny court‑onboarding dashboard + Python/Airtable ingestion that mirrors the CTO office JD automation bits. Repo: `<link>`. Possible 10‑minute thumbs‑up/down before I hit the official Airtable form? Either way appreciated.”

---

## 13. Sources

- Role description: [`https://www.adalat.ai/careers/associate-cto-office`](https://www.adalat.ai/careers/associate-cto-office)
- Products overview: [`https://www.adalat.ai/products`](https://www.adalat.ai/products)
- Pitch (Fast Forward): [`https://youtu.be/M4AjYtfxoJU?si=Gji9kVBmK4oRHkHn&t=84`](https://youtu.be/M4AjYtfxoJU?si=Gji9kVBmK4oRHkHn&t=84)
- Kerala rollout reporting examples: [`https://www.livelaw.in/high-court/kerala-high-court/kerala-high-court-ai-based-deposition-recording-mandatory-305644`](https://www.livelaw.in/high-court/kerala-high-court/kerala-high-court-ai-based-deposition-recording-mandatory-305644) · [`https://www.medianama.com/2025/10/223-kerala-hc-adalat-ai-witness-deposition-transcription/`](https://www.medianama.com/2025/10/223-kerala-hc-adalat-ai-witness-deposition-transcription/)
- National grid context NJDG NIC page: [`https://www.nic.gov.in/project/national-judicial-data-grid/`](https://www.nic.gov.in/project/national-judicial-data-grid/)
- ICJS portal: [`https://ecommitteesci.gov.in/icjs/`](https://ecommitteesci.gov.in/icjs/)
- Govt / ET summary on SC AI integration narratives (LegRAA / transcription mentions): [`https://government.economictimes.indiatimes.com/news/governance/supreme-court-integrates-ai-for-case-management-transcription-minister-arjun-ram-meghwal/119261178`](https://government.economictimes.indiatimes.com/news/governance/supreme-court-integrates-ai-for-case-management-transcription-minister-arjun-ram-meghwal/119261178)

---

### Final direct advice

1. **They will read GitHub.** Make the first impression boring‑excellent engineering hygiene.  
2. **Speak deployment + verification culture** anytime someone says AI.  
3. **Never freestyle statute numbers unless certain** — procedural principles > trivia.  
4. **Treat them as cofound‑mode adults** — crisp writing wins remote trust.  

You’re aiming to be unmistakably useful **Monday‑week‑one**.
